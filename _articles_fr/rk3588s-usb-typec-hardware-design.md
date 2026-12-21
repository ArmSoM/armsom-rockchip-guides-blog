---
title: 'RK3588S USB et Type-C: contrôleurs, PHYs et récupération'
description: 'RK3588S USB et Type-C: contrôleurs, PHYs et récupération. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'RK3588S USB et Type-C: contrôleurs, PHYs et récupération. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-usb-typec-hardware-design
slug: rk3588s-usb-typec-hardware-design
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
image: /assets/localized/figures/en/566ee6e0b8c26ed6a786.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S USB et Type-C: contrôleurs, PHYs et récupération

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.3.4; §3.4.8-3.4.9

## Séparer les contrôleurs des ports {#separate-controllers-from-ports}

RK3588S possède un contrôleur USB3 OTG, un contrôleur USB3 HOST et deux contrôleurs USB2 HOST. Le USB3 HOST autonome ne possède pas de USB2 et doit être jumelé à un USB2 HOST pour un port complet. Préserver USB2 OTG0 télécharger et VBUSDET. Examiner l'allocation USB3/DP, à la fois les orientations de la prise et le contrôleur CC externe ensemble.

## Valider les rôles de puissance et le canal complet {#validate-power-roles-and-the-full-channel}

USB3 HOST2 partage des ressources avec SATA/PCIe; ne comptez pas les trois comme disponibles simultanément. Vérifiez les rôles source/puce VBUS, protection contre les pannes, connecteurs et câbles. Valider la récupération USB2, puis le dénombrement USB3, le transfert soutenu, la prise à chaud et les deux orientations Type-C. Les budgets de longueur de la carte porteuse comprennent le module et les connecteurs.

## Deux limites de capacité ESD {#two-esd-capacitance-limits}

Le texte du circuit à la page 90 spécifie ≤0.3pF, tandis que PCB page 221 spécifie ≤0.2pF. Conserver les limites de source visibles et utiliser le budget plus strict ≤0,2pF pour l'examen des composants, y compris les pads, les connecteurs et les parasites des dispositifs lors de la validation. Il ne s'agit pas d'une revendication selon laquelle une partie sélectionnée est déjà qualifiée.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| différentiel USB2 | 90- Μ ± 10 %; paire intra-UE < 20mil |
| différentiel USB3 | 90- α ± 10 %; paire intra < 6mil |
| Longueur USB3 / vias | <6po; recommandé ≤2 |
| Capacité ESD USB3 | ≤0,2 pF |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S USB et Type-C: contrôleurs, PHYs et récupération · 2-72](/assets/localized/figures/en/566ee6e0b8c26ed6a786.webp)](/assets/localized/figures/en/566ee6e0b8c26ed6a786.webp)

Original chinois · PDF 83 · 2-72

[![RK3588S USB et Type-C: contrôleurs, PHYs et récupération · 2-80](/assets/localized/figures/en/1ff5caab5b1bcd075086.webp)](/assets/localized/figures/en/1ff5caab5b1bcd075086.webp)

Original chinois · PDF 86 · 2-80

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S SDMMC et SDIO Wi-Fi: commutation de tension et protection](/fr/articles/rk3588s-sdmmc-sdio-wifi-design/)
- [RK3588S SATA: trois contrôleurs et PHYs partagés](/fr/articles/rk3588s-sata-hardware-design/)
