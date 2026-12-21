---
title: Why an RKNN detection disappears at the INT8 score threshold
description: Trace one candidate from its raw integer score through dequantization and the comparison in post-processing.
excerpt: Trace one candidate from its raw integer score through dequantization and the comparison in post-processing.
translation_key: rknn-int8-score-threshold-boundary
slug: rknn-int8-score-threshold-boundary
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: ai
products: []
tags:
- RKNN
- INT8
- post-processing
image: /assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp
social_image: /assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp
social_image_alt: Three adjacent integers on the same output tensor map to scores around the threshold
---

## Find the score tensor

Keep the image, model and candidate location fixed. Record the output index, data type, quantization method, scale and zero point. Box coordinates, class scores and an auxiliary score sum can have separate parameters. If the runtime returns floats, use those values directly.

## Work across the boundary

For a per-tensor affine output that already represents a score, use (q − zp) × scale. With scale 0.02 and zp −5, integers 19, 20 and 21 give 0.48, 0.50 and 0.52. At a threshold of 0.50 the middle candidate is a test of the comparison operator: greater-than excludes equality.

```text
scale = 0.02     zp = -5
q = 19     (19 + 5) × 0.02 = 0.48
q = 20     (20 + 5) × 0.02 = 0.50
q = 21     (21 + 5) × 0.02 = 0.52
```

![Three adjacent integers on the same output tensor map to scores around the threshold](/assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp)

## Follow one candidate

Log the integer and restored value at that location, then count boxes after prefiltering, class selection and NMS. If the output is a logit, apply the model’s activation before using a probability threshold. Record signedness, rounding and the actual comparison before changing global thresholds.

Use the three values as a post-processing regression case. Count candidates before NMS. Comparing the reconstructed scores, a strict threshold keeps one candidate and an inclusive threshold keeps two. A discrepancy here narrows the investigation to the earlier filters.

## Sources and related reading

- [Rockchip · RKNN Model Zoo / YOLOv8 postprocess.cc](https://github.com/airockchip/rknn_model_zoo/blob/main/examples/yolov8/cpp/postprocess.cc)
- [RKNN2 SDK V2.5.0 · Quantization, hybrid quantization and QAT](/articles/rknn-v250-sdk-guide-quantization/)
