---
title: 'Routement DDR RK3588 : correspondance longueur et délai'
description: 'Routement de DDR RK3588 : correspondance longueur/délai. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'Routement de DDR RK3588 : correspondance longueur/délai. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-ddr-pcb-routing
slug: rk3588-ddr-pcb-routing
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
image: /assets/rk3588-hardware-series/rk3588-en-p262.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# Routement DDR RK3588 : correspondance longueur et délai

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §3.4.3

## Choisissez les règles pour le cumul {#choose-rules-for-the-stackup}

L'IDH à dix couches est préféré et utilisé pour LPDDR5. Les signaux de la couche interne utilisent une correspondance de longueur; huit couches à travers le trou LPDDR4/4X nécessite une correspondance de délai car les surfaces, les couches internes, les vias et la propagation du paquet diffèrent. 16ps n'est pas 16mil; la conversion dépend du matériau. Enregistrez ensemble les versions de firmwares de modèles, de mémoire et de DDR.

## Encoder les contraintes de groupe par octet {#encode-byte-group-constraints}

LPDDR5 tableau 3-13 donne DQ/DM à DQS/WCLK dans un octet ≤25mil, adresse/témoin à CLK ≤40mil et intra-pair ≤5mil. Le tableau 3-16 de LPDDR4X à huit couches donne à la place ≤16ps dans l'octet et ≤1ps dans une paire. Valider les journaux d'entraînement, la contrainte de fréquence cible, la température et le démarrage à froid répété; un démarrage n'établit pas de marge.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Impédance de LPDDR5 DQ/DM | 40Ω ±10% |
| Adresse/contrôle LPDDR5 | 40–50Ω ±10% |
| Cible différentielle LPDDR5 | 80-100%; retour de la source 90-100% |
| Interchangement d'octets 8 couches LPDDR4X | ≤16ps |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Routement de DDR RK3588 : correspondance longueur et délai · 3-131](/assets/rk3588-hardware-series/rk3588-en-p262.webp)](/assets/rk3588-hardware-series/rk3588-en-p262.webp)

Original anglais · PDF 262 · 3-131

[![Routement RDR RK3588 : correspondance longueur et délai · tableau:3-13](/assets/rk3588-hardware-series/rk3588-en-p260.webp)](/assets/rk3588-hardware-series/rk3588-en-p260.webp)

Original anglais · PDF 260 · tableau:3-13

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [Circuits de DDR RK3588: LPDDR4/4X/5 et capacité](/fr/articles/rk3588-ddr-circuit-design/)
- [RK3588 eMMC: horloge, pull-ups et strobe](/fr/articles/rk3588-emmc-hardware-design/)
