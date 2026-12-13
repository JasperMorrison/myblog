---
layout: post
title: "llama.cpp Hexagon 后端的 KV-Cache：从分块映射到 Flash Attention 数据流"
categories: "AI"
tags: llama.cpp Hexagon NPU KV-Cache FlashAttention AI生成
author: Jasper
---

{::options toc_levels="2..2" /}

* content
{:toc}

上一篇拆了 Hexagon 后端的通信、推理流程与算子映射（[llama.cpp Hexagon 后端剖析](/2026/12/13/llama-cpp-hexagon-backend/)）。这一篇只盯一件事：KV-Cache。它在 llama.cpp 里是什么形态、被放到 NPU 的哪块内存、怎么分块和映射、怎么写进去、又怎么被 Flash Attention 读出来。结论可能有点反直觉：**Hexagon 后端并没有“自己的 KV-Cache 管理”，它只负责给这套通用结构挑一块能用的内存，并提供两个能跑得动的算子**——理解了这一点，很多“为什么长上下文这么贵”“为什么 q4_0 的 KV 不能用”的问题就都有答案了。



> **AI 生成说明**：本文由 AI 根据公开资料整理生成；数据与结论请以原始论文和实测为准。

## 0. 结论速览

1. **KV-Cache 是普通的 llama.cpp 张量**：每层一对 `cache_k_lN` / `cache_v_lN`，形状 `[n_embd_k_gqa, kv_size, n_stream]`，分配到该层所在 HTP session 的 buffer type 上。
2. **它住在 NPU 可见的共享 DDR（RPCMEM）里，不在 VTCM**。VTCM 只做 K/V block 的流式暂存，cache 本体长期驻留 DDR。
3. **写入是 `SET_ROWS`**：按 slot 索引散写，量化（F32→Q8_0）在 NPU 内核里完成；**读取是 `FLASH_ATTN_EXT`**：按 `Bc`（64 的倍数）行一块 DMA 进 VTCM，HMX/HVX 算 QKᵀ 与 PV。
4. **类型被卡死**：K/V 只接受 **F16 或 Q8_0**，mask 必须 F16；`fused_kv_rows`（行列表注意力）在 HTP 上会被自动关闭。
5. **真正的瓶颈是 3.125 GiB 的 32 位 IOVA 窗口**，而 KV 永远走 32 位映射（权重在 v81+ 可以走 64 位），所以长上下文下 KV 是窗口的主要占用者。
6. **KV 越大，batch 越碎**：每个 opbatch 有批内 vmem 预算，KV 块几乎每个注意力 batch 都在场，它会挤掉权重 buffer 的位置，导致更频繁的 flush。

## 1. 边界：语义在上层，后端只管搬运

### 1.1 张量长什么样

`llama_kv_cache` 为每个有 KV 的层创建一对 3D 张量（`src/llama-kv-cache.cpp:208-250`）：

```cpp
k = ggml_new_tensor_3d(ctx, type_k, n_embd_k_gqa, kv_size, n_stream);
v = ggml_new_tensor_3d(ctx, type_v, n_embd_v_gqa, kv_size, n_stream);
// 名字：cache_k_l{il} / cache_v_l{il}
```

| 维度 | 含义 |
|---|---|
| `ne[0] = n_embd_k_gqa` | 该层所有 KV head 的 K 宽（`n_embd_head_k × n_head_kv`），一行就是一次 token 的 K |
| `ne[1] = kv_size` | cell 数量，即 `-c` 换算出来的槽位数 |
| `ne[2] = n_stream` | `kv_unified ? 1 : n_seq_max`，每个 stream 是同一块 cache 上的一个 2D view |

配套的还有 `llama_kv_cells`：记录每个 cell 的 position、属于哪些 seq、是否为空。**cell 只是逻辑编号，物理位置就是 `ne[1]` 上的下标**，所以写入天然是“按索引散写”，不要求连续。

