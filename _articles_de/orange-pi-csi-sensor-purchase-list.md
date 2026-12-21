---
title: Ein CSI-Kameramodul für Orange Pi und ArmSoM spezifizieren
description: Ein Lieferant, der sagt „MIPI wird unterstützt“, reicht nicht aus, um eine Bestellung zu eröffnen.
excerpt: Ein Lieferant, der sagt „MIPI wird unterstützt“, reicht nicht aus, um eine Bestellung zu eröffnen. Die Verfügbarkeit von Kameramodulen umfasst Sensoren, Objektive, Kabel, Platinenschnittstellen und Treiber. Wenn Sie möchten, dass ein Modul Orange Pi und ArmSoM abdeckt, müssen Sie unabhängige Kombinationen für jede Plattform auflisten und beobachtbare Ergebnisse für den Versand von Mustern festlegen.
translation_key: orange-pi-csi-sensor-purchase-list
slug: orange-pi-csi-sensor-purchase-list
lang: de
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Die Verfügbarkeit von Kameramodulen umfasst Sensoren, Objektive, Kabel, Platinenschnittstellen und Treiber. Wenn Sie möchten, dass ein Modul Orange Pi und ArmSoM abdeckt, müssen Sie unabhängige Kombinationen für jede Plattform auflisten und beobachtbare Ergebnisse für den Versand von Mustern festlegen.

## Lassen Sie vom Lieferanten eine prüfbare Materialnummer angeben

Fragen Sie nach Sensor- und Modulmaterialnummern, Anschlussdiagrammen, gleichen oder unterschiedlichen Seiten der Kabel, erforderlichen Takt- und Kanalkonfigurationen. Wenn für die Bildgebung Autofokus oder Infrarotumschaltung erforderlich ist, bestätigen Sie den entsprechenden Aktuator und Treiber. Zwei Module mit demselben Sensor können unterschiedliche Netzteile und Linsen verwenden.

## Teilen Sie „kann verwendet werden“ in bestimmte Aktionen auf

Es ist erforderlich, das Gerät in der ausgewählten Systemversion zu identifizieren, die angegebene Auflösung und Bildrate stabil auszugeben und ein Innenbild und ein Originalbild bei schlechten Lichtverhältnissen beizubehalten. Konzentrieren Sie sich beim Anwendungsfall zum Scannen von Dokumenten auf die Kantenschärfe. Achten Sie bei bewegten Zielen auf Belichtungszeit und Smear.

## Sperrkombination nach Prototypendurchlauf

Speichern Sie das Musteretikett, die Treiberversion, die Brennweite des Objektivs und das Kabelmodell. Verwenden Sie für die Stichprobenkontrolle vor der Chargenlieferung dasselbe Kalibrierungsdiagramm. Wenn der Lieferant das Objektiv oder den Board-End-Stecker ändert, sollten die entsprechenden Punkte erneut überprüft werden.

## Welche Felder sollten in der Musterbestellung enthalten sein?

| Projekt | Auszufüllender Inhalt |
| --- | --- |
| Optik | Modul- und Linsenmaterialnummern und Anforderungen an das Sichtfeld |
| Elektrisch | Pinbelegung und Kontaktrichtung an beiden Enden |
| Software | Board-Nummer, Bild und Treiber |
| Akzeptanz | Auflösung, Belichtungsumgebung und Beispielbilder |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [Eine reproduzierbare Kamerapipeline mit V4L2 und GStreamer aufbauen](https://blog.armsom.org/de/articles/005-v4l2-gstreamer-camera-pipeline/)

## Verwandte Fragen

- [Eine Raspberry-Pi-Kamera entlang der Sige7-Medienpipeline prüfen](/de/articles/pi-camera-to-rk-media-graph/)
- [Wie herum gehört das Radxa-DSI-Kabel? Die Kontakte an beiden Enden prüfen](/de/articles/radxa-display-fpc-cable-orientation/)
