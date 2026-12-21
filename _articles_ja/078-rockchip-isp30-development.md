---
title: RockchipISP30開発:RK3588 RkAiq APIとデバッグガイドを完了
description: RkAiqシステム制御、AE/AWB/AF、画像処理モジュール、チューニング、デバッグ、RK-RAWフォーマットのフルISP30 V1.2.5参照。
translation_key: 078-rockchip-isp30-development
slug: 078-rockchip-isp30-development
lang: ja
date: '2026-10-19'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: camera
products: []
tags:
- Rockchip
- ISP30
- RK3588
- ルクアイク
- AE
- AWB
- AF
keywords: ArmSoM RockchipRK3588 ISP30 RkAiq API
excerpt: RkAiqシステム制御、AE/AWB/AF、画像処理モジュール、チューニング、デバッグ、RK-RAWフォーマットのフルISP30 V1.2.5参照。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipISP30開発:RK3588 RkAiq APIとデバッグガイドを完了

このプラットフォーム リファレンスには、RK-RAW 形式、最後のエラー コードと略語の章を含む、436 ページの英語版 V1.2.5 ソース (PDF pp.16–436) の完全な技術本体が保存されています。対応する中国語の PDF は提供されていませんでした。中国語とロシア語はこの英語版の完全な翻訳です。 42 のオリジナルの技術図はすべて英語の PDF から取得されており、そこにすでに存在する中国語のラベルも含まれています。 10 個の画像ベースの RAW レイアウト/フォーマット テーブルが編集可能なテーブルとして追加で転写されます。ページ全体の画像が本文に置き換わることはありません。

ソースは、ビルドルートとAndroidマークYとDebianとYoctoマークNでRK3588 / Linux 5.10を、指定します。 これらは、BSPのあらゆるサポートの約束ではなく、歴史的ソースレコードです。 ArmSoM ボードでは、SoC、ISP 生成、センサー/VCM、カーネル、AIQ ライブラリ、IQ ファイル、SDK/BSP ブランチを最初に確認します。 ArmSoM Sige7はRK3588ボードですが、この記事のAPIやサンプルはハードウェア上で検証されていない。 測定と例はすべて、ソースに属しています。ハードウェアコマンドやカメラ/モーター操作は実行されません。

**ソースの問題:** 繰り返される API 見出し、ISP の世代とタイプの混合、競合するユニット、デフォルト、ログ レベル、および RAW フィールドの説明は保持され、編集ノートにリストされます。値と識別子はサイレントに修正されません。コードのコメントは元の言語のままです。コマンドと API はカメラまたはモーターの状態を変更できます。使用前に調整して確認してください。

[編集メモ](/docs/rockchip-isp30-development/EDITORIAL-NOTES.md) · [ArmSoM Sige7](https://docs.armsom.org/armsom-sige7) · [ArmSoM カメラドキュメント](https://docs.armsom.org/sige-family-started) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source EN PDF p.16; unit 0 -->

## 1. . 概要・概要 {#1---general-overview}

<!-- Source EN PDF p.16; unit 1 -->

### 1.1 構造図 {#11---structure-diagram}

<!-- Source EN PDF p.16; unit 2 -->

![オリジナル技術図 - PDF p.16](/assets/localized/figures/en/6d8627df1431a044139e.webp)

<!-- Source EN PDF p.16; unit 3 -->

ビデオ入力モジュールの一般的な用語として RK3588 VI は、以下を含みます。

<!-- Source EN PDF p.16; unit 4 -->

インターフェースおよびデータ取得部：C/DPHY、DVP、CSI、VICAP

<!-- Source EN PDF p.16; unit 5 -->

画像処理部：ISP-0、ISP-1、FEC-0、FEC-1

<!-- Source EN PDF p.16; unit 6 -->

RK3588 ISPはRK ISP v3.0バージョンに属し、その後の文書はISP30として識別されます。

<!-- Source EN PDF p.16; unit 7 -->

### 1.2 動作モード {#12---mode-of-operation}

<!-- Source EN PDF p.16; unit 8 -->

単一 ISP 単一 CIS (CMOS イメージ センサー):

<!-- Source EN PDF p.16; unit 9 -->

RAW パススルー/オンライン モード: ブロック図の青い矢印はデータ フロー 1.0 パスを示します

<!-- Source EN PDF p.16; unit 10 -->

Raw リードバック/オフライン モード: ブロック図内のオレンジ色の矢印は、トラフィック 1.1、1.2 パスを示します。

<!-- Source EN PDF p.16; unit 11 -->

単一 CIS のデュアル ISP 2-in-1 モード:

<!-- Source EN PDF p.16; unit 12 -->

2-in-1 モードは、ISP-0/ISP-1 をサポートし、単一の CIS 画像の左部分と右部分を個別に処理して、高解像度の CIS をサポートします。

<!-- Source EN PDF p.16; unit 13 -->

マルチCIS:

<!-- Source EN PDF p.17; unit 14 -->

シングル ISP は Raw リードバック/オフライン モードを採用しており、時分割多重でのマルチ CIS 入力をサポートできます。

<!-- Source EN PDF p.17; unit 15 -->

### 1.3 パフォーマンスと制約の概要 {#13---overview-of-performance-and-constraints}

<!-- Source EN PDF p.17; unit 16 -->

サポートされている解像度とスループット:

<!-- Source EN PDF p.17; unit 17 -->

| 作業モード | ソリューション | 最大解像度 | 最小限の解像度がサポート |
|---|---|---|---|
| 単一 ISP 単一 CIS | 16メガ@30fps | 4672x3504 | 208x128 |
| 二重ISP 2-in-1の単一のCIS | 32メガ@30fps | 8064x6048 | \ |

<!-- Source EN PDF p.17; unit 18 -->

Raw12 データ入力をサポートします。

<!-- Source EN PDF p.17; unit 19 -->

ISP30は、生12データ処理をサポートしています。 Raw14データ入力は、生12処理の低ビットを破棄します。 12ビット未満の画像データ入力は、ロービットを生12処理に補うでしょう。

<!-- Source EN PDF p.17; unit 20 -->

ベイヤーカラー CIS、モノラル CIS をサポート。

<!-- Source EN PDF p.17; unit 21 -->

3-in-1 マルチフレーム HDR をサポートします。次のタイプの HDR CIS がサポートされています。

<!-- Source EN PDF p.17; unit 22 -->

| 多重露出 HDR | RKプラットフォームのサポート | CIS | 申し込む |
|---|---|---|---|
| 順次/フレームベースHDR | ISP20: RV1109/RV1126等 ISP21: RK356X等 ISP30: RK3588 ISP32: RV1106 | OV4689 | IPC/CVR |
| ストガライズ/DOL HDR | ISP20: RV1109/RV1126等 ISP21: RK356X等 ISP30: RK3588 ISP32: RV1106 | OS04A10 IMX464 AR0239 | IPC/CVR |
| DCG HDRの特長 | ISP20: RV1109/RV1126等 ISP21: RK356X等 ISP30: RK3588 ISP32: RV1106 | OS04A10 IMX585 | IPC/CVR |
| SME HDR | N | IMX378 | 消費者 |
| BME HDR | N | IMX258 | 消費者 |
| QBC HDRの特長 | N | OV50C40 IMX586 | 消費者 |
| 横方向オーバーフロー HDR | N | AR0821 | IPC |
| スライトダイオード ピクセル HDR | N | OV10640 | CVR |

<!-- Source EN PDF p.17; unit 23 -->

生パススルー/オンラインモードでDDR通知ステージに出力されるISP30データに対する最も低いレイテンシ:約イメージフレーム伝送時間/15。

<!-- Source EN PDF p.18; unit 24 -->

ISP 時分割多重モードでは、1 つの ISP が最大 4 つのデータ ソース入力をサポートします。

<!-- Source EN PDF p.18; unit 25 -->

RAW パススルー/オンライン モードでは、最小画像フレームは 136 ライン分ブランクされ、最小画像ラインは 16 ピクセル分ブランクされます。

<!-- Source EN PDF p.18; unit 26 -->

CSM モジュールは YUV 制限範囲変換をサポートしていません。詳細については、IMGPROC/CSM モジュール API の説明を参照してください。

<!-- Source EN PDF p.18; unit 27 -->

## 2. . プロフィール {#2---overview}

<!-- Source EN PDF p.18; unit 28 -->

ISP30は、主にを含む一連の画像処理アルゴリズムモジュールを含みます:暗電流補正、デッドピクセル補正、3A、HDR、レンズの影補正、レンズ歪み補正、3DLUT、減衰(RAWドメイン消毒、マルチフレームノイズ低減、色消毒など)、シャープ化など。

<!-- Source EN PDF p.18; unit 29 -->

ISP30はハードウェアアルゴリズムの実装とソフトウェアロジック制御部、RkAiqはソフトウェアロジック制御部の実装です。

<!-- Source EN PDF p.18; unit 30 -->

RkAiq ソフトウェア モジュールの主な機能は、ISP ドライバーから画像統計を取得し、IQ チューニング パラメーターを組み合わせ、一連のアルゴリズムを使用して新しい ISP、センサー、その他のハードウェア パラメーターを計算し、プロセスを継続的に反復して最終的に最高の画像効果を達成することです。

<!-- Source EN PDF p.18; unit 31 -->

### 2.1 機能の説明 {#21---feature-description}

<!-- Source EN PDF p.18; unit 32 -->

![オリジナル技術図 - PDF p.18](/docs/rockchip-isp30-development/assets/en-p018-X701.webp)

<!-- Source EN PDF p.18; unit 33 -->

図1-1 ISP21システムブロック図

<!-- Source EN PDF p.18; unit 34 -->

ISP30のソフトウェアおよびハードウェアブロック図は図1-1で示されます。センサーはデータストリームをISP HWに出力し、IMAGEのAシリーズの出力にTurn出力するISPのHWをWHICHは、アルゴリズムのAFTER ALGORITHMSに送ります。RkAiqは継続的にISP HWから統計データを得、各ハードウェアモジュールに3Aのようなアルゴリズムを通して新しいパラメータを生成します。調整ツールは、オンラインでデバッグし、新しいパラメータを生成し、リアルタイムで保存することができます。

<!-- Source EN PDF p.19; unit 35 -->

### 2.2 RkAiq アーキテクチャ {#22---rkaiq-architecture}

<!-- Source EN PDF p.19; unit 36 -->

![オリジナル技術図 — PDF p.19](/docs/rockchip-isp30-development/assets/en-p019-X706.webp)

<!-- Source EN PDF p.19; unit 37 -->

図1-2 RkAiqの全体構成図

<!-- Source EN PDF p.19; unit 38 -->

1 円 ISP30 RkAiqソフトウェア設計の考えは図1-2で示されます。 主に次の4つの部分に分けられます:

<!-- Source EN PDF p.19; unit 39 -->

1\。 RkAiq lib ダイナミック ライブラリ。ライブラリには主要な論理部分が含まれており、ドライバーから統計を取得し、それらを個々のアルゴリズム ライブラリに渡す役割を果たします。

<!-- Source EN PDF p.19; unit 40 -->

2\。統合されたアルゴリズム ライブラリ。 Rk が提供する静的アルゴリズム ライブラリは、デフォルトで RkAiq lib 動的ライブラリに登録されます。

<!-- Source EN PDF p.19; unit 41 -->

3\。 customer 3A libs。顧客は、アルゴリズム ライブラリ インターフェイス定義に従って、独自の 3A アルゴリズム ライブラリまたは他のアルゴリズム ライブラリを実装できます。カスタム アルゴリズム ライブラリを RkAiq lib ダイナミック ライブラリに登録した後、提供されたインターフェイスに従ってカスタム ライブラリを実行するか Rk ライブラリを実行するかを選択できます。

<!-- Source EN PDF p.19; unit 42 -->

4\。 IQ ファイル。IQ チューニング結果ファイルには、アルゴリズム関連のパラメータと、CIS などの一部のシステム静的パラメータが保存されます。

<!-- Source EN PDF p.20; unit 43 -->

### 2.3 ソフトウェアアーキテクチャ {#23---software-architecture}

<!-- Source EN PDF p.20; unit 44 -->

![オリジナル技術図 - PDF p.20](/docs/rockchip-isp30-development/assets/en-p020-X710.webp)

<!-- Source EN PDF p.20; unit 45 -->

図 1-3 ソフトウェア アーキテクチャのブロック図

<!-- Source EN PDF p.20; unit 46 -->

ISP30ソフトウェアブロック図は図1-3で示されています。主に次の3つの層に分けられます。

<!-- Source EN PDF p.20; unit 47 -->

1\。カーネル層。この層には、カメラ システム用のすべてのハードウェア ドライバー、主に ISP ドライバー、センサー ドライバー、VCM ドライバー、懐中電灯ドライバー、IrCutter ドライバーなどが含まれています。ドライバーは V4L2 とメディア フレームワークに基づいています。

<!-- Source EN PDF p.20; unit 48 -->

2\。この層は RkAiq lib の統合層であり、次の 2 つの統合方法があります。

<!-- Source EN PDF p.20; unit 49 -->

IspServer モード このように、Rkaiq lib は IspServer スタンドアロン プロセス上で実行され、クライアントは dbus 経由で通信します。さらに、この方法では、ソース コードを変更することなく、v4L-CTL などの既存のサードパーティ アプリケーションに対して ISP デバッグ効果を備えたイメージを提供できます。

<!-- Source EN PDF p.20; unit 50 -->

直接統合 RkAiq lib はアプリケーションに直接統合できます。

<!-- Source EN PDF p.20; unit 51 -->

3\。ユーザー層。ユーザーアプリケーション層。

<!-- Source EN PDF p.21; unit 52 -->

### 2.4 ソフトウェアプロセス {#24---software-processes}

<!-- Source EN PDF p.22; unit 53 -->

![オリジナル技術図 - PDF p.22](/docs/rockchip-isp30-development/assets/en-p022-X717.webp)

<!-- Source EN PDF p.23; unit 54 -->

図 1-4 フローチャート

<!-- Source EN PDF p.23; unit 55 -->

RkAiq インターフェース呼び出しプロセスを図 1-4 に示します。図の点線のボックス部分はオプションであり、青色のフォント部分はアプリケーションが RkAiq プロセスで使用する必要がある構成です。

<!-- Source EN PDF p.23; unit 56 -->

メディア パイプラインを構成します。 オプションで、センサー出力解像度などの ISP30 パイプラインを構成します。ドライバーにはデフォルト構成が含まれています。 rk_aiq_uapi2_sysctl_init。 IQ チューニング パラメータやさまざまなアルゴリズム ライブラリの初期化を含む RkAiq を初期化します。オプションで、各アルゴリズムが提供する API インターフェイスを介して必要なパラメータを設定し、サードパーティのアルゴリズム ライブラリを登録できます。 rk_aiq_uapi2_sysctl_prepare。 各アルゴリズムライブラリと各ハードウェアモジュールの初期化パラメータを用意し、ドライバに設定します。

<!-- Source EN PDF p.23; unit 57 -->

映像キャプチャ開始。アプリケーションISPトラフィックの有効化と、rk_aiq_uapi2_sysctl_prepare以降にプロセスを呼び出す必要があります。

<!-- Source EN PDF p.23; unit 58 -->

rk_aiq_uapi2_sysctl_start。 RkAiq内部フローを開始します。インターフェイスコールが成功した後、センサーはデータを出力し始めます。ISPは処理データを開始します。そして処理されたイメージを出力します。

<!-- Source EN PDF p.23; unit 59 -->

Rkaiq を実行します。 RkAiq は、ISP ドライバーから統計を継続的に取得します。, などのアルゴリズムを呼び出します。 3A 新規パラメーターを計算します。, ドライバに新しいパラメーターを適用します。. PC オンライン チューニングツール。. PC は、オンライン パラメータを調整することができます。 チューニング ツール. ビデオ キャプチャ ストップ。. RkAiq プロセスを停止する前に, データフローセクションを停止する必要があります。. rk_aiq_uapi2_sysctl_stop。. RkAiq 実行プロセスを停止します。. RkAiq 実行プロセスを停止します。. パラメータを調整し、直接開始またはそれを開始することができます。.

<!-- Source EN PDF p.23; unit 60 -->

rk_aiq_uapi2_sysctl_deinit。 RkAiqを脱硝する。

<!-- Source EN PDF p.23; unit 61 -->

### 2.5 APIの説明 {#25---api-description}

<!-- Source EN PDF p.23; unit 62 -->

RKAiq が提供する API は、機能レベル API とモジュール レベル API の 2 つのレベルに分かれています。

<!-- Source EN PDF p.23; unit 63 -->

機能レベル API: モジュール レベルの API パッケージ化に基づいており、主にモジュールの単純な機能設計に基づく製品アプリケーション向けです。

<!-- Source EN PDF p.23; unit 64 -->

モジュールレベルの API: 関数の API 区別を持たない、このモジュールの詳細なパラメーター設定とクエリ。

<!-- Source EN PDF p.23; unit 65 -->

RKAiq が提供するモジュール レベル API は同期モードと非同期モードをサポートしており、機能レベル API はデフォルトでモジュール レベル API の同期モードにカプセル化されます。

<!-- Source EN PDF p.23; unit 66 -->

同期モード: このモードはブロッキング API です。AIQ は基本的にビデオ フレームの粒度でパラメータを更新します。同期モードでは、API を呼び出すスレッドがブロックされる可能性がある時間は、&lt;= ビデオ フレームのサイクル タイムです。

<!-- Source EN PDF p.23; unit 67 -->

非同期モード (ASync): このモードはノンブロッキング API であり、AIQ フレームワークは API 設定パラメータを内部パラメータ バッファに保存し、その時点で最新の ISP パラメータ設定をハードウェアに設定します。

<!-- Source EN PDF p.23; unit 68 -->

モジュールレベル API の同期非同期モードの使用手順

<!-- Source EN PDF p.23; unit 69 -->

モジュールレベルの API の 2 番目のパラメーター構造は、一般的にプロパティ構造と呼ばれる設定パラメータの集合です。構造の内部 rk_aiq_uapi_sync_t のメンバーは、現在の API の呼び出しモードを設定し、次のデータタイプを参照することができます。

<!-- Source EN PDF p.24; unit 70 -->

#### 2.5.1  rk_aiq_uapi_sync_t {#251--rk_aiq_uapi_sync_t}

<!-- Source EN PDF p.24; unit 71 -->

【説明】 モジュール同期モード

<!-- Source EN PDF p.24; unit 72 -->

【定義】

<!-- Source EN PDF p.24; unit 73 -->

```text
 typedef struct rk_aiq_uapi_sync_s {
     rk_aiq_uapi_mode_sync_e     sync_mode;
     bool                        done;
 } rk_aiq_uapi_sync_t;
```

<!-- Source EN PDF p.24; unit 74 -->

【メンバー】

<!-- Source EN PDF p.24; unit 75 -->

| メンバー名 | 説明 |
|---|---|
| sync_mode | @setAttrib: パラメータ更新モードのフラグ; RK_AIQ_UAPI_MODE_DEFAULT: デフォルトは同期モードです。 RK_AIQ_UAPI_MODE_SYNC:同期モード。 RK_AIQ_UAPI_MODE_ASYNC:非同期モード。 @getAttrib:RK_AIQ_UAPI_MODE_DEFAULT: デフォルトで最後のセットプロパティを取得(sync_mode == RK_AIQ_UAPI_MODE_ASYNC)、まだ効果を取ることができないRK_AIQ_UAPI_MODE_SYNC: 現在使用しているプロパティを入手してください。 RK_AIQ_UAPI_MODE_ASYNC:RK_AIQ_UAPI_MODE_DEFAULTと同じ。 |
| 行 I | @done (parsm out): パラメータ更新のステータス、パラメーターの更新のためにtrue、パラメータの更新が未更新されないためにfalseフラグ。 |

<!-- Source EN PDF p.24; unit 76 -->

AIQ API リファレンス コードはモジュールに分割されており、API サンプルは個別に提供されているため、お客様が直接参照することをお勧めします。

<!-- Source EN PDF p.24; unit 77 -->

rkisp_demo/demo/sampleの特長

<!-- Source EN PDF p.25; unit 78 -->

| ファイル名 | モジュール |
|---|---|
| sample_3dlut_module.cpp | 3DLUT |
| sample_ccm_module.cpp | CCM |
| sample_csm_module.cpp | CSM |
| sample_ablc_module.cpp | BLC |
| sample_abayer2dnr_module.cpp | バイエルNR 2D |
| sample_abayertnr_module.cpp | バイエルNR 3D |
| sample_aynr_module.cpp | YNR |
| sample_acnr_module.cpp | CNR |
| sample_asharp_module.cpp | シャープ |
| sample_amerge_module.cpp | 結合(HDR) |
| sample_adrc_module.cpp | DRC |
| sample_adehaze_module.cpp | かすみ除去 &amp; 強化 |
| sample_agamma_module.cpp | ガンマ |
| sample_awb_module.cpp | AWB |
| sample_ae_module.cpp | AE |
| sample_af_module.cpp | AF |

<!-- Source EN PDF p.25; unit 79 -->

## 3. . システム制御 {#3---system-control}

<!-- Source EN PDF p.25; unit 80 -->

### 3.1 機能の概要 {#31---feature-overview}

<!-- Source EN PDF p.25; unit 81 -->

システム制御セクションには、AIQ パブリック属性の設定、AIQ の初期化、AIQ の実行、AIQ の終了、AIQ モジュールの設定、およびその他の機能が含まれています。

<!-- Source EN PDF p.25; unit 82 -->

### 3.2 APIリファレンス {#32---api-reference}

<!-- Source EN PDF p.25; unit 83 -->

#### 3.2.1  rk_aiq_uapi2_sysctl_preInit {#321--rk_aiq_uapi2_sysctl_preinit}

<!-- Source EN PDF p.25; unit 84 -->

【説明】 AIQ を初期化する前に、使用する IQ ファイルなどのいくつかのパラメータを事前に設定します。

<!-- Source EN PDF p.25; unit 85 -->

【文法】

<!-- Source EN PDF p.26; unit 86 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_preInit (const char* sns_ent_name,
                          rk_aiq_working_mode_t mode,
                          const char* force_iq_file);
```

<!-- Source EN PDF p.26; unit 87 -->

【パラメータ】

<!-- Source EN PDF p.26; unit 88 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sns_ent_name | センサーエンティティ名 | 入力 |
| モード | ISP の動作モード | 入力 |
| force_iq_file | 必須のiqファイル | 入力 |

<!-- Source EN PDF p.26; unit 89 -->

【戻り値】

<!-- Source EN PDF p.26; unit 90 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.26; unit 91 -->

【要件】

<!-- Source EN PDF p.26; unit 92 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.26; unit 93 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.26; unit 94 -->

【注意事項】

<!-- Source EN PDF p.26; unit 95 -->

rk_aiq_uapi2_sysctl_initの呼び出しを先行する

<!-- Source EN PDF p.26; unit 96 -->

パラメータモードは、IQファイルを選択するだけに使用され、rk_aiq_uapi2_sysctl_prepareで構成する必要があるISPの動作モードを構成しません。 パラメータがforce_iq_fileが空でないと、モードパラメータは無効です。

<!-- Source EN PDF p.26; unit 97 -->

変数 force_iq_fileは完全な道です

<!-- Source EN PDF p.26; unit 98 -->

この機能は必要とせず、rk_aiq_uapi2_sysctl_initの前にいくつかのデフォルト設定を変更するにはのみ使用されます

<!-- Source EN PDF p.26; unit 99 -->

#### 3.2.2  rk_aiq_uapi2_sysctl_preInit_scene {#322--rk_aiq_uapi2_sysctl_preinit_scene}

<!-- Source EN PDF p.26; unit 100 -->

【説明】 AIQを初期化する前に、IQシナリオパラメータを選択します。

<!-- Source EN PDF p.26; unit 101 -->

【文法】

<!-- Source EN PDF p.26; unit 102 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_preInit_scene (const char* sns_ent_name,
                          const char *main_scene,
                         const char *sub_scene);
```

<!-- Source EN PDF p.26; unit 103 -->

【パラメータ】

<!-- Source EN PDF p.27; unit 104 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sns_ent_name | センサーエンティティ名 | 入力 |
| main_scene | メイン シーンの値は IQ ファイルで定義されます。 | 入力 |
| sub_scene | サブシナリオの場合、値は IQ ファイルで定義されます。 | 入力 |

<!-- Source EN PDF p.27; unit 105 -->

【戻り値】

<!-- Source EN PDF p.27; unit 106 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.27; unit 107 -->

【要件】

<!-- Source EN PDF p.27; unit 108 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.27; unit 109 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.27; unit 110 -->

【注意事項】

<!-- Source EN PDF p.27; unit 111 -->

rk_aiq_uapi2_sysctl_initの呼び出しを先行する

<!-- Source EN PDF p.27; unit 112 -->

main_sceneは、IQファイル内のメインシーン配列に応じて選択する必要があります。デフォルトは一般的に「normal」です。

<!-- Source EN PDF p.27; unit 113 -->

sub_sceneは、IQファイルの主なシーンのサブシーン配列に応じて選択する必要があります。デフォルトは一般的に「日」です。

<!-- Source EN PDF p.27; unit 114 -->

デフォルトで選択されているシーンは通常日であるため、hdr-day またはその他のカスタム モードを実行したい場合は、この関数を呼び出して指定する必要があります。そうしないと、IQ パラメータが正しくない可能性があります。

<!-- Source EN PDF p.27; unit 115 -->

#### 3.2.3  rk_aiq_uapi2_sysctl_switch_scene {#323--rk_aiq_uapi2_sysctl_switch_scene}

<!-- Source EN PDF p.27; unit 116 -->

【説明】 AIQの初期化後、IQシナリオのパラメータを切り替えます。

<!-- Source EN PDF p.27; unit 117 -->

【文法】

<!-- Source EN PDF p.27; unit 118 -->

```text
 int
 rk_aiq_uapi2_sysctl_switch_scene (const rk_aiq_sys_ctx_t* sys_ctx,
                          const char *main_scene,
                         const char *sub_scene);
```

<!-- Source EN PDF p.27; unit 119 -->

【パラメータ】

<!-- Source EN PDF p.27; unit 120 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| main_scene | メイン シーンの値は IQ ファイルで定義されます。 | 入力 |
| sub_scene | サブシナリオの場合、値は IQ ファイルで定義されます。 | 入力 |

<!-- Source EN PDF p.28; unit 121 -->

【戻り値】

<!-- Source EN PDF p.28; unit 122 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.28; unit 123 -->

【要件】

<!-- Source EN PDF p.28; unit 124 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.28; unit 125 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.28; unit 126 -->

【注意事項】

<!-- Source EN PDF p.28; unit 127 -->

rk_aiq_uapi2_sysctl_init の後に呼ばれる

<!-- Source EN PDF p.28; unit 128 -->

main_sceneはIQファイル内のメインシーンの配列に基づいて選択する必要があります

<!-- Source EN PDF p.28; unit 129 -->

sub_sceneは、IQファイルの主なシーンのサブセンシーの配列に基づいて選択する必要があります

<!-- Source EN PDF p.28; unit 130 -->

このインターフェイスには IQ 動的スイッチングが含まれていますが、現時点では十分にテストされておらず、予期しない結果を引き起こす可能性があるため、使用には注意してください。

<!-- Source EN PDF p.28; unit 131 -->

#### 3.2.4  rk_aiq_uapi2_sysctl_init {#324--rk_aiq_uapi2_sysctl_init}

<!-- Source EN PDF p.28; unit 132 -->

【説明】 AIQコンテキストを初期化します。

<!-- Source EN PDF p.28; unit 133 -->

【文法】

<!-- Source EN PDF p.28; unit 134 -->

```text
 rk_aiq_sys_ctx_t*
 rk_aiq_uapi2_sysctl_init (const char* sns_ent_name,
                          const char* iq_file_dir,
                          rk_aiq_error_cb err_cb,
                          rk_aiq_metas_cb metas_cb);
```

<!-- Source EN PDF p.28; unit 135 -->

【パラメータ】

<!-- Source EN PDF p.28; unit 136 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sns_ent_name | センサーエンティティ名 | 入力 |
| iq_file_dir | 校正パラメータファイルのパス | 入力 |
| err_cb | エラー コールバック関数 (NULL の場合もあります) | 入力 |
| metas_cb | メタデータのコールバック関数。NULL にすることもできます。 | 入力 |

<!-- Source EN PDF p.28; unit 137 -->

【戻り値】

<!-- Source EN PDF p.28; unit 138 -->

| 戻り値 | 説明 |
|---|---|
| rk_aiq_sys_ctx_t* | AIQコンテキストポインタ |

<!-- Source EN PDF p.29; unit 139 -->

【要件】

<!-- Source EN PDF p.29; unit 140 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.29; unit 141 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.29; unit 142 -->

【注意事項】

<!-- Source EN PDF p.29; unit 143 -->

他の関数呼び出しの前に置く必要があります。

<!-- Source EN PDF p.29; unit 144 -->

#### 3.2.5  rk_aiq_uapi2_sysctl_deinit {#325--rk_aiq_uapi2_sysctl_deinit}

<!-- Source EN PDF p.29; unit 145 -->

【説明】 AIQコンテキストの初期化を解除します。

<!-- Source EN PDF p.29; unit 146 -->

【文法】

<!-- Source EN PDF p.29; unit 147 -->

```text
 void
 rk_aiq_uapi2_sysctl_deinit( rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.29; unit 148 -->

【パラメータ】

<!-- Source EN PDF p.29; unit 149 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.29; unit 150 -->

【戻り値】

<!-- Source EN PDF p.29; unit 151 -->

| 戻り値 | 説明 |
|---|---|
| なし | なし |

<!-- Source EN PDF p.29; unit 152 -->

【要件】

<!-- Source EN PDF p.29; unit 153 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.29; unit 154 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.29; unit 155 -->

【注意事項】

<!-- Source EN PDF p.29; unit 156 -->

AIQ が開始状態にあるときは呼び出すべきではありません。

<!-- Source EN PDF p.29; unit 157 -->

#### 3.2.6  rk_aiq_uapi2_sysctl_prepare {#326--rk_aiq_uapi2_sysctl_prepare}

<!-- Source EN PDF p.29; unit 158 -->

【説明】 AIQの動作環境を準備します。

<!-- Source EN PDF p.29; unit 159 -->

【文法】

<!-- Source EN PDF p.29; unit 160 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_prepare(const rk_aiq_sys_ctx_t* ctx,
                            uint32_t  width,
                            uint32_t  height,
                            rk_aiq_working_mode_t mode);
```

<!-- Source EN PDF p.30; unit 161 -->

【パラメータ】

<!-- Source EN PDF p.30; unit 162 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| 幅 | センサー出力の解像度幅は、検証にのみ使用される | 入力 |
| 高さ | センサー出力の解像度の高さは、検証にのみ使われます。 | 入力 |
| モード | ISP パイプライン動作モード (NORMAL/HDR) | 入力 |

<!-- Source EN PDF p.30; unit 163 -->

【戻り値】

<!-- Source EN PDF p.30; unit 164 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.30; unit 165 -->

【要件】

<!-- Source EN PDF p.30; unit 166 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.30; unit 167 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.30; unit 168 -->

【注意事項】

<!-- Source EN PDF p.30; unit 169 -->

rk_aiq_uapi2_sysctl_start関数の前に呼び出されるべきです。

<!-- Source EN PDF p.30; unit 170 -->

rk_aiq_uapi2_sysctl_start の後にこの関数を呼び出す必要がある場合は、まず rk_aiq_uapi2_sysctl_stop 関数を呼び出して、実行環境を再解釈するために rk_aiq_uapi2_sysctl_prepare を呼び出す。

<!-- Source EN PDF p.30; unit 171 -->

#### 3.2.7  rk_aiq_uapi2_sysctl_start {#327--rk_aiq_uapi2_sysctl_start}

<!-- Source EN PDF p.30; unit 172 -->

【説明】 AIQ制御システムを起動します。 AIQ が開始されると、ISP ドライバーから 3A 統計を継続的に取得し、3A アルゴリズムを実行して、計算された新しいパラメーターを適用します。

<!-- Source EN PDF p.30; unit 173 -->

【文法】

<!-- Source EN PDF p.30; unit 174 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_start(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.30; unit 175 -->

【パラメータ】

<!-- Source EN PDF p.30; unit 176 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.30; unit 177 -->

【戻り値】

<!-- Source EN PDF p.31; unit 178 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.31; unit 179 -->

【要件】

<!-- Source EN PDF p.31; unit 180 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.31; unit 181 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.31; unit 182 -->

【注意事項】

<!-- Source EN PDF p.31; unit 183 -->

rk_aiq_uapi2_sysctl_prepare関数の後に呼び出されるべきです。

<!-- Source EN PDF p.31; unit 184 -->

#### 3.2.8  rk_aiq_uapi2_sysctl_stop {#328--rk_aiq_uapi2_sysctl_stop}

<!-- Source EN PDF p.31; unit 185 -->

【説明】 AIQ制御システムを停止します。

<!-- Source EN PDF p.31; unit 186 -->

【文法】

<!-- Source EN PDF p.31; unit 187 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_stop(const rk_aiq_sys_ctx_t* ctx, bool keep_ext_hw_st);
```

<!-- Source EN PDF p.31; unit 188 -->

【パラメータ】

<!-- Source EN PDF p.31; unit 189 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| keep_ext_hw_st | 停止後、(ircut/cpsl)などの外部デバイスの状態が変更されていないか | 入力 |

<!-- Source EN PDF p.31; unit 190 -->

【戻り値】

<!-- Source EN PDF p.31; unit 191 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.31; unit 192 -->

【要件】

<!-- Source EN PDF p.31; unit 193 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.31; unit 194 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.32; unit 195 -->

#### 3.2.9  rk_aiq_uapi2_sysctl_getStaticMetas {#329--rk_aiq_uapi2_sysctl_getstaticmetas}

<!-- Source EN PDF p.32; unit 196 -->

【説明】 クエリセンサーは解像度やデータ形式などの静的な情報に対応します。

<!-- Source EN PDF p.32; unit 197 -->

【文法】

<!-- Source EN PDF p.32; unit 198 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_getStaticMetas(const char* sns_ent_name,
 rk_aiq_static_info_t* static_info);
```

<!-- Source EN PDF p.32; unit 199 -->

【パラメータ】

<!-- Source EN PDF p.32; unit 200 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sns_ent_name | センサーエンティティ名 | 入力 |
| static_info | 静的情報構造体ポインタ | 出力 |

<!-- Source EN PDF p.32; unit 201 -->

【戻り値】

<!-- Source EN PDF p.32; unit 202 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.32; unit 203 -->

【要件】

<!-- Source EN PDF p.32; unit 204 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.32; unit 205 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.32; unit 206 -->

#### 3.2.10  rk_aiq_uapi2_sysctl_enumStaticMetas {#3210--rk_aiq_uapi2_sysctl_enumstaticmetas}

<!-- Source EN PDF p.32; unit 207 -->

【説明】 AIQで取得した静的情報を列挙します。

<!-- Source EN PDF p.32; unit 208 -->

【文法】

<!-- Source EN PDF p.32; unit 209 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_enumStaticMetas(int index, rk_aiq_static_info_t*
 static_info);
```

<!-- Source EN PDF p.32; unit 210 -->

【パラメータ】

<!-- Source EN PDF p.32; unit 211 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| インデックス | 0から始まるインデックス番号 | 入力 |
| static_info | 静的情報構造体ポインタ | 出力 |

<!-- Source EN PDF p.32; unit 212 -->

【戻り値】

<!-- Source EN PDF p.33; unit 213 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.33; unit 214 -->

【要件】

<!-- Source EN PDF p.33; unit 215 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.33; unit 216 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.33; unit 217 -->

#### 3.2.11  rk_aiq_uapi2_sysctl_enableAxlib {#3211--rk_aiq_uapi2_sysctl_enableaxlib}

<!-- Source EN PDF p.33; unit 218 -->

【説明】 カスタムアルゴリズムライブラリの実行状態を設定します。

<!-- Source EN PDF p.33; unit 219 -->

【文法】

<!-- Source EN PDF p.33; unit 220 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_enableAxlib(const rk_aiq_sys_ctx_t* ctx,
                                const int algo_type,
                                const int lib_id,
                                bool enable);
```

<!-- Source EN PDF p.33; unit 221 -->

【パラメータ】

<!-- Source EN PDF p.33; unit 222 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| algo_type | 操作するアルゴリズムモジュールのタイプ | 入力 |
| lib_id | アルゴリズムライブラリ識別ID | 入力 |
| 有効にする | ステータス設定 | 入力 |

<!-- Source EN PDF p.33; unit 223 -->

【戻り値】

<!-- Source EN PDF p.33; unit 224 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.33; unit 225 -->

【要件】

<!-- Source EN PDF p.33; unit 226 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.33; unit 227 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.33; unit 228 -->

【注意事項】

<!-- Source EN PDF p.33; unit 229 -->

lib_idが現在実行中のアルゴリズムライブラリと同等である場合、この機能は初期化以外の任意の状態で呼び出せます。

<!-- Source EN PDF p.34; unit 230 -->

それ以外の場合、準備された状態にのみ呼び出され、algo_typeが識別するアルゴリズムライブラリは、lib_idによって識別される新しいアルゴリズムライブラリに置き換えられます。

<!-- Source EN PDF p.34; unit 231 -->

#### 3.2.12  rk_aiq_uapi2_sysctl_getAxlibStatus {#3212--rk_aiq_uapi2_sysctl_getaxlibstatus}

<!-- Source EN PDF p.34; unit 232 -->

【説明】 アルゴリズムライブラリの状態を取得します。

<!-- Source EN PDF p.34; unit 233 -->

【文法】

<!-- Source EN PDF p.34; unit 234 -->

```text
 bool
 rk_aiq_uapi2_sysctl_getAxlibStatus(const rk_aiq_sys_ctx_t* ctx,
                                   const int algo_type,
                                   const int lib_id);
```

<!-- Source EN PDF p.34; unit 235 -->

【パラメータ】

<!-- Source EN PDF p.34; unit 236 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| algo_type | 操作するアルゴリズムモジュールのタイプ | 入力 |
| lib_id | アルゴリズムライブラリ識別ID | 入力 |

<!-- Source EN PDF p.34; unit 237 -->

【戻り値】

<!-- Source EN PDF p.34; unit 238 -->

| 戻り値 | 説明 |
|---|---|
| 偽 | シャットダウンステータス |
| 本当の | ステータスを有効にする |

<!-- Source EN PDF p.34; unit 239 -->

【要件】

<!-- Source EN PDF p.34; unit 240 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.34; unit 241 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.34; unit 242 -->

#### 3.2.13  rk_aiq_uapi2_sysctl_getEnabledAxlibCtx {#3213--rk_aiq_uapi2_sysctl_getenabledaxlibctx}

<!-- Source EN PDF p.34; unit 243 -->

【説明】 イネーブルアルゴリズムライブラリのコンテキスト構造体を取得します。

<!-- Source EN PDF p.34; unit 244 -->

【文法】

<!-- Source EN PDF p.34; unit 245 -->

```text
 const RkAiqAlgoContext*
 rk_aiq_uapi2_sysctl_getEnabledAxlibCtx(const rk_aiq_sys_ctx_t* ctx, const int
 algo_type);
```

<!-- Source EN PDF p.34; unit 246 -->

【パラメータ】

<!-- Source EN PDF p.35; unit 247 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| algo_type | 操作するアルゴリズムモジュールのタイプ | 入力 |

<!-- Source EN PDF p.35; unit 248 -->

【戻り値】

<!-- Source EN PDF p.35; unit 249 -->

| 戻り値 | 説明 |
|---|---|
| NULL | 失敗する |
| NULL 以外 | 成功する |

<!-- Source EN PDF p.35; unit 250 -->

【要件】

<!-- Source EN PDF p.35; unit 251 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.35; unit 252 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.35; unit 253 -->

【注意事項】

<!-- Source EN PDF p.35; unit 254 -->

返されたアルゴリズムのコンテキスト struct は内部のプライベート関数によって使用されます。ユーザ定義のアルゴリズムライブラリでは、rk_aiq_uapi2_sysctl_enableAxlib 以降で関数を呼び出す必要があります。そうしないと NULL が返されます。

<!-- Source EN PDF p.35; unit 255 -->

#### 3.2.14  rk_aiq_uapi2_sysctl_setCpsLtCfg {#3214--rk_aiq_uapi2_sysctl_setcpsltcfg}

<!-- Source EN PDF p.35; unit 256 -->

【説明】 フィルライト制御情報を設定します。

<!-- Source EN PDF p.35; unit 257 -->

【文法】

<!-- Source EN PDF p.35; unit 258 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_setCpsLtCfg(const rk_aiq_sys_ctx_t* ctx,
                        rk_aiq_cpsl_cfg_t* cfg);
```

<!-- Source EN PDF p.35; unit 259 -->

【パラメータ】

<!-- Source EN PDF p.35; unit 260 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| CFG | フィルライト構成構造ポインタ | 入力 |

<!-- Source EN PDF p.35; unit 261 -->

【戻り値】

<!-- Source EN PDF p.35; unit 262 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.35; unit 263 -->

【要件】

<!-- Source EN PDF p.36; unit 264 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.36; unit 265 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.36; unit 266 -->

#### 3.2.15  rk_aiq_uapi2_sysctl_getCpsLtInfo {#3215--rk_aiq_uapi2_sysctl_getcpsltinfo}

<!-- Source EN PDF p.36; unit 267 -->

【説明】 フィルライト制御情報を取得します。

<!-- Source EN PDF p.36; unit 268 -->

【文法】

<!-- Source EN PDF p.36; unit 269 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_getCpsLtInfo(const rk_aiq_sys_ctx_t* ctx,
                        rk_aiq_cpsl_info_t* info);
```

<!-- Source EN PDF p.36; unit 270 -->

【パラメータ】

<!-- Source EN PDF p.36; unit 271 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| 情報 | フィルライト構成構造ポインタ | 出力 |

<!-- Source EN PDF p.36; unit 272 -->

【戻り値】

<!-- Source EN PDF p.36; unit 273 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.36; unit 274 -->

【要件】

<!-- Source EN PDF p.36; unit 275 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.36; unit 276 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.36; unit 277 -->

#### 3.2.16  rk_aiq_uapi2_sysctl_queryCpsLtCap {#3216--rk_aiq_uapi2_sysctl_querycpsltcap}

<!-- Source EN PDF p.36; unit 278 -->

【説明】 フィルライトのサポート能力を確認します。

<!-- Source EN PDF p.36; unit 279 -->

【文法】

<!-- Source EN PDF p.36; unit 280 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_queryCpsLtCap(const rk_aiq_sys_ctx_t* ctx,
                        rk_aiq_cpsl_cap_t* cap);
```

<!-- Source EN PDF p.36; unit 281 -->

【パラメータ】

<!-- Source EN PDF p.37; unit 282 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| キャップ | フィルライトは構造体ポインタをクエリする機能をサポートします。 | 出力 |

<!-- Source EN PDF p.37; unit 283 -->

【戻り値】

<!-- Source EN PDF p.37; unit 284 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.37; unit 285 -->

【要件】

<!-- Source EN PDF p.37; unit 286 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.37; unit 287 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.37; unit 288 -->

#### 3.2.17  rk_aiq_uapi2_sysctl_getBindedSnsEntNmByVd {#3217--rk_aiq_uapi2_sysctl_getbindedsnsentnmbyvd}

<!-- Source EN PDF p.37; unit 289 -->

【説明】 ビデオノードに対応するセンサーエンティティ名を問い合わせます。

<!-- Source EN PDF p.37; unit 290 -->

【文法】

<!-- Source EN PDF p.37; unit 291 -->

```text
 const char* rk_aiq_uapi2_sysctl_getBindedSnsEntNmByVd(const char* vd);
```

<!-- Source EN PDF p.37; unit 292 -->

【パラメータ】

<!-- Source EN PDF p.37; unit 293 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ビデオ | ビデオパス (/dev/video20 など) | 入力 |

<!-- Source EN PDF p.37; unit 294 -->

【戻り値】

<!-- Source EN PDF p.37; unit 295 -->

| 戻り値 | 説明 |
|---|---|
| センサーエンティティ名 | 文字列ポインタ |

<!-- Source EN PDF p.37; unit 296 -->

【注意事項】

<!-- Source EN PDF p.37; unit 297 -->

パラメーターは ISPP スケール ノード パスである必要があります。

<!-- Source EN PDF p.37; unit 298 -->

【要件】

<!-- Source EN PDF p.37; unit 299 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.37; unit 300 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.38; unit 301 -->

#### 3.2.18  rk_aiq_uapi2_sysctl_updateIq {#3218--rk_aiq_uapi2_sysctl_updateiq}

<!-- Source EN PDF p.38; unit 302 -->

【説明】 現在使用しているIQパラメータファイルをデータフローを停止することなく動的に更新します。

<!-- Source EN PDF p.38; unit 303 -->

【文法】

<!-- Source EN PDF p.38; unit 304 -->

```text
 XCamReturn rk_aiq_uapi2_sysctl_updateIq(const rk_aiq_sys_ctx_t* sys_ctx, char*
 iqfile);
```

<!-- Source EN PDF p.38; unit 305 -->

【パラメータ】

<!-- Source EN PDF p.38; unit 306 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| iqファイル | 新しい IQ ファイル | 入力 |

<!-- Source EN PDF p.38; unit 307 -->

【戻り値】

<!-- Source EN PDF p.38; unit 308 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.38; unit 309 -->

【注意事項】

<!-- Source EN PDF p.38; unit 310 -->

iqfile はフルパスである必要があります。

<!-- Source EN PDF p.38; unit 311 -->

IQ パラメータを更新しても、HDR と通常の切り替えなどの動作モードを切り替えることができるわけではなく、IQ ファイルの実装を更新することはできません。ただし、一部の機能の切り替えは、昼夜切り替えなど、IQ パラメータの異なる設定を通じて実現できます。切り替えは完全に IQ 設定によって実現されます。

<!-- Source EN PDF p.38; unit 312 -->

IQ を切り替えると、IQ の設定パラメータがユーザー API の設定をオーバーライドします。たとえば、AWB モジュールは IQ モードで手動および自動で設定でき、この機能を実行すると、現在の AWB がどのモードであっても、最終的には新しい IQ のデフォルト設定で上書きされます。

<!-- Source EN PDF p.38; unit 313 -->

【要件】

<!-- Source EN PDF p.38; unit 314 -->

ヘッダファイル: rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.38; unit 315 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.38; unit 316 -->

#### 3.2.19  rk_aiq_uapi2_sysctl_getCrop {#3219--rk_aiq_uapi2_sysctl_getcrop}

<!-- Source EN PDF p.38; unit 317 -->

【説明】 Cropパラメータを取得します。

<!-- Source EN PDF p.38; unit 318 -->

【文法】

<!-- Source EN PDF p.39; unit 319 -->

```text
 XCamReturn
 rk_aiq_uapi2_sysctl_getCrop(const rk_aiq_sys_ctx_t* sys_ctx, rk_aiq_rect_t
 *rect);
```

<!-- Source EN PDF p.39; unit 320 -->

【パラメータ】

<!-- Source EN PDF p.39; unit 321 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 長方形 | クロップパラメータの構造体ポインタ | 出力 |

<!-- Source EN PDF p.39; unit 322 -->

【戻り値】

<!-- Source EN PDF p.39; unit 323 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.39; unit 324 -->

### 3.3 データ型 {#33---data-type}

<!-- Source EN PDF p.39; unit 325 -->

#### 3.3.1  rk_aiq_working_mode_t {#331--rk_aiq_working_mode_t}

<!-- Source EN PDF p.39; unit 326 -->

【説明】 AIQパイプライン動作モード

<!-- Source EN PDF p.39; unit 327 -->

【定義】

<!-- Source EN PDF p.39; unit 328 -->

```text
 typedef enum {
     RK_AIQ_WORKING_MODE_NORMAL,
     RK_AIQ_WORKING_MODE_ISP_HDR2    = 0x10,
     RK_AIQ_WORKING_MODE_ISP_HDR3    = 0x20,
 } rk_aiq_working_mode_t;
```

<!-- Source EN PDF p.39; unit 329 -->

【メンバー】

<!-- Source EN PDF p.39; unit 330 -->

| メンバー名 | 説明 |
|---|---|
| RK_AIQ_WORKING_MODE_NORMAL | ノーマルモード |
| RK_AIQ_WORKING_MODE_ISP_HDR2 | 2フレームHDRモード |
| RK_AIQ_WORKING_MODE_ISP_HDR3 | 3フレームHDRモード |

<!-- Source EN PDF p.39; unit 331 -->

【注意事項】

<!-- Source EN PDF p.39; unit 332 -->

最初にセンサーと AIQ がサポートするモードを問い合わせる必要があります。設定されたモードがサポートされていない場合、設定は無効です。

<!-- Source EN PDF p.40; unit 333 -->

#### 3.3.2  rk_aiq_static_info_t {#332--rk_aiq_static_info_t}

<!-- Source EN PDF p.40; unit 334 -->

【説明】 AIQ静的情報

<!-- Source EN PDF p.40; unit 335 -->

【定義】

<!-- Source EN PDF p.40; unit 336 -->

```text
 typedef struct {
     rk_aiq_sensor_info_t    sensor_info;
     rk_aiq_lens_info_t      lens_info;
     bool has_lens_vcm;
     bool has_fl;
     bool fl_strth_adj_sup;
     bool has_irc;
     bool fl_ir_strth_adj_sup;
 } rk_aiq_static_info_t;
```

<!-- Source EN PDF p.40; unit 337 -->

【メンバー】

<!-- Source EN PDF p.40; unit 338 -->

| メンバー名 | 説明 |
|---|---|
| sensor_info | センサーの名前、サポートされている解像度などの説明。 |
| lens_info | レンズ情報 |
| has_lens_vcm | VCM の有無にかかわらず |
| has_fl | フラッシュあり |
| fl_strth_adj_sup | フラッシュ調整可能 |
| ボル has_irc | IRカットあり |
| ボル fl_ir_strth_adj_sup |  |

<!-- Source EN PDF p.40; unit 339 -->

#### 3.3.3  rk_aiq_sensor_info_t {#333--rk_aiq_sensor_info_t}

<!-- Source EN PDF p.40; unit 340 -->

【説明】 センサー情報

<!-- Source EN PDF p.40; unit 341 -->

【定義】

<!-- Source EN PDF p.40; unit 342 -->

```text
 typedef struct {
     char sensor_name[32];
     rk_frame_fmt_t  support_fmt[SUPPORT_FMT_MAX];
     int32_t num;
     /* binded pp stream media index */
     int8_t binded_strm_media_idx;
 } rk_aiq_sensor_info_t;
```

<!-- Source EN PDF p.40; unit 343 -->

【メンバー】

<!-- Source EN PDF p.41; unit 344 -->

| メンバー名 | 説明 |
|---|---|
| sensor_name | センサーの名前 |
| support_fmt | サポートされている形式 |
| 番号 | サポートされている形式の数 |
| has_fl | フラッシュあり |
| binded_strm_media_idx | センサーが取り付けられているメディアノード番号 |

<!-- Source EN PDF p.41; unit 345 -->

#### 3.3.4  rk_aiq_module_id_t {#334--rk_aiq_module_id_t}

<!-- Source EN PDF p.41; unit 346 -->

【説明】 AIQモジュールID

<!-- Source EN PDF p.41; unit 347 -->

【定義】

<!-- Source EN PDF p.41; unit 348 -->

```text
 typedef enum {
     RK_MODULE_INVAL = 0,
     RK_MODULE_DPCC,
     RK_MODULE_BLS,
     RK_MODULE_LSC,
     RK_MODULE_AWB_GAIN,
     RK_MODULE_CTK,
     RK_MODULE_GOC,
     RK_MODULE_SHARP,
     RK_MODULE_AE,
     RK_MODULE_AWB,
     RK_MODULE_NR,
     RK_MODULE_GIC,
     RK_MODULE_3DLUT,
     RK_MODULE_LDCH,
     RK_MODULE_TNR,
     RK_MODULE_FEC,
     RK_MODULE_MAX
 }rk_aiq_module_id_t;
```

<!-- Source EN PDF p.41; unit 349 -->

【メンバー】

<!-- Source EN PDF p.42; unit 350 -->

| メンバー名 | 説明 |
|---|---|
| RK_MODULE_DPCC | デッドピクセルの検出と補正 |
| RK_MODULE_BLS | 黒レベル |
| RK_MODULE_LSC | レンズの影補正 |
| RK_MODULE_AWB_GAIN | ホワイトバランスゲイン |
| RK_MODULE_CTK | 色補正 |
| RK_MODULE_GOC | ガンマ |
| RK_MODULE_SHARP | 研ぐ |
| RK_MODULE_AE | 露出 |
| RK_MODULE_AWB | ホワイトバランス |
| RK_MODULE_NR | ノイズ除去 |
| RK_MODULE_GIC | グリーンバランス |
| RK_MODULE_3DLUT | 3DLUT |
| RK_MODULE_LDCH | LDCH |
| RK_MODULE_TNR | 3Dノイズ除去 |
| RK_MODULE_FEC | 魚眼補正 |

<!-- Source EN PDF p.42; unit 351 -->

#### 3.3.5  rk_aiq_cpsl_cfg_t {#335--rk_aiq_cpsl_cfg_t}

<!-- Source EN PDF p.42; unit 352 -->

【説明】 フィルライトは情報構造を設定します

<!-- Source EN PDF p.42; unit 353 -->

【定義】

<!-- Source EN PDF p.42; unit 354 -->

```text
 typedef struct rk_aiq_cpsl_cfg_s {
     RKAiqOPMode_t mode;
     rk_aiq_cpsls_t lght_src;
     bool gray_on; /*!< force to gray if light on */
     union {
         struct {
             float sensitivity; /*!< Range [0-100] */
             uint32_t sw_interval; /*!< switch interval time, unit  seconds */
         } a; /*< auto mode */
         struct {
             uint8_t on; /*!< disable 0, enable 1 */
             float strength_led; /*!< Range [0-100] */
             float strength_ir; /*!< Range [0-100] */
         } m; /*!< manual mode */
     } u;
 } rk_aiq_cpsl_cfg_t;
```

<!-- Source EN PDF p.43; unit 355 -->

【メンバー】

<!-- Source EN PDF p.43; unit 356 -->

| メンバー名 | 説明 |
|---|---|
| モード | 作業モード |
| lght_src | 光源の種類 |
| gray_on | ナイトモードに切り替えた後、画像を白黒にカットするかどうか |
| 感度 | 自動モードでのスイッチ感度、範囲 [0,100] |
| sw_interval | 自動モードでの切り替え間隔 (秒単位) |
| に | マニュアルモード時にナイトモードに切り替えるかどうか |
| strength_led | 手動モードの LED 光強度、範囲 [0,100] |
| strength_ir | 手動モードでの赤外線ランプの強度、範囲 [0,100] |

<!-- Source EN PDF p.43; unit 357 -->

#### 3.3.6  rk_aiq_cpsl_info_t {#336--rk_aiq_cpsl_info_t}

<!-- Source EN PDF p.43; unit 358 -->

【説明】 フィルライトは情報構造を問い合わせます

<!-- Source EN PDF p.43; unit 359 -->

【定義】

<!-- Source EN PDF p.43; unit 360 -->

```text
 typedef struct rk_aiq_cpsl_info_s {
     int32_t mode;
     uint8_t on;
     bool gray;
     float strength_led;
     float strength_ir;
     float sensitivity;
     uint32_t sw_interval;
     int32_t lght_src;
 } rk_aiq_cpsl_info_t;
```

<!-- Source EN PDF p.43; unit 361 -->

【メンバー】

<!-- Source EN PDF p.44; unit 362 -->

| メンバー名 | 説明 |
|---|---|
| モード | 作業モード |
| lght_src | 光源の種類 |
| グレー | ナイトモードに切り替えた後、画像を白黒にカットするかどうか |
| 感度 | 自動モードでのスイッチ感度、範囲 [0,100] |
| sw_interval | 自動モードでの切り替え間隔 (秒単位) |
| に | マニュアルモード時にナイトモードに切り替えるかどうか |
| strength_led | 手動モードの LED 光強度、範囲 [0,100] |
| strength_ir | 手動モードでの赤外線ランプの強度、範囲 [0,100] |

<!-- Source EN PDF p.44; unit 363 -->

#### 3.3.7  rk_aiq_cpsl_cap_t {#337--rk_aiq_cpsl_cap_t}

<!-- Source EN PDF p.44; unit 364 -->

【説明】補助光は機能構造をサポートします

<!-- Source EN PDF p.44; unit 365 -->

【定義】

<!-- Source EN PDF p.44; unit 366 -->

```text
 typedef struct rk_aiq_cpsl_cap_s {
     int32_t supported_modes[RK_AIQ_OP_MODE_MAX];
     uint8_t modes_num;
     int32_t supported_lght_src[RK_AIQ_CPSLS_MAX];
     uint8_t lght_src_num;
     rk_aiq_range_t strength_led;
     rk_aiq_range_t sensitivity;
     rk_aiq_range_t strength_ir;
 } rk_aiq_cpsl_cap_t;
```

<!-- Source EN PDF p.44; unit 367 -->

【メンバー】

<!-- Source EN PDF p.44; unit 368 -->

| メンバー名 | 説明 |
|---|---|
| supported_modes | サポートされている動作モード |
| modes_num | サポートされるモードの数 |
| グレー | ナイトモードに切り替えた後、画像を白黒にカットするかどうか |
| supported_lght_src | サポートされている光源 |
| lght_src_num | サポートされる光源の数 |
| strength_led | LEDの強度範囲 |
| 感度 | 感度範囲 |
| strength_ir | 赤外線ランプの強度範囲 |

<!-- Source EN PDF p.45; unit 369 -->

#### 3.3.8  rk_aiq_rect_t {#338--rk_aiq_rect_t}

<!-- Source EN PDF p.45; unit 370 -->

【説明】 クロップパラメータ構造体を定義する

<!-- Source EN PDF p.45; unit 371 -->

【定義】

<!-- Source EN PDF p.45; unit 372 -->

```text
 typedef struct rk_aiq_rect_s {
     int left;
     int top;
     int width;
     int height;
 } rk_aiq_rect_t;
```

<!-- Source EN PDF p.45; unit 373 -->

【メンバー】

<!-- Source EN PDF p.45; unit 374 -->

| メンバー名 | 説明 |
|---|---|
| 左 | 水平出力オフセット |
| トップ | 垂直出力オフセット |
| 幅 | 水平出力サイズ |
| 高さ | 垂直出力サイズ |

<!-- Source EN PDF p.46; unit 375 -->

## 4. . オフラインフレーム加工 {#4---offline-frame-processing}

<!-- Source EN PDF p.46; unit 376 -->

### 4.1 概要 {#41---overview}

<!-- Source EN PDF p.46; unit 377 -->

RKAIQ はオフライン RAW フレーム処理機能を提供します。つまり、RK カスタム RAW フォーマット ファイルは RKAIQ によって解析され、処理のために ISP に送信され、通常の効果を表示できる画像として出力されます。

<!-- Source EN PDF p.46; unit 378 -->

注: オフライン フレーム処理機能はテストされていません。

<!-- Source EN PDF p.46; unit 379 -->

### 4.2 機能ブロック図 {#42---functional-block-diagram}

<!-- Source EN PDF p.46; unit 380 -->

![オリジナル技術図 - PDF p.46](/docs/rockchip-isp30-development/assets/en-p046-X802.webp)

<!-- Source EN PDF p.46; unit 381 -->

オフラインフレーム処理のブロック図

<!-- Source EN PDF p.46; unit 382 -->

### 4.3 機能の説明 {#43---description-of-the-feature}

<!-- Source EN PDF p.46; unit 383 -->

RK-RAWファイル入力をサポートします。ファイル入力インターフェイスでは、ファイルの処理が完了して出力が成功するまで、呼び出しプロセスはブロックされます。

<!-- Source EN PDF p.46; unit 384 -->

RK-RAWバッファ入力、非同期処理モードをサポートします。バッファ入力インターフェイスを使用すると、呼び出しプロセスはブロックされず、バッファ処理の完了後にコールバック関数 (登録されたコールバック関数がある場合) が呼び出されます。

<!-- Source EN PDF p.47; unit 385 -->

RK-RAWバッファ入力、同期処理モードをサポート。バッファ入力インターフェイスを使用すると、バッファ処理が完了して出力が成功するまで、呼び出しプロセスはブロックされます。

<!-- Source EN PDF p.47; unit 386 -->

### 4.4 RK-RAW フォーマットの説明 {#44---rk-raw-format-description}

<!-- Source EN PDF p.47; unit 387 -->

RK RAW ファイル形式のドキュメントを参照してください。

<!-- Source EN PDF p.47; unit 388 -->

### 4.5 サポートされている RAW 形式 {#45---supported-raw-formats}

<!-- Source EN PDF p.47; unit 389 -->

raw8/raw10/raw12 をサポートし、BGGR/GBRG/GRBG/RGGB の 4 つのベイヤー形式をサポートします。

<!-- Source EN PDF p.47; unit 390 -->

### 4.6 APIリファレンス {#46---api-reference}

<!-- Source EN PDF p.47; unit 391 -->

### 4.7 データ構造 {#47---data-structures}

<!-- Source EN PDF p.47; unit 392 -->

### 4.8 考慮事項 {#48---considerations}

<!-- Source EN PDF p.47; unit 393 -->

RK の未加工データ処理機能を使用して、AIQ コンテキストを作成するとき、rk_aiq_uapi2_sysctl_init インターフェイスの sns_ent_name のパラメーターは "FakeCamera" でなければなりません。

<!-- Source EN PDF p.47; unit 394 -->

生データの処理は、IQ XML 効果ファイルに依存し、XML ファイルの解像度は、RK の生フレームデータと同じ解像度で生成されるべきです。効果ファイルは FakeCamera.xml という名前で、XML ファイルの読み込みパスに配置する必要があります。

<!-- Source EN PDF p.47; unit 395 -->

### 4.9 参考例 {#49---reference-example}

<!-- Source EN PDF p.47; unit 396 -->

オフラインフレーム処理APIの使い方の詳細については、rkisp_demoを参照してください。パスはYOUR_SDK_DIR/external/camera_engine_rkaiq/rkisp_demoです。

<!-- Source EN PDF p.48; unit 397 -->

## 5. .. カメラグループ {#5---camera-group}

<!-- Source EN PDF p.48; unit 398 -->

### 5.1 概要 {#51---overview}

<!-- Source EN PDF p.48; unit 399 -->

たとえば、サラウンドビューなどのアプリケーションシナリオでは、複数のカメラをグループ化して一元管理し、露出などのパラメータを統一して設定する必要があります。グループを作成して、複数のカメラを同じグループに分類できます。カメラ グループ API は、特に指定がない限り、単一カメラの AIQ API に基づいて実装されます。単一 AIQ に適用される API はカメラ グループにも適用され、AIQ の内部実装は、渡されたコンテキストの種類に応じてリクエストをカメラ グループまたは単一カメラに分配します。

<!-- Source EN PDF p.48; unit 400 -->

#### 5.1.1  rk_aiq_uapi2_camgroup_create {#511--rk_aiq_uapi2_camgroup_create}

<!-- Source EN PDF p.48; unit 401 -->

【説明】 カメラグループを作成すると、カメラごとに個別のAIQ ctxを作成し、グループCtxに引き継いで管理します。

<!-- Source EN PDF p.48; unit 402 -->

【文法】

<!-- Source EN PDF p.48; unit 403 -->

```text
 rk_aiq_camgroup_ctx_t*
 rk_aiq_uapi2_camgroup_create (rk_aiq_camgroup_instance_cfg_t* cfg);
```

<!-- Source EN PDF p.48; unit 404 -->

【パラメータ】

<!-- Source EN PDF p.48; unit 405 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| CFG | パラメータを設定する | 入力 |

<!-- Source EN PDF p.48; unit 406 -->

【戻り値】

<!-- Source EN PDF p.48; unit 407 -->

| 戻り値 | 説明 |
|---|---|
| rk_aiq_camgroup_ctx_t* | グループランタイム |
| NULL | 失敗する |

<!-- Source EN PDF p.48; unit 408 -->

【要望】

<!-- Source EN PDF p.48; unit 409 -->

ヘッダファイル：rk_aiq_user_api2_camgroup.h

<!-- Source EN PDF p.48; unit 410 -->

ライブラリファイル：librkaiq.so

<!-- Source EN PDF p.48; unit 411 -->

【注意事項】

<!-- Source EN PDF p.48; unit 412 -->

rk_aiq_uapi2_sysctl_init とは異なる rk_aiq_uapi2_sysctl_init は、単一のカメラで AIQ のランタイム環境を作成します。 rk_aiq_uapi2_sysctl_init を使用して、実行中のセンサーエンティティティティティを作成し、もはや rk_aiq_uapi2_camgroup_create を使用してグループランタイムとその逆を作成します。

<!-- Source EN PDF p.49; unit 413 -->

デフォルトのIQシーンは通常の日なので、HDRや他のモードを使用する必要がある場合は、事前にrk_aiq_uapi2_sysctl_preInit_sceneを使用して設定する必要があります。

<!-- Source EN PDF p.49; unit 414 -->

#### 5.1.2  rk_aiq_uapi2_camgroup_prepare {#512--rk_aiq_uapi2_camgroup_prepare}

<!-- Source EN PDF p.49; unit 415 -->

【説明】選択したパイプラインモードによると、初期化パラメータが生成され、パイプラインが作成されます。各カメラの AIQ ctx に対応した rk_aiq_uapi2_sysctl_prepare が呼び出されます。

<!-- Source EN PDF p.49; unit 416 -->

【文法】

<!-- Source EN PDF p.49; unit 417 -->

```text
 XCamReturn
 rk_aiq_uapi2_camgroup_prepare (rk_aiq_camgroup_ctx_t* camgroup_ctx,
 rk_aiq_working_mode_t mode);
```

<!-- Source EN PDF p.49; unit 418 -->

【パラメータ】

<!-- Source EN PDF p.49; unit 419 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| camgroup_ctx | グループランタイム | 入力 |
| モード | パイプライン動作モード | 入力 |

<!-- Source EN PDF p.49; unit 420 -->

【戻り値】

<!-- Source EN PDF p.49; unit 421 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功する |
| 非0 | エラーコードを参照 |

<!-- Source EN PDF p.49; unit 422 -->

【要望】

<!-- Source EN PDF p.49; unit 423 -->

ヘッダファイル：rk_aiq_user_api2_camgroup.h ライブラリファイル：librkaiq.so

<!-- Source EN PDF p.49; unit 424 -->

#### 5.1.3  rk_aiq_uapi2_camgroup_start {#513--rk_aiq_uapi2_camgroup_start}

<!-- Source EN PDF p.49; unit 425 -->

【説明】カメラグループを実行します。各カメラのAIQ ctxに対応したrk_aiq_uapi2_sysctl_startが呼び出されます。

<!-- Source EN PDF p.49; unit 426 -->

【文法】

<!-- Source EN PDF p.49; unit 427 -->

```text
 XCamReturn
 rk_aiq_uapi2_camgroup_start (rk_aiq_camgroup_ctx_t* camgroup_ctx);
```

<!-- Source EN PDF p.49; unit 428 -->

【パラメータ】

<!-- Source EN PDF p.50; unit 429 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| camgroup_ctx | グループランタイム | 入力 |

<!-- Source EN PDF p.50; unit 430 -->

【戻り値】

<!-- Source EN PDF p.50; unit 431 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功する |
| 非0 | 失敗しました。エラーコードを参照してください |

<!-- Source EN PDF p.50; unit 432 -->

【要望】

<!-- Source EN PDF p.50; unit 433 -->

ヘッダファイル：rk_aiq_user_api2_camgroup.h ライブラリファイル：librkaiq.so

<!-- Source EN PDF p.50; unit 434 -->

#### 5.1.4  rk_aiq_uapi2_camgroup_stop {#514--rk_aiq_uapi2_camgroup_stop}

<!-- Source EN PDF p.50; unit 435 -->

【説明】カメラグループをストップ。各カメラのAIQ ctxに対応したrk_aiq_uapi2_sysctl_stopが呼び出されます。

<!-- Source EN PDF p.50; unit 436 -->

【文法】

<!-- Source EN PDF p.50; unit 437 -->

```text
 XCamReturn
 rk_aiq_uapi2_camgroup_stop (rk_aiq_camgroup_ctx_t* camgroup_ctx);
```

<!-- Source EN PDF p.50; unit 438 -->

【パラメータ】

<!-- Source EN PDF p.50; unit 439 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| camgroup_ctx | グループランタイム | 入力 |

<!-- Source EN PDF p.50; unit 440 -->

【戻り値】

<!-- Source EN PDF p.50; unit 441 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功する |
| 非0 | 失敗しました。エラーコードを参照してください |

<!-- Source EN PDF p.50; unit 442 -->

【要望】

<!-- Source EN PDF p.50; unit 443 -->

ヘッダファイル：rk_aiq_user_api2_camgroup.h ライブラリファイル：librkaiq.so

<!-- Source EN PDF p.51; unit 444 -->

#### 5.1.5  rk_aiq_uapi2_camgroup_destroy {#515--rk_aiq_uapi2_camgroup_destroy}

<!-- Source EN PDF p.51; unit 445 -->

【説明】カメラグループを破壊する。各カメラのAIQ ctxに対応したrk_aiq_uapi2_sysctl_deinitが呼び出される。

<!-- Source EN PDF p.51; unit 446 -->

【文法】

<!-- Source EN PDF p.51; unit 447 -->

```text
 XCamReturn
 rk_aiq_uapi2_camgroup_destroy (rk_aiq_camgroup_ctx_t* camgroup_ctx);
```

<!-- Source EN PDF p.51; unit 448 -->

【パラメータ】

<!-- Source EN PDF p.51; unit 449 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| camgroup_ctx | グループランタイム | 入力 |

<!-- Source EN PDF p.51; unit 450 -->

【戻り値】

<!-- Source EN PDF p.51; unit 451 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功する |
| 非0 | 失敗しました。エラーコードを参照してください |

<!-- Source EN PDF p.51; unit 452 -->

【要望】

<!-- Source EN PDF p.51; unit 453 -->

ヘッダファイル：rk_aiq_user_api2_camgroup.h ライブラリファイル：librkaiq.so

<!-- Source EN PDF p.51; unit 454 -->

#### 5.1.6  rk_aiq_uapi2_camgroup_getOverlapMap {#516--rk_aiq_uapi2_camgroup_getoverlapmap}

<!-- Source EN PDF p.51; unit 455 -->

【説明】 サラウンドビューシナリオにおいて、CameraGroupコンテキストから各カメラの重なり領域情報を取得します。

<!-- Source EN PDF p.51; unit 456 -->

【文法】

<!-- Source EN PDF p.51; unit 457 -->

```text
 struct RK_PS_SrcOverlapMap*
 rk_aiq_uapi2_camgroup_getOverlapMap (rk_aiq_camgroup_ctx_t* camgroup_ctx);
```

<!-- Source EN PDF p.51; unit 458 -->

【パラメータ】

<!-- Source EN PDF p.51; unit 459 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| camgroup_ctx | グループランタイム | 入力 |

<!-- Source EN PDF p.51; unit 460 -->

【戻り値】

<!-- Source EN PDF p.52; unit 461 -->

| 戻り値 | 説明 |
|---|---|
| RK_PS_SrcOverlapMap*を指示して下さい | 重複領域情報構造体ポインタ |
| NULL | 失敗する |

<!-- Source EN PDF p.52; unit 462 -->

【要望】

<!-- Source EN PDF p.52; unit 463 -->

ヘッダファイル：rk_aiq_user_api2_camgroup.h ライブラリファイル：librkaiq.so

<!-- Source EN PDF p.52; unit 464 -->

#### 5.1.7  rk_aiq_uapi2_camgroup_getOverlapMap {#517--rk_aiq_uapi2_camgroup_getoverlapmap}

<!-- Source EN PDF p.52; unit 465 -->

【説明】 サラウンドビューシナリオにおいて、各カメラの重なり領域情報をファイルから取得できます。

<!-- Source EN PDF p.52; unit 466 -->

【文法】

<!-- Source EN PDF p.52; unit 467 -->

```text
 XCamReturn
 rk_aiq_uapi2_camgroup_getOverlapMap_from_file (const char* map_file,
                                                             struct
 RK_PS_SrcOverlapMap** overlapMap);
```

<!-- Source EN PDF p.52; unit 468 -->

【パラメータ】

<!-- Source EN PDF p.52; unit 469 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| map_file | 重複した情報を格納するファイル | 入力 |
| overlapMap | 取得した重複情報を格納 | 入力，出力 |

<!-- Source EN PDF p.52; unit 470 -->

【戻り値】

<!-- Source EN PDF p.52; unit 471 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功する |
| 非0 | 失敗しました。エラーコードを参照してください |

<!-- Source EN PDF p.52; unit 472 -->

【要望】

<!-- Source EN PDF p.52; unit 473 -->

ヘッダファイル：rk_aiq_user_api2_camgroup.h ライブラリファイル：librkaiq.so

<!-- Source EN PDF p.52; unit 474 -->

#### 5.1.8  rk_aiq_uapi2_camgroup_getAiqCtxBySnsNm {#518--rk_aiq_uapi2_camgroup_getaiqctxbysnsnm}

<!-- Source EN PDF p.52; unit 475 -->

【説明】 グループ内のSensorエンティティ名を使用して、単一のカメラのAIQコンテキストを取得します。

<!-- Source EN PDF p.52; unit 476 -->

【文法】

<!-- Source EN PDF p.53; unit 477 -->

```text
 rk_aiq_sys_ctx_t*
 rk_aiq_uapi2_camgroup_getAiqCtxBySnsNm (rk_aiq_camgroup_ctx_t* camgroup_ctx,
 const char* sns_entity_name);
```

<!-- Source EN PDF p.53; unit 478 -->

【パラメータ】

<!-- Source EN PDF p.53; unit 479 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| camgroup_ctx | グループランタイム | 入力 |
| sns_entity_name | グループ内のセンサー エンティティの名前 | 入力 |

<!-- Source EN PDF p.53; unit 480 -->

【戻り値】

<!-- Source EN PDF p.53; unit 481 -->

| 戻り値 | 説明 |
|---|---|
| rk_aiq_sys_ctx_t* | 取得したAIQ実行環境 |
| NULL | 失敗する |

<!-- Source EN PDF p.53; unit 482 -->

【要望】

<!-- Source EN PDF p.53; unit 483 -->

ヘッダファイル：rk_aiq_user_api2_camgroup.h ライブラリファイル：librkaiq.so

<!-- Source EN PDF p.53; unit 484 -->

#### 5.1.9  rk_aiq_uapi2_camgroup_getCamInfos {#519--rk_aiq_uapi2_camgroup_getcaminfos}

<!-- Source EN PDF p.53; unit 485 -->

【説明】 センサーエンティティの名前など、グループ内のカメラに関する情報を取得します。

<!-- Source EN PDF p.53; unit 486 -->

【文法】

<!-- Source EN PDF p.53; unit 487 -->

```text
 XCamReturn
 rk_aiq_uapi2_camgroup_getCamInfos (rk_aiq_camgroup_ctx_t* camgroup_ctx,
                    rk_aiq_camgroup_camInfos_t* camInfos);
```

<!-- Source EN PDF p.53; unit 488 -->

【パラメータ】

<!-- Source EN PDF p.53; unit 489 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| camgroup_ctx | グループランタイム | 入力 |
| camInfos | グループ内のカメラに関する情報を取得しました | 出力 |

<!-- Source EN PDF p.53; unit 490 -->

【戻り値】

<!-- Source EN PDF p.53; unit 491 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功する |
| 非0 | 失敗しました。エラーコードを参照してください |

<!-- Source EN PDF p.54; unit 492 -->

【要望】

<!-- Source EN PDF p.54; unit 493 -->

ヘッダファイル：rk_aiq_user_api2_camgroup.h ライブラリファイル：librkaiq.so

<!-- Source EN PDF p.54; unit 494 -->

#### 5.1.10  rk_aiq_uapi2_camgroup_bind {#5110--rk_aiq_uapi2_camgroup_bind}

<!-- Source EN PDF p.54; unit 495 -->

【説明】 予約済みのインターフェースであり、実装されていません。

<!-- Source EN PDF p.54; unit 496 -->

#### 5.1.11  rk_aiq_uapi2_camgroup_unbind {#5111--rk_aiq_uapi2_camgroup_unbind}

<!-- Source EN PDF p.54; unit 497 -->

【説明】 予約済みのインターフェースであり、実装されていません。

<!-- Source EN PDF p.54; unit 498 -->

### 5.2 データ構造 {#52---data-structure}

<!-- Source EN PDF p.54; unit 499 -->

#### 5.2.1  rk_aiq_camgroup_instance_cfg_t {#521--rk_aiq_camgroup_instance_cfg_t}

<!-- Source EN PDF p.54; unit 500 -->

【図解】Carmelaghrup 設定パラメータ

<!-- Source EN PDF p.54; unit 501 -->

【定義】

<!-- Source EN PDF p.54; unit 502 -->

```text
   typedef struct rk_aiq_camgroup_instance_cfg_s {
       const char* sns_ent_nm_array[RK_AIQ_CAM_GROUP_MAX_CAMS];
       int sns_num;
       const char* config_file_dir;
        /* followings are relative path to config_file_dir */
        const char* single_iq_file;
        const char* group_iq_file;
        const char* overlap_map_file;
    } rk_aiq_camgroup_instance_cfg_t;
```

<!-- Source EN PDF p.54; unit 503 -->

【メンバー】

<!-- Source EN PDF p.55; unit 504 -->

| メンバー名 | 説明 |
|---|---|
| sns_ent_nm_array | グループによって管理されるセンサー エンティティ配列に追加する必要があります |
| sns_num | グループに追加する必要があるセンサー エンティティの数 |
| config_file_dir | IQ ファイルのパスを指定します |
| single_iq_file | NULL の IQ ファイル名を指定し、NULL は AIQ によって自動的に選択されます。 |
| group_iq_file | カメラ グループの指定された IQ 構成ファイルは現在使用されていません |
| overlap_map_file | カメラオーバーラップ情報ファイルを指定します。NULL を指定できます。 |

<!-- Source EN PDF p.55; unit 505 -->

#### 5.2.2  rk_aiq_camgroup_camInfos_t {#522--rk_aiq_camgroup_caminfos_t}

<!-- Source EN PDF p.55; unit 506 -->

【図解】カメラグループの各カメラの情報

<!-- Source EN PDF p.55; unit 507 -->

【定義】

<!-- Source EN PDF p.55; unit 508 -->

```text
    typedef struct rk_aiq_camgroup_camInfos_s {
        int valid_sns_num;
        const char* sns_ent_nm[RK_AIQ_CAM_GROUP_MAX_CAMS];
        int sns_camPhyId[RK_AIQ_CAM_GROUP_MAX_CAMS];
   } rk_aiq_camgroup_camInfos_t;
```

<!-- Source EN PDF p.55; unit 509 -->

【メンバー】

<!-- Source EN PDF p.55; unit 510 -->

| メンバー名 | 説明 |
|---|---|
| valid_sns_num | グループに含まれるセンサー エンティティの数 |
| sns_ent_nm | グループ内に含まれるセンサー エンティティ名の配列 |
| sns_camPhyId | グループに含まれるセンサー エンティティに対応する物理 ID の配列 |

<!-- Source EN PDF p.55; unit 511 -->

#### 5.2.3 は RK_PS_SrcOverlapMap を指示します {#523--struct-rk_ps_srcoverlapmap}

<!-- Source EN PDF p.55; unit 512 -->

【図解】カメラの重なる領域を定義する

<!-- Source EN PDF p.55; unit 513 -->

【定義】

<!-- Source EN PDF p.55; unit 514 -->

```text
        struct RK_PS_SrcOverlapMap
      {
            char versionInfo[64];
            RK_PS_SrcOverlapPosition srcOverlapPositon[8];
            unsigned char overlapMap[15 * 15 * 8];
        };
```

<!-- Source EN PDF p.56; unit 515 -->

【メンバー】

<!-- Source EN PDF p.56; unit 516 -->

| メンバー名 | 説明 |
|---|---|
| versionInfo | バージョン情報 |
| srcOverlapPositon | 各カメラの回転方向は 0、90、180、270 度です。 |
| overlapMap | 8カメラの統計ブロックの各統計情報には以下のとおりです。各カメラの統計データが15*15列、合計8カメラ(0〜7)で、実際に8カメラ未満の場合、対応する位置は0で満たされています。 8カメラの最初の行を保存した後、行で保存します。 など。 値範囲は0〜255で、完全に非重複である場合、値は0です。そして、完全にオーバーラップしている場合、値は255です。部分的なオーバーラップは比例カメラ0行0に従って補間されます。カメラ1行0。カメラ2行0。カメラ3行0。カメラ4行0。カメラ5 0。カメラ6行0。カメラ7行0。カメラ0;カメラ0行1;カメラ1行1;カメラ1行1;カメラ2行1;カメラ3行1行1;カメラ3行1行1行1;カメラ3行1行1行1行3行3行3行1行;カメラ3行1行1行1行; camera4 行 1; カメラ5 行 1; カメラ6 行 1; カメラ7 行 1; ...... カメラ0 行 14; カメラ1 行 14; カメラ2 行 14; カメラ3 行 14; カメラ4 行 14; カメラ5 行 14; カメラ6 行 14; カメラ7 行 14; |

<!-- Source EN PDF p.57; unit 517 -->

## 6. .. ツイート {#6---ae}

<!-- Source EN PDF p.57; unit 518 -->

### 6.1 概要 {#61---overview}

<!-- Source EN PDF p.57; unit 519 -->

AE モジュールは、自動測光システムに従って現在の画像の露出を取得し、レンズの絞り、センサーのシャッター、ゲインを自動的に設定して最高の画質を得る機能を実現します。

<!-- Source EN PDF p.57; unit 520 -->

### 6.2 重要な概念 {#62---important-concepts}

<!-- Source EN PDF p.57; unit 521 -->

露光時間: センサーが電荷を蓄積する時間は、センサーのピクセルが露光されてから電荷が読み取られるまでの時間です。

<!-- Source EN PDF p.57; unit 522 -->

露出ゲイン: センサーの出力電荷の合計増幅率、一般的にはデジタル ゲインとアナログ ゲインですが、アナログ ゲインの方がノイズがわずかに少ないため、一般的にはアナログ ゲインが推奨されます。

<!-- Source EN PDF p.57; unit 523 -->

絞り: 絞りは、有効絞りのサイズを変更できるレンズ内の機構です。

<!-- Source EN PDF p.57; unit 524 -->

アンチフリッカー: ランプの電源周波数とセンサーのフレーム レートの不一致によって引き起こされる画像のちらつきは、通常、露光時間を制限し、センサーのフレーム レートを変更することで解決されます。

<!-- Source EN PDF p.57; unit 525 -->

### 6.3 機能の説明 {#63---description-of-the-feature}

<!-- Source EN PDF p.57; unit 526 -->

AE モジュールは、AE 統計と AE 制御戦略のアルゴリズムで構成されます。

<!-- Source EN PDF p.57; unit 527 -->

### 6.4 機能レベルの API リファレンス {#64---feature-level-api-reference}

<!-- Source EN PDF p.57; unit 528 -->

#### 6.4.1  rk_aiq_uapi2_setAeLock {#641--rk_aiq_uapi2_setaelock}

<!-- Source EN PDF p.57; unit 529 -->

【説明】

<!-- Source EN PDF p.57; unit 530 -->

AE露出ロック機能を設定します。

<!-- Source EN PDF p.57; unit 531 -->

【文法】

<!-- Source EN PDF p.57; unit 532 -->

```text
 XCamReturn rk_aiq_uapi2_setAeLock（const rk_aiq_sys_ctx_t* ctx, bool on);
```

<!-- Source EN PDF p.57; unit 533 -->

【パラメータ】

<!-- Source EN PDF p.57; unit 534 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| に | ロックイネーブル | 入力 |

<!-- Source EN PDF p.58; unit 535 -->

【戻り値】

<!-- Source EN PDF p.58; unit 536 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 |  |

<!-- Source EN PDF p.58; unit 537 -->

#### 6.4.2  rk_aiq_uapi2_setExpMode {#642--rk_aiq_uapi2_setexpmode}

<!-- Source EN PDF p.58; unit 538 -->

【説明】 露出モードを設定し、自動露出と手動露出の設定をサポートします。

<!-- Source EN PDF p.58; unit 539 -->

【文法】

<!-- Source EN PDF p.58; unit 540 -->

```text
 XCamReturn rk_aiq_uapi2_setExpMode(const rk_aiq_sys_ctx_t* ctx, opMode_t mode);
```

<!-- Source EN PDF p.58; unit 541 -->

【パラメータ】

<!-- Source EN PDF p.58; unit 542 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| モード | 露出モード | 入力 |

<!-- Source EN PDF p.58; unit 543 -->

【戻り値】

<!-- Source EN PDF p.58; unit 544 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.58; unit 545 -->

【注意事項】

<!-- Source EN PDF p.58; unit 546 -->

露出モードが手動モードに切られた場合のゲインと露光時間は、画像効果ファイルで定義された初期値を使用します。マニュアルモードを切り替えながら露出値を設定する必要がある場合は、rk_aiq_uapi2_setManualExpインターフェイスを使用できます。

<!-- Source EN PDF p.58; unit 547 -->

【要件】

<!-- Source EN PDF p.58; unit 548 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.58; unit 549 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.58; unit 550 -->

#### 6.4.3  rk_aiq_uapi2_getExpMode {#643--rk_aiq_uapi2_getexpmode}

<!-- Source EN PDF p.58; unit 551 -->

【説明】 露出モードを取得します。

<!-- Source EN PDF p.58; unit 552 -->

【文法】

<!-- Source EN PDF p.59; unit 553 -->

```text
 XCamReturn rk_aiq_uapi2_getExpMode(const rk_aiq_sys_ctx_t* ctx, opMode_t *mode);
```

<!-- Source EN PDF p.59; unit 554 -->

【パラメータ】

<!-- Source EN PDF p.59; unit 555 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| モード | 露出モード | 出力 |

<!-- Source EN PDF p.59; unit 556 -->

【戻り値】

<!-- Source EN PDF p.59; unit 557 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.59; unit 558 -->

【要件】

<!-- Source EN PDF p.59; unit 559 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.59; unit 560 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.59; unit 561 -->

#### 6.4.4  rk_aiq_uapi2_setManualExp {#644--rk_aiq_uapi2_setmanualexp}

<!-- Source EN PDF p.59; unit 562 -->

【説明】 マニュアル露出モードを使用して、ゲインと露出時間を設定します。

<!-- Source EN PDF p.59; unit 563 -->

【文法】

<!-- Source EN PDF p.59; unit 564 -->

```text
 XCamReturn rk_aiq_uapi2_setManualExp(const rk_aiq_sys_ctx_t* ctx, float gain,
 float time);
```

<!-- Source EN PDF p.59; unit 565 -->

【パラメータ】

<!-- Source EN PDF p.59; unit 566 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| ゲイン | 露出ゲイン | 入力 |
| 時間 | 露光時間 | 入力 |

<!-- Source EN PDF p.59; unit 567 -->

【戻り値】

<!-- Source EN PDF p.59; unit 568 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.59; unit 569 -->

【要件】

<!-- Source EN PDF p.60; unit 570 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.60; unit 571 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.60; unit 572 -->

#### 6.4.5  rk_aiq_uapi2_setExpGainRange {#645--rk_aiq_uapi2_setexpgainrange}

<!-- Source EN PDF p.60; unit 573 -->

【説明】\*\* ゲインレンジを設定します。

<!-- Source EN PDF p.60; unit 574 -->

【文法】

<!-- Source EN PDF p.60; unit 575 -->

```text
 XCamReturn rk_aiq_uapi2_setExpGainRange(const rk_aiq_sys_ctx_t* ctx, paRange_t
 *gain);
```

<!-- Source EN PDF p.60; unit 576 -->

【パラメータ】

<!-- Source EN PDF p.60; unit 577 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| ゲイン | 露出ゲイン範囲 | 入力 |

<!-- Source EN PDF p.60; unit 578 -->

【戻り値】

<!-- Source EN PDF p.60; unit 579 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.60; unit 580 -->

【要件】

<!-- Source EN PDF p.60; unit 581 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.60; unit 582 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.60; unit 583 -->

#### 6.4.6  rk_aiq_uapi2_getExpGainRange {#646--rk_aiq_uapi2_getexpgainrange}

<!-- Source EN PDF p.60; unit 584 -->

【説明】 ゲイン範囲を取得します。

<!-- Source EN PDF p.60; unit 585 -->

【文法】

<!-- Source EN PDF p.60; unit 586 -->

```text
 XCamReturn rk_aiq_uapi2_getExpGainRange(const rk_aiq_sys_ctx_t* ctx, paRange_t
 *gain);
```

<!-- Source EN PDF p.60; unit 587 -->

【パラメータ】

<!-- Source EN PDF p.61; unit 588 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| ゲイン | 露出ゲイン範囲 | 出力 |

<!-- Source EN PDF p.61; unit 589 -->

【戻り値】

<!-- Source EN PDF p.61; unit 590 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.61; unit 591 -->

【要件】

<!-- Source EN PDF p.61; unit 592 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.61; unit 593 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.61; unit 594 -->

#### 6.4.7  rk_aiq_uapi2_setExpTimeRange {#647--rk_aiq_uapi2_setexptimerange}

<!-- Source EN PDF p.61; unit 595 -->

【説明】 露光時間の範囲を設定します。

<!-- Source EN PDF p.61; unit 596 -->

【文法】

<!-- Source EN PDF p.61; unit 597 -->

```text
 XCamReturn rk_aiq_uapi2_setExpTimeRange(const rk_aiq_sys_ctx_t* ctx, paRange_t
 *time);
```

<!-- Source EN PDF p.61; unit 598 -->

【パラメータ】

<!-- Source EN PDF p.61; unit 599 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 時間 | 露光時間範囲 | 入力 |

<!-- Source EN PDF p.61; unit 600 -->

【戻り値】

<!-- Source EN PDF p.61; unit 601 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.61; unit 602 -->

【要件】

<!-- Source EN PDF p.61; unit 603 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.61; unit 604 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.62; unit 605 -->

#### 6.4.8  rk_aiq_uapi2_getExpTimeRange {#648--rk_aiq_uapi2_getexptimerange}

<!-- Source EN PDF p.62; unit 606 -->

【説明】 露光時間範囲を取得します。

<!-- Source EN PDF p.62; unit 607 -->

【文法】

<!-- Source EN PDF p.62; unit 608 -->

```text
 XCamReturn rk_aiq_uapi2_getExpTimeRange(const rk_aiq_sys_ctx_t* ctx, paRange_t
 *time);
```

<!-- Source EN PDF p.62; unit 609 -->

【パラメータ】

<!-- Source EN PDF p.62; unit 610 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 時間 | 露光時間範囲 | 出力 |

<!-- Source EN PDF p.62; unit 611 -->

【戻り値】

<!-- Source EN PDF p.62; unit 612 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.62; unit 613 -->

【要件】

<!-- Source EN PDF p.62; unit 614 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.62; unit 615 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.62; unit 616 -->

#### 6.4.9  rk_aiq_uapi2_setBLCMode {#649--rk_aiq_uapi2_setblcmode}

<!-- Source EN PDF p.62; unit 617 -->

【説明】 逆光補正スイッチ、ロケール。

<!-- Source EN PDF p.62; unit 618 -->

【文法】

<!-- Source EN PDF p.62; unit 619 -->

```text
 XCamReturn rk_aiq_uapi2_setBLCMode(const rk_aiq_sys_ctx_t* ctx, bool on,
 aeMeasAreaType_t areaType);
```

<!-- Source EN PDF p.62; unit 620 -->

【パラメータ】

<!-- Source EN PDF p.62; unit 621 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| に | スイッチ | 入力 |
| areaType | 補償エリア選択 | 入力 |

<!-- Source EN PDF p.62; unit 622 -->

【戻り値】

<!-- Source EN PDF p.63; unit 623 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.63; unit 624 -->

【注意事項】

<!-- Source EN PDF p.63; unit 625 -->

このインターフェイスはリニア モードでのみ使用できます。

<!-- Source EN PDF p.63; unit 626 -->

【要件】

<!-- Source EN PDF p.63; unit 627 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.63; unit 628 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.63; unit 629 -->

#### 6.4.10  rk_aiq_uapi2_setBLCStrength {#6410--rk_aiq_uapi2_setblcstrength}

<!-- Source EN PDF p.63; unit 630 -->

【説明】 暗い部分を設定して輝度を上げます。

<!-- Source EN PDF p.63; unit 631 -->

【文法】

<!-- Source EN PDF p.63; unit 632 -->

```text
 XCamReturn rk_aiq_uapi2_setBLCStrength(const rk_aiq_sys_ctx_t* ctx, int
 strength);
```

<!-- Source EN PDF p.63; unit 633 -->

【パラメータ】

<!-- Source EN PDF p.63; unit 634 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| 強さ | ブースト強度、範囲 [1,100] | 入力 |

<!-- Source EN PDF p.63; unit 635 -->

【戻り値】

<!-- Source EN PDF p.63; unit 636 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.63; unit 637 -->

【注意事項】

<!-- Source EN PDF p.63; unit 638 -->

このインターフェイスはリニア モードでのみ使用できます。

<!-- Source EN PDF p.63; unit 639 -->

【要件】

<!-- Source EN PDF p.63; unit 640 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.63; unit 641 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.64; unit 642 -->

#### 6.4.11  rk_aiq_uapi2_setHLCMode {#6411--rk_aiq_uapi2_sethlcmode}

<!-- Source EN PDF p.64; unit 643 -->

【説明】 眩しい光を抑制するスイッチです。

<!-- Source EN PDF p.64; unit 644 -->

【文法】

<!-- Source EN PDF p.64; unit 645 -->

```text
 XCamReturn rk_aiq_uapi2_setHLCMode(const rk_aiq_sys_ctx_t* ctx, bool on);
```

<!-- Source EN PDF p.64; unit 646 -->

【パラメータ】

<!-- Source EN PDF p.64; unit 647 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| に | スイッチ | 入力 |

<!-- Source EN PDF p.64; unit 648 -->

【戻り値】

<!-- Source EN PDF p.64; unit 649 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.64; unit 650 -->

【注意事項】

<!-- Source EN PDF p.64; unit 651 -->

このインターフェイスはリニア モードでのみ使用できます。

<!-- Source EN PDF p.64; unit 652 -->

【要件】

<!-- Source EN PDF p.64; unit 653 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.64; unit 654 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.64; unit 655 -->

#### 6.4.12  rk_aiq_uapi2_setHLCStrength {#6412--rk_aiq_uapi2_sethlcstrength}

<!-- Source EN PDF p.64; unit 656 -->

【説明】 強光抑制の強さを設定します。

<!-- Source EN PDF p.64; unit 657 -->

【文法】

<!-- Source EN PDF p.64; unit 658 -->

```text
 XCamReturn rk_aiq_uapi2_setHLCStrength(const rk_aiq_sys_ctx_t* ctx, int
 strength);
```

<!-- Source EN PDF p.64; unit 659 -->

【パラメータ】

<!-- Source EN PDF p.64; unit 660 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| 強さ | 阻害強度、範囲 [1,100] | 入力 |

<!-- Source EN PDF p.65; unit 661 -->

【戻り値】

<!-- Source EN PDF p.65; unit 662 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.65; unit 663 -->

【注意事項】

<!-- Source EN PDF p.65; unit 664 -->

このインターフェイスはリニア モードでのみ使用できます。

<!-- Source EN PDF p.65; unit 665 -->

【要件】

<!-- Source EN PDF p.65; unit 666 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.65; unit 667 -->

ライブラリファイル: librkaiq.sov

<!-- Source EN PDF p.65; unit 668 -->

#### 6.4.13  rk_aiq_uapi2_setAntiFlickerEn {#6413--rk_aiq_uapi2_setantiflickeren}

<!-- Source EN PDF p.65; unit 669 -->

【説明】 電源周波数のちらつき防止スイッチを設定します。

<!-- Source EN PDF p.65; unit 670 -->

【文法】

<!-- Source EN PDF p.65; unit 671 -->

```text
 XCamReturn rk_aiq_uapi2_setAntiFlickerEn(const rk_aiq_sys_ctx_t* ctx, bool on)；
```

<!-- Source EN PDF p.65; unit 672 -->

【パラメータ】

<!-- Source EN PDF p.65; unit 673 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| に | ファンクションスイッチパラメータ | 入力 |

<!-- Source EN PDF p.65; unit 674 -->

【戻り値】

<!-- Source EN PDF p.65; unit 675 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.65; unit 676 -->

【要件】

<!-- Source EN PDF p.65; unit 677 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.65; unit 678 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.66; unit 679 -->

#### 6.4.14  rk_aiq_uapi2_getAntiFlickerEn {#6414--rk_aiq_uapi2_getantiflickeren}

<!-- Source EN PDF p.66; unit 680 -->

【説明】 電源周波数のちらつき防止スイッチを設定します。

<!-- Source EN PDF p.66; unit 681 -->

【文法】

<!-- Source EN PDF p.66; unit 682 -->

```text
 XCamReturn rk_aiq_uapi2_getAntiFlickerEn(const rk_aiq_sys_ctx_t* ctx, bool* on)；
```

<!-- Source EN PDF p.66; unit 683 -->

【パラメータ】

<!-- Source EN PDF p.66; unit 684 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| に | ファンクションスイッチパラメータ | 入力 |

<!-- Source EN PDF p.66; unit 685 -->

【戻り値】

<!-- Source EN PDF p.66; unit 686 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.66; unit 687 -->

【要件】

<!-- Source EN PDF p.66; unit 688 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.66; unit 689 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.66; unit 690 -->

#### 6.4.15  rk_aiq_uapi2_setAntiFlickerMode {#6415--rk_aiq_uapi2_setantiflickermode}

<!-- Source EN PDF p.66; unit 691 -->

【説明】 フラッシュ防止モードを設定します。

<!-- Source EN PDF p.66; unit 692 -->

【文法】

<!-- Source EN PDF p.66; unit 693 -->

```text
 XCamReturn rk_aiq_uapi2_setAntiFlickerMode(const rk_aiq_sys_ctx_t* ctx,
 antiFlickerMode_t mode);
```

<!-- Source EN PDF p.66; unit 694 -->

【パラメータ】

<!-- Source EN PDF p.66; unit 695 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| モード | アンチフラッシュモード | 入力 |

<!-- Source EN PDF p.66; unit 696 -->

【戻り値】

<!-- Source EN PDF p.67; unit 697 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.67; unit 698 -->

【要件】

<!-- Source EN PDF p.67; unit 699 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.67; unit 700 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.67; unit 701 -->

#### 6.4.16  rk_aiq_uapi2_getAntiFlickerMode {#6416--rk_aiq_uapi2_getantiflickermode}

<!-- Source EN PDF p.67; unit 702 -->

【説明】 フラッシュ防止モードを取得します。

<!-- Source EN PDF p.67; unit 703 -->

【文法】

<!-- Source EN PDF p.67; unit 704 -->

```text
 XCamReturn rk_aiq_uapi2_getAntiFlickerMode(const rk_aiq_sys_ctx_t* ctx,
 antiFlickerMode_t *mode);
```

<!-- Source EN PDF p.67; unit 705 -->

【パラメータ】

<!-- Source EN PDF p.67; unit 706 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| モード | アンチフラッシュモード | 出力 |

<!-- Source EN PDF p.67; unit 707 -->

【戻り値】

<!-- Source EN PDF p.67; unit 708 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.67; unit 709 -->

【要件】

<!-- Source EN PDF p.67; unit 710 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.67; unit 711 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.67; unit 712 -->

#### 6.4.17  rk_aiq_uapi2_setExpPwrLineFreqMode {#6417--rk_aiq_uapi2_setexppwrlinefreqmode}

<!-- Source EN PDF p.67; unit 713 -->

【説明】 アンチフラッシュ周波数を設定します。

<!-- Source EN PDF p.67; unit 714 -->

【文法】

<!-- Source EN PDF p.67; unit 715 -->

```text
 XCamReturn rk_aiq_uapi2_setExpPwrLineFreqMode(const rk_aiq_sys_ctx_t* ctx,
 expPwrLineFreq_t freq);
```

<!-- Source EN PDF p.68; unit 716 -->

【パラメータ】

<!-- Source EN PDF p.68; unit 717 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 周波数 | アンチフラッシュ周波数 | 入力 |

<!-- Source EN PDF p.68; unit 718 -->

【戻り値】

<!-- Source EN PDF p.68; unit 719 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.68; unit 720 -->

【要件】

<!-- Source EN PDF p.68; unit 721 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.68; unit 722 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.68; unit 723 -->

#### 6.4.18  rk_aiq_uapi2_getExpPwrLineFreqMode {#6418--rk_aiq_uapi2_getexppwrlinefreqmode}

<!-- Source EN PDF p.68; unit 724 -->

【説明】\*\* アンチフラッシュ周波数を取得します。

<!-- Source EN PDF p.68; unit 725 -->

【文法】

<!-- Source EN PDF p.68; unit 726 -->

```text
 XCamReturn rk_aiq_uapi2_getExpPwrLineFreqMode(const rk_aiq_sys_ctx_t* ctx,
 expPwrLineFreq_t *freq);
```

<!-- Source EN PDF p.68; unit 727 -->

【パラメータ】

<!-- Source EN PDF p.68; unit 728 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 周波数 | アンチフラッシュ周波数 | 出力 |

<!-- Source EN PDF p.68; unit 729 -->

【戻り値】

<!-- Source EN PDF p.68; unit 730 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.68; unit 731 -->

【要件】

<!-- Source EN PDF p.68; unit 732 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.68; unit 733 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.69; unit 734 -->

### 6.5 機能レベルの API データ型 {#65---functional-level-api-data-types}

<!-- Source EN PDF p.69; unit 735 -->

#### 6.5.1  opMode_t {#651--opmode_t}

<!-- Source EN PDF p.69; unit 736 -->

【説明】 自動手動モードを定義します。

<!-- Source EN PDF p.69; unit 737 -->

【定義】

<!-- Source EN PDF p.69; unit 738 -->

```text
 typedef enum opMode_e {
     OP_AUTO = 0,
     OP_MANUALl = 1,
     OP_INVAL
 } opMode_t;
```

<!-- Source EN PDF p.69; unit 739 -->

【メンバー】

<!-- Source EN PDF p.69; unit 740 -->

| メンバー名 | 説明 |
|---|---|
| OP_AUTO | 自動モード |
| OP_MANUALl | マニュアルモード |
| OP_INVAL | 無効な値 |

<!-- Source EN PDF p.69; unit 741 -->

#### 6.5.2  paRange_t {#652--parange_t}

<!-- Source EN PDF p.69; unit 742 -->

【説明】 パラメータの範囲を定義します。

<!-- Source EN PDF p.69; unit 743 -->

【定義】

<!-- Source EN PDF p.69; unit 744 -->

```text
 typedef struct paRange_s {
     float max;
     float min;
 } paRange_t;
```

<!-- Source EN PDF p.69; unit 745 -->

【メンバー】

<!-- Source EN PDF p.69; unit 746 -->

| メンバー名 | 説明 |
|---|---|
| 最大 | 上限値 |
| 分 | 下限値 |

<!-- Source EN PDF p.70; unit 747 -->

#### 6.5.3  aeMeasAreaType_t {#653--aemeasareatype_t}

<!-- Source EN PDF p.70; unit 748 -->

【説明】 AE測定エリアの種類を定義します。

<!-- Source EN PDF p.70; unit 749 -->

【定義】

<!-- Source EN PDF p.70; unit 750 -->

```text
 typedef enum aeMeasAreaType_e {
     AE_MEAS_AREA_AUTO = 0,
     AE_MEAS_AREA_UP,
     AE_MEAS_AREA_BOTTOM,
     AE_MEAS_AREA_LEFT,
     AE_MEAS_AREA_RIGHT,
     AE_MEAS_AREA_CENTER,
 } aeMeasAreaType_t;
```

<!-- Source EN PDF p.70; unit 751 -->

【メンバー】

<!-- Source EN PDF p.70; unit 752 -->

| メンバー名 | 説明 |
|---|---|
| AE_MEAS_AREA_AUTO | 自動 |
| AE_MEAS_AREA_UP | 上部エリア |
| AE_MEAS_AREA_BOTTOM | 下部エリア |
| AE_MEAS_AREA_LEFT | 左側エリア |
| AE_MEAS_AREA_RIGHT | 右エリア |
| AE_MEAS_AREA_CENTER | 中部エリア |

<!-- Source EN PDF p.70; unit 753 -->

#### 6.5.4  expPwrLineFreq_t {#654--exppwrlinefreq_t}

<!-- Source EN PDF p.70; unit 754 -->

【説明】 アンチフラッシュ周波数を定義します。

<!-- Source EN PDF p.70; unit 755 -->

【定義】

<!-- Source EN PDF p.70; unit 756 -->

```text
 typedef enum expPwrLineFreq_e {
        EXP_PWR_LINE_FREQ_DIS   = 0,
        EXP_PWR_LINE_FREQ_50HZ  = 1,
        EXP_PWR_LINE_FREQ_60HZ  = 2,
 } expPwrLineFreq_t;
```

<!-- Source EN PDF p.70; unit 757 -->

【メンバー】

<!-- Source EN PDF p.71; unit 758 -->

| メンバー名 | 説明 |
|---|---|
| EXP_PWR_LINE_FREQ_DIS |  |
| EXP_PWR_LINE_FREQ_50HZ | 50Hz |
| EXP_PWR_LINE_FREQ_60HZ | 60Hz |

<!-- Source EN PDF p.71; unit 759 -->

#### 6.5.5  antiFlickerMode_t {#655--antiflickermode_t}

<!-- Source EN PDF p.71; unit 760 -->

【説明】 フラッシュ防止モードを定義します。

<!-- Source EN PDF p.71; unit 761 -->

【定義】

<!-- Source EN PDF p.71; unit 762 -->

```text
 typedef enum antiFlickerMode_e {
     ANTIFLICKER_NORMAL_MODE = 0,
     ANTIFLICKER_AUTO_MODE = 1,
 } antiFlickerMode_t;
```

<!-- Source EN PDF p.71; unit 763 -->

【メンバー】

<!-- Source EN PDF p.71; unit 764 -->

| メンバー名 | 説明 |
|---|---|
| ANTIFLICKER_NORMAL_MODE | ノーマルモード |
| ANTIFLICKER_AUTO_MODE | 自動選択モード |

<!-- Source EN PDF p.71; unit 765 -->

### 6.6 モジュールレベルの API リファレンス {#66---module-level-api-reference}

<!-- Source EN PDF p.71; unit 766 -->

#### 6.6.1  rk_aiq_user_api2_ae_setExpSwAttr {#661--rk_aiq_user_api2_ae_setexpswattr}

<!-- Source EN PDF p.71; unit 767 -->

【説明】 AE露出ソフトのプロパティを設定します。

<!-- Source EN PDF p.71; unit 768 -->

【文法】

<!-- Source EN PDF p.71; unit 769 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_setExpSwAttr(const rk_aiq_sys_ctx_t* ctx,
                                 const Uapi_ExpSwAttrV2_t expSwAttr);
```

<!-- Source EN PDF p.71; unit 770 -->

【パラメータ】

<!-- Source EN PDF p.71; unit 771 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| expSwAttr | AE共通機能制御パラメータ構造体 | 入力 |

<!-- Source EN PDF p.71; unit 772 -->

【戻り値】

<!-- Source EN PDF p.72; unit 773 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.72; unit 774 -->

【要件】

<!-- Source EN PDF p.72; unit 775 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.72; unit 776 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.72; unit 777 -->

【例】

<!-- Source EN PDF p.72; unit 778 -->

手動露出のプロパティを設定する

<!-- Source EN PDF p.72; unit 779 -->

露出コンポーネントには、センサー露出時間、センサー露出ゲイン、および ISP デジタル ゲインが含まれます。マニュアル露出モードを設定した後、各露出コンポーネントのマニュアル状態 (ManualGainEn、ManualTimeEn、ManualIspDgainEn) とそれに対応するマニュアル値を設定する必要もあります。手動露出モードでは、すべての露出コンポーネントが手動である必要があり、各露出コンポーネント セットの値はセンサーとレンズによって制限されます。設定された露出コンポーネントの値がセンサーの制限を超える場合、アルゴリズムによって自動的に修正されます。

<!-- Source EN PDF p.72; unit 780 -->

```text
 Uapi_ExpSwAttrV2_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 expSwAttr.AecOpType = RK_AIQ_OP_MODE_MANUAL;
 //LinearAE
 expSwAttr.stManual.LinearAE.ManualGainEn = true;
 expSwAttr.stManual.LinearAE.ManualTimeEn = true;
 expSwAttr.stManual.LinearAE.GainValue = 1.0f; /*gain = 1x*/
 expSwAttr.stManual.LinearAE.TimeValue = 0.02f; /*time = 1/50s*/
 //HdrAE (should set all frames)
 expSwAttr.stManual.HdrAE.ManualGainEn = true;
 expSwAttr.stManual.HdrAE.ManualTimeEn = true;
 expSwAttr.stManual.HdrAE.GainValue[0] = 1.0f; /*sframe gain = 1x*/
 expSwAttr.stManual.HdrAE.TimeValue[0] = 0.002f; /*sframe time = 1/500s*/
 expSwAttr.stManual.HdrAE.GainValue[1] = 2.0f; /*mframe gain = 2x*/
 expSwAttr.stManual.HdrAE.TimeValue[1] = 0.01f; /*mframe time = 1/100s*/
 expSwAttr.stManual.HdrAE.GainValue[2] = 4.0f; /*lframe gain = 4x*/
 expSwAttr.stManual.HdrAE.TimeValue[2] = 0.02f; /*lframe time = 1/50s*/
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
```

<!-- Source EN PDF p.72; unit 781 -->

自動露出プロパティを設定する

<!-- Source EN PDF p.72; unit 782 -->

自動露出では露出成分の範囲を設定でき、設定された露出成分の範囲がセンサーの制限を超える場合、アルゴリズムが自動的に補正します。

<!-- Source EN PDF p.72; unit 783 -->

【注意】：露出成分範囲のパラメータ設定と露出成分範囲を求めるパラメータは異なります。

<!-- Source EN PDF p.72; unit 784 -->

```text
 Uapi_ExpSwAttrV2_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 expSwAttr.AecOpType = RK_AIQ_OP_MODE_AUTO;
 //set time range in struct "stAdvanced"
 expSwAttr.stAdvanced.SetAeRangeEn = true;/*must enable*/
 //LinAE
 expSwAttr.stAdvanced.SetLinAeRange.stExpTimeRange.Max = 0.04f; /*time_max =
 0.04*/
 expSwAttr.stAdvanced.SetLinAeRange.stExpTimeRange.Min = 0.001f; /*time_min =
 0.001*/
 //HdrAE
 expSwAttr.stAdvanced.SetHdrAeRange.stExpTimeRange[0].Max = 0.002f; /*sframe
 time_max = 0.02*/
 expSwAttr.stAdvanced.SetHdrAeRange.stExpTimeRange[0].Min = 0.001f; /*sframe
 time_min = 0.01*/
 expSwAttr.stAdvanced.SetHdrAeRange.stExpTimeRange[1].Max = 0.003f; /*mframe
 time_max = 0.03*/
 expSwAttr.stAdvanced.SetHdrAeRange.stExpTimeRange[1].Min = 0.002f; /*mframe
 time_min = 0.02*/
 expSwAttr.stAdvanced.SetHdrAeRange.stExpTimeRange[2].Max = 0.04f; /*lframe
 time_max = 0.03*/
 expSwAttr.stAdvanced.SetHdrAeRange.stExpTimeRange[2].Min = 0.03f; /*lframe
 time_min = 0.02*/
 //get time range in struct "stAuto"
 printf("linear time range=[%f,%f]\n",
     expSwAttr.stAuto.LinAeRange.stExpTimeRange.Min,
 expSwAttr.stAuto.LinAeRange.stExpTimeRange.Max);
 printf("hdr stime range=[%f,%f], mtime range=[%f,%f], ltime range=[%f,%f]\n",
     expSwAttr.stAuto.HdrAeRange.stExpTimeRange[0].Min,
 expSwAttr.stAuto.HdrAeRange.stExpTimeRange[0].Max,
     expSwAttr.stAuto.HdrAeRange.stExpTimeRange[1].Min,
 expSwAttr.stAuto.HdrAeRange.stExpTimeRange[1].Max,
     expSwAttr.stAuto.HdrAeRange.stExpTimeRange[2].Min,
 expSwAttr.stAuto.HdrAeRange.stExpTimeRange[2].Max);
 //set gain range in struct "stAdvanced"
 expSwAttr.stAdvanced.SetAeRangeEn = true;/*must enable*/
 //LinAE
 expSwAttr.stAdvanced.SetLinAeRange.stGainRange.Max = 32.0f; /*gain_max = 32x*/
 expSwAttr.stAdvanced.SetLinAeRange.stGainRange.Min = 1.0f; /*gain_min = 1x*/
 //HdrAE
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[0].Max = 32.0f; /*sframe gain_max
 = 2x*/
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[0].Min = 1.0f; /*sframe gain_min =
 1x*/
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[1].Max = 64.0f; /*mframe gain_max
 = 64x*/
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[1].Min = 1.0f; /*mframe gian_min =
 1x*/
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[2].Max = 64.0f; /*lframe gain_max
 = 64x*/
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[2].Min = 1.0f; /*lframe gain_min =
 1x*/
 //get gain range in struct "stAuto"
 printf("linear gain range=[%f,%f]\n",
     expSwAttr.stAuto.LinAeRange.stGainRange.Min,
 expSwAttr.stAuto.LinAeRange.stGainRange.Max);
 printf("hdr sgain range=[%f,%f], mgain range=[%f,%f], lgain range=[%f,%f]\n",
     expSwAttr.stAuto.HdrAeRange.stGainRange[0].Min,
 expSwAttr.stAuto.HdrAeRange.stGainRange[0].Max,
     expSwAttr.stAuto.HdrAeRange.stGainRange[1].Min,
 expSwAttr.stAuto.HdrAeRange.stGainRange[1].Max,
     expSwAttr.stAuto.HdrAeRange.stGainRange[2].Min,
 expSwAttr.stAuto.HdrAeRange.stGainRange[2].Max);
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
```

<!-- Source EN PDF p.74; unit 785 -->

セミマニュアル露出プロパティを設定する

<!-- Source EN PDF p.74; unit 786 -->

半手動露出とは、露出コンポーネント (センサー露出時間、センサー露出ゲイン、ISP デジタル ゲイン) の少なくとも 1 つが手動で、他の露出コンポーネントが自動であることです。そうでない場合は、エラーで終了します。たとえば、露出ゲイン手動、露出時間、および ISP デジタル ゲイン自動の半自動露出機能を実現するには、次の 2 つの方法があります。手動露出モードでは、露出時間と ISP デジタル ゲインの手動有効化を false に設定し、露出ゲインの手動有効化を true に設定し、対応する手動値を設定します。方法 2: 自動露出モードでは、露出ゲインの最大値と最小値を固定する必要のある値に設定します。

<!-- Source EN PDF p.74; unit 787 -->

【注意】方法 1: HDR 露出モードでは、すべてのフレームの手動動作は同期しています (つまり、各フレームの対応する露出コンポーネントは手動で一貫しています)。同時に、長いフレームの最大露出が短いフレームの最大露出よりも大きく、長いフレームの最小露出が短いフレームの最小露出よりも大きいことを確認する必要があります。方法 2: HDR 露出モードでは、各フレームの手動動作に一貫性がないことが許容されます (ショート フレーム ゲインは手動、ロング フレーム ゲインは自動など)。同時に、長いフレームの最大露出が短いフレームの最大露出よりも大きく、長いフレームの最小露出が短いフレームの最小露出よりも大きいことを確認する必要があります。

<!-- Source EN PDF p.74; unit 788 -->

```text
 //Method One
 Uapi_ExpSwAttrV2_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 expSwAttr.AecOpType = RK_AIQ_OP_MODE_MANUAL;
 //LinearAE
 expSwAttr.stManual.LinearAE.ManualGainEn = true;
 expSwAttr.stManual.LinearAE.ManualTimeEn = false;
 expSwAttr.stManual.LinearAE.ManualIspDgainEn = false;
 expSwAttr.stManual.LinearAE.GainValue = 2.0f; /*gain = 2x*/
 //HdrAE (need to set all frames)
 expSwAttr.stManual.HdrAE.ManualGainEn = true;
 expSwAttr.stManual.HdrAE.ManualTimeEn = false;
 expSwAttr.stManual.HdrAE.ManualIspDgainEn = false;
 expSwAttr.stManual.HdrAE.GainValue[0] = 1.0f; /*sframe gain = 1x*/
 expSwAttr.stManual.HdrAE.GainValue[1] = 2.0f; /*mframe gain = 2x*/
 expSwAttr.stManual.HdrAE.GainValue[2] = 4.0f; /*lframe gain = 4x*/
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
 //Method Two
 Uapi_ExpSwAttrV2_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 expSwAttr.AecOpType = RK_AIQ_OP_MODE_AUTO;
 //set gain range
 expSwAttr.stAdvanced.SetAeRangeEn = true;/*Must be enabled*/
 //LinAE
 expSwAttr.stAdvanced.SetLinAeRange.stGainRange.Max = 2.0f; /*gain_max = 2x*/
 expSwAttr.stAdvanced.SetLinAeRange.stGainRange.Min = 2.0f;  /*gain_min = 2x*/
 //HdrAE (allow to set only one frame)
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[0].Max = 2.0f; /*sframe gain_max =
 2x*/
 expSwAttr.stAdvanced.SetHdrAeRange.stGainRange[0].Min = 2.0f;  /*sframe gain_min
 = 2x*/
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
```

<!-- Source EN PDF p.75; unit 789 -->

固定フレームレートまたは自動フレーム削減を設定します。

<!-- Source EN PDF p.75; unit 790 -->

固定フレーム レート モードでは、許可されるフレーム レートはドライバーによって定義された最大フレーム レートを超えてはなりません。それを超えると、ログ リマインダーが表示され、フレーム レート設定が無効になります。

<!-- Source EN PDF p.75; unit 791 -->

```text
 //set fixed framemode
 Uapi_ExpSwAttrV2_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 expSwAttr.stAuto.stFrmRate.isFpsFix = true;
 expSwAttr.stAuto.stFrmRate.FpsValue = 25; /*fps = 25*/
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
 //set auto framemode
 Uapi_ExpSwAttrV2_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 expSwAttr.stAuto.stFrmRate.isFpsFix = false;
 /*Generally, the automatic frame reduction mode is configured by tuning personnel
 in advance with the minimum frame rate and the gain value corresponding to the
 switching frame rate*/
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
```

<!-- Source EN PDF p.75; unit 792 -->

露出調整速度と遅延フレームレートを設定します

<!-- Source EN PDF p.75; unit 793 -->

```text
 Uapi_ExpSwAttrV2_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 //set ae speed
 expSwAttr.stAuto.stAeSpeed.DampOver = 0.8f;
 expSwAttr.stAuto.stAeSpeed.DampDark2Bright = 0.8f;
 expSwAttr.stAuto.stAeSpeed.DampUnder = 0.8f;
 expSwAttr.stAuto.stAeSpeed.DampBright2Dark = 0.8f;
 //set ae delay
 expSwAttr.stAuto.BlackDelayFrame = 2;
 expSwAttr.stAuto.WhiteDelayFrame = 4;
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
```

<!-- Source EN PDF p.75; unit 794 -->

アンチフラッシュを設定する

<!-- Source EN PDF p.75; unit 795 -->

```text
 Uapi_ExpSwAttr_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 //set antifilicker mode
 expSwAttr.stAuto.stAntiFlicker.enable = true;
 expSwAttr.stAuto.stAntiFlicker.Frequency = AECV2_FLICKER_FREQUENCY_50HZ;
 expSwAttr.stAuto.stAntiFlicker.Mode = AECV2_ANTIFLICKER_AUTO_MODE;
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
```

<!-- Source EN PDF p.75; unit 796 -->

AE ウェイトを設定する

<!-- Source EN PDF p.76; unit 797 -->

15X15 の重みを設定すると、アルゴリズムはハードウェアの実際のブロック仕様に従って重みを圧縮します。現在、重みを設定するには 2 つの方法があります。方法 1: JSON で重みを直接変更します。方法 2: stadvanced によって重みを変更し、有効化を削除すると、重みを JSON に戻すことができます (この方法が推奨されます)。

<!-- Source EN PDF p.76; unit 798 -->

顔アプリケーションでは、expSwAttr.stAdvanced.enable = true の推奨使用は、顔が現れたときに expSwAttr.stAdvanced 構造で重量を使用し、顔が消えると expSwAttr.stAdvanced.enable = false を使用して、元の重量を使用します。

<!-- Source EN PDF p.76; unit 799 -->

```text
 Uapi_ExpSwAttr_t expSwAttr;
 ret = rk_aiq_user_api2_ae_getExpSwAttr(ctx, &expSwAttr);
 uint8_t GridWeights[225]={
 0,  0, 1,  2,  2,  3,  4,  5,  4, 3,  2,  2,  1,  0,  0,
 0,  1, 2,  3,  3,  4,  5,  6,  5, 4,  3,  3,  2,  1,  0,
 1,  2, 3,  5,  5,  6,  7,  8,  7, 6,  5,  5,  3,  2,  1,
 2,  3, 5,  7,  7,  8,  9, 10,  9, 8,  7,  7,  5,  3,  2,
 2,  3, 5,  7,  8,  9, 10, 11, 10, 9,  8,  7,  5,  3,  2,
 2,  4, 6,  8,  9, 10, 11, 12, 11,10,  9,  8,  6,  4,  2,
 2,  4, 6,  9, 10, 11, 12, 13, 12,11, 10,  9,  6,  4,  2,
 3,  5 ,7, 10, 11, 12, 13, 14, 13,12, 11, 10,  7,  5,  3,
 2,  4, 6,  9, 10, 11, 12, 13, 12,11, 10,  9,  6,  4,  2,
 2,  4, 6,  8,  9, 10, 11, 12, 11,10,  9,  8,  6,  4,  2,
 2,  3, 5,  7,  8,  9, 10, 11, 10, 9,  8,  7,  5,  3,  2,
 2,  3, 5,  7,  7,  8,  9, 10,  9, 8,  7,  7,  5,  3,  2,
 1,  2, 4,  6,  6,  7,  8,  9,  8, 7,  6,  6,  4,  2,  1,
 0,  1, 3,  5,  5,  6,  7,  8,  7, 6,  5,  5,  3,  1,  0,
 0,  1, 3,  5,  5,  6,  7,  8,  7, 6,  5,  5,  3,  1,  0
 };
 //method one：
 memcpy(expSwAttr.GridWeights.uCoeff, GridWeights,
 sizeof(expSwAttr.GridWeights.uCoeff));
 //method two:
 expSwAttr.stAdvanced.enable = true; //important! true means preferring to use these parameters
 memcpy(expSwAttr.stAdvanced.GridWeights, GridWeights,
 sizeof(expSwAttr.stAdvanced.GridWeights));
 ret = rk_aiq_user_api2_ae_setExpSwAttr(ctx, expSwAttr);
```

<!-- Source EN PDF p.76; unit 800 -->

#### 6.6.2  rk_aiq_user_api2_ae_getExpSwAttr {#662--rk_aiq_user_api2_ae_getexpswattr}

<!-- Source EN PDF p.76; unit 801 -->

【説明】 AE露出ソフトのプロパティを取得します。

<!-- Source EN PDF p.76; unit 802 -->

【文法】

<!-- Source EN PDF p.76; unit 803 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_getExpSwAttr(const rk_aiq_sys_ctx_t* ctx,
                         Uapi_ExpSwAttrV2_t* pExpSwAttr);
```

<!-- Source EN PDF p.77; unit 804 -->

【パラメータ】

<!-- Source EN PDF p.77; unit 805 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| pExpSwAttr | AE 露光ソフトウェアのプロパティ構造体ポインタ | 出力 |

<!-- Source EN PDF p.77; unit 806 -->

【戻り値】

<!-- Source EN PDF p.77; unit 807 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.77; unit 808 -->

【要件】

<!-- Source EN PDF p.77; unit 809 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.77; unit 810 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.77; unit 811 -->

#### 6.6.3  rk_aiq_user_api2_ae_setLinAeRouteAttr {#663--rk_aiq_user_api2_ae_setlinaerouteattr}

<!-- Source EN PDF p.77; unit 812 -->

【説明】 リニアモードAEのシーン露出配分方法を設定します。

<!-- Source EN PDF p.77; unit 813 -->

【文法】

<!-- Source EN PDF p.77; unit 814 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_setLinAeRouteAttr(const rk_aiq_sys_ctx_t* ctx, const
 Uapi_LinAeRouteAttr_t linAeRouteAttr);
```

<!-- Source EN PDF p.77; unit 815 -->

【パラメータ】

<!-- Source EN PDF p.77; unit 816 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| linAeRouteAttr | AE 露出割り当て戦略の構造 | 入力 |

<!-- Source EN PDF p.77; unit 817 -->

【戻り値】

<!-- Source EN PDF p.77; unit 818 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.77; unit 819 -->

【要件】

<!-- Source EN PDF p.77; unit 820 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.77; unit 821 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.78; unit 822 -->

【例】

<!-- Source EN PDF p.78; unit 823 -->

```text
 Uapi_LinAeRouteAttr_t LinAeRouteAttr;
 memset(&LinAeRouteAttr,0x00,sizeof(Uapi_LinAeRouteAttr_t));
 rk_aiq_user_api2_ae_getLinAeRouteAttr(sys_ctx,&LinAeRouteAttr);
 int len = 8;
 float TimeDot[8]={0,0.01,0.01,0.02,0.02,0.03,0.03,0.04};
 float GainDot[8]={1,1,4,4,8,8,16,32};
 float IspGainDot[8]={1,1,1,1,1,1,1,1};
 int PirisDot[8]={512,512,512,512,512,512,512,512};
 LinAeRouteAttr.TimeDot_len = len;
 LinAeRouteAttr.GainDot_len = len;
 LinAeRouteAttr.IspDGainDot_len = len;
 LinAeRouteAttr.PIrisDot_len = len;
 LinAeRouteAttr.GainDot = GainDot;
 LinAeRouteAttr.IspDGainDot = IspGainDot;
 LinAeRouteAttr.TimeDot = TimeDot;
 LinAeRouteAttr.PIrisDot = PirisDot;
 rk_aiq_user_api2_ae_setLinAeRouteAttr(sys_ctx,LinAeRouteAttr);
```

<!-- Source EN PDF p.78; unit 824 -->

#### 6.6.4  rk_aiq_user_api2_ae_getLinAeRouteAttr {#664--rk_aiq_user_api2_ae_getlinaerouteattr}

<!-- Source EN PDF p.78; unit 825 -->

【説明】 リニアモードAEのシーン露出割り当て戦略を取得します。

<!-- Source EN PDF p.78; unit 826 -->

【文法】

<!-- Source EN PDF p.78; unit 827 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_getLinAeRouteAttr(const rk_aiq_sys_ctx_t* ctx,
 Uapi_LinAeRouteAttr_t* pLinAeRouteAttr);
```

<!-- Source EN PDF p.78; unit 828 -->

【パラメータ】

<!-- Source EN PDF p.78; unit 829 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| pLinAeRouteAttr | AE 露出割り当て戦略構造ポインタ | 出力 |

<!-- Source EN PDF p.78; unit 830 -->

【戻り値】

<!-- Source EN PDF p.78; unit 831 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.78; unit 832 -->

【要件】

<!-- Source EN PDF p.79; unit 833 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.79; unit 834 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.79; unit 835 -->

#### 6.6.5  rk_aiq_user_api2_ae_setHdrAeRouteAttr {#665--rk_aiq_user_api2_ae_sethdraerouteattr}

<!-- Source EN PDF p.79; unit 836 -->

【説明】 HDRモードにおけるAEのシーン露出配分方法を設定します。

<!-- Source EN PDF p.79; unit 837 -->

【文法】

<!-- Source EN PDF p.79; unit 838 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_setHdrAeRouteAttr(const rk_aiq_sys_ctx_t* ctx, const
 Uapi_HdrAeRouteAttr_t hdrAeRouteAttr);
```

<!-- Source EN PDF p.79; unit 839 -->

【パラメータ】

<!-- Source EN PDF p.79; unit 840 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| hdrAeRouteAttr | AE 露出割り当て戦略の構造 | 入力 |

<!-- Source EN PDF p.79; unit 841 -->

【戻り値】

<!-- Source EN PDF p.79; unit 842 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.79; unit 843 -->

【要件】

<!-- Source EN PDF p.79; unit 844 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.79; unit 845 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.79; unit 846 -->

【例】

<!-- Source EN PDF p.79; unit 847 -->

```text
 Uapi_HdrAeRouteAttr_t stHdrRoute;
 memset(&stHdrRoute,0x00,sizeof(Uapi_HdrAeRouteAttr_t));
 ret = rk_aiq_user_api2_ae_getHdrAeRouteAttr(ctx,&stHdrRoute);
 int len = 6;
 float HdrTimeDot[3][6] = {0.0, 0.01, 0.01, 0.01, 0.01, 0.01,
                           0.0, 0.02, 0.02, 0.02, 0.02, 0.02,
                           0.0, 0.03, 0.03, 0.03, 0.03, 0.03};
 float HdrGainDot[3][6] = {1, 1, 4, 6, 8, 12,
                           1, 1, 4, 6, 8, 12,
                           1, 1, 4, 6, 8, 12};
 float HdrIspDGainDot[3][6] = {1, 1, 1, 1, 1, 1,
                               1, 1, 1, 1, 1, 1,
                               1, 1, 1, 1, 1, 1};
 int   HdrPIrisGainDot[6] = {1, 1, 1, 1, 1, 1};
 stHdrRoute.Frm0TimeDot_len = len;
 stHdrRoute.Frm0GainDot_len = len;
 stHdrRoute.Frm0IspDGainDot_len = len;
 stHdrRoute.Frm1TimeDot_len = len;
 stHdrRoute.Frm1GainDot_len = len;
 stHdrRoute.Frm1IspDGainDot_len = len;
 stHdrRoute.Frm2TimeDot_len = len;
 stHdrRoute.Frm2GainDot_len = len;
 stHdrRoute.Frm2IspDGainDot_len = len;
 stHdrRoute.PIrisDot_len = len;
 stHdrRoute.Frm0TimeDot = HdrTimeDot[0];
 stHdrRoute.Frm0GainDot = HdrGainDot[0];
 stHdrRoute.Frm0IspDGainDot = HdrIspDGainDot[0];
 stHdrRoute.Frm1TimeDot = HdrTimeDot[1];
 stHdrRoute.Frm1GainDot = HdrGainDot[1];
 stHdrRoute.Frm1IspDGainDot = HdrIspDGainDot[1];
 stHdrRoute.Frm2TimeDot = HdrTimeDot[2];
 stHdrRoute.Frm2GainDot = HdrGainDot[2];
 stHdrRoute.Frm2IspDGainDot = HdrIspDGainDot[2];
 stHdrRoute.PIrisDot = HdrPIrisGainDot;
 ret = rk_aiq_user_api2_ae_setHdrAeRouteAttr(ctx,stHdrRoute);
```

<!-- Source EN PDF p.80; unit 848 -->

#### 6.6.6  rk_aiq_user_api2_ae_getHdrAeRouteAttr {#666--rk_aiq_user_api2_ae_gethdraerouteattr}

<!-- Source EN PDF p.80; unit 849 -->

【説明】 HDRモードにおけるAEのシーン露出配分戦略を取得します。

<!-- Source EN PDF p.80; unit 850 -->

【文法】

<!-- Source EN PDF p.80; unit 851 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_getHdrAeRouteAttr(const rk_aiq_sys_ctx_t* ctx,
 Uapi_HdrAeRouteAttr_t* pHdrAeRouteAttr);
```

<!-- Source EN PDF p.80; unit 852 -->

【パラメータ】

<!-- Source EN PDF p.80; unit 853 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| pHdrAeRouteAttr | AE 露出割り当て戦略構造ポインタ | 出力 |

<!-- Source EN PDF p.80; unit 854 -->

【戻り値】

<!-- Source EN PDF p.80; unit 855 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.80; unit 856 -->

【要件】

<!-- Source EN PDF p.81; unit 857 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.81; unit 858 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.81; unit 859 -->

#### 6.6.7  rk_aiq_user_api2_ae_setLinExpAttr {#667--rk_aiq_user_api2_ae_setlinexpattr}

<!-- Source EN PDF p.81; unit 860 -->

【説明】 AEリニアモードの露出パラメータを設定します。

<!-- Source EN PDF p.81; unit 861 -->

【文法】

<!-- Source EN PDF p.81; unit 862 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_setLinExpAttr(const rk_aiq_sys_ctx_t* ctx, const
 Uapi_LinExpAttrV2_t linExpAttr);
```

<!-- Source EN PDF p.81; unit 863 -->

【パラメータ】

<!-- Source EN PDF p.81; unit 864 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| linExpAttr | AE露出パラメータの構造 | 入力 |

<!-- Source EN PDF p.81; unit 865 -->

【戻り値】

<!-- Source EN PDF p.81; unit 866 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.81; unit 867 -->

【要件】

<!-- Source EN PDF p.81; unit 868 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.81; unit 869 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.81; unit 870 -->

【例】

<!-- Source EN PDF p.81; unit 871 -->

AE リニア モードの露出パラメータを設定します。これには、輝度強度 Evbias を調整する設定、逆光補正機能 BackLightCtrl の設定、強力な減光機能 OverExpCtrl の設定などが含まれますが、これらに限定されません。逆光補正と強力な減光を同時に有効にすることはできないことに注意してください。

<!-- Source EN PDF p.81; unit 872 -->

```text
 Uapi_LinExpAttrV2_t linExpAttr;
 memset(&linExpAttr,0,sizeof(Uapi_LinExpAttrV2_t));
 ret = rk_aiq_user_api2_ae_getLinExpAttr(ctx, &linExpAttr);
 //set Evbias
 printf("Evbias=%f\n", linExpAttr.Evbias);
 linExpAttr.Evbias = 100.0f;
 //set BackLightCtrl
 linExpAttr.BackLightCtrl.Enable = true;
 linExpAttr.BackLightCtrl.StrBias = 200.0f;
 //set OverExpCtrl
 linExpAttr.OverExpCtrl.Enable = true;
 linExpAttr.OverExpCtrl.StrBias = 100.0f;
 ret = rk_aiq_user_api2_ae_setLinExpAttr(ctx, linExpAttr);
```

<!-- Source EN PDF p.82; unit 873 -->

#### 6.6.8  rk_aiq_user_api2_ae_getLinExpAttr {#668--rk_aiq_user_api2_ae_getlinexpattr}

<!-- Source EN PDF p.82; unit 874 -->

【説明】 AEリニアモードの露出パラメータを取得します。

<!-- Source EN PDF p.82; unit 875 -->

【文法】

<!-- Source EN PDF p.82; unit 876 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_getLinExpAttr(const rk_aiq_sys_ctx_t* ctx,
 Uapi_LinExpAttrV2_t* pLinExpAttr);
```

<!-- Source EN PDF p.82; unit 877 -->

【パラメータ】

<!-- Source EN PDF p.82; unit 878 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| pLinExpAttr | AE露出パラメータ構造体ポインタ | 出力 |

<!-- Source EN PDF p.82; unit 879 -->

【戻り値】

<!-- Source EN PDF p.82; unit 880 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.82; unit 881 -->

【要件】

<!-- Source EN PDF p.82; unit 882 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.82; unit 883 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.82; unit 884 -->

#### 6.6.9  rk_aiq_user_api2_ae_setHdrExpAttr {#669--rk_aiq_user_api2_ae_sethdrexpattr}

<!-- Source EN PDF p.82; unit 885 -->

【説明】 AE HDRモードの露出パラメータを設定します。

<!-- Source EN PDF p.82; unit 886 -->

【文法】

<!-- Source EN PDF p.82; unit 887 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_setHdrExpAttr(const rk_aiq_sys_ctx_t* ctx, const
 Uapi_HdrExpAttrV2_t hdrExpAttr);
```

<!-- Source EN PDF p.82; unit 888 -->

【パラメータ】

<!-- Source EN PDF p.83; unit 889 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| hdrExpAttr | AE露出パラメータの構造 | 入力 |

<!-- Source EN PDF p.83; unit 890 -->

【戻り値】

<!-- Source EN PDF p.83; unit 891 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.83; unit 892 -->

【要件】

<!-- Source EN PDF p.83; unit 893 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.83; unit 894 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.83; unit 895 -->

【例】

<!-- Source EN PDF p.83; unit 896 -->

AE HDR モードの露出パラメータを設定します。これには、露出比を手動または自動に設定すること、輝度強度 Evbias を調整することが含まれますが、これらに限定されません。

<!-- Source EN PDF p.83; unit 897 -->

```text
 Uapi_HdrExpAttrV2_t HdrExpAttr;
 memset(&HdrExpAttr,0,sizeof(Uapi_HdrExpAttrV2_t));
 ret = rk_aiq_user_api2_ae_getHdrExpAttr(ctx, &HdrExpAttr);
 //set hdr mframe params
 int len = 8;
 float explevel[8] = {0, 0.096, 0.192, 0.384, 0.96, 1.344, 1.92, 3};
 float setpoint[8] = {50, 45, 40, 35, 30, 25, 20, 15};
 HdrExpAttr.HdrAEAttr.MframeCtrl.MExpLevel_len = len;
 HdrExpAttr.HdrAEAttr.MframeCtrl.MSetPoint_len = len;
 HdrExpAttr.HdrAEAttr.MframeCtrl.MExpLevel = explevel;
 HdrExpAttr.HdrAEAttr.MframeCtrl.MSetPoint = setpoint;
 //set ExpRatioType (AUTO/FIX)
 HdrExpAttr.ExpRatioCtrl.ExpRatioType = AECV2_HDR_RATIOTYPE_MODE_AUTO;
 //set Evbias
 HdrExpAttr.Evbias = -100.0f;
 ret = rk_aiq_user_api2_ae_setHdrExpAttr(ctx, HdrExpAttr);
```

<!-- Source EN PDF p.83; unit 898 -->

#### 6.6.10  rk_aiq_user_api2_ae_getHdrExpAttr {#6610--rk_aiq_user_api2_ae_gethdrexpattr}

<!-- Source EN PDF p.83; unit 899 -->

【説明】 AE HDRモードの露出パラメータを取得します。

<!-- Source EN PDF p.83; unit 900 -->

【文法】

<!-- Source EN PDF p.84; unit 901 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_getHdrExpAttr(const rk_aiq_sys_ctx_t* ctx,
 Uapi_HdrExpAttrV2_t* pHdrExpAttr);
```

<!-- Source EN PDF p.84; unit 902 -->

【パラメータ】

<!-- Source EN PDF p.84; unit 903 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| pHdrExpAttr | AE露出パラメータ構造体ポインタ | 出力 |

<!-- Source EN PDF p.84; unit 904 -->

【戻り値】

<!-- Source EN PDF p.84; unit 905 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.84; unit 906 -->

【要件】

<!-- Source EN PDF p.84; unit 907 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.84; unit 908 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.84; unit 909 -->

#### 6.6.11  rk_aiq_user_api2_ae_setIrisAttr {#6611--rk_aiq_user_api2_ae_setirisattr}

<!-- Source EN PDF p.84; unit 910 -->

【説明】 AE絞り制御パラメータを設定します。

<!-- Source EN PDF p.84; unit 911 -->

【文法】

<!-- Source EN PDF p.84; unit 912 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_setIrisAttr(const rk_aiq_sys_ctx_t * sys_ctx, const
 Uapi_IrisAttrV2_t irisAttr);
```

<!-- Source EN PDF p.84; unit 913 -->

【パラメータ】

<!-- Source EN PDF p.84; unit 914 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| irisAttr | 絞り制御パラメータ構造体 | 入力 |

<!-- Source EN PDF p.84; unit 915 -->

【戻り値】

<!-- Source EN PDF p.84; unit 916 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.85; unit 917 -->

【要件】

<!-- Source EN PDF p.85; unit 918 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.85; unit 919 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.85; unit 920 -->

【例】

<!-- Source EN PDF p.85; unit 921 -->

```text
 Uapi_IrisAttrV2_t irisAttr;
 ret = rk_aiq_user_api2_ae_getIrisAttr(ctx, &irisAttr);
 irisAttr.enable = true; /*run AIris*/
 //set P-iris attributes
 irisAttr.IrisType = IRIS_P_TYPE;
 irisAttr.PIrisAttr.TotalStep = 81;
 irisAttr.PIrisAttr.EffcStep = 44;
 irisAttr.PIrisAttr.ZeroIsMax = true;
 uint16_t StepTable[1024] = {512, 511, 506, 499, 491, 483, 474, 465, 456,
                             446, 437, 427, 417, 408, 398, 388, 378, 368,
                             359, 349, 339, 329, 319, 309, 300, 290, 280,
                             271, 261, 252, 242, 233, 224, 214, 205, 196,
                             187, 178, 170, 161, 153, 144, 136, 128, 120,
                             112, 105, 98, 90, 83, 77, 70, 64, 58,
                             52, 46, 41, 36, 31, 27, 23, 19, 16,
                             13, 10, 8, 6, 4, 3, 1, 1, 0,
                             0, 0, 0, 0, 0, 0, 0, 0, 0};
 memcpy(irisAttr.PIrisAttr.StepTable,StepTable,sizeof(irisAttr.PIrisAttr.StepTable
 ));
 ret = rk_aiq_user_api2_ae_setIrisAttr(ctx, irisAttr);
 //set DC-iris attributes
 irisAttr.IrisType = IRIS_DC_TYPE;
 irisAttr.DCIrisAttr.Kp= 0.5f;
 irisAttr.DCIrisAttr.Ki= 0.2f;
 irisAttr.DCIrisAttr.Kd = 0.3f;
 irisAttr.DCIrisAttr.OpenPwmDuty = 40;
 irisAttr.DCIrisAttr.ClosePwmDuty = 22;
 irisAttr.DCIrisAttr.MinPwmDuty = 0;
 irisAttr.DCIrisAttr.MaxPwmDuty = 100;
 ret = rk_aiq_user_api2_ae_setIrisAttr(ctx, irisAttr);
 //set manual iris with auto ae
 irisAttr.IrisOpType = RK_AIQ_OP_MODE_MANUAL;
 if(irisAttr.IrisType == IRIS_P_TYPE);
     irisAttr.ManualAttr.PIrisGainValue = 512; /*p-iris F#=1.4*/
 if(irisAttr.IrisType == IRIS_DC_TYPE);
     irisAttr.ManualAttr.DCIrisHoldValue = 20; /*dc-iris PwmDuty=20*/
 ret = rk_aiq_user_api2_ae_setIrisAttr(ctx, irisAttr);
```

<!-- Source EN PDF p.85; unit 922 -->

#### 6.6.12  rk_aiq_user_api2_ae_getIrisAttr {#6612--rk_aiq_user_api2_ae_getirisattr}

<!-- Source EN PDF p.85; unit 923 -->

【説明】 AE絞り制御パラメータを取得します。

<!-- Source EN PDF p.85; unit 924 -->

【文法】

<!-- Source EN PDF p.86; unit 925 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_getIrisAttr(const rk_aiq_sys_ctx_t * sys_ctx, const
 Uapi_IrisAttrV2_t* irisAttr);
```

<!-- Source EN PDF p.86; unit 926 -->

【パラメータ】

<!-- Source EN PDF p.86; unit 927 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| irisAttr | 絞り制御パラメータ構造体 | 出力 |

<!-- Source EN PDF p.86; unit 928 -->

【戻り値】

<!-- Source EN PDF p.86; unit 929 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.86; unit 930 -->

【要件】

<!-- Source EN PDF p.86; unit 931 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.86; unit 932 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.86; unit 933 -->

#### 6.6.13  rk_aiq_user_api2_ae_setExpWinAttr {#6613--rk_aiq_user_api2_ae_setexpwinattr}

<!-- Source EN PDF p.86; unit 934 -->

【説明】 AE統計ウィンドウのプロパティを設定します。

<!-- Source EN PDF p.86; unit 935 -->

【文法】

<!-- Source EN PDF p.86; unit 936 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_setExpWinAttr(const rk_aiq_sys_ctx_t* sys_ctx, const
 Uapi_ExpWin_t ExpWin);
```

<!-- Source EN PDF p.86; unit 937 -->

【パラメータ】

<!-- Source EN PDF p.86; unit 938 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| ExpWin | ウィンドウプロパティパラメータ | 入力 |

<!-- Source EN PDF p.86; unit 939 -->

【戻り値】

<!-- Source EN PDF p.86; unit 940 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.87; unit 941 -->

【要件】

<!-- Source EN PDF p.87; unit 942 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.87; unit 943 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.87; unit 944 -->

【例】

<!-- Source EN PDF p.87; unit 945 -->

顔の位置に応じて AE 統計座標を変更し、顔領域の輝度統計を実現します。

<!-- Source EN PDF p.87; unit 946 -->

注意:統計座標の設定を行う場合は、ExpWin.h_offs+ExpWin.h_size&lt;=pic_widthとExpWin.v_offs+ExpWin.v_size&lt;=pic_height.

<!-- Source EN PDF p.87; unit 947 -->

```text
 Uapi_ExpWin_t ExpWin;
 //Suppose the sensor resolution is 2688X1520, the lateral offset of the face from the upper left corner of the screen is 100 pixel, the vertical offset is 100 pixel, and the face size is a square with a side length of 100 pixel
 ExpWin.h_offs=100;
 ExpWin.v_offs=100;
 ExpWin.h_size=100;
 ExpWin.v_size=100;
 rk_aiq_user_api2_ae_setExpWinAttr(ctx, ExpWin);
```

<!-- Source EN PDF p.87; unit 948 -->

#### 6.6.14  rk_aiq_user_api2_ae_getExpWinAttr {#6614--rk_aiq_user_api2_ae_getexpwinattr}

<!-- Source EN PDF p.87; unit 949 -->

【説明】 AE統計ウィンドウのプロパティを取得します。

<!-- Source EN PDF p.87; unit 950 -->

【文法】

<!-- Source EN PDF p.87; unit 951 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_getExpWinAttr(const rk_aiq_sys_ctx_t* sys_ctx,const
 Uapi_ExpWin_t* ExpWin);
```

<!-- Source EN PDF p.87; unit 952 -->

【パラメータ】

<!-- Source EN PDF p.87; unit 953 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| ExpWin | ウィンドウプロパティパラメータ | 出力 |

<!-- Source EN PDF p.87; unit 954 -->

【戻り値】

<!-- Source EN PDF p.87; unit 955 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.87; unit 956 -->

【要件】

<!-- Source EN PDF p.87; unit 957 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.88; unit 958 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.88; unit 959 -->

#### 6.6.15  rk_aiq_user_api2_ae_queryExpResInfo {#6615--rk_aiq_user_api2_ae_queryexpresinfo}

<!-- Source EN PDF p.88; unit 960 -->

【説明】 AEの内部状態情報を取得します。

<!-- Source EN PDF p.88; unit 961 -->

【文法】

<!-- Source EN PDF p.88; unit 962 -->

```text
 XCamReturn
 rk_aiq_user_api2_ae_queryExpResInfo(const rk_aiq_sys_ctx_t* ctx,
 Uapi_ExpQueryInfo_t* pExpResInfo);
```

<!-- Source EN PDF p.88; unit 963 -->

【パラメータ】

<!-- Source EN PDF p.88; unit 964 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| pExpResInfo | AE内部状態情報構造体ポインタ | 出力 |

<!-- Source EN PDF p.88; unit 965 -->

【戻り値】

<!-- Source EN PDF p.88; unit 966 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.88; unit 967 -->

【要件】

<!-- Source EN PDF p.88; unit 968 -->

ヘッダファイル: rk_aiq_user_api2_ae.h、rk_aiq_uapi2_ae_int.h

<!-- Source EN PDF p.88; unit 969 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.88; unit 970 -->

### 6.7 モジュールレベルの API データ型 {#67---module-level-api-data-types}

<!-- Source EN PDF p.88; unit 971 -->

#### 6.7.1  Uapi_ExpSwAttr_t {#671--uapi_expswattr_t}

<!-- Source EN PDF p.88; unit 972 -->

【説明】

<!-- Source EN PDF p.88; unit 973 -->

AE共通機能制御パラメータ構造体。

<!-- Source EN PDF p.88; unit 974 -->

【定義】

<!-- Source EN PDF p.89; unit 975 -->

```text
 typedef struct Uapi_ExpSwAttrV2_s {
     rk_aiq_uapi_sync_t                 sync;
     uint8_t                            Enable;
     CalibDb_CamRawStatsModeV2_t        RawStatsMode;
     CalibDb_CamHistStatsModeV2_t       HistStatsMode;
     CalibDb_CamYRangeModeV2_t          YRangeMode;
     uint8_t                            AecRunInterval;
     RKAiqOPMode_t                      AecOpType;
     Cam15x15UCharMatrix_t              GridWeights;
     Uapi_AeAttrV2_t                    stAuto;
     Uapi_MeAttrV2_t                    stManual;
     Uapi_ExpSwAttr_AdvancedV2_t        stAdvanced;
 } Uapi_ExpSwAttrV2_t;
```

<!-- Source EN PDF p.89; unit 976 -->

【メンバー】

<!-- Source EN PDF p.89; unit 977 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | rk_aiq_uapi_sync_tの定義については、概要/APIの説明セクションを参照してください。 |
| 有効にする | AEC はスイッチを有効にします。 1. . Aecアルゴリズムをオンにします。 0 は、Aec アルゴリズムをオフにし、オフする前に値に暴露が残されます。 |
| 生の統計学 | AECモジュールの照度統計モード。CAM_RAWSTATSV2_MODE_Y/R/G/B の4つのモードがあり、デフォルトは Y モードです。 |
| ヒストスタディマデ | AECモジュールのヒストグラム統計モード。 モードはCAM_HISTV2_MODE_Y/R/G/Bで、デフォルトはYモードです。 |
| ヤンゲモデ | AecモジュールYチャンネルレンジモード。2つのモードはCAM_YRANGEV2_MODE_FULL/LIMITEDで、デフォルトはフルモードです。 |
| AecRunInterval | AE アルゴリズムは [0,255] の値範囲で実行され、デフォルト値は 0 です。値が 0 の場合、フレームごとに AE を実行します。値が 1 の場合、1 フレームごとに AE を実行します。等々。 |
| AecOpType | 露出モード、自動暴露(RK_AIQ_OP_MODE_AUTO)モード/マニュアル(RK_AIQ_OP_MODE_MANUAL)の露出モードに分けられて。 デフォルトは AUTO モードです。 手動露出モードは手動露出の価値を置くためにstManualと結合して使用する必要があります |
| グリッドウェイト | ウィンドウ (ヒストグラム) の重み、15*15 の配列要素を含む、値の範囲 [0,32] |
| stAuto | 自動露出パラメータの構造 |
| stManual | マニュアル露出パラメータの構造 |
| stAdvanced | パラメータ構造体 |

<!-- Source EN PDF p.89; unit 978 -->

関連するデータの種類

<!-- Source EN PDF p.89; unit 979 -->

rk_aiq_uapi_sync_t

<!-- Source EN PDF p.89; unit 980 -->

Uapi_ExpSwAttr_AdvancedV2_t

<!-- Source EN PDF p.89; unit 981 -->

Uapi_AeAttrV2_t

<!-- Source EN PDF p.90; unit 982 -->

Uapi_MeAttrV2_t

<!-- Source EN PDF p.90; unit 983 -->

6.7.1.1  Uapi_ExpSwAttr_AdvancedV2_t

<!-- Source EN PDF p.90; unit 984 -->

【説明】

<!-- Source EN PDF p.90; unit 985 -->

パラメータ構造体が推奨されます。

<!-- Source EN PDF p.90; unit 986 -->

【定義】

<!-- Source EN PDF p.90; unit 987 -->

```text
 typedef struct Aec_uapi_advanced_attr_s {
     bool                          enable;
     uint8_t                       GridWeights[15 * 15];
     bool                          SetAeRangeEn;
     Aec_LinAeRange_t              SetLinAeRange;
     Aec_HdrAeRange_t              SetHdrAeRange;
 } Aec_uapi_advanced_attr_t;
 typedef Aec_uapi_advanced_attr_t Uapi_ExpSwAttr_AdvancedV2_t;
```

<!-- Source EN PDF p.90; unit 988 -->

【メンバー】

<!-- Source EN PDF p.90; unit 989 -->

| メンバー名 | 説明 |
|---|---|
| 有効にする | 構造体のパラメータを優先するには 1 を設定します。 |
| グリッドウェイト | AE 重量、サイズ 15X15。 |
| テアランジェエン | 1 を設定して、自動露光コンポーネント範囲を設定します。 0 を設定し、デバッグファイルに応じて自動露光コンポーネント範囲を設定しません。 |
| テライト | リニア露出の自動露出コンポーネントのレンジパラメータ(最終的な有効範囲ではありません)の値 |
| テフドラーAeRange | HDR 露出範囲パラメータ値の自動露光コンポーネント(最終的な有効範囲ではありません) |

<!-- Source EN PDF p.90; unit 990 -->

【注意事項】

<!-- Source EN PDF p.90; unit 991 -->

Uapi_ExpSwAttrV2_t AE 重みのセットが構造体で定義されており、重みの数は 15X15 です。アルゴリズムは、ハードウェアによって構成された実際の重み数に応じて重みを拡張します。同様の顔を公開する必要がある場合は、Uapi_ExpSwAttr_AdvancedV2_t で定義された AE 重みのセットを使用できます。重みの数は 15X15 です。このアルゴリズムは、ハードウェアによって構成された実際の重みの数に従って重みを圧縮します。 Uapi_ExpSwAttr_Advanced_t で定義された AE 重みのセットを使用する場合は、enable を有効にして 1 に設定する必要があります。

<!-- Source EN PDF p.90; unit 992 -->

API を通じて AE パラメータ範囲を設定する場合は、SetAeRangeEn を 1 に設定する必要があります。それ以外の場合は、デバッグ ファイル内の自動露出パラメータ範囲がデフォルトで使用されます。露出パラメータ範囲の設定は、異なる露出モードに応じて SetLinAeRange と SetHdrAeRange の 2 つのセットに分かれています。このうち SetHdrAeRange はフレームごとの自動露出パラメータの範囲設定をサポートしています。さらに、最終的な有効露光時間とゲイン範囲は stAuto 構造体でクエリする必要がありますが、最終的な有効範囲ではなく、設定された範囲のみが照会されます。

<!-- Source EN PDF p.91; unit 993 -->

6.7.1.1.1 Aec_AeRange_t

<!-- Source EN PDF p.91; unit 994 -->

【説明】 AEパラメータの範囲を定義します。

<!-- Source EN PDF p.91; unit 995 -->

【定義】

<!-- Source EN PDF p.91; unit 996 -->

```text
 typedef struct Aec_AeRange_s {
     float                   Min;
     float                   Max;
 } Aec_AeRange_t;
```

<!-- Source EN PDF p.91; unit 997 -->

【メンバー】

<!-- Source EN PDF p.91; unit 998 -->

| メンバー名 | 説明 |
|---|---|
| 分 | 下限値 |
| マックス | 上限値 |

<!-- Source EN PDF p.91; unit 999 -->

6.7.1.1.2 Aec_LinAeRange_t

<!-- Source EN PDF p.91; unit 1000 -->

【説明】 AEリニアモードのパラメータ範囲を定義します。

<!-- Source EN PDF p.91; unit 1001 -->

【定義】

<!-- Source EN PDF p.91; unit 1002 -->

```text
 typedef struct Aec_LinAeRange_s {
     Aec_AeRange_t      stExpTimeRange;
     Aec_AeRange_t      stGainRange;
     Aec_AeRange_t      stIspDGainRange;
     Aec_AeRange_t      stPIrisRange;
 } Aec_LinAeRange_t;
```

<!-- Source EN PDF p.91; unit 1003 -->

【メンバー】

<!-- Source EN PDF p.91; unit 1004 -->

| メンバー名 | 説明 |
|---|---|
| stExpTimeRange | 露出時間の範囲、最大値と最小値をミリ秒単位で設定します。 |
| stGainRange | センサーはゲイン範囲をシミュレートし、最大値と最小値を設定します。 |
| stIspDGainRange | ISP デジタル ゲイン範囲、最大値と最小値の設定 |
| stPIrisRange | 絞り等価ゲイン範囲、P-Iris 絞りサイズ制御のみサポート |

<!-- Source EN PDF p.91; unit 1005 -->

【注意事項】

<!-- Source EN PDF p.91; unit 1006 -->

各露出成分の最大値・最小値が既定値の 0 の場合、設定した露出成分の範囲は適用されません。実際の最大値・最小値は、AecRoute の露出分解ルートノードに設定された最小値と最大値によって決まります。

<!-- Source EN PDF p.92; unit 1007 -->

各露出成分の最大/最小値が 0 でない場合、設定された露出成分の範囲が有効になり、設定された露出成分の範囲がセンサーまたは ISP の制限を超えない場合、各露出成分の実際の最大/最小値は設定された露出成分の範囲に従い、AecRoute 露出分解ルートが修正され、ノードの最大/最小値が設定された露出成分の最大/最小値に変更されます。センサーまたは ISP の制限を超えた場合、各露出コンポーネントの実際の最大/最小値は、AecRoute 露出分解ルート ノードの最大値と最小値の影響を受けます。

<!-- Source EN PDF p.92; unit 1008 -->

6.7.1.1.3 Aec_HdrAeRange_t

<!-- Source EN PDF p.92; unit 1009 -->

【説明】 AE HDRモードのパラメータ範囲を定義します。

<!-- Source EN PDF p.92; unit 1010 -->

【定義】

<!-- Source EN PDF p.92; unit 1011 -->

```text
 typedef struct Aec_HdrAeRange_s {
     Aec_AeRange_t      stExpTimeRange[3];
     Aec_AeRange_t      stGainRange[3];
     Aec_AeRange_t      stIspDGainRange[3];
     Aec_AeRange_t      stPIrisRange;
 } Aec_HdrAeRange_t;
```

<!-- Source EN PDF p.92; unit 1012 -->

【メンバー】

<!-- Source EN PDF p.92; unit 1013 -->

| メンバー名 | 説明 |
|---|---|
| stExpTimeRange | 露光時間範囲は秒の最大値と最小値を設定し、配列0/1/2はショートフレーム、中フレーム、それぞれ長いフレームです。 |
| stGainRange | センサーのアナログの利益の範囲は、最高および最低の価値を、配列0/1/2ですショート フレーム、中フレーム、長いフレーム置きます。 |
| stIspDGainRange | ISPのデジタル利益の範囲は、最高および最低の価値を、配列0/1/2置く短いフレーム、中型フレーム、長いフレームです。 |
| stPIrisRange | 絞り相当ゲイン値の範囲、最大値と最小値を設定 |

<!-- Source EN PDF p.92; unit 1014 -->

【注意事項】

<!-- Source EN PDF p.92; unit 1015 -->

stExpTimeRange、stGainRange、stIspDGainRangeは3人のメンバーと配列としてあらかじめ定義されています。2フレームHDRモードでは、メンバー0と1のみが有効で、ショートフレームとロングフレームに対応する露出コンポーネントの範囲をそれぞれ示しています。3フレームHDRモードでは、0-2は有効で、それぞれショート、中、およびロングフレームに対応する露出コンポーネント範囲を示します。

<!-- Source EN PDF p.92; unit 1016 -->

各露出成分の最大値・最小値が既定値の 0 の場合、設定した露出成分の範囲は適用されません。実際の最大値・最小値は、アルゴリズムで補正された露出分解ルートノードの最小値と最大値によって決まります。

<!-- Source EN PDF p.92; unit 1017 -->

各露出成分の最大値/最小値が 0 でない場合、設定された露出成分の範囲が有効になり、設定された露出成分の範囲がセンサーまたは ISP の制限を超えない場合、各露出成分の実際の最大/最小値は設定された露出成分の範囲に従い、露出分解ルートが修正され、ノードの最大/最小値が設定された露出成分の最大/最小値に変更されます。センサーやISPの制限がかかっている場合

<!-- Source EN PDF p.93; unit 1018 -->

各露光コンポーネントの実際の最大/最小値が、露出分解経路ノードの最大値と最小値の対象となります。 1106プラットフォームは、現時点ではispのdgain機能をサポートしていないため、stIspDGainRangeは一時的に無効です

<!-- Source EN PDF p.93; unit 1019 -->

6.7.1.2  Uapi_AeAttrV2_t

<!-- Source EN PDF p.93; unit 1020 -->

【説明】 AE自動露出のプロパティを定義します。

<!-- Source EN PDF p.93; unit 1021 -->

【定義】

<!-- Source EN PDF p.93; unit 1022 -->

```text
 typedef struct Uapi_AeAttrV2_s {
     Uapi_AeSpeedV2_t           stAeSpeed;
     DelayFrmNum
     uint8_t                    BlackDelayFrame;
     uint8_t                    WhiteDelayFrame;
     Auto/Fixed fps
     Uapi_AeFpsAttrV2_t         stFrmRate;
     Uapi_AntiFlickerV2_t       stAntiFlicker;
     auto range
     Aec_LinAeRange_t           LinAeRange;//result LinAerange
     Aec_HdrAeRange_t           HdrAeRange;//result HdrAerange
 } Uapi_AeAttrV2_t;
```

<!-- Source EN PDF p.93; unit 1023 -->

【メンバー】

<!-- Source EN PDF p.93; unit 1024 -->

| メンバー名 | 説明 |
|---|---|
| stAeSpeed | 自動露出調整速度 |
| ブラック・クレイフレーム | ターゲット値の下の画像の明るさがBlackDelayFrameフレームを超えた場合、自動暴露遅延プロパティは、Aeが調整を開始します |
| ホワイト・クレイフレーム | オートエクスポージャー遅延プロパティ、画像の明るさがWhiteDelayFrameフレームのターゲット値を超えた場合、Aeは調整を開始します |
| stFrmRate | 自動露出フレーム率モード構造、固定フレーム率モードまたは自動フレームの減少モード |
| stAntiFlicker | アンチ電源周波数フリッカーパラメータ |
| LinAeRange | リニアモードAEレンジ構成（最終有効リニア露光範囲） |
| HdrAeRange | HDRモードAE範囲構成（最終有効HDR露出範囲） |

<!-- Source EN PDF p.93; unit 1025 -->

【注意事項】

<!-- Source EN PDF p.93; unit 1026 -->

LinAeRange/HdrAeRange は、アルゴリズム内の検証補正後に実際に使用されるパラメーターの範囲です。 API で設定した AE パラメータ範囲がセンサーで制限されているパラメータ範囲を超える場合は、センサーで制限されているパラメータ範囲が使用されます。センサーによって制限されるパラメーターの範囲は、Rockchip_Tuning_Guide_ISP30_CN.pdf ドキュメントの AE モジュールの sensorinfo パラメーターに記載されています。

<!-- Source EN PDF p.94; unit 1027 -->

自動露光コンポーネント範囲を設定するには、API は上記 Uapi_ExpSwAttr_AdvancedV2_t のパラメーターを呼び出し、SetAeRangeEn を 1 に設定します。そうしないと、デバッグファイルの自動露光パラメータ範囲がデフォルトで使用されます。

<!-- Source EN PDF p.94; unit 1028 -->

6.7.1.2.1 Uapi_AeSpeedV2_t

<!-- Source EN PDF p.94; unit 1029 -->

【説明】 AEの条件付き速度プロパティを定義します。

<!-- Source EN PDF p.94; unit 1030 -->

【定義】

<!-- Source EN PDF p.94; unit 1031 -->

```text
 typedef struct CalibDb_AeSpeedV2_s {
     float                   DampOver;
     float                   DampUnder;
     float                   DampDark2Bright;
     float                   DampBright2Dark;
 } CalibDb_AeSpeedV2_t;
 typedef CalibDb_AeSpeedV2_t Uapi_AeSpeedV2_t;
```

<!-- Source EN PDF p.94; unit 1032 -->

【メンバー】

<!-- Source EN PDF p.94; unit 1033 -->

| メンバー名 | 説明 |
|---|---|
| ダンプオーバー | 周囲の明るさは安定しており、対象値よりも画像の明るさが高くなると、対応する露出調整速度、値範囲[0,1]。 |
| ダンプアンダー | 周囲の明るさは安定しており、対象値よりも画像の明るさが低い場合に対応する露出調整速度、値範囲[0,1]。 |
| DampDark2Bright(ダンプダーク2ブライト) | 周囲の明るさの変化、暗から光への対応する露出調整速度、値範囲[0,1]。 |
| ダンプライト2ダーク | 周囲の明るさの変化、照光から暗へ変化する暴露速度、値範囲[0,1]。 |

<!-- Source EN PDF p.94; unit 1034 -->

6.7.1.2.2 Uapi_AeFpsAttrV2_t

<!-- Source EN PDF p.94; unit 1035 -->

【説明】 AEフレームレートのプロパティを定義します。

<!-- Source EN PDF p.94; unit 1036 -->

【定義】

<!-- Source EN PDF p.94; unit 1037 -->

```text
 typedef struct CalibDb_AeFrmRateAttrV2_s {
     bool             isFpsFix;
     uint8_t          FpsValue;
 } CalibDb_AeFrmRateAttrV2_t;
 typedef CalibDb_AeFrmRateAttrV2_t Uapi_AeFpsAttrV2_t;
```

<!-- Source EN PDF p.94; unit 1038 -->

【メンバー】

<!-- Source EN PDF p.95; unit 1039 -->

| メンバー名 | 説明 |
|---|---|
| isFpsFix | 自動露出固定フレームレートモードが有効になっています。デフォルト値はFALSEで、自動フレーム削減モードが使用されます。TRUEの値は固定フレームレートモードを示します。 |
| フィードバック | フレームレートが固定されるときのみ有効で、デフォルト値が0の場合、ドライバーのデフォルトフレームレートは固定されます。値が0でないと、セットフレームレート値が使用されます。 |

<!-- Source EN PDF p.95; unit 1040 -->

6.7.1.2.3 Uapi_AntiFlickerV2_t

<!-- Source EN PDF p.95; unit 1041 -->

【説明】 フラッシュ防止のプロパティを定義します。

<!-- Source EN PDF p.95; unit 1042 -->

【定義】

<!-- Source EN PDF p.95; unit 1043 -->

```text
 typedef struct CalibDb_AntiFlickerAttrV2_s {
     bool                           enable;
     CalibDb_FlickerFreq_t          Frequency;
     CalibDb_AntiFlickerMode_t      Mode;
 } CalibDb_AntiFlickerAttrV2_t;
 typedef CalibDb_AntiFlickerAttrV2_t Uapi_AntiFlickerV2_t;
```

<!-- Source EN PDF p.95; unit 1044 -->

【メンバー】

<!-- Source EN PDF p.95; unit 1045 -->

| メンバー名 | 説明 |
|---|---|
| 有効にする | 力の頻度反フラッシュ機能によって有効な状態、0:反フラッシュ機能をオフにして下さい; 1:反フラッシュ機能のオンにして下さい |
| 周波数 | アンチフラッシュ周波数属性、総3フレームレートを含む、すなわち:AECV2_FLICKER_FREQUENCY_OFF(アンチフラッシュを有効にすると、ビットが0を有効にしたときに有効)、AECV2_FLICKER_FREQUENCY_50HZ、AECV2_FLICKER_FREQUENCY_60HZ、デフォルトはAECV2_FLICKER_FREQUENCY_50HZ(パワー周波数50Hz)です。 |
| モード | アンチフラッシュモード:AECV2_ANTIFLICKER_NORMAL_MODE(ノーマルアンチフラッシュモード)、AECV2_ANTIFLICKER_AUTO_MODE(自動防眩モード) |

<!-- Source EN PDF p.95; unit 1046 -->

【注意事項】

<!-- Source EN PDF p.95; unit 1047 -->

アンチフラッシュ機能をオフにするには、有効ビットを0に設定する必要があります。アルゴリズムは、Fluctor=AECV2_FLICKER_FREQUENCY_OFFを自動的に構成します。アンチフラッシュを有効にするビットが1に設定されている場合、アンチフラッシュ周波数はAECV2_FLICKER_FREQUENCY_OFFに設定され、周波数値は無効になり、デフォルト値はAECV2_FLICKER_FREQUENCY_50HZに使用されます。

<!-- Source EN PDF p.95; unit 1048 -->

AECV2_ANTIFLICKER_NORMAL_MODEの正常な反フラッシュ モードは、明るさに従って露出時間調節することができ、最低の露出時間は最低の露出時間によって限られる1/120秒(60Hz)か1/100秒で固定されます。

<!-- Source EN PDF p.95; unit 1049 -->

照明環境: 露光時間を光源の周波数に合わせることができるため、画像のちらつきを防ぎます。

<!-- Source EN PDF p.96; unit 1050 -->

高い明るさの環境: 明るさ、最も短い露出の時間が要求される高い。正常な反フラッシュ モードの最低の露出時間は光線源の頻度に一致しないし、過露に終って。 AECV2_ANTIFLICKER_AUTO_MODE は自動反フラッシュ モード、明るさに従って露出時間調節することができ、最低の露出時間はセンサーの最低の露出の時間に達することができます。通常の防眩モードからの相違は高い明るさの環境で主に反映されます。高い明るさの露出の露出時間に失敗します: 最低の露出は効果的に時間を計ります。

<!-- Source EN PDF p.96; unit 1051 -->

6.7.1.3  Uapi_MeAttrV2_t

<!-- Source EN PDF p.96; unit 1052 -->

【説明】

<!-- Source EN PDF p.96; unit 1053 -->

手動露出パラメータ設定は、露出モードに応じて LinearAE と HdrAE の 2 つのパラメータ セットに分かれています。

<!-- Source EN PDF p.96; unit 1054 -->

【定義】

<!-- Source EN PDF p.96; unit 1055 -->

```text
 typedef struct Uapi_MeAttrV2_s {
     Uapi_LinMeAttrV2_t     stLinMe;
     Uapi_HdrMeAttrV2_t     stHdrMe;
 } Uapi_MeAttrV2_t;
```

<!-- Source EN PDF p.96; unit 1056 -->

【関連するデータの種類】

<!-- Source EN PDF p.96; unit 1057 -->

Uapi_LinMeAttrV2_t

<!-- Source EN PDF p.96; unit 1058 -->

Uapi_HdrMeAttrV2_t

<!-- Source EN PDF p.96; unit 1059 -->

6.7.1.3.1 Uapi_LinMeAttrV2_t

<!-- Source EN PDF p.96; unit 1060 -->

【説明】

<!-- Source EN PDF p.96; unit 1061 -->

LinearAE の手動露出制御パラメータ。

<!-- Source EN PDF p.96; unit 1062 -->

【定義】

<!-- Source EN PDF p.96; unit 1063 -->

```text
 typedef struct Uapi_LinMeAttrV2_s {
     bool                 ManualTimeEn;
     bool                 ManualGainEn;
     bool                 ManualIspDgainEn;
     float                TimeValue;
     float                GainValue;
     float                IspDGainValue;
 } Uapi_LinMeAttrV2_t;
```

<!-- Source EN PDF p.96; unit 1064 -->

【メンバー】

<!-- Source EN PDF p.97; unit 1065 -->

| メンバー名 | 説明 |
|---|---|
| マニュアル時間En | 手動露出時間が有効、デフォルト値は 1 |
| マニュアルゲイン | 手動センサーゲイン有効、デフォルト値は 1 |
| 手動IspDgainEn | 手動 ISP デジタル ゲイン イネーブル、デフォルト値は 1 |
| 時間値 | 秒単位の手動露出時間値、センサーによって制限されるパラメータ値 |
| ゲインバリュー | 手動センサーゲイン値、センサーによって制限されるパラメータ値 |
| IspDGainValue | 手動 ISP デジタル ゲイン値、パラメータ値は ISP によって制限されます |

<!-- Source EN PDF p.97; unit 1066 -->

【注意事項】

<!-- Source EN PDF p.97; unit 1067 -->

このモジュール パラメータは、AeOptype = MANUAL の場合にのみ有効です。 ManualTimeEn、ManualGainEn、ManualIspDgainEn はすべて 1 で、これは手動モードです。上記 3 つのいずれかが有効になっていない限り、これは半自動モードです。上記の 4 つがすべて 0 の場合、自動モードと同等であり、システムはエラー リマインダーを報告します。

<!-- Source EN PDF p.97; unit 1068 -->

マニュアル/セミマニュアル モードでは、手動露出時間とゲインは自動モードの最大/最小露出時間とゲインによって制限されます。自動露出制限を超えると、代わりに自動モードの最大/最小値が使用されます。

<!-- Source EN PDF p.97; unit 1069 -->

RK356XはISPのデジタルゲインをサポートしていませんので、手動IspDgainEnとIspDGainValueは無効です。

<!-- Source EN PDF p.97; unit 1070 -->

6.7.1.3.2 Uapi_HdrMeAttrV2_t

<!-- Source EN PDF p.97; unit 1071 -->

【説明】

<!-- Source EN PDF p.97; unit 1072 -->

HdrAE の手動露出制御パラメータ。

<!-- Source EN PDF p.97; unit 1073 -->

【定義】

<!-- Source EN PDF p.97; unit 1074 -->

```text
 typedef struct Uapi_HdrMeAttrV2_s {
     bool                    ManualTimeEn;
     bool                    ManualGainEn;
     bool                    ManualIspDgainEn;
     Cam3x1FloatMatrix_t     TimeValue;
     Cam3x1FloatMatrix_t     GainValue;
     Cam3x1FloatMatrix_t     IspDGainValue;
 } Uapi_HdrMeAttrV2_t;
```

<!-- Source EN PDF p.97; unit 1075 -->

【メンバー】

<!-- Source EN PDF p.97; unit 1076 -->

変数は、Uapi_LinMeAttrV2_tと同じ意味を持っています。

<!-- Source EN PDF p.97; unit 1077 -->

【注意事項】

<!-- Source EN PDF p.97; unit 1078 -->

TimeValue/GainValue/IspDGainValue は 3 つのメンバーを持つ配列です。 HDR 2 フレーム モードでは、配列 [0-1] のメンバーが有効で、それぞれ短いフレームと長いフレームを表します。 HDR 3 フレーム モードでは、配列 [0-2] のメンバーが有効で、それぞれ短いフレーム、中程度のフレーム、および長いフレームに対応します。

<!-- Source EN PDF p.97; unit 1079 -->

マニュアル/セミマニュアル モードでは、手動露出時間とゲインは自動モードの最大/最小露出時間とゲインによって制限されます。自動露出制限を超えると、代わりに自動モードの最大/最小値が使用されます。

<!-- Source EN PDF p.97; unit 1080 -->

RK356Xは、現在ISPデジタルゲインをサポートしていないため、手動IspDgainEn、IspDGainValueは無効です。

<!-- Source EN PDF p.98; unit 1081 -->

#### 6.7.2  Uapi_LinAeRouteAttr_t {#672--uapi_linaerouteattr_t}

<!-- Source EN PDF p.98; unit 1082 -->

【説明】 AEリニア露光分解パスのプロパティを定義します。

<!-- Source EN PDF p.98; unit 1083 -->

【定義】

<!-- Source EN PDF p.98; unit 1084 -->

```text
 typedef struct CalibDb_LinAeRoute_AttrV2_s {
     float* TimeDot;
     int TimeDot_len;
     float* GainDot;
     int GainDot_len;
     float* IspDGainDot;
     int IspDGainDot_len;
     int* PIrisDot;
     int PIrisDot_len;
 } CalibDb_LinAeRoute_AttrV2_t;
 typedef struct Uapi_LinAeRouteAttr_s {
   rk_aiq_uapi_sync_t            sync;
   CalibDb_LinAeRoute_AttrV2_t   Params;
 } Uapi_LinAeRouteAttr_t;
```

<!-- Source EN PDF p.98; unit 1085 -->

【メンバー】

<!-- Source EN PDF p.98; unit 1086 -->

| メンバー名 | 説明 |
|---|---|
| タイムドット | 秒単位のセンサー露出時間ノード |
| ゲインドット | センサー露出ゲイン ノード、 |
| イスプゲインドット | ISPデジタルゲインノード |
| ピリスゲインドット | 開口等価ゲインノード |

<!-- Source EN PDF p.98; unit 1087 -->

【注意事項】

<!-- Source EN PDF p.98; unit 1088 -->

露出分解曲線ノードの数に制限はありませんが、6 つ未満にしないことをお勧めします。

<!-- Source EN PDF p.98; unit 1089 -->

ノードの露出は、露出時間、センサー ゲイン、ISP デジタル ゲイン、絞り等価ゲインなどの各コンポーネントの積です。ノードのエクスポージャは単調増加する必要があります。つまり、後のノードのエクスポージャは前のノードのエクスポージャより大きくなければなりません。最初のノードのエクスポージャが最も少なく、2 番目のノードのエクスポージャが最も大きくなります。

<!-- Source EN PDF p.98; unit 1090 -->

ノード内の露出時間コンポーネントは秒単位であり、最小値は 0 にすることができ、実際の最小露出時間コードはセンサーの制限に従って内部で修正されます。

<!-- Source EN PDF p.98; unit 1091 -->

絞りコンポーネントは P-Iris のみをサポートし、DC-Iris はサポートされていません。 P アイリス相当ゲイン コンポーネントは、Airis オート アイリス機能が有効な場合にのみ有効です。それ以外の場合、デフォルトの絞りは初期値サイズに固定されます。 P-iris の等価ゲインの計算については、AecIrisCtrl モジュールで詳しく説明されています。

<!-- Source EN PDF p.98; unit 1092 -->

設定された露出分解経路ノードは最終的な露光分解ルートではありません。 システムの最終露出コンポーネントの実際の最大/小値は、露出分解ノードと手動で構成された露光コンポーネントの最大/小値の組み合わせで決定されます。 最初に、露出分解経路のノードの最大/小値の1番目の補正を行います。

<!-- Source EN PDF p.99; unit 1093 -->

ノードの最大/最小値が SENSOR または ISP の制限を超えない場合、ノードの最大/最小値は変更されません。ノードの最大/小値がセンサーまたは ISP の制限を超える場合、ノードの最大/小値はセンサーまたは ISP の制限に従います。手動で設定した露出成分の最大値/最小値が 0 の場合、最終的な有効露出分解ルートは最初の補正の分解ルートに従います。手動で設定された露出成分の最大/小値が 0 ではなく、設定された最大/小値がセンサーまたは ISP の制限を超えない場合、露出分解ルートが 2 回目に修正され、ノードの最大/小値は手動で設定された範囲に従います。露出成分の最大値・小値がセンサーやISPの限界を超えて設定されている場合は、露出分解ルートのノードの露出成分の最大値・小値が1次補正の結果の対象となります。隣接するノードのエクスポージャが増加する場合、1 つのエクスポージャ コンポーネントのみが増加し、他のエクスポージャ コンポーネントは固定されます。追加されたコンポーネントによって、ルートのそのセグメントの割り当て戦略が決まります。たとえば、ゲイン コンポーネントが増加し、他のコンポーネントが固定されている場合、ルートのこのセグメントの分配戦略はゲイン ファーストになります。

<!-- Source EN PDF p.99; unit 1094 -->

RK356Xは、現在ISPデジタルゲインをサポートしていないため、IspgainDotは無効です。

<!-- Source EN PDF p.99; unit 1095 -->

#### 6.7.3  Uapi_HdrAeRouteAttr_t {#673--uapi_hdraerouteattr_t}

<!-- Source EN PDF p.99; unit 1096 -->

【説明】 AE HDR 露出分解パスのプロパティを定義します。

<!-- Source EN PDF p.99; unit 1097 -->

【定義】

<!-- Source EN PDF p.99; unit 1098 -->

```text
 typedef struct CalibDb_HdrAeRoute_AttrV2_s {
     float* Frm0TimeDot;
     int Frm0TimeDot_len;
     float* Frm0GainDot;
     int Frm0GainDot_len;
     float* Frm0IspDGainDot;
     int Frm0IspDGainDot_len;
     float* Frm1TimeDot;
     int Frm1TimeDot_len;
     float* Frm1GainDot;
     int Frm1GainDot_len;
     float* Frm1IspDGainDot;
     int Frm1IspDGainDot_len;
     float* Frm2TimeDot;
     int Frm2TimeDot_len;
     float* Frm2GainDot;
     int Frm2GainDot_len;
     float* Frm2IspDGainDot;
     int Frm2IspDGainDot_len;
     int* PIrisDot;
     int PIrisDot_len;
 } CalibDb_HdrAeRoute_AttV2r_t;
 typedef struct Uapi_HdrAeRouteAttr_s {
   rk_aiq_uapi_sync_t            sync;
   CalibDb_HdrAeRoute_AttrV2_t   Params;
 } Uapi_HdrAeRouteAttr_t;
```

<!-- Source EN PDF p.100; unit 1099 -->

【メンバー】

<!-- Source EN PDF p.100; unit 1100 -->

| メンバー名 | 説明 |
|---|---|
| Frm0/1/2TimeDotの特長 | 秒単位で時間ノードを露光します。 HDR 2フレームモードでは、Fram0/1TimeDotのみが有効です。 HDR 3フレームモードでは、Fram0/1/2TimeDotが有効です。 FRM0~3は短距離から長期間にわたる露出までのフレームのシーケンス番号です |
| Frm0/1/2GainDotの特長 | センサーゲインノード。 Hdr 2フレームモードでは、Fram0/1GainDotのみが有効です。 HDR 3フレームモードでは、Fram0/1/2GainDotが有効です。 ここには1x単位の実際の値です。 FRM0~3は短距離から長期間にわたる露出までのフレームのシーケンス番号です |
| Frm0/1/2IspDGainDotの特長 | ISPのデジタルゲインノード。 Hdr 2フレームモードでは、Fram0/1IspDGainDotのみが有効です。 HDR 3フレームモードでは、Fram0/1/2IspDGainDotが有効です。 ここには1x単位の実際の値です。 FRM0~3は短距離から長期間にわたる露出までのフレームのシーケンス番号です |
| PIrisDot(ピリスドット) | 絞りは、ゲイン値が1x単位の実際の値であるゲインノードと等しいです。 |

<!-- Source EN PDF p.100; unit 1101 -->

【注意事項】

<!-- Source EN PDF p.100; unit 1102 -->

露出分解曲線ノードの数に制限はありません。スムーズな露出分解を実現するには、少なくとも 6 つのノードを設定することをお勧めします。

<!-- Source EN PDF p.100; unit 1103 -->

HDR 2 フレーム モードでは、実際の短いフレームと長いフレームにそれぞれ対応する、Frm0/1TimeDot、Frm0/1GainDot、Frm0/1IspDGainDot のみを設定する必要があることに注意してください。 HDR 3 フレーム モードでは、それぞれ短フレーム、中フレーム、長フレームに対応して、Frm0/1/2TimeDot、Frm0/1/2GainDot、Frm0/1/2IspDGainDot を設定する必要があります。 HDR モードで各フレームのセンサー露出時間を設定する場合は、露出時間を合理的に割り当てる必要があります。各フレームの露出時間の合計 \*\* は、フレーム レートで許可される最大露出時間を超えることはできません\*\*!

<!-- Source EN PDF p.100; unit 1104 -->

ノードの露出は、露出時間、センサー ゲイン、ISP デジタル ゲイン、絞り等価ゲインなどの各コンポーネントの積です。ノードのエクスポージャは単調増加する必要があります。つまり、後のノードのエクスポージャは前のノードのエクスポージャより大きくなければなりません。最初のノードのエクスポージャが最も少なく、2 番目のノードのエクスポージャが最も大きくなります。

<!-- Source EN PDF p.100; unit 1105 -->

ノード内の露出時間コンポーネントは秒単位であり、最小値は 0 にすることができ、実際の最小露出時間コードはセンサーの制限に従って内部で修正されます。

<!-- Source EN PDF p.100; unit 1106 -->

絞りコンポーネントは P-Iris のみをサポートし、DC-Iris はサポートされていません。 P アイリス相当ゲイン コンポーネントは、Airis オート アイリス機能が有効な場合にのみ有効です。それ以外の場合、デフォルトの絞りは初期値サイズに固定されます。 P-iris の等価ゲインの計算については、AecIrisCtrl モジュールで詳しく説明されています。

<!-- Source EN PDF p.100; unit 1107 -->

設定された露出分解ルートノードは、最終的な露出分解ルートではありません。システムの各最終露出コンポーネントの実際の最大/小さい値は、露出分解ノードと手動で設定された露出コンポーネントの最大/小さい値の組み合わせによって決定されます。まず、露出分解ルートのノードの最大/最小値の最初の補正を行い、ノードの最大/最小値が SENSOR または ISP の制限を超えない場合、ノードの最大/最小値は変更されません。ノードの最大/小値がセンサーまたは ISP の制限を超える場合、ノードの最大/小値はセンサーまたは ISP の制限に従います。手動で設定した露出成分の最大値/最小値が 0 の場合、最終的な有効露出分解ルートは最初の補正の分解ルートに従います。手動で設定した露出成分の最大/小値が0ではなく、設定した最大/小値がSENSORまたはISPの制限を超えない場合、露出分解ルートが補正されます。

<!-- Source EN PDF p.101; unit 1108 -->

2 回目では、ノードの最大値/最小値は手動で設定された範囲の影響を受けます。露出成分の最大値・小値がセンサーやISPの限界を超えて設定されている場合は、露出分解ルートのノードの露出成分の最大値・小値が1次補正の結果の対象となります。隣接するノードのエクスポージャが増加する場合、1 つのエクスポージャ コンポーネントのみが増加し、他のエクスポージャ コンポーネントは固定されます。追加されたコンポーネントによって、ルートのそのセグメントの割り当て戦略が決まります。たとえば、ゲイン コンポーネントが増加し、他のコンポーネントが固定されている場合、ルートのこのセグメントの分配戦略はゲイン ファーストになります。

<!-- Source EN PDF p.101; unit 1109 -->

356X は現在 ISP デジタル ゲインをサポートしていないため、Frm0/1/2ispDGainDot は無効です。

<!-- Source EN PDF p.101; unit 1110 -->

#### 6.7.4  Uapi_LinExpAttrV2_t {#674--uapi_linexpattrv2_t}

<!-- Source EN PDF p.101; unit 1111 -->

【説明】

<!-- Source EN PDF p.101; unit 1112 -->

AE 線形露出調整パラメータを定義します。

<!-- Source EN PDF p.101; unit 1113 -->

【定義】

<!-- Source EN PDF p.101; unit 1114 -->

```text
 typedef struct CalibDb_LinearAE_AttrV2_s {
     uint8_t RawStatsEn;
     float ToleranceIn;
     float ToleranceOut;
     float Evbias;
     CalibDb_AeStrategyModeV2_t      StrategyMode;
     CalibDb_LinExpInitExpV2_t       InitExp;
     CalibDb_LinAeRoute_AttrV2_t     Route;
     CalibDb_AecDynamicSetpointV2_t  DySetpoint;
     CalibDb_AecBacklightV2_t        BackLightCtrl;
     CalibDb_AecOverExpCtrlV2_t OverExpCtrl;
 } CalibDb_LinearAE_AttrV2_t;
 typedef struct Uapi_LinExpAttrV2_s {
   rk_aiq_uapi_sync_t            sync;
   CalibDb_LinearAE_AttrV2_t     Params;
 } Uapi_LinExpAttrV2_t;
```

<!-- Source EN PDF p.101; unit 1115 -->

【メンバー】

<!-- Source EN PDF p.102; unit 1116 -->

| メンバー名 | 説明 |
|---|---|
| RawStatsEn | Raw ドメイン統計輝度関数を使用してリニア露光が有効になります |
| エフバイアス | 自動露出を調節するとき、露出量の割合偏差は%です参照値範囲は[-200, +200]です。 |
| 許容差イン/アウト | 自動露出を調整するときの画像の明るさの許容範囲。単位は%、値の範囲は[0,100]です。 |
| 戦略モード | 自動暴露戦略モード、優先度の高い方、または低光優先度[一時的に非アクティブ] |
| ダイセットポイント | 自動露出調整の動的ターゲット明るさ値属性、露出量と動的に変化します |
| バックライトコントロール | 逆光補正機能パラメータ |
| オーバーエクスプコントロール | 眩しさ抑制機能パラメータ |

<!-- Source EN PDF p.102; unit 1117 -->

【注意事項】

<!-- Source EN PDF p.102; unit 1118 -->

特別なシナリオでのターゲット輝度値 (固定/動的) の微調整 (SetPoint/IRSetPoint) のための EvBias。真の有効ターゲット輝度は、(SetPoint)\*[1+abs(EvBias)/100]^[EvBias/abs(EvBias)] です。 EvBias=100 が設定されている場合、ターゲットの明るさはデフォルト パラメーターの 2 倍になります。 EvBias=-100 の場合、ターゲットの明るさはデフォルト パラメータの 1/2 になります。

<!-- Source EN PDF p.102; unit 1119 -->

AE 画面の明るさの許容値を Tolerance とし、AE が収束したときの明るさ値 B が[真の実効ターゲット輝度 X(1-許容値/100)、真実効ターゲット輝度 X(1+許容値/100)]の範囲内になるようにします。 ToleranceIn/Out の設定が大きいと、一方では AE の応答速度に影響し、他方では EvBias 値に影響します。 EvBias 調整の間隔値が ToleranceIn/Out より小さい場合、明るさ調整が有効にならない場合があります。

<!-- Source EN PDF p.102; unit 1120 -->

StrategyMode は現在無効です。

<!-- Source EN PDF p.102; unit 1121 -->

【関連するデータの種類】

<!-- Source EN PDF p.102; unit 1122 -->

CalibDb_AecDynamicSetpointV2_t

<!-- Source EN PDF p.102; unit 1123 -->

CalibDb_AecBacklightV2_t

<!-- Source EN PDF p.102; unit 1124 -->

CalibDb_AecOverExpCtrlV2_t

<!-- Source EN PDF p.102; unit 1125 -->

6.7.4.1  CalibDb_AecDynamicSetpointV2_t

<!-- Source EN PDF p.102; unit 1126 -->

【説明】 AEの動的目標値を定義します。

<!-- Source EN PDF p.102; unit 1127 -->

【定義】

<!-- Source EN PDF p.102; unit 1128 -->

```text
 typedef struct CalibDb_AecDynamicSetpointV2_s {
     float* ExpLevel;
     int ExpLevel_len;
     float* DySetpoint;
     int DySetpoint_len;
 } CalibDb_AecDynamicSetpointV2_t;
```

<!-- Source EN PDF p.103; unit 1129 -->

【メンバー】

<!-- Source EN PDF p.103; unit 1130 -->

| メンバー名 | 説明 |
|---|---|
| エクスコーストレベル | 動的露光ノード属性、ノード値は現在の露光値であり、ノード数が制限されていないため、露出の移行がスムーズに行えるように、少なくとも6ノードを設定することをお勧めします。 |
| ダイセットポイント | 動的ターゲットの明るさ値ノード属性、ノード値が露出量と動的に変化し、露出ノード値が大きいほど、ターゲットの明るさノード値が小さくなり、露光ノードが1対1で対応します。 ノード数が制限されていないため、ExpLevel ノード数と一致する必要があります。少なくとも 6 ノードを設定して露出の移行をスムーズに防ぐことをお勧めします。 |

<!-- Source EN PDF p.103; unit 1131 -->

#### 6.7.5  Uapi_HdrExpAttrV2_t {#675--uapi_hdrexpattrv2_t}

<!-- Source EN PDF p.103; unit 1132 -->

【説明】 AE HDR露出デバッグパラメータを定義します。

<!-- Source EN PDF p.103; unit 1133 -->

【定義】

<!-- Source EN PDF p.103; unit 1134 -->

```text
 typedef struct CalibDb_HdrAE_AttrV2_s {
     float ToleranceIn;
     float ToleranceOut;
     float Evbias;
     CalibDb_AeStrategyModeV2_t StrategyMode;
     float LumaDistTh; //used for area-growing
     CalibDb_HdrExpInitExpV2_t InitExp;
     CalibDb_HdrAeRoute_AttrV2_t Route;
     CalibDb_ExpRatioCtrlV2_t ExpRatioCtrl;
     CalibDb_LongFrmCtrlV2_t LongFrmMode;
     CalibDb_LfrmCtrlV2_t LframeCtrl;
     CalibDb_MfrmCtrlV2_t MframeCtrl;
     CalibDb_SfrmCtrlV2_t SframeCtrl;
 } CalibDb_HdrAE_AttrV2_t;
 typedef struct Uapi_HdrExpAttrV2_s {
   rk_aiq_uapi_sync_t            sync;
   CalibDb_HdrAE_AttrV2_t        Params;
 } Uapi_HdrExpAttrV2_t;
```

<!-- Source EN PDF p.103; unit 1135 -->

【メンバー】

<!-- Source EN PDF p.104; unit 1136 -->

| メンバー名 | 説明 |
|---|---|
| 許容差イン/アウト | 自動露出を調整するときの画像の明るさの許容範囲。単位は%、値の範囲は[0,100]です。 |
| ロングフロムモード | ロングフレームモードパラメータ |
| 戦略モード | 自動露出の作戦モード、高い優先度か低いライト優先度(AECV2_STRATEGY_MODE_LOWLIGHT_PRIOR/AECV2_STRATEGY_MODE_HIGHLIGHT_PRIOR) |
| エヴァビアス | 自動露出を調節するとき、露出量の割合偏差は%です参照値範囲は[-200, +200]です。 |
| ExpRatioCtrl | HDrAE 露出率制御モジュール、HDR モードのマルチフレーム合成でのみ有効 |
| LframeCtrl | ロングフレーム制御パラメータ |
| MframeCtrl | ミディアム フレーム コントロール パラメータ、HDR 3 フレーム モードでのみ有効 |
| SframeCtrl | ショートフレーム制御パラメータ |

<!-- Source EN PDF p.104; unit 1137 -->

【関連するデータの種類】

<!-- Source EN PDF p.104; unit 1138 -->

CalibDb_LFrameCtrlV2_t

<!-- Source EN PDF p.104; unit 1139 -->

CalibDb_MFrameCtrlV2_t

<!-- Source EN PDF p.104; unit 1140 -->

CalibDb_SFrameCtrlV2_t

<!-- Source EN PDF p.104; unit 1141 -->

#### 6.7.6  Uapi_IrisAttrV2_t {#676--uapi_irisattrv2_t}

<!-- Source EN PDF p.104; unit 1142 -->

【説明】

<!-- Source EN PDF p.104; unit 1143 -->

絞り制御パラメータ。

<!-- Source EN PDF p.104; unit 1144 -->

【定義】

<!-- Source EN PDF p.104; unit 1145 -->

```text
 typedef struct CalibDb_AecIrisCtrlV2_s {
     uint8_t Enable;
     CalibDb_IrisTypeV2_t IrisType;
     RKAiqOPMode_t IrisOpType;
     CalibDb_MIris_AttrV2_t ManualAttr;
     CalibDb_PIris_AttrV2_t PIrisAttr;
     CalibDb_DCIris_AttrV2_t DCIrisAttr;
 } CalibDb_AecIrisCtrlV2_t;
 typedef struct Uapi_IrisAttrV2_s {
   rk_aiq_uapi_sync_t            sync;
   CalibDb_AecIrisCtrlV2_t       Params;
 } Uapi_IrisAttrV2_t;
```

<!-- Source EN PDF p.104; unit 1146 -->

【メンバー】

<!-- Source EN PDF p.105; unit 1147 -->

| メンバー名 | 説明 |
|---|---|
| 有効にする | 自動アイリス制御機能有効 |
| 虹彩の種類 | 絞りタイプ、P(i.e.) P-irisの開きかDC (すなわち。 DC-irisの開き) |
| ライブラリ | 開き制御モード:自動(RK_AIQ_OP_MODE_AUTO)モード/手動(RK_AIQ_OP_MODE_MANUAL)モードに分けられる |
| 手動属性 | 手動絞りパラメータ |
| PIrisAttr | P-アパーチャ属性パラメータ |
| DCIrisAttr | DC アパーチャ プロパティ パラメータ |

<!-- Source EN PDF p.105; unit 1148 -->

6.7.6.1  CalibDb_MIris_AttrV2_t

<!-- Source EN PDF p.105; unit 1149 -->

【説明】

<!-- Source EN PDF p.105; unit 1150 -->

手動絞りパラメータ。

<!-- Source EN PDF p.105; unit 1151 -->

【定義】

<!-- Source EN PDF p.105; unit 1152 -->

```text
 typedef struct CalibDb_MIris_AttrV2_s {
     int PIrisGainValue;
     int DCIrisHoldValue;
 } CalibDb_MIris_AttrV2_t;
```

<!-- Source EN PDF p.105; unit 1153 -->

【メンバー】

<!-- Source EN PDF p.105; unit 1154 -->

| メンバー名 | 説明 |
|---|---|
| PIrisGainValue | 手動P-apertureの同等の利益価値、P-aperture装置によって限られる変数価値は、値範囲[1,1024]です |
| デイシスゴールドバリュー | DC の開きの HoldValue の価値は DC の開き装置、価値範囲に関連しています [0,100] |

<!-- Source EN PDF p.105; unit 1155 -->

【注意事項】

<!-- Source EN PDF p.105; unit 1156 -->

IrisOpType = RK_AIQ_OP_MODE_MANUAL、手動開きが有効になりました。 開口部タイプがP-開口部の場合、PirisGainValueのみが有効です。 開口部タイプがDC開口部の場合、DCIrisHoldValueのみ有効です。

<!-- Source EN PDF p.105; unit 1157 -->

DCIrisHoldValue、手動モードでモーターの PWM デューティ サイクル値を直接設定します。値の範囲は [0,100]。 HoldValue 値が手動モード (つまり、AecIrisCtrl の ClosePwmDuty から OpenPwmDuty の範囲の値) に設定されている場合、DC 絞りの絞り値は現在のサイズのままになります。設定した値が OpenPwmDuty より大きい場合、絞りがオンになり、値が大きいほど開く速度が速くなります。設定した値が ClosePwmDuty より小さい場合は絞りがオフになり、値が小さいほど閉じる速度が速くなります。

<!-- Source EN PDF p.106; unit 1158 -->

6.7.6.2  CalibDb_PIris_AttrV2_t

<!-- Source EN PDF p.106; unit 1159 -->

【説明】

<!-- Source EN PDF p.106; unit 1160 -->

P アパーチャ属性パラメータ。

<!-- Source EN PDF p.106; unit 1161 -->

【定義】

<!-- Source EN PDF p.106; unit 1162 -->

```text
 #define AEC_PIRIS_STAP_TABLE_MAX (1024)
 typedef struct CalibDb_PIris_AttrV2_s {
     uint16_t              TotalStep;
     uint16_t              EffcStep;
     bool                  ZeroIsMax;
     uint16_t              StepTable[AEC_PIRIS_STAP_TABLE_MAX];
 } CalibDb_PIris_AttrV2_t;
```

<!-- Source EN PDF p.106; unit 1163 -->

【メンバー】

<!-- Source EN PDF p.106; unit 1164 -->

| メンバー名 | 説明 |
|---|---|
| トータルステップ | P-irisステッピングモータのステップ数が合計で、P-irisレンズに特異的なサイズが関連しています。 |
| EffcStep(エフックステップ) | P-irisステッピングモータで利用可能なステップ数、特定のサイズはP-irisレンズに関連しています |
| ゼロIsMax | P-irisステッピングモータのstep0が最大開口位置に対応するかどうか、P-irisレンズに特定の値が関連しています。 この値は0です。つまり、ステッピングモータ位置がstep0の場合、開きは最小限に変わります。値が1です。つまり、ステッピングモータ位置がstep0の場合、絞りが最大になります。 |
| ステップテーブル | P-irisステッピングモータの位置のマッピングテーブルは、絞りの同等のゲインに、特定の値はP-irisレンズに関連しています |

<!-- Source EN PDF p.106; unit 1165 -->

6.7.6.3  CalibDb_DCIris_AttrV2_t

<!-- Source EN PDF p.106; unit 1166 -->

【説明】

<!-- Source EN PDF p.106; unit 1167 -->

DCアパーチャ特性。

<!-- Source EN PDF p.106; unit 1168 -->

【定義】

<!-- Source EN PDF p.106; unit 1169 -->

```text
 typedef struct CalibDb_DCIris_AttrV2_s {
     float       Kp;
     float       Ki;
     float       Kd;
     int         MinPwmDuty;
     int         MaxPwmDuty;
     int         OpenPwmDuty;
     int         ClosePwmDuty;
 } CalibDb_DCIris_AttrV2_t;
```

<!-- Source EN PDF p.107; unit 1170 -->

【メンバー】

<!-- Source EN PDF p.107; unit 1171 -->

| メンバー名 | 説明 |
|---|---|
| ケップ | 開口部の切替速度を極端に変化させるスケール係数、値が大きいほど、軽い開きが時間円が開き、閉まるにつれて変化する速度を制限するスケール要因。 この値が大きすぎると、調整プロセスブレーキが先になるので、長い調整時間になります。この値が小さい場合は、ブレーキは調整プロセス中に遅れます。これによりオーバーシュートの増加が生じる。 DC-irisレンズや回路特性に適している。 推奨値は0.5です。 値の範囲は[0,1]です。 |
| ユキ | 絞りの切替速度を調整する統合係数、開きが開き、閉じる速度が大きい。 この値が大きすぎて、盗撮が容易で、発振を引き起こします。この値が小さすぎると、開口調整速度が遅くなり周囲の明るさが急激に変化するときに発振が起こります。 推奨値は0.2です。 値の範囲は[0,1]です。 |
| ケドキ | 絞りの切替速度を調整する差異係数、値が大きいほど、開きが開き、閉じる速度が大きい。 推奨値は0.3です。 値の範囲は[0,1]です。 |
| ミンプムデュティ | 最小PWMデューティサイクル、特定のサイズはDC-irisレンズと回路特性に関係しています。 値が小さくなり、サポートされた絞りが閉じるのがより速くなりますが、開きの振動を引き起こす傾向があります。 値範囲は[0,100]で、デフォルト値は0です。 |
| マックスプムデュティ | PWMの最大デューティサイクルは、DC-irisレンズと回路特性に%の特定のサイズが関連しています。 より高い値がサポートされた開きを速く開き、価値が小さいほど、開きの制御が最大開口前に終了する可能性があります。 値範囲は[0,100]で、デフォルト値は100です。 |
| プムドゥティ | PWMの義務サイクルは開口部が開口すると、開きPWMのデューティサイクルがより高い(含まれていない)OpenPwmDutyです。 DC-irisレンズに特異サイズが関連しており、%となります。 |
| クローズプムデュティ | PWMの義務サイクルは、開口部がオフになったときにしきい値、開口部がPWMのデューティサイクルがより少ない(含まれていない)閉じるPwmDuty。 特定のサイズはDC-アイリスレンズに関連し、%です。 |

<!-- Source EN PDF p.107; unit 1172 -->

【注意事項】

<!-- Source EN PDF p.107; unit 1173 -->

オートアイリス機能がオフになっている場合、DC アイリス絞りの場合、デフォルトで最大値にオンになります。 P アイリス絞りの場合、最大絞りに対応するステッピング モーターの位置がデフォルトでオンになります。上記の絞り位置を変更したい場合は、AecInitValue モジュールの InitPIrisGainValue と InitDCIrisDutyValue を変更できます。

<!-- Source EN PDF p.107; unit 1174 -->

自動アイリス Airis アルゴリズムの基本的な制御フローは次のとおりです。

<!-- Source EN PDF p.107; unit 1175 -->

DC-irisレンズでは、Airisは、ターゲットの明るさの偏差に基づいてDC-irisレンズの絞りサイズを制御します。 露出が最小値に達し、現在の明るさがターゲット明るさ許容範囲を超えた場合、AE 制御は終了し、露光時間と暴露利益を固定して AIRIS 制御範囲を入力します。 現在のスクリーンの明るさが安定してPWMの義務なら

<!-- Source EN PDF p.108; unit 1176 -->

DC-iris の絞りが OpenPwmDuty より大きい場合、現在の絞りが最大に達したと見なされ、Airis の絞り制御が解除され、制御が AE に渡されます。

<!-- Source EN PDF p.108; unit 1177 -->

P アイリス レンズの場合、絞り制御は AecRoute モジュールを介して実行されます。 P アイリス レンズの絞りサイズは同等のゲインに変換され、露出分解の計算に加わります。

<!-- Source EN PDF p.108; unit 1178 -->

P-irisステッピングモータ位置と絞りの同等のゲインマッピングテーブルステップテーブルは、一般的に、ステッピングモータ位置とレンズメーカーが提供する絞りの差異間の対応に応じて作られています。 P-irisの制御は、AEのAecRouteモジュールによって制御され、開きの開きサイズを等しく増加させるため、P-irisコントロールは良好なリニアリティを持つ必要があります。 同等利益は、F1.0の1024の同等利益で、F1.4の512の相当利得点が1,1024から及ぶ。F32.0の同等利益は1となります。 テーブルを作るとき、ステップパーモータ位置に対応する開きの開きを等価な利益に変える必要があります。ステップテーブルに記入し、ステップパーモータ位置(すなわちステップ0、ステップ1...)に応じて増分するように修正します。 stepN)。

<!-- Source EN PDF p.108; unit 1179 -->

TotalStep は P アイリス ステッピング モーターの合計ステップ数を表し、特定のサイズは P アイリス レンズに関連します。 EffcStep は、P アイリス ステッピング モーターで利用可能なステップ数を示します。これは通常、TotalStep よりも小さくなります。絞りの閉端付近の位置は等価ゲインに相当する値の誤差が大きく、アイリス調整時に発振しやすいため、通常は絞りの閉端付近のステップ位置は使用されません。

<!-- Source EN PDF p.108; unit 1180 -->

表 4-1 は、P アイリス ステッピング モーターの位置と絞りの絞り値および等価ゲインに対応する表であり、この表を例として StepTable の設定方法を説明します。表 4-1 の列 1-2 および 4-5 のステッピング モーターの位置ステップと絞り開口面積の対応関係は、レンズ メーカーによって提供されます。 P アイリス レンズには合計 81 ステップのステッピング モーター調整があり、最大絞りはステップ 0、公称最大絞りは 1.4 です。開口数 1.4 は等価ゲイン 512 に対応するため、ステップ 0 での等価ゲインは 512 です。他の開口領域に対応する等価ゲインは、ここではステップ 3 を例として次のように計算されます。ステップ 3 の開口領域は 195.869 で、対応する等価ゲイン = 512\* (195.869/201.062) = 499 (四捨五入) となります。同様に、他のステッピング モーターの位置に対応する等価ゲイン値もこれから計算できます。表 1-1 からわかるように、ステッピング モーターの位置が閉端に近い場合、対応する開口面積は非常に小さく、最大開口面積との差は数千倍になる可能性があり、対応する等価ゲイン値の誤差は大きくなります。そのため、誤差による露光振動を引き起こさないように、開口の閉端に近いステッピング モーターの位置は使用しないことをお勧めします。テーブル内の各ステッピング モーター位置に対応する等価ゲインは、ステッピング モーターの位置 (つまり、step0、step1...) に従って増加します。 stepN) が StepTable に入力されます。

<!-- Source EN PDF p.108; unit 1181 -->

DC-iris の OpenPwmDuty 値と ClosePwmDuty 値を測定する必要があり、DC-iris レンズに関連しています。一部のレンズでは、PWM デューティ サイクルが OpenPwmDuty よりも大きい場合、絞りは開放動作を実行します。 PWM デューティ サイクルが OpenPwmDuty より小さい場合、絞りは閉じた動作を実行します。 PWM デューティ サイクルが ClosePwmDuty 以上、OpenPwmDuty 以下の場合、絞りは現在の位置で安定し、この間隔の値が HoldValue になります。さらに、いくつかのレンズでは、絞りスイッチのしきい値のみが存在します。つまり、PWM デューティ サイクルがこのしきい値よりも大きい場合、絞りは開いた動作を実行します。 PWM デューティ サイクルがこのしきい値より小さい場合、絞りはオフ動作を実行します。 PWM デューティ サイクルがこのしきい値と等しい場合、絞りは現在の位置 (HoldValue) で安定します。この場合、ClosePwmDuty = OpenPwmDuty = HoldValue にすることができます。

<!-- Source EN PDF p.108; unit 1182 -->

絞りのマニュアル モード パラメータ設定は、露出のマニュアル モードと一致します。手動アイリス機能を使用する必要がある場合は、AecOpType を手動モードに設定し、AecManualCtrl モジュールの ManualIrisEn パラメータを有効にします。 IrisType が P-iris の場合、PirisGainValue のみが有効です。 IrisType が P-iris の場合、DCIrisValue のみが有効です。

<!-- Source EN PDF p.109; unit 1183 -->

表 4-1 P-iris ステッピングモーターの位置と絞り 絞りと等価ゲインの対応表

<!-- Source EN PDF p.110; unit 1184 -->

| 手順 | 開き区域(mm2) | 等価利得 | 手順 | 開き区域(mm2) | 等価利得 |
|---|---|---|---|---|---|
| 0 | 201.062 | 512 | 41 | 56.653 | 144 |
| 1 | 200.759 | 511 | 42 | 53.438 | 136 |
| 2 | 198.583 | 506 | 43 | 50.282 | 128 |
| 3 | 195.869 | 499 | 44 | 47.188 | 120 |
| 4 | 192.879 | 491 | 45 | 44.159 | 112 |
| 5 | 189.677 | 483 | 46 | 41.197 | 105 |
| 6 | 186.293 | 474 | 47 | 38.307 | 98 |
| 7 | 182.744 | 465 | 48 | 35.49 | 90 |
| 8 | 179.035 | 456 | 49 | 32.751 | 83 |
| 9 | 175.271 | 446 | 50 | 30.093 | 77 |
| 10 | 171.484 | 437 | 51 | 27.519 | 70 |
| 11 | 167.681 | 427 | 52 | 25.034 | 64 |
| 12 | 163.865 | 417 | 53 | 22.642 | 58 |
| 13 | 160.036 | 408 | 54 | 20.347 | 52 |
| 14 | 156.198 | 398 | 55 | 18.154 | 46 |
| 15 | 152.351 | 388 | 56 | 16.068 | 41 |
| 16 | 148.499 | 378 | 57 | 14.096 | 36 |
| 17 | 144.642 | 368 | 58 | 12.245 | 31 |
| 18 | 140.783 | 359 | 59 | 10.522 | 27 |
| 19 | 136.925 | 349 | 60 | 8.935 | 23 |
| 20 | 133.069 | 339 | 61 | 7.484 | 19 |
| 21 | 129.217 | 329 | 62 | 6.169 | 16 |
| 22 | 125.371 | 319 | 63 | 4.987 | 13 |
| 23 | 121.535 | 309 | 64 | 3.936 | 10 |
| 24 | 117.709 | 300 | 65 | 3.014 | 8 |
| 25 | 113.897 | 290 | 66 | 2.22 | 6 |
| 26 | 110.1 | 280 | 67 | 1.55 | 4 |
| 27 | 106.321 | 271 | 68 | 1.003 | 3 |
| 28 | 102.562 | 261 | 69 | 0.577 | 1 |

<!-- Source EN PDF p.111; unit 1185 -->

| 手順 | 開き区域(mm2) | 等価利得 | 手順 | 開き区域(mm2) | 等価利得 |
|---|---|---|---|---|---|
| 29 | 98.826 | 252 | 70 | 0.268 | 1 |
| 30 | 95.115 | 242 | 71 | 0.075 | 0 |
| 31 | 91.431 | 233 | 72 | 閉じる | 0 |
| 32 | 87.777 | 224 | 73 | 閉じる | 0 |
| 33 | 84.156 | 214 | 74 | 閉じる | 0 |
| 34 | 80.569 | 205 | 75 | 閉じる | 0 |
| 35 | 77.02 | 196 | 76 | 閉じる | 0 |
| 36 | 73.51 | 187 | 77 | 閉じる | 0 |
| 37 | 70.043 | 178 | 78 | 閉じる | 0 |
| 38 | 66.621 | 170 | 79 | 閉じる | 0 |
| 39 | 63.247 | 161 | 80 | 閉じる | 0 |
| 40 | 59.923 | 153 |  |  |  |

<!-- Source EN PDF p.111; unit 1186 -->

#### 6.7.7  Uapi_ExpWin_t {#677--uapi_expwin_t}

<!-- Source EN PDF p.111; unit 1187 -->

【説明】 AE統計ウィンドウのプロパティパラメータを定義します。

<!-- Source EN PDF p.111; unit 1188 -->

【定義】

<!-- Source EN PDF p.111; unit 1189 -->

```text
 typedef struct window {
     uint16_t h_offs;
     uint16_t v_offs;
     uint16_t h_size;
     uint16_t v_size;
 } window_t;
 typedef struct Uapi_ExpWin_s {
   rk_aiq_uapi_sync_t            sync;
   window                        Params;
 } Uapi_ExpWin_t;
```

<!-- Source EN PDF p.111; unit 1190 -->

【メンバー】

<!-- Source EN PDF p.112; unit 1191 -->

| メンバー名 | 説明 |
|---|---|
| h_offs | 座標の起源に相対するウィンドウの左上隅の水平オフセット値、座標の起源はセンサーの感光領域の左上隅を参照します |
| v_offs | 座標の起源に相対的なウィンドウの上部の左角の縦のオフセット値、座標の起源はセンサーの敏感な区域の左上隅を参照します |
| h_size | 窓の水平寸法 |
| v_size | 窓の縦寸法 |

<!-- Source EN PDF p.112; unit 1192 -->

#### 6.7.8  Uapi_ExpQueryInfo_t {#678--uapi_expqueryinfo_t}

<!-- Source EN PDF p.112; unit 1193 -->

【説明】 AE露出パラメータのクエリを定義します。

<!-- Source EN PDF p.112; unit 1194 -->

【定義】

<!-- Source EN PDF p.112; unit 1195 -->

```text
 typedef struct Uapi_ExpQueryInfo_s {
     bool              IsConverged;
     bool              IsExpMax;
     float             LumaDeviation;
     float             HdrLumaDeviation[3];
     float             MeanLuma;
     float             HdrMeanLuma[3];
     float             GlobalEnvLux;
     float             BlockEnvLux[ISP2_RAWAE_WINNUM_MAX];
     RKAiqAecExpInfo_t CurExpInfo;
     unsigned short    Piris;
     float             LinePeriodsPerField;
     float             PixelPeriodsPerLine;
     float             PixelClockFreqMHZ;
 } Uapi_ExpQueryInfo_t;
```

<!-- Source EN PDF p.112; unit 1196 -->

【メンバー】

<!-- Source EN PDF p.113; unit 1197 -->

| メンバー名 | 説明 |
|---|---|
| 収束しています | 自動露出が収束するかどうか |
| IsExpMax | ISP エクスポージャーが最大かどうか |
| レンダーデヴィエーション | リニアモードでは、AECのターゲット値と画像の実際の明るさの違いは、正の値が、実際の明るさがターゲットの明るさよりも大きいことを示しています。負の値は、実際の明るさがターゲットの明るさよりも少ないことを示します。そして0の値は、ターゲット値の実際の明るさがターゲット値の許容範囲内にあることを示しています |
| HdrLumaDeviation(ハドル) | HDRモードでは、各フレームのターゲット明るさと各フレームの実際の明るさの違いが正当で、実際の明るさは目標明るさよりも大きいことを示す、負の値が実際の明るさがターゲット明るさよりも少ないことを示します。0 の値は、実際の明るさがターゲット値の許容範囲内にあることを示しています。 2フレームモードでは、それぞれショートフレームとロングフレームで0～1のみ有効で、3フレームモードでは、それぞれショートフレーム、中型フレーム、ロングフレームの有効となります。 |
| ミーンルマ | リニア モードでは、現在の画像の平均輝度 |
| ヒドルメアンルマ | HDRモードでは、各フレームの現在のフレームの平均明るさ。 2フレームモードでは、配列の0と1のみが有効で、それぞれショートフレームとロングフレームをそれぞれ示し、3フレームモードでは、配列のすべてのメンバーが有効で、それぞれショート、中、およびロングフレームを表しています。 |
| カリキュラム | センサーの露出時間およびセンサーの露出の利益の価値を含む現在の露出変数。 露出モードによると、それは2つの露光パラメータに分けられます:LinearExpとHdrExp[3]。 |
| ピリス | 絞り |
| フィールドごとの行期間 | センサーVTS |
| ラインあたりのピクセル期間 | センサーHTS |
| ピクセルクロック周波数MHZ | センサーのピクセルクロック周波数 (メガヘルツ単位) |

<!-- Source EN PDF p.114; unit 1198 -->

### 6.8 よくある問題箇所とデバッグ方法 {#68---common-problem-location-and-debug-method}

<!-- Source EN PDF p.114; unit 1199 -->

画面の明るさのちらつき、オーバーシュート、明るさが期待を満たさないなどの問題が発生した場合は、問題のシーンの AE LOG を取得して分析することをお勧めします。これにより、問題を迅速に特定し、作業効率を向上させることができます。

<!-- Source EN PDF p.114; unit 1200 -->

#### 6.8.1 露出統計同期テスト機能 {#681--exposure-statistics-synchronous-test-function}

<!-- Source EN PDF p.114; unit 1201 -->

ISP モジュールをキャリブレーションする前に、ドライバまたはチューニングの担当者は、デバッグIQ XML で SensorInfo パラメータに記入する必要があります。このモジュールには、誤った設定などの露出パラメータの設定が露出エラー、フリクリング、その他の現象を引き起こす可能性があります。Sensinfo パラメーターを設定した後、自己テスト用の SyncTest 機能を有効にすることをお勧めします。説明を意味する SensorInfo パラメータは、Rockchip_Tuning_Guide_ISP30 を参照します。

<!-- Source EN PDF p.114; unit 1202 -->

SyncTest 機能は、N グループの異なる露出値を周期的に設定することで、センサーの露出時間と露出ゲイン、DCG 切り替えの有効フレーム数が正しいかどうかをテストすることができます。また、露出の直線性をテストすることにより、レジスタ値の変換式と露出時間と露出ゲインの関連パラメータが正しいかどうかを確認することもできます。

<!-- Source EN PDF p.114; unit 1203 -->

SyncTest 関数のパラメーターは次のように説明されます。

<!-- Source EN PDF p.114; unit 1204 -->

【説明】

<!-- Source EN PDF p.114; unit 1205 -->

露出と統計の同期テスト機能は、一定間隔のフレーム数に応じて異なる露出値の N グループの周期的な設定をサポートしており、露出コンポーネントの実効フレーム数 (露出時間、露出ゲイン) とセンサーの露出パラメータ設定が正しいかどうかをデバッグおよび検証するために使用されます。

<!-- Source EN PDF p.114; unit 1206 -->

【メンバー】

<!-- Source EN PDF p.114; unit 1207 -->

| メンバー名 | 説明 |
|---|---|
| 有効にする | 暴露と統計の同時テストが可能 |
| インターバルフレーム | 露出切り替え間のフレーム数 |
| AlterExp | 露出切り替えパラメータ |

<!-- Source EN PDF p.114; unit 1208 -->

AlterExp

<!-- Source EN PDF p.114; unit 1209 -->

さまざまなモードに応じて、LinearAE と HdrAE の 2 つのパラメータ セットに分割されます。

<!-- Source EN PDF p.115; unit 1210 -->

| メンバー名 | 説明 |
|---|---|
| 時間値 | 露光時間の値 |
| ゲインバリュー | 露出ゲイン値 |
| IspDgainValue | ISPデジタルゲイン値 |
| Dcgモード | DCGモード値 |
| PIrisGainValue | Pアイリス相当ゲイン |

<!-- Source EN PDF p.115; unit 1211 -->

パラメータが正しく設定されている場合、LOG には次の例が使用されます (LOG 内のキー情報のみがインターセプトされます)。赤枠は露出の切り替え位置を示しており、目に見える明るさは変化しておらず露出値と一致しており、遅れや進みの直線性はなく、この時点で基本的にはsensorinfoパラメータが正しく設定されていると判断できます。

<!-- Source EN PDF p.115; unit 1212 -->

![オリジナル技術図 — PDF p.115](/docs/rockchip-isp30-development/assets/en-p115-X1039.webp)

<!-- Source EN PDF p.115; unit 1213 -->

#### 6.8.2 露出が変わるとちらつきが発生する {#682--flickering-occurs-when-exposure-changes}

<!-- Source EN PDF p.115; unit 1214 -->

露出が変化したときにちらつきが発生する理由はいくつかあります。

<!-- Source EN PDF p.115; unit 1215 -->

(1) CISExpUpdate モジュールのゲインおよび時間有効瞬間のフレーム番号が間違っています。一般的なログの例は次のとおりです (フレームごとの主要なログ行のみがインターセプトされます)。

<!-- Source EN PDF p.115; unit 1216 -->

![オリジナル技術図 — PDF p.115](/docs/rockchip-isp30-development/assets/en-p115-X1040.webp)

<!-- Source EN PDF p.115; unit 1217 -->

赤枠には明るさの誤差位置が示されており、露出が増減するにつれて、対応する明るさが露出変化の傾向と逆になっていることがわかります。観察すると、露光時間と露光ゲインの両方を変更した後の 2 フレーム目で、輝度の急激な変化が発生していることがわかります。明るさの変化傾向は露光時間の傾向と一致しているため、ゲインと時間の有効フレーム数が間違っており、露光時間と露光ゲインの変更が同時に反映されず、明るさと露出が不一致になっていると判断できます。この問題は、ゲインのフレーム数と時間を変更することで解決できます。上記の問題は、AE の syncTest を使用して再現できます。

<!-- Source EN PDF p.116; unit 1218 -->

機能、2 セットの露出 (異なる露出ゲインと露出時間) を設定し、それらを前後に切り替えて、それが再現されているかどうかを LOG で確認できるかどうかを確認します。

<!-- Source EN PDF p.116; unit 1219 -->

(2) 運転ミスによる明るさの前後の振動が収束せず、ハイライトシーンでよく発生します。一般的なLOGの例は次のとおりです(各フレームの重要なLOGラインのみをインターセプトします)

<!-- Source EN PDF p.116; unit 1220 -->

![オリジナル技術図 — PDF p.116](/docs/rockchip-isp30-development/assets/en-p116-X1044.webp)

<!-- Source EN PDF p.116; unit 1221 -->

図に示すように、露出が59msと44msの間を行ったり来たりしていることが観察でき、それに対応する59msと44msの輝度平均を見ると、両者の輝度の比と露出の比に大きなギャップがあり、直線性に問題があることがわかります。最初のステップでは、センサーの駆動検出が必要です。ここで、露出レジスタ値が出力され、レジスタ値がログ内の露出と一致しているかどうかが確認されます。上記の問題は、AE の syncTest 機能を使用して再現できます。複数の露出セット (問題のセットを含む) を設定し、それらを前後に切り替えて、LOG 内の露出の各フレームに対応する明るさの変化が線形であるかどうかを確認します。

<!-- Source EN PDF p.116; unit 1222 -->

![オリジナル技術図 — PDF p.116](/docs/rockchip-isp30-development/assets/en-p116-X1045.webp)

<!-- Source EN PDF p.116; unit 1223 -->

(3) AE の後続モジュールによって引き起こされるちらつき。一般的な LOG の例は次のとおりです (各フレームの主要な LOG ラインのみをインターセプトします)。

<!-- Source EN PDF p.116; unit 1224 -->

![オリジナル技術図 — PDF p.116](/docs/rockchip-isp30-development/assets/en-p116-X1046.webp)

<!-- Source EN PDF p.117; unit 1225 -->

LOG から、左側の SMeanLuma と MMeanLuma の低下中に、TmoMeanluma モジュールの出力の明るさが変化していることがわかります。これが起こると、TMO モジュールをデバッグする必要があります。

<!-- Source EN PDF p.118; unit 1226 -->

## 7. . ツイート {#7---awb}

<!-- Source EN PDF p.118; unit 1227 -->

### 7.1 概要 {#71---overview}

<!-- Source EN PDF p.118; unit 1228 -->

AWBモジュールの機能は、撮影機器のカラーチャンネルのゲインを変更することで、色温度環境によって引き起こされる色の偏差と撮影機器の固有のカラーチャンネルゲインの偏差を均一に補償し、取得された画像がオブジェクトの真の色を正確に反映できるようにすることです。

<!-- Source EN PDF p.118; unit 1229 -->

### 7.2 重要な概念 {#72---important-concepts}

<!-- Source EN PDF p.118; unit 1230 -->

色温度: 色温度は絶対黒いボディによって定義され、光源の放射が正確に可視区域の絶対黒い体の放射と同じであるとき、黒いボディの温度は光源の色温度と呼ばれます。

<!-- Source EN PDF p.118; unit 1231 -->

ホワイトバランス: 色温度が異なる光源の下では、センサーの白の反応は青みがかったり、赤みがかったりします。ホワイト バランス アルゴリズムは、3 つのカラー チャネル R、G、B の強度を調整して、白をリアルに見せます。

<!-- Source EN PDF p.118; unit 1232 -->

### 7.3 機能の説明 {#73---description-of-the-feature}

<!-- Source EN PDF p.118; unit 1233 -->

AWB モジュールは、WB 情報統計と AWB ポリシー制御アルゴリズムの 2 つの部分で構成されます。

<!-- Source EN PDF p.118; unit 1234 -->

### 7.4 機能レベルの API リファレンス {#74---feature-level-api-reference}

<!-- Source EN PDF p.118; unit 1235 -->

#### 7.4.1  rk_aiq_uapi2_setWBMode {#741--rk_aiq_uapi2_setwbmode}

<!-- Source EN PDF p.118; unit 1236 -->

【説明】 ホワイトバランスの動作モードを設定します。

<!-- Source EN PDF p.118; unit 1237 -->

【文法】

<!-- Source EN PDF p.118; unit 1238 -->

```text
 XCamReturn rk_aiq_uapi2_setWBMode(const rk_aiq_sys_ctx_t* ctx, opMode_t mode);
```

<!-- Source EN PDF p.118; unit 1239 -->

【パラメータ】

<!-- Source EN PDF p.118; unit 1240 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| モード | ホワイトバランス動作モード | 入力 |

<!-- Source EN PDF p.118; unit 1241 -->

【戻り値】

<!-- Source EN PDF p.119; unit 1242 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.119; unit 1243 -->

【注意事項】

<!-- Source EN PDF p.119; unit 1244 -->

手動モードに設定すると、現在の手動ホワイトバランスのゲイン値が制御されます。特定のゲイン値を設定しながら手動でモードを切り替える必要がある場合は、rk_aiq_uapi2_setMWBGainインターフェイスを使用できます。

<!-- Source EN PDF p.119; unit 1245 -->

【要件】

<!-- Source EN PDF p.119; unit 1246 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.119; unit 1247 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.119; unit 1248 -->

【例】

<!-- Source EN PDF p.119; unit 1249 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.119; unit 1250 -->

#### 7.4.2  rk_aiq_uapi2_getWBMode {#742--rk_aiq_uapi2_getwbmode}

<!-- Source EN PDF p.119; unit 1251 -->

【説明】 ホワイトバランスの動作モードを取得します。

<!-- Source EN PDF p.119; unit 1252 -->

【文法】

<!-- Source EN PDF p.119; unit 1253 -->

```text
 XCamReturn rk_aiq_uapi2_getWBMode(const rk_aiq_sys_ctx_t* ctx, opMode_t *mode);
```

<!-- Source EN PDF p.119; unit 1254 -->

【パラメータ】

<!-- Source EN PDF p.119; unit 1255 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| モード | ホワイトバランス動作モード | 出力 |

<!-- Source EN PDF p.119; unit 1256 -->

【戻り値】

<!-- Source EN PDF p.119; unit 1257 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.119; unit 1258 -->

【要件】

<!-- Source EN PDF p.119; unit 1259 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.119; unit 1260 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.119; unit 1261 -->

【例】

<!-- Source EN PDF p.119; unit 1262 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.120; unit 1263 -->

#### 7.4.3  rk_aiq_uapi2_lockAWB {#743--rk_aiq_uapi2_lockawb}

<!-- Source EN PDF p.120; unit 1264 -->

【説明】 現在のホワイトバランスパラメータをロックします。

<!-- Source EN PDF p.120; unit 1265 -->

【文法】

<!-- Source EN PDF p.120; unit 1266 -->

```text
 XCamReturn rk_aiq_uapi2_lockAWB(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.120; unit 1267 -->

【パラメータ】

<!-- Source EN PDF p.120; unit 1268 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.120; unit 1269 -->

【戻り値】

<!-- Source EN PDF p.120; unit 1270 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.120; unit 1271 -->

【要件】

<!-- Source EN PDF p.120; unit 1272 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.120; unit 1273 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.120; unit 1274 -->

【例】

<!-- Source EN PDF p.120; unit 1275 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.120; unit 1276 -->

#### 7.4.4  rk_aiq_uapi2_unlockAWB {#744--rk_aiq_uapi2_unlockawb}

<!-- Source EN PDF p.120; unit 1277 -->

【説明】 ロックされているホワイトバランスパラメータを解除します。

<!-- Source EN PDF p.120; unit 1278 -->

【文法】

<!-- Source EN PDF p.120; unit 1279 -->

```text
 XCamReturn rk_aiq_uapi2_unlockAWB(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.120; unit 1280 -->

【パラメータ】

<!-- Source EN PDF p.120; unit 1281 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.120; unit 1282 -->

【戻り値】

<!-- Source EN PDF p.121; unit 1283 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.121; unit 1284 -->

【要件】

<!-- Source EN PDF p.121; unit 1285 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.121; unit 1286 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.121; unit 1287 -->

【例】

<!-- Source EN PDF p.121; unit 1288 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.121; unit 1289 -->

#### 7.4.5  rk_aiq_uapi2_setMWBScene {#745--rk_aiq_uapi2_setmwbscene}

<!-- Source EN PDF p.121; unit 1290 -->

【説明】 ホワイトバランスシーンを設定します。

<!-- Source EN PDF p.121; unit 1291 -->

【文法】

<!-- Source EN PDF p.121; unit 1292 -->

```text
 XCamReturn rk_aiq_uapi2_setMWBScene(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_wb_scene_t scene);
```

<!-- Source EN PDF p.121; unit 1293 -->

【パラメータ】

<!-- Source EN PDF p.121; unit 1294 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| シーン | ホワイトバランスシーン | 入力 |

<!-- Source EN PDF p.121; unit 1295 -->

【戻り値】

<!-- Source EN PDF p.121; unit 1296 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.121; unit 1297 -->

【要件】

<!-- Source EN PDF p.121; unit 1298 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.121; unit 1299 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.121; unit 1300 -->

【例】

<!-- Source EN PDF p.121; unit 1301 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.122; unit 1302 -->

#### 7.4.6  rk_aiq_uapi2_getMWBScene {#746--rk_aiq_uapi2_getmwbscene}

<!-- Source EN PDF p.122; unit 1303 -->

【説明】 ホワイトバランスシーンを取得します。

<!-- Source EN PDF p.122; unit 1304 -->

【文法】

<!-- Source EN PDF p.122; unit 1305 -->

```text
 XCamReturn rk_aiq_uapi2_getMWBScene(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_wb_scene_t *scene);
```

<!-- Source EN PDF p.122; unit 1306 -->

【パラメータ】

<!-- Source EN PDF p.122; unit 1307 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| シーン | ホワイトバランスシーン | 出力 |

<!-- Source EN PDF p.122; unit 1308 -->

【戻り値】

<!-- Source EN PDF p.122; unit 1309 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.122; unit 1310 -->

【要件】

<!-- Source EN PDF p.122; unit 1311 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.122; unit 1312 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.122; unit 1313 -->

【例】

<!-- Source EN PDF p.122; unit 1314 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.122; unit 1315 -->

#### 7.4.7  rk_aiq_uapi2_setMWBGain {#747--rk_aiq_uapi2_setmwbgain}

<!-- Source EN PDF p.122; unit 1316 -->

【説明】 マニュアルホワイトバランスゲイン係数を設定します。

<!-- Source EN PDF p.122; unit 1317 -->

【文法】

<!-- Source EN PDF p.122; unit 1318 -->

```text
 XCamReturn rk_aiq_uapi2_setMWBGain(const rk_aiq_sys_ctx_t* ctx, rk_aiq_wb_gain_t
 *gain);
```

<!-- Source EN PDF p.122; unit 1319 -->

【パラメータ】

<!-- Source EN PDF p.122; unit 1320 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| ゲイン | ホワイトバランスゲイン係数 | 入力 |

<!-- Source EN PDF p.123; unit 1321 -->

【戻り値】

<!-- Source EN PDF p.123; unit 1322 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.123; unit 1323 -->

【要件】

<!-- Source EN PDF p.123; unit 1324 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.123; unit 1325 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.123; unit 1326 -->

【例】

<!-- Source EN PDF p.123; unit 1327 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.123; unit 1328 -->

#### 7.4.8  rk_aiq_uapi2_getWBGain {#748--rk_aiq_uapi2_getwbgain}

<!-- Source EN PDF p.123; unit 1329 -->

【説明】 ホワイトバランスゲイン係数を取得します。この機能はマニュアルとオートの両方のホワイトバランスに使用されます。

<!-- Source EN PDF p.123; unit 1330 -->

【文法】

<!-- Source EN PDF p.123; unit 1331 -->

```text
 XCamReturn rk_aiq_uapi2_getWBGain(const rk_aiq_sys_ctx_t* ctx, rk_aiq_wb_gain_t
 *gain);
```

<!-- Source EN PDF p.123; unit 1332 -->

【パラメータ】

<!-- Source EN PDF p.123; unit 1333 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| ゲイン | ホワイトバランスゲイン係数 | 出力 |

<!-- Source EN PDF p.123; unit 1334 -->

【戻り値】

<!-- Source EN PDF p.123; unit 1335 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.123; unit 1336 -->

【要件】

<!-- Source EN PDF p.123; unit 1337 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.123; unit 1338 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.123; unit 1339 -->

【例】

<!-- Source EN PDF p.123; unit 1340 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.124; unit 1341 -->

#### 7.4.9  rk_aiq_uapi2_setMWBCT {#749--rk_aiq_uapi2_setmwbct}

<!-- Source EN PDF p.124; unit 1342 -->

【説明】 マニュアルホワイトバランスの色温度パラメータを設定します。

<!-- Source EN PDF p.124; unit 1343 -->

【文法】

<!-- Source EN PDF p.124; unit 1344 -->

```text
 XCamReturn rk_aiq_uapi2_setMWBCT(const rk_aiq_sys_ctx_t* ctx, unsigned int ct);
```

<!-- Source EN PDF p.124; unit 1345 -->

【パラメータ】

<!-- Source EN PDF p.124; unit 1346 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| ct | ホワイトバランス色温度パラメータ | 入力 |

<!-- Source EN PDF p.124; unit 1347 -->

【戻り値】

<!-- Source EN PDF p.124; unit 1348 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.124; unit 1349 -->

【要件】

<!-- Source EN PDF p.124; unit 1350 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.124; unit 1351 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.124; unit 1352 -->

【例】

<!-- Source EN PDF p.124; unit 1353 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.124; unit 1354 -->

#### 7.4.10  rk_aiq_uapi2_getWBCT {#7410--rk_aiq_uapi2_getwbct}

<!-- Source EN PDF p.124; unit 1355 -->

【説明】白色バランスカラー温度を付与します。 この関数は、自動的に手動で使用されます

<!-- Source EN PDF p.124; unit 1356 -->

【文法】

<!-- Source EN PDF p.124; unit 1357 -->

```text
 XCamReturn rk_aiq_uapi2_getWBCT(const rk_aiq_sys_ctx_t* ctx, unsigned int *ct);
```

<!-- Source EN PDF p.124; unit 1358 -->

【パラメータ】

<!-- Source EN PDF p.124; unit 1359 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| ct | ホワイトバランス色温度 | 出力 |

<!-- Source EN PDF p.124; unit 1360 -->

【戻り値】

<!-- Source EN PDF p.125; unit 1361 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.125; unit 1362 -->

【要件】

<!-- Source EN PDF p.125; unit 1363 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.125; unit 1364 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.125; unit 1365 -->

【例】

<!-- Source EN PDF p.125; unit 1366 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.125; unit 1367 -->

#### 7.4.11  rk_aiq_uapi2_setAwbGainOffsetAttrib {#7411--rk_aiq_uapi2_setawbgainoffsetattrib}

<!-- Source EN PDF p.125; unit 1368 -->

【説明】 オートホワイトバランスゲインのオフセットを設定します。

<!-- Source EN PDF p.125; unit 1369 -->

【文法】

<!-- Source EN PDF p.125; unit 1370 -->

```text
 XCamReturn rk_aiq_uapi2_setAwbGainOffsetAttrib(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_uapiV2_wb_awb_wbGainOffset_t attr);
```

<!-- Source EN PDF p.125; unit 1371 -->

【パラメータ】

<!-- Source EN PDF p.125; unit 1372 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | wbgain オフセットパラメータ | 入力 |

<!-- Source EN PDF p.125; unit 1373 -->

【戻り値】

<!-- Source EN PDF p.125; unit 1374 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.125; unit 1375 -->

【要件】

<!-- Source EN PDF p.125; unit 1376 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.125; unit 1377 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.125; unit 1378 -->

【例】

<!-- Source EN PDF p.125; unit 1379 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.126; unit 1380 -->

#### 7.4.12  rk_aiq_uapi2_getAwbGainOffsetAttrib {#7412--rk_aiq_uapi2_getawbgainoffsetattrib}

<!-- Source EN PDF p.126; unit 1381 -->

【説明】 オートホワイトバランスゲインのオフセットを取得します

<!-- Source EN PDF p.126; unit 1382 -->

【文法】

<!-- Source EN PDF p.126; unit 1383 -->

```text
 XCamReturn rk_aiq_uapi2_getAwbGainOffsetAttrib(const rk_aiq_sys_ctx_t* ctx,
 CalibDbV2_Awb_gain_offset_cfg_t *attr);
```

<!-- Source EN PDF p.126; unit 1384 -->

【パラメータ】

<!-- Source EN PDF p.126; unit 1385 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | wbgain オフセットパラメータ | 出力 |

<!-- Source EN PDF p.126; unit 1386 -->

【戻り値】

<!-- Source EN PDF p.126; unit 1387 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.126; unit 1388 -->

【要件】

<!-- Source EN PDF p.126; unit 1389 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.126; unit 1390 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.126; unit 1391 -->

【例】

<!-- Source EN PDF p.126; unit 1392 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.126; unit 1393 -->

#### 7.4.13  rk_aiq_uapi2_setAwbGainAdjustAttrib {#7413--rk_aiq_uapi2_setawbgainadjustattrib}

<!-- Source EN PDF p.126; unit 1394 -->

【説明】 オートホワイトバランスモードにおける階調調整パラメータを設定します。

<!-- Source EN PDF p.126; unit 1395 -->

【文法】

<!-- Source EN PDF p.126; unit 1396 -->

```text
 XCamReturn rk_aiq_uapi2_setAwbGainAdjustAttrib(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_uapiV2_wb_awb_wbGainAdjust_t attr);
```

<!-- Source EN PDF p.126; unit 1397 -->

【パラメータ】

<!-- Source EN PDF p.126; unit 1398 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ホワイトバランス階調調整パラメータ | 入力 |

<!-- Source EN PDF p.127; unit 1399 -->

【戻り値】

<!-- Source EN PDF p.127; unit 1400 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.127; unit 1401 -->

【要件】

<!-- Source EN PDF p.127; unit 1402 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.127; unit 1403 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.127; unit 1404 -->

【例】

<!-- Source EN PDF p.127; unit 1405 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.127; unit 1406 -->

#### 7.4.14  rk_aiq_uapi2_getAwbGainAdjustAttrib {#7414--rk_aiq_uapi2_getawbgainadjustattrib}

<!-- Source EN PDF p.127; unit 1407 -->

【説明】 オートホワイトバランスモードにおける階調調整パラメータを取得します。

<!-- Source EN PDF p.127; unit 1408 -->

【文法】

<!-- Source EN PDF p.127; unit 1409 -->

```text
 XCamReturn rk_aiq_uapi2_getAwbGainAdjustAttrib(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_uapiV2_wb_awb_wbGainAdjust_t *attr);
```

<!-- Source EN PDF p.127; unit 1410 -->

【パラメータ】

<!-- Source EN PDF p.127; unit 1411 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ホワイトバランス階調調整パラメータ | 出力 |

<!-- Source EN PDF p.127; unit 1412 -->

【戻り値】

<!-- Source EN PDF p.127; unit 1413 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.127; unit 1414 -->

【要件】

<!-- Source EN PDF p.127; unit 1415 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.127; unit 1416 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.127; unit 1417 -->

【例】

<!-- Source EN PDF p.127; unit 1418 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.128; unit 1419 -->

#### 7.4.15  rk_aiq_uapi2_setAwbV30AllAttrib {#7415--rk_aiq_uapi2_setawbv30allattrib}

<!-- Source EN PDF p.128; unit 1420 -->

【説明】 ホワイトバランス API がサポートするすべてのパラメータを設定します。

<!-- Source EN PDF p.128; unit 1421 -->

【文法】

<!-- Source EN PDF p.128; unit 1422 -->

```text
 XCamReturn rk_aiq_uapi2_setAwbV30AllAttrib(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_uapiV2_wbV30_attrib_t attr);
```

<!-- Source EN PDF p.128; unit 1423 -->

【パラメータ】

<!-- Source EN PDF p.128; unit 1424 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ホワイト バランス API でサポートされているすべてのパラメーター。 | 入力 |

<!-- Source EN PDF p.128; unit 1425 -->

【戻り値】

<!-- Source EN PDF p.128; unit 1426 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功する |
| 非0 | 失敗しました。詳細については、エラー コード表を参照してください |

<!-- Source EN PDF p.128; unit 1427 -->

【要望】

<!-- Source EN PDF p.128; unit 1428 -->

ヘッダファイル:rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.128; unit 1429 -->

ライブラリファイル:librkaiq.so

<!-- Source EN PDF p.128; unit 1430 -->

【例】

<!-- Source EN PDF p.128; unit 1431 -->

sample_awb_module.cpp を参照してください。

<!-- Source EN PDF p.128; unit 1432 -->

#### 7.4.16  rk_aiq_uapi2_getAwbV30AllAttrib {#7416--rk_aiq_uapi2_getawbv30allattrib}

<!-- Source EN PDF p.128; unit 1433 -->

【説明】 ホワイトバランスAPIでサポートされているパラメータを全て取得します。

<!-- Source EN PDF p.128; unit 1434 -->

【文法】

<!-- Source EN PDF p.128; unit 1435 -->

```text
 XCamReturn rk_aiq_uapi2_getAwbV30AllAttrib(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_uapiV2_wbV30_attrib_t *attr);
```

<!-- Source EN PDF p.128; unit 1436 -->

【パラメータ】

<!-- Source EN PDF p.128; unit 1437 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | wbgain オフセットパラメータ | 出力 |

<!-- Source EN PDF p.129; unit 1438 -->

【戻り値】

<!-- Source EN PDF p.129; unit 1439 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功する |
| 非0 | 失敗しました。詳細については、エラー コード表を参照してください |

<!-- Source EN PDF p.129; unit 1440 -->

【要望】

<!-- Source EN PDF p.129; unit 1441 -->

ヘッダファイル:rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.129; unit 1442 -->

ライブラリファイル:librkaiq.so

<!-- Source EN PDF p.129; unit 1443 -->

【例】

<!-- Source EN PDF p.129; unit 1444 -->

sample_awb_module.cpp を参照してください。

<!-- Source EN PDF p.129; unit 1445 -->

### 7.5 機能レベルの API データ型 {#75---functional-level-api-data-types}

<!-- Source EN PDF p.129; unit 1446 -->

#### 7.5.1  rk_aiq_wb_op_mode_t {#751--rk_aiq_wb_op_mode_t}

<!-- Source EN PDF p.129; unit 1447 -->

【説明】 ホワイトバランスの動作モードを定義します。

<!-- Source EN PDF p.129; unit 1448 -->

【定義】

<!-- Source EN PDF p.129; unit 1449 -->

```text
 typedef enum rk_aiq_wb_op_mode_s {
     RK_AIQ_WB_MODE_INVALID        = 0,
     RK_AIQ_WB_MODE_MANUAL         = 1,
     RK_AIQ_WB_MODE_AUTO           = 2,
     RK_AIQ_WB_MODE_MAX
 } rk_aiq_wb_op_mode_t;
```

<!-- Source EN PDF p.129; unit 1450 -->

【メンバー】

<!-- Source EN PDF p.129; unit 1451 -->

| メンバー名 | 説明 |
|---|---|
| RK_AIQ_WB_MODE_MANUAL | ホワイトバランスマニュアルモード |
| RK_AIQ_WB_MODE_AUTO | ホワイトバランスオートモード |

<!-- Source EN PDF p.129; unit 1452 -->

#### 7.5.2  rk_aiq_wb_mwb_mode_t {#752--rk_aiq_wb_mwb_mode_t}

<!-- Source EN PDF p.129; unit 1453 -->

【説明】 マニュアルホワイトバランスモードのタイプを定義します。

<!-- Source EN PDF p.129; unit 1454 -->

【定義】

<!-- Source EN PDF p.130; unit 1455 -->

```text
 typedef enum rk_aiq_wb_mwb_mode_e {
     RK_AIQ_MWB_MODE_INVAILD              = 0,
     RK_AIQ_MWB_MODE_CCT                  = 1,
     RK_AIQ_MWB_MODE_WBGAIN               = 2,
     RK_AIQ_MWB_MODE_SCENE                = 3,
 } rk_aiq_wb_mwb_mode_t;
```

<!-- Source EN PDF p.130; unit 1456 -->

【メンバー】

<!-- Source EN PDF p.130; unit 1457 -->

| メンバー名 | 説明 |
|---|---|
| RK_AIQ_MWB_MODE_CCT | 色温度 |
| RK_AIQ_MWB_MODE_WBGAIN | ゲイン係数 |
| RK_AIQ_MWB_MODE_SCENE | シナリオ |

<!-- Source EN PDF p.130; unit 1458 -->

#### 7.5.3  rk_aiq_wb_gain_t {#753--rk_aiq_wb_gain_t}

<!-- Source EN PDF p.130; unit 1459 -->

【説明】 ホワイトバランスゲインパラメータを定義します。

<!-- Source EN PDF p.130; unit 1460 -->

【定義】

<!-- Source EN PDF p.130; unit 1461 -->

```text
 typedef struct rk_aiq_wb_gain_s {
     float rgain;
     float grgain;
     float gbgain;
     float bgain;
 } rk_aiq_wb_gain_t;
```

<!-- Source EN PDF p.130; unit 1462 -->

【メンバー】

<!-- Source EN PDF p.130; unit 1463 -->

| メンバー名 | 説明 |
|---|---|
| 利益 | Rチャンネルゲイン |
| 得する | Gチャンネルゲイン |
| ギブゲイン | GBチャンネルゲイン |
| 得る | Bチャネルゲイン |

<!-- Source EN PDF p.130; unit 1464 -->

#### 7.5.4  rk_aiq_wb_scene_t {#754--rk_aiq_wb_scene_t}

<!-- Source EN PDF p.130; unit 1465 -->

【説明】 ホワイトバランスゲインパラメータを定義します。

<!-- Source EN PDF p.130; unit 1466 -->

【定義】

<!-- Source EN PDF p.131; unit 1467 -->

```text
 typedef enum rk_aiq_wb_scene_e {
     RK_AIQ_WBCT_INCANDESCENT = 0,
     RK_AIQ_WBCT_FLUORESCENT,
     RK_AIQ_WBCT_WARM_FLUORESCENT,
     RK_AIQ_WBCT_DAYLIGHT,
     RK_AIQ_WBCT_CLOUDY_DAYLIGHT,
     RK_AIQ_WBCT_TWILIGHT,
     RK_AIQ_WBCT_SHADE
 } rk_aiq_wb_scene_t;
```

<!-- Source EN PDF p.131; unit 1468 -->

【メンバー】

<!-- Source EN PDF p.131; unit 1469 -->

| メンバー名 | 説明 |
|---|---|
| RK_AIQ_WBCT_INCANDESCENT | 白熱灯 |
| RK_AIQ_WBCT_FLUORESCENT | 蛍光灯 |
| RK_AIQ_WBCT_WARM_FLUORESCENT | 暖かい蛍光灯 |
| RK_AIQ_WBCT_DAYLIGHT | 日光 |
| RK_AIQ_WBCT_CLOUDY_DAYLIGHT | 曇り |
| RK_AIQ_WBCT_TWILIGHT | トワイライト |
| RK_AIQ_WBCT_SHADE | シャドウ |

<!-- Source EN PDF p.131; unit 1470 -->

#### 7.5.5  rk_aiq_wb_cct_t {#755--rk_aiq_wb_cct_t}

<!-- Source EN PDF p.131; unit 1471 -->

【説明】 ホワイトバランスゲインパラメータを定義します。

<!-- Source EN PDF p.131; unit 1472 -->

【定義】

<!-- Source EN PDF p.131; unit 1473 -->

```text
 typedef struct rk_aiq_wb_cct_s {
     float CCT;
     float CCRI;
 } rk_aiq_wb_cct_t;
```

<!-- Source EN PDF p.131; unit 1474 -->

【メンバー】

<!-- Source EN PDF p.131; unit 1475 -->

| メンバー名 | 説明 |
|---|---|
| CCT | 相関色温度 |
| CCRI | 相関演色評価数 |

<!-- Source EN PDF p.132; unit 1476 -->

#### 7.5.6  rk_aiq_wb_mwb_attrib_t {#756--rk_aiq_wb_mwb_attrib_t}

<!-- Source EN PDF p.132; unit 1477 -->

【説明】 マニュアルホワイトバランスのプロパティを定義します

<!-- Source EN PDF p.132; unit 1478 -->

【定義】

<!-- Source EN PDF p.132; unit 1479 -->

```text
 typedef struct rk_aiq_wb_mwb_attrib_s {
     rk_aiq_wb_mwb_mode_t mode;
     union MWBPara_u {
         rk_aiq_wb_gain_t gain;
         rk_aiq_wb_scene_t scene;
         rk_aiq_wb_cct_t cct;
     } para;
 } rk_aiq_wb_mwb_attrib_t;
```

<!-- Source EN PDF p.132; unit 1480 -->

【メンバー】

<!-- Source EN PDF p.132; unit 1481 -->

| メンバー名 | 説明 |
|---|---|
| モード | モード選択 |

<!-- Source EN PDF p.132; unit 1482 -->

#### 7.5.7  rk_aiq_uapiV2_wb_awb_wbGainOffset_t {#757--rk_aiq_uapiv2_wb_awb_wbgainoffset_t}

<!-- Source EN PDF p.132; unit 1483 -->

【説明】 オートホワイトバランスゲインオフセットを定義します。

<!-- Source EN PDF p.132; unit 1484 -->

【定義】

<!-- Source EN PDF p.132; unit 1485 -->

```text
 typedef struct rk_aiq_uapiV2_wb_awb_wbGainOffset_s{
   rk_aiq_uapi_sync_t sync;
   CalibDbV2_Awb_gain_offset_cfg_t gainOffset;
 }rk_aiq_uapiV2_wb_awb_wbGainOffset_t;
```

<!-- Source EN PDF p.132; unit 1486 -->

【メンバー】

<!-- Source EN PDF p.132; unit 1487 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 概要/ API 説明セクションの rk_aiq_uapi_sync_t 定義を参照してください。 |
| gainOffset | 参照 説明 CalibDbV2_Awb_gain_offset_cfg_t 後で |

<!-- Source EN PDF p.132; unit 1488 -->

#### 7.5.8  CalibDbV2_Awb_gain_offset_cfg_t {#758--calibdbv2_awb_gain_offset_cfg_t}

<!-- Source EN PDF p.132; unit 1489 -->

【説明】 オートホワイトバランスゲインオフセットを定義します。

<!-- Source EN PDF p.132; unit 1490 -->

【定義】

<!-- Source EN PDF p.133; unit 1491 -->

```text
 typedef struct CalibDbV2_Awb_gain_offset_cfg_s{
   bool enable;
   float offset[4];
 }CalibDbV2_Awb_gain_offset_cfg_t;
```

<!-- Source EN PDF p.133; unit 1492 -->

【メンバー】

<!-- Source EN PDF p.133; unit 1493 -->

| メンバー名 | 説明 |
|---|---|
| 有効にする | イネーブル スイッチの値は 0 または 1 で、これはイネーブルなしおよびイネーブルなしを意味します。 |
| オフセット | wbgain と offset が追加され、R GR GB B チャネルに対応するオフセット範囲は wbgain と offset の加算によって決定され、wbgain を追加した後の範囲は [0,8] (ISP21) の範囲内にある。 |

<!-- Source EN PDF p.133; unit 1494 -->

#### 7.5.9  rk_aiq_uapiV2_wb_awb_wbGainAdjust_t {#759--rk_aiq_uapiv2_wb_awb_wbgainadjust_t}

<!-- Source EN PDF p.133; unit 1495 -->

【説明】 自動ホワイトバランス色調調整パラメータを定義します

<!-- Source EN PDF p.133; unit 1496 -->

【定義】

<!-- Source EN PDF p.133; unit 1497 -->

```text
 typedef struct rk_aiq_uapiV2_wb_awb_wbGainAdjustLut_s {
   float lumaValue;
   int ct_grid_num;
   int cri_grid_num;
   float ct_in_range[2];//min,max, equal distance sapmle
   float cri_in_range[2];//min,max
   float *ct_lut_out;//size is ct_grid_num*cri_grid_num
   float *cri_lut_out;
 } rk_aiq_uapiV2_wb_awb_wbGainAdjustLut_t;
 typedef struct rk_aiq_uapiV2_wb_awb_wbGainAdjust_s {
   rk_aiq_uapi_sync_t sync;
   bool enable;
   rk_aiq_uapiV2_wb_awb_wbGainAdjustLut_t *lutAll;
   int lutAll_len;
 } rk_aiq_uapiV2_wb_awb_wbGainAdjust_t;
```

<!-- Source EN PDF p.133; unit 1498 -->

【メンバー】

<!-- Source EN PDF p.134; unit 1499 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 概要/ API 説明セクションの rk_aiq_uapi_sync_t 定義を参照してください。 |
| 有効にする | トーン調整有効の値は 0 または 1 で、無効、有効を意味します。 |
| lutAll | 別の周囲の明るさは別の出力色温度のテーブルと形成することができます |
| lutAll_len | 温度テーブルの数を指定します |
| lutAll.ct_grid_num | 色温度入力のサンプリングポイントは色温度表に限られます |
| lutAll.ct_in_range | 色温度表に入力した色温度の範囲は限られません |
| lutAll.cri_grid_num | 入力色温度表の色表示インデックスのサンプリングポイント数が制限されていません |
| lutAll.cri_in_range | 入力色温度表の色レンダリングのインデックスの範囲は制限されません |
| lutAll.ct_out | ツールインターフェース図に示すように、各ドットのct値は左から右(風邪から暖かい)まで、つまり、小さなCTから大きめまでの値範囲は0-255000です。 |
| lutAll.cri_out | ツールインターフェイス図に示すように、各点のクチは一番下から上(パープルからグリーンまで)、つまり負の数から正の数までのCRIです**値の範囲は限られていません |

<!-- Source EN PDF p.134; unit 1500 -->

詳細は、Rockchip_Color_Optimization_Guide ドキュメントの WBGain カラー調整の章を参照してください。

<!-- Source EN PDF p.134; unit 1501 -->

#### 7.5.10  rk_aiq_uapiV2_wbV30_awb_attrib_t {#7510--rk_aiq_uapiv2_wbv30_awb_attrib_t}

<!-- Source EN PDF p.134; unit 1502 -->

【説明】 オートホワイトバランスAPIパラメータを定義します。

<!-- Source EN PDF p.134; unit 1503 -->

【定義】

<!-- Source EN PDF p.134; unit 1504 -->

```text
 typedef struct rk_aiq_uapiV2_wbV30_awb_attrib_s {
     rk_aiq_uapiV2_wb_awb_wbGainAdjust_t wbGainAdjust;
     CalibDbV2_Awb_gain_offset_cfg_t wbGainOffset;
 } rk_aiq_uapiV2_wbV30_awb_attrib_t;
```

<!-- Source EN PDF p.134; unit 1505 -->

【メンバー】

<!-- Source EN PDF p.135; unit 1506 -->

| メンバー名 | 説明 |
|---|---|
| wbGainAdjust | CalibDbV2_Awb_gain_offset_cfg_t を参照して下さい |
| wbGainOffset | rk_aiq_uapiV2_wb_awb_wbGainAdjust_t を参照して下さい |
| multiWindow | rk_aiq_uapiV2_wbV32_awb_mulWindow_t を参照して下さい |

<!-- Source EN PDF p.135; unit 1507 -->

#### 7.5.11  rk_aiq_uapiV2_wbV32_attrib_t {#7511--rk_aiq_uapiv2_wbv32_attrib_t}

<!-- Source EN PDF p.135; unit 1508 -->

【説明】 ホワイトバランス API がサポートするすべてのパラメータを定義します。

<!-- Source EN PDF p.135; unit 1509 -->

【定義】

<!-- Source EN PDF p.135; unit 1510 -->

```text
 typedef struct rk_aiq_uapiV2_wbV30_attrib_s {
     rk_aiq_uapi_sync_t sync;
     bool byPass;
     rk_aiq_wb_op_mode_t mode;
     rk_aiq_wb_mwb_attrib_t stManual;
     rk_aiq_uapiV2_wbV30_awb_attrib_t stAuto;
 } rk_aiq_uapiV2_wbV30_attrib_t;
```

<!-- Source EN PDF p.135; unit 1511 -->

【メンバー】

<!-- Source EN PDF p.135; unit 1512 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | rk_aiq_uapi_sync_tの説明については、**Overview/APIの説明を参照してください。 |
| バイパス | 値 0 または 1 0 は、白バランス補正を行うための手段であり、テーブルの最後にパラメーター制御によって使用されるホワイトバランスゲインが制御され、1 は、白いバランス補正が実行されていないことを意味します |
| モード | 自動または手動の白いバランス モード制御変数のため、rk_aiq_wb_op_mode_tを参照してください |
| stManual | 手動ホワイトバランスのパラメーターについては、rk_aiq_wb_mwb_attrib_tを参照してください。 |
| stAuto | 自動ホワイトバランスのパラメーターについては、rk_aiq_uapiV2_wbV21_awb_attrib_tを参照してください。 |

<!-- Source EN PDF p.135; unit 1513 -->

### 7.6 モジュールレベルの API リファレンス {#76---module-level-api-reference}

<!-- Source EN PDF p.135; unit 1514 -->

#### 7.6.1  rk_aiq_user_api2_awbV30_SetAllAttrib {#761--rk_aiq_user_api2_awbv30_setallattrib}

<!-- Source EN PDF p.135; unit 1515 -->

【説明】 ホワイトバランス API がサポートするすべてのパラメータを設定します。

<!-- Source EN PDF p.135; unit 1516 -->

【文法】

<!-- Source EN PDF p.136; unit 1517 -->

```text
 XCamReturn
 rk_aiq_user_api2_awbV30_SetAllAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wbV30_attrib_t attr);
```

<!-- Source EN PDF p.136; unit 1518 -->

【パラメータ】

<!-- Source EN PDF p.136; unit 1519 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ホワイトバランスAPIでサポートされているすべてのパラメータ | 出力 |

<!-- Source EN PDF p.136; unit 1520 -->

【戻り値】

<!-- Source EN PDF p.136; unit 1521 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.136; unit 1522 -->

【要件】

<!-- Source EN PDF p.136; unit 1523 -->

ヘッダファイル: rk_aiq_user_api2_awb.h、rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.136; unit 1524 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.136; unit 1525 -->

【例】

<!-- Source EN PDF p.136; unit 1526 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.136; unit 1527 -->

#### 7.6.2  rk_aiq_user_api2_awbV30_GetAllAttrib {#762--rk_aiq_user_api2_awbv30_getallattrib}

<!-- Source EN PDF p.136; unit 1528 -->

【説明】 ホワイトバランスAPIでサポートされているパラメータをすべて取得します。

<!-- Source EN PDF p.136; unit 1529 -->

【文法】

<!-- Source EN PDF p.136; unit 1530 -->

```text
 XCamReturn
 rk_aiq_user_api2_awbV30_GetAllAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wbV30_attrib_t *attr);
```

<!-- Source EN PDF p.136; unit 1531 -->

【パラメータ】

<!-- Source EN PDF p.136; unit 1532 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ホワイトバランスAPIでサポートされているすべてのパラメータ | 出力 |

<!-- Source EN PDF p.136; unit 1533 -->

【戻り値】

<!-- Source EN PDF p.137; unit 1534 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.137; unit 1535 -->

【要件】

<!-- Source EN PDF p.137; unit 1536 -->

ヘッダファイル: rk_aiq_user_api2_awb.h、rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.137; unit 1537 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.137; unit 1538 -->

【例】

<!-- Source EN PDF p.137; unit 1539 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.137; unit 1540 -->

#### 7.6.3  rk_aiq_user_api2_awb_GetCCT {#763--rk_aiq_user_api2_awb_getcct}

<!-- Source EN PDF p.137; unit 1541 -->

【説明】白色バランスカラー温度を付与します。 この関数は、自動的に手動で使用されます

<!-- Source EN PDF p.137; unit 1542 -->

【文法】

<!-- Source EN PDF p.137; unit 1543 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_GetCCT(const rk_aiq_sys_ctx_t* sys_ctx, rk_aiq_wb_cct_t
 *cct);
```

<!-- Source EN PDF p.137; unit 1544 -->

【パラメータ】

<!-- Source EN PDF p.137; unit 1545 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| CCT | ホワイトバランスの色温度パラメータ | 出力 |

<!-- Source EN PDF p.137; unit 1546 -->

【戻り値】

<!-- Source EN PDF p.137; unit 1547 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.137; unit 1548 -->

【要件】

<!-- Source EN PDF p.137; unit 1549 -->

ヘッダファイル: rk_aiq_user_api2_awb.h、rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.137; unit 1550 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.137; unit 1551 -->

【例】

<!-- Source EN PDF p.137; unit 1552 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.138; unit 1553 -->

#### 7.6.4  rk_aiq_user_api2_awb_QueryWBInfo {#764--rk_aiq_user_api2_awb_querywbinfo}

<!-- Source EN PDF p.138; unit 1554 -->

【説明】 ホワイトバランスゲインファクター、色温度を取得します。

<!-- Source EN PDF p.138; unit 1555 -->

【文法】

<!-- Source EN PDF p.138; unit 1556 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_QueryWBInfo(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_wb_querry_info_t *wb_querry_info);
```

<!-- Source EN PDF p.138; unit 1557 -->

【パラメータ】

<!-- Source EN PDF p.138; unit 1558 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| wb_querry_info | 色依存のステータスパラメータ | 出力 |

<!-- Source EN PDF p.138; unit 1559 -->

【戻り値】

<!-- Source EN PDF p.138; unit 1560 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.138; unit 1561 -->

【要件】

<!-- Source EN PDF p.138; unit 1562 -->

ヘッダファイル: rk_aiq_user_api2_awb.h、rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.138; unit 1563 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.138; unit 1564 -->

【例】

<!-- Source EN PDF p.138; unit 1565 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.138; unit 1566 -->

#### 7.6.5  rk_aiq_user_api2_awb_Lock {#765--rk_aiq_user_api2_awb_lock}

<!-- Source EN PDF p.138; unit 1567 -->

【説明】 現在のホワイトバランスパラメータをロックします。

<!-- Source EN PDF p.138; unit 1568 -->

【文法】

<!-- Source EN PDF p.138; unit 1569 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_Lock(const rk_aiq_sys_ctx_t* sys_ctx);
```

<!-- Source EN PDF p.138; unit 1570 -->

【パラメータ】

<!-- Source EN PDF p.138; unit 1571 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.139; unit 1572 -->

【戻り値】

<!-- Source EN PDF p.139; unit 1573 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.139; unit 1574 -->

【要件】

<!-- Source EN PDF p.139; unit 1575 -->

ヘッダファイル: rk_aiq_user_api2_awb.h、rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.139; unit 1576 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.139; unit 1577 -->

【例】

<!-- Source EN PDF p.139; unit 1578 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.139; unit 1579 -->

#### 7.6.6  rk_aiq_user_api2_awb_Unlock {#766--rk_aiq_user_api2_awb_unlock}

<!-- Source EN PDF p.139; unit 1580 -->

【説明】 ロックされているホワイトバランスパラメータを解除します。

<!-- Source EN PDF p.139; unit 1581 -->

【文法】

<!-- Source EN PDF p.139; unit 1582 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_Lock(const rk_aiq_sys_ctx_t* sys_ctx);
```

<!-- Source EN PDF p.139; unit 1583 -->

【パラメータ】

<!-- Source EN PDF p.139; unit 1584 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.139; unit 1585 -->

【戻り値】

<!-- Source EN PDF p.139; unit 1586 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.139; unit 1587 -->

【要件】

<!-- Source EN PDF p.139; unit 1588 -->

ヘッダファイル: rk_aiq_user_api2_awb.h、rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.139; unit 1589 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.139; unit 1590 -->

【例】

<!-- Source EN PDF p.139; unit 1591 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.140; unit 1592 -->

#### 7.6.7  rk_aiq_user_api2_awb_SetWpModeAttrib {#767--rk_aiq_user_api2_awb_setwpmodeattrib}

<!-- Source EN PDF p.140; unit 1593 -->

【説明】 ホワイトバランスの動作モードを設定します。

<!-- Source EN PDF p.140; unit 1594 -->

【文法】

<!-- Source EN PDF p.140; unit 1595 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_SetWpModeAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wb_opMode_t attr);
```

<!-- Source EN PDF p.140; unit 1596 -->

【パラメータ】

<!-- Source EN PDF p.140; unit 1597 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ホワイトバランス動作モード | 出力 |

<!-- Source EN PDF p.140; unit 1598 -->

【戻り値】

<!-- Source EN PDF p.140; unit 1599 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.140; unit 1600 -->

【要件】

<!-- Source EN PDF p.140; unit 1601 -->

ヘッダファイル: rk_aiq_user_api2_awb.h、rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.140; unit 1602 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.140; unit 1603 -->

【例】

<!-- Source EN PDF p.140; unit 1604 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.140; unit 1605 -->

#### 7.6.8  rk_aiq_user_api2_awb_GetWpModeAttrib {#768--rk_aiq_user_api2_awb_getwpmodeattrib}

<!-- Source EN PDF p.140; unit 1606 -->

【説明】 ホワイトバランスの動作モードを取得します。

<!-- Source EN PDF p.140; unit 1607 -->

【文法】

<!-- Source EN PDF p.140; unit 1608 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_GetWpModeAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wb_opMode_t *attr);
```

<!-- Source EN PDF p.140; unit 1609 -->

【パラメータ】

<!-- Source EN PDF p.141; unit 1610 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ホワイトバランス動作モード | 出力 |

<!-- Source EN PDF p.141; unit 1611 -->

【戻り値】

<!-- Source EN PDF p.141; unit 1612 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.141; unit 1613 -->

【要件】

<!-- Source EN PDF p.141; unit 1614 -->

ヘッダファイル: rk_aiq_user_api2_awb.h、rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.141; unit 1615 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.141; unit 1616 -->

【例】

<!-- Source EN PDF p.141; unit 1617 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.141; unit 1618 -->

#### 7.6.9  rk_aiq_user_api2_awb_SetMwbAttrib {#769--rk_aiq_user_api2_awb_setmwbattrib}

<!-- Source EN PDF p.141; unit 1619 -->

【説明】 マニュアルホワイトバランスパラメータを設定します。

<!-- Source EN PDF p.141; unit 1620 -->

【文法】

<!-- Source EN PDF p.141; unit 1621 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_SetMwbAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_wb_mwb_attrib_t attr);
```

<!-- Source EN PDF p.141; unit 1622 -->

【パラメータ】

<!-- Source EN PDF p.141; unit 1623 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | マニュアルホワイトバランスパラメータ | 入力 |

<!-- Source EN PDF p.141; unit 1624 -->

【戻り値】

<!-- Source EN PDF p.141; unit 1625 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.141; unit 1626 -->

【要件】

<!-- Source EN PDF p.141; unit 1627 -->

ヘッダファイル: rk_aiq_user_api2_awb.h、rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.142; unit 1628 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.142; unit 1629 -->

【例】

<!-- Source EN PDF p.142; unit 1630 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.142; unit 1631 -->

#### 7.6.10  rk_aiq_user_api2_awb_GetMwbAttrib {#7610--rk_aiq_user_api2_awb_getmwbattrib}

<!-- Source EN PDF p.142; unit 1632 -->

【説明】 マニュアルホワイトバランスパラメータを設定します。

<!-- Source EN PDF p.142; unit 1633 -->

【文法】

<!-- Source EN PDF p.142; unit 1634 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_SetMwbAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_wb_mwb_attrib_t attr);
```

<!-- Source EN PDF p.142; unit 1635 -->

【パラメータ】

<!-- Source EN PDF p.142; unit 1636 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | マニュアルホワイトバランスパラメータ | 入力 |

<!-- Source EN PDF p.142; unit 1637 -->

【戻り値】

<!-- Source EN PDF p.142; unit 1638 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.142; unit 1639 -->

【要件】

<!-- Source EN PDF p.142; unit 1640 -->

ヘッダファイル: rk_aiq_user_api2_awb.h、rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.142; unit 1641 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.142; unit 1642 -->

【例】

<!-- Source EN PDF p.142; unit 1643 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.142; unit 1644 -->

#### 7.6.11  rk_aiq_user_api2_awb_SetWbGainAdjustAttrib {#7611--rk_aiq_user_api2_awb_setwbgainadjustattrib}

<!-- Source EN PDF p.142; unit 1645 -->

【説明】 オートホワイトバランスモードにおける階調調整パラメータを設定します。

<!-- Source EN PDF p.142; unit 1646 -->

【文法】

<!-- Source EN PDF p.142; unit 1647 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_SetWbGainAdjustAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wb_awb_wbGainAdjust_t attr);
```

<!-- Source EN PDF p.143; unit 1648 -->

【パラメータ】

<!-- Source EN PDF p.143; unit 1649 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | 音質調整パラメータ | 入力 |

<!-- Source EN PDF p.143; unit 1650 -->

【戻り値】

<!-- Source EN PDF p.143; unit 1651 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.143; unit 1652 -->

【要件】

<!-- Source EN PDF p.143; unit 1653 -->

ヘッダファイル: rk_aiq_user_api2_awb.h、rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.143; unit 1654 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.143; unit 1655 -->

【例】

<!-- Source EN PDF p.143; unit 1656 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.143; unit 1657 -->

#### 7.6.12  rk_aiq_user_api2_awb_GetWbGainAdjustAttrib {#7612--rk_aiq_user_api2_awb_getwbgainadjustattrib}

<!-- Source EN PDF p.143; unit 1658 -->

【説明】 オートホワイトバランスモードにおける階調調整パラメータを取得します。

<!-- Source EN PDF p.143; unit 1659 -->

【文法】

<!-- Source EN PDF p.143; unit 1660 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_GetWbGainAdjustAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wb_awb_wbGainAdjust_t *attr);
```

<!-- Source EN PDF p.143; unit 1661 -->

【パラメータ】

<!-- Source EN PDF p.143; unit 1662 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | 音質調整パラメータ | 入力 |

<!-- Source EN PDF p.143; unit 1663 -->

【戻り値】

<!-- Source EN PDF p.143; unit 1664 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.143; unit 1665 -->

【要件】

<!-- Source EN PDF p.144; unit 1666 -->

ヘッダファイル: rk_aiq_user_api2_awb.h、rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.144; unit 1667 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.144; unit 1668 -->

【例】

<!-- Source EN PDF p.144; unit 1669 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.144; unit 1670 -->

#### 7.6.13  rk_aiq_user_api2_awb_SetWbGainOffsetAttrib {#7613--rk_aiq_user_api2_awb_setwbgainoffsetattrib}

<!-- Source EN PDF p.144; unit 1671 -->

【説明】 オートホワイトバランスゲインのオフセットを設定します。

<!-- Source EN PDF p.144; unit 1672 -->

【文法】

<!-- Source EN PDF p.144; unit 1673 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_SetWbGainOffsetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wb_awb_wbGainOffset_t attr);
```

<!-- Source EN PDF p.144; unit 1674 -->

【パラメータ】

<!-- Source EN PDF p.144; unit 1675 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | 音質調整パラメータ | 入力 |

<!-- Source EN PDF p.144; unit 1676 -->

【戻り値】

<!-- Source EN PDF p.144; unit 1677 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.144; unit 1678 -->

【要件】

<!-- Source EN PDF p.144; unit 1679 -->

ヘッダファイル: rk_aiq_user_api2_awb.h、rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.144; unit 1680 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.144; unit 1681 -->

【例】

<!-- Source EN PDF p.144; unit 1682 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.144; unit 1683 -->

#### 7.6.14  rk_aiq_user_api2_awb_GetWbGainOffsetAttrib {#7614--rk_aiq_user_api2_awb_getwbgainoffsetattrib}

<!-- Source EN PDF p.144; unit 1684 -->

【説明】 オートホワイトバランスゲインのオフセットを取得します

<!-- Source EN PDF p.144; unit 1685 -->

【文法】

<!-- Source EN PDF p.145; unit 1686 -->

```text
 XCamReturn
 rk_aiq_user_api2_awb_GetWbGainOffsetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapiV2_wb_awb_wbGainOffset_t *attr);
```

<!-- Source EN PDF p.145; unit 1687 -->

【パラメータ】

<!-- Source EN PDF p.145; unit 1688 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | 音質調整パラメータ | 入力 |

<!-- Source EN PDF p.145; unit 1689 -->

【戻り値】

<!-- Source EN PDF p.145; unit 1690 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.145; unit 1691 -->

【要件】

<!-- Source EN PDF p.145; unit 1692 -->

ヘッダファイル: rk_aiq_user_api2_awb.h、rk_aiq_uapi2_awb_int.h

<!-- Source EN PDF p.145; unit 1693 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.145; unit 1694 -->

【例】

<!-- Source EN PDF p.145; unit 1695 -->

参照sample_awb_module.cpp

<!-- Source EN PDF p.145; unit 1696 -->

### 7.7 モジュールレベルの API データ型 {#77---module-level-api-data-types}

<!-- Source EN PDF p.145; unit 1697 -->

#### 7.7.1  rk_aiq_wb_querry_info_t {#771--rk_aiq_wb_querry_info_t}

<!-- Source EN PDF p.145; unit 1698 -->

【説明】 ホワイトバランスクエリ情報の定義

<!-- Source EN PDF p.145; unit 1699 -->

【定義】

<!-- Source EN PDF p.145; unit 1700 -->

```text
 typedef struct rk_aiq_wb_querry_info_s {
     rk_aiq_wb_gain_t gain;
     rk_aiq_wb_cct_t cctGloabl;
     bool awbConverged;
     uint32_t LVValue;
 } rk_aiq_wb_querry_info_t;
```

<!-- Source EN PDF p.145; unit 1701 -->

【メンバー】

<!-- Source EN PDF p.146; unit 1702 -->

| メンバー名 | 説明 |
|---|---|
| ゲイン | ゲイン |
| cctGloabl | グローバル色温度パラメータ |
| LV値 | 関連する周囲の明るさ |

<!-- Source EN PDF p.146; unit 1703 -->

#### 7.7.2  rk_aiq_wb_op_mode_t {#772--rk_aiq_wb_op_mode_t}

<!-- Source EN PDF p.146; unit 1704 -->

【説明】 ホワイトバランスの動作モードを定義します。

<!-- Source EN PDF p.146; unit 1705 -->

【定義】

<!-- Source EN PDF p.146; unit 1706 -->

```text
 typedef struct rk_aiq_uapiV2_wb_opMode_s {
   rk_aiq_uapi_sync_t sync;
   rk_aiq_wb_op_mode_t mode;
 } rk_aiq_uapiV2_wb_opMode_t;
```

<!-- Source EN PDF p.146; unit 1707 -->

【メンバー】

<!-- Source EN PDF p.146; unit 1708 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | rk_aiq_uapi_sync_tの説明については、**Overview/APIの説明を参照してください。 |
| モード | rk_aiq_wb_op_mode_t の記述を参照して下さい |

<!-- Source EN PDF p.146; unit 1709 -->

#### 7.7.3  rk_aiq_wb_mwb_attrib_t {#773--rk_aiq_wb_mwb_attrib_t}

<!-- Source EN PDF p.146; unit 1710 -->

【説明】 マニュアルホワイトバランスのプロパティを定義します

<!-- Source EN PDF p.146; unit 1711 -->

【定義】

<!-- Source EN PDF p.146; unit 1712 -->

```text
 typedef struct rk_aiq_wb_mwb_attrib_s {
      rk_aiq_uapi_sync_t sync;
     rk_aiq_wb_mwb_mode_t mode;
     union MWBPara_u {
         rk_aiq_wb_gain_t gain;
         rk_aiq_wb_scene_t scene;
         rk_aiq_wb_cct_t cct;
     } para;
 } rk_aiq_wb_mwb_attrib_t;
```

<!-- Source EN PDF p.146; unit 1713 -->

【メンバー】

<!-- Source EN PDF p.147; unit 1714 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | rk_aiq_uapi_sync_tの定義については、概要/APIの説明セクションを参照してください。 |
| モード | モード選択 |
| パラ | モードのパラメータ設定 |

<!-- Source EN PDF p.147; unit 1715 -->

## 8. . インフォメーション {#8---af}

<!-- Source EN PDF p.147; unit 1716 -->

### 8.1 概要 {#81---overview}

<!-- Source EN PDF p.147; unit 1717 -->

AF モジュールの機能は、被写体の画像が鮮明になるようにカメラのレンズを調整するプロセスを指します。

<!-- Source EN PDF p.147; unit 1718 -->

### 8.2 機能の説明 {#82---description-of-the-feature}

<!-- Source EN PDF p.147; unit 1719 -->

AF モジュールは、AF 情報統計と AF 制御アルゴリズムの 2 つの部分で構成されます。以下の図は、AF 情報統計モジュールのブロック図を示しています。

<!-- Source EN PDF p.147; unit 1720 -->

![オリジナル技術図 - PDF p.147](/docs/rockchip-isp30-development/assets/en-p147-X1161.webp)

<!-- Source EN PDF p.147; unit 1721 -->

このうち、ch0/ch1/ch2はHDRモードのS/M/Lフレームに相当し、ディベイヤーはHDRモードのコンポジットフレームに相当します。

<!-- Source EN PDF p.147; unit 1722 -->

windowAの出力は15\*15 V1/V2/H1/H2 FV情報、明るさ情報およびハイライトの計算を主に含んでいます。

<!-- Source EN PDF p.147; unit 1723 -->

windowBの出力は主にFV情報、明るさ情報およびハイライトの計算を含んでいます。

<!-- Source EN PDF p.148; unit 1724 -->

### 8.3 userAFアルゴリズムの開発 {#83---development-of-useraf-algorithms}

<!-- Source EN PDF p.148; unit 1725 -->

![オリジナル技術図 — PDF p.148](/docs/rockchip-isp30-development/assets/en-p148-X1167.webp)

<!-- Source EN PDF p.148; unit 1726 -->

参照コードの場所: sdk: 外的な/camera_engine_rkaiq/rkisp_demo/demo/af_algo_demo

<!-- Source EN PDF p.148; unit 1727 -->

### 8.4 機能レベルの API リファレンス {#84---feature-level-api-reference}

<!-- Source EN PDF p.148; unit 1728 -->

#### 8.4.1  rk_aiq_uapi2_setFocusMode {#841--rk_aiq_uapi2_setfocusmode}

<!-- Source EN PDF p.148; unit 1729 -->

【説明】 ：フォーカスモードを設定します。

<!-- Source EN PDF p.148; unit 1730 -->

【文法】

<!-- Source EN PDF p.148; unit 1731 -->

```text
 XCamReturn rk_aiq_uapi2_setFocusMode(const rk_aiq_sys_ctx_t* ctx, opMode_t mode);
```

<!-- Source EN PDF p.148; unit 1732 -->

【パラメータ】

<!-- Source EN PDF p.148; unit 1733 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| モード | フォーカスモード | 入力 |

<!-- Source EN PDF p.148; unit 1734 -->

【戻り値】

<!-- Source EN PDF p.148; unit 1735 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.148; unit 1736 -->

【要件】

<!-- Source EN PDF p.148; unit 1737 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.148; unit 1738 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.149; unit 1739 -->

#### 8.4.2  rk_aiq_uapi2_getFocusMode {#842--rk_aiq_uapi2_getfocusmode}

<!-- Source EN PDF p.149; unit 1740 -->

【説明】: 現在のフォーカスモードを取得します。

<!-- Source EN PDF p.149; unit 1741 -->

【文法】

<!-- Source EN PDF p.149; unit 1742 -->

```text
 XCamReturn rk_aiq_uapi2_getFocusMode(const rk_aiq_sys_ctx_t* ctx, opMode_t
 *mode);
```

<!-- Source EN PDF p.149; unit 1743 -->

【パラメータ】

<!-- Source EN PDF p.149; unit 1744 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| モード | フォーカスモード | 出力 |

<!-- Source EN PDF p.149; unit 1745 -->

【戻り値】

<!-- Source EN PDF p.149; unit 1746 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.149; unit 1747 -->

【要件】

<!-- Source EN PDF p.149; unit 1748 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.149; unit 1749 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.149; unit 1750 -->

#### 8.4.3  rk_aiq_uapi2_setFocusWin {#843--rk_aiq_uapi2_setfocuswin}

<!-- Source EN PDF p.149; unit 1751 -->

【説明】 オートフォーカスウィンドウを設定します。

<!-- Source EN PDF p.149; unit 1752 -->

【文法】

<!-- Source EN PDF p.149; unit 1753 -->

```text
 XCamReturn rk_aiq_uapi2_setFocusWin(const rk_aiq_sys_ctx_t* ctx, paRect_t *rect);
```

<!-- Source EN PDF p.149; unit 1754 -->

【パラメータ】

<!-- Source EN PDF p.149; unit 1755 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 長方形 | フォーカスウィンドウ、値範囲はセンサー入力サイズで決定されます | 入力 |

<!-- Source EN PDF p.149; unit 1756 -->

【戻り値】

<!-- Source EN PDF p.150; unit 1757 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.150; unit 1758 -->

【要件】

<!-- Source EN PDF p.150; unit 1759 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.150; unit 1760 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.150; unit 1761 -->

#### 8.4.4  rk_aiq_uapi2_getFocusWin {#844--rk_aiq_uapi2_getfocuswin}

<!-- Source EN PDF p.150; unit 1762 -->

【説明】 オートフォーカスウィンドウを設定します。

<!-- Source EN PDF p.150; unit 1763 -->

【文法】

<!-- Source EN PDF p.150; unit 1764 -->

```text
 XCamReturn rk_aiq_uapi2_getFocusWin(const rk_aiq_sys_ctx_t* ctx, paRect_t *rect);
```

<!-- Source EN PDF p.150; unit 1765 -->

【パラメータ】

<!-- Source EN PDF p.150; unit 1766 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 長方形 | フォーカスウィンドウ | 出力 |

<!-- Source EN PDF p.150; unit 1767 -->

【戻り値】

<!-- Source EN PDF p.150; unit 1768 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.150; unit 1769 -->

【要件】

<!-- Source EN PDF p.150; unit 1770 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.150; unit 1771 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.150; unit 1772 -->

#### 8.4.5  rk_aiq_uapi2_lockFocus {#845--rk_aiq_uapi2_lockfocus}

<!-- Source EN PDF p.150; unit 1773 -->

【説明】 ：オートフォーカスのロック、フォーカス一時停止動作。

<!-- Source EN PDF p.150; unit 1774 -->

【文法】

<!-- Source EN PDF p.150; unit 1775 -->

```text
 XCamReturn rk_aiq_uapi2_lockFocus(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.150; unit 1776 -->

【パラメータ】

<!-- Source EN PDF p.151; unit 1777 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.151; unit 1778 -->

【戻り値】

<!-- Source EN PDF p.151; unit 1779 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.151; unit 1780 -->

【要件】

<!-- Source EN PDF p.151; unit 1781 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.151; unit 1782 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.151; unit 1783 -->

#### 8.4.6  rk_aiq_uapi2_unlockFocus {#846--rk_aiq_uapi2_unlockfocus}

<!-- Source EN PDF p.151; unit 1784 -->

【説明】 オートフォーカスのロックを解除すると、フォーカスが動作し続けます。

<!-- Source EN PDF p.151; unit 1785 -->

【文法】

<!-- Source EN PDF p.151; unit 1786 -->

```text
 XCamReturn rk_aiq_uapi2_unlockFocus(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.151; unit 1787 -->

【パラメータ】

<!-- Source EN PDF p.151; unit 1788 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.151; unit 1789 -->

【戻り値】

<!-- Source EN PDF p.151; unit 1790 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.151; unit 1791 -->

【要件】

<!-- Source EN PDF p.151; unit 1792 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.151; unit 1793 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.151; unit 1794 -->

#### 8.4.7  rk_aiq_uapi2_oneshotFocus {#847--rk_aiq_uapi2_oneshotfocus}

<!-- Source EN PDF p.151; unit 1795 -->

【説明】 単一のフォーカスをトリガーします。フォーカスが完了すると、フォーカスは継続されません。

<!-- Source EN PDF p.151; unit 1796 -->

【文法】

<!-- Source EN PDF p.152; unit 1797 -->

```text
 XCamReturn rk_aiq_uapi2_oneshotFocus(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.152; unit 1798 -->

【パラメータ】

<!-- Source EN PDF p.152; unit 1799 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.152; unit 1800 -->

【戻り値】

<!-- Source EN PDF p.152; unit 1801 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.152; unit 1802 -->

【要件】

<!-- Source EN PDF p.152; unit 1803 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.152; unit 1804 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.152; unit 1805 -->

#### 8.4.8  rk_aiq_uapi2_manualTrigerFocus {#848--rk_aiq_uapi2_manualtrigerfocus}

<!-- Source EN PDF p.152; unit 1806 -->

【説明】 手動でフォーカスをトリガーし、フォーカスが完了した後、画像がぼやけているかどうかを監視し続け、画像がぼやけている場合は、再度フォーカスを実行します。

<!-- Source EN PDF p.152; unit 1807 -->

【文法】

<!-- Source EN PDF p.152; unit 1808 -->

```text
 XCamReturn rk_aiq_uapi2_manualTrigerFocus(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.152; unit 1809 -->

【パラメータ】

<!-- Source EN PDF p.152; unit 1810 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.152; unit 1811 -->

【戻り値】

<!-- Source EN PDF p.152; unit 1812 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.152; unit 1813 -->

【要件】

<!-- Source EN PDF p.152; unit 1814 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.152; unit 1815 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.153; unit 1816 -->

#### 8.4.9  rk_aiq_uapi2_trackingFocus {#849--rk_aiq_uapi2_trackingfocus}

<!-- Source EN PDF p.153; unit 1817 -->

【説明】 絵がぼやけているかどうかを監視し続け、写真がぼかしければ、フォーカスを再び実行し、一般的にrk_aiq_uapi2_oneshotFocusの後に使用してください。

<!-- Source EN PDF p.153; unit 1818 -->

【文法】

<!-- Source EN PDF p.153; unit 1819 -->

```text
 XCamReturn rk_aiq_uapi2_trackingFocus(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.153; unit 1820 -->

【パラメータ】

<!-- Source EN PDF p.153; unit 1821 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.153; unit 1822 -->

【戻り値】

<!-- Source EN PDF p.153; unit 1823 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.153; unit 1824 -->

【要件】

<!-- Source EN PDF p.153; unit 1825 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.153; unit 1826 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.153; unit 1827 -->

#### 8.4.10  rk_aiq_uapi2_getSearchResult {#8410--rk_aiq_uapi2_getsearchresult}

<!-- Source EN PDF p.153; unit 1828 -->

【説明】 フォーカス結果を取得します。

<!-- Source EN PDF p.153; unit 1829 -->

【文法】

<!-- Source EN PDF p.153; unit 1830 -->

```text
 XCamReturn rk_aiq_uapi2_getSearchResult(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_af_result_t* result);
```

<!-- Source EN PDF p.153; unit 1831 -->

【パラメータ】

<!-- Source EN PDF p.153; unit 1832 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 結果発表 | 焦点の結果については、構造のrk_aiq_af_result_tの説明を参照してください | 出力 |

<!-- Source EN PDF p.153; unit 1833 -->

【戻り値】

<!-- Source EN PDF p.154; unit 1834 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.154; unit 1835 -->

【要件】

<!-- Source EN PDF p.154; unit 1836 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.154; unit 1837 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.154; unit 1838 -->

#### 8.4.11  rk_aiq_uapi2_getZoomRange {#8411--rk_aiq_uapi2_getzoomrange}

<!-- Source EN PDF p.154; unit 1839 -->

【説明】ズームコードパラメーターrk_aiq_uapi_setOpZoomPosition入力を制限するために使用されるズーム範囲値を取得します。

<!-- Source EN PDF p.154; unit 1840 -->

【文法】

<!-- Source EN PDF p.154; unit 1841 -->

```text
 XCamReturn rk_aiq_uapi2_getZoomRange(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_af_zoomrange* range);
```

<!-- Source EN PDF p.154; unit 1842 -->

【パラメータ】

<!-- Source EN PDF p.154; unit 1843 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 範囲 | ズーム可能な範囲は、構造rk_aiq_af_zoomrangeを参照します | 出力 |

<!-- Source EN PDF p.154; unit 1844 -->

【戻り値】

<!-- Source EN PDF p.154; unit 1845 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.154; unit 1846 -->

【要件】

<!-- Source EN PDF p.154; unit 1847 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.154; unit 1848 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.154; unit 1849 -->

#### 8.4.12  rk_aiq_uapi2_setOpZoomPosition {#8412--rk_aiq_uapi2_setopzoomposition}

<!-- Source EN PDF p.154; unit 1850 -->

【説明】 ズーム位置の設定、ズーム位置の変更を行います。

<!-- Source EN PDF p.154; unit 1851 -->

【文法】

<!-- Source EN PDF p.154; unit 1852 -->

```text
 XCamReturn rk_aiq_uapi2_setOpZoomPosition(const rk_aiq_sys_ctx_t* ctx, int pos);
```

<!-- Source EN PDF p.154; unit 1853 -->

【パラメータ】

<!-- Source EN PDF p.155; unit 1854 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 位置 | ズーム位置は、値範囲はrk_aiq_uapi2_getZoomRangeによって決定されます | 入力 |

<!-- Source EN PDF p.155; unit 1855 -->

【戻り値】

<!-- Source EN PDF p.155; unit 1856 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.155; unit 1857 -->

【要件】

<!-- Source EN PDF p.155; unit 1858 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.155; unit 1859 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.155; unit 1860 -->

#### 8.4.13  rk_aiq_uapi2_getOpZoomPosition {#8413--rk_aiq_uapi2_getopzoomposition}

<!-- Source EN PDF p.155; unit 1861 -->

【説明】 ズーム位置を取得します。

<!-- Source EN PDF p.155; unit 1862 -->

【文法】

<!-- Source EN PDF p.155; unit 1863 -->

```text
 XCamReturn rk_aiq_uapi2_getOpZoomPosition(const rk_aiq_sys_ctx_t* ctx, int *pos);
```

<!-- Source EN PDF p.155; unit 1864 -->

【パラメータ】

<!-- Source EN PDF p.155; unit 1865 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 位置 | ズーム位置 | 出力 |

<!-- Source EN PDF p.155; unit 1866 -->

【戻り値】

<!-- Source EN PDF p.155; unit 1867 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.155; unit 1868 -->

【要件】

<!-- Source EN PDF p.155; unit 1869 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.155; unit 1870 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.156; unit 1871 -->

#### 8.4.14  rk_aiq_uapi2_endOpZoomChange {#8414--rk_aiq_uapi2_endopzoomchange}

<!-- Source EN PDF p.156; unit 1872 -->

【説明】ズームデバイス位置の設定を終了し、rk_aiq_uapi_setOpZoomPositionの後に呼び出して、呼び出された後にフォーカスアクションを実行します。

<!-- Source EN PDF p.156; unit 1873 -->

【文法】

<!-- Source EN PDF p.156; unit 1874 -->

```text
 XCamReturn rk_aiq_uapi2_endOpZoomChange(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.156; unit 1875 -->

【パラメータ】

<!-- Source EN PDF p.156; unit 1876 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.156; unit 1877 -->

【戻り値】

<!-- Source EN PDF p.156; unit 1878 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.156; unit 1879 -->

【要件】

<!-- Source EN PDF p.156; unit 1880 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.156; unit 1881 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.156; unit 1882 -->

#### 8.4.15  rk_aiq_uapi2_getFocusRange {#8415--rk_aiq_uapi2_getfocusrange}

<!-- Source EN PDF p.156; unit 1883 -->

【記述】 焦点コード変数 rk_aiq_uapi_setFocusPosition の入力を制限するのに使用される焦点の範囲の価値を得ます。

<!-- Source EN PDF p.156; unit 1884 -->

【文法】

<!-- Source EN PDF p.156; unit 1885 -->

```text
 XCamReturn rk_aiq_uapi2_getFocusRange(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_af_focusrange* range);
```

<!-- Source EN PDF p.156; unit 1886 -->

【パラメータ】

<!-- Source EN PDF p.156; unit 1887 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 範囲 | 焦点の移動可能な範囲は、構造rk_aiq_af_focusrangeを参照します | 出力 |

<!-- Source EN PDF p.156; unit 1888 -->

【戻り値】

<!-- Source EN PDF p.157; unit 1889 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.157; unit 1890 -->

【要件】

<!-- Source EN PDF p.157; unit 1891 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.157; unit 1892 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.157; unit 1893 -->

#### 8.4.16  rk_aiq_uapi2_setFocusPosition {#8416--rk_aiq_uapi2_setfocusposition}

<!-- Source EN PDF p.157; unit 1894 -->

【説明】 マニュアルフォーカスモードでのフォーカス位置を設定します。

<!-- Source EN PDF p.157; unit 1895 -->

【文法】

<!-- Source EN PDF p.157; unit 1896 -->

```text
 XCamReturn rk_aiq_uapi2_setFocusPosition(const rk_aiq_sys_ctx_t* ctx, unsigned
 short code);
```

<!-- Source EN PDF p.157; unit 1897 -->

【パラメータ】

<!-- Source EN PDF p.157; unit 1898 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| コード | 焦点コード値、値範囲はrk_aiq_uapi2_getFocusRangeによって決定されます | 入力 |

<!-- Source EN PDF p.157; unit 1899 -->

【戻り値】

<!-- Source EN PDF p.157; unit 1900 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.157; unit 1901 -->

【要件】

<!-- Source EN PDF p.157; unit 1902 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.157; unit 1903 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.157; unit 1904 -->

#### 8.4.17  rk_aiq_uapi2_getFocusPosition {#8417--rk_aiq_uapi2_getfocusposition}

<!-- Source EN PDF p.157; unit 1905 -->

【説明】 現在のフォーカス位置を取得します。

<!-- Source EN PDF p.157; unit 1906 -->

【文法】

<!-- Source EN PDF p.157; unit 1907 -->

```text
 XCamReturn rk_aiq_uapi2_getFocusPosition(const rk_aiq_sys_ctx_t* ctx, unsigned
 short *code);
```

<!-- Source EN PDF p.158; unit 1908 -->

【パラメータ】

<!-- Source EN PDF p.158; unit 1909 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| コード | フォーカスコード値 | 出力 |

<!-- Source EN PDF p.158; unit 1910 -->

【戻り値】

<!-- Source EN PDF p.158; unit 1911 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.158; unit 1912 -->

【要件】

<!-- Source EN PDF p.158; unit 1913 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.158; unit 1914 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.158; unit 1915 -->

#### 8.4.18  rk_aiq_uapi2_startZoomCalib {#8418--rk_aiq_uapi2_startzoomcalib}

<!-- Source EN PDF p.158; unit 1916 -->

【説明】 電動機モジュールの補正を行います。

<!-- Source EN PDF p.158; unit 1917 -->

【文法】

<!-- Source EN PDF p.158; unit 1918 -->

```text
 XCamReturn rk_aiq_uapi2_startZoomCalib(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.158; unit 1919 -->

【パラメータ】

<!-- Source EN PDF p.158; unit 1920 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.158; unit 1921 -->

【戻り値】

<!-- Source EN PDF p.158; unit 1922 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.158; unit 1923 -->

【要件】

<!-- Source EN PDF p.158; unit 1924 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.158; unit 1925 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.159; unit 1926 -->

#### 8.4.19  rk_aiq_uapi2_resetZoom {#8419--rk_aiq_uapi2_resetzoom}

<!-- Source EN PDF p.159; unit 1927 -->

【説明】 電動機モジュールのリセットを行います。

<!-- Source EN PDF p.159; unit 1928 -->

【文法】

<!-- Source EN PDF p.159; unit 1929 -->

```text
 XCamReturn rk_aiq_uapi2_resetZoom(const rk_aiq_sys_ctx_t* ctx);
```

<!-- Source EN PDF p.159; unit 1930 -->

【パラメータ】

<!-- Source EN PDF p.159; unit 1931 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |

<!-- Source EN PDF p.159; unit 1932 -->

【戻り値】

<!-- Source EN PDF p.159; unit 1933 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.159; unit 1934 -->

【要件】

<!-- Source EN PDF p.159; unit 1935 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.159; unit 1936 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.159; unit 1937 -->

### 8.5 機能レベルの API データ型 {#85---functional-level-api-data-types}

<!-- Source EN PDF p.159; unit 1938 -->

#### 8.5.1  opMode_t {#851--opmode_t}

<!-- Source EN PDF p.159; unit 1939 -->

【説明】 AF情報統計動作モードを定義します。

<!-- Source EN PDF p.159; unit 1940 -->

【定義】

<!-- Source EN PDF p.159; unit 1941 -->

```text
 typedef enum opMode_e {
     OP_AUTO   = 0,
     OP_MANUAL = 1,
     OP_SEMI_AUTO = 2,
     OP_INVAL
 } opMode_t;
```

<!-- Source EN PDF p.159; unit 1942 -->

【メンバー】

<!-- Source EN PDF p.160; unit 1943 -->

| メンバー名 | 説明 |
|---|---|
| OP_AUTO | オートフォーカス モード、内蔵 AF アルゴリズムを実行 |
| OP_MANUAL | マニュアルフォーカスモード、内蔵AFアルゴリズムを停止 |
| OP_SEMI_AUTO | セミオートフォーカス モード、ズーム位置を設定してオートフォーカスを実行する API 呼び出し |

<!-- Source EN PDF p.160; unit 1944 -->

#### 8.5.2  rk_aiq_af_zoomrange {#852--rk_aiq_af_zoomrange}

<!-- Source EN PDF p.160; unit 1945 -->

【説明】 ズーム値の範囲を定義します。

<!-- Source EN PDF p.160; unit 1946 -->

【定義】

<!-- Source EN PDF p.160; unit 1947 -->

```text
 typedef struct {
     int min_pos;
     int max_pos;
     float min_fl;
     float max_fl;
 } rk_aiq_af_zoomrange;
```

<!-- Source EN PDF p.160; unit 1948 -->

【メンバー】

<!-- Source EN PDF p.160; unit 1949 -->

| メンバー名 | 説明 |
|---|---|
| min_pos | 最小ズーム |
| max_pos | ズームマックス |
| min_fl | 最小焦点距離 |
| max_fl | 最大焦点距離 |

<!-- Source EN PDF p.160; unit 1950 -->

#### 8.5.3  rk_aiq_af_focusrange {#853--rk_aiq_af_focusrange}

<!-- Source EN PDF p.160; unit 1951 -->

【説明】 フォーカス値の範囲を定義します。

<!-- Source EN PDF p.160; unit 1952 -->

【定義】

<!-- Source EN PDF p.160; unit 1953 -->

```text
 typedef struct {
     int min_pos;
     int max_pos;
 } rk_aiq_af_focusrange;
```

<!-- Source EN PDF p.160; unit 1954 -->

【メンバー】

<!-- Source EN PDF p.160; unit 1955 -->

| メンバー名 | 説明 |
|---|---|
| min_pos | フォーカス最小値 |
| max_pos | フォーカスマックス |

<!-- Source EN PDF p.161; unit 1956 -->

#### 8.5.4  rk_aiq_af_result_t {#854--rk_aiq_af_result_t}

<!-- Source EN PDF p.161; unit 1957 -->

【説明】 AF検索結果の定義

<!-- Source EN PDF p.161; unit 1958 -->

【定義】

<!-- Source EN PDF p.161; unit 1959 -->

```text
 typedef enum rk_aiq_af_sec_stat_e
 {
     RK_AIQ_AF_SEARCH_INVAL   = 0,
     RK_AIQ_AF_SEARCH_RUNNING = 1,
     RK_AIQ_AF_SEARCH_END     = 2
 } rk_aiq_af_sec_stat_t;
 typedef struct {
     rk_aiq_af_sec_stat_t stat;
     int32_t final_pos;
 } rk_aiq_af_result_t;
```

<!-- Source EN PDF p.161; unit 1960 -->

【メンバー】

<!-- Source EN PDF p.161; unit 1961 -->

| メンバー名 | 説明 |
|---|---|
| ステータス | フォーカスステータス |
| final_pos | 最終的なフォーカス位置 |

<!-- Source EN PDF p.161; unit 1962 -->

### 8.6 モジュールレベルの API リファレンス {#86---module-level-api-reference}

<!-- Source EN PDF p.161; unit 1963 -->

#### 8.6.1  rk_aiq_user_api2_af_SetAttrib {#861--rk_aiq_user_api2_af_setattrib}

<!-- Source EN PDF p.161; unit 1964 -->

【説明】 フォーカスのプロパティを設定します。

<!-- Source EN PDF p.161; unit 1965 -->

【文法】

<!-- Source EN PDF p.161; unit 1966 -->

```text
 XCamReturn
 rk_aiq_user_api2_af_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx, rk_aiq_af_attrib_t
 attr);
```

<!-- Source EN PDF p.161; unit 1967 -->

【パラメータ】

<!-- Source EN PDF p.161; unit 1968 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | フォーカスのパラメータプロパティ | 入力 |

<!-- Source EN PDF p.161; unit 1969 -->

【戻り値】

<!-- Source EN PDF p.162; unit 1970 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.162; unit 1971 -->

【要件】

<!-- Source EN PDF p.162; unit 1972 -->

ヘッダファイル: rk_aiq_user_api2_af.h

<!-- Source EN PDF p.162; unit 1973 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.162; unit 1974 -->

#### 8.6.2  rk_aiq_user_api2_af_GetAttrib {#862--rk_aiq_user_api2_af_getattrib}

<!-- Source EN PDF p.162; unit 1975 -->

【説明】 フォーカスのプロパティを取得します。

<!-- Source EN PDF p.162; unit 1976 -->

【文法】

<!-- Source EN PDF p.162; unit 1977 -->

```text
 XCamReturn
 rk_aiq_user_api2_af_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx, rk_aiq_af_attrib_t
 *attr);
```

<!-- Source EN PDF p.162; unit 1978 -->

【パラメータ】

<!-- Source EN PDF p.162; unit 1979 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | フォーカスのパラメータプロパティ | 出力 |

<!-- Source EN PDF p.162; unit 1980 -->

【戻り値】

<!-- Source EN PDF p.162; unit 1981 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.162; unit 1982 -->

【要件】

<!-- Source EN PDF p.162; unit 1983 -->

ヘッダファイル: rk_aiq_user_api2_af.h

<!-- Source EN PDF p.162; unit 1984 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.163; unit 1985 -->

### 8.7 モジュールレベルの API データ型 {#87---module-level-api-data-types}

<!-- Source EN PDF p.163; unit 1986 -->

#### 8.7.1  RKAIQ_AF_MODE {#871--rkaiq_af_mode}

<!-- Source EN PDF p.163; unit 1987 -->

【説明】 フォーカス動作モードを定義します。

<!-- Source EN PDF p.163; unit 1988 -->

【定義】

<!-- Source EN PDF p.163; unit 1989 -->

```text
 typedef enum _RKAIQ_AF_MODE
 {
     RKAIQ_AF_MODE_NOT_SET = -1,
     RKAIQ_AF_MODE_AUTO,
     RKAIQ_AF_MODE_MACRO,
     RKAIQ_AF_MODE_INFINITY,
     RKAIQ_AF_MODE_FIXED,
     RKAIQ_AF_MODE_EDOF,
     RKAIQ_AF_MODE_CONTINUOUS_VIDEO,
     RKAIQ_AF_MODE_CONTINUOUS_PICTURE,
     RKAIQ_AF_MODE_ONESHOT_AFTER_ZOOM,
 } RKAIQ_AF_MODE;
```

<!-- Source EN PDF p.163; unit 1990 -->

【メンバー】

<!-- Source EN PDF p.163; unit 1991 -->

| メンバー名 | 説明 |
|---|---|
| RKAIQ_AF_MODE_NOT_SET | フォーカスモードが設定されていません |
| RKAIQ_AF_MODE_AUTO | オートフォーカスモード |
| RKAIQ_AF_MODE_MACRO | マクロフォーカスモード |
| RKAIQ_AF_MODE_INFINITY | ロングフォーカスモード |
| RKAIQ_AF_MODE_FIXED | 固定フォーカスモード |
| RKAIQ_AF_MODE_EDOF | 被写界深度フォーカスモード |
| RKAIQ_AF_MODE_CONTINUOUS_VIDEO | スムーズ連続フォーカスモード |
| RKAIQ_AF_MODE_CONTINUOUS_PICTURE | 高速連続フォーカスモード |
| RKAIQ_AF_MODE_ONESHOT_AFTER_ZOOM | セミオートフォーカスモード、ズーム位置呼び出しを設定し、自動的にフォーカスをトリガー |

<!-- Source EN PDF p.163; unit 1992 -->

#### 8.7.2  RKAIQ_AF_HWVER {#872--rkaiq_af_hwver}

<!-- Source EN PDF p.163; unit 1993 -->

【説明】 フォーカス動作モードを定義します。

<!-- Source EN PDF p.163; unit 1994 -->

【定義】

<!-- Source EN PDF p.164; unit 1995 -->

```text
 typedef enum _RKAIQ_AF_HWVER
 {
     RKAIQ_AF_HW_V20 = 0,
     RKAIQ_AF_HW_V30,
     RKAIQ_AF_HW_VMAX
 } RKAIQ_AF_HWVER;
```

<!-- Source EN PDF p.164; unit 1996 -->

【メンバー】

<!-- Source EN PDF p.164; unit 1997 -->

| メンバー名 | 説明 |
|---|---|
| RKAIQ_AF_HW_V20 | AFハードウェアバージョン2.0 |
| RKAIQ_AF_HW_V30 | AFハードウェアバージョン3.0 |

<!-- Source EN PDF p.164; unit 1998 -->

#### 8.7.3  rk_aiq_af_algo_meas_v30_t {#873--rk_aiq_af_algo_meas_v30_t}

<!-- Source EN PDF p.164; unit 1999 -->

【説明】 AF情報統計動作モードを定義します。

<!-- Source EN PDF p.164; unit 2000 -->

【定義】

<!-- Source EN PDF p.164; unit 2001 -->

```text
 typedef struct {
     unsigned char af_en;
     unsigned char rawaf_sel;
     unsigned char gamma_en;
     unsigned char gaus_en;
     unsigned char v1_fir_sel;
     unsigned char hiir_en;
     unsigned char viir_en;
     unsigned char v1_fv_outmode;    // 0 square, 1 absolute
     unsigned char v2_fv_outmode;    // 0 square, 1 absolute
     unsigned char h1_fv_outmode;    // 0 square, 1 absolute
     unsigned char h2_fv_outmode;    // 0 square, 1 absolute
     unsigned char ldg_en;
     unsigned char accu_8bit_mode;   //fix to 1
     unsigned char ae_mode;
     unsigned char y_mode;           //fix to 0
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
```

<!-- Source EN PDF p.165; unit 2002 -->

```text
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
     unsigned char h_ldg_lumth[2];    //luminance thresh
     unsigned char h_ldg_gain[2];     //gain for [minLum,maxLum]
     unsigned short h_ldg_gslp[2];    //[slope_low,-slope_high]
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
 }  rk_aiq_af_algo_meas_v30_t;
```

<!-- Source EN PDF p.165; unit 2003 -->

【メンバー】

<!-- Source EN PDF p.166; unit 2004 -->

| メンバー名 | 説明 |
|---|---|
| af_en | AF情報統計の有無、0でオフ、1でオン |
| rawaf_sel | AF 情報統計のチャンネルを選択します。, 値範囲は 0-3, HDR モードに対応する長/中/短/合成フレーム チャネルの選択, 一般的な AF 選択中フレーム チャネル, 非 HDR モードは 0 に設定されます。, HDR モードは 1 に設定されます。 |
| gamma_en | ガンマ モジュールはスイッチを有効にします。0 はオフ、1 はオンです |
| gaus_en | 設定は 1 に固定する必要があります |
| v1_fir_sel | 設定は 1 に固定する必要があります |
| hiir_en | H1/H2 チャネル有効スイッチ、0 はオフ、1 はオン |
| viir_en | V1/V2 チャネルはスイッチ、0 はオフ、1 はオンになります。 gamma_enが開いているとき、viir_enは1に設定する必要があります |
| v1_fv_outmode | V1 チャンネル FV 出力モード選択、0 で 2 乗モード、1 で絶対値モード |
| v2_fv_outmode | V2チャンネルFV出力モード選択、0で2乗モード、1で絶対値モード |
| ldg_en | LDG 機能有効スイッチ、0 がオフ、1 がオン |
| accu_8bit_mode | 設定は 1 に固定する必要があります |
| ae_mode | ae_mode が 1 に設定されている場合、RAWAF は 15x15 の明るさ平均化統計を可能にし、RAWAE_BIG モジュールのロジックを多重化 |
| y_mode | 設定は0に固定する必要があります |
| sobel_sel | 設定は0に固定する必要があります |
| v_dnscl_mode | AFフィルタ係数生成ツールの出力に応じて設定されたワイドで狭いバンドモードの選択 |
| from_awb | AF 統計入力は AWB から取得されます |
| from_ynr | AF 統計入力は YNR から取得されます |
| ae_config_use | 固定構成 0 |
| line_en | 現在は効果がありません |
| line_num | 現在は効果がありません |
| window_num | window_numが1であるとき、影響の窓の数、WinA (メインウィンドウ)は効果をとります;window_numが2つであるとき、ウィンバ(独立ウィンドウ)は効果を取ります |
| wina_h_offs | WinA(メインウィンドウ)の左上隅にある最初のピクセルの水平座標は、2に大きくなるか等しい必要があります。 |
| wina_v_offs | 左上隅のウィンダ(メインウィンドウ)にある最初のピクセルの垂直座標は、1と等しいものでなければなりません。 |

<!-- Source EN PDF p.167; unit 2005 -->

| メンバー名 | 説明 |
|---|---|
| wina_h_size | ウィンドウの幅 -2-wina_h_offs より少しでなければなりません。 値も 15 の複数のものでなければなりません。 |
| wina_v_size | ウィンドウの高さは、画像高さ -2-wina_v_offs より少しでなければなりません。 値も 15 の複数のものでなければなりません。 |
| winb_h_offs | ウィンドウの左上隅にある最初のピクセルの水平座標(分離ウィンドウ)は、2よりも大きくなければならない |
| winb_v_offs | 左上隅のウィンブ(スタンドアローンウィンドウ)で最初のピクセルの垂直座標は、1と等しいものでなければなりません。 |
| winb_h_size | ウィンドウの幅が2-wina_h_offsより下がる必要のないウィンブ(独立したウィンドウ)のウィンドウ幅 |
| winb_v_size | ウィンドウの高さは、画像高さ2-wina_v_offsより小さくなければならない(独立したウィンドウ) |
| gamma_y | ガンマテーブルのy値、値範囲は0-1023です。 x座標セグメントは0〜1023です。 16 16 16 16 32 64 64 128 128 128 128 128 |
| ドレス | 計算されたfv値がこの値より小さい場合、winb(独立したウィンドウ)のAF統計的境界は0に変更され、ノイズの影響を低減し、値範囲は0-0xFFFFFFです。 |
| shift_sum_a | 現在利用不可、設定は 0 に固定 |
| shift_y_a | 現在利用不可、設定は 0 に固定 |
| v1_iir_coe[9] | V1 チャネルの 3X3 IIR 係数は AF フィルター要因の生成用具の出力に従って置かれます |
| v1_fir_coe[3] | V1 チャネルの 1x3 FIR 要因は AF フィルター係数の生成用具の出力に従って置かれます |
| v2_iir_coe[3] | V2 チャネルの 1x3 IIR 係数は AF フィルター係数の生成用具の出力に従って置かれます |
| v2_fir_coe[3] | V2 チャネルの 1x3 FIR 要因は AF フィルター要因の生成用具の出力に従って置かれます |
| h1_iir1_coe[6] | H1チャネルの1X6 IIR1係数は、AFフィルターファクター生成ツールの出力に応じて設定します |
| h2_iir1_coe[6] | H2チャネルの1X6 IIR1係数はAFフィルター要因生成ツールの出力に応じて設定されます |
| h1_iir2_coe[6] | H1チャネルの1X6 IIR2係数はAFフィルター要因生成ツールの出力に応じて設定されます |
| h2_iir2_coe[6] | H2チャネルのための1X6 IIR2係数は、AFフィルター係数生成ツールの出力に応じて設定します |

<!-- Source EN PDF p.168; unit 2006 -->

| メンバー名 | 説明 |
|---|---|
| h_ldg_lumth[2] | H1/H2 チャネルで使用される ldg モジュールの明るさのしきい値係数は、左の暗い領域に 0 が設定され、右側のハイライトエリアに 1 が設定され、値範囲は 0~255 です。 |
| h_ldg_gain[2] | H1/H2 チャネルで使われる ldg モジュールの最低のゲイン値が 0 は左の暗領域の設定です、1 は右ハイライトエリアの設定です、値範囲は 0~255 です |
| h_ldg_gslp[2] | H1/H2 チャネルで使われる ldg モジュールのスロープ係数は、左の暗領域に 0 が設定され、1 は右上のハイライトエリアに設定され、値範囲は 0~65535 です。 |
| v_ldg_lumth[2] | V1/V2 チャネルで使用される ldg モジュールの明るさのしきい値係数は、0 は左の暗い区域のために置かれます、1 は右のハイライト区域であり、値範囲は 0~255 です |
| v_ldg_gain[2] | V1/V2 チャネルで使われる ldg モジュールの最低のゲイン値が 0 は左の暗領域の設定です、1 は右のハイライトエリア設定です、値範囲は 0~255 です |
| v_ldg_gslp[2] | V1/V2 チャネルで使われる ldg モジュールの最低のゲイン値が 0 は左の暗領域の設定です、1 は右のハイライトエリア設定です、値範囲は 0~255 です |
| v_fv_thresh | 計算されたfv値がこの値より小さい場合、V1/V2チャネルのAF統計的閾値のために、fv値は0に変更され、ノイズの影響を低減し、値範囲は0-0x0FFFです |
| h_fv_thresh | H1/H2 チャネルで用いられる AF 統計的閾値では、計算された fv 値がこの値より小さい場合、 fv 値は 0 に変更され、ノイズの影響を低減し、値範囲は 0-0x0FFF となります。 |
| v1_fv_shift | V1 チャネルで使われる fv 値の s ビット値は、取得した fv 値のオーバーフローを回避するために、この値に従って fv 値を右にシフトし、値範囲は 0-7 となります。 |
| v2_fv_shift | V2 チャネルで使われる fv 値の s ビット値は、取得した fv 値のオーバーフローを回避するために、この値に従って fv 値を右にシフトし、値範囲は 0-7 となります。 |
| h1_fv_shift | H1 チャネルで使われる fv 値の s ビット値は、取得した fv 値のオーバーフローを回避するために、この値に従って fv 値を右にシフトし、値範囲は 0-7 となります。 |
| h2_fv_shift | H2 チャネルで使われる fv 値の s ビット値は、取得した fv 値のオーバーフローを回避するために、この値に従って fv 値を右にシフトし、値範囲は 0-7 となります。 |
| highlit_thresh | ハイライト統計のしきい値を示す。この値よりも高いと見なすと、ハイライトが高まっていると考えられ、統計には含まれ、各領域のハイライトの数だけが蓄積され、値範囲は0- 0x0FFF |

<!-- Source EN PDF p.169; unit 2007 -->

#### 8.7.4  rk_aiq_af_attrib_t {#874--rk_aiq_af_attrib_t}

<!-- Source EN PDF p.169; unit 2008 -->

【説明】 フォーカス設定情報

<!-- Source EN PDF p.169; unit 2009 -->

【定義】

<!-- Source EN PDF p.169; unit 2010 -->

```text
 typedef struct rk_aiq_af_attrib_s {
     rk_aiq_uapi_sync_t sync;
     RKAIQ_AF_MODE AfMode;
     RKAIQ_AF_HWVER AfHwVer;
     bool contrast_af;
     bool laser_af;
     bool pdaf;
     int h_offs;
     int v_offs;
     unsigned int h_size;
     unsigned int v_size;
     short fixedModeDefCode;
     short macroModeDefCode;
     short infinityModeDefCode;
     union {
         rk_aiq_af_algo_meas_v20_t manual_meascfg;
         rk_aiq_af_algo_meas_v30_t manual_meascfg_v30;
     };
 } rk_aiq_af_attrib_t;
```

<!-- Source EN PDF p.169; unit 2011 -->

【メンバー】

<!-- Source EN PDF p.170; unit 2012 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期非同期 API に関する詳細は、rk_aiq_uapi_sync_t の定義を参照してください。概要/API 説明セクションを参照してください。 |
| AFモード | フォーカスモード |
| contrast_af | コントラスト フォーカスを有効にする |
| laser_af | レーザーフォーカスを有効にする |
| PDF | 位相フォーカスを有効にする |
| h_offs | フォーカス ウィンドウの開始水平座標 |
| v_offs | フォーカス ウィンドウの開始垂直座標 |
| h_size | フォーカスウィンドウの幅 |
| v_size | フォーカスウィンドウの高さ |
| fixedModeDefCode | フォーカスコード値 |
| macroModeDefCode | マクロフォーカスモード時のストップコード値は0値です |
| infinityModeDefCode | フォーカス範囲が -64 の長距離フォーカス モードの開始コード値 |
| manual_meascfg | AF2.0の注文の焦点の統計構成 |
| manual_meascfg_v30 | AF3.0の注文の焦点の統計構成 |

<!-- Source EN PDF p.170; unit 2013 -->

### 8.8 追加の指示 {#88---additional-instructions}

<!-- Source EN PDF p.170; unit 2014 -->

#### 8.8.1 VCM モーターモジュールドライバーの検証 {#881--vcm-motor-module-driver-verification}

<!-- Source EN PDF p.170; unit 2015 -->

1 円 VCMドライブの起動電流と終了電流が正しく設定されているかどうか、

<!-- Source EN PDF p.170; unit 2016 -->

まず、モジュール工場から起動電流と終了電流に関する関連情報を入手する必要があります。

<!-- Source EN PDF p.170; unit 2017 -->

次に、次のように、いくつかのモジュールを選択して、情報が正しいかどうかを確認します。

<!-- Source EN PDF p.170; unit 2018 -->

dts では、開始電流と終了電流を VCM がサポートできる最大範囲に設定します。

<!-- Source EN PDF p.170; unit 2019 -->

フォーカス モードをマニュアル モードに切り替え、VCM 位置を 64 から徐々に調整し、レンズが動き始め、望遠の対象物 (10 メートル以上) が見えたら、現在の位置の値を記録します。

<!-- Source EN PDF p.170; unit 2020 -->

開始電流は(vcm_max_mA - vcm_min_mA)\* (64 - curPos)/ 64です。

<!-- Source EN PDF p.170; unit 2021 -->

VCM 位置の調整を続け、近焦点 (10cm または 20cm) の物体が見えなくなったら、現在の位置の値を記録します。

<!-- Source EN PDF p.170; unit 2022 -->

終端電流は(vcm_max_mA - vcm_min_mA)\* (64 - curPos)/ 64です。

<!-- Source EN PDF p.170; unit 2023 -->

2\。 VCM をさまざまな方向に移動したときに、最終的な滞留位置が安定しているかどうか。

<!-- Source EN PDF p.171; unit 2024 -->

フォーカス モードをマニュアル モードに切り替え、位置を選択し、0 からこの位置、64 からこの位置に移動し、2 つの画像の鮮明さが一貫しているかどうか、および AF 統計が近いかどうかを比較します。

<!-- Source EN PDF p.171; unit 2025 -->

3\。レンズの移動にかかる時間が正しいかどうか。

<!-- Source EN PDF p.171; unit 2026 -->

#### 8.8.2 電動モーターモジュールの駆動検証 {#882--electric-motor-module-drive-verification}

<!-- Source EN PDF p.171; unit 2027 -->

1 円 複数のステップの動きと複数のステップの移動が同じポジションにとどまるまで続くか

<!-- Source EN PDF p.171; unit 2028 -->

1\。まず、画像が最も鮮明な状態になるようにズーム/フォーカス モーターの位置を選択し、現在のモーターの位置を記録して、画像 A を取得します。

<!-- Source EN PDF p.171; unit 2029 -->

2\。ズームまたはフォーカス モーターを特定のステップ数だけ後退させ、記録されたズーム/フォーカス モーター位置に到達するまでズームまたはフォーカス モーターを 1 ステップ移動させ、画像 B を取得します。

<!-- Source EN PDF p.171; unit 2030 -->

3\。ズームまたはフォーカス モーターを一定のステップ数だけ戻し、ズームまたはフォーカス モーターを 1 回動かし、記録されたズーム/フォーカス モーター位置に到達し、画像 C を取得します。

<!-- Source EN PDF p.171; unit 2031 -->

4\。画像 A、画像 B、および画像 C の鮮明さが一貫しているかどうか、および視野が一貫しているかどうかを比較します。

<!-- Source EN PDF p.171; unit 2032 -->

. . モータがランダムに動くか、同じ位置にとどまるまで終わるか

<!-- Source EN PDF p.171; unit 2033 -->

1\。まず、画像が最も鮮明な状態になるようにズーム/フォーカス モーターの位置を選択し、現在のモーターの位置を記録して、画像 A を取得します。

<!-- Source EN PDF p.171; unit 2034 -->

2\。次に、スクリプト内でズームまたはフォーカス モーターをランダムに動かし、400 ～ 500 回動かし、元のズーム/フォーカス モーターの位置に戻り、画像 B を取得します。

<!-- Source EN PDF p.171; unit 2035 -->

3\。画像 A と画像 B を比較して、鮮明さが一貫しているかどうか、および視野が一貫しているかどうかを判断します。

<!-- Source EN PDF p.171; unit 2036 -->

3 円 同時に動くモーターの最終的な位置が同じであるかどうか

<!-- Source EN PDF p.171; unit 2037 -->

1\。まず、画像が最も鮮明な状態になるようにズーム/フォーカス モーターの位置を選択し、現在のモーターの位置を記録して、画像 A を取得します。

<!-- Source EN PDF p.171; unit 2038 -->

2\。次に、スクリプトを通じてズームとフォーカスのモーターを同時にランダムに動かし、400 ～ 500 回動かし、元のズーム/フォーカス モーターの位置に戻り、画像 B を取得します。

<!-- Source EN PDF p.171; unit 2039 -->

3\。画像 A と画像 B を比較して、鮮明さが一貫しているかどうか、および視野が一貫しているかどうかを判断します。

<!-- Source EN PDF p.171; unit 2040 -->

## 9. . メガプロック {#9---imgproc}

<!-- Source EN PDF p.171; unit 2041 -->

### 9.1 概要 {#91---overview}

<!-- Source EN PDF p.171; unit 2042 -->

imgproc は、画像の効果に影響を与えるモジュールを指します。

<!-- Source EN PDF p.172; unit 2043 -->

### 9.2 マージ {#92---merge}

<!-- Source EN PDF p.172; unit 2044 -->

#### 9.2.1 機能の説明 {#921--description-of-the-feature}

<!-- Source EN PDF p.172; unit 2045 -->

Merge は、画像の複数のフレームを 1 つのフレームに結合するモジュールです。

<!-- Source EN PDF p.172; unit 2046 -->

#### 9.2.2 重要な概念 {#922--important-concepts}

<!-- Source EN PDF p.172; unit 2047 -->

HDR モードでのみ有効です。

<!-- Source EN PDF p.172; unit 2048 -->

#### 9.2.3 機能レベルの API リファレンス {#923--functional-level-api-reference}

<!-- Source EN PDF p.172; unit 2049 -->

#### 9.2.4 モジュールレベルの API リファレンス {#924--module-level-api-reference}

<!-- Source EN PDF p.172; unit 2050 -->

9.2.4.1  rk_aiq_user_api2_amerge_SetAttrib

<!-- Source EN PDF p.172; unit 2051 -->

【説明】 結合プロパティを設定します。

<!-- Source EN PDF p.172; unit 2052 -->

【文法】

<!-- Source EN PDF p.172; unit 2053 -->

```text
 XCamReturn
 rk_aiq_user_api2_amerge_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 amerge_attrib_t attr);
```

<!-- Source EN PDF p.172; unit 2054 -->

【パラメータ】

<!-- Source EN PDF p.172; unit 2055 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | マージのパラメータプロパティ | 入力 |

<!-- Source EN PDF p.172; unit 2056 -->

【戻り値】

<!-- Source EN PDF p.172; unit 2057 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.172; unit 2058 -->

【要件】

<!-- Source EN PDF p.172; unit 2059 -->

ヘッダファイル: rk_aiq_user_api2_amerge.h

<!-- Source EN PDF p.172; unit 2060 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.173; unit 2061 -->

9.2.4.2  rk_aiq_user_api2_amerge_GetAttrib

<!-- Source EN PDF p.173; unit 2062 -->

【説明】 マージプロパティを取得します。

<!-- Source EN PDF p.173; unit 2063 -->

【文法】

<!-- Source EN PDF p.173; unit 2064 -->

```text
 XCamReturn
 rk_aiq_user_api2_amerge_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 amerge_attrib_t* attr);
```

<!-- Source EN PDF p.173; unit 2065 -->

【パラメータ】

<!-- Source EN PDF p.173; unit 2066 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | マージのパラメータプロパティ | 出力 |

<!-- Source EN PDF p.173; unit 2067 -->

【戻り値】

<!-- Source EN PDF p.173; unit 2068 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.173; unit 2069 -->

【要件】

<!-- Source EN PDF p.173; unit 2070 -->

ヘッダファイル: rk_aiq_user_api2_amerge.h

<!-- Source EN PDF p.173; unit 2071 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.173; unit 2072 -->

#### 9.2.5 モジュールレベルの API データ型 {#925--module-level-api-data-types}

<!-- Source EN PDF p.173; unit 2073 -->

9.2.5.1  merge_OpMode_t

<!-- Source EN PDF p.173; unit 2074 -->

【説明】 マージ動作モードを定義します。

<!-- Source EN PDF p.173; unit 2075 -->

【定義】

<!-- Source EN PDF p.173; unit 2076 -->

```text
 typedef enum merge_OpModeV21_e {
     MERGE_OPMODE_API_OFF = 0,
     MERGE_OPMODE_MANU    = 1,
 } merge_OpModeV21_t;
```

<!-- Source EN PDF p.173; unit 2077 -->

【メンバー】

<!-- Source EN PDF p.174; unit 2078 -->

| メンバー名 | 説明 |
|---|---|
| MERGE_OPMODE_API_OFF | API はモードをオフにし、アルゴリズムは自動モードにあり、パラメーターを使用して |
| MERGE_OPMODE_MANU | マニュアルモード |

<!-- Source EN PDF p.174; unit 2079 -->

9.2.5.2  MergeBaseFrame_t

<!-- Source EN PDF p.174; unit 2080 -->

【説明】 ブレンド時のデータムフレームのプロパティを定義します。

<!-- Source EN PDF p.174; unit 2081 -->

【定義】

<!-- Source EN PDF p.174; unit 2082 -->

```text
 typedef enum MergeBaseFrame_e {
     BASEFRAME_LONG  = 0,
     BASEFRAME_SHORT = 1,
 } MergeBaseFrame_t;
```

<!-- Source EN PDF p.174; unit 2083 -->

【メンバー】

<!-- Source EN PDF p.174; unit 2084 -->

| メンバー名 | 説明 |
|---|---|
| BASEFRAME_LONG | ブレンドする場合、長いフレームがベンチマークとして使用されます |
| BASEFRAME_SHORT | ブレンドするときは、短いフレームがベンチマークとして使用されます |

<!-- Source EN PDF p.174; unit 2085 -->

9.2.5.3  MergeCurrCtlData_t

<!-- Source EN PDF p.174; unit 2086 -->

【説明】 マージ制御パラメータの属性を定義します。

<!-- Source EN PDF p.174; unit 2087 -->

【定義】

<!-- Source EN PDF p.174; unit 2088 -->

```text
 typedef struct MergeCurrCtlData_s {
     float Envlv;
     float MoveCoef;
 } MergeCurrCtlData_t;
```

<!-- Source EN PDF p.174; unit 2089 -->

【メンバー】

<!-- Source EN PDF p.174; unit 2090 -->

| メンバー名 | 説明 |
|---|---|
| 環境 | 現在の周囲の明るさの範囲は 0,1 ～ 0.000001 |
| 移動係数 | 現在のモーション係数、値範囲:[0,1]、精度は0.000001であり、値が一時的に固定されます。 |

<!-- Source EN PDF p.175; unit 2091 -->

9.2.5.4  mMergeOECurveV21_t

<!-- Source EN PDF p.175; unit 2092 -->

【説明】 手動結合白とびカーブプロパティを定義します。

<!-- Source EN PDF p.175; unit 2093 -->

【定義】

<!-- Source EN PDF p.175; unit 2094 -->

```text
 typedef struct mMergeOECurveV21_s {
     float Smooth;
     float Offset;
 } mMergeOECurveV21_t;
```

<!-- Source EN PDF p.175; unit 2095 -->

【メンバー】

<!-- Source EN PDF p.175; unit 2096 -->

| メンバー名 | 説明 |
|---|---|
| スムーズ | オーバーロードカーブの斜面、値範囲[0,1]、デフォルト値は0.4で、精度は0.01です。 |
| オフセット | オーバーロードカーブのオフセット値は、範囲[108,280]で、デフォルト値は210で、精度は0.1です。 |

<!-- Source EN PDF p.175; unit 2097 -->

9.2.5.5  mMergeMDCurveV21_t

<!-- Source EN PDF p.175; unit 2098 -->

【説明】 ロングフレームモードにおけるモーションカーブのプロパティを定義します。

<!-- Source EN PDF p.175; unit 2099 -->

【定義】

<!-- Source EN PDF p.175; unit 2100 -->

```text
 typedef struct mMergeMDCurveV21_s {
     float LM_smooth;
     float LM_offset;
     float MS_smooth;
     float MS_offset;
 } mMergeMDCurveV21_t;
```

<!-- Source EN PDF p.175; unit 2101 -->

【メンバー】

<!-- Source EN PDF p.176; unit 2102 -->

| メンバー名 | 説明 |
|---|---|
| LM_smooth | ロングフレームとミドルフレーム間のモーションカーブのスロープは、値範囲は[0,1]で、デフォルト値は0.4で、精度は0.01です。 RK356xプラットフォームでは、この値は無効です。 |
| LM_offset | 長いフレームと中フレーム間のモーションカーブのオフセット値は[0.26,1]の範囲で、デフォルト値は0.38であり、精度は0.01です。 RK356xプラットフォームでは、この値は無効です |
| MS_smooth | 中フレームと短枠のモーションカーブのスロープは、値範囲は[0,1]で、デフォルト値は0.4で、精度は0.01です。 |
| MS_offset | モーションカーブオフセットの値は、中フレームと短枠の[0.26,1]で、デフォルト値は0.38で、精度は0.01です。 |

<!-- Source EN PDF p.176; unit 2103 -->

9.2.5.6  mMergeAttrV21_t

<!-- Source EN PDF p.176; unit 2104 -->

【説明】RK3588の手動マージ属性を定義します。

<!-- Source EN PDF p.176; unit 2105 -->

【定義】

<!-- Source EN PDF p.176; unit 2106 -->

```text
 typedef struct mMergeAttrV21_s {
     mMergeOECurveV21_t OECurve;
     mMergeMDCurveV21_t MDCurve;
 } mMergeAttrV21_t;
```

<!-- Source EN PDF p.176; unit 2107 -->

【メンバー】

<!-- Source EN PDF p.176; unit 2108 -->

| メンバー名 | 説明 |
|---|---|
| OEC カーブ | 白とびカーブパラメータ |
| MDCurve | モーションプロファイルパラメータ |

<!-- Source EN PDF p.176; unit 2109 -->

9.2.5.7  mergeAttrV21_t

<!-- Source EN PDF p.176; unit 2110 -->

【説明】RK356xチップの下のマージ属性の設定

<!-- Source EN PDF p.176; unit 2111 -->

【定義】

<!-- Source EN PDF p.176; unit 2112 -->

```text
 typedef struct mergeAttrV21_s {
     merge_OpModeV21_t    opMode;
     mMergeAttrV21_t      stManual;
     MergeCurrCtlData_t   CtlInfo;
 } mergeAttrV21_t;
```

<!-- Source EN PDF p.176; unit 2113 -->

【メンバー】

<!-- Source EN PDF p.177; unit 2114 -->

| メンバー名 | 説明 |
|---|---|
| opMode | モード選択 |
| stManual | 手動マージプロパティ |
| 制御情報 | 制御量パラメータ |

<!-- Source EN PDF p.177; unit 2115 -->

9.2.5.8  mLongFrameModeData_t

<!-- Source EN PDF p.177; unit 2116 -->

【説明】 ロングフレームモードにおける制御パラメータのプロパティを定義します。

<!-- Source EN PDF p.177; unit 2117 -->

【定義】

<!-- Source EN PDF p.177; unit 2118 -->

```text
 typedef struct mLongFrameModeData_s {
     mMergeOECurveV21_t OECurve;
     mMergeMDCurveV21_t MDCurve;
 } mLongFrameModeData_t;
```

<!-- Source EN PDF p.177; unit 2119 -->

【メンバー】

<!-- Source EN PDF p.177; unit 2120 -->

| メンバー名 | 説明 |
|---|---|
| OEC カーブ | 白とびカーブパラメータ |
| MDCurve | モーションプロファイルパラメータ |

<!-- Source EN PDF p.177; unit 2121 -->

9.2.5.9  mMergeMDCurveV30Short_t

<!-- Source EN PDF p.177; unit 2122 -->

【説明】 ショートフレームモードでのモーションカーブプロパティを定義します。

<!-- Source EN PDF p.177; unit 2123 -->

【定義】

<!-- Source EN PDF p.177; unit 2124 -->

```text
 typedef struct mMergeMDCurveV30Short_s{
     float Coef;
     float ms_thd0;
     float lm_thd0;
 } mMergeMDCurveV30Short_t;
```

<!-- Source EN PDF p.177; unit 2125 -->

【メンバー】

<!-- Source EN PDF p.178; unit 2126 -->

| メンバー名 | 説明 |
|---|---|
| 係数 | 制御係数、値の範囲は [0,1]、デフォルト値は 0.05、精度は 0.0001。 |
| ms_thd0 | 中型および短フレーム制御係数は[0,1]の値範囲を持ち、デフォルト値は0.0で、精度は0.1です。 |
| lm_thd0 | ロング・ミディアムフレーム制御係数は[0,1]の値範囲を持ち、デフォルト値は0.0で、精度は0.1です。 |

<!-- Source EN PDF p.178; unit 2127 -->

9.2.5.10  mShortFrameModeData_t

<!-- Source EN PDF p.178; unit 2128 -->

【説明】 ショートフレームモードでの制御パラメータのプロパティを定義します

<!-- Source EN PDF p.178; unit 2129 -->

【定義】

<!-- Source EN PDF p.178; unit 2130 -->

```text
 typedef struct mShortFrameModeData_s {
     mMergeOECurveV21_t      OECurve;
     mMergeMDCurveV30Short_t MDCurve;
 } mShortFrameModeData_t;
```

<!-- Source EN PDF p.178; unit 2131 -->

【メンバー】

<!-- Source EN PDF p.178; unit 2132 -->

| メンバー名 | 説明 |
|---|---|
| OEC カーブ | 白とびカーブパラメータ |
| MDCurve | モーションプロファイルパラメータ |

<!-- Source EN PDF p.178; unit 2133 -->

9.2.5.11  mMergeAttrV30_t

<!-- Source EN PDF p.178; unit 2134 -->

【説明】RK3588の手動マージ属性を定義する

<!-- Source EN PDF p.178; unit 2135 -->

【定義】

<!-- Source EN PDF p.178; unit 2136 -->

```text
 typedef struct mMergeAttrV30_s {
     MergeBaseFrame_t      BaseFrm;
     mLongFrameModeData_t  LongFrmModeData;
     mShortFrameModeData_t ShortFrmModeData;
 } mMergeAttrV30_t;
```

<!-- Source EN PDF p.178; unit 2137 -->

【メンバー】

<!-- Source EN PDF p.178; unit 2138 -->

| メンバー名 | 説明 |
|---|---|
| ベースフレーム | 融合データムフレーム |
| LongFrmModeData | 基準値がロングフレームの場合、制御データデータ |

<!-- Source EN PDF p.179; unit 2139 -->

9.2.5.12  MergeOECurveV10_t

<!-- Source EN PDF p.179; unit 2140 -->

【説明】 自動結合白とびカーブのプロパティを定義します。

<!-- Source EN PDF p.179; unit 2141 -->

【定義】

<!-- Source EN PDF p.179; unit 2142 -->

```text
 typedef struct MergeOECurveV10_s {
     float EnvLv[MERGE_ENVLV_STEP_MAX];
     float Smooth[MERGE_ENVLV_STEP_MAX];
     float Offset[MERGE_ENVLV_STEP_MAX];
 } MergeOECurveV10_t;
```

<!-- Source EN PDF p.179; unit 2143 -->

【メンバー】

<!-- Source EN PDF p.179; unit 2144 -->

| メンバー名 | 説明 |
|---|---|
| 環境Lv | 周囲の明るさ、値の範囲 [0,1]、0: すべて黒、1: 最も明るい。 |
| スムーズ | オーバーロードカーブの斜面、値範囲[0,1]、デフォルト値は0.4で、精度は0.01です。 |
| オフセット | オーバーロードカーブのオフセット値は、範囲[108,280]で、デフォルト値は210で、精度は0.1です。 |

<!-- Source EN PDF p.179; unit 2145 -->

9.2.5.13  MergeMDCurveV10_t

<!-- Source EN PDF p.179; unit 2146 -->

【説明】 ロングフレームモードにおけるモーションカーブのプロパティを定義します。

<!-- Source EN PDF p.179; unit 2147 -->

【定義】

<!-- Source EN PDF p.179; unit 2148 -->

```text
 typedef struct MergeMDCurveV10_s {
     float MoveCoef[MERGE_ENVLV_STEP_MAX];
     float LM_smooth[MERGE_ENVLV_STEP_MAX];
     float LM_offset[MERGE_ENVLV_STEP_MAX];
     float MS_smooth[MERGE_ENVLV_STEP_MAX];
     float MS_offset[MERGE_ENVLV_STEP_MAX];
 } MergeMDCurveV10_t;
```

<!-- Source EN PDF p.179; unit 2149 -->

【メンバー】

<!-- Source EN PDF p.180; unit 2150 -->

| メンバー名 | 説明 |
|---|---|
| 移動係数 | スクリーンの動きの程度、値範囲[0,1]、0が完全な固定具を表す1はフルモーションを表します |
| LM_smooth | 長いフレームと中フレーム間のモーションカーブのスロープは、値範囲は[0,1]で、デフォルト値は0.4です。 HDR x2モードでは効果は取れません |
| LM_offset | 長尺フレームと中型フレーム間のモーションカーブオフセット値が[0.26,1]の範囲で、デフォルト値は0.38です。 HDR x2モードでは効果は取れません |
| MS_smooth | 中フレームと短枠のモーションカーブのスロープは、値範囲は[0,1]で、デフォルト値は0.4です。 |
| MS_offset | モーションカーブオフセットの値は、中フレームと短枠の[0.26,1]で、デフォルト値は0.38です。 |

<!-- Source EN PDF p.180; unit 2151 -->

9.2.5.14  MergeEachChnCurveV12_t

<!-- Source EN PDF p.180; unit 2152 -->

【説明】 ロングフレームモードにおけるサブチャネル検出カーブのプロパティを定義します。

<!-- Source EN PDF p.180; unit 2153 -->

【定義】

<!-- Source EN PDF p.180; unit 2154 -->

```text
 typedef struct MergeEachChnCurveV12_s {
     float EnvLv[MERGE_ENVLV_STEP_MAX];
     float Smooth[MERGE_ENVLV_STEP_MAX];
     float Offset[MERGE_ENVLV_STEP_MAX];
 } MergeEachChnCurveV12_t;
```

<!-- Source EN PDF p.180; unit 2155 -->

【メンバー】

<!-- Source EN PDF p.180; unit 2156 -->

| メンバー名 | 説明 |
|---|---|
| 環境Lv | 周囲の明るさ、値の範囲 [0,1]、0: すべて黒、1: 最も明るい。 |
| スムーズ | サブチャンネルのオーバーロードカーブのスロープ、値範囲[0,1]、デフォルト値は0.4で、精度は0.01です。 |
| オフセット | サブチャネルのオーバーロードカーブのオフセット値、値範囲[0,1]、デフォルト値は0.38で、精度は0.01です。 |

<!-- Source EN PDF p.180; unit 2157 -->

9.2.5.15  LongFrameModeDataV12_t

<!-- Source EN PDF p.180; unit 2158 -->

【説明】 ロングフレームモードにおける制御パラメータのプロパティを定義します。

<!-- Source EN PDF p.180; unit 2159 -->

【定義】

<!-- Source EN PDF p.181; unit 2160 -->

```text
 typedef struct LongFrameModeDataV12_s {
     bool                   EnableEachChn;
     MergeOECurveV10_t      OECurve;
     MergeMDCurveV10_t      MDCurve;
     MergeEachChnCurveV12_t EachChnCurve;
     float                  OECurve_damp;
     float                  MDCurveLM_damp;
     float                  MDCurveMS_damp;
 } LongFrameModeDataV12_t;
```

<!-- Source EN PDF p.181; unit 2161 -->

【メンバー】

<!-- Source EN PDF p.181; unit 2162 -->

| メンバー名 | 説明 |
|---|---|
| 各チャンネルを有効にする | スプリットチャンネル検出スイッチ |
| OEC カーブ | 白とびカーブパラメータ |
| MDCurve | モーションプロファイルパラメータ |
| 各ChnCurve | スプリットチャンネル検出曲線パラメータ |
| MDCurveLM_damp | 長いフレームと中フレーム間の移動曲線の変更の円滑係数は、現在のフレームパラメータの割合で、値範囲は[0,1]であり、デフォルト値は0.9です。 HDR x2モードでは効果は取れません |
| MDCurveMS_damp | ミドルフレームとショートフレーム間のモーションカーブの変更の円滑係数は、現在のフレームパラメータの割合で、値範囲は[0,1]であり、デフォルト値は0.9です。 |

<!-- Source EN PDF p.181; unit 2163 -->

9.2.5.16  MergeMDCurveV11Short_t

<!-- Source EN PDF p.181; unit 2164 -->

【説明】 ショートフレームモードでのモーションカーブプロパティを定義します。

<!-- Source EN PDF p.181; unit 2165 -->

【定義】

<!-- Source EN PDF p.181; unit 2166 -->

```text
 typedef struct MergeMDCurveV11Short_s{
     float Coef;
     float ms_thd0;
     float lm_thd0;
 } MergeMDCurveV11Short_t;
```

<!-- Source EN PDF p.181; unit 2167 -->

【メンバー】

<!-- Source EN PDF p.182; unit 2168 -->

| メンバー名 | 説明 |
|---|---|
| 係数 | 制御係数、値の範囲は [0,1]、デフォルト値は 0.05、精度は 0.0001。 |
| ms_thd0 | 中型および短フレーム制御係数は[0,1]の値範囲を持ち、デフォルト値は0.0で、精度は0.1です。 |
| lm_thd0 | ロング・ミディアムフレーム制御係数は[0,1]の値範囲を持ち、デフォルト値は0.0で、精度は0.1です。 |

<!-- Source EN PDF p.182; unit 2169 -->

9.2.5.17  ShortFrameModeData_t

<!-- Source EN PDF p.182; unit 2170 -->

【説明】 ショートフレームモードでの制御パラメータのプロパティを定義します

<!-- Source EN PDF p.182; unit 2171 -->

【定義】

<!-- Source EN PDF p.182; unit 2172 -->

```text
 typedef struct ShortFrameModeData_s {
     MergeOECurveV10_t      OECurve;
     MergeMDCurveV11Short_t MDCurve;
     float                  OECurve_damp;
     float                  MDCurve_damp;
 } ShortFrameModeData_t;
```

<!-- Source EN PDF p.182; unit 2173 -->

【メンバー】

<!-- Source EN PDF p.182; unit 2174 -->

| メンバー名 | 説明 |
|---|---|
| OEC カーブ | 白とびカーブパラメータ |
| MDCurve | モーションプロファイルパラメータ |
| OECurve_damp | オーバーロードカーブの変更の円滑係数は、現在のフレームパラメータの割合で、値範囲は[0,1]であり、デフォルト値は0.9です。 |
| MDCurve_damp | モーションカーブの変更の円滑係数は、現在のフレームパラメータの割合で、値範囲は[0,1]であり、デフォルト値は0.9です。 |

<!-- Source EN PDF p.182; unit 2175 -->

9.2.5.18  CalibDbV2_merge_V12_t

<!-- Source EN PDF p.182; unit 2176 -->

【説明】 automergeプロパティを定義する

<!-- Source EN PDF p.182; unit 2177 -->

【定義】

<!-- Source EN PDF p.183; unit 2178 -->

```text
 typedef struct CalibDbV2_merge_V12_s {
     MergeBaseFrame_t       BaseFrm;
     float                  ByPassThr;
     LongFrameModeDataV12_t LongFrmModeData;
     ShortFrameModeData_t   ShortFrmModeData;
 } CalibDbV2_merge_V12_t;
```

<!-- Source EN PDF p.183; unit 2179 -->

【メンバー】

<!-- Source EN PDF p.183; unit 2180 -->

| メンバー名 | 説明 |
|---|---|
| ベースフレーム | 融合データムフレーム |
| ByPassThr により | 値のモジュールのしきい値、値範囲[0,1]をバイパスします。 周囲の明るさと前フレームの周囲の明るさの割合の違いがByPassThr よりも少ない場合、このモジュールのパラメータは更新されません。 |
| LongFrmModeData | 基準値がロングフレームの場合、制御データデータ |

<!-- Source EN PDF p.183; unit 2181 -->

9.2.5.19  MergeCurrCtlData_t

<!-- Source EN PDF p.183; unit 2182 -->

【記述】 結合属性構成の下のRK3588の破片

<!-- Source EN PDF p.183; unit 2183 -->

【定義】

<!-- Source EN PDF p.183; unit 2184 -->

```text
 typedef struct mergeAttrV30_s {
     merge_OpModeV21_t    opMode;
     mMergeAttrV30_t      stManual;
     MergeCurrCtlData_t   CtlInfo;
 } mergeAttrV30_t;
```

<!-- Source EN PDF p.183; unit 2185 -->

【メンバー】

<!-- Source EN PDF p.183; unit 2186 -->

| メンバー名 | 説明 |
|---|---|
| opMode | モード選択 |
| stManual | 手動マージプロパティ |
| 制御情報 | 制御量パラメータ |

<!-- Source EN PDF p.183; unit 2187 -->

9.2.5.20  mergeAttr_t

<!-- Source EN PDF p.183; unit 2188 -->

【説明】 マージプロパティを設定します

<!-- Source EN PDF p.183; unit 2189 -->

【定義】

<!-- Source EN PDF p.184; unit 2190 -->

```text
 typedef struct mergeAttr_s {
     rk_aiq_uapi_sync_t  sync;
     mergeAttrV21_t      attrV21;
     mergeAttrV30_t      attrV30;
 } mergeAttr_t;
```

<!-- Source EN PDF p.184; unit 2191 -->

【メンバー】

<!-- Source EN PDF p.184; unit 2192 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | rk_aiq_uapi_sync_tの定義については、概要/APIの説明セクションを参照してください。 |
| attrV21 | RK356x チップの下のマージ属性は、RK3588 チップで無効です |
| attrV30 | RK3588 チップの下のマージ属性は、RK356x チップで無効です |

<!-- Source EN PDF p.184; unit 2193 -->

### 9.3 コンゴ民主共和国 {#93---drc}

<!-- Source EN PDF p.184; unit 2194 -->

#### 9.3.1 機能の説明 {#931--description-of-the-feature}

<!-- Source EN PDF p.184; unit 2195 -->

DRC (ハイ ダイナミック レンジ圧縮)。高ビット画像を低ビット画像に圧縮します。

<!-- Source EN PDF p.184; unit 2196 -->

#### 9.3.2 重要な概念 {#932--important-concepts}

<!-- Source EN PDF p.184; unit 2197 -->

DRC はリニア モードまたは HDR モードで使用できます。

<!-- Source EN PDF p.184; unit 2198 -->

#### 9.3.3 機能レベルの API リファレンス {#933--feature-level-api-reference}

<!-- Source EN PDF p.184; unit 2199 -->

9.3.3.1  rk_aiq_uapi2_setDrcGain

<!-- Source EN PDF p.184; unit 2200 -->

【説明】

<!-- Source EN PDF p.184; unit 2201 -->

DrcGain カーブ関連のパラメータを素早く設定します。

<!-- Source EN PDF p.184; unit 2202 -->

【文法】

<!-- Source EN PDF p.184; unit 2203 -->

```text
 XCamReturn rk_aiq_uapi2_setDrcGain(const rk_aiq_sys_ctx_t* ctx, float Gain, float
 Alpha, float Clip);
```

今回は、API のモードは DRC_OPMODE_DRC_GAIN で、インターフェイスを呼び出した後、インターフェイスパラメータは stDrcGain に保存されます。DrcGain 曲線を構成する 3 つのパラメーターは stDrcGain で決定され、DRC モジュールの他のパラメーターは json ファイル内の DRC モジュールのパラメーターによって依然として決定されます。

<!-- Source EN PDF p.184; unit 2204 -->

【パラメータ】

<!-- Source EN PDF p.185; unit 2205 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| ゲイン | 利益価値の範囲: [1,8] | 入力 |
| アルファ | アルファ値範囲: [0,1] | 入力 |
| クリップ | クリップ値範囲: [0,64] | 入力 |

<!-- Source EN PDF p.185; unit 2206 -->

【戻り値】

<!-- Source EN PDF p.185; unit 2207 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.185; unit 2208 -->

【要件】

<!-- Source EN PDF p.185; unit 2209 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.185; unit 2210 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.185; unit 2211 -->

9.3.3.2  rk_aiq_uapi2_getDrcGain

<!-- Source EN PDF p.185; unit 2212 -->

【説明】

<!-- Source EN PDF p.185; unit 2213 -->

高速 DrcGain カーブに関連付けられたパラメータを取得します。

<!-- Source EN PDF p.185; unit 2214 -->

API で得られる DrcGain 曲線に関連するパラメーターは、stDrcGain のパラメーターであり、api モードが DRC_OPMODE_DRC_GAIN に設定されると、実際に使用されるパラメータは現在のパラメーターです。

<!-- Source EN PDF p.185; unit 2215 -->

【文法】

<!-- Source EN PDF p.185; unit 2216 -->

```text
 XCamReturn rk_aiq_uapi2_getDrcGain(const rk_aiq_sys_ctx_t* ctx, float Gain, float
 Alpha, float Clip);
```

<!-- Source EN PDF p.185; unit 2217 -->

【パラメータ】

<!-- Source EN PDF p.186; unit 2218 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| ゲイン | 利益価値の範囲: [1,8] | 出力 |
| アルファ | アルファ値範囲: [0,1] | 出力 |
| クリップ | クリップ値範囲: [0,64] | 出力 |

<!-- Source EN PDF p.186; unit 2219 -->

【戻り値】

<!-- Source EN PDF p.186; unit 2220 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.186; unit 2221 -->

【要件】

<!-- Source EN PDF p.186; unit 2222 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.186; unit 2223 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.186; unit 2224 -->

9.3.3.3  rk_aiq_uapi2_setDrcHiLit

<!-- Source EN PDF p.186; unit 2225 -->

【説明】

<!-- Source EN PDF p.186; unit 2226 -->

DrcHiLit パラメータを素早く設定します。

<!-- Source EN PDF p.186; unit 2227 -->

この場合、API のモードは DRC_OPMODE_HILIT で、インターフェイスを呼び出した後、インターフェイスパラメータは stHiLit に保存されます。HiLight パラメータは stHiLit で決定され、DRC モジュールの他のパラメーターは json ファイル内の DRC モジュールのパラメーターによって決定されます。

<!-- Source EN PDF p.186; unit 2228 -->

【文法】

<!-- Source EN PDF p.186; unit 2229 -->

```text
 XCamReturn rk_aiq_uapi2_setDrcHiLit(const rk_aiq_sys_ctx_t* ctx, float Strength);
```

<!-- Source EN PDF p.186; unit 2230 -->

【パラメータ】

<!-- Source EN PDF p.186; unit 2231 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| 強さ | 強度値範囲: [0,1] | 入力 |

<!-- Source EN PDF p.186; unit 2232 -->

【戻り値】

<!-- Source EN PDF p.187; unit 2233 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.187; unit 2234 -->

【要件】

<!-- Source EN PDF p.187; unit 2235 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.187; unit 2236 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.187; unit 2237 -->

9.3.3.4  rk_aiq_uapi2_getDrcHiLit

<!-- Source EN PDF p.187; unit 2238 -->

【説明】

<!-- Source EN PDF p.187; unit 2239 -->

迅速な DrcHiLit に関連するパラメータを取得します。

<!-- Source EN PDF p.187; unit 2240 -->

API で得られる DrcHiLit パラメータは、stHiLit のパラメーターであり、API モードが DRC_OPMODE_HILIT に設定されると、現在使用中のパラメータは実際に使用されるパラメータです。

<!-- Source EN PDF p.187; unit 2241 -->

【文法】

<!-- Source EN PDF p.187; unit 2242 -->

```text
 XCamReturn rk_aiq_uapi2_getDrcHiLit(const rk_aiq_sys_ctx_t* ctx, float Strength);
```

<!-- Source EN PDF p.187; unit 2243 -->

【パラメータ】

<!-- Source EN PDF p.187; unit 2244 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| 強さ | 強度値範囲: [0,1] | 出力 |

<!-- Source EN PDF p.187; unit 2245 -->

【戻り値】

<!-- Source EN PDF p.187; unit 2246 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.187; unit 2247 -->

【要件】

<!-- Source EN PDF p.187; unit 2248 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.187; unit 2249 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.187; unit 2250 -->

9.3.3.5  rk_aiq_uapi2_setDrcLocalData

<!-- Source EN PDF p.187; unit 2251 -->

【説明】

<!-- Source EN PDF p.187; unit 2252 -->

DrcLocalData パラメータをすばやく設定します。

<!-- Source EN PDF p.188; unit 2253 -->

この場合、API のモードは DRC_OPMODE_LOCAL_TMO で、API を呼び出すと、インターフェイスパラメータは stLocalDataV30 に保存されます。ローカルデータパラメータは stLocalDataV30 で決定され、DRC モジュールの他のパラメーターは json ファイル内の DRC モジュールのパラメーターによって決定されます。

<!-- Source EN PDF p.188; unit 2254 -->

【文法】

<!-- Source EN PDF p.188; unit 2255 -->

```text
 XCamReturn rk_aiq_uapi2_setDrcLocalData(const rk_aiq_sys_ctx_t* ctx, float
 LocalWeit, float GlobalContrast, float LoLitContrast，int LocalAutoEnable, float
 LocalAutoWeit);
```

<!-- Source EN PDF p.188; unit 2256 -->

【パラメータ】

<!-- Source EN PDF p.188; unit 2257 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| ローカルウェイト | LocalWeit 値範囲: [0,1] | 入力 |
| グローバルコントラスト | GlobalContrast 値範囲: [0,1] | 入力 |
| LoLitコントラスト | LoLitContrast 値範囲: [0,1] | 入力 |
| LocalAutoEnable | 自動ローカルスイッチ値範囲: [0,1] | 入力 |
| LocalAutoWeit | 自動ローカルウェイト値範囲: [0,1] | 入力 |

<!-- Source EN PDF p.188; unit 2258 -->

【戻り値】

<!-- Source EN PDF p.188; unit 2259 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.188; unit 2260 -->

【要件】

<!-- Source EN PDF p.188; unit 2261 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.188; unit 2262 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.188; unit 2263 -->

9.3.3.6  rk_aiq_uapi2_getDrcLocalData

<!-- Source EN PDF p.188; unit 2264 -->

【説明】

<!-- Source EN PDF p.188; unit 2265 -->

DrcLocalDataに関するパラメータを取得します。

<!-- Source EN PDF p.188; unit 2266 -->

API で得られる localData パラメータは stLocalDataV30 のパラメーターで、API モードが DRC_OPMODE_LOCAL_TMO に設定される場合にのみ使用されます。

<!-- Source EN PDF p.189; unit 2267 -->

【文法】

<!-- Source EN PDF p.189; unit 2268 -->

```text
 XCamReturn rk_aiq_uapi2_getDrcLocalData(const rk_aiq_sys_ctx_t* ctx, float*
 LocalWeit, float* GlobalContrast, float* LoLitContrast，int* LocalAutoEnable,
 float* LocalAutoWeit);
```

<!-- Source EN PDF p.189; unit 2269 -->

【パラメータ】

<!-- Source EN PDF p.189; unit 2270 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| ローカルウェイト | LocalWeit 値範囲: [0,1] | 出力 |
| グローバルコントラスト | GlobalContrast 値範囲: [0,1] | 出力 |
| LoLitコントラスト | LoLitContrast 値範囲: [0,1] | 出力 |
| ocalAutoEnable | 自動ローカルスイッチ値範囲: [0,1] | 出力 |
| LocalAutoWeit | 自動ローカルウェイト値範囲: [0,1] | 出力 |

<!-- Source EN PDF p.189; unit 2271 -->

【戻り値】

<!-- Source EN PDF p.189; unit 2272 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.189; unit 2273 -->

【要件】

<!-- Source EN PDF p.189; unit 2274 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.189; unit 2275 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.189; unit 2276 -->

#### 9.3.4 モジュールレベルの API リファレンス {#934--module-level-api-reference}

<!-- Source EN PDF p.189; unit 2277 -->

9.3.4.1  rk_aiq_user_api2_adrc_SetAttrib

<!-- Source EN PDF p.189; unit 2278 -->

【説明】 DRCソフトウェアのプロパティを設定します。

<!-- Source EN PDF p.189; unit 2279 -->

【文法】

<!-- Source EN PDF p.189; unit 2280 -->

```text
 XCamReturn
 rk_aiq_user_api2_adrc_SetAttrib(RkAiqAlgoContext* ctx,
                            drc_attrib_t attr);
```

<!-- Source EN PDF p.190; unit 2281 -->

【パラメータ】

<!-- Source EN PDF p.190; unit 2282 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| 属性 | DRC ソフトウェアのプロパティ構造 | 入力 |

<!-- Source EN PDF p.190; unit 2283 -->

【戻り値】

<!-- Source EN PDF p.190; unit 2284 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.190; unit 2285 -->

【要件】

<!-- Source EN PDF p.190; unit 2286 -->

ヘッダファイル: rk_aiq_user_api2_adrc.h

<!-- Source EN PDF p.190; unit 2287 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.190; unit 2288 -->

【説明】

<!-- Source EN PDF p.190; unit 2289 -->

9.3.4.2  rk_aiq_user_api2_adrc_GetAttrib

<!-- Source EN PDF p.190; unit 2290 -->

【説明】 DRCソフトウェアのプロパティを取得します。

<!-- Source EN PDF p.190; unit 2291 -->

【文法】

<!-- Source EN PDF p.190; unit 2292 -->

```text
 XCamReturn
 rk_aiq_user_api2_adrc_GetAttrib(RkAiqAlgoContext* ctx,
                            drc_attrib_t* attr);
```

<!-- Source EN PDF p.190; unit 2293 -->

【パラメータ】

<!-- Source EN PDF p.190; unit 2294 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| 属性 | DRC ソフトウェアのプロパティ構造 | 出力 |

<!-- Source EN PDF p.190; unit 2295 -->

【戻り値】

<!-- Source EN PDF p.190; unit 2296 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.190; unit 2297 -->

【要件】

<!-- Source EN PDF p.190; unit 2298 -->

ヘッダファイル: rk_aiq_user_api2_adrc.h

<!-- Source EN PDF p.191; unit 2299 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.191; unit 2300 -->

【説明】

<!-- Source EN PDF p.191; unit 2301 -->

#### 9.3.5 モジュールレベルの API データ型 {#935--module-level-api-data-types}

<!-- Source EN PDF p.191; unit 2302 -->

9.3.5.1  AdrcVersion_t

<!-- Source EN PDF p.191; unit 2303 -->

【説明】 DRCバージョン属性を定義します。

<!-- Source EN PDF p.191; unit 2304 -->

【定義】

<!-- Source EN PDF p.191; unit 2305 -->

```text
 typedef enum AdrcVersion_e {
     ADRC_VERSION_356X = 0,
     ADRC_VERSION_3588 = 1,
     ADRC_VERSION_MAX
 } AdrcVersion_t;
```

<!-- Source EN PDF p.191; unit 2306 -->

【メンバー】

<!-- Source EN PDF p.191; unit 2307 -->

| メンバー名 | 説明 |
|---|---|
| ADRC_VERSION_356X | RK356x |
| ADRC_VERSION_3588 | RK3588 |
| ADRC_VERSION_MAX | 最大バージョンモード |

<!-- Source EN PDF p.191; unit 2308 -->

9.3.5.2  drc_OpMode_t

<!-- Source EN PDF p.191; unit 2309 -->

【説明】 DRC動作モードを定義します。

<!-- Source EN PDF p.191; unit 2310 -->

【定義】

<!-- Source EN PDF p.191; unit 2311 -->

```text
 typedef enum drc_OpMode_e {
     DRC_OPMODE_API_OFF   = 0,
     DRC_OPMODE_MANU      = 1,
     DRC_OPMODE_DRC_GAIN  = 2,
     DRC_OPMODE_HILIT     = 3,
     DRC_OPMODE_LOCAL_TMO = 4,
 } drc_OpMode_t;
```

<!-- Source EN PDF p.191; unit 2312 -->

【メンバー】

<!-- Source EN PDF p.192; unit 2313 -->

| メンバー名 | 説明 |
|---|---|
| DRC_OPMODE_API_OFF | 自動モードでは、Drc モジュールのすべてのパラメーターはjsonで決定されます |
| DRC_OPMODE_MANU | マニュアルモードでは、DrcモジュールのすべてのパラメータはstManualV30によって決定されます |
| DRC_OPMODE_DRC_GAIN | DrcGain モードでは、DrcGain のいくつかのパラメータは stDrcGain で決定され、他のパラメーターは json ファイル内の関連するパラメータによって決定されます。 |
| DRC_OPMODE_HILIT | HiLitモードでは、HiLightのパラメータはstHiLitで決定され、jsonファイル内の関連するパラメータによって決定されます。 |
| DRC_OPMODE_LOCAL_TMO | LocalTMO モードでは、ローカルデータのパラメーターは stLocalDataV30 で決定され、json ファイル内の関連するパラメータによって決定されます。 |

<!-- Source EN PDF p.192; unit 2314 -->

9.3.5.3  mDrcGain_t

<!-- Source EN PDF p.192; unit 2315 -->

【説明】 手動のDrcGainパラメータプロパティを定義します

<!-- Source EN PDF p.192; unit 2316 -->

【定義】

<!-- Source EN PDF p.192; unit 2317 -->

```text
 typedef struct mDrcGain_s {
     float DrcGain;
     float Alpha;
     float Clip;
 } mDrcGain_t;
```

<!-- Source EN PDF p.192; unit 2318 -->

【メンバー】

<!-- Source EN PDF p.192; unit 2319 -->

| メンバー名 | 説明 |
|---|---|
| ドクターゲイン | 手動 DrcGain 値、値範囲 [1,8]、デフォルト値は 1、精度 0.01 |
| アルファ | 手動アルファ値、値範囲 [0,1]、デフォルト値は 0.2、精度 0.01 |
| クリップ | 手動クリップ値、値範囲 [0,64]、デフォルト値は 16、精度 0.01 |

<!-- Source EN PDF p.192; unit 2320 -->

9.3.5.4  mDrcHiLit_t

<!-- Source EN PDF p.192; unit 2321 -->

【説明】 手動のDrc HiLitパラメータプロパティを定義します。

<!-- Source EN PDF p.192; unit 2322 -->

【定義】

<!-- Source EN PDF p.193; unit 2323 -->

```text
 typedef struct mDrcHiLit_s {
     float Strength;
 } mDrcHiLit_t;
```

<!-- Source EN PDF p.193; unit 2324 -->

【メンバー】

<!-- Source EN PDF p.193; unit 2325 -->

| メンバー名 | 説明 |
|---|---|
| 強さ | 手動強度値、値範囲 [0,1]、デフォルト値は 0、精度 0.01 |

<!-- Source EN PDF p.193; unit 2326 -->

9.3.5.5  mLocalDataV21_t

<!-- Source EN PDF p.193; unit 2327 -->

【記述】 RK356x の下の DRC ローカル変数の属性を定義して下さい

<!-- Source EN PDF p.193; unit 2328 -->

【定義】

<!-- Source EN PDF p.193; unit 2329 -->

```text
 typedef struct mLocalDataV21_s {
     float LocalWeit;
     float GlobalContrast;
     float LoLitContrast;
 } mLocalDataV21_t;
```

<!-- Source EN PDF p.193; unit 2330 -->

【メンバー】

<!-- Source EN PDF p.193; unit 2331 -->

| メンバー名 | 説明 |
|---|---|
| ローカルウェイト | 手動 LocalWeit は 0,1 の範囲で値します。デフォルト値は 1 で、精度は 0.01 です。 |
| グローバルコントラスト | 手動のGlobalContrast値、値範囲は0,1で、デフォルト値は0であり、精度は0.01です。 |
| LoLitコントラスト | 手動 LoLitContrast 値が 0,1 の範囲で、デフォルト値は 0 であり、精度は 0.01 です。 |

<!-- Source EN PDF p.193; unit 2332 -->

9.3.5.6  mLocalDataV30_t

<!-- Source EN PDF p.193; unit 2333 -->

【記述】 RK356x の下の DRC ローカル変数の属性を定義して下さい

<!-- Source EN PDF p.193; unit 2334 -->

【定義】

<!-- Source EN PDF p.194; unit 2335 -->

```text
 typedef struct mLocalDataV30_s {
     float         LocalWeit;
     int           LocalAutoEnable;
     float         LocalAutoWeit;
     float         GlobalContrast;
     float         LoLitContrast;
 } mLocalDataV30_t;
```

<!-- Source EN PDF p.194; unit 2336 -->

【メンバー】

<!-- Source EN PDF p.194; unit 2337 -->

| メンバー名 | 説明 |
|---|---|
| ローカルウェイト | 手動 LocalWeit 値、値範囲 [0,1]、デフォルト値は 1、精度は 0.01。 |
| LocalAutoEnable | 自動 LocalWeit スイッチ、値の範囲 [0,1]、デフォルト値は 1、精度 1 |
| LocalAutoWeit | 自動 LocalWeit 値、値範囲 [0,1]、デフォルト値は 0.4、精度は 0.01。 |
| グローバルコントラスト | 手動 GlobalContrast 値、値範囲 [0,1]、デフォルト値は 0、精度 0.01。 |
| LoLitコントラスト | 手動 LoLitContrast 値、値範囲 [0,1]、デフォルト値は 0、精度 0.01。 |

<!-- Source EN PDF p.194; unit 2338 -->

9.3.5.7  mDrcLocalV21_t

<!-- Source EN PDF p.194; unit 2339 -->

【記述】 RK356x の下の DRC ローカル変数の属性を定義して下さい

<!-- Source EN PDF p.194; unit 2340 -->

【定義】

<!-- Source EN PDF p.194; unit 2341 -->

```text
 typedef struct mDrcLocalV21_s {
     mLocalDataV21_t LocalData;
     float           curPixWeit;
     float           preFrameWeit;
     float           Range_force_sgm;
     float           Range_sgm_cur;
     float           Range_sgm_pre;
     int             Space_sgm_cur;
     int             Space_sgm_pre;
 } mDrcLocalV21_t;
```

<!-- Source EN PDF p.194; unit 2342 -->

【メンバー】

<!-- Source EN PDF p.195; unit 2343 -->

| メンバー名 | 説明 |
|---|---|
| ローカルデータ | LocalData を手動で設定します |
| curPixWeit | 現在の点の2面重量は、値範囲は[0,1]で、デフォルト値は0.37であり、精度は0.001です。 |
| preFrameWeit | 前のフレームの両側重量は、値範囲は[0,1]で、デフォルト値は0.8で、精度は0.001です。 |
| Range_force_sgm | 両面値範囲のシグマの共和計算は、値範囲は[0,1]で、デフォルト値は0であり、精度は0.0001です。 |
| Range_sgm_cur | 前のフレームの両側にシグマの共焦点は、0.2のデフォルト値と0.0001の精度で0,1の範囲にあることができます。 |
| Range_sgm_pre | 前のフレームの両側の空中空間にあるシグマの共和は、値範囲は[0,1]で、デフォルト値は0.2で、精度は0.0001です。 |
| Space_sgm_cur | 現在のフレームの両面値範囲の共焦点は、値範囲は[0,4095]で、デフォルト値は4068であり、精度は1です。 |
| Space_sgm_pre | 前のフレームの2面値範囲シグマの共焦点は、値範囲は[0,4095]で、デフォルト値は3068であり、精度は1です。 |

<!-- Source EN PDF p.195; unit 2344 -->

9.3.5.8  mDrcLocalV30_t

<!-- Source EN PDF p.195; unit 2345 -->

【記述】 RK3588 の DRC ローカル変数属性を定義して下さい

<!-- Source EN PDF p.195; unit 2346 -->

【定義】

<!-- Source EN PDF p.195; unit 2347 -->

```text
 typedef struct mDrcLocalV30_s {
     mLocalDataV30_t LocalData;
     float           curPixWeit;
     float           preFrameWeit;
     float           Range_force_sgm;
     float           Range_sgm_cur;
     float           Range_sgm_pre;
     int             Space_sgm_cur;
     int             Space_sgm_pre;
 } mDrcLocalV30_t;
```

<!-- Source EN PDF p.195; unit 2348 -->

【メンバー】

<!-- Source EN PDF p.196; unit 2349 -->

| メンバー名 | 説明 |
|---|---|
| ローカルデータ | LocalData の手動設定 |
| curPixWeit | 現在の点の両側重量、値範囲[0,1]、デフォルト値は0.37であり、精度は0.001です。 |
| preFrameWeit | 前のフレームの両側重量、値範囲[0,1]、デフォルト値は0.8で、精度は0.001 |
| Range_force_sgm | 両側値の範囲のシグマ、値範囲[0,1]の共焦点は、デフォルト値は0であり、精度は0.0001です。 |
| Range_sgm_cur | 前のフレームの両側型空域シグマの共焦点値が[0,1]、デフォルト値は0.2で、精度は0.0001 |
| Range_sgm_pre | 前のフレームの両側型空域シグマの共焦点値が[0,1]、デフォルト値は0.2で、精度は0.0001 |
| Space_sgm_cur | 値範囲の両辺の相続値が現在のフレームのシグマ、値範囲[0,4095]、デフォルト値は4068であり、精度は1です |
| Space_sgm_pre | 前の2面値範囲のシグマの共和計算、値範囲[0,4095]、デフォルト値は3068であり、精度は1 |

<!-- Source EN PDF p.196; unit 2350 -->

9.3.5.9  CompressMode_t

<!-- Source EN PDF p.196; unit 2351 -->

【説明】 マニュアルモード、DrcCompress カーブ動作モードを定義します。

<!-- Source EN PDF p.196; unit 2352 -->

【定義】

<!-- Source EN PDF p.196; unit 2353 -->

```text
 typedef enum CompressMode_s {
     COMPRESS_AUTO   = 0,
     COMPRESS_MANUAL = 1,
 } CompressMode_t;
```

<!-- Source EN PDF p.196; unit 2354 -->

【メンバー】

<!-- Source EN PDF p.196; unit 2355 -->

| メンバー名 | 説明 |
|---|---|
| COMPRESS_AUTO | マニュアルモード、コンプレスカーブ自動モード |
| COMPRESS_MANUAL | マニュアルモード、コンプレスカーブマニュアルモード |

<!-- Source EN PDF p.196; unit 2356 -->

9.3.5.10  mDrcCompress_t

<!-- Source EN PDF p.196; unit 2357 -->

【説明】 手動DrcCompressパラメータプロパティを定義します。

<!-- Source EN PDF p.196; unit 2358 -->

【定義】

<!-- Source EN PDF p.197; unit 2359 -->

```text
 typedef struct mDrcCompress_s {
     CompressMode_t Mode;
     uint16_t       Manual_curve[17];
 } mDrcCompress_t;
```

<!-- Source EN PDF p.197; unit 2360 -->

【メンバー】

<!-- Source EN PDF p.197; unit 2361 -->

| メンバー名 | 説明 |
|---|---|
| モード | スイッチ機能 |
| Manual_curve | マニュアルモードでは、マニュアルコンプレスカーブ |

<!-- Source EN PDF p.197; unit 2362 -->

9.3.5.11  mdrcAttr_V21_t

<!-- Source EN PDF p.197; unit 2363 -->

【説明】RK356xチップのマニュアルDRCプロパティを定義する

<!-- Source EN PDF p.197; unit 2364 -->

【定義】

<!-- Source EN PDF p.197; unit 2365 -->

```text
 typedef struct mdrcAttr_V21_s {
     bool           Enable;
     mDrcGain_t     DrcGain;
     mDrcHiLit_t    HiLight;
     mDrcLocalV21_t LocalSetting;
     mDrcCompress_t CompressSetting;
     int            Scale_y[ADRC_Y_NUM];
     float          Edge_Weit;
     bool           OutPutLongFrame;
     int            IIR_frame;
 } mdrcAttr_V21_t;
```

<!-- Source EN PDF p.197; unit 2366 -->

【メンバー】

<!-- Source EN PDF p.198; unit 2367 -->

| メンバー名 | 説明 |
|---|---|
| 有効にする | 手動DRCスイッチ |
| ドクターゲイン | DrcGain の手動設定 |
| ハイライト | HiLit の手動設定 |
| ローカル設定 | 手動ローカル設定 |
| 圧縮設定 | 圧縮カーブの設定 |
| Scale_y | ゲイン補正されたスケール テーブル、値範囲 [0,2048]、精度 1。 |
| Edge_Weit | エッジ応答スケール値は値範囲[0,1]で、デフォルト値は0.02で、精度は0.01です。 高コントラストエッジアーティファクトを削減するために使用される |
| 出力ロングフレーム | ロングフレームスイッチのみを出力します。0：オフ、1：オン。 |
| IIR_frame | IIRフィルタのフレーム数、値範囲[1,1000]、デフォルト値は2です。 |

<!-- Source EN PDF p.198; unit 2368 -->

9.3.5.12  mdrcAttr_V30_t

<!-- Source EN PDF p.198; unit 2369 -->

【説明】 RK3588 チップのマニュアル DRC 属性を定義する

<!-- Source EN PDF p.198; unit 2370 -->

【定義】

<!-- Source EN PDF p.198; unit 2371 -->

```text
 typedef struct mdrcAttr_V30_s {
     bool           Enable;
     mDrcGain_t     DrcGain;
     mDrcHiLit_t    HiLight;
     mDrcLocalV30_t LocalSetting;
     mDrcCompress_t CompressSetting;
     int            Scale_y[ADRC_Y_NUM];
     float          Edge_Weit;
     bool           OutPutLongFrame;
     int            IIR_frame;
 } mdrcAttr_V30_t;
```

<!-- Source EN PDF p.198; unit 2372 -->

【メンバー】

<!-- Source EN PDF p.199; unit 2373 -->

| メンバー名 | 説明 |
|---|---|
| 有効にする | 手動DRCスイッチ |
| ドクターゲイン | DrcGain の手動設定 |
| ハイライト | HiLit の手動設定 |
| ローカル設定 | 手動ローカル設定 |
| 圧縮設定 | 圧縮カーブの設定 |
| Scale_y | ゲイン補正されたスケール テーブル、値範囲 [0,2048]、精度 1。 |
| Edge_Weit | エッジ応答スケール値は値範囲[0,1]で、デフォルト値は0.02で、精度は0.01です。 高コントラストエッジアーティファクトを削減するために使用される |
| 出力ロングフレーム | ロングフレームスイッチのみを出力します。0：オフ、1：オン。 |
| IIR_frame | IIRフィルタのフレーム数、値範囲[1,1000]、デフォルト値は2です。 |

<!-- Source EN PDF p.199; unit 2374 -->

9.3.5.13  DrcInfo_t

<!-- Source EN PDF p.199; unit 2375 -->

【説明】 DRC制御パラメータのプロパティを定義します

<!-- Source EN PDF p.199; unit 2376 -->

【定義】

<!-- Source EN PDF p.199; unit 2377 -->

```text
 typedef struct DrcInfo_s {
     float EnvLv;
     float ISO;
 } DrcInfo_t;
```

<!-- Source EN PDF p.199; unit 2378 -->

【メンバー】

<!-- Source EN PDF p.199; unit 2379 -->

| メンバー名 | 説明 |
|---|---|
| 環境Lv | 現在の周囲の明るさ |
| ISO | 現在の ISO |

<!-- Source EN PDF p.199; unit 2380 -->

9.3.5.14  drcAttr_t

<!-- Source EN PDF p.199; unit 2381 -->

【説明】 DRCプロパティを定義する

<!-- Source EN PDF p.199; unit 2382 -->

【定義】

<!-- Source EN PDF p.200; unit 2383 -->

```text
 typedef struct drcAttr_s {
     rk_aiq_uapi_sync_t sync;
     AdrcVersion_t      Version;
     drc_OpMode_t       opMode;
     mdrcAttr_V21_t     stManualV21;
     mdrcAttr_V30_t     stManualV30;
     mDrcGain_t         stDrcGain;
     mDrcHiLit_t        stHiLit;
     mLocalDataV21_t    stLocalDataV21;
     mLocalDataV30_t    stLocalDataV30;
     DrcInfo_t          Info;
 } drcAttr_t;
```

<!-- Source EN PDF p.200; unit 2384 -->

【メンバー】

<!-- Source EN PDF p.200; unit 2385 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | rk_aiq_uapi_sync_tの定義については、概要/APIの説明セクションを参照してください。 |
| バージョン | バージョン情報 |
| opMode | APIパターン |
| stManualV21 | opMode が DRC_OPMODE_MANU であるとき RK356x の破片の手動 DRC 属性は効果を取ります |
| stManualV30 | RK3588は破片の手動DRC属性であり、opModeがDRC_OPMODE_MANUであるとき変数は効果を取ります |
| stDrcGain | opModeがDRC_OPMODE_DRC_GAINであるとき効果を取るDrcGainの特性 |
| stHiLit | Hillitt属性は、OptmodがDirk_Optmod_Hillitであるとき、パラメータが有効です |
| stLocalDataV21 | opMode が DRC_OPMODE_LOCAL_TMO であるとき RK356x の破片のローカル データ属性は効果を取ります |
| stLocalDataV30 | opMode が DRC_OPMODE_LOCAL_TMO に設定されたときに、RK3588 チップのローカルデータ属性が有効になります |
| 情報 | 制御パラメータ情報 |

<!-- Source EN PDF p.200; unit 2386 -->

### 9.4 ノイズ除去 {#94---noise-removal}

<!-- Source EN PDF p.200; unit 2387 -->

#### 9.4.1 機能の説明 {#941--description-of-the-feature}

<!-- Source EN PDF p.200; unit 2388 -->

画像ノイズとは、画像データ内に存在する不要な干渉情報を指します。画像のノイズ除去は、デジタル画像のノイズを低減するプロセスです。

<!-- Source EN PDF p.201; unit 2389 -->

#### 9.4.2 機能レベルの API リファレンス {#942--functional-level-api-reference}

<!-- Source EN PDF p.201; unit 2390 -->

9.4.2.1  rk_aiq_uapi2_setNRMode

<!-- Source EN PDF p.201; unit 2391 -->

【説明】 ノイズ除去モードを設定します。

<!-- Source EN PDF p.201; unit 2392 -->

【文法】

<!-- Source EN PDF p.201; unit 2393 -->

```text
 XCamReturn rk_aiq_uapi2_setNRMode(const rk_aiq_sys_ctx_t* ctx, opMode_t mode);
```

<!-- Source EN PDF p.201; unit 2394 -->

【パラメータ】

<!-- Source EN PDF p.201; unit 2395 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| モード | 作業モード | 入力 |

<!-- Source EN PDF p.201; unit 2396 -->

【戻り値】

<!-- Source EN PDF p.201; unit 2397 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.201; unit 2398 -->

【要件】

<!-- Source EN PDF p.201; unit 2399 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.201; unit 2400 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.201; unit 2401 -->

9.4.2.2  rk_aiq_uapi2_getNRMode

<!-- Source EN PDF p.201; unit 2402 -->

【説明】 現在のノイズ除去モードを取得します。

<!-- Source EN PDF p.201; unit 2403 -->

【文法】

<!-- Source EN PDF p.201; unit 2404 -->

```text
 XCamReturn rk_aiq_uapi2_getNRMode(const rk_aiq_sys_ctx_t* ctx, opMode_t* mode);
```

<!-- Source EN PDF p.201; unit 2405 -->

【パラメータ】

<!-- Source EN PDF p.201; unit 2406 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| モード | 作業モード | 出力 |

<!-- Source EN PDF p.201; unit 2407 -->

【戻り値】

<!-- Source EN PDF p.202; unit 2408 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.202; unit 2409 -->

【要件】

<!-- Source EN PDF p.202; unit 2410 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.202; unit 2411 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.202; unit 2412 -->

9.4.2.3  rk_aiq_uapi2_setANRStrth

<!-- Source EN PDF p.202; unit 2413 -->

【説明】 通常のノイズ除去強度を設定します。

<!-- Source EN PDF p.202; unit 2414 -->

【文法】

<!-- Source EN PDF p.202; unit 2415 -->

```text
 XCamReturn rk_aiq_uapi2_setANRStrth(const rk_aiq_sys_ctx_t* ctx, unsigned int
 level);
```

<!-- Source EN PDF p.202; unit 2416 -->

【パラメータ】

<!-- Source EN PDF p.202; unit 2417 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| レベル | ノイズ除去強度、値範囲 0.0 ～ 100.0、デフォルト値 50。 | 入力 |

<!-- Source EN PDF p.202; unit 2418 -->

【戻り値】

<!-- Source EN PDF p.202; unit 2419 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.202; unit 2420 -->

【要件】

<!-- Source EN PDF p.202; unit 2421 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.202; unit 2422 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.202; unit 2423 -->

9.4.2.4  rk_aiq_uapi2_getANRStrth

<!-- Source EN PDF p.202; unit 2424 -->

【説明】 通常のノイズ除去強度を取得します。

<!-- Source EN PDF p.202; unit 2425 -->

【文法】

<!-- Source EN PDF p.202; unit 2426 -->

```text
 XCamReturn rk_aiq_uapi2_getANRStrth(const rk_aiq_sys_ctx_t* ctx, unsigned int*
 level);
```

<!-- Source EN PDF p.202; unit 2427 -->

【パラメータ】

<!-- Source EN PDF p.203; unit 2428 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| レベル | ノイズ除去強度、値範囲 0.0 ～ 100.0、デフォルト値 50。 | 出力 |

<!-- Source EN PDF p.203; unit 2429 -->

【戻り値】

<!-- Source EN PDF p.203; unit 2430 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.203; unit 2431 -->

【要件】

<!-- Source EN PDF p.203; unit 2432 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.203; unit 2433 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.203; unit 2434 -->

9.4.2.5  rk_aiq_uapi2_setMSpaNRStrth

<!-- Source EN PDF p.203; unit 2435 -->

【説明】 空域ノイズ除去強度を設定します。

<!-- Source EN PDF p.203; unit 2436 -->

【文法】

<!-- Source EN PDF p.203; unit 2437 -->

```text
 XCamReturn rk_aiq_uapi2_setMSpaNRStrth(const rk_aiq_sys_ctx_t* ctx, bool on,
 unsigned int level);
```

<!-- Source EN PDF p.203; unit 2438 -->

【パラメータ】

<!-- Source EN PDF p.203; unit 2439 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| に | スイッチ | 入力 |
| レベル | ノイズ除去強度、値範囲 0.0 ～ 100.0、デフォルト値 50。 | 入力 |

<!-- Source EN PDF p.203; unit 2440 -->

【戻り値】

<!-- Source EN PDF p.203; unit 2441 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.203; unit 2442 -->

【要件】

<!-- Source EN PDF p.203; unit 2443 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.203; unit 2444 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.204; unit 2445 -->

9.4.2.6  rk_aiq_uapi2_getMSpaNRStrth

<!-- Source EN PDF p.204; unit 2446 -->

【説明】 空域のノイズ除去強度を取得します。

<!-- Source EN PDF p.204; unit 2447 -->

【文法】

<!-- Source EN PDF p.204; unit 2448 -->

```text
 XCamReturn rk_aiq_uapi2_getMSpaNRStrth(const rk_aiq_sys_ctx_t* ctx, bool *on,
 unsigned int *level);
```

<!-- Source EN PDF p.204; unit 2449 -->

【パラメータ】

<!-- Source EN PDF p.204; unit 2450 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| に | スイッチ | 出力 |
| レベル | ノイズ除去強度、値範囲 0.0 ～ 100.0、デフォルト値 50。 | 出力 |

<!-- Source EN PDF p.204; unit 2451 -->

【戻り値】

<!-- Source EN PDF p.204; unit 2452 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.204; unit 2453 -->

【要件】

<!-- Source EN PDF p.204; unit 2454 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.204; unit 2455 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.204; unit 2456 -->

9.4.2.7  rk_aiq_uapi2_setMTNRStrth

<!-- Source EN PDF p.204; unit 2457 -->

【説明】 時間領域のノイズ除去強度を設定します。

<!-- Source EN PDF p.204; unit 2458 -->

【文法】

<!-- Source EN PDF p.204; unit 2459 -->

```text
 XCamReturn rk_aiq_uapi2_setMTNRStrth(const rk_aiq_sys_ctx_t* ctx, bool on,
 unsigned int level);
```

<!-- Source EN PDF p.204; unit 2460 -->

【パラメータ】

<!-- Source EN PDF p.204; unit 2461 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| に | スイッチ | 入力 |
| レベル | ノイズ除去強度、値範囲 0.0 ～ 100.0、デフォルト値 50。 | 入力 |

<!-- Source EN PDF p.204; unit 2462 -->

【戻り値】

<!-- Source EN PDF p.205; unit 2463 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.205; unit 2464 -->

【要件】

<!-- Source EN PDF p.205; unit 2465 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.205; unit 2466 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.205; unit 2467 -->

9.4.2.8  rk_aiq_uapi2_getMTNRStrth

<!-- Source EN PDF p.205; unit 2468 -->

【説明】 時間領域のノイズ除去強度を取得します。

<!-- Source EN PDF p.205; unit 2469 -->

【文法】

<!-- Source EN PDF p.205; unit 2470 -->

```text
 XCamReturn rk_aiq_uapi2_getMTNRStrth(const rk_aiq_sys_ctx_t* ctx, bool *on，
 unsigned int *level);
```

<!-- Source EN PDF p.205; unit 2471 -->

【パラメータ】

<!-- Source EN PDF p.205; unit 2472 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| に | スイッチ | 出力 |
| レベル | ノイズ除去強度、値範囲 0.0 ～ 100.0、デフォルト値 50。 | 出力 |

<!-- Source EN PDF p.205; unit 2473 -->

【戻り値】

<!-- Source EN PDF p.205; unit 2474 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.205; unit 2475 -->

【要件】

<!-- Source EN PDF p.205; unit 2476 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.205; unit 2477 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.206; unit 2478 -->

#### 9.4.3 モジュールレベルの API リファレンス {#943--module-level-api-reference}

<!-- Source EN PDF p.206; unit 2479 -->

9.4.3.1  rk_aiq_user_api2_abayer2dnrV2_SetAttrib

<!-- Source EN PDF p.206; unit 2480 -->

【説明】 ノイズ除去アルゴリズムのプロパティを設定します。

<!-- Source EN PDF p.206; unit 2481 -->

【文法】

<!-- Source EN PDF p.206; unit 2482 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayer2dnrV2_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayer2dnr_attrib_v2_t* attr);
```

<!-- Source EN PDF p.206; unit 2483 -->

【パラメータ】

<!-- Source EN PDF p.206; unit 2484 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ノイズ除去のためのパラメータのプロパティ | 入力 |

<!-- Source EN PDF p.206; unit 2485 -->

【戻り値】

<!-- Source EN PDF p.206; unit 2486 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.206; unit 2487 -->

【要件】

<!-- Source EN PDF p.206; unit 2488 -->

ヘッダファイル: rk_aiq_user_api2_abayer2dnr_v2.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.206; unit 2489 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.206; unit 2490 -->

9.4.3.2  rk_aiq_user_api2_abayer2dnrV2_GetAttrib

<!-- Source EN PDF p.206; unit 2491 -->

【説明】 ノイズ除去アルゴリズムのプロパティを取得します。

<!-- Source EN PDF p.206; unit 2492 -->

【文法】

<!-- Source EN PDF p.206; unit 2493 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayer2dnrV2_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayer2dnr_attrib_v2_t* attr);
```

<!-- Source EN PDF p.206; unit 2494 -->

【パラメータ】

<!-- Source EN PDF p.207; unit 2495 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ノイズ除去のためのパラメータのプロパティ | 入力 |

<!-- Source EN PDF p.207; unit 2496 -->

【戻り値】

<!-- Source EN PDF p.207; unit 2497 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.207; unit 2498 -->

【要件】

<!-- Source EN PDF p.207; unit 2499 -->

ヘッダファイル: rk_aiq_user_api2_abayer2dnr_v2.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.207; unit 2500 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.207; unit 2501 -->

9.4.3.3  rk_aiq_user_api2_abayer2dnrV2_SetStrength

<!-- Source EN PDF p.207; unit 2502 -->

【説明】 ノイズ除去力を設定します。

<!-- Source EN PDF p.207; unit 2503 -->

【文法】

<!-- Source EN PDF p.207; unit 2504 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayer2dnrV2_SetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayer2dnr_strength_v2_t *pStrength)
```

<!-- Source EN PDF p.207; unit 2505 -->

【パラメータ】

<!-- Source EN PDF p.207; unit 2506 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| pStrength | 減衰強度に関連する構造物については、構造中のパーセント値範囲は0.0-1.0です。 | 入力 |

<!-- Source EN PDF p.207; unit 2507 -->

【戻り値】

<!-- Source EN PDF p.207; unit 2508 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.207; unit 2509 -->

【要件】

<!-- Source EN PDF p.208; unit 2510 -->

ヘッダファイル: rk_aiq_user_api2_abayer2dnr_v2.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.208; unit 2511 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.208; unit 2512 -->

9.4.3.4  rk_aiq_user_api2_abayer2dnrV2_GetStrength

<!-- Source EN PDF p.208; unit 2513 -->

【説明】 ノイズ除去パワーを手に入れましょう。

<!-- Source EN PDF p.208; unit 2514 -->

【文法】

<!-- Source EN PDF p.208; unit 2515 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayer2dnrV2_GetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayer2dnr_strength_v2_t *pStrength);
```

<!-- Source EN PDF p.208; unit 2516 -->

【パラメータ】

<!-- Source EN PDF p.208; unit 2517 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| pPercnt | 強度構造ポインターを脱ノさせることで、構造のパーセンテージ値範囲は0.0-1.0 | 入力 |

<!-- Source EN PDF p.208; unit 2518 -->

【戻り値】

<!-- Source EN PDF p.208; unit 2519 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.208; unit 2520 -->

【要件】

<!-- Source EN PDF p.208; unit 2521 -->

ヘッダファイル: rk_aiq_user_api2_abayer2dnr_v2.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.208; unit 2522 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.208; unit 2523 -->

9.4.3.5  rk_aiq_user_api2_abayertnrV2_SetAttrib

<!-- Source EN PDF p.208; unit 2524 -->

【説明】 ノイズ除去アルゴリズムのプロパティを設定します。

<!-- Source EN PDF p.208; unit 2525 -->

【文法】

<!-- Source EN PDF p.208; unit 2526 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayertnrV2_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayertnr_attrib_v2_t* attr);
```

<!-- Source EN PDF p.208; unit 2527 -->

【パラメータ】

<!-- Source EN PDF p.209; unit 2528 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ノイズ除去のためのパラメータのプロパティ | 入力 |

<!-- Source EN PDF p.209; unit 2529 -->

【戻り値】

<!-- Source EN PDF p.209; unit 2530 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.209; unit 2531 -->

【要件】

<!-- Source EN PDF p.209; unit 2532 -->

ヘッダファイル: rk_aiq_user_api2_abayertnr_v2.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.209; unit 2533 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.209; unit 2534 -->

9.4.3.6  rk_aiq_user_api2_abayertnrV2_GetAttrib

<!-- Source EN PDF p.209; unit 2535 -->

【説明】 ノイズ除去アルゴリズムのプロパティを取得します。

<!-- Source EN PDF p.209; unit 2536 -->

【文法】

<!-- Source EN PDF p.209; unit 2537 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayertnrV2_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayertnr_attrib_v2_t* attr);
```

<!-- Source EN PDF p.209; unit 2538 -->

【パラメータ】

<!-- Source EN PDF p.209; unit 2539 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ノイズ除去のためのパラメータのプロパティ | 入力 |

<!-- Source EN PDF p.209; unit 2540 -->

【戻り値】

<!-- Source EN PDF p.209; unit 2541 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.209; unit 2542 -->

【要件】

<!-- Source EN PDF p.209; unit 2543 -->

ヘッダファイル: rk_aiq_user_api2_abayertnr_v2.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.209; unit 2544 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.210; unit 2545 -->

9.4.3.7  rk_aiq_user_api2_abayertnrV2_SetStrength

<!-- Source EN PDF p.210; unit 2546 -->

【説明】 ノイズ除去力を設定します。

<!-- Source EN PDF p.210; unit 2547 -->

【文法】

<!-- Source EN PDF p.210; unit 2548 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayertnrV2_SetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayertnr_strength_v2_t *pStrength);
```

<!-- Source EN PDF p.210; unit 2549 -->

【パラメータ】

<!-- Source EN PDF p.210; unit 2550 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| pStrength | 強度構造ポインターを脱ノさせることで、構造のパーセンテージ値範囲は0.0-1.0 | 入力 |

<!-- Source EN PDF p.210; unit 2551 -->

【戻り値】

<!-- Source EN PDF p.210; unit 2552 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.210; unit 2553 -->

【要件】

<!-- Source EN PDF p.210; unit 2554 -->

ヘッダファイル: rk_aiq_user_api2_abayertnr_v2.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.210; unit 2555 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.210; unit 2556 -->

9.4.3.8  rk_aiq_user_api2_abayertnrV2_GetStrength

<!-- Source EN PDF p.210; unit 2557 -->

【説明】 ノイズ除去パワーを手に入れましょう。

<!-- Source EN PDF p.210; unit 2558 -->

【文法】

<!-- Source EN PDF p.210; unit 2559 -->

```text
 XCamReturn
 rk_aiq_user_api2_abayertnrV2_GetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_bayertnr_strength_v2_t *pStrength);
```

<!-- Source EN PDF p.210; unit 2560 -->

【パラメータ】

<!-- Source EN PDF p.211; unit 2561 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| pStrength | 強度構造ポインターを脱ノさせることで、構造のパーセンテージ値範囲は0.0-1.0 | 入力 |

<!-- Source EN PDF p.211; unit 2562 -->

【戻り値】

<!-- Source EN PDF p.211; unit 2563 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.211; unit 2564 -->

【要件】

<!-- Source EN PDF p.211; unit 2565 -->

ヘッダファイル: rk_aiq_user_api2_abayertnr_v2.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.211; unit 2566 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.211; unit 2567 -->

9.4.3.9  rk_aiq_user_api2_aynrV3_SetAttrib

<!-- Source EN PDF p.211; unit 2568 -->

【説明】 ノイズ除去アルゴリズムのプロパティを設定します。

<!-- Source EN PDF p.211; unit 2569 -->

【文法】

<!-- Source EN PDF p.211; unit 2570 -->

```text
 XCamReturn
 rk_aiq_user_api2_aynrV3_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ynr_attrib_v3_t* attr);
```

<!-- Source EN PDF p.211; unit 2571 -->

【パラメータ】

<!-- Source EN PDF p.211; unit 2572 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ノイズ除去のためのパラメータのプロパティ | 入力 |

<!-- Source EN PDF p.211; unit 2573 -->

【戻り値】

<!-- Source EN PDF p.211; unit 2574 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.211; unit 2575 -->

【要件】

<!-- Source EN PDF p.211; unit 2576 -->

ヘッダファイル: rk_aiq_user_api2_aynr_v3.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.212; unit 2577 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.212; unit 2578 -->

9.4.3.10  rk_aiq_user_api2_aynrV3_GetAttrib

<!-- Source EN PDF p.212; unit 2579 -->

【説明】 ノイズ除去アルゴリズムのプロパティを取得します。

<!-- Source EN PDF p.212; unit 2580 -->

【文法】

<!-- Source EN PDF p.212; unit 2581 -->

```text
 XCamReturn
 rk_aiq_user_api2_aynrV3_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ynr_attrib_v3_t* attr);
```

<!-- Source EN PDF p.212; unit 2582 -->

【パラメータ】

<!-- Source EN PDF p.212; unit 2583 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ノイズ除去のためのパラメータのプロパティ | 入力 |

<!-- Source EN PDF p.212; unit 2584 -->

【戻り値】

<!-- Source EN PDF p.212; unit 2585 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.212; unit 2586 -->

【要件】

<!-- Source EN PDF p.212; unit 2587 -->

ヘッダファイル: rk_aiq_user_api2_aynr_v3.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.212; unit 2588 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.212; unit 2589 -->

9.4.3.11  rk_aiq_user_api2_aynrV3_SetStrength

<!-- Source EN PDF p.212; unit 2590 -->

【説明】 ノイズ除去力を設定します。

<!-- Source EN PDF p.212; unit 2591 -->

【文法】

<!-- Source EN PDF p.212; unit 2592 -->

```text
 XCamReturn
 rk_aiq_user_api2_aynrV3_SetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ynr_strength_v3_t* pStrength);
```

<!-- Source EN PDF p.212; unit 2593 -->

【パラメータ】

<!-- Source EN PDF p.213; unit 2594 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| pStrength | 強度構造ポインターを脱ノさせることで、構造のパーセンテージ値範囲は0.0-1.0 | 入力 |

<!-- Source EN PDF p.213; unit 2595 -->

【戻り値】

<!-- Source EN PDF p.213; unit 2596 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.213; unit 2597 -->

【要件】

<!-- Source EN PDF p.213; unit 2598 -->

ヘッダファイル: rk_aiq_user_api2_aynr_v3.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.213; unit 2599 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.213; unit 2600 -->

9.4.3.12  rk_aiq_user_api2_aynrV3_GetStrength

<!-- Source EN PDF p.213; unit 2601 -->

【説明】 ノイズ除去パワーを手に入れましょう。

<!-- Source EN PDF p.213; unit 2602 -->

【文法】

<!-- Source EN PDF p.213; unit 2603 -->

```text
 XCamReturn
 rk_aiq_user_api2_aynrV3_GetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ynr_strength_v3_t* pStrength);
```

<!-- Source EN PDF p.213; unit 2604 -->

【パラメータ】

<!-- Source EN PDF p.213; unit 2605 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| pStrength | 強度構造ポインターを脱ノさせることで、構造のパーセンテージ値範囲は0.0-1.0 | 入力 |

<!-- Source EN PDF p.213; unit 2606 -->

【戻り値】

<!-- Source EN PDF p.213; unit 2607 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.213; unit 2608 -->

【要件】

<!-- Source EN PDF p.214; unit 2609 -->

ヘッダファイル: rk_aiq_user_api2_aynr_v3.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.214; unit 2610 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.214; unit 2611 -->

9.4.3.13  rk_aiq_user_api2_acnrV2_SetAttrib

<!-- Source EN PDF p.214; unit 2612 -->

【説明】 ノイズ除去アルゴリズムのプロパティを設定します。

<!-- Source EN PDF p.214; unit 2613 -->

【文法】

<!-- Source EN PDF p.214; unit 2614 -->

```text
 XCamReturn
 rk_aiq_user_api2_acnrV2_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_cnr_attrib_v2_t* attr);
```

<!-- Source EN PDF p.214; unit 2615 -->

【パラメータ】

<!-- Source EN PDF p.214; unit 2616 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ノイズ除去のためのパラメータのプロパティ | 入力 |

<!-- Source EN PDF p.214; unit 2617 -->

【戻り値】

<!-- Source EN PDF p.214; unit 2618 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.214; unit 2619 -->

【要件】

<!-- Source EN PDF p.214; unit 2620 -->

ヘッダファイル: rk_aiq_user_api2_acnr_v2.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.214; unit 2621 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.214; unit 2622 -->

9.4.3.14  rk_aiq_user_api2_acnrV2_GetAttrib

<!-- Source EN PDF p.214; unit 2623 -->

【説明】 ノイズ除去アルゴリズムのプロパティを取得します。

<!-- Source EN PDF p.214; unit 2624 -->

【文法】

<!-- Source EN PDF p.214; unit 2625 -->

```text
 XCamReturn
 rk_aiq_user_api2_acnrV2_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_cnr_attrib_v2_t* attr);
```

<!-- Source EN PDF p.214; unit 2626 -->

【パラメータ】

<!-- Source EN PDF p.215; unit 2627 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ノイズ除去のためのパラメータのプロパティ | 入力 |

<!-- Source EN PDF p.215; unit 2628 -->

【戻り値】

<!-- Source EN PDF p.215; unit 2629 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.215; unit 2630 -->

【要件】

<!-- Source EN PDF p.215; unit 2631 -->

ヘッダファイル: rk_aiq_user_api2_acnr_v2.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.215; unit 2632 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.215; unit 2633 -->

9.4.3.15  rk_aiq_user_api2_acnrV2_SetStrength

<!-- Source EN PDF p.215; unit 2634 -->

【説明】 ノイズ除去力を設定します。

<!-- Source EN PDF p.215; unit 2635 -->

【文法】

<!-- Source EN PDF p.215; unit 2636 -->

```text
 XCamReturn
 rk_aiq_user_api2_acnrV2_SetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_cnr_strength_v2_t *pStrength);
```

<!-- Source EN PDF p.215; unit 2637 -->

【パラメータ】

<!-- Source EN PDF p.215; unit 2638 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| pStrength | 強度構造ポインターを脱ノさせることで、構造のパーセンテージ値範囲は0.0-1.0 | 入力 |

<!-- Source EN PDF p.215; unit 2639 -->

【戻り値】

<!-- Source EN PDF p.215; unit 2640 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.215; unit 2641 -->

【要件】

<!-- Source EN PDF p.215; unit 2642 -->

ヘッダファイル: rk_aiq_user_api2_acnr_v2.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.216; unit 2643 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.216; unit 2644 -->

9.4.3.16  rk_aiq_user_api2_acnrV2_GetStrength

<!-- Source EN PDF p.216; unit 2645 -->

【説明】 ノイズ除去パワーを手に入れましょう。

<!-- Source EN PDF p.216; unit 2646 -->

【文法】

<!-- Source EN PDF p.216; unit 2647 -->

```text
 XCamReturn
 rk_aiq_user_api2_acnrV2_GetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_cnr_strength_v2_t *pStrength);
```

<!-- Source EN PDF p.216; unit 2648 -->

【パラメータ】

<!-- Source EN PDF p.216; unit 2649 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| pStrength | 強度構造ポインターを脱ノさせることで、構造のパーセンテージ値範囲は0.0-1.0 | 入力 |

<!-- Source EN PDF p.216; unit 2650 -->

【戻り値】

<!-- Source EN PDF p.216; unit 2651 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.216; unit 2652 -->

【要件】

<!-- Source EN PDF p.216; unit 2653 -->

ヘッダファイル: rk_aiq_user_api2_acnr_v2.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.216; unit 2654 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.216; unit 2655 -->

#### 9.4.4 モジュールレベルの API データ型 {#944--module-level-api-data-types}

<!-- Source EN PDF p.216; unit 2656 -->

9.4.4.1  rk_aiq_bayer2dnr_attrib_v2_t

<!-- Source EN PDF p.216; unit 2657 -->

【説明】 ノイズ除去モジュールのパラメータを定義します

<!-- Source EN PDF p.216; unit 2658 -->

【定義】

<!-- Source EN PDF p.217; unit 2659 -->

```text
 typedef struct rk_aiq_bayer2dnr_attrib_v2_s {
     rk_aiq_uapi_sync_t sync;
 Abayer2dnr_OPMode_V2_t eMode;
     Abayer2dnr_Auto_Attr_V2_t stAuto;
     Abayer2dnr_Manual_Attr_V2_t stManual;
 } rk_aiq_bayer2dnr_attrib_v2_t;
```

<!-- Source EN PDF p.217; unit 2660 -->

【メンバー】

<!-- Source EN PDF p.217; unit 2661 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期、非同期モードの選択については、「概要/API の説明」セクションを参照してください。 |
| eMode | Bayer2DNR ノイズ除去モジュール モード |
| stAuto | Bayer2DNR ノイズ除去モジュールの自動モードのパラメータ |
| stManual | Bayer2DNR ノイズ除去モジュールのマニュアル モードのパラメータ |

<!-- Source EN PDF p.217; unit 2662 -->

9.4.4.2  Abayer2dnr_OPMode_V2_t

<!-- Source EN PDF p.217; unit 2663 -->

【説明】 ノイズ除去モジュールのモードを定義します。

<!-- Source EN PDF p.217; unit 2664 -->

【定義】

<!-- Source EN PDF p.217; unit 2665 -->

```text
 typedef enum Abayer2dnr_OPMode_V2_e {
     ABAYER2DNR_OP_MODE_INVALID           = 0,
     ABAYER2DNR_OP_MODE_AUTO              = 1,
     ABAYER2DNR_OP_MODE_MANUAL            = 2,
     ABAYER2DNR_OP_MODE_REG_MANUAL        = 3,
     ABAYER2DNR_OP_MODE_MAX
 } Abayer2dnr_OPMode_V2_t;
```

<!-- Source EN PDF p.217; unit 2666 -->

【メンバー】

<!-- Source EN PDF p.217; unit 2667 -->

| メンバー名 | 説明 |
|---|---|
| ABAYER2DNR_OP_MODE_INVALID | Bayer ドメイン 2DNR ノイズ除去モジュール無効モード |
| ABAYER2DNR_OP_MODE_AUTO | Bayer Domain 2DNR ノイズ除去モジュール自動モード |
| ABAYER2DNR_OP_MODE_MANUAL | バイエルドメイン2DNR消毒モジュールマニュアルモードアルゴリズム設定 |
| ABAYER2DNR_OP_MODE_REG_MANUAL | バイエルドメイン2DNRデノイズモジュールは、手動モードの設定を登録します |
| ABAYER2DNR_OP_MODE_MAX | バイエルドメイン2DNRデノワーズモジュールモード最大、無効なモードです |

<!-- Source EN PDF p.218; unit 2668 -->

9.4.4.3  Abayer2dnr_Auto_Attr_V2_t

<!-- Source EN PDF p.218; unit 2669 -->

【説明】 ノイズ除去モジュールの自動プロパティを定義します。

<!-- Source EN PDF p.218; unit 2670 -->

【定義】

<!-- Source EN PDF p.218; unit 2671 -->

```text
 typedef struct Abayer2dnr_Auto_Attr_V2_s
 {
     RK_Bayer2dnr_Params_V2_t st2DParams;
     RK_Bayer2dnr_Params_V2_Select_t st2DSelect;
 } Abayer2dnr_Auto_Attr_V2_t;
```

<!-- Source EN PDF p.218; unit 2672 -->

【メンバー】

<!-- Source EN PDF p.218; unit 2673 -->

| メンバー名 | 説明 |
|---|---|
| st2DParams | Bayer2DNR モジュールの各 ISO はアルゴリズム属性パラメータに対応します |
| st2DSelect | Bayer2dnr モジュールは属性パラメータを計算します |

<!-- Source EN PDF p.218; unit 2674 -->

9.4.4.4  Abayer2dnr_Manual_Attr_V2_t

<!-- Source EN PDF p.218; unit 2675 -->

【説明】 ノイズ除去モジュールの手動プロパティを定義します。

<!-- Source EN PDF p.218; unit 2676 -->

【定義】

<!-- Source EN PDF p.218; unit 2677 -->

```text
 typedef struct Abayer2dnr_Manual_Attr_V2_s
 {
     RK_Bayer2dnr_Params_V2_Select_t st2DSelect;
     RK_Bayer2dnr_Fix_V2_t st2Dfix;
 } Abayer2dnr_Manual_Attr_V2_t;
```

<!-- Source EN PDF p.218; unit 2678 -->

【メンバー】

<!-- Source EN PDF p.218; unit 2679 -->

| メンバー名 | 説明 |
|---|---|
| st2DSelect | Bayer2DNR アルゴリズムのパラメータ値 |
| st2Dfix | 手動モードの Bayer2DNR レジスタ値 |

<!-- Source EN PDF p.218; unit 2680 -->

9.4.4.5  RK_Bayer2dnr_Params_V2_t

<!-- Source EN PDF p.218; unit 2681 -->

【説明】 ノイズ除去モジュールの自動モードと、対応する ISO アルゴリズム属性パラメータを定義します。

<!-- Source EN PDF p.218; unit 2682 -->

【定義】

<!-- Source EN PDF p.219; unit 2683 -->

```text
 typedef struct RK_Bayer2dnr_Params_V2_s
 {
     int enable;
     float iso[RK_BAYER2DNR_V2_MAX_ISO_NUM];
     int   lumapoint[16];
     int   sigma[RK_BAYER2DNR_V2_MAX_ISO_NUM][16];
     float filter_strength[RK_BAYER2DNR_V2_MAX_ISO_NUM];
     float edgesofts[RK_BAYER2DNR_V2_MAX_ISO_NUM];
     float ratio[RK_BAYER2DNR_V2_MAX_ISO_NUM];
     float weight[RK_BAYER2DNR_V2_MAX_ISO_NUM];
     int   gauss_guide[RK_BAYER2DNR_V2_MAX_ISO_NUM];
     int pix_diff[RK_BAYER2DNR_V2_MAX_ISO_NUM];
     int diff_thld[RK_BAYER2DNR_V2_MAX_ISO_NUM];
 } RK_Bayer2dnr_Params_V2_t;
```

<!-- Source EN PDF p.219; unit 2684 -->

【メンバー】

<!-- Source EN PDF p.220; unit 2685 -->

| メンバー名 | パラメータの種類 | 説明 |
|---|---|---|
| 有効にする | デバッグパラメータ | モジュールスイッチが有効になっています。 1: モジュールは、0:モジュールが閉鎖されます。 |
| ISO | デバッグパラメータ | 異なるデバッグパラメータに対応するISOギア。 現在、13ギアのみ対応 |
| ルーマポイント | 校正データ | 異なるピクセルの明るさは、異なるノイズシグマ曲線ポイントに対応しています。 16ポイント合計 |
| シグマ | 校正データ | 異なるピクセルの明るさは、異なるノイズシグマ曲線ポイントに対応しています。 16ポイント合計 |
| gauss_guide | デバッグパラメータ | ガウス操舵が有効になっているか。 1: 有効にします。 0: 休息 |
| filter_strength | デバッグパラメータ | 速度変数を消毒する。 値範囲は[0, 16]、値が高い、決定権力が大きい |
| エッジソフト | デバッグパラメータ | 空気スペースの重量に影響します。 値は1から16の範囲で、デフォルト値は1です。 |
| 比率 | デバッグパラメータ | 柔らかいしきい値の重量。 値範囲は0, 1.0です。 値が下がる、圧倒的なパワー |
| 重量 | デバッグパラメータ | フィルター出力重量が高ければ、減衰強度が大きい |
| pix_diff | デバッグパラメータ | 5x5 ウィンドウピクセル差は、両側のフィルタリングのしきい値; デフォルト設定値 0x3fff. |
| diff_thld | デバッグパラメータ | 両側のろ過のためのEuclideanの間隔を計算するための正方形の相違のしきい値は0x3ffです; |

<!-- Source EN PDF p.220; unit 2686 -->

9.4.4.6  RK_Bayer2dnr_Params_V2_Select_t

<!-- Source EN PDF p.220; unit 2687 -->

【説明】 ノイズ除去モジュールのマニュアルモードアルゴリズムプロパティを定義します。

<!-- Source EN PDF p.220; unit 2688 -->

【定義】

<!-- Source EN PDF p.220; unit 2689 -->

```text
 typedef struct RK_Bayer2dnr_Params_V2_Select_s
 {
     int enable;
     int lumapoint[16];
     int sigma[16];
     float filter_strength;
     float edgesofts;
     float ratio;
     float weight;
     int gauss_guide;
     int pix_diff;
     int diff_thld;
 } RK_Bayer2dnr_Params_V2_Select_t;
```

<!-- Source EN PDF p.221; unit 2690 -->

【メンバー】

<!-- Source EN PDF p.221; unit 2691 -->

| メンバー名 | パラメータの種類 | 説明 |
|---|---|---|
| 有効にする | デバッグパラメータ | モジュールスイッチが有効になります。 1: モジュールがオープン、0: モジュールがオフ。 |
| ルーマポイント | 校正データ | 異なるピクセルの明るさは、異なるノイズSIGMA曲線ポイントに対応しています。 16ポイントの合計。 |
| シグマ | 校正データ | 異なるピクセルの明るさは、異なるノイズSIGMA曲線ポイントに対応しています。 16ポイントの合計。 |
| gauss_guide | デバッグパラメータ | ガウスのガイダンスが有効になっているかどうか。 1: 有効にします。 0: 閉じる. |
| filter_strength | デバッグパラメータ | 力変数を消毒する。 値範囲 [0, 16] は、値が大きいほど、消毒力が大きい。 |
| エッジソフト | デバッグパラメータ | 空域の重量に影響します。値の範囲は [1, 16] で、デフォルト値は 1 です。 |
| 比率 | デバッグパラメータ | ソフトしきい値の重み。値の範囲は [0, 1.0] です。値が小さいほど、ノイズ除去力が大きくなります。 |
| 重量 | デバッグパラメータ | フィルター出力重量が高ければ、減衰強度が大きい |
| pix_diff | デバッグパラメータ | 5x5 ウィンドウピクセル差は、両側のフィルタリングのしきい値; デフォルト設定値 0x3fff. |
| diff_thld | デバッグパラメータ | 両側のろ過のためのEuclideanの間隔を計算するための正方形の相違のしきい値は0x3ffです; |

<!-- Source EN PDF p.221; unit 2692 -->

9.4.4.7  RK_Bayer2dnr_Fix_V2_t

<!-- Source EN PDF p.221; unit 2693 -->

【説明】 ノイズ除去モジュールのマニュアルモードレジスタ設定を定義します。

<!-- Source EN PDF p.221; unit 2694 -->

【定義】

<!-- Source EN PDF p.221; unit 2695 -->

```text
 typedef struct RK_Bayer2dnr_Fix_V2_s {
     //ISP_BAYNR_3A00_CTRL
     uint8_t baynr_lg2_mode;
     uint8_t baynr_gauss_en;
     uint8_t baynr_log_bypass;
     uint8_t baynr_en;
     // ISP_BAYNR_3A00_DGAIN0-2
     uint16_t baynr_dgain[3];
     // ISP_BAYNR_3A00_PIXDIFF
     uint16_t baynr_pix_diff;
     // ISP_BAYNR_3A00_THLD
     uint16_t baynr_diff_thld;
     uint16_t baynr_softthld;
     // ISP_BAYNR_3A00_W1_STRENG
     uint16_t bltflt_streng;
     uint16_t baynr_reg_w1;
     // ISP_BAYNR_3A00_SIGMAX0-15
     uint16_t sigma_x[16];
     // ISP_BAYNR_3A00_SIGMAY0-15
     uint16_t sigma_y[16];
     // ISP_BAYNR_3A00_WRIT_D
     uint16_t weit_d[3];
     uint16_t lg2_lgoff;
     uint16_t lg2_off;
     uint32_t dat_max;
 } RK_Bayer2dnr_Fix_V2_t;
 } RK_Bayer2dnr_Fix_V23_t;
```

<!-- Source EN PDF p.222; unit 2696 -->

【メンバー】

<!-- Source EN PDF p.223; unit 2697 -->

| パラメータ | ビット幅 | パラメータの説明 |
|---|---|---|
| baynr_gauss_en | 1 | Gaussian 3x3 ガイド付きフィルター スイッチ 位置を有効にします。 1: フィルターをオンにします。 0: フィルタリングをオフにします。 デフォルト値は 0 です。 |
| baynr_log_bypass | 1 | ログは、制御ビットを実行するかどうかを変換します, HDR ハードウェア内部強制シャットダウン; 1: ログ変換バイパスをオンにします, つまり、ログ変換をオフにします; 0: ログ変換バイパスを無効にします, つまり, ログ変換を有効にします; デフォルト値は 0 です; |
| baynr_en | 1 | バイエルノイズ低減スイッチはビットを有効にします。 1:騒音低減をオンにします。 0:ノイズの低減をオフにします。 デフォルトの設定値は0です。 |
| baynr_dgain | 18 | HDRモードでは、3フレームのゲインに対応するパラメータ、10ビットの小数点。 |
| baynr_pix_diff | 14 | 5x5 ウィンドウピクセル差は、両側のフィルタリングのしきい値; デフォルト設定値 0x3fff |
| baynr_diff_thld | 10 | 両側のフィルタリングのためのEuclidean距離を計算するための正方形の差は、0x3ffのデフォルトの構成値を持っています。 |
| baynr_softthld | 10 | 軟骨、より大きい値、より大きいしきい値、保持されるより多くの騒音、10ビットの非密閉、デフォルトの構成値0xa; |
| bltflt_streng | 12 | 両側フィルタリングのノイズ低減強度;小数 8ビット; デフォルト設定値 0xa3 |
| baynr_reg_w1 | 10 | 出力重量値が大きいほど、値が大きいほど、フィルタリングされた出力値が使われ、より小さいほど元の値が使用されます。 決定は10bit、デフォルト設定値0x3ffを配置します。 |
| sigma_x | 16 | ノイズカーブの16の明るさレベルは、2つの値の補間が2の電力にあることを確認するように構成されるべきです。 |
| sigma_y | 16 | 16 ノイズのカーブのノイズシグマレベル。設定パラメータは校正されます。 |
| weit_d | 10 | 大気空間の重み値は、異なる場所の重み値を表します。 10bit の決定; デフォルト設定値は 0x178, 0x249, 0x31d です。 |

<!-- Source EN PDF p.224; unit 2698 -->

9.4.4.8  rk_aiq_bayer2dnr_strength_v2_t

<!-- Source EN PDF p.224; unit 2699 -->

【説明】 ノイズ除去モジュールのノイズ除去強度構成構造を定義します。

<!-- Source EN PDF p.224; unit 2700 -->

【定義】

<!-- Source EN PDF p.224; unit 2701 -->

```text
 typedef struct rk_aiq_bayer2dnr_strength_v2_s {
     rk_aiq_uapi_sync_t sync;
     float percent;
 } rk_aiq_bayer2dnr_strength_v2_t;
```

<!-- Source EN PDF p.224; unit 2702 -->

【メンバー】

<!-- Source EN PDF p.224; unit 2703 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期、非同期モードの選択については、「概要/API の説明」セクションを参照してください。 |
| パーセント | ノイズ除去の強度。値の範囲は 0.0 ～ 1.0 です。 |

<!-- Source EN PDF p.224; unit 2704 -->

9.4.4.9  rk_aiq_bayertnr_attrib_v2_t

<!-- Source EN PDF p.224; unit 2705 -->

【説明】 ノイズ除去モジュールのパラメータを定義します

<!-- Source EN PDF p.224; unit 2706 -->

【定義】

<!-- Source EN PDF p.224; unit 2707 -->

```text
 typedef struct rk_aiq_bayertnr_attrib_v2_s {
     rk_aiq_uapi_sync_t sync;
     Abayertnr_OPMode_V2_t eMode;
     Abayertnr_Auto_Attr_V2_t stAuto;
     Abayertnr_Manual_Attr_V2_t stManual;
 } rk_aiq_bayertnr_attrib_v2_t;
```

<!-- Source EN PDF p.224; unit 2708 -->

【メンバー】

<!-- Source EN PDF p.224; unit 2709 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期、非同期モードの選択については、「概要/API の説明」セクションを参照してください。 |
| eMode | Bayertnr ノイズ除去モジュール モード |
| stAuto | Bayertnr ノイズ除去モジュールの自動モードのパラメータ |
| stManual | Bayertnr ノイズ除去モジュールのマニュアル モードのパラメータ |

<!-- Source EN PDF p.225; unit 2710 -->

9.4.4.10  Abayertnr_OPMode_V2_t

<!-- Source EN PDF p.225; unit 2711 -->

【説明】 ノイズ除去モジュールのモードを定義します。

<!-- Source EN PDF p.225; unit 2712 -->

【定義】

<!-- Source EN PDF p.225; unit 2713 -->

```text
 typedef enum Abayertnr_OPMode_V2_e {
     ABAYERTNRV2_OP_MODE_INVALID           = 0,
     ABAYERTNRV2_OP_MODE_AUTO              = 1,
     ABAYERTNRV2_OP_MODE_MANUAL            = 2,
     ABAYERTNRV2_OP_MODE_REG_MANUAL        = 3,
     ABAYERTNRV2_OP_MODE_MAX
 } Abayertnr_OPMode_V2_t;
```

<!-- Source EN PDF p.225; unit 2714 -->

【メンバー】

<!-- Source EN PDF p.225; unit 2715 -->

| メンバー名 | 説明 |
|---|---|
| ABAYERTNRV2_OP_MODE_INVALID | Bayer ドメイン TNR ノイズ除去モジュールの無効なモード |
| ABAYERTNRV2_OP_MODE_AUTO | Bayer ドメイン TNR ノイズ除去モジュール自動モード |
| ABAYERTNRV2_OP_MODE_MANUAL | バイエルドメインTNRデノイジングモジュール手動モードアルゴリズム設定 |
| ABAYERTNRV2_OP_MODE_MAX | バイエルドメインTNRデノワーズモジュールモード最大、無効なモードです |

<!-- Source EN PDF p.225; unit 2716 -->

9.4.4.11  Abayertnr_Auto_Attr_V2_t

<!-- Source EN PDF p.225; unit 2717 -->

【説明】 ノイズ除去モジュールの自動プロパティを定義します。

<!-- Source EN PDF p.225; unit 2718 -->

【定義】

<!-- Source EN PDF p.225; unit 2719 -->

```text
 typedef struct Abayertnr_Auto_Attr_V2_s
 {
     int bayernr3DEn;
     RK_Bayertnr_Params_V2_t st3DParams;
     RK_Bayertnr_Params_V2_Select_t st3DSelect;
 } Abayertnr_Auto_Attr_V2_t;
```

<!-- Source EN PDF p.225; unit 2720 -->

【メンバー】

<!-- Source EN PDF p.226; unit 2721 -->

| メンバー名 | 説明 |
|---|---|
| バイエルンr3DEn | Bayer3dnr モジュールでスイッチを有効にする |
| st3DParamsの使い方 | Bayer3DNR モジュール自動モード各ISO対応のアルゴリズム属性パラメータ |
| st3DSelect | Bayer3dnr モジュールは属性パラメータを計算します |

<!-- Source EN PDF p.226; unit 2722 -->

9.4.4.12  Abayertnr_Manual_Attr_V23_t

<!-- Source EN PDF p.226; unit 2723 -->

【説明】 ノイズ除去モジュールの手動プロパティを定義します。

<!-- Source EN PDF p.226; unit 2724 -->

【定義】

<!-- Source EN PDF p.226; unit 2725 -->

```text
 typedef struct Abayertnr_Manual_Attr_V2_s
 {
     int bayernr3DEn;
     RK_Bayertnr_Params_V2_Select_t st3DSelect;
     RK_Bayertnr_Fix_V2_t st3DFix;
 } Abayertnr_Manual_Attr_V2_t;
```

<!-- Source EN PDF p.226; unit 2726 -->

【メンバー】

<!-- Source EN PDF p.226; unit 2727 -->

| メンバー名 | 説明 |
|---|---|
| バイエルンr3DEn | Bayer3dnr モジュールでスイッチを有効にする |
| st3DSelect | Bayer3DNR マニュアル モード アルゴリズム パラメータ値 |
| st3Dfix | 手動モードの Bayer3DNR レジスタ値 |

<!-- Source EN PDF p.226; unit 2728 -->

9.4.4.13  RK_Bayertnr_Params_V2_t

<!-- Source EN PDF p.226; unit 2729 -->

【説明】 ノイズ除去モジュールの自動モードと、対応する ISO アルゴリズム属性パラメータを定義します。

<!-- Source EN PDF p.226; unit 2730 -->

【定義】

<!-- Source EN PDF p.226; unit 2731 -->

```text
 typedef struct RK_Bayertnr_Params_V2_s
 {
     int enable;
     float iso[RK_BAYERNR_V2_MAX_ISO_NUM];
     //calib
     int   lumapoint[16];
     int   sigma[RK_BAYERNR_V2_MAX_ISO_NUM][16];
     int   lumapoint2[16];
     int   lo_sigma[RK_BAYERNR_V2_MAX_ISO_NUM][16];
     int   hi_sigma[RK_BAYERNR_V2_MAX_ISO_NUM][16];
     //tuning
     int   thumbds[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   lo_enable[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   hi_enable[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   lo_med_en[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   lo_gsbay_en[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   lo_gslum_en[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   hi_med_en[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   hi_gslum_en[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   global_pk_en[RK_BAYERNR_V2_MAX_ISO_NUM];
     int   global_pksq[RK_BAYERNR_V2_MAX_ISO_NUM];
     float lo_filter_strength[RK_BAYERNR_V2_MAX_ISO_NUM];
     float hi_filter_strength[RK_BAYERNR_V2_MAX_ISO_NUM];
     float soft_threshold_ratio[RK_BAYERNR_V2_MAX_ISO_NUM];
     float hi_wgt_comp[RK_BAYERNR_V2_MAX_ISO_NUM];
     float clipwgt[RK_BAYERNR_V2_MAX_ISO_NUM];
     float hidif_th[RK_BAYERNR_V2_MAX_ISO_NUM];
 } RK_Bayertnr_Params_V2_t;
```

<!-- Source EN PDF p.227; unit 2732 -->

【メンバー】

<!-- Source EN PDF p.228; unit 2733 -->

| メンバー名 | 変数 タイプ | 説明 |
|---|---|---|
| 有効にする | デバッグパラメータ | モジュールの有効化スイッチ |
| イソ | デバッグパラメータ | 異なるデバッグパラメータに対応するISOギア。 現在、13名のみ |
| ラマポイント/シグマ | 校正パラメータ | 異なる明るさに対応するノイズカーブの値は、 16ポイントの合計。 Lumapointはピクセルの明るさに対応し、シグマはノイズカーブ値に対応 |
| ルーマポイント2 / lo_sigma | 校正パラメータ | 異なる明るさに対応するノイズカーブの値は、 16ポイントの合計。 Lumapoint2 はピクセルの明るさに対応し、lo_sigma はノイズカーブ値に対応 |
| ルーマポイント2 / hi_sigma | 校正パラメータ | 異なる明るさに対応するノイズカーブの値は、 16点の合計。Lomapoint2はピクセルの明るさに対応し、hi_sigmaはノイズカーブ値に対応 |
| サムネイル | デバッグパラメータ | ダウンサンプリングスケール |
| lo_enable | デバッグパラメータ | 低周波の動きによって開いているかどうかが決まり、1 で開き、0 で閉じます。デフォルトではオンになっています。 |
| hi_enable | デバッグパラメータ | 開いているか、開いたか、0オフ1高周波運動判断。 デフォルトでオンになっています |
| lo_med_en | デバッグパラメータ | 内部低周波サブモジュールスイッチ、1オン、0オフ。 デフォルトでオンになっています |
| lo_gsbay_en | デバッグパラメータ | 内部低周波サブモジュールスイッチ、1オン、0オフ。 デフォルトでオンになっています |
| lo_gslum_en | デバッグパラメータ | 内部低周波サブモジュールスイッチ、1オン、0オフ。 デフォルトでオンになっています |
| hi_med_en | デバッグパラメータ | 内部高周波サブモジュールスイッチ、1オン、0オフ。 デフォルトでオンになっています |
| hi_gslum_en | デバッグパラメータ | 内部高周波サブモジュールスイッチ、1オン、0オフ。 デフォルトでオンになっています |
| global_pk_en | デバッグパラメータ | タイムドメインの消毒にグローバルPKを使用するかどうか、1が使われています。0は使用しません。 現在は0のみです。 |

<!-- Source EN PDF p.229; unit 2734 -->

| メンバー名 | 変数 タイプ | 説明 |
|---|---|---|
| global_pksq | デバッグパラメータ | global_pk_en が 1 であるとき使用されるグローバル pk の正方形の価値。 デフォルト値は1024で、値範囲は[0, 268435455] |
| lo_filter_strength | デバッグパラメータ | 高頻度の練習は強さを定める。 最終的には、ハイシグマに影響します。これは、順番に時間のドメインの劣化強度に影響を与えます。 デフォルト値は1で、値範囲は[0.0, 16.0]です。 |
| hi_filter_strength | デバッグパラメータ | 高頻度の練習は強さを定める。 最終的には、ハイシグマに影響します。これは、順番に時間のドメインの劣化強度に影響を与えます。 デフォルト値は1で、値範囲は[0.0, 16.0]です。 |
| soft_threshold_ratio | デバッグパラメータ | 柔らかいしきい値の重量。 値が高ければ、ノイズが保持され、値範囲は[0.0 1.0]で、デフォルト値は0 |
| hi_wgt_comp | デバッグパラメータ | 重み補正の比例係数は、高周波がオンになっている場合にのみ有用です。デフォルト値は0.16で、値範囲は[0.0, 1.0]です。 |
| クリップwgt | デバッグパラメータ | 重み補正値がオーバーレイします。 デフォルト値は0.03215で、値範囲は[0.0, 1.0]です。 |
| hidif_th | デバッグパラメータ | 高頻度差閾値。 デフォルト値は32767で、値範囲は[0,65535]です。 |

<!-- Source EN PDF p.229; unit 2735 -->

9.4.4.14  RK_Bayertnr_Params_V2_Select_t

<!-- Source EN PDF p.229; unit 2736 -->

【説明】 ノイズ除去モジュールのマニュアルモードのアルゴリズムプロパティ構造体を定義します。

<!-- Source EN PDF p.229; unit 2737 -->

【定義】

<!-- Source EN PDF p.229; unit 2738 -->

```text
 typedef struct RK_Bayertnr_Params_V2_Select_s
 {
     int enable;
     //calib
     int lumapoint[16];
     int sigma[16];
     int lumapoint2[16];
     int lo_sigma[16];
     int hi_sigma[16];
     //tuning
     int thumbds;
     int lo_enable;
     int hi_enable;
     int lo_med_en;
     int lo_gsbay_en;
     int lo_gslum_en;
     int hi_med_en;
     int hi_gslum_en;
     int global_pk_en;
     int global_pksq;
     float lo_filter_strength;
     float hi_filter_strength;
     float soft_threshold_ratio;
     float clipwgt;
     float hi_wgt_comp;
     float hidif_th;
 } RK_Bayertnr_Params_V2_Select_t;
```

<!-- Source EN PDF p.230; unit 2739 -->

【メンバー】

<!-- Source EN PDF p.231; unit 2740 -->

| メンバー名 | 変数 タイプ | 説明 |
|---|---|---|
| 有効にする | デバッグパラメータ | モジュールはスイッチを可能にします |
| ラマポイント/シグマ | 校正パラメータ | 異なる明るさに対応するノイズカーブの値は、 16ポイントの合計。 Lumapointはピクセルの明るさに対応し、シグマはノイズカーブ値に対応 |
| ルーマポイント2 / lo_sigma | 校正パラメータ | 異なる明るさに対応するノイズカーブの値は、 16ポイントの合計。 Lumapoint2 はピクセルの明るさに対応し、lo_sigma はノイズカーブ値に対応 |
| ルーマポイント2 / hi_sigma | 校正パラメータ | 異なる明るさに対応するノイズカーブの値は、 16ポイントの合計。 Lumapoint2 はピクセルの明るさに対応し、hi_sigma はノイズカーブ値に対応 |
| サムネイル | デバッグパラメータ | ダウンサンプリング比 |
| lo_enable | デバッグパラメータ | 低周波の動きによって開いているかどうかが決まり、1 で開き、0 で閉じます。デフォルトではオンになっています。 |
| hi_enable | デバッグパラメータ | 高周波動作のオープン判定、1オープン、0オフ。デフォルトではオンになっています。 |
| lo_med_en | デバッグパラメータ | 内部低周波サブモジュールスイッチ、1 オン、0 オフ。デフォルトではオンになっています。 |
| lo_gsbay_en | デバッグパラメータ | 内部低周波サブモジュールスイッチ、1 オン、0 オフ。デフォルトではオンになっています。 |
| lo_gslum_en | デバッグパラメータ | 内部低周波サブモジュールスイッチ、1 オン、0 オフ。デフォルトではオンになっています。 |
| hi_med_en | デバッグパラメータ | 内部高周波サブモジュールスイッチ、1 オン、0 オフ。デフォルトではオンになっています。 |
| hi_gslum_en | デバッグパラメータ | 内部高周波サブモジュールスイッチ、1 オン、0 オフ。デフォルトではオンになっています。 |
| global_pk_en | デバッグパラメータ | タイムドメインの消毒にグローバルPKを使用するかどうか、1が使われています。0は使用しません。 現時点では0のみ。 |
| global_pksq | デバッグパラメータ | global_pk_en が 1 であるとき使用されるグローバル pk の正方形の価値。 デフォルト値は1024で、値範囲は[0, 268435455] |

<!-- Source EN PDF p.232; unit 2741 -->

| メンバー名 | 変数 タイプ | 説明 |
|---|---|---|
| lo_filter_strength | デバッグパラメータ | 高頻度の練習は強さを定める。 最終的には、ハイシグマに影響します。これは、順番に時間のドメインの劣化強度に影響を与えます。 デフォルト値 1, 値範囲[0.0, 16.0] |
| hi_filter_strength | デバッグパラメータ | 高頻度の練習は強さを定める。 最終的には、ハイシグマに影響します。これは、順番に時間のドメインの劣化強度に影響を与えます。 デフォルト値 1, 値範囲[0.0, 16.0] |
| soft_threshold_ratio | デバッグパラメータ | 柔らかいしきい値の重量。 値が高ければ、ノイズが保持され、値範囲は[0.0 1.0]で、デフォルト値は0です。 |
| hi_wgt_comp | デバッグパラメータ | 重み補正の比例係数は、高周波がオンになっている場合にのみ有用です。デフォルト値は0.16で、値範囲は[0.0, 1.0]です。 |
| クリップwgt | デバッグパラメータ | 重み補正値がオーバーレイします。 デフォルト値は 0.03215 で、値範囲は 0.0, 1.0 です。 |
| hidif_th | デバッグパラメータ | 高頻度差閾値。 デフォルト値は32767で、値範囲は0,65535です。 |

<!-- Source EN PDF p.232; unit 2742 -->

9.4.4.15  RK_Bayertnr_Params_V23_Select_t

<!-- Source EN PDF p.232; unit 2743 -->

【説明】 ノイズ除去モジュールのマニュアルモードでのアルゴリズム属性構造を定義します。

<!-- Source EN PDF p.232; unit 2744 -->

【定義】

<!-- Source EN PDF p.232; unit 2745 -->

```text
 typedef struct RK_Bayertnr_Params_V23_Select_s
 {
     int enable;
     //calib
     int lumapoint[16];
     int sigma[16];
     int lumapoint2[16];
     int lo_sigma[16];
     int hi_sigma[16];
     //tuning
     int thumbds_w;
     int thumbds_h;
     int lo_enable;
     int hi_enable;
     int lo_med_en;
     int lo_gsbay_en;
     int lo_gslum_en;
     int hi_med_en;
     int hi_gslum_en;
     int trans_en;
     int wgt_use_mode;
     int wgt_mge_mode;
     int hi_guass;
     int kl_guass;
     bool global_pk_en;
     int global_pksq;
     float lo_filter_strength;
     float hi_filter_strength;
     float soft_threshold_ratio;
     float lo_clipwgt;
     float hi_wgt_comp;
     int   hidif_th;
     float lo_filter_rat0;
     int   lo_filter_thed0;
     int hi_filter_abs_ctrl;
     int hi_filter_filt_bay;
     int hi_filter_filt_avg;
     int hi_filter_filt_mode;
     float hi_filter_rat0;
     int   hi_filter_thed0;
     float hi_filter_rat1;
     int   hi_filter_thed1;
```

<!-- Source EN PDF p.233; unit 2746 -->

```text
     int   guass_guide_coeff0;
     int   guass_guide_coeff1;
     int   guass_guide_coeff2;
     int   guass_guide_coeff3;
 } RK_Bayertnr_Params_V23_Select_t;
```

<!-- Source EN PDF p.233; unit 2747 -->

【メンバー】

<!-- Source EN PDF p.234; unit 2748 -->

| メンバー名 | 変数 タイプ | 説明 |
|---|---|---|
| 有効にする | デバッグパラメータ | モジュールの有効化スイッチ |
| ラマポイント/シグマ | 校正パラメータ | 異なる明るさのノイズカーブ値。 16ポイントの合計。 LumaPoint はピクセルの明るさに対応し、シグマはノイズカーブ値に対応 |
| ルーマポイント2 / lo_sigma | 校正パラメータ | 異なる明るさのノイズカーブ値。 16点の合計。Lomapoint2はピクセルの明るさに対応し、lo_sigmaはノイズカーブ値に対応 |
| ルーマポイント2 / hi_sigma | 校正パラメータ | 異なる明るさのノイズカーブ値。 16点の合計。Lomapoint2はピクセルの明るさに対応し、hi_sigmaはノイズカーブ値に対応 |
| thumbds_w thumbds_h | デバッグパラメータ | ダウンサンプリング比は現在、最大4x4、8x4、8x8の3つのモードのみに対応しています。 デフォルト 8x4 モード。 |
| lo_enable | デバッグパラメータ | 低周波運動は、それがオンであるかどうかを決定します, 1 オン, 0 オフ. デフォルトで開く。 |
| hi_enable | デバッグパラメータ | 高周波数の動作は、それがオンであるかどうかを決定します, 1 オン, 0 オフ. デフォルトで開く。 |
| lo_med_en | デバッグパラメータ | 内部の低周波サブモジュールスイッチ、1オン、0オフ。 デフォルトで開く。 |
| lo_gsbay_en | デバッグパラメータ | 内部の低周波サブモジュールスイッチ、1オン、0オフ。 デフォルトで開く。 |
| lo_gslum_en | デバッグパラメータ | 内部の低周波サブモジュールスイッチ、1オン、0オフ。 デフォルトで開く。 |
| hi_med_en | デバッグパラメータ | 内部高周波サブモジュールスイッチ、1オン、0オフ。 デフォルトで開く。 |
| hi_gslum_en | デバッグパラメータ | 内部高周波サブモジュールスイッチ、1オン、0オフ。 デフォルトで開く。 |
| global_pk_en | デバッグパラメータ | タイムドメインの騒音低減にグローバルPKが用いられているか、1が使われ、0は使用していません。 現在は0のみ。 |
| global_pksq | デバッグパラメータ | global_pk_enが1であるときだけ使用されるグローバルpkの正方形の値。 デフォルト値は1024で、値範囲は[0, 268435455] |

<!-- Source EN PDF p.235; unit 2749 -->

| メンバー名 | 変数 タイプ | 説明 |
|---|---|---|
| lo_filter_strength | デバッグパラメータ | 高頻度運動判断力。 最後に、HIシグマに影響します。これは、ターンでは時間ドメインの消毒力に影響を与えます。 デフォルト値1、値範囲[0.0、16.0] |
| hi_filter_strength | デバッグパラメータ | 高頻度運動判断力。 最後に、HIシグマに影響します。これは、ターンでは時間ドメインの消毒力に影響を与えます。 デフォルト値1、値範囲[0.0、16.0] |
| soft_threshold_ratio | デバッグパラメータ | 柔らかいしきい値の重量。 値が大きいほど、ノイズが保持され、値範囲[0.0 1.0]がデフォルト値0になります。 |
| hi_wgt_comp | デバッグパラメータ | 重ね合わせのスケール係数は、高周波がオンになっている場合にのみ有用です。デフォルト値は0.16で、値範囲は[0.0, 1.0]です。 |
| lo_clipwgt | デバッグパラメータ | 重み補正値が画像オーバーレイに値します。 デフォルト値は0.03215で、値範囲は[0.0, 1.0]です。 |
| hidif_th | デバッグパラメータ | 高頻度差閾値。 デフォルト値は32767で、値範囲は[0,65535]です。 |
| trans_en | デバッグパラメータ | 帯域幅の節約が有効になっているかどうか。 0: 有効にしないでください。1: 有効にします。リニアモードを設定できます。 HDRモードは0を設定することをお勧めします。 |
| wgt_use_mode | デバッグパラメータ | 重みの融合時、最適化機能を有効にするかどうか。 0: 有効にしないでください。1: 有効にします。 |
| wgt_mge_mode | デバッグパラメータ | 高周波重量計算は、最適化機能がオンになります。 0: 有効にしないでください。1: 有効にします。 |
| hi_guass | デバッグパラメータ | 高周波SIGMAは、フィルタリングされたデータや、未濾過データを使用しています。 0: 生データ、 1: フィルターされたデータを使用して下さい。 |
| kl_guass | デバッグパラメータ | PK sigma は、フィルタリングされたデータや、未濾過されたデータを探し出します。 0: 生データ、 1: フィルターされたデータを使用して下さい。 |
| lo_filter_rat0 | デバッグパラメータ | 低周波運動判断の重みを計算するとき、差分値はデータ比例パラメータから引き算されるべきです。範囲[0.0, 16.0], デフォルト値 1. |
| lo_filter_thed0 | デバッグパラメータ | 低周波運動判断の重みを計算するとき、差値から引き算されるデータオフセットパラメータ。値範囲[0, 4095]、デフォルト値0。 |

<!-- Source EN PDF p.236; unit 2750 -->

| メンバー名 | 変数 タイプ | 説明 |
|---|---|---|
| hi_filter_rat0 | デバッグパラメータ | 高周波数運動の最初の重量を計算するときに、引き算されるデータの割合。値の範囲[0.0, 16.0], デフォルト値1. |
| hi_filter_thed0 | デバッグパラメータ | 高周波運動判定で最初の重量を計算すると、差値から引き下げるデータオフセット値。値範囲[0, 4095]、デフォルト値256。 |
| hi_filter_rat1 | デバッグパラメータ | 高周波運動判断の第2重みを計算するとき、差値から引き下げるデータの割合。値範囲[0.0, 16.0]、デフォルト値1. |
| hi_filter_thed1 | デバッグパラメータ | 高周波運動判定の2番目の重みを計算すると、差値から引き算されるデータオフセット値が.値範囲[0, 4095]で、デフォルト値は1024です。 |
| hi_filter_abs_ctrl | デバッグパラメータ | 高周波重量計算のための絶対値位置選択。 0: 違い-&gt;median-&gt;Gaussian-&gt;abs 1: 違い-&gt;median-&gt;abs-&gt;Gaussian デフォルト 0. |
| hi_filter_filt_bay | デバッグパラメータ | 高頻度の重みを計算するとき、Gausian は 4 つのチャネルのバイエルのデータが別々に計算されるかどうかろ過します。 1: 別々の計算、4つのチャネルは3x3 Gaussian 0をします:4つのチャネルは別に計算されず、5x7 Gaussianをして下さい。デフォルト値0。 |
| hi_filter_filt_avg | デバッグパラメータ | 高周波重量を計算する際に5x5フィルタリング機能が有効になっているか。 0: ない, 1: オン. デフォルト値は 0 です。 |
| hi_filter_filt_mode | デバッグパラメータ | 高周波数の重みを計算するときにフィルタ モードの選択。範囲 [0, 4]. デフォルト値は4です。 |
| guass_guide_coeff0 | デバッグパラメータ | ガウスフィルタ演算子。 [0, 64] の範囲。 デフォルト値は16,8,16,8です。 |

<!-- Source EN PDF p.236; unit 2751 -->

9.4.4.16  RK_Bayertnr_Fix_V2_t

<!-- Source EN PDF p.236; unit 2752 -->

【説明】 ノイズ除去モジュールのマニュアルモードレジスタ設定を定義します。

<!-- Source EN PDF p.236; unit 2753 -->

【定義】

<!-- Source EN PDF p.237; unit 2754 -->

```text
 typedef struct RK_Bayertnr_Fix_V2_s {
     // BAY3D_BAY3D_CTRL 0x2c00
     uint8_t bay3d_exp_sel;
     uint8_t bay3d_soft_st;
     uint8_t bay3d_soft_mode;
     uint8_t bay3d_bwsaving_en;
     uint8_t bay3d_loswitch_protect;
     uint8_t bay3d_glbpk_en;
     uint8_t bay3d_logaus3_bypass_en;
     uint8_t bay3d_logaus5_bypass_en;
     uint8_t bay3d_lomed_bypass_en;
     uint8_t bay3d_hichnsplit_en;
     uint8_t bay3d_hiabs_pssel;
     uint8_t bay3d_higaus_bypass_en;
     uint8_t bay3d_himed_bypass_en;
     uint8_t bay3d_lobypass_en;
     uint8_t bay3d_hibypass_en;
     uint8_t bay3d_bypass_en;
     uint8_t bay3d_en_i;
     // BAY3D_BAY3D_KALRATIO 0x2c04
     uint16_t bay3d_softwgt;
     uint16_t bay3d_hidif_th;
     // BAY3D_BAY3D_GLBPK2 0x2c08
     uint32_t bay3d_glbpk2;
     // BAY3D_BAY3D_WGTLMT 0x2c10
     uint16_t bay3d_wgtlmt;
     uint16_t bay3d_wgtratio;
     // BAY3D_BAY3D_SIG_X0  0x2c14 - 0x2c30
     uint16_t bay3d_sig0_x[16];
     // BAY3D_BAY3D_SIG0_Y0 0x2c34 - 0x2c50
     uint16_t bay3d_sig0_y[16];
     // BAY3D_BAY3D_SIG_X0  0x2c54 - 0x2c70
     uint16_t bay3d_sig1_x[16];
     // BAY3D_BAY3D_SIG1_Y0 0x2c74 - 0x2c90
     uint16_t bay3d_sig1_y[16];
     // BAY3D_BAY3D_SIG2_Y0 0x2c94 - 0x2cb0
     uint16_t bay3d_sig2_y[16];
     //BAY3D_BAY3D_LODIF_STAT0 0x2cb4 -0x2cb8
     uint64_t ro_sum_lodif;
     //BAY3D_BAY3D_LODIF_STAT0 0x2cbc -0x2cc0
     uint64_t ro_sum_hidif0;
     //BAY3D_BAY3D_MI_ST 0x2CC8
     uint8_t sw_bay3dmi_st_linemode;
     uint8_t sw_bay3d_mi2cur_linecnt;
 } RK_Bayertnr_Fix_V2_t;
```

<!-- Source EN PDF p.238; unit 2755 -->

【メンバー】

<!-- Source EN PDF p.239; unit 2756 -->

| パラメータ | ビット幅 | パラメータの説明 |
|---|---|---|
| bay3d_soft_st | 1 | 1 をオンにしたときに書かれたソフトウェアモードの開始パルスビット。 |
| bay3d_soft_mode | 1 | ソフトウェアモードのビットを有効化します。 1: ソフトウェア モードをオンにします。 0: ソフトウェア モードをオフにします。 デフォルト設定値 0x0; |
| bay3d_bwsaving_en | 1 | 帯域幅最適化によりビットが有効で、HDR以外のビットは有効です。 1: 最適化をオンにします。 0: 最適化をオフにします。 デフォルト設定値 0x0; |
| bay3d_loswitch_protect | 1 | 現時点ではサポートされていません。 |
| bay3d_glbpk_en | 1 | バイエルのタイムドメインノイズリダクションがグローバルpkを使用するかどうか。 1: グローバルpk値を使用してください。 0:ローカルpk値を使用します。 デフォルト設定値は1です。 |
| bay3d_logaus3_bypass_en | 1 | 低頻度が後段の明るさドメインでフィルタリングされたガウスのかどうか:しない; 0: やる; デフォルト設定値 0x0; |
| bay3d_logaus5_bypass_en | 1 | 低い周波数が、事前ベイバードメインでフィルタリングされたガウスのものであるかどうか: 1 はしない; 0: やる; デフォルト設定値 0x0; |
| bay3d_lomed_bypass_en | 1 | 低い頻度が中央にフィルタリングされるかどうか1:しない;0:やる;デフォルト設定値0x0; |
| bay3d_hichnsplit_en | 1 | ベイバードメインまたは明るさドメインで高周波判定が行われると選択するガウスフィルタは、高周波数モーション判断のみが開いているときにビットがオンになります。 1: バイエルドメインでフィルタリングガウシアン; 0: 明るさドメインでガウスのフィルタリング; デフォルトの設定値0x0; |

<!-- Source EN PDF p.240; unit 2757 -->

| パラメータ | ビット幅 | パラメータの説明 |
|---|---|---|
| bay3d_hiabs_pssel | 1 | 高周波数を判断するときにガウスのフィルタリングの前に絶対値を作るかどうか, 唯一の高周波運動判断を開くとき、この有効レベルを開く; 1: 行う; 0: しない; デフォルトの構成値 0x0; |
| bay3d_higaus_bypass_en | 1 | Gaussian のフィルタリングが高周波で行われるかどうか: 1: しない; 0: する; デフォルト設定値 0x0; |
| bay3d_himed_bypass_en | 1 | 中央値で高周波がフィルタリングされるかどうか1: しない; 0: する; デフォルト設定値 0x0; |
| bay3d_lobypass_en | 1 | 高頻度の動きは、それが開いているかどうかを決定します。 1: 閉じる; 0: 開く; デフォルト設定値0x0; 現在、このビットは動的変化をサポートせず、デフォルト値は常に0です。 |
| bay3d_hibypass_en | 1 | 高頻度の動きは、それが開いているかどうかを決定します。 1: 閉じる; 0: 開く; デフォルト設定値 0x0; |
| bay3d_bypass_en | 1 | バイエルのバイパスは、時間ドメインノイズ低減のためにビットを有効にします。 1:バイパスを開く, バイエル3dに相当する何もしません. 0: パスを閉じる; デフォルト設定値は 0 です。 |
| bay3d_en_i | 1 | スイッチングはベイアータイムドメインノイズ低減のためのビットを有効にします。 1:時間ドメインノイズ削減をオンにします。 0: 時間ドメインノイズ削減をオフにします。 デフォルトの設定値は0です。 |
| bay3d_softwgt | 10 | 軟骨の重み値、値が大きいほど、しきい値が大きいほど、ノイズが保持されます。 決定の場所 10bit、デフォルトの設定値 0x100; |
| bay3d_hidif_th | 16 | 高周波差値の閾値をカウントします。 デフォルト設定値 0xffff |
| bay3d_glbpk2 | 28 | pk_en が 0 の場合にのみ使用される、グローバル pk の四角値。 デフォルト設定値 0x800; |
| bay3d_wgtlmt | 10 | 重み補正値が画像オーバーレイに。 決定の場所は10桁、デフォルトの設定値0x380です。 |

<!-- Source EN PDF p.241; unit 2758 -->

| パラメータ | ビット幅 | パラメータの説明 |
|---|---|---|
| bay3d_wgtratio | 10 | 重ね合わせた重量の補足のスケール係数は高い頻度がオンにされたときだけ有用です;決定の場所は10桁、デフォルトの構成価値0x0です; |
| bay3d_sig0_x0-15 | 16 | ノイズカーブの16の明るさレベルは、2つの値の違いが2の力に及ぶことを確実にするために構成されるべきです; |
| bay3d_sig0_y0-15 | 14 | 16 ノイズのカーブのノイズシグマレベル。設定パラメータは校正されます。 |
| bay3d_sig1_x0-15 | 16 | 16 の明るさレベルと低周波数ノイズ曲線は、2 つの値間の差が 2 の力であることを確認するために構成されるべきです; |
| bay3d_sig1_y0-15 | 14 | 16 ノイズ SIGMA レベル 高周波数ノイズ曲線; 設定パラメータは校正されます。 |
| bay3d_sig2_y0-15 | 14 | 16 ノイズシグマレベル 低周波ノイズカーブ; 設定パラメータは校正されます。 |

<!-- Source EN PDF p.241; unit 2759 -->

9.4.4.17  rk_aiq_bayertnr_strength_v2_t

<!-- Source EN PDF p.241; unit 2760 -->

【説明】 ノイズ除去モジュールのノイズ除去強度構成構造を定義します。

<!-- Source EN PDF p.241; unit 2761 -->

【定義】

<!-- Source EN PDF p.241; unit 2762 -->

```text
 typedef struct rk_aiq_bayertnr_strength_v2_s {
     rk_aiq_uapi_sync_t sync;
     float percent;
 } rk_aiq_bayertnr_strength_v2_t;
```

<!-- Source EN PDF p.241; unit 2763 -->

【メンバー】

<!-- Source EN PDF p.241; unit 2764 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期、非同期モードの選択については、「概要/API の説明」セクションを参照してください。 |
| パーセント | ノイズ除去の強度。値の範囲は 0.0 ～ 1.0 です。 |

<!-- Source EN PDF p.241; unit 2765 -->

9.4.4.18  rk_aiq_ynr_attrib_v3_t

<!-- Source EN PDF p.241; unit 2766 -->

【説明】 ノイズ除去モジュールのパラメータを定義します

<!-- Source EN PDF p.241; unit 2767 -->

【定義】

<!-- Source EN PDF p.242; unit 2768 -->

```text
 typedef struct rk_aiq_ynr_attrib_v3_s {
     rk_aiq_uapi_sync_t sync;
     Aynr_OPMode_V3_t eMode;
     Aynr_Auto_Attr_V3_t stAuto;
     Aynr_Manual_Attr_V3_t stManual;
 } rk_aiq_ynr_attrib_v3_t;
```

<!-- Source EN PDF p.242; unit 2769 -->

【メンバー】

<!-- Source EN PDF p.242; unit 2770 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期、非同期モードの選択については、「概要/API の説明」セクションを参照してください。 |
| eMode | Ynrノイズ除去モジュールモード |
| stAuto | YNR ノイズ除去モジュールの自動モードのパラメータ |
| stManual | Ynr デノイズモジュールのマニュアルモードパラメータ |

<!-- Source EN PDF p.242; unit 2771 -->

9.4.4.19  Aynr_OPMode_V3_t

<!-- Source EN PDF p.242; unit 2772 -->

【説明】 ノイズ除去モジュールのモードを定義します。

<!-- Source EN PDF p.242; unit 2773 -->

【定義】

<!-- Source EN PDF p.242; unit 2774 -->

```text
 typedef enum Aynr_OPMode_V3_e {
     AYNRV3_OP_MODE_INVALID           = 0,
     AYNRV3_OP_MODE_AUTO              = 1,
     AYNRV3_OP_MODE_MANUAL            = 2,
     AYNRV3_OP_MODE_REG_MANUAL        = 3,
     AYNRV3_OP_MODE_MAX
 } Aynr_OPMode_V3_t;
```

<!-- Source EN PDF p.242; unit 2775 -->

【メンバー】

<!-- Source EN PDF p.242; unit 2776 -->

| メンバー名 | 説明 |
|---|---|
| AYNRV3_OP_MODE_INVALID | Y ドメイン ynr ノイズ除去モジュール無効モード |
| AYNRV3_OP_MODE_AUTO | Y-Domain YNR ノイズ除去モジュール自動モード |
| AYNRV3_OP_MODE_MANUAL | Y-domain アルゴリズムの設定で、モジュールの手動モードが無効になります。 |
| AYNRV3_OP_MODE_REG_MANUAL | Y-domain 取扱説明書モードの登録設定 |
| AYNRV3_OP_MODE_MAX | Y-domain の ynr の denoising モジュール モード最高は、無効なモードです |

<!-- Source EN PDF p.243; unit 2777 -->

9.4.4.20  Aynr_Auto_Attr_V3_t

<!-- Source EN PDF p.243; unit 2778 -->

【説明】 ノイズ除去モジュールの自動プロパティを定義します。

<!-- Source EN PDF p.243; unit 2779 -->

【定義】

<!-- Source EN PDF p.243; unit 2780 -->

```text
 typedef struct Aynr_Auto_Attr_V3_s
 {
     RK_YNR_Params_V3_t stParams;
     RK_YNR_Params_V3_Select_t stSelect;
 } Aynr_Auto_Attr_V3_t;
```

<!-- Source EN PDF p.243; unit 2781 -->

【メンバー】

<!-- Source EN PDF p.243; unit 2782 -->

| メンバー名 | 説明 |
|---|---|
| stParams | ynr モジュールの各 ISO はアルゴリズム属性パラメータに対応します |
| stSelect | ynr モジュールは属性パラメータを計算します |

<!-- Source EN PDF p.243; unit 2783 -->

9.4.4.21  Aynr_Manual_Attr_V3_t

<!-- Source EN PDF p.243; unit 2784 -->

【説明】 ノイズ除去モジュールの手動プロパティを定義します。

<!-- Source EN PDF p.243; unit 2785 -->

【定義】

<!-- Source EN PDF p.243; unit 2786 -->

```text
 typedef struct Aynr_Manual_Attr_V3_s
 {
     RK_YNR_Params_V3_Select_t stSelect;
     RK_YNR_Fix_V3_t stFix;
 } Aynr_Manual_Attr_V3_t;
```

<!-- Source EN PDF p.243; unit 2787 -->

【メンバー】

<!-- Source EN PDF p.243; unit 2788 -->

| メンバー名 | 説明 |
|---|---|
| stSelect | アルゴリズムパラメータ値 |
| stFix | YNNRレジスタ値 |

<!-- Source EN PDF p.243; unit 2789 -->

9.4.4.22  RK_YNR_Params_V3_t

<!-- Source EN PDF p.243; unit 2790 -->

【説明】 YNRデノイズモジュールの自動モードでISO対応の各アルゴリズムの属性パラメータを定義します

<!-- Source EN PDF p.243; unit 2791 -->

【定義】

<!-- Source EN PDF p.244; unit 2792 -->

```text
 typedef struct RK_YNR_Params_V3_s
 {
     int enable;
     char version[64];
     float iso[RK_YNR_V3_MAX_ISO_NUM];
     RK_YNR_Params_V3_Select_t arYnrParamsISO[RK_YNR_V3_MAX_ISO_NUM];
 } RK_YNR_Params_V3_t;
```

<!-- Source EN PDF p.244; unit 2793 -->

【メンバー】

<!-- Source EN PDF p.244; unit 2794 -->

| メンバー名 | 説明 |
|---|---|
| 有効にする | ynr モジュールはスイッチを有効にします |
| バージョン | ynr モジュールのバージョン番号 |
| イソ | 異なるデバッグパラメータに対応するISOギア。 現在13ファイルのみ対応 |
| RK_YNR_Params_V3_Select_t | YYNRモジュールのアルゴリズムパラメータ |

<!-- Source EN PDF p.244; unit 2795 -->

9.4.4.23  RK_YNR_Params_V3_Select_t

<!-- Source EN PDF p.244; unit 2796 -->

【説明】 ノイズ除去モジュールのマニュアルモードアルゴリズムプロパティを定義します。

<!-- Source EN PDF p.244; unit 2797 -->

【定義】

<!-- Source EN PDF p.244; unit 2798 -->

```text
 typedef struct RK_YNR_Params_V3_Select_s
 {
     int enable;
     float lci;
     float hci;
     float sigma[YNR_V3_ISO_CURVE_POINT_NUM];
     short lumaPoint[YNR_V3_ISO_CURVE_POINT_NUM];
     float lo_lumaPoint[6];
     float lo_ratio[6];
     float hi_lumaPoint[6];
     float hi_ratio[6];
     // low frequency
     float rnr_strength[17];
     int ynr_bft3x3_bypass;
     int ynr_lbft5x5_bypass;
     int ynr_lgft3x3_bypass;
     int ynr_flt1x1_bypass;
     int ynr_sft5x5_bypass;
     float low_bf1;
     float low_bf2;
     float low_thred_adj;
     float low_peak_supress;
     float low_edge_adj_thresh;
     float low_lbf_weight_thresh;
     float low_center_weight;
     float low_dist_adj;
     float low_weight;
     float low_filt1_strength;
     float low_filt2_strength;
     float low_bi_weight;
```

<!-- Source EN PDF p.245; unit 2799 -->

```text
     // high frequency
     float base_filter_weight1;
     float base_filter_weight2;
     float base_filter_weight3;
     float high_thred_adj;
     float high_weight;
     float high_direction_weight[8];
     float hi_min_adj;
     float hi_edge_thed;
     //local gain control
     float ynr_global_gain_alpha;
     float ynr_global_gain;
     float ynr_adjust_thresh;
     float ynr_adjust_scale;
 } RK_YNR_Params_V3_Select_t;
```

<!-- Source EN PDF p.245; unit 2800 -->

【メンバー】

<!-- Source EN PDF p.246; unit 2801 -->

| メンバー名 | 変数 タイプ | 説明 |
|---|---|---|
| 有効にする | デバッグパラメータ | ynr モジュールはスイッチ、1:モジュールがオン、0:モジュールがオフになります。 |
| トピックス | 校正データ | 低周波ノイズシグマの影響要因に影響します。 値が大きいほど、ノイズシグマが大きくなり、ノイズの軽減力が強い。 |
| ヒアリング | 校正データ | 高周波数ノイズシグマの影響要因に影響します。 値が大きいほど、ノイズシグマが大きくなり、ノイズの軽減力が強い。 |
| シグマ | 校正データ | ノイズシグマ曲線。 |
| lumaPoint | 校正データ | 異なるピクセルの明るさは、異なるノイズSIGMA曲線ポイントに対応しています。 16ポイントの合計。 |
| rnr_strength | デバッグパラメータ | 円の半径rの方向に異なる消毒力が置かれます。 LSCノイズを中心に構成しています。 値範囲は[0, 16.0]で、デフォルト値は1です。 |
| ynr_bft3x3_bypass | デバッグパラメータ | モジュール内部のサブモジュールバイパス関数 0: 関数は 1 を有効にします。 一般的には、すべてのサブモジュールが有効になっているため、これらの値は 0 に設定されます。 |
| ynr_lbft5x5_bypass | デバッグパラメータ | モジュール内部のサブモジュールバイパス関数 0: 関数は 1 を有効にします。 一般的には、すべてのサブモジュールが有効になっているため、これらの値は 0 に設定されます。 |
| ynr_lgft3x3_bypass | デバッグパラメータ | モジュール内部のサブモジュールバイパス関数 0: 関数は 1 を有効にします。 一般的には、すべてのサブモジュールが有効になっているため、これらの値は 0 に設定されます。 |
| ynr_flt1x1_bypass | デバッグパラメータ | モジュール内部のサブモジュールバイパス関数 0: 関数は 1 を有効にします。 一般的には、すべてのサブモジュールが有効になっているため、これらの値は 0 に設定されます。 |

<!-- Source EN PDF p.247; unit 2802 -->

| メンバー名 | 変数 タイプ | 説明 |
|---|---|---|
| ynr_sft5x5_bypass | デバッグパラメータ | モジュール内部のサブモジュールバイパス関数 0: 関数は 1 を有効にします。 一般的には、すべてのサブモジュールが有効になっているため、これらの値は 0 に設定されます。 |
| low_bf1 | デバッグパラメータ | 元の図3x3の両側のあるろ過力、より大きい価値、より強い決定。 値範囲 [0.01, 32], デフォルト値 1. |
| low_bf2 | デバッグパラメータ | 前のフレームの小さな画像の5x5両側フィルタリング力、値が大きいほど、決定を強化します。 値範囲 [0.01, 32], デフォルト値 1. |
| low_thred_adj | デバッグパラメータ | 高周波軟骨の低周度、低周波騒音低減力が高まります。 値範囲は[0, 31]で、デフォルト値は0.5です。 |
| low_peak_supress | デバッグパラメータ | 分離された騒音が除去される力を制御します。値が小さくなり、ノイズの低減力が大きいです。 値範囲は[0, 1]で、デフォルト値は0.5です。 |
| low_edge_adj_thresh | デバッグパラメータ | 小さなプロットのエッジ検出のための調整係数のしきい値は、調整因子のために取ることができる最大値を制限するために使用されます。 値が小さくなるほど、ノイズの強さが大きいし、画像のブラーをブラーリアーします。範囲内の整数 [0, 1023], デフォルト値 7. |
| low_lbf_weight_thresh | デバッグパラメータ | 5x5両側のろ過の重量を限るために使用される。 値が高ければ、低周波ノイズ低減が弱くなります。 値範囲は[0.0, 1.0]です。 デフォルト値 0.25 |
| low_center_weight | デバッグパラメータ | 5x5の両側のあるろ過の間に中心ポイントの重量は、価値をより小さい、より強い騒音低減をです。 値範囲は[0,1]で、デフォルト値は0.5です。 |
| low_dist_adj | デバッグパラメータ | 側面フィルター間隔の重量の調節の要因。 値が小さくなると、その値がより強くなります。 値範囲は[0, 127.0]で、デフォルト値は8.0です。 |
| low_weight | デバッグパラメータ | 高周波減衰率の低下の重み、値が大きいほど、低周波騒音低減力が大きい。 値範囲は[0, 1]で、デフォルト値は0.5です。 |

<!-- Source EN PDF p.248; unit 2803 -->

| メンバー名 | 変数 タイプ | 説明 |
|---|---|---|
| low_filt1_strength | デバッグパラメータ | 元のグラフのGausianフィルタリング用のフィルタカーネルの重み。 値範囲は[0,1.0]で、デフォルト値は0.7です。 |
| low_filt2_strength | デバッグパラメータ | 両側フィルタリングの結果のガウスシアンフィルタリング用のカーネル重量をフィルタリングします。 値範囲は[0,1.0]で、デフォルト値は0.85です。 |
| low_bi_weight | デバッグパラメータ | ソフトなしきい処理で使用される最初のバイラルフィルタ重量。 値が高まり、ノイズ低減が大幅です。 値範囲は[0, 1]で、デフォルト値は0.3です。 |
| base_filter_weight1 | デバッグパラメータ | 方向フィルターの係数。 一般的には調整の必要性がほとんどない |
| high_thred_adj | デバッグパラメータ | 値が高いほど、高周波数ノイズ低減の強度が大きい。 値範囲は 0, 31.0, デフォルト値は 1.0 です。 |
| high_weight | デバッグパラメータ | 高周波減衰重量は、この値が保持された高周波コンポーネントの割合を表し、値が小さくなるとノイズ低減がより強いことに注意する。 値範囲は0,1で、デフォルト値は0.78です。 |
| high_direction_weight | デバッグパラメータ | 特定の方向において値が高まり、その方向に沿ってノイズ低減が強い。 |
| hi_min_adj | デバッグパラメータ | すべての分散値の比率は、最小の分散値、値が大きいほど、エッジをシャープにします。 値範囲は0.0,1.0,デフォルト値は0.9です。 |
| hi_edge_thed | デバッグパラメータ | しきい値が小さくなると、高周波騒音低減が大きくなります。 デフォルト値が100である0,255の範囲の整数。 |
| ynr_global_gain_alpha | デバッグパラメータ | ローカルモードとグローバルモードを区別するYnrは、強制構成を補います。 一般的に、デフォルト値が使われ、設定なし、ローカルゲインメソッドを全て使用しています。 値範囲は[0.0 1.0]で、デフォルト値は0 |
| ynr_global_gain | デバッグパラメータ | ローカルモードとグローバルモードを区別するYnrは、強制構成を補います。 一般的に、デフォルト値が使われ、設定なし、ローカルゲインメソッドを全て使用しています。 ゲイン値の範囲は[0.0 64.0]です。 デフォルト値 1. |

<!-- Source EN PDF p.249; unit 2804 -->

| メンバー名 | 変数 タイプ | 説明 |
|---|---|---|
| ynr_adjust_thresh | デバッグパラメータ | しきい値ynr_adjust_threshよりもノイズの強制制御を劣化させます。 移動領域の騒音は大きく、適切なしきい値&lt; BR/&gt;は、移動領域におけるYNRの消毒の強度を高めるために設定されています。 値範囲 [0.0, 1.0], デフォルト値 1. |
| ynr_adjust_scale | デバッグパラメータ | しきい値ynr_adjust_threshよりもノイズの強制制御を劣化させます。 移動領域の騒音は大きく、適切なしきい値&lt; BR/&gt;は、移動領域におけるYNRの消毒の強度を高めるために設定されています。 値範囲 [0, 16.0], デフォルト値 1 |
| lo_lumaPoint / lo_ratio | デバッグパラメータ | 異なるピクセルの明るさ、低周波数シグマを微調整 |
| hi_lumaPoint / hi_ratio | デバッグパラメータ | 異なるピクセルの明るさ、高周波シグマの微調整 |

<!-- Source EN PDF p.249; unit 2805 -->

9.4.4.24  RK_YNR_Fix_V3_t

<!-- Source EN PDF p.249; unit 2806 -->

【説明】 ノイズ除去モジュールのマニュアルモードレジスタ設定を定義します。

<!-- Source EN PDF p.249; unit 2807 -->

【定義】

<!-- Source EN PDF p.249; unit 2808 -->

```text
 typedef struct RK_YNR_Fix_V3_s {
     // YNR_2700_GLOBAL_CTRL (0x0000)
     uint8_t ynr_rnr_en;
     uint8_t ynr_gate_dis;
     uint8_t ynr_thumb_mix_cur_en;
     uint8_t ynr_global_gain_alpha;
     uint16_t ynr_global_gain;
     uint8_t ynr_flt1x1_bypass_sel;
     uint8_t ynr_sft5x5_bypass;
     uint8_t ynr_flt1x1_bypass;
     uint8_t ynr_lgft3x3_bypass;
     uint8_t ynr_lbft5x5_bypass;
     uint8_t ynr_bft3x3_bypass;
     uint8_t ynr_en;
```

<!-- Source EN PDF p.249; unit 2809 -->

```text
     // YNR_2700_RNR_MAX_R  (0x0004)
     uint8_t ynr_local_gainscale;
     uint16_t ynr_rnr_max_r;
     // YNR_2700_RNR_MAX_R  (0x0008)
     uint16_t ynr_rnr_center_coorv;
     uint16_t ynr_rnr_center_coorh;
     // YNR_2700_RNR_MAX_R  (0x000c)
     uint8_t ynr_localgain_adj;
     uint16_t ynr_localgain_adj_thresh;
     // YNR_2700_LOWNR_CTRL0 (0x0010)
     uint16_t ynr_low_bf_inv[2];
     // YNR_2700_LOWNR_CTRL1  (0x0014)
     uint8_t ynr_low_peak_supress;
     uint16_t ynr_low_thred_adj;
     // YNR_2700_LOWNR_CTRL2 (0x0018)
     uint16_t ynr_low_dist_adj;
     uint16_t ynr_low_edge_adj_thresh;
     // YNR_2700_LOWNR_CTRL3 (0x001c)
     uint8_t ynr_low_bi_weight;
     uint8_t ynr_low_weight;
     uint16_t ynr_low_center_weight;
     // YNR_2700_HIGHNR_CTRL0 (0x0020)
     uint8_t ynr_hi_min_adj;
     uint16_t ynr_high_thred_adj;
     // YNR_2700_HIGHNR_CTRL1  (0x0024)
     uint8_t ynr_high_retain_weight;
     uint8_t ynr_hi_edge_thed;
     // YNR_2700_HIGHNR_BASE_FILTER_WEIGHT  (0x0028)
     uint8_t ynr_base_filter_weight[3];
     // YNR_2700_HIGHNR_BASE_FILTER_WEIGHT  (0x002c)
     uint32_t ynr_frame_full_size;
     uint16_t ynr_lbf_weight_thres;
     // YNR_2700_GAUSS1_COEFF  (0x0030)
     uint16_t ynr_low_gauss1_coeff[3];
     // YNR_2700_GAUSS2_COEFF  (0x0034)
     uint16_t ynr_low_gauss2_coeff[3];
     // YNR_2700_DIRECTION_W_0_3  (0x0038 - 0x003c)
     uint8_t ynr_direction_weight[8];
     // YNR_2700_SGM_DX_0_1 (0x0040 - 0x0060)
     uint16_t ynr_luma_points_x[17];
     // YNR_2700_LSGM_Y_0_1 (0x0070- 0x0090)
     uint16_t ynr_lsgm_y[17];
     // YNR_2700_HSGM_Y_0_1 (0x00a0- 0x00c0)
     uint16_t ynr_hsgm_y[17];
     // YNR_2700_RNR_STRENGTH03 (0x00d0- 0x00e0)
     uint16_t ynr_rnr_strength[17];
 } RK_YNR_Fix_V3_t;
```

<!-- Source EN PDF p.251; unit 2810 -->

【メンバー】

<!-- Source EN PDF p.252; unit 2811 -->

| メンバー名 | ビット幅(整数)。 決定版) | 説明 |
|---|---|---|
| ynr_low_bf_inv[0] | 5.9 | 不正な力を制御するために使用される、このレジスタ構成の値を反比して、値が小さくなると、不正な力が大きい。 512 の値は 1x の消毒力および 256 は 2x の消毒力を意味します。 値範囲:[1,16383] |
| ynr_low_bf[1] | 5.9 | 減衰強度を制御するには、このレジスタのために構成されている値速度の往復に注意を払ってください。そのため、値が低下し、劣化強度が大きいです。 512 の値は 1x の消毒と 256 は 2x の減衰の努力を表します |
| ynr_low_thred_adj | 5.6 | 低周波軟骨の調整力、低周波騒音低減力が向上しました。 値範囲:[0, 2047] |
| ynr_low_peak_supress | 1.7 | 大きい分離された騒音が取除かれる力、より高い価値、より強い力を制御して下さい。 値範囲: [0, 128] |
| ynr_low_edge_adj_thresh | 11.0 | 調整係数の閾値が小さいプロットのエッジ検出のために、調整係数で取ることができる最大値を制限するために使用されます。 値範囲:[1, 1024] |
| ynr_low_center_weight | 1.10 | 5x5の両側のあるろ過の間に中心ポイントの重量は、価値をより小さい、より強い騒音低減をです。 値範囲:[1, 1024] |
| sw_ynr_lbf_weight_thres | 10.0 | 5x5の両側フィルタリング値を制限するために使用される重量は、低周波ノイズリダクションを弱める値が高くなります。 値範囲: [0, 1023] |
| ynr_low_dist_adj | 7.2 | 側面フィルター間隔の重量の調節の要因 値範囲:[1, 511] |
| ynr_low_weight | 1.7 | 高周波減衰率の低下が低周波の減少を強力にする値が高い。 値範囲: [0, 128] |
| ynr_low_gauss1_coeff[3] | 1.8 | 元のグラフのGausianフィルタリング用のフィルタカーネルの重み範囲は[0, 256] |
| ynr_low_gauss2_coeff[3] | 1.8 | Gaussian フィルターカーネル重量は、Gausian フィルタリング結果の両側フィルター [0, 256] の範囲 |

<!-- Source EN PDF p.253; unit 2812 -->

| メンバー名 | ビット幅(整数)。 決定版) | 説明 |
|---|---|---|
| ynr_low_bi_weight | 1.7 | ソフトなしきい値処理で用いられる最初のバイラルフィルタ重量、値が高いほど、ノイズ低減が大きい。 値範囲: [0, 128] |
| ynr_base_filter_weight[3] | 1.6 | 方向フィルター値範囲の係数:[0, 64] |
| ynr_high_thred_adj | 5.6 | 値が高いほど、高周波数ノイズ低減の強度が大きい。 値範囲 [0, 2047] |
| ynr_high_retain_weight | 1.7 | 高頻度の減衰重量は、この値が保持される高周波コンポーネントの割合を表すので、値が高いほど、ノイズ低減が弱くなります。 値範囲 [0, 128] |
| ynr_direction_weight[8] | 1.4 | 特定の方向の値を大きくすると、その方向に沿ってノイズ低減が強くなります。 値範囲 [0,16] |
| ynr_hi_min_adj | 0.6 | すべての分散値の比率は、最小の分散値、値が大きいほど、エッジをシャープにします。 値範囲 [6,60] |
| ynr_hi_edge_thed | 10.0 | しきい値が小さくなると、高周波騒音低減が大きくなります。 値範囲 [0,1023] |
| ynr_rnr_max_r | 14.0 | 放射ノイズ低減強度を調整するために使用され、最初の9ビットはマンティッサMであり、最後の5ビットは指数関数的なE値範囲[1, 16383]である1/((rows/2)^2+(cols/2)^2)の値を格納するために使用されます。 |
| ynr_rnr_strength[17] | 4.4 | 放射ノイズ低減力を制御するために使用される、合計17のデータポイント、16セグメントに分割され、画像の中央点から4角まで劣化強度を表しています。 値範囲 [0, 15] |
| ynr_global_gain | 6.4 | 外部に構成されたグローバルゲインは、YNRの騒音低減強度をコントロールし、値が高いため、ノイズ低減力が向上します。 値範囲 [0, 1023] |

<!-- Source EN PDF p.254; unit 2813 -->

| メンバー名 | ビット幅(整数)。 決定版) | 説明 |
|---|---|---|
| ynr_global_gain_alpha | 1.3 | ゲインモジュールと外部構成のゲイン値で渡されたゲイン値の比率を制御し、外部グローバルゲインを使用する値が大きい。 値範囲 [0, 8] |
| ynr_bft3x3_bypass | 1 | 3x3 の両側のあるろ過を 1 つの値範囲 0 か 1 に置いたとき消して下さい |
| ynr_lbft5x5_bypass | 1 | 1つの値範囲0か1に置かれる場合5x5の両側のあるろ過を断って下さい |
| ynr_lgft3x3_bypass | 1 | 1 の場合、3x3 ガウス フィルターをオフにします。 |
| ynr_flt1x1_bypass | 1 | 1 のとき、低頻度の柔らかいしきい値処理の価値範囲 0 か 1 を消して下さい |
| ynr_sft5x5_bypass | 1 | 5つの値範囲0または1である場合、1x5の高周波ノイズキャンセレーションをオフにします |

<!-- Source EN PDF p.254; unit 2814 -->

9.4.4.25  rk_aiq_ynr_strength_v3_t

<!-- Source EN PDF p.254; unit 2815 -->

【説明】 ノイズ除去モジュールのノイズ除去強度構成構造を定義します。

<!-- Source EN PDF p.254; unit 2816 -->

【定義】

<!-- Source EN PDF p.254; unit 2817 -->

```text
 typedef struct rk_aiq_ynr_strength_v3_s {
     rk_aiq_uapi_sync_t sync;
     float percent;
     bool strength_enable;
 } rk_aiq_ynr_strength_v3_t;
```

<!-- Source EN PDF p.254; unit 2818 -->

【メンバー】

<!-- Source EN PDF p.254; unit 2819 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期、非同期モードの選択については、「概要/API の説明」セクションを参照してください。 |
| パーセント | ノイズ除去の強度。値の範囲は 0.0 ～ 1.0 です。 |

<!-- Source EN PDF p.254; unit 2820 -->

9.4.4.26  rk_aiq_cnr_attrib_v2_t

<!-- Source EN PDF p.254; unit 2821 -->

【説明】 ノイズ除去モジュールのパラメータを定義します

<!-- Source EN PDF p.254; unit 2822 -->

【定義】

<!-- Source EN PDF p.255; unit 2823 -->

```text
 typedef struct rk_aiq_cnr_attrib_v2_s {
     rk_aiq_uapi_sync_t sync;
     AcnrV2_OPMode_t eMode;
     Acnr_Auto_Attr_V2_t stAuto;
     Acnr_Manual_Attr_V2_t stManual;
 } rk_aiq_cnr_attrib_v2_t;
```

<!-- Source EN PDF p.255; unit 2824 -->

【メンバー】

<!-- Source EN PDF p.255; unit 2825 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期、非同期モードの選択については、「概要/API の説明」セクションを参照してください。 |
| eMode | CNR ノイズ除去モジュール モード |
| stAuto | CNR ノイズ除去モジュールの自動モードのパラメータ |
| stManual | CNR ノイズ除去モジュールの手動モードのパラメータ |

<!-- Source EN PDF p.255; unit 2826 -->

9.4.4.27  AcnrV2_OPMode_t

<!-- Source EN PDF p.255; unit 2827 -->

【説明】 ノイズ除去モジュールのモードプロパティを定義します。

<!-- Source EN PDF p.255; unit 2828 -->

【定義】

<!-- Source EN PDF p.255; unit 2829 -->

```text
 typedef enum AcnrV2_OPMode_e {
     ACNRV2_OP_MODE_INVALID           = 0,
     ACNRV2_OP_MODE_AUTO              = 1,
     ACNRV2_OP_MODE_MANUAL            = 2,
     ACNRV2_OP_MODE_REG_MANUAL        = 3,
     ACNRV2_OP_MODE_MAX
 } AcnrV2_OPMode_t;
```

<!-- Source EN PDF p.255; unit 2830 -->

【メンバー】

<!-- Source EN PDF p.255; unit 2831 -->

| メンバー名 | 説明 |
|---|---|
| ACNRV2_OP_MODE_INVALID | UV ドメイン CNR ノイズ除去モジュール無効モード |
| ACNRV2_OP_MODE_AUTO | UV ドメイン CNR ノイズ除去モジュール自動モード |
| ACNRV2_OP_MODE_MANUAL | CNR の denoising モジュールの手動モードのための紫外線ドメイン Algorithm の設定 |
| ACNRV2_OP_MODE_REG_MANUAL | CNR のデノイズ モジュールの手動モードのための紫外線ドメイン レジスタの設定 |
| ACNRV2_OP_MODE_MAX | 紫外線ドメインCNRの消毒モジュールモード最大は無効なモードです |

<!-- Source EN PDF p.256; unit 2832 -->

9.4.4.28  Acnr_Auto_Attr_V2_t

<!-- Source EN PDF p.256; unit 2833 -->

【説明】 ノイズ除去モジュールの自動プロパティを定義します。

<!-- Source EN PDF p.256; unit 2834 -->

【定義】

<!-- Source EN PDF p.256; unit 2835 -->

```text
 typedef struct Acnr_Auto_Attr_V2_s
 {
     all ISO params and select param
 RK_CNR_Params_V2_t stParams;
     RK_CNR_Params_V2_Select_t stSelect;
 } Acnr_Auto_Attr_V2_t;
```

<!-- Source EN PDF p.256; unit 2836 -->

【メンバー】

<!-- Source EN PDF p.256; unit 2837 -->

| メンバー名 | 説明 |
|---|---|
| stParams | CNR モジュールの各 ISO はアルゴリズム属性パラメータに対応します |
| stSelect | CNR モジュールは属性パラメータを計算します。 |

<!-- Source EN PDF p.256; unit 2838 -->

9.4.4.29  Acnr_Manual_Attr_V2_t

<!-- Source EN PDF p.256; unit 2839 -->

【説明】 ノイズ除去モジュールの手動プロパティを定義します。

<!-- Source EN PDF p.256; unit 2840 -->

【定義】

<!-- Source EN PDF p.256; unit 2841 -->

```text
 typedef struct Acnr_Manual_Attr_V2_s
 {
     RK_CNR_Params_V2_Select_t stSelect;
 RK_CNR_Fix_V2_t stFix;
 } Acnr_Manual_Attr_V2_t;
```

<!-- Source EN PDF p.256; unit 2842 -->

【メンバー】

<!-- Source EN PDF p.256; unit 2843 -->

| メンバー名 | 説明 |
|---|---|
| stSelect | アルゴリズムパラメータ値 |
| stSelect | レジスタ値 |

<!-- Source EN PDF p.257; unit 2844 -->

9.4.4.30  RK_CNR_Params_V2_t

<!-- Source EN PDF p.257; unit 2845 -->

【説明】 ノイズ除去モジュールの自動モードと、対応する ISO アルゴリズム属性パラメータを定義します。

<!-- Source EN PDF p.257; unit 2846 -->

【定義】

<!-- Source EN PDF p.257; unit 2847 -->

```text
 typedef struct RK_CNR_Params_V2_s
 {
     int enable;
     float iso[RK_CNR_V2_MAX_ISO_NUM];
     int hf_bypass[RK_CNR_V2_MAX_ISO_NUM];
     int lf_bypass[RK_CNR_V2_MAX_ISO_NUM];
     // gain
     float global_gain[RK_CNR_V2_MAX_ISO_NUM];
     float global_gain_alpha[RK_CNR_V2_MAX_ISO_NUM];
     float local_gain_scale[RK_CNR_V2_MAX_ISO_NUM];
     // strength adj by gain
     int gain_adj_strength_ratio[RK_CNR_V2_MAX_ISO_NUM]
 [RKCNR_V2_SGM_ADJ_TABLE_LEN];
     //
     float color_sat_adj[RK_CNR_V2_MAX_ISO_NUM];
     float color_sat_adj_alpha[RK_CNR_V2_MAX_ISO_NUM];
     // step1
     // median filter
     float hf_spikes_reducion_strength[RK_CNR_V2_MAX_ISO_NUM];
     // bilateral filter
     float hf_denoise_strength[RK_CNR_V2_MAX_ISO_NUM];
     float hf_color_sat[RK_CNR_V2_MAX_ISO_NUM];
     float hf_denoise_alpha[RK_CNR_V2_MAX_ISO_NUM];
     int  hf_bf_wgt_clip[RK_CNR_V2_MAX_ISO_NUM];
```

<!-- Source EN PDF p.257; unit 2848 -->

```text
     // step2
     // median filter
     float thumb_spikes_reducion_strength[RK_CNR_V2_MAX_ISO_NUM];
     // bilateral filter
     float thumb_denoise_strength[RK_CNR_V2_MAX_ISO_NUM];
     float thumb_color_sat[RK_CNR_V2_MAX_ISO_NUM];
     // step3
     // bilateral filter
     float lf_denoise_strength[RK_CNR_V2_MAX_ISO_NUM];
     float lf_color_sat[RK_CNR_V2_MAX_ISO_NUM];
     float lf_denoise_alpha[RK_CNR_V2_MAX_ISO_NUM];
     // bilateral filter kernels
     float kernel_5x5[5];
 } RK_CNR_Params_V2_t;
```

<!-- Source EN PDF p.258; unit 2849 -->

【メンバー】

<!-- Source EN PDF p.259; unit 2850 -->

| パラメータ名 | 変数 タイプ | パラメータの説明 |
|---|---|---|
| 有効にする | デバッグパラメータ | モジュールスイッチが有効になっています。 1: モジュールは、0:モジュールが閉鎖されます。 |
| イソ | デバッグパラメータ | 異なる ISO ギアは、異なるデバッグ パラメーターに対応します。現在、13 個のギアのみがサポートされています。 |
| hf_bypass | デバッグパラメータ | 高周波ノイズ低減バイパス。 0: バイパスなし、1: バイパス。 |
| lf_bypass | デバッグパラメータ | 低周波ノイズ低減バイパス。0:バイパスなし、1:バイパス。 |
| global_gain | デバッグパラメータ | CNRはローカルモードとグローバルモードの補間強度の設定を廃止します。 一般的に、デフォルト値が使われ、ローカルゲインメソッドは設定なしで使用されます。 値範囲は0.0〜64.0で、デフォルト値は1です。 |
| global_gain_alpha | デバッグパラメータ | CNRはローカルモードとグローバルモードの補間強度の設定を廃止します。 一般的に、デフォルト値が使われ、ローカルゲインメソッドは設定なしで使用されます。 値範囲は0.01.0で、デフォルト値は0です。 |
| global_gain_scale | デバッグパラメータ | CNR のノイズ強度を増幅するには、デフォルト値が一般的に使用され、調整が容易ではありません。 値範囲は 0, 128, デフォルト値は 1 です。 |
| gain_adj_strength_ratio | デバッグパラメータ | ローカルゲイン値に基づいてフィルタ強度を調整します。 値が下がると、ノイズ除去がより強くなります。 値範囲は [1, 255] で、デフォルト値は 255 です。 |
| color_sat_adj | デバッグパラメータ | 勾配調整、1〜255に基づいて両側フィルタリングのUV比。 値が小さくなると、色ノイズ除去が向上します。 有効な値: [1, 255]. デフォルト値は40です。 |
| color_sat_adj_alpha | デバッグパラメータ | color_sat_adj 調整された比率。 値が高ければ、色のノイズ除去が向上します。 値範囲は0, 1.0です。 デフォルト値は0.8です。 |
| hf_spikes_reducion_strength | デバッグパラメータ | 高周波媒体のフィルタ強度。 値が高ければ、より強いのは、フィルタリングのメディアンです。 値範囲は0, 1.0です。 デフォルト値は0.5です。 |

<!-- Source EN PDF p.260; unit 2851 -->

| パラメータ名 | 変数 タイプ | パラメータの説明 |
|---|---|---|
| hf_denoise_strength | デバッグパラメータ | 高頻度の両側のあるフィルター強度。 値が高ければ、色のノイズ除去が向上します。 値範囲は[1,1023]です。 デフォルト値は10です。 |
| hf_color_sat | デバッグパラメータ | 高周波両面フィルタリング用UVスケール係数 値が下がると、色彩の飽和が低下します。 値範囲は0.0,7.9です。 デフォルト値は1.5です。 |
| hf_denoise_alpha | デバッグパラメータ | 高周波バイラルフィルタの中央点の重み。 有効な値: 0.0、1.0。 デフォルト値は 0 です。 |
| hf_bf_wgt_clip | デバッグパラメータ | 頻度が高いのに最低の消毒。 値が高ければ、デノワーズが強い。 値範囲は 0, 255 です。 デフォルト値は 0 です。 |
| thumb_spikes_reducion_strength | デバッグパラメータ | サムネイルの媒体のフィルタ強度。 値が高ければ、より強いのは、フィルタリングのメディアンです。 有効な値: 0.0、1.0。 デフォルト値は0.5です。 |
| thumb_denoise_strength | デバッグパラメータ | サムネイルの両側のあるフィルター強度。 値が高ければ、色のノイズ除去が向上します。 値範囲は[1,1023]です。 デフォルト値は8です。 |
| thumb_color_sat | デバッグパラメータ | サムネイル両面フィルタリングのUVスケール係数、色彩度低下。 値範囲は0.0,7.9です。 デフォルト値は4です。 |
| lf_denoise_strength | デバッグパラメータ | 低い頻度両側のあるろ過の強度。 値が高ければ、色のノイズ除去が向上します。 値範囲は[1,1023]です。 デフォルト値は8です。 |
| lf_color_sat | デバッグパラメータ | 高周波二国間フィルタリングのUV比は、 値が下がると、色彩の飽和が低下します。 値範囲は0.0,7.9です。 デフォルト値は4です。 |
| lf_denoise_alpha | デバッグパラメータ | 低い周波数の両側フィルターの中心ポイントの重量。 有効な値: 0.0、1.0。 デフォルト値は0.5です。 |
| kernel_5x5 | デバッグパラメータ | 5x5 バイラテラル フィルター コア。 |

<!-- Source EN PDF p.261; unit 2852 -->

9.4.4.31  RK_CNR_Params_V2_Select_t

<!-- Source EN PDF p.261; unit 2853 -->

【説明】 ノイズ除去モジュールのマニュアルモードアルゴリズムプロパティを定義します。

<!-- Source EN PDF p.261; unit 2854 -->

【定義】

<!-- Source EN PDF p.261; unit 2855 -->

```text
 typedef struct RK_CNR_Params_V2_Select_s
 {
     int enable;
     // bypass
     int hf_bypass;
     int lf_bypass;
     // gain
     // gain
     float global_gain;
     float global_gain_alpha;
     float local_gain_scale;
     // strength adj by gain
     int gain_adj_strength_ratio[RKCNR_V2_SGM_ADJ_TABLE_LEN];
     //
     float color_sat_adj;
     float color_sat_adj_alpha;
     // step1
     // median filter
     float hf_spikes_reducion_strength;
     // bilateral filter
     float hf_denoise_strength;
     float hf_color_sat;
     float hf_denoise_alpha;
     int hf_bf_wgt_clip;
     // step2
     // median filter
     float thumb_spikes_reducion_strength;
     // bilateral filter
     float thumb_denoise_strength;
     float thumb_color_sat;
     // step3
     // bilateral filter
     float lf_denoise_strength;
     float lf_color_sat;
     float lf_denoise_alpha;
     // bilateral filter kernels
     float kernel_5x5[5];
 } RK_CNR_Params_V2_Select_t;
```

<!-- Source EN PDF p.262; unit 2856 -->

【メンバー】

<!-- Source EN PDF p.263; unit 2857 -->

| パラメータ名 | 変数 タイプ | パラメータの説明 |
|---|---|---|
| 有効にする | デバッグパラメータ | モジュールスイッチが有効になっています。 1: モジュールは、0:モジュールが閉鎖されます。 |
| イソ | デバッグパラメータ | 異なる ISO ギアは、異なるデバッグ パラメーターに対応します。現在、13 個のギアのみがサポートされています。 |
| hf_bypass | デバッグパラメータ | 高周波ノイズ低減バイパス。 0: バイパスなし、1: バイパス。 |
| lf_bypass | デバッグパラメータ | 低周波ノイズ低減バイパス。0:バイパスなし、1:バイパス。 |
| global_gain | デバッグパラメータ | CNRはローカルモードとグローバルモードの補間強度の設定を廃止します。 一般的に、デフォルト値が使われ、ローカルゲインメソッドは設定なしで使用されます。 値範囲は0.0〜64.0で、デフォルト値は1です。 |
| global_gain_alpha | デバッグパラメータ | CNRはローカルモードとグローバルモードの補間強度の設定を廃止します。 一般的に、デフォルト値が使われ、ローカルゲインメソッドは設定なしで使用されます。 値範囲は0.01.0で、デフォルト値は0です。 |
| global_gain_scale | デバッグパラメータ | CNR のノイズ強度を増幅するには、デフォルト値が一般的に使用され、調整が容易ではありません。 値範囲は 0, 128, デフォルト値は 1 です。 |
| gain_adj_strength_ratio | デバッグパラメータ | ローカルゲイン値に基づいてフィルタ強度を調整します。 値が下がると、ノイズ除去がより強くなります。 値範囲は [1, 255] で、デフォルト値は 255 です。 |
| color_sat_adj | デバッグパラメータ | 勾配調整、1〜255に基づいて両側フィルタリングのUV比。 値が小さくなると、色ノイズ除去が向上します。 有効な値: [1, 255]. デフォルト値は40です。 |
| color_sat_adj_alpha | デバッグパラメータ | color_sat_adj 調整された比率。 値が高ければ、色のノイズ除去が向上します。 値範囲は0, 1.0です。 デフォルト値は0.8です。 |
| hf_spikes_reducion_strength | デバッグパラメータ | 高周波媒体のフィルタ強度。 値が高ければ、より強いのは、フィルタリングのメディアンです。 値範囲は0, 1.0です。 デフォルト値は0.5です。 |

<!-- Source EN PDF p.264; unit 2858 -->

| パラメータ名 | 変数 タイプ | パラメータの説明 |
|---|---|---|
| hf_denoise_strength | デバッグパラメータ | 高頻度の両側のあるフィルター強度。 値が高ければ、色のノイズ除去が向上します。 値範囲は[1,1023]です。 デフォルト値は10です。 |
| hf_color_sat | デバッグパラメータ | 高周波両面フィルタリング用UVスケール係数 値が下がると、色彩の飽和が低下します。 値範囲は0.0,7.9です。 デフォルト値は1.5です。 |
| hf_denoise_alpha | デバッグパラメータ | 高周波バイラルフィルタの中央点の重み。 有効な値: 0.0、1.0。 デフォルト値は 0 です。 |
| hf_bf_wgt_clip | デバッグパラメータ | 頻度が高いのに最低の消毒。 値が高ければ、デノワーズが強い。 値範囲は 0, 255 です。 デフォルト値は 0 です。 |
| thumb_spikes_reducion_strength | デバッグパラメータ | サムネイルの媒体のフィルタ強度。 値が高ければ、より強いのは、フィルタリングのメディアンです。 有効な値: 0.0、1.0。 デフォルト値は0.5です。 |
| thumb_denoise_strength | デバッグパラメータ | サムネイルの両側のあるフィルター強度。 値が高ければ、色のノイズ除去が向上します。 値範囲は[1,1023]です。 デフォルト値は8です。 |
| thumb_color_sat | デバッグパラメータ | サムネイル両面フィルタリングのUVスケール係数、色彩度低下。 値範囲は0.0,7.9です。 デフォルト値は4です。 |
| lf_denoise_strength | デバッグパラメータ | 低い頻度両側のあるろ過の強度。 値が高ければ、色のノイズ除去が向上します。 値範囲は[1,1023]です。 デフォルト値は8です。 |
| lf_color_sat | デバッグパラメータ | 高周波二国間フィルタリングのUV比は、 値が下がると、色彩の飽和が低下します。 値範囲は0.0,7.9です。 デフォルト値は4です。 |
| lf_denoise_alpha | デバッグパラメータ | 低い周波数の両側フィルターの中心ポイントの重量。 有効な値: 0.0、1.0。 デフォルト値は0.5です。 |
| kernel_5x5 | デバッグパラメータ | 5x5 バイラテラル フィルター コア。 |

<!-- Source EN PDF p.265; unit 2859 -->

9.4.4.32  RK_CNR_Fix_V2_t

<!-- Source EN PDF p.265; unit 2860 -->

【説明】 ノイズ除去モジュールのマニュアルモードレジスタ設定を定義します。

<!-- Source EN PDF p.265; unit 2861 -->

【定義】

<!-- Source EN PDF p.265; unit 2862 -->

```text
 typedef struct RK_CNR_Fix_V2_s {
     //ISP_CNR_2800_CTRL
     uint8_t cnr_thumb_mix_cur_en;
     uint8_t cnr_lq_bila_bypass;
     uint8_t cnr_hq_bila_bypass;
     uint8_t cnr_exgain_bypass;
     uint8_t cnr_en_i;
     // ISP_CNR_2800_EXGAIN
     uint8_t cnr_global_gain_alpha;
     uint16_t cnr_global_gain;
     // ISP_CNR_2800_GAIN_PARA
     uint8_t cnr_gain_iso;
     uint8_t cnr_gain_offset;
     uint8_t cnr_gain_1sigma;
     // ISP_CNR_2800_GAIN_UV_PARA
     uint8_t cnr_gain_uvgain1;
     uint8_t cnr_gain_uvgain0;
     // ISP_CNR_2800_LMED3
     uint8_t cnr_lmed3_alpha;
     // ISP_CNR_2800_LBF5_GAIN
     uint8_t cnr_lbf5_gain_y;
     uint8_t cnr_lbf5_gain_c;
     // ISP_CNR_2800_LBF5_WEITD0_4
     uint8_t cnr_lbf5_weit_d[5];
     // ISP_CNR_2800_HMED3
     uint8_t cnr_hmed3_alpha;
     // ISP_CNR_2800_HBF5
     uint8_t cnr_hbf5_weit_src;
     uint8_t cnr_hbf5_min_wgt;
     uint16_t cnr_hbf5_sigma;
     // ISP_CNR_2800_LBF3
     uint8_t cnr_lbf5_weit_src;
     uint16_t cnr_lbf3_sigma;
     //ISP_CNR_2800_SIGMA0-SIGMA3
     uint8_t cnr_sigma_y[13];
 } RK_CNR_Fix_V2_t;
```

<!-- Source EN PDF p.266; unit 2863 -->

【メンバー】

<!-- Source EN PDF p.267; unit 2864 -->

| パラメータ名 | パラメータの説明 |
|---|---|
| cnr_thumb_mix_cur_en | 現在のフレームのサムネイルは、前の画像の有効信号と混合されます。1'b1:mix は 1'b0:mix が無効になっています。読み戻す表示レジスタです。 |
| cnr_lq_bila_bypass | 低周波二国間3x3フィルターバイパスは信号1'b1を有効にします:バイパスは有効です、out_dataはこの3x3フィルターのin_dataを等しい。 1'b0: バイパスは無効です。 読み戻す表示レジスタです。 |
| cnr_hq_bila_bypass | 高周波数5x5の両側フィルターバイパス信号1:バイパスは有効です、out_dataはこの5x5フィルターでin_dataを等しくします。 0: バイパスは無効です。 読み戻す表示レジスタです。 |
| cnr_exgain_bypass | sw_cnr_exgain_bypass 外部ゲインバイパスは信号1を有効にします。バイパスが有効で、外部ゲイン値はsw_cnr_egain_mux 0で固定されます:バイパスは無効になり、外部ゲインが使用されます。 現在のバージョンでは、無効化を迂回するサポートは行いません。 読み戻す表示レジスタです。 |
| cnr_en_i | CNR モジュール イネーブル信号 1: イネーブル。 0: 無効 |
| cnr_global_gain | CNRはローカルモードとグローバルモードの補間強度の設定を廃止します。 一般的に、デフォルト値が使われ、ローカルゲインメソッドは設定なしで使用されます。 値範囲は0.0〜64.0で、デフォルト値は1です。 |
| cnr_global_gain_alpha | CNRはローカルモードとグローバルモードの補間強度の設定を廃止します。 一般的に、デフォルト値が使われ、ローカルゲインメソッドは設定なしで使用されます。 値範囲は0.01.0で、デフォルト値は0です。 |
| cnr_gain_iso | 外部ゲインを増幅します。範囲は 0 ～ 128 です。 |
| cnr_gain_offset | 利益口径測定の低いパス フィルターの利益相殺、0~16の範囲 |
| cnr_gain_1sigma | ゲイン校正でハイパスフィルターの出力データを増幅する |
| cnr_gain_uvgain1 | UVゲインパラメータ1 |
| cnr_gain_uvgain0 | UVゲインパラメータ0 |
| cnr_lmed3_alpha | 0~16から及ぶ低頻度の中央フィルターのin_dataの重量、 |
| cnr_lbf5_gain_y; | lbf5x5 バイラテラル フィルターの Y ゲイン |
| cnr_lbf5_gain_c; | lbf5x5バイラテラルフィルターのUVゲイン |
| cnr_lbf5_weit_d[0] | pix12 の空間重み、範囲は 1 ～ 128 |

<!-- Source EN PDF p.268; unit 2865 -->

| パラメータ名 | パラメータの説明 |
|---|---|
| cnr_lbf5_weit_d[1] | pix7,11,13,17の空間重み、範囲は0~128です。 |
| cnr_lbf5_weit_d[2] | pix6,8,16,18 の空間重み、範囲は 0~128 |
| cnr_lbf5_weit_d[3] | 距離 4 または 5 の空間重み、範囲 0 ～ 128 |
| cnr_lbf5_weit_d[4] | pix0,4,20,24 空間重み、範囲 0 ～ 128 |
| cnr_hmed3_alpha | in_dataは0~16から及ぶ高周波中子フィルターの重くします |
| cnr_hbf5_weit_src | 0~128からのhbf5x5のin_dataの重量は範囲をおおいます |
| cnr_hbf5_min_wgt | hbf5x5 weit_rの低い限界 |
| cnr_hbf5_sigma | hbf5x5のシグマ値 |
| cnr_lbf5_weit_src | lbf3x3のin_dataの重量は0~128からの範囲です |
| cnr_lbf3_sigma | lbf3x3のシグマ値 |

<!-- Source EN PDF p.268; unit 2866 -->

9.4.4.33  rk_aiq_cnr_strength_v2_t

<!-- Source EN PDF p.268; unit 2867 -->

【説明】 ノイズ除去モジュールのノイズ除去強度構成構造を定義します。

<!-- Source EN PDF p.268; unit 2868 -->

【定義】

<!-- Source EN PDF p.268; unit 2869 -->

```text
 typedef struct rk_aiq_cnr_strength_v2_s {
     rk_aiq_uapi_sync_t sync;
     float percent;
 } rk_aiq_cnr_strength_v2_t;
```

<!-- Source EN PDF p.268; unit 2870 -->

【メンバー】

<!-- Source EN PDF p.268; unit 2871 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期、非同期モードの選択については、「概要/API の説明」セクションを参照してください。 |
| パーセント | ノイズ除去の強度。値の範囲は 0.0 ～ 1.0 です。 |

<!-- Source EN PDF p.268; unit 2872 -->

### 9.5 BLC {#95---blc}

<!-- Source EN PDF p.268; unit 2873 -->

#### 9.5.1 機能の説明 {#951--description-of-the-feature}

<!-- Source EN PDF p.268; unit 2874 -->

#### 9.5.2 機能レベルの API リファレンス {#952--functional-level-api-reference}

<!-- Source EN PDF p.268; unit 2875 -->

9.5.2.1  rk_aiq_user_api2_ablc_SetAttrib

<!-- Source EN PDF p.269; unit 2876 -->

【説明】 blcパラメータプロパティを設定します。

<!-- Source EN PDF p.269; unit 2877 -->

【文法】

<!-- Source EN PDF p.269; unit 2878 -->

```text
 XCamReturn
 rk_aiq_user_api2_ablc_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_blc_attrib_t *attr);
```

<!-- Source EN PDF p.269; unit 2879 -->

【パラメータ】

<!-- Source EN PDF p.269; unit 2880 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | blc パラメータ属性 | 入力 |

<!-- Source EN PDF p.269; unit 2881 -->

【戻り値】

<!-- Source EN PDF p.269; unit 2882 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.269; unit 2883 -->

【要件】

<!-- Source EN PDF p.269; unit 2884 -->

ヘッダファイル: rk_aiq_user_api2_ablc.h、RkAiqHandleInt.h、rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.269; unit 2885 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.269; unit 2886 -->

9.5.2.2  rk_aiq_user_api2_ablc_GetAttrib

<!-- Source EN PDF p.269; unit 2887 -->

【説明】 BLCパラメータのプロパティを取得します

<!-- Source EN PDF p.269; unit 2888 -->

【文法】

<!-- Source EN PDF p.269; unit 2889 -->

```text
 XCamReturn
 rk_aiq_user_api2_ablc_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_blc_attrib_t *attr);
```

<!-- Source EN PDF p.269; unit 2890 -->

【パラメータ】

<!-- Source EN PDF p.269; unit 2891 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | blc パラメータ属性 | 入力 |

<!-- Source EN PDF p.270; unit 2892 -->

【戻り値】

<!-- Source EN PDF p.270; unit 2893 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.270; unit 2894 -->

【要件】

<!-- Source EN PDF p.270; unit 2895 -->

ヘッダファイル: rk_aiq_user_api2_ablc.h、RkAiqHandleInt.h、rk_aiq_user_api2_sysctl.h

<!-- Source EN PDF p.270; unit 2896 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.270; unit 2897 -->

#### 9.5.3 モジュールレベルの API データ型 {#953--module-level-api-data-types}

<!-- Source EN PDF p.270; unit 2898 -->

9.5.3.1  rk_aiq_blc_attrib_t

<!-- Source EN PDF p.270; unit 2899 -->

【説明】 BLCモジュールパラメータ

<!-- Source EN PDF p.270; unit 2900 -->

【定義】

<!-- Source EN PDF p.270; unit 2901 -->

```text
 typedef struct rk_aiq_blc_attrib_s {
     rk_aiq_uapi_sync_t sync;
     AblcOPMode_t eMode;
     AblcParams_t stBlc0Auto;
     AblcParams_t stBlc1Auto;
     AblcManualAttr_t stBlc0Manual;
     AblcManualAttr_t stBlc1Manual;
 } rk_aiq_blc_attrib_t;
```

<!-- Source EN PDF p.270; unit 2902 -->

【メンバー】

<!-- Source EN PDF p.270; unit 2903 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期、非同期モードの選択については、「概要/API の説明」セクションを参照してください。 |
| eMode | BLCモジュールモード |
| stBlc0Auto | blc0自動モードパラメータ |
| stBlc0Manual | blc0 マニュアルモードパラメータ |
| stBlc1Auto | blc1 自動モードパラメータ |
| stBlc1Manual | blc1 マニュアルモードパラメータ |

<!-- Source EN PDF p.271; unit 2904 -->

9.5.3.2  AblcOPMode_t

<!-- Source EN PDF p.271; unit 2905 -->

【説明】 ノイズ除去モジュールのモードプロパティを定義します。

<!-- Source EN PDF p.271; unit 2906 -->

【定義】

<!-- Source EN PDF p.271; unit 2907 -->

```text
 typedef enum AblcOPMode_e {
     ABLC_OP_MODE_OFF         = 0,
     ABLC_OP_MODE_AUTO             = 1,
     ABLC_OP_MODE_MANUAL           = 2,
     ABLC_OP_MODE_MAX
 } AblcOPMode_t;
```

<!-- Source EN PDF p.271; unit 2908 -->

【メンバー】

<!-- Source EN PDF p.271; unit 2909 -->

| メンバー名 | 説明 |
|---|---|
| ABLC_OP_MODE_OFF | BLCモジュール無効モード |
| ABLC_OP_MODE_AUTO | BLCモジュール自動モード |
| ABLC_OP_MODE_MANUAL | BLCモジュールのマニュアルモードのアルゴリズム設定 |
| ABLC_OP_MODE_MAX | BLC モジュール モードの最大値。これは無効なモードです。 |

<!-- Source EN PDF p.271; unit 2910 -->

9.5.3.3  AblcParams_t

<!-- Source EN PDF p.271; unit 2911 -->

【説明】 BLCモジュール自動モードパラメータ

<!-- Source EN PDF p.271; unit 2912 -->

【定義】

<!-- Source EN PDF p.271; unit 2913 -->

```text
 typedef struct AblcParams_s {
     bool enable;
     int len;
     float* iso;
     float* blc_r;
     float* blc_gr;
     float* blc_gb;
     float* blc_b;
 } AblcParams_t;
```

<!-- Source EN PDF p.271; unit 2914 -->

【メンバー】

<!-- Source EN PDF p.272; unit 2915 -->

| メンバー名 | 説明 |
|---|---|
| 有効にする | モジュール有効スイッチ 1: 有効。 0: 障害。 |
| レン | iso は配列の長さに対応します |
| イソ | ISO評価 |
| blc_r | ISO対応、BLC値の異なる。 配列のポインター |
| blc_gr | ISO対応、BLC値の異なる。 配列のポインター |
| blc_gb | ISO対応、BLC値の異なる。 配列のポインター |
| blc_b | ISO対応、BLC値の異なる。 配列のポインター |

<!-- Source EN PDF p.272; unit 2916 -->

9.5.3.4  AblcManualAttr_t

<!-- Source EN PDF p.272; unit 2917 -->

【説明】 BLCモジュールマニュアルモードパラメータ

<!-- Source EN PDF p.272; unit 2918 -->

【定義】

<!-- Source EN PDF p.272; unit 2919 -->

```text
 typedef struct AblcSelect_s {
     bool enable;
     short int blc_r;
     short int blc_gr;
     short int blc_gb;
     short int blc_b;
 } AblcSelect_t;
 typedef AblcSelect_t AblcManualAttr_t;
```

<!-- Source EN PDF p.272; unit 2920 -->

【メンバー】

<!-- Source EN PDF p.272; unit 2921 -->

| メンバー名 | 説明 |
|---|---|
| 有効にする | モジュール有効スイッチ 1: 有効。 0: 障害。 |
| blc_r | BLC モジュールの R チャネルのプロパティ |
| blc_gr | BLC モジュール GR チャネルのプロパティ |
| blc_gb | BLC モジュール GB チャネルのプロパティ |
| blc_b | BLC モジュール B チャネルのプロパティ |

<!-- Source EN PDF p.273; unit 2922 -->

### 9.6 かすみ除去と強調 {#96---dehazeenhance}

<!-- Source EN PDF p.273; unit 2923 -->

#### 9.6.1 機能の説明 {#961--description-of-the-feature}

<!-- Source EN PDF p.273; unit 2924 -->

Dehaze &amp; Enhanced には 2 つのモードが含まれています:

<!-- Source EN PDF p.273; unit 2925 -->

かすみ除去は、画像のコントラストと明るさを動的に変更することで強化されます。

<!-- Source EN PDF p.273; unit 2926 -->

画像の局所領域のコントラストを強調します。

<!-- Source EN PDF p.273; unit 2927 -->

Dehaze と Enhanced は相互に排他的です。

<!-- Source EN PDF p.273; unit 2928 -->

#### 9.6.2 機能レベル API リファレンス {#962--functional-level-api-reference}

<!-- Source EN PDF p.273; unit 2929 -->

9.6.2.1  rk_aiq_uapi2_setDehazeModuleEnable

<!-- Source EN PDF p.273; unit 2930 -->

【説明】

<!-- Source EN PDF p.273; unit 2931 -->

解凍モジュールスイッチをセットして、stAuto.DehazeTuningPara.EnableまたはstManual.Enable(現在のapiモードに応じて自動変更)を制御します。

<!-- Source EN PDF p.273; unit 2932 -->

【文法】

<!-- Source EN PDF p.273; unit 2933 -->

```text
 XCamReturn rk_aiq_uapi2_setDehazeModuleEnable(const rk_aiq_sys_ctx_t* ctx, bool
 on);
```

<!-- Source EN PDF p.273; unit 2934 -->

【パラメータ】

<!-- Source EN PDF p.273; unit 2935 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| に | スイッチ機能。 | 入力 |

<!-- Source EN PDF p.273; unit 2936 -->

【戻り値】

<!-- Source EN PDF p.273; unit 2937 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功する |
| 非0 | 失敗しました。詳細については、エラー コード表を参照してください |

<!-- Source EN PDF p.273; unit 2938 -->

【要望】

<!-- Source EN PDF p.273; unit 2939 -->

ヘッダー ファイル:rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.273; unit 2940 -->

ライブラリファイル:librkaiq.so

<!-- Source EN PDF p.274; unit 2941 -->

9.6.2.2  rk_aiq_uapi2_setDehazeEnable

<!-- Source EN PDF p.274; unit 2942 -->

【説明】

<!-- Source EN PDF p.274; unit 2943 -->

デバッグ機能スイッチをセットして、stAuto.DehazeTuningPara.dehaze_setting.enまたはstManual.dehaze_setting.en(現在のAPIモードに応じて自動変更)を制御します。

<!-- Source EN PDF p.274; unit 2944 -->

【文法】

<!-- Source EN PDF p.274; unit 2945 -->

```text
 XCamReturn rk_aiq_uapi2_setDehazeEnable(const rk_aiq_sys_ctx_t* ctx, bool on);
```

<!-- Source EN PDF p.274; unit 2946 -->

【パラメータ】

<!-- Source EN PDF p.274; unit 2947 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| に | スイッチ機能。 | 入力 |

<!-- Source EN PDF p.274; unit 2948 -->

【戻り値】

<!-- Source EN PDF p.274; unit 2949 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功する |
| 非0 | 失敗しました。詳細については、エラー コード表を参照してください |

<!-- Source EN PDF p.274; unit 2950 -->

【要望】

<!-- Source EN PDF p.274; unit 2951 -->

ヘッダー ファイル:rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.274; unit 2952 -->

ライブラリファイル:librkaiq.so

<!-- Source EN PDF p.274; unit 2953 -->

9.6.2.3  rk_aiq_uapi2_setMDehazeStrth

<!-- Source EN PDF p.274; unit 2954 -->

【説明】

<!-- Source EN PDF p.274; unit 2955 -->

手動かすみ除去強度を 50 に基づいて設定します。50 を超えるとかすみ除去強度が増加し、50 未満ではかすみ除去強度が減少します。

<!-- Source EN PDF p.274; unit 2956 -->

DEHAZE_API_AUTOとDEHAZE_API_MANUALはAPIモードに設定されています。

<!-- Source EN PDF p.274; unit 2957 -->

この API を使用する前に、Dehaze 関数が有効であるか、またはこの API を使用する前に rk_aiq_uapi2_setDehazeModuleEnable と rk_aiq_uapi2_setDehazeEnable を呼び出すか(プロセスの sample_adehaze_module.cpp の Case 6 を参照してください) を確実にする必要があります。

<!-- Source EN PDF p.274; unit 2958 -->

【文法】

<!-- Source EN PDF p.274; unit 2959 -->

```text
 XCamReturn rk_aiq_uapi2_setMDehazeStrth(const rk_aiq_sys_ctx_t* ctx, unsigned int
 level);
```

<!-- Source EN PDF p.274; unit 2960 -->

【パラメータ】

<!-- Source EN PDF p.275; unit 2961 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| レベル | グレード、値の範囲 [1,100]、デフォルト値は 50、精度 1。 | 入力 |

<!-- Source EN PDF p.275; unit 2962 -->

【戻り値】

<!-- Source EN PDF p.275; unit 2963 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.275; unit 2964 -->

【要件】

<!-- Source EN PDF p.275; unit 2965 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.275; unit 2966 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.275; unit 2967 -->

9.6.2.4  rk_aiq_uapi2_getMDehazeStrth

<!-- Source EN PDF p.275; unit 2968 -->

【説明】

<!-- Source EN PDF p.275; unit 2969 -->

手動のかすみ除去力を取得します。

<!-- Source EN PDF p.275; unit 2970 -->

【文法】

<!-- Source EN PDF p.275; unit 2971 -->

```text
 XCamReturn rk_aiq_uapi2_getMDehazeStrth(const rk_aiq_sys_ctx_t* ctx, unsigned
 int* level);
```

<!-- Source EN PDF p.275; unit 2972 -->

【パラメータ】

<!-- Source EN PDF p.275; unit 2973 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| レベル | グレード、値の範囲 [1,100]、デフォルト値は 50、精度 1。 | 出力 |

<!-- Source EN PDF p.275; unit 2974 -->

【戻り値】

<!-- Source EN PDF p.275; unit 2975 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.275; unit 2976 -->

【要件】

<!-- Source EN PDF p.275; unit 2977 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.275; unit 2978 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.276; unit 2979 -->

9.6.2.5  rk_aiq_uapi2_setEnhanceEnable

<!-- Source EN PDF p.276; unit 2980 -->

【説明】

<!-- Source EN PDF p.276; unit 2981 -->

デバッグ機能スイッチをセットして、stAuto.DehazeTuningPara.enhance_setting.enまたはstManual.enhance_setting.en(現在のAPIモードに応じて自動変更)を制御します。

<!-- Source EN PDF p.276; unit 2982 -->

【文法】

<!-- Source EN PDF p.276; unit 2983 -->

```text
 XCamReturn rk_aiq_uapi2_setEnhanceEnable(const rk_aiq_sys_ctx_t* ctx, bool on);
```

<!-- Source EN PDF p.276; unit 2984 -->

【パラメータ】

<!-- Source EN PDF p.276; unit 2985 -->

| 戻り値 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| に | スイッチ機能。 | 入力 |

<!-- Source EN PDF p.276; unit 2986 -->

【戻り値】

<!-- Source EN PDF p.276; unit 2987 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.276; unit 2988 -->

【要望】

<!-- Source EN PDF p.276; unit 2989 -->

ヘッダー ファイル:rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.276; unit 2990 -->

ライブラリファイル:librkaiq.so

<!-- Source EN PDF p.276; unit 2991 -->

9.6.2.6  rk_aiq_uapi2_setMEnhanceStrth

<!-- Source EN PDF p.276; unit 2992 -->

【説明】

<!-- Source EN PDF p.276; unit 2993 -->

手動コントラスト強調強度を 50 に基づいて設定します。コントラストを高めるには 50 より大きく、コントラストを下げるには 50 未満にします。

<!-- Source EN PDF p.276; unit 2994 -->

DEHAZE_API_AUTOとDEHAZE_API_MANUALはAPIモードに設定されています。

<!-- Source EN PDF p.276; unit 2995 -->

この API を使用する前に、エンハンス関数が有効であるか、またはこの API を使用する前に rk_aiq_uapi2_setDehazeModuleEnable と rk_aiq_uapi2_setEnhanceEnable を呼び出すか、その機能が有効であることを確認する必要があります(プロセスの sample_adehaze_module.cpp の Case 9 を参照してください)。

<!-- Source EN PDF p.276; unit 2996 -->

【文法】

<!-- Source EN PDF p.276; unit 2997 -->

```text
 XCamReturn rk_aiq_uapi2_setMEnhanceStrth(const rk_aiq_sys_ctx_t* ctx, unsigned
 int level);
```

<!-- Source EN PDF p.276; unit 2998 -->

【パラメータ】

<!-- Source EN PDF p.277; unit 2999 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| レベル | グレード、値の範囲 [1,100]、デフォルト値は 50、精度 1。 | 入力 |

<!-- Source EN PDF p.277; unit 3000 -->

【戻り値】

<!-- Source EN PDF p.277; unit 3001 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.277; unit 3002 -->

【要件】

<!-- Source EN PDF p.277; unit 3003 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.277; unit 3004 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.277; unit 3005 -->

9.6.2.7  rk_aiq_uapi2_getMEnhanceStrth

<!-- Source EN PDF p.277; unit 3006 -->

【説明】

<!-- Source EN PDF p.277; unit 3007 -->

手動でコントラストを強調します。

<!-- Source EN PDF p.277; unit 3008 -->

【文法】

<!-- Source EN PDF p.277; unit 3009 -->

```text
 XCamReturn rk_aiq_uapi2_getMEnhanceStrth(const rk_aiq_sys_ctx_t* ctx, unsigned
 int *level);
```

<!-- Source EN PDF p.277; unit 3010 -->

【パラメータ】

<!-- Source EN PDF p.277; unit 3011 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| レベル | グレード、値の範囲 [1,100]、デフォルト値は 50、精度 1。 | 出力 |

<!-- Source EN PDF p.277; unit 3012 -->

【戻り値】

<!-- Source EN PDF p.277; unit 3013 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.277; unit 3014 -->

【要件】

<!-- Source EN PDF p.277; unit 3015 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.277; unit 3016 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.278; unit 3017 -->

#### 9.6.3 モジュールレベルの API リファレンス {#963--module-level-api-reference}

<!-- Source EN PDF p.278; unit 3018 -->

9.6.3.1  rk_aiq_user_api2_adehaze_v12_setSwAttrib

<!-- Source EN PDF p.278; unit 3019 -->

【説明】

<!-- Source EN PDF p.278; unit 3020 -->

かすみ除去パラメータを設定します。

<!-- Source EN PDF p.278; unit 3021 -->

【文法】

<!-- Source EN PDF p.278; unit 3022 -->

```text
 XCamReturn  rk_aiq_user_api2_adehaze_setSwAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 const adehaze_sw_v2_t* attr);
```

<!-- Source EN PDF p.278; unit 3023 -->

【パラメータ】

<!-- Source EN PDF p.278; unit 3024 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | かすみ除去パラメータ | 入力 |

<!-- Source EN PDF p.278; unit 3025 -->

【戻り値】

<!-- Source EN PDF p.278; unit 3026 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.278; unit 3027 -->

9.6.3.2  rk_aiq_user_api2_adehaze_getSwAttrib

<!-- Source EN PDF p.278; unit 3028 -->

【説明】

<!-- Source EN PDF p.278; unit 3029 -->

現在のかすみ除去パラメータを取得します。

<!-- Source EN PDF p.278; unit 3030 -->

【文法】

<!-- Source EN PDF p.278; unit 3031 -->

```text
 XCamReturn  rk_aiq_user_api2_adehaze_getSwAttrib(const rk_aiq_sys_ctx_t*
 sys_ctx,adehaze_sw_v2_t* attr);
```

<!-- Source EN PDF p.278; unit 3032 -->

【パラメータ】

<!-- Source EN PDF p.278; unit 3033 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | かすみ除去パラメータ | 出力 |

<!-- Source EN PDF p.278; unit 3034 -->

【戻り値】

<!-- Source EN PDF p.279; unit 3035 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.279; unit 3036 -->

#### 9.6.4 モジュールレベルの API データ型 {#964--module-level-api-data-types}

<!-- Source EN PDF p.279; unit 3037 -->

9.6.4.1  dehaze_api_mode_t

<!-- Source EN PDF p.279; unit 3038 -->

【説明】 かすみ除去モジュールの動作モードを定義します。

<!-- Source EN PDF p.279; unit 3039 -->

【定義】

<!-- Source EN PDF p.279; unit 3040 -->

```text
 typedef enum dehaze_api_mode_e {
     DEHAZE_API_AUTO   = 0,
     DEHAZE_API_MANUAL = 1,
 } dehaze_api_mode_t;
```

<!-- Source EN PDF p.279; unit 3041 -->

【メンバー】

<!-- Source EN PDF p.279; unit 3042 -->

| メンバー名 | 説明 |
|---|---|
| DEHAZE_API_AUTO | 自動かすみ除去モード |
| DEHAZE_API_MANUAL | 手動かすみ除去モード |

<!-- Source EN PDF p.279; unit 3043 -->

9.6.4.2  DehazeDataV21_t

<!-- Source EN PDF p.279; unit 3044 -->

【説明】 自動かすみ除去デバッグパラメータのプロパティを定義します

<!-- Source EN PDF p.279; unit 3045 -->

【定義】

<!-- Source EN PDF p.279; unit 3046 -->

```text
 typedef struct DehazeDataV21_s{
     float* EnvLv;
     int    EnvLv_len;
     float* dc_min_th;
     int    dc_min_th_len;
     float* dc_max_th;
     int    dc_max_th_len;
     float* yhist_th;
     int    yhist_th_len;
     float* yblk_th;
     int    yblk_th_len;
     float* dark_th;
     int    dark_th_len;
     float* bright_min;
     int    bright_min_len;
     float* bright_max;
     int    bright_max_len;
     float* wt_max;
     int    wt_max_len;
     float* air_min;
     int    air_min_len;
     float* air_max;
     int    air_max_len;
     float* tmax_base;
     int    tmax_base_len;
     float* tmax_off;
     int    tmax_off_len;
     float* tmax_max;
     int    tmax_max_len;
     float* cfg_wt;
     int    cfg_wt_len;
     float* cfg_air;
     int    cfg_air_len;
     float* cfg_tmax;
     int    cfg_tmax_len;
     float* dc_weitcur;
     int    dc_weitcur_len;
     float* bf_weight;
     int    bf_weight_len;
     float* range_sigma;
     int    range_sigma_len;
     float* space_sigma_pre;
     int    space_sigma_pre_len;
     float* space_sigma_cur;
     int    space_sigma_cur_len;
 } DehazeDataV21_t;
```

<!-- Source EN PDF p.280; unit 3047 -->

【メンバー】

<!-- Source EN PDF p.281; unit 3048 -->

| メンバー名 | 説明 |
|---|---|
| 環境Lv | 周囲の明るさ |
| EnvLv_len | EnvLv 配列の長さ |
| dc_min_th | WTの統計範囲は適応的であり、値範囲は[16,120]で、デフォルト値は64です。 |
| dc_min_th_len | dc_min_thの配列の長さ |
| dc_max_th | WT 適応高域統計範囲は、値範囲は [170, 255] で、デフォルト値は 192 です。 |
| dc_max_th_len | dc_max_thの配列の長さ |
| yhist_th | y コンポーネントの高い露出領域の統計範囲は [170, 255] で、デフォルト値は 249 です。 |
| yhist_th_len | yhist_thの配列の長さ |
| yblk_th | y コンポーネントブロックの比率の閾値が 0.002, 0.01 で、デフォルト値は 0.002 です。 |
| yblk_th_len | yblk_thの配列の長さ |
| dark_th | WT は Y コンポーネントブロックの最小値に適応し、値範囲は [230, 250] で、デフォルト値は 250 です。 |
| dark_th_len | dark_thの配列の長さ |
| bright_min | 160～200の範囲のAIRアダプティブ閾値の最小値で、デフォルト値は180です。 |
| bright_min_len | bright_minの配列の長さ |
| bright_max | 空気適応閾値の最大値は210～250の範囲で、デフォルト値は240です。 |
| bright_max_len | bright_maxの配列の長さ |
| wt_max | WT の最大値は 0.75 と 0.9 で、デフォルト値は 0.9 です。 |
| wt_max_len | wt_maxの配列の長さ |
| air_min | 空気調節の最小値は200～220の範囲で、デフォルト値は200です。 |
| air_min_len | air_minの配列の長さ |
| air_max | air の最大適応値は 230 と 250 で、デフォルト値は 250 です。 |
| air_max_len | air_maxの配列の長さ |
| tmax_base | tmaxのデフォルト値は125で、対応する構成は次のとおりです。 200 (131)、210 (125)、220 (119)、230(114)、240 (109)、250 (105)、131-105が推奨されます |

<!-- Source EN PDF p.282; unit 3049 -->

| メンバー名 | 説明 |
|---|---|
| tmax_base_len | tmax_baseの配列の長さ |
| tmax_off | tmaxの固定値が適応的であり、値範囲は[0.1,0.5]で、デフォルト値は0.1です。 |
| tmax_off_len | tmax_offの配列の長さ |
| tmax_max | tmax の最大値は 0.1、0.5 で、デフォルト値は 0.5 です。 |
| tmax_max_len | tmax_maxの配列の長さ |
| cfg_wt | ソフトウエアは wt, イメージのデハズ強度, 値範囲 [0, 1], デフォルト値 0.8 で設定されます。 |
| cfg_wt_len | cfg_wtの配列の長さ |
| cfg_air | エアと大気光係数を構成し、値範囲は[0, 255]で、デフォルト値は210です。 |
| cfg_air_len | cfg_airの配列の長さ |
| cfg_tmax | ソフトウェアは、tmax を構成し、デハゼの最大値、値範囲は [0, 1] で、デフォルト値は 0.2 です。 |
| cfg_tmax_len | cfg_tmaxの配列の長さ |
| bf_weight | 2つのバイラルフィルタのコンポジット重量は[0, 1]の範囲で、デフォルト値は0.5です。 |
| bf_weight_len | bf_weightの配列の長さ |
| dc_weitcur | 暗チャンネル部分の重みは、値範囲は[0, 1]、デフォルト値です。 |
| dc_weitcur_len | dc_weitcurの配列の長さ |
| range_sigma | 両側フィルタ範囲のシグマ値、値範囲は[0, 1]で、デフォルト値は0.4です。 |
| range_sigma_len | range_sigmaの配列の長さ |
| space_sigma_pre | IIR データは参照として使用する場合、両面フィルタ空気空間のシグマ値が [0, 1] の範囲内にあり、デフォルト値は 0.4 です。 |
| space_sigma_pre_len | space_sigma_preの配列の長さ |
| space_sigma_cur | 現在のデータが参照として使用される場合、両側フィルタされた空気空間のシグマ値が範囲[0, 1]の範囲で、デフォルト値は0.8です。 |
| space_sigma_cur_len | space_sigma_curの配列の長さ |

<!-- Source EN PDF p.283; unit 3050 -->

9.6.4.3  Dehaze_Setting_V21_t

<!-- Source EN PDF p.283; unit 3051 -->

【説明】 自動かすみ除去機能のパラメータを定義します。

<!-- Source EN PDF p.283; unit 3052 -->

【定義】

<!-- Source EN PDF p.283; unit 3053 -->

```text
 typedef struct Dehaze_Setting_V21_s{
     bool            en;
     bool            air_lc_en;
     float           stab_fnum;
     float           sigma;
     float           wt_sigma;
     float           air_sigma;
     float           tmax_sigma;
     float           pre_wet;
     DehazeDataV21_t DehazeData;
 } Dehaze_Setting_V21_t;
```

<!-- Source EN PDF p.283; unit 3054 -->

【メンバー】

<!-- Source EN PDF p.283; unit 3055 -->

| メンバー名 | 説明 |
|---|---|
| jp | スイッチ機能 |
| air_lc_en | Airlight Base を使用して Airlight の最小値をオフにするかどうか |
| stab_fnum | フレーム安定化の最大値 |
| シグマ | IIR制御シグマ |
| wt_sigma | フレーム間WTフィルタ係数 |
| air_sigma | フレーム間AIRフィルタ係数 |
| tmax_sigma | フレーム間の Tmax フィルタリング係数 |
| pre_wet | 参考データ IIRフィルター係数 |
| かすみ除去データ | かすみ除去デバッグパラメータ |

<!-- Source EN PDF p.283; unit 3056 -->

9.6.4.4  EnhanceDataV21_t

<!-- Source EN PDF p.283; unit 3057 -->

【説明】 Auto-Enhance デバッグパラメータのプロパティを定義します

<!-- Source EN PDF p.283; unit 3058 -->

【定義】

<!-- Source EN PDF p.284; unit 3059 -->

```text
 typedef struct EnhanceDataV21_s{
     float* EnvLv;
     int    EnvLv_len;
     float* enhance_value;
     int    enhance_value_len;
     float* enhance_chroma;
     int    enhance_chroma_len;
 } EnhanceDataV21_t;
```

<!-- Source EN PDF p.284; unit 3060 -->

【メンバー】

<!-- Source EN PDF p.284; unit 3061 -->

| メンバー名 | 説明 |
|---|---|
| 環境Lv | 周囲の明るさ |
| EnvLv_len | 周囲の明るさの配列の長さ |
| enhance_value | ユニバーサル コントラスト ダイナミクス、値の範囲 [0,16]、推奨範囲 [1,2] |
| enhance_value_len | enhance_valueの配列の長さ |
| enhance_chroma | 染色性、値範囲[0, 16]、推奨範囲[1, 2]の調整パラメータを強化 |
| enhance_chroma_len | enhance_chromaの配列の長さ |

<!-- Source EN PDF p.284; unit 3062 -->

9.6.4.5  Enhance_Setting_V21_t

<!-- Source EN PDF p.284; unit 3063 -->

【説明】 自動エンハンス機能パラメータの属性を定義します

<!-- Source EN PDF p.284; unit 3064 -->

【定義】

<!-- Source EN PDF p.284; unit 3065 -->

```text
 typedef struct Enhance_Setting_V21_s{
     bool             en;
     float            enhance_curve[CALIBDB_ADEHAZE_ENHANCE_CURVE_KNOTS_NUM];
     EnhanceDataV21_t EnhanceData;
 } Enhance_Setting_V21_t;
```

<!-- Source EN PDF p.284; unit 3066 -->

【メンバー】

<!-- Source EN PDF p.284; unit 3067 -->

| メンバー名 | 説明 |
|---|---|
| jp | 強化機能スイッチ。 0: オフ、1: オン。 |
| enhance_curve | 低周波曲線。 |
| データを強化する | デバッグパラメータを強化します。 |

<!-- Source EN PDF p.285; unit 3068 -->

9.6.4.6  Hist_setting_V21_t

<!-- Source EN PDF p.285; unit 3069 -->

【説明】 自動ヒストデバッグパラメータのプロパティを定義します。

<!-- Source EN PDF p.285; unit 3070 -->

【定義】

<!-- Source EN PDF p.285; unit 3071 -->

```text
 typedef struct HistDataV21_s{
     float* EnvLv;
     int    EnvLv_len;
     float* hist_gratio;
     int    hist_gratio_len;
     float* hist_th_off;
     int    hist_th_off_len;
     float* hist_k;
     int    hist_k_len;
     float* hist_min;
     int    hist_min_len;
     float* hist_scale;
     int    hist_scale_len;
     float* cfg_gratio;
     int    cfg_gratio_len;
 } HistDataV21_t;
```

<!-- Source EN PDF p.285; unit 3072 -->

【メンバー】

<!-- Source EN PDF p.286; unit 3073 -->

| メンバー名 | 説明 |
|---|---|
| 環境Lv | 周囲の明るさ |
| EnvLv_len | EnvLv 配列の長さ |
| hist_gratio | ヒストグラムは複数の、ヒストグラムの均等化の制御係数、値の範囲を伸ばします[0, 32] |
| hist_gratio_len | hist_gratioの配列の長さ |
| hist_th_off | ヒストグラムの統計的閾値は0から255の範囲で、デフォルト値は64 |
| hist_th_off_len | hist_th_offの配列の長さ |
| hist_k | ヒストグラムの適応しきい値倍率の範囲は 0 ～ 7 で、2 です。 |
| hist_k_len | hist_kの配列の長さ |
| hist_min | ヒストグラムの統計的閾値の最小値は0,2から0.016の範囲です。 |
| hist_min_len | hist_minの配列の長さ |
| hist_scale | ヒストグラム等化制御係数、値の範囲 [0、32] |
| hist_scale_len | hist_scaleの配列の長さ |
| cfg_gratio | ソフトウエアは、ヒストグラムのストレッチを複数回、ヒストグラムのイコライゼーション制御係数、値範囲[0, 32]に設定します。 |
| cfg_gratio_len | cfg_gratioの配列の長さ |

<!-- Source EN PDF p.286; unit 3074 -->

9.6.4.7  Hist_setting_V21_t

<!-- Source EN PDF p.286; unit 3075 -->

【説明】 自動ヒスト機能のパラメータ属性を定義します。

<!-- Source EN PDF p.286; unit 3076 -->

【定義】

<!-- Source EN PDF p.286; unit 3077 -->

```text
 typedef struct Hist_setting_V21_s{
     bool          en;
     bool          hist_para_en;
     HistDataV21_t HistData;
 } Hist_setting_V21_t;
```

<!-- Source EN PDF p.286; unit 3078 -->

【メンバー】

<!-- Source EN PDF p.287; unit 3079 -->

| メンバー名 | 説明 |
|---|---|
| jp | ヒスト機能スイッチ |
| hist_para_en | ヒストグラムストレッチコントロールスイッチ |
| 履歴データ | 履歴デバッグパラメータ |

<!-- Source EN PDF p.287; unit 3080 -->

9.6.4.8  CalibDbDehazeV21_t

<!-- Source EN PDF p.287; unit 3081 -->

【説明】 自動かすみ除去モジュールのデバッグパラメータプロパティを定義します

<!-- Source EN PDF p.287; unit 3082 -->

【定義】

<!-- Source EN PDF p.287; unit 3083 -->

```text
 typedef struct CalibDbDehazeV21_s{
     bool                  Enable;
     float                 cfg_alpha;
     float                 ByPassThr;
     Dehaze_Setting_V21_t  dehaze_setting;
     Enhance_Setting_V21_t enhance_setting;
     Hist_setting_V21_t    hist_setting;
 } CalibDbDehazeV21_t;
```

<!-- Source EN PDF p.287; unit 3084 -->

【メンバー】

<!-- Source EN PDF p.287; unit 3085 -->

| メンバー名 | 説明 |
|---|---|
| 有効にする | スイッチ機能 |
| cfg_alpha | 手動ソフトウェア構成の証明、値範囲は0、1、デフォルト値は1です、正確さは0.01です |
| dehaze_setting | 自動かすみ除去機能パラメータ |
| enhance_setting | 自動エンハンス機能パラメータ |
| hist_setting | 自動ヒスト機能パラメータ |

<!-- Source EN PDF p.287; unit 3086 -->

9.6.4.9  CalibDbV2_dehaze_v21_t

<!-- Source EN PDF p.287; unit 3087 -->

【説明】 自動かすみ除去モジュールのプロパティを定義します

<!-- Source EN PDF p.287; unit 3088 -->

【定義】

<!-- Source EN PDF p.287; unit 3089 -->

```text
 typedef struct CalibDbV2_dehaze_V21_s{
     CalibDbDehazeV21_t DehazeTuningPara;
 } CalibDbV2_dehaze_V21_t;
```

<!-- Source EN PDF p.287; unit 3090 -->

【メンバー】

<!-- Source EN PDF p.288; unit 3091 -->

| メンバー名 | 説明 |
|---|---|
| かすみ除去チューニングパラ | 自動かすみ除去モジュールのデバッグパラメータ |

<!-- Source EN PDF p.288; unit 3092 -->

9.6.4.10  mDehazeDataV21_t

<!-- Source EN PDF p.288; unit 3093 -->

【説明】 手動の DehazeData プロパティを定義する

<!-- Source EN PDF p.288; unit 3094 -->

【定義】

<!-- Source EN PDF p.288; unit 3095 -->

```text
 typedef struct mDehazeDataV21_s {
     float dc_min_th;
     float dc_max_th;
     float yhist_th;
     float yblk_th;
     float dark_th;
     float bright_min;
     float bright_max;
     float wt_max;
     float air_min;
     float air_max;
     float tmax_base;
     float tmax_off;
     float tmax_max;
     float cfg_wt;
     float cfg_air;
     float cfg_tmax;
     float dc_weitcur;
     float bf_weight;
     float range_sigma;
     float space_sigma_pre;
     float space_sigma_cur;
 } mDehazeDataV21_t;
```

<!-- Source EN PDF p.288; unit 3096 -->

【メンバー】

<!-- Source EN PDF p.289; unit 3097 -->

| メンバー名 | 説明 |
|---|---|
| dc_min_th | WT 適応統計範囲、値範囲 [16、120]、デフォルト値 64、精度 0.1。 |
| dc_max_th | WT 適応高暴露領域統計範囲,値範囲 [170, 255],デフォルト値 192,精度 0.1. |
| yhist_th | yコンポーネントの高い露出領域の統計範囲, 値範囲 [170, 255], デフォルト値 249, 精度 0.1 |
| yblk_th | Y コンポーネントブロック数比例したしきい値、値範囲 [0.002, 0.01]、デフォルト値 0.002, 精度 0.1. |
| dark_th | WT の適応性 Y の部品は最低のしきい値、値範囲 [230, 250]、デフォルト値 250、正確さ 0.1 を妨げます |
| bright_min | AIRの適応閾値の最小値、値範囲[160,200]、デフォルト値は180で、精度は0.1です。 |
| bright_max | AIRの適応閾値の最大値、値範囲[210,250]、デフォルト値は240で、精度は0.1です。 |
| wt_max | wt の適応の最大値制限は、値範囲は [0.75, 0.9] で、デフォルト値は 0.9 で、精度は 0.001 です。 |
| air_min | 空気調節の最小値制限、値範囲[200, 220]、デフォルト値は200で、精度は0.001です。 |
| air_max | AIRの適応の最大値制限、値範囲[230,250]、デフォルト値は250で、精度は0.001です。 |
| tmax_base | tmax の適応的な基盤の価値、デフォルト 125 の対応する構成は、次の、200 (131)、210 (125)、220 (119)、230 (114)、240 (109)、250 (105)、推薦された 131-105 です |
| tmax_off | Tmax 適応固定値、値の範囲 [0.1、0.5]、デフォルト値 0.1、精度 0.1。 |
| tmax_max | tmax の適応の最大値、値範囲は [0.1, 0.5] で、デフォルト値は 0.5 で、精度は 0.1 です。 |
| cfg_wt | ソフトウェア構成 wt、イメージの解読力、値範囲 [0, 1]、デフォルト値 0.8、精度 0.001。 |
| cfg_air | ソフトウェア構成空気、大気光係数、値範囲[0, 255]、デフォルト値210、精度0.001 |
| cfg_tmax | ソフトウェア設定tmax、解凍の最大値、値範囲[0, 1]、デフォルト値0.2、精度0.001。 |
| bf_weight | 2つのバイラルフィルタの結合された重みは、値範囲[0, 1]、デフォルト値0.5と0.1の精度を持っています。 |
| dc_weitcur | 暗チャンネル部分の両側重量、値範囲[0, 1]、デフォルト値は1で、精度は0.1です。 |
| range_sigma | 双方向フィルタ範囲シグマ値、値範囲 [0, 1]、デフォルト値 0.4、精度 0.1。 |

<!-- Source EN PDF p.290; unit 3098 -->

| メンバー名 | 説明 |
|---|---|
| space_sigma_pre | IIRデータを参照すると、両側のフィルタリングされた空気空間シグマ値が[0, 1]の範囲で、デフォルト値は0.4で、精度は0.1です。 |
| space_sigma_cur | 現在のデータが参照として使用されるとき、両側のフィルター空気空間のシグマ値は値範囲[0, 1]に、デフォルト値は0.8で、精度は0.1です。 |

<!-- Source EN PDF p.290; unit 3099 -->

9.6.4.11  mDehaze_setting_v21_t

<!-- Source EN PDF p.290; unit 3100 -->

【説明】 手動かすみ除去機能のプロパティを定義します

<!-- Source EN PDF p.290; unit 3101 -->

【定義】

<!-- Source EN PDF p.290; unit 3102 -->

```text
 typedef struct mDehaze_setting_v21_s {
     bool             en;
     bool             air_lc_en;
     float            stab_fnum;
     float            sigma;
     float            wt_sigma;
     float            air_sigma;
     float            tmax_sigma;
     float            pre_wet;
     mDehazeDataV21_t DehazeData;
 } mDehaze_setting_V21_t;
```

<!-- Source EN PDF p.290; unit 3103 -->

【メンバー】

<!-- Source EN PDF p.291; unit 3104 -->

| メンバー名 | 説明 |
|---|---|
| jp | スイッチ機能 |
| air_lc_en | Airlight Base を使用して最小カットオフの切り替えを行うかどうか |
| stab_fnum | フレームの安定化の最大値、値範囲は[0,31]で、デフォルト値は8で、精度は0.01です。 |
| シグマ | IIR制御シグマ、値範囲は0,255で、デフォルト値は6で、精度は1です。 |
| wt_sigma | フレーム間のwtフィルタ係数、値範囲は[0,255]で、デフォルト値は8で、精度は1です。 |
| air_sigma | インターフレームのエアフィルタリング係数は0,255で、デフォルト値は12で、精度は1 |
| tmax_sigma | フレーム間のTmaxのろ過係数は、値範囲[0,1]です、デフォルト値は0.01であり、精度は0.0001です。 |
| pre_wet | 参照データ IIR フィルター係数、値範囲[0,1]、デフォルト値0.01、精度0.0001。 |
| かすみ除去データ | かすみ除去デバッグパラメータ |

<!-- Source EN PDF p.291; unit 3105 -->

9.6.4.12  mEnhanceDataV21_t

<!-- Source EN PDF p.291; unit 3106 -->

【説明】 手動のEnhanceDataプロパティを定義します。

<!-- Source EN PDF p.291; unit 3107 -->

【定義】

<!-- Source EN PDF p.291; unit 3108 -->

```text
 typedef struct mEnhanceDataV21_s {
     float enhance_value;
     float enhance_chroma;
 } mEnhanceDataV21_t;
```

<!-- Source EN PDF p.291; unit 3109 -->

【メンバー】

<!-- Source EN PDF p.291; unit 3110 -->

| メンバー名 | 説明 |
|---|---|
| enhance_value | 一般的なコントラスト力、値の範囲 [0,16]、デフォルト値 1.0、精度 0.001。 |
| enhance_chroma | クロマチシティティ、値範囲[0,16]、デフォルト値1.0、精度0.001の調整パラメータを強化しました。 |

<!-- Source EN PDF p.292; unit 3111 -->

9.6.4.13  mEnhance_setting_v21_t

<!-- Source EN PDF p.292; unit 3112 -->

【説明】 マニュアルエンハンス機能のプロパティを定義します

<!-- Source EN PDF p.292; unit 3113 -->

【定義】

<!-- Source EN PDF p.292; unit 3114 -->

```text
 typedef struct mEnhance_Setting_V21_s {
     bool              en;
     float             enhance_curve[CALIBDB_ADEHAZE_ENHANCE_CURVE_KNOTS_NUM];
     mEnhanceDataV21_t EnhanceData;
 } mEnhance_Setting_V21_t;
```

<!-- Source EN PDF p.292; unit 3115 -->

【メンバー】

<!-- Source EN PDF p.292; unit 3116 -->

| メンバー名 | 説明 |
|---|---|
| jp | エンハンス機能スイッチ |
| enhance_curve | 低周波曲線 |
| データを強化する | デバッグパラメータを強化する |

<!-- Source EN PDF p.292; unit 3117 -->

9.6.4.14  mHistDataV21_t

<!-- Source EN PDF p.292; unit 3118 -->

【説明】 手動HistDataプロパティを定義する

<!-- Source EN PDF p.292; unit 3119 -->

【定義】

<!-- Source EN PDF p.292; unit 3120 -->

```text
 typedef struct mHistDataV21_s {
     float hist_gratio;
     float hist_th_off;
     float hist_k;
     float hist_min;
     float hist_scale;
     float cfg_gratio;
 } mHistDataV21_t;
```

<!-- Source EN PDF p.292; unit 3121 -->

【メンバー】

<!-- Source EN PDF p.293; unit 3122 -->

| メンバー名 | 説明 |
|---|---|
| hist_gratio | ヒストグラムストレッチマルチプライヤー、ヒストグラムの平衡制御係数、値範囲[0,32]、デフォルト値、精度0.01。 |
| hist_th_off | ヒストグラム統計しきい値、値範囲 [0、255]、デフォルト値 64、精度 0.01。 |
| hist_k | ヒストグラムの適応閾値の拡大、値範囲[0, 7]、デフォルト値2、精度0.01。 |
| hist_min | ヒストグラム統計閾値の最小値、値範囲[0,2]、デフォルト値は0.016で、精度は0.01です。 |
| hist_scale | ヒストグラムの平衡制御係数、値範囲[0, 32]、デフォルト値0.9、精度0.01。 |
| cfg_gratio | ソフトウェアは、ヒストグラムストレッチマルチプライヤー、ヒストグラムイコライゼーション制御係数、値範囲[0, 32)、デフォルト値1、精度0.01を設定します。 |

<!-- Source EN PDF p.293; unit 3123 -->

9.6.4.15  mHist_setting_v21_t

<!-- Source EN PDF p.293; unit 3124 -->

【説明】 手動ヒスト関数属性を定義する

<!-- Source EN PDF p.293; unit 3125 -->

【定義】

<!-- Source EN PDF p.293; unit 3126 -->

```text
 typedef struct mHist_setting_V21_s {
     bool           en;
     bool           hist_para_en;
     mHistDataV21_t HistData;
 } mHist_setting_V21_t;
```

<!-- Source EN PDF p.293; unit 3127 -->

【メンバー】

<!-- Source EN PDF p.293; unit 3128 -->

| メンバー名 | 説明 |
|---|---|
| jp | ヒスト機能スイッチ。 |
| hist_para_en | ヒストグラムストレッチコントロールスイッチ。 |
| 履歴データ | ヒストデバッグパラメータ。 |

<!-- Source EN PDF p.293; unit 3129 -->

9.6.4.16  mDehazeAttr_t

<!-- Source EN PDF p.293; unit 3130 -->

【説明】 手動かすみ除去モジュールのプロパティを定義します

<!-- Source EN PDF p.293; unit 3131 -->

【定義】

<!-- Source EN PDF p.294; unit 3132 -->

```text
 typedef struct mDehazeAttr_s {
     bool                   Enable;
     float                  cfg_alpha;
     mDehaze_Setting_V21_t  dehaze_setting;
     mEnhance_Setting_V21_t enhance_setting;
     mHist_setting_V21_t    hist_setting;
 } mDehazeAttr_t;
```

<!-- Source EN PDF p.294; unit 3133 -->

【メンバー】

<!-- Source EN PDF p.294; unit 3134 -->

| メンバー名 | 説明 |
|---|---|
| 有効にする | スイッチ機能。 |
| cfg_alpha | 手動ソフトウェア構成比率、値範囲 [0,1]、デフォルト値 1、精度 0.01。 |
| dehaze_setting | 手動かすみ除去機能パラメータ |
| enhance_setting | マニュアルエンハンス機能パラメータ |
| hist_setting | マニュアルヒスト機能パラメータ |

<!-- Source EN PDF p.294; unit 3135 -->

9.6.4.17  adehaze_sw_v2_t

<!-- Source EN PDF p.294; unit 3136 -->

【説明】 かすみ除去属性を定義します。

<!-- Source EN PDF p.294; unit 3137 -->

【定義】

<!-- Source EN PDF p.294; unit 3138 -->

```text
 typedef struct adehaze_sw_V2_s {
     rk_aiq_uapi_sync_t     sync;
     dehaze_api_mode_t      mode;
     CalibDbV2_dehaze_V21_t stAuto;
     mDehazeAttr_t          stManual;
     DehazeManuAttr_t       stDehazeManu;
     EnhanceManuAttr_t      stEnhanceManu;
 } adehaze_sw_V2_t;
```

<!-- Source EN PDF p.294; unit 3139 -->

【メンバー】

<!-- Source EN PDF p.294; unit 3140 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | rk_aiq_uapi_sync_tの定義については、概要/APIの説明を参照してください。 |
| モード | API スキーマ。 |
| stAuto | 自動かすみ除去モジュールのパラメータ。 |
| stManual | 手動かすみ除去モジュールのパラメータ。 |
| stDehazeManu | かすみ除去レベルパラメータは使用しないでください。 |
| stEnhanceManu | コントラスト レベル パラメータ。使用しないでください。 |

<!-- Source EN PDF p.295; unit 3141 -->

### 9.7 CPROC {#97---cproc}

<!-- Source EN PDF p.295; unit 3142 -->

#### 9.7.1 機能の説明 {#971--description-of-the-feature}

<!-- Source EN PDF p.295; unit 3143 -->

CPRO (Color Processing) は、特定の範囲内で明るくすることで基本的な色調整機能を提供します。度、コントラスト、彩度、色度を調整して好みの色の調整を実現するこのモジュールは、YUV ドメイン画像に作用します。

<!-- Source EN PDF p.295; unit 3144 -->

#### 9.7.2 機能レベル API リファレンス {#972--functional-level-api-reference}

<!-- Source EN PDF p.295; unit 3145 -->

#### 9.7.3 モジュールレベルの API リファレンス {#973--module-level-api-reference}

<!-- Source EN PDF p.295; unit 3146 -->

9.7.3.1  rk_aiq_user_api2_acp_SetAttrib

<!-- Source EN PDF p.295; unit 3147 -->

【説明】

<!-- Source EN PDF p.295; unit 3148 -->

cpro モジュールのプロパティを設定する

<!-- Source EN PDF p.295; unit 3149 -->

【文法】

<!-- Source EN PDF p.295; unit 3150 -->

```text
 XCamReturn rk_aiq_user_api2_acp_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
```

<!-- Source EN PDF p.295; unit 3151 -->

【パラメータ】

<!-- Source EN PDF p.295; unit 3152 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | cproc モジュールのプロパティ | 入力 |

<!-- Source EN PDF p.295; unit 3153 -->

【戻り値】

<!-- Source EN PDF p.295; unit 3154 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.295; unit 3155 -->

【要件】

<!-- Source EN PDF p.295; unit 3156 -->

ヘッダファイル: rk_aiq_user_api2_acp.h

<!-- Source EN PDF p.295; unit 3157 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.295; unit 3158 -->

9.7.3.2  rk_aiq_user_api2_acp_GetAttrib

<!-- Source EN PDF p.295; unit 3159 -->

【説明】

<!-- Source EN PDF p.295; unit 3160 -->

CPROモジュールの現在のプロパティを取得します。

<!-- Source EN PDF p.296; unit 3161 -->

【文法】

<!-- Source EN PDF p.296; unit 3162 -->

```text
 XCamReturn rk_aiq_user_api2_acp_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
                                         acp_attrib_t* attr);
```

<!-- Source EN PDF p.296; unit 3163 -->

【パラメータ】

<!-- Source EN PDF p.296; unit 3164 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | cproc モジュールのプロパティ | 出力 |

<!-- Source EN PDF p.296; unit 3165 -->

【戻り値】

<!-- Source EN PDF p.296; unit 3166 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.296; unit 3167 -->

【要件】

<!-- Source EN PDF p.296; unit 3168 -->

ヘッダファイル: rk_aiq_user_api2_acp.h

<!-- Source EN PDF p.296; unit 3169 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.296; unit 3170 -->

#### 9.7.4 モジュールレベルの API データ型 {#974--module-level-api-data-types}

<!-- Source EN PDF p.296; unit 3171 -->

9.7.4.1  acp_attrib_t

<!-- Source EN PDF p.296; unit 3172 -->

【説明】 CPROCモジュールのパラメータを定義します。

<!-- Source EN PDF p.296; unit 3173 -->

【定義】

<!-- Source EN PDF p.296; unit 3174 -->

```text
    typedef struct acp_attrib_s {
        uint8_t brightness; /* 0 ~ 255 */
        uint8_t contrast; /* 0 ~ 255 */
        uint8_t saturation; /* 0 ~ 255 */
        uint8_t hue; /* 0 ~ 255 */
    } acp_attrib_t;
```

<!-- Source EN PDF p.296; unit 3175 -->

【メンバー】

<!-- Source EN PDF p.297; unit 3176 -->

| メンバー名 | 説明 |
|---|---|
| 明るさ | 明るさ、範囲: [0,255]、対応する範囲: [-128,127]、デフォルト値 128 |
| コントラスト | コントラスト、範囲: [0,255]、対応する乗数: [0, 1.992]、デフォルト値は 128 |
| 飽和 | 彩度、範囲: [0,255]、対応する乗数: [0, 1.992]、デフォルト値は 128 |
| 色合い | 色度、範囲: [0,255]、対応する度数 [-90,87.188]、デフォルト値 128 |

<!-- Source EN PDF p.297; unit 3177 -->

### 9.8IE {#98---ie}

<!-- Source EN PDF p.297; unit 3178 -->

#### 9.8.1 機能の説明 {#981--description-of-the-feature}

<!-- Source EN PDF p.297; unit 3179 -->

IE (画像効果) は、白黒効果などの画像の特殊効果設定を提供します。このモジュールは YUV ドメイン イメージに作用します。

<!-- Source EN PDF p.297; unit 3180 -->

#### 9.8.2 機能レベル API リファレンス {#982--functional-level-api-reference}

<!-- Source EN PDF p.297; unit 3181 -->

#### 9.8.3 モジュールレベルの API リファレンス {#983--module-level-api-reference}

<!-- Source EN PDF p.297; unit 3182 -->

9.8.3.1  rk_aiq_user_api2_aie_SetAttrib

<!-- Source EN PDF p.297; unit 3183 -->

【説明】

<!-- Source EN PDF p.297; unit 3184 -->

IEモジュールのプロパティを設定する

<!-- Source EN PDF p.297; unit 3185 -->

【文法】

<!-- Source EN PDF p.297; unit 3186 -->

```text
 XCamReturn rk_aiq_user_api2_aie_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
                                         aie_attrib_t attr);
```

<!-- Source EN PDF p.297; unit 3187 -->

【パラメータ】

<!-- Source EN PDF p.297; unit 3188 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | IEモジュールのプロパティ | 入力 |

<!-- Source EN PDF p.297; unit 3189 -->

【戻り値】

<!-- Source EN PDF p.297; unit 3190 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.297; unit 3191 -->

【要件】

<!-- Source EN PDF p.298; unit 3192 -->

ヘッダファイル: rk_aiq_user_api2_aie.h

<!-- Source EN PDF p.298; unit 3193 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.298; unit 3194 -->

9.8.3.2  rk_aiq_user_api2_aie_GetAttrib

<!-- Source EN PDF p.298; unit 3195 -->

【説明】

<!-- Source EN PDF p.298; unit 3196 -->

IEモジュールの現在のプロパティを取得します。

<!-- Source EN PDF p.298; unit 3197 -->

【文法】

<!-- Source EN PDF p.298; unit 3198 -->

```text
 XCamReturn rk_aiq_user_api2_aie_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
                                         aie_attrib_t* attr);
```

<!-- Source EN PDF p.298; unit 3199 -->

【パラメータ】

<!-- Source EN PDF p.298; unit 3200 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | IEモジュールのプロパティ | 出力 |

<!-- Source EN PDF p.298; unit 3201 -->

【戻り値】

<!-- Source EN PDF p.298; unit 3202 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.298; unit 3203 -->

【要件】

<!-- Source EN PDF p.298; unit 3204 -->

ヘッダファイル: rk_aiq_user_api2_aie.h

<!-- Source EN PDF p.298; unit 3205 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.298; unit 3206 -->

#### 9.8.4 モジュールレベルの API データ型 {#984--module-level-api-data-types}

<!-- Source EN PDF p.298; unit 3207 -->

9.8.4.1  aie_attrib_t

<!-- Source EN PDF p.298; unit 3208 -->

【説明】 IEモジュールのパラメータを定義します。

<!-- Source EN PDF p.298; unit 3209 -->

【定義】

<!-- Source EN PDF p.298; unit 3210 -->

```text
   typedef struct aie_attrib_s {
        rk_aiq_ie_effect_t mode;
   } aie_attrib_t;
```

<!-- Source EN PDF p.298; unit 3211 -->

【メンバー】

<!-- Source EN PDF p.299; unit 3212 -->

| メンバー名 | 説明 |
|---|---|
| モード | エフェクトタイプ |

<!-- Source EN PDF p.299; unit 3213 -->

9.8.4.2  rk_aiq_ie_effect_t

<!-- Source EN PDF p.299; unit 3214 -->

【説明】 IEエフェクトタイプを定義します。

<!-- Source EN PDF p.299; unit 3215 -->

【定義】

<!-- Source EN PDF p.299; unit 3216 -->

```text
    typedef enum rk_aiq_ie_effect_e {
        RK_AIQ_IE_EFFECT_NONE,
        RK_AIQ_IE_EFFECT_BW,
        RK_AIQ_IE_EFFECT_NEGATIVE,
        RK_AIQ_IE_EFFECT_SEPIA,
        RK_AIQ_IE_EFFECT_EMBOSS,
       RK_AIQ_IE_EFFECT_SKETCH,
        RK_AIQ_IE_EFFECT_SHARPEN, /*!< deprecated */
   } rk_aiq_ie_effect_t;
```

<!-- Source EN PDF p.299; unit 3217 -->

【メンバー】

<!-- Source EN PDF p.299; unit 3218 -->

| メンバー名 | 説明 |
|---|---|
| RK_AIQ_IE_EFFECT_NONE | 特殊効果はありません |
| RK_AIQ_IE_EFFECT_BW | 黒と白の効果 |
| RK_AIQ_IE_EFFECT_NEGATIVE | マイナスの効果、サポートされていません |
| RK_AIQ_IE_EFFECT_SEPIA | ダークブラウン効果 |
| RK_AIQ_IE_EFFECT_EMBOSS | エンボス効果 |
| RK_AIQ_IE_EFFECT_SKETCH | スケッチ効果 |
| RK_AIQ_IE_EFFECT_SHARPEN | サポートされていません |

<!-- Source EN PDF p.299; unit 3219 -->

### 9.9 CSM {#99---csm}

<!-- Source EN PDF p.299; unit 3220 -->

#### 9.9.1 機能の説明 {#991--description-of-the-feature}

<!-- Source EN PDF p.299; unit 3221 -->

CSM (Color Space Matrix) は、RGB から YUV への変換中にパラメータを設定できます。

<!-- Source EN PDF p.300; unit 3222 -->

#### 9.9.2 機能レベル API リファレンス {#992--functional-level-api-reference}

<!-- Source EN PDF p.300; unit 3223 -->

#### 9.9.3 モジュールレベルの API リファレンス {#993--module-level-api-reference}

<!-- Source EN PDF p.300; unit 3224 -->

9.9.3.1  rk_aiq_user_api2_acsm_SetAttrib

<!-- Source EN PDF p.300; unit 3225 -->

【説明】

<!-- Source EN PDF p.300; unit 3226 -->

CSM モジュールのプロパティを設定する

<!-- Source EN PDF p.300; unit 3227 -->

【文法】

<!-- Source EN PDF p.300; unit 3228 -->

```text
 XCamReturn rk_aiq_user_api2_acsm_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapi_acsm_attrib_t attr);
```

<!-- Source EN PDF p.300; unit 3229 -->

【パラメータ】

<!-- Source EN PDF p.300; unit 3230 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | CSMモジュールのプロパティ | 入力 |

<!-- Source EN PDF p.300; unit 3231 -->

【戻り値】

<!-- Source EN PDF p.300; unit 3232 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.300; unit 3233 -->

【要件】

<!-- Source EN PDF p.300; unit 3234 -->

ヘッダファイル: rk_aiq_user_api2_acsm.h

<!-- Source EN PDF p.300; unit 3235 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.300; unit 3236 -->

【注意事項】

<!-- Source EN PDF p.300; unit 3237 -->

attr.param.op_mode = RK_AIQ_OP_MODE_AUTO の場合、AIQ の組み込み CSM のデフォルトパラメーターを使用します。また、attr.param.op_mode = RK_AIQ_OP_MODE_MANUAL を使用すると、CSM パラメータを設定できます。

<!-- Source EN PDF p.300; unit 3238 -->

attr.param.full_rangeはTRUEにだけ構成することができ、CGCモジュールで限界範囲を設定することができます。

<!-- Source EN PDF p.300; unit 3239 -->

9.9.3.2  rk_aiq_user_api2_acsm_GetAttrib

<!-- Source EN PDF p.300; unit 3240 -->

【説明】

<!-- Source EN PDF p.300; unit 3241 -->

CSMモジュールの現在のプロパティを取得します。

<!-- Source EN PDF p.300; unit 3242 -->

【文法】

<!-- Source EN PDF p.301; unit 3243 -->

```text
 XCamReturn rk_aiq_user_api2_acsm_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapi_acsm_attrib_t* attr);
```

<!-- Source EN PDF p.301; unit 3244 -->

【パラメータ】

<!-- Source EN PDF p.301; unit 3245 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | CSMモジュールのプロパティ | 出力 |

<!-- Source EN PDF p.301; unit 3246 -->

【戻り値】

<!-- Source EN PDF p.301; unit 3247 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.301; unit 3248 -->

【要件】

<!-- Source EN PDF p.301; unit 3249 -->

ヘッダファイル: rk_aiq_user_api2_acsm.h

<!-- Source EN PDF p.301; unit 3250 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.301; unit 3251 -->

#### 9.9.4 モジュールレベルの API データ型 {#994--module-level-api-data-types}

<!-- Source EN PDF p.301; unit 3252 -->

9.9.4.1  rk_aiq_uapi_acsm_attrib_t

<!-- Source EN PDF p.301; unit 3253 -->

【説明】 CSMモジュールのパラメータを定義します。

<!-- Source EN PDF p.301; unit 3254 -->

【定義】

<!-- Source EN PDF p.301; unit 3255 -->

```text
   typedef struct rk_aiq_uapi_acsm_attrib_s {
       rk_aiq_uapi_sync_t sync;
       rk_aiq_acsm_params_t param;
   } rk_aiq_uapi_acsm_attrib_t;
```

<!-- Source EN PDF p.301; unit 3256 -->

【メンバー】

<!-- Source EN PDF p.301; unit 3257 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | rk_aiq_uapi_sync_tの定義については、概要/APIの説明セクションを参照してください。 |
| rk_aiq_acsm_params_t | csmパラメータ |

<!-- Source EN PDF p.302; unit 3258 -->

9.9.4.2  rk_aiq_acsm_params_t

<!-- Source EN PDF p.302; unit 3259 -->

【説明】 CSMモジュールパラメータを定義します。

<!-- Source EN PDF p.302; unit 3260 -->

【定義】

<!-- Source EN PDF p.302; unit 3261 -->

```text
 typedef struct __csm_param {
     RKAiqOPMode_t op_mode;
     bool full_range;
     uint8_t y_offset;
     uint8_t c_offset;
     float coeff[RK_AIQ_CSM_COEFF_NUM];
 } Csm_Param_t;
```

<!-- Source EN PDF p.302; unit 3262 -->

【メンバー】

<!-- Source EN PDF p.302; unit 3263 -->

| メンバー名 | 説明 |
|---|---|
| op_mode | モード、RK_AIQ_OP_MODE_AUTOかRK_AIQ_OP_MODE_MANUAL |
| full_range | 範囲をフル出力するかどうか、デフォルト値: TRUE。 Note: ISP30 この属性は TRUE のみです。 CGCモジュールAPIで設定する範囲を制限します。 |
| y_offset | 輝度オフセット値、範囲: [0,63]、デフォルト値: 0 |
| c_offset | クロマオフセット値、範囲: [0,255]、デフォルト値: 0 |
| キューフ | RGB から YUV 3x3 変換行列、範囲: [-2, 1.992]、デフォルト値: [ 0.299, 0.587, 0.114, - 0.169, -0.331, 0.5, -0.419, -0.081] |

<!-- Source EN PDF p.302; unit 3264 -->

### 9.10 シャープにする {#910---sharpen}

<!-- Source EN PDF p.302; unit 3265 -->

#### 9.10.1 機能の説明 {#9101--description-of-the-feature}

<!-- Source EN PDF p.302; unit 3266 -->

Sharpen モジュールは、画像のエッジの鮮明化プロパティを調整したり、画像とテクスチャの詳細を強調したりするなど、画像の鮮明さを向上させるために使用されます。

<!-- Source EN PDF p.303; unit 3267 -->

#### 9.10.2 機能レベル API リファレンス {#9102--functional-level-api-reference}

<!-- Source EN PDF p.303; unit 3268 -->

9.10.2.1  rk_aiq_uapi2_setSharpness

<!-- Source EN PDF p.303; unit 3269 -->

【説明】

<!-- Source EN PDF p.303; unit 3270 -->

シャープネスレベルを設定します。

<!-- Source EN PDF p.303; unit 3271 -->

【文法】

<!-- Source EN PDF p.303; unit 3272 -->

```text
 XCamReturn rk_aiq_uapi2_setSharpness(const rk_aiq_sys_ctx_t* ctx, unsigned int
 level);
```

<!-- Source EN PDF p.303; unit 3273 -->

【パラメータ】

<!-- Source EN PDF p.303; unit 3274 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| レベル | シャープネス レベルの値の範囲: [0,100] デフォルト値は 50 です。 | 入力 |

<!-- Source EN PDF p.303; unit 3275 -->

【戻り値】

<!-- Source EN PDF p.303; unit 3276 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.303; unit 3277 -->

【要件】

<!-- Source EN PDF p.303; unit 3278 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.303; unit 3279 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.303; unit 3280 -->

9.10.2.2  rk_aiq_uapi2_getSharpness

<!-- Source EN PDF p.303; unit 3281 -->

【説明】

<!-- Source EN PDF p.303; unit 3282 -->

シャープネスレベルを取得します。

<!-- Source EN PDF p.303; unit 3283 -->

【文法】

<!-- Source EN PDF p.303; unit 3284 -->

```text
 XCamReturn rk_aiq_uapi2_getSharpness(const rk_aiq_sys_ctx_t* ctx, unsigned int*
 level);
```

<!-- Source EN PDF p.303; unit 3285 -->

【パラメータ】

<!-- Source EN PDF p.303; unit 3286 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| レベル | 研ぎレベル | 出力 |

<!-- Source EN PDF p.304; unit 3287 -->

【戻り値】

<!-- Source EN PDF p.304; unit 3288 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.304; unit 3289 -->

【要件】

<!-- Source EN PDF p.304; unit 3290 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.304; unit 3291 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.304; unit 3292 -->

#### 9.10.3 モジュールレベルの API リファレンス {#9103--module-level-api-reference}

<!-- Source EN PDF p.304; unit 3293 -->

9.10.3.1  rk_aiq_user_api2_asharpV4_SetAttrib

<!-- Source EN PDF p.304; unit 3294 -->

【説明】 シャープ化アルゴリズムのプロパティを設定します。

<!-- Source EN PDF p.304; unit 3295 -->

【文法】

<!-- Source EN PDF p.304; unit 3296 -->

```text
 XCamReturn
 rk_aiq_user_api2_asharpV4_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_sharp_attrib_v4_t* attr);
```

<!-- Source EN PDF p.304; unit 3297 -->

【パラメータ】

<!-- Source EN PDF p.304; unit 3298 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ノイズ除去のためのパラメータのプロパティ | 入力 |

<!-- Source EN PDF p.304; unit 3299 -->

【戻り値】

<!-- Source EN PDF p.304; unit 3300 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.304; unit 3301 -->

【要件】

<!-- Source EN PDF p.304; unit 3302 -->

ヘッダファイル: rk_aiq_user_api2_asharp_v4.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.304; unit 3303 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.305; unit 3304 -->

9.10.3.2  rk_aiq_user_api2_asharpV4_GetAttrib

<!-- Source EN PDF p.305; unit 3305 -->

【説明】 シャープ化アルゴリズムのプロパティを取得します。

<!-- Source EN PDF p.305; unit 3306 -->

【文法】

<!-- Source EN PDF p.305; unit 3307 -->

```text
 XCamReturn
 rk_aiq_user_api2_asharpV4_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_sharp_attrib_v4_t* attr);
```

<!-- Source EN PDF p.305; unit 3308 -->

【パラメータ】

<!-- Source EN PDF p.305; unit 3309 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ノイズ除去のためのパラメータのプロパティ | 入力 |

<!-- Source EN PDF p.305; unit 3310 -->

【戻り値】

<!-- Source EN PDF p.305; unit 3311 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.305; unit 3312 -->

【要件】

<!-- Source EN PDF p.305; unit 3313 -->

ヘッダファイル: rk_aiq_user_api2_asharp_v4.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.305; unit 3314 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.305; unit 3315 -->

9.10.3.3  rk_aiq_user_api2_asharpV4_SetStrength

<!-- Source EN PDF p.305; unit 3316 -->

【説明】 研磨力を設定します。

<!-- Source EN PDF p.305; unit 3317 -->

【文法】

<!-- Source EN PDF p.305; unit 3318 -->

```text
 XCamReturn
 rk_aiq_user_api2_asharpV4_SetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_sharp_strength_v4_t *pStrength);
```

<!-- Source EN PDF p.305; unit 3319 -->

【パラメータ】

<!-- Source EN PDF p.305; unit 3320 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| pStrength | 強さの構造のポインターを、構造のパーセンテージの価値範囲は0.0-1.0です削ること | 入力 |

<!-- Source EN PDF p.306; unit 3321 -->

【戻り値】

<!-- Source EN PDF p.306; unit 3322 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.306; unit 3323 -->

【要件】

<!-- Source EN PDF p.306; unit 3324 -->

ヘッダファイル: rk_aiq_user_api2_asharp_v4.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.306; unit 3325 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.306; unit 3326 -->

9.10.3.4  rk_aiq_user_api2_asharpV4_GetStrength

<!-- Source EN PDF p.306; unit 3327 -->

【内容】研ぎ力を手に入れる。

<!-- Source EN PDF p.306; unit 3328 -->

【文法】

<!-- Source EN PDF p.306; unit 3329 -->

```text
 XCamReturn
 rk_aiq_user_api2_asharpV4_GetStrength(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_sharp_strength_v4_t *pStrength);
```

<!-- Source EN PDF p.306; unit 3330 -->

【パラメータ】

<!-- Source EN PDF p.306; unit 3331 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| pStrength | 強さの構造のポインターを、構造のパーセンテージの価値範囲は0.0-1.0です削ること | 入力 |

<!-- Source EN PDF p.306; unit 3332 -->

【戻り値】

<!-- Source EN PDF p.306; unit 3333 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.306; unit 3334 -->

【要件】

<!-- Source EN PDF p.306; unit 3335 -->

ヘッダファイル: rk_aiq_user_api2_asharp_v4.h、RkAiqHandleIntV3x.h

<!-- Source EN PDF p.306; unit 3336 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.307; unit 3337 -->

#### 9.10.4 モジュールレベルの API データ型 {#9104--module-level-api-data-types}

<!-- Source EN PDF p.307; unit 3338 -->

9.10.4.1  rk_aiq_sharp_attrib_v4_t

<!-- Source EN PDF p.307; unit 3339 -->

【説明】 シャープニングモジュールのパラメータを定義します

<!-- Source EN PDF p.307; unit 3340 -->

【定義】

<!-- Source EN PDF p.307; unit 3341 -->

```text
 typedef struct rk_aiq_sharp_attrib_v4_s {
     rk_aiq_uapi_sync_t sync;
     Asharp4_OPMode_t eMode;
     Asharp_Auto_Attr_V4_t stAuto;
     Asharp_Manual_Attr_V4_t stManual;
 } rk_aiq_sharp_attrib_v4_t;
```

<!-- Source EN PDF p.307; unit 3342 -->

【メンバー】

<!-- Source EN PDF p.307; unit 3343 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期、非同期モードの選択については、「概要/API の説明」セクションを参照してください。 |
| eMode | モジュールのプロパティをシャープにする |
| stAuto | シャープモジュール自動モードパラメータ |

<!-- Source EN PDF p.307; unit 3344 -->

9.10.4.2  Asharp4_OPMode_t

<!-- Source EN PDF p.307; unit 3345 -->

【説明】

<!-- Source EN PDF p.307; unit 3346 -->

【定義】

<!-- Source EN PDF p.307; unit 3347 -->

```text
 typedef enum Asharp4_OPMode_e {
     ASHARP4_OP_MODE_INVALID           = 0,
     ASHARP4_OP_MODE_AUTO              = 1,
     ASHARP4_OP_MODE_MANUAL            = 2,
     ASHARP4_OP_MODE_REG_MANUAL        = 3,
     ASHARP4_OP_MODE_MAX
 } Asharp4_OPMode_t;
```

<!-- Source EN PDF p.307; unit 3348 -->

【メンバー】

<!-- Source EN PDF p.308; unit 3349 -->

| メンバー名 | 説明 |
|---|---|
| ASHARP4_OP_MODE_INVALID | シャープモジュール無効モード |
| ASHARP4_OP_MODE_AUTO | シャープモジュール自動モード |
| ASHARP4_OP_MODE_MANUAL | シャープニングモジュールの手動モードのためのアルゴリズム設定 |
| ASHARP4_OP_MODE_REG_MANUAL | 設定を登録する |
| ASHARP4_OP_MODE_MAX | 無効なモードであるシャープンモジュールモード最大 |

<!-- Source EN PDF p.308; unit 3350 -->

9.10.4.3  Asharp_Auto_Attr_V4_t

<!-- Source EN PDF p.308; unit 3351 -->

【説明】 シャープネスモジュールの自動モードと、ISOに対応する各アルゴリズム属性パラメータを定義します。

<!-- Source EN PDF p.308; unit 3352 -->

【定義】

<!-- Source EN PDF p.308; unit 3353 -->

```text
 typedef struct Asharp_Auto_Attr_V4_s
 {
     RK_SHARP_Params_V4_t stParams;
     RK_SHARP_Params_V4_Select_t stSelect;
 } Asharp_Auto_Attr_V4_t;
```

<!-- Source EN PDF p.308; unit 3354 -->

【メンバー】

<!-- Source EN PDF p.308; unit 3355 -->

| メンバー名 | 説明 |
|---|---|
| stParams | SHARP モジュール内の各 ISO は、アルゴリズム属性パラメータに対応します。 |
| stSelect | Sharp モジュールは属性パラメータを計算します |

<!-- Source EN PDF p.308; unit 3356 -->

9.10.4.4  Asharp_Manual_Attr_V4_t

<!-- Source EN PDF p.308; unit 3357 -->

【説明】 シャープニングモジュールの手動プロパティを定義します。

<!-- Source EN PDF p.308; unit 3358 -->

【定義】

<!-- Source EN PDF p.309; unit 3359 -->

```text
 typedef struct Asharp_Manual_Attr_V4_s
 {
     RK_SHARP_Params_V4_Select_t stSelect;
     RK_SHARP_Fix_V4_t stFix;
 } Asharp_Manual_Attr_V4_t;
```

<!-- Source EN PDF p.309; unit 3360 -->

【メンバー】

<!-- Source EN PDF p.309; unit 3361 -->

| メンバー名 | 説明 |
|---|---|
| stSelect | Sharpアルゴリズムパラメータを手動で設定する |
| stFix | シャープレジスタ値 |

<!-- Source EN PDF p.309; unit 3362 -->

9.10.4.5  RK_SHARP_Params_V4_t

<!-- Source EN PDF p.309; unit 3363 -->

【説明】 シャープニングモジュールの手動プロパティを定義します。

<!-- Source EN PDF p.309; unit 3364 -->

【定義】

<!-- Source EN PDF p.309; unit 3365 -->

```text
 typedef struct RK_SHARP_Params_V4_s
 {
     int enable;
     int iso[RK_SHARP_V4_MAX_ISO_NUM];
     short luma_point        [RK_SHARP_V4_LUMA_POINT_NUM];
     short luma_sigma        [RK_SHARP_V4_MAX_ISO_NUM]
 [RK_SHARP_V4_LUMA_POINT_NUM];
     float pbf_gain          [RK_SHARP_V4_MAX_ISO_NUM];
     float pbf_add           [RK_SHARP_V4_MAX_ISO_NUM];
     float pbf_ratio         [RK_SHARP_V4_MAX_ISO_NUM];
     float gaus_ratio        [RK_SHARP_V4_MAX_ISO_NUM];
     float sharp_ratio       [RK_SHARP_V4_MAX_ISO_NUM];
     short hf_clip        [RK_SHARP_V4_MAX_ISO_NUM][RK_SHARP_V4_LUMA_POINT_NUM];
     float bf_gain           [RK_SHARP_V4_MAX_ISO_NUM];
     float bf_add            [RK_SHARP_V4_MAX_ISO_NUM];
     float bf_ratio          [RK_SHARP_V4_MAX_ISO_NUM];
     short local_sharp_strength  [RK_SHARP_V4_MAX_ISO_NUM]
 [RK_SHARP_V4_LUMA_POINT_NUM];
     float prefilter_coeff[RK_SHARP_V4_MAX_ISO_NUM][RK_SHARP_V4_PBF_DIAM *
 RK_SHARP_V4_PBF_DIAM];
     float GaussianFilter_coeff   [RK_SHARP_V4_MAX_ISO_NUM][RK_SHARP_V4_RF_DIAM *
 RK_SHARP_V4_RF_DIAM];
     float hfBilateralFilter_coeff    [RK_SHARP_V4_MAX_ISO_NUM]
 [RK_SHARP_V4_BF_DIAM * RK_SHARP_V4_BF_DIAM];
 } RK_SHARP_Params_V4_t;
```

<!-- Source EN PDF p.310; unit 3366 -->

【メンバー】

<!-- Source EN PDF p.311; unit 3367 -->

| パラメータ名 | 変数 タイプ | 簡単な説明 |
|---|---|---|
| 有効にする | デバッグパラメータ | シャープモジュールはスイッチを有効にします。 1: モジュールは、0:モジュールを離れて開けます。 |
| イソ | デバッグパラメータ | 異なる ISO ギアは、異なるデバッグ パラメーターに対応します。現在サポートされているギアは 13 個のみです。 |
| pbf_gain | デバッグパラメータ | プレフィルタリングされたシグマは、比、値が大きいほど、フィルタリングが強く、ノイズが少なく、詳細が少ない。 値範囲 [0.0, 2.0], デフォルト値 1.0. |
| pbf_add | デバッグパラメータ | プレフィルタリングされたシグマのスーパーポジション、値が大きい、フィルタリングが強い、ノイズが少なく、細部が少ない。 値範囲 [0, 1023], デフォルト値 0. |
| pbf_ratio | デバッグパラメータ | プレフィルタの融合重量、値が大きい、フィルタリングが強い、ノイズが小さく、細部が少ない。 値範囲は[0.0, 1.0]で、デフォルト値は0.5です。 |
| gaus_ratio | デバッグパラメータ | 高周波数二国間フィルタリングのガイドされたイメージは、ガウスのフィルタリングと元の画像の融合の結果です。 値が大きいほど、ガウスの両側フィルタの指導重量が大きい。 値範囲 [0.0, 1.0], デフォルト値 0. |
| sharp_ratio | デバッグパラメータ | 強度を研ぎ、価値を高めて下さい、より強く鋭く。 値範囲 [0.0, 16], デフォルト値 6. |
| bf_gain | デバッグパラメータ | 高周波二国間フィルタリングシグマの割合は、値が大きいほど、フィルタリングが強くなり、ノイズが小さくなり、細部が少なくなります。 値範囲 [0.0, 2.0], デフォルト値 1.0. |
| bf_add | デバッグパラメータ | 高周波両面フィルタリングシグマの重合のオフセット。 値が大きいほど、フィルタリングが強くなり、ノイズが小さくなり、細部が少ない。 値範囲 [0, 1023], デフォルト値 0. |
| bf_add | デバッグパラメータ | 高頻度の両側フィルター融合の重量。 値が大きいほど、フィルタリングが強くなり、ノイズが小さくなり、細部が少ない。 値範囲は[0.0, 1.0]で、デフォルト値は0.5です。 |

<!-- Source EN PDF p.312; unit 3368 -->

| パラメータ名 | 変数 タイプ | 簡単な説明 |
|---|---|---|
| luma_point / luma_sigma | デバッグパラメータ | 異なるピクセルの明るさは、異なるノイズSIGMA曲線に対応しています。 luma_pointは範囲[0, 1023]のカーブの明るさの価値です。 luma_sigmaは、範囲[0, 1023]のノイズ強度値です。 |
| luma_point / hf_clip | デバッグパラメータ | 異なるピクセルの明るさの高周波値クリップの範囲。 値が高いほど、許容強度が最大である。 値範囲は[0, 1023]です。 デフォルト値 256。 |
| luma_point / local_sharp_strength | デバッグパラメータ | 異なるピクセルの明るさ、高周波重みの割合を計算します。 値が高いほど、高い周波数が優先され、画像のシャープさが高まります。 値範囲は[0, 1023]です。 デフォルト値 512. |
| prefilter_coeff | デバッグパラメータ | プレフィルタ演算子。 |
| GaussianFilter_coeff | デバッグパラメータ | ガウス フィルター演算子。 |
| hfBilateralFilter_coeff | デバッグパラメータ | 高頻度の両側のあるろ過オペレータ。 |

<!-- Source EN PDF p.312; unit 3369 -->

9.10.4.6  RK_SHARP_Params_V4_Select_t

<!-- Source EN PDF p.312; unit 3370 -->

【説明】 シャープネスモジュールのマニュアルモードアルゴリズムのプロパティを定義します。

<!-- Source EN PDF p.312; unit 3371 -->

【定義】

<!-- Source EN PDF p.312; unit 3372 -->

```text
 typedef struct RK_SHARP_Params_V4_Select_s
 {
     int enable;
     short luma_point    [RK_SHARP_V4_LUMA_POINT_NUM];
     short luma_sigma    [RK_SHARP_V4_LUMA_POINT_NUM];
     float pbf_gain      ;
     float pbf_add       ;
     float pbf_ratio     ;
     float gaus_ratio    ;
     float sharp_ratio   ;
     short hf_clip       [RK_SHARP_V4_LUMA_POINT_NUM];
     float bf_gain       ;
     float bf_add        ;
     float bf_ratio      ;
     short local_sharp_strength        [RK_SHARP_V4_LUMA_POINT_NUM];
     float prefilter_coeff[RK_SHARP_V4_PBF_DIAM * RK_SHARP_V4_PBF_DIAM];
     float GaussianFilter_coeff   [RK_SHARP_V4_RF_DIAM * RK_SHARP_V4_RF_DIAM];
     float hfBilateralFilter_coeff    [RK_SHARP_V4_BF_DIAM * RK_SHARP_V4_BF_DIAM];
```

<!-- Source EN PDF p.313; unit 3373 -->

```text
 } RK_SHARP_Params_V4_Select_t;
```

<!-- Source EN PDF p.313; unit 3374 -->

【メンバー】

<!-- Source EN PDF p.314; unit 3375 -->

| パラメータ名 | 変数 タイプ | 簡単な説明 |
|---|---|---|
| 有効にする | デバッグパラメータ | シャープモジュールはスイッチを有効にします。 1: モジュールは、0:モジュールを離れて開けます。 |
| イソ | デバッグパラメータ | 異なる ISO ギアは、異なるデバッグ パラメーターに対応します。現在サポートされているギアは 13 個のみです。 |
| pbf_gain | デバッグパラメータ | プレフィルタリングされたシグマは、比、値が大きいほど、フィルタリングが強く、ノイズが少なく、詳細が少ない。 値範囲 [0.0, 2.0], デフォルト値 1.0. |
| pbf_add | デバッグパラメータ | プレフィルタリングされたシグマのスーパーポジション、値が大きい、フィルタリングが強い、ノイズが少なく、細部が少ない。 値範囲 [0, 1023], デフォルト値 0. |
| pbf_ratio | デバッグパラメータ | プレフィルタの融合重量、値が大きい、フィルタリングが強い、ノイズが小さく、細部が少ない。 値範囲は[0.0, 1.0]で、デフォルト値は0.5です。 |
| gaus_ratio | デバッグパラメータ | 高周波数二国間フィルタリングのガイドされたイメージは、ガウスのフィルタリングと元の画像の融合の結果です。 値が大きいほど、ガウスの両側フィルタの指導重量が大きい。 値範囲 [0.0, 1.0], デフォルト値 0. |
| sharp_ratio | デバッグパラメータ | 強度を研ぎ、価値を高めて下さい、より強く鋭く。 値範囲 [0.0, 16], デフォルト値 6. |
| bf_gain | デバッグパラメータ | 高周波二国間フィルタリングシグマの割合は、値が大きいほど、フィルタリングが強くなり、ノイズが小さくなり、細部が少なくなります。 値範囲 [0.0, 2.0], デフォルト値 1.0. |
| bf_add | デバッグパラメータ | 高周波両面フィルタリングシグマの重合のオフセット。 値が大きいほど、フィルタリングが強くなり、ノイズが小さくなり、細部が少ない。 値範囲 [0, 1023], デフォルト値 0. |
| bf_add | デバッグパラメータ | 高頻度の両側フィルター融合の重量。 値が大きいほど、フィルタリングが強くなり、ノイズが小さくなり、細部が少ない。 値範囲は[0.0, 1.0]で、デフォルト値は0.5です。 |

<!-- Source EN PDF p.315; unit 3376 -->

| パラメータ名 | 変数 タイプ | 簡単な説明 |
|---|---|---|
| luma_point / luma_sigma | デバッグパラメータ | 異なるピクセルの明るさは、異なるノイズSIGMA曲線に対応しています。 luma_pointは範囲[0, 1023]のカーブの明るさの価値です。 luma_sigmaは、範囲[0, 1023]のノイズ強度値です。 |
| luma_point / hf_clip | デバッグパラメータ | 異なるピクセルの明るさの高周波値クリップの範囲。 値が高いほど、許容強度が最大である。 値範囲は[0, 1023]です。 デフォルト値 256。 |
| luma_point / local_sharp_strength | デバッグパラメータ | 異なるピクセルの明るさ、高周波重みの割合を計算します。 値が高いほど、高い周波数が優先され、画像のシャープさが高まります。 値範囲は[0, 1023]です。 デフォルト値 512. |
| prefilter_coeff | デバッグパラメータ | プレフィルタ演算子。 |
| GaussianFilter_coeff | デバッグパラメータ | ガウス フィルター演算子。 |
| hfBilateralFilter_coeff | デバッグパラメータ | 高頻度の両側のあるろ過オペレータ。 |

<!-- Source EN PDF p.315; unit 3377 -->

9.10.4.7  RK_SHARP_Fix_V4_t

<!-- Source EN PDF p.315; unit 3378 -->

【説明】 シャープニングモジュールのマニュアルモードレジスタ設定を定義します。

<!-- Source EN PDF p.315; unit 3379 -->

【定義】

<!-- Source EN PDF p.315; unit 3380 -->

```text
 typedef struct RK_SHARP_Fix_V4_s
 {
     // SHARP_SHARP_EN (0x0000)
     uint8_t sharp_clk_dis;
     uint8_t sharp_exgain_bypass;
     uint8_t sharp_center_mode;
     uint8_t sharp_bypass;
     uint8_t sharp_en;
     // SHARP_SHARP_RATIO  (0x0004)
     uint8_t sharp_sharp_ratio;
     uint8_t sharp_bf_ratio;
     uint8_t sharp_gaus_ratio;
     uint8_t sharp_pbf_ratio;
     // SHARP_SHARP_LUMA_DX (0x0008)
     uint8_t sharp_luma_dx[7];
     // SHARP_SHARP_PBF_SIGMA_INV_0 (0x000c - 0x0014)
     uint16_t sharp_pbf_sigma_inv[8];
     // SHARP_SHARP_BF_SIGMA_INV_0 (0x0018 -  0x0020)
     uint16_t sharp_bf_sigma_inv[8];
     // SHARP_SHARP_SIGMA_SHIFT (0x00024)
     uint8_t sharp_bf_sigma_shift;
     uint8_t sharp_pbf_sigma_shift;
     // SHARP_SHARP_EHF_TH_0 (0x0028 -  0x0030)
     uint16_t sharp_ehf_th[8];
     // SHARP_SHARP_CLIP_HF_0 (0x0034 -  0x003c)
     uint16_t sharp_clip_hf[8];
     // SHARP_SHARP_PBF_COEF (0x00040)
     uint8_t sharp_pbf_coef[3];
     // SHARP_SHARP_BF_COEF (0x00044)
     uint8_t sharp_bf_coef[3];
     // SHARP_SHARP_GAUS_COEF (0x00048 - 0x0004c)
     uint8_t sharp_gaus_coef[6];
 } RK_SHARP_Fix_V4_t;
```

<!-- Source EN PDF p.316; unit 3381 -->

【メンバー】

<!-- Source EN PDF p.317; unit 3382 -->

| パラメータ名 | パラメータの説明 |
|---|---|
| sharp_clk_dis | シャープなモジュールのクラックゲートの設定は、現時点でサポートされていない、デフォルトでは0です。 |
| sharp_exgain_bypass | 外部のローカルゲインモジュールがバイパスされているかどうか、この設定は現時点でサポートされていないため、デフォルトは0です。 |
| sharp_center_mode | 座標としてイメージセンターポイントをシャープにするか。 設定は現時点でサポートされていない、デフォルトは0です。 |
| sharp_bypass | シャープニングモジュールバイパス 1 : バイパス ; 0 : バイパスしない |
| sharp_en | シャープモジュール有効化 1: 有効化; 0 : 無効 |
| sharp_sharp_ratio | sharp_ratio: 強さ、0~15.9 を研ぐこと |
| sharp_bf_ratio | バイラテラルフィルターフュージョンウェイト、0~1.0 |
| sharp_gaus_ratio | gaus_ratio:ガウスフィルタフュージョン重量、値範囲[0.0, 1.0] |
| sharp_pbf_ratio | 両側接尾的なプレフィルタされた融合の重量値範囲は[0.0, 1.0]であり、デフォルト値は0.5 |
| sharp_luma_dx7 | ポイント6とポイント7の間の距離。 実際の距離は2^sw_sharp_luma_dx7と等しいです。 |
| sharp_luma_dx6 | ポイント5と6の間の距離 実際の距離は2^sw_sharp_luma_dx6と等しいです。 |
| sharp_luma_dx5 | ポイント4と5の間の距離 実際の距離は2^sw_sharp_luma_dx5と等しいです。 |
| sharp_luma_dx4 | ポイント3とポイント4の間の距離。 実際の距離は2^sw_sharp_luma_dx4と等しいです。 |
| sharp_luma_dx3 | ポイント2とポイント3の間の距離。 実際の距離は2^sw_sharp_luma_dx3と等しいです。 |
| sharp_luma_dx2 | ポイント1とポイント2の間の距離 実際の距離は2^sw_sharp_luma_dx2と等しいです。 |
| sharp_luma_dx1 | 0～1ポイント間の距離。 実際の距離は2^sw_sharp_luma_dx1と等しいです。 注意: トータル距離は1024と等しい必要があります。 |
| sharp_pbf_sigma_inv | シャープ pbf シグマ インバース |
| sharp_bf_sigma_inv | シャープ BF シグマ インバース |
| sharp_pbf_coef | フィルターフィルターコア付き両面シャープニングモジュール |
| sharp_bf_coef | 両側フィルター核 |
| sharp_gaus_coef | ガウス フィルター カーネル |

<!-- Source EN PDF p.318; unit 3383 -->

9.10.4.8  rk_aiq_sharp_strength_v4_t

<!-- Source EN PDF p.318; unit 3384 -->

【説明】 シャープニングモジュールのノイズ除去強度設定構造を定義します。

<!-- Source EN PDF p.318; unit 3385 -->

【定義】

<!-- Source EN PDF p.318; unit 3386 -->

```text
 typedef struct rk_aiq_sharp_strength_v4_s {
     rk_aiq_uapi_sync_t sync;
     float percent;
 } rk_aiq_sharp_strength_v4_t;
```

<!-- Source EN PDF p.318; unit 3387 -->

【メンバー】

<!-- Source EN PDF p.318; unit 3388 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期、非同期モードの選択については、「概要/API の説明」セクションを参照してください。 |
| パーセント | 研磨強度。値の範囲は 0.0 ～ 1.0 です。 |

<!-- Source EN PDF p.318; unit 3389 -->

### 9.11 ガンマ {#911---gamma}

<!-- Source EN PDF p.318; unit 3390 -->

#### 9.11.1 機能の説明 {#9111--description-of-the-feature}

<!-- Source EN PDF p.318; unit 3391 -->

gamma モジュールは、出力デバイスに合った画像の発光空間非線形変換を実行します。RK3588 は、以下のとおり、abscissa で 49 ポイント ログドメイン ガンマ曲線をサポートしています。

<!-- Source EN PDF p.318; unit 3392 -->

```text
 int X_isp30[49] = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 10, 12, 14, 16, 20, 24, 28, 32,
 40, 48, 56, 64, 80, 96, 112, 128, 160, 192, 224, 256, 320, 384, 448, 512, 640,
 768, 896, 1024, 1280, 1536, 1792, 2048, 2304, 2560, 2816, 3072, 3328, 3584, 3840,
 4095};
```

<!-- Source EN PDF p.318; unit 3393 -->

#### 9.11.2 機能レベルの API リファレンス {#9112--feature-level-api-reference}

<!-- Source EN PDF p.318; unit 3394 -->

9.11.2.1  rk_aiq_uapi2_setGammaCoef

<!-- Source EN PDF p.318; unit 3395 -->

【説明】

<!-- Source EN PDF p.318; unit 3396 -->

GammaCoef と SlopeAtZero を使用してガンマ カーブをすばやく設定します。ガンマ曲線は次のように生成されます。

<!-- Source EN PDF p.318; unit 3397 -->

```text
 for(int i = 0; i < 49; i++) {
     Y_isp30[i] = 4095 * pow(X_isp30[i] / 4095, 1 / GammaCoef + SlopeAtZero);
     Y_isp30[i] = LIMIT_VALUE(Y_isp30[i], 4095, 0);
  }
```

<!-- Source EN PDF p.318; unit 3398 -->

【文法】

<!-- Source EN PDF p.319; unit 3399 -->

```text
 XCamReturn rk_aiq_uapi2_setGammaCoef(const rk_aiq_sys_ctx_t* ctx, float
 GammaCoef, float SlopeAtZero);
```

<!-- Source EN PDF p.319; unit 3400 -->

【パラメータ】

<!-- Source EN PDF p.319; unit 3401 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| ガンマコフ | ガンマ係数、値範囲[0,100]、デフォルト値2.2、精度0.01 | 入力 |
| スロープアットゼロ | 暗い区域の斜面、価値範囲[-0.05,0.05]、デフォルト値0、精密0.001 | 入力 |

<!-- Source EN PDF p.319; unit 3402 -->

【戻り値】

<!-- Source EN PDF p.319; unit 3403 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.319; unit 3404 -->

【要件】

<!-- Source EN PDF p.319; unit 3405 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.319; unit 3406 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.319; unit 3407 -->

【説明】

<!-- Source EN PDF p.319; unit 3408 -->

API のガンマカーブがシーンに応じて切り替わらない場合、シーンが変わった場合は API でガンマカーブを再設定してください。

<!-- Source EN PDF p.319; unit 3409 -->

#### 9.11.3 機能レベルの API データ型 {#9113--feature-level-api-data-types}

<!-- Source EN PDF p.319; unit 3410 -->

#### 9.11.4 モジュールレベルの API リファレンス {#9114--module-level-api-reference}

<!-- Source EN PDF p.319; unit 3411 -->

9.11.4.1  rk_aiq_user_api2_agamma_SetAttrib

<!-- Source EN PDF p.319; unit 3412 -->

【説明】 ガンマソフトウェアのプロパティを設定します。

<!-- Source EN PDF p.319; unit 3413 -->

【文法】

<!-- Source EN PDF p.319; unit 3414 -->

```text
 XCamReturn
 rk_aiq_user_api2_agamma_v11_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx, const
 rk_aiq_gamma_v11_attrib_t* attr);
```

<!-- Source EN PDF p.319; unit 3415 -->

【パラメータ】

<!-- Source EN PDF p.320; unit 3416 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ガンマ ソフトウェア プロパティ構造体 | 入力 |

<!-- Source EN PDF p.320; unit 3417 -->

【戻り値】

<!-- Source EN PDF p.320; unit 3418 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.320; unit 3419 -->

【要件】

<!-- Source EN PDF p.320; unit 3420 -->

ヘッダファイル: rk_aiq_user_api2_agamma.h

<!-- Source EN PDF p.320; unit 3421 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.320; unit 3422 -->

【説明】

<!-- Source EN PDF p.320; unit 3423 -->

API のガンマカーブがシーンに応じて切り替わらない場合、シーンが変わった場合は API でガンマカーブを再設定してください。

<!-- Source EN PDF p.320; unit 3424 -->

9.11.4.2  rk_aiq_user_api2_agamma_GetAttrib

<!-- Source EN PDF p.320; unit 3425 -->

【説明】 ガンマソフトウェアのプロパティを取得します。

<!-- Source EN PDF p.320; unit 3426 -->

【文法】

<!-- Source EN PDF p.320; unit 3427 -->

```text
 XCamReturn
 rk_aiq_user_api2_agamma_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_gamma_attrib_t* attr);
```

<!-- Source EN PDF p.320; unit 3428 -->

【パラメータ】

<!-- Source EN PDF p.320; unit 3429 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ガンマ ソフトウェア プロパティ構造体 | 出力 |

<!-- Source EN PDF p.320; unit 3430 -->

【戻り値】

<!-- Source EN PDF p.320; unit 3431 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.320; unit 3432 -->

【要件】

<!-- Source EN PDF p.320; unit 3433 -->

ヘッダファイル: rk_aiq_user_api2_agamma.h

<!-- Source EN PDF p.321; unit 3434 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.321; unit 3435 -->

【説明】

<!-- Source EN PDF p.321; unit 3436 -->

#### 9.11.5 モジュールレベルの API データ型 {#9115--module-level-api-data-types}

<!-- Source EN PDF p.321; unit 3437 -->

9.11.5.1  rk_aiq_gamma_op_mode_t

<!-- Source EN PDF p.321; unit 3438 -->

【説明】 ガンマ動作モードを定義します。

<!-- Source EN PDF p.321; unit 3439 -->

【定義】

<!-- Source EN PDF p.321; unit 3440 -->

```text
 typedef enum rk_aiq_gamma_op_mode_s {
     RK_AIQ_GAMMA_MODE_OFF             = 0,
     RK_AIQ_GAMMA_MODE_MANUAL          = 1,
     RK_AIQ_GAMMA_MODE_FAST            = 2,
 } rk_aiq_gamma_op_mode_t;
```

<!-- Source EN PDF p.321; unit 3441 -->

【メンバー】

<!-- Source EN PDF p.321; unit 3442 -->

| メンバー名 | 説明 |
|---|---|
| RK_AIQ_GAMMA_MODE_OFF | APIオフモード |
| RK_AIQ_GAMMA_MODE_MANUAL | APIマニュアルモード |
| RK_AIQ_GAMMA_MODE_FAST | APIクイックモード |

<!-- Source EN PDF p.321; unit 3443 -->

9.11.5.2  Agamma_api_Fast_t

<!-- Source EN PDF p.321; unit 3444 -->

【説明】 高速モードでの Gamma プロパティを定義します。

<!-- Source EN PDF p.321; unit 3445 -->

GammaBeef と SlopeAtZero を使用してガンマ カーブをすばやく設定します。ガンマ曲線は次のように生成されます。

<!-- Source EN PDF p.321; unit 3446 -->

```text
 for(int i = 0; i < 49; i++) {
     Y_isp30[i] = 4095 * pow(X_isp30[i] / 4095, 1 / GammaCoef + SlopeAtZero);
     Y_isp30[i] = LIMIT_VALUE(Y_isp30[i], 4095, 0);
  }
```

<!-- Source EN PDF p.321; unit 3447 -->

【定義】

<!-- Source EN PDF p.321; unit 3448 -->

```text
 typedef struct Agamma_api_Fast_s {
     bool  en;
     float GammaCoef;
     float SlopeAtZero;
 } Agamma_api_Fast_t;
```

<!-- Source EN PDF p.321; unit 3449 -->

【メンバー】

<!-- Source EN PDF p.322; unit 3450 -->

| メンバー名 | 説明 |
|---|---|
| jp | スイッチ機能 |
| ガンマコフ | ガンマ係数、値範囲は0,100で、デフォルト値は2.2で、精度は0.01 |
| スロープアットゼロ | 暗領域の斜面は0.05と0.05で、デフォルト値は0であり、精度は0.001です。 |

<!-- Source EN PDF p.322; unit 3451 -->

9.11.5.3  GammaType_t

<!-- Source EN PDF p.322; unit 3452 -->

【説明】 ガンマカーブのX軸間隔タイププロパティを定義します。

<!-- Source EN PDF p.322; unit 3453 -->

【定義】

<!-- Source EN PDF p.322; unit 3454 -->

```text
 typedef enum GammaType_e {
    GAMMATYPE_LOG = 0,
    GAMMATYPE_EQU = 1,
 } GammaType_t;
```

<!-- Source EN PDF p.322; unit 3455 -->

【メンバー】

<!-- Source EN PDF p.322; unit 3456 -->

| メンバー名 | 説明 |
|---|---|
| GAMMATYPE_LOG | 不等間隔 |
| GAMMATYPE_EQU | 等間隔 |

<!-- Source EN PDF p.322; unit 3457 -->

9.11.5.4  Agamma_api_manualV21_t

<!-- Source EN PDF p.322; unit 3458 -->

【説明】RK356x のマニュアル gamma 属性を定義する

<!-- Source EN PDF p.322; unit 3459 -->

【定義】

<!-- Source EN PDF p.322; unit 3460 -->

```text
 typedef struct Agamma_api_manualV21_s {
    bool        Gamma_en;
    GammaType_t Gamma_out_segnum;
    uint16_t    Gamma_out_offset;
    uint16_t    Gamma_curve[CALIBDB_AGAMMA_KNOTS_NUM];
 } Agamma_api_manualV21_t;
```

<!-- Source EN PDF p.322; unit 3461 -->

【メンバー】

<!-- Source EN PDF p.323; unit 3462 -->

| メンバー名 | 説明 |
|---|---|
| Gamma_en | スイッチ機能 |
| Gamma_out_segnum | 手動ガンマ曲線X軸間隔タイプ、デフォルト値GAMMATYPE_LOG |
| Gamma_out_offset | 手動ガンマカーブ補正係数、値範囲[-2048、2048]、デフォルト値0、精度1。 |
| Gamma_curve | 手動ガンマ カーブ、値範囲 [0,4095]、精度 1 |

<!-- Source EN PDF p.323; unit 3463 -->

9.11.5.5  Agamma_api_manualV30_t

<!-- Source EN PDF p.323; unit 3464 -->

【説明】RK3588 のマニュアル gamma 属性を定義する

<!-- Source EN PDF p.323; unit 3465 -->

【定義】

<!-- Source EN PDF p.323; unit 3466 -->

```text
 typedef struct Agamma_api_manualV30_s {
    bool     Gamma_en;
    uint16_t Gamma_out_offset;
    uint16_t Gamma_curve[CALIBDB_AGAMMA_KNOTS_NUM_V30];
 } Agamma_api_manualV30_t;
```

<!-- Source EN PDF p.323; unit 3467 -->

【メンバー】

<!-- Source EN PDF p.323; unit 3468 -->

| メンバー名 | 説明 |
|---|---|
| Gamma_en | スイッチ機能 |
| Gamma_out_offset | 手動ガンマカーブ補正係数、値範囲[-2048、2048]、デフォルト値0、精度1。 |
| Gamma_curve | 手動ガンマ カーブ、値範囲 [0,4095]、精度 1 |

<!-- Source EN PDF p.323; unit 3469 -->

9.11.5.6  rk_aiq_gamma_attrV21_t

<!-- Source EN PDF p.323; unit 3470 -->

【説明】RK356xでGamma属性を定義する

<!-- Source EN PDF p.323; unit 3471 -->

【定義】

<!-- Source EN PDF p.323; unit 3472 -->

```text
 typedef struct rk_aiq_gamma_attrV21_s {
    rk_aiq_gamma_op_mode_t mode;
    Agamma_api_manualV21_t stManual;
    Agamma_api_Fast_t      stFast;
 } rk_aiq_gamma_attrV21_t;
```

<!-- Source EN PDF p.323; unit 3473 -->

【メンバー】

<!-- Source EN PDF p.324; unit 3474 -->

| メンバー名 | 説明 |
|---|---|
| モード | APIパターン |
| stManual | 手動ガンマパラメータ |
| stFast | クイックモードパラメータ |

<!-- Source EN PDF p.324; unit 3475 -->

9.11.5.7  rk_aiq_gamma_attrV30_t

<!-- Source EN PDF p.324; unit 3476 -->

【説明】RK3588 の下のガンマ属性を定義する

<!-- Source EN PDF p.324; unit 3477 -->

【定義】

<!-- Source EN PDF p.324; unit 3478 -->

```text
 typedef struct rk_aiq_gamma_attrV30_s {
    rk_aiq_gamma_op_mode_t mode;
    Agamma_api_manualV30_t stManual;
    Agamma_api_Fast_t      stFast;
 } rk_aiq_gamma_attrV30_t;
```

<!-- Source EN PDF p.324; unit 3479 -->

【メンバー】

<!-- Source EN PDF p.324; unit 3480 -->

| メンバー名 | 説明 |
|---|---|
| モード | APIスキーマ |
| stManual | 手動ガンマパラメータ |
| stFast | クイックモードパラメータ |

<!-- Source EN PDF p.324; unit 3481 -->

9.11.5.8  rk_aiq_gamma_attr_t

<!-- Source EN PDF p.324; unit 3482 -->

【説明】 Gammaプロパティを定義します。

<!-- Source EN PDF p.324; unit 3483 -->

【定義】

<!-- Source EN PDF p.324; unit 3484 -->

```text
 typedef struct rk_aiq_gamma_attr_s {
     rk_aiq_uapi_sync_t     sync;
     rk_aiq_gamma_attrV21_t atrrV21;
     rk_aiq_gamma_attrV30_t atrrV30;
 } rk_aiq_gamma_attr_t;
```

<!-- Source EN PDF p.324; unit 3485 -->

【メンバー】

<!-- Source EN PDF p.325; unit 3486 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | rk_aiq_uapi_sync_tの定義については、概要/APIの説明セクションを参照してください。 |
| atrrV21 | 手動ガンマ属性の下のRK356xの破片 |
| atrrV30 | 手動ガンマ属性の下のRK3588の破片 |

<!-- Source EN PDF p.325; unit 3487 -->

### 9.12 CCM {#912---ccm}

<!-- Source EN PDF p.325; unit 3488 -->

#### 9.12.1 機能の説明 {#9121--description-of-the-feature}

<!-- Source EN PDF p.325; unit 3489 -->

CCM (Color Correction Matrix) モジュールは、画像の色補正処理を実行します。

<!-- Source EN PDF p.325; unit 3490 -->

#### 9.12.2 機能レベルの API リファレンス {#9122--feature-level-api-reference}

<!-- Source EN PDF p.325; unit 3491 -->

9.12.2.1  rk_aiq_uapi2_setCCMMode

<!-- Source EN PDF p.325; unit 3492 -->

【説明】 CCMの動作モードを設定します。

<!-- Source EN PDF p.325; unit 3493 -->

【文法】

<!-- Source EN PDF p.325; unit 3494 -->

```text
 XCamReturn rk_aiq_uapi2_setCCMMode(const rk_aiq_sys_ctx_t* ctx, opMode_t mode);
```

<!-- Source EN PDF p.325; unit 3495 -->

【パラメータ】

<!-- Source EN PDF p.325; unit 3496 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| モード | 動作モード:値範囲:{OP_AUTO、OP_MANUAL} | 入力 |

<!-- Source EN PDF p.325; unit 3497 -->

【戻り値】

<!-- Source EN PDF p.325; unit 3498 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.325; unit 3499 -->

【要件】

<!-- Source EN PDF p.325; unit 3500 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.325; unit 3501 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.325; unit 3502 -->

【例】

<!-- Source EN PDF p.326; unit 3503 -->

sample_accm_module.cppの「sample_set_ccm_manual」/「sample_set_ccm_auto」を参照して、手動/自動モードを設定してください。

<!-- Source EN PDF p.326; unit 3504 -->

9.12.2.2  rk_aiq_uapi2_getCCMMode

<!-- Source EN PDF p.326; unit 3505 -->

【説明】 CCMの動作モードを取得します。

<!-- Source EN PDF p.326; unit 3506 -->

【文法】

<!-- Source EN PDF p.326; unit 3507 -->

```text
 XCamReturn rk_aiq_uapi2_getCCMMode(const rk_aiq_sys_ctx_t* ctx, opMode_t *mode);
```

<!-- Source EN PDF p.326; unit 3508 -->

【パラメータ】

<!-- Source EN PDF p.326; unit 3509 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| モード | 動作モード:値範囲:{OP_AUTO、OP_MANUAL} | 出力 |

<!-- Source EN PDF p.326; unit 3510 -->

【戻り値】

<!-- Source EN PDF p.326; unit 3511 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.326; unit 3512 -->

【要件】

<!-- Source EN PDF p.326; unit 3513 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.326; unit 3514 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.326; unit 3515 -->

【例】

<!-- Source EN PDF p.326; unit 3516 -->

作業モードのsample_accm_module.cppの「sample_get_ccm_mode」を参照してください。

<!-- Source EN PDF p.326; unit 3517 -->

9.12.2.3  rk_aiq_uapi2_setMCcCoef

<!-- Source EN PDF p.326; unit 3518 -->

【説明】 マニュアルモードでは、色補正マトリックスと R/G/B チャンネルオフセットを含む CCM マトリックスを設定します。

<!-- Source EN PDF p.326; unit 3519 -->

【文法】

<!-- Source EN PDF p.326; unit 3520 -->

```text
 XCamReturn rk_aiq_uapi2_setMCcCoef(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_ccm_matrix_t *mccm);
```

<!-- Source EN PDF p.326; unit 3521 -->

【パラメータ】

<!-- Source EN PDF p.327; unit 3522 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| カートン | 手動モードのCCMのマトリックス、色の訂正の行列およびR/G/Bチャネルのオフセットを含む | 入力 |

<!-- Source EN PDF p.327; unit 3523 -->

【戻り値】

<!-- Source EN PDF p.327; unit 3524 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.327; unit 3525 -->

【要件】

<!-- Source EN PDF p.327; unit 3526 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.327; unit 3527 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.327; unit 3528 -->

【例】

<!-- Source EN PDF p.327; unit 3529 -->

マニュアルCCM行列を設定するには、sample_accm_module.cppの「sample_set_ccm_manual_matrix」を参照してください。

<!-- Source EN PDF p.327; unit 3530 -->

9.12.2.4  rk_aiq_uapi2_getMCcCoef

<!-- Source EN PDF p.327; unit 3531 -->

【説明】 色補正マトリックスとR/G/Bチャンネルオフセットを含むCCMマトリックスを取得します。

<!-- Source EN PDF p.327; unit 3532 -->

【文法】

<!-- Source EN PDF p.327; unit 3533 -->

```text
 XCamReturn rk_aiq_uapi2_getMCcCoef(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_ccm_matrix_t *mccm);
```

<!-- Source EN PDF p.327; unit 3534 -->

【パラメータ】

<!-- Source EN PDF p.327; unit 3535 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| カートン | CCM のマトリックス、色の訂正の行列および R/G/B チャネルのオフセットを含む | 出力 |

<!-- Source EN PDF p.327; unit 3536 -->

【戻り値】

<!-- Source EN PDF p.327; unit 3537 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.328; unit 3538 -->

【要件】

<!-- Source EN PDF p.328; unit 3539 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.328; unit 3540 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.328; unit 3541 -->

【例】

<!-- Source EN PDF p.328; unit 3542 -->

以下は、sample_accm_module.cppの「sample_get_ccm_manual_matrix」を参照して、CCM 行列を取得する。

<!-- Source EN PDF p.328; unit 3543 -->

9.12.2.5  rk_aiq_uapi2_getACcmSat

<!-- Source EN PDF p.328; unit 3544 -->

【説明】 自動モードで CCM 飽和度を取得します。

<!-- Source EN PDF p.328; unit 3545 -->

【文法】

<!-- Source EN PDF p.328; unit 3546 -->

```text
 XCamReturn rk_aiq_uapi2_getACcmSat(const rk_aiq_sys_ctx_t* ctx,  float
 *finalsat);
```

<!-- Source EN PDF p.328; unit 3547 -->

【パラメータ】

<!-- Source EN PDF p.328; unit 3548 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| ファイナルサット | 彩度、マニュアルモードは0 | 出力 |

<!-- Source EN PDF p.328; unit 3549 -->

【戻り値】

<!-- Source EN PDF p.328; unit 3550 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.328; unit 3551 -->

【要件】

<!-- Source EN PDF p.328; unit 3552 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.328; unit 3553 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.328; unit 3554 -->

【例】

<!-- Source EN PDF p.328; unit 3555 -->

自動モードでCCM飽和のためのsample_accm_module.cppの「sample_get_accm_sat」を参照してください。

<!-- Source EN PDF p.328; unit 3556 -->

9.12.2.6  rk_aiq_uapi2_getACcmMatrixName

<!-- Source EN PDF p.328; unit 3557 -->

【説明】 自動モードでの CCM マトリクス名を取得します。

<!-- Source EN PDF p.328; unit 3558 -->

【文法】

<!-- Source EN PDF p.328; unit 3559 -->

```text
 XCamReturn rk_aiq_uapi2_getACcmMatrixName(const rk_aiq_sys_ctx_t* ctx, char
 **ccm_name);
```

<!-- Source EN PDF p.329; unit 3560 -->

【パラメータ】

<!-- Source EN PDF p.329; unit 3561 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| ccm_name | CCM マトリックス名 | 出力 |

<!-- Source EN PDF p.329; unit 3562 -->

【戻り値】

<!-- Source EN PDF p.329; unit 3563 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.329; unit 3564 -->

【要件】

<!-- Source EN PDF p.329; unit 3565 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.329; unit 3566 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.329; unit 3567 -->

【例】

<!-- Source EN PDF p.329; unit 3568 -->

sample_accm_module.cppの「sample_get_accm_matrix_name」を参考に、自動モードでCM飽和を得ることができます。

<!-- Source EN PDF p.329; unit 3569 -->

#### 9.12.3 機能レベルの API データ型 {#9123--functional-level-api-data-types}

<!-- Source EN PDF p.329; unit 3570 -->

9.12.3.1  opMode_t

<!-- Source EN PDF p.329; unit 3571 -->

【説明】 CCMの動作モードを定義します。

<!-- Source EN PDF p.329; unit 3572 -->

【定義】

<!-- Source EN PDF p.329; unit 3573 -->

```text
 typedef enum opMode_e {
     OP_AUTO = 0,
     OP_MANUAL = 1,
     OP_INVAL
 } opMode_t;
```

<!-- Source EN PDF p.329; unit 3574 -->

【メンバー】

<!-- Source EN PDF p.329; unit 3575 -->

| メンバー名 | 説明 |
|---|---|
| OP_AUTO | 自動モード |
| OP_MANUAL | マニュアルモード |
| OP_INVAL | 無効な値 |

<!-- Source EN PDF p.330; unit 3576 -->

9.12.3.2  rk_aiq_ccm_matrix_t

<!-- Source EN PDF p.330; unit 3577 -->

【説明】 CCMマトリックスを定義します。

<!-- Source EN PDF p.330; unit 3578 -->

【定義】

<!-- Source EN PDF p.330; unit 3579 -->

```text
 typedef struct rk_aiq_ccm_matrix_s {
     float  ccMatrix[9];
     float  ccOffsets[3];
 } rk_aiq_ccm_matrix_t;
```

<!-- Source EN PDF p.330; unit 3580 -->

【メンバー】

<!-- Source EN PDF p.330; unit 3581 -->

| メンバー名 | 説明 |
|---|---|
| ccMatrix | 手動モードの色の補正行列;値範囲: [-8, 7.992] |
| ccOffsets | 手動モードのRGBの部品のオフセット;値の範囲: [-4096、4095] |

<!-- Source EN PDF p.330; unit 3582 -->

#### 9.12.4 モジュールレベルの API リファレンス {#9124--module-level-api-reference}

<!-- Source EN PDF p.330; unit 3583 -->

9.12.4.1  rk_aiq_user_api2_accm_v2_SetAttrib

<!-- Source EN PDF p.330; unit 3584 -->

【説明】 CCMのプロパティを設定します。

<!-- Source EN PDF p.330; unit 3585 -->

【文法】

<!-- Source EN PDF p.330; unit 3586 -->

```text
 XCamReturn
 rk_aiq_user_api2_accm_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ccm_attrib_t attr);
```

<!-- Source EN PDF p.330; unit 3587 -->

【パラメータ】

<!-- Source EN PDF p.330; unit 3588 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | CCMのプロパティパラメータ | 入力 |

<!-- Source EN PDF p.330; unit 3589 -->

【戻り値】

<!-- Source EN PDF p.330; unit 3590 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.331; unit 3591 -->

【要件】

<!-- Source EN PDF p.331; unit 3592 -->

ヘッダファイル: rk_aiq_user_api2_accm.h、rk_aiq_uapi_accm_int.h

<!-- Source EN PDF p.331; unit 3593 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.331; unit 3594 -->

【例】

<!-- Source EN PDF p.331; unit 3595 -->

sample_accm_module.cppの「sample_ccm_setCcmAttr」を参考に、CCMプロパティを設定してください。

<!-- Source EN PDF p.331; unit 3596 -->

9.12.4.2  rk_aiq_user_api2_accm_GetAttrib

<!-- Source EN PDF p.331; unit 3597 -->

【説明】 CCMプロパティを取得します。

<!-- Source EN PDF p.331; unit 3598 -->

【文法】

<!-- Source EN PDF p.331; unit 3599 -->

```text
 XCamReturn
 rk_aiq_user_api2_accm_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ccm_attrib_t *attr);
```

<!-- Source EN PDF p.331; unit 3600 -->

【パラメータ】

<!-- Source EN PDF p.331; unit 3601 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | CCMのパラメータプロパティ | 出力 |

<!-- Source EN PDF p.331; unit 3602 -->

【戻り値】

<!-- Source EN PDF p.331; unit 3603 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.331; unit 3604 -->

【要件】

<!-- Source EN PDF p.331; unit 3605 -->

ヘッダファイル: rk_aiq_user_api2_accm.h、rk_aiq_uapi_accm_int.h

<!-- Source EN PDF p.331; unit 3606 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.331; unit 3607 -->

【例】

<!-- Source EN PDF p.331; unit 3608 -->

sample_accm_module.cppの「sample_ccm_getCcmAttr」を参考に、CCM属性を取得できます。

<!-- Source EN PDF p.331; unit 3609 -->

9.12.4.3  rk_aiq_user_api2_accm_QueryCcmInfo

<!-- Source EN PDF p.331; unit 3610 -->

【説明】 CCM情報を問い合わせます。

<!-- Source EN PDF p.331; unit 3611 -->

【文法】

<!-- Source EN PDF p.332; unit 3612 -->

```text
 XCamReturn
 rk_aiq_user_api2_accm_QueryCcmInfo(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ccm_querry_info_t *ccm_querry_info);
```

<!-- Source EN PDF p.332; unit 3613 -->

【パラメータ】

<!-- Source EN PDF p.332; unit 3614 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| ccm_querry_info | CCM クエリの内容 | 出力 |

<!-- Source EN PDF p.332; unit 3615 -->

【戻り値】

<!-- Source EN PDF p.332; unit 3616 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.332; unit 3617 -->

【要件】

<!-- Source EN PDF p.332; unit 3618 -->

ヘッダファイル: rk_aiq_user_api2_accm.h、rk_aiq_uapi_accm_int.h

<!-- Source EN PDF p.332; unit 3619 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.332; unit 3620 -->

【例】

<!-- Source EN PDF p.332; unit 3621 -->

sample_accm_module.cppの「sample_query_ccm_info」を参考に、CCM情報を取り扱う。

<!-- Source EN PDF p.332; unit 3622 -->

#### 9.12.5 モジュールレベルの API データ型 {#9125--module-level-api-data-types}

<!-- Source EN PDF p.332; unit 3623 -->

9.12.5.1  rk_aiq_ccm_op_mode_t

<!-- Source EN PDF p.332; unit 3624 -->

【説明】 CCMの動作モードを定義します。

<!-- Source EN PDF p.332; unit 3625 -->

【定義】

<!-- Source EN PDF p.332; unit 3626 -->

```text
 typedef enum rk_aiq_ccm_op_mode_s {
     RK_AIQ_CCM_MODE_INVALID                     = 0,
     RK_AIQ_CCM_MODE_MANUAL                      = 1,
     RK_AIQ_CCM_MODE_AUTO                        = 2,
     RK_AIQ_CCM_MODE_MAX
 } rk_aiq_ccm_op_mode_t;
```

<!-- Source EN PDF p.332; unit 3627 -->

【メンバー】

<!-- Source EN PDF p.333; unit 3628 -->

| メンバー名 | 説明 |
|---|---|
| RK_AIQ_CCM_MODE_INVALID | CCM無効モード |
| RK_AIQ_CCM_MODE_MANUAL | CCMマニュアルモード |
| RK_AIQ_CCM_MODE_AUTO | CCM 自動モード |

<!-- Source EN PDF p.333; unit 3629 -->

9.12.5.2  rk_aiq_ccm_mccm_attrib_t

<!-- Source EN PDF p.333; unit 3630 -->

【説明】 手動CCMプロパティを定義します。

<!-- Source EN PDF p.333; unit 3631 -->

【定義】

<!-- Source EN PDF p.333; unit 3632 -->

```text
 typedef struct rk_aiq_ccm_mccm_attrib_s {
     float  ccMatrix[9];
     float  ccOffsets[3];
     float  y_alpha_curve[17];
     float low_bound_pos_bit;
 } rk_aiq_ccm_mccm_attrib_t;
```

<!-- Source EN PDF p.333; unit 3633 -->

【メンバー】

<!-- Source EN PDF p.333; unit 3634 -->

| メンバー名 | 説明 |
|---|---|
| ccMatrix | カラー補正行列;値範囲: [-8, 7.992] |
| ccOffsets | RGB コンポーネントのオフセット; 値範囲: [-4096, 4095] |
| y_alpha_curve | ピクセル明るさ(12bit)に関連する色の補正強度調整曲線の強度設定。 有効な値: [0x0, 0x400], 0x400 は 1 回の強度を表します, 0x0 は補正しません |
| low_bound_pos_bit | 画素輝度(12bit)調整曲線の明るさ範囲は[0, 2^low_bound_pos_bit]と[4095-2^low_bound_pos_bit, 4095]です。 有効な値: [0,10] |

<!-- Source EN PDF p.333; unit 3635 -->

9.12.5.3  rk_aiq_ccm_color_inhibition_t

<!-- Source EN PDF p.333; unit 3636 -->

【説明】 CCMカラー抑制レベルを定義します。

<!-- Source EN PDF p.333; unit 3637 -->

【定義】

<!-- Source EN PDF p.334; unit 3638 -->

```text
 typedef struct rk_aiq_ccm_color_inhibition_s {
     float sensorGain[RK_AIQ_ACCM_COLOR_GAIN_NUM];
     float level[RK_AIQ_ACCM_COLOR_GAIN_NUM];
 } rk_aiq_ccm_color_inhibition_t;
```

<!-- Source EN PDF p.334; unit 3639 -->

【メンバー】

<!-- Source EN PDF p.334; unit 3640 -->

| メンバー名 | 説明 |
|---|---|
| sensorGain | 露出ゲイン成分 |
| レベル | 色の抑制レベル;値範囲: [0,100];デフォルト値は 0 |

<!-- Source EN PDF p.334; unit 3641 -->

9.12.5.4  rk_aiq_ccm_color_saturation_t

<!-- Source EN PDF p.334; unit 3642 -->

【説明】 自動 CCM の彩度レベルを定義します。

<!-- Source EN PDF p.334; unit 3643 -->

【定義】

<!-- Source EN PDF p.334; unit 3644 -->

```text
 typedef struct rk_aiq_ccm_color_saturation_s {
     float sensorGain[RK_AIQ_ACCM_COLOR_GAIN_NUM];
     float level[RK_AIQ_ACCM_COLOR_GAIN_NUM];
 } rk_aiq_ccm_color_saturation_t;
```

<!-- Source EN PDF p.334; unit 3645 -->

【メンバー】

<!-- Source EN PDF p.334; unit 3646 -->

| メンバー名 | 説明 |
|---|---|
| sensorGain | 露出ゲイン成分 |
| レベル | 色の飽和レベル;値範囲:[0,100];デフォルト値は100です |

<!-- Source EN PDF p.334; unit 3647 -->

9.12.5.5  rk_aiq_ccm_accm_attrib_t

<!-- Source EN PDF p.334; unit 3648 -->

【説明】 自動CCMプロパティを定義します。

<!-- Source EN PDF p.334; unit 3649 -->

【定義】

<!-- Source EN PDF p.334; unit 3650 -->

```text
 typedef struct rk_aiq_ccm_accm_attrib_s {
     rk_aiq_ccm_color_inhibition_t color_inhibition;
     rk_aiq_ccm_color_saturation_t color_saturation;
 } rk_aiq_ccm_accm_attrib_t;
```

<!-- Source EN PDF p.334; unit 3651 -->

【メンバー】

<!-- Source EN PDF p.335; unit 3652 -->

| メンバー名 | 説明 |
|---|---|
| color_inhibition | CCM色抑制レベル |
| color_saturation | CCMの彩度レベル |

<!-- Source EN PDF p.335; unit 3653 -->

9.12.5.6  rk_aiq_ccm_attrib_t

<!-- Source EN PDF p.335; unit 3654 -->

【説明】 CCMのプロパティを定義します。

<!-- Source EN PDF p.335; unit 3655 -->

【定義】

<!-- Source EN PDF p.335; unit 3656 -->

```text
 typedef struct rk_aiq_ccm_attrib_s {
     rk_aiq_uapi_sync_t sync;
     bool byPass;
     rk_aiq_ccm_op_mode_t mode;
     rk_aiq_ccm_mccm_attrib_t stManual;
     rk_aiq_ccm_accm_attrib_t stAuto;
     CalibDbV2_Ccm_Para_V2_t stTool;
 } rk_aiq_ccm_attrib_t;
```

<!-- Source EN PDF p.335; unit 3657 -->

【メンバー】

<!-- Source EN PDF p.335; unit 3658 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期/非同期信号、rk_aiq_uapi_sync_tの定義説明を参照してください。 |
| byPass | モジュール処理をスキップします。真のスキップCCM、偽のCCMは有効にします |
| モード | 作業モードの選択;値範囲:手動および自動モードを示す{RK_AIQ_CCM_MODE_MANUAL、RK_AIQ_CCM_MODE_AUTO} |
| stManual | 手動モードのプロパティパラメータの設定 |
| stAuto | 自動モードのプロパティパラメータの設定 |
| stTool | ツールモードでのパラメータ設定、設定不要 |

<!-- Source EN PDF p.335; unit 3659 -->

9.12.5.7  rk_aiq_ccm_querry_info_t

<!-- Source EN PDF p.335; unit 3660 -->

【説明】 CCMクエリ情報を定義します。

<!-- Source EN PDF p.335; unit 3661 -->

【定義】

<!-- Source EN PDF p.336; unit 3662 -->

```text
 typedef struct rk_aiq_ccm_querry_info_s {
     bool ccm_en;
     float  ccMatrix[9];
     float  ccOffsets[3];
     float  y_alpha_curve[CCM_CURVE_DOT_NUM];
     float low_bound_pos_bit;
     float color_inhibition_level;
     float color_saturation_level;
     float finalSat;
     char  ccmname1[25];
     char  ccmname2[25];
 } rk_aiq_ccm_querry_info_t;
```

<!-- Source EN PDF p.336; unit 3663 -->

【メンバー】

<!-- Source EN PDF p.336; unit 3664 -->

| メンバー名 | 説明 |
|---|---|
| ccm_en | 有効にしている CCM は false が有効になっています。 |
| ccMatrix | CCM の有効な訂正のマトリックス; 値範囲: [-8,7.992] |
| ccOffsets | 有効なRGBのコンポーネントのオフセット;値の範囲: [-4096,4095] |
| y_alpha_curve | ピクセル明るさ(12bit)に関連する色の補正強度調整曲線の強度設定。 値範囲: [0x0, 0x400]. 0x400 は 1 回の強度を示します、0x0 は訂正を示しません |
| low_bound_pos_bit | 画素輝度(12bit)調整曲線の明るさ範囲は[0, 2^low_bound_pos_bit]と[4095-2^low_bound_pos_bit, 4095]です。 有効な値: [0,10] |
| color_inhibition_level | CCMカラー抑制レベル（オートモードのみ） |
| color_saturation_level | CCM 彩度レベル (自動モードのみ) |
| finalSat | 現在の行列に対応する飽和値(自動モードのみ対応) |
| ccmname1の | 現在の行列の計算を補うために使用される校正行列の名前(自動モードのみ) |
| ccmname2 | 現在の行列の計算を補うために使用される校正行列の名前(自動モードのみ) |

<!-- Source EN PDF p.337; unit 3665 -->

### 9.13 3DLUT {#913---3dlut}

<!-- Source EN PDF p.337; unit 3666 -->

#### 9.13.1 機能の説明 {#9131--description-of-the-feature}

<!-- Source EN PDF p.337; unit 3667 -->

3DLUT (3D ルックアップ テーブル) モジュールは、RGB 空間で画像のカラー マッピングを実行します。

<!-- Source EN PDF p.337; unit 3668 -->

#### 9.13.2 機能レベル API リファレンス {#9132--functional-level-api-reference}

<!-- Source EN PDF p.337; unit 3669 -->

9.13.2.1  rk_aiq_uapi2_setLut3dMode

<!-- Source EN PDF p.337; unit 3670 -->

【説明】 3DLUTの動作モードを設定します。

<!-- Source EN PDF p.337; unit 3671 -->

【文法】

<!-- Source EN PDF p.337; unit 3672 -->

```text
 XCamReturn rk_aiq_uapi2_setLut3dMode(const rk_aiq_sys_ctx_t* ctx, opMode_t mode);
```

<!-- Source EN PDF p.337; unit 3673 -->

【パラメータ】

<!-- Source EN PDF p.337; unit 3674 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| モード | 動作モード:値範囲:{OP_AUTO、OP_MANUAL} | 入力 |

<!-- Source EN PDF p.337; unit 3675 -->

【戻り値】

<!-- Source EN PDF p.337; unit 3676 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.337; unit 3677 -->

【要件】

<!-- Source EN PDF p.337; unit 3678 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.337; unit 3679 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.337; unit 3680 -->

【例】

<!-- Source EN PDF p.337; unit 3681 -->

sample_a3dlut_module.cppの「sample_set_a3dlut_manual」/「sample_set_a3dlut_auto」を参照して、手動/自動モードを設定してください。

<!-- Source EN PDF p.337; unit 3682 -->

9.13.2.2  rk_aiq_uapi2_getLut3dMode

<!-- Source EN PDF p.337; unit 3683 -->

【説明】 3DLUTの動作モードを取得します。

<!-- Source EN PDF p.337; unit 3684 -->

【文法】

<!-- Source EN PDF p.338; unit 3685 -->

```text
 XCamReturn rk_aiq_uapi2_getLut3dMode(const rk_aiq_sys_ctx_t* ctx, opMode_t
 *mode);
```

<!-- Source EN PDF p.338; unit 3686 -->

【パラメータ】

<!-- Source EN PDF p.338; unit 3687 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| モード | 作業モード | 出力 |

<!-- Source EN PDF p.338; unit 3688 -->

【戻り値】

<!-- Source EN PDF p.338; unit 3689 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.338; unit 3690 -->

【要件】

<!-- Source EN PDF p.338; unit 3691 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.338; unit 3692 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.338; unit 3693 -->

【例】

<!-- Source EN PDF p.338; unit 3694 -->

sample_a3dlut_module.cppの「sample_get_a3dlut_mode」を参考に、手動/自動モードを設定してください。

<!-- Source EN PDF p.338; unit 3695 -->

9.13.2.3  rk_aiq_uapi2_setM3dLut

<!-- Source EN PDF p.338; unit 3696 -->

【説明】 3DLUT手動3Dルックアップテーブルを設定します。

<!-- Source EN PDF p.338; unit 3697 -->

【文法】

<!-- Source EN PDF p.338; unit 3698 -->

```text
 XCamReturn rk_aiq_uapi2_setM3dLut(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_lut3d_table_t *mlut);
```

<!-- Source EN PDF p.338; unit 3699 -->

【パラメータ】

<!-- Source EN PDF p.338; unit 3700 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| ムルート | 3Dルックアップテーブル | 入力 |

<!-- Source EN PDF p.338; unit 3701 -->

【戻り値】

<!-- Source EN PDF p.338; unit 3702 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.339; unit 3703 -->

【要件】

<!-- Source EN PDF p.339; unit 3704 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.339; unit 3705 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.339; unit 3706 -->

【例】

<!-- Source EN PDF p.339; unit 3707 -->

sample_a3dlut_module.cppの「sample_set_a3dlut_manual_lut」を参考に、3D マニュアル3D のルックアップテーブルをセットアップします。

<!-- Source EN PDF p.339; unit 3708 -->

9.13.2.4  rk_aiq_uapi2_getM3dLut

<!-- Source EN PDF p.339; unit 3709 -->

【説明】 3DLUT 3D ルックアップテーブルを取得します。

<!-- Source EN PDF p.339; unit 3710 -->

【文法】

<!-- Source EN PDF p.339; unit 3711 -->

```text
 XCamReturn rk_aiq_uapi2_getM3dLut(const rk_aiq_sys_ctx_t* ctx,
  rk_aiq_lut3d_table_t *mlut);
```

<!-- Source EN PDF p.339; unit 3712 -->

【パラメータ】

<!-- Source EN PDF p.339; unit 3713 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| ムルート | 3Dルックアップテーブル | 出力 |

<!-- Source EN PDF p.339; unit 3714 -->

【戻り値】

<!-- Source EN PDF p.339; unit 3715 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.339; unit 3716 -->

【要件】

<!-- Source EN PDF p.339; unit 3717 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.339; unit 3718 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.339; unit 3719 -->

【例】

<!-- Source EN PDF p.339; unit 3720 -->

3DLUT 3D の検索表は、sample_a3dlut_module.cpp の「sample_get_a3dlut_lut」を参照してください。

<!-- Source EN PDF p.339; unit 3721 -->

9.13.2.5  rk_aiq_uapi2_getA3dLutStrth

<!-- Source EN PDF p.339; unit 3722 -->

【説明】 3DLUTを取得して強度を調整します。

<!-- Source EN PDF p.339; unit 3723 -->

【文法】

<!-- Source EN PDF p.339; unit 3724 -->

```text
 XCamReturn rk_aiq_uapi2_getA3dLutStrth(const rk_aiq_sys_ctx_t* ctx, float alpha);
```

<!-- Source EN PDF p.340; unit 3725 -->

【パラメータ】

<!-- Source EN PDF p.340; unit 3726 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| アルファ | 3DLUT変調強度 | 出力 |

<!-- Source EN PDF p.340; unit 3727 -->

【戻り値】

<!-- Source EN PDF p.340; unit 3728 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.340; unit 3729 -->

【要件】

<!-- Source EN PDF p.340; unit 3730 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.340; unit 3731 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.340; unit 3732 -->

【例】

<!-- Source EN PDF p.340; unit 3733 -->

3DLUT調整強度のsample_a3dlut_module.cppの「sample_get_a3dlut_strength」を参照してください。

<!-- Source EN PDF p.340; unit 3734 -->

9.13.2.6  rk_aiq_uapi2_getA3dLutName

<!-- Source EN PDF p.340; unit 3735 -->

【説明】 3DLUTテーブル名を自動モードで取得します。

<!-- Source EN PDF p.340; unit 3736 -->

【文法】

<!-- Source EN PDF p.340; unit 3737 -->

```text
 XCamReturn rk_aiq_uapi2_getA3dLutName(const rk_aiq_sys_ctx_t* ctx, char *name);
```

<!-- Source EN PDF p.340; unit 3738 -->

【パラメータ】

<!-- Source EN PDF p.340; unit 3739 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| 名前 | 3DLUTテーブル名 | 出力 |

<!-- Source EN PDF p.340; unit 3740 -->

【戻り値】

<!-- Source EN PDF p.340; unit 3741 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.340; unit 3742 -->

【要件】

<!-- Source EN PDF p.340; unit 3743 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.341; unit 3744 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.341; unit 3745 -->

【例】

<!-- Source EN PDF p.341; unit 3746 -->

sample_a3dlut_module.cppの「sample_get_a3dlut_lutname」を参考に、自動モードで3DLUTテーブル名を取得できます。

<!-- Source EN PDF p.341; unit 3747 -->

#### 9.13.3 機能レベルの API データ型 {#9133--functional-level-api-data-types}

<!-- Source EN PDF p.341; unit 3748 -->

9.13.3.1  opMode_t

<!-- Source EN PDF p.341; unit 3749 -->

【説明】 3DLUTの動作モードを定義します。

<!-- Source EN PDF p.341; unit 3750 -->

【定義】

<!-- Source EN PDF p.341; unit 3751 -->

```text
 typedef enum opMode_e {
     OP_AUTO = 0,
     OP_MANUALl = 1,
     OP_INVAL
 } opMode_t;
```

<!-- Source EN PDF p.341; unit 3752 -->

【メンバー】

<!-- Source EN PDF p.341; unit 3753 -->

| メンバー名 | 説明 |
|---|---|
| OP_AUTO | 自動モード |
| OP_MANUALl | マニュアルモード |
| OP_INVAL | 無効な値 |

<!-- Source EN PDF p.341; unit 3754 -->

9.13.3.2  rk_aiq_lut3d_table_t

<!-- Source EN PDF p.341; unit 3755 -->

【説明】 3DLUT 3D ルックアップテーブルを定義します。

<!-- Source EN PDF p.341; unit 3756 -->

【定義】

<!-- Source EN PDF p.341; unit 3757 -->

```text
 typedef struct rk_aiq_lut3d_table_s{
     unsigned short look_up_table_r[729];
     unsigned short look_up_table_g[729];
     unsigned short look_up_table_b[729];
 } rk_aiq_lut3d_table_t;
```

<!-- Source EN PDF p.341; unit 3758 -->

【メンバー】

<!-- Source EN PDF p.342; unit 3759 -->

| メンバー名 | 説明 |
|---|---|
| look_up_table_r | 手動モードのRチャンネル検索テーブル、値範囲:[0x0, 0x3ff] |
| look_up_table_g | 手動モードのGチャネルの検索テーブル;値範囲:[0x0, 0xfff] |
| look_up_table_b | 手動モードのBチャネルの検索テーブル;値範囲:[0x0, 0x3ff] |

<!-- Source EN PDF p.342; unit 3760 -->

#### 9.13.4 モジュールレベルの API リファレンス {#9134--module-level-api-reference}

<!-- Source EN PDF p.342; unit 3761 -->

9.13.4.1  rk_aiq_user_api2_a3dlut_SetAttrib

<!-- Source EN PDF p.342; unit 3762 -->

【説明】 3DLUTプロパティを設定します。

<!-- Source EN PDF p.342; unit 3763 -->

【文法】

<!-- Source EN PDF p.342; unit 3764 -->

```text
 XCamReturn rk_aiq_user_api2_a3dlut_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_lut3d_attrib_t attr);
```

<!-- Source EN PDF p.342; unit 3765 -->

【パラメータ】

<!-- Source EN PDF p.342; unit 3766 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | 3DLUTパラメータのプロパティ | 入力 |

<!-- Source EN PDF p.342; unit 3767 -->

【戻り値】

<!-- Source EN PDF p.342; unit 3768 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.342; unit 3769 -->

【要件】

<!-- Source EN PDF p.342; unit 3770 -->

ヘッダファイル: rk_aiq_user_api2_a3dlut.h、rk_aiq_uapi_a3dlut_int.h

<!-- Source EN PDF p.342; unit 3771 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.342; unit 3772 -->

【例】

<!-- Source EN PDF p.342; unit 3773 -->

sample_a3dlut_module.cppの「sample_3dlut_set3dlutAttr」を参考に、3DLUT属性を設定してください。

<!-- Source EN PDF p.343; unit 3774 -->

9.13.4.2  rk_aiq_user_api2_a3dlut_GetAttrib

<!-- Source EN PDF p.343; unit 3775 -->

【説明】 3DLUT属性を取得します。

<!-- Source EN PDF p.343; unit 3776 -->

【文法】

<!-- Source EN PDF p.343; unit 3777 -->

```text
 XCamReturn
 rk_aiq_user_api2_a3dlut_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_lut3d_attrib_t *attr);
```

<!-- Source EN PDF p.343; unit 3778 -->

【パラメータ】

<!-- Source EN PDF p.343; unit 3779 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | 3DLUTパラメータのプロパティ | 出力 |

<!-- Source EN PDF p.343; unit 3780 -->

【戻り値】

<!-- Source EN PDF p.343; unit 3781 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.343; unit 3782 -->

【要件】

<!-- Source EN PDF p.343; unit 3783 -->

ヘッダファイル: rk_aiq_user_api2_a3dlut.h、rk_aiq_uapi_a3dlut_int.h

<!-- Source EN PDF p.343; unit 3784 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.343; unit 3785 -->

【例】

<!-- Source EN PDF p.343; unit 3786 -->

sample_a3dlut_module.cppの「sample_3dlut_get3dlutAttr」等を参考に、3DLUT属性を取得。

<!-- Source EN PDF p.343; unit 3787 -->

9.13.4.3  rk_aiq_user_api2_a3dlut_Query3dlutInfo

<!-- Source EN PDF p.343; unit 3788 -->

【説明】 3DLUT情報を問い合わせます。

<!-- Source EN PDF p.343; unit 3789 -->

【文法】

<!-- Source EN PDF p.343; unit 3790 -->

```text
 XCamReturn
 rk_aiq_user_api2_a3dlut_Query3dlutInfo(const RkAiqAlgoContext *ctx,
 rk_aiq_lut3d_querry_info_t *lut3d_querry_info );
```

<!-- Source EN PDF p.343; unit 3791 -->

【パラメータ】

<!-- Source EN PDF p.344; unit 3792 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| lut3d_querry_info | 3DLUTクエリの内容 | 出力 |

<!-- Source EN PDF p.344; unit 3793 -->

【戻り値】

<!-- Source EN PDF p.344; unit 3794 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.344; unit 3795 -->

【要件】

<!-- Source EN PDF p.344; unit 3796 -->

ヘッダファイル: rk_aiq_user_api2_a3dlut.h、rk_aiq_uapi_a3dlut_int.h

<!-- Source EN PDF p.344; unit 3797 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.344; unit 3798 -->

【例】

<!-- Source EN PDF p.344; unit 3799 -->

sample_a3dlut_module.cppの「sample_query_a3dlut_info」は3DLUT情報で参照してください。

<!-- Source EN PDF p.344; unit 3800 -->

#### 9.13.5 モジュールレベルの API データ型 {#9135--module-level-api-data-types}

<!-- Source EN PDF p.344; unit 3801 -->

9.13.5.1  rk_aiq_lut3d_op_mode_t

<!-- Source EN PDF p.344; unit 3802 -->

【説明】 3DLUTの動作モードを定義します。

<!-- Source EN PDF p.344; unit 3803 -->

【定義】

<!-- Source EN PDF p.344; unit 3804 -->

```text
 typedef enum rk_aiq_lut3d_op_mode_s {
     RK_AIQ_LUT3D_MODE_INVALID                     = 0,
     RK_AIQ_LUT3D_MODE_MANUAL                      = 1,
     RK_AIQ_LUT3D_MODE_AUTO                        = 2,
     RK_AIQ_LUT3D_MODE_MAX
 } rk_aiq_lut3d_op_mode_t;
```

<!-- Source EN PDF p.344; unit 3805 -->

【メンバー】

<!-- Source EN PDF p.344; unit 3806 -->

| メンバー名 | 説明 |
|---|---|
| RK_AIQ_LUT3D_MODE_INVALID | 3DLUT無効モード |
| RK_AIQ_LUT3D_MODE_MANUAL | 3DLUTマニュアルモード |
| RK_AIQ_LUT3D_MODE_AUTO | 3DLUTオートモード |

<!-- Source EN PDF p.345; unit 3807 -->

9.13.5.2  rk_aiq_lut3d_mlut3d_attrib_t

<!-- Source EN PDF p.345; unit 3808 -->

【説明】 手動3DLUT属性を定義します。

<!-- Source EN PDF p.345; unit 3809 -->

【定義】

<!-- Source EN PDF p.345; unit 3810 -->

```text
 typedef struct rk_aiq_lut3d_mlut3d_attrib_s {
     unsigned short look_up_table_r[729];
     unsigned short look_up_table_g[729];
     unsigned short look_up_table_b[729];
 } rk_aiq_lut3d_mlut3d_attrib_t;
```

<!-- Source EN PDF p.345; unit 3811 -->

【メンバー】

<!-- Source EN PDF p.345; unit 3812 -->

| メンバー名 | 説明 |
|---|---|
| look_up_table_r | 手動モードのRチャンネル検索テーブル、値範囲:[0x0, 0x3ff] |
| look_up_table_g | 手動モードのGチャネルの検索テーブル;値範囲:[0x0, 0xfff] |
| look_up_table_b | 手動モードのBチャネルの検索テーブル;値範囲:[0x0, 0x3ff] |

<!-- Source EN PDF p.345; unit 3813 -->

9.13.5.3  rk_aiq_lut3d_attrib_t

<!-- Source EN PDF p.345; unit 3814 -->

【説明】 3DLUTの属性を定義します。

<!-- Source EN PDF p.345; unit 3815 -->

【定義】

<!-- Source EN PDF p.345; unit 3816 -->

```text
 typedef struct rk_aiq_lut3d_attrib_s {
     rk_aiq_uapi_sync_t sync;
     bool byPass;
     rk_aiq_lut3d_op_mode_t mode;
     rk_aiq_lut3d_mlut3d_attrib_t stManual;
 } rk_aiq_lut3d_attrib_t;
```

<!-- Source EN PDF p.345; unit 3817 -->

【メンバー】

<!-- Source EN PDF p.346; unit 3818 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期/非同期信号、rk_aiq_uapi_sync_tの定義説明を参照してください。 |
| byPass | モジュール処理をスキップします。true は 3DLUT をスキップします。 false 3DLUT は有効です |
| モード | 作業モードの選択;値範囲:手動および自動モードを示す{RK_AIQ_LUT3D_MODE_MANUAL、RK_AIQ_LUT3D_MODE_AUTO} |
| stManual | 手動モードのプロパティパラメータの設定 |

<!-- Source EN PDF p.346; unit 3819 -->

9.13.5.4  rk_aiq_lut3d_querry_info_t

<!-- Source EN PDF p.346; unit 3820 -->

【説明】 3DLUTクエリ情報を定義します。

<!-- Source EN PDF p.346; unit 3821 -->

【定義】

<!-- Source EN PDF p.346; unit 3822 -->

```text
 typedef struct rk_aiq_lut3d_querry_info_s {
     bool lut3d_en;
     float alpha;
     char name[25];
     unsigned short look_up_table_r[729];
     unsigned short look_up_table_g[729];
     unsigned short look_up_table_b[729];
 } rk_aiq_lut3d_querry_info_t;
```

<!-- Source EN PDF p.346; unit 3823 -->

【メンバー】

<!-- Source EN PDF p.346; unit 3824 -->

| メンバー名 | 説明 |
|---|---|
| lut3d_en | 3DLUT が有効になっています。true が有効になっています。false は有効ではありません |
| アルファ | 3DLUTの規則の強度;値範囲:[0, 1.0]、値が大きい、より大きい強度;1.0 |
| 名前 | 3DLUT テーブル名、自動モードのみがサポートされています |
| look_up_table_r | R チャネルの検索テーブル; 値範囲: [0x0, 0x3ff] |
| look_up_table_g | G チャネルの検索テーブル; 値範囲: [0x0, 0xfff] |
| look_up_table_b | Bチャンネル検索テーブル、値範囲:[0x0, 0x3ff] |

<!-- Source EN PDF p.347; unit 3825 -->

### 9.14 LDCH {#914---ldch}

<!-- Source EN PDF p.347; unit 3826 -->

#### 9.14.1 機能の説明 {#9141--description-of-the-feature}

<!-- Source EN PDF p.347; unit 3827 -->

LDCH は歪みのある画像に対して修復処理を実行し、モジュールは水平方向の画像歪みのみを補正します。

<!-- Source EN PDF p.347; unit 3828 -->

#### 9.14.2 機能レベル API リファレンス {#9142--functional-level-api-reference}

<!-- Source EN PDF p.347; unit 3829 -->

9.14.2.1  rk_aiq_uapi_setLdchEn

<!-- Source EN PDF p.347; unit 3830 -->

【説明】 水平歪み補正機能スイッチ。

<!-- Source EN PDF p.347; unit 3831 -->

【文法】

<!-- Source EN PDF p.347; unit 3832 -->

```text
 XCamReturn rk_aiq_uapi2_setLdchEn(const rk_aiq_sys_ctx_t* ctx, bool en);
```

<!-- Source EN PDF p.347; unit 3833 -->

【パラメータ】

<!-- Source EN PDF p.347; unit 3834 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| jp | 補正スイッチ | 入力 |

<!-- Source EN PDF p.347; unit 3835 -->

【戻り値】

<!-- Source EN PDF p.347; unit 3836 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.347; unit 3837 -->

【要件】

<!-- Source EN PDF p.347; unit 3838 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.347; unit 3839 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.347; unit 3840 -->

9.14.2.2  rk_aiq_uapi2_setLdchCorrectLevel

<!-- Source EN PDF p.347; unit 3841 -->

【説明】 水平歪み補正のレベルを設定します。

<!-- Source EN PDF p.347; unit 3842 -->

【文法】

<!-- Source EN PDF p.347; unit 3843 -->

```text
 XCamReturn rk_aiq_uapi2_setLdchCorrectLevel(const rk_aiq_sys_ctx_t* ctx, int
 correctLevel);
```

<!-- Source EN PDF p.347; unit 3844 -->

【パラメータ】

<!-- Source EN PDF p.348; unit 3845 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| correctLevel | 補正レベル、値の範囲：[0～255] | 入力 |

<!-- Source EN PDF p.348; unit 3846 -->

【戻り値】

<!-- Source EN PDF p.348; unit 3847 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.348; unit 3848 -->

【要件】

<!-- Source EN PDF p.348; unit 3849 -->

ヘッダファイル: rk_aiq_user_api2_imgproc.h

<!-- Source EN PDF p.348; unit 3850 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.348; unit 3851 -->

#### 9.14.3 モジュールレベルの API リファレンス {#9143--module-level-api-reference}

<!-- Source EN PDF p.348; unit 3852 -->

9.14.3.1  rk_aiq_user_api2_aldch_SetAttrib

<!-- Source EN PDF p.348; unit 3853 -->

【説明】 FECプロパティを設定します。

<!-- Source EN PDF p.348; unit 3854 -->

【文法】

<!-- Source EN PDF p.348; unit 3855 -->

```text
 XCamReturn
 rk_aiq_user_api2_aldch_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ldch_attrib_t attr);
```

<!-- Source EN PDF p.348; unit 3856 -->

【パラメータ】

<!-- Source EN PDF p.348; unit 3857 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ldchのパラメータ属性 | 入力 |

<!-- Source EN PDF p.348; unit 3858 -->

【戻り値】

<!-- Source EN PDF p.348; unit 3859 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.348; unit 3860 -->

【要件】

<!-- Source EN PDF p.348; unit 3861 -->

ヘッダファイル: rk_aiq_user_api2_aldch.h

<!-- Source EN PDF p.348; unit 3862 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.349; unit 3863 -->

9.14.3.2  rk_aiq_user_api2_aldch_GetAttrib

<!-- Source EN PDF p.349; unit 3864 -->

【説明】 FEC属性を取得します。

<!-- Source EN PDF p.349; unit 3865 -->

【文法】

<!-- Source EN PDF p.349; unit 3866 -->

```text
 XCamReturn
 rk_aiq_user_api2_aldch_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_ldch_attrib_t attr);
```

<!-- Source EN PDF p.349; unit 3867 -->

【パラメータ】

<!-- Source EN PDF p.349; unit 3868 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | ldchのパラメータ属性 | 入力 |

<!-- Source EN PDF p.349; unit 3869 -->

【戻り値】

<!-- Source EN PDF p.349; unit 3870 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.349; unit 3871 -->

【要件】

<!-- Source EN PDF p.349; unit 3872 -->

ヘッダファイル: rk_aiq_user_api2_aldch.h

<!-- Source EN PDF p.349; unit 3873 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.349; unit 3874 -->

#### 9.14.4 モジュールレベルの API データ型 {#9144--module-level-api-data-types}

<!-- Source EN PDF p.349; unit 3875 -->

9.14.4.1  rk_aiq_ldch_attrib_t

<!-- Source EN PDF p.349; unit 3876 -->

【説明】 ldch属性の設定

<!-- Source EN PDF p.349; unit 3877 -->

【定義】

<!-- Source EN PDF p.349; unit 3878 -->

```text
 typedef struct rk_aiq_ldch_cfg_s {
     rk_aiq_uapi_sync_t sync;
     unsigned int en;
     int correct_level;
 } rk_aiq_ldch_cfg_t;
```

<!-- Source EN PDF p.349; unit 3879 -->

【メンバー】

<!-- Source EN PDF p.350; unit 3880 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | インターフェイス同期/非同期機能、参照して下さい rk_aiq_uapi_sync_t の定義記述、参照して下さい**Overview/API 記述」セクション |
| jp | ldch を有効/無効にする |
| correct_level | LDCH補正レベルを設定します: [0~255] |

<!-- Source EN PDF p.350; unit 3881 -->

### 9.15 デベイヤー {#915---debayer}

<!-- Source EN PDF p.350; unit 3882 -->

#### 9.15.1 機能の説明 {#9151--description-of-the-feature}

<!-- Source EN PDF p.350; unit 3883 -->

DeBayer は、センサーによって収集された CFA 属性を使用して画像を完成させ、補間アルゴリズムを通じて完全なピクセル情報を含む RGB 画像に復元します。

<!-- Source EN PDF p.350; unit 3884 -->

このモジュールはベイヤー生データをサポートし、RGGB、BGGR、GRBG、gbrg の 4 つのパターン モードを含みます。 CCCB、RGB-IR、その他の CFA などの他の CFA データは、現時点ではサポートされていません。

<!-- Source EN PDF p.350; unit 3885 -->

#### 9.15.2 モジュールレベルの API リファレンス {#9152--module-level-api-reference}

<!-- Source EN PDF p.350; unit 3886 -->

9.15.2.1  rk_aiq_user_api_adebayer_SetAttrib

<!-- Source EN PDF p.350; unit 3887 -->

【説明】 デモザイクプロパティを設定します。

<!-- Source EN PDF p.350; unit 3888 -->

【文法】

<!-- Source EN PDF p.350; unit 3889 -->

```text
 XCamReturn
 rk_aiq_user_api2_adebayer_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 adebayer_attrib_t attr);
```

<!-- Source EN PDF p.350; unit 3890 -->

【パラメータ】

<!-- Source EN PDF p.350; unit 3891 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | モザイクのプロパティに移動します | 入力 |

<!-- Source EN PDF p.350; unit 3892 -->

【戻り値】

<!-- Source EN PDF p.350; unit 3893 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.350; unit 3894 -->

【要件】

<!-- Source EN PDF p.351; unit 3895 -->

ヘッダファイル: rk_aiq_user_api2_adebayer.h

<!-- Source EN PDF p.351; unit 3896 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.351; unit 3897 -->

9.15.2.2  rk_aiq_user_api_adebayer_GetAttrib

<!-- Source EN PDF p.351; unit 3898 -->

【説明】 デモザイクプロパティを取得します。

<!-- Source EN PDF p.351; unit 3899 -->

【文法】

<!-- Source EN PDF p.351; unit 3900 -->

```text
 XCamReturn
 rk_aiq_user_api2_adebayer_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 adebayer_attrib_t *attr);
```

<!-- Source EN PDF p.351; unit 3901 -->

【パラメータ】

<!-- Source EN PDF p.351; unit 3902 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | モザイクのプロパティに移動します | 出力 |

<!-- Source EN PDF p.351; unit 3903 -->

【戻り値】

<!-- Source EN PDF p.351; unit 3904 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.351; unit 3905 -->

【要件】

<!-- Source EN PDF p.351; unit 3906 -->

ヘッダファイル: rk_aiq_uapi2_adebayer_int.h

<!-- Source EN PDF p.351; unit 3907 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.351; unit 3908 -->

#### 9.15.3 データ型 {#9153--data-type}

<!-- Source EN PDF p.351; unit 3909 -->

9.15.3.1  rk_aiq_debayer_op_mode_t

<!-- Source EN PDF p.351; unit 3910 -->

【説明】 ディベイヤーの動作モードを定義します。

<!-- Source EN PDF p.351; unit 3911 -->

【定義】

<!-- Source EN PDF p.352; unit 3912 -->

```text
 typedef enum rk_aiq_debayer_op_mode_s {
     RK_AIQ_DEBAYER_MODE_INVALID                     = 0,        /**<
 initialization value */
     RK_AIQ_DEBAYER_MODE_MANUAL                      = 1,        /**< run manual
 lens shading correction */
     RK_AIQ_DEBAYER_MODE_AUTO                        = 2,        /**< run auto
 lens shading correction */
     RK_AIQ_DEBAYER_MODE_MAX
 } rk_aiq_debayer_op_mode_t;
```

<!-- Source EN PDF p.352; unit 3913 -->

【メンバー】

<!-- Source EN PDF p.352; unit 3914 -->

| メンバー名 | 説明 |
|---|---|
| RK_AIQ_DEBAYER_MODE_INVALID | ディベイヤー無効モード |
| RK_AIQ_DEBAYER_MODE_MANUAL | ディベイヤーマニュアルモード |
| RK_AIQ_DEBAYER_MODE_AUTO | ディベイヤー自動モード |

<!-- Source EN PDF p.352; unit 3915 -->

9.15.3.2  adebayer_attrib_manual_t

<!-- Source EN PDF p.352; unit 3916 -->

【説明】 デベイヤー手動モードで設定可能なプロパティを定義します。

<!-- Source EN PDF p.352; unit 3917 -->

【定義】

<!-- Source EN PDF p.352; unit 3918 -->

```text
 typedef struct adebayer_attrib_manual_s {
     int8_t      filter1[5];
     int8_t      filter2[5];
     uint8_t     gain_offset;
     uint8_t     sharp_strength;
     uint8_t     hf_offset;
     uint8_t     offset;
     uint8_t     clip_en;
     uint8_t     filter_g_en;
     uint8_t     filter_c_en;
     uint8_t     thed0;
     uint8_t     thed1;
     uint8_t     dist_scale;
     uint8_t     cnr_strength;
     uint8_t     shift_num;
 } adebayer_attrib_manual_t;
```

<!-- Source EN PDF p.352; unit 3919 -->

【メンバー】

<!-- Source EN PDF p.353; unit 3920 -->

| メンバー名 | 説明 |
|---|---|
| フィルター1 | 低周波勾配フィルター。 値範囲: [-8,7] |
| フィルター2 | 高頻度の勾配フィルター。 値範囲: [-8,7] |
| gain_offset | G-channel断面係数の重みを削るときに勾配のオフセットを計算します。 値範囲: [0,15] |
| sharp_strength | G-channelは、シャープニング力と値が高いため、シャープな力が高まります。 有効な値: [0,4] |
| hf_offset | 補間指向性制御: フラットエリアは、より小さい値で擬似テクスチャに傾向があり、より大きな値はエッジでエイリアスされる可能性が高い。 値範囲: [0,4095] |
| オフセット | G-チャンネルクリップのオフセット。 値が大きいほど、クリップ範囲が大きい。 値範囲: [0,65535] |
| clip_en | G チャネル補間クリップ スイッチ、0: オフ、1: オン。 |
| filter_g_en | G チャネル散乱除去スイッチ、0: オフ、1: オン。 |
| filter_c_en | 偽色除去スイッチ、0: オフ、1: オン。 |
| の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の | 値が高いほど、高頻度の重みを選択する確率が小さくなります。 値範囲: [0,16] |
| テアッド1 | 高周波の高低域の体重、値が高い、低周波重量の選択の可能性が小さくなります。 値範囲: [0,16] |
| dist_scale | 値が高いほど、高頻度の重みを選択する確率が小さくなります。 値範囲: [0,16] |
| cnr_strength | 値が上がると、その力が大きくなります。 有効な値: [0,9] |
| shift_num | 値が小さくなると、より大きいほど、色収差クリップの範囲が大きい。 値範囲は[0,4] |

<!-- Source EN PDF p.353; unit 3921 -->

9.15.3.3  adebayer_attrib_auto_t

<!-- Source EN PDF p.353; unit 3922 -->

【説明】 デベイヤー自動モードで設定可能なプロパティを定義します。

<!-- Source EN PDF p.353; unit 3923 -->

【定義】

<!-- Source EN PDF p.354; unit 3924 -->

```text
 typedef struct adebayer_attrib_auto_s {
     uint8_t     sharp_strength[9];
     uint8_t     low_freq_thresh;
     uint8_t     high_freq_thresh;
 } adebayer_attrib_auto_t;
```

<!-- Source EN PDF p.354; unit 3925 -->

【メンバー】

<!-- Source EN PDF p.354; unit 3926 -->

| メンバー名 | 説明 |
|---|---|
| enhance_strength[9] | 異なるISOインデックス0 - ISO 50指数1 - ISO 100指数2 - ISO 200指数3 - ISO 400指数4 - ISO 800指数5 - ISO 1600指数6 - ISO 3200指数7 - ISO 6400指数8 - ISO 12800値が高まり、より詳細な詳細と明快さが向上し、より疑わしいデリスは、付加価値範囲を強化します: [0~7] |
| low_freq_thresh | 低周波体重選択しきい値。 値が高いほど、低周波体重の確率が小さくなります。 値範囲: [0~15] |
| high_freq_thresh | 高頻度重量の選択しきい値。 値が高いほど、高頻度の重みを選択する確率が小さくなります。 値範囲: [0~15] |

<!-- Source EN PDF p.354; unit 3927 -->

9.15.3.4  adebayer_attrib_t

<!-- Source EN PDF p.354; unit 3928 -->

【説明】 ディベイヤーの設定可能な属性を定義します。

<!-- Source EN PDF p.354; unit 3929 -->

【定義】

<!-- Source EN PDF p.354; unit 3930 -->

```text
 typedef struct adebayer_attrib_s {
     rk_aiq_uapi_sync_t          sync;
     uint8_t                     enable;
     rk_aiq_debayer_op_mode_t    mode;
     adebayer_attrib_manual_t    stManual;
     adebayer_attrib_auto_t      stAuto;
 } adebayer_attrib_t;
```

<!-- Source EN PDF p.354; unit 3931 -->

【メンバー】

<!-- Source EN PDF p.355; unit 3932 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | 同期/非同期インターフェースモードの詳細については、rk_aiq_uapi_sync_t 概要/ API 説明を参照してください。 |
| 有効にする | ディベイヤー モジュールはスイッチを有効にします。0: バイパス、1: オン。 |
| モード | ディベイヤー作業モード |
| stManual | 手動制御モードの Debaye 構成プロパティ |
| stAuto | デベイヤー自動制御モードの構成プロパティ |

<!-- Source EN PDF p.355; unit 3933 -->

### 9.16 DPCC {#916---dpcc}

<!-- Source EN PDF p.355; unit 3934 -->

#### 9.16.1 機能の説明 {#9161--description-of-the-feature}

<!-- Source EN PDF p.355; unit 3935 -->

デッドピクセルを画像に検出し、排除します。詳細は、Rockchip_Tuning_Guide_ISP30ドキュメントのセクション4.6 "DPCC"の「Function Description」を参照してください。

<!-- Source EN PDF p.355; unit 3936 -->

#### 9.16.2 モジュールレベルの API リファレンス {#9162--module-level-api-reference}

<!-- Source EN PDF p.355; unit 3937 -->

9.16.2.1  rk_aiq_user_api2_adpcc_SetAttrib

<!-- Source EN PDF p.355; unit 3938 -->

【説明】 DPCC ソフトウェアのプロパティを設定します。

<!-- Source EN PDF p.355; unit 3939 -->

【文法】

<!-- Source EN PDF p.355; unit 3940 -->

```text
 XCamReturn
 rk_aiq_user_api2_adpcc_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_dpcc_attrib_V20_t *attr);
```

<!-- Source EN PDF p.355; unit 3941 -->

【パラメータ】

<!-- Source EN PDF p.355; unit 3942 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | DPCC ソフトウェアのプロパティ構造 | 入力 |

<!-- Source EN PDF p.355; unit 3943 -->

【戻り値】

<!-- Source EN PDF p.355; unit 3944 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.356; unit 3945 -->

【要件】

<!-- Source EN PDF p.356; unit 3946 -->

ヘッダファイル: rk_aiq_user_api2_adpcc.h

<!-- Source EN PDF p.356; unit 3947 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.356; unit 3948 -->

【説明】

<!-- Source EN PDF p.356; unit 3949 -->

9.16.2.2  rk_aiq_user_api2_adpcc_GetAttrib

<!-- Source EN PDF p.356; unit 3950 -->

【説明】 DPCCソフトウェアのプロパティを取得します。

<!-- Source EN PDF p.356; unit 3951 -->

【文法】

<!-- Source EN PDF p.356; unit 3952 -->

```text
 XCamReturn
 rk_aiq_user_api2_adpcc_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_dpcc_attrib_V20_t *attr);
```

<!-- Source EN PDF p.356; unit 3953 -->

【パラメータ】

<!-- Source EN PDF p.356; unit 3954 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | DPCC ソフトウェアのプロパティ構造 | 出力 |

<!-- Source EN PDF p.356; unit 3955 -->

【戻り値】

<!-- Source EN PDF p.356; unit 3956 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.356; unit 3957 -->

【要件】

<!-- Source EN PDF p.356; unit 3958 -->

ヘッダファイル: rk_aiq_user_api2_adpcc.h

<!-- Source EN PDF p.356; unit 3959 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.356; unit 3960 -->

【説明】

<!-- Source EN PDF p.356; unit 3961 -->

#### 9.16.3 データ型 {#9163--data-type}

<!-- Source EN PDF p.356; unit 3962 -->

9.16.3.1  rk_aiq_dpcc_attrib_V20_t

<!-- Source EN PDF p.356; unit 3963 -->

【説明】 死角除去属性を定義します。

<!-- Source EN PDF p.356; unit 3964 -->

【定義】

<!-- Source EN PDF p.357; unit 3965 -->

```text
 typedef struct rk_aiq_dpcc_attrib_V20_s {
     AdpccOPMode_t eMode;
     Adpcc_Auto_Attr_t stAuto;
     Adpcc_Manual_Attr_t stManual;
     rk_aiq_uapi_sync_t sync;
 } rk_aiq_dpcc_attrib_V20_t;
```

<!-- Source EN PDF p.357; unit 3966 -->

【メンバー】

<!-- Source EN PDF p.357; unit 3967 -->

| メンバー名 | 説明 |
|---|---|
| eMode | DPCCの動作モードを定義し、詳細はAdpccOPMode_tを参照してください。 |
| stAuto | 自動モードのパラメータ設定 |
| stManual | マニュアルモードのパラメータ設定 |
| 同期する | インターフェイス同期/非同期機能、参照 rk_aiq_uapi_sync_t 定義記述、概要/API 記述セクション |

<!-- Source EN PDF p.357; unit 3968 -->

9.16.3.2  AdpccOPMode_t

<!-- Source EN PDF p.357; unit 3969 -->

【説明】 DPCC動作モードを定義します。

<!-- Source EN PDF p.357; unit 3970 -->

【定義】

<!-- Source EN PDF p.357; unit 3971 -->

```text
 typedef enum AdpccOPMode_e {
     ADPCC_OP_MODE_INVALID        = 0,
     ADPCC_OP_MODE_AUTO           = 1,
     ADPCC_OP_MODE_MANUAL         = 2,
     ADPCC_OP_MODE_TOOL           = 3,
     ADPCC_OP_MODE_MAX
 } AdpccOPMode_t;
```

<!-- Source EN PDF p.357; unit 3972 -->

【メンバー】

<!-- Source EN PDF p.357; unit 3973 -->

| メンバー名 | 説明 |
|---|---|
| ADPCC_OP_MODE_INVALID | 無効な API パターン |
| ADPCC_OP_MODE_AUTO | APIオートモード |
| ADPCC_OP_MODE_MANUAL | APIマニュアルモード |
| ADPCC_OP_MODE_TOOL | APIツールモード |
| ADPCC_OP_MODE_MAX |  |

<!-- Source EN PDF p.358; unit 3974 -->

9.16.3.3  Adpcc_basic_params_select_t

<!-- Source EN PDF p.358; unit 3975 -->

【説明】 DPCCの基本パラメータプロパティを定義します。

<!-- Source EN PDF p.358; unit 3976 -->

【定義】

<!-- Source EN PDF p.358; unit 3977 -->

```text
 typedef struct Adpcc_basic_params_select_s
 {
     int           iso;
     unsigned char stage1_enable;
     unsigned char grayscale_mode;
     unsigned char enable;
     unsigned char sw_rk_out_sel;
     unsigned char sw_dpcc_output_sel;
     unsigned char stage1_rb_3x3;
     unsigned char stage1_g_3x3;
     unsigned char stage1_incl_rb_center;
     unsigned char stage1_incl_green_center;
     unsigned char stage1_use_fix_set;
     unsigned char stage1_use_set_3;
     unsigned char stage1_use_set_2;
     unsigned char stage1_use_set_1;
     unsigned char sw_rk_red_blue1_en;
     unsigned char rg_red_blue1_enable;
     unsigned char rnd_red_blue1_enable;
     unsigned char ro_red_blue1_enable;
     unsigned char lc_red_blue1_enable;
     unsigned char pg_red_blue1_enable;
     unsigned char sw_rk_green1_en;
     unsigned char rg_green1_enable;
     unsigned char rnd_green1_enable;
     unsigned char ro_green1_enable;
     unsigned char lc_green1_enable;
     unsigned char pg_green1_enable;
     unsigned char sw_rk_red_blue2_en;
     unsigned char rg_red_blue2_enable;
     unsigned char rnd_red_blue2_enable;
     unsigned char ro_red_blue2_enable;
     unsigned char lc_red_blue2_enable;
     unsigned char pg_red_blue2_enable;
     unsigned char sw_rk_green2_en;
     unsigned char rg_green2_enable;
     unsigned char rnd_green2_enable;
     unsigned char ro_green2_enable;
     unsigned char lc_green2_enable;
     unsigned char pg_green2_enable;
     unsigned char sw_rk_red_blue3_en;
     unsigned char rg_red_blue3_enable;
     unsigned char rnd_red_blue3_enable;
     unsigned char ro_red_blue3_enable;
     unsigned char lc_red_blue3_enable;
     unsigned char pg_red_blue3_enable;
     unsigned char sw_rk_green3_en;
     unsigned char rg_green3_enable;
     unsigned char rnd_green3_enable;
     unsigned char ro_green3_enable;
     unsigned char lc_green3_enable;
     unsigned char pg_green3_enable;
     unsigned char sw_mindis1_rb;
     unsigned char sw_mindis1_g;
     unsigned char line_thr_1_rb;
     unsigned char line_thr_1_g;
     unsigned char sw_dis_scale_min1;
     unsigned char sw_dis_scale_max1;
     unsigned char line_mad_fac_1_rb;
     unsigned char line_mad_fac_1_g;
     unsigned char pg_fac_1_rb;
     unsigned char pg_fac_1_g;
     unsigned char rnd_thr_1_rb;
     unsigned char rnd_thr_1_g;
     unsigned char rg_fac_1_rb;
     unsigned char rg_fac_1_g;
     unsigned char sw_mindis2_rb;
     unsigned char sw_mindis2_g;
     unsigned char line_thr_2_rb;
     unsigned char line_thr_2_g;
     unsigned char sw_dis_scale_min2;
     unsigned char sw_dis_scale_max2;
     unsigned char line_mad_fac_2_rb;
     unsigned char line_mad_fac_2_g;
     unsigned char pg_fac_2_rb;
     unsigned char pg_fac_2_g;
     unsigned char rnd_thr_2_rb;
     unsigned char rnd_thr_2_g;
     unsigned char rg_fac_2_rb;
     unsigned char rg_fac_2_g;
     unsigned char sw_mindis3_rb;
     unsigned char sw_mindis3_g;
     unsigned char line_thr_3_rb;
     unsigned char line_thr_3_g;
     unsigned char sw_dis_scale_min3;
     unsigned char sw_dis_scale_max3;
     unsigned char line_mad_fac_3_rb;
     unsigned char line_mad_fac_3_g;
     unsigned char pg_fac_3_rb;
     unsigned char pg_fac_3_g;
     unsigned char rnd_thr_3_rb;
     unsigned char rnd_thr_3_g;
     unsigned char rg_fac_3_rb;
     unsigned char rg_fac_3_g;
     unsigned char ro_lim_3_rb;
     unsigned char ro_lim_3_g;
     unsigned char ro_lim_2_rb;
     unsigned char ro_lim_2_g;
     unsigned char ro_lim_1_rb;
     unsigned char ro_lim_1_g;
     unsigned char rnd_offs_3_rb;
     unsigned char rnd_offs_3_g;
     unsigned char rnd_offs_2_rb;
     unsigned char rnd_offs_2_g;
     unsigned char rnd_offs_1_rb;
     unsigned char rnd_offs_1_g;
 } Adpcc_basic_params_select_t;
```

<!-- Source EN PDF p.360; unit 3978 -->

9.16.3.4  Adpcc_basic_params_t

<!-- Source EN PDF p.360; unit 3979 -->

【説明】 DPCCの基本パラメータプロパティを定義します。

<!-- Source EN PDF p.360; unit 3980 -->

【定義】

<!-- Source EN PDF p.360; unit 3981 -->

```text
 typedef struct Adpcc_basic_params_s
 {
     Adpcc_basic_params_select_t arBasic[DPCC_MAX_ISO_LEVEL];
 } Adpcc_basic_params_t;
```

<!-- Source EN PDF p.360; unit 3982 -->

【メンバー】

<!-- Source EN PDF p.360; unit 3983 -->

| メンバー名 | 説明 |
|---|---|
| arBasic | DPCC の基本パラメータは次のとおりです。 |

<!-- Source EN PDF p.360; unit 3984 -->

9.16.3.5  Adpcc_bpt_params_t

<!-- Source EN PDF p.360; unit 3985 -->

【説明】 自動 DPCC プロパティを定義します

<!-- Source EN PDF p.360; unit 3986 -->

【定義】

<!-- Source EN PDF p.360; unit 3987 -->

```text
 typedef struct Adpcc_bpt_params_s
 {
     unsigned char      bpt_rb_3x3;
     unsigned char      bpt_g_3x3;
     unsigned char      bpt_incl_rb_center;
     unsigned char      bpt_incl_green_center;
     unsigned char      bpt_use_fix_set;
     unsigned char      bpt_use_set_3;
     unsigned char      bpt_use_set_2;
     unsigned char      bpt_use_set_1;
     unsigned char      bpt_cor_en;
     unsigned char      bpt_det_en;
     unsigned short int bp_number;
     unsigned short int bp_table_addr;
     unsigned short int bpt_v_addr;
     unsigned short int bpt_h_addr;
     unsigned int       bp_cnt;
 } Adpcc_bpt_params_t;
```

<!-- Source EN PDF p.361; unit 3988 -->

9.16.3.6  dpcc_pdaf_point_t

<!-- Source EN PDF p.361; unit 3989 -->

【説明】

<!-- Source EN PDF p.361; unit 3990 -->

【定義】

<!-- Source EN PDF p.361; unit 3991 -->

```text
 typedef struct dpcc_pdaf_point_s
 {
     unsigned char y;
     unsigned char x;
 } dpcc_pdaf_point_t;
```

<!-- Source EN PDF p.361; unit 3992 -->

モジュールはまだ実装されていません

<!-- Source EN PDF p.361; unit 3993 -->

9.16.3.7  Adpcc_pdaf_params_t

<!-- Source EN PDF p.361; unit 3994 -->

【説明】 自動モードでの PDAF モードのプロパティを定義します

<!-- Source EN PDF p.361; unit 3995 -->

【定義】

<!-- Source EN PDF p.361; unit 3996 -->

```text
 typedef struct Adpcc_pdaf_params_s
 {
     unsigned char      sw_pdaf_en;
     unsigned char      pdaf_point_en[DPCC_PDAF_POINT_NUM];
     unsigned short int pdaf_offsety;
     unsigned short int pdaf_offsetx;
     unsigned char      pdaf_wrapy;
     unsigned char      pdaf_wrapx;
     unsigned short int pdaf_wrapy_num;
     unsigned short int pdaf_wrapx_num;
     dpcc_pdaf_point_t  point[DPCC_PDAF_POINT_NUM];
     unsigned char      pdaf_forward_med;
 } Adpcc_pdaf_params_t;
```

<!-- Source EN PDF p.361; unit 3997 -->

モジュールはまだ実装されていません。

<!-- Source EN PDF p.361; unit 3998 -->

9.16.3.8  CalibDb_Dpcc_Fast_Mode_t

<!-- Source EN PDF p.361; unit 3999 -->

【説明】 自動モードでの高速モードプロパティを定義します。

<!-- Source EN PDF p.361; unit 4000 -->

【定義】

<!-- Source EN PDF p.362; unit 4001 -->

```text
 typedef struct CalibDb_Dpcc_Fast_Mode_s
 {
     int fast_mode_en;
     int ISO[CALIBDB_DPCC_MAX_ISO_LEVEL];
     int fast_mode_single_en;
     int fast_mode_single_level[CALIBDB_DPCC_MAX_ISO_LEVEL];
     int fast_mode_double_en;
     int fast_mode_double_level[CALIBDB_DPCC_MAX_ISO_LEVEL];
     int fast_mode_triple_en;
     int fast_mode_triple_level[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_Fast_Mode_t;
```

<!-- Source EN PDF p.362; unit 4002 -->

【メンバー】

<!-- Source EN PDF p.362; unit 4003 -->

| メンバー名 | 説明 |
|---|---|
| Fast_mode_enable | Fast_modeスイッチ機能、0:オフ、1:オン |
| ISO | 環境ISO |
| fast_mode_single_en | シングルデッドピクセル除去スイッチ、0: オフ、1: オン |
| fast_mode_single_level | 単一デッドピクセル除去力、値の範囲 [0, 10] |
| fast_mode_double_en | ダブルデッドピクセル除去スイッチ、0：オフ、1：オン |
| fast_mode_double_level | ダブルデッドピクセル除去力、値の範囲 [0, 10] |
| fast_mode_triple_en | マルチデッドピクセル除去スイッチ、0:オフ、1:オン |
| fast_mode_triple_level | 複数のデッドピクセル除去力、値の範囲 [0, 10] |

<!-- Source EN PDF p.362; unit 4004 -->

9.16.3.9  CalibDb_Dpcc_Sensor_t

<!-- Source EN PDF p.362; unit 4005 -->

【説明】 自動モードでの高速モードプロパティを定義します。

<!-- Source EN PDF p.362; unit 4006 -->

【定義】

<!-- Source EN PDF p.362; unit 4007 -->

```text
 typedef struct CalibDb_Dpcc_Sensor_s
 {
     float en;
     float max_level;
     float iso[CALIBDB_DPCC_MAX_ISO_LEVEL];
     float level_single[CALIBDB_DPCC_MAX_ISO_LEVEL];
     float level_multiple[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_Sensor_t;
```

<!-- Source EN PDF p.362; unit 4008 -->

【メンバー】

<!-- Source EN PDF p.363; unit 4009 -->

| メンバー名 | 説明 |
|---|---|
| jp | センサーDPCCスイッチ機能、0：オフ、1：オン |
| max_level | デッドピクセルを除去するための最大の力 |
| イソ | 環境ISO |
| level_single | 個々のデッドピクセルの力を取り除く |
| level_multiple | 複数のデッドピクセルフォースを除去する |

<!-- Source EN PDF p.363; unit 4010 -->

9.16.3.10  Adpcc_bpt_params_select_t

<!-- Source EN PDF p.363; unit 4011 -->

【説明】 自動モードで選択される高速モードのプロパティを定義します

<!-- Source EN PDF p.363; unit 4012 -->

【定義】

<!-- Source EN PDF p.363; unit 4013 -->

```text
 typedef Adpcc_bpt_params_t Adpcc_bpt_params_select_t;
```

<!-- Source EN PDF p.363; unit 4014 -->

9.16.3.11  Adpcc_pdaf_params_select_t

<!-- Source EN PDF p.363; unit 4015 -->

【説明】 自動モードで選択されるPDAFモードのプロパティを定義します

<!-- Source EN PDF p.363; unit 4016 -->

【定義】

<!-- Source EN PDF p.363; unit 4017 -->

```text
 typedef Adpcc_pdaf_params_t Adpcc_pdaf_params_select_t
```

<!-- Source EN PDF p.363; unit 4018 -->

9.16.3.12  Adpcc_Auto_Attr_t

<!-- Source EN PDF p.363; unit 4019 -->

【説明】 自動 DPCC プロパティを定義します

<!-- Source EN PDF p.363; unit 4020 -->

【定義】

<!-- Source EN PDF p.363; unit 4021 -->

```text
 typedef struct Adpcc_Auto_Attr_s
 {
     Adpcc_basic_params_t        stBasicParams;
     Adpcc_bpt_params_t          stBptParams;
     Adpcc_pdaf_params_t         stPdafParams;
     CalibDb_Dpcc_Fast_Mode_t    stFastMode;
     CalibDb_Dpcc_Sensor_t       stSensorDpcc;
     Adpcc_basic_params_select_t stBasicSelect;
     Adpcc_bpt_params_select_t   stBptSelect;
     Adpcc_pdaf_params_select_t  stPdafSelect;
 } Adpcc_Auto_Attr_t;
```

<!-- Source EN PDF p.363; unit 4022 -->

【メンバー】

<!-- Source EN PDF p.364; unit 4023 -->

| メンバー名 | 説明 |
|---|---|
| stBasicParams | 自動モードの基本パラメータ |
| stBptParams | 自動モードのデッドピクセルパラメータ |
| stPdafParams | 自動モード PDAF モードのパラメータ |
| stFastMode | 自動モードクイックモードパラメータ |
| stSensorDpcc | 自動モードのセンサーデッドピクセル機能パラメータ |
| stBasicSelect | 自動モードで選択された基本パラメータ |
| stBptSelect | 自動モードで選択されたデッドピクセルパラメータ |
| stPdafSelect | 自動モードで選択された PDAF モード パラメータ |

<!-- Source EN PDF p.364; unit 4024 -->

9.16.3.13  Adpcc_fast_mode_attr_t

<!-- Source EN PDF p.364; unit 4025 -->

【説明】 マニュアルモードでのQuick Modeプロパティを定義します。

<!-- Source EN PDF p.364; unit 4026 -->

【定義】

<!-- Source EN PDF p.364; unit 4027 -->

```text
 typedef struct Adpcc_fast_mode_attr_s
 {
     bool fast_mode_en;
     bool fast_mode_single_en;
     int  fast_mode_single_level;
     bool fast_mode_double_en;
     int  fast_mode_double_level;
     bool fast_mode_triple_en;
     int  fast_mode_triple_level;
 } Adpcc_fast_mode_attr_t;
```

<!-- Source EN PDF p.364; unit 4028 -->

【メンバー】

<!-- Source EN PDF p.364; unit 4029 -->

| メンバー名 | 説明 |
|---|---|
| Fast_mode_en | Fast_modeスイッチ機能 |
| fast_mode_single_en | シングルデッドピクセル除去スイッチ |
| fast_mode_single_level | 単一デッドピクセル除去力、値の範囲 [0, 10] |
| fast_mode_double_en | ダブルデッドピクセル除去スイッチ |
| fast_mode_double_level | ダブルデッドピクセル除去力、値の範囲 [0, 10] |
| fast_mode_triple_en | マルチデッドピクセル除去スイッチ |
| fast_mode_triple_level | 複数のデッドピクセル除去力、値の範囲 [0, 10] |

<!-- Source EN PDF p.365; unit 4030 -->

9.16.3.14  Adpcc_sensor_dpcc_attr_t

<!-- Source EN PDF p.365; unit 4031 -->

【説明】 手動モードでセンサーのデッドピクセル機能のプロパティを定義します。

<!-- Source EN PDF p.365; unit 4032 -->

【定義】

<!-- Source EN PDF p.365; unit 4033 -->

```text
 typedef struct Adpcc_sensor_dpcc_attr_s
 {
     bool en;
     int  max_level;
     int  single_level;
     int  double_level;
 } Adpcc_sensor_dpcc_attr_t;
```

<!-- Source EN PDF p.365; unit 4034 -->

【メンバー】

<!-- Source EN PDF p.365; unit 4035 -->

| メンバー名 | 説明 |
|---|---|
| jp | センサーdpccスイッチ機能 |
| max_level | デッドピクセルを除去するための最大の力 |
| single_level | 個々のデッドピクセルの力を取り除く |
| double_level | 複数のデッドピクセルフォースを除去する |

<!-- Source EN PDF p.365; unit 4036 -->

9.16.3.15  Adpcc_Manual_Attr_t

<!-- Source EN PDF p.365; unit 4037 -->

【説明】 手動の DPCC プロパティを定義します

<!-- Source EN PDF p.365; unit 4038 -->

【定義】

<!-- Source EN PDF p.365; unit 4039 -->

```text
 typedef struct Adpcc_Manual_Attr_s
 {
     unsigned char enable;
     Adpcc_onfly_cfg_t stOnfly;
     Adpcc_bpt_params_select_t   stBpt;
     Adpcc_pdaf_params_select_t  stPdaf;
     Adpcc_sensor_dpcc_attr_t    stSensorDpcc;
 } Adpcc_Manual_Attr_t;
```

<!-- Source EN PDF p.365; unit 4040 -->

【メンバー】

<!-- Source EN PDF p.366; unit 4041 -->

| メンバー名 | 説明 |
|---|---|
| 有効にする | マニュアルモードDPCCスイッチ |
| stOnfly | 手動モードのISP DPCCモジュール動的死んだピクセル検出および訂正機能変数 |
| stBptParams | 手動モードでの ISP DPCC モジュールの静的デッドピクセル補正機能パラメータ |
| stPdafParams | 手動モードの ISP DPCC モジュール PDAF SPC 機能パラメータ |
| stSensorDpcc | 手動モードのセンサー側のDPCCモジュールのデッドピクセル補正機能パラメータ |

<!-- Source EN PDF p.366; unit 4042 -->

9.16.3.16  Adpcc_onfly_cfg_t

<!-- Source EN PDF p.366; unit 4043 -->

【説明】 手動の DPCC 基本パラメータを定義します

<!-- Source EN PDF p.366; unit 4044 -->

【定義】

<!-- Source EN PDF p.366; unit 4045 -->

```text
 typedef struct Adpcc_onfly_cfg_s {
    Adpcc_onfly_mode_t mode;
    Adpcc_fast_mode_attr_t fast_mode;
    Adpcc_basic_cfg_params_t expert_mode;
 } Adpcc_onfly_cfg_t;
```

<!-- Source EN PDF p.366; unit 4046 -->

【メンバー】

<!-- Source EN PDF p.366; unit 4047 -->

| メンバー名 | 説明 |
|---|---|
| モード | クイックモードまたはエキスパートモード |
| ファストモード | マニュアルモードクイックモードパラメータ設定 |
| expert_mode | エキスパートモードのパラメータ設定 |

<!-- Source EN PDF p.366; unit 4048 -->

9.16.3.17  Adpcc_onfly_mode_t

<!-- Source EN PDF p.366; unit 4049 -->

【説明】 手動の DPCC 基本パラメータを定義します

<!-- Source EN PDF p.366; unit 4050 -->

【定義】

<!-- Source EN PDF p.366; unit 4051 -->

```text
 typedef enum Adpcc_onfly_mode_e {
     ADPCC_ONFLY_MODE_FAST        = 0,                   /**< dpcc manual fast
 mode */
     ADPCC_ONFLY_MODE_EXPERT      = 1,                   /**< dpcc manual expert
 mode */
     ADPCC_ONFLY_MODE_MAX                                /**< max */
 } Adpcc_onfly_mode_t;
```

<!-- Source EN PDF p.367; unit 4052 -->

【メンバー】

<!-- Source EN PDF p.367; unit 4053 -->

| メンバー名 | 説明 |
|---|---|
| ADPCC_ONFLY_MODE_FAST | クイックモード |
| ADPCC_ONFLY_MODE_EXPERT | エキスパートモード |
| ADPCC_ONFLY_MODE_MAX | パラメータ設定が無効です |

<!-- Source EN PDF p.367; unit 4054 -->

9.16.3.18  CalibDb_Dpcc_Pdaf_t

<!-- Source EN PDF p.367; unit 4055 -->

【説明】 ツールPDAF SPC機能属性パラメータを定義します

<!-- Source EN PDF p.367; unit 4056 -->

【定義】

<!-- Source EN PDF p.367; unit 4057 -->

```text
 typedef struct CalibDb_Dpcc_Pdaf_s
 {
     unsigned char      en;
     unsigned char      point_en[16];
     unsigned short int offsetx;
     unsigned short int offsety;
     unsigned char      wrapx;
     unsigned char      wrapy;
     unsigned short int wrapx_num;
     unsigned short int wrapy_num;
     unsigned char      point_x[16];
     unsigned char      point_y[16];
     unsigned char      forward_med;
 } CalibDb_Dpcc_Pdaf_t;
```

<!-- Source EN PDF p.367; unit 4058 -->

9.16.3.19  CalibDb_Dpcc_set_RK_t

<!-- Source EN PDF p.367; unit 4059 -->

【説明】 RKアルゴリズムのプロパティを定義します。

<!-- Source EN PDF p.367; unit 4060 -->

【定義】

<!-- Source EN PDF p.367; unit 4061 -->

```text
 typedef struct CalibDb_Dpcc_set_RK_s
 {
     unsigned char rb_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_sw_mindis[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_sw_mindis[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char sw_dis_scale_min[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char sw_dis_scale_max[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_set_RK_t;
```

<!-- Source EN PDF p.367; unit 4062 -->

【メンバー】

<!-- Source EN PDF p.368; unit 4063 -->

| メンバー名 | 説明 |
|---|---|
| rb_enable | 赤と青チャンネルのデッドピクセル検出スイッチ |
| g_enable | グリーンチャンネルのデッドピクセル検出スイッチ |
| rb_sw_mindis | 赤と青のチャンネルのデッドピクセルしきい値1 |
| g_sw_mindis | グリーン チャネルのデッド ピクセルしきい値 1 |
| sw_dis_scale_min | デッドピクセルしきい値 2 |
| sw_dis_scale_max | デッドピクセルしきい値3 |

<!-- Source EN PDF p.368; unit 4064 -->

9.16.3.20  CalibDb_Dpcc_set_LC_t

<!-- Source EN PDF p.368; unit 4065 -->

【説明】 LCアルゴリズムのプロパティを定義します。

<!-- Source EN PDF p.368; unit 4066 -->

【定義】

<!-- Source EN PDF p.368; unit 4067 -->

```text
 typedef struct CalibDb_Dpcc_set_LC_s
 {
     unsigned char rb_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_line_thr[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_line_thr[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_line_mad_fac[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_line_mad_fac[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_set_LC_t;
```

<!-- Source EN PDF p.368; unit 4068 -->

【メンバー】

<!-- Source EN PDF p.368; unit 4069 -->

| メンバー名 | 説明 |
|---|---|
| rb_enable | 赤と青チャンネルのデッドピクセル検出スイッチ |
| g_enable | グリーンチャンネルのデッドピクセル検出スイッチ |
| rb_line_thr | 赤と青のチャンネルのデッドピクセルしきい値1 |
| g_line_thr | グリーン チャネルのデッド ピクセルしきい値 1 |
| rb_line_mad_fac | 赤と青のチャンネルのデッドピクセルしきい値2 |
| g_line_mad_fac | グリーン チャネルのデッド ピクセルしきい値 2 |

<!-- Source EN PDF p.368; unit 4070 -->

9.16.3.21  CalibDb_Dpcc_set_PG_t

<!-- Source EN PDF p.368; unit 4071 -->

【説明】 PGアルゴリズムのプロパティを定義します。

<!-- Source EN PDF p.368; unit 4072 -->

【定義】

<!-- Source EN PDF p.369; unit 4073 -->

```text
 typedef struct CalibDb_Dpcc_set_PG_s
 {
     unsigned char rb_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_pg_fac[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_pg_fac[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_set_PG_t;
```

<!-- Source EN PDF p.369; unit 4074 -->

【メンバー】

<!-- Source EN PDF p.369; unit 4075 -->

| メンバー名 | 説明 |
|---|---|
| rb_enable | 赤と青チャンネルのデッドピクセル検出スイッチ |
| g_enable | グリーンチャンネルのデッドピクセル検出スイッチ |
| rb_pg_fac | 赤と青のチャネルのデッドピクセルしきい値 |
| g_pg_fac | グリーンチャンネルのデッドピクセルしきい値 |

<!-- Source EN PDF p.369; unit 4076 -->

9.16.3.22  CalibDb_Dpcc_set_RND_t

<!-- Source EN PDF p.369; unit 4077 -->

【説明】 RNDアルゴリズムのプロパティを定義します

<!-- Source EN PDF p.369; unit 4078 -->

【定義】

<!-- Source EN PDF p.369; unit 4079 -->

```text
 typedef struct CalibDb_Dpcc_set_RND_s
 {
     unsigned char rb_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_rnd_thr[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_rnd_thr[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_rnd_offs[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_rnd_offs[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_set_RND_t;
```

<!-- Source EN PDF p.369; unit 4080 -->

【メンバー】

<!-- Source EN PDF p.369; unit 4081 -->

| メンバー名 | 説明 |
|---|---|
| rb_enable | 赤と青チャンネルのデッドピクセル検出スイッチ |
| g_enable | グリーンチャンネルのデッドピクセル検出スイッチ |
| rb_rnd_thr | 赤と青のチャンネルのデッドピクセルしきい値1 |
| g_rnd_thr | グリーン チャネルのデッド ピクセルしきい値 1 |
| rb_rnd_offs | 赤と青のチャンネルのデッドピクセルしきい値2 |
| g_rnd_offs | グリーン チャネルのデッド ピクセルしきい値 2 |

<!-- Source EN PDF p.370; unit 4082 -->

9.16.3.23  CalibDb_Dpcc_set_RG_t

<!-- Source EN PDF p.370; unit 4083 -->

【説明】 RKアルゴリズムのプロパティを定義します。

<!-- Source EN PDF p.370; unit 4084 -->

【定義】

<!-- Source EN PDF p.370; unit 4085 -->

```text
 typedef struct CalibDb_Dpcc_set_RG_s
 {
     unsigned char rb_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_rg_fac[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_rg_fac[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_set_RG_t;
```

<!-- Source EN PDF p.370; unit 4086 -->

【メンバー】

<!-- Source EN PDF p.370; unit 4087 -->

| メンバー名 | 説明 |
|---|---|
| rb_enable | 赤と青チャンネルのデッドピクセル検出スイッチ |
| g_enable | グリーンチャンネルのデッドピクセル検出スイッチ |
| rb_rg_fac | 赤と青のチャネルのデッドピクセルしきい値 |
| g_rg_fac | グリーンチャンネルのデッドピクセルしきい値 |

<!-- Source EN PDF p.370; unit 4088 -->

9.16.3.24  CalibDb_Dpcc_set_RO_t

<!-- Source EN PDF p.370; unit 4089 -->

【説明】 ROアルゴリズムのプロパティを定義する

<!-- Source EN PDF p.370; unit 4090 -->

【定義】

<!-- Source EN PDF p.370; unit 4091 -->

```text
 typedef struct CalibDb_Dpcc_set_RO_s
 {
     unsigned char rb_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char rb_ro_lim[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char g_ro_lim[CALIBDB_DPCC_MAX_ISO_LEVEL];
 } CalibDb_Dpcc_set_RO_t;
```

<!-- Source EN PDF p.370; unit 4092 -->

【メンバー】

<!-- Source EN PDF p.370; unit 4093 -->

| メンバー名 | 説明 |
|---|---|
| rb_enable | 赤と青チャンネルのデッドピクセル検出スイッチ |
| g_enable | グリーンチャンネルのデッドピクセル検出スイッチ |
| rb_ro_lim | 赤と青のチャネルのデッドピクセルしきい値 |
| g_ro_lim | グリーンチャンネルのデッドピクセルしきい値 |

<!-- Source EN PDF p.371; unit 4094 -->

9.16.3.25  CalibDb_Dpcc_set_t

<!-- Source EN PDF p.371; unit 4095 -->

【説明】 デッドピクセル状態のプロパティを定義します

<!-- Source EN PDF p.371; unit 4096 -->

【定義】

<!-- Source EN PDF p.371; unit 4097 -->

```text
 typedef struct CalibDb_Dpcc_set_s
 {
     CalibDb_Dpcc_set_RK_t  rk;
     CalibDb_Dpcc_set_LC_t  lc;
     CalibDb_Dpcc_set_PG_t  pg;
     CalibDb_Dpcc_set_RND_t rnd;
     CalibDb_Dpcc_set_RG_t  rg;
     CalibDb_Dpcc_set_RO_t  ro;
 } CalibDb_Dpcc_set_t;
```

<!-- Source EN PDF p.371; unit 4098 -->

【メンバー】

<!-- Source EN PDF p.371; unit 4099 -->

| メンバー名 | 説明 |
|---|---|
| rk | RKアルゴリズム |
| LC | LCアルゴリズム |
| ページ | PGアルゴリズム |
| ランド | RNDアルゴリズム |
| rg | RGアルゴリズム |
| ロ | ROアルゴリズム |

<!-- Source EN PDF p.371; unit 4100 -->

9.16.3.26  CalibDb_Dpcc_Expert_Mode_t

<!-- Source EN PDF p.371; unit 4101 -->

【説明】 ツールエキスパートモードのプロパティを定義します。

<!-- Source EN PDF p.371; unit 4102 -->

【定義】

<!-- Source EN PDF p.371; unit 4103 -->

```text
 typedef struct CalibDb_Dpcc_Expert_Mode_s
 {
     float              iso[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_Enable[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      grayscale_mode;
     unsigned char      rk_out_sel[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      dpcc_out_sel[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_rb_3x3[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_g_3x3[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_inc_rb_center[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_inc_g_center[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_use_fix_set[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_use_set3[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_use_set2[CALIBDB_DPCC_MAX_ISO_LEVEL];
     unsigned char      stage1_use_set1[CALIBDB_DPCC_MAX_ISO_LEVEL];
     CalibDb_Dpcc_set_t set[3];
 } CalibDb_Dpcc_Expert_Mode_t;
```

<!-- Source EN PDF p.372; unit 4104 -->

【メンバー】

<!-- Source EN PDF p.372; unit 4105 -->

| メンバー名 | 説明 |
|---|---|
| イソ | 環境ISO |
| stage1_Enable | デフォルト値 1 |
| grayscale_mode | 白黒モードスイッチ、0：オフ、1：オン |
| rk_out_sel | RK画素抜け判定モード、0：モード1、1：モード2、2：モード3 |
| dpcc_out_sel | デッドピクセル補正モード、0: メディアン、1: RK モード |
| stage1_rb_3x3 | デフォルト値: 0 |
| stage1_g_3x3 | デフォルト値: 0 |
| stage1_inc_rb_center | デフォルト値 1 |
| stage1_inc_g_center | デフォルト値 1 |
| stage1_use_fix_set | デッドピクセル条件スイッチ内蔵、0：オフ、1：オン |
| stage1_use_set3 | set_cellの3番目のデッドピクセル判定条件スイッチ、0:オフ、1:オープン |
| stage1_use_set2 | set_cellの第2死んだピクセル判断条件スイッチ、0:オフ、1:オン |
| stage1_use_set1 | set_cellの最初のデッドピクセル判定条件スイッチ、0:オフ、1:オン |

<!-- Source EN PDF p.372; unit 4106 -->

9.16.3.27  CalibDb_Dpcc_t

<!-- Source EN PDF p.372; unit 4107 -->

【説明】 ツールDPCCのプロパティを定義します

<!-- Source EN PDF p.372; unit 4108 -->

【定義】

<!-- Source EN PDF p.372; unit 4109 -->

```text
 typedef struct CalibDb_Dpcc_s
 {
     int                        enable;
     char                       version[64];
     CalibDb_Dpcc_Fast_Mode_t   fast;
     CalibDb_Dpcc_Expert_Mode_t expert;
     CalibDb_Dpcc_Pdaf_t        pdaf;
     CalibDb_Dpcc_Sensor_t      sensor_dpcc;
 } CalibDb_Dpcc_t;
```

<!-- Source EN PDF p.372; unit 4110 -->

【メンバー】

<!-- Source EN PDF p.373; unit 4111 -->

| メンバー名 | 説明 |
|---|---|
| 有効にする | スイッチ機能 |
| バージョン | バージョン |
| 速い | クイックモード |
| 専門家 | エキスパートモード |
| PDF | PADF SPC 機能モードでのデッドピクセル状態 |
| sensor_dpcc | センサー側 DPCC モジュールのデッドピクセル補正パラメータ |

<!-- Source EN PDF p.373; unit 4112 -->

9.16.3.28  rk_aiq_dpcc_attrib_t

<!-- Source EN PDF p.373; unit 4113 -->

【説明】 DPCCプロパティを定義します。

<!-- Source EN PDF p.373; unit 4114 -->

【定義】

<!-- Source EN PDF p.373; unit 4115 -->

```text
 typedef struct rk_aiq_dpcc_attrib_s
 {
     AdpccOPMode_t       eMode;
     Adpcc_Auto_Attr_t   stAuto;
     Adpcc_Manual_Attr_t stManual;
     CalibDb_Dpcc_t      stTool;
 } rk_aiq_dpcc_attrib_t;
```

<!-- Source EN PDF p.373; unit 4116 -->

【メンバー】

<!-- Source EN PDF p.373; unit 4117 -->

| メンバー名 | 説明 |
|---|---|
| eMode | APIパターン |
| stAuto | 自動 DPCC モード |
| stManual | 手動 DPCC モード |
| stTool | ツール DPCC モード |

<!-- Source EN PDF p.373; unit 4118 -->

### 9.17 LSC {#917---lsc}

<!-- Source EN PDF p.373; unit 4119 -->

#### 9.17.1 機能の説明 {#9171--description-of-the-feature}

<!-- Source EN PDF p.373; unit 4120 -->

レンズシェーディング補正は、レンズの光学特性によるレンズの光の屈折の不均一によるレンズ周囲の影の状況を解決することです。

<!-- Source EN PDF p.374; unit 4121 -->

#### 9.17.2 モジュールレベルの API リファレンス {#9172--module-level-api-reference}

<!-- Source EN PDF p.374; unit 4122 -->

9.17.2.1  rk_aiq_user_api2_alsc_SetAttrib

<!-- Source EN PDF p.374; unit 4123 -->

【説明】 レンズの影補正プロパティを設定します。

<!-- Source EN PDF p.374; unit 4124 -->

【文法】

<!-- Source EN PDF p.374; unit 4125 -->

```text
 XCamReturn
 rk_aiq_user_api2_alsc_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_lsc_attrib_t attr);
```

<!-- Source EN PDF p.374; unit 4126 -->

【パラメータ】

<!-- Source EN PDF p.374; unit 4127 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | レンズの影補正プロパティ | 入力 |

<!-- Source EN PDF p.374; unit 4128 -->

【戻り値】

<!-- Source EN PDF p.374; unit 4129 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.374; unit 4130 -->

【要件】

<!-- Source EN PDF p.374; unit 4131 -->

ヘッダファイル: rk_aiq_user_api2_alsc.h

<!-- Source EN PDF p.374; unit 4132 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.374; unit 4133 -->

9.17.2.2  rk_aiq_user_api2_alsc_GetAttrib

<!-- Source EN PDF p.374; unit 4134 -->

【説明】 レンズ影補正プロパティを取得します。

<!-- Source EN PDF p.374; unit 4135 -->

【文法】

<!-- Source EN PDF p.374; unit 4136 -->

```text
 XCamReturn
 rk_aiq_user_api2_adebayer_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_lsc_attrib_t *attr);
```

<!-- Source EN PDF p.374; unit 4137 -->

【パラメータ】

<!-- Source EN PDF p.375; unit 4138 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | レンズの影補正プロパティ | 出力 |

<!-- Source EN PDF p.375; unit 4139 -->

【戻り値】

<!-- Source EN PDF p.375; unit 4140 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.375; unit 4141 -->

【要件】

<!-- Source EN PDF p.375; unit 4142 -->

ヘッダファイル: rk_aiq_user_api2_alsc.h

<!-- Source EN PDF p.375; unit 4143 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.375; unit 4144 -->

#### 9.17.3 データ型 {#9173--data-type}

<!-- Source EN PDF p.375; unit 4145 -->

9.17.3.1  rk_aiq_lsc_attrib_t

<!-- Source EN PDF p.375; unit 4146 -->

【説明】 ISPレンズの影補正プロパティを定義します。

<!-- Source EN PDF p.375; unit 4147 -->

【定義】

<!-- Source EN PDF p.375; unit 4148 -->

```text
 typedef struct rk_aiq_lsc_attrib_s {
     bool byPass;
     rk_aiq_lsc_op_mode_t mode;
     rk_aiq_lsc_mlsc_attrib_t stManual;
     rk_aiq_uapi_sync_t sync;
 } rk_aiq_lsc_attrib_t;
```

<!-- Source EN PDF p.375; unit 4149 -->

【メンバー】

<!-- Source EN PDF p.375; unit 4150 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | インターフェイス同期/非同期機能、参照して下さい rk_aiq_uapi_sync_t の定義記述、参照して下さい**Overview/API 記述」セクション |
| バイパス | LSCモジュールは1オフ0を可能にしました:有効 |
| モード | モード設定 |
| stManual | マニュアルモードでのパラメータ設定 |

<!-- Source EN PDF p.376; unit 4151 -->

9.17.3.2  rk_aiq_lsc_op_mode_t

<!-- Source EN PDF p.376; unit 4152 -->

【説明】 ISP レンズの影補正動作モードを定義します。

<!-- Source EN PDF p.376; unit 4153 -->

【定義】

<!-- Source EN PDF p.376; unit 4154 -->

```text
 typedef enum rk_aiq_lsc_op_mode_s {
     RK_AIQ_LSC_MODE_INVALID                     = 0,        /**< initialization
 value */
     RK_AIQ_LSC_MODE_MANUAL                      = 1,        /**< run manual lens
 shading correction */
     RK_AIQ_LSC_MODE_AUTO                        = 2,        /**< run auto lens
 shading correction */
     RK_AIQ_LSC_MODE_MAX
 } rk_aiq_lsc_op_mode_t;
```

<!-- Source EN PDF p.376; unit 4155 -->

【メンバー】

<!-- Source EN PDF p.376; unit 4156 -->

| メンバー名 | 説明 |
|---|---|
| RK_AIQ_LSC_MODE_INVALID | 無効なモード |
| RK_AIQ_LSC_MODE_MANUAL | マニュアルモード |
| RK_AIQ_LSC_MODE_AUTO | 自動モード |

<!-- Source EN PDF p.376; unit 4157 -->

9.17.3.3  rk_aiq_lsc_table_t

<!-- Source EN PDF p.376; unit 4158 -->

【説明】 ISPレンズ影補正テーブルを定義します。

<!-- Source EN PDF p.376; unit 4159 -->

【定義】

<!-- Source EN PDF p.376; unit 4160 -->

```text
 typedef struct rk_aiq_lsc_table_s {
     unsigned short r_data_tbl[LSC_DATA_TBL_SIZE];
     unsigned short gr_data_tbl[LSC_DATA_TBL_SIZE];
     unsigned short gb_data_tbl[LSC_DATA_TBL_SIZE];
     unsigned short b_data_tbl[LSC_DATA_TBL_SIZE];
 } rk_aiq_lsc_table_t;
```

<!-- Source EN PDF p.376; unit 4161 -->

【メンバー】

<!-- Source EN PDF p.377; unit 4162 -->

| メンバー名 | 説明 |
|---|---|
| r_data_tbl | R コンポーネントの補正表 要素数が [17x17] 値範囲 [1~7.99] 3bit 高整数ビット 8bit 小数点以下 |
| gr_data_tbl | GRコンポーネント補正テーブルの要素数は[17x17]値範囲[1~7.99] 3bit高整数ビット8bit小数点 |
| gb_data_tbl | GB コンポーネントの補正表 要素の数が [17x17] 値範囲 [1~7.99] 3bit 高整数ビット下 8bit 小数場所 |
| b_data_tbl | Bコンポーネント補正テーブルの要素数は[17x17]値範囲[1~7.99] 3bit高整数ビット下 8bit小数点 |

<!-- Source EN PDF p.379; unit 4163 -->

### 9.18 GIC {#918---gic}

<!-- Source EN PDF p.379; unit 4164 -->

#### 9.18.1 機能の説明 {#9181--description-of-the-feature}

<!-- Source EN PDF p.379; unit 4165 -->

GIC モジュールは、Gr と Gb の 2 つのチャネル間の不均衡を修正し、一部のシーンの画質を向上させるために使用されます。

<!-- Source EN PDF p.379; unit 4166 -->

#### 9.18.2 モジュールレベルの API リファレンス {#9182--module-level-api-reference}

<!-- Source EN PDF p.379; unit 4167 -->

9.18.2.1  rk_aiq_user_api2_agic_v2_SetAttrib

<!-- Source EN PDF p.379; unit 4168 -->

【説明】 GIC ソフトウェアのプロパティを設定します。

<!-- Source EN PDF p.379; unit 4169 -->

【文法】

<!-- Source EN PDF p.379; unit 4170 -->

```text
 XCamReturn rk_aiq_user_api2_agic_v2_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 const rkaiq_gic_v2_api_attr_t* attr);
```

<!-- Source EN PDF p.379; unit 4171 -->

【パラメータ】

<!-- Source EN PDF p.379; unit 4172 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | GIC ソフトウェアのプロパティ構造 | 入力 |

<!-- Source EN PDF p.379; unit 4173 -->

【戻り値】

<!-- Source EN PDF p.379; unit 4174 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.379; unit 4175 -->

【要件】

<!-- Source EN PDF p.379; unit 4176 -->

ヘッダファイル: rk_aiq_user_api2_agic.h

<!-- Source EN PDF p.379; unit 4177 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.379; unit 4178 -->

【説明】

<!-- Source EN PDF p.379; unit 4179 -->

違います。

<!-- Source EN PDF p.380; unit 4180 -->

9.18.2.2  rk_aiq_user_api2_agic_v2_GetAttrib

<!-- Source EN PDF p.380; unit 4181 -->

【説明】 ガンマソフトウェアのプロパティを取得します。

<!-- Source EN PDF p.380; unit 4182 -->

【文法】

<!-- Source EN PDF p.380; unit 4183 -->

```text
 XCamReturn rk_aiq_user_api2_agic_v2_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rkaiq_gic_v2_api_attr_t* attr);
```

<!-- Source EN PDF p.380; unit 4184 -->

【パラメータ】

<!-- Source EN PDF p.380; unit 4185 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | GIC ソフトウェア プロパティ構造体 | 出力 |

<!-- Source EN PDF p.380; unit 4186 -->

【戻り値】

<!-- Source EN PDF p.380; unit 4187 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.380; unit 4188 -->

【要件】

<!-- Source EN PDF p.380; unit 4189 -->

ヘッダファイル: rk_aiq_user_api2_agic.h

<!-- Source EN PDF p.380; unit 4190 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.380; unit 4191 -->

【説明】

<!-- Source EN PDF p.380; unit 4192 -->

#### 9.18.3 モジュールレベルの API データ型 {#9183--module-level-api-data-types}

<!-- Source EN PDF p.380; unit 4193 -->

9.18.3.1  rkaiq_gic_api_op_mode_t

<!-- Source EN PDF p.380; unit 4194 -->

【説明】 GICの動作モードを定義します。

<!-- Source EN PDF p.380; unit 4195 -->

【定義】

<!-- Source EN PDF p.380; unit 4196 -->

```text
   typedef enum rkaiq_gic_api_op_mode_e {
       RKAIQ_GIC_API_OPMODE_OFF    = 0,
       RKAIQ_GIC_API_OPMODE_AUTO   = 1,
       RKAIQ_GIC_API_OPMODE_MANUAL = 2,
   } rkaiq_gic_api_op_mode_t;
```

<!-- Source EN PDF p.380; unit 4197 -->

【メンバー】

<!-- Source EN PDF p.381; unit 4198 -->

| メンバー名 | 説明 |
|---|---|
| RKAIQ_GIC_API_OPMODE_OFF | GIC オフモード |
| RKAIQ_GIC_API_OPMODE_AUTO | APIマニュアルモード |
| RKAIQ_GIC_API_OPMODE_MANUAL | マニュアルモード |

<!-- Source EN PDF p.381; unit 4199 -->

9.18.3.2  rkaiq_gic_v2_param_selected_t

<!-- Source EN PDF p.381; unit 4200 -->

【説明】RK3588 の下の自動/手動特性を定義して下さい

<!-- Source EN PDF p.381; unit 4201 -->

【定義】

<!-- Source EN PDF p.381; unit 4202 -->

```text
   typedef struct rkaiq_gic_v2_param_selected_s {
       uint32_t iso;
       uint8_t bypass;
       uint8_t gr_ratio;
       uint16_t min_busy_thre;
       uint16_t min_grad_thr1;
       uint16_t min_grad_thr2;
       uint16_t k_grad1;
       uint16_t k_grad2;
       uint16_t gb_thre;
       uint16_t maxCorV;
       uint16_t maxCorVboth;
       uint16_t dark_thre;
       uint16_t dark_threHi;
       uint16_t k_grad1_dark;
       uint16_t k_grad2_dark;
       uint16_t min_grad_thr_dark1;
       uint16_t min_grad_thr_dark2;
       float NoiseScale;
       float NoiseBase;
       float noiseCurve_0;
       float noiseCurve_1;
       float globalStrength;
       uint16_t diff_clip;
   } rkaiq_gic_v2_param_selected_t;
```

<!-- Source EN PDF p.381; unit 4203 -->

【メンバー】

<!-- Source EN PDF p.382; unit 4204 -->

| メンバー名 | 説明 |
|---|---|
| イソ | 環境ISO |
| バイパス | 予約済み、使用していません |
| gr_ratio | 予約済み、使用していません |
| min_busy_thre | ビジーエリア検出機能、値の範囲 [0、1023]、デフォルト値 160 |
| min_grad_thr1 | エッジ領域の不備の値は1、GIC強度制御値、値範囲[0,1023]であり、デフォルト値は32です。 |
| min_grad_thr2 | エッジ領域の不備の値は2、GIC強度制御値、値範囲[0,1023]であり、デフォルト値は32です。 |
| k_grad1 | エッジ(水平および垂直勾配)の応答閾値が1で、値範囲は[0, 15]であり、デフォルト値は5です。 |
| k_grad2 | エッジ(水平方向と垂直勾配)の応答閾値が2で、値範囲は[0, 15]で、デフォルト値は1です。 |
| gb_thre | スケールのスケール係数、値の範囲 [0, 15]、デフォルト値 7 |
| maxCorV | エッジ領域内のGBの最大補正値、値範囲は[0, 1023]で、デフォルト値は40 |
| maxCorVboth | フラット(非エッジ)領域でGBの最大補正値、値範囲は[0, 1023]、デフォルト値は8 |
| dark_thre | 暗領域1のしきい値値を定義します。値範囲[0, 2047]、デフォルト値120 |
| dark_threHi | 暗領域2のしきい値の値を定義します。値範囲[0, 2047]は、デフォルト値240です。 |
| k_grad1_dark | 画面の暗部分の端(横および縦勾配)のしきい値が1で、値範囲は[0, 15]で、デフォルト値は6 |
| k_grad2_dark | 画像の暗部分の端(横および縦の勾配)の応答度のしきい値が2です、値範囲は[0, 15]であり、デフォルト値は1です |
| min_grad_thr_dark1 | 画像の暗部分の非標準領域の閾値が1で、値範囲は[0,1023]で、デフォルト値は64 |
| min_grad_thr_dark2 | 画像の暗部分の非標準領域の数の閾値が2で、値範囲[0,1023]、デフォルト値は32です。 |
| noiseCurve_0 | ノイズカーブパラメータ1 |
| noiseCurve_1 | ノイズプロファイルパラメータ2 |
| globalStrength | グローバルコントロールは、GB補正値の強度、値範囲[0, 2]、デフォルト値1を調整します。 |

<!-- Source EN PDF p.383; unit 4205 -->

| メンバー名 | 説明 |
|---|---|
| ノイズスケール | ノイズカーブにより、電流点ノイズの標準的な偏差を取得し、noise_std *noise_scaleを使用して、最大GB補正値を決定する |
| ノイズベース | 第一勾配と第二の勾配計算の結果とnoise_offsetの1方向のgradx&gt;2*gradyがエッジと考えられている限り、画像のエッジ調整しし、比較します |
| diff_clip | 最大GBの最大補正値を制限する |

<!-- Source EN PDF p.383; unit 4206 -->

9.18.3.3  rkaiq_gic_v2_api_attr_t

<!-- Source EN PDF p.383; unit 4207 -->

【説明】 GIC属性を定義します。

<!-- Source EN PDF p.383; unit 4208 -->

【定義】

<!-- Source EN PDF p.383; unit 4209 -->

```text
   typedef struct rkaiq_gic_v2_api_attr_s {
       rk_aiq_uapi_sync_t sync;
       uint8_t gic_en;
       rkaiq_gic_api_op_mode_t op_mode;
       uint32_t iso_cnt;
       rkaiq_gic_v2_param_selected_t auto_params[RKAIQ_GIC_MAX_ISO_CNT];
       rkaiq_gic_v2_param_selected_t manual_param;
   } rkaiq_gic_v2_api_attr_t;
```

<!-- Source EN PDF p.383; unit 4210 -->

【メンバー】

<!-- Source EN PDF p.383; unit 4211 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | rk_aiq_uapi_sync_tの定義については、概要/APIの説明セクションを参照してください。 |
| gic_en | スイッチ |
| op_mode | 作業モード |
| iso_cnt | auto パラメータ内の ISO の数 |
| auto_params | 自動変数、ISO 1 組のソフトウェアは ISO の補間に基づいて自動的に計算します |
| manual_param | 手動パラメーター、このパラメーターのグループの使用法が修正されました |

<!-- Source EN PDF p.384; unit 4212 -->

### 9.19 CGC {#919---cgc}

<!-- Source EN PDF p.384; unit 4213 -->

#### 9.19.1 機能の説明 {#9191--description-of-the-feature}

<!-- Source EN PDF p.384; unit 4214 -->

CGC (Color Gamut Compression) では、色域圧縮パラメータを設定できます。

<!-- Source EN PDF p.384; unit 4215 -->

#### 9.19.2 機能レベル API リファレンス {#9192--functional-level-api-reference}

<!-- Source EN PDF p.384; unit 4216 -->

#### 9.19.3 モジュールレベルの API リファレンス {#9193--module-level-api-reference}

<!-- Source EN PDF p.384; unit 4217 -->

9.19.3.1  rk_aiq_user_api2_acgc_SetAttrib

<!-- Source EN PDF p.384; unit 4218 -->

【説明】

<!-- Source EN PDF p.384; unit 4219 -->

CGC モジュールのプロパティを設定する

<!-- Source EN PDF p.384; unit 4220 -->

【文法】

<!-- Source EN PDF p.384; unit 4221 -->

```text
 XCamReturn rk_aiq_user_api2_acgc_SetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapi_acgc_attrib_t attr);
```

<!-- Source EN PDF p.384; unit 4222 -->

【パラメータ】

<!-- Source EN PDF p.384; unit 4223 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | CGC モジュールのプロパティ | 入力 |

<!-- Source EN PDF p.384; unit 4224 -->

【戻り値】

<!-- Source EN PDF p.384; unit 4225 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.384; unit 4226 -->

【要件】

<!-- Source EN PDF p.384; unit 4227 -->

ヘッダファイル: rk_aiq_user_api2_acgc.h

<!-- Source EN PDF p.384; unit 4228 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.384; unit 4229 -->

【注意事項】

<!-- Source EN PDF p.384; unit 4230 -->

attr.param.op_mode = RK_AIQ_OP_MODE_AUTO、AIQの組み込みCGCのデフォルトパラメータが使用されます。 とattr.param.op_mode = RK_AIQ_OP_MODE_MANUAL、CGCパラメータを設定できます。

<!-- Source EN PDF p.385; unit 4231 -->

9.19.3.2  rk_aiq_user_api2_acgc_GetAttrib

<!-- Source EN PDF p.385; unit 4232 -->

【説明】

<!-- Source EN PDF p.385; unit 4233 -->

CGC モジュールの現在のプロパティを取得します。

<!-- Source EN PDF p.385; unit 4234 -->

【文法】

<!-- Source EN PDF p.385; unit 4235 -->

```text
 XCamReturn rk_aiq_user_api2_acgc_GetAttrib(const rk_aiq_sys_ctx_t* sys_ctx,
 rk_aiq_uapi_acgc_attrib_t* attr);
```

<!-- Source EN PDF p.385; unit 4236 -->

【パラメータ】

<!-- Source EN PDF p.385; unit 4237 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| sys_ctx | AIQコンテキストポインタ | 入力 |
| 属性 | CGC モジュールのプロパティ | 出力 |

<!-- Source EN PDF p.385; unit 4238 -->

【戻り値】

<!-- Source EN PDF p.385; unit 4239 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.385; unit 4240 -->

【要件】

<!-- Source EN PDF p.385; unit 4241 -->

ヘッダファイル: rk_aiq_user_api2_acgc.h

<!-- Source EN PDF p.385; unit 4242 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.385; unit 4243 -->

#### 9.19.4 モジュールレベルの API データ型 {#9194--module-level-api-data-types}

<!-- Source EN PDF p.385; unit 4244 -->

9.19.4.1  rk_aiq_uapi_acgc_attrib_t

<!-- Source EN PDF p.385; unit 4245 -->

【説明】 CGCモジュールのAPIパラメータを定義します。

<!-- Source EN PDF p.385; unit 4246 -->

【定義】

<!-- Source EN PDF p.385; unit 4247 -->

```text
 typedef struct rk_aiq_uapi_acgc_attrib_s {
     rk_aiq_uapi_sync_t sync;
     rk_aiq_acgc_params_t param;
 } rk_aiq_uapi_acgc_attrib_t;
```

<!-- Source EN PDF p.385; unit 4248 -->

【メンバー】

<!-- Source EN PDF p.386; unit 4249 -->

| メンバー名 | 説明 |
|---|---|
| 同期する | rk_aiq_uapi_sync_tの定義については、概要/APIの説明セクションを参照してください。 |
| rk_aiq_acgc_params_t | CGCパラメータ |

<!-- Source EN PDF p.386; unit 4250 -->

9.19.4.2  rk_aiq_acgc_params_t

<!-- Source EN PDF p.386; unit 4251 -->

【説明】 CGCモジュールのパラメータを定義します。

<!-- Source EN PDF p.386; unit 4252 -->

【定義】

<!-- Source EN PDF p.386; unit 4253 -->

```text
 typedef struct __cgc_param {
     RKAiqOPMode_t op_mode;
     bool cgc_ratio_en;
     bool cgc_yuv_limit;
 } Cgc_Param_t;
 typedef Cgc_Param_t rk_aiq_acgc_params_t;
```

<!-- Source EN PDF p.386; unit 4254 -->

【メンバー】

<!-- Source EN PDF p.386; unit 4255 -->

| メンバー名 | 説明 |
|---|---|
| op_mode | モード、RK_AIQ_OP_MODE_AUTO(AIQ組み込みパラメータを使用して)またはRK_AIQ_OP_MODE_MANUAL(ユーザー設定可能なパラメータを使用) |
| cgc_ratio_en | 色域圧縮モードを有効にするかどうか、デフォルト値: FALSE |
| cgc_yuv_limit | 限界範囲を出力するかどうか、cgc_yuv_limit = FALSE なら、CGC をバイパスし、デフォルト値: FALSE |

<!-- Source EN PDF p.386; unit 4256 -->

## 日 時 統計データ {#10---statistics}

<!-- Source EN PDF p.386; unit 4257 -->

### 10.1 概要 {#101---overview}

<!-- Source EN PDF p.386; unit 4258 -->

ISP30は、AWB/AE/AF 3A制御アルゴリズムで必要な統計情報を取得するために、画像処理をサポートし、以下のとおりです。

<!-- Source EN PDF p.387; unit 4259 -->

![オリジナル技術図 — PDF p.387](/assets/localized/figures/en/e0061909610ccb7d02e2.webp)

<!-- Source EN PDF p.387; unit 4260 -->

### 10.2 機能の説明 {#102---description-of-the-feature}

<!-- Source EN PDF p.387; unit 4261 -->

#### 10.2.1 AE 統計 {#1021--ae-statistics}

<!-- Source EN PDF p.387; unit 4262 -->

AE ハードウェア統計には主に次の部分が含まれます。

<!-- Source EN PDF p.387; unit 4263 -->

256 セグメントの加重ヒストグラム統計と、RAW ドメインに基づくチャンク化された R/G/B/Y 平均統計。

<!-- Source EN PDF p.387; unit 4264 -->

10.2.1.1 生のグラフに基づく AE 統計

<!-- Source EN PDF p.387; unit 4265 -->

モジュール統計は、ブロック輝度統計とヒストグラム統計に分かれています。サポートされているブロック サイズと独立したサブウィンドウ統計があるかどうかに応じて、統計モードはビッグ モードとライト モードに分けることができます。

<!-- Source EN PDF p.387; unit 4266 -->

ビッグ モード: 最大サポート 15X15 非独立サブウィンドウ ブロッキング、最小サポート 1X1 非独立サブウィンドウ ブロッキング、各ブロックは 10 ビット R/B チャネル輝度平均と 12 ビット G チャネル平均を出力でき、デフォルトは 15X15 ブロッキングです。同時に、4 つの独立したサブウィンドウを設定でき、各独立したサブウィンドウは 29 ビット R/B チャネルの輝度の合計と 32 ビットの G チャネルの合計を出力できます。ソフトウェアでは平均輝度を各独立したサブウィンドウのピクセル数で割る必要があります。このモードでは、重み付けされたヒストグラム統計はタイルの数と対応する割り当てられた重みに基づいており、各輝度セグメントの有効ピクセル数は 28 ビットです。

<!-- Source EN PDF p.387; unit 4267 -->

ライト モード: 最大サポート 5X5 非独立サブウィンドウ ブロッキング、最小サポート 1X1 非独立サブウィンドウ ブロッキング、各ブロックは 10 ビット R/B チャネル輝度平均と 12 ビット G チャネル平均を出力でき、デフォルトは 5X5 ブロッキングです。スタンドアロンの子ウィンドウのセットアップはサポートされていません。このモードでは、重み付けされたヒストグラム統計はタイルの数と対応する割り当てられた重みに基づいており、各輝度セグメントの有効ピクセル数は 28 ビットです。

<!-- Source EN PDF p.388; unit 4268 -->

3588 プラットフォーム、デフォルトの非 HDR 露出モード、BIG モード (15X15 非独立サブウィンドウ)、HDR 2 フレーム モード、BIG モード (15X15 非独立サブウィンドウ)、HDR 3 フレーム モード、ショートおよびロング フレーム用の BIG モード (15X15 非独立サブウィンドウ)、LITE モードのミディアム フレーム (5X5 非独立サブウィンドウ)

<!-- Source EN PDF p.388; unit 4269 -->

#### 10.2.2 AWB統計 {#1022--awb-statistics}

<!-- Source EN PDF p.388; unit 4270 -->

AWB ハードウェア統計ソース:

<!-- Source EN PDF p.388; unit 4271 -->

HDR マルチフレーム モードでは、L/M/S の 3 チャンネルのうち 1 つの選択をサポートします。

<!-- Source EN PDF p.388; unit 4272 -->

リニア モードでは、データのチャネルは 1 つだけです。

<!-- Source EN PDF p.388; unit 4273 -->

Raw-BLC-LSC 後のデータの統計を実行する

<!-- Source EN PDF p.388; unit 4274 -->

AWB ハードウェア統計には白色点統計とチャンキング統計が含まれます

<!-- Source EN PDF p.388; unit 4275 -->

白色点統計

<!-- Source EN PDF p.388; unit 4276 -->

メイン ウィンドウの 7 つの光源と 2 つのサイズの白い領域の RGins と BGains の累積値と数を記録します。

<!-- Source EN PDF p.388; unit 4277 -->

サブウィンドウの 4 つの光源と 2 つのサイズの白色領域の RGins と BGains の累積値と数を記録します

<!-- Source EN PDF p.388; unit 4278 -->

4 つの UV または XY フィールドの RGin と BGin がボックスに追加され、RGin の数が追加されます。

<!-- Source EN PDF p.388; unit 4279 -->

チャンキング統計 画像 15x15 タイル、各ブロックのすべての点または白色点の R、G、B の平均

<!-- Source EN PDF p.388; unit 4280 -->

#### 10.2.3 AF統計 {#1023--af-statistics}

<!-- Source EN PDF p.388; unit 4281 -->

AFHW 統計ハードウェア統計:

<!-- Source EN PDF p.388; unit 4282 -->

HDR マルチフレーム モードでは、L/M/S の 3 チャンネルのうち 1 つの選択をサポートします。同時に3チャンネル合成後のデータも入力としてサポートされます。

<!-- Source EN PDF p.388; unit 4283 -->

リニア モードでは、データのチャネルは 1 つだけです。

<!-- Source EN PDF p.388; unit 4284 -->

水平方向に設定可能な 2 つの周波数バンドの FV 出力と垂直方向に設定可能な 2 つの周波数バンドの FV 出力をサポート

<!-- Source EN PDF p.388; unit 4285 -->

ISP30 AFハードウェア統計モジュールのブロック図

<!-- Source EN PDF p.388; unit 4286 -->

![オリジナル技術図 - PDF p.388](/docs/rockchip-isp30-development/assets/en-p388-X2040.jpg)

<!-- Source EN PDF p.389; unit 4287 -->

### 10.3 APIリファレンス {#103---api-reference}

<!-- Source EN PDF p.389; unit 4288 -->

#### 10.3.1  rk_aiq_uapi_sysctl_get3AStatsBlk {#1031--rk_aiq_uapi_sysctl_get3astatsblk}

<!-- Source EN PDF p.389; unit 4289 -->

【説明】

<!-- Source EN PDF p.389; unit 4290 -->

3A 統計を同期的に取得します。

<!-- Source EN PDF p.389; unit 4291 -->

【文法】

<!-- Source EN PDF p.389; unit 4292 -->

```text
 XCamReturn
 rk_aiq_uapi_sysctl_get3AStatsBlk(const rk_aiq_sys_ctx_t* ctx, rk_aiq_isp_stats_t
 **stats, int timeout_ms);
```

<!-- Source EN PDF p.389; unit 4293 -->

【パラメータ】

<!-- Source EN PDF p.389; unit 4294 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| 統計 | 統計構造体ポインタ | 出力 |
| timeout_ms | タイムアウト、-1 は統計が得られるまで無限に待機することを意味します | 入力 |

<!-- Source EN PDF p.389; unit 4295 -->

【戻り値】

<!-- Source EN PDF p.389; unit 4296 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.389; unit 4297 -->

【要件】

<!-- Source EN PDF p.389; unit 4298 -->

ヘッダファイル: rk_aiq_user_api_sysctl.h

<!-- Source EN PDF p.389; unit 4299 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.389; unit 4300 -->

#### 10.3.2  rk_aiq_uapi_sysctl_release3AStatsRef {#1032--rk_aiq_uapi_sysctl_release3astatsref}

<!-- Source EN PDF p.389; unit 4301 -->

【説明】

<!-- Source EN PDF p.389; unit 4302 -->

取得した3A統計情報を公開し、rk_aiq_uapi_sysctl_get3AStatsBlkで利用します。

<!-- Source EN PDF p.389; unit 4303 -->

【文法】

<!-- Source EN PDF p.389; unit 4304 -->

```text
 void
 rk_aiq_uapi_sysctl_release3AStatsRef(const rk_aiq_sys_ctx_t* ctx,
 rk_aiq_isp_stats_t *stats);
```

<!-- Source EN PDF p.390; unit 4305 -->

【パラメータ】

<!-- Source EN PDF p.390; unit 4306 -->

| パラメータ名 | 説明 | 入力/出力 |
|---|---|---|
| ctx | AIQコンテキストポインタ | 入力 |
| 統計 | 統計構造体ポインタ | 入力 |

<!-- Source EN PDF p.390; unit 4307 -->

【戻り値】

<!-- Source EN PDF p.390; unit 4308 -->

| 戻り値 | 説明 |
|---|---|
| 0 | 成功 |
| 非0 | 失敗。エラーコード表を参照 |

<!-- Source EN PDF p.390; unit 4309 -->

【要件】

<!-- Source EN PDF p.390; unit 4310 -->

ヘッダファイル: rk_aiq_user_api_sysctl.h

<!-- Source EN PDF p.390; unit 4311 -->

ライブラリファイル: librkaiq.so

<!-- Source EN PDF p.390; unit 4312 -->

参考コード

<!-- Source EN PDF p.390; unit 4313 -->

sdk: 外部/camera_engine_rkaiq/rkisp_demo/demo/af_algo_demo

<!-- Source EN PDF p.390; unit 4314 -->

### 10.4 データ型 {#104---data-type}

<!-- Source EN PDF p.390; unit 4315 -->

#### 10.4.1  rk_aiq_isp_stats_t {#1041--rk_aiq_isp_stats_t}

<!-- Source EN PDF p.390; unit 4316 -->

【説明】AIQ 3A統計

<!-- Source EN PDF p.390; unit 4317 -->

【定義】

<!-- Source EN PDF p.390; unit 4318 -->

```text
 typedef struct {
     rk_aiq_isp_aec_stats_t aec_stats;
     rk_aiq_isp_awb_stats2_v3x_t awb_stats_v3x;
     rk_aiq_isp_af_stats_t  af_stats;
 } rk_aiq_isp_stats_t;
```

<!-- Source EN PDF p.390; unit 4319 -->

【メンバー】

<!-- Source EN PDF p.390; unit 4320 -->

| メンバー名 | 説明 |
|---|---|
| aec_stats | AE統計 |
| rk_aiq_isp_awb_stats2_v3x_t | awb統計 |
| af_stats | AF統計 |

<!-- Source EN PDF p.391; unit 4321 -->

#### 10.4.2  RKAiqAecStats_t {#1042--rkaiqaecstats_t}

<!-- Source EN PDF p.391; unit 4322 -->

【説明】 AEデータ情報を定義します。詳細はAEセクションの機能説明を参照してください。

<!-- Source EN PDF p.391; unit 4323 -->

【定義】

<!-- Source EN PDF p.391; unit 4324 -->

```text
 typedef struct RKAiqAecStats_s {
     RkAiqAecHwStatsRes_t ae_data;
     RKAiqAecExpInfo_t ae_exp;
 } RKAiqAecStats_t;
```

<!-- Source EN PDF p.391; unit 4325 -->

【メンバー】

<!-- Source EN PDF p.391; unit 4326 -->

| メンバー名 | 説明 |
|---|---|
| ae_data | AE モジュールのハードウェア統計 |
| ae_exp | AEモジュールのセンサー露出情報 |

<!-- Source EN PDF p.391; unit 4327 -->

10.4.2.1  RKAiqAecExpInfo_t

<!-- Source EN PDF p.391; unit 4328 -->

【説明】 AEモジュールの露出パラメータ情報

<!-- Source EN PDF p.391; unit 4329 -->

【定義】

<!-- Source EN PDF p.391; unit 4330 -->

```text
 typedef struct RKAiqAecExpInfo_s {
     RkAiqExpParamComb_t LinearExp;
     RkAiqExpParamComb_t HdrExp[3];
     RkAiqIrisParamComb_t Iris;
     uint16_t line_length_pixels;
     uint32_t frame_length_lines;
     float pixel_clock_freq_mhz;
     CISFeature_t CISFeature;
     RKAiqExpI2cParam_t exp_i2c_params;
 } RKAiqAecExpInfo_t;
```

<!-- Source EN PDF p.391; unit 4331 -->

【メンバー】

<!-- Source EN PDF p.392; unit 4332 -->

| メンバー名 | 説明 |
|---|---|
| リニアエキスポ | 実際の値の露出やRK形式の値の登録など、HDR以外のモードの露光パラメータ情報 |
| ハンドブック | HDRモードの露光パラメータ情報、実際の値の露出やRK形式の値登録など、3フレームまでの露光に対応 |
| exp_i2c_params | センサーは、外部のAEスキームで使用される露光レジスタ値パラメータの露光値を登録します |
| line_length_pixels | hts、その値はセンサーの構成シーケンスによって決定されます。 |
| frame_length_lines | vts、その値はセンサーの構成シーケンスによって決まります。 |
| pixel_clock_freq_mhz | pclk、MHz では、センサーの構成順序によって決定される価値 |

<!-- Source EN PDF p.392; unit 4333 -->

【注意事項】

<!-- Source EN PDF p.392; unit 4334 -->

HdrExp は HDR モードの露出パラメータ情報を表し、最大 3TO1 をサポートします。 HDR 2TO1: 添字 0 はショート フレームの露出パラメータを示し、添字 1 はロング フレームの露出パラメータを示し、添字 2 は無効です。 HDR 3TO1: 添字 0 はショート フレームの露光パラメータを示し、添字 1 は中間フレームの露光パラメータを示し、添字 2 はロング フレームの露光パラメータを示します。

<!-- Source EN PDF p.392; unit 4335 -->

10.4.2.1.1 RkAiqExpParamComb_t

<!-- Source EN PDF p.392; unit 4336 -->

【説明】 AEモジュールの露出パラメータ情報詳細

<!-- Source EN PDF p.392; unit 4337 -->

【メンバー】

<!-- Source EN PDF p.392; unit 4338 -->

```text
 typedef struct {
     RkAiqExpRealParam_t exp_real_params; real value
     RkAiqExpSensorParam_t exp_sensor_params;//RK reg value
 } RkAiqExpParamComb_t;
```

<!-- Source EN PDF p.392; unit 4339 -->

| メンバー名 | 説明 |
|---|---|
| exp_real_params | 露光成分の実際の物理値 |
| exp_sensor_params | 露出コンポーネントのセンサーレジスタ値、RK露出設定後 |

<!-- Source EN PDF p.392; unit 4340 -->

```text
 typedef struct RkAiqExpRealParam_s {
     float integration_time;
     float analog_gain;
     float digital_gain;
     float isp_dgain;
     int   iso;
     int   dcg_mode;
 } RkAiqExpRealParam_t;
```

<!-- Source EN PDF p.393; unit 4341 -->

| メンバー名 | 説明 |
|---|---|
| integration_time | 露光積分時間（秒） |
| analog_gain | アナログ ゲイン/センサーの合計ゲインの倍数 |
| digital_gain | センサーのデジタルゲインは、複数のセンサーで1xに設定され、アナログゲインの精度を補正し、全体的なゲイン値がanalog_gainに書かれているとき、 |
| isp_dgain | ISP デジタル ゲイン (倍数) は現在無効であり、デフォルト値は 1x です |
| イソ | ISOは、総利益値が、一定の50回にシステム利益を表し、ISO =合計利得* 50 |
| dcg_mode | デュアル変換ゲイン |

<!-- Source EN PDF p.393; unit 4342 -->

```text
 typedef struct RkAiqExpSensorParam_s {
     unsigned short fine_integration_time;
     unsigned short coarse_integration_time;
     unsigned short analog_gain_code_global;
     unsigned short digital_gain_global;
     unsigned short isp_digital_gain;
 } RkAiqExpSensorParam_t;
```

<!-- Source EN PDF p.393; unit 4343 -->

| メンバー名 | 説明 |
|---|---|
| fine_integration_time | センサーの露出の統合の時間、それは僅かなラインは速度を支えます場合だけ要求されます |
| coarse_integration_time | センサーの露出の統合の時間、列の数に対応するレジスタ値 |
| analog_gain_code_global | センサーのアナログゲインに対応するレジスタ値 |
| digital_gain_global | センサーのデジタルゲインに対応したレジスタ値 |
| isp_digital_gain | ISP デジタル ゲイン レジスタ値、一時的に無効 |

<!-- Source EN PDF p.393; unit 4344 -->

【注意事項】

<!-- Source EN PDF p.393; unit 4345 -->

さまざまなセンサーのデジタル ゲインにはさまざまな効果があり、感度範囲を広げる効果もあれば、アナログ ゲインの精度を補完する効果もあります。したがって、今回はデジタル ゲインは個別にリストされておらず、そのサイズと対応するレジスタ値はすべてアナログ ゲインに組み込まれています。

<!-- Source EN PDF p.393; unit 4346 -->

デュアル変換ゲイン モードには 3 つの状態があり、値 -1 はセンサーが DCG をサポートしていないことを意味し、値 0 は LCG を示し、値 1 は HCG を示します。

<!-- Source EN PDF p.393; unit 4347 -->

10.4.2.1.2 RKAiqExpI2cParam_t

<!-- Source EN PDF p.393; unit 4348 -->

【説明】 AE モジュール I2c 露出パラメータ (一般的にサードパーティ AE で使用されます)

<!-- Source EN PDF p.393; unit 4349 -->

【定義】

<!-- Source EN PDF p.394; unit 4350 -->

```text
 #define MAX_I2CDATA_LEN 64
 typedef struct RKAiqExpI2cParam_s {
     bool           bValid;
     unsigned int   nNumRegs;
     unsigned int   RegAddr[MAX_I2CDATA_LEN];
     unsigned int   AddrByteNum[MAX_I2CDATA_LEN];
     unsigned int   RegValue[MAX_I2CDATA_LEN];
     unsigned int   ValueByteNum[MAX_I2CDATA_LEN];
     unsigned int   DelayFrames[MAX_I2CDATA_LEN];
 } RKAiqExpI2cParam_t;
```

<!-- Source EN PDF p.394; unit 4351 -->

【メンバー】

<!-- Source EN PDF p.394; unit 4352 -->

| メンバー名 | 説明 |
|---|---|
| bValid | I2c パラメータは、ビットを有効化します。RKAiqExpI2cParam_t を使用してレジスタ値(主にサードパーティ AE で使用されます)を設定してください。false: RK 形式のレジスタパラメータを使用して値を登録する |
| nNumRegs | 設定されたレジスタ値の数 |
| アドレスバイト番号 | レジスタアドレスのビット長、最大要素数は64 |
| 正規値 | 最大要素数が 64 のレジスタ値の配列 |
| 値バイト数 | レジスタ値のビット長、最大要素数は64 |
| 遅延フレーム | 最大 64 個のフレームのレジスタ値遅延配列 |

<!-- Source EN PDF p.394; unit 4353 -->

【注意事項】

<!-- Source EN PDF p.394; unit 4354 -->

このレジスタパラメータは、サードパーティの AE アプリケーションが真の場合のみ有効であり、 bValid が真の場合に限り有効です。それ以外の場合は、デフォルトで RkAiqExpParamComb_t の RK 形式のレジスタパラメーターが使用されます。

<!-- Source EN PDF p.394; unit 4355 -->

設定できるレジスタ値の最大数は64です。

<!-- Source EN PDF p.394; unit 4356 -->

10.4.2.1.3 RkAiqIrisParamComb_t

<!-- Source EN PDF p.394; unit 4357 -->

【説明】 AEモジュールの絞りパラメータ

<!-- Source EN PDF p.394; unit 4358 -->

【定義】

<!-- Source EN PDF p.394; unit 4359 -->

```text
 typedef struct {
     RkAiqPIrisParam_t   PIris;
     RkAiqDCIrisParam_t  DCIris;
 } RkAiqIrisParamComb_t;
 typedef struct {
     int            step;
     int            gain;
     bool           update;
 } RkAiqPIrisParam_t;
 typedef struct {
     int        pwmDuty; //percent value,range = 0-100
     bool       update;
 } RkAiqDCIrisParam_t;
```

<!-- Source EN PDF p.395; unit 4360 -->

【メンバー】

<!-- Source EN PDF p.395; unit 4361 -->

| メンバー名 | 子会員 | 説明 |
|---|---|---|
| ピリス | ステップゲインアップデート | Pの開き変数:Pの開きのステップは価値Pの開きのステップ同等の利益価値Pの開きのステップ更新の旗を登録します |
| デイシス | pwmDutyアップデート | DCの開き変数:PWMの義務の周期の価値、価値範囲:1~100 DCの開きの変数更新の旗 |

<!-- Source EN PDF p.395; unit 4362 -->

10.4.2.2  RkAiqAecHwStatsRes_t

<!-- Source EN PDF p.395; unit 4363 -->

【説明】 AEモジュールのハードウェア統計

<!-- Source EN PDF p.395; unit 4364 -->

【定義】

<!-- Source EN PDF p.395; unit 4365 -->

```text
 typedef struct RkAiqAecHwStatsRes_s {
     Aec_Stat_Res_t chn[3];
     Aec_Stat_Res_t extra;
     struct yuvae_stat yuvae;
     struct sihist_stat sihist;
 } RkAiqAecHwStatsRes_t;
```

<!-- Source EN PDF p.395; unit 4366 -->

【メンバー】

<!-- Source EN PDF p.395; unit 4367 -->

| メンバー名 | 説明 |
|---|---|
| chn[3] の | AEモジュールは、生のグラフ(BLCおよびAWB以降)の統計に基づいており、HDRと非HDRモードと互換性があり、HDR 3TO1 S/M / Lまでの統計をサポート |
| エクスクルード | AEモジュールは、生グラフ(Debayerの前に)の統計に基づいており、HDRモードでは、合成フレームの統計情報を表しています。 |
| ユヴァエ | AEモジュールは、ガンマ前のRGB図のブロック情報に基づいています。[3588プラットフォームでサポートされていない] |
| サイヒスト | AEモジュールは、前群馬RGB図のヒストグラム情報に基づいています。 [3588プラットフォームでサポートされていない] |

<!-- Source EN PDF p.395; unit 4368 -->

【注意事項】

<!-- Source EN PDF p.395; unit 4369 -->

Aec_Stat_Res_t chn[3]: HDR Merge モジュールの最初の3つの未加工データパスの統計を表現します。非HDRモードの場合、対応するサブスクリプトは0であり、他のすべてのサブスクリプトは無効です。サブスクリプトが0であるときHDR 2TO1モードは、ショートフレームのデータパス統計量を意味し、サブスクリプト1は長いフレームデータパス統計量を示し、サブスクリプト2は無効です。HDR 3TO1モードでは、サブスクリプトは0フレームのサブスクリプトがデータパスとデータパスを1フレームにし、サブスクリプトは1フレームのサブスクリプトが0フレームのショートファイルです。

<!-- Source EN PDF p.396; unit 4370 -->

統計。 未加工グラフベースの統計モジュールは前にBLC AWBモジュールを持っています、従って未加工ベースの統計量はBLCおよびAWBの利益の価値によって影響されます。 Aec_Stat_Res_tの余分:HDRモードでは、HDRのcompositingの後で未加工グラフの統計量を余分表しています。統計モジュールに前にBLC、AWB、HDRMERGE、TMOおよび他のモジュールが、従ってこのモジュールの統計情報はBLC、ALC、AWB、AWB、およびAWMおよび他のモジュールの付加によって影響されます、AWB、AWB、AWB、およびAWBは、およびAWMおよびAWBの検出されたとき、他のモジュールは、です。

<!-- Source EN PDF p.396; unit 4371 -->

3588 プラットフォームの場合、プレガンマ RGB プロットに基づくブロック情報とヒストグラム情報はサポートされていません。

<!-- Source EN PDF p.396; unit 4372 -->

10.4.2.2.1 Aec_Stat_Res_t

<!-- Source EN PDF p.396; unit 4373 -->

【説明】 AEモジュールは生グラフの統計に基づいています

<!-- Source EN PDF p.396; unit 4374 -->

【定義】

<!-- Source EN PDF p.396; unit 4375 -->

```text
 typedef struct Aec_Stat_Res_s {
     //rawae
     struct rawaebig_stat rawae_big;
     struct rawaelite_stat rawae_lite;
     //rawhist
     struct rawhist_stat rawhist_big;
     struct rawhist_stat rawhist_lite;
 } Aec_Stat_Res_t;
```

<!-- Source EN PDF p.396; unit 4376 -->

【メンバー】

<!-- Source EN PDF p.396; unit 4377 -->

| メンバー名 | 説明 |
|---|---|
| rawae_big | RAW グラフに基づくビッグ モード チャンキング統計 |
| rawae_lite | RAW グラフに基づくライト モードのチャンキング統計 |
| rawhist_big | RAWグラフに基づくBIGモードのヒストグラム統計 |
| rawhist_lite | RAWグラフに基づくライトモードのヒストグラム統計 |

<!-- Source EN PDF p.396; unit 4378 -->

【注意事項】

<!-- Source EN PDF p.396; unit 4379 -->

RAW グラフ統計に基づく BIG モードと LITE モードの違いの詳細については、機能説明モジュールを参照してください。ビッグ モードとライト モードの主な違いは、平均輝度のブロック統計のブロック数と、独立したサブウィンドウの平均輝度統計がサポートされているかどうかであることに注意してください。 RAW プロットに基づく BIG モードと LITE モードのヒストグラム統計は、同じデータ構造を持っています。

<!-- Source EN PDF p.396; unit 4380 -->

3588 プラットフォーム、デフォルトの非 HDR 露出モード、構成 BIG モード (15X15 非スタンドアロン サブウィンドウ)。 HDR 2 フレーム モード、各フレームは BIG モード (15X15 の非独立サブウィンドウ)。 HDR 3 フレーム モード、ショートおよびロング フレーム用の BIG モード (15X15 非スタンドアロン サブウィンドウ)、中フレーム用の LITE モード (5X5 非スタンドアロン サブウィンドウ)

<!-- Source EN PDF p.397; unit 4381 -->

10.4.2.2.2 rawaebig_stat

<!-- Source EN PDF p.397; unit 4382 -->

【説明】 生グラフに基づくビッグモード統計には、15X15 の非独立サブウィンドウの平均 R/G/B 輝度と 4 つの独立サブウィンドウの R/G/B 輝度の合計が含まれます。

<!-- Source EN PDF p.397; unit 4383 -->

【定義】

<!-- Source EN PDF p.397; unit 4384 -->

```text
 struct rawaebig_stat {
     unsigned short channelr_xy[RAWAEBIG_WIN_NUM];
     unsigned short channelg_xy[RAWAEBIG_WIN_NUM];
     unsigned short channelb_xy[RAWAEBIG_WIN_NUM];
     unsigned int   channely_xy[RAWAEBIG_WIN_NUM]; //not HW!
     unsigned long int wndx_sumr[RAWAEBIG_SUBWIN_NUM];
     unsigned long int wndx_sumg[RAWAEBIG_SUBWIN_NUM];
     unsigned long int wndx_sumb[RAWAEBIG_SUBWIN_NUM];
     unsigned short wndx_channelr[RAWAEBIG_SUBWIN_NUM]; //not HW!
     unsigned short wndx_channelg[RAWAEBIG_SUBWIN_NUM]; //not HW!
     unsigned short wndx_channelb[RAWAEBIG_SUBWIN_NUM]; //not HW!
     unsigned char wndx_channely[RAWAEBIG_SUBWIN_NUM]; //not HW!
 };
 #define RAWAEBIG_WIN_NUM    225
 #define RAWAEBIG_SUBWIN_NUM  4
```

<!-- Source EN PDF p.397; unit 4385 -->

【メンバー】

<!-- Source EN PDF p.397; unit 4386 -->

| メンバー名 | 説明 |
|---|---|
| channelr_xy | BIGモード非独立サブウィンドウタイルのRチャンネルの許容情報を意味します。 有効なビットの数: 10bit。 |
| channelg_xy | G-channel は、大きなモードで非独立サブウィンドウブロックの発光情報を意味します。 有効なビットの数: 12bit。 |
| channelb_xy | BIGモード非独立サブウィンドウタイルのBチャネルの平均明るさ情報。 有効なビットの数: 10bit。 |
| wndx_sumr | R チャネルの明るさおよび大きいモード独立したサブウィンドウのための情報。 有効なビットの数: 29bit。 |
| wndx_sumg | G-channel 明るさと BIG モードの独立したサブウィンドウの情報。 有効なビットの数: 32bit。 |
| wndx_sumb | Bチャンネルの明るさとビッグモードで別のサブウィンドウの情報。 有効なビットの数: 29bit。 |

<!-- Source EN PDF p.397; unit 4387 -->

【注意事項】

<!-- Source EN PDF p.397; unit 4388 -->

生グラフに基づくビッグモード統計には、R/G/B 3 チャネルの統計のみが含まれます。Y チャネル統計が必要な場合は、ソフトウェアにコードを追加して、R/G/B 統計値に従って計算できます。

<!-- Source EN PDF p.397; unit 4389 -->

RAW グラフに基づく BIG モード統計には、15X15 の非独立サブウィンドウが含まれます。非独立サブウィンドウには最小サイズ制限があり、必要な最小サイズは 16X4 です。

<!-- Source EN PDF p.398; unit 4390 -->

RAW グラフに基づく BIG モード統計。4 つの独立したサブウィンドウが含まれます。その位置は重複しても重複しなくてもよく、最大サイズ要件は 2k x 1k を超えてはなりません。

<!-- Source EN PDF p.398; unit 4391 -->

channely_xy、wndx_channelr、wndx_channelg、wndx_channelb、および構造のwndx_channelyパラメータは、ソフトウェアによるコードを追加し、ハードウェア統計値に応じて計算する必要がある、すべてのソフトウェア計算パラメータです。

<!-- Source EN PDF p.398; unit 4392 -->

10.4.2.2.3 rawaelite_stat

<!-- Source EN PDF p.398; unit 4393 -->

【説明】 生グラフに基づくライト モード統計には、5X5 の非独立サブウィンドウ ブロック R/G/B 平均輝度が含まれます。

<!-- Source EN PDF p.398; unit 4394 -->

【定義】

<!-- Source EN PDF p.398; unit 4395 -->

```text
 struct rawaelite_stat {
     unsigned short channelr_xy[RAWAELITE_WIN_NUM];
     unsigned short channelg_xy[RAWAELITE_WIN_NUM];
     unsigned short channelb_xy[RAWAELITE_WIN_NUM];
     unsigned int   channely_xy[RAWAELITE_WIN_NUM]; not HW!
 };
 #define RAWAELITE_WIN_NUM  25
```

<!-- Source EN PDF p.398; unit 4396 -->

【メンバー】

<!-- Source EN PDF p.398; unit 4397 -->

| メンバー名 | 説明 |
|---|---|
| channelr_xy | Liteモード 非独立サブウィンドウタイルRチャンネルは、発光情報を意味します。 有効なビットの数: 10bit。 |
| channelg_xy | Liteモード 非独立サブウィンドウタイルgチャネル平均発光情報。 有効なビットの数: 12bit。 |
| channelb_xy | Liteモード 非独立サブウィンドウタイルBチャンネル平均発光情報。 有効なビットの数: 10bit。 |

<!-- Source EN PDF p.398; unit 4398 -->

【注意事項】

<!-- Source EN PDF p.398; unit 4399 -->

生グラフに基づくライト モード統計。5X5 の非独立サブウィンドウ R/G/B 3 チャネル統計のみが含まれます。Y チャネル統計が必要な場合は、R/G/B 統計値に従って計算するコードをソフトウェアに追加できます。非スタンドアロンのサブウィンドウには最小サイズ制限があり、最小サイズ 16X4 が必要です。

<!-- Source EN PDF p.398; unit 4400 -->

構造のchannely_xyは、ハードウェア統計値に応じて計算するために追加する必要があるソフトウェア計算パラメータです。

<!-- Source EN PDF p.398; unit 4401 -->

10.4.2.2.4 rawhist_stat

<!-- Source EN PDF p.398; unit 4402 -->

【説明】 RAWプロットに基づくヒストグラム統計

<!-- Source EN PDF p.398; unit 4403 -->

【定義】

<!-- Source EN PDF p.399; unit 4404 -->

```text
 struct rawhist_stat {
     unsigned int bins[RAWHIST_BIN_N_MAX];
 };
 #define RAWHIST_BIN_N_MAX  256
```

<!-- Source EN PDF p.399; unit 4405 -->

【メンバー】

<!-- Source EN PDF p.399; unit 4406 -->

| メンバー名 | 説明 |
|---|---|
| ビン | ヒストグラムは、合計256セグメントのセグメント化と各セグメントの有効なビット数:28bit |

<!-- Source EN PDF p.399; unit 4407 -->

#### 10.4.3  rk_aiq_isp_awb_stats2_v3x_t {#1043--rk_aiq_isp_awb_stats2_v3x_t}

<!-- Source EN PDF p.399; unit 4408 -->

【説明】 主に白色点統計とチャンキング統計を含むホワイトバランスハードウェア統計を定義します。

<!-- Source EN PDF p.399; unit 4409 -->

白色点統計

<!-- Source EN PDF p.399; unit 4410 -->

メイン ウィンドウの 7 つの光源と 2 つのサイズの白い領域の RGins と BGain の累積値と数を記録します。

<!-- Source EN PDF p.399; unit 4411 -->

サブウィンドウの 4 つの光源と 2 つのサイズの白色領域の RGin と BGin の累積値と数を記録します。

<!-- Source EN PDF p.399; unit 4412 -->

4 UV または XY ドメインの RGin、BGin の累積値と数値の追加ボックス。

<!-- Source EN PDF p.399; unit 4413 -->

白色点輝度ヒストグラム。

<!-- Source EN PDF p.399; unit 4414 -->

チャンキング統計 画像 15x15 ブロック (AWB ブロック図に示すように)、各ブロックのすべての点または白色点の R、G、B の平均値

<!-- Source EN PDF p.399; unit 4415 -->

![オリジナル技術図 - PDF p.399](/docs/rockchip-isp30-development/assets/en-p399-X2080.webp)

<!-- Source EN PDF p.399; unit 4416 -->

図 AWBブロック図

<!-- Source EN PDF p.399; unit 4417 -->

【定義】

<!-- Source EN PDF p.400; unit 4418 -->

```text
 typedef struct rk_aiq_isp_awb_stats2_v3x_s {
     //method1
     rk_aiq_awb_stat_wp_res_light_v201_t light[RK_AIQ_AWB_MAX_WHITEREGIONS_NUM];
     int WpNo2[RK_AIQ_AWB_MAX_WHITEREGIONS_NUM];
     //method2
     rk_aiq_awb_stat_blk_res_v201_t   blockResult[RK_AIQ_AWB_GRID_NUM_TOTAL];
     //window in pixel domain
     rk_aiq_awb_stat_wp_res_light_v201_t
 multiwindowLightResult[RK_AIQ_AWB_MAX_WHITEREGIONS_NUM];
     //window in xy or uv domain
     rk_aiq_awb_stat_wp_res_v201_t
 excWpRangeResult[RK_AIQ_AWB_STAT_WP_RANGE_NUM_V201];
     //wpno histogram
     unsigned int WpNoHist[RK_AIQ_AWB_WP_HIST_BIN_NUM];
 } rk_aiq_isp_awb_stats2_v3x_t;
```

<!-- Source EN PDF p.400; unit 4419 -->

【メンバー】

<!-- Source EN PDF p.400; unit 4420 -->

| メンバー名 | 説明 |
|---|---|
| 照明 | 白いポイント統計は主要な窓の異なった光源、RK_AIQ_AWB_MAX_WHITEREGIONS_NUMの光源までで起因します; |
| ウィップNo2 | XYドメインとUVドメインの交差点の白点数、小数点の無いメインウィンドウ内の異なる光源下にあるUVドメイン。 |
| blockResult | 各ブロックのRGB蓄積イメージは、AWBブロック図に示すように、合計15x15(RK_AIQ_AWB_GRID_NUM_TOTAL)ブロックで均等にチャンクされます。 |
| multiwindowLightResult | 複数のサブウィンドウ内の異なる光源下にあるホワイトポイントの統計(最初の4つの光源のみが記録され、すべての光源は時間分割多重化方式で記録することができます)、4つのサブウィンドウまで |
| excWpRangeResult | excludeWpRangeエリアに落ちる点の統計(excludeWpRangeの4地域のみ)、最大4地域 |
| ウィップノヒスト | ホワイトドットヒストグラム ビン当たりの白い点数、小数点なし。 XY の大きなボックスまたは XY のボックスのホワイトポイントがカウントされているかどうかは、登録 xyRangeTypeForWpHist によって決定されます。 |

<!-- Source EN PDF p.400; unit 4421 -->

【注意事項】

<!-- Source EN PDF p.400; unit 4422 -->

ユーザーがメインウィンドウの全体的な白色点統計結果を取得したい場合、すべての光源下での白色点統計結果を簡単に変換できます。

<!-- Source EN PDF p.401; unit 4423 -->

#### 10.4.4  rk_aiq_awb_stat_wp_res_light_v201_t {#1044--rk_aiq_awb_stat_wp_res_light_v201_t}

<!-- Source EN PDF p.401; unit 4424 -->

【説明】 光源下での白色点統計結果を定義します。

<!-- Source EN PDF p.401; unit 4425 -->

【定義】

<!-- Source EN PDF p.401; unit 4426 -->

```text
 typedef struct rk_aiq_awb_stat_wp_res_light_v201_s {
     rk_aiq_awb_stat_wp_res_v201_t xYType[RK_AIQ_AWB_XY_TYPE_MAX_V201];
 } rk_aiq_awb_stat_wp_res_light_v201_t;
```

<!-- Source EN PDF p.401; unit 4427 -->

【メンバー】

<!-- Source EN PDF p.401; unit 4428 -->

| メンバー名 | 説明 |
|---|---|
| XYタイプ | 光源の下にあるXY箱の白いポイント統計量、RK_AIQ_AWB_XY_TYPE_MAX_V201箱まで、つまり2箱 |

<!-- Source EN PDF p.401; unit 4429 -->

#### 10.4.5  rk_aiq_awb_stat_wp_res_v201_t {#1045--rk_aiq_awb_stat_wp_res_v201_t}

<!-- Source EN PDF p.401; unit 4430 -->

【説明】 光源のXY箱の下にある白色点統計値の定義、白以外の点域での白点非統計結果

<!-- Source EN PDF p.401; unit 4431 -->

【定義】

<!-- Source EN PDF p.401; unit 4432 -->

```text
 typedef struct rk_aiq_awb_stat_wp_res_v201_s {
     long long WpNo;
     long long RgainValue;
     long long BgainValue;
 } rk_aiq_awb_stat_wp_res_v201_t;
```

<!-- Source EN PDF p.401; unit 4433 -->

【メンバー】

<!-- Source EN PDF p.401; unit 4434 -->

| メンバー名 | 説明 |
|---|---|
| WpNo | 白いポイントの数、22ビット整数ビット、10ビット小数点。 WpNo = ISPハードウェア統計ホワイトドット/ 2^10。 |
| 利得値 | 白色点 R チャンネルの累積和、22 ビット整数ビット、小数点以下 10 ビット |
| 価値を得る | 白色点 G チャネルの累積和、22 ビット整数ビット、10 ビットの小数点以下の桁数 |

<!-- Source EN PDF p.402; unit 4435 -->

#### 10.4.6  rk_aiq_awb_stat_blk_res_v201_t {#1046--rk_aiq_awb_stat_blk_res_v201_t}

<!-- Source EN PDF p.402; unit 4436 -->

【説明】 ブロックごとに統計結果を定義します。

<!-- Source EN PDF p.402; unit 4437 -->

blkMeasureMode = = = RK_AIQ_AWB_BLK_STAT_MODE_ALL_V201の場合、記録された結果はブロック内のすべてのポイントの累積合計値です。

<!-- Source EN PDF p.402; unit 4438 -->

blkMeasureMode = = = RK_AIQ_AWB_BLK_STAT_MODE_REALWP_V201の場合、レコードの結果はブロック内のすべての白いポイントの累積的な合計です。

<!-- Source EN PDF p.402; unit 4439 -->

blkMeasureModeがブロックの統計コンテンツを制御するレジスタであるところ。

<!-- Source EN PDF p.402; unit 4440 -->

【定義】

<!-- Source EN PDF p.402; unit 4441 -->

```text
 typedef struct rk_aiq_awb_stat_blk_res_v201_s {
     long long WpNo;
     long long Rvalue;
     long long Gvalue;
     long long Bvalue;
 } rk_aiq_awb_stat_blk_res_v201_t;
```

<!-- Source EN PDF p.402; unit 4442 -->

【メンバー】

<!-- Source EN PDF p.402; unit 4443 -->

| メンバー名 | 説明 |
|---|---|
| WpNo | ブロック内のポイントの数 |
| 右辺値 | ブロック内のすべてのポイント R チャネルの累積 |
| G値 | ブロック内のすべてのポイント RG チャネルの累積 |
| B値 | ブロック内のすべてのポイント RB チャネルの累積と、 |

<!-- Source EN PDF p.402; unit 4444 -->

#### 10.4.7  rk_aiq_af_algo_stat_v30_t {#1047--rk_aiq_af_algo_stat_v30_t}

<!-- Source EN PDF p.402; unit 4445 -->

【説明】 AF統計の定義

<!-- Source EN PDF p.402; unit 4446 -->

【定義】

<!-- Source EN PDF p.402; unit 4447 -->

```text
 typedef struct {
     unsigned int wndb_luma;
     unsigned int wndb_sharpness;
     unsigned int winb_highlit_cnt;
     unsigned int wnda_luma[RKAIQ_RAWAF_SUMDATA_NUM];
     unsigned int wnda_fv_v1[RKAIQ_RAWAF_SUMDATA_NUM];
     unsigned int wnda_fv_v2[RKAIQ_RAWAF_SUMDATA_NUM];
     unsigned int wnda_fv_h1[RKAIQ_RAWAF_SUMDATA_NUM];
     unsigned int wnda_fv_h2[RKAIQ_RAWAF_SUMDATA_NUM];
     unsigned int wina_highlit_cnt[RKAIQ_RAWAF_SUMDATA_NUM];
     unsigned int int_state;
     struct timeval focus_starttim;
     struct timeval focus_endtim;
     struct timeval zoom_starttim;
     struct timeval zoom_endtim;
     int64_t sof_tim;
     int focusCode;
     int zoomCode;
     bool focusCorrection;
     bool zoomCorrection;
     float angleZ;
 } rk_aiq_af_algo_stat_v30_t;
```

<!-- Source EN PDF p.403; unit 4448 -->

【メンバー】

<!-- Source EN PDF p.403; unit 4449 -->

| メンバー名 | 説明 |
|---|---|
| wndb_luma | スタンドアロン ウィンドウの明るさの値、 |
| wndb_sharpness | スタンドアロン ウィンドウの明瞭度の値 |
| winb_highlit_cnt | スタンドアロンウィンドウのハイライトカウント値 |
| wnda_luma | メインウィンドウの下にある15*15のサブウィンドウの明るさの値 |
| wnda_fv_v1 | メイン ウィンドウの下の 15*15 サブウィンドウの V1 明瞭度値 |
| wnda_fv_v2 | メイン ウィンドウの下の 15*15 サブウィンドウの V2 シャープネス値 |
| wnda_fv_h1 | メイン ウィンドウの下の 15*15 サブウィンドウの H1 明瞭度値 |
| wnda_fv_h2 | メイン ウィンドウの下の 15*15 サブウィンドウの H2 クラリティ値 |
| wina_highlit_cnt | メインウィンドウ下の15*15サブウィンドウのハイライトカウント値 |
| int_state | RK AF アルゴリズムが使用されますが、無視できます。 |
| focus_starttim | RK AF アルゴリズムが使用されますが、無視できます。 |
| focus_endtim | RK AF アルゴリズムが使用されますが、無視できます。 |
| zoom_starttim | RK AF アルゴリズムが使用されますが、無視できます。 |
| zoom_endtim | RK AF アルゴリズムが使用されますが、無視できます。 |
| sof_tim | このデータ フレームのフレーム開始時間 (ns) |
| focusCode | RK AF アルゴリズムが使用されますが、無視できます。 |
| zoomCode | RK AF アルゴリズムが使用されますが、無視できます。 |
| focusCorrection | RK AF アルゴリズムが使用されますが、無視できます。 |
| zoomCorrection | RK AF アルゴリズムが使用されますが、無視できます。 |
| angleZ | RK AF アルゴリズムが使用されますが、無視できます。 |

<!-- Source EN PDF p.404; unit 4450 -->

## 11.11.11 デバッグ&FAQ {#11---debug--faq}

<!-- Source EN PDF p.404; unit 4451 -->

### 11.1 バージョン番号の取得方法 {#111---how-to-get-the-version-number}

<!-- Source EN PDF p.404; unit 4452 -->

AIQは、ISPのバージョンリリース日、AIQバージョン、IQパーサーバージョン、各アルゴリズムモジュールのバージョン情報を提供します。

<!-- Source EN PDF p.404; unit 4453 -->

11.1.0.1 短縮バージョン情報の取得

<!-- Source EN PDF p.404; unit 4454 -->

```text
 strings librkaiq.so | grep -w AIQ
 AIQ: v0.1.6
```

<!-- Source EN PDF p.404; unit 4455 -->

11.1.0.2 フルバージョン情報の取得

<!-- Source EN PDF p.404; unit 4456 -->

1\。 SDK の aiq ライブラリはデフォルトでリリース バージョンにコンパイルされるため、これをデバッグ バージョンに変更し、aiq ライブラリを再コンパイルしてデバイスに更新する必要があります。

<!-- Source EN PDF p.404; unit 4457 -->

```text
SDK/external/camera_engine_rkaiq/CMakeLists.txt:
```

<!-- Source EN PDF p.404; unit 4458 -->

```text
if(NOT CMAKE_BUILD_TYPE STREQUAL "Release")
add_definitions(-DBUILD_TYPE_DEBUG)
endif()
```

<!-- Source EN PDF p.404; unit 4459 -->

に変更されました:

<!-- Source EN PDF p.404; unit 4460 -->

```text
#if(NOT CMAKE_BUILD_TYPE STREQUAL "Release")
add_definitions(-DBUILD_TYPE_DEBUG)
#endif()
```

<!-- Source EN PDF p.404; unit 4461 -->

2\。デフォルトの印刷レベルでは、ロードされて実行されている AIQ ライブラリは印刷されません。AIQ バージョン情報を印刷するように xcore モジュールのログ レベルを設定できます。

<!-- Source EN PDF p.404; unit 4462 -->

```text
 export persist_camera_engine_log=0x1000000ff2
```

<!-- Source EN PDF p.404; unit 4463 -->

3\。 AIQ 起動時に印刷されるバージョン情報は次のとおりです。

<!-- Source EN PDF p.404; unit 4464 -->

```text
 ************************** VERSION INFOS **************************
 version release date: 2020-06-05
                  AIQ: v0.1.6
            IQ PARSER: v1.0.0
 RK INTEGRATED ALGO MODULES:
                  AWB: v0.0.9
                  AEC: v0.1.1
                   AF: v0.0.9
                 AHDR: v0.0.9
                  ANR: v0.0.9
               ASHARP: v0.0.9
              ADEHAZE: v0.0.9
               AGAMMA: v0.0.9
               A3DLUT: v0.0.9
                 ABLC: v0.0.9
                 ACCM: v0.0.9
                 ACGC: v0.0.9
                  ACP: v0.0.9
             ADEBAYER: v0.0.1
                ADPCC: v0.0.9
                 AGIC: v0.0.9
                  AIE: v0.0.1
                ALDCH: v0.0.9
                 ALSC: v0.0.9
                 AORB: v0.0.9
                 AR2Y: v0.0.9
                  ASD: v0.0.9
                 AWDR: v0.0.9
 ************************ VERSION INFOS END ************************
```

<!-- Source EN PDF p.405; unit 4465 -->

#### 11.1.1 バージョン番号一致ルールの説明 {#1111--version-number-matching-rule-description}

<!-- Source EN PDF p.405; unit 4466 -->

AIQ と IQ ツールおよび ISP ドライバー間の一致ルールは次のとおりです。

<!-- Source EN PDF p.405; unit 4467 -->

v A . B. C

<!-- Source EN PDF p.405; unit 4468 -->

ここで、B は Base-16 表現で、ビット [0:3] は AIQ と IQ ツールの一致するバージョンを識別し、ビット [4:7] は AIQ と ISP ドライバーの一致するバージョンを識別します。次に例を示します。

<!-- Source EN PDF p.405; unit 4469 -->

ISP ドライバー：v 1. 0x3.0 は AIQ:v1.0x30.0 および AIQ:v1.0x40.0 と一致します。

<!-- Source EN PDF p.405; unit 4470 -->

IQ ツール：v 1. 0x3.0 は AIQ:v1.0x33.0 および AIQ:v1.0x30.0 と一致します。AIQ バージョン番号 C が 0 ではないため、バージョンの不一致がある可能性があります。IQ ツールの一致には、最初に C バージョン番号 0 の AIQ バージョンを使用することをお勧めします。

<!-- Source EN PDF p.405; unit 4471 -->

### 11.2 AIQログ {#112---aiq-log}

<!-- Source EN PDF p.405; unit 4472 -->

#### 11.2.1 概要 {#1121--overview}

<!-- Source EN PDF p.405; unit 4473 -->

AIQ は 64 ビットを使用してすべてのモジュールのログ レベルを表し、各モジュールのビットマップと説明は次のとおりです。

<!-- Source EN PDF p.405; unit 4474 -->

```text
 bit: [63-39]   38      37       36    35   34     33    32    31
 mean:  [U]   [CAMHW][ANALYZER][XCORE][ASD][ACGC][AFEC][AORB][ASHARP]
 bit:  30   29   28     27     26       25      24   23       22
 mean:[AIE][ACP][ACSM][ALDCH][A3DLUT][ADEHAZE][AWDR][AGAMMA][ACCM]
 bit:      21     20    19   18    17    16     15   14  13   12
 mean:[ADEBAYER][AGIC][ALSC][ANR][AHDR][ADPCC][ABLC][AF][AWB][AEC]
 bit:    11-4        3-0
 mean:[sub modules][level]
     [U] means unused now.
     [level] : use 4 bits to define log levels.
     each module log has following ascending levels:
     0: error
     1: warning
     2: info
     3: debug
     4: verbose
     5: low1
     6-7: unused, now the same as debug
     [sub modules] : use bits 4-11 to define the sub modules of each module,
 thespecific meaning of each bit is decided by the module itself. These bitsis
 designed to implement the sub module's log switch.
     [modules] : AEC, AWB, AF ...
     set debug level example:
     eg. set module af log level to debug, and enable all sub modules of af:
     Android:
     setprop persist.vendor.rkisp.log 0x4ff4
     Linux:
     export persist_camera_engine_log=0x4ff4
     And if only want enable the sub module 1 log of af:
     Android:
     setprop persist.vendor.rkisp.log 0x4014
     Linux:
     export persist_camera_engine_log=0x4014
```

<!-- Source EN PDF p.406; unit 4475 -->

上記のように、各モジュールのスイッチレベルは、環境変数 persist_camera_engine_log を Linux 環境に設定することで制御されます。

<!-- Source EN PDF p.407; unit 4476 -->

| モジュール | デバッグログ | 詳細ログ |
|---|---|---|
| AE | 輸出 persist_camera_engine_log=0x1ff3 | 輸出 persist_camera_engine_log=0x1ff4 |
| AWB | 輸出 persist_camera_engine_log=0x2ff3 | 輸出 persist_camera_engine_log=0x2ff4 |
| AF | 輸出 persist_camera_engine_log=0x4ff3 | 輸出 persist_camera_engine_log=0x4ff4 |
| HDR | 輸出 persist_camera_engine_log=0x20ff3 | 輸出 persist_camera_engine_log=0x20ff3 |
| NR | 輸出 persist_camera_engine_log=0x40ff3 | 輸出 persist_camera_engine_log=0x40ff4 |
| かすみ除去 | 輸出 persist_camera_engine_log=0x2000ff3 | 輸出 persist_camera_engine_log=0x2000ff3 |
| シャープ | 輸出 persist_camera_engine_log=0x80000ff3 | 輸出 persist_camera_engine_log=0x80000ff4 |
| CAMHW | 輸出 persist_camera_engine_log=0x4000000ff3 | 輸出 persist_camera_engine_log=0x4000000ff4 |
|  |  |  |
|  |  |  |
|  |  |  |

<!-- Source EN PDF p.407; unit 4477 -->

現在のログ レベルを表示するには、次のコマンドを実行します。

<!-- Source EN PDF p.407; unit 4478 -->

```text
    [root@RV1126_RV1109:/]# echo $persist_camera_engine_log
    0x4014
```

<!-- Source EN PDF p.407; unit 4479 -->

#### 11.2.2 AE {#1122--ae}

<!-- Source EN PDF p.407; unit 4480 -->

11.2.2.1 構成ガイド

<!-- Source EN PDF p.407; unit 4481 -->

| ログレベル | 説明と提案を有効にします |
|---|---|
| エラー | デフォルトで有効 クリティカルエラー |
| インフォメーション | デフォルトではWarnエラーで有効化されていない、アルゴリズムはエラーに対して例外処理を行なう可能性があるため、アルゴリズムは引き続き実行できます。 |
| 情報 | デフォルトでは有効にされていない 基本的なデバッグ情報:フレームバイフレーム出力情報: None イベント情報: 実行状態情報とアルゴリズム内のフレームレート情報は、初期化、解像度の切り替え、設定パラメータの変更時にのみ印刷されます 提案: 実行状態とアルゴリズムのフレームレート値を知るために使用されます |

<!-- Source EN PDF p.408; unit 4482 -->

| ログレベル | 説明と提案を有効にします |
|---|---|
| デリバリー | デフォルトでは有効にしない 基本的なデバッグ情報(インフォレベルに比べると) フレームバイフレーム出力情報:フレーム番号、フレームマッチング露出、フレームマッチングAE統計(画像の明るさ)、および露出結果値イベント情報:提案:イメージの明るさの明滅などのデバッグ問題、連続画像の明るさ、暴露、その他の情報 |
| ヴァーボーズ | デフォルトでは有効にしない 基本的なデバッグ情報(デバッグレベルの増加への相対的な): フレームバイフレーム出力情報:アルゴリズム関連の操作結果情報 イベント情報:提案:一般的に、それは有効ではありません、デバッグレベルが問題を判断できないときに有効です |

<!-- Source EN PDF p.408; unit 4483 -->

| サブモジュールビット | 説明と有効化に関する推奨事項 |
|---|---|
| ビット[4] | AE パラメータ設定の提案に関連するログレベル: IQ または API の設定パラメータを読み込み、ログに従って設定パラメータが正しいかどうかを確認することができます。 |
| ビット[5] | AE情報処理モジュールは、AE統計によると、環境と画像関連の指標を計算するスイッチをログに記録します。 提案:統計値に関連する発光情報を読みます。 |
| ビット[6] | AE 露出計算モジュールのログ スイッチ。 提案:暴露結果に関連する情報を読む |
| ビット[7] | Airisの絞りアルゴリズム、提案:可変的な開きの問題に関連するログレベル。 |
| ビット[8:11] | 空虚 |

<!-- Source EN PDF p.408; unit 4484 -->

11.2.2.2 ログの解釈

<!-- Source EN PDF p.408; unit 4485 -->

スペースの制限により、ここではデバッグ レベル (0x1ff3、AE のすべてのサブモジュールのデバッグ レベル情報に対応) のみが解釈されます。

<!-- Source EN PDF p.408; unit 4486 -->

リニアモード AE LOG

<!-- Source EN PDF p.409; unit 4487 -->

![オリジナル技術図 - PDF p.409](/docs/rockchip-isp30-development/assets/en-p409-X2117.webp)

<!-- Source EN PDF p.409; unit 4488 -->

図 3-1 リニアモード AE ログ

<!-- Source EN PDF p.409; unit 4489 -->

図3-1は、線形モードでAE LOGの例を示します。 ライン1:

<!-- Source EN PDF p.409; unit 4490 -->

```text
Cur-Exp: FrmId=270,gain=0x36a,time=0x576,envChange=0,dcg=-1,pirs=0
```

<!-- Source EN PDF p.409; unit 4491 -->

現在のフレームの露出パラメータ情報。

<!-- Source EN PDF p.409; unit 4492 -->

| メンバー名 | 説明 |
|---|---|
| FrmId | 現在のフレームのフレーム番号 |
| ゲイン | 現在のフレームのセンサー露出ゲイン レジスタ値 |
| 時間 | 現在のフレームのセンサー露出時間レジスタ値 |
| envChange | 周囲の明るさが現在のフレームに突然変わっているかどうか。 0: 周囲の明るさの突然の変更無し; 1: 周囲の明るさの変異 |
| dcg(デック) | 現在のフレームに対応するDCGモード。-1:センサーはDCGモードをサポートしないか、センサー内のDCGモードを切り替える; 0:LCGモード; 1:HCGモード |
| パイル | 電流フレームに対応するp-irisの開きステッピングモータ位置。 Airis 関数が無効な場合、このパラメータは無効で意味がないです。 |

<!-- Source EN PDF p.409; unit 4493 -->

2行目：

<!-- Source EN PDF p.409; unit 4494 -->

```text
Last-Res:FrmId=269,gain=0x356,time=0x576,pirs=0
```

<!-- Source EN PDF p.409; unit 4495 -->

最後の実行AEで設定された新しい露出パラメータは、(1)のものと同じです。ここで繰り返されることはありません。 ライン1とライン2の露光パラメータLOG情報を比べると、新しい露出に合わせているかどうかを知ることができます。つまり、新しい露出が効果を取られたかどうかです。 ライン3:

<!-- Source EN PDF p.409; unit 4496 -->

```text
================================= Linear-AE (enter)===============================
```

<!-- Source EN PDF p.409; unit 4497 -->

AE 制御アルゴリズム モジュールに入ります。Linear-AE は、現在のリニア露出モードが存在することを示します。

<!-- Source EN PDF p.409; unit 4498 -->

4行目：

<!-- Source EN PDF p.409; unit 4499 -->

```text
Framenum=270
```

<!-- Source EN PDF p.409; unit 4500 -->

```text
Cur gain=6.826667,time=0.029987,pirisGain=0,RawMeanluma=29.564444,YuvMeanluma=34.875557,Is Converged=0
```

<!-- Source EN PDF p.410; unit 4501 -->

| メンバー名 | 説明 |
|---|---|
| フレーム番号 | 現在のフレームのフレーム番号 |
| ゲイン | 現在のフレームに対応するセンサー露出ゲイン値 |
| 時間 | 現在のフレームに対応するセンサー露出時間の値 |
| pirisGain | 現行フレームに対応するp-irisの開きの同等のゲイン値。 Airis 関数がオフになっている場合、このパラメータは無効で意味がない。 |
| 生のMeanluma | 現行フレームに対応するDebayerフロントRAW画像の明るさは、AWBゲインが黒色から引き下げられ、多岐にわたる。 |
| ユフメアンラム | 現在のフレームに対応するガンマが明るさを判断するために使用される前のRGB図の明るさは、明るさのデバイザー後のモジュールの影響を判断するために使用されます。 |
| 収束しています | 現行フレームの露出が複雑になっているか。 0: 暴露は収束しません。 1: 暴露は収束しています |

<!-- Source EN PDF p.410; unit 4502 -->

5行目：

<!-- Source EN PDF p.410; unit 4503 -->

```text
AecClmExecute: NewExposure(0.180993) SplitGain(6.033096) SplitIntegrationTime(0.030000) SplitPirisGain(0)
```

<!-- Source EN PDF p.410; unit 4504 -->

| メンバー名 | 説明 |
|---|---|
| 新しい露出 | AE制御アルゴリズムにより導出された新たな露出値 |
| スプリットゲイン | 新しいセンサーの露出ゲイン |
| 分割統合時間 | 新しいセンサーの露出時間 |
| 分割ピリスGain | 新しいP-IRISの開きの同等の利益価値。 Airis 関数がオフになっている場合、このパラメータは無効で意味がない。 |

<!-- Source EN PDF p.410; unit 4505 -->

6 行目:

<!-- Source EN PDF p.410; unit 4506 -->

```text
calc result:SetPoint=22.000000,gain=6.023529,time=0.029987,piris=0,reggain=854,regtime=1398
```

<!-- Source EN PDF p.410; unit 4507 -->

ついに決まった新たな露出

<!-- Source EN PDF p.411; unit 4508 -->

| メンバー名 | 説明 |
|---|---|
| セットポイント | 目標輝度値 |
| ゲイン | 最終的な新しい露出ゲイン値 |
| 時間 | 最終的な新しい露出時間の値 |
| パイリス | 最終的な新しいP-IRISの開きの同等の利益価値。 Airis 関数がオフになっている場合、このパラメータは無効で意味がない。 |
| 取り戻す | 最終的な新しい露出ゲイン値に対応するレジスタ値 |
| 登録時間 | 最終的な新しい露光時間値に対応するレジスタ値 |

<!-- Source EN PDF p.411; unit 4509 -->

要約では、現在のフレームのRAWMeanLumaの明るさと対応するターゲットの明るさのセットポイントを知ることができます。 対象の明るさで画像の明るさを比較することで、新しい露出を計算します。 HDRモード AE LOG:

<!-- Source EN PDF p.411; unit 4510 -->

![オリジナル技術図 - PDF p.411](/docs/rockchip-isp30-development/assets/en-p411-X2122.webp)

<!-- Source EN PDF p.411; unit 4511 -->

図 3-2 HDR モード AE LOG

<!-- Source EN PDF p.411; unit 4512 -->

行 1:

<!-- Source EN PDF p.411; unit 4513 -->

```text
Cur-Exp: FrmId=22,S-gain=0x0,S-time=0x2b6,M-gain=0xb,M-time=0x1a5e,L-gain=0x0,L- time=0x0,envChange=1,dcg=-1--1--1,Piris=0
```

<!-- Source EN PDF p.411; unit 4514 -->

現在のフレームの露出パラメータ情報。

<!-- Source EN PDF p.412; unit 4515 -->

| メンバー名 | 説明 |
|---|---|
| FrmId | 現在のフレームのフレーム番号 |
| s/m/l-gain(スイム) | センサー露出ゲインは、現在のHDRの各フレームに対応する値を登録します。 S/M は HDR 2 フレーム モードで有効です; HDR 3 フレーム モードでは、S/M/L は両方有効です |
| S/M/L 時間の | センサーの露出時間は、現在のHDRの各フレームに値を登録します。 S/M は HDR 2 フレーム モードで有効です; HDR 3 フレーム モードでは、S/M/L は両方有効です |
| envChange | 周囲の明るさが現在のフレームに突然変わっているかどうか。 0: 周囲の明るさの突然の変更無し; 1: 周囲の明るさの変異 |
| dcg(デック) | 現行フレームに対応したDCGモードは、3つのショート、中型、ロングフレームに対応しています。 HDR 2フレームモードでは、それぞれショートフレームとロングフレームのDCGモードを表す最初の2つの値が有効です。 HDR 3フレームモードでは、3つの値はショート、中、および長いDCGモードを表します。 -1:センサーはDCGモードをサポートしないか、センサー内のDCGモードを切り替えることはありません。 0: LCGモード; 1: HCGモード |
| パイル | 電流フレームに対応するp-irisの開きステッピングモータ位置。 Airis 関数が無効な場合、このパラメータは無効で意味がないです。 |

<!-- Source EN PDF p.412; unit 4516 -->

行 2:

<!-- Source EN PDF p.412; unit 4517 -->

```text
Last-Res:FrmId=20,S-gain=0x5,S-time=0x8ca,M-gain=0x11,M-time=0x1a5e,L-gain=0x0,L- time=0x0
```

<!-- Source EN PDF p.412; unit 4518 -->

最後に実行した AE によって設定された新しい露出パラメータは (1) のものと一部同じであるため、ここでは繰り返しません。 Line1 と Line2 の露出パラメータ LOG 情報を比較することで、現在の露出が新しい露出と一致しているかどうか、つまり新しい露出が有効になっているかどうかを知ることができます。

<!-- Source EN PDF p.412; unit 4519 -->

行 3:

<!-- Source EN PDF p.412; unit 4520 -->

```text
================================= HDR-AE (enter)===============================
```

<!-- Source EN PDF p.412; unit 4521 -->

AE 制御アルゴリズム モジュールに入ります。HDR-AE は、現在の HDR 露出モードが存在することを示します。

<!-- Source EN PDF p.412; unit 4522 -->

行 4:

<!-- Source EN PDF p.412; unit 4523 -->

```text
AecRun: SMeanLuma=9.342692, MMeanLuma=37.698597,LMeanLuma=0.000000,TmoMeanluma=37.571430,Isconverged=0,Longfr m=0
```

<!-- Source EN PDF p.413; unit 4524 -->

| メンバー名 | 説明 |
|---|---|
| S/M/LMeanLuma(ムン) | 現在のHDRの各フレームの平均的な輝度。 S/M は HDR 2 フレーム モードで有効です。 HDR 3 フレーム モードでは、S/M/L のどちらでも有効です。 |
| TmoMeanluma | 現在のフレームにおける TMO モジュールの平均輝度出力。 |
| シェア | 現行のHDRコンバージのフレームの露出が異なります。 0: 露出は収束しません; 1: 万博は収束しています。 |
| ロングフム | 現行フレームのロングフレームモード状態。 0: 長いフレーム モードは消えます; 1: 長いフレーム モードはあります。 |

<!-- Source EN PDF p.413; unit 4525 -->

5行目：

<!-- Source EN PDF p.413; unit 4526 -->

```text
Framenum=22 Cur Piris=0, Sgain=1.000000,Stime=0.002570,mgain=1.462177,mtime=0.025000,lgain=1.000000,ltime=0.000000
```

<!-- Source EN PDF p.413; unit 4527 -->

| メンバー名 | 説明 |
|---|---|
| フレーム番号 | 現在のフレームのフレーム番号。 |
| s/m/lgainの | センサーの露出はフレームに相当する価値を得ます。 HDR 2フレームモードでは、s/m が有効です。HDR 3フレームモードでは、s/m/l の両方が有効です。 |
| s/m/ltimeの | センサーの露出時間値が現在のフレームに対応します。 HDR 2フレームモードでは、s/m が有効です。HDR 3フレームモードでは、s/m/l の両方が有効です。 |
| パイリス | 現行フレームに対応するp-irisの開きの同等のゲイン値。 Airis 関数が無効な場合、このパラメータは無効で意味がないです。 |

<!-- Source EN PDF p.413; unit 4528 -->

6 行目:

<!-- Source EN PDF p.413; unit 4529 -->

```text
S-HighLightLuma=197.250000,S-Target=100.000000,S-GlobalLuma=9.342692,S-Target=19.959433
```

<!-- Source EN PDF p.413; unit 4530 -->

ショートフレーム制御アルゴリズムLOG

<!-- Source EN PDF p.413; unit 4531 -->

| メンバー名 | 説明 |
|---|---|
| S-ハイライトルマ | 現在のショートフレームのハイライトされた領域の明るさ。 |
| Sターゲット | 現在のショートフレームのハイライトされた領域の目標の明るさ。 |
| S-グローバルルマ | 現在のショート フレーム グローバル エリアの平均輝度。 |
| Sターゲット | 現在のショートフレームグローバルエリアの目標輝度。 |

<!-- Source EN PDF p.413; unit 4532 -->

7行目:

<!-- Source EN PDF p.413; unit 4533 -->

```text
L-LowLightLuma=29.626642,L-Target=48.572094,L-GlobalLuma=37.698597,L-Target=77.620155
```

<!-- Source EN PDF p.413; unit 4534 -->

ロングフレーム制御アルゴリズムLOG

<!-- Source EN PDF p.414; unit 4535 -->

| メンバー名 | 説明 |
|---|---|
| L-LowLightルマ | 現在のロングフレーム暗部輝度 |
| Lターゲット | 現在のロングフレームの暗い領域の目標輝度。 |
| L-グローバルルマ | 現在のロングフレームのグローバルエリアの平均輝度。 |
| Lターゲット | 現在のロングフレームグローバルエリアの目標輝度。 |

<!-- Source EN PDF p.414; unit 4536 -->

8行目:

<!-- Source EN PDF p.414; unit 4537 -->

```text
calc result:piris=0,sgain=1.000000,stime=0.005081,mgain=1.862087,mtime=0.025000,lgain=0.000000,lti me=0.000000
```

<!-- Source EN PDF p.414; unit 4538 -->

AEはアルゴリズムによって出力される露出結果を制御します

<!-- Source EN PDF p.414; unit 4539 -->

| メンバー名 | 説明 |
|---|---|
| s/m/lgainの | 最終センサーの露出の利益の価値。 HDR 2フレームモードでは、s/m が有効です。HDR 3フレームモードでは、s/m/l の両方が有効です。 |
| s/m/ltimeの | 最終センサーの露出時間値。 HDR 2フレームモードでは、s/m が有効です。HDR 3フレームモードでは、s/m/l の両方が有効です。 |
| パイリス | 最終新しいP-IRISの開きは利益価値と等しいです。 Airis 関数が無効な場合、このパラメータは無効で意味がないです。 |

<!-- Source EN PDF p.414; unit 4540 -->

#### 11.2.3 AWB {#1123--awb}

<!-- Source EN PDF p.414; unit 4541 -->

11.2.3.1 構成ガイド

<!-- Source EN PDF p.414; unit 4542 -->

| ログレベル | 説明と有効化に関する推奨事項 |
|---|---|
| エラー | デフォルトで有効 クリティカルエラー |
| インフォメーション | デフォルトで有効にされる警告エラー、内部で例外処理が含まれている可能性があります。 |
| 情報 | デフォルトでは有効にされていない基本的なデバッグ情報:フレームバイフレーム出力情報: wbgain結果イベント情報:提案: |

<!-- Source EN PDF p.415; unit 4543 -->

| ログレベル | 説明と有効化に関する推奨事項 |
|---|---|
| デバッグ | デフォルトでは有効にしない 基本的なデバッグ情報(情報レベルの増加への相対的な): フレーム出力情報: 白いバランスのコンバージェンスの状態、周囲の明るさ、白いポイントの数、合計色温度情報、高い確率で最初の4つの光源の確率、等 イベント情報: AWS APIが推薦と呼ばれる後に関連する属性情報は印刷されます:出力ログのサイズに限界があるとき、このレベルはデバッグのための主ログ情報を得るために使用することができます |
| ヴァーボーズ | デフォルトでは有効にしない 基本的なデバッグ情報(デバッグレベルの増加への相対的な): フレームバイフレーム出力情報:各光源の白点統計(白残高増加、白点数)、および戦略関連の中間結果、等 イベント情報:提案:デバッグのための完全なログをキャッチするためにこのレベルを使用することをお勧めします |

<!-- Source EN PDF p.415; unit 4544 -->

| サブモジュールビット | 説明と有効化に関する推奨事項 |
|---|---|
| ビット[4:11] | 空虚 |

<!-- Source EN PDF p.415; unit 4545 -->

11.2.3.2 ログの解釈

<!-- Source EN PDF p.415; unit 4546 -->

参照してください。《Rockchip_Color_Optimization_Guide_ISP2x_CN》

<!-- Source EN PDF p.415; unit 4547 -->

#### 11.2.4 AF {#1124--af}

<!-- Source EN PDF p.415; unit 4548 -->

11.2.4.1 構成ガイド

<!-- Source EN PDF p.415; unit 4549 -->

| ログレベル | 説明と有効化に関する推奨事項 |
|---|---|
| エラー | デフォルトで有効 クリティカルエラー |
| インフォメーション | デフォルトではWarnエラーで有効化されていないため、内部で例外処理が行われる場合があります。 |
| 情報 | デフォルトでは有効にされていない 基本的なデバッグ情報: フレームバイフレーム出力情報:フォーカス検索アルゴリズムの最終結果 イベント情報:提案: |

<!-- Source EN PDF p.416; unit 4550 -->

| ログレベル | 説明と有効化に関する推奨事項 |
|---|---|
| デバッグ | デフォルトでは有効にしない 基本的なデバッグ情報(インフォレベルに比べると) フレームバイフレーム出力情報: FV統計値、運動位置情報 イベント情報:フォーカストリガー、クリアポジション検索、ズーム、フォーカスフォロー、フォーカス提案: このレベルのデバッグの完全なログをキャッチすることをお勧めします |
| ヴァーボーズ | デフォルトでは有効にしない 基本的なデバッグ情報 (デバッグレベルの増加への相対的な) : なし フレームバイフレーム出力情報: イベント情報: 推奨:なし |

<!-- Source EN PDF p.416; unit 4551 -->

| サブモジュールビット | 説明と有効化に関する推奨事項 |
|---|---|
| ビット[4:11] | 空虚 |

<!-- Source EN PDF p.416; unit 4552 -->

11.2.4.2 ログの解釈

<!-- Source EN PDF p.416; unit 4553 -->

#### 11.2.5 マージ {#1125--merge}

<!-- Source EN PDF p.416; unit 4554 -->

11.2.5.1 構成ガイド

<!-- Source EN PDF p.416; unit 4555 -->

| ログレベル | 説明と有効化に関する推奨事項 |
|---|---|
| 情報 | デフォルトでは有効にされていない 基本的なデバッグ情報: フレームバイフレーム出力情報: まだ使用されていない イベント情報: 未使用の提案: 中断 |
| デバッグ | デフォルトでは有効にされていない基本的なデバッグ情報:フレームバイフレーム出力情報:マージデバッグ情報イベント情報:まだ提案を使用していません:画面の明るさが期待を満たしていないとき、またはTMOが期待を満たしていない場合、またはコントラスト比はTMOがTMO後に十分ではありません |
| ヴァーボーズ | デフォルトでは有効にされていない 基本的なデバッグ情報 (Verbose の評価に比類する) フレームバイフレーム出力情報: Merge 露出関連情報 イベント情報: まだ提案: 画面がフラッシュされるとき、 RK のスタッフがデバッグを使用するときに TMO がオンになっている AE ログから確認 |

<!-- Source EN PDF p.417; unit 4556 -->

| サブモジュールビット | 説明と有効化に関する推奨事項 |
|---|---|
| ビット[4:11] | 空虚 |

<!-- Source EN PDF p.417; unit 4557 -->

11.2.5.2 ログの解釈

<!-- Source EN PDF p.417; unit 4558 -->

モードがリニアの場合、マージ ログ レベルは次のようになります。

<!-- Source EN PDF p.417; unit 4559 -->

![オリジナル技術図 — PDF p.417](/docs/rockchip-isp30-development/assets/en-p417-X2143.webp)

<!-- Source EN PDF p.417; unit 4560 -->

モードが HDR でベース フレームが長い場合、マージ ログ レベルは 10000000ff3 になります。

<!-- Source EN PDF p.417; unit 4561 -->

![オリジナル技術図 — PDF p.417](/docs/rockchip-isp30-development/assets/en-p417-X2144.webp)

<!-- Source EN PDF p.418; unit 4562 -->

| 名前 | 説明 |
|---|---|
| フレームID | フレーム番号 |
| HDRフレーム番号 | HDR フレーム数 |
| ロングフレームモード | ロングフレームモードスイッチ、0：オフ、1：オン |
| MergeApiMode | APIパターン |
| 環境Lv | 周囲の明るさ |
| 移動係数 | 運動変数 |
| バイパス | 現在のフレームのバイパス スイッチ、0: オフ、1: オン |
| ベースフレーム | ベースフレームモード、0: ロングフレームモード、1: ショートフレームモード |
| OECurve_smooth | 電流フレームの勾配がカーブをオーバーロードし、値範囲[0,200]はJSON内のパラメータの逆正規化によって200係数で得られます。 |
| OECurve_offset | 現在のフレームの露出オーバー カーブのオフセット値 (範囲は [108,280])。 |
| MDCurveMS_smooth | 現行フレームのフレームとショートフレームの間にあるモーションカーブの斜面は、200の係数を持つJSON内のパラメータの逆正規化によって得られる値範囲[0,200]です。 |
| MDCurveMS_offset | モーションカーブのオフセット値とフレームのショートフレームは、JSON内のパラメータの逆正規化で100係数で得られる[0.26,100]の範囲にある。 |
| MDCurveLM_smooth | 現在のフレームの長さ枠と中間フレーム間の動きのカーブの斜面は、値範囲は[0,200]で、JSONのパラメータの逆正規化によって得られる、200係数。 |
| MDCurveLM_offset | 現在のフレームの長さ枠と中間フレーム間のモーションカーブオフセット値は、JSON のパラメータの逆正規化によって得られる [0.26,100] の範囲にある。 |

<!-- Source EN PDF p.418; unit 4563 -->

モードが HDR でベース フレームが短い場合、マージ ログ レベルは 10000000ff3 になります。

<!-- Source EN PDF p.418; unit 4564 -->

![オリジナル技術図 — PDF p.418](/docs/rockchip-isp30-development/assets/en-p418-X2148.webp)

<!-- Source EN PDF p.419; unit 4565 -->

| 名前 | 説明 |
|---|---|
| フレームID | フレーム番号 |
| HDRフレーム番号 | HDR フレーム数 |
| ロングフレームモード | ロングフレームモードスイッチ、0：オフ、1：オン |
| MergeApiMode | APIパターン |
| 環境Lv | 周囲の明るさ |
| 移動係数 | 運動変数 |
| バイパス | 現在のフレームのバイパス スイッチ、0: オフ、1: オン |
| ベースフレーム | ベースフレームモード、0: ロングフレームモード、1: ショートフレームモード |
| OECurve_smooth | 電流フレームの勾配がカーブをオーバーロードし、値範囲[0,200]はJSON内のパラメータの逆正規化によって200係数で得られます。 |
| OECurve_offset | 現在のフレームの露出オーバー カーブのオフセット値 (範囲は [108,280])。 |
| MDCurve_Coef | 現在のフレーム制御係数、値範囲[0,1]、デフォルト値は0.05で、精度は0.0001です。 |
| MDCurve_ms_thd0 | 現在のフレームのショートフレームの制御係数は[0,1]の範囲にあり、デフォルト値は0.0で、精度は0.1です。 |
| MDCurve_lm_thd0 | 現行フレームの長さのフレーム制御係数は、範囲[0,1]にあり、デフォルト値は0.0で、精度は0.1です。 |

<!-- Source EN PDF p.419; unit 4566 -->

#### 11.2.6 DRC {#1126--drc}

<!-- Source EN PDF p.419; unit 4567 -->

11.2.6.1 構成ガイド

<!-- Source EN PDF p.419; unit 4568 -->

| ログレベル | 説明と有効化に関する推奨事項 |
|---|---|
| 情報 | デフォルトでは有効にされていない 基本的なデバッグ情報: フレームバイフレーム出力情報: まだ使用されていない イベント情報: 未使用の提案: 中断 |
| デバッグ | デフォルトでは有効にされていない基本的なデバッグ情報:フレームバイフレーム出力情報: DRC デバッグ情報 イベント情報: まだ推奨されていません: 画像を明るさが期待を満たしていないとき、または TMO のコントラスト比は TMO が十分な後ではありません |

<!-- Source EN PDF p.420; unit 4569 -->

| ログレベル | 説明と有効化に関する推奨事項 |
|---|---|
| ヴァーボーズ | デフォルトでは有効にされていない 基本的なデバッグ情報 (Verbose の評価に比類する) : フレームバイフレーム出力情報: DRC 露出関連情報 イベント情報: まだ提案を使用していません: スクリーンが点滅するとき、 RK のスタッフがデバッグを使用するときに TMO がオンになっている AE ログから確認します |

<!-- Source EN PDF p.420; unit 4570 -->

| サブモジュールビット | 説明と有効化に関する推奨事項 |
|---|---|
| ビット[4:11] | 空虚 |

<!-- Source EN PDF p.420; unit 4571 -->

11.2.6.2 ログの解釈

<!-- Source EN PDF p.420; unit 4572 -->

DRCログレベルが20ff3の場合

<!-- Source EN PDF p.420; unit 4573 -->

![オリジナル技術図 - PDF p.420](/docs/rockchip-isp30-development/assets/en-p420-X2155.webp)

<!-- Source EN PDF p.421; unit 4574 -->

| 名前 | 説明 |
|---|---|
| フレームID | フレーム番号 |
| HDRフレーム番号 | HDR フレーム数 |
| ロングフレームモード | ロングフレームモードスイッチ、0：オフ、1：オン |
| DRCApiモード | APIパターン |
| 環境Lv | 周囲の明るさ |
| バイパス | 現在のフレームのバイパス スイッチ、0: オフ、1: オン |
| 有効にする | DRCスイッチ |
| ドクターゲイン | 現在のフレームの DRC ブロック ゲイン、値の範囲 [1,8]。 |
| アルファ | 現在のフレームの DrcGain Alpha 値、値の範囲は [0,1]。 |
| クリップ | 現在のフレームの DrcGain Clip 値、値の範囲は [0,64]。 |
| 強さ | 現在のフレームの HiLight ハイライト領域の詳細、値の範囲は [0,1]。 |
| 圧縮モード | 現在のフレームの CompressSetting モード。 |
| ローカルウェイト | 現在のフレームのローカル重量, 値範囲 [0, 1], 0:Global, 1: すべてのローカル, デフォルト値 0. |
| LocalAutoEnable | 現在のフレームは自動的に LocalWeit スイッチで、値範囲は [0,1] で、デフォルト値は 1 で、精度は 1 です。 |
| LocalAutoWeit | 現在のフレームは、自動的に LocalWeit 値を持ち、値範囲は [0,1] で、デフォルト値は 0.4 で、精度は 0.01 です。 |
| グローバルコントラスト | 現在のフレームのグローバルコントラスト比、値範囲[0,1]、デフォルト値は0で、精度は0.01です。 |
| LoLitコントラスト | ボリューム領域の低域の現在のフレームのコントラスト比は、値範囲は[0,1]で、デフォルト値は0であり、精度は0.01です。 |

<!-- Source EN PDF p.421; unit 4575 -->

#### 11.2.7 NR&シャープ {#1127--nrsharp}

<!-- Source EN PDF p.421; unit 4576 -->

11.2.7.1 構成ガイド

<!-- Source EN PDF p.421; unit 4577 -->

| ログレベル | 説明と有効化に関する推奨事項 |
|---|---|
| エラー | デフォルトで有効 基本的なデバッグ情報:フレーム出力情報によるフレーム:ソフトウェアがイベント情報をクラッシュする原因となるプリントの重要なエラー:まだ使用していません 推奨:Turn に |

<!-- Source EN PDF p.422; unit 4578 -->

| ログレベル | 説明と有効化に関する推奨事項 |
|---|---|
| 情報 | デフォルトでは有効にしない 基本的なデバッグ情報:フレームバイフレーム出力情報:すべての関数呼び出し情報、印刷されたレジスタ値はありません。 詳細情報全般。 イベント情報: 未推奨: 効果が異常でエラーがないときにこの項目をオンにすることはお勧めしません。 一般的に、ioコマンドを使用してレジスタ値を印刷することをお勧めします。 |
| デバッグ | デフォルトでは有効にしない 基本デバッグ情報(情報レベルの増加への相対的な): フレームバイフレーム出力情報:レジスタ値印刷を含むすべての関数呼び出し情報、値の印刷情報を登録する イベント情報: 未推奨: 効果に重大なエラーがある場合、これを有効にして、それを rk デバッグ使用に提供することをお勧めします。 |

<!-- Source EN PDF p.422; unit 4579 -->

| サブモジュールビット | 説明と有効化に関する推奨事項 |
|---|---|
| ビット[4:11] | 空虚 |

<!-- Source EN PDF p.422; unit 4580 -->

11.2.7.2 ログの解釈

<!-- Source EN PDF p.422; unit 4581 -->

#### 11.2.8 Dhz&Ehz {#1128--dhzehz}

<!-- Source EN PDF p.422; unit 4582 -->

11.2.8.1 構成ガイド

<!-- Source EN PDF p.422; unit 4583 -->

| ログレベル | 説明と有効化に関する推奨事項 |
|---|---|
| 情報 | デフォルトでは有効にされていない 基本的なデバッグ情報: フレームバイフレーム出力情報: まだ使用されていない イベント情報: 未使用の提案: |
| デバッグ | デフォルトでは有効にしない 基本的なデバッグ情報 (情報レベルの増加への相対的な): フレームバイフレーム出力情報: DHZ &amp; Ehz デバッグ情報 イベント情報: 提案: |

<!-- Source EN PDF p.423; unit 4584 -->

| ログレベル | 説明と有効化に関する推奨事項 |
|---|---|
| ヴァーボーズ | デフォルトでは有効にしない 基本的なデバッグ情報 (Verbose の評価に相対的に増加): フレームバイフレーム出力情報: まだイベント情報を使用していません: 未使用の提案: |

<!-- Source EN PDF p.423; unit 4585 -->

| サブモジュールビット | 説明と有効化に関する推奨事項 |
|---|---|
| ビット[4:11] | 空虚 |

<!-- Source EN PDF p.423; unit 4586 -->

11.2.8.2 ログの解釈

<!-- Source EN PDF p.423; unit 4587 -->

強化機能が有効な場合、かすみ除去ログ レベルは 2000ff3 です。

<!-- Source EN PDF p.423; unit 4588 -->

![オリジナル技術図 — PDF p.423](/docs/rockchip-isp30-development/assets/en-p423-X2168.webp)

<!-- Source EN PDF p.423; unit 4589 -->

| 名前 | 説明 |
|---|---|
| フレームID | フレーム番号 |
| byPassProc | 現在のフレームのバイパス スイッチ、0: オフ、1: オン |
| ISO | ISO |
| かすみ除去モジュール ja | かすみ除去モジュールスイッチ |
| かすみ除去 | かすみ除去機能スイッチ |
| エンハンス | 拡張機能スイッチ |
| 履歴 | ヒスト機能スイッチ |
| 環境Lv | 現在のフレームの周囲の明るさ |
| enhance_value | 現在のフレームは、一般的なコントラスト力、値範囲[0,16]、推奨範囲[1,2]を持っています。 |
| enhance_chroma | 現行フレームの染色性、値範囲[0,16]、推奨範囲[1,2]の調整パラメータを強化しました。 |
| enhance_value_reg | 現在のフレームには、一般的なコントラスト力の登録値があります。 |
| enhance_chroma_reg | 現行フレームのクロマチティティに対する強化された調整パラメータの REG 値。 |

<!-- Source EN PDF p.423; unit 4590 -->

Dehaze 機能が有効で、cfg_alpha=0 の場合、Dehaze ログレベルは 2000ff3 です。

<!-- Source EN PDF p.424; unit 4591 -->

![オリジナル技術図 — PDF p.424](/docs/rockchip-isp30-development/assets/en-p424-X2172.webp)

<!-- Source EN PDF p.424; unit 4592 -->

| 名前 | 説明 |
|---|---|
| フレームID | フレーム番号 |
| byPassProc | 現在のフレームのバイパス スイッチ、0: オフ、1: オン |
| ISO | ISO |
| かすみ除去モジュール ja | かすみ除去モジュールスイッチ |
| かすみ除去 | かすみ除去機能スイッチ |
| エンハンス | 拡張機能スイッチ |
| 履歴 | ヒスト機能スイッチ |
| cfg_alpha | ソフトウェア構成の割合、値の範囲は [0,1]、デフォルト値は 1、精度は 0.01 です。 |
| 環境Lv | 現在のフレームの周囲の明るさ |
| air_max | 現在のフレームのAIRの適応の最大限界、値範囲[230,250]、デフォルト値は250です。 |
| air_min | 現在のフレームの最小値制限 AIR の適応、値範囲 [230, 250] 、デフォルト値は 200 です。 |
| tmax_base | 現在のフレームtmaxの適応ベース値、デフォルト125、対応する構成は次のとおりです。 200 (131)、210 (125)、220 (119)、230 (114)、240 (109)、250 (105)、推奨131-105 |
| wt_max | 現在のフレームの wt の適応の最大値の制限、値範囲 [0.75, 0.9] は、デフォルト値は 0.9 です。 |

<!-- Source EN PDF p.424; unit 4593 -->

Dehaze 機能が有効化され、cfg_alpha=1 が、Dehaze ログレベルは 2000ff3 です。

<!-- Source EN PDF p.424; unit 4594 -->

![オリジナル技術図 — PDF p.424](/docs/rockchip-isp30-development/assets/en-p424-X2173.webp)

<!-- Source EN PDF p.425; unit 4595 -->

| 名前 | 説明 |
|---|---|
| フレームID | フレーム番号 |
| byPassProc | 現在のフレームのバイパス スイッチ、0: オフ、1: オン |
| ISO | ISO |
| かすみ除去モジュール ja | かすみ除去モジュールスイッチ |
| かすみ除去 | かすみ除去機能スイッチ |
| エンハンス | 拡張機能スイッチ |
| 履歴 | ヒスト機能スイッチ |
| cfg_alpha | ソフトウェア構成の割合、値の範囲は [0,1]、デフォルト値は 1、精度は 0.01 です。 |
| 環境Lv | 現在のフレームの周囲の明るさ |
| cfg_air | 現在のフレームソフトウェアは、空気、大気光係数、値範囲[0, 255]、デフォルト値210を設定します。 |
| cfg_tmax | 現在のフレームソフトウェアは、tmax を構成し、デハゼの最大値、値範囲 [0, 1] を構成し、デフォルト値は 0.2 です。 |
| cfg_wt | 現在のフレームソフトウェアは、wt、イメージのデハズ力、値範囲[0, 1]、デフォルト値0.8を設定します。 |

<!-- Source EN PDF p.425; unit 4596 -->

ヒスト機能が有効な場合、かすみ除去ログレベルは 2000ff3 です。

<!-- Source EN PDF p.425; unit 4597 -->

![オリジナル技術図 - PDF p.425](/docs/rockchip-isp30-development/assets/en-p425-X2176.webp)

<!-- Source EN PDF p.426; unit 4598 -->

| 名前 | 説明 |
|---|---|
| フレームID | フレーム番号 |
| byPassProc | 現在のフレームのバイパス スイッチ、0: オフ、1: オン |
| ISO | ISO |
| かすみ除去モジュール ja | かすみ除去モジュールスイッチ |
| かすみ除去 | かすみ除去機能スイッチ |
| エンハンス | 拡張機能スイッチ |
| 履歴 | ヒスト機能スイッチ |
| cfg_alpha | ソフトウェア構成の割合、値の範囲は [0,1]、デフォルト値は 1、精度は 0.01 です。 |
| 環境Lv | 現在のフレームの周囲の明るさ |
| hist_para_en | 現在のフレームのヒストグラム ストレッチ コントロール スイッチ。 |
| hist_gratio | 現行フレームヒストグラムストレッチマルチプライヤー、ヒストグラムイコライゼーション制御係数、値範囲[0, 32]。 |
| hist_th_off | デフォルト値は64です。現在のフレームのヒストグラム統計閾値、値範囲[0, 255]、 |
| hist_k | 現在のフレームのヒストグラムの適応閾値拡大、値範囲[0, 7]、デフォルト値2。 |
| hist_min | 初期値のヒストグラム統計閾値の最小値、値範囲[0,2]、デフォルト値は0.016です。 |
| hist_scale | 現在のフレームのヒストグラム等化制御係数。値の範囲は [0, 32]。 |
| cfg_gratio | 現在のフレームソフトウェアは、ヒストグラムストレッチマルチプライヤーとヒストグラムイコライゼーション制御係数、値範囲[0, 32]を設定します。 |

<!-- Source EN PDF p.426; unit 4599 -->

#### 11.2.9 カムHW {#1129--camhw}

<!-- Source EN PDF p.426; unit 4600 -->

11.2.9.1 構成ガイド

<!-- Source EN PDF p.426; unit 4601 -->

| ログレベル | 説明と有効化に関する推奨事項 |
|---|---|
| エラー | デフォルトで有効 クリティカルエラー |
| インフォメーション | デフォルト警告エラーで有効にしないと、エラーに対して例外処理が行われる場合があります。 |

<!-- Source EN PDF p.427; unit 4602 -->

| ログレベル | 説明と有効化に関する推奨事項 |
|---|---|
| 情報 | デフォルトでは有効にされていない基本的なデバッグ情報:フレームバイフレーム出力情報:イベント情報:提案: |
| デリバリー | デフォルトでは有効にしない 基本的なデバッグ情報 (インフォレベルに相対的に増加): フレームバイフレーム出力情報: イベント情報: 提案: |
| ヴァーボーズ | デフォルトでは有効にしない 基本的なデバッグ情報 (デバグレベルに相対的に増加): フレームバイフレーム出力情報: イベント情報: 提案:存在单次大量信息输出、谨慎使用 |
| 低い1 | デフォルトでは有効にしない 基本的なデバッグ情報 ( Debug レベルに相対的に増加): フレームバイフレーム出力情報: イベント情報: 関数呼び出しパス情報提案: |

<!-- Source EN PDF p.428; unit 4603 -->

| サブモジュールビット | 説明と有効化に関する推奨事項 |
|---|---|
| ビット[4] | 30のサブモジュールのログ スイッチ。 HWIプロセス制御部の責任。提案:次のサブモジュールを一緒に有効にすることをお勧めします。 |
| ビット[5] | Isp30Params と Isp30PollThread サブモジュールのログスイッチ。 ISPパラメータ、データストリーム、イベントなどの処理に責任があります。 疑わしいパラメーターは、ビデオフレームと一致することはありません。タイミングの設定は異常であり、他の問題は、読み戻りオフラインモード、データフローの切断および他の問題で |
| ビット[6] | センサーHwのサブモジュールのログスイッチ。 カメラセンサー関連部品対応。提案:CIS露出の疑いや問題点 |
| ビット[7] | FlashLight サブモジュールのログスイッチ。 充填ライトコントロール部の責任。提案:光制御の問題を満たす。 |
| ビット[8] | LensHw サブモジュールのログスイッチ。 レンズモーター制御部の責任。提案: モーター制御および他の問題 |
| ビット[9] | 30SpThreadのサブモジュール スイッチ。 ご使用のモジュールは、内部モジュールが予約可能です。 |
| ビット[10:11] | 空虚 |

<!-- Source EN PDF p.428; unit 4604 -->

11.2.9.2 ログの解釈

<!-- Source EN PDF p.428; unit 4605 -->

CamHwIsp20 サブモジュール

<!-- Source EN PDF p.428; unit 4606 -->

![オリジナル技術図 — PDF p.428](/docs/rockchip-isp30-development/assets/en-p428-X2185.webp)

<!-- Source EN PDF p.428; unit 4607 -->

上記のログは、AIQライブラリのロード時に1回だけ出力され、カメラセンサーとISP、ISPPのリンク関係が取得でき、メディアノードトポロジの解析から情報が得られるため、カメラセンサーが正常に検出されているかどうかを知ることができます。

<!-- Source EN PDF p.428; unit 4608 -->

![オリジナル技術図 — PDF p.428](/docs/rockchip-isp30-development/assets/en-p428-X2186.webp)

<!-- Source EN PDF p.429; unit 4609 -->

上の図のログは、HWI レイヤーによって ISP ドライバーに構成された新しいパラメーターを示しています。これは現在基本的にすべてのフレームに対して構成されており、具体的な意味を次の表に示します。

<!-- Source EN PDF p.429; unit 4610 -->

| メンバー名 | 説明 |
|---|---|
| イスパラム ens | モジュールはビット、モジュール ビット定義をですHWI/ISP20/rk_isp20_hw.H可能にします |
| en_up | モジュールは更新ビットを、1ビットに対応するモジュールがビット更新する必要があることを可能にしましたり、 |
| cfg_up | モジュールパラメータの更新ビットは、モジュールパラメータが更新する必要があることを示するために1に相当します |
| デバイス | ISPパラメータモジュールに対応するビデオノード |

<!-- Source EN PDF p.429; unit 4611 -->

![オリジナル技術図 — PDF p.429](/docs/rockchip-isp30-development/assets/en-p429-X2190.webp)

<!-- Source EN PDF p.429; unit 4612 -->

上記のログは、HWI 層が ISPP ドライバーに新しいパラメータを設定し、基本的にすべてのフレームが設定されることを示しており、特に前述の ISP モジュールについて説明しています。

<!-- Source EN PDF p.429; unit 4613 -->

Isp20PollThread サブモジュール

<!-- Source EN PDF p.429; unit 4614 -->

![オリジナル技術図 — PDF p.429](/docs/rockchip-isp30-development/assets/en-p429-X2191.webp)

<!-- Source EN PDF p.429; unit 4615 -->

上図のログは、リードバック モードの開始時にフレームのリードバックを開始します。リードバック モードで動作している限り、各フレームは通常の動作中に出力されます。具体的な意味は次のとおりです。

<!-- Source EN PDF p.429; unit 4616 -->

| メンバー名 | 説明 |
|---|---|
| フレーム | RAW のフレーム数を示すフレーム ID (0 から始まります)。 |
| sof_ts | フレームの SOF のタイムスタンプ |
| frame_ts | DDR の完了時刻のタイムスタンプを収集します。 |
| リードバック | ISP リードバックの数 |

<!-- Source EN PDF p.429; unit 4617 -->

![オリジナル技術図 — PDF p.429](/docs/rockchip-isp30-development/assets/en-p429-X2192.webp)

<!-- Source EN PDF p.429; unit 4618 -->

上記のログは、リードバック モードでの RAW buf の回転プロセスです。リードバック モードで動作している限り、ログはフレームごとに出力されます。具体的な意味は次のとおりです。

<!-- Source EN PDF p.430; unit 4619 -->

| メンバー | 説明 |
|---|---|
| handle_rx_buf | ISPがフレームを処理した後、VICAP/isp_txに返されます |
| dev_index | handle_tx_bufとhandle_rx_bufのログにdev_indexが同じである場合、およびショートフレーム装置のインデックス番号は、同じデータを示します |
| シーケンス | 0 から始まるフレーム番号 |

<!-- Source EN PDF p.430; unit 4620 -->

SensorHw サブモジュール

<!-- Source EN PDF p.430; unit 4621 -->

![オリジナル技術図 — PDF p.430](/docs/rockchip-isp30-development/assets/en-p430-X2195.webp)

<!-- Source EN PDF p.430; unit 4622 -->

上記のログは、センサー駆動プロセスに新しい露出を設定するときのリニア モードであり、新しい露出があるときに呼び出されます。具体的な意味は次のとおりです。

<!-- Source EN PDF p.430; unit 4623 -->

| メンバー | 説明 |
|---|---|
| フレームID | ソフトイベントフレーム番号 |
| handle_sof | 露出設定が処理される、フレームごとに 1 回の sof イベント コールバック関数 |
| exp_listのサイズ | 露出リスト内のドライバーに設定されていない新しい露出時間の数 |
| gain_listのサイズ | 露出リスト内のドライバーに設定されていない新しい露出ゲインの数 |
| working_mode | 現在の動作モード、0 が通常 |
| set_time | SOF メッセージに新しい露出時間があるかどうかをドライバーに設定する必要がある |
| set_gain | SOF メッセージに新しい露出ゲインがあるかどうかをドライバーに設定する必要がある |
| ゲイン、時間 | 新しい露光時間、ゲイン レジスタ値 |

<!-- Source EN PDF p.430; unit 4624 -->

### 11.3 Raw/YUV画像の取得方法 {#113---how-to-acquire-rawyuv-images}

<!-- Source EN PDF p.430; unit 4625 -->

Raw データとは、特に CIS から出力された、画像処理が施されていないデータを指します。ベイヤー raw センサーの場合、生データは 8/12/14 ビットのベイヤー RGB データです。一般に、CIS Raw データは次の状況で取得する必要があります。

<!-- Source EN PDF p.430; unit 4626 -->

1 円 ISPによる処理後のYUVデータ出力が異常な場合は、
ISP によって入力された Raw データ分析の問題を動的に傍受します。
CIS の問題です
. . 画質効果をデバッグする前に、CISの生データが必要となる
モジュールパラメータの校正のために収集

<!-- Source EN PDF p.431; unit 4627 -->

#### 11.3.1 生データの保存形式 {#1131--raw-data-storage-format}

<!-- Source EN PDF p.431; unit 4628 -->

11.3.1.1 非コンパクトなストレージ形式

<!-- Source EN PDF p.431; unit 4629 -->

メモリ内の raw12 データの格納配置については、4 バイトのメモリ フラグメントを例として、データは次のように格納されます。

<!-- Source EN PDF p.431; unit 4630 -->

![元の技術的な図 — PDF p.431](/docs/rockchip-isp30-development/assets/en-p431-X2199.webp)

編集可能な転写 (元の図にはすでに中国語のラベルが付いています):

| メモリワードビット | ピクセル | ピクセルビット |
|---|---|---|
| 31:20 | ピクセル0 | 11:0 |
| 19:16 | ピクセル0 | - - - - |
| 15:4 | ピクセル1 | 11:0 |
| 3:0 | ピクセル1 | - - - - |

<!-- Source EN PDF p.431; unit 4631 -->

11.3.1.2 コンパクトな保存形式

<!-- Source EN PDF p.431; unit 4632 -->

メモリ内の raw12 データの格納配置については、4 バイトのメモリ フラグメントを例として、データは次のように格納されます。

<!-- Source EN PDF p.431; unit 4633 -->

![元の技術的な図 — PDF p.431](/docs/rockchip-isp30-development/assets/en-p431-X2200.webp)

編集可能な転写 (元の図にはすでに中国語のラベルが付いています):

| メモリワードビット | ピクセル | ピクセルビット |
|---|---|---|
| 31:24 | ピクセル3 | 7:0 |
| 23:12 | ピクセル2 | 11:0 |
| 11:0 | ピクセル1 | 11:0 |

<!-- Source EN PDF p.431; unit 4634 -->

11.3.1.3 RK-RAW V1.0

<!-- Source EN PDF p.431; unit 4635 -->

![元の技術的な図 — PDF p.431](/assets/localized/figures/en/6254985e26f279e667fd.webp)

編集可能な転写 (元の図にはすでに中国語のラベルが付いています):

| パラメータ名 | タイプ | 長さ (バイト) | 説明 |
|---|---|---|---|
| 識別子 | 符号なしショート | 2 | 0x8080固定 |
| ヘッダーの長さ | 符号なしショート | 2 | 固定 128 |
| フレームインデックス | 符号なし整数 | 4 | フレームインデックス |
| 幅 | 符号なしショート | 2 | 画像の幅 |
| 高さ | 符号なしショート | 2 | 画像の高さ |
| ビット深度 | 符号なし文字 | 1 | 画像のビット深度 |
| ベイヤー形式 | 符号なし文字 | 1 | 0:BGGR; 1: GBRG; 2: GRBG; 3:RGGB |
| HDR フレーム数 | 符号なし文字 | 1 | 1: 線形、ショート; 2: HDR2、長+短; 3: HDR3、長+中+短 |
| 現在のフレームタイプ | 符号なし文字 | 1 | 1 ショート; 2 中; 3ロング |
| ストレージタイプ | 符号なし文字 | 1 | 0 パック。 1 開梱済み |
| ラインストライド | 符号なしショート | 2 | バイト |
| 有効ラインストライド | 符号なしショート | 2 | バイト |
| 予約済み | 符号なし文字 | 107 | 予約済み |
| 生データ | RAW | W*H*BPP | 生データ |

<!-- Source EN PDF p.432; unit 4636 -->

11.3.1.4 RK-RAW V2.0

<!-- Source EN PDF p.432; unit 4637 -->

RK-RAW V2.0 フォーマットは、開始識別子、データ ブロック、終了識別子で構成されます。

<!-- Source EN PDF p.432; unit 4638 -->

フォーマットブロック定義

<!-- Source EN PDF p.432; unit 4639 -->

データ ブロックは、識別子 ID、ブロック長、ブロック データの 3 つの部分で構成されます。各識別子IDは固有の固定値を持ちます。

<!-- Source EN PDF p.432; unit 4640 -->

![オリジナル技術図 — PDF p.432](/docs/rockchip-isp30-development/assets/en-p432-X2208.webp)

編集可能な転写 (元の図にはすでに中国語のラベルが付いています):

| アイテム | タイプ | 長さ (バイト) | デフォルト | 説明 |
|---|---|---|---|---|
| 開始識別子 | u16 | 2 | 0xFF00 | ファイルの開始 |
| ブロック識別子 | u16 | 2 | 0xFF01 | 生の情報 |
| ブロック長 | u32 | 4 | - |  |
| ブロックデータ |  |  |  |  |
| ブロック識別子 | u16 | 2 | 0xFF02 | ノーマルモード生データ |
| ブロック長 | u32 | 4 | - |  |
| ブロックデータ |  |  |  |  |
| ブロック識別子 | u16 | 2 | 0xFF03 | HDR2/HDR3の短フレームの未加工 |
| ブロック長 | u32 | 4 | - |  |
| ブロックデータ |  |  |  |  |
| ブロック識別子 | u16 | 2 | 0xFF04 | HDR2の長く/HDR3の媒体の未加工 |
| ブロック長 | u32 | 4 | - |  |
| ブロックデータ |  |  |  |  |
| ブロック識別子 | u16 | 2 | 0xFF05 | HDR3の長期未加工 |
| ブロック長 | u32 | 4 | - |  |
| ブロックデータ |  |  |  |  |
| ブロック識別子 | u16 | 2 | 0xFF06 | フレーム統計 |
| ブロック長 | u32 | 4 | - |  |
| ブロックデータ |  |  |  |  |
| ブロック識別子 | u16 | 2 | 0xFF07 | ISPレジスタフォーマット |
| ブロック長 | u32 | 4 | - |  |
| ブロックデータ |  |  |  |  |
| ブロック識別子 | u16 | 2 | 0xFF08 | ISP レジスタ |
| ブロック長 | u32 | 4 | - |  |
| ブロックデータ |  |  |  |  |
| ブロック識別子 | u16 | 2 | 0xFF09 | ISPP レジスタ形式 |
| ブロック長 | u32 | 4 | - |  |
| ブロックデータ |  |  |  |  |
| ブロック識別子 | u16 | 2 | 0xFF0a | ISPP レジスタ |
| ブロック長 | u32 | 4 | - |  |
| ブロックデータ |  |  |  |  |
| ブロック識別子 | u16 | 2 | 0xFF0b | プラットフォーム情報 |
| ブロック長 | u32 | 4 | - |  |
| ブロックデータ |  |  |  |  |
| ... |  |  |  |  |
| 終了識別子 | u16 | 2 | 0x00FF | ファイルの終わり |

<!-- Source EN PDF p.432; unit 4641 -->

チャート内のすべてのブロックが必要なわけではなく、いくつかのブロックを組み合わせて選択できます。たとえば、RKRawV2 ファイルには「Raw Blocks」、「Raw Blocks」、および「Frame Statistics Blocks」のみが含まれる場合がありますが、このようなファイルには意味があるため、少なくともこれら 3 つのブロックを含めることをお勧めします。

<!-- Source EN PDF p.432; unit 4642 -->

生のブロック定義

<!-- Source EN PDF p.432; unit 4643 -->

![オリジナル技術図 — PDF p.432](/assets/localized/figures/en/0ecbb9704eaf13f314a9.webp)

編集可能な転写 (元の図にはすでに中国語のラベルが付いています):

| アイテム | タイプ | 長さ (バイト) | デフォルト | 説明 |
|---|---|---|---|---|
| バージョン | u16 | 2 | 0x0200 | 0x0200=v2.0 |
| センサー名 | 文字列 | 32 | - | センサーモデル |
| 情景・光 | 文字列 | 32 | - | シーン/光源をキャプチャする |
| フレーム番号 | u32 | 4 | - | フレーム番号 |
| 幅 | u16 | 2 | - | 画像の幅、ピクセル |
| 高さ | u16 | 2 | - | 画像の高さ、ピクセル |
| ビット深度 | u8 | 1 | - | 画像のビット深度 |
| ベイヤー形式 | u8 | 1 | - | 0BGGR; 1GBRG; 2 GRBG; 3 RGGB |
| HDR フレーム数 | u8 | 1 | - | 1 線形。 2 長い + 短い; 3 ロング+ミディアム+ショート |
| 保存形式 | u8 | 1 | - | 0 パック。 1 開梱済み |
| ラインストライド | u16 | 2 | - | バイト |
| 有効ラインストライド | u16 | 2 | - | バイト |
| エンディアンネス | u8 | 1 | - | 0 ビッグエンディアン。 1 リトルエンディアン |

<!-- Source EN PDF p.432; unit 4644 -->

RAW ブロックの定義

<!-- Source EN PDF p.433; unit 4645 -->

このデータセグメントは、生の画像データを格納したり、fd または、生の画像データに示す仮想アドレスをバッファすることができます。関連する API を使用する場合は、データブロックに保存されたデータの種類を示すパラメータを渡す必要があります。詳細は rk_aiq_rawbuf_type_t を参照してください。

<!-- Source EN PDF p.433; unit 4646 -->

![オリジナル技術図 - PDF p.433](/assets/localized/figures/en/fcb113aaa154735815ed.webp)

編集可能な転写 (元の図にはすでに中国語のラベルが付いています):

| アイテム | タイプ | 長さ (バイト) | 説明 |
|---|---|---|---|
| 生データ | - | 高さ*幅*N;解凍された N=2;パックされた N=bpp/8 | 生データ、0xFF02 ～ 0xFF05 |

<!-- Source EN PDF p.433; unit 4647 -->

フレーム統計ブロックの定義

<!-- Source EN PDF p.433; unit 4648 -->

![オリジナル技術図 - PDF p.433](/docs/rockchip-isp30-development/assets/en-p433-X2214.webp)

編集可能な転写 (元の図にはすでに中国語のラベルが付いています):

| アイテム | タイプ | 長さ (バイト) | デフォルト | 説明 |
|---|---|---|---|---|
| バージョン | u16 | 2 | 0x0200 | 生: 0x0200=v2.0 |
| フレーム番号 | u32 | 4 | - | フレーム番号 |
| Normal_Exp | フロート | 4 | - | リニアシャッター時間 |
| Normal_Gain | フロート | 4 | - | リニア露出ゲイン |
| Normal_Exp_REG | u32 | 4 | - | リニアシャッターセンサーレジスター |
| Normal_Gain_REG | u32 | 4 | - | リニアゲインセンサーレジスタ |
| HDR_Exp_L | フロート | 4 | - | HDR3の長いシャッター時間 |
| HDR_Gain_L | フロート | 4 | - | HDR3の長い利益 |
| HDR_Exp_L_REG | u32 | 4 | - | HDR3の長いシャッター センサーのレジスタ |
| HDR_Gain_L_REG | u32 | 4 | - | HDR3の長い利益のセンサーの登録簿 |
| HDR_Exp_M | フロート | 4 | - | HDR3媒体/HDR2の長いシャッターの時間 |
| HDR_Gain_M | フロート | 4 | - | HDR3媒体/HDR2の長い利益 |
| HDR_Exp_M_REG | u32 | 4 | - | HDR3媒体/HDR2の長いシャッター センサーの登録者 |
| HDR_Gain_M_REG | u32 | 4 | - | HDR3媒体/HDR2の長いシャッター センサーの登録(ソースワーディング; フィールド名競合、検証) |
| HDR_Exp_S | フロート | 4 | - | HDR3/HDR2の短シャッターの時間 |
| HDR_Gain_S | フロート | 4 | - | HDR3/HDR2の短い利益 |
| HDR_Exp_S_REG | u32 | 4 | - | HDR3/HDR2の短シャッター センサーの登録者 |
| HDR_Gain_S_REG | u32 | 4 | - | HDR3/HDR2 ショートシャッター SENSOR レジスタ(ソースワーキング、フィールド名競合、検証) |
| AWB_Rgain | フロート | 4 | - | ホワイトバランスゲイン |
| AWB_Bgain | フロート | 4 | - | ホワイトバランスゲイン |

<!-- Source EN PDF p.433; unit 4649 -->

レジスタフォーマットブロック定義

<!-- Source EN PDF p.433; unit 4650 -->

![オリジナル技術図 - PDF p.433](/docs/rockchip-isp30-development/assets/en-p433-X2215.webp)

編集可能な転写 (元の図にはすでに中国語のラベルが付いています):

| アイテム | タイプ | 長さ (バイト) | デフォルト | 説明 |
|---|---|---|---|---|
| バージョン | u16 | 2 | 0x0200 | 0x0200=v2.0 |
| フレーム番号 | u32 | 4 | - | レジスタベースアドレス（図のように） |
| ベースアドレス | u32 | 4 | - | ベースアドレスを登録する |
| オフセットアドレス | u32 | 4 | - | 開始オフセットアドレス |
| カウント | u32 | 4 | - | レジスタ数 |

<!-- Source EN PDF p.433; unit 4651 -->

レジスタブロックの定義

<!-- Source EN PDF p.433; unit 4652 -->

![オリジナル技術図 - PDF p.433](/assets/localized/figures/en/301e0dc72e840eaec30b.webp)

編集可能な転写 (元の図にはすでに中国語のラベルが付いています):

| アイテム | タイプ | 長さ (バイト) | 説明 |
|---|---|---|---|
| 登録データ | - | - | レジスタデータ、0xFF08/0xFF0a |

<!-- Source EN PDF p.433; unit 4653 -->

プラットフォーム情報ブロックの定義

<!-- Source EN PDF p.433; unit 4654 -->

![オリジナル技術図 - PDF p.433](/assets/localized/figures/en/2229d989f447b5210308.webp)

編集可能な転写 (元の図にはすでに中国語のラベルが付いています):

| アイテム | タイプ | 長さ (バイト) | 説明 |
|---|---|---|---|
| チップモデル | 文字列 | 32 |  |
| ISPのバージョン | 文字列 | 32 |  |
| AIQバージョン | 文字列 | 32 |  |

<!-- Source EN PDF p.434; unit 4655 -->

#### 11.3.2 Raw/YUVデータ取得方法 {#1132--rawyuv-data-acquisition-method}

<!-- Source EN PDF p.435; unit 4656 -->

## 日 時 エラーコード {#12---error-code}

<!-- Source EN PDF p.435; unit 4657 -->

| エラーコード | 説明 |
|---|---|
| 0 | 成功 |
| -1 | 失敗しました |
| -2 | 無効なパラメータ |
| -3 | メモリ不足 |
| -4 | ファイル操作に失敗しました |
| -5 | アナライザーモジュールのエラー |
| -6 | ISPモジュールエラー |
| -7 | センサードライバーのエラー |
| -8 | スレッド操作エラー |
| -9 | IOCTL操作エラー |
| -10 | タイミングエラー |
| -20 | タイムアウト |
| -21 | 範囲外 |
| -255 | 不明なエラー |

<!-- Source EN PDF p.436; unit 4658 -->

## 日 時 略称: {#13---abbreviations}

<!-- Source EN PDF p.436; unit 4659 -->

| 略語 | フルネーム |
|---|---|
| CIS | カメラ画像センサー |
| ルクアイク | Rockchip 自動画質 |
| ISP | 画像信号処理 |
| IQチューニング | 画質チューニング |

{% endraw %}
