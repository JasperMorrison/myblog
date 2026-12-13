---
layout: post
title: "llama.cpp Hexagon 后端剖析：通信、推理流程与算子映射"
categories: "AI"
tags: llama.cpp Hexagon NPU HTP HVX HMX 推理后端 AI生成
author: Jasper
---

{::options toc_levels="2..2" /}

* content
{:toc}

骁龙 SoC 里的 Hexagon NPU（HTP）常被当成一个黑盒：模型交给它就能跑，但“它到底怎么跑”很少有人拆开看。本文基于 llama.cpp 的 `ggml-hexagon` 后端（commit `6790357`，约 10.5 万行），回答五个问题：host 与 DSP 之间怎么通信？一帧推理的完整路径是什么？模块如何分工？Transformer 的算子怎么落到 HVX/HMX 上？矩阵乘与 Flash Attention 为什么这样切分？文中的分层、时序、模块与流水线图都可以在[交互式视图](/assert/AI/hexagon-view.html)中放大查看（建议桌面端打开）。



> **AI 生成说明**：本文由 AI 根据公开资料整理生成；数据与结论请以原始论文和实测为准。

## 0. 结论速览

1. **它不是“把算子逐个 RPC 到 DSP”的后端，而是“图编译器 + 批调度器 + 批解释器”的三段式结构。**
   Host 侧把 ggml 图编译成 `htp_op_desc` 数组，攒成最多 2048 个 op 的 batch，一次 `dspqueue_write` 投递；DSP 侧用一个 `execute_op()` switch 逐条解释执行。
2. **通信是三张网，不是一张网。**
   控制面走 FastRPC IDL（会话生命周期，约 7 次调用）；数据面走 `dspqueue`（每批一次共享内存消息）；内存面走 `rpcmem + fd + fastrpc_mmap/HAP_mmap`（零拷贝共享 DDR）。三者职责严格分离。
3. **计算的本质是“DDR → DMA → VTCM → HVX/HMX → VTCM → DMA → DDR”的流水线。**
   所有 kernel 禁止直接解引用 `tensor->data`，必须经 DMA；DMA 默认 bypass L2，因此不存在 CPU cache 一致性问题。
4. **权重在首次执行时被懒重排成 32×32 tile。**
   `Q4_0` 576B/tile、`Q8_0` 1088B/tile、`Q6_K` 896B/tile……tile 同时满足 HVX 128B 向量宽度与 HMX 32×32 阵列形状，这是整个后端性能的地基。
5. **LLM 的 decode 与 prefill 走两条完全不同的硬件路径。**
   decode（M≤4）被 HMX 拒绝，回落到 HVX GEMV + 多级预取；M>4 可走 HMX，M>32 才启用双缓冲流水线。prefill 默认进一步用 W8A8 整数 HMX（激活动态量化 + FWHT 旋转）。
6. **融合把一层 decoder 从约 13–14 个 opcode 压到 8–10 个。**
   典型：`RMS_NORM+MUL`、`MUL_MAT+ADD`（残差）、`MUL_MAT_NX`（QKV / gate+up 共享激活）、`MUL_MAT_NX_GLU`（gate/up + SwiGLU）、`RMS_NORM_MUL_MM`（norm 吸收进 matmul prologue）。
7. **一个 session 只有约 3.5GB 的 32 位 IOVA 窗口**，大模型靠“运行时映射滑动窗口”（按 batch 需要 map/unmap）或层切分/张量切分/行切分多 session 解决。
8. **VTCM 是跨 session 串行资源。** 同一物理 NPU 上的多个虚拟 session 共享 8MB VTCM，通过 `HAP_compute_res_acquire_cached` 抢占；层切分只解决地址空间问题，不带来同核并行。

---

## 1. 背景：Hexagon NPU 的硬件画像

| 组件 | 作用 | 本后端中的体现 |
|---|---|---|
| **HVX** | Hexagon Vector eXtensions：128B 宽 SIMD；v73 最多 4 个 HVX 线程，v75 6 个，v79+ 8 个 | `n_hvx`、`htp_ops_context_set_n_hvx()`、`hvx-*.h` 内核 |
| **HMX** | Hexagon Matrix eXtensions：32×32×32 脉动阵列，支持 FP16 与 INT8 | `hmx_queue`、`hmx-mm-*-kernels.h`、`HMX_LOAD_MPY_DEEP_*` |
| **VTCM** | Vector Tightly-Coupled Memory：紧耦合片上内存，典型 8MB，延迟低、带宽高 | `vtcm_alloc()`、`htp_vtcm_usable_size()`、每 op 的 VTCM layout |
| **L2** | 512KB–2MB 共享缓存 | `hex_l2fetch_block()`、batch 前后 `qurt_mem_cache_clean` |
| **DDR** | 与 CPU/GPU/NPU 统一编址的共享内存 | `rpcmem` 分配，CPU 可直接读写，DMA bypass L2 |
| **CDSP** | Hexagon 计算 DSP 域，`cdsp0`/`cdsp1`… | FastRPC domain、多物理核 |

几个关键数字（代码常量）：

- `HTP_OP_MAX_VMEM_DEFAULT = 3355443200`（≈3.125 GiB，单 session 虚拟地址预算；v73 设备上退化为 3000 MiB）；
- `HTP_OP_MAX_BUFS = 64`、`HTP_OP_MAX_TENSORS = 65534`、`HTP_OP_MAX_INPUTS = 10`、`HTP_OP_MAX_FUSED = 16`；
- `HTP_OP_MAX_NHVX = 8`、`HTP_OP_MAX_NTHREADS = 10`；
- VTCM guard：`HTP_VTCM_GUARD_SIZE = 128B`（尾部留白，允许 HVX 全宽尾载入）。

---

## 2. 总体架构：两端、三面、一条编译流水线

### 2.1 两端

Hexagon 后端由**两个独立编译产物**组成：

| 产物 | 运行位置 | 内容 |
|---|---|---|
| `libggml-hexagon.so` | Host（Android/Linux arm64，Windows arm64） | 注册/设备/缓冲区、图变换、kparams、opbatch、dspqueue 客户端、FastRPC 封装 |
| `libggml-htp-v{73,75,79,81,85}.so` | DSP（Hexagon） | IDL skeleton、op 解释器、HVX/HMX kernel、DMA/线程池/VTCM 管理 |

