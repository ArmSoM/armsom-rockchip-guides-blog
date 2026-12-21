---
title: 'Circuits DDR RK3588: LPDDR4/4X/5 et capacité'
description: 'Circuits DDR RK3588: LPDDR4/4X/5 et capacité. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'Circuits DDR RK3588: LPDDR4/4X/5 et capacité. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-ddr-circuit-design
slug: rk3588-ddr-circuit-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p40.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# Circuits DDR RK3588: LPDDR4/4X/5 et capacité

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.1.7

## Sélectionner la capacité et le modèle ensemble {#select-capacity-and-template-together}

V1.3 décrit quatre canaux 16 bits formant 64 bits, jusqu'à 8GB par canal et au total 32GB. Les capacités schématiques 32 bits CH0/CH1 ne peuvent pas utiliser des capacités inégales telles que 4GB+2GB. Ceci est la portée de la version guide, pas une déclaration sur d'autres variantes ou plus tard BSP. Confirmez la partie mémoire, le paquetage, le firmware et le modèle comme un ensemble.

## La tension et la cartographie ne sont pas des changements d'étiquette {#voltage-and-mapping-are-not-label-changes}

Deux appareils 32 bits utilisent le DQ/CA point à point. Le modèle compatible correspond à R3811 et omet R3808 pour LPDDR4, ce qui inverse pour LPDDR4X. Ces concepteurs appartiennent au modèle source; vérifier les filets sur un autre schéma. LPDDR5 a besoin de ses propres WCK, cartographie et fournitures. AIM7/LM7 intègre DDR, le transfert de porte-avions à la puissance d'entrée, les interfaces et le refroidissement.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| V1.3 bus | 4×16bit =64bit |
| V1.3 adresse | 8GB/canal; 32GB total |
| CH0 / CH1 | Capacité égale |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Circuits de DDR RK3588: LPDDR4/4X/5 et capacité · 2-12](/assets/rk3588-hardware-series/rk3588-en-p40.webp)](/assets/rk3588-hardware-series/rk3588-en-p40.webp)

Original anglais · PDF 40 · 2-12

[![Circuits DDR RK3588: LPDDR4/4X/5 et capacité · 2-18](/assets/rk3588-hardware-series/rk3588-en-p43.webp)](/assets/rk3588-hardware-series/rk3588-en-p43.webp)

Original anglais · PDF 43 · 2-18

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 et RK806: arbres à puissance PMI simple et double](/fr/articles/rk3588-rk806-pmic-design/)
- [Renvoi de DDR RK3588 : correspondance longueur/délai](/fr/articles/rk3588-ddr-pcb-routing/)
