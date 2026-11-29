---
title: "DeepSeek-R1 7B LLM"
description: "在 RDK S100P 上运行 DeepSeek-R1-Distill-Qwen-7B，通过 PC 浏览器进行流式问答和多轮对话，支持简洁回答和详细讲解两种模式。"
sidebar_position: 2
---

# DeepSeek-R1 7B LLM

DeepSeek-R1-Distill-Qwen-7B 运行在 RDK S100P 上，通过 PC 浏览器进行流式问答和多轮对话，支持简洁回答和详细讲解两种模式。

## 环境准备

先停止其他大模型服务。首次部署时建议根分区至少保留 12 GiB 可用空间，普通可用内存不少于 6 GiB。

首次运行前，将 ION 配置设为 `bpu_first`，为 BPU 分配更多内存：

```bash
sudo /usr/hobot/bin/hb_switch_ion.sh bpu_first
```

配置成功后重启开发板。

## 资源下载

执行以下命令，创建项目目录并获取资源包与模型文件：

```bash
mkdir -p /root/rdk_demo "/root/rdk_demo/data/downloads"
cd "/root/rdk_demo/data/downloads"
wget -O s100p_deepseek_r1_7b_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_deepseek_r1_7b_demo.tar.gz &&
tar -xzf s100p_deepseek_r1_7b_demo.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100p_deepseek_r1_7b_demo
```

执行以下命令准备运行资源：

```bash
cd /root/rdk_demo/s100p_deepseek_r1_7b_demo
bash setup.sh
```

脚本会检查空间、内存与 ION，获取配套 SDK、固定版本服务及 7B 模型，并编译中文流式解码。

## 案例启动

执行以下命令：

```bash
cd /root/rdk_demo/s100p_deepseek_r1_7b_demo
bash run.sh
```

等待模型加载并出现 DeepSeek service ready 后，在 PC 浏览器中打开以下地址：

```text
http://<板卡IP>:8002/
```

## 效果展示

网页逐步显示回答，并在底部显示首字耗时与总耗时。

**对话界面与回答示例**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/deepseek-r1-web-chat.jpg" alt="该图片是DeepSeek-R1 7B模型的对话交互界面，界面上方提示框显示请求“介绍一下深圳这个城市的历史以及发展过程”，输入框默认选中“流式模式”，界面还呈现了与深圳相关的内容模块，包括深圳的发展历程和基础设施与城市建设等信息，右下角配有发送请求的提交按钮，整体是用于展示模型对话效果的交互页面，对应文档中“对话界面与回答示例”的相关内容，呈现出网页逐步生成回答的前置交互状态。" style={{ width: '100%' }} />

回答长度与所选模式会改变总耗时。

体验结束后，在案例目录执行 `bash stop.sh` 停止服务。

### 性能参考

| 指标 | 均值 |
| --- | --- |
| TTFT | 540.45 ms |
| TPS | 6.72 |

**BPU 资源占用**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/deepseek-r1-bpu-usage.png" alt="这张图表展示了DeepSeek-R1 7B LLM运行过程中的BPU资源占用情况，横轴为时间，单位是秒，范围从0到40秒，纵轴为BPU占用百分比，范围在0到100%之间。图表中的绿色折线呈现出明显的波动状态，大部分时间BPU占用维持在80%到100%的区间，仅在0秒左右、5秒附近、10秒附近、25秒左右以及35秒附近出现较大幅度的下降，最低值接近10%。这一BPU资源占用的相关数据，是文档中性能参考部分关于该大语言模型运行时硬件资源消耗的直观呈现。" style={{ width: '100%' }} />

## 常见问题

- setup.sh 提示空间、内存或 ION 不足：按提示核对本页前置条件后重新运行；不要删除仍需使用的模型。
- 页面无法打开：板端执行 `curl -fsS http://127.0.0.1:8002/health`。失败时查看 `/root/rdk_demo/data/outputs/deepseek_r1_7b/logs/` 下的 `oellm-server.log` 和 `gateway.log`，成功时检查 PC 网络与端口。
- 回答过长或提示未完成：缩短问题、减少历史，或使用简洁模式重新提问。
- 模型准备失败时，查看 `bash setup.sh` 的输出。准备脚本会检查模型文件大小。
