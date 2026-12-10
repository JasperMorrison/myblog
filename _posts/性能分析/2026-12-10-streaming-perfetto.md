---
layout: post
title: "流式 Perfetto 调研：从内核 ftrace/atrace 到 TracePacket"
categories: 性能分析
tags: Perfetto ftrace atrace trace_processor 流式 AI生成
author: Jasper
---

{::options toc_levels="2..2" /}

* content
{:toc}

本文基于 Perfetto `main` 分支源码与 proto 定义，拆解从内核 ftrace、atrace 到 `TracePacket` 的完整链路，并比较两条流式路线：adb 流 + trace_processor 增量，以及自研二进制解析。结论先行：`perfetto -o -` 默认并不是流式的，真正可用的出口是 `write_into_file`；TP 的增量可见性受 sorter 和 flush 标记约束；自研解析适合 sched/atrace 子集，不适合重造通用 SQL 引擎。



> **AI 生成说明**：本文由 AI 根据公开资料整理生成；数据与结论请以原始论文和实测为准。

## 0. 结论先行

1. **“kernel trace → atrace → perfetto trace”不是严格的三层流水线。** atrace 是用户态写 `trace_marker` 的 API，内核把它记录成 ftrace 的 `print` 事件；它和 `sched_switch` 等内核 tracepoint 一样，都是先进入**每 CPU 的 ftrace ring buffer**，再由 `traced_probes` 翻译成 protobuf。Perfetto trace 只是这些事件加上元数据之后的**序列化/传输格式**，不是另一套数据源。
2. **`perfetto -o -` 默认不是流式的。** ring-buffer 模式下，`perfetto` CLI 只在 tracing 停止后调用一次 `ReadBuffers()`，之前什么都没有；而且 `PacketWriter` 用 stdio 写文件，不逐包 flush。真正的流式路径是 **`write_into_file: true`**：服务把 trace 周期性地直接写进事先传过去的 fd（`-o -` 时就是 stdout）或设备文件。前者可以做到低延迟，后者可以 `tail -f`。
3. **trace_processor 支持增量 `Parse`，但“增量可见性”受 sorter 控制。** `Parse` 可以反复喂 chunk，两次 push 之间可以查询；但 sched/slice 这类事件要等 sorter 抽取后才进表。sorter 的增量抽取依赖 trace 里的 **flush / read-buffer 标记**，而这些标记只在 `write_into_file` 模式下周期性出现。普通 `-o -`（ring buffer + 结束时一次性读回）在 EOF 前查询，sched/slice 很可能为空。
4. **HTTP RPC 没有 `/flush` 端点。** 截至 v59/main，`trace_processor_shell --httpd` 只暴露 `/parse`、`/query`、`/notify_eof` 等；想在远端强制把 sorter 里的数据推出来，只能依赖 trace 自带的 flush 标记，或者改用进程内 C++ API 调 `TraceProcessor::Flush()`（强制 Flush 可能把尚未到齐的跨 CPU 事件提前物化，需配合迟到上界和 `sorter_push_event_out_of_order` 监控，不适合无脑逐 chunk 调用）。
5. **两条路线都可行，但定位不同：**
   - **路线 A（adb 流 + trace_processor 增量）**：工程量小，天然拥有完整 SQL / metrics / 生态；代价是内存和 CPU 高、可见延迟通常 0.5–5 s、受 sorter 和 flush 策略约束。适合“近实时分析平台”。
   - **路线 B（自研解析 TracePacket）**：对 sched/atrace 这个子集，完全可以做到 100 ms 级、低内存、可定制；代价是要自己维护 protobuf 字段、compact_sched、序列/丢失、时钟、atrace 状态机，长期有兼容性成本。适合“实时时间线/监控”，不适合重造一个通用 SQL 引擎。
   - **推荐：双通道/分阶段。** 同一份 adb 字节流 tee 成两份：一份落盘供 trace_processor 做离线/按需 SQL，一份喂轻量实时解析器做 UI。先用 A 打通并标定延迟，再决定是否把 B 做深。

---

## 1. 先把“流式”定义清楚

“实时流式 Perfetto”至少要拆成五个指标，否则方案讨论会失焦：

| 指标 | 含义 | 典型目标 |
|---|---|---|
| 端到端延迟 | 应用调用 `atrace_begin()` 到 PC 上出现该 slice 的时间 | 交互式 < 100–300 ms；可接受 < 1 s |
| 刷新粒度 | 多长时间推一批新数据到 UI | 100–500 ms |
| 完整性 | 是否丢事件、是否乱序、是否缺口可见 | 丢失可检测、可标注 |
| 吞吐 | 设备每秒产生的 trace 字节数 / 事件数 | sched+atrace 常见 1–10 MB/s |
| 资源 | PC 端内存/CPU、设备端额外开销 | 可长时间运行 |

“流式”不等于“把文件边写边 `cat` 出来”。真正要解决的是：**数据在哪个环节被缓冲、被排序、被物化，以及 UI 查询时能看到哪个时间点之前的数据**。

---

## 2. 端到端链路总览

```
┌────────────────────────────── Android 设备 ──────────────────────────────┐
│                                                                          │
│  App / Framework                                                         │
│    atrace_begin("doFrame") ──write()──> /sys/kernel/tracing/trace_marker  │
│    Perfetto SDK TrackEvent ──SMB──> traced                               │
│                                                                          │
│  Kernel ftrace（每 CPU 一个 ring buffer，覆盖写）                          │
│    sched_switch / sched_waking / cpu_frequency / binder / ...            │
│    trace_marker 写入被记录为 ftrace/print（字符串）                        │
│                              │                                           │
│                              ▼                                           │
│  traced_probes（linux.ftrace data source）                                │
│    read(trace_pipe_raw) 按页读取 → 解析 ftrace ABI → FtraceEventBundle     │
│    （可选 compact_sched）→ 写 producer SMB                                │
│                              │                                           │
│                              ▼                                           │
│  traced（tracing service）                                                │
│    多 producer 汇聚 → 中央 trace buffer → TracePacket 序列                 │
│    两种消费方式：                                                          │
│      A. ring buffer + 结束时 IPC ReadBuffers（非流式）                     │
│      B. write_into_file + fd（周期直写，流式）                             │
│                              │                                           │
└──────────────────────────────┼───────────────────────────────────────────┘
                               │ adb exec-out / adb shell tail -f
                               ▼
┌────────────────────────────── PC ────────────────────────────────────────┐
│  TracePacket 字节流（外层是 Trace 消息，field 1 重复 TracePacket）          │
│      ├─> tee 落盘 *.pftrace ──> trace_processor（离线 SQL / metrics）      │
│      └─> 轻量增量解析器 ──> 实时时间线 / 告警 / 自定义聚合                  │
└──────────────────────────────────────────────────────────────────────────┘
```

