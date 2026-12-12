---
layout: post
title: "Android 热管理栈：thermal-engine、thermal core 与 cooling device"
categories: "Android"
tags: 热管理 thermal-engine thermal-core cooling-device Qualcomm QMI AI生成
author: Jasper
---

{::options toc_levels="2..2" /}

* content
{:toc}

thermal-engine 经常被当成内核模块，其实它是 init 拉起的 native 守护进程；真正待在内核里的是 thermal core、tsens、qmi_tmd 和一堆 cooling device。本文按 L5→L2 把这条栈拆开：谁做策略、谁做机制、cdev 归谁管、远端 TMD 的两条 QMI 路径，以及上板怎么验证。



> **AI 生成说明**：本文由 AI 根据公开资料整理生成；数据与结论请以原始资料和实测为准。

## 0. 结论速览

1. **thermal-engine 是 native 用户态守护进程**（`/vendor/bin/thermal-engine`），由 init 启动，不是内核模块；`lsmod` 里找不到它，内核里也没有同名模块。
2. **整条栈分四层**：App/Framework → Native（thermal-engine、Thermal HAL）→ Kernel thermal framework（thermal core、tsens、cdev）→ Hardware；远端 modem/adsp/cdsp 通过 QMI TMD 接入。
3. **L4 管策略，L3 管机制**：thermal-engine 决定"多少度、降到哪一档"，内核负责"怎么降"（调频、调压、限带宽）以及"降不动就关机"（critical trip）。
4. **cdev 是内核对象**，不是 thermal-engine 的私有概念；thermal-engine 只是通过 sysfs 写它的 `cur_state`。同一个 cdev 不要同时被内核 zone 和 thermal-engine 控制。
5. **远端 TMD 有两条路径**：thermal-engine 直接当 QMI 客户端，或由内核 `qmi_tmd` 把远端 TMD 注册成本地 cdev；两条都行，但不要同时下发档位。

## 1. thermal-engine 是什么：一个 native 守护进程

判断一个东西是不是内核模块，最直接的办法是看它怎么被启动、在什么地址空间里跑。高通平台上的证据很明确：

```text
service vendor.thermal-engine /vendor/bin/thermal-engine -c ${sys.qcom.thermalcfg:-/vendor/etc/thermal-engine.conf}
    socket thermal-send-client stream 0666 system system
    socket thermal-recv-client stream 0660 system system
```

这是 wahoo 的 `init.hardware.rc` 节选 [2]。`service` 意味着由 init fork/exec，运行在用户态；两个 socket 是它与外部通信的入口，不是内核接口。

上板也可以直接确认：

```bash
adb shell 'pidof thermal-engine'
adb shell 'ls -l /proc/$(pidof thermal-engine)/exe'      # -> /vendor/bin/thermal-engine
adb shell 'head -c 4 /vendor/bin/thermal-engine | od -An -tx1'   # 7f 45 4c 46 = ELF
adb shell 'lsmod | grep -i thermal'                       # 通常没有 thermal-engine
```

源码在 `vendor/qcom/opensource/thermal-engine`，对外提供 `libthermalclient.so` 和 `thermal_client_*` API [3]。它内部大致是这几块：

```text
thermal-engine
 ├─ config parser      thermal-engine.conf：thresholds / actions / sampling
 ├─ sensor manager     thermal zone、modem 侧 QMI 传感器、虚拟传感器
 ├─ algorithms         monitor / ss / pid / virtual
 ├─ device manager     cpu / gpu / regulator / 远端 TMD …
 └─ thermal server     AF_UNIX，对外注册回调、动态改配置
```

它和内核的交互只有两类：

- **读**：通过 generic netlink（`thermal` family）接收 trip / 温度采样事件，必要时再读 `/sys/class/thermal/thermal_zone*/temp`；
- **写**：向 `/sys/class/thermal/cooling_deviceN/cur_state` 写档位，由 cpufreq、devfreq、regulator 等驱动真正生效。

所以它既不是驱动，也不直接操作硬件寄存器。顺带澄清一个历史命名：早期 CAF 内核里另有 `msm_thermal` 驱动（3.x/4.x 时代做 CPU 限频），名字相近，但与 thermal-engine 是两套东西。

## 2. 分层架构图

