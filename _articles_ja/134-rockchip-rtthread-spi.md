---
title: Rockchip RTスレッド SPI 開発者ガイド
description: Rockchip RT-Thread SPI 開発者ガイド — V2.2.0
excerpt: Rockchip RT-Thread SPI 開発者ガイド — V2.2.0
translation_key: 134-rockchip-rtthread-spi
slug: 134-rockchip-rtthread-spi
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- SPI
- RTスレッド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

RK RT-Thread SDK のRockchipプラットフォームリファレンスでは、RK2108/RK2118 (SPI2APB を中心に RK2118) をカバーしています。ArmSoM ボードのサポートをマッチングすることは、非確認です。ハードウェア検証は行いません。SoC、SDK/BSP、RT-Thread バージョン、コントローラタイプ、IOMUX、配線、および電圧ドメインのアダプターは、適応前に行います。コマンドとテスト結果は、ソースではなく、ArmM は、元のハードウェアの動作が実行されていないか、中国製フラッシュは、すべての言語を使用できません。

RK-KF-YF-093 · V2.2.0

[ArmSoM Docs](https://docs.armsom.org/)・[RT-Thread](https://github.com/RT-Thread/rt-thread)

<!-- cn PDF p.4 -->

## 1. . Rockchip SPI の機能 {#1-rockchip-spi-features}

<!-- cn PDF p.4 -->

### 1.1 SPI コントローラーの特徴 {#11-spi-controller-features}

<!-- cn PDF p.4 -->

SPI(シリアル周辺インターフェース)
- マスターはSPIモード 0/1/2/3を支えます;スレーブはモード 0/1/2/3を支えます。モード 0は最高率に達するためにスレーブ操作のために推薦されます。
- 通常2つのチップが選択されます。8ビットおよび16ビット転送。
- 中断およびDMAの移動モード;FIFOの深さ32か64。
- 設定可能なマスターの読み取りサンプリングクロックRSD.
- スレーブモード; 一部のチップは、スレーブモードで外部クロックサンプリングをサポートしています。
- LSB/MSB と endianness の構成可能。
- 一部のチップは、CSがリリースされたときに、csの非アクティブ検出を提供し、割込みを生成します。
- 4線式MOSI/MOSI伝送(ソースワーキング): マスターMOSI出力/MISO入力;スレーブMISO出力/MOSI入力。

<!-- cn PDF p.4 -->

### 1.2 SPIインターフェイス特性 {#12-spi-interface-characteristics}

<!-- cn PDF p.4 -->

| SoC | マスターマックス | スレーブ 最高 | TX/RX の FIFO | Rx サンプル 遅延の単位 |
| --- | --- | --- | --- | --- |
| RK2108 | 50MHz | 16MHz | 64 | \ |
| RK2118 | 50MHz | 50MHz (SPIモード0) | 64 | 5ns |

<!-- cn PDF p.4 -->

最大のインターフェースレートは理論的です。デバイスルーティングとPCBの品質が影響するため、実際の測定は管理します。一部のプラットフォームでは、PLL戦略は正確に限界に分割することはできません。最も高い達成可能な分割速度を使用してください。 Rxサンプル遅延については、「読み込みサンプリング遅延設定」を参照してください。

<!-- cn PDF p.4 -->

### 1.3 SPI スレーブ動作上の注意 {#13-notes-on-spi-slave-operation}

<!-- cn PDF p.4 -->

#### 1.3.1 SPI2APB {#131-spi2apb}

<!-- cn PDF p.4 -->

このドキュメントは、RK SPI2APB の異なる IP である RK SPI に懸念しています。 RK SPI は、必要なスレーブデータ形式なしで、マスター/スレーブモードをサポートしています。 RK SPI2APB はスレーブモードのみをサポートし、固定転送形式が必要です。

<!-- cn PDF p.5 -->

SPI2APB は、RK2118 SPI0 (SPI2APB) の TRM SPI2APB の章および Rockchip_Developer_Guide_RT-Thread_SPI2APB に相談します。

<!-- cn PDF p.5 -->

#### 1.3.2 転送シーケンス {#132-transfer-sequence}

<!-- cn PDF p.5 -->

基本的なRK SPIのスレーブ転送順序:

<!-- cn PDF p.5 -->

![中国のソース図(p.5)](/assets/localized/figures/en/30d4be675e78028c3a33.webp)

*中国語のソース図(p.5)*

<!-- cn PDF p.5 -->

スレーブ側:
1. ユーザレイヤーは転送インターフェイスを呼び出します。Simplex 読み取り専用/書き込み専用と双方向通信転送がサポートされています。転送長さを指定する必要があります。
2. 転送待ち時間、マッチングマスターの動作。 設定を登録した後、コントローラーはリモートマスターを待ちます。 転送インターフェイスは、すべてのスレーブ転送のために再び呼び出されなければなりません。 RT-Thread の下の最大の間隔 Tgap(max) を考慮してください。 マスターは少なくともこの間隔を待つ必要があります。 実際のアプリケーション負荷は異なりますので、理論的に推奨される値が提供されていません: 測定します。 オプションの既定信号はリアルタイム通知を提供します。 「SPI スレーブ準備済みシグナルを追加」を参照してください。
3. データを受け取ります。 TX/RX FIFOの半分を超える長さでは、ソフトウェアは転送ジッタを避けるために自動的にDMAを使用します。 FIFOの半分以上の長さについては、IRQ転送を使用します。
4. インターフェイスから返します。固定長転送(デフォルト)はCSリリースを無視し、要求された金額が受信された後だけ返ります。そうしないとブロックします。柔軟な長さ転送はCSリリースを検出し、CSが初期または設定された量が受信されたときにCSが返されます。それ以外の場合はブロックします。設定を参照してください。

マスターの側面:
1. ユーザレイヤーは転送インターフェイスを呼び出します。
2. 必要に応じて準備を待ちます。スレーブTgap(max)にマッチし、Tgap内の2つの転送を防ぐことができます。スレーブが準備された信号をサポートしている場合は、最新の割込みを設定し、有効にマークを付け、転送後に無効にします。
3. コントローラーは転送を開始します。

<!-- cn PDF p.6 -->

#### 1.3.3 転送タイミング {#133-transfer-timing}

<!-- cn PDF p.6 -->

![中国のソース図(p.6)](/docs/rockchip-rtthread-spi/assets/cn-p006-figure-01.webp)

*中国語のソース図(p.6)*

<!-- cn PDF p.6 -->

ステップ1:ユーザー層インターフェイスコール。ステップ2:既定の信号(オプション)。ステップ3:転送待ちます。ステップ4:データ転送。ステップ5:インターフェイスリターン。

<!-- cn PDF p.6 -->

#### 1.3.4 適用範囲が広い長さの移動 {#134-flexible-length-transfers}

<!-- cn PDF p.6 -->

RK SDK は固定長 SPI スレーブ転送のデフォルトです。インターフェースが長さを設定した後、その量を受け取った後だけ返し、そうでなければ不期限を待たせます。 柔軟な長モードは、設定された長さが到着した後に実際に転送された量を返すか、CS が完了前にリリースされます。 これは、CS リリースを検出するスレーブ csactive ハードウェア機能を有効にします。 サポートは以下の通りです。

<!-- cn PDF p.6 -->

| SoC | cs の非活動的 | 適用範囲が広い長さ |
| --- | --- | --- |
| RK2108 | サポートされています | 適応しない |
| RK2118 | サポートされています | BURST_SIZE=1:25MHz;BURST_SIZE=2:50MHz (最高) |

<!-- cn PDF p.6 -->

コントロールラの設定を参照してください。機能を有効にする以外にも、バーストサイズを選択します。
- より小さいバーストサイズはSPI/busの効率を減らし、スレーブパケットを失う可能性がありますが、マスターレンスが少ないことを示しています。 破裂サイズのRK2118 1は、25MHzまでマスタースクリュックのみをサポートしています。 25MHzパケットが失われる可能性がありますが、マスターの長さは制限されていません。
- より大きい破裂のサイズは厳密なマスターのlength制約と効率および支えられたIO率を改善します。RK2118の破烈のサイズ2はマスターのsclk 50MHzを支え、2バイトの直線を要求します。

<!-- cn PDF p.7 -->

## 2. . ソフトバンク {#2-software}

<!-- cn PDF p.7 -->

### 2.1 ソースパス {#21-source-paths}

<!-- cn PDF p.7 -->

フレームワークコード:

<!-- cn PDF p.7 -->

```text
components/drivers/include/drivers/spi.h
components/drivers/spi/spi_core.c
components/drivers/spi/spi_dev.c
components/drivers/spi/qspi_core.c
```

<!-- cn PDF p.7 -->

ドライバーの適応の層:

<!-- cn PDF p.7 -->

```text
bsp/rockchip-common/drivers/drv_spi.c
bsp/rockchip-common/drivers/drv_spi.h
```

<!-- cn PDF p.7 -->

コマンドをテストします。このドライバに従うことができます。

<!-- cn PDF p.7 -->

```text
bsp/rockchip-common/tests/spi_test.c
```

<!-- cn PDF p.7 -->

### 2.2 構成 {#22-configuration}

<!-- cn PDF p.7 -->

#### 2.2.1 コントローラー構成 {#221-controller-configuration}

<!-- cn PDF p.7 -->

設定を有効にします。 /dev/spi0..2 デバイスが作成されます。

<!-- cn PDF p.7 -->

```text
RT-Thread bsp drivers  --->
    RT-Thread rockchip "project" drivers  --->
        [*] Enable SPI
        [ ]   Enable SPI0 (SPI2APB)
        [*]   Enable SPI1
        [*]   Enable SPI2
        [*] Support stop SPI slave transmission when cs inactive
              Enable SPI Slave flexible length  --->
```

<!-- cn PDF p.7 -->

RT_USING_SPI_SLAVE_FLEXIBLE_LENGTH は、フレキシブルな長さ転送を可能にしています。セクションを参照してください。 RT_USING_SLAVE_DMA_RX_BURST_SIZE は、同じセクションで説明 DMA のバーストサイズを設定します。 柔軟な長さ転送は、デフォルトで DMA を使用します。そのため、上部層バッファと長さは、キャッシュラインのサイズに整列する必要があります。 SPI0 (SPI2APB) は、RK SPI ではなく、SPI2APB コントローラーを記述します。 Rockchip_Developer_Guide_RT-Thread_SPI2APB を参照してください。

<!-- cn PDF p.8 -->

#### 2.2.2 ボード構成 {#222-board-configuration}

<!-- cn PDF p.8 -->

ボードレベルのSPIのiomux設定が追加されていることを確認します。

<!-- cn PDF p.8 -->

### 2.3 SPI の使用設定 {#23-spi-usage-configuration}

<!-- cn PDF p.8 -->

パラメーター: MASTER として SPI コントローラーは 0–50MHz (一部のプラットフォームではより高い周波数を許容します) をサポートしています。 SLAVE ソースは 0–50MHz を指定すると、異なる速度のマスターとの互換性の最高レートを構成すると述べています。 rt_spi_configure() は周波数、モード、転送幅を設定します。 標準 RT-Thread パラメータ:

<!-- cn PDF p.8 -->

```text
#define RT_SPI_CPHA     (1<<0)                             /* bit[0]:CPHA, clock phase */
#define RT_SPI_CPOL     (1<<1)                             /* bit[1]:CPOL, clock polarity */

#define RT_SPI_LSB      (0<<2)                             /* bit[2]: 0-LSB */
#define RT_SPI_MSB      (1<<2)                             /* bit[2]: 1-MSB */

#define RT_SPI_MASTER   (0<<3)                             /* SPI master device */
#define RT_SPI_SLAVE    (1<<3)                             /* SPI slave device */

#define RT_SPI_MODE_0       (0 | 0)                        /* CPOL = 0, CPHA = 0 */
#define RT_SPI_MODE_1       (0 | RT_SPI_CPHA)              /* CPOL = 0, CPHA = 1 */
#define RT_SPI_MODE_2       (RT_SPI_CPOL | 0)              /* CPOL = 1, CPHA = 0 */
#define RT_SPI_MODE_3       (RT_SPI_CPOL | RT_SPI_CPHA)    /* CPOL = 1, CPHA = 1 */
```

<!-- cn PDF p.8 -->

RT-Thread の RK 拡張機能でサポートされているパラメーター:

<!-- cn PDF p.8 -->

```text
#define RK_SPI_RESERVED_RSD_0     (0)
#define RK_SPI_RESERVED_RSD_1     (1)
#define RK_SPI_RESERVED_RSD_2     (2)
#define RK_SPI_RESERVED_RSD_3     (3)
#define RK_SPI_RESERVED_RSD_MASK  (3)
```

<!-- cn PDF p.8 -->

RSD では「読み込み・サンプリング・ディレイ・コンフィギュレーション」を参照してください。 drv_spi.h を含んで下さい。 構成例:

<!-- cn PDF p.8 -->

```text
#include <drivers/spi.h>
#include "drv_spi.h"
struct rt_spi_configuration cfg;
struct rt_spi_device *spi_device = RT_NULL;

spi_device = (struct rt_spi_device *)rt_device_find("spi2_0");
if (spi_device ==  RT_NULL)
{
    rt_kprintf("Did not find device\n");
    return;
}

cfg.data_width = 8; /* 配置8bits传输模式 */
cfg.mode = RT_SPI_MASTER | RT_SPI_MSB | RT_SPI_MODE_0;
cfg.max_hz = 20 * 1000 * 1000; /* 配置频率 20Mhz */
spi_device->config.reserved = RT_SPI_RESERVED_RSD_1; /* 配置 rx sample delay 1 级 */
rt_spi_configure(spi_device, &cfg); /* 配置 SPI*/
```

<!-- cn PDF p.9 -->

## 3. . SPIテスト {#3-spi-testing}

<!-- cn PDF p.9 -->

### 3.1 構成 {#31-configuration}

<!-- cn PDF p.9 -->

```text
RT-Thread bsp test case  --->
    [*] RT-Thread Common Test case  --->
        [*] Enable BSP Common TEST
        [*]  Enable BSP Common SPI TEST
```

<!-- cn PDF p.9 -->

### 3.2 テストコマンド {#32-test-commands}

<!-- cn PDF p.9 -->

```text
msh >spi_test
1. spi_test config <spi_device> <is_slave> <spi_mode> <is_msb> <speed>
<data_width>
2. spi_test read   <spi_device> <loops> <size>
3. spi_test write  <spi_device> <loops> <size>
4. spi_test duplex <spi_device> <loops> <size>
5. spi_test cs     <spi_device> <cs_state:1-take, 0-release>
6. spi_test bus    <spi_device> <bus_state:1-take, 0-release>
7. spi_test rate   <spi_device>
8. spi_test loop_thread   <spi_device> <loops> <size> <gap_ms> <random_pattern>
like:
        spi_test config spi1_0 0 3 0 24000000
        spi_test read   spi1_0 1 256
        spi_test write  spi1_0 1 256
        spi_test duplex spi1_0 1 256
        spi_test cs     spi1_0 1
        spi_test bus    spi1_0 1
        spi_test rate   spi1_0
        spi_test loop_thread   spi1_0 1 256 10 1
```

<!-- cn PDF p.10 -->

random_pattern: 0 = 増分シーケンス、1 =ランダムシーケンス。ループ:同じ操作の繰り返しの数。

<!-- cn PDF p.10 -->

### 3.3 試験例 {#33-test-examples}

<!-- cn PDF p.10 -->

#### 3.3.1 ループバック {#331-loopback}

<!-- cn PDF p.10 -->

MISOへの短いMOSIおよびフルデュープレックス転送を使用する:spi1_0、master_mode、spi_mode_3、lsb、24MHz。

<!-- cn PDF p.10 -->

```text
spi_test config spi1_0 0 3 0 24000000 8
spi_test duplex spi1_0 1 256
```

<!-- cn PDF p.10 -->

失敗したループバックプリントテストが失敗しました: MISO は有効な MOSI データを受けませんでしたので、比較は失敗しました。エラー出力は成功を意味しません。このテストは正しいマスターモード コントローラー操作を確かめることを推薦します。

<!-- cn PDF p.10 -->

#### 3.3.2 レート測定 {#332-rate-measurement}

<!-- cn PDF p.10 -->

spi1_0、master_mode、spi_mode_3、lsb、50MHz の構成。

<!-- cn PDF p.10 -->

```text
spi_test config spi1_0 0 3 0 50000000 8
spi_test rate   spi1_0
```

<!-- cn PDF p.10 -->

#### 3.3.3 デバイス相互接続 {#333-device-interconnection}

<!-- cn PDF p.10 -->

SPI スレーブデーモン: spi2_0、slave_mode、spi_mode_3、lsb、50MHz。 転送 10 干渉遅延のない 256B ループ、増分シーケンス (ピアもそれを使用する必要があります)。

<!-- cn PDF p.10 -->

```text
spi_test config spi2_0 1 3 0 50000000 8
spi_test duplex_thread spi2_0 10 256 0 0
```

<!-- cn PDF p.10 -->

SPI マスター テスト プロセス: spi1_0、master_mode、spi_mode_3、lsb、50MHz。 256B の 10 ループ; 待機 10 ms スレーブの準備のための転送の間; 両方の仲間の配列を増量します。

<!-- cn PDF p.10 -->

```text
spi_test config spi1_0 0 3 0 50000000 8
spi_test duplex_thread spi1_0 10 256 10 0
```

<!-- cn PDF p.11 -->

#### 3.3.4 信号テスト {#334-signal-test}

<!-- cn PDF p.11 -->

SPI 信号を接続します。, MOSI に、一般的な地面. 順番でコマンドを実行します。: 最初にスレーブ, その後、マスター. スレーブデーモン: spi2_0, slave_mode, spi_mode_3, lsb, 50MHz. 100000000 ループの 4096B, 転送間の遅延なし, 検証なしでランダムなシーケンス.

<!-- cn PDF p.11 -->

```text
spi_test config spi2_0 1 3 0 50000000 8
spi_test duplex_thread spi2_0 100000000 4096 0 1
```

<!-- cn PDF p.11 -->

マスターテストプロセス: spi1_0、master_mode、spi_mode_3、lsb、50MHz。転送間の4096B、10 msの100000000ループ、検証なしでランダムなシーケンス。

<!-- cn PDF p.11 -->

```text
spi_test config spi1_0 0 3 0 50000000 8
spi_test duplex_thread spi1_0 100000000 4096 10 1
```

<!-- cn PDF p.11 -->

コマンドが成功していることを確認します。 MSH では、二つの重複プロセスを検証します。

<!-- cn PDF p.11 -->

```text
msh >list_thread
thread   pri  status      sp     stack size max used left tick  error
-------- ---  ------- ---------- ----------  ------  ---------- ---
spi_dupl   5  suspend 0x000000c4 0x00000400    50%   0x00000009 OK
spi_dupl   5  suspend 0x00000120 0x00000400    38%   0x00000009 OK
```

<!-- cn PDF p.11 -->

同時MOSI/MISO信号出力を検証します。

<!-- cn PDF p.11 -->

## 4. . トラブルシューティング {#4-troubleshooting}

<!-- cn PDF p.11 -->

### 4.1 SPIマスター転送障害 {#41-spi-master-transfer-failure}

<!-- cn PDF p.11 -->

「SPI テスト」でループバックテストを使用します。失敗すると、iomux は通常正しく設定されます。

<!-- cn PDF p.12 -->

### 4.2 SPI スレーブ転送障害 {#42-spi-slave-transfer-failure}

<!-- cn PDF p.12 -->

続いて “SPI テスト”, モード 0 を構成します。, 8 ビット転送 256バイト:

<!-- cn PDF p.12 -->

```text
# slave
spi_test config spi2_0 1 0 0 50000000 8
spi_test read spi2_0 1 256

# master（根据实际平台做验证）
spi_test config spi2_0 0 0 0 50000000 8
spi_test write spi2_0 1 256
```

<!-- cn PDF p.12 -->

マスターが始まる前に、転送待ちの通常のスレーブコールブロック、RT-Threadコマンドラインをブロックします。ブロックしない場合は、設定は異常です。

マスター転送後にスレーブがブロックされる場合:
- デフォルト固定長で、マスターがスレーブの構成長さに一致する十分なデータを送信したことを確認します。
- 共通地面をチェックしてください。
- 有効なマスター csn/clock をオシロスコープで測定します。
- スレーブ配線と未人口 0Ω リンクをチェックします。スコープの csn/clock をチェックするためのマスターとして転送を開始できます。
- シグナルが間違っている場合、通常はiomuxが間違っています。設定されたiomuxが物理IOと一致していることを確認してください。
- IO の行列では、複数の IO グループが同時に SPI 関数を割り当てられたかどうかを確認します。例えば RK2118 SPI1/2 RMIO です。

マスターまたはスレーブが間違ったデータを受信した場合:
- マスターIO率を削減。改善は、不十分な高速信号品質を示しています。
- パターンを探します:LSB/MSBとendiannessを確認してください。
- 部分的な有効なデータは、インタートランスファーギャップを短く表示する場合があります。スレーブ再構成が完了する前に、マスターが再び始まります。ギャップを増加させます。転送シーケンスを参照してください。
- マスター読み取りデータの変更には、マスターサンプリング遅延が調整可能かどうかを確認します。

<!-- cn PDF p.12 -->

### 4.3 SPI スレーブ準備信号を追加する {#43-adding-an-spi-slave-ready-signal}

<!-- cn PDF p.12 -->

次の例を使用して、既定のシグナル制御を追加します。

<!-- cn PDF p.12 -->

```text
diff --git a/bsp/rockchip/common/drivers/drv_spi.c b/bsp/rockchip/common/drivers/drv_spi.c
index b73ada2fbf..c42b93890c 100644
--- a/bsp/rockchip/common/drivers/drv_spi.c
+++ b/bsp/rockchip/common/drivers/drv_spi.c
@@ -555,6 +555,10 @@ static rt_uint32_t rockchip_spi_xfer(struct rt_spi_device *device, struct rt_spi
     }
     else
     {
+        HAL_GPIO_SetPinLevel(GPIOn, pin, GPIO_LOW);
+        HAL_DelayUs(1);
+        HAL_GPIO_SetPinLevel(GPIOn, pin, GPIO_HIGH);
+
         /* Use IT mode for slave while less fifo length. */
         if (spi->dma && HAL_SPI_CanDma(pSPI))
         {
@@ -585,6 +589,8 @@ static rt_uint32_t rockchip_spi_xfer(struct rt_spi_device *device, struct rt_spi
                 rockchip_spi_wait_idle(spi, true);
             }
         }
+
+        HAL_GPIO_SetPinLevel(GPIOn, pin, GPIO_LOW);
     }

 complete:
```

<!-- cn PDF p.13 -->

### 4.4 SPI デバッグマクロ {#44-spi-debug-macros}

<!-- cn PDF p.13 -->

SPI マスターモード デバッグマクロ:

<!-- cn PDF p.13 -->

```text
diff --git a/bsp/rockchip/common/drivers/drv_spi.c b/bsp/rockchip/common/drivers/drv_spi.c
index 3562abffda..76e7268baf 100644
--- a/bsp/rockchip/common/drivers/drv_spi.c
+++ b/bsp/rockchip/common/drivers/drv_spi.c
@@ -39,7 +39,7 @@
 #include "dma.h"
 #include "hal_bsp.h"

-#define SPI_DEBUG 0
+#define SPI_DEBUG 1

 #if SPI_DEBUG
 #define spi_dbg(dev, fmt, ...) \
```

<!-- cn PDF p.13 -->

SPI マスターモード デバッグマクロ (ソース ラベルの繰り返し):

<!-- cn PDF p.14 -->

```text
diff --git a/bsp/rockchip/common/drivers/drv_spi.c b/bsp/rockchip/common/drivers/drv_spi.c
index 3562abffda..76e7268baf 100644
--- a/bsp/rockchip/common/drivers/drv_spi.c
+++ b/bsp/rockchip/common/drivers/drv_spi.c
@@ -39,7 +39,7 @@
 #include "dma.h"
 #include "hal_bsp.h"

-#define SPI_DEBUG 0
+#define SPI_DEBUG 2

 #if SPI_DEBUG
 #define spi_dbg(dev, fmt, ...) \
```

<!-- cn PDF p.14 -->

### 4.5 SPI転送モード {#45-spi-transfer-modes}

<!-- cn PDF p.14 -->

マスターモードは、次の条件が保持されるときに DMA を使用します。それ以外の場合は CPU 転送:

<!-- cn PDF p.14 -->

```text
spi->dma # 支持 DMA HAL_IS_CACHELINE_ALIGNED(pSPI->pRxBuffer) HAL_IS_CACHELINE_ALIGNED(pSPI->pTxBuffer) HAL_IS_CACHELINE_ALIGNED(pSPI->len) pSPI->len > HAL_SPI_DMA_SIZE_MIN # HAL_SPI_DMA_SIZE_MIN 默认值为 512
```

<!-- cn PDF p.14 -->

スレーブ固定長モード(デフォルト)は、次の条件下でDMAを使用します。そうしないとIRQ。 DMAはスレーブモードに推奨されます。より良いDMAバーストサイズの場合、転送長さを8バイトに揃えます。

<!-- cn PDF p.14 -->

```text
spi->dma # 支持 DMA HAL_IS_CACHELINE_ALIGNED(pSPI->pRxBuffer) HAL_IS_CACHELINE_ALIGNED(pSPI->pTxBuffer) HAL_IS_CACHELINE_ALIGNED(pSPI->len) pSPI->len > HAL_SPI_FIFO_LENGTH / 2 # HAL_SPI_FIFO_LENGTH 参考 “SPI 控制器特性”
```

<!-- cn PDF p.14 -->

フレキシブルな長さ(マクロ対応)はDMAのみをサポートし、以下の要件を満たす:

<!-- cn PDF p.14 -->

```text
spi->dma # 支持 DMA HAL_IS_CACHELINE_ALIGNED(pSPI->pRxBuffer) HAL_IS_CACHELINE_ALIGNED(pSPI->pTxBuffer) HAL_IS_CACHELINE_ALIGNED(pSPI->len) # HAL_SPI_DMA_SIZE_MIN 默认值为 512
```

<!-- cn PDF p.14 -->

### 4.6 読み込みサンプリング遅延設定 {#46-read-sampling-delay-configuration}

<!-- cn PDF p.14 -->

SPI IO は、通常の SPI モードが、RK SPI マスターの読み込みを防止する周辺出力遅延に一致しない場合があります。SPI がサンプリングクロックを遅延させるようにします。RSD (サンプル遅延を読み取ります) これらの特性があります。

<!-- cn PDF p.15 -->

構成可能な値: 0, 1, 2, 3. 遅延ユニット: 1 spi_clkサイクル, i.e. コントローラの動作クロック期間. チップ固有の値のためのSPIコントローラー特性を参照してください。.

{% endraw %}
