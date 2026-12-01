---
title: RKNN2 V2.5.0 · RK3576/RV1126B:形、スライスおよびtranspose
description: RKNN2 V2.5.0 · RK3576/RV1126B:Shapes、スライシングおよびトランスポーズ・V2.5.0ソースからの完全なオペレータ変数そして制約。
excerpt: RKNN2 V2.5.0 · RK3576/RV1126B:Shapes、スライシングおよびトランスポーズ・V2.5.0ソースからの完全なオペレータ変数そして制約。
translation_key: rknn-v250-operators-rk3576-rv1126b-shape-indexing
slug: rknn-v250-operators-rk3576-rv1126b-shape-indexing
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

出典ページ:CN 250–263;EN 258–271。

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

RKNN2 V2.5.0・RK3576/RV1126B:形状、スライシング、トランスポーズ**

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

## ソリューション {#relu}

入力テンソルの負の値をゼロに設定し、正の値を変更しない状態に保つ

### 導入事例 {#inputs}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - None

### 出力 {#outputs}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support}

- マルチコア:未対応

## クリップ/ReLU6 {#cliprelu6}

入力テンソルの値を範囲\[0,6\]にクリップします。

### 導入事例 {#inputs-1}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - None

### 出力 {#outputs-1}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-1}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-1}

- マルチコア:未対応

## プレル {#prelu}

学習可能なパラメータで入力テンソルの負の値をスケールし、正の値を変更しない

### 導入事例 {#inputs-2}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer/per-channel
    - Broadcasting support
        - None

### 出力 {#outputs-2}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer/per-channel

### 属性 {#attributes}

- 斜面: PRelu の係数
    - Only a single scalar or C-dimension coefficients are supported

### データ型制約 {#data-type-constraints-2}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-2}

- マルチコア:未対応

## リーキーレル {#leakyrelu}

固定比で入力テンソルの負の値をスケールし、正の値を変更しない

### 導入事例 {#inputs-3}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - None

### 出力 {#outputs-3}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-3}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-3}

- マルチコア:未対応

## 形を変える {#reshape}

入力データやエレメント数を変更することなく、指定した形状のテンソルを返します。

### 導入事例 {#inputs-4}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### 出力 {#outputs-4}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-4}

- T1:int8(センサー)、float16(センサー)

### 属性 {#attributes-1}

- 形状:int
    - Specifies the shape of the output tensor

### その他のサポート {#other-support-4}

- マルチコア:未対応

## サイズ変更 {#resize}

入力テンソルのサイズを変更します。 一般的に、出力のテンソルの各値を、その辺の入力テンソル値(例、サンプリング位置)の重み平均として計算します。

### 導入事例 {#inputs-5}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
- roi(任意):T2
    - Currently not supported
- スケール(任意):T2
    - The array of scale factors along each dimension
- サイズ(任意):T3
    - The target size of the output tensor

### 出力 {#outputs-5}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-5}

- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:int64(センサー)

### 属性 {#attributes-2}

- アンチエイリアス: int (デフォルト値 0)
    - Currently not supported to set
- 軸:int\[\]
    - Currently not supported to set
- 文字列(デフォルト値 "half\_pixel")
    - Currently only half\_pixel, pytorch\_half\_pixel, and align\_corners are supported
- cubic\_coeff\_a: float (デフォルト -0.75)
    - Currently not supported to set
- ディレクティブ: int (デフォルト値 0)
    - Currently not supported to set
- extrapolation\_value: float (デフォルト 0)
    - Currently not supported to set
- keep\_aspect\_ratio\_policy: 文字列 (デフォルト値 "stretch")
    - Currently not supported to set
- モード: 文字列 (デフォルト値 "nearest")
    - Currently only nearest and linear are configurable
- close\_mode: 文字列 (デフォルト値 "round\_prefer\_floor")
    - Currently not supported to set Support Note Currently only integer scaling in width/height direction is supported, and the scale factor must be an integer multiple of 2-8. If the input is (1,c,1,1), it can be scaled up to (1,c,h,w)
