---
title: 'RockchipSED: AED、赤ちゃんの泣き声、警報およびガラス壊れ目API'
description: 'RockchipSED: AED、赤ちゃんの泣き声、警報およびガラス壊れ目API — V1.6.0'
excerpt: 'RockchipSED: AED、赤ちゃんの泣き声、警報およびガラス壊れ目API'
translation_key: 180-rockchip-sound-event-detection
slug: 180-rockchip-sound-event-detection
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
tags:
- ArmSoM
- Rockchip
- オーディオ
- SED
- RKNN
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

完全な中国V1.6.0の内容;源の規模すべてのシリーズ/一般。 ArmSoM プラットフォーム参照のみ: SoC、SDK/BSP、音声入力、ライブラリ、RKNN/NPU モデルバージョンの検証 ユニバーサルボードのサポートはありません。 中国語PDFのみが作成されます。他の言語は完全な翻訳です。 ソースのパフォーマンス/レイテンシはArmSoM測定ではありません。オーディオ/NPUコマンドは実行されません。

> ソースの整合性は保持されます: 8bit char 結果は、バイトとして 4 つのステータスを記述します。 SedBuzParam/RKAGCParam/RKSedEnable 後の名前と異なる; EN_BCD の例は enum EN_SED とは異なります。 frm_len未満のbuzzer_decision_len100と推奨frm_len90の競合。ヘッダーを確認し、共同で設定します。 式 dB=20*log10 (X) は、テキストが32767 as0dB を定義する間参照の広さを省略します。正規化を確認します。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux)

## 1. . プロフィール {#1-overview}

赤ちゃんのクライスメント検出、異常なイベント検出、Buzz 検出の音声ガイドです。 3つのモジュールはインターフェイスを共有しますが、独立して作動させます;それぞれは有効にするか、または無効にすることができます。

## 2. . 機能: {#2-functions}

### 2.1 異常なでき事の検出(AED) {#21-abnormal-event-detectionaed}

AEDは、大声音レベルと信号対ノイズ比をリアルタイムに異常な音を検出し、8kと16k入力をサポートしました。 ラウド・サウンド検出は、設定されたdBのしきい値の上の1を返します。それ以外の場合は0です。 SNR検出は、安定した環境騒音と録音ノイズフロアからの信号を区別し、その境界上1を返します。そうしないと0。 Decibelsは、同一単位で量の比率を測定します。振幅は、絶対的なオーディオデータの大きさです。 ソースの関連性は次のとおりです。

`dB = 20 * log10(X)`

振幅比は、dB の加算/減算に対応する: 倍増幅増幅率は 6dB を追加します。 本格的な16ビット振幅32767は0dBと定義されているため、dB値は0dB以下である。 SNRは信号/騒音の比率です:0dBの騒音と6dBの信号で高いSNRは6dBです。

### 2.2 AI の音-event detectionSound のでき事の検出(SED) {#22-ai-sound-event-detectionsound-event-detectionsed}

SEDは16k入力だけを使用して、赤ちゃんの泣き、ブザー警報および壊れ目ガラスをリアルタイムで検出します。 多頭の注意を伴ったRCNNモデルが、約1.5秒の音声を解析します。 ソースは6dB SNRよりも優れた結果が報告されます。

#### 2.2.1 ベビークライス検出(BCD) {#221-baby-cry-detectionbcd}

BCDは、赤ちゃんをリアルタイムで泣くように深く学習します。 結果は、高SNRで改善します。 凍結オンセットからレイテンシを検出する約2秒です。

#### 2.2.2 バズ検出(BUZ) {#222-buzz-detectionbuz}

BUZは、煙、空気放射およびハンバーガー警報を含む一般的なアラームを、ディープラーニングを使用して検出します。 警報オンセットからのレイテンシは、SNRが結果を改善します。

#### 2.2.3 ガラス壊れた検出(GBS) {#223-glass-broken-detectiongbs}

GBSはリアルタイムのガラス破壊検出のために深い学習を使用します。 SNR が高騰し、その結果が向上します。ガラスの切替からレイテンシが0.6秒程度です。

## 3. . API の {#3-apis}

API: rkaudio_sed_init は SED を初期化します。 rkaudio_sed_destroy はそれを破壊します。 rkaudio_sed_process は検出を実行します。 rkaudio_sed_init_res は初期化結果を返します。

### 3.1 rkaudio_sed_init {#31-rkaudio_sed_init}

説明: rkaudio_sed_process で使用している SED ハンドルを初期化して返します。 ご使用後、rkaudio_sed_destroyでデストロイします。 構文: void *rkaudio_sed_init(int fs、int bit、int chan、RKAudioSedParam *param)。 パラメーター:

