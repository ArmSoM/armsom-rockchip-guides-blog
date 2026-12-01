---
title: RKNN2 SDK V2.5.0・ツールキットLite2 Python展開
description: RKNN2 SDK V2.5.0・ツールキットLite2 Python展開・完全開発ガイドシリーズ
excerpt: Toolkit Lite2 Python デプロイメント
translation_key: rknn-v250-sdk-guide-lite-deployment
slug: rknn-v250-sdk-guide-lite-deployment
lang: ja
date: '2026-10-29'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RKNN
- ツールキット2
- V2.5.0
- NPU
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

プラットフォーム参照:この記事は、ソースが示す SoCs、Linux/Android Runtime と Toolkit の組み合わせだけを含む、Rockchip RKNN2 SDK V2.5.0 開発ガイドに従います。 特長は、各セクションのチップ、SDK、ドライバー、カーネルの条件下で適用されます。すべてのArmSoMボードに自動的に適用されません。 実際のArmSoM BSP、NPUドライバ、ランタイム、モデルバージョンの展開前にご確認ください。 いいえArmSoMハードウェア検証が行われました。ログ、パフォーマンス図、サンプルはソースに属しています。

ソースと校正:中国語のV2.5.0(182ページ)に従う。英語、ロシア語、ドイツ語は英語V2.5.0(208ページ)に従います。 ソース固有の技術情報を保持します。 古いバージョンのコンテンツは、新しいバージョンの事実として提示されません。 中国語の図は中国語PDFから来ています。EN/RU/DE図は別々の抽出されたベクトルフローチャートを含む英語PDFから来ています。 元のセクションと式番号は残ります。 ソースのクロスリファレンスは、まだ古いチャプター番号を使用します。動的形状のキャパシティ例には、「1224+140=264」、TP_NORMサポートステートメントの競合、init()/rknn.val_perf()などの名前は、後のAPIの説明と異なる。 これらのソースの問題は、実行前に実際のV2.5.0 SDKヘッダー/API参照に対してチェックを要求します。 コードとパラメータは残ります。PDFのラッピングとテーブルの継続が修復されます。

