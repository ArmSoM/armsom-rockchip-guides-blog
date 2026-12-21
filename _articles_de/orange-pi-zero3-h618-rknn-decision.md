---
title: 'Eine Bildverarbeitungsanwendung vom Orange Pi Zero 3 auf RKNN übertragen: Was lässt sich übernehmen?'
description: Orange Pi Zero 3 verwendet Allwinner H618.
excerpt: Orange Pi Zero 3 verwendet Allwinner H618. Als Migrationsressourcen können bereits ausgeführtes Kameralesen, Nachrichtenberichte und Webseitenanzeige verwendet werden, und der RKNN-Link für Rockchip NPU muss auf Hardware platziert werden, die die Toolkette unterstützt. Schauen wir uns zunächst an, welcher Schritt des bestehenden Verfahrens am zeitaufwändigsten ist.
translation_key: orange-pi-zero3-h618-rknn-decision
slug: orange-pi-zero3-h618-rknn-decision
lang: de
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Als Migrationsressourcen können bereits ausgeführtes Kameralesen, Nachrichtenberichte und Webseitenanzeige verwendet werden, und der RKNN-Link für Rockchip NPU muss auf Hardware platziert werden, die die Toolkette unterstützt. Schauen wir uns zunächst an, welcher Schritt des bestehenden Verfahrens am zeitaufwändigsten ist.

## Machen Sie das Denken zu einer unabhängigen Funktion

Speichern Sie ein Eingabebild, die erwartete Modellgröße, eine Kategorietabelle und die Bedeutung der Ausgabefelder. Verwenden Sie dieselbe Schnittstelle, um zuerst die ursprüngliche CPU-Implementierung aufzurufen und dann eine Verbindung zum konvertierten Modell auf Sige5 herzustellen. Die Business-Schicht liest nur die Ergebnisse und kann die Benachrichtigungs- oder Aufzeichnungslogik unabhängig überprüfen.

## Lassen Sie zwei Implementierungen die gleiche Eingabe sehen

Nehmen Sie Bilder aus der Aufnahmedatei und legen Sie die Farben, Zuschneide- und Skalierungsmethoden fest. Vergleichen Sie zunächst den Zielort, das Kategorieranking und die Vertrauensänderungen und führen Sie dann die Echtzeitkamera ein. Tritt der Unterschied in den Ergebnissen nur bei Echtzeiteingaben auf, sollte der Fokus auf Kamera und Vorverarbeitungs-Timing verlagert werden.

## Bewerten Sie den Stromverbrauch und die Verzögerung der gesamten Maschine

Wählen Sie die tatsächliche Laufzeit, Bildrate und Stromversorgungsbedingungen aus und messen Sie den durchschnittlichen Stromverbrauch und die Antwortverzögerung unter derselben Aufgabe. Leicht geplante Snapshots können ausreichend sein, eine kontinuierliche Mehrkanal-Inferenz kann jedoch einen Wechsel der Hardware mehr lohnen. Die Beurteilung sollte auf die Häufigkeit der Vor-Ort-Aufgaben zurückgreifen.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi Zero 3](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepizero3.conf)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)

## Verwandte Fragen

- [Wann braucht ein Kameraprojekt mit Raspberry Pi Zero 2 W eine NPU?](/de/articles/pi-zero-camera-event-budget/)
- [RKNN-Modell vom RK3588 auf RK3576 übertragen: Konvertierung und Prüfung](/de/articles/rockchip-npu-model-cross-target/)
