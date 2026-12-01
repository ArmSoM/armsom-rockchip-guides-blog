---
title: RK2118 NPUのクイックスタート、パート4:モデル変換、USB入力および推論結果
description: RK2118 NPUのクイックスタート、パート4:モデル変換、USB入力および推論結果 · RKNN2 V2.5.0
excerpt: RK2118 NPUのクイックスタート、パート4:モデル変換、USB入力および推論結果
translation_key: rknn-v250-rk2118-model-demo
slug: rknn-v250-rk2118-model-demo
lang: ja
date: '2026-10-29'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RK2118
- RKNN
- ツールキット2
- RTスレッド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK_EVB1_RK2118G_V20(RK2118)およびそのマッチングRTスレッドSDKのプラットフォームリファレンス 対応するArmSoMボードが確認されていないため、これらの指示を別のSoCに直接転送しないでください。 検証済みBSPやLinuxカーネルを指定せず、ArmSoMのハードウェアテストは行いません。

出典:中国と英語のRKNN2 RK2118 QuickStart V2.5.0;元のセクション番号は保持されます。 中国語は、そのソースに従います。英語、ロシア語、ドイツ語は英語のソースに従います。 PDF 形式のファイル名、URL、コメント、コマンドが再結合されます。 セクション 5.3 RT-Thread ダウンロードの 3.1 ポイント, しかし、ダウンロード手順は 3.3.1. Docker コマンドは /rt-thread をマウントします。その後のコマンドは相対パス rt-thread/ を使用します。コンテナの作業ディレクトリを確認してください。 未就業の不在が無事に書き込まれていない。 サンプルログ、45msおよび参照出力はArmSoMテストではなく、ソースに属します。 ピン留め/整数インストールコマンドはV2.5.0を保証するものではありません。実際のSDKを確認してください。

