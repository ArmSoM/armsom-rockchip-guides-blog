---
title: Rockchip UEFI開発者ガイド
description: RockchipUEFI開発者ガイド — RK3588、V1.4.0
excerpt: Rockchip UEFI開発者ガイド
translation_key: 207-rockchip-uefi
slug: 207-rockchip-uefi
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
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

# Rockchip UEFI開発者ガイド

ArmSoMプラットフォームリファレンス、RK3588 Linux SDK/EVB の RK-KF-YF-935 V1.4.0 のソース EVBパーティション、GPIO、電源、またはリセットの設定をArmSoMボードにブラインドにコピーしないでください。回路図、TRM、SDK/BSPを確認します。 カーネル例には、5.1.66/5.10.84-1 が含まれている。 均一な SDK リリースは指定されていない。 フラッシュ、書き込みやハードウェアテストの登録は行いません。

ペアリングされたメインソースは、V1.4.0 とすべての5つの章とコードが保持されます。 RK3588/UEFIの10ページ中国語コピーは比較され、同じ技術的なコンテンツを持っているので、重複記事を作成されていません。 ZHは2つの中国資源の図を使用します。EN/RU/DEは2つの英語資源の図を使用します。 ソースのスペルは、boot_uef.img/boot_uefi.imgとboot//u-boot/を混合します。これらは、黙って推測されていない保留検証です。 UEFI+ACPI などのサポートステートメントは、ソースバージョンのみを参照します。

## 1. . コード紹介 {#1-code-introduction}

RK3588 Linux SDK は UEFI コードを組み込んでいます。 SDKに uefi ディレクトリがあるかご確認ください。 関連するディレクトリは以下の通りです。

1. edk2-platforms/シリコン/Rockchip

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

2. edk2-platforms/Platform/Rockchipの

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

## 2. . UEFI コンピレーション {#2-uefi-compilation}

RK3588 Linux SDK では、以下の2つのコンパイル方法を提供しています。 uefi ディレクトリのスクリプトを実行します。

```text
./make.sh rk3588 #Build rk3588 by default
```

または、SDK ルートディレクトリの build.sh スクリプトを使用します。

```text
./build.sh uefi
```

スクリプトでEDK2の環境変数が設定されています。 コンパイル工程中、u-boot は再構築されます。 コンパイル後、UEFIファームウェア:uboot_uefi.imgとRK3588_NOR_FLASH.imgは現在のディレクトリで生成されます。 このファイルをubootパーティションに書き込む。 eMMCから起動するボード用のuboot_uefi.imgを選択し、SPI Nor Flashからボードの起動用にRK3588_NOR_FLASH.imgを選択します。 現時点では、RK3588はUEFI + DTBの起動のみをサポートし、UEFI + ACPIの起動モードをサポートしていません。 build.sh uefi がコンパイルされると、カーネル DTB ファイルが UEFI ディレクトリにコピーされるため、UEFI をコンパイルする前にカーネルのコンパイルが完了する必要があります。 UEFIディレクトリのmake.shとコンパイルされている場合は、 uefi/edk2-platforms/Platform/Rockchip/DeviceTree/rk3588.dtbにdtbファイルを手動でコピーする必要があります。

```text
$cp kernel/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4-v10-linux.dtb uefi/edk2-platforms/Platform/Rockchip/DeviceTree/rk3588.dtb
```

## 3. . バーン {#3-burn}

eMMCとSPI Nor Flashから起動するボード用のファームウェアを焼く方法は異なります:eMMCから起動

![英語ソースからの書き込みダイアログ](/docs/rockchip-uefi/assets/en-p005-figure-01.webp)

eMMCから起動するボードはパラメータファイルが必要です。そのため、以下の3つのファイルが焼く必要があります。

```text
u-boot/rk3588_spl_loader_v1.07.111.bin
parameter.txt
uefi/uboot_uefi.img
```

uboot_uefi.imgのアドレスは、parameter.txtファイルのubootパーティションの開始アドレスによって決定されます。 UEFIファームウェアの燃焼アドレスは、以下のparameter.txtで定義されています。0x4000は、単位512バイトで0x2000を超えることはできません。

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

