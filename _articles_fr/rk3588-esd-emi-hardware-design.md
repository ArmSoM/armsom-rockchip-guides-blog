---
title: 'RK3588 ESD et EMI: protection des interfaces et chemins de retour'
description: 'RK3588 ESD et EMI: protection des interfaces et chemins de retour. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
excerpt: 'RK3588 ESD et EMI: protection des interfaces et chemins de retour. Explorez les circuits RK3588, les contraintes des PCB et la validation avec AIM7, Sige7 et LM7.'
translation_key: rk3588-esd-emi-hardware-design
slug: rk3588-esd-emi-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p208.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 ESD et EMI: protection des interfaces et chemins de retour

Basé sur le Guide de conception du matériel RK3588 chinois et anglais V1.3 (2023-02-13), pour examiner les panneaux et les cartes porteuses SoC. Les porteurs AIM7 et LM7 doivent suivre les définitions d'interfaces de modules; Sige7 fournit un point de départ pour la validation logicielle et périphérique. Les capacités SoC ne sont pas une liste de connecteurs de carte. Vérifier SDK/BSP, noyau, révision de la carte et firmware. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**RK3588 Guide de conception du matériel V1.3 (2023-02-13), EN** · §5; §3.3.5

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

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3588 ESD et EMI: protection des interfaces et chemins de retour · 3-42](/assets/rk3588-hardware-series/rk3588-en-p208.webp)](/assets/rk3588-hardware-series/rk3588-en-p208.webp)

Original anglais · PDF 208 · 3-42

## Le chemin du développement ArmSoM {#armsom-development-path}

AIM7 prend en charge le développement de supports de module de calcul, LM7 cible l'intégration de modules LGA et Sige7 prend en charge l'évaluation des logiciels et périphériques. Avec les modules, identifier quelles fournitures, DDR et circuits de démarrage sont déjà intégrés avant de concevoir la carte porteuse. Ne pas reproduire inutilement les circuits de référence SoC. Suivez la documentation du produit pour les connecteurs, les interfaces exposées, les tensions et le support du système.

- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7) · [LM7 Docs](https://docs.armsom.org/armsom-lm7)

## Continuer la lecture {#continue-reading}

- [RK3588 conception matérielle: 30 sujets](/fr/articles/rk3588-hardware-design-series/)
- [RK3588 conception thermique: résistance de référence et validation du système](/fr/articles/rk3588-thermal-hardware-design/)
- [Assemblage et stockage RK3588 : reflow, MSL3 et enregistrements de cuisson](/fr/articles/rk3588-assembly-storage-design/)
