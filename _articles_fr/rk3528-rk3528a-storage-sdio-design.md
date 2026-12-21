---
title: 'RK3528 / RK3528A stockage et interfaces sans fil: eMMC, FSPI, SDMMC et SDIO'
description: 'RK3528 / RK3528A stockage et interfaces sans fil: eMMC, FSPI, SDMMC et SDIO. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
excerpt: 'RK3528 / RK3528A stockage et interfaces sans fil: eMMC, FSPI, SDMMC et SDIO. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
translation_key: rk3528-rk3528a-storage-sdio-design
slug: rk3528-rk3528a-storage-sdio-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige1
tags:
- RK3528
- RK3528A
- conception matérielle
image: /assets/localized/figures/en/562003e82eddaa67d5c1.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3528 / RK3528A stockage et interfaces sans fil: eMMC, FSPI, SDMMC et SDIO

Ce sujet d'ingénierie est basé sur les guides matériels chinois RK3528 V1.0 (2023-05-25) et RK3528A V1.0 (2023-07-12) ; il ne s'agit pas d'une traduction textuelle des deux PDF. Les chapitres examinés sont étroitement alignés, ce qui n'établit pas la compatibilité des puces d'entrée. Le [document officiel de la carte Sige1](https://docs.armsom.org/armsom-sige1) identifie RK3528 dans ArmSoM [Sige1](https://www.armsom.org/sige1), fournissant un produit pour évaluer les applications connexes. Ceci ne permet pas d'identifier Sige1 comme une carte RK3528A ou d'établir l'interchangeabilité des puces. Les circuits de référence SoC ne sont pas le schéma Sige1. Confirmer les pins, le paquet, BSP/SDK, le noyau et la révision de la carte pour le produit réel. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**§2.1.7 à 2.1.8; §2.3.1; PDF 32–36, 50–54, 145–147**

## Plan eMMC et FSPI en tant que ressources partagées {#plan-emmc-and-fspi-as-shared-resources}

eMMC et les pins de partage FSPI dans VCCIO1_VCC (1.8V/3.3V); ne les traitez pas comme deux interfaces inconditionnellement concurrentes. eMMC prend en charge 5.1, 1/4/8bit et HS400. Préserver les pull-ups externes de 10k. . sur CMD et D0, 22. . sur CLK au SoC, et 0. . sur Strobe au eMMC avec la possibilité d'une traction de 47k. Une seule alimentation en IO SoC ne supprime pas les exigences de séquençage du périphérique mémoire. Les substitutions de périphériques nécessitent également une liste de support et un examen du logiciel de démarrage.

## Utiliser FSPI pour le stockage des démarrages {#use-fspi-for-boot-storage}

FSPI prend en charge les modes série NOR/NAND, SDR et 1/2/4-fil; les guides découragent son utilisation pour les périphériques SPI ordinaires. L'alimentation Flash doit correspondre à son domaine IO. Réserve 10k-.. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . Les références de routage eMMC sont 50±10%, CLK/STRB-to-data inadéquation <120mil, longueur <3in et de préférence pas plus de deux vias. L'IPSF utilise 50-±10%, l'inadéquation CLK-to-data <200mil et la longueur <4in. Appliquer des limites au canal complet, y compris les connecteurs et les panneaux de fil.

## Démarrage SDMMC séparé du sans fil SDIO {#separate-sdmmc-boot-from-sdio-wireless}

SDIO0/1 appartiennent à VCCIO0/VCCIO3 et ne prennent pas en charge le démarrage du système; SDMMC dépend également de l'état SDMMC_DET échantillonné. Données SDMMC, commande et horloge utilisent les résistances de la série 22-. Gardez 22 . sur SDIO CLK; décidez de la résistance des données/commandes à l'intégrité du signal à courte distance. Le routage SDMMC/SDIO utilise 50-±10%, un décalage de l'horloge aux données <120mil; longueur <4in pour 50MHz<CLK=200MHz et <6in pour CLK=50MHz. L'intégration sans fil nécessite également une direction UART/PCM, une amplitude 32.768kHz et des contrôles d'appariement d'antennes; préserver les antennes.

