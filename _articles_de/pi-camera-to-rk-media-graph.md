---
title: Eine Raspberry-Pi-Kamera entlang der Sige7-Medienpipeline prüfen
description: Das Kamerakabel ist das am häufigsten gekaufte Zubehörteil bei der plattformübergreifenden Transplantation.
excerpt: Das Kamerakabel ist das am häufigsten gekaufte Zubehörteil bei der plattformübergreifenden Transplantation. Bestätigen Sie zunächst das Sensormodell, die Kabelpins, die Richtung, den Kanal und die Spannung und lernen Sie dann, wie Sie den Kamerabefehl des Raspberry Pi ersetzen. Schnittstellen mit der gleichen Anzahl von Pins können Strom und Signale an unterschiedliche Orte anschließen.
translation_key: pi-camera-to-rk-media-graph
slug: pi-camera-to-rk-media-graph
lang: de
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Bestätigen Sie zunächst das Sensormodell, die Kabelpins, die Richtung, den Kanal und die Spannung und lernen Sie dann, wie Sie den Kamerabefehl des Raspberry Pi ersetzen. Schnittstellen mit der gleichen Anzahl von Pins können Strom und Signale an unterschiedliche Orte anschließen.

## Überprüfen Sie die drei Links nacheinander

Der erste Abschnitt ist die Bedienoberfläche, die prüft, ob der Sensortreiber das Gerät identifizieren kann. Der zweite Abschnitt ist die Übertragungsfläche. Verwenden Sie media-ctl -p, um die Verbindung zwischen Sensor, CSI-Empfänger und nachfolgenden Einheiten anzuzeigen. Das dritte Segment ist eine Bildausgabe, die bestätigt, dass der von der Anwendung geöffnete Knoten zum erwarteten Pfad gehört und das ausgewählte Format unterstützt.

## Verwenden Sie einen gespeicherten Rahmen, um den Bereich einzugrenzen

Nehmen Sie zunächst ein Bild mit niedriger Auflösung oder im veröffentlichten Modus des Sensors auf und zeichnen Sie die tatsächliche Größe, das Pixelformat und die Anzahl der Bytes auf. Wenn Sie Bayer-Rohdaten erhalten, liefern normale Bildbetrachter nicht direkt die richtige Farbe. Wenn der Treiber keine geraden Frames empfangen kann, überprüft er zunächst die Takt- und Verbindungskonfiguration.

## Schalten Sie die automatische Belichtung wieder ein

Nehmen Sie statische Bilder mit fester Beleuchtung auf, bestätigen Sie Helligkeit, Farbe und Umkehrrichtung und stellen Sie dann wieder eine Verbindung zur Belichtungssteuerung im Originalprojekt her. Die Auflistung von Sensorerkennung, stabiler Bildausgabe und Bildqualität als drei Meilensteine ​​kann die Bereiche identifizieren, die nach dem Austausch des BSP erneut getestet werden müssen.

## Medientopologie vor der Erfassung aufzeichnen

~~~sh
v4l2-ctl --list-devices
media-ctl -p
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Raspberry Pi-Kamerasoftware und Anschlussanweisungen](https://www.raspberrypi.com/documentation/accessories/camera-software.html)
- [Eine reproduzierbare Kamerapipeline mit V4L2 und GStreamer aufbauen](https://blog.armsom.org/de/articles/005-v4l2-gstreamer-camera-pipeline/)

## Verwandte Fragen

- [Ein CSI-Kameramodul für Orange Pi und ArmSoM spezifizieren](/de/articles/orange-pi-csi-sensor-purchase-list/)
- [Zeigen zwei Orange-Pi-Kamerabilder denselben Moment? Synchronität messen](/de/articles/orange-pi-two-camera-time-pairing/)
