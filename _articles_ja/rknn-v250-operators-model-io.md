---
title: RKNN2 V2.5.0 · モデルI/Oの直線およびconvolutionの限界
description: RKNN2 V2.5.0・モデルI/O、アライメント、およびコンボリューションの限界・V2.5.0ソースからの完全なオペレータ変数そして制約。
excerpt: RKNN2 V2.5.0・モデルI/O、アライメント、およびコンボリューションの限界・V2.5.0ソースからの完全なオペレータ変数そして制約。
translation_key: rknn-v250-operators-model-io
slug: rknn-v250-operators-model-io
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

出典ページ:CN 368–374;EN 378–384。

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

[RKNN2 V2.5.0・GPU オペレータサポートと制約](/ja/articles/rknn-v250-operators-gpu/)

**RKNN2 V2.5.0 · モデルI/Oの直線およびconvolutionの限界**

</details>

{% raw %}

## 模倣品 I/O の制限 {#model-io-limitations}

## モデル 入力制限 {#model-input-limitations}

1. 整列制約は、ゼロコピー API にのみ適用されます。通常の API にはそのような制約はありません。

2. 入力幅の整列要件は、ゼロコピー API の w\_stride 属性から取得できます。 注意: w\_stride は変更できません。

3. 入力幅のみに異なるチャネル条件下でアライメント要件があります。他の制約はありません。

4. つまり、入力のスケールが不要な場合は、0 に値を設定し、1 にスケールをスケールします。

5. チャンネル&gt; 4, 平均/スケールが一斉に最初の値を使用する場合, 例, 平均\[0\] と scale\[0\].

6. 第一層が浮動小数点タイプの場合、量子動作はありません。

7. RV1106/RV1103/RV1103BはCPUの平均/スケール/量操作を支えません。

8. 詳しくは「Rockchip\_RKNPU\_User\_Guide\_RKNN\_SDK」を参照してください。

## RK3566/RK3568 {#rk3566rk3568}

![ソースPDFからモデル入力制約](/assets/localized/figures/en/9e7fce8fd887d17b6d1e.webp)

元の編集可能な転写(合併細胞が拡大)

| プラットフォーム | 第一層精密 | 入力寸法 | 第一層入力タイプを構成 | 平均/スケール/量りのバックエンド | 幅アライメント(エレメント)、チャンネル=1,3,4 | 横の直線(要素)、チャネル1,3,4 | 幅制限、チャンネル=1,3,4 | 幅制限、チャンネル1,3,4 |
|---|---|---|---|---|---|---|---|---|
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
|---|---|
| A (1) | 幅 \* 分岐 \_kernel\_h &lt; 1024 \* N |
| A (2) | 幅 &lt;= 4096 |
| A / 導入事例 | N = 8 - セル((dilation\_kernel\_h \* dilation\_kernel\_w) / 128) |
| A / 奥行きの結束 | N = 8 - セル((dilation\_kernel\_h \* dilation\_kernel\_w) / 4096) |
| A / コンブトランポーズ/デコンボリューション | N = 8 - セル((dilation\_kernel\_h \* dilation\_kernel\_w) / 128) |

| 条件: | 計算式 |
|---|---|
| B (1) | 幅 \* 分岐 \_kernel\_h &lt; 1024 \* N |
| B (2) | 幅 &lt;= 4096 |
| B / 導入事例 | N = 8 - セル((dilation\_kernel\_h \* dilation\_kernel\_w) / 128) |
| B / 奥行きの結束 | N = 8 - セル((dilation\_kernel\_h \* dilation\_kernel\_w) / 4096) |
| B / ConvTranspose/Deconvolution(コンボトランスポーズ) | N = 8 - セル((dilation\_kernel\_h \* dilation\_kernel\_w) / 128) |

## RK3588 {#rk3588}

![ソースPDFからモデル入力制約](/assets/localized/figures/en/b50420eb03e306bceffd.webp)

元の編集可能な転写(合併細胞が拡大)

