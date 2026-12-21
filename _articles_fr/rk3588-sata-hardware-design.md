---
title: 'RK3588 SATA: trois contrôleurs et PHYs partagés'
description: 'RK3588 SATA: trois contrôleurs et PHYs partagés. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'RK3588 SATA: trois contrôleurs et PHYs partagés. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-sata-hardware-design
slug: rk3588-sata-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p102.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 SATA: trois contrôleurs et PHYs partagés

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.3.5; §3.4.9

## Dessinez d'abord la matrice des mux {#draw-the-mux-matrix-first}

SATA0/1/2 utiliser PIPE_PHY0/1/2, partagé avec PCIe; PHY2 implique également USB3 HOST2. Le guide énumère 1,5/3/6Gbps et les multiplicateurs de port, pas trois ports SATA exposés sur chaque carte ArmSoM ou bande passante complète pour chaque appareil attaché. Sélectionnez les ports avant l'attribution du logiciel et du connecteur.

## Valider séparément les signaux et la puissance d'entraînement {#validate-signals-and-drive-power-separately}

La référence utilise 10nF dans TX et RX, de préférence 0201; ne pas copier les condensateurs PCIe. SATA_CP_DET, MP_SWITCH et CP_POD sont des ressources de contrôle partagées, donc la connexion à chaud nécessite une conception délibérée. Alimentation et essai du moteur courant spin-up externe; vérifier les écritures soutenues, les erreurs, la prise à chaud et la récupération de perte de puissance.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Raccord SATA | 10nF ±20%; TX et RX |
| Cible différentielle | 100 Μ ± 10 %; retour de la source 90 Μ ± 10 % |
| Longueur / intra-paire | <6po/ <6mil |
| Recommandé par comptage | Recommandé ≤2 |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 SATA: trois contrôleurs et PHYs partagés · 2-94](/assets/rk3588-hardware-series/rk3588-en-p102.webp)](/assets/rk3588-hardware-series/rk3588-en-p102.webp)

Original anglais · PDF 102 · 2-94

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 USB et Type-C: contrôleurs, PHYs et récupération](/fr/articles/rk3588-usb-typec-hardware-design/)
- [RK3588 PCIe: voies, horloges de référence et fournitures](/fr/articles/rk3588-pcie-hardware-design/)
