---
title: "Gemma4-E2B VLM"
description: "Run the Gemma4-E2B image-text Q&A model on the RDK S100P. Upload an image or read the board-side USB camera feed, enter a question, and view the streaming answer in a PC browser."
sidebar_position: 1
---

# Gemma4-E2B VLM

The Gemma4-E2B image-text Q&A model runs on the RDK S100P. After uploading an image or reading the USB camera feed on the board, enter a question to view the streaming answer in a PC browser.

## Environment Setup

Before the first run, set the ION configuration to `bpu_first` to allocate more memory to the BPU:

```bash
sudo /usr/hobot/bin/hb_switch_ion.sh bpu_first
```

After the configuration succeeds, restart the board.

- For the initial setup, at least 12 GiB of available storage is recommended, and before the model is loaded, the general available memory should be no less than 7 GiB.
- Image Q&A requires no camera; real-time video mode requires a USB camera.

## Resource Download

Run the following commands to create the project directory and obtain the resource package and model files:

```bash
mkdir -p /root/rdk_demo "/root/rdk_demo/data/downloads"
cd "/root/rdk_demo/data/downloads"
wget -O s100p_gemma4_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_gemma4_demo.tar.gz &&
tar -xzf s100p_gemma4_demo.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100p_gemma4_demo
bash setup.sh
```

The model files total about 6.7 GB, and the first download takes a long time, so keep the network stable. The resource package contains S100P precompiled programs and source code. The setup script checks dependencies and prepares the model; the default model directory is /root/rdk_demo/data/models/gemma4_e2b.

## Launch the Case

```bash
cd /root/rdk_demo/s100p_gemma4_demo
bash run.sh
```

Open the following address in a PC browser:

```text
http://<板卡IP>:8001/
```

1. Add a JPEG/PNG, or view the live video stream.
2. Enter a question.
3. Choose an answer limit of 64, 128, 256, 512, or 1024 tokens; the default is 512.

## Result Demo

**Image-text Q&A effect**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/gemma4-vlm-web-chat.jpg" alt={"The image shows the effect of Gemma4-E2B VLM performing image-text Q&A in a PC browser. On the left is the input interface, showing an image of computer monitor settings, with settings options such as alert device, background and color, and mode displayed on the monitor. On the right is the output interface, presenting a description of the image content, including information such as the size of the monitor, the location of the alert device, and the background and color settings. This image corresponds to the \"Check the Results\" section of the document and visually presents the actual effect of the image-text Q&A feature."} style={{ width: '100%' }} />

After the trial, run `bash stop.sh` in the case directory to stop the service.

### Performance Reference

| Metric | Mean |
| --- | --- |
| TTFT | 1381.91 ms |
| TPS | 7.12 |

**BPU resource usage**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/gemma4-vlm-bpu-usage.png" alt="This chart shows the BPU resource usage of Gemma4-E2B VLM at runtime; the horizontal axis is time (unit: seconds) and the vertical axis is the BPU usage percentage (unit: %). The blue line in the chart shows that, as time passes, BPU usage fluctuates sharply and periodically, with each fluctuation peaking close to 100%, corresponding to the high-resource-consumption phase when the service processes tasks at runtime; after each fluctuation, BPU usage quickly falls back to a low level, consistent with the resource changes of the service starting and executing tasks, and it is an intuitive visualization of the bpu resource usage in the performance reference." style={{ width: '100%' }} />

## FAQ

- Page cannot be opened: on the board, run `curl -fsS http://127.0.0.1:8001/health`. On failure, check `outputs/gemma4_e2b/logs/board_camera_web.log`; on success, check the network between the PC and the board.
- No camera image: confirm the USB connection, the MJPEG format, and that the device is not occupied by another program.
- Memory or ION error: stop other models, verify the matching system and large-model memory configuration, then retry.
- Model preparation failure: check the output of `bash setup.sh`; the setup script automatically verifies the model files.
