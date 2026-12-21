---
title: 'RK3506 domaines de puissance: G2, B/J et limites de la carte porteuse'
description: 'RK3506 domaines de puissance: G2, B/J et limites de la carte porteuse. Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.'
excerpt: Contraintes de circuit, paramètres de source et validation de la révision réelle du tableau.
translation_key: rk3506-power-domains-design
slug: rk3506-power-domains-design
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
image: /assets/localized/figures/en/7774ca24073f73b1a7c4.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3506 domaines de puissance: G2, B/J et limites de la carte porteuse

Basé sur le guide de conception du matériel RK3506 V1.0 (2024-09), couvrant les catégories G2 et B/J. Vérifier les paquets, la mémoire, les rails et les broches par variante et les interfaces CM1/Forge1 par rapport à la documentation de la carte. Il s'agit d'un article de sujet d'ingénierie, pas d'une traduction page par page complète. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM. Valider le SDK/BSP, le noyau et le firmware.

**RK3506 Conception du matériel Guide_V1.0_20240904_CN.pdf** · §1.2; §2.1.9; §2.2; §3.3.2

## Commencez par le paquet {#start-with-the-package}

Le guide couvre explicitement les RK3506G2 et RK3506B/J. G2 utilise QFN128L avec 128MB DDR3L à l'intérieur du paquet; B/J utilise FBGA333L avec DDR externe. G2 combine certaines fournitures analogiques, tandis que B/J a des broches séparées pour USB, MIPI, SARADC, OTP et ACODEC. Les noms de blocs logiques identiques ne justifient donc pas la copie de l'autre paquet de la liste de puissance. Le développement de CM1 et Forge1 avec la variante J peut utiliser ce guide, ainsi que les définitions du schéma et du connecteur du produit.

## Séquence et rétroactivité {#sequence-and-back-powering}

La règle de source est la tension inférieure avant une tension plus élevée dans un bloc, avec des alimentations à tension égale montantes ensemble. Les dépendances des losers entre les blocs internes n'autorisent pas les périphériques à se mettre en marche en premier. Power SoC GPIO avant le périphérique; avec des fournitures séparées, branchez les pull-ups à l'alimentation périphérique pour éviter les fuites dans un appareil non alimenté. PMUIO est fixé à 3.3V; VCCIO1–4 accepte 1.8V/3.3V avec détection matérielle selon le guide. Toujours examiner les niveaux, le séquençage et les états inexploités; ce n'est pas une raison pour omettre la traduction de niveau. Conservez au moins un découpleur local de 100nF ou 1μF à chaque broche d'alimentation de domaine.

## Un arbre de puissance est plus que la tension continue {#a-power-tree-is-more-than-dc-voltage}

Les schémas PMIC Discrete et RK801-1 ont des séquences distinctes et réinitialisent les chemins; utilisez la référence correspondante dans son ensemble. LOGIC_DVDD et DDR_VDDQ nécessitent chacun plus de 30μF de capacité totale. L'exemple de DDR sill spécifie au moins 1000mA, ±1,5 % de précision et d'ondulation dans un intervalle de ±5% pendant une étape de charge maximale de 10%→80% à 1A/μs. Les limites de référence USB B/J sont 0.9V <25mV, 1.8V <50mV et 3.3V <200mV. Ce sont des exigences de source, et non des mesures de produit. Sur la page imprimée 27, la prose combinée G2-fourniture est en conflit avec le tableau 2-11 : résoudre la cartographie en utilisant le schéma PinOut et de référence réel, pas une correction devinée.

## Sept groupes cibles-impédance PDN {#seven-pdn-target-impedance-groups}

| Tableau de sources/objectif | 100kHz–1MHz / Ω | 1–30MHz / Ω | 30–100MHz / Ω |
| --- | --- | --- | --- |
| 3-1 RK3506B VDD_CPU | ≤0.045 | ≤0.08 | ≤0.25 |
| 3-2 RK3506G VDD_CPU | ≤0.045 | ≤0.08 | ≤0.25 |
| 3-3 RK3506B VDD_0V9 | ≤0.05 | ≤0.06 | ≤0.15 |
| 3-4 RK3506G VDD_0V9 | ≤0.05 | ≤0.1 | ≤0.35 |
| 3-5 RK3562B VCC_DDR * | ≤0.045 | ≤0.1 | ≤0.3 |
| 3-6 RK3562G VCC_DDR * | ≤0.06 | ≤0.09 | ≤0.25 |
| 3-7 périphérique DDR VCC_DDR | ≤0.04 | ≤0.04 | ≤0.08 |

Source: PDF107-108, 113, 118-119. * Les tableaux 3-5/3-6 et leur texte introductif indiquent RK3562B/G, tandis que les courbes adjacentes 3-65/3-66 indiquent RK3506B/G. Il s'agit d'un conflit de nom-modèle source : conservez les valeurs et les étiquettes originales, et ne traitez pas ces deux lignes comme des limites d'acceptation de DDR RK3506 confirmées. D'autres tableaux conservent l'orthographe source RK3506G plutôt que de la changer silencieusement en G2. L'impédance cible est une recommandation de conception de réseau électrique pour valider avec le spectre de gerbage, paquetage, découplage et charge; ce n'est pas la consommation de courant de carte ou la performance du processeur.