## Incohérence de la résistance de l'horloge eMMC {#emmc-clock-resistor-inconsistency}

La figure 2-23 de la page 33 du PDF indique la résistance CLK 0. Le texte conserve la recommandation du tableau et l'image reste inchangée. Résoudre la population réelle à travers le dispositif sélectionné, les mesures BSP et la forme d'onde plutôt que d'éditer silencieusement le diagramme source.

## Paramètres de référence {#reference-parameters}

| Article | Valeur de la source |
| --- | --- |
| Longueur eMMC | <3in |
| Longueur de l'IPF | <4in |
| eMMC CMD / D0 pull-up | 10kΩ |
| Démarrement SDIO | Non pris en charge |


## Illustrations et lieux de provenance {#source-illustrations-and-locations}

Aucun original anglais correspondant n'a été fourni. Les quatre langues utilisent les chiffres PDF chinois ci-dessous, étiquetés séparément par puce et page physique; les images RK3528 ne sont pas présentées sous forme d'images RK3528A.

[![RK3528 · RK3528 / RK3528A stockage et interfaces sans fil: eMMC, FSPI, SDMMC et SDIO · PDF 33](/assets/localized/figures/en/562003e82eddaa67d5c1.webp)](/assets/localized/figures/en/562003e82eddaa67d5c1.webp)

RK3528 · CN · PDF 33

[![RK3528 · RK3528 / RK3528A stockage et interfaces sans fil: eMMC, FSPI, SDMMC et SDIO · PDF 52](/assets/rk3528-hardware-series/rk3528-p52.webp)](/assets/rk3528-hardware-series/rk3528-p52.webp)

RK3528 · CN · PDF 52

[![RK3528 · RK3528 / RK3528A stockage et interfaces sans fil: eMMC, FSPI, SDMMC et SDIO · PDF 35](/assets/localized/figures/en/e8ebfa6ca96512cf017d.webp)](/assets/localized/figures/en/e8ebfa6ca96512cf017d.webp)

RK3528 · CN · PDF 35

[![RK3528A · RK3528 / RK3528A stockage et interfaces sans fil: eMMC, FSPI, SDMMC et SDIO · PDF 33](/assets/localized/figures/en/e20eb148771342295177.webp)](/assets/localized/figures/en/e20eb148771342295177.webp)

RK3528A · CN · PDF 33

[![RK3528A · RK3528 / RK3528A stockage et interfaces sans fil: eMMC, FSPI, SDMMC et SDIO · PDF 52](/assets/rk3528-hardware-series/rk3528a-p52.webp)](/assets/rk3528-hardware-series/rk3528a-p52.webp)

RK3528A · CN · PDF 52

[![RK3528A · RK3528 / RK3528A stockage et interfaces sans fil: eMMC, FSPI, SDMMC et SDIO · PDF 35](/assets/localized/figures/en/9b20c2551f0c1bfadac1.webp)](/assets/localized/figures/en/9b20c2551f0c1bfadac1.webp)

RK3528A · CN · PDF 35

## Élaboration et documentation {#development-and-documentation}

Choisissez les produits ArmSoM dans leur propre documentation; cette série ne prétend pas qu'ArmSoM offre une carte RK3528/RK3528A. L'expérience d'interface et de logiciel des cartes ArmSoM existantes peut informer votre workflow, mais ne rend pas ces règles tension, pin ou PCB interchangeables.

- [ArmSoM](https://www.armsom.org/) · [ArmSoM Docs](https://docs.armsom.org/)
- [RK3528 / RK3528A conception matérielle: neuf sujets techniques](/fr/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528 / RK3528A DDR: topologie, rails, règles de swap et PCB](/fr/articles/rk3528-rk3528a-ddr-circuit-routing/)
- [RK3528 / RK3528A USB et PCIe: examen partagé de PHY et de canaux](/fr/articles/rk3528-rk3528a-usb-pcie-design/)
