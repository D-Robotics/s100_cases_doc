---
title: "KWS"
description: "Run the Zipformer-Transducer Chinese keyword spotting (KWS) model on the CPU of the RDK S100P, with “地瓜地瓜” and “你好地瓜” as the default wake words. The model matches preset wake words through keyword beam search and supports modifying the vocabulary to customize keywords."
sidebar_position: 3
---

# KWS

The Chinese keyword spotting (KWS) model runs on the CPU of the RDK S100P, with “地瓜地瓜” and “你好地瓜” as the default wake words. The algorithm uses the [Zipformer-Transducer](https://k2-fsa.github.io/sherpa/onnx/kws/pretrained_models/index.html#sherpa-onnx-kws-zipformer-wenetspeech-3-3m-2024-01-01-chinese) model and matches preset wake words through [keyword beam search](https://k2-fsa.github.io/sherpa/onnx/kws/index.html#decoder-for-open-vocabulary-keyword-spotting), and supports modifying the vocabulary to customize keywords.

## Hardware Connection

Connect a microphone to the development board. First follow [Audio Peripherals](/getting_started/audio) to complete the audio configuration and the recording and playback check.

## Environment Setup

Run the following commands to install dependencies, create the project folder, download the resource package and model files, and configure the Python virtual environment:

```bash
apt update && apt install -y wget alsa-utils python3-venv
mkdir -p /root/rdk_demo /root/rdk_demo/data/downloads
cd /root/rdk_demo/data/downloads
wget -O s100p_kws_demo_python.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_kws_demo_python.tar.gz &&
tar -xzf s100p_kws_demo_python.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100p_kws_demo
mkdir -p /root/rdk_demo/data/models/kws
python3 -m venv --system-site-packages /root/rdk_demo/data/envs/basic &&
ln -sfnT /root/rdk_demo/data/envs/basic .venv &&
ln -sfnT /root/rdk_demo/data/models/kws models &&
.venv/bin/python -m pip install --no-cache-dir -r requirements/kws.txt &&
.venv/bin/python prepare_models.py
```

To customize the wake words, add Chinese wake words to `keywords_zh.txt` and run the script to generate the vocabulary automatically. The following uses “地瓜地瓜” and “你好地瓜” as examples:

```bash
cd /root/rdk_demo/s100p_kws_demo
.venv/bin/python -m pip install click pypinyin sentencepiece
cat > keywords_zh.txt <<'EOF'
地瓜地瓜 @地瓜地瓜
你好地瓜 @你好地瓜
EOF
.venv/bin/sherpa-onnx-cli text2token --tokens models/chinese_kws/tokens.txt --tokens-type ppinyin keywords_zh.txt kws_keywords.txt
```

## Launch the Case

Run the following command:

```bash
cd /root/rdk_demo/s100p_kws_demo
bash run_kws.sh
```

When the recording prompt appears, say “地瓜地瓜” or “你好地瓜”; the script records for 4 seconds and then detects automatically.

If there is no microphone, run `bash run_kws.sh --sample` to detect the synthetic audio containing the two wake words included in the package.

## Result Demo

After a keyword is detected, the terminal displays the corresponding text, for example:

```text
检测到唤醒词：地瓜地瓜
检测到唤醒词：你好地瓜
```

If there is no match, “未检测到唤醒词” is displayed, and then the program exits.

**Chinese wake word recording detection results**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/kws-detection-log.jpg" alt="This image is the terminal runtime log of voice wake word detection, presenting the detection results for two Chinese wake words. The first detection is “地瓜地瓜”, with an audio duration of 4.00 seconds and a detection time of 0.178 seconds; the second detection is “你好地瓜”, with an audio duration also of 4.00 seconds and a detection time of 0.174 seconds. Both detections successfully recognized the corresponding Chinese wake words. This log belongs to the “4. Result Display” section of the documentation and is used to show the actual runtime result of KWS Chinese wake word recording detection, verifying the availability of the detection function." style={{ width: '100%' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/kws-recording-result.jpg" alt="The image shows the Chinese wake word recording detection results. In the terminal, “地瓜地瓜” and “你好地瓜” are used as wake words for recording detection respectively; the recording duration is 4.00 seconds in both cases, and the detection time is 0.178 seconds and 0.174 seconds respectively (excluding model loading). After a wake word is detected, the terminal displays the corresponding text; for example, after detecting “地瓜地瓜”, it displays “正在检测中文唤醒词...” and other information. This image corresponds to the “Result Display” section of the context and visually presents the effect of Chinese wake word recording detection." style={{ width: '100%' }} />

### Performance Reference

| Metric | Average |
| --- | --- |
| Synthetic audio file | 89.63 ms |
| Processing time | 0.046 RTF |

## FAQ

- Cannot record or the sound is very low: Check the sound card, occupied devices, and recording volume according to the common configuration page.

\- The wake word is spoken but not triggered: First move closer to the microphone, say the complete phrase clearly with a brief pause, then use `--sample` to confirm that the program and model can run.

- An error indicates missing models or dependencies: Re-run the dependency installation and preparation commands from Environment Setup in the current case directory.
