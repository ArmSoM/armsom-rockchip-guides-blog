---
title: RKNN Toolkit Lite2 V2.5.0 パート 3:モデルの読み込み、暗号化、ランタイムの初期化
description: RKNN Toolkit Lite2 V2.5.0 パート3:モデルの読み込み、暗号化、ランタイムの初期化・RKNN2 V2.5.0
excerpt: RKNN Toolkit Lite2 V2.5.0 パート 3:モデルの読み込み、暗号化、ランタイムの初期化
translation_key: rknn-v250-lite-api-loading-runtime
slug: rknn-v250-lite-api-loading-runtime
lang: ja
date: '2026-10-29'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RKNN
- ツールキット2
- RK3588
- RK3576
- V2.5.0
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RKNN Toolkit Lite2 V2.5.0、Debian 10/11/12 aarch64、SoCs のプラットフォームリファレンス ArmSoM ボードでは、SoC、アーキテクチャ、Python ホイール、BSP NPU ドライバー、ランタイムの互換性を検証します。 ハードウェアテストは行いません。 ソース暗号化セクションでは、Lite2 インストールテーブルよりも多くのプラットフォームをリストします。どちらも、推論による Lite2 デバイスサポートを拡張することなく保持されます。

中国語と英語のV2.5.0ソースから適応し、セクション番号を保持します。 中国語は中国語の数字を使用しています。英語、ロシア語、ドイツ語は英語のソース図を使用します。 PDF ラップ、テーブルの継続、コードのインデントが復元されます。 出力例はArmSoMテストではありません。

