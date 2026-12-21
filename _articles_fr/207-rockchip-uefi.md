---
title: Guide du développeur de Rockchip UEFI
description: Guide du développeur de Rockchip UEFI — RK3588, V1.4.0
excerpt: Guide du développeur de Rockchip UEFI
translation_key: 207-rockchip-uefi
slug: 207-rockchip-uefi
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK3588
- UEFI
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide du développeur de Rockchip UEFI

Référence de la plate-forme ArmSoM, source RK-KF-YF-935 V1.4.0 pour son SDK/EVB Linux RK3588. Ne copiez pas les partitions EVB, GPIO, ni les réglages de réinitialisation à l'aveugle sur une carte ArmSoM ; vérifiez le schéma, le TRM et le SDK/BSP. Les exemples de noyau contiennent 5.10.66/5.10.84-1; aucune libération uniforme de SDK n'est spécifiée. Aucun flash, enregistrement écrit ou tests matériels n'ont été effectués.

Les sources principales appariées sont 12 pages chacune, à la fois V1.4.0; les cinq chapitres et le code sont conservés. La copie chinoise de 10 pages sous RK3588/UEFI a été comparée et possède le même contenu technique, donc aucun article en double n'est créé. ZH utilise deux chiffres de source chinoise; EN/RU/DE utilise deux chiffres de source anglaise. Les orthographes sources mélangent boot_uef.img/boot_uefi.img et boot//u-boot/; elles sont conservées en attente de vérification, et non devinées silencieusement. Les énoncés de support tels que UEFI+ACPI se réfèrent uniquement à la version source.

## 1. Code Introduction {#1-code-introduction}

Le SDK Linux RK3588 a intégré le code UEFI. Veuillez vérifier s'il y a un répertoire uefi dans le SDK. Les répertoires connexes sont les suivants:

1. Plaques de protection/silicon/puce

```text
├── Applications  //Test Demo and Tool
├── Drivers   //General driver
├── Include   //General header file
├── Library   //General library
├── RK3568   //is only for RK3568 IP driver, etc.
├── RK3588   //is only for RK3588 IP driver, etc.
├── Rockchip.dsc.inc   //General configuration
├── Rockchip.fdf.inc   //General configuration
└── RockchipPkg.dec    //General configuration
```

2. Plaques/plateforme/puce de rupture

```text
├── DeviceTree
│   └── rk3588.dtb   // Device tree file, copied from
kernel/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4-v10-linux.dtb
├── RK3568
└── RK3588
    ├── AcpiTables
    ├── BootGraphicsResourceTableDxe
    ├── Include
    ├── Library
    ├── LogoDxe
    ├── RK3588.dec
    ├── RK3588.dsc
    ├── RK3588Dxe
    ├── RK3588.fdf
    └── RK3588GpioDxe
```

## 2. Établissement de l'UEFI {#2-uefi-compilation}

RK3588 Linux SDK fournit les deux méthodes de compilation suivantes. Exécuter le script dans le répertoire uefi :

```text
./make.sh rk3588 #Build rk3588 by default
```

Ou utilisez le script build.sh dans le répertoire racine SDK :

```text
./build.sh uefi
```

Les variables d'environnement de EDK2 ont été configurées dans le script. Pendant le processus de compilation, u-boot sera reconstruit. Après la compilation, le firmware UEFI: uboot_uefi.img et RK3588_NOR_FLASH.img seront générés dans le répertoire courant. Gravez ce fichier sur la partition uboot. Veuillez sélectionner uboot_uefi.img pour le démarrage de la carte à partir de eMMC, et sélectionnez RK3588_NOR_FLASH.img pour le démarrage de la carte à partir de SPI Nor Flash. Actuellement, RK3588 prend en charge le démarrage de l'UEFI + DTB uniquement et ne supporte pas le mode de démarrage de l'UEFI + ACPI. Lorsque build.sh uefi est en cours de compilation, le fichier Kernel DTB sera copié dans le répertoire UEFI, de sorte que la compilation Kernel doit être terminée avant de compiler UEFI. Si elle est compilée avec make.sh dans le répertoire UEFI, vous devez copier manuellement le fichier dtb vers uefi/edk2-platforms/Platform/Rockchip/DeviceTree/rk3588.dtb:

```text
$cp kernel/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4-v10-linux.dtb uefi/edk2-platforms/Platform/Rockchip/DeviceTree/rk3588.dtb
```

## 3. Brûle {#3-burn}

Les façons de graver le firmware pour le démarrage de la carte à partir de eMMC et SPI Nor Flash sont différentes: Démarrer à partir de eMMC

![Boîte de dialogue clignotante à partir de la source anglaise](/docs/rockchip-uefi/assets/en-p005-figure-01.webp)

Le démarrage de la carte depuis eMMC nécessite un fichier paramètre, donc au moins les 3 fichiers suivants sont nécessaires pour être gravés :

```text
u-boot/rk3588_spl_loader_v1.07.111.bin
parameter.txt
uefi/uboot_uefi.img
```

L'adresse de uboot_uefi.img est déterminée par l'adresse de départ de la partition uboot dans le fichier parameter.txt. L'adresse de gravure du firmware UEFI définie dans la parameter.txt suivante est 0x4000, la taille ne peut pas dépasser 0x2000, avec l'unité 512 Byte.

```text
FIRMWARE_VER: 1.0
MACHINE_MODEL: RK3588
MACHINE_ID: 007
MANUFACTURER: RK3588
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 0xffffffff
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT
CMDLINE: mtdparts=rk29xxnand:0x00002000@0x00004000(uboot),0x00002000@0x00006000(misc),0x00020000@0x00008000(boot),0x00040000@0x00028000(recovery),0x00010000@0x00068000(backup),0x01c00000@0x00078000(rootfs),0x00040000@0x01c78000(oem),-@0x01d18000(userdata:grow)
uuid:rootfs=614e0000-0000-4b53-8000-1d28000054a9
uuid:boot=7A3F0000-0000-446A-8000-702F00006273
```

Démarrage de SPI ni Flash

![Boîte de dialogue clignotante à partir de la source anglaise](/docs/rockchip-uefi/assets/en-p006-figure-01.webp)

La façon de graver le firmware pour SPI Nor Flash est différente de eMMC, aucun fichier de paramètres n'est requis:

```text
boot/rk3588_spl_loader_v1.07.111.bin
uefi/RK3588_NOR_FLASH.img
```

Remarquez la zone rouge de l'image ci-dessus.

## 4. Démarrage {#4-booting}

Il y a deux façons de démarrer dans le système: démarrage Android et démarrage Grub, les deux modes de démarrage suivants seront introduits respectivement.

### 4.1 démarrage Android {#41-android-boot}

Le mode de démarrage Android est similaire au mode de démarrage Linux général RK3588, les différences sont les suivantes : Remplacer l'uboot et le démarrage d'origine par uboot_uefi.img et boot_uef.img, et garder d'autres partitions inchangées ; Ajouter l'UUID de la partition de démarrage au paramètre. Exécuter build.sh, le noyau va construire directement et générer boot_uefi.img pour graver sur la partition de démarrage. La différence entre boot_uefi.img et boot.img est que la deuxième section contient dtb au lieu de resource.img.

#### 4.1.1 Confirmation de la partition de démarrage {#411-boot-partition-confirmation}

Le boot_uefi.img pour le démarrage de l'UEFI exige que le GUID de GPT et d'autres informations confirment la partition, de sorte qu'en plus du fichier de paramètres général, la ligne d'information suivante est nécessaire pour spécifier le GUID de la partition de démarrage:

```text
uuid:boot=7A3F0000-0000-446A-8000-702F00006273
```

En outre, veuillez confirmer le décalage et la taille de la partition de démarrage. La définition détaillée de la partition est la variable PcdAndroidBootDevicePath dans uefi/edk2-platforms\Platform\Rockchip\RK3588\RK3588.dsc, assurez-vous que l'UUID, offset et la taille ici doivent correspondre au fichier de paramètre un par un, sinon UEFI ne trouvera pas cette partition, ce qui cause l'échec de Boot Android.

```text
gEmbeddedTokenSpaceGuid.PcdAndroidBootDevicePath|L"VenHw(100C2CFA-B586-4198-9B4C-1683D195B1DA)/HD(3,GPT,7A3F0000-0000-446A-8000-702F00006273,0x8000,0x20000)"
```