另有一个容易忽略的开关：`v_trans = !flash_attn`（`src/llama-model.cpp:3228`）。开 FA 时 V 按 head 行连续存放；不开 FA 时 V 会按“每个 head 的 `kv_size × head_dim` 转置”存放，以便走 `mul_mat(Vᵀ, P)`。**Hexagon 上只有前一种布局能被 FA 内核高效读取**，所以“开不开 FA”直接决定了 KV 的物理布局。

### 1.2 谁决定它在哪个设备上

```cpp
// src/llama-kv-cache.cpp:214-221
ggml_backend_buffer_type_t buft = ggml_backend_cpu_buffer_type();
if (offload) {                       // cparams.offload_kqv，默认 true
    auto * dev = model.dev_layer(il);
    buft = ggml_backend_dev_buffer_type(dev);   // → HTP0 的 buffer type
}
```

即 **`-ngl` 把层放到哪个 HTP session，该层的 KV 就在哪个 session 的 buffer 里**；`-nkvo` 则把 KV 放回 CPU 内存，注意力也随之退回 CPU。这一点在多设备章节会展开。

### 1.3 HTP 只接管三件事

| 职责 | 实现位置 |
|---|---|
| 给 KV 找一块 NPU 能访问的内存，并映射进 session | host 侧的 buffer/buft + `fastrpc_mmap` |
| 把 K/V 写进 cache | `HTP_OP_SET_ROWS` 内核 |
| 从 cache 里读 K/V 做注意力 | `HTP_OP_FLASH_ATTN_EXT` 内核 |

除此之外的 cell 分配、淘汰、state 序列化，全部由 llama.cpp 通用代码完成。

## 2. 放在哪里：分配、映射与 3.125 GiB 窗口

[![KV-Cache 从 ggml 张量到 NPU 地址空间](/images/AI/hexagon_kv_layout.svg)](/images/AI/hexagon_kv_layout.svg)

*图 1：张量 → 按层装箱 → rpcmem 块 → session IOVA（点击查看原图）*

### 2.1 按层聚合的分块计划

KV 的分配走 `ggml_backend_alloc_ctx_tensors_from_buft()`（`src/llama-memory.cpp:73-87` → `ggml/src/ggml-alloc.c:1139-1151`），最终落到 Hexagon 自定义的 `alloc_buffer_n`：`ggml_backend_hexagon_alloc_buffer_n_plan()`（`ggml-hexagon.cpp:1082-1163`）。

规则很朴素：

- **unit = 同一层的所有 KV 张量**（按名字 `cache_*_lN` 识别，K 和 V 合并成一个 unit，`ggml-hexagon.cpp:1057-1079`）；
- 依次把 unit 装进 buffer，直到 `opt_mbuf_static`（默认 **1 GiB**，`ggml-hexagon.cpp:134`）；
- 装不下就开新 buffer；最后按容量降序排列；
- 多块时用 `ggml_backend_multi_buffer_alloc_buffer()` 包成一个逻辑 buffer 返回。

为什么这么设计？

1. **同一层的 K 和 V 在 FA 里一起用**，放同一块能提高局部性、减少映射项；
2. 一次 FastRPC 映射是一段连续 IOVA，**单块太大容易直接撞上 `max_vmem` 检查**（`ggml-hexagon.cpp:954-962`），1 GiB 是个折中；
3. 分块让“部分映射/回收”成为可能，也给多设备 clone 留了粒度。

几个容易忽略的细节：

- buffer type 的对齐是 **128 B**（`ggml-hexagon.cpp:990-992`）；
- 底层 `ggml_hexagon_shared_buffer` 会把大小按 4 KB 向上取整并追加 **4 KB guard page**（HVX 尾部全宽向量 load 不越界）；v81+ 开 DMA64 时再按 **2 MiB** 对齐（`ggml-hexagon.cpp:552-566`）；
- `get_alloc_size()` 对“看起来像权重”的张量会按 tiling 尺寸计费（`ggml-hexagon.cpp:995-1005`）。KV 张量刚好满足条件（3D 连续、`ne[3]==1`、类型在可 tiling 列表），所以**日志里的 KV buffer size 会比理论值略大**——它把 `ne[1]` 向上取整到了 32 行。