Host 侧在运行时根据 `DSPRPC_GET_DSP_INFO` 查到的 arch 版本选择对应的 `libggml-htp-vNN.so`，URI 形如：

```
file:///…/libggml-htp-v79.so?htp_iface_skel_handle_invoke&_modver=1.0&_dom=cdsp&_session=0
```

（见 `ggml/src/ggml-hexagon/ggml-hexagon.cpp:2360` 附近 `open_session`。）

对 ggml 而言，**一个 Hexagon session 就是一个 GPU 类型的 device**（`GGML_BACKEND_DEVICE_TYPE_GPU`，`ggml-hexagon.cpp:3271`），所以 `-ngl`、`--device`、tensor-split 等既有机制可以直接复用。

### 2.2 分层视图

[![Hexagon 后端分层架构](/images/AI/hexagon_overview.png)](/images/AI/hexagon_overview.png)

*图 1：应用 → ggml → host 后端 → 三张网 → DSP → 硬件（点击图片查看原图）*

### 2.3 一次推理的“三段式”

```
[编译期/首帧]  ggml 图 ──► repack ──► fusion ──► lower ──► kparams ──► opnode 列表（缓存）
[运行期/每帧]  opnode ──► opbatch（最多 2048 op）──► dspqueue ──► DSP
[DSP 执行]     opbatch ──► prep bufs/tensors ──► for op: execute_op() ──► HVX/HMX ──► response
```

注意“编译”发生在**首次执行该图**（`graph->uid` 命中则直接复用），而不是模型加载时；权重重排也是懒执行。

---

## 3. 通信机制

[![三张网：控制面、数据面、内存面](/images/AI/hexagon_communication.png)](/images/AI/hexagon_communication.png)

*图 4：FastRPC 建立世界，dspqueue 传递每帧，rpcmem/mmap 让两边看到同一块 DDR*

### 3.1 控制面：FastRPC IDL

`htp/htp_iface.idl` 定义了整个后端**唯一**的 RPC 接口：

```idl
interface htp_iface : remote_handle64 {
    AEEResult start(in uint32 sess_id, in uint64 dsp_queue_id, in uint32 n_hvx,
                    in uint32 n_hmx, in uint64 vtcm_size, in uint64 max_vmem, in uint32 power_mode);
    AEEResult stop();
    AEEResult mmap(in uint32 fd, in uint64 size);
    AEEResult munmap(in uint32 fd);
    AEEResult profiler(in uint32 mode, in htp_iface_pmu_conf pmu);
    AEEResult etm(in uint32 enable);
    AEEResult hwinfo(rout uint32 n_threads, rout uint32 n_hvx, rout uint32 n_hmx, rout uint64 vtcm_size);
};
```

特点：

- **只有 7 个方法，且都是会话级/低频操作**。每帧推理的数据通路完全不走 FastRPC invoke。
- `start()` 是真正的“会话启动”：导入 dspqueue、分配 VTCM、拉起 worker 线程、设置 DCVS/HMX 时钟、导入 power mode。
- `munmap()` 用于在 host 回收 IOVA 前**通知 DSP 侧丢弃映射**；`mmap()` 在 IDL 中保留但 host 侧当前未调用。真正的映射由 host 的 `fastrpc_mmap` 和 DSP 的 `HAP_mmap2` 完成，不经过 RPC 搬数据。

### 3.2 数据面：dspqueue

`dspqueue` 是高通提供的“共享内存队列 + 文件描述符传参”机制。Host 侧：

```cpp
dspqueue_create(domain_id, 0, req_q_size, rsp_q_size, nullptr, nullptr, ctx, &queue);
dspqueue_export(queue, &queue_id);          // uint64，交给 DSP
htp_iface_start(handle, sess_id, queue_id, …);
```

每个 batch：

```cpp
dspqueue_write(queue, 0, 1, &dbuf, sizeof(req), (uint8_t*)&req, DSPQUEUE_TIMEOUT);
```

- `req` 是 24 字节的 `htp_opbatch_req { seq, n_bufs, n_tensors, n_ops, n_traces }`，作为**带内消息**；
- `dbuf` 是**唯一一个 buffer 描述符** `{ ptr, fd, offset, size, flags }`，指向 pinned 共享内存里的一个 slot；
- `flags = DSPQUEUE_BUFFER_FLAG_FLUSH_SENDER | DSPQUEUE_BUFFER_FLAG_INVALIDATE_RECIPIENT`，由队列机制负责 cache 维护。

slot 的内部布局（`ggml/src/ggml-hexagon/ggml-hexagon.cpp:1802`）：

```
┌──────────────────────────────────────────────────────────────┐
│ htp_buf_desc bufs[n_bufs]        （每个 buffer: fd/base/size/flags）│
│ htp_tensor   tensors[n_tensors]  （每个张量: data 偏移/ne/nb/type）  │
│ htp_op_desc  ops[n_ops]          （opcode/params/kparams/src/dst）  │
│ htp_prof_desc profs[n_ops]       （可选，profiling）                │
│ htp_trace_desc traces[…]         （可选，Perfetto trace）           │
└──────────────────────────────────────────────────────────────┘
```

DSP 侧 `process_opbatch()`（`htp/main.c:1332`）按同样的顺序切分指针，`prep_op_bufs()` 把 `fd` 映射/复用为 DSP 虚拟地址，`prep_tensors()` 把 `tensor->data` 从“相对 buffer 的偏移”改成“绝对 VA”。

**流控**：

- `opt_opqueue = 8`：最多 8 个 batch 在途；`if (seq - batch_rsp_seq > depth)` 时先 `flush_pending()` 再投递。
- 响应必须严格有序：`GGML_ASSERT(rsp.seq == batch_rsp_seq + 1)`。
- Host 等待策略 `opt_oppoll`：0 阻塞、1 全轮询、>1 混合轮询预算（驱动支持 `read_noblock` 时默认 50ms，兼顾 decode 延迟与 prefill 省电）。
- DSP 侧 `htp_main_thread` 用 `dspqueue_peek(…, 50ms)`；`process_ops` 内再用 100×100µs 的 `dspqueue_read_noblock` 轮询，避免频繁进出 VTCM。

