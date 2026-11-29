---
title: "Matcha TTS"
description: "Run the Matcha-TTS Chinese text-to-speech (TTS) model on the CPU of the RDK S100P to synthesize Chinese text into WAV audio and play it through a speaker. The Matcha-TTS acoustic model generates a mel spectrogram, and the Vocos vocoder generates the speech waveform."
sidebar_position: 4
---

# Matcha TTS

The Chinese text-to-speech (TTS) model runs on the CPU of the RDK S100P, synthesizing Chinese text into WAV audio and playing it through a speaker. The algorithm uses the [Matcha-TTS](https://k2-fsa.github.io/sherpa/onnx/tts/pretrained_models/matcha.html#matcha-icefall-zh-baker-chinese-1-female-speaker) acoustic model to generate a mel spectrogram, and then the [Vocos](https://github.com/gemelo-ai/vocos) vocoder to generate the speech waveform.

## Hardware Connection

Connect a speaker to the development board. First follow [Audio Peripherals](/getting_started/audio) to complete the audio configuration and playback check.

## Environment Setup

Run the following commands to install dependencies and download the resource package:

```bash
apt update && apt install -y wget alsa-utils cmake g++ libasound2-dev python3
mkdir -p /root/rdk_demo /root/rdk_demo/data/downloads
cd /root/rdk_demo/data/downloads
wget -O s100p_tts_demo_cpp.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_tts_demo_cpp.tar.gz &&
tar -xzf s100p_tts_demo_cpp.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100p_tts_demo
```

Run the following commands to download the model files and compile from source:

```bash
cd /root/rdk_demo/s100p_tts_demo
python3 prepare_models.py &&
tar -xzf sherpa-onnx-v1.13.8.tar.gz &&
mkdir -p /root/rdk_demo/data/models/matcha_tts &&
tar -xzf tts_demo_cpp.tar.gz -C /root/rdk_demo/data/models/matcha_tts --strip-components=2 tts_demo_cpp/matcha-icefall-zh-baker &&
ln -sfnT /root/rdk_demo/data/models/matcha_tts tts_demo/matcha-icefall-zh-baker &&
cmake -S sherpa-onnx-1.13.8 -B sherpa-onnx-1.13.8/build \
  -DCMAKE_BUILD_TYPE=Release \
  -DSHERPA_ONNX_ENABLE_BINARY=OFF -DSHERPA_ONNX_BUILD_C_API_EXAMPLES=OFF &&
cmake --build sherpa-onnx-1.13.8/build -j4 &&
cmake --install sherpa-onnx-1.13.8/build &&
cmake -S tts_demo -B tts_demo/build &&
cmake --build tts_demo/build -j4
```

## Launch the Case

```bash
cd /root/rdk_demo/s100p_tts_demo
bash run_tts.sh --text '你好，我是地瓜机器人。'
```

Replace the content after `--text` with the Chinese text to play.

## Result Demo

After synthesizing the speech, the program automatically plays the short sentence corresponding to the input text.

Speaker playback demo

<video controls width="100%" preload="metadata"><source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/matcha-tts-demo.mp4" type="video/mp4" /></video>

### Performance Reference

Generate about 2.28 seconds of audio with the fixed sentence “你好，我是地瓜机器人。”.

| Metric | Average |
| --- | --- |
| Model loading + text-to-audio | 3422.52 ms |
| Audio generation only | 783.21 ms |

## FAQ

- Cannot play or the sound is very low: Check the playback device, occupied devices, and speaker volume according to the common configuration page.
- To verify the synthesis result: Add `--no-play` to generate a WAV, then play it separately using the method described on the common configuration page.
- The build is interrupted: Check `df -h /` and CMake download errors, confirm the network, and retry with the original commands.
