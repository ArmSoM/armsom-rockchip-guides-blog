---
title: RKNN2 V2.5.0・RK3576/RV1126B:基本とコンボ
description: RKNN2 V2.5.0・RK3576/RV1126B:基本とコンボ・コンボ・コンプリート・オペレータのパラメータとV2.5.0ソースからの制約。
excerpt: RKNN2 V2.5.0・RK3576/RV1126B:基本とコンボ・コンボ・コンプリート・オペレータのパラメータとV2.5.0ソースからの制約。
translation_key: rknn-v250-operators-rk3576-rv1126b-convolution
slug: rknn-v250-operators-rk3576-rv1126b-convolution
lang: ja
date: '2026-10-29'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RKNN
- ツールキット2
- NPU
- V2.5.0
- RK3576/RV1126B
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

このRKNN2 V2.5.0プラットフォームリファレンスは、ArmSoM開発者がモデルを選択および適応するのに役立ちます。 すべてのArmSoMボードでのサポートを確立しません。ボードSOC、実際のツールキット2、ランタイム、NPUドライバ、BSPバージョンを確認します。 ソースは、ユニバーサルLinuxカーネルバージョンを指すものではありません。 ArmSoM ハードウェア検証は行いません。

出典:中国と英語のRKNN2サポートオペレータとコントレイント参照V2.5.0、374および384ページそれぞれ。 中国語は中国語版に続いています。英語、ロシア語、ドイツ語は英語版に従います。 プラットフォームの制約は分離されず、 英語PDF自体には中国語I/O図と出力テーブルが含まれており、その実証は編集可能なローカライズされたテーブルで保持されます。 ConvTranpose や元の LSTM/GRU などのソースのスペルが保存されます。これらの式は SDK 実装に修正されません。

出典ページ:CN 220-230;EN 227–237.

