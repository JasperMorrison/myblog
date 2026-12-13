---
layout: post
title: "llama.cpp 多模态架构：mtmd 在“外”、libllama 在“内”的分层设计"
categories: "AI"
tags: llama.cpp 多模态 libmtmd mtmd mmproj 架构分析 AI生成
author: Jasper
---

{::options toc_levels="2..2" /}

* content
{:toc}

llama.cpp 从 2023 年的 LLaVA 支持起步，如今已经能把图像、音频、视频喂给语言模型，甚至能直接生成语音。这套能力并不在 `libllama` 里，而是被拆成了一个独立子工程 `libmtmd`。本文基于 `tools/mtmd/` 约 3.6 万行源码（commit `6790357`），回答四个问题：多模态到底“挂”在哪一层？mmproj 里装了什么？一次图文/语音请求在代码里怎么流动？为什么这套架构能把模型扩到上百个 projector 还不崩？

> **AI 生成说明**：本文由 AI 根据公开资料整理生成；数据与结论请以原始论文和实测为准。




## 0. 结论速览



1. **多模态不是“改 libllama”，而是“在外面套一层”**。`libmtmd` 只做一件事：把图像/音频/视频编码成文本模型能吃的 embedding，交给 `libllama`。`libllama` 始终只认 token 和 embedding，对“这段输入是像素还是音频”一无所知。
2. **两个 GGUF 是硬约定**：普通文本模型 + **mmproj**（多模态投影器）。mmproj 里装着视觉/音频编码器、投影层，甚至 TTS 的声码器；没有它，文本模型完全不具备多模态能力。
3. **运行时是 chunk 驱动的**。`mtmd_bitmap → 预处理 → mtmd_input_chunk(text/image/audio) → mtmd_encode → embedding → llama_decode`。文本与媒体 chunk 交错排列、连续同类型文本自动合并。
4. **内外之间只有一道口子**：`float* embedding + 每 token 的 pos`。这是全篇最重要的一句话——多模态的“外环”与主链路的“内环”在 `llama_decode` 处汇合，除此之外互不侵入。
5. **上百个模型共用一套骨架**。`projector_type` 注册表（枚举约 205 个符号）+ `mtmd_get_graph_builder()` 工厂 + `models/*.cpp`（74 个文件）承担模型差异；`mtmd-model.cpp` 负责 GGUF 元数据与张量名映射。
6. **三种模态各自一套“模型 + 计算上下文”**：`mtmd_models{v, a, gen_a}`，共享一个 ggml 后端与 scheduler。Gemma4、LFM3-Omni 这类“边看边听”的模型，就是视觉与音频两个 projector 拼起来的。
7. **工程上三条硬约束**：warmup 必须预留最坏图（运行期禁止隐式 realloc）；ViT 的非因果注意力要求整段媒体 embedding 落在同一个 micro-batch；mmproj 输出宽度必须等于文本模型 `n_embd`。
8. **能力边界已从“理解”扩到“生成”**：图像/视频/音频输入、流式 ASR、全双工对话，以及 Qwen3-TTS、Kokoro、Zonos3、YuE2、VoxCPM2 等 TTS/音乐生成，走的是“backbone → 声学细节 → 波形”的三阶段管线。

## 1. 版本与规模：先看数字

| 维度 | 数据 |
|---|---|
| 提交 | `6790357`（2026-12-12） |
| `tools/mtmd/` 代码 | 约 35.9k 行 |
| 主要文件 | `mtmd.cpp` 6960 行、`mtmd-model.cpp` 5474、`mtmd-helper-gen.cpp` 5782、`mtmd-subcontext.cpp` 3537、`mtmd-audio.cpp` 2520、`mtmd-image.cpp` 2317、`mtmd-graph.cpp` 1196 |
| 模型 graph | `tools/mtmd/models/*.cpp` 共 74 个文件 |
| projector 类型 | `mtmd-impl.h` 中约 205 个 `PROJECTOR_TYPE_*` 符号 |
| 模态 | vision / audio / gen-audio 三种 |

