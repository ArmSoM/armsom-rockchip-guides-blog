---
title: RKNN2 SDK V2.5.0・NPUマルチコア構成と性能
description: RKNN2 SDK V2.5.0・NPUマルチコア構成と性能・完全開発ガイドシリーズ
excerpt: NPU の多角的な構成および性能
translation_key: rknn-v250-sdk-guide-multicore
slug: rknn-v250-sdk-guide-multicore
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

RKNN2 SDK V2.5.0・12/22**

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

**NPU の多角的な構成および性能**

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

### 4.1.2 NPUの多中心構成 {#412-npu-multi-core-configuration}

RK3588は、NPU3コアとRK3576を2コアNPUでより強力なコンピューティングパワーを提供します。 このセクションでは、モデルの推論効率を向上させるために、マルチコアNPUの設定方法の詳細について説明します。

注:多中心操作は大きい層の計算のワークロードが付いているネットワークのために適しています。 小規模なネットワークでは、改善が限られており、シングルコアとマルチコアモードの切り替えにより性能が劣化する可能性があります(この切り替えにはCPU介入が必要です)。

#### 4.1.2.1 多重相処理方法 {#4121-multi-core-operation-configuration-method}

アプリケーションの開発言語として Python を使用する場合は、モデルの NPU コアを設定して、RKNN-Toolkit2 または RKNN-Toolkit Lite2 の init_runtime() インターフェイスで "core_mask" パラメーターを実行できます。 このパラメータの詳細な説明は次のとおりです。

表4-6 init_runtimeインターフェイスcore_mask変数記述

| パラメータ | 説明 |
| --- | --- |
| core_mask | このパラメータは、モデルのNPUコアをオンにするために使用します。 利用可能な値と対応する説明は次のとおりです。 NPU_CORE_AUTO: 自動スケジューリングモード; モデルは自動的に単一コアモードで現在のアイドルNPUコアで動作します。 NPU_CORE_0: NPU Core0 上でモデルが実行されます。 NPU_CORE_1:モデルがNPU Core1で実行されます。 NPU_CORE_2:モデルはNPU Core2で実行されます。 NPU_CORE_0_1:モデルは、同時にNPUコア0とNPUコア1で実行されます。 NPU_CORE_0_1_2:モデルが同時にNPU Core0、Core1、Core2で動作します。 NPU_CORE_ALL:プラットフォームに応じて、NPUコアの数は自動設定されます。 デフォルト値は NPU_CORE_AUTO です。 Note: RKNN-Toolkit Lite2でこのパラメータを設定すると、RKNNLiteはRKNNLite.NPU_CORE_AUTOなどの値に接頭辞しなければなりません。 RKNN- Toolkit2でこのパラメータを設定すると、RKNNはRKNN.NPU_CORE_AUTOなどの値に接頭辞しなければなりません。 |

RKNN-Toolkit2 で NPU コアを設定するには、参照コードは次のようになります。

```text
## Python
......
# Init runtime environment
print('--> Init runtime environment')
ret = rknn.init_runtime(target='rk3588', core_mask=RKNN.NPU_CORE_0)
if ret != 0:
    print('Init runtime environment failed!')
    exit(ret)
```

RKNN-Toolkit Lite2でNPUコアを設定するには、参照コードは次のとおりです。

```text
## Python
......
# Init runtime environment
print('--> Init runtime environment')
ret = rknn_lite.init_runtime(core_mask=RKNNLite.NPU_CORE_0)
if ret != 0:
    print('Init runtime environment failed')
    exit(ret)
print('done')
```

アプリケーション開発言語としてC/C++を使うと、実行するモデルのNPUコアを設定するためにrknn_set_core_mask()インターフェイスを呼び出すことができます。 このインターフェイスのcore_maskパラメータの詳細な説明は次のとおりです。

表 4-7 rknn_set_core_mask インターフェイス core_mask 変数 記述

| パラメータ | 説明 |
| --- | --- |
| core_mask | このパラメータは、モデルのNPUコアをオンにするために使用します。 利用可能な値と対応する説明は次のとおりです。 RKNN_NPU_CORE_AUTO: 自動スケジューリングモード; モデルは自動的に単一コアモードで現在のアイドルNPUコアで動作します。 RKNN_NPU_CORE_0: NPU Core0 上でモデルが実行されます。 RKNN_NPU_CORE_1:モデルがNPU Core1で実行されます。 RKNN_NPU_CORE_2:モデルはNPU Core2で実行されます。 RKNN_NPU_CORE_0_1:モデルは、同時にNPUコア0とNPUコア1で実行されます。 RKNN_NPU_CORE_0_1_2:モデルが同時にNPU Core0、Core1、Core2で動作します。 RKNN_NPU_CORE_ALL:プラットフォームに応じて、NPUコアの数は自動設定されます。 |

実行するモデルの NPU コアを C/C++ API に設定するには、参照コードは次のようになります。

```text
// C++
// rknn_context ctx;
rknn_core_mask core_mask = RKNN_NPU_CORE_0;
int ret = rknn_set_core_mask(ctx, core_mask);
```

#### 4.1.2.2 マルティコアランニングスタタスをチェック {#4122-check-multi-core-running-status}

複数のコアモードでRKNNモデルが実行されると、このセクションでは、エフェクトの詳細について説明します。

RKNN-Toolkit2 をモデルのインフェレンス用の開発ボードに接続している場合、 rknn.init_runtime() インターフェイスを呼び出すと、実行中の情報を出力するために rknn.eval_perf() インターフェイスに真に perf_debug パラメータを設定する必要があります。 参照コードは以下の通りです。

