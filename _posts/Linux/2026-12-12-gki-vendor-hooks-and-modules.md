---
layout: post
title: "不改核心代码的“魔改”：GKI 时代的 Vendor Hook 与厂商私有模块"
categories: Kernel
tags: GKI VendorHook Android 内核 调度 调频 sched_ext WALT AI生成
author: Jasper
---

{::options toc_levels="2..2" /}

* content
{:toc}

GKI 把 Android 内核拆成冻结的核心与可加载的厂商模块，厂商在调频、调度上的定制只能通过 vendor hook、KMI 符号白名单与 uclamp/DT 实现。本文从分区与 KMI 讲起，拆解两种 hook 与模块加载约束，再以 WALT、schedutil 的两个“后门”和 sched_ext 为例说明功能如何落位，最后给出读厂商内核树、写合规模块的工程方法。



> **AI 生成说明**：本文由 AI 根据公开资料整理生成；数据与结论请以原始资料和实测为准。

本文以 Android 16（`android16-6.12`）与 Android 17（`android17-6.18`）的 ACK 源码为准，行号以 6.12 为例。

## 0. 结论速览

1. **GKI 2.0 = 冻结的核心 + 可加载的模块**：`boot.img` 里是 ACK 构建的 GKI，厂商代码在 `vendor_boot` / `vendor_dlkm`，KMI 按季度冻结。
2. **扩展只有四条通道**：私有模块、KMI 导出符号、vendor hook、用户态/DT；hook 本质是 tracepoint，分 `android_vh_*`（可卸载）与 `android_rvh_*`（不可卸载）。
3. **调频不必替换 schedutil**：`cpufreq_target` / `fast_switch` / `resolve_freq` 与 schedutil 的 `map_util_freq` / `set_sugov_update` 是主要挂点。
4. **自研调度靠 sched rvh hook**：WALT 是最复杂的样板；新方向是 sched_ext，6.12 / 6.18 GKI 已开 `CONFIG_SCHED_CLASS_EXT`。
5. **公开内核树 = GKI + hook + 私有模块的合并树**，用于 GPL 合规与开发参考；设备上实际是 GKI 镜像 + `vendor_dlkm` 模块。

## 1. 引子：两件同时成立的事

如果你下载一台国产旗舰的开源内核，会看到大量“不像主线”的代码：自研负载跟踪、游戏绑核、触控 boost、私有温控曲线，甚至整套调度器。但同时，这台设备启动时跑的又是 Google 定义的 **GKI（Generic Kernel Image）**——一个所有厂商共用、ABI 冻结的内核镜像。

这两件事之所以能同时成立，是因为 Android 把“内核”拆成了三层：

- **GKI 核心**：由 ACK（Android Common Kernel）构建，符号与结构体布局冻结；
- **厂商模块**：以 `.ko` 形式放在 `vendor_boot` / `vendor_dlkm`，是厂商唯一能进内核的代码；
- **挂载点**：内核在关键路径上预留的 **vendor hook**，以及用户态可用的 uclamp、sysfs、DT 等接口。

换句话说：**厂商不再“改内核”，而是“往内核的预留插座上插自己的模块”。** 本文就讲这套插座系统是怎么设计的、能插什么、代价是什么。

---

## 2. GKI 到底冻结了什么

### 2.1 从 GKI 1.0 到 GKI 2.0

| 阶段 | 代表版本 | 内核 | 厂商代码形态 |
|---|---|---|---|
| Treble 之前 | Android 8 以前 | 每台设备一棵树 | 随便改 |
| GKI 1.0 | Android 12 / 5.10 | 通用内核 + GKI modules | 厂商模块，但仍与核心同镜像 |
| GKI 2.0 | Android 13 起 / 5.15+ | 单一 GKI 镜像 | 厂商模块独立分区（vendor_dlkm） |

GKI 2.0 的关键变化是：**内核镜像与厂商模块彻底分离**，厂商模块可以单独更新（通过 `vendor_dlkm` 分区），而 GKI 镜像保持 ABI 稳定。

