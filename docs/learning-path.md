
# 📚 目标检测学习路线图

> 作者：巫伟鑫 | 更新时间：2024.08
>
> 这是我从零开始学习目标检测的完整路线图，每个阶段都标注了我认为重要的知识点和推荐的学习资源。路线是我自己摸索出来的，不一定最优，但都是踩坑踩出来的经验，供参考。

---

## 总览

```
第零阶段：基础铺垫（2~4 周）
    │
    ▼
第一阶段：目标检测入门（1~2 周）
    │
    ▼
第二阶段：YOLO 系列发展史（1~2 周）
    │
    ▼
第三阶段：数据集制作（1~2 周）
    │
    ▼
第四阶段：模型训练与调优（2~4 周）
    │
    ▼
第五阶段：模型部署与优化（2~4 周）
```

---

## 第零阶段：基础铺垫 🧱

> 建议时间：2~4 周 | 重要程度：⭐⭐⭐⭐⭐
>
> 基础不牢，地动山摇。别跳过这一阶段，不然后面会很痛苦。

### Python 基础
- [ ] 基本语法：变量、循环、条件、函数、类与继承
- [ ] 常用库：NumPy（数组操作）、Matplotlib（绘图）
- [ ] 推荐：廖雪峰 Python 教程 / B 站黑马程序员 Python 教程

### OpenCV 基础
- [ ] 图像读写、缩放、裁剪、颜色空间转换（BGR ↔ RGB ↔ HSV）
- [ ] 绘制矩形、文字、掩膜操作
- [ ] 摄像头调用、视频读写
- [ ] 推荐：OpenCV 官方教程 / 《学习 OpenCV3》

### 机器学习基础
- [ ] 监督学习 vs 无监督学习
- [ ] 损失函数、梯度下降、反向传播
- [ ] 过拟合与欠拟合、正则化（L1/L2/Dropout）
- [ ] 评估指标：Precision、Recall、F1、Accuracy
- [ ] 推荐：吴恩达机器学习课程（Coursera）

### 深度学习入门
- [ ] 神经网络基础：感知机、全连接层、激活函数（ReLU/Sigmoid/Tanh）
- [ ] CNN 卷积神经网络：卷积层、池化层、Padding、Stride
- [ ] 经典网络：LeNet、AlexNet、VGG、ResNet
- [ ] 推荐：李宏毅深度学习课程（B站）/ 《动手学深度学习》

---

## 第一阶段：目标检测入门 🔍

> 建议时间：1~2 周 | 重要程度：⭐⭐⭐⭐⭐
>
> 先搞清楚目标检测是解决什么问题的，有哪些主流方法。

### 1.1 目标检测概述
- [ ] 什么是目标检测？分类 + 定位
- [ ] 目标检测的应用场景：自动驾驶、安防、医学影像...
- [ ] 核心难点：多尺度、遮挡、小目标、实时性

### 1.2 两阶段检测（Two-Stage）
- [ ] R-CNN：选择性搜索 + CNN 特征提取 + SVM 分类
- [ ] Fast R-CNN：ROI Pooling，端到端训练
- [ ] Faster R-CNN：RPN（区域建议网络），真正的端到端
- [ ] 理解 Anchor 的概念和作用

### 1.3 一阶段检测（One-Stage）
- [ ] YOLO 核心思想：把检测变成回归问题，一个网络搞定
- [ ] SSD：多尺度特征图检测
- [ ] 一阶段 vs 两阶段：速度 vs 精度的权衡

### 1.4 关键概念
- [ ] IoU（交并比）计算
- [ ] NMS（非极大值抑制）原理
- [ ] mAP 计算方法（P-R 曲线、AP、mAP）
- [ ] Bounding Box 回归

> 💡 我的学习建议：先看 B 站的科普视频建立直觉，再去读综述论文和经典论文的摘要/引言部分，不用一开始就啃公式。

---

## 第二阶段：YOLO 系列发展史 🚀

> 建议时间：1~2 周 | 重要程度：⭐⭐⭐⭐
>
> YOLO 系列更新太快了，建议先了解发展脉络，再深入最新版本。

### 2.1 YOLOv1 - v3：Joseph Redmon 时代
- **YOLOv1 (2016)**：开山之作，划分为 S×S 网格，每个网格预测 B 个框
  - 创新：统一架构，端到端训练，速度极快
  - 不足：小目标检测差，定位不准
- **YOLOv2 (2017)**：加入 BatchNorm、Anchor Boxes、高分辨率分类器
- **YOLOv3 (2018)**：多尺度预测（FPN 思想）、更好的 backbone（Darknet-53）、逻辑回归替代 softmax

