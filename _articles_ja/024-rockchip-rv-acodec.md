---
title: 'Rockchip RV シリーズ ACodec: 完全な構成、キャプチャ、および再生ガイド'
description: 'RV ACodec の参照を完了して下さい: 装置の木、ゲイン制御、RV1106/RV1103、B の変形および RV1126B/RV1126BP のためのデジタル ループバックおよび Rockit テスト コマンド。'
translation_key: 024-rockchip-rv-acodec
slug: 024-rockchip-rv-acodec
lang: ja
date: '2026-10-15'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
tags:
- RV1106
- RV1103
- RV1106B
- RV1103B
- RV1126B
- RV1126BP
- Aコーデック
- ロキット
keywords: 'Rockchip RV シリーズ ACodec: 完全な構成、キャプチャおよび再生ガイド、Linux、Rockchip、オーディオ、ALSA、ASoC'
excerpt: 'RV ACodec の参照を完了して下さい: 装置の木、ゲイン制御、RV1106/RV1103、B の変形および RV1126B/RV1126BP のためのデジタル ループバックおよび Rockit テスト コマンド。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip RV シリーズ ACodec: 完全な構成、キャプチャ、および再生ガイド

<style>.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:24px auto}.article-content table{font-size:14px}.article-content th{min-width:90px}</style>

この記事は、ArmSoM 技術ライブラリの Rockchip RV オーディオ リファレンスです。 RV1106/RV1103、RV1106B/RV1103B、および RV1126B/RV1126BP の内部 ACodec について説明します。最初の 2 つのグループは、文書化された 5.10 カーネル ベースラインを使用します。 RV1126B/RV1126BP は 6.1 を使用します。これは、Sige7 / AIM7 (RK3588) または Sige5 / CM5 / AIM5 (RK3576) の内部コーデック構成ガイドではありません。DTS、GPIO、またはミキサー コントロールをこれらのボードにコピーしないでください。ここでは、一致する ArmSoM RV ボードが検証されていません。カスタム RV 設計の場合は、その正確な SoC、SDK、回路図、および列挙型サウンド カードを使用します。ソース仕様およびテスト例は ArmSoM の測定値ではありません。

出典: Rockchip_Developer_Guide_Linux_RV_Series_ACodec_EN.pdf、V1.6.0。技術的な章は保持されます。表紙の宣言、対象読者、改訂履歴は省略されています。修正および未解決の問題については、[編集メモ](/docs/rockchip-rv-acodec/EDITORIAL-NOTES.md) を参照してください。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://docs.armsom.org/armsom-sige7)・[Sige5](https://docs.armsom.org/armsom-sige5)・[CM5](https://docs.armsom.org/armsom-cm5)

<!-- source-page: 4; block: en-0000 -->

## 1. . プロフィール {#1-overview}

<!-- source-page: 4; block: en-0001 -->

### 1.1 機能の紹介 {#11-function-introduction}

<!-- source-page: 4; block: en-0002 -->

ここに記載されているACodecは、RV1106/RV1103/RV1106B/RV1103BのSoCに構築されたオーディオIPモジュールです。 外部アナログマイクを接続し、アナログからデジタル変換を介してCPUに外部信号の録音を送信するために使用できます。 CPUは、ローカルPCMオーディオのデジタル信号をデジタルからアナログ変換して再生することもできます。

<!-- source-page: 4; block: en-0003 -->

RV1106およびRV1103に含まれているACodec IPは、まさに同じです。 ADCsと1 DACを含みます。 RV1106B / RV1103B SoCは2024年に発売され、内部のACodec IPはまったく同じです。 RV1106 / RV1103と比較して、ACodecは1つのADCを削除し、1 ADCであり、DACと1つのADCと1つのDAC / 1つのDAC / ADC / AAC / 1つのチャンネルを後に動作させると説明します。 ACodecは、Atricのチャンネルが、Atecは、Atecは、Aaccの動作する予定です。

<!-- source-page: 4; block: en-0004 -->

2025 年にリリースされた RV1126B/RV1126BP は、2 つの低電力、高性能 ADC をサポートしており、シングル マイクおよびデュアル マイクの音声ピックアップ シナリオに適しています。 ADC0 は AOA (Always On Audio) テクノロジーをサポートしており、超低電力の連続録音とスリープ モードでのウェイクアップを可能にします。詳細な手順については、SDK ドキュメントの AOA モジュールのセクション「Rockchip 開発者ガイド Linux AOV CN.pdf」または「Rockchip 開発者ガイド Linux AOV EN.pdf」を参照してください。

<!-- source-page: 4; block: en-0005 -->

## 2. . ACodecの紹介 {#2-acodec-introduction}

<!-- source-page: 4; block: en-0006 -->

### 2.1 ACodec の機能 {#21-acodec-features}

<!-- source-page: 4; block: en-0007 -->

RV1106/RV1103/RV1106B/RV1103B ACodecの基本的な機能は次です:

<!-- source-page: 4; block: en-0008 -->

93dB(A-weighted) SNR の 24 ビット DAC

<!-- source-page: 4; block: en-0009 -->

600Ωライン出力をサポート

<!-- source-page: 4; block: en-0010 -->

低電力: 2.5mA (再生時)

<!-- source-page: 4; block: en-0011 -->

92dB(A-weighted) SNR の 24 ビット ADC

<!-- source-page: 4; block: en-0012 -->

差動およびシングルエンドのマイクまたはライン入力をサポート

<!-- source-page: 4; block: en-0013 -->

低電力: ステレオ録音の場合は 5mA

<!-- source-page: 4; block: en-0014 -->

自動レベルコントロール (ALC) によるスムーズなオーディオ録音

<!-- source-page: 4; block: en-0015 -->

低電力: スタンバイ時は 0.05mA 未満

<!-- source-page: 4; block: en-0016 -->

プログラム可能な入出力アナログゲイン

<!-- source-page: 4; block: en-0017 -->

デジタル補間およびデシメーションフィルターを統合

<!-- source-page: 4; block: en-0018 -->

サンプリングレート 8kHz/12kHz/16kHz/24kHz/32kHz/44.1KHz/48KHz/96KHz

<!-- source-page: 5; block: en-0019 -->

アナログ用には1.8V電源、デジタル用には0.9V電源

<!-- source-page: 5; block: en-0020 -->

RV1126B/RV1126BP ACodecの基本的な機能は、次の通りです。

<!-- source-page: 5; block: en-0021 -->

APBバススレーブインターフェイスをサポート

<!-- source-page: 5; block: en-0022 -->

3dB/ステップで0~48dBのアナログゲインをサポート

<!-- source-page: 5; block: en-0023 -->

96dB SNR をサポート

<!-- source-page: 5; block: en-0024 -->

1チャンネル差動モード/シングルモード/擬似差動モードADCをサポート

<!-- source-page: 5; block: en-0025 -->

I2S/PCM マスターおよびスレーブ モードをサポート