这条链路里有三个容易混淆的点：

1. **atrace 不是内核 trace 的上层。** 它是用户态字符串标记，最终也变成 ftrace 事件（`ftrace/print`），和 sched 事件并列。
2. **Perfetto trace 不是“另一种 trace”。** 它是上述事件经过 protobuf 包装、排序、补充元数据后的传输格式。
3. **“实时”主要卡在 flush 和 sorter，而不是 adb 带宽。** 默认配置下，服务可能 5 s 才 flush 一次；TP 还要等 sorter 安全窗口。只优化 adb 没有意义。

### 2.1 先澄清 adb 的方向

讨论里常说的“把 perfetto 二进制通过 adb 上传到 PC”，容易把三样东西混在一起：

| 操作 | 方向 | 传输对象 | 用途 |
|---|---|---|---|
| `adb push` | PC → 设备 | config、定制 perfetto 可执行文件等 | 部署 |
| `adb pull` | 设备 → PC | **已录制完成的 trace 文件** | 离线分析，不是流式 |
| `adb exec-out` | 设备 → PC | **stdout 字节流**（trace 数据） | 流式传输，二进制安全 |

- `perfetto` 可执行文件本身是**设备端 consumer**，它不能跑在 PC 上直接读设备的 ftrace；PC 端跑的是 `trace_processor`。
- 真正需要“传到 PC”的是 **trace 字节流**（`.pftrace`/protobuf），不是 `perfetto` 这个程序。
- 传二进制必须用 `adb exec-out`；`adb shell` 可能分配 pty，做 CR/LF 转换，protobuf 会被破坏。

---

## 3. 内核 ftrace：数据的源头

### 3.1 tracefs 与每 CPU ring buffer

Android/Linux 的 ftrace 通过 tracefs 暴露（常见挂载点 `/sys/kernel/tracing`，旧内核 `/sys/kernel/debug/tracing`）。关键文件/目录：

| 路径 | 作用 |
|---|---|
| `trace` | 人类可读的完整快照（读时可能暂停写入） |
| `trace_pipe` | 文本流，消费式读取，适合 `cat` 调试 |
| `trace_pipe_raw` | **二进制页流**，按页返回；Perfetto 走这条 |
| `per_cpu/cpuN/trace_pipe_raw` | 每 CPU 的二进制页流 |
| `per_cpu/cpuN/stats` | 该 CPU 的读写计数、丢失计数等 |
| `events/<group>/<event>/enable` | 打开/关闭具体 tracepoint |
| `events/<group>/<event>/format` | 事件二进制布局，`traced_probes` 据此生成解析表 |
| `buffer_size_kb` | 每 CPU ring buffer 大小 |
| `tracing_on` | 总开关 |
| `trace_clock` | 时间戳时钟（Perfetto 通常用 boot） |

每个 CPU 有独立的 ring buffer，写入路径不需要跨 CPU 锁；因此**事件到达顺序 ≠ 全局时间顺序**。跨 CPU 的全局排序只能按时间戳做，这正是后面 sorter 存在的原因。

ring buffer 是**覆盖写**的：生产速度超过消费速度时，最旧的数据被覆盖。`traced_probes` 在 bundle 上打 `lost_events`，`FtraceStats` 里还有更细的统计。流式系统必须把“丢了多少、从哪开始丢”暴露给 UI，否则看到的是“看起来连续、实际有洞”的假象。

### 3.2 Perfetto 如何读内核数据

`traced_probes` 的 `CpuReader` 对每个 CPU 的 `trace_pipe_raw` fd 做**非阻塞 `read()`，一次读一页**（通常是 4 KB），然后按 ftrace 页头 + 事件记录解析：

- 每次 read 返回的是一页（或页的剩余部分），内核保证页内记录完整；不足一页说明追上了写指针。
- 读循环有“页填充率”启发式：读到的页填充低于半页，认为已追上 writer，本轮停止。
- 单次 tick 每 CPU 最多读 256 页（约 1 MB），避免高带宽时饿死事件循环；没读完就立即重新排队。
- 解析时按 `format` 生成的 `ProtoTranslationTable` 把二进制字段映射到 protobuf 字段；未知事件可以走 generic descriptor。

这条路径的关键配置是 `drain_period_ms`：默认 **100 ms**，允许 1 ms–60 s；新内核（6.9+）还支持 `drain_buffer_percent`，按水位触发读取，把空闲时的 tick 放宽到 1 s。也就是说，**内核到用户态的第一跳默认就有 ~100 ms 的批处理延迟**，这是后面延迟预算的起点。

### 3.3 时间戳与时钟域

ftrace 事件的时间戳来自 `trace_clock`。Perfetto 默认希望它是 **boot**（`CLOCK_BOOTTIME`，包含 suspend，跨 CPU 一致）。如果不是 boot，`FtraceEventBundle` 会带：

- `ftrace_clock`：实际使用的时钟类型；
- `ftrace_timestamp` / `boot_timestamp`：同一瞬间的两个时钟读数，用于对齐。

`trace_processor` 用 `ClockTracker` 做时钟域转换；自研解析器如果只处理 ftrace + atrace，通常同一个时钟域，可以不做转换，但**必须检查 bundle 是否声明了非 boot 时钟**，否则和 TrackEvent/其他数据源混在一起会错位。

### 3.4 compact_sched：高容量 sched 事件的压缩编码

`sched_switch` / `sched_waking` 是最高频的事件之一。`FtraceConfig.compact_sched.enabled` 打开后，`traced_probes` 不再为每个事件发一个完整 `FtraceEvent`，而是在 bundle 里放一个 `CompactSched`：

- `intern_table`：本 bundle 内唯一的 comm 字符串表；
- `switch_timestamp`：**delta 编码**的时间戳，第一个绝对、后续相对前一个；
- `switch_prev_state`、`switch_next_pid`、`switch_next_prio`、`switch_next_comm_index`：按事件排列的数组；
- waking 同理。

这能显著减小 trace，但解析器必须按 bundle 解压、重建事件，再和其他事件一起按时间排序。**任何“只解析 FtraceEvent.event”的自研解析器，遇到 compact_sched 会直接丢光 sched 数据**——这是路线 B 的第一个必答题。

---

## 4. atrace：用户态标记如何进入 ftrace

### 4.1 atrace 是什么

`atrace` 是 Android 的用户态 tracing API（`libcutils`），核心是把字符串写到 tracefs 的 `trace_marker`：

```
/sys/kernel/tracing/trace_marker
```

