---
title: 'Rockchip Android Samba: montures client et CIFS'
description: 'Rockchip Android Samba: montures client et CIFS — Android / Rockchip'
excerpt: 'Rockchip Android Samba: montures client et CIFS — Android / Rockchip'
translation_key: 261-rockchip-android-samba
slug: 261-rockchip-android-samba
lang: fr
date: '2026-10-30'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Référence de la plateforme pour les développeurs ArmSoM. Source: RK-SM-YF-295 V1.0.0. Faites correspondre le SoC, Android SDK/BSP, la configuration du noyau et les outils de fournisseur à votre carte avant l'utilisation; la source n'établit pas de support pour une carte ArmSoM spécifique ou la libération du noyau. Aucune validation matérielle ArmSoM n'a été effectuée. Les exemples et les captures d'écran proviennent de la source, et non des résultats des tests ArmSoM.

## Portée de la source {#source-scope}

Ce guide V1.0.0 décrit Samba sur Rockchip Android 10/11. La source énumère toutes les puces Rockchip, mais c'est la portée de la plateforme source, pas une revendication que chaque image ArmSoM inclut le client ou le support CIFS. Seul un PDF chinois a été fourni; les quatre versions utilisent ses deux captures d'écran originales.

## 1 client Samba {#1-samba-client}

### 1.1 Application client Android Samba {#11-android-samba-client-application}

Google fournit le client Android Samba open-source à [samba-documents-provider](https://github.com/google/samba-documents-provider/). Le guide source indique qu'aucune APC précompilée officielle n'a été fournie : construire à partir de la source, ou obtenir une APC compilée par quelqu'un d'autre. Cette déclaration décrit le guide original, et non une nouvelle vérification des versions actuelles.

![Formulaire de connexion client Samba Android](/docs/rockchip-android-samba/images/p002-01.webp)

*Android Samba Formulaire de connexion client — source chinoise PDF; figure originale, p. 2.*

Entrez le dossier partagé par le serveur Samba et les détails du compte, puis sélectionnez `MOUNT`. Après un montage réussi, l'application ouvre automatiquement les fichiers Google pour parcourir le partage monté.

![Part montée dans les fichiers Google](/docs/rockchip-android-samba/images/p003-01.webp)

*Part dans les fichiers Google — source chinoise PDF; chiffre original, p. 3.*

### 1.2 Monter une part de Samba depuis la ligne de commande {#12-mount-a-samba-share-from-the-command-line}

Le noyau doit supporter le CIFS. Activez l'option suivante du noyau, rebâtissez l'image du noyau et clignotez-la. La procédure originale ne nécessite aucun changement côté Android.

```text
CONFIG_CIFS=y
```

Configurer un serveur Samba sur le PC d'abord; la configuration du serveur est en dehors du guide source. Sur l'appareil, entrez le shell ADB, créez le point de montage, puis montez le partage. La deuxième commande de montage est l'exemple concret original; utilisez une commande de montage appropriée à votre serveur.

```sh
adb shell
mkdir -p /sdcard/share
mount -t cifs -o username=<SMB_USER>,password=<SMB_PASSWORD>,vers=2.1 //<SMB_IP>/<SMB_PATH> /sdcard/share

mount -t cifs -o username=all,password=all,vers=2.1 //10.10.10.201/all /sdcard/share
```

Après le montage, listez le répertoire partagé. Démontez-le quand vous aurez fini.

```sh
ls -l /sdcard/share
umount /sdcard/share
```

Documentation officielle connexe: [ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

{% endraw %}
