---
title: 'Affichages MIPI RK3588 : D-PHY, C-PHY et intégration de panneaux'
description: 'Affichages MIPI RK3588 : D-PHY, C-PHY et intégration de panneaux. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'Affichages MIPI RK3588 : D-PHY, C-PHY et intégration de panneaux. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-mipi-display-hardware
slug: rk3588-mipi-display-hardware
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
image: /assets/rk3588-hardware-series/rk3588-en-p147.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# Affichages MIPI RK3588 : D-PHY, C-PHY et intégration de panneaux

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.3.1.2; §3.4.12; §3.4.23

## Voies de conception et trios séparément {#design-lanes-and-trios-separately}

Les deux PHY Combo D/C fournissent quatre voies de données à deux fils dans D-PHY ou trois trios A/B/C dans C-PHY. Les deux modes doivent être D-PHY ou C-PHY, et non les modes mixtes. Vérifier le protocole du panneau, le nombre de voies/trio et le timing avant le câblage.

## Un panneau a besoin de plus que des données à grande vitesse {#a-panel-needs-more-than-high-speed-data}

Correspondez à la puissance du rétroéclairage, activez, réinitialisez, touchez I2C et interrompez les tensions et la séquence. Les impédances différentielles D-PHY et C-PHY à une seule extrémité nécessitent des règles distinctes en RDC. Valider l'initialisation du panneau sur le BSP réel, puis les transitions de luminosité, sommeil/éveil, interférences tactiles et affichage soutenu.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| D-PHY taux de source | 4.5Gbps/lane |
| Taux de source C-PHY | 5.7Gbps/trio |
| Impédance C-PHY | 50-±10% à une seule extrémité |
| C-PHY intra-trio / inter-trio | <6mil/ <100mil |
| Longueur C-PHY | <5in |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Affichages MIPI RK3588 : D-PHY, C-PHY et intégration de panneaux · 2-153](/assets/rk3588-hardware-series/rk3588-en-p147.webp)](/assets/rk3588-hardware-series/rk3588-en-p147.webp)

Original anglais · PDF 147 · 2-153

[![Affichages MIPI RK3588 : intégration D-PHY, C-PHY et panneau · 3-166](/assets/rk3588-hardware-series/rk3588-en-p285.webp)](/assets/rk3588-hardware-series/rk3588-en-p285.webp)

Original anglais · PDF 285 · 3-166

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 HDMI TX: FRL, TMDS et circuits de compatibilité](/fr/articles/rk3588-hdmi-tx-hardware-design/)
- [RK3588 DP et eDP: PHYs, AUX et couplages partagés](/fr/articles/rk3588-dp-edp-hardware-design/)
