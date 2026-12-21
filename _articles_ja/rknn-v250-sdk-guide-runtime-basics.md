---
title: RKNN2 SDK V2.5.0・ランタイムのライフサイクル、レイアウト、メモリ
description: RKNN2 SDK V2.5.0・ランタイムのライフサイクル、レイアウト、メモリ・完全開発ガイドシリーズ
excerpt: ランタイムのライフサイクル、レイアウト、メモリ
translation_key: rknn-v250-sdk-guide-runtime-basics
slug: rknn-v250-sdk-guide-runtime-basics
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

RKNN2 SDK V2.5.0・7/22**

[1. ソフトウェアスタックと基本概念](/ja/articles/rknn-v250-sdk-guide-overview/)

[2. 環境、バージョン、ボード接続](/ja/articles/rknn-v250-sdk-guide-environment/)

[3. 開発フローとインターフェースの選択](/ja/articles/rknn-v250-sdk-guide-workflow/)

[4. モデル変換と ONNX の編集](/ja/articles/rknn-v250-sdk-guide-conversion/)

[5. 量子化、混合量子化、QAT](/ja/articles/rknn-v250-sdk-guide-quantization/)

[6. 推論、精度、性能、メモリの評価](/ja/articles/rknn-v250-sdk-guide-evaluation/)

**ランタイムのライフサイクル、レイアウト、メモリ**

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

## 3. . ボードの展開 {#3-board-deployment}

## 3.1 ランタイムの展開基本 {#31-runtime-deployment-basics}

このセクションでは、RKNN Runtimeの基本的な概念を説明し、ボードの展開のための前提条件(C APIまたはToolkit Liteのいずれか)です。 モデルとコンテキストのライフサイクル、テンソル、データレイアウトフォーマット、入力/出力メモリ、同期および非同期推論、エラー処理およびリソースリリース慣行をカバーしています。

### 3.1.1 モデルおよびコンテキストのライフサイクル {#311-model-and-context-lifecycle}

rknn_contextはRKNN Runtimeのコアハンドルで、ランタイムコンテキストインスタンスを表しています。 ハンドルを通したモデルの読み込み、属性クエリ、および推論操作は行なわれます。 ボードの展開中には、リソースリークやランタイム例外を回避するために、「create → use → break」ライフサイクル管理規則を厳密にフォローします。

作成: コンテキストを初期化し、rknn_init() を介して RKNN モデルを読み込む . 初期化が成功すると、モデルの重みと実行に必要な内部メモリが準備完了です。

