---
title: 'Matériel Ethernet RK3588: GCAC, PHY et direction de l''horloge'
description: 'Matériel Ethernet RK3588 : GCAC, PHY et direction de l''horloge. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'Matériel Ethernet RK3588 : GCAC, PHY et direction de l''horloge. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-gmac-hardware-design
slug: rk3588-gmac-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p171.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# Matériel Ethernet RK3588: GCAC, PHY et direction de l'horloge

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.3.10; §3.4.19

## Choisissez les niveaux et la source d'horloge {#choose-levels-and-clock-source}

Deux GCAC se connectent à des PHY RGMII/RMII externes. GMAC0 utilise VCCIO3 uniquement à 1.8V; GMAC1 utilise VCCIO5 uniquement à 1.8V/3.3V tout en conservant l'alimentation fixe 1.8V. La configuration d'entrée/sortie RMII 50MHz doit être d'accord entre MAC et PHY pour éviter deux pilotes.

## Valider séparément le délai et la résiliation {#validate-delay-and-termination-separately}

Réserve 0.- sur TX au SoC, utilisez 22.- sur RX au PHY et 1,5 à 1,8k.--MDIO. Examiner ensemble le délai interne PHY, le retard PCB et la configuration BSP pour éviter une double compensation. Vitesses d'essai, trafic bidirectionnel soutenu, erreurs et récupération de remise à zéro. RGMII n'est pas le port à paires tordues et ne peut pas se connecter directement à RJ45.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Impédance RGMII | 50-±10% à une seule extrémité |
| Groupe TX/RX à horloge | <120mil |
| Longueur du tracé | <5in |
| Déploiement de MDIO | 1.5–1.8kΩ |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Matériel Ethernet RK3588: GCAC, PHY et direction de l'horloge · 2-175](/assets/rk3588-hardware-series/rk3588-en-p171.webp)](/assets/rk3588-hardware-series/rk3588-en-p171.webp)

Original anglais · PDF 171 · 2-175

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [Matériel audio RK3588: tableaux I2S, PDM et microphone](/fr/articles/rk3588-audio-hardware-design/)
- [RK3588 GPIO et SARADC : domaines et entrées de boutons](/fr/articles/rk3588-gpio-saradc-hardware/)
