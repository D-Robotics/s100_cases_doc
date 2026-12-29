---
title: "GPIO 接口"
description: "GPIO 用于读取按钮、开关等外设的电平信号。将低电平有效的按钮模块接入开发板，检测按钮按下时的下降沿，并在板端终端输出提示信息。"
sidebar_position: 1
---

# GPIO 接口

GPIO 用于读取按钮、开关等外设的电平信号。将低电平有效的按钮模块接入开发板，检测按钮按下时的下降沿，并在板端终端输出提示信息。

## 硬件连接

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/gpio-button-wiring.jpg" alt="这张图展示了GPIO案例的接线实物连接，图中上方是带有散热风扇的板端设备，下方是黄色按钮的低电平有效按钮模块，二者通过导线连接。接线符合案例的要求，按钮模块的OUT引脚接入板端24号接口，VCC接入1号接口，GND接入39号接口，该连接用于检测按钮按下的下降沿，以便在板端终端输出提示信息。" style={{ width: '70%' }} />

### 接口说明

| 按钮模块接口 | 板端接口号 |
| --- | --- |
| OUT | 24 |
| VCC | 1 |
| GND | 39 |

### 40Pin 管脚定义

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/gpio-40pin-pinout.png" alt="图片为RDK S100 40Pin功能对照表，展示了40Pin接口的使用功能。表中包含接口编号、使用功能1、使用功能2、使用功能3、接口功能1、接口功能2、接口功能3、功能说明、RDK S100 管脚号、BCM管脚、RDK S100 管脚编号、功能说明、使用功能1、使用功能2、使用功能3等列。其中，GPIO_PERI16对应UART2_TX、I2C2_SDA、I2C2_SCL，GPIO_PERI15对应UART2_RX、I2C2_SDA、I2C2_SCL，GPIO_PERI13对应PCMCIA_CLK，这些接口在上下文的按钮模块接线中被提及。" style={{ width: '100%' }} />

## 使用方法

```bash
mkdir -p /root/rdk_demo/peripherals
cd /root/rdk_demo/peripherals
```

在板端创建 `gpio_button.py`：

```python
import Hobot.GPIO as GPIO

BUTTON_PIN = 24

GPIO.setwarnings(False)
GPIO.setmode(GPIO.BOARD)
GPIO.setup(BUTTON_PIN, GPIO.IN)

print("Waiting for button on BOARD 24, press Ctrl+C to stop")

try:
    while True:
        channel = GPIO.wait_for_edge(
            BUTTON_PIN,
            GPIO.FALLING,
            timeout=1000,
        )
        if channel is not None:
            print("Starting demo now! Press CTRL+C to exit")
except KeyboardInterrupt:
    pass
finally:
    GPIO.cleanup()
```

运行：

```bash
cd /root/rdk_demo/peripherals
python3 gpio_button.py
```

## 效果展示

按下按钮后，终端打印 “Starting demo now! Press CTRL+C to exit”；按 Ctrl+C 退出。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/gpio-terminal-output.jpg" alt="图片展示了在 Ubuntu 系统下运行 `gpio_button.py` 程序的终端界面。界面中显示了程序运行信息，包括等待按钮按下、按 Ctrl+C 退出等提示，以及“root@ubuntu:" style={{ width: '60%' }} />
