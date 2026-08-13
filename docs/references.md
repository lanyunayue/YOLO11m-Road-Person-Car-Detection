
# 📖 参考资料汇总

> 作者：巫伟鑫 | 更新时间：2024.08
>
> 整理了我学习目标检测过程中看过的优质资料，都是亲测有用的，按类别分类，方便大家按需查找。
>
> ⭐ 标记的是我最推荐的，强烈建议收藏。

---

## 目录

1. [官方仓库 & 文档](#1-官方仓库--文档)
2. [经典论文](#2-经典论文)
3. [技术博客](#3-技术博客)
4. [B 站视频教程](#4-b-站视频教程)
5. [书籍推荐](#5-书籍推荐)
6. [在线课程](#6-在线课程)
7. [工具 & 框架](#7-工具--框架)
8. [公开数据集](#8-公开数据集)

---

## 1. 官方仓库 & 文档

### Ultralytics 系列
- 🌟 [ultralytics/ultralytics](https://github.com/ultralytics/ultralytics) — YOLOv8/v9/v10/v11 官方仓库
  - 文档写得非常好，API 清晰，社区活跃
  - 强烈建议跟着官方文档学，比很多二手教程靠谱
- [ultralytics/yolov5](https://github.com/ultralytics/yolov5) — YOLOv5 官方仓库
  - 经典之作，代码结构清晰，适合读源码学习
- [Ultralytics 官方文档](https://docs.ultralytics.com/) — 非常详细，从入门到部署都有

### 其他 YOLO 版本
- [WongKinYiu/yolov7](https://github.com/WongKinYiu/yolov7) — YOLOv7 官方仓库
- [WongKinYiu/yolor](https://github.com/WongKinYiu/yolor) — YOLOv7 前身
- [meituan/YOLOv6](https://github.com/meituan/YOLOv6) — 美团 YOLOv6
- [THU-MIG/yolov10](https://github.com/THU-MIG/yolov10) — 清华大学 YOLOv10

### 目标检测框架
- [mmdetection](https://github.com/open-mmlab/mmdetection) — 商汤开元的检测工具箱，算法最全
- [detectron2](https://github.com/facebookresearch/detectron2) — Facebook 的检测框架

---

## 2. 经典论文

按阅读顺序推荐（从易到难）：

### 入门必读
- 🌟 **YOLOv1** — You Only Look Once: Unified, Real-Time Object Detection (2016)
  - YOLO 开山之作，思想非常重要
  - 推荐读原文，理解核心思想就行，不用纠结细节
- **Faster R-CNN** — Towards Real-Time Object Detection with Region Proposal Networks (2015)
  - 两阶段检测的代表作，RPN 是关键创新
- **SSD** — SSD: Single Shot MultiBox Detector (2016)
  - 一阶段检测另一大流派，多尺度特征图检测

### 进阶阅读
- 🌟 **YOLOv3** — YOLOv3: An Incremental Improvement (2018)
  - Joseph Redmon 的最后一个 YOLO 版本
  - 多尺度预测、更好的 backbone，非常经典
- **YOLOv4** — YOLOv4: Optimal Speed and Accuracy of Object Detection (2020)
  - 集大成之作，BoF 和 BoS 的概念值得了解
- **FPN** — Feature Pyramid Networks for Object Detection (2017)
  - 特征金字塔网络，现在几乎所有检测模型都用了

### 深入研究
- **DETR** — End-to-End Object Detection with Transformers (2020)
  - Transformer 在目标检测中的开山之作
  - 思路很新颖，完全不同的检测范式
- **YOLOv8 / YOLO11** — Ultralytics 官方技术博客
  - 没有正式论文，但官方文档里有技术说明
- **YOLOv9** — YOLOv9: Learning What You Want to Learn Using Programmable Gradient Information (2024)
  - PGI 和 GELAN 的设计很有意思

> 💡 读论文的技巧：先读 Abstract 和 Introduction 了解大概，再看 Figures 和 Experiments，最后再啃方法细节。不要一上来就从头读到尾。

---

## 3. 技术博客

### CSDN
- 🌟 [《YOLOv8 从入门到精通》系列](https://blog.csdn.net/weixin_44145782/article/details/128884211) — 很详细的入门教程，从环境配置到部署都有
- [目标检测数据集制作完全指南](https://blog.csdn.net/) — LabelImg 使用和数据增强方法
- [YOLOv5 训练自己的数据集（超详细）](https://blog.csdn.net/) — 虽然是 v5 的，但 v8/v11 流程差不多
- [TensorRT 加速 YOLO 推理完整教程](https://blog.csdn.net/) — 从导出到部署的全流程

### 知乎
- 🌟 [YOLO 系列发展史全解析](https://zhuanlan.zhihu.com/) — 从 v1 到 v11 的技术演进，梳理得很清楚
- [如何系统地学习目标检测？](https://www.zhihu.com/question/266736609) — 高赞回答，学习路线参考
- [目标检测中 mAP 的计算方法](https://zhuanlan.zhihu.com/) — 讲得很透彻，配了很多图
- [小目标检测方法总结](https://zhuanlan.zhihu.com/) — 小目标检测是难点，这篇总结得很好

### GitHub 项目
- [awesome-yolo](https://github.com/topic/yolo) — YOLO 相关的优质项目集合
- [YOLO 改进方向汇总](https://github.com/) — 各种 YOLO 改进 trick 集合

---

## 4. B 站视频教程

按学习阶段推荐：

### 入门阶段
- 🌟 **【同济子豪兄】** — 计算机视觉科普系列
  - 通俗易懂，讲得很有趣，适合零基础入门
  - 有 YOLO 实战系列，跟着敲一遍就能上手

- **【霹雳吧啦Wz】** — YOLO 系列详解
  - 从原理到代码逐行分析，讲得非常系统
  - 适合想深入理解源码的同学

### 实战阶段
- 🌟 **【炮哥带你学】** — YOLOv5/v8 实战教程
  - 从环境配置到训练部署一条龙
  - 实战性很强，跟着做一遍就能跑通自己的项目

- **【深度学习工程师】** — YOLOv8 改进系列
  - 各种改进 trick 的讲解和复现
  - 适合想刷点的同学

### 进阶阶段
- **【李沐】** — 动手学深度学习
  - 经典中的经典，虽然不是专门讲目标检测的
  - 但深度学习基础讲得非常好，强烈推荐

- **【王木头学科学】** — 神经网络 / Transformer 原理讲解
  - 用动画的方式讲原理，非常直观
  - 适合理解比较抽象的概念

---

## 5. 书籍推荐

### 入门级
- 🌟 **《动手学深度学习》** — 阿斯顿·张 / 李沐
  - 开源免费，有 PyTorch 版
  - 理论 + 代码结合，非常适合入门
  - 官网：https://zh.d2l.ai/

- **《深度学习》** — Ian Goodfellow 等
  - 俗称"花书"，深度学习经典教材
  - 理论比较深，可以当参考书查

### 目标检测专项
- **《目标检测》** — 张钊 / 谢林甫
  - 国内作者写的，系统性强
  - 从传统方法到深度学习都覆盖了

### 工程实践
- **《深度学习计算机视觉实战》** — 刘晓晨
  - 实战项目多，工程性强
  - 适合想做项目的同学

---

## 6. 在线课程

- 🌟 **吴恩达机器学习（Coursera）** — 机器学习入门首选
- 🌟 **李宏毅深度学习（B站）** — 中文讲得最好的深度学习课，没有之一
- **fast.ai 实战课程** — 非常实战，从顶层往下学，适合有编程基础的
- **斯坦福 CS231n** — 计算机视觉经典课程，有中文字幕版

---

## 7. 工具 & 框架

### 深度学习框架
- **PyTorch** — 学术界主流，易用性好，社区活跃 ⭐
- **TensorFlow / Keras** — 工业界用得多，部署方便
- **PaddlePaddle** — 百度的框架，国产，中文文档好

### 标注工具
- **LabelImg** — 轻量级，YOLO 格式直接导出 ⭐
- **LabelStudio** — 功能强大，Web 界面，支持多种任务
- **CVAT** — 团队协作首选，功能最全
- **VGG Image Annotator (VIA)** — 轻量网页版，不用安装

### 数据增强库
- **Albumentations** — 速度快，增强方式多 ⭐
- **imgaug** — 老牌增强库
- **torchvision.transforms** — PyTorch 自带，够用了

### 部署框架
- **TensorRT** — NVIDIA GPU 加速推理 ⭐
- **ONNX Runtime** — 跨平台推理
- **NCNN** — 腾讯开源，移动端首选
- **OpenVINO** — Intel CPU 加速
- **DeepStream** — NVIDIA 视频流分析框架

### 可视化工具
- **TensorBoard** — PyTorch 自带，训练可视化 ⭐
- **wandb** — 在线实验管理，功能强大
- **Netron** — 网络结构可视化，支持多种格式

---

## 8. 公开数据集

### 通用目标检测
- **COCO** — 最常用的通用检测数据集，80 类，30 万张图 ⭐
- **Pascal VOC** — 经典数据集，20 类，适合入门
- **Open Images** — Google 的数据集，规模大，类别多

### 自动驾驶 / 道路场景
- 🌟 **KITTI** — 自动驾驶经典数据集，车辆/行人/骑行者
- **UA-DETRAC** — 车辆检测与跟踪数据集
- **Cityscapes** — 城市场景语义分割和检测
- **BDD100K** — 伯克利自动驾驶数据集，多样化场景
- **nuScenes** — 多模态自动驾驶数据集（相机 + LiDAR）

### 行人检测
- **CrowdHuman** — 密集人群行人检测
- **Caltech Pedestrian** — 车载摄像头行人检测

### 数据搜索平台
- **Google Dataset Search** — 谷歌数据集搜索
- **Kaggle Datasets** — 很多竞赛数据集
- **Roboflow Universe** — 大量标注好的目标检测数据集 ⭐

---

## 写在最后

资料只是辅助，最重要的还是动手实践。看十篇教程不如自己跑通一个项目。

我自己也是从这些资料里一点点学过来的，如果你有其他好的资料推荐，欢迎提 PR 补充到这个文档里！

一起学习，一起进步！💪
