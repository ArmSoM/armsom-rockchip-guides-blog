---
title: 'ArmSoM Rockchip オーディオ: 完全なドライバー、構成、およびデバッグ ガイド'
description: ArmSoM 開発者向けに、SAI、I2S、PDM、ASRC、ALSA、デバイス ツリー、キャプチャ/再生コマンド、および XRUN デバッグをカバーする完全な Rockchip オーディオ ガイド。
translation_key: 023-rockchip-audio
slug: 023-rockchip-audio
lang: ja
date: '2026-10-15'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
reference_products:
- P2pro
products:
- Sige7
- Sige5
- CM5
- AIM7
- AIM5
tags:
- オーディオ
- ALSA
- ASoC
- I2S
- SAI
- Aコーデック
keywords: 'ArmSoM Rockchip オーディオ: 完全なドライバー、構成およびデバッグ ガイド、Linux、Rockchip、オーディオ、ALSA、ASoC'
excerpt: ArmSoM 開発者向けに、SAI、I2S、PDM、ASRC、ALSA、デバイス ツリー、キャプチャ/再生コマンド、および XRUN デバッグをカバーする完全な Rockchip オーディオ ガイド。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# ArmSoM Rockchip オーディオ: 完全なドライバー、構成、およびデバッグ ガイド

<style>.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:24px auto}.article-content table{font-size:14px}.article-content th{min-width:90px}</style>

このガイドは、Sige7 / AIM7(RK3588)とSige5 / CM5 / AIM5(RK3576)を含むArmSoM Rockchipプラットフォーム上のオーディオ開発のためのものです。 SoC、オンボード、またはキャリアボードのコーデック、配線、SDK/BSP の関連セクションを選択します。 コントローラー機能とは、各ボードがインターフェイスを露出していることを意味しません。 ソースは、Linux 4.4、4.95、5.15、6.1 をカバーしています。 マッチングBSPに対するドライバとデバイスツリーのプロパティをチェックします。 測定や例は、ArmSoM ハードウェアテストではなく、Rockchip から取得します。

出典: Rockchip_Developer_Guide_Audio_EN.pdf、V2.4.0。技術的な章は保持されます。表紙の宣言、対象読者、改訂履歴は省略されています。修正および未解決の問題については、[編集メモ](/docs/rockchip-audio/EDITORIAL-NOTES.md) を参照してください。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://docs.armsom.org/armsom-sige7)・[Sige5](https://docs.armsom.org/armsom-sige5)・[CM5](https://docs.armsom.org/armsom-cm5)

<!-- source-page: 8; block: en-0000 -->

## 1. . プロフィール {#1-overview}

<!-- source-page: 8; block: en-0001 -->

### 1.1 Rockchip オーディオの機能 {#11-rockchip-audio-features}

<!-- source-page: 8; block: en-0002 -->

このセクションでは、RK プラットフォームのオーディオ機能について説明します。

<!-- source-page: 9; block: en-0003 -->

|  | 機能 | 特徴 | 説明 |
| --- | --- | --- | --- |
| DAI | I2S | 8チャンネルイン/アウト | IC間サウンド |
|  | TDM | 16チャンネルイン/アウト | 時分割多重化 |
|  | PCM | 2チャンネルイン/アウト | パルスコード変調 |
|  | PDM | 8チャンネルイン | パルス密度変調 |
|  | DSM | 2CHアウト | デルタシグマ変調 |
|  | DCODEC | 4チャンネルイン/2チャンネルアウト | デジタル コーデック インターフェイス |
|  | SPDIF | 2 チャンネル入力 / 出力 / 7.1 ビットストリーム | ソニー/フィリップスデジタルインターフェース |
|  | SAI | 128チャンネルイン/アウト | シリアルオーディオインターフェース |
|  | ASRC | 8チャンネルイン/アウト | 非同期サンプルレートコンバータ |
| コンボダイ | I2S + I2S | 16チャンネルイン/アウト | など。 サウンドバー製品 |
|  | I2S + PDM | 16チャンネルイン/アウト | など。 スマートホーム製品 |
|  | TDM + TDM | 32チャンネルイン/32チャンネルアウト |  |
|  | TDM + PDM | 24チャンネルイン/16チャンネルアウト |  |
|  | SAI + SAI | 256CH IN/OUT以上 | など。 ミック・アレイ |
|  | ASRC + ASRC | 40CH | 例: rk2118 32CH IN / 8CH OUT |
|  | ... | ... | ... |
| コンボコーデック | DMIC アレイ + アナログ ループバック | 音響エコーキャンセル用 | など。 スマートホーム製品 |
|  | HDMI + アナログ出力 | マルチストリーミング用 | など。 OTT製品 |
|  | CARD + VAD | 自動音声認識用 | など。 スマートホーム製品 |
| デジタル出力 | HDMI出力 | 7.1 LPCM マルチチャンネル/ビットストリーム | など。 ドルビー/DTS 無損失ビットストリーム |
|  | DP | 7.1 LPCM マルチチャンネル | など。 ドルビー/DTS 無損失ビットストリーム |
|  | OPTICAL | 2CH LPCM / 7.1ビットストリーム | など。 7.1 DD+ビットストリーム |
|  | DCODEC | 外部アナログ部との連携 | e.g. RK812 |
|  | DSM | ステレオ差動出力 | など。 RV1126でDSM上の音楽を再生 |
| デジタル入力 | HDMI入力 | HDMI入力 | 例:TC358749 |
|  | HDMIアーク | オーディオリターンチャンネル | e.g. RK3308 |
|  | PDM DMICS | DMICアレイ | など。 8 オムニ指向性 PDM の Mics |
|  | I2S DMICS | DMICアレイ | など。 8 オムニ指向性 I2S の Mics |
|  | DCODEC | 外部アナログ部との連携 | e.g. RK812 |
|  | VAD | 音声アクティビティの検出 | 音声閾値に達した場合にシステムをウェイクアップ |
|  | SPDIF IN | 2CH LPCM | など。 RK3308のARC |
| アナログIO | 内部コーデック | 2CH IN/OUT以上 | RK3308の8CH |
|  | 外部コーデック | 2CH IN/OUT以上 | e.g. RK817 |
| OTHERS | ACC | オーディオクロック補正 (SW / HW) | など。 クラクドリフトと補償のためのUAC |
|  | DLP | デジタル ループバック (SW / HW) | など。 デジタル・ループバックの2 CH Mics |
|  | AUPLL-IO-IN | Clk Sustain を備えたオーディオ PLL | 例: rk2116 車両用外部アンプ |

<!-- source-page: 10; block: en-0005 -->

図 1-1 Rockchip オーディオの機能

<!-- source-page: 10; block: en-0006 -->

### 1.2 DAI {#12-dai}

<!-- source-page: 10; block: en-0007 -->

この章では主に、RK プラットフォームでのデジタル オーディオ インターフェイスのサポートについて説明します。

<!-- source-page: 10; block: en-0008 -->

#### 1.2.1 サイ {#121-sai}

<!-- source-page: 10; block: en-0009 -->

##### 1.2.1.1 SAI コントローラーの機能 {#1211-sai-controller-features}

<!-- source-page: 10; block: en-0010 -->

一般的な I2S/DSP/TDM などを含む柔軟なプロトコルをサポートします。

<!-- source-page: 10; block: en-0011 -->

FSYNC ERR / LOST検出をサポート

<!-- source-page: 10; block: en-0012 -->

FSYNC/SCLK INVをサポート

<!-- source-page: 10; block: en-0013 -->

あらゆるデューティサイクルのFSYNCフォーマットをサポート

<!-- source-page: 10; block: en-0014 -->

柔軟なデータタイミング調整に対応。 SFT調整ユニットは半SCLK

<!-- source-page: 10; block: en-0015 -->

モノラルをサポート: RX はオプションのスロットをサポートし、TX はすべてのスロットにコピーされたモノラルをサポートします。

<!-- source-page: 10; block: en-0016 -->

マスター/スレーブ モードをサポートし、このモードは両方の TX/RX ロジックに同時に適用されます。

<!-- source-page: 10; block: en-0017 -->

レーンあたり 128 スロットをサポート (クロック制約の対象、例: 50M: TDM 32 スロット @ 48k 32 ビット)

<!-- source-page: 10; block: en-0018 -->

設定可能なスロットビット幅をサポート: 8 ～ 32 ビット

<!-- source-page: 10; block: en-0019 -->

スロットマスクをサポート

<!-- source-page: 10; block: en-0020 -->

完全なデータ ライン マッピングをサポートし、データ ラインとパスの関係を再マッピングできます。

<!-- source-page: 10; block: en-0021 -->

TX自動停止モードをサポート

<!-- source-page: 10; block: en-0022 -->

TX-&gt;RX ループバックをサポート

<!-- source-page: 10; block: en-0023 -->

マルチ SAI 結合 (MSC) をサポート

<!-- source-page: 10; block: en-0024 -->

##### 1.2.1.2 RK シリーズ チップ SAI サポート リスト {#1212-rk-series-chips-sai-support-list}

<!-- source-page: 10; block: en-0025 -->

以下の表に、ペリフェラルで使用できる SAI を示します。

<!-- source-page: 11; block: en-0026 -->

| SAIx | RX レーン | TX レーン | バージョン | 注記 |
| --- | --- | --- | --- | --- |
| RK1820 SAI-M0の特長 | 4* | 4* | V4 | SDI0~3およびSDO3~0の多重交換される |
| RK1820 SAI-M1/M2 | 4 | 4 | V4 |  |
| RK2116 SAI0-RMIO の特長 | 4 | 4 | V5 | マトリクス IO 完全多重化 |
| RK2116 SAI1/2/3-RMIO の特長 | 2 | 2 | V5 |  |
| RK2116 SAI4/5/6/7-RMIO の特長 | 1 | 1 | V5 |  |
| RK2118 SAI0/4-RMIO の特長 | 4 | 4 | V2 |  |
| RK2118 SAI1/2/3/5/6/7-RMIO RMIO の特長 | 2 | 2 | V2 |  |
| RK3528 SAI0 | 1 | 1 | V1 |  |
| RK3528 SAI1 | 4 | 4 | V1 |  |
| RK3506 SAI0-M0/RMIOの特長 | 4 | 1 | V2 |  |
| RK3506 SAI1-M0/RMIOの特長 | 1 | 4 | V2 |  |
| RK3506 SAI2-M0/M1 | 1 | 1 | V2 |  |
| RK3506 SAI3-M0 | 1 | 1 | V2 |  |
| RK3562 SAI0-M0 | 4* | 4* | V1 | SDI1~3およびSDO3~1の多重交換される |
| RK3562 SAI0-M1 | 4 | 4 | V1 |  |
| RK3562 SAI1-M0 | 4 | 4 | V1 |  |
| RK3562 SAI1-M1 | 4* | 4* | V1 | SDI1~3およびSDO3~1の多重交換される |
| RK3562 SAI2 | 1 | 1 | V1 |  |
| RK3576 SAI0-M0 | 4 | 4 | V1 |  |
| RK3576 SAI0-M1/M2 | 4* | 4* | V1 | SDI1~3およびSDO3~1の多重交換される |
| RK3576 SAI1-M0 | 4* | 4* | V1 | SDI1~3およびSDO3~1の多重交換される |
| RK3576 SAI1-M1 | 4 | 4 | V1 |  |
| RK3576 SAI2-M0/M1/M2 | 1 | 1 | V1 |  |
| RK3576 SAI3-M0/M1/M2/M3 | 1 | 1 | V1 |  |
| RK3576 SAI4-M0/M1/M2/M3 | 1 | 1 | V1 |  |
| RV1103B SAIの特長 | 1 | 1 | V3 |  |
| RV1126B SAI0-M0/M1 | 4* | 4* | V4 | SDI1~3およびSDO3~1の多重交換される |
| RV1126B SAI1-M0/M1/M2 | 1 | 1 | V4 |  |
| RV1126B SAI2-M0/M1 | 3 | 1 | V4 |  |

<!-- source-page: 12; block: en-0028 -->

表 1-2 RK シリーズ チップ SAI サポート リスト

<!-- source-page: 12; block: en-0029 -->

###### 1.2.1.2.1 SAI バージョンの説明 {#12121-sai-version-description}

<!-- source-page: 12; block: en-0030 -->

| バージョン | 説明 |
| --- | --- |
| V1 | 1、最初のバージョン |
| V2 | 1、サポート フレームはxN (FSXN)を、サポート フレームの同期の間違い検出します(FSE) 3のサポート フレームの同期によって失われる検出(FSLOST) 4のサポート SAIは5のサポート 送信された自動ゲート モード6のサポート タイミングのシフトを左に支えます |
| V3 | 1、サポートループバックLR 選択(例: L:MIC R:LP の |
| V4 | 1、フレーム整合性の堅牢性の強化 2、FIFO インターリーブ構成のサポート 3、データ デバッグのサポート |
| V5 | 1、MSC V2 をサポート 2、MAC.pps との Fsync Clk 位相同期 3、ACC による USB または MAC との Clk 同期 4、ch ID によるデータ デバッグをサポート |

<!-- source-page: 12; block: en-0031 -->

表 1-3 SAI バージョンの説明

<!-- source-page: 12; block: en-0032 -->

#### 1.2.2 ASRC {#122-asrc}

<!-- source-page: 12; block: en-0033 -->

##### 1.2.2.1 ASRC コントローラーの機能 {#1221-asrc-controller-features}

<!-- source-page: 12; block: en-0034 -->

8k～384kのサンプルレート変換をサポート

<!-- source-page: 12; block: en-0035 -->

1:8 ～ 8:1 の比率で入出力サンプルレート変換をサポートします。

<!-- source-page: 12; block: en-0036 -->

非同期クロックソース同期をサポートします。

<!-- source-page: 13; block: en-0037 -->

THD +N -120dB ～ -140dB @ 24 ビットをサポート

<!-- source-page: 13; block: en-0038 -->

リアルタイムモードをサポート

<!-- source-page: 13; block: en-0039 -->

ファイルモードをサポート

<!-- source-page: 13; block: en-0040 -->

低遅延をサポート

<!-- source-page: 13; block: en-0041 -->

マルチ ASRC 結合をサポート

<!-- source-page: 13; block: en-0042 -->

##### 1.2.2.2 THD+N {#1222-thdn}

<!-- source-page: 13; block: en-0043 -->

テスト環境: AP -&gt; SAI -&gt; ASRC -&gt; SAI -&gt; AP

<!-- source-page: 13; block: en-0044 -->

###### 1.2.2.2.1 16ビット {#12221-16bits}

<!-- source-page: 13; block: en-0045 -->

16bit では THD+N(dB) が示されています。24bit では整数で最適な性能を発揮せず、全体的な違いは小さくなります。

<!-- source-page: 13; block: en-0046 -->

| SR\RSR | 8k | 11.025k | 12K | 16K | 22.05K | 24K | 32K | 44.1K | 48K | 64K |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 8K | -96.2 | -96.0 | -95.9 | -96.0 | -95.7 | -95.8 | -95.7 | -95.6 | -95.7 | -95.6 |
| 11.025K | -96.6 | -95.9 | -95.8 | -95.8 | -95.6 | -95.6 | -95.5 | -95.5 | -95.5 | -95.5 |
| 12K | -96.7 | -96.0 | -96.1 | -95.5 | -95.7 | -95.5 | -95.5 | -95.5 | -95.5 | -95.5 |
| 16K | -97.2 | -96.5 | -96.3 | -95.6 | -95.5 | -95.5 | -95.5 | -95.4 | -95.4 | -95.4 |
| 22.05K | -97.7 | -97.0 | -96.8 | -96.2 | -95.4 | -95.5 | -95.4 | -95.3 | -95.3 | -95.3 |
| 24K | -97.7 | -97.1 | -96.9 | -96.3 | -95.6 | -95.5 | -95.5 | -95.3 | -95.3 | -95.3 |
| 32K | -97.8 | -97.4 | -97.3 | -96.7 | -96.2 | -96.0 | -95.4 | -95.3 | -95.3 | -95.3 |
| 44.1K | -98.3 | -97.7 | -97.7 | -97.1 | -96.6 | -96.5 | -96.0 | -95.2 | -95.2 | -95.2 |
| 48K | -98.3 | -97.7 | -97.7 | -97.2 | -96.7 | -96.6 | -96.1 | -95.5 | -95.2 | -95.3 |
| 64K | -98.2 | -98.0 | -98.0 | -97.5 | -97.1 | -96.9 | -96.5 | -96.0 | -95.8 | -95.3 |

<!-- source-page: 13; block: en-0047 -->

表1-4 16bit THD+N (dB)

<!-- source-page: 13; block: en-0048 -->

###### 1.2.2.2.2 24ビット {#12222-24bits}

<!-- source-page: 13; block: en-0049 -->

下表はTHD+N(dB)を24bitで表示します。結果は整数の複数の変換が最高のパフォーマンスをもたらすことを示しています。

<!-- source-page: 14; block: en-0050 -->

| SR\RSR | 8k | 11.025k | 12K | 16K | 22.05K | 24K | 32K | 44.1K | 48K | 64K |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 8K | -141.3 | -132.4 | -133.6 | -139.8 | 132.4 | -135.0 | -137.1 | -132.1 | -133.7 | -133.1 |
| 11.025K | -131.8 | -140.8 | -134.0 | -133.0 | -137.3 | -131.3 | -133.0 | -138.2 | -131.1 | -132.2 |
| 12K | -138.4 | -131.0 | -140.9 | -131.5 | -131.4 | -129.5 | -132.4 | -131.1 | -131.6 | -131.1 |
| 16K | -143.0 | -130.0 | -138.1 | -140.0 | -133.3 | -134.0 | -140.7 | -133.0 | -135.0 | -133.6 |
| 22.05K | -129.8 | -142.9 | -132.0 | -131.5 | -140.5 | -129.5 | -128.7 | -140.3 | -129.4 | -129.8 |
| 24K | -144.0 | -127.3 | -142.8 | -136.3 | -130.5 | -140.7 | -132.7 | -129.8 | -140.1 | -132.6 |
| 32K | -142.0 | -136.5 | -141.7 | -141.8 | -127.7 | -133.8 | -140.5 | -132.6 | -134.5 | -131.7 |
| 44.1K | -139.8 | -144.7 | -139.3 | -128.6 | -142.8 | -132.3 | -132.2 | -140.5 | -129.0 | -129.2 |
| 48K | -142.6 | -122.5 | -144.4 | -143.3 | -126.1 | -142.7 | -138.8 | -130.2 | -140.5 | -137.3 |
| 64K | -142.8 | -141.9 | -142.2 | -143.0 | -139.0 | -139.2 | -142.5 | -128.5 | -134.9 | -140.4 |

<!-- source-page: 14; block: en-0051 -->

テーブル1-5 24bit THD+N (dB)

<!-- source-page: 14; block: en-0052 -->

##### 1.2.2.3 レイテンシ {#1223-latency}

<!-- source-page: 14; block: en-0053 -->

レイテンシー = 位相遅延 + FIFO 遅延。

<!-- source-page: 14; block: en-0054 -->

###### 1.2.2.3.1 位相遅延 {#12231-phase-delay}

<!-- source-page: 14; block: en-0055 -->

RATIO = サンプル レート (出力) / サンプル レート (入力)

<!-- source-page: 14; block: en-0056 -->

| RATIO | 位相遅延 |
| --- | --- |
| 比率 &lt;= 1 | 32 サンプル @ SR(入力) |
| 比率 &gt; 1 | 32 * 比率サンプル @ SR(入力) |

<!-- source-page: 14; block: en-0057 -->

###### 1.2.2.3.2 FIFO 遅延 {#12232-fifo-delay}

<!-- source-page: 14; block: en-0058 -->

FIFO 遅延 = ASRC_IN_THRESH + ASRC_OUT_THRESH.

<!-- source-page: 14; block: en-0059 -->

このパラメータは構成可能です。現在のソフトウェア構成は次の表のとおりです。

<!-- source-page: 14; block: en-0060 -->

| 脱穀 | 値 |
| --- | --- |
| ASRC_IN_THRESH | 2 |
| ASRC_OUT_THRESH | 24 |

<!-- source-page: 15; block: en-0061 -->

###### 1.2.2.3.3 例 {#12233-example}

<!-- source-page: 15; block: en-0062 -->

| ケース | レイテンシ |
| --- | --- |
| 48k -&gt; 16k | レイテンシー = 32 + 2 + 24 = 58 サンプル @ 48k、1.2ms |
| 48k -&gt; 48k | レイテンシー = 32 + 2 + 24 = 58 サンプル @ 48k、1.2ms |
| 48k -&gt; 96k | レイテンシー = 32 * (96 / 48) + 2 + 24 = 90 サンプル @ 48k、1.9ms |

<!-- source-page: 15; block: en-0063 -->

注: レイテンシを最適化するには、FIFO 遅延を調整します。

<!-- source-page: 15; block: en-0064 -->

##### 1.2.2.4 RK シリーズ チップ ASRC サポート リスト {#1224-rk-series-chips-asrc-support-list}

<!-- source-page: 15; block: en-0065 -->

| チップ | ASRC | 最大能力 | バージョン |
| --- | --- | --- | --- |
| RK2118 | ASRC_8CH x 2, ASRC_4CH x 6 | 40CH | V1 |
| RK3506 | ASRC_4CH x 2 | 8CH | V1 |
| RK3576 | ASRC_4CH x 2, ASRC_2CH x 2 | 12CH | V1 |
| RV1126B | ASRC_2CH x 2 | 4CH | V1 |

<!-- source-page: 15; block: en-0066 -->

#### 1.2.3 I2S {#123-i2s}

<!-- source-page: 15; block: en-0067 -->

RK プラットフォームには、I2S と I2S-TDM の 2 種類の I2S コントローラがあります。 I2S コントローラーは、I2S および PCM プロトコルをサポートします。 I2S-TDM コントローラーは、I2S、PCM、および TDM プロトコルをサポートします。

<!-- source-page: 15; block: en-0068 -->

##### 1.2.3.1 I2S コントローラーの機能 {#1231-i2s-controller-features}

<!-- source-page: 15; block: en-0069 -->

8 チャネル I2S プロトコルをサポート: 標準、左詰め、右詰め

<!-- source-page: 15; block: en-0070 -->

ステレオ PCM プロトコルをサポート: 初期、後期 1、後期 2、後期 3

<!-- source-page: 15; block: en-0071 -->

マスター/スレーブ モードをサポートし、このモードは両方の TX/RX ロジックに同時に適用されます。

<!-- source-page: 15; block: en-0072 -->

8k ～ 192k、384k のサンプルレートをサポート

<!-- source-page: 15; block: en-0073 -->

ビット幅16～32ビットに対応

<!-- source-page: 15; block: en-0074 -->

MSB/LSBモードをサポート

<!-- source-page: 15; block: en-0075 -->

クロック位相調整をサポート

<!-- source-page: 15; block: en-0076 -->

クロック補正をサポート

<!-- source-page: 15; block: en-0077 -->

注:

<!-- source-page: 15; block: en-0078 -->

384k サンプル レートには高精度 clk が必要です。これは、MCLK PIN から外部からインポートするか、スレーブ モードを使用できます。

<!-- source-page: 15; block: en-0079 -->

モノラルPCMには対応しておりません。必要に応じて、ステレオ PCM を使用してモノラル PCM を送信し、有効なデータをスロット 0 に配置します。

<!-- source-page: 16; block: en-0080 -->

クロック補償は、UAC などの異なるソースを持つシステムのクロック補償に使用されますが、使用条件の制限があります。 「オーディオクロック補償」の章を参照してください。

<!-- source-page: 16; block: en-0081 -->

##### 1.2.3.2 I2S-TDM コントローラーの機能 {#1232-i2s-tdm-controller-features}

<!-- source-page: 16; block: en-0082 -->

I2S コントローラーでサポートされる機能に加えて、I2S-TDM コントローラーは次の機能のサポートを追加します。

<!-- source-page: 16; block: en-0083 -->

8スロットTDM PCMプロトコルをサポート: 通常、左シフトモード[0~3]

<!-- source-page: 16; block: en-0084 -->

8 スロット TDM I2S プロトコルをサポート: 通常、左詰め、右詰め

<!-- source-page: 16; block: en-0085 -->

設定可能なスロットビット幅をサポート: 16 ～ 32 ビット

<!-- source-page: 16; block: en-0086 -->

完全なデータ ライン マッピングをサポートし、データ ラインとパスの関係を再マッピングできます。

<!-- source-page: 16; block: en-0087 -->

TX/RX 非同期モード、独立クロックをサポート、独立したサンプル レート、ビット幅、プロトコルをサポート可能

<!-- source-page: 16; block: en-0088 -->

TX/RX同期モード、共有クロックをサポート

<!-- source-page: 16; block: en-0089 -->

PCM FSYNC 幅設定をサポート: [1~7] sclk サイクルまたは 1 つのチャネル ブロック

<!-- source-page: 16; block: en-0090 -->

I2S FSYNC幅設定をサポート: ハーフフレーム/全フレーム

<!-- source-page: 16; block: en-0091 -->

注:

<!-- source-page: 16; block: en-0092 -->

スロットは偶数構成のみをサポートします。

<!-- source-page: 16; block: en-0093 -->

TDM I2S ロング フレーム モードでは、16 チャネルの伝送をサポートできます。

<!-- source-page: 16; block: en-0094 -->

TDM プロトコルでは、パス 0 のみが使用されます。したがって、物理接続 PIN がチャネルに対応していない場合は、パス 0 へのデータ ラインの再マッピングを使用してください。

<!-- source-page: 17; block: en-0095 -->

##### 1.2.3.3 RK シリーズ チップ I2S サポート リスト {#1233-rk-series-chips-i2s-support-list}

<!-- source-page: 17; block: en-0096 -->

| チップ | I2S | I2S-TDM |
| --- | --- | --- |
| PX30/RK3326 | I2S1_2CH, I2S2_2CH | I2S0_8CH |
| RK1808 | I2S1 | I2S0 |
| RK3036 | I2S0 |  |
| RK3066 | I2S0, I2S1, I2S2 |  |
| RK312X | I2S_8CH, I2S_2CH |  |
| RK3188 | I2S0 |  |
| RK3288 | I2S0 |  |
| RK322X | I2S0, I2S1, I2S2 |  |
| RK3308 | I2S_2CH_0, I2S_2CH_1 | I2S_8CH_0, I2S_8CH_1, I2S_8CH_2, I2S_8CH_3 |
| RK3328 | I2S0, I2S1, I2S2 |  |
| RK3368 | I2S_8CH, I2S_2CH |  |
| RK3399 | I2S0, I2S1, I2S2 |  |
| RK3568/RK3566 |  | I2S0_8CH, I2S1_8CH, I2S2_2CH, I2S3_2CH |
| RK3588 | I2S2_2CH, I2S3_2CH | I2S0_8CH, I2S1_8CH |
| RV1108 | I2S0, I2S1, I2S2 |  |
| RV1126/RV1109 | I2S1_2CH, I2S2_2CH | I2S0_8CH |

<!-- source-page: 17; block: en-0097 -->

表 1-6 RK シリーズ チップ I2S サポート リスト

<!-- source-page: 17; block: en-0098 -->

#### 1.2.4 PDM {#124-pdm}

<!-- source-page: 17; block: en-0099 -->

RK プラットフォームは、PDM プロトコルのデジタル マイクまたは ADC をサポートします。具体的な機能は次のとおりです。

<!-- source-page: 17; block: en-0100 -->

##### 1.2.4.1 PDM コントローラーの機能 {#1241-pdm-controller-features}

<!-- source-page: 17; block: en-0101 -->

マスターモードのみをサポート

<!-- source-page: 17; block: en-0102 -->

最大 8 つの MIC アレイをサポート

<!-- source-page: 17; block: en-0103 -->

16～24ビットのビット幅をサポート

<!-- source-page: 17; block: en-0104 -->

8～48kのサンプルレートをサポート

<!-- source-page: 17; block: en-0105 -->

チャンネルスワップをサポート

<!-- source-page: 17; block: en-0106 -->

ハイパスフィルタリングをサポート: 3.79 Hz、60 Hz、243 Hz、493 Hz

<!-- source-page: 18; block: en-0107 -->

ストレージの配置をサポート: 左揃え、右揃え

<!-- source-page: 18; block: en-0108 -->

完全なデータラインマッピングをサポート

<!-- source-page: 18; block: en-0109 -->

クロック位相調整をサポート

<!-- source-page: 18; block: en-0110 -->

クロック補正をサポート

<!-- source-page: 18; block: en-0111 -->

注:

<!-- source-page: 18; block: en-0112 -->

ストレージのアライメントは、ビット幅が 16 ビットを超えるフォーマットのみに適用されます。 16 ビットを超える形式の場合、データはワード単位で格納され、デフォルトで下位ビットは 0 で埋められます。

<!-- source-page: 18; block: en-0113 -->

クロック補償は、UAC などの異なるソースを持つシステムのクロック補償に使用されますが、使用条件の制限があります。 「オーディオクロック補償」の章を参照してください。

<!-- source-page: 18; block: en-0114 -->

完全なデータ ラインのマッピング機能は RV1126 および続く破片だけ支えられます: RV1126/RV1109、RK3568/RK3566...

<!-- source-page: 18; block: en-0115 -->

##### 1.2.4.2 RK シリーズ チップ PDM サポート リスト {#1242-rk-series-chips-pdm-support-list}

<!-- source-page: 18; block: en-0116 -->

| チップ | 名前 | 最大チャンネル | バージョン |
| --- | --- | --- | --- |
| PX30/RK3326 | PDM | 8 | V2 |
| RK1808 | PDM | 8 | V2 |
| RK2108 | PDM | 4 | V3 |
| RK3308 | PDM_8CH | 8 | V2 |
| RK3328 | PDM | 8 | V1 |
| RK3568/RK3566 | PDM | 8 | V3 |
| RV1126/RV1109 | PDM | 8 | V3 |

<!-- source-page: 18; block: en-0117 -->

表 1-7 RK シリーズ チップ PDM サポート リスト

<!-- source-page: 18; block: en-0118 -->

バージョンの説明

<!-- source-page: 19; block: en-0119 -->

| バージョン | 説明 |
| --- | --- |
| V1 | 1. 標準モード、対応するクロック:2.048/2.822/3.072 MHzを支えて下さい。 |
| V2 | 1. 僅かな分裂を加えました。2. 貯蔵の直線モードを加えました。 |
| V3 | バグ修正: 1. HPF が有効で入力信号の振幅が 0 db に近い場合の符号ビット オーバーフローの問題を修正しました。 2. 通過帯域リップルの一貫性の問題が修正されました。新しいバージョンの通過帯域リップルは 0.1 db 未満です。 3. エイリアスの問題を修正しました。特徴: 1. 低電力モードを追加、対応クロック 1.024/1.411/1.536 MHz。 2. ハイパフォーマンス モードを追加し、クロック 4.096/5.644/6.144 MHz に対応しました。 |

<!-- source-page: 19; block: en-0120 -->

表 1-8 PDM バージョンの説明

<!-- source-page: 19; block: en-0121 -->

#### 1.2.5 Dコーデック {#125-dcodec}

<!-- source-page: 19; block: en-0122 -->

RKプラットフォームは、RK812などのこのプロトコルをサポートするアナログCODECとインターフェイスし、完全なCODECを形成することができます。

<!-- source-page: 19; block: en-0123 -->

さらに、コントローラーが DSM モードで動作する場合、外部 PA を駆動して通常の音質製品のニーズを満たすことができ、コストを節約できます。

<!-- source-page: 19; block: en-0124 -->

3チャンネルADCをサポート

<!-- source-page: 19; block: en-0125 -->

ステレオDACをサポート

<!-- source-page: 19; block: en-0126 -->

非同期モードをサポート: 再生サンプル レートと録音サンプル レートは異なる場合があります。

<!-- source-page: 19; block: en-0127 -->

同期モードをサポート: 再生と録音のサンプル レートは同じである必要があります。

<!-- source-page: 19; block: en-0128 -->

PGA/ALCをサポート

<!-- source-page: 19; block: en-0129 -->

DSM出力をサポートし、PAを直接駆動します

<!-- source-page: 19; block: en-0130 -->

ハイパスフィルタリングをサポート

<!-- source-page: 19; block: en-0131 -->

#### 1.2.6 VAD {#126-vad}

<!-- source-page: 19; block: en-0132 -->

音声アクティビティ検出 (VAD)。 VAD は DAI からデータを受信し、統計分析を実行し、事前に設定されたしきい値に達すると割り込みをトリガーしてシステムをウェイクアップします。簡単なデータ フロー図を図 1-1 に示します。

<!-- source-page: 20; block: en-0133 -->

![ソース技術イラスト: 1.2.6 VAD (p.) 20) の](/docs/rockchip-audio/assets/en-p020-fig01.webp)