| プラットフォーム | 第一層精密 | 入力寸法 | 第一層入力タイプを構成 | 平均/スケール/量りのバックエンド | 幅アライメント(エレメント)、チャンネル=1,3,4 | 横の直線(要素)、チャネル1,3,4 | 幅制限、チャンネル=1,3,4 | 幅制限、チャンネル1,3,4 |
|---|---|---|---|---|---|---|---|---|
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
|---|---|
| A (1) | 幅 \* 分岐 \_kernel\_h &lt;= 2048 \* N |
| A (2) | 幅 &lt;= 8192 |
| A / 導入事例 | N = 12 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 3) |
| A / 奥行きの結束 | N = 12 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 2048), 3) |
| A / コンブトランポーズ/デコンボリューション | N = 12 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 3) |

| 条件: | 計算式 |
|---|---|
| B (1) | 幅 \* の dilation\_kernel\_h &lt;= 1024 \* N |
| B (2) | 幅 &lt;= 8192 |
| B / 導入事例 | N = 12 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 3) |
| B / 奥行きの結束 | N = 12 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 2048), 3) |
| B / ConvTranspose/Deconvolution(コンボトランスポーズ) | N = 12 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 3) |

## RV1103/RV1106 {#rv1103rv1106}

![ソースPDFからモデル入力制約](/assets/localized/figures/en/55dcc5a81691f0338d42.webp)

元の編集可能な転写(合併細胞が拡大)

| プラットフォーム | 第一層精密 | 入力寸法 | 第一層入力タイプを構成 | 平均/スケール/量りのバックエンド | 幅アライメント(エレメント)、チャンネル=1,3,4 | 横の直線(要素)、チャネル1,3,4 | 幅制限、チャンネル=1,3,4 | 幅制限、チャンネル1,3,4 |
|---|---|---|---|---|---|---|---|---|
| RV1103/RV1106 | int8 | 4 | uint8 | NPU | 16 | 1 | A | 制限なし |

各回帰型の場合、幅/kernel_h/kernel_wは、以下の条件を満たす必要があります。Nは1から7までの整数でなければなりません。その範囲の外での回帰はサポートされていません。Nは以下に計算されます。画像は、最後の章でdilated_kernel_h/wと異なるdilation_kernel_h / wをスペルします。画像のスペルは保存されます。

| 条件: | 計算式 |
|---|---|
| A (1) | 幅 \* 分岐 \_kernel\_h &lt;= 2048 \* N |
| A (2) | 幅 &lt;= 4096 |
| A / 導入事例 | N = 8 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 2) |
| A / 奥行きの結束 | N = 8 - セル((dilation\_kernel\_h \* dilation\_kernel\_w) / 4096) |
| A / コンブトランポーズ/デコンボリューション | N = 8 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 2) |

> 元のヘッダーはノート9を参照しますが、供給された入力ノートリストは1–8のみです。注9は見つかりず、発明されていません。

## RK3562 {#rk3562}

![ソースPDFからモデル入力制約](/assets/localized/figures/en/4e260903742a1124939b.webp)

元の編集可能な転写(合併細胞が拡大)

| プラットフォーム | 第一層精密 | 入力寸法 | 第一層入力タイプを構成 | 平均/スケール/量りのバックエンド | 幅アライメント(エレメント)、チャンネル=1,3,4 | 横の直線(要素)、チャネル1,3,4 | 幅制限、チャンネル=1,3,4 | 幅制限、チャンネル1,3,4 |
|---|---|---|---|---|---|---|---|---|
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
|---|---|
| A (1) | 幅 \* 分岐 \_kernel\_h &lt;= 2048 \* N |
| A (2) | 幅 &lt;= 4096 |
| A / 導入事例 | N = 8 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 2) |
| A / 奥行きの結束 | N = 8 - セル((dilation\_kernel\_h \* dilation\_kernel\_w) / 4096) |
| A / コンブトランポーズ/デコンボリューション | N = 8 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 2) |

| 条件: | 計算式 |
|---|---|
| B (1) | 幅 \* 分岐 \_kernel\_h &lt;= 2048 \* N |
| B (2) | 幅 &lt;= 4096 |
| B / 導入事例 | N = 8 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 2) |
| B / 奥行きの結束 | N = 8 - セル((dilation\_kernel\_h \* dilation\_kernel\_w) / 4096) |
| B / ConvTranspose/Deconvolution(コンボトランスポーズ) | N = 8 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 2) |

