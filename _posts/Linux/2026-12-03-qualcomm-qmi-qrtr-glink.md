---
layout: post
title: "高通 QMI 全栈调研：QMI Socket、QRTR、GLink 与 C/S 模型"
categories: Kernel
tags: Qualcomm QMI QRTR GLink IPC Linux 内核 Android AI生成
author: Jasper
---

{::options toc_levels="2..2" /}

* content
{:toc}

QMI 是高通 SoC 上 AP 与 modem、ADSP、CDSP 之间的控制面协议，但它的真实链路常被一句「QMI over socket」带过。本文按「QMI 报文 → QRTR 路由 → GLink 通道」四层拆开：先讲清 QMI Socket 的四种形态与 C/S 模型，再深入 QRTR 的名字服务、控制协议与流控，以及 GLink 的 intent、buffer 所有权和与 rpmsg 的关系；最后给出 ADSP/CDSP/NPU 与 QMI 的实际关联，以及 thermal 场景的落点。



> **AI 生成说明**：本文由 AI 根据公开资料整理生成；数据与结论请以原始文档和实测为准。

## 0. 结论速览

1. **QMI 只是"消息格式 + 交互模型"**，本身不定义传输。它规定 TLV 编码、请求/响应/指示三类消息、client/server 语义；QMI 报文可以跑在 QMUX、QRTR、GLink、甚至字符设备上。
2. **今天的主流链路是四层**：`QMI 报文 → QRTR 路由（socket） → rpmsg("IPCRTR") → GLink channel → SMEM + mailbox`。QRTR 取代了老的 IPC Router，GLink 取代了老的 SMD（二者又都以上游 rpmsg 框架为收敛点）。
3. **"QMI Socket" 在绝大多数语境下指 `AF_QIPCRTR` 的 `SOCK_DGRAM` socket**：地址是 `(node_id, port_id)`，服务端把 `(service, instance)` 注册到 QRTR 名字服务，客户端按名字查地址后 `sendto()`。本文第 5 节还列出另外三种历史/变体形态（QMUX Unix socket、`/dev/cdc-wdmX` 字符设备、GLink/HAB 通道）。
4. **C/S 模型的三个要点**：服务用 `service id + instance + version` 标识；请求/响应靠 `transaction id` 配对；指示（indication）不占用 transaction，客户端必须先显式订阅。
5. **两个高频坑**：① QRTR 控制报文里的 `instance` 字段是 `version | (instance << 8)` 打包值，直接当 instance 用会错；② QMI 同步请求**超时只代表"调用方不再等待"，不代表对端没执行**，重试要有幂等设计。
6. **与热管理相关**：QMI 服务号 `0x17 = Thermal Sensors (TS)`、`0x18 = Thermal Mitigation Device (TMD)` 是标准分配，但 libqmi 只定义了枚举、没有报文封装；很多平台的温度实际走 TSENS/sysfs 而非 QMI，需先在设备上确认服务是否存在。
7. **ADSP/CDSP/NPU**：ADSP、CDSP 是独立的 QRTR 节点，确实跑 QMI 服务（SSCTL 关机握手、SERVREG 保护域通知、TMD 热缓解、Sensor Manager），但主力控制面不是 QMI（音频 = AGM/AudioReach，计算 = FastRPC）；**NPU（HTP）没有独立节点、没有 QMI 服务**，推理走 FastRPC + QNN，只有热缓解可能由 TMD 的 `cdsp_sw` 间接覆盖（见第 12 章）。

---

## 1. QMI 是什么，从哪来

**QMI = Qualcomm MSM Interface**。它是高通为"应用处理器（AP）控制基带（BP/modem）"设计的一套二进制控制面协议，最早用于 MSM7xxx/AMSS 时代，用来替代 DM/DIAG 那类专有串口协议。后来因为"一套消息模型可以覆盖所有子系统"，被推广到 ADSP、CDSP、WCNSS（Wi-Fi/BT）、SSC（传感器）以及车机上的各种子系统。

QMI 的定位可以类比成"高通内部的 gRPC/protobuf"：

- 只定义**接口描述**（IDL）、**线格式**（TLV）和**调用语义**（request/response/indication）；
- 不定义物理链路、不定义路由、不定义操作系统原语。

### 1.1 演进脉络

| 阶段 | 传输/路由 | 典型形态 | 备注 |
|---|---|---|---|
| 早期 | 串口 / HSIC + **QMUX** | `/dev/smdcntl*`、`/dev/ttyHS*` | QMUX 用 `service + client id` 做多路复用 |
| Android 中期 | **IPC Router**（`AF_MSM_IPC`）+ qmuxd | Unix socket `/dev/socket/qmux_radio/qmux_{connect,client}_socket` | qmuxd 把 QMUX 复用后暴露给各客户端 |
| 现代（Linux/Android） | **QRTR**（`AF_QIPCRTR`）+ **GLink/SMD** | `socket(AF_QIPCRTR, SOCK_DGRAM, 0)` | 内核 `net/qrtr` 提供路由与名字服务 |
| 车载跨 VM | GLink / HAB 通道 | QNX ↔ Android 等 | 跨 hypervisor 的共享内存 + 虚拟中断，多为闭源实现 |

