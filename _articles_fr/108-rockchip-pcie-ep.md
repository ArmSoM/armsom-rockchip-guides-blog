---
title: 'Guide de développeur Linux de Rockchip PCIe EP: Boot, BAR, Firmware et Reset'
description: 'Rockchip PCIe EP Linux Developer Guide: Boot, BAR, Firmware and Reset — RK-KF-YF-C51 V3.2.0; RK3588, RK3568.'
translation_key: 108-rockchip-pcie-ep
slug: 108-rockchip-pcie-ep
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- PCIe
- RK3588
- RK3568
excerpt: 'Rockchip PCIe EP Linux Developer Guide: Boot, BAR, Firmware and Reset — RK-KF-YF-C51 V3.2.0; RK3588, RK3568.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Traduction technique complète de chinois RK-KF-YF-C51 V3.2.0. Portée de la source: RK3588 Linux 6.1/5.10; RK3568 Linux 6.1/5.10/4.19; RT-Thread n'est implémenté que du côté EP RK PCIe. Pas d'anglais PDF est disponible; les quatre langues utilisent des chiffres originaux en chinois. C'est une référence de plateforme. Vérifier le routage, la puissance, le PERST#/WAKE#, le SDK/BSP, le chargeur et les paramètres du noyau de la carte ArmSoM. Aucune validation matérielle ArmSoM n'a été effectuée.

> Les problèmes de source retenus pour la vérification : -1MB(2^0) à 8EB(2^20) , sont arithmétiquement incohérents ; SPL_PCIE_EP_SUPPOR diffère de SOUTIEN en code ; réinitialiser les gpios et les sillages gpio3 13 ; §1.4 se termine incomplètement ; §7.2.2 a un libellé diagnostique ambigu, et §7.2.3 dit Réinitialisation de l'hôte. Ne pas déployer ces exemples inchangés. Flashing, OTP, partitions et réinitialisation peuvent perdre des données ; aucune commande n'a été exécutée.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel)

<!-- Source PDF p.5 -->

## 1 Régimes d'embouteillage {#1-boot-schemes}

### 1.1 Comparaison des schémas de démarrage {#11-boot-scheme-comparison}

| Régime | Avantages | Inconvénients |
| --- | --- | --- |
| PCIe Boot | Initialisation rapide PCIe; aucun stockage; téléchargements de micrologiciels d'hôte | Peu de paramètres PCIe réglables; compatibilité limitée |
| Flash Boot avec PCIe Bin et EP Boot | Support général RC; paramètres PCIe entièrement réglables; petit stockage; téléchargements de micrologiciels d'hôte | Flux de logiciels relativement complexe |
| Flash Boot avec la corbeille PCIe | Support général RC; paramètres PCIe entièrement réglables; stockage local | Grand stockage |
| Boot commun | Flux logiciel le plus simple; stockage local | Grand stockage; seulement des RC spécifiques |

### 1.2 démarrage PCIe {#12-pcie-boot}

PCIe Boot est la logique de chargement du firmware PCIe intégrée au code ROM. Il effectue le dénombrement PCIe et le chargement du firmware: initialisation PCIe rapide, aucun stockage, et téléchargement du firmware à partir de l'hôte. Vérifiez le support de puce dans les fonctionnalités d'interconnexion -RK SOC PCIe. Comme le code d'initialisation est fixé dans le masque ROM, la plupart des paramètres ne peuvent pas être ajustés ; seuls les paramètres PCIe spécifiques peuvent être modifiés par OTP. Un environnement RC fixe est recommandé. Le diagramme de flux suit.

<!-- Source PDF p.6 -->

![Diagramme des sources chinoises, page 6](/docs/rockchip-pcie-ep/assets/cn-p006-figure-01.webp)

* Diagramme de flux des sources chinoises, page 6*

Notes: les flèches rouges représentent les téléchargements de firmware depuis l'hôte. Flux principal: BootROM complète le dénombrement PCIe et implémente PCIe Boot; l'hôte télécharge Pre-Loader et BootROM l'exécute. Loader exécute plusieurs composants de firmware précoce, normalement ddr.bin pour initialiser DDR et loader.bin mettant en œuvre EP Boot. Le firmware de téléchargement d'hôte contenant des firmwares, algorithmes et autres données à la fin du stade, puis le firmware à la fin du stade. Sur Linux, loader.bin est spl.bin. OS est le firmware à la fin du stade, exécutant le paquet de connexion puces d'interconnexion dans noyau/espace utilisateur.

### 1.3 Flash Boot avec PCIe Bin et EP Boot {#13-flash-boot-with-pcie-bin-and-ep-boot}

Flash Boot est le schéma de démarrage flash RK SOC SPI. En plus du démarrage Flash SPI, la phase Loader intègre PCIe Bin pour une initialisation rapide PCIe et une logique EP Boot afin que l'hôte puisse fournir un firmware à la fin de la phase. Le diagramme de flux suit.

<!-- Source PDF p.7 -->

![Diagramme des sources chinoises, page 7](/docs/rockchip-pcie-ep/assets/cn-p007-figure-01.webp)

* Diagramme de flux des sources chinoises, page 7*

Utilisez SPI Flash comme stockage de démarrage et intégrer PCIe Bin pour une initialisation rapide PCIe; l'hôte fournit le firmware à la fin du stade. La connexion à un PC à usage général est prise en charge.

Les flèches rouges indiquent les téléchargements de firmware initiés par l'hôte. BootROM charge et exécute PCIe Bin/Pre-Loader. PCIe Bin complète le dénombrement de PCIe. Loader exécute le firmware précoce, normalement pcie.bin pour le dénombrement de PCIe, ddr.bin pour l'initialisation DDR et loader.bin avec EP Boot. Le paquet de téléchargements d'hôte fw contenant le firmware ultérieur, algorithmes et autres données, exécute ensuite le firmware ultérieur. Sur Linux loader.bin est spl.bin. OS exécute le paquet de puces connect dans noyau/espace utilisateur.

