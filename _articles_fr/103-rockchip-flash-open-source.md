---
title: 'Solution Open-Source de Rockchip Flash Linux : Guide complet du développeur'
description: 'Solution Open-Source de Rockchip Linux Flash: Guide complet du développeur — NAND, NOR, MTD, UBIFS, JFFS2, OTA; V3.18.0.'
translation_key: 103-rockchip-flash-open-source
slug: 103-rockchip-flash-open-source
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- Flash
- NAND
- NOR
- UBIFS
- MTD
excerpt: 'Solution Open-Source de Rockchip Linux Flash: Guide complet du développeur — NAND, NOR, MTD, UBIFS, JFFS2, OTA; V3.18.0.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Basé sur le corps technique chinois de RK-KF-YF-314 V3.18.0, vérifié par la même version anglaise source. Portée : puces avec FSPI (anciennement SFC), Linux 4.4, 4.19, 5.10 et 6.1. La source décrit les implémentations propriétaires de SDK début 4.4 et la migration ultérieure vers open source; c'est le contexte historique du fournisseur, pas une garantie pour chaque BSP ArmSoM. Référence de la plate-forme uniquement : vérifier le type de carte Flash, le câblage, le chargeur, SDK/BSP et la configuration du pilote du noyau. Aucune validation matérielle ArmSoM n'a été effectuée. Cette langue utilise des chiffres originaux en anglais.

> Conflits de sources: niveau de référence chinois tel qu'approuvé. Au §5.3.1 NAND off\="partition est en octets (lignes de page, à l'exclusion de OOB), alors que le nombre est un nombre de pages hexadécimales; la source anglaise dit à la place page et octet respectivement. Vérifier l'implémentation de la commande U-Boot avant l'exécution. Pour ENV SPI NAND IDB, le chinois spécifie les blocs 1 à 3 et l'anglais 1 à 7; conservez les valeurs chinoises et vérifiez le chargeur. L'équation source 5456KB + 4KB *256 = 6456KB est incohérente; 512B/s utilisés pour une unité de secteur et SPI NAND mentionnés dans un paragraphe SPI NOR doivent également être vérifiés. Effacer, programmer et partitionr des commandes peuvent détruire des données en permanence ; aucune n'a été exécutée.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerne Linux Rockchip](https://github.com/rockchip-linux/kernel)

<!-- Chinese baseline PDF p.7 -->

## 1 Notes de solution open-source {#1-open-source-solution-notes}

### 1.1 Caractéristiques de la solution {#11-solution-features}

Confirmez les fonctionnalités d'implémentation open-source suivantes :

| Solution | Principaux types de flash pris en charge | Types d'appareils enregistrés | Principaux systèmes de fichiers pris en charge | Méthodes de programmation soutenues |
| --- | --- | --- | --- | --- |
| SLC NAND solution open-source (parallèle NAND) | SLC Nand | Dispositifs mtd, ubiblock | SquashFS ÜUBIFS | Mises à jour USB, carte SD et programmeur |
| SPI NAND solution open-source | SPI Nand | Dispositifs mtd, ubiblock | SquashFS ÜUBIFS | Mises à jour USB, carte SD et programmeur |
| SPI NOR solution open-source | IPV non plus | Dispositifs mtd, dispositifs mtdblock | SquashFS ÓJFFS2 | Mises à jour USB, carte SD et programmeur |

Principales vérifications : type de dispositif flash sélectionné et si le système de fichiers répond aux exigences.

### 1.2 NAND Flash sélection {#12-nand-flash-selection}

Les images UBIFS dépendent des spécifications de l'appareil NAND et ne peuvent être partagées entre les appareils de différentes tailles de pages ou de blocs. Les spécifications des composants NAND doivent demeurer cohérentes. Dans ce document, la NAND SLC signifie la NAND parallèle.

### 1.3 Support de la partition-extension par puce {#13-partition-extension-support-by-chip}

Comme décrit dans la Configuration de partition, le SDK RK ajoute des extensions de partitions MTD spéciales. Vérifiez le support de chaque puce :

<!-- Chinese baseline PDF p.8 -->

| Puce | Extension de partition GPT | Extension de partition ENV |
| --- | --- | --- |
| RK3308 | Y | N |
| RV1126 & RV1109 | Y | N |
| RK3568 & RK3566 | Y | N |
| RK3588 & RK3588s | Y (par défaut) | Y (facultatif) |
| RV1106/RV1103 | N | Y |
| RK3528 | Y | N |
| RK3562 | Y | N |
| RK3576 | Y | N |
| RV1106B/RV1103B | N | Y |
| RK3506 | Y | N |

### 1.4 Caractéristiques clés de l'IPF/FCS {#14-fspisfc-key-features}

Seuls les SoC utilisant le stockage open-source sont listés :

| SOC | Taux d'IO de l'IPF/FCS | Les données de l'IPF/SFC sont | Soutien ROM ContLire |
| --- | --- | --- | --- |
| RK3308 | <= 48MHz (recommandé) | x1\x4 | N |
| RV1126 & RV1109 | <= 125MHz | x1\x4 | N |
| RK3568/RK3566 | <= 150MHz, fréquences fixes OSC\50\75\100\125\150 MHz | x1\x4 | N |
| RK3588/RK3588s | <= 150MHz | x1\x4 | N |
| RV1106/RV1103 | <= 150MHz; 125MHz et 150MHz pris en charge, mais les fréquences intermédiaires ne sont pas disponibles en raison des limites du diviseur | x1\x4 | N |
| RK3528 | <= 150MHz | x1\x4 | N |
| RK3562 | <= 150MHz | x1\x4 | N |
| RK3576 | <= 133MHz; limité à 125MHz par division d'horloge | x1\x4 | Y |
| RV1106B/RV1103B | FSPI0 <= 133MHz,FSPI1 <= 125MHz | x1\x4 | Y |
| RK3506 | <= 133MHz | x1\x4 | Y |

Remarques :

<!-- Chinese baseline PDF p.9 -->

L'IP prend en charge x4 et est compatible avec x2, mais le cadre open-source ne supporte pas le double SPI. Bien que l'IP supporte des fréquences plus élevées, le SDK est généralement par défaut à un taux inférieur; 80MHz est recommandé, réglable aux limites du projet et de l'appareil. Quad SPI NAND prend en charge normalement jusqu'à 133MHz; Quad SPI NOR jusqu'à 133MHz normalement, avec certains atteignant 166MHz. Octal SPI Flash prend en charge normalement jusqu'à 200MHz. Près de la limite de l'appareil, mesurez le taux réel pour détecter l'overclocking et réduire la fréquence au besoin; en fonction des spécifications de l'appareil, le taux moyen mesuré par oscilloscope est habituellement suffisant.

### 1.5 Extensions de cloisonnement et disposition de la BID {#15-partition-extensions-and-idb-layout}

#### 1.5.1 Régimes de prolongation des cloisonnements {#151-partition-extension-schemes}

| Puce | Extension de partition GPT | Extension de partition ENV |
| --- | --- | --- |
| RK3308 | Régime par défaut (régime de compatibilité 1) | N |
| RV1126/RV1109 | Régime par défaut (régime de compatibilité 2) | N |
| RK3568/RK3566 | Schéma par défaut | N |
| RK3588/RK3588s | Schéma par défaut | N |
| RV1106/RV1103 | N | Schéma par défaut |
| RK3528 | Schéma par défaut | N |
| RK3562 | Schéma par défaut | N |
| RK3576 | Schéma par défaut | N |
| RV1106B/RV1103B | N | Schéma par défaut |
| RK3506 | Schéma par défaut | N |

Voir la section Extension de partitions GPT IDB Planification pour les changements de schéma de compatibilité.

#### 1.5.2 Mise en page de la BID pour l'extension de partitions ENV {#152-env-partition-extension-idb-layout}

| Type de stockage | idb Adresse de démarrage | Exigences relatives aux copies multiples |
| --- | --- | --- |
| SLC Nand | 256KB | Deux copies d'image requises |
| SPI Nand | 256KB | Copies d'images multiples requises |
| IPV non plus | 64KB | Deux copies d'image requises |

<!-- Chinese baseline PDF p.10 -->

#### 1.5.3 Mise en page de la BID pour l'extension de partitions GPT {#153-gpt-partition-extension-idb-layout}

| Type de stockage | idb Adresse de démarrage | Exigences relatives aux copies multiples |
| --- | --- | --- |
| SLC Nand | Taille du bloc flash (128KB ou 256KB) | L'outil doit prendre en charge deux copies; taille alignée sur la taille du bloc flash |
| SPI Nand | Taille du bloc flash (128KB ou 256KB) | L'outil doit prendre en charge deux copies; taille alignée sur la taille du bloc flash |
| IPV non plus | 64KB | L'outil doit prendre en charge deux copies; taille alignée sur 64KB |

Les outils de mise à niveau PC supportent la programmation BID double copie. Système de compatibilité 1: RK3308 SPI NOR IDB ne prend en charge qu'une seule copie; les blocs 1 à 8 de NAND SPI forment la région de la copie multi-IDB, qui peut contenir jusqu'à cinq copies. Schéma 2: RV1126/RV1109 SPI NOR IDB commence à 32KB et ne prend en charge qu'une seule copie.

## 2 Configuration du pilote de stockage {#2-storage-driver-configuration}

### 2.1 Configuration SPL et U-Boot de base {#21-basic-spl-and-u-boot-configuration}

paramètres de débrouillement :

```text
// MTD 驱动⽀持
CONFIG_MTD=y
CONFIG_CMD_MTD_BLK=y
CONFIG_SPL_MTD_SUPPORT=y
CONFIG_MTD_BLK=y
CONFIG_MTD_DEVICE=y

// spi nand 驱动⽀持
CONFIG_MTD_SPI_NAND=y
CONFIG_ROCKCHIP_SFC=y
CONFIG_SPL_SPI_FLASH_SUPPORT=y
CONFIG_SPL_SPI_SUPPORT=y

// nand 驱动⽀持
CONFIG_NAND=y
CONFIG_CMD_NAND=y
CONFIG_NAND_ROCKCHIP=y /* NandC v6 可根据 TRM NANDC->NANDC_NANDC_VER 寄存器确认，0x00000801 */
//CONFIG_NAND_ROCKCHIP_V9=y  /* NandC v9 可根据 TRM NANDC->NANDC_NANDC_VER 寄存器确认，
0x56393030, 例如：RK3326/PX30 为此版本 */
CONFIG_SPL_NAND_SUPPORT=y
CONFIG_SYS_NAND_U_BOOT_LOCATIONS=y

// spi nor 驱动⽀持
CONFIG_CMD_SF=y
CONFIG_CMD_SPI=y
CONFIG_SPI_FLASH=y
CONFIG_SF_DEFAULT_MODE=0x1
CONFIG_SF_DEFAULT_SPEED=50000000
CONFIG_SPI_FLASH_GIGADEVICE=y
CONFIG_SPI_FLASH_MACRONIX=y
CONFIG_SPI_FLASH_WINBOND=y
CONFIG_SPI_FLASH_MTD=y
CONFIG_ROCKCHIP_SFC=y
CONFIG_SPL_SPI_SUPPORT=y
CONFIG_SPL_MTD_SUPPORT=y
CONFIG_SPL_SPI_FLASH_SUPPORT=y
```

Supprimer les paramètres macro rkflash/rknand & #160;:

```text
CONFIG_RKFLASH=n
CONFIG_RKNAND=n
```

Fichiers du pilote & #160;:

```text
./drivers/mtd/nand/raw          //SLC Nand 主控驱动及协议层
./drivers/mtd/nand/spi          //SPI Nand 协议层
./drivers/spi/rockchip_sfc.c    //SPI Flash 主控驱动
./drivers/mtd/spi               //SPI Nor 协议层
```

Pour SPI NOR, consultez drivers/mtd/spi/spi-nor-ids.c; la source appelle les appareils pris en charge SPI NAND ici, une apparente incohérence terminologique conservée pour examen. Pour Winbound SPI NAND, consultez drivers/mtd/nand/spi/winbond.c; d'autres appareils sont dans le même répertoire. Correspondre à la source par un identifiant flash ou un marquage du colis.

### 2.2 Configuration du noyau de base {#22-basic-kernel-configuration}

#### 2.2.1 NAND DE LA CLASSE {#221-slc-nand}

Aperçu du cadre:

| Solution | Principaux types de flash pris en charge | pilote de contrôleur | Cadre Flash |
| --- | --- | --- | --- |
| SLC NAND solution open-source | SLC Nand | drivers/mtd/nand/raw | drivers/mtd/nand/raw |

paramètres de débrouillement :

<!-- Chinese baseline PDF p.12 -->

```text
CONFIG_RK_NANDC_NAND=n   /* 不兼容 */
CONFIG_MTD_NAND_ROCKCHIP_V6=y /* NandC v6 可根据 TRM NANDC->NANDC_NANDC_VER 寄存器确认，
0x00000801 */
# CONFIG_MTD_NAND_ROCKCHIP_V9=y /* NandC v9 可根据 TRM NANDC->NANDC_NANDC_VER 寄存器确认，
0x56393030 */
CONFIG_MTD_CMDLINE_PARTS=y
```

