---
title: Wo wird NV12 in einer Rockchip-GStreamer-Pipeline zu RGB?
description: Ausgehandelte Pad-Caps mit einem einzelnen Testbild verfolgen.
excerpt: Ausgehandelte Pad-Caps mit einem einzelnen Testbild verfolgen.
translation_key: gstreamer-rockchip-negotiated-caps
slug: gstreamer-rockchip-negotiated-caps
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- GStreamer
- NV12
- MPP
image: /assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps.webp
social_image: /assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps-share.webp
social_image_alt: NV12 am Eingang und RGB am Ausgang des Konverters
---

Ein Plugin kann viele Formate anbieten. Bei Farbfehlern zählt, welches Format zwei benachbarte Pads in genau diesem Lauf vereinbart haben.

## Einen Kontrolllauf aufbauen

Der Befehl erzeugt ein Testbild ohne Kamera oder Rockchip-Plugin. Der erste Filter fordert NV12, der zweite RGB. videoconvert wandelt die Pixel um. Das identity-Element liefert mit seinem Namen einen Suchbegriff für das Protokoll.

```bash
gst-inspect-1.0 videoconvert
gst-launch-1.0 -v videotestsrc num-buffers=1 \
  ! 'video/x-raw,format=NV12' ! identity name=probe \
  ! videoconvert ! 'video/x-raw,format=RGB' ! fakesink
```

![NV12 am Eingang und RGB am Ausgang des Konverters](/assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps.webp)

## Beide Seiten des Wandlers lesen

In der ausführlichen Ausgabe das Quell-Pad von probe sowie Eingang und Ausgang des Wandlers suchen. Am Eingang steht NV12, am Ausgang RGB. Ohne Wandler können die unterschiedlichen Anforderungen die Verbindung verhindern. Ein capsfilter schränkt Formate lediglich ein.

Zuerst die letzte erfolgreiche Aushandlung bestimmen. Meldet probe NV12, während das nächste Element die Verbindung ablehnt, beide Pad-Caps sichern und Format- sowie Speicheranforderungen des Empfängers prüfen.

## Auf die MPP-Pipeline übertragen

Installierten Decoder und ausgehandeltes Format, Bildgröße, Bildrate und Speichermerkmale je Verbindung erfassen. Selbst bei zweimal NV12 können unterschiedliche Speicheranforderungen eine Verbindung verhindern. Aus dem Pixelformat allein folgt keine kopierfreie Übertragung.

## Technische Quellen und weiterführende Lektüre

- [GStreamer · Capsfilter](https://gstreamer.freedesktop.org/documentation/coreelements/capsfilter.html)
- [GStreamer · Pads and capabilities](https://gstreamer.freedesktop.org/documentation/application-development/basics/pads.html)
- [Benutzerhandbuch für Rockchip Linux GStreamer](/de/articles/195-rockchip-linux-gstreamer/)
