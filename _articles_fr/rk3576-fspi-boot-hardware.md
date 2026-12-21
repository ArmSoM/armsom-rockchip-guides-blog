---
title: 'Matériel de démarrage FSPI RK3576 : NOR/NAND, tension et sélection des puces par défaut'
description: 'RK3576 FSPI matériel de démarrage: NOR/NAND, tension et puce sélection par défaut. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
excerpt: 'RK3576 FSPI matériel de démarrage: NOR/NAND, tension et puce sélection par défaut. Contrôles de circuits, d''acheminement et de validation des PCB, avec des liaisons de développement CM5 et Sige5.'
translation_key: rk3576-fspi-boot-hardware
slug: rk3576-fspi-boot-hardware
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p45.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# Matériel de démarrage FSPI RK3576 : NOR/NAND, tension et sélection des puces par défaut

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1.10; PCB FSPI

## Choisissez un contrôleur et un groupe complet de mux {#choose-a-controller-and-a-complete-mux-group}

Deux contrôleurs FSPI supportent le NOR/NAND avec un fonctionnement SDR 1/2/4-fil. FSPI0 partage des pins avec eMMC et VCCIO0 est 1.8V seulement. FSPI1_M0 utilise VCCIO1 et M1 utilise VCCIO3, avec 1.8V ou 3.3V sélectionnés pour l'ensemble du domaine IO. Ne pas assembler CLK, CS et les données de différents groupes mux.

## Faire de la puce sélection fiable pendant la mise en marche {#make-chip-select-reliable-during-power-up}

D2/D3 nécessite des pull-ups externes de 10k. FSPI1_M0 CSN par défaut est faible et nécessite un pull-up externe : le tableau spécifie 2.2k. Confirmez la référence actuelle BOM et le calendrier. Correspondez l'alimentation flash à son domaine IO et tirez CS haut avec l'approvisionnement. Les modifications de l'étude de démarrage tirent sur GPIO1_B0 et GPIO1_C2; évitez d'utiliser ces derniers pour des applications sensibles.

## Valider l'acheminement et la récupération ensemble {#validate-routing-and-recoverability-together}

Réserve 0.- sur CLK au SoC. Vérifiez 50 Φ routage à une seule extrémité, décalage horloge/données sous 200mil et longueur sous 4inch. Gardez un accès de récupération USB indépendant. Testez flash blanc, une image endommagée, interruption de puissance autour de la programmation et démarrage à froid normal; un téléchargement réussi est insuffisant.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Référence des sources |
| --- | --- |
| FSPI0 | VCCIO0 = 1.8V |
| FSPI1_M0 / M1 | VCCIO1 / VCCIO3 |
| Z | 50Ω ±10% |
| CLK -DONNEES | <200mil |
| Longueur du tracé | <4pouces |

## Chiffres des sources {#source-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 Matériel de démarrage FSPI : NOR/NAND, tension et sélection des puces par défaut · 2-24](/assets/rk3576-hardware-series-2/rk3576-en-p45.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p45.webp)

Original anglais · PDF 45 · 2-24

[![Matériel de démarrage FSPI RK3576 : NOR/NAND, tension et sélection des puces par défaut · 2-25](/assets/rk3576-hardware-series-2/rk3576-en-p47.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p47.webp)

Original anglais · PDF 47 · 2-25

## Le chemin du développement ArmSoM {#armsom-development-path}

CM5 réduit la conception de calcul-core répété sur des supports personnalisés; Sige5 fournit un point de départ pour l'évaluation logicielle et périphérique. Vérifier les interfaces exposées, les broches de connecteur, les tensions et le support d'image dans la documentation de la carte plutôt que de les déduire des fonctionnalités SoC.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Continuer la lecture {#continue-reading}

- [RK3576 conception matérielle: 30 sujets](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 Matériel UFS : compatibilité des appareils, séquençage et routage différentiel](/fr/articles/rk3576-ufs-hardware-design/)
- [RK3576 Cartes SD et SDIO Wi-Fi : commutation de tension, alimentation et disposition RF](/fr/articles/rk3576-sdio-wifi-hardware/)