<!-- source-page: 20; block: en-0134 -->

図 1-1 RK VAD データ フロー

<!-- source-page: 20; block: en-0135 -->

1. システムがサスペンドしているとき、DAI -&gt; VAD -&gt; SRAM は動作し続けます。 VAD は継続的にデータを受信し、フィルタリングして自己学習ノイズを処理し、オーディオ データを SRAM 循環バッファに保存します。

<!-- source-page: 20; block: en-0136 -->

2. VAD は、サウンドが事前に設定されたしきい値を超えたことを検出すると、CPU をウェイクアップするための割り込みを生成します。 CPU は VAD をオフにします。 VAD がオフになると、データ フローは自動的に DMAC パス、つまり標準の記録パス、DAI -&gt; DMAC -&gt; DDR -&gt; CPU に切り替わります。

<!-- source-page: 20; block: en-0137 -->

3. CPU は、SRAM から記録バッファにデータをシームレスに書き込みます。データ処理はユーザー モードに対して透過的です。

<!-- source-page: 20; block: en-0138 -->

4. 起動後、ASR プログラムは、処理やキーワード検出などのためにキャプチャされたデータを分析します。

<!-- source-page: 20; block: en-0139 -->

#### 1.2.7 SPDIF {#127-spdif}

<!-- source-page: 20; block: en-0140 -->

RKプラットフォームはSPDIFトランスミッタインタフェースプロトコルをサポートしています。具体的には、RK3308はSPDIFレシーバもサポートしています。

<!-- source-page: 20; block: en-0141 -->

16～24ビット幅をサポート

<!-- source-page: 20; block: en-0142 -->

192kのサンプルレートをサポート

<!-- source-page: 20; block: en-0143 -->

ステレオ非圧縮オーディオ、つまり LPCM をサポート

<!-- source-page: 21; block: en-0144 -->

DD、DD+ などの 5.1 / 7.1 圧縮オーディオをサポート

<!-- source-page: 21; block: en-0145 -->

光、同軸をサポート

<!-- source-page: 21; block: en-0146 -->

注:

<!-- source-page: 21; block: en-0147 -->

192k サンプルレートで出力する場合、192k をサポートする光学コンポーネントが必要です。

<!-- source-page: 21; block: en-0148 -->

### 1.3 コンボ DAI {#13-combo-dai}

<!-- source-page: 21; block: en-0149 -->

RK プラットフォームは、図 1-2 に示すように、DAI を再編成してコンボ DAI を生成し、任意の DAI の組み合わせ使用をサポートします。

<!-- source-page: 21; block: en-0150 -->

![ソース技術イラスト:1.3コンボダイ(p) 21)](/docs/rockchip-audio/assets/en-p021-fig01.webp)

<!-- source-page: 21; block: en-0151 -->

図 1-2 コンボ DAI

<!-- source-page: 21; block: en-0152 -->

## 2. . オーディオドライバ開発 {#2-audio-driver-development}

<!-- source-page: 21; block: en-0153 -->

この章では、RK プラットフォームでのオーディオ サポート、ドライバー開発、およびデバッグについて説明します。

<!-- source-page: 21; block: en-0154 -->

### 2.1 サウンドカードの基本構成 {#21-basic-sound-card-composition}

<!-- source-page: 21; block: en-0155 -->

このセクションでは、図 2-1 に示すように、サウンド カードの基本構成を紹介します。

<!-- source-page: 22; block: en-0156 -->

![ソース技術イラスト: 2.1 基本的なサウンドカード構成(p) 22) の](/docs/rockchip-audio/assets/en-p022-fig01.webp)

<!-- source-page: 22; block: en-0157 -->

図 2-1 ALSA サウンドカードの構成

<!-- source-page: 22; block: en-0158 -->

DAI: デジタルオーディオインターフェース。

<!-- source-page: 22; block: en-0159 -->

MACHINE: dai とコーデックをリンクして新しいサウンド カードにします。

<!-- source-page: 22; block: en-0160 -->

DMAENGINE: メモリと dai の fifo の間でデータを転送します。

<!-- source-page: 22; block: en-0161 -->

一般に、リリースされた SDK に基づいてサウンド カードを追加するには、コーデック ドライバーの移植または作成のみが必要です。場合によっては、マシン ドライバーの追加も必要になる場合があります。詳細については、「マシン ドライバー開発」の章を参照してください。

<!-- source-page: 22; block: en-0162 -->

### 2.2 ドライバリスト {#22-driver-list}

<!-- source-page: 22; block: en-0163 -->

ドライバーのリストと説明は次のとおりです。

<!-- source-page: 22; block: en-0164 -->

```text
kernel/sound/soc/rockchip$ tree -I "*.o|*.h"
.
├── rockchip_asrc.c                             # asynchronous sample rate converter
├── rockchip_dlp.c                              # digital audio loopback
├── rockchip_dlp_pcm.c                          # for single dai dlp
├── rockchip_dummy_dai.c                        # used for multi-dais as channel map
├── rockchip_hdmi_analog.c                      # hdmi and codec share the same i2s
├── rockchip_hdmi.c                             # hdmi with jack det
├── rockchip_hdmi_dp.c                          # hdmi and dp share the same i2s
├── rockchip_i2s.c                              # old i2s which support i2s/pcm
├── rockchip_i2s_tdm.c                          # new i2s-tdm which support i2s/pcm/tdm
├── rockchip_multicodecs.c                      # support multi-streaming
├── rockchip_multi_dais.c                       # support combo-dais
├── rockchip_multi_dais_pcm.c                   # co-work with combo-dais
├── rockchip_pdm.c                              # pdm dai driver
├── rockchip_pdm_v2.c                           # pdmv2 dai driver
├── rockchip_sai.c                              # sai dai driver
├── rockchip_spdif.c                            # spdif tx dai driver
├── rockchip_spdifrx.c                          # spdif rx dai driver
├── rockchip_trcm.c                             # used for i2s-tdm
├── rockchip_utils.c                            # common utils
kernel/sound/soc/codecs$ tree -P "rk*.c|h*.c|d*.c"
.
├── dmic.c                                      # dmic, e.g. i2s dmics, pdm dmics
├── dummy-codec.c                               # dummy codec
├── hdmi-codec.c                                # hdmi codec driver
├── rk312x_codec.c                              # internal codec
├── rk3228_codec.c                              # internal codec
├── rk3308_codec.c                              # internal codec 8ch adc
├── rk3328_codec.c                              # internal codec
├── rk3506_codec.c                              # internal codec
├── rk3528_codec.c                              # internal codec
├── rk730.c                                     # rk730 audio codec
├── rk817_codec.c                               # codec in rk817 pmic ic
└── rk_dsm.c                                    # audio dsm
```

<!-- source-page: 23; block: en-0166 -->

### 2.3 DAIドライバーの開発 {#23-dai-driver-development}

<!-- source-page: 23; block: en-0167 -->

リリースされた SDK 内の DAI ドライバーはすでに完成しています。開発者は、アプリケーション シナリオに従ってプロパティを構成するだけで、対応する機能を有効にできます。

<!-- source-page: 23; block: en-0168 -->

#### 2.3.1 サイ {#231-sai}

<!-- source-page: 23; block: en-0169 -->

##### 2.3.1.1 プロトコルフォーマットの設定 {#2311-protocol-format-settings}

<!-- source-page: 23; block: en-0170 -->

SAI は、図に示すように、柔軟なプロトコル タイミングをサポートしています。

<!-- source-page: 23; block: en-0171 -->

あらゆるデューティサイクルのFSYNCフォーマットをサポート

<!-- source-page: 23; block: en-0172 -->

シフト条件下でのデータ送信に対応。 SCLK(SFT)の半単位でのシフト

<!-- source-page: 23; block: en-0173 -->

FSYNC/SCLK INVをサポート

<!-- source-page: 23; block: en-0174 -->

例 1: FSYNC = 1 x SCLK、SFT = 2 x 0.5 SCLK、立ち上がりエッジ受信データ、立ち下がりエッジ送信データ

<!-- source-page: 23; block: en-0175 -->

![ソース技術的なイラスト: 2.3.1.1 プロトコルフォーマット設定 (p.) 23) の](/docs/rockchip-audio/assets/en-p023-vector04.webp)

<!-- source-page: 23; block: en-0176 -->

図 2-2 タイミング生成

<!-- source-page: 23; block: en-0177 -->

例 2: FSYNC = 1 x SCLK、SFT = 2 x 0.5 SCLK、立ち下がりエッジ受信データ、立ち上がりエッジ送信データ

<!-- source-page: 24; block: en-0178 -->

![ソース技術的なイラスト: 2.3.1.1 プロトコルフォーマット設定 (p.) 24)](/docs/rockchip-audio/assets/en-p024-vector01.webp)

<!-- source-page: 24; block: en-0179 -->

図 2-3 タイミング生成 SCLK INV

<!-- source-page: 24; block: en-0180 -->

以下に挙げる一般的なフォーマットはすべて上図のタイミングで構成されています。

<!-- source-page: 24; block: en-0181 -->

###### 2.3.1.1.1 AUDIO_FMT_I2S {#23111-audio_fmt_i2s}

<!-- source-page: 24; block: en-0182 -->

![ソース技術イラスト: 2.3.1.1.1 AUDIO_FMT_I2S (p.) 24)](/docs/rockchip-audio/assets/en-p024-vector02.webp)

<!-- source-page: 24; block: en-0183 -->

###### 2.3.1.1.2 AUDIO_FMT_LEFT_J {#23112-audio_fmt_left_j}

<!-- source-page: 24; block: en-0184 -->

![ソース技術イラスト: 2.3.1.1.2 AUDIO_FMT_LEFT_J (p.) 24)](/docs/rockchip-audio/assets/en-p024-vector03.webp)

<!-- source-page: 25; block: en-0185 -->

###### 2.3.1.1.3 AUDIO_FMT_RIGHT_J {#23113-audio_fmt_right_j}

<!-- source-page: 25; block: en-0186 -->

![ソース技術イラスト: 2.3.1.1.3 AUDIO_FMT_RIGHT_J (p.) 25) の](/docs/rockchip-audio/assets/en-p025-vector01.webp)

<!-- source-page: 25; block: en-0187 -->

###### 2.3.1.1.4 AUDIO_FMT_DSP_A {#23114-audio_fmt_dsp_a}

<!-- source-page: 25; block: en-0188 -->

![ソース技術イラスト: 2.3.1.1.4 AUDIO_FMT_DSP_A (p.) 25) の](/docs/rockchip-audio/assets/en-p025-vector02.webp)

<!-- source-page: 25; block: en-0189 -->

###### 2.3.1.1.5 AUDIO_FMT_DSP_B {#23115-audio_fmt_dsp_b}

<!-- source-page: 25; block: en-0190 -->

![ソース技術イラスト: 2.3.1.1.5 AUDIO_FMT_DSP_B (p.) 25) の](/docs/rockchip-audio/assets/en-p025-vector03.webp)

<!-- source-page: 25; block: en-0191 -->

###### 2.3.1.1.6 AUDIO_FMT_TDM_I2S {#23116-audio_fmt_tdm_i2s}

<!-- source-page: 25; block: en-0192 -->

![ソース技術イラスト: 2.3.1.1.6 AUDIO_FMT_TDM_I2S (p.) 25) の](/docs/rockchip-audio/assets/en-p025-vector04.webp)

<!-- source-page: 26; block: en-0193 -->

###### 2.3.1.1.7 AUDIO_FMT_TDM_I2S_INV {#23117-audio_fmt_tdm_i2s_inv}

<!-- source-page: 26; block: en-0194 -->

![ソース技術イラスト: 2.3.1.1.7 AUDIO_FMT_TDM_I2S_INV (p.) 26) 227 の](/docs/rockchip-audio/assets/en-p026-vector01.webp)

<!-- source-page: 26; block: en-0195 -->

###### 2.3.1.1.8 AUDIO_FMT_TDM_LEFT_J {#23118-audio_fmt_tdm_left_j}

<!-- source-page: 26; block: en-0196 -->

![ソース技術イラスト: 2.3.1.1.8 AUDIO_FMT_TDM_LEFT_J (p.) 26) 227 の](/docs/rockchip-audio/assets/en-p026-vector02.webp)

<!-- source-page: 26; block: en-0197 -->

###### 2.3.1.1.9 AUDIO_FMT_TDM_DSP_A {#23119-audio_fmt_tdm_dsp_a}

<!-- source-page: 26; block: en-0198 -->

![ソース技術イラスト: 2.3.1.1.9 AUDIO_FMT_TDM_DSP_A (p.) 26) 227 の](/docs/rockchip-audio/assets/en-p026-vector03.webp)

<!-- source-page: 26; block: en-0199 -->

###### 2.3.1.1.10 AUDIO_FMT_TDM_DSP_B {#231110-audio_fmt_tdm_dsp_b}

<!-- source-page: 26; block: en-0200 -->

![ソース技術イラスト:2.3.1.1.10 AUDIO_FMT_TDM_DSP_B (p.) 26) 227 の](/docs/rockchip-audio/assets/en-p026-vector04.webp)

<!-- source-page: 27; block: en-0201 -->

##### 2.3.1.2 マルチレーン {#2312-multi-lanes}

<!-- source-page: 27; block: en-0202 -->

マルチ レーン シナリオでは、チャネル配置は 2 CH を単位としてインターリーブされます。 2 つ以上のレーンがあるシナリオで、ピア データがレーンの順序で出力される場合は、デインターリーブが必要です。 API を直接呼び出して処理できます。

<!-- source-page: 27; block: en-0203 -->

以下は、TDM16 を例に使用してマルチレーンのチャンネルアレンジ関係について説明します。同じことは他のフォーマットに適用されます。

<!-- source-page: 27; block: en-0204 -->

###### 2.3.1.2.1 TDM16 x 1 {#23121-tdm16-x-1}

<!-- source-page: 27; block: en-0205 -->

![ソース技術イラスト: 2.3.1.2.1 TDM16 x 1 (p.) 27)](/docs/rockchip-audio/assets/en-p027-vector01.webp)

<!-- source-page: 27; block: en-0206 -->

###### 2.3.1.2.2 TDM16 x 2 {#23122-tdm16-x-2}

<!-- source-page: 27; block: en-0207 -->

![ソース技術イラスト: 2.3.1.2.2 TDM16 x 2 (p.) 27)](/docs/rockchip-audio/assets/en-p027-vector02.webp)

<!-- source-page: 27; block: en-0209 -->

###### 2.3.1.2.3 TDM16 x 3 {#23123-tdm16-x-3}

<!-- source-page: 27; block: en-0210 -->

![ソース技術イラスト: 2.3.1.2.3 TDM16 x 3 (p.) 27)](/docs/rockchip-audio/assets/en-p027-vector05.webp)

<!-- source-page: 28; block: en-0212 -->

###### 2.3.1.2.4 TDM16 x 4 {#23124-tdm16-x-4}