| パラメータ | 説明 | 入力/出力 |
| --- | --- | --- |
| フリガナ | サンプルレート: AEDは8k/16k;BCD、BUZおよびGBSだけ16kを支えます。 | 入力 |
| ビット | サンプル、normal16bitごとのビット。 | 入力 |
| チャン | チャンネル数; チャンネル入力時に最初のチャネルのみが使用されます。 | 入力 |
| パラム | SED パラメータ; RKAudioSedParam を参照してください。 rkaudio_sed_param_init またはカスタム関数/初期係数で構成します。 | 入力 |

戻り値:

| 会員/リターン・バリュー | 説明 |
| --- | --- |
| NULL | 失敗。 |
| ノンウル | 成功する。 |

### 3.2 rkaudio_sed_destroy {#32-rkaudio_sed_destroy}

説明:SEDハンドルを破壊します。 構文: void rkaudio_sed_destroy(void *st_)。 パラメーター:

| パラメータ | 説明 | 入力/出力 |
| --- | --- | --- |
| st_ の | rkaudio_sed_init で返されたハンドル。 | 入力 |

戻り値:なし。

### 3.3 rkaudio_sed_init_res {#33-rkaudio_sed_init_res}

説明: SEDハンドルの初期化結果報告。 構文: char rkaudio_sed_init_res(void* st_) パラメーター:

| パラメータ | 説明 | 入力/出力 |
| --- | --- | --- |
| st_ の | rkaudio_sed_init で返されたハンドル。 | 入力 |

8bit char を返します。 低い端から、元の呼び出しは、最初のフィールドを agc バイト、 aed の秒、sed と 4 分の 1 バイト、 fir の呼び出し、 1 は成功した初期化と 0 失敗を意味します。 バイトの用語集は、8bit の戻りタイプと競合し、SDK の検証が必要です。

### 3.4 rkaudio_sed_process {#34-rkaudio_sed_process}

説明: サウンドイベントを検出し、結果を保存します。 構文:int rkaudio_sed_process(void *st_、ショート*in、int in_size、RKAudioSedRes *res)。 パラメーター:

| パラメータ | 説明 | 入力/出力 |
| --- | --- | --- |
| st_ の | rkaudio_sed_init で返されたハンドル。 | 入力 |
| で | 入力データポインター。 | 入力 |
| in_size | 入力長さ: 多数の128のfor8k、256のfor16k。 | 入力 |
| リリース | 結果構造ポインタ、外部に割り当てられた; RKAudioSedRes を参照してください。 | 出力 |

戻り値:

| 会員/リターン・バリュー | 説明 |
| --- | --- |
| &gt;=0 | 成功;処理データの長さ。 |
| &lt;0 | 失敗。 |

### 3.5 rkaudio_sed_param_init {#35-rkaudio_sed_param_init}

SED パラメータを初期化し、サブモジュールを有効にして、パラメータの初期化関数を呼び出す。 ソースコードとデフォルト値が提供され、実際のデータに対して調整される場合があります。 使用後のrkaudio_sed_param_destroyで破壊します。 操作中のパラメータやモジュールの有効化を変更するには、SEDを破壊し、再初期化します。 シンタックス:RKAudioSedParam *rkaudio_sed_param_init()。 パラメータポインタを返します。 RKAudioSedParam を参照してください。

### 3.6 rkaudio_sed_param_destroy {#36-rkaudio_sed_param_destroy}

破壊SEDパラメータ。 構文: rkaudio_sed_param_destroy(RKAudioSedParam *param) を空にします。 パラメーター: SED パラメータポインター。

### 3.7 rkaudio_sed_param_aed {#37-rkaudio_sed_param_aed}

rkaudio_sed_param_init で呼び出され、rkaudio_sed_param_destroy によって破壊される AED パラメータを初期化します。 シンタックス:SedAedParam *rkaudio_sed_param_aed()。 AED パラメータポインタを返します。

### 3.8 rkaudio_sed_param {#38-rkaudio_sed_param}

rkaudio_sed_param_init で呼び出される BCD/BUZ/GBS パラメータを初期化し、rkaudio_sed_param_destroy によって破壊される。 ソースの構文: SedBuzParam *rkaudio_sed_param()。 ソースリターン記述: BUZ 変数ポインター。

### 3.9 rkaudio_agc_param_init {#39-rkaudio_agc_param_init}