## RK3576/RV1126B {#rk3576rv1126b}

![ソースPDFからモデル入力制約](/assets/localized/figures/en/d4f97bf9b07277ebace1.webp)

元の編集可能な転写(合併細胞が拡大)

| プラットフォーム | 第一層精密 | 入力寸法 | 第一層入力タイプを構成 | 平均/スケール/量りのバックエンド | 幅アライメント(エレメント)、チャンネル=1,3,4 | 横の直線(要素)、チャネル1,3,4 | 幅制限、チャンネル=1,3,4 | 幅制限、チャンネル1,3,4 |
|---|---|---|---|---|---|---|---|---|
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
|---|---|
| A (1) | 幅 \* 分岐 \_kernel\_h &lt;= 2048 \* N |
| A (2) | 幅 &lt;= 4096 |
| A / 導入事例 | N = 8 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 2) |
| A / 奥行きの結束 | N = 8 - セル((dilation\_kernel\_h \* dilation\_kernel\_w) / 2048) |
| A / コンブトランポーズ/デコンボリューション | N = 8 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 2) |

| 条件: | 計算式 |
|---|---|
| B (1) | 幅 \* 分岐 \_kernel\_h &lt;= 2048 \* N |
| B (2) | 幅 &lt;= 4096 |
| B / 導入事例 | N = 8 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 2) |
| B / 奥行きの結束 | N = 8 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 2048), 3) |
| B / ConvTranspose/Deconvolution(コンボトランスポーズ) | N = 12 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 2) |

## RK2118 {#rk2118}

![ソースPDFからモデル入力制約](/assets/localized/figures/en/dde47a6f2a3dcfc0da65.webp)

元の編集可能な転写(合併細胞が拡大)

| プラットフォーム | 第一層精密 | 入力寸法 | 第一層入力タイプを構成 | 平均/スケール/量りのバックエンド | 幅アライメント(エレメント)、チャンネル=1,3,4 | 横の直線(要素)、チャネル1,3,4 | 幅制限、チャンネル=1,3,4 | 幅制限、チャンネル1,3,4 |
|---|---|---|---|---|---|---|---|---|
| RK2118 | float16 | 4 | float16 | CPU | 4 | 1 | A | 制限なし |
| RK2118 | float16 | 寸法が4次元ではない | float16 | CPU | 1 | 1 | A | 制限なし |

各回帰型の場合、幅/kernel_h/kernel_wは、以下の条件を満たす必要があります。Nは1から7までの整数でなければなりません。その範囲の外での回帰はサポートされていません。Nは以下に計算されます。画像は、最後の章でdilated_kernel_h/wと異なるdilation_kernel_h / wをスペルします。画像のスペルは保存されます。

| 条件: | 計算式 |
|---|---|
| A (1) | 幅 \* 分岐 \_kernel\_h &lt;= 2048 \* N |
| A (2) | 幅 &lt;= 4096 |
| A / 導入事例 | N = 8 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 2) |
| A / 奥行きの結束 | N = 8 - セル((dilation\_kernel\_h \* dilation\_kernel\_w) / 4096) |
| A / コンブトランポーズ/デコンボリューション | N = 8 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 2) |

## RV1103B {#rv1103b}

![ソースPDFからモデル入力制約](/assets/localized/figures/en/8b6d874991154778cbf0.webp)

元の編集可能な転写(合併細胞が拡大)

| プラットフォーム | 第一層精密 | 入力寸法 | 第一層入力タイプを構成 | 平均/スケール/量りのバックエンド | 幅アライメント(エレメント)、チャンネル=1,3,4 | 横の直線(要素)、チャネル1,3,4 | 幅制限、チャンネル=1,3,4 | 幅制限、チャンネル1,3,4 |
|---|---|---|---|---|---|---|---|---|
| RV1103B/RV1106B | int8 | 4 | uint8 | NPU | 8 | 1 | A | 制限なし |
| RV1103B/RV1106B | int8 | 4 | int8 | NPU | 8 | 1 | A | 制限なし |

