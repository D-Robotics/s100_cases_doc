---
title: "LiteAvatar Digital Human Talking Head"
description: "Run LiteAvatar on the RDK S100P to convert uploaded audio into a talking-head video with the original voice. After generation, play or download it in a PC browser."
sidebar_position: 3
---

# LiteAvatar Digital Human Talking Head

LiteAvatar runs on the RDK S100P and converts uploaded audio into a talking-head video of a person with the original voice. Once generation is complete, you can play or download it in a PC browser.

## Result Demo

<video controls width="40%" preload="metadata"><source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/liteavatar-demo.mp4" type="video/mp4" /></video>

## Data Pipeline Diagram

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/en/liteavatar-pipeline-en.png" alt="The image shows the LiteAvatar four-model data pipeline. The input audio is preprocessed by the CPU and then encoded into speech features by the BPU; the person reference frame is encoded into person features by the BPU and then combined with the speech features; the BPU performs lip-parameter prediction and mouth-image decoding to generate lip parameters and mouth images. Finally, the CPU fuses the person background to generate the complete frame, then performs video encoding and audio muxing, and outputs an MP4 that can be played or downloaded in a browser. This figure relates to the LiteAvatar preparation content described in the context and visually presents its data pipeline flow." style={{ width: '100%' }} />

## Environment Setup

Use an RDK S100P and install the matching BPU/VPU runtime libraries. The following prepares the model, the character asset, and the Python environment in order.

### Model and Character Asset

| Resource | How to Obtain |
|-|-|
| LiteAvatar model and runtime files | [Four-model resource package](https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_lite_avatar_assets.tar.gz), containing four HBMs and the matching basic runtime files. |
| LiteAvatar character | [HumanAIGC official sample package](https://raw.githubusercontent.com/HumanAIGC/lite-avatar/5b7ec850945e03d56fb290b05fb68440c359fa86/data/sample_data.zip); use the `preload` character inside the package. |

Run the following commands to create the project directory and obtain the resource package, model files, and character asset:

```bash
mkdir -p /root/rdk_demo/data/downloads /root/rdk_demo/data/models/liteavatar /root/rdk_demo/data/runtimes/liteavatar /root/rdk_demo/data/assets/liteavatar
cd /root/rdk_demo/data/downloads
wget -O s100p_lite_avatar_assets.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_lite_avatar_assets.tar.gz
tar -xzf s100p_lite_avatar_assets.tar.gz -C /root/rdk_demo/data/models/liteavatar --strip-components=2 --wildcards 's100p_lite_avatar/models/*.hbm'
tar -xzf s100p_lite_avatar_assets.tar.gz -C /root/rdk_demo/data/runtimes/liteavatar --strip-components=1 --exclude='s100p_lite_avatar/models/*'
wget -O sample_data.zip https://raw.githubusercontent.com/HumanAIGC/lite-avatar/5b7ec850945e03d56fb290b05fb68440c359fa86/data/sample_data.zip
unzip -n sample_data.zip -d /root/rdk_demo/data/assets/liteavatar
ln -sfnT /root/rdk_demo/data/models/liteavatar /root/rdk_demo/data/runtimes/liteavatar/models
ln -sfnT /root/rdk_demo/data/assets/liteavatar /root/rdk_demo/data/runtimes/liteavatar/avatars
```

The four HBMs are located in models/, and the character asset is located in avatars/preload/.

### Resource Download

Run the following commands to download the case package, install the runtime dependencies, and link the model resources:

```bash
mkdir -p /root/rdk_demo /root/rdk_demo/data/downloads
cd /root/rdk_demo/data/downloads
wget -O s100p_lite_avatar_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_lite_avatar_demo.tar.gz &&
tar -xzf s100p_lite_avatar_demo.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100p_lite_avatar_demo
python3 -m venv --system-site-packages /root/rdk_demo/data/envs/avatar
ln -sfnT /root/rdk_demo/data/envs/avatar /root/rdk_demo/data/runtimes/liteavatar/venv
bash setup.sh --install-deps
```

`setup.sh` creates the venv virtual environment and installs the Python dependencies and FFmpeg.

## Launch the Case

Run the following commands:

```bash
cd /root/rdk_demo/s100p_lite_avatar_demo
bash run.sh
```

Keep the terminal running, and open the following address in a PC browser:

```text
http://<板卡IP>:18103/
```

**Interface illustration**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/liteavatar-web-ui.png" alt="This is the startup case interface of the LiteAvatar digital human talking-head feature, including the operation area for generating a digital human from audio, the data display, and the video preview section. On the left of the interface, the upload audio area has selected the sample audio “asr_example.wav”, with a “Generate Digital Human Video” button below, a progress display of 100%, and a list of generation performance metrics such as audio conversion, model loading, and lip parameters. On the right of the interface is the video preview area, showing a digital female figure wearing a white top, with the video playing, a playback control bar at the bottom, and a “Download Digital Human Video” button below, which completes the generation and download of the digital human video." style={{ width: '100%' }} />

To stop the service, press Ctrl+C in the running terminal.

## Performance Reference

| Metric | Mean |
| --- | --- |
| End-to-end generation throughput | 9.84 frames/s |
| Generation time | 3.043 RTF |

## FAQ

- Missing resources: verify that the model, the character asset, and the basic runtime files have been prepared as described above.
- Page cannot be opened: confirm that run.sh is still running, and that the address uses the actual board IP and port 18103. If the port conflicts, use LITE_AVATAR_PORT=18105 bash run.sh.
- Task busy, insufficient memory, or conversion failure: wait for the current task to finish, check free -h, df -h /, try a 5–10 second WAV first, and check `jobs/task ID/job.log`.
- Only when troubleshooting service readiness or configuration, open another board terminal and run the following command:

```bash
curl -fsS http://127.0.0.1:18103/api/health
```

It should contain status: ok and media_backend: vpu-encode.
