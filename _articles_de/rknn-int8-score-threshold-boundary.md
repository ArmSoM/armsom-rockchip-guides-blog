---
title: Warum eine RKNN-Erkennung an der INT8-Schwelle verschwindet
description: Einen Kandidaten vom ganzzahligen Ausgangswert bis zum Vergleich in der Nachverarbeitung verfolgen.
excerpt: Einen Kandidaten vom ganzzahligen Ausgangswert bis zum Vergleich in der Nachverarbeitung verfolgen.
translation_key: rknn-int8-score-threshold-boundary
slug: rknn-int8-score-threshold-boundary
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: ai
products: []
tags:
- RKNN
- INT8
- post-processing
image: /assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp
social_image: /assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp
social_image_alt: Drei benachbarte Ausgangswerte und ihre Scores an der Schwelle
---

## Den richtigen Ausgang finden

Bild, Modell und Position festhalten. Index, Datentyp, Quantisierungsart, Skala und Nullpunkt des Ausgangs erfassen. Boxkoordinaten, Klassenwerte und Hilfssummen können unterschiedliche Parameter haben. Liefert die Laufzeit bereits Gleitkommawerte, diese direkt verwenden.

## Die Grenze nachrechnen

Für einen pro Tensor affin quantisierten Score gilt (q − zp) × scale. Bei Skala 0,02 und Nullpunkt −5 ergeben 19, 20 und 21 die Werte 0,48, 0,50 und 0,52. Der mittlere Fall zeigt, ob die Implementierung Gleichheit zulässt oder strikt größer verlangt.

```text
scale = 0.02     zp = -5
q = 19     (19 + 5) × 0.02 = 0.48
q = 20     (20 + 5) × 0.02 = 0.50
q = 21     (21 + 5) × 0.02 = 0.52
```

![Drei benachbarte Ausgangswerte und ihre Scores an der Schwelle](/assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp)

## Einen Kandidaten verfolgen

Rohwert und zurückgerechneten Wert ausgeben und die Boxen nach Vorfilter, Klassenwahl und NMS zählen. Bei Logits zuerst die im Modell vorgesehene Aktivierung anwenden. Vor einer globalen Schwellenänderung Vorzeichen, Rundung und Vergleichsoperator prüfen.

Die drei Werte eignen sich als Regressionstest. Noch vor der NMS bleibt bei einem strikten Vergleich der rekonstruierten Scores ein Kandidat übrig, mit Gleichheitszeichen bleiben zwei. Abweichungen an dieser Stelle weisen auf die Vorfilter hin.

## Quellen und weiterführende Lektüre

- [Rockchip · RKNN Model Zoo / YOLOv8 postprocess.cc](https://github.com/airockchip/rknn_model_zoo/blob/main/examples/yolov8/cpp/postprocess.cc)
- [RKNN2 SDK V2.5.0 · Quantisierung, hybride Quantisierung und QAT](/de/articles/rknn-v250-sdk-guide-quantization/)
