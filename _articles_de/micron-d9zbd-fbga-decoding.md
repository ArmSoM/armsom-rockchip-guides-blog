---
title: Welcher Speicher trägt die Kennung D9ZBD? Micron-Bausteine für den RK3566 zuordnen
description: Die Gehäusekennzeichnung entschlüsseln, die Kapazität pro Baustein berechnen und Fußnote 11 der Rockchip-DDR-Liste prüfen.
excerpt: Die Gehäusekennzeichnung entschlüsseln, die Kapazität pro Baustein berechnen und Fußnote 11 der Rockchip-DDR-Liste prüfen.
translation_key: micron-d9zbd-fbga-decoding
slug: micron-d9zbd-fbga-decoding
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: production
products: []
tags:
- Micron
- D9ZBD
- DDR
- RK3566
image: /assets/engineering-notes-20261208/micron-d9zbd-fbga-decoding.webp
social_image: /assets/engineering-notes-20261208/micron-d9zbd-fbga-decoding-share.webp
social_image_alt: Zuordnung von D9ZBD zu Bestellnummer und RK3566-Freigabe
---

Auf dem Speicher sind nur fünf Zeichen lesbar, auf der Bestellung steht eine lange Nummer. Fotografieren Sie die Beschriftung und erfassen Sie Kennung, Bestellnummer und Plattformfreigabe getrennt. Aus D9ZBD allein lässt sich der Speicherausbau des Boards nicht ablesen.

## Den Baustein identifizieren

Geben Sie D9ZBD in den FBGA-Decoder von Micron ein. Vergleichen Sie das Ergebnis mit MT53E512M32D4NQ-053 RS WT:F in der Rockchip-DDR-Liste. Die Zeile nennt 200 Balls und 512M×32. 16 Gbit ergeben umgerechnet etwa 2 GiB pro Gehäuse. Für die Gesamtkapazität zählen die tatsächliche Bestückung und deren Einbindung in den Adressraum.

![Zuordnung von D9ZBD zu Bestellnummer und RK3566-Freigabe](/assets/engineering-notes-20261208/micron-d9zbd-fbga-decoding.webp)

## Die Freigabe in der RK3566-Spalte lesen

Als Typ ist LPDDR4/LPDDR4X eingetragen. Beim RK3566 steht T/A [11]. Laut Fußnote ist hier nur der LPDDR4-Betrieb mit 1,1 V an VDDQ freigegeben. Für LPDDR4X bei 0,6 V ist stabiler Betrieb nicht zugesichert. Eine leere Spalte für einen anderen SoC übernimmt diese Freigabe nicht.

Beispiel: Die Stückliste nennt 4 GiB, auf dem Foto ist nur ein D9ZBD sichtbar. Vor einer Reklamation Platinenrückseite, Bestückungspositionen und Schaltplan prüfen. Bausteindichte, bestückte Kapazität und für Linux verfügbarer Speicher sind unterschiedliche Größen.

## Einen Teiletausch nachvollziehbar prüfen

Hinterlegen Sie Foto, entschlüsselte Bestellnummer, Plattformspalte und Fußnote im selben Prüfvermerk. Ergänzen Sie Schaltplan und Stückliste der konkreten Revision. Bei einem fehlenden Suffix oder abweichender VDDQ zuerst die Bauteilunterlagen prüfen. Die Versorgung eines bestückten Boards lässt sich anhand eines Aufdrucks allein nicht festlegen.

## Technische Quellen und weiterführende Lektüre

- [Micron · FBGA Parts Decoder](https://www.micron.com/sales-support/design-tools/fbga-parts-decoder)
- [Rockchip DDR: Vollständige Kompatibilitätsmatrix freigegebener Speicher](/de/articles/025-rockchip-ddr-avl/)
