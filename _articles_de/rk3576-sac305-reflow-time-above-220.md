---
title: RK3576-Reflow mit 245 °C Spitze. Wie lange bleibt die Lötstelle über 220 °C?
description: Vergleichen Sie bei der RK3576-Bestückung mit SAC305 die gemessenen Temperaturkurven. Gleiche Spitzen können sehr unterschiedliche Verweilzeiten verdecken.
excerpt: Vergleichen Sie bei der RK3576-Bestückung mit SAC305 die gemessenen Temperaturkurven. Gleiche Spitzen können sehr unterschiedliche Verweilzeiten verdecken.
translation_key: rk3576-sac305-reflow-time-above-220
slug: rk3576-sac305-reflow-time-above-220
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- SAC305
- SMT
image: /assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp
social_image: /assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp
social_image_alt: Die Skizze trennt Haltephase, Zeit über 220 °C und Spitze.
---

## Messstellen markieren

Wählen Sie auf der Musterplatine eine große Kupferfläche und eine schnell erwärmte Stelle. Erfassen Sie Thermoelemente, Platinendicke, Beladung und Bandgeschwindigkeit. Richtwerte sind 1–2 °C/s Anstieg und 60–90 Sekunden bei 150–180 °C. Messen Sie direkt an der Platine.

## Die Schnittpunkte ablesen

Im Beispiel steigt A nach 176 Sekunden über 220 °C und fällt nach 243 Sekunden darunter. 67 Sekunden liegen im Bereich von 60–80 Sekunden. B erreicht nur 54 Sekunden. Beide Spitzen liegen bei 245 °C, doch B erfordert eine Prüfung.

```text
A    243 s − 176 s = 67 s    ✓  60–80 s
B    246 s − 192 s = 54 s    <  60 s
```

![Die Skizze trennt Haltephase, Zeit über 220 °C und Spitze.](/assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp)

*Die Skizze trennt Haltephase, Zeit über 220 °C und Spitze.*

## Spitzenzeit getrennt erfassen

Angegeben sind 245 ± 5 °C, 15–30 Sekunden Spitzenzeit und eine empfohlene Abkühlrate bis 2 °C/s. Klären Sie die Definition der Spitzenzeit mit der Fertigung. Prüfen Sie Paste und Bauteilgrenzen und messen Sie alle Punkte erneut.

Drehen Sie ein gleiches Prüfmuster bei gleicher Bandgeschwindigkeit und entsprechenden Messstellen um 180°. Folgt die kalte Stelle dem Kupfer, prüfen Sie die Wärmekapazität. Bleibt sie auf derselben Ofenseite, kontrollieren Sie Schienen, Luftstrom und Beladung.

**Gilt das für CM5-Trägerstecker?**

Die Werte gelten für den RK3576. Prüfen Sie Trägerzeichnung und Steckerdaten separat. Bei CM001 beide unten genannten Dateien prüfen und für die untere 100-polige BTB-Buchse Stickstoff gegen Oxidation bevorzugen.

- CM001 贴片工艺说明.docx
- CM001-1V2_PCBA加工工艺说明-V1.0.docx

## Quellen und weiterführende Artikel

- RK3576 Reflow 工艺参考 · S. 1
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardwaredokumentation](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Hardwaredokumentation](https://docs.armsom.org/armsom-sige5)
- [RK3576 in Betrieb nehmen: Minimalsystem und erste Einschaltprüfung](/de/articles/rk3576-hardware-bringup/)
