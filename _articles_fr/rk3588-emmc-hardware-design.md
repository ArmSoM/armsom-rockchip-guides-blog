---
title: 'RK3588 eMMC: horloge, pull-ups et strobe'
description: 'RK3588 eMMC: horloge, pull-ups et strobe. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'RK3588 eMMC: horloge, pull-ups et strobe. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-emmc-hardware-design
slug: rk3588-emmc-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p45.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 eMMC: horloge, pull-ups et strobe

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.1.8; §3.4.14

## Appliquer la connexion V1.3 horloge {#apply-the-v13-clock-connection}

Tableau 2-5 Places 0. - en CLK à RK3588 et 10pF au sol à eMMC. D0 et CMD utilisent des pull-ups externes de 10k. Strobe obtient 0.--0 sur l'appareil et un retirage réservé de 47k.--. Ne pas appliquer un modèle à tous les signaux; l'emplacement des composants est important.

## Valider les fournitures et le mode {#validate-supplies-and-mode}

EMMCIO et le dispositif à double alimentation sont des préoccupations différentes; vérifier le séquençage du dispositif pour la partie exacte. Vérifiez les listes de support et les versions Loader/BSP, puis testez le mode cible, le démarrage à froid, les transferts soutenus et la récupération de perte de puissance. AIM7/LM7 eMMC est sur le module; le remplacement ou l'accès externe doit suivre la documentation du module, et non l'inférence d'un dessin SoC.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| CLK | 0.0 à SoC; 10pF à eMMC |
| D0 / CMD | 10k-. Décollage |
| Strobe | 0.0 à eMMC; réserve 47k. |
| Impédance/longueur des PCB | 50-±10%/ <3.5in |
| Interchangement de données d'horloge | <120mil |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 eMMC: horloge, pull-ups et strobe · 2-21](/assets/rk3588-hardware-series/rk3588-en-p45.webp)](/assets/rk3588-hardware-series/rk3588-en-p45.webp)

Original anglais · PDF 45 · 2-21

[![RK3588 eMMC: horloge, pull-ups et strobe · 2-22](/assets/rk3588-hardware-series/rk3588-en-p46.webp)](/assets/rk3588-hardware-series/rk3588-en-p46.webp)

Original anglais · PDF 46 · 2-22

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [Renvoi de DDR RK3588 : correspondance longueur/délai](/fr/articles/rk3588-ddr-pcb-routing/)
- [RK3588 Flash FSPI: démarrage, alimentation et correspondance](/fr/articles/rk3588-fspi-boot-hardware/)
