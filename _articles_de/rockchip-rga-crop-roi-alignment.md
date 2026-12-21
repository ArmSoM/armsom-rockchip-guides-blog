---
title: NV12 mit Rockchip RGA zuschneiden, wenn die Box auf einem ungeraden Pixel beginnt
description: Der Erkennungsrahmen ist eine Gleitkommakoordinate, und der Bildbeschleuniger empfängt ein Rechteck mit Format, Schrittgröße und Grenzbeschränkungen.
excerpt: Der Erkennungsrahmen ist eine Gleitkommakoordinate, und der Bildbeschleuniger empfängt ein Rechteck mit Format, Schrittgröße und Grenzbeschränkungen. Wenn der Modellrahmen direkt an RGA übergeben wird, wird möglicherweise ein Fehler gemeldet, wenn sich das Ziel nahe am Rand befindet. Der Geschäftsrahmen und der tatsächliche Stichprobenrahmen sollten getrennt aufbewahrt werden, um die Erklärung von Positionsunterschieden nach dem Zuschneiden zu erleichtern.
translation_key: rockchip-rga-crop-roi-alignment
slug: rockchip-rga-crop-roi-alignment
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

Wenn der Modellrahmen direkt an RGA übergeben wird, wird möglicherweise ein Fehler gemeldet, wenn sich das Ziel nahe am Rand befindet. Der Geschäftsrahmen und der tatsächliche Stichprobenrahmen sollten getrennt aufbewahrt werden, um die Erklärung von Positionsunterschieden nach dem Zuschneiden zu erleichtern.

## Einschränkungen durch Chroma-Sampling anzeigen

Chroma für NV12 wird von 2×2 Luma-Pixeln horizontal und vertikal geteilt. Die Zulässigkeit des Zuschneidens von Startpunkten und Größen hängt auch von der RGA-Generierung und dem RGA-Format ab. Überprüfen Sie die aktuelle Librga-Unterstützungstabelle, verwenden Sie die Inspektionsschnittstelle, um die Eingabe- und Ausgabebeschreibungen zu überprüfen, und verallgemeinern Sie die Ausrichtungsregeln eines bestimmten Chips nicht auf alle Plattformen.

## Verarbeiten eines Begrenzungsrahmens

Angenommen, der Geschäftsfokusbereich beginnt bei x = 101 und die aktuelle Kombination erfordert einen geraden Startpunkt, der nach links auf 100 erweitert werden kann und die rechte Grenze neu berechnet wird. Wenn es den Rand des Bildschirms erreicht hat, muss es vor und nach der Erweiterung auf ein gültiges Rechteck zugeschnitten werden. Übergeben Sie den Offset des Geschäftsrahmens relativ zum neuen Stichprobenrahmen an die Nachbearbeitung.

## Verwenden Sie Ecken, um eine Regression durchzuführen

Wählen Sie mindestens die oberen linken, unteren rechten und sehr schmalen Rechtecke aus und zeichnen Sie die tatsächlichen Übermittlungsparameter und Rückgabewerte auf. Gewöhnliche zentrierte Ziele passieren immer, es kann jedoch nicht nachgewiesen werden, dass Ecken und winzige Ziele auch korrekt zugeschnitten werden können.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Rockchip Librga-Schnittstelle und Einschränkungen](https://github.com/airockchip/librga)
- [Eine reproduzierbare Kamerapipeline mit V4L2 und GStreamer aufbauen](https://blog.armsom.org/de/articles/005-v4l2-gstreamer-camera-pipeline/)

## Verwandte Fragen

- [Verschobene YOLO-Boxen auf Rockchip nach Letterboxing korrigieren](/de/articles/rockchip-yolo-letterbox-coordinate-map/)
- [Bildfehler am Rand bei Rockchip NV12: Zeilenabstand und UV-Offset prüfen](/de/articles/rockchip-nv12-row-stride-green-frame/)
