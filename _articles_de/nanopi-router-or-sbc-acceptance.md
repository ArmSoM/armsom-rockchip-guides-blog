---
title: NanoPi-Gateway oder ArmSoM-Einplatinenrechner für die Messdatenerfassung?
description: Die Fabrik benötigt einen „kleinen Computer mit Netzwerk“, der möglicherweise zwei Netzwerksegmente weiterleitet oder Feldinstrumente verbindet, Daten zwischenspeichert und hochlädt.
excerpt: Die Fabrik benötigt einen „kleinen Computer mit Netzwerk“, der möglicherweise zwei Netzwerksegmente weiterleitet oder Feldinstrumente verbindet, Daten zwischenspeichert und hochlädt. Ersteres konzentriert sich auf die Anzahl der Verbindungen und die Weiterleitung, während letzteres auch physische Busse, Verkabelung, sicheres Herunterfahren und Wiederherstellen überprüft. Schreiben Sie zunächst die Lieferaufgaben in nachweisbare Aktionen um.
translation_key: nanopi-router-or-sbc-acceptance
slug: nanopi-router-or-sbc-acceptance
lang: de
date: '2026-12-03'
author: ArmSoM
category: industrial
products:
- Forge1
tags:
- FriendlyELEC
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

Ersteres konzentriert sich auf die Anzahl der Verbindungen und die Weiterleitung, während letzteres auch physische Busse, Verkabelung, sicheres Herunterfahren und Wiederherstellen überprüft. Schreiben Sie zunächst die Lieferaufgaben in nachweisbare Aktionen um.

## Verwenden Sie echte Daten, um die Auswahl zu durchlaufen

Gehen Sie davon aus, dass das Messgerät über RS-485 abgefragt werden muss. Listen Sie die Transceiver, Anschlüsse, Verdrahtungsabstände und Softwareprotokolle auf und prüfen Sie dann, ob die Kandidatenplatine direkt die erforderlichen Schnittstellen bereitstellt oder einen externen Adapter erfordert. NanoPi, das sich gut für die Netzwerkweiterleitung eignet, und Forge1, das für die Vor-Ort-Steuerung geeignet ist, können mit derselben Aufgabenliste verglichen werden.

## Passbedingungen für drei Fehler festlegen

Wenn Sie das Messgerät trennen, versuchen Sie es erneut und melden Sie die Adresse mit einer begrenzten Rate. Setzen Sie das lokale Caching fort, wenn die Netzwerkverbindung getrennt ist. Wenn Sie mit der Übertragung fortfahren, führen Sie die Übertragung in der richtigen Reihenfolge durch und vermeiden Sie Doppelarbeit. Legen Sie realistisch akzeptable Zeit- und Datenverlustgrenzen für die drei Szenarien fest und testen Sie sie einzeln, anstatt nur eine normale Datendemonstration durchzuführen.

## Lassen Sie den Käufer die Kosten der gesamten Maschine sehen

Listen Sie Platinen, Netzteile, Chassis, Anschlüsse, Erweiterungsmodule, Montage- und Wartungsstunden auf. Wenn für das Projekt eine Isolierung oder eine bestimmte Umweltbewertung erforderlich ist, ermitteln Sie, welcher Teil und welche Beweise dies erfüllen. Treffen Sie abschließend eine Modellauswahl basierend auf den durchgeführten Aufgaben und Kosten, und der Modellname hat eine bestimmte Bedeutung.

## Umsetzung eines Beschaffungsproblems als Beweismittel

| Beschaffungsprobleme | Annahmeunterlagen |
| --- | --- |
| Reicht der Port aus? | Vollständiger Schaltplan für Upstream, Management und Instrumentierung |
| Gehen Datensätze verloren, wenn Sie offline gehen? | Abgleich der Dauer des Verbindungsabbaus und der Sequenznummer nach der Nachsendung |
| Kann es vor Ort repariert werden? | Dauer und Liste der Wiederherstellung des Standby-Computers |
| Ob es für den Schrankeinbau geeignet ist | Verkabelung, elektrische Anforderungen und thermische Testaufzeichnungen |

## Board-Dokumentation und Quellen

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-forge1) · [Forge1 · Produktseite](https://www.armsom.org/product-page/forge1)
- [FriendlyELEC NanoPi R6S Handbuch](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [ArmSoM Forge1, Raspberry Pi und Jetson Nano: Zuerst industrielle Schnittstellen bewerten](https://blog.armsom.org/de/articles/020-forge1-industrial-boundary/)

## Verwandte Fragen

- [NanoPi R6S oder ArmSoM Sige7 als Gateway: Wann lohnt ein dritter Ethernet-Port?](/de/articles/friendlyelec-r6s-sige7-network-roles/)
- [Doppelte Messwerte auf einem Orange-Pi-Seriell-Dashboard nach Netzausfall vermeiden](/de/articles/orange-pi-serial-dashboard-offline-cache/)
