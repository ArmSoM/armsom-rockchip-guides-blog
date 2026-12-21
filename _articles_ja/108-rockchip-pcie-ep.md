---
title: RockchipPCIe EP Linux開発者ガイド:ブート、バー、ファームウェア、リセット
description: RockchipPCIe EP Linux開発者ガイド:ブート、バー、ファームウェア、リセット — RK-KF-YF-C51 V3.2.0; RK3588、RK3568。
translation_key: 108-rockchip-pcie-ep
slug: 108-rockchip-pcie-ep
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- PCIe
- RK3588
- RK3568
excerpt: RockchipPCIe EP Linux開発者ガイド:ブート、バー、ファームウェア、リセット — RK-KF-YF-C51 V3.2.0; RK3588、RK3568。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

中国語 RK-KF-YF-C51 V3.2.0 の技術的な翻訳を完了して下さい。 ソーススコープ: RK3588 Linux 6.1/5.10; RK3568 Linux 6.1/5.10/4.19; RT-Thread は RK PCIe EP 側のみで実装されます。 中国語のオリジナルフィギュアは、英語PDFが4言語でご利用いただけます。 プラットフォーム参照です。 実際のArmSoMボードPCIeルーティング、パワー、PERST#/WAKE#、SDK/BSP、ローダー、カーネルの設定を確認します。 ArmSoM ハードウェア検証は行いません。

