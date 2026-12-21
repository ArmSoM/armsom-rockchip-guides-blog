---
title: 'Fiche technique RK3572 V1.1: spécifications, interfaces et modifications de révision'
description: V1.1 Vulkan, DRAM restrictions, affichage des ports et données de paquets, avec une séparation claire entre les spécifications SoC et la planification ArmSoM Zero5.
excerpt: V1.1 Vulkan, DRAM restrictions, affichage des ports et données de paquets, avec une séparation claire entre les spécifications SoC et la planification ArmSoM Zero5.
translation_key: rk3572-datasheet-v10
slug: rk3572-datasheet-v10
lang: fr
date: '2026-11-02'
author: Rédaction ArmSoM
category: production
products: []
tags:
- RK3572
- conception matérielle
- ArmSoM
image: /assets/rk3572-hardware-20261119/rk3572-v11-block.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Applicabilité {#applicability}

Ce guide prend en charge la conception et l'évaluation de panneaux RK3572 pour le projet ArmSoM Zero5. Il utilise le guide de conception du matériel RK3572 V1.1 et le paquet matériel fourni. Les interfaces SoC ne sont pas nécessairement exposées sur une carte. Les configurations finales Zero5, les systèmes d'exploitation et les versions du noyau doivent être vérifiés en fonction de la documentation pour la révision matérielle spécifique. Aucune mesure matérielle ArmSoM n'a été effectuée pour cet article.

La sélection RK3572 dépend de la combinaison de processeur, NPU, multimédia et interfaces. Capacité de puce séparée, multiplexage PHY et implémentation de carte avant de choisir la mémoire, le stockage et les connecteurs. Cette page passe à V1.1 tout en conservant son URL existante, de sorte que les références antérieures restent utiles.

## Ce qui a changé de V1.0 à V1.1 {#what-changed-from-v10-to-v11}

| Article | Spécification et limite |
|---|---|
| API GPU | Vulkan 1.2 → Vulkan 1.4 |
| LPDDR4 / LPDDR4X | Ajout de la restriction : R17 n'est pas supporté lorsque le numéro de classement est 2. La limite de capacité ne valide pas chaque organisation DRAM. |
| VidéoPort1 | 2048 × 1080 à 60 Hz, 8 bits |

La source est la `Rockchip RK3572 Datasheet V1.1-20260413.pdf` de 47 pages. L'article précédent utilisait V1.0 (2026-03-24, 51 pages). Un changement de compte de page n'implique pas un changement proportionnel dans la fonctionnalité de puce. Les nouvelles valeurs et conditions ont priorité; v10 dans l'URL est conservé uniquement pour la continuité des liens.

[![Schéma de bloc fonctionnel RK3572](/assets/rk3572-hardware-20261119/rk3572-v11-block.webp)](/assets/rk3572-hardware-20261119/rk3572-v11-block.webp)

* Diagramme de bloc fonctionnel RK3572*

## CPU, GPU, NPU et mémoire {#cpu-gpu-npu-and-memory}

| Article | Spécification et limite |
|---|---|
| CPU | 2 × Cortex-A73 + 6 × Cortex-A53; ARMv8-A |
| Groupes de processeurs | 2 × A73 / 4 × A53 / 2 × A53; L2: 512 / 512 / 256 KB respectivement |
| GPU | Mali-G310V2 MC1; OpenGL ES 3.2; OpenCL 3.0 Profil complet; Vulkan 1.4 |
| NPU | 4 TOPS (INT8 Sparse); INT4/INT8/INT16; FP4/FP8/FP16/BF16; W4A16 |
| DRAM | LPDDR4/4X-4266; LPDDR5/5X-5500; 32 bits; ≤16 GB; ≤4 rangs |
| MCU | RISC-V Nuclei N320; 24 KB ILM; 8 KB I-cache; 8 KB D-cache |

Lisez 4 TOPS avec sa qualification INT8 Sparse ; ce n'est pas le débit de chaque modèle. La figure 16 GB est une limite d'adresse, et non une option de mémoire Zero5. Vitesse du modèle, bande passante de mémoire, refroidissement et puissance du système nécessitent la validation sur une carte, un firmware et un modèle spécifiques.

## Codecs vidéo, affichage et entrée d'image {#video-codecs-display-and-image-input}

| Article | Spécification et limite |
|---|---|
| H.265 / VP9 / AV1 / AVS2 décodeur | 8K @ 30 / 4K @ 120 |
| H.264 décodeur | 4K @ 60 |
| Code H.264 / H.265 | 4K @ 40 |
| JPEG | 4K @ 60 |
| ISP | 12 députés |
| VidéoPort0 | 4096 × 2160 à 60 Hz; 10 bits |
| VidéoPort1 | 2048 × 1080 à 60 Hz; 8 bits |
| HDMI / eDP | HDMI 2.1 / eDP 1,3 Combo PHY; HDMI ≤4K @ 60 |
| MIPI-DSI | 4 voies; 2,5 Gbit/s/lane |
| MIPI CSI | 2 × 4 voies D-PHY; DVP |

Le décodage maximal, la bande passante de sortie et les affichages simultanés sont des limites distinctes. Le diagramme de bloc V1.1 indique toujours le décodeur -4K Video Decoder, alors que son texte énumère 8K@30. Ce tableau suit les spécifications de codec textuel et de taux de cadre. Le guide matériel , par exemple, 4096×2160@60 plus 2560×1600@60 est en conflit avec la limite de la fiche technique , VideoPort1. Cette combinaison n'est pas promise ici; vérifier la spécification formelle de silicium et BSP réel.

## Stockage, périphériques et paquets {#storage-peripherals-and-package}

| Article | Spécification et limite |
|---|---|
| Stockage | eMMC 5.1; UFS 2.0 HS-G3 ×2; SDMMC; FSPI 1/2/4/8-bit |
| Réseau | 2 × GCAC |
| USB | 2 × USB 3.0 / USB 2.0 DRD |
| I/S à basse vitesse | 12 × UART; 10 × I2C; 5 × SPI; 4 × CAN; 16 × PWM |
| Forfait | FCCSP550L; 14,3 × 15.5 mm; boule 0.25 mm; hauteur 0,42 / 0,52 / 0.65 mm |
| Assemblée | MSL 3; SnAgCu |
| Température de jonction | <125 °C |
| Coefficients thermiques | -JA / -JB / -JC / -JT: à déterminer |

Les comptages d'interfaces nécessitent les diagrammes de mux. V1.1 énumère deux interfaces PCIe/SATA/USB Combo et une interface PCIe/SATA Combo. Ce sont trois chemins PHY multiplexés, et non trois contrôleurs indépendants. Le guide décrit deux contrôleurs PCIe, deux contrôleurs SATA et trois PHY partagés. Les articles de circuit de cette série suivent que le contrôleur cartographie et ne comptent pas les positions mux alternatives comme ports indépendants. Les coefficients thermiques restent à déterminer, de sorte que les calculs du dissipateur thermique ne doivent pas utiliser la résistance thermique inventée.

## Produits ArmSoM et prochaines étapes {#armsom-products-and-next-steps}

Pour un produit compact RK3572, commencez par le plan de facteur de forme zéro ArmSoM. Vous trouverez la liste des interfaces d'affichage, de stockage, de réseau et de puissance dont vous avez besoin. L'article de planification n'est pas une spécification de modèle publiée ou un schéma final. Utilisez le catalogue officiel des produits et Docs lors de la sélection d'une plateforme disponible et de la vérification de ses interfaces.

- [RK3572 / ArmSoM Zero product plan](/fr/articles/rockchip-rk3572-armsom-zero-preview/)
- [ArmSoM](https://www.armsom.org/category/all-products) · [ArmSoM Docs](https://docs.armsom.org/)

## Chemin de lecture dans cette série {#reading-path-through-this-series}

- [RK3572 fiche technique V1.1: spécifications, interfaces et modifications de révision](/fr/articles/rk3572-datasheet-v10/)
- [RK3572 conception matérielle: de la sélection de référence à la validation de premier plan](/fr/articles/rk3572-hardware-design-series/)
- [Système minimum RK3572 : horloge 24 MHz, réinitialisation, démarrage et up UART](/fr/articles/rk3572-minimum-system-bringup/)
- [RK3572 : domaines, options RK806-5 et double-PMIC](/fr/articles/rk3572-power-domains-pmic/)
- [Conception de la DDR RK3572: circuits LPDDR4X et LPDDR5 et contraintes en matière de PCB](/fr/articles/rk3572-ddr-circuit-pcb/)
- [Configuration DDRBIN RK3572 : modèles, sélection ADC et profils multiples](/fr/articles/rk3572-ddrbin-adc-configuration/)
- [RK3572 stockage et démarrage: câblage et alimentation eMMC, UFS et FSPI](/fr/articles/rk3572-storage-boot-design/)
- [RK3572 USB et Type-C: programmation, rôles et détection de puissance](/fr/articles/rk3572-usb-typec-power-design/)
- [RK3572 PCIe et SATA: multiplexage, horloges et routage Combo PHY](/fr/articles/rk3572-high-speed-interface-design/)
- [RK3572 affiche et caméras: HDMI, eDP, MIPI et correspondance de tension](/fr/articles/rk3572-display-camera-design/)
