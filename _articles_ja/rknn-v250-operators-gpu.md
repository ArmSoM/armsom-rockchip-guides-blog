---
title: RKNN2 V2.5.0 · GPU オペレータ サポートおよび制約
description: RKNN2 V2.5.0 · GPU オペレータ サポートおよび制約 · V2.5.0 ソースからの完全なオペレータ変数そして制約。
excerpt: RKNN2 V2.5.0 · GPU オペレータ サポートおよび制約 · V2.5.0 ソースからの完全なオペレータ変数そして制約。
translation_key: rknn-v250-operators-gpu
slug: rknn-v250-operators-gpu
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

出典ページ:CN 367–367;EN 377–377。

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

[RKNN2 V2.5.0・CPU オペレータサポートと制約](/ja/articles/rknn-v250-operators-cpu/)

**RKNN2 V2.5.0・GPUオペレータサポートと制約**

[RKNN2 V2.5.0・モデルI/O、アライメント、コンボリューション制限](/ja/articles/rknn-v250-operators-model-io/)

</details>

{% raw %}

## GPU OP仕様 {#gpu-op-specifications}

## 注: {#note}

- RV1106/RV1103/RV1106B/RV1103B/RV1126B/RK2118はGPUオペレータを支えません
- RK356XはまだGridSample、exGeluをサポートしていません

## グリッドサンプル {#gridsample}

- 説明: 補間サンプリング
- 仕様制約:FP16のみがサポートされ、補間アルゴリズムはバイリンガル、パディング\_modeのみゼロをサポート

## GRU {#gru}

- 説明: ゲート再発ユニット
- 仕様制約: hidden\_size が 4 整列されるケースのみがサポートされています。input\_size と hidden\_size が 4 未満の場合はサポートされません。

## exGelu {#exgelu}

- 説明: 活性化機能
- 仕様制約: Int8 実装が現在サポートされています
{% endraw %}
