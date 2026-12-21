---
title: Guide de mise à niveau du système Android A/B Rockchip
description: Guide de mise à niveau du système Android A/B Rockchip — V1.2.0
excerpt: Guide de mise à niveau du système Android A/B Rockchip
translation_key: 246-rockchip-android-ab-system-upgrading
slug: 246-rockchip-android-ab-system-upgrading
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
- OTA
- AB
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide de mise à niveau du système Android A/B Rockchip

Remplissez le corps technique de six chapitres (pages 4-12) de la source chinoise RK-SM-YF-208 V1.2.0 de 12 pages datée . Android >=12 applicabilité, Android 12/13/>=14 configurations et virtual-A/B conseils reflètent le SDK historique, pas la compatibilité actuelle. Il n'existe qu'une source chinoise, sans chiffres originaux anglais. Toutes les éditions conservent les mêmes huit chiffres originaux indépendants; leur texte n'est pas censé être traduit. Le code technique et le contenu lisible de la configuration/log de capture d'écran sont modifiables. Le contenu juridique/de contact, le public, la révision et le duplicata sont omis. Aucun test de construction, de mise à jour, de flashing ou de matériel n'a été exécuté.

Problèmes de source: Android 12/13 exemples encore référence rk3399_Android11; section 6.1 sorts installcelan et génère update_loader.zip, tandis que 6.2 pousse update.zip sans expliquer la sélection/renaming. Ces différences sont maintenues. Certains font des tirets d'option dans le chapitre 3 sont des tirets typographiques; vérifiez les options ASCII avant utilisation. Les extraits de patch conservent des enveloppes PDF et ne sont pas validés. La capture d'écran fstab diffère de la prose (backup/system_ext apparaissent; pas tous les nœuds de prose sont affichés). Les paramètres lisibles, les adresses et les progrès de l'état sont transcrits; les chemins clippés et les hachages peu clairs restent dans les chiffres originaux sans conjectures. Page 9 nom de fichier/taille peut être vérifié par rapport aux lignes ultérieures dans cette même image; les hashes d'en-têtes ne sont pas lisibles de façon fiable, de sorte que la transcription n'est pas une session de mise à jour exécutable complète. Flashing/OTA/bootloader mises à jour peuvent perdre des données ou empêcher le démarrage: utiliser des dispositifs de test autorisés, sauvegarder, vérifier partition / le logiciel de correspondance et préparer la récupération. L'avertissement source contre les mises à jour courantes du miniloader est conservé.

<!-- source:cn p2 unit:scope -->

| Nom de la puce | Version du noyau |
| --- | --- |
| <code>RK3326/RK3399/RK356x/RK3588</code> | <code>4.19, 5.10</code> |

<!-- source:cn p4 unit:0 -->

## 1. Aperçu général {#1-overview}

<!-- source:cn p4 unit:1 -->

Ce document décrit le système Rockchip A/B pour Rockchip Android >= 12. Chaque partition à la hausse sauf super a une copie a et b, augmentant considérablement les exigences de stockage par rapport aux mises à jour de récupération traditionnelles. Son avantage est une mise à jour transparente: pendant que Android fonctionne, la mise à jour peut se dérouler selon les politiques et les protocoles d'interaction client/serveur définis par le client.

<!-- source:cn p4 unit:2 -->

## 2. Configuration du système {#2-system-configuration}

<!-- source:cn p4 unit:3 -->

Le support A/B est désactivé par défaut sur la plateforme Rockchip Android. Pour l'utiliser, considérez Android, U-Boot et la configuration DTS du noyau comme décrit ci-dessous.

<!-- source:cn p4 unit:4 -->

### 2.1 Configuration du système Android {#21-android-system-configuration}

<!-- source:cn p4 unit:5 -->

#### 2.1.1 Configuration Android 12 {#211-android-12-configuration}

<!-- source:cn p4 unit:6 -->

La configuration Android 12 comprend:

<!-- source:cn p4 unit:7-0 -->

1. Activer les mises à jour A/B dans le périphérique\rockchip\rkxxx\BoardConfig.mk. Définissez BOARD_USES_AB_IMAGE à true; la valeur par défaut est false. Exemple pour rk3326:

<!-- source:cn p4 unit:7-1 -->

```text
vim device/rockchip/rk3326_s/BoardConfig.mk
#AB image definition
-BOARD_USES_AB_IMAGE := false
+BOARD_USES_AB_IMAGE := true
```

