---
title: 'RKNN Compiler V2.3.2 完全なオペレータ指定: 七 NPU のプラットホームのグループ、CPU および I/O の限界'
description: プラットフォーム固有のオペレータ、データタイプ、量子化、放送、属性、式およびゼロコピーアライメントのマトリックス。ArmSoMアダプテーションで開示されたソースの曖昧性。
translation_key: 095-rockchip-rknn-compiler-operators
slug: 095-rockchip-rknn-compiler-operators
lang: ja
date: '2026-10-22'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- Sige3
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- ArmSoM
- Rockchip
- RKNN
- NPU
- RK3588
- RK3576
excerpt: プラットフォーム固有のオペレータ、データタイプ、量子化、放送、属性、式およびゼロコピーアライメントのマトリックス。ArmSoMアダプテーションで開示されたソースの曖昧性。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RKNN Compiler V2.3.2 完全なオペレータ指定: 七 NPU のプラットホームのグループ、CPU および I/O の限界

この完全な技術参照はRK-YH-YF-418/V2.3.2に続きます。 それは7つのNPUのプラットホームのグループをカバーします:RK3566/RK3568、RK3588、RK3562、RV1103/RV1106、RK3576/RV1126B、RK2118およびRV1103B/RV1106B、プラスCPUオペレータおよびモデルI/Oの制限。 中国語と英語のディレクトリのPDFは、343ページと同一のSHA-256ハッシュを持っています。実際のテキストは中国語で、別々の英語元のものではありません。 英語、ロシア語、ドイツ語は中国語のソースを完全に翻訳します。 中国語のオリジナル図を4つすべて再使用。英語図では表示されません。 これはArmSoMプラットフォームの適応リファレンスのみです。ボードSOC、RKNN-Toolkit2/Compiler/Runtimeバージョン、SDK/BSP、カーネルドライバ、量子化、モデル、コピーゼロインターフェイスを確認します。 ソースは、すべての演算子に対して1つのカーネルバージョンを記述せず、ArmSoMボード上のすべてのサポートを証明しません。 機種の実行、性能測定、ハードウェア検証は行いません。

