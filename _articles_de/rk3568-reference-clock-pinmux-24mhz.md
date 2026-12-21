---
title: RK3568 meldet 24 MHz, am Pin fehlt der Takt. Wo messen?
description: Bei RK3568-Platinen wie dem Sige3 liefern eingestellte Frequenz, Pinbelegung und Signal am Verbraucher unterschiedliche Informationen.
excerpt: Bei RK3568-Platinen wie dem Sige3 liefern eingestellte Frequenz, Pinbelegung und Signal am Verbraucher unterschiedliche Informationen.
translation_key: rk3568-reference-clock-pinmux-24mhz
slug: rk3568-reference-clock-pinmux-24mhz
lang: de
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568
- CLK_WIFI
- Pinmux
image: /assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp
social_image: /assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp
social_image_alt: Der Messweg führt vom Taktgeber über die Pinbelegung zum Verbraucher.
---

## Den Referenzeingang verfolgen

Vom Takteingang des Bausteins im Schaltplan bis zum SoC-Pin zurückgehen. Zwischenelemente und Multiplexer prüfen. Das RK3568-Beispiel nutzt `CLK_WIFI` aus der PMUCRU. Prüfen, ob die Platine das Signal herausführt und der Pin frei von Konflikten ist. Nur bestimmte Pins unterstützen Taktausgabe.

## Leerlauf und Betrieb vergleichen

Auf einem Testsystem mit Zugriff auf `debugfs` beide Zustände erfassen. In `clk_summary` Quelle, Frequenz und Freigabezähler prüfen. In `pinmux-pins` den Besitzer nachsehen. Fehlen Treffer, vollständige Listen anhand der Namen und Pinnummern im BSP durchsuchen.

```bash
cd /sys/kernel/debug || exit 1
grep -iE 'wifi|clkout|cifout' clk/clk_summary
grep -iE 'wifi|clkout|cifout' pinctrl/*/pinmux-pins
```

![Der Messweg führt vom Taktgeber über die Pinbelegung zum Verbraucher.](/assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp)

*Der Messweg führt vom Taktgeber über die Pinbelegung zum Verbraucher.*

## Periodendauer messen

24 MHz entsprechen rund 41,67 ns. Mit einem Tastkopf geringer Last und kurzer Masseleitung erst am Testpunkt und dann am Eingang messen. Liegt der Takt nur an der Quelle an, Serienwiderstände, Pufferfreigabe und Lötstellen prüfen. Fehlt er nur im Leerlauf, Energiemanagement untersuchen.

Bei Startproblemen auf die Freigabe des Resets triggern. Beginn der stabilen Takte und Abstand zum Reset mit den Vorgaben des Bausteins vergleichen. Eine spätere Messung kann den Fehler verdecken.

**Hält `assigned-clock-rates` den Takt aktiv?**

Die Eigenschaft setzt die Sollfrequenz. Prüfen, welcher Verbraucher den Takt freigibt, wer den Pin konfiguriert und wann ein kontinuierlicher Takt nötig ist.

## Quellen und weiterführende Artikel

- Rockchip · GPIO Output Clocks V1.1.0 · RK-KF-YF-174 · S. 17–18
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 Hardwaredokumentation](https://docs.armsom.org/armsom-sige3)
- [Rockchip-Taktausgabe über GPIO: Pinzuordnung, DTS und Testverfahren](/de/articles/034-rockchip-gpio-output-clocks/)
- [Linux · Common Clock Framework](https://docs.kernel.org/driver-api/clk.html)
- [Linux · pinctrl](https://www.kernel.org/doc/html/latest/driver-api/pin-control.html)
