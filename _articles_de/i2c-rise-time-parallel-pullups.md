---
title: 'I²C läuft mit 100 kHz, verliert aber ACKs bei 400 kHz: Pull-ups auslegen'
description: Den zulässigen Widerstand über Buskapazität und Senkstrom eingrenzen und die Flanke am Empfänger messen.
excerpt: Den zulässigen Widerstand über Buskapazität und Senkstrom eingrenzen und die Flanke am Empfänger messen.
translation_key: i2c-rise-time-parallel-pullups
slug: i2c-rise-time-parallel-pullups
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- I2C
- Fast-mode
- pull-up
image: /assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp
social_image: /assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp
social_image_alt: Berechnetes Widerstandsfenster und zwei parallele 4,7-kΩ-Widerstände bei 200 pF
---

## Das Widerstandsfenster berechnen

Für 3,3 V, 200 pF und 300 ns maximale Anstiegszeit zwischen 30 und 70 Prozent ergibt das RC-Modell rund 1,77 kΩ als Obergrenze. Garantiert der schwächste Treiber bei 3 mA höchstens 0,4 V Low-Pegel, liegt die Untergrenze bei etwa 0,97 kΩ. Die Werte durch reale Datenblattgrenzen ersetzen.

## Zusatzmodule einrechnen

Zwei Pull-ups mit je 4,7 kΩ an derselben Versorgung ergeben etwa 2,35 kΩ. Mit 200 pF wären rund 398 ns zu erwarten, mehr als im Beispiel zulässig. Erweiterungen verändern oft sowohl Kapazität als auch Widerstand.

```text
Rmin = (3.3 V − 0.4 V) / 3 mA ≈ 0.97 kΩ
Rmax = 300 ns / (0.8473 × 200 pF) ≈ 1.77 kΩ
4.7 kΩ ∥ 4.7 kΩ = 2.35 kΩ
tr ≈ 0.8473 × 2350 Ω × 200 pF ≈ 398 ns
```

![Berechnetes Widerstandsfenster und zwei parallele 4,7-kΩ-Widerstände bei 200 pF](/assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp)

## Am entfernten Empfänger messen

Für SDA und SCL die Zeit von 30 bis 70 Prozent messen. VOL bei aktivem schwächsten Treiber erfassen. Tastkopfkapazität, Leitungen und Bestückung notieren. Bei korrektem Timing und weiteren NACKs Adresse, Versorgung und Transaktionsfolge prüfen.

Bei unveränderten 2,35 kΩ und nur 100 pF ergeben sich rund 199 ns. Liegen zwei Verdrahtungen bei etwa 200 und 400 ns, zuerst die zusätzliche Kapazität von Kabel und Erweiterungsplatine untersuchen.

## Quellen und weiterführende Lektüre

- [Texas Instruments · I²C Bus Pullup Resistor Calculation](https://www.ti.com/lit/an/slva689a/slva689a.pdf)
- [Rockchip I2C: Controller-Ablauf, Timing, DTS und NACK-/Timeout-Fehlersuche](/de/articles/071-rockchip-i2c/)