```
tools/mtmd/
├── mtmd.h / mtmd.cpp              # 公共 C API + mtmd_context + tokenizer + 编码入口
├── mtmd-model.h / mtmd-model.cpp  # hparams / 权重 / GGUF 解析与 load_*()
├── mtmd-subcontext.h / .cpp       # backends、scheduler、warmup、encode()
├── mtmd-graph.h / .cpp            # 图基类 + ViT/attn 构件 + graph 工厂分派
├── mtmd-image.h / .cpp            # 图像预处理（fixed-size / llava-uhd / 动态分辨率…）
├── mtmd-audio.h / .cpp            # mel、重采样、各类音频预处理器
├── mtmd-helper.h / .cpp           # 文件解码、llama_batch 管理、eval chunks、视频
├── mtmd-helper-gen.cpp            # 音频生成（TTS）状态机
├── models/*.cpp                   # 每个 projector/模型族的 ggml 图
└── README.md / README-dev.md      # 用户文档 / 开发者文档
```

## 2. 总体分层：谁在外、谁在内

先看总框架图：A 部分是分层调用关系，B 部分是一次请求的主链路。

[![llama.cpp 多模态总框架](/images/AI/llama-cpp-multimodal-overview.svg)](/images/AI/llama-cpp-multimodal-overview.svg)

*图 2-1：llama.cpp 多模态总框架。A 部分标出 libmtmd 在“外”、libllama 在“内”，橙色虚线是主链路边界；B 部分是一次请求里媒体走外环、文本走内环，在 `llama_decode` 汇合。点击图片可看原始尺寸。*

自下而上只有四层：

```
应用层   llama-server / llama-cli / llama-mtmd-cli / llama-tts
           │  /v1/chat/completions；--image/--audio/--video
集成层   common/chat、server-common.cpp、server-context.cpp
           │  process_mtmd_prompt / tokenize_chat_prompt / server_tokens(chunks)
多模态层 libmtmd（tools/mtmd）—— 在“外”
           │  mtmd_context → models{v,a,gen_a} + backends + subcontexts
           │  预处理 · chunk 规划 · 图构建 · 编码
           ▼
推理后端 libllama（主链路）—— 在“内”
           │  llama_decode / llama_process → logits / KV cache
           ▼
共用底座 ggml（backend / scheduler / kernel）
```

**“外”的职责**：读文件、解码图片/音频、切分与缩放、生成 chunk、跑编码器图、产出 embedding、给出每个 token 的位置语义。

**“内”的职责**：接收 token 批或 embedding 批，跑 decoder，维护 KV cache，采样出下一个 token。

两侧之间唯一的数据交换是：

```c
// 外环产出
float * mtmd_get_output_embd(mtmd_context * ctx);
// 内环消费（helper 内部）
llama_process(lctx, LLAMA_PROCESS_TYPE_DECODE, embd_batch);
```

理解这一点，很多设计就顺理成章了：为什么 `mtmd` 有自己的 warmup、自己的 scheduler、自己的显存预算？因为它确实是一套独立的推理流水线，只是**把结果借给**主链路而已。

## 3. mmproj：多模态的“契约文件”

### 3.1 为什么必须是独立文件

`libmtmd` 的定位是“可插拔的模态编码器 + 投影层”。如果把这些塞进 `libllama`，每来一个新视觉架构都要动核心代码，且文本模型的加载、量化、KV cache 逻辑会被多模态细节污染。独立 mmproj 带来三个好处：

- 文本模型与多模态权重**分开量化、分开分发、分开升级**；
- 多模态部分可以用不同的精度/设备（`--mmproj-device`、`--no-mmproj-offload`）；
- `libllama` 的 API 与 ABI 保持稳定。

### 3.2 GGUF 里的关键字段

mmproj 沿用历史的 `clip.` 前缀（为了兼容老文件），核心元数据：