[Rockchipソース](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

<!-- rk2118-series:start -->

**RK2118のクイックスタート シリーズ・4/5**

[RK2118 NPU クイックスタート, パート 1: ハードウェア, 接続とシリアルコンソール](/ja/articles/rknn-v250-rk2118-hardware/)

[RK2118 NPU クイックスタート, パート 2: ホスト環境とツールキット2 インストール](/ja/articles/rknn-v250-rk2118-host-environment/)

[RK2118 NPU クイックスタート, パート 3: RT-スレッドと DSP ファームウェア](/ja/articles/rknn-v250-rk2118-firmware/)

**RK2118 NPUのクイックスタート、パート4:モデル変換、USB入力および推論結果**

[RK2118 NPU クイックスタート, パート 5: Docker, FAQ と参照](/ja/articles/rknn-v250-rk2118-docker-faq/)

<!-- rk2118-series:end -->

{% raw %}

## 4. . 実行例プログラム {#4-run-example-programs}

この章では、開発ボード上で例のプログラムを素早く実行する方法を紹介します。 3つの部分に分けられます:

- RKNN SDK の紹介

- RKNNモデル変換

- NPUデモの使い方

### 4.1 RKNN SDK入門 {#41-introduction-to-the-rknn-sdk}

RK2118 NPUの推論はHIFI4 DSP0によって行われます;CPU0は直接NPUハードウェアを作動しません。 関連するコードは3つの部分に分けられます。

```text
components/hifi4/samples/rk2118/npu_demo/ # DSP0 firmware project
| # (menuconfig: HIFI4 Project → npu Demo)
└── npu_demo_dsp0/
    └── src/rknn_api_test.c # Main test program on the DSP side; runs automatically at boot
components/hifi4/rtt/rknn_dsp_comm/ # CPU0-side service (rknn_demo_server)
                                        # Handshakes with the DSP and provides file I/O
components/hifi4/rtt/dsp_fw/npu_demo/ # DSP firmware for packaging
                                        # (dsp0.bin, updated automatically by the DSP build)
```

実行時間データフローは、次のようになります。

1. システム起動後、CPU0 は DSP0 ファームウェアを DSP0 に読み込み、起動します。 rknn_demo_server は CPU0 で準備が整います。

2. DSP0のrknn_api_test.cは、USBフラッシュドライブからモデルファイル(check.rknn)をリクエストし、CPU0でハンダケを確立します。

3. DSP0 は、rknn_init や rknn_run などの API を呼び出して、NPU の推論を実行します。

4. CPU0はPC上の金データと要素ごとの比較のためのUSBのフラッシュ ドライブに不本出力を戻します。

CPU0-side アプリケーションは、RKNN API を直接呼び出さない。 あらゆるテストロジックは、DSP0ファームウェアにあります。 テストロジックを修正するには、DSPファームウェアを再構築し、パッケージ化します。セクション3.3.3を参照してください。

### 4.2 モデル変換 {#42-model-conversion}

以下は、MobileNetV1 を RKNN モデルの変換方法を説明する例として使用します。

rt-thread/components/rknpu/examples/rknn_benchmark/resディレクトリを入力し、convert.pyスクリプトを実行します。 スクリプトは元のPBモデルをRKNNモデルに変換します。

```text
cd rt-thread/components/rknpu/examples/rknn_benchmark/res
python convert.py
```

変換が成功すると、mobilenetv1.rknnとdog.npyが生成されます。dog.npyはモデル入力ファイルです。

注: 次のセクションでUSBフラッシュドライブを作成する前に、mobilenetv1.rknnとcheck.rknnに名前を変更し、input_0.npyにdog.npyを。

### 4.3 NPUデモの使い方 {#43-how-to-use-the-npu-demo}

以下は、DSP ベースの NPU デモの使用方法を説明するために、npu_demo を例に使用しています。

#### 4.3.1 実行方法 {#431-running-method}

ファームウェアがフラッシュされた後、DSP0はシステム起動時に自動的にnpu_demoを実行します。 コマンドは手動で実行する必要はありません。 シリアルポートを通したログを観察します。 すべてのログは [DSP0 INFO] 接頭辞を持っています。

#### 4.3.2 USBフラッシュドライブ上のファイルの準備 {#432-preparing-files-on-the-usb-flash-drive}

FAT32フォーマットUSBフラッシュドライブを用意し、次のディレクトリ構造にファイルを置き、ボードの「USB 2.0 HOST」ポートに差し込みます。 システムは /udisk で自動的にマウントします。

```text
/udisk
└── golden/
    ├── check.rknn # Model file generated in Section 4.2
    └── t0/
        └── <input_tensor_name>.npy # One file for each model input
```

入力ファイル要件:

- ファイルは、データ型float32で標準のNumPy.npyファイルでなければなりません。 データのバイト数が入力要素の×4を等しくしなければなりません。 ファームウェアは、サイズが誤りの場合、入力%dサイズの誤差を厳密に検証し、報告します。

- ファイル名は、モデルの入力テンソル名、with /、 : 、および . に置換される。 例えば、テンソルの名前の入力:0 は input_0.npy に相当します。

- ロードファイル: /udisk/golden/t0/xxx.npy などの最初の実行中にシリアルログに印刷されたファイル名を使用してください。

- 入力 .npy ファイルは RKNN-Toolkit2 から金データとしてエクスポートされます。

#### 4.3.3 結果を見る {#433-viewing-the-results}

結果は2つの場所で利用可能です。

1. シリアルログ:モデル入力/出力情報、各反復のためのNPU推論時間、出力テンソルの最小値と最大値、および最初の16要素。 実行されたメッセージ rknn api テストは、テストが正常に完了したことを示します。

2. USBフラッシュドライブ: 出力が完了すると、 /udisk/golden/t0_`<output_tensor_name>`.npy で float32 ファイルとして書き戻されます(上記と同じネーミングルールを使用して)。 要素によって、PC上で黄金の出力でNumPyと比較された要素を直接読み込むことができます。

ソースの抜粋 MobileNetV1 測定ログ (ArmSoM テストではありません):

```text
[DSP0 INFO] Read model file success: model_buffer = 0xA016CE80, model_size=...
[DSP0 INFO] index=0, name=input:0, n_dims=4, dims=[1, 224, 224, 3], ...
[DSP0 INFO] fmt=NHWC, w_stride=224, size_with_stride=301056, type=FP16
[DSP0 INFO] load file: /udisk/golden/t0/input_0.npy
[DSP0 INFO] Input 0 size check passed: 602112 bytes
[DSP0 INFO] NPU wait 0: Elapse Time = 45ms.
[DSP0 INFO] [0] MobilenetV1/Logits/SpatialSqueeze:0:
[DSP0 INFO] min = -8.1718752, max = 19.21875
```

注:

- モデルを交換するには、check.rknnとUSBフラッシュドライブのt0 /下にある.npyファイルのみを置き換えます。ファームウェアを再構築する必要はありません。

- loop_countやダンプスイッチなどのテストロジックを修正するには、DSPファームウェアを再構築し、パッケージ化します。セクション3.3.3を参照してください。

{% endraw %}