### 1.4 Démarrage Flash avec la corbeille PCIe {#14-flash-boot-with-pcie-bin}

Flash Boot est le schéma de démarrage flash RK SOC SPI. Dans sa phase Loader, PCIe Bin fournit une initialisation rapide PCIe et prend en charge les PC à usage général. Le stockage local est pris en charge : un système de stockage unique charge le firmware à la fin du stade de SPI Flash ; un système de stockage double utilise SPI Flash comme stockage de démarrage avec un stockage NVMe/eMMC de grande capacité, à partir de laquelle

<!-- Source PDF p.8 -->

firmware est chargé. Voir Rockchip_Developer_Guide_Dual_Storage_CN.pdf pour plus de détails. Le diagramme de flux suit.

![Diagramme source chinois, page 8](/docs/rockchip-pcie-ep/assets/cn-p008-figure-01.webp)

* Diagramme de flux des sources chinoises, page 8*

Les flèches rouges indiquent les téléchargements de firmwares hôtes. BootROM charge PCIe Bin/Pre-Loader; PCIe Bin complète le dénombrement. Loader exécute pcie.bin pour l'énumération, ddr.bin pour l'initialisation DDR et loader.bin pour charger le firmware suivant. OS exécute des puces se connecter dans noyau/espace utilisateur. Le stockage double est pris en charge avec SPI Flash pour boot et NVMe/eMMC comme stockage principal; voir Rockchip_Developer_Guide_Dual_Storage_CN.pdf. La source se termine par indiquer que cela peut s'étendre à SPI Nand Flash Boot, optimisant l'opération de téléchargement du firmware RC vers EP, sans remplir cette explication.

### 1.5 Botte commune {#15-common-boot}

Common Boot est le schéma général de démarrage RK SOC : initialisation et énumération PCIe au stade du noyau. Il ne met pas en œuvre une initialisation PCIe rapide, donc il ne peut pas se connecter aux PC à usage général. Il convient à l'interconnexion de puces RK, cartes EP non standard et cartes-mères RC personnalisables. Le diagramme de flux suit.

<!-- Source PDF p.9 -->

![Diagramme des sources chinoises, page 9](/docs/rockchip-pcie-ep/assets/cn-p009-figure-01.webp)

* Diagramme de flux des sources chinoises, page 9*

## 2 Configuration du matériel {#2-hardware-configuration}

Pour une conception matérielle détaillée, demandez un schéma de référence à RK, par exemple RK_PCIeEP_DEMO_RK3588_LP4XD200P232SD8_V10_20230323RZF.pdf pour RK3588. Adaptez la conception matérielle PCIe EP à la forme réelle du produit.

## 3 configuration DTS {#3-dts-configuration}

```text
/{
    reserved-memory {
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;
        bar0_region: bar0-region@3c000000 {
            reg = <0x0 0x3c000000 0x0 0x00400000>;
        };
        bar2_region: bar2-region@40000000 {
            reg = <0x0 0x40000000 0x0 0x04000000>; # Bar⼤⼩配置：0x04000000Bytes
        };
    };
}

&pcie3x4 {
        compatible = "rockchip,rk3588-pcie-std-ep";
        memory-region = <&bar0_region>, <&bar2_region>;
        memory-region-names = "bar0", "bar2";
        reset-gpios = <&gpio4 RK_PB6 GPIO_ACTIVE_LOW>; # PERST# GPIO配置
        rockchip,ep-power-independent; # PERST# GPIO配置
        status = "okay";
};
```

Paramètres spéciaux pour l'interconnexion de puces RK à fonctionnement indépendant (non requis pour les cartes standard).

1. réinitialiser-gpios = &lt;&gpio3 13 GPIO_ACTIVE_HIGH&gt;; Requis: définit l'entrée PERST# réinitialiser de l'interface PCIe. Pour les appareils à fentes et soudés, localisez cette broche dans le schéma et configurez-la correctement; sinon, l'établissement de liens stables peut être impossible.

2. wake-gpios = &lt;&gpio3 13 GPIO_ACTIVE_HIGH&gt;; Requis : définit la sortie WAKE# de l'interface PCIe. Pour les appareils slotted et soudés, localisez et configurez correctement la broche; sinon, l'hôte ne peut pas être signalé pendant la suspension/resume.

## Configuration de 4 menuconfig {#4-menuconfig-configuration}

```text
CONFIG_PCIE_DW_ROCKCHIP_EP=y
# CONFIG_STRICT_DEVMEM is not set   #建议开发阶段关闭STRICT_DEVMEM限制，⽅便使⽤io命令调试
```

## 5 Configuration du pilote de périphérique {#5-device-driver-configuration}

Le pilote de périphérique PCIe EP (Endpoint) fonctionne sur le complexe racine (RC). Il contrôle les transferts sur le bus et fournit les interfaces du noyau nécessaires aux applications. Les paramètres de Kconfig RK RC suivent.

```text
CONFIG_PCIE_FUNC_RKEP=y
```

Driver général RC-FUNC: le paquet RK Chips Connect supporte la construction d'un module KO; voir chips_connect/patch-kernelx.xx/通用RC-FUNC驱动/.

## 6 Autres paramètres logiciels {#6-other-software-settings}

### 6.1 Notes de développement de logiciels {#61-software-development-notes}

Certains paramètres de la carte EP sont liés : lors du changement d'un emplacement, mettez à jour chaque emplacement connexe. Pour la taille de BAR, ceci inclut l'étape PCIe Bin (système de stockage double) et l'étape SPL.

<!-- Source PDF p.11 -->

### 6.2 Configuration du bac PCIe {#62-pcie-bin-stage-configuration}

