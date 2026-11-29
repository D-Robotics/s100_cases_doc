---
title: "Audio Peripherals"
description: "Connect a microphone and speaker to the development board via USB, query the audio devices, and complete recording playback and sample audio playback."
sidebar_position: 8
---

# Audio Peripherals

Connect a microphone and speaker to the development board via USB, query the audio devices, and perform recording playback and sample audio playback.

All the following commands are executed in the board's terminal.

## Hardware Connection

Connect the microphone and speaker to the board. The following uses the MCP01 as an example; first set the speaker volume to a moderate level.

Microphone and speaker (MCP01)

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/audio-mcp01-device.jpg" alt={"The image shows a Lenovo Thinkplus audio peripheral (MCP01). The device is black with a mesh texture on the surface. In the center of the front is a knob marked with \"+\", \"-\", \"/\", and \"|\", and there is a small hole at the bottom. The word \"thinkplus\" is printed on the bottom of the device. This image appears in the part of the document that introduces the audio peripheral and is closely related to the context. It visually presents the appearance of the audio peripheral, providing a reference for the subsequent installation and use of audio tools."} style={{ width: '50%' }} />

## Device Query

Install the audio tools:

```bash
sudo apt update
sudo apt install -y alsa-utils
```

View recording devices:

```bash
arecord -l
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/audio-arecord-devices.png" alt={"This is the terminal command output on an Ubuntu system. After running the `arecord -l` command, it lists the available audio capture hardware devices. The content is: the system currently has a USB audio device with card number 1 and name MCP01, corresponding to device 0, and the device has only 1 available subdevice. This image corresponds to the \"View recording devices\" step in the \"Query the Audio Devices\" section of the document and is used to confirm whether the recording device is properly connected and recognized by the system."} style={{ width: '100%' }} />

View playback devices:

```bash
aplay -l
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/audio-aplay-devices.png" alt={"The image shows the output of the `aplay -l` command used to view playback devices on an Ubuntu system. After the command is executed, it displays the list of playback hardware devices, where card 1 is MCP01, device 0 is USB Audio, Subdevices is 1/1, and Subdevice #0 is subdevice #0. This image corresponds to the \"View playback devices\" part of the document, visually presenting the specific result of querying playback devices under Linux and helping users confirm the playback device information of the audio peripheral."} style={{ width: '100%' }} />

## Example Application

Record 5 seconds of audio. After running the command, say a sentence into the microphone:

```bash
mkdir -p /root/rdk_demo/data/outputs/audio
cd /root/rdk_demo/data/outputs/audio
arecord -D plughw:CARD=MCP01,DEV=0 -f S16_LE -r 16000 -c 1 -d 5 test.wav
```

After recording, play it back through the speaker:

```bash
aplay -D plughw:CARD=MCP01,DEV=0 test.wav
```

Play the recorded audio.

## FAQ

- **Device not found**: Check the connection, run `arecord -l` and `aplay -l` again, and confirm that the required device appears in the corresponding list.
- **Device busy**: Run `fuser -v /dev/snd/*` to check what is using it, stop recording or playback in the original application, and try again.
- **No sound or very low volume during playback**: Check the speaker volume, run alsamixer -c MCP01, and adjust the volume according to the actual channel.
