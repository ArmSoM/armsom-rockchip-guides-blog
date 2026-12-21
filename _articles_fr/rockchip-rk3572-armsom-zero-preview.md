---
title: 'RK3572 : 8 nm, huit cœurs et 4 TOPS d’IA — ArmSoM prépare une carte au format Zero'
description: Découvrez les caractéristiques du Rockchip RK3572 et le projet ArmSoM au format Raspberry Pi Zero, en distinguant les données de consommation et les limites de compatibilité de la carte.
excerpt: Découvrez les caractéristiques du Rockchip RK3572 et le projet ArmSoM au format Raspberry Pi Zero, en distinguant les données de consommation et les limites de compatibilité de la carte.
translation_key: rockchip-rk3572-armsom-zero-preview
slug: rockchip-rk3572-armsom-zero-preview
lang: fr
date: '2026-10-30'
author: ArmSoM
category: ai
products: []
tags:
- ArmSoM
- Rockchip
- RK3572
- Bord AI
image: /assets/rk3572/launch.jpg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Les cartes compactes facilitent l’intégration du calcul dans des appareils concrets. ArmSoM prévoit d’utiliser le Rockchip RK3572 dans un produit au format Raspberry Pi Zero, afin d’offrir une autre possibilité pour les projets embarqués où l’espace est limité.

**Il s’agit d’un projet de produit. Cet article n’annonce ni nom de modèle, ni dimensions, connectique, capacité mémoire, systèmes d’exploitation pris en charge, prix ou date de lancement.** Le choix du format ne garantit pas la compatibilité avec le brochage, les boîtiers, les accessoires ou les images système Raspberry Pi.

## RK3572: une plateforme à huit cœurs pour l'IAoT de moyenne portée {#rk3572-an-eight-core-platform-for-mid-range-aiot}

Rockchip a annoncé RK3572 le 8 mai 2026 pour l'électronique grand public, le matériel intelligent et l'IAoT de moyenne gamme. Les informations suivantes couvrent les puces, cinq avantages et les instructions d'application dans l'annonce officielle PDF fournie, y compris les illustrations techniques. Les mesures du fabricant se distinguent des plans de produits ArmSoM.