PCIe bin initialise seulement le contrôleur PCIe en mode EP, avant l'initialisation dram.bin. Un code pcie.bin et un code source compilé sont fournis pour personnalisation. Le binaire est sous SDK/rkbin/bin/rkxx/; les sources sont sous patch-*/bootloader. Il est recommandé de modifier directement les paramètres pcie.bin; reconstruire à partir de source uniquement pour des modifications spéciales.

#### 6.2.1 Configuration dynamique pcie.bin {#621-dynamic-pciebin-configuration}

pcie.bin permet de modifier l'espace réservé dans le binaire pour les paramètres PCIe communs : PCIe Generation, PCIe lanes, serial baud rate, PCIe id fournisseur et PCIe device id. Utilisez rkbin/tools/pcie_idb_config.sh; l'utilisation de la commande suit.

```text
./tools/pcie_idb_config.sh <soc> <gen> <lanes> <uart_baundary> <vid_l> <vid_h> <did_l> <did_h> <input>
like following:
./tools/pcie_idb_config.sh RK3588 3 4 1500000 87 1d 6a 35 bin/rk35/rk3588_pcie_v*.bin
#vid=0x1d87 did=0x356a
./tools/pcie_idb_config.sh RK3588 3 2 1500000 87 1d 6a 35 bin/rk35/rk3588_pcie_v*.bin
./tools/pcie_idb_config.sh RK3588 3 1 1500000 87 1d 6a 35 bin/rk35/rk3588_pcie_v*.bin
./tools/pcie_idb_config.sh RK3588 3 4 115200  87 1d 6a 35 bin/rk35/rk3568_pcie_v*.bin
./tools/pcie_idb_config.sh RK3568 3 2 1500000 87 1d 6a 35 bin/rk35/rk3588_pcie_v*.bin
```

Si ces paramètres exposés sont insuffisants, personnalisez le code source.

#### 6.2.2 Bâtiment pcie.bin à partir de la source {#622-building-pciebin-from-source}

La source dépend des outils en rkbin. Extraire-le à côté de rkbin/, ou changer les chemins boot_merger et programmer_image_tool dans tools/mk_pcie_idb.sh. Déterminez la chaîne d'outils compilateur à partir de src/platform/common/GCC/Cortex-A.mk:

<!-- Source PDF p.12 -->

```text
#############################################################################
# Cross compiler
#############################################################################
ifneq ($(wildcard ${ROOT_PATH}/../prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.2-2020.11-x86_64-aarch64-none-linux-gnu/bin),)
CROSS_COMPILE   ?= ${ROOT_PATH}/../prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.2-2020.11-x86_64-aarch64-none-linux-bin/aarch64-none-linux-gnu-else ifeq ($(wildcard /opt/prebuilts/gcc/linux-x86/aarch64/arm-gnu-toolchain-11.3.rel1-x86_64-aarch64-none-linux-gnu/bin),)
CROSS_COMPILE   ?= /opt/prebuilts/gcc/linux-x86/aarch64/arm-gnu-toolchain-11.3.rel1-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-else
CROSS_COMPILE   ?= aarch64-none-linux-gnu-endif
```

Commande de construction RK3588 :

```text
./tools/mk_pcie_idb.sh RK3588
```

RK3568:

```text
./tools/mk_pcie_idb.sh RK3588
```

Fichier de sortie : pcie_idb.img

##### 6.2.2.1 Configuration de la PBB {#6221-bsp-configuration}

RK3588 source d'exemple: src/platform/RK3588/bsp/platform.h

```text
#define BOOT_USING_UART_BAUD 1500000                      // 修改波特率，⽀持1500000或115200
```

##### 6.2.2.2 Configuration par défaut de la barre {#6222-default-bar-configuration}

Source : src/driver/pcie/pcie_ep.c. Les valeurs par défaut ci-dessous peuvent être personnalisées sauf BAR4 : BAR0 : 32bits 4MB, flux de commande ; BAR2 : 64bits 64MB, flux de données ; BAR4 : 32bits 1MB, registres EP PCIe, immuables. Les décalages BAR4 permettent l'accès direct au registre RC : 0: DMA ; 0x2000 : iATU ;

<!-- Source PDF p.13 -->

0x20000: tableau MSI-X

##### 6.2.2.3 Configuration de la taille des BAR {#6223-bar-size-configuration}

PCIe_EP_Init() configure les tailles de BAR en utilisant la fonction de redimensionnement de la BAR du contrôleur. Pour BAR SIZE, (bar_id * 0x8) sélectionne l'ID de la barre cible et bit[13:8] configure la taille comme 2^n. La source indique une plage de 1MB (2^0) à 8EB (2^20). Les paramètres BAR0–5 suivent :

```text
writel(0x2c0, resbar_base + 0x8 + 0 * 0x8);
writel(0x2c0, resbar_base + 0x8 + 1 * 0x8);
writel(0x6c0, resbar_base + 0x8 + 2 * 0x8);
writel(0x6c0, resbar_base + 0x8 + 3 * 0x8);
writel(0x0c0, resbar_base + 0x8 + 4 * 0x8); /* wired register */
writel(0x6c0, resbar_base + 0x8 + 5 * 0x8);
```

Configurez les attributs BAR en utilisant des macros prédéfinies : 32bit ou 64bit, avec ou sans PREFETCH.

```text
    rockchip_pcie_ep_set_bar_flag(dbi_base, 0, PCI_BASE_ADDRESS_MEM_TYPE_32);
    rockchip_pcie_ep_set_bar_flag(dbi_base, 2, PCI_BASE_ADDRESS_MEM_PREFETCH |
PCI_BASE_ADDRESS_MEM_TYPE_64);
    rockchip_pcie_ep_set_bar_flag(dbi_base, 4, PCI_BASE_ADDRESS_MEM_TYPE_32);
```

Désactiver les barres inutilisées:

```text
//writel(0x0, dbi_base + 0x100000 + 0x10 + 0 * 4);
writel(0x0, dbi_base + 0x100000 + 0x10 + 1 * 4); /* BAR1 disabled */
//writel(0x0, dbi_base + 0x100000 + 0x10 + 2 * 4);
//writel(0x0, dbi_base + 0x100000 + 0x10 + 3 * 4);
//writel(0x0, dbi_base + 0x100000 + 0x10 + 4 * 4);
writel(0x0, dbi_base + 0x100000 + 0x10 + 5 * 4);  /* BAR5 disabled */
```

La taille de la BAR de PCIe Bin est un paramètre lié. Mettre à jour les paramètres de la BAR de PCIe Bin (dual storage), SPL et noyau ensemble.

##### 6.2.2.4 Configuration de la cartographie BAR {#6224-bar-mapping-configuration}

RK3588 source d'exemple: src/platform/RK3588/bsp/platform.h

```text
#define BOOT_USING_PCIE_EP_BAR0_CPU_ADDRESS 0x3C000000    // 调整Bar0映射地址
```

Mise en œuvre du code:

<!-- Source PDF p.14 -->

```text
HAL_PCIE_InboundConfig(pcie, 0, 0, BOOT_USING_PCIE_EP_BAR0_CPU_ADDRESS);
```

La cartographie de la BAR en phase PCIe.bin est indépendante de la cartographie en phase Kernel; différentes régions peuvent être cartographiées au besoin.

##### 6.2.2.5 Configuration du mode PHY {#6225-phy-mode-configuration}

RK3588 combine phy0/1 par défaut pour Gen3x4. Il supporte la division en Gen3x2, Gen3x2, Gen3x1 comme indiqué dans la source. RK3588 PCIe PHY 3x2 exemple:

```text
diff --git a/src/hal/lib/bsp/RK3588/hal_bsp.c b/src/hal/lib/bsp/RK3588/hal_bsp.c
index 4a6c2e6..f03995b 100644
--- a/src/hal/lib/bsp/RK3588/hal_bsp.c
+++ b/src/hal/lib/bsp/RK3588/hal_bsp.c
@@ -123,7 +123,7 @@ const struct HAL_UART_DEV g_uart9Dev =
 #ifdef HAL_PCIE_MODULE_ENABLED
 const struct HAL_PHY_SNPS_PCIE3_DEV g_phy_pcie3Dev =
 {
-    .phyMode = PHY_MODE_PCIE_AGGREGATION,
+    .phyMode = PHY_MODE_PCIE_NANBNB,
 };

 struct HAL_PCIE_DEV g_pcieDev =
```

Exemple de RK3588 PCIe PHY 3x1 :

```text
diff --git a/src/hal/lib/bsp/RK3588/hal_bsp.c b/src/hal/lib/bsp/RK3588/hal_bsp.c
index 4a6c2e6..f03995b 100644
--- a/src/hal/lib/bsp/RK3588/hal_bsp.c
+++ b/src/hal/lib/bsp/RK3588/hal_bsp.c
@@ -123,7 +123,7 @@ const struct HAL_UART_DEV g_uart9Dev =
 #ifdef HAL_PCIE_MODULE_ENABLED
 const struct HAL_PHY_SNPS_PCIE3_DEV g_phy_pcie3Dev =
 {
-    .phyMode = PHY_MODE_PCIE_AGGREGATION,
+    .phyMode = PHY_MODE_PCIE_NABIBI,
 };

 struct HAL_PCIE_DEV g_pcieDev =
```

<!-- Source PDF p.15 -->

#### 6.2.3 Emballage et programmation de la boîte PCIe {#623-pcie-bin-packaging-and-programming}

##### 6.2.3.1 Programmation avec des outils logiciels {#6231-programming-with-software-tools}

1. Convertir pcie.bin en pcie_idb.img.

```text
#⽣成 loader
./tools/boot_merger RKBOOT/RK3588MINIALL_PCIE_EP.ini
$git:(master) $ ls rk3588_pcie_loader_v1.00.bin
rk3588_pcie_loader_v1.00.bin

#spinand 制作 idb，要求使⽤ spinand type 做对⻬
./tools/programmer_image_tool -i rk3588_pcie_loader_v1.00.bin -b 128 -p 2 -t spinand -o ./
#emmc
./tools/programmer_image_tool -i rk3588_pcie_loader_v1.00.bin -t emmc -o ./

#制作双备份的 pcie_idb.img
cat idblock.img > pcie_idb.img
cat idblock.img >> pcie_idb.img
rm idblock.img
```

2. Pour la programmation d'images séparées, ajoutez une partition pcie_idb : eMMC adresse de démarrage flash 0x40; SPI adresse de démarrage flash 0x100. Activez CLOSE_CHECK_IDB=TRUE dans l'outil de programmation config.ini. Entrez le mode Maskrom et cliquez sur le bouton de programmation.

3. Pour un paquet complet, ajoutez pcie_idb à la table de partition. L'exemple est eMMC; SPI NAND utilise une adresse différente.

```text
CMDLINE:
mtdparts=rk29xxnand:0x00000400@0x00000040(pcie_idb),0x00000800@0x00002000(security),0x00002000@0x00004000(uboot),0x00010000@0x00006000(boot),0x00064000@0x00016000(rootfs),-@0x0007a000(userdata:grow)
```

Modifier le fichier de paquets: tools/linux/Linux_Pack_Firmware/rockdev/rk3588-package-file-nvr-emmc / spi-nand.

```text
package-file    package-file
bootloader      Image/MiniLoaderAll.bin
pcie_idb        Image/pcie_idb.img    #添加pcie_idb⽂件
parameter       Image/parameter.txt
uboot           Image/uboot.img
boot            Image/boot.img
rootfs          Image/rootfs.img
userdata        Image/userdata.img
```

Exécutez build_emmc.sh pour construire update.img et programmez-le.

<!-- Source PDF p.16 -->

##### 6.2.3.2 Programmation avec un programmeur {#6232-programming-with-a-programmer}

Consultez la programmation du firmware de carte EP.

