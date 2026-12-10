---
layout: post
title: "内核可观测性全景：ftrace、eBPF 与 Perfetto"
categories: 性能分析
tags: ftrace eBPF Perfetto 内核 可观测性 AI生成
author: Jasper
---

{::options toc_levels="2..3" /}

* content
{:toc}

本文把「内核里一个事件发生」到「UI 上画出一条时间轴」的链路拆开：先讲 ftrace 的原理与直接用法（tracepoint、kprobe、uprobe、function_graph、二进制页与 perf），再讲如何用 libbpf 写一个独立的 eBPF 可观测程序，然后讨论如何用 uprobe/USDT 观测普通应用与语言运行时，最后把 Perfetto 作为平台层接进来，用 SQL、metrics 和 UI 做多源关联、回放与根因分析。全文不依赖特定查看器，示例可直接落地。



> **AI 生成说明**：本文由 AI 根据公开资料整理生成；数据与结论请以原始论文和实测为准。

**阅读路径**

- 内核事件怎么产生、怎么读、能回答什么问题 → **Part I**
- 写一个自己的 eBPF 采集器（loader、ringbuf、聚合、部署）→ **Part II**
- 观测普通应用（uprobe / USDT / 语言运行时）→ **Part III**
- 怎么选型、怎么组合 → **Part IV**
- 把多源数据汇成时间轴，用 SQL / UI 分析 → **Part V**

## 0. 先画边界：可观测性的数据从哪来

| 机制 | 数据形态 | 典型开销 | 回答什么问题 | 代表工具 |
|---|---|---|---|---|
| **内核事件追踪**（ftrace） | 离散事件 + 时间戳 | 低~中 | 谁在什么时候做了什么、阻塞在哪 | tracefs、trace-cmd、perf |
| **采样**（PMU/perf） | 周期性样本 + 调用栈 | 低（1-99Hz） | CPU 时间花在哪些函数 | `perf record`、火焰图 |
| **eBPF** | 可编程：事件、聚合、直方图 | 低（写得好）~ 高（写不好） | 定制指标、条件触发、跨层关联 | bpftrace、BCC、libbpf |
| **应用 SDK**（OpenTelemetry 等） | 结构化 trace/log/metric | 中 | 业务语义、请求链路 | OTel SDK |
| **平台层**（Perfetto 等） | 统一时间轴、表、SQL | 中 | 多源关联、回放、协作分析 | trace_processor + UI |
| **日志/指标** | 文本、时序数 | 低 | 离散事实、趋势 | 各类 |

四句话定位：

- **ftrace 是内核自带的「事件总线」**：事件产生、缓冲、读取都内置，你只负责开关和读。
- **eBPF 是「可编程的观测点」**：能挂在 ftrace 的事件上，也能挂在任意函数/用户态/网络钩子上，
  并且能在事件发生时做计算。
- **采样是「统计视角」**：不给你每次调用的细节，但能以极低开销告诉你 CPU 花在哪。
- **Perfetto 是「平台层」**：把上述数据汇成一条时间轴，用 SQL / metrics / UI 做关联与回放。

三层结构（本文的组织方式）：

```
┌──────────────────────────── 数据源 ────────────────────────────┐
│ ftrace 事件   perf 采样   /proc、/sys   eBPF agent   app SDK    │
└───────────────────────────────┬────────────────────────────────┘
                                ▼
                   采集 / 传输 / 缓冲（事件流）
                                ▼
        ┌───────────────────────┴───────────────────────┐
        │                                               │
   Perfetto（Part V）                            自建 agent（Part II）
   trace_processor + UI                          Prometheus / OTLP
   SQL、metrics、多源时间轴                       长期指标、告警
        │                                               │
        └───────────────────────┬───────────────────────┘
                                ▼
                     结论：瓶颈、根因、回归对比
```

---

## Part I 内核 trace 的原理

### 1.1 ftrace 的组成

```
/sys/kernel/tracing/            （Android/部分发行版是 /sys/kernel/debug/tracing）
├── available_tracers           # nop / function / function_graph ...
├── current_tracer              # 当前用哪个 tracer
├── events/                     # 所有静态 tracepoint
│   └── sched/sched_switch/
│       ├── enable  filter  format  id
├── kprobe_events               # 动态 kprobe 注册接口
├── uprobe_events               # 动态 uprobe 注册接口
├── set_event                   # 批量开关事件
├── set_event_pid               # 只收某些 pid
├── set_ftrace_filter           # function tracer 只跟哪些函数
├── trace                       # 快照（可反复读）
├── trace_pipe                  # 流式（读走即消费，阻塞）
├── per_cpu/cpuN/trace_pipe_raw # 每 CPU 的二进制页
├── buffer_size_kb              # 每 CPU ring buffer 大小
├── trace_clock                 # local/global/boot/monotonic...
├── tracing_on                  # 总开关
└── instances/<name>/           # 独立的 ftrace 实例（独立 buffer/开关）
```

核心就三样：

1. **per-CPU ring buffer**：写入者只写本 CPU 的 buffer，没有跨 CPU 锁；
   读侧和「事件开关」才需要同步。
2. **静态 key（jump label）**：tracepoint 未开启时，代码里只是一条被 patch 成
   nop 的跳转；开启后替换为真正的记录调用。所以「关着的 tracepoint」几乎零成本，
   但「打开」是全局行为（对所有 CPU 生效）。
3. **自描述**：每个事件在 `events/*/*/format` 里描述自己的字段名、offset、size、
   是否有符号、数组长度。读侧据此把裸字节翻译成字段，**新增事件不需要改读取方**。

#### 一个 tracepoint 在源码里长什么样

```c
TRACE_EVENT(sched_switch,
    TP_PROTO(bool preempt, struct task_struct *prev,
             struct task_struct *next, unsigned int prev_state),
    TP_ARGS(preempt, prev, next, prev_state),
    TP_STRUCT__entry(
        __array(char, prev_comm, TASK_COMM_LEN)
        __field(pid_t, prev_pid)
        __field(int, prev_prio)
        __field(unsigned int, prev_state)
        __array(char, next_comm, TASK_COMM_LEN)
        __field(pid_t, next_pid)
        __field(int, next_prio)
    ),
    TP_fast_assign(...),
    TP_printk(...)
);
```

