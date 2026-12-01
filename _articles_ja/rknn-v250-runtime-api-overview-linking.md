---
layout: article
title: RKNN Runtime C API V2.5.0 — プラットフォーム、ヘッダー、リンク
date: '2026-10-29'
author: ArmSoM
lang: ja
translation_key: rknn-v250-runtime-api-overview-linking
slug: rknn-v250-runtime-api-overview-linking
category: ai
tags:
- RKNN
- NPU
- RKNN-ツールキット2
- V2.5.0
- 実行時間
products: []
reference_products: []
description: RKNN Runtime C API V2.5.0 — プラットフォーム、ヘッダー、リンク | 完全なパラメーター、例、プラットフォーム制約
excerpt: RKNN Runtime C API V2.5.0 — プラットフォーム、ヘッダー、リンク | 完全なパラメーター、例、プラットフォーム制約
permalink: /ja/articles/rknn-v250-runtime-api-overview-linking/
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## プラットフォームスコープとソース {#platform-scope-and-source}

この記事はRKNN V2.5.0ベンダーPDFに従います。 ソースにリストされているチップとインターフェイスのみスコープです。 ArmSoM ボードでは、まず SoC、NPU ドライバー、Toolkit/Runtime、SDK/BSP、カーネルバージョンを確認してください。 ArmSoM ハードウェア検証は行いません。 ソース例と測定は、ArmSoM のテスト結果ではありません。

## シリーズナビゲーション {#series-navigation}

- [プラットフォーム、ヘッダー、リンク](/ja/articles/rknn-v250-runtime-api-overview-linking/)
- [メモリー所有物と一般/ゼロコピーフロー](/ja/articles/rknn-v250-runtime-api-conventions-zero-copy/)
- [デバイス、コンテキスト、初期化フラグ](/ja/articles/rknn-v250-runtime-api-device-context/)
- [モデル、テンソル、ダイナミック形状のクエリ](/ja/articles/rknn-v250-runtime-api-query/)
- [入力、実行、出力、動的形状](/ja/articles/rknn-v250-runtime-api-inference/)
- [センサーメモリ割り当てと同期](/ja/articles/rknn-v250-runtime-api-tensor-memory/)
- [Matrixの乗算APIと動的形状](/ja/articles/rknn-v250-runtime-api-matmul/)
- [カスタムオペレーター登録と属性](/ja/articles/rknn-v250-runtime-api-custom-operators/)
- [統計コード、テンソル、メモリ、拡張タイプ](/ja/articles/rknn-v250-runtime-api-types-common/)
- [マトリックス多様体構造](/ja/articles/rknn-v250-runtime-api-types-matmul/)
- [カスタム演算子タイプと非推奨APIマイグレーション](/ja/articles/rknn-v250-runtime-api-types-custom-migration/)

{% raw %}

<!-- source EN p6 unit 0 -->

## 1. . 参照マニュアルの概要 {#1-reference-manual-overview}

<!-- source EN p6 unit 1 -->

RKNN C API は、RKNPU Runtime (runtime Library) の C 言語インタフェースです。RKNN C API を使用することで、開発者は NPU の計算力を効率的に使用でき、RKNN モデルの推論や行列の乗算処理タスクを実行できます。この記事では、各関数、データ構造、RKNN C API のコード定義を記述しています。

<!-- source EN p6 unit 2 -->

### 1.1 適当な版 {#11-applicable-version}

<!-- source EN p6 unit 3 -->

このドキュメントは RKNPU のランタイムリリースバージョン V2.5.0 に対応します(リビジョン履歴を参照してください)。 本ドキュメントに記載されているインターフェースは、V2.5.0 に基づいています。

<!-- source EN p6 unit 4 -->

### 1.2 サポートされているプラットフォーム {#12-supported-platforms}

<!-- source EN p6 unit 5 -->

このドキュメントは、次のハードウェア プラットフォームに適用されます。

<!-- source EN p6 unit 6 -->

RV1103

<!-- source EN p6 unit 7 -->

RV1103B

<!-- source EN p6 unit 8 -->

RV1106

<!-- source EN p6 unit 9 -->

RV1106B

<!-- source EN p6 unit 10 -->

RV1126B

<!-- source EN p6 unit 11 -->

RK2118

<!-- source EN p6 unit 12 -->

RK3562

<!-- source EN p6 unit 13 -->

RK3566シリーズ

<!-- source EN p6 unit 14 -->

RK3568シリーズ

<!-- source EN p6 unit 15 -->

RK3576シリーズ

<!-- source EN p6 unit 16 -->

RK3588シリーズ

<!-- source EN p6 unit 17 -->

### 1.3 ヘッダーファイルとランタイムライブラリ {#13-header-files-and-runtime-library}

<!-- source EN p6 unit 18 -->

異なる機能特性により、RKNN C APIのインターフェースは3つの部分に分けられます。各部分の関数、データ構造の定義、ヘッダファイルの間の対応する関係は次のとおりです。

<!-- source EN p6 unit 19 -->

1. RKNNモデルの展開のための基本的なインターフェイスとデータ構造を定義する「rknn_api.h」。

<!-- source EN p6 unit 20 -->

2. 「rknn_matmul_api.h」は、行列の乗算インタフェースとデータ構造を定義します。

<!-- source EN p6 unit 21 -->

3. 「rknn_custom_op.h」は、カスタム演算子インタフェースとデータ構造を定義します。

<!-- source EN p7 unit 22 -->

## 2. . コンパイルとリンク {#2-compilation-and-linking}