### 2.2 YOLOv4 - v5：社区蓬勃发展
- **YOLOv4 (2020, AlexeyAB)**：BoF（Bag of Freebies）和 BoS（Bag of Specials），集大成之作
  - 数据增强：Mosaic、CutMix
  - 训练技巧：DropBlock、Label Smoothing、CIoU Loss
- **YOLOv5 (2020, Ultralytics)**：PyTorch 实现，工程化做得极好
  - 代码结构清晰，容易上手
  - 丰富的工具链（训练、检测、导出、可视化）

### 2.3 YOLOv6 - v11：百花齐放
- **YOLOv6 (美团)**：硬件友好的设计，工业部署首选之一
- **YOLOv7 (WongKinYiu)**：E-ELAN 结构，重参数化技巧
- **YOLOv8 (Ultralytics)**：Anchor-Free 设计，新的损失函数，统一框架
- **YOLOv9 (WongKinYiu)**：PGI（可编程梯度信息）+ GELAN
- **YOLOv10 (清华)**：NMS-free 训练，效率更高
- **YOLO11 (Ultralytics)**：最新版本，精度和速度的新平衡

### 2.4 核心技术演进对比

| 技术点 | YOLOv3 | YOLOv5 | YOLOv8 | YOLO11 |
|:------:|:------:|:------:|:------:|:------:|
| Anchor 机制 | Anchor-Based | Anchor-Based | Anchor-Free | Anchor-Free |
| Backbone | Darknet-53 | CSPDarknet | CSPDarknet（改进） | CSPDarknet（新变体） |
| Neck | FPN | FPN+PAN | FPN+PAN | FPN+PAN（改进） |
| Head | 耦合头 | 耦合头 | 解耦头 | 解耦头 |
| 损失函数 | MSE+CE | CIoU+CE | CIoU+DFL+CE | 改进版 |
| 标签分配 | 静态分配 | 静态分配 | Task-Aligned Assigner | 改进版 |

> 💡 我的学习建议：不用每个版本都深入研究，搞懂 YOLOv5 和 YOLOv8 两个代表性版本就行，其他版本了解核心改进点即可。

---

## 第三阶段：数据集制作 📊

> 建议时间：1~2 周 | 重要程度：⭐⭐⭐⭐⭐
>
> 数据决定上限，模型只是在逼近这个上限。数据集的质量比数量更重要。

### 3.1 数据采集与筛选
- [ ] 数据来源：公开数据集 + 自己采集 + 网络爬取
- [ ] 数据多样性：不同场景、不同天气、不同时间、不同角度
- [ ] 数据去重：相似度高的图片不要重复标注
- [ ] 困难样本优先：小目标、遮挡、模糊的样本价值更高

### 3.2 数据标注
- [ ] 标注工具选择：LabelImg（简单轻量）、LabelStudio（功能强大）、CVAT（团队协作）
- [ ] 标注规范制定：
  - 标注框要紧贴目标边缘
  - 遮挡部分也要标注完整轮廓
  - 类别定义要清晰，避免二义性
- [ ] 标注质量检查：交叉验证，随机抽检
- [ ] 我的教训：最开始标注不规范，导致模型学不好，返工花了很多时间

### 3.3 数据增强
- [ ] 基础增强：随机裁剪、缩放、翻转、旋转、颜色抖动
- [ ] 高级增强：Mosaic、MixUp、CopyPaste、CutMix
- [ ] 增强策略不是越多越好，要根据数据集特点选择
- [ ] 推荐：Albumentations 库，功能强大速度快

### 3.4 数据集划分与格式
- [ ] 划分比例：训练集 : 验证集 : 测试集 = 7 : 2 : 1 或 8 : 1 : 1
- [ ] 划分原则：保证每个集合的分布一致，不要按顺序划分（要随机）
- [ ] YOLO 格式：每张图一个 .txt 文件，每行 `class x_center y_center width height`（归一化坐标）
- [ ] 格式转换脚本：VOC ↔ YOLO ↔ COCO，写个脚本批量转

### 3.5 常用公开数据集
- COCO：通用目标检测，80 类
- Pascal VOC：经典数据集，20 类
- KITTI：自动驾驶场景，车辆/行人/骑自行车的人
- UA-DETRAC：车辆检测与跟踪
- CrowdHuman：行人检测，密集人群

---

## 第四阶段：模型训练与调优 🎯

> 建议时间：2~4 周 | 重要程度：⭐⭐⭐⭐⭐
>
> 这一阶段最耗时间，也最有成就感。

