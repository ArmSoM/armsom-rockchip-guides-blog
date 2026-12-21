---
title: Benachteiligte Streams in einer RKNN-Anwendung auf RK3588 erkennen
description: Wenn sich zwei Kameras eine Rockchip-NPU teilen, kann nur ein Blick auf die Gesamt-FPS die Situation verdecken, dass eine Kamera nicht für längere Zeit eingeplant werden kann.
excerpt: Wenn sich zwei Kameras eine Rockchip-NPU teilen, kann nur ein Blick auf die Gesamt-FPS die Situation verdecken, dass eine Kamera nicht für längere Zeit eingeplant werden kann. Baseline mit zwei festen Videos und derselben Zielbildrate, bevor der Parallelitätskontext oder die Kernzuweisung berücksichtigt wird. Der Wert der Kerneinstellungen hängt von der aktuellen Laufzeitbibliothek und dem Chip-Unterstützungsbereich ab.
translation_key: rockchip-rk3588-npu-two-stream-fairness
slug: rockchip-rk3588-npu-two-stream-fairness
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

Baseline mit zwei festen Videos und derselben Zielbildrate, bevor der Parallelitätskontext oder die Kernzuweisung berücksichtigt wird. Der Wert der Kerneinstellungen hängt von der aktuellen Laufzeitbibliothek und dem Chip-Unterstützungsbereich ab.

## Separate Buchhaltung

Speichern Sie die Anzahl der Eingaben, die Anzahl der Frames, die tatsächlich in die Inferenz eintreten, die Anzahl der Abschlüsse, die Warteschlangenwartezeit und die End-to-End-Verzögerung für jeden Pfad. Wenn Kanal A kontinuierlich 25 FPS und Kanal B nur 5 FPS erreicht, erfüllen die insgesamt 30 FPS möglicherweise immer noch das ursprüngliche Dashboard-Ziel, können aber nicht die geschäftlichen Einschränkungen von 15 FPS für jeden Kanal erfüllen.

## Eingabeabweichung ausschließen

Tauschen Sie die Eingangsquellen der beiden Videos aus und lassen Sie jeden Kanal einmal laufen. Wenn Sie das Video immer verfolgen, sollten Sie sich zunächst die Auflösung, Dekodierung und Anzahl der Ziele ansehen. Wenn die Langsamkeit immer der Kanalnummer folgt, schauen Sie sich die Aufgabenverteilung, die Sperrgranularität und die Ergebnisaggregationsmethode an.

## Lassen Sie die Akzeptanz jeden Weg schützen

Zeichnen Sie die schlechteste Leistung eines Kanals auf, wenn zwei Kanäle gleichzeitig gestartet werden, ein Kanal getrennt und wieder verbunden wird und ein Kanal plötzlich auf ein komplexes Bild stößt. Nachdem die Mindestabschlussrate und die Obergrenze der Verzögerung für jeden Kanal vereinbart wurden, wird der Gesamtdurchsatz zum Vergleich verschiedener Planungslösungen verwendet.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## Verwandte Fragen

- [Warum eine Rockchip-NPU trotz 30 FPS veraltete Bilder zeigt](/de/articles/rockchip-npu-fps-latency-queue/)
- [Zeigen zwei Orange-Pi-Kamerabilder denselben Moment? Synchronität messen](/de/articles/orange-pi-two-camera-time-pairing/)
