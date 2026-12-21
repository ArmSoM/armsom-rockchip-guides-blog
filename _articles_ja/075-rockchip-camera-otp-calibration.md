---
title: 'Rockchip カメラ モジュール OTP キャリブレーション: AWB、LSC、PDAF、API およびデータ形式'
description: AWB/LSC、ゲインマップ/DCCマップの校正と検証、すべてのAPI、sensor.ini、サンプルコード、OTPレイアウトの完全V1.0.34参照。
translation_key: 075-rockchip-camera-otp-calibration
slug: 075-rockchip-camera-otp-calibration
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: camera
products: []
tags:
- Rockchip
- カメラ
- OTP
- PDAF
- AWB
- LSC
keywords: ArmSoM Rockchip カメラ OTP AWB LSC PDAF
excerpt: AWB/LSC、ゲインマップ/DCCマップの校正と検証、すべてのAPI、sensor.ini、サンプルコード、OTPレイアウトの完全V1.0.34参照。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip カメラ モジュール OTP キャリブレーション: AWB、LSC、PDAF、API およびデータ形式

この記事は、47 ページの英語版 V1.0.34 ソースの技術本文 (PDF pp.9–47) を完全に保存しています。対応する中国語の PDF は提供されていませんでした。中国語とロシア語は英語のソースを完全に翻訳します。 3 つの記事はすべて、オリジナルの英語 PDF の図を使用しており、これらのオリジナルにすでに存在する中国語のラベルも含まれています。コード、パラメータ、識別子、サンプル値、およびコード コメントはソース テキストを保持します。散文とキャプションはローカライズされています。

ソースチップセットの範囲を以下に再現します。単一のカーネル バージョンや特定の ArmSoM ボードを指定するものではありません。これは ArmSoM プラットフォームのリファレンスです。実際の SoC、モジュール、センサー、VCM/OIS、ISP、SDK/BSP、キャリブレーション DLL/API バージョン、ドライバー、OTP/EEPROM レイアウトを確認します。ソース モジュールのサンプルは ArmSoM テスト結果ではありません。ハードウェアの検証、キャリブレーション、プログラミング、またはカメラの操作は実行されませんでした。

**運用上のリスクとソースに関する注意事項:** OTP/EEPROM プログラミングは元に戻せなくなったり、モジュール キャリブレーションを上書きしたりする可能性があります。まず、メーカーのワークフローとターゲットのストレージ レイアウトを確認してください。いくつかのソースのデフォルト、関数宣言、および付録の呼び出しが異なります。付録はソースの例であり、コンパイル可能性や製品への適合性を保証するものではありません。式、アドレス、ビット幅、ID はソース値を保持します。技術定数は黙って修正されませんでした。

| ソースチップセットの範囲 |
|---|
| RV1109 / RV1126 / RK356X / RK3588 |

出典の注意事項と検証記録:
[編集メモ](/docs/rockchip-camera-otp-calibration/EDITORIAL-NOTES.md)。 [ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source EN PDF p.9, block 0 -->

## 1 LSC&AWBキャリブレーションプロセス {#1-lscawb-calibration-process}

<!-- Source EN PDF p.9, block 1 -->

### 1.1 校正スキーム {#11-calibration-scheme}

<!-- Source EN PDF p.9, block 2 -->

1 円 光源環境・機器

<!-- Source EN PDF p.9, block 3 -->

D50 (5000K±100K) により、他の環境からの迷光干渉を回避します。

<!-- Source EN PDF p.9, block 4 -->

上記の光源を満たすホモジナイザーまたは DNP ライトボックス。ホモジナイザーを次の図に示します。

<!-- Source EN PDF p.9, block 5 -->

![英語のソースからの技術図、p.9](/docs/rockchip-camera-otp-calibration/assets/en-p09-figure1.webp)

*英語ソースの技術図、PDF p.9.*

<!-- Source EN PDF p.9, block 6 -->

. . 撮影方法

<!-- Source EN PDF p.9, block 7 -->

1 円 実際の状況に応じて、次の2つの方法のいずれかを選択できます
   1. ホモジナイザーを使用する: モジュールの端面、ホモジナイザー、および光源パネルを平行に保ち、レンズに面するホモジナイザーのコーティング面を水平近くに置きます。
   2. DNP ライトボックスを使用する: モジュールを DNP 光源パネルの 1 ～ 2 cm 前に配置し、モジュールの端面を光源パネルと平行に保ちます。
 2. ミラー/フリップなどの機能を無効にする
 3. 画像のGチャンネルの最大輝度(8bit)が160～180になるように露出値を選択してください。
 4. その露出を使用して生の画像を撮影し、保存します

<!-- Source EN PDF p.9, block 8 -->

3 円 AWBの口径測定

<!-- Source EN PDF p.9, block 9 -->

1\。 Raw 画像の中央領域 (各チャンネルの長さと幅の 20%) を選択し、R、Gr、Gb、B チャンネルの平均値を計算します。

<!-- Source EN PDF p.9, block 10 -->

Gr_ave=ROIの平均 - ブラックレベル

<!-- Source EN PDF p.9, block 11 -->

Gb_ave=Gb 平均 ROI - ブラックレベル

<!-- Source EN PDF p.9, block 12 -->

R_ave = ROIの赤の平均 - ブラックレベル

<!-- Source EN PDF p.9, block 13 -->

B_ave = ROIのブルー平均 - ブラックレベル

<!-- Source EN PDF p.9, block 14 -->

. . R/Gb と B/Gb と Gr/Gb を計算する

<!-- Source EN PDF p.9, block 15 -->

`R/Gb=R_ave/Gb_ave`

<!-- Source EN PDF p.9, block 16 -->

`B/Gb=B_ave/Gb_ave`

<!-- Source EN PDF p.10, block 17 -->

`Gr/Gb=Gr_ave/Gb_ave`

<!-- Source EN PDF p.10, block 18 -->

3 円 固定点 R/Gb、B/Gb、および Gr/Gb 10 bitsR/Gb_hex=R/Gb\* 1024

<!-- Source EN PDF p.10, block 19 -->

`B/Gb_hex=B/Gb * 1024`

<!-- Source EN PDF p.10, block 20 -->

`Gr/Gb_hex=Gr/Gb * 1024`

<!-- Source EN PDF p.10, block 21 -->

4 円 LSCの口径測定

<!-- Source EN PDF p.10, block 22 -->

1\。校正計算の目標値を 70% に設定します。

<!-- Source EN PDF p.10, block 23 -->

2\。 4 つのチャネルのそれぞれのゲインを 10 ビットに計算します。

<!-- Source EN PDF p.10, block 24 -->

### 1.2 制御方式 {#12-control-schemes}

<!-- Source EN PDF p.10, block 25 -->

1 円 LSCの口径測定の前に

<!-- Source EN PDF p.10, block 26 -->

1 円 Yの陰影の標準:

<!-- Source EN PDF p.10, block 27 -->

`ROI = 1/5 Width * 1/5Height`

<!-- Source EN PDF p.10, block 28 -->

`YShading_Corner = Y_Corner/Y_Center`

<!-- Source EN PDF p.10, block 29 -->

`30% < YShading_Corner < 55%`

<!-- Source EN PDF p.10, block 30 -->

`Ydiffer = YShading_Corner_Max - YShading_Corner_Min < 7%`

<!-- Source EN PDF p.10, block 31 -->

. . 色の陰影の標準:

<!-- Source EN PDF p.10, block 32 -->

単一モジュールの色シェーディングの均一性 (単一モジュールの各ブロックと中央ブロック間の差異を制御)

<!-- Source EN PDF p.10, block 33 -->

ROIフレーム: 1/5\*1/5 24ブロックと中央ブロックの差を計算

<!-- Source EN PDF p.10, block 34 -->

`ROI = 1/5Width * 1/5Height`

<!-- Source EN PDF p.10, block 35 -->

`|(R/G_Corner)/(R/G_Center)-1| < 15%`

<!-- Source EN PDF p.10, block 36 -->

`|(B/G_Corner)/(B/G_Center)-1| < 15%`

<!-- Source EN PDF p.10, block 37 -->

. . LSCの口径測定

<!-- Source EN PDF p.10, block 38 -->

モジュール配置の問題によるキャプチャされたRAWデータの周りに実行する問題については、比例パラメータカード制御校正結果がlsc_otp_Calibrateインタフェース(デフォルト比=1.5)を追加しました。

<!-- Source EN PDF p.10, block 39 -->

モジュール自体の組み立てにより光学中心がずれた場合、その比率を大きくすることで通過率を高めることができます。

<!-- Source EN PDF p.10, block 40 -->

3 円 LSCの口径測定の後で

<!-- Source EN PDF p.10, block 41 -->

1 円 Yの陰影の標準:

<!-- Source EN PDF p.10, block 42 -->

`ROI = 1/5 Width * 1/5Height`

<!-- Source EN PDF p.10, block 43 -->

`YShading_Corner = Y_Corner/Y_Center`

<!-- Source EN PDF p.10, block 44 -->

`Ydiffer = YShading_Corner_Max - YShading_Corner_Min < 5%`

<!-- Source EN PDF p.10, block 45 -->

. . 色の陰影の標準:

<!-- Source EN PDF p.10, block 46 -->

単一モジュールの色シェーディングの均一性 (単一モジュールの各ブロックと中央ブロック間の差異を制御)

<!-- Source EN PDF p.10, block 47 -->

ROIフレーム: 1/5\*1/5 24ブロックと中央ブロックの差を計算

<!-- Source EN PDF p.10, block 48 -->

`ROI = 1/5Width * 1/5Height`

<!-- Source EN PDF p.10, block 49 -->

`|(R/G_Corner)/(R/G_Center)-1| < 5%`

<!-- Source EN PDF p.11, block 50 -->

`|(B/G_Corner)/(B/G_Center)-1| < 5%`

<!-- Source EN PDF p.12, block 51 -->

## 2 PDAF キャリブレーション プロセス {#2-pdaf-calibration-process}

<!-- Source EN PDF p.12, block 52 -->

PDAF キャリブレーションは、ゲイン マップ キャリブレーションと DCC マップ キャリブレーションの 2 つの部分に分かれており、キャリブレーション プロセスは次のとおりです。

<!-- Source EN PDF p.12, block 53 -->

![英語のソースからの技術図、p.12](/docs/rockchip-camera-otp-calibration/assets/en-p12-figure1.webp)

*英語ソースの技術図、PDF p.12.*

<!-- Source EN PDF p.12, block 54 -->

### 2.1 校正前の準備 {#21-preparation-before-calibration}

<!-- Source EN PDF p.12, block 55 -->

1 円 モジュールの準備

<!-- Source EN PDF p.12, block 56 -->

(1)レンズ汚れ検出

<!-- Source EN PDF p.12, block 57 -->

(2) VCM 検出: 直線性、レンズ位置精度、安定性をテストします。

<!-- Source EN PDF p.12, block 58 -->

(3) AF基本補正：

<!-- Source EN PDF p.12, block 59 -->

DACと焦点距離の関係を決定するために、-----は、フォーカスInfとMarcoでモジュールレンズのモータの位置をキャリブレーションし、対応するDAC_infとDac_marco値を記録し、DCC_LENS_BEGINとDCC_LENS_ENDを決定し、フォーカスがモータの中心位置で最も明確にされると、対応するオブジェクトの距離はDCCマップキャリブレーション距離です。

<!-- Source EN PDF p.12, block 60 -->

モーターの中央位置 DAC = (DAC_INF + DAC_MACRO)/2、および対応する口径測定距離はフィールドテーブルのレンズの深さを照会することによって決定することができます。 まず、フィールドテーブルのレンズ深度でINFとMACROのレンズシフトを決定し、2間の中間距離を計算し、フィールドテーブルの深さから中央距離に近接するレンズシフトを見つけます。つまり、モータの中央位置と対応するオブジェクトの距離Aです。 例えば、オブジェクトの距離が無限になると、対応するレンズシフトは0で、最も近いオブジェクトの間隔は10cmで選択され、対応するレンズシフトは-0.183で、モータの中央位置のレンズシフトは-0.0915で、これは-0.091に最も近いもので、対応するDCCマップは0.20mです。

<!-- Source EN PDF p.13, block 61 -->

| 対象物までの距離 (m) | レンズシフト(mm) | ファーフィールド (m) | ニアフィールド (m) |
|---|---|---|---|
| INF | 0.000 | - | - |
| 10.0 | -0.002 | INF | 4.33 |
| 7.6 | -0.002 | 14417.449 | 3.81 |
| 5.0 | -0.004 | 14.511 | 3.02 |
| 4.0 | -0.004 | 8.406 | 2.63 |
| 3.0 | -0.006 | 4.941 | 2.15 |
| 2.0 | -0.009 | 2.71 | 1.59 |
| 1.9 | -0.009 | 2.53 | 1.52 |
| 1.8 | -0.010 | 2.35 | 1.46 |
| 1.7 | -0.010 | 2.19 | 1.39 |
| 1.6 | -0.011 | 2.02 | 1.32 |
| 1.5 | -0.012 | 1.87 | 1.25 |
| 1.4 | -0.013 | 1.71 | 1.18 |
| 1.3 | -0.014 | 1.57 | 1.11 |
| 1.2 | -0.015 | 1.42 | 1.04 |
| 1.1 | -0.016 | 1.28 | 0.96 |
| 1.0 | -0.018 | 1.15 | 0.88 |
| 0.9 | -0.020 | 1.02 | 0.81 |
| 0.8 | -0.022 | 0.89 | 0.72 |
| 0.7 | -0.025 | 0.77 | 0.64 |
| 0.6 | -0.029 | 0.65 | 0.56 |
| 0.5 | -0.035 | 0.53 | 0.47 |
| 0.45 | -0.039 | 0.478 | 0.425 |
| 0.40 | -0.044 | 0.422 | 0.380 |
| 0.35 | -0.051 | 0.366 | 0.335 |
| 0.30 | -0.059 | 0.312 | 0.289 |
| 0.25 | -0.071 | 0.258 | 0.242 |
| 0.20 | -0.091 | 0.202 | 0.192 |
| 0.15 | -0.120 | 0.153 | 0.147 |
| 0.14 | -0.129 | 0.142 | 0.138 |
| 0.13 | -0.140 | 0.132 | 0.128 |
| 0.12 | -0.152 | 0.122 | 0.118 |
| 0.11 | -0.166 | 0.111 | 0.109 |
| 0.10 | -0.183 | 0.101 | 0.099 |
| 0.09 | -0.205 | 0.091 | 0.089 |
| 0.08 | -0.232 | 0.081 | 0.079 |
| 0.07 | -0.267 | 0.071 | 0.069 |
| 0.06 | -0.315 | 0.060 | 0.060 |
| 0.05 | -0.383 | 0.050 | 0.050 |

<!-- Source EN PDF p.15, block 63 -->

| アイテム | 詳細 | 注記 |
|---|---|---|
| 試験チャート | Vendor の定義 | チェックボード、ダイヤモンドチャートなど、高コントラストと適度な周波数でテストチャートを持っていることを推奨しています |
| 表面照明の明るさをテストして下さい | 400Lux以上 | イメージングはフリッカーではない |
| モジュールとテストチャート間の距離 | INF:2~5m マルコ:10-20cm (詳細はフィールドテーブルの深さを参照) | INF距離は、テレコンバーターを使用して望遠位置をシミュレートします |
| モジュールは方向を訂正します | INF/MACROが修正されると、モジュールの光学軸は水平です | 開いたループVCMの場合、水平方向のみが修正され、クローズドループVCMの場合、光学軸は上方補正できます。Inf/Macro補正方向は同じです |
| 設定をゲット | AWBと同じ | デジタルゲインは1で固定され、アナログゲイン(従来型PDまたは2x1OCL)が1xに設定されます。デュアルフォトダイオードのPDは、2xに再び設定されます) |
| センサー設定 | センサーのミラー/フリップ/OB/deadピクセル取り外しのようなDisable設定 |  |
| イメージの明るさの条件 | AWBと同じ | フルサイズで表示すると、画面中央の1/32W*1/32HのROI領域におけるTOP 10%Gチャネルの平均輝度値が800LSB(raw10)で、デュアルpd Gチャンネルの平均値は700LSB(raw10)です。 |
| エラーテストのサンプル数 | 範囲の点検:各モジュールは正確に点検されるべきです:10pcsより大きい | 試験が失敗した場合は、修正方法はAFを遠くにし、焦点補正の近傍でより正確に結果を作るために変更する必要があります |

