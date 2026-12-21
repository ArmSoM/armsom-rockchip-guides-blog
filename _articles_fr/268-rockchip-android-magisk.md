---
title: 'Rockchip Android Magisk installation: Pie et Q référence'
description: Terminer les procédures d'installation historiques d'image de démarrage et de TWRP, la configuration du disque et les notes sources de SafetyNet.
excerpt: Terminer les procédures d'installation historiques d'image de démarrage et de TWRP, la configuration du disque et les notes sources de SafetyNet.
translation_key: 268-rockchip-android-magisk
slug: 268-rockchip-android-magisk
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

## Portée et source historique {#scope-and-historical-source}

Il s'agit d'une adaptation technique complète du guide d'installation Magisk anglais fourni pour Rockchip Android Pie et Android Q. Sa couverture indique V1.0.1, mais son tableau de révision atteint V1.0.2; les deux identifiants sont conservés comme une divergence de source. Les instructions décrivent le flux de travail historique MagiskManager, Magisk Hide et SafetyNet. Ils ne sont pas une recommandation d'installation actuelle ou une garantie que les contrôles d'intégrité peuvent être passés. Aucune carte ArmSoM spécifique, version BSP build ou noyau n'est vérifiée; vérifiez la mise en page réelle de l'image de démarrage et la première adaptation SDK. Aucun flash, installation racine ou essais matériels n'ont été effectués. La seule capture d'écran source en anglais est utilisée dans les quatre langues, car aucun PDF chinois n'a été fourni.

## 1 Présentation {#1-introduction}

La source décrit Magisk comme une boîte à outils open-source pour personnaliser Android, prenant en charge Android 5.0 (API 21) et plus tard. Il couvre root, boot scripts, SELinux patchs et la suppression de AVB2.0, dm-vérity et forceencrypt. Son interface Systemless modifie le comportement du système ou du fournisseur tout en laissant les partitions réelles intactes. Le texte historique décrit également les modifications à apporter aux contrôles d'intégrité dans les applications bancaires, les applications de surveillance d'entreprise, les systèmes anti-chauds de jeu et Google SafetyNet; il s'agit d'une réclamation de source, et non d'une capacité actuelle vérifiée.