<!-- source:cn p4 unit:7-2 -->

Note : Pour activer le A/B virtuel (non recommandé), définissez à la fois BOARD_USES_AB_IMAGE et BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE à true :

<!-- source:cn p4 unit:7-3 -->

```text
-BOARD_USES_AB_IMAGE := false
-BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
```

<!-- source:cn p4 unit:8 -->

2. Vérifiez la récupération.fstab_AB dans le répertoire de périphérique\rockchip\rkxxx correspondant. Si présent, sautez cette étape; sinon: (1) Ajouter un Fstab de récupération A/B nommé récupération.fstab_AB. Par rapport à fstab.rk30board, ajouter slotselect aux partitions A/B (system/vendor/odm/product), ajouter les nœuds de partition exernal_sd, frp, paramètre, baseparameter et ressource, et modifier les options de montage des données. Fichier de référence: device\rockchip\rk3399\rk3399_Android12\recovery.fstab_AB:

<!-- source:cn p5 unit:9 -->

![Figure source chinoise et transcription modifiable: p5](/docs/rockchip-android-ab-system-upgrading/assets/cn-p005-figure-01.webp)

```text
# Android fstab file.
#<src> <mnt_point> <type> <mnt_flags and options> <fs_mgr_flags>
# The filesystem that contains the filesystem checker binary (typically /system) cannot
# specify MF_CHECK, and must come before any filesystems that do specify MF_CHECK
system /system ext4 ro,barrier=1 wait,slotselect,logical,first_stage_mount
vendor /vendor ext4 ro,barrier=1 wait,slotselect,logical,first_stage_mount
odm /odm ext4 ro,barrier=1 wait,slotselect,logical,first_stage_mount
product /product ext4 ro,barrier=1 wait,slotselect,logical,first_stage_mount
system_ext /system_ext ext4 ro,barrier=1 wait,slotselect,logical,first_stage_mount
/dev/block/by-name/metadata /metadata ext4 nodev,noatime,nosuid,discard,sync wait,formattable,first_stage_mount
/dev/block/by-name/misc /misc emmc defaults defaults
/dev/block/by-name/cache /cache ext4 noatime,nodiratime,nosuid,nodev,noauto_da_alloc,discard wait,check
/dev/block/mmcblk0p1 /mnt/external_sd vfat /dev/block/mmcblk0 defaults
/dev/block/by-name/frp /frp emmc defaults defaults
/dev/block/by-name/baseparameter /baseparameter emmc defaults defaults
/dev/block/by-name/backup /backup emmc defaults defaults
/dev/block/zram0 none swap defaults zramsize=50%
/dev/block/by-name/userdata /data f2fs defaults defaults
```

<!-- source:cn p5 unit:10 -->

(2) Importer les paramètres A/B dans BoardConfig sous device\rockchip\rkxxx, y compris TARGET_RECOVERY_FSTAB pointant vers la récupération nouvellement créée.fstab_AB.

<!-- source:cn p5 unit:11 -->

```text
device\rockchip\rk3399\rk3399_Android12\BoardConfig.mk：
diff --git a/ rk3399/rk3399_Android12/BoardConfig.mk b/
rk3399/rk3399_Android12/BoardConfig.mk
index 1e78940..159a3b6 100755
--- a/ rk3399/rk3399_Android12/BoardConfig.mk
+++ b/ rk3399/rk3399_Android12/BoardConfig.mk
+# AB image definition
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
+
+ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
+    include device/rockchip/common/BoardConfig_AB.mk
+    TARGET_RECOVERY_FSTAB := device/rockchip/
rk3399/rk3399_Android11/recovery.fstab_AB
+endif
```

<!-- source:cn p5 unit:12 -->

#### 2.1.2 Configuration Android 13 {#212-android-13-configuration}

<!-- source:cn p5 unit:13 -->

La configuration Android 13 comprend:

<!-- source:cn p5 unit:14-0 -->

1. Activer les mises à jour A/B dans le périphérique\rockchip\rkxxx\BoardConfig.mk. Définissez BOARD_USES_AB_IMAGE à true; la valeur par défaut est false. Exemple pour rk3326:

<!-- source:cn p5 unit:14-1 -->

```text
vim device/rockchip/rk3326_s/BoardConfig.mk
#AB image definition
-BOARD_USES_AB_IMAGE := false
+BOARD_USES_AB_IMAGE := true
```