<!-- Source EN PDF p.15, block 64 -->

(4) モジュールが OIS 対応の場合、lsc と pdaf を校正する前に手ぶれ補正を完了する必要があります。モーターを基準 XY 位置に移動して、OIS が設定されていることを確認します。このステップでは、LSC および PDAF インデックス作成用のフラット フィールド イメージを生成します。

<!-- Source EN PDF p.15, block 65 -->

(5) 黒レベルと LSC 補正を完了し、必要に応じて像面湾曲を補正します。

<!-- Source EN PDF p.15, block 66 -->

2、モジュールAEの設定

<!-- Source EN PDF p.15, block 67 -->

(1) モジュール AE 設定: デジタル ゲインは 1 に固定されます。アナログ ゲイン (従来の PD または 2x1OCL、再び 1x に設定、デュアル フォトダイオードの PD はピクセル ブルーミングを防ぐために再び 2x に設定)

<!-- Source EN PDF p.15, block 68 -->

<!-- Source EN PDF p.15, block 69 -->

(2) 露光時間:デュアルパッドの充電ブロードキャスト現象および通常のピクセルの過剰露光を防ぐため(regular_pixel=dual_pd_l+dual_pd_r)、フルサイズを表示するときにセンターエリア700(raw10)のGチャネルの明るさを作るための露出時間を調節します。 OCLおよび金属シールドタイプの場合、中心地に800(raw10)のGチャネルの明るさが保証されます エリア センサーは、電源周波数干渉を回避するために、10msの整数に曝露時間を設定することをお勧めします。

<!-- Source EN PDF p.16, block 70 -->

### 2.2 ゲインマップの校正 {#22-gain-map-calibration}

<!-- Source EN PDF p.16, block 71 -->

1、光源環境と機材

<!-- Source EN PDF p.16, block 72 -->

D50 (5000K±100K) は、他の環境での迷光干渉を回避します。

<!-- Source EN PDF p.16, block 73 -->

上記光源に適合するホモジナイザーまたはDNPライトボックス、積分球；

<!-- Source EN PDF p.16, block 74 -->

2、撮影方法

<!-- Source EN PDF p.16, block 75 -->

![英語版のソースからの技術図、p.16](/docs/rockchip-camera-otp-calibration/assets/en-p16-figure1.webp)

*英語ソースの技術図、PDF p.16.*

<!-- Source EN PDF p.16, block 76 -->

  1. 均一な面光源の前にモジュールを配置し、モジュールの端面を光源表面と平行に保ちます（たとえば、実験で使用した積分球、パネルの輝度値は6.6に調整されています）。面光源が画像を満たすようにホモジナイザーをレンズの前端に配置します。
  2. センサーのゲイン - 金属シールドおよび 2x1OCL タイプのセンサーの場合は、再度設定して dgain を 1x に設定します。デュアル PD タイプのセンサーの場合は、再度 2x に設定し、dgain を 1x に設定し、露光時間を 10 の倍数に設定します。
  3. センサーのミラー/フリップ/OBなどの設定をオフにする
  4. 画面中央の 1/32W\*1/32H の ROI エリアの TOP 10% G チャネルの平均輝度値は、フルサイズで表示した場合、800LSB (raw10) または 200LSB (raw8) です。デュアル pd G チャネルの平均値は 700LSB (raw10) または 175LSB (raw8) です。
  5. カメラの電源を入れて3分間ウォームアップし、モーターを中央の位置に移動してRAW画像を3枚連続で撮影します。まず、デッドピクセル数が許容範囲を超えているかどうかを確認します。デッドピクセル数が許容範囲を超えている場合は、画像の明るさを下げて再度撮影する必要があります。デッドピクセル検出に合格すると、平均画像データが取得されます。

<!-- Source EN PDF p.16, block 77 -->

3、校正

<!-- Source EN PDF p.16, block 78 -->

pdaf_gainmap_calibration(...) 関数はゲインマップデータを生成し、ゲインマップのサイズを取得します。これはgainmap_width\*gainmap_height\*2バイトです(左ゲインマップと右ゲインマップを含みます)。

<!-- Source EN PDF p.16, block 79 -->

4、検証

<!-- Source EN PDF p.16, block 80 -->

1\. 戻り値が1の場合、環境が同じであることを確認してください。テストイメージをとり、キャリブレーションされたゲインマップとテスト画像を関数pdaf_gainmap_vertification(...)に入力します。もし戻り値が1の場合、検証が成功し、キャリブレーションされたゲインマップが利用可能になります。戻り値が-1の場合、デッドピクセルの数は許容範囲を超えたり、画像の明るさや再撮影を減らす必要があるかどうかを示します。