应用/框架调用 `atrace_begin(ATRACE_TAG_VIEW, "doFrame")`，libcutils 拼出 `B|<tgid>|<name>` 并 `write()`；`atrace_end()` 写 `E`。内核把这次写入记录成一个 ftrace 事件（Perfetto 走的是 `ftrace/print`，字段 `buf` 是原始字符串），于是它和 sched 事件一起进入同一个 per-CPU ring buffer。

**关键认知：atrace marker 是“字符串事件”，不是结构化的内核 tracepoint。** 它的语义（B 是开始、E 是结束、S/F 是异步）完全由用户态约定和 `trace_processor` 的 `SystraceParser` 解释。这套字符串格式就是 legacy systrace 格式，所以 TP 里负责解析它的类叫 `SystraceParser`，而不是 `AtraceParser`。

### 4.2 marker 语法（trace_processor 实际支持的）

```text
B|tgid|name               同步 slice 开始（线程）
E 或 E|tgid               同步 slice 结束（同一线程栈）
C|tgid|name|value         计数器（进程）
S|tgid|name|cookie        异步 slice 开始（进程 + name）
F|tgid|name|cookie        异步 slice 结束
I|tgid|name               瞬时事件（线程）
N|tgid|track|name         指定 track 的瞬时事件（进程 + track）
G|tgid|track|name|cookie  指定 track 的异步开始（进程 + track）
H|tgid|track|cookie       指定 track 的异步结束（也接受带 name 的变体）
```

几个容易踩的细节（都能在 `systrace_parser.h` 里看到）：

- `B/E` 的 `tgid` 是**进程 id**，而 ftrace 事件自带的 `pid` 是**线程 id**；TP 用 `UpdateThread(pid, tgid)` 把两者关联起来，slice 落在**线程 track**上。
- `S/F` 落在**进程级异步 track**，key 是 `(upid, name)` + cookie；Android 历史上存在“不可嵌套的 async slice”兼容逻辑（例如 PowerManager 的 wakelock），不能假设 S/F 严格配对。
- `C` 的 `tgid` 可能是占位值/无关值（内核线程等），TP 明确不假设 `pid ∈ tgid`，而是按 tgid 分组。
- `E` 允许不带 tgid（Flutter 等非 Android trace），此时按 pid 找线程。
- 还有 `trace_event_clock_sync:` 这类特殊字符串，TP 会单独处理。

### 4.3 Perfetto 如何打开 atrace

Perfetto 并不自己实现 atrace 的 category 逻辑，而是：

1. 通过 `FtraceConfig.atrace_categories` / `atrace_apps` 拿到类别和应用；
2. 在设备上执行 `/system/bin/atrace --async_start --only_userspace <categories> [-a apps]`（Android P+ 支持 `--only_userspace`）；
3. 自己通过 tracefs 打开对应的内核 tracepoint；
4. 只要配置了 atrace，就额外打开 `ftrace/print` 事件，用来接收 marker 字符串。

`atrace` 设置的是全局系统属性（`debug.atrace.tags.enableflags`、`debug.atrace.app_*`），所以：

- 多会话并发时 atrace 状态会互相影响；secondary ftrace instance 明确不支持 atrace；
- `atrace_apps` 不配，应用的 marker 可能根本不会被 libcutils 发出；
- atrace 是全局开关，不是“只对当前 trace 生效”的隔离机制。

### 4.4 `print` 与 `tracing_mark_write` 别搞混

这是读源码时最容易误解的一处：

- **通用 atrace（libcutils → trace_marker）**：Perfetto 打开 `ftrace/print`，收到 `PrintFtraceEvent { buf }`，由 `SystraceParser::ParsePrintEvent` 解析 B/E/C/S/F…。
- **厂商显示驱动自己的 `tracing_mark_write` 事件**（group 如 `mdss`、`sde`、`dpu`、`g2d`、`mali`、`lwis`）：映射到 `TracingMarkWriteFtraceEvent { pid, trace_name, trace_begin }`，由 `ParseKernelTracingMarkWrite` 处理。

所以 `FtraceEvent.tracing_mark_write = 80` 这个字段**不是**通用 atrace 的主路径；通用 atrace 走 `print = 3`。自研解析器如果只盯 80，会漏掉绝大多数应用 marker。

> 补充：不同内核/Android 版本里，`trace_marker` 在内核侧显示的事件名可能仍叫 `tracing_mark_write`，但 Perfetto 的**通用 atrace 解析入口**是 `PrintFtraceEvent`（`ftrace/print`）+ `SystraceParser`。判断依据应该是 Perfetto 实际写出的 proto 字段，而不是内核事件名。

### 4.5 atrace 与 Perfetto SDK TrackEvent 的区别

| | atrace | Perfetto SDK TrackEvent |
|---|---|---|
| 数据形态 | 字符串 marker（`B/E/C/S/F` 等） | 结构化 protobuf（name iid、category、args、track uuid、flow） |
| 名称/参数 | 字符串拼接，无类型 | interned 字符串表 + 类型化 args |
| track | 线程/进程/隐式 async track | 显式 TrackDescriptor，可自定义轨道 |
| 应用改造成本 | 低（已有 atrace 宏） | 中（集成 SDK，初始化 tracing） |
| 解析复杂度 | 低（字符串状态机） | 高（interning、descriptors、时钟、序列） |
| 适用 | 系统/应用已有埋点 | 需要丰富语义、跨进程 flow、长期演进 |

`atrace_categories_prefer_sdk` 允许某些 category 优先走 SDK；但存量应用大多还是 atrace。**如果目标是“先看到应用/系统的实时时间线”，atrace 子集是性价比最高的起点。**

---

## 5. traced_probes 与 traced：从内核页到 TracePacket

### 5.1 traced_probes

`linux.ftrace` data source 负责：

1. 根据 `FtraceConfig` 配置 tracefs（buffer 大小、事件、tracer、clock、print filter 等）；
2. 启动 `CpuReader`，按 tick / watermark 从 `trace_pipe_raw` 读页；
3. 用 `ProtoTranslationTable` 把内核二进制事件翻译成 `FtraceEvent`；
4. 聚合成 `FtraceEventBundle`（一个 bundle 对应一个 CPU 的一次读取批次）；
5. 通过 producer 的共享内存（SMB）交给 `traced`。

bundle 里除了事件，还有：

- `cpu`：哪个 CPU；
- `lost_events`：这一批之前是否丢过；
- `compact_sched`：压缩的 sched 事件；
- `ftrace_clock` / `ftrace_timestamp` / `boot_timestamp`：时钟对齐；
- `previous_bundle_end_timestamp`：上一个 bundle 的结束时间，用于判断跨 CPU 的初始有效时间；
- `error`：解析错误（ABI 不匹配、短事件等）。

### 5.2 traced（tracing service）

`traced` 是中央服务：

