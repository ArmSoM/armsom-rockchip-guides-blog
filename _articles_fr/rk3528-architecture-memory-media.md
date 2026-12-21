---
title: 'Architecture RK3528 : mémoire, vidéo 4K et PHYs partagés'
description: RK3528 V1.0 CPU, DDR, codec et spécifications d'interface avec des limites de niveau de carte pour les projets Sige1.
excerpt: RK3528 V1.0 CPU, DDR, codec et spécifications d'interface avec des limites de niveau de carte pour les projets Sige1.
translation_key: rk3528-architecture-memory-media
slug: rk3528-architecture-memory-media
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige1
tags:
- RK3528
- fiche technique
- conception matérielle
- ArmSoM
image: /assets/datasheet-series-20261110/rk3528-datasheet-p14.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Cet article utilise la révision de la fiche technique spécifiée. Les valeurs sont des spécifications du fournisseur, et non des mesures ArmSoM; aucune nouvelle validation matérielle n'a été effectuée. Vérifiez la révision de silicium, le schéma de carte, SDK/BSP, le noyau et les pilotes. Les explications et les tableaux modifiables aident à lire; consultez le PDF original pour connaître la spécification complète et les définitions de bits non développées ici.

**RK3528 · Rockchip RK3528 Fiche technique V1.0-20230522.pdf · PDF 6–14.**


[![Architecture RK3528 : mémoire, vidéo 4K et PHYs partagés](/assets/datasheet-series-20261110/rk3528-datasheet-p14.webp)](/assets/datasheet-series-20261110/rk3528-datasheet-p14.webp)

* Figure originale en anglais, source PDF p. 14.*


## Calculer et démarrer les ressources {#compute-and-boot-resources}

RK3528 cible le traitement des médias et la connectivité. Cette révision ne énumère pas un NPU dédié; une autre puce , les spécifications AI ne peut pas lui être transférée.

| Article | Spécification / note de source |
|---|---|
| CPU | 4 × Cortex-A53 · Armv8-A · NEON/FPU · TrustZone |
| GPU | Mali-450 · OpenGL ES 1.1/2.0 · OpenVG 1.1 |
| SRAM | 64 KB + PMU 8 KB |
| MCU | Cortex-M0 · 8 KB TCM |
| Boot | SPI / eMMC / SDMMC; téléchargement USB |
| Horloges | 24 MHz référence · 5 PLL |
| Domaines de tension | ARM / GPU / LOGIC / PMU |
| DMA | 3 DMAC; 8 canaux / 32 requêtes / 2 sorties d'interruption chacune |
| Sécurité | SHA-1/224/256, MD5, SM3, HMAC, AES-128/192/256, DES/TDES, SM4; PKA ≤4096 bit; 16 régions de DDR |



## Mémoire et stockage {#memory-and-storage}

L'interface 32 bits et le plafond 4 GB décrivent le contrôleur, pas toutes les mémoires intégrées de Sige1. Les types de DDR sont des modèles alternatifs. Le support de démarrage, la tension du bus et le firmware doivent correspondre à la carte.

| Article | Spécification / note de source |
|---|---|
| DDR | 32 bits · ≤4 GB · DDR3/DDR3L/LPDDR3/DDR4/LPDDR4/LPDDR4X |
| eMMC | 5.1 · HS400 · file d'attente de commande · 1/4/8 bit |
| SDMMC | SD 3.0 / MMC 4.51 · 4 bits |
| FSPI | 1/2/4 bits |



## Vidéo, graphiques et affichage {#video-graphics-and-display}

Le décodage, le code et l'affichage sont des limites distinctes. Vérifiez le codec, la profondeur du bit, le taux d'image, la bande passante et la sortie ensemble; le décodage 4K ne prouve pas toutes les combinaisons simultanées.