版本对应关系：Android 12 → 5.10、13 → 5.15、14 → 6.1、15 → 6.6、16 → 6.12、17 → 6.18。

### 2.2 启动链与分区

[![GKI 内核架构：核心、Hook 与厂商模块的位置](/images/Kernel/gki-architecture.png)](/images/Kernel/gki-architecture.png)

*图 1：GKI 分层与模块位置。蓝色 = GKI 核心（boot.img），橙色 = 厂商模块（vendor_boot / vendor_dlkm），绿色 = 用户态，灰色 = 硬件；橙线 = hook 挂载，紫线 = KMI 符号调用（点击查看大图）。*

`init` 依据 `modules.load` / `modules.dep` 加载模块；`vendor_boot` 里的模块走 first-stage，`vendor_dlkm` 里的走 second-stage（分区细节见 [AOSP 文档](https://source.android.com/docs/core/architecture/partitions/vendor-odm-dlkm-partition)）。

### 2.3 KMI：冻结的“插座规格”

**KMI（Kernel Module Interface）** 是 GKI 对厂商模块承诺的稳定接口，包含三部分：

1. **导出符号**：模块能调用的函数/变量；
2. **结构体布局**：模块能直接访问的字段偏移；
3. **Hook 签名**：`android_vh_*` / `android_rvh_*` 的参数列表。

每个 GKI 分支都有一份 KMI 快照（`android/abi_gki_aarch64.stg` 等），按季度冻结。厂商模块必须针对对应 KMI 编译，否则加载时 `vermagic` / CRC 不匹配。

**符号不够怎么办？** 不能自己导出，只能向 ACK 提交 patch，把符号加进厂商专属符号表（如 `android/abi_gki_aarch64_qcom`），经 Google review 后进入下一版 GKI。这条路径很慢，所以厂商更倾向于用 hook 而不是要符号。

### 2.4 一句话总结

> GKI 冻结的是“核心 + 接口”，不冻结“策略”。策略必须做成模块，挂在预留点上。

---

## 3. 厂商扩展的四条通道

| 通道 | 机制 | 能做什么 | 代价 |
|---|---|---|---|
| **私有模块** | `.ko` 放入 vendor_boot / vendor_dlkm | 驱动、Governor、文件系统、安全模块 | 只能使用 KMI 白名单符号 |
| **Vendor Hook** | `android_vh_*` / `android_rvh_*` tracepoint | 在核心路径插逻辑、改参数、短路 | 签名进 ABI，不可随意改；restricted 不可卸载 |
| **uclamp / sysfs / cgroup** | 用户态写内核 | 性能提示、频率上下限、绑核 | 只是“提示”，不是硬保证 |
| **设备树（DT）** | vendor_boot 里的 dtb | EAS 能量模型、capacity、热区 | 只能调参数，不能改算法 |

下面重点讲前两条，因为它们才是“厂商魔改”的主体。

---

## 4. Vendor Hook 解剖

### 4.1 本质：藏在核心路径里的 tracepoint

ACK 在 `include/trace/hooks/` 下为每个子系统定义了 hook。宏展开后就是 tracepoint（以调度为例，头文件明确说明这些 tracepoint 不导出到 tracefs，只供厂商模块 attach）：

```c
// include/trace/hooks/vendor_hooks.h（简化）
#define DECLARE_HOOK DECLARE_TRACE
```

调用点长这样：

```c
// 核心代码里
trace_android_vh_cpufreq_target(policy, &target_freq, old_target_freq);
```

没有模块注册时，`static_key_false()` 为假，开销接近 0；有模块注册时，走 `static_call` 跳到模块函数。**这就是“零成本抽象”的实现方式。**

厂商模块侧：

```c
register_trace_android_vh_cpufreq_target(my_target, NULL);
```

### 4.2 普通 Hook 与 Restricted Hook

| | `android_vh_*` | `android_rvh_*` |
|---|---|---|
| 声明宏 | `DECLARE_HOOK` | `DECLARE_RESTRICTED_HOOK` |
| 注册方式 | 标准 tracepoint probe | `android_rvh_probe_register()` |
| 能否注销 | 能 | **不能**（源码注释：`vendor hooks cannot be unregistered`） |
| 典型用途 | 观测、改参数、统计 | 替换逻辑、接管选核、负载跟踪 |
| 生命周期 | 模块可卸载 | 模块常驻，直到重启 |

`DECLARE_RESTRICTED_HOOK(name, proto, args, cond)` 的第四个参数是**调用点门控条件**，例如 `1` 表示无条件调用；核心代码里会先判断 `cond` 再决定是否进入 hook。

restricted 的“不可卸载”不是疏忽，而是设计：这类 hook 往往改写了核心状态（比如接管了调度决策），卸载后状态无法回滚。AOSP 文档也明确写了“连接到受限钩子的模块绝不会卸载”（[kernel-code](https://source.android.com/docs/core/architecture/kernel/kernel-code)）。

### 4.3 Hook 能做什么

LWN 对 2026 年 LPC 的[报道](https://lwn.net/Articles/1098493/)里，Todd Kjos 的原话是：hook 是“**kernel code with few limits**”——可以改数据结构、注入代码、短路原逻辑。具体到调度：

- `android_rvh_select_task_rq_fair(p, prev_cpu, sd_flag, wake_flags, &new_cpu)`：直接改写选核结果；
- `android_rvh_enqueue_task` / `dequeue_task`：在任务进出 runqueue 时维护私有负载；
- `android_rvh_replace_next_task_fair`：接管“下一个跑谁”；
- `android_rvh_try_to_wake_up`：干预唤醒路径；
- `android_rvh_sched_setaffinity`：限制/改写亲和性。

调频侧同理，见第 6 节。

### 4.4 规模：约 800 个，一半在 MM 和调度

LWN 引用的数字：Android 6.6 内核有 3100+ 个 out-of-tree patch，其中 1306 个是“纯 Android”改动，**超过三分之一是 vendor hook**；全内核约 **800 个 hook**，**接近一半在内存管理和 CPU 调度**——因为那正是厂商最想差异化的地方。

仅 `include/trace/hooks/sched.h` 一个文件，6.18 就有 **77 个** hook 声明。

### 4.5 为什么 Google 允许

- 上游化太慢，产品等不起；
- 很多硬件没有 upstream 驱动；
- Google 承认自己“无法判断哪些改动重要”，于是采取**宽松策略**。

代价是 ABI 越来越难演进：hook 签名一旦进入 KMI 就不能随便改。

---

## 5. 私有模块怎么活

### 5.1 放置与加载

- **first-stage**：`vendor_boot` ramdisk 里的模块，启动早期就要用（存储、显示、部分时钟）；
- **second-stage**：`vendor_dlkm` 里的模块，`init` 按 `modules.load` 顺序加载；
- **模块依赖**：`modules.dep`、`modules.softdep` 由构建系统生成，手工加模块时三个文件都要改。

### 5.2 匹配：vermagic、CRC、签名

GKI 的 `gki_defconfig` 打开了：

```
CONFIG_MODVERSIONS=y
CONFIG_MODULE_SIG=y
CONFIG_MODULE_SCMVERSION=y
```

这意味着模块必须：

1. 与内核 `vermagic`（版本 + SMP/preempt 等）一致；
2. 导入符号的 CRC 与内核一致（`MODVERSIONS`）；
3. 通过签名校验（`MODULE_SIG`）。

再叠加 `dm-verity` / AVB，随手替换 `vendor_dlkm` 里的 `.ko` 会导致分区校验失败。实验时一般在 userdebug 上 `adb root && insmod`，而不是改分区。

### 5.3 符号：只能用白名单

模块只能调用 KMI 符号表里的符号。写模块时如果 `insmod` 报 `Unknown symbol`，说明该符号不在白名单——要么换实现（用 hook），要么走 ACK 加符号流程。

### 5.4 一个最小模块

```c
// my_boost.c：在目标频率上做一个简单抬频
#include <linux/module.h>
#include <linux/cpufreq.h>
#include <trace/hooks/cpufreq.h>

static unsigned int boost_khz = 1800000;
module_param(boost_khz, uint, 0644);

static void my_target(void *data, struct cpufreq_policy *policy,
                      unsigned int *target_freq, unsigned int old_target)
{
        if (policy->cpu != 0 || !*target_freq)
                return;
        if (*target_freq < boost_khz)
                *target_freq = boost_khz;
}

static int __init my_boost_init(void)
{
        return register_trace_android_vh_cpufreq_target(my_target, NULL);
}

static void __exit my_boost_exit(void)
{
        unregister_trace_android_vh_cpufreq_target(my_target, NULL);
}

module_init(my_boost_init);
module_exit(my_boost_exit);
MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("demo: cpufreq boost via vendor hook");
```

`Makefile`：

```makefile
obj-m += my_boost.o
```

加载：

```bash
adb push my_boost.ko /data/local/tmp/
adb shell su -c 'insmod /data/local/tmp/my_boost.ko'
adb shell dmesg | tail
```

如果要进 `vendor_dlkm`，把 `my_boost.ko` 加进模块列表，并在 `modules.load` 里追加一行 `my_boost.ko`。

---

## 6. 调频：不改 schedutil 也能改频率

### 6.1 框架在 GKI，驱动在模块

GKI 只保留 cpufreq 框架（`drivers/cpufreq/`），**具体驱动是厂商模块**（少数通用驱动如 SCMI/SCPI 在 GKI 内建）：

- 高通：`qcom-cpufreq-hw`（EPSS）、`qcom-cpufreq-nvmem`（老平台）、`bwmon` / `memlat`（devfreq）；
- 这些驱动注册 `cpufreq_driver`，提供 `target_index` / `fast_switch`。

框架层在关键位置埋了 hook（以 `android16-6.12` 为例）：

| Hook | 关键参数 | 调用点（约） | 典型用途 |
|---|---|---|---|
| `android_vh_cpufreq_resolve_freq` | `policy, *target_freq, old` | `cpufreq.c:547` | 改写候选频率 |
| `android_vh_cpufreq_fast_switch` | `policy, *target_freq, old` | `cpufreq.c:2190` | fast switch 路径夹紧 |
| `android_vh_cpufreq_target` | `policy, *target_freq, old` | `cpufreq.c:2349` | 通用 target 路径抬频/限频 |
| `android_rvh_cpufreq_transition` | `policy` | `cpufreq.c:2201`（另见 400） | 切换完成后的联动（DDR、总线） |
| `android_vh_cpufreq_online` | `policy` | `cpufreq.c:1490` | policy 上线初始化 |
| `android_rvh_show_max_freq` | `policy, *max_freq` | sysfs 读路径 | 对用户态隐藏真实最大频 |
| `android_vh_cpufreq_acct_update_power` | `cputime, task, state` | 统计路径 | 私有功耗模型 |
| `android_rvh_scmi_limit_notify_cb` | `done, dev, limit_khz` | SCMI 平台 | 平台限频通知 |

前三个都带 `unsigned int *target_freq`，模块可以直接改写目标频率——这是“游戏 boost”“触控抬频”“温控封顶”最常用的挂点。

### 6.2 schedutil 的两个“后门”

很多厂商并不替换 governor，而是继续用 schedutil，只在两个点做文章：

```c
// kernel/sched/cpufreq_schedutil.c
trace_android_vh_map_util_freq(util, freq, max, &next_freq, policy,
                               &need_freq_update);   // 约 L204
...
trace_android_rvh_set_sugov_update(sg_policy, next_freq, &should_update); // 约 L130
```

- `map_util_freq`：在 util → freq 映射之后、真正下发之前，厂商可以改写 `next_freq`（比如把 80% util 直接映射到最高频，或者给游戏线程加一条“保底频率”曲线）；
- `set_sugov_update`：厂商可以用 `should_update=false` **否决这次更新**（比如触控滑动期间锁频，避免频率抖动）。

这两个 hook 的存在，使得“自研调频策略”可以完全落在模块里，而 governor 本体仍是 GKI 的 schedutil。

### 6.3 自定义 Governor 也是模块

`cpufreq_register_governor()` 在 6.12 里是 `EXPORT_SYMBOL_GPL`，所以厂商可以把整套 governor 编成模块注册进去（名字可以叫 `walt`、`oplus` 之类）。前提是该符号在对应分支的 KMI 白名单里——这一点要查 `android/abi_gki_aarch64_*` 才能确认。

不过实践中，自定义 governor 的维护成本高于“schedutil + hook”，所以纯自研 governor 更多出现在中低端或老平台。

### 6.4 QoS、温控与用户态

- `freq_qos_add_request()`（`kernel/power/qos.c`，`EXPORT_SYMBOL_GPL`）可以给某策略加“最低/最高频率约束”，充电、温控、游戏模式都能用；
- thermal 框架 + `devfreq` cooling device 做降频；
- 用户态 `perfd` / PowerHAL 直接写 `scaling_min_freq`、`scaling_max_freq`、`scaling_governor`，或通过 uclamp 提需求。

**现实中的国产 ROM，大部分“调频 feature”在用户态完成，内核侧只留少量 hook 做兜底。**

### 6.5 高通平台的典型组合

高通把负载跟踪做成 WALT（见 7.2），调频侧则是：

```
perfd / PowerHAL（用户态）
        │  sysfs / uclamp / ioctl
        ▼
qcom-cpufreq-hw（EPSS 驱动，模块）──► cpufreq 框架（GKI）
        ▲                                   │
        │                                   ├── android_vh_cpufreq_target
        └── bwmon / memlat（devfreq 模块）   └── schedutil + map_util_freq
```

---

## 7. 调度：在 CFS 上“寄生”

### 7.1 调度 Hook 全景

`include/trace/hooks/sched.h` 里的 hook 可以按功能分组：

| 功能 | 代表 Hook | 厂商用途 |
|---|---|---|
| 选核 | `android_rvh_select_task_rq_fair/_rt/_dl`、`select_fallback_rq`、`replace_next_task_fair` | 大小核放置、游戏绑核、RT 优先 |
| 入队/出队 | `enqueue_task`、`dequeue_task`、`enqueue_task_fair`、`dequeue_task_fair` | 维护私有负载、统计 |
| 迁移 | `can_migrate_task`、`migrate_queued_task`、`set_task_cpu` | 限制迁移、亲和性策略 |
| 负载均衡 | `sched_newidle_balance`、`sched_nohz_balancer_kick`、`sched_rebalance_domains`、`find_busiest_queue`、`balance_fair` | 改写均衡决策 |
| 唤醒/抢占 | `try_to_wake_up`、`check_preempt_wakeup_fair`、`schedule`、`tick_entry` | 唤醒加速、抢占偏好 |
| 亲和性 | `is_cpu_allowed`、`sched_setaffinity`、`set_cpus_allowed_ptr` | 后台限核、前台绑核 |
| 负载跟踪 | `update_load_avg_*`、`entity_tick`、`util_est_update`、`place_entity` | 替换 PELT（WALT） |
| 调频联动 | `map_util_freq`、`set_sugov_update`、`cpu_util_cfs_boost` | 自定义频率映射 |
| sched_ext | `task_should_scx`、`scx_ops_enable_state`、`switching_to_scx` | 决定哪些任务进 BPF 调度器 |

[![两条关键链路：Hook 在调频与选核中的位置](/images/Kernel/gki-callchain.png)](/images/Kernel/gki-callchain.png)

*图 2：调频链（上）与调度链（下）上的 hook 位置。两条链都遵循“核心调用 → hook → 模块决策 → 核心继续”，hook 不改变调用顺序，只提供插入点（点击查看大图）。*

### 7.2 WALT：最复杂的 Hook 用户

WALT（Window Assisted Load Tracking）是高通十多年前提上游、被拒后长期随身携带的负载跟踪方案：用固定窗口（默认 20ms）统计任务的 runnable/running 时间，比 PELT 更适合“突发式”的手机负载。

在 GKI 下，WALT 不能改 `kernel/sched/fair.c`，于是：

- ACK 专门提交了 **“ANDROID: Sched: Add vendor hooks required for WALT”**，在调度器关键点加 hook；
- 又导出了 `__balance_callbacks()`，因为 WALT 在模块里操作 rq 后，必须在释放 rq lock 前把 balance callback 处理掉。

WALT 模块通过这些 hook 维护自己的 per-task 窗口统计，并在 `select_task_rq` 里用自己的数据做选核——**厂商侧没有改一行核心代码，但调度行为已经换了一套。**

这也是 LWN 说它是“目前最复杂的 vendor hook 使用者”的原因。

### 7.3 厂商私有调度器

国产厂商的自研调度基本是同一套路：

- **游戏模式**：识别游戏线程 → 绑大核 + 抬频 + RT 化输入线程；
- **优先级反转**：厂商会改锁原语、给关键进程单独 runqueue（LWN 提到的常见用法）；
- **后台限制**：通过 `sched_setaffinity` hook 把小核留给后台；
- **滑动/点击 boost**：在 `try_to_wake_up` / `tick` 里给 UI 线程临时加权重。

这些逻辑全部在 `.ko` 里，通过 `android_rvh_*` 挂进 CFS。

### 7.4 uclamp：官方给的“软通道”

如果需求只是“让这个任务至少跑在某个性能点”，不需要 hook，用 uclamp 即可：

```c
struct sched_attr attr = {
        .size = sizeof(attr),
        .sched_flags = SCHED_FLAG_UTIL_CLAMP_MIN,
        .sched_util_min = 800,   // 0~1024
};
sched_setattr(0, &attr, 0);
```

或者 cgroup：

```bash
echo 800 > /sys/fs/cgroup/<group>/cpu.uclamp.min
```

GKI 的 `gki_defconfig` 里 `CONFIG_UCLAMP_TASK=y`、`CONFIG_UCLAMP_TASK_GROUP=y`，EAS 会直接用这个提示选核选频。Android 的 ADPF（动态性能框架）就是基于 uclamp + CPU headroom 做的。

**局限**：uclamp 是 hint，不是 guarantee；要“硬绑核/硬实时”仍然得靠 hook。

### 7.5 EAS 与能量模型在 DT 里

EAS 的算法在 GKI，但输入参数在厂商 DT：

- `capacity-dmips-mhz`：每个 CPU 的相对算力；
- `dynamic-power-coefficient`：能耗系数；
- `sched-energy-costs` / `idle-states`：不同性能点的代价。

改 DT 就能显著改变选核/选频倾向，而且完全不影响 KMI——这是最“干净”的调优方式。

### 7.6 sched_ext：6.12 之后的新路

Linux 6.12 合并了 sched_ext（可扩展调度类），GKI 6.12 和 6.18 的 `gki_defconfig` 都已经打开：

```
CONFIG_SCHED_CLASS_EXT=y
```

这意味着厂商可以用 **BPF 程序**实现调度策略：

- 用 `struct sched_ext_ops` 定义 enqueue/dispatch/tick 等回调；
- 在 init 阶段加载 BPF 程序，把指定任务切进 scx 调度类；
- 不需要改核心、不需要新符号、不破坏 KMI。

Android 还为此加了一组 hook（`android_vh_task_should_scx`、`android_vh_scx_ops_enable_state`、`android_vh_switching_to_scx` 等），让厂商模块决定“哪些任务交给 BPF 调度器”。

LWN 里 Todd Kjos 确认 sched_ext 已被 Android 内核支持，并提到有厂商又在 sched_ext 上加 hook；同时有工程师在推动把 RT 调度也搬进 sched_ext，以减少 hook 数量。

**注意**：sched_ext 需要特权加载 BPF（vendor init 可以做，普通 App 不行），且它只接管被切进来的任务，CFS 仍然是默认调度类。

---

## 8. 代价：Hook 不是免费的

1. **热路径开销**：单个 hook 是 static key + static call，几乎零成本；但调度器路径上 70+ 个 hook 累积起来，分支和 cache 影响不可忽略。
2. **ABI 冻结**：hook 签名进 KMI 后不能改，历史包袱越积越多；Google 想减少到“可维护”的数量。
3. **restricted 不可卸载**：模块常驻内存，出错只能重启；调试困难。
4. **可观测性差**：多数 hook 不暴露在 tracefs（调度 hook 头文件即明确说明），perf/ftrace 通常看不到，只能靠厂商自己打点。
5. **安全边界**：hook 是内核代码，任何越界/竞态都是 panic 或提权面；GKI 无法审查。
6. **季度适配**：KMI 每季度更新，厂商模块要跟着重编、重测。

Google 的态度很明确：**宽松但希望收敛**。长期方向是 uclamp + sched_ext 替代定制 hook。

---

## 9. 工程实践：读、写、验证

### 9.1 读：定位厂商改了什么

拿到一棵厂商内核树（比如 [MiCode](https://github.com/MiCode/Xiaomi_Kernel_OpenSource)、[OPPO-Source](https://github.com/OPPO-Source)、[OnePlusOSS](https://github.com/OnePlusOSS) 这些公开仓库），最快的定位方式：

```bash
# 1. 所有 hook 注册点
git grep -n "register_trace_android_" -- '*.c'

# 2. 某类 hook 的使用
git grep -n "android_vh_cpufreq_target\|android_rvh_select_task_rq_fair"

# 3. 与 ACK 对比，看新增了哪些 hook
git log --oneline -- include/trace/hooks/

# 4. 看模块清单
cat vendor_dlkm/lib/modules/modules.load 2>/dev/null || \
  find . -name "modules.load" -exec cat {} \;
```

重点看三处：`include/trace/hooks/` 的 diff、`drivers/` 下的私有目录、`modules.load` 里的模块名。

### 9.2 写：选对通道

| 需求 | 首选方案 |
|---|---|
| 只调频率上下限、温控曲线 | sysfs / thermal / freq_qos |
| 给任务提性能需求 | uclamp / ADPF |
| 改 EAS 倾向 | DT（capacity、EM） |
| 拦截频率决策 | `android_vh_cpufreq_target` / `map_util_freq` |
| 替换选核/负载跟踪 | `android_rvh_select_task_rq_*` / `enqueue/dequeue` |
| 整套调度策略 | sched_ext（BPF） |
| 新硬件驱动 | vendor 模块 + 必要时加符号 |

**原则**：能用用户态/DT 解决的，不要进内核；能用一个普通 hook 解决的，不要用 restricted；能用 sched_ext 的，不要加新 hook。

### 9.3 验证清单

```bash
# 模块信息
modinfo my_boost.ko | grep -E "vermagic|depends"

# 加载与日志
insmod my_boost.ko && dmesg | tail -20

# 确认 hook 生效
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
```

ABI 校验（在 ACK 树里）：

```bash
# ACK 用 Kleaf/bazel 管理 KMI 快照，常见目标形如：
#   //common:kernel_aarch64_abi_update_symbol_list
#   //common:kernel_aarch64_abi_diff
# 目标名随分支/版本变化，以 common/BUILD.bazel 为准；
# 比对底层使用 libabigail（abidiff）或 STG。
```

---

## 10. 展望

- **sched_ext 会成为主流扩展点**：不改 KMI、可迭代、可用 BPF 观测，天然适合“游戏/UI 子集”的定制调度。
- **hook 数量会缓慢收敛**：Google 已在推动把 RT 等场景搬进 sched_ext，减少 `android_rvh_*`。
- **6.18 已在旗舰上落地**（Android 17 / `android17-6.18`），`SCHED_CLASS_EXT`、uclamp、vendor hook 的组合会更成熟。
- **厂商的“自研调度”叙事会变**：从“我改了 CFS”变成“我在 BPF 里写了策略”，但底层目标没变——让 UI 线程更快拿到大核和高频。

---

## 附录 A：常用 Hook 速查

### 调度

| Hook | 作用 |
|---|---|
| `android_rvh_select_task_rq_fair` | 改写 CFS 选核结果 |
| `android_rvh_select_task_rq_rt` | 改写 RT 选核 |
| `android_rvh_select_fallback_rq` | 兜底选核（常用于限核） |
| `android_rvh_enqueue_task` / `dequeue_task` | 任务进出 rq |
| `android_rvh_can_migrate_task` | 是否允许迁移 |
| `android_rvh_replace_next_task_fair` | 接管下一个任务选择 |
| `android_rvh_sched_newidle_balance` | newidle 均衡 |
| `android_rvh_sched_nohz_balancer_kick` | nohz 均衡触发 |
| `android_rvh_sched_rebalance_domains` | 周期均衡 |
| `android_rvh_find_busiest_queue` | 选最忙队列 |
| `android_rvh_cpu_overutilized` | 过载判定 |
| `android_rvh_try_to_wake_up` | 唤醒路径 |
| `android_rvh_sched_setaffinity` | 亲和性 |
| `android_rvh_schedule` | 上下文切换 |
| `android_vh_map_util_freq` | util → freq 映射 |
| `android_rvh_set_sugov_update` | 是否下发新频率 |

### 调频

| Hook | 作用 |
|---|---|
| `android_vh_cpufreq_target` | target 路径改频率 |
| `android_vh_cpufreq_fast_switch` | fast switch 路径改频率 |
| `android_vh_cpufreq_resolve_freq` | 候选频率解析 |
| `android_rvh_cpufreq_transition` | 频率切换完成 |
| `android_vh_cpufreq_online` | policy 上线 |
| `android_rvh_show_max_freq` | 隐藏最大频 |
| `android_vh_cpufreq_acct_update_power` | 功耗统计 |

### 关键 config（GKI 6.12 / 6.18）

```
CONFIG_ANDROID_VENDOR_HOOKS=y
CONFIG_UCLAMP_TASK=y
CONFIG_UCLAMP_TASK_GROUP=y
CONFIG_SCHED_CLASS_EXT=y
CONFIG_MODVERSIONS=y
CONFIG_MODULE_SIG=y
```

---

## 附录 B：参考资料

1. AOSP：GKI 架构  
   https://source.android.com/docs/core/architecture/kernel/generic-kernel-image
2. AOSP：为 GKI 开发内核代码（Vendor Hook 一节）  
   https://source.android.com/docs/core/architecture/kernel/kernel-code
3. AOSP：vendor_dlkm 分区  
   https://source.android.com/docs/core/architecture/partitions/vendor-odm-dlkm-partition
4. LWN：Vendor hooks in the Android kernel（2026 LPC 报道）  
   https://lwn.net/Articles/1098493/
5. ACK 调度 hook：`include/trace/hooks/sched.h`  
   https://android.googlesource.com/kernel/common/+/refs/heads/android16-6.12/include/trace/hooks/sched.h
6. ACK 调频 hook：`include/trace/hooks/cpufreq.h`  
   https://android.googlesource.com/kernel/common/+/refs/heads/android16-6.12/include/trace/hooks/cpufreq.h
7. ACK：为 WALT 增加调度 hook 的提交  
   https://android.git.googlesource.com/kernel/common/+/8c1bf2e395e92085b3cf21ab249292cf1c070fcc
8. ACK：导出 `__balance_callbacks` 给 WALT 模块  
   https://android.googlesource.com/kernel/common/+/51ba045c81b3d00225cfe6866e5fd18a1faddf30
9. ACK GKI defconfig（6.12）  
   https://android.googlesource.com/kernel/common/+/refs/heads/android16-6.12/arch/arm64/configs/gki_defconfig
10. 高通厂商符号表 `abi_gki_aarch64_qcom`  
    https://android.googlesource.com/kernel/common/+/refs/heads/android16-6.12/android/abi_gki_aarch64_qcom