<!-- source-page: 28; block: en-0213 -->

![ソース技術イラスト: 2.3.1.2.4 TDM16 x 4 (p.) 28) の](/docs/rockchip-audio/assets/en-p028-vector01.webp)

<!-- source-page: 28; block: en-0215 -->

###### 2.3.1.2.5 順序とインターリーブ {#23125-order-vs-interleaved}

<!-- source-page: 28; block: en-0216 -->

注文されたフォーマットと対比する場合の対応する関係は、TDM16 x 2. を使用して記述されます。同じことは他のものに適用されます。

<!-- source-page: 28; block: en-0217 -->

図に示すように、ピアから送信される信号はLane上に順番に配置されます。 SAI はそれをインターリーブ方式で受信します。受信データの配置は図に示すとおりであり、順序付けられた形式で出力するにはデインターリーブする必要があります。

<!-- source-page: 28; block: en-0218 -->

![ソース技術的なイラスト: 2.3.1.2.5 注文対Interleaved (p.) 28) の](/docs/rockchip-audio/assets/en-p028-vector06.webp)

<!-- source-page: 28; block: en-0220 -->

図 2-4 順序とインターリーブの関係

<!-- source-page: 28; block: en-0221 -->

| CH0 | CH1 | CH2 | CH3 | CH4 | CH5 | CH6 | CH7 | CH8 | CH9 | CH10 | CH11 | CH12 | CH13 | CH14 | CH15 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CH16 | CH17 | CH18 | CH19 | CH20 | CH21 | CH22 | CH23 | CH24 | CH25 | CH26 | CH27 | CH28 | CH29 | CH30 | CH31 |

<!-- source-page: 28; block: en-0222 -->

![ソース技術的なイラスト: 2.3.1.2.5 注文対Interleaved (p.) 28) の](/docs/rockchip-audio/assets/en-p028-vector11.webp)

<!-- source-page: 28; block: en-0223 -->

| CH0 | CH1 | CH16 | CH17 | CH2 | CH3 | CH18 | CH19 | CH4 | CH5 | CH20 | CH21 | CH6 | CH7 | CH22 | CH23 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CH8 | CH9 | CH24 | CH25 | CH10 | CH11 | CH26 | CH27 | CH12 | CH13 | CH28 | CH29 | CH14 | CH15 | CH30 | CH31 |

<!-- source-page: 28; block: en-0224 -->

図 2-5 デインターリーブ

<!-- source-page: 29; block: en-0225 -->

##### 2.3.1.3 複数の SAI の結合 {#2313-multi-sai-combined}

<!-- source-page: 29; block: en-0226 -->

複数の SAI を 1 つの SAI に結合して使用することをサポートし、レーン機能を拡張します。

<!-- source-page: 29; block: en-0227 -->

1 つのマスター、複数のスレーブのメカニズムに基づいて、SoC は内部でクロック信号共有を提供します。

<!-- source-page: 29; block: en-0228 -->

マスター SAI のみがインターフェイス クロックを提供します。ハードウェアのレイアウトに注意してください。

<!-- source-page: 29; block: en-0229 -->

SAI V5 はオーディオ ストリームのマージをサポートしています (以前のバージョンは DMA 経由でオーディオ ストリームをマージしていました)

<!-- source-page: 29; block: en-0230 -->

例:SAI0 + SAI1 + SAI2 フォーム I2S 8TX

<!-- source-page: 29; block: en-0231 -->

![ソース技術イラスト:2.3.1.3 複合SAI(p) 29)](/docs/rockchip-audio/assets/en-p029-vector04.webp)

<!-- source-page: 29; block: en-0232 -->

##### 2.3.1.4 スロットマスク {#2314-slot-mask}

<!-- source-page: 29; block: en-0233 -->

SAI はスロット マスクをサポートします。マスク ビットを設定することで、対応するスロットからのデータを無視できます。

<!-- source-page: 29; block: en-0234 -->

例1:TDM16 x 1 マスク最後の2スロット付き

<!-- source-page: 29; block: en-0235 -->

![ソース技術的なイラスト: 2.3.1.4 スロット マスク (p.) 29)](/docs/rockchip-audio/assets/en-p029-vector05.webp)

<!-- source-page: 29; block: en-0236 -->

例2:TDM16 x 2 マスク最後の2スロット付き

<!-- source-page: 29; block: en-0237 -->

![ソース技術的なイラスト: 2.3.1.4 スロット マスク (p.) 29)](/docs/rockchip-audio/assets/en-p029-vector06.webp)

<!-- source-page: 29; block: en-0238 -->

注:

<!-- source-page: 29; block: en-0239 -->

スロット マスクはすべてのレーンに同時に作用するため、マルチ レーンのシナリオで使用する場合は注意してください。

<!-- source-page: 30; block: en-0240 -->

##### 2.3.1.5 スロット幅の設定 {#2315-slot-width-settings}

<!-- source-page: 30; block: en-0241 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、スロット幅 | 整数 | デフォルトのスロット幅は 32 ビットです |

<!-- source-page: 30; block: en-0242 -->

例: スロット幅は 16 ビットで、通常は bt シナリオで使用され、I2S の bclk-fs プロパティと同等です。

<!-- source-page: 30; block: en-0243 -->

```text
&sai0 {
        rockchip,slot-width = <16>;
};
```

<!-- source-page: 30; block: en-0244 -->

##### 2.3.1.6 データラインフルマッピング設定 {#2316-data-line-full-mapping-settings}

<!-- source-page: 30; block: en-0245 -->

ハードウェアは任意のデータ ラインに接続できます。対応するプロパティを設定してチャネルの順序を修正するか、パス sel を使用して選択または正確さを確認します。

<!-- source-page: 30; block: en-0246 -->

| 財産 | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、sai-tx-route |  | デフォルト注文: SDO0 &#124; SDO1 &#124; SDO2 &#124; SDO3 |
| ロックチップ、sai-rx-route |  | デフォルト注文: SDI0&#124; SDI1 &#124; SDI2 &#124; SDI3 |

<!-- source-page: 30; block: en-0247 -->

例: 再生チャンネルの注文は "SDO3 &#124; SDO2 &#124; SDO1 &#124; SDO0"

<!-- source-page: 30; block: en-0248 -->

```text
&sai0 {
        rockchip,sai-tx-route = <3 2 1 0>;
};
```

<!-- source-page: 30; block: en-0249 -->

##### 2.3.1.7 マルチレーン設定 {#2317-multi-lanes-settings}

<!-- source-page: 30; block: en-0250 -->

このプロパティは主に複数レーン TDM に使用されます。レーン sel を介して選択または正確性をチェックすることもできます。

<!-- source-page: 30; block: en-0251 -->

| 財産 | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、tdm-tx-lanes | 整数 | デフォルトの1レーン |
| ロックチップ、tdm-rx レーン | 整数 | デフォルトの1レーン |

<!-- source-page: 30; block: en-0252 -->

例：tdm-tx×4、tdm-rx×2

<!-- source-page: 30; block: en-0253 -->

```text
&sai0 {
        rockchip,tdm-tx-lanes = <4>;
        rockchip,tdm-rx-lanes = <2>;
};
```

<!-- source-page: 31; block: en-0254 -->

##### 2.3.1.8 待ち時間 {#2318-wait-time}

<!-- source-page: 31; block: en-0255 -->

このプロパティは主にスレーブ モードのタイムアウト メカニズムに使用されます。ペリフェラル クロックが失われると、ASoC フレームワークはデフォルトで 10 秒後にタイムアウトして復帰します。このプロパティは、待ち時間を短縮し、エクスペリエンスを最適化するように構成できます。バッファ時間以上に設定することをお勧めします。

<!-- source-page: 31; block: en-0256 -->

| 財産 | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、sai-tx-待機時間-ms | 整数 | デフォルトの 10 秒 |
| ロックチップ、sai-rx-待機時間-ms | 整数 | デフォルトの 10 秒 |

<!-- source-page: 31; block: en-0257 -->

例: バッファ時間 40ms、待ち時間 50ms

<!-- source-page: 31; block: en-0258 -->

```text
&sai0 {
        rockchip,sai-tx-wait-time-ms = <50>;
        rockchip,sai-rx-wait-time-ms = <50>;
};
```

<!-- source-page: 31; block: en-0259 -->

##### 2.3.1.9 mclkout / mclkin {#2319-mclkout--mclkin}

<!-- source-page: 31; block: en-0260 -->

mclk は、ピンを共有する mclkout および mclkin 関数をサポートします。 sai マスター/スレーブ モードと組み合わせた使用シナリオについて説明します。ペリフェラルが mclk を必要としない場合は、接続を省略できます。

<!-- source-page: 31; block: en-0261 -->

| サイ | マックルク | 説明 |
| --- | --- | --- |
| マスター | アウト | SoC はペリフェラルにクロックを提供します |
| マスター | で | sai は外部 mclkin クロックを使用します。典型的なアプリケーション: オーディオ クロックと同じソース |
| 奴隷 | アウト | ペリフェラルはマスター モードで動作し、SoC によって提供される mclk |
| 奴隷 | で | 適用シナリオなし |

<!-- source-page: 31; block: en-0262 -->

例: mclkout

<!-- source-page: 31; block: en-0263 -->

```text
rk817_codec: codec {
        #sound-dai-cells = <0>;
        compatible = "rockchip,rk817-codec";
        clocks = <&mclkout_sai0>;
        clock-names = "mclk";
        assigned-clocks = <&mclkout_sai0>;
        assigned-clock-rates = <12288000>;
        pinctrl-names = "default";
        pinctrl-0 = <&i2s0m0_mclk>;
        hp-volume = <20>;
        spk-volume = <3>;
        mic-in-differential;
        status = "okay";
};
```

<!-- source-page: 32; block: en-0265 -->

例: mclkin

<!-- source-page: 32; block: en-0266 -->

```text
&sai0 {
        assigned-clocks = <&cru CLK_SAI0>;
        assigned-clock-parents = <&mclkin_i2s0>;
        pinctrl-0 = <&sai0_sdi
                     &sai0_sdo
                     &sai0_lrck
                     &sai0_sclk
                     &sai0_mclk>;
};
&mclkin_sai0 {
        clock-frequency = <24576000>;
        status = "okay";
};
```

<!-- source-page: 32; block: en-0267 -->

##### 2.3.1.10 コントロール {#23110-controls}

<!-- source-page: 32; block: en-0268 -->

amixer または tinymix を介して、モード、プロトコル、機能などを簡単に表示および設定できます。

<!-- source-page: 32; block: en-0269 -->

```text
# amixer  -c 0 controls
numid=34,iface=MIXER,name='SAI2 Clk Auto Switch'
numid=5,iface=MIXER,name='SAI2 Receive Mono Slot Select'
numid=6,iface=MIXER,name='SAI2 Receive Mono Switch'
numid=29,iface=MIXER,name='SAI2 Receive PATH0 Source Select'
numid=28,iface=MIXER,name='SAI2 Receive PATH1 Source Select'
numid=27,iface=MIXER,name='SAI2 Receive PATH2 Source Select'
numid=26,iface=MIXER,name='SAI2 Receive PATH3 Source Select'
numid=4,iface=MIXER,name='SAI2 Receive SDIx Select'
numid=2,iface=MIXER,name='SAI2 Receive Start Mode Sel'
numid=11,iface=MIXER,name='SAI2 SDI0 Loopback I2S LR Channel Sel'
numid=15,iface=MIXER,name='SAI2 SDI0 Loopback I2S LR Switch'
numid=19,iface=MIXER,name='SAI2 SDI0 Loopback Src Select'
numid=23,iface=MIXER,name='SAI2 SDI0 Loopback Switch'
numid=10,iface=MIXER,name='SAI2 SDI1 Loopback I2S LR Channel Sel'
numid=14,iface=MIXER,name='SAI2 SDI1 Loopback I2S LR Switch'
numid=18,iface=MIXER,name='SAI2 SDI1 Loopback Src Select'
numid=22,iface=MIXER,name='SAI2 SDI1 Loopback Switch'
numid=9,iface=MIXER,name='SAI2 SDI2 Loopback I2S LR Channel Sel'
numid=13,iface=MIXER,name='SAI2 SDI2 Loopback I2S LR Switch'
numid=17,iface=MIXER,name='SAI2 SDI2 Loopback Src Select'
numid=21,iface=MIXER,name='SAI2 SDI2 Loopback Switch'
numid=8,iface=MIXER,name='SAI2 SDI3 Loopback I2S LR Channel Sel'
numid=12,iface=MIXER,name='SAI2 SDI3 Loopback I2S LR Switch'
numid=16,iface=MIXER,name='SAI2 SDI3 Loopback Src Select'
numid=20,iface=MIXER,name='SAI2 SDI3 Loopback Switch'
numid=25,iface=MIXER,name='SAI2 Sync In Switch'
numid=24,iface=MIXER,name='SAI2 Sync Out Switch'
numid=7,iface=MIXER,name='SAI2 Transmit Mono Switch'
numid=33,iface=MIXER,name='SAI2 Transmit SDO0 Source Select'
numid=32,iface=MIXER,name='SAI2 Transmit SDO1 Source Select'
numid=31,iface=MIXER,name='SAI2 Transmit SDO2 Source Select'
numid=30,iface=MIXER,name='SAI2 Transmit SDO3 Source Select'
numid=3,iface=MIXER,name='SAI2 Transmit SDOx Select'
numid=1,iface=MIXER,name='SAI2 Transmit Start Mode Sel'
numid=35,iface=PCM,name='SAI2 PCM Read Wait Time MS'
numid=36,iface=PCM,name='SAI2 PCM Write Wait Time MS'
```

<!-- source-page: 33; block: en-0271 -->

###### 2.3.1.10.1 パス選択 {#231101-path-sel}

<!-- source-page: 33; block: en-0272 -->

SAIは、PATH0~3の順番でデータを送信します。1レーンが有効になっていると、PATH0が使用されます。2レーンが有効になっていると、PATH0/1が使用されます。

<!-- source-page: 33; block: en-0273 -->

PATHx と SDx は完全にマッピングされています。 SDIx / SDOx を選択してデータをルーティングし、柔軟なハードウェア接続を提供できます。

<!-- source-page: 33; block: en-0274 -->

```text
numid=29,iface=MIXER,name='SAI2 Receive PATH0 Source Select'
numid=28,iface=MIXER,name='SAI2 Receive PATH1 Source Select'
numid=27,iface=MIXER,name='SAI2 Receive PATH2 Source Select'
numid=26,iface=MIXER,name='SAI2 Receive PATH3 Source Select'
numid=33,iface=MIXER,name='SAI2 Transmit SDO0 Source Select'
numid=32,iface=MIXER,name='SAI2 Transmit SDO1 Source Select'
numid=31,iface=MIXER,name='SAI2 Transmit SDO2 Source Select'
numid=30,iface=MIXER,name='SAI2 Transmit SDO3 Source Select'
```

<!-- source-page: 33; block: en-0275 -->

例:SAI2 4CH I2S 形式のデータ出力を SDO2/3 からフォーマット

<!-- source-page: 33; block: en-0276 -->

```text
# amixer cset iface=MIXER,name='SAI2 Transmit SDO2 Source Select' "From PATH0"
numid=31,iface=MIXER,name='SAI2 Transmit SDO2 Source Select'
  ; type=ENUMERATED,access=rw------,values=1,items=4
  ; Item #0 'From PATH0'
  ; Item #1 'From PATH1'
  ; Item #2 'From PATH2'
  ; Item #3 'From PATH3'
  : values=0
# amixer cset iface=MIXER,name='SAI2 Transmit SDO3 Source Select' "From PATH1"
numid=30,iface=MIXER,name='SAI2 Transmit SDO3 Source Select'
  ; type=ENUMERATED,access=rw------,values=1,items=4
  ; Item #0 'From PATH0'
  ; Item #1 'From PATH1'
  ; Item #2 'From PATH2'
  ; Item #3 'From PATH3'
  : values=1
```

<!-- source-page: 33; block: en-0277 -->

例:SAI2 2CH I2S 形式のデータ入力 SDI3

<!-- source-page: 34; block: en-0278 -->

```text
# amixer cset iface=MIXER,name='SAI2 Receive PATH0 Source Select' "From SDI3"
numid=29,iface=MIXER,name='SAI2 Receive PATH0 Source Select'
  ; type=ENUMERATED,access=rw------,values=1,items=4
  ; Item #0 'From SDI0'
  ; Item #1 'From SDI1'
  ; Item #2 'From SDI2'
  ; Item #3 'From SDI3'
  : values=3
```

<!-- source-page: 34; block: en-0279 -->

###### 2.3.1.10.2 レーン選択 {#231102-lanes-sel}

<!-- source-page: 34; block: en-0280 -->

N レーンを使用するには、SDO および SDI レーンの数を選択します。デフォルトは「自動」モードです。 I2S フォーマットでは、1 レーンあたり 2ch を基準に自動的に有効になります。 TDM モードでは、このモードでは 1 つのレーンのみが使用されます。複数レーンの TDM が必要な場合は、コントローラーが動作する前に N レーンを構成します。

<!-- source-page: 34; block: en-0281 -->

```text
numid=4,iface=MIXER,name='SAI2 Receive SDIx Select'
numid=3,iface=MIXER,name='SAI2 Transmit SDOx Select'
```

<!-- source-page: 34; block: en-0282 -->

例: TDM-TX: 2 レーン TDM-RX: 4 レーン

<!-- source-page: 34; block: en-0283 -->

```text
# amixer -c 0 cset iface=MIXER,name='SAI2 Transmit SDOx Select' "SDOx2"
numid=3,iface=MIXER,name='SAI2 Transmit SDOx Select'
  ; type=ENUMERATED,access=rw------,values=1,items=5
  ; Item #0 'Auto'
  ; Item #1 'SDOx1'
  ; Item #2 'SDOx2'
  ; Item #3 'SDOx3'
  ; Item #4 'SDOx4'
  : values=2
# amixer -c 0 cset iface=MIXER,name='SAI2 Receive SDIx Select' "SDIx4"
numid=4,iface=MIXER,name='SAI2 Receive SDIx Select'
  ; type=ENUMERATED,access=rw------,values=1,items=5
  ; Item #0 'Auto'
  ; Item #1 'SDIx1'
  ; Item #2 'SDIx2'
  ; Item #3 'SDIx3'
  ; Item #4 'SDIx4'
  : values=4
```

<!-- source-page: 34; block: en-0284 -->

###### 2.3.1.10.3 ループバック選択 {#231103-loopback-sel}

<!-- source-page: 34; block: en-0285 -->

レーンレベルでデジタルループバックをサポートします。 SDOx から SDIx のソースを選択します。ハードウェア接続は必要ありません。

<!-- source-page: 35; block: en-0286 -->

```text
numid=19,iface=MIXER,name='SAI2 SDI0 Loopback Src Select'
numid=23,iface=MIXER,name='SAI2 SDI0 Loopback Switch'
numid=18,iface=MIXER,name='SAI2 SDI1 Loopback Src Select'
numid=22,iface=MIXER,name='SAI2 SDI1 Loopback Switch'
numid=17,iface=MIXER,name='SAI2 SDI2 Loopback Src Select'
numid=21,iface=MIXER,name='SAI2 SDI2 Loopback Switch'
numid=16,iface=MIXER,name='SAI2 SDI3 Loopback Src Select'
numid=20,iface=MIXER,name='SAI2 SDI3 Loopback Switch'
```

<!-- source-page: 35; block: en-0287 -->

例:SDI1のループバック信号はSDO3から来ます

<!-- source-page: 35; block: en-0288 -->

```text
# amixer -c 0 cset iface=MIXER,name='SAI2 SDI0 Loopback Src Select' "From SDO3"
numid=19,iface=MIXER,name='SAI2 SDI0 Loopback Src Select'
  ; type=ENUMERATED,access=rw------,values=1,items=4
  ; Item #0 'From SDO0'
  ; Item #1 'From SDO1'
  ; Item #2 'From SDO2'
  ; Item #3 'From SDO3'
  : values=3
```

<!-- source-page: 35; block: en-0289 -->

SAI-V3 以降、i2s 1mic + 1lp ループバックの組み合わせがサポートされます。チップ サポートとは、SAI サポート リストを指します。

<!-- source-page: 35; block: en-0290 -->

```text
numid=11,iface=MIXER,name='SAI2 SDI0 Loopback I2S LR Channel Sel'
numid=15,iface=MIXER,name='SAI2 SDI0 Loopback I2S LR Switch'
numid=10,iface=MIXER,name='SAI2 SDI1 Loopback I2S LR Channel Sel'
numid=14,iface=MIXER,name='SAI2 SDI1 Loopback I2S LR Switch'
numid=9,iface=MIXER,name='SAI2 SDI2 Loopback I2S LR Channel Sel'
numid=13,iface=MIXER,name='SAI2 SDI2 Loopback I2S LR Switch'
numid=8,iface=MIXER,name='SAI2 SDI3 Loopback I2S LR Channel Sel'
numid=12,iface=MIXER,name='SAI2 SDI3 Loopback I2S LR Switch'
```

<!-- source-page: 35; block: en-0291 -->

例: I2S 左チャネル MIC データ + 右チャネル ループバック データ

<!-- source-page: 35; block: en-0292 -->

```text
# amixer -c 0 cset iface=MIXER,name='SAI2 SDI0 Loopback I2S LR Channel Sel' "L:M IC R:LP"
numid=11,iface=MIXER,name='SAI2 SDI0 Loopback I2S LR Channel Sel'
  ; type=ENUMERATED,access=rw------,values=1,items=2
  ; Item #0 'L:MIC R:LP'
  ; Item #1 'L:LP R:MIC'
  : values=0
```

<!-- source-page: 35; block: en-0293 -->

#### 2.3.2 ASRC {#232-asrc}

<!-- source-page: 35; block: en-0294 -->

現在、マルチコーデック ドライバーを使用して ASRC をオーディオ ストリームに統合します。

<!-- source-page: 36; block: en-0295 -->

##### 2.3.2.1 サウンドカードの構成 {#2321-sound-card-configuration}

<!-- source-page: 36; block: en-0296 -->

1. 設定を有効にする

<!-- source-page: 36; block: en-0297 -->

```text
CONFIG_SND_SOC_ROCKCHIP_ASRC=y
```

<!-- source-page: 36; block: en-0298 -->

2. サウンド カードが正常に構成されると、2 つのデバイスが生成されます。サウンドカード 0 を例に挙げます。

<!-- source-page: 36; block: en-0299 -->

| サウンドカードデバイス | 説明 |
| --- | --- |
| ハードウェア:0,0 | asrcなし |
| ハードウェア:0,1 | asrcあり |

<!-- source-page: 36; block: en-0300 -->

例 1: SAI(スレーブ) -&gt; ASRC -&gt; MEM

<!-- source-page: 36; block: en-0301 -->

```text
sai0-asrc-sound {
    compatible = "rockchip,multicodecs-card";
    rockchip,card-name = "rockchip,sai0-asrc";
    rockchip,mclk-fs = <256>;
    rockchip,format = "i2s";
    rockchip,cpu = <&sai0>;
    rockchip,asrc = <&asrc0>;
    rockchip,codec = <&dummy_codec>;
    rockchip,bitclock-master = <&dummy_codec>;
    rockchip,frame-master = <&dummy_codec>;
    rockchip,audio-routing =
        "Dummy Playback", "SAI0 Playback",
        "SAI0 Capture", "Dummy Capture",
        "SAI0 Playback", "ASRC0 Playback",
        "ASRC0 Capture", "SAI0 Capture";
};
```

<!-- source-page: 36; block: en-0302 -->

例 2: SPDIFRX -&gt; ASRC -&gt; MEM

<!-- source-page: 36; block: en-0303 -->

