---
title: Rockchip-Videoaufzeichnung von langsamen Bild-Uploads entkoppeln
description: Nach der Aufnahme eines Bildes wird die Datei geschrieben und synchron im Kamera-Callback hochgeladen.
excerpt: Nach der Aufnahme eines Bildes wird die Datei geschrieben und synchron im Kamera-Callback hochgeladen. Wenn das Netzwerk langsamer wird, wird die gesamte Sammlungsverbindung gestoppt. Die Aufzeichnung muss kontinuierlich erfolgen und der Upload darf verzögert werden. Für beide sollten unterschiedliche Pufferungs- und Ausfallstrategien angewendet werden. Notieren Sie beim Entwerfen zunächst, wie lange jeder Datentyp warten darf.
translation_key: rockchip-snapshot-vs-recording-queue
slug: rockchip-snapshot-vs-recording-queue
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

Wenn das Netzwerk langsamer wird, wird die gesamte Sammlungsverbindung gestoppt. Die Aufzeichnung muss kontinuierlich erfolgen und der Upload darf verzögert werden. Für beide sollten unterschiedliche Pufferungs- und Ausfallstrategien angewendet werden. Notieren Sie beim Entwerfen zunächst, wie lange jeder Datentyp warten darf.

## Berechnen Sie die Kosten des Rückstands

Unter der Annahme, dass jede Erfassung durchschnittlich 300 KB beträgt und zwei Erfassungen pro Sekunde erfasst werden, werden ungefähr 360 MB Daten angesammelt, wenn das Netzwerk zehn Minuten lang getrennt ist, und der Verzeichnis- und Wiederholungsaufwand wurde noch nicht berechnet. Ob der Cache im Arbeitsspeicher oder auf der Festplatte abgelegt werden soll und welche Kategorie verworfen werden soll, wenn er voll ist, sollte vor dem Online-Gehen entschieden werden.

## Separater Pufferlebenszyklus

Frames, die vom Aufzeichnungsthread an den Encoder übergeben werden, können noch referenziert werden, bevor die Verarbeitung abgeschlossen ist. Wenn der Capture-Zweig längere Zeit denselben Poolpuffer belegt, wird die Sammlung umgekehrt blockiert. Sie können Niederfrequenz-Snapshots an bestimmten Orten kopieren oder einen begrenzten unabhängigen Pufferpool einführen und den tatsächlichen Overhead vergleichen.

## Wiederherstellungsprozess erneut testen

Halten Sie das Upload-Empfangsende in der Testumgebung an und beobachten Sie, ob der Aufzeichnungszeitstempel kontinuierlich ist und ob die Festplatte die festgelegte Obergrenze erreicht hat. Begrenzen Sie nach der Wiederherstellung des Netzwerks die Neuübertragungsrate und überprüfen Sie die Anzahl der Videos und Screenshots. Nur wenn die Aufzeichnung in Echtzeit fortgesetzt werden kann, wenn das Netzwerk wiederhergestellt ist, kann der gesamte Fehlerprozess als gelöst betrachtet werden.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Rockchip MPP- und Codec-Beispiele](https://github.com/rockchip-linux/mpp)
- [Eine reproduzierbare Kamerapipeline mit V4L2 und GStreamer aufbauen](https://blog.armsom.org/de/articles/005-v4l2-gstreamer-camera-pipeline/)

## Verwandte Fragen

- [Wann darf eine Rockchip-Zero-Copy-Pipeline einen DMA-BUF zurückgeben?](/de/articles/rockchip-dmabuf-buffer-lifetime/)
- [Doppelte Messwerte auf einem Orange-Pi-Seriell-Dashboard nach Netzausfall vermeiden](/de/articles/orange-pi-serial-dashboard-offline-cache/)
