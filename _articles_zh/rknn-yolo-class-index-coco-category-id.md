---
title: RKNN 检测框正确，为什么 COCO 评测的类别错了？
description: 跟着同一个候选框走一遍模型输出、屏幕标签和 JSON 导出，找出第一次发生偏移的位置。
excerpt: 跟着同一个候选框走一遍模型输出、屏幕标签和 JSON 导出，找出第一次发生偏移的位置。
translation_key: rknn-yolo-class-index-coco-category-id
slug: rknn-yolo-class-index-coco-category-id
lang: zh
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: ai
products: []
tags:
- RKNN
- YOLOv8
- COCO
image: /assets/engineering-notes-d-20261208/rknn-yolo-class-index-coco-category-id-en.webp
social_image: /assets/engineering-notes-d-20261208/rknn-yolo-class-index-coco-category-id-en.webp
social_image_alt: 索引 11 映射到 stop sign，COCO 类别 ID 跨过 12 到达 13。
---

## 一个框保留三个字段

在 ArmSoM 的推理程序里先固定一张图和一个候选框。记录分类分支给出的从零开始的索引、界面查表得到的标签，以及写入评测文件的 category_id。置信度和坐标完全相同，仍可能因为第三个值错误而让评测程序按另一个类别匹配。

## 用编号跳号的位置做测试

Rockchip Model Zoo 的 YOLOv8 COCO 示例中，索引 0 对应 person、类别 ID 1。更好的检查点是索引 11：标签为 stop sign，评测 ID 是 13。若代码只给索引加一，它会错误写出 12。单测只放 person 就发现不了这一处。

![索引 11 映射到 stop sign，COCO 类别 ID 跨过 12 到达 13。](/assets/engineering-notes-d-20261208/rknn-yolo-class-index-coco-category-id-en.webp)

*索引 11 映射到 stop sign，COCO 类别 ID 跨过 12 到达 13。*

```python
category_by_index = {0: 1, 10: 11, 11: 13}
for index in (0, 10, 11):
    print(index, category_by_index[index])
assert category_by_index[11] == 13
```

## 把映射交给部署程序

将训练时的类别顺序和目标数据集的类别表与模型一起保存。抽取两个相邻类别和一个跨跳号类别，逐个比对导出的 JSON。若屏幕标签也错，先查训练标签顺序；若只有评测错，优先查导出映射。自建数据集应重新建立对应表。

在自定义三类数据集上，哪怕 ID 是 2、7、19，也可以按训练顺序做显式映射。遇到超出模型类别数的索引时记录错误并检查版本，否则沿用旧标签表会让一整批评测结果失真。

**类别在屏幕上对了，为什么还要打开导出的 JSON？**

固定一张只有停车标志的图片，保存同一个框的索引、显示标签和导出 ID。若前三项读作 11、stop sign、11，在标准 COCO 80 类顺序下，先改导出映射，使最后一项为 13，再用同一张图复查。

## 技术依据与延伸阅读

- [Rockchip Model Zoo · YOLOv8](https://github.com/airockchip/rknn_model_zoo/blob/main/examples/yolov8/python/yolov8.py)
- [RKNN 检测框在阈值附近消失？手算一次 INT8 输出分数](/zh/articles/rknn-int8-score-threshold-boundary/)