#### 2.2.2 SPI NOR/NAND {#222-spi-nornand}

##### 2.2.2.1 Linux 4.19 et précédents {#2221-linux-419-and-earlier}

Aperçu du cadre:

| Solution | Principaux types de flash pris en charge | pilote de contrôleur | Cadre Flash |
| --- | --- | --- | --- |
| SPI NAND solution open-source | SPI Nand | pilotes/rkflash | pilotes/rkflash |
| SPI NOR solution open-source | IPV non plus | pilotes/rkflash | pilotes/rkflash |

paramètres de débrouillement :

```text
CONFIG_RK_FLASH=y

CONFIG_RK_SFC_NAND=y     /* SPI Nand flash */
CONFIG_RK_SFC_NAND_MTD=y /* SPI Nand flash 及其分区注册为 mtd 设备，不选中则注册为普通 block 设备
（rkflash0pn） */
CONFIG_RK_SFC_NOR=y      /* SPI Nor flash */
CONFIG_RK_SFC_NOR_MTD=y  /* SPI Nor flash 及其分区注册为 mtd 设备，不选中则注册为普通 block 设备
（rkflash0pn） */
CONFIG_MTD_CMDLINE_PARTS=y
```

Paramètres DTS & #160;:

```text
&sfc {
    assigned-clocks = <&cru SCLK_SFC>; # 选择 dtsi sfc 设备节点中的 clk_sfc 对应时钟源修改 IO 速率
    assigned-clock-rates = <100000000>;
    status = "okay";
};
```

##### 2.2.2.2 Linux 5.10 et suivants {#2222-linux-510-and-later}

Aperçu du cadre:

<!-- Chinese baseline PDF p.13 -->

| Solution | Principaux types de flash pris en charge | pilote de contrôleur | Cadre Flash |
| --- | --- | --- | --- |
| SPI NAND solution open-source | SPI Nand | drivers/spi/spi-rockchip-sfc.c | pilotes/mtd/nand/spi |
| SPI NOR solution open-source | IPV non plus | drivers/spi/spi-rockchip-sfc.c | pilotes/mtd/spi-nor |

Pour Winbound SPI NOR, les périphériques pris en charge sont listés dans drivers/mtd/spi-nor/winbond.c; d'autres fournisseurs sont dans le même répertoire. Pour Winbound SPI NAND, utilisez drivers/mtd/nand/spi/winbond.c et les fichiers du même répertoire pour d'autres périphériques. Correspondez à l'ID flash ou au marquage de paquet. Le logiciel identifie le périphérique par l'ID flash. Lorsque sa configuration source et la largeur de bus DTS de contrôleur sont quad/octal, le pilote sélectionne les transferts quad/octal. paramètres de décofig:

```text
CONFIG_SPI_ROCKCHIP_SFC=y
CONFIG_MTD_SPI_NAND=y
CONFIG_MTD_SPI_NOR=y
```

Paramètres DTS & #160;:

```text
&fspi { # 旧平台节点命名为 sfc
    sfc-cs-gpios = <&gpio4 RK_PB0 GPIO_ACTIVE_LOW>, <&gpio4 RK_PA5 GPIO_ACTIVE_LOW>; # 扩展 gpio 为 CSN
    status = "okay";

    flash@0 {
        compatible = "spi-nand";    # compatible = "jedec,spi-nor"; for spinor
        reg = <0>;
        spi-max-frequency = <75000000>; # 修改 IO 速率
        spi-rx-bus-width = <4>;         # 阅读 "芯⽚ FSPI/SFC 关键特性" 确认⽀持的线宽
        spi-tx-bus-width = <1>;         # 阅读 "芯⽚ FSPI/SFC 关键特性" 确认⽀持的线宽，x4 软件⾃动降级为兼容性更好的 x1 传输
    };
};
```

### 2.3 Configuration des cloisonnements {#23-partition-configuration}

#### 2.3.1 Bases de la partition MTD {#231-mtd-partition-basics}

La solution flash open-source enregistre le stockage sous forme de périphériques MTD et analyse les informations standard de partition mtd. En amont, elle définit normalement mtdparts dans le noyau DTS cmdline.

<!-- Chinese baseline PDF p.14 -->

#### 2.3.2 Extension de partition GPT {#232-gpt-partition-extension}

Certains SDK RK analysent GPT en U-Boot, génèrent des informations MTD mtdparts et les transmettent au noyau par cmdline. Vérifiez le support de la puce sous la section partition-extension correspondante. La conversion GPT-to-mtdparts est implémentée dans u-boot/drivers/mtd_blk.c. GPT est configuré à travers un fichier de paramètres similaire à la partition MTD, avec quatre différences :

1. Définissez TYPE à GPT.

2. Ne définissez pas de partition de paramètres; si elle est définie, elle n'est pas utilisée.

3. Ajouter le mot-clé de croissance à la dernière partition.

4. MTD ne nécessite pas d'UUID roofs.

```text
FIRMWARE_VER:8.1
MACHINE_MODEL:RK3326
MACHINE_ID:007
MANUFACTURER: RK3326
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 3326
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT
CMDLINE:mtdparts=rk29xxnand:0x00002000@0x00004000 (uboot),0x00002000@0x00006000(trust),0x00002000@0x00008000 (misc),0x00008000@0x0000a000 (resource),0x00010000@0x00012000(kernel),0x00010000@0x00022000 (boot),0x00020000@0x00032000 (recovery),0x00038000@0x00052000(backup),0x00002000@0x0008a000 (security),0x000c0000@0x0008c000(cache),0x00300000@0x0014c000 (system),0x00008000@0x0044c000(metadata),0x000c0000@0x00454000 (vendor),0x00040000@0x00514000 (oem),0x00000400@0x00554000(frp),-@0x00554400 (userdata:grow)
```

Séquence de mise à niveau GPT partition-table:

1. Lire les définitions de partitions à partir du paramètre.

2. Obtenir la capacité de stockage de Loader.

3. Ajustez la taille finale de la partition et créez le fichier GPT.

4. Programmez la table aux adresses de stockage 0 et -33 (fin).

5. Le fichier de paramètres lui-même n'est pas écrit au stockage.

#### 2.3.3 Extension de la partition ENV {#233-env-partition-extension}

Certains SDK RK supportent une partition ENV avec des variables d'environnement U-Boot standard transmises au noyau par cmdline. Vérifiez le support de la puce dans la section partition-extension. Créer des images ENV en utilisant ./tools/mkenvimage sous U-Boot, avec un fichier de configuration personnalisé tel que env.txt:

<!-- Chinese baseline PDF p.15 -->

```text
mtdparts=spi-nand0:256K(env),256K@256K(idblock),4M(uboot),8M(boot),72M(rootfs),32M(userdata),-(media)
sys_bootargs=ubi.mtd=4 root=ubi0:rootfs rootfstype=ubifs
```

Exemple SPI NAND : ./tools/mkenvimage -s 0x40000 -p 0x0 -o env.img env_.txt. Exemple SPI NOR : ./tools/mkenvimage -s 0x10000 -p 0x0 -o env.img env.txt. Set sys_bootargs selon le SDK réel et son manuel de développement.

#### 2.3.4 Planification de la partition NAND {#234-nand-partition-planning}

Réserve 3–4 blocs flash par partition SLC/SPI NAND pour le remplacement des blocs défectueux, en particulier U-Boot. Au-dessus de 10MB, augmenter la réserve en utilisant 4 + nombre de blocs de partition * 1%; pour les blocs 128KB et une partition 16MB oem (128 blocs), considérer 5. Alignez la partition commence à flasher la taille du bloc. Réservez les quatre derniers blocs globalement pour la table de mauvais blocs; les exclure de la dernière partition utilisateur. En les incluant, on crée quatre blocs défectueux marqués délibérément et on réduit la capacité utilisable de quatre blocs. Une image beaucoup plus petite peut encore fonctionner, mais l'inclusion de la zone de table reste découragée.

### 2.4 Stockage des fournisseurs {#24-vendor-storage}

Fournisseur Stockage stocke de petites données non sécurisées telles que SN/MAC. Définissez vnvm après IDB et avant uboot, de préférence quatre blocs flash: SPI NOR 256KB, SPI NAND 1MB (128KB/256KB compatible). parameter.txt exemples: NOR 0x00000200@0x00000800(vnvm), NAND 0x00000800@0x00001800(vnvm). env.txt: NOR 256K@1M(vnvm), NAND 1M@3M(vnvm). U-Boot l'autorise avec CONFIG_MTD_BLK = y; implémentation arch/arm/mach-rockchip/vendor.c, interface ./arch/arm/include/asm/arch-rockchip/vendor.h. Le noyau utilise CONFIG_ROCKCHIP_MTD_VENDOR_STORAGE=y, drivers/soc/rockchip/mtd_vendor_storage.c et ./include/linux/soc/rockchip/rk_vendor_storage.h.

<!-- Chinese baseline PDF p.16 -->

Les outils PC, les outils de production et les interfaces userspace du noyau sont pris en charge ; voir Rockchip_Application_Notes_Storage_CN.pdf.

## 3 Solutions personnalisées {#3-customized-solutions}

### 3.1 Démarrage du tonnerre avec mode de lecture continue SPI NAND {#31-thunder-boot-with-spi-nand-continuous-read-mode}

Certaines familles SPI NAND supportent la lecture continue sans limites de taille de page, augmentant potentiellement les charges de travail spécifiques de 20MB/s à environ 50MB/s. RK intègre ceci dans Thunder Boot: ROM charge par lecture continue sur les SoC supportés (voir Rom ContRead support sous les fonctionnalités FSPI/SFC); SPL utilise également la lecture continue. usbplug remplace les blocs défectueux pendant la programmation, permettant des lectures continues rapides de ramdisk sans vérifier les résultats ECC avant la décompression. D'autres étapes utilisent Buffer Read conventionnelle parce que les petits accès au système de fichiers ne bénéficient pas. Les coûts sont plus élevés. Réserve bbm_reserved à la fin du flash pour la cartographie des blocs défectueux. Pour 1Gbit: blocs [0000 999] user/scan; [1000 1019] user/replay/bbm_reserved; [102 1023] reserved/RK bbt. Pour 2Gbit: [0000,2003] user/scan; [2004,2043] user/replay/bbm_reserved; [2044,2047] reserved/RK bbt. Pour 4Gbit: [0000,4011] user/scan; [4012,4091] user/replay/bbm_reserved; [4092,4095] reserved/RK bbt. Le remorquage complet des appareils doit se produire en prétraitement, de sorte que le pré-brûlage du programmeur n'est pas supporté. Pour les ROM pris en charge, sélectionnez la configuration d'emballage rkbin chargeur qui termine _CONT_TB.ini.

<!-- Chinese baseline PDF p.17 -->

Activer CONFIG_SPI_NAND_CONT_READ dans SPL/U-Boot. Dans le noyau, activer le noeud rockchip, thunder-boot-sfc et CONFIG_ROCKCHIP_THUNDER_BOOT_SFC.

### 3.2 Solution logicielle SPI NOR AUTO_MERGE {#32-spi-nor-auto_merge-software-solution}

#### 3.2.1 Introduction {#321-introduction}

RK SDK prend en charge des SPI NOR supplémentaires via cs-gpio, mais les appareils fonctionnent de manière indépendante : le programme d'outils PC CS0 seulement, et SPL/U-Boot/Linux gère CS0/CS1 séparément. AUTO_MERGE combine deux SPI NOR en un seul appareil virtuel double capacité pour les outils PC et SPL/U-Boot/Linux. Les deux puces doivent être le même modèle. Le matériel monopuce reste compatible, mais la broche CS1N GPIO émet des signaux de sondage pendant le démarrage. Dans les projets de démarrage rapide, le logiciel de préchargement tel que le ramdisk ne doit pas s'étendre sur les appareils. usbplug_auto_merge est open source et construit à partir de U-Boot, mais supporte uniquement le téléchargement USB; UART nécessite un usbplug.bin à source fermée reconstruit pour le CS1 GPIO.

```text
spi: rockchip_sfc: Support auto_merge

Change-Id: I4416b004d315f2f5689312b1eb53e36fce7f6bbf
Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

Vérifier le patch du noyau suivant:

```text
spi: rockchip-sfc: Support sfc-cs-gpio

Change-Id: I24bfbf39ed7bea0596f299d3413159c7e2038ba8
Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese baseline PDF p.18 -->

#### 3.2.2 Configuration de base {#322-basic-configuration}

Exemple de configuration complet de rv1103b : paramètres U-Boot DTS.

```text
&gpio1 {
+   u-boot,dm-spl;
    status = "okay";
};

&gpio2 {
+   u-boot,dm-spl;
    status = "okay";
};

&sfc {
+   sfc-cs-gpios= <&gpio1 RK_PA5 GPIO_ACTIVE_LOW>, <&gpio2 RK_PA6 GPIO_ACTIVE_LOW>;
    u-boot,dm-spl;
    status = "okay";

@@ -104,6 +105,7 @@
        spi-tx-bus-width = <1>;
        spi-rx-bus-width = <4>;
        spi-max-frequency = <80000000>;
+       status = "disabled";
    };
```

