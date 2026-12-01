---
title: 'Rockchip Non-A/B OTA: Android 13 à Android 14'
description: Compléter les données non A/B OTA/keymaster patch, construire des étapes, des branches de mise à niveau-histoire et des exigences de compatibilité de partition.
excerpt: Compléter les données non A/B OTA/keymaster patch, construire des étapes, des branches de mise à niveau-histoire et des exigences de compatibilité de partition.
translation_key: 251-rockchip-ota-android13-to14
slug: 251-rockchip-ota-android13-to14
lang: fr
date: '2026-10-26'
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

Référence de la plate-forme ArmSoM: complète non-A/B Android 13→14 procédure OTA du document chinois RK-KF-YF-788 V1.0.0. Son champ d'application énumère RK3326/RK3399/RK356x/RK3588/RK3562 et les noyaux 5.10 et 6.10; le 6.10 est conservé, et non modifié en silence au 6.1. Ceci ne certifie pas de panneau ArmSoM. Vérifiez le tableau réel, Android BSP, partitions et configuration de sécurité; validation matérielle n'a pas été effectuée. Seule une source chinoise est disponible. Il ne contient aucune illustration technique; les tableaux et correctifs restent modifiables.

> Risque : le patch source efface les données utilisateur et le paramètre de débogage affaiblit la protection de SELinux. Ce sont des exemples sources, pas des commandes exécutées. Sauvegarder les données et examiner indépendamment le SDK cible; ne pas les traiter comme une configuration de production.

| Source: SCO | Cerneaux sources |
| --- | --- |
| RK3326/RK3399/RK356x/RK3588/RK3562 | 5.10, 6.10 |

## 1. Aperçu général {#1-overview}

Ce guide décrit la mise à niveau d'un système Rockchip Android 13.0 non-A/B vers un système Android 14.0 non-A/B via OTA.

## 2. Android 14.0 patchs {#2-android-140-patches}

### 2.1 partition de données et maître de clé {#21-data-partition-and-keymaster}

(1) Après une mise à niveau de la version majeure, la source recommande fortement d'essuyer `data` pour éviter les problèmes complexes de compatibilité qui empêchent Android de démarrer. L'application du correctif de référence suivant dans le dépôt `build/make` Android 14 SDK efface automatiquement `data` après la mise à niveau.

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

(2) Pour conserver `data` après la mise à niveau :

a. Effectuez d'abord la mise à niveau dans la section 3. Si l'interface principale d'Android commence normalement, sautez b; sinon suivez b.

b. Obtenez les correctifs applicables de `userdata_patches` à la source de téléchargement ci-dessous et appliquez-les aux dépôts SDK Android 14 correspondants. Suivez `README.txt` dans ce répertoire pour l'utilisation exacte.

Téléchargement source : [patchs](https://pan.baidu.com/s/1HcH1QbUE4mAJplV5KoP-1w), code d'extraction `0nsa`. La disponibilité actuelle n'est pas vérifiée; rien n'a été téléchargé ou exécuté.

Important: ces correctifs ne sont que pour des projets de mise à niveau Android 13 existants vers Android 14; ne les utilisez pas pour les nouveaux appareils Android 14.

## 3. Modernisation Android 13.0 vers Android 14.0 {#3-upgrading-android-130-to-android-140}

Générez le paquet OTA correspondant sur la plateforme Rockchip Android 14.0, copiez-le sur l'appareil Rockchip Android 13.0 et effectuez une mise à jour normale en OTA. Lisez d'abord les précautions à la rubrique 4.

1. Sélectionnez la cible Android 13→14 `lunch`, par exemple `lunch rk3588_t-userdebug` ou `lunch rk3568_t-userdebug`. Le répertoire correspondant du projet de déjeuner peut normalement être copié à partir de l'Android 13 SDK.
2. Construisez le système normalement : compilez uboot et noyau, lancez le déjeuner, puis utilisez la commande source :

```shell
make clean && make –j32 && make dist -j32 && ./mkimage.sh ota
```

Le premier `–j32` contient un tiret non ASCII dans la source et est conservé pour traçabilité; vérifier l'option réelle avant exécution. Ce n'est pas une garantie que la copie directe fonctionnera.

3. Prenez le paquet de l'étape 2 et appelez-le `update.zip`.
4. Placez le `update.zip` correspondant sur l'appareil Android 13 et la mise à niveau.

**Historique de la mise à niveau:**

(1) Si le Android 13.0 actuel a été mis à niveau à partir d'Android 12,0 en utilisant `Rockchip_Developer_Guide_OTA_from_Android12_to_Android13_CN`, la mise à niveau ultérieure à 14.0 suit `Rockchip_Developer_Guide_OTA_from_Android12_to_Android14_CN`: sélectionnez la cible de déjeuner Android 12,0 dans l'arborescence 14.0, comme `lunch rk3568_s-userdebug` ou `lunch rk3588_s-userdebug`, construire normalement, et placer le paquet épelé `upddate.zip` dans la source sur ce que ce paragraphe appelle le périphérique -.

(2) Si Android 13.0 est venu d'Android 11.0 en utilisant `Rockchip_Developer_Guide_OTA_from_Android11_to_Android13_CN`, suivez `Rockchip_Developer_Guide_OTA_from_Android11_to_Android14_CN`: sélectionnez la cible de déjeuner Android 11.0 dans l'arbre 14.0, comme `lunch rk3568_r-userdebug`, construire normalement, et placez la source-orthographe `upddate.zip` sur ce que ce paragraphe appelle le -.

Note éditoriale : `upddate.zip` est en conflit avec `update.zip` dans la procédure principale, et -Android 14.0 périphérique - , est en conflit avec le contexte Android 13.0 pré-upgrade. Les deux écarts de source sont conservés; vérifier le nom réel du fichier et le périphérique cible.

## 4. Précautions {#4-precautions}

1. Pour la validation/débogage, la source nécessite `userdebug` sur chaque plate-forme Android, comme Android 13.0/14.0, avec la variable suivante. Cet exemple de débogage ne doit pas être adopté directement pour la production.

```make
BOARD_SELINUX_ENFORCING := false
```

2. Avant OTA, assurez-vous que les tables de partition `parameter` correspondent. Pour 13.0→14.0, le firmware 14.0 doit utiliser le même `parameter.txt` que 13.0.
3. Assurez-vous de faire correspondre les systèmes de fichiers et le chiffrement dans `fstab`, par exemple `fstab.rk30board`. Pour 13.0→14.0, le système de fichiers de données et le chiffrement de 14.0 doivent correspondre à 13.0.
4. Vérifiez que le firmware fonctionne lui-même avant OTA. Pour 13.0→14.0, clignotez le firmware 14.0 avec un outil tel que `RKDevTool` et confirmez le démarrage normal et le fonctionnement correct de toutes les fonctions.

Contexte officiel: [AOSP non-A/B OTA](https://source.android.com/docs/core/ota/nonab). Cette référence ne valide pas les correctifs Rockchip source sur un SDK courant.

{% endraw %}
