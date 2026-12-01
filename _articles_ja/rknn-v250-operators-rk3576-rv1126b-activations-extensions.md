---
title: RKNN2 V2.5.0 · RK3576/RV1126B:活動、正規化および延長
description: RKNN2 V2.5.0 · RK3576/RV1126B:Activations、正規化および延長 ·V2.5.0の源からの完全なオペレータ変数そして制約。
excerpt: RKNN2 V2.5.0 · RK3576/RV1126B:Activations、正規化および延長 ·V2.5.0の源からの完全なオペレータ変数そして制約。
translation_key: rknn-v250-operators-rk3576-rv1126b-activations-extensions
slug: rknn-v250-operators-rk3576-rv1126b-activations-extensions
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

出典ページ:CN 263–278;EN 271–286.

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

[RKNN2 V2.5.0・RK3576/RV1126B:基本と進化](/ja/articles/rknn-v250-operators-rk3576-rv1126b-convolution/)

[RKNN2 V2.5.0・RK3576/RV1126B:再発ネットワーク、算術およびプール](/ja/articles/rknn-v250-operators-rk3576-rv1126b-recurrent-pooling/)

[RKNN2 V2.5.0・RK3576/RV1126B:形状、スライシング、トランスポーズ](/ja/articles/rknn-v250-operators-rk3576-rv1126b-shape-indexing/)

**RKNN2 V2.5.0 · RK3576/RV1126B:活動、正規化および延長**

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

## シグモイド {#sigmoid}

入力テンソルを与えられた、関数 y=1/(1+exp(-x) は出力テンソルを生成するために入力テンソルに要素単位で加えられます

### 導入事例 {#inputs}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### 出力 {#outputs}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support}

- マルチコア:未対応

## タン {#tanh}

指定した入力テンソル要素のハイパーボリックな形を計算します。

### 導入事例 {#inputs-1}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### 出力 {#outputs-1}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### データ型制約 {#data-type-constraints-1}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-1}

- マルチコア:未対応

## ソフトプラス {#softplus}

Softplus 関数要素を y=ln(exp(x)+1) に指定します。

### 導入事例 {#inputs-2}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### 出力 {#outputs-2}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### データ型制約 {#data-type-constraints-2}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-2}

- マルチコア:未対応

## 硬いシグミノイド {#hardsigmoid}

入力テンソルを与えられた、関数 y=max(0,min(1,alpha\*x+beta)) は、出力テンソルを生成するために入力テンソルに要素単位で適用されます。

### 導入事例 {#inputs-3}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### 出力 {#outputs-3}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-3}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-3}

- マルチコア:未対応

## 硬いスウェーデン {#hardswish}

HardSwish 関数要素を賢く、y = x \* max(0, min(1, alpha \* x + beta)) = x \* HardSigmoid(x), alpha=1/6, beta=0.5

### 導入事例 {#inputs-4}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### 出力 {#outputs-4}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### データ型制約 {#data-type-constraints-4}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-4}

- マルチコア:未対応

## ソリューション {#elu}

入力テンソルを、x&lt;0、f(x)=xのx&gt;=0のための機能f(x)=alpha\*(exp(x)-1.)は出力テンソルを作り出すために入力テンソルに要素単位で加えられます、 alpha=1

### 導入事例 {#inputs-5}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### 出力 {#outputs-5}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-5}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-5}

- マルチコア:未対応

## exSwish {#exswish}

ジグモイドリニアユニット関数要素を同様に適用します。 Swish 関数は SiLU 関数、y=x\*sigmoid(x) とも呼ばれます

### 導入事例 {#inputs-6}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### 出力 {#outputs-6}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### データ型制約 {#data-type-constraints-6}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-6}

- マルチコア:未対応

## exMish {#exmish}

入力テンソル、関数のimh(x)=xtanh(softplus(x))=xtanh(ln(1+e^{x}))を、出力テンソルを生成するために入力テンソルに要素単位で加えられます

### 導入事例 {#inputs-7}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### 出力 {#outputs-7}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-7}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-7}

- マルチコア:未対応

## exGelu {#exgelu}

入力テンソルを与えられたy=x\*Φ(x)は出力テンソルを生成するために要素単位で加えられます。 Φ(x) が tanh に設定されるとき: y=0.5\*x\*(1+Tanh(sqrt(2/π)\*(x+0.044715\*x^3)))))。

### 導入事例 {#inputs-8}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### 出力 {#outputs-8}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-8}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-8}

- マルチコア:未対応

## シン {#sin}

指定した入力テンソル要素のシンを計算します。

### 導入事例 {#inputs-9}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### 出力 {#outputs-9}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### データ型制約 {#data-type-constraints-9}

- T1:float16(センサー)

