---
title: 'Rockchip DSMC 開発者ガイド: DTS、PSRAM、ローカル バス、メモリ アクセス、およびデバッグ'
description: 'Rockchip DSMC リファレンスの完全版: ドライバーと DTS、カーネルとユーザー空間へのアクセス、PSRAM/ローカル バス アドレス空間、FIFO/レジスターの相互作用とデバッグ。'
translation_key: 055-rockchip-dsmc
slug: 055-rockchip-dsmc
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- Rockchip
- DSMC
keywords: ArmSoM Rockchip DSMC
excerpt: 'Rockchip DSMC リファレンスの完全版: ドライバーと DTS、カーネルとユーザー空間へのアクセス、PSRAM/ローカル バス アドレス空間、FIFO/レジスターの相互作用とデバッグ。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip DSMC 開発者ガイド: DTS、PSRAM、ローカル バス、メモリ アクセス、およびデバッグ

この完全な技術リファレンスは、Rockchip V1.2.0 に従います。 ソーススコープは RK3576 / RK3506 / RV1126B、カーネル 6.10 です。 これは、ArmSoM プラットフォームのリファレンスです。実際のボード、SoC、SDK/BSP ブランチ、カーネルおよび周辺構成を確認します。 ボードレベルのハードウェア検証が行われていないため、すべてのArmSoM ボードのサポートは適用されません。

中国語は 17 ページの中国語 PDF に続きます。英語は 19 ページの英語 PDF に続き、ロシア語はその技術テキストを完全に翻訳しています。中国語では中国の出典の数字を使用します。英語とロシア語では、オリジナルに存在する中国語の UI ラベルを含む、英語の PDF 図が使用されます。ソースの矛盾と抽出の修復は、[編集メモ](/docs/rockchip-dsmc/EDITORIAL-NOTES.md) に記録されています。コードのコメントと出力はソース言語を保持します。

**運用上のリスク:** DSMC マッピング、ダイレクト メモリ アクセス、および DMA は、バス例外、データ損失、またはブート障害を引き起こす可能性があります。アドレス、タイミング、コードはソース例として保持されます。実際の回路図、スレーブ容量、電源/初期化シーケンス、および SDK を確認します。ソース カーネル 6.10 が別のバージョンにサイレントに変更されることはありません。検証が必要なコードの問題は編集ノートに記録されます。ハードウェアの読み取りまたは書き込みは実行されませんでした。

