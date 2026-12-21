---
title: 'Séquence de puissance RK3588: RESETn et S0/S3'
description: 'Séquence de puissance RK3588: RESETn et S0/S3. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'Séquence de puissance RK3588: RESETn et S0/S3. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-power-sequencing-design
slug: rk3588-power-sequencing-design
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
image: /assets/localized/figures/en/f72c6f61806e02f034c7.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# Séquence de puissance RK3588: RESETn et S0/S3

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.1.103; §2.2.1.2-2.2.1.3

## Les séquences explicites sont prioritaires {#explicit-sequences-take-priority}

Un principe de première tension inférieure ne remplace pas les ordres explicites tels que MIPI_D/C_PHY_VDD → 1.8V → 1.2V. Utilisez l'arbre de puissance particulier, pas le tri numérique. Relâchez RESETn ≥1ms après la stabilisation du rail final tout en répondant aux exigences périphériques partagées. À l'arrêt, affirmer RESETn avant de retirer les fournitures.

## Essai de sommeil et de puissance arrière {#test-sleep-and-back-powering}

Les broches 1.8V fixes et les broches à tension sélectionnable d'un domaine doivent appartenir à S0 ou aux deux S3. Mesurez le démarrage à froid, la réinitialisation à chaud, le sommeil et l'arrêt, en vérifiant la puissance arrière depuis USB, HDMI et les contrôleurs externes. Les porteurs de modules suivent l'entrée du module et permettent les exigences plutôt que de recréer les fournitures internes de SoC.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Réinitialiser la publication | ≥1ms après stabilisation du rail final |
| Puissance réduite | RESETn faible → fournitures hors |
| Référence du Département de l ' information et de la coordination | DMV → 1.8V → 1.2V |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Séquence de puissance RK3588: RESETn et S0/S3 · 2-61](/assets/localized/figures/en/f72c6f61806e02f034c7.webp)](/assets/localized/figures/en/f72c6f61806e02f034c7.webp)

Original anglais · PDF 81 · 2-61

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [Râles RK3588: exigences de démarrage et PHYs inutilisés](/fr/articles/rk3588-power-rail-planning/)
- [RK3588 et RK806: arbres à puissance PMI simple et double](/fr/articles/rk3588-rk806-pmic-design/)
