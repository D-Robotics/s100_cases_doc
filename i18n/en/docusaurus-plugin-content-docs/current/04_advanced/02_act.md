---
title: "ACT Dual-Arm Towel Folding"
description: "Run the ACT action model on the RDK S100P to generate action targets from three camera images and dual-arm states, demonstrating the towel folding workflow. Training uses the LeRobot framework, and the model is deployed to the BPU through the D-Robotics OE toolchain."
sidebar_position: 2
---

# ACT Dual-Arm Towel Folding

The ACT action model runs on the RDK S100P, using three camera views and dual-arm states to generate action targets and demonstrate the towel folding process. Training uses the LeRobot framework, and the model is deployed to the BPU through the D-Robotics OE toolchain.

## Result Demo

<video controls width="100%" preload="metadata"><source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-towel-folding-demo.mp4" type="video/mp4" /></video>

## Case Configuration and Workflow

This case targets developers with a background in Linux, Python, and deep learning, and uses RDK OS 4.0.5, which matches OE 3.7.0. Connect the robotic arms and perform zero-position calibration as described by the manufacturer.

| Item | Configuration |
|-|-|
| Development board | RDK S100P, Ubuntu 22.04.5, Python 3.10 |
| Model | ACT / ResNet18, three views, 14-dimensional state/action, K=50 |
| Toolchain | OE 3.7.0, HBDK 4.7.5 |
| Runtime library | HBM Runtime 3.13.6 |
| Service deployment | Inference and control services run on the same board |

**Training and deployment workflow**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/en/act-train-deploy-flow-en.png" alt="The image shows the ACT workflow from demonstration data to running on the board. The training machine first performs training, export, and compilation; the demonstration data is trained with LeRobot ACT to generate a checkpoint, and the two types of HBM, together with the accompanying statistics and ONNX export, then undergo calibration and OE compilation. In the deployment stage, offline verification is first performed on the RDK S100P, then real-time read-only verification, and finally towel folding on the real machine. This figure corresponds to the Training and Deployment Workflow section in the document and visually presents the workflow steps." style={{ width: '100%' }} />

## Hardware and Source Code Preparation

### Hardware List

