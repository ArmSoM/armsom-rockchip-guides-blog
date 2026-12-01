---
title: RKNN2 V2.5.0 · RV1103B/RV1106B:再現在のネットワーク、算術およびプール
description: RKNN2 V2.5.0 · RV1103B/RV1106B:再現在のネットワーク、算術およびプール ·完全なオペレータ変数およびV2.5.0の源からの制約。
excerpt: RKNN2 V2.5.0 · RV1103B/RV1106B:再現在のネットワーク、算術およびプール ·完全なオペレータ変数およびV2.5.0の源からの制約。
translation_key: rknn-v250-operators-rv1103b-rv1106b-recurrent-pooling
slug: rknn-v250-operators-rv1103b-rv1106b-recurrent-pooling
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
- RV1103B/RV1106B
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

このRKNN2 V2.5.0プラットフォームリファレンスは、ArmSoM開発者がモデルを選択および適応するのに役立ちます。 すべてのArmSoMボードでのサポートを確立しません。ボードSOC、実際のツールキット2、ランタイム、NPUドライバ、BSPバージョンを確認します。 ソースは、ユニバーサルLinuxカーネルバージョンを指すものではありません。 ArmSoM ハードウェア検証は行いません。

出典:中国と英語のRKNN2サポートオペレータとコントレイント参照V2.5.0、374および384ページそれぞれ。 中国語は中国語版に続いています。英語、ロシア語、ドイツ語は英語版に従います。 プラットフォームの制約は分離されず、 英語PDF自体には中国語I/O図と出力テーブルが含まれており、その実証は編集可能なローカライズされたテーブルで保持されます。 ConvTranpose や元の LSTM/GRU などのソースのスペルが保存されます。これらの式は SDK 実装に修正されません。

ソースページ:CN 324-331;EN 334–341。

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

[RKNN2 V2.5.0・RK3576/RV1126B:活性化、正規化、拡張機能](/ja/articles/rknn-v250-operators-rk3576-rv1126b-activations-extensions/)

[RKNN2 V2.5.0・RK2118:基本と進化](/ja/articles/rknn-v250-operators-rk2118-convolution/)

[RKNN2 V2.5.0・RK2118:再発ネットワーク、算術およびプール](/ja/articles/rknn-v250-operators-rk2118-recurrent-pooling/)

[RKNN2 V2.5.0・RK2118:形状、スライシング、トランスポーズ](/ja/articles/rknn-v250-operators-rk2118-shape-indexing/)

[RKNN2 V2.5.0・RK2118:アクティベーション、正規化、拡張機能](/ja/articles/rknn-v250-operators-rk2118-activations-extensions/)

[RKNN2 V2.5.0・RV1103B/RV1106B:基本と進化](/ja/articles/rknn-v250-operators-rv1103b-rv1106b-convolution/)

**RKNN2 V2.5.0 · RV1103B/RV1106B:再流ネットワーク、算術およびプール**

[RKNN2 V2.5.0・RV1103B/RV1106B:形状、スライシング、トランスポーズ](/ja/articles/rknn-v250-operators-rv1103b-rv1106b-shape-indexing/)

[RKNN2 V2.5.0・RV1103B/RV1106B:活性化、正規化、拡張機能](/ja/articles/rknn-v250-operators-rv1103b-rv1106b-activations-extensions/)

[RKNN2 V2.5.0・CPU オペレータサポートと制約](/ja/articles/rknn-v250-operators-cpu/)

[RKNN2 V2.5.0・GPU オペレータサポートと制約](/ja/articles/rknn-v250-operators-gpu/)

[RKNN2 V2.5.0・モデルI/O、アライメント、コンボリューション制限](/ja/articles/rknn-v250-operators-model-io/)

</details>

{% raw %}

## ダイバーシティ {#div}

多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ分割(C=A/B)を実行

### 導入事例 {#inputs}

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

### 出力 {#outputs}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints}

- T1:float16(センサー)
- T2:float(constTensor)

## 拡大する {#expand}

特定の形状や放送ルールに応じて入力テンソルをブロードキャストします。 放送ルールはnumpy.array(入力)\* numpy.ones(形状):寸法は右揃えです。2つの対応する寸法は同じ値、または1つが同じ値でなければなりません

### 導入事例 {#inputs-1}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
- 形状:T2
    - shape:\[batch,channel,height,width\]

### 出力 {#outputs-1}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-1}

- T1:int8(センサー)
- T2:int64(センサー)

放送制約

- \[b,c,1,w\]-&gt;\[b,c,h,w\],h∈\[1,8192\]
- \[b,1,1,w\]-&gt;\[b,c,h,w\],h∈\[1,8192\]
- \[b,c,h,1\]-&gt;\[b,c,h,w\],w ∈\[1,8192\]
- \[b,1,h,1\]-&gt;\[b,c,h,w\],w ∈\[1,8192\]
- \[b,c,1,1\]-&gt;\[b,c,h,w\],h∈\[1,8192\],w ∈\[1,8192\]

## マックス {#max}

入力テンソルの要素単位の最大値を計算します。

### 導入事例 {#inputs-2}

- A:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
        - Broadcasting constraints are the same as the Expand operator
- B:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - Supports broadcasting along arbitrary dimensions
        - Broadcasting constraints are the same as the Expand operator