```text
+======================================================================================+
| L5  APP / FRAMEWORK
|     system_server: ThermalService, PowerManager       apps        vendor tools
+======================================================================================+
                     | binder (IThermal)
+======================================================================================+
| L4  NATIVE  (user space, ELF)
|
|     thermal-engine (daemon)                     Thermal HAL service
|     +-------------------------------+           +-------------------------------+
|     | config parser (.conf)         |           | getTemperatures()             |
|     | sensor manager                |           | getCoolingDevices()           |
|     | algorithms: monitor/ss/pid    |           |                               |
|     |             virtual           |           |                               |
|     | device (cdev) manager         |           |                               |
|     | AF_UNIX server                |           |                               |
|     +-------------------------------+           +-------------------------------+
|                    |                                            |
|          libthermalclient.so                       sysfs (read, HAL)
|                    |  netlink genl + sysfs (write, engine)
+====================|============================================|====================+
                     |                                            |
+====================v============================================v====================+
| L3  KERNEL THERMAL FRAMEWORK
|
|   thermal core (drivers/thermal/thermal_core.c)
|     thermal_zone_device -- trip points -- governor -- cooling_device
|            ^                                              |
|            |                                              v
|   sensor drivers                                    cooling drivers
|   - tsens (SoC Tj)                                  - cpufreq-cpuX
|   - qcom-spmi-temp-alarm (PMIC)                     - devfreq / gpu
|   - qcom,lmh (hardware limiter)                     - regulator (VDD)
|   - adc-tm (board NTC)                              - ddr / ufs / panel
|   - qmi_tmd --(QMI TMD 0x18)--> modem/adsp/cdsp     - fan
+======================================================================================+
| L2  HARDWARE
|     TSENS | PMIC ADC / thermal diode | LMH | CPU / GPU / DDR / PMIC | board NTC
|     (sample: L2 -> L3 upward;  control: L3 -> L2 downward)
+======================================================================================+
```

这张图里最值得记住的是两条分界线：

- **L4 与 L3 之间**：上面是策略（阈值、算法、action 选谁），下面是机制（频率、电压、带宽的具体限制）。
- **L3 与 L2 之间**：向上是采样，向下是控制；中间所有东西都由 thermal core 的 `thermal_zone_device` / `cooling_device` 抽象串起来。

## 3. 各层职责

| 层 | 代表组件 | 形态 | 职责 |
|---|---|---|---|
| L5 | `system_server` 的 ThermalService、App、厂商调优工具 | Java / native App | 通过 binder 查询温度、订阅热状态、展示与配置策略 |
| L4 | **thermal-engine**、Thermal HAL、`libthermalclient.so` | 用户态进程 / 动态库 | 读配置、跑算法、把决策写成 cdev 档位或 QMI 请求 |
| L3 | thermal core、tsens、`qcom-spmi-temp-alarm`、`lmh`、`adc-tm`、`qmi_tmd`、cpufreq/devfreq cooling | 内核驱动（内建或 `.ko`） | 采样、trip 判定、governor、限频/限压、critical 关机 |
| L2 | TSENS、PMIC ADC、LMH、CPU/GPU/DDR/PMIC | 硬件 | 被测量与被控制的对象 |
| 远端 | modem(MPSS)、adsp(LPASS)、cdsp 的 TMD 服务（0x18） | 固件 | 远端子系统自己的降档（`modem`、`pa`、`cdsp_sw` …） |

Thermal HAL 与 thermal-engine 通常是两个并列的 native 组件：老实现（`hardware/qcom/*/thermal`）直接读 sysfs，新实现是否经 `libthermalclient` 中转，取决于厂商 HAL 版本。二者读到的是同一批 thermal zone，所以温度数字一般一致，差别在"谁有权改 cdev"。

## 4. 一次温控的完整路径

```text
  TSENS/PMIC --(1) sample--> thermal_zone --(2) genl--> thermal-engine
                                                              |
                            +---------------------------------+
                            |
                            +--(3) local : sysfs cur_state --> cpufreq / devfreq / regulator
                            |
                            +--(4) remote: QMI SET_LEVEL  --> modem / adsp / cdsp
                            |
                            +--(5) temp < thresholds_clr --> restore cur_state
```

| 步骤 | 发生地 | 动作 | 可观察点 |
|---|---|---|---|
| 1 | 内核 sensor 驱动 | TSENS/PMIC/NTC 周期采样，更新 `thermal_zone` | `thermal_zone*/temp` |
| 2 | 内核 thermal core | 越过 trip 或采样更新，发 generic netlink 事件 | `thermal` genl、`dmesg` |
| 3 | thermal-engine | sensor 线程醒来，通知绑定该 sensor 的算法线程；算法比较 `thresholds` / `thresholds_clr` | `logcat \| grep ThermalEngine` |
| 4a | thermal-engine → 内核 | 写 `cooling_deviceN/cur_state`，cpufreq/devfreq/regulator 驱动生效 | `cooling_device*/cur_state` |
| 4b | thermal-engine → 远端 | QMI TMD `SET_LEVEL`（或写 `qmi_tmd` 注册的 cdev） | `qrtr-lookup 0x18`、`dmesg` |
| 5 | 全链路 | 温度回落到清除阈值，算法恢复原档位 | 同上 |

