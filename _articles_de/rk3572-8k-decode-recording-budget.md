---
title: Kann der RK3572 auch 8K aufnehmen, wenn er 8K decodiert?
description: Für ArmSoM Zero5 zählen Ein- und Ausgang getrennt. Für H.265, VP9, AVS2 und AV1 nennt Rockchip beim Decodieren 7680×4320 mit 30 fps. Für die Videocodierung mit H.264 und H.265 stehen 4096×2304 mit 30 fps.
excerpt: Für ArmSoM Zero5 zählen Ein- und Ausgang getrennt. Für H.265, VP9, AVS2 und AV1 nennt Rockchip beim Decodieren 7680×4320 mit 30 fps. Für die Videocodierung mit H.264 und H.265 stehen 4096×2304 mit 30 fps.
translation_key: rk3572-8k-decode-recording-budget
slug: rk3572-8k-decode-recording-budget
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products: []
tags:
- RK3572
- Zero5
- H.265
image: /assets/fae-engineering-20261214/rk3572-8k-decode-recording-budget-en.webp
social_image: /assets/fae-engineering-20261214/rk3572-8k-decode-recording-budget-en.webp
social_image_alt: Die RK3572-Grenzen hängen von Richtung und Format ab.
---

## Den Signalweg skizzieren

Wiedergabe braucht einen Decoder. Rohbilder vom Sensor brauchen zur Kompression einen Encoder. Ein fertiger H.265-Strom lässt sich unter Umständen ohne Bildänderung umpacken. Prüfen Sie dann zuerst Netzwerk und Speicher.

## Die Probe untersuchen

Lesen Sie mit `ffprobe` am Rechner Codec, Profil, Pixelformat und mittlere Bildrate aus. Ein 8K-Clip in H.264 fällt nicht unter die H.265-Zeile. Für H.264 nennt die Decodertabelle 3840×2160 mit 60 fps und eine Sonderangabe für einfache Streams.

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,width,height,pix_fmt,avg_frame_rate \
  -of default=noprint_wrappers=1 sample.mp4
```

![Die RK3572-Grenzen hängen von Richtung und Format ab.](/assets/fae-engineering-20261214/rk3572-8k-decode-recording-budget-en.webp)

*Die RK3572-Grenzen hängen von Richtung und Format ab.*

## Die Aufnahme dimensionieren

80 Mbit/s ergeben rund 36 GB pro Stunde vor Ton, Container und Reserve. Für eingebrannte Zeitstempel oder Skalierung messen Sie Decodierung, Verarbeitung und Codierung einzeln. Prüfen Sie danach Bildverluste und Temperatur im Parallelbetrieb.

Soll nur der eigene Player die Zeit anzeigen, blenden Sie diese bei der Wiedergabe ein und behalten Sie den Datenstrom. Muss die Zeit in jedem exportierten Bild sichtbar sein, planen Sie Rendering und Kodierung ein. Am Monitor wirken beide Anforderungen fast gleich.

**Belegt die JPEG-Zeile eine 8K-Aufnahme?**

JPEG hat eigene Messwerte. Prüfen Sie Anschlüsse, Treiber und Dauerdurchsatz am konkreten Zero5-Aufbau und Systemabbild.

## Quellen und weiterführende Artikel

- RK3572 Multimedia Codec Benchmark V1.0.0 · RK-FB-SF-053 · S. 3–4
- [RK3572: 8nm, acht Kerne und 4 TOPS — ArmSoM plant ein Board im Zero-Format](/de/articles/rockchip-rk3572-armsom-zero-preview/)
- [ArmSoM · RK3572 Linux](https://www.armsom.org/post/rk3572-linux-support-status)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
