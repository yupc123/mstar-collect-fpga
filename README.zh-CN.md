# MStar Collect FPGA

[English](README.md) | 简体中文

基于安路科技 (Anlogic) PH1 FPGA 的 8 通道数据采集参考设计：AD 采样 → DDR 缓存 → 千兆以太网 UDP 输出，全链路 RTL 开源，使用 Tang Dynasty IDE 开发。

> **两种起步方式，按你的阶段选**
> 买核心板自己开发（送 UDP 桥接 IP）｜ 买整机直接出数据
> 核心板 ¥250 ｜ 8 通道采集板 ¥1500 —— 已烧录固件，开箱即用
> 👉 **[淘宝下单](https://item.taobao.com/item.htm?id=1086034444384)**

## 效果与实物

[![MStar Collect 核心板与采集板](hdl/product_main.png)](https://item.taobao.com/item.htm?id=1086034444384)

采集板实物（核心板 + 底板 + 8 通道 ADC）：

[![数据采集器实物](hdl/collect_picture.png)](https://item.taobao.com/item.htm?id=1086034444384)

> 图片无法显示？[在 Gitee 查看主图原图](https://gitee.com/mstar_ypc/mstar-collect-fpga/raw/master/hdl/product_main.png)。

### 两种用法

| 你的情况 | 推荐 | 价格 |
|---|---|---|
| 想开发自己的数据采集器（换 AD、改前端、集成进自家产品），又不想自己写通信协议栈 | **核心板，送 UDP 桥接 IP** —— FPGA + DDR + 千兆网口做成最小系统，板内已预存 IP 授权签名，无需另外申请，拿到即用；配套安路 PH1 平台的 UDP 桥接网表 + 上位机 DLL，你只需专注模拟前端和算法 | ¥250 |
| 想先评估效果，或直接拿数据 | **8 通道采集板整机** —— 核心板 + 底板 + ADC（电源和网线需自备），接上即可出波形 | ¥1500 |

> **只需要 IP，不想要板子？** UDP 桥接 IP 支持单独授权，可移植到其他 FPGA 平台或集成进自有板卡，具体合作方式欢迎联系洽谈（联系方式见文末）。

## 功能概述

本工程设计用于多通道 AD 数据采集系统，通过以太网 (RGMII) 将采集数据经 UDP 传输至上位机。主要功能包括：

- **多通道 AD 采集**：支持 8 通道 AD 数据采集（CM2268 等 ADC 芯片驱动）
- **DDR 缓存**：通过 DDR 接口实现采集数据的 DMA 缓存
- **以太网传输**：基于 UDP/IP 协议栈，经 RGMII 千兆以太网输出数据
- **触发控制**：支持外部触发信号输入/输出
- **AXI Lite 寄存器接口**：上位机可通过 AXI Lite 总线配置采集参数

## 应用场景

- 多通道信号同步采集与分析
- 振动、声学、超声阵列测试
- 电源、电机、功率器件的波形记录
- 高校教学实验与 FPGA 通信协议学习

## 相关项目

- [GitHub 镜像仓库](https://github.com/yupc123/mstar-collect-fpga) — 本工程的 GitHub 镜像，主仓库位于 Gitee
- [MStar Oscilloscope 上位机示波器](https://gitee.com/mstar_ypc/mstar-oscilloscope) — 与本 FPGA 工程配套的上位机数据采集与波形显示软件

## 工程结构

```
tand_udp/
├── hdl/
│   ├── mstar_udp_top.v          # 顶层模块
│   ├── ad_driver/               # AD 芯片驱动
│   │   ├── adchip_ctrl.v
│   │   ├── cm2268_drv.v
│   │   └── driver_cm2268.v
│   ├── collect/                 # 数据采集逻辑
│   │   ├── mstar_collect.v
│   │   ├── Mstar_collect_ctl.v
│   │   ├── mstar_collectdma.v
│   │   ├── ad_collect_trig_ctrl.v
│   │   ├── ad_dma_axictrl.v
│   │   ├── get_extreflg.v
│   │   ├── onedmafifo_con.v
│   │   └── triggel.v
│   ├── axi_dma/                 # AXI DMA 读写主机
│   │   ├── axi_dma_example_axi_read_master.sv
│   │   ├── axi_dma_example_axi_write_master.sv
│   │   └── axi_dma_example_counter.sv
│   ├── axi_io/                  # AXI Lite 寄存器 IO
│   │   ├── mstar_axifulltopaxi.v
│   │   └── mstar_axilite_io.v
│   ├── udpip/                   # 以太网桥接 IP (加密)
│   │   └── mstar_ethernet_bridge.ipr.v
│   ├── sync/                    # 跨时钟域同步
│   │   ├── sync_block.v
│   │   ├── reset_sync.v
│   │   ├── resetn_sync.v
│   │   └── get_singer_edge.v
│   └── constraint/              # 约束文件
│       ├── mstar_udp_adc.adc    # 引脚约束
│       └── mstar_udp_sdc.sdc    # 时序约束
├── al_ip/                       # 安路 IP 核
│   ├── MIS_DDR/                 # DDR 控制器
│   ├── AXIfull_Matrix/          # AXI Full 互联矩阵
│   ├── AXI_lite_Matrix/         # AXI Lite 互联矩阵
│   ├── AXI_Clock_Converter_ddr/ # AXI 时钟域转换
│   ├── axis_dmadat_fifo/        # DMA 数据 FIFO
│   ├── axis_mac_rxfifo/         # MAC 接收 FIFO
│   ├── axis_macdat_fifo/        # MAC 数据 FIFO
│   ├── fifo_axis_parkenumber/   # 包计数 FIFO
│   ├── fifo_axis_rullcmd/       # 命令 FIFO
│   └── sysPLL/                  # 系统 PLL
├── chip_debugger/               # 调试配置
├── tand_udp.al                  # Tang Dynasty 工程文件
└── tand_udp_devicesetting.cfg   # 器件配置
```

## 目标器件

- **FPGA**: Anlogic PH1P35MDG324-3
- **IDE**: Tang Dynasty ≥ 6.2

## 构建说明

1. 安装 Tang Dynasty IDE (≥ 6.2)
2. 打开 `tand_udp.al` 工程文件
3. 确认目标器件为 PH1P35MDG324-3
4. 执行综合 → 布局布线 → 生成比特流

## 加密 IP 说明

`hdl/udpip/mstar_ethernet_bridge.ipr.v` 为加密 IP 网表，实现以太网桥接功能（含 MAC 层、UDP/IP 协议栈、AXI 总线接口等）。该 IP 以加密形式开源，提供功能接口但不开放源码。

## 联系方式

- 公司：杭州幻智星科技有限公司
- 邮箱：yupc123@qq.com
- 电话：+86-13867435883
- 淘宝：https://item.taobao.com/item.htm?id=1086034444384

## 许可证

详见 [LICENSE](LICENSE) 文件。

## 更新日志

### v1.2 (2026-11-27)
- 工程基线：时间戳 IP 私有化，开源工程不包含 `mstar_timestamp.v` 及其改动
- `.gitignore` 整体排除 `hdl/time/` 私有目录

### v1.1 (2026-11-17)
- 无时间同步基线版本（PPS 与三点时戳开发前的状态）
- 新增 GitHub 公共镜像仓库并拆分双语 README

### v1.0 (2026-10-15)
- 首次开源发布
- 添加全部 RTL 源码文件头（版权声明 + SPDX 许可证标识）
- 添加采集器实物照片