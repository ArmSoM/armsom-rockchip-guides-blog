---
title: Hardware-Einstellungen aus Radxa rsetup auf ArmSoM nachbilden
description: rsetup stellt den Konfigurationseintrag für Radxa OS bereit.
excerpt: rsetup stellt den Konfigurationseintrag für Radxa OS bereit. Ein Übergabeblatt mit der Aufschrift „Überprüfen Sie den dritten Punkt“ ist nach einem System- oder Platinenwechsel schwierig zu verwenden. Die durch die Optionen tatsächlich aktivierten Controller, Pins, Geräte und Treiber sollten aufgezeichnet und den von der Zielplatine unterstützten Konfigurationsmethoden zugeordnet werden.
translation_key: radxa-rsetup-overlay-equivalent
slug: radxa-rsetup-overlay-equivalent
lang: de
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Ein Übergabeblatt mit der Aufschrift „Überprüfen Sie den dritten Punkt“ ist nach einem System- oder Platinenwechsel schwierig zu verwenden. Die durch die Optionen tatsächlich aktivierten Controller, Pins, Geräte und Treiber sollten aufgezeichnet und den von der Zielplatine unterstützten Konfigurationsmethoden zugeordnet werden.

## Speichern Sie zunächst den Status vor und nach der Änderung

Beachten Sie die Betriebssystemversion, den Board-Typ, die aktivierten Overlays und die Geräte, die nach dem Neustart angezeigt werden. Am Beispiel der SPI-Peripherie werden Bus, Chipauswahl, Stromversorgung, Logikpegel und Interrupts aufgezeichnet. Trennen Sie die eigentlichen Funktionen von der Menükopie, damit der Konfigurationszweck auch nach der Aktualisierung des Menüs noch verstanden werden kann.

## Reproduzieren Sie eine Geschäftsaktion auf der Zieltafel

Fragen Sie die entsprechende Pin-Multiplex- und Spiegelstartkonfiguration von Sige5 ab und aktivieren Sie nur die erforderlichen Geräte. Überprüfen Sie zunächst die Treiberbindung und das Vorhandensein des Geräteknotens und testen Sie dann eine explizite Funktion des ursprünglichen Peripheriegeräts, z. B. das Lesen eines schreibgeschützten Modellregisters. Die Möglichkeit, den Knoten zu sehen, bedeutet nicht, dass das Peripheriegerät reagiert hat.

## Überprüfen Sie, ob es nach einem Stromausfall noch wirksam ist

Fahren Sie normal herunter, starten Sie nach einem Stromausfall und überprüfen Sie die Ausrüstung und den Geschäftsbetrieb erneut. Aktuelle Konfiguration speichern und Methode rückgängig machen. Auf diese Weise müssen Sie in Zukunft nur noch die tatsächlichen Funktionen erneut testen und es ist nicht erforderlich, dass alle Plattformen das gleiche Konfigurationsmenü bereitstellen.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [rsetup Handbuch für Radxa OS](https://docs.radxa.com/en/rock5/rock5b/radxa-os/rsetup)
- [Device-Tree-Overlays für GPIO, I2C und SPI auf RK3576 und RK3588](https://blog.armsom.org/de/articles/004-device-tree-overlays-gpio-i2c-spi/)

## Verwandte Fragen

- [Overlays aus der config.txt des Raspberry Pi auf Rockchip Linux übertragen](/de/articles/pi-config-txt-to-rockchip-overlays/)
- [Warum SPI und UART am 40-Pin-Header von Radxa kollidieren können](/de/articles/radxa-header-pinmux-spi-uart-conflict/)