Paramètres U-Boot CS0/CS1 GPIO IMMUX.

```text
diff --git a/arch/arm/mach-rockchip/rv1103b/rv1103b.c b/arch/arm/mach-rockchip/rv1103b/rv1103b.c
index 7353528afdd..8e30240076e 100644
--- a/arch/arm/mach-rockchip/rv1103b/rv1103b.c
+++ b/arch/arm/mach-rockchip/rv1103b/rv1103b.c
@@ -252,9 +252,9 @@ int arch_cpu_init(void)
        writel(0x00000000, USBPHY_APB_BASE + USBPHY_FSLS_DIFF_RECEIVER);

+#ifdef CONFIG_SPI_FLASH_AUTO_MERGE
+       /* gpio1a5/gpio2a6 cs-gpio */
+       writel(0x00F00000, GPIO1_IOC_BASE + GPIO1A_IOMUX_SEL_1_0);
+       writel(0x0F000000, GPIO2_IOC_BASE + GPIO2A_IOMUX_SEL_1_1);
+#endif
 #endif
```

Paramètres de désconfig U-Boot.

```text
CONFIG_SPI_FLASH_AUTO_MERGE=y
CONFIG_SPL_GPIO_SUPPORT=y
```

Paramètres de la DTS du noyau.

<!-- Chinese baseline PDF p.19 -->

```text
&fspi0 {
    sfc-cs-gpios = <&gpio1 RK_PA5 GPIO_ACTIVE_LOW>, <&gpio1 RK_PA6 GPIO_ACTIVE_LOW>;
    pinctrl-names = "default";
    pinctrl-0 = <&fspi_cs0n &fspi_cs1n>;
    status = "okay";

    flash@0 {
        compatible = "jedec,spi-nor";
        reg = <0>;
        spi-max-frequency = <75000000>;
        spi-rx-bus-width = <4>;
        spi-tx-bus-width = <1>;
    };
};

&pinctrl {
    fspi {
        fspi_cs0n: fspi-cs0n {
            rockchip,pins = <1 RK_PA5 RK_FUNC_GPIO &pcfg_pull_up>;
        };
        fspi_cs1n: fspi-cs1n {
            rockchip,pins = <1 RK_PA6 RK_FUNC_GPIO &pcfg_pull_up>;
        };
    };
};
```

Paramètres de désactivation du noyau.

```text
CONFIG_MTD_SPI_NOR_AUTO_MERGE=y
```

#### 3.2.3 Mise à jour USBPLUG {#323-usbplug-update}

usbplug.bin C'est le firmware de programmation de démarrage Rockchip. Pour auto_merge utiliser la recommandation CS1 GPIO et la valeur par défaut usbplug_auto_merge version dans le répertoire source U-Boot:

```text
./make.sh rv1103b-usbplug
cp u-boot.bin ./../rkbin/bin/rv11/rv1103b_usbplug_*.bin
./make.sh loader
```

Par défaut, les paramètres de CS1 GPIO pour le firmware usbplug_auto_merge sélectionné:

| Puce | CS1 GPIO |
| --- | --- |
| RV1103B | GPIO2_A6 |

<!-- Chinese baseline PDF p.20 -->

#### 3.2.4 Essais fonctionnels {#324-functional-testing}

Test de stress avec rockchip_test flash_stresstest : ajoutez une partition de données utilisateur 20MB en utilisant JFFS2, couvrant les périphériques SPI NOR.

## 4 Programmation avec des outils PC {#4-programming-with-pc-tools}

### 4.1 Programmation PC: Extension de partition GPT {#41-pc-programming-gpt-partition-extension}

Nécessite AndroidTools V2.7.8 ou plus tard et upgrade_tools V1.5.6 ou plus tard. NAND PC programming copie la BID en blocs 1 à 7 : la première 1MB de 2KB-page flash, ou 2MB de 4KB-page flash, détient GPT et IDB. La programmation NOR fait deux copies de la BID : la première à 64KB, la seconde immédiatement après avec l'alignement de taille 64KB. Après avoir modifié GPT pendant le développement, mettre à niveau en mode Maskrom pour éviter les problèmes de montage UBIFS. Outils reconnaissent les images UBIFS, effacer la partition cible et le programmer (la source anglaise complète la phrase tronquée chinoise).

### 4.2 Programmation PC: extension de partition ENV {#42-pc-programming-env-partition-extension}

Utilisez SocToolKit, disponible pour Windows et Linux, avec un outil de production correspondant.

## 5 OTA {#5-ota}

### 5.1 Notes en matière de qualité de l'air {#51-ota-notes}

Démonter le système de fichiers UBIFS cible avant la mise à jour en ligne. Pour les appareils MTD utilisant des informations de partition de paramètres, ajouter des partitions gpt/idb à parameter.txt si GPT et BID doivent être mis à jour:

<!-- Chinese baseline PDF p.21 -->

128KB-block NAND: 0x00000100@0x00000000(gpt), 0x00000700@0x00000100(idb). 256KB-block NAND: 0x00000200@0x00000000(gpt),0x00000e00@0x00000200(idb). SPI NOR: 0x00000080@0x00000000(gpt),0x00000780@0x00000080(idb).

### 5.2 Sources d'images {#52-image-sources}

OTA prend en charge les images pré-créées uniquement ; voir la création d'images dans le chapitre du programmeur flash.

### 5.3 Mises à jour de partitions MTD en ligne depuis la ligne de commande {#53-online-mtd-partition-updates-from-the-command-line}

Pour UBIFS dans une partition MTD, utilisez plutôt le chapitre de mise à jour UBIFS basé sur le shell. Cette procédure MTD concerne les partitions de firmware en lecture seule sans système de fichiers, comme IDB, U-Boot et noyau.

#### 5.3.1 NAND SLC en U-Boot {#531-slc-nand-in-u-boot}

Informations:

```text
nand info
```

net effacer :

```text
nand erase off size
```

hors et taille: bloc-size aligné, octets, hexadécimal seulement, à l'exclusion de OOB. Pour les données 128KB plus 8KB OOB, utilisez 128KB. nand write:

```text
nand write.raw[.noverify] - addr off|partition [count]
```

addr: hexadecimal memory address. off\-.Partition: page alignée, octets, hexadecimal, à l'exclusion de OOB (128KB data + 8KB OOB compte comme 128KB). count: pages, hexadecimal; inclure OOB dans la taille de l'image, p.ex. 0x800 data + 0x80 OOB donne le nombre = file_size / 0x880. La vérification par lecture écrite est activée par défaut. nand read:

```text
nand read.raw - addr off|partition [count]
```

<!-- Chinese baseline PDF p.22 -->

addr: hexadecimal memory address. off\-.Partition: page alignée, octets, hexadecimal, à l'exclusion de OOB (128KB data + 8KB OOB compte comme 128KB). count: pages, hexadecimal; inclure OOB dans la taille de l'image, p.ex. 0x800 data + 0x80 OOB donne le nombre = file_size / 0x880.

```text
tftp 0x4000000 rootfs.img
nand erase 0x600000 0x200000                        /* 升级分区时先擦除整个分区 */
nand write.raw 0x4000000 0x600000 0x1000
```

#### 5.3.2 NAND SLC dans le noyau {#532-slc-nand-in-the-kernel}

flash_erase:

```text
flash_erase       /* 例如: flash_erase /dev/mtd1 0 0 */
```

- Non, c'est pas vrai.

```text
nanddump -o -n --bb=skipbad /dev/mtd3 -f /userdata/boot_read.img
```

--bb=skipbad: sauter les mauvais blocs; -o: lire les données OOB; -n: lire sans ECC. nandwrite:

```text
nandwrite -o -n -p /dev/mtd3 /rockchip_test/rockchip_test.sh
```

-o: l'entrée comprend OOB; -n: écrire sans CCE. Séquence de mise à jour recommandée pour la partition :

```text
flash_erase /dev/mtd4 0 0                       /* 升级分区时先擦除整个分区 */
nandwrite -o -n -p /dev/mtd4 /userdata/boot.img
sync
nanddump -o -n --bb=skipbad /dev/mtd4 -f /userdata/boot_read.img -l 0xXXXX
md5sum /userdata/boot_read.img ...              /* 建议添加校验 */
```

<!-- Chinese baseline PDF p.23 -->

#### 5.3.3 NAND SPI en U-Boot {#533-spi-nand-in-u-boot}

SPI NAND ne peut pas utiliser les commandes nand. Utilisez cmd/mtd.c, qui saute toujours les mauvais blocs. mtd effacer:

```text
mtd erase <name> <off> <size>
```

nom: spi-nand0 pour le périphérique SPI NAND MTD. off et taille: bloc-size aligné, en octets, hexadécimal seulement. mtd écrire:

```text
mtd write <name> <addr> <off> <size>
```

nom: spi-nand0. addr: adresse mémoire, hexadécimal seulement. off et taille: page-size alignée, en octets, hexadécimal seulement. mtd lire:

```text
mtd read <name> <addr> <off> <size>
```

nom: spi-nand0. addr: adresse mémoire, hexadécimal seulement. off et taille: page-size alignée, en octets, hexadécimal seulement.

```text
tftp 0x4000000 rootfs.img
mtd erase spi-nand0 0x600000 0x200000                       /* 升级分区时先擦除整个分区 */
mtd write spi-nand0 0x4000000 0x600000 0x200000
```

#### 5.3.4 NAND SPI dans le noyau {#534-spi-nand-in-the-kernel}

flash_erase:

```text
flash_erase       /* 例如: flash_erase /dev/mtd1 0 0 */
```

- Non, c'est pas vrai.

```text
nanddump --bb=skipbad /dev/mtd3 -f /userdata/boot_read.img
```

<!-- Chinese baseline PDF p.24 -->

--bb=skipbad: sautez les mauvais blocs. nandwrite:

```text
nandwrite -p /dev/mtd3 /rockchip_test/rockchip_test.sh
```

Séquence de mise à jour recommandée pour la partition :

```text
flash_erase /dev/mtd4 0 0                       /* 升级分区时先擦除整个分区 */
nandwrite -p /dev/mtd4 /userdata/boot.img
sync
nanddump --bb=skipbad /dev/mtd3 /userdata/boot_read.img -l 0xXXXX
md5sum /userdata/boot_read.img ...              /* 建议添加校验 */
```

#### 5.3.5 SPI NOR en U-Boot {#535-spi-nor-in-u-boot}

Utilisez l'interface MTD; cmd/sf.c est une alternative. mtd effacer:

```text
mtd erase <name> <off> <size>
```

nom: no0 pour SPI NOR MTD. off et taille: secteur aligné (4KB par secteur), en octets, hexadécimal seulement. mtd écrire:

```text
mtd write <name> <addr> <off> <size>
```

nom: no0. addr: adresse mémoire, hexadécimal seulement. off et taille: alignement d'octets minimum, unités d'octets, hexadécimal seulement. mtd lire:

```text
mtd read <name> <addr> <off> <size>
```

nom: no0. addr: adresse mémoire, hexadécimal seulement. off et taille: alignement d'octets minimum, unités d'octets, hexadécimal seulement.

<!-- Chinese baseline PDF p.25 -->

```text
tftp 0x4000000 rootfs.img
mtd erase nor0 0x600000 0x200000                        /* 升级分区时先擦除整个分区 */
mtd write nor0 0x4000000 0x600000 0x200000
```

#### 5.3.6 SPI NOR dans le noyau {#536-spi-nor-in-the-kernel}

Utilisez l'interface mtd_debug.

### 5.4 Mises à jour de la partition d'images UBIFS en ligne depuis la ligne de commande {#54-online-ubifs-image-partition-updates-from-the-command-line}

Voir UBIFS Filesystem → UBIFS OTA.

### 5.5 Mises à jour de partition MTD par les interfaces de fonction {#55-mtd-partition-updates-through-function-interfaces}

Pour les images MTD utilisant UBIFS, suivez le chapitre shell UBIFS-update ; ces opérations MTD brutes ciblent les partitions de fichiers sans système de fichiers IDB/U-Boot/kernel. U-Boot: utilisez des API de lecture/écriture/effacement mal-block-aware dans drivers/mtd/nand/raw/nand_util.c - Oui. Pour les petits écrits complets (recommandé ci-dessous) 2KB par puissance-on), considérer les interfaces RK MTD-to-bloc dans drivers/mtd/mtd_blk.c - Oui. Chaque écriture efface le bloc flash correspondant, quelle que soit la taille de la requête; les écritures fréquemment fragmentées réduisent la durée de vie du flash. Amandes: consulter les outils mtd./ miscutils/nandwrite.c et ./ miscutils/flash_eraseall.c et utiliser des API mal connues. Espace utilisateur : utilisez les mêmes exemples avec les commandes MTD ioctl listées dans include/uapi/mtd/mtd-abi.h - Oui. Lire les retours : 0 signifie données valides/ECC OK; -EUCLEAN signifie données valides avec ECC à capacité de correction maximale, envisager rafraîchissement par lecture/effacement/réécriture; -EBADMSG signifie mauvaises données/ECC défaillance; -EIO et autres erreurs indiquent des données invalides et le contrôleur ou d'autres défaillances de traitement. La gestion courante de la valeur de retour est la suivante:

