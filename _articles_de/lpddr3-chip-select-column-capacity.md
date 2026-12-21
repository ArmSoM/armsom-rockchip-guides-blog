---
title: Warum beim Start von 3 GiB LPDDR3 nur 2 GiB erscheinen
description: Zwei Chip-Selects können dieselbe 32-Bit-Busbreite und unterschiedliche interne Strukturen haben. Ein LPDDR3-Ersatzteil zeigt, wo ein GiB verloren gehen kann.
excerpt: Zwei Chip-Selects können dieselbe 32-Bit-Busbreite und unterschiedliche interne Strukturen haben. Ein LPDDR3-Ersatzteil zeigt, wo ein GiB verloren gehen kann.
translation_key: lpddr3-chip-select-column-capacity
slug: lpddr3-chip-select-column-capacity
lang: de
date: '2026-12-15'
author: ArmSoM Editorial
category: production
products:
- CM5
tags:
- LPDDR3
- DDR
- AVL
image: /assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp
social_image: /assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp
social_image_alt: Mit gemeinsamem Spaltenbereich verringert sich nur die Kapazität von CS0.
---

## Die erste Abweichung finden

Vergleichen Sie DDR-Startprotokoll, Bootloader und nutzbaren Linux-Speicher. Zeigen die ersten beiden 3 GiB, prüfen Sie Speicherbereiche und Reservierungen im Gerätebaum. Fehlt Speicher bereits bei der Initialisierung, prüfen Sie Bausteinaufbau und Training.

## Jeden Chip-Select berechnen

CS0 kombiniert zwei 8-Gib-Dies mit x16 zu 2 GiB. CS1 enthält ein 8-Gib-Die mit x32 und 1 GiB. Beide liefern 32 Datenbits. Im Beispiel braucht CS0 die Spaltenadressen C0 bis C10, CS1 nur C0 bis C9.

```text
CS0   2 × 8 Gib / 8 = 2 GiB
CS1   1 × 8 Gib / 8 = 1 GiB

CS0   2 GiB × 2¹⁰ / 2¹¹ = 1 GiB
CS1   1 GiB × 2¹⁰ / 2¹⁰ = 1 GiB
```

![Mit gemeinsamem Spaltenbereich verringert sich nur die Kapazität von CS0.](/assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp)

*Mit gemeinsamem Spaltenbereich verringert sich nur die Kapazität von CS0.*

## Den einseitigen Verlust erklären

Bei gemeinsamer Adressierung über C0 bis C9 verliert CS0 ein Spaltenbit und damit die Hälfte der erreichbaren Spalten. CS1 nutzt bereits zehn Bits und bleibt vollständig erhalten. Daraus ergeben sich zweimal 1 GiB. Das erklärt einen speziellen Fall der Kapazitätsbegrenzung.

Bei einem Modul wie CM5 sind Spezifikation und Bestellcode maßgeblich. Das LPDDR3-Beispiel beschreibt einen separaten Speicherentwurf und keine CM5-Bestückung.

**Kann das Ersatzteil mit 2 GiB freigegeben werden?**

Klären Sie Teilenummer, Geometrie, Plattform und Initialisierungsversion mit dem Chiphersteller. Prüfen Sie Adressraum, Temperatur, Kaltstarts und Frequenzwechsel. Bei fertigen Modulen zählt die bestellte Variante.

## Quellen und weiterführende Artikel

- Rockchip · Special DDR Components V1.2.0 · RK-SM-YF-C59 · S. 4, 7–8, 17
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardwaredokumentation](https://docs.armsom.org/armsom-cm5)
- [Rockchip DDR: Vollständige Kompatibilitätsmatrix freigegebener Speicher](/de/articles/025-rockchip-ddr-avl/)