### 6.3 Configuration de l'étape SPL {#63-spl-stage-configuration}

#### 6.3.1 Configuration de Kconfig {#631-kconfig-configuration}

Cette fonctionnalité SPL a les trois entrées Kconfig ci-dessous. Les produits nécessitant EP Boot doivent sélectionner les trois; les produits sans EP Boot n'ont besoin que de SPL_PCIE_EP_SUPPOR, comme l'écrit la source.

```text
CONFIG_SPL_PCIE_EP_SUPPORT=y
CONFIG_SPL_RAM_SUPPORT=y
CONFIG_SPL_RAM_DEVICE=y
```

#### 6.3.2 Configuration par défaut de la barre {#632-default-bar-configuration}

Démo par défaut, personnalisable sauf BAR4: BAR0: 32bits 4MB, flux de commande; BAR2: 64bits 64MB, flux de données; BAR4: 32bits 1MB, registres EP PCIe, immuable. BAR4 offset accessible directement depuis RC: 0: DMA; 0x2000: iATU; 0x20000: MSI-X table.

#### 6.3.3 Configuration de la taille de la barre {#633-bar-size-configuration}

pcie_bar_init() définit la taille de la BAR en utilisant la BAR redimensionnée. La valeur de la taille du bit de registre décalé + 0x8[13:8] est définie comme 2^n; la source spécifie 1MB (2^0) à 8EB (2^20):

```text
/* Resize BAR0 to support 4M 32bits */
resbar_base = dbi_base + 0x2e8;
writel(0xfffff0, resbar_base + 0x4);
writel(0x2c0, resbar_base + 0x8);
/* BAR2: 64M 64bits */
writel(0xfffff0, resbar_base + 0x14);
writel(0x6c0, resbar_base + 0x18);
/* BAR4: Fixed for EP wired register, 2M 32bits */
writel(0xfffff0, resbar_base + 0x24);
writel(0xc0, resbar_base + 0x28);
```

<!-- Source PDF p.17 -->

Configurer les attributs BAR avec des macros prédéfinies : 32bit/64bit et PREFETCH.

```text
        rockchip_pcie_ep_set_bar_flag(dbi_base, 0, PCI_BASE_ADDRESS_MEM_TYPE_32);
        rockchip_pcie_ep_set_bar_flag(dbi_base, 2, PCI_BASE_ADDRESS_MEM_PREFETCH |
PCI_BASE_ADDRESS_MEM_TYPE_64);
        rockchip_pcie_ep_set_bar_flag(dbi_base, 4, PCI_BASE_ADDRESS_MEM_TYPE_32);
```

Désactiver les barres inutilisées:

```text
/* Close bar1 bar3 bar5 */
writel(0x0, dbi_base + 0x100000 + 0x14);
//writel(0x0, dbi_base + 0x100000 + 0x18);
writel(0x0, dbi_base + 0x100000 + 0x1c);
//writel(0x0, dbi_base + 0x100000 + 0x20);
writel(0x0, dbi_base + 0x100000 + 0x24);
/* Close ROM BAR */
writel(0x0, dbi_base + 0x100000 + 0x30);
```

La taille de la BAR SPL est liée à la PCIe Bin (doublon de stockage), la SPL et les paramètres de la BAR Kernel; mettre à jour tous ensemble.

#### 6.3.4 Configuration de la cartographie BAR {#634-bar-mapping-configuration}

pcie_inbound_config() map chaque BAR dans une région de mémoire interne. Changez RKEP_BAR0_ADDR et RKEP_BAR2_ADDR pour changer les adresses cibles.

```text
/* BAR0: RKEP_BAR0_ADDR */
writel(RKEP_BAR0_ADDR, base + PCIE_ATU_CPU_ADDR_LOW);
writel(0, base + PCIE_ATU_CPU_ADDR_HIGH);
writel(0, base + PCIE_ATU_UNR_REGION_CTRL1);
/* PCIE_ATU_UNR_REGION_CTRL2 */
writel(PCIE_ATU_ENABLE | PCIE_ATU_BAR_MODE_ENABLE | (0 << 8),
       base + PCIE_ATU_UNR_REGION_CTRL2);
```

La cartographie de la BAR des PLS est indépendante de la cartographie du noyau; différentes régions peuvent être cartographiées.

#### 6.3.5 Configuration du mode PHY {#635-phy-mode-configuration}

La démo utilise le contrôleur 0xfe150000 en mode PCIe3x4, de sorte que le PHY a également quatre voies. Comme le PHY peut être divisé, changez pcie_cru_init() pour un autre mode. Pour 2lane+2lane, changer PHY_MODE_PCIE_AGGREGATION en PHY_MODE_PCIE_NANBNB ou une autre valeur appropriée:

<!-- Source PDF p.18 -->

RK3588 PCIe PHY 3x2 exemple:

```text
diff --git a/arch/arm/mach-rockchip/spl_pcie_ep_boot.c b/arch/arm/mach-rockchip/spl_pcie_ep_boot.c
index 8b054d91558..54f9d22cde2 100644
--- a/arch/arm/mach-rockchip/spl_pcie_ep_boot.c
+++ b/arch/arm/mach-rockchip/spl_pcie_ep_boot.c
@@ -384,7 +384,7 @@ static void pcie_board_init(void)
 #define PHY_MODE_PCIE_NABINB   2       /* P1:PCIe3x1*2 + P0:PCIe3x2 */
 #define PHY_MODE_PCIE_NABIBI   3       /* P1:PCIe3x1*2 + P0:PCIe3x1*2 */

-#define PHY_MODE_PCIE                  PHY_MODE_PCIE_AGGREGATION
+#define PHY_MODE_PCIE                  PHY_MODE_PCIE_NANBNB

 #define CRU_BASE_ADDR                  0xfd7c0000
 #define CRU_SOFTRST_CON32              (CRU_BASE_ADDR + 0x0a80)
```

