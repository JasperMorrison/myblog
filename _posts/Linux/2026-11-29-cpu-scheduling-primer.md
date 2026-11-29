---
layout: post
title: "CPU 调度入门：从选核、选频到 Android 的频率控制"
categories: Kernel
tags: Linux 调度 EAS PELT schedutil Android uclamp AI生成
author: Jasper
---

{::options toc_levels="2..2" /}

* content
{:toc}

一条微信消息把进程从睡眠中唤醒，内核要在几微秒内决定四件事：它还能分到多少 CPU 时间、去哪个核上跑、那个核跑多快、什么时候轮到它。这四个问题分布在不同的层、由不同的子系统回答，混在一起看就很容易乱。本文用"总分"的结构把它们串起来：先给出四层栈和四个问题，再分别讲份额与时间、位置、速度、约束与覆盖，最后回到一次完整的唤醒流水线。



> **AI 生成说明**：本文由 AI 根据公开资料整理生成；数据与结论请以原始论文和实测为准。

## 0. 一张地图：四个问题、四层栈

### 0.1 调度器只回答四个问题

```
任务醒来
  ├─ 份额：它能分到多少 CPU 时间？   → nice / cpu.weight / cpu.max
  ├─ 位置：去哪个 CPU 上跑？         → sched_domain / EAS / idle 扫描
  ├─ 速度：那个核跑多快？            → PELT / schedutil / OPP
  └─ 时间：什么时候轮到它？          → EEVDF 的 slice / lag / 优先级
```

初学者最容易犯的错，是把"选核"和"选频"当成同一件事。它们其实是两条**独立的轴**：调度器决定去哪个核，cpufreq governor 决定那个核跑多快；两者共享同一份 util 数据，但决策者不同。

### 0.2 四层栈

```
┌──────────────────────────────────────────────────────────────┐
│ L3 用户态   App / ADPF / PowerHAL / perflock / cgroup        │  100ms~s
├──────────────────────────────────────────────────────────────┤
│ L2 调频     schedutil → cpufreq → OPP/EPP → 硬件 DVFS        │  ms~100ms
├──────────────────────────────────────────────────────────────┤
│ L1 调度     fair class (CFS/EEVDF) + PELT + EAS + 负载均衡    │  μs~ms
├──────────────────────────────────────────────────────────────┤
│ L0 硬件     频率 / 电压 / 休眠 / 温度传感器                   │  ns~μs
└──────────────────────────────────────────────────────────────┘
```

越往下时间尺度越短、越"硬"；越往上越接近策略，越容易被人为覆盖。后面每一节，都会明确说这个机制落在第几层。

### 0.3 四类输入：需求、供给、约束、反馈

任何一次决策，输入无非四类：

| 性质 | 含义 | 例子 |
|---|---|---|
| 需求 | 任务想要多少 | util、load、nice、uclamp、latency_nice |
| 供给 | 硬件能给多少 | capacity、OPP、能耗模型、idle state |
| 约束 | 不允许越过什么 | affinity、cpuset、cpu.max、频率上下限 |
| 反馈 | 系统观测到什么 | PELT 更新、overutilized、misfit、thermal_pressure |

**仲裁规则只有一条：硬约束 > 软提示 > 算法默认。** 选核时先砍候选再排序，选频时先算需求再被围栏夹住。

## 1. 引擎：CFS 与 EEVDF

### 1.1 公平的朴素想法

Linux 的普通任务都归 `fair_sched_class` 管，也就是常说的 **CFS**（Completely Fair Scheduler，2007 年进入主线）。它的想法很朴素：让每个任务公平地分享 CPU。

做法是给每个任务记一笔"已经跑了多少"的账，也就是 `vruntime`；每次挑账最少的那个来跑，谁跑得少谁先上。EEVDF 保留了这个账本，又额外给每个任务算了一个虚拟截止时间。

2023 年（6.6）之后，CFS 被 **EEVDF** 取代。名字变了，类名和文件都没变，仍然是 `fair_sched_class` 和 `kernel/sched/fair.c`。对初学者来说只需要记住两点：

- **份额**由权重决定：`nice` 值映射到 `load.weight`，nice 每降 1，权重约放大 1.25 倍；
- **时间**由时间片和虚拟截止时间决定：EEVDF 用 `slice`、`lag`、`deadline` 保证"该轮到我时别让我等太久"，`latency_nice` 可以进一步表达"我愿意等"或"我等不了"。

### 1.2 一个任务的一生