<!-- source-page: 5; block: en-0026 -->

I2S ノーマル、左寄せおよび右寄せモードのシリアル オーディオ データ転送をサポート

<!-- source-page: 5; block: en-0027 -->

PCMearly、late1、late2、late3モードのシリアルオーディオデータ転送をサポート

<!-- source-page: 5; block: en-0028 -->

MSB または LSB ファーストのシリアルオーディオデータ転送をサポート

<!-- source-page: 5; block: en-0029 -->

16〜32ビットのサンプル解像度をサポート

<!-- source-page: 5; block: en-0030 -->

サポートサンプルレート: 8kHz、16kHz、32kHz、64kHz、128kHz、11.025kHz、22.05kHz、44.1kHz、88.2kHz、176.4kHz、 12kHz、24kHz、48kHz、96kHz、192kHz

<!-- source-page: 5; block: en-0031 -->

フィルターの通過帯域は 0.45625 * FS です

<!-- source-page: 5; block: en-0032 -->

+/-0.1dB以内の通過帯域リップルをサポート

<!-- source-page: 5; block: en-0033 -->

フィルターの阻止帯域は 0.5 * FS です

<!-- source-page: 5; block: en-0034 -->

少なくとも60dBの阻止帯域減衰をサポート

<!-- source-page: 5; block: en-0035 -->

デジタルオーディオADCボリュームコントロールをサポート

<!-- source-page: 5; block: en-0036 -->

プログラム可能な負のボリューム ゲインと正のボリューム ゲインをサポート

<!-- source-page: 6; block: en-0037 -->

### 2.2 ACodec のブロック図 {#22-acodec-block-diagram}

<!-- source-page: 6; block: en-0038 -->

![ソース技術イラスト: 2.2 ACodecブロック図(p) 6) 6) 6) 6)](/docs/rockchip-rv-acodec/assets/en-p006-fig01.webp)

<!-- source-page: 6; block: en-0039 -->

RV1106/RV1103 ACodecのブロック図

<!-- source-page: 6; block: en-0040 -->

ブロック図から、RV1106 と RV1103 の両方が 2 つの ADC 入力 (記録用) と 1 つの DAC 出力 (再生用) をサポートしていることがわかります。差動モードでは、RV1106 は最大 2 つのマイクをサポートできるのに対し、RV1103 は差動モードで 1 つのマイクの接続のみをサポートすることに注意することが重要です。シングルエンド モードでは、RV1106 と RV1103 の両方がそれぞれ最大 2 つのマイクをサポートできます。

<!-- source-page: 7; block: en-0041 -->

![ソース技術イラスト: 2.2 ACodecブロック図(p) 7) の](/docs/rockchip-rv-acodec/assets/en-p007-fig01.webp)

<!-- source-page: 7; block: en-0042 -->

RV1106B/RV1103B ACodecのブロック図

<!-- source-page: 7; block: en-0043 -->

RV1106B/RV1103B ACodecは、機能の面で1つのADCを削除し、1つのADC入力(キャプチャ)と1つのDAC出力(再生バック)をサポートしています。 しかしながら、ADC入力は、差分入力またはシングルエンド入力の2つのアクセスモードを維持します。

<!-- source-page: 7; block: en-0044 -->

RV1126B/RV1126BPは、デフォルトで2つの低電力、高性能ADCsをサポートし、デフォルトでは両方のサポートの差分入力をサポートしています。 ブロック図は次のとおりです。

<!-- source-page: 8; block: en-0045 -->

![ソース技術イラスト: 2.2 ACodecブロック図(p) 8) の](/docs/rockchip-rv-acodec/assets/en-p008-fig01.webp)

<!-- source-page: 8; block: en-0046 -->

RV1126B/RV1126BP ACodecのブロック図

<!-- source-page: 8; block: en-0047 -->

したがって、SoC ID によると、次の ACodec MIC アクセスの主な違いは次のとおりです。

<!-- source-page: 8; block: en-0048 -->

| SoC ID | シングルエンド モードの MIC の最大数 | 差動モードでの MIC の最大数 |
| --- | --- | --- |
| RV1106 | 2 | 2 |
| RV1103 | 2 | 1 |
| RV1106B/RV1103B | 1 | 1 |
| RV1126B/RV1126BP | 2 | 2 |

<!-- source-page: 8; block: en-0049 -->

一般的な MIC 接続方法については、RK EVB の図面およびハードウェア デザイン リファレンス ガイドを参照してください。

<!-- source-page: 8; block: en-0050 -->

## 3. . ACodecソフトウェア構成 {#3-acodec-software-configuration}

<!-- source-page: 8; block: en-0051 -->

### 3.1 RV1106/RV1103 ACodecカーネルの構成 {#31-rv1106rv1103-acodec-kernel-configuration}

<!-- source-page: 8; block: en-0052 -->

Rockchip kernel-5.10 SDK コードを例として、次の dtsi ファイルを参照できます。

<!-- source-page: 8; block: en-0053 -->

```text
arch/arm/boot/dts/rv1106-evb-v10.dtsi
```

<!-- source-page: 9; block: en-0054 -->

まず、サウンドカードの基本的な情報と、コントローラー側にあるダイ(Digital Audio Interface)i2s0_8chと周辺側のダイアコーデックを記述するacodec_soundノードを定義します。

<!-- source-page: 9; block: en-0055 -->

```text
    acodec_sound: acodec-sound {
        compatible = "simple-audio-card";
        simple-audio-card,name = "rv1106-acodec";
        simple-audio-card,format = "i2s";
        simple-audio-card,mclk-fs = <256>;
        simple-audio-card,cpu {
            sound-dai = <&i2s0_8ch>;
        };
        simple-audio-card,codec {
            sound-dai = <&acodec>;
        };
    };
```

<!-- source-page: 9; block: en-0056 -->

I2S0 を有効にする:

<!-- source-page: 9; block: en-0057 -->

```text
&i2s0_8ch {
    #sound-dai-cells = <0>;
    status = "okay";
};
```

<!-- source-page: 9; block: en-0058 -->

ACodec を有効にし、外部パワー アンプを制御する GPIO ピンを定義します。

<!-- source-page: 9; block: en-0059 -->

```text
&acodec {
    #sound-dai-cells = <0>;
    pa-ctl-gpios = <&gpio1 RK_PA1 GPIO_ACTIVE_HIGH>;
    status = "okay";
};
```

<!-- source-page: 9; block: en-0060 -->

上記の例では、RV1106/RV1103 内の I2S0 は ACodec にバインドできます。

<!-- source-page: 9; block: en-0061 -->

今回RV1106/RV1103に1つのI2Sコントローラーしか存在していないことに注意すべきです。内部のACodecが有効になっている場合、I2S0は現時点で占有され、SoC内部リード線を介してACodecに接続されます。したがって、このシナリオでは、I2S0によって外部IOに接続されたピンは利用できなくなります。

<!-- source-page: 9; block: en-0062 -->