各回帰型の場合、幅/kernel_h/kernel_wは、以下の条件を満たす必要があります。Nは1から7までの整数でなければなりません。その範囲の外での回帰はサポートされていません。Nは以下に計算されます。画像は、最後の章でdilated_kernel_h/wと異なるdilation_kernel_h / wをスペルします。画像のスペルは保存されます。

| 条件: | 計算式 |
|---|---|
| A (1) | 幅 \* 分岐 \_kernel\_h &lt;= 2048 \* N |
| A (2) | 幅 &lt;= 4096 |
| A / 導入事例 | N = 8 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 2) |
| A / 奥行きの結束 | N = 8 - セル((dilation\_kernel\_h \* dilation\_kernel\_w) / 4096) |
| A / コンブトランポーズ/デコンボリューション | N = 8 - MAX(CEIL(dilation\_kernel\_h \* dilation\_kernel\_w) / 128), 2) |

> 元のヘッダーはノート9を参照しますが、供給された入力ノートリストは1–8のみです。注9は見つかりず、発明されていません。

## モデル 出力制限 {#model-output-limitations}

1. 出力テンソルタイプがNHWCで、出力変換がNPUによって実装されている場合は、アライメント要件があります。CPUの実装にはアライメント要件はありません。

2. 出力精度型 int8/float16 は、モデルの最後のレイヤーの生出力のデータタイプを示します。

3. NCHW 出力では、NPU がゼロコピーインターフェースで実装した場合、出力メモリサイズは、クライドされたサイズに基づいている必要があります。

4. NC1HWC2出力では、出力メモリサイズは、クライドサイズに基づいている必要があります。

## RK3566/RK3568 {#rk3566rk3568-1}

| プラットフォーム | モデル出力精度 | 出力寸法 | 出力レイアウト | チャネルの直線 | H\*W の直線 |
|---|---|---|---|---|---|
| RK3566/RK3568 | int8 | 4 | NCHW | なし | なし |
| RK3566/RK3568 | int8 | 4 | NHWC | にアライメント 8 | なし |
| RK3566/RK3568 | int8 | 4 | NC1HWC2 | 最後の層のconvolution: 16に一直線に並べられる;非convolution: 8に一直線に並べられる | に 4 を合わせて下さい |
| RK3566/RK3568 | int8 | 4 | UNDEFINE | なし | なし |
| RK3566/RK3568 | float16 | 4 | NCHW | なし | なし |
| RK3566/RK3568 | float16 | 4 | NHWC | に 4 を合わせて下さい | なし |
| RK3566/RK3568 | float16 | 4 | NC1HWC2 | 最後の層のconvolution: 8に一直線に並べられる;非convolution:4に一直線に並べられる | に 4 を合わせて下さい |
| RK3566/RK3568 | float16 | 4 | UNDEFINE | なし | なし |
| RK3566/RK3568 | 制限なし | 4D ではない | UNDEFINE | なし | なし |

## RK3588 {#rk3588-1}

| プラットフォーム | モデル出力精度 | 出力寸法 | 出力レイアウト | チャネルの直線 | H\*W の直線 |
|---|---|---|---|---|---|
| RK3588 | int8 | 4 | NCHW | なし | なし |
| RK3588 | int8 | 4 | NHWC | 16 にアライメント | なし |
| RK3588 | int8 | 4 | NC1HWC2 | 最後の層の関与: 32 に整列; 非関与: 16 に整列 | に 4 を合わせて下さい |
| RK3588 | int8 | 4 | UNDEFINE | なし | なし |
| RK3588 | float16 | 4 | NCHW | なし | なし |
| RK3588 | float16 | 4 | NHWC | にアライメント 8 | なし |
| RK3588 | float16 | 4 | NC1HWC2 | 最後の層のconvolution: 16に一直線に並べられる;非convolution: 8に一直線に並べられる | に 4 を合わせて下さい |
| RK3588 | float16 | 4 | UNDEFINE | なし | なし |
| RK3588 | 制限なし | 4D ではない | UNDEFINE | なし | なし |

## RV1103/RV1106 {#rv1103rv1106-1}

