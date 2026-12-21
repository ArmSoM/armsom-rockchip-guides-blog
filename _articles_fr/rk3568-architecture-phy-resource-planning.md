---
title: 'Architecture RK3568 : DDR, affichages et PHYs partagés'
description: 'RK3568 V1.2 mémoire, médias et PHYs partagés : les nombres de contrôleurs ne sont pas des nombres simultanés de cartes-port.'
excerpt: 'RK3568 V1.2 mémoire, médias et PHYs partagés : les nombres de contrôleurs ne sont pas des nombres simultanés de cartes-port.'
translation_key: rk3568-architecture-phy-resource-planning
slug: rk3568-architecture-phy-resource-planning
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige3
tags:
- RK3568
- fiche technique
- conception matérielle
- ArmSoM
image: /assets/datasheet-series-20261110/rk3568-datasheet-p19.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Cet article utilise la révision de la fiche technique spécifiée. Les valeurs sont des spécifications du fournisseur, et non des mesures ArmSoM; aucune nouvelle validation matérielle n'a été effectuée. Vérifiez la révision de silicium, le schéma de carte, SDK/BSP, le noyau et les pilotes. Les explications et les tableaux modifiables aident à lire; consultez le PDF original pour connaître la spécification complète et les définitions de bits non développées ici.

**RK3568 · Rockchip RK3568 Fiche technique V1.2-20210601.pdf · PDF 7-19.**


