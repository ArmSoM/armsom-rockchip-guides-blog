---
title: Ein Raspberry-Pi-Projekt auf mehrere ArmSoM-Boards klonen und Gerätekennungen getrennt halten
description: Beim Kopieren von einem Prototyp auf zehn Endgeräte kommt es zu dem verstecktesten Fehler, dass zwar alle zehn Endgeräte gestartet werden können, diese aber in der Geräteliste bzw. im Fernwartungssystem als das gleiche Endgerät angezeigt werden.
excerpt: Beim Kopieren von einem Prototyp auf zehn Endgeräte kommt es zu dem verstecktesten Fehler, dass zwar alle zehn Endgeräte gestartet werden können, diese aber in der Geräteliste bzw. im Fernwartungssystem als das gleiche Endgerät angezeigt werden. Wenn Sie ein Bereitstellungsimage für einen Raspberry Pi oder ArmSoM erstellen, unterscheiden Sie zunächst zwischen den vom Betriebssystem gemeinsam genutzten Konfigurationen und der eindeutigen Identität jedes Geräts.
translation_key: pi-golden-image-device-identity
slug: pi-golden-image-device-identity
lang: de
date: '2026-12-03'
author: ArmSoM
category: production
products:
- CM5
tags:
- Raspberry Pi
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Wenn Sie ein Bereitstellungsimage für einen Raspberry Pi oder ArmSoM erstellen, unterscheiden Sie zunächst zwischen den vom Betriebssystem gemeinsam genutzten Konfigurationen und der eindeutigen Identität jedes Geräts.

## Listen Sie drei unabhängige Bezeichner auf

System machine-id, SSH-Hostschlüssel und Geschäftsgerätenummer haben jeweils ihre eigenen Zwecke. Ein funktionierendes Modell könnte sie erzeugt haben. Verarbeiten Sie die erste Startsemantik von machine-id gemäß dem Release-Image-Produktionsprozess und bestätigen Sie, dass SSH-Schlüssel und Geschäftsanmeldeinformationen über unabhängige Generierungs- oder Ausstellungsschritte verfügen.

## Verwenden Sie zwei Master-Festplatten für die physische Inspektion

Schreiben Sie dasselbe Bild, starten Sie es gleichzeitig im isolierten Testnetzwerk und lesen Sie die Systemidentifikation, den Fingerabdruck des öffentlichen Schlüssels des Hosts bzw. die Ergebnisse der Unternehmensregistrierung. Auf dem Server sollten zwei unterscheidbare Datensätze erscheinen. Nach dem Neustart eines davon sollte es seine Identität behalten und nicht zum dritten werden.

## Legen Sie während der Wartung im Voraus Regeln fest

Wenn die Systemfestplatte, nur die Trägerplatine oder die gesamte Maschine ausgetauscht wird, kann die Asset-Nummer unterschiedlich behandelt werden. Indem Sie festlegen, welche Identitäten neu erstellt und welche aus einer kontrollierten Konfiguration wiederhergestellt werden, können Sie vermeiden, dass Aftermarket-Ersatzteile doppelte Registrierungen auslösen oder versehentlich ältere Geräte übernehmen.

## Board-Dokumentation und Quellen

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-cm5) · [CM5 · Produktseite](https://www.armsom.org/cm5)
- [machine-id von systemd und Spiegelinitialisierung](https://www.freedesktop.org/software/systemd/man/latest/machine-id.html)
- [Raspberry Pi Remote Access-Dokumentation](https://www.raspberrypi.com/documentation/computers/remote-access.html)
- [Offizielle SSH-Konfigurationsanweisungen für Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/remote-access/ssh.adoc)

## Verwandte Fragen

- [Systemabbilder für Radxa und ArmSoM nach Quelle, Prüfsumme und Board-Revision verwalten](/de/articles/radxa-download-image-provenance/)
- [Ein FriendlyWrt-Gateway auf Ersatzhardware wiederherstellen: Was ins Backup gehört](/de/articles/nanopi-friendlywrt-restore-cold-spare/)
