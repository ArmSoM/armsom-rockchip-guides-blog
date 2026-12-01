---
title: 'RKNN-Toolkit2 API リファレンス: 構成、変換、量子化および推論'
description: フレームワーク依存関係、すべてのツールキット2 API パラメータ、ハイブリッド定量化、精度/パフォーマンス/メモリ評価およびカスタム演算子の完全 V2.3.2 参照。
translation_key: 093-rockchip-rknn-toolkit2-api
slug: 093-rockchip-rknn-toolkit2-api
lang: ja
date: '2026-10-22'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- Sige3
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- Rockchip
- RKNN
- ツールキット2
- RK3588
- RK3576
keywords: ArmSoM Rockchip RKNN Toolkit2 Python API の定量化
excerpt: フレームワーク依存関係、すべてのツールキット2 API パラメータ、ハイブリッド定量化、精度/パフォーマンス/メモリ評価およびカスタム演算子の完全 V2.3.2 参照。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RKNN-Toolkit2 API リファレンス: 構成、変換、量子化および推論

## ArmSoM の適用性とソース {#armsom-applicability-and-source}

これは、ArmSoMテストレポートではなく、Rockchipプラットフォームリファレンスです。 ソース:RK-YH-YF-412、V2.3.2、22中国語と25英語ページ。 中国は中国ソースに従います。 英語は英語のソースに従い、ロシア語とドイツ語に完全に翻訳されます。 どちらもPDFには技術的な数字が含まれています。 すべてのコンテンツは、英語版イメージを発明することなく編集可能なテキスト、テーブル、コードです。 ソースは、RV1103/RV1103B/RV1106/RV1106B/RV1126B、RK2118、RK3562およびRK3566/3568/3588シリーズをカバーしていますが、具体的なArmSoM板のためのSDK/BSPまたはカーネルの組み合わせは指定しません。 NPUドライバ、Toolkit2/Runtime/Serverバージョン、ホストOS /アーキテクチャ、Python、フレームワーク、モデルフォーマットをチェックしてください。 ARM64にx64の機能を一般化しないでください。 バージョン、トップ-5、メモリ、SDK出力はArmSoMテストではなく、ソース例です。 V2.3.2は、ソーススナップショットで、最新のリリースに関するクレームではありません。

> 編集ノート:同じバージョンのソースはまだ異なります。 Ubuntu20.04 中国の Python セルは 3.8/3.9 ですが、英語は 3.8/3.8 と言います。 ARM64 セクションは Debian エントリ x64 をラベルします。 ソース値は妥当性を推測することなく保持されます。 すべてのカボチャの編集メモを参照してください。 API/コード例は ArmSoM 検証された適応ではありません。

[編集メモ](/docs/rockchip-rknn-toolkit2-api/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/)


<!-- source: EN PDF p4; unit 0 -->

## 1 条件 {#1-requirement}

<!-- source: EN PDF p4; unit 1 -->

### 1.1 適当な破片モデル {#11-applicable-chip-model}

<!-- source: EN PDF p4; unit 2 -->

RV1103

<!-- source: EN PDF p4; unit 3 -->

RV1103B

<!-- source: EN PDF p4; unit 4 -->

RV1106

<!-- source: EN PDF p4; unit 5 -->

RV1106B

<!-- source: EN PDF p4; unit 6 -->

RV1126B

<!-- source: EN PDF p4; unit 7 -->

RK2118

<!-- source: EN PDF p4; unit 8 -->

RK3562

<!-- source: EN PDF p4; unit 9 -->

RK3566シリーズ

<!-- source: EN PDF p4; unit 10 -->

RK3568シリーズ

<!-- source: EN PDF p4; unit 11 -->

RK3576シリーズ

<!-- source: EN PDF p4; unit 12 -->

RK3588シリーズ

<!-- source: EN PDF p4; unit 13 -->

注意: RK3566 / RK3568 / RK3576 / RK3588 集団的に参照される RK3566 系列 / RK3568 系列 / RK3576 系列 / RK3588 次のテキストのシリーズ。

<!-- source: EN PDF p4; unit 14 -->

### 1.2 要件の依存関係 {#12-requirements-dependencies}

<!-- source: EN PDF p4; unit 15 -->

オペレーティング システム環境の次の条件を満たすことを推薦します:

<!-- source: EN PDF p4; unit 16 -->

| オペレーティング システム版 | Ubuntu18.04 (x64) の | Ubuntu20.04 (x64) の | Ubuntu22.04 (x64) の | Ubuntu24.04 (x64) の |
| --- | --- | --- | --- | --- |
| Pythonのバージョン | 3.6 / 3.7 | 3.8 / 3.8 | 3.10 / 3.11 | 3.12 |

<!-- source: EN PDF p4; unit 17 -->

ARM64のため:

<!-- source: EN PDF p4; unit 18 -->

| オペレーティング システム版 | Debian10 (x64) | Debian11 (x64) | Debian12 (x64) |
| --- | --- | --- | --- |
| Pythonのバージョン | 3.6 / 3.7 | 3.8 / 3.8 | 3.10 / 3.11 / 3.12 |

<!-- source: EN PDF p4; unit 19 -->

注:

<!-- source: EN PDF p4; unit 20 -->

1\. pythonライブラリの依存関係の詳細については、doc/requirements*.txtを参照してください。

<!-- source: EN PDF p4; unit 21 -->

2\. このドキュメントは主にUbuntu 20.04 / Python3.8を例として使用しています。

<!-- source: EN PDF p4; unit 22 -->

### 1.3 ディープラーニングフレームワークをサポート {#13-supported-deep-learning-framework}

<!-- source: EN PDF p4; unit 23 -->

RKNN-Toolkit2がサポートするディープラーニングフレームワークには、カフェ、テノールフロー、テノールフローライト、ONNX、ダークネット、PyTorchなどがあります。

<!-- source: EN PDF p4; unit 24 -->

RKNN-Toolkit2と各ディープラーニングフレームワークのバージョン間の対応する関係は次のとおりです。

<!-- source: EN PDF p5; unit 25 -->

| RKNN-ツールキット2 | カフェ | TensorFlow | TFライト | ONNX | ダークネット | パイトーチ |
| --- | --- | --- | --- | --- | --- | --- |
| 1.4.0 1.4.2 1.5.0 1.5.2 | 1.0 | 1.12.0 ~2.8.0 | スキーマバージョン=3 | 1.7.0 ~1.10.0 | コミットID:810d7f7 | 1.6.0 ~1.10.1 |
| 1.6.0 | 1.0 | 1.12.0 ~2.14.0 | スキーマバージョン=3 | 1.7.0 ~1.14.0 | コミットID:810d7f7 | 1.6.0 ~1.13.1 |
| 2.0.0 2.1.0 2.2.0 | 1.0 | 1.12.0 ~2.14.0 | スキーマバージョン=3 | 1.7.0 ~1.14.1 | コミットID:810d7f7 | 1.10.1 ~2.1.0 |
| 2.3.0 2.3.2 | 1.0 | 1.12.0 ~2.14.0 | スキーマバージョン=3 | 1.7.0 ~1.17.0 | コミットID:810d7f7 | 1.10.1 ~2.4.0 |

<!-- source: EN PDF p5; unit 26 -->

注:

<!-- source: EN PDF p5; unit 27 -->

