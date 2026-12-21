---
title: 'RK3588 et RK806: arbres à puissance PMI simple et double'
description: 'RK3588 et RK806 : arbres à puissance PMIC simples et doubles. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'RK3588 et RK806 : arbres à puissance PMIC simples et doubles. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-rk806-pmic-design
slug: rk3588-rk806-pmic-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p80.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 et RK806: arbres à puissance PMI simple et double

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.2.3–2.2.5

## Sélectionnez la référence complète {#select-the-complete-reference}

Les deux éléments RK806-2 et RK806-1 plus les fournitures externes sont des architectures distinctes, et non un design avec une seule puce enlevée. Migrer l'allocation de sortie, les valeurs par défaut, le séquençage, le bus de commande, dormir et se remettre ensemble. L'entrée de la PPIC 2.7–5.5V n'est pas une spécification d'entrée de la carte ArmSoM.

## Synchronisation et mise en page {#synchronization-and-layout}

EXT_EN attribue maître/esclave; SYNC/SYNC_CLK synchronise le double design, avec VDC/PWRON/RESET connecté comme indiqué. Un seul PICM utilise le mode maître avec SYNC/SYNC_CLK ouvert. Prioriser les voies à courant élevé et les boucles de condensateur au sol tout en gérant la concentration de chaleur. Le courant maximal n'est pas une valeur continue à chaque température.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Entrée RK806 | 2.7–5.5V |
| Forfait | 7×7mm QFN68 |
| Double référence | RK806-2 |
| Référence unique | RK806-1 + fournitures externes |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 et RK806: arbres à puissance PMIC simples et doubles · 2-60](/assets/rk3588-hardware-series/rk3588-en-p80.webp)](/assets/rk3588-hardware-series/rk3588-en-p80.webp)

Original anglais · PDF 80 · 2-60

[![RK3588 et RK806: arbres à puissance PMIC simples et doubles · 2-63](/assets/rk3588-hardware-series/rk3588-en-p83.webp)](/assets/rk3588-hardware-series/rk3588-en-p83.webp)

Original anglais · PDF 83 · 2-63

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [Séquençage de la puissance RK3588: RESETn et S0/S3](/fr/articles/rk3588-power-sequencing-design/)
- [Circuits de DDR RK3588: LPDDR4/4X/5 et capacité](/fr/articles/rk3588-ddr-circuit-design/)
