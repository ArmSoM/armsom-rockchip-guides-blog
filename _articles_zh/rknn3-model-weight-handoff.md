---
title: "RKNN3 模型换到另一块 RK3572 就失败？先验收 .rknn 和 .weight"
description: "以 RK3572 的 YOLOv6 示例为例，给成对导出的模型文件、校准配置和固定输入做交付检查，定位复制、加载和推理结果的差异。"
excerpt: "以 RK3572 的 YOLOv6 示例为例，给成对导出的模型文件、校准配置和固定输入做交付检查，定位复制、加载和推理结果的差异。"
translation_key: "rknn3-model-weight-handoff"
slug: "rknn3-model-weight-handoff"
lang: "zh"
date: "2026-12-08"
author: "ArmSoM"
category: "ai"
products: []
tags: ["RKNN3", "RK3572", "YOLOv6", "模型部署"]
image: "/assets/guides-20261208/rknn3-model-manifest.webp"
social_image: "/assets/guides-20261208/rknn3-model-manifest.webp"
social_image_alt: "RKNN3 交付时成对保存模型、权重并校验参考图"
---

第一次在开发机旁边跑通 YOLOv6，第二次把模型交给同事，只传了一个 `.rknn`。在 Rockchip 的 RK3572 RKNN3 示例里，应用还要读取同一次转换导出的 `.weight`。即使两个文件名看起来完全一致，一份来自周一、一份来自周三，也已经不是原来验收过的组合。[Rockchip YOLOv6 示例](https://github.com/airockchip/rknn3-model-zoo/blob/main/examples/yolov6/README.md)

![RKNN3 交付时成对保存模型、权重并校验参考图](/assets/guides-20261208/rknn3-model-manifest.webp)

## 在转换端生成一份可以复查的清单

从示例模型目录运行以下命令。第一次算哈希应在已经确认来源、并跑出参考结果的一侧完成。分发模型时附上清单，在目标端回到同一相对目录校验。

```bash
sha256sum yolov6n.rknn yolov6n.weight bus.jpg > SHA256SUMS
# 在收到文件的目标端执行
sha256sum -c SHA256SUMS
```

另外附一张记录，写明 `target_platform`、Toolkit 与 Runtime 版本、源模型版本、输入宽高、颜色顺序、归一化及量化校准集版本。哈希一致证明接收端拿到相同字节；是否能在目标 NPU 上正确运行，还要用同一测试输入走完应用。

## 用首次失败的位置缩小范围

| 在哪里失败 | 先查什么 |
| --- | --- |
| 应用打不开模型 | 当前工作目录、相对路径、文件大小、读取权限以及权重文件是否同时到位 |
| 文件齐全，初始化报错 | 转换目标是否是 RK3572，Runtime、驱动、应用与模型版本是否是支持组合 |
| 能推理，框的位置或类别变了 | 图像缩放、补边、RGB/BGR、阈值、标签顺序和后处理代码 |
| 第一张正确，连续输入才出错 | 记录失败帧的输入与输出，复查缓冲区复用、同步和对象释放 |

## 交付一个“已知正确”的输入

保留一张可公开使用的输入图及其哈希、预期类别、近似框位置和允许的数值偏差。先跑原版示例，再让自己的应用处理同一张图。若示例正确而应用偏移，优先打印缩放比例与补边尺寸；此时重新量化通常无助于解释坐标偏移。换成自己的模型时再更换参考图，把模型、权重和验收样本作为同一个发行版本保存。[RKNN3 工具与文档](https://github.com/airockchip/rknn3-toolkit) · [ArmSoM 的 RK3588 与 RK3572 路线指南](/zh/articles/rockchip-npu-rknn2-rknn3-getting-started/)
