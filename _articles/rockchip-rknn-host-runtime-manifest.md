---
title: Shipping RKNN models with the right Rockchip runtime and system image
description: The model file is named "latest version" and can hardly be used to locate faults on site.
excerpt: The model file is named "latest version" and can hardly be used to locate faults on site. A reliable RKNN delivery must be able to answer which SoC the model was converted to, which tool set was used to generate it, and which target image it was verified on. Delivering these facts together with the model is more efficient than storing a separate transformation script.
translation_key: rockchip-rknn-host-runtime-manifest
slug: rockchip-rknn-host-runtime-manifest
lang: en
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

A reliable RKNN delivery must be able to answer which SoC the model was converted to, which tool set was used to generate it, and which target image it was verified on. Delivering these facts together with the model is more efficient than storing a separate transformation script.

## Leave an identity for each product

Record the check values, conversion tool version, target platform, input size, quantization configuration and sample input of the original model and RKNN file. The board end then records the actual loaded runtime, driver information, system image and application version. The libraries installed on the development machine do not represent the ones loaded by the target process.

## Put a recognizable acceptance picture

Select a picture whose location, category and quantity are easy to manually check, and save the tolerance between the input preprocessing results and the expected output. After deployment, run the official reference program first, and then run the business program. When the former succeeds and the latter fails, the scope can be narrowed down to input processing, linking, or post-processing.

## How to roll back when a problem occurs

Keep the last passed model, program and operating environment description in groups. If an abnormality occurs after replacing the model, first use the original acceptance diagram to recheck, and then perform single-variable rollback. This record can also help the two teams confirm whether the "same model" is really the same document.

## What to save in a row when deploying and handing over

| object | Questions that must be answered |
| --- | --- |
| Model | What is the target SoC and file summary? |
| Conversion | Which version of the tool processed which set of input |
| Board end | Which library is actually loaded by the application? |
| Acceptance | What output and tolerance does the fixed input correspond to? |

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## Related questions

- [Moving an RKNN model from RK3588 to RK3576: what to reconvert and verify](/articles/rockchip-npu-model-cross-target/)
- [Tracking Radxa and ArmSoM system images by source, checksum and board revision](/articles/radxa-download-image-provenance/)
