---
title: "YMUS9B2TE3A2C1 und YMUS9B4TF2D1C1 am RK3576: Welche Versorgung braucht jeder UFS-Baustein?"
description: "Beide YMTC-Bausteine fassen 256 GB. Die Rockchip-Freigabeliste nennt unterschiedliche UFS-Versionen und Versorgungsspannungen."
excerpt: "Beide YMTC-Bausteine fassen 256 GB. Die Rockchip-Freigabeliste nennt unterschiedliche UFS-Versionen und Versorgungsspannungen."
translation_key: "rk3576-ymtc-ufs-power-rails"
slug: "rk3576-ymtc-ufs-power-rails"
lang: "de"
date: "2026-12-08"
author: "ArmSoM"
category: "storage"
products: []
tags: ["RK3576", "UFS", "YMTC", "AVL"]
image: "/assets/guides-20261208/ymtc-ufs-rails.webp"
social_image: "/assets/guides-20261208/ymtc-ufs-rails.webp"
social_image_alt: "VCC, VCCQ und VCCQ2 der beiden UFS-Bausteine von YMTC"
---

Die Bestellangabe „256 GB UFS von YMTC“ reicht für einen Bauteiltausch nicht aus. In Rockchips UFS Approved Vendor List V1.04 stehen sowohl **YMUS9B2TE3A2C1** als auch **YMUS9B4TF2D1C1** in der RK3576-Tabelle. Prüfen Sie vor der Freigabe die Versorgungsspalten.

| Angabe in der AVL | YMUS9B2TE3A2C1 | YMUS9B4TF2D1C1 |
| --- | --- | --- |
| Kapazität und Organisation | 256 GB, 512 Gb TLC × 4 | 256 GB, 512 Gb TLC × 4 |
| UFS-Version | 2.2 | 3.1 |
| VCC | 3,3 V | 2,5 V |
| VCCQ / VCCQ2 | — / 1,8 V | 1,2 V / — |
| Temperaturangabe / RK3576-Status | −25 bis 85 °C / T/A | −25 bis 85 °C / T/A |

Ein Strich steht für einen leeren Spannungseintrag der Quelle. Die Funktion der Lötanschlüsse und die Beschaltung jeder Versorgung entnehmen Sie dem vollständigen Datenblatt. T/A bezeichnet Rockchips Bewertung für die Plattform. Ob die vorhandene Leiterplatte den Baustein passend versorgt und anbindet, muss am Schaltplan geprüft werden. [UFS-Tabelle und Statuslegende](/de/articles/030-rockchip-ufs-avl/)

![VCC, VCCQ und VCCQ2 der beiden UFS-Bausteine von YMTC](/assets/guides-20261208/ymtc-ufs-rails.webp)

## Von der Bestellnummer zum Schaltplan

Beschaffen Sie für beide Teile Bestellnummer, Gehäusezeichnung und Datenblattrevision. Verfolgen Sie jede UFS-Versorgung im Schaltplan bis zum Regler. Prüfen Sie Spannungsbereich, Einschaltreihenfolge und die tatsächlich versorgten Balls. Vergleichen Sie Rastermaß, Pinbelegung und Führung der differenziellen Leitungen. Ändern sich Leiterplatte oder Versorgung, muss die Revision in Fertigung und Service eindeutig identifizierbar sein.

## Muster mit dem vorgesehenen Softwarestand qualifizieren

Halten Sie Boot-Firmware, Kernel, erkannte Kapazität und die vom System gemeldeten Linkparameter fest. Vergleichen Sie Kaltstart und Warmstart. Prüfen Sie Lesen, Schreiben und Wiederanlauf mit entbehrlichen Daten und sichern Sie das erste Fehlerprotokoll. Für das Standardmodul ArmSoM CM5 gilt die dokumentierte eMMC-Bestückung. Ein Eintrag in der UFS-Liste des SoC belegt keine Nachrüstoption für das Modul. [Dokumentation zum ArmSoM CM5](https://docs.armsom.org/armsom-cm5)