- 多个 producer（traced_probes、应用 SDK、其他 data source）通过 SMB 写入；
- 每个 producer/writer 有 `trusted_packet_sequence_id`，服务保证**同一 sequence 内有序、无洞、无重复**；
- 服务把数据汇聚进中央 trace buffer；
- consumer（`perfetto` CLI）通过 IPC 读取，或者服务按 `write_into_file` 配置直接写文件/fd。

### 5.3 两种消费模式，决定“是否流式”

**模式 A：ring buffer + IPC ReadBuffers（默认 `perfetto -o -`）**

- tracing 期间，数据只存在中央 ring buffer；
- `perfetto` CLI 在 tracing 停止后才调用一次 `ReadBuffers()`；
- 读回的数据经 `PacketWriter` 用 `fwrite` 写文件/stdout；
- 结论：**录制期间 PC 收不到数据；停止后一次性 burst**。`adb exec-out perfetto ... -o -` 在停止前是“静默”的。

**模式 B：write_into_file（真正的流式基础）**

- 配置 `write_into_file: true`；
- `output_path` 为空时，`perfetto` 把 `-o` 打开的 fd（可以是 stdout）通过 IPC 传给服务；
- `output_path` 非空时，服务在设备上创建文件并直接写；
- 服务按 `file_write_period_ms`（默认 **5000 ms**，最小 **100 ms**）周期性 `ReadBuffers` 并 `writev` 到 fd；
- 每个写周期会写入 `TracingServiceEvent` 标记（flush 开始/结束、read-buffer 完成），这些标记是下游增量解析的关键；
- 结论：**这是 Perfetto 官方提供的“准实时流式”模式**，也是路线 A 能成立的前提。

`perfetto` CLI 的关键代码路径可以证明这一点：

- ring buffer 模式下，`OnTracingDisabled()` → `ReadbackTraceDataAndQuit()` → `ReadBuffers()`，只有一次；
- `write_into_file` 模式下，`packet_writer_` 不会被创建，`EnableTracing()` 会带上 `output_file_fd`，服务直接写；
- `PacketWriter` 的析构才 `fflush`，普通 `-o -` 没有逐包 flush 的保证。

### 5.4 flush 策略：延迟的真正开关

`TraceConfig` 里和实时性直接相关的字段：

| 字段 | 作用 | 默认/约束 |
|---|---|---|
| `file_write_period_ms` | 服务多久把中央 buffer 写一次到文件/fd | 默认 5000 ms；最小 100 ms |
| `flush_period_ms` | 周期性向所有 data source 发 Flush，强制提交数据 | 高频 flush 有性能代价；文档明确说用于“quasi-real-time streaming” |
| `write_flush_mode` | v54+：控制写文件前是否 flush | `AUTO`/`UNSPECIFIED`：写周期 ≤5 s 时每 **5 s** 才 flush 一次；`WRITE_FLUSH_ENABLED`：每次写前 flush；`WRITE_FLUSH_DISABLED`：不主动 flush，尊重 `flush_period_ms` |
| `fflush_post_write` | 每次写后是否 `fdatasync` | 默认不 sync；影响持久化，不影响 adb 可见性 |
| `drain_period_ms` | traced_probes 读内核 ring buffer 的周期 | 默认 100 ms；最小 1 ms |
| `drain_buffer_percent` | 按水位触发读取 | 内核 6.9+；可降低空闲延迟 |

**默认配置的真实延迟**：写周期 5 s + AUTO 每 5 s flush + probes 100 ms 级 drain + TP 排序/查询，端到端很容易到 **5–10 s**。这不是 adb 慢，而是 flush 策略保守。

**低延迟配置**（v54+）大致是：

```text
write_into_file: true
file_write_period_ms: 100
write_flush_mode: WRITE_FLUSH_ENABLED   # 每次写前 flush
```

旧版本没有 `write_flush_mode` 时，用 `flush_period_ms: 100` + `file_write_period_ms: 100` 做近似，并在目标机上实测；不同 Android/Perfetto 版本的默认 flush 行为并不完全一致。

---

## 6. TracePacket：流式解析到底要处理什么

### 6.1 外层 framing 很简单

trace 文件是一个序列化的 `Trace` 消息：

```proto
message Trace {
  repeated TracePacket packet = 1;
}
```

所以字节流就是：

```
0x0A <varint length> <TracePacket payload> 0x0A <len> <payload> ...
```

`perfetto` 的 `PacketWriter` 和服务端 `WriteIntoFile` 都是这么写的。**切包本身不难**：读 tag、读 varint 长度、等够字节、切出 payload。难的是 payload 的语义和跨包状态。

> 注意：`trace.proto` 明确说“流式场景可以直接发 `TracePacket`，不必包在 `Trace` 容器里”。本文讨论的 `perfetto -o -` / 落盘文件是**带容器**的；如果你对接的是某个直接发 `TracePacket` 的 API，framing 需要按那个 API 的约定处理，不能假设一定有外层 `0x0A`。TP 的 `/parse` 通常能自动识别两种形态，但自研解析器要明确自己吃的是哪一种。

### 6.2 关键字段

`TracePacket`（节选，字段号来自 `trace_packet.proto`）：

| 字段号 | 名称 | 说明 |
|---|---|---|
| 1 | `ftrace_events` | `FtraceEventBundle`，内核事件主通道 |
| 2 | `process_tree` | 进程/线程树 |
| 6 | `clock_snapshot` | 时钟域快照 |
| 8 | `timestamp` | 包时间戳（默认 trace clock） |
| 10 | `trusted_packet_sequence_id` | 序列 id；interning/增量状态的作用域 |
| 11 | `track_event` | Perfetto SDK 的结构化事件 |
| 12 | `interned_data` | 字符串/描述符 interning 表 |
| 13 | `sequence_flags` | `SEQ_INCREMENTAL_STATE_CLEARED` / `SEQ_NEEDS_INCREMENTAL_STATE` |
| 33 | `trace_config` | 本次 trace 配置 |
| 42 | `previous_packet_dropped` | 本序列之前是否丢包 |
| 45 | `system_info` | 系统信息 |
| 58 | `timestamp_clock_id` | 时间戳所属时钟域 |
| 59 | `trace_packet_defaults` | 序列级默认值 |

`FtraceEventBundle`（字段号来自 `ftrace_event_bundle.proto`）：

| 字段号 | 名称 | 说明 |
|---|---|---|
| 1 | `cpu` | CPU |
| 2 | `event` | 重复的 `FtraceEvent` |
| 3 | `lost_events` | 本 bundle 之前是否丢过 |
| 4 | `compact_sched` | 压缩 sched |
| 5 | `ftrace_clock` | 非 boot 时钟类型 |
| 6/7 | `ftrace_timestamp` / `boot_timestamp` | 时钟对齐 |
| 8 | `error` | 解析错误 |
| 10 | `previous_bundle_end_timestamp` | 上一 bundle 的结束时间 |

