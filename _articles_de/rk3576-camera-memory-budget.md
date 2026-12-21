---
title: Speicherbedarf für zwei Kamerastreams auf Rockchip RK3576 berechnen
description: Jede der beiden Kameras gibt ein 1080p-Bild aus, was nicht bedeutet, dass nur zwei Bilder im Speicher benötigt werden.
excerpt: Jede der beiden Kameras gibt ein 1080p-Bild aus, was nicht bedeutet, dass nur zwei Bilder im Speicher benötigt werden. Treibererfassung, Vorverarbeitung, Anzeige und Kodierung können jeweils über eigene Pufferwarteschlangen verfügen. Wenn Sie den Speicher für das Sige5-Edge-Vision-Gerät auswählen, listen Sie zunächst die tatsächliche Anzahl der von jeder Stufe gespeicherten Bilder auf.
translation_key: rk3576-camera-memory-budget
slug: rk3576-camera-memory-budget
lang: de
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Treibererfassung, Vorverarbeitung, Anzeige und Kodierung können jeweils über eigene Pufferwarteschlangen verfügen. Wenn Sie den Speicher für das Sige5-Edge-Vision-Gerät auswählen, listen Sie zunächst die tatsächliche Anzahl der von jeder Stufe gespeicherten Bilder auf.

## Berechnen Sie zunächst eine überprüfbare Untergrenze

Ohne Ausrichtung belegt ein 1920×1080 8-Bit-NV12-Frame 3.110.400 Bytes. Wenn die beiden Erfassungskanäle jeweils vier Frames speichern, belegt dieser Link allein etwa 23,7 MiB. Modellgewichte, Laufzeitarbeitsbereiche, Desktops und Kernel werden noch nicht berücksichtigt.

## Ausrichtung erneut verarbeiten und Kopien duplizieren

Erhalten Sie die tatsächliche Anzahl von Bytes pro Zeile, die effektive Höhe und Größe jeder Ebene vom Treiber oder Framework. Bei einer Vorverarbeitung zur Konvertierung in RGB888 berechnen Sie einen Satz von drei Bytes pro Pixelpuffer. Wenn sich mehrere Module denselben DMA-Puffer teilen, wird dieser als einmal zugewiesen gezählt, wobei protokolliert wird, wer ihn besitzt.

## Langzeitkorrektur verwenden

Beobachten Sie den Speicherspitzenwert, wenn zwei Kanäle gleichzeitig gestartet, getrennt und wieder verbunden und die Auflösung umgeschaltet werden. Wenn der Speicher schrittweise mit der Anzahl der Wiederverbindungen zunimmt, wird der Überprüfung alter Warteschlangen und der Pufferfreigabe Vorrang eingeräumt. Durch einfaches Erweitern des Speichers verlängert sich die Zeit bis zum Ausfall.

## 1080p-Pufferbudget ohne Ausrichtung

| Objekt | Berechnen | Besetzen |
| --- | --- | --- |
| Einzelblatt NV12 | 1920 × 1080 × 1.5 | Ungefähr 2,97 MiB |
| Vier NV12 in jeder der beiden Spuren | 8 × 2.97 MiB | Ungefähr 23,7 MiB |
| Ein zusätzlicher RGB888 | 1920 × 1080 × 3 | Ungefähr 5,93 MiB |

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Eine reproduzierbare Kamerapipeline mit V4L2 und GStreamer aufbauen](https://blog.armsom.org/de/articles/005-v4l2-gstreamer-camera-pipeline/)
- [Rockchip Librga-Schnittstelle und Einschränkungen](https://github.com/airockchip/librga)

## Verwandte Fragen

- [Wann darf eine Rockchip-Zero-Copy-Pipeline einen DMA-BUF zurückgeben?](/de/articles/rockchip-dmabuf-buffer-lifetime/)
- [Rockchip-Videoaufzeichnung von langsamen Bild-Uploads entkoppeln](/de/articles/rockchip-snapshot-vs-recording-queue/)