[RockchipRKNN2](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

<details markdown="1">
<summary>オペレータ参照シリーズ</summary>

[RKNN2 V2.5.0・RK3566/RK3568:基本と進化](/ja/articles/rknn-v250-operators-rk3566-rk3568-convolution/)

[RKNN2 V2.5.0・RK3566/RK3568:再発ネットワーク、算術およびプール](/ja/articles/rknn-v250-operators-rk3566-rk3568-recurrent-pooling/)

[RKNN2 V2.5.0・RK3566/RK3568:形状、スライシング、トランスポーズ](/ja/articles/rknn-v250-operators-rk3566-rk3568-shape-indexing/)

[RKNN2 V2.5.0・RK3566/RK3568:活性化、正規化、拡張機能](/ja/articles/rknn-v250-operators-rk3566-rk3568-activations-extensions/)

[RKNN2 V2.5.0・RK3588:基本と進化](/ja/articles/rknn-v250-operators-rk3588-convolution/)

[RKNN2 V2.5.0・RK3588:再発ネットワーク、算術およびプール](/ja/articles/rknn-v250-operators-rk3588-recurrent-pooling/)

[RKNN2 V2.5.0・RK3588:形状、スライシング、トランスポーズ](/ja/articles/rknn-v250-operators-rk3588-shape-indexing/)

[RKNN2 V2.5.0・RK3588:アクティベーション、正規化、拡張機能](/ja/articles/rknn-v250-operators-rk3588-activations-extensions/)

[RKNN2 V2.5.0・RK3562:基本と進化](/ja/articles/rknn-v250-operators-rk3562-convolution/)

[RKNN2 V2.5.0・RK3562:再発ネットワーク、算術およびプール](/ja/articles/rknn-v250-operators-rk3562-recurrent-pooling/)

[RKNN2 V2.5.0・RK3562:形状、スライシング、トランスポーズ](/ja/articles/rknn-v250-operators-rk3562-shape-indexing/)

[RKNN2 V2.5.0・RK3562:アクティベーション、正規化、拡張機能](/ja/articles/rknn-v250-operators-rk3562-activations-extensions/)

[RKNN2 V2.5.0・RV1103/RV1106:基本と進化](/ja/articles/rknn-v250-operators-rv1103-rv1106-convolution/)

[RKNN2 V2.5.0・RV1103/RV1106:再発ネットワーク、算術およびプール](/ja/articles/rknn-v250-operators-rv1103-rv1106-recurrent-pooling/)

[RKNN2 V2.5.0・RV1103/RV1106:形状、スライシング、トランスポーズ](/ja/articles/rknn-v250-operators-rv1103-rv1106-shape-indexing/)

[RKNN2 V2.5.0・RV1103/RV1106:活性化、正規化、拡張機能](/ja/articles/rknn-v250-operators-rv1103-rv1106-activations-extensions/)

RKNN2 V2.5.0・RK3576/RV1126B:基本と進化**

[RKNN2 V2.5.0・RK3576/RV1126B:再発ネットワーク、算術およびプール](/ja/articles/rknn-v250-operators-rk3576-rv1126b-recurrent-pooling/)

[RKNN2 V2.5.0・RK3576/RV1126B:形状、スライシング、トランスポーズ](/ja/articles/rknn-v250-operators-rk3576-rv1126b-shape-indexing/)

[RKNN2 V2.5.0・RK3576/RV1126B:活性化、正規化、拡張機能](/ja/articles/rknn-v250-operators-rk3576-rv1126b-activations-extensions/)

[RKNN2 V2.5.0・RK2118:基本と進化](/ja/articles/rknn-v250-operators-rk2118-convolution/)

[RKNN2 V2.5.0・RK2118:再発ネットワーク、算術およびプール](/ja/articles/rknn-v250-operators-rk2118-recurrent-pooling/)

[RKNN2 V2.5.0・RK2118:形状、スライシング、トランスポーズ](/ja/articles/rknn-v250-operators-rk2118-shape-indexing/)

[RKNN2 V2.5.0・RK2118:アクティベーション、正規化、拡張機能](/ja/articles/rknn-v250-operators-rk2118-activations-extensions/)

[RKNN2 V2.5.0・RV1103B/RV1106B:基本と進化](/ja/articles/rknn-v250-operators-rv1103b-rv1106b-convolution/)

[RKNN2 V2.5.0・RV1103B/RV1106B:再発ネットワーク、算術およびプール](/ja/articles/rknn-v250-operators-rv1103b-rv1106b-recurrent-pooling/)

[RKNN2 V2.5.0・RV1103B/RV1106B:形状、スライシング、トランスポーズ](/ja/articles/rknn-v250-operators-rv1103b-rv1106b-shape-indexing/)

[RKNN2 V2.5.0・RV1103B/RV1106B:活性化、正規化、拡張機能](/ja/articles/rknn-v250-operators-rv1103b-rv1106b-activations-extensions/)

[RKNN2 V2.5.0・CPU オペレータサポートと制約](/ja/articles/rknn-v250-operators-cpu/)

[RKNN2 V2.5.0・GPU オペレータサポートと制約](/ja/articles/rknn-v250-operators-gpu/)

[RKNN2 V2.5.0・モデルI/O、アライメント、コンボリューション制限](/ja/articles/rknn-v250-operators-model-io/)

</details>

{% raw %}

## RK3576/RV1126B {#rk3576rv1126b}

## 追加 {#add}

要素指向のバイナリー追加(C=A+B)を実行し、多方向性NumPyスタイルの放送をサポート

### 導入事例 {#inputs}

- A:T1,T2
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
        - Broadcasting constraints are the same as the Expand operator
- B:T1,T2
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
        - Broadcasting constraints are the same as the Expand operator

### 出力 {#outputs}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints}

- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)

### その他のサポート {#other-support}

- マルチコア: RK3576 対応 / RV1126B 対応

## AddRelu {#addrelu}

溶融コンピュテーション、C=Relu(A+B)を追加およびRelu

### 導入事例 {#inputs-1}

- 同じように追加

### 出力 {#outputs-1}

- 同じように追加

### その他のサポート {#other-support-1}

- マルチコア: RK3576 対応 / RV1126B 対応

## バッチノーマライズ {#batchnormalization}

https://arxiv.org/abs/1502.03167の記述に従って入力テンソルのバッチ正規化を実行します