```
创建 ──► 入队 ──► 被选中 ──► 运行 ──► 时间片用完 ──► 再入队
  │        │         │          │
  │        │         │          └─ util 上升 → schedutil 提频
  │        │         └─ EEVDF 按 vruntime/lag 选它
  │        └─ cgroup 检查配额（cpu.max）
  └─ 继承父进程的 nice / cgroup / uclamp
```

这条时间线上已经埋了后面几节的伏笔：入队时被配额限制，被选中由 EEVDF 决定，运行中产生的 util 驱动调频。

### 1.3 配额：cpu.max

cgroup v2 的 `cpu.max = "50000 100000"` 表示"每 100ms 最多跑 50ms"，超额的任务会被 throttle 到下一个周期。

这是 Android 管控后台任务最常用的手段，但它有个副作用：**被限流的任务 util 会偏低**。因为它大部分时间处于"可运行但没跑"的状态，`runnable_avg` 高于 `util_avg`，而 EAS 看到的只是低 util，可能把它放到小核上。这是"份额"和"位置"耦合的典型坑。

> **误区**：`nice` 能影响频率。
> 不能。`nice` 改的是权重，影响份额和一部分选核判断；`schedutil` 用的是 util，不乘权重。所以 renice 不会改变选频。

## 2. 位置：sched_domain 与 EAS

### 2.1 硬件不是平的

CPU 之间有远近：同一个物理核的两个超线程最近，共享 L3 的一组核次之，再往外是同一个簇、同一个 die、跨 NUMA 节点。

```
        DIE (0-7)                    ← 跨簇，迁移贵，只做均衡
       /          \
  MC(0-3)        MC(4-7)             ← 共享 LLC / 同簇，唤醒快路径在这
   /    \          /    \
 cpu0  cpu1     cpu4  cpu5  ...
```

内核把这层关系建成一棵树，每个节点叫 **sched_domain（调度域）**，节点上标着"覆盖哪些 CPU""这一层迁移有多贵"以及一组标志位，比如 `SD_SHARE_PKG_RESOURCES`（共享 LLC）、`SD_ASYM_CPUCAPACITY`（容量不对称）、`SD_BALANCE_WAKE`（这一层允许唤醒均衡）。

### 2.2 for_each_domain：决定"看多远"

任务醒来时，`for_each_domain()` 从最底层往上爬，回答一个问题：**这次我愿意看多远？**

- **快路径**：只在最近一层（LLC / 簇）找个空闲核，找不到就凑合共享——唤醒要快；
- **慢路径**：爬到更高层，认真比较各组的负载，把任务摊到更远的地方——fork / exec 要吞吐。

> **Android 上的坑**：arm64 的 MC 域是按设备树里的 cluster 建的，不是按真实 L3。所以手机上的"同 LLC"约等于"同簇"，而物理 L3 往往是全 SoC 共享的。

### 2.3 EAS：从"找最闲"到"找最省电"

传统做法是"哪儿空往哪儿放"，但在大小核手机上会出问题：全放小核跑不动（misfit），全放大核又费电。

**EAS（Energy Aware Scheduling）** 的思路是：先保证"装得下"，再在装得下的核里选总能耗最低的。

```
wakeup
  │
  ├─ EAS 可用？ ── 否 ──► for_each_domain → idle 扫描
  │        │是
  │        ▼
  │   遍历每个 perf domain（≈ 一个簇）
  │     ├─ fits_capacity(util, capacity)？ 否 → 跳过
  │     ├─ 用能耗模型算"放进去要多花多少电"
  │     └─ 增量最小的胜出；都不如 prev_cpu 就原地不动
  ▼
定核
```

EAS 什么时候可用？三层条件缺一不可：

1. **编译期**：`CONFIG_ENERGY_MODEL` 与 `CONFIG_CPU_FREQ_GOV_SCHEDUTIL` 都要开；
2. **建域期**：系统必须非对称（存在 `SD_ASYM_CPUCAPACITY`），且**每个** CPU 都有能耗模型——缺一个就整体关闭，是 all-or-nothing；
3. **每次决策**：必须是唤醒事件，`rd->pd` 非空，系统未 overutilized。另外任务 util 为 0 时会直接留在 `prev_cpu`，不做能耗比较。

其中 `overutilized` 是最动态的一条：只要有一个 CPU 装不下自己的 util（含 uclamp 修正），EAS 就退出，交回传统负载均衡。

> **误区**：EAS 会做周期迁移。
> 不会。周期迁移是 `load_balance` 的事。EAS 只在唤醒时做精细放置，两者分工明确。

## 3. 速度：PELT、schedutil 与 OPP

### 3.1 PELT：如何描述"这个核有多忙"

