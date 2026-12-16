---
layout: post
title: "llama.cpp Hexagon 后端精度解析：Q4/Q2 支持与 HMX 的 4-bit 权重"
categories: "AI"
tags: "llama.cpp Hexagon NPU HTP HVX HMX 量化 AI生成"
author: "Jasper"
---

{::options toc_levels="2..2" /}

* content
{:toc}

Hexagon 后端的权重精度下限是多少？Q4/Q2 是真支持还是要转 F16？HMX 硬件有 4-bit 权重操作数，为什么 llama.cpp 仍然展开成 int8？本文基于 llama.cpp commit 6790357 与 Hexagon 官方文档，把这三个问题一次讲清。



> **AI 生成说明**：本文由 AI 根据公开资料整理生成；数据与结论请以原始论文和实测为准。

## 0. 结论速览

1. **权重格式下限 1 bit。** `Q1_0`（1.125 bpw）是原生格式，2-bit 的 `Q2_0`/`Q2_K`/`IQ2_XXS` 也都原生支持。
2. **算子计算精度下限 int8。** 默认 `W8A8`：int8 权重 × int8 激活、int32 累加；HMX 另一条路径是 fp16 × fp16；HVX 直接对量化 tile 做整数点积。
3. **Q4/Q2 是真支持，不需要整体转 F16。** 权重按原格式加载，host 只做 tile 重排；在 NPU 的 VTCM 里按需展开：prefill（M>4）默认展开成 **int8**，decode（M≤4，HVX）**不展开**，只有 `--hex-mm-select 2` 或 W8A8 不适用时才展开成 F16。
4. **真正持久的 F16 转换只有 F32/BF16 权重**：repack 时转成 F16 tile；量化类型不会。
5. **HMX ISA 本身支持打包 4-bit 权重操作数** `weight.n`（以及 2-bit `weight.c`/`weight.sc`、1-bit `weight.ubit`/`weight.sbit`），硬件在 MXM 内解包；但激活没有 4-bit，只有 u8/fp16/fp8，所以硬件形态是 **W4A8 / W2A8 / W1A8**，不是 INT4×INT4。
6. **llama.cpp 后端没有使用这些低比特操作数。** 全部 HMX 内联汇编只出现 `weight.b`/`weight.hf` 与 `activation.ub`/`activation.hf`。所以“Q4/Q2 需要展开成 int8/F16”只对当前实现成立，不是硬件限制。
7. **官方手册存在但覆盖有限**：80-N2040-62《Hexagon V81 HMX Programmer's Reference Manual》公开可读，数据格式只详述 FP16；`weight.n` 等低比特操作数的完整定义来自 Qualcomm 的 SDK 头文件和 LLVM/QEMU 上游的指令定义。

> 代码基线：llama.cpp commit `6790357`（2026-12-12）。姊妹篇：[Hexagon 后端剖析](/2026/12/13/llama-cpp-hexagon-backend/)、[Hexagon KV-Cache](/2026/12/13/llama-cpp-hexagon-kv-cache/)。

## 1. 精度要分三层看

“Hexagon 支持的最小精度是多少”这个问题，得先拆成三层，否则答案会互相打架：

| 层次 | 最低/可用精度 | 说明 |
|---|---|---|
| 权重存储（GGUF/DDR） | **1 bit**（Q1_0） | 2/3/4/5/6/8-bit、FP8、MXFP4/NVFP4、F16/BF16/F32 都在白名单内 |
| 权重参与 MAC | **int8** | W8A8 路径把量化 tile 转 int8（保留每 32 元素块的 scale）；HMX F16 路径才 dequant 成 F16 |
| 激活 | **int8** | W8A8/HVX 路径动态量化到 int8（Q8_0/Q8_1 tile）；非量化路径为 F16/F32 |
| 中间张量 | **F16（默认）/ F32** | `--hex-oplower 1` 把 `GGML_PREC_F32` 之外的内部分 F32 激活降为 F16 |
| 累加 | int32（W8A8）/ F32（F16 路径） | |
| FA 的 K/V | F16 或 Q8_0 | Q4 KV 直接被 solver 拒绝，节点回落 CPU |

所以准确的说法是：**存储可以低到 1-bit，但算子内部最低是 8-bit 定点计算**。4/2/1-bit 是存储格式，不是 MAC 位宽。把“权重格式”和“计算精度”混在一起，就会产生“是不是要先转 F16”的疑问。

