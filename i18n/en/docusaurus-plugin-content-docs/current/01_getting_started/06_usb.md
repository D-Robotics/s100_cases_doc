---
title: "USB Interface"
description: "A USB camera provides image input for vision applications. Run the preset camera program on the RDK S100 board to capture and save images, covering the basic workflow from device connection to image acquisition."
sidebar_position: 6
---

# USB Interface

A USB camera provides image input for vision applications. Run the preset camera program on the RDK S100 board to capture and save images, completing the basic process from device connection to image acquisition.

## Hardware Connection

| Device | Connection Method |
|-|-|
| USB Camera | USB  |

## Usage

Go to the preset example directory and run the program:

```bash
cd /app/pydev_demo/09_usb_camera_sample
python3 usb_camera_snap.py
```

## Result Demo

USB camera preview.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/usb-camera-preview.jpg" alt={"The image shows a USB camera preview. The frame shows an indoor environment with items such as an office desk, chair, and monitor, as well as a water cup, documents, and other items on the desk. In the lower-right corner of the frame there is code information showing data such as coordinates and color values. In the lower-left corner there is a terminal window showing the command used to run the USB camera program and part of the code. This image corresponds to the \"Check the Results\" section of the document, visually presenting the preview effect after the USB camera captures and saves an image."} style={{ width: '100%' }} />
