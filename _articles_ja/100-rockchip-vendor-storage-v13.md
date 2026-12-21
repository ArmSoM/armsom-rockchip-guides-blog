---
title: 'Rockchip Vendor Storage V1.3.0: 完全なレイアウト、ID、U-Boot/Linux/Android API'
description: 'Rockchip Vendor Storage V1.3.0: 完全なレイアウト、ID、U-Boot/Linux/Android API — RK-KF-YF-C35、カーネル 4.19/5.10/6.1、GKI、SN、MAC。'
translation_key: 100-rockchip-vendor-storage-v13
slug: 100-rockchip-vendor-storage-v13
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- ベンダーの貯蔵
- GKI
- Linux
- アンドロイド
excerpt: 'Rockchip Vendor Storage V1.3.0: 完全なレイアウト、ID、U-Boot/Linux/Android API — RK-KF-YF-C35、カーネル 4.19/5.10/6.1、GKI、SN、MAC。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Vendor Storage V1.3.0: 完全なレイアウト、ID、U-Boot/Linux/Android API

本記事では、RK-KF-YF-C35 V1.3.0(英語PDF,5–18ページ)の完全技術体を維持しています。 中国語、ロシア語、ドイツ語のみがフル翻訳で、英語のオリジナル数字は4言語すべて使用しています。 これは、記事097で古いRev.08ノートとは異なります。レイアウト、ID、GKI/Androidインターフェイスは異なります。 ソース名 RockChip カーネル 4.19、 5.10、6.1、特定の ArmSoM ボードや SDK/BSP リリースではなく。 これは、ユニバーサルサポート認証ではなく、プラットフォームリファレンスです。実際のボードSOC、ストレージバックエンド、予約調整レイアウト、カーネルABI/モジュール構成、Androidブランチ、SDK/BSPを確認します。 ハードウェアの読み込み/書き込みや電源ロスのテストは行いません。

