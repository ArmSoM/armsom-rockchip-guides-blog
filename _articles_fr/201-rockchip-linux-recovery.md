---
title: Rockchip Linux Récupération de la mise à niveau Guide du développeur
description: Rockchip Linux Recovery Upgrade Developer Guide — V1.2.1
excerpt: Rockchip Linux Récupération de la mise à niveau Guide du développeur
translation_key: 201-rockchip-linux-recovery
slug: 201-rockchip-linux-recovery
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: system
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- Récupération
- OTA
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux Récupération de la mise à niveau Guide du développeur

Basé sur le chinois et l'anglais RK-KF-YF-353 V1.2.1 (2021-07-30), le chinois étant la référence technique. La source cible RK3308, RK3226, RK3399, RK3288, RK3326, PX30 et les plateformes Linux 4.4 associées. Cette référence ArmSoM nécessite de vérifier la configuration, SoC, SDK/BSP, la disposition et le stockage de la partition. Aucune commande de périphérique ou validation matérielle n'a été effectuée. Réinitialiser l'usine et effacer les données wipe_all/wipe_data; la création de SD et le programmation du firmware peuvent écraser les médias. Reculez et vérifiez les cibles d'abord. La demande d'indemnisation - , sans perte , ne signifie pas que chaque procédure préserve les données.

## 1. Amélioration de l'OTA {#1-ota-upgrading}

### 1.1 Aperçu {#11-overview}

OTA (Over-the-Air) est une technologie de téléchargement d'espace. La mise à niveau OTA est la méthode standard de mise à niveau logicielle fournie par le système Android. Il est puissant et peut mettre à niveau le système sans perte, principalement par le biais de réseau comme WIFI, 3G/4G pour télécharger le paquet OTA et la mise à jour automatique, également prise en charge pour télécharger le paquet OTA sur carte SD ou clé USB pour mettre à niveau. Le paquet OTA est très petit, généralement de plusieurs MB à une douzaine de MB. Ce document introduit principalement le programme local de mise à niveau du processus d'exécution de récupération et des détails techniques lors de l'utilisation de la technologie OTA pour mettre à niveau, pour aider les clients à comprendre le processus de mise à niveau et les avis pendant le développement.

### 1.2 Construction {#12-build}

rootfs système principal La mise à jour doit être activée dans rootfs , définir BR2_PACKAGE_UPDATE=y dans le fichier configs.

```text
source envsetup.sh
#choose a combo number to build rootfs according to platform chip
make menuconfig
```

Les configurations détaillées sont les suivantes:

```text
Target packages  --->
[*] Rockchip BSP packages  --->
[*]   Rockchip OTA update for linux
```

Récupération Les configurations de récupération de différentes plateformes sont indépendantes : in: buildroot/configs/rockchip/recovery.config Exécutez simplement la commande suivante dans le répertoire système root :

```text
./build.sh recovery
```

Il générera le fichier suivant lorsque l'exécution est réussie : buildroot/output/rockchip_rkxxxx_recovery/images/recovery.img rkxxxx est le nom de puce détaillé. Exécuter la commande suivante :

```text
./mkfirmware.sh
```

Copiera le firmware généré dans le répertoire de rockdev/. Le chemin du code source principal lié à la récupération est le suivant: externe/recovery/ : générer des fichiers binaires de récupération, c'est le programme clé du mode de récupération. externe/rkupdate/ : générer des fichiers binaires rkupdate, analyser la date de chaque partition dans le firmware update.img et exécuter le programme clé de mise à niveau pour chaque partition. Si les fichiers sources dans deux répertoires sont modifiés, veuillez consulter la méthode de construction suivante:

1. Source envsetup.sh

2. Sélectionnez la configuration de récupération d'une plate-forme

3. faire récupération-dirclean &amp;&amp; récupération

4. rkupdate-dirclean &amp;&amp; make rkupdate

5. Récupération ./build.sh

6. ./mkfirmware.sh

7. Flash recovery.img

### 1.3 Processus de modernisation {#13-upgrading-process}

#### 1.3.1 Préparation du firmware pour la mise à niveau {#131-firmware-preparation-for-upgrade}

Modifier tools/linux/Linux_Pack_Firmware/rockdev/package-file en fonction de la configuration de partition à mettre à jour, Exécutez la commande suivante dans le répertoire racine :

```text
./build.sh updateimg
```

Une fois que l'image de partition spécifiée par le fichier de paquets sera réussie, elle sera emballée pour générer le firmware update.img et placée dans le répertoire rockdev/, enfin mis à jour en utilisant ce update.img. Si l'erreur --Error!imageHead.uiTag !=0x57464B52-- se produit lors de la mise à jour, cela signifie qu'il y a des erreurs avec le paquet firmware. Veuillez suivre les étapes ci-dessus pour régénérer update.img et réessayer.

