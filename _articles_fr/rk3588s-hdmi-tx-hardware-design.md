---
title: 'RK3588S HDMI TX: FRL, TMDS et circuits de compatibilité'
description: 'RK3588S HDMI TX: FRL, TMDS et circuits de compatibilité. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'RK3588S HDMI TX: FRL, TMDS et circuits de compatibilité. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-hdmi-tx-hardware-design
slug: rk3588s-hdmi-tx-hardware-design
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
image: /assets/localized/figures/en/7d46f292ae2b09098913.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S HDMI TX: FRL, TMDS et circuits de compatibilité

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §2.3.8.1; §3.4.6

## FRL et TMDS ont besoin de différents états de circuit {#frl-and-tmds-need-different-circuit-states}

HDMI2.1 utilise FRL, tandis que la compatibilité avec HDMI2.0 et les utilisations antérieures TMDS. La référence a un couplage 220nF et un biais commuté; TMDS utilise 590. Comportement hors état et matière de capacité parasitaire. Une image de travail ne justifie pas l'élimination des circuits de contrôle. Les PHYs HDMI/eDP partagés limitent également l'utilisation simultanée.

## Valider les voies de commande et de vitesse {#validate-control-and-high-speed-paths}

REXT est de 8,2 k. DDC nécessite une traduction 5V; la référence TX CEC utilise 27k. La broche de connexion 18 doit être 4.8–5.3V. HDMI2.1 La capacité ESD ne doit pas dépasser 0,2pF. Testez la connexion à chaud, la connexion hors tension et plusieurs écrans/câbles. Les notes historiques non prises en compte décrivent cette version source, et non toutes les BSP actuelles.

## 590. , contre 499. , restent en suspens {#590ω-versus-499ω-remains-unresolved}

Le texte du TMDS à la page 108 et la mise en page à la page 220 précisent 590. Ne les réconciliez pas silencieusement. Confirmez le schéma de référence, la configuration PHY et les directives du fournisseur avant de publier le BOM. Il y a un HDMI/eDP Combo; les étiquettes TX1 résiduelles ne créent pas de deuxième interface.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Raccordement TX/référence de biais | 220nF; 590.0 (PDF108/220) vs 499.0 (PDF114) |
| REXT | 8.2kΩ ±1% |
| Différence/longueur des PCB | 100 χ 10 % / < 4 po |
| Vias / airgap | Préférez non vias / ≥7× largeur de trace |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S HDMI TX: FRL, TMDS et circuits de compatibilité · 2-112](/assets/localized/figures/en/7d46f292ae2b09098913.webp)](/assets/localized/figures/en/7d46f292ae2b09098913.webp)

Original chinois · PDF 108 · 2-112

[![RK3588S HDMI TX: FRL, TMDS et circuits de compatibilité · 2-119](/assets/localized/figures/en/162a13751e943b77b4ef.webp)](/assets/localized/figures/en/162a13751e943b77b4ef.webp)

Original chinois · PDF 112 · 2-119

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S versus RK3588S2: PHYs de la caméra et compatibilité](/fr/articles/rk3588s-rk3588s2-hardware-differences/)
- [RK3588S MIPI affiche : intégration D-PHY, C-PHY et panneau](/fr/articles/rk3588s-mipi-display-hardware/)
