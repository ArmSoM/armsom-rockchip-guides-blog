---
title: 'Falsches Datum nach dem Offline-Kaltstart auf Radxa: RTC und NTP einzeln prüfen'
description: Die Uhrzeit stimmt nach einigen Sekunden, nachdem das Gerät mit dem Internet verbunden wurde, nach einem Kaltstart ohne Netzwerk jedoch wieder auf das alte Datum.
excerpt: Die Uhrzeit stimmt nach einigen Sekunden, nachdem das Gerät mit dem Internet verbunden wurde, nach einem Kaltstart ohne Netzwerk jedoch wieder auf das alte Datum. Das Problem kann im Ausschaltzeitpunkt oder in der Zeitanzeige beim Start liegen. Bei der Betrachtung industrieller Ziele der ROCK-Serie oder ArmSoM sollten Hardware-Taktung, System-Taktung und Netzwerk-Taktung separat bewertet werden.
translation_key: radxa-rtc-offline-cold-start
slug: radxa-rtc-offline-cold-start
lang: de
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Forge1
tags:
- Radxa
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

Das Problem kann im Ausschaltzeitpunkt oder in der Zeitanzeige beim Start liegen. Bei der Betrachtung industrieller Ziele der ROCK-Serie oder ArmSoM sollten Hardware-Taktung, System-Taktung und Netzwerk-Taktung separat bewertet werden.

## Machen Sie vier Beobachtungen

Systemzeit und verfügbares RTC aufzeichnen, wenn eine Verbindung zum Internet besteht. Führen Sie ein ordnungsgemäßes Herunterfahren durch und trennen Sie die externe Stromversorgung. Für einen bekannten Zeitraum halten. Schalten Sie das Internet aus und wieder ein und lesen Sie die Uhrzeit ab, bevor Sie eine Verbindung zum Internet herstellen. Wenn die Hardware-Uhr läuft, aber die Systemzeit falsch ist, besteht der Schlüssel darin, sie beim Booten zu synchronisieren. Auch die Hardware-Uhr ist stehen geblieben. Überprüfen Sie das Netzteildesign noch einmal.

## Überprüfen Sie die Zeitzone und das Batteriedesign

Eine feste Differenz von acht Stunden und ein vollständiger Zeitrücklauf sind zwei Phänomene. Überprüfen Sie die Systemzeitzone, ob die RTC UTC oder Ortszeit verwendet, sowie den Batterietyp, die Spannung und die Polarität, die von der integrierten Batterieschnittstelle zugelassen werden. Für Schnittstellen, die über Ladeschaltungen verfügen können, muss das vom Hersteller vorgegebene Zubehör verwendet werden.

## Setzen Sie Indikatoren mit geschäftlichen Konsequenzen

Der Temperaturrekorder kümmert sich um die Sortierung der Daten nach dem Trennen der Verbindung, und der TLS-Client kümmert sich auch um die Uhr zur Zertifikatsüberprüfung. Die Akzeptanzbedingung kann wie folgt geschrieben werden: „Nach einem mehrstündigen Stromausfall liegt der Fehler des ersten Datensatzes vor der Vernetzung unter dem Projektlimit“ und gibt die Quelle des Limits an.

## Status auf einem Gerät mit systemd lesen und RTC bereitstellen

~~~sh
timedatectl status
ls /sys/class/rtc/
cat /sys/class/rtc/rtc0/name
~~~

## Board-Dokumentation und Quellen

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-forge1) · [Forge1 · Produktseite](https://www.armsom.org/product-page/forge1)
- [Hardware-Schnittstelle der Radxa ROCK 5B-Serie](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [systemd Zeiteinstellungs- und Synchronisierungstool](https://www.freedesktop.org/software/systemd/man/latest/timedatectl.html)

## Verwandte Fragen

- [ArmSoM ohne Bildschirm nach dem Wechsel vom Raspberry Pi im Netzwerk finden](/de/articles/pi-headless-first-boot-address/)
- [USV-Überbrückungszeit für das saubere Herunterfahren eines NanoPi-Servers bemessen](/de/articles/nanopi-ups-safe-shutdown-budget/)
