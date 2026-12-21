---
title: Guide de mise à jour de la puce de Rockchip Linux updateEngine
description: Guide de mise à niveau de Rockchip Linux updateEngine — V1.2.0
excerpt: Guide de mise à jour de la puce de Rockchip Linux updateEngine
translation_key: 202-rockchip-linux-upgrade
slug: 202-rockchip-linux-upgrade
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
- updateEngine
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide de mise à jour de la puce de Rockchip Linux updateEngine

Basé sur le chinois et l'anglais RK-KF-YF-348 V1.2.0 (2023-03-06), avec le chinois comme référence. Tableau de la plate-forme source: RK3308/Linux 4.4 et RV1126/RV1109/Linux 4.19. Les huit chapitres, tableaux de partition/structure/paramètre, codes et diagrammes de flux sont conservés. Cette référence ArmSoM nécessite de vérifier le tableau, SDK, partitions et chaîne de démarrage. Aucune mise à niveau ni aucun essai matériel n'ont été effectués. Flashing, création SD et wipe_userdata écrasent ou effacent les données : sauvegardez et vérifiez les cibles. Les descriptions de sources de récupération de perte de puissance et de recul A/B ne garantissent pas que les dispositifs arbitraires ne peuvent pas être endommagés.

## 1. Aperçu et codes {#1-overview-and-codes}

### 1.1 Aperçu {#11-overview}

Rockchip Linux prend en charge deux modes de démarrage: le mode récupération et le mode A/B Linux:

1. Mode de récupération : il y a une partition séparée (recovery.img) sur le périphérique pour la mise à niveau.

2. Mode A/B Linux : il y a deux micrologiciels sur le périphérique qui peuvent être commutés. Les utilisateurs peuvent en choisir un selon leurs exigences pour les deux modes avec leurs avantages et inconvénients.

### 1.2 Codes {#12-codes}

Rockchip Linux prend en charge deux modes de mise à niveau.

| Mode de mise à jour | chemin des codes | Mode de récupération | Mode A/B Linux | Descriptif |
| --- | --- | --- | --- | --- |
| updateEngine | externe/récupération/update_engine externe/récupération | Assistance | Assistance | Utilisation par défaut dans RV1126/RV1109 |
| rkupdate | externe/rockupdate | Assistance | Non-soutien | Autres platroms, Ce document ne présente pas |

## 2. Mode de récupération {#2-recovery-mode}

### 2.1 Aperçu {#21-overview}

Il y aura une partition de récupération sur le périphérique, qui est constitué de noyau+resource+ramdisk et principalement utilisé pour les opérations de mise à niveau sur la machine en mode récupération. U-boot déterminera si le système à démarrer est un système normal ou un système de récupération basé sur les champs stockés dans la partition Misc (voir la section de partition Misc pour plus de détails). En raison de l'indépendance du système, le mode de récupération peut garantir l'intégrité de la mise à niveau même lorsque le processus de mise à niveau est interrompu. Si la puissance est anormalement réduite, la mise à niveau peut encore se poursuivre. Avantages:

1. Il peut garantir l'intégrité de la mise à niveau. Inconvénients:

1. Il y a une partition de plus qui est utilisée uniquement pour la mise à niveau dans le système.

2. Redémarrer le système en mode de récupération pendant le processus de mise à niveau et ne devrait pas se mettre à niveau directement dans le système normal. Instruction de séparation:

| Nom de la partition | Nom de l'image | Descriptif |
| --- | --- | --- |
| chargeur | MiniLoaderAll.bin | Chargeur de premier niveau |
| U-boot | uboot.img | Chargeur de deuxième niveau |
| confiance | trust.img | Environnement sécurisé, comme OP-TEE, ATF (Certaines plateformes fusionneront confiance et uboot) |
| Autres | misc.img | partition des paramètres de démarrage |
| recouvrement | recovery.img | Système de fichiers racine composé de noyau+dtb+ramdisk |
| démarrage | boot.img | noyau+dtb |
| Raccourcis | rootfs.img | Système de fichiers racine, lecture seule |
| oem | oem.img | utilisé pour le fabricant, lire et écrire |
| Données utilisateur | userdata.img | utilisé pour les utilisateurs, lire et écrire |

### 2.2 Configurer et compiler {#22-configure-and-compile}

Buildroot : les fichiers de configuration de récupération sont sélectionnés comme suit : (make menuconfig) :

```text
BR2_PACKAGE_RECOVERY=y  #turn on upgrade related functions
BR2_PACKAGE_RECOVERY_USE_UPDATEENGINE=y #use the new upgrade program, if not
configured, the original upgrade process will be used by default.
BR2_PACKAGE_RECOVERY_RECOVERYBIN=y  #turn on recovery bin file
BR2_PACKAGE_RECOVERY_UPDATEENGINEBIN=y #compile the new upgrade program
BR2_PACKAGE_RECOVERY_NO_UI=y # disable UI
```

Buildroot : les fichiers de configuration rootfs sont sélectionnés comme suit (make menuconfig) :