<!-- source EN p7 unit 23 -->

開発者がアプリケーションをコンパイルするときは、インターフェイス関数が配置されているヘッダファイルと、ハードウェアプラットフォームやシステムタイプに応じて対応するRKNPUランタイムライブラリへのリンクを必ず含める必要があります。以下はRKNN C APIヘッダーファイルとランタイムライブラリファイルについて説明します。

<!-- source EN p7 unit 24 -->

### 2.1 Linuxの {#21-linux}

<!-- source EN p7 unit 25 -->

1. について RK3562 , RK3566 シリーズ, RK3568 シリーズ, RK3576 シリーズ, RK3588 シリーズと RV1126B ハードウェアプラットフォーム、RKNPUランタイムライブラリファイルです。 librknnrt.so で に の に の の に は の に あります 。 `&lt;sdk_path&gt;` /rknpu2/runtimeディレクトリ、場所 `&lt;sdk_path&gt;` RockchipNPUソフトウェア開発キットのパスです。

<!-- source EN p7 unit 26 -->

2. RV1106/RV1103/RV1106B/RV1103Bのハードウェア プラットフォームでは、RKNPUのランタイム ライブラリファイルは`&lt;sdk_path&gt;`/rknpu2/runtimeディレクトリにあるlibrknnmrt.soです。

<!-- source EN p7 unit 27 -->

### 2.2 アンドロイド {#22-android}

<!-- source EN p7 unit 28 -->

AndroidプラットフォームでRKNN APIを呼び出すには2つの方法があります。

<!-- source EN p7 unit 29 -->

1) 直接librknnrt.soをリンクすることができます。

<!-- source EN p7 unit 30 -->

2) AndroidプラットフォームでHIDLが実装したlibrknn_api_android.soへのアプリケーションリンク。

<!-- source EN p7 unit 31 -->

CTS/VTSテストを渡す必要があるAndroidデバイスは、AndroidプラットフォームHIDL(librknn_api_android.soは行列の乗算とカスタム演算子機能が含まれていません)に基づいて実装されたRKNN APIを使用する必要があります。 デバイスがCTS / VTSテストを通過する必要がない場合、librknnrt.soを直接使用することをお勧めします(マトリックスの乗算とカスタムオペレータ機能を含みます)。 各インタフェースコールプロセスへのリンクはより短く、より良いパフォーマンスを提供することができます。

<!-- source EN p7 unit 32 -->

Android HIDL を使用した RKNN API のコードは、RK3562/RK3566/RK3568/RK3576/RK3588 Android システム SDK のベンダー/ロックチップ/ハードウェア/インターフェイス/ニューラルネットワークディレクトリにあります。 Androidシステムがコンパイルされた後、RKNPUに関連する一連のライブラリファイルが生成されます(アプリケーション開発のために、以下に示すように、librknn_api_android.soをリンクして使用する必要があります)。

<!-- source EN p7 unit 33 -->

```text
/vendor/lib/librknn_api_android.so
/vendor/lib/librknnhal_bridge.rockchip.so
/vendor/lib64/librknn_api_android.so
/vendor/lib64/librknnhal_bridge.rockchip.so
/vendor/lib64/rockchip.hardware.neuralnetworks@1.0.so
/vendor/lib64/rockchip.hardware.neuralnetworks@1.0-adapter-helper.so
/vendor/lib64/hw/rockchip.hardware.neuralnetworks@1.0-impl.so
/vendor/bin/hw/rockchip.hardware.neuralnetworks@1.0-service
```

<!-- source EN p7 unit 34 -->

あるいは、次のコマンドを使用して、上記ライブラリを別々に再コンパイルし、生成することができます。

<!-- source EN p7 unit 35 -->

```c
mmm vendor/rockchip/hardware/interfaces/neuralnetworks/ -j8
```

<!-- source EN p7 unit 36 -->

### 2.3 RK2118のプラットホーム {#23-rk2118-platform}

<!-- source EN p7 unit 37 -->

RK2118 のハードウェアプラットフォームでは、RKNPU のランタイムライブラリファイルは RK2118 のシステム SDK にあります。RKNN3_RK2118_Quick_Start.pdf のセクション「Prepare RK2118 SDK」を参照してください。

{% endraw %}

## ソースと編集ノート {#source-and-editorial-notes}

技術的な章は使用によって分裂されます。 コード、識別子、パラメータを保持します。 中国語は中国語のソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 数字なしでチャプターに発明された数字は追加されません。

ソースの洞窟: チャプター番号と出力例を保持します。たとえば、古いSDKのバージョンは現在のドキュメントバージョンではありません。 Runtime ソースは、第 3 章から 5 節までジャンプし、クエリのサブセクション番号を繰り返します。 rknn_initパラメータテーブルコールは無効に拡張され、後続タイプはuser_keyと共有級フィールドを記述します。 ネイティブの動的出力プロスは、RKNN_QUERY_CURRENT_OUTPUT_ATTRを使用しますが、その例ではRKNN_QUERY_CURRENT_NATIVE_OUTPUT_ATTRを使用します。 ネイティブ NHWC/NC1HWC2 の説明では、入力と出力を混同することもあります。 実際のV2.5.0ヘッダーと対象SDKに対して検証します。これらは検証済みの動作ではありません。 RK2118 のクロスリファレンスは、RKNN3_RK2118_Quick_Start.pdf と言います。現行ディレクトリには RKNN2 クイックスタートガイドが付属しています。

[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[ArmSoM ドキュメント](https://docs.armsom.org/)
