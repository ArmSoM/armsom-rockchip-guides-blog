---
title: RKNN2 V2.5.0 · CPU オペレータ サポートおよび制約
description: RKNN2 V2.5.0 · CPU オペレータ サポートおよび制約 · V2.5.0 ソースからの完全なオペレータ変数そして制約。
excerpt: RKNN2 V2.5.0 · CPU オペレータ サポートおよび制約 · V2.5.0 ソースからの完全なオペレータ変数そして制約。
translation_key: rknn-v250-operators-cpu
slug: rknn-v250-operators-cpu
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
- RKNN2
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

このRKNN2 V2.5.0プラットフォームリファレンスは、ArmSoM開発者がモデルを選択および適応するのに役立ちます。 すべてのArmSoMボードでのサポートを確立しません。ボードSOC、実際のツールキット2、ランタイム、NPUドライバ、BSPバージョンを確認します。 ソースは、ユニバーサルLinuxカーネルバージョンを指すものではありません。 ArmSoM ハードウェア検証は行いません。

出典:中国と英語のRKNN2サポートオペレータとコントレイント参照V2.5.0、374および384ページそれぞれ。 中国語は中国語版に続いています。英語、ロシア語、ドイツ語は英語版に従います。 プラットフォームの制約は分離されず、 英語PDF自体には中国語I/O図と出力テーブルが含まれており、その実証は編集可能なローカライズされたテーブルで保持されます。 ConvTranpose や元の LSTM/GRU などのソースのスペルが保存されます。これらの式は SDK 実装に修正されません。

出典ページ:CN 353–366;EN 363–376。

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

[RKNN2 V2.5.0・RV1103B/RV1106B:再発ネットワーク、算術およびプール](/ja/articles/rknn-v250-operators-rv1103b-rv1106b-recurrent-pooling/)

[RKNN2 V2.5.0・RV1103B/RV1106B:形状、スライシング、トランスポーズ](/ja/articles/rknn-v250-operators-rv1103b-rv1106b-shape-indexing/)

[RKNN2 V2.5.0・RV1103B/RV1106B:活性化、正規化、拡張機能](/ja/articles/rknn-v250-operators-rv1103b-rv1106b-activations-extensions/)

**RKNN2 V2.5.0 · CPU オペレータ サポートおよび制約**

[RKNN2 V2.5.0・GPU オペレータサポートと制約](/ja/articles/rknn-v250-operators-gpu/)

[RKNN2 V2.5.0・モデルI/O、アライメント、コンボリューション制限](/ja/articles/rknn-v250-operators-model-io/)

</details>

{% raw %}

## CPU OPの指定 {#cpu-op-specifications}

## 注: {#note}

- RK2118はCPUのすべてのオペレータをサポートしていません
- RV1106/RV1103/RV1106B/RV1103Bは、次のようにCPUの動作者のみをサポート
    - Concat, DataConvert, Div, exLayerNorm, Exp, Gather, ReduceL2, ReduceMax, Reshape, ScatterND,Softmax,Pow

## 追加 {#add}

- 説明: 付加操作
- 仕様制約:制限なし

## 平均プール {#averagepool}

- 説明: 平均プール
- 仕様制約:制限なし

## ラグミン {#argmin}

- 説明: 最小値のインデックスを返す
- 仕様制約:制限なし

## ArgMax {#argmax}

- 説明: 値の最大値のインデックスを返します
- 仕様制約:制限なし

## バッチノーマライズ {#batchnormalization}

- 説明: バッチ正規化
- 仕様制約:制限なし

## キャスト {#cast}

- 説明: データ型変換
- 仕様の制約:SRCはサポートします:float32/bool/int8/float16/int32/int64 DSTは支えます:float32/int8/int32/float16

## クリップ {#clip}

- 説明: クリップの活発化の層
- 仕様制約:制限なし

## 連結 {#concat}

- 説明: 調整操作
- 仕様制約:軸のみが{0,1,2,3}をサポート

## コンセプト {#convolution}

- 説明: 導入操作
- 仕様制約:制限なし

## 共振/変電 {#convtransposedeconvolution}

- 説明: 転置されたconvolution
- 仕様制約:制限なし

## コンブトランポーズパッド {#convtransposepad}

- 説明: 結合されたオペレータ
- 仕様制約:制限なし

## コスメ {#cos}

- 説明: 化粧品機能
- 仕様制約:制限なし

## データ変換 {#dataconvert}

- 説明: データ型変換
- 仕様制約: bool/int8/float 型変換のみがサポートされています

## 奥行きToSpace {#depthtospace}

- 説明: チャネル対空間方向変換
- 仕様制約:制限なし

## ダイバーシティ {#div}

- 説明: 事業部の操作
- 仕様制約:制限なし

## エクアドル {#equal}

- 説明: 等
- 仕様制約:制限なし

## 体験プラン {#exp}

