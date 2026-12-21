---
title: 'RKNN-Modell vom RK3588 auf RK3576 übertragen: Konvertierung und Prüfung'
description: Für Plattformen, die beide von RKNN-Tools unterstützt werden, müssen die Kompilierungsziele und Laufzeitbeschränkungen noch überprüft werden.
excerpt: Für Plattformen, die beide von RKNN-Tools unterstützt werden, müssen die Kompilierungsziele und Laufzeitbeschränkungen noch überprüft werden. Verwenden Sie ONNX, Kalibrierungsbeispiele und Konvertierungsskripte als Quellressourcen, um eindeutige Konvertierungsergebnisse für jedes Ziel zu speichern. Auf diese Weise kann das von Sige7 weitergegebene Erkennungsmodell auf geordnete Weise auf Sige5 übertragen werden.
translation_key: rockchip-npu-model-cross-target
slug: rockchip-npu-model-cross-target
lang: de
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Verwenden Sie ONNX, Kalibrierungsbeispiele und Konvertierungsskripte als Quellressourcen, um eindeutige Konvertierungsergebnisse für jedes Ziel zu speichern. Auf diese Weise kann das von Sige7 weitergegebene Erkennungsmodell auf geordnete Weise auf Sige5 übertragen werden.

## Behalten Sie für den Vergleich den gleichen Ausgangspunkt bei

Frieren Sie zunächst den ursprünglichen Modellprüfwert, die Bedeutung des Eingabetensors und eine Reihe von Bildern ein, die Normal- und Grenzszenen abdecken. Legen Sie die Zielplattform in den beiden Konvertierungskonfigurationen explizit fest und speichern Sie bediener- oder präzisionsbezogene Alarme. Beschriften Sie den Zielchip nicht einfach durch Ändern des Dateinamens.

## Vergleichen Sie, welche Ebene sich zu ändern beginnt

Vergleichen Sie nacheinander die ursprüngliche Frame-Ausgabe, die konvertierte Ausgabe und die Board-End-Ausgabe. Wenn sich die Eingabedaten aufgrund der Farbreihenfolge oder der Skalierungsstrategie geändert haben, geben Sie sie zunächst einheitlich ein. Um die Klassifizierung zu beurteilen, können Sie die ersten paar und das Konfidenzniveau vergleichen. Die Beurteilung der Erkennung hängt auch von der Position des Frames und dem Nachbearbeitungsschwellenwert ab.

## Bereitstellung zur Erkennung von Nichtübereinstimmungen zulassen

Speichern Sie die Zielplatinenidentifikation und die Modellzusammenfassung in der Anwendungskonfiguration und zeichnen Sie die tatsächlich ausgewählte Datei während der Ladephase auf. Der Regressionsbericht listet die Genauigkeitsrate, zeitaufwändige Verteilung und fehlgeschlagene Proben nach Board-Typ auf, um zu vermeiden, dass ein einzelnes Beispiel als „gerahmt“ als plattformübergreifende Vervollständigung behandelt wird.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## Verwandte Fragen

- [RKNN-Modelle mit passender Rockchip-Laufzeit und passendem Systemabbild ausliefern](/de/articles/rockchip-rknn-host-runtime-manifest/)
- [Rockchip-NPU meldet immer dieselbe Klasse: Farbkanäle und Tensorlayout prüfen](/de/articles/rockchip-rknn-rgb-bgr-probe/)
