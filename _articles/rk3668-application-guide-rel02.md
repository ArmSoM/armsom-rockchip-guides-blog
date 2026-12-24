---
title: "Moving from RK3588 to RK3668 on Linux: what to test first"
description: "Start on your current board. Check the binaries you ship, record a camera workload and save a baseline you can repeat when RK3668 hardware arrives."
excerpt: "Start on your current board. Check the binaries you ship, record a camera workload and save a baseline you can repeat when RK3668 hardware arrives."
translation_key: "rk3668-application-guide-rel02"
slug: "rk3668-application-guide-rel02"
lang: "en"
date: "2026-11-06"
last_modified_at: "2026-12-24"
author: "ArmSoM"
category: "ai"
products: ["Sige7"]
tags: ["RK3588","RK3668","Linux","AArch64","MIPI CSI"]
image: "/assets/rk3668-linux/stages-en.svg"
social_image: "/assets/rk3668-linux/stages-en.png"
social_image_alt: "Three camera tests"
---

A camera can deliver 30 frames per second on the preview screen and still lose frames when recording starts. If you change the board, kernel and encoder at once, you lose the best clue to the cause. Save one known workload on RK3588 before you move it.

The example uses an ArmSoM Sige7 running Linux. The RK3668 column in the worksheet stays empty until you can run the same test on a sample. There are no Sige8 benchmark results here.

## 1. Check the application and its shared libraries

On a Linux development machine with GNU Binutils, run the following from your release directory. Replace the two example paths with your executable and a camera library. These commands read the files without launching them.

```bash
export LC_ALL=C
readelf -h ./bin/vision | grep -E "Class:|Machine:"
readelf -h ./lib/libcamera_vendor.so | grep -E "Class:|Machine:"
readelf -d ./bin/vision | grep NEEDED
```

For a native 64-bit Arm build, look for **ELF64** and **AArch64** together. An ELF32 camera plug-in cannot load into an ELF64 process. Ask the supplier for an arm64 build or recompile it before changing boards. Repeat the check for libraries named by NEEDED and plug-ins loaded at runtime.

Matching headers are only a first check. Keep the exact OS image, kernel, C library, NPU runtime and driver versions with your results.

## 2. Add one workload at a time

For example, use the same sensor at 1920 × 1080 and 30 fps. Warm up for five minutes, then run each case three times for ten minutes. Keep the scene, model, input size, cooling and power supply fixed. Use the same SSD and codec settings when recording.

![Three camera tests](/assets/rk3668-linux/stages-en.svg)

| Run | Active stages | What to log |
|:--|:--|:--|
| A | Capture | Frame sequence gaps and actual frame rate |
| B | A + Inference | Input queue depth, inference time and p95 latency |
| C | B + Record | Write stalls, dropped frames and peak temperature |

Use the same monotonic clock for frame arrival and the final detection result. Match timestamps by frame ID. The 95th percentile (p95) is the time within which 95% of completed frames return a result. Count dropped frames separately so that skipping slow frames cannot make the run look faster.

## 3. Find the first run that changes

If A drops frames, start with the sensor mode, driver and capture buffers. If only B and C slow down, time resizing, color conversion and inference separately. If C alone stalls, compare encoder queue depth with write timestamps. Disable recording and repeat B before blaming the SSD.

## 4. Repeat on the new board

On the first RK3668 sample, verify one camera before adding a second. Check a fixed set of images against the original model outputs after conversion. Define the acceptable accuracy, latency and frame loss before comparing the runs. If the camera or driver changes, record that difference next to the result.

**[Download the blank RK3588 and RK3668 test sheet (CSV)](/assets/rk3668-linux/rk3588-rk3668-en.csv)**

## Boards and references

- [Rockchip RK3668 specifications and sample schedule](https://www.armsom.org/post/rk3668-application-guide-44-tops-npu-all-9-slides-and-pdf-download)
- [See the ArmSoM Sige8 RK3668 SBC design and planned interfaces](https://www.armsom.org/armsom-sige8)
- [ArmSoM Sige7 hardware and software documentation](https://docs.armsom.org/armsom-sige7)
- [GNU Binutils · readelf](https://sourceware.org/binutils/docs/binutils/readelf.html)
