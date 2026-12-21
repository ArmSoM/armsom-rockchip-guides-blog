---
title: Wo liegt A1 beim RK3572? Den BGA-Footprint vor der Freigabe prüfen
description: Markierung, Drauf-, Unter- und Seitenansicht im Datenblatt V1.0 sicher zuordnen.
excerpt: Markierung, Drauf-, Unter- und Seitenansicht im Datenblatt V1.0 sicher zuordnen.
translation_key: rk3572-ball-a1-footprint-orientation
slug: rk3572-ball-a1-footprint-orientation
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: production
products: []
tags:
- RK3572
- BGA
- PCB
image: /assets/rk3572-datasheet/marking-top.webp
social_image: /assets/rk3572-datasheet/marking-top.webp
social_image_alt: Gehäusemarkierung und Draufsicht des RK3572 laut Herstellerzeichnung
---

Im Bild der Gehäusebeschriftung liegt die Markierung unten links, in der Draufsicht liegt A1 oben links. Beide Abbildungen sind auf der Seite unterschiedlich gedreht. Eine bloße Eckangabe reicht für die Bestückung deshalb kaum aus.

## Die Blickrichtung festhalten

Bild 2-1 zeigt die Beschriftung, Bild 2-2 die Oberseite und Bild 2-3 die dem Betrachter zugewandten Lötkugeln. A1 in der Seitenansicht von Bild 2-4 ist ein mechanisches Maß.

![Gehäusemarkierung und Draufsicht des RK3572 laut Herstellerzeichnung](/assets/rk3572-datasheet/marking-top.webp)

## Drei Punkte im Layout prüfen

A1 im Layout von oben markieren. Zwei benannte Kugeln aus der Anschlussliste so wählen, dass sie mit A1 ein unsymmetrisches Dreieck bilden. Für alle drei Koordinaten, Padnummern und Netznamen abgleichen. Bei gespiegeltem Layout kann eine Ecke trotzdem passen.

Die Bildnummern beziehen sich auf V1.0. Für Bibliotheken ab V1.1 die Zeichnung, Balltabelle und Änderungshistorie der Zielrevision mit derselben Dreipunktprüfung abgleichen.

![RK3572 von der Kugelseite und mechanische Seitenansicht](/assets/rk3572-datasheet/package-bottom-side.webp)

## Die Bestückung dokumentieren

Bestückungszeichnung mit Pin-eins-Markierung und Positionsdatei exportieren. Die Nulldrehung am Platinenumriss zeigen. Vor der Freigabe des ersten Musters Zeichnung und Bauteilfoto vergleichen.

## Technische Quellen und weiterführende Lektüre

- [Rockchip RK3572 Datasheet V1.0 (PDF) · Figures 2-1–2-4](https://blog.armsom.org/assets/rk3572-datasheet/RK3572-Datasheet-V1.0.pdf)
- [RK3572-Datenblatt V1.1: Spezifikationen, Schnittstellen und Änderungen](/de/articles/rk3572-datasheet-v10/)