### 3.3 内存面：RPCMEM + fd + mmap

```
Host: rpcmem_alloc2(RPCMEM_HEAP_ID_SYSTEM, …) ──► CPU VA + DMA-BUF fd
      fastrpc_mmap(domain, fd, base, 0, size, FASTRPC_MAP_FD_DELAYED)
DSP:  HAP_mmap2(NULL, size, PROT_READ|PROT_WRITE, 0, fd, 0) ──► 32-bit DSP VA
      （v81+ 扩展模式：HAP_mem_request(HAP_MEM_MAP, HAP_MEM_FLAGS_EXTENDED_MAP)）
```

三类 buffer：

| 类型 | 标志 | 用途 |
|---|---|---|
| **pinned** | `FASTRPC_MAP_FD` | opqueue/fence 等小对象，常驻映射 |
| **delayed** | `FASTRPC_MAP_FD_DELAYED` | 权重/KV/计算 buffer，首次使用时映射 |
| **extended** | `FASTRPC_MAP_FD_DELAYED_EXTENDED` | v81+ 40 位地址（`GGML_HEXAGON_DMA64`），突破 32 位窗口 |

两个细节：

- 每个 buffer 分配时都 **4KB 对齐 + 尾部 4KB guard page**，HVX 尾部全宽向量 load 不会越界（`developer.md` “Memory buffers”）。
- 32 位窗口只有 ~3.5GB，装不下大模型。DSP 侧 `prep_op_bufs()` 维护 `HTP_MAX_MMAPS = 64` 个映射槽；当前 batch 需要的 buffer 若超出 `max_vmem`，先丢弃本批未使用的非 extended 映射；仍失败时**整段丢弃 32 位映射重映射（defrag）**。Host 侧 `mmap_buffers()` 则按 buffer 大小降序映射，降低碎片。

### 3.4 多设备/多会话同步

四种执行模式（`docs/backend/snapdragon/README.md`）：

| 模式 | 设备串 | 语义 |
|---|---|---|
| 单设备 | `HTP0:0` | 一个 session，动态映射窗口 |
| 层切分 | `HTP0:0,HTP0:1,…` | 同一物理 NPU 上多个虚拟 session，各自 3.5GB 窗口 |
| 张量切分 | `HTP0:0,HTP1:0` | 跨物理核，走 `ALLREDUCE` |
| 行切分 | `HTP0[0-1]` | 后端内部 mdev group，同一 op 广播到多个 session，按行分片 |

同步原语在 `htp/htp-fence.h`：

- 每个 device 一个 128B cache-line 对齐的 fence slot，放在所有 session 共享的 RPCMEM 里；
- `htp_fence_write()`：写 `seq/status` → `syncht` → `Q6_dccleaninva_A()`；
- `htp_fence_read()`：先 `dccleaninva` + `syncht` 再读；
- 单调递增 `seq`，用有符号差值比较 `(int32_t)(peer_seq - seq) >= 0` 防回绕；
- `MDEV_GROUP` op 在每个 batch 的**第一条**，负责把 `mdev_idx` 写进 op 参数并建立 barrier。

### 3.5 为什么这样设计（代价模型）

| 方案 | 每次交互开销 | 适用 |
|---|---|---|
| 每 op 一次 FastRPC | ~10–100µs 级，且 CPU 需陷入内核 | 不适合 LLM 的数千 op/帧 |
| 每 op 一次 dspqueue | ~1–5µs，仍偏高 | 不适合 |
| **每 batch 一次 dspqueue** | 一次往返 + 一次共享内存写 | ✅ 当前方案 |

批量化带来三个收益：摊销队列往返、让 DSP 侧连续执行保持 VTCM/L2 热度、允许 host 异步流水（decode 时可以提前返回）。

---

## 4. 推理流程

### 4.1 从 `llama_decode` 到后端

1. `llama_context` 构建计算图（`src/models/llama.cpp:93` 起）：`build_inp_embd` → 每层 `build_norm` / `build_qkv` / `build_rope` / `build_attn` / `build_ffn` → 最终 `build_norm` + `lm_head`。
2. `ggml_backend_sched` 对图做切分：逐节点问每个 backend 的 `supports_op`，连续可执行的节点形成一个 split；HTP 与 CPU 的交界插入 `cpy` 节点。
3. 调度器调用 `graph_optimize`（`ggml/src/ggml-backend.cpp:2008`）→ Hexagon 的 `ggml_backend_hexagon_graph_optimize`，在 split 内做“同激活 matmul 聚合”重排。
4. 对每个 split 调用 `ggml_backend_hexagon_graph_compute`。

### 4.2 `graph_compute` 的编译流水线

首次遇到某张图（`graph->uid` 与缓存不同）时，严格按序执行（`ggml-hexagon.cpp:2713`）：

| 序 | Pass | 作用 |
|---|---|---|
| 1 | `ggml_hexagon_graph_repack` | 把 `MUL_MAT/MUL_MAT_ID` 的 `src[0]` 懒重排为 32×32 tile，置 `HTP_TENSOR_TILED` |
| 2 | `htp_lower_reset_graph` | 清除 `LOWERED_F16` 标志，保证幂等 |
| 3 | `htp_fusion_tag_graph` | 给“单消费者”的 norm/scale/unary/binary/matmul 打 `FUSEABLE` |
| 4 | 构建 opnode + `htp_kparams_solve` | ggml op → `htp_op_code`，host 侧预算 kernel 参数；相邻节点尝试融合 |
| 5 | `htp_fusion_optimize_nodes` | 非相邻/回溯融合（NX_GLU、RMS_NORM_MUL_MM、GDN state…） |
| 6 | `htp_lower_graph` | 选根、把内部 F32 激活原地降为 F16、重解 kparams、改写描述符 |
| 7 | 缓存 `cached_nodes` + `cached_uid` | 后续同 uid 直接重放 |

