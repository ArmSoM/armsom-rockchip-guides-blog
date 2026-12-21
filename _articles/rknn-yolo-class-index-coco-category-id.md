---
title: RKNN draws the right box. Why does COCO evaluation assign the wrong class?
description: Follow one detection from model output to the display label and the exported category ID.
excerpt: Follow one detection from model output to the display label and the exported category ID.
translation_key: rknn-yolo-class-index-coco-category-id
slug: rknn-yolo-class-index-coco-category-id
lang: en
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
social_image_alt: Model index 11 maps to stop sign; the COCO ID skips 12 and becomes 13.
---

## Keep three fields for one box

With a fixed image and model on an ArmSoM board, log the zero-based class index, the label looked up for display and the category_id written to evaluation JSON. The coordinates and confidence can stay identical while an incorrect ID sends the detection to the wrong evaluation category.

## Test across a gap

In Rockchip's YOLOv8 COCO example, index 0 is person and its dataset ID is 1. Index 11 is a better regression case. The label is stop sign and its dataset ID is 13. Adding one to the model index emits 12. Testing only person lets this error pass.

![Model index 11 maps to stop sign; the COCO ID skips 12 and becomes 13.](/assets/engineering-notes-d-20261208/rknn-yolo-class-index-coco-category-id-en.webp)

*Model index 11 maps to stop sign; the COCO ID skips 12 and becomes 13.*

```python
category_by_index = {0: 1, 10: 11, 11: 13}
for index in (0, 10, 11):
    print(index, category_by_index[index])
assert category_by_index[11] == 13
```

## Ship the mapping with the model

Keep training label order and the target dataset's category table in the release. Check neighbouring classes and one after a gap against actual exported JSON. A wrong display label points to label order. If only evaluation is wrong, inspect the exporter first. Custom datasets need their own mapping.

A custom three-class dataset might use IDs 2, 7 and 19. Map each explicitly in training order. Flag an index outside the model's class count and check the release pairing before accepting an evaluation run.

**The overlay says “stop sign”. Why inspect the exported JSON?**

Keep one image with a single stop sign and save the index, displayed label and exported ID for the same box. If they read 11, stop sign, 11 in standard COCO 80-class order, fix the export mapping so the last value is 13. Repeat with the same image.

## Sources and related reading

- [Rockchip Model Zoo · YOLOv8](https://github.com/airockchip/rknn_model_zoo/blob/main/examples/yolov8/python/yolov8.py)
- [Why an RKNN detection disappears at the INT8 score threshold](/articles/rknn-int8-score-threshold-boundary/)
