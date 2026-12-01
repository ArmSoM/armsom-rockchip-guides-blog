---
title: 'Rockchip A/B OTA: Android 13 à Android 14 Guide de mise à niveau'
description: 'Rockchip A/B OTA: Android 13 à Android 14 Guide de mise à niveau — A/B, Virtual A/B, BSP, Keymaster, données utilisateur'
excerpt: 'Rockchip A/B OTA: Android 13 à Android 14 Guide de mise à niveau'
translation_key: 241-rockchip-ab-ota-android13-to14
slug: 241-rockchip-ab-ota-android13-to14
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

# Rockchip A/B OTA: Android 13 à Android 14 Guide de mise à niveau

Référence de la plateforme ArmSoM basée sur la source chinoise RK-KF-YF-787 V1.0.0. Sa table de produits énumère RK3326/RK3399/RK356x/RK3588/RK3562 et les noyaux 5.10/6.10; ces valeurs originales n'établissent pas la prise en charge de chaque combinaison puce/kernel ou ArmSoM. Vérifier le BSP Android réel, cible de déjeuner, mode A/B, partitions et chiffrement. Aucune validation matérielle n'a été effectuée.

Les paramètres de flash et de sécurité nécessitent des dispositifs de développement et des sauvegardes autorisés. Les paramètres source userdebug/SELinux sont des références de débogage, et non des recommandations de sécurité de production. Aucune commande n'a été exécutée ou des correctifs téléchargés.

| Chips listés dans la source | Versions en noyau listées dans la source |
| --- | --- |
| RK3326/RK3399/RK356x/RK3588/RK3562 | 5.10, 6.10 |

## 1. Aperçu général {#1-overview}

Ce document décrit la migration en OTA de Rockchip Android 13.0 A/B vers Android 14.0 A/B.

## 2. Android 14.0 patchs {#2-android-140-patches}

### 2.1 Configuration A/B {#21-ab-configuration}

Activer A/B dans le projet BoardConfig.mk. Android 14 doit correspondre à la configuration Android 13 A/B; si A/B virtuel n'a pas été activé sur Android 13, ne l'activer pas sur Android 14. Configuration de référence A/B:

```text
-BOARD_USES_AB_IMAGE := false
+BOARD_USES_AB_IMAGE := true
 BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
```

Configuration de référence virtuelle A/B :

```text
-BOARD_USES_AB_IMAGE := false
-BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
```

### 2.2 données et maître de clé {#22-data-and-keymaster}

a. Première suite au chapitre 3. Si Android atteint son écran principal après la mise à jour, ignorez b; sinon suivez b.

b. Obtenez des correctifs du répertoire userdata_patches au lien ci-dessous et appliquez-les aux dépôts SDK Android 14 correspondants. L'utilisation est décrite dans le répertoire README.txt.

Lien : https://pan.baidu.com/s/1HcH1QbUE4mAJplV5KoP-1w ; code d'accès : `0nsa`.

Seulement pour les projets de mise à niveau existants Android 13 appareils à Android 14. N'utilisez pas ces correctifs pour les nouveaux appareils Android 14.

## 3. Modernisation Android 13.0 vers Android 14.0 {#3-upgrading-android-130-to-android-140}

Générer le paquet OTA sur Rockchip Android 14.0, le placer sur le Rockchip Android 13.0 appareil et effectuer une mise à jour normale OTA. Lisez d'abord le chapitre 4 des précautions.

1. Sélectionnez la cible de déjeuner pour la migration de 13,0 à 14,0, comme `lunch rk3588_t-userdebug` ou `lunch rk3568_t-userdebug`. Le répertoire du projet peut normalement être copié directement depuis le SDK Android 13.

2. Construisez uboot et le noyau normalement, lancez le déjeuner, puis utilisez cette commande de build source:

```text
make clean && make –j32 && make dist -j32 && ./mkimage_ab.sh ota
```