`FtraceEvent`（字段号来自 `ftrace_event.proto`）：

| 字段号 | 事件 | 备注 |
|---|---|---|
| 1 | `timestamp` | ftrace 时钟 |
| 2 | `pid` | 内核线程 id（不是 tgid） |
| 3 | `print` | `PrintFtraceEvent { ip=1, buf=2 }`，**通用 atrace 走这里** |
| 4 | `sched_switch` | `prev_comm/prev_pid/prev_prio/prev_state/next_comm/next_pid/next_prio = 1..7` |
| 11 | `cpu_frequency` | 调频事件 |
| 13 | `cpu_idle` | idle 事件 |
| 20 | `sched_waking` | `comm/pid/prio/success/target_cpu = 1..5` |
| 80 | `tracing_mark_write` | 厂商显示驱动的 mark，不是通用 atrace |

### 6.3 为什么“按 0x0A 切包 + 看到 sched_switch 就输出”会错

1. **跨包状态**：`trusted_packet_sequence_id` 不同，interning/默认值不同；`sequence_flags` 会清空增量状态；`previous_packet_dropped` 表示序列有洞，必须跳过直到下一次 `SEQ_INCREMENTAL_STATE_CLEARED`。
2. **compact_sched**：sched 事件可能不在 `FtraceEvent` 里，而在 `CompactSched` 的数组里，且时间戳是 delta 编码。
3. **乱序**：bundle 按 CPU 到达，时间戳跨 CPU 交错；atrace 的 B/E 可能在不同 CPU 上、由同一线程迁移产生。必须做**带窗口的时间排序**，不能边到边输出。
4. **时钟域**：非 boot 时钟需要 `ftrace_timestamp`/`boot_timestamp` 对齐；TrackEvent 还可能带自己的 `timestamp_clock_id`。
5. **interning**：如果还要解析 TrackEvent，`interned_data` 是增量的、按序列的，丢了 clear 包就会把 name/category 解析错。
6. **atrace 的状态机**：B/E 栈、S/F cookie、G/H track、计数器、tgid 0、非 UTF-8、跨包字符串等，都不是“看到字符串就完事”。

---

## 7. 路线 A：adb 流 + trace_processor 增量解析

### 7.1 两种落地方案

**A1：`write_into_file` + `-o -`（fd 直写 stdout）**

```bash
# 设备上的 config 里：
#   write_into_file: true
#   output_path 留空
adb exec-out perfetto -c /data/local/tmp/live.cfg -o - | <PC 端 bridge>
```

- 服务把 stdout fd 通过 IPC 拿走，周期性 `writev` 到 adb 管道；
- 没有 stdio 缓冲问题；
- bridge 一边 `tee` 落盘，一边把 chunk POST 给 trace_processor；
- 客户端断开（adb 断线）时，服务写 fd 失败，会话可能中止；需要重连/重启策略。

**A2：`write_into_file` + 设备文件 + `tail -f`**

```bash
# config: write_into_file: true, output_path: /data/misc/perfetto-traces/live.pftrace
adb shell perfetto --background -c /data/local/tmp/live.cfg
adb exec-out tail -f -c +0 /data/misc/perfetto-traces/live.pftrace | <PC 端 bridge>
```

- 抗短连接抖动更好，PC 可以从文件偏移续读；
- 需要处理文件创建/清理、权限、`tail` 的缓冲；
- `--detach` + `output_path` 可以做到“录制与消费解耦”，但 PC 断线期间的数据仍在设备文件里。

> 注意：`adb pull` 是录制结束后的离线拷贝，不是流式；`adb shell` 可能分配 pty 并做换行转换，传输二进制必须用 `adb exec-out`。

### 7.2 trace_processor 的增量能力

C++ API（`include/perfetto/trace_processor/trace_processor.h`）：

- `Parse(TraceBlobView)`：可反复调用，**两次 push 之间可以查询**；
- `Flush()`：强制把 sorter 中缓冲的数据推到表里，供查询/后处理；
- `NotifyEndOfFile()`：结束，只能调一次。

`Parse` 的注释明确说“It is possible to make queries between two pushes”，所以 TP 不是“每次重跑”，而是一个**有状态的长生命周期实例**。错误做法是每来一个 chunk 就启动一次 `trace_processor_shell` 重新解析整个文件——那是 O(N²)。

另一个常见误区是“让 TP 直接读正在增长的文件”。`trace_processor_shell <file>` 是在启动时按文件内容解析的，不会 follow 文件增长；要实现流式，必须由 bridge 把新 chunk 通过 `/parse` 追加给同一个 TP 实例，或者用进程内 C++ API 反复 `Parse`。

### 7.3 sorter：增量可见性的关键

TP 的流水线大致是：

```
字节流 → tokenizer → TraceSorter（按时间排序的窗口）→ 各 importer → 表 → SQL
```

`TraceSorter` 的注释说得很直白：

- 为了支持 streaming，排序在**窗口**内进行；
- 事件在 sorter 的 staging area 里，直到：
  1. 观察到 tracing service 的 **Flush / ReadBuffer 事件**；
  2. 或者到达 EOF；
- **增量抽取只适用于 `write_into_file` trace**；ring buffer trace 只在结束时一次性读回，sorter 会全量排序。

代码里 `NotifyReadBufferEvent()` 还要求 `flushes_since_extraction_ >= 2` 才真正抽取。一次完整的服务 flush 周期通常会产生 `flush_started` 和 `all_data_sources_flushed` 两个标记，再加上 `read_tracing_buffers_completed`，正好满足“2 次 flush 后遇到 read-buffer”这个条件；具体以实际 trace 内容为准。

这解释了两个现象：

- **普通 `perfetto -o -` 在 EOF 前查不到 sched/slice**：没有增量标记，sorter 一直攒着；
- **`write_into_file` 能看到“准实时”数据**：服务每个写周期都插入这些标记，sorter 可以安全地抽取到某个时间点。

实践上，UI 应该把“当前已物化的时间水位”显示出来（例如查询 `select max(ts) from slice`，或 TP 的 `trace_bounds`），否则用户会误以为“没有新事件”等于“系统空闲”。水位线之后的区域应标注为“尚未解析”，而不是画成空白。

### 7.4 HTTP RPC 的能力与缺口

`trace_processor_shell -D --http-port 9001` 暴露的端点（`src/trace_processor/rpc/httpd.cc`）包括：

- `/parse`：追加 trace 字节；
- `/query`：执行 SQL，流式返回结果；
- `/notify_eof`：结束；
- `/status`、`/compute_metric`、`/trace_summary`、`/export`、`/rpc`、`/websocket` 等。