SPI ノルフラッシュからブート

![英語ソースからの書き込みダイアログ](/docs/rockchip-uefi/assets/en-p006-figure-01.webp)

SPI Nor Flash のファームウェアを eMMC と異なる方法で焼く方法は、パラメータファイルは必要ありません。

```text
boot/rk3588_spl_loader_v1.07.111.bin
uefi/RK3588_NOR_FLASH.img
```

上記画像の赤地にご注意ください。

## 4. . ブート {#4-booting}

システムに起動するには、Android の起動と Grub のブート、2 つの方法があります。それぞれ次の 2 つのブートモードが導入されます。

### 4.1 Androidのブート {#41-android-boot}

Android のブートモードは RK3588 一般的な Linux のブートモードと似ています。違いは: 元の uboot を置換し、 uboot_uefi.img と boot_uef.img で起動し、他のパーティションを変更しないままにします。 ブートパーティションの UUID をパラメーターに追加します。 build.sh を実行し、カーネルは直接ビルドし、ブートパーティションに書き込みするための boot_uefi.img を生成します。 boot_uefi.imgとboot.imgの違いは、resource.imgの代わりに2番目のセクションがdtbをパックしていることです。

#### 4.1.1 ブートの仕切りの確認 {#411-boot-partition-confirmation}

UEFI 起動用の boot_uefi.img は、パーティションを確認する GPT やその他の情報の GUID が必要です。そのため、一般的なパラメーターファイルに加えて、ブートパーティションの GUID を指定するには、次の情報行が必要になります。

```text
uuid:boot=7A3F0000-0000-446A-8000-702F00006273
```

また、起動パーティションのオフセットとサイズを必ずご確認ください。 詳細なパーティション定義は、uefi/edk2-platforms\Platform\Rockchip\RK3588\RK3588.dscのPcdAndroidBootDevicePath変数で、UUID、オフセット、およびサイズが1つずつパラメーターファイルに対応するようにしてください。そうしないと、UEFIはこのパーティションを見つけません。

```text
gEmbeddedTokenSpaceGuid.PcdAndroidBootDevicePath|L"VenHw(100C2CFA-B586-4198-9B4C-1683D195B1DA)/HD(3,GPT,7A3F0000-0000-446A-8000-702F00006273,0x8000,0x20000)"
```

PcdAndroidBootDevicePathの上記の定義では、ブートパーティションのUUIDは7A3F0000-0000-446A-8000-702F00006273で、オフセットは0x8000であり、サイズは0x20000です。 UEFI Shellのマップコマンドで、パーティションテーブル全体を見ることもできます。これにより、ブートパーティションが確認できます。

```text
BLK3: Alias(s):
          VenHw(100C2CFA-B586-4198-9B4C-1683D195B1DA)/HD(3,GPT,7A3F0000-0000-446A-8000-702F00006273,0x8000,0x20000)
```

注意: Android ブートは、ブートパーティションに Android ヘッダー情報があるかどうかを確認します。 ブートは、FITフォーマットの代わりにAndroid形式でパッケージ化されるべきです。そうしないと、ブートが見つからなくなるでしょう。 カーネルパッチで変更されたスクリプトを使用して、Android 形式の boot_uefi.img ファイルを生成します。 デフォルトでは、Linux SDK コンパイルスクリプトは FIT 形式の boot.img をビルドします。

### 4.2 Grub のブート {#42-grub-booting}

UEFIは、GRUBのアプリケーションであるESPパーティションの/efi/boot/grubaa64.efiファイルを見つけるでしょう。 インストールディスクにこのファイルが通常あります。 GRUB の設定ファイルは、カーネルや initrd などの情報を構成する grub.cfg です。 詳細は「Debian_Install_Guide」などのGRUB公式文書や各種システムインストール資料をご覧ください。 ここでは、RK3588カーネルのビルド方法を紹介します。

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

以下のファイルは、カーネルのインストールに使用できるSDKルートディレクトリで生成されます。