[Rockchipソース](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

[RKNN Toolkit Lite2 V2.5.0, パート1: インストール, ResNet18とリターン・コンベンション](/ja/articles/rknn-v250-lite-api-installation/)

[RKNN Toolkit Lite2 V2.5.0, パート2: ライフサイクル, 入力レイアウトと出力再利用](/ja/articles/rknn-v250-lite-api-programming-model/)

**RKNN Toolkit Lite2 V2.5.0、パート3:モデルの読み込み、暗号化、ランタイムの初期化**

[RKNN Toolkit Lite2 V2.5.0, パート4: 推論, デバイスとバージョンのクエリ API](/ja/articles/rknn-v250-lite-api-inference-queries/)

[RKNN Toolkit Lite2 V2.5.0, パート5: エラーチェック, コアマスクとロギング](/ja/articles/rknn-v250-lite-api-errors/)

{% raw %}

## 3. . RKNNLiteクラス {#3-rknnlite-class}

RKNNLiteはRKNN Toolkit Lite2のメインPythonクラスです。 オブジェクトの初期化、RKNNモデルのロード、デバイス列挙、ランタイム初期化、モデル推論、SDKバージョンクエリ、モデル対応プラットフォームクエリ、リソースリリースを提供します。

### 3.1 オブジェクトの初期化とリリース {#31-object-initialization-and-release}

サインイン

| API | ラクネライト(...) |
| --- | --- |
| 機能 | RKNNLiteオブジェクトを初期化します。 詳細なログは、動詞とverbose_fileを介して制御することができます。 |
| パラメータ | 動詞:画面に詳細なログ情報が印刷されているかどうかを指定します。 |
|  | verbose_file:ログファイルパスを指定します。 このパラメータが設定されて、動詞=True が指定するファイルにログも書き込まれます。 |
| 戻り値 | RKNNLiteオブジェクト。 |

例:

```text
# Show detailed logs on screen and save them to inference.log.
rknn_lite = RKNNLite(
    verbose=True,
    verbose_file='./inference.log'
)

# Only show detailed logs on screen.
rknn_lite = RKNNLite(verbose=True)
```

リリース

| API | リリース |
| --- | --- |
| 機能 | ご使用後のRKNNLiteオブジェクトで利用するリソースを解放します。 |
| パラメータ | なし |
| 戻り値 | なし。 |

例:

```text
rknn_lite.release()
```

使用法のノート:

RKNNLiteオブジェクトが不要になった後のコールrelease() は不要です。

オブジェクトを解放する前にモデルの推論と関連クエリ操作を終了します。

### 3.2 モデルローディングおよびランタイムの初期化 {#32-model-loading-and-runtime-initialization}

load_rknn

| API | load_rknn |
| --- | --- |
| 機能 | RKNNモデルをロードします。 |
| パラメータ | path: RKNNモデルファイルのパス。 |
|  | key_path:(任意)暗号化されたモデルのためのキー封筒ファイルのパス。 RKCE暗号化モデルをロードする際には、このパラメータが必要です。 プレーンテキストモデルに省略できます。 |
| 戻り値 | 成功: 0; 失敗:-1. |

例(プレーンテキストモデル):

```text
# Load resnet_18.rknn from the current directory.
ret = rknn_lite.load_rknn('./resnet_18.rknn')
```

例(暗号化されたモデル):

```text
# Load an encrypted model together with its key envelope.
ret = rknn_lite.load_rknn(
    './encrypted_model.rknn',
    key_path='./encrypted_model_key.bin'
)
```

使用法のノート:

init_runtime()の前に load_rknn() を呼ぶ。

RKNN Toolkit2 で生成される RKNN モデルのファイルです。

暗号化されたモデル記述:

RKNN Toolkit Lite2は、暗号化されたRKNNモデルの読み込みをサポートしています。 暗号化されたモデルは、ハイブリッド暗号化方式(AES-256-CTR+RSA-OAEP):RKCE識別子はモデルファイルヘッダに書かれており、モデル本体はAES-CTRで暗号化され、AESキーはRSA-OAEPによって暗号化されたモデルとデバイスにデプロイされるキーエンベロープ(RKKE形式)にラップされます。

暗号化されたモデルをロードするときは、key_path パラメーターを介してキー封筒ファイルをパスします。 Runtime では、rknn_init() は RKCE の識別子を自動的に検出し、透明に復号化を行います。 復号化後、その後の推論フローは、プレーンテキストモデルと同じです。

RKNN Toolkit2(RK公開鍵rk_public_key.pemが必要です)が提供する暗号化ツールを使用して、暗号化されたモデルをPC /サーバーで生成します。 暗号化は2つの仲間のファイルを生成します。

| ファイル | 説明 |
| --- | --- |
| xxx.rknn | 暗号化されたRKNNモデル(RKCE識別子+ AES-CTR暗号化されたボディ) |
| xxx_key.bin | RSA-OAEP暗号化キーエンベロープ(暗号化されたモデルと異なる) |

RK3562、RK3566シリーズ、RK3568シリーズ、RK3576シリーズ、RK3588シリーズ、RV1126B、RV1103Bシリーズ、RV1106Bシリーズ。

注:

暗号化されたモデルとキーエンベロープは、マッチしたペアとして使用する必要があります。省略することはできません。

鍵の封筒には、モデルを解読し、適切に開示から保護する必要がある重要な材料が含まれています。

暗号化方式や暗号化ツールの詳細については、RKNN2 SDK開発ガイドの「モデル暗号化」セクションを参照してください。

init_runtime

| API | init_runtime |
| --- | --- |
| 機能 | 実行環境を初期化します。 この API は、本来、本 API が本来、本 API を本来呼び出さなければならない。 |
| パラメータ | ターゲットプラットフォーム: ターゲットプラットフォーム。 デフォルト: なし。 aarch64 ターゲットデバイスでローカル NPU を使用する場合、通常は None のままです。 |
|  | device_id: デバイスID。 デフォルト: なし。 現行のランタイム環境がデバイス選択を明示的にサポートする場合のみ、これを使用します。 |
|  | async_mode:非同期モードを有効にするかどうか。 デフォルト: 偽。 |
|  | core_mask:NPUの中心の働くモード。 デフォルト: RKNNLite.NPU_CORE_AUTO。 |
| 戻り値 | 成功に 0 を返す; -1 を返して、前提条件が満たされていないか、ランタイムの初期化が失敗した場合。 |

core_mask は、RKNNLite クラスで定義する次の定数を使用できます。

| core_mask | 値 | 説明 |
| --- | --- | --- |
| リリース:RKNNLite.NPU_CORE_AUTO | 0 | 自動モード。 デフォルト値。 |
| リリース:RKNNLite.NPU_CORE_0 | 1 | コア0モード。 |
| リリース:RKNNLite.NPU_CORE_1 | 2 | コア1モード。 |
| リリース:RKNNLite.NPU_CORE_2 | 4 | コア2モード。 |
| リリース:RKNNLite.NPU_CORE_0_1 | 3 | コア 0/1 モードを組み合わせる。 |
| リリース:RKNNLite.NPU_CORE_0_1_2 | 7 | 中心 0/1/2 はモードを結合しました。 現在のインターフェイスの説明は、RK3588 でのみサポートされているためです。 |
| リリース:RKNNLite.NPU_CORE_ALL | バックナンバー | NPUコアはすべて。 |

core_maskはRK3576/RK3588だけ有効なソースコードのノートです。

例:

```text
ret = rknn_lite.init_runtime(
    core_mask=RKNNLite.NPU_CORE_AUTO
)
if ret != 0:
    print('Init runtime environment failed')
    exit(ret)
```

使用法のノート:

load_rknn() を最初に呼び出します。 モデルは読み込まれていない場合、API は -1 を直接返します。

オブジェクトに既に存在するランタイムがすでに存在している場合は、リニアル化前の古いランタイムがリリースされます。

実行時に例外が発生した場合、API は -1 を返します。モデルグラフ構造、コアマスクのセットアップ、バージョンチェック。

inference() は init_runtime() が成功した後にのみ呼び出せます。 get_sdk_version() は、初期化されるランタイムも必要です。

{% endraw %}