<!-- Source EN PDF p.16, block 81 -->

. . 検証基準

<!-- Source EN PDF p.16, block 82 -->

ゲインマップによって補正された左 PD ピクセルと右 PD ピクセルの差が 5% 未満であれば、検証は成功です。

<!-- Source EN PDF p.17, block 83 -->

### 2.3 DCC マップのキャリブレーション {#23-dcc-map-calibration}

<!-- Source EN PDF p.17, block 84 -->

DCC(焦点変換係数)は、モータ位置と左右の画像差の関係を表し、異なる領域に画像を分割し、同じステップでモータを動かし、pd値を異なる位置で計算し、異なる領域のDCC値を取得するには線形回帰を使用します ---DCCMAP

![ソースの式、PDF p.17](/docs/rockchip-camera-otp-calibration/assets/en-p17-formula1.webp)

`DCC = Δlensposition[dac]/Δphasedisparity[pixel]`

<!-- Source EN PDF p.17, block 85 -->

![英語のソース、p.17 の技術的な図](/docs/rockchip-camera-otp-calibration/assets/en-p17-figure1.webp)

*英語ソースの技術図、PDF p.17.*

<!-- Source EN PDF p.17, block 86 -->

[オプション]

<!-- Source EN PDF p.17, block 87 -->

一部のモジュールでは、PD_OFFSET は校正が必要です。 例えば、モーターがDAC_0であるとき、ぼやけた焦点のプロットが得られると計算された明確な焦点DAC = DAC_0 + PD \* DCC + PD_OFFSET \* DCC

<!-- Source EN PDF p.17, block 88 -->

1、光源環境と機材

<!-- Source EN PDF p.17, block 89 -->

D50 (5000K±100K) により、他の環境からの迷光干渉を回避します。

<!-- Source EN PDF p.17, block 90 -->

上記の光源、積分球、白黒標準プレートを満たす均質シートまたは DNP ライトボックス。

<!-- Source EN PDF p.17, block 91 -->

標準プレート: 標準プレートはカスタマイズされた半透明のフィルム シートでできており、パターンは等間隔の黒と白のストライプまたは菱形のグリッドです。

<!-- Source EN PDF p.17, block 92 -->

![英語のソース、p.17 の技術的な図](/docs/rockchip-camera-otp-calibration/assets/en-p17-figure2.webp)

*英語ソースの技術図、PDF p.17.*

<!-- Source EN PDF p.18, block 93 -->

![英語のソースからの技術図、p.18](/docs/rockchip-camera-otp-calibration/assets/en-p18-figure2.webp)

*英語ソースの技術図、PDF p.18.*

<!-- Source EN PDF p.18, block 94 -->

![英語のソースからの技術図、p.18](/docs/rockchip-camera-otp-calibration/assets/en-p18-figure1.webp)

*英語ソースの技術図、PDF p.18.*

<!-- Source EN PDF p.18, block 95 -->

キャリブレーション距離 a は、2.1.1 AF ベース補正ステップで決定されます。

<!-- Source EN PDF p.18, block 96 -->

標準の幅は、レンズの水平 FOV と推奨される校正距離 a によって異なります。

![出典式, PDF p.18](/docs/rockchip-camera-otp-calibration/assets/en-p18-formula1.webp)

`S >= a * tan(FOV * pi/360) * 2/0.9`

<!-- Source EN PDF p.18, block 97 -->

キャリブレーション距離は、2.1.1 AF ベース補正ステップで決定されます。

<!-- Source EN PDF p.18, block 98 -->

標準の幅は、レンズの水平 FOV と推奨される校正距離 a によって異なります。

![出典式, PDF p.18](/docs/rockchip-camera-otp-calibration/assets/en-p18-formula2.webp)

`λ[mm] = (u[um]/1000) * raw_width/(6 * dccmap_width)`

![出典式, PDF p.18](/docs/rockchip-camera-otp-calibration/assets/en-p18-formula3.webp)

`W[mm] = (a[mm] - f[mm])/f[mm] * λ[mm]`

<!-- Source EN PDF p.18, block 99 -->

IMX258では、係数λは0.11で、S5KJN1では、係数λは0.088〜0.099であることが推奨されます。

<!-- Source EN PDF p.18, block 100 -->

DCC キャリブレーションには、標準ボードの正しいカスタマイズと配置が必要です。また、ストライプの不適切なサイズ、配置中の回転や変形、明るさの過度の調光や露出過多により、DCC キャリブレーションが失敗します。これは、いくつかのエラーの場合について次の図に示すように、DCC キャリブレーションの失敗につながります。

<!-- Source EN PDF p.18, block 101 -->

![英語のソースからの技術図、p.18](/assets/localized/figures/en/e5902edf7a3856f4578e.webp)

*英語ソースの技術図、PDF p.18.*

<!-- Source EN PDF p.18, block 102 -->

2、撮影方法

<!-- Source EN PDF p.19, block 103 -->

  1. 縞模様のフィルムを積分球の前に置き、モジュールを焦点の中央付近の標準プレートの前に置き、距離値はステップ 2.1.1AF の基本補正によって決定されます。端面は標準プレートと平行に保たれ、標準プレートの回転、傾き、ねじれを回避し、撮影時に標準プレートが画像で満たされるようにします。
  2. センサーゲイン: 金属シールドおよび 2x1OCL センサーの場合は、再度設定して dgain を 1x に設定します。デュアル PD センサーの場合は、再度 2x に設定し、dgain を 1x に設定します。
  3. センサーのミラー/フリップ/OB/デッドピクセル除去の設定をオフにします。
  4. 露出: 標準プレート画面の中央にある 1/32w\*1/32h の ROI エリアの白ブロック g チャネルの平均値が 800LSB (raw10) および 200LSB (raw8) であり、デュアル pd G チャネルの平均値が 700LSB (raw10) または 175LSB (raw8) であることを確認して、DCC に影響を与える明るさ不足や露出オーバーを回避します。校正精度。金属シールド センサーの場合、シールドされていないピクセルが露出過剰にならないようにしてください。
  5. DCC_LENS_BEGINからDCC_LENS_ENDにモーターを移動し、DCC_LENS_INTERVALのサンプリング間隔でモータが安定した後に3つのRAW画像を撮影して、各ポジションの平均画像データを取得(例:) 実験中、コードは0から64まで8つの間隔で移動し、合計9ポジションが撮影され、27枚の画像が撮影されました。

<!-- Source EN PDF p.19, block 104 -->

3、境界を定める

<!-- Source EN PDF p.19, block 105 -->

セクション2.1で校正される各ポジションのゲインマップ、モータ位置パラメータ、平均画像データを、dccmapデータを取得し、dccmapのサイズを取得するには、pdaf_dccmap_calibration(...)に入力し、

<!-- Source EN PDF p.19, block 106 -->

<!-- Source EN PDF p.19, block 107 -->

