---
title: Warum eine Rockchip-NPU trotz 30 FPS veraltete Bilder zeigt
description: Der Durchsatz beschreibt, wie viele Frames pro Sekunde verarbeitet werden, und die End-to-End-Latenz beschreibt, wie alt ein Frame ist.
excerpt: Der Durchsatz beschreibt, wie viele Frames pro Sekunde verarbeitet werden, und die End-to-End-Latenz beschreibt, wie alt ein Frame ist. Mit dem visuellen Programm Rockchip, das kontinuierlich 30 FPS ausgibt, ist es durchaus möglich, die Szene vor Hunderten von Millisekunden anzuzeigen. Alarme oder Elemente der Mensch-Computer-Interaktion sollten vom Zeitpunkt der Erfassung bis zum Zeitpunkt der Anzeige der Ergebnisse oder dem Senden der Nachricht gezählt werden.
translation_key: rockchip-npu-fps-latency-queue
slug: rockchip-npu-fps-latency-queue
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

Mit dem visuellen Programm Rockchip, das kontinuierlich 30 FPS ausgibt, ist es durchaus möglich, die Szene vor Hunderten von Millisekunden anzuzeigen. Alarme oder Elemente der Mensch-Computer-Interaktion sollten vom Zeitpunkt der Erfassung bis zum Zeitpunkt der Anzeige der Ergebnisse oder dem Senden der Nachricht gezählt werden.

## Veröffentlichen Sie einen Zeitstempel im selben Frame

Erfassung von Datensätzen, Einreihen in die Warteschlange, Beginn der Inferenz, Ende der Inferenz und Ausgabezeit. Verwenden Sie denselben monotonen Takt und übergeben Sie die Bildnummer. Wenn die Kamera über eine eigene Uhr verfügt, muss die Taktdomäne angegeben werden, da sonst die Zeitstempel der beiden Geräte nicht direkt subtrahiert werden können.

## Schätzung des Rückstands anhand der Warteschlangentiefe

Nimmt man als Beispiel eine einheitliche Eingabe von 30 Bildern pro Sekunde, entspricht ein Rückstand von 9 Bildern einer Eingabezeitspanne von etwa 300 Millisekunden. Wenn die Modellausführung nur mehr als zehn Millisekunden dauert, das Ergebnis aber immer noch einen halben Takt langsamer ist, überprüfen Sie zunächst die Warteschlangenlänge und die Frame-Verlust-Strategie der Dekodierung, Anzeige oder Netzwerkübertragung.

## Wählen Sie entsprechend der Aufgabendefinition

Bei der Echtzeitvorschau kann das neueste Bild zuerst angezeigt werden. Aufgaben, die eine Frame-für-Frame-Speicherung erfordern, sollten Kapazität, Festplattenplatzierung und Gegendruck berücksichtigen. Nur durch die Aufzeichnung der hohen prozentualen Verzögerung, der Anzahl der verarbeiteten Frames und der Anzahl der verworfenen Frames können wir beurteilen, ob „schnellere Bilder“ die vom Unternehmen geforderte Integrität beeinträchtigen.

## Die Verzögerung, die von den vier Zeitstempeln getrennt werden kann

| Zeitraum | Beschreibung |
| --- | --- |
| Sammeln Sie, um dem Team beizutreten | Treiberbereitstellung und -vorverarbeitung |
| Treten Sie dem Team bei, um mit der Inferenz zu beginnen | Planen von Wartezeiten oder Rückständen |
| Argumentation von Anfang bis Ende | Modellbetrieb |
| Vollständig zur Ausgabe | Nachbearbeitung und Anzeige bzw. Übertragung |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Eine reproduzierbare Kamerapipeline mit V4L2 und GStreamer aufbauen](https://blog.armsom.org/de/articles/005-v4l2-gstreamer-camera-pipeline/)

## Verwandte Fragen

- [Benachteiligte Streams in einer RKNN-Anwendung auf RK3588 erkennen](/de/articles/rockchip-rk3588-npu-two-stream-fairness/)
- [Rockchip-Videoaufzeichnung von langsamen Bild-Uploads entkoppeln](/de/articles/rockchip-snapshot-vs-recording-queue/)