### 2.2 映射：延迟映射 + 64 槽滑动窗口

```text
KV 张量 → 子 buffer（rpcmem，DMA-BUF fd）→ fastrpc_mmap(fd, size) → session IOVA
```

- 每个 buffer 首次被某个 op 引用时登记（`enqueue_op()` 里的 `register_tensor`，`ggml-hexagon.cpp:2030-2050`），在 `flush_batch()` 前统一 `mmap_buffers()`：**未映射的按 size 降序映射**（`ggml-hexagon.cpp:2167-2200`），降低碎片。
- 默认标志是 `FASTRPC_MAP_FD_DELAYED`：先登记，真正访问时再由 DSP 建立页表。
- DSP 侧 `prep_op_bufs()`（`htp/main.c:1187-1259`）维护最多 **64 个映射槽**（`HTP_MAX_MMAPS=64`）：
  - 先复用本 batch 已映射的 fd；
  - 若“已映射 vmem + 本 batch 新增”超过 `max_vmem`，**丢弃本 batch 未用到的非 extended 映射**；
  - 还有失败就整段丢掉 32 位映射再重映射（defrag）。

所以真实行为是：**KV 块在 host 侧一次映射、长期有效；DSP 侧在窗口允许时保持驻留**（FA/SET_ROWS 每层都会引用它），而**权重是流式换入换出**的。官方文档里“pinned buffers such as KV cache remain mapped”说的就是这个效果（`docs/backend/snapdragon/developer.md:46`）。

### 2.3 为什么 KV 永远在 32 位地址

`register_tensor` 里只有一种情况会把 buffer 标记成 `extended`（64 位 DMA）：

```cpp
if (ggml_backend_buffer_get_usage(t->buffer) == GGML_BACKEND_BUFFER_USAGE_WEIGHTS) {
    sbuf->extended = opt_dma64;
}
```

KV buffer 的 usage 是 `ANY`，**永远不会 extended**。于是：

- 权重在 v81+ 可以用 extended 映射（`GGML_HEXAGON_DMA64`），地址可超出 32 位窗口；
- KV、compute buffer、host buffer 都只能落在 3.125 GiB 里；
- 上下文一长，KV 就是那个“把窗口吃满”的角色。

这也解释了为什么官方长上下文示例要配 `-ctk q8_0 -ctv q8_0`：不是精度偏好，而是容量和带宽都减半（`README.md:248`）。

### 2.4 批内 vmem 预算：KV 越大，batch 越碎

`ggml_hexagon_opbatch::fit_tensors()`（`ggml-hexagon.cpp:1616-1655`）在把一个 op 加进 batch 前会估算：**该批涉及的所有不同 buffer 的 size 之和**不能超过 `b_vmem_max = max_vmem`，同时 buffer 数不能超过 64（`HTP_OP_MAX_BUFS`）。

KV 块在几乎每个注意力 batch 里都在场，于是它先把预算吃掉一大块，剩下的才留给权重 buffer。**KV 越大，单个 batch 能装的层越少，flush 次数越多**——这是长上下文吞吐下降的一个隐性原因，通常表现为 `GGML_HEXAGON_VERBOSE=1` 日志里 batch 变多、每批 op 数变少。

### 2.5 生命周期与零拷贝

释放路径很直白：`free_buffer()` → 从 session 集合移除 → `unclone_buffer()`（多设备时逐个会话解除）→ `munmap()` → `rpcmem_free`（引用计数归零，`ggml-hexagon.cpp:663-668`）。

有意思的是**零拷贝的副作用**：

- `ggml_backend_hexagon_buffer_get/set_tensor` 就是 `memcpy`（`ggml-hexagon.cpp:687-733`）；
- 所以 `llama_state_seq_save/load`（KV 序列化）、`kv_cache_clear`、context shift 的 RoPE 都能直接操作这块内存，**没有 GPU 式的 D2H/H2D 往返**；
- 代价是 host 写 KV 前要处理异步：`set_tensor` 会先 `flush_sync()`，`get_tensor` 不 flush，依赖调用方 synchronize。