命中缓存时跳过 1–6，直接进入 `enqueue_op` 循环。

> **一个容易误解的点**：权重 repack 并不发生在 `set_tensor()`。`ggml_backend_hexagon_buffer_set_tensor` 只做 memcpy（`ggml-hexagon.cpp:687`），真正重排发生在 `graph_repack`，即首帧执行时；文档中“during `set_tensor()` or via runtime repacking”描述的是设计意图，当前实现是纯运行期懒重排。

### 4.3 opbatch 组装

`enqueue_op()`（`ggml-hexagon.cpp:2029`）：

1. 注册输入/输出张量所属的 `ggml_hexagon_shared_buffer`（跨 session 时 `clone_buffer`，让每个 session 各自 mmap 同一个 fd）；
2. `fit_tensors()` 检查 batch 的 buffer 数/张量数/VMEM 预算是否放得下；
3. 若放得下且 `opt_opfusion`，尝试与上一个 op 融合；
4. 放不下或已满 → `flush_async()`；
5. 空 batch 先插入 `MDEV_GROUP`（多设备时）；
6. `add_op()` 把 opnode 序列化成 `htp_op_desc`，张量去重后写入 `htp_tensor`。

Batch 上限：`opt_opbatch = 2048` 个 op、64 个 buffer、约 `2048*4+14` 个张量。

### 4.4 提交

`flush_batch()`（`ggml-hexagon.cpp:1981`）：

1. `sort_buffers()` 按 buffer 大小降序排列（VA 碎片优化）；
2. `mmap_buffers()` 把所有未映射 buffer 映射进 DSP；
3. `++batch_req_seq`，`op_queue->push()` 把描述符数组 memcpy 进 pinned slot；
4. `dspqueue_write()` 投递（若队列满先 `flush_pending`）；
5. 多设备时对每个 sub-session 重复 3–4，`MDEV_GROUP.params[0]` 改成对应 `mdev_idx`；
6. `op_batch->reset()`。

### 4.5 DSP 侧执行

`process_opbatch()`（`htp/main.c:1332`）：

```c
L2 flush/invalidate 全 cache
prep_op_bufs()        // fd → VA，复用/淘汰/defrag
prep_tensors()        // 偏移 → 绝对 VA
work_queue_wakeup(); hmx_queue_wakeup();
for (i < n_ops) {
    memcpy(op_params / kernel_params)
    src[] / dst[] 指针解析
    htp_mdev_group_barrier()   // 多设备屏障
    status = execute_op(octx)  // 大 switch
}
dma_proxy_flush(); hmx_queue_suspend/flush(); work_queue_suspend();
L2 flush
htp_mdev_group_barrier()
dspqueue_write(rsp)
```

`execute_op()` 的 switch（`htp/main.c:938`）把 opcode 分派到 `htp/*-ops.c` 的 `op_*()` 入口；每个入口再通过 `work_queue_run(queue, worker, ctx, n_hvx)` 把行/块/头分给 HVX 线程组。

### 4.6 时序图

[![一帧推理的时序](/images/AI/hexagon_sequence.png)](/images/AI/hexagon_sequence.png)

*图 2：graph_compute 是异步的，真正等待发生在 synchronize*

关键点：`graph_compute` 本身是**异步**的，返回时 DSP 可能还在算；真正的等待发生在 `synchronize()` 或下一次 `flush_pending()`。

---

## 5. 模块关系

### 5.1 文件与职责

| 文件 | 侧 | 职责 | 依赖 |
|---|---|---|---|
| `ggml-hexagon.cpp` | Host | 注册表/设备/缓冲区、graph_compute、opbatch/opqueue、事件、多设备、环境变量 | opnode、fusion、lower、kparams、repack、drv |
| `htp-drv.cpp/.h` | Host | `dlopen libcdsprpc.so`、FastRPC/dspqueue/rpcmem 函数指针、domain 发现、arch 查询 | — |
| `htp-opnode.h/.cpp` | Host | opnode 抽象（opcode/params/kparams/inputs/outputs/fused）、格式化 | htp-ops.h |
| `htp-kparams.cpp/.h` | Host | `htp_op_remap`、每个 op 的 kernel 参数求解与合法性检查（dry-run） | 全部 |
| `htp-fusion.cpp/.h` | Host | 相邻融合 + 图级回溯融合、`FUSEABLE` 标记、融合上限 | 各 op solver |
| `htp-lower.cpp/.h` | Host | F32→F16 降精度、维度折叠、in-place 别名判定 | kparams |
| `htp-repack.cpp/.h` | Host | 权重 → 32×32 tile 重排/还原 | htp-tensor.h |
| `htp-common.h` | 共享 | flag 操作、F16 视图、`htp_ptr_map` | — |
| `htp/htp-ops.h` | 共享 | **线上协议**：opcode、数据类型、`htp_buf_desc`/`htp_tensor`/`htp_op_desc`/`htp_opbatch_req/rsp` | — |
| `htp/main.c` | DSP | IDL 实现、VTCM、线程池、`process_opbatch`、`execute_op` | htp-ctx.h、各 op |
| `htp/htp-ctx.h` | DSP | `htp_context` / `htp_ops_context`、op 入口声明 | dma/hmx/work queue |
| `htp/dma-queue.h` | DSP | DMA 描述符环、2D 拷贝、`dmpoll`/`dma_sync_write` | — |
| `htp/dma-pipeline.h` | DSP | 通用“双缓冲流水线”模板 | dma-queue |
| `htp/dma-proxy.c` | DSP | 独立 DMA 线程，把 DMA 与 HVX 计算解耦 | dma-queue |
| `htp/hmx-queue.c` | DSP | HMX 协处理器任务队列（单消费者线程） | — |
| `htp/work-queue.c` | DSP | HVX worker fork-join 线程池 | htp-thread |
| `htp/htp-tensor.h` | DSP | tile 常量、`htp_tensor_mdev_partition`、行宽计算 | — |
| `htp/htp-trace.h` | DSP | Perfetto trace 事件 | — |
| `htp/*-ops.c` | DSP | 各算子实现（约 40 个文件） | 对应 `hvx-*`/`hmx-*` |
| `htp/hvx-*.h` | DSP | HVX intrinsic 微内核（exp/sigmoid/norm/quant/mm…） | — |
| `htp/hmx-*.h` | DSP | HMX intrinsic 微内核（f16/w8a8/FA） | — |
| `stub/` | Host | 无 SDK/无硬件时的 FastRPC/dspqueue/rpcmem 替身，用于 host 侧单测 | — |