```text
BR2_PACKAGE_RECOVERY=y #turn on upgrade related functions
BR2_PACKAGE_RECOVERY_USE_UPDATEENGINE=y #use the new upgrade program
BR2_PACKAGE_RECOVERY_UPDATEENGINEBIN=y  #compile the new upgrade program
BR2_PACKAGE_RECOVERY_NO_UI=y # disable UI
```

Avec et sans affichage Actuellement, seul RK3308 utilise la récupération sans affichage, si la récupération d'autres puces n'a pas besoin d'affichage, il suffit de configurer l'élément suivant dans le fichier "buildroot/package/rockchip/recovery/recovery" :

```text
TARGET_MAKE_ENV += RecoveryNoUi=true
```

Le SDK va activer la configuration ci-dessus par défaut, de sorte que les utilisateurs n'ont pas besoin de la configurer à nouveau. Le code source est dans le répertoire "externe/recovery/", si vous devez faire quelques modifications, compiler comme suit:

```text
# Step1: run the following command:
source envsetup.sh
# Step2: choose the rootfs configuration of a platform,and then run the following
command:
make recovery-dirclean
source envsetup.sh
# Step3: choose the recovery configuration of a platform, and then run the
following command:
make recovery-dirclean
./build.sh
# Step4: flashing the firmware again.
```

Si la version SDK est relativement nouvelle, vous pouvez essayer de compiler comme suit:

```text
./build.sh external/recovery
./build.sh
# flashing the firmware again.
```

### 2.3 Amélioration de l'OTA {#23-ota-upgrade}

La mise à niveau prend en charge la mise à niveau du réseau et la mise à niveau locale, et vous pouvez spécifier la partition à mettre à jour. Exécutez la commande suivante sur le système normal. Mise à niveau du réseau :

```text
# updateEngine --misc=update --image_url=firmware address --partition=0x3FFC00 --
version_url=version file address --savepath=/userdata/update.img --reboot
updateEngine --image_url=http://172.16.21.110:8080/recovery/update.img \
    --misc=update --savepath=/userdata/update.img --reboot &
```

Mise à niveau locale :

```text
updateEngine --image_url=/userdata/update.img --misc=update \
    --savepath=/userdata/update.img --reboot &
```

Introduction au processus :

1. Comparaison des versions firmware(--version_url)

2. Télécharger le firmware(--image_url) et l'enregistrer localement(--savepath)

3. Mise à niveau de la partition de récupération

4. Redémarrer(--redémarrer)

5. Entrez le mode de récupération, mettez à jour la partition (--partition)

6. Mise à niveau et redémarrage réussis dans le système normal. Paramètres optionnels:

1. --version_url : adresse distante ou adresse locale. Si ce paramètre n'est pas défini, la comparaison des versions ne le fera pas.

2. --savepath: firmware sauve le chemin, il est "/tmp/update.img" par défaut. Il est recommandé de régler "/userdata/update.img".

3. --partition : définissez la partition à mettre à jour. Il est recommandé de le régler à 0x3FFC00. Il n'est pas pris en charge pour mettre à niveau les partitions de paramètres et de chargeurs. Voir le chapitre de l'introduction des paramètres pour plus de détails.

4. --reboot: après avoir mis à niveau la partition de récupération, redémarrer dans le mode de récupération.

### 2.4 Vérification du journal {#24-log-checking}

1. Vérifier le journal par port série Dans le répertoire "buildroot/output/rockchip_***/target" :

```text
touch .rkdebug
```

Créez ce fichier caché pour imprimer le mode de récupération de la connexion améliorée par port série.

2. Vérification dans le fichier "userdata/recovery/Log" : Après mise à jour, vérifiez le fichier journal dans le répertoire "userdata/recovery" de l'appareil.

```text
cat userdata/recovery/Log
```

## 3. Mise à niveau différentielle {#3-differential-upgrade}

Les outils/linux/Linux_Diff_Firmware/ sous Linux SDK peuvent être utilisés pour créer des paquets différentiels, qui ont les fonctionnalités suivantes: support des partitions uboot/trust/kernel supportent la partition squashfs roofs et les fonctionnalités ne sont pas encore prêtes comme: les partitions de lecture/écriture, par exemple. EXT2/3/4 système de fichiers les bases de partition sur la couche MTD, p.ex. UBI système de fichiers les partitions chiffrées A/B mode OTA

### 3.1 Dépendances et construction {#31-dependencies-and-building}

La production de colis différentiels comprend les pièces de commande suivantes:

```text
.
├── buildroot
│   └── 0001-package-recovery-add-bzip2-dependency.
│   └── 0002-bsdiff-use-mmap-to-save-memory-when-apply-patch.patch
├── external
│   └── recovery
│       └── 0001-update_engine-add-differ-ota-funcion.patch
│       └── 0002-update_engine-recover-from-unexpected-reboot-when-do.patch
└── tools
    └── 0001-ota-add-diff-firmware-script.patch
```

Veuillez veiller à ce que les trois projets susmentionnés aient été inclus. Sinon, vous pouvez mettre à jour le sdk ou demander des correctifs à partir de RK. Les outils sur lesquels le côté PC repose sont : bsdiff, md5sum. BSdiff peut être installé en utilisant la commande suivante,

```text
sudo apt install bsdiff
```

