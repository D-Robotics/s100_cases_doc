---
title: "CAN Interface"
description: "CAN is commonly used for control and status feedback of devices such as motors. Read the speed and temperature of a GM6020 over CAN5 in the RDK S100 MCU domain, then run the motor at 30 rpm for 5 seconds before stopping it."
sidebar_position: 7
---

# CAN Interface

CAN is commonly used for control and status feedback of devices such as motors. CAN5 in the RDK S100 MCU domain reads the speed and temperature of a GM6020, then runs the motor at 30 rpm for 5 seconds before stopping it.

## Hardware Connection

Power off the board and the motor, connect the RDK S100 and the MCU expansion board with an FPC cable according to the [official expansion board instructions](https://developer.d-robotics.cc/rdk_s_doc/Quick_start/hardware_introduction/rdk_s100/rdk_s100_mcu_port_expansion_board), then connect CAN5 and the motor.

**FPC connection between the RDK S100 main board and the MCU expansion board**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/can-gm6020-fpc-connection.jpg" alt={"The image shows the FPC connection between the RDK S100 main board and the GM6020 expansion board. The RDK S100 main board is at the bottom, has a heat sink, and has multiple interfaces on its right side. The GM6020 expansion board is at the top and has a green connector and a black label; the label reads \"GM6020 1200 MHz 800MHz FPC\". The connection point is secured by a black fixing strap. This image is related to the \"Wiring\" section of the document, visually presenting the connection status between the RDK S100 main board and the expansion board and helping readers understand the wiring operation."} style={{ width: '70%' }} />

| Expansion Board | GM6020 |
| --- | --- |
| CAN_L | Black wire |
| CAN_H | Red wire |

Fit a jumper cap on CAN5 to connect the 120Ω terminal resistor.

**Overall wiring diagram**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/can-motor-wiring.jpg" alt={"The image shows a D-ROBOTICS development board and related components. On the left is a development board with a transparent protective cover, featuring a fan, USB ports, and other components. On the right is a motor marked \"ZERO AXIS\", connected to multiple cables including blue and black cables. Toward the upper middle is a black circular device connected to red, white, and black cables. This image is related to the content on starting MCU1 in the document and may be intended to illustrate how the development board and motor are connected, providing a hardware environment reference for subsequent operations."} style={{ width: '70%' }} />

## Usage

Use the MCU domain to control the G6020 motor. For the MCU environment and firmware instructions, see [MCU Quick Start](https://developer.d-robotics.cc/rdk_s_doc/Advanced_development/mcu_development/basic_information); for CAN interface configuration, see [CAN User Guide](https://developer.d-robotics.cc/rdk_s_doc/Advanced_development/mcu_development/mcu_can).

**Board configuration**:

| Board System | V4.0.5 |
|-|-|
| Motor ID | 1 |
| Communication Rate | 1 Mbps |

Run the following commands to download and extract the firmware for V4.0.5:

```bash
cd /tmp
wget -O mcu1-product.zip 'https://archive.d-robotics.cc/downloads/os_images/rdk_s100/RDKS100-V4.0.5_20260507/RDK_MCU_SDK/board_support_package/firmwares/mcu1-product.zip'
unzip -q -o mcu1-product.zip -d mcu1-product
```

Run the following commands to install the firmware:

```bash
install -m 0644 /tmp/mcu1-product/debug/S100_MCU_SIP_V2.0/S100_MCU_DEBUG.elf /lib/firmware/S100_MCU_DEBUG.elf
sync
```

Start the MCU1 firmware through `remoteproc_mcu0`:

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

Confirm that the firmware name is S100_MCU_DEBUG.elf, state is running, and alive is alive, then continue.

## Program Deployment

```bash
mkdir -p /root/rdk_demo /root/rdk_demo/data/downloads
cd /root/rdk_demo/data/downloads
wget -O s100_gm6020_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100_gm6020_demo.tar.gz &&
tar -xzf s100_gm6020_demo.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100_gm6020_speed
make clean all test
```

For the remaining steps, always run from the s100_gm6020_speed directory; CANHAL needs to read the config in it.

## Result Demo

First, read the feedback only:

```bash
cd /root/rdk_demo/s100_gm6020_speed
./gm6020_demo monitor --id 1 --channel 5 --seconds 3
```

The run result is shown below:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/can-gm6020-feedback-log.png" alt={"This is a screenshot of the feedback log while the GM6020 device is running. It shows the debug information output by the terminal command line, including the device's runtime configuration parameters, channel registration status, and real-time monitoring data such as the speed and temperature of multiple encoders. At the beginning of the screenshot, the user executes a command to enter the corresponding directory; afterward, logs showing the IPCF plugin loading and successful channel registration are output; finally, the ID, speed, and temperature information of each encoder module is presented in a list. This content corresponds to the \"Read Feedback and Run\" operation in the document and is the device feedback data from the GM6020 running after the speed was set to 30 rpm for 5 seconds."} style={{ width: '100%' }} />

Set the speed to 30 rpm and run for 5 seconds. Run the following commands:

```bash
cd /root/rdk_demo/s100_gm6020_speed
./gm6020_demo speed --id 1 --rpm 30 --seconds 5
./gm6020_demo monitor --id 1 --channel 5 --seconds 3
```

GM6020 operation demo.

<video controls width="40%" preload="metadata"><source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/can-gm6020-demo.mp4" type="video/mp4" /></video>

## FAQ

- No feedback: check the 24 V power supply, ID=1, CAN_H/CAN_L, common ground, and terminal resistor, then confirm that MCU1 is running / alive.
- Configuration not found: go to /root/rdk_demo/s100_gm6020_speed.
