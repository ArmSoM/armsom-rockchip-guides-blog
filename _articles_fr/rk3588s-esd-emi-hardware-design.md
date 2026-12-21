---
title: 'RK3588S ESD et EMI: protection des interfaces et chemins de retour'
description: 'RK3588S ESD et EMI: protection des interfaces et chemins de retour. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
excerpt: 'RK3588S ESD et EMI: protection des interfaces et chemins de retour. Explorez les circuits RK3588S, les contraintes des PCB et la validation avec CM7S et Sige7S.'
translation_key: rk3588s-esd-emi-hardware-design
slug: rk3588s-esd-emi-hardware-design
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
image: /assets/localized/figures/en/b78d566d01b36b422b06.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S ESD et EMI: protection des interfaces et chemins de retour

Basé sur le chinois RK3588S Hardware Design Guide V1.2 (2023-12-14) pour la révision des circuits et des PCB. Les porteurs CM7S doivent suivre les définitions d'interfaces de modules; Sige7S prend en charge l'évaluation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de carte, firmware et multiplexage. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588S Guide de conception du matériel V1.2 (2023-12-14), CN** · §5; §3.3.4

## Placer la protection où le courant entre {#place-protection-where-current-enters}

TVS appartient à proximité des connecteurs ou des points d'entrée de décharge avec un retour au sol à faible impédance. Gardez les filets remis à zéro, horloger et interrompre les filets loin des bords; le guide suggère au moins 5mm. Inclure la capacité ESD et les tampons dans l'analyse de l'intégrité des signaux plutôt que d'assumer des cotes plus élevées ou une capacité plus élevée aide toujours.

## Démarrer le diagnostic EMI à la source et au chemin de couplage {#start-emi-diagnosis-at-source-and-coupling-path}

Vérifiez les retours cassés, les longues goujons, la conversion en mode commun et les fournitures de commutation avant de choisir les filtres ou les boucliers. Les thermosinks peuvent rayonner l'énergie couplée; fournir des options de mise à la terre et de test. Les conseils généraux de série-résistant ne remplacent pas les règles USB/HDMI/PCIe. Tester les conditions réelles de l'enceinte, des câbles, de la mise à la terre et de la certification; le guide de conception n'est pas une certification.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Distance de bord du réseau sensible | ≥5mm |
| Résistance de source à série de l'horloge | ≤ 400mil |
| Référence du bord du plan d'alimentation | 20H; H=puissance/espacement diélectrique au sol |
| ESD à grande vitesse | Utiliser des limites de capacité spécifiques à l'interface |

## Chiffres des sources {#source-figures}

Aucun guide de conception en anglais correspondant n'a été trouvé pour ce lot. Les quatre éditions utilisent des captures d'écran source chinoises avec des légendes localisées. Ouvrez une image pour une résolution complète; les tableaux de texte et de paramètres de l'article restent copiables. Les références de page sont des pages PDF physiques.

[![RK3588S ESD et EMI: protection des interfaces et chemins de retour · 3-36](/assets/localized/figures/en/b78d566d01b36b422b06.webp)](/assets/localized/figures/en/b78d566d01b36b422b06.webp)

Original chinois · PDF 166 · 3-36

## Le chemin du développement ArmSoM {#armsom-development-path}

CM7S prend en charge les cartes porteuses personnalisés : d'abord identifier les fournitures, DDR et circuits de démarrage déjà intégrés dans le module, puis concevoir en dehors de ses connecteurs. Sige7S fournit un point de départ pour l'évaluation des logiciels et périphériques. Pour les deux produits, vérifier les interfaces exposées, les assignations de broches, les niveaux, les images du système et le refroidissement par rapport à la révision pertinente. Un schéma de référence de puce n'est pas un diagramme de câblage de produit.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Continuer la lecture {#continue-reading}

- [RK3588S conception matérielle: 30 sujets](/fr/articles/rk3588s-hardware-design-series/)
- [RK3588S conception thermique: résistance de référence et validation du système](/fr/articles/rk3588s-thermal-hardware-design/)
- [Assemblage et stockage RK3588S : reflow, MSL3 et enregistrements de cuisson](/fr/articles/rk3588s-assembly-storage-design/)
