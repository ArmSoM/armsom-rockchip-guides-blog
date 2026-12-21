---
title: RockchipLinuxフラッシュオープンソースソリューション:完全な開発者ガイド
description: RockchipLinuxフラッシュオープンソースソリューション:完全な開発者ガイド — NAND、NOR、MTD、UBIFS、JFFS2、OTA、V3.18.0。
translation_key: 103-rockchip-flash-open-source
slug: 103-rockchip-flash-open-source
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- フラッシュ
- NAND
- NOR
- UBIFS
- MTD
excerpt: RockchipLinuxフラッシュオープンソースソリューション:完全な開発者ガイド — NAND、NOR、MTD、UBIFS、JFFS2、OTA、V3.18.0。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

RK-KF-YF-314 V3.18.0の中国製テクニカルボディをベースに、同バージョンの英語ソースからチェック。 スコープ:FSPI (旧SFC)、Linux 4.4、4.19、5.10、6.1 のチップ。 ソースは、初期の4.4 SDK独自の実装とオープンソースへの移行について説明します。これは、すべてのArmSoM BSPの保証ではなく、歴史的なベンダーのコンテキストです。 プラットフォーム参照のみ: ボードフラッシュタイプ、配線、ローダー、SDK/BSP、カーネルドライバの設定を確認します。 ArmSoM ハードウェア検証は行いません。 オリジナルの英語力で、

