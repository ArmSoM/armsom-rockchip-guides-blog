---
title: RKNN2 SDK V2.5.0・マルチバッチインフェレンス
description: RKNN2 SDK V2.5.0・マルチバッチ推論・完全開発ガイドシリーズ
excerpt: マルチバッチインフェレンス
translation_key: rknn-v250-sdk-guide-multi-batch
slug: rknn-v250-sdk-guide-multi-batch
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

RKNN2 SDK V2.5.0・14/22**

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

**マルチバッチインフェレンス**

[15. RK3588/RK3576 の NPU SRAM](/ja/articles/rknn-v250-sdk-guide-sram/)

[16. キャッシュコヒーレンシとスパース推論](/ja/articles/rknn-v250-sdk-guide-cache-sparsity/)

[17. カスタム演算子：Python と C API](/ja/articles/rknn-v250-sdk-guide-custom-operators/)

[18. 暗号化モデルのデプロイ](/ja/articles/rknn-v250-sdk-guide-encryption/)

[19. 精度の問題の切り分け](/ja/articles/rknn-v250-sdk-guide-accuracy/)

[20. 性能分析とネットワーク最適化](/ja/articles/rknn-v250-sdk-guide-performance/)

[21. メモリ分析、共有、再利用](/ja/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ、エラー処理、参考資料](/ja/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

### 4.1.4 多バッチ使用法 {#414-multi-batch-usage}

#### 4.1.4.1 マルティ・バッチ・プル {#4141-multi-batch-principle}

RK3588 NPUとRK3576 NPUの2コアに3コアあります。 マルチコア性能を効率的に活用するために、マルチバッチインフェレンス機能が提供されます。 マルチバッチの推論が有効になっている場合、rknn_dup_contextは内部的にコンテキストをコピーするために呼び出されます(rknn_dup_contextはコンテキストの内部だけをコピーし、重量は再使用されます)。 rknn_batch_size=2 の場合、コピーは 1 枚作成されます。rknn_batch_size &gt;=3 の場合、2 枚のコピーが作成されます(ほとんどの 3 コアは同時に作業し、メモリ廃棄物を避けるために 2 枚のみ作成されます)。 各コンテキストcore_maskは0に設定され、複数のコア内で自動スケジューリングができるようにします。 rknn_run() が実行されると、スレッドプールは内部で作成され、3つのスレッドは同時に呼び出され、3つのコンテキストに不当を打ちます。

![図 4-7 多面体内部原理図](/assets/images/rknn-v250/sdk-guide/en/p121-figure-01.webp)

図 4-7 多面体内部原理図

#### 4.1.4.2 MULTI-BATCHの使用法 {#4142-multi-batch-usage}

マルチバッチの使用方法は次のとおりです。

1. Python でマルチバッチ設定を有効にします。

```text
ret = rknn.build(do_quantization=True, dataset='./dataset.txt', rknn_batch_size=3)
```

最適な性能を実現するために、rknn_batch_sizeはRK3588の3つに、RK3576の2つに2つあることを推奨しています。

2. コピーゼロインターフェイスを使用することをお勧めします

#### 4.1.4.3 多岐にわたる表示および出力設定 {#4143-multi-batch-input-and-output-settings}

マルチバッチ機能が有効になっている場合、クライド入力と出力サイズはrknn_batch_size回で、有効でないと有効になります。 各内部コンテキストは、独自の入力オフセットを計算し、この入力オフセットに従って、インピーダンスの入力データを取り出し、独自の出力オフセットを計算し、この出力オフセットに従って独自の出力に書きます。 たとえば、入力オフセットはrknn_batch_sizeに分けられたqueried input_sizeであり、出力オフセットはrknn_batch_sizeによって分けられるqueried output_sizeです。

![図4-8 多バッチ内部入出力アドレスオフセット図](/assets/images/rknn-v250/sdk-guide/en/p122-figure-01.webp)

図4-8 多バッチ内部入出力アドレスオフセット図

{% endraw %}