宏展开后生成 `trace_sched_switch()` 内联函数 + `trace_event_raw_event_sched_switch()`
（负责在 ring buffer 里预留空间并填字段）。调用点写的是 `trace_sched_switch(...)`，
编译器在 static key 关闭时直接跳过。

### 1.2 一条记录的生命周期

```
调用点 trace_xxx()
   │ static key 判断（关闭则直接返回）
   ▼
trace_event_buffer_reserve()      // 在【本 CPU】ring buffer 里预留
   │ 写 struct trace_entry { type, flags, preempt_count, pid }
   │ 写事件字段（按 TP_STRUCT 布局）
   ▼
trace_event_buffer_commit()       // 提交，更新 commit 指针
   ▼
读侧：
   ├── trace_pipe / trace      → 内核格式化成人可读文本
   ├── trace_pipe_raw          → 原始二进制页（每 CPU 一个 fd）
   └── perf_event_open         → 走 perf 的 ring buffer（另一个消费者）
```

页内布局（简化）：

```
buffer_data_page { u64 time_stamp; local_t commit; u8 data[]; }
   └─ ring_buffer_event { type_len:5, time_delta:27 } + trace_entry + 字段
```

时间戳是 **delta 编码**（页头给基准、记录给相对上一条的差值），这也是为什么
按页读比逐行读省带宽。读侧要处理：半页（`commit` 之前无效）、页被覆盖
（ring buffer 环绕）、以及丢弃记录（`RINGBUF_TYPE_DISCARD`）。

### 1.3 事件源的分类

| 类别 | 观测点 | 定义方式 | 字段 | 典型用途 | 开销 |
|---|---|---|---|---|---|
| **tracepoint** | 内核预置 | `TRACE_EVENT()` 编译期固定 | 固定、类型化 | 调度、syscall、block、irq、网络 | 低（净 ~30ns） |
| **kprobe/kretprobe** | 任意内核函数 | 运行时写 `kprobe_events` | fetchargs 抓寄存器/栈 | 没有 tracepoint 的函数 | 中（净 ~60ns，冷路径 ~µs） |
| **uprobe/uretprobe** | 用户态函数 | 运行时写 `uprobe_events` | 寄存器/栈 | 应用/库函数（见 Part III） | 中~高（trap） |
| **print/atrace** | `trace_marker` | 用户态写字符串 | 一个字符串 | 应用埋点、atrace | 低~中 |
| **function_graph** | 每个内核函数 | `current_tracer` | 函数地址/深度/耗时 | 调用树、冷路径 | 高（进出各一条） |
| **syscall** | `raw_syscalls/*` | tracepoint | id + 参数数组 | 系统调用全景 | 中（量巨大） |
| **perf PMU** | 硬件/软件计数器 | `perf_event_open` | 样本 + 栈 | CPU profile、cache miss | 低（采样） |

要点：

- **kprobe 不经过 eBPF 也能用**（`kprobe_events` + ftrace 事件），这是最轻的
  「任意函数打点」方式；eBPF 版 kprobe 是「在 kprobe 上跑程序」，能力更强。
- **function_graph 是开销炸弹**：每函数进出各一条记录，高频函数一秒百万条，
  必须用 `set_ftrace_filter` 收窄。
- **syscall 是量最大的 tracepoint**：开全量 `raw_syscalls/sys_enter` 能把
  buffer 打满，通常按 pid 或 syscall id 过滤。

### 1.4 读取方式：三种消费者

#### (a) tracefs 文本（调试）

```bash
cd /sys/kernel/tracing
echo 1 > events/sched/sched_switch/enable
cat trace_pipe                 # 流式，读走即消费
echo 0 > events/sched/sched_switch/enable
```

优点：零依赖、马上能看。缺点：内核要格式化字符串，开销大、带宽大、
解析脆弱（comm 里可能有空格）。

#### (b) 二进制页（自建采集器）

```bash
# 每 CPU 一个 fd，按页读
dd if=/sys/kernel/tracing/per_cpu/cpu0/trace_pipe_raw bs=4096 count=1 | xxd | head
```

优点：省内核格式化、带宽小、有丢弃语义。缺点：要自己按 `format` 解码、
处理页边界与覆盖。高性能采集器通常走这条路。

#### (c) perf_event_open（perf 生态）

```bash
perf record -e sched:sched_switch -a -- sleep 5
perf report
perf trace -p 1234            # syscall 视角
```

`perf` 用 `perf_event_open` 打开 tracepoint（`PERF_TYPE_TRACEPOINT` + 事件 id），
数据进 perf 的 ring buffer，格式是 `PERF_RECORD_SAMPLE` + tracepoint 原始负载。
**和 ftrace 的 buffer 是两套**，但事件源相同。

#### 工具封装

| 工具 | 底层 | 适合 |
|---|---|---|
| `trace-cmd` | tracefs | 录制/报告，最贴近 ftrace 原生 |
| `perf` | perf_event_open | 采样、syscall、调度、锁、硬件计数 |
| `bpftrace` | eBPF | 一行式探索、聚合、自定义逻辑 |
| BCC 工具集 | eBPF | 现成的 `biolatency`/`offcputime`/`runqlat` 等 |

### 1.5 时间、丢失与开销

- **时钟**：`trace_clock` 可选 `local`（每 CPU 独立，可能不同步）、`global`
  （跨 CPU 一致但 suspend 时停）、`boot`（`CLOCK_BOOTTIME`，含 suspend）、
  `monotonic`。跨 CPU 做关联分析必须用 `boot`/`global`，否则时间轴对不齐。
- **丢失**：内核 buffer 满了会覆盖最旧数据（ring 语义），读侧能看到
  overrun/丢弃记录；`buffer_size_kb` 和读取频率是一对参数。
- **开销**：事件本身（static key + 写 ring buffer）是几十 ns 量级；
  真正的成本在「事件率 × 每事件成本」和「读取侧的格式化/解析」。
  先估算事件率，再决定开不开、开多久、要不要过滤。

