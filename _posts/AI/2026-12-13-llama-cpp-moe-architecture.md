---
layout: post
title: "llama.cpp 的 MoE 架构：从 GGUF 张量到 CPU / GPU 协同执行"
categories: "AI"
tags: llama.cpp MoE 推理优化 量化 专家缓存 GPU AI生成
author: Jasper
---

{::options toc_levels="2..2" /}

* content
{:toc}

llama.cpp 如何让 MoE 模型在“权重放不下”的单机上仍然跑得动？本文基于 `~/code/llama.cpp`（HEAD `6790357`，build `b13235`）的源码，自底向上拆解它的 MoE 实现：3D GGUF 张量为什么对量化友好，`build_moe_ffn` 如何把路由、group-limited top-k、共享专家与加权聚合拼成计算图，`MUL_MAT_ID` 在 CPU / CUDA / Metal / Vulkan / SYCL 上各自怎么执行，以及 `-cmoe` / `-ncmoe`、按需专家上传与 LRU + CRF 专家缓存如何把 host 内存变成显存的“后备存储”。最后给出 decode / prefill 的性能模型、调参配方，以及与 vLLM / SGLang 的取舍对比。



> **AI 生成说明**：本文由 AI 根据公开资料整理生成，归类于 AI 类别；数据与结论请以原始论文和实测为准。

> **调研对象**：`~/code/llama.cpp`，HEAD `6790357`，build tag `b13235`（2026-12-12）。**方法**：源码静态阅读（图构建 / ggml 算子 / 各后端 kernel / 运行时与显存管理 / 量化），结合仓库内 `docs/moe-cache.md` 与 `benches/` 的实测数据；未在本机加载模型实测。文中 `path:line` 均相对该 checkout。

## 0. 结论先行

1. **llama.cpp 没有把 MoE 做成一个 fused layer**。一个 MoE FFN 是由十几个普通 ggml 算子拼成的子图：路由 matmul → softmax/sigmoid → top-k → gather → 2–3 次 `MUL_MAT_ID` → GLU → 加权求和。MoE 的“特殊性”只集中在 `MUL_MAT_ID` 这一个算子上（`ggml/include/ggml.h:1337-1359`）。
2. **专家权重始终是 3D 张量**：gate/up 为 `[n_embd, n_ff_exp, n_expert]`，down 为 `[n_ff_exp, n_embd, n_expert]`（`src/llama-model.cpp:4252-4258`）。量化 block 沿 `ne[0]` 排列，因此**一个量化 block 永远不会跨专家边界**，这是 3D 布局能直接复用 k-quant/IQ/MXFP4 的根本原因。
3. **路由的全部语义都在图里显式表达**：softmax / sigmoid / sqrt-softplus、DeepSeek V3 的 group-limited routing、选择偏置、权重归一化与缩放，都能在 `build_moe_ffn` 里逐行读到（`src/llama-graph.cpp:2418-2839`）。这带来极好的可调试性，也意味着路由在非 CUDA 后端是多个独立 kernel。
4. **计算的核心是 `MUL_MAT_ID` 的“带 ids 的批矩阵乘”**：`out[f,k,t] = Σ_d W[d,f,ids[k,t]] · x[d,k,t]`，`ids=-1` 表示跳过并清零该行（`ggml/include/ggml.h:1343`）。各后端把 gather/permute 折进自己的 kernel，而不是先构造一个排列后的激活张量。
5. **后端差异很大**：CPU 用“按专家计数排序 + 每专家 GEMM + 工作窃取”；CUDA 用设备端 tile 表 + MMQ/MMVQ（一次 launch 覆盖所有专家），并融合 top-k、GLU 和共享专家；Metal/Vulkan 用映射表；SYCL 用显式 device schedule 做 grouped GEMM。
6. **运行时默认按“权重在哪就在哪算”调度**（`ggml/src/ggml-backend.cpp:1427-1441`），只有大 batch 才会被 GPU 的 offload 规则抢走。小 batch（decode）专家在 CPU 时**不搬权重**，只搬激活；大 batch（CUDA 默认 ≥32 token）GPU 才把该层选中的专家上传（`ggml/src/ggml-cuda/ggml-cuda.cu:198-202`、`4740-4753`）。
7. **MoE 专家缓存（b13235 的新架构）把 host 专家当后备存储**：显存按 LRU + 频率（CRF）缓存热专家，用 slot 间接寻址让 `MUL_MAT_ID` 直接算缓存命中项；CUDA 上 ≤8 token 可在图内完成 lookup/copy，避免每层 host 往返（`docs/moe-cache.md`、`src/llama-moe-cache.cpp:1963-2097`）。
8. **取舍**：单机、按层切分、无专家并行（EP）/无 all-to-all、无跨层 batch。decode 非常友好（只读 K 个专家），prefill 一旦专家在 CPU 就会退化为 PCIe 带宽受限；因此 `-ncmoe` 的层数、`--moe-cache-mib` 的大小和 `-ub` 是三个关键旋钮。

---

## 1. 分层总览

[![llama.cpp MoE 分层总览](/images/AI/llama-cpp-moe-layers.png)](/images/AI/llama-cpp-moe-layers.png)

*图 1：五层架构总览（01–05 与正文小节编号对应；箭头表示数据/控制流）。矢量源文件：[llama-cpp-moe-layers.svg](/images/AI/llama-cpp-moe-layers.svg)。*

这条链上有两个“架构性”决定，后面所有现象都由此派生：

- **决定 A：专家是 3D 权重，MoE 是“带 ids 的算子”**，不是“permute + grouped GEMM”的两段式。好处是量化、LoRA、后端支持都复用现成设施；代价是缺少一个跨专家的 grouped GEMM 抽象，CPU 上的小专家 GEMM 效率一般。
- **决定 B：权重放置与计算位置绑定**。调度器默认把 op 放在权重所在后端（除非大 batch 触发 GPU offload），因此“专家放 CPU”不是 fallback，而是**一等公民**的执行模式：权重不动，激活往返。

---

## 2. 数据面：张量、超参、量化

### 2.1 GGUF 中的 MoE 张量

