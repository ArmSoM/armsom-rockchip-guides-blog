---
title: Ein NAS mit zwei Laufwerken auf Raspberry Pi 5 oder ArmSoM Sige7 planen
description: Um die Systemfestplatte, die Datenfestplatte und das kabelgebundene Netzwerk gleichzeitig anzuschließen, sollte die Kaufliste Adapterplatinen, Netzkabel und Befestigungsmaterial enthalten.
excerpt: Um die Systemfestplatte, die Datenfestplatte und das kabelgebundene Netzwerk gleichzeitig anzuschließen, sollte die Kaufliste Adapterplatinen, Netzkabel und Befestigungsmaterial enthalten. Der PCIe-Erweiterungspfad des Raspberry Pi 5 unterscheidet sich von der M.2-Schnittstelle auf dem Sige7-Board, und auch der Gehäuseraum, die Verkabelung und die Wartungsanforderungen für die beiden Konfigurationen ändern sich.
translation_key: pi5-sige7-nas-wiring
slug: pi5-sige7-nas-wiring
lang: de
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Der PCIe-Erweiterungspfad des Raspberry Pi 5 unterscheidet sich von der M.2-Schnittstelle auf dem Sige7-Board, und auch der Gehäuseraum, die Verkabelung und die Wartungsanforderungen für die beiden Konfigurationen ändern sich.

## Führen Sie eine Bestandsaufnahme auf drei Wegen durch

Zeichnen Sie die Pfade vom Bootmedium zur CPU, von der Datenplatte zum Host und vom Netzwerkport zum Switch. Kreisen Sie die USB-Brücke, die PCIe-Adapterplatine und den gemeinsam genutzten Uplink-Port im Diagramm ein. Wenn zwei Festplatten über denselben USB-Hub laufen, ist es notwendig, den Test mit zwei gleichzeitig arbeitenden Festplatten nachzuholen, auch wenn jede den Einzelfestplattentest ausführen kann.

## Ein Bandbreitenkonto, das leicht ignoriert wird

Am Beispiel des Gigabit-Netzwerks ergibt 1 Gbit/s geteilt durch 8 125 MB/s. Auch die eigentliche Dateiübertragung verursacht einen Protokoll-Overhead. Wenn Sie nur einen Gigabit-Client haben, denken Sie über Netzwerk- und Small-File-Zugriff nach, bevor Sie entscheiden, ob Sie mehr für eine schnellere Festplatte bezahlen möchten. Ein weiteres Experiment ist die Dual-Client- oder lokale Disk-to-Disk-Replikation.

## Lassen Sie Platz für den Festplattenwechsel

Bestimmen Sie, ob das Festplatten-Rack einzeln zerlegt werden kann, ob das ursprüngliche Datenvolumen nach einem Stromausfall identifiziert werden kann und wie die Konfiguration nach einer Beschädigung der Systemfestplatte wiederhergestellt werden kann. Das Sige7-Gehäuse von ArmSoMNAS eignet sich zur Beobachtung des gesamten Maschinenlayouts, und der endgültige Durchsatz muss mithilfe der eigenen Festplatten, Netzteile und Netzwerke gemessen werden.

## Doppelfestplatten-NAS werden beim Kauf separat berechnet.

| Teile | Raspberry Pi 5-Lösung | ArmSoM Sige7-Lösung |
| --- | --- | --- |
| System und Startup | Boot-Medien definieren und Kosten einbeziehen | Bestätigen Sie das vom ausgewählten Image unterstützte Startmedium |
| Das erste NVMe | Inklusive PCIe-Adapterplatine und Kabel | Überprüfen Sie die Festplattenlänge und die Befestigungen des integrierten M.2 |
| Die zweite Festplatte | Brückenbox und Stromversorgung prüfen | Überprüfen Sie die tatsächlich verfügbaren Ports und die Stromversorgung |
| Fahrgestell | Überprüfen Sie die Nettohöhe von HAT und Festplatte | Überprüfen Sie den Abstand zwischen der Rückseite der Scheibe und der Bodenplatte |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Raspberry Pi 5 Produktspezifikationen](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [Anwenderprojekt ArmSoMNAS: ein modularer mobiler NAS mit Sige7](https://blog.armsom.org/de/articles/armsomnas-sige7-portable-nas/)

## Verwandte Fragen

- [NanoPi R6C oder R6S als kompaktes NAS: Speicheranschluss und Netzwerkports abwägen](/de/articles/friendlyelec-r6c-r6s-storage-trade/)
- [Orange-Pi-NAS öffnet Fotos langsam: Was vor dem Wechsel auf Sige7 zu messen ist](/de/articles/orange-pi-smb-fast-big-slow-small/)
