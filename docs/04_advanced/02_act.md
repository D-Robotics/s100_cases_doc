---
title: "ACT 双臂叠毛巾"
description: "在 RDK S100P 上运行 ACT 动作模型，利用三路相机图像和双臂状态生成动作目标，演示折叠毛巾。训练使用 LeRobot 框架，模型通过地瓜 OE 工具链部署到 BPU。"
sidebar_position: 2
---

# ACT 双臂叠毛巾

在 RDK S100P 上运行 ACT 动作模型，利用三路相机图像和双臂状态生成动作目标，演示折叠毛巾。训练使用 LeRobot 框架，模型通过 D-Robotics OE 工具链部署到 BPU。

## 效果展示

<video controls width="100%" preload="metadata"><source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-towel-folding-demo.mp4" type="video/mp4" /></video>

## 案例配置与流程

本例面向具备 Linux、Python 和深度学习基础的开发者，使用与 OE 3.7.0 配套的 RDK OS 4.0.5。机械臂须按厂家说明完成接线和零位标定。

| 项目 | 配置 |
|-|-|
| 开发板 | RDK S100P，Ubuntu 22.04.5，Python 3.10 |
| 模型 | ACT / ResNet18，三视角，14 维 state/action，K=50 |
| 工具链 | OE 3.7.0、HBDK 4.7.5 |
| 运行库 | HBM Runtime 3.13.6 |
| 服务分工 | 推理与控制服务运行于同一板卡 |

**训练与部署流程**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-train-deploy-flow.png" alt="图片展示了ACT从示教数据到板端运行的流程。训练机先进行训练、导出与编译，示教数据经LeRobot ACT训练生成checkpoint，两类HBM配套统计量与ONNX导出后进行校准与OE编译。部署环节，先在RDK S100P上离线核验，再进行实时只读验证，最后实机叠毛巾。该图与文档中训练与部署流程部分对应，直观呈现了流程步骤。" style={{ width: '100%' }} />

## 硬件与源码准备

### 硬件清单

<table><colgroup><col/><col/><col/></colgroup><thead><tr><th>设备名称</th><th>数量</th><th>图片</th></tr></thead><tbody><tr><td>RDK S100P 开发套件</td><td>1</td><td><img className="table-item-image" src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-rdk-s100p-board.png" alt="这张图片展示的是RDK S100P开发套件，它被安装在透明亚克力材质的固定支架内，由金属立柱支撑。套件主板的一侧分布着多种接口，包括电源接口、视频接口、USB 3.0接口和网口，顶部配备了带散热风扇的黑色散热片，整体结构规整，是ACT双臂叠毛巾项目的硬件组成部分之一。" /></td></tr><tr><td>松灵 Piper 机械臂及原装夹爪</td><td>2</td><td><img className="table-item-image" src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-piper-arm.png" alt="图片展示的是松灵Piper机械臂及原装夹爪。机械臂主体为黑色，有多个关节，末端装有夹爪，夹爪上标有“Piper”字样。机械臂下方连接着一个黑色底座。该图片位于文档“准备硬件与源码”部分的硬件清单中，对应“松灵Piper机械臂及原装夹爪”这一硬件设备，直观呈现了所用机械臂的外观样式。" /></td></tr><tr><td>RealSense D435i</td><td>3</td><td><img className="table-item-image" src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-realsense-d435i.png" alt="图片展示了RealSense D435i相机的外观。相机主体为银色，正面有三个镜头，从左至右依次为红外镜头、彩色镜头和深度镜头，镜头前有黑色保护盖。该图片位于文档“获取工具包”部分，用于说明在训练机获取本节使用的训练与量化源码时，所需硬件清单中包含的RealSense D435i相机，帮助读者了解其外观，以便在实际操作中辨认。" /></td></tr><tr><td>机械臂支架</td><td>1</td><td><img className="table-item-image" src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-arm-stand.png" alt="图片展示的是文档中“硬件清单”部分提到的机械臂支架。支架主体为黑色，呈L形结构，底部有两处弯曲的支撑臂，顶部连接着一根直立的杆子，杆子上端有固定装置。该支架是用于支撑松灵Piper机械臂的硬件设备，与文档中介绍的松灵Piper机械臂及原装夹爪等硬件清单内容相呼应，是机械臂在实验或应用中的重要组成部分。" /></td></tr><tr><td><a href="https://github.com/HorizonRobotics/RoboOrchardHardware/raw/refs/heads/master/3d_print_assets/d435_wrist_camera_mount.step">腕部相机 3D 打印件</a></td><td>2</td><td><img className="table-item-image" src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-wrist-camera-mount.png" alt="这是ACT双臂叠毛巾项目硬件清单中提及的腕部相机3D打印件的模型图，该打印件是用于固定RealSense D435i相机的部件。模型整体为浅灰白色，结构包含带安装孔的扁平安装底座、用于连接机械臂的支撑部分，以及适配相机的弧形固定槽，底座上设有两个用于固定的圆孔，支撑结构处也配有安装用的孔洞，该部件为3D打印的装配零件，用于实现腕部相机的安装固定。" /></td></tr><tr><td><a href="https://github.com/HorizonRobotics/RoboOrchardHardware/raw/refs/heads/master/3d_print_assets/d435_mid_camera_mount(low).step">头部相机 3D 打印件</a></td><td>1</td><td><img className="table-item-image" src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-head-camera-mount.png" alt="这是一个3D打印支架的三维模型，整体呈灰白色，由底座、直角支撑结构和顶部带孔的平板组成。底座为方形平板，设有一个圆形通孔；直角支撑结构为三角形中空结构，起到加固作用；顶部的平板同样带有两个圆形通孔，该支架是用于ACT双臂叠毛巾项目的头部相机或腕部相机的安装部件，对应上下文里列出的头部相机3D打印件、腕部相机3D打印件的实物模型。" /></td></tr></tbody></table>