### 3.2 Prescriptions relatives à la dimension de la cloison {#32-partition-size-requirements}

Exigences pour la taille de ddr et de partition à la fin du tableau, Aucune exigence pour la taille de DDR, indépendamment de la taille du paquet différentiel La taille des partitions libres ne doit pas être inférieure à la somme de update_diff.img et rootfs.img Taille du fichier Par exemple, dire update_diff.img est enregistré dans le répertoire /userdata/, puis Au moins, il est nécessaire de pouvoir enregistrer la nouvelle image rootfs.img dans /userdata

### 3.3 Construire un paquet différentiel {#33-build-differential-package}

Créez un paquet différentiel en déballant, en différenciant les images nouvelles et anciennes de l'OTA, et en les emballer.

![Guide de mise à niveau de la puce de roche Linux updateEngine — diff](/docs/rockchip-linux-upgrade/assets/en-differential-flow.webp)

Débit différentiel : décompresser les anciennes et nouvelles différences update.img, calculer les différences uboot/trust/boot/rootfs, puis emballer ces différences avec les partitions de la nouvelle image qui ne sont pas différenciées en diff_img.

NOTE Il est préférable que le nouveau update.img ne contienne que la partition à mettre à jour Pour les anciens firmwares, il est recommandé d'utiliser update.img qui contient toutes les partitions, et au moins de contenir les partitions à mettre à niveau L'ancien firmware doit être le même que le firmware sur la machine cible Utilisation:

```text
cd tools/linux/Linux_Diff_Firmware/
./mk-diff-ota.sh update_old.img update_new.img update_diff.img
```

Il générera update_diff.img qui peut remplacer le nouveau update.img sur la carte cible pour la mise à niveau. NOTE doit utiliser updateEngine sur la carte cible pour faire la mise à niveau, la rkupdate ne supporte pas encore le paquet différentiel.

## 4. Mode A/B Linux {#4-linux-ab-mode}

### 4.1 Aperçu général {#41-overview}

Vous devez préparer deux micrologiciels système séparés qui sont respectivement stockés dans le flash en mode Linux A/B. Le système peut être démarré à partir d'une des fentes. Si la fente actuelle ne démarre pas, elle peut être démarrée à partir d'une autre fente et le système peut être mis à niveau directement dans l'état normal, sans entrer dans le mode de mise à niveau du système, et simplement redémarrer le système pour entrer dans le système amélioré. Les avantages suivants sont inclus dans le mode A/B Linux en raison de ses deux créneaux de démarrage:

1. La machine peut être mise à niveau directement sur le système actuel sans redémarrer en mode de mise à niveau.

2. Empêcher la machine de se planter pour améliorer la défaillance. Si la mise à niveau échoue, la machine peut revenir à la version actuelle.

3. Si le système actuel est détruit en raison d'une mauvaise opération, le système passera automatiquement à un autre emplacement. Inconvénients:

1. Il y a deux emplacements en mode Linux A/B, donc il augmentera l'utilisation du micrologiciel système sur le flash. Partition : Comme il existe déjà plusieurs sauvegardes de miniloader, de confiance et d'uboot sur le périphérique, ces partitions ne supportent pas les partitions doubles à l'heure actuelle, seules les partitions de démarrage et de système sont doublement partitionnées. Le tableau de partition est le suivant:

| Partition | Image | Descriptif |
| --- | --- | --- |
| chargeur | Miniloader.bin | Chargeur de premier niveau, il y a 4 sauvegardes dans le périphérique |
| uboot_a | uboot.img | Deuxième niveau chargeur, il y a 2 sauvegardes dans l'appareil, le numéro de sauvegarde peut être modifié en modifiant le "u- boot/make.sh" |
| uboot_b | uboot.img | sauvegarde de uboot_a |
| confiance | trust.img | En relation avec la sécurité, il y a 2 sauvegardes dans l'appareil, le numéro de sauvegarde peut être modifié en modifiant le "u- boot/make.sh" (Certaines plateformes fusionneront confiance et uboot) |
| Autres | misc.img | partition des paramètres de démarrage |
| boot_a | boot.img | noyau+dtb, démarrage system_a |
| boot_b | boot.img | noyau+dtb, démarrage system_b |
| system_a | rootfs.img | Système de fichiers racine |
| system_b | rootfs.img | Système de fichiers racine |
| oem | oem.img | Fabricant préfabriqué, lu et écrit, Pas de sauvegarde |
| Données utilisateur | userdata.img | Pour les données lisibles et en écriture, aucune sauvegarde |

### 4.2 Processus de démarrage {#42-boot-process}

#### 4.2.1 Format et stockage des données {#421-data-format-and-storage}

La position de stockage est 2K offset de la partition misc, et les structures de données AvbABSlotData et AvbABData sont les suivantes AvbABSlotData: store slot_a et slot_b

| Nom du jour | Utilisation |
| --- | --- |
| priorité de char non signée | Priorité de partition, 0~15, 0 n'est pas automatique, 15 est la priorité la plus élevée |
| char tries_remaining non signé | Le nombre de tentatives de démarrage, le plus élevé est 7, peut être modifié |
| char successful_boot non signé | 0: non amorçable,1: amorçable |
| char is_update:1 non signé | 0: la mise à niveau a échoué, 1: la mise à niveau avec succès, et les 7 derniers bits sont des données réservées. |