![Registre des erreurs de mise à jour-emballage](/docs/rockchip-linux-recovery/assets/en-p006-figure-01.webp)

#### 1.3.2 Amélioration {#132-upgrading}

Placez le firmware de mise à niveau update.img dans le répertoire racine de la carte SD ou du disque U ou dans le répertoire /userdata du périphérique. Exécuter le programme: update ota /xxx/update.img dans le système normal, l'appareil entrera en mode de récupération et commencera à mettre à jour Les chemins utilisables sont comme ci-dessous: U chemin de montage de disque: /udisk chemin de montage de carte SD: /mnt/sdcard/ ou /sdcard chemin de montage Flash: /userdata/` Après avoir mis à niveau avec succès, l'appareil redémarrera vers le système normal. Le diagramme de flux de mise à niveau est le suivant:

![Flux de mise à niveau en OTA](/docs/rockchip-linux-recovery/assets/en-p007-figure-01.webp)

### 1.4 Restaurer le mode usine {#14-restore-the-factory-mode}

Les fichiers de configuration lisibles et enregistrables sont enregistrés dans la partition des données utilisateur. Il existe des paramètres de configuration par défaut avec le firmware d'usine et les utilisateurs peuvent générer ou modifier les fichiers de configuration après avoir utilisé pendant une période de temps. Parfois, les utilisateurs veulent effacer ces données, puis ils doivent restaurer la configuration de l'usine. Exécuter directement la mise à jour sans ajouter de paramètre ou ajouter de paramètres d'usine/reset va entrer la récupération pour restaurer le mode d'usine.

### 1.5 Avis {#15-notices}

Lors de l'emballage update.img, il faut faire attention à cela, la mise à niveau complète de la partition n'est pas nécessaire pour la mise à niveau du firmware, vous pouvez modifier le fichier de paquet pour supprimer la partition qui n'est pas nécessaire à la mise à niveau, et de cette façon vous allez réduire la taille du paquet de mise à jour (update.img). Si recovery.img est emballé dans un fichier de paquets, il ne sera pas mis à niveau en mode récupération, afin d'éviter que d'autres partitions ne puissent normalement être mises à niveau en raison de l'arrêt de l'alimentation pendant la mise à jour de recovery.img, cette mise à niveau de partition est effectuée dans un système normal, c'est-à-dire qu'elle vérifiera si le recovery.img est emballé dans le paquet update.img avant d'exécuter la commande update, si oui, elle mettra à niveau la partition de récupération et entrera en mode récupération pour mettre à niveau d'autres images de partition. Ne recommandez pas de packer la partition misc dans update.img. Même s'il est emballé, il sera également vérifié et ignoré lors du chargement du programme de mise à niveau. Même si la partition misc est mise à niveau, après avoir été mise à niveau avec succès, le programme de récupération effacera encore toutes les commandes et paramètres de la partition misc, de sorte que les résultats attendus ne peuvent pas être atteints. Si vous placez le paquet update.img dans la partition de données utilisateur du flash, vous devez vous assurer que userdata.img n'est pas emballé dans le fichier de paquets. Parce qu'il peut causer des dommages au système de fichiers, et faire que les partitions oem ou userdata ne peuvent pas monter après avoir mis à niveau avec succès. Si vous mettez à jour depuis une carte SD ou un disque U, userdata.img peut être emballé pour mettre à jour la partition des données utilisateur. Il redimensionnera la partition des données utilisateur après mise à niveau.

## 2. Déboguement {#2-debugging}

### 2.1 Vérifier le journal du mode de récupération {#21-check-the-log-of-recovery-mode}

Créer un fichier caché dans le répertoire : buildroot/output/rockchip_rkxxxx_recovery/target :

```text
touch .rkdebug
```

Il va imprimer le journal de mise à jour du mode récupération via le port série:

![Permettre la tenue de registres de récupération](/docs/rockchip-linux-recovery/assets/en-p009-figure-01.webp)

L'autre façon est de vérifier par l'intermédiaire des données utilisateur/recovery/Log fichier. Après avoir mis à niveau avec succès, vérifiez les fichiers journaux dans le répertoire des données utilisateur/récupération sur l'appareil.

```text
cat userdata/recovery/log
```

### 2.2 Avec et sans panneaux {#22-with-and-without-panels}

Si elle a échoué pendant le processus de récupération et invite ci-dessous log:

```text
failed to read font: res=-1, fall back to the compiled-in font
cannot find/open a drm device: No such file or directory
```

Le journal de bord signifie qu'il ne peut pas trouver ou ouvrir un dispositif drm, s'il est un dispositif avec des panneaux, doit connecter un panneau; sinon, doit faire les configurations suivantes. Les appareils sont tous sans panneaux par défaut dans la configuration de récupération du code SDK.

```text
cd Path_to_SDK/buildroot/package/rockchip/recovery

vim recovery.mk
```

