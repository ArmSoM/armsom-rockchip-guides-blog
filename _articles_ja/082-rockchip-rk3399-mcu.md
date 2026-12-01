---
title: RockchipRK3399 MCU:Perilp M0、Mailbox、ファームウェアビルドとデバッグ
description: 完全な MCU ブート アドレス、SGRF マッピング、クロック/リセット、SWD、SCPI、およびソース コード (CN/EN 分岐の違いあり)。
translation_key: 082-rockchip-rk3399-mcu
slug: 082-rockchip-rk3399-mcu
lang: ja
date: '2026-10-20'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK3399
- MCU
- コーテックス-M0
keywords: ArmSoM RockchipRK3399 MCUの皮質M0の郵便箱
excerpt: 完全な MCU ブート アドレス、SGRF マッピング、クロック/リセット、SWD、SCPI、およびソース コード (CN/EN 分岐の違いあり)。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipRK3399 MCU:Perilp M0、Mailbox、ファームウェアビルドとデバッグ

## ArmSoM の適用性とソースの違い {#armsom-applicability-and-source-differences}

プラットフォームリファレンスは、中国と英語のRK3399 MCU V1.3.0に基づいてArmSoMを適応させます。 ソースは、RK3399、Linux 4.4および古いミニローダー/ATF / UブートSDKブートチェーンをカバーしています。 RK3588 / RK3576またはすべてのArmSoMボード。 正確なボード、SDK / BSP、カーネルテストドライバ、安全なDDR予約、ファームウェア、SWD配線は、ハードウェアは、標準では行われていません。 ハードウェアは、ArmSoMボードは、登録されません。

ユーザーの承認により、4 つの言語すべてで中国語のソース ブランチ rk3399-box-m0 が使用されます。英語の原文ではrk3399-pmu-m0となっています。どちらも開示されています。どちらの PDF も V1.3.0 ですが、ID/ページ数が異なります (CN RK-KF-YF-124/11 ページ、EN RK-KF-YF-123/10 ページ)。英語の Jlink 追加は帰属とともに保持されます。どちらの PDF にも技術的な数値はありません。どれも発明されていません。

