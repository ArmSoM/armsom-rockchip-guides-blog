---
title: Wann darf eine Rockchip-Zero-Copy-Pipeline einen DMA-BUF zurückgeben?
description: Ein Dateideskriptor kann einen Verweis auf denselben Puffer zwischen Modulen übergeben, dies bedeutet jedoch nicht, dass alle Benutzer das Lesen und Schreiben abgeschlossen haben.
excerpt: Ein Dateideskriptor kann einen Verweis auf denselben Puffer zwischen Modulen übergeben, dies bedeutet jedoch nicht, dass alle Benutzer das Lesen und Schreiben abgeschlossen haben. Wenn Kamera, RGA und Anzeige parallel arbeiten, kann eine vorzeitige Rückgabe des Puffers an die Erfassungswarteschlange die Daten überschreiben, die im nächsten Bild noch angezeigt werden.
translation_key: rockchip-dmabuf-buffer-lifetime
slug: rockchip-dmabuf-buffer-lifetime
lang: de
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Wenn Kamera, RGA und Anzeige parallel arbeiten, kann eine vorzeitige Rückgabe des Puffers an die Erfassungswarteschlange die Daten überschreiben, die im nächsten Bild noch angezeigt werden.

## Zeichnen Sie einen Lebenszyklus für jeden Puffer

Bereitstellung der Sammlung, Importbeschleuniger, Übermittlung, Abschluss, Downstream-Freigabe und erneute Warteschlangenaufzeichnung. Die Rückgabe der asynchronen Übermittlung beweist nur, dass die Aufgabe in den Verarbeitungsfluss eingetreten ist. Überprüfen Sie die Abschlussbenachrichtigung, den Synchronisierungszaun und die Eigentumsvereinbarung der aktuellen API. Das Lesen und Schreiben der CPU muss auch den entsprechenden Synchronisationsanforderungen entsprechen.

## Finden Sie die Wiederverwendungsmöglichkeit anhand der Seriennummer

Fügen Sie dem Testrahmen ein erkennbares Muster hinzu, und das Protokoll wird entsprechend dem Pufferindex und der Dienstrahmennummer aufgezeichnet. Wenn die nächste Einreihung desselben Puffers vor dem Downstream-Abschluss des vorherigen Frames erfolgt, wird der Korrektur der Freigabebedingung Priorität eingeräumt. Durch Erhöhen der Anzahl der Puffer kann die Häufigkeit des Auftretens verringert werden, die Race Conditions werden jedoch nicht beseitigt.

## Entscheiden, wohin kopiert werden soll

Wenn ein langsamer Verbraucher Screenshots nur gelegentlich speichert, kann es kostengünstiger sein, seine Daten allein zu kopieren, als den Hauptsammlungspool für längere Zeit zu belegen. Nutzen Sie den Spitzenspeicher, ausgelassene Frames des Hauptkanals und die Tail-Latenz, um Änderungen auszuwerten, sodass eine Nullkopie eine stabile Ausgabe liefern kann.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Linux-Kernel-DMA-BUF-Synchronisierung und -Freigabe](https://docs.kernel.org/driver-api/dma-buf.html)
- [Rockchip Librga-Schnittstelle und Einschränkungen](https://github.com/airockchip/librga)

## Verwandte Fragen

- [Speicherbedarf für zwei Kamerastreams auf Rockchip RK3576 berechnen](/de/articles/rk3576-camera-memory-budget/)
- [Rockchip-Videoaufzeichnung von langsamen Bild-Uploads entkoppeln](/de/articles/rockchip-snapshot-vs-recording-queue/)
