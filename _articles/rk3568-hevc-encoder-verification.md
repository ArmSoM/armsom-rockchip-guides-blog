---
title: "What H.265 resolution can RK3568 encode? How to verify 1080p60"
description: "Rockchip specifies 1080p60 HEVC encoding. Use a 600-frame input, a hardware encoder and an independently counted output to check your board image."
excerpt: "Rockchip specifies 1080p60 HEVC encoding. Use a 600-frame input, a hardware encoder and an independently counted output to check your board image."
translation_key: "rk3568-hevc-encoder-verification"
slug: "rk3568-hevc-encoder-verification"
lang: "en"
date: "2026-12-08"
author: "ArmSoM"
category: "media"
products: ["Sige3"]
tags: ["RK3568", "H.265", "GStreamer", "MPP"]
image: "/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp"
social_image: "/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp"
social_image_alt: "Rockchip RK3568 block diagram with video processing engines"
---

**Rockchip specifies H.265 hardware encoding at 1920 × 1080 and 60 frames per second on RK3568.** The 4K60 entry on the same product page refers to decoding. A recording product also needs its input, encoder and storage to sustain the target together. The following procedure lets you test your own build; the specification is the reference point for the test. [Rockchip RK3568 product specifications](https://www.rock-chips.com/a/en/products/RK35_Series/2021/0113/1276.html)

![Rockchip RK3568 block diagram with video processing engines](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)

## Count a known number of frames

On a Linux image with Rockchip's GStreamer MPP plugin, run `gst-inspect-1.0 mpph265enc`. Record the plugin version and supported input caps. If the element is missing, check the image's hardware encoder integration. Substituting a software encoder would measure a different path. [Rockchip MPP](https://github.com/rockchip-linux/mpp)

Use a writable directory with free space and a fresh output filename for each run. This live source sends 600 NV12 frames at a nominal 60 fps, or about ten seconds of input.

```bash
time gst-launch-1.0 -e videotestsrc is-live=true num-buffers=600 \
  ! 'video/x-raw,format=NV12,width=1920,height=1080,framerate=60/1' \
  ! mpph265enc ! h265parse ! mp4mux ! filesink location=test-1080p60.mp4
ffprobe -v error -select_streams v:0 -count_frames \
  -show_entries stream=codec_name,width,height,avg_frame_rate,nb_read_frames,duration \
  -of default=noprint_wrappers=1 test-1080p60.mp4
```

Look for `hevc`, 1920×1080 and 600 counted frames. Compare the stream duration with elapsed wall time. An output tagged 60 fps that takes much longer than ten seconds to produce deserves investigation. The synthetic source also consumes CPU. Save utilization and any GStreamer warnings alongside the output.

## Repeat with the production camera and storage

Replace the synthetic source with the board's working capture path and record the negotiated input format and frame rate. Write to the medium your product uses. Run until temperature stabilizes, and compare input count, output count, elapsed time and storage errors. Add preview or inference last, rerunning the same measurement after each change. This yields a board-specific result and a way to isolate the stage responsible for dropped frames. [Sige3 hardware guide](https://docs.armsom.org/armsom-sige3) · [RK3568 datasheet guide](/articles/rk3568-datasheet-v12/)
