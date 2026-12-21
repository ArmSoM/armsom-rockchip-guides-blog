---
title: WLAN-Unterbrechungen beim Roaming eines mobilen Radxa-ZERO-3W-Datenloggers messen
description: Die Verwendung des gleichen Netzwerknamens für zwei Access Points stellt nicht sicher, dass das mobile Gerät sinnlos zwischen den beiden Räumen wechselt.
excerpt: Die Verwendung des gleichen Netzwerknamens für zwei Access Points stellt nicht sicher, dass das mobile Gerät sinnlos zwischen den beiden Räumen wechselt. Bei ZERO 3W- oder ArmSoM-Kollektoren, die mit drahtlosen Modulen ausgestattet sind, ist die Anwendungsschicht besorgt darüber, wie lange keine Daten verfügbar sind und ob sie nach der Wiederherstellung erneut hochgeladen werden.
translation_key: radxa-zero3w-wifi-roam-loss-window
slug: radxa-zero3w-wifi-roam-loss-window
lang: de
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Bei ZERO 3W- oder ArmSoM-Kollektoren, die mit drahtlosen Modulen ausgestattet sind, ist die Anwendungsschicht besorgt darüber, wie lange keine Daten verfügbar sind und ob sie nach der Wiederherstellung erneut hochgeladen werden.

## Stellen Sie zunächst fest, wo die Umschaltung erfolgt

Bewegen Sie sich entlang einer festen Route und zeichnen Sie die Zugangspunktidentifikation, Signaländerung, Erfassungsadresse und Anwendungswiederverbindungszeit der Client-Verbindung auf. Wenn die drahtlose Verbindung wiederhergestellt wurde und der Dienst noch lange wartet, überprüfen Sie weiterhin Anwendungs-Backoff, DNS und Sitzungswiederherstellung, anstatt die Leistung des Access Points sofort zu erhöhen.

## Entwerfen Sie vergleichbare Proben

Gehen Sie mit der gleichen Terminalhaltung, Gehgeschwindigkeit, Zugangspunktkonfiguration und Datenfrequenz mehrmals in jede Richtung. Vergleichen Sie längste Ausfälle, typische Ausfälle und Datenlücken. Die bloße Betrachtung der Ping-Erfolgsrate ermittelt den kurzfristigen konzentrierten Paketverlust und kann keine tatsächliche Dienstunterbrechung darstellen.

## Ändern Sie das Ergebnis in die Cache-Größe

Wenn beispielsweise 10 Datensätze pro Sekunde gesammelt werden, muss eine 15-sekündige Unterbrechung abgedeckt werden und mindestens 150 Datensätze müssen reserviert werden, zuzüglich eines Wiederholungs- und Wiederholungsspielraums. Dies ist ein Kapazitätsbeispiel. Die endgültige Konfiguration sollte auf der Grundlage der längsten Stromunterbrechung und des vor Ort gemessenen Toleranzbereichs ermittelt werden.

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Hardware-Schnittstelle der Radxa ZERO 3-Serie](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Dokumentation zur Linux Wireless iw-Nutzung](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## Verwandte Fragen

- [WLAN-Abbrüche beim Orange Pi 5B im Metallgehäuse: Antennenposition testen](/de/articles/orange-pi-5b-wifi-cabinet-antenna/)
- [Radxa ZERO 3E oder 3W für einen Datenlogger: Kabel oder WLAN?](/de/articles/radxa-zero-3e-3w-field-network/)
