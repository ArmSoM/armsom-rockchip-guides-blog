---
title: 'Rockchip Vendor ストレージ: 完全なデータレイアウト、ID 定義、U-Boot/Linux API'
description: 'Rockchip Vendor Storage: 完全なデータレイアウト、ID定義、U-Boot/Linux API — Rev.08、SN、MAC、NVM、ioctl。'
translation_key: 097-rockchip-vendor-storage
slug: 097-rockchip-vendor-storage
lang: ja
date: '2026-10-22'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- ベンダーの貯蔵
- NVM
- Linux
- Uブート
excerpt: 'Rockchip Vendor Storage: 完全なデータレイアウト、ID定義、U-Boot/Linux API — Rev.08、SN、MAC、NVM、ioctl。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Vendor ストレージ: 完全なデータレイアウト、ID 定義、U-Boot/Linux API

この記事では、Appnote_rk_storage_0001、Rev.08、ページ4〜23に従います。 唯一の供給されたPDFは中国ディレクトリにありますが、その実際のボディは英語です。 英語は元の保存します。中国語、ロシア語、ドイツ語は完全に翻訳しています。 すべての4つの言語は、元の英語図とスクリーンショットを使用します。 別の中国語または英語のディレクトリPDFは提供されていません。 これはArmSoMプラットフォームリファレンスで、すべてのボードのサポートの証明ではありません。 ソースは、正確なSoC、ボード、SDK、カーネルのストレージ、またはABIGOSのアップグレード、および実際のバージョンを読み取り、または検証するものではありません。