[ArmSoM Docs](https://docs.armsom.org/)・[RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)・[EDITORIAL-NOTES](/docs/rockchip-rknn-compiler-operators/EDITORIAL-NOTES.md)



<!-- PDF p.9 -->

## ソフトウェア変更履歴 {#software-change-history}



<!-- PDF p.9 -->

### 2.1 V2.3.2 {#21-v232}


- (1) RV1126B のドキュメントを追加しました。
- (2) RV1106B のドキュメントを追加しました。
- (3)すべてのプラットフォームでConvDilationパラメータの制限を更新
- (4) 更新されたリサイズ演算子の制限。


<!-- PDF p.9 -->

### 2.2 V2.3.0 {#22-v230}


- (1)RK3576/RK3588/RK3562/RK3568のexNorm平均&#95;varモードの文書を追加しました。
- (2) MAX/MIN OPsは、すべてのプラットフォームで放送をサポート
- (3) RK3576 Softmax の制限を変更しました。


<!-- PDF p.10 -->

### 2.3 V2.2.0 {#23-v220}


- (1) rk3568を除くすべてのプラットフォームでSoftmaxの制限を変更。ソフトマックスの分割を追加。
- (2) RK3576、RK3588、RK3562およびRK3568にRMSNASAMサポートを追加。


<!-- PDF p.10 -->

### 2.4 V2.1.0 {#24-v210}


- (1) RK2118 の文書を追加しました。
- (2) RV1103B の文書を追加しました。
- (3) プラットフォームの運用仕様を全機種で更新
- (4) Hardmax および ConvLut を含む RK3576 オペレータ指定を加えました。
- (5) RK2118 exConvStreamingサポート。
- (6) FlashAttentionV2の最適化サポートを追加 exSDPA にほんご RK3562/RK3576.


<!-- PDF p.10 -->

### 電圧: 2.5 V2.0.0-ベータ {#25-v200beta}


- (1) RK3576 の対応するオペレータ指定を加えました。
- (2)RK3588/RK3562/RK3576のexSDPAttentionおよびexMatMulのためのハードウェア サポート指定を加えました。
- (3) フロア、モッド、ギャザー要素、exMeanVarianceNormalization の CPU オペレータ サポートを追加しました。
- (4) RK2118 の対応するオペレータ指定を加えました。


<!-- PDF p.11 -->

## NPU オペレータ仕様 {#npu-operator-specifications}



<!-- PDF p.12 -->

### 3.1 RK3566/RK3568 {#31-rk3566rk3568}



<!-- PDF p.12 -->

#### 3.1.1 追加 {#311-add}



多方向性NumPyスタイルの放送をサポートする、要素的にバイナリー追加(C=A+B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)


<!-- PDF p.12 -->

#### 3.1.2 添加レル {#312-addrelu}



溶断添加と溶融計算、C=Relu(A+B)。



**入力**


- 同じように追加します。


**出力**


- 同じように追加します。


**その他サポート**


- 多芯連携:対応


<!-- PDF p.13 -->

#### 3.1.3 バッチノーマライズ {#313-batchnormalization}



https://arxiv.org/abs/1502.03167.で記述されているように入力のテンソルへのバッチ正規化をです



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- epsilon:float (デフォルト=1e‐5)
  - 分割を0で防止するために標準偏差で割った時に、実値が加算されます。
  - エスプレッソ(0,∞&#93;)
- モーメント:フロート
  - トレーニング中に使われる移動平均パラメータ。


<!-- PDF p.13 -->

#### 3.1.4 円錐形 {#314-concat}



軸に沿ってベクトルを1つのベクトルに連結します。軸以外のすべてのベクトル寸法は一致しなければなりません。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- axisint64の特長
  - 軸線{0,1,2,3}


<!-- PDF p.14 -->

#### 3.1.5 導入 {#315-convolution}



コンセプト



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1,31&#93;
  - ダイアレーション&#95;wの円錐&#91;1,31&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.15 -->

#### 3.1.6 奥行きの進化 {#316-depthwiseconvolution}



深さ方向分離可能な汚染



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,8]
```


- 


```text
kernel_w∈[1,8]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.16 -->

#### 3.1.7 回帰Relu {#317-convolutionrelu}



溶断コンボリューションとレル計算、出力=Relu(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.16 -->

#### 3.1.8 回帰クリップ {#318-convolutionclip}



溶断したコンボリューションおよびクリップ計算、Output=Clip(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.16 -->

#### 3.1.9 回帰PRelu/LeakyRelu {#319-convolutionpreluleakyrelu}



溶断したコンボリューションとPRelu/LeakyRelu計算、出力 = PRelu(Conv(Input)))または出力 =



LeakyRelu(Conv(Input)) の仕様



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.16 -->

#### 3.1.10 進化追加 {#3110-convolutionadd}



溶断したコンボリューションと計算、Output=Add(Conv(Input0)、Input1)を追加します。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.16 -->

#### 3.1.11 進化シグマイド {#3111-convolutionsigmoid}



溶断コンボリューションとシグマイド計算、出力=シグマイド(コンブ(入力))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.16 -->

#### 3.1.12 導入タン {#3112-convolutiontanh}



溶断したコンボリューションとタン計算、出力=タン(コンブ(インプット))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.17 -->

#### 3.1.13 進化Softplus {#3113-convolutionsoftplus}



溶断したコンボリューションとソフトプラス計算、Output=Softplus(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.17 -->

#### 3.1.14 進化ハードシグマイド {#3114-convolutionhardsigmoid}



溶断コンボリューションとハードシグマイド計算、出力=ハードシグマイド(コンブ(入力)))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.17 -->

#### 3.1.15 進化ハードスウェーデン {#3115-convolutionhardswish}



溶断したコンボリューションとハードスウィッシュ計算、Output=HardSwish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.17 -->

#### 3.1.16 のコンボリューション {#3116-convolutionelu}



溶断コンボリューションと溶融計算、出力=Elu(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.17 -->

#### 3.1.17 進化スウェーデン {#3117-convolutionswish}



溶断したコンボリューションとスウィッシュ計算、Output=Swish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.17 -->

#### 3.1.18 進化精神 {#3118-convolutionmish}



溶断したコンボリューションとミッシュ計算、Output=Mish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.17 -->

#### 3.1.19 進化追加Relu {#3119-convolutionaddrelu}



溶断したコンボリューション、追加および溶融計算、Output=Relu(Conv(Input0)、Input1)。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.18 -->

#### 3.1.20 円筒形 {#3120-convtranspose}



トランスポーズの関与



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. In addition, the first-layer input


幅は制約を受けている。モデル入力の指示を参照してください。



```text
- **量化支持**
  - per-layer
```


- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - stride&#95;hは1,2,4,8のみ対応しています。
  - stride&#95;wは1,2,4,8のみ対応しています。
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)。 パッドを設定する場合、次のサポートされていないことに注意してください。: カーネル&#95;h&#42;dilations&#95;h-dilations&#95;h‐pads&#95;top&lt;0; カーネル&#95;W&#42;dilations&#95;w‐dilations&#95;w-pad&#95;left&lt;0; stride&#95;H&#42; (高さ1-1) - パッド&#95;top+1&lt;output&#95;h; stride&#95;W&#42; (幅-1) - パッド&#95;left+1&lt;output&#95;w。
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
  - グループ: 1 だけサポートされます。num&#95;output は num&#95;input=num&#95;output だけなら、サポートされます。
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;
  - ダイアレーションが1,1と異なる場合、カーネル=(1,1)のみがサポートされています。


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.19 -->

#### 3.1.21 ConvTranposeRelu {#3121-convtranposerelu}



溶断コンボトランポーズとレル計算、出力=Relu(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.19 -->

#### 3.1.22 ConvTranposeClip(コンブ) {#3122-convtranposeclip}



溶断コンボトランポーズとクリップの計算、Output=Clip(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.19 -->

#### 3.1.23 ConvTranposePRelu/LeakyRelu {#3123-convtranposepreluleakyrelu}



溶融コンボトランポーズとPRelu/LeakyRelu計算、Output=PRelu(ConvTranpose(Input))またはOutput=



LeakyRelu(ConvTranpose(Input)) の使い方



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.19 -->

#### 3.1.24 ConvTranposeAdd の {#3124-convtranposeadd}



溶断コンボトランポーズと計算の追加、出力=追加(ConvTranpose(Input0)、入力1)。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.19 -->

#### 3.1.25 円錐形TranposeSigmoid {#3125-convtranposesigmoid}



溶断コンボトランポーズとシグマイド計算、出力=シグマイド(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.20 -->

#### 3.1.26 コーントランポーズタン {#3126-convtranposetanh}



溶融コンボトランポーズとタン計算、Output=タン(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.20 -->

#### 3.1.27 ConvTranposeSoftplus {#3127-convtranposesoftplus}



溶断コンボトランポーズとソフトプラス計算、Output=Softplus(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.20 -->

#### 3.1.28 円錐形TranposeHardSigmoid {#3128-convtranposehardsigmoid}



溶断コンボトランポーズとハードシグマイド計算、出力=ハードシグマイド(ConvTranpose(Input))。



<!-- PDF p.20 -->

#### 3.1.29 ConvTranposeHardSwish(コンブ) {#3129-convtranposehardswish}



溶断コンボトランポーズとハードスウィッシュ計算、Output=HardSwish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.20 -->

#### 3.1.30 ConvTranposeElu の使い方 {#3130-convtranposeelu}



溶断コンボトランポーズと溶融計算、出力=Elu(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.20 -->

#### 3.1.31 ConvTranposeSwish(コンブ・トランポーズ) {#3131-convtranposeswish}



溶断コンボトランポーズとスウィッシュ計算、Output=Swish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.20 -->

#### 3.1.32 ConvTranposeMish(コンブ・トランポス) {#3132-convtranposemish}



溶断コンボトランポーズとミッシュ計算、Output=Mish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.21 -->

#### 3.1.33 ダイバーシティ {#3133-div}



多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ分割(C=A/B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:float(constTensor)


<!-- PDF p.21 -->

#### 3.1.34 拡大 {#3134-expand}



numpy.array(input) に似ている、与えられた形状と放送ルールを使用して入力テンソルをブロードキャストします。 &#42;numpy.ones(shape): 寸法は右揃えです。 各対応する寸法のペアは等しくなければならないか、それらのいずれかでなければなりません。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 形状:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)


放送制約


- &#91;b,c,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,1,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,c,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,1,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,c,1,1&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;,w ∈&#91;1,8192&#93;


<!-- PDF p.22 -->

#### 3.1.35 グル {#3135-gru}



ゲートリカレントユニット(GRU)。 GRUエクステンションとバリアントはexGRUの名前で、マークされたパラメータ(外部)はexGRUに排他的です。 式は次のとおりです。



```text
f = Sigmoid; g = Tanh
r_t = f(x_t · W_r + h_{t-1} · R_r + Wb_r + Rb_r)
z_t = f(x_t · W_z + h_{t-1} · R_z + Wb_z + Rb_z)
h_t = g(x_t · W_h + (r_t ⊙ h_{t-1}) · R_h + Rb_h + Wb_h), (WRB = 0)
h_t = g(x_t · W_h + r_t ⊙ (h_{t-1} · R_h + Rb_h)) + Wb_h, (WRB = 1)
H_t = (1-z_t) ⊙ h_t + z_t ⊙ h_{t-1}
```



**入力**


- X:T1
  - 形状:&#91;seq&#95;length、batch&#95;size、input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
inputsize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- W:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、input&#95;size&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- R:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- B:T2
  - 形状:&#91;num&#95;directions、8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- シーケンス&#95;lens:T3 (任意)
  - 形状:&#91;batch&#95;size&#93;; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の複数のものでなければなりません。
    - 
- 初期&#95;h:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**出力**


- Y:T1
  - 形状:&#91;seq&#95;長さ、num&#95;方向、batch&#95;サイズ、hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;h:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**属性**


- リニア&#95;before&#95;reset:int
  - LBR の variant:1 (T)or0 (F) を選択します。
- 方向(外部):ひも
  - GRU処理方向を指定します。
  - 転送:GRUの処理
  - 逆:GRUの後方を処理します。
  - 二方向: 両方の方向で GRU を処理します。
- シーケンス&#95;size(外部):int
  - GRU入力の重なりを指定します。制限がない場合、4へのアライメントは推奨されます。
- hidden&#95;size(外部):int
  - GRUユニット内は非表示サイズ。制限なし、8へのアライメントが推奨されます。
- input&#95;layout (外部):int
  - 対応する入力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;sizeとhidend&#95;sizeは、このopの提供する必要があります。
  - snc: このレイアウトの入力形状は、&#91;seqs、batches、input&#95;size&#93;です。
  - (sn)c: このレイアウトの入力形状は、&#91;seqs&#42;batches、input&#95;size、1&#93;です。
- output&#95;layout (外部):int
  - 対応する出力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;size、hiden&#95;size、およびこのopの方向を渡す必要があります。
  - sbnc: このレイアウトの出力形状は、&#91;seqs、方向、バッチ、hidden&#95;size&#93;です。
  - (sn)c: このレイアウトの出力形状は、&#91;seqsbatches、directioninput&#95;size、1,1&#93;です。


**データ型制約**


- T1:float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.25 -->

#### 3.1.36 ギャザー {#3136-gather}



インデックスを使用して、指定された軸に沿って入力Xのエントリを選択し、それらを連結します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- インデックス:T2
  - 要素のインデックスを収集する; ランク = 1。


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int(センサー)


**属性**


- 軸線:int(センサー)
  - 軸線{0,1,2,3}
  - インデックスでアクセスした入力寸法を指定します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.25 -->

#### 3.1.37 LSTM の特長 {#3137-lstm}



長期短期記憶(LSTM) LSTM 拡張とバリアントは exLSTM という名前で、マークされているパラメータ(外部)は exLSTM に排他的です。 式は続きます:



```text
f = Sigmoid; g = Tanh; h = Tanh
i_t = f(x_t · W_i + h_{t-1} · R_i + Wb_i + Rb_i)
f_t = f(x_t · W_f + h_{t-1} · R_f + Wb_f + Rb_f)
c_t = f(x_t · W_c + h_{t-1} · R_c + Wb_c + Rb_c)
o_t = f(x_t · W_o + h_{t-1} · R_o + Wb_o + Rb_o)
C_t = f_t ⊙ C(t-1) + i_t ⊙ c_t
h_t = o_t ⊙ h(C_t)
```



**入力**


- X:T1
  - 形状:&#91;seq&#95;length、batch&#95;size、input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
inputsize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- W:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、input&#95;size&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- R:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- B:T2,T3
  - 形状:&#91;num&#95;directions、8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- シーケンス&#95;lens:T4、T5 (任意)
  - 形状:&#91;batch&#95;size&#93;; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の複数のものでなければなりません。
    - 
- 初期&#95;h:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- 初期&#95;c:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**出力**


- Y:T1
  - 形状:&#91;seq&#95;長さ、num&#95;方向、batch&#95;サイズ、hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;h:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;c:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**属性**


- 方向(外部):ひも
  - LSTM 処理方向を指定します。
  - 転送:LSTM の処理を転送します。
  - 逆:LSTM を後方に処理します。
  - 二方向: LSTM を両方の方向で処理します。
- シーケンス&#95;size(外部):int
  - LSTM入力のスパンサイズを指定します。制限なしですが、4へのアライメントは推奨されます。
- hidden&#95;size(外部):int
  - LSTMユニット内のサイズは、制限なしですが、8へのアライメントは推奨されます。
- proj&#95;size(外部):int
  - proj&#95;size 投影用; projsize 設計図&#91;0,hiddensize&#93;
  - 現在0に制限されているため、まだプロジェクションはサポートされていません。
- input&#95;forget(外部):int
  - cifg variant:1(T)or0(F) を選択します。現在 0 に制限されているため、まだサポートされていません。
- has&#95;projection(外部):int
  - 投影の変形:1(T)or0(F)。現在0に制限されているため、まだサポートされていません。
- input&#95;layout (外部):int
  - 対応する入力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;sizeとhidend&#95;sizeは、このopの提供する必要があります。
  - snc: このレイアウトの入力形状は、&#91;seqs、batches、input&#95;size&#93;です。
  - (sn)c: このレイアウトの入力形状は、&#91;seqs&#42;batches、input&#95;size、1&#93;です。
- output&#95;layout (外部):int
  - 対応する出力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;size、hiden&#95;size、およびこのopの方向を渡す必要があります。
  - sbnc: このレイアウトの出力形状は、&#91;seqs、方向、バッチ、hidden&#95;size&#93;です。
  - (sn)c: このレイアウトの出力形状は、&#91;seqsbatches、directioninput&#95;size、1,1&#93;です。


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:int32(センサー)
- T4:float(スカラー)
- T5:int(スカラー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.28 -->

#### 3.1.38 最高 {#3138-max}



入力テンソルの要素を最大に計算します。



**入力**


- A:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.29 -->

#### 3.1.39 分 {#3139-min}



入力テンソルの要素を最小限に計算します。



**入力**


- A:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.30 -->

#### 3.1.40 マル {#3140-mul}



多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ乗算(C=A&#42;B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)


<!-- PDF p.31 -->

#### 3.1.41 ムルレル {#3141-mulrelu}



その他の記述はMulと同じです。


- サポートされているデータタイプ:Mulと同じ。


<!-- PDF p.31 -->

#### 3.1.42 パッド {#3142-pad}



それぞれの軸(パッド)、モード(モード)、定数値(constant&#95;value)の先頭/エンドのパディング値の10代のデータを、生成し、パットされたテンソル(出力)を生成します。



**入力**


- データ:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- パッド:T2
  - 形状: &#91; バッチ &#95; スタート, チャンネル &#95; 開始、高さ &#95; 開始、幅 &#95; 開始、バッチ &#95; 終了, チャン·ネル &#95; 終了、高さ &#95; 端、幅 &#95; 終了 &#93;
- 定数&#95;value(任意):T3
  - 形状:&#91;1&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)
- T3:float(スカラー)、int8(スカラー)、float16(スカラー)


**属性**


- mode:string (デフォルト定数)
  - 支えられたモード:定数、反映して下さい。
    - constant: unrestricted.


```text
reflectchannel∈(0,8192],height∈(0,8192],width∈(0,8176]
```


- 


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.32 -->

#### 3.1.43 MaxPoolの特長 {#3143-maxpool}



MaxPool は入力の tensor X を消費し、カーネルのサイズ、ストライド サイズおよびパッドの長さに従って最大 プールを適用します。 それはカーネルによって決定される入力の 10sor の最高の上りを計算し、出力の tensor Y により下げます。 出力空間形状は、明示的なパディング (パッド) か自動パディング (auto&#95;pad) が使用されるかどうかによって異なります。 explicit Padding だけはここに使用されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;
- ストレージ&#95;order:int64
  - 優先保存注文:0.


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.33 -->

#### 3.1.44 GlobalMaxPoolの特長 {#3144-globalmaxpool}



GlobalMaxPool は入力テンソル X をとり、各チャネル内の値に最大プールを適用します。 これは、入力の空間寸法に等しい kernel&#95;shape と MaxPool と同等です。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(1,7]
```


- 


```text
width∈(1,7]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.34 -->

#### 3.1.45 平均プール {#3145-averagepool}



平均プールは入力テンソルXを消費し、カーネルサイズ、ストライドサイズ、パッド長さに応じて平均プールを適用します。 これは、カーネルとダウンサンプルによって決定される入力テンソルのサブセットですべての値が、さらに処理のために出力テンソルYに分類されます。 出力空間形状は、明示的なパディング(パッド)か自動パディング(オート&#95;pad)が使用されるかどうかによって異なります。 明示的なパディングのみがここに使用されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.35 -->

#### 3.1.46 グローバルアヴァレージプール {#3146-globalaveragepool}



GlobalAveragePool は、入力テンソル X の各チャネル内で値に平均プールを適用します。 これは、入力テンソルの空間寸法と等しいKernel&#95;shape と同等のAveragePoolを同等にします。



入力&#42;


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.36 -->

#### 3.1.47 プー {#3147-pow}



```text
Z =XY
```



露出:入力データ(テンソル)と指数関数をとり、出力データ(テンソル)を生成します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- Y:T2
  - 形状:&#91;1&#93;
    - Currently supports only 0,1,2,3,0.5,‑0.5.


**出力**


- Z:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int8(センサー)、int32(センサー)、int64(センサー)、float16(センサー)、float(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.36 -->

#### 3.1.48 巻き {#3148-relu}



負の入力センサー値をゼロに設定します。正の値が変更されずに残されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.37 -->

#### 3.1.49 クリップ/ReLU6 {#3149-cliprelu6}



クリップ入力センサーは、&#91;0,6&#93;に値します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.37 -->

#### 3.1.50 PReluの特長 {#3150-prelu}



学習可能なパラメータで負の入力センサー値をスケールアップ。正の値が変更されないまま。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**属性**


- 斜面: PRelu係数。
  - 次元Cに沿って単一のスカラーまたは係数のみがサポートされています。


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.38 -->

#### 3.1.51 リーキール {#3151-leakyrelu}



固定比で負の入力センサー値をスケールアップ。正の値が変更されないまま。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.39 -->

#### 3.1.52 形 {#3152-reshape}



入力データやエレメント数を変更することなく、指定した形状のテンソルを返します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 形状:int
  - 出力のテンソル形状を指定します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.39 -->

#### 3.1.53 再サイズ {#3153-resize}



入力テンソルのサイズを変更します。一般的に、各出力値は入力テンソルの近距離(サンプリング位置)の重み平均として計算されます。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- roi(任意):T2
  - 現在サポートされていない
- スケール(任意):T2
  - 各次元に沿ってスケール要因の配列。
- サイズ(任意):T3
  - 出力テンソルのターゲットサイズ。


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:int64(センサー)


**属性**


- antialias:int (デフォルト 0)
  - 設定はサポートされていない。
- 軸線:int&#91;&#93;
  - 設定はサポートされていない。
- 座標&#95;transformation&#95;mode:strings (デフォルト「half&#95;pixel」)
  - 現在、ハーフ&#95;ピクセル、ピトルチ&#95;half&#95;ピクセルとアライメント&#95;cornersのみをサポートしています。
- cubic&#95;coeff&#95;a:float (デフォルト ‐0.75)
  - 設定はサポートされていない。
- 除外する&#95;outside:int (デフォルト 0)
  - 設定はサポートされていない。
- extrapolation&#95;value:float (デフォルト 0)
  - 設定はサポートされていない。
- keep&#95;aspect&#95;ratio&#95;policy:strings (デフォルトは「ストレッチ」)
  - 設定はサポートされていない。
- mode:strings (デフォルトは「nearest」)
  - 現在、最も近い線形のみが構成可能です。
- close&#95;mode:strings (デフォルトでは"round&#95;prefer&#95;floor")
  - 設定はサポートされていない。


サポート: 現在、整数因子2〜8で、幅と高さの整数のみがサポートされます。入力(1,c,1,1)は(1,c,h,w)に拡大することができます。



<!-- PDF p.40 -->

#### 3.1.54 スライス {#3154-slice}



NumPy のスライシングと同じルールを使用して、現在のベクトルのスライスを取得します。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- 開始:int(センサー)
  - スライス開始位置:制限なし。
- 終了:int(センサー)
  - スライス終了位置:制限なし。
- axes:int(センサー)
  - スライス軸選択:任意の軸 0〜3; 複数の軸を同時に選択することができます。
- ステップ:int(センサー)
  - スライスした軸に沿ってステップを選択します。
  - ときの高さ&#42;width==1&amp;&amp;channel%subc=0&amp;&amp;starts&#91;1&#93;%subc==0&amp;&amp;end&#91;1&#93;%subc==0&amp;&amp;steps&#91;1&#93;&lt;=subc、ステップはより異なる場合があります。 それ以外の場合は、SliceOPはNPUでのみステップ=&#91;1,1,1,1&#93;で実行します。


<!-- PDF p.41 -->

#### 3.1.55 分割 {#3155-split}



ベクトルを num&#95;outputs ベクトルに分割し、そのサイズを軸線に沿って分割します。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - num&#95;outputs で決定した 1 つ以上の出力ベクトル。
  - 形状:分割で決定。
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- 軸線:int
  - 軸線{0,1,2,3}
- num&#95;outputs:int
- 分割:int(センサー)


<!-- PDF p.42 -->

#### 3.1.56 サブ {#3156-sub}


- 多方向性NumPyスタイルの放送をサポートする、要素的にバイナリの減算(C=A‐B)を実行します。


**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)


<!-- PDF p.42 -->

#### 3.1.57 タイル {#3157-tile}



指定されたテンソルをタイルでタイル張り、NumPyタイルなどの放送なしで指示します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 繰り返し:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)


<!-- PDF p.43 -->

#### 3.1.58 トランスポーズ {#3158-transpose}



入力テンソルをトランスポーズします。



**入力**


- X:T1
  - 形状:&#91;n1、c1、h1、w1&#93;
    - See the attribute list for detailed constraints.
  - 定量化サポート
    - per‑layer


**出力**


- Y:T1,T2
  - 形状:&#91;n2、c2、h2、w2&#93;
    - See the attribute list for detailed constraints.
  - 定量化サポート
    - per‑layer


**属性**


- perm, トランスポーズの軸: 各パーマに対する制約(p=8192,q=2048).
  - perm=&#91;0、1,2,3&#93;
    - Unrestricted
  - パーマ=&#91;0,1,3,2&#93;
    - Unsupported
  - パーマ=&#91;0、2、3、1&#93;
    - Unsupported
  - パーマ=&#91;0、2,1,3&#93;
    - Unsupported
  - perm=&#91;0、3、1,2&#93;
    - Unsupported
  - パーマ=&#91;0、3,2,1&#93;
    - Unsupported
  - パーマ=&#91;1,0,2,3&#93;
    - Unsupported
  - パーマ=&#91;1,0,3,2&#93;
    - Unsupported
  - パーマ=&#91;1,2,0,3&#93;
    - Unsupported
  - perm=&#91;1,2,3,0&#93;
    - Unsupported
  - パーマ=&#91;1,3,0,2&#93;
    - Unsupported
  - パーマ=&#91;1,3,2,0&#93;
    - Unsupported
  - perm=&#91;2,1,0,3&#93;
    - T1,T2:c1&lt;8192,n&lt;8192,h1&#42;w1&lt;8192,(h1=w1=1,n1%4=0)or(n1=h1=1,h1%4=0)
  - パーマ=&#91;2,1,3,0&#93;
    - T1,T2:c1&lt;8192,n&lt;8192,h1&#42;w1&lt;8192,(h1=w1=1,n1%4=0)or(n1=h1=1,h1%4=0)
  - パーマ=&#91;2,0,3,1&#93;
    - Unsupported
  - パーマ=&#91;2,0,1,3&#93;
    - Unsupported
  - perm=&#91;2,3,1,0&#93;
    - Unsupported
  - パーマ=&#91;2,3,0,1&#93;
    - Unsupported
  - パーマ=&#91;3,0,2,1&#93;
    - Unsupported
  - perm=&#91;3、0、1,2&#93;
    - Unsupported
  - パーマ=&#91;3,2,0,1&#93;
    - Unsupported
  - パーマ=&#91;3,2,1,0&#93;
    - Unsupported
  - パーマ=&#91;3、1,0、2&#93;
    - T1,T2:c1&lt;8192,n&lt;8192,h1&#42;w1&lt;8192,(h1=w1=1,n1%4=0)or(n1=h1=1,w1%4=0)
  - パーマ=&#91;3、1,2、0&#93;
    - T1,T2:c1&lt;8192,n&lt;8192,h1&#42;w1&lt;8192,(h1=w1=1,n1%4=0)or(n1=h1=1,w1%4=0)


**データ型制約**


- T1:int8(センサー)
- T2:int16(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.45 -->

#### 3.1.59 ジモイド {#3159-sigmoid}



出力テンソルを生成するために、入力テンソルにy=1/(1+exp(-x))要素を付加します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.45 -->

#### 3.1.60 タン {#3160-tanh}



各入力テンソル要素のハイパーボリックのtangentを計算します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.46 -->

#### 3.1.61 ソフトプラス {#3161-softplus}



Softplus 要素を、y=ln(exp(x)+1) に指定します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.46 -->

#### 3.1.62 ハードシグマノイド {#3162-hardsigmoid}



y=max(0,min(1,alpha&#42;x+beta)) を入力テンソルに指定して出力テンソルを生成します。



```text
alpha=1/6，beta=0.5
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.46 -->

#### 3.1.63 ハードスウェーデン {#3163-hardswish}



回答 HardSwish 要素単位:y = x &#42; max(0, min(1, alpha &#42; x + beta)) = x &#42; HardSigmoid&lt;alpha,beta&gt;(x), alpha=1/6,beta=0.5.



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.47 -->

#### 3.1.64 の Elu {#3164-elu}



は、f(x)=alpha&#42;(exp(x)-1.)forx&lt;0,f(x)=xforx&gt;=0要素をそれぞれ出力のテンソルを、alpha=1で生成します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.47 -->

#### 3.1.65 exSwish {#3165-exswish}



ジグモイドリニアユニットの要素を同様に適用します。スウィッシュはSiLUとも呼ばれます:y=x&#42;sigmoid(x)。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.48 -->

#### 3.1.66 exMish {#3166-exmish}



返信 誤り(x)=x &#42; タン(softplus (x))=x &#42; tanh(ln(1+e^{x}))) は、出力のテンソルを生成するために、入力テンソルに要素的に要素を生成します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.48 -->

#### 3.1.67 exGelu {#3167-exgelu}



y =x•Φ(x) を入力テンソルに指定して出力テンソルを生成する。 Φ(x)がtanhにセットされるとき、



```text
y = 0.5 * x * (1 + Tanh(sqrt(2/π) * (x + 0.044715 * x^3)))
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.49 -->

#### 3.1.68 exSwooshR {#3168-exswooshr}



https://arxiv.org/abs/2310.11230 の要素を出力のテンソルを作り出すために入力テンソルに同様に加えます次の機能。



```text
SwooshR(x)=log(1+exp(x－1))－0.08x－0.313261687
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.49 -->

#### 3.1.69 exSwooshL {#3169-exswooshl}



https://arxiv.org/abs/2310.11230 の要素を出力のテンソルを作り出すために入力テンソルに同様に加えます次の機能。



```text
SwooshL(x)=log(1+exp(x－4))－0.08x－0.035
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.50 -->

#### 3.1.70 どこ {#3170-where}



マスク&#95;tensor によると x&#95;tensor または y&#95;tensor から値を選択します。真は対応する x&#95;tensor 値を選択します。そうしないと y&#95;tensor 値。



**入力**


- マスク&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.
- x&#95;tensor:&#42;T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.
- y&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.


**出力**


- 出力:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:bool (センサー)
- T2:int8(センサー)、float16(センサー)


<!-- PDF p.51 -->

#### 3.1.71 exGlu {#3171-exglu}



ゲートリニアユニット機能。入力行列の先頭半分とbは2番目のハーフです。



```text
GLU(a,b)=a⊗σ(b)
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル/2、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- axis:int(デフォルト=1)
  - 入力を分割する寸法。
  - 制約: 1 だけをサポート


<!-- PDF p.51 -->

#### 3.1.72 exMatMul {#3172-exmatmul}



マトリックスの乗算



```text
Y =
  A · B + C   if c_type = "add"
  A · B * C   if c_type = "mul"
```



**入力**


- A:T1
  - 形状:&#91;b、k、1、n&#93;
    - k ∈(0,8192&#93;
  - 定量化サポート
    - per‑layer
- B:T1
  - 形状:&#91;b、k、1、m&#93;
  - 定量化サポート
    - per‑layer
- C (任意):T1、T2
  - 形状:&#91;b、n、1、m&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- Y:T1
  - 形状:&#91;b、n、1、m&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)


**属性**


- c&#95;type:strings(デフォルト「追加」)
  - 追加またはマルチプルするかどうかを指定するには、C を追加または mul を選択します。


<!-- PDF p.52 -->

#### 3.1.73 exNorm {#3173-exnorm}



データの入力に正規化を適用します。 現在、レイヤNormlization、RMSNormlization、MeanVarianceNormalizationをサポートしています。



```text
LayerNorm(x) = (x - µ) / sqrt(σ^2 + ϵ) · W + B
RMSNorm(x) = x / sqrt(RMS^2 + ϵ) · W + B
MeanVarianceNorm(x) = (x - µ) / sqrt(Variance + ϵ) · W + B
```



ここにxは入力ベクトルです。μとσ2は入力ベクトルの意味と分散です。



```text
µ = (1/H) Σ_{i=1}^{H} x_i
σ^2 = (1/H) Σ_{i=1}^{H} (x_i - µ)^2
```



RMS は入力ベクトルの根本的な意味の正方形です:



```text
RMS = sqrt((1/H) Σ_{i=1}^{H} (x_i)^2)
```



変異は入力ベクトルの同等な分散です:



```text
Variance = (1/H) Σ_{i=1}^{H} (x_i)^2 - µ^2
```



εはゼロで分割を防ぐ小型値です。WとBはオプションのパラメータです。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
- W (任意):T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
- B (任意):T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:float16(センサー)


**属性**


- epsilon:float(デフォルト1e-05)
  - 分割を0で防止するために使用されるエプシロン値。
- モード:string
  - レイヤー、rms、および平均&#95;varの3つの選択可能な正規化モードをサポートします。
- 軸:int64&#91;&#93; (デフォルト&#91;1&#93;)
  - 正規化軸: 現在 &#91;1&#93; と &#91;1,2,3&#93; のみがサポートされています。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.53 -->

#### 3.1.74 exWindow {#3174-exwindow}



exWindow は、swin&#95;transformer の window&#95;partition と window&#95;reverse から派生します。元の紙では、入力機能は window&#95;size×window&#95;size の非重複ウィンドウに分割されます。入力および出力機能は 4 次元形状、高さと幅の両方で分割する必要があります。PyTorch の実装は次のとおりです。



```text
def window_partition(x, window_size):
  """
  Args:
    x: (B, C, H, W)
    window_size (int): window size
  Returns:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
  """
  B, C, H, W = x.shape
  x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
  windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size*window_size)
  return windows
def window_reverse(windows, window_size, H, W):
  """
  Args:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
    window_size (int): Window size
    H (int): Height of image
    W (int): Width of image
  Returns:
    x: (B, C, H, W)
  """
  B,C,_,_ = windows.shape
  x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
  x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
  return x
```



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- モード:string
  - 支えられたモード:仕切り、逆、仕切り&#95;num&#95;first。
    - partition: see the window&#95;partition implementation.
    - reverse: see the window&#95;reverse implementation.
    - partition&#95;num&#95;first differs from partition in that its H,W are divided according to num&#95;windows, whereas partition divides H,W according to window&#95;sizes.
- window&#95;sizes:listofints の一覧
  - 2次元ウィンドウサイズベクトル、各ウィンドウの高さと幅を定義します。各ウィンドウ内の注意計算と機能抽出は、このサイズを使用します。
- num&#95;windows:listofintsの
  - 2次元ウィンドウ数のベクトル、入力機能高さと幅が分割されるウィンドウ数を定義します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.56 -->

### 3.2 RK3588 {#32-rk3588}



<!-- PDF p.56 -->

#### 3.2.1 追加 {#321-add}



多方向性NumPyスタイルの放送をサポートする、要素的にバイナリー追加(C=A+B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)


**その他サポート**


- 多芯連携:対応


<!-- PDF p.57 -->

#### 3.2.2 追加Relu {#322-addrelu}



溶断添加と溶融計算、C=Relu(A+B)。



**入力**


- 同じように追加します。


**出力**


- 同じように追加します。


**その他サポート**


- 多芯連携:対応


<!-- PDF p.57 -->

#### 3.2.3 バッチノーマライズ {#323-batchnormalization}



https://arxiv.org/abs/1502.03167.で記述されているように入力のテンソルへのバッチ正規化をです



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- epsilon:float (デフォルト=1e‐5)
  - 分割を0で防止するために標準偏差で割った時に、実値が加算されます。
  - エスプレッソ(0,∞&#93;)
- モーメント:フロート
  - トレーニング中に使われる移動平均パラメータ。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.58 -->

#### 3.2.4 円錐形 {#324-concat}



軸に沿ってベクトルを1つのベクトルに連結します。軸以外のすべてのベクトル寸法は一致しなければなりません。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- axisint64の特長
  - 軸線{0,1,2,3}


<!-- PDF p.58 -->

#### 3.2.5 導入 {#325-convolution}



コンセプト



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1,31&#93;
  - ダイアレーション&#95;wの円錐&#91;1,31&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- 多芯連携:対応


<!-- PDF p.59 -->

#### 3.2.6 奥行きの進化 {#326-depthwiseconvolution}



深さ方向分離可能な汚染



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,8]
```


- 


```text
kernel_w∈[1,8]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- 多芯連携:対応


<!-- PDF p.60 -->

#### 3.2.7 回帰Relu {#327-convolutionrelu}



溶断コンボリューションとレル計算、出力=Relu(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多芯連携:対応


<!-- PDF p.61 -->

#### 3.2.8 結節クリップ {#328-convolutionclip}



溶断したコンボリューションおよびクリップ計算、Output=Clip(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多芯連携:対応


<!-- PDF p.61 -->

#### 3.2.9 回帰PRelu/LeakyRelu {#329-convolutionpreluleakyrelu}



溶断したコンボリューションとPRelu/LeakyRelu計算、出力 = PRelu(Conv(Input)))または出力 =



LeakyRelu(Conv(Input)) の仕様



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多芯連携:対応


<!-- PDF p.61 -->

#### 3.2.10 進化追加 {#3210-convolutionadd}



溶断したコンボリューションと計算、Output=Add(Conv(Input0)、Input1)を追加します。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多芯連携:対応


<!-- PDF p.61 -->

#### 3.2.11 進化シグマイド {#3211-convolutionsigmoid}



溶断コンボリューションとシグマイド計算、出力=シグマイド(コンブ(入力))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.62 -->

#### 3.2.12 進化タン {#3212-convolutiontanh}



溶断したコンボリューションとタン計算、出力=タン(コンブ(インプット))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.62 -->

#### 3.2.13 進化Softplus {#3213-convolutionsoftplus}



溶断したコンボリューションとソフトプラス計算、Output=Softplus(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.62 -->

#### 3.2.14 進化ハードシグマイド {#3214-convolutionhardsigmoid}



溶断コンボリューションとハードシグマイド計算、出力=ハードシグマイド(コンブ(入力)))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.62 -->

#### 3.2.15 進化ハードスウェーデン {#3215-convolutionhardswish}



溶断したコンボリューションとハードスウィッシュ計算、Output=HardSwish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.63 -->

#### 3.2.16 の汚染 {#3216-convolutionelu}



溶断コンボリューションと溶融計算、出力=Elu(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.63 -->

#### 3.2.17 進化スウェーデン {#3217-convolutionswish}



溶断したコンボリューションとスウィッシュ計算、Output=Swish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.63 -->

#### 3.2.18 進化精神 {#3218-convolutionmish}



溶断したコンボリューションとミッシュ計算、Output=Mish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.63 -->

#### 3.2.19 進化追加Relu {#3219-convolutionaddrelu}



溶断したコンボリューション、追加および溶融計算、Output=Relu(Conv(Input0)、Input1)。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多芯連携:対応


<!-- PDF p.64 -->

#### 3.2.20 コンブトランポーズ {#3220-convtranspose}



トランスポーズの関与



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. In addition, the first-layer input


幅は制約を受けている。モデル入力の指示を参照してください。



```text
- **量化支持**
  - per-layer
```


- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - stride&#95;hは1,2,4,8のみ対応しています。
  - stride&#95;wは1,2,4,8のみ対応しています。
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)。 パッドを設定する場合、次のサポートされていないことに注意してください。: カーネル&#95;h&#42;dilations&#95;h-dilations&#95;h‐pads&#95;top&lt;0; カーネル&#95;W&#42;dilations&#95;w‐dilations&#95;w-pad&#95;left&lt;0; stride&#95;H&#42; (高さ1-1) - パッド&#95;top+1&lt;output&#95;h; stride&#95;W&#42; (幅-1) - パッド&#95;left+1&lt;output&#95;w。
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
  - グループ: 1 だけサポートされます。num&#95;output は num&#95;input=num&#95;output だけなら、サポートされます。
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;
  - ダイアレーションが1,1と異なる場合、カーネル=(1,1)のみがサポートされています。


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.65 -->

#### 3.2.21 円錐形TranposeRelu {#3221-convtranposerelu}



溶断コンボトランポーズとレル計算、出力=Relu(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.65 -->

#### 3.2.22 円錐形TranposeClip {#3222-convtranposeclip}



溶断コンボトランポーズとクリップの計算、Output=Clip(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.65 -->

#### 3.2.23 ConvTranposePRelu/LeakyRelu {#3223-convtranposepreluleakyrelu}



溶融コンボトランポーズとPRelu/LeakyRelu計算、Output=PRelu(ConvTranpose(Input))またはOutput=



LeakyRelu(ConvTranpose(Input)) の使い方



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.65 -->

#### 3.2.24 ConvTranposeAdd(コンブ・トランポーズ) {#3224-convtranposeadd}



溶断コンボトランポーズと計算の追加、出力=追加(ConvTranpose(Input0)、入力1)。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.66 -->

#### 3.2.25 コンヴトランポーズシグマイド {#3225-convtranposesigmoid}



溶断コンボトランポーズとシグマイド計算、出力=シグマイド(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.66 -->

#### 3.2.26 コンヴトランポーズタン {#3226-convtranposetanh}



溶融コンボトランポーズとタン計算、Output=タン(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.66 -->

#### 3.2.27 ConvTranposeSoftplus {#3227-convtranposesoftplus}



溶断コンボトランポーズとソフトプラス計算、Output=Softplus(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.66 -->

#### 3.2.28 コンヴトランポーズハードシグマイド {#3228-convtranposehardsigmoid}



溶断コンボトランポーズとハードシグマイド計算、出力=ハードシグマイド(ConvTranpose(Input))。



<!-- PDF p.66 -->

#### 3.2.29 コンヴトランポーズハードスウェーデン {#3229-convtranposehardswish}



溶断コンボトランポーズとハードスウィッシュ計算、Output=HardSwish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.66 -->

#### 3.2.30 ConvTranposeElu の {#3230-convtranposeelu}



溶断コンボトランポーズと溶融計算、出力=Elu(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.66 -->

#### 3.2.31 ConvTranposeSwish(コンブ・トランポーズ) {#3231-convtranposeswish}



溶断コンボトランポーズとスウィッシュ計算、Output=Swish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.67 -->

#### 3.2.32 コーントランポーズミッシュ {#3232-convtranposemish}



溶断コンボトランポーズとミッシュ計算、Output=Mish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.67 -->

#### 3.2.33 ダイバーシティ {#3233-div}



多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ分割(C=A/B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:float(constTensor)


**その他サポート**


- マルチコア連携:サポートされていない。


<!-- PDF p.68 -->

#### 3.2.34 拡大 {#3234-expand}



numpy.array(input) に似ている、与えられた形状と放送ルールを使用して入力テンソルをブロードキャストします。 &#42;numpy.ones(shape): 寸法は右揃えです。 各対応する寸法のペアは等しくなければならないか、それらのいずれかでなければなりません。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 形状:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)


放送制約


- &#91;b,c,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,1,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,c,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,1,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,c,1,1&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;,w ∈&#91;1,8192&#93;


**その他サポート**


- マルチコア連携:サポートされていない。


<!-- PDF p.68 -->

#### 3.2.35 グル {#3235-gru}



ゲートリカレントユニット(GRU)。 GRUエクステンションとバリアントはexGRUの名前で、マークされたパラメータ(外部)はexGRUに排他的です。 式は次のとおりです。



```text
f = Sigmoid; g = Tanh
r_t = f(x_t · W_r + h_{t-1} · R_r + Wb_r + Rb_r)
z_t = f(x_t · W_z + h_{t-1} · R_z + Wb_z + Rb_z)
h_t = g(x_t · W_h + (r_t ⊙ h_{t-1}) · R_h + Rb_h + Wb_h), (WRB = 0)
h_t = g(x_t · W_h + r_t ⊙ (h_{t-1} · R_h + Rb_h)) + Wb_h, (WRB = 1)
H_t = (1-z_t) ⊙ h_t + z_t ⊙ h_{t-1}
```



**入力**


- X:T1
  - 形状:&#91;seq&#95;length、batch&#95;size、input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
inputsize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- W:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、input&#95;size&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- R:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- B:T2
  - 形状:&#91;num&#95;directions、8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- シーケンス&#95;lens:T3 (任意)
  - 形状:&#91;batch&#95;size&#93;; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の複数のものでなければなりません。
    - 
- 初期&#95;h:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**出力**


- Y:T1
  - 形状:&#91;seq&#95;長さ、num&#95;方向、batch&#95;サイズ、hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;h:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**属性**


- リニア&#95;before&#95;reset:int
  - LBR の variant:1 (T)or0 (F) を選択します。
- 方向(外部):ひも
  - GRU処理方向を指定します。
  - 転送:GRUの処理
  - 逆:GRUの後方を処理します。
  - 二方向: 両方の方向で GRU を処理します。
- シーケンス&#95;size(外部):int
  - GRU入力の重なりを指定します。制限がない場合、4へのアライメントは推奨されます。
- hidden&#95;size(外部):int
  - GRUユニット内は非表示サイズ。制限なし、8へのアライメントが推奨されます。
- input&#95;layout (外部):int
  - 対応する入力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;sizeとhidend&#95;sizeは、このopの提供する必要があります。
  - snc: このレイアウトの入力形状は、&#91;seqs、batches、input&#95;size&#93;です。
  - (sn)c: このレイアウトの入力形状は、&#91;seqs&#42;batches、input&#95;size、1&#93;です。
- output&#95;layout (外部):int
  - 対応する出力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;size、hiden&#95;size、およびこのopの方向を渡す必要があります。
  - sbnc: このレイアウトの出力形状は、&#91;seqs、方向、バッチ、hidden&#95;size&#93;です。
  - (sn)c: このレイアウトの出力形状は、&#91;seqsbatches、directioninput&#95;size、1,1&#93;です。


**データ型制約**


- T1:float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.71 -->

#### 3.2.36 ギャザー {#3236-gather}



インデックスを使用して、指定された軸に沿って入力Xのエントリを選択し、それらを連結します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- インデックス:T2
  - 要素のインデックスを収集する; ランク = 1。


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int(センサー)


**属性**


- 軸線:int(センサー)
  - 軸線{0,1,2,3}
  - インデックスでアクセスした入力寸法を指定します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.72 -->

#### 3.2.37 Hardmaxの {#3237-hardmax}



**出力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
axis=1,height∗width<16384;
```


- axis=3/‐1、channel※height&lt;16384;また、トランポーズの指定の限界の対象となる。
- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int
  - チャネルおよび幅に対応するhardmaxの軸線:1,3/‐1。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.72 -->

#### 3.2.38 LSTMの特長 {#3238-lstm}



長期短期記憶(LSTM) LSTM 拡張とバリアントは exLSTM という名前で、マークされているパラメータ(外部)は exLSTM に排他的です。 式は続きます:



```text
f = Sigmoid; g = Tanh; h = Tanh
i_t = f(x_t · W_i + h_{t-1} · R_i + Wb_i + Rb_i)
f_t = f(x_t · W_f + h_{t-1} · R_f + Wb_f + Rb_f)
c_t = f(x_t · W_c + h_{t-1} · R_c + Wb_c + Rb_c)
o_t = f(x_t · W_o + h_{t-1} · R_o + Wb_o + Rb_o)
C_t = f_t ⊙ C(t-1) + i_t ⊙ c_t
h_t = o_t ⊙ h(C_t)
```



**入力**


- X:T1
  - 形状:&#91;seq&#95;length、batch&#95;size、input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
inputsize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- W:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、input&#95;size&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- R:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- B:T2,T3
  - 形状:&#91;num&#95;directions、8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- シーケンス&#95;lens:T4、T5 (任意)
  - 形状:&#91;batch&#95;size&#93;; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の複数のものでなければなりません。
    - 
- 初期&#95;h:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- 初期&#95;c:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**出力**


- Y:T1
  - 形状:&#91;seq&#95;長さ、num&#95;方向、batch&#95;サイズ、hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;h:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;c:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**属性**


- 方向(外部):ひも
  - LSTM 処理方向を指定します。
  - 転送:LSTM の処理を転送します。
  - 逆:LSTM を後方に処理します。
  - 二方向: LSTM を両方の方向で処理します。
- シーケンス&#95;size(外部):int
  - LSTM入力のスパンサイズを指定します。制限なしですが、4へのアライメントは推奨されます。
- hidden&#95;size(外部):int
  - LSTMユニット内のサイズは、制限なしですが、8へのアライメントは推奨されます。
- proj&#95;size(外部):int
  - proj&#95;size 投影用; projsize 設計図&#91;0,hiddensize&#93;
  - 現在0に制限されているため、まだプロジェクションはサポートされていません。
- input&#95;forget(外部):int
  - cifg variant:1(T)or0(F) を選択します。現在 0 に制限されているため、まだサポートされていません。
- has&#95;projection(外部):int
  - 投影の変形:1(T)or0(F)。現在0に制限されているため、まだサポートされていません。
- input&#95;layout (外部):int
  - 対応する入力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;sizeとhidend&#95;sizeは、このopの提供する必要があります。
  - snc: このレイアウトの入力形状は、&#91;seqs、batches、input&#95;size&#93;です。
  - (sn)c: このレイアウトの入力形状は、&#91;seqs&#42;batches、input&#95;size、1&#93;です。
- output&#95;layout (外部):int
  - 対応する出力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;size、hiden&#95;size、およびこのopの方向を渡す必要があります。
  - sbnc: このレイアウトの出力形状は、&#91;seqs、方向、バッチ、hidden&#95;size&#93;です。
  - (sn)c: このレイアウトの出力形状は、&#91;seqsbatches、directioninput&#95;size、1,1&#93;です。


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:int32(センサー)
- T4:float(スカラー)
- T5:int(スカラー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.75 -->

#### 3.2.39 最高 {#3239-max}



入力テンソルの要素を最大に計算します。



**入力**


- A:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.76 -->

#### 3.2.40 分 {#3240-min}



入力テンソルの要素を最小限に計算します。



**入力**


- A:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.77 -->

#### 3.2.41 ムル {#3241-mul}



多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ乗算(C=A&#42;B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)


**その他サポート**


- 多芯連携:対応


<!-- PDF p.78 -->

#### 3.2.42 ムルレル {#3242-mulrelu}



溶融モールとレル計算、C=Relu(A&#42;B)。



**入力**


- 同じようにMul。


**出力**


- 同じようにMul。


**その他サポート**


- 多芯連携:対応


<!-- PDF p.78 -->

#### 3.2.43 パッド {#3243-pad}



それぞれの軸(パッド)、モード(モード)、定数値(constant&#95;value)の先頭/エンドのパディング値の10代のデータを、生成し、パットされたテンソル(出力)を生成します。



**入力**


- データ:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- パッド:T2
  - 形状: &#91;batch&#95;begin、チャンネル&#95;begin、高さ&#95;begin、幅&#95;begin、バッチ&#95;end、chan‐nel&#95;end、高さ&#95;end、


幅&#95;end&#93;


- 定数&#95;value(任意):T3
  - 形状:&#91;1&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)
- T3:float(スカラー)、int8(スカラー)、float16(スカラー)


**属性**


- mode:string (デフォルト定数)
  - 支えられたモード:定数、反映して下さい。
    - constant: unrestricted.


```text
reflectchannel∈(0,8192],height∈(0,8192],width∈(0,8176]
```


- 


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.79 -->

#### 3.2.44 MaxPoolの特長 {#3244-maxpool}



MaxPool は入力の tensor X を消費し、カーネルのサイズ、ストライド サイズおよびパッドの長さに従って最大 プールを適用します。 それはカーネルによって決定される入力の 10sor の最高の上りを計算し、出力の tensor Y により下げます。 出力空間形状は、明示的なパディング (パッド) か自動パディング (auto&#95;pad) が使用されるかどうかによって異なります。 explicit Padding だけはここに使用されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;
- ストレージ&#95;order:int64
  - 優先保存注文:0.


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.80 -->

#### 3.2.45 GlobalMaxPoolの特長 {#3245-globalmaxpool}



GlobalMaxPool は入力テンソル X をとり、各チャネル内の値に最大プールを適用します。 これは、入力の空間寸法に等しい kernel&#95;shape と MaxPool と同等です。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.81 -->

#### 3.2.46 平均プール {#3246-averagepool}



平均プールは入力テンソルXを消費し、カーネルサイズ、ストライドサイズ、パッド長さに応じて平均プールを適用します。 これは、カーネルとダウンサンプルによって決定される入力テンソルのサブセットですべての値が、さらに処理のために出力テンソルYに分類されます。 出力空間形状は、明示的なパディング(パッド)か自動パディング(オート&#95;pad)が使用されるかどうかによって異なります。 明示的なパディングのみがここに使用されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.82 -->

#### 3.2.47 GlobalAveragePool(グローバルアヴァレージプール) {#3247-globalaveragepool}



GlobalAveragePool は、入力テンソル X の各チャネル内で値に平均プールを適用します。 これは、入力テンソルの空間寸法と等しいKernel&#95;shape と同等のAveragePoolを同等にします。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.83 -->

#### 3.2.48 桃 {#3248-pow}



```text
Z =XY
```



露出:入力データ(テンソル)と指数関数をとり、出力データ(テンソル)を生成します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- Y:T2
  - 形状:&#91;1&#93;
    - Currently supports only 0,1,2,3,0.5,‑0.5.


**出力**


- Z:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int8(センサー)、int32(センサー)、int64(センサー)、float16(センサー)、float(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.83 -->

#### 3.2.49 巻き {#3249-relu}



負の入力センサー値をゼロに設定します。正の値が変更されずに残されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.84 -->

#### 3.2.50 クリップ/ReLU6 {#3250-cliprelu6}



クリップ入力センサーは、&#91;0,6&#93;に値します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.85 -->

#### 3.2.51 の PRelu {#3251-prelu}



学習可能なパラメータで負の入力センサー値をスケールアップ。正の値が変更されないまま。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**属性**


- 斜面: PRelu係数。
  - 次元Cに沿って単一のスカラーまたは係数のみがサポートされています。


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.85 -->

#### 3.2.52 リーキール {#3252-leakyrelu}



固定比で負の入力センサー値をスケールアップ。正の値が変更されないまま。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.86 -->

#### 3.2.53 形 {#3253-reshape}



入力データやエレメント数を変更することなく、指定した形状のテンソルを返します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 形状:int
  - 出力のテンソル形状を指定します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.86 -->

#### 3.2.54 のサイズ {#3254-resize}



入力テンソルのサイズを変更します。一般的に、各出力値は入力テンソルの近距離(サンプリング位置)の重み平均として計算されます。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- roi(任意):T2
  - 現在サポートされていない
- スケール(任意):T2
  - 各次元に沿ってスケール要因の配列。
- サイズ(任意):T3
  - 出力テンソルのターゲットサイズ。


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:int64(センサー)


**属性**


- antialias:int (デフォルト 0)
  - 設定はサポートされていない。
- 軸線:int&#91;&#93;
  - 設定はサポートされていない。
- 座標&#95;transformation&#95;mode:strings (デフォルト「half&#95;pixel」)
  - 現在、ハーフ&#95;ピクセル、ピトルチ&#95;half&#95;ピクセルとアライメント&#95;cornersのみをサポートしています。
- cubic&#95;coeff&#95;a:float (デフォルト ‐0.75)
  - 設定はサポートされていない。
- 除外する&#95;outside:int (デフォルト 0)
  - 設定はサポートされていない。
- extrapolation&#95;value:float (デフォルト 0)
  - 設定はサポートされていない。
- keep&#95;aspect&#95;ratio&#95;policy:strings (デフォルトは「ストレッチ」)
  - 設定はサポートされていない。
- mode:strings (デフォルトは「nearest」)
  - 現在、最も近い線形のみが構成可能です。
- close&#95;mode:strings (デフォルトでは"round&#95;prefer&#95;floor")
  - 設定はサポートされていない。


サポート: 現在、整数因子2〜8で、幅と高さの整数のみがサポートされます。入力(1,c,1,1)は(1,c,h,w)に拡大することができます。


- マルチコア連携:サポートされていない。


<!-- PDF p.88 -->

#### 3.2.55 スライス {#3255-slice}



NumPy のスライシングと同じルールを使用して、現在のベクトルのスライスを取得します。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- 開始:int(センサー)
  - スライス開始位置:制限なし。
- 終了:int(センサー)
  - スライス終了位置:制限なし。
- axes:int(センサー)
  - スライス軸選択:任意の軸 0〜3; 複数の軸を同時に選択することができます。
- ステップ:int(センサー)
  - スライスした軸に沿ってステップを選択します。
  - ときの高さ&#42;width==1&amp;&amp;channel%subc=0&amp;&amp;starts&#91;1&#93;%subc==0&amp;&amp;end&#91;1&#93;%subc==0&amp;&amp;steps&#91;1&#93;&lt;=subc、ステップはより異なる場合があります。 それ以外の場合は、SliceOPはNPUでのみステップ=&#91;1,1,1,1&#93;で実行します。


<!-- PDF p.88 -->

#### 3.2.56 ソフトマックス {#3256-softmax}



この演算子は、入力の正規化指数を計算します。



```text
Softmax(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;、トランク仕様制限の対象。


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int
  - softmax 軸線:1,3、チャネルおよび幅に対応する。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.89 -->

#### 3.2.57 exSoftmax13 {#3257-exsoftmax13}



この演算子は、入力の正規化指数を計算します。



```text
exSoftmax13(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;、トランク仕様制限の対象。


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int64
  - softmax 軸線:1,3、チャネルおよび幅に対応する。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.90 -->

#### 3.2.58 exSoftmaxMask {#3258-exsoftmaxmask}



この演算子は、入力の正規化指数を計算します。



```text
input(x, mast_t, mask_value) =
  x + (mast_t - 1) * inf   if mask_value = 0
  x + mast_t * (-inf)      elif mask_value = 1
exSoftmaxMask(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;、トランク仕様制限の対象。
- マスク(任意):T1
  - 形状:&#91;1、チャネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 
- 幅:・軸=1、制限なし;


```text
· axis=3/‑1,width∈(0,8192]
```



**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int64
  - softmax 軸線:1,3、チャネルおよび幅に対応する。
- マスク&#95;value:int64
  - マスキングが必要な値:0,1.


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.91 -->

#### 3.2.59 分割 {#3259-split}



ベクトルを num&#95;outputs ベクトルに分割し、そのサイズを軸線に沿って分割します。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - num&#95;outputs で決定した 1 つ以上の出力ベクトル。
  - 形状:分割で決定。
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- 軸線:int
  - 軸線{0,1,2,3}
- num&#95;outputs:int
- 分割:int(センサー)


<!-- PDF p.91 -->

#### 3.2.60 サブ {#3260-sub}


- 多方向性NumPyスタイルの放送をサポートする、要素的にバイナリの減算(C=A‐B)を実行します。


**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)


**その他サポート**


- マルチコア連携:サポートされていない。


<!-- PDF p.92 -->

#### 3.2.61 タイル {#3261-tile}



指定されたテンソルをタイルでタイル張り、NumPyタイルなどの放送なしで指示します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 繰り返し:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)


**その他サポート**


- マルチコア連携:サポートされていない。


<!-- PDF p.93 -->

#### 3.2.62 トランスポーズ {#3262-transpose}



入力テンソルをトランスポーズします。



**入力**


- X:T1
  - 形状:&#91;n1、c1、h1、w1&#93;
    - See the attribute list for detailed constraints.
  - 定量化サポート
    - per‑layer


**出力**


- Y:T1,T2
  - 形状:&#91;n2、c2、h2、w2&#93;
    - See the attribute list for detailed constraints.
  - 定量化サポート
    - per‑layer


**属性**


- perm, トランスポーズの軸: 各パーマに対する制約(p=8192,q=2048).
  - perm=&#91;0、1,2,3&#93;
    - Unrestricted
  - パーマ=&#91;0,1,3,2&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - パーマ=&#91;0、2、3、1&#93;
    - T1:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;16
    - T2:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;8
  - パーマ=&#91;0、2,1,3&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
  - perm=&#91;0、3、1,2&#93;
    - T1,T2:h1&#42;w1&lt;p,w1&lt;8192,h1&#42;c1&lt;p
  - パーマ=&#91;0、3,2,1&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;16
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;8
  - パーマ=&#91;1,0,2,3&#93;
    - T1:h1&#42;w1&lt;16&#42;p,n1&lt;8192,h1&#42;w1&lt;p
    - T2:h1&#42;w1&lt;8&#42;p,n1&lt;8192,h1&#42;w1&lt;p
  - パーマ=&#91;1,0,3,2&#93;
    - T1:h1%16=0,c1&#42;h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,c1&#42;h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - パーマ=&#91;1,2,0,3&#93;
    - T1:n1&#42;w1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p,w1%16=0
    - T2:n1&#42;w1&lt;p&#42;8,c1&#42;h1&#42;w1p,w1%8=0
  - perm=&#91;1,2,3,0&#93;
    - T1:h1&#42;w1&lt;p,n1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p&#42;16,n1&#42;w1&lt;p&#42;16
    - T2:h1&#42;w1&lt;p,n1&lt;p&#42;8,c1&#42;h1&#42;w1&lt;p&#42;8,n1&#42;w1&lt;p&#42;8
  - パーマ=&#91;1,3,0,2&#93;
    - T1:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%16=0
    - T2:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%8=0
  - パーマ=&#91;1,3,2,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%8=0
  - perm=&#91;2,1,0,3&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p
  - パーマ=&#91;2,1,3,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;16,c1&lt;8192,n1&#42;w1%4=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;8,c1&lt;8192,n1&#42;w1%4=0
  - パーマ=&#91;2,0,3,1&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p
  - パーマ=&#91;2,0,1,3&#93;
    - T1:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%16=0
    - T2:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%8=0
  - perm=&#91;2,3,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%8=0
  - パーマ=&#91;2,3,0,1&#93;
    - T1,T2:h1&#42;w1&lt;8192,n1&#42;c1&lt;p
  - パーマ=&#91;3,0,2,1&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%8=0
  - perm=&#91;3、0、1,2&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%8=0
  - パーマ=&#91;3,2,0,1&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;c1&#42;w1&lt;p
  - パーマ=&#91;3,2,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;16,h1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;8,h1%8=0
  - パーマ=&#91;3、1,0、2&#93;
    - T1,T2:h1&#42;w1&lt;p,c1&#42;w1&lt;8192,n1&#42;h1&lt;p
  - パーマ=&#91;3、1,2、0&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;h1&lt;p,n1&#42;c1&#42;w1&lt;p


**データ型制約**


- T1:int8(センサー)
- T2:int16(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.95 -->

#### 3.2.63 ジモイド {#3263-sigmoid}



出力テンソルを生成するために、入力テンソルにy=1/(1+exp(-x))要素を付加します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.95 -->

#### 3.2.64 タン {#3264-tanh}



各入力テンソル要素のハイパーボリックのtangentを計算します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.96 -->

#### 3.2.65 ソフトプラス {#3265-softplus}



Softplus 要素を、y=ln(exp(x)+1) に指定します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.96 -->

#### 3.2.66 ハードシグマノイド {#3266-hardsigmoid}



y=max(0,min(1,alpha&#42;x+beta)) を入力テンソルに指定して出力テンソルを生成します。



```text
alpha=1/6，beta=0.5
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.97 -->

#### 3.2.67 ハードスウェーデン {#3267-hardswish}



回答 HardSwish 要素単位:y = x &#42; max(0, min(1, alpha &#42; x + beta)) = x &#42; HardSigmoid&lt;alpha,beta&gt;(x), alpha=1/6,beta=0.5.



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.97 -->

#### 3.2.68 の Elu {#3268-elu}



は、f(x)=alpha&#42;(exp(x)-1.)forx&lt;0,f(x)=xforx&gt;=0要素をそれぞれ出力のテンソルを、alpha=1で生成します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.98 -->

#### 3.2.69 exSwish {#3269-exswish}



ジグモイドリニアユニットの要素を同様に適用します。スウィッシュはSiLUとも呼ばれます:y=x&#42;sigmoid(x)。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.98 -->

#### 3.2.70 exMish {#3270-exmish}



返信 誤り(x)=x &#42; タン(softplus (x))=x &#42; tanh(ln(1+e^{x}))) は、出力のテンソルを生成するために、入力テンソルに要素的に要素を生成します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.99 -->

#### 3.2.71 exGelu {#3271-exgelu}



y =x•Φ(x) を入力テンソルに指定して出力テンソルを生成する。 Φ(x)がtanhにセットされるとき、



```text
y = 0.5 * x * (1 + Tanh(sqrt(2/π) * (x + 0.044715 * x^3)))
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.99 -->

#### 3.2.72 exSwooshR {#3272-exswooshr}



https://arxiv.org/abs/2310.11230 の要素を出力のテンソルを作り出すために入力テンソルに同様に加えます次の機能。



```text
SwooshR(x)=log(1+exp(x－1))－0.08x－0.313261687
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.100 -->

#### 3.2.73 exSwooshL {#3273-exswooshl}



https://arxiv.org/abs/2310.11230 の要素を出力のテンソルを作り出すために入力テンソルに同様に加えます次の機能。



```text
SwooshL(x)=log(1+exp(x－4))－0.08x－0.035
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.100 -->

#### 3.2.74 どこ {#3274-where}



マスク&#95;tensor によると x&#95;tensor または y&#95;tensor から値を選択します。真は対応する x&#95;tensor 値を選択します。そうしないと y&#95;tensor 値。



**入力**


- マスク&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.
- x&#95;tensor:&#42;T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.
- y&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.


**出力**


- 出力:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:bool (センサー)
- T2:int8(センサー)、float16(センサー)


<!-- PDF p.101 -->

#### 3.2.75 exGlu {#3275-exglu}



ゲートリニアユニット機能。入力行列の先頭半分とbは2番目のハーフです。



```text
GLU(a,b)=a⊗σ(b)
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル/2、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- axis:int(デフォルト=1)
  - 入力を分割する寸法。
  - 制約: 1 だけをサポート


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.102 -->

#### 3.2.76 exMatMul {#3276-exmatmul}



マトリックスの乗算



```text
Y =
  A · B + C   if c_type = "add"
  A · B * C   if c_type = "mul"
```



**入力**


- A:T1
  - 形状:&#91;b、k、1、n&#93;
    - k ∈(0,8192&#93;
  - 定量化サポート
    - per‑layer
- B:T1
  - 形状:&#91;b、k、1、m&#93;
  - 定量化サポート
    - per‑layer
- C (任意):T1、T2
  - 形状:&#91;b、n、1、m&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- Y:T1
  - 形状:&#91;b、n、1、m&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)


**属性**


- c&#95;type:strings(デフォルト「追加」)
  - 追加またはマルチプルするかどうかを指定するには、C を追加または mul を選択します。


**その他サポート**


- マルチコア連携:サポートされていない。


<!-- PDF p.103 -->

#### 3.2.77 exNorm {#3277-exnorm}



データの入力に正規化を適用します。 現在、レイヤNormlization、RMSNormlization、MeanVarianceNormalizationをサポートしています。



```text
LayerNorm(x) = (x - µ) / sqrt(σ^2 + ϵ) · W + B
RMSNorm(x) = x / sqrt(RMS^2 + ϵ) · W + B
MeanVarianceNorm(x) = (x - µ) / sqrt(Variance + ϵ) · W + B
```



ここにxは入力ベクトルです。μとσ2は入力ベクトルの意味と分散です。



```text
µ = (1/H) Σ_{i=1}^{H} x_i
σ^2 = (1/H) Σ_{i=1}^{H} (x_i - µ)^2
```



RMS は入力ベクトルの根本的な意味の正方形です:



```text
RMS = sqrt((1/H) Σ_{i=1}^{H} (x_i)^2)
```



変異は入力ベクトルの同等な分散です:



```text
Variance = (1/H) Σ_{i=1}^{H} (x_i)^2 - µ^2
```



εはゼロで分割を防ぐ小型値です。WとBはオプションのパラメータです。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
- W (任意):T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
- B (任意):T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:float16(センサー)


**属性**


- epsilon:float(デフォルト1e-05)
  - 分割を0で防止するために使用されるエプシロン値。
- モード:string
  - レイヤー、rms、および平均&#95;varの3つの選択可能な正規化モードをサポートします。
- 軸:int64&#91;&#93; (デフォルト&#91;1&#93;)
  - 正規化軸: 現在 &#91;1&#93; と &#91;1,2,3&#93; のみがサポートされています。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.104 -->

#### 3.2.78 exSDPAttention {#3278-exsdpattention}



クエリ、キーと値の間のドットプロダクティブの注意(SDPA)を計算します。



**入力**


- クエリ:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- キー:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 値:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- マスク(任意):T1、T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
- スケール(任意):T3


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


**その他サポート**


- マルチコア連携:サポートされていない。


<!-- PDF p.105 -->

#### 3.2.79 exWindow {#3279-exwindow}



exWindow は、swin&#95;transformer の window&#95;partition と window&#95;reverse から派生します。元の紙では、入力機能は window&#95;size×window&#95;size の非重複ウィンドウに分割されます。入力および出力機能は 4 次元形状、高さと幅の両方で分割する必要があります。PyTorch の実装は次のとおりです。



```text
def window_partition(x, window_size):
  """
  Args:
    x: (B, C, H, W)
    window_size (int): window size
  Returns:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
  """
  B, C, H, W = x.shape
  x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
  windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size*window_size)
  return windows
def window_reverse(windows, window_size, H, W):
  """
  Args:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
    window_size (int): Window size
    H (int): Height of image
    W (int): Width of image
  Returns:
    x: (B, C, H, W)
  """
  B,C,_,_ = windows.shape
  x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
  x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
  return x
```



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- モード:string
  - 支えられたモード:仕切り、逆、仕切り&#95;num&#95;first。
    - partition: see the window&#95;partition implementation.
    - reverse: see the window&#95;reverse implementation.
    - partition&#95;num&#95;first differs from partition in that its H,W are divided according to num&#95;windows, whereas partition divides H,W according to window&#95;sizes.
- window&#95;sizes:listofints の一覧
  - 2次元ウィンドウサイズベクトル、各ウィンドウの高さと幅を定義します。各ウィンドウ内の注意計算と機能抽出は、このサイズを使用します。
- num&#95;windows:listofintsの
  - 2次元ウィンドウ数のベクトル、入力機能高さと幅が分割されるウィンドウ数を定義します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.108 -->

### 3.3 RK3562 {#33-rk3562}



<!-- PDF p.108 -->

#### 3.3.1 追加 {#331-add}



多方向性NumPyスタイルの放送をサポートする、要素的にバイナリー追加(C=A+B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)


<!-- PDF p.108 -->

#### 3.3.2 追加Relu {#332-addrelu}



溶断添加と溶融計算、C=Relu(A+B)。



**入力**


- 同じように追加します。


**出力**


- 同じように追加します。


**その他サポート**


- 多芯連携:対応


<!-- PDF p.109 -->

#### 3.3.3 バッチノーマライズ {#333-batchnormalization}



https://arxiv.org/abs/1502.03167.で記述されているように入力のテンソルへのバッチ正規化をです



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- epsilon:float (デフォルト=1e‐5)
  - 分割を0で防止するために標準偏差で割った時に、実値が加算されます。
  - エスプレッソ(0,∞&#93;)
- モーメント:フロート
  - トレーニング中に使われる移動平均パラメータ。


<!-- PDF p.109 -->

#### 3.3.4 円錐形 {#334-concat}



軸に沿ってベクトルを1つのベクトルに連結します。軸以外のすべてのベクトル寸法は一致しなければなりません。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- axisint64の特長
  - 軸線{0,1,2,3}


<!-- PDF p.110 -->

#### 3.3.5 導入 {#335-convolution}



コンセプト



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1,31&#93;
  - ダイアレーション&#95;wの円錐&#91;1,31&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.111 -->

#### 3.3.6 奥行きの進化 {#336-depthwiseconvolution}



深さ方向分離可能な汚染



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,8]
```


- 


```text
kernel_w∈[1,8]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.112 -->

#### 3.3.7 汚染のRelu {#337-convolutionrelu}



溶断コンボリューションとレル計算、出力=Relu(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.112 -->

#### 3.3.8 結節クリップ {#338-convolutionclip}



溶断したコンボリューションおよびクリップ計算、Output=Clip(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.112 -->

#### 3.3.9 汚染PRelu/LeakyRelu {#339-convolutionpreluleakyrelu}



溶断したコンボリューションとPRelu/LeakyRelu計算、出力 = PRelu(Conv(Input)))または出力 =



LeakyRelu(Conv(Input)) の仕様



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.112 -->

#### 3.3.10 進化追加 {#3310-convolutionadd}



溶断したコンボリューションと計算、Output=Add(Conv(Input0)、Input1)を追加します。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.112 -->

#### 3.3.11 進化シグマイド {#3311-convolutionsigmoid}



溶断コンボリューションとシグマイド計算、出力=シグマイド(コンブ(入力))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.112 -->

#### 3.3.12 進化タン {#3312-convolutiontanh}



溶断したコンボリューションとタン計算、出力=タン(コンブ(インプット))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.113 -->

#### 3.3.13 進化Softplus {#3313-convolutionsoftplus}



溶断したコンボリューションとソフトプラス計算、Output=Softplus(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.113 -->

#### 3.3.14 進化ハードシグマイド {#3314-convolutionhardsigmoid}



溶断コンボリューションとハードシグマイド計算、出力=ハードシグマイド(コンブ(入力)))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.113 -->

#### 3.3.15 進化ハードスウェーデン {#3315-convolutionhardswish}



溶断したコンボリューションとハードスウィッシュ計算、Output=HardSwish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.113 -->

#### 3.3.16 の汚染 {#3316-convolutionelu}



溶断コンボリューションと溶融計算、出力=Elu(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.113 -->

#### 3.3.17 進化スウェーデン {#3317-convolutionswish}



溶断したコンボリューションとスウィッシュ計算、Output=Swish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.113 -->

#### 3.3.18 進化精神 {#3318-convolutionmish}



溶断したコンボリューションとミッシュ計算、Output=Mish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.113 -->

#### 3.3.19 進化追加Relu {#3319-convolutionaddrelu}



溶断したコンボリューション、追加および溶融計算、Output=Relu(Conv(Input0)、Input1)。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.114 -->

#### 3.3.20 円筒 {#3320-convtranspose}



トランスポーズの関与



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. In addition, the first-layer input


幅は制約を受けている。モデル入力の指示を参照してください。



```text
- **量化支持**
  - per-layer
```


- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;h の餌&#91;1、8&#93;
  - ストライド&#95;w 受託者&#91;1,8&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)。 パッドを設定する場合、次のサポートされていないことに注意してください。: カーネル&#95;h&#42;dilations&#95;h-dilations&#95;h‐pads&#95;top&lt;0; カーネル&#95;W&#42;dilations&#95;w‐dilations&#95;w-pad&#95;left&lt;0; stride&#95;H&#42; (高さ1-1) - パッド&#95;top+1&lt;output&#95;h; stride&#95;W&#42; (幅-1) - パッド&#95;left+1&lt;output&#95;w。
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
  - グループ: 1 だけサポートされます。num&#95;output は num&#95;input=num&#95;output だけなら、サポートされます。
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;
  - ダイアレーションが1,1と異なる場合、カーネル=(1,1)のみがサポートされています。


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.115 -->

#### 3.3.21 ConvTranposeRelu {#3321-convtranposerelu}



溶断コンボトランポーズとレル計算、出力=Relu(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.115 -->

#### 3.3.22 ConvTranposeClip(コンブ・トランポーズ) {#3322-convtranposeclip}



溶断コンボトランポーズとクリップの計算、Output=Clip(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.115 -->

#### 3.3.23 ConvTranposePRelu/LeakyRelu {#3323-convtranposepreluleakyrelu}



溶融コンボトランポーズとPRelu/LeakyRelu計算、Output=PRelu(ConvTranpose(Input))またはOutput=



LeakyRelu(ConvTranpose(Input)) の使い方



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.115 -->

#### 3.3.24 ConvTranposeAdd の {#3324-convtranposeadd}



溶断コンボトランポーズと計算の追加、出力=追加(ConvTranpose(Input0)、入力1)。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.115 -->

#### 3.3.25 コーントランポーズシグマイド {#3325-convtranposesigmoid}



溶断コンボトランポーズとシグマイド計算、出力=シグマイド(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.116 -->

#### 3.3.26 コーントランポーズタン {#3326-convtranposetanh}



溶融コンボトランポーズとタン計算、Output=タン(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.116 -->

#### 3.3.27 ConvTranposeSoftplus {#3327-convtranposesoftplus}



溶断コンボトランポーズとソフトプラス計算、Output=Softplus(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.116 -->

#### 3.3.28 コーントランポーズハードシグマイド {#3328-convtranposehardsigmoid}



溶断コンボトランポーズとハードシグマイド計算、出力=ハードシグマイド(ConvTranpose(Input))。



<!-- PDF p.116 -->

#### 3.3.29 ConvTranposeHardSwish(コンブトランポス) {#3329-convtranposehardswish}



溶断コンボトランポーズとハードスウィッシュ計算、Output=HardSwish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.116 -->

#### 3.3.30 ConvTranposeElu の特長 {#3330-convtranposeelu}



溶断コンボトランポーズと溶融計算、出力=Elu(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.116 -->

#### 3.3.31 ConvTranposeSwish(コンブ・トランポーズ) {#3331-convtranposeswish}



溶断コンボトランポーズとスウィッシュ計算、Output=Swish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.116 -->

#### 3.3.32 ConvTranposeMish(コンブ・トランポス) {#3332-convtranposemish}



溶断コンボトランポーズとミッシュ計算、Output=Mish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.117 -->

#### 3.3.33 ダイバーシティ {#3333-div}



多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ分割(C=A/B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:float(constTensor)


<!-- PDF p.117 -->

#### 3.3.34 拡大 {#3334-expand}



**入力**


- 入力1:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


放送制約


- &#91;b,c,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,1,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,c,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,1,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,c,1,1&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;,w ∈&#91;1,8192&#93;


<!-- PDF p.118 -->

#### 3.3.35 グル {#3335-gru}



ゲートリカレントユニット(GRU)。 GRUエクステンションとバリアントはexGRUの名前で、マークされたパラメータ(外部)はexGRUに排他的です。 式は次のとおりです。



```text
f = Sigmoid; g = Tanh
r_t = f(x_t · W_r + h_{t-1} · R_r + Wb_r + Rb_r)
z_t = f(x_t · W_z + h_{t-1} · R_z + Wb_z + Rb_z)
h_t = g(x_t · W_h + (r_t ⊙ h_{t-1}) · R_h + Rb_h + Wb_h), (WRB = 0)
h_t = g(x_t · W_h + r_t ⊙ (h_{t-1} · R_h + Rb_h)) + Wb_h, (WRB = 1)
H_t = (1-z_t) ⊙ h_t + z_t ⊙ h_{t-1}
```



**入力**


- X:T1
  - 形状:&#91;seq&#95;length、batch&#95;size、input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
inputsize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- W:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、input&#95;size&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- R:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- B:T2
  - 形状:&#91;num&#95;directions、8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- シーケンス&#95;lens:T3 (任意)
  - 形状:&#91;batch&#95;size&#93;; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の複数のものでなければなりません。
    - 
- 初期&#95;h:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**出力**


- Y:T1
  - 形状:&#91;seq&#95;長さ、num&#95;方向、batch&#95;サイズ、hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;h:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**属性**


- リニア&#95;before&#95;reset:int
  - LBR の variant:1 (T)or0 (F) を選択します。
- 方向(外部):ひも
  - GRU処理方向を指定します。
  - 転送:GRUの処理
  - 逆:GRUの後方を処理します。
  - 二方向: 両方の方向で GRU を処理します。
- シーケンス&#95;size(外部):int
  - GRU入力の重なりを指定します。制限がない場合、4へのアライメントは推奨されます。
- hidden&#95;size(外部):int
  - GRUユニット内は非表示サイズ。制限なし、8へのアライメントが推奨されます。
- input&#95;layout (外部):int
  - 対応する入力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;sizeとhidend&#95;sizeは、このopの提供する必要があります。
  - snc: このレイアウトの入力形状は、&#91;seqs、batches、input&#95;size&#93;です。
  - (sn)c: このレイアウトの入力形状は、&#91;seqs&#42;batches、input&#95;size、1&#93;です。
- output&#95;layout (外部):int
  - 対応する出力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;size、hiden&#95;size、およびこのopの方向を渡す必要があります。
  - sbnc: このレイアウトの出力形状は、&#91;seqs、方向、バッチ、hidden&#95;size&#93;です。
  - (sn)c: このレイアウトの出力形状は、&#91;seqsbatches、directioninput&#95;size、1,1&#93;です。


**データ型制約**


- T1:float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.120 -->

#### 3.3.36 ギャザー {#3336-gather}



インデックスを使用して、指定された軸に沿って入力Xのエントリを選択し、それらを連結します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- インデックス:T2
  - 要素のインデックスを収集する; ランク = 1。


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int(センサー)


**属性**


- 軸線:int(センサー)
  - 軸線{0,1,2,3}
  - インデックスでアクセスした入力寸法を指定します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.121 -->

#### 3.3.37 Hardmaxの特長 {#3337-hardmax}



**出力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
axis=1,height∗width<16384;
```


- axis=3/‐1、channel※height&lt;16384;また、トランポーズの指定の限界の対象となる。
- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int
  - チャネルおよび幅に対応するhardmaxの軸線:1,3/‐1。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.122 -->

#### 3.3.38 LSTMの特長 {#3338-lstm}



長期短期記憶(LSTM) LSTM 拡張とバリアントは exLSTM という名前で、マークされているパラメータ(外部)は exLSTM に排他的です。 式は続きます:



```text
f = Sigmoid; g = Tanh; h = Tanh
i_t = f(x_t · W_i + h_{t-1} · R_i + Wb_i + Rb_i)
f_t = f(x_t · W_f + h_{t-1} · R_f + Wb_f + Rb_f)
c_t = f(x_t · W_c + h_{t-1} · R_c + Wb_c + Rb_c)
o_t = f(x_t · W_o + h_{t-1} · R_o + Wb_o + Rb_o)
C_t = f_t ⊙ C(t-1) + i_t ⊙ c_t
h_t = o_t ⊙ h(C_t)
```



**入力**


- X:T1
  - 形状:&#91;seq&#95;length、batch&#95;size、input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
inputsize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- W:T2
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、input&#95;size&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- R:T2
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- B:T2
  - 形状:&#91;num&#95;directions、8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- シーケンス&#95;lens:T2 (任意)
  - 形状:&#91;batch&#95;size&#93;; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の複数のものでなければなりません。
    - 
- 初期&#95;h:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- 初期&#95;c:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**出力**


- Y:T1
  - 形状:&#91;seq&#95;長さ、num&#95;方向、batch&#95;サイズ、hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;h:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;c:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**属性**


- 方向(外部):ひも
  - LSTM 処理方向を指定します。
  - 転送:LSTM の処理を転送します。
  - 逆:LSTM を後方に処理します。
  - 二方向: LSTM を両方の方向で処理します。
- シーケンス&#95;size(外部):int
  - LSTM入力のスパンサイズを指定します。制限なしですが、4へのアライメントは推奨されます。
- hidden&#95;size(外部):int
  - LSTMユニット内のサイズは、制限なしですが、8へのアライメントは推奨されます。
- proj&#95;size(外部):int
  - proj&#95;size 投影用; projsize 設計図&#91;0,hiddensize&#93;
  - 現在0に制限されているため、まだプロジェクションはサポートされていません。
- input&#95;forget(外部):int
  - cifg variant:1(T)or0(F) を選択します。現在 0 に制限されているため、まだサポートされていません。
- has&#95;projection(外部):int
  - 投影の変形:1(T)or0(F)。現在0に制限されているため、まだサポートされていません。
- input&#95;layout (外部):int
  - 対応する入力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;sizeとhidend&#95;sizeは、このopの提供する必要があります。
  - snc: このレイアウトの入力形状は、&#91;seqs、batches、input&#95;size&#93;です。
  - (sn)c: このレイアウトの入力形状は、&#91;seqs&#42;batches、input&#95;size、1&#93;です。
- output&#95;layout (外部):int
  - 対応する出力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;size、hiden&#95;size、およびこのopの方向を渡す必要があります。
  - sbnc: このレイアウトの出力形状は、&#91;seqs、方向、バッチ、hidden&#95;size&#93;です。
  - (sn)c: このレイアウトの出力形状は、&#91;seqsbatches、directioninput&#95;size、1,1&#93;です。


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:int32(センサー)
- T4:float(スカラー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.125 -->

#### 3.3.39 最高 {#3339-max}



入力テンソルの要素を最大に計算します。



**入力**


- A:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.126 -->

#### 3.3.40 マル {#3340-mul}



多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ乗算(C=A&#42;B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)


<!-- PDF p.126 -->

#### 3.3.41 ムルレル {#3341-mulrelu}



溶融モールとレル計算、C=Relu(A&#42;B)。



**入力**


- 同じようにMul。


**出力**


- 同じようにMul。


**その他サポート**


- 多芯連携:対応


<!-- PDF p.127 -->

#### 3.3.42 パッド {#3342-pad}



それぞれの軸(パッド)、モード(モード)、定数値(constant&#95;value)の先頭/エンドのパディング値の10代のデータを、生成し、パットされたテンソル(出力)を生成します。



**入力**


- データ:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- パッド:T2
  - 形状: &#91; バッチ &#95; スタート, チャンネル &#95; 開始、高さ &#95; 開始、幅 &#95; 開始、バッチ &#95; 終了, チャン·ネル &#95; 終了、高さ &#95; 端、幅 &#95; 終了 &#93;
- 定数&#95;value(任意):T3
  - 形状:&#91;1&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)
- T3:float(スカラー)、int8(スカラー)、float16(スカラー)


**属性**


- mode:string (デフォルト定数)
  - 支えられたモード:定数、反映して下さい。
    - constant: unrestricted.


```text
reflectchannel∈(0,8192],height∈(0,8192],width∈(0,8176]
```


- 


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.128 -->

#### 3.3.43 MaxPoolの特長 {#3343-maxpool}



MaxPool は入力の tensor X を消費し、カーネルのサイズ、ストライド サイズおよびパッドの長さに従って最大 プールを適用します。 それはカーネルによって決定される入力の 10sor の最高の上りを計算し、出力の tensor Y により下げます。 出力空間形状は、明示的なパディング (パッド) か自動パディング (auto&#95;pad) が使用されるかどうかによって異なります。 explicit Padding だけはここに使用されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;
- ストレージ&#95;order:int64&#91;&#93;
  - 優先保存注文:0.


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.129 -->

#### 3.3.44 GlobalMaxPoolの特長 {#3344-globalmaxpool}



GlobalMaxPool は入力テンソル X をとり、各チャネル内の値に最大プールを適用します。 これは、入力の空間寸法に等しい kernel&#95;shape と MaxPool と同等です。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.130 -->

#### 3.3.45 平均プール {#3345-averagepool}



平均プールは入力テンソルXを消費し、カーネルサイズ、ストライドサイズ、パッド長さに応じて平均プールを適用します。 これは、カーネルとダウンサンプルによって決定される入力テンソルのサブセットですべての値が、さらに処理のために出力テンソルYに分類されます。 出力空間形状は、明示的なパディング(パッド)か自動パディング(オート&#95;pad)が使用されるかどうかによって異なります。 明示的なパディングのみがここに使用されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.131 -->

#### 3.3.46 GlobalAveragePool(グローバルアヴァレージプール) {#3346-globalaveragepool}



GlobalAveragePool は、入力テンソル X の各チャネル内で値に平均プールを適用します。 これは、入力テンソルの空間寸法と等しいKernel&#95;shape と同等のAveragePoolを同等にします。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.132 -->

#### 3.3.47 プー {#3347-pow}



```text
Z =XY
```



露出:入力データ(テンソル)と指数関数をとり、出力データ(テンソル)を生成します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- Y:T2
  - 形状:&#91;1&#93;
    - Currently supports only 0,1,2,3,0.5,‑0.5.


**出力**


- Z:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int8(センサー)、int32(センサー)、int64(センサー)、float16(センサー)、float(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.132 -->

#### 3.3.48 巻き {#3348-relu}



負の入力センサー値をゼロに設定します。正の値が変更されずに残されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.133 -->

#### 3.3.49 クリップ/ReLU6 {#3349-cliprelu6}



クリップ入力センサーは、&#91;0,6&#93;に値します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.133 -->

#### 3.3.50 PReluの特長 {#3350-prelu}



学習可能なパラメータで負の入力センサー値をスケールアップ。正の値が変更されないまま。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**属性**


- 斜面: PRelu係数。
  - 次元Cに沿って単一のスカラーまたは係数のみがサポートされています。


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.134 -->

#### 3.3.51 リーキール {#3351-leakyrelu}



固定比で負の入力センサー値をスケールアップ。正の値が変更されないまま。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.135 -->

#### 3.3.52 形 {#3352-reshape}



入力データやエレメント数を変更することなく、指定した形状のテンソルを返します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 形状:int
  - 出力のテンソル形状を指定します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.135 -->

#### 3.3.53 再サイズ {#3353-resize}



入力テンソルのサイズを変更します。一般的に、各出力値は入力テンソルの近距離(サンプリング位置)の重み平均として計算されます。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- roi(任意):T2
  - 現在サポートされていない
- スケール(任意):T2
  - 各次元に沿ってスケール要因の配列。
- サイズ(任意):T3
  - 出力テンソルのターゲットサイズ。


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:int64(センサー)


**属性**


- antialias:int (デフォルト 0)
  - 設定はサポートされていない。
- 軸線:int&#91;&#93;
  - 設定はサポートされていない。
- 座標&#95;transformation&#95;mode:strings (デフォルト「half&#95;pixel」)
  - 現在、ハーフ&#95;ピクセル、ピトルチ&#95;half&#95;ピクセルとアライメント&#95;cornersのみをサポートしています。
- cubic&#95;coeff&#95;a:float (デフォルト ‐0.75)
  - 設定はサポートされていない。
- 除外する&#95;outside:int (デフォルト 0)
  - 設定はサポートされていない。
- extrapolation&#95;value:float (デフォルト 0)
  - 設定はサポートされていない。
- keep&#95;aspect&#95;ratio&#95;policy:strings (デフォルトは「ストレッチ」)
  - 設定はサポートされていない。
- mode:strings (デフォルトは「nearest」)
  - 現在、最も近い線形のみが構成可能です。
- close&#95;mode:strings (デフォルトでは"round&#95;prefer&#95;floor")
  - 設定はサポートされていない。


サポート: 現在、整数因子2〜8で、幅と高さの整数のみがサポートされます。入力(1,c,1,1)は(1,c,h,w)に拡大することができます。



<!-- PDF p.136 -->

#### 3.3.54 スライス {#3354-slice}



NumPy のスライシングと同じルールを使用して、現在のベクトルのスライスを取得します。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- 開始:int(センサー)
  - スライス開始位置:制限なし。
- 終了:int(センサー)
  - スライス終了位置:制限なし。
- axes:int(センサー)
  - スライス軸選択:任意の軸 0〜3; 複数の軸を同時に選択することができます。
- ステップ:int(センサー)
  - スライスした軸に沿ってステップを選択します。
  - ときの高さ&#42;width==1&amp;&amp;channel%subc=0&amp;&amp;starts&#91;1&#93;%subc==0&amp;&amp;end&#91;1&#93;%subc==0&amp;&amp;steps&#91;1&#93;&lt;=subc、ステップはより異なる場合があります。 それ以外の場合は、SliceOPはNPUでのみステップ=&#91;1,1,1,1&#93;で実行します。


<!-- PDF p.137 -->

#### 3.3.55 ソフトマックス {#3355-softmax}



この演算子は、入力の正規化指数を計算します。



```text
Softmax(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;、トランク仕様制限の対象。


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int
  - softmax 軸線:1,3、チャネルおよび幅に対応する。


<!-- PDF p.138 -->

#### 3.3.56 exSoftmax13 {#3356-exsoftmax13}



この演算子は、入力の正規化指数を計算します。



```text
exSoftmax13(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;、トランク仕様制限の対象。


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int64
  - softmax 軸線:1,3、チャネルおよび幅に対応する。


<!-- PDF p.138 -->

#### 3.3.57 exSoftmaxMask {#3357-exsoftmaxmask}



この演算子は、入力の正規化指数を計算します。



```text
input(x, mast_t, mask_value) =
  x + (mast_t - 1) * inf   if mask_value = 0
  x + mast_t * (-inf)      elif mask_value = 1
exSoftmaxMask(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;、トランク仕様制限の対象。
- マスク(任意):T1
  - 形状:&#91;1、チャネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 
- 幅:・軸=1、制限なし;


```text
· axis=3/‑1,width∈(0,8192]
```



**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int64
  - softmax 軸線:1,3、チャネルおよび幅に対応する。
- マスク&#95;value:int64
  - マスキングが必要な値:0,1.


<!-- PDF p.139 -->

#### 3.3.58 分割 {#3358-split}



ベクトルを num&#95;outputs ベクトルに分割し、そのサイズを軸線に沿って分割します。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - num&#95;outputs で決定した 1 つ以上の出力ベクトル。
  - 形状:分割で決定。
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- 軸線:int
  - 軸線{0,1,2,3}
- num&#95;outputs:int
- 分割:int(センサー)


<!-- PDF p.140 -->

#### 3.3.59 サブ {#3359-sub}


- 多方向性NumPyスタイルの放送をサポートする、要素的にバイナリの減算(C=A‐B)を実行します。


**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)


<!-- PDF p.140 -->

#### 3.3.60 タイル {#3360-tile}



指定されたテンソルをタイルでタイル張り、NumPyタイルなどの放送なしで指示します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 繰り返し:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)


<!-- PDF p.141 -->

#### 3.3.61 トランスポーズ {#3361-transpose}



入力テンソルをトランスポーズします。



**入力**


- X:T1
  - 形状:&#91;n1、c1、h1、w1&#93;
    - See the attribute list for detailed constraints.
  - 定量化サポート
    - per‑layer


**出力**


- Y:T1,T2
  - 形状:&#91;n2、c2、h2、w2&#93;
    - See the attribute list for detailed constraints.
  - 定量化サポート
    - per‑layer


**属性**


- perm, 割込み軸の順序: 各パーマのフォローのための制約 (p=268435456,q=65536).
  - perm=&#91;0、1,2,3&#93;
    - Unrestricted
  - パーマ=&#91;0,1,3,2&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - パーマ=&#91;0、2、3、1&#93;
    - T1:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;16
    - T2:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;8
  - パーマ=&#91;0、2,1,3&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
  - perm=&#91;0、3、1,2&#93;
    - T1,T2:h1&#42;w1&lt;p,w1&lt;8192,h1&#42;c1&lt;p
  - パーマ=&#91;0、3,2,1&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;16
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;8
  - パーマ=&#91;1,0,2,3&#93;
    - T1:h1&#42;w1&lt;16&#42;p,n1&lt;8192,h1&#42;w1&lt;p
    - T2:h1&#42;w1&lt;8&#42;p,n1&lt;8192,h1&#42;w1&lt;p
  - パーマ=&#91;1,0,3,2&#93;
    - T1:h1%16=0,c1&#42;h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,c1&#42;h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - パーマ=&#91;1,2,0,3&#93;
    - T1:n1&#42;w1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p,w1%16=0
    - T2:n1&#42;w1&lt;p&#42;8,c1&#42;h1&#42;w1p,w1%8=0
  - perm=&#91;1,2,3,0&#93;
    - T1:h1&#42;w1&lt;p,n1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p&#42;16,n1&#42;w1&lt;p&#42;16
    - T2:h1&#42;w1&lt;p,n1&lt;p&#42;8,c1&#42;h1&#42;w1&lt;p&#42;8,n1&#42;w1&lt;p&#42;8
  - パーマ=&#91;1,3,0,2&#93;
    - T1:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%16=0
    - T2:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%8=0
  - パーマ=&#91;1,3,2,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%8=0
  - perm=&#91;2,1,0,3&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p
  - パーマ=&#91;2,1,3,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;16,c1&lt;8192,n1&#42;w1%4=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;8,c1&lt;8192,n1&#42;w1%4=0
  - パーマ=&#91;2,0,3,1&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p
  - パーマ=&#91;2,0,1,3&#93;
    - T1:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%16=0
    - T2:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%8=0
  - perm=&#91;2,3,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%8=0
  - パーマ=&#91;2,3,0,1&#93;
    - T1,T2:h1&#42;w1&lt;8192,n1&#42;c1&lt;p
  - パーマ=&#91;3,0,2,1&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%8=0
  - perm=&#91;3、0、1,2&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%8=0
  - パーマ=&#91;3,2,0,1&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;c1&#42;w1&lt;p
  - パーマ=&#91;3,2,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;16,h1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;8,h1%8=0
  - パーマ=&#91;3、1,0、2&#93;
    - T1,T2:h1&#42;w1&lt;p,c1&#42;w1&lt;8192,n1&#42;h1&lt;p
  - パーマ=&#91;3、1,2、0&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;h1&lt;p,n1&#42;c1&#42;w1&lt;p


**データ型制約**


- T1:int8(センサー)
- T2:int16(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.143 -->

#### 3.3.62 ジグモイド {#3362-sigmoid}



出力テンソルを生成するために、入力テンソルにy=1/(1+exp(-x))要素を付加します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.144 -->

#### 3.3.63 タン {#3363-tanh}



各入力テンソル要素のハイパーボリックのtangentを計算します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.144 -->

#### 3.3.64 ソフトプラス {#3364-softplus}



Softplus 要素を、y=ln(exp(x)+1) に指定します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.144 -->

#### 3.3.65 ハードシグマノイド {#3365-hardsigmoid}



y=max(0,min(1,alpha&#42;x+beta)) を入力テンソルに指定して出力テンソルを生成します。



```text
alpha=1/6，beta=0.5
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.145 -->

#### 3.3.66 ハードスウェーデン {#3366-hardswish}



回答 HardSwish 要素単位:y = x &#42; max(0, min(1, alpha &#42; x + beta)) = x &#42; HardSigmoid&lt;alpha,beta&gt;(x), alpha=1/6,beta=0.5.



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.145 -->

#### 3.3.67 の Elu {#3367-elu}



は、f(x)=alpha&#42;(exp(x)-1.)forx&lt;0,f(x)=xforx&gt;=0要素をそれぞれ出力のテンソルを、alpha=1で生成します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.146 -->

#### 3.3.68 exSwish {#3368-exswish}



ジグモイドリニアユニットの要素を同様に適用します。スウィッシュはSiLUとも呼ばれます:y=x&#42;sigmoid(x)。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.146 -->

#### 3.3.69 exMish {#3369-exmish}



返信 誤り(x)=x &#42; タン(softplus (x))=x &#42; tanh(ln(1+e^{x}))) は、出力のテンソルを生成するために、入力テンソルに要素的に要素を生成します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.146 -->

#### 3.3.70 exGelu {#3370-exgelu}



y =x•Φ(x) を入力テンソルに指定して出力テンソルを生成する。 Φ(x)がtanhにセットされるとき、



```text
y = 0.5 * x * (1 + Tanh(sqrt(2/π) * (x + 0.044715 * x^3)))
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.147 -->

#### 3.3.71 どこ {#3371-where}



マスク&#95;tensor によると x&#95;tensor または y&#95;tensor から値を選択します。真は対応する x&#95;tensor 値を選択します。そうしないと y&#95;tensor 値。



**入力**


- マスク&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.
- x&#95;tensor:&#42;T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.
- y&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.


**出力**


- 出力:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:bool (センサー)
- T2:int8(センサー)、float16(センサー)


<!-- PDF p.148 -->

#### 3.3.72 exGlu {#3372-exglu}



ゲートリニアユニット機能。入力行列の先頭半分とbは2番目のハーフです。



```text
GLU(a,b)=a⊗σ(b)
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル/2、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- axis:int(デフォルト=1)
  - 入力を分割する寸法。
  - 制約: 1 だけをサポート


<!-- PDF p.148 -->

#### 3.3.73 exMatMul {#3373-exmatmul}



マトリックスの乗算



```text
Y =
  A · B + C   if c_type = "add"
  A · B * C   if c_type = "mul"
```



**入力**


- A:T1
  - 形状:&#91;b、k、1、n&#93;
    - k ∈(0,8192&#93;
  - 定量化サポート
    - per‑layer
- B:T1
  - 形状:&#91;b、k、1、m&#93;
  - 定量化サポート
    - per‑layer
- C (任意):T1、T2
  - 形状:&#91;b、n、1、m&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- Y:T1
  - 形状:&#91;b、n、1、m&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)


**属性**


- c&#95;type:strings(デフォルト「追加」)
  - 追加またはマルチプルするかどうかを指定するには、C を追加または mul を選択します。


<!-- PDF p.149 -->

#### 3.3.74 exNorm {#3374-exnorm}



データの入力に正規化を適用します。 現在、レイヤNormlization、RMSNormlization、MeanVarianceNormalizationをサポートしています。



```text
LayerNorm(x) = (x - µ) / sqrt(σ^2 + ϵ) · W + B
RMSNorm(x) = x / sqrt(RMS^2 + ϵ) · W + B
MeanVarianceNorm(x) = (x - µ) / sqrt(Variance + ϵ) · W + B
```



ここにxは入力ベクトルです。μとσ2は入力ベクトルの意味と分散です。



```text
µ = (1/H) Σ_{i=1}^{H} x_i
σ^2 = (1/H) Σ_{i=1}^{H} (x_i - µ)^2
```



RMS は入力ベクトルの根本的な意味の正方形です:



```text
RMS = sqrt((1/H) Σ_{i=1}^{H} (x_i)^2)
```



変異は入力ベクトルの同等な分散です:



```text
Variance = (1/H) Σ_{i=1}^{H} (x_i)^2 - µ^2
```



εはゼロで分割を防ぐ小型値です。WとBはオプションのパラメータです。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
- W (任意):T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
- B (任意):T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:float16(センサー)


**属性**


- epsilon:float(デフォルト1e-05)
  - 分割を0で防止するために使用されるエプシロン値。
- モード:string
  - レイヤー、rms、および平均&#95;varの3つの選択可能な正規化モードをサポートします。
- 軸:int64&#91;&#93; (デフォルト&#91;1&#93;)
  - 正規化軸: 現在 &#91;1&#93; と &#91;1,2,3&#93; のみがサポートされています。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.151 -->

#### 3.3.75 exSDPAttention {#3375-exsdpattention}



クエリ、キーと値の間のドットプロダクティブの注意(SDPA)を計算します。



**入力**


- クエリ:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- キー:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 値:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- マスク(任意):T1、T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Broadcasting along any dimension is supported by default.
    - With FA enabled, only &#91;b,c,1,1&#93;,&#91;1,c,1,1&#93; and &#91;1,c,h,w&#93; are supported.
- スケール(任意):T3


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


**その他サポート**


- FlashAttentionV2(FA): 対応
  - https://arxiv.org/abs/2307.08691. 内部ループをキャッシュで加速し、帯域幅の使用率を削減するが、モデルサイズを増加させる; シナリオやモデルに応じてこれを有効にするかどうかを選択します。
  - RKNPU ドライバーバージョン&gt;=0.8.8
  - RKNPUランタイムライブラリ(librknnrt.so)バージョン&gt;=2.0.0
  - 対応データタイプ:float16


<!-- PDF p.152 -->

#### 3.3.76 exWindow {#3376-exwindow}



exWindow は、swin&#95;transformer の window&#95;partition と window&#95;reverse から派生します。元の紙では、入力機能は window&#95;size×window&#95;size の非重複ウィンドウに分割されます。入力および出力機能は 4 次元形状、高さと幅の両方で分割する必要があります。PyTorch の実装は次のとおりです。



```text
def window_partition(x, window_size):
  """
  Args:
    x: (B, C, H, W)
    window_size (int): window size
  Returns:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
  """
  B, C, H, W = x.shape
  x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
  windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size*window_size)
  return windows
def window_reverse(windows, window_size, H, W):
  """
  Args:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
    window_size (int): Window size
    H (int): Height of image
    W (int): Width of image
  Returns:
    x: (B, C, H, W)
  """
  B,C,_,_ = windows.shape
  x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
  x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
  return x
```



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- モード:string
  - 支えられたモード:仕切り、逆、仕切り&#95;num&#95;first。
    - partition: see the window&#95;partition implementation.
    - reverse: see the window&#95;reverse implementation.
    - partition&#95;num&#95;first differs from partition in that its H,W are divided according to num&#95;windows, whereas partition divides H,W according to window&#95;sizes.
- window&#95;sizes:listofints の一覧
  - 2次元ウィンドウサイズベクトル、各ウィンドウの高さと幅を定義します。各ウィンドウ内の注意計算と機能抽出は、このサイズを使用します。
- num&#95;windows:listofintsの
  - 2次元ウィンドウ数のベクトル、入力機能高さと幅が分割されるウィンドウ数を定義します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.154 -->

### 3.4 RV1103/RV1106 {#34-rv1103rv1106}



<!-- PDF p.154 -->

#### 3.4.1 追加 {#341-add}



多方向性NumPyスタイルの放送をサポートする、要素的にバイナリー追加(C=A+B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:float(constTensor)


<!-- PDF p.154 -->

#### 3.4.2 追加Relu {#342-addrelu}



溶断添加と溶融計算、C=Relu(A+B)。



**入力**


- 同じように追加します。


**出力**


- 同じように追加します。


**その他サポート**


- 多芯連携:対応


<!-- PDF p.155 -->

#### 3.4.3 バッチノーマライズ {#343-batchnormalization}



https://arxiv.org/abs/1502.03167.で記述されているように入力のテンソルへのバッチ正規化をです



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- epsilon:float (デフォルト=1e‐5)
  - 分割を0で防止するために標準偏差で割った時に、実値が加算されます。
  - エスプレッソ(0,∞&#93;)
- モーメント:フロート
  - トレーニング中に使われる移動平均パラメータ。


<!-- PDF p.155 -->

#### 3.4.4 のコンキャット {#344-concat}



軸に沿ってベクトルを1つのベクトルに連結します。軸以外のすべてのベクトル寸法は一致しなければなりません。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- axisint64の特長
  - 軸線{0,1,2,3}


<!-- PDF p.156 -->

#### 3.4.5 導入 {#345-convolution}



コンセプト



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1,31&#93;
  - ダイアレーション&#95;wの円錐&#91;1,31&#93;


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.157 -->

#### 3.4.6 奥行きの進化 {#346-depthwiseconvolution}



深さ方向分離可能な汚染



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,8]
```


- 


```text
kernel_w∈[1,8]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.158 -->

#### 3.4.7 汚染のRelu {#347-convolutionrelu}



溶断コンボリューションとレル計算、出力=Relu(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.158 -->

#### 3.4.8 結節クリップ {#348-convolutionclip}



溶断したコンボリューションおよびクリップ計算、Output=Clip(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.158 -->

#### 3.4.9 汚染PRelu/LeakyRelu {#349-convolutionpreluleakyrelu}



溶断したコンボリューションとPRelu/LeakyRelu計算、出力 = PRelu(Conv(Input)))または出力 =



LeakyRelu(Conv(Input)) の仕様



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.158 -->

#### 3.4.10 進化追加 {#3410-convolutionadd}



溶断したコンボリューションと計算、Output=Add(Conv(Input0)、Input1)を追加します。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.158 -->

#### 3.4.11 進化シグマイド {#3411-convolutionsigmoid}



溶断コンボリューションとシグマイド計算、出力=シグマイド(コンブ(入力))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.158 -->

#### 3.4.12 導入タン {#3412-convolutiontanh}



溶断したコンボリューションとタン計算、出力=タン(コンブ(インプット))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.159 -->

#### 3.4.13 進化Softplus {#3413-convolutionsoftplus}



溶断したコンボリューションとソフトプラス計算、Output=Softplus(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.159 -->

#### 3.4.14 進化ハードシグマイド {#3414-convolutionhardsigmoid}



溶断コンボリューションとハードシグマイド計算、出力=ハードシグマイド(コンブ(入力)))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.159 -->

#### 3.4.15 進化ハードスウェーデン {#3415-convolutionhardswish}



溶断したコンボリューションとハードスウィッシュ計算、Output=HardSwish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.159 -->

#### 3.4.16 の汚染 {#3416-convolutionelu}



溶断コンボリューションと溶融計算、出力=Elu(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.159 -->

#### 3.4.17 進化スウェーデン {#3417-convolutionswish}



溶断したコンボリューションとスウィッシュ計算、Output=Swish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.159 -->

#### 3.4.18 進化ミッシュ {#3418-convolutionmish}



溶断したコンボリューションとミッシュ計算、Output=Mish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.159 -->

#### 3.4.19 進化追加Relu {#3419-convolutionaddrelu}



溶断したコンボリューション、追加および溶融計算、Output=Relu(Conv(Input0)、Input1)。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.160 -->

#### 3.4.20 円筒 {#3420-convtranspose}



トランスポーズの関与



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. In addition, the first-layer input


幅は制約を受けている。モデル入力の指示を参照してください。



```text
- **量化支持**
  - per-layer
```


- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;h の餌&#91;1、8&#93;
  - ストライド&#95;w 受託者&#91;1,8&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)。 パッドを設定する場合、次のサポートされていないことに注意してください。: カーネル&#95;h&#42;dilations&#95;h-dilations&#95;h‐pads&#95;top&lt;0; カーネル&#95;W&#42;dilations&#95;w‐dilations&#95;w-pad&#95;left&lt;0; stride&#95;H&#42; (高さ1-1) - パッド&#95;top+1&lt;output&#95;h; stride&#95;W&#42; (幅-1) - パッド&#95;left+1&lt;output&#95;w。
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
  - グループ: 1 だけサポートされます。num&#95;output は num&#95;input=num&#95;output だけなら、サポートされます。
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;
  - ダイアレーションが1,1と異なる場合、カーネル=(1,1)のみがサポートされています。


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.161 -->

#### 3.4.21 ConvTranposeRelu {#3421-convtranposerelu}



溶断コンボトランポーズとレル計算、出力=Relu(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.161 -->

#### 3.4.22 ConvTranposeClip(コンブ) {#3422-convtranposeclip}



溶断コンボトランポーズとクリップの計算、Output=Clip(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.161 -->

#### 3.4.23 ConvTranposePRelu/LeakyRelu {#3423-convtranposepreluleakyrelu}



溶融コンボトランポーズとPRelu/LeakyRelu計算、Output=PRelu(ConvTranpose(Input))またはOutput=



LeakyRelu(ConvTranpose(Input)) の使い方



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.161 -->

#### 3.4.24 ConvTranposeAdd の特長 {#3424-convtranposeadd}



溶断コンボトランポーズと計算の追加、出力=追加(ConvTranpose(Input0)、入力1)。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.161 -->

#### 3.4.25 コーントランポーズシグマイド {#3425-convtranposesigmoid}



溶断コンボトランポーズとシグマイド計算、出力=シグマイド(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.162 -->

#### 3.4.26 コーントランポーズタン {#3426-convtranposetanh}



溶融コンボトランポーズとタン計算、Output=タン(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.162 -->

#### 3.4.27 ConvTranposeSoftplus {#3427-convtranposesoftplus}



溶断コンボトランポーズとソフトプラス計算、Output=Softplus(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.162 -->

#### 3.4.28 コーントランポーズハードシグマイド {#3428-convtranposehardsigmoid}



溶断コンボトランポーズとハードシグマイド計算、出力=ハードシグマイド(ConvTranpose(Input))。



<!-- PDF p.162 -->

#### 3.4.29 コーントランポーズハードスウィッシュ {#3429-convtranposehardswish}



溶断コンボトランポーズとハードスウィッシュ計算、Output=HardSwish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.162 -->

#### 3.4.30 ConvTranposeElu の {#3430-convtranposeelu}



溶断コンボトランポーズと溶融計算、出力=Elu(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.162 -->

#### 3.4.31 コーントランポーズスウェーデン {#3431-convtranposeswish}



溶断コンボトランポーズとスウィッシュ計算、Output=Swish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.162 -->

#### 3.4.32 コーンプラノマッシュ {#3432-convtranposemish}



溶断コンボトランポーズとミッシュ計算、Output=Mish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.163 -->

#### 3.4.33 ダイバーシティ {#3433-div}



多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ分割(C=A/B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:float(constTensor)


<!-- PDF p.163 -->

#### 3.4.34 拡大 {#3434-expand}



numpy.array(input) に似ている、与えられた形状と放送ルールを使用して入力テンソルをブロードキャストします。 &#42;numpy.ones(shape): 寸法は右揃えです。 各対応する寸法のペアは等しくなければならないか、それらのいずれかでなければなりません。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 形状:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:int64(センサー)


放送制約


- &#91;b,c,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,1,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,c,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,1,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,c,1,1&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;,w ∈&#91;1,8192&#93;


<!-- PDF p.164 -->

#### 3.4.35 Hardmaxの {#3435-hardmax}



**出力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∗height∗width<=8192
```


- axis=1,height※width&lt;16384, 高さ※幅は1以上8以上
- 
- axis=3/‐1、チャンネル ⋅ &lt; 16384, チャンネル ⋅ *1 以上のチャネル *3 または 8 を超えるチャネル 。また、トランポーズの制限に従う。


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int
  - チャネルおよび幅に対応するhardmaxの軸線:1,3/‐1。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.165 -->

#### 3.4.36 LSTMの特長 {#3436-lstm}



長期短期記憶(LSTM) LSTM 拡張とバリアントは exLSTM という名前で、マークされているパラメータ(外部)は exLSTM に排他的です。 式は続きます:



```text
f = Sigmoid; g = Tanh; h = Tanh
i_t = f(x_t · W_i + h_{t-1} · R_i + Wb_i + Rb_i)
f_t = f(x_t · W_f + h_{t-1} · R_f + Wb_f + Rb_f)
c_t = f(x_t · W_c + h_{t-1} · R_c + Wb_c + Rb_c)
o_t = f(x_t · W_o + h_{t-1} · R_o + Wb_o + Rb_o)
C_t = f_t ⊙ C(t-1) + i_t ⊙ c_t
h_t = o_t ⊙ h(C_t)
```



**入力**


- X:T1
  - 形状:&#91;seq&#95;length、batch&#95;size、input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
inputsize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- W:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、input&#95;size&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- R:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- B:T2
  - 形状:&#91;num&#95;directions、8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- シーケンス&#95;lens:T3 (任意)
  - 形状:&#91;batch&#95;size&#93;; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の複数のものでなければなりません。
    - 
- 初期&#95;h:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- 初期&#95;c:T3(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**出力**


- Y:T1
  - 形状:&#91;seq&#95;長さ、num&#95;方向、batch&#95;サイズ、hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;h:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;c:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**属性**


- 方向(外部):ひも
  - LSTM 処理方向を指定します。
  - 転送:LSTM の処理を転送します。
  - 逆:LSTM を後方に処理します。
  - 二方向: LSTM を両方の方向で処理します。
- シーケンス&#95;size(外部):int
  - LSTM入力のスパンサイズを指定します。制限なしですが、4へのアライメントは推奨されます。
- hidden&#95;size(外部):int
  - LSTMユニット内のサイズは、制限なしですが、8へのアライメントは推奨されます。
- proj&#95;size(外部):int
  - proj&#95;size 投影用; projsize 設計図&#91;0,hiddensize&#93;
  - 現在0に制限されているため、まだプロジェクションはサポートされていません。
- input&#95;forget(外部):int
  - cifg variant:1(T)or0(F) を選択します。現在 0 に制限されているため、まだサポートされていません。
- has&#95;projection(外部):int
  - 投影の変形:1(T)or0(F)。現在0に制限されているため、まだサポートされていません。
- input&#95;layout (外部):int
  - 対応する入力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;sizeとhidend&#95;sizeは、このopの提供する必要があります。
  - snc: このレイアウトの入力形状は、&#91;seqs、batches、input&#95;size&#93;です。
  - (sn)c: このレイアウトの入力形状は、&#91;seqs&#42;batches、input&#95;size、1&#93;です。
- output&#95;layout (外部):int
  - 対応する出力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;size、hiden&#95;size、およびこのopの方向を渡す必要があります。
  - sbnc: このレイアウトの出力形状は、&#91;seqs、方向、バッチ、hidden&#95;size&#93;です。
  - (sn)c: このレイアウトの出力形状は、&#91;seqsbatches、directioninput&#95;size、1,1&#93;です。


**データ型制約**


- T1:int8(センサー)
- T2:int32(センサー)
- T3:int(スカラー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.168 -->

#### 3.4.37 最高 {#3437-max}



入力テンソルの要素を最大に計算します。



**入力**


- A:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.169 -->

#### 3.4.38 分 {#3438-min}



入力テンソルの要素を最小限に計算します。



**入力**


- A:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.169 -->

#### 3.4.39 ムル {#3439-mul}



多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ乗算(C=A&#42;B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:float(constTensor)


<!-- PDF p.170 -->

#### 3.4.40 MulReluの {#3440-mulrelu}



溶融モールとレル計算、C=Relu(A&#42;B)。



**入力**


- 同じようにMul。


**出力**


- 同じようにMul。


**その他サポート**


- 多芯連携:対応


<!-- PDF p.170 -->

#### 3.4.41パッド {#3441-pad}



それぞれの軸(パッド)、モード(モード)、定数値(constant&#95;value)の先頭/エンドのパディング値の10代のデータを、生成し、パットされたテンソル(出力)を生成します。



**入力**


- データ:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- パッド:T2
  - 形状: &#91; バッチ &#95; スタート, チャンネル &#95; 開始、高さ &#95; 開始、幅 &#95; 開始、バッチ &#95; 終了, チャン·ネル &#95; 終了、高さ &#95; 端、幅 &#95; 終了 &#93;
- 定数&#95;value(任意):T3
  - 形状:&#91;1&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:int64(センサー)
- T3:float(スカラー)、int8(スカラー)、float16(スカラー)


**属性**


- mode:string (デフォルト定数)
  - 支えられたモード:定数、反映して下さい。
    - constant: unrestricted.


```text
reflectchannel∈(0,8192],height∈(0,8192],width∈(0,8176]
```


- 


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.171 -->

#### 3.4.42 MaxPoolの特長 {#3442-maxpool}



MaxPool は入力の tensor X を消費し、カーネルのサイズ、ストライド サイズおよびパッドの長さに従って最大 プールを適用します。 それはカーネルによって決定される入力の 10sor の最高の上りを計算し、出力の tensor Y により下げます。 出力空間形状は、明示的なパディング (パッド) か自動パディング (auto&#95;pad) が使用されるかどうかによって異なります。 explicit Padding だけはここに使用されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;
- ストレージ&#95;order:int64&#91;&#93;
  - 優先保存注文:0.


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.172 -->

#### 3.4.43 GlobalMaxPoolの特長 {#3443-globalmaxpool}



GlobalMaxPool は入力テンソル X をとり、各チャネル内の値に最大プールを適用します。 これは、入力の空間寸法に等しい kernel&#95;shape と MaxPool と同等です。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.173 -->

#### 3.4.44 平均プール {#3444-averagepool}



平均プールは入力テンソルXを消費し、カーネルサイズ、ストライドサイズ、パッド長さに応じて平均プールを適用します。 これは、カーネルとダウンサンプルによって決定される入力テンソルのサブセットですべての値が、さらに処理のために出力テンソルYに分類されます。 出力空間形状は、明示的なパディング(パッド)か自動パディング(オート&#95;pad)が使用されるかどうかによって異なります。 明示的なパディングのみがここに使用されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.174 -->

#### 3.4.45 グローバル平均プール {#3445-globalaveragepool}



GlobalAveragePool は、入力テンソル X の各チャネル内で値に平均プールを適用します。 これは、入力テンソルの空間寸法と等しいKernel&#95;shape と同等のAveragePoolを同等にします。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.175 -->

#### 3.4.46 パン {#3446-pow}



```text
Z =XY
```



露出:入力データ(テンソル)と指数関数をとり、出力データ(テンソル)を生成します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- Y:T2
  - 形状:&#91;1&#93;
    - Currently supports only 0,1,2,3,0.5,‑0.5.


**出力**


- Z:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int8(センサー)、int32(センサー)、int64(センサー)、float16(センサー)、float(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.176 -->

#### 3.4.47 巻き {#3447-relu}



負の入力センサー値をゼロに設定します。正の値が変更されずに残されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.176 -->

#### 3.4.48 クリップ/ReLU6 {#3448-cliprelu6}



クリップ入力センサーは、&#91;0,6&#93;に値します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.177 -->

#### 3.4.49 プルー {#3449-prelu}



学習可能なパラメータで負の入力センサー値をスケールアップ。正の値が変更されないまま。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**属性**


- 斜面: PRelu係数。
  - 次元Cに沿って単一のスカラーまたは係数のみがサポートされています。


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.178 -->

#### 3.4.50 リーキール {#3450-leakyrelu}



固定比で負の入力センサー値をスケールアップ。正の値が変更されないまま。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.178 -->

#### 3.4.51 形容 {#3451-reshape}



入力データやエレメント数を変更することなく、指定した形状のテンソルを返します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 形状:int
  - 出力のテンソル形状を指定します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.179 -->

#### 3.4.52 のサイズ {#3452-resize}



入力テンソルのサイズを変更します。一般的に、各出力値は入力テンソルの近距離(サンプリング位置)の重み平均として計算されます。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- roi(任意):T2
  - 現在サポートされていない
- スケール(任意):T2
  - 各次元に沿ってスケール要因の配列。
- サイズ(任意):T3
  - 出力テンソルのターゲットサイズ。


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:フロート(センサー)
- T3:int64(センサー)


**属性**


- antialias:int (デフォルト 0)
  - 設定はサポートされていない。
- 軸線:int&#91;&#93;
  - 設定はサポートされていない。
- 座標&#95;transformation&#95;mode:strings (デフォルト「half&#95;pixel」)
  - 現在、ハーフ&#95;ピクセル、ピトルチ&#95;half&#95;ピクセルとアライメント&#95;cornersのみをサポートしています。
- cubic&#95;coeff&#95;a:float (デフォルト ‐0.75)
  - 設定はサポートされていない。
- 除外する&#95;outside:int (デフォルト 0)
  - 設定はサポートされていない。
- extrapolation&#95;value:float (デフォルト 0)
  - 設定はサポートされていない。
- keep&#95;aspect&#95;ratio&#95;policy:strings (デフォルトは「ストレッチ」)
  - 設定はサポートされていない。
- mode:strings (デフォルトは「nearest」)
  - 現在、最も近い線形のみが構成可能です。
- close&#95;mode:strings (デフォルトでは"round&#95;prefer&#95;floor")
  - 設定はサポートされていない。


サポート: 現在、整数因子2〜8で、幅と高さの整数のみがサポートされます。入力(1,c,1,1)は(1,c,h,w)に拡大することができます。



<!-- PDF p.180 -->

#### 3.4.53 スライス {#3453-slice}



NumPy のスライシングと同じルールを使用して、現在のベクトルのスライスを取得します。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- 開始:int(センサー)
  - スライス開始位置:制限なし。
- 終了:int(センサー)
  - スライス終了位置:制限なし。
- axes:int(センサー)
  - スライス軸選択:任意の軸 0〜3; 複数の軸を同時に選択することができます。
- ステップ:int(センサー)
  - スライスした軸に沿ってステップを選択します。
  - ときの高さ&#42;width==1&amp;&amp;channel%subc=0&amp;&amp;starts&#91;1&#93;%subc==0&amp;&amp;end&#91;1&#93;%subc==0&amp;&amp;steps&#91;1&#93;&lt;=subc、ステップはより異なる場合があります。 それ以外の場合は、SliceOPはNPUでのみステップ=&#91;1,1,1,1&#93;で実行します。


<!-- PDF p.181 -->

#### 3.4.54 ソフトマックス {#3454-softmax}



この演算子は、入力の正規化指数を計算します。



```text
Softmax(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;、トランク仕様制限の対象。


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int
  - softmax 軸線:1,3、チャネルおよび幅に対応する。


<!-- PDF p.181 -->

#### 3.4.55 exSoftmax13 {#3455-exsoftmax13}



この演算子は、入力の正規化指数を計算します。



```text
exSoftmax13(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;、トランク仕様制限の対象。


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int64
  - softmax 軸線:1,3、チャネルおよび幅に対応する。


<!-- PDF p.182 -->

#### 3.4.56 exSoftmaxMask {#3456-exsoftmaxmask}



この演算子は、入力の正規化指数を計算します。



```text
input(x, mast_t, mask_value) =
  x + (mast_t - 1) * inf   if mask_value = 0
  x + mast_t * (-inf)      elif mask_value = 1
exSoftmaxMask(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;、トランク仕様制限の対象。
- マスク(任意):T1
  - 形状:&#91;1、チャネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 
- 幅:・軸=1、制限なし;


```text
· axis=3/‑1,width∈(0,8192]
```



**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int64
  - softmax 軸線:1,3、チャネルおよび幅に対応する。
- マスク&#95;value:int64
  - マスキングが必要な値:0,1.


<!-- PDF p.183 -->

#### 3.4.57 分割 {#3457-split}



ベクトルを num&#95;outputs ベクトルに分割し、そのサイズを軸線に沿って分割します。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - num&#95;outputs で決定した 1 つ以上の出力ベクトル。
  - 形状:分割で決定。
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- 軸線:int
  - 軸線{0,1,2,3}
- num&#95;outputs:int
- 分割:int(センサー)


<!-- PDF p.183 -->

#### 3.4.58 サブ {#3458-sub}


- 多方向性NumPyスタイルの放送をサポートする、要素的にバイナリの減算(C=A‐B)を実行します。


**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:float(constTensor)


<!-- PDF p.184 -->

#### 3.4.59 タイル {#3459-tile}



指定されたテンソルをタイルでタイル張り、NumPyタイルなどの放送なしで指示します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 繰り返し:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)


<!-- PDF p.184 -->

#### 3.4.60 トランポーズ {#3460-transpose}



入力テンソルをトランスポーズします。



**入力**


- X:T1
  - 形状:&#91;n1、c1、h1、w1&#93;
    - See the attribute list for detailed constraints.
  - 定量化サポート
    - per‑layer


**出力**


- Y:T1,T2
  - 形状:&#91;n2、c2、h2、w2&#93;
    - See the attribute list for detailed constraints.
  - 定量化サポート
    - per‑layer


**属性**


- perm, トランスポーズの軸: 各パーマに対する制約(p=8192,q=2048).
  - perm=&#91;0、1,2,3&#93;
    - Unrestricted
  - パーマ=&#91;0,1,3,2&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - パーマ=&#91;0、2、3、1&#93;
    - T1:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;16
    - T2:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;8
  - パーマ=&#91;0、2,1,3&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
  - perm=&#91;0、3、1,2&#93;
    - T1,T2:h1&#42;w1&lt;p,w1&lt;8192,h1&#42;c1&lt;p
  - パーマ=&#91;0、3,2,1&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;16
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;8
  - パーマ=&#91;1,0,2,3&#93;
    - T1:h1&#42;w1&lt;16&#42;p,n1&lt;8192,h1&#42;w1&lt;p
    - T2:h1&#42;w1&lt;8&#42;p,n1&lt;8192,h1&#42;w1&lt;p
  - パーマ=&#91;1,0,3,2&#93;
    - T1:h1%16=0,c1&#42;h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,c1&#42;h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - パーマ=&#91;1,2,0,3&#93;
    - T1:n1&#42;w1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p,w1%16=0
    - T2:n1&#42;w1&lt;p&#42;8,c1&#42;h1&#42;w1p,w1%8=0
  - perm=&#91;1,2,3,0&#93;
    - T1:h1&#42;w1&lt;p,n1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p&#42;16,n1&#42;w1&lt;p&#42;16
    - T2:h1&#42;w1&lt;p,n1&lt;p&#42;8,c1&#42;h1&#42;w1&lt;p&#42;8,n1&#42;w1&lt;p&#42;8
  - パーマ=&#91;1,3,0,2&#93;
    - T1:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%16=0
    - T2:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%8=0
  - パーマ=&#91;1,3,2,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%8=0
  - perm=&#91;2,1,0,3&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p
  - パーマ=&#91;2,1,3,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;16,c1&lt;8192,n1&#42;w1%4=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;8,c1&lt;8192,n1&#42;w1%4=0
  - パーマ=&#91;2,0,3,1&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p
  - パーマ=&#91;2,0,1,3&#93;
    - T1:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%16=0
    - T2:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%8=0
  - perm=&#91;2,3,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%8=0
  - パーマ=&#91;2,3,0,1&#93;
    - T1,T2:h1&#42;w1&lt;8192,n1&#42;c1&lt;p
  - パーマ=&#91;3,0,2,1&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%8=0
  - perm=&#91;3、0、1,2&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%8=0
  - パーマ=&#91;3,2,0,1&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;c1&#42;w1&lt;p
  - パーマ=&#91;3,2,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;16,h1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;8,h1%8=0
  - パーマ=&#91;3、1,0、2&#93;
    - T1,T2:h1&#42;w1&lt;p,c1&#42;w1&lt;8192,n1&#42;h1&lt;p
  - パーマ=&#91;3、1,2、0&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;h1&lt;p,n1&#42;c1&#42;w1&lt;p


**データ型制約**


- T1:int8(センサー)
- T2:int16(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.187 -->

#### 3.4.61 ジグミイド {#3461-sigmoid}



出力テンソルを生成するために、入力テンソルにy=1/(1+exp(-x))要素を付加します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.187 -->

#### 3.4.62 タン {#3462-tanh}



各入力テンソル要素のハイパーボリックのtangentを計算します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.188 -->

#### 3.4.63 ソフトプラス {#3463-softplus}



Softplus 要素を、y=ln(exp(x)+1) に指定します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.188 -->

#### 3.4.64 ハードシグマノイド {#3464-hardsigmoid}



y=max(0,min(1,alpha&#42;x+beta)) を入力テンソルに指定して出力テンソルを生成します。



```text
alpha=1/6，beta=0.5
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.188 -->

#### 3.4.65 硬いスウェーデン {#3465-hardswish}



回答 HardSwish 要素単位:y = x &#42; max(0, min(1, alpha &#42; x + beta)) = x &#42; HardSigmoid&lt;alpha,beta&gt;(x), alpha=1/6,beta=0.5.



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.189 -->

#### 3.4.66 の溶物 {#3466-elu}



は、f(x)=alpha&#42;(exp(x)-1.)forx&lt;0,f(x)=xforx&gt;=0要素をそれぞれ出力のテンソルを、alpha=1で生成します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.189 -->

#### 3.4.67 exSwish {#3467-exswish}



ジグモイドリニアユニットの要素を同様に適用します。スウィッシュはSiLUとも呼ばれます:y=x&#42;sigmoid(x)。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.190 -->

#### 3.4.68 exMish {#3468-exmish}



返信 誤り(x)=x &#42; タン(softplus (x))=x &#42; tanh(ln(1+e^{x}))) は、出力のテンソルを生成するために、入力テンソルに要素的に要素を生成します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.190 -->

#### 3.4.69 exGelu {#3469-exgelu}



y =x•Φ(x) を入力テンソルに指定して出力テンソルを生成する。 Φ(x)がtanhにセットされるとき、



```text
y = 0.5 * x * (1 + Tanh(sqrt(2/π) * (x + 0.044715 * x^3)))
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


<!-- PDF p.191 -->

#### 3.4.70 どこ {#3470-where}



マスク&#95;tensor によると x&#95;tensor または y&#95;tensor から値を選択します。真は対応する x&#95;tensor 値を選択します。そうしないと y&#95;tensor 値。



**入力**


- マスク&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.
- x&#95;tensor:&#42;T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.
- y&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.


**出力**


- 出力:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:bool (センサー)
- T2:int8(センサー)、float16(センサー)


<!-- PDF p.192 -->

#### 3.4.71 exGlu {#3471-exglu}



ゲートリニアユニット機能。入力行列の先頭半分とbは2番目のハーフです。



```text
GLU(a,b)=a⊗σ(b)
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル/2、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- axis:int(デフォルト=1)
  - 入力を分割する寸法。
  - 制約: 1 だけをサポート


<!-- PDF p.192 -->

#### 3.4.72 exMatMul {#3472-exmatmul}



マトリックスの乗算



```text
Y =
  A · B + C   if c_type = "add"
  A · B * C   if c_type = "mul"
```



**入力**


- A:T1
  - 形状:&#91;b、k、1、n&#93;
    - k ∈(0,8192&#93;
  - 定量化サポート
    - per‑layer
- B:T1
  - 形状:&#91;b、k、1、m&#93;
  - 定量化サポート
    - per‑layer
- C (任意):T1、T2
  - 形状:&#91;b、n、1、m&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- Y:T1
  - 形状:&#91;b、n、1、m&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:フロート(センサー)


**属性**


- c&#95;type:strings(デフォルト「追加」)
  - 追加またはマルチプルするかどうかを指定するには、C を追加または mul を選択します。


<!-- PDF p.193 -->

#### 3.4.73 exSDPAttention {#3473-exsdpattention}



クエリ、キーと値の間のドットプロダクティブの注意(SDPA)を計算します。



**入力**


- クエリ:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- キー:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 値:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- マスク(任意):T1、T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Broadcasting along any dimension is supported by default.
- スケール(任意):T3


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.194 -->

#### 3.4.74 exWindow {#3474-exwindow}



exWindow は、swin&#95;transformer の window&#95;partition と window&#95;reverse から派生します。元の紙では、入力機能は window&#95;size×window&#95;size の非重複ウィンドウに分割されます。入力および出力機能は 4 次元形状、高さと幅の両方で分割する必要があります。PyTorch の実装は次のとおりです。



```text
def window_partition(x, window_size):
  """
  Args:
    x: (B, C, H, W)
    window_size (int): window size
  Returns:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
  """
  B, C, H, W = x.shape
  x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
  windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size*window_size)
  return windows
def window_reverse(windows, window_size, H, W):
  """
  Args:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
    window_size (int): Window size
    H (int): Height of image
    W (int): Width of image
  Returns:
    x: (B, C, H, W)
  """
  B,C,_,_ = windows.shape
  x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
  x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
  return x
```



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- モード:string
  - 支えられたモード:仕切り、逆、仕切り&#95;num&#95;first。
    - partition: see the window&#95;partition implementation.
    - reverse: see the window&#95;reverse implementation.
    - partition&#95;num&#95;first differs from partition in that its H,W are divided according to num&#95;windows, whereas partition divides H,W according to window&#95;sizes.
- window&#95;sizes:listofints の一覧
  - 2次元ウィンドウサイズベクトル、各ウィンドウの高さと幅を定義します。各ウィンドウ内の注意計算と機能抽出は、このサイズを使用します。
- num&#95;windows:listofintsの
  - 2次元ウィンドウ数のベクトル、入力機能高さと幅が分割されるウィンドウ数を定義します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.197 -->

### 3.5 RK3576/RV1126B {#35-rk3576rv1126b}



<!-- PDF p.197 -->

#### 3.5.1 加えて下さい {#351-add}



多方向性NumPyスタイルの放送をサポートする、要素的にバイナリー追加(C=A+B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)


**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.198 -->

#### 3.5.2 追加Relu {#352-addrelu}



溶断添加と溶融計算、C=Relu(A+B)。



**入力**


- 同じように追加します。


**出力**


- 同じように追加します。


**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.198 -->

#### 3.5.3 バッチノーマライズ {#353-batchnormalization}



https://arxiv.org/abs/1502.03167.で記述されているように入力のテンソルへのバッチ正規化をです



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- epsilon:float (デフォルト=1e‐5)
  - 分割を0で防止するために標準偏差で割った時に、実値が加算されます。
  - エスプレッソ(0,∞&#93;)
- モーメント:フロート
  - トレーニング中に使われる移動平均パラメータ。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.199 -->

#### 3.5.4 円錐形 {#354-concat}



軸に沿ってベクトルを1つのベクトルに連結します。軸以外のすべてのベクトル寸法は一致しなければなりません。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- axisint64の特長
  - 軸線{0,1,2,3}


<!-- PDF p.199 -->

#### 3.5.5 のconvolution {#355-convolution}



コンセプト



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1,31&#93;
  - ダイアレーション&#95;wの円錐&#91;1,31&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.200 -->

#### 3.5.6 深さ方向の進化 {#356-depthwiseconvolution}



深さ方向分離可能な汚染



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,8]
```


- 


```text
kernel_w∈[1,8]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.201 -->

#### 3.5.7 汚染のRelu {#357-convolutionrelu}



溶断コンボリューションとレル計算、出力=Relu(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.202 -->

#### 3.5.8 汚染クリップ {#358-convolutionclip}



溶断したコンボリューションおよびクリップ計算、Output=Clip(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.202 -->

#### 3.5.9 のconvolutionPRelu/LeakyRelu {#359-convolutionpreluleakyrelu}



溶断したコンボリューションとPRelu/LeakyRelu計算、出力 = PRelu(Conv(Input)))または出力 =



LeakyRelu(Conv(Input)) の仕様



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.202 -->

#### 3.5.10 進化追加 {#3510-convolutionadd}



溶断したコンボリューションと計算、Output=Add(Conv(Input0)、Input1)を追加します。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.202 -->

#### 3.5.11 進化シグマイド {#3511-convolutionsigmoid}



溶断コンボリューションとシグマイド計算、出力=シグマイド(コンブ(入力))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.203 -->

#### 3.5.12 進化Tanh {#3512-convolutiontanh}



溶断したコンボリューションとタン計算、出力=タン(コンブ(インプット))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.203 -->

#### 3.5.13 進化Softplus {#3513-convolutionsoftplus}



溶断したコンボリューションとソフトプラス計算、Output=Softplus(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.203 -->

#### 3.5.14 進化ハードシグマイド {#3514-convolutionhardsigmoid}



溶断コンボリューションとハードシグマイド計算、出力=ハードシグマイド(コンブ(入力)))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.203 -->

#### 3.5.15 進化ハードスウェーデン {#3515-convolutionhardswish}



溶断したコンボリューションとハードスウィッシュ計算、Output=HardSwish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.204 -->

#### 3.5.16 のconvolutionElu {#3516-convolutionelu}



溶断コンボリューションと溶融計算、出力=Elu(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.204 -->

#### 3.5.17 進化スウェーデン {#3517-convolutionswish}



溶断したコンボリューションとスウィッシュ計算、Output=Swish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.204 -->

#### 3.5.18 進化ミッシュ {#3518-convolutionmish}



溶断したコンボリューションとミッシュ計算、Output=Mish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.204 -->

#### 3.5.19 進化追加Relu {#3519-convolutionaddrelu}



溶断したコンボリューション、追加および溶融計算、Output=Relu(Conv(Input0)、Input1)。



説明と仕様の制限は、Convolutionと同じです。



**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.205 -->

#### 3.5.20 円滑な {#3520-convtranspose}



トランスポーズの関与



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;h の餌&#91;1、8&#93;
  - ストライド&#95;w 受託者&#91;1,8&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)。 パッドを設定する場合、次のサポートされていないことに注意してください。: カーネル&#95;h&#42;dilations&#95;h-dilations&#95;h‐pads&#95;top&lt;0; カーネル&#95;W&#42;dilations&#95;w‐dilations&#95;w-pad&#95;left&lt;0; stride&#95;H&#42; (高さ1-1) - パッド&#95;top+1&lt;output&#95;h; stride&#95;W&#42; (幅-1) - パッド&#95;left+1&lt;output&#95;w。
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
  - グループ: 1 だけサポートされます。num&#95;output は num&#95;input=num&#95;output だけなら、サポートされます。
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;
  - ダイアレーションが1,1と異なる場合、カーネル=(1,1)のみがサポートされています。


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.206 -->

#### 3.5.21 コーンプラノル {#3521-convtranposerelu}



溶断コンボトランポーズとレル計算、出力=Relu(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.206 -->

#### 3.5.22 ConvTranposeClip(コンブ・トランポーズ) {#3522-convtranposeclip}



溶断コンボトランポーズとクリップの計算、Output=Clip(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.206 -->

#### 3.5.23 ConvTranposePRelu/LeakyRelu {#3523-convtranposepreluleakyrelu}



溶融コンボトランポーズとPRelu/LeakyRelu計算、Output=PRelu(ConvTranpose(Input))またはOutput=



LeakyRelu(ConvTranpose(Input)) の使い方



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.206 -->

#### 3.5.24 ConvTranpose追加 {#3524-convtranposeadd}



溶断コンボトランポーズと計算の追加、出力=追加(ConvTranpose(Input0)、入力1)。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.207 -->

#### 3.5.25 コーントランポーズシグマイド {#3525-convtranposesigmoid}



溶断コンボトランポーズとシグマイド計算、出力=シグマイド(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.207 -->

#### 3.5.26 コーンプラノトー {#3526-convtranposetanh}



溶融コンボトランポーズとタン計算、Output=タン(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.207 -->

#### 3.5.27 ConvTranposeSoftplus の使い方 {#3527-convtranposesoftplus}



溶断コンボトランポーズとソフトプラス計算、Output=Softplus(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.207 -->

#### 3.5.28 コーンプラノハードシグマノイド {#3528-convtranposehardsigmoid}



溶断コンボトランポーズとハードシグマイド計算、出力=ハードシグマイド(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.207 -->

#### 3.5.29 コーンプラノホスホッスウィッシュ {#3529-convtranposehardswish}



溶断コンボトランポーズとハードスウィッシュ計算、Output=HardSwish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.207 -->

#### 3.5.30 ConvTranposeElu の特長 {#3530-convtranposeelu}



溶断コンボトランポーズと溶融計算、出力=Elu(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.207 -->

#### 3.5.31 コーンランドポーズスウェーデン {#3531-convtranposeswish}



溶断コンボトランポーズとスウィッシュ計算、Output=Swish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.208 -->

#### 3.5.32 コーンランドムース {#3532-convtranposemish}



溶断コンボトランポーズとミッシュ計算、Output=Mish(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.208 -->

#### 3.5.33 ダイバーシティ {#3533-div}



多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ分割(C=A/B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:float(constTensor)


**その他サポート**


- マルチコア連携:サポートされていない。


<!-- PDF p.209 -->

#### 3.5.34 拡大 {#3534-expand}



numpy.array(input) に似ている、与えられた形状と放送ルールを使用して入力テンソルをブロードキャストします。 &#42;numpy.ones(shape): 寸法は右揃えです。 各対応する寸法のペアは等しくなければならないか、それらのいずれかでなければなりません。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 形状:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)


放送制約


- &#91;b,c,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,1,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,c,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,1,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,c,1,1&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;,w ∈&#91;1,8192&#93;


**その他サポート**


- マルチコア連携:サポートされていない。


<!-- PDF p.209 -->

#### 3.5.35 GRU(グール) {#3535-gru}



ゲートリカレントユニット(GRU)。 GRUエクステンションとバリアントはexGRUの名前で、マークされたパラメータ(外部)はexGRUに排他的です。 式は次のとおりです。



```text
f = Sigmoid; g = Tanh
r_t = f(x_t · W_r + h_{t-1} · R_r + Wb_r + Rb_r)
z_t = f(x_t · W_z + h_{t-1} · R_z + Wb_z + Rb_z)
h_t = g(x_t · W_h + (r_t ⊙ h_{t-1}) · R_h + Rb_h + Wb_h), (WRB = 0)
h_t = g(x_t · W_h + r_t ⊙ (h_{t-1} · R_h + Rb_h)) + Wb_h, (WRB = 1)
H_t = (1-z_t) ⊙ h_t + z_t ⊙ h_{t-1}
```



**入力**


- X:T1
  - 形状:&#91;seq&#95;length、batch&#95;size、input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
inputsize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- W:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、input&#95;size&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- R:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- B:T2
  - 形状:&#91;num&#95;directions、8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- シーケンス&#95;lens:T3 (任意)
  - 形状:&#91;batch&#95;size&#93;; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の複数のものでなければなりません。
    - 
- 初期&#95;h:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**出力**


- Y:T1
  - 形状:&#91;seq&#95;長さ、num&#95;方向、batch&#95;サイズ、hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;h:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**属性**


- リニア&#95;before&#95;reset:int
  - LBR の variant:1 (T)or0 (F) を選択します。
- 方向(外部):ひも
  - GRU処理方向を指定します。
  - 転送:GRUの処理
  - 逆:GRUの後方を処理します。
  - 二方向: 両方の方向で GRU を処理します。
- シーケンス&#95;size(外部):int
  - GRU入力の重なりを指定します。制限がない場合、4へのアライメントは推奨されます。
- hidden&#95;size(外部):int
  - GRUユニット内は非表示サイズ。制限なし、8へのアライメントが推奨されます。
- input&#95;layout (外部):int
  - 対応する入力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;sizeとhidend&#95;sizeは、このopの提供する必要があります。
  - snc: このレイアウトの入力形状は、&#91;seqs、batches、input&#95;size&#93;です。
  - (sn)c: このレイアウトの入力形状は、&#91;seqs&#42;batches、input&#95;size、1&#93;です。
- output&#95;layout (外部):int
  - 対応する出力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;size、hiden&#95;size、およびこのopの方向を渡す必要があります。
  - sbnc: このレイアウトの出力形状は、&#91;seqs、方向、バッチ、hidden&#95;size&#93;です。
  - (sn)c: このレイアウトの出力形状は、&#91;seqsbatches、directioninput&#95;size、1,1&#93;です。


**データ型制約**


- T1:float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.212 -->

#### 3.5.36 ギャザー {#3536-gather}



インデックスを使用して、指定された軸に沿って入力Xのエントリを選択し、それらを連結します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- インデックス:T2
  - 要素のインデックスを収集する; ランク = 1。


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int(センサー)


**属性**


- 軸線:int(センサー)
  - 軸線{0,1,2,3}
  - インデックスでアクセスした入力寸法を指定します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.213 -->

#### 3.5.37 ハードマックス {#3537-hardmax}



出力のONNX Hardmax-13に続く入力のためのハードマックスの活発化を計算して下さい。



```text
Hardmax(input, axis) =
  1   if i = argmax(input, axis)
  0   otherwise
```



**入力**


- 入力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;;軸=1、高さ*幅の場合には、&#91;1、16384)。
    - When axis=3/‑1,channel∗height∈&#91;1,16384); also subject to tranpose limits.
    - 


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- 軸線:int
  - チャネルおよび幅に対応するhardmax軸:axis{−1,1,3}。


<!-- PDF p.213 -->

#### 3.5.38 LSTM の特長 {#3538-lstm}



長期短期記憶(LSTM) LSTM 拡張とバリアントは exLSTM という名前で、マークされているパラメータ(外部)は exLSTM に排他的です。 式は続きます:



```text
f = Sigmoid; g = Tanh; h = Tanh
i_t = f(x_t · W_i + h_{t-1} · R_i + Wb_i + Rb_i)
f_t = f(x_t · W_f + h_{t-1} · R_f + Wb_f + Rb_f)
c_t = f(x_t · W_c + h_{t-1} · R_c + Wb_c + Rb_c)
o_t = f(x_t · W_o + h_{t-1} · R_o + Wb_o + Rb_o)
C_t = f_t ⊙ C(t-1) + i_t ⊙ c_t
h_t = o_t ⊙ h(C_t)
```



**入力**


- X:T1
  - 形状:&#91;seq&#95;length、batch&#95;size、input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
inputsize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- W:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、input&#95;size&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- R:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- B:T2,T3
  - 形状:&#91;num&#95;directions、8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- シーケンス&#95;lens:T4、T5 (任意)
  - 形状:&#91;batch&#95;size&#93;; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の複数のものでなければなりません。
    - 
- 初期&#95;h:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- 初期&#95;c:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**出力**


- Y:T1
  - 形状:&#91;seq&#95;長さ、num&#95;方向、batch&#95;サイズ、hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;h:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;c:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**属性**


- 方向(外部):ひも
  - LSTM 処理方向を指定します。
  - 転送:LSTM の処理を転送します。
  - 逆:LSTM を後方に処理します。
  - 二方向: LSTM を両方の方向で処理します。
- シーケンス&#95;size(外部):int
  - LSTM入力のスパンサイズを指定します。制限なしですが、4へのアライメントは推奨されます。
- hidden&#95;size(外部):int
  - LSTMユニット内のサイズは、制限なしですが、8へのアライメントは推奨されます。
- proj&#95;size(外部):int
  - proj&#95;size 投影用; projsize 設計図&#91;0,hiddensize&#93;
  - 現在0に制限されているため、まだプロジェクションはサポートされていません。
- input&#95;forget(外部):int
  - cifg variant:1(T)or0(F) を選択します。現在 0 に制限されているため、まだサポートされていません。
- has&#95;projection(外部):int
  - 投影の変形:1(T)or0(F)。現在0に制限されているため、まだサポートされていません。
- input&#95;layout (外部):int
  - 対応する入力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;sizeとhidend&#95;sizeは、このopの提供する必要があります。
  - snc: このレイアウトの入力形状は、&#91;seqs、batches、input&#95;size&#93;です。
  - (sn)c: このレイアウトの入力形状は、&#91;seqs&#42;batches、input&#95;size、1&#93;です。
- output&#95;layout (外部):int
  - 対応する出力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;size、hiden&#95;size、およびこのopの方向を渡す必要があります。
  - sbnc: このレイアウトの出力形状は、&#91;seqs、方向、バッチ、hidden&#95;size&#93;です。
  - (sn)c: このレイアウトの出力形状は、&#91;seqsbatches、directioninput&#95;size、1,1&#93;です。


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:int32(センサー)
- T4:float(スカラー)
- T5:int(スカラー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.216 -->

#### 3.5.39 最高 {#3539-max}



入力テンソルの要素を最大に計算します。



**入力**


- A:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.217 -->

#### 3.5.40 グレーター {#3540-greater}



入力テンソルAとBのグレーターを計算します。



**入力**


- A:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.218 -->

#### 3.5.41 分 {#3541-min}



入力テンソルの要素を最小限に計算します。



**入力**


- A:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.219 -->

#### 3.5.42 ミュール {#3542-mul}



多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ乗算(C=A&#42;B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)


**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.219 -->

#### 3.5.43 マルレル {#3543-mulrelu}



溶融モールとレル計算、C=Relu(A&#42;B)。



**入力**


- 同じようにMul。


**出力**


- 同じようにMul。


**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。


<!-- PDF p.220 -->

#### 3.5.44 パッド {#3544-pad}



それぞれの軸(パッド)、モード(モード)、定数値(constant&#95;value)の先頭/エンドのパディング値の10代のデータを、生成し、パットされたテンソル(出力)を生成します。



**入力**


- データ:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- パッド:T2
  - 形状: &#91; バッチ &#95; スタート, チャンネル &#95; 開始、高さ &#95; 開始、幅 &#95; 開始、バッチ &#95; 終了, チャン·ネル &#95; 終了、高さ &#95; 端、幅 &#95; 終了 &#93;
- 定数&#95;value(任意):T3
  - 形状:&#91;1&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)
- T3:float(スカラー)、int8(スカラー)、float16(スカラー)


**属性**


- mode:string (デフォルト定数)
  - 支えられたモード:定数、反映して下さい。
    - constant: unrestricted.


```text
reflectchannel∈(0,8192],height∈(0,8192],width∈(0,8176]
```


- 


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.221 -->

#### 3.5.45 MaxPoolの特長 {#3545-maxpool}



MaxPool は入力の tensor X を消費し、カーネルのサイズ、ストライド サイズおよびパッドの長さに従って最大 プールを適用します。 それはカーネルによって決定される入力の 10sor の最高の上りを計算し、出力の tensor Y により下げます。 出力空間形状は、明示的なパディング (パッド) か自動パディング (auto&#95;pad) が使用されるかどうかによって異なります。 explicit Padding だけはここに使用されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;
- ストレージ&#95;order:int64&#91;&#93;
  - 優先保存注文:0.


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.222 -->

#### 3.5.46 GlobalMaxPool(グローバルマックスプール) {#3546-globalmaxpool}



GlobalMaxPool は入力テンソル X をとり、各チャネル内の値に最大プールを適用します。 これは、入力の空間寸法に等しい kernel&#95;shape と MaxPool と同等です。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.223 -->

#### 3.5.47 平均プール {#3547-averagepool}



平均プールは入力テンソルXを消費し、カーネルサイズ、ストライドサイズ、パッド長さに応じて平均プールを適用します。 これは、カーネルとダウンサンプルによって決定される入力テンソルのサブセットですべての値が、さらに処理のために出力テンソルYに分類されます。 出力空間形状は、明示的なパディング(パッド)か自動パディング(オート&#95;pad)が使用されるかどうかによって異なります。 明示的なパディングのみがここに使用されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.224 -->

#### 3.5.48 グローバルアヴァレージプール {#3548-globalaveragepool}



GlobalAveragePool は、入力テンソル X の各チャネル内で値に平均プールを適用します。 これは、入力テンソルの空間寸法と等しいKernel&#95;shape と同等のAveragePoolを同等にします。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(1,7]
```


- 


```text
width∈(1,7]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.225 -->

#### 3.5.49 パウ {#3549-pow}



```text
Z =XY
```



露出:入力データ(テンソル)と指数関数をとり、出力データ(テンソル)を生成します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- Y:T2
  - 形状:&#91;1&#93;
    - Currently supports only 0,1,2,3,0.5,‑0.5.


**出力**


- Z:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int8(センサー)、int32(センサー)、int64(センサー)、float16(センサー)、float(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.225 -->

#### 3.5.50 巻き {#3550-relu}



負の入力センサー値をゼロに設定します。正の値が変更されずに残されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.226 -->

#### 3.5.51 クリップ/ReLU6 {#3551-cliprelu6}



クリップ入力センサーは、&#91;0,6&#93;に値します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.226 -->

#### 3.5.52 プルー {#3552-prelu}



学習可能なパラメータで負の入力センサー値をスケールアップ。正の値が変更されないまま。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**属性**


- 斜面: PRelu係数。
  - 次元Cに沿って単一のスカラーまたは係数のみがサポートされています。


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.227 -->

#### 3.5.53 リーキール {#3553-leakyrelu}



固定比で負の入力センサー値をスケールアップ。正の値が変更されないまま。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.228 -->

#### 3.5.54 形容 {#3554-reshape}



入力データやエレメント数を変更することなく、指定した形状のテンソルを返します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 形状:int
  - 出力のテンソル形状を指定します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.228 -->

#### 3.5.55 のサイズ変更 {#3555-resize}



入力テンソルのサイズを変更します。一般的に、各出力値は入力テンソルの近距離(サンプリング位置)の重み平均として計算されます。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- roi(任意):T2
  - 現在サポートされていない
- スケール(任意):T2
  - 各次元に沿ってスケール要因の配列。
- サイズ(任意):T3
  - 出力テンソルのターゲットサイズ。


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:int64(センサー)


**属性**


- antialias:int (デフォルト 0)
  - 設定はサポートされていない。
- 軸線:int&#91;&#93;
  - 設定はサポートされていない。
- 座標&#95;transformation&#95;mode:strings (デフォルト「half&#95;pixel」)
  - 現在、ハーフ&#95;ピクセル、ピトルチ&#95;half&#95;ピクセルとアライメント&#95;cornersのみをサポートしています。
- cubic&#95;coeff&#95;a:float (デフォルト ‐0.75)
  - 設定はサポートされていない。
- 除外する&#95;outside:int (デフォルト 0)
  - 設定はサポートされていない。
- extrapolation&#95;value:float (デフォルト 0)
  - 設定はサポートされていない。
- keep&#95;aspect&#95;ratio&#95;policy:strings (デフォルトは「ストレッチ」)
  - 設定はサポートされていない。
- mode:strings (デフォルトは「nearest」)
  - 現在、最も近い線形のみが構成可能です。
- close&#95;mode:strings (デフォルトでは"round&#95;prefer&#95;floor")
  - 設定はサポートされていない。


サポート: 現在、整数因子2〜8で、幅と高さの整数のみがサポートされます。入力(1,c,1,1)は(1,c,h,w)に拡大することができます。


- マルチコア連携:サポートされていない。


<!-- PDF p.230 -->

#### 3.5.56 スライス {#3556-slice}



NumPy のスライシングと同じルールを使用して、現在のベクトルのスライスを取得します。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- 開始:int(センサー)
  - スライス開始位置:制限なし。
- 終了:int(センサー)
  - スライス終了位置:制限なし。
- axes:int(センサー)
  - スライス軸選択:任意の軸 0〜3; 複数の軸を同時に選択することができます。
- ステップ:int(センサー)
  - スライスした軸に沿ってステップを選択します。
  - ときの高さ&#42;width==1&amp;&amp;channel%subc=0&amp;&amp;starts&#91;1&#93;%subc==0&amp;&amp;end&#91;1&#93;%subc==0&amp;&amp;steps&#91;1&#93;&lt;=subc、ステップはより異なる場合があります。 それ以外の場合は、SliceOPはNPUでのみステップ=&#91;1,1,1,1&#93;で実行します。


<!-- PDF p.230 -->

#### 3.5.57 ソフトマックス {#3557-softmax}



この演算子は、入力の正規化指数を計算します。



```text
Softmax(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;、トランク仕様制限の対象。


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int64
  - softmax 軸線:1,3、チャネルおよび幅に対応する。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.231 -->

#### 3.5.58 exSoftmax13 {#3558-exsoftmax13}



この演算子は、入力の正規化指数を計算します。



```text
exSoftmax13(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;、トランク仕様制限の対象。


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int64
  - softmax 軸線:1,3、チャネルおよび幅に対応する。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.232 -->

#### 3.5.59 exSoftmaxMask {#3559-exsoftmaxmask}



この演算子は、入力の正規化指数を計算します。



```text
input(x, mast_t, mask_value) =
  x + (mast_t - 1) * inf   if mask_value = 0
  x + mast_t * (-inf)      elif mask_value = 1
exSoftmaxMask(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;、トランク仕様制限の対象。
- マスク(任意):T1
  - 形状:&#91;1、チャネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 
- 幅:・軸=1、制限なし;


```text
· axis=3/‑1,width∈(0,8192]
```



**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- 軸線:int64
  - softmax 軸線:1,3、チャネルおよび幅に対応する。
- マスク&#95;value:int64
  - マスキングが必要な値:0,1.


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.233 -->

#### 3.5.60 分割 {#3560-split}



ベクトルを num&#95;outputs ベクトルに分割し、そのサイズを軸線に沿って分割します。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - num&#95;outputs で決定した 1 つ以上の出力ベクトル。
  - 形状:分割で決定。
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)、float16(センサー)


**属性**


- 軸線:int
  - 軸線{0,1,2,3}
- num&#95;outputs:int
- 分割:int(センサー)


<!-- PDF p.233 -->

#### 3.5.61 サブ {#3561-sub}


- 多方向性NumPyスタイルの放送をサポートする、要素的にバイナリの減算(C=A‐B)を実行します。


**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:float(constTensor)


**その他サポート**


- マルチコア連携:サポートされていない。


<!-- PDF p.234 -->

#### 3.5.62 タイル {#3562-tile}



指定されたテンソルをタイルでタイル張り、NumPyタイルなどの放送なしで指示します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 繰り返し:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)


**その他サポート**


- マルチコア連携:サポートされていない。


<!-- PDF p.235 -->

#### 3.5.63 トランスポーズ {#3563-transpose}



入力テンソルをトランスポーズします。



**入力**


- X:T1
  - 形状:&#91;n1、c1、h1、w1&#93;
    - See the attribute list for detailed constraints.
  - 定量化サポート
    - per‑layer


**出力**


- Y:T1,T2
  - 形状:&#91;n2、c2、h2、w2&#93;
    - See the attribute list for detailed constraints.
  - 定量化サポート
    - per‑layer


**属性**


- perm, 割込み軸の順序: 各パーマのフォローのための制約 (p=268435456,q=65536).
  - perm=&#91;0、1,2,3&#93;
    - Unrestricted
  - パーマ=&#91;0,1,3,2&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - パーマ=&#91;0、2、3、1&#93;
    - T1:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;16
    - T2:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;8
  - パーマ=&#91;0、2,1,3&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
  - perm=&#91;0、3、1,2&#93;
    - T1,T2:h1&#42;w1&lt;p,w1&lt;8192,h1&#42;c1&lt;p
  - パーマ=&#91;0、3,2,1&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;16
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;8
  - パーマ=&#91;1,0,2,3&#93;
    - T1:h1&#42;w1&lt;16&#42;p,n1&lt;8192,h1&#42;w1&lt;p
    - T2:h1&#42;w1&lt;8&#42;p,n1&lt;8192,h1&#42;w1&lt;p
  - パーマ=&#91;1,0,3,2&#93;
    - T1:h1%16=0,c1&#42;h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,c1&#42;h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - パーマ=&#91;1,2,0,3&#93;
    - T1:n1&#42;w1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p,w1%16=0
    - T2:n1&#42;w1&lt;p&#42;8,c1&#42;h1&#42;w1p,w1%8=0
  - perm=&#91;1,2,3,0&#93;
    - T1:h1&#42;w1&lt;p,n1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p&#42;16,n1&#42;w1&lt;p&#42;16
    - T2:h1&#42;w1&lt;p,n1&lt;p&#42;8,c1&#42;h1&#42;w1&lt;p&#42;8,n1&#42;w1&lt;p&#42;8
  - パーマ=&#91;1,3,0,2&#93;
    - T1:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%16=0
    - T2:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%8=0
  - パーマ=&#91;1,3,2,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%8=0
  - perm=&#91;2,1,0,3&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p
  - パーマ=&#91;2,1,3,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;16,c1&lt;8192,n1&#42;w1%4=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;8,c1&lt;8192,n1&#42;w1%4=0
  - パーマ=&#91;2,0,3,1&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p
  - パーマ=&#91;2,0,1,3&#93;
    - T1:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%16=0
    - T2:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%8=0
  - perm=&#91;2,3,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%8=0
  - パーマ=&#91;2,3,0,1&#93;
    - T1,T2:h1&#42;w1&lt;8192,n1&#42;c1&lt;p
  - パーマ=&#91;3,0,2,1&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%8=0
  - perm=&#91;3、0、1,2&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%8=0
  - パーマ=&#91;3,2,0,1&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;c1&#42;w1&lt;p
  - パーマ=&#91;3,2,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;16,h1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;8,h1%8=0
  - パーマ=&#91;3、1,0、2&#93;
    - T1,T2:h1&#42;w1&lt;p,c1&#42;w1&lt;8192,n1&#42;h1&lt;p
  - パーマ=&#91;3、1,2、0&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;h1&lt;p,n1&#42;c1&#42;w1&lt;p


**データ型制約**


- T1:int8(センサー)
- T2:int16(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.237 -->

#### 3.5.64 シグマイド {#3564-sigmoid}



出力テンソルを生成するために、入力テンソルにy=1/(1+exp(-x))要素を付加します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.237 -->

#### 3.5.65 タン {#3565-tanh}



各入力テンソル要素のハイパーボリックのtangentを計算します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.238 -->

#### 3.5.66 ソフトプラス {#3566-softplus}



Softplus 要素を、y=ln(exp(x)+1) に指定します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.238 -->

#### 3.5.67 ハードシグマノイド {#3567-hardsigmoid}



y=max(0,min(1,alpha&#42;x+beta)) を入力テンソルに指定して出力テンソルを生成します。



```text
alpha=1/6，beta=0.5
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.239 -->

#### 3.5.68 ハードスウェーデン {#3568-hardswish}



回答 HardSwish 要素単位:y = x &#42; max(0, min(1, alpha &#42; x + beta)) = x &#42; HardSigmoid&lt;alpha,beta&gt;(x), alpha=1/6,beta=0.5.



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.239 -->

#### 3.5.69 の Elu {#3569-elu}



は、f(x)=alpha&#42;(exp(x)-1.)forx&lt;0,f(x)=xforx&gt;=0要素をそれぞれ出力のテンソルを、alpha=1で生成します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.240 -->

#### 3.5.70 exSwish {#3570-exswish}



ジグモイドリニアユニットの要素を同様に適用します。スウィッシュはSiLUとも呼ばれます:y=x&#42;sigmoid(x)。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.240 -->

#### 3.5.71 exMish {#3571-exmish}



返信 誤り(x)=x &#42; タン(softplus (x))=x &#42; tanh(ln(1+e^{x}))) は、出力のテンソルを生成するために、入力テンソルに要素的に要素を生成します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.241 -->

#### 3.5.72 exGelu {#3572-exgelu}



y =x•Φ(x) を入力テンソルに指定して出力テンソルを生成する。 Φ(x)がtanhにセットされるとき、



```text
y = 0.5 * x * (1 + Tanh(sqrt(2/π) * (x + 0.044715 * x^3)))
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.241 -->

#### 3.5.73 どこ {#3573-where}



マスク&#95;tensor によると x&#95;tensor または y&#95;tensor から値を選択します。真は対応する x&#95;tensor 値を選択します。そうしないと y&#95;tensor 値。



**入力**


- マスク&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.
- x&#95;tensor:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.
- y&#95;tensor:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.


**出力**


- 出力:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:bool (センサー)
- T2:int8(センサー)、float16(センサー)


<!-- PDF p.242 -->

#### 3.5.74 exGlu {#3574-exglu}



ゲートリニアユニット機能。入力行列の先頭半分とbは2番目のハーフです。



```text
GLU(a,b)=a⊗σ(b)
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル/2、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- axis:int(デフォルト=1)
  - 入力を分割する寸法。
  - 制約: 1 だけをサポート


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.243 -->

#### 3.5.75 exMatMul {#3575-exmatmul}



マトリックスの乗算



```text
Y =
  A · B + C   if c_type = "add"
  A · B * C   if c_type = "mul"
```



**入力**


- A:T1
  - 形状:&#91;b、k、1、n&#93;
    - k ∈(0,8192&#93;
  - 定量化サポート
    - per‑layer
- B:T1
  - 形状:&#91;b、k、1、m&#93;
  - 定量化サポート
    - per‑layer
- C (任意):T1、T2
  - 形状:&#91;b、n、1、m&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- Y:T1
  - 形状:&#91;b、n、1、m&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)


**属性**


- c&#95;type:strings(デフォルト「追加」)
  - 追加またはマルチプルするかどうかを指定するには、C を追加または mul を選択します。


**その他サポート**


- マルチコア連携:サポートされていない。


<!-- PDF p.244 -->

#### 3.5.76 exNorm {#3576-exnorm}



データの入力に正規化を適用します。 現在、レイヤNormlization、RMSNormlization、MeanVarianceNormalizationをサポートしています。



```text
LayerNorm(x) = (x - µ) / sqrt(σ^2 + ϵ) · W + B
RMSNorm(x) = x / sqrt(RMS^2 + ϵ) · W + B
MeanVarianceNorm(x) = (x - µ) / sqrt(Variance + ϵ) · W + B
```



ここにxは入力ベクトルです。μとσ2は入力ベクトルの意味と分散です。



```text
µ = (1/H) Σ_{i=1}^{H} x_i
σ^2 = (1/H) Σ_{i=1}^{H} (x_i - µ)^2
```



RMS は入力ベクトルの根本的な意味の正方形です:



```text
RMS = sqrt((1/H) Σ_{i=1}^{H} (x_i)^2)
```



変異は入力ベクトルの同等な分散です:



```text
Variance = (1/H) Σ_{i=1}^{H} (x_i)^2 - µ^2
```



εはゼロで分割を防ぐ小型値です。WとBはオプションのパラメータです。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
- W (任意):T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
- B (任意):T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:float16(センサー)


**属性**


- epsilon:float(デフォルト1e-05)
  - 分割を0で防止するために使用されるエプシロン値。
- モード:string
  - レイヤー、rms、および平均&#95;varの3つの選択可能な正規化モードをサポートします。
- 軸:int64&#91;&#93; (デフォルト&#91;1&#93;)
  - 正規化軸: 現在 &#91;1&#93; と &#91;1,2,3&#93; のみがサポートされています。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.245 -->

#### 3.5.77 exSDPAttention {#3577-exsdpattention}



クエリ、キーと値の間のドットプロダクティブの注意(SDPA)を計算します。



**入力**


- クエリ:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- キー:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 値:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- マスク(任意):T1、T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Broadcasting along any dimension is supported by default.
    - With FA enabled, only &#91;b,c,1,1&#93;,&#91;1,c,1,1&#93; and &#91;1,c,h,w&#93; are supported.
- スケール(任意):T3


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


**その他サポート**


- 多中心の協同:RK3576/サポートされていないRV1126Bで支えて下さい。
- FlashAttentionV2(FA): 対応
  - https://arxiv.org/abs/2307.08691. 内部ループをキャッシュで加速し、帯域幅の使用率を削減するが、モデルサイズを増加させる; シナリオやモデルに応じてこれを有効にするかどうかを選択します。
  - RKNPU ドライバーバージョン&gt;=0.9.7
  - RKNPUランタイムライブラリ(librknnrt.so)バージョン&gt;=2.1.0
  - 対応データタイプ:float16


<!-- PDF p.246 -->

#### 3.5.78 exWindow {#3578-exwindow}



exWindow は、swin&#95;transformer の window&#95;partition と window&#95;reverse から派生します。元の紙では、入力機能は window&#95;size×window&#95;size の非重複ウィンドウに分割されます。入力および出力機能は 4 次元形状、高さと幅の両方で分割する必要があります。PyTorch の実装は次のとおりです。



```text
def window_partition(x, window_size):
  """
  Args:
    x: (B, C, H, W)
    window_size (int): window size
  Returns:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
  """
  B, C, H, W = x.shape
  x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
  windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size*window_size)
  return windows
def window_reverse(windows, window_size, H, W):
  """
  Args:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
    window_size (int): Window size
    H (int): Height of image
    W (int): Width of image
  Returns:
    x: (B, C, H, W)
  """
  B,C,_,_ = windows.shape
  x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
  x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
  return x
```



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)、float16(センサー)


**属性**


- モード:string
  - 支えられたモード:仕切り、逆、仕切り&#95;num&#95;first。
    - partition: see the window&#95;partition implementation.
    - reverse: see the window&#95;reverse implementation.
    - partition&#95;num&#95;first differs from partition in that its H,W are divided according to num&#95;windows, whereas partition divides H,W according to window&#95;sizes.
- window&#95;sizes:listofints の一覧
  - 2次元ウィンドウサイズベクトル、各ウィンドウの高さと幅を定義します。各ウィンドウ内の注意計算と機能抽出は、このサイズを使用します。
- num&#95;windows:listofintsの
  - 2次元ウィンドウ数のベクトル、入力機能高さと幅が分割されるウィンドウ数を定義します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.249 -->

### 3.6 RK2118 {#36-rk2118}



<!-- PDF p.249 -->

#### 3.6.1 追加 {#361-add}



多方向性NumPyスタイルの放送をサポートする、要素的にバイナリー追加(C=A+B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:float(constTensor)


<!-- PDF p.249 -->

#### 3.6.2 追加Relu {#362-addrelu}



溶断添加と溶融計算、C=Relu(A+B)。



**入力**


- 同じように追加します。


**出力**


- 同じように追加します。


<!-- PDF p.250 -->

#### 3.6.3 バッチノーマライズ {#363-batchnormalization}



https://arxiv.org/abs/1502.03167.で記述されているように入力のテンソルへのバッチ正規化をです



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)


**属性**


- epsilon:float (デフォルト=1e‐5)
  - 分割を0で防止するために標準偏差で割った時に、実値が加算されます。
  - エスプレッソ(0,∞&#93;)
- モーメント:フロート
  - トレーニング中に使われる移動平均パラメータ。


<!-- PDF p.250 -->

#### 3.6.4 円錐形 {#364-concat}



軸に沿ってベクトルを1つのベクトルに連結します。軸以外のすべてのベクトル寸法は一致しなければなりません。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:float16(センサー)


**属性**


- axisint64の特長
  - 軸線{0,1,2,3}


<!-- PDF p.251 -->

#### 3.6.5 の汚染 {#365-convolution}



コンセプト



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1,31&#93;
  - ダイアレーション&#95;wの円錐&#91;1,31&#93;


**データ型制約**


- T1:float16(センサー)


<!-- PDF p.252 -->

#### 3.6.6 奥行きの進化 {#366-depthwiseconvolution}



深さ方向分離可能な汚染



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,8]
```


- 


```text
kernel_w∈[1,8]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;


**データ型制約**


- T1:float16(センサー)


<!-- PDF p.253 -->

#### 3.6.7 汚染のRelu {#367-convolutionrelu}



溶断コンボリューションとレル計算、出力=Relu(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.253 -->

#### 3.6.8 のconvolutionClip {#368-convolutionclip}



溶断したコンボリューションおよびクリップ計算、Output=Clip(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.253 -->

#### 3.6.9 汚染PRelu/LeakyRelu {#369-convolutionpreluleakyrelu}



溶断したコンボリューションとPRelu/LeakyRelu計算、出力 = PRelu(Conv(Input)))または出力 =



LeakyRelu(Conv(Input)) の仕様



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.253 -->

#### 3.6.10 進化追加 {#3610-convolutionadd}



溶断したコンボリューションと計算、Output=Add(Conv(Input0)、Input1)を追加します。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.253 -->

#### 3.6.11 進化シグマイド {#3611-convolutionsigmoid}



溶断コンボリューションとシグマイド計算、出力=シグマイド(コンブ(入力))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.253 -->

#### 3.6.12 進化タン {#3612-convolutiontanh}



溶断したコンボリューションとタン計算、出力=タン(コンブ(インプット))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.254 -->

#### 3.6.13 進化ソフトプラス {#3613-convolutionsoftplus}



溶断したコンボリューションとソフトプラス計算、Output=Softplus(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.254 -->

#### 3.6.14 進化ハードシグマイド {#3614-convolutionhardsigmoid}



溶断コンボリューションとハードシグマイド計算、出力=ハードシグマイド(コンブ(入力)))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.254 -->

#### 3.6.15 進化ハードスウェーデン {#3615-convolutionhardswish}



溶断したコンボリューションとハードスウィッシュ計算、Output=HardSwish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.254 -->

#### 3.6.16 の汚染 {#3616-convolutionelu}



溶断コンボリューションと溶融計算、出力=Elu(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.254 -->

#### 3.6.17 進化スウェーデン {#3617-convolutionswish}



溶断したコンボリューションとスウィッシュ計算、Output=Swish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.254 -->

#### 3.6.18 進化ミッシュ {#3618-convolutionmish}



溶断したコンボリューションとミッシュ計算、Output=Mish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.255 -->

#### 3.6.19 コンブトランポーズ {#3619-convtranspose}



トランスポーズの関与



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. In addition, the first-layer input


幅は制約を受けている。モデル入力の指示を参照してください。



```text
- **量化支持**
  - per-layer
```


- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;h の餌&#91;1、8&#93;
  - ストライド&#95;w 受託者&#91;1,8&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)。 パッドを設定する場合、次のサポートされていないことに注意してください。: カーネル&#95;h&#42;dilations&#95;h-dilations&#95;h‐pads&#95;top&lt;0; カーネル&#95;W&#42;dilations&#95;w‐dilations&#95;w-pad&#95;left&lt;0; stride&#95;H&#42; (高さ1-1) - パッド&#95;top+1&lt;output&#95;h; stride&#95;W&#42; (幅-1) - パッド&#95;left+1&lt;output&#95;w。
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
  - グループ: 1 だけサポートされます。num&#95;output は num&#95;input=num&#95;output だけなら、サポートされます。
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;
  - ダイアレーションが1,1と異なる場合、カーネル=(1,1)のみがサポートされています。


**データ型制約**


- T1:float16(センサー)


<!-- PDF p.256 -->

#### 3.6.20 ダイバーシティ {#3620-div}



多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ分割(C=A/B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:float(constTensor)


<!-- PDF p.257 -->

#### 3.6.21 拡大 {#3621-expand}



numpy.array(input) に似ている、与えられた形状と放送ルールを使用して入力テンソルをブロードキャストします。 &#42;numpy.ones(shape): 寸法は右揃えです。 各対応する寸法のペアは等しくなければならないか、それらのいずれかでなければなりません。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 形状:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:int64(センサー)


放送制約


- &#91;b,c,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,1,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,c,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,1,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,c,1,1&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;,w ∈&#91;1,8192&#93;


<!-- PDF p.257 -->

#### 3.6.22 LSTMの特長 {#3622-lstm}



長期短期記憶(LSTM) LSTM 拡張とバリアントは exLSTM という名前で、マークされているパラメータ(外部)は exLSTM に排他的です。 式は続きます:



```text
f = Sigmoid; g = Tanh; h = Tanh
i_t = f(x_t · W_i + h_{t-1} · R_i + Wb_i + Rb_i)
f_t = f(x_t · W_f + h_{t-1} · R_f + Wb_f + Rb_f)
c_t = f(x_t · W_c + h_{t-1} · R_c + Wb_c + Rb_c)
o_t = f(x_t · W_o + h_{t-1} · R_o + Wb_o + Rb_o)
C_t = f_t ⊙ C(t-1) + i_t ⊙ c_t
h_t = o_t ⊙ h(C_t)
```



**入力**


- X:T1
  - 形状:&#91;seq&#95;length、batch&#95;size、input&#95;size&#93;


```text
seqlength∈(0,8192]
```


- バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
inputsize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- W:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、input&#95;size&#93;


```text
inputsize∈(0,8192]
```


- 


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- R:T1
  - 形状:&#91;num&#95;directions、4&#42;hidden&#95;size、hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- B:T2
  - 形状:&#91;num&#95;directions、8&#42;hidden&#95;size&#93;


```text
hiddensize∈(0,8192]
```


- 
- numdirections:1or2
- 定量化サポート
  - パーレイヤー
  - チャネル
- シーケンス&#95;lens:T3 (任意)
  - 形状:&#91;batch&#95;size&#93;; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の複数のものでなければなりません。
    - 
- 初期&#95;h:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- 初期&#95;c:T1(任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**出力**


- Y:T1
  - 形状:&#91;seq&#95;長さ、num&#95;方向、batch&#95;サイズ、hidden&#95;size&#93;


```text
seqlength∈(0,8192]
```


- 
- numdirections:1or2; バッチサイズ調整(0,8192&#93;; 1よりも大きい値は4の倍でなければなりません。
- 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;h:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー
- Y&#95;c:T1 (任意)
  - 形状:&#91;num&#95;directions、batch&#95;size、hidden&#95;size&#93;
    - numdirections:1or2; batchsize∈(0,8192&#93;; values greater than 1 must be multiples of 4.
    - 


```text
hiddensize∈(0,8192]
```


- 
- 定量化サポート
  - パーレイヤー


**属性**


- 方向(外部):ひも
  - LSTM 処理方向を指定します。
  - 転送:LSTM の処理を転送します。
  - 逆:LSTM を後方に処理します。
  - 二方向: LSTM を両方の方向で処理します。
- シーケンス&#95;size(外部):int
  - LSTM入力のスパンサイズを指定します。制限なしですが、4へのアライメントは推奨されます。
- hidden&#95;size(外部):int
  - LSTMユニット内のサイズは、制限なしですが、8へのアライメントは推奨されます。
- proj&#95;size(外部):int
  - proj&#95;size 投影用; projsize 設計図&#91;0,hiddensize&#93;
  - 現在0に制限されているため、まだプロジェクションはサポートされていません。
- input&#95;forget(外部):int
  - cifg variant:1(T)or0(F) を選択します。現在 0 に制限されているため、まだサポートされていません。
- has&#95;projection(外部):int
  - 投影の変形:1(T)or0(F)。現在0に制限されているため、まだサポートされていません。
- input&#95;layout (外部):int
  - 対応する入力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;sizeとhidend&#95;sizeは、このopの提供する必要があります。
  - snc: このレイアウトの入力形状は、&#91;seqs、batches、input&#95;size&#93;です。
  - (sn)c: このレイアウトの入力形状は、&#91;seqs&#42;batches、input&#95;size、1&#93;です。
- output&#95;layout (外部):int
  - 対応する出力形状の意味で一貫したレイアウトを指定します。
  - 指定されたレイアウトと実際のバッチ&#95;size、シーケンス&#95;size、hiden&#95;size、およびこのopの方向を渡す必要があります。
  - sbnc: このレイアウトの出力形状は、&#91;seqs、方向、バッチ、hidden&#95;size&#93;です。
  - (sn)c: このレイアウトの出力形状は、&#91;seqsbatches、directioninput&#95;size、1,1&#93;です。


**データ型制約**


- T1:float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.260 -->

#### 3.6.23 最高 {#3623-max}



入力テンソルの要素を最大に計算します。



**入力**


- A:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**データ型制約**


- T1:float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.261 -->

#### 3.6.24 マル {#3624-mul}



多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ乗算(C=A&#42;B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:float(constTensor)


<!-- PDF p.262 -->

#### 3.6.25 MulReluの特長 {#3625-mulrelu}



溶融モールとレル計算、C=Relu(A&#42;B)。



**入力**


- 同じようにMul。


**出力**


- 同じようにMul。


**その他サポート**


- 多芯連携:対応


<!-- PDF p.262 -->

#### 3.6.26パッド {#3626-pad}



それぞれの軸(パッド)、モード(モード)、定数値(constant&#95;value)の先頭/エンドのパディング値の10代のデータを、生成し、パットされたテンソル(出力)を生成します。



**入力**


- データ:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- パッド:T2
  - 形状: &#91; バッチ &#95; スタート, チャンネル &#95; 開始、高さ &#95; 開始、幅 &#95; 開始、バッチ &#95; 終了, チャン·ネル &#95; 終了、高さ &#95; 端、幅 &#95; 終了 &#93;
- 定数&#95;value(任意):T3
  - 形状:&#91;1&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:int64(センサー)
- T3:float(スカラー)、int8(スカラー)、float16(スカラー)


**属性**


- mode:string (デフォルト定数)
  - 支えられたモード:定数、反映して下さい。
    - constant: unrestricted.


```text
reflectchannel∈(0,8192],height∈(0,8192],width∈(0,8176]
```


- 


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.263 -->

#### 3.6.27 MaxPoolの特長 {#3627-maxpool}



MaxPool は入力の tensor X を消費し、カーネルのサイズ、ストライド サイズおよびパッドの長さに従って最大 プールを適用します。 それはカーネルによって決定される入力の 10sor の最高の上りを計算し、出力の tensor Y により下げます。 出力空間形状は、明示的なパディング (パッド) か自動パディング (auto&#95;pad) が使用されるかどうかによって異なります。 explicit Padding だけはここに使用されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,8192]
```


- 


```text
width∈(0,8192]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
  - Note: カーネル&#95;h=1とカーネル&#95;w=1は、サポートされていない。
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.264 -->

#### 3.6.28 GlobalMaxPoolの特長 {#3628-globalmaxpool}



GlobalMaxPool は入力テンソル X をとり、各チャネル内の値に最大プールを適用します。 これは、入力の空間寸法に等しい kernel&#95;shape と MaxPool と同等です。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - kernel&#95;w の文字(0,7&#93;)。注記:Kernel&#95;h=1とKernel&#95;w=1は、サポートされていない。
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:float16(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.265 -->

#### 3.6.29 平均プール {#3629-averagepool}


- サポートされていない(ツールが関与する)。


<!-- PDF p.265 -->

#### 3.6.30 GlobalAveragePool(グローバルアヴァレージプール) {#3630-globalaveragepool}


- サポートされていない(ツールが関与する)。


<!-- PDF p.265 -->

#### 3.6.31 パン {#3631-pow}



```text
Z =XY
```



露出:入力データ(テンソル)と指数関数をとり、出力データ(テンソル)を生成します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- Y:T2
  - 形状:&#91;1&#93;
    - Currently supports only 0,1,2,3,0.5,‑0.5.


**出力**


- Z:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:int8(センサー)、int32(センサー)、int64(センサー)、float16(センサー)、float(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.266 -->

#### 3.6.32 巻き {#3632-relu}



負の入力センサー値をゼロに設定します。正の値が変更されずに残されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.266 -->

#### 3.6.33 クリップ/ReLU6 {#3633-cliprelu6}



クリップ入力センサーは、&#91;0,6&#93;に値します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.267 -->

#### 3.6.34 の PRelu {#3634-prelu}



学習可能なパラメータで負の入力センサー値をスケールアップ。正の値が変更されないまま。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- 斜面: PRelu係数。
  - 次元Cに沿って単一のスカラーまたは係数のみがサポートされています。


**データ型制約**


- T1:float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.267 -->

#### 3.6.35 リーキール {#3635-leakyrelu}



固定比で負の入力センサー値をスケールアップ。正の値が変更されないまま。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.268 -->

#### 3.6.36 形 {#3636-reshape}



入力データやエレメント数を変更することなく、指定した形状のテンソルを返します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)


**属性**


- 形状:int
  - 出力のテンソル形状を指定します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.268 -->

#### 3.6.37 のサイズ {#3637-resize}



入力テンソルのサイズを変更します。一般的に、各出力値は入力テンソルの近距離(サンプリング位置)の重み平均として計算されます。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- roi(任意):T2
  - 現在サポートされていない
- スケール(任意):T2
  - 各次元に沿ってスケール要因の配列。
- サイズ(任意):T3
  - 出力テンソルのターゲットサイズ。


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:フロート(センサー)
- T3:int64(センサー)


**属性**


- antialias:int (デフォルト 0)
  - 設定はサポートされていない。
- 軸線:int&#91;&#93;
  - 設定はサポートされていない。
- 座標&#95;transformation&#95;mode:strings (デフォルト「half&#95;pixel」)
  - 現在、ハーフ&#95;ピクセル、ピトルチ&#95;half&#95;ピクセルとアライメント&#95;cornersのみをサポートしています。
- cubic&#95;coeff&#95;a:float (デフォルト ‐0.75)
  - 設定はサポートされていない。
- 除外する&#95;outside:int (デフォルト 0)
  - 設定はサポートされていない。
- extrapolation&#95;value:float (デフォルト 0)
  - 設定はサポートされていない。
- keep&#95;aspect&#95;ratio&#95;policy:strings (デフォルトは「ストレッチ」)
  - 設定はサポートされていない。
- mode:strings (デフォルトは「nearest」)
  - 現在、最も近い線形のみが構成可能です。
- close&#95;mode:strings (デフォルトでは"round&#95;prefer&#95;floor")
  - 設定はサポートされていない。


サポート: 現在、整数因子2〜8で、幅と高さの整数のみがサポートされます。入力(1,c,1,1)は(1,c,h,w)に拡大することができます。



<!-- PDF p.270 -->

#### 3.6.38 スライス {#3638-slice}



NumPy のスライシングと同じルールを使用して、現在のベクトルのスライスを取得します。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:float16(センサー)


**属性**


- 開始:int(センサー)
  - スライス開始位置:制限なし。
- 終了:int(センサー)
  - スライス終了位置:制限なし。
- axes:int(センサー)
  - スライス軸選択:任意の軸 0〜3; 複数の軸を同時に選択することができます。
- ステップ:int(センサー)
  - スライスした軸に沿ってステップを選択します。
  - ときの高さ&#42;width==1&amp;&amp;channel%subc=0&amp;&amp;starts&#91;1&#93;%subc==0&amp;&amp;end&#91;1&#93;%subc==0&amp;&amp;steps&#91;1&#93;&lt;=subc、ステップはより異なる場合があります。 それ以外の場合は、SliceOPはNPUでのみステップ=&#91;1,1,1,1&#93;で実行します。


<!-- PDF p.270 -->

#### 3.6.39 ソフトマックス {#3639-softmax}



この演算子は、入力の正規化指数を計算します。



```text
Softmax(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 
- 幅:・軸=1、制限なし;


```text
· axis=3/‑1,width∈(0,8192]
```



また、トランポーズ仕様の制限を対象としています。



**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:float16(センサー)


**属性**


- 軸線:int64
  - softmax 軸線:1,3、チャネルおよび幅に対応する。


<!-- PDF p.271 -->

#### 3.6.40 exSoftmax13 {#3640-exsoftmax13}



この演算子は、入力の正規化指数を計算します。



```text
exSoftmax13(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 
- 幅:・軸=1、制限なし;


```text
· axis=3/‑1,width∈(0,8192]
```



また、トランポーズ仕様の制限を対象としています。



**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:float16(センサー)


**属性**


- 軸線:int64
  - softmax 軸線:1,3、チャネルおよび幅に対応する。


<!-- PDF p.272 -->

#### 3.6.41 exSoftmaxMask {#3641-exsoftmaxmask}


- 未対応の対応


<!-- PDF p.272 -->

#### 3.6.42 分割 {#3642-split}



ベクトルを num&#95;outputs ベクトルに分割し、そのサイズを軸線に沿って分割します。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - num&#95;outputs で決定した 1 つ以上の出力ベクトル。
  - 形状:分割で決定。
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:float16(センサー)


**属性**


- 軸線:int
  - 軸線{0,1,2,3}
- num&#95;outputs:int
- 分割:int(センサー)


<!-- PDF p.272 -->

#### 3.6.43 サブ {#3643-sub}


- 多方向性NumPyスタイルの放送をサポートする、要素的にバイナリの減算(C=A‐B)を実行します。


**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:float(constTensor)


<!-- PDF p.273 -->

#### 3.6.44 タイル {#3644-tile}



指定されたテンソルをタイルでタイル張り、NumPyタイルなどの放送なしで指示します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 繰り返し:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)


<!-- PDF p.274 -->

#### 3.6.45 トランポーズ {#3645-transpose}



入力テンソルをトランスポーズします。



**入力**


- X:T1
  - 形状:&#91;n1、c1、h1、w1&#93;
    - See the attribute list for detailed constraints.
  - 定量化サポート
    - per‑layer


**出力**


- Y:T1
  - 形状:&#91;n2、c2、h2、w2&#93;
    - See the attribute list for detailed constraints.
  - 定量化サポート
    - per‑layer


**属性**


- perm, 割込み軸の順序: 各パーマのフォローのための制約 (p=268435456,q=65536).
  - perm=&#91;0、1,2,3&#93;
    - Unrestricted
  - パーマ=&#91;0,1,3,2&#93;
    - T1:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - パーマ=&#91;0、2、3、1&#93;
    - T1:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;8
  - パーマ=&#91;0、2,1,3&#93;
    - T1:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
  - perm=&#91;0、3、1,2&#93;
    - T1:h1&#42;w1&lt;p,w1&lt;8192,h1&#42;c1&lt;p
  - パーマ=&#91;0、3,2,1&#93;
    - T1:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;8
  - パーマ=&#91;1,0,2,3&#93;
    - T1:h1&#42;w1&lt;8&#42;p,n1&lt;8192,h1&#42;w1&lt;p
  - パーマ=&#91;1,0,3,2&#93;
    - T1:h1%8=0,c1&#42;h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - パーマ=&#91;1,2,0,3&#93;
    - T1:n1&#42;w1&lt;p&#42;8,c1&#42;h1&#42;w1p,w1%8=0
  - perm=&#91;1,2,3,0&#93;
    - T1:h1&#42;w1&lt;p,n1&lt;p&#42;8,c1&#42;h1&#42;w1&lt;p&#42;8,n1&#42;w1&lt;p&#42;8
  - パーマ=&#91;1,3,0,2&#93;
    - T1:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%8=0
  - パーマ=&#91;1,3,2,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%8=0
  - perm=&#91;2,1,0,3&#93;
    - T1:c1&lt;8192,c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p
  - パーマ=&#91;2,1,3,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;8,c1&lt;8192,n1&#42;w1%4=0
  - パーマ=&#91;2,0,3,1&#93;
    - T1:c1&lt;8192,c1&#42;h1&#42;w1&lt;p
  - パーマ=&#91;2,0,1,3&#93;
    - T1:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%8=0
  - perm=&#91;2,3,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%8=0
  - パーマ=&#91;2,3,0,1&#93;
    - T1:h1&#42;w1&lt;8192,n1&#42;c1&lt;p
  - パーマ=&#91;3,0,2,1&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%8=0
  - perm=&#91;3、0、1,2&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%8=0
  - パーマ=&#91;3,2,0,1&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;c1&#42;w1&lt;p
  - パーマ=&#91;3,2,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;8,h1%8=0
  - パーマ=&#91;3、1,0、2&#93;
    - T1:h1&#42;w1&lt;p,c1&#42;w1&lt;8192,n1&#42;h1&lt;p
  - パーマ=&#91;3、1,2、0&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;h1&lt;p,n1&#42;c1&#42;w1&lt;p


**データ型制約**


- T1:int16(センサー)、float16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.276 -->

#### 3.6.46 ジグモイド {#3646-sigmoid}



出力テンソルを生成するために、入力テンソルにy=1/(1+exp(-x))要素を付加します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)


<!-- PDF p.276 -->

#### 3.6.47 タン {#3647-tanh}



各入力テンソル要素のハイパーボリックのtangentを計算します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:float16(センサー)


<!-- PDF p.276 -->

#### 3.6.48 ソフトプラス {#3648-softplus}



Softplus 要素を、y=ln(exp(x)+1) に指定します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:float16(センサー)


<!-- PDF p.277 -->

#### 3.6.49 ハードシグマイド {#3649-hardsigmoid}



y=max(0,min(1,alpha&#42;x+beta)) を入力テンソルに指定して出力テンソルを生成します。



```text
alpha=1/6，beta=0.5
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)


<!-- PDF p.277 -->

#### 3.6.50 ハードスウェーデン {#3650-hardswish}



回答 HardSwish 要素単位:y = x &#42; max(0, min(1, alpha &#42; x + beta)) = x &#42; HardSigmoid&lt;alpha,beta&gt;(x), alpha=1/6,beta=0.5.



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:float16(センサー)


<!-- PDF p.278 -->

#### 3.6.51 の Elu {#3651-elu}



は、f(x)=alpha&#42;(exp(x)-1.)forx&lt;0,f(x)=xforx&gt;=0要素をそれぞれ出力のテンソルを、alpha=1で生成します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)


<!-- PDF p.278 -->

#### 3.6.52 exSwish {#3652-exswish}



ジグモイドリニアユニットの要素を同様に適用します。スウィッシュはSiLUとも呼ばれます:y=x&#42;sigmoid(x)。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:float16(センサー)


<!-- PDF p.278 -->

#### 3.6.53 exMish {#3653-exmish}



返信 誤り(x)=x &#42; タン(softplus (x))=x &#42; tanh(ln(1+e^{x}))) は、出力のテンソルを生成するために、入力テンソルに要素的に要素を生成します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)


<!-- PDF p.279 -->

#### 3.6.54 exGelu {#3654-exgelu}



y =x•Φ(x) を入力テンソルに指定して出力テンソルを生成する。 Φ(x)がtanhにセットされるとき、



```text
y = 0.5 * x * (1 + Tanh(sqrt(2/π) * (x + 0.044715 * x^3)))
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)


<!-- PDF p.279 -->

#### 3.6.55 どこ {#3655-where}



マスク&#95;tensor によると x&#95;tensor または y&#95;tensor から値を選択します。真は対応する x&#95;tensor 値を選択します。そうしないと y&#95;tensor 値。



**入力**


- マスク&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.
- x&#95;tensor:&#42;T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.
- y&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.


**出力**


- 出力:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:bool (センサー)
- T2:float16(センサー)


<!-- PDF p.280 -->

#### 3.6.56 exConvStreaming {#3656-exconvstreaming}



スピーチモデルのレイテンシを減らすために、元のコンボリューション入力は時間枠の区分に分けられます。各セグメントは別々に組み込まれており、結果はその後の時間枠のためにキャッシュされ、ストリーミングオーディオ処理を可能にします。



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: currently width=1 is supported.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;


**データ型制約**


- T1:float16(センサー)


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.281 -->

#### 3.6.57 exConvStreamingPRelu/LeakyRelu {#3657-exconvstreamingpreluleakyrelu}



溶融exConvStreamingおよびPRelu/LeakyRelu計算、出力=PRelu(exConvStreaming(入力)または



```text
Output=
```



LeakyRelu(exConvStreaming(入力))



説明と制限は、exConvStreamingと同じです。



<!-- PDF p.282 -->

#### 3.6.58 exGlu {#3658-exglu}



ゲートリニアユニット機能。入力行列の先頭半分とbは2番目のハーフです。



```text
GLU(a,b)=a⊗σ(b)
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル/2、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:float16(センサー)


**属性**


- axis:int(デフォルト=1)
  - 入力を分割する寸法。
  - 制約: 1 だけをサポート


<!-- PDF p.282 -->

#### 3.6.59 exMatMul {#3659-exmatmul}



マトリックスの乗算



```text
Y =
  A · B + C   if c_type = "add"
  A · B * C   if c_type = "mul"
```



**入力**


- A:T1
  - 形状:&#91;b、k、1、n&#93;
    - k ∈(0,8192&#93;
  - 定量化サポート
    - per‑layer
- B:T1
  - 形状:&#91;b、k、1、m&#93;
  - 定量化サポート
    - per‑layer
- C (任意):T1、T2
  - 形状:&#91;b、n、1、m&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- Y:T1
  - 形状:&#91;b、n、1、m&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:フロート(センサー)


**属性**


- c&#95;type:strings(デフォルト「追加」)
  - 追加またはマルチプルするかどうかを指定するには、C を追加または mul を選択します。


<!-- PDF p.283 -->

#### 3.6.60 exWindow {#3660-exwindow}



exWindow は、swin&#95;transformer の window&#95;partition と window&#95;reverse から派生します。元の紙では、入力機能は window&#95;size×window&#95;size の非重複ウィンドウに分割されます。入力および出力機能は 4 次元形状、高さと幅の両方で分割する必要があります。PyTorch の実装は次のとおりです。



```text
def window_partition(x, window_size):
  """
  Args:
    x: (B, C, H, W)
    window_size (int): window size
  Returns:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
  """
  B, C, H, W = x.shape
  x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
  windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size*window_size)
  return windows
def window_reverse(windows, window_size, H, W):
  """
  Args:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
    window_size (int): Window size
    H (int): Height of image
    W (int): Width of image
  Returns:
    x: (B, C, H, W)
  """
  B,C,_,_ = windows.shape
  x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
  x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
  return x
```



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:float16(センサー)


**属性**


- モード:string
  - 支えられたモード:仕切り、逆、仕切り&#95;num&#95;first。
    - partition: see the window&#95;partition implementation.
    - reverse: see the window&#95;reverse implementation.
    - partition&#95;num&#95;first differs from partition in that its H,W are divided according to num&#95;windows, whereas partition divides H,W according to window&#95;sizes.
- window&#95;sizes:listofints の一覧
  - 2次元ウィンドウサイズベクトル、各ウィンドウの高さと幅を定義します。各ウィンドウ内の注意計算と機能抽出は、このサイズを使用します。
- num&#95;windows:listofintsの
  - 2次元ウィンドウ数のベクトル、入力機能高さと幅が分割されるウィンドウ数を定義します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.286 -->

### 3.7 RV1103B/RV1106B {#37-rv1103brv1106b}



<!-- PDF p.286 -->

#### 3.7.1 追加 {#371-add}



多方向性NumPyスタイルの放送をサポートする、要素的にバイナリー追加(C=A+B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:float(constTensor)


<!-- PDF p.286 -->

#### 3.7.2 追加Relu {#372-addrelu}



溶断添加と溶融計算、C=Relu(A+B)。



**入力**


- 同じように追加します。


**出力**


- 同じように追加します。


**その他サポート**


- 多芯連携:対応


<!-- PDF p.287 -->

#### 3.7.3 バッチノーマライズ {#373-batchnormalization}



https://arxiv.org/abs/1502.03167.で記述されているように入力のテンソルへのバッチ正規化をです



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)


**属性**


- epsilon:float (デフォルト=1e‐5)
  - 分割を0で防止するために標準偏差で割った時に、実値が加算されます。
  - エスプレッソ(0,∞&#93;)
- モーメント:フロート
  - トレーニング中に使われる移動平均パラメータ。


<!-- PDF p.287 -->

#### 3.7.4 円錐形 {#374-concat}



軸に沿ってベクトルを1つのベクトルに連結します。軸以外のすべてのベクトル寸法は一致しなければなりません。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)


**属性**


- axisint64の特長
  - 軸線{0,1,2,3}


<!-- PDF p.288 -->

#### 3.7.5 導入 {#375-convolution}



コンセプト



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1,31&#93;
  - ダイアレーション&#95;wの円錐&#91;1,31&#93;


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.289 -->

#### 3.7.6 奥行きの進化 {#376-depthwiseconvolution}



深さ方向分離可能な汚染



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. Additional limits apply to the first-layer input width; see the model-input description.
  - 定量化サポート
    - per‑layer
- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,8]
```


- 


```text
kernel_w∈[1,8]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;hの貯蔵&#91;1、7&#93;
  - ストライド&#95;wの貯蔵&#91;1、7&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.290 -->

#### 3.7.7 汚染のRelu {#377-convolutionrelu}



溶断コンボリューションとレル計算、出力=Relu(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.290 -->

#### 3.7.8 回帰クリップ {#378-convolutionclip}



溶断したコンボリューションおよびクリップ計算、Output=Clip(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.290 -->

#### 3.7.9 汚染PRelu/LeakyRelu {#379-convolutionpreluleakyrelu}



溶断したコンボリューションとPRelu/LeakyRelu計算、出力 = PRelu(Conv(Input)))または出力 =



LeakyRelu(Conv(Input)) の仕様



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.290 -->

#### 3.7.10 進化追加 {#3710-convolutionadd}



溶断したコンボリューションと計算、Output=Add(Conv(Input0)、Input1)を追加します。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.290 -->

#### 3.7.11 進化シグマイド {#3711-convolutionsigmoid}



溶断コンボリューションとシグマイド計算、出力=シグマイド(コンブ(入力))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.290 -->

#### 3.7.12 進化タン {#3712-convolutiontanh}



溶断したコンボリューションとタン計算、出力=タン(コンブ(インプット))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.291 -->

#### 3.7.13 進化Softplus {#3713-convolutionsoftplus}



溶断したコンボリューションとソフトプラス計算、Output=Softplus(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.291 -->

#### 3.7.14 進化ハードシグマイド {#3714-convolutionhardsigmoid}



溶断コンボリューションとハードシグマイド計算、出力=ハードシグマイド(コンブ(入力)))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.291 -->

#### 3.7.15 進化ハードスウェーデン {#3715-convolutionhardswish}



溶断したコンボリューションとハードスウィッシュ計算、Output=HardSwish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.291 -->

#### 3.7.16 の汚染 {#3716-convolutionelu}



溶断コンボリューションと溶融計算、出力=Elu(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.291 -->

#### 3.7.17 進化スウェーデン {#3717-convolutionswish}



溶断したコンボリューションとスウィッシュ計算、Output=Swish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.291 -->

#### 3.7.18 進化精神 {#3718-convolutionmish}



溶断したコンボリューションとミッシュ計算、Output=Mish(Conv(Input))。



説明と仕様の制限は、Convolutionと同じです。



<!-- PDF p.292 -->

#### 3.7.19 コンブトランポーズ {#3719-convtranspose}



トランスポーズの関与



**入力**


- 入力&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
    - width: when dilated&#95;kernel&#95;h&gt;1, width&lt;16383. In addition, the first-layer input


幅は制約を受けている。モデル入力の指示を参照してください。



```text
- **量化支持**
  - per-layer
```


- 体重:T1
  - 形状:&#91;output&#95;channel、input&#95;channel、kernel&#95;h、kernel&#95;W&#93;


```text
kernel_h∈[1,31]
```


- 


```text
kernel_w∈[1,31]
```


- 
- 定量化サポート
  - パーレイヤー
  - チャネル


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**属性**


- ストライド:int(strides&#95;h、strides&#95;w)
  - ストライド&#95;h の餌&#91;1、8&#93;
  - ストライド&#95;w 受託者&#91;1,8&#93;
- パッド:int (パッド&#95;top、パッド&#95;left、パッド&#95;bottom、パッド&#95;right)。 パッドを設定する場合、次のサポートされていないことに注意してください。: カーネル&#95;h&#42;dilations&#95;h-dilations&#95;h‐pads&#95;top&lt;0; カーネル&#95;W&#42;dilations&#95;w‐dilations&#95;w-pad&#95;left&lt;0; stride&#95;H&#42; (高さ1-1) - パッド&#95;top+1&lt;output&#95;h; stride&#95;W&#42; (幅-1) - パッド&#95;left+1&lt;output&#95;w。
  - パッド&#95;topの貯蔵&#91;0、15&#93;
  - パッド&#95;leftのアッセンブリ&#91;0、15&#93;
  - パッド&#95;bottomの餌&#91;0、15&#93;
  - パッド&#95;rightのアッセンブリ&#91;0、15&#93;
- グループ:int
  - グループ: 1 だけサポートされます。num&#95;output は num&#95;input=num&#95;output だけなら、サポートされます。
- 関係:int (dilations&#95;hのディレーション&#95;w)
  - ダイアレーション&#95;hの瓶&#91;1、32&#93;
  - ダイアレーション&#95;wの貯蔵&#91;1、32&#93;
  - ダイアレーションが1,1と異なる場合、カーネル=(1,1)のみがサポートされています。


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.293 -->

#### 3.7.20 ConvTranposeRelu(コンブトランポーズ) {#3720-convtranposerelu}



溶断コンボトランポーズとレル計算、出力=Relu(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.293 -->

#### 3.7.21 ConvTranposeClip(コンブ・トランポーズ) {#3721-convtranposeclip}



溶断コンボトランポーズとクリップの計算、Output=Clip(ConvTranpose(Input))。



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.293 -->

#### 3.7.22 ConvTranposePRelu/LeakyRelu {#3722-convtranposepreluleakyrelu}



溶融コンボトランポーズとPRelu/LeakyRelu計算、Output=PRelu(ConvTranpose(Input))またはOutput=



LeakyRelu(ConvTranpose(Input)) の使い方



説明と仕様の制限は、ConvTransposeと同じです。



<!-- PDF p.293 -->

#### 3.7.23 ダイバーシティ {#3723-div}



多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ分割(C=A/B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:float16(センサー)
- T2:float(constTensor)


<!-- PDF p.294 -->

#### 3.7.24 拡大 {#3724-expand}



numpy.array(input) に似ている、与えられた形状と放送ルールを使用して入力テンソルをブロードキャストします。 &#42;numpy.ones(shape): 寸法は右揃えです。 各対応する寸法のペアは等しくなければならないか、それらのいずれかでなければなりません。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 形状:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:int64(センサー)


放送制約


- &#91;b,c,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,1,1,w&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;
- &#91;b,c,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,1,h,1&#93;‑&gt;&#91;b,c,h,w&#93;,w ∈&#91;1,8192&#93;
- &#91;b,c,1,1&#93;‑&gt;&#91;b,c,h,w&#93;,h∈&#91;1,8192&#93;,w ∈&#91;1,8192&#93;


<!-- PDF p.295 -->

#### 最高3.7.25 {#3725-max}



入力テンソルの要素を最大に計算します。



**入力**


- A:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**データ型制約**


- T1:int8(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.295 -->

#### 3.7.26 マル {#3726-mul}



多方向性NumPyスタイルの放送をサポートする、要素単位のバイナリ乗算(C=A&#42;B)を実行します。



**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:float(constTensor)


<!-- PDF p.296 -->

#### 3.7.27 MulRelu(ムルレル) {#3727-mulrelu}



溶融モールとレル計算、C=Relu(A&#42;B)。



**入力**


- 同じようにMul。


**出力**


- 同じようにMul。


**その他サポート**


- 多芯連携:対応


<!-- PDF p.296 -->

#### 3.7.28パッド {#3728-pad}



それぞれの軸(パッド)、モード(モード)、定数値(constant&#95;value)の先頭/エンドのパディング値の10代のデータを、生成し、パットされたテンソル(出力)を生成します。



**入力**


- データ:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- パッド:T2
  - 形状: &#91; バッチ &#95; スタート, チャンネル &#95; 開始、高さ &#95; 開始、幅 &#95; 開始、バッチ &#95; 終了, チャン·ネル &#95; 終了、高さ &#95; 端、幅 &#95; 終了 &#93;
- 定数&#95;value(任意):T3
  - 形状:&#91;1&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:int64(センサー)
- T3:float(スカラー)、int8(スカラー)、float16(スカラー)


**属性**


- mode:string (デフォルト定数)
  - 支えられたモード:定数、反映して下さい。
    - constant: unrestricted.


```text
reflectchannel∈(0,8192],height∈(0,8192],width∈(0,8176]
```


- 


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.297 -->

#### 3.7.29 MaxPoolの特長 {#3729-maxpool}



MaxPool は入力の tensor X を消費し、カーネルのサイズ、ストライド サイズおよびパッドの長さに従って最大 プールを適用します。 それはカーネルによって決定される入力の 10sor の最高の上りを計算し、出力の tensor Y により下げます。 出力空間形状は、明示的なパディング (パッド) か自動パディング (auto&#95;pad) が使用されるかどうかによって異なります。 explicit Padding だけはここに使用されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.298 -->

#### 3.7.30 GlobalMaxPoolの特長 {#3730-globalmaxpool}



GlobalMaxPool は入力テンソル X をとり、各チャネル内の値に最大プールを適用します。 これは、入力の空間寸法に等しい kernel&#95;shape と MaxPool と同等です。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


```text
channel∈(0,8192]
```


- 


```text
height∈(0,7]
```


- 


```text
width∈(0,7]
```


- 


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**属性**


- カーネル&#95;shape:int64(kernel&#95;h、kernel&#95;w)
  - カーネル&#95;hアレイ(0,7&#93;)
  - カーネル&#95;wアッセンブル(0,7&#93;)
- auto&#95;pad:string
  - モードをパディング: NOTSET のみがサポートされます。
- ceil&#95;mode:int64 の
  - 天井や床を使った出力形状の計算:未対応
- ストライド:int64(strides&#95;h、strides&#95;w)
  - ストライド&#95;hアッセンブル(0,8&#93;)
  - シュライド&#95;wアッセンブル(0,8&#93;)
- カウント&#95;include&#95;pad:int64&#91;&#93;
  - count&#95;include&#95;pad は、計算のパッド値を含むかどうかです。
- パッド:int64 (pad&#95;top、pad&#95;left、pad&#95;bottom、pad&#95;right)
  - パッド&#95;topのアッセンブル&#91;0、7&#93;
  - パッド&#95;左記&#91;0、7&#93;
  - パッド&#95;bottomの&#91;0、7&#93;
  - パッド&#95;リットルの容器&#91;0、7&#93;


**データ型制約**


- T1:int8(センサー)
- T2:フロート(センサー)
- T3:float(スカラー)


<!-- PDF p.299 -->

#### 3.7.31 平均プール {#3731-averagepool}


- サポートされていない(ツールが関与する)。


<!-- PDF p.299 -->

#### 3.7.32 グローバルアヴァレージプール {#3732-globalaveragepool}


- サポートされていない(ツールが関与する)。


<!-- PDF p.299 -->

#### 3.7.33 巻き {#3733-relu}



負の入力センサー値をゼロに設定します。正の値が変更されずに残されます。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.300 -->

#### 3.7.34 クリップ/ReLU6 {#3734-cliprelu6}



クリップ入力センサーは、&#91;0,6&#93;に値します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.301 -->

#### 3.7.35 PReluの特長 {#3735-prelu}



学習可能なパラメータで負の入力センサー値をスケールアップ。正の値が変更されないまま。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer/per‑channel


**属性**


- 斜面: PRelu係数。
  - 次元Cに沿って単一のスカラーまたは係数のみがサポートされています。


**データ型制約**


- T1:int8(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.301 -->

#### 3.7.36 リーキール {#3736-leakyrelu}



固定比で負の入力センサー値をスケールアップ。正の値が変更されないまま。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - None


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.302 -->

#### 3.7.37 形容 {#3737-reshape}



入力データやエレメント数を変更することなく、指定した形状のテンソルを返します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)


**属性**


- 形状:int
  - 出力のテンソル形状を指定します。


**その他サポート**


- マルチコア連携:未対応


<!-- PDF p.302 -->

#### 3.7.38 サイズをリサイズ {#3738-resize}



入力テンソルのサイズを変更します。一般的に、各出力値は入力テンソルの近距離(サンプリング位置)の重み平均として計算されます。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- roi(任意):T2
  - 現在サポートされていない
- スケール(任意):T2
  - 各次元に沿ってスケール要因の配列。
- サイズ(任意):T3
  - 出力テンソルのターゲットサイズ。


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:フロート(センサー)
- T3:int64(センサー)


**属性**


- antialias:int (デフォルト 0)
  - 設定はサポートされていない。
- 軸線:int&#91;&#93;
  - 設定はサポートされていない。
- 座標&#95;transformation&#95;mode:strings (デフォルト「half&#95;pixel」)
  - 現在、ハーフ&#95;ピクセル、ピトルチ&#95;half&#95;ピクセルとアライメント&#95;cornersのみをサポートしています。
- cubic&#95;coeff&#95;a:float (デフォルト ‐0.75)
  - 設定はサポートされていない。
- 除外する&#95;outside:int (デフォルト 0)
  - 設定はサポートされていない。
- extrapolation&#95;value:float (デフォルト 0)
  - 設定はサポートされていない。
- keep&#95;aspect&#95;ratio&#95;policy:strings (デフォルトは「ストレッチ」)
  - 設定はサポートされていない。
- mode:strings (デフォルトは「nearest」)
  - 現在、最も近い線形のみが構成可能です。
- close&#95;mode:strings (デフォルトでは"round&#95;prefer&#95;floor")
  - 設定はサポートされていない。


サポート: 現在、整数因子2〜8で、幅と高さの整数のみがサポートされます。入力(1,c,1,1)は(1,c,h,w)に拡大することができます。



<!-- PDF p.304 -->

#### 3.7.39 スライス {#3739-slice}



NumPy のスライシングと同じルールを使用して、現在のベクトルのスライスを取得します。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)


**属性**


- 開始:int(センサー)
  - スライス開始位置:制限なし。
- 終了:int(センサー)
  - スライス終了位置:制限なし。
- axes:int(センサー)
  - スライス軸選択:任意の軸 0〜3; 複数の軸を同時に選択することができます。
- ステップ:int(センサー)
  - スライスした軸に沿ってステップを選択します。
  - ときの高さ&#42;width==1&amp;&amp;channel%subc=0&amp;&amp;starts&#91;1&#93;%subc==0&amp;&amp;end&#91;1&#93;%subc==0&amp;&amp;steps&#91;1&#93;&lt;=subc、ステップはより異なる場合があります。 それ以外の場合は、SliceOPはNPUでのみステップ=&#91;1,1,1,1&#93;で実行します。


<!-- PDF p.304 -->

#### 3.7.40 Softmaxの {#3740-softmax}



この演算子は、入力の正規化指数を計算します。



```text
Softmax(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;、トランク仕様制限の対象。


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)


**属性**


- 軸線:int64
  - softmax 軸線:1,3、チャネルおよび幅に対応する。


<!-- PDF p.305 -->

#### 3.7.41 exSoftmax13 {#3741-exsoftmax13}



この演算子は、入力の正規化指数を計算します。



```text
exSoftmax13(input, axis) = exp(input - max(input, axis)) / Σ_axis exp(input - max(input, axis))
```



「axis」属性は、Softmax が適用されている寸法を指定します。出力テンソルは同じ形状を持ち、対応する入力の Softmax 値が含まれています。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;、トランク仕様制限の対象。


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)


**属性**


- 軸線:int64
  - softmax 軸線:1,3、チャネルおよび幅に対応する。


<!-- PDF p.305 -->

#### 3.7.42 exSoftmaxMask {#3742-exsoftmaxmask}


- 未対応の対応


<!-- PDF p.306 -->

#### 3.7.43 分割 {#3743-split}



ベクトルを num&#95;outputs ベクトルに分割し、そのサイズを軸線に沿って分割します。



**入力**


- 入力&#95;tensor:T
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T
  - num&#95;outputs で決定した 1 つ以上の出力ベクトル。
  - 形状:分割で決定。
  - 定量化サポート
    - per‑layer


**データ型制約**


- T:int8(センサー)


**属性**


- 軸線:int
  - 軸線{0,1,2,3}
- num&#95;outputs:int
- 分割:int(センサー)


<!-- PDF p.306 -->

#### 3.7.44 サブ {#3744-sub}


- 多方向性NumPyスタイルの放送をサポートする、要素的にバイナリの減算(C=A‐B)を実行します。


**入力**


- A:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;
- B:T1,T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - &#91;b,c,1,1&#93;
    - &#91;scalar&#93;


**出力**


- C:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:float(constTensor)


<!-- PDF p.307 -->

#### 3.7.45 タイル {#3745-tile}



指定されたテンソルをタイルでタイル張り、NumPyタイルなどの放送なしで指示します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
- 繰り返し:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)、float16(センサー)
- T2:int64(センサー)


<!-- PDF p.307 -->

#### 3.7.46 トランスポーズ {#3746-transpose}



入力テンソルをトランスポーズします。



**入力**


- X:T1
  - 形状:&#91;n1、c1、h1、w1&#93;
    - See the attribute list for detailed constraints.
  - 定量化サポート
    - per‑layer


**出力**


- Y:T1,T2
  - 形状:&#91;n2、c2、h2、w2&#93;
    - See the attribute list for detailed constraints.
  - 定量化サポート
    - per‑layer


**属性**


- perm, 割込み軸の順序: 各パーマのフォローのための制約 (p=268435456,q=65536).
  - perm=&#91;0、1,2,3&#93;
    - Unrestricted
  - パーマ=&#91;0,1,3,2&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - パーマ=&#91;0、2、3、1&#93;
    - T1:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;16
    - T2:c1&lt;8192,h1&#42;w1%8=0，w1&#42;c1&lt;p&#42;8
  - パーマ=&#91;0、2,1,3&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&#42;w1&lt;p
  - perm=&#91;0、3、1,2&#93;
    - T1,T2:h1&#42;w1&lt;p,w1&lt;8192,h1&#42;c1&lt;p
  - パーマ=&#91;0、3,2,1&#93;
    - T1:h1%16=0,h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;16
    - T2:h1%8=0,h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q,c1&lt;p&#42;8
  - パーマ=&#91;1,0,2,3&#93;
    - T1:h1&#42;w1&lt;16&#42;p,n1&lt;8192,h1&#42;w1&lt;p
    - T2:h1&#42;w1&lt;8&#42;p,n1&lt;8192,h1&#42;w1&lt;p
  - パーマ=&#91;1,0,3,2&#93;
    - T1:h1%16=0,c1&#42;h1&#42;w1&lt;16&#42;p,h1&#42;w1&lt;2&#42;q
    - T2:h1%8=0,c1&#42;h1&#42;w1&lt;8&#42;p,h1&#42;w1&lt;2&#42;q
  - パーマ=&#91;1,2,0,3&#93;
    - T1:n1&#42;w1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p,w1%16=0
    - T2:n1&#42;w1&lt;p&#42;8,c1&#42;h1&#42;w1p,w1%8=0
  - perm=&#91;1,2,3,0&#93;
    - T1:h1&#42;w1&lt;p,n1&lt;p&#42;16,c1&#42;h1&#42;w1&lt;p&#42;16,n1&#42;w1&lt;p&#42;16
    - T2:h1&#42;w1&lt;p,n1&lt;p&#42;8,c1&#42;h1&#42;w1&lt;p&#42;8,n1&#42;w1&lt;p&#42;8
  - パーマ=&#91;1,3,0,2&#93;
    - T1:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%16=0
    - T2:c1&#42;w1&lt;8192,n1&#42;h1&lt;p,w1%8=0
  - パーマ=&#91;1,3,2,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;h1&lt;p,w1&lt;8192,w1%8=0
  - perm=&#91;2,1,0,3&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p
  - パーマ=&#91;2,1,3,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;16,c1&lt;8192,n1&#42;w1%4=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;w1&lt;p&#42;8,c1&lt;8192,n1&#42;w1%4=0
  - パーマ=&#91;2,0,3,1&#93;
    - T1,T2:c1&lt;8192,c1&#42;h1&#42;w1&lt;p
  - パーマ=&#91;2,0,1,3&#93;
    - T1:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%16=0
    - T2:n1&#42;c1&#42;h1&#42;w1&lt;p,h1&#42;w1%8=0
  - perm=&#91;2,3,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,n1&#42;c1&lt;p,h1&#42;w1&lt;8192,h1&#42;w1%8=0
  - パーマ=&#91;2,3,0,1&#93;
    - T1,T2:h1&#42;w1&lt;8192,n1&#42;c1&lt;p
  - パーマ=&#91;3,0,2,1&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;w1%8=0
  - perm=&#91;3、0、1,2&#93;
    - T1:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%16=0
    - T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,c1&#42;h1&lt;p,n1&#42;w1&lt;8192,n1&#42;h1&#42;w1%8=0
  - パーマ=&#91;3,2,0,1&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;c1&#42;w1&lt;p
  - パーマ=&#91;3,2,1,0&#93;
    - T1:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;16,h1%16=0
    - T2:c1&#42;h1&#42;w1&lt;p,h1&#42;w1&lt;8192,2&#42;h1&#42;w1&lt;q,n1&#42;c1&lt;p&#42;8,h1%8=0
  - パーマ=&#91;3、1,0、2&#93;
    - T1,T2:h1&#42;w1&lt;p,c1&#42;w1&lt;8192,n1&#42;h1&lt;p
  - パーマ=&#91;3、1,2、0&#93;
    - T1,T2:h1&#42;w1&lt;p,n1&#42;c1&lt;8192,n1&#42;h1&lt;p,n1&#42;c1&#42;w1&lt;p


**データ型制約**


- T1:int8(センサー)
- T2:int16(センサー)


**その他サポート**


- マルチコア連携:現在サポートされていません。


<!-- PDF p.310 -->

#### 3.7.47 シグマノイド {#3747-sigmoid}



出力テンソルを生成するために、入力テンソルにy=1/(1+exp(-x))要素を付加します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.310 -->

#### 3.7.48 タン {#3748-tanh}



各入力テンソル要素のハイパーボリックのtangentを計算します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.311 -->

#### 3.7.49 ソフトプラス {#3749-softplus}



Softplus 要素を、y=ln(exp(x)+1) に指定します。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.311 -->

#### 3.7.50 ハードシグマノイド {#3750-hardsigmoid}



y=max(0,min(1,alpha&#42;x+beta)) を入力テンソルに指定して出力テンソルを生成します。



```text
alpha=1/6，beta=
```


- (0) 5


**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.312 -->

#### 3.7.51 ハードスウェーデン {#3751-hardswish}



回答 HardSwish 要素単位、y = x &#42; max(0, min(1, alpha &#42; x + beta)) = x &#42; HardSigmoid&lt;alpha,beta&gt;(x), アルファ=1/6,



```text
beta=0.5
```



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.312 -->

#### 3.7.52 の溶物 {#3752-elu}



は、f(x)=alpha&#42;(exp(x)-1.)forx&lt;0,f(x)=xforx&gt;=0要素をそれぞれ出力のテンソルを、alpha=1で生成します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.313 -->

#### 3.7.53 exSwish {#3753-exswish}



ジグモイドリニアユニットの要素を同様に適用します。スウィッシュはSiLUとも呼ばれます:y=x&#42;sigmoid(x)。



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.313 -->

#### 3.7.54 exMish {#3754-exmish}



返信 誤り(x)=x &#42; タン(softplus (x))=x &#42; tanh(ln(1+e^{x}))) は、出力のテンソルを生成するために、入力テンソルに要素的に要素を生成します。



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.313 -->

#### 3.7.55 exGelu {#3755-exgelu}



y =x•Φ(x) を入力テンソルに指定して出力テンソルを生成する。 Φ(x)がtanhにセットされるとき、



```text
$y=
```


- (0) 5&#42;x&#42; (\sqrt{\frac{2}{\pi}}) の1つ &#42;(x+0.044715&#42;x^3)))$


**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)


<!-- PDF p.314 -->

#### 3.7.56 どこ {#3756-where}



マスク&#95;tensor によると x&#95;tensor または y&#95;tensor から値を選択します。真は対応する x&#95;tensor 値を選択します。そうしないと y&#95;tensor 値。



**入力**


- マスク&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.
- x&#95;tensor:&#42;T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.
- y&#95;tensor:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
  - 放送制約
    - Broadcasting constraints are the same as for Expand.


**出力**


- 出力:T2
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:bool (センサー)
- T2:int8(センサー)


<!-- PDF p.315 -->

#### 3.7.57 exGlu {#3757-exglu}



ゲートリニアユニット機能。入力行列の先頭半分とbは2番目のハーフです。



```text
GLU(a,b)=a⊗σ(b)
```



**入力**


- 入力:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;
  - 定量化サポート:per-layer


**出力**


- 出力:T1
  - 形状:&#91;batch、チャンネル/2、高さ、幅&#93;
  - 定量化サポート:per-layer


**データ型制約**


- T1:int8(センサー)


**属性**


- axis:int(デフォルト=1)
  - 入力を分割する寸法。
  - 制約: 1 だけをサポート


<!-- PDF p.315 -->

#### 3.7.58 exMatMul {#3758-exmatmul}



マトリックスの乗算



```text
Y =
  A · B + C   if c_type = "add"
  A · B * C   if c_type = "mul"
```



**入力**


- A:T1
  - 形状:&#91;b、k、1、n&#93;
    - k ∈(0,8192&#93;
  - 定量化サポート
    - per‑layer
- B:T1
  - 形状:&#91;b、k、1、m&#93;
  - 定量化サポート
    - per‑layer
- C (任意):T1、T2
  - 形状:&#91;b、n、1、m&#93;
  - 定量化サポート
    - per‑layer
  - 放送支援
    - Supports broadcasting along any dimension.
    - Broadcasting constraints are the same as for Expand.


**出力**


- Y:T1
  - 形状:&#91;b、n、1、m&#93;
  - 定量化サポート
    - per‑layer


**データ型制約**


- T1:int8(センサー)
- T2:フロート(センサー)


**属性**


- c&#95;type:strings(デフォルト「追加」)
  - 追加またはマルチプルするかどうかを指定するには、C を追加または mul を選択します。


<!-- PDF p.316 -->

#### 3.7.59 exWindow {#3759-exwindow}



exWindow は、swin&#95;transformer の window&#95;partition と window&#95;reverse から派生します。元の紙では、入力機能は window&#95;size×window&#95;size の非重複ウィンドウに分割されます。入力および出力機能は 4 次元形状、高さと幅の両方で分割する必要があります。PyTorch の実装は次のとおりです。



```text
def window_partition(x, window_size):
  """
  Args:
    x: (B, C, H, W)
    window_size (int): window size
  Returns:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
  """
  B, C, H, W = x.shape
  x = x.view(B, C, H // window_size, window_size, W // window_size, window_size)
  windows = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, -1, window_size*window_size)
  return windows
def window_reverse(windows, window_size, H, W):
  """
  Args:
    windows: (B, C, num_windows*num_windows, window_size*window_size)
    window_size (int): Window size
    H (int): Height of image
    W (int): Width of image
  Returns:
    x: (B, C, H, W)
  """
  B,C,_,_ = windows.shape
  x = windows.view(B, C, H // window_size, W // window_size, window_size, window_size)
  x = x.permute(0, 1, 2, 4, 3, 5).contiguous().view(B, C, H, W)
  return x
```



**入力**


- X:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**出力**


- Y:T1
  - 形状:&#91;batch、チャンネル、高さ、幅&#93;


**データ型制約**


- T1:int8(センサー)


**属性**


- モード:string
  - 支えられたモード:仕切り、逆、仕切り&#95;num&#95;first。
    - partition: see the window&#95;partition implementation.
    - reverse: see the window&#95;reverse implementation.
    - partition&#95;num&#95;first differs from partition in that its H,W are divided according to num&#95;windows, whereas partition divides H,W according to window&#95;sizes.
- window&#95;sizes:listofints の一覧
  - 2次元ウィンドウサイズベクトル、各ウィンドウの高さと幅を定義します。各ウィンドウ内の注意計算と機能抽出は、このサイズを使用します。
- num&#95;windows:listofintsの
  - 2次元ウィンドウ数のベクトル、入力機能高さと幅が分割されるウィンドウ数を定義します。


**その他サポート**


- マルチコア連携:未対応
- 3566/3568 オペレータ指定
- 3588 オペレータ指定
- 3562 オペレータ指定
- 1103/1106 オペレータ指定
- 3576/RV1126Bオペレータ指定
- 2118 オペレータ仕様
- 1103B/1106B オペレータ指定


<!-- PDF p.319 -->

## CPU オペレータの指定 {#cpu-operator-specifications}



<!-- PDF p.319 -->

### 4.1 注意: {#41-note}


- RK2118はCPUのオペレータのどれも支えません。
- RV1106/RV1103/RV1106B/RV1103Bは、以下に示すCPU事業者の一部だけをサポートしました。
  - 円錐形、データ変換、ダイバー、exLayerNorm、調査、ギャザー、Reshape、ScatterND、Softmaxを削減して下さい


<!-- PDF p.319 -->

### 4.2 追加 {#42-add}


- 説明:追加。
- 制約:制限なし。


<!-- PDF p.319 -->

### 4.3 平均プール {#43-averagepool}


- 説明:平均プール。
- 制約:制限なし。


<!-- PDF p.320 -->

### 4.4 アーガンミン {#44-argmin}


- 説明: 最小値のインデックス。
- 制約:制限なし。


<!-- PDF p.320 -->

### 4.5 ArgMax(アルグマックス) {#45-argmax}


- 説明:最大値のインデックス。
- 制約:制限なし。


<!-- PDF p.320 -->

### 4.6 バッチノーマライズ {#46-batchnormalization}


- 説明: バッチ正規化。
- 制約:制限なし。


<!-- PDF p.320 -->

### 4.7 キャスト {#47-cast}


- 説明:データ型変換。
- 仕様制約


SRCはサポートします:float32/bool/int8/float16/int32/int64;DSTは支えます:float32/int8/int32/float16。



<!-- PDF p.320 -->

### 4.8 クリップ {#48-clip}


- 説明: 活性化層をクリップ.
- 制約:制限なし。


<!-- PDF p.320 -->

### 4.9 コンドミニアム {#49-concat}


- 説明: 簡潔化。
- 制約:軸は{0,1,2,3}のみをサポート。


<!-- PDF p.320 -->

### 4.10 導入 {#410-convolution}


- 説明: 関与。
- 制約:制限なし。


<!-- PDF p.321 -->

### 4.11 円滑な転置/減力 {#411-convtransposedeconvolution}


- 説明: 転置されたconvolution。
- 制約:制限なし。


<!-- PDF p.321 -->

### 4.12 円筒パッド {#412-convtransposepad}


- 説明: OP を結合しました。
- 制約:制限なし。


<!-- PDF p.321 -->

### 4.13 の Cos {#413-cos}


- 説明: 化粧品機能。
- 制約:制限なし。


<!-- PDF p.321 -->

### 4.14 データ変換 {#414-dataconvert}


- 説明:データ型変換。
- 制約: bool/int8/float 型変換のみがサポートされています。


<!-- PDF p.321 -->

### 4.15 奥行きToSpace {#415-depthtospace}


- 説明:チャンネル/空間寸法変換。
- 制約:制限なし。


<!-- PDF p.321 -->

### 4.16 ダイバーシティ {#416-div}


- 説明: 分裂。
- 制約:制限なし。


<!-- PDF p.321 -->

### 4.17 等 {#417-equal}


- 説明: 平等。
- 制約:制限なし。


<!-- PDF p.322 -->

### 4.18 経験 {#418-exp}


- 説明: 指数関数。
- 制約:制限なし。


<!-- PDF p.322 -->

### 4.19 フラットテン {#419-flatten}


- 説明: フラット テンディング。
- 制約:制限なし。


<!-- PDF p.322 -->

### 4.20 ギャザー {#420-gather}


- 説明: 操作を収集します。
- 制約:制限なし。


<!-- PDF p.322 -->

### 4.21 グレーター {#421-greater}


- 説明:より大きい。
- 制約:制限なし。


<!-- PDF p.322 -->

### 4.22 グレーターオーエカル {#422-greaterorequal}


- 説明: より大きいか等しいです。
- 制約:制限なし。


<!-- PDF p.322 -->

### 4.23 グル {#423-gru}


- 説明: ゲートされた再発の単位。
- 制約:制限なし。


<!-- PDF p.322 -->

### 4.24 exGRU {#424-exgru}


- 説明: ゲートされた再発の単位。
- 制約:制限なし。
- 注意: ONNX 拡張演算子。


<!-- PDF p.323 -->

### 4.25 exHardSwish {#425-exhardswish}


- 説明: 活性化機能。
- 制約:制限なし。
- 注意: ONNX 拡張演算子。


<!-- PDF p.323 -->

### 4.26 インスタンスの正常化 {#426-instancenormalization}


- 説明:インスタンス正規化。
- 制約:制限なし。


<!-- PDF p.323 -->

### 4.27 exLayerNorm {#427-exlayernorm}


- 説明: 層の正規化。
- 制約:制限なし。
- 注意: ONNX 拡張演算子。


<!-- PDF p.323 -->

### 4.28 より少し {#428-less}


- 説明: より少し。
- 制約:制限なし。


<!-- PDF p.323 -->

### 4.29 少ない経口 {#429-lessorequal}


- 説明: より少しまたは等しい。
- 制約:制限なし。


<!-- PDF p.323 -->

### 4.30 ログソフトマックス {#430-logsoftmax}


- 説明: 活性化機能。
- 制約: バッチサイズは1のみをサポートしています。


<!-- PDF p.323 -->

### 4.31 LpNormalization(LPNormalization)の活用 {#431-lpnormalization}


- 説明: Lpの正規化。
- 制約:制限なし。


<!-- PDF p.324 -->

### 4.32 exLRN {#432-exlrn}


- 説明:ローカル応答の正規化。
- 制約:制限なし。
- 注意: ONNX 拡張演算子。


<!-- PDF p.324 -->

### 4.33 マットマル {#433-matmul}


- 説明:多次元行列の乗算。
- 制約: 制限なし(四次元×四次元×三次元の計算をサポート)。


<!-- PDF p.324 -->

### 4.34 最高 {#434-max}


- 説明:最大値。
- 制約:制限なし。


<!-- PDF p.324 -->

### 4.35 MaxPoolの特長 {#435-maxpool}


- 説明: 最高のプール。
- 制約:制限なし。


<!-- PDF p.324 -->

### 4.36 MaxRoiPoolの特長 {#436-maxroipool}


- 説明: 地域最大プール。
- 制約:制限なし。


<!-- PDF p.324 -->

### 4.37 MaxUnpool(最高) {#437-maxunpool}


- 説明: 逆の最高プール。
- 制約:制限なし。


<!-- PDF p.324 -->

### 4.38 exMish {#438-exmish}


- 説明: 活性化機能。
- 制約:制限なし。
- 注意: ONNX 拡張演算子。


<!-- PDF p.325 -->

### 4.39 分 {#439-min}


- 説明: 最小値。
- 制約:制限なし。


<!-- PDF p.325 -->

### 4.40 の ムル {#440-mul}


- 説明: 乗算.
- 制約:制限なし。


<!-- PDF p.325 -->

### 4.41 パッド {#441-pad}


- 説明: パディング。
- 制約:制限なし。


<!-- PDF p.325 -->

### 4.42 パウ {#442-pow}


- 説明: 指数関数。
- 制約:制限なし。


<!-- PDF p.325 -->

### 4.43 exProposal {#443-exproposal}


- 説明:地域提案ネットワーク。
- 制約: バッチサイズは1のみをサポートしています。
- 注意: ONNX 拡張演算子。


<!-- PDF p.325 -->

### 4.44 減力剤 {#444-reducemax}


- 説明: 計算 指定された寸法に沿って最大。
- 制約:出力は4次元を超過できません。


<!-- PDF p.325 -->

### 4.45 減力剤 {#445-reducemean}


- 説明: 計算は指定された寸法に沿って意味します。
- 制約:出力は4次元を超過できません。


<!-- PDF p.326 -->

### 4.46 減力量 {#446-reducesum}


- 説明: 指定された寸法に沿ってスムを計算します。
- 制約:出力は4次元を超過できません。


<!-- PDF p.326 -->

### 4.47 減力剤 {#447-reducemin}


- 説明: 指定された寸法に沿って数分を計算します。
- 制約:出力は4次元を超過できません。


<!-- PDF p.326 -->

### 4.48 リール {#448-reorg}


- 説明:データの配置。
- 制約:制限なし。


<!-- PDF p.326 -->

### 4.49 形 {#449-reshape}


- 説明:データの再構築。
- 制約:制限なし。


<!-- PDF p.326 -->

### 4.50 のサイズ {#450-resize}


- 説明:幅と高さのデータスケール。
- 制約: 補間法は二線式;nearest2d です。


<!-- PDF p.326 -->

### 4.51 逆シーケンス {#451-reversesequence}


- 説明: 順序の逆転。
- 制約:制限なし。


<!-- PDF p.326 -->

### 4.52 exRMSNorm {#452-exrmsnorm}


- 説明: 根豆の正方形の正規化。
- 制約:制限なし。
- 注意: ONNX 拡張演算子。


<!-- PDF p.327 -->

### 4.53 RoiAlign(ルイ・アリン) {#453-roialign}


- 説明: 地域整列プール。
- 制約: AvgPoolMode のみがサポートされます。 バッチサイズは 1 のみをサポートしています。


<!-- PDF p.327 -->

### 4.54 スキャッターND {#454-scatternd}


- 説明: N次元インデックスデータアクセス。
- 制約:制限なし。


<!-- PDF p.327 -->

### 4.55 ジン {#455-sin}


- 説明: 正弦関数。
- 制約:制限なし。


<!-- PDF p.327 -->

### 4.56 スライス {#456-slice}


- 説明: スライス。
- 制約: バッチサイズは1のみをサポートしています。


<!-- PDF p.327 -->

### 4.57 ソフトマックス {#457-softmax}


- 説明: 活性化機能。
- 制約: バッチサイズは1のみをサポートしています。
- 注意:ONNX OPSET11と一致します。


<!-- PDF p.327 -->

### 4.58 exSoftmax13 {#458-exsoftmax13}


- 説明: 活性化機能。
- 制約: バッチサイズは1のみをサポートしています。
- 注意:ONNX OPSET13と一致しているONNX拡張演算子。


<!-- PDF p.327 -->

### 4.59 スペースToDetph {#459-spacetodetph}


- 説明:空間寸法をチャンネル次元に変換します。
- 制約:制限なし。


<!-- PDF p.328 -->

### 4.60 分割 {#460-split}


- 説明:データの分割。
- 制約:制限なし。


<!-- PDF p.328 -->

### 4.61 平方フィート {#461-sqrt}


- 説明: 四角根。
- 制約:制限なし。


<!-- PDF p.328 -->

### 4.62 スクイーズ {#462-squeeze}


- 説明:データの寸法を絞る。
- 制約:制限なし。


<!-- PDF p.328 -->

### 4.63 サブ {#463-sub}


- 説明: 減算。
- 制約:制限なし。


<!-- PDF p.328 -->

### 4.64 タン {#464-tanh}


- 説明: 多重性形。
- 制約:制限なし。


<!-- PDF p.328 -->

### 4.65 タイル {#465-tile}


- 説明: コピーすることでデータを拡張します。
- 制約: バッチサイズは1のみをサポートし、放送はサポートされていません。


<!-- PDF p.328 -->

### 4.66 トランスポーズ {#466-transpose}


- 説明: 転置。
- 制約:制限なし。


<!-- PDF p.329 -->

### 4.67 アップサンプル {#467-upsample}


- 説明: アップサンプリング。
- 制約: 補間法は二線式;nearest2d です。


<!-- PDF p.329 -->

### 4.68 なし {#468-not}


- 説明: 要素的に論理的ではない。
- 制約:制限なし。


<!-- PDF p.329 -->

### 4.69 どこ {#469-where}


- 説明: マスクでデータを選択します。
- 制約:制限なし。


<!-- PDF p.329 -->

### 4.70 Erf {#470-erf}


- 説明: エラー機能。
- 制約:制限なし。


<!-- PDF p.329 -->

### 4.71 床 {#471-floor}


- 説明: 床機能。
- 制約:制限なし。


<!-- PDF p.329 -->

### 4.72 変更 {#472-mod}


- 説明: ムードロ機能。
- 制約:制限なし。


<!-- PDF p.329 -->

### 4.73 exMeanVarianceNormalization {#473-exmeanvariancenormalization}


- 説明: 平均変化正規化。
- 制約:制限なし。


<!-- PDF p.330 -->

### 4.74 および {#474-and}


- 説明: 機能。
- 制約:制限なし。


<!-- PDF p.330 -->

### 4.75 ギャザレム {#475-gatherelements}


- 説明:要素収集。
- 制約:制限なし。


<!-- PDF p.330 -->

### 4.76 ログ {#476-log}


- 説明: ログ機能。
- 制約:制限なし。


<!-- PDF p.330 -->

### 4.77 exDataConvert {#477-exdataconvert}


- 説明: 精密変換。
- 制約:制限なし。


<!-- PDF p.330 -->

### 4.78 スペースToDepth {#478-spacetodepth}


- 説明:寸法変換。
- 制約:制限なし。


<!-- PDF p.330 -->

### 4.79 ソフトマックスマスク {#479-softmaxmask}


- 説明: 活性化機能がどこと軟らかを融合します。
- 制約:制限なし。


<!-- PDF p.330 -->

### 4.80 トランスポーズReshape {#480-transposereshape}


- 説明: OP を結合しました。
- 制約:制限なし。


<!-- PDF p.331 -->

### 4.81 ReshapeTransposeの特長 {#481-reshapetranspose}


- 説明: OP を結合しました。
- 制約:制限なし。


<!-- PDF p.331 -->

### 4.82 減力剤L2 {#482-reducel2}


- 説明:軸に沿ってL2規範。
- 制約:制限なし。


<!-- PDF p.331 -->

### 4.83 層の正常化 {#483-layernormalization}


- 説明: 層の標準化。
- 制約:制限なし。


<!-- PDF p.331 -->

### 4.84 パススルー {#484-passthrough}


- 説明: 直接接続。
- 制約:制限なし。


<!-- PDF p.331 -->

### 4.85 拡大 {#485-expand}


- 説明: テンソルのデータレプリケーションまたは拡張。
- 制約:制限なし。


<!-- PDF p.331 -->

### 4.86 シグミイド {#486-sigmoid}


- 説明: 活性化機能。
- 制約:制限なし。


<!-- PDF p.331 -->

### 4.87 タン {#487-tanh}


- 説明: トリゴノメトリック関数。
- 制約:制限なし。


<!-- PDF p.332 -->

### 4.88 の Cos {#488-cos}


- 説明: トリゴノメトリック関数。
- 制約:制限なし。


<!-- PDF p.332 -->

### 4.89 ジン {#489-sin}


- 説明: トリゴノメトリック関数。
- 制約:制限なし。


<!-- PDF p.332 -->

### 4.90 exSwish {#490-exswish}


- 説明: 活性化機能。
- 制約:制限なし。


<!-- PDF p.332 -->

### 4.91 exGlu {#491-exglu}


- 説明: 活性化機能。
- 制約:制限なし。


<!-- PDF p.332 -->

### 4.92 exGelu {#492-exgelu}


- 説明: 活性化機能。
- 制約:制限なし。


<!-- PDF p.332 -->

### 4.93 exWindow {#493-exwindow}


- 説明: 双子の変換ウィンドウから exWindow の派生 &#95;partition と window&#95;reverse.
- 制約:制限なし。


<!-- PDF p.332 -->

### 4.94 exNorm {#494-exnorm}


- 説明: ピクセルにセットされたモードで、exNormはPixelNormを使用します。 モードが省略された場合、exNorm


デフォルトでは、LayerNorm を使用します。


- 制約:制限なし。


<!-- PDF p.333 -->

### 4.95 ラウンド {#495-round}


- 説明:データの飽和。
- 制約:制限なし。


<!-- PDF p.333 -->

### 4.96 TopKの特長 {#496-topk}


- 説明:K のトップ値を取得します。
- 制約:制限なし。


<!-- PDF p.333 -->

### 4.97 exSwooshR {#497-exswooshr}


- 説明: 活性化機能。
- 制約:制限なし。


<!-- PDF p.333 -->

### 4.98 exSwooshL {#498-exswooshl}


- 説明: 活性化機能。
- 制約:制限なし。


<!-- PDF p.333 -->

### 4.99 ワンホット {#499-onehot}


- 説明: 1 ショットエンコーディング。
- 制約:制限なし。


<!-- PDF p.335 -->

## 型式入力/出力制限 {#model-inputoutput-restrictions}



<!-- PDF p.335 -->

### 5.1 モデル入力制限 {#51-model-input-restrictions}


- (1) これらのアライメント制約は、通常のAPIではなくゼロコピーAPIのみに適用されます。
- (2) 入力幅アライメントは、ゼロコピーAPI w&#95;stride 属性を通すことができます。注記:w&#95;strideは変更できません。
- (3) 入力幅のみチャネルに応じてアライメント要件があります。他の寸法は制限されていません。
- (4) 平均値とスケールが不要な場合は、それぞれ0と1で平均値とスケールを設定してください。
- (5) チャネルの場合 &gt; 4、平均/スケールは最初の値だけを使用し、意味します &#91;0&#93; スケールとスケール &#91;0&#93; 、すべてのチャネルのために。
- (6) 最初の層が浮動小数点の場合、量子操作はありません。
- (7) RV1106/RV1103/RV1103BはCPUの平均/スケール/量操作を支えません。
- (8) 詳細な使用方法については、Rockchip&#95;RKNPU&#95;User&#95;Guide&#95;RKNN&#95;SDKを参照してください。


<!-- PDF p.336 -->

#### 5.1.1 RK3566/RK3568 {#511-rk3566rk3568}



![中国語オリジナル:モデル入力アライメント制限 — PDF p.336](/assets/localized/figures/en/85f42851d9d874b5dd37.webp)

元の編集可能な転写(合併細胞が拡大)

| プラットフォーム | 第一層精密 | 入力寸法 | 第一層入力タイプを構成 | 平均/スケール/量りのバックエンド | 幅アライメント(エレメント)、チャンネル=1,3,4 | 横の直線(要素)、チャネル1,3,4 | 幅制限、チャンネル=1,3,4 | 幅制限、チャンネル1,3,4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3566/RK3568 | int8 | 4 | uint8 | NPU | 8 | 1 | A | 制限なし |
| RK3566/RK3568 | int8 | 4 | int8 | NPU | 8 | 1 | A | 制限なし |
| RK3566/RK3568 | int8 | 4 | float16 | CPU | 8 | 1 | A | 制限なし |
| RK3566/RK3568 | int8 | 4 | その他タイプ(入力アライメントは変更する場合があります) | CPU | 8 | 1 | A | 制限なし |
| RK3566/RK3568 | float16 | 4 | uint8 | CPU | 4 | 1 | B | 制限なし |
| RK3566/RK3568 | float16 | 4 | int8 | CPU | 4 | 1 | B | 制限なし |
| RK3566/RK3568 | float16 | 4 | float16 | CPU | 4 | 1 | B | 制限なし |
| RK3566/RK3568 | float16 | 4 | その他タイプ(入力アライメントは変更する場合があります) | CPU | 4 | 1 | B | 制限なし |
| RK3566/RK3568 | 制限なし | 寸法が4次元ではない | 制限なし | CPU | 1 | 1 | 制限なし | 制限なし |

各回帰型の場合、幅/kernel_h/kernel_wは、以下の条件を満たす必要があります。Nは1から7までの整数でなければなりません。その範囲の外での回帰はサポートされていません。Nは以下に計算されます。画像は、最後の章でdilated_kernel_h/wと異なるdilation_kernel_h / wをスペルします。画像のスペルは保存されます。

| 条件: | 計算式 |
| --- | --- |
| A (1) | 寸法: &#42; のディレーション&#95;kernel&#95;h &lt; 1024 &#42; N |
| A (2) | 幅 &lt;= 4096 |
| A / 導入事例 | N = 8 - セル(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128 |
| A / 奥行きの結束 | N = 8 - セリウム((dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/ 4096) |
| A / コンブトランポーズ/デコンボリューション | N = 8 - セル(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128 |

| 条件: | 計算式 |
| --- | --- |
| B (1) | 寸法: &#42; のディレーション&#95;kernel&#95;h &lt; 1024 &#42; N |
| B (2) | 幅 &lt;= 4096 |
| B / 導入事例 | N = 8 - セル(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128 |
| B / 奥行きの結束 | N = 8 - セリウム((dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/ 4096) |
| B / ConvTranspose/Deconvolution(コンボトランスポーズ) | N = 8 - セル(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128 |



<!-- PDF p.336 -->

#### 5.1.2 RK3588 {#512-rk3588}



![中国語オリジナル:モデル入力アライメント制限 — PDF p.336](/assets/localized/figures/en/2a7c1f30c3316aa240d1.webp)

元の編集可能な転写(合併細胞が拡大)

| プラットフォーム | 第一層精密 | 入力寸法 | 第一層入力タイプを構成 | 平均/スケール/量りのバックエンド | 幅アライメント(エレメント)、チャンネル=1,3,4 | 横の直線(要素)、チャネル1,3,4 | 幅制限、チャンネル=1,3,4 | 幅制限、チャンネル1,3,4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3588 | int8 | 4 | uint8 | NPU | 16 | 1 | A | 制限なし |
| RK3588 | int8 | 4 | int8 | NPU | 16 | 1 | A | 制限なし |
| RK3588 | int8 | 4 | float16 | CPU | 16 | 1 | A | 制限なし |
| RK3588 | int8 | 4 | その他タイプ(入力アライメントは変更する場合があります) | CPU | 16 | 1 | A | 制限なし |
| RK3588 | float16 | 4 | uint8 | CPU | 8 | 1 | B | 制限なし |
| RK3588 | float16 | 4 | int8 | CPU | 8 | 1 | B | 制限なし |
| RK3588 | float16 | 4 | float16 | CPU | 8 | 1 | B | 制限なし |
| RK3588 | float16 | 4 | その他タイプ(入力アライメントは変更する場合があります) | CPU | 8 | 1 | B | 制限なし |
| RK3588 | 制限なし | 寸法が4次元ではない | 制限なし | CPU | 1 | 1 | 制限なし | 制限なし |

各回帰型の場合、幅/kernel_h/kernel_wは、以下の条件を満たす必要があります。Nは1から7までの整数でなければなりません。その範囲の外での回帰はサポートされていません。Nは以下に計算されます。画像は、最後の章でdilated_kernel_h/wと異なるdilation_kernel_h / wをスペルします。画像のスペルは保存されます。

| 条件: | 計算式 |
| --- | --- |
| A (1) | 寸法: &#42; のディレーション&#95;kernel&#95;h &lt;= 2048 &#42; N |
| A (2) | 幅 &lt;= 8192 |
| A / 導入事例 | N = 12 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、3) |
| A / 奥行きの結束 | N = 12 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w) / 2048), 3) |
| A / コンブトランポーズ/デコンボリューション | N = 12 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、3) |

| 条件: | 計算式 |
| --- | --- |
| B (1) | 寸法: &#42; のディレーション&#95;kernel&#95;h &lt;= 1024 &#42; N |
| B (2) | 幅 &lt;= 8192 |
| B / 導入事例 | N = 12 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、3) |
| B / 奥行きの結束 | N = 12 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w) / 2048), 3) |
| B / ConvTranspose/Deconvolution(コンボトランスポーズ) | N = 12 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、3) |



<!-- PDF p.337 -->

#### 5.1.3 RV1103/RV1106 {#513-rv1103rv1106}



![中国語オリジナル:モデル入力アライメント制限 — PDF p.337](/assets/localized/figures/en/a61bc1b0f37af0f1f9d3.webp)

元の編集可能な転写(合併細胞が拡大)

| プラットフォーム | 第一層精密 | 入力寸法 | 第一層入力タイプを構成 | 平均/スケール/量りのバックエンド | 幅アライメント(エレメント)、チャンネル=1,3,4 | 横の直線(要素)、チャネル1,3,4 | 幅制限、チャンネル=1,3,4 | 幅制限、チャンネル1,3,4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RV1103/RV1106 | int8 | 4 | uint8 | NPU | 16 | 1 | A | 制限なし |

各回帰型の場合、幅/kernel_h/kernel_wは、以下の条件を満たす必要があります。Nは1から7までの整数でなければなりません。その範囲の外での回帰はサポートされていません。Nは以下に計算されます。画像は、最後の章でdilated_kernel_h/wと異なるdilation_kernel_h / wをスペルします。画像のスペルは保存されます。

| 条件: | 計算式 |
| --- | --- |
| A (1) | 寸法: &#42; のディレーション&#95;kernel&#95;h &lt;= 2048 &#42; N |
| A (2) | 幅 &lt;= 4096 |
| A / 導入事例 | N = 8 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、2) |
| A / 奥行きの結束 | N = 8 - セリウム((dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/ 4096) |
| A / コンブトランポーズ/デコンボリューション | N = 8 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、2) |

> 元のヘッダーはノート9を参照しますが、供給された入力ノートリストは1–8のみです。注9は見つかりず、発明されていません。



<!-- PDF p.337 -->

#### 5.1.4 RK3562 {#514-rk3562}



![中国語オリジナル:モデル入力アライメント制限 — PDF p.337](/assets/localized/figures/en/394e7c34a5da8203e145.webp)

元の編集可能な転写(合併細胞が拡大)

| プラットフォーム | 第一層精密 | 入力寸法 | 第一層入力タイプを構成 | 平均/スケール/量りのバックエンド | 幅アライメント(エレメント)、チャンネル=1,3,4 | 横の直線(要素)、チャネル1,3,4 | 幅制限、チャンネル=1,3,4 | 幅制限、チャンネル1,3,4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3562 | int8 | 4 | uint8 | NPU | 16 | 1 | A | 制限なし |
| RK3562 | int8 | 4 | int8 | NPU | 16 | 1 | A | 制限なし |
| RK3562 | int8 | 4 | float16 | CPU | 16 | 1 | A | 制限なし |
| RK3562 | int8 | 4 | その他タイプ(入力アライメントは変更する場合があります) | CPU | 16 | 1 | A | 制限なし |
| RK3562 | float16 | 4 | uint8 | CPU | 8 | 1 | B | 制限なし |
| RK3562 | float16 | 4 | int8 | CPU | 8 | 1 | B | 制限なし |
| RK3562 | float16 | 4 | float16 | CPU | 8 | 1 | B | 制限なし |
| RK3562 | float16 | 4 | その他タイプ(入力アライメントは変更する場合があります) | CPU | 8 | 1 | B | 制限なし |
| RK3562 | 制限なし | 寸法が4次元ではない | 制限なし | CPU | 1 | 1 | 制限なし | 制限なし |

各回帰型の場合、幅/kernel_h/kernel_wは、以下の条件を満たす必要があります。Nは1から7までの整数でなければなりません。その範囲の外での回帰はサポートされていません。Nは以下に計算されます。画像は、最後の章でdilated_kernel_h/wと異なるdilation_kernel_h / wをスペルします。画像のスペルは保存されます。

| 条件: | 計算式 |
| --- | --- |
| A (1) | 寸法: &#42; のディレーション&#95;kernel&#95;h &lt;= 2048 &#42; N |
| A (2) | 幅 &lt;= 4096 |
| A / 導入事例 | N = 8 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、2) |
| A / 奥行きの結束 | N = 8 - セリウム((dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/ 4096) |
| A / コンブトランポーズ/デコンボリューション | N = 8 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、2) |

| 条件: | 計算式 |
| --- | --- |
| B (1) | 寸法: &#42; のディレーション&#95;kernel&#95;h &lt;= 2048 &#42; N |
| B (2) | 幅 &lt;= 4096 |
| B / 導入事例 | N = 8 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、2) |
| B / 奥行きの結束 | N = 8 - セリウム((dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/ 4096) |
| B / ConvTranspose/Deconvolution(コンボトランスポーズ) | N = 8 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、2) |



<!-- PDF p.338 -->

#### 5.1.5 RK3576/RV1126B {#515-rk3576rv1126b}



![中国語オリジナル:モデル入力アライメント制限 — PDF p.338](/assets/localized/figures/en/f723083815c331ab90c5.webp)

元の編集可能な転写(合併細胞が拡大)

| プラットフォーム | 第一層精密 | 入力寸法 | 第一層入力タイプを構成 | 平均/スケール/量りのバックエンド | 幅アライメント(エレメント)、チャンネル=1,3,4 | 横の直線(要素)、チャネル1,3,4 | 幅制限、チャンネル=1,3,4 | 幅制限、チャンネル1,3,4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3576/RV1126B | int8 | 4 | uint8 | NPU | 16 | 1 | A | 制限なし |
| RK3576/RV1126B | int8 | 4 | int8 | NPU | 16 | 1 | A | 制限なし |
| RK3576/RV1126B | int8 | 4 | float16 | CPU | 16 | 1 | A | 制限なし |
| RK3576/RV1126B | int8 | 4 | その他タイプ(入力アライメントは変更する場合があります) | CPU | 16 | 1 | A | 制限なし |
| RK3576/RV1126B | float16 | 4 | uint8 | CPU | 8 | 1 | B | 制限なし |
| RK3576/RV1126B | float16 | 4 | int8 | CPU | 8 | 1 | B | 制限なし |
| RK3576/RV1126B | float16 | 4 | float16 | CPU | 8 | 1 | B | 制限なし |
| RK3576/RV1126B | float16 | 4 | その他タイプ(入力アライメントは変更する場合があります) | CPU | 8 | 1 | B | 制限なし |
| RK3576/RV1126B | 制限なし | 寸法が4次元ではない | 制限なし | CPU | 1 | 1 | 制限なし | 制限なし |

各回帰型の場合、幅/kernel_h/kernel_wは、以下の条件を満たす必要があります。Nは1から7までの整数でなければなりません。その範囲の外での回帰はサポートされていません。Nは以下に計算されます。画像は、最後の章でdilated_kernel_h/wと異なるdilation_kernel_h / wをスペルします。画像のスペルは保存されます。

| 条件: | 計算式 |
| --- | --- |
| A (1) | 寸法: &#42; のディレーション&#95;kernel&#95;h &lt;= 2048 &#42; N |
| A (2) | 幅 &lt;= 4096 |
| A / 導入事例 | N = 8 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、2) |
| A / 奥行きの結束 | N = 8 - セリウム((dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/2048) |
| A / コンブトランポーズ/デコンボリューション | N = 8 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、2) |

| 条件: | 計算式 |
| --- | --- |
| B (1) | 寸法: &#42; のディレーション&#95;kernel&#95;h &lt;= 2048 &#42; N |
| B (2) | 幅 &lt;= 4096 |
| B / 導入事例 | N = 8 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、2) |
| B / 奥行きの結束 | N = 8 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w) / 2048), 3) |
| B / ConvTranspose/Deconvolution(コンボトランスポーズ) | N = 12 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、2) |



<!-- PDF p.338 -->

#### 5.1.6 RK2118 {#516-rk2118}



![中国語オリジナル:モデル入力アライメント制限 — PDF p.338](/assets/localized/figures/en/70c5cafa78135d00a04a.webp)

元の編集可能な転写(合併細胞が拡大)

| プラットフォーム | 第一層精密 | 入力寸法 | 第一層入力タイプを構成 | 平均/スケール/量りのバックエンド | 幅アライメント(エレメント)、チャンネル=1,3,4 | 横の直線(要素)、チャネル1,3,4 | 幅制限、チャンネル=1,3,4 | 幅制限、チャンネル1,3,4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK2118 | float16 | 4 | float16 | CPU | 4 | 1 | A | 制限なし |
| RK2118 | float16 | 寸法が4次元ではない | float16 | CPU | 1 | 1 | A | 制限なし |

各回帰型の場合、幅/kernel_h/kernel_wは、以下の条件を満たす必要があります。Nは1から7までの整数でなければなりません。その範囲の外での回帰はサポートされていません。Nは以下に計算されます。画像は、最後の章でdilated_kernel_h/wと異なるdilation_kernel_h / wをスペルします。画像のスペルは保存されます。

| 条件: | 計算式 |
| --- | --- |
| A (1) | 寸法: &#42; のディレーション&#95;kernel&#95;h &lt;= 2048 &#42; N |
| A (2) | 幅 &lt;= 4096 |
| A / 導入事例 | N = 8 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、2) |
| A / 奥行きの結束 | N = 8 - セリウム((dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/ 4096) |
| A / コンブトランポーズ/デコンボリューション | N = 8 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、2) |



<!-- PDF p.338 -->

#### 5.1.7 RV1103B {#517-rv1103b}



![中国語オリジナル:モデル入力アライメント制限 — PDF p.338](/assets/localized/figures/en/f957368a35e3364eb67f.webp)

元の編集可能な転写(合併細胞が拡大)

| プラットフォーム | 第一層精密 | 入力寸法 | 第一層入力タイプを構成 | 平均/スケール/量りのバックエンド | 幅アライメント(エレメント)、チャンネル=1,3,4 | 横の直線(要素)、チャネル1,3,4 | 幅制限、チャンネル=1,3,4 | 幅制限、チャンネル1,3,4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RV1103B/RV1106B | int8 | 4 | uint8 | NPU | 8 | 1 | A | 制限なし |
| RV1103B/RV1106B | int8 | 4 | int8 | NPU | 8 | 1 | A | 制限なし |

各回帰型の場合、幅/kernel_h/kernel_wは、以下の条件を満たす必要があります。Nは1から7までの整数でなければなりません。その範囲の外での回帰はサポートされていません。Nは以下に計算されます。画像は、最後の章でdilated_kernel_h/wと異なるdilation_kernel_h / wをスペルします。画像のスペルは保存されます。

| 条件: | 計算式 |
| --- | --- |
| A (1) | 寸法: &#42; のディレーション&#95;kernel&#95;h &lt;= 2048 &#42; N |
| A (2) | 幅 &lt;= 4096 |
| A / 導入事例 | N = 8 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、2) |
| A / 奥行きの結束 | N = 8 - セリウム((dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/ 4096) |
| A / コンブトランポーズ/デコンボリューション | N = 8 - MAX(CEIL(dilation&#95;kernel&#95;h &#42;のディレーション&#95;kernel&#95;w)/128)、2) |

> 元のヘッダーはノート9を参照しますが、供給された入力ノートリストは1–8のみです。注9は見つかりず、発明されていません。



<!-- PDF p.339 -->

### 5.2 モデル出力制限 {#52-model-output-restrictions}


- (1) NHWC出力のテンソルでは、NPUで出力変換を行うとアライメントが必要です。CPU変換にはアライメントは必要ありません。
- (2) 出力精度 int8/float16 は、モデルの最後のレイヤーの元の出力データ型を記述します。
- (3) NPU で実装した NCHW 出力は、ゼロコピーインターフェースを使用して、クライドされたサイズに応じて出力メモリを割り当てます。
- (4) NC1HWC2出力用、クライドサイズに応じて出力メモリを割り当てます。


<!-- PDF p.339 -->

#### 5.2.1 RK3566/RK3568 {#521-rk3566rk3568}



| チッププラットフォーム | モデル出力精度 | 出力寸法 | 出力レイアウト設定 | チャネルの直線の条件 | H&#42;Wの直線の条件 |
| --- | --- | --- | --- | --- | --- |
| RK3566 /RK3568 | int8 | 4次元 | NCHW | なし | なし |
| RK3566 /RK3568 | int8 | 4次元 | NHWC | にアライメント 8 | なし |
| RK3566 /RK3568 | int8 | 4次元 | NC1HWC2 | 最後の層のconvolutionタイプ: 16に一直線に並べられる;最後の層非convolutionタイプ:8に一直線に並べられる。 | H&#42;W 4 に整列 |
| RK3566 /RK3568 | int8 | 4次元 | UNDEFINE | なし | なし |
| RK3566 /RK3568 | float16 | 4次元 | NCHW | なし | なし |
| RK3566 /RK3568 | float16 | 4次元 | NHWC | に 4 を合わせて下さい |  |
| RK3566 /RK3568 | float16 | 4次元 | NC1HWC2 | 最後の層のconvolutionタイプ: 8に一直線に並べられる;最後の層非convolutionタイプ:4に整列される。 | H&#42;W 4 に整列 |
| RK3566 /RK3568 | float16 | 4次元 | UNDEFINE | なし | なし |
| RK3566 /RK3568 | 制限なし | 4次元ではない | UNDEFINE | なし | なし |



<!-- PDF p.339 -->

#### 5.2.2 RK3588 {#522-rk3588}



| チッププラットフォーム | モデル出力精度 | 出力寸法 | 出力レイアウト設定 | チャネルの直線の条件 | H&#42;Wの直線の条件 |
| --- | --- | --- | --- | --- | --- |
| RK3588 | int8 | 4次元 | NCHW | なし | なし |
| RK3588 | int8 | 4次元 | NHWC | 16 にアライメント | なし |
| RK3588 | int8 | 4次元 | NC1HWC2 | 最後の層のconvolutionタイプ:32に整列;最後の層非コンボリューションタイプ:16に一直線に並べられる。 | H&#42;W 4 に整列 |
| RK3588 | int8 | 4次元 | UNDEFINE | なし | なし |
| RK3588 | float16 | 4次元 | NCHW | なし | なし |
| RK3588 | float16 | 4次元 | NHWC | にアライメント 8 | なし |
| RK3588 | float16 | 4次元 | NC1HWC2 | 最後の層のconvolutionタイプ: 16に一直線に並べられる;最後の層非convolutionタイプ:8に一直線に並べられる。 | H&#42;W 4 に整列 |
| RK3588 | float16 | 4次元 | UNDEFINE | なし | なし |
| RK3588 | 制限なし | 4次元ではない | UNDEFINE | なし | なし |



<!-- PDF p.340 -->

#### 5.2.3 RV1103/RV1106 {#523-rv1103rv1106}



| チッププラットフォーム | モデル出力精度 | 出力寸法 | 出力レイアウト設定 | チャネルの直線の条件 | H&#42;Wの直線の条件 |
| --- | --- | --- | --- | --- | --- |
| RV1103 /RV1106 | int8 | 4次元 | NC1HWC2 | 最後の層のconvolutionタイプ:32に整列;最後の層非コンボリューションタイプ:16に一直線に並べられる。 | H&#42;W 4 に整列 |
| RV1103 /RV1106 | int8 | 4次元 | NHWC | なし | なし |



<!-- PDF p.340 -->

#### 5.2.4 RK3562 {#524-rk3562}



| チッププラットフォーム | モデル出力精度 | 出力寸法 | 出力レイアウト設定 | チャネルの直線の条件 | H&#42;Wの直線の条件 |
| --- | --- | --- | --- | --- | --- |
| RK3562 | int8 | 4次元 | NCHW | なし | なし |
| RK3562 | int8 | 4次元 | NHWC | なし | なし |
| RK3562 | int8 | 4次元 | NC1HWC2 | 最後の層のconvolutionタイプ:32に整列;最後の層非コンボリューションタイプ:16に一直線に並べられる。 | H&#42;W 4 に整列 |
| RK3562 | int8 | 4次元 | UNDEFINE | なし | なし |
| RK3562 | float16 | 4次元 | NCHW | なし | なし |
| RK3562 | float16 | 4次元 | NHWC | なし | なし |
| RK3562 | float16 | 4次元 | NC1HWC2 | 最後の層のconvolutionタイプ: 16に一直線に並べられる;最後の層非convolutionタイプ:8に一直線に並べられる。 | H&#42;W 4 に整列 |
| RK3562 | float16 | 4次元 | UNDEFINE | なし | なし |
| RK3562 | 制限なし | 4次元ではない | UNDEFINE | なし | なし |



<!-- PDF p.340 -->

#### 5.2.5 RK3576/RV1126B {#525-rk3576rv1126b}



| チッププラットフォーム | モデル出力精度 | 出力寸法 | 出力レイアウト設定 | チャネルの直線の条件 | H&#42;Wの直線の条件 |
| --- | --- | --- | --- | --- | --- |
| RK3576/ RV1126B | int8 | 4次元 | NCHW | なし | なし |
| RK3576/ RV1126B | int8 | 4次元 | NHWC | なし | なし |
| RK3576/ RV1126B | int8 | 4次元 | NC1HWC2 | 最後の層のconvolutionタイプ:32に整列;最後の層非コンボリューションタイプ:16に一直線に並べられる。 | H&#42;W 4 に整列 |
| RK3576/ RV1126B | int8 | 4次元 | UNDEFINE | なし | なし |
| RK3576/ RV1126B | float16 | 4次元 | NCHW | なし | なし |
| RK3576/ RV1126B | float16 | 4次元 | NHWC | なし | なし |
| RK3576/ RV1126B | float16 | 4次元 | NC1HWC2 | 最後の層のconvolutionタイプ: 16に一直線に並べられる;最後の層非convolutionタイプ:8に一直線に並べられる。 | H&#42;W 4 に整列 |
| RK3576/ RV1126B | float16 | 4次元 | UNDEFINE | なし | なし |
| RK3576/ RV1126B | 制限なし | 4次元ではない | UNDEFINE | なし | なし |



<!-- PDF p.341 -->

#### 5.2.6 RK2118 {#526-rk2118}



| チッププラットフォーム | モデル出力精度 | 出力寸法 | 出力レイアウト設定 | チャネルの直線の条件 | H&#42;Wの直線の条件 |
| --- | --- | --- | --- | --- | --- |
| RK2118 | float16 | 4次元 | NC1HWC2 | 最後の層のconvolutionタイプ: 8に一直線に並べられる;最後の層非convolutionタイプ:4に整列される。 | H&#42;W 4 に整列 |
| RK2118 | float16 | 4次元 | NHWC | なし | なし |
| RK2118 | float16 | 4次元ではない | UNDEFINE | なし | なし |



<!-- PDF p.341 -->

#### 5.2.7 RV1103B/RV1106B {#527-rv1103brv1106b}



| チッププラットフォーム | モデル出力精度 | 出力寸法 | 出力レイアウト設定 | チャネルの直線の条件 | H&#42;Wの直線の条件 |
| --- | --- | --- | --- | --- | --- |
| RV1103B/ RV1106B | int8 | 4次元 | NC1HWC2 | 最後の層のconvolutionタイプ: 8に一直線に並べられる;最後の層非convolutionタイプ:8に一直線に並べられる。 | H&#42;W 4 に整列 |
| RV1103B/ RV1106B | int8 | 4次元 | NHWC | なし | なし |



<!-- PDF p.343 -->

## 特別ノート {#special-notes}



**コンテンツ**


- 特別ノート
  - ダイレート&#95;kernel&#95;h
  - ダイレート&#95;kernel&#95;W


<!-- PDF p.343 -->

### 6.1 dlated&#95;kernel&#95;h {#61-dilated_kernel_h}



```text
dilated_kernel_h=kernel_h*dilations_h‑dilations_h+1
```



<!-- PDF p.343 -->

### 6.2 dlated&#95;kernel&#95;w {#62-dilated_kernel_w}



```text
dilated_kernel_w=kernel_w*dilations_w‑dilations_w+1
```



{% endraw %}