Dans la définition ci-dessus de PcdAndroidBootDevicePath, l'UUID de la partition de démarrage est 7A3F0000-0000-446A-8000-702F00006273, le décalage est 0x8000, et la taille est 0x20000. Grâce à la commande map de UEFI Shell, vous pouvez également voir toute la table de partition, et dans laquelle vous trouverez la partition de démarrage:

```text
BLK3: Alias(s):
          VenHw(100C2CFA-B586-4198-9B4C-1683D195B1DA)/HD(3,GPT,7A3F0000-0000-446A-8000-702F00006273,0x8000,0x20000)
```

Note: Android Boot vérifiera s'il y a des informations d'en-tête Android dans la partition de Boot. Boot devrait être emballé au format Android au lieu de format FIT, sinon il va inciter que Boot ne peut pas être trouvé. L'utilisation du script modifié dans le patch du noyau générera un fichier boot_uefi.img au format Android. Le script de compilation par défaut de SDK Linux va construire boot.img au format FIT

### 4.2 Démarrage du groupe {#42-grub-booting}

L'UEFI trouvera le fichier /efi/boot/grubaa64.efi de la partition ESP, qui est l'application de GRUB. Ce fichier est habituellement trouvé dans le disque d'installation du système. Le fichier de configuration GRUB est grub.cfg, qui configure des informations telles que le noyau et initrd. Pour plus de détails, veuillez consulter les documents officiels du GRUB et divers documents d'installation du système, tels que "Debian_Install_Guide". Ici, nous allons brièvement vous présenter comment construire le noyau RK3588:

```text
#Build kernel deb package
cd kernel
export CROSS_COMPILE=../prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-
export ARCH=arm64
export LOCALVERSION=
export KDEB_PKGVERSION=5.10.84-1
make rockchip_linux_defconfig
make bindeb-pkg -j16

#Build dynamic libraries, which is needed in initrd
make modules
make modules_install INSTALL_MOD_PATH=$(realpath $CUR_DIR)/tmp
```

Les fichiers suivants seront générés dans le répertoire racine SDK, qui peut être utilisé pour l'installation du noyau:

```text
linux-headers-5.10.66_5.10.84-1_arm64.deb
linux-image-5.10.66_5.10.84-1_arm64.deb
linux-libc-dev_5.10.84-1_arm64.deb
```

De plus, le fichier noyau/arch/arm64/boot/Image du répertoire noyau peut être utilisé pour démarrer le disque d'installation système:

```text
cp kernel/arch/arm64/boot/Image /udisk/install.a64/vmlinuz
```

#### 4.2.1 cmdline {#421-cmdline}

Lorsque GRUB démarre le noyau, le noyau utilisera directement la ligne cmd passée par GRUB au lieu de la ligne cmd portée en dts, donc si vous devez utiliser ttyS comme port série de débogage, vous devriez modifier grub.cfg comme suit:

```text
linux /install.a64/vmlinuz --- quiet
```

changé en

```text
linux /install.a64/vmlinuz earlycon=uart8250,mmio32,0xfeb50000 console=ttyS2,1500000n8 --- quiet
```

Si elle n'est pas spécifiée dans GRUB: console=ttyS2,1500000n8, le noyau utilisera le ttyFIQ0 par défaut comme port de débogage.

## 5. Configuration {#5-configuration-setting}

Les configurations matérielles de l'UEFI sont généralement dans les fichiers suivants:

```text
make.sh //compilation switch
edk2-platforms/Platform/Rockchip/RK3588/RK3588.dsc //variable definition
edk2-platforms/Platform/Rockchip/RK3588/RK3588.fdf //Generate firmware Image configuration
edk2-platforms/Platform/Rockchip/RK3588/Library/RockchipPlatfromLib/RockchipPlatfromLib.c //Hardware related information
```

Actuellement, il n'y a pas de pilote GPIO unifié pour l'UEFI, donc la manière générale est d'écrire des registres directement. Habituellement, un GPIO doit modifier deux registres, IOMUX et GPIO

### 5.1 Configuration de l'IPS {#51-spi-nor-configuration}

Veuillez configurer les broches IO utilisées par SPI Nor Flash selon le schéma. La configuration par défaut du SDK est FSPI_M1. Si ce n'est pas le même, veuillez modifier la fonction NorFspiIomux dans edk2-platforms/Platform/Rockchip/RK3588/Library/RockchipPlatfromLib/RockchipPlatfromLib.c:

```text
void
EFIAPI
NorFspiIomux(void)
{
  /* io mux */
  MmioWrite32(NS_CRU_BASE + CRU_CLKSEL_CON78,
             (((0x3 << 12) | (0x3f << 6)) << 16) | (0x0 << 12) | (0x3f << 6));
#define FSPI_M1
#if defined(FSPI_M0)
   /*FSPI M0*/
  BUS_IOC->GPIO2A_IOMUX_SEL_L = ((0xF << 0) << 16) | (2 << 0); //FSPI_CLK_M0
  BUS_IOC->GPIO2D_IOMUX_SEL_L = (0xFFFFUL << 16) | (0x2222);
//FSPI_D0_M0,FSPI_D1_M0,FSPI_D2_M0,FSPI_D3_M0
  BUS_IOC->GPIO2D_IOMUX_SEL_H = ((0xF << 8) << 16) | (0x2 << 8); //FSPI_CS0N_M0
#elif defined(FSPI_M1)
  /*FSPI M1*/
  BUS_IOC->GPIO2A_IOMUX_SEL_H = (0xFF00UL << 16) | (0x3300);
//FSPI_D0_M1,FSPI_D1_M1
  BUS_IOC->GPIO2B_IOMUX_SEL_L = (0xF0FFUL << 16) | (0x3033);
//FSPI_D2_M1,FSPI_D3_M1,FSPI_CLK_M1
  BUS_IOC->GPIO2B_IOMUX_SEL_H = (0xF << 16) | (0x3); //FSPI_CS0N_M1
#else
  /*FSPI M2*/
  BUS_IOC->GPIO3A_IOMUX_SEL_L = (0xFFFFUL << 16) | (0x5555); //[FSPI_D0_M2-FSPI_D3_M2]
  BUS_IOC->GPIO3A_IOMUX_SEL_H = (0xF0UL << 16) | (0x50); //FSPI_CLK_M2
  BUS_IOC->GPIO3C_IOMUX_SEL_H = (0xF << 16) | (0x2); //FSPI_CS0_M2
#endif
}
```

Pour stocker les paramètres dans SPI Nor, "mode variable non volatile émulé" doit être désactivé.

```text
diff --git a/edk2-platforms/Platform/Rockchip/RK3588/RK3588.dsc b/edk2-platforms/Platform/Rockchip/RK3588/RK3588.dsc
index 1cf0ca85ff..6301a05a83 100644
--- a/edk2-platforms/Platform/Rockchip/RK3588/RK3588.dsc
+++ b/edk2-platforms/Platform/Rockchip/RK3588/RK3588.dsc
@@ -241,7 +241,7 @@
   #
   # Make VariableRuntimeDxe work at emulated non-volatile variable mode.
   #
-  gEfiMdeModulePkgTokenSpaceGuid.PcdEmuVariableNvModeEnable|TRUE
+  gEfiMdeModulePkgTokenSpaceGuid.PcdEmuVariableNvModeEnable|FALSE
```

En outre, en raison de la réutilisation de la broche EMMC et SPI_ M0 et si SPI Nor est activé et que FSPI_M0 est configuré, des erreurs de communication EMMC se produiront, veuillez désactiver EMMC:

```text
diff --git a/edk2-platforms/Platform/Rockchip/RK3588/RK3588.fdf b/edk2-platforms/Platform/Rockchip/RK3588/RK3588.fdf
index 24c01a8463..f936c8ba34 100644
--- a/edk2-platforms/Platform/Rockchip/RK3588/RK3588.fdf
+++ b/edk2-platforms/Platform/Rockchip/RK3588/RK3588.fdf
@@ -279,7 +279,7 @@ READ_LOCK_STATUS   = TRUE
   #INF Silicon/Synopsys/DesignWare/Drivers/DwEmmcDxe/DwEmmcDxe.inf
   INF Silicon/Rockchip/Drivers/MmcDxe/MmcDxe.inf
   #INF Silicon/Rockchip/Drivers/DwEmmcDxe/DwEmmcDxe.inf
-  INF Silicon/Rockchip/Drivers/SdhciHostDxe/SdhciHostDxe.inf
+  #INF Silicon/Rockchip/Drivers/SdhciHostDxe/SdhciHostDxe.inf
```

### 5.2 Configuration de PCIE {#52-pcie-configuration}

