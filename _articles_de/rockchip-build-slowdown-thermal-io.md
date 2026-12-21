---
title: 'Builds auf Rockchip werden langsamer: Temperatur, Speicher oder Datenträger?'
description: Die erste Kompilierung ist schnell, wird aber nach einer halben Stunde langsamer, was nicht ausreicht, um direkt festzustellen, dass der Kühler zu klein ist.
excerpt: Die erste Kompilierung ist schnell, wird aber nach einer halben Stunde langsamer, was nicht ausreicht, um direkt festzustellen, dass der Kühler zu klein ist. Speicherdruck, Auslagerung und Speicherwarteschlangen können die gleiche Aufgabe ebenfalls überfordern. Messwerte sollten im Laufe der Zeit aufgezeichnet werden, sodass Geschwindigkeitsänderungen auf Temperatur, Frequenz oder Wartezeit abgebildet werden können.
translation_key: rockchip-build-slowdown-thermal-io
slug: rockchip-build-slowdown-thermal-io
lang: de
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Speicherdruck, Auslagerung und Speicherwarteschlangen können die gleiche Aufgabe ebenfalls überfordern. Messwerte sollten im Laufe der Zeit aufgezeichnet werden, sodass Geschwindigkeitsänderungen auf Temperatur, Frequenz oder Wartezeit abgebildet werden können.

## Wiederholen Sie den Lauf im gleichen Arbeitsbereich

Feste Codeversion, Toolkette, Parallelität und Build-Ziele, Unterscheidung zwischen vollständigen und inkrementellen Builds. Erfassen Sie den Typ und die Temperatur der Wärmezone, die CPU-Frequenz, den verfügbaren Speicher und die E/A-Wartezeiten entlang einer Zeitleiste. Beobachten Sie den Trend mit vmstat 1 und halten Sie Ausschau nach Börsen.

## Ändern Sie eine Variable entsprechend dem Phänomen

Wenn der Temperaturanstieg und der Frequenzabfall gleichzeitig auftreten, kann die Luftführung verbessert und dann wieder in Betrieb genommen werden. Wenn die Frequenz stabil ist und der Austausch offensichtlich ist, reduzieren Sie zunächst die Parallelität. Wenn die CPU häufig im Leerlauf ist und die Festplattenwarteschlange zu lang ist, überprüfen Sie den Speicher. Allein die Änderung eines Elements kann erklären, woher der Unterschied kommt.

## Sprint und Langstreckenlauf getrennt veröffentlichen

Melden Sie die erste Runde des Kaltstarts bzw. mehrere Zeitrunden nach der thermischen Stabilisierung unter Angabe der Umgebungstemperatur, des Gehäuses, der Stromversorgung und der Anzahl paralleler Aufgaben. Bei Kompilierungsknoten, die den ganzen Tag über laufen, geht es bei der Beschaffung mehr darum, wie viele Builds pro Stunde im stabilen Zustand abgeschlossen werden.

## CPU-, Warte- und Hotzonentypen während des Ladevorgangs anzeigen

~~~sh
vmstat 1 5
cat /sys/class/thermal/thermal_zone*/type
cat /sys/class/thermal/thermal_zone*/temp
~~~

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Linux-Kernel-Temperaturkontrollschnittstelle](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)
- [Linux-Kernel-I/O-Statistikfeld](https://docs.kernel.org/admin-guide/iostats.html)

## Verwandte Fragen

- [Langsame Datenbank auf Radxa ROCK 5: SSD-Drosselung von SoC-Drosselung unterscheiden](/de/articles/radxa-rock5-nvme-thermal-placement/)
- [Ein lüfterloses FriendlyELEC-Gateway im Schaltschrank thermisch prüfen](/de/articles/nanopi-fanless-cabinet-derating/)
