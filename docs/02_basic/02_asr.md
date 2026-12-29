---
title: "Wav2Vec2 ASR"
description: "在 RDK S100P 的 BPU 上运行 Wav2Vec2 中文语音识别（ASR）模型，将麦克风录音或示例音频转换为文字并在终端显示。模型通过贪心解码将输出映射为中文字符。"
sidebar_position: 2
---

# Wav2Vec2 ASR

中文语音识别（ASR）模型在 RDK S100P 的 BPU 上运行，将麦克风录音或示例音频转换为文字，并在终端显示。算法采用 [Wav2Vec2](https://github.com/facebookresearch/fairseq/tree/main/examples/wav2vec) 模型，通过 [贪心解码](https://developer.d-robotics.cc/rdk_s_doc/Algorithm_Application/Python_Sample/ASR) 将模型输出映射为中文字符。

## 硬件连接

将麦克风接入开发板，先按 [音频外设](/getting_started/audio) 完成音频配置与录音回放检查。

## 环境准备

执行以下命令，创建项目文件夹、安装依赖、获取资源包、下载模型文件并创建虚拟环境：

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

模型约 339 MiB，在虚拟环境运行模型准备脚本：

```bash
cd /root/rdk_demo/s100p_asr_demo
.venv/bin/python prepare_models.py
```

## 案例启动

在案例目录执行命令。出现录音提示后说一句中文，5 秒后自动识别：

```bash
cd /root/rdk_demo/s100p_asr_demo
bash run_asr.sh
```

连接多个麦克风时，在命令后添加 `--device plughw:CARD=xxx,DEV=`xxx，选择对应设备。没有麦克风时，可执行 `bash run_asr.sh --sample` 体验示例音频。

## 效果展示

录音结束后，终端显示识别文字及本轮录音路径，程序自动退出。

**ASR 中文语音识别结果**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/wav2vec2-asr-result.jpg" alt="图片展示的是 Wav2Vec2 ASR 中文语音识别效果展示。在终端执行 `bash run_asr.sh` 命令后，显示了录音路径、录音采样率等信息，接着识别出“你好，我来自广东省”，并以红色框突出显示。该图片与文档中“效果展示”部分对应，直观呈现了没有麦克风时执行 `bash run_asr.sh--sample` 体验示例音频后的识别结果，验证了 ASR 中文语音识别功能。" style={{ width: '100%' }} />

### 性能参考

案例音频时长 4.59 秒，性能统计如下：

| 指标 | 均值 |
| --- | --- |
| 文件输入到完整转写 | 74.26 ms |
| 处理耗时 | 0.016 RTF |

**BPU 资源占用**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/wav2vec2-asr-bpu-usage.png" alt="图片为运行案例音频4.59秒的性能统计中BPU资源占用的折线图。横轴为采集时间（秒），从0到8秒；纵轴为BPU资源占用（%），从0到100%。图中蓝色折线从0开始，随时间增长逐渐上升，峰值接近100%，后快速下降至0，表明在录音过程中BPU资源占用情况。该图与上下文紧密相关，直观呈现了BPU资源占用随时间变化的动态情况。" style={{ width: '100%' }} />

## 常见问题

- 无法录音或声音很小：按公共配置页检查声卡、占用和录音音量。
- 识别文字与说话内容差距较大：先回听本轮录音，再用 `--sample` 检查示例音频是否可以运行。
- 模型加载失败：确认准备脚本已完成，且系统包含 `hbm_runtime`。