## 2. 支持哪些量化类型

`MUL_MAT`/`MUL_MAT_ID` 的权重白名单（`htp-kparams.cpp` 里的 `htp_matmul_check_types()`）：

```
Q1_0  Q2_0  Q2_K  Q3_K  IQ2_XXS
Q4_0  Q4_1  Q4_K  IQ4_NL  IQ4_XS
Q5_0  Q5_1  Q5_K  Q6_K  Q8_0
MXFP4  NVFP4  F8_E4M3  F16  F32  BF16
```

- `Q1_0`、`Q2_0` 是 ggml 原生类型，`llama-quantize` 也提供对应的 ftype，可以直接产出 1-bit/2-bit 模型。
- 不在白名单的类型（例如三值 `TQ1_0`/`TQ2_0`）整节点回落 CPU，后端不会偷偷 dequant 成 F16 再算。
- 除 MUL_MAT 外，`GET_ROWS`/`REPEAT` 也支持部分量化类型（Q1_0、Q2_0、Q4_0、Q8_0、Q4_K、Q5_K、Q6_K）。

## 3. HTP tile 的实际占用

HTP 把权重重排为 tile（标准类型 32 行 × 32 列；`Q2_0` 32×64；`Q1_0` 32×128）。部分 K-quant 在 repack 时把 scale 预展开为 FP16，因此 **HTP 内存占用比 ggml 标称 bpw 略高**：

| 类型 | ggml 标称 bpw | HTP tile 字节 | HTP 实际 bpw | 是否位精确 |
|---|---|---|---|---|
| Q1_0 | 1.125 | 576（32×128） | 1.125 | lossless tiling |
| Q2_0 | 2.25 | 576（32×64） | 2.25 | lossless tiling |
| Q2_K | 2.625 | 336 | 2.625 | lossless tiling |
| IQ2_XXS | 2.0625 | 264 | 2.0625 | lossless tiling |
| Q4_0 | 4.5 | 576 | 4.5 | lossless tiling |
| Q4_K | 4.5 | 640 | 5.0 | scale 展开为 FP16，非逐 bit 一致 |
| Q5_K | 5.5 | 768 | 6.0 | 同上 |
| Q6_K | 6.5625 | 896 | 7.0 | 同上 |
| Q3_K | 3.4375 | 512 | 4.0 | 同上 |
| IQ4_XS | 4.25 | 576（按 IQ4_NL 存） | 4.5 | scale 舍入到 FP16，文档注明非位精确 |
| Q8_0 | 8.5 | 1088 | 8.5 | lossless tiling |
| MXFP4 | 4.25 | 544 | 4.25 | lossless tiling |
| NVFP4 | 4.5 | 576 | 4.5 | lossless tiling |
| F8_E4M3 | 8.0 | 1024 | 8.0 | lossless tiling |

`Q4_0`/`Q8_0`/`Q2_K` 等是 lossless tiling；`Q3_K`–`Q6_K` 的 scale 预展开会带来小的数值偏差，但这不是“把权重转成 F16”。tile 的详细布局见 `docs/backend/snapdragon/developer.md` 的 Tiled Weight Formats 一节。

## 4. Q4/Q2 实际怎么算

| 场景 | 引擎 | 权重的“形态” | 激活 | 累加 |
|---|---|---|---|---|
| prefill，M > 4 | HMX **W8A8**（默认） | Q4/Q2 tile 在 VTCM 展开成 **int8**，按 32 元素块保留原 scale 并归一化到 2048 元素 K-group | 动态量化 int8（`uint8 × int8`，2048 元素 K-group scale） | int32 → F32 |
| decode，M ≤ 4 | **HVX** | **不展开**，直接用 4/2/1-bit tile + `vrmpy` 整数点积 | 动态量化 Q8_0/Q8_1 | F32 |
| `--hex-mm-select 2` | HMX **F16** | dequant 成 F16 tile（VTCM） | F16/F32 | F32 |
| 不满足条件 | CPU | — | — | — |