### 2.6 容量失败模式

分配时只检查**单块**是否超过 `max_vmem`（`ggml-hexagon.cpp:954-962`），**不检查所有块的总和**。所以 KV 总量超出窗口时，错误不会在 `llama_kv_cache` 分配阶段出现，而是在首次映射/执行时以 `fastrpc_mmap failed ... possibly out of IOVA space, try --no-host` 的形式爆出来。

排查顺序建议：确认 KV 总量（日志里 `size = ... MiB`）→ 减 `-c` → 上 `q8_0` → 层切分到多个 session → `--no-host` 释放 host buffer 占用。

## 3. 怎么写：按 slot 索引散写

[![SET_ROWS 写入路径](/images/AI/hexagon_kv_write.svg)](/images/AI/hexagon_kv_write.svg)

*图 2：激活 → VTCM 行暂存 → 转换/量化 → 写回 cache 的指定 slot（点击查看原图）*

### 3.1 图里的两行代码

写入对应的算子就是 `SET_ROWS`（HTP 侧 `HTP_OP_SET_ROWS`）。

```cpp
// src/llama-kv-cache.cpp:1497-1531
k_cur = ggml_view_2d(ctx, k_cur, n_embd_gqa, n_tokens, k_cur->nb[2], 0);
return ggml_set_rows(ctx, k, k_cur, k_idxs);   // k_idxs: 每 token 的 slot 号
```

V 在 FA 模式下完全相同（`v_trans=false`）；在非 FA 模式下则是把 V 摊平成 `[1, n_elems]` 后按元素散写（`llama-kv-cache.cpp:1532-1596`）。

### 3.2 NPU 侧的流水线

`op_set_rows()`（`htp/set-rows-ops.c`）：

1. **任务粒度 = 一个 token 一行**（`total_tasks = src0->ne[1]`）；
2. 每行：`DMA in`（activation → VTCM，128 B 对齐）→ 转换/量化 → `DMA out`（写到 `dst + idx*nb1`）；
3. 转换函数按 (dst, src) 类型组合选择：`hvx_copy_*`、`hvx_quantize_row_q8_0_f32/f16`；
4. 索引越界（`idx >= ne1`）直接不写，等效丢弃 padding token；
5. `n_hvx = min(当前 HVX 线程数, 行数)`（`htp-kparams.cpp:2258`）。

**量化 KV 就是在这里完成的**：`-ctk q8_0` 时 dst 就是 Q8_0 cache，NPU 在写入时按 32 元素块算 scale 并量化，主机完全不参与。这也意味着量化误差发生在“入 cache 的那一刻”，后续读取不再有损。

### 3.3 支持矩阵

`htp_kparams_solve_set_rows()`（`htp-kparams.cpp:2238-2270`）：

| 项 | 允许 |
|---|---|
| dst（cache）类型 | `F32` / `F16` / `Q8_0` |
| src（激活）类型 | `F32` / `F16` |
| 索引类型 | `I32` / `I64` |
| Q8_0 dst | `ne0 >= 32` |
| 其它 | VTCM layout 必须放得下 |

**Q4_0 / Q5_x 的 KV 在 HTP 上写不进去**，会退回 CPU。很多“q4 KV 精度更好、更省内存”的经验在 Hexagon 上不成立。

### 3.4 decode 与 prefill 的差别

- decode（1 token）：只有 1 个任务，单 HVX 线程写一整行（K 行 512–4096 个元素），是纯带宽操作；
- prefill（n token）：按 token 并行，n_hvx 个线程同时散写 n 行，slot 不连续也不影响；
- 两种情况下 SET_ROWS 都和后面的 FA 是**两个独立 op**：KV 必须先落到 DDR，再被注意力读回。没有“本 ubatch 的 K/V 直接参与注意力”的融合路径（见第 7 节）。

## 4. 怎么读：块流式注意力

[![FLASH_ATTN_EXT 读取路径](/images/AI/hexagon_kv_read.svg)](/images/AI/hexagon_kv_read.svg)

