---
title: Passt ein 40-Pin-HAT für den Raspberry Pi auf ArmSoM? Vier Maße prüfen
description: Wenn Sie bereits über ein Relais, Audio oder einen HAT mit kleinem Bildschirm verfügen und es auf einen neuen Einplatinencomputer übertragen möchten, müssen Sie zunächst die mechanischen und elektrischen Probleme trennen.
excerpt: Wenn Sie bereits über ein Relais, Audio oder einen HAT mit kleinem Bildschirm verfügen und es auf einen neuen Einplatinencomputer übertragen möchten, müssen Sie zunächst die mechanischen und elektrischen Probleme trennen. Der 40-polige Stecker sieht ähnlich aus, was bedeutet, dass es sich lohnt, ihn zu überprüfen. Durch den Vergleich der Zeichnungen des Raspberry Pi und der Zielplatine kann die eigentliche Überprüfung mit einer maßstabsgetreu gedruckten Draufsicht beginnen.
translation_key: pi-hat-standoff-pin-clearance
slug: pi-hat-standoff-pin-clearance
lang: de
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Der 40-polige Stecker sieht ähnlich aus, was bedeutet, dass es sich lohnt, ihn zu überprüfen. Durch den Vergleich der Zeichnungen des Raspberry Pi und der Zielplatine kann die eigentliche Überprüfung mit einer maßstabsgetreu gedruckten Draufsicht beginnen.

## Messen Sie den Platz nach der Installation

Markieren Sie den ersten Stift der Stiftleiste, das Befestigungsloch, das höchste USB- oder Netzwerkanschlussgehäuse und die Position der Lötstellen auf der Unterseite der Erweiterungsplatine. Messen Sie den Abstand nach der Installation der Isoliersäule. Wenn sich zwischen den Platinen eine Metallabschirmung oder ein Heizkörper befindet, achten Sie darauf, ob die Schweißenden beim Anziehen gedrückt werden.

## Verwenden Sie den Signalnamen, um den Pin zu überprüfen

Elementprüfung 5 V, 3,3 V, Masse, I²C, SPI und Interrupts. Bei HATs mit unabhängigen Netzteilen muss bei gleichzeitigem Anschluss von zwei Netzteilen eine besondere Bestätigung des Designs erfolgen. Überprüfen Sie dann, ob das durch das ursprüngliche Raspberry Pi-Overlay aktivierte Gerät über einen Treiber im Zielbild verfügt.

## Schreiben Sie eine Schlussfolgerung, die gekauft werden kann

Notieren Sie „kann direkt installiert werden“, „erweitern Sie den Pin-Header oder übertragen Sie ihn“, „müssen Sie die Platine ändern“ und geben Sie die entsprechenden Gründe an. Nachdem die Maschine qualifiziert ist, können Einschalt- und Geschäftstests durchgeführt werden, was Zeit und Zeit sparen kann, die für die Übertragung von Software für ein HAT aufgewendet werden muss, das ursprünglich nicht installiert werden konnte.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Raspberry Pi-Hardware und GPIO-Dokumentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [Device-Tree-Overlays für GPIO, I2C und SPI auf RK3576 und RK3588](https://blog.armsom.org/de/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [Offizielle GPIO-Dokumentquelldatei des Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/gpio-on-raspberry-pi.adoc)

## Verwandte Fragen

- [Wie herum gehört das Radxa-DSI-Kabel? Die Kontakte an beiden Enden prüfen](/de/articles/radxa-display-fpc-cable-orientation/)
- [Warum ein passender Orange-Pi-Kühlkörper im Gehäuse an die SSD stoßen kann](/de/articles/orange-pi-heatsink-case-clearance/)