AvbABData: Informations sur le démarrage de slot_a et slot_b

| Nom du jour | Utilisation |
| --- | --- |
| magique de char non signée[AVB_AB_MAGIC_LEN] | informations en-tête de structure: \0AB0 |
| char version_major non signé | informations sur la version |
| char version_minor non signé | informations sur la version |
| omble non signé réservé1[2] | données réservées |
| Fentes de données AvbABSlot[2] | Informations sur le démarrage de partition |
| char last_boot non signé | La partition qui a été démarrée avec succès la dernière fois : 0->slot_a, 1->slot_b |
| omble non signé réservé2[11] | données réservées |
| ombrage non signé crc32 | Vérification des données Crc |

#### 4.2.2 Deux modes de démarrage {#422-two-boot-modes}

Selon la méthode de configuration du programme de contrôle de démarrage supérieur, il y a deux modes de démarrage : successful_boot et réinitialiser la réessayer. La différence entre les deux modes est la suivante:

| Mode | Avantages | Inconvénients | paramètres doivent être définis lorsque le démarrage est réussi(A boot) | paramètres doivent être définis lors de la mise à jour (A boot, B upgrade) |
| --- | --- | --- | --- | --- |
| Démarrage réussi | Tant que le système est démarré normalement, il ne reviendra pas à l'ancienne version du firmware. | Après que l'appareil fonctionne pendant longtemps, si une certaine mémoire est stockée anormalement, le système redémarrera toujours. | tries_remaining=0 successful_boot=1 last_boot=0 | A:priorité=14 B:priorité=15 |
| Réinitialiser la réessayer | Maintenir toujours le mécanisme de réessayer peut résoudre les problèmes de stockage | 1. La machine retournera à l'ancienne version qui ne peut pas être contrôlée. 2.Si la réessayer essayez plusieurs fois pour les utilisateurs de la mauvaise opération, il sera mal identifié que la partition actuelle est amorçable. | tries_remaining=7 last_boot=0 | A:priorité=14 B:priorité=15 |

#### 4.2.3 Diagramme de flux du processus de démarrage {#423-boot-process-flow-chart}

![Guide de mise à niveau de la puce de Rockchip Linux updateEngine — fr 14](/docs/rockchip-linux-upgrade/assets/en-p014-figure-01.webp)

### 4.3 Configuration de compilation {#43-compilation-configuration}

#### 4.3.1 UCOT {#431-uboot}

Ajouter les configurations suivantes à débconfig, prendre rk3308 64bit par exemple : "u-boot/configs/rk3308_defconfig" :

```text
CONFIG_AVB_LIBAVB=y
CONFIG_AVB_LIBAVB_AB=y
CONFIG_AVB_LIBAVB_ATX=y
CONFIG_AVB_LIBAVB_USER=y
CONFIG_RK_AVB_LIBAVB_USER=y
CONFIG_ANDROID_AB=y
```

#### 4.3.2 La racine de construction {#432-buildroot}

```text
BR2_PACKAGE_RECOVERY=y  #enable recovery function
BR2_PACKAGE_RECOVERY_BOOTCONTROL=y  #enable the boot control script
BR2_PACKAGE_RECOVERY_RETRY=y
#The boot mode is retry mode. it is successful_boot mode by default when not
configured.
BR2_PACKAGE_RECOVERY_USE_UPDATEENGINE=y  #Use the new upgrade program
BR2_PACKAGE_RECOVERY_UPDATEENGINEBIN=y
BR2_PACKAGE_RECOVERY_NO_UI=y # disable UI
#compile the new upgrade program
```

Remarque : après avoir terminé la configuration, vous devez recompiler comme suit :

```text
make recovery-dirclean
make recovery
./build.sh
```

Si la version SDK est relativement nouvelle, vous pouvez essayer de compiler comme suit:

```text
./build.sh external/recovery
./build.sh
# flashing the firmware again.
```

#### 4.3.3 Tableau de répartition {#433-partition-table}

Définir la table de partition des paramètres de BoardConfig.mk correspondant comme suit:

```text
#choose device/rockchip/rk3308/parameter-ab-64bit.txt file
# parameter for GPT table
export RK_PARAMETER=parameter-ab-64bit.txt
```

64bit: veuillez vous référer à /device/rockchip/rk3308/parameter-ab-64bit.txt 32bit: veuillez vous référer à /device/rockchip/rk3308/parameter-ab-32bit.txt

#### 4.3.4 Sortie de micrologiciels {#434-firmware-output}

Sélectionnez la configuration de la carte correspondante (comme BoardConfig***-ab.mk). Si vous voulez utiliser le disque de démarrage de carte SD pour mettre à niveau le mode système AB, la méthode est la suivante:

```text
# enable build update_sdcard.img
export RK_UPDATE_SDCARD_ENABLE_FOR_AB=true
```

Exécutez la commande suivante après avoir terminé le réglage ci-dessus :

```text
./build.sh
```

Les firmwares suivants seront générés:

