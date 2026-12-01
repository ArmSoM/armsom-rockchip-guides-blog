---
title: Rockchip Android 12 à Android 14 OTA Upgrade Guide
description: Guide de mise à niveau de Rockchip Android 12 to Android 14 OTA — RK3588/RK356x/RK3399, BSP, paramètre, fstab, données utilisateur
excerpt: Rockchip Android 12 à Android 14 OTA Upgrade Guide
translation_key: 250-rockchip-ota-android12-to14
slug: 250-rockchip-ota-android12-to14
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
- RK3588
- RK356x
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android 12 à Android 14 OTA Upgrade Guide

Référence de la plate-forme ArmSoM, basée sur la source chinoise RK-KF-YF-796 V1.0.0, couvrant la migration OTA non-AB d'Android 12 à 14. Sa table de produits énumère RK3326/RK3399/RK356x/RK3588 et les noyaux 6.1/5.10/4.19. Cela n'établit pas de support pour chaque combinaison puce/kernel ou de soutien direct de mise à niveau pour toute carte ArmSoM. Vérifiez le BSP Android réel, cible déjeuner, partitions, cryptage et l'adaptation de l'appareil. Aucune validation matérielle n'a été effectuée.

Avertissement : la source inclut la désactivation de FRP, les paramètres de débogage de SELinux et un correctif qui efface automatiquement les données. Évaluer uniquement dans le développement contrôlé sur les appareils autorisés; valider la sécurité de production séparément et sauvegarder les données d'abord. Aucune commande n'a été exécutée ou des correctifs téléchargés.

| Chips listés dans la source | Versions en noyau listées dans la source |
| --- | --- |
| RK3326/RK3399/RK356x/RK3588 | 6.1, 5.10, 4.19 |

## 1. Aperçu général {#1-overview}

Ce document décrit la migration en OTA de Rockchip Android 12.0 vers Android 14.0.

## 2. Android 14.0 patchs {#2-android-140-patches}

Appliquer les correctifs ci-dessous sur Android 14.0 SDK. La source fournit tous les correctifs à https://pan.baidu.com/s/1IIvpiRiy6dTJ6R6Uf2ZSrQ ; code d'accès : `vgp7` ; mot de passe d'archive : `rk12to14JDY39`.

### 2.1 RK3588 {#21-rk3588}

1. Dans `device/rockchip/common`, appliquer `jdy_device_rockchip_common_device.diff` et `jdy_device_rockchip_common_manifests.diff`.
2. Dans `build/make`, appliquer `jdy_build_make.diff`.
3. Pour RK3588, la source indique que Android 14 permet FRP par défaut alors qu'Android 12 ne le fait pas. Pour correspondre au projet Android 12, désactiver FRP seulement si ce projet utilise réellement cette configuration ; la configuration du projet existante fait autorité.

```diff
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

### 2.2 RK356X {#22-rk356x}

1. Dans `device/rockchip/common`, appliquer `jdy_device_rockchip_common_device.diff` et `jdy_device_rockchip_common_manifests.diff`.
2. Dans `build/make`, appliquer `jdy_build_make.diff`.
3. Pour rk3568, appliquer `0001-Add-rk3568_s.patch` dans `device/rockchip/rk356x`.

Pour rk3566, appliquez `0002-Add-rk3566_s.patch` dans `device/rockchip/rk356x`.

Pour la variante rk3566 Go, appliquez `0003-Add-rk3566_sgo.patch` dans `device/rockchip/rk356x`. Ajouter les rubriques appropriées à `device/rockchip/rk356x/AndroidProducts.mk`; l'exemple rk3568 suit.

```diff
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

4. Pour RK356X, la source indique également que Android 14 permet FRP par défaut alors que Android 12 ne le fait pas. Correspond à la configuration réelle du projet Android 12. Si la désactivation de FRP est nécessaire, définissez `BUILD_WITH_GOOGLE_FRP := false` dans le `BoardConfig.mk` pertinent sous `device/rockchip/rk356x/XXX`, par exemple:

```diff
+BUILD_WITH_GOOGLE_FRP := false
```

