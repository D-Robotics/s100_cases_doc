---
title: "Gemma4-E2B VLM"
description: "在 RDK S100P 上运行 Gemma4-E2B 图文问答模型。上传图片或读取板端 USB 摄像头画面后输入问题，可在 PC 浏览器查看流式回答。"
sidebar_position: 1
---

# Gemma4-E2B VLM

Gemma4-E2B 图文问答模型运行在 RDK S100P 上。上传图片或读取板端 USB 摄像头画面后输入问题，可在 PC 浏览器查看流式回答。

## 环境准备

首次运行前，将 ION 配置设为 `bpu_first`，为 BPU 分配更多内存：

```bash
sudo /usr/hobot/bin/hb_switch_ion.sh bpu_first
```

配置成功后重启开发板。

- 首次准备建议至少 12 GiB 可用存储，模型加载前普通可用内存建议不少于 7 GiB。
- 图片问答无需摄像头；实时视频模式需 USB 摄像头。

## 资源下载

执行以下命令，创建项目目录并获取资源包与模型文件：

```bash
mkdir -p /root/rdk_demo "/root/rdk_demo/data/downloads"
cd "/root/rdk_demo/data/downloads"
wget -O s100p_gemma4_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_gemma4_demo.tar.gz &&
tar -xzf s100p_gemma4_demo.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100p_gemma4_demo
bash setup.sh
```

模型文件合计约 6.7 GB，首次下载耗时较长，请保持网络稳定。资源包内包含 S100P 预编译程序和源码。准备脚本负责检查依赖并准备模型，默认模型目录为 /root/rdk_demo/data/models/gemma4_e2b。

## 案例启动

```bash
cd /root/rdk_demo/s100p_gemma4_demo
bash run.sh
```

在 PC 浏览器中打开以下地址：

```text
http://<板卡IP>:8001/
```

1. 添加 JPEG/PNG，或查看实时视频流。
2. 输入问题。
3. 选择回答上限 64、128、256、512 或 1024 Token，默认 512。

## 效果展示

**图文问答效果**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/gemma4-vlm-web-chat.jpg" alt="图片展示的是Gemma4-E2B VLM在PC浏览器中进行图文问答的效果。左侧为输入界面，显示一张电脑显示器设置的图片，显示器上有提示设备、背景和颜色、模式等设置选项。右侧是输出界面，呈现了对图片内容的描述，包括显示器的大小、提示设备的位置、背景和颜色设置等信息。该图片与文档中“查看效果”部分对应，直观呈现了图文问答功能的实际效果。" style={{ width: '100%' }} />

体验结束后，在案例目录执行 `bash stop.sh` 停止服务。

### 性能参考

| 指标 | 均值 |
| --- | --- |
| TTFT | 1381.91 ms |
| TPS | 7.12 |

**BPU 资源占用**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/gemma4-vlm-bpu-usage.png" alt="这张图表用于展示Gemma4-E2B VLM运行时的BPU资源占用情况，横轴为时间（单位：秒），纵轴为BPU占用比例（单位：%）。图表中的蓝色折线显示，随着时间推移，BPU占用呈现周期性的剧烈波动，每次波动的峰值接近100%，对应服务运行时处理任务的高资源消耗阶段，每次波动后BPU占用会快速回落至低位，符合服务启动并执行任务的资源变化特征，属于性能参考中bpu资源占用的直观可视化呈现。" style={{ width: '100%' }} />

## 常见问题

- 页面无法打开：在板端执行 `curl -fsS http://127.0.0.1:8001/health`。失败时查看 `outputs/gemma4_e2b/logs/board_camera_web.log`；成功时检查 PC 与板卡之间的网络。
- 摄像头无画面：确认 USB 连接、MJPEG 格式及设备未被其他程序占用。
- 内存或 ION 错误：停止其他模型，核对配套系统与大模型内存配置后重试。
- 模型准备失败：查看 `bash setup.sh` 的输出；准备脚本会自动校验模型文件。