### 1.6 应用地图：内核 trace 能回答什么

| 问题 | 用什么事件 | 工具/命令 | 看什么 |
|---|---|---|---|
| CPU 跑满了吗、谁在跑 | `sched_switch`、`sched_wakeup` | `perf sched`、`runqlat` | runqueue 等待时间、CPU 占用 |
| 线程为什么被阻塞（off-CPU） | `sched_switch` + 栈 | `offcputime -df 10` | 阻塞栈、阻塞时长 |
| IO 慢在哪 | `block_rq_issue/complete` | `biolatency`、`iostat` | 设备延迟分布、进程归因 |
| 文件系统路径 | `filemap/*`、`ext4/*`、`f2fs/*` | `filetop`、`cachestat` | 读写量、缓存命中 |
| 内存回收/缺页 | `vmscan/*`、`oom/*`、`exceptions/page_fault_*` | `perf`、bpftrace | 直接回收、卡顿来源 |
| 锁竞争 | `lock:lock_acquire/release`（需内核开启） | `perf lock` | 等锁时间、热点锁 |
| futex/条件变量 | `sys_enter_futex` + 阻塞栈 | `perf trace -e futex`、`offcputime` | 用户态同步瓶颈 |
| 网络异常 | `tcp_retransmit_skb`、`inet_sock_set_state`、`net_dev_xmit` | `tcpretrans`、`nstat` | 重传、连接状态、丢包 |
| 中断抖动 | `irq_handler_entry/exit`、`softirq_*` | `hardirqs`、`softirqs` | 中断延迟、软中断堆积 |
| syscall 全景 | `raw_syscalls/sys_enter/exit` | `perf trace`、`syscount` | 谁在调、耗时、错误码 |
| 功耗/频率 | `cpu_frequency`、`cpu_idle`、`thermal/*` | `cpufreq`、`perf stat` | 降频、idle 状态 |

### 1.7 方法论：从事件到结论

1. **先量化，再下钻**：`perf stat`/`runqlat` 给出「有没有问题」，
   再用 tracepoint 下钻「问题在哪」。
2. **on-CPU 火焰图**（CPU 花在哪）：

   ```bash
   perf record -F 99 -g -p <PID> -- sleep 30
   perf script | stackcollapse-perf.pl | flamegraph.pl > oncpu.svg
   ```

3. **off-CPU 火焰图**（被什么挡住）：

   ```bash
   offcputime -df 30 > offcpu.folded
   flamegraph.pl offcpu.folded > offcpu.svg
   ```

4. **延迟分解**：一次请求拆成「排队 → 运行 → 等 IO → 等锁 → 等网络」，
   每段用不同事件测，别用一个总数猜。
5. **差分实验**：改前/改后各采一次直方图，比 P50/P99，而不是比平均值。
6. **检查丢失**：任何结论前先确认 buffer 没 overrun，否则数据是残缺的。

### 1.8 内核 trace 的边界

- 只能看**内核里已经存在的事件**；没有的点只能 kprobe（有开销、有坑）。
- 语义是「内核视角」：`sched_switch` 不等于「业务变慢」，需要和上层关联。
- 事件率一高就丢/就贵；不适合「每请求一条」的高基数场景。
- 跨机/容器的时间与 PID 命名空间要对齐，否则关联会错。

---

## Part II 写一个独立的 eBPF 可观测程序

### 2.1 执行模型

```
用户态                          内核
──────                          ────
clang 编译 .o
  │
  ├─ bpf(BPF_PROG_LOAD) ──────► verifier 检查（无环、有界、内存安全、类型）
  │                              │
  │                              ├─ JIT 编译成原生指令
  │                              ▼
  ├─ attach（perf_event/bpf_link/raw_tp）──► 挂到事件上
  │                                              │ 事件发生
  │                                              ▼
  │                                        BPF 程序执行
  │                                              │
  │◄──── ringbuf / perf buffer / map ◄───────────┘
  ▼
poll / mmap 读 → 聚合 → 导出
```

和内核模块相比：**不会崩内核**（verifier 保证）、**可热加载/卸载**、
**不需要编译整个内核**；代价是受限（栈 512B、默认不能睡眠、helper 有限，
少数 sleepable 程序类型除外）。

### 2.2 程序类型与挂载点

| 挂载点 | `SEC()` 写法 | 程序拿到 | 用途 |
|---|---|---|---|
| kprobe/kretprobe | `kprobe/func` | `pt_regs` | 任意内核函数 |
| fentry/fexit | `fentry/func` | BTF 类型化参数 | 同左，开销最低 |
| tracepoint | `tracepoint/group/name` | 格式化记录 | 静态内核事件 |
| raw_tp | `raw_tp/name` | `args[]` 原始 u64 | 零格式化读 tracepoint |
| tp_btf | `tp_btf/name` | BTF 类型化参数 | 同上，可直接解引用 |
| uprobe/uretprobe | `uprobe/path:func` | `pt_regs` | 用户态函数 |
| USDT | 同 uprobe（带 semaphore） | 探针参数 | 用户态预置探针 |
| perf_event | `perf_event` | `bpf_perf_event_data` | 采样/profile |
| LSM | `lsm/hook` | 内核对象 | 安全审计 |
| cgroup | `cgroup/...` | cgroup 上下文 | 容器归因 |
| socket/XDP/TC | `xdp`、`tc` 等 | 包/上下文 | 网络观测 |

### 2.3 数据出口：三种选择

| 方式 | 机制 | 每事件成本 | 丢失语义 | 适用 |
|---|---|---|---|---|
| **ringbuf**（5.8+） | `bpf_ringbuf_reserve/submit` | 低（省一次拷贝） | 满则 reserve 返回 NULL | 逐事件、需要顺序 |
| **perf buffer** | `bpf_perf_event_output` | 中（每事件一次 copy） | 满则丢，per-CPU 独立 | 老内核、需要 per-CPU |
| **map 聚合** | `bpf_map_lookup/update` | 极低（无输出） | 无（覆盖计数） | 计数、直方图、P99 |