公式リソース: [ArmSoM](https://docs.armsom.org/)、[Rockchip Linux](https://github.com/rockchip-linux)。

| SoC | カーネル |
|---|---|
| RK3576 / RK3506 / RV1126B | カーネル6.10 |

<!-- Source EN PDF p.4, block 0 -->

## 1. . 用語集 {#1-terminology}

<!-- Source EN PDF p.4, block 1 -->

DSMC: ダブル データ レート シリアル メモリ コントローラー。

<!-- Source EN PDF p.4, block 2 -->

PSRAM: 擬似スタティック ランダム アクセス メモリ。

<!-- Source EN PDF p.4, block 3 -->

DPRAM: デュアルポートランダムアクセスメモリ。

<!-- Source EN PDF p.4, block 4 -->

## 2. . プロフィール {#2-overview}

<!-- Source EN PDF p.4, block 5 -->

ダブル データ レート シリアル メモリ コントローラ (DSMC) は、コマンド、アドレス、およびデータ ラインを時分割多重化し、立ち上がりエッジと立ち下がりエッジの両方でデータを送信することにより、少ないピンで高帯域幅を実現します。データ幅は、x8、x16、および最大 4 つのチップ セレクトをサポートします。このプロトコルは、Hyperbus PSRAM、Xccela PSRAM、およびローカル バスをサポートします。ローカル バス プロトコルを使用する場合、スレーブ デバイスは Rockchips が設計したスレーブ モデル、または同様の伝送プロトコルを備えたデバイスを使用する必要があります。 HYPERBUS PSRAM または XCCELA PSRAM プロトコルを使用する場合、スレーブ デバイスは Winbond、AP Memory、Cypress、ISSI などのメーカーの PSRAM チップをサポートします。

<!-- Source EN PDF p.4, block 6 -->

## 3. . DSMC のドライバー {#3-dsmc-driver}

<!-- Source EN PDF p.4, block 7 -->

### 3.1 ドライバーファイル {#31-driver-files}

<!-- Source EN PDF p.4, block 8 -->

DSMC ドライバー ファイルの場所:

<!-- Source EN PDF p.4, block 9 -->

```text
drivers/memory/rockchip/dsmc-host.c /* Main driver program */
drivers/memory/rockchip/dsmc-controller.c /* The DSMC controller behavior configuration */
drivers/memory/rockchip/dsmc-lb-device.c /* The DSMC Local bus device */
```

<!-- Source EN PDF p.4, block 10 -->

### 3.2 DTS 構成 {#32-dts-configuration}

<!-- Source EN PDF p.4, block 11 -->

```text
    dsmc: dsmc@2a280000 {
        ...
        clock-frequency = <100000000>; /* DSMC interface frequency */
        ...
        /* Slave device properties */
        slave {
            rockchip,dqs-dll = <0x20 0x20 /* DQS0, DQS1 DLL delay for slave device cs0
*/
                   0x20 0x20 /* DQS0, DQS1 DLL delay for slave device cs1
*/
                   0x20 0x20 /* DQS0, DQS1 DLL delay for slave device cs2
*/
                   0x20 0x20>; /* DQS0, DQS1 DLL delay for slave device cs3
*/
            /*
             * rockchip,ranges: Base address and size of DSMC access to slave device memory;
             * If different CS have different memory space sizes, configure the largest.
             * rockchip,ranges = <0x0 0x10000000 0x0 0x2000000> means that if the slave is
             * PSRAM, allocate 0x2000000 memory size for each CS;
             * If the slave is Local Bus, allocate 0x2000000 memory size for each region
             */
            rockchip,ranges = <0x0 0x10000000 0x0 0x2000000>;
            rockchip,slave-dev = <&dsmc_slave>;
        };
    };
    dsmc_slave: dsmc_slave {
        compatible = "rockchip,dsmc-slave";
        rockchip,clk-mode = <0>; /* Clock mode, only for Local bus */
        status = "disabled";
        /*
         * Enable the corresponding slave device cs nodes when the slave
         * device is PSRAM (Hyperbus Psram or Xccela Psram).
         */
        psram {
            /*
             * When using PSRAM, there is no need to specify the bit width as
             * the driver automatically adapts it.
             */
            psram0 {
                status = "disabled"; /* If the slave device cs0 is PSRAM, change to "okay"
*/
            };
            psram1 {
                status = "disabled"; /* If the slave device cs1 is PSRAM, change to "okay"
*/
            };
            psram2 {
                status = "disabled"; /* If the slave device cs2 is PSRAM, change to "okay"
*/
            };
            psram3 {
                status = "disabled"; /* If the slave device cs3 is PSRAM, change to "okay"
*/
            };
        };
        /* Enable and configure the corresponding nodes if the slave is a Local bus device
*/
        lb-slave {
            rockchip,io-width = <16>; /* The data width of the local bus slave */
            dsmc_lb_slave0: lb-slave0 {
                rockchip,mtr-timing = <1 0 0 0 0 0 2 2>; /* The core timing, modifiable
according to slave design */
                rockchip,int-en = <0x0>; /* The current cs uses the interrupt sequence
number on the pin */
                status = "disabled";/* If the cs0 slave is a Local bus, change to "okay" */
                dsmc_p0_region: region {
                    dsmc_p0_region0: region0 {/* Attributes of this slave region0 */
                        rockchip,attribute = "Merged FIFO";/* The region0 is merged FIFO */
                        rockchip,ca-addr-width = <0>;/* CA transfer format, 0: 32bit, 1:
16bit */
                        rockchip,dummy-clk-num = <1>;/* Write transfer dummy clk cycle
number */
                        rockchip,cs0-be-ctrled = <0>;/* cs0 is controlled by cs1, cs2, cs3
*/
                        rockchip,cs0-ctrl = <0>; /* cs0 controls cs1, cs2, cs3 */
                        status = "disabled";
                    };
                    dsmc_p0_region1: region1 {/* Attributes of this slave region1 */
                        rockchip,attribute = "No-Merge FIFO";/* region1 is unmerged FIFO */
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p0_region2: region2 {/* Attributes of this slave region2 */
                        rockchip,attribute = "DPRA";/* region2 is DPRAM */
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p0_region3: region3 {/* Attributes of this slave region3 */
                        rockchip,attribute = "Register";/* region3 is register */
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                };
            };
            dsmc_lb_slave1: lb-slave1 {
                rockchip,mtr-timing = <1 0 0 0 0 0 2 2>; /* The core timing, modifiable
according to slave design */
                rockchip,int-en = <0x1>; /* The current cs uses the interrupt sequence
number on the pin */
                status = "disabled";/* If cs1 slave is a Local bus, change to "okay" */
                dsmc_p1_region: region {
                    dsmc_p1_region0: region0 {
                        rockchip,attribute = "Merged FIFO";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p1_region1: region1 {
                        rockchip,attribute = "No-Merge FIFO";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p1_region2: region2 {
                        rockchip,attribute = "DPRA";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p1_region3: region3 {
                        rockchip,attribute = "Register";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                };
            };
            dsmc_lb_slave2: lb-slave2 {
                rockchip,mtr-timing = <1 0 0 0 0 0 2 2>; /* The core timing, modifiable
according to slave design */
                rockchip,int-en = <0x2>; /* The current cs uses the interrupt sequence
number on the pin */
                status = "disabled";/* If cs2 slave is a Local bus, change to "okay" */
                dsmc_p2_region: region {
                    dsmc_p2_region0: region0 {
                        rockchip,attribute = "Merged FIFO";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p2_region1: region1 {
                        rockchip,attribute = "No-Merge FIFO";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p2_region2: region2 {
                        rockchip,attribute = "DPRA";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p2_region3: region3 {
                        rockchip,attribute = "Register";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                };
            };
            dsmc_lb_slave3: lb-slave3 {
                rockchip,mtr-timing = <1 0 0 0 0 0 2 2>; /* The core timing, modifiable
according to slave design */
                rockchip,int-en = <0x3>; /* The current cs uses the interrupt sequence
number on the pin */
                status = "disabled";/* If cs3 slave is a Local bus, change to "okay" */
                dsmc_p3_region: region {
                    dsmc_p3_region0: region0 {
                        rockchip,attribute = "Merged FIFO";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p3_region1: region1 {
                        rockchip,attribute = "No-Merge FIFO";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p3_region2: region2 {
                        rockchip,attribute = "DPRA";
                        rockchip,ca-addr-width = <0>;
                        rockchip,dummy-clk-num = <1>;
                        rockchip,cs0-be-ctrled = <0>;
                        rockchip,cs0-ctrl = <0>;
                        status = "disabled";
                    };
                    dsmc_p3_region3: region3 {
                        rockchip,attribute = "Register";
                    rockchip,ca-addr-width = <0>;
                    rockchip,dummy-clk-num = <1>;
                    rockchip,cs0-be-ctrled = <0>;
                    rockchip,cs0-ctrl = <0>;
                    status = "disabled";
                };
            };
        };
    };
};
```

<!-- Source EN PDF p.9, block 21 -->

実際のスレーブデバイスの種類に基づいて、ユーザーは対応するノードを有効にする必要があります。 PSRAMデバイスの場合、対応するpsramxノードは、PCBに接続されたCSのシーケンシャル数に基づいて有効にする必要があります。 ハイパーバスやXccela PSRAMの場合でも、ドライバーが自動検出されます。 スレーブデバイスが RK 設計 DSMC スレーブの場合、対応する lb_slavex ノードは、PCB に接続された CS のシーケンシャル番号に基づいて有効にする必要があります。 また、対応する領域の構成は、スレーブデバイスの属性に応じて変更する必要があります。 clk-mode パラメータは 3 つのサポートされているクロック動作を制御する: clk-mode = 0 は CS 高レベルの間に時計を示すが、 CS の低レベル中にクロックが存在している。 clk-mode = 1 は、CS 変更に関係なくクロックが常に存在することを示します。これにより、スレーブデバイスが参照時計として使用できるようにします。 しかし、このモードでは、高周波操作は不可能で、様々な調整可能なACタイミングパラメータは利用できません。 周波数 = 2 は CS の高低レベルとの間のクロックがあることを示していますが、CS の移行後の前後に複数のクロックが無効になります。

<!-- Source EN PDF p.9, block 22 -->

ローカル バス デバイスのメモリ空間は次のとおりです。

<!-- Source EN PDF p.9, block 23 -->

![ソース技術図 — PDF 9](/docs/rockchip-dsmc/assets/en-p09-figure1.webp)

図の編集可能な転記:

| 地域 | CS0 | CS1 | CS2 | CS3 |
|---|---|---|---|---|
| 0 | FIFO (マージ) | FIFO (マージ) | FIFO (マージ) | FIFO (マージ) |
| 1 | FIFO (マージされていない) | FIFO (マージされていない) | FIFO (マージされていない) | FIFO (マージされていない) |
| 2 | DPRA | DPRA | DPRA | DPRA |
| 3 | 登録する | 登録する | 登録する | 登録する |

<!-- Source EN PDF p.9, block 24 -->

各スレーブ デバイスのチップ セレクト (CS) アクセス空間は、1、2、または 4 つの領域 (均等に分割) に分割できます。デバイス ツリー ソース (DTS) ファイルで有効にする必要があるのは、領域の対応する「ステータス」属性のみです。

<!-- Source EN PDF p.9, block 25 -->

Rockchip,ranges = `<0x0 0x10000000 0x0 0x2000000>` などの Rockchip,ranges プロパティの場合、スレーブ デバイスのメモリ空間の開始アドレスとサイズを構成します。これらの値の意味は、ペリフェラルの種類によって異なります。

<!-- Source EN PDF p.10, block 26 -->

スレーブが PSRAM の場合、rockchip,ranges プロパティは最大 CS 空間のサイズを構成します。各 CS のメモリ空間分割は次のとおりです。

<!-- Source EN PDF p.10, block 27 -->

![ソース技術図 — PDF 10](/docs/rockchip-dsmc/assets/en-p10-figure1.webp)

図の編集可能な転記:

| CS | 開始境界 | 次の境界線 |
|---|---|---|
| cs0 | 0x10000000 | 0x12000000 |
| cs1 | 0x12000000 | 0x14000000 |
| cs2 | 0x14000000 | 0x16000000 |
| cs3 | 0x16000000 | 0x18000000 |

<!-- Source EN PDF p.10, block 28 -->

スレーブがローカル バスの場合、rockchip,ranges プロパティは最大領域スペースのサイズを構成します。レジスタおよびマージ FIFO 2 領域のみを有効にする場合、各 CS の領域空間分割は次のようになります。

<!-- Source EN PDF p.10, block 29 -->

![ソース技術図 — PDF 10](/docs/rockchip-dsmc/assets/en-p10-figure2.webp)

図の編集可能な転記:

| CS | 地域 | 開始境界 | 次の境界線 |
|---|---|---|---|
| cs0 | マージされた FIFO | 0x10000000 | 0x12000000 |
| cs0 | 登録する | 0x12000000 | 0x14000000 |
| cs1 | マージされた FIFO | 0x14000000 | 0x16000000 |
| cs1 | 登録する | 0x16000000 | 0x18000000 |
| cs2 | マージされた FIFO | 0x18000000 | 0x1a000000 |
| cs2 | 登録する | 0x1a000000 | 0x1c000000 |
| cs3 | マージされた FIFO | 0x1c000000 | 0x1e000000 |
| cs3 | 登録する | 0x1e000000 | 0x20000000 |

<!-- Source EN PDF p.11, block 30 -->

### 3.3 カーネル構成 {#33-kernel-configuration}

<!-- Source EN PDF p.11, block 31 -->

```text
Symbol: ROCKCHIP_DSMC [=y]
       │
  │ Type : bool
       │
  │ Prompt: Rockchip DSMC(Double Data Rate Serial Memory Controller) driver
       │
  │ Depends on: MEMORY [=y]
       │
  │ Location:
       │
  │ -> Device Drivers
       │
  │ -> Memory Controller drivers (MEMORY [=y])
       │
  │ -> Rockchip DSMC(Double Data Rate Serial Memory Controller) driver (ROCKCHIP_DSMC
[=y])│
```

<!-- Source EN PDF p.11, block 32 -->

## 4. . DSMC へのカーネルモードアクセス {#4-kernel-mode-access-to-dsmc}

<!-- Source EN PDF p.11, block 33 -->

### 4.1 ドライバーインターフェイスの呼び出し {#41-driver-interface-invocation}

<!-- Source EN PDF p.11, block 34 -->

drivers/memory/rockchip/dsmc-host.c の DSMC ドライバーは、次のアクセス インターフェイスを実装します。

<!-- Source EN PDF p.11, block 35 -->

```text
struct rockchip_dsmc_device *rockchip_dsmc_find_dev(void);
static struct dsmc_ops rockchip_dsmc_ops = {
    .read = dsmc_read,
    .write = dsmc_write,
    .copy_from = dsmc_copy_from,
    .copy_from_state = dsmc_copy_from_state,
    .copy_to = dsmc_copy_to,
    .copy_to_state = dsmc_copy_to_state,
};
```

<!-- Source EN PDF p.12, block 36 -->

関数 rockchip_dsmc_find_device_by_compat() を呼び出すことで、DSMC デバイスが検索され、このデバイスのプライベートパラメータが取得されます。DSMC スレーブデバイスへのアクセス CPU と DMA は、dsmc_dev.ops を介して実装されています。ops->read と ops->write は、CPU が読み込まれて、DSMC スレーブデバイスのメモリ領域に操作を書き込むために使用されます。 スレーブデバイスメモリから読み、ホストのメモリに書き込みするためにDMAのためにops->copy_fromが使用されます。 ops->copy_toは、ホストのメモリからスレーブデバイスのメモリに書き込むためにDMAに使用されます。

<!-- Source EN PDF p.12, block 37 -->

```text
static void test(void)
{
    u32 cs;
    struct rockchip_dsmc_device *dsmc_dev;
    dsmc_dev = rockchip_dsmc_find_device_by_compat(rockchip_dsmc_get_compat(0));
    if (dsmc_dev == NULL){
        printk("error: can not find dsmc device\n");
        return 0;
    }
    for (cs = 0; cs < DSMC_MAX_SLAVE_NUM; cs++) {
        if (dsmc_dev->dsmc.cfg.cs_cfg[i].device_type == DSMC_UNKNOWN_DEVICE)
            continue;
        dsmc_dev->ops->write(dsmc_dev, cs, 0, test_addr, test_data);
        /* TODO */
    }
}
```

<!-- Source EN PDF p.12, block 38 -->

### 4.2 直接アクセス {#42-direct-access}

<!-- Source EN PDF p.12, block 39 -->

CPU またはマスターは、DSMC スレーブ メモリ空間に直接アクセスできます (バイト、ハーフワード、ワードのランダム アドレス アクセスをサポート、キャッシュ可能、キャッシュ不可能、および書き込み結合マッピング方法をサポート)。

<!-- Source EN PDF p.12, block 40 -->

## 5. .. DSMC へのアクセス方法 {#5-user-mode-access-to-dsmc}

<!-- Source EN PDF p.12, block 41 -->

### 5.1 特定のノードを介したアクセス {#51-access-through-specific-nodes}

<!-- Source EN PDF p.12, block 42 -->

ローカル バスが有効な場合、DSMC ドライバーは /dev/dsmc/ の下に 4 つのスレーブ デバイス チップ セレクト (CS) ノードを作成し、各 CS の下に 4 つのメモリ領域が作成され、各属性は DTS の説明に対応します。マージされた FIFO にアクセスする必要がある場合、それは領域 0 に対応し、各 CS の下の対応する領域ノードを操作する必要があります。プロセスは次のとおりです。

<!-- Source EN PDF p.12, block 43 -->

1\。 open() インターフェイスを使用して、対応する領域デバイス ノードを開き、ファイル記述子を取得します。

<!-- Source EN PDF p.12, block 44 -->

2\。 mmap() システム コールを使用して、前述の領域デバイス メモリをプロセス アドレス空間にマップし、マップされたアドレスを取得します。

<!-- Source EN PDF p.12, block 45 -->

3\。デバイスメモリの読み取りと書き込み。

<!-- Source EN PDF p.12, block 46 -->

4\。 munmap() を使用してメモリのマップを解除します。

<!-- Source EN PDF p.13, block 47 -->

5\。ファイル記述子を閉じるには、close() を使用します。

<!-- Source EN PDF p.13, block 48 -->

コード例は次のとおりです。

<!-- Source EN PDF p.13, block 49 -->

```text
device_name = "/dev/dsmc/cs0/region0"
wantbytes = 0x200000;
memfd = open(device_name, O_RDWR | O_SYNC);
if (memfd == -1) {
    fprintf(stderr, "failed to open %s for physical memory: %s\n",
        device_name, strerror(errno));
    exit(EXIT_FAILURE);
}
/*
 * Open the file with O_SYNC flag and MAP_LOCKED flag to make the
 * memory space uncached for mmap operation.
 */
buf = (void volatile *) mmap(0, wantbytes, PROT_READ | PROT_WRITE,
                                 MAP_SHARED | MAP_LOCKED, memfd,
                                 0x0);
if (buf == MAP_FAILED) {
        fprintf(stderr, "failed to mmap %s for physical memory: %s\n",
                device_name, strerror(errno));
        exit(EXIT_FAILURE);
}
bufsize = wantbytes;
halflen = bufsize / 2;
count = halflen / sizeof(u32);
bufa = (u32v *) buf;
bufb = (u32v *) ((size_t) buf + halflen);
test_dsmc(bufa, bufb, count);/* Read or write DSMC slave memory */
if (munmap((void*)buf, wantbytes) == -1) {
    perror("munmap");
    close(memfd);
    exit(EXIT_FAILURE);
}
close(memfd);
```

<!-- Source EN PDF p.13, block 50 -->

### 5.2 直接アクセス {#52-direct-access}

<!-- Source EN PDF p.13, block 51 -->

CPUは、直接dev/mem によってマッピングされた DSMC スレーブメモリ空間にアクセスすることができます。例えば、RK3576 では、DSMC スレーブメモリの io コマンドを使用して、 io -4 0x10000000 にアクセスします。

<!-- Source EN PDF p.14, block 52 -->

## 6. .. DSMC スレーブメモリ配分 {#6-dsmc-slave-memory-allocation}

<!-- Source EN PDF p.14, block 53 -->

DSMC スレーブのメモリ空間の割り当ては、デバイスのメモリ空間の開始アドレスとサイズを構成する Rockchip,ranges 属性によって制御されます。

<!-- Source EN PDF p.14, block 54 -->

### 6.1 PSRAM {#61-psram}

<!-- Source EN PDF p.14, block 55 -->

たとえば、マップを構成する場合、範囲 = `<0x0 0x10000000 0x0 0x2000000>`;スレーブは PSRAM、マップ、範囲設定は最大 CS (チップ セレクト) 空間のサイズを表します。 DSMC コントローラーの場合、各スレーブの容量は同じです。異なるスレーブに異なる容量の PSRAM が搭載されている場合は、それらにアクセスするときに境界に注意することが重要です。各スレーブのメモリ空間の割り当ては次のとおりです。

<!-- Source EN PDF p.14, block 56 -->

![ソース技術図 — PDF 14](/docs/rockchip-dsmc/assets/en-p14-figure1.webp)

図の編集可能な転記:

| CS | 開始境界 | 次の境界線 |
|---|---|---|
| cs0 | 0x10000000 | 0x12000000 |
| cs1 | 0x12000000 | 0x14000000 |
| cs2 | 0x14000000 | 0x16000000 |
| cs3 | 0x16000000 | 0x18000000 |

<!-- Source EN PDF p.14, block 57 -->

注: 理論上、DSMC はさまざまなメーカーの PSRAM を備えたさまざまなスレーブをサポートし、さまざまな容量を可能にします。ただし、異なるスレーブのビット幅 (x8 または x16) は同じである必要があります。

<!-- Source EN PDF p.14, block 58 -->

### 6.2 路線バス {#62-local-bus}

<!-- Source EN PDF p.14, block 59 -->

スレーブがローカル バスの場合、各スレーブは DSMC コントローラーに対しても同じ容量を持ちます。各スレーブは 1、2、または 4 つの領域に分割でき、各領域には DPRAM、レジスタ、マージされた FIFO、およびマージされていない FIFO などの属性があります。各スレーブ内の領域の実際の容量が異なる場合、領域にアクセスする際には境界に注意する必要があります。

<!-- Source EN PDF p.15, block 60 -->

![ソース技術図 - PDF 15](/docs/rockchip-dsmc/assets/en-p15-figure1.webp)

図の編集可能な転記:

| 地域 | CS0 | CS1 | CS2 | CS3 |
|---|---|---|---|---|
| 0 | FIFO (マージ) | FIFO (マージ) | FIFO (マージ) | FIFO (マージ) |
| 1 | FIFO (マージされていない) | FIFO (マージされていない) | FIFO (マージされていない) | FIFO (マージされていない) |
| 2 | DPRA | DPRA | DPRA | DPRA |
| 3 | 登録する | 登録する | 登録する | 登録する |

<!-- Source EN PDF p.15, block 61 -->

ローカル バスの場合、マップの範囲設定は最大領域スペースのサイズを表します。

<!-- Source EN PDF p.15, block 62 -->

スレーブで 2 つの領域が有効になっている場合、各領域のサイズはマップ付きの DTS (デバイス ツリー ソース) によって決定され、スレーブ デバイスの DSMC ノードの範囲 = 0x0 0x10000000 0x0 0x2000000 になります。各 CS の各領域のメモリ空間の割り当ては次のとおりです。

<!-- Source EN PDF p.15, block 63 -->

![ソース技術図 - PDF 15](/docs/rockchip-dsmc/assets/en-p15-figure2.webp)

図の編集可能な転記:

| CS | 地域 | 開始境界 | 次の境界線 |
|---|---|---|---|
| cs0 | マージされた FIFO | 0x10000000 | 0x12000000 |
| cs0 | 登録する | 0x12000000 | 0x14000000 |
| cs1 | マージされた FIFO | 0x14000000 | 0x16000000 |
| cs1 | 登録する | 0x16000000 | 0x18000000 |
| cs2 | マージされた FIFO | 0x18000000 | 0x1a000000 |
| cs2 | 登録する | 0x1a000000 | 0x1c000000 |
| cs3 | マージされた FIFO | 0x1c000000 | 0x1e000000 |
| cs3 | 登録する | 0x1e000000 | 0x20000000 |

<!-- Source EN PDF p.16, block 64 -->

## 7. . ホストとスレーブ間のDSMCローカルバスデータ相互作用 {#7-dsmc-local-bus-data-interaction-between-the-host-and-slave}

<!-- Source EN PDF p.16, block 65 -->

### 7.1 FIFO {#71-fifo}

<!-- Source EN PDF p.16, block 66 -->

DSMC がローカル バス プロトコルを使用し、Rockchips 設計のスレーブに接続されている場合、スレーブには FIFO があります。 「マージ済み FIFO」または「マージされていない FIFO」属性を持つ領域にアクセスすると、ホストから送信されたデータは FIFO を通過し、DDR や SRAM などのスレーブのメモリに書き込まれます。この FIFO は表示されず、DSMC ホストの場合、スレーブの DDR または SRAM のメモリ空間がスレーブのメモリ空間とみなされます。 DSMC を通じて書き込まれたデータは、最終的にスレーブのメモリに書き込まれます。スレーブのメモリ空間を管理し、使用時にデータの一貫性を確保することが重要です。

<!-- Source EN PDF p.16, block 67 -->

### 7.2 登録 {#72-register}

<!-- Source EN PDF p.16, block 68 -->

DSMC がローカルバスプロトコルを使用し、ロックチップスの設計スレーブに接続されると、「SLAVE_CSR Register」というレジスタがあります。 「Register」の属性を持つ領域にアクセスすると、SLAVE_CSR Register のこのセグメントへのアクセスを参照します。 このセグメントは、ホストとスレーブの間で高速な情報交換に使用できます。

<!-- Source EN PDF p.16, block 69 -->

情報交換に使用できるレジスタ:

<!-- Source EN PDF p.16, block 70 -->

![ソース技術図 - PDF 16](/docs/rockchip-dsmc/assets/en-p16-figure1.webp)

図の編集可能な転記:

| APP_CONx | LBC_CONx |
|---|---|
| APP_CON0 | LBC_CON0 |
| APP_CON1 | LBC_CON1 |
| ... | ... |
| APP_CON14 | LBC_CON14 |
| APP_CON15 | LBC_CON15 |

<!-- Source EN PDF p.16, block 71 -->

それらの中、ホストは単に許可を読んでいる間、APP_CONxレジスタは、スレーブの許可を読み取り、書き込みます。 LBC_CONxレジスタは、ホストが許可を読み、書き込み権限を持っている間、スレーブの許可を読みました。

<!-- Source EN PDF p.16, block 72 -->

ホストがLBC_CONxレジスタに書き込みすると、ホストから送信されたデータを処理するために使用されるスレーブのCPUにホスト2スレーブ割込みをトリガーします。

<!-- Source EN PDF p.16, block 73 -->

スレーブがAPP_CONxレジスタに書き込みすると、ホストによって受信されるINTピンを介してスレーブ2host割込みをトリガーします。 ホストのCPUは、中断に反応し、スレーブから渡されたデータを取得することもできます。 INT信号を受信した後、DSMCは、データ転送を開始するDMAハードウェア要求を開始することもできます(事前にDMAを設定する必要があります)。

<!-- Source EN PDF p.16, block 74 -->

典型的なシナリオ 1

<!-- Source EN PDF p.16, block 75 -->

ホストは、ホスト2スレーブ割込みをトリガーするLBC_CONxレジスタに情報を書き込みます。スレーブは、LBC_CONxレジスタから情報を読みます。スレーブは、APP_CONxレジスタに情報を書き込み、スレーブ2ホスト割込みをトリガーします。このホストは、APP_CONxレジスタから情報を読み取ります。

<!-- Source EN PDF p.16, block 76 -->

典型的なシナリオ 2

<!-- Source EN PDF p.17, block 77 -->

ホスト側でDSMCとDMAを設定した後、ホストはLBC_CONxレジスタに書き込みすることにより、スレーブを通知します。 スレーブは、IDTピンを介してホストに有効な信号を返すために、APP_CONxレジスタに書き込みます。 この信号を受信した後、DSMCホストは、データ転送を開始するDMAハードウェア要求を開始します。

<!-- Source EN PDF p.17, block 78 -->

注: APP_CON15 と LBC_CON15 は既に使用中です。 DMA ハードウェアリクエストの DSMC ドライバーが実装されています。 ホストの DMA 構成が完了すると、ホストは LBC_CON15 の元の値と 1 を LBC_CON15 レジスタに書き出します。 このデータを受信すると、このデータを受信した時に 1 を APP_CON15 レジスタに書いて、スレーブ2host を自動停止します。 DSMC ホストは、特定のハードウェア番号を転送する際の DMA を中断します。

<!-- Source EN PDF p.17, block 79 -->

## 8. . 注意: {#8-note}

<!-- Source EN PDF p.17, block 80 -->

### 8.1 DSMC IO のインターフェイス周波数 {#81-interface-frequency-on-dsmc-io}

<!-- Source EN PDF p.17, block 81 -->

1\。これはパラメータクロック周波数 = `<100000000>`; で設定されます。 dts の dsmc ノード内。ただし、現在のプラットフォームの PLL または水晶発振器出力に依存するため、実際の周波数はターゲット周波数と正確に一致しない場合があります。最終的な周波数は、達成可能な最も近い値に設定されます。

<!-- Source EN PDF p.17, block 82 -->

2\。 DSMC コントローラーには固有の固定 2 分周器があり、PLL または水晶発振器によって DSMC コントローラーに提供される周波数は、DSMC IO インターフェイスの周波数の 2 倍になります。

<!-- Source EN PDF p.17, block 83 -->

### 8.2 DSMCビット幅について {#82-regarding-dsmc-bit-width}

<!-- Source EN PDF p.17, block 84 -->

1\. 外部接続されたDSMCスレーブのビット幅は自動検出できません。デフォルトでは、コードはx16ビット幅を想定しています。RK3506がDSMCスレーブ(x8ビット幅のみ対応)として接続されている場合は、ビット幅を手動で修正する必要があります。

<!-- Source EN PDF p.17, block 85 -->

新しいバージョンでは、スレーブの io-width を dts で変更できるようになりました。

<!-- Source EN PDF p.17, block 86 -->

```text
&dsmc_slave {
    status = "okay";
    lb-slave {
        rockchip,io-width = <8>;
        ...
    };
};
```

<!-- Source EN PDF p.17, block 87 -->

古いバージョンの場合はコードを変更する必要があります。

<!-- Source EN PDF p.18, block 88 -->

```text
diff --git a/drivers/memory/rockchip/dsmc-host.c b/drivers/memory/rockchip/dsmc-host.c
index 44182923acc9..5214c9128320 100644
--- a/drivers/memory/rockchip/dsmc-host.c
+++ b/drivers/memory/rockchip/dsmc-host.c
@@ -782,7 +782,7 @@ static void dsmc_data_init(struct rockchip_dsmc *dsmc)
                        cs_cfg->rd_bdr_xfer_en = 1;
                        cs_cfg->wr_bdr_xfer_en = 1;
                } else {
- cs_cfg->io_width = MCR_IOWIDTH_X16;
+ cs_cfg->io_width = MCR_IOWIDTH_X8;
                        cs_cfg->wrap_size = DSMC_BURST_WRAPSIZE_16CLK;
                        cs_cfg->wrap2incr_en = 1;
                        cs_cfg->acs = 1;
```

<!-- Source EN PDF p.18, block 89 -->

2\。 PSRAM に接続されている場合、ビット幅は自動検出されるため、手動で変更する必要はありません。 PSRAM が x8 モードと x16 モードの両方をサポートしている場合は、デフォルトで x16 モードが使用されます。

<!-- Source EN PDF p.18, block 90 -->

### 8.3 DSMC を有効にした後のシステム起動の失敗 {#83-system-boot-failure-after-enabling-dsmc}

<!-- Source EN PDF p.18, block 91 -->

DSMC が有効になると、スレーブとの間で読み取り/書き込みが試行されます。アクセス エラーが発生した場合 (読み取り中に DQS 信号が返されなかった場合など)、DSMC はバスにエラーを報告し、システムが例外状態に入ります。一般的なエラー ログは次のとおりです。

<!-- Source EN PDF p.18, block 92 -->

```text
...
[ 1.391589] dsmc 21ca0000.dsmc: init cs0 LB device # After being loaded, the DSMC driver
will access the slave.
[ 1.394238] 8<--- cut here ---
[ 1.394243] Unhandled fault: external abort on non-linefetch (0x1008) at 0xf0600100
[ 1.394250] [f0600100] *pgd=40b0f811, *pte=10000653, *ppte=10000453
[ 1.394267] Internal error: Oops - BUG: 1008 [#1] PREEMPT SMP THUMB2
...
```

<!-- Source EN PDF p.18, block 93 -->

この問題が発生した場合は、DSMC マスターとスレーブ間のハードウェア接続を確認してください。

<!-- Source EN PDF p.18, block 94 -->

注: DSMC マスターの初期化中に、スレーブの電源がオンになって初期化されている必要があります。そうしないと、アクセス例外が発生する可能性があります。

<!-- Source EN PDF p.18, block 95 -->

### 8.4 DSMC セルフテストのステータス異常 {#84-dsmc-self-test-status-abnormal}

<!-- Source EN PDF p.18, block 96 -->

DSMC ドライバーの初期化が完了すると、DSMC ステータス レジスターをチェックして、初期化中に異常が発生したかどうかを確認します。以下の異常なメッセージが表示された場合は、初期化中に例外が発生したことを示します。

<!-- Source EN PDF p.18, block 97 -->

```text
dsmc ff8b0000.dsmc: DSMC: csr status error(0x800)! #The specific status error value may vary
dsmc ff8b0000.dsmc: DSMC status error, please check hardware matched(io, slave etc.)
```

<!-- Source EN PDF p.18, block 98 -->

この問題が発生した場合は、DSMC マスターとスレーブ間のハードウェア接続を確認してください。

<!-- Source EN PDF p.19, block 99 -->

注: DSMC マスターの初期化中に、スレーブの電源がオンになって初期化されている必要があります。そうしないと、アクセス例外が発生する可能性があります。

{% endraw %}