| Key | 含义 |
|---|---|
| `clip.has_vision_encoder` / `has_audio_encoder` / `has_gen_audio_encoder` | 含哪些模态 |
| `clip.projector_type` | 全局 projector 名；混合模态用 `clip.vision.projector_type` / `clip.audio.projector_type` / `clip.gen.audio.projector_type` |
| `clip.<modality>.embedding_length`、`block_count`、`attention.head_count[_kv]`、`projection_dim`… | 编码器/投影器 hparams，`<modality>` = `vision` / `audio` / `gen.audio` |
| `clip.vision.image_size`、`patch_size`、`image_mean/std`、`image_min/max_pixels`、`image_grid_pinpoints`… | 视觉预处理参数 |
| `clip.audio.num_mel_bins`、`chunk_size`、`hidden_sizes/patch_sizes/depths`… | 音频预处理/编码器参数 |
| `clip.gen.audio.model_variant`、`default_voice`、`sampling.*` | TTS 变体、默认音色、采样默认值 |

张量命名同样分区：视觉 `v.*`、音频 `a.*`、生成 `a.gen.*`、投影 `mm.*`。

```cpp
// mtmd-model.cpp：按 modality 选择 key 前缀
const char * prefix = is_vision ? "vision" : (is_audio ? "audio" : "gen.audio");
get_u32(mtmd_format(KEY_N_EMBD, prefix), hparams.n_embd);
```

### 3.3 最容易踩的坑：宽度必须对齐

`mtmd_context` 构造时会做严格校验：

- `mtmd_model.n_mmproj_embd()` 必须等于文本模型 `llama_model_n_embd_inp()`；
- 若同时有 vision + audio，且 vision 是 deepstack（如 Qwen3-Omni）：`n_embd_v == n_embd_a × (1 + n_deepstack_layers)`，音频行会被**零填充**到视觉宽度（`mtmd_audio_embd_pad_rows`）。

所以“用错 mmproj”在 llama.cpp 里通常不是静默跑歪，而是直接报 `mismatch between text model (n_embd = X) and mmproj (n_embd = Y)`。

## 4. 主链路：从字节到 logits

### 4.1 三段式流水线

看框架图的 B 部分，一次请求里媒体走橙色外环、文本走青色内环：

```
文件/字节
  │ mtmd_helper_bitmap_init_from_buf   (JPEG/PNG/GIF/BMP/TGA/PNM/WebP、WAV/MP3/FLAC、视频)
  ▼
mtmd_bitmap  (RGB u8 / PCM f32 / voice rows；可带 id=sha256，便于 KV 复用)
  │ mtmd_tokenize() / mtmd_tokenize_from_parts()
  │   ├─ 解析 "<__media__>" 标记 → 文本片段/媒体片段
  │   ├─ lazy bitmap 展开（视频逐帧）
  │   ├─ 可合并帧合并（Qwen-VL 时间维 pair）
  │   └─ 逐个媒体：预处理 → 1..N 个媒体 chunk，前后注入特殊 token
  ▼
mtmd_input_chunks = [TEXT] [IMAGE/AUDIO] [TEXT] ...
  │ mtmd_encode_chunk() / mtmd_batch_encode() → subcontext->encode()
  ▼
embedding（行宽 = n_embd_out，行数 = chunk 的 n_tokens）
  │ mtmd_helper_decode_image_chunk()
  │   ├─ 按 M-RoPE 或普通位置设置 llama_batch 的 pos
  │   ├─ 必要时临时关闭 causal attn（ViT 是双向的）
  │   └─ llama_decode(embd batch)
  ▼
KV cache → 采样 → 文本 / 音频
```

### 4.2 三类 chunk

`mtmd_input_chunk` 只有 `TEXT` / `IMAGE` / `AUDIO` 三种。它保存的是**预处理后的结果**（patch 张量、mel），不是原始字节；因此能被序列化用于 KV/session 持久化（`mtmd_input_chunk_save/load`），但只存元数据，反序列化得到的是不能 encode 的 placeholder。