## Puissance cuivre et distances de découplage {#power-copper-and-decoupling-distances}

| Chemin de fer | Largeur DCDC-à-SoC | Largeur effective sous SoC | DCR |
| --- | --- | --- | --- |
| VDD_CPU | ≥160mil | ≥ 55mil | ≤30mΩ |
| VDD_0V9 | ≥ 100mil | ≥ 30mil | ≤30mΩ |
| VCC_DDR | ≥ 80mil | ≥ 30mil | ≤30mΩ |

Source: §3.3.2. À la sortie du DCDC, utiliser au moins quatre transitions de couche 0503 par voie; ≥6 sont recommandés. Fournir une alimentation via chaque broche électrique. La distance entre un bord de découplage 100nF et le centre de puissance-via est ≤12mil; pour 1μF, il est ≤50mil. Donnez à chaque tapis de découplage un sol via. Placer les condensateurs critiques de l'appareil B derrière les broches de puissance correspondantes et ne pas supprimer de façon occasionnelle le découplage de référence. La prose place GND vias dans 40mil de quelques épingles de puissance, mais les légendes 3-44 et 3-58 disent 50mil: enregistrer le conflit et suivre un modèle confirmé.

## Développement des fournisseurs - record de courant de pointe {#vendor-development-board-peak-current-record}

| Montant net | Tension / V | Courant maximal / A | Puissance maximale de la source/W | Fréquence |
| --- | --- | --- | --- | --- |
| VDD_CPU | 0.95 | 0.7 | 0.76 | 1.5GHz |
| VDD_0V9 | 0.9 | 0.5 | 0.54 | — |
| VCC_DDR | 1.35 | 0.6 | 0.945 | 800MHz |

Source: tableau 2-12, PDF51. L'appareil est RK3506G2 à la température de jonction 100°C sur une carte nue sans dissipateur de chaleur; les relevés ont été enregistrés après 15 minutes de fonctionnement stable. Chaque module a exécuté sa propre charge de travail extrême, de sorte que l'ajout de lignes n'établit pas la consommation simultanée de carte. `VCC_DDR` comprend `DDR_VDDQ` et une puissance DDR intégrée. La puissance répertoriée n'est pas égale à la tension tabulée × courant, et la source n'explique pas la base de calcul. Préservez et signalez les chiffres plutôt que de calculer une puissance supposée corrigée. Ce ne sont pas des mesures ArmSoM ni des limites de silicium garanties définitives.

## Chiffres de sources et pages de revue {#source-figures-and-review-pages}

Seuls les originaux chinois sont disponibles dans ce lot. Les quatre langues utilisent les mêmes images sources, conservant le contexte des figures; les étiquettes d'images ne sont pas traduites. La prose est modifiable. Les numéros de page sont des pages PDF physiques.

[![Domaines de puissance RK3506 : limites G2, B/J et porteuse · PDF 36](/assets/localized/figures/en/7774ca24073f73b1a7c4.webp)](/assets/localized/figures/en/7774ca24073f73b1a7c4.webp)

PDF 36

[![Domaines de puissance RK3506 : limites G2, B/J et porteuse · PDF 42](/assets/localized/figures/en/c2dede1529b50bb4b5d3.webp)](/assets/localized/figures/en/c2dede1529b50bb4b5d3.webp)

PDF 42

[![Domaines de puissance RK3506 : limites G2, B/J et porteuses · PDF 47](/assets/localized/figures/en/8014cca5d2f05952e85f.webp)](/assets/localized/figures/en/8014cca5d2f05952e85f.webp)

PDF 47

[![Domaines de puissance RK3506 : limites G2, B/J et porteuse · PDF 49](/assets/localized/figures/en/cd5a9031883008e548cc.webp)](/assets/localized/figures/en/cd5a9031883008e548cc.webp)

PDF 49

## Produits ArmSoM et documentation {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1) · [CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1) · [Forge1 Docs](https://docs.armsom.org/armsom-forge1)

## Continuer la lecture {#continue-reading}

- [Contenu de la série](/fr/articles/rk3506-hardware-design-series/)
- [Système minimal RK3506 : horloges, réinitialisation et récupération](/fr/articles/rk3506-clock-boot-reset-design/)
- [RK3506 DDR, eMMC et FSPI: circuits et routage](/fr/articles/rk3506-ddr-storage-hardware-design/)
- [Display RK3506, USB et RM_IO allouement](/fr/articles/rk3506-display-usb-io-design/)
- [RK3506 conception audio: SAI, PDM, ASRC et DSM](/fr/articles/rk3506-audio-hardware-design/)
- [Interfaces industrielles RK3506 : RMII, FlexBus, DSMC et commandes](/fr/articles/rk3506-industrial-bus-hardware-design/)
- [RK3506 examen thermique, ESD et de production](/fr/articles/rk3506-thermal-esd-production-design/)