Ouvrir le fichier Makefile de buildroot/package/rockchip/recovery comme indiqué ci-dessous:

![Configuration de construction sans tête](/docs/rockchip-linux-recovery/assets/en-p010-figure-01.webp)

Comme indiqué dans la figure ci-dessus, si BR2_PACKAGE_RECOVERY_NO_UI est configuré, la macro RecoveryNoUi est définie comme true. Sinon, les bibliothèques connexes sont liées et affichées.

```text
ifeq ($(BR2_PACKAGE_RECOVERY_NO_UI),y)
TARGET_MAKE_ENV += RecoveryNoUi=true
else
RECOVERY_BUILD_OPTS += -lz -lpng -ldrm
RECOVERY_DEPENDENCIES += libzlib libpng libdrm
endif
```

Par conséquent, pour les appareils sans panneaux, la configuration de BR2_PACKAGE_RECOVERY_NO_UI doit être activée dans la configuration de récupération. Construisez après modification :

1. source envsetup.sh rockchip_xxxx_recovery (xxxx est une plateforme de puce détaillée)

2. make menuconfig , active la configuration Pas d'interface utilisateur pour la récupération .

3. faire récupération-cercleur &amp;&amp; faire récupération

4. Récupération ./build.sh

5. ./mkimage.sh

6. Flash rockdev/recovery.img

#### 2.2.1 Rotation et affichage de l'appareil avec panneaux {#221-rotation-and-display-of-device-with-panels}

Si vous devez faire une rotation pendant le processus de mise à niveau de récupération en fonction de l'orientation du périphérique d'affichage, vous pouvez suivre l'introduction ci-dessous.

1. Mettre à jour le dernier code de récupération.

2. Modifier les paramètres de la fonction d'interface gr_rotate appelée par la fonction gr_init dans minui/graphics.c . Paramètres de rotation: ROTATION_NONE: ne pas tourner par défaut ROTATION_RIGHT: tourner dans le sens des aiguilles d'une montre 90 ° ROTATION_DOWN: tourner dans le sens des aiguilles d'une montre 180 ° ROTATION_LEFT: tourner dans le sens des aiguilles d'une montre 270 °

3. Reconstruisez la récupération, générer le firmware de partition de récupération, et flash. Si vous avez besoin d'ajuster la luminosité de l'affichage de l'interface utilisateur, vous pouvez modifier le dernier paramètre de transparence alpha dans l'interface gr_color. Maximum 255 signifie opaque, minimum 0 signifie entièrement transparent. Remplacer l'image de fond affichée dans l'interface utilisateur en récupération. Vous pouvez remplacer les fichiers image dans le répertoire externe/recovery/res/images par vous-même, en maintenant les noms de fichiers inchangés.

### 2.3 Mise à jour dans le système Debian et Ubuntu {#23-upgrade-in-debian-and-ubuntu-system}

Comme la mise à jour de récupération dans Buildroot, cette solution de mise à niveau de récupération OTA prend également en charge les mises à niveau dans les systèmes Debian ou Ubuntu. Pour la mise à niveau en mode de récupération doit identifier et écrire les données du firmware de différents nœuds de partition de périphérique à travers chaque noeud de partition de l'appareil, le système Buildroot utilise la méthode alias (par nom) dans udev pour rendre les nœuds de partition de périphérique universels et faciles à identifier. Les systèmes Debian ou Ubuntu ne disposent pas d'une telle méthode, ce qui conduit à une situation où la récupération ne fonctionne pas correctement dans la pratique. Par conséquent, vous devez seulement identifier les nœuds de la partition de périphérique dans le système Debian ou Ubuntu comme le système Buildroot, la récupération fonctionnera normalement. Méthode détaillée à modifier: buildroot/output/rockchip_rkxxxx/target/lib/udev/rules.d/61-partition-init.rules , ou buildroot/output/rockchip_rkxxxx_recovery/target/lib/udev/rules.d/61-partition-init.rules Copier sur le chemin correspondant sous Debian ou Ubuntu, comme rootfs/overlay-debug/lib/udev/rules.d/, où rkxxxx est un des chipset Rockchip (RK3308, RK3328, RK3399, RK3326 et ainsi de suite), le but de la modification est de changer chaque noeud de partition comme /dev/mmcblk0p0 , /dev/mmcblk0p1 , /dev/mmcblk0p2 , /dev/mmcblk0p3 ... dans le système Debian ou le système Ubuntu vers /dev/block/by-name/uboot , /dev/block/by-name/misc , /dev/block/by-name/boot , /dev/block/by-name/rootfs ... sur ainsi après le démarrage. Si les nœuds de périphérique suivants apparaissent toujours:

```text
root@linaro-alip :~# ls /dev/block/
179:0 179:3 179:5 179:7 179:96 7:0 7:3 7:6
179:1 179:32 179:6 179:8 1:0 7:1 7:4 7:7
179:2 179:4 179:64 179:9 254:0 7:2 7:5
```

