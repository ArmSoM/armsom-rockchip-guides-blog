---
title: 'Flashing du micrologiciel de production de puces de roche: USB, SD, programmeurs et dépannage'
description: 'Flashing du micrologiciel de production de puces de roche: USB, SD, programmeurs et dépannage — V1.2.3'
excerpt: 'Flashing du micrologiciel de production de puces de roche: USB, SD, programmeurs et dépannage'
translation_key: 147-rockchip-firmware-production
slug: 147-rockchip-firmware-production
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: production
products: []
tags:
- ArmSoM
- Rockchip
- Outil d'usine
- firmware
- production
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Flashing du micrologiciel de production de puces de roche: USB, SD, programmeurs et dépannage

Les sources chinoises et anglaises sont V1.2.3. Toutes les méthodes de production, les étapes d'outil et le dépannage sont conservés. Portée de la source : RK3326/RK3399/RK3368/RK3288 avec Linux 4.4/4.19; RK3328 liste également Linux 3.10. Référence de la plate-forme ArmSoM uniquement : vérifier la carte, SDK/BSP, chargeur, version d'outil et périphérique de stockage. Aucun flash, effacement, fonctionnement du cycle de puissance ou essais matériels n'ont été effectués.

> Flashing, create upgrade media et efface Flash écrase les données existantes. Sauvegarder et vérifier la cible, le chargeur, l'image et l'alimentation ; ne pas exécuter des exemples directement sur les appareils de production.

Le chinois utilise des chiffres chinois; EN/RU/DE utilise des chiffres anglais correspondants. La section Chinese Prepare la BID a deux images, combinées en une en anglais; chaque mise en page source est conservée. Les commandes Screenshot sont également transcrites comme exemples de sources copiables.

