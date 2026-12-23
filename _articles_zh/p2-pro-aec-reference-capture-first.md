---
title: P2 Pro 先录音再播放，为什么 AEC 回采声道没声音？
description: 先录后放时麦克风正常，回采声道却静音。用两轮 ALSA 录放、运行中的 hw_params 和一对长短音，分清时钟切换、增益和声道映射问题。
excerpt: 先录后放时麦克风正常，回采声道却静音。用两轮 ALSA 录放、运行中的 hw_params 和一对长短音，分清时钟切换、增益和声道映射问题。
translation_key: p2-pro-aec-reference-capture-first
slug: p2-pro-aec-reference-capture-first
lang: zh
date: '2026-12-23'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- RK3308B-S
- Linux
- ALSA
- AEC
- Audio
image: /assets/fae-engineering-20261223/p2-pro-aec-reference-capture-first-en.webp
social_image: /assets/fae-engineering-20261223/p2-pro-aec-reference-capture-first-en.webp
social_image_alt: 录放各持续 8 秒，A 先录，B 先放。回采中两段音的预期起点分别为第 5、7 秒和第 1、3 秒。
---

语音终端开机就开始听，稍后才播放提示音。麦克风录到了提示音，对端却听见很重的回声。把启动顺序反过来，回声又消失了。**先把送入声学回声消除（AEC）之前的麦克风和播放参考分开检查。** 如果只有先录后放时参考声道丢失，先比对两条流运行时的采样率、时钟来源和播放增益，再决定是否调整算法。