不能看瞬时值——一个核此刻恰好空着，不代表它不忙。内核要的是"最近几十毫秒的平均"。

**PELT（Per-Entity Load Tracking）** 的做法是每 1ms 把旧账乘一个略小于 1 的系数，再加上这 1ms 的新账：

```
util_sum = y × util_sum + 本期贡献        y^32 = 0.5
```

也就是"每毫秒忘掉一点，32ms 前的贡献只剩一半"。这样越久远越不重要，而且只需要存一个数。

```
util
1024 ┤            ╭──────────────  ← 跑满后稳定在 1024
     │        ╭───╯
 512 ┤    ╭───╯
     │╭───╯
   0 └──────────────────────────► t
        ↑ 每 1ms 衰减，32ms 减半
```

读的时候归一化：`util_avg ≈ util_sum / 47742`。其中 `47742 = 1024 / (1 - y)`，是"永远满负荷"时的积分饱和值，所以 **1024 就是满格**。

> **三个数字的来历**
> 1024 = `1<<10`，是调度器的定点 1.0：好移位、0.1% 精度、乘法不溢出。
> y 是"半衰期 32ms"翻译出来的衰减系数，`y^32 = 0.5`。
> 47742 = `1024/(1-y)`，满负荷积分；衰减 N 步靠一张 32 项的定点表加右移，既不用浮点也不循环。

### 3.2 schedutil：用 util 定频率

主线的调频 governor 是 `schedutil`，逻辑一行：

```
next_freq ≈ 1.25 × 最高频 × util / capacity
```

那个 1.25 是留给调频的余量（`map_util_perf`）。算完之后还要被硬围栏夹一下：

```
util ──► schedutil: next = 1.25 × max_freq × util / cap
                              │
uclamp / thermal ─────────────┤（修正 util）
                              ▼
                     clamp(next, min, max)   ← perflock 也写这里
                              │
                              ▼
                     cpufreq 驱动 → OPP → 硬件
```

在高通平台上，`cpufreq` 驱动往往只把"性能档位"写给固件，真正的电压和频率由硬件 DVFS 完成。

> **误区**：util 是"CPU 使用率"。
> 不完全是。它是**容量归一化后的需求**：小核跑满（capacity 256）时 util 只有 256；同样的任务搬到大核（capacity 1024）util 还是 256，只占 25%。正因如此，util 才能跨核比较。

### 3.3 能耗模型：它到底记录了什么

EAS 用来算账的 **Energy Model（EM）**，是每个频点一行：

```
perf domain（≈ 一个簇）
├─ OPP 0:  freq=300MHz   power=50mW    cost=...
├─ OPP 1:  freq=800MHz   power=120mW   cost=...
└─ OPP 2:  freq=1.8GHz   power=400mW   cost=...
```

关键点：**CPU 的 `power` 是"单核"功率，不是整簇功率**；`cost = power × max_freq / freq`；EAS 汇总整个域时用的是

```
E_pd = cost × sum_util / 1024
```

所以模型对负载的处理是**线性的**：一个 3 核的簇，1 核 100%、2 核空闲，模型算出来的能量正好是"3 核全满"的 1/3。

但物理上并不是。空闲核仍然漏电，簇的共享 L2、uncore、时钟树照常工作，电压也仍按最高频给——模型把空闲核直接记成 0，只对动态功耗成立。真实功耗会明显高于这个比例，所以 EM 是**用于相对比较的估算**，不是功率计。

> **误区**：EM 是"满载功耗"。
> 不是。它是**每个频点下的功率**，负载维度由 EAS 用 `sum_util` 线性折算。厂商系数填得准不准，直接决定 EAS 的判断质量。

## 4. 约束与覆盖：谁能一票否决

### 4.1 三层仲裁

```
需求 → 硬约束过滤 → 软提示打分 → 算法决策 → 执行 → 反馈
```

| 性质 | 例子 | 效果 |
|---|---|---|
| 硬约束 | affinity、cpuset、isolcpus、cpu.max、频率上下限、温控 | 直接砍候选 / 夹死范围 |
| 软提示 | uclamp、latency_nice、EAS 的 fits_capacity | 影响排序，不禁止 |
| 覆盖 | perflock / PowerHAL、厂商 sched_boost | 带超时地临时改硬约束 |

### 4.2 uclamp 与"写频率节点"不是一回事

这是最容易混的一对：

| | uclamp | sysfs 频率节点 |
|---|---|---|
| 粒度 | **任务 / 线程** | **簇**（整个 policy） |
| 语义 | "我要多少算力" | "频率只能在这个区间" |
| 影响选核 | **是**（装不下小核就上大核） | 基本否 |
| 生命周期 | 随任务，自动消失 | 直到被改写，会泄漏 |