[ArmSoM Docs](https://docs.armsom.org/) · [Outils de puces](https://github.com/rockchip-linux/rkdeveloptool)

## 1. Méthodes de programmation de production {#1-production-flashing-methods}

### 1.1 Mise à jour USB {#11-usb-upgrade}

1. Créer un firmware de mise à jour update.img.
2. Appareils Flash en lots avec FactoryTool.

### 1.2 Mise à jour du SD {#12-sd-upgrade}

1. Créer update.img.
2. Créez une carte SD firmware-upgrade avec SD_Firmware_Tool.
3. Insérez la carte et la puissance du cycle pour flasher le firmware.

### 1.3 Amélioration du programmeur {#13-programmer-upgrade}

1. Créer update.img.
2. Utilisez SpiImageTool pour créer des fichiers de programmeur.
3. Connectez la puce de stockage au programmeur et flashez-la.

## 2. Utilisation des outils {#2-tool-usage}

### 2.1 Flashing par lots d'outils d'usine {#21-factorytool-batch-flashing}

![Capture d'écran d'outil source anglaise](/docs/rockchip-firmware-production/assets/en-p004-figure-01.webp)

* Capture d'écran d'un outil source en anglais*

Utilisation :
1. Cliquez sur Firmware et sélectionnez le firmware de mise à niveau.
2. Cochez la démo en option et sélectionnez une image de démonstration; voir OemTool ci-dessous pour la création d'image.
3. Cliquez sur Démarrer pour détecter automatiquement les dispositifs de mise à niveau.
4. Connectez les appareils; le programmation démarre automatiquement lorsque détecté.

### 2.2 OemTool: Création d'image de démonstration {#22-oemtool-demo-image-creation}

![Capture d'écran d'outil source anglaise](/assets/localized/figures/en/eb6f90a9ee6f0790ed28.webp)

* Capture d'écran d'un outil source en anglais*

Démonter les étapes de création d'images :

1. Cliquez sur Sélectionner... et choisissez le répertoire Démo.

2. Vérifiez Fat32; actuellement, seules les images Fat32 sont prises en charge.

3. Définir la taille du disque plus grande que la capacité de partition utilisateur, alignée sur 100M.

4. Cliquez sur Démarrer; après le succès, OemImage.img apparaît dans le répertoire des outils.

### 2.3 SD_Firmware_Tool: cartes de mise à niveau SD {#23-sd_firmware_tool-sd-upgrade-cards}

![Capture d'écran d'outil source anglaise](/docs/rockchip-firmware-production/assets/en-p006-figure-01.webp)

* Capture d'écran d'un outil source en anglais*

Création de carte de mise à niveau SD :

1. Sélectionnez la carte SD cible ou le lecteur USB dans le menu déroulant.

2. Vérifiez la mise à jour du micrologiciel.

3. Cliquez sur Sélectionner le firmware et choisissez update.img.

4. Cliquez sur Créer.

### 2.4 SpiImageTool: images programmatrices {#24-spiimagetool-programmer-images}

![Capture d'écran d'outil source anglaise](/assets/localized/figures/en/983578382c2aab2e5af9.webp)

* Capture d'écran d'un outil source en anglais*

Création d'image de programmeur :

1. Cliquez sur Sélectionner le firmware et choisissez update.img.

2. Pour le stockage Emmc, cochez Réserve de données.

3. Sélectionnez le remplissage 0 vide pour Emmc, ou 0xFF pour nandflash.

4. Cliquez sur Générer le fichier. Lors du succès, boot0.bin et data.bin apparaissent dans le répertoire d'outils. Emmc utilise uniquement data.bin; nandflash nécessite à la fois boot0.bin et data.bin.

## 3. Créer un firmware de mise à jour {#3-create-upgrade-firmware}

### 3.1 Étapes {#31-steps}

1. Dans le répertoire source Android, exécutez mkimage.sh avec l'argument ota pour générer system.img, boot.img, recovery.img et d'autres fichiers. Copiez-les dans rockdev/image.

2. Dans AndroidTool/rockdev, exécutez mkupdate.bat pour générer update.img; sur Ubuntu exécuter mkupdate.sh. La capture d'écran montre mkupdate.bat:

![Capture d'écran d'outil source anglaise](/docs/rockchip-firmware-production/assets/en-p007-figure-01.webp)

* Capture d'écran d'un outil source en anglais*

```bat
Afptool -pack ./ Image\update.img
RKImageMaker.exe -RK31 RK3188Loader(L)_V2.10.bin Image\update.img update.img -os_type:androidos
```

Faites une attention particulière à -RK31: il doit correspondre à l'appareil. Si inconnu, ouvrir AndroidTool, entrer fonctions avancées, sélectionnez le fichier de chargeur de plate-forme et cliquez sur Télécharger.

![Capture d'écran d'outil source anglaise](/docs/rockchip-firmware-production/assets/en-p007-figure-02.webp)

* Capture d'écran d'un outil source en anglais*

Cliquez sur Lire l'information sur les puces ci-dessous. L'information apparaît à droite; Image Chip Flag est le paramètre requis.

![Capture d'écran d'outil source anglaise](/docs/rockchip-firmware-production/assets/en-p007-figure-03.webp)

* Capture d'écran d'un outil source en anglais*

## 4. Configuration du programmeur {#4-programmer-configuration}

### 4.1 Données de programmation EMMC {#41-emmc-programming-data}

EMMC possède des zones USER, BOOT1 et BOOT2. L'USER a seulement besoin de programmation, en utilisant data.bin généré par SpiImageTool.

### 4.2 Paramètres EMMC EXT_CSD {#42-emmc-ext_csd-settings}

Utilisez toutes les valeurs par défaut; aucune configuration n'est requise.

```text
EXT_CSD[167] = 0x1f（默认值）

EXT_CSD[162] = 0x0 (默认值)

EXT_CSD[177] = 0x0 (默认值)

EXT_CSD[178] = 0x0 (默认值)

EXT_CSD[179] = 0x0 (默认值)
```

## 5. Problèmes courants de mise à niveau {#5-common-upgrade-problems}

### 5.1 Télécharger Défaut de démarrage: cas 1 {#51-download-boot-failure-case-1}

![Capture d'écran d'outil source anglaise](/docs/rockchip-firmware-production/assets/en-p008-figure-01.webp)

* Capture d'écran d'un outil source en anglais*

Message de journal & #160;:

![Capture d'écran d'outil source anglaise](/docs/rockchip-firmware-production/assets/en-p009-figure-01.webp)

* Capture d'écran d'un outil source en anglais*

Causes possibles:

1. Mauvais signal USB : vérifiez les valeurs du condensateur/résistor USB et la puissance USB.

2. Mauvaises articulations de soudure sur le contrôleur ou un problème d'alimentation.

### 5.2 Télécharger Défaut de démarrage: cas 2 {#52-download-boot-failure-case-2}

![Capture d'écran d'outil source anglaise](/docs/rockchip-firmware-production/assets/en-p009-figure-02.webp)

* Capture d'écran d'un outil source en anglais*

Cause possible : Composants de DDR ou routage.

### 5.3 Préparer la défaillance de la BID {#53-prepare-idb-failure}

![Capture d'écran d'outil source anglaise](/docs/rockchip-firmware-production/assets/en-p009-figure-03.webp)

* Capture d'écran d'un outil source en anglais*

Cause possible : mauvaises articulations de soudure Flash ou une puce non soutenue.

### 5.4 Télécharger la BID {#54-download-idb-failure}

![Capture d'écran d'outil source anglaise](/docs/rockchip-firmware-production/assets/en-p010-figure-01.webp)

* Capture d'écran d'un outil source en anglais*

Causes possibles:

1. Problème de communication USB : cycle de puissance et réessayer; utiliser un moyeu USB alimenté.

2. Problème de stabilité DDR : effectuer des essais de stabilité avec l'outil de test DDR.

### 5.5 Défaut de téléchargement du logiciel {#55-firmware-download-failure}

![Capture d'écran d'outil source anglaise](/docs/rockchip-firmware-production/assets/en-p010-figure-02.webp)

* Capture d'écran d'un outil source en anglais*

Causes possibles:

1. Problème de communication USB : cycle de puissance et réessayer; utiliser un moyeu USB alimenté.

2. Problème Flash: effacer Flash avec AndroidTool et réessayer.

{% endraw %}