> ソースの問題は、チェックのために保持されます: “1MB(2^0) へ 8EB(2^20)” は、非公式に矛盾しています; SPL_PCIE_EP_SUPPORは、コードでのサポートとは異なります; リセット-gpiosとウェイク-gpiosは、どちらもgpio3 13を使用しています。 §1.4は不完全で終了し、§7.2.2は、あいまいな診断ワードイングを持っていると§7.2.3は、ホストリセットを言います。 これらの例をアンインストールしないでください。 フラッシュパーティションは、OTPは、実行されません。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipカーネル](https://github.com/rockchip-linux/kernel)

<!-- Source PDF p.5 -->

## 1 ブートのスキーム {#1-boot-schemes}

### 1.1 ブートの方式の比較 {#11-boot-scheme-comparison}

| スキーム | 利点 | 短所 |
| --- | --- | --- |
| PCIe ブート | PCIeの初期化を高速化;ストレージなし;ホストファームウェアのダウンロード | 調節可能なPCIe変数を汚して下さい;限られた両立性 |
| PCIeビンとEPブートでフラッシュブート | 一般的なRCサポート;完全に調整可能なPCIeパラメータ;小さなストレージ;ホストファームウェアのダウンロード | 比較的複雑なソフトウェアフロー |
| PCIeビンでフラッシュブート | 一般的なRCサポート;完全に調整可能なPCIeパラメータ;ローカルストレージ | 大きい貯蔵 |
| 一般的なブート | シンプルなソフトウェアフロー、ローカルストレージ | 大容量ストレージ;特定のRCのみ |

### 1.2 PCIe ブート {#12-pcie-boot}

PCIe Boot は、PCIe のファームウェア・ロードロジックを ROM コードに統合します。PCIe のエンマイレーションとファームウェアの読み込み: 速い PCIe の初期化、ストレージなし、およびホストからファームウェアのダウンロードを実行します。 「RK SOC PCIe インターコネクション機能」でチップのサポートをチェックしてください。初期化コードはマスク ROM で固定されるため、ほとんどのパラメーターは調整できません。特定の PCIe 設定は OTP を介して変更できます。 固定環境が推奨されます。フローチャートは以下です。

<!-- Source PDF p.6 -->

![中国語のソースフローチャート、ページ 6](/docs/rockchip-pcie-ep/assets/cn-p006-figure-01.webp)

*中国語源泉フローチャート、ページ6*

ノート:赤矢印は、ホストからファームウェアのダウンロードを表しています。 メインフロー: BootROM は PCIe の列挙を完了し、 PCIe のブートを実行します。 ホストは、プレローダーと bootROM が実行します。 Loader は、通常、いくつかの初期ファームウェアコンポーネントを動作させ、 通常 ddr.bin は DDR と loader.bin を初期化して EP ブートを実行します。 ホストは、後段のファームウェア、アルゴリズム、その他のデータを含むファームウェアをダウンロードし、その後、後段のファームウェアが実行されます。 Linux では、loader.bin は spl.bin です。OS は後段のファームウェアで、カーネル/ユーザースペースでチップ接続チップコンダクタパッケージを実行します。

### 1.3 PCIeビンとEPブートでフラッシュブート {#13-flash-boot-with-pcie-bin-and-ep-boot}

Flash Boot は RK SOC SPI フラッシュ ブート方式です。SPI フラッシュ ブートの上部に、Loader ステージは PCIe ビンを高速な PCIe 初期化と EP ブートロジックを統合し、ホストが後段のファームウェアを配信できるようにします。フローチャートは以下です。

<!-- Source PDF p.7 -->

![中国語のソースフローチャート、ページ 7](/docs/rockchip-pcie-ep/assets/cn-p007-figure-01.webp)

*中国語のソースフローチャート、ページ7*

SPI Flash は、起動ストレージとして使用し、PCIe ビンを高速な PCIe 初期化に統合します。ホストは後段階のファームウェアを供給します。汎用 PC に接続してサポートします。

赤い矢印は、ホストが起動するファームウェアのダウンロードを示します。 bootROM は PCIe ビン/プリローダーをロードして実行します。 PCIe BinはPCIeの列挙を完了します。 ロードアは、通常、PCIeの列挙のためのファームウェア、普通pcie.bin、DDRの初期化のためのddr.bin、EPのブートとloader.binを実行します。 ホストは、後段のファームウェア、アルゴリズム、その他のデータを含むfwパケットをダウンロードし、その後、後段のファームウェアを実行します。 Linux loader.bin では spl.bin が動作しています。 OS は、カーネル/ユーザスペースでチップがパッケージを接続します。

### 1.4 PCIeビンとフラッシュブート {#14-flash-boot-with-pcie-bin}

Flash BootはRK SOC SPI Flash bootスキームです。Loaderステージでは、PCIe Binは高速なPCIeの初期化を提供し、汎用PCをサポートしています。ローカルストレージがサポートされています。シングルストレージスキームはSPI Flashから後段のファームウェアをロードします。デュアルストレージスキームは、大容量NVMe/eMMCストレージと一緒のブートストレージとしてSPI Flashを使用しています。

<!-- Source PDF p.8 -->

後段のファームウェアが読み込まれます。詳細はRockchip_Developer_Guide_Dual_Storage_CN.pdfをご覧ください。フローチャートは以下です。

![中国語のソースフローチャート、ページ 8](/docs/rockchip-pcie-ep/assets/cn-p008-figure-01.webp)

*中国語のソースフローチャート、ページ8*

赤い矢印はホストファームウェアのダウンロードを示します。 bootROMはPCIeビン/プリローダーをロードします。 PCIeビンは列挙を完了します。 Loaderは、enumerationのpcie.bin、DDRの初期化とloader.binのddr.binをロードして、その後のファームウェアをロードします。 OSはチップがカーネル/ユーザースペースに接続されます。デュアルストレージは、SPIフラッシュで起動およびNVMe/eMMCでメインストレージとしてサポートされています。Rockchip_Developer_Guide_Dual_Storage_CN.pdfを参照してください。 このソースは、このSPIを拡張することができないために、SPIをSPIドライブに拡張することができます。

### 1.5 共通ブート {#15-common-boot}

一般的なブートは、一般的なRK SOCブート方式:PCIeの初期化とカーネルステージでの列挙仕上げです。高速PCIeの初期化を実装していないため、汎用PCに接続できません。RKチップ相互接続、標準外に電源を入れたEPボードとカスタマイズ可能なRCマザーボードに適しています。フローチャートは次のとおりです。

<!-- Source PDF p.9 -->

![中国語ソースフローチャート、ページ9](/docs/rockchip-pcie-ep/assets/cn-p009-figure-01.webp)

*中国語のソースフローチャート、ページ9*

## 2 ハードウェア構成 {#2-hardware-configuration}

詳細なハードウェア設計については、RK の参照回路を要求します。例えば RK3588 の RK_PCIeEP_DEMO_RK3588_LP4XD200P232SD8_V10_20230323RZF.pdf の。実際の製品フォームファクタに PCIe EP ハードウェア設計をさらに適応させます。

## 3 DTS構成 {#3-dts-configuration}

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

独立系RKチップ相互接続(標準カードでは不要)の特別設定

1. reset-gpios = &lt;&gpio3 13 GPIO_ACTIVE_HIGH&gt;; 必須: PCIeインターフェイスのPERST#リセット入力を定義します。 細長かったおよびはんだ付けされたデバイスの両方のために、回路図内のこのピンを見つけて正しく設定してください。 そうしないと安定したリンクの確立は不可能です。

2. ウェイク・gpios = &lt;&gpio3 13 GPIO_ACTIVE_HIGH&gt;; 必須: PCIe インターフェイスの WAKE# 出力を定義します。 細長かったおよびはんだ付けされた装置のために、ピンを正しく見つけ、構成して下さい; さもないとホストは中断/再開の間に信号されることができません。

## 4 メニュー構成 {#4-menuconfig-configuration}

```text
CONFIG_PCIE_DW_ROCKCHIP_EP=y
# CONFIG_STRICT_DEVMEM is not set   #建议开发阶段关闭STRICT_DEVMEM限制，⽅便使⽤io命令调试
```

## 5 デバイスドライバの設定 {#5-device-driver-configuration}

PCIe EP(エンドポイント)デバイスドライバは、ルートコンプレックス(RC)で動作します。 バスの転送を制御し、アプリケーションで必要なカーネルインターフェイスを提供します。 RK RC Kconfig 設定は続きます。

```text
CONFIG_PCIE_FUNC_RKEP=y
```

一般的なRC-FUNCドライバ:RKチップは、パッケージがKOモジュールの構築をサポートしています。 chips_connect /パッチケネルx.xx / 通用RC-FUNC驱动を参照してください。

## 6 その他のソフトウェア設定 {#6-other-software-settings}

### 6.1 ソフトウェア開発ノート {#61-software-development-notes}

EPカードの設定はリンクされています。1つを変更すると、関連するすべての場所を更新します。BARサイズの場合、PCIeビンステージ(デュアルストレージスキーム)とSPLステージが含まれます。

<!-- Source PDF p.11 -->

### 6.2 PCIeビンステージ構成 {#62-pcie-bin-stage-configuration}

PCIe は、dram.bin 初期化前の EP モードで PCIe コントローラーを初期化するだけを初期化します。コンパイルされた pcie.bin とソースコードはカスタマイズ用に提供されています。バイナリは SDK/rkbin/rkxx/ の下のものです。ソースはパッチ*/bootloader の下にあります。直接 pcie.bin の設定を変更することをお勧めします。特別な変更のみソースから再構築してください。

#### 6.2.1 動的 pcie.bin の設定 {#621-dynamic-pciebin-configuration}

pcie.binは、一般的なPCIe設定用のバイナリで予約構成スペースを変更することができます:PCIe生成、PCIeレーン、シリアルバウドレート、PCIeベンダーIDおよびPCIeデバイスID。 rkbin/tools/pcie_idb_config.shを使用してください。 コマンド使用は次のとおりです。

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

これらの露出した設定が不十分である場合は、ソースコードをカスタマイズします。

#### ソースから pcie.bin をビルドする 6.2.2 {#622-building-pciebin-from-source}

ソースは、rkbinのツールに依存します。 rkbin/の横にそれを抽出するか、tools/mk_pcie_idb.shのboot_mergerおよびprogrammer_image_toolパスを変更して下さい。 コンパイルツールチェーンをsrc/platform/common/GCC/Cortex-A.mkから決定:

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

RK3588ビルドコマンド:

```text
./tools/mk_pcie_idb.sh RK3588
```

RK3568:

```text
./tools/mk_pcie_idb.sh RK3588
```

出力ファイル: pcie_idb.img

##### 6.2.2.1 BSP の設定 {#6221-bsp-configuration}

RK3588 の一例: src/platform/RK3588/bsp/platform.h

```text
#define BOOT_USING_UART_BAUD 1500000                      // 修改波特率，⽀持1500000或115200
```

##### 6.2.2.2 デフォルトバーの設定 {#6222-default-bar-configuration}

ソース: src/driver/pcie/pcie_ep.c. デモのデフォルトは、BAR4を除き、カスタマイズすることができます: BAR0:32bits 4MB, コマンドラインストリーム; BAR2: 64bits 64MB, データストリーム; BAR4: 32bits 1MB, EP PCIeレジスタ, 不変。 BAR4オフセットは、直接RCレジスタアクセスを許可します: 0: DMA; 0: DMA; 0x2000: iATU;

<!-- Source PDF p.13 -->

0x20000: MSI-Xテーブル

##### 6.2.2.3 BARサイズ設定 {#6223-bar-size-configuration}

PCIe_EP_Init()は、コントローラーのサイズ変更バー機能を使用してバーサイズを設定します。バーサイズ(bar_id * 0x8)は、対象バーIDとビット[13:8]を2^nとしてサイズを設定しています。ソースは、1MB(2^0)から8EB(2^20)の範囲を状態にします。 BAR0-5設定は次のとおりです。

```text
writel(0x2c0, resbar_base + 0x8 + 0 * 0x8);
writel(0x2c0, resbar_base + 0x8 + 1 * 0x8);
writel(0x6c0, resbar_base + 0x8 + 2 * 0x8);
writel(0x6c0, resbar_base + 0x8 + 3 * 0x8);
writel(0x0c0, resbar_base + 0x8 + 4 * 0x8); /* wired register */
writel(0x6c0, resbar_base + 0x8 + 5 * 0x8);
```

定義済みのマクロを使用して、Bar属性を構成します。32bitまたは64bit、およびPreFETCHなしで。

```text
    rockchip_pcie_ep_set_bar_flag(dbi_base, 0, PCI_BASE_ADDRESS_MEM_TYPE_32);
    rockchip_pcie_ep_set_bar_flag(dbi_base, 2, PCI_BASE_ADDRESS_MEM_PREFETCH |
PCI_BASE_ADDRESS_MEM_TYPE_64);
    rockchip_pcie_ep_set_bar_flag(dbi_base, 4, PCI_BASE_ADDRESS_MEM_TYPE_32);
```

不用な未使用バー:

```text
//writel(0x0, dbi_base + 0x100000 + 0x10 + 0 * 4);
writel(0x0, dbi_base + 0x100000 + 0x10 + 1 * 4); /* BAR1 disabled */
//writel(0x0, dbi_base + 0x100000 + 0x10 + 2 * 4);
//writel(0x0, dbi_base + 0x100000 + 0x10 + 3 * 4);
//writel(0x0, dbi_base + 0x100000 + 0x10 + 4 * 4);
writel(0x0, dbi_base + 0x100000 + 0x10 + 5 * 4);  /* BAR5 disabled */
```

PCIe Bin BARのサイズはリンク設定です。PCIe Bin(デュアルストレージ)、SPL、Kernel BARサイズの設定を一緒に更新します。

##### 6.2.2.4 BAR マッピング設定 {#6224-bar-mapping-configuration}

RK3588 の一例: src/platform/RK3588/bsp/platform.h

```text
#define BOOT_USING_PCIE_EP_BAR0_CPU_ADDRESS 0x3C000000    // 调整Bar0映射地址
```

コード実装:

<!-- Source PDF p.14 -->

```text
HAL_PCIE_InboundConfig(pcie, 0, 0, BOOT_USING_PCIE_EP_BAR0_CPU_ADDRESS);
```

PCIe.bin段のバーマッピングは、カーネルステージマッピングとは独立しており、必要に応じて異なる領域をマッピングすることができます。

##### 6.2.2.5 PHYモード構成 {#6225-phy-mode-configuration}

RK3588はGen3x4のデフォルトでphy0/1を結合します。それは源で述べたようにGen3x2、Gen3x1に割れるサポートします。RK3588 PCIe PHY 3x2の例:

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

RK3588 PCIe PHY 3x1の例:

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

#### 6.2.3 PCIeビン包装とプログラミング {#623-pcie-bin-packaging-and-programming}

##### 6.2.3.1 ソフトウェアツールでプログラミング {#6231-programming-with-software-tools}

1. pcie.binをpcie_idb.imgに変換します。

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

2. 別の画像プログラミングのために、pcie_idbのパーティションを追加します。 eMMCのフラッシュスタートアドレス0x40; SPIのフラッシュスタートアドレス0x100。 プログラミングツールconfig.iniでCLOSE_CHECK_IDB=TRUEを有効にします。 マスクモードを入力して、プログラミングボタンをクリックしてください。

3. 完全なパッケージでは、pcie_idbをパーティションテーブルに追加します。例はeMMCです。SPI NANDは異なるアドレスを使用します。

```text
CMDLINE:
mtdparts=rk29xxnand:0x00000400@0x00000040(pcie_idb),0x00000800@0x00002000(security),0x00002000@0x00004000(uboot),0x00010000@0x00006000(boot),0x00064000@0x00016000(rootfs),-@0x0007a000(userdata:grow)
```

パッケージファイルを修正: ツール/linux/Linux_Pack_Firmware/rockdev/rk3588-package-file-nvr-emmc / spi-nand.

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

build_emmc.shを実行して、update.imgを構築し、それをプログラムします。

<!-- Source PDF p.16 -->

##### 6.2.3.2プログラマーとプログラミング {#6232-programming-with-a-programmer}

EPカードファームウェアのプログラミングを参照してください。

### 6.3 SPLステージ構成 {#63-spl-stage-configuration}

#### 6.3.1 Kconfigの設定 {#631-kconfig-configuration}

このSPL機能は、以下の3つのKconfigエントリを持っています。 EP Bootを必要とする製品は、すべての3つを選択する必要があります。 EP Bootのない製品は、ソースで綴られるように、SPL_PCIE_EP_SUPPORのみが必要です。

```text
CONFIG_SPL_PCIE_EP_SUPPORT=y
CONFIG_SPL_RAM_SUPPORT=y
CONFIG_SPL_RAM_DEVICE=y
```

#### 6.3.2 デフォルトバー構成 {#632-default-bar-configuration}

デモのデフォルト, カスタマイズ可能以外 BAR4: BAR0:32bits 4MB, コマンドストリーム; BAR2: 64bits 64MB, データストリーム; BAR4: 32bits 1MB, EP PCIeレジスタ, 不変性. BAR4は、RCから直接アクセス可能なオフセット: 0: DMA; 0x2000: iATU; 0x20000: MSI-Xテーブル.

#### 6.3.3 BARのサイズの設定 {#633-bar-size-configuration}

pcie_bar_init()は、リサイズバーを使用してバーサイズを設定します。オフセット+0x8レジスタビット[13:8]は2^nとしてサイズを設定します。 ソースは、1MB(2^0)を8EB(2^20)に指定します。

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

定義済みのマクロで BAR 属性を構成します。32bit/64bit と PREFETCH です。

```text
        rockchip_pcie_ep_set_bar_flag(dbi_base, 0, PCI_BASE_ADDRESS_MEM_TYPE_32);
        rockchip_pcie_ep_set_bar_flag(dbi_base, 2, PCI_BASE_ADDRESS_MEM_PREFETCH |
PCI_BASE_ADDRESS_MEM_TYPE_64);
        rockchip_pcie_ep_set_bar_flag(dbi_base, 4, PCI_BASE_ADDRESS_MEM_TYPE_32);
```

不用な未使用バー:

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

SPL BARサイズは、PCIe Bin(デュアルストレージ)、SPL、Kernel BARサイズの設定にリンクされています。

#### 6.3.4 BARマッピング構成 {#634-bar-mapping-configuration}

pcie_inbound_config() は、各バーを内部メモリ領域にマップします。 対象アドレスを変更するには、RKEP_BAR0_ADDR と RKEP_BAR2_ADDR を変更します。

```text
/* BAR0: RKEP_BAR0_ADDR */
writel(RKEP_BAR0_ADDR, base + PCIE_ATU_CPU_ADDR_LOW);
writel(0, base + PCIE_ATU_CPU_ADDR_HIGH);
writel(0, base + PCIE_ATU_UNR_REGION_CTRL1);
/* PCIE_ATU_UNR_REGION_CTRL2 */
writel(PCIE_ATU_ENABLE | PCIE_ATU_BAR_MODE_ENABLE | (0 << 8),
       base + PCIE_ATU_UNR_REGION_CTRL2);
```

SPL BARマッピングは、カーネルマッピングとは独立しており、異なる地域をマップすることができます。

#### 6.3.5 PHYモード構成 {#635-phy-mode-configuration}

デモは、PCIe3x4モードのコントローラー0xfe150000を使用するので、PHYには4レーンもあります。 PHYは分割できるため、別のモードにpcie_cru_init()を変更します。 2lane+2laneの場合、PHY_MODE_PCIE_AGGREGATIONをPHY_MODE_PCIE_NANBNBに変更するか、または別の適切な値を変更してください。

<!-- Source PDF p.18 -->

RK3588 PCIe PHY 3x2 例:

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

RK3588 PCIe PHY 3x1の例:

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

#### 6.3.6 EPのブート構成 {#636-ep-boot-configuration}

EPはファームウェアを待ち、それを実行し、ダウンロードプロトコルのRCとファームウェアの場所のBootLoaderステージ間の合意を必要とする。 ダウンロードは、pcie_wait_for_fw(); 後段のロケーションは、pcie_update_atags()を使用します。 RC/EPコマンドとアドレスと間段のファームウェアの場所が一貫して残っているときにのみ、下のアドレスを変更します。 フロー全体を理解しずにそれらを変更しないでください。 RCは、最初に指定された場所にファームウェアをダウンロードし、実行コマンドを送信します。

1. 2つのファームウェア画像の同意されたダウンロード場所:

<!-- Source PDF p.19 -->

| ファームウェア | フォーマット | コンテンツ | アドレスをダウンロード |
| --- | --- | --- | --- |
| uboot.img | FIT | ATFとUボット | BAR2+0 |
| boot.img | FIT | カーネル、DTB、ラムディスク | BAR2+0x400000 |

2. ファームウェアの実行コマンド:

| コマンド | 所在地:東京都 | 値 | アクション |
| --- | --- | --- | --- |
| CMD_LOADER_RUN | BAR0 + 0x400 | 0x524b4501 | ダウンロードしたファームウェアを実行 |

2つのRC-downloaded画像のうち、SPL(EPブート環境)は直接uboot.imgをパースし、実行します。 RK固有のRAM_PARTITIONは、U-Bootにboot.img位置を渡します。 pcie_update_atags()は、ブートパーティションRAMの開始とSIZEを定義します。 デフォルトBAR2は64Mです:最初の4Mはuboot.img、残り60Mのためのboot.imgのために、RC CPUが直接BAR2を通して書き込むことを可能にします。これが不十分であるならば、RCはBAR2のサイズの限界なしでダウンロードするためにEP DMAを呼び出すことができます;更新RAM_PARTITIONのサイズは一貫して。

#### 6.3.7 SRNS の設定 {#637-srns-configuration}

SRNS 参照クロックをサポートする設計では、次のマクロを有効にします。EP は外部クロックに依存することなく、内部の 100MHz 参照時計を使用します。

```text
/* SRNS: Use Seperate refclk(internal clock) instead of from RC */
// #define PCIE_ENABLE_SRNS_PLL_REFCLK
```

SPL SRNSの設定は、PCIe Bin SRNS (デュアルストレージ)、SPL SRNS サイズ設定(ソースワーディング)、およびカーネル SRNS を一緒に更新します。

### 6.4 カーネルステージの設定 {#64-kernel-stage-configuration}

#### 6.4.1 バーのサイズの設定 {#641-bar-size-configuration}

rockchip_pcie_resize_barは、バーのサイズをサイズ変更することで設定します。オフセット+0x8を登録すると、ビット[13:8]は2^nとしてサイズを選択します。ソースは1MB(2^0)から8EB(2^20)です。 32bit/64bitおよびPreFETCH属性の定義済みのマクロを使用してください。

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

不用な未使用バー:

```text
/* Disable BAR1 BAR5*/
bar = BAR_1;
dw_pcie_writel_dbi(pci, PCIE_TYPE0_HDR_DBI2_OFFSET + 0x10 + bar * 4, 0);
bar = BAR_5;
dw_pcie_writel_dbi(pci, PCIE_TYPE0_HDR_DBI2_OFFSET + 0x10 + bar * 4, 0);
```

カーネルバーのサイズはリンクされています: PCIe Bin(デュアルストレージ)、SPL、Kernel BARのサイズを一緒に更新します。 カーネルバーマッピングはSPLとは独立しており、異なる地域をマップすることができます。

#### 6.4.2 BARマッピング構成 {#642-bar-mapping-configuration}

各バーは内部メモリ領域にマッピングされ、DTS を変更して、対象アドレスを変更します。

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

追加 bar1/bar5 メモリマッピングがサポートされ、自動的に bar1/5 を有効にします。 PCIe Bin/SPL が PCIe を初期化した場合、Bar1/5 の無効コードを BAR サイズの構成で記述します。

<!-- Source PDF p.21 -->

#### 6.4.3 SRNS の設定 {#643-srns-configuration}

SRNSのサポートは、開発パッケージから0001-TEST-kernel5.10-rk3588-SRNS.patchを入手するパッチとして供給されます。カーネルSRNSの設定は、PCIeビンSRNS(デュアルストレージ)とSPL SRNSサイズの設定(ソースワーキング)にリンクされています。それらを一緒に更新します。

### 6.5 EPカードファームウェアの構築 {#65-building-ep-card-firmware}

パッチディレクトリに従って、適切なパッチを適用し、シナリオを選択します。 PCIeビン、シングルストレージでフラッシュブート:pcie_idbを追加し、pcie_idb.imgを更新します。 normal_idbを追加し、normal_idb.imgを自動的にMiniLoaderAll.binを介して更新します。 他のパーティションイメージとupdate.imgを正常に構築します。 デュアルストレージ: RK PCIe EP デュアルストレージの章 Rockchip_Developer_Guide_Dual_Storage_CN.pdf に従います。 SDK は、デフォルトでは、デュアルストレージファームウェアを update.img にパッケージしません。 ツール/dual_storage を使用して、tools/dual_storage/README.txt で説明されているようにパーティション画像をコピーし、build.sh を実行します。 PCIeビンとEPブート、一般的なPCでフラッシュブート:pcie_idb/pcie_idb.imgとnormal_idb/normal_idb.imgを追加します(後者はMiniLoaderAll.bin)。 ホストは残りのファームウェアを供給します。 RK RC の場合、PCIe Bin の統合は省略される場合があります。SPL は EP Boot だけを実装し、EP ストレージはMiniloader のみを保持し、ホストは残りの部分を供給します。 一般的なブート:特別な設定なしで仕切りのイメージおよびupdate.imgを普通造ります。

<!-- Source PDF p.22 -->

### 6.6 EPカードファームウェアのプログラミング {#66-programming-ep-card-firmware}

シングルストレージ:ファームウェアのプログラミングは、通常のファームウェアと同一です。チップリリースのドキュメントの書き込みの章に従ってください。デュアルストレージ:Rockchip_Developer_Guide_Dual_Storage_CN.pdfで「RK PCIe EPデュアルストレージファームウェアパッケージ」を参照してください。

### 6.7 EPカードOTA {#67-ep-card-ota}

パーティションの更新は、パーティションテーブルを使用して、カーネルデバイスノードを作成する。 userspace は /dev/ の下のノードを書き込み、パーティションを更新します。 RK リカバリモード OTA またはこれらのデバイスノードを記述するカスタムソリューションを使用します。

1. PCIeビンOTAでフラッシュブート。シングルストレージ:通常のOTA、docs\Linux\Recovery\Rockchip_Developer_Guide_Linux_Recovery_CN.pdfの後に。デュアルストレージ:Rockchip_Developer_Guide_Dual_Storage_CN.pdfで「RK PCIe EPデュアルストレージOTAアップグレード」を参照してください。

2. PCIeビンとEPブートを統合するフラッシュブート用のOTA。 EPブートは、パーティションテーブルに追加しなければならないローダーパーティションのみを持っています。 NOR:EPカードのOTA &gt;デュアルストレージ&gt;NOR Ubootパーティション構成を参照してください。 EMMC:EMMCデュアルストレージセクションを参照し、パーティションテーブルに直接ローダーを追加します。 RK OTAは、ローダーを単独で更新することはできません。それを別々に実装します。 リスクが高いため、更新ローダーは推奨されません。 MiniLoaderAll.binとparameter.txtは、/dev/ノードに直接書き込むことはできません。 最初にバイナリファイルに変換します。

## 7 トラブルシューティング {#7-troubleshooting}

### 7.1 EPカードのブートトラブルシューティング {#71-ep-card-boot-troubleshooting}

EPカードSPLステージ出力:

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

実行が「RKEP: Init PCIe EP」で停止した場合、列挙は通常失敗します。EP参照クロック、12VパワーとPERST#のリリースを確認してください。EPカードカーネルステージ出力は次のとおりです。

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

EP デバイスドライバカーネルモジュール出力:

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

### 7.2 故障処理 {#72-fault-handling}

システム不安定性と外部干渉により、製品に不具合が生じます。PCIeには、プロトコルレイヤーでのCRCやエラーに対する再送信が含まれます。このソースは、正しいコントローラー出力を確実にするためにこれらを記述します。PCIeコントローラがデバイス操作を維持するための追加の対策を必要としないことを断念します。

<!-- Source PDF p.24 -->

#### 7.2.1 EPの健康状態 {#721-ep-health-status}

デバイスの健康を表す小さなEPプログラムを実行し、単にダニによって更新されます。 RCはEPが正常に動作しているかどうかを判断するためにそれを読みます。 デモは、健康状態の更新とクエリのためのBAR0スペースを予約します。

#### 7.2.2 Watchdogの {#722-watchdog}

RK3588はシステム障害の自動リセットのためのwatchdogを持っています。 健康状態プログラムからそれを供給することで、プログラムが停止したときにリセットできます。 ソースワーディングはEP PCIeモジュールが異常であり、他のモジュールの欠陥はシステムをハングアップしています。 この診断ワー キングはチェックを必要とします。 RCソフトウェアはEP開始されたリセットについて知りません。 PCIe物理レイヤーはその後再接続しますが、EPはバーアドレスが再開する前にRCprogrammedレジスタを復元する必要があります。

#### 7.2.3 熱いリセット {#723-hot-reset}

ソースは、ホットリセットのテキストでこのシグナルホストリセットを呼び出します。 これは、PCIe によって定義され、通常のデータレーン上に旅行します。 EP コントローラーはそれを検出し、中断します。 ハードウェアは、自動的に、バー関連のレジスタをリセットすることにより、HotReset に応答します。そのため、割込みハンドラは、正しい BAR と ATU の設定を復元するために再び EP を初期化する必要があります。

#### 7.2.4 暖かいリセット(PERST) {#724-warm-reset-perst}

PERSTは、PCIeモジュールを独立してリセットします。 観察は、x86がPCIeスロット電力なしでPERSTを再起動します。 EPは、したがって、PERST上で完全にリセットする必要があります。 RKの推奨事項は、電源オンリセットの同等を達成するためのRK3588およびPMIC NPORへの直接接続です。 RCが制御可能であり、この要件は弱くなり、PERSTはソフトウェアでハンドラがRK3588グローバルリセットをトリガーする中断GPIOになることができます。

#### 7.2.5 冷たリセット(リセット時の電源) {#725-cold-reset-power-on-reset}

電源オンリセットは、デバイス起動シーケンスに対応しています。

#### 7.2.6 独自に動力を与えられた RK の破片の相互連結と再調節し、中断して下さい/再開 {#726-reset-and-suspendresume-with-independently-powered-rk-chip-interconnection}

ハードウェア/ソフトウェア要件:RCは、PMU IOドメインでWAKE# GPIOを必要とします。GPIOウェイクアップは、PCIeの独立して実施しています。実際のEPブート時間に基づいて、ロックチップの増加、待ち合わせ-リンク-msをカバーします。 Rockchip_Developer_Guide_PCIe_CN.pdfを参照してください。 EPは、カーネルステージ構成下で独立して駆動するRKインターコネクション特別な設定に記載されているように、WAKE#とPERST# GPIOを実行する必要があります。

<!-- Source PDF p.25 -->

EP リセット制御信号を例外的なハードウェアの回復に提供し、ソフトウェアの回復のための Watchdog を有効にします。 この参照の設計はカスタマイズされたハードウェア/ソフトウェアの流れのために熱心な圧力テストを必要とします;それをプロジェクトの経験および条件に合わせて下さい。 リセットフロー:RCがEPが電源を入れている間リセットすると、RCユーザスペースはEPを通知し、サービス(ソフトウェアメッセージ通知を参照)を解除し、RCをリセットしてサービスを再初期化します。 RCが動力を与えられたままEPがリセットされると、RCのユーザスペースはEPを通知し、サービスを拒否し、EPをリセットし、回復する。RC PCIeレスキャンを含む。 中断/再開:EP を搭載した RC は、EP を通知し、サービスを拒否し、中断/再開をし、再スキャンを含む再初期化します。 RC は、EP が RC を指し、サービスを脱硝し、中断/再開し、RC のrescan を含む再初期化します。 両方のために、RCサラウンド→EPサラウンド→EPレッグ→RC再開などの注文シーケンスを使用してください。 EPは、RCを通知し、WAKE#を使用してRCを目覚めさせます。

{% endraw %}