### 3.2 RV1106B/RV1103B ACodecカーネルの構成 {#32-rv1106brv1103b-acodec-kernel-configuration}

<!-- source-page: 9; block: en-0063 -->

RV1106B/RV1103B ACodecの構成は、

<!-- source-page: 9; block: en-0064 -->

```text
arch/arm/boot/dts/rv1103b-evb.dtsi
    acodec_sound: acodec-sound {
        compatible = "simple-audio-card";
        simple-audio-card,name = "rv1103b-acodec";
        simple-audio-card,format = "i2s";
        simple-audio-card,mclk-fs = <256>;
        simple-audio-card,cpu {
            sound-dai = <&sai>;
        };
        simple-audio-card,codec {
            sound-dai = <&acodec>;
        };
    };
```

<!-- source-page: 10; block: en-0066 -->

RV1106B/RV1103Bのデジタル音声インターフェイスコントローラーがI2SからSAIにアップグレードされていることがわかります。

<!-- source-page: 10; block: en-0067 -->

```text
&sai {
    status = "okay";
};
```

<!-- source-page: 10; block: en-0068 -->

acodec ノードも有効にする必要があります。

<!-- source-page: 10; block: en-0069 -->

```text
&acodec {
    pa-ctl-gpios = <&gpio0 RK_PA3 GPIO_ACTIVE_HIGH>;
    status = "okay";
};
```

<!-- source-page: 10; block: en-0070 -->

### 3.3 RV1106/RV1103 ACodecのユーザー レベル構成 {#33-rv1106rv1103-acodec-user-level-configuration}

<!-- source-page: 10; block: en-0071 -->

通常、コーデックがユーザーレイヤーに露出する制御ノード情報を取得および設定するために、共通および権限の小さな混合ツールを使用できます。 しかし、SDKで小さな混合ツールが作製されたため、RockitはSinymixと同等のrk_mpi_amix_testツールを統合し、すべてのコンテンツ情報のリストに使用できる。

<!-- source-page: 10; block: en-0072 -->

```text
# rk_mpi_amix_test --list_contents
cmd parse result:
sound control id      : 0
control name          : (null)
control value         : (null)
list controls         : 0
list contents         : 1
Number of controls: 26
ctl     type    num     name                                    value
0       ENUM    1       I2STDM Digital Loopback Mode            , DisabledMode1Mode2Mode2 Swap
1       INT     1       ADC MIC Left Gain                       2 (range 0->3)
2       INT     1       ADC MIC Right Gain                      2 (range 0->3)
3       INT     1       ADC ALC Left Volume                     6 (range 0->31)
4       INT     1       ADC ALC Right Volume                    6 (range 0->31)
5       INT     1       ADC Digital Left Volume                 195 (range 0->255)
6       INT     1       ADC Digital Right Volume                195 (range 0->255)
7       ENUM    1       ADC HPF Cut-off                         , OffOn
8       INT     1       ALC AGC Left Volume                     12 (range 0->31)
9       INT     1       ALC AGC Right Volume                    12 (range 0->31)
10      INT     1       ALC AGC Left Max Volume                 7 (range 0->7)
11      INT     1       ALC AGC Right Max Volume                7 (range 0->7)
12      INT     1       ALC AGC Left Min Volume                 0 (range 0->7)
13      INT     1       ALC AGC Right Min Volume                0 (range 0->7)
14      ENUM    1       ALC AGC Left Switch                     , OffOn
15      ENUM    1       ALC AGC Right Switch                    , OffOn
16      ENUM    1       AGC Left Approximate Sample Rate        , 96KHz48KHz44.1KHz32KHz24KHz16KHz12KHz8KHz
17      ENUM    1       AGC Right Approximate Sample Rate       , 96KHz48KHz44.1KHz32KHz24KHz16KHz12KHz8KHz
18      ENUM    1       ADC Mode                                , DiffadcLSingadcLDiffadcRSingadcRSingadcLRDiffadcLR
19      ENUM    1       ADC MICBIAS Voltage VREFx0_8VREFx0_825VREFx0_85VREFx0_875, VREFx0_9VREFx0_925VREFx0_95VREFx0_975
20      ENUM    1       ADC Main MICBIAS                        Off, On
21      ENUM    1       ADC MIC Left Switch                     , WorkMute
22      ENUM    1       ADC MIC Right Switch                    , WorkMute
23      INT     1       DAC LINEOUT Volume                      26 (range 0->30)
24      INT     1       DAC HPMIX Volume                        1 (range 0->2)
25      ENUM    1       DAC Control Manually                    , NoneOffOn
```

<!-- source-page: 11; block: en-0074 -->

ノードはたくさんありますが、ここでは一般的に使用されるノード情報をいくつか紹介します。

<!-- source-page: 11; block: en-0075 -->

```text
0       ENUM    1       I2STDM Digital Loopback Mode            , DisabledMode1Mode2Mode2 Swap
```

<!-- source-page: 11; block: en-0076 -->

このノードは実際には I2S0 によってユーザーに公開される制御ノードですが、ACodec と密接に関連しています。 I2STDM コントローラがリカバリ モードで動作しているかどうかを示します。ノード情報では次のようになります。

<!-- source-page: 11; block: en-0077 -->

無効: デフォルト状態、リカバリモードは無効です

<!-- source-page: 11; block: en-0078 -->

Mode1: 4chの使用シーンに適しています。チャンネル 1 ～ 2 は MIC ピックアップのデータ、チャンネル 3 ～ 4 はリカバリ データです。

<!-- source-page: 11; block: en-0079 -->

Mode2: 2chの使用シーンに適しています。左チャンネルはマイクピックアップのデータ、右チャンネルは右チャンネルの再生データです。

<!-- source-page: 11; block: en-0080 -->

Mode2 Swap: 2ch の使用シナリオに適しています。 左チャンネルは、再生した左チャンネルの回復データであり、右側のチャンネルはMICピックアップデータです。 Mode2 Swap と Mode2 のチャネルの順序は反対です

<!-- source-page: 11; block: en-0081 -->

したがって、Mode2 および Mode2 Swap が 2ch データを再生している場合は、ACodec DAC にデータを送信する前にソフトウェア MIX を実行して、リカバリ基準信号を実際のエコー パスの信号に近づけることが最善です。

<!-- source-page: 11; block: en-0082 -->

備考: tinymixスタイルで表示される選択項目の左側にカンマ「,」が追加されます。たとえば、表示される「, Disabled」は、現在「Disabled」状態が選択されていることを意味します。

<!-- source-page: 12; block: en-0083 -->

```text
1       INT     1       ADC MIC Left Gain                       2 (range 0->3)
2       INT     1       ADC MIC Right Gain                      2 (range 0->3)
```

<!-- source-page: 12; block: en-0084 -->

ACodec ADC Boost Gain は、コーデックのアナログ ボリュームです。実際の有効な値の範囲は 1 ～ 3 です。

<!-- source-page: 12; block: en-0085 -->

