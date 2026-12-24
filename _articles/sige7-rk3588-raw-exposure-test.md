---
title: Did exposure change on the Sige7? Check the RK3588 RAW frames
description: Run a low, high, low exposure sequence on the ArmSoM Sige7. Measure green samples from RKCIF to separate sensor control issues from ISP preview behavior.
excerpt: Run a low, high, low exposure sequence on the ArmSoM Sige7. Measure green samples from RKCIF to separate sensor control issues from ISP preview behavior.
translation_key: sige7-rk3588-raw-exposure-test
slug: sige7-rk3588-raw-exposure-test
lang: en
date: '2026-12-24'
author: ArmSoM Editorial
category: camera
products:
- Sige7
tags:
- RK3588
- Linux
- V4L2
- Bayer
- RKCIF
image: /assets/fae-engineering-20261224/sige7-rk3588-raw-exposure-test-en.webp
social_image: /assets/fae-engineering-20261224/sige7-rk3588-raw-exposure-test-en.webp
social_image_alt: Exposure settings of 100, 200 and 100 produce illustrative green medians of 224, 384 and 226 at fixed gain
---

You write 200 to `exposure` and read back 200, yet the gray card in the preview looks just as dark as it did at 100. **Hold gain constant and capture three RAW frames from RKCIF at low, high and low exposure.** If the middle frame brightens and the third returns close to the first, the sensor responds. You can now investigate what automatic exposure or tone mapping does to the preview.

