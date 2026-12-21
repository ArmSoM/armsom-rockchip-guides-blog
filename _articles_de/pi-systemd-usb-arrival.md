---
title: Wenn das USB-Gerät erst nach dem Start des Erfassungsdienstes erscheint
description: Wenn der automatische Start beim Booten fehlschlägt und der Dienst manuell erfolgreich neu gestartet wird, lohnt es sich oft, zuerst die Geräteaufzählungszeit zu überprüfen.
excerpt: Wenn der automatische Start beim Booten fehlschlägt und der Dienst manuell erfolgreich neu gestartet wird, lohnt es sich oft, zuerst die Geräteaufzählungszeit zu überprüfen. Hinterlassen Sie auf jedem Raspberry Pi und Sige5 eine Startzeitleiste, um zu sehen, ob das System das entsprechende Gerät erstellt hat, wenn der Erfassungsdienst den seriellen Port oder die Kamera öffnet.
translation_key: pi-systemd-usb-arrival
slug: pi-systemd-usb-arrival
lang: de
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Hinterlassen Sie auf jedem Raspberry Pi und Sige5 eine Startzeitleiste, um zu sehen, ob das System das entsprechende Gerät erstellt hat, wenn der Erfassungsdienst den seriellen Port oder die Kamera öffnet.

## Verwenden Sie denselben Takt, um Ereignisse abzufolgen

journalctl -b -o short-monotonic anzeigen und Treiberidentifikation, Gerätedarstellung, Anwendungsinitialisierung und fehlgeschlagene Wiederholungsversuche zusammenstellen. Wenn der Dienst endet, bevor das Gerät hochfährt, wird durch das Hinzufügen einer permanenten festen Verzögerung der Fehler beim nächsten langsamen Start ausgeblendet.

## Stabile Geräteidentität binden

Der serielle USB-Anschluss kann zunächst prüfen, ob in /dev/serial/by-id eine stabile Markierung vorhanden ist. Überprüfen Sie beim Verbinden zweier identischer Geräte, ob die Kennung wirklich eindeutig ist. Verwenden Sie Gerätebereitschaftsereignisse oder Wiederöffnungslogik mit Backoff basierend auf den Anwendungsanforderungen, um zu vermeiden, dass ttyUSB0 als feste Geschäftsrolle behandelt wird.

## Einmal ein- und ausstecken und dann ausliefern

Ziehen Sie nach dem Start das Gerät aus der Steckdose und schließen Sie es wieder an, um zu überprüfen, ob das Erfassungsprogramm die Unterbrechung erkennen, es erneut öffnen und mit dem Schreiben von Daten fortfahren kann. Im Prüfprotokoll sollten außerdem die Unterbrechungsdauer und die Anzahl der verlorenen Proben angegeben werden. Diese beiden Punkte kommen den Nutzungsanforderungen des Sammelsystems näher als „Der Prozess ist immer aktiv“.

## Sehen Sie sich die Reihenfolge der Kernel und Dienste während dieses Startvorgangs an

~~~sh
journalctl -b -k -o short-monotonic
journalctl -b -u your-collector.service -o short-monotonic
~~~

Ersetzen Sie your-collector.service durch den tatsächlichen Dienstnamen.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [systemd-Einheitsabhängigkeit und Startsequenz](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [Raspberry Pi OS-Softwaredokumentation](https://www.raspberrypi.com/documentation/computers/os.html)

## Verwandte Fragen

- [Radxa: PCIe-Netzwerkkarte in lspci sichtbar, aber ohne Netzwerkschnittstelle](/de/articles/radxa-pcie-enumerates-no-interface/)
- [Warum ein NanoPi-NAS bei fehlendem USB-Laufwerk das Systemlaufwerk füllen kann](/de/articles/nanopi-usb-nas-missing-mount/)
