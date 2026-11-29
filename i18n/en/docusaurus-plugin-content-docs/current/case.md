---
title: "RDK S100(P) Application Cases Manual"
description: "A collection of typical RDK S100(P) application cases, from basic peripheral integration to on-device AI inference, multimodal interaction, and embodied intelligence."
sidebar_position: 1
---

# RDK S100(P) Application Cases Manual

This manual collects typical application cases for the RDK S100(P) platform, organized by difficulty from basic peripheral integration to on-device AI inference, multimodal interaction, and embodied intelligence—helping you get started quickly and dive deeper step by step.

## Documentation Structure

### 1. Getting Started

Introduces how to connect and use common peripherals, helping you set up the hardware environment and verify basic functionality.

- **[GPIO Interface](/getting_started/gpio)**: Press the button and the terminal prints the event.
- **[I2C Interface](/getting_started/i2c)**: The OLED displays text.
- **[UART Interface](/getting_started/uart)**: Short the receive and transmit pins; the data sent and the data received are identical.
- **[PWM Interface](/getting_started/pwm)**: The servo rotates as the duty cycle changes.
- **[SPI Interface](/getting_started/spi)**: The screen displays animations or images.
- **[USB Interface](/getting_started/usb)**: Capture camera frames and save them.
- **[CAN Interface](/getting_started/can)**: Read GM6020 feedback and run at low speed.
- **[Audio Peripherals](/getting_started/audio)**: Query audio devices, record and play back, and play sample audio.

### 2. Basic Cases

This stage is intended for developers who have mastered basic Linux operations, and lets you experience board deployment of vision and speech models on the RDK S100P.

- **[YOLO26l Detect & Depth](/basic/detect_depth)**: USB camera object detection and relative depth estimation.
- **[Wav2Vec2 ASR](/basic/asr)**: Convert Chinese recordings into text.
- **[KWS](/basic/kws)**: Detect preset Chinese wake words.
- **[Matcha TTS](/basic/tts)**: Synthesize Chinese text into speech and play it.

### 3. Intermediate Cases

On the RDK S100P, try image-text Q&A, text chat, and audio-driven digital humans respectively, and understand the complete pipeline from input to board-side inference to browser display.

- **[Gemma4-E2B VLM](/intermediate/vlm)**: Upload an image or read a single frame from the board-side USB camera, and generate a streaming answer combined with the question.
- **[DeepSeek-R1 7B LLM](/intermediate/llm)**: Ask questions in the browser and choose concise or detailed answer mode.
- **[LiteAvatar Digital Human Talking Head](/intermediate/liteavatar)**: Upload audio, generate a talking-head video of a person, and play or download it.

### 4. Advanced Cases

The advanced stage combines validated models and peripherals into interactive applications, with a focus on module orchestration, audio-visual synchronization, on-device resources, and the interaction experience.

- **[Visual Interactive Digital Human](/advanced/digital_human)**: Combines speech recognition, on-board or cloud question answering, speech synthesis, and LiteAvatar; supports camera keyframes and web interaction.
- **[ACT Dual-Arm Towel Folding](/advanced/act)**: Centers on visual perception, action generation, and robot execution, demonstrating the embodied intelligence application pipeline.
