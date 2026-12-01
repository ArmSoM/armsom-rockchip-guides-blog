---
title: RKNN2 V2.5.0 · RK3576/RV1126B:再現在のネットワーク、算術およびプール
description: RKNN2 V2.5.0 · RK3576/RV1126B:再現在のネットワーク、算術およびプール ·完全なオペレータ変数およびV2.5.0の源からの制約。
excerpt: RKNN2 V2.5.0 · RK3576/RV1126B:再現在のネットワーク、算術およびプール ·完全なオペレータ変数およびV2.5.0の源からの制約。
translation_key: rknn-v250-operators-rk3576-rv1126b-recurrent-pooling
slug: rknn-v250-operators-rk3576-rv1126b-recurrent-pooling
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

ソースページ:CN 230-250;EN 237-258。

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

**RKNN2 V2.5.0 · RK3576/RV1126B:再流ネットワーク、算術およびプール**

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

## ダイバーシティ {#div}

多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ分割(C=A/B)を実行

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

- T1:float16(センサー)
- T2:float(constTensor)

### その他のサポート {#other-support}

- マルチコア: 未対応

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

- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)

放送制約

- \[b,c,1,w\]-&gt;\[b,c,h,w\],h∈\[1,8192\]
- \[b,1,1,w\]-&gt;\[b,c,h,w\],h∈\[1,8192\]
- \[b,c,h,1\]-&gt;\[b,c,h,w\],w ∈\[1,8192\]
- \[b,1,h,1\]-&gt;\[b,c,h,w\],w ∈\[1,8192\]
- \[b,c,1,1\]-&gt;\[b,c,h,w\],h∈\[1,8192\],w ∈\[1,8192\]

### その他のサポート {#other-support-1}

- マルチコア: 未対応

## GRU {#gru}

ゲートリカレントユニット(GRU) GRUエクステンションとバリアントはexGRU演算子にちなんで名付けられます。 パラメータ項目は、exGRU専用のパラメーターです。 計算式は以下の通りです。 

```text
Equations(Default:f=Sigmoid,g=Tanh):
r_t = f(x_t · W_r + h_{t−1} · R_r + Wb_r + Rb_r)
z_t = f(x_t · W_z + h_{t−1} · R_z + Wb_z + Rb_z)
h_t = g(x_t · W_h + (r_t ⊙ h_{t−1}) · R_h + Rb_h + Wb_h), (WRB=0)
h_t = g(x_t · W_h + r_t ⊙ (h_{t−1} · R_h + Rb_h)) + Wb_h, (WRB=1)
H_t = (1 − z_t) ⊙ h_t + z_t ⊙ h_{t−1}
```

### 導入事例 {#inputs-2}

- X:T1
    - shape:\[seq\_length,batch\_size,input\_size\]
        - seqlength∈(0,8192\]
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - inputsize∈(0,8192\]
    - Quantization support
        - per-layer
- W:T1
    - shape:\[num\_directions,4\*hidden\_size,input\_size\]
        - inputsize∈(0,8192\]
        - hiddensize∈(0,8192\]
        - numdirections:1or2
    - Quantization support
        - per-layer
        - per-channel
- R:T1
    - shape:\[num\_directions,4\*hidden\_size,hidden\_size\]
        - hiddensize∈(0,8192\]
        - numdirections:1or2
    - Quantization support
        - per-layer
        - per-channel
- B:T2
    - shape:\[num\_directions,8\*hidden\_size\]
        - hiddensize∈(0,8192\]
        - numdirections:1or2
    - Quantization support
        - per-layer
        - per-channel
