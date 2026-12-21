---
title: Verschobene YOLO-Boxen auf Rockchip nach Letterboxing korrigieren
description: Die Erkennungskategorie ist korrekt, aber der Rahmen ist immer zu hoch oder zu niedrig.
excerpt: Die Erkennungskategorie ist korrekt, aber der Rahmen ist immer zu hoch oder zu niedrig. Der häufigste Grund ist, dass bei der Nachbearbeitung vergessen wird, die zusätzlichen Kanten zu subtrahieren. Beim Anpassen von YOLO auf dem Rockchip-Board sollten gleichzeitig die Originalbildgröße, die skalierte Größe und die tatsächliche vierseitige Polsterung aufgezeichnet werden. Die Modelleingabegröße allein kann nicht alle Transformationen wiederherstellen.
translation_key: rockchip-yolo-letterbox-coordinate-map
slug: rockchip-yolo-letterbox-coordinate-map
lang: de
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Der häufigste Grund ist, dass bei der Nachbearbeitung vergessen wird, die zusätzlichen Kanten zu subtrahieren. Beim Anpassen von YOLO auf dem Rockchip-Board sollten gleichzeitig die Originalbildgröße, die skalierte Größe und die tatsächliche vierseitige Polsterung aufgezeichnet werden. Die Modelleingabegröße allein kann nicht alle Transformationen wiederherstellen.

## Berechnen Sie einen Mittelpunkt von Hand

Skalieren Sie von 1280 × 720 auf 640 × 640, der Skalierungsfaktor beträgt 0,5 und das effektive Bild beträgt 640 × 360. Wenn Sie die Kanten in der Mitte auffüllen möchten, fügen Sie oben und unten 140 Pixel hinzu. Der Punkt (320.320) in der Netzwerkeingabe kehrt zu (640.360) im Originalbild zurück. Die vertikale Koordinate muss zunächst um 140 reduziert und dann durch 0,5 geteilt werden.

## Verarbeitung der Rundung realer Bilder

Wenn die neue Größe eine ungerade Zahl ist, können sich die oberen und unteren bzw. linken und rechten Zusatzkanten um ein Pixel unterscheiden. Die bei der Vorverarbeitung tatsächlich verwendeten linken und oberen Versätze sowie die effektive Breite und Höhe bleiben erhalten und werden bei der Rücktransformation wiederverwendet. Um auf eine feste Breite und Höhe zu strecken, verwenden Sie das horizontale bzw. vertikale Skalierungsverhältnis.

## Wählen Sie Proben aus, bei denen Fehler erkennbar sind

Verwenden Sie für die Regression eine Markierung in der Nähe der oberen linken Ecke und eine Markierung in der Nähe der Unterseite und testen Sie sowohl horizontale als auch vertikale Bildschirme gleichzeitig. Wenn das Mittelfeld korrekt erscheint, der Kantenfehler jedoch zunimmt, überprüfen Sie die Koordinateneinheiten, die Breiten- und Höhenreihenfolge sowie den Zeitpunkt des Zuschneidens auf die Bildgrenze.

## Stellen Sie die beiden Koordinaten im Beispiel wieder her

| Modelleingabekoordinaten | Originalbildkoordinaten | Bedeutung |
| --- | --- | --- |
| 320 × 320 | 640 × 360 | Bildschirmmitte |
| 0 × 140 | 0 × 0 | Obere linke Ecke des effektiven Bildschirms |
| 0 × 0 | fällt in den Ergänzungsbereich | kann nicht direkt als obere linke Ecke des Ziels verwendet werden |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Rockchip Librga-Schnittstelle und Einschränkungen](https://github.com/airockchip/librga)

## Verwandte Fragen

- [NV12 mit Rockchip RGA zuschneiden, wenn die Box auf einem ungeraden Pixel beginnt](/de/articles/rockchip-rga-crop-roi-alignment/)
- [Rockchip-NPU meldet immer dieselbe Klasse: Farbkanäle und Tensorlayout prüfen](/de/articles/rockchip-rknn-rgb-bgr-probe/)