| 张量 | 形状（ggml `ne`） | 图上的算子 | 说明 |
|---|---|---|---|
| `blk.N.ffn_gate_inp.weight` | `[n_embd, n_expert]` | `MUL_MAT` | 路由矩阵；量化时被排除（`src/llama-quant.cpp:304-305`） |
| `blk.N.ffn_gate_exps.weight` | `[n_embd, n_ff_exp, n_expert]` | `MUL_MAT_ID` | 每个专家一个 gate 矩阵 |
| `blk.N.ffn_up_exps.weight` | `[n_embd, n_ff_exp, n_expert]` | `MUL_MAT_ID` | 每个专家一个 up 矩阵 |
| `blk.N.ffn_down_exps.weight` | `[n_ff_exp, n_embd, n_expert]` | `MUL_MAT_ID` | 每个专家一个 down 矩阵 |
| `blk.N.ffn_gate_up_exps.weight` | `[n_embd, 2*n_ff_exp, n_expert]` | `MUL_MAT_ID` | 可选的 gate/up 合并存储，缺省时回退到分离张量（`src/llama-model.cpp:4252-4258`） |
| `blk.N.ffn_{gate,up,down}_shexp.weight` | 2D | `MUL_MAT` | 共享专家，独立的 dense FFN |
| `blk.N.exp_probs_b` | `[n_expert]` | `ADD` | 选择偏置（DeepSeek V3 的 `e_score_correction_bias`） |
| `blk.N.ffn_{gate,up,down}_exps.bias` | `[n_ff_exp, n_expert]` 等 | `ADD_ID` | 逐专家 bias（gpt-oss 等） |
| `blk.N.ffn_gate_inp_shexp.weight` | `[n_embd]` | `MUL_MAT` | 共享专家的标量门（Qwen2-MoE 等） |
| `*.scale` / `*.input_scale` | `[n_out, n_expert]` / `[n_expert]` | `MUL_MAT_ID` 的 src[3]/src[4] | MXFP4/NVFP4 的逐专家 scale（`src/llama-model.cpp:2584`） |

3D 布局的关键点：

```text
ffn_gate_exps: ne = [n_embd, n_ff_exp, n_expert]
              expert e 的矩阵 = data + e*nb[2]，形状 [n_embd, n_ff_exp]
              一行的 n_embd 个元素连续存放，量化 block 沿 ne[0] 切分
```

因为 `ne[0]` 就是“一行”的完整长度，`ggml_row_size(type, ne[0])` 与 2D 线性层完全一致，所以 3D 专家张量**不需要任何特殊的量化分支**（`src/llama-quant.cpp:487-509`）。Mixtral 是特例：它复用 `LLM_ARCH_LLAMA`，专家直接用 `n_ff` 而非 `n_ff_exp`（`src/models/llama.cpp:79-82`），源码里根本没有 `LLM_ARCH_MIXTRAL`。

### 2.2 路由超参

| 字段 | 含义 | 约束/备注 |
|---|---|---|
| `n_expert` | 专家总数 | ≤ `LLAMA_MAX_EXPERTS = 1024`（`src/llama-hparams.h:12`、`src/llama-model.cpp:1680`） |
| `n_expert_used_arr[il]` | 每层 top-k | 支持 per-layer 不一致；`n_expert_used(il)` 取值（`src/llama-hparams.cpp:82-88`） |
| `n_expert_shared` | 共享专家数 | 通常被折叠成一个更宽的 dense 矩阵 |
| `n_expert_groups` / `n_group_used` | 专家组数 / 选中的组数 | 必须整除 `n_expert`，且 `n_group_used < n_expert_groups`（`src/llama-model.cpp:1677-1694`） |
| `n_group_experts` | 组内专家数 | GroveMoE 的“伴随专家”索引用（`src/llama-graph.cpp:2546-2551`） |
| `expert_weights_norm` / `_norm_eps` | 选中权重归一化 | 默认用 F16 最小值 clamp 分母（`src/llama-graph.cpp:2556-2582`） |
| `expert_weights_scale` | 权重缩放 | DeepSeek 系列常用 |
| `expert_gating_func` | 门控类型 | `NONE/SOFTMAX/SIGMOID/SOFTMAX_WEIGHT/SQRT_SOFTPLUS`（`src/llama-hparams.h:16-22`） |
| `expert_router_f32` | 路由 matmul 用 F32 | 命中时所有层统一设置（`src/llama-model.cpp:1841-1845`） |
| `n_expert_latent` | 专家在低维空间计算 | latent MoE（Kimi K3、maion-coder 等） |
| `n_value_expert` / `_used` | MoVA 的 value 专家 | K2-Horizon（`src/llama-hparams.h:81-82`） |

`n_expert_used` 是**每层**的，这一点容易被忽略：`build_moe_ffn` 的 top-k 用调用方传入的 `n_expert_used`，但最后聚合循环用 `hparams.n_expert_used(il)`（`src/llama-graph.cpp:2814-2830`）。两者在 warmup/benchmark 阶段可能不同，源码注释明确这是为了避免 add 节点爆炸而做的折中（`src/llama-graph.cpp:2811-2813`）。

### 2.3 量化

- **一个专家张量只有一个 `ggml_type`**：GGUF 按整张量设类型（`src/llama-quant.cpp:3749`），因此同一层的所有专家精度相同，无法“只给某个专家降精度”。
- **专家识别靠名字**：`_exps.` / `_chexps.`（`src/llama-quant.cpp:146-150`）。mixed quant 规则对专家同样生效，例如 `Q4_K_M` 会把 `ffn_down_exps` 按层号提升到 `Q6_K`（`src/llama-quant.cpp:701-705`）。
- **`MXFP4_MOE` 是唯一的“专家专用”类型**：`_exps` 用 MXFP4，其余用 Q8_0（`src/llama-quant.cpp:599-607`）。
- **imatrix 是逐专家的**：采集端为每个专家维护 `ne[0]*n_as` 的累计量（`tools/imatrix/imatrix.cpp:598-660`），量化端按 `row_global / nrows_per_expert` 定位专家切片，并强制在专家边界分块（`src/llama-quant.cpp:825-850`）。未被路由到的专家只有告警（`tools/imatrix/imatrix.cpp:766-790`）。
- **带 scale 的 FP4 格式**（MXFP4/NVFP4）走 `ggml_mul_mat_id_ext`，`scale_as` 支持 per-tensor / per-expert / per-channel-per-expert 三种粒度（`ggml/src/ggml.c:3525-3540`）；CUDA 会把 per-expert 权重 scale 折进 MMVQ/MMQ 的 epilogue（`ggml/src/ggml-cuda/ggml-cuda.cu:2353-2360`）。

---

## 3. 控制面：build_moe_ffn 的图构建

函数有两个重载：不带 bias 的简化版（`src/llama-graph.cpp:2376-2414`）和完整版（`2418-2839`）。下面按执行顺序拆解。

### 3.1 路由 logits 与门控

```cpp
logits = build_lora_mm(gate_inp, cur);        // [n_expert, n_tokens]
if (gate_inp_b) logits = ggml_add(ctx0, logits, gate_inp_b);
switch (gating_op) {
    case SOFTMAX:        probs = ggml_soft_max(ctx0, logits); break;
    case SIGMOID:        probs = ggml_sigmoid(ctx0, logits);  break;
    case SOFTMAX_WEIGHT: probs = logits;                      break; // 延迟 softmax
    case SQRT_SOFTPLUS:  probs = sqrt(softplus(logits));      break;
}
```

对应 `src/llama-graph.cpp:2450-2482`。`SOFTMAX_WEIGHT` 是给 gpt-oss 的：先选出 top-k logits，再在 K 个值上做 softmax（`src/llama-graph.cpp:2542-2552`），这样权重只落在被选中的专家上。`SQRT_SOFTPLUS` 用于某些新架构的“非负门控”。

### 3.2 选择偏置与 group-limited routing