<!-- Chinese baseline PDF p.26 -->

```text
ret = mtd_read(mtd, from, len, &retlen, data);
if (ret < 0 && ret != -EUCLEAN) {
    return ret;
}
```

## 6 Systèmes de fichiers {#6-filesystems}

### 6.1 Système de fichiers UBIFS {#61-ubifs-filesystem}

#### 6.1.1 Présentation {#611-introduction}

UBIFS signifie système de fichiers d'images non triés, couramment utilisé sur NAND brut comme successeur de JFFS2. La source dit UBIFS gère les interactions avec MTD via le sous-système UBIFS.

#### 6.1.2 Configuration {#612-configuration}

Soutien au noyau:

```text
CONFIG_MTD_UBI=y
CONFIG_UBIFS_FS=y
CONFIG_UBIFS_FS_ADVANCED_COMPR=y
CONFIG_UBIFS_FS_LZO=y /* 建议选⽤ lzo 压缩 */
```

#### 6.1.3 Création et montage d'images {#613-image-creation-and-mounting}

##### 6.1.3.1 Création d'images hors ligne {#6131-offline-image-creation}

Description détaillée de la commande :

```text
Usage: mkfs.ubifs [OPTIONS] target
Make a UBIFS file system image from an existing directory tree
Examples:
Build file system from directory /opt/img, writting the result in the ubifs.img file
        mkfs.ubifs -m 512 -e 128KiB -c 100 -r /opt/img ubifs.img
The same, but writting directly to an UBIFS volume
        mkfs.ubifs -r /opt/img/dev/ubi0_0
Creating an empty UBIFS filesystem on an UBIFS volume
        mkfs.ubifs/dev/ubi0_0
Options:
-r, -d, --root=DIR         build file system from directory DIR, 待制作的⽂件系统⽬录
-m, --min-io-size=SIZE     minimum I/O unit size，最⼩输⼊输出⼤⼩, NAND FLASH 的最⼩读写单元，⼀
般为 page size，有 4096 或 2048
-e, --leb-size=SIZE        logical erase block size 逻辑可擦出块⼤⼩，为 block size-2x (page
size)，如 block_size 256KB page_size 2KB 应设置 -e 258048，如 block_size 128KB page_size 2KB 应
设置 -e 126976
-c, --max-leb-cnt=COUNT    maximum logical erase block count 最⼤逻辑可擦出块数⽬，autoresize 时
⽂件系统的的上限
-o, --output=FILE          output to FILE 输出⽂件名
-j, --jrn-size=SIZE        journal size
-R, --reserved=SIZE        how much space should be reserved for the super-user
-x, --compr=TYPE           compression type - "lzo", "favor_lzo", "zlib" or "none" (default:
"lzo")
-X, --favor-percent        may only be used with favor LZO compression and defines how many
percent better zlib should compress to make mkfs.ubifs use zlib instead of LZO (default 20%)
-f, --fanout=NUM           fanout NUM (default: 8)
-F, --space-fixup          file-system free space has to be fixed up on first mount(requires
kernel version 3.0 or greater),如果是通过 u-boot 烧写需要使能此功能。
-k, --keyhash=TYPE         key hash type - "r5" or "test" (default: "r5")
-p, --orph-lebs=COUNT      count of erase blocks for orphans (default: 1)
-D, --devtable=FILE        use device table FILE
-U, --SquashFS-uids        SquashFS owners making all files owned by root
-l, --log-lebs=COUNT       count of erase blocks for the log (used only for debugging)
-v, --verbose              verbose operation
-V, --version              display version information
-g, --debug=LEVEL          display debug information (0 - none, 1 - statistics, 2 - files, 3
- more details)
-h, --help                 display this help text
```

Procédure:

1. Créer l'image UBIFS ; normalement, seuls les paramètres suivants nécessitent une configuration.

```text
mkfs.ubifs -F -d rootfs_dir -e real_value -c real_value -m real_value -v -o rootfs.ubifs
```

2. Convertir en format de programmation flash.

```text
ubinize -o ubi.img -m 2048 -p 128KiB ubinize.cfg
```

-p: taille du bloc. -m: unité de lecture/écriture minimale NAND, généralement taille de page. -o: sortie ubi.img. ubinize.cfg paramètres:

```text
[ubifs-volumn]
mode=ubi
image=rootfs.ubifs
vol_id=0
vol_type=dynamic
vol_alignment=1
vol_name=ubifs
vol_flags=autoresize
```

<!-- Chinese baseline PDF p.28 -->

mode=ubi est obligatoire; d'autres valeurs sont réservées pour une utilisation future. image=out/rootfs.ubifs est le fichier d'entrée. vol_id=0 distingue les volumes dans une image UBI multivolume. vol_type=dynamic signifie read/write; static est en lecture seule. vol_name=ubifs nomme le volume. vol_flags=autosize permet l'expansion. Exemple: pages 2KB, 64 pages/bloc, blocs 128KB et partition 64MB:

```text
mkfs.ubifs -F -d /path-to-it/buildroot/output/rockchip_rv1126_rv1109_spi_nand/target -e 0x1f000 -c 0x200 -m 0x800 -v -o rootfs.ubifs
ubinize -o ubi.img -m 2048 -p 128KiB ubinize.cfg
```

Pages 2KB, 128 pages/bloc, blocs 256KB, partition 64MB:

```text
mkfs.ubifs -F -d /path-to-it/buildroot/output/rockchip_rv1126_rv1109_spi_nand/target -e 0x3f000 -c 0x100 -m 0x800 -v -o rootfs.ubifs
ubinize -o ubi.img -m 2048 -p 256KiB ubinize.cfg
```

Pages 4KB, 64 pages/bloc, blocs 256KB, partition 64MB :

```text
mkfs.ubifs -F -d /path-to-it/buildroot/output/rockchip_rv1126_rv1109_spi_nand/target -e 0x3e000 -c 0x100 -m 0x1000 -v -o rootfs.ubifs
ubinize -o ubi.img -m 0x1000 -p 256KiB ubinize.cfg
```

Exemple de multivolume : pages 2KB, 64 pages/bloc, blocs 128KB; combiner les données utilisateur 8MB et 8MB dans une partition multivolume.

```text
mkfs.ubifs -F -d oem -e 0x1f000 -c 0x40 -m 0x800 -v -o oem.ubifs
mkfs.ubifs -F -d userdata -e 0x1f000 -c 0x40 -m 0x800 -v -o userdata.ubifs
ubinize -o oem_userdata.img -p 0x20000 -m 2048 -s 2048 -v ubinize_oem_userdata.cfg
```

Définir ubinize_oem_userdata.cfg comme suit:

```text
[oem-volume]
mode=ubi
image=oem.ubifs
vol_id=0
vol_size=8MiB
vol_type=dynamic
vol_name=oem

[userdata-volume]
mode=ubi
image=userdata.ubifs
vol_id=1
vol_size=8MiB
vol_type=dynamic
vol_name=userdata
vol_flags=autoresize
```

Monter les cloisons :

```text
ubiattach /dev/ubi_ctrl -m 4 -d 4 -b 5
mount -t ubifs /dev/ubi4_0 /oem
mount -t ubifs /dev/ubi4_1 /uesrdata
```

Les volumes individuels ne peuvent pas être simplement mis à jour indépendamment en utilisant des interfaces directes de lecture/écriture flash. Les exigences de l'OTA et la fréquence de mise à jour des volumes partageant une image devraient donc être similaires.

##### 6.1.3.2 Formatage de partitions de bas niveau en ligne dans le noyau {#6132-online-low-level-partition-formatting-in-the-kernel}

```text
umount userdata/
ubidetach -m 4
ubiformat -y /dev/mtd4
ubiattach /dev/ubi_ctrl -m 4 -d 4
ubimkvol /dev/ubi4 -N userdata -m                        # -N 指定卷名，-m 将分区设备 autorisize 可动态调整到最⼤
mount -t ubifs /dev/ubi4_0 /userdata
```

##### 6.1.3.3 Montage UBIFS par commande {#6133-mounting-ubifs-by-command}

Joindre le dispositif MTD à l'UBI:

```text
ubiattach /dev/ubi_ctrl -m 4 -d 4
```

-m: numéro de partition MTD. -d: numéro UBI résultant, de préférence correspondant à MTD. -b/-max-beb-per1024: nombre maximal de mauvais effacements attendus par 1024; note:

1. Si elle est omise, la valeur par défaut est 20.

2. Avec une image préconstruite: blocs flash de rechange de partition &lt; réel --max-beb-per1024 &lt; configuré --max-beb-per1024. La valeur réelle peut être plus petite.

3. Créer une partition UBI vide par commande donne la valeur configurée comme valeur réelle.

4. Par défaut, SDK peut être réglé à 10; les SDK plus anciens peuvent ne pas le définir.

5. Pour optimiser l'utilisation de l'espace, utilisez 4 + nombre de blocs de partition * 1%; p.ex. blocs 128KB et 16MB oem (128 blocs), considérez 5.

```text
mount -t ubifs /dev/ubi4_0 /oem
```

<!-- Chinese baseline PDF p.30 -->

##### 6.1.3.4 Montage automatique UBIFS {#6134-automatic-ubifs-mounting}

```text
ubi.mtd=4 root=ubi0:rootfs rootfstype=ubifs
```

##### 6.1.3.5 Frais généraux de la partition UBI {#6135-ubi-partition-overhead}

La capacité UBI installée utilisable est plus petite que la partition en raison des métadonnées UBIFS et des remplacements réservés de blocs défectueux. Calcul exact:

```text
UBI overhead = (B + 4) * SP + 0 * (P - B - 4) /* 该空间⽤⼾⽆法获取 */
P - MTD 设备上物理除块的总数
SP - 物理擦除块⼤⼩,通常为 128KB 或 256KB
SL - 逻辑擦除块，即 mkfs 时 -e 参数值,通常为 block_size - 2 * page_size
B - 为坏块替换预留的 f1ash blocks,与 ubiattach- b参数相关
O - 与以字节为单位存储 EC 和 VID ⽂件头有关的开销, i.e. 0 = SP - SL
```

Exemple 1: blocs flash 128KB, pages 2KB, périphérique 128MB; ubiattach -b par défaut à 20.

```text
SP = block size = 128KB
SL = 128kb - 2 * 2KB = 124KB
B = --max-beb-per1024 * n_1024 = 20 * 1 = 20
O = 128KB -124KB = 4KB
UBI overhead = (20 + 4) * 128KB + 4KB * (P - 20 - 4) = 2976KB + 4KB * P
```

Pour une partition 32MB, P = 256: UBI overall = 2976KB + 4KB * 256 = 4000KB. Exemple 2: blocs 128KB, pages 2KB, périphérique 256MB; ubiattach -b par défaut jusqu'à 20.

```text
SP = block size = 128KB
SL = 128kb - 2 * 2KB = 124KB
B = --max-beb-per1024 * n_1024 = 20 * 2 = 40
O = 128KB -124KB = 4KB
UBI overhead = (40 + 4) * 128KB + 4KB * (P - 40 - 4) = 5456KB + 4KB * P
```

Pour une partition 32MB, P = 256 : la source imprime les données UBI en tête = 5456KB + 4KB * 256 = 6456KB. Voir Espace Flash au-dessus: http://www.linux-mtd.infradead.org/doc/ubi.html#L_overhead.

#### 6.1.4 Support SquashFS par UBI Block {#614-squashfs-support-through-ubi-block}

Configuration du noyau :

```text
+CONFIG_MTD_UBI_BLOCK=y
```

<!-- Chinese baseline PDF p.31 -->

Spécifier les rorefs dans DTS:

```text
dts 中 bootargs 参数指定了 cmdline 中相关 ubi 的参数。

- ubi.mtd=4              : 选择 MTD 设备（从0开始）
- ubi.block=0,rootfs     : "rootfs" 是 vol_name (参考 ubinize.cfg), block=0 指定了ubi block的序
号
- root=/dev/ubiblock0_0  : 指定 rootfs 分区名；由 ubi block 驱动根据 ubi.block 参数⽣成的块设备
- rootfstype=squashfs    : 指定⽂件系统类型
```

Exemple :

```text
ubi.mtd=3 ubi.block=0,rootfs root=/dev/ubiblock0_0 rootfstype=squashfs
```

Remarques :

1. Si U-Boot dérive les partitions MTD de GPT, elles correspondent à une seule avec parameter.txt, numérotées à partir de mtd0 ou mtdblock0.

2. mtd est un périphérique de caractère; mtdblock est un périphérique de blocage. Pour créer un volume UBI SquashFS, Buildroot emballe normalement SquashFS. Pour les emballages séparés, utilisez des mksquashfs, par exemple:

```text
sudo mksquashfs squashfs-root/ squashfs.img -noappend -always-use-fragments
```

Paquet SquashFS comme une image UBI avec ubinise. Création de la première ubinize.cfg :

