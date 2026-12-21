---
title: RK3588 UART, SPI, CAN, I2C et PWM
description: L'allocation de RK3588 UART, SPI, CAN, I2C et PWM. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.
excerpt: L'allocation de RK3588 UART, SPI, CAN, I2C et PWM. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.
translation_key: rk3588-serial-control-hardware
slug: rk3588-serial-control-hardware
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
image: /assets/rk3588-hardware-series/rk3588-en-p177.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 UART, SPI, CAN, I2C et PWM

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §2.3.11–2.3.15

## Ne mélangez pas les groupes de mux {#do-not-mix-mux-groups}

Les emplacements M0/M1/M2 pour UART, SPI, CAN et I2C sont des choix de choix, et non des contrôleurs indépendants supplémentaires. Sélectionnez un groupe de signaux supporté et vérifiez son domaine d'alimentation. SPI2 est assigné au PICM par défaut et ne devrait pas être réutilisé de façon occasionnelle. CAN nécessite un émetteur-récepteur externe; SoC TX/RX ne sont pas des fils différentiels de bus.

## Vérifier les protocoles séparément des tables de broches {#verify-protocols-separately-from-pin-tables}

I2C utilise une traction de référence de 2,2k-.Ajustée pour le chargement et la tension du bus; HDMI DDC est dédié. V1.3 décrit CAN2.0B à 1Mbps, et non une revendication CAN FD. Son tableau I2C comprend des noms PMUIO3/4/5/6 incompatibles avec le tableau de domaines. Résolvez-les en fonction du TRM réel et du schéma avant la configuration de la broche.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| UART / SPI général | 10 / 5 contrôleurs |
| Portée de la source | 3 contrôleurs; CAN2.0B; 1Mbps |
| Référence I2C | Jusqu'à 400Kbit/s; attraction de 2,2k |
| Nombre de sources de MIP | 4 contrôleurs ×4 canaux |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 UART, SPI, CAN, I2C et PWM répartition · tableau:2-50](/assets/rk3588-hardware-series/rk3588-en-p177.webp)](/assets/rk3588-hardware-series/rk3588-en-p177.webp)

Original anglais · PDF 177 · tableau:2-50

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 GPIO et SARADC : domaines et entrées de boutons](/fr/articles/rk3588-gpio-saradc-hardware/)
- [RK3588 empilement et ventilateur: HDI versus trou traversant](/fr/articles/rk3588-pcb-stackup-fanout/)
