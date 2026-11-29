---
title: "KWS"
description: "在 RDK S100P 的 CPU 上运行 Zipformer-Transducer 中文关键词唤醒（KWS）模型，默认唤醒词为“地瓜地瓜”和“你好地瓜”。模型通过关键词束搜索匹配预设唤醒词，并支持修改词表自定义关键词。"
sidebar_position: 3
---

# KWS

中文关键词唤醒（KWS）模型在 RDK S100P 的 CPU 上运行，默认唤醒词为“地瓜地瓜”和“你好地瓜”。算法采用 [Zipformer-Transducer](https://k2-fsa.github.io/sherpa/onnx/kws/pretrained_models/index.html#sherpa-onnx-kws-zipformer-wenetspeech-3-3m-2024-01-01-chinese) 模型，通过 [关键词束搜索](https://k2-fsa.github.io/sherpa/onnx/kws/index.html#decoder-for-open-vocabulary-keyword-spotting) 匹配预设唤醒词，支持修改词表自定义关键词。

## 硬件连接

将麦克风接入开发板，先按 [音频外设](/getting_started/audio) 完成音频配置与录音回放检查。

## 环境准备

执行以下命令，安装依赖、创建项目文件夹、获取资源包并下载模型文件，然后配置 Python 虚拟环境：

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

如需自定义唤醒词，可在 `keywords_zh.txt` 中添加中文唤醒词并运行脚本自动生成词表。以“地瓜地瓜”和“你好地瓜”为例：

```bash
cd /root/rdk_demo/s100p_kws_demo
.venv/bin/python -m pip install click pypinyin sentencepiece
cat > keywords_zh.txt <<'EOF'
地瓜地瓜 @地瓜地瓜
你好地瓜 @你好地瓜
EOF
.venv/bin/sherpa-onnx-cli text2token --tokens models/chinese_kws/tokens.txt --tokens-type ppinyin keywords_zh.txt kws_keywords.txt
```

## 案例启动

执行以下命令启动：

```bash
cd /root/rdk_demo/s100p_kws_demo
bash run_kws.sh
```

出现录音提示后，说出“地瓜地瓜”或“你好地瓜”；脚本录音 4 秒后自动检测。

没有麦克风时，可运行 `bash run_kws.sh --sample`，检测包内包含两条唤醒词的合成音频。

## 效果展示

检测到关键词后，终端显示对应文字，例如：

```text
检测到唤醒词：地瓜地瓜
检测到唤醒词：你好地瓜
```

未命中时显示“未检测到唤醒词”，随后程序退出。

**中文唤醒词录音检测结果**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/kws-detection-log.jpg" alt="这张图片是语音唤醒词检测的终端运行日志，展示了两次中文唤醒词的检测结果。第一次检测的是“地瓜地瓜”，音频时长4.00秒，检测耗时0.178秒；第二次检测的是“你好地瓜”，音频时长同样为4.00秒，检测耗时0.174秒，两次检测均成功识别到了对应的中文唤醒词。该日志属于文档中“4.效果展示”部分的内容，用于体现KWS中文唤醒词录音检测的实际运行效果，验证检测功能的可用性。" style={{ width: '100%' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/kws-recording-result.jpg" alt="图片展示了中文唤醒词录音检测结果。在终端中，分别以“地瓜地瓜”和“你好地瓜”作为唤醒词进行录音检测，录音时长均为4.00秒，检测耗时分别为0.178秒和0.174秒（不含模型加载）。检测到唤醒词后，终端显示对应文字，如检测到“地瓜地瓜”后显示“正在检测中文唤醒词...”等信息。该图片与上下文“效果展示”部分对应，直观呈现了中文唤醒词录音检测的效果。" style={{ width: '100%' }} />

### 性能参考

| 指标 | 均值 |
| --- | --- |
| 合成音频文件 | 89.63 ms |
| 处理耗时 | 0.046 RTF |

## 常见问题

- 无法录音或声音很小：按公共配置页检查声卡、占用和录音音量。

\- 说出唤醒词却未触发：先靠近麦克风，清晰说完整短语并稍作停顿，再用 `--sample` 确认程序与模型可以运行。

- 提示缺少模型或依赖：在当前案例目录重新执行环境准备中的依赖安装与准备命令。