```text
cat > ubinize.cfg << EOF
[ubifs]
mode=ubi
vol_id=0
vol_type=static
vol_name=rootfs
vol_alignment=1
vol_flags=autoresize
image=/data/rk/projs/rv1126/sdk/buildroot/output/rockchip_rv1126_robot/images/rootfs.squashfs
EOF
```

vol_type=static sélectionne en lecture seule; l'image spécifie le chemin SquashFS. Ensuite, lancez ubinisez:

```text
ubinize -o rootfs.ubi -p 0x20000 -m 2048 -s 2048 -v ubinize.cfg
```

<!-- Chinese baseline PDF p.32 -->

-p: taille physique du bloc d'effacement. -m: unité minimale d'E/S, 1 pour le NOR et la taille de page pour NAND. -s: taille de sous-page, 1 pour le NOR et le paramètre de sous-page NAND pour NAND. Le rootfs.ubi résultant est utilisé pour la mise à niveau. Sur NAND avec la solution open-source, monter SquashFS sur bloc UBI, non mtdblock: mtdblock manque de détection de mauvais blocs et ne peut pas sauter les mauvais blocs. Exemple manuel de montage UBI-block:

```text
ubiattach /dev/ubi_ctrl -m 4 -d 4   /* 先挂载 UBI 设备 */
ubiblock -c /dev/ubi4_0             /* UBI 设备上扩展 UBI block ⽀持 */
mount -t squashfs /dev/ubiblock4_0 /oem
```

#### 6.1.5 Optimisation de la taille des images {#615-image-size-optimization}

La capacité d'image utilisable peut être optimisée de trois façons :

1. Choisissez --max-beb-per1024 de manière appropriée; voir l'article 5 de l'explication -b sous création et montage UBI vide.

2. Partagez les données UBIFS avec plusieurs volumes UBI; voir création d'images multivolumes.

3. Utilisez SquashFS sur le bloc UBI; voir la section correspondante. partition UBIFS minimale:

```text
Minimum block num = 4（固定预留） + B + 17  /* B - 为坏块替换预留的 f1ash blocks,与 ubiattach - b
参数相关，UBIFS_MIN_LEB_CNT 等于 17 */
```

Vérifiez le journal ubiattach, par exemple:

```text
ubi4: available PEBs: 7, total reserved PEBs: 24, PEBs reserved for bad PEB handling: 20
/* B = 20 */
```

Le montage échoue si les PEB disponibles + le total des PEB réservés &lt; Numéro de bloc minimum:

```text
mount: mounting /dev/ubi4_0 on userdata failed: Invalid argument
```

#### 6.1.6 UBIFS OTA {#616-ubifs-ota}

Mettre à jour les partitions UBIFS avec ubiupdatevol :

```text
ubiupdatevol /dev/ubi1_0 rootfs.ubifs
```

<!-- Chinese baseline PDF p.33 -->

rootfs.ubifs est créé par mkfs.ubifs, pas l'image de programmation finale de ubinise.

#### 6.1.7 FASTMAP DE L'UBIFS {#617-ubifs-fastmap}

FASTMAP est décrit comme une fonctionnalité UBI optionnelle expérimentale activée avec CONFIG_MTD_UBI_FASTMAP=y. Lorsque fm_autoconvert=1 (par défaut 0), UBI crée automatiquement un volume de carte rapide interne sur les images attachées pour une fixation ultérieure plus rapide. La piscine consomme au plus 5% des blocs physiques et au moins deux blocs pour les cartes rapides. Les partitions plus grandes peuvent bénéficier; les mesures de source n'ont trouvé aucun avantage clair sur le temps de démarrage pour 128MB UBIFS/UBI Block SquashFS. Paramètres du noyau & #160;:

```text
CONFIG_MTD_UBI_FASTMAP=y
```

Activer fm_autoconvert après le démarrage du noyau :

```text
echo 1 > /sys/module/ubi/parameters/fm_autoconvert
```

Ensuite, attachez le dispositif avec ubiattach, par exemple:

```text
ubiattach /dev/ubi_ctrl -m 7 -d 7
```

fastmap peut être désactivé pendant l'ubiattach ; certains outils plus anciens ne supportent pas cette option.

```text
ubiattach /dev/ubi_ctrl -m 7 -d 7 -f
```

Comme aucun avantage évident n'apparaît dans le SDK général, ce paramètre est désactivé par défaut ; activez-le seulement au besoin.

#### 6.1.8 Soutien UBIFS en U-Boot {#618-ubifs-support-in-u-boot}

U-Boot UBIFS prend en charge uniquement les lectures, pas les écritures ou les suppressions. Patch SLC NAND : voir le support RK3308 ci-dessous.

```text
CONFIG_CMD_UBI=y

diff --git a/include/configs/rk3308_common.h b/include/configs/rk3308_common.h
index 1c2b9e4461..bc861acde8 100644
--- a/include/configs/rk3308_common.h
+++ b/include/configs/rk3308_common.h
@@ -57,6 +57,9 @@
 #define CONFIG_USB_FUNCTION_MASS_STORAGE
 #define CONFIG_ROCKUSB_G_DNL_PID        0x330d
+#define MTDIDS_DEFAULT "nand0=rk-nand"
+#define MTDPARTS_DEFAULT "mtdparts=rk-nand:0x100000@0x400000(uboot),0x100000@0x500000(trust),0x600000@0x600000(boot),0x3000000@0xc00000(rootfs),0x1200000@0x4000000(oem),0x9f60000@0x6000000(userdata)"
+
 #ifdef CONFIG_ARM64
 #define ENV_MEM_LAYOUT_SETTINGS \
        "scriptaddr=0x00500000\0" \
```

Patch SPI NAND: voir le support RK3568 ci-dessous.

```text
diff --git a/include/configs/rk3568_common.h b/include/configs/rk3568_common.h
index cce44b52a8..eb93455c62 100644
--- a/include/configs/rk3568_common.h
+++ b/include/configs/rk3568_common.h
@@ -92,6 +92,9 @@
        "run distro_bootcmd;"
 #endif
+#define MTDIDS_DEFAULT "spi-nand0=spi-nand0"
+#define MTDPARTS_DEFAULT "mtdparts=spi-nand0:0x100000@0x400000(vnvm),0x440000@0x500000(uboot),0x1600000@0xa00000(boot),0x4400000@0x2000000(rootfs),0x1b60000@0x6400000(userdata)"
+
 /* rockchip ohci host driver */
 #define CONFIG_USB_OHCI_NEW
 #define CONFIG_SYS_USB_OHCI_MAX_ROOT_PORTS     1
(END)
```

Activer les macros dans menuconfig & #160;:

```text
#define CONFIG_CMD_UBI = y
```

Exemple de montage pour rootfs; détails dans doc/README.ubi.

```text
mtdpart
ubi part rootfs
ubifsmount ubi0:rootfs
ubifsls
```

U-Boot passe les mtdparts à travers cmdline comme décrit dans l'extension GPT, sauf MTDPARTS_DEFAULT. Ajouter mtdparts au noyau cmdline pour définir les partitions MTD du noyau.

<!-- Chinese baseline PDF p.35 -->

#### 6.1.9 Configuration du SDK UBIFS {#619-ubifs-sdk-configuration}

Exemple RK3568 EVB1 : tailler le SDK et générer rootfs.ubi en éditant buildroot/configs/rockchip_rk3568_defconfig.

```text
#include "base/base.config"
#include "chips/rk3566_rk3568_aarch64.config"
#include "fs/ubifs.config"
```

Changez la sortie rootfs.img symlink vers rootfs.ubi.

```text
diff --git a/.chips/rk3566_rk3568/rockchip_rk3568_evb1_ddr4_v10_defconfig b/.chips/rk3566_rk3568/rockchip_rk3568_evb1_ddr4_v10_defconfig
index a2788203..31528f73 100644
--- a/.chips/rk3566_rk3568/rockchip_rk3568_evb1_ddr4_v10_defconfig
+++ b/.chips/rk3566_rk3568/rockchip_rk3568_evb1_ddr4_v10_defconfig
@@ -1,3 +1,6 @@
 RK_KERNEL_DTS_NAME="rk3568-evb1-ddr4-v10-linux"
 RK_PARAMETER="parameter-buildroot-fit.txt"
 RK_USE_FIT_IMG=y
+RK_ROOTFS_UBI=y
```

Modifier les paramètres par défaut de NAND à partir des pages 2KB/blocs 128KB vers les pages 4KB/blocs 256KB :

```text
diff --git a/.chips/rk3566_rk3568/rockchip_rk3568_evb1_ddr4_v10_defconfig b/.chips/rk3566_rk3568/rockchip_rk3568_evb1_ddr4_v10_defconfig
index a2788203..31528f73 100644
--- a/.chips/rk3566_rk3568/rockchip_rk3568_evb1_ddr4_v10_defconfig
+++ b/.chips/rk3566_rk3568/rockchip_rk3568_evb1_ddr4_v10_defconfig
@@ -1,3 +1,6 @@
 RK_KERNEL_DTS_NAME="rk3568-evb1-ddr4-v10-linux"
 RK_PARAMETER="parameter-buildroot-fit.txt"
 RK_USE_FIT_IMG=y
+RK_UBI_PAGE_SIZE=0x1000
+RK_UBI_BLOCK_SIZE=0x40000
```

Carte RK_UBI_PAGE_SIZE et RK_UBI_BLOCK_SIZE vers ces paramètres Buildroot :

```text
BR2_TARGET_ROOTFS_UBI=y
BR2_TARGET_ROOTFS_UBI_PEBSIZE=0x40000
BR2_TARGET_ROOTFS_UBI_SUBSIZE=4096
BR2_TARGET_ROOTFS_UBI_OPTS="-v"
BR2_TARGET_ROOTFS_UBIFS_LEBSIZE=0x3e000
BR2_TARGET_ROOTFS_UBIFS_MINIOSIZE=4096
BR2_TARGET_ROOTFS_UBIFS_MAX_SIZE=1024
BR2_TARGET_ROOTFS_UBIFS_OPTS="-F -v"
```

Reconstruisez roofs et reconditionnez le firmware après modification des paramètres.

<!-- Chinese baseline PDF p.36 -->

### 6.2 Prise en charge du système de fichiers JFFS2 {#62-jffs2-filesystem-support}

#### 6.2.1 Introduction {#621-introduction}

JFFS2 signifie Journalling Flash FileSystem Version 2. Il implémente un système de fichiers journalisé directement sur MTD, sans couche de traduction pour les systèmes de fichiers conventionnels. Au montage, il scanne le journal MTD et reconstitue les structures du système de fichiers en RAM.

#### 6.2.2 Notes {#622-notes}

1. mkfs.jffs2 ne peut pas pré-créer des images JFFS2 avec la taille d'effacement 4KB.

1. Les mtd-utils standard ne supportent pas l'effacement de 4KB.

2. RK Buildroot modifie mtd-utils pour l'effacement de 4KB ; voir les modifications ci-dessous.

```text
diff --git a/jffsX-utils/mkfs.jffs2.c b/jffsX-utils/mkfs.jffs2.c
index 9aa6c39..3cec529 100644
--- a/jffsX-utils/mkfs.jffs2.c
+++ b/jffsX-utils/mkfs.jffs2.c
@@ -1668,6 +1668,11 @@ int main(int argc, char **argv)

                          /* If it's less than 8KiB, they're not allowed */
                          if (erase_block_size < 0x2000) {
+                             if (erase_block_size == 0x1000) {
+                                 warnmsg("Set Erase size to 4KB with Experimental.\n");
+                                 erase_block_size = 0x1000;
+                                 break;
+                             }
                              fprintf(stderr, "Erase size 0x%x too small. Increasing to 8KiB minimum\n",
                                      erase_block_size);
                              erase_block_size = 0x2000;
diff --git a/jffsX-utils/sumtool.c b/jffsX-utils/sumtool.c
index 68268a9..836b426 100644
--- a/jffsX-utils/sumtool.c
+++ b/jffsX-utils/sumtool.c
@@ -194,6 +194,11 @@ static void process_options (int argc, char **argv)

                          /* If it's less than 8KiB, they're not allowed */
                          if (erase_block_size < 0x2000) {
+                             if (erase_block_size == 0x1000) {
+                                 warnmsg("Set Erase size to 4KB with Experimental.\n");
+                                 erase_block_size = 0x1000;
+                                 break;
+                             }
                              warnmsg("Erase size 0x%x too small. Increasing to 8KiB minimum\n",
                                    erase_block_size);
                              erase_block_size = 0x2000;
--
2.23.0-rc1
```

2. Kernel JFFS2 prend en charge l'effacement de NOR 4KB et le formatage de bas niveau flash_erase -j pour créer une partition utilisable 4KB JFFS2.

#### 6.2.3 Configuration {#623-configuration}

Configuration du noyau :

```text
CONFIG_JFFS2_FS=y
CONFIG_MTD_SPI_NOR_USE_4K_SECTORS=n /* 内核版本 5.10 及更⾼版本可配 */
```

