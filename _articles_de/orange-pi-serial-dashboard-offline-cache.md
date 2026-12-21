---
title: Doppelte Messwerte auf einem Orange-Pi-Seriell-Dashboard nach Netzausfall vermeiden
description: Wenn ein Orange Pi-Kollektor zu ArmSoM Forge1 verschoben wird, ist es oft einfacher, das Protokoll der seriellen Schnittstelle beizubehalten.
excerpt: Wenn ein Orange Pi-Kollektor zu ArmSoM Forge1 verschoben wird, ist es oft einfacher, das Protokoll der seriellen Schnittstelle beizubehalten. Die schwierige Sache besteht darin, die historische Kurve wiederherzustellen, nachdem das Netzwerk getrennt wurde. Bestimmen Sie zunächst die eindeutige Kennung jedes Stichprobendatensatzes und entwerfen Sie dann die lokale Warteschlange und die serverseitige Bestätigung, um doppelte Punkte oder fehlende Segmente zu vermeiden.
translation_key: orange-pi-serial-dashboard-offline-cache
slug: orange-pi-serial-dashboard-offline-cache
lang: de
date: '2026-12-03'
author: ArmSoM
category: industrial
products:
- Forge1
tags:
- Orange Pi
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

Die schwierige Sache besteht darin, die historische Kurve wiederherzustellen, nachdem das Netzwerk getrennt wurde. Bestimmen Sie zunächst die eindeutige Kennung jedes Stichprobendatensatzes und entwerfen Sie dann die lokale Warteschlange und die serverseitige Bestätigung, um doppelte Punkte oder fehlende Segmente zu vermeiden.

## Machen Sie die Probenidentität unabhängig von der Wandzeit

Notieren Sie die Gerätenummer, die Probenahmesequenznummer und den Sammelzeitpunkt. Wenn die Zeit beim ersten Einschalten des Geräts nicht kalibriert wurde, kann der Zeitstempel springen. Wenn Sie sich einfach auf „gleichzeitig bedeutet Duplizierung“ verlassen, gehen gültige Daten verloren. Es sollte auch klar sein, wie die Seriennummer über Neustarts hinweg weitergeführt wird und durch die Kombination der Sitzungs-ID unterschieden werden kann.

## Simulieren Sie die wiederholbarsten Momente

Der Server hat eine Reihe von Datensätzen geschrieben, sendet die Bestätigung jedoch absichtlich nicht an den Collector zurück. Der Collector wird nach der Wiederherstellung denselben Batch erneut versuchen. Der Server sollte Duplikate anhand eindeutiger Kennungen identifizieren und die lokale Warteschlange sollte die entsprechenden Datensätze erst nach Erhalt einer eindeutigen Bestätigung wiederverwenden.

## Berechnen Sie das Speicherlimit

Die Kapazität wird basierend auf der tatsächlichen Festplattengröße, der Abtastfrequenz und der längsten Trennungszeit jedes Datensatzes geschätzt und der Index-Overhead wird reserviert. Vergleichen Sie während der Annahme die Anzahl der Datensätze auf der sendenden Seite und auf dem Server und überprüfen Sie stichprobenartig die erste und letzte Seriennummer vor und nach der Trennung des Netzwerks, um einen Beweis für die Kontinuität der Kurve zu erhalten.

## Board-Dokumentation und Quellen

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-forge1) · [Forge1 · Produktseite](https://www.armsom.org/product-page/forge1)
- [Offizielles Orange Pi-System-Build-Warehouse](https://github.com/orangepi-xunlong/orangepi-build)
- [SQLite-Transaktionssemantik](https://www.sqlite.org/lang_transaction.html)

## Verwandte Fragen

- [Tägliche eMMC-Schreiblast durch Protokolle auf Rockchip-Terminals abschätzen](/de/articles/rockchip-emmc-log-write-budget/)
- [DHCP auf einem FriendlyELEC-Gateway getrennt vom Büronetz testen](/de/articles/friendlywrt-dhcp-second-router-isolated-test/)