DeepSeek V3 引入的选择偏置只影响**选谁**，不影响**权重多大**：

```cpp
ggml_tensor * selection_probs = probs;
if (exp_probs_b) selection_probs = ggml_add(ctx0, probs, exp_probs_b);   // 仅用于排序
...
weights = ggml_get_rows(ctx0, probs, selected_experts);                  // 权重取未加偏置的 probs
```

见 `src/llama-graph.cpp:2484-2490`、`2534-2536`。

group-limited routing 的算法（`src/llama-graph.cpp:2503-2525`）：

1. 把 `selection_probs` reshape 成 `[n_exp_per_group, n_expert_groups, n_tokens]`；
2. 每组取 **top-2 分数之和**作为组分数（`ggml_argsort_top_k(..., 2)` + gather + `sum_rows`）；
3. 对组分数做 top-`n_group_used`；
4. 未入选组用 `-INFINITY` 掩码（`ggml_set_rows` + `ggml_fill`）；
5. 在掩码后的全局分数上做 top-k。

这是 DeepSeek-V3 `modeling_deepseek.py:440-457` 的逐行翻译（源码注释里给了链接）。它保证了“token 只会被路由到少数几个组的专家”，从而限制专家并集的大小——这是 MoE 推理系统里最重要的结构性约束之一。

### 3.3 top-k 与权重

```cpp
selected_experts = ggml_argsort_top_k(ctx0, selection_probs, n_expert_used); // [K, T], 降序
probs    = ggml_reshape_3d(ctx0, probs, 1, n_expert, n_tokens);
weights  = ggml_get_rows(ctx0, probs, selected_experts);                    // [1, K, T]
```

`ggml_argsort_top_k` 是 `argsort` + `view`（`ggml/include/ggml.h:2248-2252`），因此**在未融合的后端上，top-k 的复杂度是 O(n_expert log n_expert)**。当 `n_expert=1024`（Kimi K3）时，这是每层每 token 的一笔可观开销；CUDA 的 `topk-moe` 融合正是为了消掉它。

权重归一化（`src/llama-graph.cpp:2556-2582`）：

```cpp
weights_sum = sum_rows(weights);                       // [1, T]
weights_sum = clamp(weights_sum, 6.103515625e-5, inf); // F16 最小值，避免 0 除
weights     = weights / weights_sum;
if (w_scale != 0 && w_scale != 1) weights *= w_scale;
```

`expert_weights_norm_eps > 0` 时改用 `sum + eps`（部分新架构），DeepSeek41 固定加 `1e-20`。

### 3.4 专家计算

先把输入 reshape 成 `[n_embd, 1, n_tokens]`，这样 gate/up 的 `MUL_MAT_ID` 可以在 K 个专家间广播同一份输入（`ids->ne[0] % b->ne[1] == 0`，见 `ggml/src/ggml.c:3514`）：

```cpp
cur = ggml_reshape_3d(ctx0, cur, n_embd, 1, n_tokens);
up  = build_lora_mm_id(up_exps,  cur, ids, ...);  // [n_ff, K, T]
cur = build_lora_mm_id(gate_exps, cur, ids, ...); // [n_ff, K, T]
cur = ggml_swiglu_split(ctx0, cur, up);           // [n_ff, K, T]
...
experts = build_lora_mm_id(down_exps, cur, ids, ...); // [n_embd, K, T]
```

见 `src/llama-graph.cpp:2612-2767`。几个变体：

- **合并 gate/up**：只做一次 `MUL_MAT_ID`，输出 `[2*n_ff, K, T]`，再切成两个 view（`2626-2638`）。合并后一次 kernel 读完 gate+up 的权重，对带宽敏感的 decode 有利。
- **GLU 变体**：SILU、SiTU、GELU、ReLU、ReLU²、`SWIGLU_OAI_MOE`（gpt-oss 的 `alpha=1.702, limit=7`），以及带 clamp 的 SwiGLU（`2662-2740`）。
- **共享专家**：`build_ffn` 走独立的 dense 分支，最后 `ggml_add(moe_out, ffn_shexp)`（`src/models/deepseek2.cpp:664-672`）。Qwen2-MoE / Qwen3-Next 会给共享分支一个 `sigmoid`/`silu(g)/g` 标量门（`src/models/qwen2moe.cpp:138-143`、`src/models/qwen3next.cpp:578-586`）。
- **逐专家 bias**：`ggml_add_id` 按 `ids` 取 bias 行（`2629-2632`、`2644-2647`）。
- **`weight_before_ffn`**（Llama 4）：先把 `cur` repeat 到 `[n_embd, K, T]` 并乘路由权重，再进专家；最后不再乘权重（`2605-2610`、`2798-2801`）。
- **`post_exp_norm`**（Ergo 等）：专家输出先乘 norm weight 再 RMSNorm（`2779-2796`）。
- **amax 重缩放**（Mistral4 / Mellum / Flint / Laguna）：down 投影要求 BF16 src1 时，先按每 `[expert, token]` 的 amax 把输入缩放到 2 的幂，再在输出乘回（`1951-1988`、`2753-2766`）。这是为了避开 BF16 累加溢出，注释标注了 `[TAG_MOE_AMAX_SCALE]`。
- **LoRA**：专家的 LoRA 增量由 `build_lora_mm_id` 用两次 `MUL_MAT_ID`（A、B 两个低秩矩阵）计算后加回（`src/llama-graph.cpp:2012-2030`）；有 LoRA 时缓存的 CPU 分担会被禁用（`src/llama-moe-cache.cpp:1975`）。

### 3.5 聚合

```cpp
for (i = 0; i < n_expert_used_il; ++i)
    cur_experts[i] = ggml_view_2d(ctx0, experts, n_embd, n_tokens, experts->nb[2], i*experts->nb[1]);
moe_out = cur_experts[0];
for (i = 1; i < n_expert_used_il; ++i)
    moe_out = ggml_add(ctx0, moe_out, cur_experts[i]);
```

见 `src/llama-graph.cpp:2806-2838`。注意这是 **K 个独立的 `ADD` 节点**，而不是一个 reduce；K 较大时（如 8）图会多出 7 个节点。源码注释提到用 per-layer 的 `n_expert_used` 来限制图规模（`2811-2813`）。

### 3.6 一个 MoE 层的算子清单

| 阶段 | 算子 | 数量级 |
|---|---|---|
| 路由 | `MUL_MAT`（+ `ADD` bias） | 1–2 |
| 门控 | `SOFT_MAX` / `SIGMOID` / unary | 1 |
| 选择 | `ARGSORT`(+view)、`GET_ROWS` | 2–3 |
| 权重 | `GET_ROWS`、`SUM_ROWS`、`DIV`、`SCALE` | 3–5 |
| 专家 | `MUL_MAT_ID` ×2–3、`GLU`、`ADD_ID` | 3–6 |
| 聚合 | `VIEW` ×K、`ADD` ×(K−1) | 2K−1 |
| 共享专家 | dense `MUL_MAT` ×3 + `GLU` | 4 |