Si FRP doit être désactivé, appliquez également `jdy_packages_apps_Settings.diff` dans `packages/apps/Settings`.

### 2.3 Autres puces, telles que RK3399 {#23-other-chips-such-as-rk3399}

1. Dans `device/rockchip/common`, appliquer `jdy_device_rockchip_common_device.diff` et `jdy_device_rockchip_common_manifests.diff`.
2. Dans `build/make`, appliquer `jdy_build_make.diff`.
3. Copiez l'entrée correspondante du déjeuner du projet Android 12 SDK dans le SDK Android 14, comme `rk3399_Android12`, `rk3568_s` ou `rk3588_s`.
4. La source indique que Android 14 permet FRP par défaut alors qu'Android 12 ne le fait pas. Si nécessaire, désactiver FRP pour correspondre à la configuration réelle Android 12. La source utilise ce patch de référence:

```diff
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

## 3. Mise à niveau Android 12.0 vers Android 14.0 {#3-upgrading-android-120-to-android-140}

Générez le paquet OTA sur la plateforme Rockchip Android 14.0 comme suit, puis placez-le sur le périphérique Rockchip Android 12,0 et effectuez une mise à jour normale OTA. Lire la section 4, Précautions, d'abord (la source se réfère incorrectement à . Précautions d'emploi).

1. Sélectionnez la cible de migrement de 12,0 à 14,0, comme `rk3568_s` ou `rk3588_s`. Son répertoire de projet peut normalement être copié directement depuis le SDK Android 12.

2. Construisez le système normalement : build uboot et kernel, lancez le déjeuner, puis exécutez la commande source suivante.

```text
make clean && make –j32 && make dist -j32 && ./mkimage.sh ota
```

3. Prenez le paquet de mise à jour généré à l'étape 2 et nommez-le `update.zip`.

4. Mettez le `update.zip` correspondant sur l'appareil Android 12 et mettez-le à jour.

Remarque: Si l'installation Android 12.0 actuelle a été elle-même mise à niveau à partir d'Android 11.0 en utilisant `Rockchip_Developer_Guide_OTA_from_Android11_to_Android12_CN`, la migration vers Android 14.0 suit `Rockchip_Developer_Guide_OTA_from_Android11_to_Android14_CN`: sélectionnez la cible de déjeuner Android 11.0 dans le SDK Android 14.0, comme `rk3399_Android11`, construire normalement, et mettre le paquet résultant sur cet appareil Android 12.0. La source épeler ce paquet `upddate.zip` ici, contrairement à `update.zip` ailleurs; vérifier le nom du fichier réel.

## 4. Précautions {#4-precautions}

1. Pour la validation et le débogage, utilisez userdebug construit sur chaque plate-forme Android, comme Android 12.0 et 14.0, et définissez `BOARD_SELINUX_ENFORCING := false`. Cette configuration de test source n'est pas une recommandation de sécurité de production.

2. Avant d'OTA, assurez-vous que la table de partition dans `parameter` est identique. Pour la migration de 12,0 à 14,0, le firmware 14,0 construit doit utiliser le même `parameter` que 12,0.

3. Avant OTA, le système de fichiers de données et le mode de chiffrement dans fstab, comme `fstab.rk30board`, doivent correspondre. Pour la migration de 12,0 à 14,0, le firmware 14,0 construit doit conserver le système de fichiers de données 12,0 et le mode de chiffrement.

4. Vérifiez que le firmware fonctionne lui-même avant OTA. Pour la migration de 12,0 à 14.0, clignotez le firmware 14,0 construit à l'aide d'un outil tel que RKDevTool et confirmez le démarrage normal et le fonctionnement correct de toutes les fonctions.

5. données et maître de clé

(1) Après une mise à niveau de la version majeure, la source recommande fortement d'effacer les données pour éviter les problèmes de compatibilité complexes qui empêchent Android de démarrer. Le correctif de référence suivant dans le dépôt `build/make` SDK 14 Android efface automatiquement les données après la mise à jour. **Ceci détruit les données utilisateur; sauvegardez-les et obtenez l'autorisation avant utilisation.**

```diff
diff --git a/tools/releasetools/ota_from_target_files.py b/tools/releasetools/ota_from_target_files.py
index d1b935845f..a3f2e28af0 100755
--- a/tools/releasetools/ota_from_target_files.py
+++ b/tools/releasetools/ota_from_target_files.py
@@ -279,7 +279,7 @@ logger = logging.getLogger(__name__)
 OPTIONS = ota_utils.OPTIONS
 OPTIONS.verify = False
 OPTIONS.patch_threshold = 0.95
