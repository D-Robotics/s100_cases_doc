---
title: "GPIO Interface"
description: "GPIO is used to read the level signals of peripherals such as buttons and switches. Connect an active-low button module to the development board, detect the falling edge when the button is pressed, and print a message in the board-side terminal."
sidebar_position: 1
---

# GPIO Interface

GPIO is used to read the level signals of peripherals such as buttons and switches. Connect an active-low button module to the development board, detect the falling edge when the button is pressed, and print a message in the board-side terminal.

## Hardware Connection

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/gpio-button-wiring.jpg" alt="This image shows the physical wiring connections of the GPIO case. At the top of the image is the board device with a cooling fan, and at the bottom is the active-low button module with a yellow button; the two are connected by wires. The wiring meets the requirements of the case: the OUT pin of the button module is connected to board pin 24, VCC to pin 1, and GND to pin 39. This connection is used to detect the falling edge when the button is pressed, so that a message is printed in the board-side terminal." style={{ width: '70%' }} />

### Interface Description

| Button Module Pin | Board Pin Number |
| --- | --- |
| OUT | 24 |
| VCC | 1 |
| GND | 39 |

### 40Pin Pin Definition

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/gpio-40pin-pinout.png" alt="The image is the RDK S100 40Pin function reference table, showing the functions available on the 40Pin interface. The table contains columns such as interface number, function 1, function 2, function 3, interface function 1, interface function 2, interface function 3, function description, RDK S100 pin number, BCM pin, RDK S100 pin number, function description, function 1, function 2, and function 3. Among them, GPIO_PERI16 corresponds to UART2_TX, I2C2_SDA, and I2C2_SCL; GPIO_PERI15 corresponds to UART2_RX, I2C2_SDA, and I2C2_SCL; and GPIO_PERI13 corresponds to PCMCIA_CLK. These interfaces are mentioned in the button module wiring described in the surrounding context." style={{ width: '100%' }} />

## Usage

```bash
mkdir -p /root/rdk_demo/peripherals
cd /root/rdk_demo/peripherals
```

Create `gpio_button.py` on the board:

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

Run:

```bash
cd /root/rdk_demo/peripherals
python3 gpio_button.py
```

## Result Demo

After the button is pressed, the terminal prints “Starting demo now! Press CTRL+C to exit”. Press Ctrl+C to exit.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/gpio-terminal-output.jpg" alt={"The image shows the terminal window running the `gpio_button.py` program under the Ubuntu system. The window displays the program's runtime information, including prompts such as waiting for the button to be pressed and pressing Ctrl+C to exit, as well as “root@ubuntu:"} style={{ width: '60%' }} />
