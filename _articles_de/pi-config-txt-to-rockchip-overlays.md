---
title: Overlays aus der config.txt des Raspberry Pi auf Rockchip Linux übertragen
description: Im Originalprojekt kann durch Hinzufügen einer Zeile zu config.txt die serielle Schnittstelle verwendet werden.
excerpt: Im Originalprojekt kann durch Hinzufügen einer Zeile zu config.txt die serielle Schnittstelle verwendet werden. Nach dem Wechsel zu Rockchip ist die Hardware-Absicht, die in dieser Konfigurationslinie zum Ausdruck kommt, die lohnenswerteste Einsparung. Bestimmen Sie zunächst, an welche Pingruppe das Peripheriegerät angeschlossen ist, welche Controller- und elektrischen Parameter erforderlich sind, und überprüfen Sie dann den Eintrag im Zielbild-Ladegerätebaum.
translation_key: pi-config-txt-to-rockchip-overlays
slug: pi-config-txt-to-rockchip-overlays
lang: de
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Nach dem Wechsel zu Rockchip ist die Hardware-Absicht, die in dieser Konfigurationslinie zum Ausdruck kommt, die lohnenswerteste Einsparung. Bestimmen Sie zunächst, an welche Pingruppe das Peripheriegerät angeschlossen ist, welche Controller- und elektrischen Parameter erforderlich sind, und überprüfen Sie dann den Eintrag im Zielbild-Ladegerätebaum.

## Nehmen Sie die Konfiguration einer seriellen Schnittstelle auseinander, um sie zu sehen

Notieren Sie sich die auf der Raspberry Pi-Seite verwendeten physischen Pins, die Baudrate und ob RTS/CTS erforderlich ist. Überprüfen Sie die Sige5-Pin-Tabelle, um den Ziel-UART zu finden, und prüfen Sie, ob die gleichen Pins von der Debug-Konsole oder anderen Peripheriegeräten belegt sind. Die Overlay-Namen des Raspberry Pi sind nur innerhalb der entsprechenden Firmware- und Basisgerätebäume von Bedeutung.

## Überprüfen Sie die Laufergebnisse

Speichern Sie die Startkonfiguration vor der Änderung und überprüfen Sie nach dem Neustart die vom Kernel erkannte serielle Schnittstelle und das Startprotokoll. Nachdem der Geräteknoten angezeigt wurde, verwenden Sie einen USB-Seriell-Port-Adapter mit Pegelanpassung, um einen kurzen bekannten Text zu senden, um sowohl die Sende- als auch die Empfangsrichtung zu überprüfen. Die Protokollausgabe allein beweist nicht, dass beide Richtungen normal sind.

## Unterschiede zur Konfiguration auf Platinenebene begrenzen

Die Anwendung liest den Gerätenamen des seriellen Ports aus der Konfigurationsdatei, sodass die beiden Karten das Parsen von Nachrichten und die Geschäftslogik gemeinsam nutzen können. Im Auslieferungszustand ist eine entsprechende Tabelle mit Ports, Pins und Overlays enthalten. Sie müssen diese Ebene nur überprüfen, nachdem Sie das Bild geändert haben.

## Überprüfen Sie nach dem Neustart den Platinentyp des Gerätebaums

~~~sh
tr -d '\0' < /proc/device-tree/model
printf '\n'
cat /proc/cmdline
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Raspberry Pi Hardware- und Systemkonfiguration](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [Device-Tree-Overlays für GPIO, I2C und SPI auf RK3576 und RK3588](https://blog.armsom.org/de/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [config.txt-Referenz für Raspberry Pi](https://www.raspberrypi.com/documentation/computers/config_txt.html)

## Verwandte Fragen

- [Hardware-Einstellungen aus Radxa rsetup auf ArmSoM nachbilden](/de/articles/radxa-rsetup-overlay-equivalent/)
- [Warum SPI und UART am 40-Pin-Header von Radxa kollidieren können](/de/articles/radxa-header-pinmux-spi-uart-conflict/)
