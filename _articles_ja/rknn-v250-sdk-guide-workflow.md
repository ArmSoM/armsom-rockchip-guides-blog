---
title: RKNN2 SDK V2.5.0・開発ワークフローとインターフェイス選択
description: RKNN2 SDK V2.5.0・開発ワークフロー・インターフェース選択・開発ガイドシリーズ
excerpt: 開発ワークフローとインターフェイス選択
translation_key: rknn-v250-sdk-guide-workflow
slug: rknn-v250-sdk-guide-workflow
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

RKNN2 SDK V2.5.0・3/22**

[1. ソフトウェアスタックと基本概念](/ja/articles/rknn-v250-sdk-guide-overview/)

[2. 環境、バージョン、ボード接続](/ja/articles/rknn-v250-sdk-guide-environment/)

**ワークフローとインターフェイスの選択を開発**

[4. モデル変換と ONNX の編集](/ja/articles/rknn-v250-sdk-guide-conversion/)

[5. 量子化、混合量子化、QAT](/ja/articles/rknn-v250-sdk-guide-quantization/)

[6. 推論、精度、性能、メモリの評価](/ja/articles/rknn-v250-sdk-guide-evaluation/)

[7. Runtime のライフサイクル、レイアウト、メモリ](/ja/articles/rknn-v250-sdk-guide-runtime-basics/)

[8. ゼロコピー API と入出力の制約](/ja/articles/rknn-v250-sdk-guide-zero-copy/)

[9. C API によるデプロイとコード生成](/ja/articles/rknn-v250-sdk-guide-c-deployment/)

[10. Toolkit Lite2 による Python デプロイ](/ja/articles/rknn-v250-sdk-guide-lite-deployment/)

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

## 1.3 開発プロセスとインターフェースの選択 {#13-development-process-and-interface-selection}

### 1.3.1 総合モデル開発プロセス {#131-general-model-development-process}

ユーザーは、RKNN開発の全体的なステップを理解するために、次のフローチャートを参照することができます。 プロセスは、モデル変換、モデル評価、オンボードの展開と実行の3つの部分に主に分けられます。

![図1-5 RKNN開発フローチャート](/assets/images/rknn-v250/sdk-guide/en/p025-figure-01.webp)

図 1-5 RKNN 開発フローチャート

## 1. . モデル転換: {#1-model-conversion}

この段階では、RKNPUプラットフォーム上で効率的な推論を行うRKNN形式にオリジナルのディープラーニングモデルが変換されます。 このステージには、次の5つのステップが含まれます。

. . オリジナルのモデルを入手:ディープラーニングモデルの入手・訓練 ONNX、PyTorch、TensorFlowなどの主流フレームワークを使用することをお勧めします。

. . モデル構成: 正規化パラメーター、量子化パラメータ、ターゲットプラットフォームなど、RKNN-Toolkit2で必要な構成を行います。

. . モデルローディング: 適切なロードインターフェイスを使用してモデルをRKNN-Toolkit2に輸入し、モデルフレームワークに従って正しいロードインターフェイスを選択します。

d. . モデルビルド: rknn.build() インターフェイスで RKNN モデルをビルドします。ハードウェアのモデルの推論性能を向上させるために、量子化を実行するかどうかを選択できます。

. . 型式のエクスポート: RKNNモデルを、その後の展開のための rknn.export_rknn() インターフェイスでファイル(.rknn形式)としてエクスポートします。

詳細は、セクション2.1一般モデル変換を参照してください。

**2.モデル評価:**

今回のステージの主な目標は、モデルの推論結果、推論性能、メモリ使用量などの重要な指標を評価することです。 評価の主なステップは以下の通りです。

. . ボード接続モデルのデバッグ: Python を使用して、RKNPU プラットフォームに接続して、モデルの推論を実行し、結果の精度を確認します。 出力結果の入力データと後処理のプリプロセスをカバーし、基板上で正しく動作するようにします。

. . 精度評価: 量子モデルと浮動小数点モデルの推論結果と、量子化エラーのソースを分析するために、 rknn.accuracy_analysis() インターフェイスを使用して、差を比較します。

. . パフォーマンス評価: RKNPUプラットフォーム上のモデルの推論性能を分析するために、rknn.eval_perf()インターフェイスを使用して、ユーザーはモデル構造をさらに最適化し、推論性能をスピードアップするのに役立ちます。