[![Host 与 DSP 的模块依赖](/images/AI/hexagon_module.png)](/images/AI/hexagon_module.png)

*图 5：两侧只通过 htp-ops.h 的 POD 协议耦合*

### 5.2 关键数据结构

```cpp
// host 侧，一个待执行的算子
struct htp_opnode {
    const ggml_tensor * node;
    htp_op_code         opcode;
    int32_t             params[16];         // 直接拷贝 ggml op_params
    int32_t             kernel_params[32];  // host 预算的 POD，≤128B
    htp_opvec<const ggml_tensor*, 16> fused;
    htp_opvec<const ggml_tensor*, 10> inputs;
    htp_opvec<const ggml_tensor*, 4>  outputs;
};

// 线上协议，DSP 侧看到的样子
struct htp_tensor {
    uint64_t data;      // host 填“相对 buffer 偏移”，DSP 改成绝对 VA
    uint32_t size, flags, type;
    uint16_t bi, ti;
    uint32_t ne[4], nb[4];
};
```

`kernel_params` 是这套设计的“灵魂”：**所有会影响 kernel 行为的形状/分块/除法 magic 都在 host 算好**，DSP 侧只做无分支的查表与循环。它被 `static_assert` 限制在 32×int32=128B 内，且必须是 POD、无指针。

---

## 6. LLM 网络图与算子映射

### 6.1 一个 decoder layer 的图

以 Llama/Qwen 的 dense 层为例（`src/models/llama.cpp:120`）：

[![一层 decoder 的 ggml 图与 HTP opcode 映射](/images/AI/hexagon_llm_ops.png)](/images/AI/hexagon_llm_ops.png)

*图 3：一层 decoder 从 13–14 个节点压缩到 8–10 个 opcode*

### 6.2 opcode 映射（核心子集）

| ggml op | HTP opcode | 引擎 | 实现文件 |
|---|---|---|---|
| `MUL_MAT` | `HTP_OP_MUL_MAT` | HVX / HMX f16 / HMX w8a8 | `matmul-ops.c`、`matmul-hvx.c`、`matmul-hmx-f16.c`、`matmul-hmx-w8a8.c` |
| `MUL_MAT_ID` | `HTP_OP_MUL_MAT_ID` | 同上（按 expert 分派） | `matmul-ops.c` |
| 多权重共享激活 | `HTP_OP_MUL_MAT_NX` / `_ID_NX` | 同上 | 融合产物 |
| `MUL_MAT` + bias | `HTP_OP_MUL_MAT_ADD` | 同上 | 融合产物 |
| `RMS_NORM` | `HTP_OP_RMS_NORM` | HVX（F32 累加） | `unary-ops.c` |
| `RMS_NORM`+`MUL` | `HTP_OP_RMS_NORM_MUL` | HVX | `unary-ops.c:4050` |
| `RMS_NORM`+`MUL`+`ADD` | `HTP_OP_RMS_NORM_MUL_ADD` | HVX | `unary-ops.c:3968` |
| `ROPE` | `HTP_OP_ROPE` | HVX（原地） | `rope-ops.c` |
| `FLASH_ATTN_EXT` | `HTP_OP_FLASH_ATTN_EXT` | HMX w8a8 / HMX f16 / HVX | `flash-attn-ops.c` |
| `SOFT_MAX` | `HTP_OP_SOFTMAX` | HVX（F32） | `softmax-ops.c` |
| `GLU`/`SWIGLU` | `HTP_OP_GLU_SWIGLU` 等 8 种 | HVX | `glu-ops.c` |
| `ADD`/`MUL`/`SUB`/`DIV` | `HTP_OP_ADD`/`MUL`/… | HVX | `binary-ops.c` |
| `GET_ROWS` | `HTP_OP_GET_ROWS` | HVX（支持反量化） | `get-rows-ops.c` |
| `SET_ROWS` | `HTP_OP_SET_ROWS` | HVX | `set-rows-ops.c` |
| `SSM_CONV`/`SSM_SCAN` | 同名 | HVX/HMX | `ssm-conv.c`、`ssm-scan-ops.c` |
| `GATED_DELTA_NET` | `HTP_OP_GATED_DELTA_NET` | HVX+HMX | `gated-delta-net-ops.c` |
| `CONV_2D`/`IM2COL` | 同名 | HVX | `conv2d-ops.c`、`im2col-ops.c` |

完整 opcode 见 `htp/htp-ops.h:58` 的 `enum htp_op_code`（约 100 项）。

### 6.3 融合规则（`htp-fusion.h`）

| flag | 模式 | 产物 |
|---|---|---|
| `FUSE_RMS_NORM_MUL` | norm + mul | `RMS_NORM_MUL` |
| `FUSE_RMS_NORM_MUL_ADD` | norm + mul + residual add | `RMS_NORM_MUL_ADD` |
| `FUSE_RMS_NORM_SCALE` | norm + scale | 改写 params |
| `FUSE_MUL_MAT_ADD` | matmul + bias/residual | `MUL_MAT_ADD` |
| `FUSE_MUL_MAT_NX` | 同激活多权重 matmul | `MUL_MAT_NX` |
| `FUSE_MUL_MAT_NX_GLU` | gate/up + SwiGLU | `MUL_MAT_NX_GLU` |
| `FUSE_RMS_NORM_MUL_MM` | norm 吸收进 matmul prologue | matmul 带 `norm_eps/norm_w_idx` |
| `FUSE_RMS_NORM_MUL_GLU` | norm + matmul + GLU | `RMS_NORM_MUL_GLU` |
| `FUSE_UNARY_MUL_GLU` | silu/gelu + mul | `GLU_*` |
| `FUSE_ALLREDUCE_ADD` | 张量并行 allreduce + residual | `ALLREDUCE_ADD` |
| `FUSE_GDN_CPY` / `GDN_STATE` | GDN 状态搬运 | 融合 |
| `FUSE_CONCAT_SSM_CONV` / `SSM_CONV_L2_NORM` / `SSM_CONV_SILU` | Mamba2 | 融合 |
| `FUSE_REPEAT_GET_ROWS` | repeat + get_rows | 单 GET_ROWS |

