---
title: Spannungswelligkeit am RK3588 ohne den Spannungssprung messen
description: Auf einem Sige7 oder eigenen RK3588-Board kann die automatische Spitze-Spitze-Messung zwei Spannungsstufen erfassen. Prüfen Sie Netz, Masseführung und Zeitfenster.
excerpt: Auf einem Sige7 oder eigenen RK3588-Board kann die automatische Spitze-Spitze-Messung zwei Spannungsstufen erfassen. Prüfen Sie Netz, Masseführung und Zeitfenster.
translation_key: rk3588-ripple-dvfs-probe
slug: rk3588-ripple-dvfs-probe
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: power
products:
- Sige7
- CM7S
tags:
- RK3588
- DVFS
- VDD_LOGIC
image: /assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp
social_image: /assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp
social_image_alt: Getrennte Fenster schließen den Spannungssprung aus.
---

## Masseverbindung verkürzen

Suchen Sie im Schaltplan einen Abblockkondensator nahe am Chip und bestimmen Sie Masse und Kleinspannungsnetz. Rockchip empfiehlt 200 MHz Bandbreite und mindestens 1 GS/s. Messen Sie mit Massefeder direkt am Kondensator. Schrumpfen die Spitzen bei gleicher Last und Skalierung, prüfen Sie die Tastkopfschleife auf Einstreuungen.

## Plateaus einzeln messen

Der Wechsel von 0,80 auf 0,90 V bringt eine Stufe von 100 mV mit. Erfassen Sie Vpp in gleich langen stabilen Fenstern und das Überschwingen separat. Stellen Sie gemäß BSP den höchsten zulässigen Arbeitspunkt des Blocks ein. Protokollieren Sie Istfrequenz und Temperatur.

```text
Vpp(A) = max(A) − min(A)
Vpp(B) = max(B) − min(B)
ΔV = 0.90 V − 0.80 V = 100 mV
```

![Getrennte Fenster schließen den Spannungssprung aus.](/assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp)

*Getrennte Fenster schließen den Spannungssprung aus.*

## Netznamen abgleichen

Für `VDD_LOGIC` nennt Rockchip ±5% beim RK3588 und ±3% beim RK3588S. Für beide Grenzwerte brauchen Sie Gleichspannungsbezug und Extremwerte. Halten Sie Teilungsfaktor und Bandbreite fest.

Bei beispielhaften 0,90 V ±5 % liegen die Grenzen bei 0,855 und 0,945 V. Die Bereiche 0,88–0,92 und 0,91–0,95 V ergeben beide 40 mV Spitze-Spitze. Der zweite überschreitet die Obergrenze um 5 mV. Bewahren Sie daher den Gleichanteil.

**Genügt der Eingang des CM7S-Trägers?**

Er zeigt die Versorgung am Moduleingang. Die Kernspannung benötigt einen eigenen Messpunkt im Modul.

## Quellen und weiterführende Artikel

- Rockchip 电源纹波测试指南 V1.10 · S. 11, 17–18
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardwaredokumentation](https://docs.armsom.org/armsom-sige7)
- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Hardwaredokumentation](https://docs.armsom.org/armsom-cm7s)
- [RK3588-Hardwareprüfbericht verstehen: Versorgung, DDR und Schnittstellen](/de/articles/rk3588-hardware-test-report/)
