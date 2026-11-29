---
title: "SPI Interface"
description: "SPI connects peripherals such as displays. Drive a 2.0-inch, 240×320 SPI screen through SPI0 on the RDK S100 board, transfer image data to the screen, and display a clock and a bouncing-ball animation."
sidebar_position: 5
---

# SPI Interface

SPI is used to connect peripherals such as displays. The RDK S100 board drives a 2.0-inch, 240×320 SPI screen over SPI0, transfers image data to the screen, and displays a clock and a bouncing-ball animation.

## Hardware Connection

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/spi-display-wiring.jpg" alt={"The image shows the hardware connection of the SPI display. At the top is a microcontroller development board with a heat sink, and at the bottom is the display. The display is connected to the development board through multiple colored cables. The red cable is the power cable, the black cable is the ground cable, and the other cables correspond to the display's signal lines. This image corresponds to the context of the \"Wiring\" section in the document and visually presents the hardware connection between the display and the development board, helping readers understand the hardware connection."} style={{ width: '70%' }} />

| SPI | RDK S100 BOARD Physical Pin |
| --- | --- |
| VCC | 1 |
| GND | 39 |
| MOSI | 19 |
| SCLK | 23 |
| CS | 29 |
| DC | 22 |
| RST | 31 |
| BL | 33 |

### 40Pin Pin Definition

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/spi-40pin-pinout.png" alt={"The image is the RDK S100 40Pin function reference table, listing the RDK S100 40Pin's pin number, pin function, pin function 1, pin function 2, pin function 3, pin function 4, pin function 5, pin function 6, pin function 7, pin function 8, pin function 9, pin function 10, pin function 11, pin function 12, pin function 13, pin function 14, pin function 15, pin function 16, pin function 17, pin function 18, pin function 19, pin function 20, pin function 21, pin function 22, pin function 23, pin function 24, pin function 25, pin function 26, pin function 27, pin function 28, pin function 29, pin function 30, pin function 31, pin function 32, pin function 33, pin function 34, pin function 35, pin function 36, pin function 37, pin function 38, pin function 39, pin function 40. This table is related to the RDK S100 40Pin pin definition described in the context and provides a reference for subsequent wiring and program development."} style={{ width: '100%' }} />

## Usage

Run the following commands to create a project folder and check dependencies:

```bash
mkdir -p /root/rdk_demo/peripherals
cd /root/rdk_demo/peripherals
python3 -c "import spidev, PIL, Hobot.GPIO; print('SPI display dependencies OK')"
```

Install only if prompted that spidev or PIL is missing:

```bash
python3 -m pip install spidev pillow
```

Create spi_display.py on the board and copy the complete source code below:

```python
#!/usr/bin/env python3
"""Drive a 2.0-inch 240x320 SPI LCD from the RDK S100 40Pin header.

Default wiring:
  DIN -> BOARD 19 / SPI0_MOSI
  CLK -> BOARD 23 / SPI0_SCLK
  CS  -> BOARD 29 / software CS
  DC  -> BOARD 22
  RST -> BOARD 31
  BL  -> BOARD 33
"""

from __future__ import annotations

import argparse
import math
import time
from typing import Iterable

import Hobot.GPIO as GPIO
import spidev
from PIL import Image, ImageDraw, ImageFont

RGB565_BLACK = b"\x00\x00"
CS_PIN = 29


class ST7789:
    def __init__(
        self,
        *,
        width: int,
        height: int,
        dc_pin: int,
        rst_pin: int,
        bl_pin: int | None,
        x_offset: int,
        y_offset: int,
        speed_hz: int,
        rotation: int,
        bgr: bool,
    ) -> None:
        self.width = width
        self.height = height
        self.x_offset = x_offset
        self.y_offset = y_offset
        self.dc_pin = dc_pin
        self.rst_pin = rst_pin
        self.bl_pin = bl_pin
        self.rotation = rotation % 360
        self.bgr = bgr

        GPIO.setwarnings(False)
        GPIO.setmode(GPIO.BOARD)
        GPIO.setup(self.dc_pin, GPIO.OUT, initial=GPIO.LOW)
        GPIO.setup(self.rst_pin, GPIO.OUT, initial=GPIO.HIGH)
        GPIO.setup(CS_PIN, GPIO.OUT, initial=GPIO.HIGH)
        if self.bl_pin is not None:
            GPIO.setup(self.bl_pin, GPIO.OUT, initial=GPIO.HIGH)

        self.spi = spidev.SpiDev()
        self.spi.open(0, 0)
        # 本屏使用 Mode 3；其他屏白屏或花屏时，可根据实物尝试 Mode 0。
        self.spi.mode = 3
        self.spi.bits_per_word = 8
        self.spi.max_speed_hz = speed_hz

    def close(self) -> None:
        GPIO.output(CS_PIN, GPIO.HIGH)
        self.spi.close()

    def transfer(self, data: Iterable[int] | bytes) -> None:
        GPIO.output(CS_PIN, GPIO.LOW)
        try:
            self.spi.xfer2(list(data))
        finally:
            GPIO.output(CS_PIN, GPIO.HIGH)

    def write_data(self, data: Iterable[int] | bytes) -> None:
        payload = bytes(data)
        row_bytes = self.width * 2
        for start in range(0, len(payload), row_bytes):
            self.transfer(payload[start : start + row_bytes])

    def hard_reset(self) -> None:
        GPIO.output(self.rst_pin, GPIO.HIGH)
        time.sleep(0.02)
        GPIO.output(self.rst_pin, GPIO.LOW)
        time.sleep(0.05)
        GPIO.output(self.rst_pin, GPIO.HIGH)
        time.sleep(0.12)

    def command(
        self,
        cmd: int,
        data: Iterable[int] | bytes = b"",
        delay: float = 0,
    ) -> None:
        GPIO.output(self.dc_pin, GPIO.LOW)
        self.transfer([cmd & 0xFF])
        if data:
            GPIO.output(self.dc_pin, GPIO.HIGH)
            self.write_data(data)
        if delay:
            time.sleep(delay)

    def init(self) -> None:
        self.hard_reset()
        self.command(0x36, [self._madctl()])
        self.command(0x3A, [0x05])
        # 本屏需开启颜色反相；若实物显示反相，改为 0x20。
        self.command(0x21)
        self.command(0x2A, [0x00, 0x00, 0x01, 0x3F])
        self.command(0x2B, [0x00, 0x00, 0x00, 0xEF])
        self.command(0xB2, [0x0C, 0x0C, 0x00, 0x33, 0x33])
        self.command(0xB7, [0x35])
        self.command(0xBB, [0x1F])
        self.command(0xC0, [0x2C])
        self.command(0xC2, [0x01])
        self.command(0xC3, [0x12])
        self.command(0xC4, [0x20])
        self.command(0xC6, [0x0F])
        self.command(0xD0, [0xA4, 0xA1])
        self.command(
            0xE0,
            [0xD0, 0x08, 0x11, 0x08, 0x0C, 0x15, 0x39,
             0x33, 0x50, 0x36, 0x13, 0x14, 0x29, 0x2D],
        )
        self.command(
            0xE1,
            [0xD0, 0x08, 0x10, 0x08, 0x06, 0x06, 0x39,
             0x44, 0x51, 0x0B, 0x16, 0x14, 0x2F, 0x31],
        )
        self.command(0x11, delay=0.12)
        self.command(0x29, delay=0.02)
        self.clear()

    def _madctl(self) -> int:
        value = 0x08 if self.bgr else 0x00
        if self.rotation == 0:
            value |= 0x00
        elif self.rotation == 90:
            value |= 0x60
        elif self.rotation == 180:
            value |= 0xC0
        elif self.rotation == 270:
            value |= 0xA0
        else:
            raise ValueError("rotation must be one of 0, 90, 180, 270")
        return value

    def set_window(self, x0: int, y0: int, x1: int, y1: int) -> None:
        x0 += self.x_offset
        x1 += self.x_offset
        y0 += self.y_offset
        y1 += self.y_offset
        self.command(
            0x2A,
            [(x0 >> 8) & 0xFF, x0 & 0xFF,
             (x1 >> 8) & 0xFF, x1 & 0xFF],
        )
        self.command(
            0x2B,
            [(y0 >> 8) & 0xFF, y0 & 0xFF,
             (y1 >> 8) & 0xFF, y1 & 0xFF],
        )
        self.command(0x2C)

    def clear(self, color: bytes = RGB565_BLACK) -> None:
        self.set_window(0, 0, self.width - 1, self.height - 1)
        GPIO.output(self.dc_pin, GPIO.HIGH)
        frame = color * self.width * self.height
        self.write_data(frame)

    def show(self, image: Image.Image) -> None:
        if image.size != (self.width, self.height):
            image = image.resize(
                (self.width, self.height),
                Image.Resampling.LANCZOS,
            )
        payload = rgb888_to_rgb565(image.convert("RGB"))
        self.set_window(0, 0, self.width - 1, self.height - 1)
        GPIO.output(self.dc_pin, GPIO.HIGH)
        self.write_data(payload)


def rgb888_to_rgb565(image: Image.Image) -> bytes:
    output = bytearray(image.width * image.height * 2)
    index = 0
    for red, green, blue in image.getdata():
        value = ((red & 0xF8) << 8) | ((green & 0xFC) << 3) | (blue >> 3)
        output[index] = (value >> 8) & 0xFF
        output[index + 1] = value & 0xFF
        index += 2
    return bytes(output)


def load_image(path: str, width: int, height: int) -> Image.Image:
    image = Image.open(path).convert("RGB")
    return image.resize((width, height), Image.Resampling.LANCZOS)


def load_font(size: int) -> ImageFont.ImageFont:
    for path in (
        "/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf",
        "/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf",
    ):
        try:
            return ImageFont.truetype(path, size)
        except OSError:
            pass
    return ImageFont.load_default()



def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(
        description="RDK S100 ST7789 bouncing-ball animation"
    )
    parser.add_argument("--fps", type=float, default=30.0)
    parser.add_argument("--width", type=int, default=240)
    parser.add_argument("--height", type=int, default=320)
    parser.add_argument("--dc", type=int, default=22)
    parser.add_argument("--rst", type=int, default=31)
    parser.add_argument("--bl", type=int, default=33)
    parser.add_argument("--no-bl", action="store_true")
    parser.add_argument("--x-offset", type=int, default=0)
    parser.add_argument("--y-offset", type=int, default=0)
    parser.add_argument("--speed", type=int, default=12_000_000)
    parser.add_argument(
        "--rotation",
        type=int,
        default=0,
        choices=(0, 90, 180, 270),
    )
    parser.add_argument("--bgr", action="store_true")
    parser.add_argument("--image", type=str, default=None)
    return parser.parse_args()


def make_frame(
    width: int,
    height: int,
    *,
    ball_x: float,
    ball_y: float,
    ball_r: int,
    hue: float,
    frame_index: int,
) -> Image.Image:
    image = Image.new("RGB", (width, height), (12, 16, 24))
    draw = ImageDraw.Draw(image)

    for y in range(height):
        ratio = y / max(1, height - 1)
        shade = int(18 + 20 * ratio)
        draw.line(
            [(0, y), (width - 1, y)],
            fill=(shade, shade + 4, shade + 10),
        )

    ground_y = height - 36
    draw.rectangle(
        (0, ground_y, width - 1, height - 1),
        fill=(28, 32, 40),
    )
    draw.line(
        (0, ground_y, width - 1, ground_y),
        fill=(70, 78, 92),
        width=1,
    )

    title_font = load_font(22)
    small_font = load_font(14)
    pulse = 0.5 + 0.5 * math.sin(frame_index * 0.12)
    title_color = (
        int(80 + 120 * pulse),
        int(180 + 60 * pulse),
        255,
    )
    draw.text((14, 12), "RDK S100 LCD", font=title_font, fill=title_color)
    draw.text(
        (14, 40),
        "SPI Animation Demo",
        font=small_font,
        fill=(150, 170, 200),
    )
    draw.text(
        (14, height - 22),
        time.strftime("%H:%M:%S"),
        font=small_font,
        fill=(120, 140, 170),
    )

    red = int(127 + 127 * math.sin(hue))
    green = int(127 + 127 * math.sin(hue + 2.1))
    blue = int(127 + 127 * math.sin(hue + 4.2))
    shadow_width = int(ball_r * 1.6)
    shadow_height = max(6, ball_r // 3)
    shadow_x = int(ball_x - shadow_width / 2)
    shadow_y = ground_y - shadow_height // 2
    draw.ellipse(
        (
            shadow_x,
            shadow_y,
            shadow_x + shadow_width,
            shadow_y + shadow_height,
        ),
        fill=(10, 12, 16),
    )

    x0 = int(ball_x - ball_r)
    y0 = int(ball_y - ball_r)
    x1 = int(ball_x + ball_r)
    y1 = int(ball_y + ball_r)
    draw.ellipse(
        (x0, y0, x1, y1),
        fill=(red, green, blue),
        outline=(255, 255, 255),
        width=2,
    )
    return image


def main() -> int:
    args = parse_args()
    lcd = ST7789(
        width=args.width,
        height=args.height,
        dc_pin=args.dc,
        rst_pin=args.rst,
        bl_pin=None if args.no_bl else args.bl,
        x_offset=args.x_offset,
        y_offset=args.y_offset,
        speed_hz=args.speed,
        rotation=args.rotation,
        bgr=args.bgr,
    )

    margin = 24
    ball_radius = 18
    x = float(args.width // 2)
    y = float(margin + ball_radius)
    velocity_x = 2.6
    velocity_y = 0.0
    gravity = 0.35
    ground = args.height - 36 - ball_radius
    delay = 1.0 / max(1.0, args.fps)
    frame_index = 0

    try:
        lcd.init()
        print("Animation running. Press Ctrl+C to stop.")

        # ==== 颜色自检（默认注释，仅在排查色差问题时取消注释）====
        # 依次显示红、绿、蓝三种纯色，用于判断各颜色通道是否正常。
        # for color in ((255, 0, 0), (0, 255, 0), (0, 0, 255)):
        #     solid = Image.new("RGB", (args.width, args.height), color)
        #     lcd.show(solid)
        #     time.sleep(2)
        # ====================================================

        if args.image is None:
            while True:
                start_time = time.time()
                velocity_y += gravity
                x += velocity_x
                y += velocity_y

                if x - ball_radius < margin:
                    x = margin + ball_radius
                    velocity_x = abs(velocity_x)
                elif x + ball_radius > args.width - margin:
                    x = args.width - margin - ball_radius
                    velocity_x = -abs(velocity_x)

                if y + ball_radius >= ground:
                    y = ground
                    velocity_y = -abs(velocity_y) * 0.82
                    if abs(velocity_y) < 1.2:
                        velocity_y = -6.0

                frame = make_frame(
                    args.width,
                    args.height,
                    ball_x=x,
                    ball_y=y,
                    ball_r=ball_radius,
                    hue=frame_index * 0.08,
                    frame_index=frame_index,
                )
                lcd.show(frame)
                frame_index += 1

                elapsed = time.time() - start_time
                if delay > elapsed:
                    time.sleep(delay - elapsed)
        else:
            lcd.show(load_image(args.image, args.width, args.height))
            time.sleep(5)
    except KeyboardInterrupt:
        print("Stopped.")
    finally:
        lcd.close()
        GPIO.cleanup()
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

## Result Demo

```bash
cd /root/rdk_demo/peripherals
python3 spi_display.py
```

The screen displays the current time and a moving ball. Press Ctrl+C to stop.

Animation demo:

<video controls width="100%" preload="metadata"><source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/spi-display-demo.mp4" type="video/mp4" /></video>

To display an image, place example.jpg in the script directory first, then run:

```bash
cd /root/rdk_demo/peripherals
python3 spi_display.py --image example.jpg
```

The image is scaled to 240×320 and displayed for about 5 seconds. You can use --speed to adjust the SPI frequency.

## Result Check

To troubleshoot SPI communication, short BOARD 19 and BOARD 21 first, then run:

```bash
python3 /app/40pin_samples/test_spi.py
```

Select bus 0 and CS 0 as prompted; it should continuously output 0x55 0xAA. Press Ctrl+C to exit after the test.

Example SPI bus loopback output.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/spi-loopback-output.jpg" alt={"This is an example test run of SPI bus loopback output, shown in a Linux terminal interface. The user executed the specified python3 script command, and the terminal listed the available SPI controllers, prompting the user to enter the SPI bus number and chip select number. After the user entered the corresponding values, the demo stage started and the user was prompted to press Ctrl+C to exit. The interface then continuously output the hexadecimal values \"0x55 0xAA\". This output matches the expected result of the SPI loopback test in the bus and color check section, verifying that SPI communication is working."} style={{ width: '60%' }} />

To check colors, uncomment the three-primary-color self-test block after lcd.init() in the source code; the program displays red, green, and blue for 2 seconds each in sequence, then enters the animation. No modification is needed when the display is normal.