- **W8A8**：`hmx-mm-w8a8-kernels.h` 的 `resolve_int_weight_rescale_fns()` 按权重类型分发到各个 `rescale_*`，由 HVX 在 VTCM 里把量化 tile 重标定成 int8 的 `weight.b` tile；激活在 `matmul-hmx-w8a8.c` 里动态量化成 int8；累加 int32，再经 bias/scale 表转出。默认对 `Q6_K`/`Q8_0`/`F8_E4M3` 自动开启 FWHT。
- **HVX**：`matmul-hvx.c` 的 `hvx_mm_init_tiled_vec_dot()` 为每种类型挂上对应的 `tiled_vec_dot_*`，例如 `tiled_vec_dot_q4_0_32x1` 直接对 4-bit tile 与 Q8_0 激活做 `vrmpy` 再乘 scale，全程不经过 F16。
- **HMX F16**：`hmx-mm-f16-kernels.h` 的 `dequantize_tiled_weight_to_fp16_task_*` 把权重展开成 32×32 F16 tile。
- 小 batch（M≤4）不满足 HMX 条件，自动回落 HVX；再不行才落到 CPU。

## 5. “会不会转 F16”的准确说法

- **加载/存储阶段不转 F16**：量化权重按原类型加载，host 只做 lossless（或 scale 预展开）的 tile 重排。
- **计算阶段的展开是临时、按 tile、在 VTCM 里发生的**：默认目标是 **int8**，不是 F16；只有 `--hex-mm-select 2` 或 W8A8 不适用时才展开成 F16。
- **HVX 小 batch 路径连展开都没有**：直接把量化 tile 喂给整数点积微内核。
- **会真正持久转 F16 的只有 F32/BF16 权重**：`htp-repack.cpp` 在 repack 时把 F32/BF16 转成 F16 tile（`htp-kparams.cpp` 同步把 wtype 归一为 F16）。
- K-quant 的 scale 预展开带来小的数值偏差，但这不是“把权重转成 F16”。

## 6. 边界与调参开关

- `GGML_PREC_F32` 标记的投影在 `mm-select=3` 下强制走 F16 HMX，不参与 W8A8。
- 中间激活默认 F16，可能出现激活离群值/残差溢出；精度敏感时可 `--hex-mm-select 2 --hex-oplower 0`，或用 FWHT（`--hex-mm-fwht 2`）。
- W8A8 的 FWHT 默认只对 `Q6_K`/`Q8_0`/`F8_E4M3` 自动开启；Q4_0/Q2_K 等默认不开，需要可强制开。
- FA 的 K/V 只接受 F16/Q8_0；KV q4_0 不支持，节点回落 CPU。
- `MUL_MAT_ID` 权重需连续、非 view、非 permuted，N 行对齐 32；K 需满足类型的 block 对齐（Q1_0 128、Q2_0 64，K-quant 256）。
- W8A8 的最小 K：K-quant 256、Q1_0 128、其余 64（`matmul-ops.h` 的 `htp_hmx_w8a8_min_k()`），实际还受类型 block size 约束。

| 开关 | 默认 | 作用 |
|---|---|---|
| `GGML_HEXAGON_MM_SELECT` | 3 | 3=W8A8 INT HMX → F16 HMX → HVX → CPU；2=F16 HMX → HVX → CPU；1=仅 HVX；0=CPU |
| `GGML_HEXAGON_MM_FWHT` | 1 | 0=关；1=自动（Q6_K/Q8_0/F8_E4M3）；2=全开（Q4/Q2 模型遇到激活离群值时可提升 W8A8 精度） |
| `GGML_HEXAGON_OPLOWER` | 1 | 内部 F32 → F16；0=保持 F32，避免 F16 溢出（代价是 DDR 带宽更高） |

README 的精度阶梯：

| MMSEL | FWHT | OPLWR | Matmul | 中间量 | 备注 |
| :-: | :-: | :-: | :- | :-: | -- |
| 3 | 1 | 1 | W8A8 HMX | FP16 | 默认 |
| 3 | 2 | 1 | W8A8 HMX+FWHT | FP16 | 激活离群值更稳 |
| 3 | 2 | 0 | W8A8 HMX+FWHT | FP32 | 避免 FP16 溢出，DDR 带宽更高 |
| 2 | - | 1 | FP16 HMX | FP16 | 不做 W8A8 量化 |
| 2 | - | 0 | FP16 HMX | FP32 | HMX 最高精度档 |

## 7. HMX 能直接算 INT4 吗

### 7.1 ISA 层：可以

HMX 的乘法指令由一条 activation 指令和一条 weight 指令成对组成，weight 操作数有多种位宽/解包方式（Qualcomm 向 QEMU 提交的 HMX 指令定义）：