上限 `HTP_OP_MAX_FUSED = 16`。融合后**仍然是一个 opcode**，不是 op 内嵌套 op；`fused` 只是 host 侧账本，用于日志名（`RMS_NORM+MUL`）。

### 6.4 精度策略

| 层 | 默认 | 可调 |
|---|---|---|
| 权重 | 原始 GGUF 量化类型（Q4_0/Q4_K/Q6_K/MXFP4/F8_E4M3…），重排为 tile | — |
| Matmul 引擎 | W8A8 INT HMX（`--hex-mm-select 3`） | 2=FP16 HMX，1=HVX，0=CPU |
| 激活（matmul 内） | 动态 u8 量化，K-group 2048，零点 0x80 | `GGML_HEXAGON_MM_FWHT` 控制 FWHT |
| 图内中间激活 | F16（`--hex-oplower 1`） | 0=保持 F32 |
| Norm/Softmax 归约 | F32 | — |
| KV cache | q8_0 / f16（q4_0 不支持 FA） | `-ctk/-ctv` |
| 边界 | 受 `GGML_PREC_F32` 保护，不降 F16 | 模型/算子可标 |

### 6.5 MoE、线性注意力、多模态

- **MoE**：`MUL_MAT_ID` 按 expert 分派，`SET_ROWS/GET_ROWS` 做 token 重排；权重按 expert 维度 tiling；`ADD_ID`/`MUL_ID` 处理路由加权。
- **Mamba2 / hybrid**：`SSM_CONV`（depthwise 因果卷积，携带跨 token 状态）+ `SSM_SCAN`（选择性扫描，分 phase 的 HMX 版本）。
- **Qwen3-Next / GDN**：`GATED_DELTA_NET`，chunk 内大 matmul 交给 HMX，chunk 间状态由 `htp_fuse_gdn_state` 维持。
- **DeepSeek 稀疏注意力**：`LIGHTNING_INDEXER`（块得分 + top-k）、`DSV4_HC_PRE/POST/COMB`。
- **多模态**：`CONV_2D/CONV_2D_DW/IM2COL/POOL_2D/UPSCALE` 覆盖 ViT 主干。

---

## 7. 深潜：MUL_MAT 如何工作

### 7.1 权重 tiling

矩阵 `[ne0=K, ne1=N]` 被切成 `ceil(N/32) × ceil(K/32)` 个 32×32 tile，按 `tile_idx = ct * n_k_tiles + kt` 连续存放。每类量化的 tile 字节数固定（`htp/htp-tensor.h:15`）：

| 类型 | tile 字节 | 说明 |
|---|---|---|
| F16 | 2048 | 32×32×2B |
| Q4_0 / IQ4_NL | 576 | 512B quants + 64B FP16 scales |
| Q4_1 | 640 | 512 + 128（d,m） |
| Q5_0 / Q5_1 | 704 / 768 | 含第 5 位平面 |
| Q8_0 | 1088 | 1024 + 64 |
| Q6_K | 896 | 含 FP16 scales |
| Q2_K | 336 | 无损 tiling |
| MXFP4 / NVFP4 | 544 / 576 | E8M0 / UE4M3 scale |
| Q1_0 / Q2_0 | 576（K=128 / 64） | 1/2-bit |

tile 的字节序是 **4-K-grouped（vrmpy order）**：列 `k=0..31` 分成 8 组，每组 4 列，存放在 `4*row + (k%4)`。这样一条 128B HVX 向量 load 就覆盖 32 行的同一组 4 列，直接喂给 `Q6_Vw_vrmpyacc_VwVbVb`。

### 7.2 分块求解（VTCM 预算）

`htp_kparams_solve_hmx_mm` 不做拍脑袋分块，而是解一个带约束的优化问题：

- 每个 N 列 tile 的边际成本、每个 M 行 tile 的边际成本、每个 (M,N) 单元的边际成本；
- 固定开销 = 区域数 × 2048 + 256B bias bank + LUT；
- 在 `act_hvx = n_hvx, n_hvx/2, …` 上外层循环，`nc` 从大到小，内层解出 `mc`；
- 评分 = `mblocks*m_cost + nblocks*n_cost`，同分比 tail waste、再比 tile 面积；
- 结果写进 `m_chunk/n_chunk/vtcm_size/n_prefetch`，DSP 侧直接照做。

`M > 32` 时启用 pipeline，权重/输出/残差各双缓冲；否则单缓冲。

### 7.3 两条执行路径

**Decode（M ≤ 4，HVX GEMV）**

```
per worker i:
  ct_start..ct_end = 该 worker 的 32 通道 tile 区间
  for d in 0..n_prefetch-1: DMA(tile -> slot d)
  for ct in range:
      w = dma_pop()                     // 等上一块
      vec_dot_32x1(w, act)              // HVX vrmpy
      DMA(next_tile -> 同一个 slot)      // 环形复用
  一次 DMA 写回 dst 片段
```

**Prefill（M > 32，HMX 2D 流水线）**

```
for mr in 0..M step m_chunk:
    HVX 打包激活 tile -> VTCM
    push W(0), W(1)
    dequant W(0) -> scratch
    hmx_push(QK/MM task 0)
    for i in 1..n_chunk-1:
        dma_pop()  == W(i)
        dequant W(i)
        hmx_pop()                          // 等 i-1
        hmx_push(task i)                   // 与写回并行
        transfer_output(i-1) + bias/scale
        DMA(out -> dst)
        push W(i+2)
    epilogue: 排空最后一块
```