Dans Linux 5.10+, RK SPI NOR utilise le cadre standard MTD NOR. La plupart des puces supportées ont SECT_4K; CONFIG_MTD_SPI_NOR_USE_4K_SECTORS sélectionne 64KB/4KB effaçant. 64KB est plus rapide (GD25Q256E typique 0.12s/0,15) mais l'alignement gaspille plus d'espace. 4KB est plus lent (GD25Q256E typique 30ms, sous un tiers du débit de bloc), mais améliore l'utilisation de l'espace.

#### 6.2.4 Création d'images {#624-image-creation}

Exemple de création d'image :

```text
mkfs.jffs2 -r data/ -o data.jffs2 -e 0x10000 --pad=0x400000 -s 0x1000 -n
Options:
 --pad [=SIZE]            Pad output to SIZE bytes with 0xFF. If SIZE is
                          not specified, the output is padded to the end of
                          the final erase block
  -r, -d, --root=DIR      Build file system from directory DIR (default: cwd)
  -s, --pagesize=SIZE     Use page size (max data node size) SIZE.
                          Set according to target system's memory management
                          page size (default: 4KiB)
  -e, --eraseblock=SIZE   Use erase block size SIZE (default: 64KiB)
  -n, --no-cleanmarkers   Don't add a cleanmarker to every eraseblock
```

--pad: la taille de la partition correspondante. -e: la taille d'effacement, normalement 64KB seulement; modifier mtd-utils pour 4KB comme décrit sous Notes. -s: par défaut 4KB.

<!-- Chinese baseline PDF p.38 -->

## 7 Programmation avec un programmeur matériel {#7-programming-with-a-hardware-programmer}

### 7.1 Programmation d'images SPI NAND: GPT {#71-spi-nand-image-programming-gpt}

#### 7.1.1 Créer une image de programmation SPI NAND {#711-create-a-spi-nand-programming-image}

Entrée : Images de sortie SDK pour les outils de programmation PC.

```text
[/IMAGES] tree
.
├── parameter.txt
├── MiniLoaderAll.bin
├── uboot.img
├── boot.img
├── rootfs.img
├── oem.img
└── update.img                  // ⽤以制作烧录镜像
```

programmer_image_tool est sous SDK rkbin/. Utilisation :

```text
./tools/programmer_image_tool  --help
NAME
        programmer_image_tool - creating image for programming on flash
SYNOPSIS
        programmer_image_tool [-iotbpsvh]
DESCRIPTION
        This tool aims to convert firmware into image for programming
        From now on,it can support slc nand(rk)|spi nand|nor|emmc.
OPTIONS:
          -i    input firmware
          -o    output directory
          -t    storage type,range in[SLC|SPINAND|SPINOR|EMMC]
          -b    block size,unit KB
          -p    page size,unit KB
          -s    oob size,unit B
          -2    2k data in one page
          -l    using page linked l
```

Exemple : flash rv1126 avec blocs 128KB et pages 2KB; 256KB, 4KB * 64.

```text
./tools/programmer_image_tool  -i update.img -b 128 -p 2 -t spinand -o out
input firmware is 'update.img'
block size is '128'
page size is '2'
flash type is 'spinand'
output directory is 'out'
writing idblock...
start to write partitions...gpt=1
preparing gpt saving at out/gpt.img
writing gpt...OK
preparing trust saving at out/trust.img
writing trust...OK
preparing uboot saving at out/uboot.img
writing uboot...OK
preparing boot saving at out/boot.img
writing boot...OK
preparing rootfs saving at out/rootfs.img
writing rootfs...OK
preparing recovery saving at out/recovery.img
writing recovery...OK
preparing oem saving at out/oem.img
writing oem...OK
preparing userdata:grow saving at out/userdata:grow.img
writing userdata:grow...OK
preparing misc saving at out/misc.img
writing misc...OK
creating programming image ok.
```

Pour les pages 4KB ajouter -2 à programmer_image_tool. Sortie: images programmeurs.

```text
out
├── boot.img
├── gpt.img
├── idblock.img            // ⾃⾏根据需求制作 idblock_mutli_copies.img 的多备份镜像
├── misc.img
├── oem.img
├── recovery.img
├── rootfs.img
├── trust.img
├── uboot.img
└── userdata.img
```

Exemple de commande en plusieurs copies de la BID; deux copies suffisent normalement:

```text
cat out/idblock.img > out/idblock_mutli_copies.img   // 1 copy
cat out/idblock.img >> out/idblock_mutli_copies.img  // 2 copies
```

<!-- Chinese baseline PDF p.40 -->

#### 7.1.2 Programme SPI NAND avec un programmeur {#712-program-spi-nand-with-a-programmer}

Adresses de programmation: comparaison des paramètres PC-tool et programmeur pour les blocs flash 128KB:

| Source d'image du programmeur : image de sortie par défaut SDK | Adresse du secteur de la programmation des ordinateurs portables | Image du programmeur | Bloc du programmeur adresse de démarrage | Adresse finale | Taille du micrologiciel | Remarques |
| --- | --- | --- | --- | --- | --- | --- |
| paramter.txt | 0 | gpt.img | 0x0 | 0x1 | 0x1 | Note 1 |
| MiniLoaderAll.bin | 0 | idblock_mutli_copies.img | 0x1 | 0x7 | 0x6 | Note 2 |
| uboot.img | 0x2000 | uboot.img | 0x20 | 0x47 | 0x20 | Note 3 |
| boot.img | 0x4800 | boot.img | 0x48 | 0xa0 | 0x50 |  |
| ... | ... | ... | ... |  |  |  |
| xxx.img | 0x3E000 | xxx.img | 0x3e0 | 0x3fb | 0x18 | Note 4 |

Notes de tableau:

1. gpt.img est programmé dans le bloc 0; U-Boot répare/crée automatiquement la sauvegarde GPT.

2. idblock_mutli_copies.img commence au bloc 1 et se termine au bloc 7; la taille de l'image doit être inférieure à la taille de la partition, en réservant un bloc de remplacement de mauvais blocs.

3. Sauf gpt.img/idblocks.img avec adresses spéciales, le firmware de programme aux adresses parameter.txt. La source écrit des unités de secteur comme 512B/s; le calcul utilise 512 octets: programmer block address = secteurs * 512B / block_size, ou secteurs / 0x100 pour 128KB et / 0x200 pour 256KB. Sauf gpt.img, gardez les images 1–2 blocs plus petits que les partitions pour le remplacement de bloc défectueux.

4. Réservez les quatre derniers blocs flash pour la table de bad-block. Les partitions utilisateur ne doivent pas atteindre cette zone; envisager une partition reverved (orthographe source) pour empêcher l'utilisation ou une utilisation ultérieure. Notes complémentaires:

1. RK SPI NAND FSPI (anciennement SFC) n'a pas d'ECC intégré, donc l'appareil ECC est nécessaire. Les images de programmeur ne contiennent pas de OOB; le programmeur remplit OOB avec FF et doit activer l'appareil ECC.

2. Sur flash non vide, effacer tous les bons blocs avant la programmation.

3. Activer la vérification de programmation.

<!-- Chinese baseline PDF p.41 -->

### 7.2 Programmation d'images SLC NAND: GPT {#72-slc-nand-image-programming-gpt}

#### 7.2.1 Créer une image de programmation SLC NAND {#721-create-a-slc-nand-programming-image}

Entrée : Images de sortie SDK pour les outils de programmation PC.

```text
[/IMAGES] tree
.
├── parameter.txt
├── MiniLoaderAll.bin
├── uboot.img
├── boot.img
├── rootfs.img
├── oem.img
└── update.img                  // ⽤以制作烧录镜像
```

Exemple de création d'image : rv1126, blocs 128KB, pages 2KB, taille OOB 128.

```text
./tools/programmer_image_tool -i update.img -b 128 -p 2 -s 128 -t slc -o out
input firmware is 'update.img'
block size is '128'
page size is '2'
oob size is '128'
flash type is 'slc'
2k data page on.
output directory is 'out'
writing idblock...
start to write partitions...gpt=1
preparing gpt saving at out/gpt.img
writing gpt...OK
preparing trust saving at out/trust.img
writing trust...OK
preparing uboot saving at out/uboot.img
writing uboot...OK
preparing boot saving at out/boot.img
writing boot...OK
preparing rootfs saving at out/rootfs.img
writing rootfs...OK
preparing recovery saving at out/recovery.img
writing recovery...OK
preparing oem saving at out/oem.img
writing oem...OK
preparing userdata:grow saving at out/userdata:grow.img
writing userdata:grow...OK
preparing misc saving at out/misc.img
writing misc...OK
creating programming image ok.
```

<!-- Chinese baseline PDF p.42 -->

Ajouter -l pour RK3326/PX30/RK3568 pour modifier le lien de liste liée. Ajouter -2 pour RV1126/RK3326/PX30/RK3308 avec les pages 4KB. La sortie s'aligne sur la taille du bloc avec OOB; voir l'information NAND. La sortie est utilisée par le programmeur.

```text
out
├── boot.img
├── gpt.img
├── idblock.img            // ⾃⾏根据需求制作 idblock_mutli_copies.img 的多备份镜像
├── misc.img
├── oem.img
├── recovery.img
├── rootfs.img
├── trust.img
├── uboot.img
└── userdata.img
```

Référence de commande à copie multiple de la BID; la sauvegarde est normalement suffisante:

```text
cat out/idblock.img > out/idblock_mutli_copies.img   // 1 copy
cat out/idblock.img >> out/idblock_mutli_copies.img  // 2 copies
```

#### 7.2.2 Programme SLC NAND avec un programmeur {#722-program-slc-nand-with-a-programmer}

Adresses de programmation: comparaison des paramètres PC-tool et programmeur pour les blocs flash 128KB:

| Source d'image du programmeur : image de sortie par défaut SDK | Adresse du secteur de la programmation des ordinateurs portables | Image du programmeur | Bloc du programmeur adresse de démarrage | Adresse finale | Taille du micrologiciel | Remarques |
| --- | --- | --- | --- | --- | --- | --- |
| paramter.txt | 0 | gpt.img | 0x0 | 0x1 | 0x1 | Note 1 |
| MiniLoaderAll.bin | 0 | idblock_mutli_copies.img | 0x1 | 0x7 | 0x6 | Note 2 |
| uboot.img | 0x2000 | uboot.img | 0x20 | 0x47 | 0x20 | Note 3 |
| boot.img | 0x4800 | boot.img | 0x48 | 0xa0 | 0x50 |  |
| ... | ... | ... | ... |  |  |  |
| xxx.img | 0x3E000 | xxx.img | 0x3e0 | 0x3fb | 0x18 | Note 4 |

Notes de tableau:

<!-- Chinese baseline PDF p.43 -->

1. Programme gpt.img dans le bloc 0.

2. idblock_mutli_copies.img commence au bloc 1, se termine au bloc 7, et doit être sous sept blocs, en réservant un bloc de remplacement.

3. Sauf gpt.img/idblocks.img avec adresses spéciales, le firmware de programme aux adresses parameter.txt. La source écrit des unités de secteur comme 512B/s; le calcul utilise 512 octets: programmer block address = secteurs * 512B / block_size, ou secteurs / 0x100 pour 128KB et / 0x200 pour 256KB. Sauf gpt.img, gardez les images 1–2 blocs plus petits que les partitions pour le remplacement de bloc défectueux.

4. Réservez les quatre derniers blocs flash pour la table de bad-block. Les partitions utilisateur ne doivent pas atteindre cette zone; envisager une partition reverved (orthographe source) pour empêcher l'utilisation ou une utilisation ultérieure. Notes complémentaires:

1. Toutes les images incluent des données OOB.

2. Sur flash non vide, effacer tous les bons blocs avant la programmation.

3. Activer la vérification de programmation.

### 7.3 Programmation de l'image SPI NOR: GPT {#73-spi-nor-image-programming-gpt}

#### 7.3.1 Créer une image de programmation SPI NOR {#731-create-a-spi-nor-programming-image}

Entrée : Images de sortie SDK pour les outils de programmation PC.

```text
[/IMAGES] tree
.
├── parameter.txt
├── MiniLoaderAll.bin
├── uboot.img
├── boot.img
├── rootfs.img
├── oem.img
└── update.img                  // ⽤以制作烧录镜像
```

Exemple de création d'image :

```text
./tools/programmer_image_tool -i update.img  -t SPINOR -o ./out
input firmware is 'update.img'
flash type is 'SPINOR'
output directory is './out'
writing idblock...
start to write partitions...gpt=1
preparing gpt at 0x00000000
writing gpt...OK
preparing trust at 0x00002800
writing trust...OK
preparing uboot at 0x00002000
writing uboot...OK
preparing boot at 0x00009800
writing boot...OK
preparing rootfs at 0x0000c800
writing rootfs...OK
preparing recovery at 0x00003800
writing recovery...OK
preparing misc at 0x00003000
writing misc...OK
creating programming image ok.
```

Sortie : images pour le programmeur.

```text
tree
.
└── out_image.img
```

#### 7.3.2 Programme SPI NOR avec un programmeur {#732-program-spi-nor-with-a-programmer}

Programme programmer_image_tool sortie à l'adresse SPI NOR 0.

### 7.4 Programmation de l'image SPI NAND: ENV {#74-spi-nand-image-programming-env}