- マルチコア: 未対応

## スライス {#slice}

数値のスライスと同じルールで、現在のベクトルのスライスを取得します。

### 導入事例 {#inputs-6}

- 入出力\_tensor:T
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### 出力 {#outputs-6}

- 出力:T
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-6}

- T:int8(センサー)、float16(センサー)

### 属性 {#attributes-3}

- 開始:int(センサー)
    - The start position of the split: No limitation
- 終了:int(センサー)
    - The end position of the split: No limitation
- axes:int(センサー)
    - The axis to split: any axis 0~3 is supported, and multiple axes can be selected simultaneously
- ステップ:int(センサー)
    - The step size of the corresponding axis for splitting
    - When height\*width==1&amp;&amp;channel%subc==0&amp;&amp;starts\[1\]%subc==0&amp;&amp;ends\[1\]% when subc==0&amp;&amp;steps\[1\]&lt;=subc, steps can be other than 1; otherwise, Slice OP can only run on the NPU when steps==\[1,1,1,1\]

## ソフトマックス {#softmax}

この演算子は、指定した入力の正規化指数を計算します。

Softmax(入力、軸)=exp(入力-最大(入力、軸))/Σ\_axis exp(入力-最大(入力、軸))

「axis」属性は、Softmax が実行される寸法を示します。 出力テンソルは同じ形状を持ち、対応する入力のSoftmax値が含まれています。

### 導入事例 {#inputs-7}

- 入力:T1
    - shape:\[batch,channel,height,width\]
        - Subject to the transpose specification constraints

### 出力 {#outputs-7}

- 出力:T1
    - shape:\[batch,channel,height,width\]

### データ型制約 {#data-type-constraints-7}

- T1:int8(センサー)、float16(センサー)

### 属性 {#attributes-4}

- 軸線:int64
    - The axis for softmax: 1,3, i.e., channel and width directions

### その他のサポート {#other-support-5}

- マルチコア:未対応

## exSoftmax13 {#exsoftmax13}

この演算子は、指定した入力の正規化指数を計算します。

exSoftmax13(入力、軸)=exp(入力-最大(入力、軸線))/Σ\_axis exp(入力-最大(入力、軸線))

「axis」属性は、Softmax が実行される寸法を示します。 出力テンソルは同じ形状を持ち、対応する入力のSoftmax値が含まれています。

### 導入事例 {#inputs-8}

- 入力:T1
    - shape:\[batch,channel,height,width\]
        - Subject to the transpose specification constraints

### 出力 {#outputs-8}

- 出力:T1
    - shape:\[batch,channel,height,width\]

### データ型制約 {#data-type-constraints-8}

- T1:int8(センサー)、float16(センサー)

### 属性 {#attributes-5}

- 軸線:int64
    - The axis for softmax: 1,3, i.e., channel and width directions

### その他のサポート {#other-support-6}

- マルチコア:未対応

## exSoftmaxMask {#exsoftmaxmask}

この演算子は、指定した入力の正規化指数を計算します。

```text
input(x, mask_t, mask_value) =
    x + (mask_t - 1) * inf       if mask_value = 0
    x + mask_t * (-inf)          elif mask_value = 1
```

```text
exSoftmaxMask(input, axis) = exp(input - max(input, axis)) / Σ_axis(exp(input - max(input, axis)))
```

「axis」属性は、Softmax が実行される寸法を示します。 出力テンソルは同じ形状を持ち、対応する入力のSoftmax値が含まれています。

### 導入事例 {#inputs-9}

- 入力:T1
    - shape:\[batch,channel,height,width\]
        - Subject to the transpose specification constraints
- マスク(任意):T1
    - shape:\[1,channel,height,width\]
        - channel∈(0,8192\]
        - width: · axis=1,No limitation; · axis=3/-1,width∈(0,8192\]

### 出力 {#outputs-9}

- 出力:T1
    - shape:\[batch,channel,height,width\]