vol 0: 無効のため推奨されません

<!-- source-page: 12; block: en-0086 -->

ボリューム 1: 0dB

<!-- source-page: 12; block: en-0087 -->

ボリューム 2: 20dB

<!-- source-page: 12; block: en-0088 -->

ボリューム 3: 12dB

<!-- source-page: 12; block: en-0089 -->

```text
3       INT     1       ADC ALC Left Volume                     6 (range 0->31)
4       INT     1       ADC ALC Right Volume                    6 (range 0->31)
```

<!-- source-page: 12; block: en-0090 -->

ACodec ADC ALC PGA ゲインは、コーデックのアナログ ボリュームです。値の範囲は 0 ～ 31 です。

<!-- source-page: 12; block: en-0091 -->

最小: -9dB (ボリューム: 0)

<!-- source-page: 12; block: en-0092 -->

最大：+37.5dB（ボリューム：31）

<!-- source-page: 12; block: en-0093 -->

ステップ: +1.5dB

<!-- source-page: 12; block: en-0094 -->

位置：0dB（ボリューム：6）

<!-- source-page: 12; block: en-0095 -->

```text
5       INT     1       ADC Digital Left Volume                 195 (range 0->255)
6       INT     1       ADC Digital Right Volume                195 (range 0->255)
```

<!-- source-page: 12; block: en-0096 -->

ACodec ADC Digital Gain は、コーデックのデジタル ボリュームです。値の範囲は 0 ～ 255 です。

<!-- source-page: 12; block: en-0097 -->

最小: -97.5dB (ボリューム: 0)

<!-- source-page: 12; block: en-0098 -->

最大: +30dB (ボリューム: 255)

<!-- source-page: 12; block: en-0099 -->

ステップ: +0.5dB

<!-- source-page: 12; block: en-0100 -->

位置：0dB（ボリューム：195）

<!-- source-page: 12; block: en-0101 -->

```text
18      ENUM    1       ADC Mode                                , DiffadcLSingadcLDiffadcRSingadcRSingadcLRDiffadcLR
```

<!-- source-page: 12; block: en-0102 -->

「Diff」は「Differential」の略語です。 「シング」とは「シングルエンド」の略称です。 ACodec ADC が差動モードまたはシングルエンド モードで動作するように設定するために使用されます。デフォルトは「Diff」差分モードです。また、消費電力を最大限に最小限に抑えるために、ADC は L 左チャネルのみを有効にします。したがって、「DiffadcL」がデフォルトの設定になります。

<!-- source-page: 12; block: en-0103 -->

異なるチップの向きにより、RV1103は2チャンネルのピックアップを差動モードでサポートしていないため、DiffadcLRオプションをサポートしていません。

<!-- source-page: 12; block: en-0104 -->

```text
23      INT     1       DAC LINEOUT Volume                      26 (range 0->30)
```

<!-- source-page: 12; block: en-0105 -->

ACodec DAC ラインアウト ゲイン、ボリューム値の範囲は 0 ～ 30:

<!-- source-page: 12; block: en-0106 -->

最小: -39dB (ボリューム: 0)

<!-- source-page: 12; block: en-0107 -->

最大: +6dB (ボリューム: 30)

<!-- source-page: 13; block: en-0108 -->

ステップ: +1.5dB

<!-- source-page: 13; block: en-0109 -->

位置：0dB（ボリューム：26）

<!-- source-page: 13; block: en-0110 -->

```text
24      INT     1       DAC HPMIX Volume                        1 (range 0->2)
```

<!-- source-page: 13; block: en-0111 -->

Lineout のプリアンプゲインである ACodec DAC HPMIX Gain は、通常は設定されていません。ボリューム値の値の範囲は、実際には 1 と 2 です。

<!-- source-page: 13; block: en-0112 -->

vol 0: 無効のため推奨されません

<!-- source-page: 13; block: en-0113 -->

ボリューム 1: 0dB

<!-- source-page: 13; block: en-0114 -->

ボリューム 2: 6dB

<!-- source-page: 13; block: en-0115 -->

```text
25      ENUM    1       DAC Control Manually                    , NoneOffOn
```

<!-- source-page: 13; block: en-0116 -->

開発者は通常、AO ストリームが常にオンになっている (サウンド カードが常に有効になっている) メディア フレームワークを使用します。再生を停止するときは、周辺の PA の電源をすばやくオフにしてオンにするだけで済みます。したがって、「DAC Control Manually」ノードがここに追加されます。

<!-- source-page: 13; block: en-0117 -->

なし: デフォルトのステータス。メディア フレームワークは実際には閉じられており、サウンド カードのオンとオフを制御するために AO ストリームが有効になっている必要があります。

<!-- source-page: 13; block: en-0118 -->

オフ: AO ストリームが常にオンの場合、周辺機器 PA を手動でオフにするだけで、スピーカーの再生を無音にすることができます。

<!-- source-page: 13; block: en-0119 -->

オン: AO ストリームが常にオンで、以前の状態がオフの場合、周辺機器 PA を手動で再度オンにして、スピーカーの再生を再開できます。

<!-- source-page: 13; block: en-0120 -->

上記は、開発プロセス中に開発者によって一般的に使用されるコーデック制御ノードです。他のオプションについては、コントロール名とオプションを参照し、特定のプロジェクトに従って構成および調整できます。

<!-- source-page: 13; block: en-0121 -->

### 3.4 RV1106B/RV1103B ACodec ユーザーレベル構成 {#34-rv1106brv1103b-acodec-user-level-configuration}

<!-- source-page: 13; block: en-0122 -->

rk_mpi_amix_test は、RV1106B/RV1103B ACodec に関連する制御ノードをリストするためにも使用できます。

<!-- source-page: 13; block: en-0123 -->

