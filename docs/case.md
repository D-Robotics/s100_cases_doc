---
title: "RDK S100(P) 应用案例手册"
description: "汇总 RDK S100(P) 从基础外设接入到端侧 AI 推理、多模态交互与具身智能的典型应用案例。"
sidebar_position: 1
---

# RDK S100(P) 应用案例手册

本手册汇总 RDK S100(P) 平台典型应用案例，从基础外设接入到端侧 AI 推理，再到多模态交互与具身智能，按难度递进组织，便于快速上手并逐层深入。

## 文档结构

### 1. 入门案例

介绍常用外设的接入与使用方法，帮助完成硬件环境搭建与基础功能验证。

- **[GPIO 接口](/getting_started/gpio)**：按下按钮，终端输出事件。
- **[I2C 接口](/getting_started/i2c)**：OLED 显示文字。
- **[UART 接口](/getting_started/uart)**：短接收发管脚，发送与接收数据一致。
- **[PWM 接口](/getting_started/pwm)**：舵机随占空比变化转动。
- **[SPI 接口](/getting_started/spi)**：屏幕显示动画或图片。
- **[USB 接口](/getting_started/usb)**：采集摄像头画面并保存。
- **[CAN 接口](/getting_started/can)**：读取 GM6020 反馈，低速运行。
- **[音频外设](/getting_started/audio)**：查询音频设备，录音回放并播放示例音频。

### 2. 初阶案例

本阶段面向已掌握 Linux 基本操作的开发者，通过 RDK S100P 体验视觉与语音模型的板端部署。

- **[YOLO26l Detect & Depth](/basic/detect_depth)**：USB 摄像头目标检测与相对深度估计。
- **[Wav2Vec2 ASR](/basic/asr)**：将中文录音转换为文字。
- **[KWS](/basic/kws)**：检测预设中文唤醒词。
- **[Matcha TTS](/basic/tts)**：将中文文本合成为语音并播放。

### 3. 进阶案例

在 RDK S100P 上分别体验图文问答、文本对话和音频驱动数字人，理解输入、板端推理与浏览器展示的完整链路。

- **[Gemma4-E2B VLM](/intermediate/vlm)**：上传图片或读取板端 USB 摄像头单帧，结合问题生成流式回答。
- **[DeepSeek-R1 7B LLM](/intermediate/llm)**：在浏览器中提问，并选择简洁或详解模式回答。
- **[LiteAvatar 数字人口播](/intermediate/liteavatar)**：上传音频，生成人物口播视频并播放或下载。

### 4. 高阶案例

高阶阶段把已验证的模型与外设组合为可交互应用，重点关注模块编排、音画同步、端侧资源和交互体验。

- **[视觉交互数字人](/advanced/digital_human)**：结合语音识别、板端或云端问答、语音合成与 LiteAvatar；支持摄像头关键帧和网页交互。
- **[ACT 双臂叠毛巾](/advanced/act)**：围绕视觉感知、动作生成和机器人执行，展示具身智能应用链路。