*图 3：mask 扫描 → 活跃块列表 → DDR→VTCM 双缓冲 → HMX 计算（点击查看原图）*

### 4.1 三层循环

读取对应的算子是 `FLASH_ATTN_EXT`（HTP 侧 `HTP_OP_FLASH_ATTN_EXT`），它的输入直接指向 cache 张量。

```
for q_block in ...:                            # Q 方向切块（Br），跨 HVX 线程并行
  load Q → VTCM
  for kv_head in [kv_head_min, kv_head_max):     # GQA：一个 KV head 服务多个 Q head
    for kv_block in active_blocks:               # KV 方向切块（Bc）
      DMA K/V 的 Bc 行 → VTCM 双缓冲
      (Q8_0 → F16 反量化 / W8A8 重排) + interleave 成 HMX tile
      S = QKᵀ（HMX FP16 或 int8）
      online softmax（减 max、exp2、累加 l）
      O += P·V（HMX）
    O 归一化写回
```

K/V 的地址是直接按 cache 的 stride 算的（`htp/flash-attn-ops.c:4692-4701`）：

```c
k_src = k->data + blk*Bc*k->nb[1] + kv_head*k->nb[2];
dma_queue_push(..., vtcm_k_fp16[buf], k_src, size_k_row_padded, k->nb[1], size_k_row, rows);
```

注意 `size_k_row_padded` 是 VTCM staging 的行宽（128 B 对齐），`k->nb[1]` 才是 DDR 上的真实行距。Q8_0 时 `nb[1] = (n_embd_k_gqa/32)×34`，单次 DMA 只取其中该 head 的 `(head_dim/32)×34` 字节；两者都不要求是 128 的倍数，DMA 按 stride 跳着取即可。

### 4.2 分块大小怎么定

`hmx_fa_find_chunk_size()`（`htp/flash-attn-ops.h:514-620`）在 VTCM 预算内枚举 `(Br, Bc)` 组合，用一组 profiling 标定的代价系数选最优：`Bc` 必须是 64 的倍数；能流水时保证块数不少于 `FA_MIN_KV_BLOCKS`；小 Q、短 SWA 场景把 `Bc` 封顶 256 以便更细的块跳过。

硬上限是 `FA_MAX_KV_BLOCKS = 1024`（`flash-attn-ops.h:203`）。`n_kv_blocks = ceil(kv_size / Bc)` 超过这个数，FA 直接不被支持、退回 CPU——极长上下文会在没有明显报错的情况下掉进这个坑，只能靠 `Bc` 变大或降 `-c`。

### 4.3 量化 KV 的读取

两条路径，都**没有“整块 cache 反量化”的额外一遍**：

- **HMX FP16**：DMA 进来的 Q8_0 行在 VTCM 里用 `fa_k_dequant_interleave_q8_0()` 边反量化边转成 HMX tile（`flash-attn-ops.c:1658-1750`）；
- **W8A8**：`fa_w8a8_k_prep_thread()` 直接把 Q8_0 行重排成 int8 tile + per-column scale，QKᵀ 用整数 HMX（`flash-attn-ops.c:1751-1810`）。

所以 Q8_0 KV 省的不只是容量，还有 DDR 带宽；代价是多一点 HVX 预处理。

### 4.4 mask 扫描与块跳过

FA 读的是**整块 cache**（`k->ne[1]` 是分配出的 `kv_size`），但不会真的算完：`fa_scan_active_blocks()`（`flash-attn-ops.c:421-500`）先把 mask 行扫一遍，整块全 `-inf` 的 KV block 直接不进 `active_blocks`。

这让三类“空洞”都不花钱：

- 还没用到的 cell（causal mask 之后的列）；
- SWA 窗口之外的列；
- 稀疏注意力（top-k mask）选不中的列。

mask 本身是 F16、大小 `[kv_size, n_tokens]`，对 decode（1 token）来说只有几十 KB，相对 KV 的读取量可以忽略。

### 4.5 约束

`htp_kparams_solve_flash_attn()`（`htp-kparams.cpp:329-545`）：