**最重要的一条**：能在内核里聚合的，就不要逐事件送。
事件率 100 万/s 时，ringbuf 每条 32B 就是 32MB/s，用户态光解析就忙不过来；
而一个 per-CPU hash 只在你读取时才产生流量。

### 2.4 独立 agent 的架构

```
            ┌─────────────────────────── 用户态进程 ───────────────────────────┐
            │                                                                  │
 内核 ──────┼─► ringbuf ──► poll 循环 ──► 聚合/窗口 ──► 导出                     │
            │   (libbpf)                (直方图/topN)   ├─ stdout/JSON          │
            │                                          ├─ Prometheus /metrics  │
            │                                          └─ OTLP                  │
            │                                                                  │
            │  配置加载 → skeleton open/load → attach → 信号处理 → detach       │
            └──────────────────────────────────────────────────────────────────┘
```

组件清单：

1. **loader**：libbpf skeleton（或 aya/cilium-ebpf），负责 open/load/attach；
2. **事件循环**：`ring_buffer__poll()` 或 `perf_buffer__poll()`，带超时；
3. **聚合器**：按 pid/comm/延迟桶聚合，控制内存（topN、固定桶数）；
4. **导出器**：Prometheus 文本、OTLP、JSON 行、日志；
5. **自监控**：事件数、丢弃数、ringbuf 满次数、attach 失败；
6. **生命周期**：SIGTERM 优雅退出（detach、flush、关 fd）；
7. **部署**：systemd unit / DaemonSet，`CAP_BPF` + `CAP_PERFMON`（5.8+）。

最小 systemd 单元：

```ini
[Service]
ExecStart=/usr/local/bin/syslat
AmbientCapabilities=CAP_BPF CAP_PERFMON
CapabilityBoundingSet=CAP_BPF CAP_PERFMON
NoNewPrivileges=yes
Restart=on-failure
```

### 2.5 完整例子：syscall 慢调用采集器

目标：采集「耗时 > 1ms 的 syscall」，按进程聚合，退出时汇总打印。
这覆盖了：`raw_tp`、map 配对、ringbuf、skeleton、用户态聚合
（生产上再加排序、Prometheus 导出和丢失计数）。

> `struct evt` 在 BPF 侧和用户态必须布局一致，实际项目放到共享头文件里。

#### BPF 侧 `syslat.bpf.c`

```c
#include "vmlinux.h"
#include <bpf/bpf_helpers.h>
#include <bpf/bpf_tracing.h>

char LICENSE[] SEC("license") = "GPL";

// 只观测某个 tgid（0 = 全部）；用户态通过 skel->rodata 设置
const volatile int target_tgid = 0;
const volatile __u64 min_ns = 1000000;   // 1ms

struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __uint(max_entries, 10240);
    __type(key, __u64);      // pid_tgid
    __type(value, __u64);    // 进入时间
} start SEC(".maps");

struct {
    __uint(type, BPF_MAP_TYPE_RINGBUF);
    __uint(max_entries, 256 * 1024);
} rb SEC(".maps");

struct evt {
    __u32 pid, tgid;
    __u64 dur_ns;
    char comm[16];
};

SEC("raw_tp/sys_enter")
int on_enter(struct bpf_raw_tracepoint_args *ctx)
{
    __u64 id = bpf_get_current_pid_tgid();
    if (target_tgid && (int)(id >> 32) != target_tgid)
        return 0;
    __u64 ts = bpf_ktime_get_ns();
    bpf_map_update_elem(&start, &id, &ts, BPF_ANY);
    return 0;
}

SEC("raw_tp/sys_exit")
int on_exit(struct bpf_raw_tracepoint_args *ctx)
{
    __u64 id = bpf_get_current_pid_tgid();
    __u64 *tsp = bpf_map_lookup_elem(&start, &id);
    if (!tsp)
        return 0;
    __u64 dur = bpf_ktime_get_ns() - *tsp;
    bpf_map_delete_elem(&start, &id);
    if (dur < min_ns)
        return 0;

    struct evt *e = bpf_ringbuf_reserve(&rb, sizeof(*e), 0);
    if (!e)
        return 0;
    e->pid = (__u32)id;
    e->tgid = (__u32)(id >> 32);
    e->dur_ns = dur;
    bpf_get_current_comm(&e->comm, sizeof(e->comm));
    bpf_ringbuf_submit(e, 0);
    return 0;
}
```

#### 用户态 `syslat.c`（核心逻辑）

```c
#include <bpf/libbpf.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "syslat.skel.h"

struct evt { unsigned int pid, tgid; unsigned long long dur_ns; char comm[16]; };

static volatile sig_atomic_t stop;
static void on_sig(int s) { stop = 1; }

struct agg { char comm[16]; unsigned long long cnt, total, max; };
static struct agg aggs[128];
static int naggs;

static void account(const struct evt *e)
{
    for (int i = 0; i < naggs; i++) {
        if (!strcmp(aggs[i].comm, e->comm)) {
            aggs[i].cnt++; aggs[i].total += e->dur_ns;
            if (e->dur_ns > aggs[i].max) aggs[i].max = e->dur_ns;
            return;
        }
    }
    if (naggs < 128) {
        struct agg *a = &aggs[naggs++];
        strncpy(a->comm, e->comm, sizeof(a->comm) - 1);
        a->cnt = 1; a->total = a->max = e->dur_ns;
    }
}

static int on_event(void *ctx, void *data, size_t len)
{
    account(data);
    return 0;
}

int main(int argc, char **argv)
{
    signal(SIGINT, on_sig);
    signal(SIGTERM, on_sig);

    struct syslat_bpf *skel = syslat_bpf__open();
    if (!skel) return 1;
    skel->rodata->target_tgid = (argc > 1) ? atoi(argv[1]) : 0;
    if (syslat_bpf__load(skel) || syslat_bpf__attach(skel)) {
        fprintf(stderr, "load/attach failed\n");
        return 1;
    }

    struct ring_buffer *rb = ring_buffer__new(
        bpf_map__fd(skel->maps.rb), on_event, NULL, NULL);
    if (!rb) {
        fprintf(stderr, "ringbuf failed\n");
        return 1;
    }

    while (!stop)
        ring_buffer__poll(rb, 200);      /* 200ms 超时，便于打印 */

    for (int i = 0; i < naggs; i++)
        printf("%-16s cnt=%-6llu avg=%.1fus max=%.1fus\n",
               aggs[i].comm, aggs[i].cnt,
               (double)aggs[i].total / aggs[i].cnt / 1000.0,
               (double)aggs[i].max / 1000.0);

    ring_buffer__free(rb);
    syslat_bpf__destroy(skel);
    return 0;
}
```

