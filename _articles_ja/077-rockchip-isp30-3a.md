---
title: RockchipISP30カスタム3A開発:AE、AWB、AF API、統計
description: カスタム3A登録、AE/AWBコールバックおよび構造、AF統計とフィルタ、およびソース例のRK3588 Linux 5.10参照を完了して下さい。
translation_key: 077-rockchip-isp30-3a
slug: 077-rockchip-isp30-3a
lang: ja
date: '2026-10-19'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: camera
products: []
tags:
- Rockchip
- ISP30
- RK3588
- 3A
- AE
- AWB
- AF
keywords: ArmSoMRockchipISP30 RK3588 3A AE AWB AF
excerpt: カスタム3A登録、AE/AWBコールバックおよび構造、AF統計とフィルタ、およびソース例のRK3588 Linux 5.10参照を完了して下さい。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipISP30カスタム3A開発:AE、AWB、AF API、統計

この記事は、46 ページの英語 V1.1.0 ソースの完全な技術本文 (PDF pp.5–46) を、完全な中国語とロシア語の翻訳とともに保存します。対応する中国語の PDF は提供されていませんでした。 3 つの記事はすべて、オリジナルの 14 個の英語 PDF の図を使用しており、オリジナルにすでに存在する中国語の UI ラベルは保持されています。コード、コメント、API、パラメータ、レジスタ値、サンプル定数はソース テキストを保持します。キャプションと散文はローカライズされています。

ソース製品スコープとOSのサポートは、以下に再現されます。これらは、ソースレコードであり、すべての現在のバージョンの互換性要求ではありません。これはArmSoMプラットフォーム参照です。実際のボード、RK3588、センサー/ VCM、ISP30、SDK / BSP、AIQおよびカーネルバージョンを確認します。ArmSoMハードウェア検証は行われません。統合されたRK /カスタムライブラリのソースの説明を拡張して、検証されていないバージョン。露出、利益、フォーカス、およびモーターの状態の制御は、ハードウェアの実行やコードの変更は行いません。

**ソースの洞窟:** 繰り返しインターフェイスの説明/見出し、混合`uapi` / `uapi2`の名前、ISP32のクロスリファレンス、2つのガードテーブルの説明と競合するウィンドウパラメータが保存され、記録されます。 コードは、コンパイル性を保証するものではありませんソース例です。 編集ノートを参照してください。

| SoC | カーネル |
|---|---|
| RK3588 | Linux 5.10 |

| SoC | ビルドルート | デビアン | ヨクト | アンドロイド |
|---|---|---|---|---|
| RK3588 | Y | N | N | Y |