| 项 | 允许/要求 |
|---|---|
| Q | `F16` / `F32` |
| **K / V** | **`F16` / `Q8_0`** |
| mask | 必须 `F16`，可广播（`ne[2]==1`） |
| K/V 行列表 `src[5]` | **不支持** |
| bias | 仅 indexed bias；dense bias 不支持 |
| sinks | `F32` |
| dst | `F32` / `F16` |
| 其它 | VTCM 预算、`n_kv_blocks <= 1024`、HVX 路径 `n_head <= 512` |

顺带一提，HTP 会忽略 `n_kv_max` 这个稀疏提示（llama.cpp 给其他后端优化 mask 用的），它用自己的块扫描，结果一致。

## 5. 多设备：同一份 KV 的三种切法

[![行切分下的 KV 共享](/images/AI/hexagon_kv_mdev.svg)](/images/AI/hexagon_kv_mdev.svg)

*图 4：mdev 模式下，多个 session 映射同一块 KV，写按行分、读按 head 分（点击查看原图）*

### 5.1 行切分（`HTP0[0-1]`）

一组物理核在**后端内部**组成一个逻辑设备，对 llama.cpp 仍是一个 device。KV 的处理是：

- **同一块物理内存被 clone 到每个子 session**：`clone_buffer()` 用同一个 `mem`/fd 构造 shared_buffer 再 `fastrpc_mmap`（`ggml-hexagon.cpp:2204-2222`），不复制数据；
- `SET_ROWS` 按行区间切给各核（`set-rows-ops.c:251`）；
- FA 的切分按优先级（`flash-attn-ops.c:4819-4860`）：
  1. `TEAM_SPLIT`：`n_kv_heads < 核数` 时，若干核组成 team 共享 KV head，team 内再切 Q block；
  2. `HEAD_SPLIT`：`n_kv_heads % 核数 == 0` 时每核只读自己那几个 KV head（带宽随核数下降）；
  3. 否则按 Q block 切——**每个核都要读全部 KV**，最差。

正确性靠 `proc_op_req()` 在**每个 op 之前**调用 `htp_mdev_group_barrier()`（`htp/main.c:1319-1324`）：所有核写完自己那段 KV，才允许任何核开始 FA。

### 5.2 层切分（`HTP0:0,HTP0:1,…`）

每层只在一个 session 上，KV 天然按层分片；各 session 各有 3.125 GiB 窗口，是最直接的“KV 扩容”手段。README 里 GPT-OSS-20B 的 4 会话例子就是这种用法。

### 5.3 张量切分（`--split-mode tensor`）

权重按 head 切，`n_head` 变小 → **每台设备只持有自己那几个 head 的 KV**，容量按设备均摊。跨物理核，注意 attention 部分不走 allreduce（每个 head 独立），allreduce 只发生在 matmul 的输出上。

### 5.4 一张表

| 模式 | KV 放哪 | 容量 | 适合 |
|---|---|---|---|
| 单 session | 一个窗口 | ≤ ~3.1 GiB（含权重） | 小模型/短上下文 |
| 层切分 | 每 session 存自己层的 KV | 线性扩展 | 大模型、长上下文 |
| 张量切分 | 每设备存自己 head 的 KV | 按设备均摊 | 多物理核、要并行 |
| 行切分 | 多核共享同一份 KV | 不扩展 | 单模型提速，KV 带宽按 head 分 |

## 6. 量化 KV 与 rotation

`-ctk q8_0` 时 llama.cpp 默认还会开 **attention rotation**（`src/llama-kv-cache.cpp:300-345`）：

- 条件：KV 是量化类型，且 `n_embd_head_k % 64 == 0`（V 同理）；
- 做法：K 入 cache 前，Q 和 K 同乘一个 Hadamard 正交矩阵（点积不变，但把离群值摊平）；V 也旋转后入 cache，注意力输出再乘回来；
- 实现就是普通的 `ggml_mul_mat(rot, x)`（`src/llama-impl.h:57-79`），矩阵只有 64×64，放在同一 buft 的独立 buffer 里（`init_rotation()`，`llama-kv-cache.cpp:376-420`），在 HTP 上由 matmul 路径承接；
- 关掉：`LLAMA_ATTN_ROT_DISABLE=1`。