以 [ArmSoM P2 Pro](https://www.armsom.org/p2pro)（RK3308B-S）为例。[硬件文档](https://docs.armsom.org/armsom-p2pro)列出 40 针排针上的 MIC、PDM/I²S 和线路输出。这里假定项目已经接好模拟回采电路，或由驱动把播放数据送入采集通道。仅接麦克风和扬声器，无法凭空多出一路独立参考。Rockchip 指南覆盖 Linux 4.19、5.10、6.1。下文要求全双工 ALSA、可读的 PCM 状态、Bash、alsa-utils、diff 和 Python 3。

## 1. 找到真正的参考声道

沿原理图和驱动配置，先写下哪一声道是麦克风、哪一声道取自播放链路。只对麦克风说话时，数字参考应保持安静。播放测试音时，麦克风也可能收到空气传播的声音，单看波形相似很容易认错。

```bash
uname -r
cat /proc/asound/cards
arecord -l
aplay -l
```

下面用 48 kHz、S16_LE、双声道播放和四声道录音举例。实际通道数必须匹配硬件。多 DAI 配置中的 `capture,channel-mapping = <2 2>` 合计四路，无法据此推断第几路是参考。若报 `Channels count non available`，先解决通道数与驱动能力的冲突。

## 2. 用同一个文件互换启动顺序

在一个空目录中生成 8 秒立体声。第 3 秒开始播放 1 秒的 1 kHz 音调，第 5 秒再播放半秒。峰值 2048，约为 −24 dBFS。先用较低音量确认输出清晰、没有削顶，固定音量及路由后再做两轮测试。

```bash
python3 - <<'PY'
import math, struct
fs = 48000
with open("probe.raw", "wb") as f:
    for n in range(8 * fs):
        t = n / fs
        on = 3 <= t < 4 or 5 <= t < 5.5
        phi = 2 * math.pi * 1000 * t
        v = round(2048 * math.sin(phi)) if on else 0
        f.write(struct.pack("<hh", v, v))
PY
```

![录放各持续 8 秒，A 先录，B 先放。回采中两段音的预期起点分别为第 5、7 秒和第 1、3 秒。](/assets/fae-engineering-20261223/p2-pro-aec-reference-capture-first-en.webp)

*横轴从每轮第一条流启动算起。绿色条内的时间从各自录音文件开头算起。浅绿色标记表示预期位置，未计入设备延迟。*

将下一段保存为 `ab.sh`。`C,D` 是录音卡号和设备号，`P,Q` 是播放卡号和设备号。按上面的列表修改，`N` 填实际录音通道数。执行 `bash ab.sh`。脚本用 `hw:` 直接访问硬件，设备必须支持这些参数且未被其他应用占用。先保存应用出现问题时的参数，方便与这组固定采样率的对照实验比较。

```bash
set -eu
C=0 D=0
P=0 Q=0
N=4
record() {
  arecord -D "hw:$C,$D" -t raw -f S16_LE -r 48000 \
    -c "$N" -d 8 "$1.raw"
}
play() {
  aplay -D "hw:$P,$Q" -t raw -f S16_LE -r 48000 \
    -c 2 probe.raw
}
run() {
  if [ "$1" = A ]; then
    record A & a=$!
    sleep 2
    play & b=$!
  else
    play & a=$!
    sleep 2
    record B & b=$!
  fi
  sleep 3.4
  for p in /proc/asound/card"$C"/pcm"$D"c/sub* \
           /proc/asound/card"$P"/pcm"$Q"p/sub*; do
    echo "$p"
    cat "$p/status" "$p/hw_params"
  done > "$1.pcm"
  amixer -c "$P" contents > "$1.mix"
  wait "$a"
  wait "$b"
}
run A
sleep 2
run B
cat A.pcm B.pcm
diff -u A.mix B.mix || test "$?" -eq 1
```

两轮分别保存原始录音、运行时 PCM 参数和播放卡混音器状态。检查 `A.pcm` 和 `B.pcm`，找出同时显示 `RUNNING` 的采集端（`c`）与播放端（`p`），核对 `rate`、`format`、`channels`。若只有 `closed`、出现 xrun 或任一命令报错，先解决录放问题，再重测。

## 3. 在录音文件里找一长一短

每轮两条流重叠约 6 秒。A 先录 2 秒，第一段音预计在录音第 2 + 3 = 5 秒出现，第二段约在第 7 秒。B 先放 2 秒，所以起点约在第 1、3 秒。实际启动和缓冲会产生偏移。拿两份文件的第 1 秒直接比较，会把 A 的正常静音误判成丢失。

下面按每 0.25 秒一个窗口输出各声道的绝对峰值。把第一行的 `4` 改为 `N` 的值。四声道文件应为 48,000 × 8 × 4 × 2 = 3,072,000 字节。长度只能确认数据量。

```bash
python3 - 4 <<'PY'
from array import array
from pathlib import Path
import sys
nc, step = int(sys.argv[1]), 12000
for name in ("A.raw", "B.raw"):
    x = array("h")
    x.frombytes(Path(name).read_bytes())
    if sys.byteorder != "little":
        x.byteswap()
    if len(x) != 8 * 48000 * nc:
        raise SystemExit("Check size: " + name)
    for ch in range(nc):
        s = x[ch::nc]
        peaks = []
        for k in range(0, len(s), step):
            chunk = s[k:k+step]
            peaks.append(max(map(abs, chunk)))
        print(name, "ch", ch + 1, *peaks)
PY
```

每行从声道号后读 32 个数。理想数字回采在 A 的第 21–24、29–30 格升高，在 B 的第 5–8、13–14 格升高，从 1 开始计数。模拟回采有底噪，找相对背景升高的一长一短，别把任何非零值都当作成功。

## 4. 根据两轮结果决定下一步

| 现象 | 优先检查 |
|---|---|
| 仅 A 缺参考 | 共享时钟、采样率 |
| 增益有变化 | 播放开关、增益 |
| 都缺参考 | 通道顺序、取样点 |
| 都有但仍回声 | 应用的 AEC 输入 |

**仅 A 缺参考且麦克风正常。** 若共用 I²S 时钟，检查后打开的流是否改变采样率。硬件端统一速率，应用需要其他速率时在上层重采样。相同的速率数字还不能证明共用时钟。

**播放增益不同。** 对照两个 `.mix` 文件中的播放开关和增益。模拟回采可能未达到有效电平。固定相同且不削顶的增益复测。

**两轮都缺参考。** 先确认测试音确实走了这条输出，再核实通道顺序、模拟取样点或数字回采开关。

**两轮都有长短音，应用仍有回声。** 在应用送入 AEC 的位置再抓一次数据，查混音、重采样、参考延迟和长期漂移。

**通路验收条件**是两种顺序各重复三次，参考声道都能辨认出两个标记，麦克风独立有效，录放无溢出或欠载。这是建议的复测方法。验收通过后，还要用真实语音验证单讲和双讲时的消回声效果。

## 5. 参考资料与后续检查

- Rockchip, *Rockchip\_Developer\_Guide\_AEC\_Audio\_CN*, V1.0.0 (2026-05-06)，第 1、3–4、7、12、27–28 页，重点见 §4.2–4.4。
- [Linux 内核的 ALSA 状态文件](https://docs.kernel.org/sound/designs/procfile.html) · [arecord 与 aplay 参数](https://manpages.debian.org/bookworm/alsa-utils/arecord.1.en.html)
- [P2 Pro 麦克风声道映射](/zh/articles/p2pro-alsa-input-channel-map/) · [双路录音时钟漂移](/zh/articles/p2-pro-audio-clock-drift-two-markers/) · [音频增益标定与 VQE 调试](/zh/articles/rockchip-audio-algorithm-effect-tuning/)
