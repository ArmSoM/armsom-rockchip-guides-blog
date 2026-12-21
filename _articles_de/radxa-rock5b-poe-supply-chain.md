---
title: 'Radxa ROCK 5B über Ethernet versorgen: Switch, PoE-Modul und Last abstimmen'
description: Eine Ethernet-Schnittstelle zu haben bedeutet nicht, dass nur das Einstecken eines Netzwerkkabels die gesamte Platine mit Strom versorgen kann.
excerpt: Eine Ethernet-Schnittstelle zu haben bedeutet nicht, dass nur das Einstecken eines Netzwerkkabels die gesamte Platine mit Strom versorgen kann. Bei der Auswahl offiziell unterstützter PoE-Zubehörteile müssen Sie die Platinennummer, das mit Strom versorgte Modul, die Switch-Stromversorgungsfähigkeit und den Installationsort des Zubehörs überprüfen. Beim Wechsel zu einer ArmSoM-Lösung müssen Sie außerdem unabhängig prüfen, ob ein externer Splitter oder ein anderes Design mit Stromversorgung erforderlich ist.
translation_key: radxa-rock5b-poe-supply-chain
slug: radxa-rock5b-poe-supply-chain
lang: de
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Bei der Auswahl offiziell unterstützter PoE-Zubehörteile müssen Sie die Platinennummer, das mit Strom versorgte Modul, die Switch-Stromversorgungsfähigkeit und den Installationsort des Zubehörs überprüfen. Beim Wechsel zu einer ArmSoM-Lösung müssen Sie außerdem unabhängig prüfen, ob ein externer Splitter oder ein anderes Design mit Stromversorgung erforderlich ist.

## Bestätigen Sie zunächst, woher der Strom kommt

Markieren Sie im Anschlussplan die Stromversorgungsseite, das Netzwerkkabel, die Stromempfangsseite und den Bordstromeingang. Überprüfen Sie die an beiden Enden verwendeten Standards, Spannungsausgänge, Leistungsbudgets und Steckerdefinitionen. Ohne Bestätigung aus der Platinendokumentation kann das Schaltnetzteil nicht direkt an normale Stiftleisten angeschlossen werden.

## Auswahl basierend auf Spitzenwert und nicht auf Desktop-Leerlauf

Überlagern Sie SSD-Start, USB-Peripheriegeräte, Lüfter und Prozessorlast mit den Testbedingungen und überprüfen Sie es mit dem letzten Netzwerkkabel und dem letzten Schalter. Beim gleichzeitigen Start mehrerer Terminals muss das gesamte Stromversorgungsbudget des gesamten Switches überprüft werden. Ein Spielraum für einen einzelnen Port bedeutet nicht, dass Spielraum für die vollständige Konfiguration vorhanden ist.

## Bestätigen Sie die Wartungsmethoden

Testen Sie, ob das Gerät nach dem Neustart des Switches und der Wiederherstellung des Ports von selbst startet und ob es den lokalen Cache lesen und sich erneut mit dem Netzwerk verbinden kann. Notieren Sie die Teilenummern der Netzteile und verifizierten Schalterkonfigurationen, damit das Personal vor Ort Teile selbstständig austauschen kann.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Hardware-Schnittstelle der Radxa ROCK 5B-Serie](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Anleitung zum Netzteil Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/getting-started/power-supply)

## Verwandte Fragen

- [Warum ein leistungsstarkes USB-C-Netzteil für den Orange Pi trotzdem nicht ausreichen kann](/de/articles/orange-pi-type-c-power-budget/)
- [USV-Überbrückungszeit für das saubere Herunterfahren eines NanoPi-Servers bemessen](/de/articles/nanopi-ups-safe-shutdown-budget/)