decode 时这些节点大多是小 kernel，**launch 开销和权重读取**往往比计算本身更贵；这就是 CUDA 融合（top-k + gate/up + GLU + 共享专家）存在的理由。

### 3.7 架构谱系：路由方式的分类

189 个 `LLM_ARCH_*` 中有 78 个 `src/models/*.cpp` 调用 `build_moe_ffn`。按路由与结构归类（表中省略了 `src/models/` 前缀）：

| 类别 | 代表架构 | 关键特征 | 源码 |
|---|---|---|---|
| softmax top-k | Mixtral、Qwen2-MoE、DBRX、OLMoE | 无选择偏置，权重归一化 | `src/models/llama.cpp:191-203`、`qwen2moe.cpp:123-134`、`dbrx.cpp:106-115` |
| sigmoid top-k + 选择偏置 | DeepSeek V2/V3/V4、GLM4-MoE、MiniMax-M2、Nemotron-H | `exp_probs_b` 只影响选择；权重常不归一化 | `deepseek2.cpp:35-42`、`647-658`、`glm4-moe.cpp:228-238` |
| group-limited routing | DeepSeek V2/V3 | 组分数 = 组内 top-2 之和；先选组再选专家 | `src/llama-graph.cpp:2503-2525` |
| shared expert | DeepSeek、Qwen2-MoE、Qwen3-Next、GLM4-MoE | 独立 dense 分支；部分带标量门 | `deepseek2.cpp:664-672`、`qwen3next.cpp:578-586` |
| 无 gate + ReLU² | Nemotron-H | 专家内部没有 gate 投影 | `nemotron-h-moe.cpp:104-116` |
| 融合门控 | gpt-oss | `SOFTMAX_WEIGHT` 延迟 softmax + `SWIGLU_OAI_MOE` | `openai-moe.cpp:118-134` |
| MLA + MoE | DeepSeek V2/V3 | 注意力与 MoE 串联，共享 `ffn_norm` 输入 | `deepseek2.cpp:359-381` |
| DSA / indexer + MoE | GLM-DSA、DeepSeek-V4 | 轻量 indexer 先选 token，再进 MoE | `glm-dsa.cpp:133-136` |
| latent MoE | Kimi K3、maion-coder | 专家在低维空间计算（`n_expert_latent`） | `src/llama-hparams.h:232` |
| value experts（MoVA） | K2-Horizon | 额外的 value 专家支路 | `k2-horizon.cpp:25-32` |

这张表也解释了 `build_moe_ffn` 的参数化设计：`gating_op`、`norm_w`、`w_scale`、`exp_probs_b`、`gate_up_exps`、`post_exp_norm` 覆盖了绝大多数变体；真正无法参数化的结构（latent、value expert、DSA indexer）在各模型文件里单独处理。

---

## 4. 算子层：MUL_MAT_ID 的语义

声明与注释在 `ggml/include/ggml.h:1337-1359`，构造与断言在 `ggml/src/ggml.c:3491-3549`。

```text
as  : [n_embd, n_ff, n_expert]        // 3D 专家权重
b   : [n_embd, K, T]                  // K = n_expert_used（可广播为 1）
ids : [K, T] I32
out : [n_ff, K, T] F32

out[f, k, t] = Σ_d as[d, f, ids[k, t]] * b[d, k, t]
ids[k, t] == -1  ⇒  out[:, k, t] = 0
```

约束（`ggml/src/ggml.c:3509-3514`）：

- `as`、`b` 必须 3D，`ids` 必须 2D I32；
- `ids->ne[1] == b->ne[2]`（每个 token 一份专家列表）；
- `as->ne[0] == b->ne[0]`；
- `ids->ne[0] % b->ne[1] == 0`（允许广播）。

`ggml_mul_mat_id` 与 `ggml_mul_mat_id_ext` 的唯一区别是 scale：前者遇到 `ggml_needs_scale(as->type)`（NVFP4 等）会直接报错并提示用 ext（`ggml/src/ggml.c:3481-3488`）。ext 把 `scale_as` 放进 `src[3]`、`scale_b` 放进 `src[4]`，形状断言见 `3525-3540`。

**为什么这个设计重要**：

- 不需要一个显式的 `permute/gather` 激活张量，也不需要 `scatter` 回去；排列被折进后端 kernel。
- `ids=-1` 提供了一种“零成本掩码”，被 MoE 缓存、CPU 分担、两遍执行广泛使用。
- 代价是没有**统一的**跨专家 grouped GEMM 抽象：每个后端都要自己实现“按专家分桶”的逻辑。CUDA MMQ 与 SYCL 都在 kernel 内做到了“一次 launch 覆盖所有专家”，但 API 层没有暴露 grouped GEMM，CPU 仍只能逐专家 GEMM。

---

## 5. 后端实现

### 5.1 CPU：分桶 + 每专家 GEMM + 工作窃取

通用路径 `ggml_compute_forward_mul_mat_id`（`ggml/src/ggml-cpu/ggml-cpu.c:1693`）：

1. **计数排序**：`ith==0` 线程遍历 `(token, slot)`，把 `{slot, token}` 追加到 `matrix_rows[expert]`，并统计 `matrix_row_counts[expert]`；`ids=-1` 直接清零输出行（`1794-1809`）。
2. **逐专家 GEMM**：对每个非空专家，取 `src0 + expert*nb02`，按 16×16 块调 `vec_dot`（`1575-1645`）。每个专家有一个原子 chunk 计数器，线程用 `atomic_fetch_add` 领块（`1815-1818`、`1862`、`1884`），因此**某个专家分到的 token 少不会拖住其他线程**。
3. **tiled 路径**：每个专家行数 ≥8 时尝试 `ggml_compute_forward_mul_mat_id_tiled`（`ggml/src/ggml-cpu/tiled/tiled.cpp:1202-1243`），支持 Q2_K…Q6_K、IQ1/IQ2/IQ3/IQ4_XS（`tiled.cpp:617-639`）。
4. **repack 路径**：当 `src0` 位于 repack buffer 时，`forward_mul_mat_id` 把 `src1` 转成 Q8_0/Q8_K，然后**逐 token 调 `gemv`**（`ggml/src/ggml-cpu/repack.cpp:4900-4915`）。这条路径没有分块 GEMM，是 CPU MoE prefill 相对较慢的原因之一。

CPU 上没有专门的 a8/amax kernel；amax 是图层的动态量化（见 3.4）。

### 5.2 CUDA：设备端 tile 表 + 融合

`ggml_cuda_mul_mat_id`（`ggml/src/ggml-cuda/ggml-cuda.cu:2341`）按 token 数分派：

| 条件 | 路径 | 位置 |
|---|---|---|
| ≤24 token | few-row MMQ | `ggml-cuda.cu:2366-2386` |
| ≤8 token（且类型允许） | MMVQ | `2370-2376`、`mmvq.cu:164-202` |
| 其他 | MMQ | `2389-2391` |
| F8 权重 | MMVF / cuBLAS MMF | `2393-2395` |
| 都不满足 | host 排序 + 逐专家 dense GEMM（需流同步，禁用 CUDA graph） | `2429-2530` |

