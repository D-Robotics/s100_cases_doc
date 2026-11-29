---
title: "DeepSeek-R1 7B LLM"
description: "Run DeepSeek-R1-Distill-Qwen-7B on the RDK S100P for streaming Q&A and multi-turn conversation in a PC browser, with concise and detailed answer modes."
sidebar_position: 2
---

# DeepSeek-R1 7B LLM

DeepSeek-R1-Distill-Qwen-7B runs on the RDK S100P, performing streaming Q&A and multi-turn conversation through a PC browser. It supports two modes: concise answers and detailed explanations.

## Environment Setup

First stop other large-model services. For the first deployment, it is recommended that the root partition has at least 12 GiB available and general available memory is no less than 6 GiB.

Before the first run, set the ION configuration to `bpu_first` to allocate more memory to the BPU:

```bash
sudo /usr/hobot/bin/hb_switch_ion.sh bpu_first
```

After the configuration succeeds, restart the board.

## Resource Download

Run the following commands to create the project directory and obtain the resource package and model files:

```bash
mkdir -p /root/rdk_demo "/root/rdk_demo/data/downloads"
cd "/root/rdk_demo/data/downloads"
wget -O s100p_deepseek_r1_7b_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_deepseek_r1_7b_demo.tar.gz &&
tar -xzf s100p_deepseek_r1_7b_demo.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100p_deepseek_r1_7b_demo
```

Run the following commands to prepare the runtime resources:

```bash
cd /root/rdk_demo/s100p_deepseek_r1_7b_demo
bash setup.sh
```

The script checks space, memory, and ION, obtains the matching SDK, the fixed-version service, and the 7B model, and builds the Chinese streaming decoder.

## Launch the Case

Run the following commands:

```bash
cd /root/rdk_demo/s100p_deepseek_r1_7b_demo
bash run.sh
```

Wait for the model to load until DeepSeek service ready appears, then open the following address in a PC browser:

```text
http://<板卡IP>:8002/
```

## Result Demo

The web page displays the answer step by step and shows the time to first token and the total time at the bottom.

**Chat interface and answer example**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/deepseek-r1-web-chat.jpg" alt={"This image is the chat interaction interface of the DeepSeek-R1 7B model. At the top of the interface, a prompt box shows the request “Introduce the history and development process of the city of Shenzhen”; the input box has “Streaming mode” selected by default; the interface also presents content modules related to Shenzhen, including Shenzhen's development history and infrastructure and urban construction; in the lower right corner there is a submit button for sending the request. Overall, it is an interactive page used to demonstrate the model's chat effect, corresponding to the “Chat interface and answer example” content in the document, showing the pre-interaction state before the web page gradually generates the answer."} style={{ width: '100%' }} />

The answer length and the selected mode change the total time.

After the trial, run `bash stop.sh` in the case directory to stop the service.

### Performance Reference

| Metric | Mean |
| --- | --- |
| TTFT | 540.45 ms |
| TPS | 6.72 |

**BPU resource usage**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/deepseek-r1-bpu-usage.png" alt="This chart shows the BPU resource usage during the operation of DeepSeek-R1 7B LLM. The horizontal axis is time, in seconds, ranging from 0 to 40 seconds, and the vertical axis is the BPU usage percentage, ranging from 0 to 100%. The green line in the chart shows obvious fluctuations; most of the time BPU usage stays in the 80% to 100% range, with relatively large drops only around 0 seconds, near 5 seconds, near 10 seconds, around 25 seconds, and near 35 seconds, where the lowest value approaches 10%. These BPU resource usage data are an intuitive presentation of the hardware resource consumption of the large language model at runtime in the performance reference section of the document." style={{ width: '100%' }} />

## FAQ

- setup.sh reports insufficient space, memory, or ION: check the prerequisites on this page as prompted and run it again; do not delete models that are still in use.
- Page cannot be opened: on the board, run `curl -fsS http://127.0.0.1:8002/health`. On failure, check `/root/rdk_demo/data/outputs/deepseek_r1_7b/logs/` for `oellm-server.log` and `gateway.log`; on success, check the PC network and port.
- Answer too long or prompt not completed: shorten the question, reduce the history, or ask again in concise mode.
- If model preparation fails, check the output of `bash setup.sh`. The setup script checks the model file size.
