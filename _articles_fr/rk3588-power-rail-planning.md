---
title: 'rails RK3588: exigences de démarrage et PHY non utilisés'
description: 'rails RK3588: exigences de démarrage et PHYs inutilisés. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'rails RK3588: exigences de démarrage et PHYs inutilisés. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-power-rail-planning
slug: rk3588-power-rail-planning
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- conception matérielle
- AIM7
- Sige7
- LM7
image: /assets/rk3588-hardware-series/rk3588-en-p68.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# rails RK3588: exigences de démarrage et PHY non utilisés

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.2.1; §2.2.2

## Les fonctions non utilisées n'impliquent pas de rails amovibles {#unused-functions-do-not-imply-removable-rails}

Le tableau 2-9 exige des fournitures initiales pour les CPU, les GPU, les NPU, les VDENC, les DDR, les PMU, les SARADC, les OTP, les EMMCIO, les VCCIO2, les USB2 PHY et les TYPEC0. Enregistrement de démarrage, de course, de sommeil, de charge, d'ondulation et de découplage par rail. La réduction de puissance du logiciel ne dispense pas les exigences initiales d'approvisionnement.

## Vérifiez le PHY particulier {#check-the-particular-phy}

Si l'un ou l'autre des ports PCIe3.0 est utilisé, les deux ports nécessitent 0.75V et 1.8V. Les règles PCIe2.0 Combo-PHY ne sont pas interchangeables. La section MIPI CSI nomme de façon incohérente 0V75 et une entrée de courant de pointe 0V9. Ceci reste un problème de source : résoudre le problème en fonction des schémas et des spécifications au lieu de deviner une tension.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| PCIe3.0 ondulation analogique | 0.75V: <20mV; 1.8V: <50mV |
| PCIe2.0 ondulation analogique | 0.85V: <20mV; 1.8V: <50mV |
| PCIe3.0 un port actif | Les deux ports sont alimentés |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![rails RK3588: exigences de démarrage et PHYs inutilisés · 2-49](/assets/rk3588-hardware-series/rk3588-en-p68.webp)](/assets/rk3588-hardware-series/rk3588-en-p68.webp)

Original anglais · PDF 68 · 2-49

[![rails RK3588: exigences de démarrage et PHYs inutilisés · 2-51](/assets/rk3588-hardware-series/rk3588-en-p70.webp)](/assets/rk3588-hardware-series/rk3588-en-p70.webp)

Original anglais · PDF 70 · 2-51

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [Botte et récupération RK3588 : Maskrom, JTAG et UART](/fr/articles/rk3588-boot-debug-hardware/)
- [Séquençage de la puissance RK3588: RESETn et S0/S3](/fr/articles/rk3588-power-sequencing-design/)
