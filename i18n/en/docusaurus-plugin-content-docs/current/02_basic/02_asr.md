---
title: "Wav2Vec2 ASR"
description: "Run the Wav2Vec2 Chinese automatic speech recognition (ASR) model on the BPU of the RDK S100P to convert microphone recordings or sample audio into text and display it in the terminal. The model maps its output to Chinese characters through greedy decoding."
sidebar_position: 2
---

# Wav2Vec2 ASR

The Chinese automatic speech recognition (ASR) model runs on the BPU of the RDK S100P, converting microphone recordings or sample audio into text and displaying it in the terminal. The algorithm uses the [Wav2Vec2](https://github.com/facebookresearch/fairseq/tree/main/examples/wav2vec) model and maps the model output to Chinese characters through [greedy decoding](https://developer.d-robotics.cc/rdk_s_doc/Algorithm_Application/Python_Sample/ASR).

## Hardware Connection

Connect a microphone to the development board. First follow [Audio Peripherals](/getting_started/audio) to complete the audio configuration and the recording and playback check.

## Environment Setup

Run the following commands to create the project folder, install dependencies, download the resource package and model files, and create a virtual environment:

```bash
apt update && apt install -y wget alsa-utils python3-venv python3-opencv ffmpeg
mkdir -p /root/rdk_demo /root/rdk_demo/data/downloads
cd /root/rdk_demo/data/downloads
wget -O s100p_asr_demo_python.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_asr_demo_python.tar.gz &&
tar -xzf s100p_asr_demo_python.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100p_asr_demo
mkdir -p /root/rdk_demo/data/models/asr
python3 -m venv --system-site-packages /root/rdk_demo/data/envs/basic &&
ln -sfnT /root/rdk_demo/data/envs/basic .venv &&
ln -sfnT /root/rdk_demo/data/models/asr models &&
.venv/bin/python -m pip install -r requirements/asr.txt
```

The model is about 339 MiB. Run the model preparation script in the virtual environment:

```bash
cd /root/rdk_demo/s100p_asr_demo
.venv/bin/python prepare_models.py
```

## Launch the Case

Run the command in the case directory. When the recording prompt appears, say a sentence in Chinese; recognition is performed automatically after 5 seconds:

```bash
cd /root/rdk_demo/s100p_asr_demo
bash run_asr.sh
```

If multiple microphones are connected, append `--device plughw:CARD=xxx,DEV=`xxx to the command to select the corresponding device. If there is no microphone, run `bash run_asr.sh --sample` to try the sample audio.

## Result Demo

After recording ends, the terminal displays the recognized text and the path of the recording for this run, and the program exits automatically.

**ASR Chinese speech recognition result**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/wav2vec2-asr-result.jpg" alt="This image shows the Wav2Vec2 ASR Chinese speech recognition result display. After running the `bash run_asr.sh` command in the terminal, information such as the recording path and recording sample rate is displayed, and then “你好，我来自广东省” is recognized and highlighted with a red box. This image corresponds to the “Result Display” section of the documentation and visually presents the recognition result after running `bash run_asr.sh--sample` to try the sample audio when there is no microphone, verifying the ASR Chinese speech recognition function." style={{ width: '100%' }} />

### Performance Reference

Performance statistics for the 4.59-second audio used in the case:

| Metric | Average |
| --- | --- |
| File input to complete transcription | 74.26 ms |
| Processing time | 0.016 RTF |

**BPU resource usage**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/wav2vec2-asr-bpu-usage.png" alt="This image is a line chart of BPU resource usage from the performance statistics for the 4.59-second audio used in the case. The horizontal axis is the acquisition time (seconds), from 0 to 8 seconds; the vertical axis is BPU resource usage (%), from 0 to 100%. The blue line in the chart starts at 0, gradually rises over time, peaks near 100%, and then quickly drops to 0, indicating the BPU resource usage during recording. This chart is closely related to the context and visually presents the dynamic change of BPU resource usage over time." style={{ width: '100%' }} />

## FAQ

- Cannot record or the sound is very low: Check the sound card, occupied devices, and recording volume according to the common configuration page.
- The recognized text differs greatly from what was said: First listen back to the recording of this run, then use `--sample` to check whether the sample audio can run.
- Model loading fails: Make sure the preparation script has completed and the system includes `hbm_runtime`.
