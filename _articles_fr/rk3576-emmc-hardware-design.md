---
title: 'Matériel RK3576 eMMC : fournitures, pull-ups et routage HS400'
description: 'Matériel RK3576 eMMC : fournitures, pull-ups et routage HS400. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liens de développement CM5 et Sige5.'
excerpt: 'Matériel RK3576 eMMC : fournitures, pull-ups et routage HS400. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liens de développement CM5 et Sige5.'
translation_key: rk3576-emmc-hardware-design
slug: rk3576-emmc-hardware-design
lang: fr
date: '2026-11-09'
author: Rédaction ArmSoM
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- conception matérielle
- CM5
- Sige5
image: /assets/rk3576-hardware-series-2/rk3576-en-p39.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# Matériel RK3576 eMMC : fournitures, pull-ups et routage HS400

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1.8; eMMC PCB

## Planifiez le lien de stockage complet des démarrages {#plan-the-complete-boot-storage-link}

RK3576 prend en charge eMMC 5.1, 5.0, 4.51 et 4.41, y compris HS400ES, HS400, HS200 et DDR50. Le support du contrôleur ne valide pas à lui seul chaque pièce mémoire et PCB à ce mode. Sélectionnez la pièce, Chargeur, IO approvisionnement et routage, puis vérifiez l'opération négociée. eMMC partage des pins avec FSPI0 ; ce ne sont pas des interfaces de démarrage indépendantes qui peuvent occuper les mêmes pins simultanément.

## Traiter CMD, D0 et réinitialiser séparément {#treat-cmd-d0-and-reset-separately}

VCCIO0 est fixé à 1.8V; connectez les sources de mémoire et d'IO selon ses propres spécifications et séquences. CMD nécessite une traction externe de 10k. Réserver une traction de 10k. . sur D0; d'autres lignes de données utilisent des tractions internes dans la référence. Placez la résistance CLK 0-. Placez le STRB 0. - près de l'appareil et réservez 47k.--tirage. La réinitialisation contrôlée par GPIO conserve 100nF au niveau de l'appareil. Sans GPIO, RST_n nécessite toujours une traction.

## De l'examen du routage à la validation {#from-routing-review-to-validation}

Appliquer les contraintes ci-dessous et préserver les chemins de retour au sol lors des changements de calque. Vérifiez le démarrage à froid, les lectures/écritures soutenues, le redémarrage et la récupération après une coupure de courant. Enregistrez la partie, le mode bus réel, la version image et les erreurs. L'opération à une fréquence inférieure est un indice diagnostique, et non un substitut aux contrôles de l'approvisionnement et de l'intégrité des signaux.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| Z | 50Ω ±10% |
| CLK -DONNEES | <120mil |
| Longueur du tracé | <3,5pouces |
| Aéroglisseur | ≥2W |
| Recommandé par comptage | ≤2 |
| GND par | ≤ 30mil |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![Matériel RK3576 eMMC : fournitures, pull-ups et routage HS400 · 2-18](/assets/rk3576-hardware-series-2/rk3576-en-p39.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p39.webp)

Original anglais · PDF 39 · 2-18

[![Matériel RK3576 eMMC : fournitures, pull-ups et routage HS400 · 2-19](/assets/rk3576-hardware-series-2/rk3576-en-p40.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p40.webp)

Original anglais · PDF 40 · 2-19

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 Matériel UFS : compatibilité des appareils, séquençage et routage différentiel](/fr/articles/rk3576-ufs-hardware-design/)