### 導入事例 {#inputs-2}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### 出力 {#outputs-2}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-1}

- T1:int8(センサー)、float16(センサー)

### 属性 {#attributes}

- epsilon: フロート (デフォルト値 = 1e-5)
    - A real number added when dividing by the standard deviation to prevent division by 0
    - epsilon∈(0,∞\]
- モーメント:フロート
    - Sliding average parameters during training

### その他のサポート {#other-support-2}

- マルチコア:未対応

## 連結 {#concat}

軸で指定した軸に沿ってベクトルを1つのベクトルに連結します。 軸寸法以外のベクトルは同じサイズでなければなりません

### 導入事例 {#inputs-3}

- 入出力\_tensor:T
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### 出力 {#outputs-3}

- 出力:T
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-2}

- T:int8(センサー)、float16(センサー)

### 属性 {#attributes-1}

- axisint64の特長
    - axis∈{0,1,2,3}

## コンセプト {#convolution}

コンセプト

### 導入事例 {#inputs-4}

- 入出力\_tensor:T1
    - shape:\[batch,channel,height,width\]
        - width: when dilated\_kernel\_h&gt;1, width&lt;16383. In addition, the first-layer input width is restricted; see the model input description for details.
    - Quantization support
        - per-layer
- 体重:T1
    - shape:\[output\_channel,input\_channel,kernel\_h,kernel\_w\]
        - kernel\_h∈\[1,31\]
        - kernel\_w∈\[1,31\]
    - Quantization support
        - per-layer
        - per-channel

### 出力 {#outputs-4}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### 属性 {#attributes-2}

- strides:int(strides\_h,strides\_w) の文字列を生成します。
    - stride\_h∈\[1,7\]
    - stride\_w∈\[1,7\]
- パッド:int(pads\_top、pads\_left、pads\_bottom、pads\_right)
    - pads\_top∈\[0,15\]
    - pads\_left∈\[0,15\]
    - pads\_bottom∈\[0,15\]
    - pads\_right∈\[0,15\]
- グループ:int
- 関係:int(dilations\_h、dilations\_w)
    - dilations\_h∈\[1,31\]
    - dilations\_w∈\[1,31\]

### データ型制約 {#data-type-constraints-3}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-3}

- マルチコア: RK3576 対応 / RV1126B 対応

## 奥深さのコンボリューション {#depthwise-convolution}

深さ方向分離可能な汚染

### 導入事例 {#inputs-5}

- 入出力\_tensor:T1
    - shape:\[batch,channel,height,width\]
        - width: when dilated\_kernel\_h&gt;1, width&lt;16383. In addition, the first-layer input width is restricted; see the model input description for details.
    - Quantization support
        - per-layer
- 体重:T1
    - shape:\[output\_channel,input\_channel,kernel\_h,kernel\_w\]
        - kernel\_h∈\[1,8\]
        - kernel\_w∈\[1,8\]
    - Quantization support
        - per-layer
        - per-channel

### 出力 {#outputs-5}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### 属性 {#attributes-3}

- strides:int(strides\_h,strides\_w) の文字列を生成します。
    - stride\_h∈\[1,7\]
    - stride\_w∈\[1,7\]
- パッド:int(pads\_top、pads\_left、pads\_bottom、pads\_right)
    - pads\_top∈\[0,15\]
    - pads\_left∈\[0,15\]
    - pads\_bottom∈\[0,15\]
    - pads\_right∈\[0,15\]
- グループ:int
- 関係:int(dilations\_h、dilations\_w)
    - dilations\_h∈\[1,32\]
    - dilations\_w∈\[1,32\]

### データ型制約 {#data-type-constraints-4}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-4}

- マルチコア: RK3576 対応 / RV1126B 対応

## 進化のRelu {#convolutionrelu}

結束および溶融混入、Output=Relu(Conv(Input))。 説明と仕様制約は、Convolutionと同じです

### その他のサポート {#other-support-5}

- マルチコア: RK3576 対応 / RV1126B 対応

## コントロールクリップ {#convolutionclip}