**没有 `/flush`**。所以：

- 如果 trace 本身带 flush/read-buffer 标记（`write_into_file`），HTTP 增量查询可以工作；
- 如果是普通 ring buffer trace，HTTP 端无法强制 sorter 抽取，查询会一直看不到 sched/slice，直到 `notify_eof`；
- 想在远端强制 flush，只能改 `httpd.cc` 增加端点并重新编译 TP，或者用进程内 C++ API。

把“让数据可见”的机制归纳一下：

| 机制 | 触发方式 | 适用 | 主要风险 |
|---|---|---|---|
| 服务端 flush/read-buffer 标记 | `write_into_file` 的周期写 | **推荐**，安全窗口由服务端界定 | 延迟受 flush/写周期约束 |
| 显式 `TraceProcessor::Flush()` | 调用方每 chunk 强制 | 原型、可接受少量迟到 | 跨 CPU 迟到导致 out-of-order |
| `NotifyEndOfFile()` | 结束时一次 | 离线分析 | 没有实时性 |

### 7.5 能不能直接对每个 chunk 调 `Flush()`？

可以，而且这是不少原型的做法；但它把“安全窗口”的责任从服务端转移给了调用方：

- `Flush()` 会把 sorter 当前所有事件强制抽出，不等待“未来是否还有更早时间戳的事件”；
- 后续 chunk 如果带来更早的事件（其他 CPU 延迟到达、SMB/central buffer 排队、producer 调度延迟），就会出现 out-of-order；TP 会计入 `sorter_push_event_out_of_order`，严重时导致 slice 嵌套/时长错误；
- 如果每 100 ms Flush，而你能保证最坏迟到 < 100 ms，风险可控；否则应优先使用 `write_into_file` 的服务端 flush/read-buffer 标记，让服务端来界定安全窗口；
- `Flush()` 的文档定位是“为后续 Parse 做后处理（去混淆、符号化等）前，把当前数据推到表里”，不是强一致的实时排序协议。

结论：**Flush 是“可用但需要标定”的手段，不是免费的实时开关。** 如果业务能接受少量迟到/丢弃，并且监控 `sorter_push_event_out_of_order` 与丢失统计，可以先用它快速打通；否则按 7.3 的服务端标记路径做。

### 7.6 延迟预算（量级）

| 阶段 | 默认 | 可调 | 量级 |
|---|---|---|---|
| atrace 写入 → 内核 ring buffer | 立即 | — | µs |
| 内核 → traced_probes | 100 ms tick | `drain_period_ms` 1 ms+；`drain_buffer_percent`（6.9+） | 1–100 ms |
| probes → 服务 buffer | 服务 flush 触发 | `flush_period_ms`、`write_flush_mode` | 0–5 s |
| 服务 → adb | 写周期 5 s | `file_write_period_ms` 100 ms+ | 100 ms–5 s |
| adb → PC | 即时 | USB/TCP | ms |
| TP 解析 + sorter + 查询 | 依赖标记 | 查询间隔、增量 SQL | 10 ms–1 s |

**默认总延迟约 5–10 s；调好后约 200–500 ms 是合理目标。** 具体数值必须在目标设备上测，不能只看配置。

### 7.7 路线 A 的限制

- **内存**：TP 的列式存储 + sorter + 解析状态会随 trace 增长；无限流式需要定期轮转/截断，TP 不会自动淘汰旧数据。
- **查询成本**：每次刷新跑复杂 SQL 会随表增大而变慢；实时面板应使用时间过滤、预聚合或较短刷新间隔。
- **metrics 的完整性**：很多 metric 假设完整 trace；EOF 前的结果可能不完整，不要拿它做实时告警。
- **未闭合 slice**：正在进行的 slice、未完成的栈可能要到结束/EOF 才最终化，UI 要能处理“暂时缺失”。
- **版本差异**：`write_flush_mode` 是 v54+/Android 26Q1+；旧版本行为不同，必须做版本矩阵。
- **断线恢复**：TP 的序列/时钟状态不能从中间接续；断线后要么重启 TP + 新 trace，要么从文件偏移续传但接受缺口。
- **无法自定义解析语义**：想加厂商事件、特殊聚合，需要改 TP 或写 SQL，不如自研灵活。

### 7.8 路线 A 适合什么

- 需要 **SQL / metrics / 完整 Perfetto 生态**；
- 能接受 **0.5–2 s** 的可见延迟；
- 希望尽快打通端到端，而不是投入解析器开发；
- 数据可以落盘，离线分析是主要价值。

---

## 8. 路线 B：自研解析 TracePacket

### 8.1 可行性判断

**可行，但只建议做“子集”。** 对 sched + atrace + cpu_freq/idle 这个子集，所需状态机是可控的；对“完整 TraceEvent + 任意 SQL + 所有 vendor 事件”，就是重造 trace_processor，投入产出比很低。

### 8.2 解析器分层

1. **Framing**：`0x0A` + varint + payload；处理半包、粘包、超长包。
2. **Packet 层**：解 `TracePacket`，按 `trusted_packet_sequence_id` 维护状态；处理 `sequence_flags`、`previous_packet_dropped`、`clock_snapshot`。
3. **Ftrace bundle 层**：解 `FtraceEventBundle`；处理 `lost_events`、非 boot 时钟、`compact_sched`；把多 CPU 事件放进按时间排序的窗口。
4. **事件层**：`sched_switch`、`sched_waking`、`print`（atrace）、`cpu_frequency`、`cpu_idle`。
5. **状态机**：
   - sched：每个 CPU 当前 tid、每个 tid 的运行/等待区间、按进程聚合 CPU 时间；
   - atrace：每线程 B/E 栈、每进程 S/F async map、G/H track、C 计数器、I/N 瞬时事件；
   - 进程/线程：从 `sched_switch.comm`、atrace `tgid`、`process_tree` 包补充名称；
   - 时钟：默认 boot；非 boot 用 bundle 的 `ftrace_timestamp`/`boot_timestamp` 对齐。
6. **输出层**：增量事件、聚合统计、滚动窗口；给 UI 推送 delta，而不是每次全量重绘。

### 8.3 最小可用子集

第一版只做：

- `sched_switch`（含 compact_sched）；
- `ftrace/print` 的 `B/E/C/S/F`；
- `cpu_frequency`（可选）；
- `clock_snapshot`（只用于校验/对齐）；
- 丢失标记（`lost_events`、`previous_packet_dropped`）。

先不做：

- TrackEvent / interned_data（要做就得处理完整 interning、track descriptor、args）；
- 所有 vendor ftrace 事件（按需加，不要试图全覆盖）；
- SQL / metrics（用固定聚合替代）；
- 多时钟域混排（先只支持 boot）。

### 8.4 复杂度与工作量（经验判断）