Exemple de RK3588 PCIe PHY 3x1 :

```text
diff --git a/arch/arm/mach-rockchip/spl_pcie_ep_boot.c b/arch/arm/mach-rockchip/spl_pcie_ep_boot.c
index 8b054d91558..54f9d22cde2 100644
--- a/arch/arm/mach-rockchip/spl_pcie_ep_boot.c
+++ b/arch/arm/mach-rockchip/spl_pcie_ep_boot.c
@@ -384,7 +384,7 @@ static void pcie_board_init(void)
 #define PHY_MODE_PCIE_NABINB   2       /* P1:PCIe3x1*2 + P0:PCIe3x2 */
 #define PHY_MODE_PCIE_NABIBI   3       /* P1:PCIe3x1*2 + P0:PCIe3x1*2 */

-#define PHY_MODE_PCIE                  PHY_MODE_PCIE_AGGREGATION
+#define PHY_MODE_PCIE                  PHY_MODE_PCIE_NABIBI

 #define CRU_BASE_ADDR                  0xfd7c0000
 #define CRU_SOFTRST_CON32              (CRU_BASE_ADDR + 0x0a80)
```

#### 6.3.6 Configuration du démarrage EP {#636-ep-boot-configuration}

EP attend le firmware et l'exécute, nécessitant un accord avec RC sur le protocole de téléchargement et entre les étapes de BootLoader sur les emplacements du firmware. Les téléchargements utilisent pcie_wait_for_fw(); les emplacements des stades ultérieurs utilisent pcie_update_atags(). Modifier les adresses ci-dessous seulement lorsque les commandes et adresses RC/EP et les emplacements du firmware inter-étapes restent cohérents. Ne les modifiez pas sans comprendre tout le flux. RC d'abord télécharge le firmware vers les emplacements spécifiés, puis envoie la commande exécuter.

1. Lieu de téléchargement agréé pour deux images firmware :

<!-- Source PDF p.19 -->

| Firmware | Formater | Sommaire | Adresse de téléchargement |
| --- | --- | --- | --- |
| uboot.img | FIT | ATF et U-Boot | BAR2+0 |
| boot.img | FIT | Amandes, DTB, ramdisk | BAR2+0x400000 |

2. Commande d'exécution du firmware :

| Commande | Lieu | Valeur | Mesures à prendre |
| --- | --- | --- | --- |
| CMD_LOADER_RUN | BAR0 + 0x400 | 0x524b4501 | Exécuter le firmware téléchargé |

