---
title: 'Rockchip A/B OTA: Android 12 à Android 14 Guide de mise à niveau'
description: 'Rockchip A/B OTA: Android 12 à Android 14 Upgrade Guide — A/B, Virtual A/B, BSP, Keymaster, données utilisateur'
excerpt: 'Rockchip A/B OTA: Android 12 à Android 14 Guide de mise à niveau'
translation_key: 240-rockchip-ab-ota-android12-to14
slug: 240-rockchip-ab-ota-android12-to14
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- Rockchip
- ArmSoM
- Android
- OTA
- A/B
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip A/B OTA: Android 12 à Android 14 Guide de mise à niveau

Référence de la plateforme ArmSomM basée sur la source chinoise RK-KF-YF-795 V1.0.0. Sa table de produits énumère RK3326/RK3399/RK356x/RK3588 et les noyaux 6.1/5.10/4.9; ces valeurs originales n'établissent pas le support pour chaque combinaison puce/kernel ou ArmSoM. Vérifier le BSP Android réel, cible de déjeuner, mode A/B, partitions et chiffrement. Aucune validation matérielle n'a été effectuée.

Les paramètres de flash et de sécurité nécessitent des dispositifs de développement et des sauvegardes autorisés. Les paramètres source userdebug/SELinux sont des références de débogage, et non des recommandations de sécurité de production. Aucune commande n'a été exécutée ou des correctifs téléchargés.

| Chips listés dans la source | Versions en noyau listées dans la source |
| --- | --- |
| RK3326/RK3399/RK356x/RK3588 | 6.1, 5.10, 4.9 |

## 1. Aperçu général {#1-overview}

Ce document décrit la migration en OTA de Rockchip Android 12.0 A/B vers Android 14.0 A/B.

## 2. Android 14.0 patchs {#2-android-140-patches}

Appliquer les correctifs ci-dessous sur Android 14.0 SDK. La source fournit tous les correctifs à https://pan.baidu.com/s/1IIvpiRiy6dTJ6R6Uf2ZSrQ ; code d'accès : `vgp7` ; mot de passe d'archive : `rk12to14JDY39`.

### 2.1 RK3588 {#21-rk3588}

1. Dans `device/rockchip/common`, appliquer `jdy_device_rockchip_common_device.diff` et `jdy_device_rockchip_common_manifests.diff`.
2. Dans `build/make`, appliquer `jdy_build_make.diff`.
3. Pour RK3588, la source indique que Android 14 permet FRP par défaut alors qu'Android 12 ne le fait pas. Pour correspondre au projet Android 12, désactiver FRP seulement si ce projet utilise réellement cette configuration ; la configuration du projet existante fait autorité.

```text
diff --git a/rk3588_s/BoardConfig.mk b/rk3588_s/BoardConfig.mk
index a1c5c20..64afecc 100644
--- a/rk3588_s/BoardConfig.mk
+++ b/rk3588_s/BoardConfig.mk
@@ -37,3 +37,5 @@ PRODUCT_KERNEL_DTS := rk3588-evb1-lp4-v10
 BOARD_GSENSOR_MXC6655XA_SUPPORT := true
 BOARD_CAMERA_SUPPORT_EXT := true
 BOARD_HS_ETHERNET := true
+
+BUILD_WITH_GOOGLE_FRP := false
```

Si FRP doit être désactivé, appliquez également `jdy_packages_apps_Settings.diff` dans `packages/apps/Settings`.

(4) Activer les paramètres A/B correspondants sous `device/rockchip/rk3588` ; ils doivent correspondre au projet Android 12 original. Exemple de source:

```text
-BOARD_USES_AB_IMAGE := false
-BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
```

### 2.2 RK356X {#22-rk356x}

1. Dans `device/rockchip/common`, appliquer `jdy_device_rockchip_common_device.diff` et `jdy_device_rockchip_common_manifests.diff`.
2. Dans `build/make`, appliquer `jdy_build_make.diff`.
3. Pour rk3568, appliquer `0001-Add-rk3568_s.patch` dans `device/rockchip/rk356x`.

Pour rk3566, appliquez `0002-Add-rk3566_s.patch` dans `device/rockchip/rk356x`.

