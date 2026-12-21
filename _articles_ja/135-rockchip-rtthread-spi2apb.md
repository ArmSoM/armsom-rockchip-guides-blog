---
title: Rockchip RTスレッド SPI2APB 開発者ガイド
description: Rockchip RTスレッド SPI2APB 開発者ガイド — V1.2.0
excerpt: Rockchip RTスレッド SPI2APB 開発者ガイド — V1.2.0
translation_key: 135-rockchip-rtthread-spi2apb
slug: 135-rockchip-rtthread-spi2apb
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

RK-KF-YF-498 · V1.2.0

[ArmSoM Docs](https://docs.armsom.org/)・[RT-Thread](https://github.com/RT-Thread/rt-thread)

<!-- cn PDF p.4 -->

## 1. . 導入事例 {#1-introduction}

<!-- cn PDF p.4 -->

### 1.1 重要なノート {#11-important-notes}

<!-- cn PDF p.4 -->

SPI2APBは、この余分プロトコルなしでより一般的なRK SPIとは異なり、標準SPI上のRK独自のプロトコルをオーバーレイします。 回路図を見直した場合に、この区別を考慮に入れます。

<!-- cn PDF p.4 -->

### 1.2 コントローラーの特徴 {#12-controller-features}

<!-- cn PDF p.4 -->

SPI モード 0/2 (モード 0 推奨)、8 ビット転送と中断をサポート。内部コントローラーのレジスタを読み込み/書き込みます。LSB/MSB および Little Endian/Big Endian は構成可能です。単純化転送とスレーブモードのみがサポートされています。SPI マスターは SPI2APB に従ってデータを送信する必要があります。基本的なプロトコル: `<CMD-32bits> [ADDR-32bits] [DUMMY-32bits] [READ_BEGING-32bits] [DATA]`. 特定のプロトコルは続きます。

<!-- cn PDF p.4 -->

| 操作 | プロトコル | CMD-32bits リトルエンディアン |
| --- | --- | --- |
| データの読み出し | データの読み込み | &lt;0x00000077&gt; &lt; アドDR &gt; &lt; ドミ &gt; &lt;READ_BEGING&gt; &lt; コンテンツ &gt; |
| データを書き込み | データ書き込み | &lt;0x00000011&gt; &lt; アドDR &gt; &lt; コンテンツ &gt; |
| 内部の REG0 を書く | msg reg0 を書く | &lt;0x00010011&gt; &lt; データシート(DATA-32bit) &gt; |
| 内部のREG1を書き、制動機の中断して下さい | msg reg1 を書く | &lt;0x00020011&gt; &lt; データシート(DATA-32bit) &gt; |
| 前の転送状況 | クエリ状態 | &lt; 普通 1x000000ff &gt; &lt; データシート(DATA-32bit) &gt; |
| 内部の REG2 を読みます | msg reg2 をクエリする | &lt; 日报社(732) &gt; &lt; データシート(DATA-32bit) &gt; |

<!-- cn PDF p.4 -->

[ADDR-32bits] は、通常、SRAM/DRAM をサポートする SPI2APB 対応メモリアドレスです。 [DUMMY-32bits] は制限されず 0 になる場合があります。 [READ_BEGING-32bits] は 0x000000AA です。 クエリのステートリターン値は TRM SPI2APB の章で「登録情報」を参照してください。

<!-- cn PDF p.5 -->

### 1.3 インターフェイス特性 {#13-interface-characteristics}

<!-- cn PDF p.5 -->

| SoC | 最高率 |
| --- | --- |
| RK2118 | 50MHz |

<!-- cn PDF p.5 -->

最大のレートは理論的です。ルーティングとPCBの品質は、測定しなければならない実際の結果に影響を与えます。

<!-- cn PDF p.5 -->

## 2. . ソフトバンク {#2-software}

<!-- cn PDF p.5 -->

### 2.1 ソースパス {#21-source-paths}

<!-- cn PDF p.5 -->

フレームワークコード:

<!-- cn PDF p.5 -->

```text
components/drivers/include/drivers/spi.h
components/drivers/spi/spi_core.c
components/drivers/spi/spi_dev.c
```

<!-- cn PDF p.5 -->

ドライバーの適応の層:

<!-- cn PDF p.5 -->

```text
bsp/rockchip/common/drivers/drv_spi2apb.c
bsp/rockchip/common/hal/lib/hal/src/hal_spi2apb.c
```

<!-- cn PDF p.5 -->

コマンドをテストします。このドライバに従うアプリケーションがあります。

<!-- cn PDF p.5 -->

```text
bsp/rockchip-common/tests/spi2apb_test.c
```

<!-- cn PDF p.5 -->

### 2.2 構成 {#22-configuration}

<!-- cn PDF p.5 -->

名称に SPI2APB が含まれているオプションを有効にします。

<!-- cn PDF p.5 -->

```text
RT-Thread bsp drivers  --->
    RT-Thread rockchip "project" drivers  --->
        [*] Enable SPI
        [*]   Enable SPI0 (SPI2APB)
        [ ]   Enable SPI1
        [ ]   Enable SPI2
```

<!-- cn PDF p.5 -->

ボードレベルのiomuxを設定します。

<!-- cn PDF p.6 -->

### 2.3 利用設定 {#23-usage-configuration}

<!-- cn PDF p.6 -->

デフォルト:LSB、リトルエンディアン。 drv_spi2apb.c の事例変更:

<!-- cn PDF p.6 -->

```text
diff --git a/bsp/rockchip/common/drivers/drv_spi2apb.c b/bsp/rockchip/common/drivers/drv_spi2apb.c
index 15045270fe..ef055d8d03 100644
--- a/bsp/rockchip/common/drivers/drv_spi2apb.c
+++ b/bsp/rockchip/common/drivers/drv_spi2apb.c
@@ -45,7 +45,7 @@ struct rockchip_spi2apb

 static struct rockchip_spi2apb rk_spi2apb =
 {
-    .device.config.mode = (SPI2APB_LITTLE_ENDIAN | SPI2APB_LSB),
+    .device.config.mode = (SPI2APB_LITTLE_ENDIAN | SPI2APB_MSB),
     .device.config.clock_polarity = SPI2APB_TXCP_INVERT,
     .base = SPI2APB,
     .irq = SPISLV0_IRQn,
```

<!-- cn PDF p.6 -->

LSB/MSB の変更のみが推奨されます。他のデフォルト値を保持します。

<!-- cn PDF p.6 -->

## 3. . 試験・試験 {#3-testing}

<!-- cn PDF p.6 -->

### 3.1 構成 {#31-configuration}

<!-- cn PDF p.6 -->

```text
RT-Thread bsp test case  --->
    [*] RT-Thread Common Test case  --->
        [*] Enable BSP Common TEST
        [*]  Enable BSP Common SPI2APB TEST
```

<!-- cn PDF p.6 -->

### 3.2 テストコマンド {#32-test-commands}

<!-- cn PDF p.6 -->

```text
spi2apb_test config spi2apb 1 2         # <mode> <polarity>
spi2apb_test cb spi2apb                 # 注册 SPI2APB->REG1 中断回调
spi2apb_test read spi2apb 0             # 读取 SPI2APB->REG0 信息，建议调试方式，先主 设备端参考 'write msg reg0' 协议写，后从设备端执行该命令读
spi2apb_test read spi2apb 1             # 读取 SPI2APB->REG1 信息，建议调试方式，先主 端参考 'write msg reg1' 协议写，后从端执行该命令读
spi2apb_test query spi2apb              # 读取 SPI2APB->SR 信息
spi2apb_test write spi2apb 0x12345678   # 写入 SPI2APB->REG2 信息，建议调试方式，先从 端执行该命令，后主端参考 'query msg reg2' 协议读
```

<!-- cn PDF p.7 -->

マスター = SPI マスター; スレーブ = RK SPI2APB スレーブ。 構成可能モード: bit0 0-LSB/1-MSB; bit1 0-LittleEndian/1-BigEndian。 構成可能偏光のみデバッグのためです。 実際の使用で TX を変換/RX ノーマルのままにしてください。 極性 =

<!-- cn PDF p.7 -->

2. bit0: 0-RX ノーマル、1-RX 反転。ビット1: 0-TX ノーマル、1-TX 反転。

<!-- cn PDF p.7 -->

## 4. . アプリケーション統合 {#4-application-integration}

<!-- cn PDF p.7 -->

両者は、SPI2APB に従ってデータフローと制御情報を実装しなければなりません。マスターサイドのアプリケーションコードとドライバは RK 参照コードから開発されるかもしれません。元の SPI 開発材料 — FAE プロジェクト — Rockchip Redmine (rock-chips.com) によって引用されたソースの場所。

<!-- cn PDF p.7 -->

### 4.1 基本アーキテクチャ {#41-basic-architecture}

<!-- cn PDF p.7 -->

![中国のソース図(p.7)](/assets/localized/figures/en/06a9e66879ea264e7f54.webp)

*中国語のソース図(p.7)*

図 API/シーケンス トランスクリプション(元の識別子と番号付け;実行可能コードではない)

```text
spidev_rkspi2apb_app -> spidev_rkspi2apb.c -> SPI driver -> spi master
spi2apb_test.c <-> SPI2APB RTOS driver -> SPI2APB IP -> spi2apb slave
SPI2APB IP -> SRAM
```

<!-- cn PDF p.7 -->

例:RV1106 SPI マスターが RK2118 SPI2APB に接続しました。 ソースコンポーネント:

<!-- cn PDF p.8 -->

| レイヤー | マスター (Linux 5.10) | スレーブ(HAL + RTOS) |
| --- | --- | --- |
| 応用分野 | spidev_rkspi2apb_app: ioctl/read/write | test_spi2apb.c: REG(ジークック) |
| カーネルドライバ | spidev_rkspi2apb.c: SPI2APB ioctl/read/write |  |
| コントローラーのドライバー | spi-rockchip.c | drv_spi2apb.c hal_spi2apb.c |
| コントローラー | spiマスター | spi2apb スレーブ |

<!-- cn PDF p.8 -->

spidev_rkspi2apb.c の ioctl インターフェイス:

<!-- cn PDF p.8 -->

```text
#define SPIDEV_RKSPI2APB_GET_DEV_STATE      _IOR(SPIDEV_RKSPI2APB_BASE, 0, __u32)
/* 参考 'query msg reg2' 协议 */
#define SPIDEV_RKSPI2APB_SET_DST_ADDR       _IOW(SPIDEV_RKSPI2APB_BASE, 1, __u32)
/* 设置传输的目标内存地址，指向从设备端内存地址 */
#define SPIDEV_RKSPI2APB_SEND_MSG       _IOW(SPIDEV_RKSPI2APB_BASE, 2, __u32) /* 参考 'write msg reg0' 协议 */
#define SPIDEV_RKSPI2APB_INT_REQ        _IOW(SPIDEV_RKSPI2APB_BASE, 3, __u32) /* 参考 'write msg reg1' 协议 */
```

<!-- cn PDF p.8 -->

spidev_rkspi2apbc.c(ソースのスペル):で読み書きする

<!-- cn PDF p.8 -->

```text
write(spidev_fd, buffer_w, size); /* 参考 'write data' 协议，addr 由 ioctl SPIDEV_RKSPI2APB_SET_DST_ADDR 设定 */
read(spidev_fd, buffer_r, size); /* 参考 'read data' 协议，addr 由 ioctl SPIDEV_RKSPI2APB_SET_DST_ADDR 设定 */
```

<!-- cn PDF p.8 -->

ターゲットアドレスの合意:プリセットが推奨されます。 既知のSRAMアドレスをスレーブに予約します。 マスターに ioctl SPIDEV_RKSPI2APB_SET_DST_ADDRで設定します。 RT-Threadは、一般的に、リンク元のスクリプトで__spi2apb_buffer_start____を通してメモリを予約します。 または、スレーブ上でSRAMを割り当て、以下の順序でマスターにアドレスを送信するためのカスタム交換を実行します。

<!-- cn PDF p.9 -->

![中国のソース図(p.9)](/docs/rockchip-rtthread-spi2apb/assets/cn-p009-figure-01.webp)

*中国語のソース図(p.9)*

図 API/シーケンス トランスクリプション(元の識別子と番号付け;実行可能コードではない)

```text
SPI Master APP -> ioctl SPIDEV_RKSPI2APB_INT_REQ -> SPI master
SPI master -> write reg1 -> SPI2APB slave -> interrupt call back -> SPI2APB APP
SPI2APB APP -> write address info to reg2 -> SPI2APB slave
SPI Master APP -> ioctl SPIDEV_RKSPI2APB_GET_DEV_STATE -> read reg2
```

<!-- cn PDF p.9 -->

### 4.2 Flash オブジェクトサービス {#42-flash-object-service}

<!-- cn PDF p.9 -->

Flash Object は spi/spi2apb を経由してリクエストを転送します。SPI マスターは、SPI2APB スレーブに SPI NOR を読み込み/書き込みできます。

<!-- cn PDF p.9 -->

#### 4.2.1 基本的なアーキテクチャ {#421-basic-architecture}

<!-- cn PDF p.9 -->

![中国のソース図(p.9)](/assets/localized/figures/en/9d506de7ee965d31eb66.webp)

*中国語のソース図(p.9)*

図 API/シーケンス トランスクリプション(元の識別子と番号付け;実行可能コードではない)

```text
spi2apb_flash_obj_mst.c -> drv_spi.c -> spi master
spi2apb_test.c -> SRAM_SPI2APB_BASE
spi2apb slave <-> SRAM_SPI2APB_BASE <-> spinor
```

<!-- cn PDF p.9 -->

NORフラッシュはシーケンスを読みました:

<!-- cn PDF p.10 -->

![中国のソース図(p.10)](/docs/rockchip-rtthread-spi2apb/assets/cn-p010-figure-01.webp)

*中国語のソース図(p.10)*

図 API/シーケンス トランスクリプション(元の識別子と番号付け;実行可能コードではない)

```text
1. cmd (CMD_READ)
2. write reg1
3. set reg2 (SLAVE_BUSY)
4. rt_mtd_nor_read
5. set reg (SLAVE_SUCCESS)
6. wait status (SLAVE_SUCCESS)
7. read data
8. read data
```

<!-- cn PDF p.10 -->

NORフラッシュ書き込みシーケンス:

<!-- cn PDF p.10 -->

![中国のソース図(p.10)](/docs/rockchip-rtthread-spi2apb/assets/cn-p010-figure-02.webp)

*中国語のソース図(p.10)*

図 API/シーケンス トランスクリプション(元の識別子と番号付け;実行可能コードではない)

```text
1. write data
2. write data
3. cmd (CMD_PROG)
4. write reg1
5. set reg2 (SLAVE_BUSY)
6. rt_mtd_nor_erase/write
6. set reg (SLAVE_SUCCESS)
7. wait status (SLAVE_SUCCESS)
```

<!-- cn PDF p.10 -->

#### 4.2.2 インターフェイス {#422-interfaces}

<!-- cn PDF p.10 -->

flash_objのマスター インターフェイス:

<!-- cn PDF p.10 -->

```text
rt_err_t spi2apb_flash_obj_mst_init(struct rt_spi_device *spi_device);
/**
  * @brief  Write sector from remote spinor device.
  * @param  sec: pointer to spinor 4KB sector offset.
  * @param  buffer: data buffer.
  * @return rt_err_t
  */
rt_err_t spi2apb_flash_obj_mst_write_sector(rt_uint32_t sec, void *buffer);
/**
  * @brief  Read sector from remote spinor device.
  * @param  sec: pointer to spinor 4KB sector offset.
  * @param  buffer: data buffer.
  * @return rt_err_t
  */
rt_err_t spi2apb_flash_obj_mst_read_sector(rt_uint32_t sec, void *buffer);
```

<!-- cn PDF p.10 -->

flash_objのマスターSPI2APBのラッパー インターフェイス:

<!-- cn PDF p.10 -->

```text
/**
  * @brief  Write data to remote sram by spi2apb interface.
  * @param  addr: pointer to remote sram address.
  * @param  buffer: data buffer.
  * @param  size: data size.
  * @param  trigger: if valid write spi2apb reg1 to trigger a interrupt.
  * @return rt_err_t
  */
static rt_err_t spi2apb_flash_obj_mst_spi2apb_progsram(uint32_t addr, uint8_t
*buffer, uint32_t size, uint32_t trigger);
/**
  * @brief  Read data from remote sram by spi2apb interface.
  * @param  addr: pointer to remote sram address.
  * @param  buffer: data buffer.
  * @param  size: data size.
  * @param  trigger: if valid write spi2apb reg1 to trigger a interrupt.
  * @return rt_err_t
  */
static rt_err_t spi2apb_flash_obj_mst_spi2apb_readsram(uint32_t addr, uint8_t
*buffer, uint32_t size, uint32_t trigger);
/**
  * @brief  Write msg reg in spi2apb.
  * @param  index: reg index.
  * @param  val: reg value.
  * @param  status: if valid check write success.
  * @return rt_err_t
  */
static rt_err_t spi2apb_flash_obj_mst_spi2apb_writemsg(uint8_t index, uint32_t
value, bool status);
/**
  * @brief  Query msg reg2 in spi2apb.
  * @return rt_err_t
  */
static uint32_t spi2apb_flash_obj_mst_spi2apb_querymsg(void);
/**
  * @brief  Query state abort last transmission.
  * @return uint32_t status.
  */
static uint32_t spi2apb_flash_obj_mst_spi2apb_querystatus(void);
```

<!-- cn PDF p.11 -->

flash_objのスレーブ インターフェイス:

<!-- cn PDF p.11 -->

```text
rt_err_t spi_test_spi2apb_flash_obj_init(void);
static void spi_test_spi2apb_flash_obj_work(struct rt_work *work, void
*work_data);
rt_err_t spi_test_spi2apb_flash_obj_write(rt_uint8_t index, rt_uint16_t addr,
void *buffer);
rt_err_t spi_test_spi2apb_flash_obj_read(rt_uint8_t index, rt_uint16_t addr, void
*buffer);
rt_err_t spi_test_spi2apb_flash_obj_set_status(rt_uint8_t index, rt_uint8_t
status);
```

<!-- cn PDF p.11 -->

初期化後、SPI2APB割込みコールバックを登録します。reg1のボトムハーフワークキューパーゼトランザクションは、スピラー読み取り/書き込みを実行し、ステートマシンの状態ビットを設定します。

<!-- cn PDF p.12 -->

#### 4.2.3 フラッシュ obj の設定 {#423-flash-obj-configuration}

<!-- cn PDF p.12 -->

```text
CONFIG_RT_USING_COMMON_TEST_SPI2APB_FLASH_OBJ = y
```

<!-- cn PDF p.12 -->

#### 4.2.4 フラッシュ obj テストコマンド {#424-flash-obj-test-commands}

<!-- cn PDF p.12 -->

flash_obj スレーブコマンド:

<!-- cn PDF p.12 -->

```text
spi2apb_test flash_obj spi2apb
```

<!-- cn PDF p.12 -->

flash_objのマスターの命令:

<!-- cn PDF p.12 -->

```text
1. spi2apb_flash_obj_mst spi2apb_progsram <spi_dev> <size>
2. spi2apb_flash_obj_mst spi2apb_readsram <spi_dev> <size>
3. spi2apb_flash_obj_mst spi2apb_writemsg <spi_dev> <reg> <val>
4. spi2apb_flash_obj_mst spi2apb_querymsg <spi_dev>
5. spi2apb_flash_obj_mst write_sector <spi_dev> <sector> <val> <loops>
6. spi2apb_flash_obj_mst read_sector <spi_dev> <sector> <loops>
7. spi2apb_flash_obj_mst stress <spi_dev> <sector> <n_sec>
like:
        spi2apb_flash_obj_mst spi2apb_progsram spi1_0 32
        spi2apb_flash_obj_mst spi2apb_readsram spi1_0 32
        spi2apb_flash_obj_mst spi2apb_writemsg spi1_0 1 55
        spi2apb_flash_obj_mst spi2apb_querymsg spi1_0
        spi2apb_flash_obj_mst write_sector spi1_0 512 1 10
        spi2apb_flash_obj_mst read_sector spi1_0 512 10
        spi2apb_flash_obj_mst stress spi1_0 512 32
```

<!-- cn PDF p.12 -->

spi2apb_progsramは、SPI2APBの書き込みデータを使用します。 書き込み後、msg reg1はSPI2APBの中断をトリガーします。 spi2apb_readsramは、読み取りデータを使用しており、reg2の状態SPI2APB_FLASH_OBJ_CMD_READ_SRAM_READYを最初に待ちます。 spi2apb_writemsgは、書き込みmsg reg0/1を使用しています。 spi2apb_querymsgは、読み出しmsg reg2を使用します。 write_sectorはNORフラッシュを書きます。 read_sectorはNORフラッシュを読みました。 ストレスは、ストレステストのバックを書いています。 3つすべては4KBの部門ユニットを使用します。

<!-- cn PDF p.12 -->

## 5. .. トラブルシューティング {#5-troubleshooting}

<!-- cn PDF p.12 -->

### 5.1 SPI2APBの移動の失敗 {#51-spi2apb-transfer-failure}

<!-- cn PDF p.12 -->

続いて “Testing”, SPI モード 0, lsb, リトルエンドアンを設定し、コールバックを登録します。

<!-- cn PDF p.13 -->

```text
spi2apb_test config spi2apb 1 2
spi2apb_test cb spi2apb
```

<!-- cn PDF p.13 -->

マスターは、データ転送プロトコルに従う必要があります。 まず、SPI2APB割込みをトリガーするためにreg1を書きます。 一般的な地面、有効なマスターcsn /クロックをoscilloscope、スレーブ配線および未人口0Ω抵抗でチェックします。
誤った受信したデータの場合、速度を削減します。LSB/MSB または endianness の不一致をチェックしてください。一部のデータのみが有効で、パターンはキャッシュラインのサイズと相関している場合、スレーブはおそらくデータアクセスの周りのキャッシュ一貫性操作を省略します。書き込み転送前に、読み込みの転送とフラッシュ後に通常無効にしてください。読み取りバッファがクリアされたり、事前に書き込まれた場合、あまりにも転送する前にフラッシュします。


## ソースからの技術的なリンク {#technical-links-from-the-source}

- [PDF参照1](https://redmine.rock-chips.com/documents/125)

{% endraw %}