| 模块 | 子集 | 完整 |
|---|---|---|
| framing + packet | 小 | 小 |
| ftrace bundle + compact_sched | 中 | 中 |
| sched 状态机 | 中 | 中 |
| atrace 状态机（含 G/H/N、异常） | 中 | 大 |
| interning + TrackEvent | 不做 | 很大 |
| 时钟/序列/丢失 | 中 | 大 |
| 测试与兼容性 | 持续 | 持续 |

- 子集版：**千行级**代码 + 测试，几周可到可用；
- 完整版：**万行级**，需要长期维护，且会不断追 Perfetto proto 演进。

### 8.5 性能预期

- 解析开销与事件率线性；对 1–10 MB/s 的手机 trace，单线程 C++/Rust 通常足够；Python 需要控制事件量或把热路径下沉到 C。
- 内存是 O(活跃线程 + 未闭合 slice + 窗口)，远小于 TP 的全量列式存储。
- 真正的瓶颈通常不是 protobuf 解析，而是**排序窗口、UI 渲染、以及 atrace 高频 marker 的状态机**。

### 8.6 路线 B 的限制

- 没有 SQL/metrics；每加一个视图就要写代码；
- 厂商事件/内核版本差异要逐个适配；
- proto 字段/语义变化要跟进；
- 丢包、乱序、时钟异常的处理必须自己实现；
- 做不好会出现“看起来实时、实际数据有洞/错位”的问题，比 TP 更难保证正确性。

### 8.7 路线 B 适合什么

- 目标是**实时时间线/监控**，只需要 sched + atrace 子集；
- 要求 **< 300 ms** 延迟、低内存、可嵌入设备/桌面；
- 需要自定义聚合/告警/交互，不想被 SQL 引擎约束；
- 愿意接受长期维护成本。

---

## 9. 对比与推荐

### 9.1 对比表

| 维度 | A：adb 流 + TP 增量 | B：自研解析 |
|---|---|---|
| 延迟 | 0.5–5 s（配置依赖） | 50–300 ms（设计良好时） |
| 语义完整性 | 高（Perfetto 全量语义/SQL/metrics） | 仅实现的事件子集 |
| 开发成本 | 低–中（bridge + 配置 + TP） | 中–高（状态机 + 兼容性） |
| 运行成本 | 高（内存/CPU 随 trace 增长） | 低（流式状态） |
| 扩展性 | SQL/生态强，自定义弱 | 自定义强，SQL 弱 |
| 正确性风险 | sorter/可见性/版本差异 | 自研状态机/丢包/时钟 |
| 维护成本 | 跟 TP 版本 | 跟 proto/内核/厂商事件 |
| 最适合 | 近实时分析平台、离线为主 | 实时时间线、监控、嵌入式 |

### 9.2 推荐架构：双通道

```
adb exec-out perfetto -c live.cfg -o -
        │
        ├── tee → live.pftrace（落盘，供 TP 离线/按需 SQL）
        │
        └── 轻量解析器 → 实时 UI / 告警 / 自定义聚合
```

- 实时 UI 不被 TP 的 sorter/内存拖累；
- 需要深挖时，对落盘文件跑 TP，得到完整 SQL/metrics；
- 两边共用同一份字节流，避免“实时看到的”和“离线分析的”不一致；
- 如果一定要“实时 SQL”，再让 TP 并行消费同一流（接受 0.5–2 s 延迟和内存成本）。

### 9.3 分阶段建议

1. **第 0 阶段：标定**
   - 用 `write_into_file` + `file_write_period_ms=100` + 合适的 flush 模式；
   - 在应用里每 100 ms 打一个带序号的 atrace marker；
   - PC 端记录到达时间，测端到端延迟、抖动、丢失；
   - 同时验证 TP 在 `/parse` 后能否看到新数据（对比带/不带 flush 标记）。
2. **第 1 阶段：路线 A 打通**
   - adb 流 → tee → TP HTTP `/parse` → 查询；
   - 确认延迟是否满足业务；不满足再考虑 B。
3. **第 2 阶段：路线 B 子集**
   - 只做 sched_switch + atrace B/E/C/S/F + compact_sched；
   - 用 TP 对同一份 trace 跑 SQL 做“对照组”，校验 slice 数、时长、CPU 占用；
   - 再逐步加 cpu_freq/idle、process_tree、更多 atrace 语义。
4. **第 3 阶段：产品化**
   - 滚动窗口/轮转、断线重连、丢失可视化、版本兼容矩阵、性能回归。

### 9.4 决策树

```
需要任意 SQL / metrics / 完整语义？
├─ 是 → 路线 A（write_into_file + 低延迟 flush + TP）
│        └─ 延迟仍 >1s？→ 双通道，实时 UI 用 B 子集
└─ 否 → 只需要 sched/atrace 实时时间线？
         ├─ 是 → 路线 B 子集（TP 仅做离线校验）
         └─ 否 → 先明确需求，再决定；不要默认重造 TP
```

---

## 10. 关键坑清单

1. **把 `perfetto -o -` 当流式**：ring buffer 模式只在停止后读回；必须用 `write_into_file`。
2. **用 `adb shell` 传二进制**：pty 可能做 CR/LF 转换；用 `adb exec-out`。
3. **忽略 flush 策略**：默认 5 s 写周期 + AUTO 5 s flush；不调配置就谈不上实时。
4. **在 HTTP RPC 上找 `/flush`**：没有；要么靠 trace 标记，要么改 TP/用 C++ API。
5. **对每个 chunk 强制 `Flush()`**：会破坏全局时间序；用服务端 flush 标记划定的安全窗口。
6. **忽略 compact_sched**：sched 事件可能完全不在 `FtraceEvent` 里。
7. **把 `print` 和 `tracing_mark_write` 搞混**：通用 atrace 走 `print=3`；厂商显示事件才是 `80`。
8. **把 atrace 的 tgid 当 tid**：B/E 的 track 是线程 tid，进程分组靠 tgid 关联。
9. **忽略序列/丢包**：`previous_packet_dropped`、`sequence_flags`、`lost_events` 必须处理，否则 interning/时间线会错。
10. **忽略非 boot 时钟**：`ftrace_clock` 非 0 时要对齐，否则和 TrackEvent 混排会错位。
11. **断线后直接续传**：TP 状态不能从中间接续；需要新会话或接受缺口。
12. **无限增长**：TP 内存随 trace 增长；实时场景要轮转/截断。
13. **把 metrics 当实时指标**：很多 metric 假设 EOF；实时面板不要依赖。
14. **忽略版本差异**：`write_flush_mode`、`atrace_userspace_only`、`drain_buffer_percent` 都有版本门槛；配置要按设备能力降级。
15. **忽略权限/SELinux**：`output_path` 必须在允许目录；`atrace_apps` 不配可能没有应用 marker；user build 限制更多。