Pour la variante rk3566 Go, appliquez `0003-Add-rk3566_sgo.patch` dans `device/rockchip/rk356x`. Ajouter les rubriques appropriées à `device/rockchip/rk356x/AndroidProducts.mk`; l'exemple rk3568 suit.

```text
diff --git a/AndroidProducts.mk b/AndroidProducts.mk
index 70af8e4..eaa4c50 100644
--- a/AndroidProducts.mk
+++ b/AndroidProducts.mk
@@ -15,11 +15,14 @@
 #

 PRODUCT_MAKEFILES := \
+        $(LOCAL_DIR)/rk3568_s/rk3568_s.mk \
         $(LOCAL_DIR)/rk3566_tgo/rk3566_tgo.mk \
         $(LOCAL_DIR)/rk3566_t/rk3566_t.mk \
         $(LOCAL_DIR)/rk3568_t/rk3568_t.mk

 COMMON_LUNCH_CHOICES := \
+    rk3568_s-userdebug \
+    rk3568_s-user \
     rk3566_tgo-userdebug \
     rk3566_tgo-user \
     rk3566_t-userdebug \
```

(4) Ce paragraphe source dit Android 13 SDK permet FRP par défaut, tandis que Android 12 ne correspond pas; correspondent au projet Android 12 réel. Définir `BUILD_WITH_GOOGLE_FRP := false` dans `device/rockchip/rk356x/XXX/BoardConfig.mk` si nécessaire. -Android 13 , conflit avec la cible Android 14 document et est conservé pour vérification.

```text
+BUILD_WITH_GOOGLE_FRP := false
```

Si FRP doit être désactivé, appliquez également `jdy_packages_apps_Settings.diff` dans `packages/apps/Settings`.

(5) Activer les paramètres A/B correspondants sous `device/rockchip/rk356x/XXX`; ils doivent correspondre au projet Android 12 original. Exemple de source:

```text
-BOARD_USES_AB_IMAGE := false
-BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
```

### 2.3 Autres puces, telles que RK3399 {#23-other-chips-such-as-rk3399}

1. Dans `device/rockchip/common`, appliquer `jdy_device_rockchip_common_device.diff` et `jdy_device_rockchip_common_manifests.diff`.
2. Dans `build/make`, appliquer `jdy_build_make.diff`.
3. Copiez l'entrée correspondante du déjeuner du projet Android 12 SDK dans le SDK Android 14, comme `rk3399_Android12`, `rk3568_s` ou `rk3588_s`.
4. La source indique que Android 14 permet FRP par défaut alors qu'Android 12 ne le fait pas. Si nécessaire, désactiver FRP pour correspondre à la configuration réelle Android 12. La source utilise ce patch de référence:

```text
diff --git a/rk3588_s/BoardConfig.mk b/rk3588_s/BoardConfig.mk
index a1c5c20..64afecc 100644
--- a/rk3588_s/BoardConfig.mk
+++ b/rk3588_s/BoardConfig.mk
@@ -37,3 +37,5 @@ PRODUCT_KERNEL_DTS := rk3588-evb1-lp4-v10
 BOARD_GSENSOR_MXC6655XA_SUPPORT := true
 BOARD_CAMERA_SUPPORT_EXT := true
 BOARD_HS_ETHERNET := true
+
+BUILD_WITH_GOOGLE_FRP := false
```

Si FRP doit être désactivé, appliquez également `jdy_packages_apps_Settings.diff` dans `packages/apps/Settings`.

(4) Activer les paramètres A/B correspondants sous `device/rockchip/rk3588` ; ils doivent correspondre au projet Android 12 original. Exemple de source:

```text
-BOARD_USES_AB_IMAGE := false
-BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
```

## 3. Mise à niveau Android 12.0 vers Android 14.0 {#3-upgrading-android-120-to-android-140}

Générez le paquet OTA sur la plateforme Rockchip Android 14.0 comme suit, puis placez-le sur le périphérique Rockchip Android 12,0 et effectuez une mise à jour normale OTA. Lire la section 4, Précautions, d'abord (la source se réfère incorrectement à . Précautions d'emploi).

1. Sélectionnez la cible de migrement de 12,0 à 14,0, comme `rk3568_s` ou `rk3588_s`. Son répertoire de projet peut normalement être copié directement depuis le SDK Android 12.

