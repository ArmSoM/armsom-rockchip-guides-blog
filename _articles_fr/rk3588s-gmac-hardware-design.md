---
title: 'Matériel Ethernet RK3588S: GCAC, PHY et direction de l''horloge'
description: 'Matériel Ethernet RK3588S : GCAC, PHY et direction de l''horloge. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'Matériel Ethernet RK3588S : GCAC, PHY et direction de l''horloge. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-gmac-hardware-design
slug: rk3588s-gmac-hardware-design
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
image: /assets/localized/figures/en/fa2416e5c1bf8ddcd498.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# Matériel Ethernet RK3588S: GCAC, PHY et direction de l'horloge

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.3.10; §3.4.17

## Un GMAC1, avec des contrôles de tension VCCIO5 {#one-gmac1-with-vccio5-voltage-checks}

RK3588S expose un GMAC1 pour une PHY RGMII/RMII externe. VCCIO5 W26 sélectionne 1.8V/3.3V; conservez l'alimentation auxiliaire fixe 1.8V à W25. Le libellé isolé de ETH0 dans la source n'indique pas un deuxième contrôleur. Correspondez au mode d'entrée/sortie 50MHz RMII à MAC et PHY pour éviter deux pilotes.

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

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![Matériel Ethernet RK3588S : GCAC, PHY et direction de l'horloge · 2-139](/assets/localized/figures/en/fa2416e5c1bf8ddcd498.webp)](/assets/localized/figures/en/fa2416e5c1bf8ddcd498.webp)

Original chinois · PDF 133 · 2-139

[![Matériel Ethernet RK3588S : GCAC, PHY et direction de l'horloge · 2-140](/assets/localized/figures/en/7dc3ee07d8e3751d65b6.webp)](/assets/localized/figures/en/7dc3ee07d8e3751d65b6.webp)

Original chinois · PDF 135 · 2-140

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [Matériel audio RK3588S: tableaux I2S, PDM et microphone](/fr/articles/rk3588s-audio-hardware-design/)
- [RK3588S GPIO et SARADC : domaines et entrées de boutons](/fr/articles/rk3588s-gpio-saradc-hardware/)