<!-- source:cn p5 unit:14-2 -->

Notes : (1) Pour activer virtuel A/B (non recommandé car il affecte les performances de mise à jour), définissez BOARD_USES_AB_IMAGE et BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE à true :

<!-- source:cn p5 unit:14-3 -->

```text
-BOARD_USES_AB_IMAGE := false
-BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
```

<!-- source:cn p5 unit:14-4 -->

(2) Compressed virtuel A/B est pris en charge à partir d'Android 13. Pour l'activer (non recommandé car il affecte les performances de mise à jour), définissez BOARD_USES_AB_IMAGE, BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE et BOARD_ROCKCHIP_VIRTUAL_AB_COMPRESSION à true:

<!-- source:cn p6 unit:15-0 -->

```text
-BOARD_USES_AB_IMAGE := false
-BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_COMPRESSION := true
```

<!-- source:cn p6 unit:16 -->

2. Vérifiez la récupération.fstab_AB dans le répertoire de périphérique\rockchip\rkxxx correspondant. Si présent, sautez cette étape; sinon: (1) Ajouter un Fstab de récupération A/B nommé récupération.fstab_AB. Par rapport à fstab.rk30board, ajouter slotselect aux partitions A/B (system/vendor/odm/product), ajouter les nœuds de partition exernal_sd, frp, paramètre, baseparameter et ressource, et modifier les options de montage des données. Fichier de référence: device\rockchip\rk3399\rk3399_Android12\recovery.fstab_AB:

<!-- source:cn p6 unit:17 -->

![Figure source chinoise et transcription modifiable: p6](/docs/rockchip-android-ab-system-upgrading/assets/cn-p006-figure-01.webp)

```text
# Android fstab file.
#<src> <mnt_point> <type> <mnt_flags and options> <fs_mgr_flags>
# The filesystem that contains the filesystem checker binary (typically /system) cannot
# specify MF_CHECK, and must come before any filesystems that do specify MF_CHECK
system /system ext4 ro,barrier=1 wait,slotselect,logical,first_stage_mount
vendor /vendor ext4 ro,barrier=1 wait,slotselect,logical,first_stage_mount
odm /odm ext4 ro,barrier=1 wait,slotselect,logical,first_stage_mount
product /product ext4 ro,barrier=1 wait,slotselect,logical,first_stage_mount
system_ext /system_ext ext4 ro,barrier=1 wait,slotselect,logical,first_stage_mount
/dev/block/by-name/metadata /metadata ext4 nodev,noatime,nosuid,discard,sync wait,formattable,first_stage_mount
/dev/block/by-name/misc /misc emmc defaults defaults
/dev/block/by-name/cache /cache ext4 noatime,nodiratime,nosuid,nodev,noauto_da_alloc,discard wait,check
/dev/block/mmcblk0p1 /mnt/external_sd vfat /dev/block/mmcblk0 defaults
/dev/block/by-name/frp /frp emmc defaults defaults
/dev/block/by-name/baseparameter /baseparameter emmc defaults defaults
/dev/block/by-name/backup /backup emmc defaults defaults
/dev/block/zram0 none swap defaults zramsize=50%
/dev/block/by-name/userdata /data f2fs defaults defaults
```

<!-- source:cn p6 unit:18 -->

(2) Importer les paramètres A/B dans BoardConfig sous device\rockchip\rkxxx, y compris TARGET_RECOVERY_FSTAB pointant vers la récupération nouvellement créée.fstab_AB.

<!-- source:cn p6 unit:19 -->

```text
device\rockchip\rk3399\rk3399_Android12\BoardConfig.mk：
diff --git a/ rk3399/rk3399_Android12/BoardConfig.mk b/
rk3399/rk3399_Android12/BoardConfig.mk
index 1e78940..159a3b6 100755
--- a/ rk3399/rk3399_Android12/BoardConfig.mk
+++ b/ rk3399/rk3399_Android12/BoardConfig.mk
+# AB image definition
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
+
+ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
+    include device/rockchip/common/BoardConfig_AB.mk
+    TARGET_RECOVERY_FSTAB := device/rockchip/
rk3399/rk3399_Android11/recovery.fstab_AB
+endif
```

<!-- source:cn p6 unit:20 -->

#### 2.1.3 Configuration Android >= 14 {#213-android--14-configuration}

<!-- source:cn p6 unit:21 -->