出典と翻案に関する注意事項:
[編集メモ](/docs/rockchip-isp30-3a/EDITORIAL-NOTES.md)。 [ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source EN PDF p.5, block 0 -->

## 1 概要 {#1-overview}

<!-- Source EN PDF p.5, block 1 -->

このドキュメントでは主に 3A ライブラリの実装について紹介し、カスタマイズされた 3A アルゴリズム ライブラリを実装する方法をユーザーにガイドすることを目的としています。

<!-- Source EN PDF p.5, block 2 -->

3A アルゴリズム ライブラリは AIQ に依存します。AIQ には RK の 3A アルゴリズム ライブラリがすでに含まれており、デフォルトで有効になっています。ユーザーは必要に応じて、このドキュメントに従ってカスタマイズされた 3A ライブラリを実装できます。

<!-- Source EN PDF p.5, block 3 -->

### 1.1 設計上のアイデア {#11-design-ideas}

<!-- Source EN PDF p.5, block 4 -->

基本的な設計の考え方を次の図に示します。

<!-- Source EN PDF p.5, block 5 -->

![英語版のソースコードからPDFファイルまで](/docs/rockchip-isp30-3a/assets/en-p05-figure1.webp)

*英語ソースの技術図、PDF p.5.*

<!-- Source EN PDF p.5, block 6 -->

3A ライブラリは登録によって ISP ライブラリに登録されます。RK の 3A ライブラリは暗黙的に登録されており、ユーザーが登録を表示する必要がないことに注意してください。

<!-- Source EN PDF p.5, block 7 -->

3A ライブラリが ISP ライブラリに登録された後、ISP ライブラリはドライバーから 3A 統計を取得した後、3A ライブラリ インターフェイスをコールバックして新しい 3A パラメーターを取得し、ISP ライブラリは新しい 3A パラメーターをドライバーに設定します。

<!-- Source EN PDF p.5, block 8 -->

### 1.2 ファイル構成 {#12-file-organization}

<!-- Source EN PDF p.5, block 9 -->

ファイル構成を次の図に示します。

<!-- Source EN PDF p.6, block 10 -->

![英語版のソースからの技術図、PDF p.6](/docs/rockchip-isp30-3a/assets/en-p06-figure1.webp)

*英語ソースの技術図、PDF p.6.*

<!-- Source EN PDF p.6, block 11 -->

ISP ファームウェアは、アプリケーション層 librkaiq.so とドライバー層 ISP ドライバーおよび周辺ドライバー (センサー、VCM、フラッシュライトなど) に分かれています。

<!-- Source EN PDF p.6, block 12 -->

librkaiq.soには、3Aアルゴリズムライブラリ、HDRアルゴリズムライブラリなど、さまざまなアルゴリズムライブラリが静的ライブラリの形で存在し、最終的にはlibrkaiq.soをリンクします。ソースコードを提供しないlibrkaiq_ae/awb/af.a 3Aライブラリを除き、他の基本ライブラリのソースコードが開きます。

<!-- Source EN PDF p.6, block 13 -->

フレームワークがサポートするすべてのモジュールのアルゴリズム ライブラリはクライアント アルゴリズムを使用しますが、カスタマイズが必要な 3A ライブラリを除き、その他の基本ライブラリは一般に RK が提供するデフォルト ライブラリを使用できます。

<!-- Source EN PDF p.6, block 14 -->

### 1.3 開発モード {#13-development-mode}

<!-- Source EN PDF p.6, block 15 -->

次の 3 つの開発モードがサポートされています。

<!-- Source EN PDF p.6, block 16 -->

3A ライブラリは RK ライブラリを使用します。この方法を使用する場合、rk_aiq_user_api2_ae.h、rk_aiq_user_api2_af.h、rk_aiq_user_api2_awb.h などの RK の 3A ライブラリ API を使用できます。

<!-- Source EN PDF p.6, block 17 -->

3A ライブラリは一部 RK ライブラリを使用し、一部はユーザー定義ライブラリを使用します。たとえば、AE ライブラリはカスタム ライブラリを使用し、AWB ライブラリは RK ライブラリを使用します。

<!-- Source EN PDF p.6, block 18 -->

3AライブラリカスタムライブラリとRKライブラリを同時に使用します。たとえば、AE ライブラリと RK ライブラリを同時に実行すると、最初に RK AE ライブラリが実行され、次にカスタム AE ライブラリが実行され、カスタム ライブラリの結果が RK AE ライブラリの結果を上書きします。このモードは、カスタム ライブラリの開発を簡素化するために使用されます。カスタム ライブラリは、AIQ フレームワークで必要なすべての結果を出力する必要がなく、結果の一部は RK AE ライブラリによってエクスポートできます。

<!-- Source EN PDF p.7, block 19 -->

### 1.4 ソフトウェアプロセス {#14-software-processes}

<!-- Source EN PDF p.7, block 20 -->

#### 1.4.1 基本的なプロセス {#141-basic-processes}

<!-- Source EN PDF p.7, block 21 -->

RK 3A アルゴリズムは、AIQ フレームワーク内で暗黙的に登録されるユーザー ディスプレイ登録を必要としません。カスタム 3A アルゴリズムの登録、カスタム AE アルゴリズムの登録を例として挙げた疑似コードの例は次のとおりです。

<!-- Source EN PDF p.7, block 22 -->

```text
// Initialize the usage scenario, not required, defaults to normal, day, which is used to select scene parameters in the JSON IQ file
if (work_mode == RK_AIQ_WORKING_MODE_NORMAL)
        ret = rk_aiq_uapi2_sysctl_preInit_scene(sns_entity_name, "normal",
"day");
  else
        ret = rk_aiq_uapi2_sysctl_preInit_scene(sns_entity_name, "hdr", "day");
// Depending on whether the usage pattern is surround view or single camera, initialize Group Ctx or AIQ ctx
   if (!group_mode)
        ctx->aiq_ctx = rk_aiq_uapi2_sysctl_init(sns_entity_name, ctx->iqpath,
NULL, NULL);
  else {
       rk_aiq_camgroup_instance_cfg_t camgroup_cfg;
       memset(&camgroup_cfg, 0, sizeof(camgroup_cfg));
       camgroup_cfg.sns_num = 1;
       camgroup_cfg.sns_num++;
       camgroup_cfg.sns_ent_nm_array[0] = sns_entity_name;
       camgroup_cfg.sns_ent_nm_array[1] = sns_entity_name2;
       camgroup_cfg.config_file_dir = ctx->iqpath;
       camgroup_cfg.overlap_map_file = "srcOverlapMap.bin";
       ctx->camgroup_ctx = rk_aiq_uapi2_camgroup_create(&camgroup_cfg);
  }
// If you need to register a custom AE algorithm, register a custom AE callback
  rk_aiq_customeAe_cbs_t cbs = {
                           .pfn_ae_init = custom_ae_init,
                           .pfn_ae_run = custom_ae_run,
                           .pfn_ae_ctrl = custom_ae_ctrl,
                           .pfn_ae_exit = custom_ae_exit,
                       };
  rk_aiq_uapi2_customAE_register((const rk_aiq_sys_ctx_t*)(ctx->camgroup_ctx),
&cbs);
// If you need to run a third-party AE algorithm, enable the custom AE algorithm. Third-party AE library registration interface, single camera and surround view shared.
//In the current AIQ version, both the default RK algorithm and the third-party algorithm will run, and if necessary, you can call rk_aiq_uapi2_sysctl_enableAxlib to force off RK AE.
  rk_aiq_uapi2_customAE_enable((const rk_aiq_sys_ctx_t*)(ctx->camgroup_ctx),
true);
// Prepare the ISP pipeline and configure initialization parameters such as ISP and Sensor
// If necessary, you can call the module API before prepare to modify the module initialization parameters, otherwise the initialization parameters are specified by the IQ file, or are specified by hard code in AIQ, or the chip reset value
 if (!group_mode) {
      rk_aiq_uapi2_sysctl_prepare(ctx->aiq_ctx, ctx->width, ctx->height,
work_mode);
      rk_aiq_uapi2_sysctl_start(ctx->aiq_ctx );
 } else {
      rk_aiq_uapi2_camgroup_prepare(ctx->camgroup_ctx, work_mode);
      ret = rk_aiq_uapi2_camgroup_start(ctx->camgroup_ctx);
 }
// Turn on the VI data flow and note that no AIQ library interfaces are called in this section.
start_capturing(ctx);
......
// AIQ internal thread loop work: obtain 3A statistics from the driver, call each algorithm library to calculate new ISP parameters, sensor parameters, etc., and issue new parameters to ISP drivers and sensor drivers.
// This procedure calls the API to set parameters for each algorithm module
......
// Stop the data flow first on exit
stop_capturing(ctx);
// Stop AIQ ctx or Group ctx
 if (!group_mode)
       rk_aiq_uapi2_sysctl_stop(ctx->aiq_ctx, false);
else
       rk_aiq_uapi2_camgroup_stop(ctx->camgroup_ctx);
// Anti-register third-party AEs
 rk_aiq_uapi2_customAE_unRegister(ctx->aiq_ctx);
// Deinitialize AIQ ctx or Group ctx
 if (!group_mode)
        rk_aiq_uapi2_sysctl_deinit(ctx->aiq_ctx);
else
       rk_aiq_uapi2_camgroup_destroy(ctx->camgroup_ctx);
```

<!-- Source EN PDF p.8, block 24 -->

#### 1.4.2 内部運用プロセス {#142-internal-operational-processes}

<!-- Source EN PDF p.8, block 25 -->

AIQ の内部動作を次の図に示します。

<!-- Source EN PDF p.9, block 26 -->

![英語版のソースからの技術図、PDF p.9](/assets/localized/figures/en/e2c197fe395106ff4da0.webp)

*英語ソースの技術図、PDF p.9.*

<!-- Source EN PDF p.9, block 27 -->

統計の取得スレッド: このスレッドは、ISP ドライバーから 3A 統計を継続的に取得し、3A 計算スレッドに送信します。

<!-- Source EN PDF p.9, block 28 -->

3A 計算スレッド: 統計を受信した後、スレッドはモジュール アルゴリズム (サードパーティ アルゴリズム コールバックを含む) の呼び出しを開始し、新しいパラメータを計算して、新しいパラメータを ISP パラメータ設定スレッドと SOF スレッドに送信します。

<!-- Source EN PDF p.9, block 30 -->

ISP パラメータ設定スレッド: 新しい ISP パラメータ設定リクエストを受信した後、スレッドは適切なタイミングでそれを ISP ドライバに送信します。

<!-- Source EN PDF p.9, block 31 -->

SOF スレッド: このスレッドは、Sensor フレーム ヘッダー イベントの応答関数であり、新しい露出設定要求を受信し、新しい露出パラメータ設定をキューから Sensor ドライバーに受け取ります。

<!-- Source EN PDF p.10, block 32 -->

## 2 開発者ガイド {#2-developer-guide}

<!-- Source EN PDF p.10, block 33 -->

### 2.1 AEアルゴリズムの登録 {#21-ae-algorithm-registration}

<!-- Source EN PDF p.10, block 34 -->

AEアルゴリズム登録プロセスには、rk_aiq_uapi_customAE_registerインターフェイスのアルゴリズム登録、アルゴリズムの有効化、アルゴリズムの解読、登録および呼び出し、rk_aiq_uapi_customAE_enableインターフェイスを有効にし、rk_aiq_uapi_customAE_unRegisterインターフェイスの呼び出しの解除、および

<!-- Source EN PDF p.10, block 35 -->

#### 2.1.1 rk_aiq_uapi2_customAE_register {#211-rk_aiq_uapi2_customae_register}

<!-- Source EN PDF p.10, block 36 -->

【説明】 AEアルゴリズムライブラリの登録

<!-- Source EN PDF p.10, block 37 -->

【文法】

<!-- Source EN PDF p.10, block 38 -->

```text
XCamReturn
rk_aiq_uapi2_customAE_register(const rk_aiq_sys_ctx_t* ctx,
rk_aiq_customeAe_cbs_t* cbs)
```

<!-- Source EN PDF p.10, block 39 -->

【パラメータ】

<!-- Source EN PDF p.10, block 40 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | 単一カメラおよびサラウンドビューアプリケーション用のAIQコンテキストポインタ | 入力 |
| CBS | コールバック関数ポインタ |  |

<!-- Source EN PDF p.10, block 41 -->

【戻り値】

<!-- Source EN PDF p.10, block 42 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.11, block 43 -->

#### 2.1.2 rk_aiq_uapi2_customAE_enable {#212-rk_aiq_uapi2_customae_enable}

<!-- Source EN PDF p.11, block 44 -->

【説明】 AEアルゴリズムライブラリの登録

<!-- Source EN PDF p.11, block 45 -->

【文法】

<!-- Source EN PDF p.11, block 46 -->

```text
XCamReturn
rk_aiq_uapi2_customAE_enable(const rk_aiq_sys_ctx_t* ctx, bool enable);
```

<!-- Source EN PDF p.11, block 47 -->

【パラメータ】

<!-- Source EN PDF p.11, block 48 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | 単一カメラおよびサラウンドビューアプリケーション用のAIQコンテキストポインタ | 入力 |
| 有効にする | AEアルゴリズムイネーブルビット | 入力 |

<!-- Source EN PDF p.11, block 49 -->

【戻り値】

<!-- Source EN PDF p.11, block 50 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.11, block 51 -->

#### 2.1.3 rk_aiq_uapi2_customAE_unRegister {#213-rk_aiq_uapi2_customae_unregister}

<!-- Source EN PDF p.11, block 52 -->

【説明】 AEアルゴリズムライブラリの登録

<!-- Source EN PDF p.11, block 53 -->

【文法】

<!-- Source EN PDF p.11, block 54 -->

```text
XCamReturn
rk_aiq_uapi2_customAE_unRegister(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.11, block 55 -->

【パラメータ】

<!-- Source EN PDF p.11, block 56 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | 単一カメラおよびサラウンドビューアプリケーション用のAIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.11, block 57 -->

【戻り値】

<!-- Source EN PDF p.12, block 58 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.12, block 59 -->

#### 2.1.4 コールバック関数とデータ型 {#214-callback-functions-and-data-types}

<!-- Source EN PDF p.12, block 60 -->

ユーザーは、独自に開発したカスタム AE ライブラリに次のコールバック関数を実装する必要があります。

<!-- Source EN PDF p.12, block 61 -->

```text
rk_aiq_customeAe_cbs_t cbs = {
.pfn_ae_init = custom_ae_init,
.pfn_ae_run = custom_ae_run,
.pfn_ae_ctrl = custom_ae_ctrl,
.pfn_ae_exit = custom_ae_exit,
};
```

<!-- Source EN PDF p.12, block 62 -->

| メンバー名 | 説明 |
|---|---|
| pfn_ae_init | AEのコールバック関数ポインタを初期化する |
| pfn_ae_run | AEのコールバック関数ポインタを実行する |
| pfn_ae_ctrl | AE [このパラメータは一時的に無効です]の内部状態を制御するコールバック関数へのポインタ |
| pfn_ae_exit | AEのコールバック関数ポインタを破棄します。 |

<!-- Source EN PDF p.12, block 63 -->

##### 2.1.4.1 custom_ae_init {#2141-custom_ae_init}

<!-- Source EN PDF p.12, block 64 -->

【説明】 AEアルゴリズムライブラリの初期化

<!-- Source EN PDF p.12, block 65 -->

【文法】

<!-- Source EN PDF p.12, block 66 -->

```text
int32_t custom_ae_init(void* ctx);
```

<!-- Source EN PDF p.12, block 67 -->

【パラメータ】

<!-- Source EN PDF p.12, block 68 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | 単一カメラおよびサラウンドビューアプリケーション用のAIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.12, block 69 -->

【戻り値】

<!-- Source EN PDF p.13, block 70 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.13, block 71 -->

##### 2.1.4.2 custom_ae_run {#2142-custom_ae_run}

<!-- Source EN PDF p.13, block 72 -->

【説明】 AEアルゴリズムライブラリを実行して、センサーの露光時間とゲイン、ISPのデジタルゲインを計算し、ハードウェア構成パラメータを更新します。

<!-- Source EN PDF p.13, block 73 -->

【文法】

<!-- Source EN PDF p.13, block 74 -->

```text
int32_t custom_ae_run(void* ctx, const rk_aiq_customAe_stats_t* pstAeInfo,
                      rk_aiq_customeAe_results_t* pstAeResult);
```

<!-- Source EN PDF p.13, block 75 -->

【パラメータ】

<!-- Source EN PDF p.13, block 76 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | 単一カメラおよびサラウンドビューアプリケーション用のAIQコンテキストポインタ | 入力 |
| pstAeInfo | AEハードウェア統計と同期露出情報を含むデータパラメータポインタを入力 入力 |  |
| pstAeResult | 出力アルゴリズム結果ポインタはセンサーの露出結果変数を含んでいて、ハードウェア構成変数を更新して下さい | 出力 |

<!-- Source EN PDF p.13, block 77 -->

【戻り値】

<!-- Source EN PDF p.13, block 78 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.13, block 79 -->

##### 2.1.4.3 custom_ae_ctrl {#2143-custom_ae_ctrl}

<!-- Source EN PDF p.13, block 80 -->

【説明】 アルゴリズムライブラリの内部状態が変更され、一時的に使用できなくなります

<!-- Source EN PDF p.13, block 81 -->

【文法】

<!-- Source EN PDF p.13, block 82 -->

```text
int32_t custom_ae_ctrl(void* ctx, uint32_t u32Cmd, void *pValue);
```

<!-- Source EN PDF p.13, block 83 -->

【パラメータ】

<!-- Source EN PDF p.14, block 84 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | 単一カメラおよびサラウンドビューアプリケーション用のAIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.14, block 85 -->

【戻り値】

<!-- Source EN PDF p.14, block 86 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.14, block 87 -->

##### 2.1.4.4 custom_ae_exit {#2144-custom_ae_exit}

<!-- Source EN PDF p.14, block 88 -->

【説明】 AEアルゴリズムライブラリの登録を解除する

<!-- Source EN PDF p.14, block 89 -->

【文法】

<!-- Source EN PDF p.14, block 90 -->

```text
int32_t custom_ae_exit(void* ctx)；
```

<!-- Source EN PDF p.14, block 91 -->

【パラメータ】

<!-- Source EN PDF p.14, block 92 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | 単一カメラおよびサラウンドビューアプリケーション用のAIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.14, block 93 -->

【戻り値】

<!-- Source EN PDF p.14, block 94 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.14, block 95 -->

#### 2.1.5 データパラメータの入力 {#215-enter-data-parameters}

<!-- Source EN PDF p.14, block 96 -->

【説明】

<!-- Source EN PDF p.14, block 97 -->

サードパーティ AE 入力データ パラメータには、画像の輝度統計と対応する露出パラメータ値が含まれており、これらは単一カメラおよびサラウンド ビュー アプリケーションと互換性があります。 【定義】

<!-- Source EN PDF p.15, block 98 -->

```text
#define RK_AIQ_MAX_HDR_FRAME (3)
typedef struct rk_aiq_customAe_stats_s
{
    //hw stats
    Aec_Stat_Res_t rawae_stat[RK_AIQ_MAX_HDR_FRAME]; // before awb gain
    Aec_Stat_Res_t extra; // after awb gain, lsc, TMO
    //exposure
    RkAiqExpParamComb_t linear_exp;
    RkAiqExpParamComb_t hdr_exp[RK_AIQ_MAX_HDR_FRAME];
    struct rk_aiq_customAe_stats_s* next; // for surround view(multiple cams)
} rk_aiq_customAe_stats_t;
```

<!-- Source EN PDF p.15, block 99 -->

【メンバー】

<!-- Source EN PDF p.15, block 100 -->

| メンバー名 | 説明 |
|---|---|
| rawae_stat[RK_AIQ_MAX_HDR_FRAME] | RAW画像の事前ハードウェア統計に基づいて、RAW画像の3フレームまでカウントできます。 リニア露出モードでは、rawae_stat [0] のみ有効で、HDR 露出モードでは、rawae_stat [0-2] は、短時間、中および長枠のハードウェア統計を表します |
| エクスクルード | RAW画像、HDRモードに基づく後向きのハードウェア統計:複合フレームのハードウェア統計 |
| linear_exp | リニアモードの露光パラメータ、ハードウェア統計と同期 |
| hdr_exp[RK_AIQ_MAX_HDR_FRAME] | HDRモードの露出パラメータは、それぞれ短時間、中型、および長枠の露出パラメータを表すハードウェア統計と同期されます。 |
| 次へ | 点数は、サラウンドビューのマルチカメラアプリケーションでのみ有効で、次のカメラの入力データパラメータにポインタポイントがポイントされ、各カメラの対応する入力パラメータメンバーは同じです |

<!-- Source EN PDF p.15, block 101 -->

【説明】

<!-- Source EN PDF p.15, block 102 -->

入力データのパラメータは、画像のハードウェア統計と画像に対応する露出パラメータの 2 種類のパラメータに分けられます。

<!-- Source EN PDF p.15, block 103 -->

入力データ パラメータはシングル カメラおよびサラウンド ビュー マルチカメラ アプリケーションと互換性があり、複数のカメラの入力データ パラメータはネクスト ポインタを通じて取得できます。

<!-- Source EN PDF p.15, block 104 -->

ハードウェア統計データ型はAec_Stat_Res_tで、露出情報型はRkAiqExpParamComb_tであり、データ型記述はRockchip_Development_Guide_ISP30の文書で詳しく説明しています

<!-- Source EN PDF p.15, block 105 -->

RK_AIQ_MAX_HDR_FRAMEはRKがHDRの3フレームまで対応していることを示します

<!-- Source EN PDF p.16, block 106 -->

#### 2.1.6 出力アルゴリズムの結果パラメータ {#216-output-algorithm-result-parameters}

<!-- Source EN PDF p.16, block 107 -->

【説明】

<!-- Source EN PDF p.16, block 108 -->

サードパーティ AE 出力パラメータには露出パラメータ、ハードウェア パラメータなどが含まれており、単一カメラおよびサラウンド ビュー アプリケーションと互換性があります。

<!-- Source EN PDF p.16, block 109 -->

【定義】

<!-- Source EN PDF p.16, block 110 -->

```text
#define RK_AIQ_MAX_HDR_FRAME (3)
typedef struct rk_aiq_i2c_data_s {
    bool bValid;
    unsigned int nNumRegs;
    unsigned int* pRegAddr;
    unsigned int* pRegValue;
    unsigned int* pDelayFrames;
} rk_aiq_i2c_data_t;
typedef struct rk_aiq_customeAe_results_singel_s
{
    //exposure result (including:reg value & real value)
    RkAiqExpParamComb_t linear_exp;
    RkAiqExpParamComb_t hdr_exp[RK_AIQ_MAX_HDR_FRAME];
    rk_aiq_i2c_data_t exp_i2c_params;
    //hw result
    struct window meas_win;
    unsigned char meas_weight[15 * 15];
    struct rk_aiq_customeAe_results_singel_s* next; // for surround view(multiple
cams)
} rk_aiq_customeAe_results_single_t;
typedef struct rk_aiq_customeAe_results_s
{
    //exposure result (including:reg value & real value)
    RkAiqExpParamComb_t linear_exp;
    RkAiqExpParamComb_t hdr_exp[RK_AIQ_MAX_HDR_FRAME];
    rk_aiq_i2c_data_t exp_i2c_params;
    //hw result
    struct window meas_win;
    unsigned char meas_weight[15 * 15];
    RkAiqIrisParamComb_t Iris;
    uint32_t frame_length_lines;
    bool is_longfrm_mode;
    struct rk_aiq_customeAe_results_singel_s* next; // for surround view(multiple
cams)
} rk_aiq_customeAe_results_t;
```

<!-- Source EN PDF p.16, block 111 -->

【メンバー】

<!-- Source EN PDF p.17, block 112 -->

| メンバー名 | 子会員 | 説明 |
|---|---|---|
| linear_exp | exp_real_params exp_sensor_params | リニアモードの露光パラメータ、実際の露光値(exp_real_params)とRK形式で登録された値(exp_sensor_params)を含む |
| hdr_exp[RK_AIQ_MAX_HDR_FRAME] | exp_real_params exp_sensor_params | HDRモードの露出パラメータには、露出(exp_real_params)とRK形式のレジスタ値(exp_sensor_params)がそれぞれ0~2で、短尺、中型、長枠の露出パラメータを表す値がそれぞれ含まれ、HDR2フレーム堆積、0と1要素が有効で、HDR3フレーム堆肥化、0-2は有効な |
| exp_i2c_params | bValid nNumRegs pRegAddr pRegValue pDelayFrames | i2cレジスタ値パラメータは、bValidが真の場合、exp_i2c_paramsパラメータで設定され、linear_expまたはHDr_ bValidが偽の場合、RK形式のレジスタ値パラメータをexpで設定するために使用されます。 |
| frame_length_lines |  | フレームレート設定に関連したセンサーのVTS値 |
| is_longfrm_mode |  | ロングフレームモードはビットtrueを有効にします:長いフレームモードを有効にします。false:長いフレームモードをオフにします、このパラメータはHDRモードでのみ有効です |
| トピックス | PIRIS DCIris(ピリス・ディシリス) | Pの開きおよびDCの開きの設定変数を含む開きの設定変数、 |
| meas_win | h_offs v_offs h_size v_size | ハードウェア統計ウィンドウ領域パラメータh/v_offsは、ウィンドウの左頂点の水平および垂直オフセットを感光領域の左頂点に表示します。 h/v_sizeは、横方向と垂直方向のウィンドウの寸法を表します。 |
| meas_weight |  | ハードウェア統計量パラメータ、15X15重量パラメーターを含む、値範囲は0〜32 |
| 次へ |  | 監視対象外の場合、ポインタは空でなければなりません。複数のカメラが同じアルゴリズムの結果を設定する必要がある場合、アプリケーションを調べるには、ポインタは空にする必要があります。rk_aiq_customeAe_results_tのメンバーだけが設定する必要があります。そして、すべてのカメラは、最終的な結果としてrk_aiq_customeAe_results_tのアルゴリズム結果を使用します。複数のカメラが異なるアルゴリズム結果を設定する必要がある場合は、次のポインタメモリを適用する必要があり、次のカメラのカメラのアルゴリズム結果を追加します。 |

<!-- Source EN PDF p.18, block 114 -->

【注意事項】

<!-- Source EN PDF p.18, block 115 -->

出力アルゴリズムの結果は、単一カメラ アプリケーションおよびサラウンド ビュー マルチカメラ アプリケーションと互換性があります。サラウンドビュー マルチカメラ アプリケーションでは、単一のアルゴリズムの結果と複数のアルゴリズムの結果に互換性があります。

<!-- Source EN PDF p.18, block 116 -->

meas_win AEハードウェア統計、ハードウェア統計(タイルの明るさ、ヒストグラム)のウィンドウ領域の拡張。HDRマルチフレーム露出アプリケーションの場合、ハードウェア統計ウィンドウはすべてのフレームのデフォルトでは同じです。

<!-- Source EN PDF p.18, block 117 -->

meas_weightは、一般的にタイル級の輝度の平均に使用される重量(ソフトウェア重量)と一致して、重み付きヒストグラム統計に必要な重量パラメータです

<!-- Source EN PDF p.18, block 118 -->

露出を設定するときは、実際の露出値と対応するレジスタ値を設定する必要があります。実際の露出値には、露出時間 (単位: 秒)、露出ゲイン (単位: 倍数)、DCG 状態 (0:LCG、1:HCG)、その他のアルゴリズム モジュールが含まれます。露出レジスタ値は、センサーとインターフェイスし、RK フォーマットとサードパーティ フォーマットをサポートするレジスタ値です。

<!-- Source EN PDF p.18, block 119 -->

露出レジスタ値を設定する場合、RK フォーマットとサードパーティ フォーマットがサポートされます。 RK フォーマットのレジスタ値は顧客が設定する必要はなく、実際の露出値に応じて内部で変換され、exp_i2c_params の bValid 値は false である必要があります。サードパーティ形式では、ユーザーが必要なレジスタ値と対応するアドレスを設定する必要があり、exp_i2c_params の bValid 値が true である必要があります。

<!-- Source EN PDF p.18, block 120 -->

囲みビューアプリケーションの場合、すべてのカメラが同じ露出値とハードウェア値を設定する必要がある場合は、rk_aiq_customeAe_results_tでパラメータを設定するだけです。次のポインターは空です。 囲いビューの各カメラが異なる露出やハードウェアを設定する必要がある場合は、結果の値を順番に設定する必要があります。次のポインターのメモリを割り当てて、次のカメラアルゴリズムの結果を表示します。 これにより、rk_aiq_customeAe_results_tとrk_aiq_customeAe_results_single_tのパラメータの違いが異なることに注意する必要があります。 以前の結果は、それぞれが異なるパラメータと異なるパラメータが異なるため、それぞれ異なるパラメータが異なるパラメータである必要があります。

<!-- Source EN PDF p.19, block 121 -->

映像のハードウェア統計データ型はAec_Stat_Res_tで、RKの露出情報データ型はRkAiqExpParamComb_tであり、RKの絞りパラメータデータ型はRkAiqIrisParamComb_tです。上記データ型の詳細については、Rockchip_Development_Guide_ISP30ドキュメントを参照してください。

<!-- Source EN PDF p.19, block 122 -->

### 2.2 AWBアルゴリズムの登録 {#22-awb-algorithm-registration}

<!-- Source EN PDF p.19, block 123 -->

RK AWB アルゴリズムは rk_aiq_uapi_customAWB_register の登録機能を実行し、ユーザーは ISP でカスタム AWB アルゴリズムを登録する登録関数を呼び出します。例えば AE アルゴリズムライブラリの登録に似ています。また、rk_aiq_uapi_customAWB_enable を通してカスタム AWB アルゴリズムが有効になっています。

<!-- Source EN PDF p.19, block 124 -->

注: 移植をスムーズに行うために、次の点を確認することをお勧めします。

<!-- Source EN PDF p.19, block 125 -->

(1)「Rockchip_Color_Optimization_Guide」の文書の次の内容,

<!-- Source EN PDF p.19, block 126 -->

(a) 「2 AWB/2.1 機能説明」セクションの内容とAWBフローチャートの内容

<!-- Source EN PDF p.19, block 127 -->

(b) 「2 AWB/2.2 主要パラメータ/ハードウェアの白点検出処理」のAWB白点検出フローチャート

<!-- Source EN PDF p.19, block 128 -->

(2) Rockchip_Development_Guide_ISP30の「統計/データ型/rk_aiq_isp_awb_stats2_v3x_t」セクション

<!-- Source EN PDF p.19, block 129 -->

#### 2.2.1 API {#221-api}

<!-- Source EN PDF p.19, block 130 -->

##### 2.2.1.1 rk_aiq_uapi_customAWB_register {#2211-rk_aiq_uapi_customawb_register}

<!-- Source EN PDF p.19, block 131 -->

【説明】 カスタムAWBアルゴリズムの登録。

<!-- Source EN PDF p.19, block 132 -->

【文法】

<!-- Source EN PDF p.19, block 133 -->

```text
XCamReturn
rk_aiq_uapi_customAWB_register(const rk_aiq_sys_ctx_t* ctx,
rk_aiq_customeAwb_cbs_t* cbs);
```

<!-- Source EN PDF p.19, block 134 -->

【パラメータ】

<!-- Source EN PDF p.19, block 135 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| CBS | ISPライブラリでカスタム AWB アルゴリズムで登録されたコールバック機能については、入力下にある rk_aiq_customeAwb_cbs_t 構造の説明を参照してください。 |  |

<!-- Source EN PDF p.19, block 136 -->

【戻り値】

<!-- Source EN PDF p.20, block 137 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.20, block 138 -->

【注意事項】

<!-- Source EN PDF p.20, block 139 -->

まずは、AIQ コンテキストポインタ ctx を初期化するために rk_aiq_uapi_sysctl_init を呼び出す必要があります。

<!-- Source EN PDF p.20, block 140 -->

【要件】

<!-- Source EN PDF p.20, block 141 -->

ヘッダファイル: rk_aiq_user_api_custom_awb.h

<!-- Source EN PDF p.20, block 142 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.20, block 143 -->

##### 2.2.1.2 rk_aiq_uapi_customAWB_enable {#2212-rk_aiq_uapi_customawb_enable}

<!-- Source EN PDF p.20, block 144 -->

【説明】 カスタムAWBアルゴリズムが有効になりました。

<!-- Source EN PDF p.20, block 145 -->

【文法】

<!-- Source EN PDF p.20, block 146 -->

```text
XCamReturn
rk_aiq_uapi_customAWB_enable(const rk_aiq_sys_ctx_t* ctx, bool enable);
```

<!-- Source EN PDF p.20, block 147 -->

【パラメータ】

<!-- Source EN PDF p.20, block 148 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| 有効にする | カスタム AWB は、スイッチ値を有効にします。true/false デフォルト: false | 入力 |

<!-- Source EN PDF p.20, block 149 -->

【戻り値】

<!-- Source EN PDF p.20, block 150 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.20, block 151 -->

【注意事項】

<!-- Source EN PDF p.20, block 152 -->

rk_aiq_uapi_customAWB_register がカスタム AWB アルゴリズム登録完了後、呼び出した。

<!-- Source EN PDF p.20, block 153 -->

【要件】

<!-- Source EN PDF p.20, block 154 -->

ヘッダファイル: rk_aiq_user_api_custom_awb.h

<!-- Source EN PDF p.20, block 155 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.21, block 156 -->

##### 2.2.1.3 rk_aiq_uapi_customAWB_unRegister {#2213-rk_aiq_uapi_customawb_unregister}

<!-- Source EN PDF p.21, block 157 -->

【説明】 カスタムAWBアルゴリズムのログアウト。

<!-- Source EN PDF p.21, block 158 -->

【文法】

<!-- Source EN PDF p.21, block 159 -->

```text
XCamReturn
rk_aiq_uapi_customAWB_unRegister(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.21, block 160 -->

【パラメータ】

<!-- Source EN PDF p.21, block 161 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.21, block 162 -->

【戻り値】

<!-- Source EN PDF p.21, block 163 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.21, block 164 -->

【注意事項】

<!-- Source EN PDF p.21, block 165 -->

rk_aiq_uapi_customAWB_register がカスタム AWB アルゴリズム登録完了後、呼び出した。

<!-- Source EN PDF p.21, block 166 -->

【要件】

<!-- Source EN PDF p.21, block 167 -->

ヘッダファイル: rk_aiq_user_api_custom_awb.h

<!-- Source EN PDF p.21, block 168 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.21, block 169 -->

#### 2.2.2 データ型 {#222-data-types}

<!-- Source EN PDF p.21, block 170 -->

##### 2.2.2.1 ISPライブラリに登録されたコールバック関数 {#2221-a-callback-function-registered-with-the-isp-library}

<!-- Source EN PDF p.21, block 171 -->

###### 2.2.2.1.1 rk_aiq_customeAwb_cbs_t {#22211-rk_aiq_customeawb_cbs_t}

<!-- Source EN PDF p.21, block 172 -->

【説明】 カスタムAWBアルゴリズムがISPライブラリに登録するコールバック関数を定義します。

<!-- Source EN PDF p.21, block 173 -->

【定義】

<!-- Source EN PDF p.22, block 174 -->

```text
typedef struct rk_aiq_customeAwb_cbs_s
{
    int32_t (*pfn_awb_init)(void* ctx);
    int32_t (*pfn_awb_run)(void* ctx, const rk_aiq_customAwb_stats_t* pstAwbInfo,
rk_aiq_customeAwb_results_t* pstAwbResult);
    int32_t (*pfn_awb_run)(void* ctx, uint32_t u32Cmd, void *pValue);
    int32_t (*pfn_awb_exit)(void* ctx);
} rk_aiq_customeAwb_cbs_t;
```

<!-- Source EN PDF p.22, block 175 -->

【メンバー】

<!-- Source EN PDF p.22, block 176 -->

| メンバー名 | 説明 |
|---|---|
| pfn_awb_init | 初期化後、AwbDemoPrepare関数で最初の初期化が呼び出されます。 |
| pfn_awb_ctrl | カスタム AWB の内部状態を制御するコールバック関数ポインタは現在サポートされていません。 |
| pfn_awb_run | コールバック機能ポインターrk_aiq_customAwb_stats_tとrk_aiq_customeAwb_results_tの手順は、カスタムAWBを実行します。 pstAwbResult=nullptrが初期化として表される場合、pstAwbResultを初期化で設定するために使われます。そうしないと、pstAwbResultを計算する機能が、pstAwbInfoに基づいて実装する必要があります。 囲みのビューモードであり、すべてのカメラ設定パラメータが同じである場合は、上記のように実装することができます。そうしないと、pstAwbResult- >next(最初のカメラに応答)、pstAwbResult->next->next->(第二のカメラへの応答)、およびすべてのカメラ(注:pstAwbResultは0番目のカメラの設定に対応します)。 |
| pfn_awb_exit | リクエストされたメモリなどは、AwbDemoDestroyCtx が呼び出されます。 |

<!-- Source EN PDF p.22, block 177 -->

【注意事項】

<!-- Source EN PDF p.22, block 178 -->

ユーザーは、カスタム AWB ライブラリに上記のコールバック関数を実装する必要があります。

<!-- Source EN PDF p.22, block 179 -->

pfn_awb_runは、custom_awb_run関数で擬似コードを実装し、third_party_awb_algo.cpp に参照できる機能

<!-- Source EN PDF p.22, block 180 -->

##### 2.2.2.2 統計 {#2222-statistics}

<!-- Source EN PDF p.22, block 181 -->

###### 2.2.2.2.1 rk_aiq_customAwb_stats_t {#22221-rk_aiq_customawb_stats_t}

<!-- Source EN PDF p.22, block 182 -->

【説明】 カスタム AWB アルゴリズムによって取得されるホワイト バランスのハードウェア統計を定義します。

<!-- Source EN PDF p.22, block 183 -->

【定義】

<!-- Source EN PDF p.23, block 184 -->

```text
typedef struct rk_aiq_customAwb_stats_s
{
    rk_aiq_awb_stat_wp_res_light_v201_t light[RK_AIQ_AWB_MAX_WHITEREGIONS_NUM];
    int WpNo2[RK_AIQ_AWB_MAX_WHITEREGIONS_NUM];
    rk_aiq_awb_stat_blk_res_v201_t blockResult[RK_AIQ_AWB_GRID_NUM_TOTAL];
    rk_aiq_awb_stat_wp_res_light_v201_t multiwindowLightResult[4];
    rk_aiq_awb_stat_wp_res_v201_t
excWpRangeResult[RK_AIQ_AWB_STAT_WP_RANGE_NUM_V201];
    unsigned int WpNoHist[RK_AIQ_AWB_WP_HIST_BIN_NUM];
    struct rk_aiq_customAwb_stats_s* next;
} rk_aiq_customAwb_stats_t;
```

<!-- Source EN PDF p.23, block 185 -->

【メンバー】

<!-- Source EN PDF p.23, block 186 -->

| メンバー名 | 説明 |
|---|---|
| 照明 | 主要なウィンドウの下の異なる光源のための白いポイント統計, RK_AIQ_AWB_MAX_WHITEREGIONS_NUM 光源まで. |
| ウィップNo2 | XYドメインとUVドメインの交差点の白点数、小数点の無いメインウィンドウ内の異なる光源下にあるUVドメイン。 |
| blockResult | 各ブロックのRGB蓄積イメージは、15x15(RK_AIQ_AWB_GRID_NUM_TOTAL)ブロックの合計で均等にチルトされます。 |
| multiwindowLightResult | 複数のサブウィンドウ内の異なる光源下にあるホワイトポイントの統計(最初の4つの光源のみが記録され、すべての光源は時間分割多重化方式で記録することができます)、4つのサブウィンドウまで。 |
| excWpRangeResult | excludeWpRange領域(excludeWpRangeの4地域のみ)に落ちる点の統計量は、4地域まで記録されます。 |
| ウィップノヒスト | 白いポイントのヒストグラム、小数の場所の白点/箱の白点がカウントされるかどうかは、登録xyRangeTypeForWpHistによって決定されます。 |
| 次へ | 囲みのビューマルチカメラアプリケーションでのみ、次のカメラのホワイトバランスハードウェア統計にポインタポイントを付与します。 |

<!-- Source EN PDF p.23, block 187 -->

【注意事項】

<!-- Source EN PDF p.23, block 188 -->

各メンバーの詳細は、構造メンバーのRockchip_Development_Guide_ISP30 rk_aiq_isp_awb_stats2_v3x_t定義の「統計/データ型」セクションを参照してください。

<!-- Source EN PDF p.24, block 189 -->

##### 2.2.2.3 操作の結果 {#2223-the-result-of-the-operation}

<!-- Source EN PDF p.24, block 190 -->

###### 2.2.2.3.1 rk_aiq_customeAwb_results_t {#22231-rk_aiq_customeawb_results_t}

<!-- Source EN PDF p.24, block 191 -->

【説明】 カスタムAWBアルゴリズムの設定パラメータと計算結果を定義します。

<!-- Source EN PDF p.24, block 192 -->

【定義】

<!-- Source EN PDF p.24, block 193 -->

```text
typedef struct rk_aiq_customeAwb_results_s
{
    bool IsConverged; true: converged; false: not converged
    rk_aiq_wb_gain_t awb_gain_algo;
    float awb_smooth_factor;
    rk_aiq_customAwb_hw_cfg_t awbHwConfig;
    rk_aiq_customeAwb_single_results_t *next;//defalut vaue is nullptr,which means all cameras with the same cfg;
} rk_aiq_customeAwb_results_t;
```

<!-- Source EN PDF p.24, block 194 -->

【メンバー】

<!-- Source EN PDF p.25, block 195 -->

| メンバー名 | 説明 |
|---|---|
| 収束しています | 現在の AWBgain のコンバージかどうかを特徴付けます。真のコンバージド、偽のコンバージド、デフォルト値: false; を設定する必要があります。 |
| awb_gain_algo | デフォルト値:{1.0, 1.0, 1.0}, 白いバランス補正なし; 設定する必要があります。 |
| awb_smooth_factor | CCM と LSC に提供されるインターフレームのスムース・ファクター。現在のフレームの大きい値と小さめの重みが付きます。値範囲: [0,1]; デフォルト値: 0.5; は、設定されていないままにすることができます。 |
| awbHwConfig | カスタム AWB アルゴリズムのハードウェア構成パラメータ。ほとんどのパラメーターとモジュール関連のパラメーターは正しく設定され、他のパラメーターはデフォルト値で設定されています。更新できません。詳細は、以下の rk_aiq_customAwb_hw_cfg_t 構造の説明を参照してください。 |
| 次へ | 周囲の見えない視認を心配する必要はありません。 複数のカメラが同じアルゴリズムの結果を設定する必要がある場合は、ポインタは空でなければなりません。そしてすべてのカメラは、rk_aiq_customeAwb_results_tのアルゴリズム結果を最終結果に使用しています。複数のカメラが異なるrk_aiq_customeAwb_single_results_tメンバーの結果をセットする必要がある場合は、次のポインタメモリに適用する必要があります。次のカメラのrk_aiq_customeAwb_single_results_t結果を追加します。次に、次のカメラに対応するメンバー値は、rk_aiq_customeAwb_results_tのメンバーの値に置き換えられます。 rk_aiq_customeAwb_single_results_tの定義は以下に記述されます。 |

<!-- Source EN PDF p.25, block 196 -->

###### 2.2.2.3.2 rk_aiq_customeAwb_single_results_t {#22232-rk_aiq_customeawb_single_results_t}

<!-- Source EN PDF p.25, block 197 -->

【説明】 カスタムAWBアルゴリズムのサラウンドビューモードで各カメラの設定パラメータと計算結果を定義し、非サラウンドビューを気にする必要はありません

<!-- Source EN PDF p.25, block 198 -->

【定義】

<!-- Source EN PDF p.25, block 199 -->

```text
typedef struct rk_aiq_customeAwb_single_results_s
{
    rk_aiq_wb_gain_t awb_gain_algo;//for each camera
    rk_aiq_customAwb_single_hw_cfg_t awbHwConfig;//for each camera
    struct rk_aiq_customeAwb_single_results_s *next;
} rk_aiq_customeAwb_single_results_t;
```

<!-- Source EN PDF p.25, block 200 -->

【メンバー】

<!-- Source EN PDF p.26, block 201 -->

| メンバー名 | 説明 |
|---|---|
| awb_gain_algo | awb_gain_algo の会員が同じ rk_aiq_customeAwb_results_s で意味する |
| awbHwConfig | このstructメンバーは、rk_aiq_customeAwb_results_sのawbHwConfigのstructに同じ名前を持つメンバーと同じ意味を持っています |
| 次へ | 同じrk_aiq_customeAwb_results_sの次のメンバーの意味が無用 |

<!-- Source EN PDF p.26, block 202 -->

###### 2.2.2.3.3 rk_aiq_wb_gain_t {#22233-rk_aiq_wb_gain_t}

<!-- Source EN PDF p.26, block 203 -->

Rockchip_Development_Guide_ISP32 "AWB/Function-Level API/Data Type" セクション rk_aiq_wb_gain_t の Struct 定義を参照してください。

<!-- Source EN PDF p.26, block 204 -->

###### 2.2.2.3.4 rk_aiq_customAwb_hw_cfg_t {#22234-rk_aiq_customawb_hw_cfg_t}

<!-- Source EN PDF p.26, block 205 -->

【説明】 カスタムAWBアルゴリズム、メインウィンドウのマルチウィンドウ構成、統計フレーム選択などのハードウェア構成パラメータを定義します。

<!-- Source EN PDF p.26, block 206 -->

【定義】

<!-- Source EN PDF p.26, block 207 -->

```text
typedef struct rk_aiq_customAwb_hw_cfg_s {
    bool awbEnable;
    bool lscBypEnable;
    uint8_t frameChoose;
    unsigned short windowSet[4];
    unsigned char lightNum;
    unsigned short maxR;
    unsigned short minR;
    unsigned short maxG;
    unsigned short minG;
    unsigned short maxB;
    unsigned short minB;
    unsigned short maxY;
    unsigned short minY;
    bool uvDetectionEnable;
    rk_aiq_awb_uv_range_para_t uvRange_param[RK_AIQ_AWB_MAX_WHITEREGIONS_NUM];
    bool xyDetectionEnable;
    rk_aiq_rgb2xy_para_t rgb2xy_param;
    rk_aiq_awb_xy_range_para_t xyRange_param[RK_AIQ_AWB_MAX_WHITEREGIONS_NUM];
    bool threeDyuvEnable;
    unsigned short threeDyuvIllu[RK_AIQ_AWB_YUV_LS_PARA_NUM];
    short icrgb2RYuv_matrix[12];
    rk_aiq_awb_rt3dyuv_range_para_t
ic3Dyuv2Range_param[RK_AIQ_AWB_YUV_LS_PARA_NUM];
    bool multiwindow_en;
    unsigned short multiwindow[RK_AIQ_AWB_MULTIWINDOW_NUM_V201][4];
} rk_aiq_customAwb_hw_cfg_t;
```

<!-- Source EN PDF p.26, block 208 -->

【メンバー】

<!-- Source EN PDF p.27, block 209 -->

| メンバー名 | 説明 |
|---|---|
| awbEnable | AWB の統計は、スイッチを有効にします。true が有効になっています。false が有効ではありません。デフォルト値: true。 |
| lscBypEnable | LSCバイパスは、AWB統計経路の切り替えを可能にします。真に有効(LCCなし)、誤って有効に(LCS経由)、デフォルト値:false。 |
| frameChoose | AWB ハードウェアの統計量は、それぞれ、ショート、中、および長いフレームを意味し、{0,1,2} の値範囲で選択でき、デフォルト値は線形モードの 0 で、広いダイナミックレンジモードの 1 です。 |
| windowSet | AWB統計メインウィンドウ構成;windowSet=[h_offset,v_offset,h_size,v_size]、h:水平、v:垂直;値範囲:[0x0, 0xfff]; h_size * v_sizeは5120*2880未満でなければなりません;デフォルト値:{0, 0, RawWidth, RawHeight}, フルウィンドウ, あなたは窓を変更しない場合は、設定は必要ありません。 |
| lightNum | カウントされる光源の数、値範囲: [0, 7]、デフォルト値: 7. 校正時に使用した光源の数に応じて構成され、校正ツールが出力されます。 |
| maxR | RGB ドメインがホワイトポイント情報をカウントすると、白点検出で検出された R チャネルの上限値;値範囲: [0x0, 0xff]; デフォルト値: 230. |
| minR | RGB ドメインがホワイトポイント情報をカウントすると、白いポイント検出のための R チャネルの低い制限;値範囲: [0x0, 0xff]; デフォルト値: 3. |
| maxG | RGB ドメインがホワイトポイント情報をカウントすると、白点で検出された G チャネルの上限値;値範囲: [0x0, 0xff]; デフォルト値: 230. |
| minG | RGB ドメインがホワイトポイント情報をカウントすると、ホワイトポイント検出の G チャネルの低限度;値範囲: [0x0, 0xff]; デフォルト値: 3. |
| maxB | RGB ドメインがホワイトポイント情報をカウントすると、白点検出の B チャンネルの上限値;値範囲: [0x0, 0xff]; デフォルト値: 230. |
| minB | RGB ドメインがホワイトポイント情報をカウントすると、白点検出の B チャネルの低限度;値範囲: [0x0, 0xff]; デフォルト値: 3. |
| maxY | RGB ドメインがホワイトポイント情報をカウントすると、ホワイトポイントで検出された Y チャンネルの上限値;値範囲: [0x0, 0xff]; デフォルト値: 230. |
| minY | RGB ドメインがホワイトポイント情報をカウントすると、ホワイトポイント検出の Y チャンネルの最小限値が下限されます。値範囲: [0x0, 0xff]; デフォルト値: 3. |
| uvDetectionEnable | UV ドメインの白いポイント検出機能により、スイッチが有効化(UV ドメインの白色点範囲内をホワイトポイント)、false が有効化されていない(すべてのポイントはホワイトポイント)、デフォルト値:true です。 |
| uvRange_param | UV ドメインの量子エリア制限パラメータは最大 7 個の光源をサポートし、モジュール関連のパラメーターは、uvDetectionEnable が ture に設定されているとき正しく構成されなければなりません。また、未指定のパラメータは校正ツールによって取得でき、以下の rk_aiq_awb_uv_range_para_t 構造の説明を参照してください。 |
| xyDetectionEnable | XY ドメインのホワイトポイント検出機能により、スイッチが有効化(XY ドメインのホワイトポイント間隔内のポイントは白色点)、false が有効化されていない(全ての頂点は白点)、デフォルト値:true です。 |
| rgb2xy_param | ドメインからXYドメイン変換パラメータ、モジュール関連、xyDetectionEnableが真の場合、正しく設定されなければならず、校正ツールから入手できる未指定のパラメータは、以下のrk_aiq_rgb2xy_para_t structの説明で記述されています。 |
| xyRange_param | XYドメインの量子的ホワイトドット領域の制限パラメータは最大7光源をサポートしており、xyDetectionEnableが真の場合にモジュールを正しく構成しなければなりません。非指定のパラメーターは校正ツールによって取得できます。以下のrk_aiq_awb_xy_range_para_t構造の説明を参照してください。 |
| threeDyuvEnable | YUV ドメイン白色点検出有効スイッチ、true 有効、false 無効、デフォルト値: true。 |
| threeDyuvIllu | 値範囲は [0, 7], 7 で YUV の白い点検出が無効化されていることを示します (全てのポイントは白点)、その他の数値は、対応する光源が有効になっていることを示します。デフォルト値は {7, 7, 7} です。 |
| icrgb2RYuv_matrix | YUV ドメイン回転行列パラメータに RGB ドメイン; モジュールに関連して、threeDyuvEnable と turethreeDyuvIllu が正しく構成されていない場合、それは正しく設定されなければならない;値範囲: 最後の列 [-2^12,2^12-1]、 [-2^9,2^9-1] の残りの部分は、固定ポイントなしで校正ツールによって取得することができます。 |
| ic3Dyuv2Range_param | YUV ドメインの白色点制限パラメータ、モジュールに関連する、threeDyuvEnable と turethreeDyuvIllu が 7 でないときは、正しく構成されなければならない、未指定のパラメーターはインデックス作成ツールで取得できる、詳細は rk_aiq_awb_rt3dyuv_range_para_t 構造の説明を参照してください。 |
| multiwindow_en | AWB のマルチウィンドウ統計は、スイッチを有効にします。true が有効になっています。false が有効ではありません。デフォルト値: false です。 |
| マルチウィンドウ | AWBマルチウィンドウ構成、最大4つのウィンドウ、マルチウィンドウ[i] = [h_offset、v_offset、h_size、v_size]、h:水平、v:垂直;値範囲: [0x0, 0xfff]。 |
| excludeWpRange | 点数が7つまで、または白色でない点間隔はUVまたはXYドメインで設定できます。そのうち、最初の4は、モジュールに関連する追加の白色点間隔で設定できます。 構造の説明 rk_aiq_awb_exc_range_v201_t を次見て下さい |
| wpDiffWeiEnable | 白いポイントの明るさの調整構成はスイッチ、true を可能にし、偽りが有効になっておらず、デフォルト値は false です。 |
| wpDiffwei_y | 白いポイントの発光ヒストグラムの輝度間隔は合計9エンドポイントを持ち、値範囲:[0x0, 0xff]。 wpDiffwei_y 隣接する間隔は2の力でなければなりません。 |
| wpDiffwei_w | wpDiffwei_y 各頂点の重み、値範囲:[0, 31]、5小数点、デフォルト値:31。 |
| xyRangeTypeForWpHist | 白いポイントの明るさのヒストグラムの統計が大きい箱か中間箱にあるかどうか選択して下さい、価値範囲はRK_AIQ_AWB_XY_TYPE_NORMAL_V201かRK_AIQ_AWB_XY_TYPE_BIG_V201です、中間箱および大きい箱がそれぞれ選ばれ、デフォルト値はRK_AIQ_AWB_XY_TYPE_NORMAL_V201です。 |
| blkWeightEn | ブロック重み設定有効スイッチ。rue は有効、false は無効。デフォルト値: false。 |
| blkWeight | ブロック重量:値範囲:[0,63]、6小数点。 |
| blkMeasureMode | ブロック内のホワイトポイントまたはすべてのポイントがカウントされているかを選択し、値範囲はRK_AIQ_AWB_BLK_STAT_MODE_ALL_V201またはRK_AIQ_AWB_BLK_STAT_MODE_REALWP_V201で、ブロック内のすべてのポイントとブロック内のホワイトポイントのみが統計に参加し、デフォルト値はRK_AIQ_AWB_BLK_STAT_MODE_ALL_V201です。 |
| xyRangeTypeForBlkStatistics | ブロックの白い点が大きいか中型であるかどうかを選ぶのに使用されています(この構成はblkMeasureModeがRK_AIQ_AWB_BLK_STAT_MODE_REALWP_V201)、および値範囲はそれぞれNormalおよび大きいを表すRK_AIQ_AWB_XY_TYPE_NORMAL_V201またはRK_AIQ_AWB_XY_TYPE_BIG_V201です。デフォルト:RK_AIQ_AWB_XY_TYPE_NORMAL_V201。 |
| illIdxForBlkStatistics | 統計情報を選択するには、光源が使用されるホワイトポイント(この設定はblkMeasureModeがRK_AIQ_AWB_BLK_STAT_MODE_REALWP_V201)が次の値で使用できるときにのみ意味します。{RK_AIQ_AWB_BLK_STAT_REALWP_ILL0、RK_AIQ_AWB_BLK_STAT_REALWP_ILL1、RK_AIQ_AWB_BLK_STAT_REALWP_ILL2、RK_AIQ_AWB_BLK_STAT_REALWP_ILL3、RK_AIQ_AWB_BLK_STAT_REALWP_ILL4、RK_AIQ_AWB_BLK_STAT_REALWP_ILL5、RK_AIQ_AWB_BLK_STAT_REALWP_ILL6、RK_AIQ_AWB_BLK_STAT_REALWP_ALL}; |

<!-- Source EN PDF p.29, block 212 -->

【注意事項】

<!-- Source EN PDF p.29, block 213 -->

黒でマークされたパラメータはデフォルト値で設定できることに注意してください。

<!-- Source EN PDF p.29, block 214 -->

これらのパラメータの詳細な理解については、Rockchip_Color_Optimization_Guideドキュメントの次のを参照してください。

<!-- Source EN PDF p.29, block 215 -->

(a) 「2 AWB/2.1 機能説明」セクションの内容とAWBフローチャートの内容

<!-- Source EN PDF p.29, block 216 -->

(b) 「2 AWB/2.2 主要パラメータ/ハードウェアの白点検出処理」のAWB白点検出フローチャート

<!-- Source EN PDF p.29, block 217 -->

###### 2.2.2.3.5 rk_aiq_customAwb_hw_cfg_t {#22235-rk_aiq_customawb_hw_cfg_t}

<!-- Source EN PDF p.29, block 218 -->

【説明】 サラウンドビューモードでは各CAMEAの差別化されたハードウェア構成を定義し、非サラウンドビューを気にする必要はありません

<!-- Source EN PDF p.29, block 219 -->

【定義】

<!-- Source EN PDF p.29, block 220 -->

```text
typedef struct rk_aiq_customAwb_single_hw_cfg_t {
    unsigned short windowSet[4];
    bool multiwindow_en;
    unsigned short multiwindow[RK_AIQ_AWB_MULTIWINDOW_NUM_V201][4];
    bool blkWeightEnable;
    unsigned char blkWeight[RK_AIQ_AWB_GRID_NUM_TOTAL];
} rk_aiq_customAwb_single_hw_cfg_t;
```

<!-- Source EN PDF p.29, block 221 -->

【メンバー】

<!-- Source EN PDF p.29, block 222 -->

| メンバー名 | 説明 |
|---|---|
| windowSet | windowSetの同じrk_aiq_customAwb_hw_cfg_tの意味 |
| multiwindow_en | multiwindow_en は同じ rk_aiq_customAwb_hw_cfg_t で意味します |
| マルチウィンドウ | 同じrk_aiq_customAwb_hw_cfg_tのマルチウィンドウの意味 |
| blkWeightEnable | Tongke_Ike_Kustomab_Hall_Cob_T-Bulkwertnabulの意味 |
| blkWeight | ブルクウェイトの意味でTongke_Ike_Coustomab_Hall_Cove_Tur |

<!-- Source EN PDF p.30, block 223 -->

###### 2.2.2.3.6 rk_aiq_awb_uv_range_para_t {#22236-rk_aiq_awb_uv_range_para_t}

<!-- Source EN PDF p.30, block 224 -->

【図解】カスタムAWBアルゴリズムのUVドメインクワッドホワイトスポット領域制限パラメータを定義します

<!-- Source EN PDF p.30, block 225 -->

![英語版のソースからの技術図、PDF p.30](/docs/rockchip-isp30-3a/assets/en-p30-figure1.webp)

*英語ソースの技術図、PDF p.30.*

<!-- Source EN PDF p.30, block 226 -->

【定義】

<!-- Source EN PDF p.30, block 227 -->

```text
typedef struct rk_aiq_awb_uv_range_para_s {
    unsigned short pu_region[5];
    unsigned short pv_region[5];
    int slope_inv[4];
} rk_aiq_awb_uv_range_para_t;
```

<!-- Source EN PDF p.30, block 228 -->

【メンバー】

<!-- Source EN PDF p.30, block 229 -->

| メンバー名 | 説明 |
|---|---|
| pu_region | Uは、UVドメインの白い点領域の座標を閉じたループを形成します。([u0, u1,u2, u3, u0])、値範囲は[0x0, 0x1ff]で、1つの小数点で、 |
| pv_region | UV領域の白いスポット領域のV座標は、[v0, v1, v2, v3, v0]などのクローズドループを形成し、値範囲は[0x0, 0x1ff]で、1つの小数点の場所にいます。 |
| slope_inv | 紫外線領域の白いスポット領域の4つの側面の往復斜面を10小数点に取ることができます。 |

<!-- Source EN PDF p.30, block 230 -->

【注意事項】

<!-- Source EN PDF p.30, block 231 -->

校正ツールで得られるRockchip_Color_Optimization_Guide_ISP30のAWB/UVドメインホワイトポイントディテクタセクションに基づいて固定ポイントまたは変換されたパラメータ

<!-- Source EN PDF p.30, block 232 -->

モジュールでは、 ture が正しいとき uvDetectionEnable を正しく設定する必要があります。

<!-- Source EN PDF p.30, block 233 -->

###### 2.2.2.3.7 rk_aiq_rgb2xy_para_t {#22237-rk_aiq_rgb2xy_para_t}

<!-- Source EN PDF p.30, block 234 -->

【図解】カスタムAWBアルゴリズムのRGBドメインからXYドメインへの変換パラメータを定義します。

<!-- Source EN PDF p.30, block 235 -->

【定義】

<!-- Source EN PDF p.31, block 236 -->

```text
typedef struct rk_aiq_rgb2xy_para_s {
    unsigned short pseudoLuminanceWeight[3];
    short rotationMat[9];
} rk_aiq_rgb2xy_para_t;
```

<!-- Source EN PDF p.31, block 237 -->

【メンバー】

<!-- Source EN PDF p.31, block 238 -->

| メンバー名 | 説明 |
|---|---|
| pseudoLuminanceWeight | XY ドメイン変換パラメータへの RGB ドメイン: [0, 2^12-1], 12 の小数点. |
| rotationMat | XYドメイン変換パラメータへのRGBドメイン:[-2^14, 2^14-1]、12小数点。 |

<!-- Source EN PDF p.31, block 239 -->

【注意事項】

<!-- Source EN PDF p.31, block 240 -->

Rockchip_Color_Optimization_Guide_ISP30「AWB/RGB2XY」セクションに基づいて、パラメータは固定され、パラメータは校正ツールによって取得されます

<!-- Source EN PDF p.31, block 241 -->

モジュールに関連して、xyDetectionEnableがtureに設定されると、正しく設定する必要があります

<!-- Source EN PDF p.31, block 242 -->

###### 2.2.2.3.8 rk_aiq_awb_xy_range_para_t {#22238-rk_aiq_awb_xy_range_para_t}

<!-- Source EN PDF p.31, block 243 -->

【図解】 カスタムAWBアルゴリズムのXY領域四角形白点領域制限パラメータを定義します。

<!-- Source EN PDF p.31, block 244 -->

![英語版のソースからの技術図、PDF p.31](/docs/rockchip-isp30-3a/assets/en-p31-figure1.webp)

*英語ソースの技術図、PDF p.31.*

<!-- Source EN PDF p.31, block 245 -->

【定義】

<!-- Source EN PDF p.31, block 246 -->

```text
typedef struct rk_aiq_awb_xy_range_para_s {
    int NorrangeX[2];
    int NorrangeY[2];
    int SperangeX[2];
    int SperangeY[2];
    int SmalrangeX[2];
    int SmalrangeY[2];
} rk_aiq_awb_xy_range_para_t;
```

<!-- Source EN PDF p.31, block 247 -->

【メンバー】

<!-- Source EN PDF p.32, block 248 -->

| メンバー名 | 説明 |
|---|---|
| ノルレンジX | XYフィールド[x0,x1]の白いドット間隔の水平スタートと終端座標、値範囲:[-2^13, 2^13-1]、10小数点。 |
| ノルレンジ | XYフィールド[y0,y1]の白色ドット間隔の垂直スタートと終端座標、値範囲:[-2^13, 2^13-1]、10小数点。 |
| エスペリレンジX | XYドメインの白色ドット間隔の水平スタートと終端座標は[x0,x1]で、10小数点の[-2^13, 2^13-1]です。 |
| アレンジ | XYドメインの白色ドット間隔の垂直方向の開始と終点は[y0,y1]で、10小数点の[-2^13, 2^13-1]です。 |
| シュマルレンジX | XYフィールドボックスの白色ドット間隔の水平スタートと終端座標は、現在のバージョンではサポートされていないため、10個の小数点で値範囲は[-2^13, 2^13-1]です。 |
| シュマルレンジ | XYフィールドボックスの白色ドット間隔の垂直開始と終端座標は、現在のバージョンではサポートされていないため、10個の小数点で値範囲は[-2^13, 2^13-1]です。 |

<!-- Source EN PDF p.32, block 249 -->

【注意事項】

<!-- Source EN PDF p.32, block 250 -->

校正ツールで得られるRockchip_Color_Optimization_Guide_ISP30の「AWB/XYドメインホワイトポイントディテクタ」セクションの固定点パラメータに基づく。

<!-- Source EN PDF p.32, block 251 -->

モジュールに関連して、xyDetectionEnable が ture に設定されると、正しく設定する必要があります。

<!-- Source EN PDF p.32, block 252 -->

###### 2.2.2.3.9 rk_aiq_awb_rt3dyuv_range_para_t {#22239-rk_aiq_awb_rt3dyuv_range_para_t}

<!-- Source EN PDF p.32, block 253 -->

【図解】カスタムAWBアルゴリズムのYUVドメイン白色点制限パラメータを定義します。

<!-- Source EN PDF p.32, block 254 -->

【定義】

<!-- Source EN PDF p.32, block 255 -->

```text
typedef struct rk_aiq_awb_rt3dyuv_range_para_s {
    unsigned char thcurve_u[6];
    unsigned short thcure_th[6];
    unsigned short lineP1[3];
    short vP1P2[3];
    unsigned char disP1P2;
} rk_aiq_awb_rt3dyuv_range_para_t;
```

<!-- Source EN PDF p.32, block 256 -->

【メンバー】

<!-- Source EN PDF p.33, block 257 -->

| メンバー名 | 説明 |
|---|---|
| thcurve_u | 正式な行の u-component u-th; 値範囲: [0x0, 0xff]; 注意: 2 つの隣接する u コンポーネントの違いで 2 の電力を満たす必要があります。 |
| thcure_th | 部分的に行っている u-th の 3 番目のコンポーネント。値範囲: [0x0, 0xfff], 4 個の小数点;注記: 部分的に行っている u-th は単調に増分される必要があります。 |
| lineP1 | YUVドメイン内のp1ポイントの座標、理論的白点(y',u0,v0)に必要なパラメータを計算します。各コンポーネントの値は[0x0, 0xfff], 4小数点です。 |
| vP1P2 | 理論的な白いポイント(y'、u0、v0)、YUVドメインのp1からp2までのベクトルに必要なパラメータを計算します。各コンポーネントの値は[-2^12、2^12-1]、4小数点です。 |
| disP1P2 | p1とp2のEuclidean距離は2^disP1P2です。値範囲:[0,5]。 |

<!-- Source EN PDF p.33, block 258 -->

【注意事項】

<!-- Source EN PDF p.33, block 259 -->

![英語版のソースからの技術図、PDF p.33](/docs/rockchip-isp30-3a/assets/en-p33-figure1.webp)

*英語ソースの技術図、PDF p.33.*

<!-- Source EN PDF p.33, block 260 -->

校正ツールで得られるRockchip_Color_Optimization_Guide_ISP30「AWB/YUVドメインホワイトポイントディテクタ」セクションの固定点または変換パラメータに基づいて、

<!-- Source EN PDF p.33, block 261 -->

モジュールに関連して、threeDyuvEnable が ture に設定され、threeDyuvIllu は 7 に設定されていない場合は正しく設定する必要があります。

<!-- Source EN PDF p.33, block 262 -->

###### 2.2.2.3.10 rk_aiq_awb_exc_range_v201_t {#222310-rk_aiq_awb_exc_range_v201_t}

<!-- Source EN PDF p.33, block 263 -->

【図解】カスタムAWBアルゴリズムのUVまたはXYドメインの白色点除外/追加領域制限パラメータを定義します。

<!-- Source EN PDF p.33, block 264 -->

【定義】

<!-- Source EN PDF p.34, block 265 -->

```text
typedef struct rk_aiq_awb_exc_range_v201_s {
    rk_aiq_awb_exc_range_domain_t domain;
    bool excludeEnable[RK_AIQ_AWB_XY_TYPE_MAX_V201];
    bool measureEnable;
    int xu[2];
    int yv[2];
} rk_aiq_awb_exc_range_v201_t;
```

<!-- Source EN PDF p.34, block 266 -->

【メンバー】

<!-- Source EN PDF p.34, block 267 -->

| メンバー名 | 説明 |
|---|---|
| rk_aiq_awb_exc_range_domain_t | XYドメインまたはUVおよび選択の白色点間隔の除外/加算を制御します。 有効な値:RK_AIQ_AWB_EXC_RANGE_DOMAIN_UVまたはRK_AIQ_AWB_EXC_RANGE_DOMAIN_XY、UVおよびXYドメインを表す、それぞれ。 |
| excludeEnable | 除外領域は、スイッチを有効にします。true が有効になっています。false が有効ではありません。デフォルト値: true。 |
| measureEnable | 除外/追加領域のRGain BGainチャンネルの合計がカウントされているかどうか。真のカウント、偽は;デフォルト値:false。 |
| サインイン | 水平方向の開始とUVまたはXYドメイン白色点除外/追加領域、xu = {x0,x1}の終了座標;値範囲: -2^13、2^13-1。 |
| ユヴ | 垂直方向の開始とUVまたはXYドメイン白色点除外/追加領域、yv = {y0、y1}の終了座標;値範囲: -2^13、2^13-1。 |

<!-- Source EN PDF p.34, block 268 -->

【注意事項】

<!-- Source EN PDF p.34, block 269 -->

最大7つのウィンドウを設定できますが、最初の4 measureEnableのみを真に設定できます。

<!-- Source EN PDF p.34, block 270 -->

### 2.3 ユーザーAFアルゴリズムの開発 {#23-develop-user-af-algorithms}

<!-- Source EN PDF p.34, block 271 -->

RK AFアルゴリズムライブラリを使用しない場合は、3A統計値に基づいてAFアルゴリズムを開発し、ズームフォーカスなどの機能を実現できます。

<!-- Source EN PDF p.34, block 272 -->

ユーザーが AF アルゴリズムを実装すると、

<!-- Source EN PDF p.34, block 273 -->

1\. まず、rk_aiq_user_api2_af_SetAttrib を呼び出してAF 統計を設定します。

<!-- Source EN PDF p.34, block 274 -->

2\. 第二に、rk_aiq_uapi_sysctl_get3AStatsBlkを使用してブロックAPIである3A統計値を取得し、3A統計値が生成されるとすぐに返されます。

<!-- Source EN PDF p.35, block 275 -->

3\。その後、ユーザー AF アルゴリズムは 3A 統計値に従って関連する計算を実行し、ズーム モーターとフォーカス モーターを駆動して移動します。

<!-- Source EN PDF p.35, block 276 -->

4\。 最後に、取得した3A統計値のrk_aiq_uapi_sysctl_release3AStatsRefリリースを呼び出す必要があります。

<!-- Source EN PDF p.35, block 277 -->

アルゴリズムの全体的なフローを次の図に示します。

<!-- Source EN PDF p.35, block 278 -->

![英語版のソースからの技術図、PDF p.35](/docs/rockchip-isp30-3a/assets/en-p35-figure1.webp)

*英語ソースの技術図、PDF p.35.*

<!-- Source EN PDF p.35, block 279 -->

#### 2.3.1 AF統計モジュール {#231-af-statistics-module}

<!-- Source EN PDF p.35, block 280 -->

![英語版のソースからの技術図、PDF p.35](/docs/rockchip-isp30-3a/assets/en-p35-figure2.webp)

*英語ソースの技術図、PDF p.35.*

<!-- Source EN PDF p.35, block 281 -->

センサーが HDR 画像を入力する場合、AF モジュールは、HDR 短期/中期/長時間露光の出力画像、または HDR 合成画像のデータを AF 統計の入力データとして選択できます。

<!-- Source EN PDF p.35, block 282 -->

センサーがノーマル画像を入力する場合、AF モジュールはセンサーの入力画像またはディベイヤー画像を AF 統計の入力データとして選択できます。

<!-- Source EN PDF p.35, block 283 -->

メインウィンドウ A と独立ウィンドウ B の合計 2 つのウィンドウがサポートされています。

<!-- Source EN PDF p.35, block 284 -->

メインウィンドウ A には 15\*15 のサブウィンドウが含まれており、V1/V2/H1/H2 の 4 つのフィルターで構成でき、V1/V2/H1/H2 の 4 つの FV 値、輝度値、およびハイライト統計値を出力します。

<!-- Source EN PDF p.35, block 285 -->

独立ウィンドウBは固定演算子を用いてFV値を計算し、FV値、輝度値、ハイライト統計値を出力できます。

<!-- Source EN PDF p.36, block 286 -->

#### 2.3.2 AF統計ウィンドウの構成 {#232-af-statistics-window-configuration}

<!-- Source EN PDF p.36, block 287 -->

メイン ウィンドウ A と独立ウィンドウ B は、長方形のウィンドウ構成をサポートします。長方形のウィンドウの左上隅の座標と、ウィンドウの幅と高さを構成できます。

<!-- Source EN PDF p.36, block 288 -->

![英語版のソースからの技術図、PDF p.36](/assets/localized/figures/en/3f02f164fb8d4a83893a.webp)

*英語ソースの技術図、PDF p.36.*

<!-- Source EN PDF p.36, block 289 -->

#### 2.3.3 ガンマ {#233-gamma}

<!-- Source EN PDF p.36, block 290 -->

ガンマは、センサー入力の RAW 画像を人間の目が自然な明るさを知覚する度合いに変換します。 x 座標セグメントは 0 ～ 1023 です。 16 16 16 16 32 32 32 32 64 64 64 128 128 128 128 128 y 座標の値の範囲は 0 ～ 1023 です。

<!-- Source EN PDF p.36, block 291 -->

![英語版のソースからの技術図、PDF p.36](/docs/rockchip-isp30-3a/assets/en-p36-figure2.webp)

*英語ソースの技術図、PDF p.36.*

<!-- Source EN PDF p.36, block 292 -->

#### 2.3.4 フォーカスフィルター {#234-focus-filter}

<!-- Source EN PDF p.36, block 293 -->

メインウィンドウ A には V1/V2/H1/H2 の 4 つのフィルターが設定され、独立ウィンドウ B には固定演算子が計算に使用されます。

<!-- Source EN PDF p.37, block 294 -->

V1/V2/H1/H2 フィルターの周波数帯域は調整でき、フィルター レジスタ値はフィルター設計ツールを使用して生成されます。

<!-- Source EN PDF p.37, block 295 -->

![英語版のソースからの技術図、PDF p.37](/docs/rockchip-isp30-3a/assets/en-p37-figure1.webp)

*英語ソースの技術図、PDF p.37.*

<!-- Source EN PDF p.37, block 296 -->

#### 2.3.5 ルミナンス/ハイライト {#235-lumahighlight}

<!-- Source EN PDF p.37, block 297 -->

メイン ウィンドウ A は、輝度統計とハイライト カウント統計を提供します。

<!-- Source EN PDF p.37, block 298 -->

FV 値は光源に容易に影響され、フォーカスが膨らんでいると、ハローの拡散による画像の低周波コンポーネントが増加し、画像のブールが現れ、FV 値が大きくなります。

<!-- Source EN PDF p.37, block 299 -->

一般的な解決策は、ハイライトカウンターを使用することです。焦点がぼやけている場合、ハローが拡大するため、ハイハイライトの数が増加し、鮮明な場合、ハイハイライトの数は最小になります。

<!-- Source EN PDF p.37, block 300 -->

#### 2.3.6 輝度依存ゲイン {#236-luma-depend-gain}

<!-- Source EN PDF p.37, block 301 -->

光源の効果は、ピクセルの明るさに応じてFV値を増強し、明るいスポットや暗すぎる点でFV値を減らすLDG機能によっても取り外すことができます。

<!-- Source EN PDF p.38, block 302 -->

![英語版のソースからの技術図、PDF p.38](/docs/rockchip-isp30-3a/assets/en-p38-figure1.webp)

*英語ソースの技術図、PDF p.38.*

<!-- Source EN PDF p.38, block 303 -->

明るさ値が[ldg_xl, ldg_xh]との間のとき、ゲイン値の出力は1で、FV値は減衰しません。

<!-- Source EN PDF p.38, block 304 -->

明るさ値が[0, ldg_xl]との間のとき、ゲイン値は、ゲレンデldg_klに従って減衰され、ゲイン値は少なくともldg_ylです。

<!-- Source EN PDF p.38, block 305 -->

`gain = 256 - ldg_kl*(ldg_xl - x)/256; gain = max(gain, ldg_yl);`

<!-- Source EN PDF p.38, block 306 -->

明るさ値が[ldg_xh, 255]との間のとき、ゲイン値は、ゲレンデldg_khに従って減衰され、ゲイン値は少なくともldg_yhです。

<!-- Source EN PDF p.38, block 307 -->

`gain = 256 - ldg_kh*(x-ldg_xh)/256; gain = max(gain, ldg_yh);`

<!-- Source EN PDF p.38, block 308 -->

水平方向の H1/H2 は LDG 曲線を共有し、垂直方向の V1/V2 は LDG 曲線を共有します。

<!-- Source EN PDF p.38, block 309 -->

#### 2.3.7 Fv 閾値 {#237-fv-threshold}

<!-- Source EN PDF p.38, block 310 -->

Fv値を算出する際、Fv値がFv閾値情報未満の場合は最終出力をカウントしないため、ノイズの影響を軽減できます。

<!-- Source EN PDF p.39, block 311 -->

![英語版のソースからの技術図、PDF p.39](/docs/rockchip-isp30-3a/assets/en-p39-figure1.webp)

*英語ソースからの技術図、PDF p.39.*

<!-- Source EN PDF p.39, block 312 -->

Fv しきい値は、フィルタリングされた結果の後の LDG 出力値のしきい値です。

<!-- Source EN PDF p.39, block 313 -->

#### 2.3.8 Fv計算 {#238-fv-calc}

<!-- Source EN PDF p.39, block 314 -->

Fv値は絶対値モードと2乗モードに対応しており、2乗モードではFv値を2乗するため、クリアな位置でのFV値の割合を増やすことができます。

<!-- Source EN PDF p.39, block 315 -->

最後に出力された Fv 値がオーバーフローするのを防ぐために、メイン ウィンドウで v1/v2/h1/h2 の 4 つの右シフト シフト値を設定し、独立ウィンドウで fv/luma の 2 つの右シフト シフト値を設定できます。

<!-- Source EN PDF p.39, block 316 -->

#### 2.3.9 Fv出力 {#239-fv-output}

<!-- Source EN PDF p.39, block 317 -->

メイン ウィンドウ A の出力には、1515 の v1/v2/h1/h2 Fv 情報と 1515 の輝度/ハイライト情報が含まれています。

<!-- Source EN PDF p.39, block 319 -->

メインウィンドウ A の出力の画像上での分布を以下に示します。

<!-- Source EN PDF p.39, block 320 -->

スタンドアロン ウィンドウ B の出力には、Fv メッセージ、輝度メッセージ、およびハイライト統計が含まれます。

<!-- Source EN PDF p.40, block 321 -->

![英語版のソースからの技術図、PDF p.40](/docs/rockchip-isp30-3a/assets/en-p40-figure1.webp)

*英語ソースの技術図、PDF p.40.*

ソース FV グリッドの編集可能な転写:

|  | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 2 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 3 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 4 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 5 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 6 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 7 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 8 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 9 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 10 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 11 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 12 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 13 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 14 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |
| 15 | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv | Fv |

<!-- Source EN PDF p.40, block 322 -->

#### 2.3.10 最終的な FV 値の計算 {#2310-calculation-of-the-final-fv-value}

<!-- Source EN PDF p.40, block 323 -->

H1 と V1 は粗い検索の場合は低域帯域に設定でき、H2 と V2 は詳細な検索の場合は高域帯域に設定できます。

<!-- Source EN PDF p.40, block 324 -->

水平フィルタ出力 H と垂直フィルタ出力 V は、特定の重みで重み付けできます。

<!-- Source EN PDF p.40, block 325 -->

`FV = FvH * weight + FvV * (1-weight)`

<!-- Source EN PDF p.40, block 326 -->

また、必要に応じて、各ブロックから得られるFV値に一定の重み付けを行うこともできる。

<!-- Source EN PDF p.40, block 327 -->

#### 2.3.11 AF統計の設定 {#2311-configuration-of-af-statistics}

<!-- Source EN PDF p.40, block 328 -->

設定用rk_aiq_user_api2_af_SetAttribを使う

<!-- Source EN PDF p.40, block 329 -->

```text
XCamReturn
rk_aiq_user_api2_af_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx, rk_aiq_af_attrib_t
attr);
```

<!-- Source EN PDF p.40, block 330 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | フォーカスのパラメータプロパティ | 入力 |

<!-- Source EN PDF p.40, block 331 -->

パラメータの rk_aiq_af_attrib_t の rk_aiq_af_algo_meas_v30_t は、次のように記述します。

<!-- Source EN PDF p.40, block 332 -->

```text
typedef struct {
    unsigned char af_en;
    unsigned char rawaf_sel;
    unsigned char gamma_en;
    unsigned char gaus_en;
    unsigned char v1_fir_sel;
    unsigned char hiir_en;
    unsigned char viir_en;
unsigned char v1_fv_outmode; // 0 square, 1 absolute
unsigned char v2_fv_outmode; // 0 square, 1 absolute
unsigned char h1_fv_outmode; // 0 square, 1 absolute
unsigned char h2_fv_outmode; // 0 square, 1 absolute
unsigned char ldg_en;
unsigned char accu_8bit_mode; // fix to 1
unsigned char ae_mode;
unsigned char y_mode; // fix to 0
unsigned char line_en[RKAIQ_RAWAF_LINE_NUM];
unsigned char line_num[RKAIQ_RAWAF_LINE_NUM];
unsigned char window_num;
unsigned short wina_h_offs;
unsigned short wina_v_offs;
unsigned short wina_h_size;
unsigned short wina_v_size;
unsigned short winb_h_offs;
unsigned short winb_v_offs;
unsigned short winb_h_size;
unsigned short winb_v_size;
unsigned short gamma_y[RKAIQ_RAWAF_GAMMA_NUM];
// [old version param]
unsigned short thres;
unsigned char shift_sum_a;
unsigned char shift_sum_b;
unsigned char shift_y_a;
unsigned char shift_y_b;
/**********[Vertical IIR (v1 & v2)]************/
short v1_iir_coe[9];
short v1_fir_coe[3];
short v2_iir_coe[3];
short v2_fir_coe[3];
/**********[Horizontal IIR (h1 & h2)]************/
short h1_iir1_coe[6];
short h2_iir1_coe[6];
short h1_iir2_coe[6];
short h2_iir2_coe[6];
/**********[Focus value statistic param]**********/
// level depended gain
// input8 lumi, output8bit gain
unsigned char h_ldg_lumth[2]; //luminance thresh
unsigned char h_ldg_gain[2]; //gain for [minLum,maxLum]
unsigned short h_ldg_gslp[2]; //[slope_low,-slope_high]
unsigned char v_ldg_lumth[2];
unsigned char v_ldg_gain[2];
unsigned short v_ldg_gslp[2];
// coring
unsigned short v_fv_thresh;
unsigned short h_fv_thresh;
    // left shift, more needed if outmode=square
    unsigned char v1_fv_shift; //only for sel1
    unsigned char v2_fv_shift;
    unsigned char h1_fv_shift;
    unsigned char h2_fv_shift;
    /**********[High light]**********/
    unsigned short highlit_thresh;
} rk_aiq_af_algo_meas_v30_t;
```

<!-- Source EN PDF p.43, block 336 -->

| メンバー名 | 説明 |
|---|---|
| af_en | AF が有効かどうか 情報統計、0 がオフ、1 がオン |
| rawaf_sel | AF 情報統計のチャンネルを選択します。, 値範囲は 0-3, HDR モードに対応する長/中/短/合成フレーム チャネルの選択, 一般的な AF 選択中フレーム チャネル, 非 HDR モードは 0 に設定されます。, HDR モードは 1 に設定されます。 |
| gamma_en | ガンマモジュールはスイッチを有効にし、0 がオフ、1 がオンになります。 |
| gaus_en | 設定は 1 に固定する必要があります |
| v1_fir_sel | 設定は 1 に固定する必要があります |
| hiir_en | H1/H2 チャネル有効スイッチ、0 がオフ、1 がオン |
| viir_en | V1/V2 チャネルはスイッチ、0 はオフ、1 はオンになります。 gamma_enが開いているとき、viir_enは1に設定する必要があります |
| v1_fv_outmode | V1 チャンネル FV 出力モード選択、0 で 2 乗モード、1 で絶対値モード |
| v2_fv_outmode | V2 チャンネル FV 出力モード選択、0 は二乗モード、1 は絶対モード |
| h1_fv_outmode | H1 チャネル FV 出力モード選択、0 は二乗モード、1 は絶対モード |
| h2_fv_outmode | H2 チャネル FV 出力モード選択、0 は二乗モード、1 は絶対モード |
| ldg_en | LDG 機能はスイッチを有効にし、0 がオフ、1 がオンになります。 |
| accu_8bit_mode | 設定は 1 に固定する必要があります |
| ae_mode | ae_mode が 1 に設定されている場合、RAWAF は 15x15 の発光平均統計量を可能にし、RAWAE_BIG モジュールのロジックを多重化 |
| y_mode | 設定は0に固定する必要があります |
| line_en | まだ発効していません |
| line_num | まだ発効していません |
| window_num | window_numが1であるとき、影響するウィンドウの数、WinA(メインウィンドウ)は効果をとります。 window_numが2の場合、WinA(メインウィンドウ)とWinB(独立したウィンドウ)は効果をもたらします |
| wina_h_offs | Wina(メインウィンドウ)の左上隅にある最初のピクセルの水平座標は、2と大きくなるか、等しくなければならない |
| wina_v_offs | WinA(メインウィンドウ)の左上隅にある最初のピクセルの垂直座標は、1と等しいものでなければなりません。 |
| wina_h_size | ウィンドウの幅 -2-wina_h_offs より少しでなければなりません。同時に、値は 15 の複数のものでなければなりません。 |
| wina_v_size | ウィンドウの幅 -2-wina_v_offs より少しでなければなりません。同時に、値は 15 の複数のものでなければなりません。 |
| winb_h_offs | ウィンドウの左上隅にある最初のピクセルの水平座標(Standalone Window)は、2よりも大きく、または等しい必要があります。 |
| winb_v_offs | 左上隅にあるWinb(Standalone Window)の1ピクセルの垂直座標は、1と等しいものでなければなりません。 |
| winb_h_size | ウィンドウの幅が2-wina_h_offsより下がる必要のないウィンブ(独立したウィンドウ)のウィンドウ幅 |
| winb_v_size | ウィンドウの高さは、画像高さ2-wina_v_offsより小さくなければならないWinB(独立したウィンドウ) |
| gamma_y | ガンマテーブルのy値、値範囲は0-1023です。 x座標セグメントは0〜1023です。 16 16 16 16 32 64 64 128 128 128 128 128 |
| ドレス | 計算された fv 値がこの値より小さい場合、 fv 値は 0 に変更され、ノイズの影響を削減し、値範囲は 0-0xFFFFFF です。 |
| shift_sum_a | 現在は利用できないため、0 に固定できます。 |
| shift_sum_b | 取得したfv値のオーバーフローを回避するために、fv値のビュービット値が右にシフトし、値範囲は0-7となります。 |
| shift_y_a | 現在は利用できないため、0 に固定できます。 |
| shift_y_b | ウィンb(独立ウィンドウ)のLima値の直線ビット値は、LEMA値のオーバーフローを回避するために、この値に応じてLoma値を右にシフトし、値範囲は0-7です。 |
| v1_iir_coe[9] | V1 チャネルの 3X3 IIR 要因は AF フィルター係数の生成用具の出力に従って置かれます |
| v1_fir_coe[3] | V1 チャネルの 1x3 FIR 要因は AF フィルター係数の生成用具の出力に置かれます |
| v2_iir_coe[3] | V2 チャネルの 1x3 IIR 要因は AF フィルター係数の生成用具の出力に従って置かれます |
| v2_fir_coe[3] | V2 チャネルの 1x3 FIR 要因は AF フィルター係数の生成用具の出力に従って置かれます |
| h1_iir1_coe[6] | H1チャネルの1X6 IIR1係数はAFフィルター要因生成ツールの出力に応じて設定されます |
| h2_iir1_coe[6] | H2 チャネルの 1X6 IIR1 係数は AF フィルター係数の生成用具の出力に従って置かれます |
| h1_iir2_coe[6] | H1 チャネルの 1X6 IIR2 係数は AF フィルター係数の生成用具の出力に従って置かれます |
| h2_iir2_coe[6] | H2 チャネルの 1X6 IIR2 係数は AF フィルター係数の生成用具の出力に従って置かれます |
| h_ldg_lumth[2] | H1/H2 チャネルで使用される ldg モジュールの明るさのしきい値係数は、左の暗い領域に 0 が設定され、1 は右のハイライト領域であり、値範囲は 0~255 |
| h_ldg_gain[2] | H1/H2 チャネルで使われる ldg モジュールの最低のゲイン値が 0 は左の暗領域の設定です、1 は右ハイライトエリアの設定です、値範囲は 0~255 です |
| h_ldg_gslp[2] | H1/H2 チャネルで使われる ldg モジュールのスロープ係数は、左の暗領域に 0 が設定され、1 は右上のハイライトエリアに設定され、値範囲は 0~65535 です。 |
| v_ldg_lumth[2] | V1/V2 チャネルで使用される ldg モジュールの明るさのしきい値係数は、0 は左の暗い区域のために置かれます、1 は右のハイライト区域であり、値範囲は 0~255 です |
| v_ldg_gain[2] | V1/V2 チャネルで使われる ldg モジュールの最低のゲイン値が 0 は左の暗領域の設定です、1 は右のハイライトエリア設定です、値範囲は 0~255 です |
| v_ldg_gslp[2] | V1/V2 チャネルで使われる ldg モジュールの最低のゲイン値が 0 は左の暗領域の設定です、1 は右のハイライトエリア設定です、値範囲は 0~255 です |
| v_fv_thresh | V1/V2 チャネルで使われる AF 統計的境界では、計算された fv 値がこの値より小さい場合、 fv 値は 0 に変更され、ノイズの影響を低減し、値範囲は 0-0x0FFF となります。 |
| h_fv_thresh | H1/H2 チャネルで用いられる AF 統計的閾値では、計算された fv 値がこの値より小さい場合、 fv 値は 0 に変更され、ノイズの影響を低減し、値範囲は 0-0x0FFF となります。 |
| v1_fv_shift | V1 チャネルで使われる fv 値の s ビット値は、取得した fv 値のオーバーフローを回避するために、この値に従って fv 値を右にシフトし、値範囲は 0-7 となります。 |
| v2_fv_shift | V2 チャネルで使われる fv 値の s ビット値は、取得した fv 値のオーバーフローを回避するために、この値に従って fv 値を右にシフトし、値範囲は 0-7 となります。 |
| h1_fv_shift | H1 チャネルで使われる fv 値の s ビット値は、取得した fv 値のオーバーフローを回避するために、この値に従って fv 値を右にシフトし、値範囲は 0-7 となります。 |
| h2_fv_shift | H2 チャネルで使われる fv 値の s ビット値は、取得した fv 値のオーバーフローを回避するために、この値に従って fv 値を右にシフトし、値範囲は 0-7 となります。 |
| highlit_thresh | この値よりも高い場合、ハイライト統計のしきい値を示すと、統計に含まれているハイライトが高いと考えられています。各領域のハイライトの数だけが蓄積され、値範囲は0-0x0FFFです |

<!-- Source EN PDF p.45, block 339 -->

#### 2.3.12 AF統計値の取得 {#2312-acquisition-of-af-statistical-values}

<!-- Source EN PDF p.45, block 340 -->

Rockchip_Development_Guide_ISP30の「統計」セクションを参照してください。

<!-- Source EN PDF p.45, block 341 -->

`rk_aiq_uapi_sysctl_get3AStatsBlk () / rk_aiq_uapi_sysctl_release3AStatsRef()`

<!-- Source EN PDF p.46, block 342 -->

AF統計結果の関連構造はrk_aiq_af_algo_stat_v30_tです

<!-- Source EN PDF p.46, block 343 -->

#### 2.3.13 フィルタ設計ツールの使用 {#2313-use-of-filter-design-tools}

<!-- Source EN PDF p.46, block 344 -->

フィルター設計ツールのドキュメントを参照してください。

<!-- Source EN PDF p.46, block 345 -->

### 2.4 コードサンプルを参照する {#24-refer-to-the-code-sample}

<!-- Source EN PDF p.46, block 346 -->

お客様の 3A アルゴリズム実装のリファレンス コード例については、以下を参照してください。

<!-- Source EN PDF p.46, block 347 -->

ディレクトリ: AIQ root/rkisp_demo/demo/

<!-- Source EN PDF p.46, block 348 -->

\|-------ae_algo_demo // AEアルゴリズムリファレンスコード

<!-- Source EN PDF p.46, block 349 -->

\|-------awb_algo_demo // AWBアルゴリズムリファレンスコード

<!-- Source EN PDF p.46, block 350 -->

\|-------af_algo_demo // AFアルゴリズムリファレンスコード

{% endraw %}
