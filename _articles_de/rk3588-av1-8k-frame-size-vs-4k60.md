---
title: Dekodiert der RK3588 AV1 in 8K? Bildgröße und 4K60 richtig lesen
description: Bei einem Player mit Sige7 oder AIM7 die maximale AV1-Bildgröße getrennt von der Bildrate betrachten. Rockchip V1.5.0 führt für AV1 3840×2160 bei 60 Bildern/s auf.
excerpt: Bei einem Player mit Sige7 oder AIM7 die maximale AV1-Bildgröße getrennt von der Bildrate betrachten. Rockchip V1.5.0 führt für AV1 3840×2160 bei 60 Bildern/s auf.
translation_key: rk3588-av1-8k-frame-size-vs-4k60
slug: rk3588-av1-8k-frame-size-vs-4k60
lang: de
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- Sige7
- AIM7
tags:
- RK3588
- AV1
- HEVC
image: /assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp
social_image: /assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp
social_image_alt: Bildgröße und Bildraten gehören zu unterschiedlichen Einträgen der AV1- und HEVC-Tabelle.
---

## Codec und Richtung festlegen

Die Bildgröße für AV1 reicht bis 7680×4320. Für H.265 stehen bei 7680×4320 jeweils 60 Bilder/s beim Dekodieren und 30 beim Kodieren. Ein 8K-Bild enthält viermal so viele Pixel wie 4K. Daraus lässt sich keine AV1-Bildrate ableiten.

## Datei untersuchen

Mit `ffprobe` Codec, Profil, Abmessungen, Pixelformat und mittlere Bildrate der ersten Videospur prüfen. Ein `avg_frame_rate` von 60/1 beschreibt die Datei. Ausgegebene Bilder separat zählen. Fehlende Bitraten als unbekannt vermerken.

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,width,height,pix_fmt,avg_frame_rate,bit_rate \
  -of default=noprint_wrappers=1 sample.mkv
```

![Bildgröße und Bildraten gehören zu unterschiedlichen Einträgen der AV1- und HEVC-Tabelle.](/assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp)

*Bildgröße und Bildraten gehören zu unterschiedlichen Einträgen der AV1- und HEVC-Tabelle.*

## Den Clip zweimal messen

Im Protokoll den Hardwaredecoder bestätigen. Nach dem Aufwärmen bei lokaler Wiedergabe 60 Sekunden lang dekodierte Bilder zählen. Mit Skalierung, Komposition und Anzeige wiederholen. Aussetzer und Bildschirmmodus festhalten. Treten Verluste erst jetzt auf, Kopiervorgänge, Renderzeit und Bildwiederholrate prüfen.

Bei konstanten 60 Bildern/s sind es in einer Minute rund 3600 Bilder. Bei 3600 dekodierten und 3420 verschiedenen angezeigten Bildern fehlen 5 %. Das Beispiel setzt gleiche Messfenster und keine absichtliche Auslassung voraus.

**Hilft ein Wechsel zu MP4?**

Beim Umpacken bleibt der Codec erhalten. Demuxer und Zeitstempel prüfen. Für 8K60 die gesamte Verarbeitung mit dem vorgesehenen Codec und Originalmaterial testen.

## Quellen und weiterführende Artikel

- Rockchip · RK3588 Multimedia Codec Benchmark V1.5.0 · RK-FB-SF-015 · S. 8–9, 11
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardwaredokumentation](https://docs.armsom.org/armsom-sige7)
- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Hardwaredokumentation](https://docs.armsom.org/armsom-aim7)
- [Pipelines für hardwaregestützte Videoencodierung und -decodierung unter Rockchip Linux](/de/articles/008-rockchip-hardware-video-pipelines/)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
