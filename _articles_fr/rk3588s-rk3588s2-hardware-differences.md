---
title: 'RK3588S et RK3588S2 : points à vérifier avant une révision matérielle'
description: Lisez la note de différence V1.0 avec attention aux PHYs CSI RX, AN37/AN38 et à la cartographie logicielle plutôt que d'assumer la compatibilité d'entrée.
excerpt: Lisez la note de différence V1.0 avec attention aux PHYs CSI RX, AN37/AN38 et à la cartographie logicielle plutôt que d'assumer la compatibilité d'entrée.
translation_key: rk3588s-rk3588s2-hardware-differences
slug: rk3588s-rk3588s2-hardware-differences
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- CM7s
tags:
- Rockchip
- ArmSoM
- conception matérielle
image: /assets/hardware-design-series/rk3588s-rk3588s2-hardware-differences-en.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3588S et RK3588S2 : points à vérifier avant une révision matérielle

![Guide de lecture](/assets/hardware-design-series/rk3588s-rk3588s2-hardware-differences-en.svg)

## Portée et sources {#scope-and-sources}

Il s'agit d'un guide d'ingénierie axé sur les tâches, et non d'une traduction page par page du PDF complet. Les exemples de sources ne sont pas des mesures ArmSoM. Vérifiez les tensions, les broches, le SDK/BSP et le noyau par rapport à la révision réelle de la carte.

**Chip de poche:** `RK3588S与RK3588S2差异说明_V1.0_20231214_CN.pdf` · V1.0 · §1–2

## Changements d'organisation de la caméra PHY {#camera-phy-organization-changes}

Le chapitre 1 énumère deux interfaces MIPI D/C-PHY CSI_RX et une interface DPHY pour RK3588S. RK3588S2 change cela en une interface D/C-PHY et deux interfaces DPHY. Il s'agit d'un changement de type et de placement, pas simplement d'un autre port identique.

Identifier le mode D-PHY ou C-PHY du capteur, la disposition des voies et la cartographie des connecteurs. Les noms de porto logiciels ne peuvent pas être transportés aveuglément. La documentation CM7s spécifie RK3588S; cette note ne la transforme pas en produit S2.

## Pins et ports {#pins-and-ports}

| Article | RK3588S | RK3588S2 |
| --- | --- | --- |
| Position D/C-PHY CSI_RX PORT0 d'origine | D/C-PHY, voie 1×4 | DPHY CSI_RX PORT0, voie 1×4 ou 2×2 |
| AN37/AN38 | GND | Nouveau MIPI_CSI0_CLK1P/MIPI_CSI0_CLK1N |
| D/C-PHY CSI_RX PORT1 | Interface originale | Fonction inchangée |
| Position originale de DPHY CSI_RX PORT0 | PORT0 | Renommé DPHY CSI_RX PORT1 |

Le passage des boules de terre aux fonctions d'horloge à AN37/AN38 est essentiel. Examiner chaque balle dans la table d'origine plutôt que de décider à partir d'un seul nom de port.

## Les PCB existants et nouveaux sont différents cas {#existing-and-new-pcbs-are-different-cases}

Le chapitre 2 prévoit le remappage du patch de compatibilité et de l'interface de Rockchip lors de la fixation de RK3588S2 sur un PCB existant de RK3588S. Les nouveaux modèles S2 devraient utiliser le nouveau modèle de référence, pour lequel la note indique jusqu'à cinq caméras.

Cinq n'est pas une promesse de connecteur CM7s ou une preuve de résolution arbitraire, de frame-rate et de la proximité ISP. La note ne fournit pas de nom de fichier patch, de commit BSP ou de limites de concordance complètes. Obtenir la mise en œuvre correspondant à la version logicielle du projet.

## Liste de contrôle pour l ' acceptation des révisions {#revision-acceptance-checklist}

1. Identifier le marquage des puces, les révisions des PCB et des modules.
2. Comparer les balles, les PHY, les modes de capteur et les connexions peuplées.
3. Vérifiez le correctif de compatibilité, les ports de périphérique, les horloges et réinitialisez.
4. Testez une caméra, puis la combinaison prévue, perte de cadre et récupération.
5. Enregistrez la révision matérielle et le total de contrôle d'image dans la production.

Aucun test de remplacement de puces ou de la monnaie de la caméra n'a été effectué pour cet article.

## Illustration source {#source-illustration}

