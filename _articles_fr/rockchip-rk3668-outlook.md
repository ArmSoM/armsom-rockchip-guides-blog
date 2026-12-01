---
title: 'RK3668 spécifications perspectives: 6nm, 44 TOPS calcul à faible densité et ArmSoM plans de produits'
description: Examiner les interfaces RK3668 CPU, GPU, NPU clairsemée, mémoire et haute vitesse, en distinguant les estimations, les comparaisons des fournisseurs et les capacités réelles du produit.
excerpt: Examiner les interfaces RK3668 CPU, GPU, NPU clairsemée, mémoire et haute vitesse, en distinguant les estimations, les comparaisons des fournisseurs et les capacités réelles du produit.
translation_key: rockchip-rk3668-outlook
slug: rockchip-rk3668-outlook
lang: fr
date: '2026-10-28'
author: ArmSoM
category: ai
products: []
tags:
- ArmSoM
- Rockchip
- RK3668
- perspectives de la plateforme
- EI bord
image: /assets/localized/zh/rockchip-next-generation/rk3668-overview.svg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

De l'IA de bord et de la robotique aux périphériques multimédias et de stockage haute performance, une nouvelle plateforme intégrée doit gérer ensemble le calcul, le transfert de données et les périphériques complexes. Les nouvelles spécifications RK3668 fournissent des mises à niveau vers ses interfaces CPU, GPU, NPU, mémoire et haute vitesse.

** ArmSoM prévoit de suivre de près le développement de la plateforme RK3668 et d'introduire des produits connexes dès que les conditions de développement du produit seront remplies.** Cet article organise les informations disponibles pour les développeurs tout en distinguant les spécifications prévues, les comparaisons des fournisseurs et les capacités réelles du produit.

![Perspectives RK3668: 6nm, six A725 plus deux A520 cœurs, Mali G2 Pro MC4 et 44 TOPS calcul à faible teneur en carbone](/assets/localized/zh/rockchip-next-generation/rk3668-overview.svg)

*Une infographie basée sur la description de spécification fournie, pas un diagramme d'architecture de puces ou une photographie d'un produit ArmSoM. La présentation originale n'a pas été cochée page par page.*

## Aperçu des spécifications RK3668 {#rk3668-主要规格一览}

| Article | Informations communiquées dans le matériel fourni |
|---|---|
| Processus | 6 nm |
| CPU | 6× Cortex-A725 + 2× Cortex-A520 |
| Fréquence du processeur | Grandes carottes estimées jusqu'à 2.5GHz; petites carottes estimées jusqu'à 2.2GHz |
| Architecture | Armv9.2 avec SVE2 |
| Mémoire de cache et sur puce | 4MB L3 Cache, 4MB SLC, 4MB SRAM |
| GPU | Mali G2 Pro MC4, estimé jusqu'à 1.1GHz |
| NPU | 44 TOPS, mesurée sur une base à calcul réduit |
| Mémoire | LPDDR5/5X et LPDDR6; capacité d'adressage maximale déclarée 64GB |
| Stockage | UFS 4.0, eMMC 5.1, SDMMC et autres |
| Vidéo | Décodage maximal indiqué 8K@120; encodage 8K@60 |
| Affichage | Configuration maximale indiquée : deux sorties 8K@60 ou six sorties 4K@60 |
| Extension à grande vitesse | PCIe 5.0, PCIe 3.0, SATA, interfaces USB et réseau |

Ce sont des capacités prévues dans le matériel, et non pas une table de configuration pour un conseil de développement particulier. Les connecteurs exposés, la capacité mémoire et les fonctions utilisables simultanément doivent être confirmés par rapport aux spécifications finales, à la conception matérielle et au support logiciel.

## Six grands cœurs et deux petits cœurs : vérifiez d'abord la compatibilité du logiciel 64 bits {#六大核加两小核先检查-64-位软件兼容性}

RK3668 combine six carottes Cortex-A725 et deux carottes Cortex-A520. Le RK3588 utilisé pour la comparaison dans le matériau a quatre cœurs Cortex-A76 et quatre coeurs Cortex-A55. RK3668 modifie le rapport des grands à petits cœurs et adopte une architecture plus récente.

Un point de migration particulièrement important est que **le matériel indique explicitement que RK3668 ne prend en charge que des programmes 64 bits et ne peut pas exécuter directement des programmes APK ou ELF 32 bits.** Les projets selon les applications existantes, les bibliothèques partagées avec des sources fermées ou les algorithmes tiers devraient confirmer l'existence de versions 64 bits. Même le code recompilable a besoin de la dépendance et des vérifications de comportement d'exécution.

