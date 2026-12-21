---
title: RK3576 spielt H.264 ab, kann aber nicht erneut mit MBAFF kodieren
description: Klären Sie bei Archiven auf Sige5 oder CM5, ob der ursprüngliche Datenstrom oder nur eine korrekte Bildwiedergabe gefordert ist.
excerpt: Klären Sie bei Archiven auf Sige5 oder CM5, ob der ursprüngliche Datenstrom oder nur eine korrekte Bildwiedergabe gefordert ist.
translation_key: rk3576-h264-mbaff-transcoding
slug: rk3576-h264-mbaff-transcoding
lang: de
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- CM5
- Sige5
tags:
- RK3576
- H.264
- MBAFF
image: /assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp
social_image: /assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp
social_image_alt: Dekodieren, Kopieren und erneutes Kodieren stellen unterschiedliche Anforderungen.
---

## Decoder und Encoder getrennt prüfen

Die RK3576-Tabelle nennt MBAFF beim H.264-Decoder und schließt es beim Encoder aus. MBAFF erlaubt die Wahl zwischen Vollbild- und Halbbildkodierung pro Makroblockpaar. Erfolgreiche Wiedergabe bestätigt lediglich den Eingangspfad.

## Sequenzparameter lesen

Die Befehle prüfen die erste Videospur. `ffprobe` liefert Hinweise wie die Halbbildreihenfolge. Bei FFmpeg mit `trace_headers` zeigt der zweite Befehl zwei SPS-Flags. Bei `frame_mbs_only_flag` gleich 1 fehlt das zweite Flag. Die Kombination 0 und 1 erlaubt MBAFF. Prüfen Sie für die tatsächliche Nutzung die einzelnen Bilder.

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,field_order,avg_frame_rate,pix_fmt \
  -of default=noprint_wrappers=1 sample.mp4

ffmpeg -hide_banner -loglevel info -i sample.mp4 -map 0:v:0 \
  -c:v copy -bsf:v trace_headers -frames:v 60 -f null - 2>&1 |
  grep -E 'frame_mbs_only_flag|mb_adaptive_frame_field_flag'
```

![Dekodieren, Kopieren und erneutes Kodieren stellen unterschiedliche Anforderungen.](/assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp)

*Dekodieren, Kopieren und erneutes Kodieren stellen unterschiedliche Anforderungen.*

## Den Lieferweg festlegen

Beim Containerwechsel genügt oft eine Streamkopie, sofern das Zielformat den Strom akzeptiert. Für Skalierung oder Einblendungen kann eine progressive Ausgabe nach Deinterlacing sinnvoll sein. Prüfen Sie bei einem horizontalen Schwenk Kammartefakte, Bewegungsablauf, Bildrate und Tonsynchronität.

Der Befehl untersucht den Anfang des Stroms. Entfernen Sie bei leerer Ausgabe das letzte grep und prüfen Sie Filterverfügbarkeit und H.264-Eingang.

**Ist eine neue MBAFF-Kodierung vorgeschrieben?**

Wählen Sie einen ausdrücklich geeigneten Encoder und prüfen Sie die Ausgabeheader. Klären Sie diese Bedingung vor Festlegung der Hardware.

## Quellen und weiterführende Artikel

- Rockchip · RK3576 Multimedia Codec Benchmark V1.2.0 · RK-FB-SF-016 · S. 7, 9
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardwaredokumentation](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Hardwaredokumentation](https://docs.armsom.org/armsom-sige5)
- [Pipelines für hardwaregestützte Videoencodierung und -decodierung unter Rockchip Linux](/de/articles/008-rockchip-hardware-video-pipelines/)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
- [FFmpeg · trace_headers](https://ffmpeg.org/ffmpeg-bitstream-filters.html#trace_005fheaders)
