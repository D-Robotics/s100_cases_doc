---
title: "音频外设"
description: "通过 USB 将麦克风与扬声器接入开发板，查询音频设备，完成录音回放和示例音频播放。"
sidebar_position: 8
---

# 音频外设

通过 USB 将麦克风与扬声器接入开发板，查询音频设备，完成录音回放和示例音频播放。

以下命令均在开发板终端执行。

## 硬件连接

将麦克风和扬声器接入开发板。下文以 MCP01 为例，先将扬声器音量调到适中位置。

麦克风与扬声器（MCP01）

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/audio-mcp01-device.jpg" alt="图片展示的是联想Thinkplus音频外设（MCP01）。设备为黑色，表面有网格纹理，正面中央有一个带有“+”“-”“/”“|”标识的旋钮，底部有一个小孔。设备底部印有“thinkplus”字样。该图片位于文档介绍音频外设部分，与上下文紧密相关，直观呈现了音频外设的外观，为后续安装音频工具及使用操作提供参考。" style={{ width: '50%' }} />

## 设备查询

安装音频工具：

```bash
sudo apt update
sudo apt install -y alsa-utils
```

查看录音设备：

```bash
arecord -l
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/audio-arecord-devices.png" alt="这是 Ubuntu 系统的终端命令执行结果，显示执行 `arecord -l` 命令后，列出了可用的音频捕获硬件设备，内容为：系统当前存在编号为 card 1、名为 MCP01 的 USB 音频设备，对应 device 0，该设备仅有 1 个可用子设备。该图片对应文档中“查询音频设备”部分的“查看录音设备”环节，用于确认录音设备是否正常连接并被系统识别。" style={{ width: '100%' }} />

查看播放设备：

```bash
aplay -l
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/audio-aplay-devices.png" alt="图片展示了在 Ubuntu 系统中使用 `aplay -l` 命令查看播放设备的输出结果。命令执行后，显示了播放硬件设备列表，其中 card 1 为 MCP01，device 0 是 USB Audio，Subdevices为1/1，Subdevice #0 为 subdevice #0。该图片与文档中“查看播放设备”部分内容对应，直观呈现了在 Linux 系统下查询播放设备的具体结果，帮助用户确认音频外设的播放设备信息。" style={{ width: '100%' }} />

## 示例应用

录制 5 秒音频。执行命令后，对着麦克风说一句话：

```bash
mkdir -p /root/rdk_demo/data/outputs/audio
cd /root/rdk_demo/data/outputs/audio
arecord -D plughw:CARD=MCP01,DEV=0 -f S16_LE -r 16000 -c 1 -d 5 test.wav
```

录音结束后，通过扬声器回放：

```bash
aplay -D plughw:CARD=MCP01,DEV=0 test.wav
```

播放录制的音频。

## 常见问题

- **找不到设备**：检查连接，重新执行 `arecord -l` 和 `aplay -l`，确认所需设备出现在对应列表中。
- **提示设备忙**：执行 `fuser -v /dev/snd/*` 查看占用，在原应用中结束录音或播放后重试。
- **回放无声或声音很小**：检查扬声器音量，运行 alsamixer -c MCP01，按实际通道调整音量。