```text
tree rockdev/
rockdev/
├── boot.img
├── MiniLoaderAll.bin
├── misc.img
├── oem.img
├── parameter.txt
├── rootfs.img
├── uboot.img
├── update_ab.img
├── update_sdcard.img
├── update_ota.img
└── userdata.img
```

Mise à niveau du firmware Dans les répertoires rockdev et IMAGE, il y aura update_ota.img pour les mises à niveau OTA. Le paquet IMAGE comprend boot.img et rootfs.img. Le fichier tools/linux/Linux_Pack_Firmware/rockdev/rv1126_rv1109-package-file-2-ota peut être modifié en fonction de la cause réelle. Comme indiqué ci-dessous :

```text
# NAME        Relative path
#
#HWDEF        HWDEF
package-file  package-file
bootloader    Image/MiniLoaderAll.bin
parameter     Image/parameter.txt
uboot_a       Image/uboot.img
boot_a        Image/boot.img
system_a      Image/rootfs.img
oem           Image/oem.img
```

Firmware clignotant Le update_ab.img est généré dans les répertoires rockdev et IMAGE, qui est utilisé pour clignoter. Modifier le fichier tools/linux/Linux_Pack_Firmware/rockdev/rv1126_rv1109-package-file-2-ab au besoin. Comme indiqué ci-dessous :

```text
# NAME          Relative path
#
#HWDEF          HWDEF
package-file    package-file
bootloader      Image/MiniLoaderAll.bin
parameter       Image/parameter.txt
misc            Image/misc.img
uboot_a         Image/uboot.img
uboot_b         Image/uboot.img
boot_a          Image/boot.img
boot_b          Image/boot.img
system_a        Image/rootfs.img
system_b        Image/rootfs.img
oem             Image/oem.img
```

### 4.4 Amélioration de l'OTA {#44-ota-upgrade}

Mise à jour en ligne :

```text
# updateEngine --update --image_url=firmware address --partition=0x3FFC00 --
version_url=version file address --savepath=save the firmware address --reboot
updateEngine --image_url=http://172.16.21.110:8080/linuxab/update_ota.img --
update --reboot
```

Mettre à niveau localement :

```text
# updateEngine --update --image_url=firmware address(update_ab.img or
update_ota.img) --partition=0x3FFC00 --version_url=version file address --
savepath=save the firmware address --reboot
updateEngine --image_url=/userdata/update_ota.img --update --reboot
```

Introduction au processus :

1. Comparaison des versions du firmware

2. Télécharger le firmware (--image_url) et l'enregistrer localement (--savepath)

3. Mettre à jour la partition spécifiée (--partition)

4. Définir la partition de mise à niveau pour la partition à mettre à jour

5. Redémarrer

6. Essayez de démarrer la partition améliorée Paramètres optionnels :

1. --partition : définissez la partition à mettre à jour. En mode Linux A/B, il est recommandé de mettre à jour uniquement uboot_a/uboot_b boot_a/boot_b et system_a/system_b, qui le règle à 0xFC00. Il n'est pas pris en charge pour mettre à niveau les partitions de paramètres et de chargeurs. Voir l'instruction de paramètres pour plus de détails.

2. --version : si ce paramètre n'est pas défini, il n'y aura pas de comparaison des versions.

3. --savepath: firmware sauvent chemin. Il est "/tmp/update.img" par défaut. et il est recommandé d'utiliser la valeur par défaut.

4. --reboot: redémarrer après la mise à jour

### 4.5 Paramètres de démarrage de partition {#45-partition-boot-settings}

#### 4.5.1 Paramètres de démarrage {#451-bootable-settings}

Définissez la partition actuelle pour être amorçable par le misc, puis exécutez après que le système ait réussi à démarrer, marquez le système pour démarrer avec succès. Veuillez consulter le script suivant.

```text
$external/recovery/update_engine$ cat S99_bootcontrol
case "$1" in
start)
/usr/bin/updateEngine --misc=now
```

```text
;;
stop)
printf "stop finished\n"
;;
*)
echo "Usage: $0 {start|stop}"
exit 1
;;
esac
exit 0
```

#### 4.5.2 Mettre à jour les paramètres de partition {#452-upgrade-partition-settings}

```text
updateEngine --misc=other --reboot
```

Introduction au processus :

1. Ecrire une commande à la position 4K offset à partir de la misc afin de démarrer une autre partition

2. Redémarrer le paramètre optionnel & #160;:

1. --reboot, la machine ne redémarrera pas immédiatement et ne prendra effet qu'au prochain redémarrage par défaut. Remarque : le programme updateEngine est automatiquement réglé une fois la mise à niveau en OTA terminée, pas besoin de répéter les paramètres.

## 5. Créer un disque de mise à niveau de carte SD {#5-create-a-sd-card-upgrade-disk}

Créer un disque de mise à niveau signifie insérer la carte SD créée par l'outil de création de carte SDDiskTool à la machine pour mettre à niveau, cette section va introduire comment créer un disque de mise à niveau et quelques problèmes de mise à jour dans les détails. Créer un disque de mise à jour Comme indiqué dans la figure ci-dessous, utilisez l'outil du répertoire du projet « tools\windows\SDDiskTool » pour créer un disque de mise à niveau.

