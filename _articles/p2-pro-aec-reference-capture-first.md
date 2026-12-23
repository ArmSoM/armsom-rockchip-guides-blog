---
title: P2 Pro AEC troubleshooting when the reference goes silent if capture starts first
description: Swap the start order of two ALSA streams and use a pair of tone bursts to check the playback reference, shared clock and gain before tuning echo cancellation.
excerpt: Swap the start order of two ALSA streams and use a pair of tone bursts to check the playback reference, shared clock and gain before tuning echo cancellation.
translation_key: p2-pro-aec-reference-capture-first
slug: p2-pro-aec-reference-capture-first
lang: en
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
social_image_alt: Eight-second capture and playback runs. The reference bursts start near 5 and 7 seconds in A, and near 1 and 3 seconds in B.
---

A voice terminal starts listening at boot and plays a prompt a few seconds later. The microphone picks up the prompt and a remote caller hears an echo. Starting playback first seems to fix it. **Inspect the microphone and the playback reference separately, upstream of acoustic echo cancellation (AEC).** If the reference disappears only when capture starts first, compare the active sample rates, clock sources and playback gains before touching the filter.

Consider an [ArmSoM P2 Pro](https://www.armsom.org/p2pro) with the RK3308B-S. Its [hardware documentation](https://docs.armsom.org/armsom-p2pro) lists MIC, PDM/I²S and line outputs on the 40-pin header. This test assumes your design already feeds an analog tap or a digital copy of playback into a capture channel. Connecting a microphone and a speaker alone does not create that reference. The Rockchip guide covers Linux 4.19, 5.10 and 6.1. You need full-duplex ALSA, readable PCM status files, Bash, alsa-utils, diff and Python 3.

## 1. Identify the reference channel

Trace the microphone and the playback tap through the schematic and driver configuration. With playback silent, speaking into the mic should leave a digital reference quiet. During playback the mic may also pick up the tones through the air. Similar waveforms alone can be misleading.

```bash
uname -r
cat /proc/asound/cards
arecord -l
aplay -l
```

The example uses 48 kHz S16_LE, stereo playback and four capture channels. Match your hardware. In a multi-DAI design, `capture,channel-mapping = <2 2>` adds up to four capture channels but does not identify the reference by itself. Resolve `Channels count non available` against the channel map and driver limits before testing.

## 2. Reverse the order with one test file

In an empty directory generate eight seconds of stereo PCM. A 1 kHz tone plays for one second at 3 s and for half a second at 5 s. Its peak is 2048, about −24 dBFS. Start at low volume, verify clean output without clipping, then keep the volume and route fixed.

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

![Eight-second capture and playback runs. The reference bursts start near 5 and 7 seconds in A, and near 1 and 3 seconds in B.](/assets/fae-engineering-20261223/p2-pro-aec-reference-capture-first-en.webp)

*The top axis starts with the first stream in each run. Labels inside the green bars count from the start of each recording. Pale green shows expected bursts before device latency.*

Save the next block as `ab.sh`. Set `C,D` to the capture card and device numbers, `P,Q` to the playback pair and `N` to the capture channel count. Run `bash ab.sh`. The `hw:` devices must support these parameters directly and be free of other clients. Record the failing application's parameters before stopping it so you can compare them with this fixed-rate test.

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

Each run saves raw audio, PCM settings and a snapshot of the playback mixer. In `A.pcm` and `B.pcm`, locate the capture (`c`) and playback (`p`) substreams that both report `RUNNING`. Check `rate`, `format` and `channels`. If you see only `closed`, an xrun or a command error, correct the stream setup and repeat.

## 3. Find the long burst and the short one

The streams overlap for about six seconds. In A, capture leads by two seconds. Expect the bursts at 2 + 3 = 5 s and 7 s into the recording. In B, playback leads by two seconds, so expect them near 1 s and 3 s. Startup and buffering add some offset. Comparing both files at 1 s would flag perfectly normal silence in A as a failure.

This reader prints one absolute peak per channel per 0.25 s. Replace `4` on the first line with the value of `N`. A four-channel file should hold 48,000 × 8 × 4 × 2 = 3,072,000 bytes. Size checks the amount of data only.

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

Read the 32 values after each channel number. Counting from one, an ideal digital reference rises in windows 21–24 and 29–30 in A, and 5–8 and 13–14 in B. For an analog tap, look for the long and short bursts above the noise floor. A nonzero peak alone proves little.

## 4. Choose the next measurement

| Observation | What to check |
|---|---|
| Only A loses the reference. The mic works. | If the paths share an I²S clock, check whether opening the second stream switches rates. Keep the hardware rate common and resample upstream if needed. Matching rate values alone cannot prove a shared clock. |
| Playback gain changes between runs | Compare playback switches and gains in the two `.mix` files. An analog tap may receive too little signal. Repeat at the same gain without clipping. |
| Both runs lack a reference | Confirm channel order, the analog tap or the digital loopback control. Verify that the tones actually reach the selected output. |
| Both runs show the pattern but the app still echoes | Capture again at the AEC input in the application. Check mixing, resampling, reference delay and long-term drift. |

**A suggested path check** is to repeat each order three times. Both bursts should be identifiable on the reference every time, with an independent working mic and no overruns or underruns. Then assess cancellation with real speech, both with one speaker and during double-talk.

## 5. References and further tests

- Rockchip, *Rockchip\_Developer\_Guide\_AEC\_Audio\_CN*, V1.0.0 (2026-05-06), pp. 1, 3–4, 7, 12, 27–28, especially §§4.2–4.4.
- [ALSA status files in Linux](https://docs.kernel.org/sound/designs/procfile.html) · [arecord and aplay options](https://manpages.debian.org/bookworm/alsa-utils/arecord.1.en.html)
- [P2 Pro microphone mapping](/articles/p2pro-alsa-input-channel-map/) · [Measure drift with two markers](/articles/p2-pro-audio-clock-drift-two-markers/) · [Gain calibration and VQE tuning](/articles/rockchip-audio-algorithm-effect-tuning/)