rkaudio_sed_param_init内のAGCパラメータを初期化し、rkaudio_sed_param_destroyで破壊。 シンタックス: RKAGCParam* rkaudio_agc_param_init()。

AGC パラメータポインタを返します。

### 3.10 rkaudio_sed_lsd_db {#310-rkaudio_sed_lsd_db}

dBでAEDの音レベルを戻して下さい。 シンタックス: フロート rkaudio_sed_lsd_db(void *st_)。 戻り値:dbfs値。

### 3.11 rkaudio_sed_bcd_model_set {#311-rkaudio_sed_bcd_model_set}

ベビークレイRKNNモデルパスを設定します。 シンタックス:int rkaudio_sed_bcd_model_set(char *model_path)。 成功に 0 を返す、失敗の 1 。

## 4. . パラメーター {#4-parameters}

### 4.1 JUMP_FRAME {#41-jump_frame}

フレーム内のSED検出間隔。 より大きい値は秒単位および計算ごとの検出を減らします。 20フレームの場合、間隔は

0.016*20 = 0.32s、毎秒およそ3つの検出。 推奨範囲:15-25. 前回の結果を保持するフレームをスキップしました。 定義:

```text
#define JUMP_FRAME 20
```

### 4.2 RKAudioSedParam(RKAudioSedParam) {#42-rkaudiosedparam}

SEDアルゴリズムのパラメーター。 定義:

```text
typedef struct RKAudioSedParam_
{
    int model_en;
    RKSEDAGCParam *agc_param;
    SedAedParam   *aed_param;
    SedParam      *sed_param;
    RKFIRParam    *fir_param;
} RKAudioSedParam;
```

会員:

| 会員/リターン・バリュー | 説明 |
| --- | --- |
| model_en | ビットフラグでサブモジュールを有効にします。 RKSedEnable を参照してください。 AED+BCD では EN_AED &#124; EN_BCD (ソース名) を使用します。 |
| エスディードパラメータ | モジュールのパラメーター; SedAedParam を参照してください。 |
| エスドパラメータ | モジュールのパラメーター; SedParam を参照してください。 |
| RKSEDAGCParam(RKSEDAGCParam)の仕様 | モジュールパラメータ。 RKSEDAGCParam を参照してください。 |
| RKFIRParam(ルクファイラ) | モジュールのパラメーター; RKFIRParam を参照してください。 |

### 4.3 SedAedParam(シード・パラメータ) {#43-sedaedparam}

AEDアルゴリズムのパラメーター。 定義:

```text
typedef struct SedAedParam_
{
    float    snr_db;
    float    lsd_db;
    int      policy;
    float    smooth_param;
} SedAedParam;
```

会員:

| 会員/リターン・バリュー | 説明 |
| --- | --- |
| snr_db | スピーチSNRのしきい値;それ以上1を返します。 |
| lsd_db | ラウド・スンド・スレンダー、それ以上で1を返す。 最大0dB。 |
| 運営方針 | SNR 感度 [0,2], default1. より高価な値はより敏感で、しきい値に容易に達します。 |
| smooth_param | ラウドレベルのスムース係数(0,1);より大きい窓を意味します。 |

### 4.4 SedParamの {#44-sedparam}

BCD/BUZ/GBS パラメータ。 定義:

```text
typedef struct SedParam_
{
    int      frm_len;
    int      nclass;
    int      babycry_decision_len;
    int      buzzer_decision_len;
    int      glassbreaking_decision_len;
    float    babycry_confirm_prob;
    float    buzzer_confirm_prob;
    float    glassbreaking_confirm_prob;
} SedParam;
```

会員:

| 会員/リターン・バリュー | 説明 |
| --- | --- |
| frm_len | 統計的フレームの合計 [60,120], recommend90. レイテンシが長くなる。より短いほど、ミスや偽物検出が増加する。 |
| ノクラス | SED で有効になっているクラス数; ベビードライ検出のみの set1 です。 |
| babycry_decision_len | クライ確認フレーム、frm_len、[40,80]、推奨60以下。 より長い増加のレイテンシ/アンデス; より短い増加偽陽性。 |
| buzzer_decision_len | ビュザーの確認フレーム、frm_lenの下の、推薦された100。 より長い増加のレイテンシ/アンデス; より短い増加偽陽性。 |
| glassbreaking_decision_len | frm_lenの下のガラス壊れ目の確認フレーム、およびJUMP_FRAMEの上の、推薦された25-50。 より長い増加のレイテンシ/アンデス; より短い増加偽陽性。 |
| babycry_confirm_prob | 確認確率 [0.75,0.95], 推奨0.85. 偽陽性を低下させるが、ミスが増える。 |
| buzzer_confirm_prob | 確認確率(0,1)、推奨0.5 偽陽性を低下させるが、ミスが増える。 |
| glassbreaking_confirm_prob | 確認確率(0,1)、推奨0.8。 偽陽性を低下させるが、ミスが増える。 |