> ソースの競合: 承認されるように中国ベースライン。 §5.3.1 NANDオフ\|パーティションはバイト(ページアライメント、OBを除く)にあり、カウントは16進数ページカウントです。 代わりに、英語のソースはページとバイトをそれぞれ言います。 実行前に実際のUボットコマンドの実装を確認します。 ENV SPI NAND IDBの場合、中国語はブロック1〜3と英語1–7を指しています。 中国値を保持し、ローダーを確認してください。 ソースの式 5456KB + 4KB *256 = 6456KB は矛盾しています; 512B/s は、SPI NOR 段落で述べたセクターユニットと SPI NAND に使用されるもチェックする必要があります。消去、プログラミング、パーティションコマンドは、データを永久に破壊することができます。どれも実行されました。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinuxカーネル](https://github.com/rockchip-linux/kernel)

<!-- Chinese baseline PDF p.7 -->

## 1 オープンソースのソリューションノート {#1-open-source-solution-notes}

### 1.1 ソリューション機能 {#11-solution-features}

下記のオープンソースの実装機能を確認します。

| ソリューション | 主な対応フラッシュタイプ | デバイスの種類を登録 | サポートされているファイルシステムの主なサポート | プログラミングの対応方法 |
| --- | --- | --- | --- | --- |
| SLC NANDオープンソースソリューション(parallel NAND) | SLC のナンド | mtd 装置、ubiblock | スカッシュFS、UBIFS | USB、SDカードおよびプログラマーの更新 |
| SPI NANDオープンソースソリューション | SPI ナンド | mtd 装置、ubiblock | スカッシュFS、UBIFS | USB、SDカードおよびプログラマーの更新 |
| SPI NORオープンソースソリューション | SPI ノル | mtd デバイス、mtdblock デバイス | スカッシュFS、JFFS2 | USB、SDカードおよびプログラマーの更新 |

主なチェック: 選択されたフラッシュデバイスタイプとファイルシステムが要件を満たしているかどうか。

### 1.2 NANDフラッシュ選択 {#12-nand-flash-selection}

UBIFS画像はNANDデバイス仕様に依存し、異なるページサイズまたはブロックサイズを持つデバイス間で共有することはできません。 NANDコンポーネントの仕様は一貫して維持しなければなりません。 このドキュメントではSLC NANDが並行するNANDを意味します。

### 1.3 チップによるパーティショニング・エクステンションのサポート {#13-partition-extension-support-by-chip}

パーティション構成で説明したように、RK SDKは特別なMTDパーティション拡張を追加します。各チップのサポートを確認してください。

<!-- Chinese baseline PDF p.8 -->

| チップ | GPTパーティション拡張 | ENV の仕切り延長 |
| --- | --- | --- |
| RK3308 | Y | N |
| RV1126 & RV1109 | Y | N |
| RK3568 & RK3566 | Y | N |
| RK3588 & RK3588s | Y (デフォルト) | 任意Y () |
| RV1106/RV1103 | N | Y |
| RK3528 | Y | N |
| RK3562 | Y | N |
| RK3576 | Y | N |
| RV1106B/RV1103B | N | Y |
| RK3506 | Y | N |

### 1.4 FSPI/SFC のキーの特徴 {#14-fspisfc-key-features}

オープンソースストレージを使用する SoCs のみがリストされています。

| SOC | FSPI/SFC IO レート | FSPI/SFCdata io ライン | ROM ContRead サポート |
| --- | --- | --- | --- |
| RK3308 | <= 48MHz (推奨) | x1\x4 | N |
| RV1126 & RV1109 | <= 125MHz | x1\x4 | N |
| RK3568/RK3566 | <= 150MHz、固定周波数OSC\50\75\100\125\150 MHz | x1\x4 | N |
| RK3588/RK3588s | <= 150MHz | x1\x4 | N |
| RV1106/RV1103 | <= 150MHz; 125MHz および 150MHz はサポートしましたが、ディバイダーの限界のために利用できる中間の頻度は使用できません | x1\x4 | N |
| RK3528 | <= 150MHz | x1\x4 | N |
| RK3562 | <= 150MHz | x1\x4 | N |
| RK3576 | <= 133MHz;時計部による125MHzに限られる | x1\x4 | Y |
| RV1106B/RV1103B | FSPI0 <= 133MHz,FSPI1 <= 125MHz | x1\x4 | Y |
| RK3506 | <= 133MHz | x1\x4 | Y |

注:

<!-- Chinese baseline PDF p.9 -->

IP は x4 をサポートし、x2 と互換性がありますが、オープンソースフレームワークはデュアル SPI をサポートしていません。IP はより高い周波数をサポートしていますが、SDK は通常、低レートにデフォルトで動作します。80MHz は、プロジェクトとデバイス制限に合わせて調整可能です。Quad SPI NAND は通常、最大 133MHz をサポートします。Quad SPI NOR は、133MHz まで、一部のリーチでは 166MHz です。Octal SPI Flash は通常、200MHz まで対応しています。 デバイス限界付近では、実際の速度を測定して、必要に応じて周波数をオーバークロックし、低下させます。オシロスコープ測定平均レートに対するデバイス仕様に合わせることは、通常十分なものです。

### 1.5 パーティションの拡張子と IDB レイアウト {#15-partition-extensions-and-idb-layout}

#### 1.5.1 パーティション拡張方式 {#151-partition-extension-schemes}

| チップ | GPTパーティション拡張 | ENV の仕切り延長 |
| --- | --- | --- |
| RK3308 | デフォルトスキーム(互換性スキーム1) | N |
| RV1126/RV1109 | デフォルトスキーム(互換性スキーム2) | N |
| RK3568/RK3566 | デフォルトスキーム | N |
| RK3588/RK3588s | デフォルトスキーム | N |
| RV1106/RV1103 | N | デフォルトスキーム |
| RK3528 | デフォルトスキーム | N |
| RK3562 | デフォルトスキーム | N |
| RK3576 | デフォルトスキーム | N |
| RV1106B/RV1103B | N | デフォルトスキーム |
| RK3506 | デフォルトスキーム | N |

GPT パーティション拡張 IDB 互換性スキームの変更の計画を参照してください。

#### 1.5.2 ENVの隔離IDBのレイアウト {#152-env-partition-extension-idb-layout}

| ストレージタイプ | idb の開始アドレス | 複数のコピー要件 |
| --- | --- | --- |
| SLC のナンド | 256KB | 必要な2つの画像コピー |
| SPI ナンド | 256KB | 複数の画像コピーが必要 |
| SPI ノル | 64KB | 必要な2つの画像コピー |

<!-- Chinese baseline PDF p.10 -->

#### 1.5.3 GPTの仕切り延長IDBのレイアウト {#153-gpt-partition-extension-idb-layout}

| ストレージタイプ | idb の開始アドレス | 複数のコピー要件 |
| --- | --- | --- |
| SLC のナンド | フラッシュブロックサイズ(128KBまたは256KB) | ツールは2つのコピーをサポートしなければなりません。サイズはフラッシュブロックのサイズに整列します |
| SPI ナンド | フラッシュブロックサイズ(128KBまたは256KB) | ツールは2つのコピーをサポートしなければなりません。サイズはフラッシュブロックのサイズに整列します |
| SPI ノル | 64KB | ツールは2つのコピーをサポートしなければなりません。 64KBに整列するサイズ |

PCのアップグレードツールは、デュアルコピーIDBプログラミングをサポートしています。 互換性スキーム1:RK3308 SPI NOR IDBは、1〜8のSPI NANDブロックを複数IDBコピー領域に変換し、5つのコピーを保持します。 スキーム2:RV1126 / RV1109 SPI NOR IDBは、32KBで始まり、唯一のコピーをサポートしています。

## 2 ストレージドライバの設定 {#2-storage-driver-configuration}

### 2.1 基本SPLとUボット構成 {#21-basic-spl-and-u-boot-configuration}

defconfig設定:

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

rkflash/rknandマクロの設定を削除します。

```text
CONFIG_RKFLASH=n
CONFIG_RKNAND=n
```

ドライバーファイル:

```text
./drivers/mtd/nand/raw          //SLC Nand 主控驱动及协议层
./drivers/mtd/nand/spi          //SPI Nand 协议层
./drivers/spi/rockchip_sfc.c    //SPI Flash 主控驱动
./drivers/mtd/spi               //SPI Nor 协议层
```

SPI NOR では、drivers/mtd/spi/spi-nor-ids.c に相談してください。 ソースは、サポートされているデバイス SPI NAND を呼び出します。ここでは、レビューのために保持された明らかな用語の矛盾。 Winbound SPI NAND の場合、drivers/mtd/nand/spi/winbond.c に相談してください。 他のデバイスは同じディレクトリにあります。 フラッシュ ID またはパッケージのマーキングでソースを一致させます。

### 2.2 基本的なカーネル構成 {#22-basic-kernel-configuration}

#### 2.2.1 SLC の否定的 {#221-slc-nand}

フレームワークの概要:

| ソリューション | 主な対応フラッシュタイプ | コントローラーのドライバー | Flashフレームワーク |
| --- | --- | --- | --- |
| SLC NANDオープンソースソリューション | SLC のナンド | ドライバー/mtd/nand/raw | ドライバー/mtd/nand/raw |

defconfig設定:

<!-- Chinese baseline PDF p.12 -->

```text
CONFIG_RK_NANDC_NAND=n   /* 不兼容 */
CONFIG_MTD_NAND_ROCKCHIP_V6=y /* NandC v6 可根据 TRM NANDC->NANDC_NANDC_VER 寄存器确认，
0x00000801 */
# CONFIG_MTD_NAND_ROCKCHIP_V9=y /* NandC v9 可根据 TRM NANDC->NANDC_NANDC_VER 寄存器确认，
0x56393030 */
CONFIG_MTD_CMDLINE_PARTS=y
```

#### 2.2.2 SPI NOR/NAND(スピー・エスピー・ノー) {#222-spi-nornand}

##### 2.2.2.1 Linux 4.19 以降 {#2221-linux-419-and-earlier}

フレームワークの概要:

| ソリューション | 主な対応フラッシュタイプ | コントローラーのドライバー | Flashフレームワーク |
| --- | --- | --- | --- |
| SPI NANDオープンソースソリューション | SPI ナンド | ドライバー/ rkflash | ドライバー/ rkflash |
| SPI NORオープンソースソリューション | SPI ノル | ドライバー/ rkflash | ドライバー/ rkflash |

defconfig設定:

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

DTSの設定:

```text
&sfc {
    assigned-clocks = <&cru SCLK_SFC>; # 选择 dtsi sfc 设备节点中的 clk_sfc 对应时钟源修改 IO 速率
    assigned-clock-rates = <100000000>;
    status = "okay";
};
```

##### 2.2.2.2 Linux 5.10以降 {#2222-linux-510-and-later}

フレームワークの概要:

<!-- Chinese baseline PDF p.13 -->

| ソリューション | 主な対応フラッシュタイプ | コントローラーのドライバー | Flashフレームワーク |
| --- | --- | --- | --- |
| SPI NANDオープンソースソリューション | SPI ナンド | drivers/spi/spi-rockchip-sfc.c | ドライバー/mtd/nand/spi |
| SPI NORオープンソースソリューション | SPI ノル | drivers/spi/spi-rockchip-sfc.c | ドライバー/mtd/spi-nor |

Winbound SPI NOR では、サポートされているデバイスが drivers/mtd/spi-nor/winbond.c にリストされています。他のベンダーは同じディレクトリにあります。Winbound SPI NAND では、drivers/mtd/nand/spi/winbond.c と他のデバイス用の同じディレクトリファイルを使用します。一致するフラッシュ ID またはパッケージのマーキング。ソフトウェアは、フラッシュ ID によってデバイスを識別します。ソース構成とコントローラー DTS バス幅の両方がクワッド/オクタールの場合、ドライバーはクワッド/オクタル転送を選択します。 def 設定:

```text
CONFIG_SPI_ROCKCHIP_SFC=y
CONFIG_MTD_SPI_NAND=y
CONFIG_MTD_SPI_NOR=y
```

DTSの設定:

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

### 2.3 パーティション構成 {#23-partition-configuration}

#### 2.3.1 MTDパーティションの基本 {#231-mtd-partition-basics}

オープンソースのフラッシュソリューションは、MTDデバイスとしてストレージを登録し、標準的なmtdパーティション情報のみを解析します。上流は通常、カーネルのDTS cmdlineでmtdpartsを定義します。

<!-- Chinese baseline PDF p.14 -->

#### 2.3.2 GPTパーティションの拡張子 {#232-gpt-partition-extension}

U-Boot で GPT を解析する RK SDK の中には、MTD mtdparts 情報を生成し、cmdline を介してカーネルに渡します。対応するパーティション拡張セクションでチップのサポートを確認します。GPT-to-mtdparts 変換は u-boot/drivers/mtd_blk.c で実装されています。GPT は、MTD Partition と同様のパラメーターファイルによって構成され、4 つの違いがあります。

1. 型式をGPTに設定します。

2. パラメータのパーティションを定義しない。定義されている場合は、未使用です。

3. 最後のパーティションに成長キーワードを追加します。

4. MTDはrootfs UUIDを必要としません。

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

GPTパーティションテーブルアップグレードシーケンス:

1. パラメータからパーティション定義を読みます。

2. 積込み機から保管容量を取得します。

3. 最終パーティションサイズを調整し、GPTファイルを作成します。

4. ストレージのタブでテーブルをプログラム 0 と -33 (end) 。

5. パラメータファイル自体は、ストレージに書かれていません。

#### 2.3.3 ENVの仕切り延長 {#233-env-partition-extension}

RK SDK は、標準の U ボット環境変数が cmdline を介してカーネルに渡された ENV パーティションをサポートしています。 パーティション拡張セクションでチップのサポートを確認します。 U ブートの下の ./tools/mkenvimage を使用して ENV イメージを作成します。 env.txt などのカスタム設定ファイルを使用します。

<!-- Chinese baseline PDF p.15 -->

```text
mtdparts=spi-nand0:256K(env),256K@256K(idblock),4M(uboot),8M(boot),72M(rootfs),32M(userdata),-(media)
sys_bootargs=ubi.mtd=4 root=ubi0:rootfs rootfstype=ubifs
```

SPI NAND の例: ./tools/mkenvimage -s 0x40000 -p 0x0 -o env.img env_.txt。 SPI NOR 例: ./tools/mkenvimage -s 0x10000 -p 0x0 -o env.img env.txt。 実際の SDK およびその開発マニュアルに従ってsys_bootargsを設定してください。

#### 2.3.4 NANDパーティション計画 {#234-nand-partition-planning}

悪いブロックの取り替え、特にUブートのためのSLC/SPI NANDの仕切りごとの3–4フラッシュ ブロックを予備にして下さい。 10MBの上で、4 +パーティションブロックカウントを使用して予約を増加* 1%; 128KBブロックと16MBオムパーティション(128ブロック)のために、検討5. パーティションをアライグすると、ブロックサイズがフラッシュされます。 ブロックテーブルの4ブロックをグローバルに予約し、最後のユーザーパーティションから除外します。 これらを含めて、4つの意図的にマークされた悪いブロックを作成し、4つのブロックで使用可能な容量を削減します。 小さな画像は、まだ機能するかもしれませんが、テーブルエリアを含むことは、捨てられたままです。

### 2.4 ベンダーの貯蔵 {#24-vendor-storage}

ベンダストレージは、SN/MACなどの小型非安全なデータを格納します。 IDB の後に vnvm を定義し、uboot の前に、できれば 4 つのフラッシュ ブロック: SPI NOR 256KB、SPI NAND 1MB (128KB/256KB 互換)。 parameter.txt の例: NOR 0x00000200@0x00000800 (vnvm)、NAND 0x00000800@0x00001800(vnvnvm)。 env.txt: NOR 256K@1M(vnvm)、 NAND 1M@3M(vnvm)。 U-BootはCONFIG_MTD_BLK = y; 実装arch/arm/mach-rockchip/vendor.c、インタフェース./arch/arm/include/asm/arch-rockchip/vendor.h。カーネルはCONFIG_ROCKCHIP_MTD_VENDOR_STORAGE=y、drivers/soc/rockchip/mtd_vendor_storage.cおよび./include/linux/soc/rockchip/rk_vendor_storage.hを使用します。

<!-- Chinese baseline PDF p.16 -->

PCツール、製造ツール、カーネルのユーザースペースインターフェイスがサポートされています。 Rockchip_Application_Notes_Storage_CN.pdf を参照してください。

## 3つのカスタマイズされた解決 {#3-customized-solutions}

### 3.1 SPI NAND連続読み取りモード付きサンダーブート {#31-thunder-boot-with-spi-nand-continuous-read-mode}

一部のSPI NANDファミリーは、ページサイズの制限なしに継続的に読み上げをサポートし、20MB/sから50MB/sについて特定のワークロードを増加させる可能性があります。 RK は、この機能を Thunder Boot: ROM は、サポートされている SoCs の継続的な読み込み (FSPI/SFC の機能の下でのサポートを Rom ContRead 参照) を介してロードします。 SPL は、連続読み取りも使用しています。 usbplug はプログラミング中に悪いブロックを置き換え、圧縮前に ECC 結果をチェックすることなく高速な ramdisk 連続的な読み込みを可能にします。 他のステージでは、従来のバッファー 読み込み 小さいファイルシステムが恩恵を受けていないため。 コストが高いです。 悪いブロックマッピングのためにフラッシュエンドでbbm_reservedを準備します。 1Gbitの場合:ブロック[0000,999]ユーザ/スキャン; [1000,1019]ユーザー/リプレイ/ bbm_reserved; [1020,1023] 予約/RKのbbt。 2Gbitの場合: [0000,2003] ユーザ/スキャン; [2004,2043] ユーザー/リプレイ/bbm_reserved; [2044,2047] 予約/RK ボット。 4Gbitの場合: [0000,4011] ユーザ/スキャン; [4012,4091] ユーザ/リプレイ/bbm_reserved; [4092,4095] 予約/RK bbt. デバイス全体のリマッピングは、プリプロセッシングとして起こる必要がありますので、プログラマー事前バーンはサポートされていません。サポートされているROMの場合、_CONT_TB.iniを終了するrkbinローダーパッケージ設定を選択します。

<!-- Chinese baseline PDF p.17 -->

SPL/U-Boot で CONFIG_SPI_NAND_CONT_READ を有効にします。カーネルではロックチップ、雷ブート-sfc ノード、CONFIG_ROCKCHIP_THUNDER_BOOT_SFC を有効にします。

### 3.2 SPI NOR AUTO_MERGEソフトウェアソリューション {#32-spi-nor-auto_merge-software-solution}

#### 3.2.1 導入 {#321-introduction}

RK SDKは、cs-gpioを介して追加のSPI NORをサポートしていますが、デバイスは独立して動作します: PCツールプログラムCS0のみ、SPL / U-Boot / Linuxは、CS0 / CS1を個別に管理します。 AUTO_MERGEは、2つのSPI NORをPCツールとSPL / U-Boot / Linux用の1つの仮想ダブルキャパシティデバイスに結合します。 チップは同じモデルでなければなりません。 シングルチップハードウェアは互換性がありますが、CS1N GPIOピンは起動時にプロービング信号を放つ。高速ブートプロジェクトでは、ラムディスクなどのファームウェアのプリロードは、デバイスにスパンする必要はありません。 usbplug_auto_mergeはオープンソースであり、Uブートから構築されていますが、USBのダウンロードのみをサポートしています。 UARTは、CS1 GPIO用にクローズドソースusbplug.binを再構築する必要があります。 次のUボットパッチを確認します。

```text
spi: rockchip_sfc: Support auto_merge

Change-Id: I4416b004d315f2f5689312b1eb53e36fce7f6bbf
Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

次のカーネルパッチを確認します。

```text
spi: rockchip-sfc: Support sfc-cs-gpio

Change-Id: I24bfbf39ed7bea0596f299d3413159c7e2038ba8
Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese baseline PDF p.18 -->

#### 3.2.2 基本構成 {#322-basic-configuration}

rv1103b の設定例: U-Boot DTS の設定。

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

U ボット CS0/CS1 GPIO IOMUX の設定。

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

U-Boot defconfig の設定。

```text
CONFIG_SPI_FLASH_AUTO_MERGE=y
CONFIG_SPL_GPIO_SUPPORT=y
```

カーネル DTS の設定。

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

カーネルの defconfig の設定。

```text
CONFIG_MTD_SPI_NOR_AUTO_MERGE=y
```

#### 3.2.3 USBPLUGの更新 {#323-usbplug-update}

usbplug.binはRockchipブートプログラミングファームウェアです。 auto_mergeでは、U-Bootソースディレクトリの推奨CS1 GPIOとデフォルトusbplug_auto_mergeバージョンを使用します。

```text
./make.sh rv1103b-usbplug
cp u-boot.bin ./../rkbin/bin/rv11/rv1103b_usbplug_*.bin
./make.sh loader
```

デフォルト CS1 GPIO 設定は、選択した usbplug_auto_merge ファームウェア:

| チップ | CS1 GPIOの特長 |
| --- | --- |
| RV1103B | GPIO2_A6 |

<!-- Chinese baseline PDF p.20 -->

#### 3.2.4 機能テスト {#324-functional-testing}

ストレステストと rockchip_test flash_stresstest : 加えます 20MB userdata パーティションを使用して JFFS2 SPI NOR デバイスをスパニング

## PCツールで4プログラミング {#4-programming-with-pc-tools}

### 4.1 PCプログラミング:GPTの仕切り延長 {#41-pc-programming-gpt-partition-extension}

AndroidTools V2.7.8以降とupgrade_tools V1.5.6以降が必要です。 NAND PCプログラミングは、IDBをブロック1–7にコピーします。 2KBページのフラッシュの最初の1MB、または4KBページのフラッシュの2MB、GPTおよびIDBを保持しています。 NORプログラミングは、2つのIDBコピーを作成します。 64KBで、それはすぐに2番目の後に64KBサイズのアライメントです。 開発中にGPTを変更した後、トランジットモードは、UBIFSツールを消去します。

### 4.2 PCプログラミング:ENVの仕切り延長 {#42-pc-programming-env-partition-extension}

SocToolKit は、Windows と Linux で利用可能な、マッチング制作ツールで使用できます。

## 5 OTA(オタオ) {#5-ota}

### 5.1 OTAノート {#51-ota-notes}

オンラインのアップグレード前にターゲットUBIFSファイルシステムをアンマウントします。 パラメータのパーティション情報を使用してMTDデバイスの場合、GPTとIDBが更新されなければならない場合は、parameter.txtにgpt / IDbパーティションを追加します。

<!-- Chinese baseline PDF p.21 -->

128KBブロックNAND:0x00000100@0x00000000(gpt)、0x00000700@0x00000100(idb)。 256KB-block NAND:0x00000200@0x00000000(gpt)、0x00000e00@0x00000200(idb)。 SPINOR:0x00000080@0x00000000(gpt)、0x00000780@0x00000000(gpt)。 SPI NOR:0x00000080@0x00000000(gpt)、0x000$0800x00000000(gpt)、0x000$0x000$0x00000000(gt(gt(gt)

### 5.2 イメージソース {#52-image-sources}

OTAは、あらかじめ作成された画像のみをサポートし、フラッシュプログラムの章で画像の作成を参照してください。

### 5.3 コマンドラインからオンラインMTDパーティションの更新 {#53-online-mtd-partition-updates-from-the-command-line}

MTD パーティションの UBIFS では、シェルベースの UBIFS 更新チャプターを使用します。この MTD 手順は、IDB、U-Boot やカーネルなどのファイルシステムなしで、既読のファームウェアのパーティションを懸念します。

#### Uブートの5.3.1 SLC NAND {#531-slc-nand-in-u-boot}

ナンド情報:

```text
nand info
```

ナンドの消去:

```text
nand erase off size
```

オフとサイズ:ブロックサイズの整列、バイト、六角形のみ、OOBを除く。 128KBデータと8KB OOBの場合、128KBを使用します。 ナンド書き込み:

```text
nand write.raw[.noverify] - addr off|partition [count]
```

addr: hexadecimal メモリアドレス。 off\|パーティション: ページ整列、バイト、16進数、OOB (128KB データ + 8KB OOB カウントとして 128KB) を除く。カウント: ページ、16進数; 画像サイズに OOB を含める、例えば 0x800 データ + 0x80 OOB はカウント = file_sizeXZ / デフォルトで有効です。

```text
nand read.raw - addr off|partition [count]
```

<!-- Chinese baseline PDF p.22 -->

addr: hexadecimal メモリアドレス。 off\|パーティション: OOB (128KB データ + 8KB OOB カウントを 128KB に含ま、ページ揃え、16進数、画像サイズに OOB を含めるなど。 0x800データ+ 0x80 OOBは数 = file_size/0x880を与えます。 推奨パーティション更新シーケンス:

```text
tftp 0x4000000 rootfs.img
nand erase 0x600000 0x200000                        /* 升级分区时先擦除整个分区 */
nand write.raw 0x4000000 0x600000 0x1000
```

#### カーネルの 5.3.2 SLC NAND {#532-slc-nand-in-the-kernel}

flash_erase:

```text
flash_erase       /* 例如: flash_erase /dev/mtd1 0 0 */
```

ナンドゥンプ:

```text
nanddump -o -n --bb=skipbad /dev/mtd3 -f /userdata/boot_read.img
```

--bb=skipbad: 悪いブロックをスキップします。 -o: OOB データを読み込みます。 -n: ECC なしで読みます。 nandwrite:

```text
nandwrite -o -n -p /dev/mtd3 /rockchip_test/rockchip_test.sh
```

-o: 入力には OOB; -n が含まれている。 ECC なしで書き込む。 推奨パーティション更新シーケンス:

```text
flash_erase /dev/mtd4 0 0                       /* 升级分区时先擦除整个分区 */
nandwrite -o -n -p /dev/mtd4 /userdata/boot.img
sync
nanddump -o -n --bb=skipbad /dev/mtd4 -f /userdata/boot_read.img -l 0xXXXX
md5sum /userdata/boot_read.img ...              /* 建议添加校验 */
```

<!-- Chinese baseline PDF p.23 -->

#### Uブートの5.3.3 SPI NAND {#533-spi-nand-in-u-boot}

SPI NAND は、nand コマンドを使用できません。cmd/mtd.c を使用します。これは、悪いブロックをスキップします。mtd 消去:

```text
mtd erase <name> <off> <size>
```

名前: SPI NAND MTD デバイス用の spi-nand0。 オフとサイズ: ブロックサイズの整列、バイト、半 x 進数のみ。 mtd 書き込み:

```text
mtd write <name> <addr> <off> <size>
```

名前: spi-nand0。 addr: メモリアドレス、16進数のみ。 オフとサイズ: ページサイズの整列、バイト、16進数のみ。 mtd 読み込み:

```text
mtd read <name> <addr> <off> <size>
```

名前: spi-nand0。 addr: メモリアドレス、16進数のみ。 オフとサイズ: ページサイズの整列、バイト、16進数のみ。 推奨パーティション更新シーケンス:

```text
tftp 0x4000000 rootfs.img
mtd erase spi-nand0 0x600000 0x200000                       /* 升级分区时先擦除整个分区 */
mtd write spi-nand0 0x4000000 0x600000 0x200000
```

#### カーネルの 5.3.4 SPI NAND {#534-spi-nand-in-the-kernel}

flash_erase:

```text
flash_erase       /* 例如: flash_erase /dev/mtd1 0 0 */
```

ナンドゥンプ:

```text
nanddump --bb=skipbad /dev/mtd3 -f /userdata/boot_read.img
```

<!-- Chinese baseline PDF p.24 -->

--bb=skipbad: 悪いブロックをスキップします。 nandwrite:

```text
nandwrite -p /dev/mtd3 /rockchip_test/rockchip_test.sh
```

推奨パーティション更新シーケンス:

```text
flash_erase /dev/mtd4 0 0                       /* 升级分区时先擦除整个分区 */
nandwrite -p /dev/mtd4 /userdata/boot.img
sync
nanddump --bb=skipbad /dev/mtd3 /userdata/boot_read.img -l 0xXXXX
md5sum /userdata/boot_read.img ...              /* 建议添加校验 */
```

#### Uブートの5.3.5 SPI NOR {#535-spi-nor-in-u-boot}

MTD インターフェイスを使用する。 cmd/sf.c は代替品です。 mtd 消去:

```text
mtd erase <name> <off> <size>
```

名前: SPI NOR MTD の no0 。オフとサイズ: セクターは一直線に (4KB は部門ごとに)、バイト、半径だけ。mtd は書きます:

```text
mtd write <name> <addr> <off> <size>
```

名前:No.0. addr: メモリアドレス, hexadecimal のみ。 オフとサイズ: 最小バイトのアライメント、バイト単位、六角形のだけ。 mtd 読み込み:

```text
mtd read <name> <addr> <off> <size>
```

名前:No.0. addr: メモリアドレス, hexadecimal のみ。 オフとサイズ: 最小バイトのアライメント、バイト単位、六角形のだけ。 推奨パーティション更新シーケンス:

<!-- Chinese baseline PDF p.25 -->

```text
tftp 0x4000000 rootfs.img
mtd erase nor0 0x600000 0x200000                        /* 升级分区时先擦除整个分区 */
mtd write nor0 0x4000000 0x600000 0x200000
```

#### カーネルの 5.3.6 SPI NOR {#536-spi-nor-in-the-kernel}

mtd_debugインターフェイスを使用します。

### 5.4 コマンドラインからオンライン UBIFS イメージのパーティションの更新 {#54-online-ubifs-image-partition-updates-from-the-command-line}

UBIFSファイルシステム → UBIFS OTA を参照してください。

### 機能インターフェイスによる5.5 MTDの仕切りの更新 {#55-mtd-partition-updates-through-function-interfaces}

UBIFS を使用した MTD イメージでは、シェル UBIFS-update チャプターをフォローします。これらの 生の MTD 操作対象ファイルシステムフリー読み取り専用 IDB/U-Boot/kernel パーティション。 U-Boot: drivers/mtd/nand/raw/nand_util.c で悪いブロックアウェア読み込み/書き込み/消去 API を使用します。 小さな完全な書き込み(電源オンあたり2KBの下で推奨)については、drivers/mtd/mtd_blk.cのRK MTD-toブロックインターフェイスを検討してください。 書き込みは、要求サイズに関係なく、対応するフラッシュブロックを消去します。 頻繁なフラグメントされた書き込みは、フラッシュライフを削減します。 カーネル:mtd-utils ./miscutils/nandwrite.c と ./miscutils/flash_eraseall.c に相談し、悪臭対策 API を使用します。 Userspace: include/uapi/mtd/mtd-abi.h で記載されている MTD ioctl コマンドと同じ例を使用します。 返し値: 0 は有効なデータ/ECC OK を意味します。 -EUCLEAN は、EPC の有効なデータが最大の補正機能で、読み書きや再書き込みでさわやかなことを考慮します。 -EBADMSG は、悪いデータ/ECC の故障を意味します。 -EIO および他のエラーは、無効なデータとコントローラーまたは他の処理の失敗を示しています。 一般的なリターン値処理は次のとおりです。

<!-- Chinese baseline PDF p.26 -->

```text
ret = mtd_read(mtd, from, len, &retlen, data);
if (ret < 0 && ret != -EUCLEAN) {
    return ret;
}
```

## 6 ファイルシステム {#6-filesystems}

### 6.1 UBIFSファイルシステム {#61-ubifs-filesystem}

#### 6.1.1 導入 {#611-introduction}

UBIFSは、Unsorted Block Image File System を意味し、一般的には JFFS2 の成功者として未加工 NAND で使用されます。 ソースは UBIFS サブシステムを介して MTD との相互作用を扱うと述べています。

#### 6.1.2 構成 {#612-configuration}

カーネルのサポート:

```text
CONFIG_MTD_UBI=y
CONFIG_UBIFS_FS=y
CONFIG_UBIFS_FS_ADVANCED_COMPR=y
CONFIG_UBIFS_FS_LZO=y /* 建议选⽤ lzo 压缩 */
```

#### 6.1.3 イメージの作成および土台 {#613-image-creation-and-mounting}

##### 6.1.3.1 オフライン画像作成 {#6131-offline-image-creation}

詳しいコマンドの説明:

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

手順:

1. UBIFSイメージを作成する。通常は以下のパラメータのみの設定が必要です。

```text
mkfs.ubifs -F -d rootfs_dir -e real_value -c real_value -m real_value -v -o rootfs.ubifs
```

2. フラッシュプログラミング形式に変換します。

```text
ubinize -o ubi.img -m 2048 -p 128KiB ubinize.cfg
```

-p: ブロックサイズ。 -m: 最小 NAND 読み取り/書き込み単位、通常ページサイズ。 -o: 出力 ubi.img。 ubinize.cfg 設定:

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

mode=ubi は必須です。他の値は将来の使用のために予約されます。image=out/rootfs.ubifs は入力ファイルです。vol_id=0 は複数のボリュームの UBI イメージを区別します。vol_type=動的 は読み込み/書き込みを意味します。静的は読み取り専用です。vol_name=ubifs は、ボリュームの名前を区別します。 vol_flags=オートサイズは拡張を可能にします。 例:2KBのページ、64ページ/ブロック、128KBブロック、64MBパーティション:

```text
mkfs.ubifs -F -d /path-to-it/buildroot/output/rockchip_rv1126_rv1109_spi_nand/target -e 0x1f000 -c 0x200 -m 0x800 -v -o rootfs.ubifs
ubinize -o ubi.img -m 2048 -p 128KiB ubinize.cfg
```

2KBのページ、128ページ/ブロック、256KBブロック、64MBパーティション:

```text
mkfs.ubifs -F -d /path-to-it/buildroot/output/rockchip_rv1126_rv1109_spi_nand/target -e 0x3f000 -c 0x100 -m 0x800 -v -o rootfs.ubifs
ubinize -o ubi.img -m 2048 -p 256KiB ubinize.cfg
```

4KBのページ、64ページ/ブロック、256KBブロック、64MBパーティション:

```text
mkfs.ubifs -F -d /path-to-it/buildroot/output/rockchip_rv1126_rv1109_spi_nand/target -e 0x3e000 -c 0x100 -m 0x1000 -v -o rootfs.ubifs
ubinize -o ubi.img -m 0x1000 -p 256KiB ubinize.cfg
```

多量例:2KBのページ、64ページ/ブロック、128KBブロック。8MBのoemと8MBユーザデータを1つのマルチボリュームパーティションに組み合わせます。

```text
mkfs.ubifs -F -d oem -e 0x1f000 -c 0x40 -m 0x800 -v -o oem.ubifs
mkfs.ubifs -F -d userdata -e 0x1f000 -c 0x40 -m 0x800 -v -o userdata.ubifs
ubinize -o oem_userdata.img -p 0x20000 -m 2048 -s 2048 -v ubinize_oem_userdata.cfg
```

次のようにubinize_oem_userdata.cfgを設定します。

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

仕切りを取付けて下さい:

```text
ubiattach /dev/ubi_ctrl -m 4 -d 4 -b 5
mount -t ubifs /dev/ubi4_0 /oem
mount -t ubifs /dev/ubi4_1 /uesrdata
```

個々のボリュームは、直接フラッシュ読み取り/書き込みインタフェースを使用して独立して更新することはできません。 OTA要件と画像を共有するボリュームの更新頻度は、したがって類似すべきです。

##### 6.1.3.2 オンライン低レベルのパーティションのフォーマット {#6132-online-low-level-partition-formatting-in-the-kernel}

```text
umount userdata/
ubidetach -m 4
ubiformat -y /dev/mtd4
ubiattach /dev/ubi_ctrl -m 4 -d 4
ubimkvol /dev/ubi4 -N userdata -m                        # -N 指定卷名，-m 将分区设备 autorisize 可动态调整到最⼤
mount -t ubifs /dev/ubi4_0 /userdata
```

##### 6.1.3.3 コマンドでUBIFSをマウントする {#6133-mounting-ubifs-by-command}

UBI に MTD デバイスを取り付けます。

```text
ubiattach /dev/ubi_ctrl -m 4 -d 4
```

-m: MTD のパーティション番号。 -d: UBI 番号を生成し、MTD を優先的にマッチングします。 -b/-max-beb-per1024: 1024 あたりの最大の悪い消去ブロックが期待されます。 注意:

1. 省略した場合は、デフォルトは20です。

2. プレビルドされたイメージ: パーティションスペアフラッシュブロック &lt; 実際の --max-beb-per1024 &lt; は --max-beb-per1024 を設定しました。実際の値は小さくなる場合があります。

3. コマンドで空の UBI パーティションを作成すると、設定された値が実際の値として付与されます。

4. SDK のデフォルトは 10 に設定できます。古い SDK は設定できません。

5. スペースの使用を最適化するには 4 + パーティションブロックカウント * 1%; 例えば、128KBブロックと16MB oem(128ブロック)、検討5.

```text
mount -t ubifs /dev/ubi4_0 /oem
```

<!-- Chinese baseline PDF p.30 -->

##### 6.1.3.4 自動 UBIFS の土台 {#6134-automatic-ubifs-mounting}

```text
ubi.mtd=4 root=ubi0:rootfs rootfstype=ubifs
```

##### 6.1.3.5 UBIパーティションオーバーヘッド {#6135-ubi-partition-overhead}

UBIFSメタデータと予約された悪ブロックの交換のために、UBI 容量が分割よりも小さい 正確な計算:

```text
UBI overhead = (B + 4) * SP + 0 * (P - B - 4) /* 该空间⽤⼾⽆法获取 */
P - MTD 设备上物理除块的总数
SP - 物理擦除块⼤⼩,通常为 128KB 或 256KB
SL - 逻辑擦除块，即 mkfs 时 -e 参数值,通常为 block_size - 2 * page_size
B - 为坏块替换预留的 f1ash blocks,与 ubiattach- b参数相关
O - 与以字节为单位存储 EC 和 VID ⽂件头有关的开销, i.e. 0 = SP - SL
```

例1:128KBフラッシュブロック、2KBページ、128MBデバイス; ubiattach -bデフォルトは20になります。

```text
SP = block size = 128KB
SL = 128kb - 2 * 2KB = 124KB
B = --max-beb-per1024 * n_1024 = 20 * 1 = 20
O = 128KB -124KB = 4KB
UBI overhead = (20 + 4) * 128KB + 4KB * (P - 20 - 4) = 2976KB + 4KB * P
```

32MBのパーティションでは、P = 256: UBIオーバーヘッド= 2976KB + 4KB * 256 = 4000KB。 例 2:128KBブロック、2KBページ、256MBデバイス; ubiattach -bは20にデフォルト値します。

```text
SP = block size = 128KB
SL = 128kb - 2 * 2KB = 124KB
B = --max-beb-per1024 * n_1024 = 20 * 2 = 40
O = 128KB -124KB = 4KB
UBI overhead = (40 + 4) * 128KB + 4KB * (P - 40 - 4) = 5456KB + 4KB * P
```

32MBのパーティションでは、P = 256:ソースはUBIオーバーヘッド = 5456KB + 4KB * 256 = 6456KBを印刷します。 フラッシュスペースのオーバーヘッドを参照してください。 http://www.linux-mtd.infradead.org/doc/ubi.html#L_overhead.

#### UBIブロックによる6.1.4 SquashFSサポート {#614-squashfs-support-through-ubi-block}

カーネル構成:

```text
+CONFIG_MTD_UBI_BLOCK=y
```

<!-- Chinese baseline PDF p.31 -->

DTS の rootfs を指定します:

```text
dts 中 bootargs 参数指定了 cmdline 中相关 ubi 的参数。

- ubi.mtd=4              : 选择 MTD 设备（从0开始）
- ubi.block=0,rootfs     : "rootfs" 是 vol_name (参考 ubinize.cfg), block=0 指定了ubi block的序
号
- root=/dev/ubiblock0_0  : 指定 rootfs 分区名；由 ubi block 驱动根据 ubi.block 参数⽣成的块设备
- rootfstype=squashfs    : 指定⽂件系统类型
```

例:

```text
ubi.mtd=3 ubi.block=0,rootfs root=/dev/ubiblock0_0 rootfstype=squashfs
```

注:

1. U-Boot が GPT から MTD パーティションを導いたら、mtd0 または mtdblock0 から番号付けされた parameter.txt と 1 つ対 1 で対応します。

2. mtdは、キャラクターデバイスです。mtdblockはブロックデバイスです。SquashFS UBIボリュームを作成するには、通常SquashFSパッケージビルドルートをビルドします。別のパッケージでは、mksquashfsを使用します。例えば:

```text
sudo mksquashfs squashfs-root/ squashfs.img -noappend -always-use-fragments
```

パッケージ ユビナイズでUBIイメージとしてSquashFS。 ubinize.cfg を最初に作成します。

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

vol_type=static は読み取り専用を選択します。画像は SquashFS パスを指定します。その後、ubinize を実行します。

```text
ubinize -o rootfs.ubi -p 0x20000 -m 2048 -s 2048 -v ubinize.cfg
```

<!-- Chinese baseline PDF p.32 -->

-p: 物理消去ブロックサイズ。 -m: NAND の NOR とページ サイズのための最小 I/O ユニット、1 です。 -s: サブページ サイズ、1 NOR と NAND のサブページサイズのパラメーター。 NAND では、アップグレードに使用されます。 NAND には、オープンソース ソリューション、 UBI ブロックに SquashFS をマウントします。 mtdblock は悪いブロック検出を欠いて、悪いブロックをスキップできません。 UBI マニュアル の例: UBI ブロック: UBI ブロック: UBI ブロック: UBI ブロック の SquashFS をマウントします。

```text
ubiattach /dev/ubi_ctrl -m 4 -d 4   /* 先挂载 UBI 设备 */
ubiblock -c /dev/ubi4_0             /* UBI 设备上扩展 UBI block ⽀持 */
mount -t squashfs /dev/ubiblock4_0 /oem
```

#### 6.1.5 イメージのサイズの最適化 {#615-image-size-optimization}

使用可能な画像容量は3つの方法で最適化することができます。

1. --max-beb-per1024 を適切に選択します。空の UBI の作成とマウントの下の -b の説明の項目 5 を参照してください。

2. UBIFS のオーバーヘッドを複数の UBI ボリュームで共有し、マルチボリューム画像の作成を参照してください。

3. UBIブロック上のSquashFSを使用する; 対応するセクションを参照してください。 最小 UBIFS パーティション:

```text
Minimum block num = 4（固定预留） + B + 17  /* B - 为坏块替换预留的 f1ash blocks,与 ubiattach - b
参数相关，UBIFS_MIN_LEB_CNT 等于 17 */
```

ubiattach ログをチェックします。

```text
ubi4: available PEBs: 7, total reserved PEBs: 24, PEBs reserved for bad PEB handling: 20
/* B = 20 */
```

マウントは、利用可能なPEB +合計予約済みPEB &lt;最小ブロック数で失敗します。

```text
mount: mounting /dev/ubi4_0 on userdata failed: Invalid argument
```

#### 6.1.6 UBIFS OTA(ユビフス) {#616-ubifs-ota}

UBIFSパーティションをubiupdatevolで更新:

```text
ubiupdatevol /dev/ubi1_0 rootfs.ubifs
```

<!-- Chinese baseline PDF p.33 -->

rootfs.ubifs は、ubinize の最終プログラミングイメージではなく mkfs.ubifs によって作成されます。

#### 6.1.7 UBIFS FASTMAP(UBIFS FASTMAP)の特長 {#617-ubifs-fastmap}

FASTMAP は、CONFIG_MTD_UBI_FASTMAP=y で有効にできる実験オプションの UBI 機能として記述されています。 fm_autoconvert=1 (デフォルト 0) 時、UBI は、添付された画像に内部の高速マップボリュームを自動的に作成し、後ほど添付ファイルを自動的に添付します。プールは物理的なブロックのほとんど5%と、少なくとも2つのブロックを消費します。 より大きなパーティションは利益をもたらすかもしれません。 ソース測定は、128MB UBIFS/UBIFS ブロックの明確なブートタイムメリットが見つかりません。

```text
CONFIG_MTD_UBI_FASTMAP=y
```

カーネル起動後に fm_autoconvert を有効にします。

```text
echo 1 > /sys/module/ubi/parameters/fm_autoconvert
```

それから、例えばubiattachと装置を、付けて下さい:

```text
ubiattach /dev/ubi_ctrl -m 7 -d 7
```

ubiattach では、fastmap が無効にできます。古いツールはサポートしていません。

```text
ubiattach /dev/ubi_ctrl -m 7 -d 7 -f
```

一般的なSDKでは明らかなメリットが現れないので、この設定はデフォルトで無効になっています。必要に応じて有効にします。

#### U-Bootの6.1.8 UBIFSサポート {#618-ubifs-support-in-u-boot}

U-Boot UBIFSは、書き込みや削除だけでなく、読み取りをサポートしています。 SLC NANDパッチ:RK3308サポートを参照してください。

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

SPI NANDパッチ:RK3568サポートは下記をご覧ください。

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

メニュー設定でマクロを有効にします。

```text
#define CONFIG_CMD_UBI = y
```

rootfs のマウント例、doc/README.ubi の詳細は

```text
mtdpart
ubi part rootfs
ubifsmount ubi0:rootfs
ubifsls
```

U-Boot は、MTDPARTS_DEFAULT 以外の GPT 拡張で説明されている cmdline を mtdparts に渡します。 カーネルの mtdline に mtdparts を追加して、 カーネルの MTD パーティションを定義します。

<!-- Chinese baseline PDF p.35 -->

#### 6.1.9 UBIFS SDKの設定 {#619-ubifs-sdk-configuration}

RK3568 EVB1 の例:ビルドルート/configs/rockchip_rk3568_defconfig を編集することで、SDK をトリミングし、rootfs.ubi を生成します。

```text
#include "base/base.config"
#include "chips/rk3566_rk3568_aarch64.config"
#include "fs/ubifs.config"
```

出力rootfs.imgのsymlinkをrootfs.ubiに変更します。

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

2KBのページ/128KBブロックから4KBページ/256KBブロックにデフォルトのNANDパラメータを変更:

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

RK_UBI_PAGE_SIZE と RK_UBI_BLOCK_SIZE は、これらのビルドルートのパラメーターにマップします。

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

パラメータを変更した後、rootfsとrepackageファームウェアを再構築します。

<!-- Chinese baseline PDF p.36 -->

### 6.2 JFFS2ファイルシステムのサポート {#62-jffs2-filesystem-support}

#### 6.2.1 導入 {#621-introduction}

JFFS2は、ジャーナルリングフラッシュファイルシステムバージョン2を意味します。 従来のファイルシステム用の翻訳レイヤーなしで、MTDに直接ジャーナルファイルシステムを実装します。 マウントでは、MTDログをスキャンし、RAM内のファイルシステム構造を再構築します。

#### 6.2.2 ノート {#622-notes}

1. mkfs.jffs2 は JFFS2 画像を 4KB 消去サイズで作成できません。

1. 標準のmtd-utilsは4KBの消去を支えません。

2. RK Buildrootは、4KBの消去のためのmtd-utilsを変更します。 以下の変更を参照してください。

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

2. Kernel JFFS2は、NOR 4KBの消去とflash_erase -j低レベルのフォーマットをサポートし、使用可能な4KB JFFS2パーティションを作成します。

#### 6.2.3 構成 {#623-configuration}

カーネル構成:

```text
CONFIG_JFFS2_FS=y
CONFIG_MTD_SPI_NOR_USE_4K_SECTORS=n /* 内核版本 5.10 及更⾼版本可配 */
```

Linux 5.10 +では、RK SPI NORは標準MTD NORフレームワークを使用します。ほとんどのサポートされているチップはSECT_4K;CONFIG_MTD_SPI_NOR_USE_4K_SECTORSは64KB/4KB消去を選択します。 64KBはより速い(GD25Q256E典型的な0.12s/0.15s)が、アライメント廃棄物より多くのスペース。 4KBは遅い (GD25Q256E典 30ms、ブロック・アコーストの1分の1の下)が、スペース利用を改善します。

#### 6.2.4 イメージの作成 {#624-image-creation}

画像作成例:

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

--pad: パーティションサイズにマッチします。 -e: 消去サイズ、通常 64KB のみ; 変更 mtd-utils の 4KB のノートで説明しています。 -s: デフォルト 4KB.

<!-- Chinese baseline PDF p.38 -->

## 7 ハードウェアプログラマーによるプログラミング {#7-programming-with-a-hardware-programmer}

### 7.1 SPI NANDイメージプログラミング:GPT {#71-spi-nand-image-programming-gpt}

#### 7.1.1 SPI NANDプログラミングイメージを作成する {#711-create-a-spi-nand-programming-image}

入力: PC プログラミングツールの SDK 出力イメージ。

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

programmer_image_toolはSDK rkbin/の下にあります。 使用法:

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

例: 128KBブロックと2KBページでrv1126フラッシュ、256KB、4KB * 64。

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

4KBのページでは、-2 を programmer_image_tool に追加します。出力:プログラマーイメージ。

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

IDB の複数のコピーコマンド例; 2 つのコピーは通常接種:

```text
cat out/idblock.img > out/idblock_mutli_copies.img   // 1 copy
cat out/idblock.img >> out/idblock_mutli_copies.img  // 2 copies
```

<!-- Chinese baseline PDF p.40 -->

#### 7.1.2 プログラムとプログラマーのプログラムSPI NAND {#712-program-spi-nand-with-a-programmer}

プログラミングアドレス:128KBフラッシュブロックのPCツールとプログラマの設定の比較:

| プログラマーイメージのソース:SDKのデフォルト出力イメージ | PCプログラミングツールのセクターアドレス | プログラマーイメージ | プログラマブロックの開始アドレス | エンドアドレス | ファームウェアのサイズ | 注意事項 |
| --- | --- | --- | --- | --- | --- | --- |
| paramter.txt | 0 | gpt.img | 0x0 | 0x1 | 0x1 | 注意 1 |
| MiniLoaderAll.bin | 0 | idblock_mutli_copies.img | 0x1 | 0x7 | 0x6 | 注意 2 |
| uboot.img | 0x2000 | uboot.img | 0x20 | 0x47 | 0x20 | 注意 3 |
| boot.img | 0x4800 | boot.img | 0x48 | 普通 0xa0 | 0x50 |  |
| ... | ... | ... | ... |  |  |  |
| xxx.img | 0x3E000 | xxx.img | 0x3e0 | 普通 3x3fb | 0x18 | 注意 4 |

表のノート:

1. gpt.imgはブロック0でプログラムされます。 UボットはバックアップGPTを自動的に修理/作成します。

2. idblock_mutli_copies.imgはブロック1で始まり、ブロック7で終了します。画像サイズはパーティションサイズの下にある必要があります。

3. gpt.img/idblocks.img以外の特別なアドレス、parameter.txt のプログラムファームウェア。ソースは、512B/s としてセクタ単位を書き込みます。計算は 512バイトを使用します:プログラマブロックアドレス = セクター * 512B / block_size、またはセクター / 128KB と / 256KB の 0x200。gpt.img を除き、画像は 1 ブロックを小さくするよりも小さい交換ブロックを保ちます。

4. ブロックテーブルの最後の4つのフラッシュブロックを準備します。 ユーザーのパーティションはこの領域に到達してはいけません。 使用または後で使用を防ぐためのリバーブされたパーティション(ソースの誤り)を検討してください。 追加ノート:

1. RK SPI NAND FSPI(旧SFC)は、統合ECCがないので、デバイスECCが必要です。プログラマーイメージにはOOBが含まれていません。プログラマーはFFでOBを満たし、デバイスECCを有効にする必要があります。

2. 不空のフラッシュでは、プログラミング前にすべての良いブロックを消去します。

3. プログラミング検証を有効にします。

<!-- Chinese baseline PDF p.41 -->

### 7.2 SLC NAND イメージプログラミング: GPT {#72-slc-nand-image-programming-gpt}

#### 7.2.1 SLC NANDプログラミングイメージを作成する {#721-create-a-slc-nand-programming-image}

入力: PC プログラミングツールの SDK 出力イメージ。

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

画像作成例:rv1126、128KBブロック、2KBページ、OOBサイズ128。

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

リンク先のリンクを変更するために、RK3326/PX30/RK3568 用の -l を追加します。RV1126/RK3326/PX30/RK3308 と 4KB ページで。出力は OOB でサイズをブロックする整列; NAND 情報を参照してください。出力はプログラマによって使用されます。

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

IDB の複数のコピー コマンド参照; バックアップは、通常十分です:

```text
cat out/idblock.img > out/idblock_mutli_copies.img   // 1 copy
cat out/idblock.img >> out/idblock_mutli_copies.img  // 2 copies
```

#### 7.2.2 プログラム プログラマーとプログラム SLC NAND {#722-program-slc-nand-with-a-programmer}

プログラミングアドレス:128KBフラッシュブロックのPCツールとプログラマの設定の比較:

| プログラマーイメージのソース:SDKのデフォルト出力イメージ | PCプログラミングツールのセクターアドレス | プログラマーイメージ | プログラマブロックの開始アドレス | エンドアドレス | ファームウェアのサイズ | 注意事項 |
| --- | --- | --- | --- | --- | --- | --- |
| paramter.txt | 0 | gpt.img | 0x0 | 0x1 | 0x1 | 注意 1 |
| MiniLoaderAll.bin | 0 | idblock_mutli_copies.img | 0x1 | 0x7 | 0x6 | 注意 2 |
| uboot.img | 0x2000 | uboot.img | 0x20 | 0x47 | 0x20 | 注意 3 |
| boot.img | 0x4800 | boot.img | 0x48 | 普通 0xa0 | 0x50 |  |
| ... | ... | ... | ... |  |  |  |
| xxx.img | 0x3E000 | xxx.img | 0x3e0 | 普通 3x3fb | 0x18 | 注意 4 |

表のノート:

<!-- Chinese baseline PDF p.43 -->

1. ブロック0でgpt.imgをプログラムします。

2. idblock_mutli_copies.imgはブロック1、ブロック7で終了し、1つの交換ブロックを節約するために7つのブロックの下になければなりません。

3. gpt.img/idblocks.img以外の特別なアドレス、parameter.txt のプログラムファームウェア。ソースは、512B/s としてセクタ単位を書き込みます。計算は 512バイトを使用します:プログラマブロックアドレス = セクター * 512B / block_size、またはセクター / 128KB と / 256KB の 0x200。gpt.img を除き、画像は 1 ブロックを小さくするよりも小さい交換ブロックを保ちます。

4. ブロックテーブルの最後の4つのフラッシュブロックを準備します。 ユーザーのパーティションはこの領域に到達してはいけません。 使用または後で使用を防ぐためのリバーブされたパーティション(ソースの誤り)を検討してください。 追加ノート:

1. あらゆる画像は、OOBデータを含む。

2. 不空のフラッシュでは、プログラミング前にすべての良いブロックを消去します。

3. プログラミング検証を有効にします。

### 7.3 SPI NOR イメージプログラミング: GPT {#73-spi-nor-image-programming-gpt}

#### 7.3.1 SPI NORプログラミングイメージを作成する {#731-create-a-spi-nor-programming-image}

入力: PC プログラミングツールの SDK 出力イメージ。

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

画像作成例:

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

出力:プログラマーのためのイメージ。

```text
tree
.
└── out_image.img
```

#### プログラマーとプログラムSPI NOR {#732-program-spi-nor-with-a-programmer}

SPI NORアドレス 0 で出力される programmer_image_tool をプログラムします。

### 7.4 SPI NAND イメージプログラミング: ENV {#74-spi-nand-image-programming-env}

#### 7.4.1 SPI NANDプログラミングイメージを作成する {#741-create-a-spi-nand-programming-image}

入力:SDK出力イメージ。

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

SDK のイメージは PC のアップグレードツールとプログラマーの両方に対応しています。 idblock.imgは、2KB-page SPI NANDをサポートしており、4KB-pageデバイス用に再作成できます。 出力はidblock.imgを残します:

```text
./rkbin/tools/programmer_image_tool  -i download.bin -b 256 -p 4 -2 -t spinand -o ./
```

#### 7.4.2 プログラムSPI NANDとプログラマー {#742-program-spi-nand-with-a-programmer}

プログラミングアドレス:128KBフラッシュブロックのPCツールとプログラマの設定の比較:

| プログラマーイメージのソース:SDKのデフォルト出力イメージ | PCプログラミングツールのセクターアドレス | プログラマーイメージ | プログラマブロックの開始アドレス | エンドアドレス | ファームウェアのサイズ | 注意事項 |
| --- | --- | --- | --- | --- | --- | --- |
| env.img | 0 | env.img | 0x0 | 0x1 | 0x1 | 注意 1 |
| idblock.img | 0x40000 | idblock_mutli_copies.img | 0x1 | 0x3 | 0x3 | 注意 2 |
| uboot.img | 0x80000 | uboot.img | 0x4 | 0x7 | 0x4 | 注意 3 |
| boot.img | 日报社(7月27日) | boot.img | 0x8 | 0x47 | 0x40 |  |
| ... | ... | ... | ... |  |  |  |
| xxx.img | 0x58C0000 | xxx.img | 0x2c6 | 普通 3x3fc | 0x136 | 注意 4 |

表のノート:

1. ブロック0でenv.imgをプログラムします。

2. idblock_mutli_copies.imgはブロック1で始まり、ブロック3で終了します。 パーティションサイズを1つのスペアブロックで下回ります。

3. gpt.img/idblocks.img以外の特別なアドレス(ソースワーキング)では、env.imgアドレスをバイト単位で使用してください。 ブロックアドレス=アドレス/block_size:/128KBのための0x20000、256KBのための0x40000。 env.imgを除いて、各パーティションに1〜2ブロックのスペアを残します。

4. ブロックテーブルの最後の4つのフラッシュブロックを準備します。 ユーザーのパーティションはこの領域に到達してはいけません。 使用または後で使用を防ぐためのリバーブされたパーティション(ソースの誤り)を検討してください。 追加ノート:

<!-- Chinese baseline PDF p.46 -->

1. RK SPI NAND FSPI(旧SFC)は、統合ECCがないので、デバイスECCが必要です。プログラマーイメージにはOOBが含まれていません。プログラマーはFFでOBを満たし、デバイスECCを有効にする必要があります。

2. 不空のフラッシュでは、プログラミング前にすべての良いブロックを消去します。

3. プログラミング検証を有効にします。

### 7.5 SPI NOR画像プログラミング: ENV {#75-spi-nor-image-programming-env}

#### 7.5.1 SPI NORプログラミングイメージを作成する {#751-create-a-spi-nor-programming-image}

入力: PC プログラミングツールの SDK 出力イメージ。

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

画像作成例:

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

出力:プログラマーのためのイメージ。

<!-- Chinese baseline PDF p.47 -->

```text
tree
.
└── out_image.img
```

#### 7.5.2 プログラム プログラマーとプログラムSPI NOR {#752-program-spi-nor-with-a-programmer}

SPI NORアドレス 0 で出力される programmer_image_tool をプログラムします。

## 8 試験項目 {#8-test-items}

### 8.1 NANDフラッシュ製品テスト {#81-nand-flash-product-tests}

SLC並列NANDとSPI NAND製品に適用されます。

#### 8.1.1 flash_stress_test 読み込み/書き込みストレステスト {#811-flash_stress_test-readwrite-stress-testing}

目的: SPI NAND は、ストレスの安定性を読み取り/書き込みます。テストは通常 SDK ビルドルートに統合されます。 rockchip_test を有効にします。ユーザーデータで予約されている 30MB に関する 10 台のデバイスを用意します。手順:

1. SDK Buildroot ./rockchip_test/rockchip_test.sh で「3 flash_stress_test」を選択します。電源を中断することなく保ちます。

記録テストログ。

3. ホストの ctrl + c を押して停止します。

デバイスが24時間後に正常に動作しているかどうかを渡す。そうしないと失敗します。 ubiとエラーのログを検索して、明らかな障害を見つけます。

#### 8.1.2 power_lost_testの予期しない電力損失 {#812-power_lost_test-unexpected-power-loss}

NAND製品、特に電池レス機器は、予期しない電力損失を繰り返す可能性があります。 ターゲットを絞られた堅牢性テストが推奨されます。 通常SDKビルドルートにテストします。 rockchip_testを追加します。 ユーザーデータで約30MBを持つ10デバイスを用意してください。 手順:

1. ./rockchip_test/rockchip_test.shの「18のNand力によって失われるテスト」を選んで下さい。力の循環の後で、連続的なテストは始まります;シリアル・ログを記録して下さい。

<!-- Chinese baseline PDF p.48 -->

2. 14秒の電源出力で3秒間削除します。24時間17秒のサイクルで、5000の電力損失が約500回です。各再起動が完了すると、起動が完了し、スクリプトが17秒以内に開始されます。

記録テストログ。

4. ホストから停止: &gt; /data/cfg/rockchip_test / reboot_cntをオフ

デバイスが24時間後に正常に動作しているかどうかを渡す。そうしないと失敗します。 ubiとエラーのログを検索して、明らかな障害を見つけます。

## 9 よくある質問 {#9-frequently-asked-questions}

### 9.1 NANDフラッシュ情報 {#91-nand-flash-information}

UBIFSおよびIDB(プレローダー)画像は、NANDパラメータをマニュアルから取得します。ページサイズは通常、2KB / 4KB; OOB通常64B / 128B / 256B; ページ/ブロックは通常64 / 128。ブロックサイズ= page_size * page_per_block、通常128KB / 256KB; OOBとブロックサイズ= OOB = XQ = XQ (page_size + oob_size) * page_per_block。 プログラマーと UBIFS イメージは、一般的に2KB ページ/128KB ブロックにデフォルトで設定されています。マニュアルをチェックした後、他のデバイスに調整します。

![英語のソース図、ページ52](/docs/rockchip-flash-open-source/assets/en-p052-figure-01.webp)

*英語のソース図、ページ52*

<!-- Chinese baseline PDF p.49 -->

### 9.2 IDBレイアウト {#92-idb-layout}

IDBは、マスクROMの後に最初のファームウェアとしてddr.binとspl.binをパッケージします。 PCツールは、バックアップコピーでフラッシュブロック1〜7を満たしています。 プログラマの配置については、プログラマの章でプログラミングアドレスを参照してください。

### 9.3 カーネルでSPIフラッシュスループットを測定 {#93-measure-spi-flash-throughput-in-the-kernel}

干渉を避けるためにマウントされたファイルシステムなしでアイドルMTDパーティションを選択します。 mtd_debugで速度を測定します。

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

SPI NAND の正式な例 W25N01KVxxIR、AC 電気特徴: 128KB のブロック、2KB ページ; 典型的な tBE 2ms、tPP 250us、ECC 対応 tRD 45us。 100MHz シングルライン I/O、tIO 160us のプログラミング page_size/(tPP+tIO)は、5MB/s の、カーネルのデフォルトは単一行のプログラミングに。 100MHzクォードI/OのtIO 40usの読書page_size/(tRD+tIO)は23MB/sについてあります。

<!-- Chinese baseline PDF p.50 -->

消去は、I/O遅延を無視します:block_size/tBE ≈64MB/s. SPI NOR XT25F128B の例: 64KB ブロック、256B ページ、典型的な tBE 200ms と tPP 300us、I/O 時間 tIO の近くで時間を読みます。 100MHz シングルラインとソース tIO 160us で、page_size/(tPP+tIO) ≈557KB/s をプログラミングします。 100MHz で読み込むことは 50MB/s についてです。 消去 block_size/tBE ≈320KB/s。

### 9.4 NAND製品寿命 {#94-nand-product-lifetime}

NAND消去/プログラムの耐久性は、P/Eサイクルで指定されます。一般的に100K。マージンを許可します。ベンダーの制約は、同じブロックに繰り返し書き込み、時にはデータバランスがとれ、チャージ残高を保持します。実際の持久力とベンダーの差については、たとえば50%、または50Kサイクルを使用します。 100Mパーティションは、50K * 100M原材料データを許可します。 ファイル形式: UBIFSのオーバーヘッドは、約20%(128KBブロックの25KBについて)、50K * 100M * 80% = 4T使用可能なデータを与えます。 50%圧縮で、これは約8Tユーザーデータになります。 この見積もりは、主な要因だけ; 実際のファイルシステム、圧縮およびデバイス耐久性の結果を変更します。 ブート中に、UBIFSはパーティションP / E情報を印刷します:

```text
ubi0: max/mean erase counter: 164/10, WL threshold: 4096, image sequence number: 207598880
```

説明:

<!-- Chinese baseline PDF p.51 -->

maxはパーティションの最大のブロック消去カウントです。 ストレステストの後に比較して命を推定します: 低下した50K P / E予算を持つ24時間で100の増加は500日示唆しています。 ファイルシステムなしでのテストのために、次のパッチはuserdataを監視します。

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

パッチ付きファームウェア、ストレステストをインストールし、消去/プログラム/読み込み(e/p/r)バイト数を次のようになります。

```text
cat /sys/module/mtd/parameters/e_count
cat /sys/module/mtd/parameters/p_count
cat /sys/module/mtd/parameters/r_count
```

毎時MBを計算します。 100K P / Eの50MBパーティションは5Tをサポートし、推定寿命は合計データ/時間ごとに書かれたデータです。 P / E耐久性は、主要なフラッシュライフメトリックです。 他のメトリックは、ソースモデルに比較的影響が少ないです。

### 9.5 期待されていないNANDの損失 {#95-unexpected-nand-power-loss}

予想外の電力損失のomitsの正常なシステム減衰は不安定な電圧でNANDの作動を残すことができます。 消去とプログラムの操作は最も影響を受けます:消去のためのミリ秒、プログラミングのための何百ものマイクロ秒。 3V3 装置は通常少なくとも 2.7V を要求します; マニュアルを相談して下さい。 典型的な失敗には、不完全なデータが書かれているもの、および:

<!-- Chinese baseline PDF p.53 -->

不安定な電圧で処理されるコマンドは、ランダムな欠陥を引き起こす可能性があります。 ファイルシステム回復は、不完全な書き込みに対して構造を保護しますが、データは失われる可能性があります。 PMICは、レールを監視し、閾値の下にあるCPUのリセットを主張し、NAND消去/書き込みコマンドを停止します。 排出回路は、最後の操作を完了するために、約1msの動作電圧を維持します。 リセットICは同様に動作します。 RK NPORは、しきい値の下の中断を上げ、電圧状態のクエリを可能にします。 バッテリーをバックアップまたは一定の電力を優先します。 それ以外の場合は、VCC IOをPMIC / Reset IC / RK NPORと監視し、低電圧書き込み前にCPUをリセットし、RK図面を使用してVCC3V3コンデンサを最適化して、tPROGの最終動作を維持し、できればtBERSは、可能な場合。 フラッシュアクセス中に発生を減らす。 デュアルファームウェアのコピーと読み取り専用ストレージでキーデータを保護します。書き込み可能なパーティションは、リカバリまたはOTAを持っている必要があります。実際の製品/ワークロード条件では、power_lost_testを実行し、VCC3V3 / RESETnパワーダウン時間をキャプチャします。

![英語のソース図、ページ 57](/docs/rockchip-flash-open-source/assets/en-p057-figure-01.webp)

*英語のソース図、ページ 57*

<!-- Chinese baseline PDF p.54 -->

oscilloscopeで、Y1とVCC3V3が2V7に落ちるように再調整された制動機をY2に印を付けて下さい(装置最低の電圧を使用して下さい)。ΔY1Y2を繰り返し測定し、最低を取って下さい;信号のオーバーレイは助けるかもしれません。あるRKNPOR SoCsは内部にRESETnを隠します;最終的なFSPI CSNの低下の端を、代わりに使用して下さい、例えばRV1106。

### 9.6 カーネルフラッシュ信号テストスクリプト {#96-kernel-flash-signal-test-script}

MTD_TESTSフレームワークはドライバ/mtd/testsにあります。 SPI NANDの書き込み署名テストでは、ステータスポーリングをスキップし、過度のステータス読み取りを回避する遅延を追加します。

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

CONFIG_MTD_TESTS=m の出力モジュールを有効にします。出力モジュール: mtd_readtest.ko、mtd_torturetest.ko。応力テスト モジュールを転送します。

```text
adb push mtd_readtest.ko mtd_torturetest.ko /data
```

コマンドの読み込み/書き込み:

<!-- Chinese baseline PDF p.55 -->

```text
insmod /data/mtd_readtest.ko dev=0 cycles_count=10                  # 读测试，可以通过修改 cycles_count 来调整测试时⻓
rmmod mtd_readtest                                                  # 读测试清除，如需重新测试，重新 insmod

insmod /data/mtd_torturetest.ko dev=0 check=0 cycles_count=10 random_pattern=1      # 写测试，可以通过修改 cycles_count 来调整测试时⻓
rmmod mtd_torturetest                                               # 写测试清除，如需重新测试，重新 insmod
```

読み物は、有効なデータを持つ大きなパーティションを選択するため、データラインはハイ/ロートランジションを表示します。 書き込みには、システムを破壊することを避けるためにアイドルパーティションを選択します。

### 9.7 Flashをサポートされている部分に交換した後、更新または起動障害 {#97-update-or-boot-failure-after-replacing-flash-with-a-supported-part}

新規のフラッシュコンポーネントは、通常更新されたストレージドライバが必要です。 RKビジネス連絡先からRedmineアクセスをリクエストし、ストレージパッチを同期させます。

### 9.8 断続的なブート障害やファイルシステム読み取りチェックサムエラー {#98-intermittent-boot-failures-or-filesystem-read-checksum-errors}

信号の変更を試してみてください。ストレステストが成功したら、フラッシュ信号の品質を測定し最適化します。カーネル基本構成で説明したように低頻度。単一行転送を試してください:MTDの場合、DTS spiflash spi-rx-bus-widthを1行の書き込み/読み込みに設定します。 rkflash SPI NANDパッチは次のとおりです。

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

rkflash SPI NORシングルラインパッチ:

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

### 9.9 ルーでUBIFSをマウントしても、本当に読みやすくなるわけではありません {#99-mounting-ubifs-with-ro-does-not-make-it-truly-read-only}

たとえ ro マウントでも、UBIFS の背景ストレージアルゴリズムは NAND を消去/書き込みできます。 本当に読みやすいファイルシステムでは、UBI Block で SquashFS を使用します。

### 9.10 SPI NOR ROM の速いブート {#910-spi-nor-rom-fast-boot}

RK SPI NOR ROM の高速ブート: PC-tool usbplug は、自動的に loader idblock を有効化するために bootconfig を追加します。プログラマーのデフォルト: ビルド済みのイメージが bootconfig を欠いているので、ROM の高速ブートなし。最初のカーネルブート idb_bootconfig では 1 つの idblock 消去/書き込みで追加します。 代替処理:BOOT0_PARAMを関連するrkbin/RKBOOTパッケージINIに追加して、ブートコンフィグをidblock.imgに注入します。 たとえば、PCプログラミングシリアルログからパラメータを取得:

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

INIファイルへの対応する情報を追加します。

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

### 9.11 その他トラブルシューティング {#911-other-troubleshooting}

他の問題については、Rockchip_Developer_FAQ_Storage_CN.pdf(Redmineのスペル:Rokchip_Developer_FAQ_Storage_CN.pdf)をお読みください。フラッシュの基礎は、Rockchip_Application_Notes_Storage_CN.pdf(Redmine: Rockchip_Application_Notes_Storage_CN)のフラッシュ導入とデバイス検証を参照してください。デュアルストレージドライバでは、Rockchip_Developer_Guide_Dual_Storage_CN.pdf、Redmineパスも参照します。

## 10 付録の参照 {#10-appendix-references}

[1] UBIのよくある質問:http://www.linux-mtd.infradead.org/faq/ubi.html
[2] UBIFS よくある質問: http://www.linux-mtd.infradead.org/faq/ubifs.html#L_lebsz_mismatch
[3] MTDのFAQ:http://www.linux-mtd.infradead.org/faq/general.html

### 英語でのソースの追加と正確な違い {#english-source-additions-and-exact-differences}

英国§6.1.4 では、`-p, --peb-size` をubinize が必須で、バイト、KIB、または MiB の物理消去ブロックサイズを受け入れるという追加で述べています。 `-s, --sub-page-size` は、NAND サブページなどの UBI ヘッダに使用される最小 I/O ユニットのサイズをデフォルトで指定します。

英語の§5.3.2の読み戻しの例は`nanddump -o -n --bb=skipbad /dev/mtd3 -f /userdata/boot_read.img -l 0xXXXX`です。中国例は`/dev/mtd4`を読みます。英語の§5.3.4は`nanddump --bb=skipbad /dev/mtd3 -f /userdata/boot_read.img -l 0xXXXX`を使用します。中国語の行は`-f`をomits。主な例は中国のソースを保持します。ターゲットパーティションを確認し、使用前にツール引数をインストールします。これらは実行可能指示を検証されていません。

英語のENVプログラマーテーブルは、`0x6`、対中国`0x3`としてidblockのサイズ(ブロック)を与えます; xxx.img PCアドレスは英語`0x3E000`、対中国`0x58C0000`です。 両方はプログラマーの開始(ブロック)を与えられます `0x2c6`。 表は中国の値を保持します; レイアウトは検証されるように表されません。

{% endraw %}
