---
title: Audiodrift am ArmSoM P2 Pro. Wie weit laufen zwei Aufnahmen in einer Minute auseinander?
description: Zwei Spuren starten mit 50 ms Versatz. Nach einer Minute kommen 3 ms hinzu. Der Abstand zwischen zwei gemeinsamen Signalen rechnet den festen Startversatz heraus.
excerpt: Zwei Spuren starten mit 50 ms Versatz. Nach einer Minute kommen 3 ms hinzu. Der Abstand zwischen zwei gemeinsamen Signalen rechnet den festen Startversatz heraus.
translation_key: p2-pro-audio-clock-drift-two-markers
slug: p2-pro-audio-clock-drift-two-markers
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- P2 Pro
- RK3308
- ALSA
image: /assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp
social_image: /assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp
social_image_alt: Nach dem Abgleich der ersten Marken zählt B bis zur zweiten Marke 144 Frames mehr.
---

## Zwei Signale aufnehmen

A bezeichnet den Aufnahmepfad des P2 Pro, B einen unabhängigen USB-Rekorder. Stellen Sie beide auf 48 kHz. Lassen Sie Mikrofone und Quelle am selben Ort. Spielen Sie im Abstand von etwa einer Minute zwei kurze Töne ab. Markieren Sie deren Beginn nach derselben Regel. Ein Stereoframe umfasst beide Kanäle.

## Die Abstände einzeln berechnen

Im Beispiel liegen die Marken von A bei Frame 4.800 und 2.884.800, die von B bei 7.200 und 2.887.344. Der Startversatz beträgt 2.400 Frames. Im Messintervall zählt B 144 Frames mehr. Bei 48 kHz entspricht das 3 ms oder +50 ppm relativ zu A.

![Nach dem Abgleich der ersten Marken zählt B bis zur zweiten Marke 144 Frames mehr.](/assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp)

*Nach dem Abgleich der ersten Marken zählt B bis zur zweiten Marke 144 Frames mehr.*

```python
rate = 48_000
a = 2_884_800 - 4_800
b = 2_887_344 - 7_200
delta = b - a
print(delta)                    # 144
print(delta * 1_000 / rate)     # 3.0 ms
print(delta * 1_000_000 / a)    # 50.0 ppm
```

## Eine Marke in der Mitte ergänzen

Bei gleichmäßiger Drift wären nach dem Startabgleich nach 30 Sekunden etwa 72 Frames zu erwarten. Prüfen Sie bei Sprüngen das ALSA-Protokoll auf Xruns, Aussetzer und Neuverbindungen. Eine Startkorrektur beseitigt nur den festen Versatz.

Bleibt die Abweichung bei +50 ppm, kommen in zehn Minuten 30 ms zum Startversatz hinzu. Wiederholen Sie die Messung über zehn Minuten und vergleichen Sie das Ergebnis mit der kurzen Stichprobe.

**Läuft der USB-Takt zu schnell?**

Gemessen wurde eine relative Framedifferenz. PipeWire kann bereits die Abtastrate anpassen. Prüfen Sie Signalweg, Umwandlungen und Zeitreferenz vor einer Hardwarediagnose.

## Quellen und weiterführende Artikel

- [ArmSoM P2 Pro · Produktseite](https://www.armsom.org/p2pro) · [Hardwaredokumentation](https://docs.armsom.org/armsom-p2pro)
- [ArmSoM P2 Pro: Mikrofonaufnahme, Sprachbedienung und Netzwerkaudio](/de/articles/p2pro-voice-audio-applications/)
- [ALSA · PCM](https://www.alsa-project.org/alsa-doc/alsa-lib/pcm.html)
- [PipeWire · Clock and resampling](https://docs.pipewire.org/page_man_pipewire-props_7.html)