### 获取工具包

在训练机获取本节使用的训练与量化源码：

```bash
mkdir -p "$HOME/rdk_demo/downloads"
cd "$HOME/rdk_demo/downloads"
wget -O s100p_act_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_act_demo.tar.gz
tar -xzf s100p_act_demo.tar.gz -C "$HOME/rdk_demo"
```

## 数据准备与 ACT 训练

### 环境准备

在训练机上，需具备 [Conda](https://docs.conda.io/projects/conda/en/stable/user-guide/install/index.html)、Git、FFmpeg 和支持 CUDA 13.0 的 [NVIDIA 驱动](https://docs.nvidia.com/cuda/archive/13.0.0/cuda-toolkit-release-notes/)。

执行以下命令，创建并激活训练环境，通过 `train-requirements.txt` 清单从 GitHub 获取 0.6.2 版本的 LeRobot 并安装依赖。

```bash
cd "$HOME/rdk_demo/s100p_act_demo"
conda create -y -n lerobot python=3.12.15 pip
conda activate lerobot
python -m pip install -r server/train-requirements.txt
```

环境的详细配置见下表：

| 项目 | 配置 |
|-|-|
| 训练环境 | Python 3.12.15、PyTorch 2.11.0（CUDA 13.0）、LeRobot 0.6.2 |
| OE 环境 | Python 3.10.22 |
| 训练机 | NVIDIA RTX 5090（32 GB），用于本例训练和量化编译 |

另开终端训练时，先执行 `conda activate lerobot`。

### 数据集格式

本例使用 LeRobot v3.0 数据集格式。数据集需根据实际部署环境自行采集。

| 内容 | v2.1 | v3.0（本例） |
|-|-|-|
| 数据与视频 | 每个 episode 独立文件 | 多个 episode 合并存储 |
| episode 信息 | `meta/episodes.jsonl`、`meta/episodes_stats.jsonl` | `meta/episodes/` 下的 Parquet 文件 |
| 任务信息 | `meta/tasks.jsonl` | `meta/tasks.parquet` |

如为 v2.1，执行以下命令转换数据。已有 v3.0 数据可直接进入训练准备。转换完成后原数据会加上 `_old` 后缀，新数据会加上 `_v30` 后缀。转换前请确认数据集同级目录中没有同名的 `_old` 和 `_v30` 后缀目录；若存在，需确认数据是否已经转换过。

```bash
python -m lerobot.scripts.convert_dataset_v21_to_v30 \
  --repo-id=local/fold_towel --root="$HOME/datasets/fold_towel" --push-to-hub=false
```

转换后，v3.0 数据位于 `$HOME/datasets/fold_towel`。下方 `prepare_dataset.py` 的 `--source` 指向实际的 v3.0 数据目录。该目录下需包含三路视频目录 `videos/head_cam`、`videos/left_cam` 和 `videos/right_cam`。

本例使用 320 条 episode、321870 帧、30 Hz。输入字段为 `head_cam`、`left_cam`、`right_cam`、`state` 和 `action`。

状态和绝对动作均为：

```text
[left/J1..J6, left/gripper, right/J1..J6, right/gripper]
```

关节单位为 rad；夹爪部位 0-1 对应夹爪开合 0-100 mm。

### 训练 ACT

以下将解压的 `s100p_act_demo` 作为资源区，将创建的 `s100p_act` 作为工作区。

```bash
cd "$HOME/rdk_demo/s100p_act_demo"
export ACT_ROOT="$HOME/s100p_act"
export WANDB_MODE=offline
# 数据集处理，主要对键名称进行重映射
python server/prepare_dataset.py --source "$HOME/datasets/fold_towel" --output "$ACT_ROOT/data/fold_the_towel_act"
#训练脚本
lerobot-train \
  --dataset.repo_id=D-Robotics/fold_the_towel_remap_v3 \
  --dataset.root="$ACT_ROOT/data/fold_the_towel_act" \
  --policy.type=act --policy.device=cuda \
  --policy.chunk_size=50 --policy.n_action_steps=50 --policy.push_to_hub=false \
  --output_dir="$ACT_ROOT/outputs/train/act-100000" --job_name=s100p_act_towel \
  --seed=1000 --batch_size=8 --num_workers=1 --steps=100000 \
  --save_freq=1000 --log_freq=100 --env_eval_freq=0 \
  --wandb.enable=true --wandb.project=s100p_act_towel
```

| 训练参数 | 值 |
|-|-|
| chunk_size / n_action_steps | 50 / 50 |
| steps / batch_size / num_workers | 100000 / 8 / 1 |
| save_freq / seed | 1000 / 1000 |
| W&B | s100p_act_towel，默认 offline |

最终产物位于 `$ACT_ROOT/outputs/train/act-100000/checkpoints/100000/pretrained_model/`。本例在 RTX 5090（32 GB）上，训练 100000 步耗时约 2 小时 36 分钟。

## 模型导出、量化与编译

在训练机执行以下命令，创建并激活 OE 环境：

```bash
conda create -y -n oe python=3.10.22 pip
conda activate oe
```

下载导出工具和 OE SDK。

```bash
cd "$HOME/s100p_act"
mkdir -p src downloads compile/oe-sdk tmp
git clone https://github.com/D-Robotics/rdk_LeRobot_tools.git src/rdk_LeRobot_tools
git -C src/rdk_LeRobot_tools checkout 09ef9cbb6b81b40f35933de05878f61e902f9bef #固定工具版本

wget -O downloads/oe-package-3.7.0-s100-s600.tgz \
  https://d-robotics-aitoolchain.oss-cn-beijing.aliyuncs.com/oe/3.7.0/oe-package-3.7.0-s100-s600.tgz
tar -xzf downloads/oe-package-3.7.0-s100-s600.tgz \
  -C compile/oe-sdk ./drobotics_s100_s600_open_explorer_v3.7.0/package/host
```

执行以下命令安装 OE 依赖：

```bash
cd "$HOME/rdk_demo/s100p_act_demo" 
bash server/prepare.sh --oe-deps 

```

### 导出 ONNX

使用训练阶段的检查点和重映射后的数据集导出 ONNX。脚本调用工作区 `src/rdk_LeRobot_tools/` 的工具验证浮点输出。`export` 的配置参数位于工作区 `configs/bpu_export_config_formal100000.yaml`。

```bash
conda activate lerobot
cd "$HOME/rdk_demo/s100p_act_demo"
python server/model_phase.py export \
  --workspace "$HOME/s100p_act" \
  --checkpoint "$HOME/s100p_act/outputs/train/act-100000/checkpoints/100000/pretrained_model" \
  --dataset "$HOME/s100p_act/data/fold_the_towel_act"
```

导出结果位于工作区的 `export/formal-100000/`，子目录 `BPU_ACTPolicy_VisionEncoder/` 和 `BPU_ACTPolicy_TransformerLayers/` 分别存放同名 ONNX 模型和对应的校准数据；`golden/` 保存验证样本。

### 量化编译

编译配置位于工作区的 `compile/formal-100000/<子模型名>/config.yaml`。

```bash
conda activate oe
cd "$HOME/rdk_demo/s100p_act_demo"
OMP_THREAD_LIMIT=4 python server/model_phase.py compile \
  --input "$HOME/s100p_act/export/formal-100000" \
  --output "$HOME/s100p_act/compile/model"
```

两个 HBM 位于 `$HOME/s100p_act/compile/model/`。本例在 Intel Core i9-14900KF 上配置 `jobs=16`，两个子模型从量化开始到 HBM 编译完成共耗时 6 分 36 秒，日志如下：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-quant-compile-log.png" alt="ACT 量化编译日志：两个子模型依次完成量化、转换和编译，所有步骤返回码为 0" style={{ width: '100%' }} />

**量化编译的最终产物**：

| 最终产物 | 功能 |
|-|-|
| BPU_ACTPolicy_VisionEncoder.hbm | 同一视觉网络依次处理三路图像 |
| BPU_ACTPolicy_TransformerLayers.hbm | 输入状态和三路特征，输出 `[1,50,14]` |
| 配套 `.npy`、golden 样本、部署描述 | 归一化、反归一化与离线核验 |

当前封装对应 100000 步、K50 模型。改变网络或训练接口时应同步适配导出与运行配置。

运行以下命令，将模型包传至板端：

```bash
# 在训练机执行，将板卡IP替换为实际地址
ssh root@板卡IP 'mkdir -p /root/rdk_demo/data/downloads' &&
scp "$HOME/s100p_act/compile/model.tar.gz" \
  root@板卡IP:/root/rdk_demo/data/downloads/
```

### 量化中间产物

中间产物如下表：

| 文件名 | 作用 |
|-|-|
| `xxx.onnx` | 浮点模型，用于建立精度基线。 |
| `optimized_float_model.onnx` | 浮点图优化后的模型，用于检查图优化前后的精度一致性。 |
| `calibrated_model.onnx` | 校准后的模型，用于检查校准阶段的精度变化。 |
| `xxx_ptq_model.onnx` | ptq 量化后的模型，用于评估量化精度损失。 |
| `xxx_quantized_model.bc` | 转换后的量化模型，用于编译 HBM。 |
| `xxx.hbm` | 板端模型，用于 BPU 推理及浮点对照。 |

定位精度损失时，使用同一组观测逐段比较浮点、量化和板端输出，确认差异首次出现的阶段。

## 板端部署与验证

**板端运行架构**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-board-architecture.png" alt="图片展示了ACT板端运行架构。RDK S100P负责推理服务与控制服务，接收三路相机图像（顶部/左腕/右腕）及双臂状态反馈（关节与夹爪），经预处理后通过ACT生成动作块，再由控制服务按30 Hz消费动作目标。最后，USB - CAN将数据传输至双臂与夹爪，形成闭环。该图与上下文紧密相关，直观呈现了板端运行架构的流程与各部分功能。" style={{ width: '100%' }} />

在板端下载并解压 ACT 源码包，同时解压训练好的模型文件。

```bash
mkdir -p /root/rdk_demo/data/downloads /root/rdk_demo/data/cache/act/model-prep/source &&
cd /root/rdk_demo/data/downloads &&
wget -O s100p_act_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_act_demo.tar.gz &&
tar -xzf s100p_act_demo.tar.gz -C /root/rdk_demo &&
tar -xzf model.tar.gz --strip-components=1 -C /root/rdk_demo/data/cache/act/model-prep/source
```

板端准备脚本使用匹配镜像的 `hbm_runtime`，将解压的模型和配套文件安装到 `/root/rdk_demo/data/models/act/`。

```bash
cd /root/rdk_demo/s100p_act_demo
bash prepare_act.sh
```

### 配置设备

执行以下命令查看设备：

```bash
# 查看 RealSense 相机序列号和 CAN 接口
ls /dev/v4l/by-id/*RealSense*video-index0
ip link show type can

# 按实际can接口名查询 CAN 序列号
udevadm info -q property -p /sys/class/net/can0 | grep '^ID_SERIAL_SHORT='
udevadm info -q property -p /sys/class/net/can1 | grep '^ID_SERIAL_SHORT='

```

**运行结果**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-can-device-check.png" alt="图片展示的是在板端配置设备时运行命令查看设备后的结果。显示了两路CAN的配置信息，每路CAN的MTU为16，qdisc为pfifo_fast，state为DOWN，mode为DEFAULT，group为default，qlen为10，link为can。最后还给出了ID_SERIAL_SHORT的值，分别为0032002D4148570A20343133和002F00224148571320343133。该图片与上文配置设备的内容相关，直观呈现了设备配置结果。" style={{ width: '100%' }} />

启动脚本会自动将两路 CAN 配置为 1 Mbps，并管理接口启停，无需手动配置。

将实际序列号填入 `runtime/hardware-bindings.json`，下图为本案例的硬件配置示例。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-hardware-bindings-example.png" alt="runtime/hardware-bindings.json 硬件配置示例，包含左右 CAN 序列号、1 Mbps 波特率和三路相机序列号" style={{ width: '100%' }} />

### 只读验证

执行以下命令，读取相机和 CAN 反馈并执行 BPU 推理：

```bash
cd /root/rdk_demo/s100p_act_demo
bash run_readonly.sh --seconds 10
```

## 运行案例

只读验证的 `status` 为 `completed` 后，执行实机任务：

```bash
cd /root/rdk_demo/s100p_act_demo
bash run_act.sh --seconds 120 --n 30 --ema-alpha 0.08
```

| 参数 | 范围 | 默认值 | 作用 |
|-|-|-|-|
| `--seconds` | 10～120（整数） | 120 | 设置推理时长，单位为秒。 |
| `--n` | 10～35（整数） | 30 | 每次预测采用的动作步数，动作频率为 30 Hz。 |
| `--ema-alpha` | 0 < α ≤ 1 | 0.08 | 关节目标的平滑系数。值越小越平滑，1 表示关闭 EMA 平滑。 |

按 `Ctrl+C` 退出。

## 运行结果与性能

运行中间产物与日志如下：

| 目录 | 用途 |
|-|-|
| `/dev/shm/s100p_act_runtime/` | 启动器自动创建，用于存放图像共享缓冲与临时状态。 |
| `/root/rdk_demo/data/outputs/act/<run_id>/` | 保存每轮的报告、日志、图像及动作记录。 |

### 模型性能参考

以浮点模型为基准，板端 HBM 精度参数如下：

| 回放样本 | MAE | MSE | 余弦相似度 |
|-|-|-|-|
| `frame-000000` | 0.004142 | 2.9315 × 10⁻⁵ | 0.999988 |
| `frame-160935` | 0.005575 | 8.0616 × 10⁻⁵ | 0.999961 |
| `frame-321869` | 0.002411 | 1.1703 × 10⁻⁵ | 0.999996 |

**实机推理性能**：

| 指标 | 均值 |
|-|-|
| HBM 推理 | 68.00 ms |

**性能统计图**：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-cpu-bpu-usage.png" alt="图片展示了ACT双臂叠毛巾模型在实机推理时的CPU与BPU占用情况。上图是CPU占用情况，以6核合计100%为基准，曲线波动在40% - 60%之间。下图是BPU占用情况，曲线波动较大，峰值接近60%，最低值接近0%，整体呈现周期性变化。该图与文档中“实机推理性能”部分上下文对应，直观呈现了模型在实机运行时的性能表现。" style={{ width: '100%' }} />

## 常见问题

| 现象 | 处理 |
|-|-|
| 左右动作或视角不符 | 成套核对相机、状态与动作角色，重新只读，不仅交换输出 |
| 参考起点到位超时 | 检查关节反馈、参考姿态及回程路径，排除原因后重新运行 `run_act.sh`。 |
| 服务版本冲突或任务未结束 | 等待当前任务及收尾结束后再启动；不要并行运行新旧 ACT 入口。 |
| 输出空间不足 | 将已结束的记录归档到容量足够的存储，核验后清理大副本；不要清空运行目录或删除互斥锁。 |
