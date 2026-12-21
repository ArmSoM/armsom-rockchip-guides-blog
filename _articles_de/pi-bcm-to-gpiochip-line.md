---
title: GPIO-Nummern von Raspberry Pi BCM den richtigen ArmSoM-Pins zuordnen
description: „Taste verbunden mit GPIO17“ bezieht sich möglicherweise auf die BCM-Nummer im Raspberry Pi-Projekt, kann aber im Schaltplan als Pin 17 des Pin-Headers gesehen werden.
excerpt: „Taste verbunden mit GPIO17“ bezieht sich möglicherweise auf die BCM-Nummer im Raspberry Pi-Projekt, kann aber im Schaltplan als Pin 17 des Pin-Headers gesehen werden. Beim Transplantieren über mehrere Platinen schreiben Sie zunächst die ursprüngliche Verkabelung als physische Pins und Signalnamen ein und überprüfen Sie dann den Controller und den Reihenversatz der neuen Platine. Andernfalls kann die Software, selbst wenn sie ausgeführt werden kann, auf einer anderen Leitung ausgeführt werden.
translation_key: pi-bcm-to-gpiochip-line
slug: pi-bcm-to-gpiochip-line
lang: de
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Beim Transplantieren über mehrere Platinen schreiben Sie zunächst die ursprüngliche Verkabelung als physische Pins und Signalnamen ein und überprüfen Sie dann den Controller und den Reihenversatz der neuen Platine. Andernfalls kann die Software, selbst wenn sie ausgeführt werden kann, auf einer anderen Leitung ausgeführt werden.

## Verwenden Sie das Eingangssignal, um die erste Überprüfung durchzuführen

Wählen Sie einen gemeinsamen Eingangspin aus, dessen Verfügbarkeit im Dokument bestätigt wird, und überprüfen Sie die Logikspannung, das Erdungskabel sowie Pull-Up und Pull-Down. Verwenden Sie zunächst gpioinfo, um die Controller-Beschriftung, die Belegungs- und Reiheninformationen anzuzeigen, und lesen Sie dann den Tastenstatus entsprechend der auf dem System installierten libgpiod-Version. Verwenden Sie niemals explorative Ausgaben, um Pins zu finden.

## Verwenden Sie zwei Messwerte, um den effektiven Pegel zu ermitteln

Zeichnen Sie die Pegel auf, wenn die Taste losgelassen bzw. gedrückt wird. Unter der Annahme, dass „Losgelassen“ den Wert 1 und „Gedrückt“ den Wert 0 hat, sollte „Aktiv niedrig“ in der Anwendungskonfiguration markiert werden. Wenn beide Zeiten 1 sind, überprüfen Sie zunächst die Schaltung, das Pin-Multiplexing und den Widerstand und passen Sie dann den Flankentrigger des Programms an.

## Erlauben Sie dem Wartungspersonal, sich zu reproduzieren

Platzieren Sie die Steckerausrichtung, die physischen Pins, die Beschriftungen des GPIO-Controllers, die Zeilenversätze und die gültigen Ebenen in der Verdrahtungstabelle. Bestätigen Sie nach dem Upgrade des Kernels erneut die Aufzählungsreihenfolge gemäß dem Etikett, um zu vermeiden, dass die gpiochip-Seriennummer in das Programm geschrieben wird.

## Überprüfen Sie die Version des GPIO-Tools und die Pinbelegung

~~~sh
gpiodetect
gpioinfo --version
gpioinfo --help
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Raspberry Pi-Hardware und GPIO-Dokumentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [Device-Tree-Overlays für GPIO, I2C und SPI auf RK3576 und RK3588](https://blog.armsom.org/de/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [Offizielle GPIO-Dokumentquelldatei des Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/gpio-on-raspberry-pi.adoc)

## Verwandte Fragen

- [Passt ein 40-Pin-HAT für den Raspberry Pi auf ArmSoM? Vier Maße prüfen](/de/articles/pi-hat-standoff-pin-clearance/)
- [Warum SPI und UART am 40-Pin-Header von Radxa kollidieren können](/de/articles/radxa-header-pinmux-spi-uart-conflict/)