`mtmd_image_tokens` 里保存 token 网格 `nx × ny`、`n_temporal_merge`（Qwen-VL 视频帧对）、`mtmd_pos_type`、`image_idx`（HunyuanVL 的 XD-RoPE 维度），以及 `batch_f32`（LLaVA-UHD 的 overview/slices 就在里面）。音频的 `mtmd_audio_tokens` 可以只是 `mtmd_audio_track` 的一段切片——**视频音轨整段只编码一次**，各 chunk 取各自行。

### 4.3 位置编码：最隐蔽的坑

同一个图片 embedding 序列，在不同模型里要喂不同的位置。`mtmd_pos_type`（`mtmd.cpp:272`）与 `mtmd_image_tokens_get_decoder_pos()` 负责换算：

| 类型 | 语义 | 位置数 |
|---|---|---|
| `NORMAL` | 一 token 一位置（t=x=y=z） | n_tokens |
| `MROPE` | `t=pos_0`，`x=pos_0+i%nx`，`y=pos_0+i/nx` | `max(t,h,w)` |
| `HUNYUANVL` | M-RoPE + BOI/EOI/newline + XD-RoPE dim-3 槽位 | 含行尾 token |
| `SENSENOVA_U1` | 图像 H/W 从 0 起，整图只占 1 个时间位置 | 特殊 |
| `CANVAS` | MiniCPM-V 4.7：overview+slices 共享 2-D 画布 | 按 entry 累加 |

注意 `mtmd_input_chunk_get_n_pos()`（推进 `n_past` 用）与 `mtmd_input_chunk_get_n_tokens()`（embedding 行数用）**不是一回事**；M-RoPE 下前者可能远小于后者。

### 4.4 非因果注意力

ViT 编码器是双向的，但 `llama_decode` 默认 causal。做法是 `mtmd_decode_use_non_causal()` 判类型，helper 用 RAII 临时 `llama_set_causal_attn(ctx, false)`，decode 完恢复。

```cpp
// mtmd-helper.cpp：非因果注意力的作用域
class scope_non_causal {
    scope_non_causal(llama_context * c, bool enabled) : ctx_(c), en_(enabled) {
        if (en_) llama_set_causal_attn(ctx_, false);
    }
    ~scope_non_causal() { if (en_) llama_set_causal_attn(ctx_, true); }
};
```

由此推出一个实用约束：**非因果模式下整段媒体 embedding 必须在同一个 micro-batch 内**（`n_ubatch >= n_tokens`），否则 attention mask 不完整。这也是 `--image-max-tokens` 和 `n_batch` 需要一起调的原因。

### 4.5 批处理

- `mtmd_batch_init/add_chunk/encode` 把多个**可兼容**的媒体 chunk 合成一次 encode（同类型、同 `nx/ny`、同 `pos_type`，CANVAS 除外）；
- 输出按 chunk 顺序拼接，`mtmd_batch_get_output_embd()` 按偏移取回；
- 服务器侧 `encode_mtmd_chunk()` 会尽量把后续媒体 chunk 塞进同一个 batch，`batch_max_tokens` 是软上限（第一张图一定加入）。

## 5. 六个核心模块

### 5.1 `mtmd_context`：公开句柄

```cpp
struct mtmd_context {
    mtmd_models models;                  // v / a / gen_a
    std::unique_ptr<mtmd_backends> backends;
    std::mutex compute_mutex;            // 公共 API 持锁；内部不加锁
    std::unique_ptr<mtmd_subcontext> ctx_v, ctx_a, ctx_gen_a;
    std::vector<float> out_embd;         // 最近一次 encode 输出
    // media_marker、img/aud/vid 起止 token、切片模板、M-RoPE 类型…
    std::unique_ptr<mtmd_audio_preprocessor> audio_preproc;
    std::unique_ptr<mtmd_image_preprocessor> image_preproc;
};
```

