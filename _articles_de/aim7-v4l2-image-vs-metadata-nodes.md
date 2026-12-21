---
title: Kameras am ArmSoM AIM7. Welcher /dev/video-Knoten liefert Bilder?
description: Ein Sensor kann im Aufnahmepfad des RK3588 mehrere V4L2-Knoten erzeugen. Bestimmen Sie für jeden Knoten den Datentyp und ordnen Sie ihm anschließend das Objektiv zu.
excerpt: Ein Sensor kann im Aufnahmepfad des RK3588 mehrere V4L2-Knoten erzeugen. Bestimmen Sie für jeden Knoten den Datentyp und ordnen Sie ihm anschließend das Objektiv zu.
translation_key: aim7-v4l2-image-vs-metadata-nodes
slug: aim7-v4l2-image-vs-metadata-nodes
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: camera
products:
- AIM7
tags:
- AIM7
- RK3588
- V4L2
image: /assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp
social_image: /assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp
social_image_alt: Die Beispielknoten liefern unterschiedliche Daten. Die Nummerierung kann variieren.
---

## Einen aktiven Pfad verfolgen

Listen Sie mit `v4l-utils` auf dem AIM7 die Knoten je Gerät auf. Ersetzen Sie `/dev/media0` durch das Mediengerät der Kamera. Folgen Sie den aktiven Verbindungen vom Sensor über Empfänger und ISP zu den Ausgängen. Bei mehreren Mediengeräten prüfen Sie alle beteiligten Graphen.

## Die Fähigkeiten des Knotens lesen

Enthält Capabilities bei `VIDIOC_QUERYCAP` das Flag Device Capabilities, gilt Device Caps. Video Capture und Video Capture Multiplanar können Bilder liefern. Ein reiner Metadata-Capture-Knoten liefert etwa Statistiken. Video Output nimmt Anwendungsdaten entgegen.

![Die Beispielknoten liefern unterschiedliche Daten. Die Nummerierung kann variieren.](/assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp)

*Die Beispielknoten liefern unterschiedliche Daten. Die Nummerierung kann variieren.*

## Den Anschluss identifizieren

Ersetzen Sie `video2` durch den Kandidaten und suchen Sie Pixelformate wie NV12. Öffnen Sie die Streams mit einem geeigneten Programm. Bewegen Sie eine nummerierte Karte vor einem Objektiv und notieren Sie Sensor, Entität, Knoten und Format des reagierenden Bildes.

```bash
v4l2-ctl --list-devices
media-ctl -d /dev/media0 -p
v4l2-ctl -d /dev/video2 -D
v4l2-ctl -d /dev/video2 --list-formats-ext
```

Bieten mehrere Knoten NV12 an, vergleichen Sie Auflösungen und Vorschau. Ein ISP kann Vollbild und verkleinerte Ausgabe liefern. Wer beide als eigene Kameras zählt, verfälscht die Planung von Bandbreite und Bildrate.

**Nach dem Neustart stimmt die Nummer nicht mehr?**

Ordnen Sie die Entität anhand ihrer Verbindungen neu zu. Erscheint dieselbe Karte zweimal, prüfen Sie Haupt- und Nebenausgang desselben Sensors.

## Quellen und weiterführende Artikel

- [ArmSoM AIM7 · Produktseite](https://www.armsom.org/aim7) · [Hardwaredokumentation](https://docs.armsom.org/armsom-aim7)
- [Vier Kameras an ArmSoM AIM7: Bildverarbeitungsprototyp mit RK3588](/de/articles/armsom-aim7-four-camera-preview/)
- [V4L2 · VIDIOC_QUERYCAP](https://docs.kernel.org/userspace-api/media/v4l/vidioc-querycap.html)
- [V4L2 · Metadata](https://docs.kernel.org/userspace-api/media/v4l/dev-meta.html)