<table><colgroup><col/><col/><col/></colgroup><thead><tr><th>Device name</th><th>Quantity</th><th>Image</th></tr></thead><tbody><tr><td>RDK S100P development kit</td><td>1</td><td><img className="table-item-image" src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-rdk-s100p-board.png" alt="This image shows the RDK S100P development kit, which is mounted inside a fixed bracket made of transparent acrylic and supported by metal posts. One side of the kit's main board has various interfaces, including a power interface, a video interface, a USB 3.0 interface, and an Ethernet port; the top is equipped with a black heat sink with a cooling fan. The overall structure is neat and orderly, and it is one of the hardware components of the ACT dual-arm towel folding project." /></td></tr><tr><td>AgileX Piper robotic arm and original gripper</td><td>2</td><td><img className="table-item-image" src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-piper-arm.png" alt="The image shows the AgileX Piper robotic arm and its original gripper. The arm body is black with multiple joints, and a gripper is mounted at the end; the gripper is marked with the word “Piper”. A black base is connected below the robotic arm. This image is in the hardware list of the Preparing Hardware and Source Code section of the document, corresponds to the hardware device AgileX Piper robotic arm and original gripper, and visually presents the appearance of the robotic arm used." /></td></tr><tr><td>RealSense D435i</td><td>3</td><td><img className="table-item-image" src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-realsense-d435i.png" alt="The image shows the appearance of the RealSense D435i camera. The camera body is silver, with three lenses on the front: from left to right, an infrared lens, a color lens, and a depth lens, with black protective covers in front of the lenses. This image is in the Obtaining the Toolkit section of the document, used to explain that the RealSense D435i camera is included in the required hardware list when obtaining the training and quantization source code used in this section on the training machine, helping readers understand its appearance so that they can identify it during actual operation." /></td></tr><tr><td>Robotic arm stand</td><td>1</td><td><img className="table-item-image" src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-arm-stand.png" alt="The image shows the robotic arm stand mentioned in the Hardware List section of the document. The stand body is black and L-shaped, with two curved support arms at the bottom and an upright rod connected at the top, with a fixing device at the upper end of the rod. This stand is a hardware device used to support the AgileX Piper robotic arm, echoes the hardware list content such as the AgileX Piper robotic arm and original gripper described in the document, and is an important part of the robotic arm in experiments or applications." /></td></tr><tr><td><a href="https://github.com/HorizonRobotics/RoboOrchardHardware/raw/refs/heads/master/3d_print_assets/d435_wrist_camera_mount.step">Wrist camera 3D-printed part</a></td><td>2</td><td><img className="table-item-image" src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-wrist-camera-mount.png" alt="This is a model diagram of the wrist camera 3D-printed part mentioned in the hardware list of the ACT dual-arm towel folding project; this printed part is a component used to fix the RealSense D435i camera. The model is overall light grayish-white, and its structure includes a flat mounting base with mounting holes, a support section for connecting to the robotic arm, and a curved fixing slot that fits the camera; the base has two round holes for fixing, and the support structure is also provided with mounting holes. This part is a 3D-printed assembly component used to mount and fix the wrist camera." /></td></tr><tr><td><a href="https://github.com/HorizonRobotics/RoboOrchardHardware/raw/refs/heads/master/3d_print_assets/d435_mid_camera_mount(low).step">Head camera 3D-printed part</a></td><td>1</td><td><img className="table-item-image" src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-head-camera-mount.png" alt="This is a 3D model of a 3D-printed bracket, overall grayish-white, consisting of a base, a right-angle support structure, and a top plate with holes. The base is a square flat plate with one circular through hole; the right-angle support structure is a triangular hollow structure that provides reinforcement; the top plate also has two circular through holes. This bracket is a mounting component for the head camera or wrist camera of the ACT dual-arm towel folding project, corresponding to the physical models of the head camera 3D-printed part and wrist camera 3D-printed part listed in the context." /></td></tr></tbody></table>

### Obtaining the Toolkit

Obtain the training and quantization source code used in this section on the training machine:

```bash
mkdir -p "$HOME/rdk_demo/downloads"
cd "$HOME/rdk_demo/downloads"
wget -O s100p_act_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_act_demo.tar.gz
tar -xzf s100p_act_demo.tar.gz -C "$HOME/rdk_demo"
```

## Data Preparation and ACT Training

### Environment Setup