Le matériel énumère également les technologies de sécurité, notamment les technologies RME, MTE, PAC et BTI. Quelles fonctions sont exposées et comment elles sont configurées doivent être évaluées à l'aide de la documentation du système et du SDK ultérieurs.

## Mises à niveau et virtualisation de GPU {#gpu-升级与虚拟化能力}

Le GPU est un Mali G2 Pro MC4 avec une fréquence maximale estimée de 1.1GHz. Le matériel décrit également la virtualisation GPU assistée par le matériel pour jusqu'à 16 machines virtuelles.

Ceci est pertinent pour les serveurs Android et les applications multi-instances, mais le nombre de machines virtuelles ne signifie pas que chaque instance reçoit la performance complète GPU. La disponibilité pratique dépend également des pilotes, du logiciel de virtualisation, de l'allocation des ressources et de la charge de travail.

## Le qualificatif éparse doit accompagner le chiffre NPU 44 TOPS {#44-tops-npu必须保留稀疏计算限定}

Le NPU RK3668 est spécifié comme étant **44 TOPS Sparse**. Ce chiffre ne doit pas être comparé directement avec des chiffres utilisant des méthodes de précision ou de comptage différentes sans retenir cette qualification. Le matériau donne séparément 8.8 TOPS par noyau mais n'explique pas entièrement sa relation avec le total; cet article ne déduit pas le nombre de cœurs internes de celui-ci.

Les formats indiqués comprennent INT2, INT3, INT4, INT6, INT8 et INT16, plus FP4, FP6, FP8 et FP16. Le matériel énumère également les combinaisons W1.58A8, W2A8, W2A16, W4A8 et W4A16 et mentionne un opérateur d'échantillon GRID à trois dimensions, un support amélioré du MoE et un échantillonnage spéculatif.

La liste des logiciels noms Caffe, TFLite, PyTorch, ONNX NN et Android NN. Ces lignes indiquent les orientations de soutien indiquées, et non pas qu'aucun modèle de ces cadres ne fonctionne sans modification. Le déploiement doit valider la conversion, la couverture de l'opérateur, la précision de quantification, la latence d'inférence, l'utilisation de la mémoire et la consommation d'énergie soutenue. Le matériau n'établit pas la vitesse, le nombre de paramètres ou la longueur du contexte d'un modèle particulier de grande taille.

## Mémoire et interfaces à grande vitesse : bande passante et multiplexage des deux matières {#内存和高速接口关注带宽也关注复用}

La configuration LPDDR5/5X-8533 de la liste utilise des canaux 4×16 bits et indique la bande passante 68GB/s; LPDDR6-10667 utilise la bande passante 4×24 bits et indique 128GB/s. Différentes pages présentent différemment la configuration LPDDR6 et le calcul de la bande passante, laissant les détails à vérifier. Ces données sont conservées comme des chiffres de documents, et non comme une bande passante d'application mesurée. Une capacité maximale adressable de 64GB ne signifie pas que chaque carte contiendra 64GB de mémoire.

Pour le stockage, le matériau énumère les UFS 4.0 et 11.7GB/s à double voies en mode Gear5B, ainsi que eMMC 5.1, SDMMC et SPI. Ces chiffres ne sont pas directement équivalents aux vitesses réelles de lecture/écriture des fichiers.

Les configurations PCIe 5.0 et PCIe 3.0 sont toutes les deux des formulaires de liste x4, x2 et x1. Quatre contrôleurs SATA 3.1, dual XGMII, dual RGMII et plusieurs interfaces USB sont également listés. Les PHY servant à différentes combinaisons d'interfaces sont mentionnés sans table de multiplexage complète. Le contrôleur et le compte PHY ne peuvent donc pas être simplement ajoutés à un total d'interfaces disponibles simultanément.

Les périphériques audio et autres comprennent SAI, ASRC, PDM, I2C, I3C, SPI, UART, GPIO, six contrôleurs CAN et DSMC. La combinaison utilisable doit encore être confirmée pour le panneau spécifique.

## Capacités multimédia et instructions d'application {#多媒体能力与应用方向}

Les matériaux contiennent les listes H.265, H.264, VP9, AV1 et AVS2 de décodage et un maximum de 8K@120. Pour l'encodage, il énumère jusqu'à 8K@60, H.264/H.265, 10 bits et YUV444. Cela n'établit pas que chaque codec supporte chaque configuration maximale.

Les fonctions d'affichage comprennent plusieurs sorties haute résolution, des interfaces HDMI/DP/eDP combinées, MIPI-DSI et un chemin d'affichage Type-C. L'entrée d'image liste les doubles 24MP plus un 16MP ISP, HDR, réduction du bruit, MIPI CSI-2, DVP et modules pour la couture, la correction des yeux de poisson et le traitement de qualité d'image.

