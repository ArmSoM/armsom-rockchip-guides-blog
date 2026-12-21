---
title: RKNN2 SDK V2.5.0・ソフトウェアスタックとコアコンセプト
description: RKNN2 SDK V2.5.0・ソフトウェアスタックとコアコンセプト・完全開発ガイドシリーズ
excerpt: ソフトウェアスタックとコアコンセプト
translation_key: rknn-v250-sdk-guide-overview
slug: rknn-v250-sdk-guide-overview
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

RKNN2 SDK V2.5.0・1/22**

**ソフトウェアスタックとコアコンセプト**

[2. 環境、バージョン、ボード接続](/ja/articles/rknn-v250-sdk-guide-environment/)

[3. 開発フローとインターフェースの選択](/ja/articles/rknn-v250-sdk-guide-workflow/)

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

## 1. . 概要と開発準備 {#1-overview-and-development-preparation}

## 1.1 RKNN2 SDKの概要 {#11-rknn2-sdk-overview}

### 1.1.1 SDK のポジショニングと典型的なアプリケーションシナリオ {#111-sdk-positioning-and-typical-application-scenarios}

#### 1.1.1.1 RKNNソフトウェアスタックの概観 {#1111-overview-of-the-rknn-software-stack}

RKNN ソフトウェア スタックを使用すると、ユーザーは AI モデルを Rockchip チップに迅速に展開できます。全体的な枠組みは次のとおりです。

![図1-1 RKNNソフトウェアスタック](/assets/images/rknn-v250/sdk-guide/en/p010-figure-01.webp)

図 1-1 RKNN ソフトウェア スタック

RKNPU を使用するには、ユーザーはまずコンピューター上で RKNN-Toolkit2 ツールを実行し、トレーニングされたモデルを RKNN 形式のモデルに変換し、RKNN C API または Python を使用して開発ボードにインストールする必要があります。

#### 1.1.1.2 RKNN-TOOLKIT2 の機能への導入 {#1112-introduction-to-rknn-toolkit2-features}

RKNN-Toolkit2 は、ユーザーがコンピュータ上でモデルを変換、推論、評価できるようにする開発スイートです。 RKNN-Toolkit2 のメイン図は次のとおりです。

![図1-2 RKNN-Toolkit2ソフトウェア図](/assets/images/rknn-v250/sdk-guide/en/p011-figure-01.webp)

図 1-2 RKNN-Toolkit2 ソフトウェア図

このツールキットは、次の機能を実行するための便利な Python インターフェイスを提供します。

1. モデル変換:PyTorch、ONNX、TensorFlow、TensorFlow Lite、Caffe、DarkNet、およびRKNNモデルへのその他のモデルの変換をサポート。

2. 定量機能:フローティングポイントモデルを固定ポイントモデルに定量化するサポート。 混合定量化機能も対応しています。

3. モデル推論: RKNN のモデルを、受精および受容結果を得るために指定された NPU 装置に配布し、または RKNN モデルを実行し、推論結果を得るためのコンピュータ上の NPU をシミュレートします。

4. パフォーマンスとメモリ評価:RKNNモデルを指定されたNPUデバイスに配布し、実際のデバイス上で実行する際にモデルのパフォーマンスとメモリ使用量を評価します。

5. 量子化精度分析:この機能は、量子モデルの各層の推論結果とフローティングポイントモデルのそれの間のコサイン距離とユークリッド距離を与えます。これにより、量子化エラーの解析がいかに行われるかを容易にし、量子化モデルの精度を向上させるための情報を提供します。

6. モデル暗号化: AES-256- CTR および RSA-OAEP のハイブリッド暗号化方式を使用して RKNN モデルを暗号化してモデルの知的特性を保護します。

#### 1.1.1.3 ロンランタイム機能への導入 {#1113-introduction-to-rknn-runtime-features}

RKNN Runtimeは、RKモデルをロードし、NPUドライバを呼び出すことで、NPU上でRKNNモデルを推論する責任を負います。 RKNNモデルを推論すると、出力の処理後処理とNPU上でモデルを実行して、生入力データの事前処理が3つのプロセスが関与する。 型式入力フォーマットや量子化方式により、RKNN Runtimeは一般的なAPIとゼロコピーAPIの2つの処理フローを提供します。

