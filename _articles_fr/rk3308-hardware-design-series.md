---
title: Série de conception matérielle RK3308
description: Série de conception matérielle RK3308. Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
excerpt: Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
translation_key: rk3308-hardware-design-series
slug: rk3308-hardware-design-series
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- P2pro
tags:
- RK3308
- conception matérielle
- ArmSoM
image: /assets/rk3308-hardware-series/rk3308-cn-p17.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Série de conception matérielle RK3308

Basé sur le guide de conception de matériel RK3308 V1.0 (2018-09-14), avec la note de compatibilité 2023 V1.1 utilisée pour identifier les limites des variantes. P2 Pro utilise RK3308B-S; la référence historique ne remplace pas sa conception de carte. Cet article n'est pas une traduction page par page. Les valeurs de source ne sont pas des mesures ArmSoM. Vérifiez les interfaces réelles, SDK/BSP, noyau et firmware pour la révision du tableau.

## Lecture par étape de conception {#read-by-design-stage}

- [Support et stockage RK3308: horloges, FLASH_SEL et récupération](/fr/articles/rk3308-clock-boot-storage-design/) · §2.1; §2.4.1; §2.4.6-2.4.7
- [RK3308 puissance et DDR: rails, variantes de veille et S](/fr/articles/rk3308-power-ddr-hardware-design/) · §2.1.6; §2.2; compatibilité V1.1
- [Rayons de microphone RK3308 : analogique, I2S, PDM et loopback](/fr/articles/rk3308-audio-array-hardware-design/) · §2.3
- [Périphériques RK3308: USB, RMII, affichage et débogage](/fr/articles/rk3308-usb-network-peripheral-design/) · §2.4; compatibilité V1.1 §7
- [RK3308 thermique, ESD et examen de la production](/fr/articles/rk3308-thermal-esd-production-design/) · §3–6

## Produits ArmSoM et documentation {#armsom-products-and-documentation}

- [ArmSoM P2 Pro](https://www.armsom.org/product-page/p2pro) · [P2 Pro Docs](https://docs.armsom.org/armsom-p2pro)
