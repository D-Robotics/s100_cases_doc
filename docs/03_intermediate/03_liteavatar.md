---
title: "LiteAvatar 数字人口播"
description: "在 RDK S100P 上运行 LiteAvatar，将上传的音频转换为带原声的人物口型视频。生成完成后，可在 PC 浏览器播放或下载。"
sidebar_position: 3
---

# LiteAvatar 数字人口播

LiteAvatar 运行在 RDK S100P 上，可将上传的音频转换为带原声的人物口型视频。生成完成后，可在 PC 浏览器中播放或下载。

## 效果展示

<video controls width="40%" preload="metadata"><source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/liteavatar-demo.mp4" type="video/mp4" /></video>

## 数据链路图

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/liteavatar-pipeline.png" alt="图片展示了LiteAvatar四模型数据链路。输入音频经CPU预处理后，通过BPU进行语音特征编码；人物参考帧经BPU人物特征编码后，与语音特征结合，通过BPU进行口型参数预测和嘴部图像解码，生成口型参数和嘴部图像。最后，通过CPU融合人物背景生成完整画面，再进行视频编码与音频封装，输出MP4，可在浏览器播放或下载。该图与上下文介绍的LiteAvatar运行前准备内容相关，直观呈现了其数据链路流程。" style={{ width: '100%' }} />

## 环境准备

使用 RDK S100P，并安装配套的 BPU/VPU 运行库。以下依次准备模型、人物素材和 Python 环境。

### 模型与人物素材

| 资源 | 获取方式 |
|-|-|
| LiteAvatar 模型与运行文件 | [四模型资源包](https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_lite_avatar_assets.tar.gz)，包含四个 HBM 与配套基础运行文件。 |
| LiteAvatar 人物 | [HumanAIGC 官方示例包](https://raw.githubusercontent.com/HumanAIGC/lite-avatar/5b7ec850945e03d56fb290b05fb68440c359fa86/data/sample_data.zip)，使用包内 `preload` 人物。 |

执行以下命令，创建项目目录并获取资源包、模型文件和人物素材：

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

四个 HBM 位于 models/，人物素材位于 avatars/preload/。

### 资源下载

执行以下命令，下载案例包、安装运行依赖并关联模型资源：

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

`setup.sh` 创建虚拟环境 venv，并安装 Python 依赖及 FFmpeg。

## 案例启动

执行以下命令：

```bash
cd /root/rdk_demo/s100p_lite_avatar_demo
bash run.sh
```

保持终端运行，在 PC 浏览器中打开以下地址：

```text
http://<板卡IP>:18103/
```

**界面示意**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/liteavatar-web-ui.png" alt="这是LiteAvatar数字人口播功能的启动案例界面，包含音频生成数字人的操作区域与数据展示、视频预览部分。界面左侧的上传音频区域已选中示例音频“asr_example.wav”，下方设有“生成数字人视频”按钮，进度显示为100%，还罗列了音频转换、模型加载、口型参数等生成性能指标。界面右侧是视频预览区，呈现了一位穿白色上衣的数字女性形象，视频正处于播放状态，底部有播放控制栏，下方设有“下载数字人视频”按钮，可完成数字人视频的生成与下载操作。" style={{ width: '100%' }} />

停止服务时，在运行终端按 Ctrl+C。

## 性能参考

| 指标 | 均值 |
| --- | --- |
| 端到端生成吞吐 | 9.84 帧/秒 |
| 生成耗时 | 3.043 RTF |

## 常见问题

- 资源缺失：核对模型、人物素材与基础运行文件是否已按前文准备。
- 页面无法打开：确认 run.sh 仍在运行，且地址使用实际板卡 IP 和 18103 端口。端口冲突时，可使用 LITE_AVATAR_PORT=18105 bash run.sh。
- 任务忙碌、内存不足或转换失败：等待当前任务结束，检查 free -h、df -h /，先试 5–10 秒 WAV，并查看 `jobs/任务ID/job.log`。
- 仅在排查服务就绪或配置时，另开板端终端执行以下命令：

```bash
curl -fsS http://127.0.0.1:18103/api/health
```

应包含 status: ok、media_backend: vpu-encode。