[Rockchip RKNN2 SDK V2.5.0](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

RKNN2 SDK V2.5.0・10/22**

[1. ソフトウェアスタックと基本概念](/ja/articles/rknn-v250-sdk-guide-overview/)

[2. 環境、バージョン、ボード接続](/ja/articles/rknn-v250-sdk-guide-environment/)

[3. 開発フローとインターフェースの選択](/ja/articles/rknn-v250-sdk-guide-workflow/)

[4. モデル変換と ONNX の編集](/ja/articles/rknn-v250-sdk-guide-conversion/)

[5. 量子化、混合量子化、QAT](/ja/articles/rknn-v250-sdk-guide-quantization/)

[6. 推論、精度、性能、メモリの評価](/ja/articles/rknn-v250-sdk-guide-evaluation/)

[7. Runtime のライフサイクル、レイアウト、メモリ](/ja/articles/rknn-v250-sdk-guide-runtime-basics/)

[8. ゼロコピー API と入出力の制約](/ja/articles/rknn-v250-sdk-guide-zero-copy/)

[9. C API によるデプロイとコード生成](/ja/articles/rknn-v250-sdk-guide-c-deployment/)

**Toolkit Lite2 Python デプロイメント**

[11. Matmul API と行列レイアウト](/ja/articles/rknn-v250-sdk-guide-matmul/)

[12. NPU のマルチコア設定と性能](/ja/articles/rknn-v250-sdk-guide-multicore/)

[13. 動的形状モデルとデプロイ](/ja/articles/rknn-v250-sdk-guide-dynamic-shape/)

[14. マルチバッチ推論](/ja/articles/rknn-v250-sdk-guide-multi-batch/)

[15. RK3588/RK3576 の NPU SRAM](/ja/articles/rknn-v250-sdk-guide-sram/)

[16. キャッシュコヒーレンシとスパース推論](/ja/articles/rknn-v250-sdk-guide-cache-sparsity/)

[17. カスタム演算子：Python と C API](/ja/articles/rknn-v250-sdk-guide-custom-operators/)

[18. 暗号化モデルのデプロイ](/ja/articles/rknn-v250-sdk-guide-encryption/)

[19. 精度の問題の切り分け](/ja/articles/rknn-v250-sdk-guide-accuracy/)

[20. 性能分析とネットワーク最適化](/ja/articles/rknn-v250-sdk-guide-performance/)

[21. メモリ分析、共有、再利用](/ja/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ、エラー処理、参考資料](/ja/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

## 3.3 Toolkit Lite Python デプロイメント {#33-toolkit-lite-python-deployment}

RKNN-Toolkit Lite2 は、ボード側モデル推論用の Python インターフェイスをユーザーに提供し、ユーザーが AI アプリケーション開発に Python 言語を使用するのを容易にします。

注: RKNN-Toolkit Lite2を使用してAIアプリケーションを開発する前に、RKNN-Toolkit2を介して各ディープラーニングフレームワークによってエクスポートされたモデルをRKNNモデルに変換する必要があります。 詳細は、モデル変換方法の章2.1を参照してください。

### 3.3.1 ランタイム環境とインストール {#331-runtime-environment-and-installation}

RKNN-Toolkit Lite2は開発ボード上で実行されます。 サポートされているハードウェアプラットフォーム、オペレーティングシステム、Pythonバージョン、および依存ライブラリは、対応するバージョンのRKNN-Toolkit Lite2リリースパッケージに依存します。 特定のサポートスコープについては、<04_RKNN2_Toolkit_Lite_Python_API_Reference_V2.5.0"の「適用可能なバージョンとプラットフォーム」の章を参照してください。

RKNN-Toolkit Lite2は、Pythonホイールパッケージを介してインストールされます。 SDK は、 rknn-toolkit-lite2/packages ディレクトリにある、対応するプラットフォームと Python バージョン用のインストールパッケージを提供します。 対応するホイールは、開発ボードのPythonバージョンに合わせて選択し、pip3インストールでインストールを完了することができます。 たとえば:

```text
pip3 install rknn_toolkit_lite2-x.y.z-cpxx-cpxx-linux_aarch64.whl
```

インストール前に、開発ボードは既にPython、ピップ、関連依存環境が装備されていることを確認してください。 インストール手順と依存性に関する説明については、<04_RKNN2_Toolkit_Lite_Python_API_Reference_V2.5.0"の「インストールと環境展開」の章を参照してください。

### 3.3.2 基本的な展開プロセス {#332-basic-deployment-process}

RKNN-Toolkit Lite2は、Python APIのメインエントリとしてRKNNLiteオブジェクトを使用します。 典型的なオンボードの展開プロセスは次のとおりです。

```text
Create RKNNLite object
      ↓
  load_rknn()
      ↓
 init_runtime()
      ↓
Prepare input and complete pre-processing
      ↓
  inference()
      ↓
  Process inference results
      ↓
  release()
```

主な対応するインターフェースには、以下が含まれます。

RKNNLite() : RKNN-Toolkit Lite2オブジェクトを作成します。

load_rknn() : RKNNモデルをロードします。

init_runtime() : 実行環境を初期化します。

inference() : 入力データと実行モデルの推論をフィードします。

release() : RKNNLiteオブジェクトと関連リソースを解放します。

inference() を呼び出す前に、モデル入力要件に応じてデータの読み込みとプリプロセスを完了する必要があります。 推論が完了すると、モデルタイプに応じて分類や検出などの後処理が行われます。

### 3.3.3 主要な機能インターフェイス {#333-main-function-interfaces}

基本的なモデル展開プロセスに加えて、RKNN-Toolkit Lite2はランタイム情報とサポートされているプラットフォームをクエリするためのインターフェイスを提供します。 一般的なインタフェースは以下の通りです。

| インターフェース | 機能 |
| --- | --- |
| ラクネライト() | RKNNLiteオブジェクトを構成可能なロギングで作成 |
| load_rknn() | RKNNモデルをロードする |
| init_runtime() | モデルの侵入に必要なランタイム環境を初期化 |
| 推論() | モデルの推論を実行し、結果を返す |
| get_sdk_version() | Runtime、ドライバ、モデルのバージョンをクエリする |
| list_support_target_platform() | RKNNモデルでサポートされているターゲットチッププラットフォームを問い合わせる |
| リリース() | ランタイムリソースのリリース |

init_runtime()は、サポートされているプラットフォームに応じてNPUコアの動作モードを設定できます。inference()は、モデルの入力をndarrayオブジェクトのリストとして受け入れ、必要に応じてデータレイアウトを指定することができます。 パラメータ値、使用制限、および戻り値の慣行については、<04_RKNN2_Toolkit_Lite_Python_API_Reference_V2.5.0"のインターフェイスの説明を参照してください。

### 3.3.4 参考例 {#334-reference-example}

RKNN-Toolkit Lite2の基本的な推論例で、RKNNLiteオブジェクトの作成の完全な呼び出しプロセスを表示し、RKNNモデルをロードし、ランタイムを初期化し、インフェレンスを実行し、リソースを解放します。 たとえば、input_dataは、モデル要件に応じて既に処理済みだった入力データを表しています。

```text
rknn_lite = RKNNLite(verbose=True)

# 1. Load RKNN model
ret = rknn_lite.load_rknn('./model.rknn')
if ret != 0:
    print('Load RKNN model failed')
    exit(ret)

# 2. Initialize Runtime
ret = rknn_lite.init_runtime(core_mask=RKNNLite.NPU_CORE_AUTO)
if ret != 0:
    print('Init runtime environment failed')
    exit(ret)

# 3. Run inference
outputs = rknn_lite.inference(inputs=[input_data])

# 4. Post-process outputs according to the model type
# ...

# 5. Release resources
rknn_lite.release()
```

SDK の例/inference_with_lite ディレクトリは、ResNet18 に基づいて完全な画像分類例も用意しています。 たとえば RKNN モデルと RKNN-Toolkit Lite2 をインストールした開発ボードにテストデータを展開した後、例のディレクトリを入力して実行できます。

```text
cd examples/inference_with_lite
python3 test.py
```

この例では、入力前処理、モデル推論、トップ-5分類結果処理をカバーし、実際のアプリケーション開発の参考として活用することができます。 パラメータ、RKNNLite、load_rknn()、init_runtime()、inference()、およびrelease()などのインタフェースのパラメータ、値、使用制限、および、<04_RKNN2_Toolkit_Lite_Python_API_Reference_V2.5.0"を参照してください。

{% endraw %}