| Article | Spécification / note de source |
|---|---|
| 4K décodage | H.264 BP/MP/HP L5.1 + MVC; H.265 Main/Main10 L5.1 Haut niveau; AVS2 · 4K×2K @60 |
| Autres décodages | MPEG-1/2/4, AVS/AVS+, VC-1 · 1080p60; H.263 · 576p60 |
| Encodage vidéo | H.264 HP L4.2 / H.265 Principal L4.1 Niveau élevé · 1080p60 |
| JPEG | 48×48–8176×8176 · 76 Mpixel/s · ROI · 400/420/422/440/411/444 |
| 2D | Entrée ≤8192×8192; sortie ≤4096×4096; rotation 0/90/180/70°, miroir, alpha |
| VDPP | Entrée YUV420/422; sortie YUV444 également listée; largeur de déentrelacement ≤1920; DMSR / ZME |
| HDMI | 2.0b · 4K 10 bits @60 · HDR10 / HLG / HDR Vivid |
| CVBS | 480i / 576i |
| Affiche les calques | 1 cluster + 4 couches intelligentes |



## PHYs partagés et interfaces de contrôle {#shared-phys-and-control-interfaces}

La source fournit USB 2.0 Host + USB 2.0 OTG + PCIe, ou USB 2.0 Host + USB 3. N'ajoutez pas USB 3 et PCIe dans ces alternatives. Bien que la section PCIe mentionne à la fois 2.1 et la spécification de base 3.0, les tarifs explicites ne sont que 2,5/5,0 Gbit/s, une voie, mode RC; la vitesse Gen3 n'est pas établie.

| Article | Spécification / note de source |
|---|---|
| Ethernet | 1 × 10/100/1000 MAC (RGMII/RMII) + 1 × 10/100 MAC/PHY |
| PCIe | x1 RC · 2,5 / 5,0 Gbit/s |
| UART | 8 · ≤4 Mbit/s |
| I2C | 8 · 100/400 kbit/s · Adresse 7/10-bit |
| SPI | 2 |
| PWM | 8 × 32 bits; IR: PWM3/PWM7 |
| SARADC | 10 bits · 4 entrées à une seule extrémité · ≤1 MS/s |
| TS | 2 entrées; 2 PTI, chacun 96 PID / 32 PES-ES / 16 PCR / 96 filtres de section; 1 PVR |
| ISO7816 | T0 / T1 |



## Questions de routage audio et de source {#audio-routing-and-source-issues}

SAI0/1 utiliser GPIO, SAI2 est le chemin de transmission interne du Codec et SAI3 est le chemin de transmission HDMI; quatre blocs ne sont pas quatre ports externes. CAN×4 apparaît dans le diagramme sans détail de la caractéristique correspondante. L'unité de texte HDMI 10.2bps est incomplète. La résolution de température diffère également d'une section à l'autre; voir l'article électrique. Ceux-ci ne sont pas convertis silencieusement en spécifications confirmées.

| Article | Spécification / note de source |
|---|---|
| SAI0/2 | 2 canaux; SAI2 TX seulement |
| SAI1/3 | 8 canaux; SAI3 TX seulement |
| SAI | 16–32 bits · ≤192 kHz |
| PDM | 8 canaux · 16-24 bits · ≤192 kHz |
| SPDIF | HDMI / GPIO |
| DAC | 24 bits · 8/12/16/24/32/44,1/48/96 kHz |



## Produits ArmSoM et limites d'application {#armsom-products-and-application-limits}

Sige1 est le point d'entrée du produit RK3528. Les capacités de puce ne signifient pas que chaque interface est exposée sur la carte; utilisez la documentation Sige1 pour les connecteurs, les tensions, les images et les assignations de broches.

- [Sige1](https://www.armsom.org/sige1) · [Docs](https://docs.armsom.org/armsom-sige1)

## Série de fiches techniques et PDF original {#datasheet-series-and-original-pdf}

- [RK3528 aperçu](/fr/articles/rk3528-datasheet-v10/)
- [Architecture RK3528 : mémoire, vidéo 4K et PHYs partagés](/fr/articles/rk3528-architecture-memory-media/)
- [Paquet et broches RK3528: toutes les assignations de 401 boules](/fr/articles/rk3528-package-pin-reference/)
- [RK3528 guide électrique et thermique: alimentation, I/O et résistance thermique](/fr/articles/rk3528-electrical-power-thermal/)
- [Télécharger le PDF complet original](/assets/datasheet-series-20261110/Rockchip-RK3528-Datasheet-V1.0-20230522.pdf)