```text
spdifrx0-asrc-sound {
    compatible = "rockchip,multicodecs-card";
    rockchip,card-name = "spdifrx0-asrc";
    rockchip,cpu = <&spdif_rx0>;
    rockchip,asrc = <&asrc0>;
    rockchip,codec = <&dummy_codec>;
    rockchip,audio-routing =
        "Dummy Capture", "Dummy Capture",
        "ASRC0 Capture", "SPDIF_RX0 Capture";
};
```

<!-- source-page: 37; block: en-0304 -->

##### 2.3.2.2 リサンプル設定 {#2322-resample-settings}

<!-- source-page: 37; block: en-0305 -->

次のように、リサンプル クロックを 48K に設定します。

<!-- source-page: 37; block: en-0306 -->

```text
amixer -c 0 sset 'ASRC0 SET RESAMPLE RATE' 48000
```

<!-- source-page: 37; block: en-0307 -->

##### 2.3.2.3 クロックソースの設定 {#2323-clock-source-settings}

<!-- source-page: 37; block: en-0308 -->

ASRC の SRC/DST トラッキング クロック ソースを設定します。 SRC/DST は、ローカル クロックと外部クロックを任意に組み合わせて使用​​できます。

<!-- source-page: 37; block: en-0309 -->

例1:ASRCのSRCクロックはSAI0から来ており、DSTクロックはASRCから来ます。 ASRCはSAI0とローカルクロック間の非同期処理を処理します。

<!-- source-page: 37; block: en-0310 -->

```text
amixer -c 0 sset 'ASRC0 RX LINK DAI Select' 'sai0'
amixer -c 0 sset 'ASRC0 TX LINK DAI Select' 'asrc0'
```

<!-- source-page: 37; block: en-0311 -->

例2: ASRCのSRCクロックはSAI0から来ています。DSTクロックはSAI2から来ます。ASRCはSAI0とSAI2間の非同期処理を処理します。

<!-- source-page: 37; block: en-0312 -->

```text
amixer -c 0 sset 'ASRC0 RX LINK DAI Select' 'sai0'
amixer -c 0 sset 'ASRC0 TX LINK DAI Select' 'sai2'
```

<!-- source-page: 37; block: en-0313 -->

##### 2.3.2.4 録音 {#2324-recording}

<!-- source-page: 37; block: en-0314 -->

```text
amixer -c 0 sset 'ASRC0 SET RESAMPLE RATE' 48000
amixer -c 0 sset 'ASRC0 RX LINK DAI Select' 'sai0'
amixer -c 0 sset 'ASRC0 TX LINK DAI Select' 'asrc0'
arecord -D hw:0,1 --period-size=1024 --buffer-size=4096 -r 48000 -c 2 -f s16_le r.wav
```

<!-- source-page: 37; block: en-0315 -->

##### 2.3.2.5 再生 {#2325-playback}

<!-- source-page: 37; block: en-0316 -->

```text
amixer -c 0 sset 'ASRC0 SET RESAMPLE RATE' 48000
amixer -c 0 sset 'ASRC0 RX LINK DAI Select' 'asrc0'
amixer -c 0 sset 'ASRC0 TX LINK DAI Select' 'sai0'
aplay -D hw:0,1 --period-size=1024 --buffer-size=4096 r.wav
```

<!-- source-page: 38; block: en-0317 -->

#### 2.3.3 I2S {#233-i2s}

<!-- source-page: 38; block: en-0318 -->

##### 2.3.3.1 プロトコルフォーマットの構成 {#2331-protocol-format-configuration}

<!-- source-page: 38; block: en-0319 -->

プロトコルフォーマットの設定は、マシンドライバーを介してDTSを解析し、コントローラのプロトコル形式を設定するためにAPI set_fmtを呼び出すことで実現されます。 シンプルなカードについては、シンプルなカードセクションを参照してください。

<!-- source-page: 38; block: en-0320 -->

##### 2.3.3.2 マスター/スレーブ構成 {#2332-master--slave-configuration}

<!-- source-page: 38; block: en-0321 -->

マスター/スレーブ構成は、マシンドライバーを介してDTSを解析し、コントローラのプロトコルフォーマットを設定するためにAPI set_fmtを呼び出して実行されます。 シンプルなカードについては、シンプルなカードセクションを参照してください。

<!-- source-page: 38; block: en-0322 -->

##### 2.3.3.3 クロック位相反転構成 {#2333-clock-phase-inversion-configuration}

<!-- source-page: 38; block: en-0323 -->

クロックフェーズの反転設定は、マシンドライバーを介してDTSを解析し、コントローラのプロトコルフォーマットを設定するためにAPI set_fmtを呼び出すことで実現されます。 シンプルなカードについては、シンプルなカードセクションを参照してください。

<!-- source-page: 38; block: en-0324 -->

##### 2.3.3.4 bclk-fs 設定 {#2334-bclk-fs-configuration}

<!-- source-page: 38; block: en-0325 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、bclk-fs | 整数 | bclk のデフォルト値はサンプリング レートの 64 倍です。 |

<!-- source-page: 38; block: en-0326 -->

例: bclk はサンプリング レートの 32 倍です

<!-- source-page: 38; block: en-0327 -->

```text
&i2s0 {
        rockchip,bclk-fs = <32>;
};
```

<!-- source-page: 38; block: en-0328 -->

##### 2.3.3.5 高精度クロック構成 {#2335-high-precision-clock-configuration}

<!-- source-page: 38; block: en-0329 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、mclk-calibrate | ブール値 | 高精度のクロックとクロック補正をサポートしています。オーディオクロック補正を参照してください。 |

<!-- source-page: 39; block: en-0330 -->

##### 2.3.3.6 待ち時間 {#2336-wait-time}

<!-- source-page: 39; block: en-0331 -->

このプロパティは主にスレーブ モードのタイムアウト メカニズムに使用されます。ペリフェラル クロックが失われると、ASoC フレームワークはデフォルトで 10 秒後にタイムアウトして復帰します。このプロパティは、待ち時間を短縮し、エクスペリエンスを最適化するように構成できます。バッファ時間以上に設定することをお勧めします。

<!-- source-page: 39; block: en-0332 -->

| 財産 | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、i2s-tx-待ち時間-ミリ秒 | 整数 | デフォルトの 10 秒 |
| ロックチップ、i2s-rx-待機時間-ミリ秒 | 整数 | デフォルトの 10 秒 |

<!-- source-page: 39; block: en-0333 -->

例: バッファ時間 40ms、待ち時間 50ms

<!-- source-page: 39; block: en-0334 -->

```text
&i2s0 {
        rockchip,i2s-tx-wait-time-ms = <50>;
        rockchip,i2s-rx-wait-time-ms = <50>;
};
```

<!-- source-page: 39; block: en-0335 -->

##### 2.3.3.7 その他 {#2337-others}

<!-- source-page: 39; block: en-0336 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、ノンマシンエンジン | ブール値 | マルチ DAI に使用されます。コンボ DAI ドライバーを参照してください。 |
| ロックチップ、再生専用 | ブール値 | 再生機能のみをサポートします |
| ロックチップ、キャプチャー専用 | ブール値 | キャプチャ機能のみサポート |

<!-- source-page: 39; block: en-0337 -->

##### 2.3.3.8 mclkout / mclkin {#2338-mclkout--mclkin}

<!-- source-page: 39; block: en-0338 -->

mclk は、ピンを共有する mclkout および mclkin 関数をサポートします。 i2s マスター/スレーブ モードと組み合わせた使用シナリオについて説明します。ペリフェラルが mclk を必要としない場合は、接続を省略できます。

<!-- source-page: 39; block: en-0339 -->

| i2s | マックルク | 説明 |
| --- | --- | --- |
| マスター | アウト | SoC はペリフェラルにクロックを提供します |
| マスター | で | i2s は外部 mclkin クロックを使用します。典型的なアプリケーション: オーディオ クロックと同じソース |
| 奴隷 | アウト | ペリフェラルはマスター モードで動作し、SoC によって提供される mclk |
| 奴隷 | で | 適用シナリオなし |

<!-- source-page: 39; block: en-0340 -->

例: mclkout

<!-- source-page: 39; block: en-0341 -->

```text
rk817_codec: codec {
        #sound-dai-cells = <0>;
        compatible = "rockchip,rk817-codec";
        clocks = <&mclkout_i2s0>;
        clock-names = "mclk";
        assigned-clocks = <&mclkout_i2s0>;
        assigned-clock-rates = <12288000>;
        pinctrl-names = "default";
        pinctrl-0 = <&i2s0m0_mclk>;
        hp-volume = <20>;
        spk-volume = <3>;
        mic-in-differential;
        status = "okay";
};
```

<!-- source-page: 40; block: en-0343 -->

例: mclkin

<!-- source-page: 40; block: en-0344 -->

```text
&i2s3_2ch {
        assigned-clocks = <&cru CLK_I2S3_2CH>;
        assigned-clock-parents = <&mclkin_i2s3>;
        pinctrl-0 = <&i2s3_sdi
                     &i2s3_sdo
                     &i2s3_lrck
                     &i2s3_sclk
                     &i2s3_mclk>;
};
&mclkin_i2s3 {
        clock-frequency = <24576000>;
        status = "okay";
};
```

<!-- source-page: 40; block: en-0345 -->

詳細は、kernel/Documentation/devicetree/bindings/sound/rockchip-i2s.txtをご覧ください。

<!-- source-page: 40; block: en-0346 -->

#### 2.3.4 I2S-TDM {#234-i2s-tdm}

<!-- source-page: 40; block: en-0347 -->

I2S コントローラーでサポートされる機能に加えて、I2S-TDM コントローラーでは次の機能のサポートも追加されます。

<!-- source-page: 41; block: en-0348 -->

##### 2.3.4.1 TX/RX クロック共有構成 {#2341-txrx-clock-sharing-configuration}

<!-- source-page: 41; block: en-0349 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、clk-trcm | 0 | TX/RX は論理的に独立しており、独自のクロックを使用します。IO には 2 セットのクロックがあります。 |
| ロックチップ、clk-trcm | 1 | TX/RXは、論理的に同期され、TXの時計を共有しています。 IOにTXの時計だけがあります |
| ロックチップ、clk-trcm | 2 | TX/RXは、論理的に同期され、RXの時計を共有しています。 IOにRXの時計だけがあります |

<!-- source-page: 41; block: en-0350 -->

例：送信クロックモードを共有するように設定します。

<!-- source-page: 41; block: en-0351 -->

```text
&i2s0 {
        rockchip,clk-trcm = <1>;
};
```

<!-- source-page: 41; block: en-0352 -->

##### 2.3.4.2 データレーンのリマッピング構成 {#2342-data-lane-remapping-configuration}

<!-- source-page: 41; block: en-0353 -->

ハードウェア設計は任意の SDOx/SDIx に接続でき、ソフトウェアは PATHx と SDOx/SDIx の間の関係を再マッピングできます。

<!-- source-page: 41; block: en-0354 -->

| 財産 | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、i2s-tx ルート | &lt;int int int&gt; | デフォルト注文: SDO0 &#124; SDO1 &#124; SDO2 &#124; SDO3 |
| ロックチップ、i2s-rx ルート | &lt;int int int&gt; | デフォルト注文: SDI0&#124; SDI1 &#124; SDI2 &#124; SDI3 |

<!-- source-page: 41; block: en-0355 -->

例:再生チャンネルの注文は「SDO3 &#124; SDO2 &#124; SDO1 &#124; SDO0」として整理されます。

<!-- source-page: 41; block: en-0356 -->

```text
&i2s0 {
        rockchip,i2s-tx-route = <3 2 1 0>;
};
```

<!-- source-page: 41; block: en-0357 -->

##### 2.3.4.3 TDMハーフフレームモードの設定 {#2343-tdm-half-frame-mode-configuration}

<!-- source-page: 41; block: en-0358 -->

| 財産 | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、tdm-fsync-ハーフフレーム | ブール値 | TDM I2S モードでは、フレーム クロックはハーフ フレーム フォーマットとロング フレーム フォーマットの両方をサポートします。デフォルトはロング フレーム フォーマットです。 |

<!-- source-page: 41; block: en-0359 -->

例：ハーフフレームフォーマット

<!-- source-page: 42; block: en-0360 -->

```text
&i2s0 {
        rockchip,tdm-fsync-half-frame;
};
```

<!-- source-page: 42; block: en-0361 -->

##### 2.3.4.4 TDM スロットの構成 {#2344-tdm-slots-configuration}

<!-- source-page: 42; block: en-0362 -->

ドライバーは、API set_tdm_slot を実装しており、マシンドライバーは DTS プロパティを解析し、API set_tdm_slot を呼び出して、対応するコントローラのスロットを設定します。シンプルなカードについては、セクションのシンプルなカードを参照してください。

<!-- source-page: 42; block: en-0363 -->

##### 2.3.4.5 mclkout / mclkin {#2345-mclkout--mclkin}

<!-- source-page: 42; block: en-0364 -->

mclk は、ピンを共有する mclkout および mclkin 関数をサポートします。 i2stdm マスター/スレーブ モードと組み合わせた使用シナリオについて説明します。ペリフェラルが mclk を必要としない場合は、接続を省略できます。

<!-- source-page: 42; block: en-0365 -->

| i2stdm | マックルク | 説明 |
| --- | --- | --- |
| マスター | アウト | SoC はペリフェラルにクロックを提供します |
| マスター | で | i2stdm は外部 mclkin クロックを使用します。典型的なアプリケーション: オーディオ クロックと同じソース |
| 奴隷 | アウト | ペリフェラルはマスター モードで動作し、SoC によって提供される mclk |
| 奴隷 | で | 適用シナリオなし |

<!-- source-page: 42; block: en-0366 -->

例: mclkout

<!-- source-page: 42; block: en-0367 -->

```text
rk817_codec: codec {
        #sound-dai-cells = <0>;
        compatible = "rockchip,rk817-codec";
        clocks = <&mclkout_i2s0>;
        clock-names = "mclk";
        assigned-clocks = <&mclkout_i2s0>;
        assigned-clock-rates = <12288000>;
        pinctrl-names = "default";
        pinctrl-0 = <&i2s0m0_mclk>;
        hp-volume = <20>;
        spk-volume = <3>;
        mic-in-differential;
        status = "okay";
};
```

<!-- source-page: 42; block: en-0368 -->

例: mclkin

<!-- source-page: 42; block: en-0369 -->

```text
&i2s0_8ch {
        assigned-clocks = <&cru CLK_I2S0_8CH_TX>, <&cru CLK_I2S0_8CH_RX>;
        assigned-clock-parents = <&mclkin_i2s0>, <&mclkin_i2s0>;
        pinctrl-0 = <&i2s0_sdi0
                     &i2s0_sdo0
                     &i2s0_lrck
                     &i2s0_sclk
                     &i2s0_mclk>;
};
&mclkin_i2s0 {
        clock-frequency = <24576000>;
        status = "okay";
};
```

<!-- source-page: 43; block: en-0371 -->

詳細は、カーネル/ドキュメント/デバイスツリー/バインド/サウンド/ロックチップ、i2s-tdm.txt をご覧ください。

<!-- source-page: 43; block: en-0372 -->

#### 2.3.5 PDM {#235-pdm}

<!-- source-page: 43; block: en-0373 -->

##### 2.3.5.1 データレーンのリマッピング設定 {#2351-data-lane-remapping-configuration}

<!-- source-page: 43; block: en-0374 -->

ハードウェア設計は任意の SDIx に接続でき、ソフトウェアは PATHx と SDIx の間の関係を再マッピングできます。

<!-- source-page: 43; block: en-0375 -->

| 財産 | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、パスマップ | &lt;int int int&gt; | デフォルト注文: SDI0 &#124; SDI1 &#124; SDI2 &#124; SDI3 |

<!-- source-page: 43; block: en-0376 -->

例:「SDI3 &#124; SDI2 &#124; SDI1 &#124; SDI0」として配置された録画チャンネルの順序

<!-- source-page: 43; block: en-0377 -->

```text
&pdm_8ch {
        rockchip,path-map = <3 2 1 0>;
};
```

<!-- source-page: 43; block: en-0378 -->

##### 2.3.5.2 高精度クロック構成 {#2352-high-precision-clock-configuration}

<!-- source-page: 43; block: en-0379 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、mclk-calibrate | ブール値 | 高精度のクロックとクロック補正をサポートしています。オーディオクロック補正を参照してください。 |

<!-- source-page: 43; block: en-0380 -->

##### 2.3.5.3 その他 {#2353-others}

<!-- source-page: 43; block: en-0381 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、ノンマシンエンジン | ブール値 | マルチ DAI に使用されます。コンボ DAI ドライバーを参照してください。 |

<!-- source-page: 43; block: en-0382 -->

詳細は、カーネル/ドキュメント/デバイスツリー/バインド/サウンド/ロックチップ、pdm.txt をご覧ください。

<!-- source-page: 44; block: en-0383 -->

#### 2.3.6 Dコーデック {#236-dcodec}

<!-- source-page: 44; block: en-0384 -->

##### 2.3.6.1 クロック同期モード {#2361-clock-synchronization-mode}

<!-- source-page: 44; block: en-0385 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、clk-sync-mode | ブール値 | デフォルトでは、非同期モードで動作します。これは、ADC/DAC クロックが独立していることを意味します。 |

<!-- source-page: 44; block: en-0386 -->

例: クロック同期モードに設定し、ADC クロックを共有

<!-- source-page: 44; block: en-0387 -->

```text
&dig_acodec {
        rockchip,clk-sync-mode;
};
```

<!-- source-page: 44; block: en-0388 -->

##### 2.3.6.2 DSM 出力モード {#2362-dsm-output-mode}

<!-- source-page: 44; block: en-0389 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、pwm 出力モード | ブール値 | RC回路でPAを直接駆動 |

<!-- source-page: 44; block: en-0390 -->

例: DSM PWM 出力モードに設定し、IOMUX を PWM 差動出力に切り替える

<!-- source-page: 44; block: en-0391 -->

```text
&dig_acodec {
        rockchip,pwm-output-mode;
        pinctrl-names = "default";
        pinctrl-0 = <&audiopwmoutdiff_pins>;
};
```

<!-- source-page: 44; block: en-0392 -->

ハードウェアのリファレンスを図 2-2 に示します。

<!-- source-page: 44; block: en-0393 -->

![ソース技術イラスト:2.3.6.2 DSM出力モード(p) (44)](/docs/rockchip-audio/assets/en-p044-fig01.webp)

<!-- source-page: 44; block: en-0394 -->

図 2-6 DSM PWM OUT リファレンス

<!-- source-page: 45; block: en-0395 -->

詳細については、以下を参照してください。

<!-- source-page: 45; block: en-0396 -->

カーネル/ドキュメント/デバイスツリー/バインド/サウンド/ロックチップ、codec-digital.txt

<!-- source-page: 45; block: en-0397 -->

#### 2.3.7 VAD {#237-vad}

<!-- source-page: 45; block: en-0398 -->

##### 2.3.7.1 オーディオソースの構成 {#2371-audio-source-configuration}

<!-- source-page: 45; block: en-0399 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、オーディオソース | ハンドル | 音声検出の音源を設定する |

<!-- source-page: 45; block: en-0400 -->

音声検出に使用されるオーディオ ソースは DAI からのものであり、次の表に示すように、チップごとにサポートされるオーディオ ソースは異なります。

<!-- source-page: 45; block: en-0401 -->

| SoC | オーディオソース |
| --- | --- |
| RK1808 | I2S0, I2S1, PDM |
| RK3308 | I2S_8CH_0, I2S_8CH_1, I2S_8CH_2, I2S_8CH_3, PDM_8CH |
| RK3568/RK3566 | I2S1_8CH, I2S2_2CH, I2S3_2CH |

<!-- source-page: 45; block: en-0402 -->

例: VAD は PDM_8CH を RK3308 の音声ソースとして使用しました

<!-- source-page: 45; block: en-0403 -->

```text
&vad {
        rockchip,audio-src = <&pdm_8ch>;
};
```

<!-- source-page: 45; block: en-0404 -->

##### 2.3.7.2 チャネル構成の検出 {#2372-detect-channel-configuration}

<!-- source-page: 45; block: en-0405 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、デットチャンネル | 整数 | 検出に使用するチャネルを設定します。デフォルトはチャネル 0 |

<!-- source-page: 45; block: en-0406 -->

例:VADは、RK3308の検出チャネルとしてチャンネル2を使用しています

<!-- source-page: 45; block: en-0407 -->

```text
&vad {
        rockchip,det-channel = <2>;
};
```

<!-- source-page: 46; block: en-0408 -->

##### 2.3.7.3 データストレージモードの設定 {#2373-data-storage-mode-configuration}

<!-- source-page: 46; block: en-0409 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、モード | 0 | オーディオ データは、VAD が音声信号を検出した後にのみバッファリングされます。 |
| ロックチップ、モード | 1 | VAD が有効になると、オーディオ データはすぐにバッファリングされます。 |
| ロックチップ、モード | 2 | 音声データをバッファリングしないでください。 |

<!-- source-page: 46; block: en-0410 -->

例: VAD は RK3308 でモード 1 を使用します。

<!-- source-page: 46; block: en-0411 -->

```text
&vad {
        rockchip,mode = <1>;
};
```

<!-- source-page: 46; block: en-0412 -->

注:

<!-- source-page: 46; block: en-0413 -->

ASR 後のアプリケーションが完全なオーディオ データを確実に取得できるようにするには、モード 1 を使用することをお勧めします。バッファされたデータは、SRAM の循環バッファに保存されます。 VAD がシステムをウェイクアップした後、SRAM にバッファリングされたオーディオ データはオーディオ ストリームにマージされ、データ処理のこの部分はアプリケーションに対して透過的です。

<!-- source-page: 46; block: en-0414 -->

##### 2.3.7.4 バッファサイズの設定 {#2374-buffer-size-configuration}

<!-- source-page: 46; block: en-0415 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、バッファー時間ミリ秒 | 整数 | VAD バッファ サイズを設定します。サイズはサンプル レート * ビット幅 * チャネル * 時間に等しくなります。 |

<!-- source-page: 46; block: en-0416 -->

例：バッファ時間を100msに設定します。これは、16k 16ビット 8chの条件で204800バイトです。

<!-- source-page: 46; block: en-0417 -->

```text
&vad {
        rockchip,buffer-time-ms = <100>;
};
```

<!-- source-page: 46; block: en-0418 -->

注: バッファ サイズを増やすと、それに応じて ASR アプリケーションのレイテンシーも増加します。また、システム SRAM には制限があるため、慎重に調整してください。調整戦略は「データの整合性を確保する」ことです。つまり、バッファ サイズは「ウェイクアップ - &gt; アプリケーションの引き継ぎ」時間をカバーする必要があります。この部分の時間が長すぎる場合は、最適化してください。

<!-- source-page: 46; block: en-0419 -->

詳細は、カーネル/ドキュメント/デバイスツリー/バインド/サウンド/ロックチップ、vad.txt をご覧ください。

<!-- source-page: 47; block: en-0420 -->

### 2.4 コンボ DAI ドライバーの開発 {#24-combo-dai-driver-development}

<!-- source-page: 47; block: en-0421 -->

#### 2.4.1 サブ Dai 構成 {#241-sub-dai-configuration}

<!-- source-page: 47; block: en-0422 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| 台 | &lt;ハンドル&gt;... | サブ DAI は、他のサブ DAI と組み合わせてコンボ DAI を形成するために使用されます。 「rockchip,no-dmaengine」プロパティは、関連する DMA エンジンを削除し、Combo DAI フレームワークによる登録とバインディングを統合するために Sub-DAI に使用されます。 |

<!-- source-page: 47; block: en-0423 -->

例:i2s_8ch_2とpdm_8chをコンボダイに結合

<!-- source-page: 47; block: en-0424 -->

```text
&i2s_8ch_2 {
        status = "okay";
        rockchip,no-dmaengine;
};
&pdm_8ch {
        status = "okay";
        rockchip,no-dmaengine;
};
&multi-dais {
        dais = <&i2s_8ch_2>, <&pdm_8ch>;
};
```

