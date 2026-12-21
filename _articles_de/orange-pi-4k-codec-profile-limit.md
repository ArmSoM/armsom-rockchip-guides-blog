---
title: 'Ein 4K-Video läuft auf Orange Pi, das andere ruckelt: Bitstreams vergleichen'
description: „4K“ beschreibt die Pixelgröße und bestimmt nicht den Kodierungstyp, die Bittiefe, das Chroma-Format, die Bildrate oder die Spitzenbitrate.
excerpt: „4K“ beschreibt die Pixelgröße und bestimmt nicht den Kodierungstyp, die Bittiefe, das Chroma-Format, die Bildrate oder die Spitzenbitrate. Zwei Videos gleicher Größe können Hardware und Player völlig unterschiedlich belasten. Um ein Orange Pi- oder ArmSoM-Wiedergabeterminal zu erstellen, erstellen Sie zunächst eine Stream-Datenkarte für die fehlerhafte Datei.
translation_key: orange-pi-4k-codec-profile-limit
slug: orange-pi-4k-codec-profile-limit
lang: de
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Zwei Videos gleicher Größe können Hardware und Player völlig unterschiedlich belasten. Um ein Orange Pi- oder ArmSoM-Wiedergabeterminal zu erstellen, erstellen Sie zunächst eine Stream-Datenkarte für die fehlerhafte Datei.

## Medieninformationen lesen

Verwenden Sie ffprobe, um Felder wie codec_name, Profil, pix_fmt, Bildrate, Größe usw. anzuzeigen und Container und Audiospuren aufzuzeichnen. Wählen Sie eine abspielbare Datei aus, um sie nebeneinander zu vergleichen. Wenn es sich bei einem um 8-Bit 4:2:0 und bei dem anderen um eine höhere Bittiefe oder ein anderes Chroma-Format handelt, sollten Sie die genauen Decodierungsfunktionen und Softwarepfade überprüfen.

## Unterscheiden Sie zwischen Zersetzung und Display-Immobilität

Verwenden Sie die Diagnoseinformationen des Zielplayers, um zu bestätigen, ob die harte Lösung tatsächlich ausgewählt ist, und überprüfen Sie dann die dekodierten Frames, die ausgelassenen Frames bzw. die Aktualisierungsrate der Anzeigeausgabe. Wenn die LAN-Wiedergabe hängen bleibt, verwenden Sie dieselbe Datei, um den lokalen Test erneut durchzuführen, um Störungen durch Netzwerk-Jitter zu reduzieren.

## Erstellen Sie eine Testsammlung für die Filmbibliothek

Sammeln Sie kurze Beispiele verschiedener Kodierungen, Bildraten, Bittiefen und Audiospuren aus tatsächlichen Quellen und zeichnen Sie die Startzeit und die kontinuierliche Wiedergabeleistung für jede Kombination auf. Die Beschreibung der spezifischen Kombinationen, die genehmigt wurden, ist einfacher beizubehalten als die allgemeine Aussage „unterstützt alle 4K-Videos“.

## Lesen Sie jeweils die Videoparameter der beiden Proben

~~~sh
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,profile,pix_fmt,width,height,avg_frame_rate -of default=noprint_wrappers=1 sample.mp4
~~~

Ersetzen Sie sample.mp4 durch Ihre eigene Testdatei.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [ffprobe-Dokument von FFmpeg](https://ffmpeg.org/ffprobe.html)
- [Rockchip MPP- und Codec-Beispiele](https://github.com/rockchip-linux/mpp)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## Verwandte Fragen

- [Ton ohne Bild auf Rockchip Android: die MediaCodec-Ausgabe verfolgen](/de/articles/rockchip-android-mediacodec-output-surface/)
- [Wie die GOP-Länge das erste Bild eines Rockchip-Kamerastreams beeinflusst](/de/articles/rockchip-rtsp-first-picture-gop/)
