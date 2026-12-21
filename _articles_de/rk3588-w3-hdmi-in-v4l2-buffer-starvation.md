---
title: HDMI IN am ArmSoM W3 friert nach wenigen Bildern ein. V4L2-Puffer verfolgen
description: Stockt die Vorschau beim Start der Inferenz, testen Sie dieselbe Quelle zunächst ohne Verarbeitung. Verfolgen Sie dann die entnommenen und zurückgegebenen Puffernummern.
excerpt: Stockt die Vorschau beim Start der Inferenz, testen Sie dieselbe Quelle zunächst ohne Verarbeitung. Verfolgen Sie dann die entnommenen und zurückgegebenen Puffernummern.
translation_key: rk3588-w3-hdmi-in-v4l2-buffer-starvation
slug: rk3588-w3-hdmi-in-v4l2-buffer-starvation
lang: de
date: '2026-12-15'
author: ArmSoM Editorial
category: camera
products:
- W3
tags:
- RK3588
- HDMI RX
- V4L2
image: /assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp
social_image: /assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp
social_image_alt: Die Anwendung hält die Puffer 0 bis 3. Nach der Verarbeitung müssen sie zurück in die Warteschlange.
---

## Signalwechsel vom Rückstau trennen

W3 nutzt den nativen HDMI RX des RK3588. Verwenden Sie ein stabiles ungeschütztes Testsignal, schließen Sie weitere Aufnahmeprogramme und suchen Sie den Empfänger nach Namen. Ersetzen Sie `videoX`. Fragen Sie die Timings ab und verwerfen Sie 120 Bilder ohne Anzeige oder Inferenz.

## Jeden Puffer erfassen

Notieren Sie die tatsächlich zugeteilte Pufferzahl. Protokollieren Sie nach erfolgreichem `DQBUF` Index, Sequenznummer und monotone Zeit. Sobald der letzte Nutzer fertig ist, geben Sie denselben Index mit `QBUF` zurück und prüfen den Rückgabewert. Hält die Anwendung alle vier zugeteilten Puffer, fehlt ein freier Puffer.

```bash
v4l2-ctl --list-devices
dev=/dev/videoX
v4l2-ctl -d "$dev" -D
v4l2-ctl -d "$dev" --query-dv-timings
v4l2-ctl -d "$dev" --get-fmt-video
v4l2-ctl -d "$dev" --stream-mmap=4 --stream-poll \
  --stream-count=120 --stream-to=/dev/null
```

![Die Anwendung hält die Puffer 0 bis 3. Nach der Verarbeitung müssen sie zurück in die Warteschlange.](/assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp)

*Die Anwendung hält die Puffer 0 bis 3. Nach der Verarbeitung müssen sie zurück in die Warteschlange.*

## Asynchrone Verarbeitung isolieren

Kopieren Sie ein Bild in eigenen Speicher und geben Sie das Original direkt danach zurück. Verschwindet der Stillstand, prüfen Sie Inferenz, Fehlerpfade und verworfene Bilder auf offene Referenzen. Bei Zero-Copy muss der letzte Zugriff abgeschlossen sein, sonst wird der Inhalt vorzeitig überschrieben.

Bei der Timing-Abfrage meldet ENOLINK ein fehlendes Signal, ENOLCK eine fehlende Synchronisation und ERANGE ein nicht unterstütztes Timing.

**Auch die reine Aufnahme stockt?**

Vergleichen Sie Timings und Auflösungsereignisse. Sichern Sie die letzte erfolgreiche Operation und den Fehlercode. Ein einzelnes `EAGAIN` bei nicht blockierendem Zugriff belegt keinen Signalverlust.

## Quellen und weiterführende Artikel

- Rockchip · HDMI RX V1.1.7 · RK-KF-YF-321 · S. 12–13, 23
- [ArmSoM W3](https://www.armsom.org/product-page/lm7-development-kit) · [W3 Hardwaredokumentation](https://docs.armsom.org/armsom-w3)
- [Rockchip HDMI RX: RK3588-Erfassung, TIF/Camera, HDCP und Fehlersuche](/de/articles/070-rockchip-hdmi-rx/)
- [V4L2 · QBUF / DQBUF](https://docs.kernel.org/userspace-api/media/v4l/vidioc-qbuf.html)
- [V4L2 · QUERY_DV_TIMINGS](https://docs.kernel.org/userspace-api/media/v4l/vidioc-query-dv-timings.html)