`n_embd_text = -1` 表示允许**不传文本模型**（`mtmd_get_memory_usage()` 只估显存时用）。

### 5.2 `mtmd-model.cpp`：hparams 与张量映射

一个 `mtmd_model_loader` 共享一次 GGUF 解析，每个模态执行 `load_hparams()` + `load_tensors()`。`load_tensors()` 是巨型 switch，把 `v.*` / `a.*` / `mm.*` 张量填进 `mtmd_model` 的成员槽位——牺牲优雅，换“图代码像参考实现一样直白”。

一个有意思的复用：部分模型把完整 transformer stage 以文本模型张量名存进 mmproj（`a.gen.nar.`、`a.gen.res.`），加载时用 `mtmd_owned_llama_load()` **合成 GGUF 头 + `llama_model_init_from_user()`**，让 `libllama` 直接跑——避免在 mtmd 里重写一个 LLM。缺失的可选张量会被填成中性值（bias=0、scale=1、`dense_2`=单位阵），否则报错。

### 5.3 `mtmd-subcontext.cpp`：后端、调度、预热

- `mtmd_backends`：GPU（或 CPU）+ CPU、一个 `ggml_backend_sched`（**所有 subcontext 共享**）、可选 threadpool；
- `alloc_graph(build)`：先构图并算 **graph signature**（FNV-1a 混入每个节点的 op/type/shape），签名变化时重新 `ggml_backend_sched_reserve()`；记录“意外的 realloc”数量用于抓回归；
- `warmup()`：先用 dummy 输入探测 flash attention 是否可用，再对**每个生成阶段的最坏输入**（最大帧数、最大 top-k、最长音频）各 `reserve_step()` 一次，目标是不让运行期任何输入需要更大的 compute buffer；
- `encode()`：校验 batch → 必要时 warmup → 特例分支（Kokoro 分 stage、LFM3A 长音频分片）→ 分配图 → 设置输入 → 执行 → 取图最后一个节点作为 embeddings。

### 5.4 `mtmd-graph.cpp`：公共图构件 + 工厂

基类提供 `build_inp()`、`build_attn()`、`build_ffn()`、`build_vit()`、`resize_position_embeddings()`（SigLIP NaFlex 的位置插值）、`build_patch_merge_permute()` 等。`mtmd_get_graph_builder()` 用一张 switch 把 `proj_type` 映射到具体 graph 类；每个 `models/*.cpp` 只写差异部分。

“同图不同头”复用得很激进：`models/siglip.cpp` 里同一个 ViT，靠 `proj_type` 分支处理 Gemma3 的 2×2 avg-pool + RMSNorm、Idefics3 的 pixel shuffle、Cohere2V 的 SwiGLU。新增模型常常是加一个分支而不是新文件。

### 5.5 `mtmd-image.cpp` / `mtmd-audio.cpp`：预处理

图像：`fixed_size`（CLIP/SigLIP）、`llava_uhd`（overview + 切片，按 `image_grid_pinpoints` 选最优分辨率）、MiniCPM-V 系列、Qwen-VL 动态分辨率（`smart_resize` + 舍入策略复刻 HF processor）。resize 支持 `BICUBIC/BILINEAR/LANCZOS/NEAREST` 并带“torch 行为”标记；`mtmd_image_f32` 从不暴露可写 buffer（源码注释直言这是 dangerous pattern）。

音频：`whisper`（log-mel，FFT 在 ggml 图里算、可上 GPU）、`parakeet`（mel filter 存 GGUF）、`qwen2a/qwen3a`、`ultravox`、`vibevoice` 等。`process()` 只出形状（warmup 用），`compute()` 才真正算 mel；重采样默认 miniaudio 线性，可选 Hann 窗 sinc 复刻 torchaudio。

### 5.6 `mtmd-helper.cpp`：应用侧胶水

