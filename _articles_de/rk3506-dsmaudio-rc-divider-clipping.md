---
title: RK3506 DSMAudio verzerrt bei hoher Lautstärke. Wie wird der RC-Teiler berechnet?
description: Ein anderer Teilungswiderstand verändert Eingangspegel und Grenzfrequenz. Am RK3506G lassen sich beide Größen gemeinsam abschätzen.
excerpt: Ein anderer Teilungswiderstand verändert Eingangspegel und Grenzfrequenz. Am RK3506G lassen sich beide Größen gemeinsam abschätzen.
translation_key: rk3506-dsmaudio-rc-divider-clipping
slug: rk3506-dsmaudio-rc-divider-clipping
lang: de
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- Forge1
tags:
- RK3506G
- DSMAudio
- RC
image: /assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp
social_image: /assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp
social_image_alt: R2 bestimmt in einem Zweig sowohl die Dämpfung als auch die Zeitkonstante.
---

## Beginn der Begrenzung finden

Prüfen Sie differenzielle DSM-Ausgänge und Rekonstruktionsfilter. Beginnen Sie mit einem leisen Sinus und vergleichen Sie beim Erhöhen des Pegels das gefilterte Differenzsignal mit dem Verstärkerausgang. Vergleichen Sie Spitze-Spitze-Werte in Vpp und vermischen Sie diese nicht mit Vrms. Der Forge1 verwendet RK3506J und erfordert einen eigenen Schaltplanabgleich.

## Den Teiler im Filter berücksichtigen

Ein Zweig besteht aus R1 in Reihe sowie R2 und C parallel zum Bezugspunkt. Bei hochohmigem Eingang und Werten von 5,6 kΩ, 1 kΩ und 5,6 nF beträgt der Übertragungsfaktor bei tiefen Frequenzen rund 0,152. Am Kondensator wirken etwa 848 Ω.

```text
A = R2 / (R1 + R2) = 1 / 6.6
R_eq = (R1 × R2) / (R1 + R2) ≈ 848 Ω
f_c = 1 / (2π × R_eq × C) ≈ 33.5 kHz
```

![R2 bestimmt in einem Zweig sowohl die Dämpfung als auch die Zeitkonstante.](/assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp)

*R2 bestimmt in einem Zweig sowohl die Dämpfung als auch die Zeitkonstante.*

## Mit realer Last nachmessen

Bei rechnerisch 3,3 Vpp am Zweigeingang ergeben sich etwa 0,50 Vpp und 33,5 kHz Grenzfrequenz. Berücksichtigen Sie die Eingangsimpedanz als parallele Last. Gleichen Sie beide Zweige ab, prüfen Sie Differenzpegel und Gleichtaktbereich und wiederholen Sie den Frequenztest.

Eine Verdopplung auf 11,2 nF senkt die ideale Grenzfrequenz von 33,5 auf etwa 16,75 kHz. Der Hochtonbereich ändert sich, die Übersteuerung bei tiefen Frequenzen kaum.

**Hilft ein größerer Kondensator?**

Er senkt die Grenzfrequenz bei nahezu gleichem Tieftonpegel. Prüfen Sie zuerst die Aussteuerungsreserve.

## Quellen und weiterführende Artikel

- Rockchip · DSMAudio Interface Circuit Design V1.2 · 2026-03-03 · S. 7–9
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 Hardwaredokumentation](https://docs.armsom.org/armsom-forge1)
- [RK3506-Audiodesign: SAI, PDM, ASRC und DSM](/de/articles/rk3506-audio-hardware-design/)