-OPTIONS.wipe_user_data = False
+OPTIONS.wipe_user_data = True
 OPTIONS.extra_script = None
 OPTIONS.worker_threads = multiprocessing.cpu_count() // 2
 if OPTIONS.worker_threads == 0:
@@ -1498,14 +1498,15 @@ def main(argv):
   else:
     OPTIONS.info_dict = ParseInfoDict(args[0])

-  if OPTIONS.wipe_user_data:
+  '''if OPTIONS.wipe_user_data:
     if not OPTIONS.vabc_downgrade:
       logger.info("Detected downgrade/datawipe OTA."
                   "When wiping userdata, VABC OTA makes the user "
                   "wait in recovery mode for merge to finish. Disable VABC by "
                   "default. If you really want to do VABC downgrade, pass "
                   "--vabc_downgrade")
-      OPTIONS.disable_vabc = True
+      OPTIONS.disable_vabc = True'''
+  if OPTIONS.downgrade:
     # We should only allow downgrading incrementals (as opposed to full).
     # Otherwise the device may go back from arbitrary build with this full
     # OTA package.
```

(2) Si les données doivent vraiment être conservées après la mise à jour:

a. Première suivre la section 3. Si Android atteint son écran principal après la mise à jour, ignorer l'élément b; sinon le suivre.

b. Obtenez les correctifs pertinents du répertoire `userdata_patches` à https://pan.baidu.com/s/1kugy2rNZWu9w-aAG6qlRtA (code d'accès `jset`) et appliquez-les aux dépôts SDK Android 14 correspondants. Voir `userdata_patches/README.txt` pour les instructions d'utilisation.

**Ces correctifs s'appliquent uniquement aux projets de mise à niveau des appareils Android 12 existants vers Android 14; ne les utilisez pas lors du développement de nouveaux appareils Android 14.**

## Notes d'édition et notes de source {#editorial-and-source-notes}

- Aucun PDF correspondant en anglais n'a été fourni; l'anglais, le russe et l'allemand sont traduits de l'organisme technique chinois. Il n'y a pas de chiffres techniques. La portée du tableau des produits est conservée ci-dessus.
- Les quatre chapitres des pages PDF 4 à 7 sont conservés; la page 8 est vide. Les documents non techniques, l'audience et l'historique de la révision sont omis. La dernière restriction à l'utilisation des correctifs de données utilisateur sur les nouveaux appareils Android 14 est restaurée depuis la dernière ligne de la page 7.
- La commande source build utilise `–j32` (U+2013), pas un tiret ASCII. Il est conservé comme texte source; vérifier avant de courir et ne pas le copier aveuglément. La première ligne de diff enveloppée visuellement est jointe; les autres paramètres de code sont inchangés.
- La section 3 indique incorrectement . Précautions , c'est la section 4. `upddate.zip` est en conflit avec `update.zip` et n'est pas traité comme un nom de fichier vérifié.
- La section 2.3 répète une phrase de chemin et réutilise un exemple RK3588; ni ne prouve une applicabilité directe à RK3399. Les liens de téléchargement, les codes d'accès et le mot de passe d'archive proviennent du PDF et n'ont pas été téléchargés ou validés; ils ne sont pas des identifiants locaux.

[Rockchip](https://www.rock-chips.com/) · [ArmSoM](https://docs.armsom.org/) · [AOSP OTA](https://source.android.com/docs/core/ota/tools) · [AOSP A/B](https://source.android.com/docs/core/ota/ab)

{% endraw %}
