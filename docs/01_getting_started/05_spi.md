---
title: "SPI 接口"
description: "SPI 用于连接显示屏等外设。在 RDK S100 板端通过 SPI0 驱动 2.0 英寸、240×320 的 SPI 屏幕，将图像数据传送到屏幕，显示时钟与小球动画。"
sidebar_position: 5
---

# SPI 接口

SPI 用于连接显示屏等外设。RDK S100 板端通过 SPI0 驱动 2.0 英寸、240×320 的 SPI 屏幕，将图像数据传送到屏幕，显示时钟与小球动画。

## 硬件连接

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/spi-display-wiring.jpg" alt="图片展示了SPI显示屏的硬件连接情况。上方是带有散热片的单片机开发板，下方是显示屏。显示屏通过多根彩色线缆与开发板相连，其中红色线为电源线，黑色线为地线，其他线缆分别对应显示屏的信号线。该图与文档中“接线”部分上下文对应，直观呈现了显示屏与开发板的硬件连接方式，帮助读者理解硬件连接情况。" style={{ width: '70%' }} />

| SPI | RDK S100 BOARD 物理引脚 |
| --- | --- |
| VCC | 1 |
| GND | 39 |
| MOSI | 19 |
| SCLK | 23 |
| CS | 29 |
| DC | 22 |
| RST | 31 |
| BL | 33 |

### 40Pin 管脚定义

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/spi-40pin-pinout.png" alt="图片为RDK S100 40Pin功能对照表，列出了RDK S100 40Pin的引脚编号、引脚功能、引脚功能1、引脚功能2、引脚功能3、引脚功能4、引脚功能5、引脚功能6、引脚功能7、引脚功能8、引脚功能9、引脚功能10、引脚功能11、引脚功能12、引脚功能13、引脚功能14、引脚功能15、引脚功能16、引脚功能17、引脚功能18、引脚功能19、引脚功能20、引脚功能21、引脚功能22、引脚功能23、引脚功能24、引脚功能25、引脚功能26、引脚功能27、引脚功能28、引脚功能29、引脚功能30、引脚功能31、引脚功能32、引脚功能33、引脚功能34、引脚功能35、引脚功能36、引脚功能37、引脚功能38、引脚功能39、引脚功能40。该表与上下文介绍的RDK S100 40Pin管脚定义相关，为后续接线和程序开发提供参考。" style={{ width: '100%' }} />

## 使用方法

执行以下命令，创建项目文件夹并检查依赖：

```bash
mkdir -p /root/rdk_demo/peripherals
cd /root/rdk_demo/peripherals
python3 -c "import spidev, PIL, Hobot.GPIO; print('SPI display dependencies OK')"
```

仅当提示缺少 spidev 或 PIL 时安装：

```bash
python3 -m pip install spidev pillow
```

在板端新建 spi_display.py，复制以下完整源码：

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

## 效果展示

```bash
cd /root/rdk_demo/peripherals
python3 spi_display.py
```

屏幕显示当前时间和运动的小球。按 Ctrl+C 停止。

动画演示：

<video controls width="100%" preload="metadata"><source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/spi-display-demo.mp4" type="video/mp4" /></video>

显示图片时，先将 example.jpg 放到脚本目录，再执行：

```bash
cd /root/rdk_demo/peripherals
python3 spi_display.py --image example.jpg
```

图片会缩放到 240×320，显示约 5 秒。可用 --speed 调整 SPI 频率。

## 效果检查

排查 SPI 通信时，先短接 BOARD 19 与 BOARD 21，再执行：

```bash
python3 /app/40pin_samples/test_spi.py
```

按提示选择 bus 0、CS 0，应持续输出 0x55 0xAA。测试后 Ctrl+C 退出。

SPI 总线回环输出示例。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/spi-loopback-output.jpg" alt="这是SPI总线回环输出的测试运行示例，显示在Linux终端界面中。用户执行了指定的python3脚本命令，终端先后列出了可用的SPI控制器，提示用户输入SPI总线编号与片选编号，在用户按下对应数值后，进入演示阶段，提示用户可按Ctrl+C退出。后续界面持续输出十六进制数值“0x55 0xAA”，该输出内容符合总线与颜色检查环节中SPI回环测试的预期结果，验证了SPI通信的有效性。" style={{ width: '60%' }} />

检查颜色时，取消源码中 lcd.init() 后三原色自检段的注释；程序会依次显示红、绿、蓝各 2 秒，再进入动画。正常显示时无需修改。
