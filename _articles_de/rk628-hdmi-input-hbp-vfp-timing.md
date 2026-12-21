---
title: Bildfehler am RK628F/H. Warum reagieren zwei HDMI-Quellen mit 1080p unterschiedlich?
description: Beide Quellen melden 1920×1080, aber nur eine zeigt links unten Fehler. Bei RK628F/H die horizontale hintere Schwarzschulter (HBP) und die vertikale vordere Schwarzschulter (VFP) vergleichen.
excerpt: Beide Quellen melden 1920×1080, aber nur eine zeigt links unten Fehler. Bei RK628F/H die horizontale hintere Schwarzschulter (HBP) und die vertikale vordere Schwarzschulter (VFP) vergleichen.
translation_key: rk628-hdmi-input-hbp-vfp-timing
slug: rk628-hdmi-input-hbp-vfp-timing
lang: de
date: '2026-12-18'
author: ArmSoM Editorial
category: camera
products:
- W3
tags:
- RK628F
- RK628H
- HDMI IN
- EDID
image: /assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp
social_image: /assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp
social_image_alt: Bei 1920 aktiven Pixeln ergeben sich für HBP 148 oder 560 Pixel.
---

## Empfänger identifizieren

Dem Anschluss im Schaltplan folgen. Die Registergrenze gilt für RK628F/H. Für den nativen HDMI-Eingang des RK3588 auf dem W3 gelten eigene Empfängerdaten. Für beide Quellen die realen Timings, den Pixeltakt und die EDID festhalten.

## Austastung aufschlüsseln

Bei progressiver Abtastung aktive Breite, vordere Schwarzschulter und Synchronimpuls von der gesamten Zeilenlänge abziehen. Im Rechenbeispiel ergibt B 560 Pixel und überschreitet das 9-Bit-Limit von 511. A liegt mit 148 darunter. Die übrigen Werte einzeln prüfen.

```text
HBP = Htotal − Hactive − HFP − Hsync
A   2200 − 1920 − 88 − 44 = 148
B   2600 − 1920 − 80 − 40 = 560
9 bit → 0 … 511

VFP = Vsync_start − Vactive
```

![Bei 1920 aktiven Pixeln ergeben sich für HBP 148 oder 560 Pixel.](/assets/fae-engineering-20261218/rk628-hdmi-input-hbp-vfp-timing-en.webp)

*Bei 1920 aktiven Pixeln ergeben sich für HBP 148 oder 560 Pixel.*

## Kurze vertikale Intervalle untersuchen

VFP zählt Zeilen. Laut Rockchip können bei höchstens einer Zeile und abweichenden Ein- und Ausgangstakten lokale Fehler auftreten. Quelle und Kabel beibehalten. Auf ein bewährtes Timing wechseln, erneute Synchronisation bestätigen und Bilder vergleichen.

Bei 1080 aktiven Zeilen und einem vertikalen Synchronstart bei 1081 beträgt VFP eine Zeile. VFP und HBP getrennt erfassen, um geringe Zeitreserve und Registerüberschreitung zu unterscheiden.

**Warum bewirkt die EDID-Änderung nichts?**

Ein Generator kann eigene Timings erzwingen. Original sichern, EDID erneut einlesen lassen und das gemessene Eingangssignal kontrollieren.

## Quellen und weiterführende Artikel

- Rockchip · RK628F/H HDMI-IN V1.1.2 · RK-KF-YF-E06 · S. 21–22, 27
- [ArmSoM W3](https://www.armsom.org/product-page/lm7-development-kit) · [W3 Hardwaredokumentation](https://docs.armsom.org/armsom-w3)
- [Rockchip RK628 For-All: vollständige Anleitung zu Anzeige, HDMI IN, Audio und Fehlersuche](/de/articles/053-rockchip-rk628-porting/)
- [Linux · V4L2 DV timings](https://docs.kernel.org/userspace-api/media/v4l/vidioc-g-dv-timings.html)
