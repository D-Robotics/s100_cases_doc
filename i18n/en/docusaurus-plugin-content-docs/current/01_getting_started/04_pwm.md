---
title: "PWM Interface"
description: "PWM controls peripherals by changing the pulse width. Output a 50 Hz PWM signal on BOARD 32 of the RDK S100 board and gradually adjust the duty cycle to make the servo swing back and forth."
sidebar_position: 4
---

# PWM Interface

PWM controls peripherals by changing the pulse width. The RDK S100 board outputs a 50 Hz PWM on BOARD 32, gradually adjusting the duty cycle so that the servo swings back and forth.

## Hardware Connection

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/pwm-servo-wiring.jpg" alt="The image shows the wiring between the Raspberry Pi and the servo. The Raspberry Pi is on the left and the servo is on the right, and the two are connected by several cables. The yellow cable is connected to pin 32, the red cable is connected to pin 1, and the brown cable is connected to pin 39. These cables correspond to the 40Pin pins of the Raspberry Pi and are used for the PWM signal, VCC power, and GND ground respectively. This image corresponds to the “1. Wiring” section of the document, visually presenting the wiring positions and function descriptions and helping readers understand how the servo is connected to the Raspberry Pi." style={{ width: '70%' }} />

| Servo Wire | Connection Position | Function Description |
| --- | --- | --- |
| Yellow | 32 | PWM signal |
| Red | 1 | VCC power |
| Brown | 39 | GND ground |

### 40Pin Pin Definition

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/pwm-40pin-pinout.png" alt="The image is the RDK S100 40Pin function reference table, showing the RDK S100 40Pin with BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins, RDK S100 board-level pins, BCM pins, RDK S100 internal pins, CVM pins" style={{ width: '100%' }} />

## Usage

```bash
mkdir -p /root/rdk_demo/peripherals
cd /root/rdk_demo/peripherals
```

Create pwm_servo.py on the board and save the complete code below:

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

## Result Demo

The terminal continuously outputs the duty cycle, and the value oscillates between 2.5 and 12.5, with the servo swinging accordingly. Press Ctrl+C to stop.

Servo back-and-forth swing demo:

<video controls width="100%" preload="metadata"><source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/pwm-servo-demo.mp4" type="video/mp4" /></video>
