---
title: 'RKNN erkennt Objekte am Tag, übersieht sie nachts: den Kalibrierdatensatz überarbeiten'
description: Lassen Sie zunächst das Gleitkommamodell und das Quantisierungsmodell denselben Stapel von Nachtbildern verarbeiten.
excerpt: Lassen Sie zunächst das Gleitkommamodell und das Quantisierungsmodell denselben Stapel von Nachtbildern verarbeiten. Wenn beides fehlt, haben Trainingsdaten, Belichtung oder optische Bedingungen mehr Priorität. Wenn der Fehler hauptsächlich nach der Quantisierung auftritt, fahren Sie mit dem Kalibrierungssatz fort. Dadurch werden Maskierungsprobleme durch wiederholtes Anpassen des Schwellenwerts vermieden.
translation_key: rockchip-rknn-night-calibration
slug: rockchip-rknn-night-calibration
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

Wenn beides fehlt, haben Trainingsdaten, Belichtung oder optische Bedingungen mehr Priorität. Wenn der Fehler hauptsächlich nach der Quantisierung auftritt, fahren Sie mit dem Kalibrierungssatz fort. Dadurch werden Maskierungsprobleme durch wiederholtes Anpassen des Schwellenwerts vermieden.

## Ziehen Sie Proben entsprechend der Verteilung vor Ort

Gruppieren Sie Tageszeit, Hintergrundbeleuchtung, Unterlicht, Infrarot-Fülllicht und Bewegungsunschärfe und zeichnen Sie die Quelle und Vorverarbeitung jeder Gruppe auf. Einhundert benachbarte Bilder in einem fortlaufenden Video können nahezu gleich sein, und es sollten Samples mit unterschiedlichen Zeiten, Abständen und Hintergründen hinzugefügt werden. Kalibrierung und Endauswertung bleiben unabhängige Sets.

## Verluste Gruppe für Gruppe aufzeichnen

Erkennungsschwellenwerte und Kennzeichnungsregeln wurden korrigiert, echte positive Ergebnisse, falsch positive Ergebnisse und verpasste Erkennungen für jede Gruppe aufgelistet und mehrere Bilder mit den größten Änderungen manuell angezeigt. Wenn der Gesamtdurchschnitt ähnlich ist, die Nachtgruppe jedoch deutlich schlechter ist, sollte der quantisierungsempfindliche Operator um diese Gruppe herum kalibriert oder überprüft werden.

## Nehmen Sie eine begrenzte Änderung vor

Ersetzen Sie zunächst nur das Kalibrierungsmuster und behalten Sie dabei das Modell, die Eingabegröße und die Platinenendanwendung bei. Anschließend wurde der Test anhand der gespeicherten Nachtaufnahmen erneut getestet und anschließend überprüft, ob es tagsüber zu einer Zunahme von Fehlalarmen kam. Die Probenahmebedingungen werden bei Lieferung in die Modellbeschreibung geschrieben, um eine erneute Bewertung nach dem Austausch des Sensors zu erleichtern.

## Füllen Sie das Nachttestprotokoll aus

| Bedingungen | Beweise werden zuerst gespeichert | Wichtige Beobachtungen |
| --- | --- | --- |
| Unter der Straßenlaterne | Der gleiche Originalrahmen und die gleiche Anmerkung | Fehlende Erkennung von Fußgängern bei Gegenlicht |
| Infrarot-Fülllicht | Status des Fülllichtschalters | Überbelichtetes Ziel im Nahbereich |
| Autolichter fahren vorbei | Serienbilder und Belichtungszeit | Ob Fehlalarme im hervorgehobenen Bereich konzentriert sind |

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## Verwandte Fragen

- [Rockchip-NPU meldet immer dieselbe Klasse: Farbkanäle und Tensorlayout prüfen](/de/articles/rockchip-rknn-rgb-bgr-probe/)
- [RKNN-Modell vom RK3588 auf RK3576 übertragen: Konvertierung und Prüfung](/de/articles/rockchip-npu-model-cross-target/)
