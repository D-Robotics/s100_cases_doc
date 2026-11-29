---
title: "Matcha TTS"
description: "在 RDK S100P 的 CPU 上运行 Matcha-TTS 中文语音合成（TTS）模型，将中文文本合成为 WAV 音频并通过扬声器播放。Matcha-TTS 声学模型生成梅尔频谱，Vocos 声码器生成语音波形。"
sidebar_position: 4
---

# Matcha TTS

中文语音合成（TTS）模型在 RDK S100P 的 CPU 上运行，将中文文本合成为 WAV 音频，并通过扬声器播放。算法采用 [Matcha-TTS](https://k2-fsa.github.io/sherpa/onnx/tts/pretrained_models/matcha.html#matcha-icefall-zh-baker-chinese-1-female-speaker) 声学模型生成梅尔频谱，再由 [Vocos](https://github.com/gemelo-ai/vocos) 声码器生成语音波形。

## 硬件连接

将扬声器接入开发板，先按 [音频外设](/getting_started/audio) 完成音频配置与播放检查。

## 环境准备

执行以下命令，安装依赖并获取资源包：

```bash
apt update && apt install -y wget alsa-utils cmake g++ libasound2-dev python3
mkdir -p /root/rdk_demo /root/rdk_demo/data/downloads
cd /root/rdk_demo/data/downloads
wget -O s100p_tts_demo_cpp.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_tts_demo_cpp.tar.gz &&
tar -xzf s100p_tts_demo_cpp.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100p_tts_demo
```

执行以下命令，获取模型文件并编译源码：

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

## 案例启动

```bash
cd /root/rdk_demo/s100p_tts_demo
bash run_tts.sh --text '你好，我是地瓜机器人。'
```

将 `--text` 后的内容替换为需要播报的中文。

## 效果展示

程序合成语音后自动播放与输入文字对应的短句。

扬声器播放演示

<video controls width="100%" preload="metadata"><source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/matcha-tts-demo.mp4" type="video/mp4" /></video>

### 性能参考

以固定短句“你好，我是地瓜机器人。”生成约 2.28 秒音频。

| 指标 | 均值 |
| --- | --- |
| 模型加载+文本转音频 | 3422.52 ms |
| 仅音频生成 | 783.21 ms |

## 常见问题

- 无法播放或声音很小：按公共配置页检查播放设备、占用和扬声器音量。
- 需要确认合成结果：添加 `--no-play` 生成 WAV，再按公共配置页的方法单独播放。
- 编译中断：检查 `df -h /` 和 CMake 下载错误，确认网络后按原命令重试。