2. Construisez le système normalement : build uboot et kernel, lancez le déjeuner, puis exécutez la commande source suivante.

```text
make clean && make –j32 && make dist -j32 && ./mkimage_ab.sh ota
```

3. Prenez le paquet de mise à jour généré à l'étape 2 et nommez-le `update.zip`.

4. Mettez le `update.zip` correspondant sur l'appareil Android 12 et mettez-le à jour.

Remarque: Si l'installation Android 12.0 actuelle a été elle-même mise à niveau à partir d'Android 11.0 en utilisant `Rockchip_Developer_Guide_AB_System_OTA_from_Android11_to_Android12_CN`, la migration vers Android 14.0 suit `Rockchip_Developer_Guide_AB_System_OTA_from_Android11_to_Android14_CN`: sélectionnez la cible de déjeuner Android 11.0 dans le SDK Android 14.0, comme `rk3399_Android11`, construire normalement, et mettre le paquet résultant sur cet appareil Android 12.0. La source épeler ce paquet `upddate.zip` ici, contrairement à `update.zip` ailleurs; vérifier le nom du fichier réel.

## 4. Précautions {#4-precautions}

1. Pour la validation et le débogage, utilisez userdebug construit sur chaque plate-forme Android, comme Android 12.0 et 14.0, et définissez `BOARD_SELINUX_ENFORCING := false`. Cette configuration de test source n'est pas une recommandation de sécurité de production.

2. Avant d'OTA, assurez-vous que la table de partition dans `parameter` est identique. Pour la migration de 12,0 à 14,0, le firmware 14,0 construit doit utiliser le même `parameter` que 12,0.

3. Avant OTA, le système de fichiers de données et le mode de chiffrement dans fstab, comme `fstab.rk30board`, doivent correspondre. Pour la migration de 12,0 à 14,0, le firmware 14,0 construit doit conserver le système de fichiers de données 12,0 et le mode de chiffrement.

4. Vérifiez que le firmware fonctionne lui-même avant OTA. Pour la migration de 12,0 à 14.0, clignotez le firmware 14,0 construit à l'aide d'un outil tel que RKDevTool et confirmez le démarrage normal et le fonctionnement correct de toutes les fonctions.

5. données et maître de clé

a. Première suivre la section 3. Si Android atteint son écran principal après la mise à jour, ignorer l'élément b; sinon le suivre.

b. Obtenez les correctifs pertinents du répertoire `userdata_patches` à https://pan.baidu.com/s/1kugy2rNZWu9w-aAG6qlRtA (code d'accès `jset`) et appliquez-les aux dépôts SDK Android 14 correspondants. Voir `userdata_patches/README.txt` pour les instructions d'utilisation.

**Ces correctifs s'appliquent uniquement aux projets de mise à niveau des appareils Android 12 existants vers Android 14; ne les utilisez pas lors du développement de nouveaux appareils Android 14.**

## Notes d'édition et notes de source {#editorial-and-source-notes}

Pas de PDF en anglais; l'anglais, le russe et l'allemand traduisent le texte chinois complet. Il n'existe pas de chiffres techniques; la portée du tableau des produits est conservée ci-dessus. La couverture non technique, l'auditoire et les révisions sont omis. Source `–j32` utilise U+2013 et est conservé, pas réécrit silencieusement; vérifier avant de courir. L'écart entre `upddate.zip` et `update.zip` est explicite. Les liens et les codes de téléchargement proviennent de la source et n'ont pas été validés.

Section 2.2 dit Android 13 par défaut FRP malgré le thème Android 14. La section 2.3 utilise toujours des chemins rk3588 et répète l'article (4). La référence source à .3. Précautions , le chapitre 4. Ces problèmes sont conservés; les paramètres rk3588 ne sont pas supposés valides inchangés sur rk3399. Le noyau 4.9 n'est pas changé en 4.19. Cette source A/B ne contient aucun dispositif automatique de détection des données du guide non-AB; aucun n'est mélangé.

[Rockchip](https://www.rock-chips.com/) · [ArmSoM](https://docs.armsom.org/) · [AOSP OTA](https://source.android.com/docs/core/ota/tools) · [AOSP A/B](https://source.android.com/docs/core/ota/ab)

{% endraw %}