使用: 初期化後、モデルの入力/出力属性を rknn_query() からクエリし、一般的な API ( rknn_inputs_set() / rknn_run() / rknn_outputs_get() またはゼロコピー API ( rknn_set_io_mem() + rknn_run() ) を介して繰り返し実行します。 ハンドルは変更されません。 RK3588/RK3576では、モデルで使われるNPUコアは、rknn_set_core_mask() で指定できるので、推論前に指定できる。4.1.2 NPUマルチコア構成を参照。

破壊: 全ての推論タスクが完了した後、rknn_destroy() を介してコンテキストを破壊して、モデルによって占有されるすべてのメモリを解放します。 破壊後、ハンドルは使用できません。

### 3.1.2 テナーとデータレイアウトフォーマット {#312-tensors-and-data-layout-formats}

RKNNモデルの入力と出力は、テンソルで管理されます。 オンボードの展開の前に、rknn_query() を使用して、テンソル属性(rknn_tensor_attr)をクエリし、テンソルの名前、形状、データ型(dtype)、データレイアウト(レイアウト)、および量子化パラメータ(qnt_type / qnt_info)を含み、入力データを整理し、出力データを解析します。

データ型(dtype): 含まれる FP32 / FP16 / INT8 / INT16 / UINT8 、等、モデル変換で量子化構成によって決定される;定量化されたモデルはデフォルトにします INT8 (非対称定量化)

データレイアウト(レイアウト):主にNCHW、NHWC、NC1HWC2、およびUNDEFINE; NC1HWC2はRKNPUハードウェア専用のメモリレイアウトフォーマットで、詳細は以下を参照してください。

現在、RKNN: NHWC、NCHW、NC1HWC2、UNDEFINE の4つのデータレイアウトフォーマットがあります。

NHWCとNCHWのデータレイアウトは、ディープラーニングの共通データレイアウトであり、このセクションでは追加の説明はありません。 このセクションでは、RKNPUハードウェア専用のNC1HWC2データフォーマットの保存と変換に焦点を当てています。

![図3-1 RKNPU NC1HWC2のデータレイアウトとストレージ](/assets/images/rknn-v250/sdk-guide/en/p064-figure-01.webp)

図3-1 RKNPU NC1HWC2のデータレイアウトとストレージ

図3-1に示すように、数値0は1つのチャンクのデータを表し、つまりC2のデータ要素がプラットフォームによって決定される時点で保存されます。 異なるハードウェアプラットフォーム上のC2のルール制約は、表3-1で示され、C/C2のラウンドアップ値です。 NC1HWC2 のデータが保存される順序は、図の数字の増加順と一致しています。データ 0-15 は最初に保存され、データ 16-31 です。 機能が(1, 13, 4) int8データの場合、RK3568プラットフォームを例にとらえ、対応するNC1HWC2は1, 2, 4, 8です。この場合、C2は8とC1は2です。 メモリ内の16-31位置で保存された機能データの場合、対応するC2のデータブロックの5つのみが有効であり、残りの3つのデータは追加のパディングアライメントデータです。

表3-1 C2は異なるハードウェアプラットフォームの値を

|  | RK2118 | RK3566/RK3568 | RK3588/RK3576/RV1126B | RV1103B/RV1106B | RV1103/RV1106 | RK3562 |
| --- | --- | --- | --- | --- | --- | --- |
| int8 | / | 8 | 16 | 8 | 16 | 16 |
| float16 | 4 | 4 | 8 | / | 8 | 8 |

次に、NC1HWC2データをNCHWとNHWCデータにメモリ内のデータを変換するプロセスを詳しく説明します。

たとえば、RK3568の1, 13, 2, 2) 機能を取ると、メモリレイアウトのデータ変換のために、上記のアライメント要件に応じて、機能に対応するNC1HWC2(1, 13, 2, 2)は(1, 2, 2, 2, 8, 8)です。 下記の図にNC1HWC2の保存が示されています。赤部分はアライメント用に無効なデータが追加されています。

![図3-2 NC1HWC2データレイアウトの拡張](/assets/images/rknn-v250/sdk-guide/en/p065-figure-01.webp)

図3-2 NC1HWC2データレイアウトの拡張

無効なデータを削除し、NCHW に変換します。つまり、メモリに以下のように配置される(1, 13, 2, 2)データです。

![図 3-3 NCHW データレイアウト](/assets/images/rknn-v250/sdk-guide/en/p066-figure-01.webp)

図 3-3 NCHW データレイアウト

無効なデータを削除し、NHWC に変換します。つまり、1, 2, 13,) メモリに以下のように配置されます。

![図3-4 NHWCのデータレイアウト](/assets/images/rknn-v250/sdk-guide/en/p067-figure-01.webp)

図3-4 NHWCのデータレイアウト

変換例コード:

NC1HWC2 から NCHW : データを int8 レイアウトで NC1HWC2 を変換する int8 データレイアウトの NCHW に次のようになります。

```text
/*
 *src: represents the address of the NC1HWC2 input tensor
 *dst: represents the address of the NCHW output tensor
 *dims: represents the shape information of NC1HWC2
 *channel: represents the value of C in NCHW
 * h : represents the value of h in NCHW
 * w: represents the value of w in NCHW
 */
int NC1HWC2_to_NCHW(const int8_t* src, int8_t* dst, int* dims, int channel, int h,
int w)
{
  int batch = dims[0];
  int C1 = dims[1];
  int C2 = dims[4];
  int hw_src = dims[2] * dims[3];
  int hw_dst = h * w;
  for (int i = 0; i < batch; i++) {
    src = src + i * C1 * hw_src * C2;
    dst = dst + i * channel * hw_dst;
    for (int c = 0; c < channel; ++c) {
      int plane = c / C2;
      const int8_t* src_c = plane * hw_src * C2 + src;
      int offset = c % C2;
      for (int cur_h = 0; cur_h < h; ++cur_h)
        for (int cur_w = 0; cur_w < w; ++cur_w) {
         int cur_hw = cur_h * w + cur_w;
         dst[c * hw_dst + cur_h * w + cur_w] = src_c[C2 * cur_hw + offset];
        }
    }
  }
  return 0;
}
```