时序上有个容易忽略的点：**算法线程平时是阻塞的**，靠 sensor 线程的条件变量唤醒；sensor 线程又靠 netlink 事件或轮询唤醒。所以温度没变化时，thermal-engine 基本不占 CPU——它不是"每 100 ms 扫一遍所有传感器"的忙轮询模型。

## 5. cdev：归谁管，怎么不打架

`cooling_device` 是 thermal core 对"可降温对象"的统一抽象，能力只有两个状态量：`cur_state` / `max_state`。谁写 `cur_state`，谁就是控制者。实际产品里有三种拓扑。

### 内核 thermal zone 主导

设备树里用 `cooling-maps` 把 trip 和 cdev 绑起来：

```dts
thermal-zones {
    cpu-thermal {
        polling-delay-passive = <250>;
        trips {
            cpu_passive: cpu-passive {
                temperature = <85000>;
                hysteresis  = <2000>;
                type        = "passive";
            };
        };
        cooling-maps {
            map0 {
                trip           = <&cpu_passive>;
                cooling-device = <&cpu0 0 3>;
            };
        };
    };
};
```

governor（`step_wise` / `power_allocator` / `bang_bang` / `user_space`）自动调整档位，**不经过 thermal-engine**。critical trip 也由内核直接触发紧急关机。

### thermal-engine 主导

Qualcomm 手机上更常见的是用户态策略，配置长这样：

```text
[MONITOR-THERM-GOLD]
algo_type    monitor
sampling     500
sensor       skin-msm-therm
thresholds   43500
thresholds_clr 43000
actions      cpu0+cpu3+cpu7
action_info  1555200+1920000+1132800
```

含义是：`skin-msm-therm` 到 43.5 °C 时把三颗 CPU 限到对应频率。thermal-engine 读 zone 温度、跑算法、写 cdev，全程在用户态完成。

### 远端 cdev 由内核 `qmi_tmd` 注册

```text
thermal zone / 用户态 --> cdev "cdsp_sw" --> qmi_tmd --> QMI TMD 0x18 --> CDSP
```

`qmi_tmd`（mainline 2025 年新增）[4] 把远端 TMD 包装成本地 cdev，于是"本地"和"远端"在 thermal core 里是同一种东西，可以直接被 `cooling-maps` 绑定。

> **冲突提醒**：同一个 cdev 不要同时被内核 zone 和 thermal-engine 控制，两边各写各的 `cur_state` 会互相覆盖。CAF 的做法是让 thermal-engine 使用与 thermal core 不同名的 cdev。排查时先看 zone 的 `policy` 和 `cooling-maps`，再看 thermal-engine 的配置，确认同一个设备只归一个控制者。

## 6. 远端子系统：QMI TMD 的两条路径

```text
+-----------------------------+              +-----------------------------+
| thermal-engine              |              | kernel qmi_tmd              |
| (user-space QMI client)     |              | (in-kernel QMI client)      |
+--------------+--------------+              +--------------+--------------+
               |                                            |
               +---------------------+----------------------+
                                     |
                          AF_QIPCRTR SOCK_DGRAM
                                     |
                          +----------v----------+
                          | QRTR (node / port)  |
                          |  name service       |
                          +----------+----------+
                                     |
                          rpmsg "IPCRTR" -> GLink/SMD
                                     |
                          +----------v----------+
                          | modem / adsp / cdsp |
                          | TMD service 0x18    |
                          | cdevs: modem, pa,   |
                          |        cdsp_sw ...  |
                          +---------------------+
```

- **路径 1（用户态）**：thermal-engine 的 `qmi_communication_init` 为每个远端建线程，直接当 QMI 客户端。策略集中在 thermal-engine 时用它。
- **路径 2（内核态）**：`qmi_tmd` 注册 cdev（如 `cdsp_sw`），谁写 `cur_state` 谁触发 QMI。想让 thermal core 统一管理时用它。
- **两条路径不要同时对同一个 TMD 设备下发档位**，否则远端会收到相互矛盾的等级。
- 判断板子上走哪条：`qrtr-lookup 0x18` 有服务，且 `/sys/class/thermal/cooling_device*/type` 里有 `cdsp_sw`，说明路径 2 存在；thermal-engine 的 `logcat` 里出现 TMD 相关打印则说明路径 1 也在用。
- 远端会重启（SSR）：`(node, port)` 失效、cdev 可能重新注册，任何缓存的地址和状态都要重建。这是 QMI 侧最容易踩的坑，细节见配套文章 [6]。

