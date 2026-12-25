---
title: Sige5 的 CSI-2 每行只传 12 µs，为什么一帧仍要 33 ms？
description: 用 ArmSoM Sige5 的 RK3576 相机链路做例子，从 RAW10 的字节数算出每行发送时间，再用 V4L2 和示波器核对行周期、帧率和链路频率。
excerpt: 用 ArmSoM Sige5 的 RK3576 相机链路做例子，从 RAW10 的字节数算出每行发送时间，再用 V4L2 和示波器核对行周期、帧率和链路频率。
translation_key: sige5-csi2-raw10-line-timing
slug: sige5-csi2-raw10-line-timing
lang: zh
date: '2026-12-25'
author: ArmSoM Editorial
category: camera
products:
- Sige5
tags:
- RK3576
- Linux
- V4L2
- CSI-2
- D-PHY
- RAW10
image: /assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp
social_image: /assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp
social_image_alt: 两条 D-PHY 数据通道发送一行 RAW10，示例中分别用时 12 和 30 微秒，下一行在 29.63 微秒开始
---

**12 µs 是一行有效像素占用链路的时间。33.33 ms 是前后两帧起点的间隔。** 示波器上看到短短一段高速活动，不能拿它直接乘以 1080 来算帧率。先把光标放在相邻两行的同一位置，再把时基拉长，找相邻两帧的起点。

