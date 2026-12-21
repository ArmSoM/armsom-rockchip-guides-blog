---
title: 'RK3588 PCIe: voies, horloges de référence et fournitures'
description: 'RK3588 PCIe: voies, horloges de référence et fournitures. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'RK3588 PCIe: voies, horloges de référence et fournitures. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-pcie-hardware-design
slug: rk3588-pcie-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p106.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 PCIe: voies, horloges de référence et fournitures

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.3.6; §2.2.2.16; §3.4.5–3.4.6

## La capacité de contrôleur n'est pas un comptage de port indépendant {#controller-capability-is-not-independent-port-count}

Cinq contrôleurs plantent sur deux PCIe3 PHYs et trois PCIe2 Combo PHYs avec des ressources partagées. Ne pas ajouter x4, x2 et toutes les largeurs x1 comme liens indépendants. PCIe3 REFCLK est un produit d'entrée seulement et doit être conforme à HCSL; PCIe2 REFCLK prend en charge les entrées/sorties et les sorties par défaut vers le paramètre. ROM ne démarre pas directement à partir d'un SSD PCIe.

## Examiner les broches de contrôle et la puissance {#review-control-pins-and-power}

PCIe2 CLKREQn/WAKEN nécessite des broches de fonction du même groupe Mx. PERSTn peut utiliser GPIO, mais sa fonction dédiée doit correspondre à ce groupe. Les contrôles standard des fentes sont 3.3V; traduire dans le domaine réel IO. Les deux ports PCIe3 ont besoin d'approvisionnement même si un seul est actif. Testez le dénombrement à froid, le taux cible, le sommeil et les longs transferts, pas seulement la présence de l'appareil.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Impédance des données PCIe | 85Ω ±10% |
| Impédance de la REFCLK | 100Ω ±10% |
| Raccord PCIe2 / PCIe3 | 100nF / 220nF; ±20% |
| Données / REFCLK intra-paire | <6mil/ <12mil |
| Longueur / vias | <6po/recommandé ≤2 |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 PCIe: voies, horloges de référence et fournitures · 2-96](/assets/rk3588-hardware-series/rk3588-en-p106.webp)](/assets/rk3588-hardware-series/rk3588-en-p106.webp)

Original anglais · PDF 106 · 2-96

[![RK3588 PCIe: voies, horloges de référence et fournitures · 2-99](/assets/rk3588-hardware-series/rk3588-en-p112.webp)](/assets/rk3588-hardware-series/rk3588-en-p112.webp)

Original anglais · PDF 112 · 2-99

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 SATA: trois contrôleurs et PHYs partagés](/fr/articles/rk3588-sata-hardware-design/)
- [Caméralogies RK3588: CSI, D/C PHY et CIF](/fr/articles/rk3588-camera-hardware-design/)