```text
# rk_mpi_amix_test --list_contents
cmd parse result:
sound control id      : 0
control name          : (null)
control value         : (null)
list controls         : 0
list contents         : 1
Number of controls: 54
ctl     type    num     name                                    value
0       ENUM    1       SAI Transmit Start Mode Sel             , StandaloneChained
1       ENUM    1       SAI Receive Start Mode Sel              , StandaloneChained
2       ENUM    1       SAI Transmit SDOx Select                , AutoSDOx1SDOx2SDOx3SDOx4
3       ENUM    1       SAI Receive SDIx Select                 , AutoSDIx1SDIx2SDIx3SDIx4
4       INT     1       SAI Receive Mono Slot Select            0 (range 0->128)
5       ENUM    1       SAI Receive Mono Switch                 , DisableEnable
6       ENUM    1       SAI Transmit Mono Switch                , DisableEnable
7       ENUM    1       SAI SDI3 Loopback I2S LR Channel Sel    , L:MIC R:LPL:LP R:MIC
8       ENUM    1       SAI SDI2 Loopback I2S LR Channel Sel    , L:MIC R:LPL:LP R:MIC
9       ENUM    1       SAI SDI1 Loopback I2S LR Channel Sel    , L:MIC R:LPL:LP R:MIC
10      ENUM    1       SAI SDI0 Loopback I2S LR Channel Sel    , L:MIC R:LPL:LP R:MIC
11      ENUM    1       SAI SDI3 Loopback I2S LR Switch         , DisableEnable
12      ENUM    1       SAI SDI2 Loopback I2S LR Switch         , DisableEnable
13      ENUM    1       SAI SDI1 Loopback I2S LR Switch         , DisableEnable
14      ENUM    1       SAI SDI0 Loopback I2S LR Switch         , DisableEnable
15      ENUM    1       SAI SDI3 Loopback Src Select            , From SDO0From SDO1From SDO2From SDO3
16      ENUM    1       SAI SDI2 Loopback Src Select            , From SDO0From SDO1From SDO2From SDO3
17      ENUM    1       SAI SDI1 Loopback Src Select            , From SDO0From SDO1From SDO2From SDO3
18      ENUM    1       SAI SDI0 Loopback Src Select            , From SDO0From SDO1From SDO2From SDO3
19      ENUM    1       SAI SDI3 Loopback Switch                , DisableEnable
20      ENUM    1       SAI SDI2 Loopback Switch                , DisableEnable
21      ENUM    1       SAI SDI1 Loopback Switch                , DisableEnable
22      ENUM    1       SAI SDI0 Loopback Switch                , DisableEnable
23      ENUM    1       SAI Sync Out Switch                     , From CRUFrom IO
24      ENUM    1       SAI Sync In Switch                      , From IOFrom Sync Port
25      ENUM    1       SAI Receive PATH3 Source Select         From SDI0From SDI1From SDI2, From SDI3
26      ENUM    1       SAI Receive PATH2 Source Select         From SDI0From SDI1, From SDI2From SDI3
27      ENUM    1       SAI Receive PATH1 Source Select         From SDI0, From SDI1From SDI2From SDI3
28      ENUM    1       SAI Receive PATH0 Source Select         , From SDI0From SDI1From SDI2From SDI3
29      ENUM    1       SAI Transmit SDO3 Source Select         From PATH0From PATH1From PATH2, From PATH3
30      ENUM    1       SAI Transmit SDO2 Source Select         From PATH0From PATH1, From PATH2From PATH3
31      ENUM    1       SAI Transmit SDO1 Source Select         From PATH0, From PATH1From PATH2From PATH3
32      ENUM    1       SAI Transmit SDO0 Source Select         , From PATH0From PATH1From PATH2From PATH3
33      BOOL    1       SAI Clk Auto Switch                     Off
34      INT     1       SAI PCM Read Wait Time MS               0 (range 0->10000)
35      INT     1       SAI PCM Write Wait Time MS              0 (range 0->10000)
36      INT     1       ADC MIC Left Gain                       2 (range 0->3)
37      INT     1       ADC ALC Left Volume                     6 (range 0->31)
38      INT     1       ADC Digital Left Volume                 195 (range 0->255)
39      ENUM    1       ADC HPF Cut-off                         , OffOn
40      INT     1       ALC AGC Left Volume                     12 (range 0->31)
41      INT     1       ALC AGC Left Max Volume                 7 (range 0->7)
42      INT     1       ALC AGC Left Min Volume                 0 (range 0->7)
43      ENUM    1       ALC AGC Left Switch                     , OffOn
44      ENUM    1       AGC Left Approximate Sample Rate        , 96KHz48KHz44.1KHz32KHz24KHz16KHz12KHz8KHz
45      ENUM    1       ADC Mode                                , DiffadcLSingadcLDiffadcRSingadcRSingadcLRDiffadcLR
46      ENUM    1       ADC MICBIAS Voltage VREFx0_8VREFx0_825VREFx0_85VREFx0_875, VREFx0_9VREFx0_925VREFx0_95VREFx0_975
47      ENUM    1       ADC Main MICBIAS                        Off, On
48      ENUM    1       ADC MIC Left Switch                     , WorkMute
49      INT     1       DAC LINEOUT Volume                      26 (range 0->30)
50      INT     1       DAC HPMIX Volume                        1 (range 0->2)
51      ENUM    1       DAC Control Manually                    , NoneOffOn
52      ENUM    1       DAC VCM Manually                        , NoneOffOn
53      ENUM    1       Audio Mux Select                        , Path0Path1Path2Path3Path4Path5
```

<!-- source-page: 15; block: en-0126 -->

RV1106B/RV1103B ACodecは1つのADC入力しかないので、ADC "Right"の部分はRV1106/RV1103に比べ削除され、「Left」のみを残し、機能構成はRV1106/RV1103のそれと同じです。 新しい「Audio MuxZ」機能は、外部のコードに接続するための機能が追加されています。

<!-- source-page: 15; block: en-0127 -->

```text
53      ENUM    1       Audio Mux Select                        , Path0Path1Path2Path3Path4Path5
```

<!-- source-page: 15; block: en-0128 -->

チャネル切り替えには 6 つのパス制御状態があります。

<!-- source-page: 15; block: en-0129 -->

Path0: Play: ACodec Lineout からのみ出力します。録音: ACodec マイクからのみ入力 (デフォルト)

<!-- source-page: 15; block: en-0130 -->

パス 1: 再生: ACodec ラインアウトからのみ出力します。記録: SAI SDI IO からのみ入力

<!-- source-page: 15; block: en-0131 -->

パス 2: 再生: ACodec Lineout と SAI SDO IO から同時に出力します。録音：ACodecマイクからのみ入力

<!-- source-page: 15; block: en-0132 -->

パス 3: 再生: ACodec Lineout と SAI SDO IO から同時に出力します。記録: SAI SDI IO からのみ入力

<!-- source-page: 15; block: en-0133 -->

パス 4: 再生: SAI SDO IO からのみ出力します。録音：ACodecマイクからのみ入力

<!-- source-page: 15; block: en-0134 -->

パス 5: 再生: SAI SDO IO からのみ出力します。記録：SAI SDI IOからのみ入力（テスト専用、通常は使用しません）

<!-- source-page: 15; block: en-0135 -->

また、コントローラSAIのアップグレードに伴い、元のRV1106/RV1103 I2S部分は現在のSAIとかなり異なりますが、主にRV1106B/RV1103Bデジタルループバックに関連する構成に焦点を当てています。 RV1103B/RV1106B ACodecは1つのADC入力しか持っていないので、SAI入力に関連するデータレーンはSDI0パートのみです。

<!-- source-page: 15; block: en-0136 -->

```text
10      ENUM    1       SAI SDI0 Loopback I2S LR Channel Sel    , L:MIC R:LPL:LP R:MIC
```

<!-- source-page: 15; block: en-0137 -->

L:MIC R:LP:SAI SDI0レーン左右のチャンネル選択ループバックモード:左チャンネルはMIC、右チャンネルはループバックです

<!-- source-page: 15; block: en-0138 -->