[![Graphique de la source — s2](/assets/localized/figures/en/8730ca95ff6a48827127.webp)](/assets/localized/figures/en/8730ca95ff6a48827127.webp)

Original chinois; aucun chiffre correspondant en anglais n'a été trouvé dans les matériaux fournis. Conception de référence, pas un schéma de tableau ArmSoM.

`RK3588S与RK3588S2差异说明_V1.0_20231214_CN.pdf` · PDF p. 6.

## Produits et ressources de développement {#products-and-development-resources}

- **CM7s** — [Page du produit](https://www.armsom.org/cm7s) · [Documentation](https://docs.armsom.org/armsom-cm7s)

## Continuez cette série {#continue-this-series}

- [RK3576 apporte-up matérielle: système minimum et contrôles de première puissance](/fr/articles/rk3576-hardware-bringup/)
- [ArmSoM CM5 liste de contrôle de la carte porteuse : planification de l'alimentation, du démarrage et de l'interface](/fr/articles/019-cm5-carrier-production/)
- [Interfaces à grande vitesse RK3576 : plans de révision et PCB ensemble](/fr/articles/rk3576-high-speed-interface-design/)
- [Conception matérielle RK3588S: d'un circuit de référence à une carte porteuse CM7s](/fr/articles/rk3588s-cm7s-carrier-design/)
- [RK3588 edge-AI hardware: plan de puissance, de refroidissement et d'expansion ensemble](/fr/articles/rk3588-edge-ai-hardware-design/)
- [RK3588 examen des PCB à grande vitesse : empilement, impédance et routage](/fr/articles/rk3588-high-speed-pcb-review/)
- [RK3506 matériel HMI industriel : choisir un chemin de développement CM1 ou Forge1](/fr/articles/rk3506-industrial-hmi-hardware/)
- [variantes matérielles RK3308 : contrôle de compatibilité pour les projets audio P2 Pro](/fr/articles/rk3308-hardware-variant-compatibility/)
- [Prototype Rockchip vers la production : exigences du processus et enregistrements de tests](/fr/articles/rockchip-hardware-production-checklist/)


<!-- rk3588s-hardware-v12-20261109 -->

## RK3588S versus RK3588S2 : PHYs et compatibilité de la caméra {#rk3588s-versus-rk3588s2-camera-phys-and-compatibility}

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §1.3–1.4

## L'entrée de la caméra est la principale distinction {#camera-input-is-the-main-distinction}

RK3588S possède deux récepteurs Combo D/C et un récepteur DPHY dédié; RK3588S2 possède un récepteur Combo D/C et deux récepteurs DPHY dédiés. Le guide illustre jusqu'à quatre caméras contre cinq. Ce sont des combinaisons de référence, pas des comptes de connecteurs ou la preuve qu'un ArmSoM BSP prend en charge chaque combinaison.

## Revérifier les broches et les logiciels {#recheck-pins-and-software}

Le tableau 1-1 modifie les horloges AN37 et AN38 de RK3588S GND à RK3588S2. Le guide demande un correctif de compatibilité pour l'utilisation de S2 sur un modèle S existant; il n'est pas inconditionnel. Vérifiez le marquage des puces, la révision du tableau, les filets réels, les capteurs et SDK, puis validez la capture et le sommeil.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| RK3588S RX | 2 × D/C Combo + 1 × DPHY |
| RK3588S2 RX | 1 × D/C Combo + 2 × DPHY |
| Balles changées | AN37 / AN38 |
| Combinaisons de caméras sources | RK3588S: ≤4; RK3588S2: ≤5 |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S versus RK3588S2 : PHYs et compatibilité avec la caméra · 1-2](/assets/localized/figures/en/20e86657453d343a49fe.webp)](/assets/localized/figures/en/20e86657453d343a49fe.webp)

Original chinois · PDF 18 · 1-2

[![RK3588S versus RK3588S2 : PHYs et compatibilité avec la caméra · 1-3](/assets/localized/figures/en/3bb2b80602aff74e6c23.webp)](/assets/localized/figures/en/3bb2b80602aff74e6c23.webp)

Original chinois · PDF 19 · 1-3

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [Caméralogies RK3588S: CSI, D/C PHY et CIF](/fr/articles/rk3588s-camera-hardware-design/)
- [RK3588S HDMI TX: FRL, TMDS et circuits de compatibilité](/fr/articles/rk3588s-hdmi-tx-hardware-design/)
