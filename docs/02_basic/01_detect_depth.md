---
title: "YOLO26l Detect & Depth"
description: "在 RDK S100P 上同时运行 YOLO26l 目标检测和相对深度估计模型。"
sidebar_position: 1
---

# YOLO26l Detect & Depth

---

YOLO26l 目标检测与相对深度估计模型在 RDK S100P 上同时运行。

| 硬件 | 模型 | 效果 |
|-|-|-|
| RDK S100P、USB 摄像头 | Detect 640 × 640 NV12；Depth Lite 768 × 768 | 30 fps 摄像头下实测 30 fps |

## 硬件连接

将兼容的 USB 摄像头接入开发板，默认使用 `/dev/video0`。

USB 摄像头

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/yolo26l-usb-camera.jpg" alt="这张图片展示了一款黑色的USB摄像头，属于该YOLO26l Detect&Depth项目的硬件组成部分，根据文档内容，该摄像头会接入RDK S100P板卡，默认使用设备路径/dev/video0，用于为YOLO26l检测与深度模型提供图像数据，在摄像头接入板卡的步骤中，该摄像头是需要完成连接操作的设备。" style={{ width: '60%' }} />

## 环境准备

在板端终端执行以下命令，安装依赖、创建项目文件夹、获取资源包并创建虚拟环境：

```bash
apt update && apt install -y wget curl python3-venv python3-opencv
mkdir -p /root/rdk_demo "/root/rdk_demo/data/downloads"
cd "/root/rdk_demo/data/downloads"
wget -O s100p_yolo26_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_yolo26_demo.tar.gz &&
tar -xzf s100p_yolo26_demo.tar.gz -C /root/rdk_demo &&
cd /root/rdk_demo/s100p_yolo26_demo
mkdir -p "/root/rdk_demo/data/models/yolo26"
python3 -m venv --system-site-packages "/root/rdk_demo/data/envs/basic"
ln -sfnT "/root/rdk_demo/data/envs/basic" .venv
ln -sfnT "/root/rdk_demo/data/models/yolo26" models
bash setup_yolo26.sh
```

## 案例启动

```bash
cd /root/rdk_demo/s100p_yolo26_demo
bash run_yolo26.sh
```

在 PC 上通过浏览器访问 `http://<板卡IP>:8000/`。

按 `Ctrl-C` 停止。

需要修改摄像头或端口时：

```bash
cd /root/rdk_demo/s100p_yolo26_demo
bash run_yolo26.sh --camera /dev/video2 --port 8080
```

## 效果展示

YOLO26 目标检测与相对深度展示  

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/yolo26l-detect-depth-result.png" alt="这张图片是YOLO26目标检测与相对深度展示的效果页面，上方显示实时视觉的相关指标：帧率为30.1帧/秒，识别到3个目标，总耗时40毫秒。画面左侧是带有摄像头拍摄的实际场景，其中2个被检测出的目标物体被红色方框标注，右侧是对应的相对深度热力图，颜色越偏向红色代表深度值越大，越偏向蓝色则深度值越小，直观呈现出不同物体的相对距离信息，下方还标注了目标检测、深度处理等环节的耗时数据。" style={{ width: '100%' }} />

### 性能参考

**双模型同步推理**：

| 指标 | 均值 |
| --- | --- |
| Detect （含前后处理） | 14.0ms |
| Depth （含前后处理） | 8.3ms |
| 实际帧率 | 30 fps |

## 常见问题

- **相机打不开**：确认设备路径正确，并退出占用它的其他程序。
- **缺少 `hbm_runtime`**：使用包含 RDK S100P BPU 运行库的板卡镜像。
- **网页无画面**：查看启动终端错误，或运行 `curl http://127.0.0.1:8000/healthz`；首帧后应返回 `running`。