結束およびクリップ溶融計算、Output=Clip(Conv(Input))。 説明と仕様制約は、Convolutionと同じです

### その他のサポート {#other-support-6}

- マルチコア: RK3576 対応 / RV1126B 対応

## 進化PRelu/LeakyRelu {#convolutionpreluleakyrelu}

結束およびPRelu/LeakyReluの溶断された計算、出力=PRelu (Conv(Input)))または出力=LeakyRelu(Conv(Input))。 説明と仕様制約は、Convolutionと同じです

### その他のサポート {#other-support-7}

- マルチコア: RK3576 対応 / RV1126B 対応

## 進化追加 {#convolutionadd}

関与し、溶断された計算を追加, output=Add(Conv(Input0),Input1). 説明と仕様制約は、Convolutionと同じです

### その他のサポート {#other-support-8}

- マルチコア: RK3576 対応 / RV1126B 対応

## 進化シグマイド {#convolutionsigmoid}

結束およびシグマイド溶断計算、Output=Sigmoid (Conv(Input))。 説明と仕様制約は、Convolutionと同じです

### その他のサポート {#other-support-9}

- マルチコア: RK3576 対応 / RV1126B 対応

## 導入事例 {#convolutiontanh}

結束およびタン溶融計算、Output=Tanh(Conv(Input))。 説明と仕様制約は、Convolutionと同じです

### その他のサポート {#other-support-10}

- マルチコア: RK3576 対応 / RV1126B 対応

## 進化ソフトプラス {#convolutionsoftplus}

結束およびSoftplusの溶断された計算、Output=Softplus (Conv (入力))。 説明と仕様制約は、Convolutionと同じです

### その他のサポート {#other-support-11}

- マルチコア: RK3576 対応 / RV1126B 対応

## 進化ハードシグマイド {#convolutionhardsigmoid}

結束およびハードシグマイド溶断計算、Output=HardSigmoid(Conv(Input))。 説明と仕様制約は、Convolutionと同じです

### その他のサポート {#other-support-12}

- マルチコア: RK3576 対応 / RV1126B 対応

## 進化ハードスウェーデン {#convolutionhardswish}

結束およびハードスウェーデンの溶断計算、Output=HardSwish(Conv(Input))。 説明と仕様制約は、Convolutionと同じです

### その他のサポート {#other-support-13}

- マルチコア: RK3576 対応 / RV1126B 対応

## 進化する {#convolutionelu}

結束および溶溶溶溶溶融計算、Output=Elu(Conv(Input))。 説明と仕様制約は、Convolutionと同じです

### その他のサポート {#other-support-14}

- マルチコア: RK3576 対応 / RV1126B 対応

## 簡体中文 {#convolutionswish}

結束およびスウェーデンの溶断計算、Output=Swish(Conv(Input))。 説明と仕様制約は、Convolutionと同じです

### その他のサポート {#other-support-15}

- マルチコア: RK3576 対応 / RV1126B 対応

## コンセプト {#convolutionmish}

関与と混同の融合計算、Output=Mish(Conv(Input))。 説明と仕様制約は、Convolutionと同じです

### その他のサポート {#other-support-16}

- マルチコア: RK3576 対応 / RV1126B 対応

## 進化追加Relu {#convolutionaddrelu}

結束および溶溶溶溶溶溶溶融計算、Output=Relu(Conv(Input0)、Input1)を追加。 説明と仕様制約は、Convolutionと同じです

### その他のサポート {#other-support-17}

- マルチコア: RK3576 対応 / RV1126B 対応

## トランスポーズ {#convtranspose}

トランスポーズの関与

### 導入事例 {#inputs-6}

- 入出力\_tensor:T1
    - shape:\[batch,channel,height,width\]
        - width: when dilated\_kernel\_h&gt;1, width&lt;16383. In addition, the first-layer input width is restricted; see the model input description for details.
    - Quantization support
        - per-layer
- 体重:T1
    - shape:\[output\_channel,input\_channel,kernel\_h,kernel\_w\]
        - kernel\_h∈\[1,31\]
        - kernel\_w∈\[1,31\]
    - Quantization support
        - per-layer
        - per-channel

