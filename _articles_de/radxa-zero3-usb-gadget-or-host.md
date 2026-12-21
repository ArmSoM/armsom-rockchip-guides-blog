---
title: 'Radxa ZERO 3 bekommt Strom, aber keine USB-Daten: Host- und Geräterolle prüfen'
description: Wenn kein neues Gerät auf dem Computer erscheint, besteht kein Grund, zunächst zu vermuten, dass die Platine beschädigt ist.
excerpt: Wenn kein neues Gerät auf dem Computer erscheint, besteht kein Grund, zunächst zu vermuten, dass die Platine beschädigt ist. Der USB-Peripheriemodus erfordert eine Kombination aus dem richtigen Board-Port, dem richtigen Datenkabel, der richtigen Controller-Rolle und der konfigurierten Gerätefunktionalität. Die unterschiedlichen Schnittstellennutzungen von ZERO 3 sollten anhand des spezifischen Platinendiagramms überprüft werden.
translation_key: radxa-zero3-usb-gadget-or-host
slug: radxa-zero3-usb-gadget-or-host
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

Der USB-Peripheriemodus erfordert eine Kombination aus dem richtigen Board-Port, dem richtigen Datenkabel, der richtigen Controller-Rolle und der konfigurierten Gerätefunktionalität. Die unterschiedlichen Schnittstellennutzungen von ZERO 3 sollten anhand des spezifischen Platinendiagramms überprüft werden.

## Beginnen Sie mit der physischen Verbindung

Verwenden Sie bekannte Datenübertragungskabel und Computeranschlüsse, um den angegebenen Gerätemodus oder die OTG-Schnittstelle auf der Platine zu identifizieren. Das Aufleuchten der Stromanzeige zeigt lediglich an, dass der Strom anliegt. Wenn es an einen festen Host-Port angeschlossen ist und beide Enden als Hosts verwendet werden, zählt der Computer natürlich kein USB-Peripheriegerät auf.

## Bestätigen Sie, was das System exportiert

Überprüfen Sie, ob die erforderliche Gadget-Funktion auf dem aktuellen System aktiviert ist, z. B. ein serieller Anschluss oder ein Netzwerkgerät. Allein durch das Laden des Geräte-Controller-Treibers werden nicht zwangsläufig automatisch Funktionen generiert, die vom Computer erkannt werden können. Überprüfen Sie das Testbild anhand der Dokumentation auf Platinenebene und bestätigen Sie den tatsächlichen Typ mithilfe der Geräteliste des Computers.

## Klären Sie die Akzeptanzergebnisse beider Seiten

Wenn das Ziel ein USB-Netzwerk ist, überprüfen Sie die Netzwerkschnittstellen und Adressen an beiden Enden und senden Sie dann eine Serviceanfrage. Das Hören der Plug-in-Eingabeaufforderung des Computers bedeutet nicht, dass der Datendienst abgeschlossen ist. Geben Sie auf dem Lieferschein Leitungsmodell, Hafenfoto, Platinenmodus und Hostsystem an.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Hardware-Schnittstelle der Radxa ZERO 3-Serie](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Linux-Kernel-USB-Dokumentation](https://docs.kernel.org/driver-api/usb/index.html)

## Verwandte Fragen

- [USB-Geräte vom Orange Pi 5B am Sige7S gemeinsam testen](/de/articles/orange-pi-5b-to-sige7s-usb-layout/)
- [Kein Bild am Radxa-USB-C-Monitor: Video, Strom und Touch einzeln prüfen](/de/articles/radxa-usbc-monitor-no-signal/)