#### 构建/运行

```bash
bpftool btf dump file /sys/kernel/btf/vmlinux format c > vmlinux.h
clang -g -O2 -target bpf -D__TARGET_ARCH_x86 -c syslat.bpf.c -o syslat.bpf.o
bpftool gen skeleton syslat.bpf.o > syslat.skel.h
cc syslat.c -o syslat -lbpf -lelf -lz

sudo ./syslat 1234          # 只看 tgid=1234
sudo ./syslat               # 全系统
```

> 全系统 `sys_enter/sys_exit` 的代价很高（每个 syscall 两次 map 操作）。
> 生产上应加 pid/cgroup 过滤，或改成采样（每 N 个 syscall 采 1 个）。

### 2.6 生产化清单

- [ ] **开销预算**：事件率 × 每事件成本，先在测试机用 `bpftool prog show`、
      `bpftool map show` 看实际；目标 < 1-2% CPU。
- [ ] **过滤**：pid/tgid/cgroup/comm 在 BPF 里过滤，别把全量送到用户态。
- [ ] **聚合**：能聚合就别逐条送；直方图用固定桶，避免 map 无限增长。
- [ ] **map 上限**：`max_entries` 按基数估，满了会 update 失败——要计数告警。
- [ ] **ringbuf 大小**：按「突发速率 × 用户态最长停顿」估，256KB~4MB。
- [ ] **丢弃可见**：reserve 失败、map update 失败都要有计数器。
- [ ] **版本兼容**：CO-RE + BTF；老内核 fallback 到 kprobe/tracepoint。
- [ ] **权限**：CAP_BPF/CAP_PERFMON；不要给整个进程 root。
- [ ] **测试**：`BPF_PROG_TEST_RUN`（XDP/TC）、`bpftool prog tracelog`、
      多内核版本 CI（VM 矩阵）。
- [ ] **自监控**：导出 agent 自身的 attach 状态、事件速率、丢包数。

### 2.7 eBPF vs ftrace：怎么选

| 维度 | ftrace | eBPF |
|---|---|---|
| 现成事件 | 直接开 | 要写程序 |
| 定制逻辑 | 只有 filter | 任意（过滤/聚合/改返回值） |
| 聚合位置 | 用户态 | 内核态（省带宽） |
| 部署 | 无依赖 | 需要 loader、BTF、权限 |
| 稳定性 | 内核 ABI 稳 | 依赖 helper/BTF/CO-RE |
| 适用 | 全局、连续、标准事件 | 定制指标、条件触发、跨层关联 |

实践：**用 ftrace 定位问题，用 eBPF 把结论固化成指标**。

---

## Part III 应用（用户态）可观测

### 3.1 先澄清一个说法

eBPF 程序**永远在内核里执行**。所谓「非内核可观测」，是指**观测对象**是
用户态（普通应用），触发方式有两类：

1. **用户态事件**：uprobe/uretprobe（挂 ELF 函数）、USDT（用户态预置探针）、
   perf_event（用户态采样）；
2. **内核里与 app 相关的钩子**：syscall、socket、cgroup、LSM——
   事件在内核，但语义是「这个进程/容器在干什么」。

所以「eBPF 能观测普通应用」成立，但要注意它的视角是
「函数边界 + 内核事件」，**不是业务语义**。

### 3.2 uprobe/uretprobe 原理

- 通过 ELF 符号或文件偏移定位指令；内核在目标进程的地址空间里把该指令
  替换为断点（x86 `int3`），命中后陷入内核，执行 BPF 程序，再单步执行原指令。
- `uretprobe` 更贵：要在函数返回地址上做手脚（返回时触发）。
- 因为按 **inode + offset** 匹配，容器/多个进程映射同一文件时都能命中；
  ASLR 不影响（偏移是文件内的）。
- 动态库路径要写对（`libssl.so.3` vs `libssl.so.1.1`），
  静态链接/被 strip 的二进制没有符号，只能用偏移。

```bash
# 看符号
nm -D /usr/lib/x86_64-linux-gnu/libssl.so.3 | grep -E ' SSL_(read|write)$'
```

### 3.3 USDT：用户态预置探针

USDT（User Statically-Defined Tracing）是应用在编译期埋好的探针，
信息存在 ELF 的 `.note.stapsdt` 段里：探针地址、参数、以及一个
**semaphore**（用来让应用在探针未启用时跳过开销）。

```bash
readelf -n /usr/bin/python3 | grep -A2 stapsdt   # 看有没有探针
```

bpftrace 用法：

```bash
# Python（需要构建时 --with-dtrace）
bpftrace -e 'usdt:/usr/bin/python3:python:function__entry {
    printf("%s %s:%d\n", comm, str(arg0), arg2);
}'
```

- `arg0` 是文件名、`arg1` 是函数名、`arg2` 是行号（Python 的
  `function__entry` 约定）；
- USDT 比 uprobe 稳定（探针是应用作者承诺的接口），但**需要应用支持**；
- semaphore 的意义：没有 tracer 时应用只多一次内存读，开销可忽略。

### 3.4 用户态栈与符号

- `bpf_get_stack(ctx, buf, size, BPF_F_USER_STACK)` 取用户态栈；
  内核侧展开用户栈通常依赖 **frame pointer**，所以目标程序最好用
  `-fno-omit-frame-pointer` 编译（发行版二进制未必）。
- `bpf_get_stackid` + `BPF_MAP_TYPE_STACK_TRACE` 可以按栈 id 聚合，
  避免每次传整条栈。
- 符号化：用户态用 ELF 符号表 + 调试信息；JIT 代码（JVM/V8）没有符号，
  只能显示地址或借助运行时自己的映射。