- 文件 → bitmap：Wuffs 解 jpg/png/gif/bmp/tga/pnm，ffmpeg 解 webp/视频，miniaudio 解 wav/mp3/flac；
- `mtmd_helper_eval_chunks()`：文本走 `llama_batch`，媒体先 encode 再 `mtmd_helper_decode_image_chunk()`；
- 后者构造 `decode_embd_batch`（M-RoPE 时 `n_pos_per_embd = 4`），编码器-解码器模型走 `ENCODE`（cross-attention），否则按 `n_batch` 分片 decode，并支持 post-decode 回调（服务器用它喂 speculative decoding）。

## 6. 模型 zoo：注册表与工厂

### 6.1 三处扩展点

新增模型族通常只改三处：

1. `mtmd-impl.h`：枚举 + 名字表（决定 GGUF 里写什么）；
2. `mtmd-model.cpp`：可能需要读新 KV、加张量映射分支；
3. `models/<name>.cpp` + `models.h` + `mtmd-graph.cpp`：实现 graph 类并在工厂 case 一行。

`tests/test-mtmd-model.cpp` 要求**每个 projector 都有 case**：用手写 GGUF KV/张量造极小 mmproj，在 CPU 与各 GPU 后端编码图像/音频/流式/生成步，检查“无 realloc、输出有限、CPU/GPU NMSE < 1e-4”。

### 6.2 模型族分布

| 家族 | 代表 projector | 图特点 |
|---|---|---|
| SigLIP/CLIP ViT | `mlp`、`ldp`、`gemma3`、`idefics3`、`cohere2v`、`lfm2`、`phi4` | 共享 `build_vit`，差异在 patch merge / 位置插值 / 投影头 |
| LLaVA 系 | `mlp`、`ldp(v2)`、`resampler`、`adapter` | `models/llava.cpp`，可带 embedding stack |
| Qwen-VL 系 | `qwen2vl_merger`、`qwen3vl_merger`、`ling3vl` | 动态分辨率 + 2×2 merger + M-RoPE；Qwen3-VL 带 deepstack |
| InternVL / Pixtral / MiniCPM | `internvl`、`pixtral`、`minicpmv` | 切片/瓦片 + 可变分辨率 + 特殊 token |
| OCR 专用 | `paddleocr`、`dots_ocr`、`deepseekocr` | 多尺度/SAM，prompt 结构强绑定 |
| 混合/全模态 | `gemma4v`+`gemma4a`、`qwen2.5o`、`lfm3vl`+`lfm3a` | 一个 mmproj 两个模态模型，各自 subcontext |
| 音频编码器 | `whisper`、`conformer`、`parakeet`、`qwen3a`、`voxtral(_rt)` | log-mel + Conformer/Whisper encoder；`voxtral_rt` 带滑窗流式 KV |
| 生成式音频 | `qwen3tts_gen/spkenc`、`kokoro`、`zonos3_gen`、`yue2_gen`、`voxcpm2_gen` | 声码器/扩散/flow-matching/残差 LM，多阶段管线 |

### 6.3 设计取舍

**优点**

- `libllama` 零多模态耦合，新增架构不碰核心；
- 每个模型一份“参考实现式”的 ggml 图，调试直观、与 HF 实现一一对应；
- 共享后端与 warmup，多模态与文本模型能共用一套显存预算；
- chunk 抽象让 session/KV 持久化、批处理、服务器调度都能复用。

**代价**

- `mtmd_model` 是巨大的宽结构体（几百个张量槽位），`load_tensors()` 是巨型 switch；
- 与 `src/models/` 的文本实现是**两套并行的模型代码**，同一模型族的改动可能要改两处；
- 动态分辨率 + 非因果注意力让 `n_batch` / token 上限 / 显存三者强耦合，用户感受就是“某些图 OOM 或报 batch 错误”；
- 上游明确警告：多模态子工程“under very heavy development，breaking changes expected”，且 **mtmd 模块不接受完全由 AI 生成的 PR**。