- 説明: 指数関数
- 仕様制約:制限なし

## フラットテン {#flatten}

- 説明: フラット テン操作
- 仕様制約:制限なし

## ガザー {#gather}

- 説明: 収集操作
- 仕様制約:制限なし

## グレーター {#greater}

- 説明: より大きい
- 仕様制約:制限なし

## グレーターオーエカー {#greaterorequal}

- 説明: より大きいか等しいです
- 仕様制約:制限なし

## GRU {#gru}

- 説明: ゲート再発ユニット
- 仕様制約:制限なし

## exGRU {#exgru}

- 説明: ゲート再発ユニット
- 仕様制約:制限なし
    - Note: ONNX extension operator

## exHardSwish {#exhardswish}

- 説明: 活性化機能
- 仕様制約:制限なし
    - Note: ONNX extension operator

## インスタンスの正常化 {#instancenormalization}

- 説明: インスタンス正規化
- 仕様制約:制限なし

## exLayerNorm {#exlayernorm}

- 説明: 層の正規化
- 仕様制約:制限なし
    - Note: ONNX extension operator

## ダウンロー {#less}

- 説明: より少しより
- 仕様制約:制限なし

## 不定休 {#lessorequal}

- 説明: より少しまたは等しい
- 仕様制約:制限なし

## ログソフトマックス {#logsoftmax}

- 説明: 活性化機能
- 仕様制約: バッチサイズのみ 1 をサポート

## LpNormalization(ラップノーマライゼーション) {#lpnormalization}

- 説明: Lpの正規化
- 仕様制約:制限なし

## exLRN {#exlrn}

- 説明:ローカル応答の正規化
- 仕様制約:制限なし
    - Note: ONNX extension operator

## マットマル {#matmul}

- 説明: 多次元のマトリックスの乗算
- 仕様制約:制限なし(4D×4D、4D×3D計算対応)

## マックス {#max}

- 説明: 最大
- 仕様制約:制限なし

## マックスプール {#maxpool}

- 説明: 最高のプール
- 仕様制約:制限なし

## MaxRoiPoolの特長 {#maxroipool}

- 説明: 地域最大プール
- 仕様制約:制限なし

## マックスアンプール {#maxunpool}

- 説明: 逆の最高のプール
- 仕様制約:制限なし

## exMish {#exmish}

- 説明: 活性化機能
- 仕様制約:制限なし
    - Note: ONNX extension operator

## 分 {#min}

- 説明: 最小値
- 仕様制約:制限なし

## マル {#mul}

- 説明: 多重化
- 仕様制約:制限なし

## パッド {#pad}

- 説明: パッディング
- 仕様制約:制限なし

## プッフ {#pow}

- 説明: 露出
- 仕様制約:制限なし

## exProposal {#exproposal}

- 説明:地域提案ネットワーク
- 仕様制約: バッチサイズのみ 1 をサポート
    - Note: ONNX extension operator

## リデュースマックス {#reducemax}

- 説明: 指定された寸法に沿って最大計算
- 仕様制約:出力寸法が4次元を超えることはできません

## 減力剤 {#reducemean}

- 説明:指定された寸法に沿って計算する
- 仕様制約:出力寸法が4次元を超えることはできません

## 減力剤 {#reducesum}

- 説明:指定された寸法に沿って計算サム
- 仕様制約:出力寸法が4次元を超えることはできません

## 減力剤 {#reducemin}

- 説明:指定された寸法に沿って数分を計算
- 仕様制約:出力寸法が4次元を超えることはできません

## リーガル {#reorg}

- 説明:データの再編
- 仕様制約:制限なし

## 形を変える {#reshape}

- 説明: データ形状変更
- 仕様制約:制限なし

## サイズ変更 {#resize}

- 説明: データ幅/高さ方向スケーリング
- 仕様制約: 支持された補間法は二項式である; close2d

## リバースシーケンス {#reversesequence}

- 説明: シーケンス逆転
- 仕様制約:制限なし

## exRMSNorm {#exrmsnorm}

- 説明: ルートは正方形の正規化を意味します
- 仕様制約:制限なし
    - Note: ONNX extension operator

## ルイ・アライグ {#roialign}

- 説明: 地域整列プール
- 仕様制約: AvgPoolMode のみがサポートされ、バッチサイズは 1 のみ対応

## スカッターND {#scatternd}

- 説明: N次元インデックス収集
- 仕様制約:制限なし

## シン {#sin}

- 説明: 正弦関数
- 仕様制約:制限なし

## スライス {#slice}

- 説明: スライス操作
- 仕様制約: バッチサイズのみ 1 をサポート

## ソフトマックス {#softmax}

- 説明: 活性化機能
- 仕様制約: バッチサイズのみ 1 をサポート
    - Note: consistent with the ONNX OPSET11 specification

## exSoftmax13 {#exsoftmax13}