[![Architecture RK3568 : DDR, affichages et PHYs partagés](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)

* Figure originale en anglais, source PDF p. 19.*


## Calculer, mémoire et démarrage {#compute-memory-and-boot}

CPU, GPU et NPU sont des ressources séparées. Les spécifications NPU ne déterminent pas directement le taux de trame du modèle; le déploiement de Sige3 nécessite la conversion du modèle, le pilote et la validation de la bande passante. La capacité maximale de DDR n'est pas adaptée.

| Article | Spécification / note de source |
|---|---|
| CPU | 4 × Cortex-A55 · Armv8-A · NEON |
| GPU | Mali-G52 · 1 cœur / 2 moteurs d'exécution |
| NPU | 1 TOPS · INT8/INT16/FP16/BFP16 |
| DDR | 32 bits · ≤8 GB |
| DDR3/DDR3L/LPDDR3 | ≤2133 Mbit/s |
| DDR4/LPDDR4/LPDDR4X | ≤3200 Mbit/s |
| Classement | DDR3/DDR3L/DDR4: 2; LPDDR3/LPDDR4/LPDDR4X: 4 |
| ECC | 8 bit · DDR3/DDR3L/DDR4 |
| eMMC | 5.1 · HS200 · file d'attente de commande · 1/4/8 bit |
| NAND | 8 bits · 4 banques · CCE 70 bits / 1 KB · horloge DDR ≤75 MHz |
| FSPI | 1/2/4 bit DTS · série NOR/NAND/pSRAM/SRAM |
| SRAM | 64 KB + PMU 8 KB |



## Codecs et chemins d'image {#codecs-and-image-paths}



| Article | Spécification / note de source |
|---|---|
| Décoder | H.265 Main10 YUV420 / H.264 Main10 YUV400/420/422 / Profil VP9 0/2: 4096×2304 @60 |
| Autres décodages | VP8/VC-1/MPEG-4/2/1: 1920x1088 @60; H.263: 720x576 @60 |
| Encodage | H.264 BP/MP/HP L4.2: 1920×1080 @60; H.265 MP L4.1: 1920×1080 @60 ou 4096×4096 @10 (tile) |
| JPEG | Code ≤8176×8176 / 76 Mpixel/s; encode ≤8192×8192 / 90 Mpixel/s |
| RGA | Entrée ≤8192×8192; sortie ≤4096×4096; échelle 1/16–16; rotation/miroir |
| MIPI CSI | 1 × 4 voies ou 2 × 2 voies · ≤ 2,5 Gbit/s par voie |
| DVP | 8/10/12/16 bits · ≤150 MHz |
| ISP | ≤4096×2304; HDR à deux cadres |
| VICAP | 4 ID; culture; NV16/NV12 |



## Limites des combinaisons à trois affichages {#limits-of-three-display-combinations}

Les trois produits ont des plafonds différents; on ne peut pas tous les attribuer au plus haut. LVDS n'est pas disponible en mode double-MIPI. Vérifiez le routage VOP, les horloges pixel, le partage de broches et le logiciel ensemble.

| Article | Spécification / note de source |
|---|---|
| VOP | 2 clusters + 2 esmart + 2 smart; 4096×2304 / 2048×1536 / 1920×1080 @60 |
| HDMI | 1080p120 ou 4096×2304 @60 · ≤10 bits · HDCP 1.4/2.2 |
| eDP | 1.3 · 4 voies × 2,7 Gbit/s · 2560×1600 @60 · PSR |
| MIPI-DSI | 2 × 4 voies · ≤ 2,5 Gbit/s par voie; simple 1080p60 / double 2560×1440 @60 |
| RGB/BT.1120 | 1920×1080 @60 · ≤150 MHz |
| EBC | ≤2200×1650 · 16 bits · 16 niveaux de gris · ≤256 images par balayage |



## PHYs partagés et PCIe 3.0 séparés {#shared-phys-and-separate-pcie-30}

Choisissez une fonction par PHY partagé. Les voies PCIe 3.0 distinctes forment une ou deux liaisons x2, et non pas les deux. Les logiciels ne peuvent pas transformer des ressources de puces non acheminées en connecteurs de carte.

| Article | Spécification / note de source |
|---|---|
| Multi-PHY0 | USB 3.0 OTG / SATA0 |
| Multi-PHY1 | USB 3.0 Hôte / SATA1 / QSGMII-SGMII |
| Multi-PHY2 | PCIe 2.1 / SATA2 / QSGMII-SGMII |
| PCIe 3.0 | 2 voies · 2,5/5/8 Gbit/s; x2: RC/EP; x1 contrôleur: RC |
| SATA | 3 régulateurs · 1.5/3/6 Gbit/s · AHCI 1.3.1 |
| QSGMII | 1 PCS; seulement 2 contrôleurs GMII |
| Ethernet | 2 MAC · RGMII 10/100/1000 ou RMII 10/100 |
| USB 2.0 Hôte | 2 · 480/12/1,5 Mbit/s |



## Contrôle, audio et échantillonnage {#control-audio-and-sampling}



| Article | Spécification / note de source |
|---|---|
| SPI | 4 contrôleurs |
| I2C | 6 · Adresse 7/10-bit · 100/400 kbit/s / 1 Mbit/s |
| UART | 10 · TX/RX FIFO 64 octets · ≤4 Mbit/s; régulateur de débit UART0/1/3/4/5 |
| PWM | 16 × 32 bits; IR PWM3/7/11/15 |
| SARADC | 10 bits · 8 entrées · ≤1 MS/s |
| TSADC | 2 canaux · ≤50 kS/s · −20...120 °C |
| OTP | 8 Kbit; 7 Kbit sécurisé |
| I2S0/1 | 8 canaux; I2S0 HDMI / I2S1 externe |
| I2S2/3 | 2 canaux |
| I2S | 16–32 bits · ≤192 kHz |
| PDM | 8 canaux · 16-24 bits · ≤192 kHz |
| VAD | Entrée I2S/PDM; détection d'amplitude; stockage multi-mic |



## Problèmes de source et contrôles de projet {#source-issues-and-project-checks}

Allocate la mémoire et les PHY, puis vérifie les connecteurs et valide les charges de travail réelles. Le titre de mémoire mentionne LPDDR2 mais sa liste supportée l'opère ; le support n'est pas confirmé ici. Une référence de la spécification de base 3.0 dans la section 2.1 de l'IPC n'établit pas 8 Gbit/s sur cette PHY x1. Les maxima CPU/GPU restent à déterminer dans la table électrique; vérifiez l'UGS et le BSP réels.

## Produits ArmSoM et limites d'application {#armsom-products-and-application-limits}

Sige3 utilise RK3568B2. Cet article se réfère à la fiche technique générale RK3568 V1.2 et ne remplace pas la vérification de la variante de commande B2, de la révision de carte et des interfaces exposées.

- [Sige3](https://www.armsom.org/sige3) · [Docs](https://docs.armsom.org/armsom-sige3)

## Série de fiches techniques et PDF original {#datasheet-series-and-original-pdf}

- [RK3568 aperçu](/fr/articles/rk3568-datasheet-v12/)
- [Paquet et broches RK3568: toutes les 636 assignations de boules](/fr/articles/rk3568-package-pin-reference/)
- [Architecture RK3568 : DDR, affichages et PHYs partagés](/fr/articles/rk3568-architecture-phy-resource-planning/)
- [RK3568 guide électrique et thermique: alimentation, I/O et résistance thermique](/fr/articles/rk3568-electrical-power-thermal/)
- [Télécharger le PDF complet original](/assets/datasheet-series-20261110/Rockchip-RK3568-Datasheet-V1.2-20210601.pdf)
