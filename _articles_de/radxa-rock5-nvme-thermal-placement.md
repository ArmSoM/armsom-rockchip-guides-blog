---
title: 'Langsame Datenbank auf Radxa ROCK 5: SSD-Drosselung von SoC-Drosselung unterscheiden'
description: Die Datenbankantwort verlangsamt sich, nachdem sich das Gehäuse erwärmt hat.
excerpt: Die Datenbankantwort verlangsamt sich, nachdem sich das Gehäuse erwärmt hat. Die Wärmequelle kann das SoC oder die NVMe-SSD in der Nähe der Platine sein. Beim Speichertest von ROCK 5 oder Sige7 sollten Temperatur- und Durchsatzänderungen des Festplattencontrollers bzw. des SoC beobachtet werden. Der bloße Austausch des CPU-Kühlers löst das anhaltende Schreibproblem nicht unbedingt.
translation_key: radxa-rock5-nvme-thermal-placement
slug: radxa-rock5-nvme-thermal-placement
lang: de
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Die Wärmequelle kann das SoC oder die NVMe-SSD in der Nähe der Platine sein. Beim Speichertest von ROCK 5 oder Sige7 sollten Temperatur- und Durchsatzänderungen des Festplattencontrollers bzw. des SoC beobachtet werden. Der bloße Austausch des CPU-Kühlers löst das anhaltende Schreibproblem nicht unbedingt.

## Zählen auf der gleichen Zeitachse

Wenn die SSD und der Treiber dies unterstützen, verwenden Sie nvme smart-log, um die Temperatur und zugehörige Gesundheitsinformationen zu lesen und gleichzeitig die SoC-Temperatur, die CPU-Frequenz, die Speicherwartezeit und die Datenbankübermittlungszeit aufzuzeichnen. Sensortypen und Schwellenwerte variieren je nach Gerät und es ist nicht angebracht, die Temperaturwerte verschiedener Geräte direkt für die Rangfolge zu verwenden.

## Trennung von Cache-Erschöpfung und thermischen Effekten

Vergleichen Sie kurzes Schreiben, kontinuierliches Schreiben und erneuten Test nach dem Abkühlen anhand sauberer Testdaten. Auch die Erschöpfung des internen schnellen Caches der Festplatte kann zu einem schrittweisen Geschwindigkeitsabfall führen. Behalten Sie das gleiche Schreibvolumen und den gleichen verbleibenden Speicherplatz bei und vergleichen Sie nach dem Austausch des Luftkanals. Der Beweis wird klarer sein als die erste Kopie.

## Notieren Sie den Betrag, auf den der Benutzer tatsächlich gewartet hat

Unter Berücksichtigung des hohen Quantilzeitverbrauchs der Transaktionsübermittlung und der Reaktion während der Hintergrundbereinigung als Indikatoren werden auch das Festplattenmodell, die Firmware und der Installationsort aufgezeichnet. Da beide Temperaturen im Bericht aufgeführt sind, weiß das Wartungsteam, ob die Luftkanäle ausgetauscht oder die Speicherkonfiguration neu ausgewählt werden müssen.

## Verwenden Sie zwei Sätze von Zeitreihen, um Engpässe aufzuteilen

| Beobachtungskombination | Folgeprioritätsprüfung |
| --- | --- |
| SoC-Frequenz begrenzt und stabile Festplattentemperatur | CPU-seitige Belastung und Gesamtwärmeableitung der Maschine |
| Das Schreiben auf die Festplatte wird immer langsamer und die Festplattentemperatur steigt | Wärmeableitung und Temperaturregelung der Scheibe |
| Die Festplattentemperatur ist stabil, aber die Schreibgeschwindigkeit verlangsamt sich nach Erreichen eines bestimmten Schwellenwerts. | Verbleibender Cache- und Festplattenspeicherplatz |

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Offizielle FAQ zu Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/faq)
- [Linux NVMe-Befehlszeilentools und Dokumentation](https://github.com/linux-nvme/nvme-cli)

## Verwandte Fragen

- [Builds auf Rockchip werden langsamer: Temperatur, Speicher oder Datenträger?](/de/articles/rockchip-build-slowdown-thermal-io/)
- [Orange-Pi-NAS öffnet Fotos langsam: Was vor dem Wechsel auf Sige7 zu messen ist](/de/articles/orange-pi-smb-fast-big-slow-small/)