### 出力 {#outputs-6}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### 属性 {#attributes-4}

- strides:int(strides\_h,strides\_w) の文字列を生成します。
    - stride\_h∈\[1,8\]
    - stride\_w∈\[1,8\]
- パッド:int(pads\_top,pads\_left,pads\_bottom,pads\_right) 設定時に注意: カーネル\_hdilations\_h-dilations\_h-pads\_top&lt;0 はサポートされていません; kernel\_wdilations\_w- dilations\_w-pads\_left&lt;0 はサポートされていません。 stride\_h(height-1)-pads\_top+1&lt;output\_h はサポートされていません。 stride\_w(width-1)-pads\_left+1&lt;output\_w はサポートされていません
    - pads\_top∈\[0,15\]
    - pads\_left∈\[0,15\]
    - pads\_bottom∈\[0,15\]
    - pads\_right∈\[0,15\]
- グループ:int
    - group: only 1 is supported; num\_output is supported if and only if num\_input=num\_output
- 関係:int(dilations\_h、dilations\_w)
    - dilations\_h∈\[1,32\]
    - dilations\_w∈\[1,32\]
    - When dilation is not equal to (1,1), only kernel=(1,1) is supported

### データ型制約 {#data-type-constraints-5}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-18}

- マルチコア:未対応

## コーントランポーズRelu {#convtranposerelu}

ConvTranspose と Relu の溶断計算、Output=Relu(ConvTranspose(Input))。 説明と仕様制約は、ConvTransposeと同じです

## コンヴトランポーズクリップ {#convtranposeclip}

ConvTranspose とクリップの溶断計算、Output=Clip(ConvTranspose(Input))。 説明と仕様制約は、ConvTransposeと同じです

## ConvTranposePRelu/LeakyRelu の特長 {#convtranposepreluleakyrelu}

ConvTranspose と PRelu/LeakyRelu は、コンプリート(ConvTranspose(Input))、または output= LeakyRelu(ConvTranspose(Input)) の計算を溶かしました。 説明と仕様制約は、ConvTransposeと同じです

## ConvTranposeAdd(コンブトランポーズ) {#convtranposeadd}

ConvTranspose と溶断された計算、Output=Add(ConvTranspose(Input0)、Input1) を追加。 説明と仕様制約は、ConvTransposeと同じです

## コンヴトランポーズシグマイド {#convtranposesigmoid}

ConvTranspose と Sigmoid の溶断計算, output=Sigmoid(ConvTranspose(Input)). 説明と仕様制約は、ConvTransposeと同じです

## コーントランポーズタン {#convtranposetanh}

ConvTranspose と Tanh は、計算、Output=Tanh (ConvTranspose(Input)) を溶かしました。 説明と仕様制約は、ConvTransposeと同じです

## テュンプスSoftplus {#convtranposesoftplus}

ConvTranspose と Softplus の溶断計算、Output=Softplus(ConvTranspose(Input))。 説明と仕様制約は、ConvTransposeと同じです

## コンヴトランポーズハードシグモイド {#convtranposehardsigmoid}

ConvTranspose と HardSigmoid は、計算、Output=HardSigmoid(ConvTranspose(Input)) を溶かしました。 説明と仕様制約は、ConvTransposeと同じです

## コーントランポーズハードスウェーデン {#convtranposehardswish}

ConvTranspose と HardSwish の溶断計算, output=HardSwish(ConvTranspose(Input)). 説明と仕様制約は、ConvTransposeと同じです

## コーントランポーズ {#convtranposeelu}

ConvTranspose と Elu 溶断計算、Output=Elu(ConvTranspose(Input))。 説明と仕様制約は、ConvTransposeと同じです

## コーントランポーズスウェーデン {#convtranposeswish}

ConvTranspose と Swish の溶断計算, output=Swish(ConvTranspose(Input)). 説明と仕様制約は、ConvTransposeと同じです

## ネクスト・パンスト {#convtranposemish}

ConvTranspose と Mish の溶断計算, output=Mish(ConvTranspose(Input)). 説明と仕様制約は、ConvTransposeと同じです

{% endraw %}