Essayez de placer 61-partition-init.rules dans Debian ou Ubuntu /etc/udev/rules.d/ ou /lib/udev/rules.d/ .

## 3. Mise à jour par disque de démarrage carte SD {#3-upgrade-by-sd-card-boot-disk}

Ce chapitre décrit principalement comment faire le disque de démarrage de carte SD et les problèmes relatifs de mise à niveau afin de répondre à l'exigence de mise à niveau de puce nue utilisant la carte SD pour démarrer. Utilisez l'outil de création de mise à niveau du disque de démarrage de carte SD dans le répertoire de projet outils\windows\SDDiskTool pour créer un disque de démarrage de carte SD

![Création de la carte de mise à niveau SD](/docs/rockchip-linux-recovery/assets/en-p012-figure-01.webp)

Sélectionnez le fichier update.img emballé dans le firmware. Après tout le travail de préparation est fait, cliquez sur commencer à créer, et il sera invité si la création est réussie. Maintenant, il y a deux fichiers dans le répertoire racine de la carte SD, où l'image qui choisit de mettre à jour update.img sera rebaptisée sdupdate.img. Après tout le travail de préparation est fait, insérer la carte SD sur l'appareil et puis allumer à nouveau. Si les informations ci-dessous se trouvent dans Log, cela signifie que l'appareil est démarré avec succès par carte SD.

```text
U-Boot 2017.09-g1bee468 (Oct 11 2018 - 16:53:06 +0800) V1.000
Model: USM-110 a102-1
Board:Advantech usm110_rk3288 Board,HW version:0
DRAM: 2 GiB
Relocation Offset is: 7ff5a000
PMIC: RK808
vdd_arm 1100000 uV
vdd_gpu 1100000 uV
vcc_io 3300000 uV
regulator(LDO_REG2) init 3300000 uV
regulator(LDO_REG3) init 1100000 uV
regulator(LDO_REG4) init 1800000 uV
regulator(LDO_REG5) init 3300000 uV
```

```text
regulator(LDO_REG6) init 1100000 uV
regulator(LDO_REG7) init 1800000 uV
regulator(LDO_REG8) init 1800000 uV
MMC: dwmmc@ff0c0000: 1, dwmmc@ff0f0000: 0
SF: Detected w25q32bv with page size 256 Bytes, erase size 4 KiB, total 4 MiB
*** Warning - bad CRC, using default environment
In: serial
Out: serial
Err: serial
switch to partitions #0, OK
mmc1 is current device
do_rkimg_test found IDB in SDcard
Boot from SDcard
enter Recovery mode!
SF: Detected w25q32bv with page size 256 Bytes, erase size 4 KiB, total 4 MiB
Skipped ethaddr assignment due to invalid,using default!
Net: No ethernet found.
Hit any key to stop autoboot: 0
ANDROID: reboot reason: "recovery"
FDT load addr 0x10f00000 size 263 KiB
Booting kernel at 0x3575c70 with fdt at 42cf470...
```

Si le journal ci-dessous est imprimé par le port série, cela signifie que le processus de valorisation de l'image de puce nue par le démarrage de la carte SD est en cours.

```text
firmware update will from SDCARD.
is_sdcard_update out
sdupdate_package = /mnt/sdcard/sdupdate.img
Command: "/usr/bin/recovery"
sdboot update will update from /mnt/sdcard/sdupdate.img
start with main.
```

## 4. Annexe {#4-appendix}

### 4.1 Introduction à la partition {#41-the-misc-partition-introduction}

Misc est en fait les quatre premières lettres de divers, ce qui signifie sèche, mélange et désordre. Le concept de partition misc vient du système Android. Il est habituellement utilisé pour la mise à jour ou la restauration de la configuration d'usine dans le système Linux. La partition de la mise en page/lecture : la partition de la mise en oeuvre sera écrite/lue dans les cas suivants :

1. Uboot : quand l'appareil est activé, il démarre d'abord uboot, et lit le contenu de la partition misc dans uboot. Ensuite, décider va entrer le système normal ou le mode de récupération selon la commande de la partition misc. Si la commande est "boot-recovery", elle entrera en mode récupération. Si la commande est vide, elle entrera dans le système normal.

2. Récupération: lorsque le périphérique entre en mode récupération, il peut lire le contenu de la partie récupération de la partition misc, puis exécuter différentes actions telles que la mise à jour ou l'effacement des données utilisateur, etc. La structure et le contenu de la partition de misc : La structure de la partition de misc est montrée comme suit :

![Mise en page de la mise en page de la MSG de BootLoader](/docs/rockchip-linux-recovery/assets/en-p014-figure-01.webp)