This example uses the RK3588 on [ArmSoM Sige7](https://www.armsom.org/sige7) with a Rockchip Linux 5.10 BSP. Check the connector and image against the [Sige7 documentation](https://docs.armsom.org/armsom-sige7). You need one camera in a linear Bayer mode, manual exposure and independent RAW capture from CIF. The pixel analysis below excludes USB webcams, modules that send YUV and multi-exposure HDR.

## Identify the sensor and its capture node

Use `v4l-utils` to inspect every media device. Follow enabled links from the sensor through the D-PHY and CSI-2 receiver to the matching `stream_cif_mipi_id*` entity. The sensor subdevice accepts the control. The CIF video node supplies the samples. NV12 from `rkisp_mainpath` has already passed through the ISP.

```bash
uname -r
v4l2-ctl --version
for m in /dev/media*; do
  echo "$m"
  media-ctl -d "$m" -p
done
```

Replace the example `S` and `C` paths with your nodes. Keep using the same Bash session. If the sensor is absent, [trace the media graph](/articles/pi-camera-to-rk-media-graph/) before changing controls.

```bash
S=/dev/v4l-subdev2
C=/dev/video0
v4l2-ctl -d "$S" --list-ctrls
v4l2-ctl -d "$C" --list-formats-ext
v4l2-ctl -d "$C" --get-fmt-video
```

Record the minimum, maximum and step for `exposure`, the current `analogue_gain` and `vertical_blanking`, and the active FourCC, dimensions and Bytes per Line. Check that all three controls exist and the camera already streams in the intended mode. An exposure value of 100 need not mean 100 microseconds. Check the driver units and read the range again after changing mode or blanking.

## Return to the starting exposure

Fill the center of the frame with a stationary matte gray card under steady, flicker-free light. On the test setup, suspend preview and any AIQ or auto-exposure process that writes controls. Lock aperture, analog and digital gain, and frame length. Take several shots at A first to establish normal variation.

![Exposure settings of 100, 200 and 100 produce illustrative green medians of 224, 384 and 226 at fixed gain](/assets/fae-engineering-20261224/sige7-rk3588-raw-exposure-test-en.webp)

*Returning to the first setting tests whether the change follows exposure. The values illustrate the calculation.*

Choose two valid settings that avoid clipping. The example assumes 100 and 200 work in this mode. It skips 8 frames after each stream start. Increase that number for a slower sensor. Run in a fresh writable directory. The subshell creates `raw-aba` and attempts to restore the original exposure on exit.

```bash
(
  set -eu
  A=100
  B=200
  get_exp() {
    v4l2-ctl -d "$S" --get-ctrl=exposure | awk '$1=="exposure:" {print $2}'
  }
  old=$(get_exp)
  case "$old" in ''|*[!0-9]*) exit 1 ;; esac
  mkdir raw-aba
  cd raw-aba
  trap 'v4l2-ctl -d "$S" --set-ctrl="exposure=$old"' EXIT
  shot() {
    v4l2-ctl -d "$S" --set-ctrl="exposure=$2"
    test "$(get_exp)" = "$2"
    v4l2-ctl -d "$C" --stream-mmap=4 --stream-poll \
      --stream-skip=8 --stream-count=1 --stream-to="$1.raw"
    test -s "$1.raw"
    v4l2-ctl -d "$S" --get-ctrl=exposure,analogue_gain,vertical_blanking
    test "$(get_exp)" = "$2"
  }
  shot A1 "$A"
  shot B "$B"
  shot A2 "$A"
)
```

Compare all three controls after each capture. Discard runs with changing gain or blanking or a failed readback. A driver can return a cached value and reload registers at stream start. If in doubt, read the controls during a longer stream and inspect the startup write order. Verify restoration before resuming the original services.

## Read green samples without counting row padding

The script expects [standard BG10](https://docs.kernel.org/userspace-api/media/v4l/pixfmt-srggb10.html), with the low 10 bits of each little-endian 16-bit word carrying one sample. Packed RAW10, left-aligned data, file headers and other Bayer orders require a different reader. At 1920 pixels, a row contains 3840 active bytes. A stride of 4096 adds 256 bytes per row. For 1080 rows, expect `4096 × 1080 = 4423680` bytes.

Run Python 3 from the parent of `raw-aba`. Substitute the negotiated width, height and byte stride. The code takes both green positions in a central 128 × 128 patch. It reports the frame name, median of 8192 green samples and count at 1023. Length and upper-bit checks catch only some layout mistakes.

```python
from pathlib import Path
from statistics import median
from struct import unpack_from

w, h, stride = 1920, 1080, 4096
if stride < 2*w or min(w, h) < 128 or stride % 2:
    raise ValueError("Check BG10 geometry")
x0, y0 = (w//2 - 64) & ~1, (h//2 - 64) & ~1
for name in ("A1", "B", "A2"):
    data = Path("raw-aba", name + ".raw").read_bytes()
    if len(data) != stride*h:
        raise ValueError("Check frame length and stride")
    green = []
    for dy in range(128):
        row = unpack_from("<128H", data, (y0+dy)*stride + 2*x0)
        if max(row) > 1023:
            raise ValueError("Check packing or bit alignment")
        green.extend(row[1-(dy % 2)::2])
    print(name, median(green), green.count(1023))
```

For an illustrative black level of 64, medians of 224, 384 and 226 give corrected values of 160, 320 and 162. B divided by A1 is 2. A2 is just 2 counts above A1. Only expect doubling if the black level is known, the control scales with integration time and the sensor stays linear. These synthetic values illustrate the math and set no acceptance threshold.

## Decide what to inspect next

| Observation | Next check |
| --- | --- |
| B rises and A2 returns to the baseline range | If NV12 looks unchanged, check when AIQ takes control and inspect the ISP tone curve. |
| RAW barely changes | Exclude deep shadows, clipping and a wrong capture node. Check exposure units and startup registers. |
| A2 misses the baseline | Check flicker, automatic gain and control latency. Skip more frames and repeat. |
| Wrong length or samples above 1023 | Stop and verify stride, packing and bit alignment. |

Repeat the sequence. B should move clearly beyond the scatter measured at A, and A2 should fall back within it. For the two branches, see [sensor driver controls](/articles/182-rockchip-camera-driver/) and [ISP auto-exposure and 3A](/articles/077-rockchip-isp30-3a/).

## Scope and references

Rockchip, *Rockchip Quick Start For Camera*, V1.0.0 (2024-04-07), pp. 1, 8–10, 11–12, 14 and 17–19. The guide covers several Rockchip platforms running Linux 4.19 or later. See the [Linux camera sensor documentation](https://docs.kernel.org/userspace-api/media/drivers/camera-sensor.html) for how blanking affects the frame interval. This three-shot check tests response, leaving full image calibration for a separate step.
