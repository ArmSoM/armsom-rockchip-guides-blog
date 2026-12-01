---
title: 'RKNN Toolkit Lite2 V2.5.0 のパート 4: 推論、デバイス、バージョンクエリ API'
description: 'RKNN Toolkit Lite2 V2.5.0 パート4: 推論、デバイス、バージョンのクエリ API · RKNN2 V2.5.0'
excerpt: 'RKNN Toolkit Lite2 V2.5.0 のパート 4: 推論、デバイス、バージョンクエリ API'
translation_key: rknn-v250-lite-api-inference-queries
slug: rknn-v250-lite-api-inference-queries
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

**RKNN Toolkit Lite2 V2.5.0、パート4:推論、デバイス、バージョンクエリAPI**

[RKNN Toolkit Lite2 V2.5.0, パート5: エラーチェック, コアマスクとロギング](/ja/articles/rknn-v250-lite-api-errors/)

{% raw %}

### 3.3 モデル推論 {#33-model-inference}

推論

| API | 推論 |
| --- | --- |
| 機能 | 指定された入力のモデルの推論を実行し、出力結果を返します。 |
| パラメータ | 入力:入力データ。 タイプ: リスト; 各項目は、ndarray です。 |
|  | data_type:入力データタイプ。 デフォルト: なし。 インターフェイスは、int8、uint8、int16、float16、およびfloat32をリストします。 |
|  | data_format:入力データレイアウト。 デフォルト: なし。 現在は「nhwc」と「nchw」をサポートしています。 |
|  | inputs_pass_through: 入力のフラグリストを通るパス。 各要素は、無効/有効化を示すために0 / 1を使用します。 デフォルト: なし。 |
|  | get_frame_id:フレームIDを取得するかどうか。 デフォルト: 偽。 主に非同期モードで使用しました。 |
|  | reuse_outputs:内部出力バッファを再使用するかどうか。 デフォルト: 偽。 True なら、API は内部再利用可能なバッファのビューを返します。長時間実行中のインフェレンスループに適しています。次のインフェレンスが返された結果を書き上回ることに注意してください。 |
| 戻り値 | 通常、出力の ndarray オブジェクトのリストを返します。 get_frame_id=True の場合、フレーム ID はリストの最後に追加されます。 返し なし 実行時間が初期化されていない場合、または、不当時に例外が発生した場合にのみ。 |

例:

```text
outputs = rknn_lite.inference(inputs=[img])
if outputs is None:
    print('Inference failed')
else:
    show_top5(outputs)
```

長時間のインフェレンスループでのメモリ割り当てを減らすため、出力再使用を有効にします。

```text
for frame in frames:
    outputs = rknn_lite.inference(
        inputs=[frame],
        reuse_outputs=True
    )
    show_top5(outputs) # consume immediately; results are overwritten
                              # by the next inference
```

参照の出力:

```text
-----TOP 5-----
[812]: 0.999442994594574
[404]: 0.0004096269840374589
[657]: 3.284541890025139e-05
[833]: 2.6112385967280716e-05
[895]: 1.8509887013351545e-05
```

使用法のノート:

この API が呼び出される前に、init_runtime() は正常に完了しなければなりません。そうしないと、API は None を返します。

入力、data_type、data_format、およびinputs_pass_throughはランタイムの入る論理に渡されます。

例外が入力を設定し、モデルを実行したり、出力を取得したときには、API は None を返します。

get_frame_id=False が、API は通常の出力リストを返します。 get_frame_id=True が実行時に返したフレーム ID は、出力リストの最後に追加されます。

reuse_outputs は False にデフォルトで、返された配列はメモリを所有し、呼び出し間で有効にとどまります。 メモリ割り当てを明示的に削減する際に、reuse_outputs=True のみを有効にします。返された配列は内部再利用可能なバッファのビューで、次の推論によってオーバーライドされます。そのため、保持しなければならない場合は、最初に結果をコピーします。

推論が成功した後、モデルタイプに応じて必要な後処理を行います。

### 3.4 デバイス、バージョン、プラットフォームのクエリ {#34-device-version-and-platform-queries}

list_devices

| API | list_devices |
| --- | --- |
| 機能 | ADBとNTBでアクセス可能なデバイスを列挙し、デバイスリストを印刷します。 |
| パラメータ | なし |
| 戻り値 | (adb_devices、ntb_devices):2つのリストオブジェクト。 NTBリストに表示されているデバイスは、返されたADBリストから削除されます。 |

例:

```text
adb_devices, ntb_devices = rknn_lite.list_devices()
```

get_sdk_version

| API | get_sdk_version |
| --- | --- |
| 機能 | SDKバージョン情報の取得 |
| パラメータ | なし |
| 戻り値 | 通常は sdk_version 文字列を返します。 Runtime が初期化されていないか、クエリが失敗した場合は None を返します。 |

この API を呼び出す前に、ランタイムを初期化する必要があります。 init_runtime() は読み込まれるモデルを必要とするため、標準のシーケンスは load_rknn() → init_runtime() → get_sdk_version() です。

例:

```text
sdk_version = rknn_lite.get_sdk_version()
if sdk_version is None:
    print('Get SDK version failed')
```

参照のリターン情報:

```text
I RKNN: [10:47:23.097] RKNN Runtime Information:
librknnrt version: 1.2.0b1
(a47985372@2021-12-06T10:20:14)

I RKNN: [10:47:23.097] RKNN Driver Information:
version: 0.6.2

I RKNN: [10:47:23.098] RKNN Model Information:
version: 1,
toolkit version: 1.1.2
(compiler version: 1.1.2b13
(1e5726f57@2021-11-29T14:13:55)),
target: RKNPU v2,
target platform: rk3588,
framework name: PyTorch,
framework layout: NCHW
```

list_support_target_platform

| API | list_support_target_platform |
| --- | --- |
| 機能 | 指定されたRKNNモデルが実行できるチッププラットフォームを問い合わせ、現在サポートされているプラットフォームをリストします。 |
| パラメータ | rknn_model:RKNNモデルパス。 デフォルト: なし。 None の場合、プラットフォームのクエリ関数は直接呼び出され、現在サポートされているプラットフォームをリストします。 |
| 戻り値 | 通常は、support_target、ディクターを返します。 明示的に指定されたモデルパスが存在しない場合、 None を返します。 |

例:

```text
support_target = rknn_lite.list_support_target_platform(
    rknn_model='mobilenet_v1.rknn'
)
if support_target is None:
    print('Query target platform failed')
```

参照の結果:

```text
**************************************************
Target platforms filled in RKNN model: ['RK3588']
Target platforms supported by this RKNN model: ['RK3588']
**************************************************
```

使用法のノート:

rknn_model=None の場合、ファイルの存在チェックは実行されません。 基本的なプラットフォームクエリ機能が直接呼び出されます。

明示的に指定されたモデルパスが存在しない場合、API はエラーを記録し、 None を返します。

{% endraw %}
