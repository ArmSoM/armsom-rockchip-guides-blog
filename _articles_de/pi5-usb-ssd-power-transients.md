---
title: 'Raspberry Pi 5 startet mit USB-Laufwerk neu: Netzteil oder Gehäuse?'
description: Ein Gerät, das ohne Last stabil läuft, kann abstürzen, wenn die mechanische Festplatte startet oder die SSD kontinuierlich zu schreiben beginnt.
excerpt: Ein Gerät, das ohne Last stabil läuft, kann abstürzen, wenn die mechanische Festplatte startet oder die SSD kontinuierlich zu schreiben beginnt. Die Stromversorgungsanforderungen von Raspberry Pi 5 und Sige7 müssen jeweils in den Handbüchern überprüft werden, und beim Debuggen können dieselben Steuerungsexperimente verwendet werden. Unterscheiden Sie zunächst zwischen Maschinenneustart, USB-Bus-Reset und Dateisystemfehler.
translation_key: pi5-usb-ssd-power-transients
slug: pi5-usb-ssd-power-transients
lang: de
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Die Stromversorgungsanforderungen von Raspberry Pi 5 und Sige7 müssen jeweils in den Handbüchern überprüft werden, und beim Debuggen können dieselben Steuerungsexperimente verwendet werden. Unterscheiden Sie zunächst zwischen Maschinenneustart, USB-Bus-Reset und Dateisystemfehler.

## Tragen Sie die Ausfallzeit in die gleiche Zeile ein

Notieren Sie die Einschaltzeit, die Erscheinungszeit der Festplatte und die Zeit der ersten Schreibrunde und verwenden Sie journalctl -k -b, um eine Trennung oder Neuaufzählung zu finden. Wenn das System wirklich neu gestartet wird, überprüfen Sie das vorherige Startprotokoll, um zu bestätigen, ob das Protokoll dauerhaft vorhanden ist. Allein durch das Verschwinden von Desktopsymbolen lässt sich nicht feststellen, welche Ebene unterbrochen ist.

## Ändern Sie jeweils nur eine Bedingung

Bewahren Sie die Originalfestplatte und die Brückenbox auf, tauschen Sie zuerst das Netzteil oder das kurze Kabel aus, das den Anforderungen der Platine entspricht, und verwenden Sie dann für Kreuztests eine normale Festplattenbox mit unabhängiger Stromversorgung. Testdateien werden in ein temporäres Verzeichnis mit Sicherung geschrieben. Wenn nur eine bestimmte Festplattenbox erneut angezeigt wird, überprüfen Sie den Bridge-Chip, das Kabel und die tatsächlich ausgehandelte Geschwindigkeit.

## Wie man besteht

Verwenden Sie die ursprüngliche Arbeitslast, um vom Kaltstart bis zur Heißstabilisierung zu laufen, und beobachten Sie kontinuierlich, ob beim Zurücksetzen und bei der Datenüberprüfung Unterschiede auftreten. Archivieren Sie das zugelassene Netzteil, die Kabellänge, das Festplattengehäusemodell und das Festplattenmodell, damit die Kombination beim nächsten Kauf reproduziert werden kann.

## Unterscheiden Sie zunächst drei Arten von Beweisen, wenn Sie die Festplatte fallen lassen

| Phänomen | Überprüfen Sie zuerst | Kontrollexperiment |
| --- | --- | --- |
| Maschinenstartzeit zurückgesetzt | Stromversorgung und Neustartprotokoll | Behalten Sie die Brückenbox und ersetzen Sie nur das Netzteil und die Kabel |
| Nur USB-Gerät neu auflisten | Bus- und Festplattenbox | Port- oder Stromversorgungsmodus ändern |
| Das Gerät ist immer online, kann jedoch nicht lesen und schreiben | Medien- und Dateisystem | Überprüfen Sie den Daten- und Festplattenzustand nach der Sicherung |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Raspberry Pi 5 Produktspezifikationen](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [Raspberry Pi-Hardware und GPIO-Dokumentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [Quelldatei des offiziellen Netzteildokuments für Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/power-supplies.adoc)

## Verwandte Fragen

- [Warum ein leistungsstarkes USB-C-Netzteil für den Orange Pi trotzdem nicht ausreichen kann](/de/articles/orange-pi-type-c-power-budget/)
- [Warum ein NanoPi-NAS bei fehlendem USB-Laufwerk das Systemlaufwerk füllen kann](/de/articles/nanopi-usb-nas-missing-mount/)