サイズは dccmap _width\*dccmap _height \*2バイト(校正PD_OFFSETが選択されている場合、値サイズは2バイト同時に DCC_RSQ_THRESHOLDです。 リニアリティのしきい値に会わないブロックの数が特定の数よりも大きい場合は、キャリブレーションは失敗し、入力データが誤っているかどうかを確認する必要があります。キャリブレーション環境を調整し、再び撮影してください。

<!-- Source EN PDF p.19, block 108 -->

4、確認する

<!-- Source EN PDF p.19, block 109 -->

このステップの目的は、現在調整された dcmap が正しいことを検証することです。検証プロセスを次の図に示します。

<!-- Source EN PDF p.19, block 110 -->

![英語版のソースからの技術図、p.19](/assets/localized/figures/en/9741ec641a6f47018c06.webp)

*英語ソースの技術図、PDF p.19.*

<!-- Source EN PDF p.19, block 111 -->

1\。検証データ撮影時の照明環境はDCCmapのキャリブレーション環境と同じであり、撮影時に画像が基準板のパターンで埋め尽くされるよう、レンズ面は基準板と平行になっています。

<!-- Source EN PDF p.19, block 112 -->

. . カメラを3分間温めるようにし、モーターをイメージブラー位置DAC0に調節します。

![出典式、PDF p.19](/docs/rockchip-camera-otp-calibration/assets/en-p19-formula1.webp)

`DAC0 ∈ (DACinf + 0.2 * abs(DACinf - DACmacro), DACinf + 0.8 * abs(DACinf - DACmacro)]`

<!-- Source EN PDF p.20, block 113 -->

モータが安定化した後、3つの生画像がキャプチャされ、平均画像データが取得され、モータの現在の位置情報 DAC0、平均画像データ、およびキャリブレーションされたゲインマップとdccmapはpdaf_dccmap_vertification()機能に入力され、焦点ブラーでの画像の理想的な焦点位置 DAC1が計算されます。

<!-- Source EN PDF p.20, block 114 -->

3\. それからモーターをDAC1に動かし、tolerance_factor\*abs (DACinf-DACmacro)+Δ (例えばΔ=2)前にそしてDAC1の後で、tolerance_factorの許容範囲を点検する、および間違いの範囲は異なったタイプのセンサー(例えば5%、10%、20%)のために異なっています。

<!-- Source EN PDF p.20, block 115 -->

試験中1～5位置までの移動、5位置(tolerance_factor=10%、Δ=2)

<!-- Source EN PDF p.20, block 116 -->

4.

| インデックス | ポジション |
|---|---|
| 1 | DAC1-10% *abs (DACinf-DACmacro) -Δ |
| 2 | DAC1-10% *abs (DACinf-DACmacro) |
| 3 | DAC1 |
| 4 | DAC1+10% *abs (DACinf-DACmacro) |
| 5 | DAC1+10% *abs (DACinf-DACmacro) +Δ |

<!-- Source EN PDF p.20, block 118 -->

5 円 機能pdaf_calc_sharpness(...)に5つのグラフを渡して下さいイメージの中心区域の鋭さを計算して下さい DCC_PERCENT_ROI_W\* DCC_PERCENT_ROI_H (例えば30%\*30%)、およびピークがあるかどうか判断し、そうなら、確認は成功します; 確認が失敗したら、tolerance_factorおよびΔの範囲のズームレンズ(e.g. 2から 5)へのΔ、 5枚の画像を再取得し、ステップ4を繰り返します。 定義を計算するために、PDピクセルが少ないチャネルを選択するのが最善です。

<!-- Source EN PDF p.20, block 119 -->

![英語版のソースからの技術図、p.20](/assets/localized/figures/en/41f726579bebc14d6b65.webp)

*英語ソースの技術図、PDF p.20.*

<!-- Source EN PDF p.21, block 120 -->

## 3 校正スキーム {#3-calibration-scheme}

<!-- Source EN PDF p.21, block 121 -->

校正済みモジュールには、AWB (オート ホワイト バランス)、LSC (レンズ シェーディング補正)、PDAF (位相検出オートフォーカス) が含まれます。

<!-- Source EN PDF p.21, block 122 -->

### 3.1 AWBキャリブレーション {#31-awb-calibration}

<!-- Source EN PDF p.21, block 123 -->

【機能説明】

<!-- Source EN PDF p.21, block 124 -->

この関数は、生画像の ROI の R/G,B/G Gr/Gb を計算するために使用されます。

<!-- Source EN PDF p.21, block 125 -->

【機能プロトタイプ】

<!-- Source EN PDF p.21, block 126 -->

```text
bool awb_otp_Calibrate(uint16_t* RawAddr, int width, int height, int roiw,
                       int roih, int bits, int bayer, int blc_r, int blc_gr,
                       int blc_gb, int blc_b, uint16_t* R, uint16_t* Gr,
                       uint16_t*Gb, uint16_t* B, uint16_t* R_G, uint16_t* B_G,
                       uint16_t* Gr_Gb)
```

<!-- Source EN PDF p.21, block 127 -->

【情報入力】

<!-- Source EN PDF p.21, block 128 -->

| パラメータ名 | 説明 |
|---|---|
| RawAddr | 生産ラインの現在のモジュールによってキャプチャされた生の画像データ |
| 幅 | 生画像の幅は |
| 高さ | 生画像の高さ |
| ビット | ピクセルごとのビット数。 10bit=10 の |
| ロウ | ROI 領域の幅と画像の幅の比の逆数 |
| ロイ | ROI 領域の高さと画像の高さの比の逆数 |
| バイエル | 生画像のバイエルモード。 BGGR=0、GBRG=1、GRBG=2、RGGB=3 |
| blc_r | RチャンネルBLC |
| blc_gr | GrチャンネルBLC |
| blc_gb | GBチャンネルBLC |
| blc_b | BチャンネルBLC |

<!-- Source EN PDF p.21, block 129 -->

【出力情報】

<!-- Source EN PDF p.22, block 130 -->

| パラメータ名 | 説明 |
|---|---|
| R | ROI 領域の R チャネル平均 |
| グループ | ROI 領域 Gr チャネル平均 |
| GB | ROI 領域 Gb チャネル平均 |
| B | ROI 領域の B チャネル平均 |
| R_G | ROI領域におけるGbチャネルの平均値に対するRチャンネルの平均値の比率 *1024 |
| B_G | ROI領域におけるGbチャネルの平均値へのBチャネルの平均値の比率 *1024 |
| Gr_Gb | ROI領域におけるGbチャネルの平均値に対するGrチャネルの平均値の比率 *1024 |

<!-- Source EN PDF p.22, block 131 -->

【戻り値】

<!-- Source EN PDF p.22, block 132 -->

=0：パラメータが不正です

<!-- Source EN PDF p.22, block 133 -->

=1：キャリブレーションが成功しました

<!-- Source EN PDF p.22, block 134 -->

### 3.2 LSC 校正 {#32-lsc-calibration}

<!-- Source EN PDF p.22, block 135 -->

#### 3.2.1 LSC 校正 {#321-lsc-calibration}

<!-- Source EN PDF p.22, block 136 -->

【機能説明】

<!-- Source EN PDF p.22, block 137 -->

この関数は、生画像の各チャネルのゲインを計算するために使用されます。

<!-- Source EN PDF p.22, block 138 -->

【機能プロトタイプ】

<!-- Source EN PDF p.22, block 139 -->

```text
bool lsc_otp_Calibrate(int vig,uint16_t* RawAddr, int width, int height,
                       int bits, int bayer, int blc_r, int blc_gr,
                       int blc_gb, int blc_b, float ratio, uint16_t* lsc_otp)
```

<!-- Source EN PDF p.22, block 140 -->

【あなたの情報を入力してください】

<!-- Source EN PDF p.23, block 141 -->

| パラメータ名 | 説明 |
|---|---|
| ヴィグ | LSC 補正力、デフォルト vig=70 (%) |
| RawAddr | 生産ライン上の現在のモジュールによってキャプチャされた生の画像データ |
| 幅 | 生画像の幅 |
| 高さ | 生画像の高さ |
| ビット | ピクセルごとのビット数。 10bit=10 の |
| バイエル | 生画像のバイエルモード。 BGGR=0、GBRG=1、GRBG=2、RGGB=3 |
| blc_r | RチャンネルBLC |
| blc_gr | GrチャンネルBLC |
| blc_gb | GBチャンネルBLC |
| blc_b | BチャンネルBLC |
| 比率 | 周囲の伝播角度が対称的であるかどうかを測定する境界、推奨値比=1.5 |

<!-- Source EN PDF p.23, block 142 -->

【出力情報】

<!-- Source EN PDF p.23, block 143 -->

| パラメータ名 | 説明 |
|---|---|
| lsc_otp | LSCゲイン:● Rチャンネルゲイン(17 * 17)●Grチャンネルゲイン(17 * 17)●Gbチャンネルゲイン(17 * 17)●Bチャンネルゲイン(17 * 17) |

<!-- Source EN PDF p.23, block 144 -->

【戻り値】

<!-- Source EN PDF p.23, block 145 -->

=0：LSCキャリブレーションデータが異常でケラレも異常

<!-- Source EN PDF p.23, block 146 -->

=1：キャリブレーション成功

<!-- Source EN PDF p.23, block 147 -->

#### 3.2.2 LSC の検証 {#322-lsc-validation}

<!-- Source EN PDF p.23, block 148 -->

【機能説明】

<!-- Source EN PDF p.23, block 149 -->

この機能は、LSC キャリブレーションの結果を確認するために使用されます。

<!-- Source EN PDF p.23, block 150 -->

【機能プロトタイプ】

<!-- Source EN PDF p.24, block 151 -->

```text
bool lsc_otp_verify(uint16_t *RawAddr, int width, int height, int bits,
                    int bayer, int blc_r, int blc_gr, int blc_gb,
                    int blc_b, uint16_t *lsc_otp, int Ydiffer_down,
                    int Ydiffer_up, int ColorShading_down,
                    int ColorShading_up, float *fYdiffer,
                    float *fRGCorner,float *fBGCorner)
```

<!-- Source EN PDF p.24, block 152 -->

【あなたの情報を入力してください】

<!-- Source EN PDF p.24, block 153 -->

| パラメータの名前 | 説明 |
|---|---|
| RawAddr | 生産ライン上の現在のモジュールによってキャプチャされた生の画像データ |
| 幅 | 生画像の幅 |
| 高さ | 生画像の高さ |
| ビット | ピクセルごとのビット数。 10bit=10 の |
| バイエル | 生画像のバイエルモード。 BGGR=0、GBRG=1、GRBG=2、RGGB=3 |
| blc_r | RチャンネルBLC |
| blc_gr | GrチャンネルBLC |
| blc_gb | GBチャンネルBLC |
| blc_b | BチャンネルBLC |
| lsc_otp | lsc_otp出力はlsc_otp_Calibrateで計算されます |
| Ydiffer_down | 校正制御インジケーター YShading_Corner_Max - パーセンテージフォームで、YShading_Corner_Minの低限度 |
| Ydiffer_up | 校正制御インジケーター YShading_Corner_Max - パーセンテージフォームで、YShading_Corner_Minの上限 |
| ColorShading_down | 校正制御インジケーターの低限 &#124; (R/G_Corner)/(R/G_Center)-1&#124;、&#124;(B/G_Corner)/(B/G_Center)-1&#124;、パーセンテージフォームフォーム |
| ColorShading_up | 校正制御インジケーター&#124;(R/G_Corner)/(R/G_Center)-1&#124;、&#124;(B/G_Corner)/(B/G_Center)-1&#124;、パーセンテージフォームフォーム |

<!-- Source EN PDF p.24, block 154 -->

【出力情報】

<!-- Source EN PDF p.25, block 155 -->

| パラメータの名前 | 説明 |
|---|---|
| fYdiffer | YShading_Corner_Maxの値は- YShading_Corner_Min |
| fRGCorner | 各ブロックの値は、&#124;(R/G_Corner)/(R/G_Center)-1&#124;、5ブロックの合計 |
| fBGCorner | 各ブロックの値は、&#124;(B/G_Corner)/(B/G_Center)-1&#124;、合計5×5ブロック |

<!-- Source EN PDF p.25, block 156 -->

【戻り値】

<!-- Source EN PDF p.25, block 157 -->

=0：校正された管理指標が満たされていない場合、検証は失敗します

<!-- Source EN PDF p.25, block 158 -->

=1：検証成功

<!-- Source EN PDF p.26, block 159 -->

### 3.3 PDAF キャリブレーション {#33-pdaf-calibration}

<!-- Source EN PDF p.26, block 160 -->

#### 3.3.1 センサー構成の取得 {#331-get-sensor-config}

<!-- Source EN PDF p.26, block 161 -->

【機能説明】

<!-- Source EN PDF p.26, block 162 -->

sensor.iniファイルの設定と、sensor.iniファイルからPDセンサーに関する情報を入手します。

<!-- Source EN PDF p.26, block 163 -->

【コンテンツの設定】

<!-- Source EN PDF p.26, block 164 -->

[センサー構成]

<!-- Source EN PDF p.27, block 165 -->

| キーワード | 説明 |
|---|---|
| RAW_WIDTH | 生画像の幅 |
| RAW_HEIGHT | 生の画像の高さ |
| RAW_BITS | ピクセル値のビット幅 |
| RAW_BLACK_LEVEL | 黒レベル値 |
| RAW_BAYER_PATTERN | 生のイメージのベイヤパターン。 0:BGGR、1:GBRG、2:GRBG、3:RGGB |
| SENSOR_TYPE | 0:shieldPD または 1x2OCL 1: 地平線と垂直 (LR&TB) 2: 予約3:予約済み |
| PD_DUAL_MODE | 0:非デュアル 1:デュアルPD |
| PD_BINNING_TYPE | ビニングによるキャリブレーション PD 0:OFF 1:ON |
| MIPI_MIX_MODE | 0:data は、生データや pd のデータのみを含みます。1:data には、生データと pd の両方のデータが含まれているため、PD_DUAL_MODE=1 の場合のみ使用可能です。 |
| PD_OFFSET_X | PDブロックのxオフセット |
| PD_OFFSET_Y | PD ブロックの y オフセット |
| PD_PITCH_X | x PDブロックのピッチ |
| PD_PITCH_Y | PDブロックのyピッチ |
| PD_DENSITY_X | L/R PDピクセル1組のx間隔 |
| PD_DENSITY_Y | L/R PDピクセル1組のy間隔 |
| PD_BLOCK_NUM_X | x方向の総PDブロック数 |
| PD_BLOCK_NUM_Y | y方向の総PDブロック数 |
| CALB_S_LEVEL | 彩度レベル、デフォルトは 100 |
| CALB_S_CNT | 飽和カウント、デフォルトは 10 |
| PD_POS_L | 1つのPDブロック内のL PDピクセルの位置 |
| PD_POS_R | 1つのPDブロック内のR PDピクセルの位置 |

<!-- Source EN PDF p.27, block 166 -->

デュアルタイプ

<!-- Source EN PDF p.27, block 167 -->

[センサー構成]

<!-- Source EN PDF p.28, block 168 -->

| キーワード | 説明 |
|---|---|
| RAW_WIDTH | 生画像の幅 |
| RAW_HEIGHT | 生の画像の高さ |
| LR_WIDTH | PD画像の幅 |
| LR_HEIGHT | PD画像高さ |
| RAW_BITS | ピクセル値のビット幅 |
| RAW_BLACK_LEVEL | 黒レベル値 |
| RAW_BAYER_PATTERN | 生のイメージのベイヤパターン。 0:BGGR、1:GBRG、2:GRBG、3:RGGB |
| SENSOR_TYPE | 0:shieldPD または 1x2OCL 1: 地平線と垂直 (LR&TB) 2: 応答 3: 保存 |
| PD_DUAL_MODE | 0:非デュアル 1:デュアルPD |
| PD_BINNING_TYPE | ビニングによるキャリブレーション PD 0:OFF 1:ON |
| MIPI_MIX_MODE | 0:data は、生データや pd のデータのみを含みます。1:data には、生データと pd の両方のデータが含まれているため、PD_DUAL_MODE=1 の場合のみ使用可能です。 |
| PD_OFFSET_X | PDブロックのxオフセット |
| PD_OFFSET_Y | PD ブロックの y オフセット |
| PD_PITCH_X | x PDブロックのピッチ |
| PD_PITCH_Y | PDブロックのyピッチ |
| PD_DENSITY_X | L/R PDピクセル1組のx間隔 |
| PD_DENSITY_Y | L/R PDピクセル1組のy間隔 |
| PD_BLOCK_NUM_X | x方向の総PDブロック数 |
| PD_BLOCK_NUM_Y | y方向の総PDブロック数 |
| CALB_S_LEVEL | 彩度レベル、デフォルトは 100 |
| CALB_S_CNT | 飽和カウント、デフォルトは 10 |
| PD_POS_L | 1つのPDブロック内のL PDピクセルの位置 |
| PD_POS_R | 1つのPDブロック内のR PDピクセルの位置 |

<!-- Source EN PDF p.28, block 169 -->

[Gainmap_Calib]

<!-- Source EN PDF p.29, block 170 -->

| キーワード | 説明 |
|---|---|
| GAINMAP_BLKSZ_W | ゲインマップの 1 ブロックの幅 |
| GAINMAP_BLKSZ_H | ゲインマップの 1 ブロックの高さ |
| GAIN_CALIB_INPUT_MAX | 入力生画像レベル最大:920(raw10) |
| GAIN_CALIB_INPUT_MIN | 入力生画像レベル-最小:800(raw10) |
| GAIN_VERIFY_DIFF_MAX | L/R ゲイン差レベル後(5%*1024) |
| CROSS_VER | 他の画像を使用してゲインマップを確認する |

<!-- Source EN PDF p.29, block 171 -->

[DCCmap_Calib]

<!-- Source EN PDF p.29, block 172 -->

| キーワード | 説明 |
|---|---|
| DCCMAP_BLKSZ_W | dcmap の 1 ブロックの幅 |
| DCCMAP_BLKSZ_H | dcmap の 1 ブロックの高さ |
| DCC_CALIBRATE_MODE | DCC キャリブレーションのモード、デフォルトは 1 |
| DCC_LENS_BEGIN | コードのサンプリング開始位置 |
| DCC_LENS_END | コードのサンプリング終了位置 |
| DCC_LENS_INTERVAL | コードのサンプリング間隔 |
| DCC_RSQ_THRESHOLD | RSQ行列の閾値 |
| DCC_BORDER_RSQ_THRESHOLD | RSQ境界行列の閾値 |
| DCC_BAD_RSQ_NUM_RATIO | 不正な RSQ 行列の数の比率 |
| DCC_CALIB_INPUT_MAX | 入力生画像レベル最大:640(raw10)または160(raw8) |
| DCC_CALIB_INPUT_MIN | 入力生画像レベル - 最小:340(raw10)または85(raw8) |
| DCC_CALIB_PD_RANGE | ピクセル視差検索半径 |
| DCC_VERIFY_CAF_DIFF_MAX | DAC 範囲のしきい値 (%) |
| DCC_VERIFY_CAF_DIFF_DET | DAC 範囲のデルタ(DAC) |
| CALIB_TARGET_PEAK_OFFSET_LOG | fv ピーク情報を保存 PDAFFVLog.txt.1:ON,0:OFF |
| CALIB_TARGET_PEAK_OFFSET | fv ピーク基準の PD ターゲット オフセット デフォルト:0 |
| DCC_PERCENT_ROI_W | テスト画像のroi幅 |
| DCC_PERCENT_ROI_H | テスト画像のroi高さ |
| DCC_SHARPNESS_MODE | 計算シャープネスのモード、デフォルトは 1 |
| DCC_SHARPNESS_CHL | カルクの鋭さ、0:origin の未加工;1:red、2:green(デフォルト)、3:blue,4:demosaic |

<!-- Source EN PDF p.30, block 173 -->

[オプションのパラメータ]

<!-- Source EN PDF p.30, block 174 -->

| キーワード | 説明 |
|---|---|
| QUALITY_VERIFY_ENABLE | ゲインマップキャリブレーションの品質テストを有効にする |
| QUALTI_LRDiff_L_MIN | L/R 差基準(ブロック1,2,3) |
| QUALTI_LRDiff_L_MAX | L/R 差基準(ブロック1,2,3) |
| QUALTI_LRDiff_C_MIN | L/R 差基準(ブロック4,5,6) |
| QUALTI_LRDiff_C_MAX | L/R 差基準(ブロック4,5,6) |
| QUALTI_LRDiff_R_MIN | L/R 差基準(ブロック7,8,9) |
| QUALTI_LRDiff_R_MAX | L/R 差基準(ブロック7,8,9) |
| QUALITY_SENSITIVITY_MIN | 感度基準 |

<!-- Source EN PDF p.30, block 175 -->

【例】

<!-- Source EN PDF p.30, block 176 -->

以下図のように、IMX258 pdピクセル分布を例にとります。

<!-- Source EN PDF p.30, block 177 -->

![英語版のソースからの技術図、p.30](/docs/rockchip-camera-otp-calibration/assets/en-p30-figure1.webp)

*英語ソースの技術図、PDF p.30.*

<!-- Source EN PDF p.30, block 178 -->

図の情報は、sensor.iniファイルの内容を以下に示すようにします。

<!-- Source EN PDF p.30, block 179 -->

```text
[sensor config]
RAW_WIDTH =4208
RAW_HEIGHT =3120
RAW_BITS =12
RAW_BLACK_LEVEL =64
RAW_BAYER_PATTERN =0
SENSOR_TYPE=0
PD_DUAL_MODE=0
PD_BINNING_TYPE=0
PD_OFFSET_X =24
PD_OFFSET_Y =24
PD_PITCH_X =32
PD_PITCH_Y =32
PD_DENSITY_X =16
PD_DENSITY_Y =16
PD_BLOCK_NUM_X =130
PD_BLOCK_NUM_Y =96
CALB_S_LEVEL=1000
CALB_S_CNT=10
PD_POS_L=
[26 29]
[42 29]
[33 48]
[49 48]; #end with a ";"
PD_POS_R=
[25 32]
[41 32]
[34 45]
[50 45]; #end with a ";"
[Gainmap_Calib]
GAINMAP_BLKSZ_W=16
GAINMAP_BLKSZ_H=16
GAIN_CALIB_INPUT_MAX=920
GAIN_CALIB_INPUT_MIN=800
GAIN_VERIFY_DIFF_MAX=5
CROSS_VER=1
[DCCmap_Calib]
DCCMAP_BLKSZ_W=32
DCCMAP_BLKSZ_H=32
DCC_CALIBRATE_MODE=1
DCC_LENS_BEGIN=0
DCC_LENS_END=64
DCC_LENS_INTERVAL=8
DCC_RSQ_THRESHOLD=0.985
DCC_BORDER_RSQ_THRESHOLD=0.97
DCC_BAD_RSQ_NUM_RATIO=0.05
DCC_CALIB_INPUT_MAX=640
DCC_CALIB_INPUT_MIN=340
DCC_VERIFY_CAF_DIFF_MAX=10
DCC_VERIFY_CAF_DIFF_DET=2
CALIB_TARGET_PEAK_OFFSET_LOG=0
CALIB_TARGET_PEAK_OFFSET=0
DCC_PERCENT_ROI_W=0.4
DCC_PERCENT_ROI_H=0.4
DCC_SHARPNESS_MODE=1
DCC_SHARPNESS_CHL=1
[optional params]
QUALITY_VERIFY_ENABLE=1
QUALTI_LRDiff_L_MIN=0.4
QUALTI_LRDiff_L_MAX=2.5
QUALTI_LRDiff_C_MIN=0.55
QUALTI_LRDiff_C_MAX=1.8
QUALTI_LRDiff_R_MIN=0.4
QUALTI_LRDiff_R_MAX=2.5
QUALITY_SENSITIVITY_MIN=0.45
```

<!-- Source EN PDF p.32, block 183 -->

【機能プロトタイプ】

<!-- Source EN PDF p.32, block 184 -->

```text
bool pdaf_initial(char* filename, sensor_cfg* psensor_cfg)
```

<!-- Source EN PDF p.32, block 185 -->

【出力情報】

<!-- Source EN PDF p.32, block 186 -->

| パラメータ名 | 説明 |
|---|---|
| ファイル名 | sensor.iniファイルのフルパス |

<!-- Source EN PDF p.32, block 187 -->

【出力情報】

<!-- Source EN PDF p.32, block 188 -->

| パラメータ名 | 説明 |
|---|---|
| psensor_cfg | sensor.iniファイルの内容を保存する構造のポインタ |

<!-- Source EN PDF p.32, block 189 -->

【戻り値】

<!-- Source EN PDF p.32, block 190 -->

=0:sensor.iniを取得する失敗

<!-- Source EN PDF p.32, block 191 -->

=1:首尾よくsensor.iniを得て下さい

<!-- Source EN PDF p.32, block 192 -->

#### 3.3.2 ゲインマップの校正 {#332-gain-map-calibration}

<!-- Source EN PDF p.32, block 193 -->

【機能説明】

<!-- Source EN PDF p.32, block 194 -->

この関数は、PDAF ゲイン マップのインデックス作成に使用されます。

<!-- Source EN PDF p.32, block 195 -->

【機能プロトタイプ】

<!-- Source EN PDF p.32, block 196 -->

```text
bool pdaf_gainmap_calibration(uint16_t *RawAddr, sensor_cfg* psensor_cfg,
                              uint16_t *gainmap_lut,int* gainmap_width,
                              int* gainmap_height)
```

<!-- Source EN PDF p.32, block 197 -->

【出力情報】

<!-- Source EN PDF p.32, block 198 -->

| パラメータ名 | 説明 |
|---|---|
| RawAddr | 生産ライン上の現在のモジュールによってキャプチャされた生の画像データ |
| psensor_cfg | sensor.iniファイルの内容を保存する構造のポインタ |

<!-- Source EN PDF p.32, block 199 -->

【出力情報】

<!-- Source EN PDF p.33, block 200 -->

| パラメータ名 | 説明 |
|---|---|
| gainmap_lut | 校正されたゲインマップ |
| gainmap_width | インデックス付きゲインマップの幅 |
| gainmap_height | キャリブレーションで得られたゲインマップの最高値 |

<!-- Source EN PDF p.33, block 201 -->

【戻り値】

<!-- Source EN PDF p.33, block 202 -->

=0：パラメータが不正です

<!-- Source EN PDF p.33, block 203 -->

=1：キャリブレーション成功

<!-- Source EN PDF p.33, block 204 -->

#### 3.3.3 ゲインマップの検証 {#333-gain-map-validation}

<!-- Source EN PDF p.33, block 205 -->

【機能説明】

<!-- Source EN PDF p.33, block 206 -->

この機能は、校正されたゲイン マップが要件を満たしているかどうかを検証するために使用されます。

<!-- Source EN PDF p.33, block 207 -->

【機能プロトタイプ】

<!-- Source EN PDF p.33, block 208 -->

```text
bool pdaf_gainmap_vertification(uint16_t *RawAddr, sensor_cfg* psensor_cfg,
                                uint16_t *gainmap_lut)
```

<!-- Source EN PDF p.33, block 209 -->

【出力情報】

<!-- Source EN PDF p.33, block 210 -->

| パラメータ名 | 説明 |
|---|---|
| RawAddr | 生産ライン上の現在のモジュールによってキャプチャされた生の画像データ |
| psensor_cfg | sensor.iniファイルの内容を保存する構造のポインタ |
| gainmap_lut | pdaf_gainmap_calibration指数で得られるゲインマップ |

<!-- Source EN PDF p.33, block 211 -->

【戻り値】

<!-- Source EN PDF p.33, block 212 -->

=0：検証に失敗し、検証に使用したゲインマップが要件を満たしていません。

<!-- Source EN PDF p.33, block 213 -->

=1：検証成功

<!-- Source EN PDF p.33, block 214 -->

#### 3.3.4 DCC マップのキャリブレーション {#334-dcc-map-calibration}

<!-- Source EN PDF p.33, block 215 -->

【機能説明】

<!-- Source EN PDF p.33, block 216 -->

この機能は PDAF DCC MAP のキャリブレーションに使用されます。

<!-- Source EN PDF p.33, block 217 -->

【機能プロトタイプ】

<!-- Source EN PDF p.33, block 218 -->

```text
bool pdaf_dccmap_calibration(uint16_t *RawAddrAll , sensor_cfg* psensor_cfg,
                             uint16_t *gainmap_lut, uint16_t *dccmap_lut,
                             int* dccmap_width,int* dccmap_height,
                             uint8_t* dccSign,wchar_t*pd_offset)
```

<!-- Source EN PDF p.34, block 219 -->

【出力情報】

<!-- Source EN PDF p.34, block 220 -->

| パラメータ名 | 説明 |
|---|---|
| RawAddrAll | 各モーター位置でキャプチャされた画像データの平均シーケンス |
| psensor_cfg | sensor.iniファイルの内容を保存する構造のポインタ |
| gainmap_lut | pdaf_gainmap_calibration指数で得られるゲインマップ |

<!-- Source EN PDF p.34, block 221 -->

【出力情報】

<!-- Source EN PDF p.34, block 222 -->

| パラメータ名 | 説明 |
|---|---|
| dccmap_lut | 結果として得られる DCC MAP |
| dccmap_width | インデックス付き DCC マップの幅 |
| dccmap_height | インデックス付き DCC MAP の高さ |
| dccSign | 結果として得られる DCC MAP の方向を調整します。 |
| pd_offset | 校正から得られるpd_offset |

<!-- Source EN PDF p.34, block 223 -->

【戻り値】

<!-- Source EN PDF p.34, block 224 -->

=0：キャリブレーション失敗

<!-- Source EN PDF p.34, block 225 -->

=1：キャリブレーション成功

<!-- Source EN PDF p.34, block 226 -->

#### 3.3.5 DCC マップの検証 {#335-dcc-map-verification}

<!-- Source EN PDF p.34, block 227 -->

校正されたdccマップが2つの機能インタフェースpdaf_dccmap_vertification()とpdaf_calc_sharpness()を含む要件を満たしているかどうかを検証するために使用される。

<!-- Source EN PDF p.34, block 228 -->

【機能説明】

<!-- Source EN PDF p.34, block 229 -->

目盛り付きdccマップを使用して、ブラード画像の理想的な焦点クリア位置DAC1を取得します。

<!-- Source EN PDF p.34, block 230 -->

【関数プロトタイプ】

<!-- Source EN PDF p.34, block 231 -->

```text
uint16_t pdaf_dccmap_vertification(uint16_t *RawAddr, sensor_cfg* psensor_cfg,
                                   int cur_pos_id, uint16_t *gainmap_lut,
                                   uint16_t *dccmap_lut, uint8_t dccSign, wchar_t
*pd_offset)
```

<!-- Source EN PDF p.34, block 232 -->

【出力情報】

<!-- Source EN PDF p.35, block 233 -->

| パラメータ名 | 説明 |
|---|---|
| RawAddr | 撮影されたぼやけた画像の平均画像データ |
| psensor_cfg | sensor.iniファイルの内容を保存する構造ポインタ |
| cur_pos_id | 現在のモーター位置を撮影したぼやけた画像 |
| gainmap_lut | pdaf_gainmap_calibration による地図の校正 |
| dccmap_lut | dcc マップ pdaf_dccmap_calibration で校正 |
| dccSign | dccSignはpdaf_dccmap_calibrationによって校正しました |
| pd_offset | pdaf_dccmap_calibrationの口径測定によって得られるpd_offset |

<!-- Source EN PDF p.35, block 234 -->

【戻り値】

<!-- Source EN PDF p.35, block 235 -->

毛穴があいたイメージが焦点で理想的であるときモーター位置DAC1。

<!-- Source EN PDF p.35, block 236 -->

【機能説明】

<!-- Source EN PDF p.35, block 237 -->

DAC1 の前後の DCC_VERIFY_CAF_DIFF_MAX\*abs (DACinf-DACmacro)+DCC_VERIFY_CAF_DIFF_DET 内の画像中央領域のシャープネスを計算し、ピークがあるかどうかを判断します。

<!-- Source EN PDF p.35, block 238 -->

【関数プロトタイプ】

<!-- Source EN PDF p.35, block 239 -->

```text
bool pdaf_calc_sharpness(uint16_t *RawAddrAll, int img_num, sensor_cfg*
psensor_cfg)
```

<!-- Source EN PDF p.35, block 240 -->

【出力情報】

<!-- Source EN PDF p.35, block 241 -->

| パラメータ名 | 説明 |
|---|---|
| RawAddrAll | 平均画像データシーケンス内の valid_toerance ※前・後・前後のabs(DACinf-DACmacro)+2 DAC1 |
| img_num | RawAddrAll に含まれる画像の数 |
| psensor_cfg | sensor.iniファイルの内容を保存する構造ポインタ |

<!-- Source EN PDF p.35, block 242 -->

【戻り値】

<!-- Source EN PDF p.35, block 243 -->

=0：シャープネスピークが見つからず検証失敗

<!-- Source EN PDF p.35, block 244 -->

=1：検証成功

<!-- Source EN PDF p.36, block 245 -->

## 4 付録 {#4-appendix}

<!-- Source EN PDF p.36, block 246 -->

### 4.1 OTPアプリケーションのサンプルコード {#41-otp-application-sample-code}

<!-- Source EN PDF p.36, block 247 -->

```text
#include <iostream>
#include "RKOTPDLL.h"
#include <stdlib.h>
int main()
{
    int ret = 0;
    #LSC AWB Otp Calibration
    ret =lsc_awbtest();
    #Pdaf Otp Calibration
    uint16_t gainmap[30*30 * 2];
    uint16_t dccmap[20 * 20 * 2];
    uint16_t code = 0;
    int gainmap_width = 0;
    int gainmap_height = 0;
    int dccmap_width = 0;
    int dccmap_height = 0;
    uint8_t dcc_Sign = 0;
    wchar_t pd_offset=0xffff;
    int curpos = 864;
    sensor_cfg sensor_param;
    if (pdaf_initial("D:\\testdll\\testdll\\sensor_ov16A10.ini", &sensor_param))
    {
        if (gainmaptest(&sensor_param, gainmap,&gainmap_width,&gainmap_height))
        {
        if (dccmaptest(&sensor_param, gainmap, dccmap, curpos, &code,
&dccmap_width, &dccmap_height, &dcc_Sign,&pd_offset))
            {
                ret = dcc_calc_sharpness(&sensor_param);
            }
        }
    }
}
bool lsc_awbtest()
{
    int vig=70;
    int height = 1944;
    int width = 2592;
    int bits =10;#10bit
    int bayer =0;#BGGR
    int roiw =5;#1/5 width
    int roih =5;#1/5 height
    int blc[4]={ 64, 64, 64, 64};
    uint16_t lsctable[17*17*4];
    uint16_t awb[3];
    uint16_t Rave =0;
    uint16_t Grave =0;
    uint16_t Gbave =0;
    uint16_t Bave =0;
    int Ydiffer_down =0;#%
    int Ydiffer_up =5;#%
    int ColorShading_down =0;#%
    int ColorShading_up =5;#%
    float Ydiffer = 0;
    float RGconer[25];
    float BGconer[25];
    bool ret =0;
    uint16_t *Rawdata = NULL;
    Rawdata = (uint16_t*)malloc(width * height * 2);
    memset(Rawdata, 0, sizeof(uint16_t)* width * height);
    FILE *fp = NULL;
    fp = fopen("input.raw", "rb");
    if (fp == NULL)
    {
        return false;
    }
    fread(Rawdata, 1, height * width * 2, fp);
    fclose(fp);
    ret =lsc_otp_Calibrate(vig,Rawdata, width, height, bits, bayer, blc[0],
blc[1],blc[2], blc[3],lsctable);
    ret = awb_otp_Calibrate(Rawdata, width, height,roiw,roih, bits, bayer,
blc[0], blc[1],blc[2], blc[3],&Rave,&Grave,&Gbave,&Bave, &awb[0], &awb[1],
&awb[2]);
    ret = lsc_otp_verify(Rawdata, width, height, bits, bayer, blc[0], blc[1],
blc[2], blc[3], lsctable, Ydiffer_down, Ydiffer_up, ColorShading_down,
ColorShading_up, &Ydiffer, RGconer, BGconer);
    if(!ret)
    {
        return false; #The calibrated data does not meet the control standards and the verification fails.
    }
    if(Rawdata!=NULL)
    {
        free (Rawdata);
        Rawdata =NULL;
    }
    return ret;
}
int gainmaptest(sensor_cfg* psensor_cfg, uint16_t *gainmap_lut,int *
gainmap_width, int *gainmap_height)
{
    int ret = 0;
    int height = psensor_cfg->height;
    int width = psensor_cfg->width;
    uint16_t maxval = (1 << psensor_cfg->bits) - 1;
    int gainmapfilenum = 3;
    int over_exp_cnt = 0;
    if (psensor_cfg->pd_dual_mode && psensor_cfg->mipi_mix_mode)
    {
        height = psensor_cfg->height + (psensor_cfg->sensor_type+1)*psensor_cfg->pd_height;
    }
    uint16_t *ave_pixelbuf = NULL;
    ave_pixelbuf = (uint16_t*)malloc(width * height * 2);
    memset(ave_pixelbuf, 0, sizeof(uint16_t)* width * height);
    uint16_t *sum_pixelbuf = NULL;
    sum_pixelbuf = (uint16_t*)malloc(width * height * 2);
    memset(sum_pixelbuf, 0, sizeof(uint16_t)* width * height);
    uint16_t *pixelbuf = NULL;
    pixelbuf = (uint16_t*)malloc(width * height * 2);
    memset(pixelbuf, 0, sizeof(uint16_t)* width * height);
    FILE *fp = NULL;
    char prename[20] = "gainRAW";
    char endname[5] = ".raw";
    for (int i = 0; i < gainmapfilenum; i++)
    {
        char temp[20];
        char id[5];
        int idint = i + 1;
        strcpy(temp, prename);
        _itoa_s(idint, id, 10);
        strcat(temp, id);
        strcat(temp, endname);
        fp = fopen(temp, "rb");
        if (fp == NULL)
        {
            return false;
        }
        fread(pixelbuf, 1, height * width * 2, fp);
        fclose(fp);
        for (int j = 0; j < height; j++)
        {
            for (int i = 0; i < width; i++)
            {
                uint32_t tempbuf = *(pixelbuf + j*width + i);
                *(sum_pixelbuf + j*width + i) = tempbuf + *(sum_pixelbuf +
j*width + i);
                if (tempbuf >= maxval)
                    over_exp_cnt++;
            }
        }
    }
    for (int j = 0; j < height; j++)
    {
        for (int i = 0; i < width; i++)
        {
            *(ave_pixelbuf + j*width + i) = *(sum_pixelbuf + j*width + i) /
gainmapfilenum;
        }
    }
    ret = pdaf_gainmap_calibration(ave_pixelbuf, psensor_cfg, gainmap_lut,
gainmap_width,gainmap_height);
    ret = pdaf_gainmap_vertification(ave_pixelbuf, psensor_cfg, gainmap_lut);
    if(ret == -1)
        printf("gainmap image OVER exposure!!!");
    if (ave_pixelbuf!=NULL)
    {
        free(ave_pixelbuf);
        ave_pixelbuf = NULL;
    }
    if (pixelbuf != NULL)
    {
        free(pixelbuf);
        pixelbuf = NULL;
    }
    if (sum_pixelbuf != NULL)
    {
        free(sum_pixelbuf);
        sum_pixelbuf = NULL;
    }
    return ret;
}
bool dccmaptest(sensor_cfg* psensor_cfg, uint16_t *gainmap_lut, uint16_t
*dccmap_lut, int curpos , uint16_t *code, int *dccmap_width, int *dccmap_height,
uint8_t *dcc_Sign,wchar_t *pdaf_offset)
{
    int ret = 0;
    int lens_begin = 0;
    int lens_end = 64;
    int lens_interval = 8;
    int height = psensor_cfg->height;
    int width = psensor_cfg->width;
    int lensnum = (lens_end - lens_begin) / lens_interval + 1;
    if (psensor_cfg->pd_dual_mode && psensor_cfg->mipi_mix_mode)
    {
        height = psensor_cfg->height + (psensor_cfg->sensor_type +
1)*psensor_cfg->pd_height;
    }
    uint16_t *ave_pixelbuf = NULL;
    ave_pixelbuf = (uint16_t*)malloc(width * height * 2);
    memset(ave_pixelbuf, 0, sizeof(uint16_t)* width * height);
    uint16_t *Rawdata = NULL;
    Rawdata = (uint16_t*)malloc(width * height * 2 * lensnum);
    memset(Rawdata, 0, sizeof(uint16_t)* width * height* lensnum);
    uint16_t *pixelbuf= NULL;
    pixelbuf = (uint16_t*)malloc(width * height * 2);
    memset(pixelbuf, 0, sizeof(uint16_t)* width * height);
    FILE *fp = NULL;
    char prename[20] = "dccRAW";
    char endname[5] = ".raw";
    for (int a = 0;a <lensnum;a++)
    {
        char temp[20];
        char id[5] ;
        int id1 = a + 1;
        strcpy(temp,prename);
        _itoa_s(id1, id, 10);
        strcat(temp, id);
        for (int b = 0; b < 3;b++)
        {
            char name[20];
            strcpy(name, temp);
            int id2 = b + 1;
            _itoa_s(id2, id, 10);
            strcat(name, id);
            strcat(name, endname);
            fp = fopen(name, "rb");
            if (fp == NULL)
            {
                return false;
            }
            fread(pixelbuf, 1, height * width * 2, fp);
            fclose(fp);
            for (int j = 0; j < height; j++)
            {
                for (int i = 0; i < width; i++)
                {
                    uint16_t tempbuf = *(ave_pixelbuf + j*width + i);
                    *(ave_pixelbuf + j*width + i) = tempbuf + *(pixelbuf +
j*width + i) / 3;
                }
            }
        }
        memcpy(Rawdata + a*height * width, ave_pixelbuf, sizeof(uint16_t)*height
* width);
        memset(ave_pixelbuf, 0, sizeof(uint16_t)* width * height);
    }
    ret = pdaf_dccmap_calibration(Rawdata, psensor_cfg, gainmap_lut, dccmap_lut,
dccmap_width, dccmap_height, dcc_Sign,pd_offset);
    memset(pixelbuf, 0, sizeof(uint16_t)* width * height);
    memset(ave_pixelbuf, 0, sizeof(uint16_t)* width * height);
    char prename1[20] = "image";
    for (int i = 0; i < 3; i++)
    {
        char temp[20];
        char id[5];
        int idint = i + 1;
        strcpy(temp, prename1);
        _itoa_s(idint, id, 10);
        strcat(temp, id);
        strcat(temp, endname);
        fp = fopen(temp, "rb");
        if (fp == NULL)
        {
            return false;
        }
        fread(pixelbuf, 1, height * width * 2, fp);
        fclose(fp);
        for (int j = 0; j < height; j++)
        {
            for (int i = 0; i < width; i++)
            {
                uint16_t tempbuf = *(ave_pixelbuf + j*width + i);
                *(ave_pixelbuf + j*width + i) = tempbuf + *(pixelbuf + j*width +
i) / 3;
            }
        }
    }
        *code = pdaf_dccmap_vertification(ave_pixelbuf, psensor_cfg, curpos,
gainmap_lut, dccmap_lut, *dcc_Sign,pd_offset);
    if (ave_pixelbuf != NULL)
    {
        free(ave_pixelbuf);
        ave_pixelbuf = NULL;
    }
    if (pixelbuf != NULL)
    {
        free(pixelbuf);
        pixelbuf = NULL;
    }
    if (Rawdata != NULL)
    {
        free(Rawdata);
        Rawdata = NULL;
    }
    return ret;
}
bool dcc_calc_sharpness(sensor_cfg* psensor_cfg)
{
    int height = psensor_cfg->height;
    int width = psensor_cfg->width;
    int imgnum = 5;
    if (psensor_cfg->pd_dual_mode && psensor_cfg->mipi_mix_mode)
    {
        height = psensor_cfg->height + (psensor_cfg->sensor_type +
1)*psensor_cfg->pd_height;
    }
    uint16_t *Rawdata = NULL;
    Rawdata = (uint16_t*)malloc(width * height * 2 * imgnum);
    memset(Rawdata, 0, sizeof(uint16_t)* width * height* imgnum);
    uint16_t *pixelbuf = NULL;
    pixelbuf = (uint16_t*)malloc(width * height * 2);
    memset(pixelbuf, 0, sizeof(uint16_t)* width * height);
    FILE *fp = NULL;
    char prename[20] = "calimage";
    char endname[5] = ".raw";
    for (int i = 0; i < imgnum; i++)
    {
        char temp[20];
        char id[5];
        int idint = i + 1;
        strcpy(temp, prename);
        _itoa_s(idint, id, 10);
        strcat(temp, id);
        strcat(temp, endname);
        fp = fopen(temp, "rb");
        if (fp == NULL)
        {
            return false;
        }
        fread(pixelbuf, 1, height * width * 2, fp);
        fclose(fp);
        memcpy(Rawdata + i*height * width, pixelbuf, sizeof(uint16_t)*height *
width);
    }
    bool ret=pdaf_calc_sharpness(Rawdata, imgnum, psensor_cfg);
    if (pixelbuf != NULL)
    {
        free(pixelbuf);
        pixelbuf = NULL;
    }
    if (Rawdata != NULL)
    {
        free(Rawdata);
        Rawdata = NULL;
    }
    return ret;
}
```

<!-- Source EN PDF p.43, block 259 -->

### 4.2 パッケージ化されたデータ形式の書き込み {#42-burning-packaged-data-format}

<!-- Source EN PDF p.43, block 260 -->

次の表に示すように、ユーザーは必要に応じて指定された特定のブロックを書き込むことができます (ブロックの ID は変更できないことに注意してください)。必要なブロックの書き込みが完了した後で、書き込む必要がある 0xff が完成します。

<!-- Source EN PDF p.43, block 261 -->

| 長さ(バイト) | データ項目 | 備考 |
|---|---|---|
| 8 | マーク | ROCKCHIP |
| 1 | ID | ID=0、センサー情報 |
| 4 | サイズ | ブロックデータサイズ |
|  | ブロックデータ |  |
| 1 | ID | ID=1、AWBキャリブレーション |
| 4 | サイズ | ブロックデータサイズ |
|  | ブロックデータ |  |
| 1 | ID | ID=2、LSCキャリブレーション |
| 4 | サイズ | ブロックデータサイズ |
|  | ブロックデータ |  |
| 1 | ID | ID=3、PDAF キャリブレーション |
| 4 | サイズ | ブロックデータサイズ |
|  | ブロックデータ |  |
| 1 | ID | ID=4、AFコード |
| 4 | サイズ | ブロックデータのサイズ |
|  | ブロックデータ |  |
| 1 | ID | ID=5、QSC |
| 4 | サイズ | ブロックデータサイズ |
|  | ブロックデータ |  |
| ... | ... | ... |
| 1 | 0xFF | 終了標識 |

<!-- Source EN PDF p.43, block 262 -->

ブロックの具体的な内容は以下の通りです。マルチバイトデータはビッグエンディアンモードで統一されます。上位バイトは下位アドレスに格納され、下位バイトは上位アドレスに格納されます。

<!-- Source EN PDF p.44, block 263 -->

| オフセットアドレス | 長さ(バイト) | データ項目 | 備考 |
|---|---|---|---|
| 0x0000 | 8 | マーク | ROCKCHIP |
| 0x0008 | 1 | ID | ID=0、センサー情報 |
| 0x0009 | 4 | サイズ | サイズ=35 |
| 0x000D | 2 | バージョン | センサー情報バージョン： v1.0.8=0x0108 |
| 0x000F | 1 | サプライヤーID | ユーザー指定 |
| 0x0010 | 1 | 日付：年 | たとえば、2021 年の場合は 21 と書きます。 |
| 0x0011 | 1 | 日付：月 | たとえば、7 月の場合は 7 と書きます。 |
| 0x0012 | 1 | 日付：当日 | たとえば、12日の場合は12と書きます。 |
| 0x0013 | 1 | センサーID | ユーザー指定 |
| 0x0014 | 1 | レンズID | ユーザー指定 |
| 0x0015 | 1 | VCM ID | ユーザー指定 |
| 0x0016 | 1 | ドライバーID | ユーザー指定 |
| 0x0017 | 4 | モジュールID | ユーザー指定 |
| 0x001B | 1 | ミラー/フリップ | Bit[7:4]:ミラービット[3:0]:フリップオン:1、オフ:0 |
| 0x001C | 1 | 全幅H | 全角上位バイト |
| 0x001D | 1 | 全幅L | 全角下位バイト |
| 0x001E | 1 | フルハイトH | フルハイト上位バイト |
| 0x001F | 1 | フルハイトL | フルハイト下位バイト |
| 0x0020 | 15 | 予約済み | 予約済み=0xff |
| 0x002F | 1 | チェックサム | センサー情報チェックサム(0x0009~0x002E) % 255+1 |

<!-- Source EN PDF p.45, block 264 -->

| オフセットアドレス | 長さ(バイト) | データ項目 | 備考 |
|---|---|---|---|
| 0x0000 | 1 | ID | ID=1、AWBキャリブレーション |
| 0x0001 | 4 | サイズ | サイズ=43 |
| 0x0005 | 2 | バージョン | AWBバージョン： v1.0.9=0x0109 |
| 0x0007 | 1 | R/G_H | 現在のR/G値 上位バイト |
| 0x0008 | 1 | R/G_L | 現在のR/G値 下位バイト |
| 0x0009 | 1 | B/G_H | 現在のB/G値 上位バイト |
| 0x000A | 1 | B/G_L | 現在のB/G値 下位バイト |
| 0x000B | 1 | グラ/Gb_H | 現在の Gr/Gb 値 上位バイト |
| 0x000C | 1 | グラ/Gb_L | 現在の Gr/Gb 値 下位バイト |
| 0x000D | 1 | R/G_H | ゴールデン R/G 値上位バイト |
| 0x000E | 1 | R/G_L | ゴールデン R/G 値 下位バイト |
| 0x000F | 1 | B/G_H | ゴールデン B/G 値の上位バイト |
| 0x0010 | 1 | B/G_L | ゴールデン B/G 値 下位バイト |
| 0x0011 | 1 | グラ/Gb_H | ゴールデン Gr/Gb 値の上位バイト |
| 0x0012 | 1 | グラ/Gb_L | ゴールデン Gr/Gb 値下位バイト |
| 0x0013 | 28 | 予約済み | 予約済み=0xff |
| 0x002F | 1 | チェックサム | AWB の口径測定のチェックサム(0x0001~0x002E) % 255+1 |

<!-- Source EN PDF p.45, block 265 -->

| オフセットアドレス | 長さ(バイト) | データ項目 | 備考 |
|---|---|---|---|
| 0x0000 | 1 | ID | ID=2、LSCキャリブレーション |
| 0x0001 | 4 | サイズ | サイズ=2347 |
| 0x0005 | 2 | バージョン | LSCバージョン： v1.0.b=0x010b |
| 0x0007 | 2312 | LSC のキャリブレーション データ | 17x17x4matrixは1024、解凍された、大きい内エンドウアンに固定しました、貯えられたチャネルの発注はR、Gr、Gb、Bです |
| 0x090F | 32 | 予約済み | 予約済み=0xff |
| 0x092F | 1 | チェックサム | LSCの口径測定の想定外形(0x0001~0x092E) % 255+1 |

<!-- Source EN PDF p.46, block 266 -->

| オフセットアドレス | 長さ(バイト) | データ項目 | 備考 |
|---|---|---|---|
| 0x0000 | 1 | ID | ID=3、PDAF キャリブレーション |
| 0x0001 | 4 | サイズ | サイズ=2603 |
| 0x0005 | 2 | バージョン | PDAFバージョン： v1.1.12=0x011c |
| 0x0007 | 1 | Gainmap_width | ゲインマップのサイズ、pdaf_gainmap_calibration() から取得して下さい |
| 0x0008 | 1 | Gainmap_height | ゲインマップのサイズ、pdaf_gainmap_calibration() から取得して下さい |
| 0x0009 | 2048 | ゲインマップ | 実際のサイズ= Gainmap_width* Gainmap_height*2の大きい内エンドアン、デフォルト値: 0xff |
| 0x0809 | 1 | チェックサム | ゲインマップチェックサム(0x0007~0x00808) % 255+1 |
| 0x080A | 1 | モード値 | DCC マップ フィットモード (このバージョンのデフォルトは 1) で、pd ini 設定で DCC_CALIBRATE_MODE と一致します。 |
| 0x080B | 1 | 方向方向: | dccSign、pdaf_dccmap_calibration()0からget:負1:正 |
| 0x080C | 1 | DCCmap_width | DCCmap のサイズ、pdaf_dccmap_calibration () から得て下さい |
| 0x080D | 1 | DCCmap_height | DCCmap のサイズ、pdaf_dccmap_calibration () から得て下さい |
| 0x080E | 512 | Dccmapの特長 | 実際のサイズ= DCCmap_width* DCCmap_height*2の大きい内エンドアン、デフォルト値: 0xff |
| 0x0A0E | 1 | チェックサム | DCCmap チェックサム (0x080A~0x0A0D) % 255+1 |
| 0x0A0F | 2 | pd_offset | flag(1)sign(1)reserve(2)integer(4)8fix_decimals(8)、flag=0:calib サイン=1:positive |
| 0x0A11 | 30 | 予約済み | 予約済み=0xff |
| 0x0A2F | 1 | チェックサム | PDAF の口径測定のチェックサム(0x0001~0x0A2E) % 255+1 |

<!-- Source EN PDF p.47, block 267 -->

| オフセットアドレス | 長さ(バイト) | データ項目 | 備考 |
|---|---|---|---|
| 0x0000 | 1 | ID | ID=4、AFコード |
| 0x0001 | 4 | サイズ | サイズ=27 |
| 0x0005 | 2 | バージョン | AFバージョン： v1.0.9=0x0109 |
| 0x0007 | 1 | AFインフィニットH | AF遠焦点 コード値上位ビット |
| 0x0008 | 1 | AFインフィニットL | AF遠焦点 コード値低い |
| 0x0009 | 1 | AFマクロH | AF近距離 コード値高 |
| 0x000A | 1 | AFマクロL | AF近接フォーカス コード値が低い |
| 0x000B | 1 | AF_Medium H | AF中焦点 コード値高 |
| 0x000C | 1 | AF_Medium L | AF中焦点 コード値低 |
| 0x000D | 18 | 予約済み | 予約済み=0xff |
| 0x001F | 1 | チェックサム | AFコードチェックサム(0x0001~0x001E) % 255+1 |

<!-- Source EN PDF p.47, block 268 -->

| オフセットアドレス | 長さ(バイト) | データ項目 | 備考 |
|---|---|---|---|
| 0x0000 | 1 | ID | ID=5、QSC |
| 0x0001 | 4 | サイズ | サイズ=4107 |
| 0x0005 | 2 | バージョン | QSCバージョン： v1.0.0=0x0100 |
| 0x0007 | 2 | QSC サイズ | QSC サイズ、ビッグエンディアン |
| 0x0009 | 4096 | コンテンツ | QSCデータの場合、実際の書き込みサイズはQSCサイズに基づいており、デフォルト値は0xffです。 |
| 0x1009 | 6 | 予約済み | 予約済み=0xff |
| 0x100F | 1 | チェックサム | QSCチェックサムサム(0x0001~0x100E) % 255+1 |

{% endraw %}