1\. TensorFlow のバージョンの互換性のため、TensorFlow 1.12.0 以前のバージョンでエクスポートされた pb ファイルは理論でもサポートされています。異なる TensorFlow バージョンの互換性の詳細については、公式のドキュメントを参照してください。 [https://www.tensorflow.org/guide/versions](https://www.tensorflow.org/guide/versions)

<!-- source: EN PDF p5; unit 28 -->

2\. TFLiteの異なるバージョンのスキーマは互いと互換性がないため、スキーマバージョンRKNN-Toolkit2に依存する異なるスキーマからエクスポートされたTFLiteモデルは、読み込み障害を引き起こす可能性があります。

<!-- source: EN PDF p5; unit 29 -->

3\. RKNN-Toolkit2 が使用するカフェプロトコルは、berkeley の公式な変更に基づいてプロトコルです。 berkeley の公式の変更に基づくプロトコルは、次のものから来ます: [https://github.com/BVLC/caffe/tree/master/src/caffe/proto](https://github.com/BVLC/caffe/tree/master/src/caffe/proto) とコミット ID は 828dd10. RKNN-Toolkit2 では、このベースでいくつかのOPを追加します。

<!-- source: EN PDF p5; unit 30 -->

4\. ONNX のリリース、opset、IR の各バージョンの対応は、onnxruntime の公式資料を参照してください：[https://github.com/microsoft/onnxruntime/blob/v1.10.0/docs/Versioning.md](https://github.com/microsoft/onnxruntime/blob/v1.10.0/docs/Versioning.md)

<!-- source: EN PDF p5; unit 31 -->

5\. DarkNetの公式Githubリンク: [https://github.com/pjreddie/darknet.](https://github.com/pjreddie/darknet.) RKNN-Toolkit2の現在の変換ルールは、マスターブランチの最新の投稿に基づいています(コミット番号:810d7f7)。

<!-- source: EN PDF p5; unit 32 -->

6\. PyTorchモデル(ねじ込みスクリプトモデル)をロードするときは、同じバージョンのPyTorchを使用してモデルをエクスポートし、モデルをRKNNモデルに変換することをお勧めします。 RKNNモデルに転送する際に、インフォニシデントが故障する可能性があります。

<!-- source: EN PDF p5; unit 33 -->

7\. ARM64はPyTorchとONNXのみをサポートしています。 他のフレームワークは現時点でサポートされていません。

<!-- source: EN PDF p6; unit 34 -->

## 2 RKNN-Toolkit2 API 説明 {#2-rknn-toolkit2-api-description}

<!-- source: EN PDF p6; unit 35 -->

### 2.1 RKNNの初期化とリリース {#21-rknn-initialization-and-release}

<!-- source: EN PDF p6; unit 36 -->

初期化/リリース関数グループは、必要に応じてRKNNオブジェクトを初期化およびリリースするためにAPIインターフェイスで構成されています。 RKNN()は、RKNN-Toolkit2のすべてのAPIインタフェースを使用する前に呼び出され、タスクが終了したときにオブジェクトを解放するためにrelease()メソッドを呼び出す必要があります。

<!-- source: EN PDF p6; unit 37 -->

RKNNオブジェクトが初期化されると、ユーザーはモデルの読み込み、ビルドなどの詳細なログ情報を印刷するために使用される動詞とverbose_fileパラメータを設定できます。動詞パラメータのデータタイプは bool です。このパラメータの値が True に設定されている場合、RKNN-Toolkit2 は詳細なログ情報を表示します。 verbose_file のデータタイプは文字列です。このパラメータの値はファイルパスに設定されている場合は、このログは True に書かれます(このファイルには)。

<!-- source: EN PDF p6; unit 38 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p6; unit 39 -->

```text
# Print the detailed log information.
rknn = RKNN(verbose=True)

…

rknn.release()
```

<!-- source: EN PDF p6; unit 40 -->

### 2.2 モデル構成 {#22-model-configuration}

<!-- source: EN PDF p6; unit 41 -->

RKNNモデルが構築される前に、コンフィグインターフェイスで最初にモデルを設定する必要があります。

<!-- source: EN PDF p6; unit 42 -->

| API | 設定 |
| --- | --- |
| 説明 | モデルをセットすると、パラメータが変換されます。 |
| パラメータ | mean_values: 入力の平均値。 パラメータ形式はリストです。 リストには、サブリストが1つ以上含まれている。 マルチ入力モデルは複数のサブリストに対応しています。 各サブリストの長さは入力のチャンネル数と一致しています。 例えば、パラメータが[[128,128,128]の場合、3つのチャネルの値から入力サブトラクト128を意味します。 デフォルト値は None で、全ての手段はゼロです。 |
| パラメータ | std_values:入力の正規化値。 パラメータ形式はリストです。 リストには、複数の正規化値のサブリストが含まれている。 マルチ入力モデルは複数のサブリストに対応しています。 各サブリストの長さは入力のチャンネル数と一致しています。 例えば、パラメータが[[128,128,128]の場合、平均値の3つの入力チャネルの値を意味し、128で区切る。 デフォルト値は None で、全ての std が 1 つであることを意味します。 |
| パラメータ | quant_img_RGB2BGR: 定量化されたイメージをロードするとき、RGB2BGR操作が最初に行われる必要があるかどうかを示します。 複数の入力がある場合、各入力の対応するパラメータは[True, True, False]などの「,」と分割されます。 デフォルト値は False です。 一般的にカフェモデルでは、この設定が使われています。 ほとんどのカフェモデルのトレーニングは、まずデータセット画像のRGB2BGR変換を実行します。 今回は、設定を True に設定する必要があります。 また、この設定はjpg/png/bmpの量子化された画像形式のみ有効です。 npy 形式の読み込み時にこの設定は無視されます。 そのため、モデル入力がBGRの場合、npyはBGR形式でも必要です。 この設定は、量子化ステージ(ビルドインターフェイス)や量子精度解析(accuracy_analysisインターフェース)で定量化画像を読み込むためにのみ使用し、最終RKNNモデルでは記録されません。 そのため、モデルの入力がBGRの場合、インポートされたイメージデータはBGR形式で、ツールキットの侵入やC-APIの実行機能を呼び出す前にも確認する必要があります。 |
| パラメータ | quantized_dtype: 定量化タイプ、現在サポートされている量子化タイプは "w8a8", "w8a16", "w4a8", "w16a8", "w16a16i" および "w16a16i_dfp" です。 デフォルト値は "w8a8" です。 - w8a8: 重量は8ビット非対称的な量的精度で、活性化値は8ビット非対称的な量的精度です。 (RK2118はサポートしていません) - w4a16:重量は4ビット非対称的な量的精度です、 有効化値は16ビットの浮動小数点精度です。(RK3576/RV1126Bのみサポート) - w8a16:重量は8ビット非対称定量精度で、活性化値は16ビットの浮動小数点精度です。(RK3562のみサポート) - w4a8:重量は4ビット非対称的な量的精度です、 有効化値は8ビット非対称的な量的精度です。(未サポート) - w16a16i:重量は16ビット非対称的な量的精度で、活性化値は16ビット非対称的な量的精度です。(RV1103 / RV1106のみがサポートされています) - w16a16i_dfp:重量は16ビット動的固定点定量的精度であり、 活性化値は16bitの動的固定ポイント定量精度です。(RV1103/RV1106のみ対応) |
| パラメータ | quantized_algorithm:各レイヤーの量子化パラメータを計算する際に使用される量子化アルゴリズム。 現在サポート: ノーマル、mmse、kl_divergence、gdq。 デフォルト値は正常です。 通常の量子化アルゴリズムの特徴は高速です。 推奨量子化データは、一般的に約20〜100個です。 より多くのデータでは、精度がさらに向上する可能性があります。 激しい反復方法により、mmse の量子化アルゴリズムは遅くなりますが、通常は通常のものよりも高い精度があります。 推奨量子化データは、一般的に約20〜50個です。 ユーザーは、量子化時間の長さに応じて、適切なデータ量を増加または減少することもできます。 kl_divergenceの量子化アルゴリズムはより正常な時間がかかりますが、mmseより大いにより少しです。 いくつかのシナリオ(機能分布が不均一の場合)では、より良い改善効果は「kl_divergence」によって得ることができます。推奨量子化データは一般的に約20〜100個です。 gdq 量子化アルゴリズムは w4a16 と w8a16 でのみ有効です。このアルゴリズムは w4a16 と w8a16 の重み精度を効果的に向上できます。推奨量子化データは 200 個以上です。 |
| パラメータ | quantized_method: 現在、レイヤー、チャンネル、グループ{SIZE} をサポートしています。 デフォルト値はチャンネルです。 - レイヤー:各重みは量子化パラメータの1セットしかありません。 - チャンネル:各重みチャネルには独自の量子化パラメータが設定されています。通常、チャネルはレイヤーよりも正確になります。 - グループ{サイズ}: 'チャンネルに基づいて、各出力チャネルの重みは、入力チャンネルの {SIZE} に応じて複数のグループに分割されます。各グループは、量子化パラメータのセットを持っています。 通常、group{SIZE} はチャンネルよりも正確です。 {SIZE} は 32 と 256 の間の複数の値で、例えば 'group32' または 'group128' です。 group{SIZE} は、現在 quantized_dtype = w4a16 の場合のみ有効です。 |
| パラメータ | float_dtype: 非定量化ケースで浮き上がるデータ型を指定するのに使われ、現在サポートされているデータタイプは float16 です。 デフォルト値は float16 です。 |
| パラメータ | optimization_level:モデル最適化レベル。 デフォルト値は3です。 モデルの最適化レベルを変更することで、モデル変換プロセスで使用されるいくつかのまたはすべての最適化ルールをオフにすることができます。 このパラメータのデフォルト値は3で、すべての最適化オプションがオンになっています。 値が2つまたは1つの場合、一部のモデルの精度に影響を及ぼす可能性のある最適化オプションをオフにします。 値が0の場合、すべての最適化オプションをオフにします。 |
| パラメータ | target_platform:RKNNモデルに基づいて、どのターゲットチッププラットフォームを使用するかを指定します。 'rv1103'、'rv1103b'、'rv1106'、'rv1106b'、'rv1126b'、'rk2118'、'rk3562'、'rk3566'、'rk3568'、'rk3576'、'rk3588'、および'rk3588'が現在サポートされています。 デフォルト値は None です。 |
| パラメータ | custom_string: RKNNモデルにカスタム文字列情報を追加し、ランタイムで情報を照会することができます。 デフォルト値は None です。 |
| パラメータ | remove_weight: 体重を取除き、RKNN スレーブモデルを全重み付けで共有してメモリ消費量を削減します。 デフォルト値は False です。 |
| パラメータ | compress_weight:RKNNモデルのサイズを減らすことができるモデルの重みを圧縮して下さい。 デフォルト値は False です。 |
| パラメータ | single_core_mode: RKNNモデルのサイズとメモリ消費量を減らすことができる単心モデルだけを生成するかどうか。 デフォルト値は False です。 RK3588/RK3576 専用機 デフォルト値は False です。 |
| パラメータ | model_pruning: 変形したRKNNモデルのサイズと計算をスパース重量でモデルに削減できるモデルを剪定する。 デフォルト値は False です。 |
| パラメータ | op_target: 各操作(NPU/CPU/GPU等)のターゲットを、フォーマット指定するのに使用されて{'op0_output_name':'cpu'、'op1_output_name':'cpu'、...}、またはop_typeを通して、フォーマットは{'op_type':'cpu'です、 'op0_output_name':'cpu'....}、またこれらの2つの混合の使用を、例えば、{'op_type':'cpu'、'op0_output_name':'cpu'.....}支えます。 デフォルト値は None です。'op0_output_name' と 'op1_output_name' は、対応する OP の出力テンショナー名で、 accuracy_analysis の機能の返された結果から取得できます。'cpu' と 'npu' は、このテンショナーに対応する OP の実行対象が CPU または NPU であることを示しています。 現在利用可能なオプションは、実行対象の「cpu」/「npu」/ 'gpu'/ 'auto'、および 'auto' が自動的に選択されます。 op_type では、accuracy_analysis の機能の返された結果から得られる。 このモデル内のこのop_typeですべてのOPの実行対象を設定できます。例えば、{'Add':'cpu', 'Expand':'cpu',....}. |
| パラメータ | dynamic_input : ユーザが指定した入力形状の複数のセットに応じて動的入力の機能をシミュレーションします。 フォーマットは[[[[]です。 input0_shapeA, input1_shapeA, ...], [input0_shapeB, input1_shapeB ,...],... デフォルト値は None で、実験的です。 たとえば、元のモデルの入力形状は[1,3,224,224]または[1,3,height,width]または[1,3),-1,-1]ですが、デプロイするモデルは、3つの入力形状をサポートする必要があります。[1,3,242,224]、[1,3,192,192]、 [1,3,160,160]、 dynamic_input =[[[[1,3,224]]], [[[1,3.192,192]]], [ [[1,3,160,160]]]]]]. 推論のためのRKNNモデルに変換すると、形状に対応する入力データは渡される必要があります。 注意: 1. 元のモデル自体が動的入力をサポートしているときのみ、この機能は有効にすることができます。そうしないとエラーが報告されます。 2. . 元のモデルの入力形状自体が動的の場合、ダイナミック軸のみ異なる値を設定できます。 |
| パラメータ | quantize_weight: rknn.buildの'do_quantization'が偽物であるとき、体重を量ることによって、rknnモデルのサイズを減らす。 デフォルト値は False です。 |
| パラメータ | remove_reshape:モデル入力と出力で「Reshape」をモデルランタイム性能を向上させることができます。デフォルトはFalseです。 Note: この設定を有効にすると、モデルの入力ノードまたは出力ノードの形状を変更できます。 変換プロセス中に警告印刷に注意を払う必要があります。また、デプロイ時に入力と出力形状の変更の影響を考慮する必要があります。 |
| パラメータ | sparse_infer:性能を改善するために既に分散されたモデルのスパースの不本意。 RK3576/RV1126B でのみ有効です。デフォルトは偽物です。 |
| パラメータ | enable_flash_attention: Flash Attentionを有効にするかどうか。 デフォルトは偽物です。 Note: FlashAttention は、https://arxiv.org/abs/2307.08691, のアクセラレーションと帯域幅の縮小による利用がキャッシュ・イン・ループ・実装で実現できます。 ただし、モデルサイズの増加が生じる場合があります。 特定のシナリオやモデルに基づいて、この機能を有効にするかどうかを選択します。 詳細は「RKNN Compiler サポートオペレーターリスト」の「exSDPAttention」の説明をご覧ください。 |
| パラメータ | auto_hybrid_cos_thresh:モデル量子化中に自動ハイブリッド量子化におけるコサイン距離のしきい値。 デフォルト値は 0.98 です。 |
| パラメータ | auto_hybrid_euc_thresh:モデル量子化中に自動ハイブリッド量子化におけるイークリン距離の閾値。 デフォルト値は None で、有効でないという意味です。 |
| 戻り値 | なし。 |

<!-- source: EN PDF p10; unit 47 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p10; unit 48 -->

```text
# model config
rknn.config(mean_values=[[103.94, 116.78, 123.68]],
     std_values=[[58.82, 58.82, 58.82]],
     quant_img_RGB2BGR=True,
     target_platform='rk3566')
```

<!-- source: EN PDF p10; unit 49 -->

### 2.3 ローディングモデル {#23-loading-model}

<!-- source: EN PDF p10; unit 50 -->

RKNN-Toolkit2は現在、Caffe、TensorFlow、TensorFlow Lite、ONNX、DarkNet、PyTorchのロード非RKNNモデルをサポートしています。 モデルをロードするときに異なる呼び出しインターフェイスがあります。 ローディングインターフェイスは、以下に記載されています。

<!-- source: EN PDF p10; unit 51 -->

#### 2.3.1 ローディングカフェモデル {#231-loading-caffe-model}

<!-- source: EN PDF p10; unit 52 -->

| API | load_caffe |
| --- | --- |
| 説明 | ロードカフェモデル。(ARM64で使用不可) |
| パラメータ | モデル:カフェモデル構造ファイルのパス(".prototxt"と同梱)。 |
| パラメータ | blobs: Caffeモデルバイナリデータファイル(.caffemodel で十分)のパス。 |
| パラメータ | input_name:カフェモデルに複数の入力がある場合、このパラメータで入力層名の順序を指定できます。例えば、['input1','input2','input3'] など、名前はモデルの入力名と一致する必要があることに注意します。デフォルト値は None です。つまり、シーケンスは Caffe モデルファイル(.prototxt のファイル)によって自動的に与えられることを意味します。 |
| 戻り値 | 0: 正常にインポートします。 |
| 戻り値 | -1: インポート失敗。 |

<!-- source: EN PDF p11; unit 54 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p11; unit 55 -->

```text
# Load the mobilenet_v2 Caffe model in the current path
ret = rknn.load_caffe(model='./mobilenet_v2.prototxt',
          blobs='./mobilenet_v2.caffemodel')
```

<!-- source: EN PDF p11; unit 56 -->

#### 2.3.2 ロードテノールフローモデル {#232-loading-tensorflow-model}

<!-- source: EN PDF p11; unit 57 -->

| API | load_tensorflow |
| --- | --- |
| 説明 | ロードテノールフローモデル。(ARM64では使用不可) |
| パラメータ | tf_pb:TensorFlowモデルファイルのパス(.pb で指定) |
| パラメータ | 入力:モデルの入力ノード(演算子名)、複数のノードで入力するようになりました。 入力ノードの文字列はリストにすべて配置されます。 |
| パラメータ | input_size_list:入力ノードの形状、すべての入力形状はリストに配置されます。 ssd_mobilenet_v1モデルの一例として、input_size_listパラメータは[[[1,300,300,3]]]に設定する必要があります。 |
| パラメータ | 出力:モデルの出力ノード(操作名)、複数のノードで出力できるようになりました。 出力ノードはリストにすべて配置されます。 |
| パラメータ | input_is_nchw:モデルの入力レイアウトが既にNCHWであるかどうか。 デフォルト値は False で、デフォルトの入力レイアウトは NHWC です。 |
| 戻り値 | 0: 正常にインポートします。 |
| 戻り値 | -1: インポート失敗。 |

<!-- source: EN PDF p11; unit 58 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p11; unit 59 -->

```text
# Load ssd_mobilenet_v1_coco_2017_11_17 TF model in the current path
ret = rknn.load_tensorflow(tf_pb='./ssd_mobilenet_v1_coco_2017_11_17.pb',
            inputs=['Preprocessor/sub'],
            outputs=['concat', 'concat_1'],
            input_size_list=[[300, 300, 3]])
```

<!-- source: EN PDF p12; unit 60 -->

#### 2.3.3 ロードテノールフローライトモデル {#233-loading-tensorflow-lite-model}

<!-- source: EN PDF p12; unit 61 -->

| API | load_tflite |
| --- | --- |
| 説明 | ロードテナーフローライトモデル。(ARM64では使用不可) |
| パラメータ | モデル:TensorFlow Liteモデルファイルのパス(.tfliteと同梱) |
| パラメータ | input_is_nchw:モデルの入力レイアウトが既にNCHWであるかどうか。 デフォルト値は False で、デフォルト入力レイアウトは NHWC です。 |
| 戻り値 | 0: 正常にインポートします。 |
| 戻り値 | -1: インポート失敗。 |

<!-- source: EN PDF p12; unit 62 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p12; unit 63 -->

```text
# Load the mobilenet_v1 TF-Lite model in the current path
ret = rknn.load_tflite(model='./mobilenet_v1.tflite')
```

<!-- source: EN PDF p12; unit 64 -->

#### 2.3.4 ONNXモデルの読み込み {#234-loading-onnx-model}

<!-- source: EN PDF p12; unit 65 -->

| API | load_onnx |
| --- | --- |
| 説明 | ONNXモデルをロードします。 |
| パラメータ | モデル: ONNX のモデルファイル (.onnx で拡張子が付けられます) のパス。 |
| パラメータ | 入力:モデルの入力ノード(演算子名)、複数のノードで入力するようになりました。 入力ノードの文字列はリストにすべて配置されます。 デフォルト値は None で、モデルから取得します。 |
| パラメータ | input_size_list:入力ノードの形状、すべての入力形状はリストに配置されます。 入力が設定されている場合、input_size_listも設定する必要があります。 不燃性はなしです。 |
| パラメータ | input_initial_val:モデル入力の初期値を設定し、フォーマットはndarrayリストです。 デフォルト値は None です。 主に一定の入力を固定するために使用しました。 定数として修正する必要はありません入力のために、それは[なし、np.array([1])]のようなNoneに設定することができます。 |
| パラメータ | 出力:モデルの出力ノード(操作名)、複数のノードで出力できるようになりました。 出力ノードはリストにすべて配置されます。 デフォルト値は None で、モデルから取得します。 |
| 戻り値 | 0: 正常にインポートします。 |
| 戻り値 | -1: インポート失敗。 |

<!-- source: EN PDF p12; unit 66 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p13; unit 67 -->

```text
# Load the arcface onnx model in the current path
ret = rknn.load_onnx(model='./arcface.onnx')
```

<!-- source: EN PDF p13; unit 68 -->

#### 2.3.5 ダークネットモデルの読み込み {#235-loading-darknet-model}

<!-- source: EN PDF p13; unit 69 -->

| API | load_darknet |
| --- | --- |
| 説明 | DarkNetモデルをロードします。 (ARM64では使用できません) |
| パラメータ | モデル: DarkNet モデル構造ファイルのパス(.cfg で指定) |
| パラメータ | 重量: 体重ファイルのパス(.weight で十分) |
| 戻り値 | 0: 正常にインポートします。 |
| 戻り値 | -1: インポート失敗。 |

<!-- source: EN PDF p13; unit 70 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p13; unit 71 -->

```text
# Load the yolov3-tiny DarkNet model in the current path
ret = rknn.load_darknet(model='./yolov3-tiny.cfg',
           weight= './yolov3.weights')
```

<!-- source: EN PDF p13; unit 72 -->

#### 2.3.6 読み込みPyTorchモデル {#236-loading-pytorch-model}

<!-- source: EN PDF p13; unit 73 -->

| API | load_pytorch |
| --- | --- |
| 説明 | ロードPyTorchモデル。 Quantization Aware Training (QAT) のモデルをサポートしているが、アップデートトーチバージョンを '1.9.0' 以上必要。 |
| パラメータ | モデル: PyTorchモデル構造ファイルのパス(".pt" で拡張子)、および、モデルをトーチスクリプト形式で必要とします。 |
| パラメータ | input_size_list:入力ノードの形状、すべての入力形状はリストに配置されます。 |
| 戻り値 | 0: 正常にインポートします。 |
| 戻り値 | -1: インポート失敗。 |

<!-- source: EN PDF p13; unit 74 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p13; unit 75 -->

```text
# Load the PyTorch model resnet18 in the current path
ret = rknn.load_pytorch(model='./resnet18.pt',
           input_size_list=[[1,3,224,224]])
```

<!-- source: EN PDF p14; unit 76 -->

### 2.4 ビル RKNNモデル {#24-building-rknn-model}

<!-- source: EN PDF p14; unit 77 -->

| API | ビルド |
| --- | --- |
| 説明 | インポートモデルに応じて対応するRKNNモデルを構築します。 |
| パラメータ | do_quantization:モデルを定量化するかどうか。デフォルト値は真です。 |
| パラメータ | dataset: 量子化パラメータの整合のための入力データセット。 現在、テキストファイルフォーマットをサポートしており、ユーザーは画像(jpgまたはpng)のパスや、修正に使用するnpyファイルを配置することができます。 各行のファイルパス。 たとえば: a.jpg b.jpg や a.npy b.npy 複数の入力がある場合、対応するファイルはスペースによって分けられます。 など: a.jpg a2.jpg b.jpg b2.jpg または a.npy a2.npy b.npy b2.npy Note: 一般的には、予測シーンと一致している定量化画像を選択することを推奨しています。 |
| パラメータ | rknn_batch_size: 入力のバッチ サイズを調整するために使用します。デフォルトは None です。 1 を超える場合、NPU は複数の入力画像のフレームを継承したり、1 つの推論でデータを入力することができます。 例えば、MobileNetのオリジナル入力は[1,224,224,3]で、出力形状は[1,1001]です。 rknn_batch_size が 4 に設定されると、MobileNet の入力形状は [4,224, 3] になり、出力形状は [4, 1001] になります。 注意: 1. rknn_batch_sizeはNPUマルチコアプラットフォームでのみ性能(コア利用率)を向上させることができるため、NPUコアの個数に合わせてrknn_batch_sizeの値が推奨されます。 2. . rknn_batch_sizeが変更された後、入力と出力の形状が変更されます。 そのため、インフェレンスの入力は正しいサイズに設定する必要があります。 返された出力をポスト処理で処理することも必要です。 |
| パラメータ | auto_hybrid: 精度やオーバーフローを調整するために自動ハイブリッド定量を有効にするかどうか。 デフォルト値は False で、調整が行わない。 モデルは定量化されると、auto_hybrid が、指定された境界下にあるコサイン距離と、指定した境界下から FP16 計算(現在のところ 'w8a8' 量子化のためにのみサポート) で動作を変換します。 モデルは定量化されていない場合、auto_hybrid が FP16 値範囲を超えた動作を INT16 計算に変えることを可能にします。 注意: 1. 設定インターフェースのauto_hybrid_cos_threshとauto_hybrid_euc_threshを使用して、コサイン距離とエクリッド距離の境界を設定できます。 |
| 戻り値 | 0: 正常にビルドします。 |
| 戻り値 | -1: ビルド失敗。 |

<!-- source: EN PDF p15; unit 79 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p15; unit 80 -->

```text
# Build and quantize RKNN model
ret = rknn.build(do_quantization=True, dataset='./dataset.txt')
```

<!-- source: EN PDF p15; unit 81 -->

### 2.5 エクスポート RKNN モデル {#25-export-rknn-model}

<!-- source: EN PDF p15; unit 82 -->

ビルドインターフェースで構築したRKNNモデルは、ファイルとして保存でき、デプロイメントをモデル化できます。

<!-- source: EN PDF p15; unit 83 -->

| API | export_rknn |
| --- | --- |
| 説明 | 指定されたファイルでRKNNモデルを保存します( ".rknn" で追加)。 |
| パラメータ | export_path:生成されたRKNNモデルファイルのパス。 |
| 戻り値 | 0: 成功する輸出。 |
| 戻り値 | -1: エクスポートが失敗しました。 |

<!-- source: EN PDF p15; unit 84 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p15; unit 85 -->

```text
# save the built RKNN model as a mobilenet_v1.rknn file in the current path
ret = rknn.export_rknn(export_path='./mobilenet_v1.rknn')
```

<!-- source: EN PDF p15; unit 86 -->

### 2.6 RKNNモデルの読み込み {#26-loading-rknn-model}

<!-- source: EN PDF p15; unit 87 -->

| API | load_rknn |
| --- | --- |
| 説明 | RKNNモデルをロードします。 RKNNモデルをロードした後、モデル構成のステップを実行し、モデルのロードとRKNNモデルの構築を行う必要はありません。 ロードされたモデルは、NPUハードウェアに接続し、推論や性能データ取得に限られます。 シミュレータや精度解析では使用できません。 |
| パラメータ | path: RKNNモデルファイルのパス。 |
| 戻り値 | 0: 成功に荷を積んで下さい。 |
| 戻り値 | -1: 失敗した負荷。 |

<!-- source: EN PDF p15; unit 88 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p16; unit 89 -->

```text
# Load the mobilenet_v1 RKNN model in the current path
ret = rknn.load_rknn(path='./mobilenet_v1.rknn')
```

<!-- source: EN PDF p16; unit 90 -->

### 2.7 実行時間環境を初期化 {#27-initialize-the-runtime-environment}

<!-- source: EN PDF p16; unit 91 -->

推論や性能評価の前に、ランタイム環境を初期化する必要があります。このインターフェイスは、ランタイム(ハードウェアプラットフォームまたはソフトウェアシミュレータ)の種類を決定します。

<!-- source: EN PDF p16; unit 92 -->

| API | init_runtime |
| --- | --- |
| 説明 | 実行環境を初期化します。 |
| パラメータ | 対象: ターゲットハードウェアプラットフォームは、rv1103'、rv1103b'、rv1106'、rv1106b'、rv1126b'、'rk3562'、'rk3566'、'rk3568'、'rk3576'、および'rk3588'をサポートしています。 デフォルト値は「なし」で、モデルがシミュレータ上で実行されることを意味します。 Note: ターゲットが None に設定されると、ビルドまたは hybrid_quantization インターフェイスは最初に呼び出される必要があります。 |
| パラメータ | device_id: デバイス識別番号、複数のデバイスがPCに接続されている場合は、このパラメータは「list_devices」インターフェイスを呼び出すことで取得できる指定する必要があります。 デフォルト値は None です。 |
| パラメータ | perf_debug:性能評価のためのデバッグモードの選択。 デバッグモードでは、各レイヤーの実行時間を取得することが出来ます。それ以外の場合は、モデルの実行時間のみが付与できます。 デフォルト値は False です。 |
| パラメータ | eval_mem:メモリ評価モードに入るかどうか。 True を設定した場合、eval_memory インターフェイスはモデルの実行メモリ使用量を後から取得できます。 デフォルト値は False です。 |
| パラメータ | async_mode:非同期モードを使用するかどうか。 デフォルト値は False です。 推論インターフェイスを呼び出すと、入力画像、モデルの実行、および推論結果の取得の設定が伴います。 非同期モードが有効になっている場合、前のフレームの推論と同時に現在のフレームの入力をセットすると、最初のフレームに加えて、各フレームは設定入力時間を非表示にすることができ、パフォーマンスを向上させることができます。 非同期モードでは、毎回インフェレンス結果が返されます。(未対応) |
| パラメータ | core_mask: 実行時にNPUコアを設定。 サポートされているプラットフォームは、RK3588 / RK3576で、サポートされている構成は次のとおりです。 RKNN.NPU_CORE_AUTO: 現在のアイドルNPUコアで自動的に実行される自動スケジューリングモデルを示します。 RKNN.NPU_CORE_0: NPU0 コアで実行中のインサイダー。 RKNN.NPU_CORE_1: NPU1 コアで実行中のインサイダー。 RKNN.NPU_CORE_2: NPU2 コアで実行中のインサイダー。 RKNN.NPU_CORE_0_1: NPU0とNPU1コアを同時に実行するインサイダー。 RKNN.NPU_CORE_0_1_2: NPU0、NPU1、NPU2 のコアで同時に動くことを示す。 RKNN.NPU_CORE_ALL:プラットフォームに応じてNPUコアの数で実行されているインサイダー。 デフォルト値は「RKNN.NPU_CORE_AUTO」です。 注意: RK3576は2コアしかないので、NPU_CORE_2とNPU_CORE_0_1_2は設定できません。 |
| パラメータ | fallback_prior_device: OPがNPUでサポートされていないときに、フォールバックの先行デバイスを設定します。 現在サポートしています。'gpu'または'cpu'、'gpu'は、gpuハードウェアを持っているプラットフォームのみ有効です。 デフォルト値は'cpu' です。 |
| 戻り値 | 0: 実行時間環境を正常に初期化します。 |
| 戻り値 | -1:ランタイム環境の初期化が失敗しました。 |

<!-- source: EN PDF p17; unit 94 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p17; unit 95 -->

```text
# Initialize the runtime environment
ret = rknn.init_runtime(target='rk3566')
```

<!-- source: EN PDF p17; unit 96 -->

### 2.8 RKNNモデルへの推論 {#28-inference-with-rknn-model}

<!-- source: EN PDF p17; unit 97 -->

このインターフェイスは、RKNNモデルの推論をキックオフし、推論の結果を得る。

<!-- source: EN PDF p17; unit 98 -->

| API | 推論 |
| --- | --- |
| 説明 | 指定された入力で不本性を実行し、推論結果を取得するモデルを使用します。 実行時間環境を初期化する際に、ターゲットがRockchipNPUに設定されている場合は、指定されたハードウェアプラットフォーム上でモデルの推論を実行します。 対象がセットされていない場合、シミュレータ上でモデルの推論が行われます。 |
| パラメータ | 入力: チェックを差し込み、オブジェクトタイプは ndarray です。 |
| パラメータ | data_format:入力データのレイアウトリスト。 "nchw" または "nhwc" は、4次元入力のみ有効です。 デフォルト値は None で、全ての入力レイアウトは "nhwc" です。 |
| パラメータ | inputs_pass_through:pass_throughの旗。 デフォルト値は None で、全ての入力がパスされていないことを意味します。 非pass_throughモードでは、入力がNPUドライバに渡される前に、ツールは平均を減らし、バリアンスを分割します。 pass_throughモードでは、これらの操作は実行されません。 このパラメータの値はリストです。 例えば、input0 と入力1 を渡すと、このパラメータの値は [1, 0] です。 |
| 戻り値 | result: 推論の結果、オブジェクトタイプはndarrayリストです。 |

<!-- source: EN PDF p18; unit 100 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p18; unit 101 -->

分類モデルについては、mobilenet_v1 など、コードは次の通りです(完全なコードの example/tfilte/mobilenet_v1 を参照して下さい):

<!-- source: EN PDF p18; unit 102 -->

```text
# Preform inference for a picture with a model and get a top-5 result
outputs = rknn.inference(inputs=[img])
show_outputs(outputs)
```

<!-- source: EN PDF p18; unit 103 -->

top-5の結果は、次のようになります。

<!-- source: EN PDF p18; unit 104 -->

```text
-----TOP 5-----
[ 156] score:0.928223 class:"Shih-Tzu"
[ 155] score:0.063171 class:"Pekinese, Pekingese, Peke"
[ 205] score:0.004299 class:"Lhasa, Lhasa apso"
[ 284] score:0.003096 class:"Persian cat"
[ 285] score:0.000171 class:"Siamese cat, Siamese"
```

<!-- source: EN PDF p18; unit 105 -->

### 2.9 モデル性能を評価する {#29-evaluate-model-performance}

<!-- source: EN PDF p18; unit 106 -->

| API | eval_perf |
| --- | --- |
| 説明 | モデル性能を評価する。 モデルは、RV1103/RV1103B/RV1106/RV1106B/RV1126B/RK3562/RK3566/RK3568/RK3576/RK3588 に PC.If に接続される perf_debug を False にセットすれば、初期化のランタイム環境を経由して False に 性能情報は、モデルの実行時間のみを含むハードウェアから取得される「init_runtime」のインターフェースです。 perf_debugが真に設定されている場合、各レイヤーの実行時間も詳細にキャプチャされます。 |
| パラメータ | is_print: パフォーマンス情報を印刷するかどうか。デフォルト値は真です。 |
| パラメータ | fix_freq: ハードウェアの頻度を固定するかどうか。デフォルト値は真です。 |
| 戻り値 | perf_result:パフォーマンス情報(文字列)。 |

<!-- source: EN PDF p18; unit 107 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p19; unit 108 -->

```text
# Evaluate model performance
perf_detail = rknn.eval_perf()
```

<!-- source: EN PDF p19; unit 109 -->

### 2.10 メモリ使用量の評価 {#210-evaluating-memory-usage}

<!-- source: EN PDF p19; unit 110 -->

| API | eval_memory |
| --- | --- |
| 説明 | ハードウェアプラットフォーム上でモデルが実行されるとメモリ使用量を削減します。 モデルは、RV1103/RV1103B/RV1106/RV1106B/RV1126B/RK3562/RK3566/RK3568/RK3576/RK3588 PCに接続される。 |
| パラメータ | is_print: メモリ評価を印刷するかどうかは、正式な形式で結果を表示します。 デフォルト値は True です。 |
| 戻り値 | memory_detail:メモリ使用の詳細情報。 データ形式は辞書です。 以下に示すデータ: { 'weight_memory': 3698688、'internal_memory':1756160、'other_memory':484352、'total_memory': 5939200、 'weight_memory'は、モデル内の重量のメモリフットプリントを表しています。 - 'internal_memory'は、モデル内の内部のテンソルのメモリ使用量を表しています。 - 'other_memory'は、モデル内の他のテンソルのメモリ使用量を表します。 - 'total_memory'は、モデルのメモリフットプリント、つまり、 体重、内部のテンソルおよび他の記憶の合計。 |

<!-- source: EN PDF p19; unit 111 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p19; unit 112 -->

```text
# eval memory usage
memory_detail = rknn.eval_memory()
```

<!-- source: EN PDF p19; unit 113 -->

例ディレクトリの例/caffe/mobilenet_v2では、RK3588でモデルが実行される際のメモリ使用量は以下の通りに印刷されます。

<!-- source: EN PDF p19; unit 114 -->

```text
======================================================
     Memory Profile Info Dump
======================================================
NPU model memory detail(bytes):
  Weight Memory: 3.53 MiB
  Internal Tensor Memory: 1.67 MiB
  Other Memory: 473.00 KiB
  Total Memory: 5.66 MiB

INFO: When evaluating memory usage, we need consider
the size of model, current model size is: 4.09 MiB
======================================================
```

<!-- source: EN PDF p20; unit 115 -->

### 2.11 SDKバージョンの取得 {#211-get-sdk-version}

<!-- source: EN PDF p20; unit 116 -->

| API | get_sdk_version |
| --- | --- |
| 説明 | 参照されたSDKのAPIバージョンとドライババージョンを取得します。 Note: このインターフェイスを使用する前に、モデルをロードし、ランタイムを初期化する必要があります。 この API は、この API が使用できるようにするだけ RV1103 / RV1103B / RV1106 / RV1106B / RV1126B / RK3562 / RK3566 / RK3568 / RK3576 / RK3588. |
| パラメータ | なし。 |
| 戻り値 | sdk_version: API とドライババージョン。データタイプは文字列です。 |

<!-- source: EN PDF p20; unit 117 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p20; unit 118 -->

```text
# Get SDK version
sdk_version = rknn.get_sdk_version()
print(sdk_version)
```

<!-- source: EN PDF p20; unit 119 -->

SDKバージョンは以下のようなものがあります。

<!-- source: EN PDF p20; unit 120 -->

```text
==============================================
RKNN VERSION:
  API: 1.5.2 (8babfea build@2023-08-25T02:31:12)
  DRV: rknn_server: 1.5.2 (8babfea build@2023-08-25T10:30:12)
  DRV: rknnrt: 1.5.3b13 (42cbca6f5@2023-10-27T10:13:21)
==============================================
```

<!-- source: EN PDF p20; unit 121 -->

### 2.12 ハイブリッド定量化 {#212-hybrid-quantization}

<!-- source: EN PDF p20; unit 122 -->

#### 2.12.1 hybrid_quantization_step1 {#2121-hybrid_quantization_step1}

<!-- source: EN PDF p20; unit 123 -->

ハイブリッド量子化機能を使用する場合、第一相で呼び出されるメインインターフェイスはhybrid_quantization_step1で、一時モデルファイル(&lt;model_name&gt;.model)、データファイル(&lt;model_name&gt;.data)、および量子化構成ファイル(&lt;model_name&gt;.quantization.cfg)を生成します。 インタフェースの詳細は以下です。

<!-- source: EN PDF p20; unit 124 -->

| API | hybrid_quantization_step1 |
| --- | --- |
| 説明 | ロードされた元のモデルに従って、仮モデルファイル、データファイル、および量子化プロファイルを生成します。 |
| パラメータ | データセット: ビルド RKNN モデルの 2.4 を参照してください。 |
| パラメータ | rknn_batch_size:RKNNモデルの2.4ビルドを参照してください。 |
| パラメータ | 提案: ハイブリッド定量設定の提案を生成する。デフォルト値は偽値です。 |
| パラメータ | proposal_dataset_size:提案に使用するデータセットのサイズ。 デフォルト値は1です。 提案機能が時間がかかりますので、デフォルトサイズは1です。 |
| パラメータ | custom_hybrid: ユーザが指定した入力名と出力名を複数セットに合わせ、ハイブリッド定量化サブグラフを選択します。 フォーマットは[[input0_name、output0_name]、[input1_name、output1_name]、...]です。 デフォルト値は None です。 注意: 仮モデルファイル(&lt;model_name&gt;.model)に基づいて、入力名と出力名を選択する必要があります。 |
| 戻り値 | 0: 成功。 |
| 戻り値 | -1: 失敗。 |

<!-- source: EN PDF p21; unit 126 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p21; unit 127 -->

```text
# Call hybrid_quantization_step1 to generate quantization config
ret = rknn.hybrid_quantization_step1(dataset='./dataset.txt')
```

<!-- source: EN PDF p21; unit 128 -->

#### 2.12.2 hybrid_quantization_step2 {#2122-hybrid_quantization_step2}

<!-- source: EN PDF p21; unit 129 -->

ハイブリッド定量化機能を使用する場合、ハイブリッド定量化RKNNモデルのフェーズコールを生成するための第一次インターフェイスはhybrid_quantization_step2です。 インターフェイスの詳細は以下の通りです。

<!-- source: EN PDF p21; unit 130 -->

| API | hybrid_quantization_step2 |
| --- | --- |
| 説明 | 仮モデルファイル、データファイル、量子化プロファイル、補正データセットは入力として受信され、ハイブリッド定量型RKNNモデルは生成されます。 |
| パラメータ | model_input: 仮モデルファイル (&lt;model_name&gt;.model) hybrid_quantization_step1で生成されたパス。 |
| パラメータ | data_input:hybrid_quantization_step1で生成されたモデルデータファイル(&lt;model_name&gt;.data)パス。 |
| パラメータ | model_quantization_cfg: 変更されたモデルの量子化構成ファイルへのパス (&lt;model_name&gt;.quantization.cfg) 生成されたhybrid_quantization_step1. |
| 戻り値 | 0: 成功。 |
| 戻り値 | -1: 失敗。 |

<!-- source: EN PDF p21; unit 131 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p21; unit 132 -->

```text
# Call hybrid_quantization_step2 to generate hybrid quantized RKNN model
ret = rknn.hybrid_quantization_step2(
       model_input='./ssd_mobilenet_v2.model',
       data_input='./ssd_mobilenet_v2.data',
       model_quantization_cfg='./ssd_mobilenet_v2.quantization.cfg')
```

<!-- source: EN PDF p22; unit 133 -->

### 2.13 定量精度解析 {#213-quantitative-accuracy-analysis}

<!-- source: EN PDF p22; unit 134 -->

このインターフェイスの機能は、量子化されたモデルと推論し、量的精度解析のために各レイヤーの出力を生成します。

<!-- source: EN PDF p22; unit 135 -->

| API | accuracy_analysis |
| --- | --- |
| 説明 | 量子化されたモデルとスナップショットを生成し、各レイヤーのダンプテンサーデータです。 両方のデータ型をスナップショットにダンプします。fp32 と量子は量的エラーを計算します。 注意: 1. このインターフェイスは、ビルドまたはhybrid_quantization_step2の後にのみ呼び出されます。 2. . 対象が None で元のモデルが定量化されたモデル(QAT モデル)の場合、呼び出しは失敗します。 3. . このインターフェイスで使われる量子化方法は、設定の整数と一致しています。 |
| パラメータ | 入力:画像のパスリスト(jpg/png/bmp/npy) |
| パラメータ | output_dir: 出力ディレクトリー、スナップショットデータはすべてここに保存されます。 デフォルト値は './snapshot' です。 ターゲットが設定されていない場合、 次のコンテンツは、output_dir 以下で出力されます。 - ディレクトリシミュレータ: 量的モデル全体が完全に実行されると、各レイヤーの結果をシミュレータに保存します(出力はフロートに変換されています32)。 - ディレクトリ黄金:フローティングポイントモデル全体が完全にダウンしているときに、各レイヤーの結果をシミュレータに保存します。 - error_analysis.txt: コストコサイン距離を録音 (entire_error と および シミュレータ上の各レイヤーの結果を保存) 各レイヤー間でsingle_errorは、量子モデルの完全な計算中にシミュレータとシミュレーター上のフローティングポイントモデルをオンにします。 entire_error/single_error の異なるものは、各レイヤーの入力は、量子化モデルや浮動小数点モデルから来ています。 詳細はerror_analysis.txtファイルをご覧ください。 ターゲットが設定されている場合、より多くのコンテンツは「output_dir」で出力されます。 - ディレクトリランタイム: 量的モデル全体がNPUで完全に実行されると、各レイヤーの結果を保存します(出力はフロートに変換されています)。 - error_analysis.txt: 量子モデルの加算中に各レイヤー結果とNPUの各レイヤーの間に、コサイン距離(entire_error)を録画します。 詳細はerror_analysis.txtファイルをご覧ください。 |
| パラメータ | 対象: ターゲットハードウェアプラットフォームは、rv1103'、rv1103b'、rv1106'、rv1106b'、rv1126b'、'rk3562'、'rk3566'、'rk3568'、'rk3576'、および'rk3588'をサポートしています。 デフォルト値は「なし」です。 ターゲットが設定されている場合は、NPUの各レイヤーの出力が取得され、精度を分析します。 |
| パラメータ | device_id: デバイス識別番号、複数のデバイスがPCに接続されている場合は、このパラメータは「list_devices」インターフェイスを呼び出すことで取得できる指定する必要があります。 デフォルト値は「なし」です。 |
| 戻り値 | 0: 成功。 |
| 戻り値 | -1: 失敗。 |

<!-- source: EN PDF p23; unit 136 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p23; unit 137 -->

```text
# Accuracy analysis
ret = rknn.accuracy_analysis(inputs=['./dog_224x224.jpg'])
```

<!-- source: EN PDF p23; unit 138 -->

### 2.14 リストデバイス {#214-list-devices}

<!-- source: EN PDF p23; unit 139 -->

| API | list_devices |
| --- | --- |
| 説明 | リストは接続しました RV1103/RV1103B/RV1106/RV1106B/RV1126B/RK3562/RK3566/RK3568/RK3576/RK3588。 注意: ADBとNTBの2つのデバイス接続モードがあります。 複数のデバイスを接続する際にモードが同じであることを確認してください。 |
| パラメータ | なし。 |
| 戻り値 | adb_devicesリストとntb_devicesリストを返します。 PCに接続されていないデバイスがない場合、空のリストを2つ返します。 |

<!-- source: EN PDF p23; unit 140 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p23; unit 141 -->

```text
rknn.list_devices()
```

<!-- source: EN PDF p23; unit 142 -->

デバイスリストは以下のようなものがあります。

<!-- source: EN PDF p23; unit 143 -->

```text
*************************
all device(s) with adb mode:
VD46C3KM6N
*************************
```

<!-- source: EN PDF p23; unit 144 -->

### 2.15 暗号化された RKNN モデルを輸出して下さい {#215-export-encrypted-rknn-model}

<!-- source: EN PDF p23; unit 145 -->

このインターフェイスの機能は、通常のRKNNモデルを暗号化し、暗号化されたモデルを取得することです。

<!-- source: EN PDF p23; unit 146 -->

| API | export_encrypted_rknn_model |
| --- | --- |
| 説明 | ユーザが指定した暗号化レベルに従って、共通RKNNモデルが暗号化されます。 注意: RV1103/RV1103B/RV1106/RV1106B/RK2118はまだサポートされていません。 |
| パラメータ | input_model:暗号化されるRKNNモデルのパス。 |
| パラメータ | output_model:暗号化されたモデルのパスを保存します。 デフォルト値は None で、{original_model_name}.crypt.rknn は暗号化されたモデルの保存パスになります。 |
| パラメータ | crypt_level: クリプトレベル、現在、サポートレベル1、2、3。 デフォルト値は1です。 レベルが高いほど、セキュリティが向上し、時間のかかる復号化が高まります。逆に、セキュリティが低下し、復号がより速くなります。 |
| 戻り値 | 0: 成功。 |
| 戻り値 | -1: 失敗。 |

<!-- source: EN PDF p24; unit 148 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p24; unit 149 -->

```text
ret = rknn.export_encrypted_rknn_model('test.rknn')
```

<!-- source: EN PDF p24; unit 150 -->

### 2.16 注文のオペレータを登録して下さい {#216-register-custom-operator}

<!-- source: EN PDF p24; unit 151 -->

このインターフェイスの機能は、カスタム演算子を登録することです。

<!-- source: EN PDF p24; unit 152 -->

| API | reg_custom_op |
| --- | --- |
| 説明 | ONNXモデルのみ対応するカスタム演算子を登録します。 |
| パラメータ | custom_op:カスタム演算子クラス。 ユーザは、ONNX OP仕様の内ではなく、新しいOPをカスタマイズする必要があります。 この新しいOPのop_typeは「cst」から始めることを推奨しており、shape_inferと「compute」関数はユーザが実装する必要があります。 注:custom_opのオペレータ クラスは、カスタム演算子でRKNNモデルの変換と生成だけに使用されます。 デバイス側で展開する場合は、「RKNN SDK ユーザーガイド」の第5.5章を参照する必要があります。 |
| 戻り値 | 0: 成功。 |
| 戻り値 | -1: 失敗。 |

<!-- source: EN PDF p24; unit 153 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p24; unit 154 -->

```text
import numpy as np
from rknn.api.custom_op import get_node_attr
class cstSoftmax:
  op_type = 'cstSoftmax'
  def shape_infer(self, node, in_shapes, in_dtypes):
    out_shapes = in_shapes.copy()
    out_dtypes = in_dtypes.copy()
    return out_shapes, out_dtypes
  def compute(self, node, inputs):
    x = inputs[0]
    axis = get_node_attr(node, 'axis')
    x_max = np.max(x, axis=axis, keepdims=True)
    tmp = np.exp(x - x_max)
    s = np.sum(tmp, axis=axis, keepdims=True)
    outputs = [tmp / s]
    return outputs

ret = rknn.reg_custom_op(cstSoftmax)
```

<!-- source: EN PDF p25; unit 155 -->

### 2.17 C++展開例を生成 {#217-generate-c-deployment-example}

<!-- source: EN PDF p25; unit 156 -->

| API | インデックス |
| --- | --- |
| 説明 | C++ 展開例を生成 |
| パラメータ | output_path: 出力フォルダディレクトリ、ユーザーはディレクトリ名を設定できます。 |
| パラメータ | 入力: モデル入力のパスリストに記入します。 空白のままにすることができます。 有効なファイル形式はjpg/png/npyです。 npyファイルが入力として使用される場合、npyデータの寸法情報はモデル入力の寸法情報と一致する必要があります。 |
| パラメータ | オーバーライト: オーバーライトが True に設定されると、output_path で指定されたディレクトリのファイルが上書きされます。 デフォルト値は False です |
| 戻り値 | 0: 成功。 |
| 戻り値 | -1: 失敗。 |

<!-- source: EN PDF p25; unit 157 -->

サンプルコードは以下の通りです。

<!-- source: EN PDF p25; unit 158 -->

```text
ret = rknn.codegen(output_path='./rknn_app_demo',
        inputs=['./mobilenet_v2/dog_224x224.jpg'],
        overwrite=True)
```

{% endraw %}