Il faudra utiliser la partition misc RK3308 comme exemple ci-dessous, utiliser l'outil tel que winhex ou ultraEdit etc. pour ouvrir le fichier misc.img au format binaire, et enregistrer le contenu de la structure BootLoader Msg à partir de 16K (16384 Byte) octet offset de la position de départ du fichier.

![exemple de décalage binaire misc](/docs/rockchip-linux-recovery/assets/en-p014-figure-02.webp)

Pour les commandes supportées dans la récupération, veuillez consulter le contenu des OPTIONS de structure dans external/recovery/recovery.c.

#### 4.1.1 Sélectionner misc.img {#411-select-miscimg}

Le misc.img est un fichier fréquemment utilisé dans le répertoire racine SDK périphérique périphérique périphérique/rockchip/rockimg . Lors de la génération du firmware, choisissez le fichier misc.img à copier en fonction de la configuration.

```text
.
├ ── blank-misc.img     #blank misc partition file
├── pcba_small_misc.img #infrequently used
├── pcba_whole_misc.img #infrequently used
└── wipe_all-misc.img   #format the misc partition file used by the user
partition
```

Ouvrez le fichier BoardConfig.mk d'une puce spécifique pour configurer l'utilisation de misc.img.

```text
cd device/rockchip/rkxxxx
vim BoardConfig.mk
```

![Sélection de misc dans BoardConfig.mk](/docs/rockchip-linux-recovery/assets/en-p015-figure-01.webp)

Comme le montre la figure ci-dessus, wipe_all-misc.img est utilisé comme firmware de la partition misc par défaut. Après avoir clignoté ce micrologiciel misc, la partition utilisateur (/userdata ou /data) et la partition personnalisée (/ oem) seront formatées. Si vous voulez démarrer dans le système normal sans entrer en mode récupération, vous pouvez modifier le fichier spécifique de l'image mise dans BoardConfig.mk comme blank-misc.img. Reconstruction ensuite pour générer un nouveau firmware.

### 4.2 Utilisation de récupération dans différents cas {#42-recovery-usage-in-different-cases}

#### 4.2.1 Première puissance {#421-first-power-up}

L'appareil a été clignoté misc.img et recovery.img va entrer dans le premier processus de mise en marche. Le port série imprimera le journal suivant :

```text
Boot command: boot-recovery
Got arguments from boot message
Command: "recovery" "--wipe_all"
format '/dev/block/by-name/userdata' to ext2 filesystem
executing '/sbin/mke2fs'
executed '/sbin/mke2fs' done
executed '/sbin/mke2fs' return 0
executing '/sbin/e2fsck'
e2fsck 1.43.9 (8-Feb-2018)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
/dev/block/by-name/userdata: 11/2304 files (0.0% non-contiguous), 82/2299 blocks
executed '/sbin/e2fsck' done
executed '/sbin/e2fsck' return 0
executing '/usr/sbin/e2fsck'
e2fsck 1.43.9 (8-Feb-2018)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
```

```text
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
/dev/block/by-name/oem: 18/2448 files (0.0% non-contiguous), 513/16384 blocks
executed '/usr/sbin/e2fsck' done
executed '/usr/sbin/e2fsck' return 1
executing '/usr/sbin/resize2fs'
resize2fs 1.43.9 (8-Feb-2018)
The filesystem is already 16384 (1k) blocks long. Nothing to do!
executed '/usr/sbin/resize2fs' done
executed '/usr/sbin/resize2fs' return 0
```

#### 4.2.2 Restaurer la configuration de l'usine {#422-restore-the-factory-configuration}

Exécutez le programme de mise à jour en ligne de commande, l'appareil entrera en mode de récupération et commencera le formatage, et il entrera automatiquement dans le système normal après le formatage.

```text
update (or update reset)
```

Le port série imprimera le journal suivant:

```text
I:Boot command: boot-recovery
I:Got arguments from boot message
Command: "recovery" "--wipe_data"
format '/dev/block/by-name/userdata' to ext2 filesystem
executing '/sbin/mke2fs'
[ 4.692437] vendor storage:20160801 ret = -1
[ 6.030842] phy phy-ff008000.syscon:usb2-phy@100.0: charger =
USB_SDP_CHARGER
[ 10.891460] random: nonblocking pool is initialized
```

#### 4.2.3 Mise à jour {#423-upgrade}

Exécutez la mise à jour ota /xxx/update.img , le périphérique entrera la récupération et commencera la mise à niveau.

```text
update ota /udisk/update.img
```

Prenez la mise à jour à partir du disque U comme exemple, le port série peut imprimer le journal suivant:

```text
I:Boot command: boot-recovery
I:Got arguments from boot message
Command: "recovery" "--update_package=/udisk/update.img"
。。。。
librkupdate_ui_print = parameter writing....
########### RKA_Gpt_Download #########
librkupdate_###### Download trust ... #######
```

