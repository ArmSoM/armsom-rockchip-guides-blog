---
title: Pourquoi un ping peut-il passer malgré une confusion entre SGMII et 1000BASE-X ?
description: Examiner le segment série entre MAC et PHY et le sens des informations échangées dans la bande.
excerpt: Examiner le segment série entre MAC et PHY et le sens des informations échangées dans la bande.
translation_key: sgmii-1000base-x-inband-status
slug: sgmii-1000base-x-inband-status
lang: fr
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
social_image_alt: Même cadence série, interprétations différentes du mot de contrôle aux extrémités
---

## Dessiner le segment étudié

Le trajet peut réunir MAC du SoC, PCS, PHY externe et câble. Repérer le segment série sur le schéma. Les deux modes gigabit peuvent employer 1,25 GBd et le codage 8b/10b. Un lien cuivre annoncé à 1 Gbit/s ne détermine pas le mode côté hôte.

## Comparer le mot de contrôle

SGMII transmet au MAC l’état du lien, la vitesse et le duplex du PHY. En 1000BASE-X, les champs de négociation ont d’autres significations, notamment les capacités de duplex et de pause. Certains paquets peuvent passer alors que l’état ou le contrôle de flux est mal interprété.

```bash
ip -br link
ethtool eth0
ip -s link show dev eth0
```

![Même cadence série, interprétations différentes du mot de contrôle aux extrémités](/assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp)

## Relever les deux extrémités

Consigner composants, modes, configuration dans la bande et négociation du partenaire. Lors d’une transition prise en charge, comparer états et compteurs du MAC et du PHY. Un relevé ethtool sur un seul port ne suffit pas à documenter le PCS interne.

Si le pilote le permet, relevez les compteurs avec `ethtool -S eth0` avant et après une transition connue du lien. Comparez les écarts. Les noms dépendent du pilote : identifiez le bloc concerné, MAC, PCS ou PHY, avant de localiser l’erreur.

## Sources et lectures complémentaires

- [Linux · PHY Abstraction Layer](https://docs.kernel.org/networking/phy.html)
- [Linux · phylink](https://docs.kernel.org/networking/sfp-phylink.html)
- [Configuration du mode Rockchip GMAC : RGMII, RMII, SGMII et QSGMII](/fr/articles/065-rockchip-gmac-mode-configuration/)