| プラットフォーム | モデル出力精度 | 出力寸法 | 出力レイアウト | チャネルの直線 | H\*W の直線 |
|---|---|---|---|---|---|
| RV1103/RV1106 | int8 | 4 | NC1HWC2 | 最後の層の関与: 32 に整列; 非関与: 16 に整列 | に 4 を合わせて下さい |
| RV1103/RV1106 | int8 | 4 | NHWC | なし | なし |

## RK3562 {#rk3562-1}

| プラットフォーム | モデル出力精度 | 出力寸法 | 出力レイアウト | チャネルの直線 | H\*W の直線 |
|---|---|---|---|---|---|
| RK3562 | int8 | 4 | NCHW | なし | なし |
| RK3562 | int8 | 4 | NHWC | なし | なし |
| RK3562 | int8 | 4 | NC1HWC2 | 最後の層の関与: 32 に整列; 非関与: 16 に整列 | に 4 を合わせて下さい |
| RK3562 | int8 | 4 | UNDEFINE | なし | なし |
| RK3562 | float16 | 4 | NCHW | なし | なし |
| RK3562 | float16 | 4 | NHWC | なし | なし |
| RK3562 | float16 | 4 | NC1HWC2 | 最後の層のconvolution: 16に一直線に並べられる;非convolution: 8に一直線に並べられる | に 4 を合わせて下さい |
| RK3562 | float16 | 4 | UNDEFINE | なし | なし |
| RK3562 | 制限なし | 4D ではない | UNDEFINE | なし | なし |

## RK3576/RV1126B {#rk3576rv1126b-1}

| プラットフォーム | モデル出力精度 | 出力寸法 | 出力レイアウト | チャネルの直線 | H\*W の直線 |
|---|---|---|---|---|---|
| RK3576/RV1126B | int8 | 4 | NCHW | なし | なし |
| RK3576/RV1126B | int8 | 4 | NHWC | なし | なし |
| RK3576/RV1126B | int8 | 4 | NC1HWC2 | 最後の層の関与: 32 に整列; 非関与: 16 に整列 | に 4 を合わせて下さい |
| RK3576/RV1126B | int8 | 4 | UNDEFINE | なし | なし |
| RK3576/RV1126B | float16 | 4 | NCHW | なし | なし |
| RK3576/RV1126B | float16 | 4 | NHWC | なし | なし |
| RK3576/RV1126B | float16 | 4 | NC1HWC2 | 最後の層のconvolution: 16に一直線に並べられる;非convolution: 8に一直線に並べられる | に 4 を合わせて下さい |
| RK3576/RV1126B | float16 | 4 | UNDEFINE | なし | なし |
| RK3576/RV1126B | 制限なし | 4D ではない | UNDEFINE | なし | なし |

## RK2118 {#rk2118-1}

| プラットフォーム | モデル出力精度 | 出力寸法 | 出力レイアウト | チャネルの直線 | H\*W の直線 |
|---|---|---|---|---|---|
| RK2118 | float16 | 4 | NC1HWC2 | 最後の層のconvolution: 8に一直線に並べられる;非convolution:4に一直線に並べられる | に 4 を合わせて下さい |
| RK2118 | float16 | 4 | NHWC | なし | なし |
| RK2118 | float16 | 4D ではない | UNDEFINE | なし | なし |

## RV1103B/RV1106B {#rv1103brv1106b}

| プラットフォーム | モデル出力精度 | 出力寸法 | 出力レイアウト | チャネルの直線 | H\*W の直線 |
|---|---|---|---|---|---|
| RV1103B/RV1106B | int8 | 4 | NC1HWC2 | 最後の層のconvolution: 8に一直線に並べられる;非convolution: 8に一直線に並べられる | に 4 を合わせて下さい |
| RV1103B/RV1106B | int8 | 4 | NHWC | なし | なし |

## 特別ノート {#special-notes}

## d\_kernel\_h をディラト {#dilated_kernel_h}

dlated\_kernel\_h = カーネル\_h \* dlations\_h - dlations\_h + 1

## d\_kernel\_w をテンプレート化 {#dilated_kernel_w}

dlated\_kernel\_w = カーネル\_w \* dlations\_w - dlations\_w + 1

{% endraw %}
