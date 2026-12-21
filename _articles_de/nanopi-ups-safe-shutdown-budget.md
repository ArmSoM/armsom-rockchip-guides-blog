---
title: USV-Überbrückungszeit für das saubere Herunterfahren eines NanoPi-Servers bemessen
description: Bei der Ausstattung eines NanoPi- oder ArmSoM-NAS mit einer USV besteht das Ziel nicht nur darin, die Stromanzeige während eines Stromausfalls eingeschaltet zu lassen.
excerpt: Bei der Ausstattung eines NanoPi- oder ArmSoM-NAS mit einer USV besteht das Ziel nicht nur darin, die Stromanzeige während eines Stromausfalls eingeschaltet zu lassen. Lassen Sie das System einen Stromausfall erkennen, neue Schreibvorgänge beenden, die Datenbank- und Dateisystemüberprüfung abschließen und herunterfahren, bevor der Akku leer ist. Außerdem kommt es zu Umwandlungsverlusten und Alterung zwischen dem Typenschild der Batterie und der realen Maschinenlast.
translation_key: nanopi-ups-safe-shutdown-budget
slug: nanopi-ups-safe-shutdown-budget
lang: de
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Lassen Sie das System einen Stromausfall erkennen, neue Schreibvorgänge beenden, die Datenbank- und Dateisystemüberprüfung abschließen und herunterfahren, bevor der Akku leer ist. Außerdem kommt es zu Umwandlungsverlusten und Alterung zwischen dem Typenschild der Batterie und der realen Maschinenlast.

## Bestimmen Sie das Budget anhand der Veranstaltungszeitleiste

Messen Sie den Zeitaufwand für die Erkennung eines Stromausfalls, das Warten auf eine Bestätigung, den Benachrichtigungsdienst, die Festplattenbereinigung bzw. das Herunterfahren. Gehen Sie davon aus, dass es 45 Sekunden dauert, das Geschäft zu schließen, und weitere 30 Sekunden, um das System herunterzufahren. Diese 75 Sekunden sind nur der Ausgangspunkt, und es müssen noch Erkennung und Spielraum hinzugefügt werden. Gemessene Batterielebensdauer bei maximaler erwarteter Belastung.

## Überprüfen Sie, ob das Steuersignal verfügbar ist

Bestätigen Sie die Verbindungsmethode zwischen USV und Bord- und Systemdiensten. Kompatible Geräte können beispielsweise Network UPS Tools verwenden. Das bloße Erkennen der Batterieleistung bedeutet nicht, dass das System ein Ereignis wegen niedrigem Batteriestand empfangen hat. Verwenden Sie die Backup-Testfestplatte und die Testfälle, um die Abschaltlogik zu überprüfen.

## Wichtig ist auch der zweite Start nach Spannungswiederkehr

Stellen Sie nach einem vollständigen Herunterfahren die Netzstromversorgung wieder her und beobachten Sie, ob das Gerät automatisch wie erwartet startet und ob das Speichervolumen, das Netzwerk und die gemeinsamen Dienste wiederhergestellt werden. Notieren Sie das Batteriemodell und das Testdatum und führen Sie den Test erneut durch, wenn die Batterie altert, um zu vermeiden, dass die Abschaltspanne aus dem neuen Produktzeitraum verbraucht wird.

## Vier Momente der UPS-Annahme

| Zeit | Verifizierungsbeweis |
| --- | --- |
| Netzstrom unterbrochen | Überwachungsdienst empfängt Ereignis |
| Beginnen Sie mit der Fertigstellung | Das Unternehmen erhält keine neuen Schreibvorgänge mehr |
| Beginnen Sie mit dem Herunterfahren | Die Anwendung hat die Datenübermittlung abgeschlossen |
| Netzstrom wiederhergestellt | System und gemeinsame Dienste wie vorgesehen wiederhergestellt |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Network UPS Tools-Benutzerhandbuch](https://networkupstools.org/docs/user-manual.chunked/index.html)
- [Anwenderprojekt ArmSoMNAS: ein modularer mobiler NAS mit Sige7](https://blog.armsom.org/de/articles/armsomnas-sige7-portable-nas/)

## Verwandte Fragen

- [Ein FriendlyWrt-Gateway auf Ersatzhardware wiederherstellen: Was ins Backup gehört](/de/articles/nanopi-friendlywrt-restore-cold-spare/)
- [Warum ein NanoPi-NAS bei fehlendem USB-Laufwerk das Systemlaufwerk füllen kann](/de/articles/nanopi-usb-nas-missing-mount/)
