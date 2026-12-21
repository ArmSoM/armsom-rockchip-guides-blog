---
title: 'RK3588 HDMI RX: capture des niveaux d''entrée, CEC et DDC'
description: 'RK3588 HDMI RX: capture des niveaux d''entrée, CEC et DDC. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'RK3588 HDMI RX: capture des niveaux d''entrée, CEC et DDC. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-hdmi-rx-hardware-design
slug: rk3588-hdmi-rx-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p133.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 HDMI RX: capture des niveaux d'entrée, CEC et DDC

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.3.4.4; §3.4.7

## RX n'est pas câblé vers l'arrière {#rx-is-not-tx-wired-backwards}

Le tableau 2-24 utilise 2.2. dans les données RX/heure et 200. Le HPD est conduit du récepteur vers la source par le circuit MOS de référence. Ne copiez pas les réseaux de couplage et de biais TX dans le récepteur. Confirmez d'abord la direction, la résistance de référence et les fournitures.

## Vérifier les fuites pendant l'arrêt {#check-leakage-while-powered-off}

HDMI DDC utilise 5V mais RK3588 IO ne tolère pas 5V; conserver la conversion de niveau. La CEC a besoin d'être isolée, avec une résistance de référence RX de 56k. Essai source-aliment/fuite de réception non motorisée, HPD, lecture EDID, format de capture cible et stabilité du câble.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Série RX / REXT | 2.2Ω / 200Ω ±1% |
| Référence CCE RX | 56kΩ |
| Différence / longueur | 100 χ 10 % / < 6 po |
| Interchangement de données d'horloge | <480mil |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 HDMI RX: saisie des niveaux d'entrée, CEC et DDC · 2-131](/assets/rk3588-hardware-series/rk3588-en-p133.webp)](/assets/rk3588-hardware-series/rk3588-en-p133.webp)

Original anglais · PDF 133 · 2-131

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [Caméralogies RK3588: CSI, D/C PHY et CIF](/fr/articles/rk3588-camera-hardware-design/)
- [RK3588 HDMI TX: FRL, TMDS et circuits de compatibilité](/fr/articles/rk3588-hdmi-tx-hardware-design/)