- 説明: 活性化機能
- 仕様制約: バッチサイズのみ 1 をサポート
    - Note: ONNX extension operator, consistent with the ONNX OPSET13 specification

## スペーストーデフ {#spacetodetph}

- 説明:空間ツーチャンネルの方向変換
- 仕様制約:制限なし

## スプリット {#split}

- 説明: 分割されたデータ
- 仕様制約:制限なし

## スクエア {#sqrt}

- 説明: スクエアルート
- 仕様制約:制限なし

## スクイーズ {#squeeze}

- 説明:データの寸法を絞ります
- 仕様制約:制限なし

## サブサブサブ {#sub}

- 説明: 請負
- 仕様制約:制限なし

## タン {#tanh}

- 説明: ハイパーボリックのtangent機能
- 仕様制約:制限なし

## タイル {#tile}

- 説明:データの拡大とコピー
- 仕様制約: バッチサイズのみサポート1、放送はサポートされていません

## トランスポーズ {#transpose}

- 説明: トランスポーズの計算
- 仕様制約:制限なし

## アップサンプル {#upsample}

- 説明: アップサンプル
- 仕様制約: 支持された補間法は二項式である; close2d

## なし {#not}

- 説明: 要素指向のネグエーション
- 仕様制約:制限なし

## どこまでも {#where}

- 説明: マスクで収集
- 仕様制約:制限なし

## トランスフォーメーション {#erf}

- 説明: エラー機能(Erf)
- 仕様制約:制限なし

## フロアマップ {#floor}

- 説明: 床操作機能
- 仕様制約:制限なし

## 変更点 {#mod}

- 説明: Modulo 機能
- 仕様制約:制限なし

## exMeanVarianceNormalization {#exmeanvariancenormalization}

- 説明: 平均的な分散の正規化機能
- 仕様制約:制限なし

## とりあえず {#and}

- 説明: 機能と
- 仕様制約:制限なし

## ガサー要素 {#gatherelements}

- 説明:要素収集機能
- 仕様制約:制限なし

## ログアウト {#log}

- 説明: ログ機能
- 仕様制約:制限なし

## exDataConvert {#exdataconvert}

- 説明: 精密変換
- 仕様制約:制限なし

## スペースToDepth {#spacetodepth}

- 説明: 寸法変換
- 仕様制約:制限なし

## ソフトマックスマスク {#softmaxmask}

- 説明: どこで溶かされた softmax の活発化機能
- 仕様制約:制限なし

## トランスポーズReshape {#transposereshape}

- 説明: 結合されたオペレータ
- 仕様制約:制限なし

## 再シェプトランスポーズ {#reshapetranspose}

- 説明: 結合されたオペレータ
- 仕様制約:制限なし

## 減力剤2 {#reducel2}

- 説明:軸に沿ってL2規範
- 仕様制約:制限なし

## レイヤーノーマライズ {#layernormalization}

- 説明: 層の正規化
- 仕様制約:制限なし

## パススルー {#passthrough}

- 説明: 直接接続
- 仕様制約:制限なし

## 拡大する {#expand}

- 説明: テナーデータのコピーまたは拡張
- 仕様制約:制限なし

## シグモイド {#sigmoid}

- 説明: 活性化機能
- 仕様制約:制限なし

## タン {#tanh-1}

- 説明: Trigonometric関数
- 仕様制約:制限なし

## コスメ {#cos-1}

- 説明: Trigonometric関数
- 仕様制約:制限なし

## シン {#sin-1}

- 説明: Trigonometric関数
- 仕様制約:制限なし

## exSwish {#exswish}

- 説明: 活性化機能
- 仕様制約:制限なし

## exGlu {#exglu}

- 説明: 活性化機能
- 仕様制約:制限なし

## exGelu {#exgelu}

- 説明: 活性化機能
- 仕様制約:制限なし

## exWindow {#exwindow}

- 説明: exWindowは、Swin-Transformerのwindow\_partitionとwindow\_reverse操作から始まります
- 仕様制約:制限なし

## exNorm {#exnorm}

- 説明: モードがピクセルに設定されると、exNormは正規化にPixelNormを使用します。 モードが省略されると、exNorm はデフォルトで正規化の層ノルムを使用します。
- 仕様制約:制限なし

## ラウンド {#round}

- 説明: データ飽和
- 仕様制約:制限なし

## トピックス {#topk}

- 説明:ランクされたKのトップ値を取得する
- 仕様制約:制限なし

## exSwooshR {#exswooshr}

- 説明: 活性化機能
- 仕様制約:制限なし

## exSwooshL {#exswooshl}

- 説明: 活性化機能
- 仕様制約:制限なし

## ワンホット {#onehot}

- 説明:ワンホットエンコーディング
- 仕様制約:制限なし

## サムス {#cumsum}

- 説明:指定された寸法に沿って累積合計
- 仕様制約:制限なし
{% endraw %}