- 展开成本：一次 `bpf_get_stackid` 是 µs 级，高频事件里要慎用。

### 3.5 应用场景

| 场景 | 挂什么 | 例子 |
|---|---|---|
| 函数耗时 | uprobe/uretprobe | `SSL_read` 延迟分布 |
| 内存分配 | uprobe `malloc/free` | 未释放分配、按栈统计 |
| 锁/同步 | uprobe `pthread_mutex_lock` | 等锁时间 |
| GC/运行时 | USDT 或运行时自带接口 | JVM GC、Go GC |
| HTTP/gRPC | uprobe libc/OpenSSL + socket | 请求延迟、状态码 |
| 数据库调用 | uprobe 驱动库 | 查询耗时 |
| 动态语言 | USDT | Python 函数调用 |

#### 例子 1：`SSL_read` 延迟（TLS 读慢不慢）

```bash
bpftrace -e '
uprobe:/usr/lib/x86_64-linux-gnu/libssl.so.3:SSL_read {
    @start[tid] = nsecs;
}
uretprobe:/usr/lib/x86_64-linux-gnu/libssl.so.3:SSL_read /@start[tid]/ {
    @us = hist((nsecs - @start[tid]) / 1000);
    delete(@start[tid]);
}'
```

#### 例子 2：`malloc` 分配量（按进程）

```bash
bpftrace -e '
uprobe:/lib/x86_64-linux-gnu/libc.so.6:malloc {
    @size[tid] = arg0;
}
uretprobe:/lib/x86_64-linux-gnu/libc.so.6:malloc /@size[tid]/ {
    @bytes[comm] += @size[tid];
    delete(@size[tid]);
}'
```

这是「分配总量」，不是「泄漏」。泄漏判定要维护「返回指针 → 大小/栈」的
map，在 `free` 时删除，剩余的即未释放——BCC 的 `memleak` 就是这么做的。

#### 例子 3：Python 函数调用（USDT）

```bash
bpftrace -e 'usdt:/usr/bin/python3:python:function__entry {
    @calls[str(arg1)] = count();
}'
```

### 3.6 语言运行时专题

| 运行时 | 推荐方式 | 坑 |
|---|---|---|
| **JVM** | JFR、async-profiler（perf_events + AGCT） | JIT 代码无符号，uprobe 只能看 `libjvm` 的 C++ 函数 |
| **Go** | perf 采样 + Go 符号表；uprobe 挂 runtime 函数 | 1.17+ 寄存器 ABI、goroutine 栈不在 OS 栈上、内联 |
| **Python** | USDT（`--with-dtrace`）或 PEP 669 `sys.monitoring` | 解释器热路径，无 USDT 时 uprobe 价值有限 |
| **Node.js** | USDT（视构建而定）/ perf | V8 JIT 无符号 |
| **Ruby** | 内置 USDT | 版本差异 |
| **.NET** | 运行时 EventPipe / perf | JIT |

结论：**语言运行时优先用它自己的 profiling 接口**（JFR、pprof、py-spy、
async-profiler），eBPF 更适合「跨进程、无侵入、系统级」的补充视角。

### 3.7 无侵入应用观测的产品形态

这类产品把「uprobe + socket + 上下文传播」打包成自动埋点：

- **OpenTelemetry eBPF Instrumentation（OBI，原 Grafana Beyla）**：
  uprobe 挂 Go/OpenSSL/libc，socket 侧解析 HTTP/gRPC，生成 RED 指标和 trace；
- **Pixie**：Kubernetes 里的 eBPF 采集，协议解析 + 请求级追踪；
- **Coroot**：eBPF 做服务地图和指标；
- **Parca / Pyroscope**：连续 profiling（perf/eBPF 采样）。

共同点：**不需要改应用**；共同短板：**语义靠协议/符号推断**，
业务字段、错误语义、跨服务上下文仍不如 SDK 埋点准确。

### 3.8 边界与坑

1. **语义缺口**：函数名/参数 ≠ 业务含义；要结合 trace id、日志、指标。
2. **隐私**：uprobe `SSL_read/write` 能读到明文，生产上要合规评估。
3. **开销**：uprobe 是 trap，热函数上挂会显著拖慢；优先 USDT 的 semaphore。
4. **稳定性**：符号随版本变、静态链接、strip、容器路径、musl/glibc 差异。
5. **覆盖率**：inline、尾调用、JIT 代码都挂不上；Go/Python 的解释器/
   运行时内部函数往往不是你想的那个名字。
6. **不要用它替代 SDK**：业务语义、采样策略、上下文传播，SDK 仍然更好。

---

## Part IV 选型与实践路线

### 4.1 决策树

```
能改应用代码吗？
├─ 能 → OpenTelemetry SDK / 埋点（语义最全，成本在改造）
└─ 不能
   ├─ 要多源同一时间轴 / 回放 / SQL → Perfetto（Part V）
   ├─ 只要"CPU/内存花在哪" → perf 采样 + 火焰图
   ├─ 要函数级延迟/参数 → eBPF uprobe/USDT（应用）或 kprobe/tracepoint（内核）
   └─ 要长期指标/告警 → 自建 eBPF agent + Prometheus/OTLP（Part II）
```

### 4.2 组合拳

```
ftrace/perf 定位现象 → bpftrace 验证假设 → libbpf 固化成指标 → Perfetto 回放/SQL 或 Prometheus 导出
   （零开发）            （分钟级）          （生产级）            （深度分析 / 长期观测）
```

### 4.3 最小落地路线

- **第 1 周**：`perf stat` + `perf record` + `trace-cmd`，把「慢在哪一层」问清楚；
- **第 2 周**：用 BCC 现成工具（`runqlat`/`biolatency`/`offcputime`）覆盖常见问题；
- **第 3 周**：挑 1-2 个关键指标，用 libbpf 写成 agent（ringbuf + 聚合 + /metrics）；
- **第 4 周**：加过滤/采样/告警，接入现有监控，做开销基线。

---

---

## Part V Perfetto：把多源数据变成一条时间轴

### 5.1 平台层解决什么问题

