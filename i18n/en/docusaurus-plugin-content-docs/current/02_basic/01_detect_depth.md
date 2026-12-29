---
title: "YOLO26l Detect & Depth"
description: "Run the YOLO26l object detection and relative depth estimation models simultaneously on the RDK S100P."
sidebar_position: 1
---

# YOLO26l Detect & Depth

---

The YOLO26l object detection and relative depth estimation models run simultaneously on the RDK S100P.

| Hardware | Model | Result |
|-|-|-|
| RDK S100P, USB camera | Detect 640 × 640 NV12; Depth Lite 768 × 768 | 30 fps measured with a 30 fps camera |

## Hardware Connection

Connect a compatible USB camera to the development board; the default device is `/dev/video0`.

USB camera

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/yolo26l-usb-camera.jpg" alt="This image shows a black USB camera, which is a hardware component of the YOLO26l Detect&Depth project. According to the documentation, this camera is connected to the RDK S100P board and uses the device path /dev/video0 by default to provide image data for the YOLO26l detection and depth models. In the step of connecting the camera to the board, this camera is the device that needs to be connected." style={{ width: '60%' }} />

## Environment Setup

In the board terminal, run the following commands to install dependencies, create the project folder, download the resource package, and create a virtual environment:

```bash
apt update && apt install -y wget curl python3-venv python3-opencv
mkdir -p /root/rdk_demo "/root/rdk_demo/data/downloads"
cd "/root/rdk_demo/data/downloads"
wget -O s100p_yolo26_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_yolo26_demo.tar.gz &&
tar -xzf s100p_yolo26_demo.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100p_yolo26_demo
mkdir -p "/root/rdk_demo/data/models/yolo26"
python3 -m venv --system-site-packages "/root/rdk_demo/data/envs/basic"
ln -sfnT "/root/rdk_demo/data/envs/basic" .venv
ln -sfnT "/root/rdk_demo/data/models/yolo26" models
bash setup_yolo26.sh
```

## Launch the Case

```bash
cd /root/rdk_demo/s100p_yolo26_demo
bash run_yolo26.sh
```

Access `http://<板卡IP>:8000/` through a browser on the PC.

Press `Ctrl-C` to stop.

To change the camera or port:

```bash
cd /root/rdk_demo/s100p_yolo26_demo
bash run_yolo26.sh --camera /dev/video2 --port 8080
```

## Result Demo

YOLO26 object detection and relative depth display  

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/yolo26l-detect-depth-result.png" alt="This image is the result page of the YOLO26 object detection and relative depth display. The top of the page shows real-time vision metrics: the frame rate is 30.1 fps, 3 objects are detected, and the total elapsed time is 40 ms. On the left side of the screen is the actual scene captured by the camera, in which 2 detected objects are marked with red boxes; on the right side is the corresponding relative depth heatmap, where colors closer to red indicate larger depth values and colors closer to blue indicate smaller depth values, intuitively presenting the relative distance information of different objects. The bottom also shows the elapsed time data for stages such as object detection and depth processing." style={{ width: '100%' }} />

### Performance Reference

**Simultaneous inference of both models**:

| Metric | Average |
| --- | --- |
| Detect (including pre- and post-processing) | 14.0ms |
| Depth (including pre- and post-processing) | 8.3ms |
| Actual frame rate | 30 fps |

## FAQ

- **The camera cannot be opened**: Make sure the device path is correct, and exit any other programs that are using it.
- **`hbm_runtime` is missing**: Use a board image that includes the RDK S100P BPU runtime.
- **No image in the web page**: Check the startup terminal for errors, or run `curl http://127.0.0.1:8000/healthz`; it should return `running` after the first frame.
