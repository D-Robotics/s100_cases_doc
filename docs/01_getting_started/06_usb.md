---
title: "USB 接口"
description: "USB 摄像头为视觉应用提供图像输入。在 RDK S100 板端运行预置的摄像头程序，采集并保存图像，完成从设备接入到图像获取的基础流程。"
sidebar_position: 6
---

# USB 接口

USB 摄像头为视觉应用提供图像输入。在 RDK S100 板端运行预置的摄像头程序，采集并保存图像，完成从设备接入到图像获取的基础流程。

## 硬件连接

| 设备 | 连接方式 |
|-|-|
| USB 摄像头 | USB  |

## 使用方法

进入预置示例目录并运行：

```bash
cd /app/pydev_demo/09_usb_camera_sample
python3 usb_camera_snap.py
```

## 效果展示

USB 摄像头画面示意。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/usb-camera-preview.jpg" alt="图片展示了USB摄像头画面示意。画面中显示了室内环境，有办公桌、椅子、显示器等物品，桌上有水杯、文件等物品。画面右下角有代码信息，显示了坐标、颜色值等数据。画面左下角有终端窗口，显示了运行USB摄像头程序的命令及部分代码。该图片与文档中“查看结果”部分对应，直观呈现了USB摄像头采集并保存图像后的画面效果。" style={{ width: '100%' }} />
