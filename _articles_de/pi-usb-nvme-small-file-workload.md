---
title: Beschleunigt NVMe den Build vieler kleiner Dateien auf dem Raspberry Pi?
description: Es gibt keine sequentielle Lesebandbreite, die beantworten kann, wie viel schneller eine inkrementelle Kompilierung sein wird.
excerpt: Es gibt keine sequentielle Lesebandbreite, die beantworten kann, wie viel schneller eine inkrementelle Kompilierung sein wird. Projektverzeichnisse enthalten häufig eine große Anzahl kurzer Dateien, Metadatenoperationen und Verknüpfungsstufen. Priorisieren Sie beim Vergleich des Raspberry Pi 5-Erweiterungsspeichers mit der NVMe-Konfiguration von Sige7 die Aufgaben, auf die das Testteam tatsächlich täglich wartet.
translation_key: pi-usb-nvme-small-file-workload
slug: pi-usb-nvme-small-file-workload
lang: de
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Projektverzeichnisse enthalten häufig eine große Anzahl kurzer Dateien, Metadatenoperationen und Verknüpfungsstufen. Priorisieren Sie beim Vergleich des Raspberry Pi 5-Erweiterungsspeichers mit der NVMe-Konfiguration von Sige7 die Aufgaben, auf die das Testteam tatsächlich täglich wartet.

## Bereiten Sie ein wiederholbares Arbeitsverzeichnis vor

Korrigieren Sie den gleichen Quellcode, die gleiche Toolkette und die gleiche Parallelität und platzieren Sie die Quelldateien und Build-Produkte auf bestimmten Datenträgern. Legen Sie die Zeit für den ersten vollständigen Build und den inkrementellen Build getrennt fest, nachdem Sie eine Datei geändert haben, und zeichnen Sie dabei den verfügbaren Speicher auf. Beim Vergleich zwischen verschiedenen Boards fließen auch CPU-Unterschiede in die Gesamtpunktzahl ein.

## Zwischen Cache und Medien unterscheiden

Der zweite Build in Folge wird vom Seiten-Cache und dem Build-Cache beeinflusst. Verwenden Sie einen separaten Satz Kaltstart-Beispiele, um die erste Aufgabe nach dem Start darzustellen, und einen Satz Hot-Beispiele, um tägliche Änderungen darzustellen. Wenn es beim zweiten Mal nur wenige Sekunden dauert, prüfen Sie, ob tatsächlich derselbe Dateistapel neu kompiliert wurde.

## Wandeln Sie das Ergebnis in Entwicklungszeit um

Beispielsweise werden jeden Tag nur ein vollständiger Build und vierzig inkrementelle Builds durchgeführt, und die kumulative Wartezeit für die beiden Elemente sollte entsprechend ihrer jeweiligen Häufigkeit berechnet werden. Die Protokollierung der Temperaturen zusammen mit fehlgeschlagenen Wiederholungsversuchen kann Aufschluss darüber geben, ob teurerer Speicher das spezifische Problem eines Entwicklers löst.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Raspberry Pi 5 Produktspezifikationen](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [Anwenderprojekt ArmSoMNAS: ein modularer mobiler NAS mit Sige7](https://blog.armsom.org/de/articles/armsomnas-sige7-portable-nas/)

## Verwandte Fragen

- [Orange-Pi-NAS öffnet Fotos langsam: Was vor dem Wechsel auf Sige7 zu messen ist](/de/articles/orange-pi-smb-fast-big-slow-small/)
- [Langsame Datenbank auf Radxa ROCK 5: SSD-Drosselung von SoC-Drosselung unterscheiden](/de/articles/radxa-rock5-nvme-thermal-placement/)