![Guide de mise à niveau de Rockchip Linux updateEngine — fr 20](/docs/rockchip-linux-upgrade/assets/en-p020-figure-01.webp)

Choisissez le fichier update.img emballé par le bouton "Firmware". Après cela, cliquez sur le bouton "Créer". Si la création est réussie, une prompte apparaîtra. À ce stade, il y aura deux fichiers dans le répertoire racine de la carte SD, et le firmware amélioré update.img sera nommé sdupdate.img. Après toutes les préparations sont terminées, insérer la carte SD dans l'appareil et allumer.

### 5.1 Instructions pour faire le disque de démarrage de carte SD en mode système de récupération {#51-instructions-for-making-sd-card-boot-disk-in-recovery-system-mode}

Pour faire le disque de démarrage de carte SD en mode système de récupération, il suffit d'utiliser SDDiskTool pour faire update.img directement dans sdupdate.img.

### 5.2 Instructions pour la création du disque de démarrage de carte SD en mode système AB {#52-instructions-for-making-sd-card-boot-disk-in-ab-system-mode}

Lorsque le SDK compile le mode système AB, la commande ./build.sh updateimg emballera 3 update.img, comme suit : update_ab.img : Contient une partition complète du système AB, qui peut être utilisée pour la gravure complète update_ota.img : seulement inclure un système de partition de fente ou système de partition de fente B update_sdcard.img : peut uniquement être utilisé pour faire un disque de démarrage de carte SD en mode système AB

Lors de la fabrication d'un disque de démarrage de carte SD en mode système AB, utilisez SDDiskTool pour charger update_sdcard.img. Après avoir fait le disque de démarrage de la carte SD, copiez update_ab.img ou update_ota.img sur le disque de démarrage de la carte SD.

```text
rksdfw.tag
sd_boot_config.config
sdupdate.img
update_ab.img  # first priority
update_ota.img # second priority
```

## 6. Restaurer les paramètres de l'usine {#6-restore-the-factory-settings}

Les fichiers de configuration qui peuvent être lus et écrits ont été stockés dans la partition des données utilisateur. Le firmware d'usine définira par défaut certains paramètres de configuration. Après avoir utilisé une période de temps, le fichier de configuration sera généré ou modifié. Parfois, les utilisateurs doivent effacer les données, à ce moment, ils doivent restaurer la configuration de l'usine. Mise en œuvre SDK: Les touches de fonction "RECOVERY + VOLUMEUP" sont utilisées pour déclencher la restauration de la configuration d'usine, veuillez vous référer au code dans ce répertoire: buildroot/board/rockchip/rk3308/fs-overlay/etc/input-event-daemon.conf board/rockchip/rk3308/fs-overlay/usr/sbin/factory_reset_cfg

```text
updateEngine --misc=wipe_userdata --reboot
```

Introduction au processus :

1. Commande de format d'écriture à la position que 4k offset de la partition misc

2. Redémarrer(--redémarrer)

3. Le S21mountall.sh est utilisé pour dentifier les commandes de formatage dans la misc

4. formater les données utilisateur Paramètre optionnel :

1. --reboot : si ce paramètre n'a pas été défini, les réglages de l'usine seront restaurés après le prochain redémarrage de la machine.

## 7. Détails du programme de modernisation {#7-details-of-the-upgrade-program}

### 7.1 Paramètres {#71-parameters}

Le updateEngine comprend principalement la mise à niveau de la partition et l'écriture de la fonction de configuration Misc, les paramètres de commande sont les suivants:

```text
*** update_engine: Version V1.1.0 ***.
--misc=now             Linux A/B mode: Setting the current partition to bootable.
--misc=other           Linux A/B mode: Setting another partition to bootable.
--misc=update          Recovery mode: Setting the partition to be upgraded.
--misc=wipe_userdata   Format data partition.
--update               Upgrade mode.
--partition=0x3FFC00   Set the partition to be upgraded.(NOTICE: OTA not support
upgrade loader and parameter)
                       0x3FFC00: 0011 1111 1111 1100 0000 0000.
                                 uboot trust boot recovery rootfs oem
                                 uboot_a uboot_b boot_a boot_b system_a system_b.
                       000000000000000000000000: reserved
                       100000000000000000000000: Upgrade loader
                       010000000000000000000000: Upgrade parameter
                       001000000000000000000000: Upgrade uboot
                       000100000000000000000000: Upgrade trust
                       000010000000000000000000: Upgrade boot
                       000001000000000000000000: Upgrade recovery
                       000000100000000000000000: Upgrade rootfs
                       000000010000000000000000: Upgrade oem
                       000000001000000000000000: Upgrade uboot_a
                       000000000100000000000000: Upgrade uboot_b
                       000000000010000000000000: Upgrade boot_a
                       000000000001000000000000: Upgrade boot_b
                       000000000000100000000000: Upgrade system_a
                       000000000000010000000000: Upgrade system_b
                       000000000000001000000000: Upgrade misc
                       000000000000000100000000: Upgrade userdata
--reboot               Restart the machine at the end of the program.
--version_url=url      The path to the file of version.
--image_url=url        Path to upgrade firmware.
--savepath=url         save the update.img to url.
```

