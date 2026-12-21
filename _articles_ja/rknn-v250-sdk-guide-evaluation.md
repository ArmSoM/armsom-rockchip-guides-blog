---
title: RKNN2 SDK V2.5.0 ・ 推論、精度、性能、メモリ評価
description: RKNN2 SDK V2.5.0・推論・精度・性能・メモリ評価・完全開発ガイドシリーズ
excerpt: 推論、精度、性能、記憶評価
translation_key: rknn-v250-sdk-guide-evaluation
slug: rknn-v250-sdk-guide-evaluation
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

RKNN2 SDK V2.5.0・6/22**

[1. ソフトウェアスタックと基本概念](/ja/articles/rknn-v250-sdk-guide-overview/)

[2. 環境、バージョン、ボード接続](/ja/articles/rknn-v250-sdk-guide-environment/)

[3. 開発フローとインターフェースの選択](/ja/articles/rknn-v250-sdk-guide-workflow/)

[4. モデル変換と ONNX の編集](/ja/articles/rknn-v250-sdk-guide-conversion/)

[5. 量子化、混合量子化、QAT](/ja/articles/rknn-v250-sdk-guide-quantization/)

**推論、精度、性能、記憶評価**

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

## 2.3 モデル評価 {#23-model-evaluation}

### 2.3.1 モデル 干渉 {#231-model-inferencing}

元のモデルがRKNNモデルに変換された後、シミュレータや開発ボード上での推論を行なうことができ、その推論結果は、正しいかどうかを確認するために後処理されることができます。 推論結果が誤りの場合、定量モデルの精度解析を実行し、前処理フローと後処理フローが正しいかどうかを確認することができます。 モデルの推論段階で使用される主要なインターフェイス変数は次のように記述されます:

実行時間初期化インターフェイス rknn.init_runtime() は、次のパラメーターを取ります:

ターゲット: ターゲット ハードウェア プラットフォーム。 デフォルト値は None で、シミュレータ上でのインフェレンスが実行されます。 実際のオンボードの推論結果を得るために、このパラメータは、対応するプラットフォーム(RK3562 / RK3566 / RK3568 / RK3588 / RK3576 / 987004787 / RV1103 / RV1103B / RV1106 / RV1106B / RV1126B)に設定する必要があります。

device_id: デバイス番号。 デフォルト値は None です。 ターゲットが設定されている場合は、デバイスのみが不本性のために選択されます。 コンピュータが複数のデバイスに接続されていると、ボード接続のインフェレンスが行われる場合、対応するデバイス ID を指定する必要があります。 デバイスがモデルの侵入のために ADB 経由でネットワークに接続されている場合、ユーザーは手動でコマンド adb connect [IP] を実行してネットワークデバイスに接続し、デバイス番号を入力する必要があります。通常、[IP] または [IP:Port] の形式に記入します。 adb デバイスコマンドは、接続されているすべてのデバイスをリストするために使用できます。

perf_debug:パフォーマンス評価中にデバッグモードを有効にするかどうか。 デフォルト値は False です。 rknn.val_perf() インターフェイスを呼び出すと、モデルの実行時間が合計で返されます。 True に設定すると、各レイヤーの実行時間が取得できます。これは RV1103、RV1103B、RV1106、RV1106B プラットフォームではサポートされていません。

eval_mem:メモリ評価モードに入るかどうか。 デフォルト値は False です。 メモリ評価モードに入るにはTrueを設定した後、実行時にモデルのメモリ使用量を取得するように、rknn.eval_memory()インターフェイスを呼び出すことができます。

推論インターフェイス rknn.inference() は、次のパラメーターを取ります:

入力: ndarray 形式で、推論する入力のリスト。

data_format:入力データのレイアウトのリスト、NCHW または NHWC の形式で、4次元入力のみ有効です。 デフォルト値は None で、全ての入力のレイアウトは NHWC です。

コード例:

```text
ret = rknn.init_runtime(target=platform, device_id='515e9b401c060c0b')

# Preprocess
image_src = cv2.imread(IMG_PATH)
img = preprocess(image_src)

# Inference
outputs = rknn.inference(inputs=[img])

# Postprocess
outputs = postprocess(outputs)
```

注: "E RKNN: fd、ret:-1、errno:12" の割り当てに失敗した場合、RV1103 / RV1106プラットフォームで不本性を実行すると、ボード接続されたインフェレンスを実行する前に、開発ボードターミナルでRkLunch-stop.shを実行できます。 バージョン 2.1.0 に rknn_server をアップデートすると、この問題を軽減することもできます。

