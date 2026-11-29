---
title: "PWM 接口"
description: "PWM 通过改变脉冲宽度控制外设。在 RDK S100 板端使用 BOARD 32 输出 50 Hz PWM，逐步调整占空比，使舵机往返摆动。"
sidebar_position: 4
---

# PWM 接口

PWM 通过改变脉冲宽度控制外设。RDK S100 板端通过 BOARD 32 输出 50 Hz PWM，逐步调整占空比，使舵机往返摆动。

## 硬件连接

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/pwm-servo-wiring.jpg" alt="图片展示了树莓派与舵机的接线情况。左侧是树莓派，右侧是舵机，两者通过多条线缆连接。黄色线缆连接32号引脚，红色线缆连接1号引脚，棕色线缆连接39号引脚。这些线缆与树莓派的40Pin管脚对应，分别用于PWM信号、VCC电源和GND地。该图与文档中“1.接线”部分对应，直观呈现了接线位置及功能说明，帮助理解舵机与树莓派的连接方式。" style={{ width: '70%' }} />

| 舵机线 | 连接位置 | 功能说明 |
| --- | --- | --- |
| 黄色 | 32 | PWM 信号 |
| 红色 | 1 | VCC 电源 |
| 棕色 | 39 | GND 地 |

### 40Pin 管脚定义

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/pwm-40pin-pinout.png" alt="图片为RDK S100 40Pin功能对照表，展示了RDK S100 40Pin与BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚、RDK S100 板级引脚、BCM引脚、RDK S100 内部引脚、CVM引脚" style={{ width: '100%' }} />

## 使用方法

```bash
mkdir -p /root/rdk_demo/peripherals
cd /root/rdk_demo/peripherals
```

在板端新建 pwm_servo.py，保存以下完整代码：

```python
#!/usr/bin/env python3

import signal
import sys
import time

import Hobot.GPIO as GPIO

output_pin = 32

GPIO.setwarnings(False)


def signal_handler(signal, frame):
    sys.exit(0)


def main():
    GPIO.setmode(GPIO.BOARD)
    pwm = GPIO.PWM(output_pin, 50)

    increment = 0.5
    duty_cycle = 12.5
    pwm.ChangeDutyCycle(duty_cycle)
    pwm.start(duty_cycle)
    print("PWM running. Press CTRL+C to exit.")

    try:
        while True:
            time.sleep(0.25)

            if duty_cycle >= 12.5:
                increment = -increment
            if duty_cycle <= 2.5:
                increment = -increment

            duty_cycle += increment
            print("Duty Cycle: {}".format(duty_cycle))
            pwm.ChangeDutyCycle(duty_cycle)
    finally:
        pwm.stop()
        GPIO.cleanup()


if __name__ == "__main__":
    signal.signal(signal.SIGINT, signal_handler)
    main()
```

```bash
cd /root/rdk_demo/peripherals
python3 pwm_servo.py
```

## 效果展示

终端持续输出占空比，数值在 2.5-12.5 之间往返变化，舵机随之摆动。按 Ctrl+C 停止。

舵机往返摆动演示：

<video controls width="100%" preload="metadata"><source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/pwm-servo-demo.mp4" type="video/mp4" /></video>