<!-- source-page: 47; block: en-0425 -->

#### 2.4.2 チャネルマッピングの設定 {#242-channel-mapping-configuration}

<!-- source-page: 47; block: en-0426 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| キャプチャ、チャンネルマッピング | &lt;int ...&gt; | 組み合わせに使用される各サブ DAI のキャプチャ チャネルの数 |
| 再生、チャンネルマッピング | &lt;int ...&gt; | 組み合わせに使用するサブDAIごとの再生チャンネル数 |

<!-- source-page: 47; block: en-0427 -->

例: ステレオ再生と 8 チャンネルキャプチャ (6 チャンネルマイク + 2 チャンネルループバック)。

<!-- source-page: 47; block: en-0428 -->

```text
&multi-dais {
        dais = <&i2s_8ch_2>, <&pdm_8ch>;
        playback,channel-mapping = <2 0>;
        capture,channel-mapping = <2 6>;
};
```

<!-- source-page: 48; block: en-0429 -->

#### 2.4.3 マスター/スレーブ構成 {#243-master--slave-configuration}

<!-- source-page: 48; block: en-0430 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ビットクロックマスター | &lt;int ...&gt; | ビット クロックを提供するデバイスを設定します。1 は、デバイス (つまりマスター) がクロックを提供することを示します。 |
| フレームマスター | &lt;int ...&gt; | フレーム クロックを提供するデバイスを設定します。1 は、デバイス (つまりマスター) がクロックを提供することを示します。 |

<!-- source-page: 48; block: en-0431 -->

例1:i2s_8ch_2とpdm_8chを組み合わせて、8チャンネルキャプチャサウンドカード(ループバック+マイクロホン配列)を形成します。 i2s_8ch_2はマスター/スレーブモードとして設定できます。この例では、pdmがマスターモードのみをサポートするマスターとして設定されます。

<!-- source-page: 48; block: en-0432 -->

```text
&multi-dais {
        dais = <&i2s_8ch_2>, <&pdm_8ch>;
        capture,channel-mapping = <2 6>;
        playback,channel-mapping = <2 0>;
        bitclock-master = <1 1>;
        frame-master = <1 1>;
};
```

<!-- source-page: 48; block: en-0433 -->

例 2: 2 つの I2S を組み合わせて 16 チャネル (1 つはマスター、もう 1 つはスレーブ) を形成します。外部ハードウェアは、各スレーブ DAI にクロックを提供する DAI を接続する必要があります。

<!-- source-page: 48; block: en-0434 -->

```text
&multi-dais {
        dais = <&i2s_8ch_0>, <&i2s_8ch_1>;
        capture,channel-mapping = <8 8>;
        playback,channel-mapping = <8 8>;
        bitclock-master = <1 0>;
        frame-master = <1 0>;
};
```

<!-- source-page: 48; block: en-0435 -->

例 3: 2 つの I2S インターフェイスを組み合わせて 16 チャネルを形成し、両方ともスレーブ モードに設定され、クロックはマスターとして機能するコーデックによって提供されます。

<!-- source-page: 48; block: en-0436 -->

```text
&multi-dais {
        dais = <&i2s_8ch_0>, <&i2s_8ch_1>;
        capture,channel-mapping = <8 8>;
        playback,channel-mapping = <8 8>;
        bitclock-master = <0 0>;
        frame-master = <0 0>;
};
```

<!-- source-page: 49; block: en-0437 -->

#### 2.4.4 クロック位相反転構成 {#244-clock-phase-inversion-configuration}

<!-- source-page: 49; block: en-0438 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ビットクロック反転 | &lt;int ...&gt; | 1 は反転ビットクロックを示します |
| フレーム反転 | &lt;int ...&gt; | 1 は反転フレームクロックを示します |

<!-- source-page: 49; block: en-0439 -->

例: すべてのサブ DAI のクロックを反転します。

<!-- source-page: 49; block: en-0440 -->

```text
&multi-dais {
        dais = <&i2s_8ch_0>, <&i2s_8ch_1>;
        bitclock-inversion = <1 1>;
        frame-inversion = <1 1>;
};
```

<!-- source-page: 49; block: en-0441 -->

#### 2.4.5 例 {#245-examples}

<!-- source-page: 49; block: en-0442 -->

例1:RK3308 PDM配列マイクロフォン+ステレオキャプチャ+ステレオ再生+VADボイス検出

<!-- source-page: 49; block: en-0443 -->

```text
multi_dais: multi-dais {
        status = "okay";
        compatible = "rockchip,multi-dais";
        dais = <&i2s_8ch_2>, <&pdm_8ch>;
        capture,channel-mapping = <2 6>;
        playback,channel-mapping = <2 0>;
        bitclock-master = <1 1>;
        frame-master = <1 1>;
        bitclock-inversion = <0 0>;
        frame-inversion = <0 0>;
        rockchip,grf = <&grf>;
};
&i2s_8ch_2 {
        status = "okay";
        rockchip,no-dmaengine;
};
&pdm_8ch {
        status = "okay";
        rockchip,no-dmaengine;
};
vad-sound {
        status = "okay";
        compatible = "rockchip,multicodecs-card";
        rockchip,card-name = "rockchip,rk3308-vad";
        rockchip,cpu = <&multi_dais>;
        rockchip,codec = <&acodec>, <&vad>;
};
```

<!-- source-page: 50; block: en-0445 -->

例2:RK3308 SoundBar I2S_8CH_0 + I2S_8CH_1 16チャンネル出力用に組み合わせた

<!-- source-page: 50; block: en-0446 -->

```text
&i2s_8ch_0 {
        #sound-dai-cells = <0>;
        rockchip,no-dmaengine;
};
&i2s_8ch_1 {
        #sound-dai-cells = <0>;
        rockchip,no-dmaengine;
        pinctrl-names = "default";
        pinctrl-0 = <&i2s_8ch_1_m0_sdo0
                     &i2s_8ch_1_m0_sdo1_sdi3
                     &i2s_8ch_1_m0_sdo2_sdi2
                     &i2s_8ch_1_m0_sdo3_sdi1
                     &i2s_8ch_1_m0_sdi0>;
};
i2s_16ch_dais: i2s-16ch-dais {
        compatible = "rockchip,rk3308-multi-dais", "rockchip,multi-dais";
        dais = <&i2s_8ch_0>, <&i2s_8ch_1>;
        capture,channel-mapping = <8 8>;
        playback,channel-mapping = <8 8>;
        bitclock-master = <1 0>;
        frame-master = <1 0>;
        rockchip,grf = <&grf>;
};
```

<!-- source-page: 50; block: en-0447 -->

詳細は、カーネル/ドキュメント/デバイスツリー/バインド/サウンド/ロックチップ、multidais.txt をご覧ください。

<!-- source-page: 50; block: en-0448 -->

### 2.5 コーデックドライバーの開発 {#25-codec-driver-development}

<!-- source-page: 50; block: en-0449 -->

参照してください: Linux サウンド サブシステムのドキュメント

<!-- source-page: 50; block: en-0450 -->

### 2.6 マシンドライバーの開発 {#26-machine-driver-development}

<!-- source-page: 50; block: en-0451 -->

このセクションの主な目的は、サウンド カードを追加する手順を実際の例とともに説明することです。

<!-- source-page: 50; block: en-0452 -->

#### 2.6.1 簡易カードドライバー {#261-simple-card-driver}

<!-- source-page: 50; block: en-0453 -->

Simple Card は、ほとんどの標準サウンド カードに適合できる ASoC 用の汎用マシン ドライバーです。

<!-- source-page: 51; block: en-0454 -->

##### 2.6.1.1 プロトコルフォーマットの設定 {#2611-protocol-format-configuration}

<!-- source-page: 51; block: en-0455 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| シンプルオーディオカード、フォーマット | 文字列 | プロトコル形式を設定する |

<!-- source-page: 51; block: en-0456 -->

| フォーマット | 説明 |
| --- | --- |
| i2s | i2s標準フォーマット |
| right_j | i2s右寄せ形式 |
| left_j | i2s 左詰め形式 |
| dsp_a | PCM遅延1ビット |
| dsp_b | pcm遅延なし |
| PDM | pdm形式 |

<!-- source-page: 51; block: en-0457 -->

例: i2s 左詰め形式に設定する

<!-- source-page: 51; block: en-0458 -->

```text
audiopwmout_diff: audiopwmout-diff {
        compatible = "simple-audio-card";
        ....
        simple-audio-card,format = "left_j";
        simple-audio-card,cpu {
                sound-dai = <&i2s3_2ch>;
        };
        master: simple-audio-card,codec {
                sound-dai = <&dig_acodec>;
        };
};
```

<!-- source-page: 51; block: en-0459 -->

##### 2.6.1.2 mclk-fs 設定 {#2612-mclk-fs-configuration}

<!-- source-page: 51; block: en-0460 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| シンプルオーディオカード、mclk-fs | 整数 | デフォルトでは、mclk はサンプル レートの 256 倍です。 |

<!-- source-page: 51; block: en-0461 -->

例: mclk はサンプル レートの 512 倍です。

<!-- source-page: 52; block: en-0462 -->

```text
audiopwmout_diff: audiopwmout-diff {
        compatible = "simple-audio-card";
        ....
        simple-audio-card,mclk-fs = <512>;
        simple-audio-card,cpu {
                sound-dai = <&i2s3_2ch>;
        };
        master: simple-audio-card,codec {
                sound-dai = <&dig_acodec>;
        };
};
```

<!-- source-page: 52; block: en-0463 -->

##### 2.6.1.3 マスター/スレーブ構成 {#2613-master--slave-configuration}

<!-- source-page: 52; block: en-0464 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| シンプルオーディオカード、ビットクロックマスター | ハンドル | ビットクロックを提供するデバイスを設定します。デフォルトでは DAI がクロックを提供します。 |
| シンプルオーディオカード、フレームマスター | ハンドル | フレーム クロックを提供するデバイスを設定します。デフォルトでは、DAI がクロックを提供します。 |

<!-- source-page: 52; block: en-0465 -->

例: DAI はスレーブ モードとして機能し、CODEC はマスター モードとして機能します

<!-- source-page: 52; block: en-0466 -->

```text
audiopwmout_diff: audiopwmout-diff {
        compatible = "simple-audio-card";
        ....
        simple-audio-card,bitclock-master = <&master>;
        simple-audio-card,frame-master = <&master>;
        simple-audio-card,cpu {
                sound-dai = <&i2s3_2ch>;
        };
        master: simple-audio-card,codec {
                sound-dai = <&dig_acodec>;
        };
};
```

<!-- source-page: 52; block: en-0467 -->

##### 2.6.1.4 クロック位相反転構成 {#2614-clock-phase-inversion-configuration}

<!-- source-page: 52; block: en-0468 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| シンプルオーディオカード、ビットクロック反転 | ブール値 | 反転ビットクロック |
| シンプルオーディオカード、フレーム反転 | ブール値 | 反転フレームクロック |

<!-- source-page: 52; block: en-0469 -->

例: bclk と lrck は両方とも反転されます。

<!-- source-page: 53; block: en-0470 -->

```text
audiopwmout_diff: audiopwmout-diff {
        compatible = "simple-audio-card";
        ...
        simple-audio-card,bitclock-inversion;
        simple-audio-card,frame-inversion;
        simple-audio-card,cpu {
                sound-dai = <&i2s3_2ch>;
        };
        simple-audio-card,codec {
                sound-dai = <&dig_acodec>;
        };
};
```

<!-- source-page: 53; block: en-0471 -->

##### 2.6.1.5 TDM スロットの構成 {#2615-tdm-slots-configuration}

<!-- source-page: 53; block: en-0472 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| dai-tdm-スロット番号 | 整数 | スロット数を設定する |
| dai-tdm-スロット幅 | 整数 | スロットのビット幅を設定します |

<!-- source-page: 53; block: en-0473 -->

例: スロットのビット幅は 32 ビット、8 スロット

<!-- source-page: 53; block: en-0474 -->

```text
i2s-dmic-array {
        compatible = "simple-audio-card";
        ...
        simple-audio-card,mclk-fs = <256>;
        simple-audio-card,cpu {
                sound-dai = <&i2s_8ch_0>;
                dai-tdm-slot-num = <8>;
                dai-tdm-slot-width = <32>;
        };
        simple-audio-card,codec {
                sound-dai = <&dummy_codec>;
        };
};
```

<!-- source-page: 53; block: en-0475 -->

注: mclk-fs は、[ スロット番号 ] * [ スロット幅 ]、またはその偶数倍に相当します。

<!-- source-page: 53; block: en-0476 -->

詳細は、kernel/Documentation/devicetree/bindings/sound/simple-card.txtをご覧ください。

<!-- source-page: 53; block: en-0477 -->

##### 2.6.1.6 サウンドカードの追加例 {#2616-example-of-adding-a-sound-card}

<!-- source-page: 53; block: en-0478 -->

1. コーデック ドライバーを移植するか、作成します。

<!-- source-page: 53; block: en-0479 -->

```text
sound/soc/codecs/Kconfig
sound/soc/codecs/Makefile
sound/soc/codecs/tas571x.c
sound/soc/codecs/tas571x.h
```

<!-- source-page: 54; block: en-0480 -->

2. 設定を有効にする

<!-- source-page: 54; block: en-0481 -->

```text
CONFIG_SND_SIMPLE_CARD
CONFIG_SND_SOC_ROCKCHIP_I2S
CONFIG_SND_SOC_ROCKCHIP_I2S_TDM
CONFIG_SND_SOC_TAS571X
```

<!-- source-page: 54; block: en-0482 -->

3. DTS サウンド カード ノードを追加する

<!-- source-page: 54; block: en-0483 -->

ハードウェア接続に従って、対応する i2s ノードを有効にします

<!-- source-page: 54; block: en-0484 -->

```text
&i2s_8ch_1 {
        status = "okay";
        #sound-dai-cells = <0>;
        pinctrl-names = "default";
        pinctrl-0 = <&i2s_8ch_1_m0_sclktx
                     &i2s_8ch_1_m0_lrcktx
                     &i2s_8ch_1_m0_sdo0
                     &i2s_8ch_1_m0_mclk>;
};
```

<!-- source-page: 54; block: en-0485 -->

ハードウェア接続に応じて、対応する I2C または SPI の下にコーデック ノードを追加します。

<!-- source-page: 54; block: en-0486 -->

```text
&i2c1 {
        clock-frequency = <400000>;
        status = "okay";
        tas5731: tas5731@1a {
                #sound-dai-cells = <0>;
                compatible = "ti,tas5731";
                reg = <0x1a>;
                clocks = <&cru SCLK_I2S1_8CH_TX_OUT>;
                clock-names = "mclk";
                pinctrl-names = "default";
                pinctrl-0 = <&i2s_8ch_1_m0_mclk>;
                pdn-gpios = <&gpio0 RK_PA5 GPIO_ACTIVE_LOW>;
                reset-gpios = <&gpio1 RK_PA1 GPIO_ACTIVE_LOW>;
        };
};
```

<!-- source-page: 54; block: en-0487 -->

サウンドカードノードを追加して有効にする

<!-- source-page: 55; block: en-0488 -->

```text
tas5731_sound: tas5731-sound {
        status = "okay";
        compatible = "simple-audio-card";
        simple-audio-card,format = "i2s";
        simple-audio-card,name = "rockchip,tas5731";
        simple-audio-card,mclk-fs = <256>;
        simple-audio-card,cpu {
                sound-dai = <&i2s_8ch_1>;
        };
        simple-audio-card,codec {
                sound-dai = <&tas5731>;
        };
};
```

<!-- source-page: 55; block: en-0489 -->

サウンドカードが正常に作成されたことを確認します

<!-- source-page: 55; block: en-0490 -->

```text
# cat /proc/asound/cards
 0 [rockchiptas5731]: rockchip_tas5731 - rockchip,tas5731
```

<!-- source-page: 55; block: en-0491 -->

注:

<!-- source-page: 55; block: en-0492 -->

mclk は "who use, who apply" の原則に従います。コーデックが外部 mclk を使用する必要がある場合、ドライバーは mclk を申請し、管理する必要があります。この例では、コーデック mclk は RK3308 の SCLK_I2S1_8CH_TX_OUT から来ます。

<!-- source-page: 55; block: en-0493 -->

#### 2.6.2 マルチコーデックマシンドライバー {#262-multi-codecs-machine-driver}

<!-- source-page: 55; block: en-0494 -->

Simple Cardが要件を満たさない場合は、対応するMachine Driverを記述する必要があります。このセクションでは、図 2-3 に示すように、1 つの DAI が複数の CODEC に対応するシナリオ、または Combo DAI が複数の CODEC に対応するシナリオで使用される RK のマルチ コーデック マシン ドライバーを紹介します。

<!-- source-page: 55; block: en-0495 -->

![ソース技術的なイラスト: 2.6.2 マルチコーデックマシンドライバ(p.) スコア 55)](/docs/rockchip-audio/assets/en-p055-fig01.webp)

<!-- source-page: 55; block: en-0496 -->

図 2-3 マルチ コーデック マシン ドライバー

<!-- source-page: 56; block: en-0497 -->

##### 2.6.2.1 dai/コーデック設定 {#2621-dai--codec-configuration}

<!-- source-page: 56; block: en-0498 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、CPU | ハンドル | dai デバイスを設定する |
| ロックチップ、コーデック | ハンドル... | 関連するコーデックを設定する |

<!-- source-page: 56; block: en-0499 -->

例:コーデックとバッドの両方に適用されるi2s0_8ch

<!-- source-page: 56; block: en-0500 -->

```text
&sound {
        compatible = "rockchip,multicodecs-card";
        rockchip,cpu = <&i2s0_8ch>;
        rockchip,codec = <&codec>, <&vad>;
};
```

<!-- source-page: 56; block: en-0501 -->

##### 2.6.2.2 プロトコルフォーマットの設定 {#2622-protocol-format-configuration}

<!-- source-page: 56; block: en-0502 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、フォーマット | 文字列 | プロトコル形式を設定する |

<!-- source-page: 56; block: en-0503 -->

| フォーマット | 説明 |
| --- | --- |
| i2s | i2s標準フォーマット |
| right_j | i2s右詰め形式 |
| left_j | i2s 左詰め形式 |
| dsp_a | PCM遅延1ビット |
| dsp_b | pcm遅延なし |
| PDM | PDM |

<!-- source-page: 56; block: en-0504 -->

例: i2s 左詰め形式に設定する

<!-- source-page: 56; block: en-0505 -->

```text
&sound {
        rockchip,format = "left_j";
};
```

<!-- source-page: 56; block: en-0506 -->

##### 2.6.2.3 mclk-fs 構成 {#2623-mclk-fs-configuration}

<!-- source-page: 56; block: en-0507 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、mclk-fs | 整数 | デフォルトでは、mclk はサンプル レートの 256 倍です。 |

<!-- source-page: 57; block: en-0508 -->

例: mclk はサンプルレートの 512 倍です

<!-- source-page: 57; block: en-0509 -->

```text
&sound {
        rockchip,mclk-fs = <512>;
};
```

<!-- source-page: 57; block: en-0510 -->

##### 2.6.2.4 マスター/スレーブ構成 {#2624-master--slave-configuration}

<!-- source-page: 57; block: en-0511 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、フレームマスター | ハンドル | ビットクロックを提供するデバイスを設定します。デフォルトでは DAI がクロックを提供します。 |
| ロックチップ、ビットクロックマスター | ハンドル | フレーム クロックを提供するデバイスを設定します。デフォルトでは、DAI がクロックを提供します。 |

<!-- source-page: 57; block: en-0512 -->

例: DAI はスレーブ モードとして機能し、CODEC はマスター モードとして機能します

<!-- source-page: 57; block: en-0513 -->

```text
&sound {
        compatible = "rockchip,multicodecs-card";
        rockchip,frame-master = <&codec>;
        rockchip,bitclock-master = <&codec>;
        rockchip,cpu = <&i2s0_8ch>;
        rockchip,codec = <&codec>, <&vad>;
};
```

<!-- source-page: 57; block: en-0514 -->

##### 2.6.2.5 クロック位相反転構成 {#2625-clock-phase-inversion-configuration}

<!-- source-page: 57; block: en-0515 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、ビットクロック反転 | ブール値 | 反転ビットクロック |
| ロックチップ、フレーム反転 | ブール値 | 反転フレームクロック |

<!-- source-page: 57; block: en-0516 -->

例: bclk と lrck は両方とも反転されます

<!-- source-page: 57; block: en-0517 -->

```text
&sound {
        compatible = "rockchip,multicodecs-card";
        rockchip,bitclock-inversion;
        rockchip,frame-inversion;
        rockchip,cpu = <&i2s0_8ch>;
        rockchip,codec = <&codec>, <&vad>;
};
```

<!-- source-page: 58; block: en-0518 -->

##### 2.6.2.6 待機カードロック設定 {#2626-wait-card-locked-configuration}

<!-- source-page: 58; block: en-0519 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| ロックチップ、待機カードロック | 整数 | 特定のサウンドカード ID が登録されるのを待ってから登録し、現在のサウンドカードの ID が指定された ID より後であることを確認します。 |

<!-- source-page: 58; block: en-0520 -->

例: 現在の Bluetooth サウンドが Card1 として登録されることを希望します。現在のカードを登録する前に、card0 を登録する必要があります。

<!-- source-page: 58; block: en-0521 -->

```text
bluetooth_sound: bluetooth-sound {
    status = "disabled";
    compatible = "rockchip,multicodecs-card";
    rockchip,card-name = "rockchip,rk3308-pcm";
    rockchip,mclk-fs = <128>;
    rockchip,cpu = <&i2s_2ch_0>;
    rockchip,codec = <&dummy_codec>;
    rockchip,format = "dsp_b";
    rockchip,bitclock-inversion = <0>;
    rockchip,wait-card-locked = <0>;
};
```

<!-- source-page: 58; block: en-0522 -->

##### 2.6.2.7 その他 {#2627-others}

<!-- source-page: 58; block: en-0523 -->

| プロパティ | 値 | 説明 |
| --- | --- | --- |
| hp-det-gpio | ハンドル | ヘッドフォン検出ピン |
| spk-con-gpio | ハンドル | アンプスピーカー制御端子 |
| hp-con-gpio | ハンドル | ヘッドフォン制御ピン |
| ioチャネル | ハンドル | 3/4 極ヘッドフォンを区別するための ADC 検出チャンネル |
| ポーリング間隔 | 整数 | アドクポーリング時間間隔。 デフォルト 100 ms |
| キーアップしきい値-マイクロボルト | 整数 | ADCボタン電圧 |
| 再生一時停止キー | ハンドル | 再生一時停止キー |
| ロックチップ、オーディオルーティング | 文字列 | サウンドカードのルーティング |

<!-- source-page: 58; block: en-0524 -->

例:

<!-- source-page: 58; block: en-0525 -->

ADC3は3/4棒のヘッドホーンを区別するために使用しましたり、またヘッドホン ケーブルで演劇/一時ボタンのために。

<!-- source-page: 58; block: en-0526 -->

ヘッドホンは、ヘッドホンパワーgpio1_d2で制御されたes8388のLROUT1に対応します。

<!-- source-page: 58; block: en-0527 -->

スピーカーは、スピーカーパワーgpio1_d3で制御されたes8388のLROUT2に対応します。

<!-- source-page: 58; block: en-0528 -->

LINPUTはes8388のメインマイクに相当し、RINPUTはヘッドセットマイクに相当します。

<!-- source-page: 59; block: en-0529 -->

