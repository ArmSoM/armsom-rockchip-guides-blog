---
title: 'RK3588 Fiche technique V1.4: téléchargement, diagramme de blocs, guide de paquet et électrique'
description: 'RK3588 Fiche technique V1.4: téléchargement, diagramme de blocs, paquet et guide électrique. Spécifications, conseils d''intégration et idées d''application illustrées.'
excerpt: 'RK3588 Fiche technique V1.4: téléchargement, diagramme de blocs, paquet et guide électrique. Spécifications, conseils d''intégration et idées d''application illustrées.'
translation_key: rk3588-datasheet-v14
slug: rk3588-datasheet-v14
lang: fr
date: '2026-11-02'
last_modified_at: '2026-12-01'
author: ArmSoM
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- AIM7
- Sige7
- LM7
- Rockchip
- ArmSoM
image: /assets/rk3588/block-diagram.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

**RK3588 La fiche technique V1.4, révisée en 2022-05-24, contient 34 pages** sur les caractéristiques, le paquetage, les broches, les conditions électriques et la gestion thermique. Il s'agit d'un guide de lecture et de conception, pas d'une traduction linéaire. Le fichier original complet reste disponible.

[Télécharger la fiche technique originale de RK3588 V1.4 PDF](/assets/rk3588/Rockchip-RK3588-Datasheet-V1.4-20220524.pdf)

## Carte des documents {#document-map}

| Pages | Sommaire | Utilisation |
|---|---|---|
| 6–16 | CPU, mémoire, NPU, vidéo, affichage et interfaces | Architecture du système et revue des caractéristiques |
| 16 | Diagramme de blocs | Blocs et multiplexage |
| 17–19 | Marquage, dimensions du colis, MSL et matériau à bille | Référence de l'emballage/de la fabrication |
| 19–27 | Tableau des numéros d'épingle | Signaux SoC et domaines de puissance |
| 28 | Cotes maximales absolues | Limites, points de fonctionnement non recommandés |
| 29–33 | Conditions recommandées et caractéristiques de l'interface | Conception de la puissance et du signal |
| 34 | Gestion thermique | Référence avec conditions énoncées |

## Architecture et calcul {#architecture-and-compute}

![Schéma de bloc RK3588 V1.4](/assets/rk3588/block-diagram.webp)

Quatre cœurs A76 et quatre A55 partagent 3MB L3 ; chacun des A76 a 512KB L2 et chacun des A55 128KB L2. Quatre canaux 16 bits supportent LPDDR4/4X/5 avec un espace d'adresse jusqu'à 32GB. Le NPU à trois cœurs est évalué jusqu'à 6 TOPS, avec INT4/INT8/INT16, FP16, BF16 et TF32 énumérés. Les formats de puce ne garantissent pas chaque combinaison d'opérateur dans chaque version d'outil.

## Vidéo, ISP et ambiguïtés de source {#video-isp-and-source-ambiguities}

Les rubriques détaillées précisent le décodage H.265/VP9/AVS2 8K60, H.264 8K30 et AV1 4K60, plus l'encodage H.264/H.265 8K30. Les modes FSI comprennent le double-ISP 48M@15 et 32M@30, et le seul-ISP 16M@30; conserver la résolution complète et le mode lors de leur application.

La sous-section JPEG Decoder à la page 9 se termine par -Embed quatre unités d'encodeurs, ce qui est incompatible avec son entête. Ce guide ne le modifie pas silencieusement en quatre décodeurs; l'original demeure dans le PDF et nécessite des précisions pour la conception. Les pages publiques et le PDF diffèrent également dans les descriptions des API graphiques, des ISP et des DP. Ce guide ancre ses revendications à la révision nommée sans l'appeler le dernier document.

## Emballage et dimensions {#package-and-dimensions}

![Marquage et vue en haut, page 17](/assets/rk3588/marking-top.webp)

![Vue du bas et du côté, page 18](/assets/rk3588/package-bottom-side.webp)

![Tableau des dimensions de l'emballage, page 19](/assets/rk3588/package-dimensions.webp)

FCBGA1088L a un corps 23×23mm, un diamètre nominal de la boule 0.36mm et un pitch 0.65mm, MSL3 et un matériau de la boule SnAgCu. Les révisions techniques de V1.4 comprennent les dimensions des paquets et le diagramme. Construisez une empreinte PCB à partir de tolérances complètes et de fichiers de conception officiels, pas seulement des dimensions nominales.

## Conception électrique et thermique {#electrical-and-thermal-design}

La page 30 indique la fréquence maximale du processeur sous 2.2–2.4GHz, le processeur/NPU sous 1000MHz et le fonctionnement ambiant sous 0–80°C. Ce sont les conditions de cette révision, et non les garanties d'horloges maximales soutenues sur chaque carte.

La page 34 nécessite une température de jonction inférieure à 125°C et énumère γJA=8.7, φJB=3.5 et σJC=0.12°C/W. Le texte les appelle références de simulation, avec un PCB de 10 couches 114×101mm et 25°C ambiant, sous réserve de validation physique. Elles ne peuvent pas être appliquées directement aux modules de dissipateurs thermiques, boîtiers ou LM7/AIM7. Les junctions et la température ambiante sont différentes.

## Utilisation avec le matériel ArmSoM {#using-it-with-armsom-hardware}

Les utilisateurs de Sige7 devraient commencer par la puissance et le refroidissement de la carte. Les cartes porteuses AIM7 nécessitent un examen du connecteur de module; les conceptions LM7 exigent l'empreinte du module LGA et les spécifications d'approvisionnement. Les boules SoC ne sont pas des broches de connecteurs module. Les paramètres électriques n'ont pas été testés ici, et les marquages PDF et originaux sont conservés.

## Série et liens de produits {#series-and-product-links}

- [RK3588 expliqué: huit cœurs CPU, NPU 6 TOPS et expansion à grande vitesse](/fr/articles/rk3588-chip-guide/)
- [AIM7 en tant qu'alternative Jetson Nano/Orin: examen matériel et migration RKNN](/fr/articles/aim7-jetson-nano-orin-alternative/)
- [Sige7 et LM7: six chemins d'application RK3588 du prototype au produit](/fr/articles/sige7-lm7-rk3588-applications/)
- [ArmSoM AIM7](https://docs.armsom.org/armsom-aim7) · [Sige7](https://docs.armsom.org/armsom-sige7) · [LM7](https://docs.armsom.org/armsom-lm7)

## Références {#references}

- [Rockchip RK3588](https://www.rock-chips.com/a/en/products/RK35_Series/2022/0926/1660.html)
- [ArmSoM AIM7](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://docs.armsom.org/armsom-lm7)
- [modules Jetson NVIDIA](https://developer.nvidia.com/embedded/jetson-modules)
- [Coffret d'outils RKNN2](https://github.com/airockchip/rknn-toolkit2)


<!-- datasheet-related-20261110 -->
## Autres fiches techniques de puces {#other-chip-datasheets}

Ces liens supportent la lecture de la plate-forme croisée; les conditions électriques et les broches ne sont pas interchangeables.

- [RK3506B](/fr/articles/rk3506b-datasheet-v10/)
- [RK3576](/fr/articles/rk3576-datasheet-v10/)
- [RK3528](/fr/articles/rk3528-datasheet-v10/)
- [RK3568](/fr/articles/rk3568-datasheet-v12/)
- [RK730](/fr/articles/rk730-audio-codec-design/)
