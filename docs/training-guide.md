
# 🎯 训练指南

> 作者：巫伟鑫 | 更新时间：2024.08
>
> 本文档详细记录了 YOLO11m 道路场景检测的训练流程，包括环境配置、数据集准备、参数调优等内容。都是我自己踩坑踩出来的经验，希望能帮到正在入门的同学。

---

## 目录

1. [环境配置](#1-环境配置)
2. [数据集准备](#2-数据集准备)
3. [配置文件说明](#3-配置文件说明)
4. [开始训练](#4-开始训练)
5. [参数调优经验](#5-参数调优经验)
6. [常见问题](#6-常见问题)

---

## 1. 环境配置

### 1.1 硬件要求

| 项目 | 最低配置 | 推荐配置 |
|:----:|:--------:|:--------:|
| GPU | GTX 1060 6G | RTX 3060 12G 及以上 |
| 内存 | 8GB | 16GB+ |
| 硬盘 | 50GB 可用空间 | 100GB+ SSD |
| CPU | i5 及以上 | i7 / Ryzen 7 |

> 💡 显存是最关键的。batch size 8 需要约 6GB 显存，batch size 16 需要约 10GB 显存。如果显存不够，可以减小 batch size 或降低输入分辨率。

### 1.2 软件环境

#### 推荐版本组合（亲测可用）

| 软件 | 版本 | 说明 |
|:----:|:----:|------|
| Python | 3.10 | 兼容性最好 |
| PyTorch | 2.1.0 | 稳定版 |
| CUDA | 11.8 | 和 PyTorch 2.1 匹配 |
| cuDNN | 8.9.0 | 对应 CUDA 11.8 |
| Ultralytics | 8.2.x | YOLO11 支持的版本 |

#### 详细安装步骤

```bash
# 1. 创建虚拟环境（推荐用 conda）
conda create -n yolo11 python=3.10 -y
conda activate yolo11

# 2. 安装 PyTorch（去官网 https://pytorch.org/ 找对应命令）
# 这里以 CUDA 11.8 为例
pip install torch==2.1.0 torchvision==0.16.0 torchaudio==2.1.0 --index-url https://download.pytorch.org/whl/cu118

# 3. 验证 GPU 是否可用
python -c "import torch; print('CUDA available:', torch.cuda.is_available()); print('CUDA version:', torch.version.cuda)"

# 4. 安装 ultralytics
pip install ultralytics==8.2.0

# 5. 验证安装
yolo checks
```

### 1.3 我踩过的坑

**坑 1：`torch.cuda.is_available()` 返回 False**
- 原因：PyTorch 版本和 CUDA 版本不匹配，或者装成了 CPU 版本
- 解决：卸载干净后，去 PyTorch 官网复制对应系统/CUDA 版本的安装命令
- 检查：`pip list | grep torch` 看看后面有没有 `+cu118` 之类的后缀

**坑 2：CUDA out of memory**
- 原因：batch size 太大，或者图片尺寸太大
- 解决：减小 batch size，或者减小 imgsz，或者用梯度累积
- 小技巧：训练时用 `nvidia-smi` 监控显存使用情况

**坑 3：Windows 上多进程报错**
- 原因：Windows 不支持 fork，dataloader 的 num_workers 要设为 0
- 解决：训练时加 `--workers 0` 参数，或者在代码里判断系统

---

## 2. 数据集准备

### 2.1 数据集目录结构

YOLO 格式的数据集结构如下：

```
dataset/
├── images/
│   ├── train/          # 训练集图片
│   │   ├── img_001.jpg
│   │   ├── img_002.jpg
│   │   └── ...
│   ├── val/            # 验证集图片
│   │   ├── img_101.jpg
│   │   └── ...
│   └── test/           # 测试集图片（可选）
│       └── ...
└── labels/
    ├── train/          # 训练集标签
    │   ├── img_001.txt
    │   ├── img_002.txt
    │   └── ...
    ├── val/            # 验证集标签
    │   ├── img_101.txt
    │   └── ...
    └── test/           # 测试集标签（可选）
        └── ...
```

### 2.2 标签格式

YOLO 格式的标签是纯文本文件，每张图片对应一个 .txt 文件，文件名和图片名一致。

每行格式：
```
class_id x_center y_center width height
```

注意：
- `class_id` 是类别编号，从 0 开始
- `x_center`, `y_center`, `width`, `height` 都是**相对于图片宽高的归一化值**（0~1 之间）
- 一行一个目标

示例（img_001.txt）：
```
0 0.512 0.634 0.085 0.210
1 0.234 0.456 0.156 0.123
1 0.789 0.512 0.180 0.145
```

### 2.3 数据标注工具推荐

- **LabelImg**：轻量级，操作简单，适合个人项目
- **LabelStudio**：功能强大，支持多种标注类型，Web 界面
- **CVAT**：团队协作首选，功能最全

### 2.4 数据集划分

推荐比例：
- 训练集（train）：70%~80%
- 验证集（val）：10%~20%
- 测试集（test）：10%（可选）

注意事项：
- 一定要随机打乱再划分，不能按文件名顺序划分
- 保证训练集和验证集的类别分布一致
- 同一场景的连续帧不要同时出现在训练集和验证集中（避免数据泄露）

一个简单的 Python 划分脚本示例：
```python
import os
import random
import shutil

# 设置随机种子保证可复现
random.seed(42)

img_dir = 'data/images'
label_dir = 'data/labels'
train_ratio = 0.8

# 获取所有图片文件名（不含后缀）
imgs = [f.split('.')[0] for f in os.listdir(img_dir) if f.endswith('.jpg')]
random.shuffle(imgs)

train_size = int(len(imgs) * train_ratio)
train_imgs = imgs[:train_size]
val_imgs = imgs[train_size:]

# 复制文件到对应目录
# ... 具体实现略
```

### 2.5 数据增强策略

我训练时用的数据增强配置（效果比较好的组合）：

| 增强方式 | 概率/参数 | 说明 |
|:--------:|:---------:|------|
| 水平翻转 | 0.5 | 道路场景很适合 |
| Mosaic | 1.0 | 四张图拼接，大幅提升小目标检测 |
| MixUp | 0.1 | 混合两张图，提高泛化能力 |
| CopyPaste | 0.1 | 复制粘贴目标，增加小目标数量 |
| 随机缩放 | ±10% | 多尺度训练 |
| 颜色抖动 | 亮度 0.2，对比度 0.2 | 模拟不同光照条件 |

> ⚠️ 注意：训练的最后 10~20 个 epoch 可以关闭 Mosaic，有助于模型最终收敛和精度提升。

---

## 3. 配置文件说明

### 3.1 数据集配置（data.yaml）

示例文件见 [config/data.yaml](../config/data.yaml)

```yaml
# 数据集根目录（绝对路径或相对路径）
path: ../dataset/road_person_car

# 训练集和验证集图片路径（相对于 path）
train: images/train
val: images/val
test: images/test  # 可选

# 类别数量
nc: 6

# 类别名称，顺序和编号对应
names:
  0: person
  1: car
  2: truck
  3: bus
  4: motorcycle
  5: bicycle
```

### 3.2 超参数配置（hyp.yaml）

示例文件见 [config/hyp.yaml](../config/hyp.yaml)

我训练时用的超参数，是在默认基础上调过的：

```yaml
# 优化器参数
lr0: 0.01          # 初始学习率
lrf: 0.01          # 最终学习率 = lr0 * lrf
momentum: 0.937    # SGD 动量
weight_decay: 0.0005  # 权重衰减

# 损失函数权重
box: 7.5           # 框回归损失权重
cls: 0.5           # 分类损失权重
dfl: 1.5           # DFL 损失权重（YOLOv8+才有）

# 数据增强
hsv_h: 0.015       # 色调变化
hsv_s: 0.7         # 饱和度变化
hsv_v: 0.4         # 亮度变化
degrees: 0.0       # 旋转角度
translate: 0.1     # 平移
scale: 0.5         # 缩放
shear: 0.0         # 剪切
perspective: 0.0   # 透视变换
flipud: 0.0        # 上下翻转概率
fliplr: 0.5        # 左右翻转概率
mosaic: 1.0        # Mosaic 增强概率
mixup: 0.1         # MixUp 概率
copy_paste: 0.1    # CopyPaste 概率
```

---

## 4. 开始训练

### 4.1 基础训练命令

```bash
# 方式一：命令行直接调用（推荐，最简单）
yolo train model=yolo11m.pt data=config/data.yaml epochs=100 imgsz=640 batch=16

# 方式二：用 Python 脚本
python train.py --data config/data.yaml --weights yolov11m.pt --epochs 100 --batch-size 16 --imgsz 640

# 方式三：Python API 调用
from ultralytics import YOLO
model = YOLO('yolo11m.pt')
results = model.train(data='config/data.yaml', epochs=100, imgsz=640, batch=16)
```

### 4.2 两阶段训练策略（推荐）

我用这个策略 mAP 涨了 2% 左右：

**阶段一：冻结 backbone，训练 head**
```bash
yolo train model=yolo11m.pt data=config/data.yaml epochs=20 freeze=10 batch=16 imgsz=640
```
- 冻结前 10 层（backbone），只训练检测头
- 学习率可以稍大一些，快速收敛
- 适合数据集不大的情况，防止过拟合

**阶段二：解冻，全量训练**
```bash
yolo train model=runs/detect/train/weights/last.pt data=config/data.yaml epochs=80 batch=16 imgsz=640
```
- 用阶段一的结果接着训
- 全网络参数更新
- 这是主要的训练阶段

**阶段三（可选）：高分辨率微调**
```bash
yolo train model=runs/detect/train2/weights/last.pt data=config/data.yaml epochs=20 batch=8 imgsz=800
```
- 用更大的输入尺寸微调
- batch size 要减小，不然显存不够
- 对小目标检测提升明显

### 4.3 训练过程监控

训练开始后，会在 `runs/detect/train/` 目录下生成结果文件：

```
runs/detect/train/
├── weights/
│   ├── best.pt        # 验证集 mAP 最高的权重
│   └── last.pt        # 最后一轮的权重
├── results.png        # 训练曲线（loss、mAP 等）
├── confusion_matrix.png  # 混淆矩阵
├── F1_curve.png       # F1 曲线
├── PR_curve.png       # P-R 曲线
├── val_batch0_pred.jpg  # 验证集预测结果可视化
└── args.yaml          # 训练参数记录
```

用 TensorBoard 实时监控：
```bash
tensorboard --logdir runs/detect/
```

### 4.4 断点续训

如果训练中断了（比如断电、死机），可以从断点继续：

```bash
yolo train resume model=runs/detect/train/weights/last.pt
```

---

## 5. 参数调优经验

> 这是我花了两周时间，跑了十几次实验总结出来的经验，仅供参考。

### 5.1 学习率调优

- 默认的 `lr0=0.01` 对 SGD 来说一般可以
- 如果 loss 震荡很厉害，说明学习率太大，调到 0.005 或 0.001 试试
- 如果 loss 下降很慢，说明学习率太小，可以调大一点
- 推荐用余弦退火（Cosine Annealing）+ 热身（Warmup），Ultralytics 默认就是这个策略

### 5.2 Batch Size

- 显存允许的情况下尽量调大，batch 越大训练越稳定
- 如果显存不够，不要硬撑，减小 batch size，或者用梯度累积（Ultralytics 不直接支持，需要自己改）
- batch size 和学习率要配合：batch 加倍，学习率也可以适当加倍（线性缩放规则）

### 5.3 输入尺寸（imgsz）

- 默认 640 是一个比较均衡的选择
- 如果小目标多，可以调到 800 或 1024，精度会提升，但速度会下降
- 如果追求速度，可以调到 416 或 320
- 最好是 32 的倍数（因为下采样 5 次，2^5=32）

### 5.4 提升 mAP 的常用技巧（按效果排序）

1. **增加数据 / 提高数据质量** — 效果最明显，数据是王道
2. **调整 anchor** — 用 `kmeans` 重新计算适合你数据集的 anchor（YOLOv8+ 是 anchor-free，不用管）
3. **数据增强调优** — Mosaic、CopyPaste 对小目标提升大
4. **更大的输入尺寸** — 640→800，小目标检测提升明显
5. **训练更多 epoch + 早停** — 训到收敛为止，防止过拟合
6. **学习率和优化器调整** — 精细调参，提升有限
7. **多尺度训练** — `imgsz` 设为范围，比如 480~800

### 5.5 防止过拟合

- 数据增强是最好的正则化
- 增加 weight_decay
- 早停（Early Stopping）：Ultralytics 默认有，patience=50
- Dropout（Ultralytics 默认没开，可以自己加）
- 用预训练权重 + 冻结训练

---

## 6. 常见问题

### Q1：训练 loss 不下降怎么办？

**排查思路：**
1. 先看训练集 loss 下不下降，如果连训练集都不下降，说明学习率不对或者模型有问题
2. 检查标签格式对不对，有没有标错类别
3. 把学习率调小一个数量级试试
4. 用更小的数据集快速验证，先确认代码能跑通

### Q2：验证集 mAP 很低，训练集很高？

典型的过拟合：
- 增加数据增强强度
- 增加 weight_decay
- 减少训练轮数，早停
- 检查数据集划分是否合理，有没有数据泄露

### Q3：某些类别检测效果特别差？

- 检查该类别的训练数据是不是太少
- 看混淆矩阵，是不是和其他类别混淆了
- 可以适当提高该类别的损失权重（cls_pw 参数）
- 困难样本挖掘：把检测错的样本加入训练集重新标注再训

### Q4：怎么选择模型大小（n/s/m/l/x）？

根据你的需求选：
- 追求速度 / 边缘部署 → YOLO11n 或 YOLO11s
- 均衡选择 → YOLO11m（我用的就是这个）
- 追求精度 → YOLO11l 或 YOLO11x
- 建议先用 m 版本试错，确定流程没问题再换其他版本

### Q5：训练完怎么评估模型？

```bash
# 在验证集上评估
yolo val model=runs/detect/train/weights/best.pt data=config/data.yaml

# 在测试集上评估
yolo val model=runs/detect/train/weights/best.pt data=config/data.yaml split=test
```

评估完之后一定要看可视化的结果图，挑一些 bad case 分析，比光看数字有用得多。

---

## 写在最后

训练模型是一个需要耐心的过程，不要指望一次就能得到完美的结果。多做实验，多记录，多分析，慢慢就有感觉了。

我自己也是在不断学习中，如果文档里有什么不对的地方，欢迎提 Issue 指正。

加油，调参侠！🦾