```text
#Python
# Init runtime environment
ret = rknn.init_runtime(target='rk3588', device_id='29d5dd97766a5c27',
perf_debug=True)
if ret != 0:
    print('Init runtime environment failed!')
    exit(ret)

# Eval performance
rknn.eval_perf()
```

基板上で直接モデルの推論を行う場合は、アプリケーションを実行する前にRKNN_LOG_LEVELを4以上に設定し、各レイヤーの実行情報を出力します。 設定方法は、次の通りです。

```text
# Python
# When using the Python interface provided by RKNN-Toolkit Lite2, simply set verbose to True when creating the RKNNLite object
rknnlite = RKNNLite(verbose=True)

# When using the C/C++ interface, the following environment variable must be set before running the binary program
export RKNN_LOG_LEVEL=4
```

上記の設定の後、lenetモデルを例にとって、ターミナルは次のようなログを印刷します(表示の利便性のために、入力形状、出力形状、DDRサイクル、NPUサイクル、トータルサイクル、時間(us)、MacUsage(%)、タスク番号、ルート番号、RW(kb)、FullNameは削除されています):

```text
ID OpType DataType Target WorkLoad(0/1/2)-ImproveTherical
1 InputOperator UINT8 CPU 100.0%/0.0%/0.0% - Up:0.0%
2 Conv UINT8 NPU 50.0%/50.0%/0.0% - Up:50.0%
3 MaxPool INT8 NPU 100.0%/0.0%/0.0% - Up:0.0%
4 Conv INT8 NPU 50.0%/50.0%/0.0% - Up:50.0%
5 MaxPool INT8 NPU 100.0%/0.0%/0.0% - Up:0.0%
6 ConvRelu INT8 NPU 48.1%/51.9%/0.0% - Up:48.1%
7 Conv INT8 NPU 100.0%/0.0%/0.0% - Up:0.0%
8 Softmax INT8 CPU 0.0%/0.0%/0.0% - Up:0.0%
9 OutputOperator FLOAT16 CPU 0.0%/0.0%/0.0% - Up:0.0%
Total Operator Elapsed Time(us): 591
Total Memory RW Amount(MB): 0
```

それぞれのレイヤーの実行情報内の「WorkLoad(0/1/2)」-ImproveTherical」列は、マルチコアNPUのみで印刷されます。 モデルは、NPUコアと理論的性能向上に割り当てられている各レイヤーのタスクが記録されます。 例えば、「50.0%/50.0%/0.0% - 上:50.0%」は、このレイヤーの計算が50%のコア0と50%のコア1の責任で割り当てられていることを意味します。 単心操作と比較して、このレイヤーのパフォーマンスは50%で理論的に改善することができます。 特定のレイヤーのパフォーマンスが改善されていない場合、例えば「100.0%/0.0%/0.0% - 上:0.0%」、次の状況は存在する可能性があります。

このレイヤーのワークロードは、NPUマルチコアタスク割り当ての粒度よりも小さく、小さいので、このレイヤーは単一のコアで動作します。

このタイプの演算子は、NPU ドライバーのマルチコアタスクセグメンテーションを実装せず、その後のバージョンでサポートされます。 現在マルチコアタスクセグメンテーションをサポートする演算子には、Conv、DepwiseConvolution、Add、Concat、Relu、Clip、Relu6、ThreholdedRelu、PRelu、LeakyReluなどがあります。

#### 4.1.2.3 MULTI-COREのパフォーマンス向上のヒント {#4123-multi-core-performance-improvement-tips}

マルチコアの実行パフォーマンスを向上させるには、次の方法を試すことができます。

CPU/DDR/NPU 周波数を最高に設定します

アプリケーションをCPUビッグコアにバインドする

NPU 割り込みを上記の対応する CPU ビッグ コアにバインドします。

異なるファームウェアに対応する固定周波数コマンドは異なりますので、章5.2.1.1を参照してください。

アプリケーションを CPU4 コアに例として結合します。上記の最後の 2 つのポイントについては、次のスクリプトを参照してください。

```text
interrupts=$(cat /proc/interrupts | grep npu)
interrupts_array=($interrupts)

irq1=$(echo ${interrupts_array[0]} | awk -F ':' '{print $1}')
irq2=$(echo ${interrupts_array[14]} | awk -F ':' '{print $1}')
irq3=$(echo ${interrupts_array[28]} | awk -F ':' '{print $1}')

for irq in $irq1 $irq2 $irq3; do
 echo 4 > /proc/irq/$irq/smp_affinity_list
done

taskset 10 ./rknn_benchmark lenet.rknn "" 10 3 # The taskset mask value corresponding to CPU4 is 0x10
```

上記のスクリプトは次の操作を実行します。

cat /proc/interrupts \| grep npu コマンドを実行し、コロンを除いて 3 個の割り込み番号を取り出します。

各割り込み数のsmp_affinity_listを4に設定するには、ループを使用します(対応するCPU4のIDは4です)

タスクセット10 ./rknn_benchmark lenet.rknn "" 10 3コマンドを実行します。 CPU4に対応したタスクセットパラメータは10(タスクの特定使用については、https://man7.org/linux/man-pages/man1/taskset.1.html)を参照してください。

上記操作により、NPU割込みとアプリケーション「rknn_benchmark」は、NPU割込み処理のコア切換オーバーヘッドを除去できるCPU4上で実行されます。

{% endraw %}