### 4.5 RKAudioSedResの {#45-rkaudiosedres}

SEDの結果の構造。 定義:

```text
typedef struct RKAudioSedRes_
{
    int snr_res;
    int lsd_res;
    int bcd_res;
    int buz_res;
    int gbs_res;
} RKAudioSedRes;
```

会員:

| 会員/リターン・バリュー | 説明 |
| --- | --- |
| snr_res | SNRのしきい値: 1 検出/しきい値が満たされて 0 は一致しません。 |
| lsd_res | 音の境界: 1 検出/しきい値が満たされて 0 ない。 |
| bcd_res | 赤ちゃんの泣き: 1 検出/しきい値が満たされて、 0 は満たされません。 |
| buz_res | 警報: 1 検出された/しきは満たされました、0 はnot。 |
| gbs_res | ガラスの破壊: 1 検出/しきい値が満たされて、 0 は会いました。 |

### 4.6 RKAudioSedEnable の {#46-rkaudiosedenable}

model_enに割り当て、対応するモジュールを有効にします。 複数のモジュールのフラグを組み合わせるなど ソースに書かれているEN_AED &#124; EN_BCD。 定義:

```text
typedef enum RKAudioSedEnable_
{
    EN_AGC = 1 << 0,
    EN_AED = 1 << 1,
    EN_SED = 1 << 2,
    EN_FIR = 1 << 3,
} RKAudioSedEnable;
```

会員:

| 会員/リターン・バリュー | 説明 |
| --- | --- |
| EN_AGC | AGCモジュールを有効にします。 低い入力容積のために推薦される。 |
| EN_AED | AED モジュールを有効にします。 |
| EN_SED | SED モジュールを有効にします。 |
| EN_FIR | FIR モジュールを有効にします。 |

### 4.7 RKSEDAGCParam(RKSEDAGCParam)の仕様 {#47-rksedagcparam}

AGCパラメータ;変更は推奨されません。 定義:

```text
typedef struct RKSEDAGCParam_
{
    float    attack_time;
    float    release_time;
    float    max_gain;
    float    max_peak;
    float    fRth0;
    float    fRk0;
    float    fRth1;
    int      fs;
    int      frmlen;
    float    attenuate_time;
    float    fRth2;
    float    fRk1;
    float    fRk2;
    float    fLineGainDb;
    int      swSmL0;
    int      swSmL1;
    int      swSmL2;
} RKSEDAGCParam;
```

会員:

| 会員/リターン・バリュー | 説明 |
| --- | --- |
| attack_time | AGCゲイン削減に要する時間。 |
| release_time | AGCゲイン増加に必要な時間。 |
| max_gain | マックスとリニアレギオンゲイン、dB。 |
| max_peak | AGC の後の最高の出力スピーチ エネルギー; dB を単位して下さい。 出典は、未指定の範囲です。 |
| fRth0 | 拡張エンド/リニアスタートエネルギー閾値、dB。 |
| fRk0 | 拡張斜面(未使用)。 |
| fRth1 | 圧縮始動/リニアエンドエネルギーのしきい値、dB。 |
| フリガナ | サンプルレート(未使用)。 |
| フリル | 処理フレームの長さ(未使用)。 |
| attenuate_time | ノイズ減衰時間が増加するまでは、リーチ1(未使用)。 |
| fRth2 | 圧縮始動エネルギーしきい値、dB。 |
| fRk1 | 拡張斜面(未使用)。 |
| fRk2 | 拡張斜面(未使用)。 |
| fLineGainDb | dB(未使用)のリニアレギオン増加。 |
| swSmL0 | 拡張タイムドメインスムースポイント(未使用)。 |
| swSmL1 | 線形タイムドメインのスムースポイント(未使用)。 |
| swSmL2 | 圧縮時間ドメインスムースポイント(未使用)。 |

### 4.8 RKFIRParam(RKFIRParam) {#48-rkfirparam}

FIR パラメータ;変更は推奨されません。 定義:

```text
typedef struct RKFIRParam_
{
    int fir_len;
    float* fir_coeffs;
} RKFIRParam;
```

会員:

| 会員/リターン・バリュー | 説明 |
| --- | --- |
| fir_len | ファーレの長さ。 |
| fir_coeffs | FIR係数。 |

{% endraw %}