> 警告:最終書き込み例は、0〜31バイトのID 1(SN)を上書きします。プロダクションデバイスで実行しないでください。最初にデバイス ID /プロビジョニングデータをバックアップします。 ソースタイプ、エラーマクロ、ファイルディスクリクタークリーンアップが不完全です。 認証された実行できません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinuxカーネル](https://github.com/rockchip-linux/kernel)・[EDITORIAL-NOTES](/docs/rockchip-vendor-storage/EDITORIAL-NOTES.md)

<!-- PDF p.4 -->

## 1 応用ノート 要約 {#1-application-note-summary}

SN、MAC、その他のベンダーデータを保存するための Vendor ストレージです。 フィーチャー:

- ユニークなIDアクセス
- 信頼性の高いデータ検証
- パワーロス回復
- PCから読みやすく、書き込み可能
- UBOOTから読みやすく、書き込み可能
- カーネルから読みやすく、書き込み可能
- Linux アプリケーションから読みやすく、書き込み可能

<!-- PDF p.5 -->

## 2 ベンダーストレージアーキテクチャ {#2-vendor-storage-architecture}

![ベンダーストレージアーキテクチャ — PDF p.5](/docs/rockchip-vendor-storage/assets/en-original-p005-figure-01.webp)

図は、PC → USB → UBOOT と Linux アプリケーション → IOCTL NODE を Vendor ストレージ API に接続します。ストレージ API は、EMMC、SPI NOR、NAND の低層を提供します。

<!-- PDF p.6 -->

## 3 データレイアウト {#3-data-layout}

### 3.1 SPI NORおよびEMMC {#31-spi-nor-and-emmc}

![SPI NORとEMMCのデータレイアウト — PDF p.6](/docs/rockchip-vendor-storage/assets/en-original-p006-figure-01.webp)

元の図は、各ベンダーブロック内のヘッダ/インデックス/データを展開します。 SPI NORラベルは、28K領域前の4Kを示し、拡張されたベンダーエリアの4Kブロックラベルを備えています。 EMMCラベルは、256K領域前に3.5Mを表示し、4つの64Kブロックに拡大しました。 これらのソースラベルを保ち、実際のブート/ストレージレイアウトに対するアプリビリティを検証してください。 図はユニバーサルパーティションコマンドではありません。

<!-- PDF p.7 -->

### 3.2 SPI の NAND/SLC の NAND {#32-spi-nand--slc-nand}

![MTDとFTL NANDのデータレイアウト — PDF p.7](/docs/rockchip-vendor-storage/assets/en-original-p007-figure-01.webp)

- MTD: ベンダーのストレージを有効にするために512KB以上の`vnvm`パーティションを定義します。 図は4Kブロックとヘッダー/インデックス/データが`vnvm`領域内の4Kブロックを示しています。
- FTL: 図は、SPI/SLC NAND(FTL)の予約エリアにある4Kブロックを4つ配置します。このシステム APIは、この予約エリアにアクセスできません。

<!-- PDF p.8 -->

### 3.3 レコードレイアウト {#33-record-layout}

| オフセット(B) | サイズ(B) | 名前 |
| --- | --- | --- |
| 0x0000 | 0x0004 | 値が 0x524B5644 です。 |
| 0x0004 | 0x0004 | バージョン、書き込み後の増加 |
| 0x0008 | 0x0002 | 次のインデックス |
| 0x000A | 0x0002 | アイテム合計 |
| 0x000C | 0x0002 | 自由なオフセット |
| 0x000E | 0x0002 | 自由サイズ |
| 0x0010 | 0x0002 | 項目0-&gt;id |
| 0x0012 | 0x0002 | 項目0-&gt;offset |
| 0x0014 | 0x0002 | 項目0-&gt;size |
| 0x0016 | 0x0002 | Item0-&gt;flag(転載) |
| 0x0018 | 0x0008 | アイテム1 |
| … | … | アイテム x |
| --- | --- | データ(EMMC:62KB、その他:3.5KBについて) |
| サイズ – 0x08 | 0x0004 | ハッシュ |
| サイズ – 0x04 | 0x0004 | Version2 は、バージョン2 と同じ値です。 |

<!-- PDF p.9 -->

## 4 ID 定義 {#4-id-definitions}

| ID | 機能 |
| --- | --- |
| 0 | 予約済み |
| 1 | SN |
| 2 | 無線通信のMAC |
| 3 | 日式 月 |
| 4 | BT MAC(BT MAC) |
| 5 | HDCP 1.4 HDMIの |
| 6 | HDCP 1.4 DPの |
| 7 | hdc 2.xの |
| 8 | DRMキー |
| 9 | プレイレディ・セット |
| 10 | 注意キー |
| 11 | プレイレディ・ロート・キー 0 |
| 12 | プレイレディ・ロート・キー 1 |
| 13 | HDCP 1.4 HDMIRXの特長 |
| 14 | センサーキャリブレーション |
| 15 | IMEI |
| 16 | LAN_RGMII_DL |
| 17 | EINK_VCOM_ID |
| 18 | FIRMWARE_VER_ID |
| 19 | HDCP_2X_RX_ID |
| 20 | HDCP_2X_HDMIRX_ID |
| 21 – 31 | 未来の使い心地を追求するRK |
| 32 - 65535 | ベンダーの使用 |

<!-- PDF p.10 -->

データは、64バイトのアライメントでNVMに保存されます。そのため、各項目には64バイトの最低割り当てがあります。1–64バイトの書き込みは64バイトを割り当てます。65–128バイトの書き込みは128バイトです。

<!-- PDF p.11 -->

## UBOOT の 5 API {#5-api-for-uboot}

`u-boot/board/rockchip/common/storage/storage.c`

### `vendor_storage_init` {#vendor_storage_init}

```c
int vendor_storage_init(void);
```

| フィールド | 説明 |
| --- | --- |
| 機能 | ベンダーストレージの初期化 |
| 入力 | なし |
| 戻る | 0: 初期化が成功しました。 他: 初期化が失敗しました |

### `vendor_storage_read` {#vendor_storage_read}

```c
int vendor_storage_read(u32 id, void *pbuf, u32 size);
```

| フィールド | 説明 |
| --- | --- |
| 機能 | IDによるベンダーのストレージを読み込む |
| 入力 | id: 項目 ID; pbuf: データバッファ; サイズ: 読み込むバイト数 |
| 戻る | -1: 読み込みが失敗しました。 他の: バイト数の読み込み |

<!-- PDF p.12 -->

### `vendor_storage_write` {#vendor_storage_write}

```c
int vendor_storage_write(u32 id, void *pbuf, u32 size);
```

| フィールド | 説明 |
| --- | --- |
| 機能 | ID によるベンダーのストレージを書く |
| 入力 | id: 項目 ID; pbuf: データバッファ; サイズ: バイト数 書き込み |
| 戻る | 0: 書き換えが成功しました。 他: 書き失敗しました |

<!-- PDF p.13 -->

## カーネルの6 API {#6-api-for-the-kernel}

`kernel/drivers/soc/rockchip/rk_vendor_storage.c`

`kernel/drivers/soc/rockchip/sdmmc_vendor_storage.c`

### `rk_vendor_read` {#rk_vendor_read}

```c
int rk_vendor_read(u32 id, void *pbuf, u32 size);
```

| フィールド | 説明 |
| --- | --- |
| 機能 | IDによるベンダーのストレージを読み込む |
| 入力 | id: 項目 ID; pbuf: データバッファ; サイズ: 読み込むバイト数 |
| 戻る | -1: 読み込みが失敗しました。 他の: バイト数の読み込み |

### `rk_vendor_write` {#rk_vendor_write}

```c
int rk_vendor_write(u32 id, void *pbuf, u32 size);
```

| フィールド | 説明 |
| --- | --- |
| 機能 | ID によるベンダーのストレージを書く |
| 入力 | id: 項目 ID; pbuf: データバッファ; サイズ: バイト数 書き込み |
| 戻る | 0: 書き換えが成功しました。 他: 書き失敗しました |

<!-- PDF p.14 -->

## 7 カーネルの構成 {#7-kernel-configuration}

### メイキングファイル {#makefile}

![オリジナルメイクファイル構成 — PDF p.14](/docs/rockchip-vendor-storage/assets/en-original-p014-figure-01.webp)

```makefile
#
# Rockchip soc drivers
#
obj-$(CONFIG_MMC_DW_ROCKCHIP) += sdmmc_vendor_storage.o
obj-$(CONFIG_ROCKCHIP_VENDOR_STORAGE) += rk_vendor_storage.o
```

### メニュー設定 {#menuconfig}

![オリジナルメニュー設定ヘルプ — PDF p.14](/docs/rockchip-vendor-storage/assets/en-original-p014-figure-02.webp)

```text
CONFIG_ROCKCHIP_VENDOR_STORAGE:

Say y here to enable vendor storage support.
Vendor storage is used for stored SN, MAC, BT ADDR etc.

Symbol: ROCKCHIP_VENDOR_STORAGE [=y]
Type  : boolean
Prompt: Rockchip vendor storage support
  Location:
    -> Device Drivers
      -> SOC (System On Chip) specific Drivers
  Defined at drivers/soc/rockchip/Kconfig:6
  Depends on: ARCH_ROCKCHIP [=y] || COMPILE_TEST
```

SN、MAC、BT ADDR、類似データに対するベンダーストレージのサポートを有効にするには、`y`を選択します。 元のスクリーンショットは、デバイスドライバ→ SOC(システムオンチップ)固有のドライバーの下でのブールオプション(`[=y]`)が有効になっているシンボルを示しています。 依存性は`ARCH_ROCKCHIP [=y] || COMPILE_TEST`です。 定義は`drivers/soc/rockchip/Kconfig:6`です。

<!-- PDF p.15 -->

## 8 PCのデモツール {#8-pc-demo-tool}

**1.********SN**オプションを選択し、SN値を入力し、**ENTER**を押して、SN項目を書き込みリクエストリストに追加します。 例では、`123SN`を使用します。スクリーンショットの状態は`Not found rockusb`です。

![SN をリクエストリストに追加 — PDF p.15](/docs/rockchip-vendor-storage/assets/en-original-p015-figure-01.webp)

<!-- PDF p.16 -->

**2.**プレス**Burning** は、データがベンダーストレージに書き込むようにします。 ソースは、`Burning OK.` と `Found one loader` を示しています。

![原本で作業結果を記述 — PDF p.16](/docs/rockchip-vendor-storage/assets/en-original-p016-figure-01.webp)

<!-- PDF p.17 -->

**3.** 選択**SN** ベンダーのストレージからデータを読み込むために**Read**を押します。例は、`123SN`、`Reading OK.`、`Found one loader`を示しています。

![オリジナルで作業結果を読み込み — PDF p.17](/docs/rockchip-vendor-storage/assets/en-original-p017-figure-01.webp)

<!-- PDF p.18 -->

## 9 PCツールソースコード {#9-pc-tool-source-code}

![オリジナルPCプロジェクトファイルリスト — PDF p.18](/docs/rockchip-vendor-storage/assets/en-original-p018-figure-01.webp)

ソースは、これらのソースファイルのコンテンツではなく、プロジェクトディレクトリのスクリーンショットを提供します。 下のtruncated名はtuncatedのままであり、隠されているサフィックスは再構築されていません。

```text
cmLib/
colorEdit/
FontStatic/
grid/
res/
upgradeLib/
ProvisioningTool.aps
ProvisioningTool.cpp
ProvisioningTool.h
ProvisioningTool.rc
ProvisioningTool.vcproj
ProvisioningTool.vcproj.HP-INPRC6N...
ProvisioningToolDlg.cpp
ProvisioningToolDlg.h
ReadMe.txt
resource.h
stdafx.cpp
stdafx.h
targetver.h
```

<!-- PDF p.19 -->

## 10 PCツール:データを読みます {#10-pc-tool-read-data}

```c
/*----------------------------------------------------------------------
Name   : RK_ReadProvisioningData
Desc   : Read provisioning data by id
Params : (IN)nID                    id
         (OUT)pDataBuffer:          buffer to save data, malloc by caller
         (IN|OUT)nBufferSize:       in = size of buffer,out = actual data size
         (IN)dwLayer:               device layer
Return : TRUE:  SUCCESSED
         FALSE: FAILED
----------------------------------------------------------------------*/
BOOL RK_ReadProvisioningData(USHORT nID,PBYTE pDataBuffer,USHORT &nBufferSize,DWORD dwLayer=0);
```

ID によるプロビジョニングデータを読みます。 `pDataBuffer` は、呼び出し側が割り当てられます。 `nBufferSize` は、入力と実際のデータサイズにバッファサイズを供給します。 `dwLayer` は、デバイスレイヤーとデフォルトを 0 にします。 `TRUE` を成功に返し、 `FALSE` は失敗時に失敗します。

<!-- PDF p.20 -->

## 11 PCツール:データ書き込み {#11-pc-tool-write-data}

```c
/*----------------------------------------------------------------------
Name   : RK_WriteProvisioningData
Desc   : Write provisioning data by id
Params : (IN)nID                    id
         (IN)pDataBuffer:           buffer to save data, malloc by caller
         (IN)nBufferSize:           size of buffer
         (IN)dwLayer:               device layer
Return : TRUE:  SUCCESSED
         FALSE: FAILED
----------------------------------------------------------------------*/
BOOL RK_WriteProvisioningData(USHORT nID,PBYTE pDataBuffer,USHORT nBufferSize,DWORD dwLayer=0);
```

ID でプロビジョニングデータを記述します。発信者は `pDataBuffer` を割り当てます; `nBufferSize` は入力バッファサイズです。 `dwLayer` はデバイスレイヤー、デフォルト 0 です。 成功に `TRUE` を返す、失敗の `FALSE`。

<!-- PDF p.21 -->

## 12 Linuxのデモコード {#12-linux-demo-code}

```c
#include <fcntl.h>
#include <sys/ioctl.h>

typedef unsigned short uint16;
typedef unsigned long uint32;
typedef unsigned char uint8;

#define VENDOR_REQ_TAG 0x56524551
#define VENDOR_READ_IO _IOW('v', 0x01, unsigned int)
#define VENDOR_WRITE_IO _IOW('v', 0x02, unsigned int)
#define VENDOR_SN_ID 1
#define VENDOR_WIFI_MAC_ID 2
#define VENDOR_LAN_MAC_ID 3
#define VENDOR_BLUETOOTH_ID 4

struct rk_vendor_req {
    u32 tag;
    u16 id;
    u16 len;
    u8 data[1];
};
```

<!-- PDF p.22 -->

### 12.1 読書テスト {#121-read-test}

```c
int vendor_storage_read_test(void)
{
    uint32 i;
    int ret ;
    uint8 p_buf[2048]; /* malloc req buffer or used extern buffer */
    struct rk_vendor_req *req;

    req = (struct rk_vendor_req *)p_buf;
    int sys_fd = open("/dev/vendor_storage",O_RDWR,0);
    if(sys_fd < 0){
        ERROR("vendor_storage open fail\n");
        return -1;
    }

    req->tag = VENDOR_REQ_TAG;
    req->id = VENDOR_SN_ID;
    req->len = 512; /* max read length to read*/
    ret = ioctl(sys_fd, VENDOR_READ_IO, req);
    /* return req->len is the real data length stored in the NV-storage */
    if(ret){
        ERROR("vendor read error\n");
        return -1;
    }
    return 0;
}
```

<!-- PDF p.23 -->

### 12.2 試験を書く {#122-write-test}

```c
int vendor_storage_write_test(void)
{
    uint32 i;
    int ret ;
    uint8 p_buf[2048]; /* malloc req buffer or used extern buffer */
    struct rk_vendor_req *req;

    req = (struct rk_vendor_req *)p_buf;
    int sys_fd = open("/dev/vendor_storage",O_RDWR,0);
    if(sys_fd < 0){
        ERROR("vendor_storage open fail\n");
        return -1;
    }
    req->tag = VENDOR_REQ_TAG;
    req->id = VENDOR_SN_ID;
    req->len = 32; /* data len */
    for (i = 0; i < 32; i++)
        req->data[i] = i;
    rknand_print_hex_data("vendor write:", (uint32*)req, req->len + 8);
    ret = ioctl(sys_fd, VENDOR_WRITE_IO, req);
    if(ret){
        ERROR("vendor write error\n");
        return -1;
    }
    return 0;
}
```

{% endraw %}