HMX 任务通过 `hmx_queue_push()` 交给独立的 HMX 消费者线程；HVX 线程同时做反量化、激活打包、输出 epilogue，实现“协处理器 + 向量单元”的双流水。

[![MUL_MAT 的权重环与流水线](/images/AI/hexagon_matmul_pipeline.png)](/images/AI/hexagon_matmul_pipeline.png)

*图 6：权重环、VTCM 双缓冲与 HMX/HVX 重叠*

### 7.4 W8A8 与 FWHT

- 权重每次 op 现场从 tile 反量化成 int8：`hmx_w8a8_rescale_weight_chunk()`，每 2048 个 K 元素一组，产出 int8 tile + fp32 scale + 256B bias bank；
- 激活按 4 行一步量化成 u8（零点 0x80），每组求 absmax 得 `d_a`；
- HMX 执行 u8×s8 点积，bias bank 修正零点；
- **FWHT（Fast Walsh-Hadamard Transform）**：沿 K 每 32 个元素做正交旋转，`(Hx)·(Hw) = x·w`，把激活离群值摊平，显著改善 int8 动态范围。默认只对 `Q6_K/Q8_0/F8_E4M3` 开启（`opt_mm_fwht=1`），可强制全开。

代价：多一次旋转（O(K log K) 但常数很小），收益是 W8A8 精度可用；这是“默认配置”能在 Q4_0 上保持精度的关键。

---

## 8. 其它算子深潜

### 8.1 Flash Attention

三条路径（`htp-kparams.cpp:441`）：

| 路径 | 条件 | 精度 |
|---|---|---|
| HMX W8A8 | `opt_fa_select>=3` 且 K/V 均 Q8_0，DK/DV≤768 且 32 对齐 | int8 QK/PV + F32 softmax/O |
| HMX F16 | VTCM 放得下 | F16 tile + F32 累加 |
| HVX | 兜底 | F16 计算 + F32 O 累加 |

HVX 路径把 QK^T、online softmax、PV 融合在一个逐块循环里：`Br=1`、`Bc=64`，块内 row-max → 修正因子 `ms=exp2((m_prev-m_new)*log2e)` → `P=exp2((s-m_new)*log2e)` → `l_new=l_prev*ms+ΣP` → `O = O*ms + P·V`。decode 且 KV 块数足够时，再做 **split-KV**：多个 HVX 线程各算一段 KV，最后按 `(m,l)` 做 log-sum-exp 合并。

GQA/MQA：`kv_head = q_head / G`；当 mask 不随头发散时，把同 KV head 的连续 `G_local≤8` 个 Q 头打包进一次 KV 遍历，摊薄 K/V 的 DMA 与 softmax 分母。

KV cache 量化：q8_0 在 HVX 路径先反量化成 F16 再算；在 W8A8 路径保留 Q8_0 原始行，由 `fa_w8a8_k_prep/v_prep` 转 int8 tile。**q4_0 KV 不支持 FA**，solver 直接拒绝，节点回落 CPU。

### 8.2 RMS_NORM

两遍式 F32 归约：先 `Σx²` → `rsqrt(mean+eps)` → 第二遍缩放。纯行划分，`n_hvx` 个线程各拿连续行；行太宽放不进 VTCM 时改为“列分块两遍法”。F16 的 128/256 宽有特化内核（128 宽还有 8 行一批的版本）。

### 8.3 RoPE

原地计算（`dst==src`），支持 NORMAL/NEOX/MROPE/IMROPE/VISION。`ne1 < HTP_ROPE_SPAD_BLOCK` 时先把 cos/sin 表批量算进 VTCM，主循环直接查表，避免每行重算 `powf`。

### 8.4 Softmax / GLU / Binary

- Softmax：6 种 prep × 8 种主 kernel（F16/F32、有无 sink），max/exp 全 F32，写回时转 F16。
- GLU：8 个变体，SwiGLU = `sigmoid(x0)*x1`；F32 与 F16 各一条 kernel 链。
- Binary：host 侧分类为 `SAME_SHAPE/ROW_BCAST/SCALAR/COMPLEX/REPEAT/ADD_ID/MUL_ID/CHUNKED`，DSP 侧按分类走不同循环。

---

## 9. 性能、调优与观测

### 9.1 关键开关

| 环境变量 | 默认 | 作用 |
|---|---|---|
| `GGML_HEXAGON_DEVICES` | `HTP0` | 设备/会话拓扑 |
| `GGML_HEXAGON_NHVX` | 全部 | HVX 线程数 |
| `GGML_HEXAGON_VTCM_SIZE` | HW 报告值 | 覆盖 VTCM |
| `GGML_HEXAGON_MM_SELECT` | 3 | 3=W8A8 HMX，2=F16 HMX，1=HVX，0=CPU |
| `GGML_HEXAGON_MM_FWHT` | 1 | 0/1 auto/2 always |
| `GGML_HEXAGON_OPLOWER` | 1 | 内部 F32→F16 |
| `GGML_HEXAGON_OPFUSION` | 1 | 融合开关/位掩码 |
| `GGML_HEXAGON_OPFILTER` | — | 正则禁用某些 op，强制回落 |
| `GGML_HEXAGON_OPPOLL` | 50（驱动支持 read_noblock 时；否则 0） | 0 阻塞 / 1 轮询 / N ms 混合 |
| `GGML_HEXAGON_POWER_MODE` | burst | DCVS/HMX 时钟档位 |
| `GGML_HEXAGON_PROFILE` | 0 | 1/2/3 + PMU 事件 |
| `GGML_HEXAGON_VERBOSE` | 0 | op 级日志 |

### 9.2 多设备怎么选

- 模型 < 3.5GB：单 session 最简单；
- 模型略大：单 session + 动态映射（有换页开销）；
- 模型远大于 3.5GB 或多模型并发：层切分到多个虚拟 session；
- 有多个物理 NPU：张量切分（跨核 allreduce）或行切分（backend 内部 mdev）。

注意：同一物理 NPU 上的多个虚拟 session **共享 VTCM**，只是各有 3.5GB 地址窗口；VTCM 通过 `HAP_compute_res_acquire_cached` 串行化，因此层切分不会让同核并行。

### 9.3 观测