- シーケンス\_lens:T3(オプション)
    - shape:\[batch\_size\]
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
- 初期\_h:T1(オプション)
    - shape:\[num\_directions,batch\_size,hidden\_size\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer

### 出力 {#outputs-2}

- Y:T1
    - shape:\[seq\_length,num\_directions,batch\_size,hidden\_size\]
        - seqlength∈(0,8192\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer
- Y\_h:T1(オプション)
    - shape:\[num\_directions,batch\_size,hidden\_size\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer

### 属性 {#attributes}

- 線形\_before\_reset:int
    - The selection of the LBR variant: 1(T) or 0(F)
- 方向(外部):ひも
    - Specifies the computation direction of the GRU
    - forward: specifies the computation direction of the GRU as forward
    - reverse: specifies the computation direction of the GRU as reverse
    - bidirectional: specifies the computation direction of the GRU as bidirectional
- シーケンス\_size(外部):int
    - The seqsize of the GRU input, no limitation, 4-alignment recommended
- hidden\_size(外部):int
    - The hiddensize in the GRU cell, no limitation, 8-alignment recommended
- 入出力(外部):int
    - Specifies the layout consistent with the meaning of the corresponding input shape
    - Requires filling in the specified layout, and also requires filling in the batch\_size, sequence\_size, hidden\_size。
    - snc: specifies the input shape corresponding to the layout as \[seqs,batches,input\_size\]
    - (sn)c: specifies the input shape corresponding to the layout as \[seqs\*batches,input\_size,1,1\]
- output\_layout(外部):int
    - Specifies the layout consistent with the meaning of the corresponding output shape
    - Requires filling in the specified layout, and also requires filling in the batch\_size, sequence\_size, hidden\_size、directions。
    - sbnc: specifies the output shape corresponding to the layout as \[seqs,directions,batches,hidden\_size\]
    - (sn)c: specifies the output shape corresponding to the layout as \[seqsbatches,directionsinput\_size,1,1\]

### データ型制約 {#data-type-constraints-2}

- T1:float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)

### その他のサポート {#other-support-2}

- マルチコア:未対応

## ガザー {#gather}

インデックスに従って入力Xの指定された軸次元の集合を収集し、それらを一緒に連結します。

### 導入事例 {#inputs-3}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
- インデックス:T2
    - The indices of the elements to gather, rank = 1

### 出力 {#outputs-3}

- Y:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-3}

- T1:int8(センサー)、float16(センサー)
- T2:int(センサー)

### 属性 {#attributes-1}

- 軸線:int(センサー)
    - axis∈{0,1,2,3}
    - Specifies the dimension from which Indices obtains the input

### その他のサポート {#other-support-3}

- マルチコア:未対応

## ハードウェア {#hardmax}

このOPは、onnxのHardmax-13を参照して実装した、与えられた入力のhardmaxの活性化機能を計算します

```text
Hardmax(input, axis) = 1 if i = argmax(input, axis); 0 otherwise
```

### 導入事例 {#inputs-4}

- 入力:T
    - shape:\[batch,channel,height,width\]
        - When axis=1, height∗width∈\[1,16384);
        - When axis=3/-1, channel∗height∈\[1,16384), and subject to the transpose specification constraints

### 出力 {#outputs-4}

- 出力:T
    - shape:\[batch,channel,height,width\]

### データ型制約 {#data-type-constraints-4}

- T:int8(センサー)、float16(センサー)

### 属性 {#attributes-2}

- 軸線:int
    - The axis for hardmax: axis∈{−1,1,3}, i.e., channel and width directions

## LSTM {#lstm}

長期短期記憶(LSTM) LSTM 拡張とバリアントは、exLSTM 演算子にちなんで名付けられます。 パラメータ項目は、exLSTM専用のパラメーターです。 計算式は以下の通りです。 

```text
Equations(Default:f=Sigmoid,g=Tanh,h=Tanh):
i_t = f(x_t · W_i + h_{t−1} · R_i + Wb_i + Rb_i)
f_t = f(x_t · W_f + h_{t−1} · R_f + Wb_f + Rb_f)
c_t = f(x_t · W_c + h_{t−1} · R_c + Wb_c + Rb_c)
o_t = f(x_t · W_o + h_{t−1} · R_o + Wb_o + Rb_o)
C_t = f_t ⊙ C_{t−1} + i_t ⊙ c_t
h_t = o_t ⊙ h(C_t)
```

### 導入事例 {#inputs-5}

- X:T1
    - shape:\[seq\_length,batch\_size,input\_size\]
        - seqlength∈(0,8192\]
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - inputsize∈(0,8192\]
    - Quantization support
        - per-layer
- W:T1
    - shape:\[num\_directions,4\*hidden\_size,input\_size\]
        - inputsize∈(0,8192\]
        - hiddensize∈(0,8192\]
        - numdirections:1or2
    - Quantization support
        - per-layer
        - per-channel
- R:T1
    - shape:\[num\_directions,4\*hidden\_size,hidden\_size\]
        - hiddensize∈(0,8192\]
        - numdirections:1or2
    - Quantization support
        - per-layer
        - per-channel
- B:T2,T3
    - shape:\[num\_directions,8\*hidden\_size\]
        - hiddensize∈(0,8192\]
        - numdirections:1or2
    - Quantization support
        - per-layer
        - per-channel
- 順序\_lens:T4、T5 (任意)
    - shape:\[batch\_size\]
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
- 初期\_h:T1(オプション)
    - shape:\[num\_directions,batch\_size,hidden\_size\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer
- 初期\_c:T1(オプション)
    - shape:\[num\_directions,batch\_size,hidden\_size\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer

### 出力 {#outputs-5}

- Y:T1
    - shape:\[seq\_length,num\_directions,batch\_size,hidden\_size\]
        - seqlength∈(0,8192\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer
- Y\_h:T1(オプション)
    - shape:\[num\_directions,batch\_size,hidden\_size\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer
- Y\_c:T1(オプション)
    - shape:\[num\_directions,batch\_size,hidden\_size\]
        - numdirections:1or2
        - batchsize∈(0,8192\], when greater than 1, only multiples of 4 are supported
        - hiddensize∈(0,8192\]
    - Quantization support
        - per-layer

### 属性 {#attributes-3}

- 方向(外部):ひも
    - Specifies the computation direction of the LSTM
    - forward: specifies the computation direction of the LSTM as forward
    - reverse: specifies the computation direction of the LSTM as reverse
    - bidirectional: specifies the computation direction of the LSTM as bidirectional
- シーケンス\_size(外部):int
    - The seqsize of the LSTM input, no limitation, 4-alignment recommended
- hidden\_size(外部):int
    - The hiddensize in the LSTM cell, no limitation, 8-alignment recommended
- proj\_size(外部):int
    - The proj\_size for projection, projsize∈\[0,hiddensize\]
    - Currently limited to 0, i.e. projection is not yet supported
- 入出力\_forget(外部):int
    - cifgvariant selection: 1(T) or 0(F), currently limited to 0, i.e. not yet supported
- has\_projection(外部):int
    - projection variant: 1(T) or 0(F), currently limited to 0, i.e. not yet supported
- 入出力(外部):int
    - Specifies the layout consistent with the meaning of the corresponding input shape
    - Requires filling in the specified layout, and also requires filling in the batch\_size, sequence\_size, hidden\_size。
    - snc: specifies the input shape corresponding to the layout as \[seqs,batches,input\_size\]
    - (sn)c: specifies the input shape corresponding to the layout as \[seqs\*batches,input\_size,1,1\]
- output\_layout(外部):int
    - Specifies the layout consistent with the meaning of the corresponding output shape
    - Requires filling in the specified layout, and also requires filling in the batch\_size, sequence\_size, hidden\_size、directions。
    - sbnc: specifies the output shape corresponding to the layout as \[seqs,directions,batches,hidden\_size\]
    - (sn)c: specifies the output shape corresponding to the layout as \[seqsbatches,directionsinput\_size,1,1\]

### データ型制約 {#data-type-constraints-5}

- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:int32(センサー)
- T4:float(スカラー)
- T5:int(スカラー)

### その他のサポート {#other-support-4}

- マルチコア:未対応

## マックス {#max}

入力テンソルの要素単位の最大値を計算します。

### 導入事例 {#inputs-6}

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

### 出力 {#outputs-6}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer/per-channel

### データ型制約 {#data-type-constraints-6}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-5}

- マルチコア:未対応

## グレーター {#greater}

入力テンソルAとBの大きな結果を計算します

### 導入事例 {#inputs-7}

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

### 出力 {#outputs-7}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer/per-channel

### データ型制約 {#data-type-constraints-7}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-6}

- マルチコア:未対応

## 分 {#min}

入力テンソルの要素単位の最小値を計算します。

### 導入事例 {#inputs-8}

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

### 出力 {#outputs-8}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer/per-channel

### データ型制約 {#data-type-constraints-8}

- T1:int8(センサー)、float16(センサー)

### その他のサポート {#other-support-7}

- マルチコア:未対応

## マル {#mul}

複数の方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ乗算(C=A\*B)を実行します

### 導入事例 {#inputs-9}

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

### 出力 {#outputs-9}

- C:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-9}

- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)

### その他のサポート {#other-support-8}

- マルチコア: RK3576 対応 / RV1126B 対応

## マルレル {#mulrelu}

溶融焼結、C=Relu(A\*B)

### 導入事例 {#inputs-10}

- 同じようにMul

### 出力 {#outputs-10}

- 同じようにMul

### その他のサポート {#other-support-9}

- マルチコア: RK3576 対応 / RV1126B 対応

## パッド {#pad}

それぞれの軸、モード(モード)、定数値(constant\_value)の開始と終了のパディング値を含む、データを含むテンソル(データ)を、パッドを入れられたテンソル(出力)を生成し、

### 導入事例 {#inputs-11}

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

### 出力 {#outputs-11}

- 出力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-10}

- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)
- T3:float(スカラー)、int8(スカラー)、float16(スカラー)

### 属性 {#attributes-4}

- モード: 文字列 (デフォルト値定数)
    - Supported modes: constant, reflect
        - constantNo limitation
        - reflectchannel∈(0,8192\],height∈(0,8192\],width∈(0,8176\]

### その他のサポート {#other-support-10}

- マルチコア:未対応

## マックスプール {#maxpool}

MaxPool は入力テンソル X を消費し、カーネルのサイズ、ストライトサイズ、パディング長さに応じてテンソルに最大プールを適用します。 マックス・プールは、カーネルのサイズに応じて入力テンソルのサブセットのすべての値で最大を計算し、データを出力テンソルYにダウンサンプリングして、さらなる処理を行います。 出力空間形状の計算は、明示的なパディング(パッド使用時)か自動パディング(オート\_pad使用時)が使用されるかによって異なります。 明示的なパディングのみが使用されます

### 導入事例 {#inputs-12}

- 入力:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
        - height∈(0,8192\]
        - width∈(0,8192\]

### 出力 {#outputs-12}

- 出力:T1
    - shape:\[batch,channel,height,width\]

### 属性 {#attributes-5}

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
- ストレージ\_order:int64\[\]
    - The preferred storage mode: 0

### データ型制約 {#data-type-constraints-11}

- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)