### データ型制約 {#data-type-constraints-9}

- T1:int8(センサー)、float16(センサー)

### 属性 {#attributes-6}

- 軸線:int64
    - The axis for softmax: 1,3, i.e., channel and width directions
- マスク\_value:int64
    - The values to be masked: 0,1

### その他のサポート {#other-support-7}

- マルチコア:未対応

## スプリット {#split}

ベクトルを軸方向に沿ってnum\_outputsベクトルに分割します。分割は、各分割ベクトルのサイズを軸に沿って指定します

### 導入事例 {#inputs-10}

- 入出力\_tensor:T
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### 出力 {#outputs-10}

- 出力:T
    - One or more output vectors, determined by the num\_outputs attribute
    - shape: determined by the splitting situation
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-10}

- T:int8(センサー)、float16(センサー)

### 属性 {#attributes-7}

- 軸線:int
    - axis∈{0,1,2,3}
- num\_outputs:int の一覧
- 分割:int(センサー)

## サブサブサブ {#sub}

- 複数の方向性NumPyスタイルの放送をサポートする、要素指向のバイナリ減算(C=A-B)を実行します

### 導入事例 {#inputs-11}

- A:T1,T2
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - \[b,c,1,1\]
        - \[scalar\]
- B:T1,T2
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - \[b,c,1,1\]
        - \[scalar\]

### 出力 {#outputs-11}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-11}

- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)

### その他のサポート {#other-support-8}

- マルチコア: 未対応

## タイル {#tile}

与えられたテンソルをタイルでテンソルを指示します。 これは、Numpyのタイル機能と同じですが、放送なし

### 導入事例 {#inputs-12}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
- 繰り返し:T2
    - shape:\[batch,channel,height,width\]

### 出力 {#outputs-12}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-12}

- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)

### その他のサポート {#other-support-9}

- マルチコア: 未対応

## トランスポーズ {#transpose}

入力テンソルをトランスポーズ

### 導入事例 {#inputs-13}

- X:T1
    - shape:\[n1,c1,h1,w1\]
        - See Attributes for detailed constraint rules
    - Quantization support
        - per-layer

### 出力 {#outputs-13}

- Y:T1,T2
    - shape:\[n2,c2,h2,w2\]
        - See Attributes for detailed constraint rules
    - Quantization support
        - per-layer

### 属性 {#attributes-8}