对 Hexagon 的意义：Q8_0 的精度损失被 rotation 抵消了一部分，所以官方示例才敢直接 `-ctk q8_0 -ctv q8_0`。如果发现量化 KV 后模型“变傻”，先确认 rotation 没被 `LLAMA_ATTN_ROT_DISABLE` 或 `llama_model_set_attn_rot(false)` 关掉，再考虑换 F16。

## 7. 自动避坑：两个“探测-降级”机制

**① `fused_kv_rows` 在 HTP 上自动关闭。** llama.cpp 的新优化是让 FA 直接吃“本 ubatch 的 K/V 行列表”（`ggml_flash_attn_ext_rows`，张量在 `src[5]`），省掉“先写 cache 再读 cache”。HTP 的 FA 明确拒绝 `src[5]`，于是 `resolve_fused_ops()` 的探测会把 `cparams.fused_kv_rows` 置 false，并打印：

```text
llama_context: layer 0 is assigned to device HTP0 but Flash Attention over K/V rows
               is assigned to device CPU (usually due to missing support)
```

（`src/llama-context.cpp:113-135`、`:721-726`。）

这意味着 **HTP 上永远要付“KV 写回 DDR 再读出来”的往返**。对 decode 影响不大（KV 本来就要更新），对 prefill 是实打实多一遍读写。

**② FA 自动使能。** `auto_fa` 探测到设备支持 FA 就打开（`llama-context.cpp:745-748`），所以通常不用显式 `-fa on`。如果日志里看到 FA 被分到 CPU，基本就是第 4.5 节的某条约束没满足（KV 类型、mask、VTCM、块数），性能会断崖式下跌。

## 8. 特殊缓存：SWA、DSA、DSV4 与循环状态

| 缓存 | llama.cpp 侧 | HTP 侧 |
|---|---|---|
| iSWA 滑窗 | base + swa 两套 cache | 两套 HTP buffer；FA 用 mask 块跳过 |
| DSA / lightning indexer | 独立的 indexer K cache | `HTP_OP_LIGHTNING_INDEXER`、`HTP_OP_TOP_K_MASK` |
| DSV4 | compressor/CSA/HCA 状态张量 | `HTP_OP_DSV4_HC_PRE/POST/COMB` |
| 循环/SSM | `llama_memory_recurrent` 状态 | `HTP_OP_SSM_CONV` / `HTP_OP_SSM_SCAN` / `HTP_OP_GATED_DELTA_NET` |
| MLA | 没有 V cache | 只处理 K cache |

它们和标准 KV 共用同一套分配/映射机制（同样的 buft、同样的按层装箱），只是算子不同。所以“KV 在 IOVA 窗口里”的结论对这些模型同样成立，只是“KV”换成了状态张量。

## 9. 调优与排错

### 9.1 旋钮

| 旋钮 | 作用 |
|---|---|
| `-ctk q8_0 -ctv q8_0` | KV 容量/带宽约减半，HTP 全链路支持 |
| `-fa on/auto` | HTP 上应保持开启，否则注意力退回 CPU |
| `-nkvo` | KV 放 CPU，省 IOVA，但 FA 也在 CPU |
| `--no-host` | 释放 host buffer 占用的 IOVA，给 KV 腾地 |
| `GGML_HEXAGON_MBUF=dyn,static,total` | `static` 控制 KV/权重分块上限（默认 1G） |
| `GGML_HEXAGON_VMEM=<size>` | 覆盖 3.125 GiB 窗口 |
| `GGML_HEXAGON_FA_SELECT=0..3` | 3=W8A8→F16 HMX→HVX（默认），0=不用 FA |
| `GGML_HEXAGON_FA_SPLIT=0/1` | 多核 head/team split 开关 |
| `GGML_HEXAGON_DEVICES=…` | 层切分/行切分，分摊 KV |
| `--split-mode tensor` | 按 head 分片，KV 均摊 |
| `GGML_HEXAGON_OPFILTER=FLASH_ATTN_EXT` | 只用于对比测试，生产别开 |