| weight 操作数 | 每元素位宽 | 每 32-bit 字的权重数 | 解包方式 | 起始版本 |
|---|---|---|---|---|
| `weight.b` | 8 | 4 | BYTE | v68 |
| `weight.sm` | 8 | 4 | SM | v68 |
| **`weight.n`** | **4** | **8** | NIBBLE | v68（`:2x` 变体 v73） |
| **`weight.c`** | **2** | **16** | CRUMB | v68 |
| **`weight.sc`** | **2** | **16** | SCRUMB | v68 |
| **`weight.ubit`** | **1** | **32** | 1BIT | v68 |
| **`weight.sbit`** | **1** | **32** | 1SBIT | v68 |
| `weight.hf` | 16 (FP16) | 2 | — | v68 |
| `weight.f8` | 8 (FP8) | 4 | — | v79 |

activation 只有三种：

| activation 操作数 | 类型 | 起始版本 |
|---|---|---|
| `activation.ub` | u8（int8 路径的激活） | v68 |
| `activation.hf` | FP16 | v68 |
| `activation.f8` | FP8 | v79 |

要点：

- 4/2/1-bit 权重是**打包**存放的（nibble/crumb/bit 直接放在 VTCM），由 MXM 单元内部解包后参与乘加；这不同于“先展开出 int8 tile 再调 `weight.b`”。
- 没有 4-bit 激活，因此不存在 INT4×INT4；硬件形态是 **W4A8/W2A8/W1A8**（权重 4/2/1-bit × 激活 u8），v79+ 还可用 FP8 激活。
- 汇编语法：`weight.n = mxmem(Rs32, Rt32)` 等；LLVM 的 HMX 内建名如 `Q6_weight_n_mxmem_RR`，QEMU 补丁中的枚举如 `M8_mxmem_wei_n`。
- 版本上 HMX 从 v68/v73 引入，v73 增加 `weight.n:2x`，v79 增加 FP8（`activation.f8`/`weight.f8`），v81 增加 `cvt.f8` 等。

> 旁注：这里说的是 **ISA 能力**。`weight.n` 期望的 VTCM tile 布局与 ggml 当前为 HVX `vrmpy` 设计的 tile 布局（4-K 分组 nibble 序）不一定一致，真要接入还需重排，但不必展开成 int8。

### 7.2 llama.cpp 后端：没有使用

全仓检索 `ggml/src/ggml-hexagon/` 没有任何 `weight.n`、`weight.c`、`weight.ubit` 等用法。HMX 的内联汇编宏只定义了两组（`hmx-utils.h`）：

- FP16：`activation.hf` × `weight.hf`
- int8：`activation.ub` × `weight.b`

因此 Q4/Q2/Q1 等权重在 W8A8 路径里被 HVX 展开成 int8 的 `weight.b` tile，或在 HMX F16 路径里展开成 F16 tile。这是**实现选择**，不是 HTP 硬件不接受 4-bit 权重。

### 7.3 为什么没走 `weight.n`（推断）

1. **缩放模型不匹配**：HMX 的 scale/bias 是在累加器转出时按**输出通道**作用的（`bias = mxmem2(...)` 载入 256B bank；`mxmem(out, ...) = acc` 的转换阶段套用）。ggml 量化则是每 32/256 个 K 元素一个 block scale。现有 `rescale_*` 的核心工作就是把 block scale 归一化并折叠进 int8、按 K-group 统一缩放，再交给 `weight.b`；换成 `weight.n` 时，硬件不会帮每一小块 K 做 per-block scale，仍需 HVX 预处理。
2. **收益不确定**：换成 `weight.n` 可确定减少 VTCM 占用与 DDR→VTCM DMA 流量（权重体积减半），但 MXM 内部很可能仍按 8-bit 通路运算，每周期 MAC 数是否提升、功耗是否下降，没有公开数据。
3. **上游工具链**：Qualcomm 的 HMX 指令定义近期才通过 LLVM 和 QEMU 逐步公开；写 inline asm 本身不受限，但缺少汇编器/内建支持会增加调试成本。

### 7.4 如果要做原生路径（思路）

- 按 `weight.n` 期望的布局重排权重（tile 内 nibble 顺序、activation/weight 配对约束）。
- 解决 per-K-block scale：或改成 per-output-channel 量化（与硬件 scale 表对齐），或保留 HVX 预处理只做 scale 处理而不做 int8 展开。
- 用 `weight.n` + `activation.ub`，配合 `bias = mxmem2(...)` 的 scale/bias 表；v73+ 可评估 `:2x`（2 倍输出通道）。
- 验证点：VTCM 占用、DMA 带宽、精度（尤其 Q2/Q1 的 block scale）以及是否真的更快。

