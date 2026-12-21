---
title: 'Bildfehler am Rand bei Rockchip NV12: Zeilenabstand und UV-Offset prüfen'
description: Die sichtbare Breite eines Bildes entspricht nicht unbedingt dem Abstand zwischen zwei benachbarten Zeilen im Speicher.
excerpt: Die sichtbare Breite eines Bildes entspricht nicht unbedingt dem Abstand zwischen zwei benachbarten Zeilen im Speicher. Das Lesen ausgerichteter Rockchip-Videopuffer als ein kontinuierliches, enges Bild kann zu einer Fehlausrichtung auf der rechten Seite oder zu Verschiebungen der Farbebene führen. Rufen Sie das Layout zunächst von der Produktionspufferschnittstelle ab und leiten Sie es nicht nur von der Bildschirmgröße ab.
translation_key: rockchip-nv12-row-stride-green-frame
slug: rockchip-nv12-row-stride-green-frame
lang: de
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Das Lesen ausgerichteter Rockchip-Videopuffer als ein kontinuierliches, enges Bild kann zu einer Fehlausrichtung auf der rechten Seite oder zu Verschiebungen der Farbebene führen. Rufen Sie das Layout zunächst von der Produktionspufferschnittstelle ab und leiten Sie es nicht nur von der Bildschirmgröße ab.

## Betrachten Sie die Fehlausrichtung anhand einer Reihe von Zahlen

Wenn das Bild 1920 Pixel breit ist und jede Zeile der 8-Bit-Helligkeitsebene tatsächlich 2048 Bytes belegt, dann beginnt die nächste Zeile Y 2048 Bytes nach der vorherigen Zeile. Eine Erhöhung um 1920 führt zu zusätzlichen 128 Bytes pro Zeile. Der UV-Startpunkt hängt auch von der tatsächlich zugewiesenen Höhe, dem Ebenenversatz und dem Puffergewebe ab.

## Erstellen Sie eine übersichtliche Vergleichstabelle

Nur für Eingaben, bei denen bestätigt wurde, dass es sich um ein lineares Layout handelt, kopieren Sie das sichtbare Y Zeile für Zeile entsprechend dem tatsächlichen Schritt und kopieren Sie dann das UV entsprechend dem Deskriptor. Überprüfen Sie die beiden Chromatizitätssequenzen von NV12 bzw. NV21. Komprimierte oder geänderte Oberflächen sollten einem Konvertierungspfad folgen, der ihr Format unterstützt.

## Welches Bild zur Beurteilung von Unterschieden verwendet werden soll

Speichern Sie den ursprünglichen Deskriptor, die konvertierte Kompaktkarte und das Ergebnis der Bildschirmanzeige. Das kompakte Diagramm ist korrekt, wird jedoch nicht ordnungsgemäß angezeigt, und der Umfang liegt hauptsächlich im nachfolgenden Anzeige- oder Importvorgang. Wenn das kompakte Diagramm ebenfalls abnormal ist, greifen Sie auf die Überprüfung des Produzentenformats und des Pufferoffsets zurück.

## Felder werden gespeichert, wenn der lineare NV12 Bilder liest

| -Feld | Was zu entscheiden ist |
| --- | --- |
| Sichtbare Breite und Höhe | Anzeigebereich des Ausgabebildes |
| Zeilenschrittgröße von Y und UV | Wie viele Bytes werden jedes Mal in die nächste Zeile verschoben? |
| Startpunkt oder Offset der Ebene | Wo werden kolorimetrische Daten gelesen? |
| Identifizierung des Speicherlayouts | Kann ich die CPU direkt zum zeilenweisen Lesen verwenden? |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Rockchip MPP- und Codec-Beispiele](https://github.com/rockchip-linux/mpp)
- [Rockchip Librga-Schnittstelle und Einschränkungen](https://github.com/airockchip/librga)

## Verwandte Fragen

- [NV12 mit Rockchip RGA zuschneiden, wenn die Box auf einem ungeraden Pixel beginnt](/de/articles/rockchip-rga-crop-roi-alignment/)
- [Wann darf eine Rockchip-Zero-Copy-Pipeline einen DMA-BUF zurückgeben?](/de/articles/rockchip-dmabuf-buffer-lifetime/)