Parmi les deux images téléchargées par RC, SPL (l'environnement EP Boot) analyse et exécute directement uboot.img. Un RAM_PARTITION spécifique à RK passe l'emplacement boot.img à U-Boot. pcie_update_atags() définit le démarrage de la partition de démarrage RAM et SIZE. Par défaut BAR2 est 64M : le premier 4M est pour uboot.img, le reste 60M pour boot.img, permettant au processeur RC d'écrire directement dans BAR2. Si cela ne suffit pas, RC peut invoquer EP DMA pour télécharger sans la limite de taille BAR2; mettre à jour la taille RAM_PARTITION de façon cohérente.

#### 6.3.7 Configuration du SRNS {#637-srns-configuration}

Pour les conceptions supportant les horloges de référence SRNS, activez la macro suivante. EP utilise ensuite son horloge de référence interne 100MHz sans compter sur une horloge externe.

```text
/* SRNS: Use Seperate refclk(internal clock) instead of from RC */
// #define PCIE_ENABLE_SRNS_PLL_REFCLK
```

Les paramètres SRNS SPL sont liés : mettre à jour la PCIe Bin SRNS (doublage), les paramètres SRNS SPL (formulation de la source) et le SRNS noyau ensemble.

### 6.4 Configuration de l'étage du noyau {#64-kernel-stage-configuration}

#### 6.4.1 Configuration de la taille des BAR {#641-bar-size-configuration}

rockchip_pcie_resize_bar définit les tailles de BAR par redimensionner BAR. Dans le registre offset+0x8, bit[13:8] sélectionne la taille comme 2^n; la source indique 1MB (2^0) à 8EB (2^20). Utilisez des macros prédéfinies pour les attributs 32bit/64bit et PREFETCH:

```text
/* Resize BAR0 4M 32bits, BAR2 64M 64bits-pref, BAR4 1MB 32bits */
bar = BAR_0;
dw_pcie_writel_dbi(pci, resbar_base + 0x4 + bar * 0x8, 0xfffff0);
dw_pcie_writel_dbi(pci, resbar_base + 0x8 + bar * 0x8, 0x2c0);
rockchip_pcie_ep_set_bar_flag(rockchip, bar, PCI_BASE_ADDRESS_MEM_TYPE_32);

bar = BAR_2;
dw_pcie_writel_dbi(pci, resbar_base + 0x4 + bar * 0x8, 0xfffff0);
dw_pcie_writel_dbi(pci, resbar_base + 0x8 + bar * 0x8, 0x6c0);
rockchip_pcie_ep_set_bar_flag(rockchip, bar,PCI_BASE_ADDRESS_MEM_PREFETCH |
PCI_BASE_ADDRESS_MEM_TYPE_64);

bar = BAR_4;
dw_pcie_writel_dbi(pci, resbar_base + 0x4 + bar * 0x8, 0xfffff0);
dw_pcie_writel_dbi(pci, resbar_base + 0x8 + bar * 0x8, 0xc0);
rockchip_pcie_ep_set_bar_flag(rockchip, bar, PCI_BASE_ADDRESS_MEM_TYPE_32);
```

Désactiver les barres inutilisées:

```text
/* Disable BAR1 BAR5*/
bar = BAR_1;
dw_pcie_writel_dbi(pci, PCIE_TYPE0_HDR_DBI2_OFFSET + 0x10 + bar * 4, 0);
bar = BAR_5;
dw_pcie_writel_dbi(pci, PCIE_TYPE0_HDR_DBI2_OFFSET + 0x10 + bar * 4, 0);
```

La taille de la BAR du noyau est liée : mettre à jour la benne PCIe (doublage), les tailles SPL et la BAR du noyau ensemble. La cartographie des BAR du noyau est indépendante de la LS et peut cartographier différentes régions.

#### 6.4.2 Configuration de la cartographie des BAR {#642-bar-mapping-configuration}

Chaque BAR est cartographiée dans une région de mémoire interne; changez le DTS pour changer les adresses cibles.

```text
reserved-memory {
       #address-cells = <2>;
       #size-cells = <2>;
       ranges;
       bar0_region: bar0-region@3c000000 {
                reg = <0x0 0x3c000000 0x0 0x00400000>;
       };
       bar2_region: bar2-region@40000000 {
                reg = <0x0 0x40000000 0x0 0x04000000>;
       };
};
```

Les mappages de mémoire bar1/bar5 supplémentaires sont pris en charge et activent automatiquement bar1/5. Si PCIe Bin/SPL initialise PCIe, commentez le code de désactivation bar1/5 tel que décrit dans la configuration de taille BAR.

<!-- Source PDF p.21 -->

#### 6.4.3 Configuration du SRNS {#643-srns-configuration}

Le support SRNS est fourni sous forme de patch : obtenir 0001-TEST-kernel5.10-rk3588-SRNS.patch du paquet développement. Les paramètres SRNS du noyau sont liés à la PCIe Bin SRNS (dual stockage) et SPL SRNS-size paramètres (texte source); les mettre à jour ensemble.

### 6.5 firmware de construction de cartes EP {#65-building-ep-card-firmware}

Appliquez les correctifs appropriés selon le répertoire patch, puis choisissez le scénario. Flash Boot avec PCIe Bin, stockage unique: ajouter pcie_idb et mettre à jour pcie_idb.img; ajouter normal_idb et mettre à jour normal_idb.img automatiquement via MiniLoaderAll.bin; construire les autres images de partition et update.img normalement. Double stockage : suivez le chapitre du double stockage de Rockchip_Developer_Guide_Dual_Storage_CN.pdf de RK PCIe EP. Le SDK ne charge pas par défaut le firmware du double stockage dans update.img. Utilisez les outils/dual_storage, copiez les images de partition comme décrit dans tools/dual_storage/README.txt et lancez build.sh. Flash Boot avec PCIe Bin et EP Boot, PC général: ajouter pcie_idb/pcie_idb.img et normal_idb/normal_idb.img (ce dernier automatiquement via MiniLoaderAll.bin); l'hôte fournit le firmware restant. Pour RK RC, l'intégration PCIe Bin peut être omise; SPL seul implémente EP Boot, EP stockage détient seulement Miniloader, et l'hôte fournit le reste. Boot commun : construire des images de partition et update.img normalement sans paramètres spéciaux.

<!-- Source PDF p.22 -->

### 6.6 Logiciel de programmation de la carte EP {#66-programming-ep-card-firmware}

Stockage unique : la programmation du firmware est identique à celle du firmware normal ; suivez le chapitre clignotant de la documentation de libération de puce. Double stockage: voir -RK PCIe EP firmware packaging à double stockage en Rockchip_Developer_Guide_Dual_Storage_CN.pdf.

### 6.7 Carte EP OTA {#67-ep-card-ota}

Les mises à jour de partitions utilisent la table de partition pour créer des nœuds périphériques du noyau; l'espace utilisateur écrit des nœuds sous /dev/ pour mettre à jour des partitions. Utilisez le mode de récupération RK OTA ou une solution personnalisée qui écrit ces nœuds de périphérique.

1. Flash Boot avec PCIe Bin OTA. Stockage unique: normale OTA, suivant docs\Linux\Recovery\ Rockchip_Developer_Guide_Linux_Recovery_CN.pdf - Oui. Double stockage: voir -rK PCIe EP double stockage OTA mise à jour Rockchip_Developer_Guide_Dual_Storage_CN.pdf.

2. Le moteur EP Boot n'a qu'une partition de chargeur, qui doit être ajoutée à la table de partition. NOR: se référer à la carte EP OTA &gt; double stockage &gt; NOR Uboot configuration de partition. EMMC: se référer à la section dual-stockage EMMC et ajouter le chargeur directement à la table de partition. RK OTA ne peut pas mettre à jour seul le chargeur; implémenter séparément. Mettre à jour le chargeur n'est pas recommandé en raison du risque élevé. MiniLoaderAll.bin et parameter.txt ne peuvent pas être écrits directement sur /dev/ nœuds; les convertir en fichiers binaires d'abord.

## 7 Dépannage {#7-troubleshooting}

### 7.1 Dépannage des démarrages de carte EP {#71-ep-card-boot-troubleshooting}

Sortie en phase SPL de la carte EP:

<!-- Source PDF p.23 -->

```text
U-Boot SPL board init
RKEP: Init PCIe EP
RKEP: 175301 - PHY Mode 0x4
RKEP: 176542 - RefClock in common clock_mode
RKEP: 187578 - BAR0: 0x3c000000
RKEP: 187848 - BAR2: 0x010000000
RKEP: 188227 - init PCIe fast Link up
RKEP: 208576 - Link up 230011
RKEP: 243683 - Done
```

Si l'exécution s'arrête à -RKEP: Init PCIe EP-, le dénombrement a généralement échoué. Vérifiez l'horloge de référence EP, la puissance 12V et la sortie de PERST#. La sortie en phase de noyau de carte EP suit.

```text
[root@RK3588:/]# dmesg | grep pci
[    3.371073] rk-pcie-ep fe150000.pcie: bar0: assigned [0x3c000000-3c3fffff]
[    3.371890] rk-pcie-ep fe150000.pcie: bar2: assigned [0x40000000-43ffffff]
[    3.371901] rk-pcie-ep fe150000.pcie: no vpcie3v3 regulator found
[    3.371918] rk-pcie-ep fe150000.pcie: already linkup
[    3.372001] rk-pcie-ep fe150000.pcie: register misc device pcie_ep
[    3.725930] ehci-pci: EHCI PCI platform driver
[    3.869983] pcie30_avdd1v8: supplied by avcc_1v8_s0
[    3.870541] pcie30_avdd0v75: supplied by avdd_0v75_s0
```

Sortie du module de pilote de périphérique EP:

```text
rk3588_s:/ # dmesg | grep rkep
[    2.278964] pcie-rkep 0000:01:00.0: success to request msi irq
    # 成功申请MSI 中断 log
[    2.280601] pcie-rkep 0000:01:00.0: successfully allocate continuouse buffer for
userspace   # 成功预留⽤⼾内存，默认不开
[    2.280619] pcie-rkep 0000:01:00.0: vid=1d87
    # 正常访问EP卡config空间
[    2.280625] pcie-rkep 0000:01:00.0: did=356a
[    2.280629] pcie-rkep 0000:01:00.0: obj_info magic=524b4550, ver=100
    # 正常访问EP卡bar空间
```

### 7.2 Manipulation des défauts {#72-fault-handling}

L'instabilité du système et les interférences externes peuvent causer des défauts dans les produits. PCIe inclut la protection contre les interférences, CRC aux couches de protocole et retransmission sur les erreurs; la source décrit ces derniers comme assurant une sortie correcte du contrôleur. Défauts que le contrôleur PCIe ne peut pas récupérer d'exiger des mesures supplémentaires pour maintenir le fonctionnement de l'appareil.

<!-- Source PDF p.24 -->

#### 7.2.1 État de santé du PE {#721-ep-health-status}

Exécutez un petit programme EP représentant la santé des appareils, mis à jour simplement par les tiques. RC le lit pour déterminer si EP fonctionne normalement. La démo réserve BAR0 espace pour les mises à jour et les requêtes de l'état de santé.

#### 7.2.2 Chien de garde {#722-watchdog}

RK3588 a un chien de garde pour la remise automatique sur les défauts du système. L'alimenter à partir du programme santé-statut permet de se réinitialiser lorsque ce programme s'arrête. La formulation source indique que le module EP PCIe est anormal et que d'autres défauts du module accrochent le système; cette formulation diagnostique doit être vérifiée. Le logiciel RC ne sait pas si une réinitialisation a été lancée par EP. La couche physique PCIe se reconnecte ensuite, mais EP doit restaurer les registres programmés RC comme les adresses BAR avant que la communication puisse reprendre.

#### 7.2.3 Réinitialisation à chaud {#723-hot-reset}

La source appelle ce signal Host Reset dans le texte sous Hot Reset. Il est défini par PCIe et voyage sur des voies de données normales. Le contrôleur EP le détecte et s'interrompt. Le matériel répond automatiquement à HotReset en réinitialisant les registres liés à BAR, de sorte que le gestionnaire d'interruption doit initialiser EP de nouveau pour restaurer les paramètres corrects BAR et ATU.

#### 7.2.4 Réinitialisation des chaleurs (PERST) {#724-warm-reset-perst}

PERST réinitialise le module PCIe de manière indépendante. Observations montrer le redémarrage x86 affirme PERST sans faire de vélo puissance PCIe-slot. EP doit donc se réinitialiser complètement sur PERST. La recommandation RK est une connexion directe à RK3588 et PNOR PMIC pour obtenir un équivalent puissance sur remise en marche. Lorsque RC est contrôlable et cette exigence est plus faible, PERST peut être une interruption GPIO dont le gestionnaire déclenche la réinitialisation globale RK3588 dans le logiciel.

#### 7.2.5 Réinitialisation à froid (puissance à la réinitialisation) {#725-cold-reset-power-on-reset}

La réinitialisation de l'alimentation correspond à la séquence de démarrage du périphérique.

#### 7.2.6 Réinitialisation et suspension/reprise avec interconnexion RK à puces à moteur indépendant {#726-reset-and-suspendresume-with-independently-powered-rk-chip-interconnection}

Exigences matérielles/logiciels: RC a besoin d'un WAKE# GPIO dans le domaine PMU IO avec le réveil GPIO mis en œuvre indépendamment de PCIe. Augmentez le rockchip, attendez-pour-lien-ms pour couvrir le timing de puissance EP, basé sur le temps de démarrage EP réel; voir Rockchip_Developer_Guide_PCIe_CN.pdf. EP doit mettre en œuvre WAKE# et PERST# GPIOs comme décrit dans les paramètres spéciaux d'interconnexion RK alimentés de façon indépendante sous configuration Kernel-stade.

<!-- Source PDF p.25 -->

Fournir un signal de réinitialisation EP pour la récupération matérielle exceptionnelle et permettre à Watchdog pour la récupération de logiciels. Cette conception de référence nécessite des tests de stress dédiés en raison de ses flux personnalisés de matériel/logiciel; l'adapter à l'expérience du projet et aux exigences. Reset flows: lorsque RC réinitialise pendant que EP reste propulsé, RC userspace avise EP, désinitialise les services (voir notification de logiciels-message), réinitialise RC et réinitialise les services. Lorsque EP réinitialise pendant que RC reste propulsé, RC userspace avise EP, désinitialise les services, réinitialise EP et réinitialise, y compris RC PCIe rescan. Suspend/résume: avec EP propulsé, RC avise EP, désinitialise les services, suspend/reprises et réinitialise y compris rescan. Avec RC propulsé, EP avise RC, désinitialise les services, suspend/reprise et réinitialise y compris RC rescan. Pour les deux, utilisez une séquence ordonnée comme RC suspend → EP suspend → EP recommend → RC recommend. EP avise RC de suspendre et utilise WAKE# pour réveiller RC.

{% endraw %}