La configuration d'Android 14 comprend:

<!-- source:cn p6 unit:22 -->

1. Activer le réglage de mise à jour A/B correspondant sous device\rockchip\. Définir BOARD_USES_AB_IMAGE à true; false par défaut. Exemple :

<!-- source:cn p7 unit:23 -->

```text
diff --git a/rk3588_u/BoardConfig.mk b/rk3588_u/BoardConfig.mk
index e30391c..c7a86ce 100644
--- a/rk3588_u/BoardConfig.mk
+++ b/rk3588_u/BoardConfig.mk
@@ -14,7 +14,10 @@
+
+BOARD_USES_AB_IMAGE := true
```

<!-- source:cn p7 unit:24-0 -->

Notes : (1) Pour activer virtuel A/B (non recommandé car il affecte les performances de mise à jour), définissez BOARD_USES_AB_IMAGE et BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE à true :

<!-- source:cn p7 unit:24-1 -->

```text
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
```

<!-- source:cn p7 unit:24-2 -->

(2) Pour activer les A/B virtuels compressés pour les constructions GKI (non recommandées parce qu'elles affectent les performances de mise à jour), définissez BOARD_USES_AB_IMAGE, BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE et BOARD_ROCKCHIP_VIRTUAL_AB_COMPRESSION à true:

<!-- source:cn p7 unit:24-3 -->

```text
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_COMPRESSION := true
```

<!-- source:cn p7 unit:25 -->

### 2.2 Configuration du DTS de noyau {#22-kernel-dts-configuration}

<!-- source:cn p7 unit:26 -->

Pour Android >= 12, aucune configuration du noyau n'est requise.

<!-- source:cn p7 unit:27 -->

### 2.3 Configuration de la bouteille en U {#23-u-boot-configuration}

<!-- source:cn p7 unit:28 -->

Ajouter CONFIG_ANDROID_AB=y au fichier de configuration U-Boot spécifique à la puce. La capture d'écran ci-dessous montre un exemple.

<!-- source:cn p7 unit:29 -->

![Chiffre source chinoise et transcription modifiable: p7](/docs/rockchip-android-ab-system-upgrading/assets/cn-p007-figure-01.webp)

```text
diff --git a/configs/rk3326_defconfig b/configs/rk3326_defconfig
old mode 100644
new mode 100755
index 0465f23..d4648c
--- a/configs/rk3326_defconfig
+++ b/configs/rk3326_defconfig
@@ -114,3 +114,4 @@ CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
 CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
 CONFIG_TEST_ROCKCHIP=y
+CONFIG_ANDROID_AB=y
```

<!-- source:cn p7 unit:30 -->

### 2.4 Ajouter des partitions dans l'outil de développement clignotant {#24-add-partitions-in-the-development-flashing-tool}

<!-- source:cn p7 unit:31 -->

Ajouter des entrées de téléchargement de partition B et flasher le même firmware à chaque paire A/B. Pour Android >= 12, suivant la section 3 crée automatiquement config.cfg sous rockdev/xxxx/. Remplacer le fichier du même nom dans RKDevTool, puis rouvrir RKDevTool; aucune configuration manuelle n'est nécessaire. Exemple de capture d'écran suit.

<!-- source:cn p8 unit:32 -->

![Chiffre source chinoise et transcription modifiable: p8](/docs/rockchip-android-ab-system-upgrading/assets/cn-p008-figure-01.webp)

```text
RKDevTool v2.63
Loader Ver:1.18
# Address Name
1 0x00000000 Loader
2 0x00000000 Parameter
3 0x00004000 Uboot_a
4 0x00006000 Uboot_b
5 0x00008000 trust_a
6 0x0000A000 trust_b
7 0x0000C000 Misc
8 0x00028000 Dtbo_a
9 0x0002A000 Dtbo_b
10 0x0002C000 vbmeta_a
11 0x0002C800 vbmeta_b
12 0x0002D000 Boot_a
13 0x0004D000 Boot_b
```

<!-- source:cn p8 unit:33 -->

Remarque : Les puces telles que rk3566/rk3568/rk3588 n'ont pas de partition de confiance, donc trust_a et trust_b ne sont pas nécessaires.

<!-- source:cn p8 unit:34 -->

## 3. Construisez le système A/B et le paquet OTA {#3-build-the-ab-system-and-ota-package}

<!-- source:cn p8 unit:35 -->

Construisez le firmware A/B dans l'ordre suivant. Méthode 1:

<!-- source:cn p8 unit:36 -->

```text
source build/envsetup.sh
lunch XXX
make installclean –j16  OR make clean -j16
make –j16
make dist –j16
mkimage_ab.sh  ota
```

<!-- source:cn p8 unit:37 -->

Méthode 2:

<!-- source:cn p8 unit:38 -->

```text
source build/envsetup.sh
lunch XXX
./build.sh -ABUCKuop
```

<!-- source:cn p8 unit:39 -->

Remarques :

<!-- source:cn p8 unit:40 -->

1. Après avoir activé A/B, exécuter nettoyer avant la première construction.

<!-- source:cn p8 unit:41 -->

2. Les paquets Delta sont construits de la même manière que les paquets non A/B. Pour les détails complets et delta, voir Rockchip_Developer_Guide_Android_Recovery_CN. Pour la vérification A/B OTA, voir la section 4, -Vérification (client et serveur) -

<!-- source:cn p9 unit:42 -->

## 4. Vérification (client et serveur) {#4-verification-client-and-server}

<!-- source:cn p9 unit:43 -->

Une mise à jour transparente peut télécharger et appliquer le paquet simultanément, nécessitant un serveur HTTP et un client de mise à jour. Utilisez update_device.py ci-dessous pour la vérification. Les clients doivent construire eux-mêmes des clients et des serveurs de production ; update_engine_client d'Android est une référence pour le client. L'exemple update_device.py démontre son utilisation en invoquant finalement update_engine_client sur adb. Méthode de vérification : update_device.py fait de l'hôte un serveur HTTP via adb et invoque update_engine_client pour une mise à jour sans faille. Exécutez la commande suivante sur l'hôte, avec les environnements adb et Python de travail :

<!-- source:cn p9 unit:44 -->

```text
system/update_engine/scripts/update_device.py {升级包名字}
```

<!-- source:cn p9 unit:45 -->

Exemple :

<!-- source:cn p9 unit:46 -->

![Figure source chinoise et transcription modifiable: p9](/docs/rockchip-android-ab-system-upgrading/assets/cn-p009-figure-01.webp)

```text
sudo system/update_engine/scripts/update_device.py ~/rk3326_evb-ota-eng.jdy.zip
INFO:root:Running: adb reverse tcp:1234 tcp:37213
INFO:root:Running: adb shell su 0 update_engine_client --update --follow --payload=http://127.0.0.1:1234/payload --offset=5501 --size=451914571
FILE_SIZE=451914571
METADATA_SIZE=59119
USER_AGENT=Dalvik (something, something)
NETWORK_ID=0
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_IDLE (0), 0)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_UPDATE_AVAILABLE (2), 0)
127.0.0.1 - - [17/Jul/2018 17:24:40] "GET /payload HTTP/1.1" 206 -
INFO:root:Serving request for /payload from /home/jdy/rk3326_evb-ota-eng.jdy.zip [5501, 451920072) length: 451914571
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 4.84229e-05)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.0100547)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.0200611)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.0300673)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.0400735)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.0500798)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.0600861)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.0700924)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.0800987)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.0901049)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.100111)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.110118)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.120124)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.13013)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.140137)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.150143)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.160149)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.170155)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.180161)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.190168)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.200174)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.21018)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.220187)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.230193)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.240199)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.250205)
```

<!-- source:cn p10 unit:47 -->

![Chiffre source chinoise et transcription modifiable: p10](/docs/rockchip-android-ab-system-upgrading/assets/cn-p010-figure-01.webp)

```text
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.230193)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.240199)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.250205)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.260212)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.270218)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.280224)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.290231)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.300237)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.310243)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.320249)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.330256)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.340262)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.350268)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.360275)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.370281)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.380287)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.390293)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.4003)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.410306)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.420312)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.430318)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.440325)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.450331)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.460337)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.470344)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.48035)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.490356)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.500362)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.510369)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.520375)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.530381)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.540388)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.550394)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.5604)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.570406)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.580413)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.590419)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.600425)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.610432)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.620438)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.630444)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.64045)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.650457)
```

<!-- source:cn p10 unit:48 -->

![Chiffre source chinoise et transcription modifiable: p10](/docs/rockchip-android-ab-system-upgrading/assets/cn-p010-figure-02.webp)

```text
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.780538)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.790545)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.800551)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.810557)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.820563)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.83057)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.840576)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.850582)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.860589)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.870595)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.880601)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.890607)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.900614)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.91062)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.920626)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.930633)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.940639)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.950645)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.960651)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.970658)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.980664)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_DOWNLOADING (3), 0.99067)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.01)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.03)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.04)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.05)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.08)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.1)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.12)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.13)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.14)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.16)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.17)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.19)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.21)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.22)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.23)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.25)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.26)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.27)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.29)
```

<!-- source:cn p11 unit:49 -->

![Figure source chinoise et transcription modifiable: p11](/docs/rockchip-android-ab-system-upgrading/assets/cn-p011-figure-01.webp)

```text
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.53)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.55)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.56)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.58)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.6)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.61)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.62)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.64)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.65)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.66)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.68)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.7)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.71)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.73)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.74)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.75)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.77)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.78)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.79)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.81)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.83)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.84)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.86)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.87)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.88)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.9)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.91)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.92)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.94)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.95)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.96)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.97)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 0.99)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 1)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 1)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_FINALIZING (5), 1)
[INFO:update_engine_client_android.cc(90)] onStatusUpdate(UPDATE_STATUS_UPDATED_NEED_REBOOT (6), 0)
[INFO:update_engine_client_android.cc(98)] onPayloadApplicationComplete(ErrorCode::kSuccess (0))
INFO:root:Running: adb reverse --remove tcp:1234
INFO:root:Server Terminated
jdy@jdy-Latitude-E6440:/media/jdy/LDSecond/rk3326/rk3326_8.X$
```

<!-- source:cn p11 unit:50 -->

Les captures d'écran ci-dessus montrent le processus de mise à jour complet de la source. Impressions réussies UPDATE_STATUS_UPDATED_NEED_REBOOT. Redémarrer manuellement l'appareil à ce point pour passer au système récemment mis à jour.

<!-- source:cn p11 unit:51 -->

## 5. Notes importantes {#5-important-notes}

<!-- source:cn p11 unit:52-0 -->

1. Lorsque vous empaquetez update.img, modifiez le fichier paquet pour ajouter les partitions correspondantes. Par exemple, la confiance et l'uboot sont configurés ci-dessous ; d'autres partitions suivent le même modèle.

<!-- source:cn p11 unit:52-1 -->

```text
trust_a Image/trust.img
trust_b Image/trust.img
uboot_a Image/uboot.img
uboot_b Image/uboot.img
```

<!-- source:cn p11 unit:52-2 -->

Remarque : Les puces telles que rk3566/rk3568/rk3588 n'ont pas de partition de confiance, donc trust_a et trust_b ne sont pas nécessaires.

<!-- source:cn p11 unit:53 -->

## 6. Minichargeur A/B OTA {#6-ab-miniloader-ota}

<!-- source:cn p11 unit:54 -->

Miniloader est le premier chargeur de démarrage de Rockchip. Normalement, il n'est pas nécessaire ni recommandé pour la mise à jour en direct. Dans des cas exceptionnels, la méthode suivante met à jour le minichargeur sur les systèmes Rockchip A/B. Son paquet OTA est indépendant des paquets de mise à jour A/B normaux et n'est pas lié à eux. Pour mettre à jour le miniloader, générer son paquet spécifique en utilisant la section 6.1 et mettre en œuvre le client comme dans la section 6.2. Ces commandes entrent la récupération pour mettre à jour le miniloader du système A/B et redémarrer automatiquement après.

<!-- source:cn p12 unit:55 -->

### 6.1 Construisez le paquet de mise à jour rkloader {#61-build-the-rkloader-update-package}

<!-- source:cn p12 unit:56 -->

Pour Android >= 12, après avoir construit un micrologiciel en mode OTA (commande source: make installcelan && make -j16 && make dist -j16 && ./mkimage_ab.sh ota), le rockdev/update_loader.zip généré automatiquement est le paquet rk chargeur OTA.

<!-- source:cn p12 unit:57 -->

### 6.2 Commandes de mise à jour des références {#62-reference-update-commands}

<!-- source:cn p12 unit:58 -->

Le client de mise à jour APK peut implémenter la séquence de commande suivante :

<!-- source:cn p12 unit:59 -->

```text
adb root
adb push update.zip /cache/
adb shell "echo \"--fw_rkloader=/cache/update.zip\" > /cache/recovery/command"
adb reboot recovery
```

{% endraw %}
