---
title: 'OV9281 bei 120 fps: Wie ist die Angabe von 156 mW zu lesen?'
description: Bildrate, CSI-2-Nutzdaten und Sensorleistung getrennt für ein Rockchip-Kameramodul prüfen.
excerpt: Bildrate, CSI-2-Nutzdaten und Sensorleistung getrennt für ein Rockchip-Kameramodul prüfen.
translation_key: ov9281-frame-rate-power-conditions
slug: ov9281-frame-rate-power-conditions
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- OV9281
- CSI-2
- RAW10
image: /assets/engineering-notes-20261208/ov9281-frame-rate-power-conditions.webp
social_image: /assets/engineering-notes-20261208/ov9281-frame-rate-power-conditions-share.webp
social_image_alt: RAW10-Nutzdaten des OV9281 bei voller Auflösung auf zwei CSI-2-Datenspuren
---

Der Hersteller nennt eine maximale Bildrate bei voller Auflösung sowie eine Leistungsaufnahme im Betrieb. Das öffentliche Datenblatt enthält keine Leistungsmessung für jede Kombination aus Schnittstelle, Bittiefe, Belichtung und Temperatur.

## Den Datenstrom berechnen

1280×800 Pixel bei 120 Bildern/s und RAW10 ergeben 1,2288 Gbit/s Nutzdaten. Bei zwei CSI-2-Datenspuren entfallen 614,4 Mbit/s auf jede Spur, zuzüglich Protokollaufwand. Für paralleles DVP sind Busbreite, Pixeltakt und Austastintervalle maßgeblich.

```text
1280 × 800 × 120 × 10 = 1,228,800,000 bit/s
1,228,800,000 ÷ 2 = 614,400,000 bit/s
1,000 ms ÷ 120 ≈ 8.33 ms
```

![RAW10-Nutzdaten des OV9281 bei voller Auflösung auf zwei CSI-2-Datenspuren](/assets/engineering-notes-20261208/ov9281-frame-rate-power-conditions.webp)

## Die Bildrate am Empfänger messen

Modus, Belichtung, Bittiefe und Eingangstakt festhalten. Ein Bild dauert bei 120 fps rund 8,33 ms. Sequenznummern und Zeitstempel über eine längere Aufnahme prüfen. Die Bildschirmvorschau kann unabhängig von der Aufnahme Bilder auslassen.

1.200 Bilder in zehn Sekunden ergeben durchschnittlich 120 fps. Folgt auf eine Lücke von etwa 16,7 ms ein sehr kurzer Abstand, vor der Freigabe Zeitstempel und Aufnahmewarteschlange prüfen.

## Die Messstelle dokumentieren

OMNIVISION nennt 156 mW im Betrieb und 150 µA im Standby. Für einen Sensorvergleich Spannung und Strom je Versorgungsschiene messen und die Leistungen addieren. Am Moduleingang gehen auch Wandlerverluste und weitere Bauteile ein. Schnittstelle, Temperatur und Betriebsmodus gehören ins Protokoll.

## Technische Quellen und weiterführende Lektüre

- [OMNIVISION · OV9281](https://www.ovt.com/products/ov9281/)
- [OV9281 Product Brief v1.4 (PDF)](https://www.ovt.com/wp-content/uploads/2024/05/OV9281-PB-v1.4-WEB.pdf)
- [Rockchip-VI-Treiber: ISP, VICAP, Sensoren und Kameradiagnose](/de/articles/074-rockchip-vi-driver/)