`uclamp.min = 1024` 看起来像"锁最高频"，但它是通过把 util 抬到不低于 capacity 来实现的，所以还会顺带改变任务的落点。

### 4.3 perflock：带超时的 sysfs 写入器

Android 上还有一类用户态服务（高通的 perflock、Pixel 的 perfmgr、MTK 的 perfctl），做的是：

```
perflock(频率下限, cluster, 1.8GHz, timeout=200ms)
```

它通常就是替你写 `scaling_min_freq`，但补了两个 sysfs 没有的能力：**超时自动释放**、**多客户端聚合**（取最严的那个）。所以它是"临时冲刺"工具，而不是精细控制工具。

现代 Android 的方向是用 **ADPF / PerformanceHint** 把 App 的需求变成 uclamp——粒度到任务、不会泄漏、还能影响选核。

### 4.4 温控：跨层的反馈

`thermal_pressure` 表示"因温控损失的算力"。它同时做两件事：压低 capacity（影响选核），压低 util（影响选频）。这是唯一一个同时作用在两条轴上的反馈信号，也解释了为什么手机一热，性能会"整体性"下降。

## 5. 回到那条微信

把整条链路走一遍：

```
① 中断在 CPU 0（小核）上处理，唤醒微信线程
② 硬约束过滤：亲和性、cgroup 配额、online 状态
③ 量需求：PELT 给出 util，uclamp 修正
④ EAS 若可用：遍历各簇，跳过装不下的，选能耗增量最小的
   否则：for_each_domain → find_idlest_cpu / select_idle_sibling
⑤ 定核，入队；EEVDF 按 vruntime/lag 决定何时轮到它
⑥ 运行中 util 变化 → 通知 schedutil → 算频率 → clamp → 写 OPP
⑦ 太热？thermal_pressure 压低可用算力，反向影响选核和选频
⑧ 用户态不满意？ADPF 抬 uclamp，PowerHAL 抬频率围栏
```

对应到四层：

| 步骤 | 层 | 机制 |
|---|---|---|
| ② | L1 + cgroup | 约束过滤 |
| ③④ | L1 | PELT + EAS |
| ⑤ | L1 | EEVDF |
| ⑥ | L2 | schedutil + OPP |
| ⑦ | L2 | thermal |
| ⑧ | L3 | ADPF / perflock |

## 6. 排查口诀与术语表

### 6.1 排查口诀

**"先看配额，再看落点，再看频率，最后看热。"**

1. 任务根本跑不到：查 `cpu.max`、cgroup、affinity；
2. 跑到了不合适的核：查 EAS 是否生效、capacity 配置、overutilized；
3. 落点对了但很慢：查频率被谁钉住（`scaling_min/max_freq`）；
4. 频率上不去：查 thermal、EPP、厂商限频。

最好的工具是 **Perfetto**：同时抓 cpufreq、uclamp 和进程轨道，一眼就能看出"频率是跟着 uclamp 走，还是被某个服务钉死了"。

### 6.2 术语表

| 术语 | 一句话 |
|---|---|
| CFS / EEVDF | 普通任务的调度类，管份额和时间 |
| sched_domain | 按硬件远近分层的 CPU 组 |
| MC 域 / LLC | 内核认定的"共享缓存层"，Android 上约等于簇 |
| PELT | 指数衰减的负载统计，产出 util / load |
| util_avg | 容量归一化的需求，1024 为满格 |
| uclamp | 任务级的性能需求提示，影响选核和选频 |
| EAS | 在"装得下"的前提下选能耗最低的核，只在唤醒时用 |
| overutilized | 有 CPU 装不下自己的 util，EAS 让位 |
| schedutil | 用 util 算目标频率的 governor |
| OPP | 频点与电压的组合，调频的候选集 |
| EM | 每个 OPP 的功耗，EAS 用它算账 |
| perflock | 用户态带超时的频率锁服务 |
| ADPF | Android 的性能提示框架，最终落到 uclamp |

### 6.3 结语

调度看起来有一堆名词：EAS、PELT、uclamp、schedutil、perflock……但把它们放回那四层栈、那四个问题里，就只剩一句话：

> **份额决定能不能跑，位置决定在哪跑，速度决定跑多快，时间决定什么时候跑；四者各自有需求、供给、约束、反馈四种输入，冲突时硬约束赢。**

下次看到一条"手机卡顿"的 trace，先别急着翻代码——按这四问定位，多半能在十分钟内找到是哪一层在捣鬼。