```text
linux-headers-5.10.66_5.10.84-1_arm64.deb
linux-image-5.10.66_5.10.84-1_arm64.deb
linux-libc-dev_5.10.84-1_arm64.deb
```

また、カーネルディレクトリ内のカーネル/arch/arm64/boot/Image ファイルがシステムのインストールディスクを起動するために使用できる。

```text
cp kernel/arch/arm64/boot/Image /udisk/install.a64/vmlinuz
```

#### 4.2.1 cmdlineの {#421-cmdline}

GRUB がカーネルを起動すると、カーネルは直接 dts で実行される cmdline の代わりに GRUB によって渡された cmdline を使用します。そのため、ttyS をデバッグシリアルポートとして使用する必要がある場合は、次のように grub.cfg を変更する必要があります。

```text
linux /install.a64/vmlinuz --- quiet
```

変更する

```text
linux /install.a64/vmlinuz earlycon=uart8250,mmio32,0xfeb50000 console=ttyS2,1500000n8 --- quiet
```

GRUB: Console=ttyS2,1500000n8 で指定されていない場合、カーネルはデフォルトの ttyFIQ0 をデバッグポートとして使用します。

## 5. .. 設定設定の設定 {#5-configuration-setting}

UEFI ハードウェア関連の構成は、以下のファイルで一般的にあります。

```text
make.sh //compilation switch
edk2-platforms/Platform/Rockchip/RK3588/RK3588.dsc //variable definition
edk2-platforms/Platform/Rockchip/RK3588/RK3588.fdf //Generate firmware Image configuration
edk2-platforms/Platform/Rockchip/RK3588/Library/RockchipPlatfromLib/RockchipPlatfromLib.c //Hardware related information
```

現在、UEFIのGPIOドライバは統一されていないため、一般的な方法は直接登録を書かなければならない。 通常、GPIOは2つのレジスタ、IOMUX、GPIOを変更する必要があります

### 5.1 SPI の Nor の構成 {#51-spi-nor-configuration}

回路図に応じてSPI Nor Flashで使用しているIOピンを構成してください。 SDKのデフォルト設定はFSPI_M1です。 同じでない場合には、edk2-platforms/Platform/Rockchip/RK3588/Library/RockchipPlatfromLib/RockchipPlatfromLib.c の NorFspiIomux 関数を変更してください。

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

SPI ノルのパラメータを保存するためには、「非揮発性変数モードを」 無効にする必要があります。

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

また、EMMC と SPI_ M0 ピンが再使用しているため、SPI ノルが有効になっていて FSPI_M0 が構成されている場合は、EMMC 通信エラーが発生しますので、EMMC を無効にしてください。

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

### 5.2 PCIEの構成 {#52-pcie-configuration}

make.sh でコンパイルスイッチ ROCKCHIP_PCIE30 が有効になっているか確認してください。 有効にされていない場合は、以下の変更を手動で追加してください。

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

また、電源の電源やPCIEのリセット設定にご注意ください。 設定機能は次のとおりです。edk2-platforms/Platform/Rockchip/RK3588/Library/RockchipPlatfromLib/RockchipPlatfromLib.c 回路図や TRM に従ってレジスタを変更してください。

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

### 5.3 ディスプレイ構成 {#53-display-configuration}

デフォルトでは表示機能が無効になっています。 オンにしたい場合は、make.shのFLAGSを変更してください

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

### 5.4 USB の構成 {#54-usb-configuration}

USB2.0 および Type-c のホスト機能はデフォルトで有効です。VBUS 電源は、お客様のハードウェアがEVBと異なる場合、UsbPortPowerEnable を変更してください: edk2-platforms/Platform/Rockchip/RK3588/Library/RockchipPlatfromLib/RockchipPlatfromLib.c 機能:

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

中国語 §4.1 は、`build.sh kernel` を明示的に名称付けています。英語は `build.sh` を実行すると言います。 ソースステートメントは両方記録されます。実際のSDKスクリプト引数を確認してください。 ソース例では、スニペットで定義せずに`$CUR_DIR`を使用しています。実際の値を確認してください。

[ArmSoM Docs](https://docs.armsom.org/)

{% endraw %}