## 7. 接口速查

| 接口 | 路径 / 名称 | 用途 |
|---|---|---|
| 温度 | `/sys/class/thermal/thermal_zone*/{type,temp,trip_point_*}` | 温度与 trip 配置（`temp` 单位 m°C） |
| cdev | `/sys/class/thermal/cooling_device*/{type,cur_state,max_state}` | 降温设备与当前档位 |
| 事件 | generic netlink family `thermal` | trip 触发、温度采样，thermal-engine 靠它唤醒 |
| 控制 socket | `/dev/socket/thermal-*`（`thermal-send-client`、`thermal-recv-client` 等，init 建） | 客户端注册回调、动态改配置 |
| 客户端库 | `libthermalclient.so` / `thermal_client.h` | `thermal_client_*` API |
| 配置 | `/vendor/etc/thermal-engine.conf`（`sys.qcom.thermalcfg` 可覆盖） | 规则：sensor / 阈值 / actions |
| QMI | service `0x18`（TMD） | 远端降档 |
| HAL | `android.hardware.thermal` | 框架层统一接口 |

## 8. 上板验证

```bash
# 1) 温度与 cdev 全貌
for z in /sys/class/thermal/thermal_zone*; do
  echo "$z | $(cat $z/type) | $(cat $z/temp)"
done
for c in /sys/class/thermal/cooling_device*; do
  echo "$c | $(cat $c/type) | $(cat $c/cur_state)/$(cat $c/max_state)"
done

# 2) thermal-engine 是否在跑、用哪份配置
ps -A | grep thermal-engine
getprop sys.qcom.thermalcfg

# 3) 当前 zone 由谁控制（内核 governor 还是 user_space）
cat /sys/class/thermal/thermal_zone*/policy

# 4) 远端 TMD 服务是否存在
qrtr-lookup 0x18

# 5) 抓一次触发过程
logcat -s ThermalEngine
```

判读要点：

- `policy` 是 `user_space` 时，zone 的 trip 不由内核 governor 自动执行，通常意味着有人在用户态接管；
- `cooling_device` 的 `cur_state` 变化而 `logcat` 里没有对应算法打印，说明是内核 zone 在动；
- `qrtr-lookup 0x18` 为空，就不用指望 TMD 路径，降温只能靠本地 cdev。

## 9. 四个常见误区

1. **"thermal-engine 是内核模块/驱动"**：不是。它是 init 启动的 ELF 进程，`lsmod` 里没有，`/proc/kallsyms` 里也没有。内核侧对应的是 thermal core、tsens、qmi_tmd 这些驱动。
2. **"cdev 是 thermal-engine 创建的"**：不是。cdev 由内核驱动注册，thermal-engine 只是消费者；`stop thermal-engine` 后 cdev 仍在，只是没人写它。
3. **"critical 关机靠 thermal-engine"**：不是。critical trip 在内核里直接触发紧急关机，这正是为了保证用户态挂了也能保命。
4. **"温度都走 QMI"**：大多数平台的温度来自 TSENS + sysfs，QMI 的 TS/TMD 只在部分平台和远端子系统上存在。先 `qrtr-lookup 0x17/0x18` 确认，再决定要不要写 QMI 客户端。

## 10. 参考

- [1] 魅族内核团队：[手机温控中枢：高通 Thermal Engine 框架分析](https://kernel.meizu.com/2024/01/12/Qcom-Thermal-Engine-frame-analysis/)
- [2] AOSP：[wahoo init.hardware.rc](https://android.googlesource.com/device/google/wahoo/+/refs/heads/master/init.hardware.rc)
- [3] CAF thermal-engine：[thermal_client.h](https://gerrit-public.fairphone.software/plugins/gitiles/platform/vendor/qcom-opensource/thermal-engine/+/653756b45aa59e0b8c1ce56e078e1223789c14c9/thermal_client.h)
- [4] Linux 内核：[drivers/soc/qcom/qmi_tmd.c](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/soc/qcom/qmi_tmd.c)
- [5] Linux 内核文档：[Thermal sysfs API](https://www.kernel.org/doc/html/latest/driver-api/thermal/sysfs-api.html)
- [6] 本站：[高通 QMI 全栈调研：QMI Socket、QRTR、GLink 与 C/S 模型](https://nextstart.online/2026/12/03/qualcomm-qmi-qrtr-glink/)

一句话收尾：**thermal-engine 做策略，thermal core + cdev 做机制，QMI TMD 把机制延伸到远端子系统。**
