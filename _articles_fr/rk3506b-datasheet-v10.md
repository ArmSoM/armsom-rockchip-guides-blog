---
title: 'RK3506B Fiche technique V1.0: téléchargement, architecture, broches et conception électrique'
description: Cet article fournit la fiche technique V1.0 de RK3506B, datée du 2024-08-16, 50 pages**, ainsi qu'un guide de lecture technique couvrant l'architecture, le paquetage, les broches, les conditions électriques et la conception thermique.
excerpt: Cet article fournit la fiche technique V1.0 de RK3506B, datée du 2024-08-16, 50 pages**, ainsi qu'un guide de lecture technique couvrant l'architecture, le paquetage, les broches, les conditions électriques et la conception thermique.
translation_key: rk3506b-datasheet-v10
slug: rk3506b-datasheet-v10
lang: fr
date: '2026-11-02'
last_modified_at: '2026-12-01'
author: ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK3506J
- RK3506B
- CM1
- Forge1
- Rockchip
- ArmSoM
image: /assets/rk3506/rk3506b-block.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![Illustration originale — RK3506B V1.0](/assets/rk3506/rk3506b-block.webp)

Cet article fournit la fiche technique V1.0 de RK3506B, datée du 2024-08-16, 50 pages**, ainsi qu'un guide de lecture technique couvrant l'architecture, le paquetage, les broches, les conditions électriques et la conception thermique. Ce n'est pas une traduction ligne par ligne; consultez le PDF original pour des tables complètes multiplexes et électriques.

**CM1 et Forge1 utilisent RK3506J. Ce document RK3506B ne peut pas approuver la compatibilité de la tension, de la température, de la fréquence ou de la broche J.**

## Télécharger et lire la carte {#download-and-reading-map}

[Télécharger la fiche technique originale de RK3506B V1.0 PDF](/assets/rk3506/Rockchip-RK3506B-Datasheet-V1.0-20240816.pdf)

| Pages | Contenu | Objectif de l'examen |
|---|---|---|
| 7–14 | Architecture et caractéristiques | CPU, mémoire, affichage, audio, périphériques |
| 15–17 | Emballage et marquage | FBGA333L, orientation, dimensions, tolérances |
| 17–26 | Liste des numéros d'épingle | Affectations de boules et noms multiplexés |
| 26–41 | Puissance et fonctions d'exploitation | Domaines, tirages, multiplexage |
| 41–44 | Matrice IO et FLEXBUS | Exemples de cartographie ADC/DAC/DVP/QSPI à écran LCD |
| 45–49 | Caractéristiques électriques | Limites absolues, conditions recommandées, niveaux |
| 50 | Gestion thermique | Température de jonction et paramètres non spécifiés |

## Architecture RK3506B {#rk3506b-architecture}

Trois cœurs Armv7-A Cortex-A7 supportent NEON et VFPv4-D32. Le document énumère le cache d'instructions 16KB L1, le cache de données 16KB L1 et le cache de données 128KB L2, plus Cortex-M0, Mailbox, Spinlock et DMA. Consultez le SDK correspondant pour l'attribution des tâches.

L'interface 16 bits DDR2/DDR3/DDR3L adresse jusqu'à 1024MB. Le stockage comprend les SPI NOR/NAND et SD/MMC; le document énumère eMMC 4.51, SD3.0, SDIO3.0 et un bus 4 bits. Un conseil n'a pas besoin de remplir chaque support.

Les capacités d'affichage comprennent jusqu'à 1280×1280@60fps, deux voies MIPI à 1.5Gbps/lane, RGB/MCU et BT.656/BT.1120. Le moteur 2D supporte l'échelle, la rotation, le miroir et le mélange alpha. Vérifiez la concordance et partage de broches séparément.

## Conception de l'emballage et des PCB {#package-and-pcb-design}

![Marquage RK3506B et vue supérieure du paquet, page d'origine 15](/assets/rk3506/rk3506b-marking-top.webp)

![RK3506B vues en bas et en côté, page d'origine 16](/assets/rk3506/rk3506b-bottom-side.webp)

Le paquet est FBGA333L, niveau de sensibilité à l'humidité 3, avec le matériau de la balle SnAgCu. Utilisez des dessins pour comprendre l'orientation, mais créez des empreintes de pas à partir de la table des dimensions et des fichiers de paquets actuels, et non des mesures prises à partir d'une image web.

## Conditions recommandées par rapport aux limites {#recommended-conditions-versus-limits}

| Article | RK3506B V1.0 |
|---|---|
| TA ambiante recommandée | −20 / 25 / 80°C, min/typ/max |
| Température de stockage | −40 à 125°C |
| Température maximale de jonction | 125°C; chapitre thermique nécessite de rester en dessous |
| Fourniture de processeurs | Recommandé min 0.81V, type 0.9V, max TBD |
| αJA, αJB, αJC, αJT | Tous à déterminer |

Ne pas remplacer les TBD par des estimations. La junction maximale n'est pas la température ambiante de fonctionnement; les conditions de stockage ne sont pas alimentées. Le maximum de fourniture de CPU non spécifié ne doit pas être emprunté à une autre variante.

## Questions de source retenues {#source-issues-retained}

À la page 49, la ligne de résolution de l'ADC du CODEC donne 24 avec une unité °C, tandis que la section de fonctionnalité indique un ADC 24 bits. Traiter cela comme un problème non résolu d'unité source, et non comme une spécification de température. Cinq composants SAI comprennent des connexions internes et ne signifient pas cinq ports audio externes indépendants.

Avant la mise en œuvre, vérifier la puce exacte, la documentation publiée, BSP, séquençage de puissance, multiplexage, schéma et mesures. Aucun essai de matériel électrique ou thermique ArmSoM n'a été effectué pour cet article.

## Articles connexes et ressources officielles {#related-articles-and-official-resources}

- [RK3506J expliqué: équipements HMI industriels et connectés](/fr/articles/rk3506j-chip-guide/)
- [ArmSoM CM1: un module RK3506J pour votre terminal industriel](/fr/articles/cm1-rk3506j-industrial-module/)
- [ArmSoM Forge1: développer des passerelles industrielles, HMI et acquisition de données](/fr/articles/forge1-industrial-hmi-gateway/)
- [Rockchip RK3506](https://www.rock-chips.com/a/cn/product/RK35xilie/2025/1208/2125.html)
- [ArmSoM CM1](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://docs.armsom.org/armsom-forge1)
- [ArmSoM](https://www.armsom.org/)


<!-- datasheet-related-20261110 -->
## Autres fiches techniques de puces {#other-chip-datasheets}

Ces liens supportent la lecture de la plate-forme croisée; les conditions électriques et les broches ne sont pas interchangeables.

- [RK3576](/fr/articles/rk3576-datasheet-v10/)
- [RK3588](/fr/articles/rk3588-datasheet-v14/)
- [RK3528](/fr/articles/rk3528-datasheet-v10/)
- [RK3568](/fr/articles/rk3568-datasheet-v12/)
- [RK730](/fr/articles/rk730-audio-codec-design/)