- `GGML_HEXAGON_VERBOSE=1`：打印每个 op，格式为 `name : 权重 K:N × 激活 K:M → 输出 N:M : 权重类型 × 激活类型 → 输出类型 : session 映射 : flags`（例如 `3072:8192 x 3072:1 -> 8192:1 : q4_0 x f32 -> f32`）。
- `GGML_HEXAGON_PROFILE=1|2|3`：每 op 的 usecs/cycles/PMU；3 还会抓 trace。
- `scripts/snapdragon/ggml-hexagon-profile.py` 做后处理；trace 可进 Perfetto。
- `scripts/snapdragon/ggml-hexagon-inspect.py` 检查寄存器 spill / 浮点提升 / 软件除法。

### 9.4 官方示例数字

README 中 Llama-3.2-1B Q4_0 在 v79 上：pp128 ≈ 169 t/s，tg64 ≈ 51 t/s；GPT-OSS-20B 四虚拟 session：pp ≈ 51 t/s，tg ≈ 18 t/s。这些是工程参考值，随机型/散热/驱动变化很大。

### 9.5 设计取舍与启示

1. **图级编译，而不是算子级 JIT。** 重排、融合、降精度、分块都在 host 一次算好并按 `graph->uid` 缓存；DSP 侧只做“查表 + 循环”。代价是首帧延迟与缓存失效策略，收益是每帧零编译开销。
2. **批 RPC，而不是逐算子 RPC。** 把“通信开销”变成“批大小”的函数；2048 个 op 的批让一次队列往返摊到每个 op 上几乎为零。这也是为什么 `OPBATCH` 与 `OPQUEUE` 是最值得调的两个参数。
3. **tile 几何同时讨好两套硬件。** 32×32×2B = 2048B 正好是 HMX 的输入 tile，32 行 × 4B = 128B 正好是 HVX 的向量宽度；一次重排同时服务 GEMV 与 GEMM，不需要两套权重布局。
4. **host 预计算 kernel_params。** 把分支、除法、形状判断从 DSP 热路径移到 host，用 128B 的 POD 传递。这让 kernel 可以无分支展开，但也带来“host/kernel 两侧必须严格对齐”的维护成本（`developer.md` 专门有一节强调）。
5. **3.5GB 窗口 + 滑动映射，而不是分页。** 用“整 buffer map/unmap”换简单与可预测；代价是换页粒度高、IOVA 会碎片化，需要 defrag 兜底。
6. **VTCM 串行化是硬约束。** 多虚拟 session 解决的是地址空间，不是算力；真要并行必须跨物理核（张量切分/行切分）。

---

## 10. 限制、风险与演进方向

**限制**

1. **实验性后端**：日志明确标 `(experimental)`，API/格式可能变。
2. **3.5GB/session 地址窗口**：大模型必须切分或动态映射；动态映射有 IOVA 碎片与换页开销。
3. **VTCM 是串行资源**：同物理核多 session 不能真并行；VTCM 不足时 op 直接回落 CPU。
4. **KV 量化受限**：FA 只支持 F16/Q8_0，q4_0 KV 会退回 CPU。
5. **精度风险**：默认 W8A8 + F16 中间激活，激活离群值大的模型可能出现退化；需要按 README 表格逐级降级（FWHT→F32 中间态→FP16 HMX）。
6. **驱动/固件依赖**：unsigned PD、dspqueue、HAP_mmap2、DMA64 都与驱动版本强相关。

**演进方向（代码中可见）**

- `GGML_HEXAGON_STUB`：无硬件也能在 x86/arm64 上测 host 侧 pass（支持/融合/降精度/重排/批处理/缓存/多设备调度）。
- 更多量化类型（MXFP4/NVFP4/F8_E4M3/Q1_0/Q2_0）与更多融合（GDN/SSM/DSV4）。
- 多设备 allreduce、reduce-scatter、fence 协议持续完善。
- 行切分（mdev）把张量并行下沉到后端内部，减少 host 侧通信。

---

## 11. 附录

### 11.1 一次 batch 的完整字段流

```
host: opnode[opcode, params, kparams, src tensors, dst tensors]
  → htp_op_desc[opcode, flags, params[16], kernel_params[32], src[10], dst[4]]
  → htp_tensor[data(offset), size, flags, type, bi, ti, ne[4], nb[4]]
  → htp_buf_desc[base, size, flags, fd]
  → dspqueue_write(req{seq,n_bufs,n_tensors,n_ops}, buffer{fd,offset,size})
DSP: prep_op_bufs(fd→VA) → prep_tensors(offset→VA) → execute_op
```

### 11.2 参考

- 源码：`ggml/src/ggml-hexagon/`（host 与 htp 两个子树）
- 文档：`docs/backend/snapdragon/README.md`、`developer.md`、`linux.md`、`windows.md`
- 构建：`scripts/snapdragon/build.py`、`docs/backend/snapdragon/CMakeUserPresets.json`
- 工具：`scripts/snapdragon/ggml-hexagon-profile.py`、`ggml-hexagon-inspect.py`、`test-hexagon-stub.py`
- 交互式视图：[/assert/AI/hexagon-view.html](/assert/AI/hexagon-view.html)（6 张图，可缩放）
- 上游：`ggml-org/llama.cpp`，commit `6790357`

### 11.3 术语

| 术语 | 含义 |
|---|---|
| HTP | Hexagon Tensor Processor，高通 NPU 的 DSP 侧 |
| HVX | Hexagon Vector eXtensions，128B SIMD |
| HMX | Hexagon Matrix eXtensions，32×32 矩阵引擎 |
| VTCM | Vector Tightly-Coupled Memory，片上 SRAM |
| IOVA | I/O 虚拟地址，DSP 侧看到的地址空间 |
| RPCMEM | FastRPC 共享内存分配器（DMA-BUF） |
| dspqueue | 高通共享内存队列 + fd 传参机制 |
| opbatch | 一批 op 描述符 + 张量 + buffer 的集合 |
| kparams | host 预计算的 kernel 参数（≤128B） |
| mdev | multi-device，后端内部的多核/多 session 行切分 |
