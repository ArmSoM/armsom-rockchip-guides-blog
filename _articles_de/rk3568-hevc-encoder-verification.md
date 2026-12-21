---
title: "Welche H.265-Auflösung encodiert der RK3568? 1080p60 mit 600 Bildern prüfen"
description: "Rockchip nennt 1080p60 für den HEVC-Encoder. Mit einer festen Bildzahl, dem Hardware-Encoder und einer unabhängigen Zählung lässt sich das eigene Linux-Image prüfen."
excerpt: "Rockchip nennt 1080p60 für den HEVC-Encoder. Mit einer festen Bildzahl, dem Hardware-Encoder und einer unabhängigen Zählung lässt sich das eigene Linux-Image prüfen."
translation_key: "rk3568-hevc-encoder-verification"
slug: "rk3568-hevc-encoder-verification"
lang: "de"
date: "2026-12-08"
author: "ArmSoM"
category: "media"
products: ["Sige3"]
tags: ["RK3568", "H.265", "GStreamer", "MPP"]
image: "/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp"
social_image: "/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp"
social_image_alt: "Rockchip-Blockschaltbild des RK3568 mit Videoverarbeitung"
---

**Rockchip spezifiziert für den H.265-Hardware-Encoder des RK3568 1920 × 1080 bei 60 Bildern pro Sekunde.** Die Angabe 4K60 auf derselben Produktseite gilt für den Decoder. Bei einem Aufnahmegerät müssen Eingang, Encoder und Speicher diese Rate gemeinsam halten. Der folgende Versuch prüft das eigene System gegen die Chip-Spezifikation. [RK3568-Spezifikation von Rockchip](https://www.rock-chips.com/a/en/products/RK35_Series/2021/0113/1276.html)

![Rockchip-Blockschaltbild des RK3568 mit Videoverarbeitung](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)

## Eine bekannte Zahl von Bildern encodieren und nachzählen

Führen Sie auf einem Linux-Image mit Rockchips GStreamer-MPP-Plugin `gst-inspect-1.0 mpph265enc` aus. Notieren Sie Version und unterstützte Eingangsformate. Fehlt das Element, prüfen Sie die Integration des Hardware-Encoders im Image. Ein Software-Encoder würde einen anderen Verarbeitungspfad messen. [Rockchip MPP](https://github.com/rockchip-linux/mpp)

Wählen Sie ein beschreibbares Verzeichnis mit genügend freiem Platz und pro Lauf einen neuen Dateinamen. Die Echtzeitquelle liefert 600 NV12-Bilder mit nominell 60 Bildern pro Sekunde, also rund zehn Sekunden Eingangsmaterial.

```bash
time gst-launch-1.0 -e videotestsrc is-live=true num-buffers=600 \
  ! 'video/x-raw,format=NV12,width=1920,height=1080,framerate=60/1' \
  ! mpph265enc ! h265parse ! mp4mux ! filesink location=test-1080p60.mp4
ffprobe -v error -select_streams v:0 -count_frames \
  -show_entries stream=codec_name,width,height,avg_frame_rate,nb_read_frames,duration \
  -of default=noprint_wrappers=1 test-1080p60.mp4
```

Erwarten Sie `hevc`, 1920×1080 und 600 tatsächlich gezählte Bilder. Vergleichen Sie die Dauer des Streams mit der verstrichenen Zeit. Braucht eine mit 60 fps gekennzeichnete Datei deutlich länger als zehn Sekunden zur Erzeugung, gehen Sie der Abweichung nach. Auch die Testbildquelle belastet die CPU. Sichern Sie Auslastung und GStreamer-Warnungen.

## Mit der vorgesehenen Kamera und dem Zielmedium wiederholen

Ersetzen Sie die Testbildquelle durch den funktionierenden Aufnahmeweg des Boards. Notieren Sie ausgehandeltes Format und Bildrate. Schreiben Sie auf das spätere Zielmedium und lassen Sie den Versuch bis zur stabilen Betriebstemperatur laufen. Vergleichen Sie Eingangs- und Ausgangsbildzahl, Laufzeit und Speicherfehler. Ergänzen Sie Vorschau oder Inferenz zuletzt und wiederholen Sie die Messung nach jeder Änderung. So lässt sich ein Bildverlust einem Verarbeitungsschritt zuordnen. [Sige3-Hardwarehandbuch](https://docs.armsom.org/armsom-sige3) · [RK3568-Datenblatt im Überblick](/de/articles/rk3568-datasheet-v12/)