MMQ/MMVQ 的快路径不需要 host 排序：`mmid.cu` 的 `mm_ids_helper` 一个 block 负责一个专家，输出 `ids_src1`（按专家压实的 src1 排列）、`ids_dst`（回写映射）和 `tile_spec`（每条 tile 的 `{expert, col_low, col_high}`，`mmid.cuh:3-8`）。MMQ 侧用“每专家平均 token 数”选 tile 宽（`mmq.cu:256-263`），tile 数 `ceil(n/J_best) + n_expert`（`329`），并在量化时直接 scatter 成 Q8_1 布局（`367-377`）。行数不均衡由 tile 表表达：每个专家占自己的一段 tile，尾部用 `col_low/col_high` 之外的列填零（`328`）。

**融合**（`ggml/src/ggml-cuda/fusion.cu`）：

- **top-k 路由**：`topk-moe.cu` 把 softmax/sigmoid/sqrt-softplus、top-k、权重归一化、scale 合成一个 kernel（`topk-moe.cu:438`）。准入条件很具体：`n_expert` 必须是 ≤512 的 2 的幂，或 288/384/576；logits/weights 连续 F32；softmax 的 `scale==1` 且无 mask/sink（`topk-moe.cu:493-538`）。
- **gate/up + GLU**：`MUL_MAT_ID ×2 + GLU`（或带 `ADD_ID` 的 5 节点链）合成一次写回（`fusion.cu:1049-1085`）；要求两个 `MUL_MAT_ID` 共用同一份 `ids`。
- **共享专家**：`MUL_MAT_ID ×2 + GLU` 后紧跟 `MUL_MAT ×2 + GLU` 时，把共享专家折进 MMVQ 的最后一个 block（`fusion.cu:185-232`、`mmvq.cu:760-767`）。只适用于**单 token**（`input->ne[1] == 1`），正好覆盖 decode。
- **per-expert scale**：NVFP4 的逐专家权重 scale 折进 MMVQ/MMQ epilogue（`ggml-cuda.cu:2353-2360`）。

这些融合对 decode 的收益最大：少一次 kernel launch、少一次权重读取；但条件苛刻，不满足就退回未融合路径。

### 5.3 Metal / Vulkan / SYCL / OpenCL / CANN

- **Metal**：`ggml_metal_op_mul_mat_id`（`ggml/src/ggml-metal/ggml-metal-ops.cpp:3263`）在 `ne00>=64 && ne02<=1024 && ne21>=32` 时走 MM 路径：先 `kernel_mul_mm_id_map0` 建专家/tile 映射，再 `kernel_mul_mm_id_zero` 清零无主行，最后 `kernel_mul_mm_id_tensor`（`3111-3155`、`kernels/mul_mm_tensor.metal:248`）；否则走 MV 路径 `kernel_mul_mv_id`。覆盖 F32/F16/BF16/Q1_0…Q8_0/F8_E4M3/MXFP4/NVFP4/K-quants（`mul_mm_tensor.metal:573-600`）。
- **Vulkan**：`ids->ne[1] <= 8` 走向量版，否则 `mul_mm.comp`/`mul_mmq.comp` 加 `MUL_MAT_ID` 宏；行映射用 `u16vec2(slot, token)` 打包（`vulkan-shaders/mul_mm_id_funcs.glsl:2-12`），因此 `ids` 两维都必须 ≤65535（`ggml/src/ggml-vulkan/ggml-vulkan.cpp:17965-17971`）。
- **SYCL**：用显式的 device schedule 把 prefill 做成 grouped GEMM。`ggml_sycl_mul_mat_id`（`ggml-sycl.cpp:5921`）在 prefill（`src1->ne[2] != 1`）时，设备上建路由表，一次 launch 覆盖所有专家（`fused-gemm.hpp:151-163`）；decode 走融合 MMVQ（`5936-5940`），ESIMD 侧用 `esimd_moe_route_policy` 把路由映射到工作组（`dmmv.cpp:1900-1915`）。CUDA 的 MMQ 也用 tile 表达到“一次 launch”的效果，但按专家切 tile、尾部需要 padding。
- **OpenCL**：支持 F32/F16/BF16 与 Q4_0/Q8_0/MXFP4，并有 `MM_ID+ADD_ID+MM_ID+ADD_ID+GLU` 融合（`ggml-opencl.cpp:1095-1108`）。
- **CANN**：只实现 Q4_0/Q8_0 的 `MUL_MAT_ID`（`aclnn_ops.cpp:3644`、`3692`）。
- **BLAS**：没有 `MUL_MAT_ID` 实现，会由调度器回退到 CPU。

### 5.4 支持矩阵（摘自 `docs/ops.md:77-81`）

| 后端 | `MUL_MAT_ID` | 说明 |
|---|---|---|
| CPU | ✅ | 全类型（量化走 vec_dot/tiled/repack） |
| CUDA | ✅ | MMQ/MMVQ/MMVF/MMF，FP4 W4A4/W4A8 |
| Metal | 🟡 | 多数量化；BF16 src1、部分 F8 形状回退 |
| Vulkan | ✅ | 类型白名单与 MUL_MAT 共用；ids ≤65535 |
| SYCL | ✅ | grouped GEMM + 融合 MMVQ |
| OpenCL | 🟡 | Adreno 特定形状 |
| CANN | 🟡 | Q4_0/Q8_0 |
| BLAS | ❌ | 回退 CPU |

---

## 6. 运行时：放置、调度与专家缓存

### 6.1 权重放置（CLI）

| 参数 | 作用 | 实现 |
|---|---|---|
| `-ngl/--n-gpu-layers` | 前 N 层整体上卡 | `src/llama-model.cpp:1952-1972` |
| `-cmoe/--cpu-moe` | **所有**专家张量放 CPU | `common/common.h:1304`、`1312-1314` |
| `-ncmoe/--n-cpu-moe N` | **前 N 层**的专家放 CPU | 生成 `blk\.0 … blk\.N-1` 规则（`common/common.h:1316-1323`） |
| `-ot/--override-tensor` | 任意张量 → 指定 buffer | 正则 `regex_search`，**首个命中即生效**（`src/llama-model-loader.cpp:1388-1393`） |
| `--moe-cache-mib` | 显存专家缓存大小 | `common/arg.cpp:2763-2772` |
| `--moe-cache-cpu-share` | 缓存 miss 中交给 CPU 的比例 | `common/arg.cpp:2773-2783` |
| `-lm none/mlock/dio` | host 专家是否 pinned | `include/llama.h:209-214`；缓存图内路径要求 pinned host buffer |

关键点：**`-ncmoe` 不改变 `-ngl`**。它只把前 N 层的专家张量放到 CPU，这些层的 attention、dense 部分仍然在 GPU。于是每个 MoE 层会出现“GPU attention → 激活拷到 CPU → CPU 专家 → 结果拷回 GPU”的 split。每次往返只有 `n_tokens × n_embd × 4B × 2` 量级（T=1、d=7168 时约 57 KB/层），远小于专家权重（`K × 3 × n_embd × n_ff × bpp`），这是卸载能成立的根本原因。