L:LP R:MIC:SAI SDI0レーン左と右チャンネルのループバックモードの選択:右チャンネルはMIC、左チャンネルはループバックです

<!-- source-page: 15; block: en-0139 -->

```text
14      ENUM    1       SAI SDI0 Loopback I2S LR Switch         , DisableEnable
```

<!-- source-page: 16; block: en-0140 -->

SAI SDI0レーンは、取得モードの左と右チャンネル選択モードスイッチはデフォルトで無効化され、データパススルーモードで残っています。デジタル取得が必要な場合は有効にします。

<!-- source-page: 16; block: en-0141 -->

```text
18      ENUM    1       SAI SDI0 Loopback Src Select            , From SDO0From SDO1From SDO2From SDO3
```

<!-- source-page: 16; block: en-0142 -->

SAI SDI0がデジタル取得を開始した後、参照出力データレーンの選択を指示します。 RV1106B/RV1103B ACodecは、モノの録画とモノの再生のみをサポートしているため、SDO0は参考としてサポートされます。 デフォルトの状態を保持してください。

<!-- source-page: 16; block: en-0143 -->

```text
22      ENUM    1       SAI SDI0 Loopback Switch                , DisableEnable
```

<!-- source-page: 16; block: en-0144 -->

SAI SDI0レーンのデジタルリトリビューションスイッチ。デフォルトではオフで、リトライベリングが必要な時にオンにすることができます。

<!-- source-page: 16; block: en-0145 -->

要約すると、単一 MIC 単一取得を完全に設定する場合は、次のコマンドに従って設定できます。

<!-- source-page: 16; block: en-0146 -->

```text
rk_mpi_amix_test --control "SAI SDI0 Loopback I2S LR Channel Sel" --value "L:MIC R:LP"
rk_mpi_amix_test --control "SAI SDI0 Loopback Src Select" --value "From SDO0"
rk_mpi_amix_test --control "SAI SDI0 Loopback I2S LR Switch" --value "Enable"
rk_mpi_amix_test --control "SAI SDI0 Loopback Switch" --value "Enable"
```

<!-- source-page: 16; block: en-0147 -->

「SAI SDI0 Loopback I2S LR Channel Sel」と「SAI SDI0 Loopback Src Select」が、電源オン後に必要な状態を維持しているため、デジタル取得を有効にする設定コマンドは、通常以下のように省略できます。

<!-- source-page: 16; block: en-0148 -->

```text
rk_mpi_amix_test --control "SAI SDI0 Loopback I2S LR Switch" --value "Enable"
rk_mpi_amix_test --control "SAI SDI0 Loopback Switch" --value "Enable"
```

<!-- source-page: 16; block: en-0149 -->

RV1106B/RV1103B 2チャンネルキャプチャ例、左チャンネルはMICで、右チャンネルはループバックです。

<!-- source-page: 16; block: en-0150 -->

![ソース技術イラスト:3.4 RV1106B/RV1103B ACodecユーザーレベル構成(p) 16) の](/docs/rockchip-rv-acodec/assets/en-p016-fig01.webp)

<!-- source-page: 16; block: en-0151 -->

### 3.5 RV1126B/RV1126BP ACodec ユーザーレベル構成 {#35-rv1126brv1126bp-acodec-user-level-configuration}

<!-- source-page: 16; block: en-0152 -->

現在、最新のSDKカーネルコードでは、デフォルトでADC0とADC1が使用可能です。

<!-- source-page: 17; block: en-0153 -->

```text
commit b69407b9ad1232f35ae108fd8755d962fcdeda84
Author: Xing Zheng <zhengxing@rock-chips.com>
Date:   Tue Jul 1 18:44:24 2025 +0800
    arm64: dts: rockchip: rv1126b-evb: enable both acodec_pmu and acodec for 4ch capture by
default
```

<!-- source-page: 17; block: en-0154 -->

エンジニアリング コードを通じて次のパッチを参照して、それが有効になっているかどうかを確認できます。

<!-- source-page: 17; block: en-0155 -->

```text
diff --git a/arch/arm64/boot/dts/rockchip/rv1126b-evb2-v10.dtsi b/arch/arm64/boot/dts/rockchip/rv1126b-evb2-v10.dtsi
index 1ca72d41c5ab..cf6b5788ea5e 100644
--- a/arch/arm64/boot/dts/rockchip/rv1126b-evb2-v10.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rv1126b-evb2-v10.dtsi
@@ -445,7 +445,6 @@ &rtc {
 };
 &sai2 {
-       rockchip,sai-rx-route = <1 0 2 3>;
        status = "okay";
        /delete-property/ pinctrl-names;
        /delete-property/ pinctrl-0;
diff --git a/arch/arm64/boot/dts/rockchip/rv1126b-evb.dtsi b/arch/arm64/boot/dts/rockchip/rv1126b-evb.dtsi
index eb3879ca4c5f..8ca9b5b9a32c 100644
--- a/arch/arm64/boot/dts/rockchip/rv1126b-evb.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rv1126b-evb.dtsi
@@ -20,7 +20,7 @@ acodec_sound: acodec-sound {
                rockchip,format = "i2s";
                rockchip,mclk-fs-mapping = <256 1024>;
                rockchip,cpu = <&sai2>;
-               rockchip,codec = <&audio_codec>, <&acdcdig_dsm>;
+               rockchip,codec = <&audio_codec_pmu>, <&audio_codec>, <&acdcdig_dsm>;
        };
        adc-keys {
diff --git a/arch/arm64/boot/dts/rockchip/rv1126b-evb1-v10.dtsi b/arch/arm64/boot/dts/rockchip/rv1126b-evb1-v10.dtsi
index 31faaa3ad88b..da82560304cd 100644
--- a/arch/arm64/boot/dts/rockchip/rv1126b-evb1-v10.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rv1126b-evb1-v10.dtsi
@@ -132,6 +132,10 @@ &acodec_sound {
        status = "okay";
 };
+&audio_codec_pmu {
+       status = "okay";
+};
+
 &audio_codec {
        status = "okay";
 };
```

<!-- source-page: 18; block: en-0157 -->

したがって、デフォルトのサウンド カードの内容は通常次のようになります。

<!-- source-page: 18; block: en-0158 -->