d. . メモリ評価: RKNPUプラットフォーム上のモデルのメモリ使用状況を理解するために、rknn.eval_memory()インターフェイスを使用して、ユーザーはモデル構造をさらに最適化し、メモリ使用量を最小限に抑えるのを支援します。

詳細は、C API で一般モデルを展開する 2.3 モデル評価 3.2 セクションを参照してください。

3.3 Toolkit Lite Python デプロイメント

3。 オンボードの展開と実行:**

実際の展開やモデルの実行を想定したステージです。 一般的に、次の手順が含まれます。

. . 初期化: RKNN モデルを RKNPU プラットフォームにロードし、事前処理の準備を行います。

. . プリプロセスモデル: RKNPU プラットフォームに侵入し、推論の準備するデータをロードします。

. . モデル推論: 推論操作を実行し、入力データをモデルに渡し、推論結果を得る。

d. . 後処理:後処理の推論結果を得、後処理結果をアプリケーション側へ渡して下さい。

. . リリース: 推論プロセスをコンパイルした後、モデルリソースを解放し、RKNNモデルが他のタスクで使用できるようにします。

詳細は、セクション 3.3 Toolkit Lite Python の展開を参照してください。

これらの3つのステップは、完全なRKNN開発プロセスを構成するため、人工知能モデルが正常に変換され、デバッグ、評価され、最終的にRKNPUで効率的な展開が可能であることを確認します。

### 1.3.2 インターフェイス選択 {#132-interface-selection}

RKNN2 SDKは、オンボードの呼び出し方法2つを提供します。ユーザーは、以下の手順に従って選択します。

| 方法 | 中国語(簡体) | 適当なシナリオ |
| --- | --- | --- |
| RKNNランタイム(C API) | C / C++ | 生産展開、パフォーマンス重視のシナリオ |
| RKNN-Toolkit Lite2(Python API) の使い方 | フィードバック | 船内検証、試作開発の迅速化 |

二つの違い:

パフォーマンス:C APIは最高のパフォーマンスを実現します。ツールキットLiteは、Pythonのラッパーのオーバーヘッドにより若干低くなります。

開発の利便性: Toolkit Liteは、より便利な(Pythonプログラミング、クロスコンパイルは必要ありません)。C APIは、クロスコンパイルとオンボードアプリケーションへの統合が必要です。

機能完全性:C APIは、高度な機能(ゼロコピー、NPUマルチコア、マトリックスの乗算インターフェイス、動的形状、SRAM、モデル暗号化など)の完全なセットをサポートしています。 Toolkit Liteは、オンボードの検証を素早くターゲットとし、より高度な機能が少ないカバーします。

選択の提案:

生産展開/パフォーマンス重視のシナリオ:C API を使用して、最適な性能と完全な機能を提供し、暗号化されたモデルの展開などのセキュリティ機能をサポートしています。

オンボード検証/プロトタイプ開発: Toolkit Lite を使用。クロスコンパイルは必要ありません。そして、変換された .rknn モデルで、推論結果はすぐにボード上で検証することができます。

Note: 2つのインターフェイスの詳細な使用については、3.2 C API と 3.3 Toolkit Lite Python デプロイメントで一般モデルを展開するを参照してください。

### 1.3.3 モデル変換と展開アーティファクト {#133-model-conversion-and-deployment-artifacts}

モデル変換後に生成された展開アーティファクトは以下の通りです。

| ファイル/ディレクトリ | 説明 |
| --- | --- |
| .rknn(クン) | RKNNモデルファイル、モデル構造と重量を含む |
| C++ デプロイ例コード(オプション) | rknn.export_rknn() または rknn.codegen() インターフェイスの cpp_gen_cfg パラメータを介して生成される。それは、パフォーマンスをテストし、精度を直接検証するために使用できる、二次開発に使用できる |

注:RKNN2でエクスポートされたモデルは、単一の.rknnファイル(モデル構造と重量を1に統合)です。 デプロイ中に、.rknn モデルがボードに転送される必要があります。C API の展開は rknn_init() 経由でロードされ、Toolkit Lite2 の展開は init() 経由でロードします。 モデルの暗号化デプロイメントシナリオでアーティファクトの説明については、 4.2.2 モデル暗号化デプロイメントを参照してください。

{% endraw %}
