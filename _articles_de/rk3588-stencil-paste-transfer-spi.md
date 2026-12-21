---
title: RK3588-Schablone von 0,10 auf 0,12 mm. Wie viel mehr Lotpaste?
description: Bei gleicher Öffnungsfläche steigt das theoretische Volumen mit der Dicke um 20 %. Prüfen Sie für RK3588-Platinen wie das Sige7 den realen Auftrag im Probedruck.
excerpt: Bei gleicher Öffnungsfläche steigt das theoretische Volumen mit der Dicke um 20 %. Prüfen Sie für RK3588-Platinen wie das Sige7 den realen Auftrag im Probedruck.
translation_key: rk3588-stencil-paste-transfer-spi
slug: rk3588-stencil-paste-transfer-spi
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: production
products:
- Sige7
tags:
- RK3588
- BGA
- SMT
image: /assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp
social_image: /assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp
social_image_alt: Breite, Radius und Dicke sind separate Maße.
---

## Die Zeichnung klären

Die Empfehlung nennt ein abgerundetes Quadrat, verwendet für 0,325–0,350 mm aber den Begriff Durchmesser. Bemaßen Sie Breite zwischen den Seiten w, Radius r und lokale Dicke t. Hier gilt w als Öffnungsbreite. Stimmen Sie dies ab und bemaßen Sie Kupfer und Lötstoppmaske separat.

## Beide Volumina berechnen

Mit w = 0,325 mm und r = 0,05 mm entfällt an den Ecken die Fläche von vier kleinen Quadraten abzüglich eines Kreises. Es bleiben etwa 0,10348 mm². Beide Dicken ergeben 0,01035 und 0,01242 mm³.

```text
A = w² − (4 − π) × r²
V = A × t
V(0.12) / V(0.10) = 1.20
```

![Breite, Radius und Dicke sind separate Maße.](/assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp)

*Breite, Radius und Dicke sind separate Maße.*

## Druckergebnis prüfen

Empfohlen werden Laserschnitt und Elektropolieren. Prüfen Sie bei Bedarf eine Stufenschablone. Halten Sie Paste, Rakel und Trennung konstant. Vergleichen Sie mit der Lotpasteninspektion (SPI) Volumen, Versatz und Streuung in Mitte und Rand des BGA. Teilen Sie das Druckvolumen durch das Öffnungsvolumen.

Bei beispielhaften 0,0090 mm³ in beiden SPI-Messungen ergibt sich ein Übertragungsgrad von rund 87 % bzw. 72 % für die dünne und dicke Schablone. Bewahren Sie die Einzelwerte auf, damit der Mittelwert eine schwache Randreihe nicht verdeckt.

**Das SPI-Volumen bleibt gleich?**

Kontrollieren Sie Dicke, Verstopfung und Auslösung. Die Übertragungseffizienz ist gesunken. Prüfen Sie auch benachbarte Bauteile mit engem Raster.

## Quellen und weiterführende Artikel

- RK3588 钢网制作推荐 · S. 1
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardwaredokumentation](https://docs.armsom.org/armsom-sige7)
- [RK3588-Montage und Lagerung: Reflow, MSL3 und Backprotokoll](/de/articles/rk3588-assembly-storage-design/)