一般的な API のインフェレンス: 使いやすく、低バリアの API をシンプルに提供します。 図1-3に示す処理は、図1-3で示します。 データ正規化、量子化、データレイアウトフォーマット変換、および解体はCPU上で実行され、モデルがNPUで実行されます。

![図1-3 汎用APIのデータ処理フロー](/assets/images/rknn-v250/sdk-guide/en/p012-figure-01.webp)

図1-3 汎用APIのデータ処理フロー

ゼロコピー API の推論: プロセスは図1-4で示されます。 一般的なAPIのデータの処理フローを最適化します。 NPU 出力のデータレイアウトフォーマット変換と CPU や NPU 上での解体処理が実行される間、正規化、およびモデルの推論はすべて NPU で行われます。 ゼロコピーAPIは、入力データフローを処理する一般的なAPIよりも効率的です。 さまざまなIPコア間でデータをコピーすることなく、CPUとDDR帯域幅の消費を削減するデータをサポートしています。 例えば、カメラで取得したデータやデコードから取得したデータは、ゼロコピーでNPUにインポートできます。

![図1-4 ゼロコピーAPIのデータ処理フロー](/assets/images/rknn-v250/sdk-guide/en/p012-figure-02.webp)

図1-4 ゼロコピーAPIのデータ処理フロー

ユーザーの入力データに仮想アドレスのみが含まれている場合、一般的なAPIのみが使用できます。ユーザーの入力データに物理的なアドレスやfdがある場合、APIのセットを両方使用できます。

### 1.1.2 ハードウェアプラットフォームとデプロイメントモードをサポート {#112-supported-hardware-platforms-and-deployment-modes}

このドキュメントは、次のハードウェア プラットフォームに適用されます。

RV1103、RV1103B、RV1106、RV1106B、RK2118、RK3562、RK3566シリーズ、RK3568シリーズ、RK3576、RK3588シリーズ、RV1126B

注意: RK3566_RK3568は、この文書のRK3566/RK3568シリーズを示すために使用されます。 RK3588は、この文書のRK3588/RK3588Sシリーズを示すために使用されます。

### 1.1.3 規約、略語、文書条約 {#113-terms-abbreviations-and-document-conventions}

このセクションでは、このドキュメントで一般的に使用される用語と省略語について説明します。

ハードウェアとデプロイメント

ボード接続の推論: PCはUSBを介して開発ボードに接続されています。PC側でRKNN-Toolkit2によって推論が開始され、開発ボードのNPU上でモデルが実行されます。 型式確認・精度解析に用いられる。

モデルとテナー

RKNNモデル: RKNPU上で実行するモデルファイル、.rknn拡張子。

テナー:データメモリと属性情報(形状/dtype/レイアウトなど)を含む多次元配列を表すデータ構造。

データ型(dtype):FP32/FP16/INT8/UINT8のようなテンソルの要素のデータ タイプ。

データレイアウト(レイアウト):NCHW / NHWC / NC1HWC2などのメモリのテンソルの配置。

NC1HWC2: NPU に最適化されたメモリレイアウトフォーマットで、ブロック内のチャンネル寸法を格納し、NPU アクセス効率を改善します。 異なるプラットフォーム上のサブチャネル数が 3.1.2 NPU レイアウトで記述されています。

量子化

定量化モデル:INT8などの高精度データ型で動作するモデル。スケールとzero_pointパラメータは量子化/定量化に必要です。

非定量モデル:FP16データ型で動作するモデル。量子化パラメータは必要ありません。

ドキュメント・コンベンション

\# から始まる行はコメントです。

&lt;&gt;のコンテンツは、パラメータプレースホルダーで、実際の値に置き換えるべきです。

インターフェイス関数名、パラメータ名、ファイル名はバックティックス(`)でラップされます。

このドキュメントに関与する詳細な API パラメータの説明については、対応する API リファレンスマニュアルを参照してください。

{% endraw %}