```text
es8388_sound: es8388-sound {
    status = "okay";
    compatible = "rockchip,multicodecs-card";
    rockchip,card-name = "rockchip-es8388";
    hp-det-gpio = <&gpio1 RK_PD5 GPIO_ACTIVE_LOW>;
    io-channels = <&saradc 3>;
    io-channel-names = "adc-detect";
    keyup-threshold-microvolt = <1800000>;
    poll-interval = <100>;
    spk-con-gpio = <&gpio1 RK_PD3 GPIO_ACTIVE_HIGH>;
    hp-con-gpio = <&gpio1 RK_PD2 GPIO_ACTIVE_HIGH>;
    rockchip,format = "i2s";
    rockchip,mclk-fs = <256>;
    rockchip,cpu = <&i2s0_8ch>;
    rockchip,codec = <&es8388>;
    rockchip,audio-routing =
        "Headphone", "LOUT1",
        "Headphone", "ROUT1",
        "Speaker", "LOUT2",
        "Speaker", "ROUT2",
        "Headphone", "Headphone Power",
        "Headphone", "Headphone Power",
        "Speaker", "Speaker Power",
        "Speaker", "Speaker Power",
        "LINPUT1", "Main Mic",
        "LINPUT2", "Main Mic",
        "RINPUT1", "Headset Mic",
        "RINPUT2", "Headset Mic";
    pinctrl-names = "default";
    pinctrl-0 = <&hp_det>;
    play-pause-key {
        label = "playpause";
        linux,code = <KEY_PLAYPAUSE>;
        press-threshold-microvolt = <2000>;
    };
};
```

<!-- source-page: 59; block: en-0530 -->

詳細は、カーネル/ドキュメント/デバイスツリー/バインド/サウンド/ロックチップ、multicodecs.txt をご覧ください。

<!-- source-page: 59; block: en-0531 -->

#### 2.6.3 HDMI オーディオ {#263-hdmi-audio}

<!-- source-page: 59; block: en-0532 -->

RK 4.4 カーネル HDMI には、RK HDMI フレームワークと DRM フレームワークという 2 つのフレームワークが含まれています。したがって、対応するオーディオ実装も 2 つあります。

<!-- source-page: 59; block: en-0533 -->

RK 4.19 カーネル バージョン以降では、標準の DRM フレームワークのみが使用されます。

<!-- source-page: 59; block: en-0534 -->

例1:RK3399のRK HDMIフレームワークのオーディオ構成

<!-- source-page: 59; block: en-0535 -->

```text
dw_hdmi_audio: dw-hdmi-audio {
        compatible = "rockchip,dw-hdmi-audio";
        #sound-dai-cells = <0>;
};
hdmi_sound: hdmi-sound {
        compatible = "simple-audio-card";
        simple-audio-card,format = "i2s";
        simple-audio-card,mclk-fs = <128>;
        simple-audio-card,name = "rockchip,hdmi";
        simple-audio-card,cpu {
                sound-dai = <&i2s2>;
        };
        simple-audio-card,codec {
                sound-dai = <&dw_hdmi_audio>;
        };
};
```

<!-- source-page: 60; block: en-0537 -->

例2:RK3399のDRM HDMIフレームワークのオーディオ構成

<!-- source-page: 60; block: en-0538 -->

```text
hdmi: hdmi@ff940000 {
        compatible = "rockchip,rk3399-dw-hdmi";
        ......
        #address-cells = <1>;
        #size-cells = <0>;
        #sound-dai-cells = <0>;
};
hdmi_sound: hdmi-sound {
        compatible = "simple-audio-card";
        simple-audio-card,format = "i2s";
        simple-audio-card,mclk-fs = <128>;
        simple-audio-card,name = "rockchip,hdmi";
        simple-audio-card,cpu {
                sound-dai = <&i2s2>;
        };
        simple-audio-card,codec {
                sound-dai = <&hdmi>;
        };
};
```

<!-- source-page: 60; block: en-0539 -->

### 2.7 オーディオクロックの補償 {#27-audio-clock-compensation}

<!-- source-page: 60; block: en-0540 -->

RK プラットフォームは、UAC、HDMI IN、BT 音声などの異種システムにおけるオーディオの非同期の問題を解決するために、オーディオ クロックの微調整を提供します。調整範囲は ± 1000 ppm (100 万分の 1) です。

<!-- source-page: 60; block: en-0541 -->

1. 設定を有効にする

<!-- source-page: 60; block: en-0542 -->

```text
CONFIG_ROCKCHIP_CLK_COMPENSATION
```

<!-- source-page: 60; block: en-0543 -->

2. 「PLL は mclk の偶数倍」の原則に従って、PLL フラクショナル モード周波数を追加します (クロック微調整補償機能は PLL フラクショナル モードでのみ有効です)。チップ スキームは 2 つのカテゴリに分けて説明されます。

<!-- source-page: 61; block: en-0544 -->

独立したオーディオPLAのチップは、複数の原則に従う必要があります。例えば、RK3308 VPLL0は1179648000Hzに設定され、VPLL1は903168000Hzに設定されています。

<!-- source-page: 61; block: en-0545 -->

オーディオおよびその他のモジュールが PLL を共有する場合、製品は、次に説明するように、共有モジュールに対するクロック微調整の影響を評価する必要があります。

<!-- source-page: 61; block: en-0546 -->

ａ． ± 1000 ppm 調整がモジュール機能に影響を与えるかどうか。たとえば、イーサネットには正確なクロックが必要ですが、ビデオ エンコード コントローラには正確な要件がありません。

<!-- source-page: 61; block: en-0547 -->

b. 条件が満たされた場合、適切な僅かな頻度にPLLの頻度を調節して下さい。例えば、RV1126年に、500 MHzのまわりで働くビデオ符号化のコントローラーおよび48kの見本抽出率の両立性のための可聴周波再生サポート両方必要です。491520000 Hzのような500 MHzに近い僅かPLLの頻度を選ぶことができます。

<!-- source-page: 61; block: en-0548 -->

例:RV1126のCPLL周波数を僅かな周波数に変更します。

<!-- source-page: 61; block: en-0549 -->

```text
diff --git a/drivers/clk/rockchip/clk-rv1126.c b/drivers/clk/rockchip/clk-rv1126.c
index 9ba0bff..1b95aed 100644
--- a/drivers/clk/rockchip/clk-rv1126.c
+++ b/drivers/clk/rockchip/clk-rv1126.c
@@ -74,6 +74,8 @@ static struct rockchip_pll_rate_table rv1126_pll_rates[] = {
        RK3036_PLL_RATE(594000000, 1, 99, 4, 1, 1, 0),
        RK3036_PLL_RATE(504000000, 1, 84, 4, 1, 1, 0),
        RK3036_PLL_RATE(500000000, 1, 125, 6, 1, 1, 0),
+       RK3036_PLL_RATE(496742400, 1, 124, 6, 1, 0, 3113851),
+       RK3036_PLL_RATE(491520000, 1, 40, 2, 1, 0, 16106127),
```

<!-- source-page: 61; block: en-0550 -->

DTS 構成: 491520000 Hz のみを構成、8k、16k、24k、48k、96k、192k サンプル レートをサポート

<!-- source-page: 61; block: en-0551 -->

```text
&cru {
        assigned-clocks =
                <&pmucru CLK_RTC32K>, <&pmucru PLL_GPLL>,
                <&pmucru PCLK_PDPMU>, <&cru PLL_CPLL>,
                <&cru PLL_HPLL>, <&cru ARMCLK>,
                <&cru ACLK_PDBUS>, <&cru HCLK_PDBUS>,
                <&cru PCLK_PDBUS>, <&cru ACLK_PDPHP>,
                <&cru HCLK_PDPHP>, <&cru HCLK_PDAUDIO>,
                <&cru HCLK_PDCORE_NIU>;
        assigned-clock-rates =
                <32768>, <1188000000>,
                <100000000>, <491520000>,
                <1400000000>, <600000000>,
                <500000000>, <200000000>,
                <100000000>, <300000000>,
                <200000000>, <150000000>,
                <200000000>;
};
```

<!-- source-page: 61; block: en-0552 -->

3. DAI クロック補償機能を有効にし、root pll を設定します

<!-- source-page: 61; block: en-0553 -->

I2Sコントローラー

<!-- source-page: 62; block: en-0554 -->

```text
&i2s1_2ch {
        clocks = <&cru MCLK_I2S1>, <&cru HCLK_I2S1>, <&cru PLL_CPLL>;
        clock-names = "i2s_clk", "i2s_hclk", "i2s_clk_root";
        rockchip,mclk-calibrate;
};
```

<!-- source-page: 62; block: en-0555 -->

I2S-TDM コントローラー

<!-- source-page: 62; block: en-0556 -->

```text
&i2s0_8ch {
        clocks = <&cru MCLK_I2S0_TX>, <&cru MCLK_I2S0_RX>, <&cru HCLK_I2S0>,
                 <&cru MCLK_I2S0_TX_DIV>, <&cru MCLK_I2S0_RX_DIV>,
                 <&cru PLL_CPLL>, <&cru PLL_CPLL>;
        clock-names = "mclk_tx", "mclk_rx", "hclk",
                      "mclk_tx_src", "mclk_rx_src",
                      "mclk_root0", "mclk_root1";
        rockchip,mclk-calibrate;
};
```

<!-- source-page: 62; block: en-0557 -->

PDMコントローラー

<!-- source-page: 62; block: en-0558 -->

```text
&pdm {
        status = "okay";
        clocks = <&cru MCLK_PDM>, <&cru HCLK_PDM>, <&cru PLL_CPLL>;
        clock-names = "pdm_clk", "pdm_hclk", "pdm_clk_root";
        rockchip,mclk-calibrate;
};
```

<!-- source-page: 62; block: en-0559 -->

4. 機能検証

<!-- source-page: 62; block: en-0560 -->

機能を有効にすると、amixer でクロックを微調整できます。

<!-- source-page: 62; block: en-0561 -->

例:RV1126のrk809サウンドカードの微調整オーディオ周波数

<!-- source-page: 62; block: en-0562 -->

```text
# cat /proc/asound/cards
 0 [rockchiprk809co]: rockchip_rk809- - rockchip,rk809-codec
                      rockchip,rk809-codec
# aplay -D hw:0,0 --period-size=1024 --buffer-size=4096 -f dat /dev/zero &
Playing raw data '/dev/zero' : Signed 16 bit Little Endian, Rate 48000 Hz, Stereo
# cat /sys/kernel/debug/clk/clk_summary | egrep "i2s0|cpll"
pll_cpll                          1        1        0   491519999
  cpll                            6       11        0   491519999
    mclk_i2s0_rx_div              1        1        0    12288000
      mclk_i2s0_rx_mux            1        1        0    12288000
        mclk_i2s0_rx              1        1        0    12288000
      mclk_i2s0_rx_fracdiv        0        0        0    12288000
    mclk_i2s0_tx_div              1        1        0    12288000
      mclk_i2s0_tx_mux            1        1        0    12288000
        mclk_i2s0_tx              2        2        0    12288000
          mclk_i2s0_tx_out2io     2        2        0    12288000
      mclk_i2s0_tx_fracdiv        0        0        0    12288000
# amixer contents
...
numid=3,iface=PCM,name='PCM Clk Compensation In PPM'
  ; type=INTEGER,access=rw------,values=1,min=-1000,max=1000,step=1
  : values=0
# amixer -- cset numid=3 10
numid=3,iface=PCM,name='PCM Clk Compensation In PPM'
  ; type=INTEGER,access=rw------,values=1,min=-1000,max=1000,step=1
  : values=10
# cat /sys/kernel/debug/clk/clk_summary | egrep "i2s0|cpll"
pll_cpll                          1        1        0   491524892
  cpll                            6       11        0   491524892
    mclk_i2s0_rx_div              1        1        0    12288123
      mclk_i2s0_rx_mux            1        1        0    12288123
        mclk_i2s0_rx              1        1        0    12288123
      mclk_i2s0_rx_fracdiv        0        0        0    12288123
    mclk_i2s0_tx_div              1        1        0    12288123
      mclk_i2s0_tx_mux            1        1        0    12288123
        mclk_i2s0_tx              2        2        0    12288123
          mclk_i2s0_tx_out2io     2        2        0    12288123
      mclk_i2s0_tx_fracdiv        0        0        0    12288123
# amixer -- cset numid=3 -10
numid=3,iface=PCM,name='PCM Clk Compensation In PPM'
  ; type=INTEGER,access=rw------,values=1,min=-1000,max=1000,step=1
  : values=-10
pll_cpll                          1        1        0   491515106
  cpll                            6       11        0   491515106
    mclk_i2s0_rx_div              1        1        0    12287878
      mclk_i2s0_rx_mux            1        1        0    12287878
        mclk_i2s0_rx              1        1        0    12287878
      mclk_i2s0_rx_fracdiv        0        0        0    12287878
    mclk_i2s0_tx_div              1        1        0    12287878
      mclk_i2s0_tx_mux            1        1        0    12287878
        mclk_i2s0_tx              2        2        0    12287878
          mclk_i2s0_tx_out2io     2        2        0    12287878
      mclk_i2s0_tx_fracdiv        0        0        0    12287878
```

<!-- source-page: 63; block: en-0564 -->

### 2.8 DLP {#28-dlp}

<!-- source-page: 63; block: en-0565 -->

シングルダイおよびマルチダイのシナリオでオーディオ デジタル ループバックをサポートします。 I2S/I2STDM/SAI コントローラーをサポートします。

<!-- source-page: 64; block: en-0566 -->

#### 2.8.1 ループバックモード {#281-loopback-mode}

<!-- source-page: 64; block: en-0567 -->

現在、次のループバック モードをサポートしており、拡張することができます。

<!-- source-page: 64; block: en-0568 -->

```text
Mode List:
# amixer contents
numid=2,iface=MIXER,name='Software Digital Loopback Mode'
  ; type=ENUMERATED,access=rw------,values=1,items=7
  ; Item #0 'Disabled'
  ; Item #1 '2CH: 1 Loopback + 1 Mic'
  ; Item #2 '2CH: 1 Mic + 1 Loopback'
  ; Item #3 '2CH: 1 Mic + 1 Loopback-mixed'
  ; Item #4 '2CH: 2 Loopbacks'
  ; Item #5 '4CH: 2 Mics + 2 Loopbacks'
  ; Item #6 '4CH: 2 Mics + 1 Loopback-mixed'
  ; Item #7 "4CH: 4 Loopbacks",
  ; Item #8 "6CH: 4 Mics + 2 Loopbacks",
  ; Item #9 "6CH: 4 Mics + 1 Loopback-mixed",
  ; Item #10 "6CH: 6 Loopbacks",
  ; Item #11 "8CH: 6 Mics + 2 Loopbacks",
  ; Item #12 "8CH: 6 Mics + 1 Loopback-mixed",
  ; Item #13 "8CH: 8 Loopbacks",
  ; Item #14 "10CH: 8 Mics + 2 Loopbacks",
  ; Item #15 "10CH: 8 Mics + 1 Loopback-mixed",
  ; Item #16 "16CH: 8 Mics + 8 Loopbacks",
  : values=0
```

<!-- source-page: 64; block: en-0569 -->

例: i2s はデジタル ループバックを有効にします

<!-- source-page: 64; block: en-0570 -->

```text
Enable:
CONFIG_SND_SOC_ROCKCHIP_DLP
&i2s {
    rockchip,digital-loopback;
};
```

<!-- source-page: 64; block: en-0571 -->

### 2.9 ダイナミック DMA チャネル {#29-dynamic-dma-channel}

<!-- source-page: 64; block: en-0572 -->

RKプラットフォームはPL330とRKDMAコントローラをサポートしています。 PL330は、RKDMAがこれらの制限をしていない間、同時に8チャンネルで動作することができます。

<!-- source-page: 64; block: en-0573 -->

カーネル ASoC は静的に DMA チャネルを適用します。 PL330 が使用される場合、より周辺機器のタイムシェアはできません。この背景に基づいて、DMA チャンネルの音声動的リクエストとリリースが提供されます。

<!-- source-page: 64; block: en-0574 -->

```text
CONFIG_SND_SOC_DYNAMIC_DMA_CHAN
```

<!-- source-page: 65; block: en-0575 -->

### 2.10 パターンのデバッグ {#210-pattern-debug}

<!-- source-page: 65; block: en-0576 -->

タイミングの問題を簡単に分析できるように、PATTERN データの再生をサポートします。有効にすると、再生データは MSB ビット チェック、チャンネル ID などを含む固定シーケンスに置き換えられます。

<!-- source-page: 65; block: en-0577 -->

```text
commit 0083e5a0ce9fe6654e586c9021b7b3cf90b5bf3c
Author: Sugar Zhang <sugar.zhang@rock-chips.com>
Date:   Tue Aug 13 22:09:29 2024 +0800
    ALSA: pcm: Add support for pcm pattern playback
    CONFIG_SND_PCM_PATTERN_DEBUG
    * MSB check
    * channel id
    * as much as more 0/1 stress
    PATTERN8(x)     (0xa0 | (x))
    PATTERN16(x)    (0xab00 | (x))
    PATTERN32(x)    (0xabcabc00 | (x))
    e.g. 16bit 4ch pattern:
    0xab01 0xab02 0xab03 0xab04 0xab01 ...
    This pattern is only used for IOCTL_READ/WRITE, not
    suitable for MMAP.
```

<!-- source-page: 65; block: en-0578 -->

## 3. . デバッグ {#3-debugging}

<!-- source-page: 65; block: en-0579 -->

一般的なデバッグ ツールの紹介と応用。

<!-- source-page: 65; block: en-0580 -->

### 3.1 ハードウェア機器 {#31-hardware-instruments}

<!-- source-page: 65; block: en-0581 -->

#### 3.1.1 マルチメーター {#311-multimeter}

<!-- source-page: 65; block: en-0582 -->

チップのマニュアルに基づいてハードウェア電源を測定し、動作電圧が正常であることを確認します。 SoC 側では、IO ドメインの電圧がソフトウェア構成と一致していることを確認し、CODEC 側では、各パスの電源が手動の要件を満たしていることを確認します。

<!-- source-page: 65; block: en-0583 -->

例:RV1126 EVB、I2S0 に接続される RK817、CODEC は 1.8V で動作します。マルチメーターは図3-2 に示すように、1.8V になるハードウェア電圧を測定します。

<!-- source-page: 66; block: en-0584 -->

![ソース技術イラスト: 3.1.1 マルチメーター (p.) 66)](/docs/rockchip-audio/assets/en-p066-fig01.webp)

<!-- source-page: 66; block: en-0585 -->

図 3-1 I2S IO 電源

<!-- source-page: 66; block: en-0586 -->

以下に示すように、DTS 内の対応する電源ドメインの構成は 1.8v に設定されます。

<!-- source-page: 66; block: en-0587 -->

```text
&pmu_io_domains {
        status = "okay";
        ...
        vccio7-supply = <&vcc_1v8>;
};
```

<!-- source-page: 66; block: en-0588 -->

警告: ハードウェアの電源とソフトウェアの構成が一致しない場合、機能異常やチップの損傷、その他のリスクが発生する可能性があります。

<!-- source-page: 66; block: en-0589 -->

#### 3.1.2 オシロスコープ {#312-oscilloscope}

<!-- source-page: 66; block: en-0590 -->

オシロスコープを使用してクロックやデータなどのハードウェア信号を測定することは、デバッグにとって重要です。クロック周波数、振幅、デューティサイクル、ジッタなどを測定し、プロトコルの仕様に準拠しているかどうかを確認する必要があります。たとえば、動作電圧が 3.3V であるのに、実際のクロック信号が 2V のみである場合、外部デバイスが信号をプルダウンしたり、グランドへの短絡、または不正なソフトウェア電圧設定が原因である可能性があります。クロック信号とデータ信号をキャプチャし、特定のデータ パターンで分析してそれらが正しいかどうかを確認することも重要です。ロジック アナライザーもこの目的に使用できます。トリガー モードを使用すると、オーディオ ドロップアウト中に CLK 信号にジッターやグリッチがあるかどうかなど、問題のシーンをキャプチャできます。

<!-- source-page: 66; block: en-0591 -->

#### 3.1.3 信号発生器 {#313-signal-generator}

<!-- source-page: 66; block: en-0592 -->

信号発生器を使用して、方形波、三角波、正弦波などのさまざまな波形を生成できます。 ADC テストのコンテキストでは、信号発生器を使用して正弦波などの既知の入力信号を生成し、それを ADC に入力できます。次に、ADC の出力を入力信号と比較して、ADC の歪みレベルと精度を評価できます。

<!-- source-page: 67; block: en-0593 -->

#### 3.1.4 AP アナライザー {#314-ap-analyzer}

<!-- source-page: 67; block: en-0594 -->

CODEC パフォーマンス アナライザは、CODEC システムのアナログ - デジタルまたはデジタル - アナログ コンバータ (ADC/DAC) のさまざまなパフォーマンス パラメータをテストおよび分析するために使用されます。これを使用して、デジタル インターフェイス信号をテストし、信号対雑音比 (SNR)、全高調波歪み (THD)、ダイナミック レンジ、その他のパフォーマンス メトリックなどのアナログ信号パラメータを測定できます。このツールを使用すると、エンジニアはコーデックのパフォーマンスに関する問題を特定し、それに応じてシステムを最適化できます。

<!-- source-page: 67; block: en-0595 -->

### 3.2 デバッグコマンド {#32-debug-commands}

<!-- source-page: 67; block: en-0596 -->

#### 3.2.1 プロシージャ {#321-procfs}

<!-- source-page: 67; block: en-0597 -->

サウンド カードが正常に登録されたことを確認し、/proc ファイル システムをチェックできます。

<!-- source-page: 67; block: en-0598 -->

/proc/asound ディレクトリに移動して、カード ファイルの内容を確認できます。カード ファイルには、システムに登録されているすべてのサウンド カードのリストが含まれています。

<!-- source-page: 67; block: en-0599 -->

次のコマンドを使用して、カード ファイルの内容を表示できます。

<!-- source-page: 67; block: en-0600 -->

```text
# cat /proc/asound/cards
 0 [rockchiprk809co]: rockchip_rk809- - rockchip,rk809-codec
                      rockchip,rk809-codec
 7 [Loopback       ]: Loopback - Loopback
                      Loopback 1
# ls /dev/snd/
by-path    controlC7  pcmC0D0p  pcmC7D0p  pcmC7D1p
controlC0  pcmC0D0c   pcmC7D0c  pcmC7D1c  timer
```

<!-- source-page: 67; block: en-0601 -->

サウンド カードが正常に登録されている場合は、出力にその名前と番号が表示されるはずです。

<!-- source-page: 67; block: en-0602 -->

#### 3.2.2 clk の概要 {#322-clk-summary}

<!-- source-page: 67; block: en-0603 -->

オーディオ クロックをクエリして、正しく設定されていることを確認します。

<!-- source-page: 67; block: en-0604 -->

例: i2s0 mclk とそれに対応する PLL の周波数をクエリします。結果: mclk は 12288000 Hz、ソースは cpll です。

<!-- source-page: 68; block: en-0605 -->

```text
# cat /sys/kernel/debug/clk/clk_summary | egrep "i2s0|pll"
pll_cpll                          1        1        0   500000000
  cpll                            5       10        0   500000000
    mclk_i2s0_rx_div              0        0        0   500000000
      mclk_i2s0_rx_fracdiv        0        0        0    12288000
        mclk_i2s0_rx_mux          0        0        0    12288000
          mclk_i2s0_rx            0        0        0    12288000
    mclk_i2s0_tx_div              1        1        0   500000000
      mclk_i2s0_tx_fracdiv        1        1        0    12288000
        mclk_i2s0_tx_mux          1        1        0    12288000
          mclk_i2s0_tx            1        1        0    12288000
            mclk_i2s0_tx_out2io   2        2        0    12288000
```

<!-- source-page: 68; block: en-0606 -->

#### 3.2.3 登録 {#323-register}

<!-- source-page: 68; block: en-0607 -->

##### 3.2.3.1 ioコマンド {#3231-io-command}

<!-- source-page: 68; block: en-0608 -->