## 7. 音频生成：三阶段管线

这是增长最快的部分（PR #26254 引入）。核心是三段式：

```
Stage 1 Backbone/Semantic : 文本 prompt + 参考音色 → 语义 token / hidden state
Stage 2 Acoustic Generator: hidden → 声学 codes / mel（flow-matching、depth decoder…）
Stage 3 Waveform Decoder  : codes/mel → PCM（code2wav、DAC、Snake VAE、ISTFT…）
```

API 分两层：

- **Core API**（`mtmd.h`）：`mtmd_gen_state`（per-sequence RNG + 解码器 state slots）、`mtmd_gen_inp` / `mtmd_gen_out`。**backbone 由调用方驱动**，mtmd 只负责 mmproj 内部阶段；
- **Helper API**（`mtmd-helper-gen.cpp`）：模型无关的 TTS 封装，支持流式、`out_mode`（TEXT/AUDIO/MIXED/AUTO）、参考音色、language、speed、loudness、cfg_scale、flow_steps。

一个关键工程原则：**某些 stage 本身就是 LLM 级 transformer**（YuE2 的 NAR、VoxCPM2 的 residual LM），不重写成 mtmd graph，而是 mtmd 自己持有 `llama_model` + `llama_context`，通过 `llama_state_seq_get_data/set_data` 与 backbone 共享 KV。文本预处理（G2P、文本正则）则放在 `tokenizer.chat_template.tts` 的 Jinja 里，避免给所有用户塞一份音素逻辑。

## 8. 与 llama-server / CLI 的集成

**服务器**（`server-context.cpp`、`server-common.cpp`）：

- 每个模型加载时 `mtmd_init_from_file(mmproj_path, model_tgt, mparams)`，挂到 `slot.mctx`；
- `mtmd_get_memory_usage()` 预估 mmproj 最坏显存，喂给 `fit_params`；
- 聊天模板产出 `common_chat_prompt` 的 parts，`tokenize_chat_prompt()` 用 `mtmd_tokenize_from_parts()` 保留每个 part 的 `parse_special`；媒体 marker 每请求新生成，避免用户文本注入；
- 调度：`encode_mtmd_chunk()` 尽量批量媒体 chunk，`process_mtmd_chunk()` 做 decode 并同步给 speculative decoding；文本 token 与媒体 chunk 可**交错进同一个 llama_batch**；
- 接口：`/v1/chat/completions` 支持 `image_url`（URL/base64/本地路径）与 `input_audio`；另有 `/tts` 端点。

**CLI**：`--image/--audio/--video`（逗号分隔多个）、`--image-min/max-tokens`、`--mmproj`/`--mmproj-url`/`--no-mmproj`、`--mmproj-device`；`-hf` 时自动下载 mmproj。

## 9. 工程细节：三条硬约束与它们的后果

1. **warmup 决定上限**。`warmup_image_size` 由 `set_default_max_tokens()` / `set_default_max_patches()` 算出（默认约 `46×46×4` 个 patch 的面积），运行期超限图像会被预处理裁/缩放。这样“第一张图 OOM”被提前到加载期暴露。
2. **graph signature 缓存**。`alloc_graph()` 用节点 op/type/shape 哈希判断是否需要重新 reserve；源码注释也承认这是 stopgap：同节点数但不同形状（宽图 vs 高图）仍可能触发额外 reserve。
3. **flash attention AUTO**。先假设可用构图，检查 `fattn` 是否落在加速后端，不支持则回退禁用并重规划，同时打印“不被后端支持的算子”清单。
4. **锁与线程**。所有公共跑图 API 持 `compute_mutex`；subcontext、preprocessor、mel 假定锁已持有。`mtmd_batch_encode` 是批内并行的入口。
5. **mmproj 独立 offload**。`--no-mmproj-offload` / `--mmproj-device` 可让编码器留 CPU 或指定设备，而文本模型在别处。
6. **显存预算**。`mtmd_get_memory_usage()` 返回 per-device 权重/计算内存、`image_max_tokens`、是否非因果，供 `fit_params` 决定 `-ngl`。

