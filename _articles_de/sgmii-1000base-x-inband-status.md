---
title: Warum funktioniert ein Ping trotz vertauschtem SGMII und 1000BASE-X?
description: Die serielle MAC-PHY-Verbindung und den Inband-Status beider Enden prüfen.
excerpt: Die serielle MAC-PHY-Verbindung und den Inband-Status beider Enden prüfen.
translation_key: sgmii-1000base-x-inband-status
slug: sgmii-1000base-x-inband-status
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: storage
products: []
tags:
- SGMII
- 1000BASE-X
- PCS
image: /assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp
social_image: /assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp
social_image_alt: Gleiche Symbolrate bei unterschiedlicher Auslegung des Inband-Steuerworts
---

## Das untersuchte Segment einzeichnen

Der Ethernet-Pfad kann SoC-MAC, PCS, externen PHY und Kabel umfassen. Die serielle Strecke im Schaltplan markieren. Beide Gigabit-Modi können mit 1,25 GBd und 8b/10b-Codierung laufen. Ein Kupferlink mit 1 Gbit/s legt den Modus auf der Hostseite nicht fest.

## Die Steuerwörter vergleichen

SGMII meldet über das Inband-Wort Linkstatus, Geschwindigkeit und Duplex vom PHY an den MAC. Bei 1000BASE-X haben die Verhandlungsfelder eine andere Bedeutung, etwa für Duplex und Pause. Einzelne Pakete können trotz falscher Interpretation ankommen, während Status oder Flusskontrolle abweichen.

```bash
ip -br link
ethtool eth0
ip -s link show dev eth0
```

![Gleiche Symbolrate bei unterschiedlicher Auslegung des Inband-Steuerworts](/assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp)

## Beide Enden dokumentieren

Bausteine, Modi, Inband-Einstellungen und Ergebnis der Partneraushandlung erfassen. Bei unterstützten Linkwechseln MAC- und PHY-Status sowie Zähler vergleichen. Die ethtool-Ausgabe eines Ports ist nur ein Messpunkt; die interne PCS-Konfiguration separat prüfen.

Unterstützt der Treiber `ethtool -S eth0`, die Zähler vor und nach einem bekannten Linkwechsel sichern und die Differenzen vergleichen. Die Namen sind treiberspezifisch. Vor der Fehlerzuordnung klären, ob der Zähler vom MAC, PCS oder PHY stammt.

## Quellen und weiterführende Lektüre

- [Linux · PHY Abstraction Layer](https://docs.kernel.org/networking/phy.html)
- [Linux · phylink](https://docs.kernel.org/networking/sfp-phylink.html)
- [Rockchip GMAC-Moduskonfiguration: RGMII, RMII, SGMII und QSGMII](/de/articles/065-rockchip-gmac-mode-configuration/)
