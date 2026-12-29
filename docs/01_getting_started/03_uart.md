---
title: "UART 接口"
description: "UART 用于设备间的串口通信。将 UART2 的 TX 与 RX 短接，运行回环示例，在终端发送并接收数据，以了解串口收发的基本流程。"
sidebar_position: 3
---

# UART 接口

UART 用于设备间的串口通信。将 UART2 的 TX 与 RX 短接，运行回环示例，在终端发送并接收数据，以了解串口收发的基本流程。

## 环境准备

RDK S100 默认启用 I2C5、禁用 UART2。使用 UART2 需配置设备树覆盖文件，以启用 UART2 并禁用 I2C5。写入设备树配置：

```bash
sudo tee /tmp/s100_uart2_i2c5.dtso > /dev/null <<'EOF'
/dts-v1/;
/plugin/;

/ {
    fragment@0 {
        target-path = "/soc/uart@394C0000";
        __overlay__ {
            status = "okay";
        };
    };

    fragment@1 {
        target-path = "/soc/i2c@39470000";
        __overlay__ {
            status = "disabled";
        };
    };
};
EOF
```

缺少 dtc 时，先安装 `device-tree-compiler`：

```bash
sudo apt update
sudo apt install -y device-tree-compiler
```

编译文件：

```bash
sudo dtc -q -@ -I dts -O dtb \
  -o /boot/overlays/s100_uart2_i2c5.dtbo \
  /tmp/s100_uart2_i2c5.dtso
```

先备份 `/boot/config.txt`，再用板端编辑器打开。在末尾加入以下一行并保存。

```toml
dtbo_file_path=/overlays/s100_uart2_i2c5.dtbo
```

### 恢复默认设备树

恢复默认设备树即禁用 UART2、启用 I2C5。编辑启动配置：

```bash
sudo nano /boot/config.txt
```

删除本例添加的 `dtbo_file_path=/overlays/s100_uart2_i2c5.dtbo`。按 Ctrl+O 保存、Ctrl+X 退出，断电并将 SW6 的开关拨到 1，重启后恢复默认设备树。

## 硬件连接

断电后将 SW6 的开关拨到 0，短接 TX 和 RX。

### 接口说明

**SW6 拨码说明**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/uart-sw6-switch.png" alt="图片展示了开发板的40Pin接口区域，标注了PCMO、UART2、WIF模组等接口位置。其中，PCMO接口被红色箭头指向，标注“往左拨PCMO接WIF模组，往右拨PCMO接40pin”；UART2接口也用红色箭头标注，提示“往左拨接I2C5，往右拨接UART2 40pin内部切换”。该图片与文档中“40Pin管脚定义”部分相关，直观呈现了40Pin接口的布局及各接口的拨动位置，帮助用户正确连接开发板。" style={{ width: '60%' }} />

**接线图**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/uart-wiring.jpg" alt="这张图片展示了一款嵌入式开发板的接线区域，其右上角设有一排橙色的接线端子排，是UART串口的接线位置，图中用绿色方框标注了接线排上的UART接口对应针脚，结合上下文可知，这是UART2接口，是该开发板用于UART通信的接口部分，与文档中UART接口说明的接线图内容相匹配，该接口包含TX、RX等通信引脚，用于实现串口数据的传输。" style={{ width: '70%' }} />

**接口说明**：

| UART2 接口 | 板端接口号 |
|-|-|
| TX | 8 |
| RX | 10 |

### 40Pin 管脚定义

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/uart-40pin-pinout.png" alt="这张图片是RDK S100 40Pin功能对照表，呈现了该40Pin接口各引脚的功能对应关系，表格内包含引脚复用功能、板端接口号、RDK S100 管脚编号、对应功能及复用标识等内容。该对照表用于明确硬件接口的管脚定义，和文档中提及的UART接口说明、40Pin管脚定义的内容相匹配，为相关硬件开发使用该接口提供管脚功能的参照依据。" style={{ width: '100%' }} />

## 示例应用

运行串口回环示例，按提示选择 `/dev/ttyS2` 和波特率 115200：

```bash
python3 /app/40pin_samples/test_serial.py
```

**回环输出示例**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/uart-loopback-output.jpg" alt="图片展示的是在 Ubuntu 系统下运行串口回环示例的输出结果。首先列出可用的串口设备，接着提示输入需测试的串口设备名及波特率，最终选择 `/dev/ttyS2` 和波特率 115200。程序开始运行后，持续发送“AA55”数据，并在发送后立即接收相同数据，循环进行。该图片与文档中“验证并运行”部分对应，直观呈现了串口回环示例的运行情况。" style={{ width: '100%' }} />

按 Ctrl+C 停止。