## 10. 演进脉络与趋势

- **#3436**（2023-11）：LLaVA 1.5，引入 `llava.cpp` / `clip.cpp` / `llava-cli`；
- **#4954**：MobileVLM，第二套视觉模型；
- 随后模型爆发（#7599、#10361、#12344…），`llava-cli` 撑不住各模型复杂 chat template，冒出 `qwen2vl-cli`、`minicpmv-cli`、`gemma3-cli` 等一堆专用二进制；
- **#12849**（2025 年上半年）：`libmtmd` 登场，目标统一接口、支持图像+音频；
- **#13012**：`mtmd-cli` 合并所有专用 CLI；
- 之后持续把 `clip.cpp` 拆成 `mtmd-model` / `mtmd-subcontext` / `mtmd-graph`，预处理迁入 mtmd，加入批处理、懒加载视频、流式音频；
- **#26254**：音频生成（TTS）进入 mtmd，形成“3 阶段 + Core/Helper 两层 API”。

趋势判断：

1. **“模态内聚、模型外挂”**：核心只保留 chunk/位置/调度抽象，模型差异全部下沉到 `models/`；
2. **从“理解”走向“生成”**：音频输入 → 音频输出（TTS、音乐、全双工），mtmd 正在变成“任意模态编解码器 + 生成管线”的运行时；
3. **GGUF 元数据自描述**：预处理参数、采样默认值、voice、variant 都写进 mmproj，目标是转换脚本与下游零改动；
4. **测试驱动的新模型准入**：`test-mtmd-model` 的“每 projector 一个 case + 无 realloc + CPU/GPU 对齐”是硬门槛。

## 11. 二次开发建议

- **新增视觉模型**：先确认能否复用 `build_vit` + 现有 projector 分支；不能复用时新建 `models/<name>.cpp`，并在 `tests/test-mtmd-model.cpp` 加 case。
- **新增音频编码器**：优先复用 `mtmd_audio_preprocessor_whisper`（log-mel 参数可由 GGUF 表达时），否则新增预处理器；流式模型实现 `list_*_state_slots()` 并在 `enc_state_init()` 注册。
- **新增 TTS**：按 `README-dev.md` 的 checklist，重心放在 `mtmd-helper-gen.cpp`（目标 60% 改动），文本规整/G2P 写进 `tokenizer.chat_template.tts` 的 Jinja，不要在 C++ 里引 espeak 之类依赖。
- **注意禁区**：不要新增模型专用二进制或转换脚本 flag（会被拒）；新增 GGUF 元数据前先证明“绝对必要”；多模态 API 不得在头文件暴露模型名。
- **本地验证**：
  ```sh
  # 最快 smoke test
  llama-mtmd-cli -hf ggml-org/gemma-3-4b-it-GGUF --image test.jpeg
  # 单模型、全后端对齐测试
  test-mtmd-model -p qwen3vl -v
  ```

## 12. 参考

- 仓库内文档：`docs/multimodal.md`、`tools/mtmd/README.md`、`tools/mtmd/README-dev.md`、`docs/multimodal/tts.md`
- 关键源码：`tools/mtmd/mtmd.cpp`、`mtmd-model.cpp`、`mtmd-subcontext.cpp`、`mtmd-graph.cpp`、`mtmd-image.cpp`、`mtmd-audio.cpp`、`mtmd-helper.cpp`、`mtmd-helper-gen.cpp`、`models/*.cpp`
- 服务器集成：`tools/server/server-common.cpp`、`server-context.cpp`
- 测试：`tests/test-mtmd-model.cpp`、`test-mtmd-impl.cpp`、`test-mtmd-c-api.c`
- 上游 PR：#3436、#4954、#12849、#13012、#26254
