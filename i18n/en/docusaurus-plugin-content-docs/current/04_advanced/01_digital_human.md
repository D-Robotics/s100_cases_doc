---
title: "Visual Interactive Digital Human"
description: "Combine speech recognition, text or visual question answering, speech synthesis, and LiteAvatar on the RDK S100P to build a digital human that interacts through a web page and voice. Text and visuals are displayed in a PC browser, recording and playback are handled by the board-side MCP01, and visual question answering uses one camera frame per round."
sidebar_position: 1
---

# Visual Interactive Digital Human

Combine speech recognition, text or visual question answering, speech synthesis, and LiteAvatar on the RDK S100P to build a digital human that can interact through a web page and voice. Text and visuals are displayed in a PC browser, while recording and playback are handled by the MCP01 on the board. Visual question answering uses one camera frame per round.

## Result Demo

Effect achieved with the cloud Qwen3.8-flash model:

<video controls width="100%" preload="metadata"><source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/digital-human-demo.mp4" type="video/mp4" /></video>

To first experience the pipeline that generates lip-sync video from audio, see the [LiteAvatar](/intermediate/liteavatar) unit case in the intermediate stage.

## Case Configuration and Data Flow

| Item | Configuration |
|-|-|
| Platform | RDK S100P |
| Peripherals | Lenovo MCP01 USB microphone and speaker, USB camera |
| Speech input | On-board CPU: keyword detection, sherpa-onnx Chinese ASR |
| Text question answering | On-board Qwen2.5-1.5B, or a cloud model |
| Visual question answering | On-board Gemma4-E2B, or a cloud model |
| Cloud model | Configured by config/models.json |
| Speech output | Xiao Ya TTS |
| Digital human | Lite-Avatar |

The figure below shows the input, question answering, synthesis, and synchronized playback pipeline:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/en/digital-human-pipeline-en.png" alt="This image shows the data pipeline of the visual interactive digital human, divided into two core parts: input, and question answering, synthesis, and synchronized display. The input part contains three types of sources: speech input, camera keyframes, and text input, which complete data acquisition through keyword wake-up, visual question frame locking, and skipping wake-up and ASR respectively, and are finally aggregated to the LLM/VLM model for processing. After the question answering step, the flow enters the speech synthesis and synchronized display part, where the text is segmented, Xiao Ya TTS generates audio, and LiteAvatar generates lip-sync frames; the audio is played through MCP01, while the lip-sync frames are synchronized with the web page visuals, realizing the corresponding display of audio and lip movements." style={{ width: '100%' }} />

## Environment Setup

Run the following commands on the board to create the project folder and obtain the source package:

```bash
mkdir -p /root/rdk_demo /root/rdk_demo/data/downloads
cd /root/rdk_demo/data/downloads
wget -O s100p_virtual_avatar_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_virtual_avatar_demo.tar.gz &&
tar -xzf s100p_virtual_avatar_demo.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100p_virtual_avatar_demo
```

Run the following commands to install the Python dependencies for the speech and interaction services:

```bash
cd /root/rdk_demo/s100p_virtual_avatar_demo
bash scripts/setup_env.sh
```

The virtual environments reuse those already created in the [LiteAvatar](/intermediate/liteavatar) unit case.

| Service | Virtual environment |
|-|-|
| ASR and TTS | /root/rdk_demo/data/envs/voice/venv |
| Wake-up, audio capture, camera, interaction, and rendering services | /root/rdk_demo/data/envs/avatar |

### Obtaining Resources

The resource list is as follows:

| Resource | Acquisition method and version requirements |
|-|-|
| Qwen2.5-1.5B (optional) | [D-Robotics official deployment guide](https://developer.d-robotics.cc/oe_llm_s100p_doc/guide/quickstart/S100P/qwen2_5/simple_development_qwen). Use `Qwen2.5_1.5B_Instruct_1024.hbm` with the matching SDK tokenizer and template. |
| Gemma4-E2B (optional) | [D-Robotics official S100P model guide](https://github.com/D-Robotics/rdk_model_zoo/tree/main/samples/llm/gemma4-e2b/model). The preparation command below obtains the vision model, language model, word embeddings, and tokenizer from the official archive, about 6.75 GB in total. |
| Chinese ASR | [Official sherpa-onnx package](https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-streaming-zipformer-zh-14M-2023-02-23.tar.bz2). Uses the int8 model of the 14M Chinese streaming Zipformer. |
| Xiao Ya TTS | [Official sherpa-onnx complete package](https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-zh_CN-xiao_ya-medium.tar.bz2). The dictionary, word list, and three FSTs must be retained. |
| Keyword model | [Official sherpa-onnx package](https://github.com/k2-fsa/sherpa-onnx/releases/download/kws-models/sherpa-onnx-kws-zipformer-zh-en-3M-2025-12-20.tar.bz2). This example uses `chunk-8`, int8 encoder/joiner, and FP32 decoder. |
| LiteAvatar character | [Official HumanAIGC sample package](https://raw.githubusercontent.com/HumanAIGC/lite-avatar/5b7ec850945e03d56fb290b05fb68440c359fa86/data/sample_data.zip). Uses the `preload` character in the package. |
| LiteAvatar base models | [S100P four-model resource package](https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_lite_avatar_assets.tar.gz). Contains four HBMs and the accompanying base runtime files. |

### Preparing Resources

#### Text Model: Qwen2.5-1.5B

When using the on-board Qwen, run the script to download the model and complete environment adaptation. See the [official deployment guide](https://developer.d-robotics.cc/oe_llm_s100p_doc/guide/quickstart/S100P/qwen2_5/simple_development_qwen) for details. Skip this step if you only prepare other models.

```bash
bash /root/rdk_demo/s100p_virtual_avatar_demo/scripts/prepare_qwen.sh
```

#### Vision Model: Gemma4-E2B

When using on-board vision, run the script to prepare the Gemma model, the compatible service program, and the runtime path. The precompiled program in the package is used by default, so no recompilation is needed.

```bash
bash /root/rdk_demo/s100p_virtual_avatar_demo/scripts/prepare_gemma.sh
```

#### Chinese ASR and Xiao Ya TTS

Run the following commands to create the speech model folder and extract the two complete resource packages into the speech model directory:

```bash
mkdir -p /root/rdk_demo/data/models/voice
cd /root/rdk_demo/data/models/voice
wget https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-streaming-zipformer-zh-14M-2023-02-23.tar.bz2
tar -xf sherpa-onnx-streaming-zipformer-zh-14M-2023-02-23.tar.bz2
wget https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-zh_CN-xiao_ya-medium.tar.bz2
tar -xf vits-piper-zh_CN-xiao_ya-medium.tar.bz2
ln -sfnT /root/rdk_demo/data/models/voice /root/rdk_demo/data/envs/voice/models
```

The Xiao Ya speech package must retain the ONNX, dictionary, word list, and three FST files in the package.

#### Keyword Model

Download the Chinese-English keyword model and write the word list for "地瓜地瓜" used in this example into `keywords_raw.txt`. Run the word list command in the environment where sherpa-onnx is installed:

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

The `wake.json` configuration of the audio capture service is as follows:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/en/digital-human-wake-config-en.png" alt={"This image shows the contents of the `wake.json` configuration in the audio capture service; this configuration is related to the step of preparing the keyword model. The configuration file explicitly sets `keyword` to \"地瓜地瓜\", corresponding to the word list content that needs to be written into `keywords_raw.txt`; it also contains multiple configuration parameters such as `num_threads`, `preroll_s`, and `utterance_limit_s`, specifies the storage path of the keyword model, and sets the `barge_in_verified` parameter to `false`. These configurations are used to run the word-list-related functions based on the installed sherpa-onnx environment."} style={{ width: '100%' }} />

#### LiteAvatar Models and Character Assets

First complete the model, character asset, and environment preparation in the advanced case [LiteAvatar Digital Human Broadcast](/intermediate/liteavatar). Reuse /root/rdk_demo/data/runtimes/liteavatar; there is no need to download again.

After preparation is complete, the four HBMs are located at /root/rdk_demo/data/models/liteavatar, and the character assets are located at /root/rdk_demo/data/assets/liteavatar/preload.

### Configuring the Application

After resource preparation, generate the application configuration:

```bash
cd /root/rdk_demo/s100p_virtual_avatar_demo
python3 scripts/configure.py
```

The resource, environment, and device path configuration, `config/paths.json`, is as follows:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/en/digital-human-paths-config-en.png" alt="The image shows the contents of a configuration file named `config/paths.json`. The file defines multiple paths, such as `resource_root` pointing to `/root/rdk_demo/data` and `python` pointing to `/root/rdk_demo/data/envs/avatar/bin/python`. Among them, the `avatar_root` path is `/root/rdk_demo/data/runtimes/liteavatar`, and the `qwen_model` path is `/root/rdk_demo/data/models/qwen2.5_1.5B/Qwen2.5_1.5B_Instruct_1024.hbm`. This configuration file is related to Section 2.3, Configuring the Application, in the document, and is used to configure the resource, environment, and device paths of this case." style={{ width: '100%' }} />

The startup commands and environment variables for each module are in `config/processes.json`.

Visual question answering requires specifying a stable camera path; replace the path below with the actual `video-index0` device. This can be skipped if you only use text question answering:

```bash
ls /dev/v4l/by-id/*video-index0
python3 scripts/configure.py --camera-device "/dev/v4l/by-id/<实际摄像头路径>"
```

## Cloud API Configuration

You can skip this section if you only use on-board models. The cloud model configuration is as follows:

| File | Configuration content |
|-|-|
| `config/models.json` | The model's id, name, tasks (text, visual), and thinking parameters |
| `config/cloud-llm.json` | Fill in base_url, model, and api_key;  <br/>text_enabled and vision_enabled control text and visual question answering respectively. |

## Launch the Case

Run with any one or more of the on-board text, cloud text, on-board vision, and cloud vision models. Run the on-board startup script:

```bash
cd /root/rdk_demo/s100p_virtual_avatar_demo
bash scripts/run_prepared_board.sh
```

When the terminal displays "Web started", open `http://<board IP>:18091/` in a PC browser and select a model in "Settings".

To check the current mode, run the following in another terminal on the board:

```bash
curl -fsS http://127.0.0.1:18091/api/state
```

The output status parameters and their meanings are as follows:

| Status field | Expected value | Meaning |
|-|-|-|
| `llm_ready` | `true` | Question answering service ready |
| `needs_recovery` | `false` | No recovery needed currently |
| `resource_profile` | `text_local` | On-board text question answering |
| `resource_profile` | `text_cloud` | Cloud text question answering |
| `resource_profile` | `visual_local` | On-board visual question answering |
| `resource_profile` | `visual_cloud` | Cloud visual question answering |

To stop, press Ctrl+C in the startup terminal, or run the following command to terminate all module processes at once:

```bash
cd /root/rdk_demo/s100p_virtual_avatar_demo
bash scripts/stop.sh
```

## Performance Reference

The figure below is the performance reference for the on-board Gemma4-E2B.

| Metric | Mean |
| --- | --- |
| WAV ready to first LLM body segment | 214.80 ms |
| WAV ready to first device playback | 1118.93 ms |

## FAQ

- **The camera stays at "Preparing": check camera_device and the device connection in config/paths.json, and confirm that visual mode has been switched to; restart the application after reconnecting.**
- **Cloud vision fails: verify vision_enabled, model ID, key, and quota in config/cloud-llm.json, and confirm that the model supports images and that thinking is disabled. The page does not automatically fall back to the on-board model.**
- **No sound or the volume is too low**: run `aplay -l` to check the playback device, then adjust the PCM.