NC1HWC2 から NHWC : データを int8 レイアウトで NC1HWC2 を変換する int8 データレイアウトの NHWC に次のようになります。

```text
/*
 *src: represents the address of the NC1HWC2 input tensor
 *dst: represents the address of the NCHW output tensor
 *dims: represents the shape information of NC1HWC2
 *channel: represents the value of C in NHWC
 * h : represents the value of h in NCHW
 * w: represents the value of w in NCHW
 */
int NC1HWC2_to_NHWC(const int8_t* src, int8_t* dst, int* dims, int channel, int h,
int w)
{
  int batch = dims[0];
  int C1 = dims[1];
  int C2 = dims[4];
  int hw_src = dims[2] * dims[3];
  int hw_dst = h * w;
  for (int i = 0; i < batch; i++) {
    src = src + i * C1 * hw_src * C2;
    dst = dst + i * channel * hw_dst;
    for (int cur_h = 0; cur_h < h; ++cur_h) {
      for (int cur_w = 0; cur_w < w; ++cur_w) {
        int cur_hw = cur_h * dims[3] + cur_w;
        for (int c = 0; c < channel; ++c) {
         int plane = c / C2;
         const auto* src_c = plane * hw_src * C2 + src;
         int offset = c % C2;
         dst[cur_h * w * channel + cur_w * channel + c] = src_c[C2 * cur_hw + offset];
        }
      }
    }
  }
  return 0;
}
```

### 3.1.3 入力/出力記憶 {#313-inputoutput-memory}

RKNNランタイムでは、メモリオブジェクトを介したモデルの入出力データが渡されます。 一般的な API とゼロコピー API の2つの方法があります。異なるメモリ管理で:

一般的な API (内部コピーモード): 入力バッファは、ユーザが用意しています(rknn_input の buf メンバーはユーザーメモリにポイントします)。 rknn_inputs_set() が呼び出されると、ランタイムはモデル入力にデータをコピーします。 推論後、出力はrknn_outputs_get()(ランタイムは出力メモリを割り当て、結果をコピーします)で取得され、出力メモリが解放するために使用した後にrknn_outputs_release()は呼び出されなければなりません。 変換、レイアウト変換、入力/出力の正規化はすべてランタイム内で行われます。ほとんどのシナリオで使いやすく、最適なものです。

ゼロコピー API: NPU がアクセスする入力/出力メモリは、rknn_create_mem() または外部に rknn_create_mem_from_fd() / rknn_create_mem_from_phys() を介して割り当てられ、rknn_set_io_mem() を介してテンソルにバインドされる; NPU は、メモリを直接読み書きし、一般的な API の内部データコピーをより良いパフォーマンスのために排除します。 メモリサイズ、データタイプ、レイアウトは、厳密にテンソル属性に一致しなければなりません。

選択提案: 一般的な API をルーチンのデプロイメントやパフォーマンスが重要でないとき、シンプルで信頼性のあるものとして利用します。ゼロコピー API を使用して、最大性能(入力/出力コピー時間を削減)、 3.1.6 RKNN Runtime Zero-Copy Interface を参照してください。

メモリリリースの慣行:

1. ポスト処理後、一般的なAPIの出力メモリがrknn_outputs_release()でリリースされます。ゼロコピーAPIの入力/出力メモリはrknn_destroy_mem()を介してリリースされます。

2. コンテキストが破壊される前にメモリを解放する必要があります(rknn_destroy()); それ以外のリソースは漏れる可能性があります。

