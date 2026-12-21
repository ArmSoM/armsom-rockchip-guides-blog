---
title: 'Rockchip-NPU meldet immer dieselbe Klasse: Farbkanäle und Tensorlayout prüfen'
description: Die Behandlung des von OpenCV gelesenen BGR als RGB und die Interpretation des NHWC-Speichers als NCHW kann zu Tensoren mit korrekter Größe, aber falscher Bedeutung führen.
excerpt: Die Behandlung des von OpenCV gelesenen BGR als RGB und die Interpretation des NHWC-Speichers als NCHW kann zu Tensoren mit korrekter Größe, aber falscher Bedeutung führen. Das Modell läuft also erfolgreich, liefert aber immer wieder seltsame Klassifizierungen. Indem man die Vorverarbeitung zunächst mit manuell berechenbaren Eingaben überprüft, lässt sich die Ursache leichter finden als durch die Betrachtung realer Fotos.
translation_key: rockchip-rknn-rgb-bgr-probe
slug: rockchip-rknn-rgb-bgr-probe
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

Das Modell läuft also erfolgreich, liefert aber immer wieder seltsame Klassifizierungen. Indem man die Vorverarbeitung zunächst mit manuell berechenbaren Eingaben überprüft, lässt sich die Ursache leichter finden als durch die Betrachtung realer Fotos.

## Konstruieren Sie eine asymmetrische Eingabe

Machen Sie ein Testbild mit Rot links und Blau rechts und fügen Sie in einer Ecke einen kleinen grünen Block hinzu. Speichern Sie die tatsächlichen Bytes oder Statistiken, bevor Sie sie in das Modell einspeisen. Sollte die Reihenfolge der Kanäle im roten Bereich falsch sein, überprüfen Sie zunächst die Farbkonvertierung. Wenn die Farben in der gesamten Zeile wiederholt falsch ausgerichtet sind, überprüfen Sie die Dimensionsreihenfolge und die Schrittgröße erneut.

## Die Verifizierungsnormalisierung wird nur einmal durchgeführt

Listen Sie den anfänglichen Pixelbereich, die Orte der Subtraktion und Skalierung auf und ob eine äquivalente Verarbeitung während der Tool-Chain-Konvertierung konfiguriert wurde. Die wiederholte Ausführung desselben Prozesses auf den Anwendungs- und Modell-Frontends führt zu Bereichsausnahmen. Vergleichen Sie den spezifischen Wert eines roten Pixels bei jedem Schritt, ohne zuerst den gesamten Datensatz auszuführen.

## Zurück zur eigentlichen Aufgabe

Das Testdiagramm wird zur Überprüfung des Datenkanals verwendet und ist nicht für die Bewertung der Modellgenauigkeit verantwortlich. Verwenden Sie nach der Korrektur eine beschriftete kleine Probe, um die Endergebnisse des ursprünglichen Rahmens und der Platte zu vergleichen, und speichern Sie diese Sondenkarte in der Anwendungsregression, um zu verhindern, dass Farbfehler erneut auftreten, wenn die Lesebibliothek ersetzt wird.

## Der Referenzwert eines Stücks roter Sonde

| Stufe | Beispiel eines einzelnen Pixels im roten Bereich |
| --- | --- |
| 8-Bit-RGB | Rot 255 Grün 0 Blau 0 |
| 8-Bit-BGR | Blau 0 Grün 0 Rot 255 |
| RGB nur geteilt durch 255 | Rot 1,0 Grün 0 Blau 0 |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## Verwandte Fragen

- [Verschobene YOLO-Boxen auf Rockchip nach Letterboxing korrigieren](/de/articles/rockchip-yolo-letterbox-coordinate-map/)
- [RKNN erkennt Objekte am Tag, übersieht sie nachts: den Kalibrierdatensatz überarbeiten](/de/articles/rockchip-rknn-night-calibration/)