```bash
# 把第 3、4 层的全部专家放 CPU（attention 仍在 GPU）
-ot "blk\.(3|4)\.ffn_(up|gate|down|gate_up)_exps\.weight=CPU"

# 所有专家放 CPU，attention 全部上卡
-cmoe
```

粗略估算：每层专家字节 ≈ `n_expert × (2·d·f + d·f) × bpp`；`-ncmoe N` 腾出的显存 ≈ `N ×` 该值。反推 N 时要先扣掉非专家权重、KV cache 和大 batch 的 compute buffer（后者需要容纳**一整张**专家张量）。

### 6.2 调度器：两种 batch，两条路径

调度器的核心规则是“**带权重的 op 尽量跑在权重所在后端**”（`ggml/src/ggml-backend.cpp:1427-1441`）。对 `MUL_MAT_ID`：

- **小 batch**：权重在 CPU → op 直接判给 CPU，**一个字节的权重都不搬**；只搬激活。这是 decode + `-ncmoe` 的默认模式。
- **大 batch**：CUDA 的 `offload_op` 对 `MUL_MAT_ID` 取 `ne[2]=n_tokens`，阈值默认 32（`ggml/src/ggml-cuda/ggml-cuda.cu:198-202`、`4740-4753`）。超过阈值时 GPU 抢走 op，host 权重成为 split 的 input，调度器调用 copy 回调。

copy 回调 `llama_context::sched_copy_experts`（`src/llama-context.cpp:3245-3336`）：

1. 先试 MoE 缓存（`moe_cache->copy`）；
2. 否则把 `ids` 拉回 host，统计本次 ubatch 用到的专家集合；
3. 把**连续的专家区间合并**，只上传用到的行；
4. 末尾多拷 512B，避免最后一块的 padding 出现 NaN（MMQ 要求）；
5. `n_copies>1`（pipeline parallel）时禁用该回调；存在 tensor override 或开启缓存时，pipeline parallel 本身也会被关闭（`src/llama-context.cpp:605-611`）。

**峰值显存陷阱**：大 batch 时调度器需要一块能容纳**整张专家张量**的 compute buffer（`ggml/src/ggml-backend.cpp:1880`），所以“只上传选中的专家”省的是 PCIe 流量，不是显存。显存规划要按整张专家张量算。

### 6.3 MoE 专家缓存（`--moe-cache-mib`）

这是 b13235 里最值得关注的新架构，文档见 `docs/moe-cache.md`，实现在 `src/llama-moe-cache.cpp`。

**问题**：decode 时每层只用 K 个专家，但 `-ncmoe` 让这 K 个专家每次都要从 host 读。如果某些专家长期热门（真实的路由分布通常高度不均），把它们留在显存能显著减少 PCIe 流量。

**设计**：

```mermaid
flowchart LR
    HOST["Host 专家权重<br/>mmap / pinned / direct I/O"] -->|miss 时上传| BANK["显存 bank（每专家一份槽）"]
    BANK -->|MUL_MAT_ID 按 slot 读| MM["设备端矩阵乘"]
    IDS["selected_experts [K,T]"] --> MAP["slot_map（host 或 device）"]
    MAP -->|slot| MM
    MAP -->|未命中| HOST
```

- **分组**：同一设备、同一专家布局的层共享一组 bank 和一套 LRU（`src/llama-moe-cache.cpp:931-1010`）。
- **LRU + CRF**：8 个频率类，`class = floor(log2(CRF))`，CRF 半衰期 128 token；淘汰时在未被当前 plan 选中的槽里取 `age / 2^class` 最大者（`45-53`、`236-238`）。
- **slot 间接寻址**：`MUL_MAT_ID` 的 `ids` 被替换成 `slot_map[selected_experts]`，直接索引显存 bank；未命中的专家在 copy 后写入对应槽。
- **小 batch 图内路径**（CUDA，≤8 token）：`build_assign` → 每个专家张量 `build_fill` → `build_book` 三个自定义 op（`ggml-cuda/internal-ops.cu:215-568`），设备直接读 host 内存、就地更新 LRU，**不经过 host 往返**。两遍计算：先算命中项，同时拷 miss，再算 miss 项（`src/llama-moe-cache.cpp:2037-2047`、`2078-2097`）。
- **中大 batch**（≤32 token）：`slot_map` 是 host 权重，lookup 处开新 split，copy 回调在 host 上做 plan、上传 miss、回写 slot map（`2054-2066`、`1810-1926`）。
- **大 batch**（>32）：不查缓存、不填充，避免挤掉生成期专家（`1731-1734`）；只用 `copy_experts` 把命中的专家从显存 bank 拷进副本。
- **CPU 分担**：`--moe-cache-cpu-share F` 让一部分 miss 由 CPU 直接算，设备只算命中并上传其余 miss（`277-317`）。
- **Direct I/O**：当未 pinned 的 mmap 专家超过可用内存的 1.2 倍时，用 `O_DIRECT`/unbuffered 读，8 线程环形缓冲，读与上传重叠（`1426-1470`）；`LLAMA_MOE_CACHE_DIRECT_IO=0/1` 可覆盖。
- **调参**：`scripts/moe-cache-tune.py` 跑 6 组（2 种 cache 大小 × share 0/0.5/0.95），拟合上传/CPU 速度后预测其他配置，给出“最快配置 5% 以内最低 share”的建议（`docs/moe-cache.md:37-41`）。

**限制**：仅专家全部在 host 的层；需要 GPU；不支持 `-sm tensor`；图内路径仅 CUDA（其他后端走 host 回调）；有 eval callback 时禁用图内路径。

### 6.4 多 GPU、`--fit` 与内存统计

- 默认按层切分（`LLAMA_SPLIT_MODE_LAYER`），专家张量整体跟随其层；`-sm row`/`tensor` 只在部分后端/架构可用，MoE 缓存明确拒绝 tensor parallel。
- 被 override 到 CPU 的专家张量落入**独立的 host buffer、独立的加载批次**（`src/llama-model.cpp:2170-2182`）；mmap 时这些区间也会被排除在 GPU 侧 mapping 之外（`2074-2094`）——这是“部分卸载”能与 mmap 共存的前提。
- `--fit` 用 `no_alloc=true` 试装（`common/fit.cpp:70-72`）：先假设所有 MoE 张量在系统内存，再自后向前把整层 dense 上卡；若仍有盈余，把只装了 dense 的层升级为整层（`common/fit.cpp:719-830`）。用户显式给了 `-ot/-ncmoe` 时 fit 放弃（`571-575`）。
- `llama_get_memory_breakdown` 把权重计入 `model`、KV 与 MoE cache 计入 `context`、sched buffer 计入 `compute`（`src/llama-context.cpp:4237-4266`）。
- **日志陷阱**：`offloaded N/M layers to GPU` 只数 `-ngl`，不扣 override；CPU 上的专家会表现为 Host 侧 model buffer（`src/llama-model.cpp:2145-2158`）。