### 4.3 FAQ {#43-faq}

#### 4.3.1 - Impossible de trouver ou d'ouvrir un dispositif de drm {#431-cannot-find-or-open-a-drm-device-}

Pour les plateformes non RK3308, après que l'appareil entre en mode récupération, il faut généralement voir ci-dessous log imprimé à partir du port série:

```text
we are in recovery, skip init oem/userdata
start debug recovery...
Starting recovery on Fri Jan 18 09:19:51 2013
failed to read font: res=-1, fall back to the compiled-in font
Starting network: cannot find/open a drm device: No such file or directory
```

Dans ce cas, la solution est de connecter le panneau d'affichage ou le périphérique HDMI supporté au périphérique. Analyse : il ne peut pas trouver ou ouvrir un dispositif de drm dans le journal. Parce que pour les plateformes non RK3308, la compilation du programme de récupération permet l'affichage par défaut de l'interface utilisateur, si elle ne peut pas ouvrir l'appareil d'affichage après avoir entré le mode de récupération, cela conduira à une défaillance d'exécution de récupération. Si vous souhaitez prendre en charge la fonction de valorisation sans affichage pour les plateformes RK3308 non telles que RK3399, RK3288 etc., les utilisateurs peuvent exécuter selon la méthode ci-dessous: Solution:

1. Source envsetup.sh

2. Utilisez la récupération de la plate-forme actuelle pour configurer le nombre et entrer

3. make menuconfig , activez l'interface utilisateur No pour la configuration de récupération

```text
> Target packages  --->
[*] Rockchip BSP packages  --->
[*]   Rockchip recovery for linux
[*]   No UI for recovery
[ ]   Linux AB bool control
Linux A/B bringup features. (successful_boot)  --->
choice the update bin of recovery. (rkupdate)  --->
-*-   recovery bin
[ ]   updateEngine bin
```

Il ne va pas construire de code lié à l'affichage dans le fichier externe/recovery/Makefile .

![Objets contrôlés par RecoveryNoUi](/docs/rockchip-linux-recovery/assets/en-p018-figure-01.webp)

4. Reconstruire le paquet de récupération

```text
make recovery-dirclean && make recovery
```

5. Logiciel de récupération de régénération

```text
./build.sh recovery
```

6. Générer un micrologiciel.

```text
./mkfirmware.sh
```

#### 4.3.2 Commande par défaut pour la modification du micrologiciel de partition misc {#432-default-command-for-misc-partition-firmware-modification}

Si vous voulez modifier les différentes commandes de récupération emballées dans le firmware misc, ou utiliser un firmware de partition misc vide. Veuillez vous référer à la modification suivante : Modifier le mkfirmware.sh dans le répertoire racine du projet :

![Sélection de misc dans mkfirmware.sh](/docs/rockchip-linux-recovery/assets/en-p019-figure-01.webp)

#### 4.3.3 Définir la partition des données utilisateur comme système de fichiers vfat {#433-set-userdata-partition-as-vfat-file-system}

La partition des données utilisateur est ext2/ext4 système de fichiers dans le SDK par défaut, si vous voulez le changer en système de fichiers vfat32, veuillez vous référer à la modification suivante:

1. Modifier la carte/rockchip/rkxxxx/fs-overlay-recovery/etc/fstab : Avant modification :

```text
/dev/block/by-name/userdata /userdata ext2 defaults0
```

Après modification:

```text
/dev/block/by-name/userdata /userdata vfat defaults0 0
```

2. Modifier les configurations/rockchip_rkxxxx_release_defconfig : Ajouter la configuration ci-dessous :

```text
BR2_PACKAGE_DOSFSTOOLS=y
BR2_PACKAGE_DOSFSTOOLS_FATLABEL=y
BR2_PACKAGE_DOSFSTOOLS_FSCK_FAT=y
BR2_PACKAGE_DOSFSTOOLS_MKFS_FAT=y
```

3. Modifier le paquet/rockchip/usbdevice/S50usbdevice

```text
start)
mkdir /dev/usb-ffs -m 0770
mkdir /dev/usb-ffs/adb -m 0770
mount -t configfs none /sys/kernel/config
mkdir /sys/kernel/config/usb_gadget/rockchip -m 0770
echo 0x2207 > /sys/kernel/config/usb_gadget/rockchip/idVendor
echo "ums_adb" >
/sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409/configuration
mount -t functionfs adb /dev/usb-ffs/adb
mount -t vfat /dev/disk/by-partlabel/userdata /media/usb0
export service_adb_tcp_port=5555
adbd &
sleep 1
```

4. Assurez-vous que le patch suivant est déjà mis à jour. 0001-common-mk-userdata-Fix-wrong-FS_TYPE-check.patch