On the training machine, [Conda](https://docs.conda.io/projects/conda/en/stable/user-guide/install/index.html), Git, FFmpeg, and an [NVIDIA driver](https://docs.nvidia.com/cuda/archive/13.0.0/cuda-toolkit-release-notes/) that supports CUDA 13.0 are required.

Run the following commands to create and activate the training environment, obtain LeRobot version 0.6.2 from GitHub through the `train-requirements.txt` manifest, and install the dependencies.

```bash
cd "$HOME/rdk_demo/s100p_act_demo"
conda create -y -n lerobot python=3.12.15 pip
conda activate lerobot
python -m pip install -r server/train-requirements.txt
```

Detailed environment configuration is shown in the table below:

| Item | Configuration |
|-|-|
| Training environment | Python 3.12.15, PyTorch 2.11.0 (CUDA 13.0), LeRobot 0.6.2 |
| OE environment | Python 3.10.22 |
| Training machine | NVIDIA RTX 5090 (32 GB), used for training and quantization compilation in this example |

When training in another terminal, run `conda activate lerobot` first.

### Dataset Format

This example uses the LeRobot v3.0 dataset format. The dataset must be collected by yourself according to the actual deployment environment.

| Content | v2.1 | v3.0 (this example) |
|-|-|-|
| Data and video | Separate file for each episode | Multiple episodes stored together |
| Episode information | `meta/episodes.jsonl`, `meta/episodes_stats.jsonl` | Parquet files under `meta/episodes/` |
| Task information | `meta/tasks.jsonl` | `meta/tasks.parquet` |

If the data is v2.1, run the following command to convert it. If you already have v3.0 data, proceed directly to training preparation. After conversion, the original data gets the `_old` suffix and the new data gets the `_v30` suffix. Before converting, make sure there are no directories with the same names plus the `_old` and `_v30` suffixes at the same level as the dataset; if they exist, determine whether the data has already been converted.

```bash
python -m lerobot.scripts.convert_dataset_v21_to_v30 \
  --repo-id=local/fold_towel --root="$HOME/datasets/fold_towel" --push-to-hub=false
```

After conversion, the v3.0 data is located at `$HOME/datasets/fold_towel`. The `--source` of `prepare_dataset.py` below points to the actual v3.0 data directory. This directory must contain the three video directories `videos/head_cam`, `videos/left_cam`, and `videos/right_cam`.

This example uses 320 episodes, 321870 frames, and 30 Hz. The input fields are `head_cam`, `left_cam`, `right_cam`, `state`, and `action`.

The state and absolute action are both:

```text
[left/J1..J6, left/gripper, right/J1..J6, right/gripper]
```

Joint units are rad; the gripper position 0-1 corresponds to a gripper opening of 0-100 mm.

### Training ACT

The extracted `s100p_act_demo` is used as the resource area, and the created `s100p_act` is used as the workspace.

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

| Training parameter | Value |
|-|-|
| chunk_size / n_action_steps | 50 / 50 |
| steps / batch_size / num_workers | 100000 / 8 / 1 |
| save_freq / seed | 1000 / 1000 |
| W&B | s100p_act_towel, offline by default |

The final artifact is located at `$ACT_ROOT/outputs/train/act-100000/checkpoints/100000/pretrained_model/`. In this example, training 100000 steps on an RTX 5090 (32 GB) takes about 2 hours 36 minutes.

## Model Export, Quantization, and Compilation

Run the following commands on the training machine to create and activate the OE environment:

```bash
conda create -y -n oe python=3.10.22 pip
conda activate oe
```

Download the export tools and OE SDK.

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

Run the following commands to install OE dependencies:

```bash
cd "$HOME/rdk_demo/s100p_act_demo" 
bash server/prepare.sh --oe-deps 

```

### Export ONNX

Use the training checkpoint and remapped dataset from the training stage to export ONNX. The script uses the tools in `src/rdk_LeRobot_tools/` to verify the floating-point output. The `export` configuration parameters are in `configs/bpu_export_config_formal100000.yaml`.

```bash
conda activate lerobot
cd "$HOME/rdk_demo/s100p_act_demo"
python server/model_phase.py export \
  --workspace "$HOME/s100p_act" \
  --checkpoint "$HOME/s100p_act/outputs/train/act-100000/checkpoints/100000/pretrained_model" \
  --dataset "$HOME/s100p_act/data/fold_the_towel_act"
```

The export results are in `export/formal-100000/`. The `BPU_ACTPolicy_VisionEncoder/` and `BPU_ACTPolicy_TransformerLayers/` subdirectories contain the same-named ONNX models and their calibration data; `golden/` stores validation samples.

### Quantization and Compilation

The compilation configuration is in `compile/formal-100000/<submodel>/config.yaml`.

```bash
conda activate oe
cd "$HOME/rdk_demo/s100p_act_demo"
OMP_THREAD_LIMIT=4 python server/model_phase.py compile \
  --input "$HOME/s100p_act/export/formal-100000" \
  --output "$HOME/s100p_act/compile/model"
```

The two HBMs are located in `$HOME/s100p_act/compile/model/`. On an Intel Core i9-14900KF with `jobs=16`, the two submodels take 6 minutes 36 seconds in total from quantization to HBM compilation. The log is as follows:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-quant-compile-log.png" alt="ACT quantization and compilation log: both submodels complete quantization, conversion, and compilation, and all steps return code 0" style={{ width: '100%' }} />

**Final artifacts of quantization and compilation**:

| Final artifact | Function |
|-|-|
| BPU_ACTPolicy_VisionEncoder.hbm | A single vision network processes the three camera images in sequence |
| BPU_ACTPolicy_TransformerLayers.hbm | Takes the state and three sets of features as input, and outputs `[1,50,14]` |
| Accompanying `.npy`, golden samples, deployment description | Normalization, denormalization, and offline verification |

The current packaging corresponds to the 100000-step, K50 model. When changing the network or training interface, adapt the export and runtime configuration accordingly.

Run the following command to transfer the model package to the board:

```bash
# 在训练机执行，将板卡IP替换为实际地址
ssh root@板卡IP 'mkdir -p /root/rdk_demo/data/downloads' &&
scp "$HOME/s100p_act/compile/model.tar.gz" \
  root@板卡IP:/root/rdk_demo/data/downloads/
```

### Quantization Intermediate Artifacts

The intermediate artifacts are shown in the table below:

| File name | Purpose |
|-|-|
| `xxx.onnx` | Floating-point model, used to establish an accuracy baseline. |
| `optimized_float_model.onnx` | Model after floating-point graph optimization, used to check accuracy consistency before and after graph optimization. |
| `calibrated_model.onnx` | Calibrated model, used to check accuracy changes during the calibration stage. |
| `xxx_ptq_model.onnx` | Model after PTQ quantization, used to evaluate quantization accuracy loss. |
| `xxx_quantized_model.bc` | Converted quantized model, used to compile the HBM. |
| `xxx.hbm` | On-board model, used for BPU inference and floating-point comparison. |

When locating accuracy loss, use the same set of observations to compare the floating-point, quantized, and on-board outputs stage by stage, and confirm the stage where the difference first appears.

## Board-Side Deployment and Verification

**On-board runtime architecture**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/en/act-board-architecture-en.png" alt="The image shows the ACT on-board runtime architecture. The RDK S100P is responsible for the inference service and the control service; it receives three camera images (head/left wrist/right wrist) and dual-arm state feedback (joints and gripper), and after preprocessing generates action chunks through ACT, which the control service then consumes at 30 Hz. Finally, USB-CAN transmits the data to the dual arms and grippers, forming a closed loop. This figure is closely related to the context and visually presents the flow and functions of each part of the on-board runtime architecture." style={{ width: '100%' }} />

Download and extract the ACT source package on the board, and extract the trained model files at the same time.

```bash
mkdir -p /root/rdk_demo/data/downloads /root/rdk_demo/data/cache/act/model-prep/source &&
cd /root/rdk_demo/data/downloads &&
wget -O s100p_act_demo.tar.gz https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s100_demo/s100p_act_demo.tar.gz &&
tar -xzf s100p_act_demo.tar.gz -C /root/rdk_demo &&
tar -xzf model.tar.gz --strip-components=1 -C /root/rdk_demo/data/cache/act/model-prep/source
```

The on-board preparation script uses the `hbm_runtime` provided by the matching image and installs the extracted model and supporting files to `/root/rdk_demo/data/models/act/`.

```bash
cd /root/rdk_demo/s100p_act_demo
bash prepare_act.sh
```

### Configuring Devices

Run the following commands to view the devices:

```bash
# 查看 RealSense 相机序列号和 CAN 接口
ls /dev/v4l/by-id/*RealSense*video-index0
ip link show type can

# 按实际can接口名查询 CAN 序列号
udevadm info -q property -p /sys/class/net/can0 | grep '^ID_SERIAL_SHORT='
udevadm info -q property -p /sys/class/net/can1 | grep '^ID_SERIAL_SHORT='

```

**Run results**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-can-device-check.png" alt="The image shows the result after running the commands to view devices while configuring devices on the board. It displays the configuration information of the two CAN interfaces: each CAN has an MTU of 16, qdisc of pfifo_fast, state of DOWN, mode of DEFAULT, group of default, qlen of 10, and link of can. At the end, the values of ID_SERIAL_SHORT are also given, which are 0032002D4148570A20343133 and 002F00224148571320343133 respectively. This image is related to the above content on configuring devices and visually presents the device configuration results." style={{ width: '100%' }} />

The startup script automatically configures both CAN interfaces at 1 Mbps and manages interface up/down, so no manual configuration is needed.

Fill the actual serial numbers into `runtime/hardware-bindings.json`; the figure below shows an example hardware configuration for this case.

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/en/act-hardware-bindings-example-en.png" alt="Example hardware-bindings.json configuration showing the left and right CAN serials, 1 Mbps bitrate, and three camera serials" style={{ width: '100%' }} />

### Read-Only Verification

Run the following command to read camera and CAN feedback and perform BPU inference:

```bash
cd /root/rdk_demo/s100p_act_demo
bash run_readonly.sh --seconds 10
```

## Running the Case

After the read-only verification `status` is `completed`, run the real-machine task:

```bash
cd /root/rdk_demo/s100p_act_demo
bash run_act.sh --seconds 120 --n 30 --ema-alpha 0.08
```

| Parameter | Range | Default | Description |
|-|-|-|-|
| `--seconds` | 10–120 (integer) | 120 | Inference duration in seconds. |
| `--n` | 10–35 (integer) | 30 | Number of action steps used from each prediction; the action rate is 30 Hz. |
| `--ema-alpha` | 0 < α ≤ 1 | 0.08 | Smoothing coefficient for joint targets. Smaller values are smoother; 1 disables EMA smoothing. |

Press `Ctrl+C` to exit.

## Run Results and Performance

Runtime intermediate artifacts and logs are as follows:

| Directory | Purpose |
|-|-|
| `/dev/shm/s100p_act_runtime/` | Created automatically by the launcher; used to store image shared buffers and temporary state. |
| `/root/rdk_demo/data/outputs/act/<run_id>/` | Stores the report, logs, images, and action records of each run. |

### Model Performance Reference

With the floating-point model as the baseline, the on-board HBM accuracy parameters are as follows:

| Replay sample | MAE | MSE | Cosine similarity |
|-|-|-|-|
| `frame-000000` | 0.004142 | 2.9315 × 10⁻⁵ | 0.999988 |
| `frame-160935` | 0.005575 | 8.0616 × 10⁻⁵ | 0.999961 |
| `frame-321869` | 0.002411 | 1.1703 × 10⁻⁵ | 0.999996 |

**Real-machine inference performance**:

| Metric | Mean |
|-|-|
| HBM inference | 68.00 ms |

**Performance statistics chart**:

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s100/act-cpu-bpu-usage.png" alt={"The image shows the CPU and BPU usage of the ACT dual-arm towel folding model during real-machine inference. The upper chart shows CPU usage, based on a total of 100% across 6 cores, with the curve fluctuating between 40% and 60%. The lower chart shows BPU usage, where the curve fluctuates considerably, with peaks close to 60% and a minimum close to 0%, showing an overall periodic pattern. This figure corresponds to the context of the Real-Machine Inference Performance section in the document and visually presents the model's performance during real-machine operation."} style={{ width: '100%' }} />

## FAQ

| Symptom | Action |
|-|-|
| Left/right actions or views do not match | Check the camera, state, and action roles as a set and repeat read-only verification; do not merely swap the outputs |
| Timeout reaching the reference start position | Check joint feedback, the reference pose, and the return path; after eliminating the cause, run `run_act.sh` again. |
| Service version conflict or task not finished | Wait until the current task and its cleanup have finished before starting; do not run old and new ACT entry points in parallel. |
| Insufficient output space | Archive finished records to storage with sufficient capacity, and clean up large copies after verification; do not clear the run directory or delete the mutex lock. |