### 出力 {#outputs-2}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer/per-channel

### データ型制約 {#data-type-constraints-2}

- T1:int8(センサー)

### その他のサポート {#other-support}

- マルチコア:未対応

## マル {#mul}

複数の方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ乗算(C=A\*B)を実行します

### 導入事例 {#inputs-3}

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

### 出力 {#outputs-3}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-3}

- T1:int8(センサー)
- T2:float(constTensor)

## マルレル {#mulrelu}

溶融焼結、C=Relu(A\*B)

### 導入事例 {#inputs-4}

- 同じようにMul

### 出力 {#outputs-4}

- 同じようにMul

### その他のサポート {#other-support-1}

- 多中心: 支えられる

## パッド {#pad}

それぞれの軸、モード(モード)、定数値(constant\_value)の開始と終了のパディング値を含む、データを含むテンソル(データ)を、パッドを入れられたテンソル(出力)を生成し、

### 導入事例 {#inputs-5}

- データ:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
- パッド:T2
    - shape : \[batch\_begin, channel\_begin, height\_begin, width\_begin, batch\_end, channel\_end,height\_end,width\_end\]
- 定数\_value(オプション):T3
    - shape:\[1\]
    - Quantization support
        - per-layer

### 出力 {#outputs-5}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-4}

- T1:int8(センサー)
- T2:int64(センサー)
- T3:float(スカラー)、int8(スカラー)、float16(スカラー)

### 属性 {#attributes}

- モード: 文字列 (デフォルト値定数)
    - Supported modes: constant, reflect
        - constantNo limitation
        - reflectchannel∈(0,8192\],height∈(0,8192\],width∈(0,8176\]

### その他のサポート {#other-support-2}

- マルチコア:未対応

## マックスプール {#maxpool}

MaxPool は入力テンソル X を消費し、カーネルのサイズ、ストライトサイズ、パディング長さに応じてテンソルに最大プールを適用します。 マックス・プールは、カーネルのサイズに応じて入力テンソルのサブセットのすべての値で最大を計算し、データを出力テンソルYにダウンサンプリングして、さらなる処理を行います。 出力空間形状の計算は、明示的なパディング(パッド使用時)か自動パディング(オート\_pad使用時)が使用されるかによって異なります。 明示的なパディングのみが使用されます

### 導入事例 {#inputs-6}

- 入力:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
        - height∈(0,7\]
        - width∈(0,7\]

### 出力 {#outputs-6}

- 出力:T1
    - shape:\[batch,channel,height,width\]

### 属性 {#attributes-1}

- カーネル\_shape:int64(kernel\_h,kernel\_w)
    - kernel\_h∈(0,7\]
    - kernel\_w∈(0,7\]
- auto\_pad:string の
    - Padding mode: only NOTSET is supported
- ceil\_mode:int64 の使い方
    - Whether to use ceil or floor to compute the output shape: not supported
- ストライド:int64(strides\_h,strides\_w)
    - strides\_h∈(0,8\]
    - strides\_w∈(0,8\]
- count\_include\_pad:int64\[\] の指定は行いません。
    - count\_include\_pad, whether to include pad values in computation: 1
- パッド:int64(パッド\_top、パッド\_left、パッド\_bottom、パッド\_right)
    - pad\_top∈\[0,7\]
    - pad\_left∈\[0,7\]
    - pad\_bottom∈\[0,7\]
    - pad\_right∈\[0,7\]

### データ型制約 {#data-type-constraints-5}

- T1:int8(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)

## グローバルマックスプール {#globalmaxpool}

GlobalMaxPool は入力テンソル X を消費し、同じチャネルの値を上回る最大プールを適用します。 これは、入力の空間次元に等しいカーネル\_shape と MaxPool に等しいです。

### 導入事例 {#inputs-7}

- 入力:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
        - height∈(0,7\]
        - width∈(0,7\]

### 出力 {#outputs-7}

- 出力:T1
    - shape:\[batch,channel,height,width\]

### 属性 {#attributes-2}

- カーネル\_shape:int64(kernel\_h,kernel\_w)
    - kernel\_h∈(0,7\]
    - kernel\_w∈(0,7\]
- auto\_pad:string の
    - Padding mode: only NOTSET is supported
- ceil\_mode:int64 の使い方
    - Whether to use ceil or floor to compute the output shape: not supported
- ストライド:int64(strides\_h,strides\_w)
    - strides\_h∈(0,8\]
    - strides\_w∈(0,8\]
- count\_include\_pad:int64\[\] の指定は行いません。
    - count\_include\_pad, whether to include pad values in computation: 1
- パッド:int64(パッド\_top、パッド\_left、パッド\_bottom、パッド\_right)
    - pad\_top∈\[0,7\]
    - pad\_left∈\[0,7\]
    - pad\_bottom∈\[0,7\]
    - pad\_right∈\[0,7\]

### データ型制約 {#data-type-constraints-6}

- T1:int8(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)

## 平均プール {#averagepool}

- 対応していない(ツール側でのコンボリューション実装に転換)

## GlobalAveragePool(グローバルアヴァージプール) {#globalaveragepool}

- 対応していない(ツール側でのコンボリューション実装に転換)
{% endraw %}
