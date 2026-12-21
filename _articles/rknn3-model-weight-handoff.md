---
title: "RKNN3 deployment on RK3572: keep the .rknn and .weight files together"
description: "Use the YOLOv6 example to distinguish file transfer errors, runtime compatibility and preprocessing changes when moving a model between boards."
excerpt: "Use the YOLOv6 example to distinguish file transfer errors, runtime compatibility and preprocessing changes when moving a model between boards."
translation_key: "rknn3-model-weight-handoff"
slug: "rknn3-model-weight-handoff"
lang: "en"
date: "2026-12-08"
author: "ArmSoM"
category: "ai"
products: []
tags: ["RKNN3", "RK3572", "YOLOv6", "deployment"]
image: "/assets/guides-20261208/rknn3-model-manifest.webp"
social_image: "/assets/guides-20261208/rknn3-model-manifest.webp"
social_image_alt: "RKNN3 model, weights and reference image in one checksum manifest"
---

A YOLOv6 demo runs on the development bench. A colleague copies the `.rknn` file to a second RK3572 and the application fails before processing its first frame. The Rockchip RKNN3 example also takes a `.weight` file from the same conversion. Identical filenames from two different builds can hide a mismatched pair. [Rockchip YOLOv6 example](https://github.com/airockchip/rknn3-model-zoo/blob/main/examples/yolov6/README.md)

![RKNN3 model, weights and reference image in one checksum manifest](/assets/guides-20261208/rknn3-model-manifest.webp)

## Generate the manifest where the reference result worked

Run the first command in the model directory that produced your reference output. Include the checksum file in the delivery. At the destination, run the second command from the same relative directory.

```bash
sha256sum yolov6n.rknn yolov6n.weight bus.jpg > SHA256SUMS
# At the receiving end
sha256sum -c SHA256SUMS
```

Document the conversion target, Toolkit and Runtime versions, source model, input size, color order, normalization and calibration dataset version. A checksum verifies that the bytes arrived intact. It takes a reference input to determine whether the application uses them correctly on the target.

## Locate the first failing stage

| Symptom | First evidence to collect |
| --- | --- |
| The application cannot open the model | Current directory, paths, sizes, read permissions and presence of the paired weights |
| Files open but initialization fails | Conversion target, supported Runtime/driver combination and application build |
| Inference completes with shifted boxes | Resize scale, padding, RGB/BGR order, thresholds, labels and postprocessing revision |
| The first image works, a later one fails | Failing input, buffer ownership, synchronization and cleanup sequence |

## Deliver a reference image with the release

Save a shareable image and its hash, expected class, approximate box coordinates and acceptable numeric tolerance. Run it through the unmodified demo first, then through your own application. If only your application's boxes move, log the resize and padding values before trying a new quantization run. Keep the model, weights and test fixture under one release identifier when switching to your own network. [RKNN3 Toolkit](https://github.com/airockchip/rknn3-toolkit) · [ArmSoM NPU getting-started guide](/articles/rockchip-npu-rknn2-rknn3-getting-started/)
