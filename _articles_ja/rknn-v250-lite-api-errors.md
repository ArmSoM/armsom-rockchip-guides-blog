---
title: RKNN Toolkit Lite2 V2.5.0、パート5:エラーチェック、コアマスクとロギング
description: RKNN Toolkit Lite2 V2.5.0、パート5:エラーチェック、コアマスクとロギング・RKNN2 V2.5.0
excerpt: RKNN Toolkit Lite2 V2.5.0、パート5:エラーチェック、コアマスクとロギング
translation_key: rknn-v250-lite-api-errors
slug: rknn-v250-lite-api-errors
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

[RKNN Toolkit Lite2 V2.5.0, パート3:モデルの読み込み, 暗号化とランタイムの初期化](/ja/articles/rknn-v250-lite-api-loading-runtime/)

[RKNN Toolkit Lite2 V2.5.0, パート4: 推論, デバイスとバージョンのクエリ API](/ja/articles/rknn-v250-lite-api-inference-queries/)

**RKNN Toolkit Lite2 V2.5.0、パート5:エラーチェック、コアマスクとロギング**

{% raw %}

## 4. . エラー処理 {#4-error-handling}

RKNN Toolkit Lite2 Python API は、ステータスコード、None の戻り値、および Runtime logs を通じて実行状態を主に報告しています。 ステータスリターン API は、明示的にチェックされ、結果が使用される前に、API とインフェレンスとクエリ API は None でチェックされるべきです。

### 4.1 モデルの読み込みとランタイム初期化エラー {#41-model-loading-and-runtime-initialization-errors}

load_rknn() と init_runtime() は、次の返り値を使用します。

成功: 0

失敗:-1

各初期化ステップをすぐにチェック:

```text
ret = rknn_lite.load_rknn('./resnet_18.rknn')
if ret != 0:
    print('Load RKNN model failed')
    exit(ret)

ret = rknn_lite.init_runtime(
    core_mask=RKNNLite.NPU_CORE_AUTO
)
if ret != 0:
    print('Init runtime environment failed')
    exit(ret)
```

モデルは、ロードとランタイム初期化が成功した後、inference() または get_sdk_version() を続けてください。

### 4.2 推論入力と返値チェック {#42-inference-input-and-return-value-checks}

inference() を呼び出す前に、次のことを確認してください。

init_runtime() は正常に完了しました。

入出力は、モデルが必要とする境界オブジェクトであるリストです。

data_type、data_format、またはinputs_pass_throughが使用される場合、値は実際の入力に一致します。

非同期モードでは、フレームの関連付けが必要である場合は、get_frame_id=True を設定します。

reuse_outputs=Trueが有効になっている場合、返された配列は内部再使用可能なバッファのビューであり、呼び出し全体で保持されてはならない。結果が保持する必要がある場合は、それらを最初にコピーします。

inference() は、ランタイムが初期化されていない場合、入力の失敗の設定、モデルの実行失敗、または出力の検索失敗を返します。 したがって、一貫性のあるnull値チェックを使用します。

```text
outputs = rknn_lite.inference(inputs=[input_data])
if outputs is None:
    print('Inference failed')
    exit(-1)
```

### 4.3 NPUコア構成チェック {#43-npu-core-configuration-checks}

core_maskはRK3576/RK3588だけ有効なソースコードのノートです。 インターフェイスの説明は、RK3588 でのみサポートされる RKNNLite.NPU_CORE_0_1_2 をマークします。

手動コア選択が不要な場合は、デフォルトの RKNNLite.NPU_CORE_AUTO を使用してください。 特定のチップとコアの組み合わせについては、ランタイムの検証に従ってください。 コアマスクの設定が失敗すると、init_runtime() は -1 を返します。

### 4.4 ログ {#44-logging}

RKNNLite を初期化する際に動詞と verbose_file を使用して詳細なログを取得:

```text
rknn_lite = RKNNLite(
    verbose=True,
    verbose_file='./inference.log'
)
```

動詞=True の場合、画面に詳細なログが印刷されます。 verbose_fileも指定されている場合は、指定したファイルにログを記述します。

モデルの読み込み、ランタイムの初期化、またはインフェレンスが失敗すると、API の戻り値と詳細なログを使用して問題を見つけます。

## 5. .. エクステンション {#5-appendix}

### 5.1 参考資料 {#51-reference-documents}

RKNN2 SDK開発ガイド:RKNN2ソフトウェアスタック、モデル変換と量子化、デプロイメントフロー、トラブルシューティング。

RKNN2 Toolkit Python APIリファレンス: RKNN-Toolkit2 Python APIメソッド、パラメータ、および戻り値。

RKNN Toolkit2 のドキュメント:

https://github.com/airockchip/rknn-toolkit2/tree/master/doc

RKNN Toolkit2 プロジェクト:

https://github.com/airockchip/rknn-toolkit2

{% endraw %}