## 8. 官方文档在哪

| 文档 | 编号/版本 | 内容 |
|---|---|---|
| [Qualcomm Hexagon V81 HMX Programmer's Reference Manual](https://docs.qualcomm.com/doc/80-N2040-62/80-N2040-62_REV_AA_Qualcomm_Hexagon_V81_HMX_Programmers_Reference_Manual.pdf) | 80-N2040-62 Rev AA（2026-03-19） | HMX ISA：指令、寄存器字段、VTCM 布局、转换/反馈流程、FP16 示例 |
| [Hexagon V79 Programmer's Reference Manual](https://docs.qualcomm.com/doc/80-N2040-60/topic/registers.html) | 80-N2040-60 | 通用 Hexagon DSP ISA、寄存器、指令编码（HMX 另有专门手册） |
| [QAIRT/QNN HTP 文档](https://docs.qualcomm.com/nav/home/htp_backend.html?product=924033590759186372&version=2.52.0) | — | 软件栈层：HTP backend、HMX 使用与量化（A8/A16/FP16 融合等） |

注意事项：

- **HMX 手册的数据格式一节明确只覆盖 FP16**（“HMX instructions support a variety of data types, but this document only covers FP16”）。所以 `weight.n/c/ubit` 的完整数值语义（符号、scale 如何配合 bias bank）不能只靠这本手册。
- 公开检索到的是 V81 版手册；LLVM 的 HMX 提交（实现于 v68/v73）直接把它作为参考。v79/v81 新增的 FP8 相关指令需结合 LLVM 定义与较新的文档。
- 官方 SDK 的 `hmx_hexagon_protos.h`（以及 `hexagon_protos.h`）由 Qualcomm 按指令生成，每个 `Q6_*` 内建对应一条汇编指令；该头文件已部分进入 [LLVM main](https://github.com/llvm/llvm-project/blob/main/clang/lib/Headers/hmx_hexagon_protos.h)，完整的低比特内建在 [PR #251177](https://github.com/llvm/llvm-project/pull/251177) 中补全。
- 开源社区中来自 Qualcomm 的指令定义：LLVM 的 HMX 支持提交 [34f2fb6](https://github.com/llvm/llvm-project/commit/34f2fb6b56d03b62885900c86f5c83e4c9d63641)，以及 QEMU 的 HMX 指令定义补丁（包含 `weight.n/c/sc/ubit/sbit` 的 `WGT_PER_WORD` 与解包方式）：[QEMU HMX patch](https://patchew.org/QEMU/20261030024110.1986536-1-brian.cain@oss.qualcomm.com/20261030024110.1986536-5-brian.cain@oss.qualcomm.com/)。

建议阅读顺序：80-N2040-62 手册 → `hmx_hexagon_protos.h`/LLVM HMX 内建 → QEMU 指令定义（或 LLVM PR #251177）查整数/低比特操作数的编码与版本。对 `weight.n` 的数值语义与吞吐，需结合 SDK 头文件、反汇编和实测确认。

## 9. 已确认与待确认

**已确认（源码或官方/Qualcomm 定义可直接核对）**

- 权重白名单、tile 尺寸、bpw、W8A8/F16/HVX 路径与默认开关。
- FA 的 K/V 仅 F16/Q8_0。
- F32/BF16 权重在 repack 时转 F16；量化类型不转。
- HMX ISA 有 `weight.n`（4-bit）等低比特权重操作数（QEMU/LLVM 定义）。
- llama.cpp 后端只使用 `weight.b`/`weight.hf`，未使用 `weight.n/c/ubit`。
- 官方 HMX 手册为 80-N2040-62（V81），正文数据格式只详述 FP16。

**待确认/公开资料不足**

- `weight.n` 的精确数值语义（是否有符号、scale/bias 表如何作用于其乘加结果）。
- `weight.n` 相对 `weight.b` 的实际吞吐/能效收益（MXM 内部是否仍按 8-bit 通道计算）。
- QNN/厂商工具链在 INT4 模型上具体落到哪条指令。
- 以 `weight.n` 配合 ggml per-K-block scale 的可行方案与精度代价。