「io」コマンドを使用してレジスタ(SOCレジスタのクエリに適しています)を表示または変更し、チップのマニュアルで構成と動作ステータスを確認できます。

<!-- source-page: 68; block: en-0609 -->

```text
# cat /proc/iomem | grep i2s
ff800000-ff800fff : i2s@ff800000
#
# io -4 -l 0x40 0xff800000
ff800000:  7200000f 004e000f 10003f3f 00000010
ff800010:  000f0110 01f00000 00000000 00000003
ff800020:  00000000 00000000 00000000 0000001f
ff800030:  00003eff 00003eff 00000303 20150001
```

<!-- source-page: 68; block: en-0610 -->

##### 3.2.3.2 レグマップ {#3232-regmap}

<!-- source-page: 68; block: en-0611 -->

regmap ノードを介してレジスタを表示します (読み取り専用)。

<!-- source-page: 68; block: en-0612 -->

```text
# ls /sys/kernel/debug/regmap/
0-0020-rk817-codec
ff800000.i2s
...
# cat /sys/kernel/debug/regmap/0-0020-rk817-codec/registers
12: 03
13: f4
14: 00
15: ff
16: 00
17: 40
18: 48
19: 00
1a: 00
1b: ff
1c: 00
1d: 00
1e: 02
1f: 00
...
```

<!-- source-page: 69; block: en-0614 -->

注: regmap はキャッシュ メカニズムに基づいています。レジスタが io コマンドを通じて直接変更された場合、ドライバーがレジスタ タイプを揮発性に設定するか、regmap キャッシュを無効にしない限り、regmap ノードは更新されたレジスタを反映しません。

<!-- source-page: 69; block: en-0615 -->

例: regmap キャッシュを無効にして、正しいレジスタ値を取得します。

<!-- source-page: 69; block: en-0616 -->

```text
# cd /sys/kernel/debug/regmap/ff800000.i2s/
# cat registers /* dump register by regmap */
00: 7200000f
04: 004e000f
08: 10003f3f
0c: XXXXXXXX
10: 000f0010
14: 01f00000
18: XXXXXXXX
1c: 00000000
20: XXXXXXXX
24: XXXXXXXX
2c: XXXXXXXX
30: 00003eff
34: 00003eff
38: 00000303
# io -4 0xff800000 0x0  /* set 0xff800000 to 0 */
# io -4 -l 0x40 0xff800000  /* dump to check value of 0xff800000, now it's 0 */
ff800000:  00000000 004e000f 10003f3f 00000000
ff800010:  000f0010 01f00000 00000000 00000000
ff800020:  00000000 00000000 00000000 00000000
ff800030:  00003eff 00003eff 00000303 20150001
# cat registers /* dump register by regmap */
00: 7200000f    /* it's still old value */04: 004e000f
08: 10003f3f
0c: XXXXXXXX
10: 000f0010
14: 01f00000
18: XXXXXXXX
1c: 00000000
20: XXXXXXXX
24: XXXXXXXX
2c: XXXXXXXX
30: 00003eff
34: 00003eff
38: 00000303
# echo N > cache_only
[148833.374641] rockchip-i2s-tdm ff800000.i2s: debugfs cache_only=N forced: syncing cache
# echo Y > cache_bypass
[148834.760274] rockchip-i2s-tdm ff800000.i2s: debugfs cache_bypass=Y forced
# cat registers /* dump again, now it's correct */
00: 00000000
04: 004e000f
08: 10003f3f
0c: 00000000
10: 000f0010
14: 01f00000
18: 00000000
1c: 00000000
20: 00000000
24: 00000000
2c: 00000000
30: 00003eff
34: 00003eff
38: 00000303
```

<!-- source-page: 70; block: en-0618 -->

##### 3.2.3.3 i2c ツール {#3233-i2c-tools}

<!-- source-page: 70; block: en-0619 -->

i2c ツールを使用してコーデック レジスタ (i2c タイプのコーデック デバイスに適した) を表示または変更し、コーデック マニュアルで設定と動作ステータスを確認します。

<!-- source-page: 70; block: en-0620 -->

###### 3.2.3.3.1 i2cdetect {#32331-i2cdetect}

<!-- source-page: 70; block: en-0621 -->

i2c バス上のデバイスを検出する

<!-- source-page: 70; block: en-0622 -->

```text
Usage: i2cdetect [-y] [-a] [-q|-r] I2CBUS [FIRST LAST]
       i2cdetect -F I2CBUS
       i2cdetect -l
  I2CBUS is an integer or an I2C bus name
  If provided, FIRST and LAST limit the probing range.
```

<!-- source-page: 70; block: en-0623 -->

例: i2c0 バス上のデバイスのクエリ

<!-- source-page: 70; block: en-0624 -->

```text
# i2cdetect -y 0
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --20: UU -- -- -- -- -- -- -- -- -- -- -- -- -- -- --30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --70: -- -- -- -- -- -- -- --
```

<!-- source-page: 71; block: en-0625 -->

###### 3.2.3.3.2 i2cdump {#32332-i2cdump}

<!-- source-page: 71; block: en-0626 -->

デバイスのすべてのレジスタをダンプします

<!-- source-page: 71; block: en-0627 -->

```text
Usage: i2cdump [-f] [-y] [-r first-last] I2CBUS ADDRESS [MODE [BANK [BANKREG]]]
  I2CBUS is an integer or an I2C bus name
  ADDRESS is an integer (0x03 - 0x77)
  MODE is one of:
    b (byte, default)
    w (word)
    W (word on even register addresses)
    s (SMBus block)
    i (I2C block)
    c (consecutive byte)
    Append p for SMBus PEC
```

<!-- source-page: 71; block: en-0628 -->

例: i2c0 バス下の rk817 (デバイス アドレス: 0x20) のレジスタをクエリします。0x12 ～ 0x4f はコーデック レジスタです。

<!-- source-page: 71; block: en-0629 -->

```text
# i2cdump -f -y 0 0x20 b
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00: 03 35 18 10 08 17 04 00 00 00 01 01 00 80 02 00
10: 00 00 03 f4 00 ff 00 40 48 00 00 ff 00 00 02 00
20: 00 00 00 00 ff 00 00 1f 00 99 00 00 00 00 00 03
30: 04 03 03 00 a5 02 00 00 11 03 03 00 00 e0 0f 09
40: a5 7f 04 58 2d 0c a5 00 00 00 00 0f 20 00 0f 88
50: 8c 00 01 00 01 b0 44 1e 00 60 16 6a 16 6a ff f8
60: ff f8 00 00 00 00 00 00 00 00 00 16 66 01 d7 00
70: 00 00 00 00 ff ed d6 58 16 6a ff f9 00 00 00 00
80: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
90: 60 81 d5 7f fb df ca 81 d2 ff 00 00 00 00 00 00
a0: 00 00 00 00 b8 00 00 00 00 00 00 00 00 00 00 00
b0: 00 0f 0f 0f 0f ad 0e ff ff 00 64 18 18 64 12 18
c0: 64 00 00 64 62 62 64 ff ff ff ff ff 08 08 30 30
d0: 08 08 30 30 30 30 18 14 58 58 6c 6c 6c 6c 0b 33
e0: 00 00 00 55 a2 c8 c5 40 00 ff 22 03 0a 80 94 0b
f0: c0 8c a0 40 18 10 00 86 00 dc 00 ff 00 ff 60 00
```

<!-- source-page: 71; block: en-0630 -->

###### 3.2.3.3.3 i2cset {#32333-i2cset}

<!-- source-page: 71; block: en-0631 -->

単一のレジスタ値を変更する

<!-- source-page: 71; block: en-0632 -->

```text
Usage: i2cset [-f] [-y] [-m MASK] [-r] I2CBUS CHIP-ADDRESS DATA-ADDRESS [VALUE] ... [MODE]
  I2CBUS is an integer or an I2C bus name
  ADDRESS is an integer (0x03 - 0x77)
  MODE is one of:
    c (byte, no value)
    b (byte data, default)
    w (word data)
    i (I2C block data)
    s (SMBus block data)
    Append p for SMBus PEC
```

<!-- source-page: 72; block: en-0633 -->

例: register-0x12 の値を 0 に設定します。

<!-- source-page: 72; block: en-0634 -->

```text
# i2cset -f -y -r 0 0x20 0x12 0x0 b
Value 0x00 written, readback matched
```

<!-- source-page: 72; block: en-0635 -->

###### 3.2.3.3.4 i2cget {#32334-i2cget}

<!-- source-page: 72; block: en-0636 -->

単一のレジスタ値を問い合わせる

<!-- source-page: 72; block: en-0637 -->

```text
Usage: i2cget [-f] [-y] I2CBUS CHIP-ADDRESS [DATA-ADDRESS [MODE]]
  I2CBUS is an integer or an I2C bus name
  ADDRESS is an integer (0x03 - 0x77)
  MODE is one of:
    b (read byte data, default)
    w (read word data)
    c (write byte/read byte)
    Append p for SMBus PEC
```

<!-- source-page: 72; block: en-0638 -->

例: register-0x12 の値を取得する

<!-- source-page: 72; block: en-0639 -->

```text
# i2cget -f -y 0 0x20 0x12 b
0x00
```

<!-- source-page: 72; block: en-0640 -->

詳細については、i2c-tools を参照してください。

<!-- source-page: 72; block: en-0641 -->

#### 3.2.4 alsa-utils {#324-alsa-utils}

<!-- source-page: 72; block: en-0642 -->

RK Linux SDK には、デフォルトで alsa-utils ツールが付属しています。

<!-- source-page: 72; block: en-0643 -->

##### 3.2.4.1 プレイ {#3241-aplay}

<!-- source-page: 72; block: en-0644 -->

```text
Usage: aplay [OPTION]... [FILE]...
-h, --help              help
    --version           print current version
-l, --list-devices      list all soundcards and digital audio devices
-L, --list-pcms         list device names
-D, --device=NAME       select PCM by name
-q, --quiet             quiet mode
-t, --file-type TYPE    file type (voc, wav, raw or au)
-c, --channels=#        channels
-f, --format=FORMAT     sample format (case insensitive)
-r, --rate=#            sample rate
-d, --duration=#        interrupt after # seconds
-s, --samples=#         interrupt after # samples per channel
-M, --mmap              mmap stream
-N, --nonblock          nonblocking mode
-F, --period-time=#     distance between interrupts is # microseconds
-B, --buffer-time=#     buffer duration is # microseconds
    --period-size=#     distance between interrupts is # frames
    --buffer-size=#     buffer duration is # frames
-A, --avail-min=#       min available space for wakeup is # microseconds
-R, --start-delay=#     delay for automatic PCM start is # microseconds
                        (relative to buffer size if <= 0)
-T, --stop-delay=#      delay for automatic PCM stop is # microseconds from xrun
-v, --verbose           show PCM structure and setup (accumulative)
-V, --vumeter=TYPE      enable VU meter (TYPE: mono or stereo)
-I, --separate-channels one file for each channel
-i, --interactive       allow interactive operation from stdin
-m, --chmap=ch1,ch2,..  Give the channel map to override or follow
    --disable-resample  disable automatic rate resample
    --disable-channels  disable automatic channel conversions
    --disable-format    disable automatic format conversions
    --disable-softvol   disable software volume control (softvol)
    --test-position     test ring buffer position
    --test-coef=#       test coefficient for ring buffer position (default 8)
                        expression for validation is: coef * (buffer_size / 2)
    --test-nowait       do not wait for ring buffer - eats whole CPU
    --max-file-time=#   start another output file when the old file has recorded
                        for this many seconds
    --process-id-file   write the process ID here
    --use-strftime      apply the strftime facility to the output file name
    --dump-hw-params    dump hw_params of the device
    --fatal-errors      treat all errors as fatal
```

<!-- source-page: 73; block: en-0646 -->

例: 48kHz サンプルレート、2 チャンネル、16 ビットのミュートデータをサウンドカード 0 経由で再生します。

<!-- source-page: 73; block: en-0647 -->

```text
# aplay -D hw:0,0 --period-size=1024 --buffer-size=4096 -r 48000 -c 2 -f s16_le /dev/zero
```

<!-- source-page: 73; block: en-0648 -->

##### 3.2.4.2 レコード {#3242-arecord}

<!-- source-page: 73; block: en-0649 -->

```text
Usage: arecord [OPTION]... [FILE]...
-h, --help              help
    --version           print current version
-l, --list-devices      list all soundcards and digital audio devices
-L, --list-pcms         list device names
-D, --device=NAME       select PCM by name
-q, --quiet             quiet mode
-t, --file-type TYPE    file type (voc, wav, raw or au)
-c, --channels=#        channels
-f, --format=FORMAT     sample format (case insensitive)
-r, --rate=#            sample rate
-d, --duration=#        interrupt after # seconds
-s, --samples=#         interrupt after # samples per channel
-M, --mmap              mmap stream
-N, --nonblock          nonblocking mode
-F, --period-time=#     distance between interrupts is # microseconds
-B, --buffer-time=#     buffer duration is # microseconds
    --period-size=#     distance between interrupts is # frames
    --buffer-size=#     buffer duration is # frames
-A, --avail-min=#       min available space for wakeup is # microseconds
-R, --start-delay=#     delay for automatic PCM start is # microseconds
                        (relative to buffer size if <= 0)
-T, --stop-delay=#      delay for automatic PCM stop is # microseconds from xrun
-v, --verbose           show PCM structure and setup (accumulative)
-V, --vumeter=TYPE      enable VU meter (TYPE: mono or stereo)
-I, --separate-channels one file for each channel
-i, --interactive       allow interactive operation from stdin
-m, --chmap=ch1,ch2,..  Give the channel map to override or follow
    --disable-resample  disable automatic rate resample
    --disable-channels  disable automatic channel conversions
    --disable-format    disable automatic format conversions
    --disable-softvol   disable software volume control (softvol)
    --test-position     test ring buffer position
    --test-coef=#       test coefficient for ring buffer position (default 8)
                        expression for validation is: coef * (buffer_size / 2)
    --test-nowait       do not wait for ring buffer - eats whole CPU
    --max-file-time=#   start another output file when the old file has recorded
                        for this many seconds
    --process-id-file   write the process ID here
    --use-strftime      apply the strftime facility to the output file name
    --dump-hw-params    dump hw_params of the device
    --fatal-errors      treat all errors as fatal
```

<!-- source-page: 74; block: en-0651 -->

例: サウンド カード 0 を使用して、16kHz サンプル レート、8 チャンネル、32 ビットでオーディオを録音します。

<!-- source-page: 74; block: en-0652 -->

```text
# arecord -D hw:0,0 --period-size=1024 --buffer-size=4096 -r 16000 -c 8 -f s32_le r.wav
```

<!-- source-page: 74; block: en-0653 -->

##### 3.2.4.3 レコード |遊ぶ {#3243-arecord--aplay}

<!-- source-page: 74; block: en-0654 -->

この 2 つはパイプラインを介して接続してループバック機能を実現でき、ドライバーのデバッグやメトリックのテストに便利です。

<!-- source-page: 74; block: en-0655 -->

例: サウンド カード 0 キャプチャ - &gt; サウンド カード 1 再生

<!-- source-page: 74; block: en-0656 -->

```text
# arecord -D hw:0,0 --period-size=1024 --buffer-size=4096 -r 48000 -c 2 -f s16_le -t raw |
aplay -D hw:1,0 --period-size=1024 --buffer-size=4096 -r 48000 -c 2 -f s16_le -t raw
```

<!-- source-page: 74; block: en-0657 -->

##### 3.2.4.4 ミキサー {#3244-amixer}

<!-- source-page: 74; block: en-0658 -->

コーデックの内部パススイッチを制御し、コーデックマニュアルの音声トポロジー図を参照して、オーディオストリームルーティング、ボリュームコントロールなどを実行します(図3-2 RK3308コーデックなど)

<!-- source-page: 75; block: en-0659 -->

![ソース技術イラスト:3.2.4.4 amixer (p.) 75) 74](/docs/rockchip-audio/assets/en-p075-fig01.webp)

<!-- source-page: 75; block: en-0660 -->

図3-2 RK3308コーデック

<!-- source-page: 75; block: en-0661 -->

```text
Usage: amixer <options> [command]
Available options:
  -h,--help       this help
  -c,--card N     select the card
  -D,--device N   select the device, default 'default'
  -d,--debug      debug mode
  -n,--nocheck    do not perform range checking
  -v,--version    print version of this program
  -q,--quiet      be quiet
  -i,--inactive   show also inactive controls
  -a,--abstract L select abstraction level (none or basic)
  -s,--stdin      Read and execute commands from stdin sequentially
  -R,--raw-volume Use the raw value (default)
  -M,--mapped-volume Use the mapped volume
Available commands:
  scontrols       show all mixer simple controls
  scontents       show contents of all mixer simple controls (default command)
  sset sID P      set contents for one mixer simple control
  sget sID        get contents for one mixer simple control
  controls        show all controls for given card
  contents        show contents of all controls for given card
  cset cID P      set control contents for one control
  cget cID        get control contents for one control
```

<!-- source-page: 76; block: en-0663 -->

例: サウンド カードのコントロールをクエリし、再生パスを SPK に切り替えます。

<!-- source-page: 76; block: en-0664 -->

```text
# amixer -c 0 contents
numid=1,iface=MIXER,name='Playback Path'
  ; type=ENUMERATED,access=rw------,values=1,items=11
  ; Item #0 'OFF'
  ; Item #1 'RCV'
  ; Item #2 'SPK'
  ; Item #3 'HP'
  ; Item #4 'HP_NO_MIC'
  ; Item #5 'BT'
  ; Item #6 'SPK_HP'
  ; Item #7 'RING_SPK'
  ; Item #8 'RING_HP'
  ; Item #9 'RING_HP_NO_MIC'
  ; Item #10 'RING_SPK_HP'
  : values=0
...
# amixer -c 0 cset numid=1 2
numid=1,iface=MIXER,name='Playback Path'
  ; type=ENUMERATED,access=rw------,values=1,items=11
  ; Item #0 'OFF'
  ; Item #1 'RCV'
  ; Item #2 'SPK'
  ; Item #3 'HP'
  ; Item #4 'HP_NO_MIC'
  ; Item #5 'BT'
  ; Item #6 'SPK_HP'
  ; Item #7 'RING_SPK'
  ; Item #8 'RING_HP'
  ; Item #9 'RING_HP_NO_MIC'
  ; Item #10 'RING_SPK_HP'
  : values=2
```

<!-- source-page: 76; block: en-0665 -->

##### 3.2.4.5 アルサループ {#3245-alsaloop}

<!-- source-page: 76; block: en-0666 -->

あらゆるサウンドカード間のルーティングをサポート

<!-- source-page: 76; block: en-0667 -->

適応型クロック同期をサポート

<!-- source-page: 76; block: en-0668 -->

自己適応型リサンプリングをサポート

<!-- source-page: 76; block: en-0669 -->

ミキサーコントロールのリダイレクトをサポート

<!-- source-page: 76; block: en-0670 -->

```text
Usage: alsaloop [OPTION]...
-h,--help      help
-g,--config    configuration file (one line = one job specified)
-d,--daemonize daemonize the main process and use syslog for errors
-P,--pdevice   playback device
-C,--cdevice   capture device
-X,--pctl      playback ctl device
-Y,--cctl      capture ctl device
-l,--latency   requested latency in frames
-t,--tlatency  requested latency in usec (1/1000000sec)
-f,--format    sample format
-c,--channels  channels
-r,--rate      rate
-n,--resample  resample in alsa-lib
-A,--samplerate use converter (0=sincbest,1=sincmedium,2=sincfastest,
                               3=zerohold,4=linear)
-B,--buffer    buffer size in frames
-E,--period    period size in frames
-s,--seconds   duration of loop in seconds
-b,--nblock    non-block mode (very early process wakeup)
-S,--sync      sync mode(0=none,1=simple,2=captshift,3=playshift,4=samplerate,
                         5=auto)
-a,--slave     stream parameters slave mode (0=auto, 1=on, 2=off)
-T,--thread    thread number (-1 = create unique)
-m,--mixer  redirect mixer, argument is:
            SRC_SLAVE_ID(PLAYBACK)[@DST_SLAVE_ID(CAPTURE)]
-O,--ossmixer   rescan and redirect oss mixer, argument is:
            ALSA_ID@OSS_ID  (for example: "Master@VOLUME")
-e,--effect    apply an effect (bandpass filter sweep)
-v,--verbose   verbose mode (more -v means more verbose)
-w,--workaround use workaround (serialopen)
-U,--xrun      xrun profiling
-W,--wake      process wake timeout in ms
-z,--syslog    use syslog for errors
Recognized sample formats are: S8 U8 S16_LE S16_BE U16_LE U16_BE S24_LE S24_BE U24_LE U24_BE
S32_LE S32_BE U32_LE U32_BE FLOAT_LE FLOAT_BE FLOAT64_LE FLOAT64_BE IEC958_SUBFRAME_LE
IEC958_SUBFRAME_BE MU_LAW A_LAW IMA_ADPCM MPEG GSM SPECIAL S24_3LE S24_3BE U24_3LE U24_3BE
S20_3LE S20_3BE U20_3LE U20_3BE S18_3LE S18_3BE U18_3LE U18_3BE G723_24 G723_24_1B G723_40
G723_40_1B DSD_U8 DSD_U16_LE DSD_U32_LE DSD_U16_BE
Tip #1 (usable 500ms latency, good CPU usage, superb xrun prevention):
  alsaloop -t 500000
Tip #2 (superb 1ms latency, but heavy CPU usage):
  alsaloop -t 1000
Sync mode specification for capture to playback stream:
 0 or none       - do not touch the stream
 1 or simple     - add or remove samples to keep
                   both streams synchronized
 2 or captshift  - use driver for the capture device
                   (if supported) to compensate
                   the rate shift
 3 or playshift  - use driver for the playback device
                   (if supported) to compensate
                   the rate shift
 4 or samplerate - use samplerate library to do rate resampling
 5 or auto       - automatically selects the best method
                   in this order: captshift, playshift,
                   samplerate, simple
```

<!-- source-page: 78; block: en-0673 -->

例: サウンド カード 0 で録音されたオーディオはサウンド カード 1 で再生され、同期モードでは戦略 1 (サンプルの追加または削除) が使用されます。

<!-- source-page: 78; block: en-0674 -->

```text
# alsaloop -C hw:0,0 -P hw:1,0 -t 10000  -A 3 -S 1 -b -v
```

<!-- source-page: 78; block: en-0675 -->

注:

<!-- source-page: 78; block: en-0676 -->

サウンド カード 0 と 1 のクロック ソースが同じ (同じ OSC など) の場合、非同期累積エラーは発生しません。サウンド カード 0 が UAC (PC からのクロック ソース) で、サウンド カード 1 がシステム サウンド カード (デバイスからのクロック ソース) の場合、クロック ソースが異なるため、時間の経過とともに累積エラーが必然的に発生し、音声のドロップアウトにつながります。この場合、ソフトウェア補正 (サンプルの加算または減算など) またはハードウェア補正 (オーディオ クロック補正など) が必要になります。

<!-- source-page: 78; block: en-0677 -->

#### 3.2.5 tiny-alsa {#325-tiny-alsa}

<!-- source-page: 78; block: en-0678 -->

RK Android SDK にはデフォルトで tiny-alsa ツールが付属しています。

<!-- source-page: 78; block: en-0679 -->

##### 3.2.5.1 tinypcminfo {#3251-tinypcminfo}

<!-- source-page: 78; block: en-0680 -->

サウンド カードがサポートするサンプリング レート、フォーマット、チャンネル数などを問い合わせます。

<!-- source-page: 78; block: en-0681 -->

```text
Usage: tinypcminfo [-D card] [-d device]
```

<!-- source-page: 78; block: en-0682 -->

例:

<!-- source-page: 78; block: en-0683 -->