![Image officielle de l'annonce de Rockchip RK3572, fournie en format PDF page 1.](/assets/rk3572/launch.jpg)

*Image officielle de l'annonce de Rockchip RK3572, fournie en format PDF page 1.*

RK3572 utilise un processus **8nm**et**2× Cortex-A73 + 6× Cortex-A53**coeurs CPU. Son diagramme divise ces deux groupes en un cluster double-A73, double-A53 et quad-A53. Le**Mali-G310 GPU**soutient**Vulkan 1.4**selon le texte de l'annonce. Le NPU est évalué à**4 TOPS INT8**. L'opération indépendante dual-display atteint **4K@60fps + 2K@60fps**, avec des capacités vidéo jusqu'à 8K de décodage et un encodage 4K.

![Diagramme de bloc officiel RK3572, PDF page 2; les interfaces de puces ne définissent pas les connecteurs de carte ArmSoM finals.](/assets/rk3572/block-diagram.webp)

* Diagramme de bloc officiel RK3572, PDF page 2; les interfaces de puces ne définissent pas les connecteurs de carte ArmSoM finals.*

Le diagramme énumère également un N320 MCU, LPDDR4/4X/5/5X, MIPI DSI (1×4 voies), HDMI 2.1/eDP 1.3, 24 bits EBC, RGB/BT.1120, six interfaces SAI et SPDIF TX/RX. Le codage comprend H.264/AVC et H.265/HEVC; le décodage énumère également les VP9, AVS2 et AV1. Le diagramme indique MMC4.5 alors que le texte indique MMC4.51. Les deux étiquettes de source sont conservées; confirmer la spécification applicable et BSP.

## Avantage 1: performance et puissance, avec conditions d'essai {#advantage-1-performance-and-power-with-test-conditions}

Rockchip rapporte plus de 100% de performances supérieures et plus de 50% de puissance inférieure dans des scénarios typiques par rapport à sa plateforme de milieu de gamme précédente, plus un score AnTuTu v10 supérieur à 310.000 sur un produit RK3572. La source ne précise pas entièrement la plateforme de comparaison ou la configuration de référence. Ces chiffres ne sont ni des améliorations universelles de la charge de travail ni des mesures ArmSoM.

| Scénario d'essai du constructeur | Puissance |
| --- | --- |
| Deuxième niveau | <10mW |
| Lecture vidéo 1080P | 670mW |
| Jeu 3D, charge GPU légère | <1W |

**Conditions d'essai: RK3572 tablette, 8GB LPDDR5 + 128GB UFS, panneau d'affichage/touch enlevé, Wi-Fi/Bluetooth éteint.** Rockchip décrit la puissance minimale du système sous 1W dans les scénarios les plus pratiques, faible puissance de secours et réveil rapide. Un système minimum n'est pas une carte complète avec des caméras, des modules sans fil et des périphériques USB, et n'est pas une garantie de puissance pour le produit ArmSoM prévu.

## Avantage 2: 4 TOPS INT8 NPU et performances du modèle {#advantage-2-4-tops-int8-npu-and-model-performance}

Le NPU interne prend en charge INT4/INT8/INT16/FP4/FP8/FP16/BF16 précision mixte et opérations MAC asymétriques W4A16. L'annonce énumère TensorFlow, Caffe, TFLite, PyTorch, ONNX NN, Android NN et MXNet. Les modèles individuels nécessitent toujours l'opérateur, la précision quantifiée et la validation de la version de la chaîne d'outils.

![Rockchip image de performance CNN, PDF page 2; ses valeurs sont transcrites ci-dessous.](/assets/localized/figures/en/0b4b3a0a9458b9de8a8a.webp)

*Image de performance Rockchip CNN, page 2 en PDF; ses valeurs sont transcrites ci-dessous.*

| Modèle | Résolution | Quantification | FPS | Latences | Mémoire |
| --- | --- | --- | --- | --- | --- |
| Resnet50-v2-7 | 224×224 | W8A8 | 109.03 | 9.172181 | 30.095 MB |
| Patch de base de Vit16 | 224×224 | W4A16 | 24.47 | 40.87 | 47.5 MB |
| Yolov5s | 640×640 | W8A8 | 56.87 | 17.583708 | 14.416 MB |
| Yolov8s | 640×640 | W8A8 | 42.24 | 23.672386 | 17.966 MB |

![Rockchip LLM image de performance, PDF page 3; original Model Contexte étiquette et valeurs conservées.](/assets/rk3572/llm-performance.jpg)

*Image de performance de Rockchip LLM, page 3 du PDF; étiquette et valeurs originales du contexte du modèle.*

| Modèle | Contexte du modèle | TTFT (ms) | TPT (ms) | Préremplir le TPS | Décoder TPS |
| --- | --- | --- | --- | --- | --- |
| Qwen3-0.6B | 1024 | 190.09 | 43.03 | 673.38 | 23.24 |
| Qwen3-1.7B | 1024 | 360.57 | 111.57 | 354.99 | 8.96 |

TTFT signifie normalement le temps nécessaire pour le premier jeton, le temps de TPOT par jeton subséquent et les jetons TPS par seconde. Les images ne documentent pas entièrement la quantification, la configuration de la mémoire, la fréquence d'exploitation ou les versions logicielles. Leurs valeurs ne garantissent pas le débit de l'application, et Model Context=1024 n'est pas la preuve d'une limite maximale de contexte de puce. Toutes les mesures de CNN/LLM présentées sont des données de puces de roche, et non des tests ArmSoM.

Rockchip énumère également l'amélioration de l'image AI-PQ, la superrésolution AI-SR, la recherche basée sur l'image, l'IA-HDR, la dénoisage intelligente, la reconnaissance vocale et l'embellissement de l'intelligence artificielle à travers les applications images, vidéo et audio. Ces exemples ne signifient pas que chaque fonction est utilisée dans le firmware de bord; la disponibilité du SDK, l'octroi de licences et l'intégration doivent être vérifiés.

## Avantage 3: décodage 8K, ISP 12M et entrées/sorties multiples {#advantage-3-8k-decoding-12m-isp-and-multiple-inputsoutputs}

L'annonce énumère jusqu'à 8K décodage, 4K encodage, cinq entrées de caméra, un ISP 12M et des écrans indépendants 4K@60fps + 2K@60fps. Les utilisations proposées comprennent la capture, l'enregistrement et la transmission en direct, les terminaux de PDV et l'affichage numérique.

![Piste de données multimédia RK3572 originale, page PDF 3, caméra de retenue, ISP, VOP et étiquettes de sortie.](/assets/localized/figures/en/ca93f48c68a8f3772f4e.webp)

*Datapath originale RK3572, PDF page 3, caméra de retenue, ISP, VOP et étiquettes de sortie.*

Le diagramme divise l'entrée de la caméra en quatre flux MIPI CSI et un flux DVP. Deux groupes MIPI à quatre voies peuvent être divisés en quatre groupes à deux voies. Il marque ISP3.5 (12M30), VICAP, VPSS, RGA, VOP0 (4K60), VOP1 (2K60), Encoder (4K40) et Decoder (8K30). Les produits sont les suivants : MIPI DSI (2560×1600@60Hz), HDMI/eDP (4K@60Hz), RGB/BT.1120 (1080P@60Hz) et EBC. Aucune matrice complète de concordance n'est fournie; les maxima individuels ne doivent pas être ajoutés ensemble.

## Avantage 4: stockage, expansion à grande vitesse et interfaces industrielles {#advantage-4-storage-high-speed-expansion-and-industrial-interfaces}

Les interfaces de stockage comprennent **eMMC 5.1 (HS400), UFS 2.0 à double canal, SD3.0/MMC4.51 et FSPI**. Les interfaces périphériques comprennent **PCIe 2.1, SATA 3.1, USB DRD 3.0/2.0, double Gigabit Ethernet, SDIO 3.0, DSMC, CAN, I2C, I3C, SPI et UART**. Ils offrent des options de conception pour le transfert de données, l'expansion du stockage et la communication industrielle. Les étiquettes PCIe/SATA combinées ne prouvent pas que toutes les interfaces fonctionnent indépendamment à la fois ; le jeu de connecteurs ArmSoM reste inopiné.

## Avantage 5: configurations de mémoire flexible LPDDR5/5X et ZX000QX {#advantage-5-lpddr55x-and-flexible-memory-configurations}

Rockchip met l'accent sur LPDDR5/5X pour la bande passante, l'efficacité et la flexibilité de sourcing. Le contrôleur DRAM prend en charge **quatre grades**. UFS 2.0, eMMC 5.1 et SDMMC 3.0 permettent des options incluant eMCP et uMCP; le diagramme énumère également LPDDR4/4X. La déclaration d'approvisionnement à long terme de la source est le positionnement du fabricant, pas une durée d'approvisionnement garantie ou un engagement d'inventaire ici. Les capacités ArmSoM et les combinaisons de stockage restent inopinées.

## Quatre groupes de demande dans l'annonce {#four-application-groups-in-the-announcement}

1. **Tables et terminaux mobiles:** programmation hétérogène du processeur, super-résolution AI, voix dénoyante et hors ligne pour tablettes grand public, appareils médicaux portables, tablettes éducatives et terminaux en libre-service.
2. ** Caméras AI :** un FSI 12M avec AI-HDR, déblouillage et enlèvement moiré pour un éclairage difficile comme la rétroéclairage et les scènes de nuit.
3. **Surveillance et NAS :** Les exemples NVR comprennent le décodage 4K@60fps, plusieurs flux de lecture HD, la reconnaissance du visage/de la plaque de licence et l'analyse du comportement anormal; les exemples NAS incluent la recherche d'images et la récupération intelligente.
4. **Signalisation au détail et numérique :** POS de bureau, signalisation et systèmes en libre-service combinant affichages doubles, amélioration de l'image, superrésolution AI, recherche texte-image, recherche d'image, comptage des visiteurs, analyse de visage et détection de sécurité du contenu.

Rockchip nomme les bureaux, l'éducation, les finances, les supermarchés, les collectivités intelligentes et les maisons intelligentes comme secteurs cibles. Ce sont des instructions de plate-forme, pas la preuve que le produit ArmSoM prévu a mis en œuvre toutes les fonctions ou obtenu la certification de l'industrie.

## Qu'est-ce qu'un facteur de forme zéro pour un projet {#what-a-zero-form-factor-means-for-a-project}

La taille n'est que le début. Position du connecteur, orientation du connecteur, trous de montage, dégagement de refroidissement et rayon de virage du câble toute influence l'intégration. Évaluer les dessins mécaniques et les définitions de broches réelles plutôt que de se fier au nom Zéro.

Les petits nœuds de vision, les terminaux voix hors ligne et les appareils interactifs légers sont des directions de développement possibles, non validées ArmSoM cas d'utilisation. Définir les exigences de la caméra, audio, réseau et stockage avant de choisir un modèle et une pile logicielle.

## Ce que les développeurs devraient valider au-delà de TOPS {#what-developers-should-validate-beyond-tops}

Couverture de test opérateur, conversion du modèle, précision quantifiée, latence de bout en bout et utilisation de mémoire avec le modèle prévu. La capture, le prétraitement et l'affichage peuvent devenir des goulets d'étranglement et doivent être mesurés en même temps que l'inférence.

Confirmer les versions correspondantes de BSP, noyau, pilote et inférence-runtime. Les tutoriels RKNN généraux expliquent un workflow ; ils ne remplacent pas la matrice de support RK3572 ou ne prouvent pas qu'une version existante supporte cette puce.

## Suivez le plan produit ArmSoM {#follow-the-armsom-product-plan}

ArmSoM prévoit de développer un produit Raspberry Pi Zero-form-factor RK3572. Les développeurs peuvent commencer par documenter les exigences en matière d'interface et de puissance. Les configurations finales seront spécifiées dans les informations de produit officielles de ArmSoM.

[Site Internet ArmSoM](https://www.armsom.org/) · [Documentation ArmSoM](https://docs.armsom.org/)