```text
# rk_mpi_amix_test --list_contents 1
cmd parse result:
sound control id      : 0
control name          : (null)
control value         : (null)
list controls         : 0
list contents         : 1
ctl     type    num     name                            value
0       BOOL    1       Headphone Switch                1
1       BOOL    1       ACodec ADC Switch               0
2       INTE    1       ACodec Digital Gain Volume      0(0->127)
3       ENUM    1       ACodec HPF Cutoff               ,"3.79Hz" "60Hz" "243Hz" "493Hz"
4       BOOL    1       ACodec HPF Switch               0
5       INTE    1       ACodec PGA Gain Volume          16(0->31)
6       BOOL    1       ACodec_LP ADC Switch            0
7       INTE    1       ACodec_LP Digital Gain Volume   0(0->127)
8       ENUM    1       ACodec_LP HPF Cutoff            ,"3.79Hz" "60Hz" "243Hz" "493Hz"
9       BOOL    1       ACodec_LP HPF Switch            0
10      INTE    1       ACodec_LP PGA Gain Volume       16(0->31)
11      INTE    2       DAC Digital Volume              255(0->510) 255(0->510)
12      ENUM    1       DAC HPF Cutoff                  ,"80Hz" "100Hz" "120Hz" "140Hz"
13      BOOL    1       DAC HPF Switch                  0
14      BOOL    1       Headset Mic Switch              1
15      BOOL    1       Main Mic Switch                 1
16      ENUM    1       Power Amplifier                 ,"Off" "On"
17      BOOL    1       SAI2 Clk Auto Switch            0
18      INTE    1       SAI2 Receive Mono Slot Select   0(0->128)
19      ENUM    1       SAI2 Receive Mono Switch        ,"Disable" "Enable"
20      ENUM    1       SAI2 Receive PATH0 Source Sele  ,"From SDI0" "From SDI1" "From SDI2" "From SDI3"
21      ENUM    1       SAI2 Receive PATH1 Source Sele  "From SDI0" ,"From SDI1" "From SDI2" "From SDI3"
22      ENUM    1       SAI2 Receive PATH2 Source Sele  "From SDI0" "From SDI1" ,"From SDI2" "From SDI3"
23      ENUM    1       SAI2 Receive PATH3 Source Sele  "From SDI0" "From SDI1" "From SDI2" ,"From SDI3"
24      ENUM    1       SAI2 Receive SDIx Select        ,"Auto" "SDIx1" "SDIx2" "SDIx3" "SDIx4"
25      ENUM    1       SAI2 Receive Start Mode Sel     ,"Standalone" "Chained"
26      ENUM    1       SAI2 SDI0 Loopback I2S LR Chan  ,"L:MIC R:LP" "L:LP R:MIC"
27      ENUM    1       SAI2 SDI0 Loopback I2S LR Swit  ,"Disable" "Enable"
28      ENUM    1       SAI2 SDI0 Loopback Src Select   ,"From SDO0" "From SDO1" "From SDO2" "From SDO3"
29      ENUM    1       SAI2 SDI0 Loopback Switch       ,"Disable" "Enable"
30      ENUM    1       SAI2 SDI1 Loopback I2S LR Chan  ,"L:MIC R:LP" "L:LP R:MIC"
31      ENUM    1       SAI2 SDI1 Loopback I2S LR Swit  ,"Disable" "Enable"
32      ENUM    1       SAI2 SDI1 Loopback Src Select   ,"From SDO0" "From SDO1" "From SDO2" "From SDO3"
33      ENUM    1       SAI2 SDI1 Loopback Switch       ,"Disable" "Enable"
34      ENUM    1       SAI2 SDI2 Loopback I2S LR Chan  ,"L:MIC R:LP" "L:LP R:MIC"
35      ENUM    1       SAI2 SDI2 Loopback I2S LR Swit  ,"Disable" "Enable"
36      ENUM    1       SAI2 SDI2 Loopback Src Select   ,"From SDO0" "From SDO1" "From SDO2" "From SDO3"
37      ENUM    1       SAI2 SDI2 Loopback Switch       ,"Disable" "Enable"
38      ENUM    1       SAI2 SDI3 Loopback I2S LR Chan  ,"L:MIC R:LP" "L:LP R:MIC"
39      ENUM    1       SAI2 SDI3 Loopback I2S LR Swit  ,"Disable" "Enable"
40      ENUM    1       SAI2 SDI3 Loopback Src Select   ,"From SDO0" "From SDO1" "From SDO2" "From SDO3"
41      ENUM    1       SAI2 SDI3 Loopback Switch       ,"Disable" "Enable"
42      ENUM    1       SAI2 Sync In Switch             ,"From IO" "From Sync Port"
43      ENUM    1       SAI2 Sync Out Switch            ,"From CRU" "From IO"
44      ENUM    1       SAI2 Transmit Mono Switch       ,"Disable" "Enable"
45      ENUM    1       SAI2 Transmit SDO0 Source Sele  ,"From PATH0" "From PATH1" "From PATH2" "From PATH3"
46      ENUM    1       SAI2 Transmit SDO1 Source Sele  "From PATH0" ,"From PATH1" "From PATH2" "From PATH3"
47      ENUM    1       SAI2 Transmit SDO2 Source Sele  "From PATH0" "From PATH1" ,"From PATH2" "From PATH3"
48      ENUM    1       SAI2 Transmit SDO3 Source Sele  "From PATH0" "From PATH1" "From PATH2" ,"From PATH3"
49      ENUM    1       SAI2 Transmit SDOx Select       ,"Auto" "SDOx1" "SDOx2" "SDOx3" "SDOx4"
50      ENUM    1       SAI2 Transmit Start Mode Sel    ,"Standalone" "Chained"
51      BOOL    1       Speaker Switch                  1
52      BOOL    1       hp switch                       0
53      BOOL    1       spk switch                      0
54      INTE    1       SAI2 PCM Read Wait Time MS      0(0->10000)
55      INTE    1       SAI2 PCM Write Wait Time MS     0(0->10000)
```

<!-- source-page: 19; block: en-0160 -->

RV1126B の ADC0 と ADC1 はそれぞれ I2S データ ライン SDI0 と SDI1 を占有するため、各 SDI ラインは記録中に 2 つの同一チャネルのデータを受信します。たとえば、SDI0 の左チャンネルと右チャンネルは ADC0 からの MIC0 データに接続され、SDI1 の左チャンネルと右チャンネルは ADC1 からの MIC1 データに接続されます。

<!-- source-page: 19; block: en-0161 -->

そのため、シングルまたはデュアルマイクを使用している場合でも、SDI0とSDI1の両方でキャプチャ機能を有効にすることを推奨しています。

<!-- source-page: 19; block: en-0162 -->

```text
rk_mpi_amix_test --control 'SAI2 SDI0 Loopback I2S LR Switch' --value 'Enable'
rk_mpi_amix_test --control 'SAI2 SDI0 Loopback Switch' --value 'Enable'
rk_mpi_amix_test --control 'SAI2 SDI1 Loopback I2S LR Switch' --value 'Enable'
rk_mpi_amix_test --control 'SAI2 SDI1 Loopback Switch' --value 'Enable'
```

<!-- source-page: 19; block: en-0163 -->

このように、デフォルトでSAI2 SDO0経由で再生されたデジタルオーディオデータは、SDI0とSDI1の正しいチャンネルから直接入手できます。

<!-- source-page: 19; block: en-0164 -->

一般的な2チャンネルマイク+ 1チャンネルのオーディオキャプチャシナリオでは、RV1126Bはデフォルトでフルalsa-libアーキテクチャを使用し、asound.conf構成をサポートしています(asound.confは/etcディレクトリに配置する必要があります)。

