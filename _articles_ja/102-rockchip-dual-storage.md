---
title: 完全なRockchipデュアルストレージガイド:NOR + EMMC / NVMe、PCIe EP、パッケージングおよびOTA
description: 完全なRockchipデュアルストレージガイド:NOR + EMMC / NVMe、PCIe EP、パッケージングとOTA — RK-KF-YF-461 V1.5.1;カーネル4.19 +、BOOTROM、U-Boot、ベンダーストレージ。
translation_key: 102-rockchip-dual-storage
slug: 102-rockchip-dual-storage
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- デュアルストレージ
- NVMe
- SPI NOR
- EMMC
- PCIe EPの特長
- OTA
excerpt: 完全なRockchipデュアルストレージガイド:NOR + EMMC / NVMe、PCIe EP、パッケージングとOTA — RK-KF-YF-461 V1.5.1;カーネル4.19 +、BOOTROM、U-Boot、ベンダーストレージ。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# 完全なRockchipデュアルストレージガイド:NOR + EMMC / NVMe、PCIe EP、パッケージングおよびOTA

この記事では、RK-KF-YF-461 V1.5.1の完全な技術的な体を保存します。中国語ページ4〜18と英語のページ5〜19。 チャレンジャーは対応しています。 技術的な例とコードは中国語をフォローし、完全な英語/ロシア語/ドイツ語の翻訳で。 中国は5つの中国オリジナルの数字を使用しています。 英語、ロシア語、ドイツ語は5つの対応する英語の原文を使用します。 ソーススコープは、複数の I/O 独立ストレージ デバイス、カーネル 4.19 以降でチップです。これは、すべての ArmSoM ボードを認証しません。実際の SoC、独立した I/O、独立した I/O、NOR/EMMC/NVMe/SATA トポロジ、パワー、SDK/BSP、ローダー/U ボット、カーネル、Android ブランチ、パーティションユニット、ドライバを確認します。 RK3588s EVB1 と RK3568 EVB1 パッチはベンダーの参照ボードの例で、ArmSoM パッチや測定をドロップインしていません。プログラミング、OTA、書き込みまたは検証ハードウェアは実行されません。