--misc maintenant : utilisé pour définir la partition courante comme partition amorçable en mode Linux A/B Note : Le script "externe/recovery/update_engine/S99bootcontrol" exécutera cette commande à la fin du démarrage, en définissant la partition actuelle comme une partition amorçable, qui doit être activée.

```text
BR2_PACKAGE_RECOVERY_BOOTCONTROL=y
```

autre : utilisé pour définir une autre partition comme la partition mise à niveau, et essayer de démarrer à partir d'une autre partition après le redémarrage en mode Linux A/B.

Remarque : si le updateEngine est utilisé pour la mise à niveau, il sera réglé automatiquement après la mise à jour, pas besoin de répéter les paramètres. update : utilisé pour mettre à niveau la partition de récupération dans le système normal, et mettre à niveau les partitions restantes dans le système de récupération en mode Recovery. display : utilisé pour déboguer, afficher la structure des données de la partition misc. --update sdboot : faire le processus de mise à niveau sdboot, c'est-à-dire, actionner flash directement sans concept de partition. Sans paramètres : principalement utilisé en mode Linux A/B, mise à niveau directe dans le mode courant. --partition=0x0000 Définit la partition à mettre à jour, la valeur par défaut est 0x3FFC00, mise à niveau uboot,trust,boot, récupération,rootfs,oem,uboot_a,uboot_b,boot_a,boot_b,system_a,system_b partitions. Les 16 bits plus élevés sont déjà utilisés, et les 8 bits plus bas sont des bits réservés qui peuvent être étendus. 1: mise à jour, 0: non mise à niveau

| Peu | Partition |
| --- | --- |
| 23 | chargeur |
| 22 | paramètre |
| 21 | uboot |
| 20 | confiance |
| 19 | démarrage |
| 18 | recouvrement |
| 17 | Raccourcis |
| 16 | oem |
| 15 | uboot_a |
| 14 | uboot_b |
| 13 | boot_a |
| 12 | boot_b |
| 11 | system_a |
| 10 | system_b |
| 9 | Autres |
| 8 | Données utilisateur |
| 7~0 | Réservé |

--reboot Après que la updateEngine ait fonctionné avec succès, la machine redémarre. --vsersion_url Si elle a été configurée, elle sera comparée à la valeur de version RK_VERSION= dans le fichier "/etc/version" avant la mise à jour. Chemin local : lire le numéro de version du firmware. Chemin distant : télécharger le fichier de version à partir de la télécommande, et le format de fichier de version distant doit être cohérent avec le "/etc/version". --image_url Définissez le chemin du firmware de mise à niveau, qui peut être distant ou chemin local. --savepath Définissez le chemin où le firmware est enregistré. Si elle n'est pas définie et que le chemin du firmware mis à jour est une adresse distante, la valeur par défaut est /tmp/update.img.

### 7.2 Mettre à jour Personnaliser la partition {#72-upgrade-customize-partition}

```text
typedef struct {
char name[32];      //firmware name
bool need_update;   //need to upgrade
bool is_ab;         //whether it is A/B dual patition
long long size;     //firmware size
long long offset;   //Offset position in update.img
long long flash_offset; //Offset position in flash
char dest_path[100];    //Target path
update_func cmd;        //Upgrade function
}UPDATE_CMD, *PUPDATE_CMD;
```

Pour mettre à niveau la partition personnalisée "usine", ajouter la ligne suivante ci-dessous, et --partition doit définir la valeur bit correspondante à 1:

```text
{"factory", false, false, 0, 0, 0, "", flash_normal},
```

external/recovery/update_engine/update.cpp

```text
UPDATE_CMD update_cmd[] = {
           {"bootloader" , false , false , 0 , 0 , 0 , "" , flash_bootloader} ,
           {"parameter"  , false , false , 0 , 0 , 0 , "" , flash_parameter}  ,
           {"uboot"      , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"trust"      , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"boot"       , false , true  , 0 , 0 , 0 , "" , flash_normal}     ,
           {"recovery"   , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"rootfs"     , false , true  , 0 , 0 , 0 , "" , flash_normal}     ,
           {"oem"        , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"uboot_a"    , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"uboot_b"    , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"boot_a"     , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"boot_b"     , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"system_a"   , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"system_b"   , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"misc"       , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"userdata"   , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
```

Ligne de fermeture restaurée à partir de la source chinoise:

```text
};
```

## 8. Annexe {#8-appendix}

### 8.1 Outils de paquetage de logiciels firmware {#81-firmware-package-tools}

#### 8.1.1 Outil de paquetage Windows {#811-windows-package-tool}

L'outil de paquetage Windows est situé dans le répertoire tools\windows\AndroidTool\rockdev. Modifier le fichier de paquets pour ajouter l'image à mettre à jour dans le paquet. Notez que le chemin ici est le chemin relatif.

Le programme de batch mkupdate.bat liera les "tools\windows\AndroidTool\rockdev\Image" au répertoire rockdev sous le répertoire racine. Assurez-vous donc que l'image correspondante existe sous rockdev. Ensuite exécutez le mkupdate.bat qui va emballer l'image correspondante dans rockdev sous le répertoire racine dans update.img et stocké dans rockdev sous le répertoire racine.

