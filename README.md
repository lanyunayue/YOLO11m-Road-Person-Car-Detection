
# YOLO11m 道路场景行人和车辆检测系统

> 基于 YOLO11m 的道路交通场景目标检测 ｜ PyTorch ｜ ONNX ｜ 实时检测
>
> **作者**：巫伟鑫 ｜ **时间**：2024.05 - 2024.08

---

## 项目简介

本项目基于 YOLO11m 目标检测算法，针对道路交通场景进行了优化，实现了对行人和车辆的高精度实时检测。

项目使用 PyTorch 框架训练，支持 ONNX 模型导出和部署，提供了完整的训练、验证、检测、导出工具链。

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

---

## 训练命令

```bash
python train.py --data config/data.yaml --weights yolov11m.pt --epochs 100 --batch-size 16 --imgsz 640
```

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

---

**如果这个项目对你有帮助，欢迎点个 Star ⭐**