> 安全とソースの曖昧さ: 例は、ID 1 (SN) をバイト 0–31 で上書きします。 プロダクションデバイス上で実行しないでください。 アイデンティティ/プロビジョニングデータを最初にバックアップします。 ID 1063 には、スーパー解像度機能ラベルが搭載されていますが、MEMC 説明; ID 76 は、1076 がマップが返すが「オフラインキー予約フィールド」と言います。 どちらも保存され、推測されていません。 ID 61 は、Super-Resolution 予約と HDCP2.x RKIV を組み合わせています。ID の割り当てを記事 097/099 から置換しないでください。GKI モジュールの文は文法的に不明です。実際の BSP 用に ram_vendor_storage.ko がどのように構築・ロードされているかを確認します。コードはソースのスペル、種類、不完全なエラー/クリーンアップ定義を保持します。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinuxカーネル](https://github.com/rockchip-linux/kernel)・[EDITORIAL-NOTES](/docs/rockchip-vendor-storage-v13/EDITORIAL-NOTES.md)

<!-- English PDF p.5 -->

## 1. . 応用ノート 概要 {#1-application-note-summary}

<!-- English PDF p.5 -->

Vendorの貯蔵はSN、MACおよび他のベンダーデータを貯えるように設計されています。

フィーチャー:

- ユニークなIDアクセス
- 信頼性の高いデータ検証
- 電源失われた回復
- PC用書き込み可能で読みやすく
- UBOOTの書き込み可能で読みやすく
- カーネルの書き込み可能で読みやすい
- Linux アプリケーションで書き込み可能

<!-- English PDF p.5 -->

## 2. . ベンダーストレージアーキテクチャ {#2-vendor-storage-architecture}

<!-- English PDF p.5 -->

![2. . ベンダーストレージアーキテクチャ:元の英語図、ページ5](/docs/rockchip-vendor-storage-v13/assets/en-p005-figure-01.webp)

*2. (※) ベンダーストレージアーキテクチャ:元の英語図、ページ5 -

<!-- English PDF p.6 -->

## 3. . データレイアウト {#3-data-layout}

<!-- English PDF p.6 -->

### 3.1 SPI NORデータレイアウト {#31-spi-nor-data-layout}

<!-- English PDF p.6 -->

![3.1 SPI NORデータレイアウト: オリジナルの英語図, ページ 6](/docs/rockchip-vendor-storage-v13/assets/en-p006-figure-01.webp)

*3.1 SPI NORデータレイアウト: オリジナル英語図、ページ 6*

<!-- English PDF p.6 -->

### 3.2 未加工NANDおよびSPI NANDのデータレイアウト {#32-raw-nand-and-spi-nand-data-layout}

<!-- English PDF p.6 -->

![3.2 未加工NANDおよびSPI NANDのデータレイアウト:元の英語図、ページ6](/docs/rockchip-vendor-storage-v13/assets/en-p006-figure-02.webp)

*3.2 未加工NANDおよびSPI NANDのデータレイアウト:元の英語図、ページ6*

<!-- English PDF p.7 -->

### 3.3 EMMCのデータレイアウト {#33-emmc-data-layout}

<!-- English PDF p.7 -->

![3.3 EMMCデータレイアウト:元の英語図、ページ7](/docs/rockchip-vendor-storage-v13/assets/en-p007-figure-01.webp)

*3.3 EMMCデータレイアウト:オリジナル英語図、ページ7*

<!-- English PDF p.7 -->

### 3.4 データ構造 {#34-data-structure}

<!-- English PDF p.7 -->

![3.4 データ構造:元の英語図、ページ7](/docs/rockchip-vendor-storage-v13/assets/en-p007-figure-02.webp)

*3.4 データの構成:元の英語図、ページ7*

| オフセット(B) | サイズ(B) | 名前 |
| --- | --- | --- |
| 0x0000 | 0x0004 | 値が 0x524B5644 です。 |
| 0x0004 | 0x0004 | バージョン、書き込み後の増加 |
| 0x0008 | 0x0002 | 次のインデックス |
| 0x000A | 0x0002 | アイテム合計 |
| 0x000C | 0x0002 | 自由なオフセット |
| 0x000E | 0x0002 | 自由サイズ |
| 0x0010 | 0x0002 | アイテム0->id |
| 0x0012 | 0x0002 | 項目0->オフセット |
| 0x0014 | 0x0002 | 項目0->size |
| 0x0016 | 0x0002 | Item0->flag(反転) |
| 0x0018 | 0x0008 | アイテム1 |
| ... | ... | アイテム x |
| --- | --- | コンテンツ |
| サイズ – 0x08 | 0x0004 | ハッシュ |
| サイズ – 0x04 | 0x0004 | Version2 は、バージョン2 と同じ値です。 |

<!-- English PDF p.8 -->

### 3.5 ID 定義 {#35-id-define}

<!-- English PDF p.8 -->

| ID | 機能 | 説明 |
| --- | --- | --- |
| 1 | SN | シリアル番号 |
| 2 | 無線通信のMAC | WIFI MACアドレス |
| 3 | 日式 月 | イーサネット MACアドレス |
| 4 | BT MAC(BT MAC) | Bluetooth MACアドレス |
| 5 | HDMITX HDCP1.4キー | HDMITX HDCP1.4キー |
| 6 | DP HDCP1.4のキー | DP HDCP1.4のキー |
| 7 | HDCP_2X_ID |  |
| 8 | DRM_KEY_ID |  |
| 9 | PLAYREADY_CERT_ID |  |
| 10 | ATTENTION_KEY_ID |  |
| 11 | PLAYREADY_ROOT_KEY_0_ID |  |
| 12 | PLAYREADY_ROOT_KEY_1_ID |  |
| 13 | HDMIRX HDCP1.4キー | HDMIRX HDCP1.4キー |
| 14 | SENSOR_CALIBRATION_ID |  |
| 15 | IMEI_ID |  |
| 16 | LAN_RGMII_DL_ID |  |
| 17 | EINK_VCOM_ID | E-ink スクリーンVCOMの電圧 |
| 18 |  |  |
| 19 |  |  |
| 20 | HDMIRX HDCP2.3キー | HDMIRX HDCP2.3キー |
| ... |  |  |
| 60 | sr の | スーパーソリューションのオンライン認証キーを格納します。, オフラインキー位置に対応する +1000, i.e., 1060 |
| 61 | 超高速アルゴリズム _ HDCP2.x RKIV | スーパーレゾリューションアルゴリズム予約フィールド、オフライン対応1061/RKIVは、HDMI2.xファームウェアの16バイト暗号化キーで、追加のセキュリティ保護を提供します。 現在、3528および356xの一部の顧客は、この追加の暗号化方式を使用します。 |

<!-- English PDF p.9 -->

| ID | 機能 | 説明 |
| --- | --- | --- |
| 62 | メディ | オフラインキー位置+1000に対応するMEMCオンライン認証キーを格納します。,すなわち、1062 |
| 63 | MEMCアルゴリズム _ フィールド | MEMCアルゴリズム オフラインで予約された1063に対応するフィールド |
| 64 | プチ | オフラインキー位置+1000に対応するPQオンライン認証キーを格納します。,すなわち、1064 |
| 65 | PQアルゴリズム - フィールド | PQアルゴリズムはオフラインで予約1065に対応するフィールドを予約しました |
| 66 | RKP フィールド | RKP CSR、CSRを発生させるシリアルナンバーで使用 |
| 67 | RKP フィールド | RKP CSRの活用、CSRの創出 |
| 68 | 多モジュール | オフラインキー位置+1000に対応するマルチモジュールのオンライン認証キーを格納します。, など., 1068 |
| 69 | 複数モジュールのフィールド | 複数モジュール予約フィールド、オフライン対応 1069 |
| 70 | touch_read | オフラインキー位置+1000、すなわち、1070に対応するタッチ読書オンライン承認キーを貯えて下さい |
| 71 | touch_readアルゴリズム | 接触読書アルゴリズムはオフラインで予約された1071に相当する分野を予約しました |
| 72 | rknpu_ocr | OCRアルゴリズムのオンライン承認キーを、オフラインキー位置+1000に対応する、すなわち1072に保存します。 |
| 73 | rknpu_ocrアルゴリズム | OCRアルゴリズムはオフラインで予約された1073に対応するフィールドを予約しました |
| 74 | フェイス | オフラインキー位置+1000、すなわち、1074に対応する顔のロック解除オンライン認証キーを保存します |
| 75 | 顔のロック解除アルゴリズムは、フィールドをロック | 顔のロック解除アルゴリズム予約フィールド、オフラインで予約1075対応 |
| 76 | 知識 | オフラインキー予約フィールド |
| 77 | 知識アルゴリズム 分野別 | 知識アルゴリズム オフラインで予約されたフィールドに対応する1077 |
| ... |  |  |
| 84 | アスラー | ASR 音声テキスト アルゴリズム オンライン認証キーを格納します。, オフライン キーの位置 +1000 に対応, i.e., 1084 |

<!-- English PDF p.10 -->

| ID | 機能 | 説明 |
| --- | --- | --- |
| 85 | アスラアルゴリズム _ フィールド | ASRアルゴリズムはオフラインで予約された1085に対応するフィールドを予約しました |
| 86 | キム | LLM 翻訳オンライン承認キーを格納します。, オフラインキー位置 +1000 に対応, 例, 1086 |
| 87 | llm Algorithm _ ラム・アルゴリスム | LLM翻訳アルゴリズム オフライン対応のフィールド 1087 |
| 88 | ツイート | オフラインキー位置+1000に対応するTTSテキストツースピーチアルゴリズムオンライン認証キーを格納します。、1088 |
| 89 | tts Algorithm _ フィールド | TTSアルゴリズムはオフラインで予約された1089に対応するフィールドを予約しました |
| ... |  |  |
| 96 | エイリアス | オフラインキー位置+1000に対応するAI消しゴムアルゴリズムオンライン認証キーを格納します。, など, 1096 |
| 97 | エイリアス・アルゴリスム(Aieraser Algorithm) | AI Eraserアルゴリズムはオフラインで予約1097に対応するフィールドを予約しました |
| ... |  |  |
| 156 | 顧客予約 | RKによる内部使用ではなく、顧客使用のために予約 |
| ... | 顧客予約 | RKによる内部使用ではなく、顧客使用のために予約 |
| 256 | 顧客予約 | RKによる内部使用ではなく、顧客使用のために予約 |
| 1060 | スーパーレゾリューションオフラインキーポジション | スーパーレゾリューションオフラインキーポジション、-1000 はオンラインキーポジション、つまり 60 を等しくします。 |
| 1061 | スーパーリゾリューション オフライン キー フィールド | スーパーリゾリューションオフラインキー予約フィールド |
| 1062 | MEMC オフライン キーの位置 | MEMC オフライン キーの位置、-1000 はオンライン キーの位置、すなわち 62 を等しいです |
| 1063 | スーパーリゾリューション オフライン キー フィールド | MEMC オフライン キー予約フィールド |
| 1064 | PQ オフラインキー位置 | PQ オフライン キーの位置、-1000 はオンライン キーの位置、すなわち 64 を等しいです |
| 1065 | PQ オフラインキー フィールド | PQ オフラインキー予約フィールド |
| 1068 | マルチモジュールオフラインキーポジション | 複数のモジュールのオフライン キーの位置、-1000 はオンライン キーの位置、すなわち 68 を等しいです |

<!-- English PDF p.11 -->

| ID | 機能 | 説明 |
| --- | --- | --- |
| 1069 | マルチモジュール オフライン キー予約フィールド | 複数モジュールのオフラインキー予約フィールド |
| 1070 | 接触はオフライン キーの位置を読みました | 接触はオフライン キーの位置、-1000 を等しいオンライン キーの位置、すなわち 70 を読みました |
| 1071 | 接触はオフライン キーによって予約された分野を読みました | 接触はオフライン キーによって予約された分野を読みました |
| 1072 | OCR オフラインキーポジション | OCR オフライン キーの位置、-1000 はオンライン キーの位置、すなわち 72 を等しいです |
| 1073 | OCR オフラインキー フィールド | OCRオフラインキー予約フィールド |
| 1074 | 顔のオフライン キーの位置 | 顔のオフラインキーの位置、-1000はオンライン キーの位置、すなわち、74を等しくします |
| 1075 | 顔のオフラインキー予約フィールド | 顔のオフラインキー予約フィールド |
| 1076 | 知識オフラインキーポジション | 知識オフラインキーの位置、-1000 はオンライン キーの位置、すなわち 76 を等しいです |
| 1077 | 知識のオフラインキー予約フィールド | 知識オフラインキー予約フィールド |
| 1084 | ASR オフラインキー位置 | ASR オフライン キーの位置、-1000 はオンライン キーの位置、すなわち 84 を等しいです |
| 1085 | ASR オフラインキー予約フィールド | ASR オフラインキー予約フィールド |
| 1086 | LLM オフラインキーポジション | LLM オフライン キーの位置、-1000 はオンライン キーの位置、すなわち、86 を等しいです |
| 1087 | LLM オフラインキー フィールド | LLM オフラインキー予約フィールド |
| 1088 | TTS オフラインキーポジション | TTS オフライン キーの位置、-1000 はオンライン キーの位置、すなわち、88 を等しくします |
| 1089 | TTS オフラインキー予約フィールド | TTS オフラインキー予約フィールド |
| 1096 | AIの消しゴムのアルゴリズムのオフライン キーの位置 | AIの消しゴムのアルゴリズムオフライン キーの位置、-1000はオンライン キーの位置を等しい、すなわち、96 |
| 1097 | AI消しゴムアルゴリズムオフラインキーフィールド | AI Eraser Algorithmオフラインキー予約フィールド |

<!-- English PDF p.11 -->

注:データは、NVMに保存されている64バイトのアライメントに従っており、各項目の最小割り当てが64バイトであることを示唆しています。そのため、1-64バイトを書き込み、容量は64バイトとして割り当てられ、65-128バイトを書きます。このスペースは128バイトとして割り当てられます。

<!-- English PDF p.12 -->

## 4. . UBOOT のための API {#4-api-for-uboot}

<!-- English PDF p.12 -->

ソースコード u-boot/board/rockchip/common/storage/storage.c

<!-- English PDF p.12 -->

```text
int vendor_storage_init(void)
function: Initialize vendor storage
input : none
return: 0: Initialize success
        other: Initialize fail

int vendor_storage_read(u32 id, void *pbuf, u32 size)
function: read vendor storage by id
input : id, item id;
pbuf, data buffer;
size, number byte to read.
return: other: number byte have read.
        -1: read fail.

int vendor_storage_write(u32 id, void *pbuf, u32 size)
function: write vendor storage by id
input : id: item id;
pbuf: data buffer;
size: number bytes to write.
return:  0: write success
         other: write fail
```

<!-- English PDF p.12 -->

### 4.1 NON GKIカーネル向けAPI {#41-api-for-non-gki-kernel}

<!-- English PDF p.12 -->

ソースコード kernel/drivers/soc/rockchip/rk_vendor_storage.c

<!-- English PDF p.12 -->

```text
int rk_vendor_read(u32 id, void *pbuf, u32 size)
function: read vendor storage by id
input : id: item id;
pbuf: data buffer;
size: number bytes to read.
return: other: number byte have read.
        -1: read fail

int rk_vendor_write(u32 id, void *pbuf, u32 size)
function: write vendor storage by id
input : id, item id;
pbuf: data buffer;
size: number bytes to write.
return: 0: write success
        other : write fail
```

<!-- English PDF p.13 -->

メニュー設定

<!-- English PDF p.13 -->

![4.1 NON GKIカーネル向けAPI:オリジナル英語図、13ページ](/docs/rockchip-vendor-storage-v13/assets/en-p013-figure-01.webp)

*4.1 NON GKIカーネル向けAPI:オリジナル英語図、13ページ*

```text
CONFIG_ROCKCHIP_VENDOR_STORAGE:

Say Y here to enable vendor storage support.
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

<!-- English PDF p.13 -->

### GKIカーネル向け 4.2 API {#42-api-for-gki-kernel}

<!-- English PDF p.13 -->

GKIのカーネルインターフェイス制限により、カーネルはram_vendor_storage.koに追加する必要があります。 読み取りインターフェースをサポートしているベンダーストレージが、書き込みインタフェースではありません。

<!-- English PDF p.13 -->

### Android向け4.3 API {#43-api-for-android}

<!-- English PDF p.13 -->

ソースコード hardware/rockchip/libvendor_storage/vendor_storage.c

<!-- English PDF p.13 -->

```text
/*
 * vendor_storage_init must be call first
 * rerurn:  ret=0 succes   ret<0 failed
 */
 int vendor_storage_init(void);

/*
 * emmc_vendor_write
 * id: item id
 * pbuf: write data
 * size: vendor_item.size
 * rerurn:  ret>0 succes   ret<0 failed
 */
 int emmc_vendor_write(uint32 id, void *pbuf, uint32 size);

 /*
 * emmc_vendor_read
 * id: item id
 * pbuf: read data
 * size: vendor_item.size
 * rerurn:  ret>0 succes   ret<0 failed
 */
 int emmc_vendor_read(uint32 id, void *pbuf, uint32 size);
```

<!-- English PDF p.13 -->

特定の用途については、hardware/rockchip/libvendor_storage/vendor_storage_test.cを参照することができます。

<!-- English PDF p.14 -->

## 5. .. PCデモツール {#5-pc-demo-tool}

<!-- English PDF p.14 -->

SNオプションを選択し、SN値を入力し、ENTERキーを押してリクエストリストを作成する

<!-- English PDF p.14 -->

![5. .. PCデモツール:オリジナル英語図、14ページ](/docs/rockchip-vendor-storage-v13/assets/en-p014-figure-01.webp)

*5. . PCデモツール:オリジナル英語図、14ページ*

<!-- English PDF p.14 -->

プレスバーニングボタンは、ベンダーストレージにデータを書き込みます

<!-- English PDF p.15 -->

![5. .. PCデモツール:オリジナル英語図、ページ15](/docs/rockchip-vendor-storage-v13/assets/en-p015-figure-01.webp)

*5. . PCデモツール:オリジナル英語図、15ページ*

<!-- English PDF p.15 -->

SNオプションを選択し、読み取りボタンを押してデータフォームベンダーストレージを読みます

<!-- English PDF p.15 -->

![5. .. PCデモツール:オリジナル英語図、ページ15](/docs/rockchip-vendor-storage-v13/assets/en-p015-figure-02.webp)

*5. . PCデモツール:オリジナル英語図、15ページ*

<!-- English PDF p.16 -->

## 6. .. PCツールソースコード {#6-pc-tool-source-code}

<!-- English PDF p.16 -->

PCツールはデータを読みました

<!-- English PDF p.16 -->

```text
/*----------------------------------------------------------------------
Name    : RK_ReadProvisioningData
Desc    : Read provisioning data by id
Params  : (IN)nID: id
          (OUT)pDataBuffer: buffer to save data, malloc by caller
          (IN|OUT)nBufferSize: in = size of buffer,out = actual data size
          (IN)dwLayer:device layer
Return  : TRUE: SUCCESSED
          FALSE: FAILED
----------------------------------------------------------------------*/
BOOL RK_ReadProvisioningData(USHORT nID,PBYTE pDataBuffer,USHORT &nBufferSize,DWORD dwLayer=0);
```

<!-- English PDF p.16 -->

PCツールはデータを書きます

<!-- English PDF p.16 -->

```text
 /*----------------------------------------------------------------------
Name    : RK_WriteProvisioningData
Desc    : Write provisioning data by id
Params  : (IN)nID: id
          (IN)pDataBuffer: buffer to save data, malloc by caller
          (IN)nBufferSize: size of buffer
          (IN)dwLayer:device layer
Return  : TRUE: SUCCESSED
          FALSE: FAILED
----------------------------------------------------------------------*/
BOOL RK_WriteProvisioningData(USHORT nID,PBYTE pDataBuffer,USHORT nBufferSize,DWORD dwLayer=0);
```

<!-- English PDF p.16 -->

## 7. . Linux アプリケーションデモコード {#7-linux-application-demo-code}

<!-- English PDF p.16 -->

カーネルが提供する「vendor_storage」ノードを使用してアクセス

<!-- English PDF p.16 -->

```text
#include <fcntl.h>
#include <sys/ioctl.h>

typedef unsigned short uint16;
typedef unsigned long uint32;
typedef unsigned char uint8;

#define VENDOR_REQ_TAG      0x56524551
#define VENDOR_READ_IO      _IOW('v', 0x01, unsigned int)
#define VENDOR_WRITE_IO     _IOW('v', 0x02, unsigned int)
#define VENDOR_SN_ID        1
#define VENDOR_WIFI_MAC_ID  2
#define VENDOR_LAN_MAC_ID   3
#define VENDOR_BLUETOOTH_ID 4

struct rk_vendor_req {
    u32 tag;
    u16 id;
    u16 len;
    u8 data[1];
};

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
    ret = ioctl(sys_fd, VENDOR_WRITE_IO, req);
    if(ret){
        ERROR("vendor write error\n");
        return -1;
    }

    return 0;
}
```

<!-- English PDF p.18 -->

カーネルドライバなしでユーザモードアプリケーションアクセス

<!-- English PDF p.18 -->

実装の次のコードを参照してください。
hardware/rockchip/libvendor_storage/vendor_storage_test.c

{% endraw %}