### 4.1 环境搭建
- [ ] 安装 Anaconda / Miniconda
- [ ] 创建虚拟环境，安装 PyTorch（注意 CUDA 版本）
- [ ] 安装 Ultralytics：`pip install ultralytics`
- [ ] 验证 GPU 是否可用：`import torch; print(torch.cuda.is_available())`
- [ ] 详细踩坑记录见 [training-guide.md](training-guide.md)

### 4.2 训练配置
- [ ] 数据集配置文件（data.yaml）：路径、类别数、类别名
- [ ] 超参数配置（hyp.yaml）：学习率、权重衰减、动量等
- [ ] 预训练权重选择：YOLO11n/s/m/l/x，根据需求权衡速度和精度
- [ ] 配置示例见 [config/data.yaml](../config/data.yaml) 和 [config/hyp.yaml](../config/hyp.yaml)

### 4.3 训练过程
- [ ] 命令行训练：`yolo train data=data.yaml model=yolo11m.pt epochs=100 imgsz=640`
- [ ] 训练可视化：TensorBoard / wandb，实时看 loss 和 mAP 曲线
- [ ] 断点续训：`yolo train resume model=last.pt`
- [ ] 冻结训练：先冻结 backbone，训练 head，再解冻全量训练

### 4.4 参数调优（我的经验总结）
| 参数 | 作用 | 调优建议 |
|:----:|:----:|---------|
| learning rate | 学习率 | 太大震荡，太小收敛慢。用余弦退火 + 热身比较稳 |
| batch size | 批大小 | 显存允许的话尽量大，一般 16/32/64 |
| epochs | 训练轮数 | 观察验证集 mAP 收敛情况，防止过拟合 |
| imgsz | 输入尺寸 | 小目标多可以调大到 800 或 1024 |
| optimizer | 优化器 | SGD 泛化好，Adam 收敛快，一般用 SGD |
| weight decay | 权重衰减 | 防止过拟合，一般 0.0005 左右 |
| mosaic | 马赛克增强 | 训练后期可以关闭，有助于最终精度 |

### 4.5 模型评估
- [ ] 混淆矩阵：看哪些类别容易混淆
- [ ] P-R 曲线：mAP 计算依据
- [ ] F1 曲线：找到最佳置信度阈值
- [ ] 可视化预测结果：挑一些 bad case 分析原因
- [ ] 训练日志分析：loss 曲线是否正常，有没有震荡或不收敛

---

## 第五阶段：模型部署与优化 🚀

> 建议时间：2~4 周 | 重要程度：⭐⭐⭐⭐
>
> 模型训练完只是第一步，能用起来才是关键。

### 5.1 模型导出
- [ ] PyTorch → ONNX：`yolo export model=yolo11m.pt format=onnx`
- [ ] ONNX → TensorRT：用 `trtexec` 工具或 Python API
- [ ] 其他格式：NCNN（移动端）、OpenVINO（Intel CPU）、CoreML（苹果）

### 5.2 推理加速
- [ ] FP16 半精度推理：精度损失小，速度翻倍
- [ ] INT8 量化：速度更快，但需要校准数据集
- [ ] 模型剪枝 / 知识蒸馏：进一步压缩模型大小
- [ ] 多 batch / 多线程推理：提高吞吐量

### 5.3 边缘设备部署
- [ ] Jetson 系列：Jetson Nano / Xavier NX / Orin
- [ ] Raspberry Pi + NCS2：低成本方案
- [ ] 部署框架：TensorRT、DeepStream（视频流分析）
- [ ] 性能优化：Pipeline 设计、视频硬解码

### 5.4 实际应用开发
- [ ] 视频流接入：RTSP / Webcam / 视频文件
- [ ] 结果后处理：跟踪、计数、行为分析
- [ ] 界面开发：PyQt / Web（Flask+Gradio/Streamlit）
- [ ] 性能监控：FPS、延迟、内存占用

---

## 进阶方向 📈

这些是我接下来想学的，列在这里激励自己：

- [ ] **实例分割**：YOLO11-Seg / Mask R-CNN
- [ ] **姿态估计**：YOLO11-Pose / MediaPipe
- [ ] **目标跟踪**：ByteTrack / DeepSORT / StrongSORT
- [ ] **多模态感知**：LiDAR + Camera 融合
- [ ] **Transformer 架构**：DETR 系列
- [ ] **自监督学习**：用无标注数据预训练

---

## 写在最后

学习深度学习是一个长期的过程，不要急于求成。我自己也是一边学一边做项目，很多东西现在也只是入门水平。

最重要的是保持好奇心和动手能力，遇到问题不要怕，查文档、搜谷歌、看源码，慢慢就都学会了。

如果这个路线图对你有帮助，欢迎给项目点个 Star ⭐ 一起加油！
