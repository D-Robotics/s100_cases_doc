---
title: "视觉交互数字人"
description: "在 RDK S100P 上组合语音识别、文字或视觉问答、语音合成和 LiteAvatar，构建可通过网页与语音交互的数字人。文字和画面在 PC 浏览器显示，录音与播放由板端 MCP01 完成，视觉问答每轮使用一张摄像头画面。"
sidebar_position: 1
---

# 视觉交互数字人

在 RDK S100P 上组合语音识别、文字或视觉问答、语音合成和 LiteAvatar，构建可通过网页与语音交互的数字人。文字和画面在 PC 浏览器显示，录音与播放由板端 MCP01 完成。视觉问答每轮使用一张摄像头画面。

## 效果展示

使用云端 Qwen3.8-flash 模型运行效果：

<video controls width="100%" preload="metadata"><source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/digital-human-demo.mp4" type="video/mp4" /></video>

若要先体验音频到口型视频的生成流程，可阅读进阶阶段的 [LiteAvatar](/intermediate/liteavatar) 单元案例。

## 案例配置与数据流

| 项目 | 配置 |
|-|-|
| 平台 | RDK S100P |
| 外设 | Lenovo MCP01 USB 麦克风及扬声器、USB 摄像头 |
| 语音输入 | 板端 CPU：关键词检测、sherpa-onnx 中文 ASR |
| 文字问答 | 板端 Qwen2.5-1.5B，或云端模型 |
| 视觉问答 | 板端 Gemma4-E2B，或云端模型 |
| 云端模型 | 由 config/models.json 配置 |
| 语音输出 | 小雅 TTS |
| 数字人 | Lite-Avatar |

下图展示输入、问答、合成与同步播放链路：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/digital-human-pipeline.png" alt="该图片展示了视觉交互数字人的数据链路，分为输入、问答合成与同步展示两个核心部分。输入部分包含语音输入、摄像头关键帧、文字输入三类来源，分别通过关键词唤醒、视觉提问锁定帧、跳过唤醒与ASR完成数据采集，最终汇总至LLM/VLM模型进行处理。问答环节后，流程进入语音合成与同步展示部分，文本经分段后，由小雅TTS生成音频、LiteAvatar生成口型帧，音频经MCP01播放，口型帧则与网页画面同步，实现音频与口型的对应展示。" style={{ width: '100%' }} />

## 环境准备

在板端执行以下命令，创建项目文件夹并获取源码包：

```bash
mkdir -p /root/rdk_demo /root/rdk_demo/data/downloads
cd /root/rdk_demo/data/downloads
wget -O s100p_virtual_avatar_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_virtual_avatar_demo.tar.gz &&
tar -xzf s100p_virtual_avatar_demo.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100p_virtual_avatar_demo
```

执行以下命令，安装语音与交互服务的 Python 依赖：

```bash
cd /root/rdk_demo/s100p_virtual_avatar_demo
bash scripts/setup_env.sh
```

虚拟环境复用 [LiteAvatar](/intermediate/liteavatar) 单元案例中已创建的环境。

| 服务 | 虚拟环境 |
|-|-|
| ASR 和 TTS | /root/rdk_demo/data/envs/voice/venv |
| 唤醒、拾音、摄像头、交互及渲染服务 | /root/rdk_demo/data/envs/avatar |

### 资源获取

资源列表如下：