Vérifiez si le commutateur de compilation ROCKCHIP_PCIE30 est activé dans make.sh. Si elle n'est pas activée, veuillez ajouter les modifications suivantes manuellement :

```text
diff --git a/make.sh b/make.sh
index f8f8d68cee..3e35971a9a 100755
--- a/make.sh
+++ b/make.sh
@@ -13,6 +13,7 @@ case "$1" in
         *)
                 CHIP=3588
+                FLAGS+=" -D ROCKCHIP_PCIE30"
                 ;;
 esac
 echo Start to build rk$CHIP UEFI
```

De plus, veuillez prêter attention à l'alimentation électrique et à la configuration de réinitialisation de PCIE. La fonction de configuration est dans : edk2-platforms/Platform/Rockchip/RK3588/Library/RockchipPlatfromLib/RockchipPlatfromLib.c Veuillez modifier le registre selon le schéma et le TRM.

```text
void
EFIAPI
Pcie30IoInit(void)
{
    /* Set reset and power IO to gpio output mode */
    MmioWrite32(0xFD5F808C, 0xf << (8 + 16)); /* gpio4b6 to gpio mode -> reset */
    MmioWrite32(0xFEC50008, 0x40004000); /* output */

    MmioWrite32(0xFD5F8070, 0xf << (12 + 16)); /* gpio3c3 to gpio mode -> power
*/
    MmioWrite32(0xFEC4000c, 0x80008); /* output */
}

void
EFIAPI
Pcie30PowerEn(void)
{
    MmioWrite32(0xFEC40004, 0x80008); /* output high to enable power */
}

void
EFIAPI
Pcie30PeReset(BOOLEAN enable)
{
    if(enable)
        MmioWrite32(0xFEC50000, 0x40000000); /* output low */
    else
        MmioWrite32(0xFEC50000, 0x40004000); /* output high */
}
```

### 5.3 Configuration de l'affichage {#53-display-configuration}

La fonction d'affichage est désactivée par défaut, si vous voulez l'activer, veuillez modifier le FLAGS dans make.sh

```text
diff --git a/make.sh b/make.sh
index f8f8d68cee..3e35971a9a 100755
--- a/make.sh
+++ b/make.sh
@@ -13,6 +13,7 @@ case "$1" in
         *)
                 CHIP=3588
+                FLAGS+=" -D ROCKCHIP_VOPEN"
                 ;;
 esac
 echo Start to build rk$CHIP UEFI
```

### 5.4 Configuration USB {#54-usb-configuration}

La fonction hôte de USB2.0 et Type-c est activée par défaut, il suffit d'activer l'alimentation VBUS, si le matériel du client est différent de EVB, veuillez modifier UsbPortPowerEnable dans: edk2-platforms/Platform/Rockchip/RK3588/Library/RockchipPlatfromLib/RockchipPlatfromLib.c fonction:

```text
#define GPIO4_BASE         0xFEC50000
#define GPIO_SWPORT_DR_L   0x0000
#define GPIO_SWPORT_DR_H   0x0004
#define GPIO_SWPORT_DDR_L  0x0008
#define GPIO_SWPORT_DDR_H  0x000C

void
EFIAPI
UsbPortPowerEnable (void)
{
  /* enable usb host vbus supply */
  MmioWrite32(GPIO4_BASE + GPIO_SWPORT_DR_L, (0x0100UL << 16) | 0x0100); /*
GPIO4_B0 */
  MmioWrite32(GPIO4_BASE + GPIO_SWPORT_DDR_L, (0x0100UL << 16) | 0x0100);
  /* enable usb otg0 vbus supply */
  MmioWrite32(GPIO4_BASE + GPIO_SWPORT_DR_H, (0x0100UL << 16) | 0x0100); /*
GPIO4_D0 */
  MmioWrite32(GPIO4_BASE + GPIO_SWPORT_DDR_H, (0x0100UL << 16) | 0x0100);
}
```

Chinois §4.1 nomme explicitement `build.sh kernel`; l'anglais dit seulement pour exécuter `build.sh`. Les deux instructions sources sont enregistrées; vérifiez les arguments de script SDK réels. L'exemple source utilise `$CUR_DIR` sans le définir dans l'extrait; vérifier sa valeur réelle.

[ArmSoM Docs](https://docs.armsom.org/)

{% endraw %}