```text
case $FS_TYPE in
ext[2-4])
$COMMON_DIR/mke2img.sh $USERDATA_DIR $USERDATA_IMG
;;
fat|vfat)
SIZE=$(du -h -BM --max-depth=1 $USERDATA_DIR|awk '{print int($1)}')
# echo "create image size=${SIZE}M"
dd if=/dev/zero of=$USERDATA_IMG bs=1M count=$SIZE >/dev/null 2>&1
mkfs.vfat $USERDATA_IMG >/dev/null 2>&1
mcopy -i $USERDATA_IMG $USERDATA_DIR/* ::/ >/dev/null 2>&1
;;
*)
echo "file system: $FS_TYPE not support."
exit 1
;;
Esac
```

5. Modifier common/mk-userdata.sh

```text
SIZE=$(du -h -BM --max-depth=1 $USERDATA_DIR|awk '{print int($1)}')
# echo "create image size=${SIZE}M"
dd if=/dev/zero of=$USERDATA_IMG bs=1M count=$SIZE >/dev/null 2>&1
mkfs.vfat -F 32 $USERDATA_IMG >/dev/null 2>&1
mcopy -i $USERDATA_IMG $USERDATA_DIR/* ::/ >/dev/null 2>&1
;;
*)
```

6. Modifier rk3308/BoardConfig.mk exportation RK_USERDATA_FS_TYPE=ext2

```text
# Set userdata partition type, including ext2, fat
export RK_USERDATA_FS_TYPE=vfat
```

#### 4.3.4 Ne pas formater les données utilisateur ou les données Partition {#434-do-not-format-the-userdata-or-data-partition}

Le wipe_all-misc.img est configuré dans le BoardConfig.mk , mais parfois les utilisateurs ne veulent pas formater des partitions utilisateur ou personnalisée (userdata ou oem).Dans ce cas, le code de récupération external/recovery/reocvery.c doit être modifié: le code dans la fonction principale comme indiqué ci-dessous, supprimer le code dans la case rouge ci-dessous, reconstruire le firmware de la partition de récupération et flasher le firmware.

![Branche wipe_all](/docs/rockchip-linux-recovery/assets/en-p021-figure-01.webp)

#### 4.3.5 Mise à jour de la carte SD {#435-sd-card-upgrade}

Dans le développement réel du projet, la carte SD est souvent utilisée pour faire le disque de démarrage pour mettre à niveau la puce nue ou le firmware flash de mise à jour. Au chapitre 3, nous décrivons la carte SD pour faire le disque de démarrage et pouvons entrer en mode de récupération et la mettre à jour normalement. Cependant, dans l'utilisation réelle, il est souvent rencontré que la mise à niveau de carte SD ne peut pas être effectuée normalement et le port série n'a pas de sortie. Cette section décrit de façon ciblée ce scénario. Ici, en prenant rk1808 plate-forme comme exemple, d'autres puces de plate-forme RK (rk3288, rk3399, rk3399pro) sont similaires. Après les pins de carte SD et le multiplexage de port série UART 2, la carte SD est utilisée comme solution pour mettre à niveau la carte de démarrage.

1. Tout d'abord, vérifiez le schéma de circuit d'origine du matériel pour voir si la broche GPIO de la carte SD est multiplexée avec la broche de port série UART2. Si le matériel est multiplexé, ajustez le dtsi sous uboot, activez SDMMC et désactivez UART2 (le système utilise UART2 comme port série de débogage par défaut). S'il n'y a pas de multiplexage, vérifiez la partie puissance et initialisation de la carte SD.

2. Modifier le chargeur, reconfigurer l'impression de UART dans le chargeur, et modifier SDK / rkbin / outils / ddrbin_ param.txt UART ID. Si la ligne de vol série peut être connectée à uart1 M0, alors UART id = 1; si elle vole à uart1 M1, puis UART id = 1, UART iomux = 1.

3. Régénérer ddr.bin , exécutez la commande suivante :

```text
cd SDK/rkbin/tools
rkbin/tools$./ddrbin_tool ddrbin_param.txt
../bin/rk1x/rk1808_ddr_933MHz_v1.04.bin
```

Le fichier 1808_ ddr_ 933MHz_ Le fichier v1.04.bin est compatible avec le nom du fichier dans le répertoire rkbin/bin/rk1x actuel du SDK. Différent répertoire de plate-forme peut être différent, et il est nommé selon les deux premiers chiffres de la plate-forme de puce réelle. ddrbin_tool Pour plus de détails sur les paramètres, veuillez consulter le document SDK /rkbin/tools/ddrbin_ tool_user_guide.txt .

4. Modifier la configuration du noyau DTS. Modifier le port série de débogage, en plus de la modification ddr.bin, le noyau doit être modifié.

![Configuration UART du débogueur FIQ](/docs/rockchip-linux-recovery/assets/en-p022-figure-01.webp)

5. Modifier le paramètre de démarrage cmdline: kernel/arch/arm64/boot/dts/rockchip/rk1808-evb-v10.dts