## グローバルマックスプール {#globalmaxpool}

GlobalMaxPool は入力テンソル X を消費し、同じチャネルの値を上回る最大プールを適用します。 これは、入力の空間次元に等しいカーネル\_shape と MaxPool に等しいです。

### 導入事例 {#inputs-13}

- 入力:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
        - height∈(0,8192\]
        - width∈(0,8192\]

### 出力 {#outputs-13}

- 出力:T1
    - shape:\[batch,channel,height,width\]

### 属性 {#attributes-6}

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

### データ型制約 {#data-type-constraints-12}

- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)

## 平均プール {#averagepool}

平均プールは入力テンソルXを消費し、カーネルサイズ、ストライトサイズ、およびパディング長さに応じてテンソルに平均プールを適用します。 平均プールは、カーネルサイズに応じて入力テンソルのサブセットのすべての値の平均値よりも平均を計算し、データを出力テンソルYにダウンサンプリングして、さらなる処理を行います。 出力空間形状の計算は、明示的なパディング(パッド使用時)か自動パディング(オート\_pad使用時)が使用されるかによって異なります。 明示的なパディングのみが使用されます

### 導入事例 {#inputs-14}

- 入力:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
        - height∈(0,8192\]
        - width∈(0,8192\]

### 出力 {#outputs-14}