### 9.2 日志

```text
llama_kv_cache: HTP0 KV buffer size =  xxx MiB        # 分块后每块大小（可能不止一条）
llama_kv_cache: size = xxx MiB (n cells, L layers, 1/1 seqs), K (q8_0): … V (q8_0): …
load_tensors:   HTP0 model buffer size  = …
ggml-hex: HTP0 op batching: n-bufs 64 n-tensors … vmem …
```

- 第一条给出的是**实际分配**（含对齐/tiling padding），第二条才是理论值；
- 两条差距过大，说明 `ne[1]` 被 padding 到 32 的倍数，通常只在 kv_size 很小时明显。

### 9.3 三个常见坑

1. **`-ctk q4_0` 想省内存** → `SET_ROWS` 不支持，直接退回 CPU，比不省还慢；
2. **`--hex-opfilter FLASH_ATTN_EXT` 做 A/B** → KV 还在 HTP、注意力在 CPU，测出来的是“最坏情况”；
3. **上下文很长时突然变慢（例如 64K 上下）** → 多半是 `n_kv_blocks` 超限，FA 退回 CPU；降 `-c`，或等 `Bc` 变大后重新试。

## 10. 设计取舍

1. **不自己做 KV 管理，是刻意的。** KV 的语义（cell、多序列、SWA、state 序列化）极其复杂且演进快；后端只提供“一块能访问的内存 + 两个算子”，把复杂度留在上层，代价是后端要额外处理“布局/类型不支持”的降级。
2. **1 GiB 分块 + 64 个映射槽，是为 32 位窗口设计的。** 它让“KV 比窗口大”变成“部分驻留 + 换页”，而不是直接失败；但也带来批内预算和映射碎片的复杂度。
3. **KV 不走 64 位 DMA，是当前实现的一个硬限制。** 权重可以 extended，KV 不行；这直接决定了长上下文在单 session 上的天花板。
4. **块流式 + 双缓冲 + mask 跳过，是 DDR 带宽受限下的必然选择。** 把“读多少”从 `kv_size` 降到“活跃块”，是 SWA/稀疏注意力能在 NPU 上跑起来的前提。
5. **没有 fused rows，是多出来的一遍往返。** 这是后端与上层优化不同步的地方，也是未来最值得补的一块。

## 11. 参考与代码索引

| 主题 | 位置 |
|---|---|
| KV 张量 / buft / 日志 | `src/llama-kv-cache.cpp:208-291` |
| `cpy_k` / `cpy_v` | `src/llama-kv-cache.cpp:1497-1596` |
| KV shift（原地 RoPE） | `src/llama-kv-cache.cpp:2280-2335` |
| rotation | `src/llama-kv-cache.cpp:300-420` |
| 分配入口 | `src/llama-memory.cpp:73-113`、`ggml/src/ggml-alloc.c:1139-1151` |
| 分块/映射/批预算 | `ggml/src/ggml-hexagon/ggml-hexagon.cpp:950-1290`、`:1980-2260` |
| op 支持判定 | `ggml/src/ggml-hexagon/ggml-hexagon.cpp:3308-3342` |
| FA kparams / 约束 | `ggml/src/ggml-hexagon/htp-kparams.cpp:329-545` |
| SET_ROWS 内核 | `ggml/src/ggml-hexagon/htp/set-rows-ops.c` |
| FA 内核 | `ggml/src/ggml-hexagon/htp/flash-attn-ops.c:4692-4714`、`:4819-4860` |
| DSP 映射滑动窗口 | `ggml/src/ggml-hexagon/htp/main.c:1129-1259` |
| 官方文档 | `docs/backend/snapdragon/README.md`、`developer.md` |
| 上游 | `ggml-org/llama.cpp`，commit `6790357` |
| 姊妹篇 | [llama.cpp Hexagon 后端剖析](/2026/12/13/llama-cpp-hexagon-backend/) |
