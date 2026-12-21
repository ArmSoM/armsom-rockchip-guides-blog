---
title: 'RK3588 HDMI TX: FRL, TMDS et circuits de compatibilité'
description: 'RK3588 HDMI TX: FRL, TMDS et circuits de compatibilité. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'RK3588 HDMI TX: FRL, TMDS et circuits de compatibilité. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-hdmi-tx-hardware-design
slug: rk3588-hdmi-tx-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p138.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 HDMI TX: FRL, TMDS et circuits de compatibilité

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.3.8.1; §3.4.8

## FRL et TMDS ont besoin de différents états de circuit {#frl-and-tmds-need-different-circuit-states}

HDMI2.1 utilise FRL, tandis que la compatibilité avec HDMI2.0 et les utilisations antérieures TMDS. La référence a un couplage 220nF et un biais commuté; TMDS utilise 590. Comportement hors état et matière de capacité parasitaire. Une image de travail ne justifie pas l'élimination des circuits de contrôle. Les PHYs HDMI/eDP partagés limitent également l'utilisation simultanée.

## Valider les voies de commande et de vitesse {#validate-control-and-high-speed-paths}

REXT est de 8,2 k. DDC nécessite une traduction 5V; la référence TX CEC utilise 27k. La broche de connexion 18 doit être 4.8–5.3V. HDMI2.1 La capacité ESD ne doit pas dépasser 0,2pF. Testez la connexion à chaud, la connexion hors tension et plusieurs écrans/câbles. Les notes historiques non prises en compte décrivent cette version source, et non toutes les BSP actuelles.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Raccordement TX/référence de biais | - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - |
| REXT | 8.2kΩ ±1% |
| Différence/longueur des PCB | 100 χ 10 % / < 4 po |
| Vias / airgap | Préférez non vias / ≥7× largeur de trace |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 HDMI TX: FRL, TMDS et circuits de compatibilité · 2-139](/assets/rk3588-hardware-series/rk3588-en-p138.webp)](/assets/rk3588-hardware-series/rk3588-en-p138.webp)

Original anglais · PDF 138 · 2-139

[![RK3588 HDMI TX: FRL, TMDS et circuits de compatibilité · 2-150](/assets/rk3588-hardware-series/rk3588-en-p144.webp)](/assets/rk3588-hardware-series/rk3588-en-p144.webp)

Original anglais · PDF 144 · 2-150

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 HDMI RX: capture des niveaux d'entrée, CEC et DDC](/fr/articles/rk3588-hdmi-rx-hardware-design/)
- [RK3588 MIPI affiche : intégration D-PHY, C-PHY et panneau](/fr/articles/rk3588-mipi-display-hardware/)
