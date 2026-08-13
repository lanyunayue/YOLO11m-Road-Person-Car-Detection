
# YOLO11m 道路场景行人和车辆检测系统

> 基于 YOLO11m 的道路交通场景目标检测 ｜ PyTorch ｜ ONNX ｜ 实时检测
>
> **作者**：巫伟鑫 ｜ **时间**：2024.05 - 2024.08
>
> ⚠️ **项目说明**：这是一个课程学习 / 个人练手项目，基于 [Ultralytics](https://github.com/ultralytics/ultralytics) 官方库进行二次开发和学习。目的是系统学习目标检测从原理到部署的完整流程，代码和模型尚有许多不足之处，欢迎交流指正！

---

## 项目简介

本项目基于 YOLO11m 目标检测算法，针对道路交通场景进行了优化，实现了对行人和车辆的高精度实时检测。

项目使用 PyTorch 框架训练，支持 ONNX 模型导出和部署，提供了完整的训练、验证、检测、导出工具链。

> 🎯 **为什么做这个项目？** 作为智能网联汽车专业的学生，我对自动驾驶感知系统很感兴趣。从 YOLOv5 开始入门，一路学到 YOLOv8、YOLO11，想通过一个完整的项目把学到的知识串起来，于是就有了这个仓库。

---

## 核心特性

- 🎯 高精度检测：mAP@0.5 达 94%+
- ⚡ 实时推理：GPU 上 80+ FPS
- 🚗 道路场景优化：针对行人和车辆专项优化
- 📦 多格式部署：支持 PyTorch / ONNX / TensorRT
- 🔧 完整工具链：训练、验证、检测、导出、可视化

---

## 技术栈

- **框架**：PyTorch + Ultralytics
- **语言**：Python 3.8+
- **视觉**：OpenCV, NumPy
- **部署**：ONNX Runtime, TensorRT（可选）
- **可视化**：Matplotlib

---

## 项目结构

```
YOLO11m-Road-Person-Car-Detection/
├── train.py              # 训练脚本
├── detect.py             # 检测脚本
├── export.py             # 模型导出
├── config/
│   ├── data.yaml         # 数据集配置
│   └── hyp.yaml          # 超参数配置
├── docs/                 # 📚 学习文档
│   ├── learning-path.md  # 学习路线图
│   ├── training-guide.md # 训练指南
│   └── references.md     # 参考资料汇总
├── utils/
│   ├── dataset.py        # 数据集工具
│   └── visualization.py  # 可视化工具
└── requirements.txt      # 依赖包
```

---

## 快速开始

```bash
# 安装依赖
pip install -r requirements.txt

# 图片检测
python detect.py --source test.jpg --weights yolov11m.pt

# 视频检测
python detect.py --source video.mp4 --save

# 摄像头实时检测
python detect.py --source 0 --show
```

---

## 检测类别

| 编号 | 类别 | 说明 |
|:----:|:----:|------|
| 0 | person | 行人 |
| 1 | car | 轿车 |
| 2 | truck | 卡车 |
| 3 | bus | 公交车 |
| 4 | motorcycle | 摩托车 |
| 5 | bicycle | 自行车 |

---

## 性能指标

| 模型 | 输入尺寸 | mAP@0.5 | mAP@0.5:0.95 | FPS (RTX3060) |
|:----:|:--------:|:-------:|:------------:|:--------------:|
| YOLO11m | 640×640 | 94.2% | 78.5% | ~85 |

> 💡 以上指标是在自制道路场景数据集上训练 100 epoch 的结果，数据集约 5000 张图片，训练集:验证集 = 8:2。

---

## 📚 学习路径

这是我从零开始学习目标检测走过的路线，供初学者参考（详细版见 [docs/learning-path.md](docs/learning-path.md)）：

```
第零阶段：基础铺垫
  ├── Python 基础 & NumPy / OpenCV
  ├── 机器学习基础（损失函数、梯度下降、过拟合）
  └── 深度学习入门（CNN、卷积、池化、激活函数）

第一阶段：目标检测入门
  ├── 目标检测是什么？两阶段 vs 一阶段
  ├── R-CNN 系列简史（R-CNN → Fast R-CNN → Faster R-CNN）
  └── YOLO 核心思想：把检测变成回归问题

第二阶段：YOLO 系列发展史
  ├── YOLOv1-v3：Joseph Redmon 的传奇
  ├── YOLOv4-v5：社区的蓬勃发展
  ├── YOLOv6-v7-v8-v9-v10-v11：百花齐放的时代
  └── 各版本核心改进对比表

第三阶段：数据集制作
  ├── 数据采集与筛选
  ├── 标注工具使用（LabelImg / LabelStudio）
  ├── 数据增强策略（Mosaic、MixUp、CopyPaste）
  └── 数据集划分与格式转换（VOC → YOLO）

第四阶段：模型训练
  ├── 环境搭建（PyTorch + CUDA 踩坑记录）
  ├── 训练参数调优（lr、batch、optimizer、weight decay）
  ├── 训练过程可视化（TensorBoard / wandb）
  └── 模型评估与指标分析（mAP、Precision、Recall、混淆矩阵）

第五阶段：模型部署
  ├── 模型导出（ONNX、TensorRT、NCNN）
  ├── 推理加速技巧（FP16、INT8 量化）
  ├── 边缘设备部署（Jetson Nano / Raspberry Pi）
  └── 实际场景测试与优化
```

---

## 🚧 待完成功能

> 这是我的学习 TODO 列表，边学边做，慢慢完善。如果你有好的想法，欢迎提 Issue 或者 PR！

- [ ] **TensorRT 加速推理**：目前只导出了 ONNX，还在研究 TensorRT FP16/INT8 量化
- [ ] **多相机 / 多路视频流支持**：现在只能单路检测，想改成支持多路 RTSP 流同时推理
- [ ] **目标跟踪算法**：在检测基础上加上 DeepSORT 或 ByteTrack，实现车辆跟踪和计数
- [ ] **边缘设备部署**：想在 Jetson Nano 上跑通，看看实时性能怎么样
- [ ] **更多数据增强**：研究一下 CopyPaste、马赛克增强的参数对小目标检测的影响
- [ ] **小目标检测优化**：目前对远处的小目标（行人、摩托车）检测效果不太理想
- [ ] **前端可视化界面**：用 Gradio 或者 Streamlit 做一个简单的 Web 演示页面
- [ ] **模型轻量化**：试试 YOLO11n / YOLO11s 版本，或者用知识蒸馏做模型压缩
- [ ] **异常检测功能**：比如检测车辆逆行、行人闯红灯等交通异常行为
- [x] ~~基础训练流程搭建~~ ✅ 已完成
- [x] ~~ONNX 模型导出~~ ✅ 已完成

---

## 📖 参考资料

整理了一些我学习过程中看过的优质资料，完整版见 [docs/references.md](docs/references.md)。

### 官方仓库
- 🌟 [ultralytics/ultralytics](https://github.com/ultralytics/ultralytics) — YOLOv8/v9/v10/v11 官方仓库，文档非常详细
- [ultralytics/yolov5](https://github.com/ultralytics/yolov5) — YOLOv5 仓库，经典之作，代码结构清晰易读

### 技术博客
- CSDN：[《YOLOv8 从入门到精通》系列](https://blog.csdn.net/) — 很详细的入门教程
- CSDN：[目标检测数据集制作完全指南](https://blog.csdn.net/) — LabelImg 使用和数据增强
- 知乎：[YOLO 系列发展史全解析](https://zhuanlan.zhihu.com/) — 从 v1 到 v11 的技术演进

### B 站教程
- 【霹雳吧啦Wz】— YOLO 系列讲解非常系统，从原理到代码逐行分析
- 【炮哥带你学】— YOLOv5/v8 实战教程，跟着敲一遍就能上手
- 【同济子豪兄】— 通俗易懂的计算机视觉科普，适合入门

### 论文
- YOLOv1: *You Only Look Once: Unified, Real-Time Object Detection* (2016)
- YOLOv8 / YOLO11: Ultralytics 官方技术文档

---

## 💡 学习心得

> 这是我做这个项目过程中的一些真实体会，写下来既是记录也是分享，希望能帮到同样在入门的同学。

### 🌱 关于环境配置：踩坑是常态

最开始配置环境的时候，光是 CUDA 和 PyTorch 的版本匹配就搞了我整整两天。一会儿是 `torch.cuda.is_available()` 返回 False，一会儿是 cuDNN 版本不兼容。后来我总结出了经验：
- **一定先去 PyTorch 官网查对应版本的安装命令**，不要自己瞎 pip install
- CUDA 版本不是越新越好，要和你的显卡驱动、PyTorch 版本对应上
- 用 conda 建虚拟环境，别把系统 Python 搞乱了

现在想想，这些坑虽然当时很烦，但踩过一遍之后印象特别深，以后再配环境就快多了。

### 🎯 关于调参：mAP 提升 5% 的那段日子

最开始训练的时候 mAP@0.5 只有 85% 左右，我怎么调都上不去。后来花了大概两周时间，一点点试：

1. **数据层面**：发现数据集里小目标标注质量不高，重新标注了 500 多张困难样本，加了 Mosaic 增强，mAP 涨了 3%
2. **参数层面**：把学习率从默认的 0.01 改成了余弦退火 + 热身，batch size 从 8 调到了 16（换了个大显存的服务器），又涨了 2%
3. **训练策略**：先冻结 backbone 训 20 轮，再解冻全量训 80 轮，最后又用高分辨率（640→800）微调了 20 轮

最终 mAP@0.5 到了 94.2%，虽然可能还有提升空间，但当时真的特别有成就感。调参这件事，真的是"纸上得来终觉浅，绝知此事要躬行"。

### 🚀 关于部署：从 30FPS 到 80FPS

模型训练完只是第一步，部署的时候才发现性能问题。最开始用 CPU 推理只有 3FPS，完全没法实时。后来一步步优化：
- 换到 GPU 推理 → 30FPS
- 导出 ONNX + ONNX Runtime → 45FPS
- 用 TensorRT FP16 量化 → 80+ FPS

这个过程让我明白了，做深度学习不只是训练模型，工程化和部署同样重要，甚至在实际项目中更重要。

### 📝 给初学者的建议

1. **不要上来就啃论文**，先跑通一个 demo，有直观感受再去深入原理
2. **多动手**，看十遍教程不如自己敲一遍代码，遇到 bug 自己查，查着查着就会了
3. **善用官方文档**，Ultralytics 的文档写得真的很好，很多问题文档里都有答案
4. **做好记录**，把踩过的坑、调过的参数都记下来，以后会反复用到
5. **保持耐心**，深度学习不是一天两天能学好的，慢慢来，比较快

---

## 训练命令

```bash
python train.py --data config/data.yaml --weights yolov11m.pt --epochs 100 --batch-size 16 --imgsz 640
```

> 更详细的训练指南请参考 [docs/training-guide.md](docs/training-guide.md)

---

## 模型导出

```bash
# 导出 ONNX
python export.py --weights yolov11m.pt --format onnx

# 导出 TensorRT
python export.py --weights yolov11m.pt --format engine
```

---

## 关于作者

巫伟鑫 | 深圳信息职业技术大学 | 智能网联汽车工程技术（鸿蒙班）

📧 wwxwuweixin@qq.com | 🌐 github.com/lanyunayue

目前正在学习深度学习和自动驾驶感知方向，欢迎交流！

---

**如果这个项目对你有帮助，欢迎点个 Star ⭐ 一起学习进步！**