---

## 11. 建议的验证清单

在目标设备上至少做这些实验，再决定路线：

1. **流式是否存在**：`perfetto -o -`（ring buffer）vs `write_into_file + -o -`，观察停止前 PC 是否收到字节。
2. **端到端延迟**：应用每 100 ms 打带序号的 marker，PC 记录到达时间；分别测默认配置与低延迟配置。
3. **TP 可见性**：`/parse` 若干 chunk 后 `/query` 查 `select count(*) from slice` / `sched`；对比 `write_into_file` 与普通 trace。
4. **丢失检测**：故意让 PC 端慢消费/暂停，观察 `lost_events`、`previous_packet_dropped`、`FtraceStats`。
5. **吞吐上限**：逐步提高 sched/atrace 频率，测 adb 带宽、TP CPU、解析器 CPU。
6. **断线恢复**：拔 adb / kill bridge，观察 perfetto 会话行为，验证重连/重启策略。
7. **版本矩阵**：至少在两个 Android/Perfetto 版本上验证 flush 行为与字段支持。

---

## 12. 参考资料

以下链接指向 Perfetto `main` 分支（2026-12），用于核对本文的字段号与行为：

**格式与协议**

- `Trace` / `TracePacket`：<https://github.com/google/perfetto/blob/main/protos/perfetto/trace/trace.proto>、<https://github.com/google/perfetto/blob/main/protos/perfetto/trace/trace_packet.proto>
- `FtraceEventBundle`：<https://github.com/google/perfetto/blob/main/protos/perfetto/trace/ftrace/ftrace_event_bundle.proto>
- `FtraceEvent` 字段号：<https://github.com/google/perfetto/blob/main/protos/perfetto/trace/ftrace/ftrace_event.proto>
- `sched_switch` / `sched_waking`：<https://github.com/google/perfetto/blob/main/protos/perfetto/trace/ftrace/sched.proto>
- `print`：<https://github.com/google/perfetto/blob/main/protos/perfetto/trace/ftrace/print.proto>
- 厂商 `tracing_mark_write`：<https://github.com/google/perfetto/blob/main/protos/perfetto/trace/ftrace/mdss.proto>
- `TracingServiceEvent`：<https://github.com/google/perfetto/blob/main/protos/perfetto/trace/perfetto/tracing_service_event.proto>
- `TraceConfig`：<https://github.com/google/perfetto/blob/main/protos/perfetto/config/trace_config.proto>
- `FtraceConfig`：<https://github.com/google/perfetto/blob/main/protos/perfetto/config/ftrace/ftrace_config.proto>

**生产端**

- CLI 输出路径 / `ReadBuffers`：<https://github.com/google/perfetto/blob/main/src/perfetto_cmd/perfetto_cmd.cc>
- 文件 framing / `fflush`：<https://github.com/google/perfetto/blob/main/src/perfetto_cmd/packet_writer.cc>
- 内核页读取：<https://github.com/google/perfetto/blob/main/src/traced/probes/ftrace/cpu_reader.cc>
- 读取 tick / flush：<https://github.com/google/perfetto/blob/main/src/traced/probes/ftrace/ftrace_controller.cc>
- atrace 调用与 category 映射：<https://github.com/google/perfetto/blob/main/src/traced/probes/ftrace/ftrace_config_muxer.cc>
- `write_into_file` 周期与 flush 策略：<https://github.com/google/perfetto/blob/main/src/tracing/service/tracing_service_impl.cc>

**解析端**

- `TraceProcessor` API（`Parse`/`Flush`/`NotifyEndOfFile`）：<https://github.com/google/perfetto/blob/main/include/perfetto/trace_processor/trace_processor.h>
- sorter 的增量抽取说明：<https://github.com/google/perfetto/blob/main/src/trace_processor/sorter/trace_sorter.h>
- HTTP RPC 端点：<https://github.com/google/perfetto/blob/main/src/trace_processor/rpc/httpd.cc>
- atrace 语法解析：<https://github.com/google/perfetto/blob/main/src/trace_processor/importers/systrace/systrace_parser.h>
- `print` / `tracing_mark_write` 分发：<https://github.com/google/perfetto/blob/main/src/trace_processor/importers/ftrace/ftrace_parser.cc>
- 预定义 atrace 事件：<https://github.com/google/perfetto/blob/main/src/traced/probes/ftrace/predefined_tracepoints.cc>
- TP 文档：<https://github.com/google/perfetto/blob/main/docs/analysis/trace-processor.md>

---

## 附录 A：低延迟配置片段（pbtxt，按版本取舍）

```text
duration_ms: 0
write_into_file: true
file_write_period_ms: 100

# v54+ / Android 26Q1+：
# 每次写文件前 flush，保证 adb 看到的数据足够新
write_flush_mode: WRITE_FLUSH_ENABLED

# 旧版本没有 write_flush_mode 时，可尝试：
# flush_period_ms: 100

buffers {
  size_kb: 65536
  fill_policy: RING_BUFFER
}

data_sources {
  config {
    name: "linux.ftrace"
    target_buffer: 0
    ftrace_config {
      ftrace_events: "sched/sched_switch"
      ftrace_events: "sched/sched_waking"
      ftrace_events: "power/cpu_frequency"
      ftrace_events: "power/cpu_idle"
      ftrace_events: "ftrace/print"

      atrace_categories: "sched"
      atrace_categories: "gfx"
      atrace_categories: "view"
      atrace_categories: "wm"
      atrace_categories: "am"
      atrace_categories: "input"
      atrace_categories: "binder_driver"
      atrace_apps: "com.example.app"

      buffer_size_kb: 8192
      drain_period_ms: 20
      compact_sched {
        enabled: true
      }
    }
  }
}
```

说明：

- `write_flush_mode` 不识别时，pbtxt 解析会失败；用 `--txt-lossy` 或删掉该行。若枚举名不被接受，可写整数值 `3`（`WRITE_FLUSH_ENABLED`）。
- `flush_period_ms` 在 v54+ 的 `AUTO`/`ENABLED` 模式下会被忽略（有 warning）；只有 `WRITE_FLUSH_DISABLED` 才尊重它。
- `drain_period_ms` 调到 20 ms 会增加设备 CPU；先测再定。
- `atrace_apps` 必须替换为目标应用包名。

## 附录 B：一句话记忆

> **内核 ring buffer 是源头，atrace 是写进源头的字符串，traced_probes 把页翻译成 protobuf，traced 汇聚成 TracePacket；`write_into_file` 才是流式出口，TP 的增量可见性靠 flush/read-buffer 标记，自研解析只适合做你真正需要的那个子集。**