2.ARM64版では、rknn.init_runtime()はdevice_idを必要としません

### 2.3.2 モデル精度分析 {#232-model-accuracy-analysis}

定量化モデルの推論結果に問題がある場合、 rknn.accuracy_analysis() インターフェイスを使用して、精度分析を行い、各レイヤーの精度を確認できます。

精度分析インターフェイス rknn.accuracy_analysis() は以下のパラメーターを取ります:

入力: ファイルのパスのリスト (形式はjpg、png、bmp、npyを含みます)。

output_dir: 解析結果が保存されるディレクトリ、デフォルト値 ' ./snapshot '。

ターゲット: ターゲット ハードウェア プラットフォーム。 デフォルト値は None で、シミュレータは精度解析に使用されます。 対象がセット(RK3562/RK3566/RK3568/RK3588/RK3576/RV1103/RV1103B/RV1106/RV1106B/RV1126B)の場合には、ランタイムの各層の結果は得られ、正確さの分析は行なわれます。

device_id: デバイス番号。 デフォルト値は None です。 ターゲットが設定されている場合は、精度分析のためにのみデバイスが選択されます。 複数のデバイスに接続している場合、対応するデバイス ID を指定する必要があります。 デバイスがネットワーク上で接続されていると、ADB 経由での精度解析を行う場合は、コマンド adb connect [IP] を手動で実行して、ネットワークデバイスに接続し、デバイス番号を入力します。通常、[IP] または [IP]:[Port] の形式に記入します。

注:

1.モデルが大きすぎるため、開発ボードのストレージ容量が不足しているため、精度分析が失敗する可能性があります。 開発ボードターミナルでdf -hコマンドを使用して、ストレージ容量を確認します。 不十分なスペースがある場合、output_dirに対応するパーティションが結果ファイルを保存するのに十分なストレージスペースを持っていることを確認するために、使用しないファイルを削除してください。

2.RKNNモデルをrknn.load_rknn() 経由でロードした後、RKNNモデルが元のモデル情報がないため、モデル精度解析機能は使用できません。

3.ARM64バージョンでは、rknn.accuracy_analysis()はdevice_idを必要としません。このバージョンでは、ADBを介して別のデバイスに接続されたデバイス上の分析精度をサポートしていません。

コード例:

```text
ret = rknn.accuracy_analysis(inputs=[img_path], target=platform, device_id='515e9b401c060c0b')
```

精度分析結果は、以下の図に示します。

![図2-8精度解析結果](/assets/images/rknn-v250/sdk-guide/en/p059-figure-01.webp)

図2-8精度解析結果

完全な精度解析には、シミュレータの精度分析結果とオンボードの精度解析結果の両方が含まれており、シミュレータとオンボードの精度解析結果は、モデル全体の推論結果比較と層別推論結果の比較に分けられます。 詳細は以下です。

simulator_error:

全体: シミュレータ結果と入力層から現在のレイヤーまでの黄金の結果をの間のコサイン距離とユークリッド距離。

シングル: 現在のレイヤーが黄金の入力、コサイン距離とシミュレーターの結果と黄金の結果の間のユークリッド距離を使用するとき。

runtime_error:

全体: 実際のオンボードの推論の結果と入力層から現在の層までの黄金の結果の間のコサイン距離とユークリッド距離。

シングル: 現在のレイヤーが黄金の入力、コサイン距離と実際のオンボードの推論結果と黄金の結果の間のユークリッド距離を使用するとき。

### 2.3.3 モデル性能評価 {#233-model-performance-evaluation}

インターフェイス rknn.eval_perf() は、現在のハードウェアの周波数を出力し、モデルの性能評価結果を得ることができます。 fix_freq パラメータは、ハードウェアの周波数(CPU/NPU/DDRを含む)を固定しようとするかどうかを示します。 ハードウェアの頻度を固定するためにそれを True に設定します。そうしないと False にセットします。デフォルト値は True です。 rknn.init_runtime()のperf_debugパラメータが初期化中に真に設定されている場合、各レイヤーの時間消費量と総時間消費量が出力されます。 Falseの場合、総時間消費量のみが出力されます。

注:

1.RV1103/RV1103B/RV1106/RV1106Bのプラットホームは真モードに置かれるperf_debugを支えません、モデルの総時間の消費だけ出力できます。