#### 7.4.1 Créer une image de programmation SPI NAND {#741-create-a-spi-nand-programming-image}

Entrée : images de sortie SDK.

```text
[/IMAGES] tree
.
├── boot.img
├── download.bin
├── env.img
├── idblock.img
├── oem_2KB_128KB_48MB.ubi
├── oem_2KB_256KB_48MB.ubi
├── oem_4KB_256KB_48MB.ubi
├── oem.img
├── rootfs_2KB_128KB_32MB.ubi
├── rootfs_2KB_256KB_32MB.ubi
├── rootfs_4KB_256KB_32MB.ubi
├── rootfs.img
├── sd_update.txt
├── tftp_update.txt
├── uboot.img
├── update.img
├── userdata_2KB_128KB_32MB.ubi
├── userdata_2KB_256KB_32MB.ubi
├── userdata_4KB_256KB_32MB.ubi
└── userdata.img
```

Les images SDK servent à la fois les outils de mise à niveau PC et les programmeurs. Par défaut, idblock.img prend en charge 2KB-page SPI NAND; recréez-le pour les périphériques 4KB-page. La sortie reste idblock.img :

```text
./rkbin/tools/programmer_image_tool  -i download.bin -b 256 -p 4 -2 -t spinand -o ./
```

#### 7.4.2 Programme SPI NAND avec un programmeur {#742-program-spi-nand-with-a-programmer}

Adresses de programmation: comparaison des paramètres PC-tool et programmeur pour les blocs flash 128KB:

| Source d'image du programmeur : image de sortie par défaut SDK | Adresse du secteur de la programmation des ordinateurs portables | Image du programmeur | Bloc du programmeur adresse de démarrage | Adresse finale | Taille du micrologiciel | Remarques |
| --- | --- | --- | --- | --- | --- | --- |
| env.img | 0 | env.img | 0x0 | 0x1 | 0x1 | Note 1 |
| idblock.img | 0x40000 | idblock_mutli_copies.img | 0x1 | 0x3 | 0x3 | Note 2 |
| uboot.img | 0x80000 | uboot.img | 0x4 | 0x7 | 0x4 | Note 3 |
| boot.img | 0xC0000 | boot.img | 0x8 | 0x47 | 0x40 |  |
| ... | ... | ... | ... |  |  |  |
| xxx.img | 0x58C0000 | xxx.img | 0x2c6 | 0x3fc | 0x136 | Note 4 |

Notes de tableau:

1. Programme env.img dans le bloc 0.

2. idblock_mutli_copies.img commence au bloc 1 et se termine au bloc 3; gardez-le sous la taille de la partition avec un bloc de rechange.

3. Sauf gpt.img/idblocks.img avec adresses spéciales (formulation de la source), utilisez env.img adresses en octets. Adresse de bloc = adresse / block_size: / 0x20000 pour 128KB, / 0x40000 pour 256KB. Sauf env.img, laissez de côté 1–2 blocs dans chaque partition.

4. Réservez les quatre derniers blocs flash pour la table de bad-block. Les partitions utilisateur ne doivent pas atteindre cette zone; envisager une partition reverved (orthographe source) pour empêcher l'utilisation ou une utilisation ultérieure. Notes complémentaires:

<!-- Chinese baseline PDF p.46 -->

1. RK SPI NAND FSPI (anciennement SFC) n'a pas d'ECC intégré, donc l'appareil ECC est nécessaire. Les images de programmeur ne contiennent pas de OOB; le programmeur remplit OOB avec FF et doit activer l'appareil ECC.

2. Sur flash non vide, effacer tous les bons blocs avant la programmation.

3. Activer la vérification de programmation.

### 7.5 Programmation de l'image SPI NOR: ENV {#75-spi-nor-image-programming-env}

#### 7.5.1 Créer une image de programmation SPI NOR {#751-create-a-spi-nor-programming-image}

Entrée : Images de sortie SDK pour les outils de programmation PC.

```text
[/IMAGES] tree
.
├── env.img
├── idblock.img
├── uboot.img
├── boot.img
├── rootfs.img
├── oem.img
└── update.img                  // ⽤以制作烧录镜像
```

Exemple de création d'image :

```text
./tools/programmer_image_tool -i update.img  -t SPINOR -o ./out
input firmware is 'update.img'
flash type is 'SPINOR'
output directory is './out'
start to write partitions...env
preparing env at 0x00000000
writing env...OK
preparing idblock at 0x00000200
writing idblock...OK
preparing uboot at 0x00000400
writing uboot...OK
preparing boot at 0x00000600
writing boot...OK
preparing rootfs at 0x00004600
writing rootfs...OK
preparing oem at 0x00014600
writing oem...OK
preparing userdata at 0x0002c600
writing userdata...OK
creating programming image ok.
```

Sortie : images pour le programmeur.

<!-- Chinese baseline PDF p.47 -->

```text
tree
.
└── out_image.img
```

#### 7.5.2 Programme SPI NOR avec un programmeur {#752-program-spi-nor-with-a-programmer}

Programme programmer_image_tool sortie à l'adresse SPI NOR 0.

## 8 Éléments d ' essai {#8-test-items}

### 8.1 Essais de produits NAND Flash {#81-nand-flash-product-tests}

S'applique aux produits parallèles NAND et SPI NAND.

#### 8.1.1 Essais de contrainte en lecture/écriture flash_stress_test {#811-flash_stress_test-readwrite-stress-testing}

Objectif: SPI NAND lit/écrit la stabilité du stress. Les tests sont normalement intégrés dans SDK Buildroot; activez rockchip_test. Préparer dix appareils avec environ 30MB réservés dans les données utilisateur. Procédure:

1. Sélectionnez -3 flash_stress_test , dans SDK Buildroot ./rockchip_test/rockchip_test.sh. Gardez la puissance ininterrompue.

Enregistrer les registres d'essai.

3. Appuyez sur ctrl + c sur l'hôte pour arrêter.

Passez si l'appareil fonctionne toujours normalement après 24 heures; sinon échouer. Rechercher des journaux pour ubi et erreur pour trouver des échecs évidents.

#### 8.1.2 power_lost_test perte de puissance inattendue {#812-power_lost_test-unexpected-power-loss}

Les produits NAND, en particulier les appareils sans batterie, peuvent subir une perte de puissance inattendue répétée; des tests de robustesse ciblés sont recommandés. Les tests existent normalement dans SDK Buildroot; ajouter rockchip_test. Préparer dix appareils avec environ 30MB libre dans les données utilisateur. Procédure:

1. Sélectionnez -18 nand test perdu de puissance - dans ./rockchip_test/rockchip_test.sh. Après le cycle de puissance, les tests continus commencent; enregistrez les journaux de série.

<!-- Chinese baseline PDF p.48 -->

2. Alimentation pendant 14 secondes puis le retirer pendant 3 secondes : 17 secondes de cycles pendant 24 heures, environ 5000 pertes de puissance. Assurez-vous que chaque redémarrage complète le démarrage et démarre le script dans les 17 secondes.

Enregistrer les registres d'essai.

4. Arrêtez-vous de l'hôte avec : echo off &gt; /data/cfg/rockchip_test/reboot_cnt

Passez si l'appareil fonctionne toujours normalement après 24 heures; sinon échouer. Rechercher des journaux pour ubi et erreur pour trouver des échecs évidents.

## 9 Questions fréquemment posées {#9-frequently-asked-questions}

### 9.1 NAND Informations éclair {#91-nand-flash-information}

Pour les images UBIFS et IDB (Preloader), obtenir les paramètres NAND à partir de son manuel : taille de la page habituellement 2KB/4KB; OOB habituellement 64B/128B/256B; pages/bloc habituellement 64/128. taille de bloc = page_size * page_per_block, habituellement 128KB/256KB; taille de bloc avec OOB = (page_size + oob_size) * page_per_block. Les images de programmeur et UBIFS sont généralement par défaut sur les pages 2KB/blocs 128KB; ajuster pour les autres appareils après avoir vérifié le manuel.

![Figure source en anglais, page 52](/docs/rockchip-flash-open-source/assets/en-p052-figure-01.webp)

* Chiffre de source en anglais, page 52*

<!-- Chinese baseline PDF p.49 -->

### 9.2 Présentation de la BID {#92-idb-layout}

Les paquets IDB ddr.bin et spl.bin comme premier firmware après masque ROM. Les outils PC remplissent les blocs flash 1 à 7 avec des copies de sauvegarde. Pour le placement du programmeur, voir l'adresse de programmation dans le chapitre programmeur.

### 9.3 Mesurer le débit Flash SPI dans le noyau {#93-measure-spi-flash-throughput-in-the-kernel}

Choisissez une partition MTD au ralenti sans système de fichiers monté pour éviter les interférences; mesurez la vitesse avec mtd_debug:

```text
#测试准备
dd if=/dev/random of=/tmp/test4M bs=1M count=4
mtd_debug read /dev/mtd6 0 0x400000 /tmp/test_backup
sync

#写速率测试
mtd_debug erase /dev/mtd6 0 0x400000 && sync
time mtd_debug write /dev/mtd6 0 0x400000 /tmp/test4M && time sync

#读测试
time mtd_debug read /dev/mtd6 0 0x400000 /tmp/test4M && time sync

#擦除测试
time mtd_debug erase /dev/mtd6 0 0x400000 && time sync

#测试结束
time mtd_debug write /dev/mtd6 0 0x400000 /tmp/test_backup && time sync
```

Exemple de taux nominal SPI NAND W25N01KVxxIR, AC Caractéristiques électriques: 128KB bloc, 2KB page; typique tBE 2ms, tPP 250us, ECC-activé tRD 45us. Chez 100MHz monoligne I/O, tIO 160us, programmation page_size/(tPP+tIO) est à peu près 5MB/s; par défaut, le noyau est à la programmation monoligne. À 100MHz quad I/O, tIO 40us, la lecture de page_size/(tRD+tIO) est d'environ 23MB/s.

<!-- Chinese baseline PDF p.50 -->

Effacer ignore le délai d'E/S : block_size/tBE -64MB/s. Exemple SPI NOR XT25F128B : bloc 64KB, 256B page, tBE typique 200ms et tPP 300us, heure de lecture près de l'heure d'entrée/sortie tIO. À 100MHz une ligne et source tIO 160us, programmation page_size/(tPP+tIO) -557KB/s; le noyau est par défaut à une ligne. La lecture au quad 100MHz est environ 50MB/s. Effacer block_size/tBE -320KB/s.

### 9.4 Durée de vie du produit NAND {#94-nand-product-lifetime}

