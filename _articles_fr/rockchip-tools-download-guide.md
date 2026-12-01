---
title: 'ArmSoM Rockchip outils: téléchargements et 24 guides d''utilisation pratiques'
description: Choisissez un outil par l'opération dont vous avez besoin, puis vérifiez sa plateforme hôte, sa version, son manuel de source et ses exigences. Cette collection contient 24 familles d'outils et 34 paquets téléchargeables. Chaque guide se connecte au téléchargement GitHub, et les quatre éditions en langue partagent les mêmes commandes et hachages.
excerpt: Choisissez un outil par l'opération dont vous avez besoin, puis vérifiez sa plateforme hôte, sa version, son manuel de source et ses exigences. Cette collection contient 24 familles d'outils et 34 paquets téléchargeables. Chaque guide se connecte au téléchargement GitHub, et les quatre éditions en langue partagent les mêmes commandes et hachages.
translation_key: rockchip-tools-download-guide
slug: rockchip-tools-download-guide
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- Rockchip
- ArmSoM
- Outils
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Choisissez un outil par l'opération dont vous avez besoin, puis vérifiez sa plateforme hôte, sa version, son manuel de source et ses exigences. Cette collection contient 24 familles d'outils et 34 paquets téléchargeables. Chaque guide se connecte au téléchargement GitHub, et les quatre éditions en langue partagent les mêmes commandes et hachages.

## Téléchargement, versions et SHA-256 {#download-versions-and-sha-256}

[ArmSoM / outils pour puces de roche](https://github.com/ArmSoM/rockchip-tools)

- [RKDevTool télécharger et workflow: Chargeur, partitions et update.img](/fr/articles/rockchip-tool-rkdevtool/)
- [DriverAssistant 5.13: installer les pilotes Rockusb et ADB sur Windows](/fr/articles/rockchip-tool-driver-assistant/)
- [upgrade_tool téléchargement: ligne de commande Rockchip firmware workflow](/fr/articles/rockchip-tool-upgrade-tool/)
- [boot_merger: préparer un chargeur Rockchip sans mélanger les composants DDR et boot](/fr/articles/rockchip-tool-boot-merger/)
- [Firmware_Merger: images plates RK, GPT plates et GPT compactes](/fr/articles/rockchip-tool-firmware-merger/)
- [afptool et rkImageMaker: comprendre et paqueter Rockchip update.img](/fr/articles/rockchip-tool-firmware-pack-tools/)
- [Linux_Diff_Firmware: construire un paquet OTA différentiel Rockchip](/fr/articles/rockchip-tool-diff-firmware/)
- [Outil de bande passante DDR : mesurez le trafic de mémoire et interprètez les compteurs Rockchip](/fr/articles/rockchip-tool-ddr-bandwidth/)
- [DDR_UserTool 1.41 : sélectionnez les configurations d'essai DDR pour une carte](/fr/articles/rockchip-tool-ddr-user-tool/)
- [rk_ddrbin_tool: inspecter et modifier les paramètres d'initialisation DDR](/fr/articles/rockchip-tool-ddrbin-tool/)
- [PinDebug: inspect Rockchip IOMUX, GPIO et domaines de tension](/fr/articles/rockchip-tool-pin-debug/)
- [USB SQ Tool 1.5: du diagnostic de l'oeil à la configuration PHY](/fr/articles/rockchip-tool-usb-sq-tool/)
- [rk_sign_tool et sign_tool: préparer et vérifier le firmware Rockchip signé](/fr/articles/rockchip-tool-rk-sign-tool/)
- [SecureBootTool 1.85: comprendre un flux de travail historique de démarrage sécurisé Rockchip](/fr/articles/rockchip-tool-secureboot-tool/)
- [Linux SecurityAVB: touches, images de démarrage signées et limites de la version](/fr/articles/rockchip-tool-linux-avb/)
- [Linux SecurityDM: inspecter les emballages dm-vérity et cryptés-roots](/fr/articles/rockchip-tool-linux-dm/)
- [BoardProofTool 1.01: téléchargement, gestion des identifiants CPU et liste de contrôle d'intégration](/fr/articles/rockchip-tool-board-proof/)
- [EfuseTool 1.42 : préparer une station de ravitaillement sécurisée de démarrage traçable](/fr/articles/rockchip-tool-efuse-tool/)
- [Outil de paramètres 1.2: examiner les paramètres de partition Rockchip avant de clignoter](/fr/articles/rockchip-tool-parameter-tool/)
- [RKDevInfoWriteTool: commande du numéro de série et de la fourniture MAC](/fr/articles/rockchip-tool-devinfo-write/)
- [RKPCBATool 1.2.1: configurer les tests fonctionnels et les vérifications de l'opérateur sur le tableau Linux](/fr/articles/rockchip-tool-pcba-tool/)
- [Écrivain clé HDCP: fourniture de clés et de dispositifs de commande autorisés par le paquet](/fr/articles/rockchip-tool-hdcp-key-writer/)
- [SDDiskTool 1.78: distinguer le démarrage SD, la mise à jour et les médias PCBA](/fr/articles/rockchip-tool-sd-disk-tool/)
- [programmer_image_tool: convertir update.img pour les programmeurs eMMC, SPI NOR et NAND](/fr/articles/rockchip-tool-programmer-image-tool/)

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

Téléchargez l'archive correspondante, vérifiez le hachage et extraitz le répertoire entier. Pour l'archive de Linux PINDebug fractionnée, suivez les instructions de reconstruction liées; le hash ci-dessous est pour le fichier reconstruit.

[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

Les articles d'outils fournissent des procédures, des paramètres et des chiffres directement. Liens d'outils ouvrir le répertoire GitHub correspondant afin que les lecteurs puissent sélectionner la plateforme/version. Le manuel complet PCBA réutilise l'article technique existant.
