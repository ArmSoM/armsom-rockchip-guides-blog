---
title: RK3506 thermique, ESD et examen de la production
description: RK3506 thermique, ESD et examen de la production. Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
excerpt: Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
translation_key: rk3506-thermal-esd-production-design
slug: rk3506-thermal-esd-production-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK3506
- conception matérielle
- ArmSoM
image: /assets/localized/figures/en/f9cb32cffa6eda5d5014.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3506 thermique, ESD et examen de la production

Basé sur le guide de conception du matériel RK3506 V1.0 (2024-09), couvrant les catégories G2 et B/J. Vérifier les paquets, la mémoire, les rails et les broches par variante et les interfaces CM1/Forge1 par rapport à la documentation de la carte. Il s'agit d'un article de sujet d'ingénierie, pas d'une traduction page par page complète. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM. Valider le SDK/BSP, le noyau et le firmware.

**RK3506 Conception matérielle Guide_V1.0_20240904_CN.pdf** · §3.1-3.2; §4-7

## Les données thermiques ont une limite de tableau d'essai {#thermal-data-has-a-test-board-boundary}

La résistance thermique à la source est une référence de simulation pour un paquet, un PCB et un environnement précis, et non une mesure ArmSoM. La zone de la carte, le cuivre, le débit d'air, les appareils d'alimentation et les puits de chaleur voisins changent la température; un seul γJA ne peut pas déterminer les besoins en refroidissement. Consigner le maximum de la charge de travail, de la fréquence et de la politique thermique, puis mesurer la température de la pièce et les surfaces critiques. Le throttling logiciel, l'arrêt d'urgence et le refroidissement normal sont des garanties différentes et ne se remplacent pas.

## L'EDD a besoin d'un chemin de décharge, et non pas seulement d'un élément {#esd-needs-a-discharge-path-not-just-a-component}

Placez la protection près des connecteurs et des points d'entrée de décharge avec un retour au sol court et continu. Connecteurs et boucliers au sol de manière fiable; gardez les horloges sensibles, les réinitialisateurs et les sons éloignés du bruit et des bords des cartes. Ne pas augmenter la capacité de filtre pour EMI au détriment de l'intégrité à grande vitesse. Revérifier la qualité du signal après les modifications aux appareils TVS, aux étranglements ou aux connecteurs en mode commun. L'acceptation du système devrait comprendre la prise à chaud, la récupération après ESD et une charge de travail soutenue, la remise à zéro des enregistrements, le bruit sonore et les erreurs de communication.

## Trace l'exposition cumulative à l'humidité {#track-cumulative-moisture-exposure}

Le guide spécifie MSL3 avec 168 heures de durée de vie cumulée au sol à ≤30°C/60%RH. L'horloge ne redémarre pas à chaque fois que beaucoup retourne à la ligne. La référence de stockage scellé est ≤40°C, <90%RH et 12 mois. Si les limites d'exposition sont dépassées ou si l'indicateur d'humidité est anormal, choisissez des conditions de remise en forme pour l'épaisseur du colis, l'exposition excessive et la température. Les deux guides contiennent une entrée suspecte --300°C-- pour MSL1; ne jamais l'utiliser comme paramètre de stockage. Qualifier le profil de réécoulement pour la pâte à souder, la masse thermique de la carte et le processus d'emballage, conserver les profils mesurés et les enregistrements de lots.

## Référence de la récupération de la source {#source-rebake-reference}

| Température | Durée de vie supérieure à 72h | Durée de vie supérieure ≤ 72 h |
| --- | --- | --- |
| 125°C +10/-0°C | 9h | 7h |
| 90°C +8/-0°C | 33h | 23h |
| 40°C +5/-0°C | 13d | 9d |

Seulement pour les conditions de source: MSL3, épaisseur du colis ≤1.4mm. Les temps sont les minimums indiqués, la cuisson à basse température étant préférée. Vérifier les limites de température du plateau et des composants. Ne pas déduire une procédure pour un autre colis ou une carte assemblée.

## Chiffres de sources et pages de revue {#source-figures-and-review-pages}

Seuls les originaux chinois sont disponibles dans ce lot. Les quatre langues utilisent les mêmes images sources, conservant le contexte des figures; les étiquettes d'images ne sont pas traduites. La prose est modifiable. Les numéros de page sont des pages PDF physiques.

[![RK3506 bilan thermique, ESD et production · PDF 91](/assets/localized/figures/en/f9cb32cffa6eda5d5014.webp)](/assets/localized/figures/en/f9cb32cffa6eda5d5014.webp)

PDF 91

[![RK3506 bilan thermique, ESD et production · PDF 95](/assets/localized/figures/en/4fdc1df707e8c66ab30f.webp)](/assets/localized/figures/en/4fdc1df707e8c66ab30f.webp)

PDF 95

[![RK3506 thermique, ESD et examen de la production · PDF 135](/assets/localized/figures/en/32bcc0952615d0f8dc3b.webp)](/assets/localized/figures/en/32bcc0952615d0f8dc3b.webp)

PDF 135

[![RK3506 thermique, ESD et examen de la production · PDF 143](/assets/localized/figures/en/92caea8d636655afc35f.webp)](/assets/localized/figures/en/92caea8d636655afc35f.webp)

PDF 143

[![RK3506 thermique, ESD et examen de la production · PDF 145](/assets/localized/figures/en/afc977d9f13f0b903195.webp)](/assets/localized/figures/en/afc977d9f13f0b903195.webp)

PDF 145

[![RK3506 thermique, ESD et examen de la production · PDF 146](/assets/localized/figures/en/bf5fcdd97ec3c2caa3f0.webp)](/assets/localized/figures/en/bf5fcdd97ec3c2caa3f0.webp)

PDF 146

## Produits ArmSoM et documentation {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1) · [CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1) · [Forge1 Docs](https://docs.armsom.org/armsom-forge1)

## Continuer la lecture {#continue-reading}

- [Contenu de la série](/fr/articles/rk3506-hardware-design-series/)
- [Système minimal RK3506 : horloges, réinitialisation et récupération](/fr/articles/rk3506-clock-boot-reset-design/)
- [Domaines de puissance RK3506: limites G2, B/J et porteuse](/fr/articles/rk3506-power-domains-design/)
- [RK3506 DDR, eMMC et FSPI: circuits et routage](/fr/articles/rk3506-ddr-storage-hardware-design/)
- [Display RK3506, USB et RM_IO allouement](/fr/articles/rk3506-display-usb-io-design/)
- [RK3506 conception audio: SAI, PDM, ASRC et DSM](/fr/articles/rk3506-audio-hardware-design/)
- [Interfaces industrielles RK3506 : RMII, FlexBus, DSMC et commandes](/fr/articles/rk3506-industrial-bus-hardware-design/)
