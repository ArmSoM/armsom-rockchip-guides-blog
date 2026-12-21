---
title: Warum ein leistungsstarkes USB-C-Netzteil für den Orange Pi trotzdem nicht ausreichen kann
description: Die nominale maximale Wattzahl des Ladegeräts entspricht nicht der Spannung und dem Strom, die der Bordanschluss erhalten kann.
excerpt: Die nominale maximale Wattzahl des Ladegeräts entspricht nicht der Spannung und dem Strom, die der Bordanschluss erhalten kann. Bei der Konfiguration einer industriellen Terminal-Stromversorgung für Orange Pi oder Sige7 müssen Sie die Eingangsanforderungen des genauen Modells, die Kabelfähigkeiten und ob eine Stromaushandlung erfolgt, bestätigen und dann die Startlast der Peripheriegeräte berücksichtigen.
translation_key: orange-pi-type-c-power-budget
slug: orange-pi-type-c-power-budget
lang: de
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Bei der Konfiguration einer industriellen Terminal-Stromversorgung für Orange Pi oder Sige7 müssen Sie die Eingangsanforderungen des genauen Modells, die Kabelfähigkeiten und ob eine Stromaushandlung erfolgt, bestätigen und dann die Startlast der Peripheriegeräte berücksichtigen.

## Überprüfen Sie den Spannungspegel

Lesen Sie zunächst das entsprechende Versionshandbuch und das Typenschild des Netzteils der Platine, um zu prüfen, ob das Netzteil ausreichend Strom im von der Platine geforderten Spannungsbereich liefert. Netzteile mit der Bezeichnung 65 W liefern ihre höchste Leistung tendenziell im höheren Spannungsbereich. Legen Sie ohne konstruktive Begründung keine höheren Spannungen an feste Eingänge an.

## Drähte werden auch als Versuchsbedingungen verwendet

Dasselbe Netzteil ist mit kurzen Drähten bzw. Endverdrahtungen ausgestattet, und die Stromversorgungsleistung des Platinenendes wird aufgezeichnet, wenn Anzeige, Speicher und Wireless gleichzeitig arbeiten. Verwenden Sie für die Messung ein Instrument oder einen Testpunkt des Herstellers, der die Schnittstellenanforderungen erfüllt, und vermeiden Sie es, dichte Anschlüsse mit Strom zu prüfen. Nur die Leerlaufleistung des Netzteils zu messen, hat eine begrenzte Aussagekraft.

## Tragen Sie die Abnahme in die Materialliste ein

Notieren Sie das Stromversorgungsmodell, das Ausgangsgetriebe, die Leitungslänge und die Peripheriekonfiguration der Kombination. Wenn das Ladegerät vor Ort ausgetauscht werden darf, sollten auch die Mindesteingangsanforderungen und die vorgesehenen Kabel im Installationsblatt enthalten sein, um das Risiko versehentlicher Neustarts derselben Hardware in verschiedenen Geschäften zu verringern.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Offizielle Konfiguration auf Platinenebene des Orange Pi 5 Plus](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [USB-Typ-C-Schnittstelle des Linux-Kernels](https://docs.kernel.org/driver-api/usb/typec.html)

## Verwandte Fragen

- [Raspberry Pi 5 startet mit USB-Laufwerk neu: Netzteil oder Gehäuse?](/de/articles/pi5-usb-ssd-power-transients/)
- [Radxa ROCK 5B über Ethernet versorgen: Switch, PoE-Modul und Last abstimmen](/de/articles/radxa-rock5b-poe-supply-chain/)