L'endurance NAND effacer/programmer est spécifiée dans les cycles P/E, généralement 100K. Permettre une marge : les fournisseurs limitent les écritures répétées au même bloc et parfois le solde des données pour préserver le solde des charges. Compter pour l'endurance réelle et les différences de fournisseur, par exemple utiliser 50%, ou 50K cycles. Une partition de 100M permet alors des données brutes de 50K * 100M. La politique du système de fichiers réduit cette situation : les frais généraux d'UBIFS sont d'environ 20% (environ 25KB d'un bloc 128KB), donnant 50K * 100M * 80% = 4T données utilisables. Avec 50% de compression, cela devient environ 8T données utilisateur. Cela estime seulement les principaux facteurs; le système de fichiers réel, la compression et l'endurance des appareils changent le résultat. Pendant le démarrage, UBIFS imprime les informations P/E de partition :

```text
ubi0: max/mean erase counter: 164/10, WL threshold: 4096, image sequence number: 207598880
```

Explication :

<!-- Chinese baseline PDF p.51 -->

max est le plus grand nombre d'effacements de blocs de la partition. Comparer après les tests de stress pour estimer la durée de vie : une augmentation de 100 en 24h avec un budget de 50K P/E dénaturé suggère 500 jours. Pour les tests sans système de fichiers, le patch suivant surveille les données utilisateur:

```text
diff --git a/drivers/mtd/mtdcore.c b/drivers/mtd/mtdcore.c
index ad527bdbd463..ae34665e5c89 100644
--- a/drivers/mtd/mtdcore.c
+++ b/drivers/mtd/mtdcore.c
@@ -36,6 +36,28 @@

 struct backing_dev_info *mtd_bdi;

+#include <linux/moduleparam.h>
+
+static int e_count;
+module_param(e_count, int, S_IRUGO);
+MODULE_PARM_DESC(e_count, "e_count");
+
+static int p_count;
+module_param(p_count, int, S_IRUGO);
+MODULE_PARM_DESC(p_count, "p_count");
+
+static int r_count;
+module_param(r_count, int, S_IRUGO);
+MODULE_PARM_DESC(r_count, "r_count");
+
+static inline int mtd_trace(struct mtd_info *mtd, char *cmp_name, int len)
+{
+       if (cmp_name && strcmp(mtd->name, cmp_name))
+               return 0;
+       else
+               return len;
+}
+
 #ifdef CONFIG_PM_SLEEP

 static int mtd_cls_suspend(struct device *dev)
@@ -1336,6 +1358,8 @@ int mtd_erase(struct mtd_info *mtd, struct erase_info *instr)
        struct erase_info adjinstr;
        int ret;

+       e_count += mtd_trace(mtd, "userdata", mtd->erasesize);
+
        instr->fail_addr = MTD_FAIL_ADDR_UNKNOWN;
        adjinstr = *instr;

@@ -1467,6 +1491,8 @@ int mtd_read(struct mtd_info *mtd, loff_t from, size_t len, size_t *retlen,
        };
        int ret;

+       r_count += mtd_trace(mtd, "userdata", len);
+
        ret = mtd_read_oob(mtd, from, &ops);
        *retlen = ops.retlen;

@@ -1483,6 +1509,8 @@ int mtd_write(struct mtd_info *mtd, loff_t to, size_t len, size_t *retlen,
        };
        int ret;

+       p_count += mtd_trace(mtd, "userdata", len);
+
        ret = mtd_write_oob(mtd, to, &ops);
        *retlen = ops.retlen;

(END)
```

Installez le micrologiciel patché, testez la contrainte, puis obtenez des nombres d'octets effacés/programme/lecture (e/p/r) avec :

```text
cat /sys/module/mtd/parameters/e_count
cat /sys/module/mtd/parameters/p_count
cat /sys/module/mtd/parameters/r_count
```

Calculer MB écrit par heure. Une partition 50MB à 100K P/E supporte nominalement 5T; la durée de vie estimée est des données totales / des données écrites horaires. L'endurance P/E est la principale métrique de la durée de vie flash; d'autres métriques ont relativement moins d'impact dans le modèle source.

### 9.5 Perte de puissance inattendue de NAND {#95-unexpected-nand-power-loss}

La perte de puissance inattendue omet la désinitialisation normale du système et peut laisser NAND fonctionner à une tension instable. Les opérations d'effacement et de programme sont les plus touchées : millisecondes pour effacer, centaines de microsecondes pour la programmation. Un appareil 3V3 nécessite normalement au moins 2.7V; consultez son manuel. Les échecs typiques comprennent des données incomplètes qui sont écrites, et :

<!-- Chinese baseline PDF p.53 -->

Les commandes traitées à une tension instable peuvent causer des défauts aléatoires. La récupération de système de fichiers protège la structure contre les écritures incomplètes, mais les données peuvent être perdues. Le PMIC surveille un rail et affirme que le CPU se réinitialise en dessous d'un seuil, arrêtant les commandes NAND effacer/écrire; la circuit de décharge supporte la tension de fonctionnement pour environ 1ms pour terminer la dernière opération. Réinitialiser IC fonctionne de la même façon. RK NPOR soulève une interruption en dessous du seuil et permet des requêtes en état de tension. Préférez la puissance soutenue par une batterie ou constante. Sinon, surveillez VCC IO avec le PNOR PMIC/Reset IC/RK pour réinitialiser le processeur avant d'écrire à basse tension, et optimisez les condensateurs VCC3V3 en utilisant des dessins RK pour maintenir l'opération finale pour tPROG, de préférence tBERS si possible. Réduire les pannes pendant les accès flash. Protéger les données clés avec des copies firmware doubles et le stockage en lecture seule; partitions en écriture devraient avoir récupération ou OTA. Dans des conditions réelles de production/charge de travail, exécutez power_lost_test et capturez le réglage de puissance de VCC3V3/RESETn :

![Figure source anglaise, page 57](/docs/rockchip-flash-open-source/assets/en-p057-figure-01.webp)

* Chiffre de source en anglais, page 57*

<!-- Chinese baseline PDF p.54 -->

Sur l'oscilloscope, marquez le déclencheur RESETn comme Y1 et VCC3V3 tombant à 2V7 comme Y2 (utiliser la tension minimale du dispositif). Mesurez ΔY1Y2 à plusieurs reprises et prenez le minimum; les superpositions de signal peuvent aider. Certains SoCs RKNPOR cachent RESETn en interne; utilisez plutôt le bord final de chute FSPI CSN, par exemple RV1106.

### 9.6 script d'essai de signal Flash du noyau {#96-kernel-flash-signal-test-script}

Le cadre MTD_TESTS est dans les pilotes/mtd/tests. Pour les tests de signature par écrit SPI NAND, ajoutez du retard pour sauter le vote d'état et éviter les lectures excessives d'état.

```text
diff --git a/drivers/mtd/nand/spi/core.c b/drivers/mtd/nand/spi/core.c
index f0ba92a09ae5..3f1d09200f74 100644
--- a/drivers/mtd/nand/spi/core.c
+++ b/drivers/mtd/nand/spi/core.c
@@ -573,6 +573,7 @@ static int spinand_write_page(struct spinand_device *spinand,
        if (ret)
                return ret;

+       mdelay(1);
        ret = spinand_wait(spinand, &status);
        if (!ret && (status & STATUS_PROG_FAILED))
                ret = -EIO;
```

Activer CONFIG_MTD_TESTS=m. Modules de sortie: mtd_readtest.ko, mtd_torturetest.ko. Transférer les modules d'essai de résistance:

```text
adb push mtd_readtest.ko mtd_torturetest.ko /data
```

Commandes de lecture/écriture :

<!-- Chinese baseline PDF p.55 -->

```text
insmod /data/mtd_readtest.ko dev=0 cycles_count=10                  # 读测试，可以通过修改 cycles_count 来调整测试时⻓
rmmod mtd_readtest                                                  # 读测试清除，如需重新测试，重新 insmod

insmod /data/mtd_torturetest.ko dev=0 check=0 cycles_count=10 random_pattern=1      # 写测试，可以通过修改 cycles_count 来调整测试时⻓
rmmod mtd_torturetest                                               # 写测试清除，如需重新测试，重新 insmod
```

Pour lire, choisissez une grande partition avec des données valides afin que les lignes de données montrent des transitions élevées/faibles. Pour écrire, choisissez une partition sans fin pour éviter de perturber le système.

### 9.7 Mise à jour ou défaillance de démarrage après le remplacement de Flash par une partie prise en charge {#97-update-or-boot-failure-after-replacing-flash-with-a-supported-part}

Les nouveaux composants flash nécessitent généralement des pilotes de stockage mis à jour. Demander l'accès Redmine à partir des contacts d'affaires RK et synchroniser les patchs de stockage.

### 9.8 Erreurs de démarrage intermittentes ou erreurs de vérification de lecture du système de fichiers {#98-intermittent-boot-failures-or-filesystem-read-checksum-errors}

Essayez les changements de signal; si le test de stress réussit, mesurez et optimisez la qualité du signal flash. Inférieure à la fréquence décrite dans la configuration de base du noyau. Essayez le transfert en ligne unique: pour MTD, définissez la largeur de la DTS spiflash spi-rx-bus-width à 1 pour écrire/lire en ligne unique.

```text
diff --git a/drivers/rkflash/sfc_nand.c b/drivers/rkflash/sfc_nand.c
index 4accf3d791c6..98b1cfecc821 100644
--- a/drivers/rkflash/sfc_nand.c
+++ b/drivers/rkflash/sfc_nand.c
@@ -1179,6 +1179,8 @@ u32 sfc_nand_init(void)
                return -ENOMEM;
        }

+       p_nand_info->feature &= ~(FEA_4BIT_READ | FEA_4BIT_PROG); // 单线写、单线读
+       // p_nand_info->feature &= (~FEA_4BIT_PROG); // 单线写、四线读
        if (p_nand_info->feature & FEA_4BIT_READ) {
                if ((p_nand_info->has_qe_bits && sfc_nand_enable_QE() == SFC_OK) ||
                    !p_nand_info->has_qe_bits) {
```

Patch monoligne rkflash SPI NOR:

```text
diff --git a/drivers/rkflash/sfc_nor.c b/drivers/rkflash/sfc_nor.c
index c38801b4fb0d..4badff4249ac 100644
--- a/drivers/rkflash/sfc_nor.c
+++ b/drivers/rkflash/sfc_nor.c
@@ -678,7 +678,9 @@ static int snor_parse_flash_table(struct SFNOR_DEV *p_dev,
                        p_dev->write_status = snor_write_status1;
                else if (i == 2)
                        p_dev->write_status = snor_write_status2;

+               g_spi_flash_info->feature &= ~(FEA_4BIT_READ | FEA_4BIT_PROG); // 单线写、单线读
+               // g_spi_flash_info->feature &= ~(FEA_4BIT_PROG); // 单线写、四线读
                if (g_spi_flash_info->feature & FEA_4BIT_READ) {
                        ret = SFC_OK;
                        if (g_spi_flash_info->QE_bits)
```

### 9.9 Montage UBIFS avec ro ne le rend pas vraiment en lecture seule {#99-mounting-ubifs-with-ro-does-not-make-it-truly-read-only}

Même avec le montage ro, les algorithmes de stockage de fond UBIFS peuvent effacer/écrire NAND. Pour un système de fichiers vraiment en lecture seule, utilisez SquashFS sur UBI Block.

### 9.10 SPI NOR ROM démarrage rapide {#910-spi-nor-rom-fast-boot}

RK SPI NOR ROM démarrage rapide: PC-tool USBplug ajoute bootconfig à valide Loader idblock automatiquement. Par défaut du programmeur : les images préconstruites ne sont pas bootconfig, donc pas de démarrage rapide ROM ; sur le premier démarrage du noyau idb_bootconfig l'ajoute avec un effacement/écriture idblock. Alternative de prétraitement : ajouter BOOT0_PARAM à l'emballage rkbin/RKBOOT pertinent INI pour injecter bootconfig dans idblock.img. Obtenir les paramètres des journaux série de programmation PC, par exemple:

```text
[BOOT0_PARAM]
WORD_0=0x524f4e53
WORD_1=0x0
WORD_2=0xe
WORD_3=0x326b0203
WORD_4=0x90dd820
WORD_5=0x2000000
WORD_6=0x0
WORD_7=0x0
WORD_8=0x0
WORD_9=0x0
```

<!-- Chinese baseline PDF p.57 -->

Ajouter les informations correspondantes au fichier INI :

```text
diff --git a/RKBOOT/RV1103BMINIALL.ini b/RKBOOT/RV1103BMINIALL.ini
index de54116c2106..4b27d284c5f4 100644
--- a/RKBOOT/RV1103BMINIALL.ini
+++ b/RKBOOT/RV1103BMINIALL.ini
@@ -25,3 +25,14 @@ NEWIDB=true
 471_RC4_OFF=true
 RC4_OFF=true
 CREATE_IDB=true
+[BOOT0_PARAM]
+WORD_0=0x524f4e53
+WORD_1=0x0
+WORD_2=0xe
+WORD_3=0x326b0203
+WORD_4=0x90dd820
+WORD_5=0x2000000
+WORD_6=0x0
+WORD_7=0x0
+WORD_8=0x0
+WORD_9=0x0
```

### 9.11 Autres opérations de dépannage {#911-other-troubleshooting}

Au lieu de autres numéros, lire Rockchip_Developer_FAQ_Storage_CN.pdf (orthographe rougemine : Rokchip_Developer_FAQ_Storage_CN.pdf). Pour les fondamentaux du flash, voir Introduction Flash et Vérification de l'appareil dans Rockchip_Application_Notes_Storage_CN.pdf (Redmine: Rockchip_Application_Notes_Storage_CN). Pour les pilotes à double stockage, voir Rockchip_Developer_Guide_Dual_Storage_CN.pdf, aussi le chemin Redmine.

## 10 Références de l'appendice {#10-appendix-references}

[1] FAQ UBI: http://www.linux-mtd.infradead.org/faq/ubi.html
[2] FAQ UBIFS: http://www.linux-mtd.infradead.org/faq/ubifs.html#L_lebsz_mismatch
[3] FAQ MTD: http://www.linux-mtd.infradead.org/faq/general.html

### Ajouts de sources anglaises et différences exactes {#english-source-additions-and-exact-differences}

Le paragraphe 6.1.4 de l'anglais stipule en outre que l'Ubinize `-p, --peb-size` est obligatoire et accepte une taille physique de bloc d'effacement en octets, KiB ou MiB. `-s, --sub-page-size` spécifie l'unité minimale d'E/S utilisée pour les en-têtes UBI, comme une sous-page NAND; par défaut, elle correspond à la taille minimale d'E/S.

L'exemple de lecture en anglais §5.3.2 est `nanddump -o -n --bb=skipbad /dev/mtd3 -f /userdata/boot_read.img -l 0xXXXX`, tandis que l'exemple chinois lit `/dev/mtd4`. L'exemple en anglais §5.3.4 utilise `nanddump --bb=skipbad /dev/mtd3 -f /userdata/boot_read.img -l 0xXXXX`; la ligne chinoise omet `-f`. Les exemples principaux conservent la source chinoise. Vérifier la partition cible et les arguments d'outil installés avant l'utilisation; ces instructions ne sont pas validées.

Le tableau de programmeur ENV anglais donne idblock Size(block) comme `0x6`, par opposition à Chinese `0x3`; xxx.img adresse PC est Anglaise `0x3E000`, par opposition Chinese `0x58C0000`. Les deux donnent Programmer Start(block) `0x2c6`. Les tableaux conservent les valeurs chinoises; ni l'agencement n'est représenté comme validé.

{% endraw %}