### その他のサポート {#other-support-9}

- マルチコア:未対応

## コスメ {#cos}

与えられた入力テンソル要素を同等に計算します。

### 導入事例 {#inputs-10}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### 出力 {#outputs-10}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### データ型制約 {#data-type-constraints-10}

- T1:float16(センサー)

### その他のサポート {#other-support-10}

- マルチコア:未対応

## どこまでも {#where}

マスク\_tensor の x\_tensor や y\_tensor の値を取得します。 マスク\_tensor のポジションが真の場合、対応する位置の x\_tensor の値が取られます。そうしないと、y\_tensor の値が取り込まれます。

### 導入事例 {#inputs-11}

- マスク\_tensor:T1
    - shape:\[batch,channel,height,width\]
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
    - Broadcasting constraints
        - Broadcasting constraints are the same as the Expand operator
- x\_tensor:T2 の
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
    - Broadcasting constraints
        - Broadcasting constraints are the same as the Expand operator
- y\_tensor:T2 の
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
    - Broadcasting constraints
        - Broadcasting constraints are the same as the Expand operator

### 出力 {#outputs-11}

- 出力:T2
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-11}

- T1:bool (センサー)
- T2:int8(センサー)、float16(センサー)

## exConvStreaming {#exconvstreaming}

スピーチモデルの遅延を抑えるために、元のコンボリューションの入力は、複数の時間枠のスライスに分けられます。 各タイムフレームのスライスは、コンボリューションを計算するために入力として使用され、結果はその後の時間枠のためにキャッシュされ、それによってストリーミングオーディオ処理を実現します。

### 導入事例 {#inputs-12}

- 入出力\_tensor:T1
    - shape:\[batch,channel,height,width\]
        - width: currently width=1 is supported.
    - Quantization support
        - per-layer
- 体重:T1
    - shape:\[output\_channel,input\_channel,kernel\_h,kernel\_w\]
        - kernel\_h∈\[1,31\]
        - kernel\_w∈\[1,31\]
    - Quantization support
        - per-layer
        - per-channel

### 出力 {#outputs-12}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### 属性 {#attributes}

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

### データ型制約 {#data-type-constraints-12}

- T1:float16(センサー)

### その他のサポート {#other-support-11}

- マルチコア:未対応

## exConvStreamingPRelu/LeakyRelu(リーキール) {#exconvstreamingpreluleakyrelu}

exConvStreamingおよびPRelu/LeakyReluの溶断された計算、出力= PRelu (exConvStreaming (入力)またはOutput= LeakyRelu (exConvStreaming (入力))。 記述および指定の制約はexConvStreamingと同じです

## exGlu {#exglu}

出力された線形単位機能、入力行列の先頭半分であり、bは2番目の半分のGLU(a,b)=aσ(b)です

### 導入事例 {#inputs-13}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support:per-layer

### 出力 {#outputs-13}

- 出力:T1
    - shape:\[batch,channel/2,height,width\]
    - Quantization support:per-layer

### データ型制約 {#data-type-constraints-13}

- T1:int8(センサー)、float16(センサー)

### 属性 {#attributes-1}

- axis: int (デフォルト値 = 1)
    - The dimension to split the input
    - Constraint: only 1 is supported

### その他のサポート {#other-support-12}

- マルチコア:未対応

## exMatMul {#exmatmul}

マトリックスの乗算操作

```text
Y = A·B + C    if c_type = "add"
Y = A·B * C    if c_type = "mul"
```

### 導入事例 {#inputs-14}

- A:T1
    - shape:\[b,k,1,n\]
        - k ∈(0,8192\]
    - Quantization support
        - per-layer
- B:T1
    - shape:\[b,k,1,m\]
    - Quantization support
        - per-layer
- C (任意):T1、T2
    - shape:\[b,n,1,m\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
        - Broadcasting constraints are the same as the Expand operator

### 出力 {#outputs-14}

- Y:T1
    - shape:\[b,n,1,m\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-14}

- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)

### 属性 {#attributes-2}

- c\_type: 文字列 (デフォルト "add")
    - add and mul are optional, indicating whether C is added or multiplied

### その他のサポート {#other-support-13}

- マルチコア: 未対応

## exNorm {#exnorm}

入力データに各種正規化処理を実行します。 現在3種類以上がサポートされています。AceerNormalization、RMSNormalization、MeanVarianceNormalization:

```text
LayerNorm(x) = ((x - μ) / sqrt(σ^2 + ε)) * W + B
```

```text
RMSNorm(x) = (x / sqrt(RMS^2 + ε)) * W + B
```

```text
MeanVarianceNorm(x) = ((x - μ) / sqrt(Variance + ε)) * W + B
```

ここで:x は入力ベクトルです。μ と σ2 は、それぞれ入力ベクトルの平均と分散です。

```text
μ = (1/H) * Σ[i=1..H](x_i)
```

```text
σ^2 = (1/H) * Σ[i=1..H]((x_i - μ)^2)
```

RMS は入力ベクトルの根本的な意味の正方形です:

```text
RMS = sqrt((1/H) * Σ[i=1..H](x_i^2))
```

変異は入力ベクトルの同等な分散です:

```text
Variance = (1/H) * Σ[i=1..H](x_i^2) - μ^2
```

εはゼロで分割を防ぐために使われる小数です。 W と B はオプションのパラメーターです。

### 導入事例 {#inputs-15}

- X:T1
    - shape:\[batch,channel,height,width\]
- W (任意):T1
    - shape:\[batch,channel,height,width\]
- B (任意):T1
    - shape:\[batch,channel,height,width\]

### 出力 {#outputs-15}

- Y:T1
    - shape:\[batch,channel,height,width\]

### データ型制約 {#data-type-constraints-15}

- T1:float16(センサー)

### 属性 {#attributes-3}

- epsilon: フロート (デフォルト値 1e-05)
    - The epsilon value used to prevent division by 0
- モード:string
    - Three normalization modes are available: layer, rms, and mean\_var
- axes: int64\[\] (デフォルト値\[1\])
    - Normalization axes, currently only \[1\] and \[1,2,3\] are supported

### その他のサポート {#other-support-14}

- マルチコア:未対応

## exSDPAttention {#exsdpattention}

クエリ、キー、値間のドットプロダクティブの注意(SDPA)を計算

### 導入事例 {#inputs-16}

- クエリ:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
    - Quantization support
        - per-layer
- キー:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
- 値:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
    - Quantization support
        - per-layer
- マスク(任意):T1、T2
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - By default, supports broadcasting along arbitrary dimensions
        - After FA support is enabled, only three specifications are supported: \[b,c,1,1\], \[1,c,1,1\], and \[1,c,h,w\]
- スケール(任意):T3

### 出力 {#outputs-16}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-16}

- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)

