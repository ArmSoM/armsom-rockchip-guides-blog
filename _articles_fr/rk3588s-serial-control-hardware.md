---
title: RK3588S UART, SPI, CAN, I2C et PWM
description: L'allocation de RK3588S UART, SPI, CAN, I2C et PWM. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.
excerpt: L'allocation de RK3588S UART, SPI, CAN, I2C et PWM. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.
translation_key: rk3588s-serial-control-hardware
slug: rk3588s-serial-control-hardware
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- CM7s
- Sige7s
tags:
- RK3588S
- conception matérielle
- CM7s
- Sige7s
image: /assets/localized/figures/en/9188ec454aa0b143771d.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S UART, SPI, CAN, I2C et PWM

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.3.11–2.3.15

## Ne mélangez pas les groupes de mux {#do-not-mix-mux-groups}

Les emplacements M0/M1/M2 pour UART, SPI, CAN et I2C sont des choix de choix, et non des contrôleurs indépendants supplémentaires. Sélectionnez un groupe de signaux supporté et vérifiez son domaine d'alimentation. SPI2 est assigné au PICM par défaut et ne devrait pas être réutilisé de façon occasionnelle. CAN nécessite un émetteur-récepteur externe; SoC TX/RX ne sont pas des fils différentiels de bus.

## Valider chaque protocole périphérique {#validate-each-peripheral-protocol}

La référence de traction I2C est de 2,2k. Les valeurs réelles dépendent de la charge et de la tension du bus. HDMI DDC est dédié. V1.2 spécifie CAN2.0B à 1Mbps, et non une revendication CAN FD. Vérifiez le contrôle de débit/baud UART, le mode SPI/choc, les bords I2C et les niveaux des émetteurs-récepteurs CAN, puis dormez et réinitialisez, en conservant les enregistrements de mesure.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| UART / SPI général | 10 / 5 contrôleurs |
| Portée de la source | 3 contrôleurs; CAN2.0B; 1Mbps |
| Référence I2C | Jusqu'à 400Kbit/s; attraction de 2,2k |
| Nombre de sources de MIP | 4 contrôleurs ×4 canaux |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S UART, SPI, CAN, I2C et PWM](/assets/localized/figures/en/9188ec454aa0b143771d.webp)](/assets/localized/figures/en/9188ec454aa0b143771d.webp)

Original chinois · PDF 145 · 2-147

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S GPIO et SARADC : domaines et entrées de boutons](/fr/articles/rk3588s-gpio-saradc-hardware/)
- [RK3588S empilement et ventilateur: HDI versus trou traversant](/fr/articles/rk3588s-pcb-stackup-fanout/)
