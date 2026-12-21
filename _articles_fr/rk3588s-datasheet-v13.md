---
title: 'RK3588S Fiche technique V1.3: téléchargement, diagramme de blocs et guide de lecture du matériel'
description: Téléchargez la fiche technique V1.3 de RK3588S et examinez son diagramme de blocs, son paquetage, ses données thermiques et ses incohérences documentées.
excerpt: Téléchargez la fiche technique V1.3 de RK3588S et examinez son diagramme de blocs, son paquetage, ses données thermiques et ses incohérences documentées.
translation_key: rk3588s-datasheet-v13
slug: rk3588s-datasheet-v13
lang: fr
date: '2026-11-01'
author: ArmSoM
category: production
products:
- CM7S
- Sige7S
tags:
- RK3588S
- CM7S
- Sige7S
- ArmSoM
- Rockchip
image: /assets/rk3588s/block-diagram.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Ce guide accompagne la fiche technique V1.3 de la pièce de rechange RK3588S, datée du 2022-03-10, 35 pages**. Il s'agit d'une référence en silicium, et non d'un remplacement des schémas CM7S ou Sige7S, des fichiers mécaniques ou de la documentation SDK actuelle. Il n'est pas présenté comme la dernière révision.

[Télécharger le PDF original (V1.3, environ 2,46 MIB)](/assets/rk3588s/Rockchip-RK3588S-Datasheet-V1.3-20220310.pdf) · [Télécharger le texte et les tableaux techniques anglais modifiables](/docs/rk3588s/technical-reference-en.md)

La référence technique couvre les pages 6 à 35 du PDF. Le matériel de couverture, l'historique de révision, les avertissements et les en-têtes/pieds répétés sont omis de l'extraction. Les paramètres et les ambiguïtés de source sont conservés. Consultez le PDF pour résoudre la portée des cellules fusionnées complexes.

## Où trouver les informations {#where-to-find-the-information}

| Pages PDF | Contenu | Utilisation |
|---|---|---|
| 6–16, chapitre 1 | CPU, mémoire, codecs, NPU, graphiques, interfaces et diagramme de bloc | Architecture et évaluation des capacités |
| 17-28, chapitre 2 | Liste des commandes, marquages, colis et broches | Identification du colis et du signal |
| 29 à 34, chapitre 3 | Evaluations, conditions d'exploitation, IO, PLL, PHY et ADC | Contrôles électriques en silicone |
| 35, chapitre 4 | Gestion thermique et résistance | Hypothèses thermiques |

## Diagramme de bloc et dessins du colis {#block-diagram-and-package-drawings}

![Schéma de bloc RK3588S, PDF page 16](/assets/rk3588s/block-diagram.webp)

![Haut de la page, PDF page 17](/assets/rk3588s/top-marking.webp)

![Vue en haut et en bas, PDF page 18](/assets/rk3588s/package-top-bottom.webp)

![Vue latérale et dimensions de l'emballage, PDF page 19](/assets/rk3588s/package-side-dimensions.webp)

Les dessins anglais conservent leurs dimensions originales. La source spécifie FCCSP1253L, un corps de 17 × 17 mm, des balles 0.26 mm et un pas 0.4 mm. Ce sont des dimensions de paquet de puces, pas des dimensions CM7S ou Sige7S.

## Les notes ne sont pas des objectifs de conception {#ratings-are-not-design-targets}

La section 3.1 indique les limites absolues associées aux dommages potentiels. Utiliser la section 3.2 des conditions d'exploitation recommandées ainsi que le séquençage et les directives de conception du matériel. Les seuils d'IO dépendent du domaine d'approvisionnement; ne présumez pas que GPIO est tolérant à 5V.

Les entrées de fréquence CPU, GPU et NPU maximales restent à déterminer dans cette révision. Ne les remplacez pas par des fréquences à partir d'une page de produit plus récente : il s'agit de sources et de dates distinctes.

## Interpréter les valeurs thermiques dans le contexte {#interpret-thermal-values-in-context}

| Paramètre | V1.3 valeur typique | Unité |
|---|---|---|
| Junction à l'ambient -JA | 8.2 | °C/W |
| Junction à bord | 3.7 | °C/W |
| Junction-to-case φJC | 0.01 | °C/W |

La source décrit les données de simulation de référence avec un PCB de 10 couches, 200 × 130 mm et 25°C ambiant. Ce ne sont pas des mesures du système ArmSoM et ne peuvent prédire l'élévation de température d'un enclos arbitraire. La section 4.1 exige une température de jonction inférieure à 125°C; ce n'est pas une valeur ambiante 125°C.

## Différences de sources conservées {#source-discrepancies-retained}

- La couverture indique V1.3; les en-têtes de la page 20 montrent toujours V1.2.
- La liste des fonctionnalités indique cinq contrôleurs SPI; le diagramme de bloc indique 6× SPI. Vérifier le multiplexage des MLT et des broches.
- Les comptes HDMI/eDP nécessitent une réconciliation avec le diagramme de bloc; ne promettez pas les sorties doubles d'une carte à partir de cela seul.
- La page 34 utilise le tableau 3-10 deux fois; la numérotation des indices-figures diffère également du corps.
- Les valeurs thermiques, les entrées de courant négatif Min/Max et les lignes PHY répétées avec des conditions peu claires restent telles qu'elles sont imprimées.

Pour un porte-avions CM7S, commencez par les broches de module et les exigences en matière de puissance. Pour les applications Sige7S, commencez par les interfaces de carte, les images et les pilotes. La documentation en silicone explique les limites, mais ne remplace pas la validation de la carte.


## Autres lectures et ressources de produits {#further-reading-and-product-resources}

- [RK3588S expliqué: huit cœurs de processeur, un NPU 6 TOPS et des plates-formes ArmSoM](/fr/articles/rk3588s-chip-guide/)
- [CM7S ou Sige7S? Choisir une plateforme de développement RK3588S](/fr/articles/cm7s-sige7s-rk3588s-selection/)
- [RK3588S bord AI et multimédia: planifier un produit avec CM7S ou Sige7S](/fr/articles/rk3588s-edge-ai-multimedia/)

### Produits et ressources de développement {#products-and-development-resources}

- [CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)
- [Citerne d'outils RKNN-Rockchip2](https://github.com/airockchip/rknn-toolkit2) · [RKNN-LLM](https://github.com/airockchip/rknn-llm)