以 [ArmSoM Sige5](https://www.armsom.org/sige5) 的 RK3576 和 Linux 6.1 BSP 为例。[板卡文档](https://docs.armsom.org/armsom-sige5)列出两组 4-lane MIPI CSI 接口。下面假设其中一组接了只启用两条数据通道的相机。算例独立设计，采用线性 RAW10、单虚拟通道、每个有效行一个长包，且传感器按固定行节拍发包。实际模组支持哪些模式，要查它的模式表。

## 先看传感器实际在发什么

在装有 `v4l-utils` 的板上运行以下命令。顺着已启用的链路，从传感器经过 D-PHY、CSI-2 接收器找到对应的 CIF 采集节点。如果有多个接口，先[核对 VICAP 与物理接口的对应关系](/zh/articles/rockchip-vicap-camera-channel-mapping/)。

```bash
uname -r
v4l2-ctl --version
for m in /dev/media*; do
  echo "$m"
  media-ctl -d "$m" -p
done
```

把下面两个示例路径替换为传感器子设备和对应的视频节点，后续命令在同一个终端运行。

```bash
S=/dev/v4l-subdev2
C=/dev/video0
v4l2-ctl -d "$S" --list-ctrls-menus
v4l2-ctl -d "$C" --get-fmt-video
```

从传感器源端的媒体总线格式确认位深。视频节点可能把每个像素放进 16 位的内存单元，甚至已经输出 NV12。用这些缓冲区的行跨度倒推线上数据量会算错。实际通道数要对照[硬件连接](/zh/articles/rk3576-camera-hardware-design/)、设备树端点和当前传感器模式。

如果 `link_frequency` 是 V4L2 整数菜单，先用当前索引找到菜单里的频率值，单位为 Hz。驱动没有导出时查对应的模式表。按 [Linux 的 D-PHY 换算关系](https://docs.kernel.org/driver-api/media/tx-rx.html)，400 MHz 对应每条通道 800 Mb/s。这里的频率、传感器外部参考时钟和像素阵列时钟各有用途。

## 一行的时间够不够

假设分辨率为 1920 × 1080，帧率为 30 fps，包含垂直消隐的总行数为 1125。每 4 个 RAW10 像素占 5 字节，所以一行是 `1920 ÷ 4 × 5 = 2400` 字节。两条通道的合计速率为 1600 Mb/s，传完 19200 位像素数据需要 12 µs。

每帧时间为 `1 ÷ 30` 秒。按 1125 行均分，行周期约为 29.63 µs。这里的总行数来自假设的传感器时序，不能直接用输出高度代替。遇到裁剪或合并像素的模式，按[传感器时序说明](https://docs.kernel.org/userspace-api/media/drivers/camera-sensor.html)核对行长、消隐和像素速率。

![两条 D-PHY 数据通道发送一行 RAW10，示例中分别用时 12 和 30 微秒，下一行在 29.63 微秒开始](/assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp)

*两种假设速率共用同一个行周期。上方还剩 17.63 µs，下方仅像素就超出 0.37 µs。图中只计算有效载荷。*

把链路频率假设为 160 MHz，合计仍有 640 Mb/s，高于有效图像的平均需求 622.08 Mb/s。可是每行要用 30 µs，下一行已经开始。固定节拍下仅有效载荷就需要 `19200 × 1125 × 30 = 648 Mb/s`。这是判断某个组合能否成立的下限，未计包头、校验字段和高速状态切换。

在电脑上运行下面的 Python 3 算例。`margin` 是每行扣除像素传输后的剩余时间。负值足以排除此组合，正值还要留给协议开销。

```python
w, h, fps, vtotal = 1920, 1080, 30, 1125
lanes, bpp = 2, 10
assert w % 4 == 0 and vtotal >= h
line_bits = w * bpp
line_us = 1e6 / (fps * vtotal)
print("bytes/line", line_bits // 8)
print("payload Mb/s", line_bits * h * fps / 1e6)
print("line us", round(line_us, 3))
print("frame ms", round(1000 / fps, 3))

for link_mhz in (400, 160):
    total_mbps = 2 * link_mhz * lanes
    payload_us = line_bits / total_mbps
    print(f"{total_mbps} Mb/s  {payload_us:.2f} us  "
          f"margin {line_us - payload_us:+.3f} us")
```

## 在波形上分三次量

1. 先看数据通道。以 5 µs/格起步，找到一段高速活动。实测包络包含开销，通常比有效载荷计算值长。若时钟连续运行，时钟通道本身很难指出每行的边界。
2. 在有效图像区选择同类包，从第一个起点量到第十一个起点，再除以 10。这样测得的是十个行间隔的平均值。不要跨过帧间消隐。
3. 换到 10 ms/格，用同一虚拟通道的帧起点量帧周期。看不到明确分界时用协议解码器确认帧开始包。仅凭脉冲宽度无法确定数据类型。

在链路已经配好、采集节点空闲时，先保存原有内核日志，再抓取 300 帧并检查新增消息。30 fps 下采集约需 10 秒，启动和调度会影响总耗时。

```bash
v4l2-ctl -d "$C" --stream-mmap=4 --stream-poll \
  --stream-count=300 --stream-to=/dev/null
dmesg | grep -Ei 'rkcif|csi.?2|dphy|sot|ecc|crc' | tail -n 40
```

## 对照结果决定下一步

| 现象 | 优先检查 |
| --- | --- |
| 行内活动偏长 | 位深与通道数 |
| 行间隔变长 | 行长与像素速率 |
| 行稳、帧变慢 | 消隐与自动曝光 |
| 时序对、帧出错 | 接收配置与信号 |

如果波形符合预期却新增 SoT、ECC 或 CRC 报错，核查实际发射速率、接收器配置与排线连接。做低速对照时应选择传感器支持的完整模式，收发两端同步匹配。单改接收侧声明不会改变线上速率。

验收时保留模式、通道数、两个时间间隔、完成帧数和错误增量。重复采集，确认时序在模组容差内、每轮都收到 300 帧且没有新增链路错误。若只有应用丢帧，再查[缓冲区与内存预算](/zh/articles/rk3576-camera-memory-budget/)。

## 适用边界与资料

Rockchip, *MIPI CSI2 波形分析 (FAE)*, v1.0 (2022-09-04)，草稿，第 1、4–9、11–14 页。本文为独立计算示例，未在板上实测。C-PHY、HDR 多曝光、多个虚拟通道交错或桥接器缓存重排时，需要按实际打包和发送节奏重新建模。