3. Nommez le paquet à partir de l'étape 2 update.zip.
4. Placez-le sur l'appareil Android 13 et mettre à jour.

Note (1): Si le Android 13 actuel est venu d'Android 12 via `Rockchip_Developer_Guide_AB_System_OTA_from_Android12_to_Android13_CN`, suivez `Rockchip_Developer_Guide_AB_System_OTA_from_Android12_to_Android14_CN` pour la prochaine migration. Dans l'Android 14 SDK sélectionner la cible originale Android 12 déjeuner, comme `lunch rk3568_s-userdebug` ou `lunch rk3588_s-userdebug`, et construire normalement. La source dit alors de mettre `upddate.zip` sur un appareil - -Android 14.0. Ce nom de fichier est en conflit avec update.zip, et la version de l'appareil est en conflit avec la version pré-mise à jour Android 13. Préserver et vérifier ces écarts avant utilisation.

Remarque (2): Si Android 13 est venu d'Android 11 via `Rockchip_Developer_Guide_AB_System_OTA_from_Android11_to_Android13_CN`, suivez `Rockchip_Developer_Guide_AB_System_OTA_from_Android11_to_Android14_CN`. Sélectionnez la cible originale de déjeuner Android 11 dans le SDK Android 14, comme `lunch rk3568_r-userdebug`, et construire normalement. La source nomme à nouveau `upddate.zip` et un appareil - -Android 14.0 ; les mêmes écarts nécessitent une vérification.

## 4. Précautions {#4-precautions}

1. Pour la validation et le débogage, utilisez userdebug construit sur chaque plate-forme Android, comme Android 13.0 et 14.0, et définissez `BOARD_SELINUX_ENFORCING := false`. Cette configuration de test source n'est pas une recommandation de sécurité de production.

2. Avant d'OTA, assurez-vous que la table de partition dans `parameter.txt` est identique. Pour la migration de 13.0 à 14.0, le firmware 14.0 construit doit utiliser le même `parameter.txt` que 13.0.

3. Avant OTA, le système de fichiers de données et le mode de chiffrement dans fstab, comme `fstab.rk30board`, doivent correspondre. Pour la migration de 13.0 à 14.0, le firmware 14.0 construit doit conserver le système de fichiers de données 13.0 et le mode de chiffrement.

4. Vérifiez que le firmware fonctionne lui-même avant OTA. Pour la migration de 13.0 à 14.0, clignotez le firmware 14.0 construit en utilisant un outil tel que RKDevTool et confirmez le démarrage normal et le fonctionnement correct de toutes les fonctions.

## Notes d'édition et notes de source {#editorial-and-source-notes}

Pas de PDF en anglais; l'anglais, le russe et l'allemand traduisent le texte chinois complet. Il n'existe pas de chiffres techniques; la portée du tableau des produits est conservée ci-dessus. La couverture non technique, l'auditoire et les révisions sont omis. Source `–j32` utilise U+2013 et est conservé, pas réécrit silencieusement; vérifier avant de courir. L'écart entre `upddate.zip` et `update.zip` est explicite. Les liens et les codes de téléchargement proviennent de la source et n'ont pas été validés.

La table de produits indique le noyau 6.10; il n'est pas supposé que cela signifie 6.1. Le chapitre 3 appelle l'appareil cible historique-upgrade Android 14 malgré son Android 13 actuel ; toutes les langues exposent ce conflit. Préserver l'ancien périphérique A/B par rapport au mode virtuel A/B. La restriction de fin de page-4 contre les correctifs sur les nouveaux appareils et les conditions de validation finales de la page-5 sont conservées.

[Rockchip](https://www.rock-chips.com/) · [ArmSoM](https://docs.armsom.org/) · [AOSP OTA](https://source.android.com/docs/core/ota/tools) · [AOSP A/B](https://source.android.com/docs/core/ota/ab)

{% endraw %}
