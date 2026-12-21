---
title: ArmSoM ohne Bildschirm nach dem Wechsel vom Raspberry Pi im Netzwerk finden
description: Bei Geräten ohne Bildschirm bleibt die Meldung „Es ist eingeschaltet, aber ich weiß nicht, ob es mit dem Internet verbunden ist“ am wahrscheinlichsten hängen.
excerpt: 'Bei Geräten ohne Bildschirm bleibt die Meldung „Es ist eingeschaltet, aber ich weiß nicht, ob es mit dem Internet verbunden ist“ am wahrscheinlichsten hängen. Durch die Aufteilung der ersten Bereitstellung in vier Aufgaben: Abschluss des Startvorgangs, Adresserfassung, Dienstüberwachung und Identitätsbestätigung kann eine wiederholte Neuinstallation des Systems vor Ort vermieden werden. Standardbenutzer und SSH-Aktivierungsmethoden für verschiedene Images sollten gemäß den Versionshinweisen gehandhabt werden.'
translation_key: pi-headless-first-boot-address
slug: pi-headless-first-boot-address
lang: de
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Durch die Aufteilung der ersten Bereitstellung in vier Aufgaben: Abschluss des Startvorgangs, Adresserfassung, Dienstüberwachung und Identitätsbestätigung kann eine wiederholte Neuinstallation des Systems vor Ort vermieden werden. Standardbenutzer und SSH-Aktivierungsmethoden für verschiedene Images sollten gemäß den Versionshinweisen gehandhabt werden.

## Führen Sie den ersten Start im steuerbaren Netzwerk durch

Schließen Sie nur eine neue Karte an das Testnetzwerk an und notieren Sie die Adresse und MAC, die im DHCP-Lease des Routers erscheinen. Wenn keine Lease vorhanden ist, verwenden Sie zunächst die serielle Schnittstelle, um den Startvorgang zu beobachten und die Verbindung zum Netzwerkport zu überprüfen. Die Verfügbarkeit des mDNS-Namens hängt auch davon ab, ob das Gerät und der Client die zugehörigen Dienste unterstützen.

## Bestätigen Sie das gekoppelte Gerät mit dem Host-Fingerabdruck

Lesen Sie den Fingerabdruck des öffentlichen Schlüssels des Hosts zum ersten Mal über die serielle Schnittstelle oder das lokale Terminal und vergleichen Sie ihn dann mit der SSH-Eingabeaufforderung. Wenn Batch-Geräte dasselbe Image verwenden, stellen Sie sicher, dass das System unabhängige Hostschlüssel pro Gerät generiert. Andernfalls ist es nach einem Austausch der Platine vor Ort schwierig, die beiden Geräte in den Fernwartungsprotokollen zu unterscheiden.

## Geben Sie dem Installationsprogramm einen Wiederherstellungspfad

Auf dem Lieferschein ist angegeben, wie Sie den Mietvertrag einsehen können, welche Verbindungsmethode über die serielle Schnittstelle besteht und wie das Konto zum ersten Mal konfiguriert wird. Fahren Sie den Switch herunter, ersetzen Sie den Switch-Port und versuchen Sie es erneut, sodass der Installateur die gleiche Abnahme unabhängig und ohne Monitor durchführen kann.

## Lesen Sie den vorhandenen Fingerabdruck des öffentlichen Schlüssels des SSH-Hosts im lokalen Terminal

~~~sh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige5) · [Sige5 · Produktseite](https://www.armsom.org/sige5)
- [Raspberry Pi Remote Access-Dokumentation](https://www.raspberrypi.com/documentation/computers/remote-access.html)
- [ArmSoM × Armbian: vom passenden Image zum ersten Linux-Projekt](https://blog.armsom.org/de/articles/armsom-armbian-getting-started/)
- [Offizielle SSH-Konfigurationsanweisungen für Raspberry Pi](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/remote-access/ssh.adoc)

## Verwandte Fragen

- [Ein Raspberry-Pi-Projekt auf mehrere ArmSoM-Boards klonen und Gerätekennungen getrennt halten](/de/articles/pi-golden-image-device-identity/)
- [FriendlyWrt-Konfiguration vom NanoPi auf ein neues Gateway übertragen](/de/articles/friendlywrt-cross-device-config-migration/)