```text
chosen {
    bootargs = "earlycon=uart8250,mmio32,0xff550000 console=ttyFIQ0
root=PARTUUID=614e0000-0000 rootfstype=ext4 rootwait swiotlb=1 kpti=0
snd_aloop.index=7";
};
```

L'adresse 0xff550000 ici doit être modifiée en fonction du port série réel. Différentes adresses série peuvent être trouvées dans le fichier arch/arm64/boot/dts/rockchip/rk1808.dtsi , similaire à d'autres plateformes, en cherchant le fichier arborescence de périphériques de la plateforme correspondante. Par exemple : RK1808 plate-forme uart2:Serial@ff550000, uart1:Serial@ff540000.

![Adresses des registres UART RK1808](/docs/rockchip-linux-recovery/assets/en-p022-figure-02.webp)

6. Compiler le firmware Uboot compilation: ./build.sh uboot ou entrer dans le répertoire u-boot, exécuter ./make.sh rk1808 Les fichiers générés après la compilation sont dans le répertoire u-boot:

```text
u-boot/
├── rk1808_loader_v1.03.104.bin
├── trust.img
└── uboot.img
```

compilation Kenel: . /build.sh noyau Recoy compilation: . /build.sh récupération Dernier . /build.sh mise à jourimg .

7. Après avoir correctement clignoté le firmware:

1. Génération de paquets update.img , utilisez "SDDiskTool_v1.62" ou version plus récente pour flasher le update.img sur la carte SD.

2. Éteignez la carte de développement, branchez la carte SD et activez-la.Pour l'instant, le port série peut imprimer le journal depuis uart1 ou un autre port série actuellement spécifié par les lignes de vol, et analyser le problème de mise à niveau de la carte SD selon le journal.

## Rapprochement des sources et limitations {#source-reconciliation-and-limitations}

- Les deux sources sont V1.2.1. Le contenu chinois commence à la page 4, en anglais à la page 5; les quatre chapitres, cinq FAQ et chiffres techniques sont conservés. Chinese déclare explicitement que les appels de récupération rkupdate interne et identifie blank-misc.img et wipe_all-misc.img comme les modèles couramment utilisés; ces détails complètent le texte anglais.
- Les Français qui reconstruisent font des omits en font la récupération-pâte propre &&recover; chinois dit faire la récupération-pâte propre &&recovery. Les commandes finales en anglais du noyau/récupération ont -. /build.sh; chinois confirme ./build.sh. Le code brut est conservé avec des différences notées. La section 2.2 utilise ./mkimage.sh, d'autres sections ./mkfirmware.sh : vérifier le SDK réel au lieu de supposer l'interchangeabilité.
- La section 2.2 dit que le fichier « headless » est la valeur par défaut, tandis que la FAQ 4.3.1 indique que l'interface utilisateur est activée par défaut sauf sur RK3308. Les deux sources contiennent cette contradiction. Vérifiez BR2_PACKAGE_RECOVERY_NO_UI et le Makefile réel. gr_color alpha contrôle la transparence (255 opaques, 0 transparent), pas le rétroéclairage matériel.
- external/recovery/reocvery.c en 4.3.4 est une typo source pour recovery.c. Chinois dit commenter le code de la case rouge, anglais dit supprimer; les deux modifier la branche wipe_all. Cela ne désactive pas tous les chemins d'effacement possibles. La capture d'écran appelle en fait erase_volume("/userdata") et resize_volume("/oem"); interpréter la revendication de formater les deux partitions contre l'implémentation.
- Les deux exemples fstab concaténate defaults0 / defaults0 0; vérifiez l'espacement réel du champ fstab. L'anglais termine un extrait de cas avec Esac plutôt qu'avec l'esac; le code original reste avec cet avertissement. Log vs log est un autre défaut de concordance de cas source. update (ou update reset) décrit des alternatives, pas une commande shell littérale incluant les parenthèses.
- Le diagramme misc totalise 1088 octets: Commande 32, État 32, Récupération 768, Réservé 256; l'exemple RK3308 commence à octet 16384. Les étiquettes de diagramme mis et wip_all sont des typos; utilisez misc, wipe_all et OPTIONS telles qu'elles sont mises en œuvre. Le diagramme de flux anglais omet le contournement sans récupération d'image; la prose subordonne la mise à jour de la récupération à sa présence dans le paquet.
- Le dépannage SD/UART implique U-Boot pinmux, le chargeur UART ID/IOMUX, le noyau fiq-debugger rockchip, l'adresse Serial-id et cmdline ensemble. La capture d'écran RK1808 , si elle est série-id 2 doit correspondre au câblage réel; UART2=0xff550000, UART1=0xff540000. Ces exemples de plateforme source ne sont pas des adresses ArmSoM universelles.

{% endraw %}