### その他のサポート {#other-support-15}

- マルチコア: RK3576 対応 / RV1126B 対応
- FlashAttentionV2(FA): 対応
    - Implemented based on https://arxiv.org/abs/2307.08691. Acceleration is achieved by caching inner loops and reducing bandwidth usage, but this increases the model size. Please choose whether to enable it according to your specific scenario and model
    - RKNPU driver version &gt;= 0.9.7
    - RKNPU Runtime library (librknnrt.so) version &gt;= 2.1.0
    - Supported data type: float16

## exWindow {#exwindow}

exWindowは、swin\_transformerのwindow\_partitionとwindow\_reverse操作から始まります。 オリジナルの紙では、入力機能は複数の非重複ウィンドウに分割され、各サイズのウィンドウ\_size×window\_size。 入出力機能と出力機能は、高さと幅のどちらの方向でも4次元形状で分割する必要があります。 pytorch の実装は以下のとおりです。

```python
def window_partition(x, window_size):
    """
    Args:
        x: (B, C, H, W)
        window_size (int): window size
    Returns:
        windows: (B, C, num_windows * num_windows, window_size * window_size)
    """
    B, C, H, W = x.shape
    x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
    windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size * window_size)
    return windows

def window_reverse(windows, window_size, H, W):
    """
    Args:
        windows: (B, C, num_windows * num_windows, window_size * window_size)
        window_size (int): Window size
        H (int): Height of image
        W (int): Width of image
    Returns:
        x: (B, C, H, W)
    """
    B, C, _, _ = windows.shape
    x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
    x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
    return x
```

### 導入事例 {#inputs-17}

- X:T1
    - shape:\[batch,channel,height,width\]

### 出力 {#outputs-17}

- Y:T1
    - shape:\[batch,channel,height,width\]

### データ型制約 {#data-type-constraints-17}

- T1:int8(センサー)、float16(センサー)

### 属性 {#attributes-4}

- モード:string
    - Supported modes: partition, reverse, partition\_num\_first
        - partition: implemented with reference to window\_partition;
        - reverse: implemented with reference to window\_reverse;
        - partition\_num\_first: the difference from partition is that the H,W of partition\_num\_first are divided according to num\_windows, while the H,W of partition are divided according to window\_sizes.
- window\_sizes:listofints の一覧
    - A 2-dimensional vector, the window size. Defines the height and width of each window. Attention computation and feature extraction within the window are based on this size.
- num\_windows:listofints(リストフォート)
    - A 2-dimensional vector, the number of windows. Defines how many windows the height and width of the input feature are divided into.

### その他のサポート {#other-support-16}

- マルチコア:未対応
{% endraw %}
