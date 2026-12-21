---
title: Wie lange hält der RK3588 unter Last eine hohe CPU-Frequenz?
description: Zwei CPUFreq-Schnappschüsse liefern für den Messzeitraum den Zeitanteil jeder Frequenzstufe.
excerpt: Zwei CPUFreq-Schnappschüsse liefern für den Messzeitraum den Zeitanteil jeder Frequenzstufe.
translation_key: rk3588-cpufreq-residency-window
slug: rk3588-cpufreq-residency-window
lang: de
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: power
products:
- Sige7
tags:
- RK3588
- CPUFreq
- Linux
image: /assets/engineering-notes-d-20261208/rk3588-cpufreq-residency-window-en.webp
social_image: /assets/engineering-notes-d-20261208/rk3588-cpufreq-residency-window-en.webp
social_image_alt: Das Zeitverhältnis 1 zu 4 ergibt einen gewichteten Mittelwert von 1,56 GHz.
---

## Die passende Policy finden

Auf einem RK3588-Board wie dem Sige7 zeigt related_cpus, welche CPUs sich die Frequenzregelung teilen. Policy, Governor, Frequenzgrenzen und die tatsächlich verwendeten CPUs festhalten. Ein einzelner Wert aus scaling_cur_freq beschreibt nur einen Zeitpunkt.

## Zähler nach Frequenz vergleichen

Ist time_in_state verfügbar, die Tabelle unmittelbar vor und nach dem Test speichern. Zeilen anhand der Frequenz zuordnen und die Zähler subtrahieren. Gewinnt 600 MHz 200 Ticks und 1,8 GHz 800 Ticks, ergeben sich bei zwei Stufen 20% und 80%. Der zeitgewichtete Mittelwert liegt bei 1,56 GHz. Die Tickeinheit kürzt sich heraus.

![Das Zeitverhältnis 1 zu 4 ergibt einen gewichteten Mittelwert von 1,56 GHz.](/assets/engineering-notes-d-20261208/rk3588-cpufreq-residency-window-en.webp)

*Das Zeitverhältnis 1 zu 4 ergibt einen gewichteten Mittelwert von 1,56 GHz.*

```bash
for p in /sys/devices/system/cpu/cpufreq/policy*; do
  printf '%s: ' "$p"
  cat "$p/related_cpus"
done
cat /sys/devices/system/cpu/cpufreq/policy0/stats/time_in_state
```

## Die Aussage eingrenzen

Jede weitere Frequenzstufe gehört in den Nenner. Nur dieselbe Policy innerhalb eines Systemstarts vergleichen. Auch Leerlauf zählt zur Verweildauer. Zusätzlich Laufzeit der Aufgabe, Temperatur und CPU-Wechsel dokumentieren. Ohne das Statistikverzeichnis lässt sich ein vergangener Lauf über diese Schnittstelle nicht rekonstruieren.

Ist die Summe der Differenzen null, gibt es keine messbare Verteilung. Mehrere CPUs können dieselbe Policy-Statistik verwenden. In der Auswertung die Policy nur einmal zählen.

**Zwei Kerne zeigen identische Zuwächse. Zählen beide?**

Zuerst die zugehörige CPUFreq-Policy prüfen. Nutzen beide Kerne dieselben Zähler und entfallen 40 von insgesamt 100 zusätzlichen Zeiteinheiten auf eine Frequenz, beträgt deren Anteil 40 %. Im Bericht die Policy einmal aufführen und die zugehörigen Kerne nennen.

## Quellen und weiterführende Lektüre

- [Linux · CPUFreq statistics](https://docs.kernel.org/cpu-freq/cpufreq-stats.html)
- [Linux · CPU performance scaling](https://docs.kernel.org/admin-guide/pm/cpufreq.html)
- [ArmSoM · Sige7](https://docs.armsom.org/armsom-sige7)
- [Rockchip CPUFreq: Vollständige Anleitung zu CPU-DVFS, OPP, PVTM und Fehlersuche](/de/articles/057-rockchip-cpufreq/)