- パーマの軸線順:パーマパラメータの制限は次のとおりです。(p=268435456、q=65536)
    - perm=\[0,1,2,3\]
        - No limitation
    - perm=\[0,1,3,2\]
        - T1:h1%16=0,h1w1&lt;16p,h1w1&lt;2q
        - T2:h1%8=0,h1w1&lt;8p,h1w1&lt;2q
    - perm=\[0,2,3,1\]
        - T1:c1&lt;8192,h1w1%8=0,w1c1&lt;p\*16
        - T2:c1&lt;8192,h1w1%8=0,w1c1&lt;p\*8
    - perm=\[0,2,1,3\]
        - T1:h1%16=0,h1w1&lt;16p,h1w1&lt;2q,c1\*w1&lt;p
        - T2:h1%8=0,h1w1&lt;8p,h1w1&lt;2q,c1\*w1&lt;p
    - perm=\[0,3,1,2\]
        - T1,T2:h1w1&lt;p,w1&lt;8192,h1c1&lt;p
    - perm=\[0,3,2,1\]
        - T1:h1%16=0,h1w1&lt;16p,h1w1&lt;2q,c1&lt;p\*16
        - T2:h1%8=0,h1w1&lt;8p,h1w1&lt;2q,c1&lt;p\*8
    - perm=\[1,0,2,3\]
        - T1:h1w1&lt;16p,n1&lt;8192,h1\*w1&lt;p
        - T2:h1w1&lt;8p,n1&lt;8192,h1\*w1&lt;p
    - perm=\[1,0,3,2\]
        - T1:h1%16=0,c1h1w1&lt;16p,h1w1&lt;2\*q
        - T2:h1%8=0,c1h1w1&lt;8p,h1w1&lt;2\*q
    - perm=\[1,2,0,3\]
        - T1:n1w1&lt;p16,c1h1w1&lt;p,w1%16=0
        - T2:n1w1&lt;p8,c1h1w1p,w1%8=0
    - perm=\[1,2,3,0\]
        - T1:h1w1&lt;p,n1&lt;p16,c1h1w1&lt;p16,n1w1&lt;p\*16
        - T2:h1w1&lt;p,n1&lt;p8,c1h1w1&lt;p8,n1w1&lt;p\*8
    - perm=\[1,3,0,2\]
        - T1:c1w1&lt;8192,n1h1&lt;p,w1%16=0
        - T2:c1w1&lt;8192,n1h1&lt;p,w1%8=0
    - perm=\[1,3,2,0\]
        - T1:c1h1w1&lt;p,n1\*h1&lt;p,w1&lt;8192,w1%16=0
        - T2:c1h1w1&lt;p,n1\*h1&lt;p,w1&lt;8192,w1%8=0
    - perm=\[2,1,0,3\]
        - T1,T2:c1&lt;8192,c1h1w1&lt;p,n1\*w1&lt;p
    - perm=\[2,1,3,0\]
        - T1:c1h1w1&lt;p,n1w1&lt;p16,c1&lt;8192,n1\*w1%4=0
        - T2:c1h1w1&lt;p,n1w1&lt;p8,c1&lt;8192,n1\*w1%4=0
    - perm=\[2,0,3,1\]
        - T1,T2:c1&lt;8192,c1h1w1&lt;p
    - perm=\[2,0,1,3\]
        - T1:n1c1h1w1&lt;p,h1w1%16=0
        - T2:n1c1h1w1&lt;p,h1w1%8=0
    - perm=\[2,3,1,0\]
        - T1:c1h1w1&lt;p,n1c1&lt;p,h1w1&lt;8192,h1\*w1%16=0
        - T2:c1h1w1&lt;p,n1c1&lt;p,h1w1&lt;8192,h1\*w1%8=0
    - perm=\[2,3,0,1\]
        - T1,T2:h1w1&lt;8192,n1c1&lt;p
    - perm=\[3,0,2,1\]
        - T1:h1w1&lt;p,n1c1&lt;8192,c1h1&lt;p,n1w1&lt;8192,n1\*w1%16=0
        - T2:h1w1&lt;p,n1c1&lt;8192,c1h1&lt;p,n1w1&lt;8192,n1\*w1%8=0
    - perm=\[3,0,1,2\]
        - T1:h1w1&lt;p,n1c1&lt;8192,c1h1&lt;p,n1w1&lt;8192,n1h1w1%16=0
        - T2:h1w1&lt;p,n1c1&lt;8192,c1h1&lt;p,n1w1&lt;8192,n1h1w1%8=0
    - perm=\[3,2,0,1\]
        - T1,T2:h1w1&lt;p,n1c1&lt;8192,n1c1w1&lt;p
    - perm=\[3,2,1,0\]
        - T1:c1h1w1&lt;p,h1w1&lt;8192,2h1w1&lt;q,n1c1&lt;p\*16,h1%16=0
        - T2:c1h1w1&lt;p,h1w1&lt;8192,2h1w1&lt;q,n1c1&lt;p\*8,h1%8=0
    - perm=\[3,1,0,2\]
        - T1,T2:h1w1&lt;p,c1w1&lt;8192,n1\*h1&lt;p
    - perm=\[3,1,2,0\]
        - T1,T2:h1w1&lt;p,n1c1&lt;8192,n1h1&lt;p,n1c1\*w1&lt;p

### データ型制約 {#data-type-constraints-13}

- T1:int8(センサー)
- T2:int16(センサー)、float16(センサー)

### その他のサポート {#other-support-10}

- マルチコア:未対応
{% endraw %}
