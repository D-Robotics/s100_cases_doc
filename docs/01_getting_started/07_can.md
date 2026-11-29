---
title: "CAN 接口"
description: "CAN 常用于电机等设备的控制与状态反馈。通过 RDK S100 MCU 域的 CAN5 读取 GM6020 的转速和温度，再使电机以 30 rpm 运行 5 秒后停止。"
sidebar_position: 7
---

# CAN 接口

CAN 常用于电机等设备的控制与状态反馈。通过 RDK S100 MCU 域的 CAN5 读取 GM6020 的转速和温度，再使电机以 30 rpm 运行 5 秒后停止。

## 硬件连接

断开板卡和电机电源，按 [官方扩展板说明](https://developer.d-robotics.cc/rdk_s_doc/Quick_start/hardware_introduction/rdk_s100/rdk_s100_mcu_port_expansion_board) 用 FPC 连接 RDK S100 与 MCU 扩展板，再连接 CAN5 和电机。

**RDK S100 主板与 MCU 扩展板的 FPC 连接图**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/can-gm6020-fpc-connection.jpg" alt="图片展示了RDK S100 主板与GM6020扩展板的FPC连接情况。RDK S100 主板位于下方，带有散热片，其右侧有多个接口。GM6020扩展板位于上方，带有绿色接口和黑色标签，标签上标注“GM6020 1200 MHz 800MHz FPC”。连接处有黑色固定带固定。该图片与文档中“接线”部分内容相关，直观呈现了RDK S100 主板与扩展板的连接状态，辅助理解接线操作。" style={{ width: '70%' }} />

| 扩展板 | GM6020 |
| --- | --- |
| CAN_L | 黑线 |
| CAN_H | 红线 |

在 CAN5 上接跳线帽，接入 120Ω 终端电阻。

**整体接线图**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/can-motor-wiring.jpg" alt="图片展示了D-ROBOTICS开发板及相关组件。左侧为带有透明保护罩的开发板，其上有风扇、USB接口等。右侧是带有“ZERO AXIS”标识的电机，连接有蓝色、黑色等多根线缆。中间偏上位置有一个黑色圆形设备，连接有红色、白色、黑色线缆。该图片与文档中启动MCU1的内容相关，可能是用于说明开发板及电机的连接情况，为后续操作提供硬件环境参考。" style={{ width: '70%' }} />

## 使用方法

使用 MCU 域控制 G6020 电机。MCU 环境与固件说明见 [MCU 快速入门](https://developer.d-robotics.cc/rdk_s_doc/Advanced_development/mcu_development/basic_information)，CAN 接口配置见 [CAN 使用指南](https://developer.d-robotics.cc/rdk_s_doc/Advanced_development/mcu_development/mcu_can)。

**板端配置**：

| 板端系统 | V4.0.5 |
|-|-|
| 电机 ID | 1 |
| 通信速率 | 1 Mbps |

执行以下命令，下载并解压 V4.0.5 对应固件：

```bash
cd /tmp
wget -O mcu1-product.zip 'https://archive.d-robotics.cc/downloads/os_images/rdk_s100/RDKS100-V4.0.5_20260507/RDK_MCU_SDK/board_support_package/firmwares/mcu1-product.zip'
unzip -q -o mcu1-product.zip -d mcu1-product
```

执行以下命令安装固件：

```bash
install -m 0644 /tmp/mcu1-product/debug/S100_MCU_SIP_V2.0/S100_MCU_DEBUG.elf /lib/firmware/S100_MCU_DEBUG.elf
sync
```

通过 `remoteproc_mcu0` 启动 MCU1 固件：

```bash
cd /sys/class/remoteproc
echo S100_MCU_DEBUG.elf > remoteproc_mcu0/firmware
echo start > remoteproc_mcu0/state
sleep 2
cat remoteproc_mcu0/firmware
cat remoteproc_mcu0/state
cat remoteproc_mcu1/alive
cat remoteproc_mcu1/mcu_version
```

确认固件名为 S100_MCU_DEBUG.elf，state 为 running，alive 为 alive 后继续。

## 程序部署

```bash
mkdir -p /root/rdk_demo /root/rdk_demo/data/downloads
cd /root/rdk_demo/data/downloads
wget -O s100_gm6020_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100_gm6020_demo.tar.gz &&
tar -xzf s100_gm6020_demo.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100_gm6020_speed
make clean all test
```

后续始终在 s100_gm6020_speed 目录运行，CANHAL 需要读取其中的 config。

## 效果展示

先仅读取反馈：

```bash
cd /root/rdk_demo/s100_gm6020_speed
./gm6020_demo monitor --id 1 --channel 5 --seconds 3
```

运行结果如下图：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/can-gm6020-feedback-log.png" alt="这是GM6020设备运行时的反馈日志截图，展示了终端命令行输出的调试信息，包含设备运行的配置参数、通道注册状态，以及多组编码器的转速、温度等实时监测数据。截图开头显示用户执行命令进入对应目录，随后输出IPCF插件加载、通道注册成功的日志，最后以列表形式呈现各编码器模块的ID、转速与温度信息，该内容与文档中“读取反馈并运行”的操作相对应，是设置转速30转/分钟、运行5秒后，GM6020运行时的设备反馈数据。" style={{ width: '100%' }} />

设置转速为 30 转/分钟并运行 5 秒，执行以下命令：

```bash
cd /root/rdk_demo/s100_gm6020_speed
./gm6020_demo speed --id 1 --rpm 30 --seconds 5
./gm6020_demo monitor --id 1 --channel 5 --seconds 3
```

GM6020 运行效果演示。

<video controls width="40%" preload="metadata"><source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/can-gm6020-demo.mp4" type="video/mp4" /></video>

## 常见问题

- 无反馈：检查 24 V 供电、ID=1、CAN_H/CAN_L、公共地及终端电阻，再确认 MCU1 为 running / alive。
- 找不到配置：进入 /root/rdk_demo/s100_gm6020_speed。