Ces capacités fournissent des directions pour évaluer pour les serveurs Android, les écrans interactifs, NVR, CVR, contrôleurs d'affichage, robots, NAS, PLC, cockpits intelligents et PC BOX. Les spécifications maximales n'impliquent pas le fonctionnement simultané de toutes les fonctions d'entrée, de codec et de sortie, ni le fait que ces produits finaux sont déjà certifiés ou en production en série.

## Comment les comparaisons RK3588 doivent-elles être lues? {#与-rk3588-的对比数据如何理解}

| Article | RK3668 | RK3588 |
|---|---:|---:|
| Geekbench 6 monocore | 1340 | 900 |
| GPU FP32 | 1228 GFLOPS | 512 GFLOPS |
| GFXBench MH30 | 287 cadres/s | 144,4 cadres/s |

Il s'agit de chiffres de comparaison des fournisseurs dans le matériel fourni, **pas les mesures ArmSoM**. Sans la plate-forme de test complète, les fréquences d'exploitation, les versions logicielles et les conditions, ils ne peuvent devenir des promesses de gains de performance dans chaque application. Le matériel contient également des valeurs de diagrammes DMIPS, mais leurs unités et leur présentation doivent encore être vérifiées par rapport aux chiffres originaux, donc aucun rapport d'amélioration n'est calculé ici.

## Les échantillons d'ingénierie et la disponibilité des produits sont des étapes importantes {#工程样片与产品上市是不同阶段}

La description de spécifications fournie prévoit des échantillons d'ingénierie pour **le premier trimestre de 2027**. Le rapport du troisième trimestre 2026 de Rockchip indique que RK3668 approche de la production et que RK3688 suivra. [Lire le rapport officiel](https://static.cninfo.com.cn/finalpage/2026-10-27/1225627336.PDF)

Les dates et les définitions des étapes dans ces sources n'ont pas été entièrement rapprochées et ne doivent pas être fusionnées en une date de lancement ferme. La production de copeaux, la livraison d'échantillons, l'offre de volume stable et la disponibilité de tableaux de développement sont des étapes distinctes. Les renseignements sur les emballages sont également incomplets, de sorte que les renseignements actuels ne devraient pas être utilisés pour geler une conception de production.

## ArmSoM prévoit de suivre rapidement avec les produits connexes {#armsom-将第一时间跟进相关产品}

ArmSoM prévoit suivre cette plateforme et introduire rapidement les produits connexes une fois que l'approvisionnement en puces, le soutien logiciel et la validation de produit le permettent, fournissant aux développeurs un point d'entrée d'évaluation matérielle et de développement d'application. Les facteurs de forme de produit, les configurations de mémoire, les mises en page d'interface, les systèmes d'exploitation pris en charge, les prix et la disponibilité seront annoncés par les canaux officiels au fur et à mesure que le développement progressera.

Les projets qui envisagent la plateforme peuvent déjà collecter leurs charges de travail, leurs dépendances logicielles, leurs exigences en matière de modèles, leurs combinaisons périphériques et leurs budgets d'alimentation/refroidissement. Une fois les spécifications finales et les plateformes de développement disponibles, utilisez des tâches réelles pour décider s'il faut migrer.

![Quatre étapes d'évaluation : confirmation des spécifications, échantillons et logiciels, validation des panneaux et livraison des produits](/assets/localized/zh/rockchip-next-generation/development-checkpoints.svg)

*Un diagramme éditorial d'évaluation du développement de ArmSoM, et non un calendrier de livraison ou une déclaration indiquant que les étapes ont été terminées.*

- [Parcourir les articles techniques de ArmSoM](/fr/library/)
- [Lire la documentation officielle de développement ArmSoM](https://docs.armsom.org/zh/)
- [Explorer les cas d'application open-source sur les plateformes existantes](/fr/library/?category=projects)

## Lectures supplémentaires et limites des sources {#相关阅读与资料边界}

- [Lire la perspective de la plateforme RK3688](/fr/articles/rockchip-rk3688-outlook/)
- [Lien original pour la description de spécification fournie](https://mp.weixin.qq.com/s/ysoaL_dVUWvHX9_1rtHwYw) (le texte a été fourni par l'utilisateur; la présentation originale n'a pas été cochée page par page)

* Matériel compilé le 28 octobre 2026. Il s'agit d'une perspective de plateforme : les paramètres prévus ne sont ni des spécifications de production définitives ni des mesures ArmSoM. Les configurations et les modalités de livraison des produits sont sujettes à des annonces officielles.*
