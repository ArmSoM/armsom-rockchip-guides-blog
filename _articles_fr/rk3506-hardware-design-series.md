---
title: Série de conception matérielle RK3506
description: Série de conception matérielle RK3506. Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
excerpt: Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
translation_key: rk3506-hardware-design-series
slug: rk3506-hardware-design-series
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK3506
- conception matérielle
- ArmSoM
image: /assets/rk3506-hardware-series/rk3506-cn-p20.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Série de conception matérielle RK3506

Basé sur le guide de conception du matériel RK3506 V1.0 (2024-09), couvrant les catégories G2 et B/J. Vérifier les paquets, la mémoire, les rails et les broches par variante et les interfaces CM1/Forge1 par rapport à la documentation de la carte. Il s'agit d'un article de sujet d'ingénierie, pas d'une traduction page par page complète. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM. Valider le SDK/BSP, le noyau et le firmware.

## Lecture par étape de conception {#read-by-design-stage}

- [Système minimal RK3506: horloges, réinitialisation et récupération](/fr/articles/rk3506-clock-boot-reset-design/) · §2.1.1-2.1.5; §2.3.2; §3.3.1
- [Domaines de puissance RK3506: G2, B/J et limites de la carte porteuse](/fr/articles/rk3506-power-domains-design/) · §1.2; §2.1.9; §2.2; §3.3.2
- [RK3506 DDR, eMMC et FSPI: circuits et routage](/fr/articles/rk3506-ddr-storage-hardware-design/) · §2.1.6–2.1.8; §3.3.9–3.3.12
- [RK3506 affichage, USB et RM_IO attribution](/fr/articles/rk3506-display-usb-io-design/) · §2.3.4-2.3.6; §3.3.3-3.3.4; §3.3.11
- [RK3506 conception audio: SAI, PDM, ASRC et DSM](/fr/articles/rk3506-audio-hardware-design/) · §2.3.7; §3.3.13
- [Interfaces industrielles RK3506: RMII, FlexBus, DSMC et commandes](/fr/articles/rk3506-industrial-bus-hardware-design/) · §2.3.8-2.3.17; §3.3.5-3.3.7
- [RK3506 thermique, ESD et examen de la production](/fr/articles/rk3506-thermal-esd-production-design/) · §3.1-3.2; §4-7

## Produits ArmSoM et documentation {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1) · [CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1) · [Forge1 Docs](https://docs.armsom.org/armsom-forge1)