- 出力:T1
    - shape:\[batch,channel,height,width\]

### 属性 {#attributes-7}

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

### データ型制約 {#data-type-constraints-13}

- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)

## GlobalAveragePool(グローバルアヴァージプール) {#globalaveragepool}

GlobalAveragePool は入力テンソル X を消費し、同じチャネルの値を平均プールします。 これは、入力テンソルの空間寸法に等しいカーネル\_shapeとAveragePoolと等しいです。

### 導入事例 {#inputs-15}

- 入力:T1
    - shape:\[batch,channel,height,width\]
        - channel∈(0,8192\]
        - height∈(1,7\]
        - width∈(1,7\]

### 出力 {#outputs-15}

- 出力:T1
    - shape:\[batch,channel,height,width\]

### 属性 {#attributes-8}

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

### データ型制約 {#data-type-constraints-14}

- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)

## プッフ {#pow}

Z = X^Y の応答操作、入力データ(センサー)および指数関数をとり、1 つの出力データ(センサー)を作り出します

### 導入事例 {#inputs-16}

- X:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
- Y:T2
    - shape:\[1\]
        - Currently only 0, 1, 2, 3, 0.5, -0.5 are supported

### 出力 {#outputs-16}

- Z:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-15}

- T1:int8(センサー)、float16(センサー)
- T2:int8(センサー)、int32(センサー)、int64(センサー)、float16(センサー)、float(センサー)

### その他のサポート {#other-support-11}

- マルチコア:未対応

## リデュースマックス {#reducemax}

入力テンソルのチャネル方向に沿って最大値を取得する

### 導入事例 {#inputs-17}

- 入力:T1
    - shape:\[batch,channel,height,width\]
    - Quantization support
        - per-layer
    - Broadcasting support
        - None

### 出力 {#outputs-17}

- 出力:T1
    - shape:\[batch,1,height,width\]
    - Quantization support
        - per-layer

### データ型制約 {#data-type-constraints-16}

- T1:float16(センサー)

### その他のサポート {#other-support-12}

- マルチコア:未対応
{% endraw %}