<!-- source-page: 19; block: en-0165 -->

```text
# Copyright (c) 2025 Rockchip Electronics Co. Ltd.
# Author: Xing Zheng <zhengxing@rock-chips.com>
pcm.!default {
    type asym
    playback.pcm "play_plug"
    capture.pcm "capt_softvol"
}
ctl.!default {
    type hw
    card 0
}
# ---------- Capture ----------
pcm.cap_multi {
    type multi
    slaves.a.pcm "hw:0,0"
    slaves.a.channels 4
    bindings.0.slave a
    bindings.0.channel 0
    bindings.1.slave a
    bindings.1.channel 2
    bindings.2.slave a
    bindings.2.channel 1
}
pcm.capt_plug {
    type plug
    slave.pcm "cap_multi"
}
pcm.capt_softvol {
    type softvol
    slave.pcm "capt_plug"
    control.name "Master Capture Volume"
    control.card 0
    min_dB -51.0
    max_dB 0.0
    resolution 101
}
# ---------- Playback ----------
pcm.play_softvol {
    type softvol
    slave.pcm "hw:0,0"
    control.name "Master Playback Volume"
    control.card 0
    min_dB -51.0
    max_dB 0.0
    resolution 101
}
pcm.play_plug {
    type plug
    slave.pcm "play_softvol"
}
```

<!-- source-page: 21; block: en-0168 -->

次に、アプリケーション側のtest_mpi_ai.cppを参照して以下のように修正し、3チャンネル録音時のRec 2chとRef 1chのレイアウトビットマップをそれぞれ調整します。

<!-- source-page: 21; block: en-0169 -->

```text
diff --git a/src/tests/rt_mpi/mod/test_mpi_ai.cpp b/src/tests/rt_mpi/mod/test_mpi_ai.cpp
index 682467c03..798907c0d 100644
--- a/src/tests/rt_mpi/mod/test_mpi_ai.cpp
+++ b/src/tests/rt_mpi/mod/test_mpi_ai.cpp
@@ -757,9 +760,13 @@ RK_S32 test_init_ai_vqe(TEST_AI_CTX_S *params) {
     stAiVqeConfig.s32WorkSampleRate = params->s32SampleRate;
     stAiVqeConfig.s32FrameSample = params->s32SampleRate * params->s32VqeGapMs / 1000;
+    /* FIXME: for capture with more channel */
     if (params->s32DeviceChannel == 4) {
         stAiVqeConfig.s64RefChannelType = 0x0c;
         stAiVqeConfig.s64RecChannelType = 0x03;
+    } else if (params->s32DeviceChannel == 3) {
+        stAiVqeConfig.s64RefChannelType = 0x04;
+        stAiVqeConfig.s64RecChannelType = 0x03;
     } else {
         stAiVqeConfig.s64RefChannelType = 0x02;
         stAiVqeConfig.s64RecChannelType = 0x01;
```

<!-- source-page: 21; block: en-0170 -->

rk_mpi_ai_test 3ch 録画を使用して、エントリーノードを sound_card_name の "default" として指定します。

<!-- source-page: 21; block: en-0171 -->

```text
export rt_dump_skv_inout=true
rk_mpi_ai_test --sound_card_name=default --device_rate 8000 --device_ch 3 --out_rate 8000 --out_ch 1 --output /tmp --vqe_enable 1 --vqe_cfg /tmp/config_aivqe.json
```

<!-- source-page: 21; block: en-0172 -->

MIC0/MIC1/Loopback0 データの予想される配列は以下の通りです。次の図は、これらの 3 つのチャネルの時刻と頻度ドメイン図です。

<!-- source-page: 21; block: en-0173 -->

![ソース技術イラスト: 3.5 RV1126B/RV1126BP ACodec ユーザーレベル構成(p) 21)](/docs/rockchip-rv-acodec/assets/en-p021-fig01.webp)

<!-- source-page: 22; block: en-0174 -->

## 4. . ACodec は、よくテストコマンドを使用しました {#4-acodec-commonly-used-test-commands}

<!-- source-page: 22; block: en-0175 -->

RV1106/RV1103/RV1106B/RV1103Bの動作環境は、通常、ロックフレームワークに基づいており、以下は基本的な例とロック関連コマンドの組み合わせです。

<!-- source-page: 22; block: en-0176 -->

### 4.1 一般的に使用される再生テスト コマンド {#41-commonly-used-playback-test-commands}

<!-- source-page: 22; block: en-0177 -->

以下は、再生音源として16kHz/2ch/16bitのサンプリング速度でPCMを使用します。rk_mpi_ao_testコマンドは16bitの深さをデフォルトで処理します。その中で、パラメータ「device_rate=16000」と「input_rate=16000」は、再サンプリング機能が有効化されなくてもよいことを示す同じです。このパラメータは「input_ch=2」は元の音源2chに対応する必要があります。

<!-- source-page: 22; block: en-0178 -->

```text
rk_mpi_ao_test -i /tmp/sine_16k_500_1000_0dbfs.wav --sound_card_name=hw:0,0 --device_ch=2 --device_rate=16000 --input_rate=16000 --input_ch=2
```

<!-- source-page: 22; block: en-0179 -->

sine_16k_500_1000_0dbfs.wavファイルのダウンロードは、https://redmine.rock-chips.com/attachments/2297743.から行えます。

<!-- source-page: 22; block: en-0180 -->

コマンド パラメーターの使用方法の詳細については、SDK Rockit プロジェクト ディレクトリ内の「MPI」関連ドキュメントと、mpi サンプル ディレクトリ内の関連テスト ケースを参照してください。

<!-- source-page: 22; block: en-0181 -->

### 4.2 一般的に使用されるキャプチャ テスト コマンド {#42-commonly-used-capture-test-commands}

<!-- source-page: 22; block: en-0182 -->

以下は、16kHz/2ch/16bitのサンプリング速度でPCMフォーマット録画を使用します。 rk_mpi_ai_testコマンドは、デフォルトで16ビットの深さも処理します。 その中で、パラメータ「device_rate=16000」と「input_rate=16000」が同じで、再サンプリング機能が有効化する必要はありません。 パラメータ「device_ch=2」と「input_ch=2」が同じで、チャネルがデータが生成されていないことを示しています。 ディレクトリはcap_out=5789=5789=16000が、 ファイルが生成されないことを示しています。

<!-- source-page: 22; block: en-0183 -->

```text
rk_mpi_ai_test --sound_card_name=hw:0,0 --device_rate=16000 --device_ch=2 --out_rate=16000 --out_ch=2 --output=/tmp
```

<!-- source-page: 22; block: en-0184 -->

コマンド パラメーターの使用方法の詳細については、「Rockchip_Developer_Guide_MPI_FAQ.pdf」の「AO/AI デバッグ手順」の章を参照してください。

{% endraw %}
