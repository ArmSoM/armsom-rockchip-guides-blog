---
title: Dumpfer Klang mit Gehäuse? Den Schallweg zum MEMS-Mikrofon prüfen
description: Ein externes Mikrofon am P2 Pro kann offen klar und im Gehäuse dumpf klingen. Lassen Sie die Aufnahmeparameter unverändert und prüfen Sie die Mechanik schrittweise.
excerpt: Ein externes Mikrofon am P2 Pro kann offen klar und im Gehäuse dumpf klingen. Lassen Sie die Aufnahmeparameter unverändert und prüfen Sie die Mechanik schrittweise.
translation_key: mems-microphone-enclosure-port-gasket
slug: mems-microphone-enclosure-port-gasket
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- MEMS
- P2 Pro
- PCB
image: /assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp
social_image: /assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp
social_image_alt: Ausrichtung und Dichtflächen am unteren Einlass prüfen.
---

## Drei Aufnahmen vergleichen

Fixieren Sie Quelle und Mikrofon. Halten Sie Abstand, Winkel und Verstärkung konstant. Deaktivieren Sie möglichst Pegelautomatik, Rauschfilter und Beamforming. Nehmen Sie einen Sweep offen, mit montiertem Deckel und nach erneutem Einsetzen der Dichtung bei gleichem Drehmoment auf. Vergleichen Sie dieselben Frequenzbänder.

## Den Querschnitt zeichnen

Verfolgen Sie den Weg durch Frontplatte, Silikondichtung und Platine zum unteren Einlass. Ein enger Hals vor einem großen Hohlraum kann Resonanzen erzeugen. Versatz verdeckt den Einlass, eine offene Durchkontaktierung innerhalb der Dichtung lässt Schall aus dem Gehäuse durch. Wandern die Spitzen nach der Montage, prüfen Sie Dichtheit und Kompression.

![Ausrichtung und Dichtflächen am unteren Einlass prüfen.](/assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp)

*Ausrichtung und Dichtflächen am unteren Einlass prüfen.*

## Die Bohrung abschätzen

Bei einem MEMS mit unterem Einlass schätzt der Leitfaden den Platinenlochdurchmesser D aus dem Innendurchmesser des Lötrings S und dem Einlassdurchmesser M. Für S = 1,10 mm und M = 0,35 mm ergeben sich 0,80 mm. Prüfen Sie vor Freigabe Herstellerangaben, Versatz und Gratbildung.

```text
D = (S − M) × 0.6 + M
  = (1.10 − 0.35) × 0.6 + 0.35
  = 0.80 mm
```

Bei konzentrischen Kreisen bleiben (0,80 − 0,35) ÷ 2 = 0,225 mm radial. Ziehen Sie den kombinierten Bestückungs- und Bohrversatz in ungünstigster Richtung ab. Der Versatz der Dichtung ist separat zu berücksichtigen.

**Dicker abdichten, wenn Andrücken hilft?**

Druck verändert Leckage und Volumen zugleich. Prüfen Sie den Abdruck und wiederholen Sie die Montage mit einer gleich großen neuen Dichtung.

## Quellen und weiterführende Artikel

- Rockchip 麦克风结构设计建议 V1.0 · S. 5–8 · In Überarbeitung. Prüfen Sie vor Freigabe Bauteildaten und aktuellen Stand.
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro Hardwaredokumentation](https://docs.armsom.org/armsom-p2pro)
- [ArmSoM-Mikrofonarrays testen: Lautsprecher, Kanalkonsistenz und Sprachfunktionen](/de/articles/rockchip-microphone-array-test/)