上游内核在 4.7 前后由 Bjorn Andersson（Linaro）引入 `net/qrtr` 与 `drivers/soc/qcom/qmi_interface.c`，把"路由"和"QMI 编解码"从厂商 IPC Router 中拆出来；这段历史在 [[PATCH 0/6] In-kernel QMI handling](https://lore.kernel.org/linux-arm-msm/8737921fw2.fsf@miraculix.mork.no/t.atom) 的讨论里有清晰描述：**消息路由、QMUX 协议、QMI 编码是三件不同的事**。

### 1.2 和相邻协议的区别

| 协议 | 层次 | 谁定义 | 用途 |
|---|---|---|---|
| QMI | 控制面消息 | Qualcomm | AP ↔ 子系统控制（网络、SIM、热、传感器…） |
| QRTR | 路由/寻址 | Linux 内核（源自高通 IPC Router） | 无连接消息路由 + 服务发现 |
| GLink | 链路层 | Qualcomm | 子系统间的可靠通道（channel）、流控、buffer 所有权 |
| rpmsg | 链路抽象 | Linux 内核 | 把 SMD/GLink 统一成 endpoint 模型 |
| AT | 控制面命令 | 3GPP | 模组通用控制，文本协议，带宽低 |
| MBIM | 控制面消息 | USB-IF | USB 模组的标准化控制协议 |
| DIAG | 诊断 | Qualcomm | 日志、抓包、NV 读写 |

---

## 2. 分层模型（本文的主干）

```
┌──────────────────────────── 应用 / 框架 ────────────────────────────┐
│ qmicli / ModemManager / RIL / 自研守护进程（如 thermal daemon）      │
├──────────────────────────────────┬──────────────────────────────────┤
│ QMI 语义层                        │ service id + message id + txn id │
│ （TLV 编解码、request/response/   │ 由 IDL 生成的 *_service_v01.c    │
│   indication）                    │ 或内核 qmi_elem_info 描述表      │
├──────────────────────────────────┴──────────────────────────────────┤
│ 路由 / 复用层（二选一或并存）                                        │
│   · QRTR：node + port 寻址、名字服务、无连接 datagram                │
│   · QMUX：service + client id 复用（老平台 / USB 模组）              │
├─────────────────────────────────────────────────────────────────────┤
│ 链路层                                                              │
│   · GLink：channel、intent 流控、buffer 所有权、版本协商             │
│   · SMD：老平台共享内存通道                                         │
│   · MHI / PCIe：外挂模组（如 SDX）                                  │
│   · tun：内核自测用的假传输                                         │
├─────────────────────────────────────────────────────────────────────┤
│ 硬件：SMEM ring buffer + mailbox / IPC interrupt / doorbell         │
└─────────────────────────────────────────────────────────────────────┘
```

关键点：**每一层只依赖下一层的"搬运能力"**。QMI 不知道自己是跑在 QRTR 还是 GLink 上；QRTR 不知道载荷是不是 QMI；GLink 不知道通道里装的是 QMI 还是 rpmsg 数据。这种解耦正是"QMI 能跨这么多平台"的原因，也是排障时必须先定位"哪一层停止推进"的原因（见第 10 节）。

高通官方 IPC Guide 对三层的职责有一张很精炼的表（[IPC Overview](https://dragonwingdocs.qualcomm.com/System/IPC-Guide)）：

| 层 | 职责 |
|---|---|
| **GLink** | 在物理链路上搬运通道数据，管理通道状态、buffer 所有权、传输协商 |
| **QRTR** | 在 node/port 端点之间路由无连接消息，提供服务名发现 |
| **QMI** | 定义 client/service 消息格式：请求、响应、指示、TLV 载荷 |

---

## 3. QMI 报文格式（线上格式）

所有多字节字段都是**小端序（little-endian）**。一条 QMI 消息 = 外层帧头 + QMI 头 + 若干 TLV。

### 3.1 外层帧：QMUX

QMUX 用于"一条物理链路复用多个 service/client"的场景（USB、串口、SMD 控制通道）：

```
 offset  0        1        2        3        4        5        6
       ┌────────┬─────────────────┬────────┬────────┬────────┬──────────────┐
       │ if_type│    if_len (LE)  │ control│ service│ client │  QMI message │
       │  1 B   │      2 B        │  1 B   │  1 B   │  1 B   │ 6/7 B + TLVs │
       └────────┴─────────────────┴────────┴────────┴────────┴──────────────┘
```

- `if_type`：接口类型（libqmi 内部用 `0x01` 作为 QMUX marker）。
- `if_len`：后续 QMUX 负载长度（不同实现对"是否包含长度字段自身"的约定略有差异，读包时以"能自洽解析出 QMI 头 + TLV 长度"为准）。
- `control`：控制标志，常规请求为 `0x00`。
- `service` / `client`：服务号和客户端 ID，由 CTL 服务的 `ALLOC_CID` 分配。
- 注意：**over QRTR 时没有这一层**（见 3.4）。

### 3.2 QMI 头

服务类消息（7 字节）：

```
 ┌──────────────┬────────────────┬────────────────┬──────────────────┐
 │ type/flags   │  transaction   │    message     │   TLV length     │
 │    1 B       │     2 B (LE)   │   2 B (LE)     │    2 B (LE)      │
 └──────────────┴────────────────┴────────────────┴──────────────────┘
  低 4 位：0=Request 2=Response 4=Indication；高 4 位：flags（请求通常为 0，
  响应常见 0x80 表示"由服务端发出"）
```

**控制类消息（CTL，service 0）是 6 字节**：transaction 只有 **1 字节**，其余相同。这是实现时最容易踩的坑之一（内核 `struct qmi_header` 用的是服务类 7 字节布局，见 [`include/linux/soc/qcom/qmi.h`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/include/linux/soc/qcom/qmi.h)；libqmi 则把 `control_header` 和 `service_header` 分开定义，见 [`qmi-message.c`](https://gitlab.freedesktop.org/mobile-broadband/libqmi/-/blob/main/src/libqmi-glib/qmi-message.c)）。

### 3.3 TLV

```
 ┌──────────┬────────────────┬─────────────────────────┐
 │   type   │     length     │         value           │
 │   1 B    │    2 B (LE)    │      length 字节         │
 └──────────┴────────────────┴─────────────────────────┘
```

规则与经验：

- TLV **紧密排列、不做 4 字节对齐**；解码按 `length` 推进。
- 每个 TLV 独立可选：接收方必须容忍"未知 TLV"和"缺失的可选 TLV"；缺失**强制** TLV 才应报错。
- 响应里的 **Result TLV = `0x02`**：`u16 result`（0=成功，1=失败）+ `u16 error code` + 可选错误字符串。传输层成功 ≠ 业务成功，必须检查它。
- 数组/字符串的 `length` 是该 TLV 值区长度，元素个数由 IDL 决定。

### 3.4 一个最小例子：QMUX 上的 CTL Get Version

以"分配 client id 之前"的 CTL 请求为例（`Get Version Info`，消息号 `0x0021`，无 TLV）：

```
 01   LL LL   00   00   00   00  01  21  00  00  00
 │     │     │    │    │    └──────────────────────── QMI CTL 头（6 B）
 │     │     │    │    │       00=flags  01=txn  0x0021=msg id  0x0000=tlv len
 │     │     │    │    └── client id = 0（此时还没分配 CID）
 │     │     │    └── service = 0x00（CTL）
 │     │     └── control = 0x00
 │     └── if_len (LE)，具体口径见 3.1 的说明
 └── if_type = 0x01
```

**在 QRTR 上则没有最前面的 6 字节 QMUX 头**，载荷直接是 QMI 消息（libqmi 源码里明确写了 *"Build raw QRTR message without QMUX/QRTR header"*，见 [`qmi-endpoint-qrtr.c`](https://gitlab.freedesktop.org/mobile-broadband/libqmi/-/blob/main/src/libqmi-glib/qmi-endpoint-qrtr.c)）。所以同一段 CTL 报文在 QRTR 上只剩 6 字节 `00 01 21 00 00 00`；而**服务类**消息在 QRTR 上是 7 字节头（transaction 2 字节）+ TLV。

> 抓包对比时的口诀：**QMUX 先看 6 字节外层头；QRTR 直接看 QMI 头；CTL 头比服务头少 1 字节。**

---

## 4. C/S（Client-Server）模型

> 术语澄清：本文 C/S 指 **Client/Server**，不是 CS 域（circuit switched）。

### 4.1 标识：service / instance / version

- **service id**：服务类型，Qualcomm 统一分配（见 4.2）。
- **instance id**：同一服务的不同实例（多模、多卡、多子系统时用）。
- **version**：该服务 IDL 的主版本号。

在 QRTR 里，这三者被压进名字服务的 `instance` 字段：**`instance_field = version | (instance << 8)`**（低 8 位版本、高位实例）。内核 [`qmi_interface.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/soc/qcom/qmi_interface.c) 的 `qmi_recv_new_server()` 就是这么拆的：

```c
svc->version  = instance & 0xff;
svc->instance = instance >> 8;
```

### 4.2 常用服务号（节选自 qrtr-tools 与 libqmi）

| ID | 服务 | ID | 服务 |
|---|---|---|---|
| `0x00` | CTL 控制服务 | `0x11` | SAR |
| `0x01` | WDS 无线数据 | `0x12` | IMS |
| `0x02` | DMS 设备管理 | `0x16` | TIME |
| `0x03` | NAS 网络接入 | **`0x17`** | **TS 温度传感器** |
| `0x04` | QOS | **`0x18`** | **TMD 热缓解设备** |
| `0x05` | WMS 短消息 | `0x1A` | WDA |
| `0x06` | PDS 定位 | `0x24` | PDC |
| `0x07` | AUTH | `0x2A` | DSD |
| `0x08` | AT | `0x2B` | SSCTL 子系统控制 |
| `0x09` | VOICE | `0xE1` | RMS |
| `0x0A` | CAT2 | `0x190` | SSC 传感器核心 |
| `0x0B` | UIM | `0x100` | Sensor Manager |
| `0x0C` | PBM 电话本 | `0x1001` | DIAG |
| `0x10` | LOC 定位 | — | — |

完整表见 qrtr-tools 的 [`src/lookup.c`](https://github.com/linux-msm/qrtr/blob/master/src/lookup.c)（含多子系统实例命名：MODEM/LPASS/WCNSS/SENSORS/CDSP/WDSP）。

### 4.3 两条"发现"路径

**路径 A：CTL 服务（QMUX 时代，USB 模组仍在用）**

1. 客户端向 `service 0x00 (CTL)` 发 `GET_VERSION_INFO (0x0021)`，确认版本；
2. 发 `ALLOCATE_CID (0x0022)`，由服务端分配 client id；
3. 用该 client id 向目标 service 发业务请求；
4. 结束时 `RELEASE_CID (0x0023)`。

（消息号取自 libqmi 的 [CTL IDL](https://gitlab.freedesktop.org/mobile-broadband/libqmi/-/blob/main/data/qmi-service-ctl.json)：`0x0020 Set Instance ID`、`0x0021 Get Version`、`0x0022 Alloc CID`、`0x0023 Release CID`。）

**路径 B：QRTR 名字服务（现代平台）**

1. 服务端起一个本地 port，绑定后向 **QRTR 名字服务**（本节点 `QRTR_PORT_CTRL = 0xfffffffe`）发 `NEW_SERVER`，携带 `service / instance / node / port`；
2. 客户端向名字服务发 `NEW_LOOKUP`（可带 service 过滤）；
3. 名字服务把匹配的 `NEW_SERVER` 逐条回给客户端，**最后补一条全 0 的 NEW_SERVER 作为"列表结束"哨兵**；
4. 客户端拿到 `(node, port)` 后直接 `sendto()`，之后不再经过名字服务。

> 细节：名字服务只接受**本节点**发起的 lookup（`from->sq_node == local_node`），且不允许注册 `service 0`（CTL 不走 QRTR 注册）。实现见 [`net/qrtr/ns.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/net/qrtr/ns.c)。

### 4.4 一次交互（时序）

```
 client                         QRTR NS                    service
   │                              │                          │
   │── NEW_LOOKUP(service=0x03) ─▶│                          │
   │◀─ NEW_SERVER(node,port) ─────│                          │
   │◀─ NEW_SERVER(0,0,0,0) 结束 ──│                          │
   │                              │                          │
   │── QMI Request (txn=0x1234) ─────────────────────────────▶
   │◀─ QMI Response(txn=0x1234) ─────────────────────────────│
   │◀─ QMI Indication（异步，不占 txn）──────────────────────│
```

### 4.5 事务与生命周期要点

- **txn id 由客户端分配**，响应必须回填同一个 txn id；服务端并发处理多个请求时靠它解复用。
- **同步接口超时的语义**：高通的 QMI 文档明确写了"timeout 是调用方视角的失败，不证明远端没有收到/处理"（[QMI Client API](https://dragonwingdocs.qualcomm.com/System/IPC-Guide/qmi/client-api)）。所以超时重试要保证幂等，或先查询状态再决定。
- **异步接口**：请求缓冲、响应存储、描述符、回调上下文必须在回调触发前保持有效；取消（`qmi_client_delete_async_txn`）后要防止迟到回调访问已释放内存。
- **指示**：服务端 `send_ind`（单播）或 `broadcast_ind`（广播）；客户端必须在 connect 后注册 indication 回调并完成订阅类请求，否则收不到。
- **服务端**：connect/disconnect 回调里做 per-client 状态的分配与回收；**disconnect 必须取消挂起工作**，否则延迟任务会拿着失效的 client 指针发响应。
- **SSR（子系统重启）**：对端重启后，旧的 `(node, port)` 全部失效，必须重新 lookup；客户端要处理 `DEL_SERVER` / `BYE` 事件，不能缓存地址一辈子。

### 4.6 两套 C/S 框架

| | 用户态（Qualcomm qmi-framework） | 内核态（mainline） |
|---|---|---|
| 客户端 | `qmi_cci`：`qmi_client_init` / `qmi_client_send_msg_sync` / `..._async` / `qmi_client_release` | `struct qmi_handle` + `qmi_add_lookup` + `qmi_txn_init/wait` + `qmi_send_request` |
| 服务端 | `qmi_csi`：`qmi_csi_register` / `send_resp` / `send_ind` / `broadcast_ind` | `qmi_add_server` + `qmi_handle_message` + `qmi_send_response/indication` |
| 编解码 | `qmi_idl` + IDL 编译器（生成 `*_service_v01.c/h`） | `qmi_elem_info` 描述表 + `qmi_encode/decode_message` |
| 传输 | `qcci_xport_qrtr.c` / `qcsi_xport_qrtr.c`（AF_QIPCRTR socket） | `qmi_sock_create()`（AF_QIPCRTR, SOCK_DGRAM） |

用户态框架的分层很清晰（见 [qmi-framework README](https://github.com/qualcomm/qmi-framework)）：`qcci`（client）、`qcsi`（service）、`qencdec`（TLV 编解码）、`common`（公共 CTL 消息）、`tests`（示例）。**它自己不做路由**——"mailman 角色"，只把消息交给 transport。

内核态最值得读的文件是 [`drivers/soc/qcom/qmi_interface.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/soc/qcom/qmi_interface.c)：它把"查服务 → 建 socket → 发请求 → 用 idr 匹配 txn → 解码"这套流程压缩在 ~850 行里，是理解 QMI over QRTR 最短的路径。

---

## 5. "QMI Socket" 到底是什么

这个词没有唯一官方定义，实际有四种形态。判断方法：**看地址类型和打开方式**。

| 形态 | 打开方式 | 地址 | 典型场景 |
|---|---|---|---|
| **QRTR datagram socket** | `socket(AF_QIPCRTR, SOCK_DGRAM, 0)` | `{node_id, port_id}` | 现代 Linux/Android，**默认答案** |
| **QMUX Unix socket** | `connect("/dev/socket/qmux_radio/qmux_connect_socket")` | 文件路径 | 老 Android（qmuxd 时代）、部分模组 |
| **QMI 字符设备** | `open("/dev/cdc-wdm0")` | 设备节点 | USB 模组（qmi_wwan） |
| **GLink/HAB 通道** | `open()` + ioctl / `habmm_socket_open()` | channel 名 / `mm_ip_id` | 子系统间、跨 VM（车机 QNX↔Android） |

### 5.1 形态一：QRTR socket（重点）

`AF_QIPCRTR = 42`，`SOCK_DGRAM`，**保留消息边界**。UAPI 定义在 [`include/uapi/linux/qrtr.h`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/include/uapi/linux/qrtr.h)：

```c
#define QRTR_NODE_BCAST 0xffffffffu
#define QRTR_PORT_CTRL  0xffffffeu

struct sockaddr_qrtr {
    __kernel_sa_family_t sq_family;  /* AF_QIPCRTR */
    __u32 sq_node;                   /* 哪个处理器 */
    __u32 sq_port;                   /* 该处理器上的哪个端口 */
};
```

绑定规则（[`net/qrtr/af_qrtr.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/net/qrtr/af_qrtr.c)）：

- `sq_port = 0`：在 `[0x4000, 0x7fff]` 范围内自动分配临时端口。
- `sq_port < 0x4000`：需要 `CAP_NET_ADMIN`。
- `sq_port >= 0x4000`（含 `QRTR_PORT_CTRL`）：普通进程也可绑定；但控制端口是全局唯一槽位，内核名字服务启动时已占用，用户态再绑会得到 `EADDRINUSE`。
- `bind()` 时 `sq_node` 必须等于 socket 创建时记录的本地 node id，否则 `-EINVAL`。**实践上不要手写 node**：先 `getsockname()` 拿到本地 node，或干脆不 bind、让 `sendto()` 自动绑定。

标准用法（与 [qrtr-lookup](https://github.com/linux-msm/qrtr/blob/master/src/lookup.c) 一致）：

```c
int fd = socket(AF_QIPCRTR, SOCK_DGRAM, 0);
struct sockaddr_qrtr sq; socklen_t sl = sizeof(sq);
getsockname(fd, (void *)&sq, &sl);   /* 拿到本地 node，port 仍为 0 */
sq.sq_port = QRTR_PORT_CTRL;          /* 目标：本节点名字服务 */
sendto(fd, &pkt, sizeof(pkt), 0, (void *)&sq, sizeof(sq));
```

数据面则直接 `sendto()` 到 lookup 得到的 `(node, port)`，对端用 `recvfrom()` 取到源地址；**没有 connect 状态**，服务重启后旧地址立刻失效。

### 5.2 形态二：QMUX Unix socket（qmuxd）

老 Android 上 QMI 客户端不直接碰硬件，而是连一个叫 **qmuxd** 的守护进程。它打开 `/dev/smdcntl*`（或 IPC Router），把 QMUX 帧按 `service/client` 分发给各客户端。客户端侧看到的是 Unix domain **STREAM** socket（[osmocom QMI wiki](https://www.osmocom.org/projects/quectel-modems/wiki/QMI/11)）：

```
/dev/socket/qmux_radio/qmux_connect_socket   # 建链/控制
/dev/socket/qmux_radio/qmux_client_socket    # 数据
```

这条路径在较新的 Android/厂商方案中逐步让位给 QRTR，但 `qmuxd` 与 `/dev/socket/qmux_radio` 在车机、模组 BSP 里仍很常见；看到 `qmux_*` 路径就说明你在这一形态里。

### 5.3 形态三：QMI 字符设备

USB 模组走 `qmi_wwan` 驱动，控制面在 `/dev/cdc-wdm0` 这类字符设备上，帧就是 3.1 节的 QMUX。`qmicli` 对这类设备直接接受字符设备路径（`-d /dev/cdc-wdm0`），对 QRTR 则用 `qrtr://<node>`（帮助里写明 *"Specify device path or QRTR URI (e.g. qrtr://0)"*）。

### 5.4 形态四：GLink / HAB 通道

- **GLink** 给用户态暴露的是**字符设备**：`open → write(send) → read(recv) → ioctl(提交 receive intent) → poll → mmap`（[GLink Use Cases](https://dragonwingdocs.qualcomm.com/System/IPC-Guide/glink/use-cases)）。它长得像 socket，但语义是"通道 + intent"。
- **HAB**（Multimedia Hypervisor Abstraction Layer）是车机上跨 VM 的另一套 API，`habmm_socket_open(mm_ip_id, ...)` 的形态更接近 socket，但它是 hypervisor 抽象层，不是 QMI 协议栈的一部分；QMI 可以作为它的载荷。

> 一句话：**"QMI Socket" = 承载 QMI 的某种端点**。在 Linux 上就是 `AF_QIPCRTR`；在 Android 老版本是 qmuxd 的 Unix socket；在车机跨 VM 是 GLink/HAB 通道。写代码前先确认"我这颗芯片、这个 OS、这个 SDK"用的是哪一种。

---

## 6. QRTR 深入

### 6.1 地址与拓扑

- 每个端点 = `(node_id, port_id)`。`node_id` 标识处理器/路由器节点，`port_id` 标识节点内的端口。
- 本地节点 id 默认 `1`（`qrtr_local_nid`），但**不要硬编码**，用 `getsockname()` 取。
- `0xffffffff` 是广播 node/port，`0xfffffffe` 是控制端口。
- 路由表 = "哪些 node 可达 + 每个 node 上有哪些 server"。节点上下线通过 `HELLO` / `BYE` 传播。

### 6.2 报文头（路由器之间）

`net/qrtr` 内部有两版头（[`net/qrtr/af_qrtr.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/net/qrtr/af_qrtr.c)）：

| 版本 | 大小 | 字段 |
|---|---|---|
| v1 | 32 B | version, type, src_node, src_port, confirm_rx, size, dst_node, dst_port（各 4 B） |
| v2 | 16 B | version(1), type(1), flags(1), optlen(1), size(4), src_node(2), src_port(2), dst_node(2), dst_port(2) |

`flags` 的 bit0 是 `QRTR_FLAGS_CONFIRM_RX`，用于流控确认（见 6.5）。普通用户态看不到这层头，它只在"节点之间"（AP ↔ modem 的 QRTR 路由器）出现。

### 6.3 控制协议

控制报文是 `struct qrtr_ctrl_pkt`（UAPI 里可见），`cmd` 取值：

| 值 | 名称 | 方向/含义 |
|---|---|---|
| 1 | `DATA` | 数据 |
| 2 | `HELLO` | 节点上线 |
| 3 | `BYE` | 节点下线（其所有 server 失效） |
| 4 | `NEW_SERVER` | 服务注册 / lookup 结果 / 列表结束哨兵 |
| 5 | `DEL_SERVER` | 服务注销 |
| 6 | `DEL_CLIENT` | 客户端断开（服务端用于清理 per-client 状态） |
| 7 | `RESUME_TX` | 流控恢复，可以继续发 |
| 8 | `EXIT` | 路由退出 |
| 9 | `PING` | 探活 |
| 10 | `NEW_LOOKUP` | 注册一次查询 |
| 11 | `DEL_LOOKUP` | 取消查询 |

### 6.4 名字服务（NS）

名字服务在**内核**里（`net/qrtr/ns.c`），绑定本地 `QRTR_PORT_CTRL`。行为要点：

- `NEW_LOOKUP` → 遍历所有节点/服务，逐条 `NEW_SERVER` 回复，最后发一条**全 0 的 NEW_SERVER** 表示结束（客户端必须识别这个哨兵，否则会一直等）。
- lookup 是**持续订阅**：之后新注册的服务也会推给你，直到 `DEL_LOOKUP`。
- 只接受本节点发起的 lookup。
- 服务注册时 `service` 和 `port` 不能为 0（CTL 不走 QRTR 注册）。

### 6.5 流控

QRTR 是无连接协议，但**不是**无流控：发送方在缓冲区压力大时给数据包打 `CONFIRM_RX`，接收方处理完后回 `RESUME_TX`；发送侧收到前会挂起（`qrtr_tx_wait`）。这也是为什么"sendto 成功"不代表对端应用已经读走。

### 6.6 传输插件

| 传输 | 文件 | 说明 |
|---|---|---|
| rpmsg/SMD | `net/qrtr/smd.c` | rpmsg 通道名 **"IPCRTR"**；GLink 作为 rpmsg 后端时也走这里 |
| MHI | `net/qrtr/mhi.c` | 外挂模组（PCIe） |
| tun | `net/qrtr/tun.c` | 测试用假链路 |
| （下游）glink | 厂商树里的 `glink.c` | 老 IPC Router 时代直接对接 GLink；上游已统一到 rpmsg |

**这是"QRTR 与 GLink 的关系"最关键的一句**：上游没有 `qrtr_glink` 传输，QRTR 通过 rpmsg 的 `"IPCRTR"` 通道跑在 GLink 之上（`net/qrtr/smd.c` 的 `rpmsg_device_id` 就是 `{ "IPCRTR" }`）。所以调用链是：

```
QMI → QRTR → rpmsg endpoint "IPCRTR" → GLink channel "IPCRTR" → SMEM FIFO
```

### 6.7 与旧 IPC Router 的差异

| | IPC Router | QRTR |
|---|---|---|
| 用户态 family | `AF_MSM_IPC` | `AF_QIPCRTR` |
| 名字服务 | 厂商实现，版本差异大 | 内核 `net/qrtr/ns.c` |
| 传输 | 自带 glink/hsic/mhi xprt | rpmsg / MHI / tun |
| 现状 | 厂商树遗留 | 上游标准 |

---

## 7. GLink 深入

### 7.1 定位

GLink（Generic Link）是**链路层**：给上层提供"通道（channel）"抽象，把通道数据搬到物理链路上，并负责通道状态、buffer 所有权和传输协商。它是**对等、对称**的：两端都能主动开通道、发数据、参与协商。一条物理链路可以承载多条通道。

```
 Client ──▶ GLink core ──▶ transport interface ──▶ transport plug-in ──▶ 物理链路
              │
              ├─ 通道状态机 (CLOSED/OPENING/OPEN/CLOSING)
              ├─ intent 队列（背压）
              └─ 命令处理 (VERSION/OPEN/TX/RX_DONE/CLOSE…)
```

### 7.2 SMEM 上的 FIFO 布局

以 mainline 的 [`qcom_glink_smem.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/rpmsg/qcom_glink_smem.c) 为例：

- SMEM item **478** = 32 字节描述符，4 个 `u32`：`tx_tail, tx_head, rx_tail, rx_head`（字节偏移，不是索引）。
- SMEM item **479** = TX FIFO（AP 侧分配，`SZ_16K`）。
- SMEM item **480** = RX FIFO（对端分配，大小由 `qcom_smem_get()` 返回）。
- head/tail 环绕，`FIFO_ALIGNMENT = 8`，`FIFO_FULL_RESERVE = 8`（防止 head==tail 歧义）。
- 收发通过 mailbox（`mbox_request_channel`）+ IPC 中断通知对端；AP 侧 IRQ 名字是 `glink-smem`。

### 7.3 命令集（`qcom_glink_native.c`）

| 值 | 命令 | 作用 |
|---|---|---|
| 0/1 | `VERSION` / `VERSION_ACK` | 版本协商 |
| 2/4/11 | `OPEN` / `OPEN_ACK` / `CLOSE_ACK` | 通道建立/确认/关闭确认 |
| 3 | `CLOSE` | 关闭通道 |
| 5 | `INTENT` | 通告接收缓冲（收方预提交） |
| 6/14 | `RX_DONE` / `RX_DONE_W_REUSE` | 数据消费完成（可复用缓冲） |
| 7/8 | `RX_INTENT_REQ` / `_ACK` | 发送方主动索要 intent |
| 9/12 | `TX_DATA` / `TX_DATA_CONT` | 数据（首包/续包） |
| 13 | `READ_NOTIF` | 读通知（FIFO 有空位） |
| 15 | `SIGNALS` | 32 位带内信号（可映射 modem 控制线） |

命令头是 8 字节：`u16 cmd; u16 param1; u32 param2;`。

### 7.4 intent：GLink 的背压机制

GLink 没有单独的 credit 协议，而是用 **receive intent**：

```
接收方：queue intent(max_size)  ──▶ 通告"我有可收 N 字节的缓冲"
发送方：选择第一个合适的 intent，写入数据
接收方：处理完 → RX_DONE（或 RX_DONE_W_REUSE）
发送方：收到完成通知 → 释放/复用发送状态
```

- 收方可以排队多个 intent，发送方用"第一个放得下的"。
- 没有合适 intent 时，发送方可以 `RX_INTENT_REQ` 索要；对端拒绝则本次发送失败（`-EAGAIN` 类语义）。
- **所有权规则**：intent 在"可用"期间归接收方 GLink；发送中的 buffer 归发送方；`CLOSE`/SSR 必须通过 abort 回调把两边的私有数据都还回去，否则泄漏。

### 7.5 版本协商与传输选择

- 双方各自从支持的最高版本开始，交换 `VERSION` / `VERSION_ACK`，取较低者；随后按版本协商 feature 位（通常取交集），例如 `INTENTLESS`、`INTENT_REUSE`。
- **协商没完成前链路不算 open**，此时开通道会失败。
- 一个 edge 上有多条 transport 时，按优先级 + 客户端选择信息挑一条；支持通道迁移。

### 7.6 GLink 与 rpmsg 的关系

```
QMI
 └─▶ QRTR（net/qrtr，node/port 路由 + 名字服务）
      └─▶ rpmsg endpoint "IPCRTR"（rpmsg 框架）
           ├─▶ GLink（qcom_glink_smem / qcom_glink_rpm）
           └─▶ SMD（老平台）
```

- GLink 是 rpmsg 的**后端之一**（`qcom_glink_smem` / `qcom_glink_rpm`），rpmsg 再向上提供 endpoint 语义。
- QRTR 只认 rpmsg 的 `"IPCRTR"` 通道，不关心底下是 GLink 还是 SMD。
- 这也解释了为什么换平台（SMD→GLink）时 QMI 层代码可以完全不动。

### 7.7 SSR（子系统重启）

对端重启时：GLink 通道全部关闭、intent 全部回收、rpmsg endpoint 销毁、QRTR 节点发 `BYE`、所有 server 失效。客户端会收到 `DEL_SERVER`，必须重新 lookup 并重建连接。**任何缓存的 `(node, port)` 都不能跨 SSR 使用**。

---

## 8. 一次 QMI 请求的完整旅程

以 `qmicli -d qrtr://0 --dms-get-ids`（读设备信息）为例：

| 步骤 | 所在层 | 发生什么 | 该层增加/消耗的头部 |
|---|---|---|---|
| 1 | 应用 | 构造 DMS `Get IDs` 请求（msg id、TLV） | — |
| 2 | libqmi | 按 IDL 编码 TLV，填 txn id | QMI 头 7 B |
| 3 | libqmi endpoint | 裸 QMI 消息写入 `AF_QIPCRTR` socket | 无（QRTR 不加 QMUX） |
| 4 | 内核 QRTR | 按 `(node, port)` 路由，选择 transport | QRTR 头 v1/v2（32/16 B） |
| 5 | rpmsg | 封成 rpmsg endpoint 消息 | rpmsg 头（实现相关） |
| 6 | GLink | 选 intent、写 TX FIFO、敲 mailbox | GLink 命令头 8 B |
| 7 | 硬件 | SMEM 环 + IPC 中断 | — |
| 8 | 对端 | 逆向解析，交给 DMS 服务 | — |
| 9 | 返回 | Response 沿原路回，txn id 匹配后回调 | — |

排障启示：**先确认是哪一层没有推进**。`sendto` 返回成功只证明到了内核 QRTR；对端有没有收到要看 GLink 的 intent/中断计数；对端有没有处理要看 response（或 QMI result TLV）。

---

## 9. 平台差异

| 平台 | 典型栈 | 注意点 |
|---|---|---|
| Android（新） | RIL → libqmi/qmi-framework → QRTR → GLink | SELinux 对 `/dev/socket/qmux_*` 和 QRTR 端口有策略 |
| Android（旧） | RIL → qmuxd → IPC Router → SMD/GLink | `qmi_socket` 权限、`qmuxd` 用户组 |
| 上游 Linux | ModemManager/libqmi → QRTR → rpmsg → GLink | 需要内核 `CONFIG_QRTR`、`CONFIG_RPMSG_QCOM_GLINK_SMEM` |
| USB 模组 | libqmi → `/dev/cdc-wdmX` → qmi_wwan | 走 QMUX，不用 QRTR |
| 车机跨 VM | QNX/Android → GLink/HAB → 共享内存 | 多为闭源 BSP；HAB 的 `mm_ip_id` 需查 BSP 文档 |
| 老平台 | SMD + IPC Router | `AF_MSM_IPC`，上游已不支持 |

---

## 10. 调试与排障

### 10.1 先分层定位

| 症状 | 首先怀疑的层 |
|---|---|
| 看不到节点/服务 | 传输注册、控制通路（GLink/QRTR 节点是否 HELLO） |
| 服务能看到，lookup 失败 | 名字服务过滤条件、version/instance 打包值 |
| lookup 成功，sendto 失败 | 目标端口、流控、路由 |
| sendto 成功，收不到响应 | 对端服务未处理、txn 不匹配、接收队列 |
| 重启后通信中断 | SSR 处理、缓存地址未刷新 |
| 偶发 ETIMEDOUT | GLink intent 耗尽 / 对端挂起 / 低功耗唤醒丢失 |

### 10.2 常用命令

```bash
# 1) 服务枚举（最有用的一条）
qrtr-lookup                 # 列出所有服务
qrtr-lookup 0x03            # 只看 NAS
qrtr-lookup 0x17            # 看热服务是否存在

# 2) libqmi 直接走 QRTR
qmicli -d qrtr://0 --dms-get-ids
qmicli -d qrtr://0 --dms-get-model

# 3) 内核日志
dmesg | grep -iE 'qrtr|glink|qmi'

# 4) tracepoint（事件组名视内核版本而定，通常是 qrtr）
ls /sys/kernel/tracing/events/qrtr/
echo 1 > /sys/kernel/tracing/events/qrtr/enable
cat /sys/kernel/tracing/trace_pipe

# 5) 中断与唤醒
grep -i glink /proc/interrupts
```

### 10.3 典型错误

| 现象 | 原因 | 处理 |
|---|---|---|
| `bind` 返回 `EINVAL` | `sq_node` 与本地 node 不一致 | 用 `getsockname()` 取 node，或省略 bind |
| `bind` 返回 `EACCES` | 绑定了 `< QRTR_MIN_EPH_SOCKET` 的端口但无 `CAP_NET_ADMIN` | 用 0 自动分配 |
| `EADDRINUSE` | 端口被占（含控制端口） | 换端口 / 确认名字服务未重复启动 |
| lookup 一直阻塞 | 没识别"全 0 NEW_SERVER"结束哨兵 | 见 6.4 |
| 服务查到但 instance 不对 | 把打包值当成了 instance | `version = v & 0xff; instance = v >> 8` |
| 响应 `result != 0` | QMI 业务错误（如不支持、权限、参数） | 解析 Result TLV `0x02`，不要只看 send 返回值 |
| SSR 后全部超时 | 旧地址失效 | 监听 `DEL_SERVER`/`BYE`，重新 lookup |

---

## 11. 与热管理（thermal）的衔接

如果项目要在 Qualcomm 平台上做温度采集或热缓解控制，QMI 侧可以关注：

- **TS（Thermal Sensors，0x17）**：读温度、配置温度上报阈值/周期。
- **TMD（Thermal Mitigation Device，0x18）**：查询/设置热缓解等级。**CDSP 的 `cdsp_sw`、modem 的 `modem`/`pa` 都是 TMD 设备**，内核已有把 TMD 适配成 Linux cooling device 的驱动，详见第 12 章。
- 这两个服务号在 libqmi 的 `QmiService` 枚举里有定义（`QMI_SERVICE_TS = 0x17`、`QMI_SERVICE_TMD = 0x18`），**但没有对应的报文实现**——libqmi 实现了 DMS/NAS/WDS/UIM 等大量业务服务，TS/TMD 却只有枚举、没有 `qmi_message_ts_*` 一类的封装。要用就得拿 Qualcomm 的 IDL（JSON）自己生成编解码代码，或直接手写 TLV；如果目标只是"设档位"，优先走内核 `qmi_tmd` 暴露的 cooling device，不必自己写 QMI。
- 很多平台的温度并不走 QMI，而是 `TSENS` 驱动 + `sysfs`（`/sys/class/thermal/`）或 Android Thermal HAL。**先确认目标平台到底暴露了哪条路**：`qrtr-lookup 0x17` 有输出才说明 QMI 这条路存在。
- 一个稳妥的架构是：**QMI/TS 作为可选后端，sysfs 作为保底**，在守护进程里做能力探测（probe）而不是编译期假设。

> 建议的下一步验证（在目标板上）：
> 1. `qrtr-lookup` 看有没有 `0x17/0x18`；
> 2. 若有，用 `qmicli -d qrtr://<node> --help-all | grep -i thermal` 看 libqmi 是否已支持；
> 3. 若 libqmi 不支持，抓一次厂商工具/闭源库的报文（`strace -e trace=sendto,recvfrom` 或 QRTR tracepoint），反推 TLV 布局，再决定是否自研 IDL。

---


## 12. ADSP / CDSP / NPU 与 QMI 的关系

先给结论，避免绕弯：

| 子系统 | 与 QMI 的关系 | 一句话 |
|---|---|---|
| **ADSP**（LPASS，音频 DSP） | **有 QMI 服务，但不是主力控制面** | 音频走 AGM/AudioReach（GPR over GLink）；QMI 用于传感器、PD 状态、关机握手 |
| **CDSP**（计算 DSP） | **有 QMI 服务，但计算不走 QMI** | 算力走 FastRPC；QMI 管重启（SSCTL）、PD 状态（SERVREG）、热缓解（TMD） |
| **NPU**（Hexagon HTP） | **基本无关** | 不是独立 QRTR 节点，没有 QMI 服务；控制/推理走 FastRPC + QNN |
| SSC / SLPI（传感器） | 有 QMI 服务 | Sensor Manager（0x100）、SSC（0x190） |
| MODEM（MPSS） | QMI 的主场 | DMS / NAS / WDS / UIM / VOICE … |

一句话记忆：**QMI 是"控制面小消息"，FastRPC 是"数据面远程调用"；ADSP/CDSP 两者都有，NPU 只有后者。**

### 12.1 子系统编号：SMEM host id

内核 `subsystem_sleep_stats` 使用的 PID 表可以直接当参照（[LKML patch](https://lkml.iu.edu/hypermail/linux/kernel/1909.0/04969.html)）：

```c
enum subsystem_pid {
    PID_APSS  = 0,
    PID_MODEM = 1,
    PID_ADSP  = 2,
    PID_SLPI  = 3,   /* Snapdragon Sensor Core */
    PID_CDSP  = 5,
};
```

⚠️ **不要把 SMEM host id 当成 QRTR node id**。前者是共享内存的"主机编号"（静态），后者是 QRTR 路由器运行期分配的节点号（`qrtr-lookup` 输出里的 `node` 列）。两者数值经常不同，跨层调试时混用会得出错误结论。

### 12.2 同一条 GLink edge 上的多条 rpmsg 通道

APSS 到每个子系统是一条 GLink edge，edge 上可以并存多条通道：

```
APSS
 ├─ edge "adsp"(LPASS)
 │    ├─ rpmsg "IPCRTR"  → QRTR → QMI（SSCTL / SERVREG / Sensor Manager）
 │    ├─ rpmsg fastrpc   → FastRPC（DSP 侧计算，厂商相关）
 │    └─ DIAG / log 通道
 ├─ edge "cdsp"
 │    ├─ rpmsg "IPCRTR"  → QRTR → QMI（TMD / SSCTL / SERVREG）
 │    └─ rpmsg fastrpc   → FastRPC → QNN → HTP（NPU 推理）
 └─ edge "mpss"(modem)
      └─ rpmsg "IPCRTR"  → QRTR → QMI（DMS/NAS/WDS/…）
```

这解释了一个常见疑问："为什么 `qrtr-lookup` 里有些服务明显属于 DSP，却和 modem 服务混在一起？"——因为它们各自是**独立 QRTR 节点**，只是共用同一个用户态工具和同一套 QMI 消息格式。

### 12.3 ADSP：QMI 是"配角"

**音频不走 QMI。** ADSP 的音频控制面是 AudioReach / AGM：内核里是 `sound/soc/qcom/qdsp6/` 下的 `q6apm.c`、`audioreach.c`（ALSA + GPR over GLink），用户态是 AGM（AudioReach Graph Manager）。所以想控制音频通路、音量、音效，方向是 ALSA/AGM，不是 QMI。

**ADSP 上确实跑 QMI 服务**，主要有三类：

1. **SSCTL（0x2B，Subsystem Control）** —— ADSP 侧的 `sysmon` 服务，负责"优雅关机/重启"的握手。内核 [`qcom_sysmon.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/remoteproc/qcom_sysmon.c) 就是它的 QMI 客户端：
   ```c
   #define SSCTL_SHUTDOWN_REQ        0x21
   #define SSCTL_SUBSYS_EVENT_REQ    0x23
   qmi_add_lookup(&sysmon->qmi, QMI_SERVICE_ID_SSCTL /* 0x2b */, 0, 0);
   qmi_send_request(&sysmon->qmi, &sysmon->ssctl, &txn, SSCTL_SHUTDOWN_REQ, ...);
   ```
   关机时 AP 发 `SHUTDOWN_REQ`，ADSP 回响应或 `SHUTDOWN_READY` 指示（0x21）——**ADSP 与 AP 之间最典型的一条 QMI 链路**。

2. **SERVREG（0x40 Locator / 0x42 Notifier）** —— 保护域（PD）状态通知。内核 [`pdr_interface.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/soc/qcom/pdr_interface.c) 用它注册监听、接收 `STATE_UPDATED` 指示：音频 PD 挂了/起来了，AP 第一时间知道。

3. **Sensor Manager（0x100）** —— 传感器服务。它可能由 SSC 提供，也可能由 ADSP 提供，取决于平台（[LKML 讨论](https://lore.kernel.org/linux-iio/FDNgvJ7ZZjLaxvtcVqsbv9grSzkKe_xTylp1JWzltRetWlLycNFXOfTLz87WwRGC342HKQlohGRjy9WL3eBD3jB8F6Iuswabuq-eYkV18x4=@protonmail.com/T/) 明确写了 *"provided by either SSC … or ADSP"*）。历史平台还有 CSD（0x14，Core Sound Driver）、ADC（0x13）等音频/采集相关服务。

### 12.4 CDSP：QMI 管"状态和热"，FastRPC 管"算"

CDSP 的定位最容易混淆，拆开看：

| 关注点 | 走什么 | 说明 |
|---|---|---|
| 跑模型/算法 | **FastRPC** | `/dev/fastrpc-cdsp`，rpmsg 通道，GLink 承载；QNN 的 HTP 后端即走此路 |
| 热缓解等级 | **QMI TMD（0x18）** | 内核 `qmi_tmd.c` 把它注册成 Linux cooling device，设备名 `cdsp_sw` |
| 关机/重启握手 | **QMI SSCTL（0x2B）** | 同 ADSP 的 sysmon 机制 |
| PD 上下线 | **QMI SERVREG（0x40/0x42）** | PDR 框架 |
| 温度读数 | TSENS / TS（0x17） | 不是 CDSP 自己报，通常由 TSENS 控制器提供 |

热这一条尤其值得展开：mainline 的 [`qmi_tmd.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/soc/qcom/qmi_tmd.c)（2025 年新增）就是一个**把 QMI TMD 适配成 thermal cooling device** 的驱动：

- `QMI_TMD_GET_DEV_LIST_REQ (0x0020)` 枚举远端支持的缓解设备（每条带 `mitigation_dev_id` 和 `max_mitigation_level`）；
- `QMI_TMD_SET_LEVEL_REQ (0x0021)` 设置档位；
- 每个设备注册成 `/sys/class/thermal/cooling_deviceN`，`type` 就是设备名。

CDSP 的映射在 [`qcom_q6v5_pas.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/remoteproc/qcom_q6v5_pas.c) 里写得很直白：

```c
static const struct tmd_name cdsp_tmd_name[] = {
    { .name = "cdsp_sw", .id = QCOM_TMD_CDSP_SW },
};
```

也就是说：**用户态写 `cdsp_sw` 的 `cur_state`，内核会转成一条 QMI TMD 消息发给 CDSP**。这是"thermal 项目 + QMI"最直接的落点。

### 12.5 NPU：HTP 没有自己的 QMI

**NPU 不是独立的 QRTR 节点。** Snapdragon 上的 NPU 是 Hexagon 处理器里的 **HTP（Hexagon Tensor Processor，含 HVX/HMX）**，物理上属于 CDSP 子系统，随 CDSP 固件一起启动/重启。

它的控制与计算路径：

```
用户态 QNN (libQnnHtp) → FastRPC → /dev/fastrpc-cdsp → CDSP 固件 → HTP (HVX/HMX)
```

Qualcomm 官方文档也明确写了这一点：*"libqcperf communicates with the CDSP over FastRPC"*，监控的是 Q6/HVX/HMX 和时钟（[Real-Time NPU Monitoring](https://dragonwingdocs.qualcomm.com/tutorials/npu-monitoring)），设备节点是 `/dev/fastrpc-cdsp`。

因此：

- **没有"NPU QMI 服务"**。不要指望用 QMI 去加载模型、查推理状态或读 NPU 利用率——那是 QNN/FastRPC 的领域。
- **频率/电压/功耗**走 RPMh（RSC）与 DCVS，也不经过 QMI。
- **热**是唯一可能沾边的：CDSP 被 TMD 降档时会连带影响 HTP；但"HTP 是否作为独立 mitigation device 暴露"取决于平台固件返回的 `GET_DEV_LIST`，需要上板实测。

### 12.6 关系矩阵（汇总）

| 能力 | MODEM | ADSP | CDSP | NPU/HTP |
|---|---|---|---|---|
| 独立 QRTR 节点 | ✅ | ✅ | ✅ | ❌（随 CDSP） |
| 跑 QMI 服务端 | ✅ 大量 | ✅ 少量 | ✅ 少量 | ❌ |
| SSCTL 关机握手 | ✅ | ✅ | ✅ | 间接（随 CDSP） |
| SERVREG PD 通知 | ✅ | ✅ | ✅ | 间接 |
| TMD 热缓解 | ✅（`modem`/`pa`） | 视平台 | ✅（`cdsp_sw`） | 视平台（可能含在 `cdsp_sw`） |
| FastRPC 计算 | ❌ | 视平台/厂商 | ✅ | ✅（QNN 必经） |
| 音频控制 | ❌ | ✅（AGM/AudioReach，非 QMI） | ❌ | ❌ |

### 12.7 上板验证（5 条命令）

```bash
# 1) 看有哪些远端子系统（名字就是 adsp/cdsp/mpss）
cat /sys/class/remoteproc/remoteproc*/name

# 2) 看 FastRPC 设备节点（NPU/CDSP 计算入口）
ls -l /dev/fastrpc-*

# 3) 看每个子系统注册了哪些 QMI 服务（node 列区分子系统）
qrtr-lookup

# 4) 看 TMD 暴露出的 cooling device（是否含 cdsp_sw）
for f in /sys/class/thermal/cooling_device*/type; do echo "$f: $(cat $f)"; done

# 5) 看内核里的 QMI 活动（PDR/sysmon/TMD 都会打日志）
dmesg | grep -iE 'sysmon|pdr|servreg|tmd|qmi|adsp|cdsp'
```

### 12.8 对 thermal 项目的落点

1. **想给 CDSP/NPU 降档散热**：找 `type` 为 `cdsp_sw` 的 cooling device，写 `cur_state`（需 root；更规范的做法是让 thermal zone 绑定它）；内核 `qmi_tmd` 会自动转成 QMI `SET_LEVEL`。**不需要自己实现 QMI 客户端**。
2. **想读温度**：优先 TSENS/sysfs；只有确认 `qrtr-lookup 0x17` 存在时，才考虑 TS 服务。
3. **想感知 DSP 重启**：监听 PDR（SERVREG）或 QRTR 的 `DEL_SERVER`；不要缓存 `(node, port)`。
4. **想改 NPU 频率**：不在 QMI 层，走 RPMh/DCVS 或厂商的 perf 接口（如 libqcperf 的 clock 相关 API）。

---

## 13. 参考

**高通官方**
- [IPC Overview](https://dragonwingdocs.qualcomm.com/System/IPC-Guide)
- [GLink Overview](https://dragonwingdocs.qualcomm.com/System/IPC-Guide/glink/overview) / [Use Cases](https://dragonwingdocs.qualcomm.com/System/IPC-Guide/glink/use-cases) / [Debugging](https://dragonwingdocs.qualcomm.com/System/IPC-Guide/glink/debugging)
- [QMI Overview](https://dragonwingdocs.qualcomm.com/System/IPC-Guide/qmi/overview) / [Client API](https://dragonwingdocs.qualcomm.com/System/IPC-Guide/qmi/client-api) / [Service API](https://dragonwingdocs.qualcomm.com/System/IPC-Guide/qmi/service-api) / [Examples](https://dragonwingdocs.qualcomm.com/System/IPC-Guide/qmi/examples)
- [QRTR Overview](https://dragonwingdocs.qualcomm.com/System/IPC-Guide/qrtr/overview) / [Addressing](https://dragonwingdocs.qualcomm.com/System/IPC-Guide/qrtr/addressing) / [APIs](https://dragonwingdocs.qualcomm.com/System/IPC-Guide/qrtr/apis) / [Operations](https://dragonwingdocs.qualcomm.com/System/IPC-Guide/qrtr/operations)

**内核源码**
- [`include/uapi/linux/qrtr.h`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/include/uapi/linux/qrtr.h)
- [`net/qrtr/af_qrtr.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/net/qrtr/af_qrtr.c) / [`ns.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/net/qrtr/ns.c) / [`smd.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/net/qrtr/smd.c)
- [`drivers/soc/qcom/qmi_interface.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/soc/qcom/qmi_interface.c) / [`include/linux/soc/qcom/qmi.h`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/include/linux/soc/qcom/qmi.h)
- [`drivers/rpmsg/qcom_glink_native.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/rpmsg/qcom_glink_native.c) / [`qcom_glink_smem.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/rpmsg/qcom_glink_smem.c)

**用户态实现**
- [libqmi](https://gitlab.freedesktop.org/mobile-broadband/libqmi)（`qmi-message.c`、`qmi-endpoint-qrtr.c`、`data/qmi-service-ctl.json`）
- [Qualcomm qmi-framework](https://github.com/qualcomm/qmi-framework)（`qcci_xport_qrtr.c`、`qcsi_xport_qrtr.c`、`include/qmi_cci.h`、`include/qmi_csi.h`）
- [qrtr-tools](https://github.com/linux-msm/qrtr)（`qrtr-lookup`、`qrtr-cfg`）

**内核里的 QMI 使用者（第 12 章相关）**
- [`drivers/remoteproc/qcom_sysmon.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/remoteproc/qcom_sysmon.c)（SSCTL 关机/SSR 握手）
- [`drivers/soc/qcom/qmi_tmd.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/soc/qcom/qmi_tmd.c)（TMD → thermal cooling device）
- [`drivers/soc/qcom/pdr_interface.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/soc/qcom/pdr_interface.c)（SERVREG 保护域通知）
- [`drivers/misc/fastrpc.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/drivers/misc/fastrpc.c)（ADSP/CDSP/NPU 的计算面，走 rpmsg 而非 QMI）
- [LKML: subsystem sleep stats（SMEM host id 表）](https://lkml.iu.edu/hypermail/linux/kernel/1909.0/04969.html)

**讨论**
- [LKML: In-kernel QMI handling（Bjorn Andersson, 2017）](https://lore.kernel.org/linux-arm-msm/8737921fw2.fsf@miraculix.mork.no/t.atom)

---

## 附录 A：QRTR 服务枚举示例（Linux）

```c
// qrtr_lookup.c —— 枚举本节点 QRTR 名字服务里注册的 QMI 服务
// 编译：gcc -O2 -o qrtr_lookup qrtr_lookup.c
// 运行：./qrtr_lookup [service]      （service 省略则列出全部）
#define _GNU_SOURCE
#include <endian.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/time.h>
#include <unistd.h>
#include <linux/qrtr.h>

int main(int argc, char **argv)
{
    struct sockaddr_qrtr sq;
    socklen_t sl = sizeof(sq);
    struct qrtr_ctrl_pkt pkt;
    struct timeval tv = { .tv_sec = 1, .tv_usec = 0 };
    int fd, n;

    memset(&pkt, 0, sizeof(pkt));

    fd = socket(AF_QIPCRTR, SOCK_DGRAM, 0);
    if (fd < 0) { perror("socket(AF_QIPCRTR)"); return 1; }

    /* 新建 socket 已带本地 node id；sq_port 为 0，sendto 时自动绑定 */
    if (getsockname(fd, (void *)&sq, &sl) || sq.sq_family != AF_QIPCRTR) {
        perror("getsockname"); close(fd); return 1;
    }

    if (argc > 1)
        pkt.server.service = htole32((uint32_t)strtoul(argv[1], NULL, 0));
    pkt.cmd = htole32(QRTR_TYPE_NEW_LOOKUP);

    sq.sq_port = QRTR_PORT_CTRL;   /* 本节点名字服务 */

    setsockopt(fd, SOL_SOCKET, SO_RCVTIMEO, &tv, sizeof(tv));
    if (sendto(fd, &pkt, sizeof(pkt), 0, (void *)&sq, sizeof(sq)) < 0) {
        perror("sendto"); close(fd); return 1;
    }

    printf("  service version instance  node   port\n");
    while ((n = recv(fd, &pkt, sizeof(pkt), 0)) > 0) {
        uint32_t inst;
        if (n < (int)sizeof(pkt) || le32toh(pkt.cmd) != QRTR_TYPE_NEW_SERVER)
            continue;
        /* 全 0 的一条 NEW_SERVER 表示列表结束 */
        if (!pkt.server.service && !pkt.server.instance &&
            !pkt.server.node && !pkt.server.port)
            break;

        inst = le32toh(pkt.server.instance);
        printf("  0x%04x %7u %8u %5u %6u\n",
               le32toh(pkt.server.service),
               inst & 0xff,          /* version  */
               inst >> 8,            /* instance */
               le32toh(pkt.server.node),
               le32toh(pkt.server.port));
    }

    close(fd);
    return 0;
}
```

> 说明：逻辑与 [qrtr-lookup](https://github.com/linux-msm/qrtr/blob/master/src/lookup.c) 一致；本示例省略了服务名表、超时重试和多服务过滤，仅用于验证"lookup → NEW_SERVER → 结束哨兵"这条链路。代码已在开发机上用 stub 头文件通过语法检查，未在目标板运行。

## 附录 B：术语表

| 缩写 | 全称 | 说明 |
|---|---|---|
| QMI | Qualcomm MSM Interface | 控制面消息协议 |
| QMUX | QMI Multiplexing | 基于 service/client id 的复用帧 |
| QRTR | Qualcomm IPC Router（上游名） | 无连接路由 + 名字服务 |
| GLink | Generic Link | 高通链路层，channel + intent |
| SMD | Shared Memory Driver | 老平台共享内存通道 |
| MHI | Modem Host Interface | PCIe 上的模组接口 |
| SSR | Subsystem Restart | 子系统重启 |
| NS | Name Service | QRTR 名字服务 |
| IDL | Interface Description Language | QMI 接口描述，生成编解码代码 |
| CCI / CSI | Common Client / Service Interface | qmi-framework 的客户端/服务端库 |
| HAB | Hypervisor Abstraction Layer | 车机跨 VM 的共享内存/socket API |

## 附录 C：最小 QMI over QRTR 客户端

下面是一个最小可运行实现（约 130 行，已在开发机上用 stub 头文件通过语法检查，未在目标板运行）。它把"lookup → sendto → 解析 TLV"整条链路跑通，适合作为自研客户端的起点：

```c
// qmi_qrtr_hello.c —— 最小 QMI over QRTR 客户端（Linux）
//
// 流程：QRTR 名字服务 lookup DMS(0x02) → 直接 sendto 一条 DMS "Get IDs"(0x0025)
//       → 打印响应头、Result TLV 和原始 TLV 列表。
//
// 编译：gcc -O2 -Wall -o qmi_qrtr_hello qmi_qrtr_hello.c
// 运行：./qmi_qrtr_hello
//
// 说明：这是教学用的最小实现，省略了重试、多实例选择、IDL 解码和错误恢复；
//       生产代码请直接用 libqmi（qmicli）或 Qualcomm qmi-framework。
#define _GNU_SOURCE
#include <endian.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/time.h>
#include <unistd.h>
#include <linux/qrtr.h>

#define DMS_SERVICE 0x02u
#define DMS_GET_IDS 0x0025u

static int lookup_service(int fd, uint32_t service, struct sockaddr_qrtr *out)
{
    struct qrtr_ctrl_pkt pkt;
    struct sockaddr_qrtr ns;
    socklen_t sl = sizeof(ns);

    memset(&pkt, 0, sizeof(pkt));

    /* 新建 socket 已带本地 node id，sq_port 为 0 */
    if (getsockname(fd, (void *)&ns, &sl) || ns.sq_family != AF_QIPCRTR) {
        perror("getsockname");
        return -1;
    }
    ns.sq_port = QRTR_PORT_CTRL;

    pkt.cmd = htole32(QRTR_TYPE_NEW_LOOKUP);
    pkt.server.service = htole32(service);   /* instance=0 表示匹配所有实例 */
    if (sendto(fd, &pkt, sizeof(pkt), 0, (void *)&ns, sizeof(ns)) < 0) {
        perror("lookup sendto");
        return -1;
    }

    while (recv(fd, &pkt, sizeof(pkt), 0) == (ssize_t)sizeof(pkt)) {
        if (le32toh(pkt.cmd) != QRTR_TYPE_NEW_SERVER)
            continue;
        /* 全 0 的 NEW_SERVER 表示列表结束：没有匹配的服务 */
        if (!pkt.server.service && !pkt.server.instance &&
            !pkt.server.node && !pkt.server.port)
            return -1;
        if (le32toh(pkt.server.service) != service)
            continue;

        out->sq_family = AF_QIPCRTR;
        out->sq_node = le32toh(pkt.server.node);
        out->sq_port = le32toh(pkt.server.port);
        return 0;
    }
    return -1;
}

int main(void)
{
    struct sockaddr_qrtr dst;
    struct timeval tv = { .tv_sec = 2, .tv_usec = 0 };
    /* QMI 服务类消息头：type=0(Request), txn=1, msg=0x0025, tlv_len=0 */
    const uint8_t req[7] = { 0x00, 0x01, 0x00, DMS_GET_IDS & 0xff,
                             DMS_GET_IDS >> 8, 0x00, 0x00 };
    uint8_t resp[512];
    ssize_t n;
    size_t off;
    int fd;

    fd = socket(AF_QIPCRTR, SOCK_DGRAM, 0);
    if (fd < 0) {
        perror("socket(AF_QIPCRTR)");
        return 1;
    }
    setsockopt(fd, SOL_SOCKET, SO_RCVTIMEO, &tv, sizeof(tv));

    if (lookup_service(fd, DMS_SERVICE, &dst) < 0) {
        fprintf(stderr, "DMS 服务未找到（modem 未启动或无 QRTR 服务）\n");
        close(fd);
        return 1;
    }
    printf("DMS 位于 node=%u port=%u\n", dst.sq_node, dst.sq_port);

    if (sendto(fd, req, sizeof(req), 0, (void *)&dst, sizeof(dst)) < 0) {
        perror("QMI sendto");
        close(fd);
        return 1;
    }

    n = recv(fd, resp, sizeof(resp), 0);
    if (n < 7) {
        perror("QMI recv");
        close(fd);
        return 1;
    }

    printf("resp: type=0x%02x txn=%u msg=0x%04x tlv_len=%u total=%zd\n",
           resp[0],
           resp[1] | (resp[2] << 8),
           resp[3] | (resp[4] << 8),
           resp[5] | (resp[6] << 8),
           n);

    /* 遍历 TLV：1 字节 type + 2 字节 LE length + value */
    for (off = 7; off + 3 <= (size_t)n; ) {
        uint8_t type = resp[off];
        uint16_t len = (uint16_t)(resp[off + 1] | (resp[off + 2] << 8));

        if (off + 3 + len > (size_t)n) {
            printf("TLV 0x%02x 长度越界（len=%u），停止解析\n", type, len);
            break;
        }
        if (type == 0x02 && len >= 2) {
            uint16_t result = (uint16_t)(resp[off + 3] | (resp[off + 4] << 8));
            printf("TLV 0x02 result=%u%s\n", result,
                   result ? "（业务失败，检查 TLV 内容）" : "（成功）");
        } else {
            printf("TLV 0x%02x len=%u\n", type, len);
        }
        off += 3 + len;
    }

    close(fd);
    return 0;
}
```

三个容易写错的地方：

1. **不要 bind 到固定 port**：`getsockname()` 拿到 node 后直接 `sendto()`，内核会自动分配端口；
2. **CTL 消息是 6 字节头**：本示例用的是 DMS（服务类）消息，所以是 7 字节头；把 `0x25` 换成 CTL 的 `0x21` 时必须去掉一个 transaction 字节；
3. **TLV 0x02 的 result 是 u16 LE**，不是单字节；只看 `sendto` 返回值判断成功一定会踩坑。
