---
title: Sige7 上改了曝光，画面却没变？用 RK3588 的 RAW 帧验证
description: 在 ArmSoM Sige7 上用 V4L2 固定增益，按 A、B、A 三次采集 RKCIF 的 BG10 原图。通过同一灰块的绿色像素中位数，判断该查传感器驱动还是 ISP 自动曝光。
excerpt: 在 ArmSoM Sige7 上用 V4L2 固定增益，按 A、B、A 三次采集 RKCIF 的 BG10 原图。通过同一灰块的绿色像素中位数，判断该查传感器驱动还是 ISP 自动曝光。
translation_key: sige7-rk3588-raw-exposure-test
slug: sige7-rk3588-raw-exposure-test
lang: zh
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
social_image_alt: 固定增益下曝光设为 100、200、100，示例中绿色像素的中位数为 224、384、226
---

把 `exposure` 从 100 改成 200，读回也是 200，预览里的灰卡却没有变亮。**先固定增益，直接从 RKCIF 取三张 RAW，按低、高、低的顺序比较同一块灰卡。** 如果中间一张变亮，第三张又回到初始亮度附近，就有了传感器响应的证据。接下来查预览端的自动曝光和色调处理更有价值。

本文以 [ArmSoM Sige7](https://www.armsom.org/sige7) 的 RK3588 和 Rockchip Linux 5.10 BSP 为例，要求单摄、线性 Bayer 模式、可手动控制曝光，且 CIF 能单独输出 RAW。先按 [Sige7 文档](https://docs.armsom.org/armsom-sige7) 核对接口和系统镜像。USB 摄像头、直接输出 YUV 的模组和多曝光 HDR 不适用下面的像素算法。

## 先找出控制曝光和保存图像的两个节点

在测试板上用 `v4l-utils` 查看全部媒体设备。沿着传感器实体的已启用链路经过 D-PHY 和 CSI-2，找到同一路的 `stream_cif_mipi_id*`。传感器的子设备负责曝光，CIF 的视频节点负责采集。`rkisp_mainpath` 输出的 NV12 已经过 ISP 处理，不能直接代替这份 RAW。

```bash
uname -r
v4l2-ctl --version
for m in /dev/media*; do
  echo "$m"
  media-ctl -d "$m" -p
done
```

下面的编号仅为示例。把 `S` 和 `C` 换成实际节点，后续 Bash 命令在同一个终端运行。找不到传感器时，先按[媒体拓扑排查步骤](/zh/articles/pi-camera-to-rk-media-graph/)确认驱动和连接。

```bash
S=/dev/v4l-subdev2
C=/dev/video0
v4l2-ctl -d "$S" --list-ctrls
v4l2-ctl -d "$C" --list-formats-ext
v4l2-ctl -d "$C" --get-fmt-video
```

记下 `exposure` 的最小值、最大值和步长，同时记录 `analogue_gain`、`vertical_blanking` 和当前输出的 FourCC、尺寸、Bytes per Line。确认这三个控件都存在，且已经在目标模式下出图。曝光单位由驱动定义，100 不一定是 100 微秒。切换模式或改变垂直消隐后，需要重新查看曝光范围。

## 做一次能回到起点的曝光测试

用不闪烁的光源照亮静止的哑光灰卡，让画面中央落在均匀区域。先在测试环境停用会写入曝光或增益的 AIQ、自动曝光和预览程序。固定光圈、模拟和数字增益、帧长。先用相同的 A 值重复采集，记下自然波动有多大。

![固定增益下曝光设为 100、200、100，示例中绿色像素的中位数为 224、384、226](/assets/fae-engineering-20261224/sige7-rk3588-raw-exposure-test-en.webp)

*把曝光调回 A 是关键。起点和终点接近，才有理由把中间的变化归因于曝光。图中为计算示例。*

选两个有效且不饱和的曝光值。脚本假设 100 和 200 都合法，跳过 8 帧再保存一帧。若驱动生效较慢，增加跳过的帧数。请在可写的新目录运行，脚本会创建 `raw-aba` 并在子 Shell 退出时尝试恢复原曝光。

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

每次检查三项控件的输出。若增益、消隐变化或读回不符，舍弃这组。开流可能重新加载寄存器，控件读回也可能来自缓存。遇到异常时，在持续采集期间再读一次，并检查驱动开流时写寄存器的次序。完成后确认曝光已恢复，再恢复原来的相机服务。

## 从带行填充的 BG10 中取灰卡读数

下面只处理[标准 BG10](https://docs.kernel.org/userspace-api/media/v4l/pixfmt-srggb10.html)，每像素为小端 16 位字，低 10 位有效。若驱动使用紧凑 RAW10、高位对齐、额外文件头或其他 Bayer 顺序，先按实际格式解包。示例中宽 1920，每行有效数据占 3840 字节。行跨度若是 4096，行尾就有 256 字节填充。高 1080 的一帧共 `4096 × 1080 = 4423680` 字节。

在 `raw-aba` 的上一级运行 Python 3，把前三个参数换成实际宽、高、行跨度。脚本在中心 128 × 128 区域交替取两种绿色位置，输出文件名、8192 个绿色样本的中位数和达到 1023 的样本数。长度和高位检查只能排除部分格式错误。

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

假设黑电平为 64，三次中位数分别为 224、384、226。扣除黑电平后是 160、320、162。B 与 A1 的比值为 2，A2 与 A1 相差 2 个码值。只有已知真实黑电平、曝光值与积分时间成正比且传感器在线性区时，才适合讨论翻倍。这里用的是合成示例，不能当作板卡实测或验收门限。

## 根据结果决定下一步

| 现象 | 下一步 |
| --- | --- |
| B 上升，A2 回落 | AIQ 和色调 |
| RAW 不变 | 节点和寄存器 |
| A2 有偏差 | 查频闪和控制延迟 |
| 长度或数值异常 | 核对格式 |

如果 RAW 有响应而 NV12 不变，记录 AIQ 何时接管曝光。若 RAW 也不变，先排除暗部噪声和饱和，再核对曝光单位与开流初始化。若 A2 偏离基准，确认自动增益已停用，增加跳过的帧数再测。文件长度不对或出现大于 1023 的值时，先停下检查数据格式。

先看 B 的变化是否明显超过固定 A 时的波动，再看 A2 能否回到该范围。两项都可重复才算通过这项响应测试。需要追到驱动时看[传感器控制实现](/zh/articles/182-rockchip-camera-driver/)，回到预览链路时看[自动曝光与 3A](/zh/articles/077-rockchip-isp30-3a/)。

## 参考范围

Rockchip, *Rockchip Quick Start For Camera*, V1.0.0 (2024-04-07)，第 1、8–10、11–12、14、17–19 页。原指南覆盖 Linux 4.19 及以上的多个 Rockchip 平台。帧周期与消隐的关系见 [Linux 相机传感器文档](https://docs.kernel.org/userspace-api/media/drivers/camera-sensor.html)。本文的三次曝光对照和灰卡统计用于定位故障，不能替代完整的成像标定。