---

## 7. 性能模型与调优

### 7.1 两个 roofline

**Decode（T=1）** 是权重带宽受限：

```text
bytes/token ≈ Σ_l [ K_l · 3 · d · f_l · bpp + 3 · d · f_s · bpp + attn_bytes ]
tok/s       ≲ BW_eff / bytes/token
```

**Prefill（T 大）** 是算力受限（专家在 GPU 时）：

```text
FLOPs ≈ 2 · N_active · T
time  ≈ max(FLOPs / FLOPS_eff, expert_bytes / BW)
```

一旦专家在 CPU，prefill 的瓶颈变成 PCIe：每个 ubatch 要把该层**被选中专家的并集**上传一次。

### 7.2 专家并集：决定 prefill 成本的关键量

设每 token 选 K 个专家、共 E 个专家、batch 有 T 个 token，则被触及的不同专家数的期望（假设均匀独立路由；真实路由偏斜且受 group 约束，因此这是**上界**）：

```text
E[distinct] = E · (1 − (1 − K/E)^T)
```

以 DeepSeek-V3（E=256, K=8）为例：

| T | 期望触及专家数 | 占比 |
|---:|---:|---:|
| 1 | 8 | 3.1% |
| 8 | 57 | 22% |
| 32 | 163 | 64% |
| 128 | 252 | 98% |
| 512 | 256 | 100% |

几个真实模型的（E, K）量级（公开参数，非源码）：Mixtral 8x7B（8, 2）、Qwen3-235B-A22B（128, 8）、gpt-oss-120b（128, 4）、Llama 4 Scout（16, 1）、DeepSeek-V3（256, 8）、Kimi K2（384, 8）。E/K 越大，decode 的稀疏收益越高；但 E 越大，top-k 与专家并集的管理成本也越高。

这解释了三个现象：

1. decode 只需读 K 个专家，MoE 的“稀疏性”真正兑现；
2. prefill 在 T≈128 时已经几乎触及全部专家，MoE 退化为“读全部权重”，与 dense 模型的差别只剩 FLOPs；
3. `-ub` 一旦超过 32（CUDA offload 阈值），CPU 上的专家层会开始整层上传，prefill 吞吐骤降。因此“把 `-ub` 压到 32 以下”是一个用 prefill 速度换“不上传权重”的取舍。

### 7.3 仓库内的实测数据

`benches/dgx-spark/dgx-spark.md` 与 `benches/mac-m2-ultra/mac-m2-ultra.md` 的 `llama-batched-bench`（gpt-oss-20b MXFP4 MoE，全 GPU，`n_ubatch=2048`，B = 并行序列数）：

| TG t/s | B=1 | B=32 |
|---|---:|---:|
| DGX Spark GB10（CUDA） | 80.13 | 681.49 |
| Mac M2 Ultra（Metal） | 130.45 | 536.15 |

批处理把 TG 吞吐拉高 6–8 倍，正是因为同一份专家权重被更多 token 复用——这是 MoE 服务端“大 batch”的经济性来源；同表的 PP2048 聚合吞吐约 2.7k–4.8k t/s。

### 7.4 调优配方（按场景）

| 场景 | 建议 | 依据 |
|---|---|---|
| 模型完全放得下 | `-ngl all`、`-fa`、`-ub 2048`；不用 cache | 全 GPU 时 cache 无意义 |
| 显存差一点 | `-ngl all` + `-ncmoe N`（把放不下的层专家放 CPU）+ `--moe-cache-mib` 给剩余显存 | 小 batch 不搬权重；cache 把热专家留在显存 |
| 显存紧、RAM 够 | `-lm mlock`（或 `none`）让 host 专家 pinned；`-t` 给足；cache share 从 0 开始试 | pinned 上传全速；share 视机器而定 |
| 模型 > RAM | 保持默认 mmap + 开启 cache（自动切 direct I/O）；只指望 decode | `docs/moe-cache.md:21-35` |
| CPU-only | `-t` 给足；选 tiled/repack 友好的量化；prefill 用较大 `-ub` 提高 GEMM 效率 | repack 逐 token gemv；tiled 需 ≥8 行/专家 |
| 追求 prefill | 尽量让专家在 GPU；`-ub` 大；避免 `-ncmoe` 层过多 | 并集随 T 迅速饱和 |

经验法则：`-ncmoe` 的层数应使“GPU 显存 − KV − compute buffer”刚好容纳剩余层的专家；cache 大小从显存的 10–20% 起调，再用 `scripts/moe-cache-tune.py` 收敛。具体数字依机器与模型而异，**不要照搬**。

---

## 8. 与 vLLM / SGLang / DeepSpeed-MoE 的对比

| 维度 | llama.cpp | vLLM | SGLang | DeepSpeed-MoE |
|---|---|---|---|---|
| 专家权重 | 3D GGUF 张量，整张量一种量化 | 独立参数 + fused kernel | 同左 | 参数分片 |
| 路由执行 | 图上的普通算子链 | fused top-k + token permutation | 同左 | gate + top-k |
| 专家计算 | `MUL_MAT_ID`（gather 折进 kernel） | grouped GEMM（CUTLASS/Triton） | grouped GEMM / DeepGEMM | grouped GEMM |
| 并行 | 层切分；无 EP/all-to-all | TP/EP/DP | TP/EP/DP | EP/TP |
| 量化 | k-quant/IQ/MXFP4/NVFP4 | FP8/FP4/AWQ/GPTQ | 同左 | FP16/FP8 |
| 卸载 | CPU 专家 + 显存专家缓存 | CPU offload（有限） | 有限 | ZeRO-Offload |
| 典型场景 | 本地/单机/边缘 | 数据中心吞吐 | 数据中心低延迟 | 训练/推理 |

差异的根源是目标不同：

- vLLM/SGLang 假设**权重全在 GPU**，用 permutation + grouped GEMM 把 MoE 做成一个高效 kernel，并用 EP 把专家分散到多卡；代价是部署复杂、显存要求高。
- llama.cpp 假设**权重可能放不下**，用“权重不动、激活往返 + 显存页缓存”换取单机可用性；代价是 prefill 在卸载时受 PCIe 限制、没有 EP、路由在非 CUDA 后端是多个小 kernel。
- DeepSpeed-MoE 面向训练，有 capacity factor / token dropping；llama.cpp 推理不做丢弃，所有选中专家都必须算。

---

## 9. 限制与可改进方向

**已确认的限制**（均有源码依据）：

