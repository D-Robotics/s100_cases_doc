---
title: "UART Interface"
description: "UART is used for serial communication between devices. Short the TX and RX pins of UART2, run a loopback example, and send and receive data in the terminal to learn the basic serial transmission and reception flow."
sidebar_position: 3
---

# UART Interface

UART is used for serial communication between devices. Short the TX and RX of UART2, run a loopback example, and send and receive data in the terminal to learn the basic process of serial transmission and reception.

## Environment Setup

The RDK S100 enables I2C5 and disables UART2 by default. To use UART2, configure a device tree overlay to enable UART2 and disable I2C5. Write the device tree configuration:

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

If dtc is missing, install `device-tree-compiler` first:

```bash
sudo apt update
sudo apt install -y device-tree-compiler
```

Compile the file:

```bash
sudo dtc -q -@ -I dts -O dtb \
  -o /boot/overlays/s100_uart2_i2c5.dtbo \
  /tmp/s100_uart2_i2c5.dtso
```

Back up `/boot/config.txt` first, then open it with an editor on the board. Add the following line at the end and save it.

```toml
dtbo_file_path=/overlays/s100_uart2_i2c5.dtbo
```

### Restore the Default Device Tree

To restore the default device tree, disable UART2 and enable I2C5. Edit the boot configuration:

```bash
sudo nano /boot/config.txt
```

Delete the `dtbo_file_path=/overlays/s100_uart2_i2c5.dtbo` line added in this example. Press Ctrl+O to save and Ctrl+X to exit, power off, set the SW6 switch to 1, and restart to restore the default device tree.

## Hardware Connection

After powering off, set the SW6 switch to 0 and short TX and RX.

### Interface Description

**SW6 switch description**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/uart-sw6-switch.png" alt="The image shows the 40Pin interface area of the development board, with the locations of interfaces such as PCMO, UART2, and the WIF module marked. The PCMO interface is pointed to by a red arrow labeled “move left to connect PCMO to the WIF module, move right to connect PCMO to the 40pin”; the UART2 interface is also marked with a red arrow, with the note “move left to connect to I2C5, move right to connect to UART2 with internal 40pin switching”. This image is related to the 40Pin Pin Definition section of the document, visually presenting the layout of the 40Pin interface and the switch positions of each interface, helping users connect the development board correctly." style={{ width: '60%' }} />

**Wiring diagram**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/uart-wiring.jpg" alt="This image shows the wiring area of an embedded development board. In its upper right corner there is a row of orange terminal blocks, which is the wiring location of the UART serial port. A green box in the image marks the pins on the terminal block corresponding to the UART interface. From the context, this is the UART2 interface, the part of the development board used for UART communication. It matches the content of the wiring diagram in the UART interface description of the document. This interface includes communication pins such as TX and RX, used to realize serial data transmission." style={{ width: '70%' }} />

**Interface description**:

| UART2 Pin | Board Pin Number |
|-|-|
| TX | 8 |
| RX | 10 |

### 40Pin Pin Definition

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/uart-40pin-pinout.png" alt="This image is the RDK S100 40Pin function reference table, presenting the function mapping of each pin of the 40Pin interface. The table contains contents such as pin multiplexed functions, board pin numbers, RDK S100 pin numbers, corresponding functions, and multiplexing identifiers. This reference table is used to clarify the pin definitions of the hardware interface and matches the UART interface description and the 40Pin Pin Definition mentioned in the document, providing a pin function reference for related hardware development that uses this interface." style={{ width: '100%' }} />

## Example Application

Run the serial loopback example, and select `/dev/ttyS2` and the baud rate 115200 as prompted:

```bash
python3 /app/40pin_samples/test_serial.py
```

**Loopback output example**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/uart-loopback-output.jpg" alt="The image shows the output of running the serial loopback example under the Ubuntu system. It first lists the available serial devices, then prompts for the name of the serial device to be tested and the baud rate, and finally selects `/dev/ttyS2` and the baud rate 115200. After the program starts running, it continuously sends “AA55” data and immediately receives the same data after sending, in a loop. This image corresponds to the “Verify and Run” section of the document, visually presenting how the serial loopback example runs." style={{ width: '100%' }} />

Press Ctrl+C to stop.
