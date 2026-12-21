---
title: Warum ein MCU-Display mit RGB888_3X8 die 60 Hz verfehlt
description: Die Auflösung bleibt gleich, doch jedes Pixel braucht drei Übertragungen. Prüfen Sie den Schreibzyklus des 8080-Displays vor Änderungen am Gerätebaum.
excerpt: Die Auflösung bleibt gleich, doch jedes Pixel braucht drei Übertragungen. Prüfen Sie den Schreibzyklus des 8080-Displays vor Änderungen am Gerätebaum.
translation_key: rockchip-mcu-rgb888-3x8-write-cycle
slug: rockchip-mcu-rgb888-3x8-write-cycle
lang: de
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- CM1
tags:
- MCU
- RGB888
- '8080'
image: /assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp
social_image: /assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp
social_image_alt: Zwei Busformate erfordern unterschiedliche Taktraten. Die gestrichelte Linie markiert die Beispielgrenze.
---

## Austastung und Busformat einrechnen

Im Beispiel zählen wir 345 Positionen pro Zeile inklusive Austastung, 505 Zeilen und neun Takte je Übertragung. Eine Übertragung pro Pixel bei 60 Hz erfordert 94,0815 MHz. `MEDIA_BUS_FMT_RGB888_3X8` sendet drei Bytes einzeln und verlangt 282,2445 MHz.

## Aus der Mindestdauer die Obergrenze ableiten

Jede Übertragung soll mindestens 66 ns dauern. Neun Takte müssen diesen Zeitraum abdecken. Damit sind höchstens etwa 136,36 MHz zulässig. Eine Verdreifachung des Takts verletzt das Zeitfenster.

```text
60 × 345 × 505 × 9 × 1 =  94 081 500 Hz
60 × 345 × 505 × 9 × 3 = 282 244 500 Hz
9 / (66 × 10⁻⁹ s)       ≈ 136.36 MHz
24 × 345 × 505 × 9 × 3 = 112 897 800 Hz
```

![Zwei Busformate erfordern unterschiedliche Taktraten. Die gestrichelte Linie markiert die Beispielgrenze.](/assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp)

*Zwei Busformate erfordern unterschiedliche Taktraten. Die gestrichelte Linie markiert die Beispielgrenze.*

## Einen prüfbaren Betriebspunkt finden

Bei drei Übertragungen und 24 Hz ergeben sich 112,90 MHz und rund 79,7 ns je Zyklus. Falls das Display diese Rate zulässt, prüfen Sie Controllergrenzen, Taktteilung, Schreibimpuls sowie Setup- und Haltezeiten. Zeigen Sie Farbstreifen an und messen Sie WR.

Für eine eigene CM1-Trägerplatine gehören Transfers pro Pixel, Mindestzyklus und gemessener WR in dieselbe Tabelle. Die Beispielwerte sind keine Modulvorgaben.

**Sind 24 Hz serienreif?**

Erst eine Bedingung ist erfüllt. Prüfen Sie Pinbelegung, Bildraten, Initialisierung und Bewegungsdarstellung. Für zwingende 60 Hz müssen Busbreite oder Display neu bewertet werden.

## Quellen und weiterführende Artikel

- Rockchip · RGB and MCU Interfaces V1.1.0 · RK-YH-YF-483 · S. 17–19
- [ArmSoM CM1](https://www.armsom.org/cm1) · [CM1 Hardwaredokumentation](https://docs.armsom.org/armsom-cm1)
- [Rockchip-RGB/MCU-Entwicklerleitfaden: Pinzuordnung, Panels, SPI und Timing](/de/articles/052-rockchip-rgb-mcu/)