1. **无专家并行**：专家张量整体属于某一设备/层，没有 all-to-all；`-sm tensor` 仅部分架构/后端支持，MoE cache 直接拒绝（`src/llama-moe-cache.cpp:1054-1057`）。
2. **路由是多算子链**：除 CUDA `topk-moe` 外，top-k 是 `ARGSORT`，O(E log E)；E=1024 时开销显著。
3. **`LLAMA_MAX_EXPERTS = 1024`**，聚合用的 `cur_experts[LLAMA_MAX_EXPERTS]` 是栈上定长数组（`src/llama-graph.cpp:2806`）。当前校验保证 `K ≤ n_expert ≤ 1024`，不会触发；但未来提高上限时必须同步改这里。
4. **per-layer `n_expert_used` 与传入值可能不一致**，聚合按 `hparams.n_expert_used(il)`，warmup 依赖调用方（`2811-2830`）。
5. **缓存查找/填充仅 ≤32 token（CUDA 图内 ≤8）**；`n_copies>1`、eval callback、`-sm tensor` 都不支持缓存。
6. **量化粒度是整张量**，不能 per-expert 选类型；imatrix 对未路由专家无效。
7. **大 batch 需要整张专家张量的 compute buffer**，“按需上传”只省 PCIe，不省显存。
8. **CPU repack 路径逐 token gemv**，prefill 效率低于 tiled/GPU；SYCL 的 grouped GEMM 是例外。
9. **融合条件苛刻**：top-k 融合要求 E 是 2 的幂或 288/384/576、无 mask；共享专家融合仅单 token。

**可改进方向**（基于现状的推断）：

- 把 `ggml_internal_cache_*` 的自定义 op 推广到 Metal/Vulkan，让更多后端享受图内 lookup；
- CUDA 上引入真正的 grouped GEMM（类似 SYCL 的 device schedule），减少 tile 尾部浪费；
- 跨层专家预取（prefetch next layer 的选中专家），把 PCIe 传输与当前层计算重叠；
- 更细粒度的专家量化（per-expert type / 混合精度），以及 imatrix 对冷专家的覆盖；
- 与 speculative decoding 结合：draft 阶段的专家并集可提前预取。

---

## 10. 源码地图

| 关注点 | 文件 |
|---|---|
| MoE 图构建 | `src/llama-graph.cpp:2418-2839`（`build_moe_ffn`） |
| 图上下文字段 | `src/llama-graph.cpp:1775-1815` |
| 超参 | `src/llama-hparams.h:80-142`、`src/llama-hparams.cpp:82-97` |
| 张量命名 | `src/llama-arch.cpp:565-607`、`1230-1237` |
| 张量创建 | `src/llama-model.cpp:4252-4258` |
| 量化 | `src/llama-quant.cpp:146-150`、`599-607`、`701-705`、`825-850` |
| `MUL_MAT_ID` 定义 | `ggml/include/ggml.h:1337-1359`、`ggml/src/ggml.c:3491-3549` |
| CPU kernel | `ggml/src/ggml-cpu/ggml-cpu.c:1566-1890`、`ggml/src/ggml-cpu/repack.cpp:4783-4930`、`ggml/src/ggml-cpu/tiled/tiled.cpp:838-1243` |
| CUDA kernel | `ggml/src/ggml-cuda/ggml-cuda.cu:2341-2530`、`mmid.cu`、`mmq.cu`、`mmvq.cu`、`topk-moe.cu` |
| CUDA 融合 | `ggml/src/ggml-cuda/fusion.cu:180-300`、`1049-1085`、`2675-2695` |
| Metal | `ggml/src/ggml-metal/ggml-metal-ops.cpp:3111-3263`、`kernels/mul_mm_tensor.metal` |
| Vulkan | `ggml/src/ggml-vulkan/ggml-vulkan.cpp:9443-9465`、`17965-18010` |
| SYCL | `ggml/src/ggml-sycl/ggml-sycl.cpp:5921-6155`、`fused-gemm.hpp` |
| 专家缓存 | `src/llama-moe-cache.cpp`、`src/llama-moe-cache.h`、`ggml/src/ggml-cuda/internal-ops.cu` |
| 调度与拷贝 | `src/llama-context.cpp:3245-3336`、`ggml/src/ggml-backend.cpp:1427-1441` |
| CLI | `common/arg.cpp:2741-2783`、`common/common.h:1304-1323` |
| 文档 | `docs/moe-cache.md` |
| 测试 | `tests/test-moe-cache-ops.cpp`、`tests/test-backend-ops.cpp`（`MUL_MAT_ID_*`） |
| 基准 | `benches/dgx-spark/dgx-spark.md`、`benches/mac-m2-ultra/mac-m2-ultra.md` |

---

## 11. 参考资料

**仓库内**

- `docs/moe-cache.md`：专家缓存参数、pinned/direct I/O、调参脚本。
- `docs/ops.md:77-81`：各后端 `MUL_MAT_ID` 支持矩阵。
- `tests/test-moe-cache-ops.cpp`：缓存内部 op 的 host 参考实现与测试。
- `benches/`：gpt-oss-20b MXFP4 MoE 在 DGX Spark / M2 Ultra 的实测。

**外部（背景）**

- Shazeer et al., *Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer*, 2017.
- Lepikhin et al., *GShard*, 2020；Fedus et al., *Switch Transformers*, 2021.
- Jiang et al., *Mixtral of Experts*, 2024. <https://arxiv.org/abs/2401.04088>
- DeepSeek-AI, *DeepSeek-V3 Technical Report*, 2024. <https://arxiv.org/abs/2412.19437>
- Qwen Team, *Qwen3 Technical Report*, 2025. <https://arxiv.org/abs/2505.09388>
- Kimi Team, *Kimi K2*, 2025. <https://arxiv.org/abs/2507.20534>
- vLLM / SGLang / DeepGEMM 的 MoE 实现（grouped GEMM + EP）作为对照。

---

### 附：如何自行验证

```bash
# 1) 编译（以 CUDA 为例）
cmake -B build -DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build -j

# 2) 观察放置与 split
./build/bin/llama-cli -m model.gguf -ngl 99 -ncmoe 20 -p "hello" -n 8 -v

# 3) 基准：不同 -ncmoe / -ub
./build/bin/llama-bench -m model.gguf -ngl 99 -ncmoe 0,10,20 -ub 1,32,512 -p 512 -n 32

# 4) 专家缓存（llama-bench 尚无 --moe-cache-mib，用 server/cli）
./build/bin/llama-server -m model.gguf -ngl 99 -ncmoe 20 --moe-cache-mib 2048 -c 8192
LLAMA_MOE_CACHE_TRACE=/tmp/trace.bin ./build/bin/llama-server ...   # 记录路由，供模拟器复算

# 5) 自动调参
python3 scripts/moe-cache-tune.py -- ./build/bin/llama-server -m model.gguf -ncmoe 20 -c 16384
```

> 注意：`llama-bench` 支持 `-ncmoe`（`tools/llama-bench/llama-bench.cpp:702-708`），但**不支持** `--moe-cache-mib`；缓存参数目前只在 `llama-cli/llama-server` 路径生效。

<style>
/* 侧边目录：长标识符（build_moe_ffn / MUL_MAT_ID）不要从中间断开 */
#content-side, #content-side li, #content-side a {
  word-break: normal;
  overflow-wrap: break-word;
  hyphens: none;
}
</style>
