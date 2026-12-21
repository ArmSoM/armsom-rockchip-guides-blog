---
title: Warum SPI und UART am 40-Pin-Header von Radxa kollidieren können
description: Pin-Multiplexing ermöglicht, dass dasselbe Pad mehrere Funktionen erfüllt.
excerpt: Pin-Multiplexing ermöglicht, dass dasselbe Pad mehrere Funktionen erfüllt. Die Auflistung von SPI, UART und PWM in der Dokumentation bedeutet nicht, dass jeder Funktionssatz gleichzeitig auf demselben Satz physischer Pins funktioniert. Wenn Sie den ROCK 5B-Pin-Header evaluieren oder die Trägerplatine durch ein ArmSoM ersetzen, nehmen Sie eine Ressourcenzuweisung für das gesamte Projekt vor.
translation_key: radxa-header-pinmux-spi-uart-conflict
slug: radxa-header-pinmux-spi-uart-conflict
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

Die Auflistung von SPI, UART und PWM in der Dokumentation bedeutet nicht, dass jeder Funktionssatz gleichzeitig auf demselben Satz physischer Pins funktioniert. Wenn Sie den ROCK 5B-Pin-Header evaluieren oder die Trägerplatine durch ein ArmSoM ersetzen, nehmen Sie eine Ressourcenzuweisung für das gesamte Projekt vor.

## Erstellen Sie eine Pin-Belegungstabelle

Geben Sie einen physischen Pin pro Zeile ein und listen Sie die aktuelle Nutzung, alternative Funktionen und tatsächlich angeschlossene Peripheriegeräte auf. Zusätzlich zu den Datenleitungen müssen auch serielle Ports für Chipauswahl, Hardware-Flusskontrolle, Reset, Interrupt und Debugging enthalten sein. Die Datenpins der beiden Peripheriegeräte sind unterschiedlich und können auch um denselben Chip-Select oder Interrupt konkurrieren.

## Verifizierung durch Kombination starten

Aktivieren Sie nur SPI, aktivieren Sie nur UART und aktivieren Sie sie dann gleichzeitig und speichern Sie das Startprotokoll. Wenn die Kombination fehlschlägt, überprüfen Sie die Treiberbindungen zwischen pinctrl und den beiden Bussen, um festzustellen, ob eine Konfigurationsüberschreibung, eine Pinbelegung oder elektrische Konflikte zwischen den Peripheriegeräten vorliegt. Führen Sie keine Tests mit zwei Ausgangsleitungen gleichzeitig durch.

## Mögliche Neuzuweisungen bewerten

Priorisieren Sie einen anderen Satz Pins, die im Handbuch klar erwähnt werden, und erwägen Sie zweitens, die Chipauswahl zu ändern oder einen unabhängigen Erweiterungscontroller zu verwenden. Jeder Plan erfordert eine Neuberechnung der Pins, Spannungen, Treiber und Gehäusesteckerpositionen, bevor entschieden wird, ob die Trägerplatine geändert werden soll.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [40-Pin-Steckerverifizierung für Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/getting-started/interface-usage/pin-40-test)
- [Device-Tree-Overlays für GPIO, I2C und SPI auf RK3576 und RK3588](https://blog.armsom.org/de/articles/004-device-tree-overlays-gpio-i2c-spi/)

## Verwandte Fragen

- [GPIO-Nummern von Raspberry Pi BCM den richtigen ArmSoM-Pins zuordnen](/de/articles/pi-bcm-to-gpiochip-line/)
- [Hardware-Einstellungen aus Radxa rsetup auf ArmSoM nachbilden](/de/articles/radxa-rsetup-overlay-equivalent/)
