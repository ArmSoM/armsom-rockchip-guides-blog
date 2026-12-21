---
title: Rauschen in Sprechpausen. Die AGC in Rockchip VQE gezielt prüfen
description: Bei einem Sprachprototyp mit P2 Pro wird der Lüfter in Pausen lauter. Eine einzige Rohaufnahme macht den Einfluss der automatischen Verstärkung hörbar.
excerpt: Bei einem Sprachprototyp mit P2 Pro wird der Lüfter in Pausen lauter. Eine einzige Rohaufnahme macht den Einfluss der automatischen Verstärkung hörbar.
translation_key: rockchip-vqe-agc-noise-speech-test
slug: rockchip-vqe-agc-noise-speech-test
lang: de
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- VQE
- AGC
- Audio
image: /assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp
social_image_alt: Drei feste Zeitfenster trennen Nahbesprechung, Pausenrauschen und leise Sprache.
---

## Dasselbe Eingangssignal verwenden

Mikrofonposition, Lüfterdrehzahl und analoge Verstärkung fixieren. Je zwei Sekunden Nahbesprechung, Pause und leise Sprache aufnehmen. Auf Übersteuerung prüfen. Falls das SDK VQE enthält, die Aufnahme offline mit identischer Rausch- und Echounterdrückung verarbeiten.

## Nur die maximale Verstärkung ändern

raw.wav behalten. Mit den bisherigen Einstellungen agc-a.wav erzeugen, dann für agc-b.wav versuchsweise `max_gain` um 3 dB senken. Laufzeiten ausgleichen und beim Export keine Normalisierung verwenden. Mit dem Befehl RMS- und Spitzenpegel der Pause vergleichen. Anschließend das Fenster auf leise Sprache verschieben.

```bash
for f in raw.wav agc-a.wav agc-b.wav; do
    printf '%s\n' "$f"
    ffmpeg -hide_banner -nostats -i "$f" \
      -af 'atrim=start=2:end=4,astats=reset=0' \
      -f null -
done
```

![Drei feste Zeitfenster trennen Nahbesprechung, Pausenrauschen und leise Sprache.](/assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp)

*Drei feste Zeitfenster trennen Nahbesprechung, Pausenrauschen und leise Sprache.*

## Auf leise Silben achten

Verschwinden mit dem Rauschen auch Silben, den ursprünglichen Maximalwert wiederherstellen. Rauschschwelle `fRth0` und Expansionsgrenze `fRth1` einzeln prüfen. Bei Pegelsprüngen am Wortende die Schwellen beibehalten und jeweils einen Zeitparameter ändern.

Sinkt der Pausenpegel von −48 auf −51 dBFS und die leise Sprache von −32 auf −35 dBFS, bleibt der Abstand bei 16 dB. Der niedrigere Rauschpegel allein belegt keine bessere Verständlichkeit.

**Schützt `max_peak` vor Übersteuerung?**

Die Begrenzung ist weich. Kurze Spitzen können den Wert überschreiten. Rohdaten auf abgeflachte Spitzen prüfen und Pegelreserve einplanen.

## Quellen und weiterführende Artikel

- Rockchip · Voice Quality Enhancement (VQE) V2.0.1 · RK-KF-SF-958 · S. 6, 31–33
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro Hardwaredokumentation](https://docs.armsom.org/armsom-p2pro)
- [Rockchip VQE: Module, Schnittstellen und vollständige Parameter](/de/articles/178-rockchip-audio-vqe/)
- [FFmpeg · astats](https://ffmpeg.org/ffmpeg-filters.html#astats)