```text
# tinypcminfo -D 0
Info for card 0, device 0:
PCM out:
Access: 0x000009
Format0: 0x000044
Format1: 0x000010
Format Name: S16_LE, S24_LE, S32_LE
Subformat: 0x000001
Rate: min=16000Hz max=48000Hz
Channels: min=2 max=2
Sample bits: min=16 max=32
Period size: min=4 max=65536
Period count: min=2 max=4096
PCM in:
Access: 0x000009
Format0: 0x000044
Format1: 0x000010
Format Name: S16_LE, S24_LE, S32_LE
Subformat: 0x000001
Rate: min=16000Hz max=48000Hz
Channels: min=2 max=2
Sample bits: min=16 max=32
Period size: min=4 max=65536
Period count: min=2 max=4096
```

<!-- source-page: 79; block: en-0685 -->

##### 3.2.5.2 タイニープレイ {#3252-tinyplay}

<!-- source-page: 79; block: en-0686 -->

```text
Usage: tinyplay file.wav [-D card] [-d device] [-p period_size] [-n n_periods]
```

<!-- source-page: 79; block: en-0687 -->

例: 1k0 オーディオ ファイルを再生する

<!-- source-page: 79; block: en-0688 -->

```text
# tinyplay /sdcard/1k0.wav -D 0 -d 0 -p 1024 -n 3
Playing sample: 2 ch, 44100 hz, 32 bit
```

<!-- source-page: 79; block: en-0689 -->

##### 3.2.5.3 タイニーキャップ {#3253-tinycap}

<!-- source-page: 79; block: en-0690 -->

```text
Usage: tinycap file.wav [-D card] [-d device] [-c channels] [-r rate] [-b bits] [-p
period_size] [-n n_periods]
```

<!-- source-page: 79; block: en-0691 -->

例: 44.1k サンプルレートでオーディオを録音する

<!-- source-page: 79; block: en-0692 -->

```text
# tinycap /sdcard/rec.wav -D 0 -d 0 –c 2 –r 44100 –b 16 –p 1024 –n 3
```

<!-- source-page: 79; block: en-0693 -->

##### 3.2.5.4 タイニーミックス {#3254-tinymix}

<!-- source-page: 79; block: en-0694 -->

コーデックの内部パス切り替えやボリュームコントロールなどを制御します。エフェクトはamixerと同等です。

<!-- source-page: 79; block: en-0695 -->

```text
usage: tinymix [-D card]
```

<!-- source-page: 79; block: en-0696 -->

例: モノラルパススイッチをオンにする

<!-- source-page: 80; block: en-0697 -->

```text
# tinymix
Mixer name: 'rockchip,rt5640-codec'
Number of controls: 123
ctl     type    num    name                                    value
0       BOOL    1      Mono Playback Switch                    Off
1       INT     2      Mono DAC Playback Volume                175 175
2       BOOL    2      Speaker Channel Switch                  Off Off
3       INT     2      Speaker Playback Volume                 31 31
4       BOOL    2      HP Channel Switch                       Off Off
...
# tinymix "Mono Playback Switch" 1
Mono Playback Switch: On
```

<!-- source-page: 80; block: en-0698 -->

#### 3.2.6 xrunプロファイリング {#326-xrun-profiling}

<!-- source-page: 80; block: en-0699 -->

オーディオ処理のコンテキストでは、xrun はオーディオ データ フローが中断または中断され、オーディオ出力と入力の間の同期が失われるときに発生するエラー状態です。 xrun には、アンダーランとオーバーランの 2 つのタイプがあります。

<!-- source-page: 80; block: en-0700 -->

アンダーランは、オーディオ デバイスが再生する時間内にオーディオ バッファーにデータが満たされない場合に発生し、その結果、オーディオ出力にギャップや無音が発生します。オーバーランは、オーディオ バッファーが時間内に読み取られない場合に発生し、オーディオ デバイスが受信オーディオ データの一部を破棄します。

<!-- source-page: 80; block: en-0701 -->

Linux カーネルでは、ALSA (Advanced Linux Sound Architecture) フレームワークが xrun の処理をサポートします。 ALSA は、オーディオ データの継続的なフローを確保し、xrun の発生を防ぐためのバッファ管理システムを提供します。 xrun が発生すると、ALSA は割り込みを生成してオーディオ デバイス ドライバーにバッファが空かいっぱいであることを通知します。これにより、ドライバーは xrun の再発を防ぐために必要に応じてバッファを補充またはフラッシュできるようになります。

<!-- source-page: 80; block: en-0702 -->

xrun を効果的に処理するには、低遅延かつ高スループットのリアルタイム オーディオ処理をサポートするようにオーディオ デバイス ドライバーを設計する必要があります。これには、プリフェッチやダブル バッファリングなどの効率的なバッファリング技術を使用して、オーディオ データを常に再生または録音できるようにすることが含まれます。さらに、オーディオ デバイス ドライバーは、オーディオ データ送信の遅延を最小限に抑えるように最適化する必要があり、xrun からできるだけ早く回復するためにエラー処理ルーチンを実装する必要があります。

<!-- source-page: 80; block: en-0703 -->

##### 3.2.6.1 xrun kmsg {#3261-xrun-kmsg}

<!-- source-page: 80; block: en-0704 -->

1. XRUN 設定を有効にする

<!-- source-page: 80; block: en-0705 -->

```text
CONFIG_SND_DEBUG
CONFIG_SND_PCM_XRUN_DEBUG
CONFIG_SND_VERBOSE_PROCFS
```

<!-- source-page: 80; block: en-0706 -->

xrun デバッグ スイッチを次の表 3-1 に示します。すべてのスイッチをサポートする必要がある場合は、合計を計算するだけです。

<!-- source-page: 81; block: en-0707 -->

| ビット値 | 説明 |
| --- | --- |
| 1 | 基本的なデバッグ - ksyslog インターフェイスで xruns を表示します |
| 2 | ダンプ スタック - 基本的なデバッグ用のダンプ スタック |
| 4 | Jiffies チェック - jiffies (カーネル内単調クロックの一種) と位置を比較し、基本的なデバッグが有効になっているときに何が変更されたかを表示します。 |

<!-- source-page: 81; block: en-0708 -->

表 3-1 xrun デバッグ スイッチ

<!-- source-page: 81; block: en-0709 -->

2. サウンド カード 0 再生デバイスのすべての xrun デバッグ スイッチを有効にする

<!-- source-page: 81; block: en-0710 -->

```text
# echo 7 > /proc/asound/card0/pcm0p/xrun_debug
```

<!-- source-page: 81; block: en-0711 -->

3. 再生の dma リングバッファがアンダーランした場合、同様のログの例は次のとおりです。

<!-- source-page: 81; block: en-0712 -->

```text
asoc-simple-card rk809-sound: XRUN: pcmC0D0p:0
CPU: 3 PID: 657 Comm: sh Not tainted 4.19.161 #509
Hardware name: Generic DT based system
[<b010f47c>] (unwind_backtrace) from [<b010b9a8>] (show_stack+0x10/0x14)
[<b010b9a8>] (show_stack) from [<b0850b58>] (dump_stack+0x90/0xa4)
[<b0850b58>] (dump_stack) from [<b06a39c4>] (__snd_pcm_xrun+0xa0/0x114)
[<b06a39c4>] (__snd_pcm_xrun) from [<b069dac4>] (snd_pcm_stop_xrun+0x64/0x68)
[<b069dac4>] (snd_pcm_stop_xrun) from [<b0695c4c>](snd_info_text_entry_release+0x34/0x7c)
[<b0695c4c>] (snd_info_text_entry_release) from [<b02694a4>] (close_pdeo+0x54/0x100)
[<b02694a4>] (close_pdeo) from [<b02695c0>] (proc_reg_release+0x70/0x78)
[<b02695c0>] (proc_reg_release) from [<b0210ac8>] (__fput+0x88/0x1c4)
[<b0210ac8>] (__fput) from [<b01412d4>] (task_work_run+0x94/0xb4)
[<b01412d4>] (task_work_run) from [<b010b48c>] (do_work_pending+0xc8/0xd0)
[<b010b48c>] (do_work_pending) from [<b0101064>] (slow_work_pending+0xc/0x20)
```

<!-- source-page: 81; block: en-0713 -->

##### 3.2.6.2 xrun ftrace {#3262-xrun-ftrace}

<!-- source-page: 81; block: en-0714 -->

カーネル ログのデバッグ情報に加えて、xrun のトレース イベントは、hwptr や applptr などのより詳細なデバッグ情報を提供します。このセクションでは、カーネル トレース デバッグを有効にする必要があります。 ALSA でサポートされるカーネル トレース イベントを表 3-2 に示します。

<!-- source-page: 81; block: en-0715 -->

| トレースイベント | 説明 |
| --- | --- |
| snd_pcm:applptr の特長 | APPポインタを更新する |
| snd_pcm:hw_ptr_error | DMAポインタエラー |
| snd_pcm:xrun の | エックスラン |
| snd_pcm:hwptr | DMA ポインタを更新する |

<!-- source-page: 81; block: en-0716 -->

1. FTRACE 設定を有効にする

<!-- source-page: 82; block: en-0717 -->

```text
CONFIG_FUNCTION_TRACER
CONFIG_FUNCTION_GRAPH_TRACER
CONFIG_STACK_TRACER
CONFIG_DYNAMIC_FTRACE
```

<!-- source-page: 82; block: en-0718 -->

2. バックグラウンドでオーディオを再生する

<!-- source-page: 82; block: en-0719 -->

```text
# aplay -D hw:0,0 --period-size=128 --buffer-size=256 -r 48000 -f dat /dev/zero &
```

<!-- source-page: 82; block: en-0720 -->

3. オーディオ トレース イベントを有効にすると、バッファーのプロデューサーとコンシューマーの詳細な読み取り/書き込み情報を分析できるため、問題の特定が容易になります。

<!-- source-page: 82; block: en-0721 -->

```text
# cd /sys/kernel/debug/tracing
# echo "snd_pcm:applptr" >> set_event
# echo "snd_pcm:hwptr" >> set_event
# echo "snd_pcm:xrun" >> set_event
# cat trace | head -20
...
178.109942: applptr: pcmC0D0p/sub0: prev=0, curr=128, avail=128, period=128, buf=256
178.109981: applptr: pcmC0D0p/sub0: prev=128, curr=256, avail=0, period=128, buf=256
178.110224: hwptr:   pcmC0D0p/sub0: POS: pos=24, old=0, base=0, period=128, buf=256
178.110234: applptr: pcmC0D0p/sub0: prev=256, curr=280, avail=0, period=128, buf=256
178.112441: hwptr:   pcmC0D0p/sub0: IRQ: pos=128, old=24, base=0, period=128, buf=256
178.112510: applptr: pcmC0D0p/sub0: prev=280, curr=384, avail=0, period=128, buf=256
178.112553: hwptr:   pcmC0D0p/sub0: POS: pos=136, old=128, base=0, period=128, buf=256
178.112556: applptr: pcmC0D0p/sub0: prev=384, curr=392, avail=0, period=128, buf=256
178.115176: hwptr:   pcmC0D0p/sub0: IRQ: pos=0, old=136, base=0, period=128, buf=256
178.115270: applptr: pcmC0D0p/sub0: prev=392, curr=512, avail=0, period=128, buf=256
178.115321: hwptr:   pcmC0D0p/sub0: POS: pos=8, old=256, base=256, period=128, buf=256
178.115327: applptr: pcmC0D0p/sub0: prev=512, curr=520, avail=0, period=128, buf=256
```

<!-- source-page: 82; block: en-0722 -->

詳細については、kernel/Documentation/trace/* を参照してください。

<!-- source-page: 82; block: en-0723 -->

##### 3.2.6.3 トレースコマンド {#3263-trace-cmd}

<!-- source-page: 82; block: en-0724 -->

trace-cmd は ftrace のフロントエンド アプリケーションであり、次の例に示すように、 ftrace の操作手順を簡素化します。

<!-- source-page: 82; block: en-0725 -->

```text
# trace-cmd record -e snd_pcm:hwptr -e snd_pcm:applptr -e snd_pcm:xrun
# trace-cmd report
```

<!-- source-page: 82; block: en-0726 -->

詳細については、「trace-cmd」を参照してください。

<!-- source-page: 83; block: en-0727 -->

##### 3.2.6.4 カーネルシャーク {#3264-kernelshark}

<!-- source-page: 83; block: en-0728 -->

KernelSharkは、トレースcmdのデータをグラフィカルに示す、トレースcmdのフロントエンドアプリケーションです。 カーネルシャークについて

<!-- source-page: 83; block: en-0729 -->

### 3.3 PCツール {#33-pc-tools}

<!-- source-page: 83; block: en-0730 -->

Audacity と Audition はどちらも PC プラットフォーム用のオーディオ分析および処理ツールであり、ドロップアウト、ノイズ、歪み、一定周波数干渉などのオーディオの問題を分析するために使用できます。

<!-- source-page: 83; block: en-0731 -->

## 4. . よくある質問 {#4-faq}

<!-- source-page: 83; block: en-0732 -->

### 4.1 オーディオインターフェイスのサポート {#41-audio-interface-support}

<!-- source-page: 83; block: en-0733 -->

Rockchip オーディオ機能とチップのデータシートを参照してください。

<!-- source-page: 83; block: en-0734 -->

### 4.2 サウンドカードの登録に失敗しました {#42-failed-to-register-sound-cards}

<!-- source-page: 83; block: en-0735 -->

サウンド カードの追加の例に従って、サウンド カード ドライバーの構成がシステムにコンパイルされていることを確認します。

<!-- source-page: 83; block: en-0736 -->

kmsg に従って問題を特定する: DAI、CODEC、またはマシン。たとえば、次のログは、DAI が登録されていないことを示します。

<!-- source-page: 83; block: en-0737 -->

[ 0.584114] rk-multicodecs vad-sound: ASoC: CPU DAI (null) が登録されていません

<!-- source-page: 83; block: en-0738 -->

DAI 失敗かどうかを確認するには: DMA チャネル リソースが不足している場合、DAI 登録は失敗します。DMA を使用する他のモジュールを閉じて、再度確認します。

<!-- source-page: 83; block: en-0739 -->

CODEC が失敗したかどうかを確認するには、マルチメータとオシロスコープを使用して CODEC の電圧とクロックを測定し、同時に i2c デバイスの通信が正常であるかどうかを i2c-tools で確認します。

<!-- source-page: 83; block: en-0740 -->

### 4.3 再生しても音が出ない {#43-playback-has-no-sound}

<!-- source-page: 83; block: en-0741 -->

オーディオソースがミュートファイルではないことを確認してください。

<!-- source-page: 83; block: en-0742 -->

aplay または tinyplay を使用して再生し、問題がユーザー空間で発生しているかカーネルで発生しているかを判断します。

<!-- source-page: 83; block: en-0743 -->

タイムアウトによる I/O エラーの問題かどうかを判断するために、再生中に 10 秒以上待機します。

<!-- source-page: 83; block: en-0744 -->

amixer または tinymix を使用して、CODEC の内部 DAC パスがオンになっているかどうか、およびボリュームがミュートされているかどうかを確認します。

<!-- source-page: 83; block: en-0745 -->

レジスタの構成を確認し、チップマニュアルまたは CODEC マニュアル: IOMUX、DAI、CODEC で構成が正しいか確認してください。

<!-- source-page: 84; block: en-0746 -->

マルチメータとオシロスコープを使用して、電圧、クロック、データを測定します。電圧、クロックが正常で、データラインに波形があることを確認してください。コーデックの近端のアナログ出力信号が正常かどうかを測定し、PA によって有効になっている gpio のレベルを測定し、問題を段階的に特定します。

<!-- source-page: 84; block: en-0747 -->

### 4.4 再生歪み {#44-playback-distortion}

<!-- source-page: 84; block: en-0748 -->

1k0 オーディオ ファイルを再生するには、aplay または tinyplay を使用します。

<!-- source-page: 84; block: en-0749 -->

音量を調整して、歪みが音量レベルに関係しているかどうかを確認します。

<!-- source-page: 84; block: en-0750 -->

オシロスコープを使用して、CODEC 出力信号にクリッピングやその他の歪み現象がないか確認します。コーデックや入力ソースのクロックが安定しているか確認してください。

<!-- source-page: 84; block: en-0751 -->

マルチメーターを使用して電源が正常かどうかを確認し、チップのマニュアルに記載されている電源仕様を満たしていることを確認します。

<!-- source-page: 84; block: en-0752 -->

DMA バッファのサイクル カウントとバッファ サイズを調整して、改善があるかどうかを確認します。

<!-- source-page: 84; block: en-0753 -->

歪みの原因となっている可能性のあるノードを段階的に検査します。

<!-- source-page: 84; block: en-0754 -->

### 4.5 レコードに音声がありません {#45-record-has-no-sound}

<!-- source-page: 84; block: en-0755 -->

Signal Generator を使用して 1kHz 波形信号を生成し、CODEC に入力します。

<!-- source-page: 84; block: en-0756 -->

arecord または tinycap を使用して記録し、問題がユーザー空間で発生しているかカーネルで発生しているかを特定します。

<!-- source-page: 84; block: en-0757 -->

タイムアウトによる I/O エラーの問題かどうかを判断するために、キャプチャ中に 10 秒以上待機します。

<!-- source-page: 84; block: en-0758 -->

amixer または tinymix を使用して、CODEC の内部 ADC パスがオンになっているかどうか、およびボリュームがミュートされているかどうかを確認します。

<!-- source-page: 84; block: en-0759 -->

Register の設定を確認し、チップマニュアルまたは CODEC マニュアル: IOMUX、DAI、CODEC で設定が正しいか確認してください。

<!-- source-page: 84; block: en-0760 -->

マルチメータとオシロスコープを使用して、電圧、クロック、データを測定します。電圧、クロックが正常で、データラインに波形があることを確認してください。コーデック付近のアナログ入力信号が正常かどうかを測定し、レベル別に問題を特定します。

<!-- source-page: 84; block: en-0761 -->

### 4.6 レコードの歪み {#46-record-distortion}

<!-- source-page: 84; block: en-0762 -->

Signal Generator を使用して 1kHz 波形信号を生成し、CODEC に入力します。

<!-- source-page: 84; block: en-0763 -->

arecord または tinycap で記録し、ループバックでデータを出力し、オシロスコープで測定します。またはPCツールで解析してください。

<!-- source-page: 84; block: en-0764 -->

デジタルまたはアナログのゲインを調整し、ループバック波形を観察し、測定データとテスト データを比較して一致するかどうかを確認します。

<!-- source-page: 84; block: en-0765 -->

歪みの原因となっている可能性のあるノードを段階的に検査します。

<!-- source-page: 85; block: en-0766 -->

### 4.7 再生速度の過剰または不足 {#47-excessive-or-insufficient-playback-rate}

<!-- source-page: 85; block: en-0767 -->

clk summary をチェックして、クロック (MCLK、BCLK、LRCK) が正確かどうかを確認します。

<!-- source-page: 85; block: en-0768 -->

オシロスコープを使用して、クロック信号が正確であることを確認します。

<!-- source-page: 85; block: en-0769 -->

PCツールを使用して出力信号を記録し、データの損失または追加がないか確認します。

<!-- source-page: 85; block: en-0770 -->

ロジック アナライザーを使用してチップ出力データをダンプし、データの損失または追加があるかどうかを確認します。

<!-- source-page: 85; block: en-0771 -->

### 4.8 定期的なドロップアウト {#48-regular-dropouts}

<!-- source-page: 85; block: en-0772 -->

通常のドロップアウトの問題は通常、UAC アプリケーション シナリオ、BT 音声アプリケーション シナリオ、ネットワーク オーディオ ストリーミングなどの異種システムで発生します。

<!-- source-page: 85; block: en-0773 -->

根本的な理由は、クロックが非同期であり、時間の経過とともに蓄積されたエラーが発生することです。この種の問題は、オーディオ クロック補正によって解決できます。

<!-- source-page: 85; block: en-0774 -->

バッファ境界の異常な処理によっても、定期的なドロップアウトやノイズが発生する可能性があります。この問題は、xrun プロファイリングを通じて分析できます。

<!-- source-page: 85; block: en-0775 -->

### 4.9 騒音 {#49-noise}

<!-- source-page: 85; block: en-0776 -->

ノイズの原因は数多くありますが、ノイズを特定するために一般的に使用されるいくつかの方法は次のとおりです。

<!-- source-page: 85; block: en-0777 -->

クロック信号が正確かどうか、ジッターが大きすぎないかを確認してください。たとえば、HDA オーディオの場合、ジッターは 0.5 ns 未満である必要があります。

<!-- source-page: 85; block: en-0778 -->

時計信号にグリッチがあるかどうかを確認します。特にエッジの効果的な値判断範囲内にあるかどうかを確認します。グリッチが発生した場合は、クロックとしてチップによって認識され、タイミングの問題を引き起こします。 RKプラットフォーム上のIOは、Schmittトリガー機能を持っています(RV1126などのサポートのためのチップマニュアルを参照してください)、効果的にグリッチをフィルタアウトし、ランダムなグリッチによって引き起こされるノイズ問題を解決することができます。

<!-- source-page: 85; block: en-0779 -->

CODECの電源とグランドを確認してください。 CODEC は電源ノイズの影響を受けやすく、電源やグランドにノイズが混入すると、CODEC のパフォーマンスが低下し、ノイズ フロアが増加し、ノイズの原因となります。

<!-- source-page: 85; block: en-0780 -->

ハードウェア内で差動回路を使用してコモンモードノイズを抑制します。

<!-- source-page: 85; block: en-0781 -->

ハードウェアの PCB レイアウトを確認し、ノイズの原因を調査します。

<!-- source-page: 85; block: en-0782 -->

### 4.10 XRUN {#410-xrun}

<!-- source-page: 85; block: en-0783 -->

カーネル xrun については、「xrun プロファイリング」セクションを参照し、他のプロファイリング ポイントを次のようにリストします。

<!-- source-page: 85; block: en-0784 -->

アプリケーション側でマルチスレッド プログラミングを使用し、読み取り/書き込みスレッドをオーディオ処理スレッドから分離し、カーネルとのデータ対話が中断されないようにします。

<!-- source-page: 85; block: en-0785 -->

システムのスケジューリングの問題は、systrace または ftrace を通じて分析できます。

<!-- source-page: 85; block: en-0786 -->

IOブロックを記憶すると、データの読み込みがブロックされる可能性があります。 RAMデバイスファイル(/dev/zero など)を再生する

<!-- source-page: 86; block: en-0787 -->

これに該当するかどうかを判断するのに役立ちます。時計が正確かどうかを確認してください。これにより、過剰なデータ消費が発生する可能性があります。過剰または不十分な再生レート、定期的なドロップアウトを参照してください。

<!-- source-page: 86; block: en-0788 -->

### 4.11 I/Oエラー {#411-io-error}

<!-- source-page: 86; block: en-0789 -->

10 秒以上再生または録音しても応答がない場合、カーネル ログには「再生/キャプチャ書き込みエラー (DMA または IRQ トラブル?)」と出力されます。

<!-- source-page: 86; block: en-0790 -->

Register を使用して DAI コントローラの FIFO COUNT レジスタをチェックし、カウントが停止したかどうかを確認します。

<!-- source-page: 86; block: en-0791 -->

procfs: cat /proc/interrupts &#124; grep dma を使用して、DMA 割り込みが更新されたかどうかを確認します。

<!-- source-page: 86; block: en-0792 -->

DMAコントローラのチャネルステータスレジスタ(オフセットアドレス:0x100)が異常停止していないかをRegisterで確認してください。

<!-- source-page: 86; block: en-0793 -->

DAI がスレーブとして動作する場合、DAI のライフサイクル全体にわたって外部デバイス クロックが継続的に供給されるようにしてください。これが保証できない場合は、常にオンにしてください。

{% endraw %}