前三部分讲的都是「单点采集」：ftrace 给你内核事实，eBPF 给你定制答案，
但它们各自为战。真实排查经常是：

- 调度延迟、IO、应用函数延迟要看在**同一条时间轴**上；
- 要能**回放**、放大、对比两次采集；
- 要能把一次分析**固化成 SQL/metric**，下次直接跑；
- 要和同事**分享**同一个 trace 文件，而不是截图。

这就是平台层（Perfetto）的价值：统一时钟、统一存储、统一查询、统一渲染。

### 5.2 架构一页

```
 producer 进程                      tracing service (traced)         消费者
 ─────────────                      ──────────────────────          ──────
 traced_probes ─┐
 你的 eBPF agent ├─► SMB（共享内存）─► central buffer ──► trace 文件 / 流式
 app SDK        ┘   （零拷贝写）      （ring/discard）        │
                                                            ▼
                                              trace_processor
                                              tokenizer → sorter → parsers
                                              → 列式表 → SQLite 虚表 → SQL
                                                            │
                                                            ▼
                                              UI / CLI / metrics
```

几个必须知道的概念：

- **data source**：一类数据的生产者。内核相关的主要有
  `linux.ftrace`、`linux.process_stats`、`linux.perf`、`linux.sys_stats`；
  应用埋点是 `track_event`；Android 还有 `android.*`。
- **TracePacket**：最小数据单元（protobuf），带时间戳、序列号、
  以及 `ftrace_events`/`track_event` 等负载。
- **三段 buffer**：内核 per-CPU buffer（ftrace 独有）→ producer 的 SMB →
  traced 的 central buffer；每段都可能丢，丢失统计在 `stats` 表。
- **不保证全局顺序**：多 producer 各写各的，全局时间轴是 trace_processor
  在解析时用滑动窗口排序出来的。

### 5.3 它怎么消费内核 trace（衔接 Part I）

- `traced_probes` 读的是 `per_cpu/cpuN/trace_pipe_raw`（二进制页），
  不是文本 `trace_pipe`；按运行时解析的 `format` 解码；
- 调度事件默认用 `compact_sched`（SoA + delta + 字符串池）压缩，
  体积能降到普通编码的 1/3~1/5；
- `linux.process_stats` 扫 `/proc`，把 `pid/tid` 关联到进程名、线程名；
- ftrace bundle 带 `ftrace_timestamp`/`boot_timestamp`，配合 `ClockSnapshot`
  把不同时钟对齐到一条时间轴；
- 解析后落表：`sched_slice`（CPU 视角）、`thread_state`（线程视角）、
  `slice`（atrace/track_event）、`counter`。

**这条链路就是 Part I 里「二进制页消费者」的生产化实现**：同样的页、同样的
format、同样的 delta 时间戳，只是多了 proto 编码、缓冲、排序和语义化。

### 5.4 eBPF 数据怎么接进来

先澄清：Perfetto 主线**没有**「跑任意 eBPF 程序」的 data source；
`FtraceConfig.kprobe_events` 走的是内核 `kprobe_events`（ftrace 动态事件），
不是 BPF。Android 的 `android.network_packets` 是特例（Connectivity 模块里
用 BPF ringbuf 读网络包，再转成 Perfetto packet）。

把 eBPF 接进 Perfetto，三条路：

| 路径 | 做法 | 适用 | 成本 |
|---|---|---|---|
| **推荐** | 自定义 producer + TrackEvent SDK | 大多数 eBPF 指标 | 低 |
| 重 | 自定义 TracePacket + 自定义 TP parser | 平台级、长期指标 | 高 |
| 不推荐 | `bpf_trace_printk` / 写 `trace_marker` 回灌 | 调试打点 | 低但脏 |

TrackEvent 的映射关系：

| eBPF 产出 | Perfetto 形式 | UI 表现 |
|---|---|---|
| 有起止（enter/exit 配对） | begin/end（slice） | 时间轴方块 |
| 数值（延迟、大小、队列深度） | counter | 折线 |
| 瞬时事件（丢包、错误） | instant + args | 竖线 + 详情 |
| 栈样本 | perf sample（配 symbolizer） | 火焰图 |

C++ 侧大致长这样（初始化细节随 backend 不同）：

```cpp
#include <perfetto.h>
PERFETTO_TRACK_EVENT_NAMESPACE("syslat");

// 初始化：system backend 需要 traced 在跑；in-process 可独立写文件
perfetto::TracingInitArgs args;
args.backends = perfetto::kSystemBackend;
perfetto::Tracing::Initialize(args);
perfetto::TrackEvent::Register();

// 事件循环里：把 Part II 的聚合结果写成 counter
TRACE_COUNTER("syslat", perfetto::CounterTrack("syscall_latency_us"),
              dur_ns / 1000.0);
```

trace config 里要启用 `track_event` data source；如果改成自定义 DataSource，
名字自己定，但 trace config 的 schema 也要相应扩展。

**一个关键限制**：`raw_tp`/`tp_btf` 直接读 tracepoint 参数时**不写 ftrace
buffer**，所以 `linux.ftrace` 收不到——这类数据必须走自定义 producer。

### 5.5 Trace Processor：SQL 与 metrics

摄取管线：tokenizer（切 packet/文本/JSON）→ TraceSorter（滑窗按 ts 排序）
→ 各类 parser（ftrace、track_event、process_tree…）→ 列式表 → SQLite 虚表。

常用表：

| 表 | 内容 |
|---|---|
| `slice` | 有起止的区间（atrace/track_event） |
| `sched_slice` | CPU 视角的运行区间 |
| `thread_state` | 线程状态（Running/Runnable/Sleep/D…） |
| `counter` | 时序数值 |
| `thread` / `process` | 线程/进程元数据 |
| `args` | 事件参数 |
| `stats` | 解析统计、数据丢失 |

示例：

```sql
-- 哪些 slice 最耗时
select name, sum(dur)/1e6 as total_ms, count(*) as n
from slice group by name order by total_ms desc limit 20;

-- 线程状态占比
select state, sum(dur)/1e6 as total_ms
from thread_state group by state order by total_ms desc;

-- 某个 CPU 上的调度
select ts, dur, utid from sched_slice where cpu = 3 order by ts limit 20;
```

