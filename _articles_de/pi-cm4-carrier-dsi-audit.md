---
title: DSI-Display am Raspberry-Pi-CM4-Träger mit ArmSoM CM5 weiterverwenden
description: Ein industrieller Touchscreen lässt sich oft schwerer ersetzen als das Rechenmodul.
excerpt: Ein industrieller Touchscreen lässt sich oft schwerer ersetzen als das Rechenmodul. Wenn CM4-Trägerplatine, Display und Flachbandkabel bereits vorhanden sind, verfolgen Sie den verwendeten DSI-Anschluss im Schaltplan. Ordnen Sie seine Signale dem Steckverbinder des ArmSoM CM5 zu. Fehlende Verbindungen fallen so vor dem Kauf eines Musters auf.
translation_key: pi-cm4-carrier-dsi-audit
slug: pi-cm4-carrier-dsi-audit
lang: de
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- CM5
tags:
- Raspberry Pi
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Wenn CM4-Trägerplatine, Display und Flachbandkabel bereits vorhanden sind, verfolgen Sie den verwendeten DSI-Anschluss im Schaltplan. Ordnen Sie seine Signale dem Steckverbinder des ArmSoM CM5 zu. Fehlende Verbindungen fallen so vor dem Kauf eines Musters auf.

## Überprüfen Sie den Stecker auf dem Bildschirm

Kopieren Sie die genaue Materialnummer, Kanalnummer, Stromversorgung, Reset und Hintergrundbeleuchtungssteuerung des Bildschirms in eine Tabelle. Tragen Sie nacheinander den Netzwerknamen, die Anschluss-Pin-Nummer und die Funktion auf der Modulseite in das schematische Diagramm der Trägerplatine ein. Auch wenn das Kabel eingesteckt werden kann, müssen Sie dennoch den vom Touch verwendeten I²C-Bus und Interrupt-Pin überprüfen.

## Teilen Sie die Beleuchtung in drei Abnahmepunkte auf

Prüfen Sie, ob der Paneltreiber auf dem Zielsystem gebunden ist. Kontrollieren Sie Ausrichtung, Farben und Bildränder mit einfarbigen Testbildern und kalibrieren Sie die Touchkoordinaten. Leuchtet die Hintergrundbeleuchtung ohne Bild, prüfen Sie Panelinitialisierung und Display-Anbindung. Eine Reaktion auf Berührung bestätigt nur den Touch-Signalweg.

## Was Sie vor dem Kauf zurücklassen sollten

Notieren Sie die überprüfte Revisionsnummer der Trägerplatine, die Nummer des Bildschirmmaterials, die Verdrahtungsrichtung und die Spiegelversion. Auch wenn das Drittanbieter-Trägerboard nominell für CM4 geeignet ist, muss dies entsprechend dieser Kombination bestätigt werden. Wenn Sie das nächste Mal den Bildschirmlieferanten wechseln, können Sie nur die geänderten Links erneut überprüfen.

## Vier Zeilen mit Datensätzen zur Überprüfung der Trägerplatine

| Signal | Elemente zur seitlichen Überprüfung der Trägerplatine | Installationsabnahme |
| --- | --- | --- |
| DSI-Takt und -Daten | Controller und Anzahl der Kanäle | Stabile Anzeige von Farbbalken |
| Bedienfeld einschalten und zurücksetzen | Spannung und effektiver Pegel | Normale Initialisierung nach Kaltstart |
| Hintergrundbeleuchtung | Aktivierungs- und Dimmmodi | Helligkeit einstellbar und flimmerfrei |
| Berühren | I²C und Interrupt-Pin | Die vier Eckkoordinaten sind korrekt |

## Board-Dokumentation und Quellen

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-cm5) · [CM5 · Produktseite](https://www.armsom.org/cm5)
- [Dokumentation des Raspberry Pi-Rechnermoduls und der Trägerplatine](https://www.raspberrypi.com/documentation/computers/compute-module.html)
- [ArmSoM CM5 als Raspberry-Pi-CM4/CM5-Alternative: Auswahl und Migration](https://blog.armsom.org/de/articles/cm5-raspberry-pi-cm4-cm5-alternative/)
- [Offizielle Beschreibung der CM-Anzeigeschnittstelle des Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/compute-module/cmio-display.adoc)

## Verwandte Fragen

- [Touchterminal mit Raspberry Pi: DSI oder HDMI mit USB-Touch?](/de/articles/pi-dsi-hdmi-field-panel-choice/)
- [Wie herum gehört das Radxa-DSI-Kabel? Die Kontakte an beiden Enden prüfen](/de/articles/radxa-display-fpc-cable-orientation/)
