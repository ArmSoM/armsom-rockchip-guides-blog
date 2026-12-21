---
title: Wie die GOP-Länge das erste Bild eines Rockchip-Kamerastreams beeinflusst
description: Erfolgreiche Netzwerkverbindung, Empfang komprimierter Daten, Dekodierung des ersten Frames und Anzeige des Bildes sind vier Zeitpunkte.
excerpt: Erfolgreiche Netzwerkverbindung, Empfang komprimierter Daten, Dekodierung des ersten Frames und Anzeige des Bildes sind vier Zeitpunkte. Wenn mitten im Videostream auf die Vorschau zugegriffen wird, muss der Decoder möglicherweise warten, bis das Bild und die zugehörigen Parameter unabhängig mit der Decodierung beginnen. Messen Sie zunächst das Intervall zwischen den einzelnen Phasen und entscheiden Sie dann, den Encoder oder Player anzupassen.
translation_key: rockchip-rtsp-first-picture-gop
slug: rockchip-rtsp-first-picture-gop
lang: de
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Wenn mitten im Videostream auf die Vorschau zugegriffen wird, muss der Decoder möglicherweise warten, bis das Bild und die zugehörigen Parameter unabhängig mit der Decodierung beginnen. Messen Sie zunächst das Intervall zwischen den einzelnen Phasen und entscheiden Sie dann, den Encoder oder Player anzupassen.

## Entwerfen Sie ein Midway-Access-Experiment

Behalten Sie die gleiche Code- und Bildrate wie beim Client bei, geben Sie wiederholt denselben Codestrom zu unterschiedlichen Zeiten ein und zeichnen Sie die Zeitverteilung vom Empfang des ersten Pakets bis zur Anzeige des ersten Rahmens auf. Vergleichen Sie Zufallszugriffspunkte und Parametersatzpositionen im Codestream. Wenn sich die Startdauer periodisch mit dem Zugriffszeitpunkt ändert, verdient die GOP eine vorrangige Prüfung.

## Berechnen Sie eine erwartete Größe

Wenn die Bildrate beispielsweise 25 beträgt, wird alle 50 Bilder ein geeigneter unabhängiger Zugangspunkt eingestellt, mit einem Intervall von etwa zwei Sekunden. Es ist keine Garantie für die tatsächliche Erstbildschirmzeit und Player-Caching, erneute Netzwerkübertragungen und die Verfügbarkeit von Parametersätzen können die Ergebnisse verändern. Eine Verkürzung des Intervalls kann auch zu einem höheren Bitraten-Overhead führen.

## Behalten Sie die Bildqualitätsbedingungen bei, bevor Sie Schlussfolgerungen ziehen

Die gleiche Bewegungsszene wurde korrigiert und die erste Bildschirmverzögerung, die tatsächliche Bitrate und Komprimierungsartefakte nach der Änderung des Intervalls verglichen. Bei der Bereitstellung von Live-Vorschauen im Vergleich zu Langzeitarchiven können für beide Verwendungszwecke unterschiedliche Kodierungsstrategien verwendet werden.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Rockchip MPP- und Codec-Beispiele](https://github.com/rockchip-linux/mpp)
- [ffprobe-Dokument von FFmpeg](https://ffmpeg.org/ffprobe.html)

## Verwandte Fragen

- [Warum eine Rockchip-NPU trotz 30 FPS veraltete Bilder zeigt](/de/articles/rockchip-npu-fps-latency-queue/)
- [Ein 4K-Video läuft auf Orange Pi, das andere ruckelt: Bitstreams vergleichen](/de/articles/orange-pi-4k-codec-profile-limit/)