コード例:

```text
ret = rknn.init_runtime(target=platform, perf_debug=True)
perf_detail = rknn.eval_perf()
```

RK3588を例にとらえ、eval_perfを実行した後のハードウェア周波数が以下のように出力されます(異なるファームウェアでサポートされている周波数は異なる場合があります)。 RK3588 CPUには、大きめの.LITTLEコアアーキテクチャが搭載されているため、CPU周波数列は、KHzで複数の周波数値を出力し、NPUとDDR周波数はHzで両方の周波数です。

```text
CPU Current Frequency List:
  - 1800000
  - 2256000
  - 2304000
NPU Current Frequency List:
  - 1000000000
DDR Current Frequency List:
  - 2112000000
```

性能評価結果は以下の通りです。

![図2-9 性能評価結果](/assets/images/rknn-v250/sdk-guide/en/p060-figure-01.webp)

図2-9 性能評価結果

性能評価結果のフィールドは、次の表で記述されます。

表2-2 性能評価結果のフィールドの説明

| フィールド | 説明 |
| --- | --- |
| ID | オペレーターID |
| 操作タイプ | オペレータ タイプ |
| データ型 | 入力データ型 |
| ターゲット | オペレータが動くハードウェア(CPU/NPU/GPU) |
| 入力形状 | 入力形状 |
| 出力形状 | 出力形状 |
| DDRサイクル | DDR 読み取り/書き込みクロックサイクル数 |
| NPUサイクル | NPU計算クロックサイクル数 |
| 最大サイクル数 | DDRサイクルとNPUサイクルの最大 |
| 時間(私たち) | オペレータ計算の時間(us) |
| Macの使用率(%) | MACの使用状況 |
| 作業負荷(0/1/2) | コアの負荷 0/1/2 (RK3588のプラットホームだけ) |
| 作業負荷(0/1) | コアの負荷 0/1 (RK3576プラットフォームのみ) |
| タスク番号 | NPUタスク数 |
| RW(KB) | 読み書きされたデータの合計量 (KB) |
| フルネーム | オペレータのフルネーム |
| フレーム時間(us)ごとの全オペレータによって脱出される | モデルの推論のフレームごとの総時間消費 |
| フレームサイズごとの総記憶読書/ライト(KB) | モデルの推論のフレームごとの総帯域幅消費 |
| 電話番号 | オペレータが単一のフレーム内の実行回数 |
| CPU時間(us) | オペレータのCPUの総時間消費量は単一フレーム内の |
| GPU時間(us) | オペレータの総時間消費量は、GPU の 1 フレーム以内に |
| NPU時間(us) | オペレータの総時間消費量は、NPU の 1 フレーム以内に |
| 合計時間(us) | オペレータの総時間消費量を1フレーム以内に |
| 時間比率(%) | 単一フレーム内のオペレータの総時間の消費の比率は単一のフレームの総時間消費に時間を計ります |

### 2.3.4 モデルメモリ評価 {#234-model-memory-evaluation}

インターフェイス rknn.eval_memory() は、モデルのメモリ消費評価結果を得ることができます。 rknn.init_runtime()のeval_memパラメータが初期化時にTrueに設定されている場合、各部分のメモリ消費量が出力されます。

コード例:

```text
ret = rknn.init_runtime(target=platform, eval_mem=True)
memory_detail = rknn.eval_memory()
```

メモリ評価結果は以下の通りです。

```text
======================================================
      Memory Profile Info Dump
======================================================
NPU model memory detail(bytes):
  Weight Memory: 8.67 MiB
  Internal Tensor Memory: 7.42 MiB
  Other Memory: 3.03 MiB
  Total Memory: 19.12 MiB

INFO: When evaluating memory usage, we need consider
the size of model, current model size is: 11.86 MiB
======================================================
```

メモリ評価結果のフィールドは、次のように記述します。

表2〜3 メモリ評価結果のフィールドの説明

| フィールド | 説明 |
| --- | --- |
| 総重量メモリ | モデルの重みの記憶使用量(MB) |
| トータル内部のテンサーメモリ | モデルの中間のテンソル(MB)のメモリ使用量 |
| その他の記憶 | その他のメモリ使用量(例:設定を登録、入力、出力のテンサ)(MB) |
| 総メモリ | モデルの合計メモリ使用量 (MB) |

{% endraw %}