#### 8.1.2 Outil de paquetage Linux {#812-linux-package-tool}

L'outil de paquetage Linux est disponible dans le répertoire "tools/linux/Linux_Pack_Firmware/rockdev". Modifier le fichier de paquets pour ajouter l'image à mettre à jour dans le paquet. Notez que le chemin ici est le chemin relatif. Le lien « tools/linux/Linux_Pack_Firmware/rockdev/Image » sera lié au répertoire rockdev sous racine. Assurez-vous donc que l'image correspondante sous rockdev existe. Ensuite exécutez le mkupdate.sh qui va charger l'image correspondante dans rockdev sous le répertoire racine dans update.img et stocké dans rockdev sous le répertoire racine.

### 8.2 Partition différente {#82-misc-partition}

La partition Misc est une partition sans système de fichiers. Il est utilisé pour stocker certains paramètres de configuration de démarrage. La structure actuelle est la suivante. Pour plus de détails, veuillez consulter les sections « external/recovery/bootloader.h » et « external/recovery/update_engine/rkbootloader.cpp ».

| Adresse offset | Utilisation |
| --- | --- |
| 2k | Informations sur le démarrage de la partition A/B Linux |
| 4k | Commande de format |
| 16k | Communication entre le système de récupération et le système normal |

## Limites de la mise en œuvre et de la réconciliation des sources {#source-reconciliation-and-implementation-boundaries}

- Les deux sources sont V1.2.0: chinois 21 pages, anglais 25. Chine chapitre 5 a 5.1 création, 5.2 récupération et 5.3 A/B; l'anglais met la création dans l'introduction et utilise 5.1.5.2. Tout le contenu est conservé. L'anglais exclut explicitement EXT3 et UBI; chinois dit ext2/ext4 et MTD NAND. Les partitions différentielles A/B, cryptées et en écriture restent non prises en charge. Le chinois nécessite une nouvelle image en OTA plutôt qu'une image de téléchargement complet, une règle plus forte que l'anglais -Better contient seulement des partitions mises à jour ; suivre la ligne de base chinoise.
- Le diagramme de flux différentiel vectoriel a été exporté à partir des pages originales (CN 8, EN 9), et non remplacé par des étiquettes isolées. La figure A/B anglaise a un caractère unique et anotale avec succès slot_b avec successful_boot=1, tries_remaining=0, last_boot=1. Priorité initiale = 15, B=14, successful_boot=0 et tries_remaining=7. La CRC échouée initialise la Misc. Priorité et état de réussite/répétition sélectionnez un emplacement; l'épuisement fixe la priorité à zéro, et le diagramme utilise last_boot si les deux priorités sont zéro.
- La prose dit que l'uboot n'est pas dual-partitionné, tandis que les tables et les exemples de paquets incluent uboot_a/uboot_b. Vérifiez la plateforme. L'anglais dit explicitement qu'OEM n'a pas de sauvegarde; ni un seul oem ni les données utilisateur ne sont des redondances A/B. Les noms de prose en OTA ne sont que des boot/rootfs, mais son exemple de paquet inclut uboot/oem: package-file détermine le contenu réel.
- --version et mal orthographié --vsersion_url conflit avec --version_url dans l'aide. S99bootcontrol/S99_bootcontrol diffèrent également. La récupération/recovery anglaise n'est pas assurée par l'extension .mk fournie par le chinois. Les blocs de code préservent les commentaires et l'emballage PDF; les lignes --update et shell doivent être vérifiées avant l'exécution. Les adresses HTTP privées sont des exemples de sources non accessibles.
- décalages misc : données A/B 2K, commande de formatage 4K, 16K Récupération/communication normale. La section 4.5.2 demande néanmoins 4K pour le changement de fente. Ne pas écrire des offsets bruts en fonction de cette contradiction ; inspecter rkbootloader.cpp. Le type de source non signé char crc32 est douteux pour CRC32; vérifier la définition réelle. successful_boot=0 n'est pas absolument débootable : le logigramme permet les tentatives en utilisant tries_remaining. Réinitialiser l'inconvénient de réessayer dit incorrectement réessayer épuisement mal identifie un emplacement comme amorçable; vérifier le comportement contre l'implémentation.
- Anglais UPDATE_CMD update_cmd[] omet sa fermeture };. L'extrait original est conservé et la ligne de fermeture chinoise fournie séparément. Un bit d'usine personnalisé doit correspondre à l'ordre réel du tableau et de la cartographie de masque. Huit bits sont réservés. 0x3FFC00 est le groupe par défaut documenté, 0xFC00 est recommandé pour A/B. Bien que l'aide liste les bits chargeur/paramètre, la prose exclut explicitement les mises à jour OTA de ces partitions.
- Les deux sources tronquent le premier nom d'arbre-patch à 0001-package-recovery-add-bzip2-dependency; inspectent le SDK. La configuration par défaut sans tête et la revendication que seul RK3308 est sans tête mélange par défaut historique; inspecter BR2_PACKAGE_RECOVERY_NO_UI. Vérifier le cas du nom de fichier Log.

{% endraw %}