Référence en amont: [Magisk](https://github.com/topjohnwu/Magisk).

## 2 Méthodes d'installation {#2-installation-methods}

La source fournit deux méthodes d'intégration:

1. Flasher une image de démarrage corrigée par Magisk Manager.
2. Flash a Magisk ZIP par une récupération tierce, comme TWRP.

## 3 Flash une image de démarrage corrigée par Magisk Manager {#3-flash-a-boot-image-patched-by-magisk-manager}

La source dit que la plupart des dispositifs Rockchip sont non-A/B. Dans Android Pie, les appareils non A/B utilisent système-comme-racine, sans ramdisk dans `boot.img`. Parce que Magisk place ses fichiers dans le disque de démarrage, ce disque doit être présent. Dans Android Q, le disque ram est retourné à `boot.img`. Après l'arrangement A/B-device, un disque de rams peut être ajouté à `boot.img`, avec `skip_initramfs` dans la ligne cmd pour le sauter.

### 3.1 Préparation {#31-preparation}

Construisez `boot.img` avec un disque de ram : activez `BOOTIMG_SUPPORT_MAGISK` et créez l'image de démarrage. La source imprime l'emplacement BoardConfig sous la forme de `device/rockchip/rk3328/rk3328_box BoardConfig.mk` (avec un espace); vérifier le chemin réel du fichier au lieu d'interpréter ce mode de commande.

```make
BOOTIMG_SUPPORT_MAGISK := true
```

```sh
make bootimage
```

Pour Android Q, sautez cette étape de préparation de construction car `boot.img` contient déjà un disque de ram. Télécharger MagiskManager depuis [les versions en amont](https://github.com/topjohnwu/Magisk/releases), en sélectionnant une version qui correspond à ce flux de travail historique.

### 3.2 Installation {#32-installation}

1. Poussez `boot.img` sur l'appareil.

```sh
adb push path/to/boot.img /storage/emulated/0/Download
```

2. Installez MagiskManager.

```sh
adb install /path/to/MagiskManager.apk
```

3. Dans MagiskManager, choisissez **install → Fichier image de démarrage de patch**, puis sélectionnez le `boot.img` copié à l'étape 1. MagiskManager télécharge le Magisk ZIP et corrige automatiquement l'image.
4. Tirez l'image patchée sur le PC.

```sh
adb pull /storage/emulated/0/Download/boot_patched.img
```

5. Flash `boot_patched.img` vers la partition de démarrage avec AndroidTools.

Remarques de sources:

1. Si l'APK s'écrase après avoir choisi Patch Boot Image File, la source suggère d'installer un explorateur de fichiers tiers, en donnant à ES File Explorer File Manager comme exemple historique.
2. Si adb devient indisponible après l'installation, désactive **Paramètres → Paramètres → Magisk Hide**, puis redémarre.
3. Connectez-vous au réseau après l'installation de MagiskManager. Sans accès réseau, le bouton d'installation peut manquer, comme dans la figure 1.

![Graphique 1. MagiskManager sans le bouton d'installation; PDF original en anglais, page 5.](/docs/rockchip-android-magisk/images/magisk-manager.webp)

Graphique 1. MagiskManager sans le bouton d'installation; PDF original en anglais, page 5.

## 4 Flashez la ZIP Magisk par le biais du PRTT {#4-flash-the-magisk-zip-through-twrp}

### 4.1 Préparation {#41-preparation}

- Construisez [Rockchip TWRP](https://github.com/rockchip-software/TWRP).
- Construisez `boot.img` avec un disque de ram comme ci-dessus.
- Télécharger `Magisk.zip` depuis les [Communiqués Magisk](https://github.com/topjohnwu/Magisk/releases).

### 4.2 Installation {#42-installation}

1. Flash TWRP (`recovery.img`) et `boot.img` avec AndroidTool.
2. Poussez `Magisk.zip` sur l'appareil.

```sh
adb push /path/to/Magisk.zip /sdcard/
```

3. Redémarrer en récupération.

```sh
adb reboot recovery
```

4. Installez `Magisk.zip` via TWRP.
5. Redémarrez l'appareil.
6. Installez MagiskManager.

```sh
adb install /path/to/MagiskManager.apk
```

## 5 Contrôle SafetyNet — procédure de source historique {#5-safetynet-check--historical-source-procedure}

La source divise SafetyNet en compatibilité CTS et intégrité de base. Il décrit le CTS comme une vérification côté serveur difficile à piocher et l'intégrité de base comme une vérification côté périphérique à moindre sécurité. Certaines applications n'utilisent que l'intégrité de base et peuvent fonctionner même si la vérification complète de SafetyNet échoue. Ces descriptions sont conservées dans leur contexte historique.

La source dit que si l'intégrité de base est vraie mais SafetyNet échoue, Google peut ne pas faire confiance à l'appareil. Sa solution proposée est de faire correspondre les valeurs de propriété à un ROM qui passe, notamment `ro.build.fingerprint`, en utilisant le module MagiskHide Props Config. Cela n'établit pas la certification ni ne garantit un contrôle réussi.

Les options d'installation originales sont la section Téléchargements de Magisk Manager, ou un ZIP du thread de support Manager/module installé dans **Magisk Manager → Modules** ou récupération comme TWRP. Après l'installation du module et le redémarrage, la source donne :

```sh
adb shell
su
props
```

Sélectionnez une empreinte digitale certifiée dans la liste fournie. Les références sources [document de MagiskHide SafetyNet](https://www.didgeridoohan.com/magisk/MagiskHideSafetyNet) et [MagiskHidePropsConf](https://github.com/Magisk-Modules-Repo/MagiskHidePropsConf).

Note de source : supprimer d'abord tout autre outil racine intégré.

Documentation de la plateforme ArmSoM : [docs.ArmSoM.org](https://docs.armsom.org/).

{% endraw %}
