---
title: 'Moving an RKNN model from RK3588 to RK3576: what to reconvert and verify'
description: For platforms that are both supported by RKNN tools, the compilation targets and runtime constraints must still be checked.
excerpt: For platforms that are both supported by RKNN tools, the compilation targets and runtime constraints must still be checked. Use ONNX, calibration samples, and conversion scripts as source assets to save unambiguous conversion results for each target. In this way, the detection model that passed on Sige7 can be transplanted to Sige5 in an orderly manner.
translation_key: rockchip-npu-model-cross-target
slug: rockchip-npu-model-cross-target
lang: en
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Use ONNX, calibration samples, and conversion scripts as source assets to save unambiguous conversion results for each target. In this way, the detection model that passed on Sige7 can be transplanted to Sige5 in an orderly manner.

## Keep the same starting point for comparison

First freeze the original model check value, the meaning of the input tensor and a set of images covering normal and boundary scenes. Explicitly set the target platform in the two conversion configurations and save operator or precision-related alarms. Do not label the target chip just by changing the file name.

## Compare which layer starts to change

Compare the original frame output, the converted output and the board end output in sequence. If the input data has changed due to color order or scaling strategy, input it uniformly first. To judge the classification, you can compare the top few and the confidence level. Judging detection also depends on the position of the frame and the post-processing threshold.

## Allow deployment to detect mismatches

Save the target board identification and model summary in the application configuration, and record the actual selected file during the loading phase. The regression report lists the accuracy rate, time-consuming distribution, and failed samples by board type to avoid treating a single example as "framed" as a cross-platform completion.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## Related questions

- [Shipping RKNN models with the right Rockchip runtime and system image](/articles/rockchip-rknn-host-runtime-manifest/)
- [When a Rockchip NPU predicts the same class: test RGB order and tensor layout](/articles/rockchip-rknn-rgb-bgr-probe/)
