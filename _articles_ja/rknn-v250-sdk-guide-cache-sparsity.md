---
title: RKNN2 SDK V2.5.0・キャッシュコヒーレンスとスパールのインフェレンス
description: RKNN2 SDK V2.5.0・キャッシュコヒーレンス・スパールスインフェレンス・完全開発ガイドシリーズ
excerpt: キャッシュコヒーレンシーとスパールのインフェレンス
translation_key: rknn-v250-sdk-guide-cache-sparsity
slug: rknn-v250-sdk-guide-cache-sparsity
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

RKNN2 SDK V2.5.0・16/22**

[1. ソフトウェアスタックと基本概念](/ja/articles/rknn-v250-sdk-guide-overview/)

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

**キャッシュコヒーレンシーとスパールの不妊**

[17. カスタム演算子：Python と C API](/ja/articles/rknn-v250-sdk-guide-custom-operators/)

[18. 暗号化モデルのデプロイ](/ja/articles/rknn-v250-sdk-guide-encryption/)

[19. 精度の問題の切り分け](/ja/articles/rknn-v250-sdk-guide-accuracy/)

[20. 性能分析とネットワーク最適化](/ja/articles/rknn-v250-sdk-guide-performance/)

[21. メモリ分析、共有、再利用](/ja/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ、エラー処理、参考資料](/ja/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

### 4.1.6 キャッシュ可能なメモリの一貫性 {#416-cacheable-memory-consistency}

キャッシュ可能なメモリの一貫性の問題は、CPUとNPUの両方がキャッシュフラグで同じメモリにアクセスすると、CPUはデータをデータキャッシュにキャッシュすることを意味します。 NPU がアクセスした DDR のデータが CPU キャッシュに矛盾している場合、データ読み込みエラーが発生します。 そのため、CPUとNPUがアクセスしたDDRメモリデータが一貫していることを確認するために、更新されたキャッシュインターフェイスを呼び出す必要があります。 この章では、同期データとrknn_mem_syncインターフェイスの使い方を実装し、キャッシュをリフレッシュします。

#### 4.1.6.1 キャッシュ可能な記憶の SYNCHRONIZATION の方向 {#4161-direction-of-cacheable-memory-synchronization}

CPU がキャッシュ可能なメモリにデータを書き込み、NPU がメモリにアクセスしたときに、CPU キャッシュ内のデータは DDR に同期されていることを確実にしなければなりません。 今回同期の方向はCPUからNPUデバイスまでです。NPUがデータを書き込み終えたら、CPUはメモリにアクセスし始めます。 メモリにアクセスする際に、DDR データは CPU キャッシュ内のデータと一致していることを確認してください。 今回は、同期の方向はNPUデバイスからCPUまでです。 RKNN C API は、キャッシュ可能なメモリ同期の方向を示す rknn_mem_sync_mode 列挙型を提供します。 データ構造は以下の通りです。

```text
/*
  The mode to sync cacheable rknn memory.
*/
typedef enum _rknn_mem_sync_mode {
RKNN_MEMORY_SYNC_TO_DEVICE = 0x1, /* the mode used for consistency of device access after CPU accesses
data. */
RKNN_MEMORY_SYNC_FROM_DEVICE = 0x2, /* the mode used for consistency of CPU access after device
accesses data. */
RKNN_MEMORY_SYNC_BIDIRECTIONAL =
  RKNN_MEMORY_SYNC_TO_DEVICE | RKNN_MEMORY_SYNC_FROM_DEVICE, /* the mode used for
consistency of data access
between device and CPU in both directions. */
} rknn_mem_sync_mode;
```

RKNN_MEMORY_SYNC_TO_DEVICE: データ同期の方向がCPUからNPU装置へのであることを示す

RKNN_MEMORY_SYNC_FROM_DEVICE:データ同期方向がNPUデバイスからCPUまでのものであることを指示します

RKNN_MEMORY_SYNC_BIDIRECTIONAL: NPUとCPUの両方向でデータを同期させることを指示します。 同期データの方向性が不明な場合は、この列挙を使用できます。

データ同期の方向を明確にする場合は、冗長な CPU キャッシュ リフレッシュ アクションによって引き起こされるパフォーマンスの損失を避けるために、一方向の CPU キャッシュ リフレッシュ モードを使用することをお勧めします。

#### 4.1.6.2 シンクロイジング キャッシュ可能な記憶 {#4162-synchronizing-cacheable-memory}

データの同期方向を明確にした後、rknn_mem_syncインターフェイスを使用してキャッシュ可能なメモリを同期させることができます。 インターフェイスフォームは以下の通りです。

```text
int rknn_mem_sync(rknn_context context, rknn_tensor_mem* mem, rknn_mem_sync_mode mode);
```

それらの中、コンテキストはコンテキスト(デフォルトでは、RV1103/RV1103B/RV1106/RV1106Bプラットフォーム)で、memはrknn_tensor_mem*ポインタータイプがrknn_create_memインターフェイスによって返され、モードは同期データの方向を示します。

### 4.1.7 モデル スペーサーの本質 {#417-model-sparse-inference}

トレーニングフェーズのモデル重量を自動的にスパースし、スパール推論にRKNNを使うとモデル推論時間を短縮するトーチモデルがこの機能を利用しています。 現在、RK3576とRK1126Bのみ対応しています。

#### 4.1.7.1 スペシャリティ・プル {#4171-sparsity-principle}

トレーニングステージ中にユーザ定義の方法でモデル重量をスパース(0に設定)します。 特定の方法は4:2入力方向の間隔を、4:2出力方向の間隔をあけること、4:4入力および出力の間隔を合わせます、16:4出力および入出力の間隔を差します。 4:2入力方向の分化の実装原理は、モデル重量の入力方向に沿って図4-9に示されています。各4連続値の2つが選択され、ゼロに設定されます。 型式重量の指定方向が4列でないと、パディング操作が行われることに注意して下さい。

![図4-9 4:2 入力方向 間隔 主義図](/assets/images/rknn-v250/sdk-guide/en/p130-figure-01.webp)

図4-9 4:2 入力方向 間隔 主義図

出力方向が重量の方向を参照するテーブル4-8に4重の分泌方法の説明が表示されます。 例えば、C の形状を C の外側×C の x K h×K w の 2 次元の円錐形に対して、入力方向は C で出力方向は C です。 パーソリティ率75%のメソッドでは、プリトレンデッドモデルは、比類のないモデルやスパースモデルのいずれかで使用できます。 パーセンシャルモデルとして、パーセンシング後の精度低下を抑えることができる、一方向のスパースモデルを使用することをお勧めします。

表 4-8 モデル重量の sparsification 記述

| 散布方法 | スペーシャリティ率 | 説明 |
| --- | --- | --- |
| 4:2入力方向の拡大 | 50% | 入力方向に沿って重量を分散 |
| 4:2出力方向の拡大 | 50% | 出力方向に沿って重量を分散 |
| 16:4 入力および出力の間隔 | 75% | 最初に入力方向に沿って4:2をスパライズし、出力方向に沿って4:2をスパリファイします |
| 16:4出力と入力のスパース | 75% | 出力方向に沿って4:2をスパライズし、入力方向に沿って4:2をスパレート |

#### 4.1.7.2 船舶モデルのトレーニング {#4172-training-the-sparse-model}

1. まず、cudaが利用可能なことを確認し、対応するPythonバージョンの autosparsity パッケージをインストールします。

```text
pip install autosparsity-1.0-cp38-cp38m-linux_x86_64.whl
```

オートスペシャリティインストールパッケージパスは: https://github.com/airockchip/rknn-toolkit2/tree/master/autosparsity/packages

1. 減量のスパサフィケーションの訓練を行う例として、トーチのresnet50の4:2入力方向のスパサフィを服用

```text
import torch
import torchvision.models as models
from autosparsity.sparsity import sparsity_model

if __name__ == "__main__":
  model = models.resnet50(pretrained=True).cuda()
  optimizer = None
  mode = 0
  sparsity_model(model, optimizer, mode)
  model.eval()
  x = torch.randn((1,3,224,224)).cuda()
  torch.onnx.export(
  model, x, 'resnet50.onnx', input_names=['inputs'], output_names=['outputs']
  )
```

カスタムモデルをスパーズするには、モデルのトレーニングの前にsparsity_model関数を追加します。 参照例は以下の通りです。

```text
# insert model autosparsity code before training
    import torch
    import torchvision.models as models
    from autosparsity.sparsity import sparsity_model

    ...

    model = models.resnet34(pretrained=True).cuda()
    mode = 0
    sparsity_model(model, optimizer, mode)

# normal training
    x, y = DataLoader(args)
    for epoch in range(epochs):
        y_pred = model(x)
        loss = loss_func(y_pred, y)
        loss.backward()
        optimizer.step()
    ...
```

注意: 注意モデルのスパーストレーニングは、よく訓練されたフロントエンドモデルに依存しています。 そのため、スパリフィングトレーニングを実行する前に、まず「精度の良い」モデルを訓練し、そのモデルに基づいてスパリフィケーションのトレーニングを実行してください。

sparsity_model関数のパラメータの説明は次のとおりです。

表4-9 sparsity_model機能のパラメータの説明

| パラメータ | 説明 |
| --- | --- |
| モデル | オリジナルトレーニングモデル |

| パラメータ | 説明 |
| --- | --- |
| オプティマイザー | オリジナルオプティマイザ、デフォルトはなし |
| モード | 分散方式、オプション値が0, 1, 2, 3で、デフォルトは0です:4:2入力方向のスパース(50%のスパーソリティー率) 1:4:2出力方向のスパースリファイ(50%のスパーシリティレート) 2:16:4入力と出力のスパース(75%のスパースレート) 3:16:4出力と入力のスパース(75%のスパースレート) |
| ライブラリ | ログレベル、オプションの値は 0, 1, 2, 3 で、デフォルトは 2 0: エラー 1: エラーと警告 2: エラー, 警告と情報 |
| ホワイトリスト | パーシフィケーションでサポートされているモジュールのリスト、 1dのコンブ、2dのコンブ、3dのコンブ、3dのコンブ、3dのコンブ、リニア、マルチヘッドの保持、デフォルトは[torch.nn.Linear、torch.nn.Conv2d]です。 |
| allowed_layer_names | 層名は、スパライズ可能。 ユーザが設定した場合には、指定したレイヤーのみがスパースされます。デフォルトは None です。 |
| disallowed_layer_names | 層名は、スパリファイトできません。 ユーザが設定した場合には、これらのレイヤーは省略されます。デフォルトは[]です。 |
| 速い | マスクを計算するためにfastメソッドを使用するように設定すると、デフォルトはFalse(デフォルトのマスクの計算方法はいくつかのモデルに失敗します。  sparsificationエラーが報告されている場合は、このパラメータをTrueに設定してください) |

#### 4.1.7.3 RKNN のスパースのインフルエンサー {#4173-rknn-sparse-inference-usage}

RKNN-Toolkit2 の config() インターフェイスの "sparse_infer" パラメーターでモデルのスパリフィケーションを有効にまたは無効にすることができます。 対応するパラメータ値は True/False で、デフォルト値は False です。 スペールの侵入を可能にするリファレンスコードは以下の通りです。

```text
rknn.config(target_platform=’rk3576’, sparse_infer=True)
```

完全なスペーサーの推論のPythonコードは、次の点で見つけることができます: https://github.com/airockchip/rknn-toolkit2/tree/master/autosparsity/examples

C API でデプロイするときは、まず RKNN-Toolkit2 を使用して、config() インターフェイスで True に "sparse_infer" パラメーターを設定し、スパール値のインフェレンスで RKNN モデルを生成し、一般的な API インターフェイスプロセスまたは 0 コピー API インターフェイスプロセスを通常呼び出します。

推論のために Python コードを使うと、RKNN オブジェクトをビルドするときに動詞=True を設定して、各レイヤーの間隔を出力するログを有効にできます。C API をインフェレンスに使用すると、環境変数 RKNN_LOG_LEVEL=4 を設定し、各レイヤーのスパース状態を出力するログを有効にします。 ログ情報は、以下の通りです。

![図4-10 4:2入力方向のスパースフィケーションPython印刷ログ](/assets/images/rknn-v250/sdk-guide/en/p132-figure-01.webp)

図4-10 4:2入力方向のスパースフィケーションPython印刷ログ

![図4-11 4:2入力方向のスパースレーションC API印刷ログ](/assets/images/rknn-v250/sdk-guide/en/p133-figure-01.webp)

図4-11 4:2入力方向のスパースレーションC API印刷ログ

ここでは、SparseRation は、スパリゼーション率を表しています。4:2 入力方向のスペリフィは、50%(IC)、4:2 出力方向のスペアリフィケーションが 50% (OC) に対応し、16:4 入力と出力のスペアリフィと 16:4 出力と入力のスパースフィケーションは 75% に対応しています。 0%は、スパサフィが行われることを意味しません。

#### 4.1.7.4 RKNN のスペール の影響の制限 {#4174-rknn-sparse-inference-restrictions}

NPUハードウェアアーキテクチャに基づくSparseインフェレンスが実装されています。 ハードウェア仕様により制限される、RK3576のスパルセイン推論は、グループパラメータ1に2d Convのみ対応しています。 その他の制限は以下の通りです。

表4-10 RKNNのスペーサーの推論制限

|  | チャンネル数 | データ型 |
| --- | --- | --- |
| 4:2入力方向の拡大 | 入力は32整列、出力は32整列 | Int8 のみ対応しており、Float16 はサポートしていません。 |
| 4:2出力方向の拡大 | 入力は32整列、出力は32整列 | Int8 のみ対応しており、Float16 はサポートしていません。 |
| 16:4 入力および出力の間隔 | 入力は32整列、出力は32整列 | Int8 のみ対応しており、Float16 はサポートしていません。 |
| 16:4出力と入力のスパース | 入力は32整列、出力は32整列 | Int8 のみ対応しており、Float16 はサポートしていません。 |

{% endraw %}