3. リリースされたメモリは、再び使用してはならない。そうしないと動作が未定義である。

### 3.1.4 同期と非同期推論 {#314-synchronous-and-asynchronous-inference}

RKNN Runtime が提供するインフェレンスインターフェイス rknn_run() は、同期ブロック呼び出しです。NPU が現在のインフェレンスを終了し、出力結果が追加の同期なしで取得することができる後、呼び出しスレッドブロック。

RKNN Runtime の現在のバージョンは非同期のインフェレンスインターフェイスを提供していません。 他のタスクが、インフェレンス(例:次のフレームをキャプチャしてプリプロセッシング)時に並行して実行する必要がある場合は、複数のスレッドでアプリケーションレベルでラップします。例えば、実行 rknn_run () 主スレッドがデータを前処理し、キューを介してプロデューサーと消費者の間でタスクを渡すと、パイプラインを形成し、全体的なスループットを改善しながら、専用の推論スレッドで。

注: 複数のスレッドは、同時同時コンテキストで rknn_run() を呼び出す必要はありません。 複数スレッド同時同時インフェレンスについては、RKNNコンテクストの5.3.4マルチスレッドリユースを参照し、rknn_dup_context()を介して各スレッドの独立したコンテキストを作成します。

### 3.1.5 エラー処理とリソースリリース {#315-error-handling-and-resource-release}

エラー処理

RKNN C API は、RKNN_SUCCESS(0) が成功と負の値を示す int ステータスコードを返します。 オンボードの展開中に、すべての API 呼び出しの戻り値がチェックされるはずです。エラーでは、その後の操作は続行してはならないため、リソースのクリーンアップパスと終了にジャンプします。異常な状態で実行する未定義の動作を避けるためです。

完全なエラーコード定義については、<05_RKNN2_Runtime_C_API_Reference_V2.5.0"を参照してください。 トラブルシューティング中に、ログは問題を見つけるために使用できます。アプリケーションが出力される前に環境変数 RKNN_LOG_LEVEL=5 を設定することで、レイヤーごとのデバッグ情報が詳細に出力されます。 一般的なエラーの解析と処理については、セクション 5.4 よくある質問とエラー処理を参照してください。

初期化フェーズにおけるエラー処理例(エラーのクリーンアップパスにジャンプ)

```text
int ret = rknn_init(&ctx, model, model_len, 0, NULL);
if (ret != RKNN_SUCCESS) {
    printf("rknn_init failed! ret=%d\n", ret);
    goto out;
}
```

リソースリリース

オンボードの展開における様々なリソースは、リソースリークを避けるために正しい順序でリリースされなければなりません。 統一されたクリーンアップパスにジャンプするためにgotoを使用することをお勧めします。リソースが通常のパスとエラーパスの両方で正しく解放されることを保証します。

一般的な API: リリース順は、出力データメモリを解放するために rknn_outputs_release() を呼び出すことで、コンテキストを破壊するために rknn_destroy() を呼び出すことです。

```text
out:
    // Release the output data memory (general API)
    rknn_outputs_release(ctx, io_num.n_output, outputs);
    // Destroy the context
    if (ctx) rknn_destroy(ctx);
```

ゼロコピー API: リリース順は、最初に rknn_destroy_mem() を呼び出すことで、入力と出力されたメモリを 1 つずつ解放し、コンテキストを破壊します。

```text
out:
    // Release the input/output memory (zero-copy API; input_mems/output_mems are rknn_tensor_mem pointers returned by rknn_create_mem())
    for (int i = 0; i < io_num.n_input; i++) {
        rknn_destroy_mem(ctx, input_mems[i]);
    }
    for (int i = 0; i < io_num.n_output; i++) {
        rknn_destroy_mem(ctx, output_mems[i]);
    }
    // Destroy the context
    if (ctx) rknn_destroy(ctx);
```

Note: コンテキストが破壊された後、そのコンテキストに基づいて割り当てられたすべてのリソースはアクセスできません。 コンテキストが破壊される前に、すべてのリソースが解放されていることを確認してください。

{% endraw %}
