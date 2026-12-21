---
title: 'Unlesbare serielle Ausgabe auf Radxa: Baudrate, Pegel und Konsole prüfen'
description: Wenn Sie fortlaufende Zeichen sehen, bedeutet dies, dass der Host einige Signale empfangen hat, aber nicht nachweisen kann, dass der UART korrekt angeschlossen ist.
excerpt: Wenn Sie fortlaufende Zeichen sehen, bedeutet dies, dass der Host einige Signale empfangen hat, aber nicht nachweisen kann, dass der UART korrekt angeschlossen ist. Bevor Sie den ROCK 5B- oder ArmSoM-Debug-Port verwenden, überprüfen Sie die Pins, Logikpegel und die empfohlene Baudrate anhand der entsprechenden Versionsdokumentation. Gängige Standardeinstellungen für serielle Ports sind möglicherweise nicht auf die aktuelle Platine und Startphase anwendbar.
translation_key: radxa-debug-uart-garbled-text
slug: radxa-debug-uart-garbled-text
lang: de
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Bevor Sie den ROCK 5B- oder ArmSoM-Debug-Port verwenden, überprüfen Sie die Pins, Logikpegel und die empfohlene Baudrate anhand der entsprechenden Versionsdokumentation. Gängige Standardeinstellungen für serielle Ports sind möglicherweise nicht auf die aktuelle Platine und Startphase anwendbar.

## Mindestverbindung herstellen

Verwenden Sie einen USB-zu-TTL-Adapter mit geeigneten Logikpegeln, um das Erdungskabel und den Empfangspfad zu verbinden. Beobachten Sie zunächst den Ausgang der Platine und überprüfen Sie die Richtungen von TX und RX gemäß der Dokumentation. Wenn das Board-Ende unabhängig mit Strom versorgt wird, sollten die Netzteil-Pins des Adapters nicht nach Belieben parallel geschaltet werden. Herkömmliche RS-232-Pegel können nicht direkt an den TTL-Debug-Port angeschlossen werden.

## Vergleichen Sie die Phase, in der verstümmelte Zeichen auftreten

Starten Sie die Aufnahme beim Einschalten. Wenn der frühe Start lesbar ist, die Linux-Phase jedoch verstümmelt oder still ist, überprüfen Sie die Konfiguration der Kernel-Konsole bzw. die aktuellen Terminalparameter. Wenn der gesamte Vorgang verstümmelt ist, ändern Sie eine kurze Zeile und vergleichen Sie sie mit einem bekannten verfügbaren Adapter, um zu bestätigen, dass der Adapter die Zielgeschwindigkeit unterstützt.

## Erstellen Sie zuverlässige Wartungsaufzeichnungen

Speichern Sie die lesbare Identifikation, die Klemmenparameter, die Verdrahtungsfotos und die Platinenrevisionsnummer, die zum ersten Mal angezeigt werden. Tritt später ein echter Startfehler auf, kann das Wartungspersonal zunächst die Kommunikationsverbindung reproduzieren und dann das Softwareproblem ermitteln.

## Shunt-Tabelle des Phänomens der seriellen Schnittstelle

| Beobachten | Nächste Prüfung |
| --- | --- |
| Im gesamten Prozess gibt es keine Zeichen | Pin-Richtung, Erdung, Pegel und Stromversorgung |
| Kontinuierlich verstümmelte Zeichen nach dem Einschalten | Port, Pegel und Rate |
| Früh lesbar, später still | Kernel-Konsole und Übernahmephase |
| Kann das Protokoll anzeigen, aber nicht senden. | Host-TX- und Board-End-RX-Schleife |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Hardware-Schnittstelle der Radxa ROCK 5B-Serie](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Beschreibung der Radxa ROCK 5B-Serie](https://docs.radxa.com/en/rock5/rock5b/getting-started/introduction)

## Verwandte Fragen

- [Rockchip bleibt beim Bootlogo stehen: die betroffene Startphase im seriellen Log finden](/de/articles/rockchip-bootchain-stage-evidence/)
- [Radxa ROCK 5B startet nicht von SD: Maskrom und Loader unterscheiden](/de/articles/radxa-maskrom-loader-enumeration/)
