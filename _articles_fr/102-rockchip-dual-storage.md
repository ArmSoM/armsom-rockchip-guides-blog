---
title: 'Guide complet de stockage double de la puce de roche: NOR + EMMC/NVMe, PCIe EP, Emballage et OTA'
description: 'Guide complet de stockage double de puces de roche: NOR + EMMC/NVMe, PCIe EP, Packaging et OTA — RK-KF-YF-461 V1.5.1; noyau 4.19+, BOOTROM, U-Boot, Fournisseur de stockage.'
translation_key: 102-rockchip-dual-storage
slug: 102-rockchip-dual-storage
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- Stockage double
- NVMe
- SPI NOR
- EMMC
- PCIe EP
- OTA
excerpt: 'Guide complet de stockage double de puces de roche: NOR + EMMC/NVMe, PCIe EP, Packaging et OTA — RK-KF-YF-461 V1.5.1; noyau 4.19+, BOOTROM, U-Boot, Fournisseur de stockage.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide complet de stockage double de la puce de roche: NOR + EMMC/NVMe, PCIe EP, Emballage et OTA

Cet article conserve le corps technique complet de RK-KF-YF-461 V1.5.1: pages chinoises 4–18 et pages anglaises 5–19. Les chapitres correspondent; exemples techniques et code suivent chinois, avec traduction complète en anglais/russe/allemand. Le chinois utilise cinq chiffres originaux chinois; l'anglais, le russe et l'allemand utilisent les cinq originaux anglais correspondants. La portée source est des puces avec plusieurs dispositifs de stockage indépendants d'E/S, noyau 4.19 et plus tard; cela ne certifie pas chaque ArmSoM. Vérifier les SOC réels, I/S indépendants, NOR/EMMC/NVMe/SATA topology, power, SDK/BSP, Loader/U-Boot, noyau, branche Android, unités de partition et pilotes. RK3588s EVB1 et RK3568 EVB1 patchs sont des exemples de tableaux de référence de fournisseurs, pas des correctifs ou mesures ArmSoM encastrés.

