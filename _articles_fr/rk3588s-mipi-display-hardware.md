---
title: 'Affichages MIPI RK3588S : D-PHY, C-PHY et intégration de panneaux'
description: 'Affichages MIPI RK3588S : D-PHY, C-PHY et intégration de panneaux. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'Affichages MIPI RK3588S : D-PHY, C-PHY et intégration de panneaux. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-mipi-display-hardware
slug: rk3588s-mipi-display-hardware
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
image: /assets/localized/figures/en/b61be9491fa540a07f51.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# Affichages MIPI RK3588S : D-PHY, C-PHY et intégration de panneaux

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.3.8.2; §3.4.10; §3.4.21

## Voies de conception et trios séparément {#design-lanes-and-trios-separately}

Les deux PHY Combo D/C fournissent quatre voies de données à deux fils dans D-PHY ou trois trios A/B/C dans C-PHY. Les deux modes doivent être D-PHY ou C-PHY, et non les modes mixtes. Vérifier le protocole du panneau, le nombre de voies/trio et le timing avant le câblage.

## Un panneau a besoin de plus que des données à grande vitesse {#a-panel-needs-more-than-high-speed-data}

Correspondez à la puissance du rétroéclairage, activez, réinitialisez, touchez I2C et interrompez les tensions et la séquence. Les impédances différentielles D-PHY et C-PHY à une seule extrémité nécessitent des règles distinctes en RDC. Valider l'initialisation du panneau sur le BSP réel, puis les transitions de luminosité, sommeil/éveil, interférences tactiles et affichage soutenu.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| D-PHY taux de source | 4.5Gbps/lane |
| Taux de source C-PHY | 5.7Gbps/trio |
| Impédance C-PHY | 50-±10% à une seule extrémité |
| C-PHY intra-trio / inter-trio | <6mil/ <100mil |
| Longueur C-PHY | <5in |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![Affichages MIPI RK3588S : intégration D-PHY, C-PHY et panneaux · 2-124](/assets/localized/figures/en/b61be9491fa540a07f51.webp)](/assets/localized/figures/en/b61be9491fa540a07f51.webp)

Original chinois · PDF 115 · 2-124

[![Affichages MIPI RK3588S : D-PHY, C-PHY et intégration de panneaux · 3-121](/assets/localized/figures/en/44c7e83c19c217171802.webp)](/assets/localized/figures/en/44c7e83c19c217171802.webp)

Original chinois · PDF 222 · 3-121

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S HDMI TX: FRL, TMDS et circuits de compatibilité](/fr/articles/rk3588s-hdmi-tx-hardware-design/)
- [RK3588S DP et eDP: PHYs, AUX et couplages partagés](/fr/articles/rk3588s-dp-edp-hardware-design/)