> 重要なソースの問題: §7.1 は、同じスタートを vnvm と uboot の両方を与え、`0x00000c00` セクターは重複を作成します。 §7.2 uboot バイトオフセットも不一致します。 §6.2 SPI NAND mtdparts 値は、セクターのような表示され、他のバイトの例とユニットとの再調整が必要です。 すべてが推測された補正なしで以下に保存されます。 これらは、パーティションや OTA スクリプトをパッケージ化するために直接使用しないでください。 id id デバイスは、最初に実行されません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinuxカーネル](https://github.com/rockchip-linux/kernel)・[EDITORIAL-NOTES](/docs/rockchip-dual-storage/EDITORIAL-NOTES.md)

<!-- Chinese baseline PDF p.4 -->

## 1. . 導入事例 {#1-introduction}

<!-- Chinese baseline PDF p.4 -->

マルチストレージのサポート: RK SoCs は、一般的に独立した I/O で複数のストレージ コントローラーを持っています。例えば、RK3568 は、NOR フラッシュと eMMC をサポートし、RK3588 は、NOR フラッシュ + PCIe SSD をサポートしています。デバイスは、マスク-ROM コードがそれらを検出できるかどうかによって分類されます。

- ブート可能: eMMC、SPI のフラッシュ、平行 NAND。
- 起動不可能:NVMe SSDとSATA。マスクROMでのみ起動できないシステム。

非bootableメインストレージを使用するには、大容量のNOR + NVMe SSD / SATAなどの起動可能なデバイスと組み合わせてください。 もう1つのアプリケーションはNOR + eMMCファームウェア保護です。 eMMCが回復不能な故障に苦しんでいる場合は、NORの小さな回復システムが利用可能である。

<!-- Chinese baseline PDF p.4 -->

## 2. . プレンツル {#2-principle}

<!-- Chinese baseline PDF p.4 -->

### 2.1 一般的なRKデュアルストレージのブートスキーム {#21-general-rk-dual-storage-boot-scheme}

<!-- Chinese baseline PDF p.4 -->

![2.1 一般的なRKデュアルストレージのブートスキーム:英語オリジナル、ページ5](/docs/rockchip-dual-storage/assets/en-p005-figure-01.webp)

*2.1 一般的なRKデュアルストレージブート方式:英語オリジナル、ページ5

<!-- Chinese baseline PDF p.4 -->

RKデュアルストレージブートフローとファームウェア情報:

<!-- Chinese baseline PDF p.5 -->

| ブートステージ | ファームウェアの場所 | 第一次記憶装置を初期化 | 必須構成 |
| --- | --- | --- | --- |
| ブートローム | チップマスクROM | 起動可能なストレージ、例えば。 ノーザン | \ |
| SPL | 起動可能なストレージ、例えば。 ノーザン | 起動可能なストレージ、例えば。 ノーザン | \ |
| u-boot の | 起動可能なストレージ、例えば。 ノーザン | 主要な貯蔵、例えば。 ネヴメ | 特別なUボット構成 |
| カーネル | 主要な貯蔵、例えば。 ネヴメ | 主要な貯蔵、例えば。 ネヴメ | 標準カーネル構成 |

<!-- Chinese baseline PDF p.5 -->

U-Bootは、前段階から使用されるストレージタイプを初期化します。NVMeなどのメインストレージに切り替えるには、特別なU-Boot設定を追加してください。設定を参照してください。

<!-- Chinese baseline PDF p.5 -->

### 2.2 RK PCIe EPデュアルストレージブート方式 {#22-rk-pcie-ep-dual-storage-boot-scheme}

<!-- Chinese baseline PDF p.5 -->

一部のRK SoCsはPCIe EPをサポートし、汎用PC用の標準PCIeエンドポイントカードを生成できます。 PCIe コントローラーは、追加の pcie_idb.img イメージで初期化が必要です。 流れ:

<!-- Chinese baseline PDF p.5 -->

![2.2 RK PCIe EPのデュアル貯蔵のブートの方式:英語の原物、ページ6](/docs/rockchip-dual-storage/assets/en-p006-figure-01.webp)

*2.2 RK PCIe EPのデュアル貯蔵のブートの方式:英語の原物、ページ6*

<!-- Chinese baseline PDF p.5 -->

RKデュアルストレージブートフローとファームウェア情報:

<!-- Chinese baseline PDF p.6 -->

| ブートステージ | ファームウェアの場所 | 第一次記憶装置を初期化 | 必須構成 |
| --- | --- | --- | --- |
| ブートローム | チップマスクROM | 起動可能なストレージ、例えば。 ノーザン | \ |
| PCIe.bin | 起動可能なストレージ、例えば。 ノーザン | NULL | \ |
| SPL | 起動可能なストレージ、例えば。 ノーザン | 起動可能なストレージ、例えば。 ノーザン | \ |
| u-boot の | 起動可能なストレージ、例えば。 ノーザン | 主要な貯蔵、例えば。 ネヴメ | 特別なUボット構成 |
| カーネル | 主要な貯蔵、例えば。 ネヴメ | 主要な貯蔵、例えば。 ネヴメ | 標準カーネル構成 |

<!-- Chinese baseline PDF p.6 -->

U-Bootは、前段階から使用されるストレージタイプを初期化します。NVMeなどのメインストレージに切り替えるには、特別なU-Boot設定を追加してください。設定を参照してください。

<!-- Chinese baseline PDF p.6 -->

## 3. . 設定 {#3-configuration}

<!-- Chinese baseline PDF p.6 -->

Principle で説明したように、U-Boot の SDK ターゲットストレージの初期化が切り替えられます。メインストレージドライバー、メインストレージの移行、および組み込みカーネル DTB を以下のように設定します。

<!-- Chinese baseline PDF p.6 -->

### 3.1 Uボット構成 {#31-u-boot-configuration}

<!-- Chinese baseline PDF p.6 -->

#### 3.1.1 主貯蔵のドライバー構成 {#311-main-storage-driver-configuration}

<!-- Chinese baseline PDF p.6 -->

Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdfのCH05のドライバーモジュールを見て下さい:

- eMMC: ストレージチャプター; 通常はデフォルトで互換性があります。
- PCIe NVMe: PCIe チャプター

<!-- Chinese baseline PDF p.6 -->

#### 3.1.2 主貯蔵の転移構成 {#312-main-storage-transition-configuration}

<!-- Chinese baseline PDF p.6 -->

defconfig に追加します。

<!-- Chinese baseline PDF p.6 -->

```text
CONFIG_ROCKCHIP_BOOTDEV="nvme 0"  # 可择 "nvme"-NVMe "mmc"-eMMC "scsi"-SATA
CONFIG_ROCKCHIP_EMMC_IOMUX=y   # Nor + eMMC ⽅案 spl.bin 中完成 eMMC iomux
```

<!-- Chinese baseline PDF p.7 -->

#### 3.1.3 NVMe/SATA 用のカーネル DTB を組み込む {#313-embedded-kernel-dtb-for-nvmesata}

<!-- Chinese baseline PDF p.7 -->

RK U-Bootには2つのステージがあります。

- 初期初期化では、標準の U ボット DTB を使用して、限られた情報を使用します。メイン ストレージ ドライバーの構成を参照してください。
- その後の初期化は、カーネル dtb を使用して、その後のイメージから DTB をロードし、そのドライバーを初期化します。組み込み dtb は U-Boot ディレクトリから DTB を U-Boot イメージにパッケージ化し、そこからドライバを初期化します。 ここに埋め込みオプションを使用してください。

組み込みDTB の defconfig:

<!-- Chinese baseline PDF p.7 -->

```text
CONFIG_EMBED_KERNEL_DTB_ALWAYS=y
CONFIG_EMBED_KERNEL_DTB_PATH="dts/rk3588-evb1-lp4-v10.dtb"  # dtb 存放⽬录
CONFIG_SPL_FIT_IMAGE_KB=2560               # 通常使⽤ embedded dtb 后 u-boot 固件会变⼤
```

<!-- Chinese baseline PDF p.7 -->

DTB を追加: 必要なカーネル DTB をコンパイルし、u-boot/dts/ の下に配置します。 カーネルのファイル名を明確化します。 更新が必要になったときに、そこに置換します。

<!-- Chinese baseline PDF p.7 -->

### 3.2カーネルの設定 {#32-kernel-configuration}

<!-- Chinese baseline PDF p.7 -->

標準カーネルの設定を使用します。

<!-- Chinese baseline PDF p.7 -->

### 3.3 Androidの設定 {#33-android-configuration}

<!-- Chinese baseline PDF p.7 -->

Android では、ストレージ媒体を PCIe デバイスに分割するために変更します。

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

## 4. . ファームウェアのパーティションレイアウトとパッケージ {#4-firmware-partition-layout-and-packaging}

<!-- Chinese baseline PDF p.8 -->

### 4.1 一般的なRKデュアルストレージファームウェア {#41-general-rk-dual-storage-firmware}

<!-- Chinese baseline PDF p.8 -->

デフォルトSDKパッケージは、単体ファームウェアのみです。以下の例を使用してパッケージスクリプトを適応させるか、デュアルストレージファームウェアに直接新しいパッケージスキームを使用します。

ツールディレクトリ:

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

Image-nor を作成し、コンパイル済みのNORファームウェアを NOR にします。 例 parameter.txt レイアウト:

<!-- Chinese baseline PDF p.8 -->

```text
CMDLINE:mtdparts=rk29xxnand:0x00000080@0x00000000(gpt),0x00000800@0x00000080(idb),0x00000800@0x00001000(vnvm),0x00002000@0x00001800(uboot)
```

<!-- Chinese baseline PDF p.8 -->

デュアルストレージパッケージ用のmkupdate.shを変更します。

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

スクリプトを実行 — RK3568:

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

### 4.2 RK PCIe EPの二重貯蔵のファームウェアの包装 {#42-rk-pcie-ep-dual-storage-firmware-packaging}

<!-- Chinese baseline PDF p.10 -->

包装の原則は、一般的なRKデュアルストレージスキームと同じです。 ツールディレクトリ:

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

rkbin から次のコマンドを使用して pcie_idb.img を生成します。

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

これらのコマンドを使用して、 rkbin から normal_idb.img を生成します。 中国のプロスは、nornal_idb.img を誤りします。 実際のコマンドファイル名は保存されます。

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

Image-flash を作成し、パラメーターを設定します。 SPI NORの例:

<!-- Chinese baseline PDF p.11 -->

```text
CMDLINE:mtdparts=rk29xxnand:0x00000080@0x00000000(gpt),0x00000400@0x00000080(pcie_idb),0x00000b80@0x00000480(normal_idb),0x00000800@0x00001000(vnvm),0x00002000@0x00001800(uboot)
```

<!-- Chinese baseline PDF p.11 -->

2KB-page SPI NAND の例:

<!-- Chinese baseline PDF p.11 -->

```text
CMDLINE:mtdparts=rk29xxnand:0x00000080@0x00000000(gpt),0x00000400@0x00000100(pcie_idb),0x00000400@0x00000500(normal_idb),0x00000800@0x00001000(vnvm),0x00002000@0x00001800(uboot)
```

<!-- Chinese baseline PDF p.11 -->

4KB-page SPI NANDの例(また2KBのページと互換性があります):

<!-- Chinese baseline PDF p.11 -->

```text
CMDLINE:mtdparts=rk29xxnand:0x00000080@0x00000000(gpt),0x00000400@0x00000200(pcie_idb),0x00000400@0x00000600(normal_idb),0x00000800@0x00001000(vnvm),0x00002000@0x00001800(uboot)
```

<!-- Chinese baseline PDF p.11 -->

mkupdate.shを変更し、一般的なRKデュアルストレージパッケージセクションに記載されているように実行します。

<!-- Chinese baseline PDF p.11 -->

## 5. .. ファームウェアプログラミング {#5-firmware-programming}

<!-- Chinese baseline PDF p.11 -->

RK ツールは、複数のストレージデバイスをプログラミングするサポートします。 Windows では、RKDevTool_Release_v2.93 以降を使用します。 ツールで供給された開発ツールユーザーマニュアルの §1.12 のマルチデバイス選択を参照してください。

いずれかの操作でプログラム:

<!-- Chinese baseline PDF p.12 -->

![5. .. ファームウェアプログラミング:英語オリジナル、13ページ](/docs/rockchip-dual-storage/assets/en-p013-figure-01.webp)

*5. . ファームウェアプログラミング:英語オリジナル、13ページ*

<!-- Chinese baseline PDF p.12 -->

SPI NOR: マスクロームを入力し、ストレージがSPINORであるファームウェアだけを選択します。

NVMe のみ: Loader モードに入り、 PCIe ストレージ ファームウェアのみを選択します。

<!-- Chinese baseline PDF p.12 -->

## 6. .. OTAアップグレード {#6-ota-upgrade}

<!-- Chinese baseline PDF p.12 -->

### 6.1 総合RKデュアルストレージOTA {#61-general-rk-dual-storage-ota}

<!-- Chinese baseline PDF p.12 -->

NOR + eMMC 例。NOR側はMiniLoader、parameter.txt、uboot.img、OTA-キャパブルとして説明しています。例はubootを更新します。リスクが高いため、MiniLoaderまたはparameter.txtをアップデートすることは推奨されません。

U-BootはNORに横たわっていますが、eMMCに残ります。U-BootパーティションとNORデバイス設定をカーネルに追加します。一般的なデュアルストレージパッケージセクションのparameter.txtに基づいて、以下のようにrecovery-DTS mtdpartsを定義します。

<!-- Chinese baseline PDF p.12 -->

```text
mtdparts=sfc_nor:0x00100000@0x00010000(idb),0x00100000@0x00200000(vnvm),0x00400000@0x00300000(uboot)
```

<!-- Chinese baseline PDF p.12 -->

NORデバイスの設定を追加します。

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

それを追加した後、rootファイルシステムで /dev/mtdblock をチェックします。 不備な場合は、SPI-NOR エラーの構成と起動ログを検査し、誤ったイオムまたは未サポートのNORモデルなどのログをブートします。

EMMC 構成: EMMC parameter.txt に存在するパーティション情報。関連するパーティションを追加すると、ルートファイルシステムで対応する mmcblock デバイスが生成されます。NOR と EMMC のパーティションノードが存在したら、ソースリンクから復元パッチを取得し、OTA 指示に従う。カスタム アップデータでは、これらのパーティションノードを記述する独自の方法を選択できます。

<!-- Chinese baseline PDF p.13 -->

[ソースの回復パッチリンク (検証できないavailability/access)](https://pan.baidu.com/s/1LiutCDJZ8BXiEN6X8U6teQ?pwd=nwm3) — `nwm3`

<!-- Chinese baseline PDF p.13 -->

### 6.2 RK PCIe EPデュアルストレージOTA {#62-rk-pcie-ep-dual-storage-ota}

<!-- Chinese baseline PDF p.13 -->

原則は、一般的なRKデュアルストレージOTAと一致します。 パーティション情報の変更のみ。 PCIe-EPパッケージセクションのparameter.txtに基づいて、回復DTSmtdpartsを追加します。 SPINOR:

<!-- Chinese baseline PDF p.13 -->

```text
mtdparts=sfc_nor:0x00080000@0x00010000(pcie_idb),0x00170000@0x00090000(normal_idb),0x00100000@0x00200000(vnvm),0x00400000@0x00300000(uboot)
```

<!-- Chinese baseline PDF p.13 -->

2KB-page SPI NAND の例:

<!-- Chinese baseline PDF p.13 -->

```text
mtdparts=spi-nand0:0x00000080@0x00000000(gpt),0x00000400@0x00000100(pcie_idb),0x00000400@0x00000500(normal_idb),0x00000800@0x00001000(vnvm),0x00002000@0x00001800(uboot)
```

<!-- Chinese baseline PDF p.13 -->

4KB-page SPI NANDの例(また2KBのページと互換性があります):

<!-- Chinese baseline PDF p.13 -->

```text
mtdparts=spi-nand0:0x00000080@0x00000000(gpt),0x00000400@0x00000200(pcie_idb),0x00000400@0x00000600(normal_idb),0x00000800@0x00001000(vnvm),0x00002000@0x00001800(uboot)
```

<!-- Chinese baseline PDF p.14 -->

## 7. . SPI NORベンダーストレージサポート {#7-spi-nor-vendor-storage-support}

<!-- Chinese baseline PDF p.14 -->

SPI NOR + SSD (SATA または NVMe) では、SN、MAC および SPI NOR の類似データを保存します。ベンダーストレージの vnvm パーティションを定義します。オフセットとサイズは 64KB の複数のものでなければなりません。

<!-- Chinese baseline PDF p.14 -->

### 7.1 パーティションテーブルを変更 {#71-modify-the-partition-table}

<!-- Chinese baseline PDF p.14 -->

SPI NOR parameter.txt に vnvm を追加。 単位はセクター(512バイト)です。 ソース例:

<!-- Chinese baseline PDF p.14 -->

```text
CMDLINE: mtdparts=rk29xxnand:0x00000200@0x00000c00(vnvm),0x00003000@0x00000c00(uboot)
```

<!-- Chinese baseline PDF p.14 -->

### 7.2 カーネルにSPI NORパーティションを追加します。 {#72-add-spi-nor-partitions-in-the-kernel}

<!-- Chinese baseline PDF p.14 -->

SPI NORパーティションテーブルをカーネル DTS CMDLINE に追加し、parameter.txt パーティションのオフセットとサイズを合わせながらバイト単位で表現します。 ソース例:

<!-- Chinese baseline PDF p.14 -->

```text
CMDLINE: mtdparts=sfc_nor:0x00040000@0x00180000(vnvm),0x00600000@0x00200000(uboot)
```

<!-- Chinese baseline PDF p.14 -->

## 8. . よくある質問 {#8-frequently-asked-questions}

<!-- Chinese baseline PDF p.14 -->

### 8.1 NORファームウェアのパーティションレイアウトをトリムする {#81-trimming-the-nor-firmware-partition-layout}

<!-- Chinese baseline PDF p.14 -->

デフォルトでは、NOR Loader は、開始オフセットや複数のコピーを含む IDB 画像を自動で更新します。 可能であれば、そのスキームを保ちましょう。 NORパーティションレイアウトを変更する場合は、次のRK3568 NOR + eMMC例がガイダンスを与えます。 AndroidToolファームウェアのパーティションレイアウト:

<!-- Chinese baseline PDF p.15 -->

![8.1 NORファームウェアのパーティションレイアウトをトリム:英語オリジナル、ページ16](/docs/rockchip-dual-storage/assets/en-p016-figure-01.webp)

*8.1 NORファームウェアのパーティションレイアウトをトリム:英語オリジナル、ページ16*

<!-- Chinese baseline PDF p.15 -->

AndroidTool設定ファイルを変更します。

<!-- Chinese baseline PDF p.15 -->

![8.1 NORファームウェアのパーティションレイアウトをトリム:英語オリジナル、ページ17](/docs/rockchip-dual-storage/assets/en-p017-figure-01.webp)

*8.1 NORファームウェアのパーティションレイアウトをトリム:英語オリジナル、ページ17*

上記のツールスクリーンショットは、インターフェイスと構成コメントが中国のままである英語PDFから来ています。 設定スクリーンショットの編集可能な転写は次の通りです。 空の値は保存され、デフォルトでは推奨されません。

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

説明:

<!-- Chinese baseline PDF p.15 -->

**1.** LoaderToDDR に LoaderToDDR を変更して、自動 IDB レイアウトを無効にします。 この loader はアップグレードツールのみを起動します。

<!-- Chinese baseline PDF p.15 -->

**2.** SPI NORファームウェア: パーティションテーブルを、自動的にパラメータ/parameter.txtで更新するか、またはgpt / gpt.imgで明示的に更新します。

<!-- Chinese baseline PDF p.15 -->

**3.** EMMCファームウェアは、単体EMMCスキームに従っており、parameter.txtがパーティションテーブルを生成する必要があります。

<!-- Chinese baseline PDF p.15 -->

**4.** 自動IDBレイアウトが無効になっているため、アップグレードツールでIDB-imageチェックを無効にします。

<!-- Chinese baseline PDF p.16 -->

## 9. . エクステンション {#9-appendix}

<!-- Chinese baseline PDF p.16 -->

### 9.1 RK3588s EVB1 NOR + NVMe 参照パッチ {#91-rk3588s-evb1-nor--nvme-reference-patch}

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

### 9.2 RK3568 EVB1 NOR + eMMC リファレンスパッチ {#92-rk3568-evb1-nor--emmc-reference-patch}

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

注:

<!-- Chinese baseline PDF p.18 -->

カーネル DTB を組み込むと、この参照パッチでは有効化できません。

{% endraw %}
