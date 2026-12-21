---
title: 'RK3576 Fiche technique V1.0: téléchargement, paquet, guide électrique et thermique'
description: 'RK3576 Fiche technique V1.0: téléchargement, paquet, guide électrique et thermique. Spécifications, documentation des produits et conditions d''intégration, avec illustrations et lectures ultérieures.'
excerpt: 'RK3576 Fiche technique V1.0: téléchargement, paquet, guide électrique et thermique. Spécifications, documentation des produits et conditions d''intégration, avec illustrations et lectures ultérieures.'
translation_key: rk3576-datasheet-v10
slug: rk3576-datasheet-v10
lang: fr
date: '2026-11-02'
last_modified_at: '2026-12-01'
author: ArmSoM
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- CM5
- Sige5
- Rockchip
- ArmSoM
image: /assets/rk3576/block-diagram.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

La fiche technique V1.0 de **RK3576, datée du 2024-03-15, contient 46 pages** couvrant l'architecture, le paquetage, les broches et les conditions électriques. Cet article est un guide de lecture, pas une traduction linéaire ou une affirmation selon laquelle la révision initiale est la dernière spécification.

[Télécharger le PDF complet original](/assets/rk3576/Rockchip-RK3576-Datasheet-V1.0-20240315.pdf)

## Carte des documents {#document-map}

| Pages originales | Sommaire | Objectif |
|---|---|---|
| 6–22 | CPU, mémoire, blocs système, multimédia, interfaces et diagramme | Architecture et planification des interfaces |
| 23–25 | Marquage, dessins, dimensions, LSM et matériau à bille | Référence de l'emballage et de la fabrication |
| 26–37 | Tableau des numéros d'épingle | Examen du domaine de la puissance et des signaux |
| 38 | Évaluations absolues | Limites, points de fonctionnement non recommandés |
| 39–45 | Conditions recommandées et caractéristiques de l'interface | Conception de la puissance et du signal |
| 46 | Gestion et conditions thermiques | Référence de refroidissement |

## Architecture et mémoire {#architecture-and-memory}

![Schéma de bloc RK3576 V1.0](/assets/rk3576/block-diagram.webp)

V1.0 décrit quatre carottes Cortex-A72 et quatre carottes Cortex-A53 avec 1MB et 512KB partagés respectivement L2. Deux canaux de mémoire 16 bits supportent LPDDR4/4X-4266 et LPDDR5-4800 avec jusqu'à 16GB espace d'adresse. Les options de stockage incluent eMMC 5.1, UFS 2.0 et série Flash; la connectivité de carte dépend de la conception.

## Trois détails de révision à conserver {#three-revision-details-to-retain}

- ** Fréquence :** La page 41 marque les fréquences maximales A72, A53, GPU et NPU à déterminer. Les fréquences actuelles du produit ne doivent pas être présentées comme des valeurs V1.0 originales.
- **NPU:** page 11 liste 6 TOPS* INT8 avec une note de bas de page de sparness, conservée dans le nouveau Brief V1.2. Préserver cette qualification dans du matériel promotionnel.
- **Graphiques et vidéo:** V1.0 liste Vulkan 1.1 et OpenCL 2.0; le nouveau court-métrage liste Vulkan 1.2 et OpenCL 2.1 et présente des limites vidéo différentes. Vérifiez le support du pilote et le codec, la profondeur de bit et le mode.

## Paquet et épingles {#package-and-pins}

![Marquage et vue en haut du paquet, page 23](/assets/rk3576/marking-top.webp)

![Paquets en bas et en bas, page 24](/assets/rk3576/package-bottom-side.webp)

![Dimensions de l'emballage, page 25](/assets/rk3576/package-dimensions.webp)

V1.0 spécifie FCCSP698L, un corps 16.1 × 17.2mm, des billes 0.30mm et des emplacements mixtes 0,55/0,60/0.65mm. MSL est 3 et le matériau de la balle est SnAgCu. Ne pas générer une empreinte de pas à partir d'une description simplifiée à un seul point; utiliser la table de dimension originale et les fichiers officiels de conception.

## Conditions électriques et thermiques {#electrical-and-thermal-conditions}

Les cotes absolues et les conditions d'exploitation recommandées sont des tableaux distincts. Les domaines de base, de mémoire et d'IO généraux ne peuvent pas être traités comme une seule tension, et l'entrée 5V d'une carte n'implique pas des broches SoC tolérantes 5V. Certaines entrées de la page 39 restent à déterminer et doivent être confirmées avant l'approbation du dessin.

La page 46 nécessite une température de jonction inférieure à 125°C, et non la température ambiante. Les valeurs de référence du paquet γJA=15,84, φJB=6,96, ΦJC=0,67 et σJT=0.031°C/W ont des conditions spécifiées; le texte décrit les données de simulation soumises à vérification physique. Ne pas transférer γJA dans une enceinte arbitraire ou traiter шJT comme une résistance thermique ordinaire.

## Incidences sur CM5 et Sige5 {#implications-for-cm5-and-sige5}

Pour une carte prête à l'emploi, commencez par les exigences de puissance, de picotement et de refroidissement. Pour un porte-porte-porte CM5, utilisez les définitions de connecteurs de module et les modèles de référence, et non la table à billes SoC. Les caractéristiques électriques n'ont pas été testées de façon indépendante. Le PDF original est conservé intact, y compris les inscriptions originales dans les figures.

## Série et liens de produits {#series-and-product-links}

- [RK3576 expliqué: de huit cœurs CPU aux produits AI ArmSoM bord](/fr/articles/rk3576-chip-guide/)
- [ArmSoM CM5 comme alternative Raspberry Pi CM4/CM5: sélection et migration](/fr/articles/cm5-raspberry-pi-cm4-cm5-alternative/)
- [Que peut faire Sige5? Six applications de calcul de bord RK3576](/fr/articles/sige5-rk3576-applications/)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [ArmSoM Sige5](https://docs.armsom.org/armsom-sige5)

## Références {#references}

- [Rockchip RK3576](https://www.rock-chips.com/a/en/products/RK35_Series/2024/1212/2033.html)
- [RK3576 Mémoire V1.2 (2025-08-28)](https://www.rock-chips.com/uploads/pdf/2024.3.18/191/RK3576%20Brief%20Datasheet%20V1.2-20250828.pdf)
- [ArmSoM CM5](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://docs.armsom.org/armsom-sige5)
- [Raspberry Pi CM5](https://www.raspberrypi.com/products/compute-module-5/)


<!-- datasheet-related-20261110 -->
## Autres fiches techniques de puces {#other-chip-datasheets}

Ces liens supportent la lecture de la plate-forme croisée; les conditions électriques et les broches ne sont pas interchangeables.

- [RK3506B](/fr/articles/rk3506b-datasheet-v10/)
- [RK3588](/fr/articles/rk3588-datasheet-v14/)
- [RK3528](/fr/articles/rk3528-datasheet-v10/)
- [RK3568](/fr/articles/rk3568-datasheet-v12/)
- [RK730](/fr/articles/rk730-audio-codec-design/)
