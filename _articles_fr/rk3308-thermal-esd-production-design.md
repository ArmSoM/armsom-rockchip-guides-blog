---
title: RK3308 thermique, ESD et examen de la production
description: RK3308 thermique, ESD et examen de la production. Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
excerpt: Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
translation_key: rk3308-thermal-esd-production-design
slug: rk3308-thermal-esd-production-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- P2pro
tags:
- RK3308
- conception matérielle
- ArmSoM
image: /assets/localized/figures/en/7ba8e5527b097870542e.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3308 thermique, ESD et examen de la production

Basé sur le guide de conception de matériel RK3308 V1.0 (2018-09-14), avec la note de compatibilité 2023 V1.1 utilisée pour identifier les limites des variantes. P2 Pro utilise RK3308B-S; la référence historique ne remplace pas sa conception de carte. Cet article n'est pas une traduction page par page. Les valeurs de source ne sont pas des mesures ArmSoM. Vérifiez les interfaces réelles, SDK/BSP, noyau et firmware pour la révision du tableau.

**RK3308硬件设计指南_V1.0_20180914.pdf** · §3–6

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

Seulement pour les conditions de la source: MSL3, épaisseur du corps du colis ≥1.6mm. Les temps sont les minimums indiqués, la cuisson à basse température étant préférée. Vérifier les limites de température du plateau et des composants. Ne pas déduire une procédure pour un autre colis ou une carte assemblée.

## Chiffres de sources et pages de revue {#source-figures-and-review-pages}

Seuls les originaux chinois sont disponibles dans ce lot. Les quatre langues utilisent les mêmes images sources, conservant le contexte des figures; les étiquettes d'images ne sont pas traduites. La prose est modifiable. Les numéros de page sont des pages PDF physiques.

[![RK3308 thermique, ESD et examen de la production · PDF 51](/assets/localized/figures/en/7ba8e5527b097870542e.webp)](/assets/localized/figures/en/7ba8e5527b097870542e.webp)

PDF 51

[![RK3308 thermique, ESD et examen de la production · PDF 54](/assets/localized/figures/en/1e3e29363043f6364a1b.webp)](/assets/localized/figures/en/1e3e29363043f6364a1b.webp)

PDF 54

[![RK3308 thermique, ESD et examen de la production · PDF 56](/assets/localized/figures/en/2a6997b762f6ebb8b8d4.webp)](/assets/localized/figures/en/2a6997b762f6ebb8b8d4.webp)

Les données sont disponibles dans le format PDF 56

[![RK3308 thermique, ESD et examen de la production · PDF 58](/assets/localized/figures/en/00f8191074d7a65b8b88.webp)](/assets/localized/figures/en/00f8191074d7a65b8b88.webp)

PDF 58

[![RK3308 thermique, ESD et examen de la production · PDF 59](/assets/localized/figures/en/a8bb2d6cf2527537fd5a.webp)](/assets/localized/figures/en/a8bb2d6cf2527537fd5a.webp)

PDF 59

## Produits ArmSoM et documentation {#armsom-products-and-documentation}

- [ArmSoM P2 Pro](https://www.armsom.org/product-page/p2pro) · [P2 Pro Docs](https://docs.armsom.org/armsom-p2pro)

## Continuer la lecture {#continue-reading}

- [Contenu de la série](/fr/articles/rk3308-hardware-design-series/)
- [Support et stockage RK3308: horloges, FLASH_SEL et récupération](/fr/articles/rk3308-clock-boot-storage-design/)
- [RK3308 puissance et DDR: rails, variantes de secours et S](/fr/articles/rk3308-power-ddr-hardware-design/)
- [Rayons de microphone RK3308 : analogique, I2S, PDM et loopback](/fr/articles/rk3308-audio-array-hardware-design/)
- [RK3308 périphériques: USB, RMII, affichage et débogage](/fr/articles/rk3308-usb-network-peripheral-design/)