metrics 与 stdlib：Perfetto 把常用分析固化成 SQL 包/metric（CPU、内存、启动等），
UI 的 Info & metrics 面板或 CLI 都能跑，适合做「定期体检」而不是一次性排查。

### 5.6 UI

- **时间轴**：CPU track、线程状态 track、slice track、counter track；
- **火焰图视图**：按 slice 名聚合，适合找大类耗时；
- **交互**：缩放、选中、args 面板、pin track、area selection（选中区间做聚合）；
- **大 trace**：默认 wasm 在浏览器里跑；>2GB 用本机 trace_processor + WebSocket；
- **SQL**：UI 内置 Query 页，直接对当前 trace 写 SQL，结果可导出。

### 5.7 三种落地形态对比

| 维度 | Perfetto | 自建 agent + Prometheus | OTel SDK |
|---|---|---|---|
| 多源统一时间轴 | **强** | 弱（各自 metric） | 中（trace 为主） |
| 临时分析 | **SQL/metrics** | PromQL | 取决于后端 |
| 可视化 | **时间轴/火焰图** | Grafana | 后端 |
| 部署成本 | 中（service/probes） | 低 | 中 |
| 长期存储 | 文件/流式 | TSDB | 后端 |
| 适用 | 深度排障、性能分析 | 长期指标、告警 | 业务链路 |

结论：**长期指标用 Prometheus/OTel，深度排障用 Perfetto**；
两者不冲突，很多团队把 Perfetto 当「性能 case 的显微镜」。

### 5.8 端到端案例：偶发 200ms 卡顿

1. **采集**：开调度 + block + 进程信息，抓 10 秒：

   ```
   buffers { size_kb: 65536 }
   data_sources {
     config {
       name: "linux.ftrace"
       ftrace_config {
         ftrace_events: "sched/sched_switch"
         ftrace_events: "sched/sched_waking"
         ftrace_events: "block/block_rq_issue"
         ftrace_events: "block/block_rq_complete"
         buffer_size_kb: 8192
         drain_period_ms: 250
       }
     }
   }
   data_sources {
     config {
       name: "linux.process_stats"
       process_stats_config { scan_all_processes_on_start: true }
     }
   }
   ```

   ```bash
   perfetto -c cfg.pbtx -o trace.pftrace --time 10s
   ```

2. **看时间轴**：目标线程的 `thread_state` 出现长 `D`/`Runnable`，
   对应时间点看 `block_rq_*` 和 CPU track，判断是 IO 还是排队。

3. **eBPF 放大**：`offcputime` 看阻塞栈；或 uprobe 挂锁函数，
   找持有者（Part III 的例子）。

4. **回灌**：把 eBPF 结论用 TrackEvent 写成 slice/counter，和内核事件
   放在同一条时间轴上对照（5.4）。

5. **量化**：用 SQL 算 P50/P99、按进程/调用栈聚合；保存 query 下次直接跑。

---

## 附录 A：命令速查

```bash
# ftrace 原生
echo 1 > /sys/kernel/tracing/events/sched/sched_switch/enable
cat /sys/kernel/tracing/trace_pipe
echo 0 > /sys/kernel/tracing/events/sched/sched_switch/enable

# trace-cmd
trace-cmd record -e sched -e block -e irq -- sleep 10
trace-cmd report

# perf
perf stat -e cycles,instructions,cache-misses -p <PID> -- sleep 5
perf record -F 99 -g -p <PID> -- sleep 30
perf trace -p <PID>
perf sched latency
perf lock

# eBPF 探索
bpftrace -l 'tracepoint:sched:*'
bpftrace -e 'tracepoint:sched:sched_switch { @[comm] = count(); }'
runqlat; biolatency; offcputime -df 10; syscount

# Perfetto
perfetto -c cfg.pbtx -o trace.pftrace --time 10s
trace_processor_shell -D trace.pftrace    # 起 HTTP 服务（9001），UI 打开
trace_processor_shell trace.pftrace       # 交互 SQL

# 能力/环境自检
uname -r
ls /sys/kernel/btf/vmlinux
bpftool feature probe kernel
bpftool prog list
```

## 附录 B：术语

| 术语 | 含义 |
|---|---|
| tracepoint | 内核源码里预置的静态探针 |
| kprobe / uprobe | 运行时在函数入口插的动态探针（内核 / 用户态） |
| USDT | 应用编译期埋的用户态探针（含 semaphore） |
| ring buffer | 每 CPU 的环形缓冲，ftrace 与 perf 各有一套 |
| off-CPU | 线程不在 CPU 上运行的时间（等锁/IO/调度） |
| CO-RE | 一次编译、按 BTF 重定位、跨内核版本运行 |
| BTF | 内核类型信息（`/sys/kernel/btf/vmlinux`） |
| verifier | 加载前的安全检查器 |
| TracePacket | Perfetto 的最小数据单元（protobuf） |
| data source | Perfetto 中一类数据的生产者（如 `linux.ftrace`） |
| TrackEvent | Perfetto SDK 的结构化事件 API（slice/counter/instant） |
| trace_processor | Perfetto 的解析 + SQL 引擎（native 或 wasm） |

## 参考

- ftrace：https://docs.kernel.org/trace/ftrace.html
- tracepoints：https://docs.kernel.org/trace/tracepoints.html
- kprobe events：https://docs.kernel.org/trace/kprobetrace.html
- uprobe events：https://docs.kernel.org/trace/uprobetracer.html
- perf：https://docs.kernel.org/trace/perf.html 与 `perf` man page
- BPF：https://docs.kernel.org/bpf/ 、ringbuf：https://docs.kernel.org/bpf/ringbuf.html
- CO-RE：https://nakryiko.com/posts/bpf-core-reference-guide/
- bpftrace：https://bpftrace.org/
- BCC 工具：https://github.com/iovisor/bcc
- Perfetto：https://perfetto.dev/docs/
- Trace Processor：https://perfetto.dev/docs/analysis/trace-processor
