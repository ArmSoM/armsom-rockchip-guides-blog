---
title: 'Falsche Farben nach einer Spalte Beschnitt: Hat sich die Bayer-Phase verschoben?'
description: Das Farbmuster vom ersten verbleibenden RAW-Pixel aus bestimmen, bevor die ISP-Abstimmung geändert wird.
excerpt: Das Farbmuster vom ersten verbleibenden RAW-Pixel aus bestimmen, bevor die ISP-Abstimmung geändert wird.
translation_key: rockchip-isp-bayer-phase-crop-origin
slug: rockchip-isp-bayer-phase-crop-origin
lang: de
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: camera
products: []
tags:
- Rockchip ISP
- Bayer
- RAW
image: /assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp
social_image: /assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp
social_image_alt: Ein Pixel rechts oder unterhalb des RGGB-Ursprungs ergeben sich unterschiedliche Bayer-Muster.
---

## Die Stelle des Zuschnitts finden

Bei gleichem Sensor, Licht und gleicher Belichtung zwei kleine RAW-Aufnahmen mit um eine Spalte versetztem Ursprung vergleichen. Der Zuschnitt muss vor dem Demosaicing stattfinden. Ein späterer Beschnitt des RGB- oder YUV-Bildes verändert das zuvor ausgewertete Sensormuster nicht.

## Vier Pixel aufzeichnen

Beginnen die ersten beiden Zeilen mit RG und GB, entstehen nach dem Entfernen der ersten Spalte GR und BG, also GRBG. Entfernt man nur die erste Zeile, erhält man GBRG. Ein Versatz um eins auf beiden Achsen ergibt BGGR. Auch gleich große Bilder können unterschiedliche Phasen haben.

![Ein Pixel rechts oder unterhalb des RGGB-Ursprungs ergeben sich unterschiedliche Bayer-Muster.](/assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp)

*Ein Pixel rechts oder unterhalb des RGGB-Ursprungs ergeben sich unterschiedliche Bayer-Muster.*

```bash
media-ctl -p
v4l2-ctl -d /dev/v4l-subdev0 --get-subdev-fmt pad=0
v4l2-ctl -d /dev/v4l-subdev0 --get-subdev-selection pad=0,target=crop
```

## Die übernommene Einstellung prüfen

Spiegelung, Media-Bus-Code, angenommenes Rechteck und nachgelagertes Format erfassen. Manche Treiber runden auf gerade Koordinaten oder passen den gemeldeten Code an. Für die Rechnung das zurückgelesene Rechteck verwenden. Stimmt die Phase, Weißabgleich und Farbmatrix getrennt untersuchen.

Ein Kontrollbild ab (2,2) derselben RGGB-Quelle hat bei reinem Zuschnitt ohne Spiegelung und Skalierung wieder die ursprüngliche Phase. Mit dem Fall (1,0) vergleichen.

**Wie lässt sich der Zuschnitt an einem gespeicherten RGGB-Bild prüfen?**

Aus derselben Aufnahme vier gleich große Fenster mit Start bei (0,0), (1,0), (0,1) und (1,1) ausschneiden. Die weitere Verarbeitung identisch halten. Steht x an erster Stelle, ergeben die ersten 2×2-Pixelblöcke der Reihe nach RGGB, GRBG, GBRG und BGGR.

## Quellen und weiterführende Lektüre

- [Linux V4L2 · Bayer RAW formats](https://docs.kernel.org/userspace-api/media/v4l/pixfmt-srggb8.html)
- [Linux V4L2 · Sub-device interface](https://docs.kernel.org/userspace-api/media/v4l/dev-subdev.html)
- [Rockchip RKIPC: Produktdatenflüsse, Entwicklung, vollständige APIs und ini-Parameter](/de/articles/173-rockchip-linux-rkipc/)