> Questions importantes de source: §7.1 donne à la fois vnvm et uboot le même démarrage, secteurs `0x00000c00`, créant chevauchement; le §7.2 uboot octet offset est également en désaccord. §6.2 SPI NAND mtdparts valeurs apparaissent en forme de secteur et nécessitent une réconciliation avec les autres exemples d'octets et unités déclarées. Tous sont conservés ci-dessous sans corrections devinées; ne les utilisent pas directement pour la partition de production ou OTA. Le script d'emballage supprime les fichiers temporaires; cette page s'affiche mais ne l'exécute jamais.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau Linux de Rockchip](https://github.com/rockchip-linux/kernel) · [NOTES EDITORIELS](/docs/rockchip-dual-storage/EDITORIAL-NOTES.md)

<!-- Chinese baseline PDF p.4 -->

## 1. Présentation {#1-introduction}

<!-- Chinese baseline PDF p.4 -->

Support multi-stockage : les SoC RK ont généralement plusieurs contrôleurs de stockage avec E/S indépendants. Par exemple, RK3568 prend en charge le flash NOR plus eMMC, et RK3588 prend en charge le flash NOR plus PCIe SSD. Les appareils sont classés selon que le code masque-ROM peut les détecter:

- Bootable: eMMC, flash SPI, parallèle NAND.
- Non-bootable: NVMe SSD et SATA. Un système contenant uniquement un stockage non-bootable ne peut pas être démarré par le masque ROM.

Pour utiliser le stockage principal non-bootable, joignez-le à un dispositif amorçable, par exemple NOR + NVMe SSD/SATA pour une grande capacité. Une autre application est la protection du firmware NOR + eMMC : un petit système de récupération en NOR peut rester disponible si eMMC souffre d'une défaillance irrécupérable.

<!-- Chinese baseline PDF p.4 -->

## 2. Principe {#2-principle}

<!-- Chinese baseline PDF p.4 -->

### 2.1 Schéma général de démarrage à deux étages RK {#21-general-rk-dual-storage-boot-scheme}

<!-- Chinese baseline PDF p.4 -->

![2.1 Régime général de démarrage à deux étages RK: original anglais, page 5](/docs/rockchip-dual-storage/assets/en-p005-figure-01.webp)

*2.1 Régime général de démarrage à deux étages RK: original anglais, page 5*

<!-- Chinese baseline PDF p.4 -->

RK flux de démarrage à double stockage et informations firmware:

<!-- Chinese baseline PDF p.5 -->

| Étape de démarrage | Emplacement du firmware | Stockage primaire initialisé à ce stade | Configuration requise |
| --- | --- | --- | --- |
| Bootrom | Masque à puce ROM | Stockage de démarrage, p.ex. NOR | \ |
| SPL | Stockage de démarrage, p.ex. NOR | Stockage de démarrage, p.ex. NOR | \ |
| U-boot | Stockage de démarrage, p.ex. NOR | Stockage principal, p.ex. NVMe | Configuration spéciale U-Boot |
| noyau | Stockage principal, p.ex. NVMe | Stockage principal, p.ex. NVMe | Configuration standard du noyau |

<!-- Chinese baseline PDF p.5 -->

U-Boot initialise normalement le type de stockage utilisé par l'étape précédente. Pour passer au stockage principal tel que NVMe, ajoutez une configuration spéciale U-Boot; voir Configuration.

<!-- Chinese baseline PDF p.5 -->

### 2.2 Système de démarrage à double stockage RK PCIe EP {#22-rk-pcie-ep-dual-storage-boot-scheme}

<!-- Chinese baseline PDF p.5 -->

Certains SoCs RK supportent PCIe EP et peuvent former des cartes de fin de gamme PCIe standard pour PC à usage général. Leur contrôleur PCIe nécessite une initialisation précoce, fournie par une image pcie_idb.img supplémentaire. Débit:

<!-- Chinese baseline PDF p.5 -->

![2.2 Plan de démarrage du double stockage RK PCIe EP: original anglais, page 6](/docs/rockchip-dual-storage/assets/en-p006-figure-01.webp)

*2.2 Plan de démarrage à double stockage RK PCIe EP: original anglais, page 6*

<!-- Chinese baseline PDF p.5 -->

RK flux de démarrage à double stockage et informations firmware:

<!-- Chinese baseline PDF p.6 -->

| Étape de démarrage | Emplacement du firmware | Stockage primaire initialisé à ce stade | Configuration requise |
| --- | --- | --- | --- |
| Bootrom | Masque à puce ROM | Stockage de démarrage, p.ex. NOR | \ |
| PCIe.bin | Stockage de démarrage, p.ex. NOR | NULL | \ |
| SPL | Stockage de démarrage, p.ex. NOR | Stockage de démarrage, p.ex. NOR | \ |
| U-boot | Stockage de démarrage, p.ex. NOR | Stockage principal, p.ex. NVMe | Configuration spéciale U-Boot |
| noyau | Stockage principal, p.ex. NVMe | Stockage principal, p.ex. NVMe | Configuration standard du noyau |

<!-- Chinese baseline PDF p.6 -->

U-Boot initialise normalement le type de stockage utilisé par l'étape précédente. Pour passer au stockage principal tel que NVMe, ajoutez une configuration spéciale U-Boot; voir Configuration.

<!-- Chinese baseline PDF p.6 -->

## 3. Configuration {#3-configuration}

<!-- Chinese baseline PDF p.6 -->

Comme décrit dans le principe, le SDK bascule l'initialisation du stockage cible dans U-Boot. Configurer le pilote de stockage principal, la transition du stockage principal et la TBD en noyau embarqué comme suit.

<!-- Chinese baseline PDF p.6 -->

### 3.1 Configuration de la bouteille en U {#31-u-boot-configuration}

<!-- Chinese baseline PDF p.6 -->

#### 3.1.1 Configuration du pilote de stockage principal {#311-main-storage-driver-configuration}

<!-- Chinese baseline PDF p.6 -->

Voir les modules pilotes CH05 dans Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdf:

- eMMC: Chapitre de stockage; normalement compatible par défaut.
- PCIe NVMe: chapitre PCIe.

<!-- Chinese baseline PDF p.6 -->

#### 3.1.2 Configuration de transition du stockage principal {#312-main-storage-transition-configuration}

<!-- Chinese baseline PDF p.6 -->

Ajouter à la configuration :

<!-- Chinese baseline PDF p.6 -->

```text
CONFIG_ROCKCHIP_BOOTDEV="nvme 0"  # 可择 "nvme"-NVMe "mmc"-eMMC "scsi"-SATA
CONFIG_ROCKCHIP_EMMC_IOMUX=y   # Nor + eMMC ⽅案 spl.bin 中完成 eMMC iomux
```

<!-- Chinese baseline PDF p.7 -->

#### 3.1.3 Détecteur de noyau embarqué pour les MVMe/SATA {#313-embedded-kernel-dtb-for-nvmesata}

<!-- Chinese baseline PDF p.7 -->

RK U-Boot a deux étapes :

- L'initialisation précoce utilise la norme U-Boot DTB avec des informations limitées; voir Configuration du pilote de stockage principal.
- L'initialisation ultérieure offre deux choix : utiliser dtb du noyau charge la DTB à partir d'une image ultérieure et initialise ses pilotes ; utiliser des paquets dtb intégrés un DTB à partir d'un répertoire U-Boot dans l'image U-Boot et initialise les pilotes à partir de celle-ci. Utilisez l'option embarquée ici.

Défconfig de la TDB intégrée :

<!-- Chinese baseline PDF p.7 -->

```text
CONFIG_EMBED_KERNEL_DTB_ALWAYS=y
CONFIG_EMBED_KERNEL_DTB_PATH="dts/rk3588-evb1-lp4-v10.dtb"  # dtb 存放⽬录
CONFIG_SPL_FIT_IMAGE_KB=2560               # 通常使⽤ embedded dtb 后 u-boot 固件会变⼤
```

<!-- Chinese baseline PDF p.7 -->

Ajouter le DTB: compilez le noyau requis DTB et placez-le sous u-boot/dts/. Conserver son nom de fichier du noyau pour plus de clarté. Remplacez-le là quand des mises à jour sont nécessaires.

<!-- Chinese baseline PDF p.7 -->

### 3.2 Configuration du noyau {#32-kernel-configuration}

<!-- Chinese baseline PDF p.7 -->

Utiliser la configuration standard du noyau.

<!-- Chinese baseline PDF p.7 -->

### 3.3 Configuration Android {#33-android-configuration}

<!-- Chinese baseline PDF p.7 -->

Dans Android, changez le support de stockage en PCIe correspondant pour le montage de partition:

<!-- Chinese baseline PDF p.7 -->

```text
@sys2_206:~/4_Android12_29_sdk/device/rockchip/rk3588$ git diff
--- a/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -25,7 +25,7 @@ PRODUCT_KERNEL_CONFIG ?= rockchip_defconfig pcie_wifi.config

#BOARD_AVB_ENABLE := true
# used for fstab_generator, sdmmc controller address
-PRODUCT_BOOT_DEVICE := fe2e0000.mmc
+PRODUCT_BOOT_DEVICE := fe180000.pcie
PRODUCT_SDMMC_DEVICE := fe2c0000.mmc

SF_PRIMARY_DISPLAY_ORIENTATION := 0
```

<!-- Chinese baseline PDF p.8 -->

## 4. Mise en page et emballage de la partition firmware {#4-firmware-partition-layout-and-packaging}

<!-- Chinese baseline PDF p.8 -->

### 4.1 firmware général de stockage à double stockage RK {#41-general-rk-dual-storage-firmware}

<!-- Chinese baseline PDF p.8 -->

Le SDK par défaut ne paquet que le firmware à un seul stockage. Adaptez ses scripts d'emballage en utilisant l'exemple ci-dessous, ou utilisez le nouveau schéma d'emballage directement pour le firmware à double stockage.

Répertoire des outils & #160;:

<!-- Chinese baseline PDF p.8 -->

```text
.
├── afptool
├── gen-package-file.sh
├── Image             # main storage 固件
│ ├── boot.img
│ ├── MiniLoaderAll.bin
│ ├── parameter.txt
│ └── userdata.img
├── Image-nor            # boot storage 固件
│ ├── MiniLoaderAll.bin
│ ├── parameter.txt
│ └── uboot.img
├── mkupdate.sh
└── rkImageMaker
```

<!-- Chinese baseline PDF p.8 -->

Créez une image-nor et mettez le firmware NOR compilé là. Exemple de mise en page parameter.txt :

<!-- Chinese baseline PDF p.8 -->

```text
CMDLINE:mtdparts=rk29xxnand:0x00000080@0x00000000(gpt),0x00000800@0x00000080(idb),0x00000800@0x00001000(vnvm),0x00002000@0x00001800(uboot)
```

<!-- Chinese baseline PDF p.8 -->

Modifier mkupdate.sh pour les emballages à double stockage:

<!-- Chinese baseline PDF p.8 -->

```text
#!/bin/bash
# Author: kenjc@rock-chips.com
# 2021-08-13
# Use: ./mkupdate.sh PLATFORM IMAGE_PATH to pack update.img

declare -A vendor_id_map
vendor_id_map["rk3588"]="-RK3588"
vendor_id_map["rk356x"]="-RK3568"
vendor_id_map["rk3326"]="-RK3326"
vendor_id_map["px30"]="-RKPX30"
vendor_id_map["rk3368"]="-RK330A"
vendor_id_map["rk322x"]="-RK322A"
vendor_id_map["rk3399pro"]="-RK330C"
vendor_id_map["rk3328"]="-RK322H"
vendor_id_map["rk3288"]="-RK32"
vendor_id_map["rk3126c"]="-RK312A"
vendor_id_map["rk3399"]="-RK330C"

readonly PLATFORM=$1
readonly IMAGE_PATH=$2
readonly IMAGE_PATH_NOR=$3
readonly PACKAGE_FILE=package-file-tmp

echo "packing update.img with $IMAGE_PATH ${vendor_id_map[$PLATFORM]}"

pause() {
 echo "Press any key to quit:"
 read -n1 -s key
 exit 1
}

if [ ! -f "$IMAGE_PATH/parameter.txt" ]; then
  echo "Error:No found parameter!"
# pause
fi

echo "regenernate $PACKAGE_FILE..."
if [ -f "$PACKAGE_FILE" ]; then
  rm -rf $PACKAGE_FILE
fi
./gen-package-file.sh $IMAGE_PATH > $PACKAGE_FILE

echo "start to make emmc update.img..."
./afptool -pack ./ $IMAGE_PATH/update.img $PACKAGE_FILE || pause
./rkImageMaker ${vendor_id_map[$PLATFORM]} $IMAGE_PATH/MiniLoaderAll.bin $IMAGE_PATH/update.img emmc_update.img -os_type:androidos -storage:emmc || pause
echo "Making emmc_update.img OK."

echo "regenernate $PACKAGE_FILE..."
if [ -f "$PACKAGE_FILE" ]; then
  rm -rf $PACKAGE_FILE
fi

./gen-package-file.sh $IMAGE_PATH_NOR > $PACKAGE_FILE

echo "start to make spinor update.img..."

./afptool -pack ./ $IMAGE_PATH_NOR/update.img $PACKAGE_FILE || pause
./rkImageMaker ${vendor_id_map[$PLATFORM]} $IMAGE_PATH_NOR/MiniLoaderAll.bin $IMAGE_PATH_NOR/update.img spinor_update.img -os_type:androidos -storage:spinor || pause
echo "Making spi_update.img OK."

./rkImageMaker -merge ./update.img ./emmc_update.img ./spinor_update.img
rm ./spinor_update.img ./emmc_update.img

exit 0
```

<!-- Chinese baseline PDF p.9 -->

Lancez le script — RK3568:

<!-- Chinese baseline PDF p.9 -->

```text
./mkupdate.sh rk356x Image/ Image-nor/
```

<!-- Chinese baseline PDF p.10 -->

RK3588:

<!-- Chinese baseline PDF p.10 -->

```text
./mkupdate.sh rk3588 Image/ Image-nor/
```

<!-- Chinese baseline PDF p.10 -->

### 4.2 Emballage du firmware à double stockage RK PCIe EP {#42-rk-pcie-ep-dual-storage-firmware-packaging}

<!-- Chinese baseline PDF p.10 -->

Le principe d'emballage est le même que celui du double stockage RK général. Répertoire des outils & #160;:

<!-- Chinese baseline PDF p.10 -->

```text
.
├── afptool
├── gen-package-file.sh
├── Image          # main storage 固件
│ ├── boot.img
│ ├── MiniLoaderAll.bin
│ ├── parameter.txt
│ └── userdata.img
├── Image-flash        # boot storage 固件
│ ├── MiniLoaderAll.bin
│ ├── normal_idb.img     # idblock.img，包含 ddr.bin 和 spl.bin
│ ├── parameter.txt
│ ├── pcie_idb.img      # PCIe_idblock.img，源码⼯程 bootloader-ep 默认输出双备份镜像，包含 pcie.bin
│ └── uboot.img
├── mkupdate.sh
└── rkImageMaker
```

<!-- Chinese baseline PDF p.10 -->

Générer pcie_idb.img en utilisant les commandes suivantes depuis rkbin :

<!-- Chinese baseline PDF p.10 -->

```text
#⽣成 loader
./tools/boot_merger RKBOOT/RK3588MINIALL_PCIE_EP.ini
$ls rk3588_pcie_loader_v1.00.bin
rk3588_pcie_loader_v1.00.bin

#制作 idb，要求使⽤ spinand type 做对⻬
./tools/programmer_image_tool -i rk3588_pcie_loader_v1.00.bin -b 128 -p 2 -t spinand -o ./

#制作双备份的 pcie_idb.img
cat idblock.img > pcie_idb.img
cat idblock.img >> pcie_idb.img
rm idblock.img
```

<!-- Chinese baseline PDF p.10 -->

Générer normal_idb.img à partir de rkbin en utilisant ces commandes. La prose chinoise la maltraite nornal_idb.img ; le nom de fichier de commande réel est conservé :

<!-- Chinese baseline PDF p.11 -->

```text
#⽣成 loader
./tools/boot_merger RKBOOT/RK3588MINIALL.ini
$ls rk3588_spl_loader_v1.14.113.bin
rk3588_spl_loader_v1.14.113.bin

#制作 idb，要求使⽤ spinand type 做对⻬
./tools/programmer_image_tool -i rk3588_spl_loader_v1.14.113.bin -b 128 -p 2 -t spinand -o ./

#制作双备份的 normal_idb.img
cat idblock.img > normal_idb.img
cat idblock.img >> normal_idb.img
rm idblock.img
```

<!-- Chinese baseline PDF p.11 -->

Créer un flash image et configurer le paramètre. Exemple de NOR de l'IPS:

<!-- Chinese baseline PDF p.11 -->

```text
CMDLINE:mtdparts=rk29xxnand:0x00000080@0x00000000(gpt),0x00000400@0x00000080(pcie_idb),0x00000b80@0x00000480(normal_idb),0x00000800@0x00001000(vnvm),0x00002000@0x00001800(uboot)
```

<!-- Chinese baseline PDF p.11 -->

Exemple de NAND SPI de la page 2KB:

<!-- Chinese baseline PDF p.11 -->

```text
CMDLINE:mtdparts=rk29xxnand:0x00000080@0x00000000(gpt),0x00000400@0x00000100(pcie_idb),0x00000400@0x00000500(normal_idb),0x00000800@0x00001000(vnvm),0x00002000@0x00001800(uboot)
```

<!-- Chinese baseline PDF p.11 -->

Exemple de NAND SPI de 4KB-page (également compatible avec les pages 2KB):

<!-- Chinese baseline PDF p.11 -->

```text
CMDLINE:mtdparts=rk29xxnand:0x00000080@0x00000000(gpt),0x00000400@0x00000200(pcie_idb),0x00000400@0x00000600(normal_idb),0x00000800@0x00001000(vnvm),0x00002000@0x00001800(uboot)
```

<!-- Chinese baseline PDF p.11 -->

Modifier mkupdate.sh et l'exécuter comme décrit dans la section d'emballage RK générale double stockage.

<!-- Chinese baseline PDF p.11 -->

## 5. Programmation du firmware {#5-firmware-programming}

<!-- Chinese baseline PDF p.11 -->

Les outils RK supportent la programmation de plusieurs périphériques de stockage. Sous Windows, utilisez RKDevTool_Release_v2.93 ou une version ultérieure; voir §1.12 Sélection multi-appareils dans le manuel d'utilisation des outils de développement fourni avec l'outil.

Programme en une seule opération :

<!-- Chinese baseline PDF p.12 -->

![5. Programmation firmware: original anglais, page 13](/docs/rockchip-dual-storage/assets/en-p013-figure-01.webp)

*5. Programmation firmware : original anglais, page 13*

<!-- Chinese baseline PDF p.12 -->

SPI NOR uniquement: saisissez maskrom et sélectionnez seulement le micrologiciel dont le stockage est SPINOR.

NVMe seulement : saisissez le mode Charger et sélectionnez uniquement le micrologiciel PCIe-stockage.

<!-- Chinese baseline PDF p.12 -->

## 6. Mise à jour en OTA {#6-ota-upgrade}

<!-- Chinese baseline PDF p.12 -->

### 6.1 Stockage général RK double stockage OTA {#61-general-rk-dual-storage-ota}

<!-- Chinese baseline PDF p.12 -->

Exemple NOR + eMMC. Le côté NOR contient MiniLoader, parameter.txt et uboot.img, tous décrits comme compatibles avec OTA. L'exemple met à jour uboot. Mise à jour MiniLoader ou parameter.txt n'est pas recommandé car le risque est élevé.

U-Boot réside dans le NOR, tandis que les boots/roots résident dans le eMMC. Ajouter la partition U-Boot et la configuration du périphérique NOR au noyau. Sur la base de parameter.txt dans la section générale des emballages à double stockage, définir les pièces de récupération-DTS mtdparts comme suit:

<!-- Chinese baseline PDF p.12 -->

```text
mtdparts=sfc_nor:0x00100000@0x00010000(idb),0x00100000@0x00200000(vnvm),0x00400000@0x00300000(uboot)
```

<!-- Chinese baseline PDF p.12 -->

Ajouter la configuration du périphérique NOR:

<!-- Chinese baseline PDF p.13 -->

```text
&sfc {
   status = "okay";
   pinctrl-names = "default";
   pinctrl-0 = <&fspim1_pins>;       // 选择实际 io
   flash@0 {
       compatible = "jedec,spi-nor";
       reg = <0>;
       spi-max-frequency = <75000000>;
       spi-rx-bus-width = <4>;
       spi-tx-bus-width = <1>;
   };
};
```

<!-- Chinese baseline PDF p.13 -->

Après l'avoir ajouté, vérifiez pour /dev/mtdblock dans le système de fichiers racine. Si vous n'êtes pas présent, vérifiez la configuration et les journaux de démarrage pour détecter les erreurs SPI-NOR, comme les erreurs iomux incorrectes ou un modèle NOR non supporté.

Configuration EMMC : ses informations de partition résident dans l'EMMC parameter.txt. L'ajout des partitions pertinentes génère des périphériques mmcblock correspondants dans le système de fichiers racine. Une fois que les nœuds de partition NOR et EMMC existent, obtenir le patch de récupération à partir du lien source et suivre ses instructions en OTA. Un updateur personnalisé peut choisir sa propre méthode d'écriture de ces nœuds de partition:

<!-- Chinese baseline PDF p.13 -->

[Lien source-patch de récupération (disponibilité/accès non vérifié)](https://pan.baidu.com/s/1LiutCDJZ8BXiEN6X8U6teQ?pwd=nwm3) — `nwm3`

<!-- Chinese baseline PDF p.13 -->

### 6.2 RK PCIe EP double stockage OTA {#62-rk-pcie-ep-dual-storage-ota}

<!-- Chinese baseline PDF p.13 -->

Le principe correspond au double stockage général RK OTA; seules les informations de partition changent. Basé sur parameter.txt dans la section d'emballage PCIe-EP, ajouter les pièces de récupération-DTS mtdparts. - Oui.

<!-- Chinese baseline PDF p.13 -->

```text
mtdparts=sfc_nor:0x00080000@0x00010000(pcie_idb),0x00170000@0x00090000(normal_idb),0x00100000@0x00200000(vnvm),0x00400000@0x00300000(uboot)
```

<!-- Chinese baseline PDF p.13 -->

Exemple de NAND SPI de la page 2KB:

<!-- Chinese baseline PDF p.13 -->

```text
mtdparts=spi-nand0:0x00000080@0x00000000(gpt),0x00000400@0x00000100(pcie_idb),0x00000400@0x00000500(normal_idb),0x00000800@0x00001000(vnvm),0x00002000@0x00001800(uboot)
```

<!-- Chinese baseline PDF p.13 -->

Exemple de NAND SPI de 4KB-page (également compatible avec les pages 2KB):

<!-- Chinese baseline PDF p.13 -->

```text
mtdparts=spi-nand0:0x00000080@0x00000000(gpt),0x00000400@0x00000200(pcie_idb),0x00000400@0x00000600(normal_idb),0x00000800@0x00001000(vnvm),0x00002000@0x00001800(uboot)
```

<!-- Chinese baseline PDF p.14 -->

## 7. SPI NOR Aide au stockage des fournisseurs {#7-spi-nor-vendor-storage-support}

<!-- Chinese baseline PDF p.14 -->

Avec SPI NOR + SSD (SATA ou NVMe), entreposez SN, MAC et données similaires dans SPI NOR. Définissez une partition vnvm pour le stockage des fournisseurs; à la fois son offset et sa taille doivent être multiples de 64KB.

<!-- Chinese baseline PDF p.14 -->

### 7.1 Modifier le tableau de partition {#71-modify-the-partition-table}

<!-- Chinese baseline PDF p.14 -->

Ajouter vnvm à SPI NOR parameter.txt. Les unités sont des secteurs (512 octets). Exemple de source:

<!-- Chinese baseline PDF p.14 -->

```text
CMDLINE: mtdparts=rk29xxnand:0x00000200@0x00000c00(vnvm),0x00003000@0x00000c00(uboot)
```

<!-- Chinese baseline PDF p.14 -->

### 7.2 Ajouter des partitions SPI NOR dans le noyau {#72-add-spi-nor-partitions-in-the-kernel}

<!-- Chinese baseline PDF p.14 -->

Ajouter la table de partition SPI NOR au noyau DTS CMDLINE, correspondant à chaque partition parameter.txt offset et taille mais exprimée en octets. Exemple de source:

<!-- Chinese baseline PDF p.14 -->

```text
CMDLINE: mtdparts=sfc_nor:0x00040000@0x00180000(vnvm),0x00600000@0x00200000(uboot)
```

<!-- Chinese baseline PDF p.14 -->

## 8. Foire aux questions {#8-frequently-asked-questions}

<!-- Chinese baseline PDF p.14 -->

### 8.1 Trimming de la disposition de la partition du firmware NOR {#81-trimming-the-nor-firmware-partition-layout}

<!-- Chinese baseline PDF p.14 -->

Par défaut, les mises à jour de NOR Loader placent automatiquement les images IDB, y compris leur offset de départ et plusieurs copies. Gardez ce plan si possible. Si vous changez de disposition de la partition NOR, l'exemple suivant RK3568 NOR + eMMC donne des conseils. AndroidTool firmware mise en page de partition:

<!-- Chinese baseline PDF p.15 -->

![8.1 Mise en page de la partition du firmware NOR : original anglais, page 16](/docs/rockchip-dual-storage/assets/en-p016-figure-01.webp)

*8.1 Mise en page de la partition du firmware NOR : original anglais, page 16*

<!-- Chinese baseline PDF p.15 -->

Modifier le fichier de configuration AndroidTool :

<!-- Chinese baseline PDF p.15 -->

![8.1 Mise en page de la partition du firmware NOR : original anglais, page 17](/docs/rockchip-dual-storage/assets/en-p017-figure-01.webp)

*8.1 Mise en page de la partition du firmware NOR : original anglais, page 17*

Les captures d'écran de l'outil ci-dessus proviennent du PDF anglais, dont l'interface et les commentaires de configuration restent chinois. La transcription modifiable de la capture d'écran de configuration suit; les valeurs vides sont conservées et ne sont pas recommandées par défaut:

```ini
MSC_VIDPID=
ADB_VIDPID=
MTP_VIDPID=
UVC_VIDPID=

#指定是否支持全速usb设备,当SUPPORTLOWUSB=TRUE时,增加全速usb设备支持,默认只支持高速usb设备
SUPPORTLOWUSB=true
#设置烧写固件时单次传输的数据带宽,取值在[0-6]之间,6代表1M,5代表512K,0代表16K
FORCE_DATA_BAND=
MSC_TIMEOUT=30
ROCKUSB_TIMEOUT=30
#指定启动时加载的镜像配置文件,默认为config.cfg
DEFAULT_IMAGE_CONFIG=config.cfg
#下载Image镜像后是否进行设备重启
RESET_AFTER_DOWNLOAD=TRUE
#当设置FW_NOT_CHECK=TRUE时,固件加载时不进行完整性校验
FW_NOT_CHECK=TRUE
#当设置RB_CHECK_OFF=FALSE时,固件升级时才进行回读校验
RB_CHECK_OFF=
#LBA_PARITY=TRUE时,设备端开启写后校验
LBA_PARITY=
#NorFlash单个IDBlock
NOR_SINGLE_IDB=
#当设置CLOSE_CHECK_IDB=TRUE时,不检查IDBLOCK是否会被覆盖
CLOSE_CHECK_IDB=TRUE
#自动保存配置
AUTO=true
```

<!-- Chinese baseline PDF p.15 -->

Explication :

<!-- Chinese baseline PDF p.15 -->

**1.** Changez de chargeur pour chargerToDDR pour désactiver la mise en page automatique de la BID. Ce chargeur démarre alors seulement l'outil de mise à niveau.

<!-- Chinese baseline PDF p.15 -->

**2.** SPI NOR firmware: mettre à jour la table de partition automatiquement avec le paramètre / parameter.txt, ou explicitement avec gpt / gpt.img.

<!-- Chinese baseline PDF p.15 -->

**3.** Le firmware EMMC suit le schéma EMMC à stockage unique et nécessite toujours parameter.txt pour générer sa table de partition.

<!-- Chinese baseline PDF p.15 -->

**4.** Parce que la mise en page automatique de la BID est désactivée, désactiver la vérification d'image de la BID dans l'outil de mise à niveau.

<!-- Chinese baseline PDF p.16 -->

## 9. Annexe {#9-appendix}

<!-- Chinese baseline PDF p.16 -->

### 9.1 Patch de référence RK3588s EVB1 NOR + NVMe {#91-rk3588s-evb1-nor--nvme-reference-patch}

<!-- Chinese baseline PDF p.16 -->

```text
From 89825ff12bc92ba9dd9e063e9835ecb03b732b92 Mon Sep 17 00:00:00 2001
From: Jon Lin <jon.lin@rock-chips.com>
Date: Fri, 19 Nov 2021 20:57:52 +0800
Subject: [PATCH] TEST: uboot: rk3588s-tablet&evb1: nvme

Change-Id: I332fcceb8984712a4cd3eec053f813590f4e9bbe
Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
---
arch/arm/dts/rk3588-u-boot.dtsi | 34 +++++++++++++++++++++++++++++++++
configs/rk3588_defconfig   | 12 ++++++++++++
2 files changed, 46 insertions(+)

diff --git a/arch/arm/dts/rk3588-u-boot.dtsi b/arch/arm/dts/rk3588-u-boot.dtsi
index 3fe8054aac..25ebf26873 100644
--- a/arch/arm/dts/rk3588-u-boot.dtsi
+++ b/arch/arm/dts/rk3588-u-boot.dtsi
@@ -22,6 +22,33 @@
   compatible = "rockchip,rk3588-secure-otp";
   reg = <0x0 0xfe3a0000 0x0 0x4000>;
  };
+
+ vcc12v_dcin: vcc12v-dcin {
+   u-boot,dm-pre-reloc;
+   compatible = "regulator-fixed";
+   regulator-name = "vcc12v_dcin";
+   regulator-always-on;
+   regulator-boot-on;
+   regulator-min-microvolt = <12000000>;
+   regulator-max-microvolt = <12000000>;
+ };
+
+ vcc3v3_pcie20: vcc3v3-pcie20 {
+   u-boot,dm-pre-reloc;
+   compatible = "regulator-fixed";
+   regulator-name = "vcc3v3_pcie20";
+   regulator-min-microvolt = <3300000>;
+   regulator-max-microvolt = <3300000>;
+   enable-active-high;
+   gpio = <&gpio4 RK_PB1 GPIO_ACTIVE_HIGH>;
+   startup-delay-us = <5000>;
+   vin-supply = <&vcc12v_dcin>;
+ };
+};
+
+&combphy2_psu {
+ u-boot,dm-pre-reloc;
+ status = "okay";
};
&firmware {
@@ -201,6 +228,13 @@
  u-boot,dm-spl;
};

+&pcie2x1l1 {
+ u-boot,dm-pre-reloc;
+ reset-gpios = <&gpio4 RK_PA2 GPIO_ACTIVE_HIGH>;
+ vpcie3v3-supply = <&vcc3v3_pcie20>;
+ status = "okay";
+};
+
&pinctrl {
  u-boot,dm-spl;
  /delete-node/ sdmmc;
diff --git a/configs/rk3588_defconfig b/configs/rk3588_defconfig
index f65da00444..f9fbaa145b 100644
--- a/configs/rk3588_defconfig
+++ b/configs/rk3588_defconfig
@@ -226,3 +226,15 @@ CONFIG_RK_AVB_LIBAVB_USER=y
CONFIG_OPTEE_CLIENT=y
CONFIG_OPTEE_V2=y
CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
+CONFIG_CMD_PCI=y
+CONFIG_NVME=y
+CONFIG_PCI=y
+CONFIG_DM_PCI=y
+CONFIG_DM_PCI_COMPAT=y
+CONFIG_PCIE_DW_ROCKCHIP=y
+CONFIG_PHY_ROCKCHIP_NANENG_COMBOPHY=y
+CONFIG_PHY_ROCKCHIP_SNPS_PCIE3=y
+CONFIG_DM_REGULATOR_FIXED=y
+CONFIG_ROCKCHIP_BOOTDEV="nvme 0"
+CONFIG_EMBED_KERNEL_DTB_ALWAYS=y
+CONFIG_SPL_FIT_IMAGE_KB=2560
--
2.17.1
```

<!-- Chinese baseline PDF p.17 -->

### 9.2 Patch de référence RK3568 EVB1 NOR + eMMC {#92-rk3568-evb1-nor--emmc-reference-patch}

<!-- Chinese baseline PDF p.17 -->

```text
diff --git a/configs/rk3568_defconfig b/configs/rk3568_defconfig
index d157307403..82801f3dcb 100644
--- a/configs/rk3568_defconfig
+++ b/configs/rk3568_defconfig
@@ -222,3 +222,5 @@ CONFIG_RK_AVB_LIBAVB_USER=y
CONFIG_OPTEE_CLIENT=y
CONFIG_OPTEE_V2=y
CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
+CONFIG_ROCKCHIP_EMMC_IOMUX=y
+CONFIG_ROCKCHIP_BOOTDEV="mmc 0"
```

<!-- Chinese baseline PDF p.17 -->

Remarque :

<!-- Chinese baseline PDF p.18 -->

La DTB en noyau embedded n'est pas nécessaire pour ce patch de référence.

{% endraw %}