| 资源 | 获取方式与版本要求 |
|-|-|
| Qwen2.5-1.5B（可选） | [D-Robotics 官方部署说明](https://developer.d-robotics.cc/oe_llm_s100p_doc/guide/quickstart/S100P/qwen2_5/simple_development_qwen)。使用 `Qwen2.5_1.5B_Instruct_1024.hbm` 及配套 SDK 分词器、模板。 |
| Gemma4-E2B（可选） | [D-Robotics 官方 S100P 模型说明](https://github.com/D-Robotics/rdk_model_zoo/tree/main/samples/llm/gemma4-e2b/model)。下方准备命令从官方归档获取视觉模型、语言模型、词嵌入和分词器，共约 6.75 GB。 |
| 中文 ASR | [sherpa-onnx 官方包](https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-streaming-zipformer-zh-14M-2023-02-23.tar.bz2)。使用 14M 中文流式 Zipformer 的 int8 模型。 |
| 小雅 TTS | [sherpa-onnx 官方完整包](https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-zh_CN-xiao_ya-medium.tar.bz2)。需保留词典、词表和三个 FST。 |
| 关键词模型 | [sherpa-onnx 官方包](https://github.com/k2-fsa/sherpa-onnx/releases/download/kws-models/sherpa-onnx-kws-zipformer-zh-en-3M-2025-12-20.tar.bz2)。本例使用 `chunk-8`、int8 encoder/joiner 和 FP32 decoder。 |
| LiteAvatar 人物 | [HumanAIGC 官方示例包](https://raw.githubusercontent.com/HumanAIGC/lite-avatar/5b7ec850945e03d56fb290b05fb68440c359fa86/data/sample_data.zip)。使用包内 `preload` 人物。 |
| LiteAvatar 基础模型 | [S100P 四模型资源包](https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_lite_avatar_assets.tar.gz)。包含四个 HBM 与配套基础运行文件。 |

### 准备资源

#### 文字模型：Qwen2.5-1.5B

使用板端 Qwen 时，执行脚本下载模型并完成环境适配，详见 [官方部署说明](https://developer.d-robotics.cc/oe_llm_s100p_doc/guide/quickstart/S100P/qwen2_5/simple_development_qwen)。仅准备其他模型时可跳过。

```bash
bash /root/rdk_demo/s100p_virtual_avatar_demo/scripts/prepare_qwen.sh
```

#### 视觉模型：Gemma4-E2B

使用板端视觉时，运行脚本准备 Gemma 模型、兼容服务程序和运行路径。默认使用包内预编译程序，无需重新编译。

```bash
bash /root/rdk_demo/s100p_virtual_avatar_demo/scripts/prepare_gemma.sh
```

#### 中文 ASR 与小雅 TTS

执行以下命令，创建语音模型文件夹并将两个完整资源包解压到语音模型目录：

```bash
mkdir -p /root/rdk_demo/data/models/voice
cd /root/rdk_demo/data/models/voice
wget https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-streaming-zipformer-zh-14M-2023-02-23.tar.bz2
tar -xf sherpa-onnx-streaming-zipformer-zh-14M-2023-02-23.tar.bz2
wget https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-zh_CN-xiao_ya-medium.tar.bz2
tar -xf vits-piper-zh_CN-xiao_ya-medium.tar.bz2
ln -sfnT /root/rdk_demo/data/models/voice /root/rdk_demo/data/envs/voice/models
```

小雅语音包需保留包内的 ONNX、词典、词表和三个 FST 文件。

#### 关键词模型

下载中英关键词模型，将本例“地瓜地瓜”的词表写入 `keywords_raw.txt`。运行词表命令需使用已安装 sherpa-onnx 的环境：

```bash
mkdir -p /root/rdk_demo/data/models/kws_zipformer
cd /root/rdk_demo/data/models/kws_zipformer    
wget https://github.com/k2-fsa/sherpa-onnx/releases/download/kws-models/sherpa-onnx-kws-zipformer-zh-en-3M-2025-12-20.tar.bz2
tar -xf sherpa-onnx-kws-zipformer-zh-en-3M-2025-12-20.tar.bz2
cd sherpa-onnx-kws-zipformer-zh-en-3M-2025-12-20
printf '地瓜地瓜 @地瓜地瓜\n' > keywords_raw.txt
/root/rdk_demo/data/envs/avatar/bin/sherpa-onnx-cli text2token \
  --tokens tokens.txt --tokens-type phone+ppinyin \
  --lexicon en.phone keywords_raw.txt keywords.txt
```

拾音服务的 `wake.json` 配置如下：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/digital-human-wake-config.png" alt="这张图片展示了拾音服务中 `wake.json` 的配置内容，该配置与准备关键词模型的步骤相关。配置文件中明确设置了 `keyword` 为“地瓜地瓜”，对应需要在 `keywords_raw.txt` 中写入的词表内容；同时包含 `num_threads`、`preroll_s`、`utterance_limit_s` 等多项配置参数，还指定了关键词模型的存储路径，且 `barge_in_verified` 参数设置为 `false`，这些配置将用于基于已安装的 sherpa-onnx 环境运行词表相关功能。" style={{ width: '100%' }} />

#### LiteAvatar 模型与人物素材

先完成进阶案例 [LiteAvatar 数字人口播](/intermediate/liteavatar) 中的模型、人物素材和环境准备。复用 /root/rdk_demo/data/runtimes/liteavatar，无需重复下载。

准备完成后，四个 HBM 位于 /root/rdk_demo/data/models/liteavatar，人物素材位于 /root/rdk_demo/data/assets/liteavatar/preload。

### 配置应用

完成资源准备后，生成应用配置：

```bash
cd /root/rdk_demo/s100p_virtual_avatar_demo
python3 scripts/configure.py
```

资源、环境与设备路径配置 `config/paths.json` 如下：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/digital-human-paths-config.png" alt="图片展示的是一个名为 `config/paths.json` 的配置文件内容。文件中定义了多个路径，如 `resource_root` 指向 `/root/rdk_demo/data`，`python` 指向 `/root/rdk_demo/data/envs/avatar/bin/python` 等。其中，`avatar_root` 路径为 `/root/rdk_demo/data/runtimes/liteavatar`，`qwen_model` 路径为 `/root/rdk_demo/data/models/qwen2.5_1.5B/Qwen2.5_1.5B_Instruct_1024.hbm`。该配置文件与文档中 2.3 配置应用部分相关，用于配置本案例资源、环境与设备路径。" style={{ width: '100%' }} />

各模块的启动命令和环境变量位于 `config/processes.json`。

视觉问答需指定摄像头稳定路径，将下列路径替换为实际的 `video-index0` 设备；仅文字问答可跳过：

```bash
ls /dev/v4l/by-id/*video-index0
python3 scripts/configure.py --camera-device "/dev/v4l/by-id/<实际摄像头路径>"
```

## 云端 API 配置

仅使用板端模型可跳过本节。云端模型配置如下：

| 文件 | 配置内容 |
|-|-|
| `config/models.json` | 模型的 id、name、tasks（text、visual）和思考参数 |
| `config/cloud-llm.json` | 填写 base_url、model、api_key；  <br/>text_enabled 和 vision_enabled 分别控制文字、视觉问答。 |

## 案例启动

板端文字、云端文字、板端视觉和云端视觉可任选一种或多种模型运行。运行板端启动脚本：

```bash
cd /root/rdk_demo/s100p_virtual_avatar_demo
bash scripts/run_prepared_board.sh
```

终端显示“Web 已启动”后，在 PC 浏览器中打开 `http://<板卡IP>:18091/`，并在「设置」中选择模型。

如需查看当前模式，在另一个板端终端执行：

```bash
curl -fsS http://127.0.0.1:18091/api/state
```

输出的状态参数及含义如下：

| 状态字段 | 预期值 | 含义 |
|-|-|-|
| `llm_ready` | `true` | 问答服务就绪 |
| `needs_recovery` | `false` | 当前无需恢复 |
| `resource_profile` | `text_local` | 板端文字问答 |
| `resource_profile` | `text_cloud` | 云端文字问答 |
| `resource_profile` | `visual_local` | 板端视觉问答 |
| `resource_profile` | `visual_cloud` | 云端视觉问答 |

停止时，在启动终端按 Ctrl+C，或执行以下命令统一结束各模块进程：

```bash
cd /root/rdk_demo/s100p_virtual_avatar_demo
bash scripts/stop.sh
```

## 性能参考

下图为板端 Gemma4-E2B 的性能参考。

| 指标 | 均值 |
| --- | --- |
| WAV 就绪至 LLM 首段正文 | 214.80 ms |
| WAV 就绪至设备首播 | 1118.93 ms |

## 常见问题

- **摄像头停在“准备中”：检查 config/paths.json 中的 camera_device 与设备连接，确认已切入视觉模式；重新接入后重启应用。**
- **云端视觉失败：核对 config/cloud-llm.json 的 vision_enabled、模型 ID、密钥和额度，确认模型支持图片且已关闭思考。页面不会自动回退到板端模型。**
- **没有声音或声音偏小**：执行 `aplay -l` 检查播放设备，再调整 PCM。