[編集メモ](/docs/rockchip-rk3399-mcu/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip MCU](https://github.com/rockchip-linux/mcu)

| ソースSoC | ソースカーネル |
| --- | --- |
| RK3399 | 4.4 |

<!-- Source EN PDF p.3, unit 0 -->

## 1. . RockchipMCUの概要 {#1-rockchip-mcu-overview}

<!-- Source EN PDF p.3, unit 1 -->

ARM® Cortex®-M プロセッサ ファミリは、シンプル、使いやすく、高効率、超低電力動作などの利点を開発者に提供します。

<!-- Source EN PDF p.3, unit 2 -->

同時に、Cortex-M プロセッサは開発者により多くの機能を低コストで提供するため、コードの再利用と開発効率において大きな利点があります。この利点のため、組み込み機器の分野で広く使用されています。 Cortex-M0の簡単な紹介は以下の通りです。

<!-- Source EN PDF p.3, unit 3 -->

Cortex-M0 プロセッサは、高度に統合された低電力 32 ビット プロセッサ コアに基づく ARMv6-M アーキテクチャを使用します。フォン ノイマン アーキテクチャを使用し、Thumb-2 テクノロジを含む 16 ビット Thumb 命令セットに基づいています。

<!-- Source EN PDF p.3, unit 4 -->

ARM® Cortex®-M の上記の利点に基づいて、現在 Rockchip SoC に統合されている MCU を以下に説明します。

<!-- Source EN PDF p.3, unit 5 -->

RK3399は、Cortex-M0s を2つ統合し、ATF が「PMU M0」と他の「Perilp M0」をお客様自身で開発しています。

<!-- Source EN PDF p.3, unit 6 -->

## 2. . 第一次開発 {#2-primary-development}

<!-- Source EN PDF p.3, unit 7 -->

### 2.1 設定の準備 {#21-configuration-preparing}

<!-- Source EN PDF p.3, unit 8 -->

この章では、主にRK3399 Perilp M0に基づくRockchip MCU開発の基本的な方法を紹介します。

<!-- Source EN PDF p.3, unit 9 -->

#### 2.1.1 ブートアドレス {#211-boot-address}

<!-- Source EN PDF p.3, unit 10 -->

遺伝的ブート方法「ミニローダー + ATF + u-boot」を例として取り上げます。

<!-- Source EN PDF p.3, unit 11 -->

この方法では通常、MCU bin と ATF bin を「trust.img」としてパックする必要があります。したがって、U-Boot に追加するには次のパッケージ構成が必要です。

<!-- Source EN PDF p.3, unit 12 -->

```text
tools/rk_tools/RKTRUST/RK3399TRUST.ini
...
[BL30_OPTION]
SEC=1
PATH=tools/rk_tools/bin/rk33/rk3399bl30_v1.00.bin
ADDR=0x00080000
...
```

<!-- Source EN PDF p.4, unit 13 -->

上図の通り、「PATH」はMCUのbinファイルの格納パス、「ADDR」はMCUのロードが開始されるDDRアドレス（MCUの開始アドレスの意味もあります）です。もちろん、このアドレスには DDR で予約された安全なアドレスが必要です。このアドレスはミニローダーに渡され、ミニローダーは MCU ビンを ROM から DDR のこのアドレスにロードします。

<!-- Source EN PDF p.4, unit 14 -->

もちろん、U-Boot または他のローダーを第 1 レベルのブート ローダーとして使用する場合は、上記の方法で参照した M0 ファームウェアをパックしてロードすることもできます。

<!-- Source EN PDF p.4, unit 15 -->

MCU bin のコンパイルについては、3.2.2 章のコンパイルを参照してください。

<!-- Source EN PDF p.4, unit 16 -->

#### 2.1.2 アドレスマッピング {#212-address-mapping}

<!-- Source EN PDF p.4, unit 17 -->

Cortex-M0/Cortex-M3 は、異なるシステム間でソフトウェアの簡単な移植を容易にする固定メモリマップを持っています。アドレス空間は、Cortex-M0 デバイスのメモリモデルの第 2.2 章の章のメモリモデルと、Rockchip RK3399 TRM の章 7.4.2 を参照することができます。一般的に、MCU の 0x00000000-0x1FFFFF アドレスマッピングの設定のみが必要です。

<!-- Source EN PDF p.4, unit 18 -->

RK3399 M0のアドレスマッピングはSGRFで設定する必要があるため、SGRF(通常ミニローダーまたはATF)にアクセスできるモジュールで設定してください。 2.1.1 Boot Address Load アドレスを例にとります。 特定のメモリマッピング構成は次のとおりです。

<!-- Source EN PDF p.4, unit 19 -->

ブートアドレスの設定

<!-- Source EN PDF p.4, unit 20 -->

```text
sgrf_perilp_m0_con7 = 0xf << (4 + 16) | (0x080000 >> 28) & 0x0f
sgrf_perilp_m0_con15 = 0xffff << 16 | (0x80000 >> 12) & 0xffff
```

<!-- Source EN PDF p.4, unit 21 -->

ペリフェラルアドレスの設定

<!-- Source EN PDF p.4, unit 22 -->

Rockchip MCU は、デフォルトでペリフェラルのマップ アドレス (0x40000000-0x5FFFFFFF) を設定しています。これは次のようになります。

<!-- Source EN PDF p.4, unit 23 -->

`ADDR_MCU = ADDR_CA72 – 0xB8000000`

<!-- Source EN PDF p.4, unit 24 -->

周辺機器は、RockchipRK3399 TRM第2章システム概要にリストされているものを指します。

<!-- Source EN PDF p.4, unit 25 -->

#### 2.1.3 クロック構成 {#213-clock-configuration}

<!-- Source EN PDF p.4, unit 26 -->

RockchipMCUクロックソースは、CPLLまたはGPLLから選択できます。 RK3399 TRM第3CRUを参照してください。 その章では、CLK構成レジスタが「CRU_CLKSEL_CON24(0x0160)」であることがわかります。

<!-- Source EN PDF p.4, unit 27 -->

- `bit[15]`: ソース選択、`1’b0: CPLL`; `1’b1: GPLL`。
- `bit[12:8]`: MCU 動作クロックの分周器。

<!-- Source EN PDF p.4, unit 28 -->

U-Boot リファレンス コード

<!-- Source EN PDF p.5, unit 29 -->

```text
arch/arm/cpu/armv8/rk33xx/clock-rk3399.c
#ifdef CONFIG_PERILP_MCU
    /* peril m0 clk = 300MHz, select gpll as the source clock */
    clk_parent_hz = RKCLK_GPLL_FREQ_HZ;
    clk_child_hz = 300000000; /* HZ */
    div = rkclk_calc_clkdiv(clk_parent_hz, clk_child_hz, 1);

    div = div ? (div - 1) : 0;
    cru_writel((1 << 31) | (0x1F << 24) | (1 << 15) | (div << 8),
    CRU_CLKSELS_CON(24));
#endif
```

<!-- Source EN PDF p.5, unit 30 -->

#### 2.1.4 リセット解除 {#214-reset-cancellation}

<!-- Source EN PDF p.5, unit 31 -->

MCUの実装の最終ステップは、リセット解除を実行することです。 章3 CRURockchipRK3399 TRMのレジスタ情報を読みます。 RK3399 Perilp M0のリセットキャンセルレジスタは次のとおりです。

<!-- Source EN PDF p.5, unit 32 -->

`PMUCRU_SOFTRST_CON0(0x0110)`

`PMUCRU_SOFTRST_CON0[5:0] = 4b’0000.`

<!-- Source EN PDF p.5, unit 33 -->

参照コード

<!-- Source EN PDF p.5, unit 34 -->

```text
arch/arm/cpu/armv8/rk33xx/clock-rk3399.c
#ifdef CONFIG_PERILP_MCU
    /* perilp m0 dereset */
    cru_writel(0x00160000, CRU_SOFTRSTS_CON(11));
#endif
```

<!-- Source EN PDF p.5, unit 35 -->

ヒント: クロックとリセットの構成は、MCU が実行されると予想される場所に配置できます。 Rockchip SDK は現在 U-Boot に配置されています。

<!-- Source EN PDF p.5, unit 36 -->

### 2.2 その他の構成 {#22-other-configuration}

<!-- Source EN PDF p.5, unit 37 -->

#### 2.2.1 JTAG 構成を有効にする {#221-enable-jtag-configuration}

<!-- Source EN PDF p.5, unit 38 -->

MCU 開発では、多くの場合、問題を追跡、デバッグ、解決するために JTAG を使用する必要があります。 Rockchip MCU JTAG インターフェイスは SWD (2 線式) モードを実装しており、接続するには JTAG iomux の設定が必要です。

<!-- Source EN PDF p.5, unit 39 -->

RK3399 Perilp M0のiomux構成の詳細は、次の2つのレジスタを含む7.3 RK3399 TRMの章で見つけることができます。

<!-- Source EN PDF p.5, unit 40 -->

```text
GRF_GPIO4B_IOMUX[9:8] = 2’b10
GRF_GPIO4B_IOMUX[9:8] = 2’b10
```

<!-- Source EN PDF p.6, unit 41 -->

### 2.3 SoCと通信するMCU {#23-mcu-communicated-with-soc}

<!-- Source EN PDF p.6, unit 42 -->

#### 2.3.1 メールボックス {#231-mailbox}

<!-- Source EN PDF p.6, unit 43 -->

Rockchip SoC の統合メールボックスには、割込みでトリガーされた 4 つのチャネルがあります。 そして、データは共有メモリを通過します。 Rockchip MCU は、メールボックス周辺機器を介して SoC と通信することができます。 RK3399 メールボックスプログラミングは、第 21 章 Mailbox Rockchip RK3399 TRM にあります。 RK3368 メールボックスは、Rockchip RK3368 TRM の第 11 のメールボックスの章を参照しています。

<!-- Source EN PDF p.6, unit 44 -->

現在、Mailbox ドライバーフレームワークの上位層が ARM SCPI プロトコルを使用しているため、カーネルで「CONFIG_RK3368_MBOX」と「CONFIG_RK3368_SCPI_PROTOCOL」を有効にする必要があります。同時に、MCU コードにはメール ドライバーと SCPI プロトコル サポートが必要です。

<!-- Source EN PDF p.6, unit 45 -->

カーネル DTS は以下のコードを参照して設定できます。

<!-- Source EN PDF p.6, unit 46 -->

```text
mailbox: mailbox@ff6b0000 {
    compatible = "rockchip,rk3368-mbox-legacy";
    reg = <0x0 0xff6b0000 0x0 0x1000>,
           <0x0 0xff8cf000 0x0 0x1000>; /* the end 4k of sram */
    interrupts = <GIC_SPI 146 IRQ_TYPE_LEVEL_HIGH>,
                   <GIC_SPI 147 IRQ_TYPE_LEVEL_HIGH>,
                   <GIC_SPI 148 IRQ_TYPE_LEVEL_HIGH>,
                   <GIC_SPI 149 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&cru PCLK_MAILBOX>;
    clock-names = "pclk_mailbox";
    #mbox-cells = <1>;
    status = "disabled";
};

mailbox_scpi: mailbox-scpi {
    compatible = "rockchip,rk3368-scpi-legacy";
    mboxes = <&mailbox 0>, <&mailbox 1>, <&mailbox 2>;
    chan-nums = <3>;
    status = "disabled";
};
```

<!-- Source EN PDF p.6, unit 47 -->

#### 2.3.2 メモリの共有 {#232-share-memory}

<!-- Source EN PDF p.6, unit 48 -->

Rockchip MCU は、メモリの共有を介して SoC と通信することもできます。たとえば、INTMEM (SRAM) 内のスペースを分割し、マスター SoC と共有メモリ通信を実装する MCU の両方にアクセスできるように構成します。

<!-- Source EN PDF p.6, unit 49 -->

Rockchip MCU は、UART またはその他の方法を介してマスター SoC と通信することもできます。

<!-- Source EN PDF p.7, unit 50 -->

## 3. . デモコード {#3-demo-code}

<!-- Source EN PDF p.7, unit 51 -->

### 3.1 コードをフェッチする {#31-fetch-the-code}

<!-- Source EN PDF p.7, unit 52 -->

Git リポジトリ パス:

<!-- Source EN PDF p.7, unit 53 -->

https://github.com/rockchip-linux/mcu

<!-- Source EN PDF p.7, unit 54 -->

ユーザーの承認に従って、中国語ソースのブランチ `rk3399-box-m0` を使用します。英語の PDF には元々 `rk3399-pmu-m0` と記載されています。この違いは明示的に保持されます。

<!-- Source EN PDF p.7, unit 55 -->

### 3.2 コードの侵入 {#32-code-intruduction}

<!-- Source EN PDF p.7, unit 56 -->

#### 3.2.1 ディレクトリ {#321-directory}

<!-- Source EN PDF p.7, unit 57 -->

```text
rk-mcu>ls -R
.:
build include Makefile src

./build:
arm-gcc-link.ld RK3399M0

./build/RK3399M0:
bin obj

./build/RK3399M0/bin:
RK3399M0.bin RK3399M0.dump RK3399M0.elf RK3399M0.map

./build/RK3399M0/obj:
main.o startup.o

./include:
mcu.h rk3399.h

./src:
main.c startup.c
```

<!-- Source EN PDF p.7, unit 58 -->

build：コンパイルした「obj」ファイルと「bin」ファイルを保存するために使用します。

<!-- Source EN PDF p.7, unit 59 -->

include：ヘッダファイル。

<!-- Source EN PDF p.7, unit 60 -->

src：ソースファイル。

<!-- Source EN PDF p.7, unit 61 -->

「startup.c」はM0エントリプログラムで、主にM0割り込みベクタテーブルと割り込み実行関数を含みます。 「main.c」はM0プログラムの主要な機能です。

<!-- Source EN PDF p.8, unit 62 -->

#### 3.2.2 コンパイル {#322-compiling}

<!-- Source EN PDF p.8, unit 63 -->

クロスコンパイル ツール チェーンは、gcc-arm-none-eabi-v4.8 以降を実装します。コンパイル方法は以下の通りです。

<!-- Source EN PDF p.8, unit 64 -->

```text
rk-mcu>make help
usage: make PLAT=<RK3399M0> <all|clean|distclean>

PLAT is used to specify which platform you wish to build.
If no platform is specified in first time, PLAT defaults to:

Supported Targets:
  all Build all the project
  clean Clean the current platform project
  distclean Clean the current project and delete .config

example: build the targets for the RK3399M0 project:
  make PLAT=RK3399M0
```

<!-- Source EN PDF p.8, unit 65 -->

コンパイル後、"build/RK3399M0/bin/RK3399M0.bin" が生成され、 "RK3399M0.bin" をディレクトリにコピーします。"tools/rk_tools/bin/rk33/" U ボットで "rk3399bl30_v1.00.bin" に名前を変更し、その後、2.1.1 ブートアドレスの指示に従い、U ボットを再コンパイルし、M0 ビンを trust.img に詰めます。

<!-- Source EN PDF p.8, unit 66 -->

#### 3.2.3 割り込み開発 {#323-interrupt-development}

<!-- Source EN PDF p.8, unit 67 -->

M0 割り込みベクタ テーブルは、Cortex-M0 デバイス汎用ユーザー ガイドの第 2.3 章例外モデルで参照できます。

<!-- Source EN PDF p.8, unit 68 -->

「src/startup.c」の参照デモ プログラムには次の参照コードがあります。

<!-- Source EN PDF p.8,9, unit 69 -->

```text
/**
  * The minimal vector table for a Cortex M3. Note that the proper constructs
  * must be placed on this to ensure that it ends up at physical address
  * 0x00000000.
  */
__attribute__ ((used,section(".isr_vector")))
void (* const g_pfnVectors[])(void) =
{
    /* core Exceptions */
    (void *)&pstack[STACK_SIZE], /* the initial stack pointer */
    reset_handler,
    nmi_handler,
    hardware_fault_handler,
    0,0,0,0,0,0,0,
    svc_handler,
    0,0,
    pend_sv_handler,
    systick_handler,

    /* external exceptions */
    0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,
    0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
};
```

<!-- Source EN PDF p.9, unit 71 -->

コアテックスM0には16個の内部例外があります。これは「g_pfnVectors[0]」から「g_pfnVectors[15]」まで、実際のアプリケーションに応じて参照例外処理機能を登録して実装できます。

<!-- Source EN PDF p.9, unit 72 -->

Cortex-M0 は 32 の外部割込みを扱い、"g_pfnVectors[16]" を参照して "g_pfnVectors[47] にできます。

<!-- Source EN PDF p.9, unit 73 -->

RK3399 Perilp M0は32の外付け割を256に拡張する割込み仲裁人を導入しています, 章を参照してください。 7.4.6 RockchipRK3399 TRMでPERILPM0のための中断された源の仲裁人. もちろん, 仲裁人を使用するには, あなたは参照マスクビットを設定する必要があります. 中断を受けた後, M0は、対応するマスクビットに応じて、特定の割り込みソースを判断する必要があります.

<!-- Source EN PDF p.9, unit 74 -->

アービターのインターフェースは「include/rk3399.h」にあります

<!-- Source EN PDF p.9, unit 75 -->

```text
M0_INT_ARB_SET_MASK() // Set interrupt mask
M0_INT_ARB_GET_FLAG() // Get interrupt bit
```

<!-- Source EN PDF p.9, unit 76 -->

RK3399 Perilp M0 がサポートする外部割込みについては、Rockchip RK3399 TRM の Cortex-M0 の章 2.4 システム中断接続を参照してください。

<!-- Source EN PDF p.9, unit 77 -->

## 4. . MCU デバッグ {#4-mcu-debug}

<!-- Source EN PDF p.9, unit 78 -->

### 4.1 JTAG デバッグ {#41-jtag-debug}

<!-- Source EN PDF p.9, unit 79 -->

GRF で JTAG に関する iomux、tck、tms を設定します。2.2.1 JTAG コンフィギュレーションの有効化を参照してください。

<!-- Source EN PDF p.9, unit 80 -->

開発ボードの JTAG スイッチまたは MCU への「tck/tms」スイッチ。

<!-- Source EN PDF p.9, unit 81 -->

DS-5、ICE、または Jlink はデバッグのために MCU に接続します。 (Jlink は英語の情報源によってリストされています。中国語では DS-5 と ICE がリストされています。)

<!-- Source EN PDF p.9, unit 82 -->

### 4.2 コンソールの印刷 {#42-console-printing}

<!-- Source EN PDF p.9, unit 83 -->

M0 は、印刷やデバッグのために UART レジスタに直接アクセスできます。

<!-- Source EN PDF p.9, unit 84 -->

MCU は SoC マスターと同じ UART を実装しています。不規則な UART アクセスによるシステム異常を防ぐために、通常動作中は M0 印刷をオフにすることをお勧めします。

<!-- Source EN PDF p.9, unit 85 -->

### 4.3 レジスタの読み取りおよび書き込み {#43-read-and-write-register}

<!-- Source EN PDF p.9, unit 86 -->

システムは U-Boot またはカーネル コマンド ラインに留まり、IO を介して MCU ステータス レジスタを読み取って MCU ステータスを表示できます。

<!-- Source EN PDF p.9, unit 87 -->

MCU キー ポイントの実行ステータスをアイドル GRF レジスタに書き込み、U-Boot またはカーネル コマンド ラインでその値を読み取って、MCU の現在の実行状態を判断することも 1 つの方法です。

<!-- Source EN PDF p.10, unit 88 -->

## 5. .. 参照文書 {#5-reference-document}

<!-- Source EN PDF p.10, unit 89 -->

このセクションでは、サードパーティが発行した関連文書をリストします。

<!-- Source EN PDF p.10, unit 90 -->

- Cortex-M0 デバイスの一般的なユーザー ガイド
- Cortex-M0 テクニカルリファレンスマニュアル
- RockchipRK3399 TRM V1.4

{% endraw %}
