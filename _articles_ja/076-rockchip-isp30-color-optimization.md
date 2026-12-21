---
title: RockchipISP30カラー最適化:AWB、CCM、3DLUTガイドを完了
description: ISP30 V3.0.2カラーリファレンス:ホワイトポイント検出とAWB戦略、キャリブレーションとログ、CCMのマトリックスと色の差、および3DLUTツールと例。
translation_key: 076-rockchip-isp30-color-optimization
slug: 076-rockchip-isp30-color-optimization
lang: ja
date: '2026-10-19'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: camera
products: []
tags:
- Rockchip
- ISP30
- AWB
- CCM
- 3DLUT
keywords: ArmSoMのRockchipISP30 AWB CCM 3DLUT
excerpt: ISP30 V3.0.2カラーリファレンス:ホワイトポイント検出とAWB戦略、キャリブレーションとログ、CCMのマトリックスと色の差、および3DLUTツールと例。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipISP30カラー最適化:AWB、CCM、3DLUTガイドを完了

この記事は、84 ページの英語版 V3.0.2 ソースの完全な技術本文 (PDF pp.9–84) を保存します。中国の情報源は提供されなかった。中国語とロシア語はその本体の完全な翻訳です。すべての言語で、既に存在する中国語の UI ラベルを含む、英語 PDF からの同じ独立したオリジナルの図が使用されます。 p.64 で省略されていたベクトル方程式も復元されます。方程式、表、コードは編集可能です。ログのプレフィックス/終了行はソース内ですでに切り取られており、レンダリングされていないソース イメージ参照は作成されません。

これは、ハードウェア検証なしでArmSoMプラットフォームリファレンスです。 実際のボード、SOC、ISP、センサー、SDK/BSP、AIQ、IQツール、カーネルを確認します。 p.2 製品表は、RK3566/RK3568 を空白のカーネルフィールドでリストします。p.9 は ISP30/RK3588 を識別します。p.77 は RK1109 を言及しています。 これらの競合スコープは、ArmSoM ボード全般ではなく記録されます。 ソース例の結果はArmSoM測定ではありません。 コード、カメラの設定、IQ 更新は実行されません。

保持された技術的なバージョン情報: V2.0.0 は IQ XML を JSON に変更し、 AIQ V2.0x60.0/IQ ツール V2.0.2 をサポートしました。V2.0.1 は ISP21/RK356X を適応させます。V3.0.0 は ISP30/RK3588 を適応させます。V3.0.1 はオンライン自動モードのみで手動 CCM/3DLUT JSON の設定を削除します。 V3.0.2 AWB シミュレーションは IQ Tool V2.1.0 を対象としています。 XML の例、非サポートのステートメントと異なる ISP 参照を体内で使用することは、ソースに追跡可能である。

| SoC | カーネル (出典 p.2) |
|---|---|
| RK3566 / RK3568 | ソースが空白。不特定 |

[編集メモ](/docs/rockchip-isp30-color-optimization/EDITORIAL-NOTES.md)。 [ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source EN PDF p.9, block 0 -->

## 1 概要 {#1-overview}

<!-- Source EN PDF p.9, block 1 -->

ISP30関連の色の調節モジュールは自動白いバランス(AWB)、色の訂正(CC)および3次元をですテーブルを見ます(3dlut)を含んでいます

<!-- Source EN PDF p.9, block 2 -->

ISP21 (RK3566/RK3568) および ISP20 (RV1126/RV1109) CCM および 3DLUT モジュールは異なり、AWB のデバッグのために認識する相違は次としてあります

<!-- Source EN PDF p.9, block 3 -->

(1) マルチウィンドウの複数の子ウィンドウ構成はISP21でサポートされていません

<!-- Source EN PDF p.9, block 4 -->

(2) 3dyuvアルゴリズムのアップグレード

<!-- Source EN PDF p.9, block 5 -->

(3) 追加ボックスは白色点の差し引きのみをサポートし、追加の点光源としての使用はサポートしません。

<!-- Source EN PDF p.9, block 6 -->

(4) 異なる明るさと異なる白色点の重みの機能を追加

<!-- Source EN PDF p.9, block 7 -->

(5) ブロック重み付け機能を追加

<!-- Source EN PDF p.9, block 8 -->

(6) xy ドメインは、光源ごとの 2 つのサイズのボックスで構成され、ISP20 より 1 つより少し

<!-- Source EN PDF p.9, block 9 -->

ISP30 (RK3588) および ISP21 (RK3566/RK3568) CCM および 3DLUT モジュールは異ならず、3DLUT モジュールは用具を加えます(3DLUTモジュールの記述を見て下さい)、AWB のダバッギングは相違に注意を払う必要があります次の通りです:

<!-- Source EN PDF p.9, block 10 -->

(1) 追加ボックスは白色点の差し引きをサポートし、追加の点光源としても使用できます。

<!-- Source EN PDF p.9, block 11 -->

(2) ツールは YUV しきい値のデバッグをアップグレードしました (例 2 を参照)

<!-- Source EN PDF p.9, block 12 -->

## 2 AWB {#2-awb}

<!-- Source EN PDF p.9, block 13 -->

### 2.1 機能の説明 {#21-feature-description}

<!-- Source EN PDF p.9, block 14 -->

自動ホワイト バランス アルゴリズムは、WB ゲイン (RGB チャネルのホワイト バランス ゲイン) を自動的に計算し、それを RGB チャネルと乗算して、周囲光の影響を受けた白を純白に復元し、さまざまな光条件下でカメラの画像の色がオブジェクトの実際の色と一致するようにします。シーン内に白色点がある場合は、自動検出された白色点に基づいて WB ゲインが計算され、シーン内に白色点がない場合は、簡易カラー法により WB ゲインが求められます。色適応モジュールは、ホワイトバランス補正後の画像が人間の目で認識される見た目と可能な限り一致するように、ホワイトバランス補正のターゲットを調整します。トーン調整モジュール、お好みに応じて全体のトーンを調整します。自動ホワイト バランスは、AWB フローチャートに示すように、ハードウェア統計とソフトウェア ポリシーで構成されます。

<!-- Source EN PDF p.10, block 15 -->

![英語版のソースコード、PDF p.10、#15](/docs/rockchip-isp30-color-optimization/assets/en-p10-figure1.webp)

*英語のソース図、PDF p.10、#15.*

<!-- Source EN PDF p.10, block 16 -->

図 AWBの流れ

<!-- Source EN PDF p.10, block 17 -->

### 2.2 主要パラメータ {#22-key-parameters}

<!-- Source EN PDF p.10, block 18 -->

ISP21 パラメータは、IQ json ファイルの wb_v21 ノードに表示されます。

<!-- Source EN PDF p.10, block 19 -->

#### 2.2.1 ホワイトバランス補正の有効化とホワイトバランスモードの選択 {#221-white-balance-correction-enabled-and-white-balance-mode-selection}

<!-- Source EN PDF p.10, block 20 -->

コントロールノード配下

<!-- Source EN PDF p.11, block 21 -->

| 名前 | 説明 |
|---|---|
| バイパス | 値は 0 または 1 です。 0 はホワイトバランス補正を行うことを意味し、使用されるホワイトバランスゲインはモードによって制御されます。 1 はホワイトバランス補正が実行されないことを意味します |
| モード | 値 CALIB_WB_MODE_AUTO または CALIB_WB_MODE_MANUAL CALIB_WB_MODE_MANUAL は、手動の白いバランスの利益が CALIB_WB_MODE_AUTO を使用しており、白色レベルの利益が自動ホワイトバランスアルゴリズムを使用して計算されることを意味します |

<!-- Source EN PDF p.11, block 22 -->

#### 2.2.2 手動ホワイトバランスパラメータ {#222-manual-white-balance-parameters}

<!-- Source EN PDF p.11, block 23 -->

manualParaノードの下

<!-- Source EN PDF p.11, block 24 -->

| 名前 | 説明 |
|---|---|
| モード | 値 CALIB_MWB_MODE_CCT または CALIB_MWB_MODE_WBGAIN または CALIB_MWB_MODE_SCENE |
| cfg.wbgain | 値範囲[0.5-3.9]モード== CALIB_MWB_MODE_WBGAINの場合、このパラメータは手動の白バランスに適用されます |
| cfg.シーン | 値はCALIB_WB_SCENE_INCANDESCENT(光源を刻印する)またはCALIB_WB_SCENE_FLUORESCENT(CWF光源のために)またはCALIB_WB_SCENE_WARM_FLUORESCENT(U30光源のために)またはCALIB_WB_SCENE_DAYLIGHT(D65光源のために)またはCALIB_WB_SCENE_CLOUDY_DAYLIGHT(D50光源のために)またはCALIB_WB_SCENE_TWILIGHT(HZ光源を刻印する)またはCALIB_WB_SCENE_SHADE(D75光源のために)モード=CALIB_MWB_MODE_SCENEが手動白いバランスに適用されるとき、このパラメータは |
| cfg.cct | CCT の値は [0-10000] で、CCRI は [-2,2] で、CCRI 値は 0 で、これは、色度図の Planck locus の光源が約 1 である。CALIB_MWB_MODE_CCT が手動の白色バランスに適用される場合 |

<!-- Source EN PDF p.11, block 25 -->

いくつかの構成は次のとおりです。

<!-- Source EN PDF p.12, block 26 -->

```text
Auto White Balance + White Balance Correction Enabled (recommended)
control.bypass = 0;
control.mode = CALIB_WB_MODE_AUTO;
White balance correction is not enabled
control.wbBypass = 1;
Manual white balance + white balance correction enabled
control.wbBypass = 0;
control.mode = CALIB_WB_MODE_MANUAL;
manualPara.mode = CALIB_MWB_MODE_WBGAIN;
manualPara.cfg.wbgain = [1,1,1,1];
```

<!-- Source EN PDF p.12, block 27 -->

#### 2.2.3 オートホワイトバランスパラメータ {#223-auto-white-balance-parameters}

<!-- Source EN PDF p.12, block 28 -->

以下のパラメータは、自動ホワイトバランスモードです。 autoPara(ISP20およびISP21のメンバーは異なります)とautoExtPara(ISP20およびISP21メンバーは同じです)ノードです。 サブシーケントパラメータは、両方のstructのメンバーです。

<!-- Source EN PDF p.12, block 29 -->

#### 2.2.4 hdrPara {#224-hdrpara}

<!-- Source EN PDF p.12, block 30 -->

hdrセンサーのautoPara.hdrPara structに相当する対応は、ホワイトバランス関連統計を実行するための長尺、中短枠のいずれかを指定でき、自動モードを使用することをお勧めします。

<!-- Source EN PDF p.12, block 31 -->

| 名前 | 説明 |
|---|---|
| frameChooseMode | CALIB_AWB_INPUT_RAW_FIXED、CALIB_AWB_INPUT_RAW_AUTO、CALIB_AWB_INPUT_BAYERNR、CALIB_AWB_INPUT_DRC の値。 CALIB_AWB_INPUT_RAW_FIXEDは、frameChooseによって指定された長尺または短枠の生の長いまたは短フレームの選択を修正しました。 CALIB_AWB_INPUT_RAW_AUTOは、ホワイトバランス統計のためにRAWの長尺または短枠を自動的に選択します。 CALIB_AWB_INPUT_BAYERNR ベイジャー2dnrモジュールの出力を選択します。 CALIB_AWB_INPUT_DRC DRCモジュールの出力を選択します。 |
| frameChoose | hdrモードとframeChooseModeは、CALIB_AWB_INPUT_RAW_FIXEDです。 2つのフレームHDRの下で:値は0または1です。 0 白色バランス統計のためのショートフレーム(raw_in_short)を選択します。 1 長いフレーム(raw_in_long-)を選択 ホワイトバランス統計; |

<!-- Source EN PDF p.12, block 32 -->

#### 2.2.5 limitRange {#225-limitrange}

<!-- Source EN PDF p.12, block 33 -->

(1)JSON の autoPara.limitRange 構造に相当する対応、白色点統計のピクセル範囲が入力され、範囲を超えたポイントはカウントされません。値範囲を増加させるために白点の数を増やしたいと思い、白色点の精度を向上させるには、数に関与するポイントが暗すぎるか、またはあまりにも明るい範囲でないように範囲を調整します。周囲の明るさ設定の異なる範囲がサポートされています。実際の構成はこれらの線形構成の範囲で取得されます。

<!-- Source EN PDF p.13, block 34 -->

| 名前 | 説明 |
|---|---|
| lumaValue | 周囲の明るさの範囲は0～255000です。 |
| maxR | R チャネル値範囲の右境界。推奨値は 255-黒レベル-3、最大値は 255 です。 |
| minR | R チャネル値範囲の左側の境界。推奨値は 3、最小値は 0 です。 |
| maxG | G チャネル値範囲の右境界。推奨値は 255-黒レベル-3、最大値は 255 です。 |
| minG | G チャネル値範囲の左側の境界。推奨値は 3、最小値は 0 です。 |
| maxB | B チャネル値範囲の右側の境界。推奨値は 255 - 黒レベル -3、最大値は 255 です。 |
| minB | B チャネル値範囲の左側の境界。推奨値は 3、最小値は 0 です。 |
| maxY | Y チャネル値範囲の右境界。推奨値は 255-黒レベル-3、最大値は 255 です。 |
| minY | Y チャネル値範囲の左側の境界。推奨値は 3、最小値は 0 です。 |

<!-- Source EN PDF p.13, block 35 -->

#### 2.2.6 mainWindow {#226-mainwindow}

<!-- Source EN PDF p.13, block 36 -->

awb 統計メインウィンドウ構成は、JSON の autoPara.mainWindow 構造に対応しています。自動設定モードを推奨します。広角レンズの周りに色が重なっている場合など、特殊なアプリケーションでは、メインウィンドウサイズは AWB 統計への影響を減らすためにカスタマイズできます

<!-- Source EN PDF p.13, block 37 -->

| 名前 | 説明 |
|---|---|
| モード | 値 CALIB_AWB_WINDOW_CFG_FIXED または CALIB_AWB_WINDOW_CFG_AUTO CALIB_AWB_WINDOW_CFG_AUTO を設定し、主統計ウィンドウを RAW サイズに自動設定し、推奨値は CALIB_AWB_WINDOW_CFG_FIXED のカスタム統計ウィンドウ サイズ |
| 窓 | モードが1の場合、window=[h_offset,v_offset,h_size,v_size],hは横方向の方向を表します,vはh_offsetの垂直方向の方向を表します, v_offset, h_size, v_size値は0-1です.値が0-1です [0, 0, 1]は、RAWサイズのフルウィンドウの使用を示します, |

<!-- Source EN PDF p.14, block 38 -->

#### 2.2.7 downScaleMode {#227-downscalemode}

<!-- Source EN PDF p.14, block 39 -->

JSON の autoPara.downScaleMode 会員に相当

<!-- Source EN PDF p.14, block 40 -->

| 名前 | 説明 |
|---|---|
| downScaleMode | 値 CALIB_AWB_DS_4X4 または CALIB_AWB_DS_8X8 CALIB_AWB_DS_4X4 は、生の 4x4 ダウンサンプリングが AWB 統計モジュールの入力として使用され、水平方向と垂直方向のダウンサンプリング倍数が ds_w で、ds_h が 4 であることを示します。 CALIB_AWB_DS_8X8 は、生の 8x8 ダウンサンプリングがAWB 統計モジュールの入力として使用され、水平および垂直方向のダウンサンプリング倍数 ds_ w、ds_h はすべて 8 (デフォルト) |

<!-- Source EN PDF p.14, block 41 -->

#### 2.2.8 lscBypassEnable {#228-lscbypassenable}

<!-- Source EN PDF p.14, block 42 -->

JSON の autoPara.lscBypassEnable 会員に相当

<!-- Source EN PDF p.14, block 43 -->

| 名前 | 説明 |
|---|---|
| lscBypassEnable | 値は 0 または 1 です。 0 ホワイトバランス統計経路のレンズシェーディング補正 (LSC) は有効になっていません。ホワイトバランス統計経路用の 1 LSC 有効。メイン ISP パスに影響を与えない LSC モジュール |

<!-- Source EN PDF p.14, block 44 -->

#### 2.2.9 blkStatisticsEnable {#229-blkstatisticsenable}

<!-- Source EN PDF p.14, block 45 -->

JSON の autoPara.blkStatisticsEnable 会員に相当

<!-- Source EN PDF p.14, block 46 -->

| 名前 | 説明 |
|---|---|
| blkStatisticsEnable | 値は 0 または 1 です。 0 ホワイトバランス統計 15x15 ブロック統計機能は有効になっていません。 1 ホワイトバランス統計 15x15 ブロック統計機能が有効。 |

<!-- Source EN PDF p.14, block 47 -->

#### 2.2.10 blkMeasureMode {#2210-blkmeasuremode}

<!-- Source EN PDF p.14, block 48 -->

JSON の autoPara.blkMeasureMode 会員に相当

<!-- Source EN PDF p.15, block 49 -->

| 名前 | 説明 |
|---|---|
| blkMeasureMode | 値 CALIB_AWB_BLK_STAT_MODE_ALL_V201 または CALIB_AWB_BLK_STAT_MODE_REALWP_V201; CALIB_AWB_BLK_STAT_MODE_ALL_V201 は、15x15 ブロック統計ブロック内のすべてのポイントの累積値、デフォルト値; CALIB_AWB_BLK_STAT_MODE_REALWP_V201 は、15x15 ブロック統計ブロック内の白点の累積値を指します。 |

<!-- Source EN PDF p.15, block 50 -->

#### 2.2.11 ハードウェアの白色点検出プロセス {#2211-the-white-point-detection-process-for-hardware}

<!-- Source EN PDF p.15, block 51 -->

![英語版のソースコード、PDF p.15、#51](/docs/rockchip-isp30-color-optimization/assets/en-p15-figure1.webp)

*英語のソース図、PDF p.15、#51.*

<!-- Source EN PDF p.15, block 52 -->

図 AWB白色点検出処理

<!-- Source EN PDF p.15, block 53 -->

白点フロー検出プログラム図に示すように、3つの領域から白点であるかどうかを判定します

<!-- Source EN PDF p.16, block 54 -->

| 名前 | 説明 |
|---|---|
| uvDetectionEnable | 値は 0 または 1 です。 0 UV ドメインの非白色点フィルタリングは有効になっていません。 1 UV ドメインの非白色点フィルタリングが有効になっており、白色点の条件に従って UV ドメインの白色点を選択します。 |
| xyDetectionEnable | 値は 0 または 1 です。 0 XY ドメインの非白色点フィルタリングは有効になっていません。 1 XY ドメインの非白色点フィルタリングが有効になっており、白色点の条件に従って XY ドメインの白色点を選択します。 |
| yuvDetectionEnable | 値は 0 または 1 です。 0 YUV ドメインの非白色点フィルタリングは有効になっていません。 1 YUV ドメインの非白色点フィルタリングが有効になっており、白色点の条件に従って YUV ドメインの白色点を選択します。 |

<!-- Source EN PDF p.16, block 55 -->

上記の3つのパラメータは、autoParaのジャンクションのメンバーです。これらの3つのパラメータが0に設定されている場合、それらは統計ウィンドウに落ち、必要な明るさを持つポイントは白い点として扱われます。これは、キャリブレーションし、自動ホワイトバランス後にカーソルを調べる時間がないときに使用できます。

<!-- Source EN PDF p.16, block 56 -->

##### 2.2.11.1 RGB2XY {#22111-rgb2xy}

<!-- Source EN PDF p.16, block 57 -->

XY ドメイン変換パラメータへの RGB ドメインは、キャリブレーションツールによって自動的に生成され、JSON の autoPara.rgb2TcsPara 構造に対応します。

<!-- Source EN PDF p.16, block 58 -->

| 名前 | 説明 |
|---|---|
| pseudoLumWeight | さまざまな光源の白色点をできるだけ直線上にします。パラメータはキャリブレーションツールによって生成されます。値の範囲は0〜1です。調整することはお勧めしません。 |
| rotationMat | マトリックスを回転して、x 軸が黒体輻射の色温度の変化を特徴づけ、y 軸が同じ温度変化を持つ光源を表すようにします。パラメータはキャリブレーション ツールによって生成されます。値の範囲は [-3.99, 3.99] です。調整することはお勧めしません。 |

<!-- Source EN PDF p.16, block 59 -->

##### 2.2.11.2 XY ドメイン白色点検出器 {#22112-xy-domain-white-points-detector}

<!-- Source EN PDF p.16, block 60 -->

![英語版のソースコード、PDF p.16、#60](/docs/rockchip-isp30-color-optimization/assets/en-p16-figure1.webp)

*英語のソース図、PDF p.16、#60.*

<!-- Source EN PDF p.16, block 61 -->

図 XY ドメインの白色点間隔

<!-- Source EN PDF p.17, block 62 -->

上記はXYフィールドの白色点間隔で、長方形のボックス内の白い点は白色点です。 白色点間隔は2つのサイズがあり、図[x0,x1,y0,y1]に白点間隔が示されます。 手動で、autoPara.lightSources.xyRegionの構造に対応する口径測定ツールで白い点間隔の生成を調整します

<!-- Source EN PDF p.17, block 64 -->

| 名前 | 説明 |
|---|---|
| 普通の | 中央のボックスの白い点の間隔。値の範囲は [-8,7.99] です。 |
| 大きい | 大きなボックスの白いドットの間隔、値の範囲 [-8、7.99] |

<!-- Source EN PDF p.17, block 65 -->

##### 2.2.11.3 UV ドメイン白色点検出器 {#22113-uv-domain-white-points-detector}

<!-- Source EN PDF p.17, block 66 -->

![英語版のソースコード、PDF p.17、#66](/docs/rockchip-isp30-color-optimization/assets/en-p17-figure1.webp)

*英語のソース図、PDF p.17、#66.*

<!-- Source EN PDF p.17, block 67 -->

図 UV ドメイン白色点間隔

<!-- Source EN PDF p.17, block 68 -->

上記UVドメインの白色点間隔が示されており、クォードボックスの白色点は、JSONのautoPara.lightSources.uvRegion構造に対応

<!-- Source EN PDF p.17, block 69 -->

| 名前 | 説明 |
|---|---|
| u | UV ドメインの白色点条件の U 座標は、[u0,u1 u2,u3,u0] のような閉ループを構成し、値の範囲は [0,255]、小数点以下の値は 0 または 0.5 のみです。白色点間隔の生成を手動で調整します。 |
| v | UV ドメインの白色点条件の V 座標は、[v0、v1 v2、v3、v0] のような閉ループを構成し、値の範囲は [0,255]、小数点以下の値は 0 または 0.5 のみです。キャリブレーション ツールで手動で調整して生成します。 |

<!-- Source EN PDF p.17, block 70 -->

##### 2.2.11.4 RGB2RYUV {#22114-rgb2ryuv}

<!-- Source EN PDF p.17, block 71 -->

RGB の回転 YUV 空間への変更パラメータは JSON の autoPara.rgb2RotationYuvMat 行列に対応

<!-- Source EN PDF p.17, block 72 -->

```text
rgb2RotationYuvMat=[u0,u1,u2,uoffset
v0,v1,v2,voffset
y0,y1,y2,yoffset]
```

<!-- Source EN PDF p.18, block 75 -->

| 名前 | 説明 |
|---|---|
| u0,u1,u2,v0,v1,v2,y0,y1,y2 | 値の範囲 [-1,1) は、キャリブレーション ツールで 1/2^9 の精度を自動的に生成します。 |
| uoffset、voffset、yoffset | 値の範囲 [-255,254] は、キャリブレーション ツールで 1/2^4 の精度を自動的に生成します。 |

<!-- Source EN PDF p.18, block 76 -->

##### 2.2.11.5 RYUV ドメイン白色点検出器 {#22115-ryuv-domain-white-points-detector}

<!-- Source EN PDF p.18, block 77 -->

シーン内の点 (y0,u0,v0) と理論上の白色点 (y',u0,v0) diff = \|y0-y'\| の間の明るさの差を計算して、それが白色点であるかどうかを判断します。 diff <th の場合、その点は白色点とみなされますが、そうでない場合は白色点ではありません。セグメント化された線 dis-th で示すように、異なる白色点しきい値 th を異なる位置に設定できます (u コンポーネントによって区別されます)。

<!-- Source EN PDF p.18, block 78 -->

![英語版のソースコード、PDF p.18、#78](/docs/rockchip-isp30-color-optimization/assets/en-p18-figure1.webp)

*英語のソース図、PDF p.18、#78.*

<!-- Source EN PDF p.18, block 79 -->

キャリブレーション ツールでは、シーン内の点 (y0、u0、v0) の差分と u を参照して、白色点の正確な推定と非白色点の除外の目的を達成するために、対応する光源の u 番目にセグメント化された直線を調整します (この機能は現在実現されていません)。光源は以前の XY および UV ドメイン方法によって取得され、ソリッド YUV 方法は個別に有効にすることはできず、XY または UV ドメインの白色と組み合わせて使用する必要があります。点検出方式です。

<!-- Source EN PDF p.18, block 81 -->

JSON の autoPara.lightSources.rtYuvRegion の構造に相当

<!-- Source EN PDF p.19, block 82 -->

| 名前 | 説明 |
|---|---|
| lineVector | 理論上の白色点 (y',u0,v0) は、必要なパラメーター [0,255] の各成分の値の範囲を計算するために (y0,u0,v0) から取得され、精度は 1/(2^4) です。キャリブレーション ツールによる調整は推奨されません。 |
| disP1P2 | 理論上の白色点 (y',u0,v0) は (y0,u0,v0) から取得され、必要なパラメーターの各コンポーネントの値の範囲が計算されます [0,5] はキャリブレーション ツールによって取得されるため、調整することはお勧めできません |
| thcurve_u | 区分線 u 番目の u 番目の各成分の値の範囲は [0,255]、整数です。 注: 2 つの隣接する u 成分の差は 2 乗になります。 |
| thcure_th | 区分線 u-th の各コンポーネントの値の範囲は、精度 1/(2^4) で [0,255] です。 注: 区分線 u-th は単調増加する必要があります。 |

<!-- Source EN PDF p.19, block 83 -->

##### 2.2.11.6 白色以外のドットの間隔を広げる {#22116-increases-the-interval-of-non-white-dots}

<!-- Source EN PDF p.19, block 84 -->

一般に、XY、UV、YUV の白色点間隔に同時に含まれる点が白色点になります。白色以外の点もこの状況に該当する可能性があり、範囲の中心に位置するため、除外するのは困難です。この場合、非白色点間隔を UV または XY 空間に追加することができ、この間隔に該当する点はすべて非白色点として扱われます。

<!-- Source EN PDF p.19, block 85 -->

白以外のドットの最大数は 7 です。

<!-- Source EN PDF p.19, block 86 -->

JSON の autoPara.extraWpRange 変数に相当します、

<!-- Source EN PDF p.19, block 87 -->

![英語版のソースコード、PDF p.19、#87](/docs/rockchip-isp30-color-optimization/assets/en-p19-figure1.webp)

*英語のソース図、PDF p.19、#87.*

<!-- Source EN PDF p.20, block 88 -->

| 名前 | 説明 |
|---|---|
| ドメイン | CALIB_AWB_EXTRA_RANGE_DOMAIN_UV または CALIB_AWB_EXTRA_RANGE_DOMAIN_XY CALIB_AWB_EXTRA_RANGE_DOMAIN_UV は、UV domainCALIB_AWB_EXTRA_RANGE_DOMAIN_XY の白色スポット間隔を表しています。 |
| モード | 値 CALIB_AWB_EXCLUDE_WP_MODE または CALIB_AWB_EXTTRA_LIGHT_SOURCES_MODE CALIB_AWB_EXCLUDE_WP_MODE は、範囲が非白色点間隔 CALIB_AWB_EXTTRA_LIGHT_SOURCES_MODE であることを示しています。このモードは、追加の光源の白色点間隔 (このモードは ISP21 ではサポートされていません) |
| 窓 | 設定範囲は上図に示されています [x0,x1,y0,y1] ドメイン = 0 の場合、値の範囲は [0,511] (1 ビットは小数点以下の桁) ドメイン = 1 の場合、値の範囲は [-8192,8191] (10 ビットは小数点以下の桁) |

<!-- Source EN PDF p.20, block 89 -->

##### 2.2.11.7 白色点は明るさごとに異なる重みを持ちます {#22117-the-white-point-has-different-weights-for-different-brightness}

<!-- Source EN PDF p.20, block 90 -->

lumalimit モジュールでは、白色点の精度を向上させたい場合は、統計に含まれる点が暗すぎたり明るすぎたりしないように値の範囲を調整する必要があると述べています。このモジュールは、明るすぎるまたは暗すぎる白色点に低い重みを与え、明るさの範囲に適した白色点に高い重みを与える lumalimit モジュールのアップグレード バージョンと考えることができます。次のように、適切な明るさの白色点の数とシーンの周囲の明るさに応じて、さまざまな明るさの白色点の重みを動的に設定できます。

<!-- Source EN PDF p.20, block 91 -->

![英語版のソースコード、PDF p.20、#91](/docs/rockchip-isp30-color-optimization/assets/en-p20-figure1.webp)

*英語のソース図、PDF p.20、#91.*

<!-- Source EN PDF p.20, block 92 -->

この図から、適切な輝度の白色点の割合が大きい場合、適切な輝度区間 (y 範囲 80 ～ 224 など) に割り当てられる重みが大きくなり、他の暗い領域または明るい領域の重みが小さくなることがわかります。

<!-- Source EN PDF p.20, block 93 -->

JSON の autoPara.wpDiffLumaWeight パラメーターに相当

<!-- Source EN PDF p.21, block 94 -->

| 名前 | 説明 |
|---|---|
| 有効にする | この機能で有効になるスイッチ値は 0 または 1 です 0 は無効です 1 有効 |
| wpDiffWeiEnableTh | 機能を有効にするには、しきい値条件が満たされることも必要です |
| wpDiffWeiEnableTh.wpDiffWeiNoTh | 値の範囲 [0,1] より前の白色点の数がこのしきい値を超えています。 |
| wpDiffWeiEnableTh.wpDiffWeiLvValueTh | 周囲の明るさがこのしきい値よりも大きいため、値の範囲 [0-2555000] が有効になります。 |
| wpDiffwei_y | 白色点輝度ヒストグラムの輝度セグメンテーション。9 つのポイントが 8 ビン値範囲 [0,255] に分割されます。 注: 2 つの隣接するコンポーネントの差を 2 乗に調整することはお勧めしません。 |
| perfectBinConf | 白色点輝度ヒストグラム上のどのビンの白色点が信頼性の高い白色点であるかを指定します。つまり、適切な輝度を指定します。各コンポーネントは 0 または 1 のビン値範囲に対応します。 0 信頼性の低い白色点 0 信頼性の高い 1 つの白色点 |
| wpDiffWeiLvTh | 2つのコンポーネントは、wpDiffWeiLvTh0の周囲の明るさとwpDiffWeiLvTh1の値範囲に対応しています。 [0-2555000] |
| wpDiffWeightLvSet | 異なる周囲の明るさの下で異なる信頼レベルを持つ異なる白色点比を異なる曲線で設定でき、実際の状況はこれらの曲線によって線形補間されます。 |
| wpDiffWeightLvSet_len | 周囲の明るさの数値 |
| wpDiffWeightLvSet.LvValueの特長 | 周囲の明るさの値 |
| wpDiffWeightLvSet.ratioSet | 周囲の明るさがwpDiffWeightLvSet.LvValueである場合、高い信任の別の白いポイント比率は異なったカーブと形成することができます |
| wpDiffWeightLvSet.ratioSet_len | 信頼性の高い白点の数 |
| wpDiffWeightLvSet.ratioSet.ratioValue | 信頼度の高い白い点の割合 |
| wpDiffWeightLvSet.ratioSet.weight | 周囲の明るさがwpDiffWeightLvSet.LvValueであり、高い自信を持つ白い点の割合はwpDiffWeightLvSet.ratioSet.ratioValueです。明るさの重量は各コンポーネントのビン値の範囲に相当します[0,1] |

<!-- Source EN PDF p.22, block 96 -->

##### 2.2.11.8 重みのチャンク化 {#22118-chunking-weights}

<!-- Source EN PDF p.22, block 97 -->

異なるブロックの白色点は異なる重みで構成でき、実際のアプリケーションに応じて構成して使用できますが、特別な要件がない限りそれらを使用することはお勧めできません。

<!-- Source EN PDF p.22, block 98 -->

| 名前 | 説明 |
|---|---|
| wpDiffBlkWeiEnable | この機能で有効になるスイッチ値は 0 または 1 です 0 は無効です 1 有効 |
| wpDiffBlkWeight | 15*15 ブロック、各ブロックの重みは [0-63] の範囲の整数になります。 |

<!-- Source EN PDF p.22, block 99 -->

#### 2.2.12 AWB ポリシー {#2212-awb-policy}

<!-- Source EN PDF p.22, block 100 -->

##### 2.2.12.1 パーティション ポリシーは WBGain を計算します {#22121-the-partition-policy-computes-wbgain}

<!-- Source EN PDF p.22, block 101 -->

![英語版のソースコード、PDF p.22、#101](/docs/rockchip-isp30-color-optimization/assets/en-p22-figure1.webp)

*英語のソース図、PDF p.22、#101.*

<!-- Source EN PDF p.22, block 102 -->

図 AWB パーティション ポリシーの計算 WBGain の図

<!-- Source EN PDF p.23, block 103 -->

周囲の輝度と白色点の数の空間は、異なる間隔で異なる方法を使用してホワイト バランス ゲインを計算できるように分割されます。補足の周囲の明るさの意味: 1x 露出ゲインと1ms 露出積分時間の下で、シーンの平均明るさが 255 (最大) の場合、周囲の明るさは 255000 です。値が大きいほど環境が明るいことを示します。

<!-- Source EN PDF p.23, block 104 -->

###### 2.2.12.1.1 (1) パーティション間パラメータ {#221211-1-interpartition-parameters}

<!-- Source EN PDF p.23, block 105 -->

インターパートメントパラメータは、JSON の autoExtPara.division 構造に対応

<!-- Source EN PDF p.23, block 106 -->

| 名前 | 説明 |
|---|---|
| lumaValThLow | グラフの周囲の明るさのしきい値 LV_THL1 範囲 0-255000 |
| lumaValThLow2 | グラフの周囲の明るさのしきい値 LV_THL2 値範囲 0-255000 |
| lumaValThHigh | グラフの周囲の明るさのしきい値 LV_THH1 範囲 0-255000 |
| lumaValThHigh2 | グラフの周囲の明るさのしきい値 LV_THH2 範囲 0-255000 |
| wpNumTh | 異なる周囲の明るさは、グラフ上の異なるしきい値WP_THLとWP_THHで構成することができ、実際のしきい値はこれらの構成の線形補間によって得ることができます |
| wpNumTh.lumaValue | 周囲の明るさの範囲は0～255000です。 |
| wpNumTh.low | 値範囲はWP_THLの図の白い点の数のしきい値0-100000であり、実際の白斑点の数はWP_THL/100000 *totalPixe、totalPixel = wight *高さ/ds_w/ds_h、画像幅と高さがwight、水平方向および垂直方向のダウンサンプリングの倍数がds_w、ds_h |
| wpNumTh.high | 値のWP_THHの白斑点の数のしきい値値値範囲0-100000、および実際の白斑点数とWP_THH /100000 *totalPixel比較 |

<!-- Source EN PDF p.23, block 107 -->

###### 2.2.12.1.2 (2)ポリシーwbgain関連パラメータ {#221212-2policy-wbgain-related-parameters}

<!-- Source EN PDF p.23, block 108 -->

上記のしきい値に従って、周囲の輝度と白色点の数の空間が分割され、異なる間隔でホワイト バランス ゲインを計算する方法は次のとおりです。

<!-- Source EN PDF p.23, block 109 -->

1 WPType3のwbgainは、異なる光源の白い点統計的ゲイン(StaGain_i)に関連しています。明るい環境のwbgain(DayGain_i)、暗い環境のwbgain(NightGain)、StaGain_i重量はstaWeigthSetであり、DayGain_iの重量は100-staWeigthSetです。 NightGainはtempWeigthを重ねており、後で詳しく説明します。

<!-- Source EN PDF p.23, block 110 -->

② WPType2 は、WPType3 と WPType1 の wbgain を混合することによって得られるトランジション ゾーンです。

<!-- Source EN PDF p.24, block 111 -->

③ WPType1 の wbgain：

<!-- Source EN PDF p.24, block 112 -->

最初のフレームの場合は、固定の NightGain または DayGain であるか、周囲の明るさの間隔によって決定される単純なカラー アルゴリズムによって計算された WBGain である可能性があります。それ以外の場合は、前のフレームの wbgain で重み付けされます。

<!-- Source EN PDF p.24, block 113 -->

JSONのパラメータに対応して、

<!-- Source EN PDF p.24, block 114 -->

①デイゲイン

<!-- Source EN PDF p.24, block 115 -->

| 名前 | 説明 |
|---|---|
| defaultDayGainLow | 特に明るい太陽光下での WBGAIN の推奨範囲は [0.5-7.9] です。 |
| defaultDayGainHigh | 通常の太陽光で推奨される WBGAIN 値の範囲 [0.5 ～ 7.9] |
| dayGainLvThSet | defaultDayGainLow および defaultDayGainHigh に対応する dayGainLvThSet_THL および dayGainLvThSet_THH をそれぞれ表します。 異なる光源は、異なる構成値を持つことができます [0-255000] |
| staWeight | StaGain_i を計算するときの WPType3 の wbgain の重み。異なる重みは、異なる明るさでの異なる StaGain_ 重みに対応し、JSON の LvMatrix に対応します。 DayGain_i の重みは 100-staWeigthSet です。光源が異なれば、構成も異なります。一般に、StaGain の重みは 100 が最適です。屋外の青空の赤みがかったシーンでは、defaultDayGainLow を標準の wbgain として d65 に、defaultDayGainHigh を標準の wbgain として d50 に設定し、シーンの明るさの下で staWeigth 値を減少および変更して値を改善できます [0-100] |

<!-- Source EN PDF p.24, block 116 -->

周囲の明るさ、dayGainLvThSet、defaultDayGainLow、およびdefaultDayGainHighによると、異なる光源のDayGain_iは、線形補間によって得ることができます。 後で説明した光源の体重は、WPType1間隔でDayGainが与えられます。

<!-- Source EN PDF p.24, block 117 -->

②ナイトゲイン

<!-- Source EN PDF p.24, block 118 -->

| 名前 | 説明 |
|---|---|
| defaultNightGain | つまり、上記のNightGain、周囲の明るさが低い場合の推奨wbgain値の範囲[0.5～7.9] |
| defaultNightGainWeight | WPType3のwbgainを計算するときのNightGainの体重は、JSONでlumaValueMatrixに対応する異なる明るさで異なる重量に対応します。 値範囲は0-100です |

<!-- Source EN PDF p.24, block 119 -->

3 単色Gain(singleColorProcess)

<!-- Source EN PDF p.25, block 120 -->

大面積のシンプルなカラーホワイトバランスを実現する機能により、シーン情報に基づいた構成されたカラーコレクションと光源コレクションから色とWBGainを選択します。現在、デフォルトのキャリブレーションパラメータで認識できる色は赤、緑、青、黄色、紫です。 実際のアプリケーションに応じて、選択した色(colorBlock)を追加または削除し、選択されるように設定された光源(lsUsedForEstimation)を調整することができます。この機能は、JSON の autoExtPara.singleColorGain に対応するサポートしていません。

<!-- Source EN PDF p.25, block 121 -->

| 名前 | 説明 |
|---|---|
| 有効にする | この機能で有効になるスイッチ値は 0 または 1 です 0 は無効です 1 有効 |
| colorBlock | ツールによって生成された、選択する色のコレクション |
| colorBlock_len | colorBlockコレクションのカラーの合計数 |
| 特許取得済株式番号:colorBlock.index | カラー インデックス、キャリブレーションで使用されるカラー ブロックをマークします。変更は効果に影響しません。値の範囲は 1 ～ 24 キャリブレーション ツールは 13、14、15、16、5、10 を選択します。 |
| colorBlock.meanC | LCH空間における色の平均色度値 |
| colorBlock.meanH | LCH 空間における色の平均階調値 |
| lsUsedForEstimation | ツールによって生成された、選択するライトのコレクション |
| lsUsedForEstimation_len | lsUsedForEstimationコレクションのライトの総数 |
| 名称: lsUsedForEstimation | 光源名 |
| lsUsedForEstimation.RGainの特長 | この光源の赤チャネルのホワイト バランス ゲインの値は 0 (10 進数) より大きいです |
| lsUsedForEstimation.BGainの特長 | この光源の青チャネルのホワイト バランス ゲインの値は 0 (10 進数) より大きいです |
| アルファ | LCH 空間の H ウェイトはデフォルト値で使用でき、値の範囲を調整せずに値の範囲 [0.0-1.0] を調整できます。 |

<!-- Source EN PDF p.25, block 122 -->

④ 前のフレームにホワイトバランスゲインがある場合、前のフレームで重み付けされたwbgainがWpType3のホワイトバランスゲインとして使用されます。

<!-- Source EN PDF p.26, block 123 -->

| 名前 | 説明 |
|---|---|
| weightForNightGainCalc_len | 値、整数を重くするのに最初のweightForNightGainCalc_lenフレームが使用されることを指定します |
| weightForNightGainCalc | 最初の数フレームの重み付けに使用される重みを指定します。0 番目の位置は最も遠いフレームの重みに対応し、最後の位置は最新のフレームの重みに対応します [0-100] |

<!-- Source EN PDF p.26, block 124 -->

###### 2.2.12.1.3 (3) 光源重量の関連パラメータを計算する {#221213-3-calculate-the-relevant-parameters-of-the-light-source-weight}

<!-- Source EN PDF p.26, block 125 -->

WpType3のさまざまな光源に対する確率計算パラメータ

<!-- Source EN PDF p.26, block 126 -->

![英語版のソース図、PDF p.26、#126](/docs/rockchip-isp30-color-optimization/assets/en-p26-figure1.webp)

*英語のソース図、PDF p.26、#126.*

```text
Prob_i = probLV_i * probDis_i * probWP_i
```

<!-- Source EN PDF p.26, block 127 -->

![英語版のソース図、PDF p.26、#127](/docs/rockchip-isp30-color-optimization/assets/en-p26-figure2.webp)

*英語のソース図、PDF p.26、#127.*

```text
probDis_i
```

<!-- Source EN PDF p.26, block 128 -->

①距離確率パラメータ

<!-- Source EN PDF p.26, block 129 -->

前のフレームのwbgainから各光源の標準的なwbgainへのEuclidean距離(gain_dis)は、下の図のセグメント化された直線に従って計算されます。

<!-- Source EN PDF p.26, block 130 -->

![英語版のソース図、PDF p.26、#130](/docs/rockchip-isp30-color-optimization/assets/en-p26-figure3.webp)

*英語のソース図、PDF p.26、#130.*

<!-- Source EN PDF p.26, block 131 -->

JSON の autoExtPara.probCalcDis の構造に相当

<!-- Source EN PDF p.26, block 132 -->

| 名前 | 説明 |
|---|---|
| proDis_THL | グラフの距離閾値 disTHL は値範囲 [0-4] をとります |
| proDis_THH | グラフの距離閾値 disTHH は範囲 [0-4] を取ります |

<!-- Source EN PDF p.26, block 133 -->

![英語版のソース図、PDF p.26、#133](/docs/rockchip-isp30-color-optimization/assets/en-p26-figure4.webp)

*英語のソース図、PDF p.26、#133.*

```text
probLV_i
```

<!-- Source EN PDF p.26, block 134 -->

② シーンの明るさ確率パラメータ

<!-- Source EN PDF p.26, block 135 -->

屋外タイプの光源の確率は pout であり、図 4-14 の輝度 - pout 曲線から計算されます。

<!-- Source EN PDF p.26, block 136 -->

屋内タイプの光源は、ピン = 1 出力の確率があります。

<!-- Source EN PDF p.26, block 137 -->

PD50 = max(pout、ピン) などの厳密に区別できない光源

<!-- Source EN PDF p.27, block 138 -->

![英語版のソースコード、PDF p.27、#138](/docs/rockchip-isp30-color-optimization/assets/en-p27-figure1.webp)

*英語のソース図、PDF p.27、#138.*

<!-- Source EN PDF p.27, block 139 -->

対応するJSONのパラメータは次のとおりです。

<!-- Source EN PDF p.27, block 140 -->

| 名前 | 説明 |
|---|---|
| autoExtPara.probCalcLv.outdoorLumaValThLow | 周囲の明るさは、図outdoorTHLの境界線は値範囲0-255000を取ります |
| autoExtPara.probCalcLv.outdoorLumaValThHigh | 周囲の明るさは、図outdoorTHHの境界線は値範囲0-255000を取ります |
| autoPara.lightSources.doorType | 光源が屋内か屋外かに関係なく、光源が異なれば構成も異なります1 屋内を意味します2 屋内と屋外の間を意味します3 屋外を意味します |

<!-- Source EN PDF p.27, block 141 -->

![英語版のソースコード、PDF p.27、#141](/docs/rockchip-isp30-color-optimization/assets/en-p27-figure2.webp)

*英語のソース図、PDF p.27、#141.*

```text
probWP_i
```

<!-- Source EN PDF p.27, block 142 -->

③シーン白色点数確率パラメータ

<!-- Source EN PDF p.27, block 143 -->

JSON の autoExtPara.probCalcWp の構造に相当

<!-- Source EN PDF p.27, block 144 -->

| 名前 | 説明 |
|---|---|
| wpNumPercTh | 光源の白色点数が少ない場合 wpNumPercThtotalPixel 、およびすべての光源の白点の数への白いポイントの数の比率はより少しです wpNumPercTh2 、光源の白色点の数の確率は0です、どこ totalPixel = の高さのwight/ ds_w/ds_h 、イメージの幅および高さは横および縦方向の多数の下見本抽出ですwight、高さです ds_w, ds_h , respectivelyThe 値の範囲は 0-1 です |
| wpNumPercTh2 | 同上 |

<!-- Source EN PDF p.28, block 145 -->

#### 2.2.13 WBGain色適応調整 {#2213-wbgain-color-adaptation-adjustment}

<!-- Source EN PDF p.28, block 146 -->

JSON の autoExtPara.chrAdpttAdj の構造に対応する時間に推奨されません。

<!-- Source EN PDF p.28, block 147 -->

| 名前 | 説明 |
|---|---|
| 有効にする | ホワイト バランス補正された画像は、人間の目で認識される色の見え方と可能な限り一致しており、有効値は 0 または 1 (無効または有効であることを意味します) です。 |
| laCalcFactor | さまざまな明るさでの色順応を制御する係数。デフォルト値は 40 です。 |
| targetGain | wbgain を使用して光源を特徴付け、色の見え方を調整すると、光源の下で 0 ～ 4 の値の範囲に調整されます。デフォルト値は d50 ホワイト バランス ゲインです。 |

<!-- Source EN PDF p.28, block 148 -->

#### 2.2.14 WBGain 範囲制限 {#2214-wbgain-range-limit}

<!-- Source EN PDF p.28, block 149 -->

![英語版のソースコード、PDF p.28、#149](/docs/rockchip-isp30-color-optimization/assets/en-p28-figure1.webp)

*英語のソース図、PDF p.28、#149.*

<!-- Source EN PDF p.28, block 150 -->

上記の図に示されている赤線で囲んだ部分に白いバランスの利益を制限します。abscissaは相対的な色温度であり、座標は光源の特性である色のレンダリングの索引です。JSONのautoExtPara.wbGainClipの構造に相当します

<!-- Source EN PDF p.29, block 151 -->

| 名前 | 説明 |
|---|---|
| 有効にする | 色温度範囲制限の有効値は 0 または 1 で、無効または有効を意味します。 |
| CCT | 図上の囲み領域に対応するドット CCT 座標の上下の境界は、同じ CCT サンプリング座標値 [1000-10000] を使用します。 |
| cri_bound_up | 対応するプロットの境界線は、対応するプロットの点で、すなわち、cri0>=-cri_bound_upです。そうしないと、値は-1〜1です。 |
| cri_bound_low | グラフに囲まれた対応する領域の上位境界線の cri コンポーネントは cri0<=cri_bound_low 値 -1 から 1 |
| cct_len/cri_bound_up_len/cri_bound_low_len | cct_len、cri_bound_up_len、cri_bound_low_lenはそれぞれ、それぞれ、cct、cri_bound_up、cri_bound_lowの長さに対応し、これらの3は等しくなければならない |

<!-- Source EN PDF p.29, block 152 -->

また、屋外光源の最小色温度は、JSON の autoExtPara.wbGainDaylightClip の構造に対応する制限することができます。

<!-- Source EN PDF p.29, block 153 -->

| 名前 | 説明 |
|---|---|
| 有効にする | 屋外最小色温度制限の有効値は 0 または 1、つまり無効または有効です。 |
| outdoor_cct_min | 屋外の最低色温度に制限はありません |

<!-- Source EN PDF p.29, block 154 -->

wbGainClip.eanble = 1の場合、シーンは(cct0, cri0)、cct0が左(右)境界を超えた場合、出力cct0は左(右)境界の値に設定することを強制します。 cri0`<-cri_bound_up, the output is cri0=-cri_bound_up; If cri0 >`cri_bound_lowなら、出力はcri0=cri_bound_lowです。

<!-- Source EN PDF p.29, block 155 -->

もし wbGainDaylightClip.enable= 1 とシーンが屋外シーンの場合、cct0 >outdoor_cct_min の出力 cct0=outdoor_cct_min です。

<!-- Source EN PDF p.29, block 156 -->

#### 2.2.15 WBGainの色相調整 {#2215-wbgain-hue-adjustment}

<!-- Source EN PDF p.29, block 157 -->

JSON の autoExtPara.wbGainAdjust の構造に相当

<!-- Source EN PDF p.30, block 158 -->

| 名前 | 説明 |
|---|---|
| 有効にする | トーン調整有効の値は 0 または 1 で、無効、有効を意味します。 |
| lutAll | 異なる周囲の明るさを異なる出力色温度計で設定可能 |
| lutAll_len | 色温度テーブルの数を指定します |
| lutAll.lumaValue | 周囲の明るさの範囲は0～255000です。 |
| lutAll.ct_grid_num | 入力色温度テーブルの色温度のサンプリング点数に制限はありません |
| lutAll.ct_in_range | 入力色温度テーブルの色温度の範囲はこれに限定されません。 |
| lutAll.cri_grid_num | 入力色温度テーブルの演色評価数のサンプリング点数に制限はありません |
| lutAll.cri_in_range | 入力色温度テーブルの演色評価数の範囲は限定されません |
| lutAll.ct_out | 以下のツール インターフェイスの図に示すように、各ドットの ct 値は左から右 (トーンは冷たいものから暖かいもの)、つまり、小さいものから大きいものまでの CT 値の範囲は 0 ～ 255000 です。 |
| lutAll.cri_out | 以下のツール インターフェイスの図に示すように、各ドットの CRI は下から上 (色相は紫から緑) です。つまり、マイナスからプラスの CRI は次のように制限されません。 |
| lutAll.ct_in_range_len/ lutAll.cri_in_range_len/lutAll.cri_out_len/lutAll.cri_out | 同等でlutAll.ct_grid_num*lutAll.cri_grid_numである次のツールインタフェース図の2Dメッシュのポイントの数を表します |

<!-- Source EN PDF p.30, block 159 -->

現在の JSON バージョンのツールは調整機能をサポートしていません。

<!-- Source EN PDF p.30, block 160 -->

温度がct_outに調整されていない場合、cri_outに対応する2Dグリッドは以下に示され、ct_in_rangeおよびcri_in_rangeによって指定された長方形の領域は、それぞれ水平方向と垂直方向のct_grid_numとcri_grid_num間隔でサンプルされ、サンプリングポイントは、次の図の点に対応しています。 ct_outは、すべての点のct座標を保存し、cri_outは、すべての点の点の座標を保存します。

<!-- Source EN PDF p.31, block 161 -->

![英語版のソース図、PDF p.31、#161](/docs/rockchip-isp30-color-optimization/assets/en-p31-figure1.webp)

*英語のソース図、PDF p.31、#161.*

<!-- Source EN PDF p.31, block 162 -->

全体的なカラー スタイルを調整するには:

<!-- Source EN PDF p.31, block 163 -->

(1) 色温度 2000k で色調を暖めたい場合は、下図のように CT Line Only モード調整テーブルを選択し、cct=2000 の任意のドット付近にマウスを移動し、クリックして右にドラッグします。適用後、入力は 2000k ～ 2391k ですが、すべて 2391k に調整されます。

<!-- Source EN PDF p.31, block 164 -->

![英語版のソース図、PDF p.31、#164](/docs/rockchip-isp30-color-optimization/assets/en-p31-figure2.webp)

*英語のソース図、PDF p.31、#164.*

<!-- Source EN PDF p.31, block 165 -->

(2) すべてのカラートーンをクールダウンしたい場合は、以下に示すように CT Line Only モード調整テーブルを選択し、異なる CCT のドットのいずれかの上にマウスを移動し、すべてのカラートーンが左に移動するまでクリックして左にドラッグします。

<!-- Source EN PDF p.32, block 166 -->

![英語版のソースコード、PDF p.32、#166](/docs/rockchip-isp30-color-optimization/assets/en-p32-figure1.webp)

*英語のソース図、PDF p.32、#166.*

<!-- Source EN PDF p.32, block 167 -->

(3) CRI トーン 0.5 をすべて紫色にしたい場合は、CRILine ONLY モードを選択して以下に示すようにテーブルを調整し、CRI=0.5 の任意のドットの近くにマウスを移動し、クリックして下にドラッグします。上にドラッグすると、緑がかった色になります。

<!-- Source EN PDF p.32, block 168 -->

![英語版のソースコード、PDF p.32、#168](/docs/rockchip-isp30-color-optimization/assets/en-p32-figure2.webp)

*英語のソース図、PDF p.32、#168.*

<!-- Source EN PDF p.32, block 169 -->

色調調整効果は次のとおりです（中央が元の画像で、上下左右にそれぞれ緑、紫、青、赤の色調が表示されます）

<!-- Source EN PDF p.33, block 170 -->

![英語版のソースコード、PDF p.33、#170](/docs/rockchip-isp30-color-optimization/assets/en-p33-figure1.webp)

*英語のソース図、PDF p.33、#170.*

<!-- Source EN PDF p.33, block 171 -->

さらに、2D テーブルは他のシーンに影響を与えることなく、ローカルの wbgain を簡単に調整できます。このとき、フリー モードを選択して任意の方向に調整し、配置されている長方形の 4 つの頂点の座標を移動して出力 wbgain を調整できます。

<!-- Source EN PDF p.33, block 172 -->

#### 2.2.16 wbGainオフセット {#2216-wbgain-offset}

<!-- Source EN PDF p.33, block 173 -->

JSON の autoExtPara.wbGainOffset の構造に相当

<!-- Source EN PDF p.33, block 174 -->

| 名前 | 説明 |
|---|---|
| 有効にする | イネーブル スイッチの値は 0 または 1 で、これはイネーブルなしおよびイネーブルなしを意味します。 |
| オフセット | 対応するR GR GB Bチャネルのオフセット範囲は、wbgainとオフセットの追加によって決定されます。つまり、wbgainの範囲とオフセットは\[0,4](ISP21)で、wbgainとオフセットの範囲は[0,8]の範囲です(その他) |

<!-- Source EN PDF p.33, block 175 -->

#### 2.2.17 リモザイクセンサーの設定 {#2217-remosaic-sensor-configuration}

<!-- Source EN PDF p.33, block 176 -->

センサーの生の他の形態が補間によって生のベイアに変換されるとき、それは最初にwbgain効果を乗じる必要があり、そして逆のwbgain計算はありません、現在のawbアルゴリズムで使用される構成に適応するために、JSONのautoExtPara.remosaicCfgの構造に対応します

<!-- Source EN PDF p.34, block 177 -->

| 名前 | 説明 |
|---|---|
| 有効にする | イネーブル スイッチの値は 0 または 1 です。これは、イネーブルではなくベイヤー配列がイネーブルになっているセンサーをイネーブルにする必要がないことを意味します。 |
| sensorWbGain | R GR GB B チャネル値範囲に対応する、補間によって乗算された wbgain については、センサーのドキュメントを参照してください。 |
| applyInvWbGainEnable | 生の awb 統計の前に、逆の wbgain を切り替えるかどうか、つまり sensorWbGain 値 0 または 1 で区切って、有効化されていないことを意味します。 |

<!-- Source EN PDF p.34, block 178 -->

#### 2.2.18 WBGゲイン平滑化 {#2218-wbgain-smoothing}

<!-- Source EN PDF p.34, block 179 -->

前のフレーム(wbGainDampFactor)の白いバランスの利益の体重を計算し、前のフレームと現在のフレームのwbgainを重くすることによってwbgainの変更の滑らかさを実現するために使用されています。あなたがwbgain安定性を調整したい場合は、dFMin、dFMaxを増加させますが、収束の速度は遅くなります;あなたがconvergence速度を上げる場合はdFMin、dFMaxを低下させますが、それからwbgainはジャンプするかもしれません。

<!-- Source EN PDF p.34, block 180 -->

wbGainDampFactor 計算ロジックは、wbGainDampFactor が、周囲の明るさが小さいと変化すると dFMax で安定しています。そして、wbGainDampFactor は、周囲の明るさが突然変化する際の dFMin 方向に近づいています。つまり、現在のフレームの重みが増加し、wbgain は環境の変化をできるだけ長く維持し、コンバージェンスプロセスを加速させます。特定のコードは以下の通りです。

<!-- Source EN PDF p.34, block 181 -->

```text
if (varianceLuma > LvVarTh) {
*wbGainDampFactor -= dFStep;
}
else {
*wbGainDampFactor += dFStep;
}
if (*wbGainDampFactor < dFMin) {
*wbGainDampFactor = dFMin;
}
else if (*wbGainDampFactor > dFMax) {
*wbGainDampFactor = dFMax;
}
```

<!-- Source EN PDF p.34, block 193 -->

JSON の autoExtPara.dampFactor の構造に相当

<!-- Source EN PDF p.35, block 194 -->

| 名前 | 説明 |
|---|---|
| dFStep | wbGainDampFactorの変更のステップ サイズは0-1からの範囲です |
| dFMin | wbGainDampFactorの最小値は0-1の範囲です |
| dFMax | wbGainDampFactorの最大値が0-1からの範囲 |
| LvIIRサイズ | 周囲の明るさを 0 ～ 255 の範囲で数フレーム記録します。 |
| LvVarTh | wbGainDampFactorが0-255000の範囲の周囲の発光境界を変えたいかどうかを判断するために使用されます |

<!-- Source EN PDF p.35, block 195 -->

#### 2.2.19 その他 {#2219-other}

<!-- Source EN PDF p.35, block 196 -->

##### 2.2.19.1 許容誤差 {#22191-tolerance}

<!-- Source EN PDF p.35, block 197 -->

wbgain の更新を制御するために使用され、異なる周囲の明るさ (lumaValue) の下で異なるしきい値 (toleranceValue) を設定できます。複数のフレームにわたって AWB ポリシーによって計算されたホワイト バランス ゲインの差 (すべてのチャネル) の平均がこのしきい値より小さい場合、wbgain は前のフレームの値を使用します。ここで、フレーム数はweightForNightGainCalc_len によって設定されます。 JSONのautoExtPara.toleranceの構造に相当

<!-- Source EN PDF p.35, block 198 -->

| 名前 | 説明 |
|---|---|
| lumaValue | 周囲の明るさ、値範囲[0-255000]は、後で設定するlumaValueMatrixを参照します |
| toleranceValue | しきい値、値の範囲 [0-1] |
| lumaValue_len/toleranceValue_len | 等しい、対応する構成の数には無制限の値の範囲があります |

<!-- Source EN PDF p.35, block 199 -->

##### 2.2.19.2 runInterval {#22192-runinterval}

<!-- Source EN PDF p.35, block 200 -->

いくつかのフレームごとに自動白色バランスをコントロールするために使用されます。異なるフレーム時間(intervalValue)は、異なる周囲の明るさ(lumaValue)で構成できます。 JSON の autoExtPara.runInterval の構造に相当

<!-- Source EN PDF p.36, block 201 -->

| 名前 | 説明 |
|---|---|
| lumaValue | 周囲の明るさ、値範囲[0-255000]は、後で設定するlumaValueMatrixを参照します |
| intervalValue | フレーム数、値の範囲 [0-255] |
| lumaValue_len/intervalValue_len | 等しい、対応する構成の数には無制限の値の範囲があります |

<!-- Source EN PDF p.36, block 202 -->

##### 2.2.19.3 lumaValueMatrix {#22193-lumavaluematrix}

<!-- Source EN PDF p.36, block 203 -->

JSON の autoExtPara.lumaValueMatrix の配列に相当

<!-- Source EN PDF p.36, block 204 -->

| 名前 | 説明 |
|---|---|
| lumaValueMatrix | 周囲の明るさは 15 のレベルに分割されており、各レベルの周囲の明るさの開始値の範囲は 0 ～ 300000 です。 |

<!-- Source EN PDF p.36, block 205 -->

##### 2.2.19.4 ホワイトバランス収束判定 {#22194-white-balance-convergence-judgment}

<!-- Source EN PDF p.36, block 206 -->

JSON で成る autoExtPara.converged の構造に相当

<!-- Source EN PDF p.36, block 207 -->

| 名前 | 説明 |
|---|---|
| varThforUnDamp | 白いバランスのとれたしきい値;白いバランスの収束は、いくつかのフレーム内のAWBポリシーによって計算された白バランスの利益(すべてのチャネル)の違いの平均の平均が閾値varThforUnDamp未満であり、いくつかのフレーム内のスムーズな白バランスの利益(すべてのチャネル)の平均的な違いはvarThforDamp未満であると考えられます。 フレーム番号は0.0-1の範囲でweightForNightGainCalc_len構成によって指定されます。推奨値は0.066です。 |
| varThforDamp | パラメータの意味と範囲は推奨値0.03と同じです。 |

<!-- Source EN PDF p.36, block 208 -->

##### 2.2.19.5 ボックス、大ボックス、添付ボックス内の白点の選択パラメータ {#22195-selection-parameters-for-white-dots-in-the-box-large-box-and-attachment-box}

<!-- Source EN PDF p.36, block 209 -->

JSON の autoExtPara.xyRegionStableSelection ノードに相当

<!-- Source EN PDF p.37, block 210 -->

| 名前 | 説明 |
|---|---|
| 有効にする | 中ボックス、大フレーム、追加の白いドットボックスは、安定した結果で機能スイッチを選択します |
| xyTypeListSize | xyRegionSize と LvVarTh は、最終結果としてより多くの投票でマーク、xyTypeListSize フレームの結果を安定させるために使用され、LvIIRsize (WBGain Smoothing 参照) フレーム内の周囲の明るさの分散は、varianceLumaTh よりも少なく、マーキーの結果は更新されません。つまり、前のフレームでどのボックスが使用されているか、このボックスは次の値に使用されます。 |
| varianceLumaTh | 上の行の説明を参照してください。値の範囲は 0 ～ 1000 です。 |
| wpNumTh | 周囲の明るさに応じて変化する構成を構成し、そこからしきい値が線形補間されます。 |
| wpNumTh.lumaValue | 周囲の明るさ。値の範囲は 0 ～ 255000 です。 |
| wpNumTh.forBigType | 値範囲0-100000とforBigType/100000*totalPixelの白点数が比較されます |
| wpNumTh.forExtraType | 実際の白点数とforExtraType/100000*totalPixelは値範囲0-100000と比較されます |

<!-- Source EN PDF p.37, block 211 -->

xyRegionSize = 0 または varianceLumaTh= 0 は、各フレームに現在のフレーム情報に対応するマーキー結果を適用します。

<!-- Source EN PDF p.37, block 212 -->

```text
if(number of white dots in the middle frame> forBigType/100000*totalPixel){
Then the white point for calculating wbgain comes from the middle box
}else{
The white point for calculating wbgain comes from the large box
if(The number of white dots in the large box<=forExtraType/100000*totalPixel && The total number of white dots in the accessory white dot box > 0){
The white point for calculating wbgain comes from the additional white point box}
}
```

<!-- Source EN PDF p.37, block 219 -->

集中:

<!-- Source EN PDF p.37, block 220 -->

(1) wbgain 計算の白色点が追加白色点ボックスから取得される場合、「パーティション戦略計算 WBGain」セクションのパラメーターは無効です。

<!-- Source EN PDF p.38, block 221 -->

### 2.3 校正 {#23-calibration}

<!-- Source EN PDF p.38, block 222 -->

#### 2.3.1 AWB キャリブレーションの基礎 {#231-awb-calibration-fundamentals}

<!-- Source EN PDF p.38, block 223 -->

主に、XY、UV、YUVのRawの白色点条件、単純なカラーアルゴリズムパラメータ、および標準光源下でのホワイトバランスゲインを校正します。

<!-- Source EN PDF p.38, block 224 -->

#### 2.3.2 AWB キャリブレーション生図の要件 {#232-awb-calibration-raw-diagram-requirements}

<!-- Source EN PDF p.38, block 225 -->

RAW画像を収集する場合は、以下の環境を準備する必要があります。

<!-- Source EN PDF p.38, block 226 -->

①装備：X-rite 24カラーカード、ライトボックス

<!-- Source EN PDF p.38, block 227 -->

② カラーカード内の最も明るい白ブロックの最大値が[150-240]になるように露出パラメータを調整します。この範囲では明るいほど良いです。

<!-- Source EN PDF p.38, block 229 -->

③カラーカードが画像の1/9以上を占める

<!-- Source EN PDF p.38, block 230 -->

A、CWF、D50、D65、D75、HZ、TL84 光源の下の x rite 24 カラー カードを撃つと、解体の回路図は次のとおりです。

<!-- Source EN PDF p.38, block 231 -->

![英語版のソースコード、PDF p.38、#231](/docs/rockchip-isp30-color-optimization/assets/en-p38-figure1.webp)

*英語のソース図、PDF p.38、#231.*

<!-- Source EN PDF p.38, block 232 -->

#### 2.3.3 AWBキャリブレーションツールのインターフェースの説明 {#233-description-of-the-interface-of-the-awb-calibration-tool}

<!-- Source EN PDF p.38, block 233 -->

(1)AWBメインインターフェース図

<!-- Source EN PDF p.39, block 234 -->

![英語版のソースコード、PDF p.39、#234](/docs/rockchip-isp30-color-optimization/assets/en-p39-figure1.webp)

*英語のソース図、PDF p.39、#234.*

<!-- Source EN PDF p.39, block 235 -->

(2) キャリブレーションの際、主に UV および XY ドメインの白色点境界と YUV ドメインの TH 値が調整されます。

<!-- Source EN PDF p.39, block 236 -->

![英語版のソースコード、PDF p.39、#236](/assets/localized/figures/en/014c46032e77018a6696.webp)

*英語のソース図、PDF p.39、#236.*

<!-- Source EN PDF p.40, block 237 -->

![英語版のソースコード、PDF p.40、#237](/docs/rockchip-isp30-color-optimization/assets/en-p40-figure1.webp)

*英語のソース図、PDF p.40、#237.*

<!-- Source EN PDF p.40, block 238 -->

UV および XY ドメインでの白色点間隔を調整するための操作手順 a) 座標系でマウスを使用して白色点条件の隅をドラッグして、位置と白色点間隔を調整します。 b) 座標系で、マウスを空の領域上でドラッグすることで白色点間隔全体をドラッグできます。 c) スクロール ホイールを使用してズームインおよびズームアウトします。

<!-- Source EN PDF p.40, block 239 -->

(3) [WPC 範囲の除外] パネルを使用して、非白色ポイントおよび追加の明るい白色ポイント間隔を追加できます。

<!-- Source EN PDF p.40, block 240 -->

(4) 「AWB Main Interface」の「AWB Simulaton」ボタンをクリックすると、以下のインターフェースがポップアップ表示されます。 AWB シミュレーションは、生のプロット上の白点を検出し、白点のゲインと数をカウントするために使用されます。

<!-- Source EN PDF p.40, block 241 -->

![英語版のソースコード、PDF p.40、#241](/docs/rockchip-isp30-color-optimization/assets/en-p40-figure2.webp)

*英語のソース図、PDF p.40、#241.*

<!-- Source EN PDF p.41, block 242 -->

① LoadImage Raw 画像をインポートすると、下図のように白色点情報が出力されます。異なる光源の白色点は異なる色で表示されます。中央と大きいボックスの白色点の数 RGain と BGain が Detected WP Number、RGain、BGain の 3 つのテキスト ボックスに表示されます。

<!-- Source EN PDF p.41, block 243 -->

![英語版のソースコード、PDF p.41、#243](/docs/rockchip-isp30-color-optimization/assets/en-p41-figure1.webp)

*英語のソース図、PDF p.41、#243.*

<!-- Source EN PDF p.41, block 244 -->

② 画像内の任意の場所 (黒い矢印の部分) をクリックすると、UV ドメインの白色点条件インターフェイスと XY ドメイン条件インターフェイス (小さな黒い四角形) にマッピングされます。これは、ポイントが白色点の間隔内にあるかどうかを確認するのに便利です。同時に、その点の R G B U V X Y RGain BGain (赤枠部分) が表示され、yuv 領域にマッピングされた各光源の後の you と th および標準白色点からの偏差距離 (緑のボックス部分の 3 列に相当)

<!-- Source EN PDF p.41, block 245 -->

![英語版のソースコード、PDF p.41、#245](/docs/rockchip-isp30-color-optimization/assets/en-p41-figure2.webp)

*英語のソース図、PDF p.41、#245.*

<!-- Source EN PDF p.42, block 246 -->

![英語版のソースコード、PDF p.42、#246](/docs/rockchip-isp30-color-optimization/assets/en-p42-figure1.webp)

*英語のソース図、PDF p.42、#246.*

<!-- Source EN PDF p.42, block 247 -->

#### 2.3.4 AWB キャリブレーション手順 {#234-awb-calibration-steps}

<!-- Source EN PDF p.42, block 248 -->

(1) BLC と LSC のキャリブレーションは AWB キャリブレーション中に完了する必要があります

<!-- Source EN PDF p.42, block 249 -->

(2) クリック ロード 未加工ファイル A、CWF、D50、D65、D75、HZ、TL84 の下の未加工地図を輸入するために(これらの7つの光源の未加工イメージを目盛り付けることを推薦します)

<!-- Source EN PDF p.42, block 250 -->

(3) 「Find Chart」をクリックしてカラーカードを特定します。

<!-- Source EN PDF p.42, block 251 -->

![英語版のソースコード、PDF p.42、#251](/docs/rockchip-isp30-color-optimization/assets/en-p42-figure2.webp)

*英語のソース図、PDF p.42、#251.*

<!-- Source EN PDF p.42, block 252 -->

① ブロック1、ブロック6、ブロック19、ブロック20の順にクリックします。

<!-- Source EN PDF p.42, block 253 -->

② FindChart をクリックすると、以下に示すように、すべてのライトのカラー カード パッチが一括識別されます (最後の光源の白色点検出結果を表示)

<!-- Source EN PDF p.43, block 254 -->

![英語版のソースコード、PDF p.43、#254](/docs/rockchip-isp30-color-optimization/assets/en-p43-figure1.webp)

*英語のソース図、PDF p.43、#254.*

<!-- Source EN PDF p.43, block 255 -->

3 ドロップダウンメニューから他の光源を選択して、色のブロック認識の正しいさを確認し、TL84の最後の部分だけが少し右にあることを見つけてください。この時点では、それだけを別々に再検出し、TL84の色カードパッチが正しく識別されるまで、ソリッドモードの1つを[Remit]ステップ12で選択する必要があります。

<!-- Source EN PDF p.43, block 256 -->

![英語版のソースコード、PDF p.43、#256](/docs/rockchip-isp30-color-optimization/assets/en-p43-figure2.webp)

*英語のソース図、PDF p.43、#256.*

<!-- Source EN PDF p.43, block 257 -->

④「保存」をクリックすると識別が完了します。

<!-- Source EN PDF p.43, block 258 -->

(4) [Calibrate] をクリックして、次の初期白色点条件とその他のパラメータを取得します。

<!-- Source EN PDF p.44, block 259 -->

![英語版のソースコード、PDF p.44、#259](/docs/rockchip-isp30-color-optimization/assets/en-p44-figure1.webp)

*英語のソース図、PDF p.44、#259.*

<!-- Source EN PDF p.44, block 260 -->

![英語版のソースコード、PDF p.44、#260](/docs/rockchip-isp30-color-optimization/assets/en-p44-figure2.webp)

*英語のソース図、PDF p.44、#260.*

| ライト | U0 | U1 | U2 | U3 | U4 | U5 |
|---|---|---|---|---|---|---|
| A | 50 | 54 | 70 | 78 | 110 | 142 |
| CWF | 50 | 54 | 70 | 78 | 110 | 142 |
| D50 | 50 | 54 | 70 | 78 | 110 | 142 |
| D65 | 50 | 54 | 70 | 78 | 110 | 142 |
| D75 | 50 | 54 | 70 | 78 | 110 | 142 |
| HZ | 50 | 54 | 70 | 78 | 110 | 142 |
| TL84 | 50 | 54 | 70 | 78 | 110 | 142 |

| ライト | Th0 | Th1 | Th2 | Th3 | Th4 | Th5 |
|---|---|---|---|---|---|---|
| A | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| CWF | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| D50 | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| D65 | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| D75 | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| HZ | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| TL84 | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |

<!-- Source EN PDF p.44, block 261 -->

(5) AWB Simulaton をクリックして、A、CWF、D50、D65、D75、HZ、TL84 の白いポイント検出の正確さを点検するために未加工プロットを輸入して下さい

<!-- Source EN PDF p.44, block 262 -->

(6) 各光源下でのカラーカードの白色点検出をより正確にするために、UV ドメインまたは XY ドメインのボックス、または YUV の TH を変更します。

<!-- Source EN PDF p.45, block 263 -->

(7) 「保存」をクリックします。

<!-- Source EN PDF p.45, block 264 -->

(8) 各光源の白色点検出が妥当になるまで、(5) ～ (7) を繰り返します。

<!-- Source EN PDF p.45, block 265 -->

(9) 注意事項：

<!-- Source EN PDF p.45, block 266 -->

①白色点がボックスの内側、白色以外の点がボックスの外側になるように境界を調整します（通常はできません）

<!-- Source EN PDF p.45, block 267 -->

② すべての黒体軌跡上の光源の中枠で囲まれた区間は x 方向に連続しています (3 つの線種は 3 つのサイズのボックスを表し、現在のバージョンには小さなボックスはありません)

<!-- Source EN PDF p.45, block 268 -->

エラーのデモンストレーション (下の矢印で示すように、大きなボックスの間隔は連続していますが、中央のボックスの間には隙間があります):

<!-- Source EN PDF p.45, block 269 -->

![英語版のソースコード、PDF p.45、#269](/docs/rockchip-isp30-color-optimization/assets/en-p45-figure1.webp)

*英語のソース図、PDF p.45、#269.*

<!-- Source EN PDF p.45, block 270 -->

正しいデモンストレーション:

<!-- Source EN PDF p.45, block 271 -->

![英語版のソースコード、PDF p.45、#271](/docs/rockchip-isp30-color-optimization/assets/en-p45-figure2.webp)

*英語のソース図、PDF p.45、#271.*

<!-- Source EN PDF p.45, block 272 -->

③ A および Hz 光源は、XY ドメインの Y 方向にさらにコンパクトにでき、d50 d65XY ドメインは Y 方向に緩和できます。

<!-- Source EN PDF p.45, block 273 -->

4 同じ色温度の光源によって封じられた中型および大きいフレーム間隔はyの方向(CWFおよびTL84)で連続しています

<!-- Source EN PDF p.45, block 274 -->

⑤ UV 領域で囲まれた区間ではすべての光源が切断されていない

<!-- Source EN PDF p.45, block 275 -->

⑥ 異なる光源境界は重なり合うことができますが、XY 空間と UV 空間で同時に重なり合うことはできません。

<!-- Source EN PDF p.45, block 276 -->

⑦ XY空間を基準にUV空間を分割し白点以外を除外する

<!-- Source EN PDF p.45, block 277 -->

丸で囲んだ D75 光源の 7 番目のブロックが Hz の範囲にある場合、白色点として認識されます。

<!-- Source EN PDF p.46, block 278 -->

![英語版のソースコード、PDF p.46、#278](/docs/rockchip-isp30-color-optimization/assets/en-p46-figure1.webp)

*英語のソース図、PDF p.46、#278.*

<!-- Source EN PDF p.46, block 279 -->

再調整後、D75 光源の 7 番目のブロック B は、xy および UV 空間上で同じ光源に存在せず、白色点として認識されません。

<!-- Source EN PDF p.46, block 280 -->

![英語版のソースコード、PDF p.46、#280](/docs/rockchip-isp30-color-optimization/assets/en-p46-figure2.webp)

*英語のソース図、PDF p.46、#280.*

<!-- Source EN PDF p.46, block 281 -->

⑧ 非白色点が XY と UV の白色点間隔に入る場合は、YUV 領域の TH を小さくするか、非白色点間隔を大きくすることで除外することもできます。

<!-- Source EN PDF p.46, block 282 -->

⑨ 白色点が XY と UV の白色点間隔に入っているのに白色点にならない場合は、輝度範囲を超えて除外されているか、非白色点範囲に入っているか、TH 未満で YUV 領域の白色点間隔に入っていない可能性があります。

<!-- Source EN PDF p.46, block 283 -->

#### 2.3.5 AWB キャリブレーションパラメータの検証 {#235-verification-of-awb-calibration-parameters}

<!-- Source EN PDF p.46, block 284 -->

校正された図は、回転時に導入され、白色点検出が行われます。これにより、見逃しの検出速度を低く抑え、誤解釈率を適切に低減します。

<!-- Source EN PDF p.46, block 285 -->

最終的な白色点条件:

<!-- Source EN PDF p.47, block 286 -->

![英語版のソースコード、PDF p.47、#286](/docs/rockchip-isp30-color-optimization/assets/en-p47-figure1.webp)

*英語のソース図、PDF p.47、#286.*

<!-- Source EN PDF p.47, block 287 -->

ホワイトスポットテストの結果は次のとおりです。

<!-- Source EN PDF p.47, block 288 -->

ライト

<!-- Source EN PDF p.47, block 289 -->

![英語版のソースコード、PDF p.47、#289](/docs/rockchip-isp30-color-optimization/assets/en-p47-figure2.webp)

*英語のソース図、PDF p.47、#289.*

<!-- Source EN PDF p.47, block 290 -->

CWF:

<!-- Source EN PDF p.48, block 291 -->

![英語版のソースコード、PDF p.48、#291](/docs/rockchip-isp30-color-optimization/assets/en-p48-figure1.webp)

*英語のソース図、PDF p.48、#291.*

<!-- Source EN PDF p.48, block 292 -->

D50

<!-- Source EN PDF p.48, block 293 -->

![英語版のソースコード、PDF p.48、#293](/docs/rockchip-isp30-color-optimization/assets/en-p48-figure2.webp)

*英語のソース図、PDF p.48、#293.*

<!-- Source EN PDF p.48, block 294 -->

D65

<!-- Source EN PDF p.49, block 295 -->

![英語版のソースコード、PDF p.49、#295](/docs/rockchip-isp30-color-optimization/assets/en-p49-figure1.webp)

*英語のソース図、PDF p.49、#295.*

<!-- Source EN PDF p.49, block 296 -->

D75

<!-- Source EN PDF p.49, block 297 -->

![英語版のソースコード、PDF p.49、#297](/docs/rockchip-isp30-color-optimization/assets/en-p49-figure2.webp)

*英語のソース図、PDF p.49、#297.*

<!-- Source EN PDF p.49, block 298 -->

HZ

<!-- Source EN PDF p.50, block 299 -->

![英語版のソースコード、PDF p.50、#299](/docs/rockchip-isp30-color-optimization/assets/en-p50-figure1.webp)

*英語のソース図、PDF p.50、#299.*

<!-- Source EN PDF p.50, block 300 -->

TL84

<!-- Source EN PDF p.50, block 301 -->

![英語版のソースコード、PDF p.50、#301](/docs/rockchip-isp30-color-optimization/assets/en-p50-figure2.webp)

*英語のソース図、PDF p.50、#301.*

<!-- Source EN PDF p.50, block 302 -->

### 2.4 FAQ のターゲティング {#24-faq-targeting}

<!-- Source EN PDF p.50, block 303 -->

ホワイトバランス異常の問題を解決するには、通常、ログを取得して生データを取得して原因を分析し、ホワイトポイント条件を変更するかポリシーパラメータを変更することで解決する必要があります。

<!-- Source EN PDF p.50, block 304 -->

##### 2.4.0.1 ログを取得して分析する {#2401-capture-logs-and-analyze}

<!-- Source EN PDF p.50, block 305 -->

デバッグに使用する awb ログは persist_camera_engine_log=0x2ff4 をエクスポートします。

<!-- Source EN PDF p.51, block 306 -->

###### 2.4.0.1.1 A の解釈 {#24011-interpretation-of-a}

<!-- Source EN PDF p.51, block 307 -->

##### 2.4.0.2 AWB ログの解釈 (例としてシリアル ポートまたは ADB 出力ログを取り上げます) {#2402-awb-log-interpretation-take-serial-port-or-adb-printed-log-as-an-example}

<!-- Source EN PDF p.51, block 308 -->

###### 2.4.0.2.1 (1) 制御およびモードログ {#24021-1-control-and-mode-log}

<!-- Source EN PDF p.51, block 309 -->

![英語版のソースコード、PDF p.51、#309](/docs/rockchip-isp30-color-optimization/assets/en-p51-figure1.webp)

*英語のソース図、PDF p.51、#309.*

読みやすいスクリーンショットのテキストの転写。ソースのトリミングは再構築されません。

```text
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:1979: AwbInitV201: (enter)
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:2040: AwbInitV201: (exit)
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:2070: AwbPrepareV201: (enter)
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:2148: hdr_working_mode(0), remosaic_cfg.enable (0)
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:2149: AwbPrepareV201: (exit)
[AWB]:XCAM INFO (1782) rk_aiq_awb_itf.cpp:102: ---------------------------------------------frame_id (-1)---------------------------------------------
[AWB]:XCAM DEBUG rk_aiq_awb_algo_v201.cpp:2469: AwbReconfigV201: byPass: 0  mode( 0-manual 1-auto):1
[AWB]:XCAM INFO (1782) rk_aiq_awb_itf.cpp:250: processing awb_gain_algo (1.905082,1.000000,1.000000,1.978512)
[AWB]:XCAM INFO (1782) rk_aiq_awb_itf.cpp:102: ---------------------------------------------frame_id (0)---------------------------------------------
```

<!-- Source EN PDF p.51, block 310 -->

0 の hdr_working_mode は、現在通常モードになっていることを示します。そうしないと HDR モードです。

<!-- Source EN PDF p.51, block 311 -->

byPass は、ホワイトバランス補正が有効になっていることを示します。1 の値では、ホワイトバランス補正が有効でないことを示しています。

<!-- Source EN PDF p.51, block 312 -->

モード 0 は、現在の手動ホワイト バランス モードがアクティブであることを示し、値 1 は、現在の自動ホワイト バランス モードが現在のホワイト バランス モードであることを示します。

<!-- Source EN PDF p.51, block 313 -->

frame_idはフレームIDです

<!-- Source EN PDF p.51, block 314 -->

awb_gain_algo このモジュールの最終出力のwbgainを処理

<!-- Source EN PDF p.51, block 315 -->

###### 2.4.0.2.2 (2)輸出の awb のログのレベル persist_camera_engine_log=0x2ff2 は一般的な問題のローカリゼーションのために使用することができます {#24022-2the-awb-log-level-of-export-persist_camera_engine_log0x2ff2-can-be-used-for-general-problem-localization}

<!-- Source EN PDF p.51, block 317 -->

![英語版のソースコード、PDF p.51、#317](/docs/rockchip-isp30-color-optimization/assets/en-p51-figure2.webp)

*英語のソース図、PDF p.51、#317.*

読みやすいスクリーンショットのテキストの転写。ソースのトリミングは再構築されません。

```text
2: ---------------------------------------------frame_id (1)---------------------------------------------
68: ***1th calculate wbgain***
52: AwbGainClip, Input CCT : 5800.018555, CRI : -0.124677
09: AwbGainClip, Output CCT : 5800.018555, CRI : -0.124677
09: AwbGainAdjust2, Input CCT : 5800.018555, CRI : -0.124677
50: AwbGainAdjust2, Output CCT : 5800.018066, CRI : -0.124677
3:
7: wbgain_s5(after damping)(rggb):(2.146030,1.000000,1.000000,2.072558), awbConverged(0) ,LVValue(6054), WPType(3),df(0.75), frameChoose(0)
0: WPNo(normal,big):(203,208),valid wp number in standard light(187), valid wp number in extra light(0),
2: select white point range type (0-normal xy range,1-big xy range, 3-extra light) : 0, runInterval(0),tolerance(0.000000)
41:
0: processing awb_gain_algo (2.146030,1.000000,1.000000,2.072558)
```

<!-- Source EN PDF p.51, block 318 -->

AwbGainClip 入力と出力は、それぞれ wbgain 範囲に制限された入力と出力の CCT と CRI です。

<!-- Source EN PDF p.51, block 319 -->

AwbGainAdjust2入力と出力のトーン調整された入力と出力の CCT と CRI。

<!-- Source EN PDF p.51, block 320 -->

wbgain_s5は、一般的に処理awb_gain_algoと等しいスムーズなwbgainに等しく、awbConverged0または1はそれぞれ、AWBの無変換および収束である。

<!-- Source EN PDF p.51, block 321 -->

LVValue は周囲の明るさです。

<!-- Source EN PDF p.51, block 322 -->

WPType は、ポリシー パーティション内の間隔に対応します。

<!-- Source EN PDF p.51, block 323 -->

df は現在のスムージング係数 wbGainDampFactor です

<!-- Source EN PDF p.51, block 324 -->

frameChooseはそれぞれ0 1 2で、短尺、中型、および長いフレームがAWBハードウェア統計のための入力として使用されることを示します;

<!-- Source EN PDF p.51, block 325 -->

WPNo は中および大のボックス内の白色点の数です。

<!-- Source EN PDF p.51, block 326 -->

標準ライトの VAILD WP 数は、すべての光源の有効な白色点の数です。

<!-- Source EN PDF p.51, block 327 -->

[白色点範囲の選択] タイプ 0 1 は、現在の白色点統計がそれぞれ中ボックスと大ボックスに基づいていることを示します。

<!-- Source EN PDF p.51, block 328 -->

runIntervalは、実行するフレームの数です

<!-- Source EN PDF p.51, block 329 -->

wbgain に対する許容誤差による分散変化がこの値より小さい場合、wbgain は更新されません

<!-- Source EN PDF p.52, block 330 -->

###### 2.4.0.2.3 (3) AWB のログレベルは白い点の状態および戦略問題の位置のために使用できる persist_camera_engine_log=0x2ff3 を輸出しています {#24023-3the-awb-log-level-is-export-persist_camera_engine_log0x2ff3-which-can-be-used-for-white-spot-conditions-and-strategy-problem-positioning}

<!-- Source EN PDF p.52, block 332 -->

![英語版のソースコード、PDF p.52、#332](/docs/rockchip-isp30-color-optimization/assets/en-p52-figure1.webp)

*英語のソース図、PDF p.52、#332.*

読みやすいスクリーンショットのテキストの転写。ソースのトリミングは再構築されません。

```text
tf.cpp:102: ---------------------------------------------frame_id (91)---------------------------------------------
om1.cpp:868: ***91th calculate wbgain***
om2.cpp:352: AwbGainClip, Input CCT : 6534.665527, CRI : -0.122040
p:389: AwbGainClip wb gain clip, because current cri(-0.122040)< upper bound cri(-0.120000)
p:407: AwbGainClip, wbgain_s3 (rggb) (2.319863,1.000000,1.000000,1.746177)
om2.cpp:409: AwbGainClip, Output CCT : 6534.665527, CRI : -0.120000
om2.cpp:609: AwbGainAdjust2, Input CCT : 6534.665527, CRI : -0.120000
p:649: AwbGainAdjust2, wbgain_s4(2.319863,1.000000,1.000000,1.746177)
om2.cpp:650: AwbGainAdjust2, Output CCT : 6534.664551, CRI : -0.120000
p:847: Global CCT:6524.882812,CCRI:-0.119850,valid:1
p:860: ill:D65 prob: 0.923094, CCT:6514.593750, CCRI:-0.121243, valid:1
p:860: ill:D75 prob: 0.076906, CCT:6775.584961, CCRI:-0.131615, valid:1
p:860: ill:A prob: 0.000000, CCT:0.000000, CCRI:0.000000, valid:0
p:860: ill:CWF prob: 0.000000, CCT:4577.164551, CCRI:-0.118429, valid:1
201.cpp:43:
201.cpp:47: wbgain_s5(after damping)(rggb):(2.317371,1.000000,1.000000,1.750428), awbConverged(1) ,LVValue(1498), WPType(3),df(0.90), frameChoose(0)
201.cpp:50: WPNo(normal,big):(12374,12429),valid wp number in standard light(12282), valid wp number in extra light(0),
201.cpp:52: select white point range type (0-normal xy range,1-big xy range, 3-extra light) : 0, runInterval(0),tolerance(0.000000)
p:63: temporalDefaultGain for wbGainType3 (rggb):(1.327034,1.000000,1.000000,3.314321), weight (0.000000)
p:65: wbGainType1 (rggb):(0.000000,0.000000,0.000000,0.000000)
p:67: wbGainType3(rggb):(2.321654,1.000000,1.000000,1.747155)
p:70: wbgain_s1 (mix wbGainType1 and wbGainType3 ) :(2.321654,1.000000,1.000000,1.747155) is updated (1), weight of wbGainType3
p:108: A:
p:112:      stategy_result.gain (rggb):(0.000000,0.000000,0.000000,0.000000)
p:114:      prob_total(0.000000),prob_dis(0.056154),prob_LV(0.142857),prob_WPNO(0.000000)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(0.000000,0.000000) WPNo(0)
p:132:      type1: gain (rg,bg):(0.000000,0.000000) WPNo(0)
p:108: CWF:
p:112:      stategy_result.gain (rggb):(1.846224,1.000000,1.000000,2.610467)
p:114:      prob_total(0.000000),prob_dis(0.148655),prob_LV(0.142857),prob_WPNO(0.000000)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(1.846224,2.610467) WPNo(18)
p:132:      type1: gain (rg,bg):(1.860870,2.614064) WPNo(20)
p:108: D50:
p:112:      stategy_result.gain (rggb):(2.087728,1.000000,1.000000,2.081820)
p:114:      prob_total(0.000000),prob_dis(0.207562),prob_LV(0.142857),prob_WPNO(0.000000)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(2.087728,2.081820) WPNo(74)
p:132:      type1: gain (rg,bg):(2.092266,2.077117) WPNo(78)
p:108: D65:
p:112:      stategy_result.gain (rggb):(2.316112,1.000000,1.000000,1.755642)
p:114:      prob_total(0.923094),prob_dis(0.216764),prob_LV(0.142857),prob_WPNO(0.923058)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(2.316112,1.755642) WPNo(11337)
p:132:      type1: gain (rg,bg):(2.316112,1.755642) WPNo(11337)
p:108: D75:
p:112:      stategy_result.gain (rggb):(2.388181,1.000000,1.000000,1.645277)
p:114:      prob_total(0.076906),prob_dis(0.216654),prob_LV(0.142857),prob_WPNO(0.076942)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(2.388181,1.645277) WPNo(945)
p:132:      type1: gain (rg,bg):(2.389237,1.646780) WPNo(994)
p:108: Hz:
```

<!-- Source EN PDF p.52, block 333 -->

統計タイプ0から:awb_gain_algoの最終処理に利益をあげて下さい 次のステップ:

<!-- Source EN PDF p.52, block 334 -->

type0: ゲイン ==> stategy_result.gain ==> wbGainType1+wbGainType3 ==> wbgain_s1 ==> wbgain_s3 (AwbGainClipの後で) ==> wbgain_s4 (AwbGainAdjust、tonalの調節の後で、) ==> wbgain_s5 (damp、 滑らかになるの後で=> awb_gain_algoを処理する

<!-- Source EN PDF p.52, block 335 -->

①

<!-- Source EN PDF p.52, block 336 -->

![英語版のソースコード、PDF p.52、#336](/docs/rockchip-isp30-color-optimization/assets/en-p52-figure2.webp)

*英語のソース図、PDF p.52、#336.*

読みやすいスクリーンショットのテキストの転写。ソースのトリミングは再構築されません。

```text
: Global
: CCT:4342.158203,CCRI:0.072367

: ill:A prob: 0.372926
: CCT:3058.074463,CCRI:0.034103

: ill:D50 prob: 0.369272
: CCT:5710.621582,CCRI:0.096392

: ill:TL84 prob: 0.233994
: CCT:4246.391602,CCRI:0.107421

: ill:CWF prob: 0.014538
: CCT:4403.761719,CCRI:-0.060823
```

<!-- Source EN PDF p.52, block 337 -->

この情報は、シーンの色温度を特徴付けるために使用されます。補助情報のみです。グローバルは包括的な色温度です。WBGain の計算に含まれる最初のいくつかの光源の確率と色温度をリストします。

<!-- Source EN PDF p.52, block 338 -->

wbGainType3および重量のための2 temporalDefaultGain、それぞれtemporalDefaultGainおよびwbGainType3の重量

<!-- Source EN PDF p.52, block 339 -->

3 wbGainTepType1はWpType1によって計算されるWBGainです

<!-- Source EN PDF p.53, block 340 -->

4 wbGainType3はWpType3によって計算されるWBGainであり、wbWeightType3は重量です(WpType1の重量は1-wbWeightType3です)

<!-- Source EN PDF p.53, block 341 -->

5 wbgain_s1および重量はそれぞれwbGainTepType1およびwbGainType3の重量であり、wbGainType3

<!-- Source EN PDF p.53, block 342 -->

6 stategy_result.gainは各光源の下のWBGainです

<!-- Source EN PDF p.53, block 343 -->

7 prob_total (0.372926)、prob_dis (0.151197)、prob_LV (0.142857)、prob_WPNO (0.383987)はそれぞれ各光源の総確率、間隔の確率、明るさの確率および白いポイント番号の確率を印付けます

<!-- Source EN PDF p.53, block 344 -->

8つの空間的利益(rggb) :(1.745900、1.000000、1.000000、1.824126)、統計的な利益のweigth (1.000000)はそれぞれ各光源のdayGain (policy WBGain)を表します、統計的な白いポイントのWBGain出力の確率に基づいて各光源は、戦略の確率は1です - 統計的な利益のweigth

<!-- Source EN PDF p.53, block 345 -->

⑨ type0: Gain (rg,bg):(1.287584,2.843158) WPNo(7707) はホワイトバランスゲインと中央のボックスでカウントされる白色点の数です。

<!-- Source EN PDF p.53, block 346 -->

⑩ type1: ゲイン (rg,bg):(1.291619,2.862351) WPNo(8557) は、ホワイト バランス ゲインと大ボックスによってカウントされる白色点の数です。

<!-- Source EN PDF p.53, block 347 -->

#### 2.4.1 ログから問題を特定する {#241-locate-the-problem-from-the-log}

<!-- Source EN PDF p.53, block 348 -->

① WPNo の値が小さく、実際のシーンに白点がある場合は、白点条件を再調整する必要があります

<!-- Source EN PDF p.53, block 349 -->

② 各光源の統計ゲイン重みが 1 であるか、ポリシーゲインの影響を受けているかを確認します。

<!-- Source EN PDF p.53, block 350 -->

3 wbWeightType3の重量が1であるかどうか点検して下さい:

<!-- Source EN PDF p.53, block 351 -->

シーンが少ない白点がある場合、wbGainType3は実際の色温度とより一貫性のある場合があります。WP_THLとWP_THHは現在のシーンをWpType3に分割する必要があります

<!-- Source EN PDF p.53, block 352 -->

その他の場合は、前の 2 つのポイントを参照して調整を説明してください。

<!-- Source EN PDF p.53, block 353 -->

#### 2.4.2 RAW を取得してシミュレートする {#242-grab-raw-and-simulate}

<!-- Source EN PDF p.53, block 354 -->

白色点の状態を再調整する必要がある場合、またはログに問題がない場合は、白色点検出シミュレーション用の生のマップをキャプチャし、各光源の下で白色点の統計を表示する必要があります。

<!-- Source EN PDF p.53, block 355 -->

##### 2.4.2.1 (1) 例1 {#2421-1-example-1}

<!-- Source EN PDF p.53, block 356 -->

右側は問題のシーン、左側は白色点の状態を再調整したスクラッチ チャートの効果です。

<!-- Source EN PDF p.54, block 357 -->

![英語版のソースコード、PDF p.54、#357](/docs/rockchip-isp30-color-optimization/assets/en-p54-figure1.webp)

*英語のソース図、PDF p.54、#357.*

<!-- Source EN PDF p.54, block 358 -->

手順:

<!-- Source EN PDF p.54, block 359 -->

①図1を掴む

<!-- Source EN PDF p.54, block 360 -->

② RKISPCalibrationTool を開き、json ファイルをインポートします

<!-- Source EN PDF p.54, block 361 -->

③ 以前の標準光源下でのカラーカードの白色ブロックと非白色ブロックの分布を参照するには、Raw Files を再ロードしてキャリブレーションに使用したすべての図をインポートし、FindChart をクリックしてカラーカードの認識を完了します。Calibrate をクリックせずに、Draw WPC From IQ Param をクリックして白色点条件をインポートし、カラーカードのカラーパッチ分布を表示する必要があります。

<!-- Source EN PDF p.54, block 362 -->

![英語版のソースコード、PDF p.54、#362](/docs/rockchip-isp30-color-optimization/assets/en-p54-figure2.webp)

*英語のソース図、PDF p.54、#362.*

<!-- Source EN PDF p.54, block 363 -->

④ AWB シミュレーション インターフェイスで [画像の読み込み] をクリックして生の図 1 をインポートすると、以下に示すように、画像と白色点の検出結果がインターフェイス上で同時に更新されます。

<!-- Source EN PDF p.55, block 364 -->

![英語版のソースコード、PDF p.55、#364](/docs/rockchip-isp30-color-optimization/assets/en-p55-figure1.webp)

*英語のソース図、PDF p.55、#364.*

<!-- Source EN PDF p.55, block 365 -->

白い点がほとんど確認されず、グラフが実際に暗いことがわかります。以下に示すように、同様に丸で囲まれた灰色の領域が白い点として検出されるはずです。

<!-- Source EN PDF p.55, block 366 -->

![英語版のソースコード、PDF p.55、#366](/docs/rockchip-isp30-color-optimization/assets/en-p55-figure2.webp)

*英語のソース図、PDF p.55、#366.*

<!-- Source EN PDF p.55, block 367 -->

⑤画像上の灰色の部分をクリックし、

<!-- Source EN PDF p.55, block 368 -->

マッピングされたポイントが XY と UV の白色点間隔内にあるかどうかを確認します。そうでない場合は、白色点条件を調整して間隔内に収まるようにする必要があります。

<!-- Source EN PDF p.55, block 369 -->

AWB Simulatonインターフェイスは、このケースが、あなたが適切に限界範囲の範囲をリラックスできるならば、それは範囲から外であるかどうかを確認するためにJSONで設定されたlimitRangeと比べなければならない点のR G BとYの値を表示します。 特に暗くて特に明るいポイントは、ノイズやチャネルの飽和の影響を受けているため、それらのRgain Bgainは実際のものから逸脱します、したがって、これは取引する必要があります。

<!-- Source EN PDF p.55, block 370 -->

limitRangeの範囲内にあると、XYとUVの白色点範囲にあるが、白い点として認識されていない場合、YUVのTHを確認し、ポイントのthはAWB Simulatonインターフェイスに表示され、YUVのTHを調整するためのインターフェースでこの値を参照してください。

<!-- Source EN PDF p.56, block 371 -->

⑥調整後、AWB インターフェースの「保存」をクリックし、AWB シミュレーションインターフェースの「シミュレーション実行」をクリックして再シミュレーションします。

<!-- Source EN PDF p.56, block 372 -->

XYとUVの白色点範囲を変更した後の白色点検出は次のようになり、異常なホワイトバランスの問題を解決します。

<!-- Source EN PDF p.56, block 373 -->

![英語版のソースコード、PDF p.56、#373](/docs/rockchip-isp30-color-optimization/assets/en-p56-figure1.webp)

*英語のソース図、PDF p.56、#373.*

<!-- Source EN PDF p.56, block 374 -->

##### 2.4.2.2 (2) 例2（シミュレーションツールインターフェースのアップグレード） {#2422-2-example-2-simulation-tool-interface-upgrade}

<!-- Source EN PDF p.56, block 375 -->

###### 2.4.2.2.1 の RAWをオンラインで入手(未サポート) {#24221-a-get-raw-online-not-supported-yet}

<!-- Source EN PDF p.56, block 376 -->

ツールとボードを接続した後、「オンライン イメージを取得」をクリックしてオンライン イメージを取得し、シミュレーション結果をインターフェイスに自動的に更新することで、例 1 に比べてデバッグ プロセスが簡素化されます。その他のデバッグ手順については、例 1 の④⑤⑥を参照してください。

<!-- Source EN PDF p.57, block 377 -->

![英語版のソースコード、PDF p.57、#377](/docs/rockchip-isp30-color-optimization/assets/en-p57-figure1.webp)

*英語のソース図、PDF p.57、#377.*

<!-- Source EN PDF p.57, block 378 -->

注: 取得済みのオンラインマップは、suffix .dat2 でツールのルートディレクトリに格納されます(例: awbinput_rgb_w2880_h1616_ds1_fr1453492.dat2)。 このインターフェイスの画像を読み込むと、この形式のファイルをインポートすることもできます。

<!-- Source EN PDF p.57, block 379 -->

###### 2.4.2.2.2 の b. ミドルフレームのホワイトポイント、大型ボックスのホワイトポイント、追加ボックスのポイント、および除外ボックス内のポイントの表示をサポート {#24222-b-support-viewing-white-points-in-the-middle-frame-white-points-in-the-large-box-points-in-the-additional-box-and-points-in-the-excluded-box}

<!-- Source EN PDF p.57, block 381 -->

インターフェイスのこれらのボタンに対応する、中央フレーム、大きなボックスの白いポイント、追加のボックスのポイント、および除外ボックスのポイントをホワイトポイントで表示できます! [image-202355764517001] (Rockchip_color_optimization_guide_isp2x_pngimage-202354517001.png)

<!-- Source EN PDF p.57, block 382 -->

###### .4.2.2.3 c. . 全WBGAINを計算する {#24223-c-calculate-the-total-wbgain}

<!-- Source EN PDF p.57, block 383 -->

! [image-20232655238824] (Rockchip_color_optimization_guide_isp2x_pngimage-20232655238824.png)

<!-- Source EN PDF p.57, block 384 -->

最終的な WBGAIN は、各光源の白色点の重み付けに基づいて計算されますが、実際のアルゴリズムには他の戦略部分があるため、実際のアルゴリズムとは異なります。上図に示すように、中フレームの白ドットの数は 38125 で、wbgain は (1.549, 1.665)、大フレームの白ドットの数は 38742 で、wbgain は (1.548, 1.666) です。

<!-- Source EN PDF p.57, block 385 -->

赤い部分を編集して重みに影響を与えることができ、WP 番号が変更され、右側の確率が自動的に更新され、統計行の対応するデータも更新されます。

<!-- Source EN PDF p.57, block 386 -->

###### 2.4.2.2.4 d. BLC-LSC-WB-CCM-GAMMA効果のオフラインシミュレーション {#24224-d-offline-simulation-of-blc-lsc-wb-ccm-gamma-effect}

<!-- Source EN PDF p.57, block 387 -->

この機能は、AWB デバッグのガイドとしてさまざまな WB ゲインの効果を表示するのに使用したり、LSC デバッグのガイドとして LSC のさまざまな光源を適用した場合の効果を表示したり、RAW 画像に異常があるかどうかを確認したりするために使用できます。

<!-- Source EN PDF p.58, block 388 -->

![英語版のソースコード、PDF p.58、#388](/docs/rockchip-isp30-color-optimization/assets/en-p58-figure1.webp)

*英語のソース図、PDF p.58、#388.*

<!-- Source EN PDF p.58, block 389 -->

[Run Simulator2] ボタンをクリックして、blc-lsc-wb-ccm-gamma の効果を取得します。アプリケーションの BLC LSC CCM ガンマ データは JSON から取得され、キャリブレーション インターフェイスのログ ウィンドウに出力されます。

<!-- Source EN PDF p.59, block 390 -->

![英語版のソースコード、PDF p.59、#390](/docs/rockchip-isp30-color-optimization/assets/en-p59-figure1.webp)

*英語のソース図、PDF p.59、#390.*

読みやすいスクリーンショットのテキストの転写。ソースのトリミングは再構築されません。

```text
Width: 2560
Height: 1440
Bits: 10 bit
Bayer: BGGR
->Info: Load JsonIQ normal: day
->INFO: load
sc4336_OT01_40IRC_F16.json
successfully.
->INFO(AWB): init uv/xy wpc ok.
->INFO(AWB): use D65 CCM parameter.
->INFO(AWB): ccmMatrix:1.3683,-0.3732
,0.0049
->INFO(LSC): Raw Image loaded
successfully.
->Info: Load JsonIQ normal: day
->INFO: load
sc4336_OT01_40IRC_F16.json
successfully.
->INFO(AWB): init uv/xy wpc ok.
->INFO(AWB): use TL84 CCM parameter.
->INFO(AWB): ccmMatrix:1.2447,-0.2877
,0.0429
->INFO(AWB): Raw Image loaded
successfully.
->INFO(AWB): Load
rkisp_sc4336_D75_2560_1440_10bpp_1.80x
_0.0400s_normal_normL_single_104803899
.raw successfully
->INFO(AWB): BlcValue(12bit)= 254 ,254
,254 ,254
->INFO(AWB): D75 use D50 LSC
parameter.
->INFO(AWB): R:2246 ,1970 ,1760 ,1607
->INFO(AWB): Gr:2211 ,1901 ,1702 ,1578
->INFO(AWB): Gb:2264 ,1942 ,1757 ,1626
->INFO(AWB): B:2197 ,1979 ,1747 ,1625
->INFO(AWB): D75 use A CCM parameter.
->INFO(AWB): ccmMatrix:1.2380,-0.7220
,0.4840
```

<!-- Source EN PDF p.59, block 391 -->

適用される wbgain は中央のボックスの wbgain から取得されます。wbgain を直接編集し、[Run Simulator2] をクリックしてシミュレーション結果を更新できます。

<!-- Source EN PDF p.59, block 392 -->

##### 2.4.2.3 (3) 例 3 (YUV TH 調整図) {#2423-3-example-3-yuv-th-tuning-schematic}

<!-- Source EN PDF p.59, block 393 -->

この例では、白点の検出漏れが yuv th の不適切な構成によって引き起こされているかどうかを確認するには、次の手順を実行します。

<!-- Source EN PDF p.59, block 394 -->

ａ．現在の光源を決定します。その点の XY ドメインと UV ドメイン間の光源間隔によって決定されます。

<!-- Source EN PDF p.59, block 395 -->

b. AWB シミュレーター インターフェイスから、光源の対応する行の距離が TH より大きいかどうかを確認し、そうである場合は次のようにします。

<!-- Source EN PDF p.60, block 396 -->

光源の行のどの列がYUV条件のUに対応するかを確認し、対応する列のth値を増やします

<!-- Source EN PDF p.60, block 397 -->

具体的な操作は以下の通りです。

<!-- Source EN PDF p.60, block 398 -->

下図に示すように、カラーカードの 22 ブロックは白色点として完全には認識されず、このとき D65 光源下での距離 > th (0.3125>0.1875) によって解析が行われます。

<!-- Source EN PDF p.60, block 399 -->

![英語版のソースコード、PDF p.60、#399](/docs/rockchip-isp30-color-optimization/assets/en-p60-figure1.webp)

*英語のソース図、PDF p.60、#399.*

<!-- Source EN PDF p.60, block 400 -->

また、この点は、u1(54) と u2(70) の間に位置する D65 光源の下の u 60 にマッピングされているため、対応する th1 および th2 のしきい値を次のように調整でき、白点検出結果から修正の方向を確認できます。

<!-- Source EN PDF p.60, block 401 -->

![英語版のソースコード、PDF p.60、#401](/docs/rockchip-isp30-color-optimization/assets/en-p60-figure2.webp)

*英語のソース図、PDF p.60、#401.*

<!-- Source EN PDF p.60, block 402 -->

集中:

<!-- Source EN PDF p.60, block 403 -->

yuv th を使用して非白色点を削除する場合、操作手順は上記と同様ですが、この時点でしきい値が減少する点が異なりますが、白色点認識が影響を受けないように注意してください。

<!-- Source EN PDF p.60, block 404 -->

#### 2.4.3 特別な問題の例 {#243-examples-of-special-issues}

<!-- Source EN PDF p.60, block 405 -->

(1) Web カメラ アプリケーションでホワイト バランスを自然光モードに設定すると、自動ホワイト バランスがオンになりません。

<!-- Source EN PDF p.60, block 406 -->

ログを見ると、現在のモード=1がマニュアルモードであることがわかります。

<!-- Source EN PDF p.60, block 407 -->

![英語版のソースコード、PDF p.60、#407](/docs/rockchip-isp30-color-optimization/assets/en-p60-figure3.webp)

*英語のソース図、PDF p.60、#407.*

読みやすいスクリーンショットのテキストの転写。ソースのトリミングは再構築されません。

```text
[09:51:39.57935][AWB]:XCAM DEBUG rk_aiq_awb_algo_v200.cpp:2795: AwbReConfigV200: byPass: 0  mode:1
```

<!-- Source EN PDF p.60, block 408 -->

ホワイトバランスモードを変更するとこの問題が解決します

<!-- Source EN PDF p.61, block 409 -->

(2) キャリブレーション中に、HZ A 光の下での白点の分布が集中していないことが判明しました。

<!-- Source EN PDF p.61, block 410 -->

![英語版のソースコード、PDF p.61、#410](/docs/rockchip-isp30-color-optimization/assets/en-p61-figure1.webp)

*英語のソース図、PDF p.61、#410.*

<!-- Source EN PDF p.61, block 411 -->

実際の影響は以下の通りで、ホワイトバランスが正しく行われていません

<!-- Source EN PDF p.61, block 412 -->

![英語版のソースコード、PDF p.61、#412](/docs/rockchip-isp30-color-optimization/assets/en-p61-figure2.webp)

*英語のソース図、PDF p.61、#412.*

<!-- Source EN PDF p.61, block 413 -->

その後のテストで、赤外フィルターが不適合のため近赤外帯域がカットされなかったことが判明し、赤外フィルターを交換することで解決しました。

<!-- Source EN PDF p.61, block 414 -->

(3) CC モジュールの光源が前後に振動し、色が振動していると推定されます。

<!-- Source EN PDF p.61, block 415 -->

![英語版のソースコード、PDF p.61、#415](/docs/rockchip-isp30-color-optimization/assets/en-p61-figure3.webp)

*英語のソース図、PDF p.61、#415.*

読みやすいスクリーンショットのテキストの転写。ソースのトリミングは再構築されません。

```text
Find result - 143 hits
Line 5698: [00:02:57.712232][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.262492,0.988665, estimation illuminant is D50(2)
Line 5699: [00:02:57.712232][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.262492,0.988665, estimation illuminant is D50(2)
Line 5809: [00:02:57.811349][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.262492,0.988665, estimation illuminant is D50(2)
Line 5810: [00:02:57.811349][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.262492,0.988665, estimation illuminant is D50(2)
Line 5920: [00:02:58.561261][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.267507,0.983502, estimation illuminant is D50(2)
Line 5921: [00:02:58.561261][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.267507,0.983502, estimation illuminant is D50(2)
Line 6031: [00:02:58.155059][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.267507,0.983502, estimation illuminant is D50(2)
Line 6032: [00:02:58.155059][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.267507,0.983502, estimation illuminant is D50(2)
Line 6142: [00:02:58.366345][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6143: [00:02:58.366345][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6253: [00:02:58.465620][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6254: [00:02:58.465620][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6364: [00:02:58.577856][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6365: [00:02:58.577856][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6475: [00:02:58.776105][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.275650,0.975244, estimation illuminant is D65(3)
Line 6476: [00:02:58.776105][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.275650,0.975244, estimation illuminant is D65(3)
Line 6586: [00:02:58.987769][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.279142,0.971930, estimation illuminant is D65(3)
Line 6587: [00:02:58.987769][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.279142,0.971930, estimation illuminant is D65(3)
Line 6697: [00:02:59.85831][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.279142,0.971930, estimation illuminant is D65(3)
Line 6698: [00:02:59.85831][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.279142,0.971930, estimation illuminant is D65(3)
Line 6808: [00:02:59.296966][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 6809: [00:02:59.296966][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 6919: [00:02:59.409406][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 6920: [00:02:59.409406][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 7030: [00:02:59.522048][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 7031: [00:02:59.522048][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 7141: [00:02:59.719781][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.285019,0.966382, estimation illuminant is D65(3)
Line 7142: [00:02:59.719781][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.285019,0.966382, estimation illuminant is D65(3)
Line 7252: [00:02:59.945211][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.287606,0.963857, estimation illuminant is D65(3)
Line 7253: [00:02:59.945211][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.287606,0.963857, estimation illuminant is D65(3)
```

<!-- Source EN PDF p.61, block 416 -->

JSON の許容ノードの値を増やすことにより、wbgain の変化がこの値よりも小さい場合、安定性の目的を達成するために更新されなくなります。この例では、XML のパラメータを次のように変更します。

<!-- Source EN PDF p.62, block 417 -->

```text
<tolerance index="1" type="struct" size="[1 1]">
    <LV index="1" type="double" size="[1 4]">
        [0 64 128 256.0000 ]
    </LV>
    <value index="1" type="double" size="[1 4]">
        [0.05 0.05 0.05 0.05 ]
    </value>
</tolerance>
```

<!-- Source EN PDF p.62, block 418 -->

## 3 ベースカラー調整CCM {#3-base-color-adjustment-ccm}

<!-- Source EN PDF p.62, block 419 -->

### 3.1 機能の説明 {#31-description-of-the-feature}

<!-- Source EN PDF p.62, block 420 -->

センサーのスペクトル分布関数を視覚応答関数と正確に一致させることは難しいため、スペクトル応答のクロスオーバー効果と応答強度を色補正マトリックス (CCM) で補正することで、フロントエンドによってキャプチャされた画像が人間の視覚の色と一致するようにすることができます。

<!-- Source EN PDF p.62, block 421 -->

CCM キャリブレーション ツールは、24 色カードの 3x3 CCM (aij) 事前キャリブレーションをサポートしています。

<!-- Source EN PDF p.62, block 422 -->

![英語版のソースコード、PDF p.62、#422](/docs/rockchip-isp30-color-optimization/assets/en-p62-figure1.webp)

*英語のソース図、PDF p.62、#422.*

```text
[R_CC, G_CC, B_CC]^T = [[a11,a12,a13],[a21,a22,a23],[a31,a32,a33]] * [R_camera,G_camera,B_camera]^T
```

<!-- Source EN PDF p.62, block 423 -->

色温度の異なる複数の CCM グループをサポートし、ISP の実行中に、IQ パラメータで設定されたゲイン ノードに従ってグローバル彩度またはローカル彩度を調整して、CCM マトリックス係数の動的な調整を実現できます。

<!-- Source EN PDF p.62, block 424 -->

![英語版のソースコード、PDF p.62、#424](/docs/rockchip-isp30-color-optimization/assets/en-p62-figure2.webp)

*英語のソース図、PDF p.62、#424.*

```text
[R_CC,G_CC,B_CC]^T = alpha * scale * [[a11-1,a12,a13],[a21,a22-1,a23],[a31,a32,a33-1]] * [R_camera,G_camera,B_camera]^T + [R_camera,G_camera,B_camera]^T
```

<!-- Source EN PDF p.62, block 425 -->

### 3.2 主要パラメータ {#32-key-parameters}

<!-- Source EN PDF p.62, block 426 -->

ISP のパラメータは、IQ json ファイルの ccm_calib ノードにリストされ、json パラメータは自動モードでのみ有効です。

<!-- Source EN PDF p.62, block 427 -->

#### 3.2.1 イネーブル制御とモード選択 {#321-enable-control-and-mode-selection}

<!-- Source EN PDF p.62, block 428 -->

コントロールノード配下

<!-- Source EN PDF p.63, block 429 -->

| パラメータ | 説明 |
|---|---|
| 有効にする | 色補正有効スイッチ、1 は有効を意味します。値は0または1です |
| wbgain_tolerance | 色補正ホワイトバランスゲイン変更許容値：ホワイトバランスゲイン統計値の差がこの閾値よりも小さい場合、ホワイトバランスゲインは色補正の安定条件を満たしているとみなすことができます。値の範囲は 0.0 ～ 1 で、推奨値は 0.3 です。 |
| gain_tolerance | 色補正露出ゲイン変更許容値: 露出ゲイン統計値の差がこの閾値未満の場合、露出ゲインは色補正の安定条件を満たしていると見なされます。値の範囲は 0.0 ～ 1 で、推奨値は 0.5 です。 |

<!-- Source EN PDF p.63, block 430 -->

#### 3.2.2 明るさ・彩度の調整 {#322-brightness-saturation-adjustment}

<!-- Source EN PDF p.63, block 431 -->

lumaCCMノードの下

<!-- Source EN PDF p.63, block 432 -->

##### 3.2.2.1 ピクセルの明るさ関連の彩度調整 {#3221-pixel-brightness-related-saturation-adjustment}

<!-- Source EN PDF p.63, block 433 -->

指定した Y 間隔のピクセルに対して、色補正の強度を調整できます。

<!-- Source EN PDF p.63, block 434 -->

| パラメータ | 説明 |
|---|---|
| RGB2Y_para | RGB から Y までの計算された係数、7 ビット固定小数点値。整数、値の範囲 [0,128]、調整 |
| low_bound_pos_bit | ピクセルの明るさ (Y) - 色補正 (CC) 強度の明るさのしきい値、[0,10] の範囲の整数 |
| y_alpha_curve | ピクセルの明るさの強度 (Y) - 色補正 (CC) の強度 (アルファ)、1024 は強度の 1 倍を意味し、0 は補正なしを意味します、整数、値の範囲 [0, 1024] |

<!-- Source EN PDF p.63, block 435 -->

![英語版のソースコード、PDF p.63、#435](/docs/rockchip-isp30-color-optimization/assets/en-p63-figure1.webp)

*英語のソース図、PDF p.63、#435.*

<!-- Source EN PDF p.64, block 436 -->

図Y-CcAlpha

<!-- Source EN PDF p.64, block 437 -->

##### 3.2.2.2 グローバル彩度調整 {#3222-global-saturation-adjustment}

<!-- Source EN PDF p.64, block 438 -->

gain_alphaScale_curveノードの下

<!-- Source EN PDF p.64, block 439 -->

異なる暴露利益は、ノードgain_alphaScale_curveのパラメータに対応する異なる補正強度スケールに対応します

<!-- Source EN PDF p.64, block 440 -->

| パラメータ | 説明 |
|---|---|
| ゲイン | ゲインスケールの露出ゲインコンポーネント、10 進数、0 より大きい値 |
| スケール | ゲインスケールの補正された強度成分、10進数、値範囲[0,1] |

<!-- Source EN PDF p.64, block 441 -->

#### 3.2.3 自動 CCM パラメータ {#323-automatic-ccm-parameters}

<!-- Source EN PDF p.64, block 442 -->

TuningPara ノードの下

<!-- Source EN PDF p.64, block 443 -->

| パラメータ | 説明 |
|---|---|
| damp_enable | 色補正マトリックス スムージング機能スイッチ、1 はこの機能を使用することを意味します。値は0または1です |

<!-- Source EN PDF p.64, block 444 -->

##### 3.2.3.1 CCM マトリックスの計算方法の選択 {#3231-ccm-matrix-calculation-method-selection}

<!-- Source EN PDF p.64, block 445 -->

CCM モジュールには、次の 2 つの CCM マトリックス計算方法があります。 (1) 標準ホワイト バランス ゲインと、ユークリッド距離が最も小さい光源のホワイト バランス ゲイン統計 CCM パラメータを選択します。 （２）基準ホワイトバランスゲインと各光源のホワイトバランスゲイン統計値との距離確率を重みとしてＣＣＭマトリクスを重み付けし、ＣＣＭマトリクスを算出する。各光源の距離確率確率は次のように計算されます。

![ソースベクトル距離確率式](/docs/rockchip-isp30-color-optimization/assets/en-p64-vector-formulas.webp)

```text
dist = sqrt((Rgain-awbGain[0])^2 * wr + (Bgain-awbGain[1])^2 * wb)
prob = exp(-dist^2 / sigma^2)
```

<!-- Source EN PDF p.64, block 446 -->

$ Rgain が、Bgain$ はホワイトバランスゲインの統計的値です。$ awbGain$$ は、各光源の標準的な白い残高の利益です。 $ $ $ wr、wb $ $ は $ R、B $ $ $ チャネル重量、 $ $ $ sigma $ $ は、すべての光源の $ $ dist の標準的な偏差です。

<!-- Source EN PDF p.64, block 447 -->

illu_estimノードの下

<!-- Source EN PDF p.64, block 448 -->

| パラメータ | 説明 |
|---|---|
| interp_enable | CCM 重み付け計算を有効にします。1 は有効を意味します。値は0または1です |

<!-- Source EN PDF p.65, block 449 -->

##### 3.2.3.2 CCM マトリックスの重み付け計算 {#3232-ccm-matrix-weighting-calculation}

<!-- Source EN PDF p.65, block 450 -->

illu_estimノードの下

<!-- Source EN PDF p.65, block 451 -->

| パラメータ | 説明 |
|---|---|
| default_illu | デフォルトの光源名、各光源の距離確率が等しい場合、デフォルトの光源の CCM パラメータ |
| weightRB | R(G)gain のチャネル重みには次の値が使用されます。 |
| prob_limit | 距離確率の低い限界値で、この値よりも少ない距離確率で光源がCCM行列計算に参加しません。 |
| frame_no | CCM のマトリックスの重く計算のための frame_no フレームの間隔確率平均から取られた滑らかにされたフレームの数 |

<!-- Source EN PDF p.65, block 452 -->

##### 3.2.3.3 CCM による制御パラメータの選択 {#3233-ccm-selects-control-parameters}

<!-- Source EN PDF p.65, block 453 -->

ホワイトバランスゲインに従って、対応する光源のパラメータが自動的に選択され、異なる彩度（sat）CCMに対応する異なる露出ゲイン（ゲイン）を光源の下で設定できます。

<!-- Source EN PDF p.65, block 454 -->

aCcmCofノードの下

<!-- Source EN PDF p.65, block 455 -->

| パラメータ | 説明 |
|---|---|
| 名前 | 光源名 |
| awbGain | 光源に対応する標準ホワイト バランス ゲインはキャリブレーション ツールによって生成され、値は 0 より大きくなります。 |
| minDist | キャリブレーション ツールによって生成された、光源に対応するホワイト バランス ゲイン距離のしきい値は、光源の距離の確率を計算するために使用され、距離がこの値より小さい場合、光源の確率を 1 に設定します。 |
| matrixUsed | CCM |
| 利益を得る | ゲインサットの露出ゲイン成分、10 進数、0 より大きい値 |
| 座った | 0 より大きい値を持つ、gains-sat の飽和成分 (10 進数) |

<!-- Source EN PDF p.66, block 456 -->

##### 3.2.3.4 CCMパラメータ {#3234-ccm-parameters}

<!-- Source EN PDF p.66, block 457 -->

| パラメータ | 説明 |
|---|---|
| 名前 | CCM名 |
| イルミネーション | 光源名 |
| 飽和 | 対応する彩度はキャリブレーション ツールによって生成され、その値は 0 以上です。 |
| ccMatrix | 色補正マトリックス、キャリブレーション ツールによって生成、10 進数、値の範囲 [-8, 7.992] |
| ccOffsets | キャリブレーション ツールによって生成された RGB コンポーネント オフセット、値の範囲 [-4096、4095] |

<!-- Source EN PDF p.66, block 458 -->

### 3.3 CCM 校正 {#33-ccm-calibration}

<!-- Source EN PDF p.66, block 459 -->

「Rockchip_IQ_Tools_Guide_ISP2x_CN」に従ってCCMの口径測定の仕事を完了して下さい。

<!-- Source EN PDF p.66, block 460 -->

#### 3.3.1 RAWデータの取得 {#331-raw-data-acquisition}

<!-- Source EN PDF p.66, block 461 -->

##### 3.3.1.1 校正光源の選択 {#3311-calibration-light-source-selection}

<!-- Source EN PDF p.66, block 462 -->

七つの異なる色温度の光源:D50、D65、D75、A、CWF、HZ、TL84

<!-- Source EN PDF p.66, block 463 -->

##### 3.3.1.2 取得手順 {#3312-acquisition-steps}

<!-- Source EN PDF p.66, block 464 -->

ステップ 1. カラーカードはライトボックスの背景壁の中央に配置され、左右の光源が均一になるようにします。プロジェクトに高い色の要件がある場合は、肌色カードなど、対応する色を隣に配置して効果を確認することもできます。

<!-- Source EN PDF p.66, block 465 -->

ステップ 2. ガンマ適用後のカラーカードの各カラーブロックが露出オーバーにならないように露出を調整します。自動露出を推奨します。

<!-- Source EN PDF p.66, block 466 -->

ステップ 3. 撮影時に、フレーム内のカラーカードの割合が 1/9 になるように被写体距離を調整します。

<!-- Source EN PDF p.66, block 467 -->

#### 3.3.2 校正 {#332-calibration}

<!-- Source EN PDF p.66, block 468 -->

##### 3.3.2.1 手順 {#3321-steps}

<!-- Source EN PDF p.66, block 469 -->

ステップ1。 RAWデータインポートと24色領域の選択については、Rockchip_IQ_Tools_Guide_ISP2x_CNのセクション4.5 "CCMキャリブレーション"を参照してください。

<!-- Source EN PDF p.66, block 470 -->

ステップ2。 校正パラメータの設定

<!-- Source EN PDF p.66, block 471 -->

(1) ガンマの設定: カメラが使用するガンマ カーブを選択します。通常、HDR、ナイトモードをサポートし、カスタマイズもサポートします。

<!-- Source EN PDF p.67, block 472 -->

(2) パッチの重みを設定: 6x4 テーブルでパッチの重みを設定します。パッチの位置はテーブル内の位置に対応します。

<!-- Source EN PDF p.67, block 473 -->

(3) 「Calibrate」ボタンをクリックしてキャリブレーションを行い、CCM を取得します。結果内の修正されたエフェクトまたは色差マップが要件を満たすまで、[キャリブレーション] ページで彩度を手動で調整できます。

<!-- Source EN PDF p.67, block 474 -->

##### 3.3.2.2 色収差チャートの概要 {#3322-introduction-to-chromatic-aberration-charts}

<!-- Source EN PDF p.67, block 475 -->

色差チャートの標準カラーパッチのずれ方向と間隔に応じて、どの成分が異常であるかを次のように分析します。

<!-- Source EN PDF p.67, block 476 -->

(1) カメラのカラーブロックがアイデアのカラーブロックよりも原点から遠い場合、カメラの彩度はアイデアの彩度よりも高くなります。

<!-- Source EN PDF p.67, block 477 -->

(2) カメラのカラーブロックから原点までの距離がアイデアのカラーブロックよりも小さく、カメラの彩度がアイデアのカラーブロックよりも低い

<!-- Source EN PDF p.67, block 478 -->

事例写真:

<!-- Source EN PDF p.67, block 479 -->

![英語版のソースコード、PDF p.67、#479](/docs/rockchip-isp30-color-optimization/assets/en-p67-figure1.webp)

*英語のソース図、PDF p.67、#479.*

<!-- Source EN PDF p.67, block 480 -->

カラーパッチ15(赤ブロック)とカラーブロック14(緑)のカメラの彩度はIDEAよりも低いですが、比較的偏差が小さい部類に属します

<!-- Source EN PDF p.67, block 481 -->

カラー ブロック 13 (青) は紫の方向に紫であり、人間の目でもカラー ブロック 13 が紫であると認識される可能性があるため、このずれは許容されます。

<!-- Source EN PDF p.67, block 482 -->

一般的に、13-15カラーブロックの偏差が大きくないため、主に3色を表現するなど、これらの3色から重ねることもできます。

<!-- Source EN PDF p.67, block 483 -->

13 ～ 15 のカラー ブロックの色かぶり、または他のカラー ブロックがより懸念される場合は、カラー ブロックの重みを増やすことができますが、他のカラー ブロックの色かぶりへの影響に注意してください。

<!-- Source EN PDF p.68, block 484 -->

##### 3.3.2.3 考慮事項 {#3323-considerations}

<!-- Source EN PDF p.68, block 485 -->

(1) 24色領域を識別する際、各カラーブロックの黒枠が選択されていないことを確認してください。

<!-- Source EN PDF p.68, block 486 -->

(2) ガンマ カーブを調整した後、CCM の再調整が必要になる場合があるため、最初にガンマを調整することをお勧めします。

<!-- Source EN PDF p.68, block 487 -->

(3) キャリブレーション マップの明るさが不適切であると、キャリブレーション済み CCM の彩度特性に影響が生じます。明るすぎる RAW アイコンによって決定される CCM 彩度は低く、暗すぎる RAW アイコンによって決定される CCM 彩度は高くなります。

<!-- Source EN PDF p.68, block 488 -->

(4) 客観的指標は次のとおりであることが推奨されますが、プロジェクトごとに異なる場合があり、これらの客観的指標に焦点を当てているわけではありません。

<!-- Source EN PDF p.68, block 489 -->

![英語版のソースコード、PDF p.68、#489](/docs/rockchip-isp30-color-optimization/assets/en-p68-figure1.webp)

*英語のソース図、PDF p.68、#489.*

| 出典・用途 | メトリック | ソースの推奨事項 |
|---|---|---|
| D65（外部） | 色の彩度 | 110-120% |
| D65（外部） | 平均(ΔC) | &lt;10 |
| D65（外部） | 最大(ΔC) | &lt;20 |
| D65（外部） | 平均(ΔE) | &lt;15 |
| TL84 (内部だけ) | 色の彩度 | 110-120% |
| TL84 (内部だけ) | 平均(ΔC) | &lt;10 |
| TL84 (内部だけ) | 最大(ΔC) | &lt;20 |
| TL84 (内部だけ) | 平均(ΔE) | &lt;12 |
| クールホワイト (内部のみ) | 色の彩度 | 110-125% |
| クールホワイト (内部のみ) | 平均(ΔC) | &lt;10 |
| クールホワイト (内部のみ) | 最大(ΔC) | &lt;20 |
| クールホワイト (内部のみ) | 平均(ΔE) | &lt;12 |
| A (内部のみ) | 色の彩度 | 110-120% |
| A (内部のみ) | 平均(ΔC) | &lt;10 |
| A (内部のみ) | 最大(ΔC) | &lt;22 |
| A (内部のみ) | 平均(ΔE) | &lt;12 |

<!-- Source EN PDF p.68, block 490 -->

### 3.4 色調整 {#34-color-adjustment}

<!-- Source EN PDF p.68, block 491 -->

#### 3.4.1 全体の彩度調整 {#341-overall-color-saturation-adjustment}

<!-- Source EN PDF p.68, block 492 -->

##### 3.4.1.1 gain_alphaScale_curveのパラメータを調整する {#3411-adjust-the-parameters-of-the-gain_alphascale_curve}

<!-- Source EN PDF p.68, block 493 -->

スケール値は [0, 1.0] の範囲で適切に調整でき、最終的な色補正の強度に影響します。スケールが小さいほど彩度は低くなり、逆も同様で彩度は高くなります。

<!-- Source EN PDF p.68, block 494 -->

##### 3.4.1.2 ゲインサットの調整 {#3412-adjust-gains-sat}

<!-- Source EN PDF p.68, block 495 -->

SATが小さいほど彩度は低くなり、逆に彩度は高くなります。光源が異なれば、異なるパラメータを調整できます。

<!-- Source EN PDF p.68, block 496 -->

##### 3.4.1.3 飽和度の高い CCM を増やす {#3413-increase-highly-saturated-ccm}

<!-- Source EN PDF p.68, block 497 -->

最初の 2 つのポイントが最大値に調整されても、彩度はまだ十分ではないため、より高い彩度を持つ CCM を再調整する必要があり、gains-sat の最大Sat値を増加した彩度に合わせて調整する必要があります。

<!-- Source EN PDF p.69, block 498 -->

##### 3.4.1.4 暗いピクセルの彩度を下げる {#3414-reduce-the-color-saturation-of-dark-pixels}

<!-- Source EN PDF p.69, block 499 -->

最後の値が1024である必要があることを示す、ダークピクセルの色彩を減らすためにy_alpha_curveの値を下げます。そうしないと、それはイメージの他の明るさの色彩度に影響を及ぼします。

<!-- Source EN PDF p.69, block 500 -->

#### 3.4.2 いくつかの色調整 {#342-some-color-adjustments}

<!-- Source EN PDF p.69, block 501 -->

全体的な彩度の調整が完了していても、色が期待どおりの効果を達成していない場合は、次のように試してください。

<!-- Source EN PDF p.69, block 502 -->

(1) 人間の視覚に合わせて色を調整する必要がある場合、ホワイトバランスが正しいかどうかを確認します。

<!-- Source EN PDF p.69, block 503 -->

(2) コントラストマシンと一致する色を調整する必要がある場合、ホワイトバランスが一致しているかどうかを確認します。

<!-- Source EN PDF p.69, block 504 -->

(3) 比較機と同じ色に調整する必要がある場合は、明るさが近いかどうかを確認してください。

<!-- Source EN PDF p.69, block 505 -->

(4) ホワイトバランスが一貫しているか正しいことが確認され、明るさが近いが、色がまだ期待を満たしていない場合は、目標を達成するために CCM 関連パラメータを調整します。

<!-- Source EN PDF p.69, block 506 -->

##### 3.4.2.1 ホワイトバランスが正しいことを確認する {#3421-confirm-that-the-white-balance-is-correct}

<!-- Source EN PDF p.69, block 507 -->

重要: 白いオブジェクトが色かぶりしているかどうか。

<!-- Source EN PDF p.69, block 508 -->

方法:

<!-- Source EN PDF p.69, block 509 -->

目、ビデオ内の白い物体が白いかどうか。

<!-- Source EN PDF p.69, block 510 -->

画像を取得して、白いブロックの R/G/B コンポーネントが大きく異なるかどうかを確認します。

<!-- Source EN PDF p.69, block 511 -->

##### 3.4.2.2 ホワイトバランスがコンパレータと一致し、調整されていることを確認します。 {#3422-confirm-that-the-white-balance-is-consistent-with-the-comparator-and-adjusted}

<!-- Source EN PDF p.69, block 512 -->

(1) コンパレータのホワイトバランスが正しく、RK の白いオブジェクトの色かぶりが明らかな場合は、まずホワイトバランスモジュールを通じてホワイトバランスをより正確にします。

<!-- Source EN PDF p.69, block 513 -->

(2) コンパレータの白いオブジェクトの色かぶりがより明白で、RK のホワイト バランスが比較的正しい場合、それがコンパレータのホワイト バランス アルゴリズムの欠陥によって引き起こされたのか、コンパレータの異なる色調の好みによって引き起こされたのかを区別する必要があります。トーンの好みが異なる場合は、最初にホワイト バランス モジュールで色相を調整して 2 つの色を一致させるか、Faststone などのツールを使用してコントラスト マシンのトーンを RK と同じに調整します。コンパレータのホワイト バランス アルゴリズムの欠陥が原因である場合は、シーン内の白色点の数を増やすか、イメージを再キャプチャするか、または faststone などのツールを使用してコンパレータのトーンを RK のトーンと同じになるように調整します。

<!-- Source EN PDF p.69, block 514 -->

(3)比較機械の白いバランスのアルゴリズムの欠陥、またはそれが比較機械の異なった色の好みによって引き起こされるかどうかのために比較機械の白い目的の白い目的の色の鋳造物がより明らかであるかどうかを区別する方法

<!-- Source EN PDF p.69, block 515 -->

. . シーンが白いオブジェクトだけを持っていると明るさが適しているならば、コントラストマシンの白または部分的な色は、コントラストマシンがトーン調整をしたため最も可能性が高いです。

<!-- Source EN PDF p.69, block 516 -->

. . それ以外の場合は、比較機械アルゴリズムの欠陥によって引き起こされる。

<!-- Source EN PDF p.70, block 517 -->

##### 3.4.2.3 コンパレータに合わせて明るさを調整する {#3423-adjust-the-brightness-to-match-the-comparator}

<!-- Source EN PDF p.70, block 518 -->

(1) 明るさ関連モジュール（AE、ガンマ、かすみ除去、HDR）を調整して明るさを近づけることにより、一定のギャップを許容します

<!-- Source EN PDF p.70, block 519 -->

(2) または造影機の明るさをRKと同じになるようにfaststoneなどのツールで調整します。

<!-- Source EN PDF p.70, block 520 -->

#### 3.4.3 CCM の調整 {#343-adjust-ccm}

<!-- Source EN PDF p.70, block 521 -->

##### 3.4.3.1 ツールを使用して CCM を再調整する {#3431-recalibrate-the-ccm-with-the-tool}

<!-- Source EN PDF p.70, block 522 -->

24 色カード内の色に最も近いカラー パッチを見つけ、カラー ブロックの重みを増やし、CCM を再調整します。

<!-- Source EN PDF p.70, block 523 -->

ケース:

<!-- Source EN PDF p.70, block 524 -->

下の左側の色差プロットでは、6/18 ブロックのカラー シフトが比較的大きいため、ニュートラル ブロック (ブロック 19 ～ 24) の重みを 0 に設定し、6 番目のブロックを 16 に設定し、18 番目のブロックの重みを 8 に設定できます。さらに、他のカラー ブロックに対する上記の調整の影響を軽減するために、3 つの原色ブロック (13 ～ 15 のカラー ブロック) の重みを次のように設定します。肌色ブロック（2 番目の色ブロック）の重みも 8 に設定され、結果として得られる色差図は右下に示されており、6/18 色ブロックの色かぶりが軽減されます。

<!-- Source EN PDF p.70, block 526 -->

![英語版のソースコード、PDF p.70、#526](/docs/rockchip-isp30-color-optimization/assets/en-p70-figure1.webp)

*英語のソース図、PDF p.70、#526.*

<!-- Source EN PDF p.70, block 527 -->

![英語版のソースコード、PDF p.70、#527](/docs/rockchip-isp30-color-optimization/assets/en-p70-figure2.webp)

*英語のソース図、PDF p.70、#527.*

<!-- Source EN PDF p.70, block 528 -->

##### 3.4.3.2 CCM を手動で調整する {#3432-manually-adjust-the-ccm}

<!-- Source EN PDF p.70, block 529 -->

###### 3.4.3.2.1 RK RGB 値の取得 {#34321-get-the-rk-rgb-value}

<!-- Source EN PDF p.70, block 530 -->

RK マシンを使用して画像を取得し、RK RGB 値を取得します。

<!-- Source EN PDF p.70, block 531 -->

###### 3.4.3.2.2 ターゲットRGB値の取得 {#34322-get-the-target-rgb-value}

<!-- Source EN PDF p.70, block 532 -->

(1) 造影剤がある場合

<!-- Source EN PDF p.70, block 533 -->

コントラストマシンを使用して画像を取得し、目標値を取得しますが、RKの輝度ホワイトバランスに近づける必要があります

<!-- Source EN PDF p.71, block 534 -->

(2) 造影剤がない場合

<!-- Source EN PDF p.71, block 535 -->

faststone などのツールを使用して、色が一致すると予想されるまで RK 取得マップ上の目的の色を調整します。

<!-- Source EN PDF p.71, block 536 -->

![英語版のソースコード、PDF p.71、#536](/docs/rockchip-isp30-color-optimization/assets/en-p71-figure1.webp)

*英語のソース図、PDF p.71、#536.*

<!-- Source EN PDF p.71, block 537 -->

![英語版のソースコード、PDF p.71、#537](/assets/localized/figures/en/74d049e6f97d86f85725.webp)

*英語のソース図、PDF p.71、#537.*

<!-- Source EN PDF p.71, block 538 -->

例: B コンポーネントをターゲット値として調整し、fastone を使用して B チャネルを 17 減算します。右下に示されている緑色が期待される色です。

<!-- Source EN PDF p.71, block 539 -->

![英語版のソースコード、PDF p.71、#539](/docs/rockchip-isp30-color-optimization/assets/en-p71-figure3.webp)

*英語のソース図、PDF p.71、#539.*

<!-- Source EN PDF p.71, block 540 -->

このときの RK の緑の RGB を 64 85 90 と比較すると、ターゲットは 65 86 69 です。CCM を調整して B 成分を減らすと、2 つの緑が近くなることがわかります。

<!-- Source EN PDF p.71, block 541 -->

（3）24色カードの人間の視覚の目標値は次のとおりです。

<!-- Source EN PDF p.72, block 542 -->

![英語版のソースコード、PDF p.72、#542](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure1.webp)

*英語のソース図、PDF p.72、#542.*

| いいえ。 | パッチ | sRGB R | G | B | CIE L* | a* | b* | マンセル・ヒュー | 値/彩度 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 浅黒い肌 | 115 | 82 | 68 | 37.986 | 13.555 | 14.059 | 3年 | 3.7 / 3.2 |
| 2 | 明るい肌 | 194 | 150 | 130 | 65.711 | 18.13 | 17.81 | 2.2年 | 6.47 / 4.1 |
| 3 | 青空 | 98 | 122 | 157 | 49.927 | -4.88 | -21.925 | 4.3PB | 4.95 / 5.5 |
| 4 | 紅葉 | 87 | 108 | 67 | 43.139 | -13.095 | 21.905 | 6.7GY | 4.2 / 4.1 |
| 5 | 青い花 | 133 | 128 | 177 | 55.112 | 8.844 | -25.399 | 9.7PB | 5.47 / 6.7 |
| 6 | 青みがかった緑 | 103 | 189 | 170 | 70.719 | -33.397 | -0.199 | 2.5BG | 7 / 6 |
| 7 | オレンジ | 214 | 126 | 44 | 62.661 | 36.067 | 57.096 | 5年 | 6 / 11 |
| 8 | 紫がかった青 | 80 | 91 | 166 | 40.02 | 10.41 | -45.964 | 7.5PB | 4 / 10.7 |
| 9 | 適度な赤 | 193 | 90 | 99 | 51.124 | 48.239 | 16.248 | 2.5 R | 5 / 10 |
| 10 | 紫 | 94 | 60 | 108 | 30.325 | 22.976 | -21.587 | 5 P | 3 / 7 |
| 11 | 黄緑 | 157 | 188 | 64 | 72.532 | -23.709 | 57.255 | 5GY | 7.1 / 9.1 |
| 12 | オレンジイエロー | 224 | 163 | 46 | 71.941 | 19.363 | 67.857 | 10年 | 7 / 10.5 |
| 13 | 青 | 56 | 61 | 150 | 28.778 | 14.179 | -50.297 | 7.5PB | 2.9 / 12.7 |
| 14 | 緑 | 70 | 148 | 73 | 55.261 | -38.342 | 31.37 | 0.25 G | 5.4 / 8.65 |
| 15 | 赤 | 175 | 54 | 60 | 42.101 | 53.378 | 28.19 | 5 R | 4 / 12 |
| 16 | 黄色 | 231 | 199 | 31 | 81.733 | 4.039 | 79.819 | 5 Y | 8 / 11.1 |
| 17 | マゼンタ | 187 | 86 | 149 | 51.935 | 49.986 | -14.574 | 2.5RP | 5 / 12 |
| 18 | シアン | 8 | 133 | 161 | 51.038 | -28.631 | -28.638 | 5 B | 5 / 8 |
| 19 | 白 (.05*) | 243 | 243 | 242 | 96.539 | -0.425 | 1.186 | N | 9.5 / |
| 20 | ニュートラル 8 (.23*) | 200 | 200 | 200 | 81.257 | -0.638 | -0.335 | N | 8 / |
| 21 | ニュートラル 6.5 (.44*) | 160 | 160 | 160 | 66.766 | -0.734 | -0.504 | N | 6.5 / |
| 22 | ニュートラル 5 (.70*) | 122 | 122 | 121 | 50.867 | -0.153 | -0.27 | N | 5 / |
| 23 | ニュートラル 3.5 (1.05*) | 85 | 85 | 85 | 35.656 | -0.421 | -1.231 | N | 3.5 / |
| 24 | ブラック (1.50*) | 52 | 52 | 52 | 20.461 | -0.079 | -0.973 | N | 2 / |

<!-- Source EN PDF p.72, block 543 -->

###### 3.4.3.2.3 CCM の説明を調整する {#34323-adjust-the-ccm-description}

<!-- Source EN PDF p.72, block 544 -->

現在の RGB 値とターゲット RGB 値を比較し、2 つの RGB 値が互いに近づくように CCM を手動で調整します。

<!-- Source EN PDF p.72, block 545 -->

(1) CCM規制の制約

<!-- Source EN PDF p.72, block 546 -->

色補正マトリックスの式は次のとおりです。

<!-- Source EN PDF p.72, block 547 -->

![英語版のソースコード、PDF p.72、#547](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure2.webp)

*英語のソース図、PDF p.72、#547.*

```text
[R',G',B']^T = [[a11,a12,a13],[a21,a22,a23],[a31,a32,a33]] * [R,G,B]^T
```

<!-- Source EN PDF p.72, block 548 -->

ホワイトバランスが崩れないようにするには、パラメータが次の条件を満たす必要があります。

<!-- Source EN PDF p.72, block 549 -->

![英語版のソースコード、PDF p.72、#549](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure3.webp)

*英語のソース図、PDF p.72、#549.*

```text
a_i1 + a_i2 + a_i3 = 1
```

<!-- Source EN PDF p.72, block 550 -->

各チャネルは主に元のチャネルのカラー コンポーネントから派生するため、次の条件を満たす必要があります。

<!-- Source EN PDF p.72, block 551 -->

![英語版のソースコード、PDF p.72、#551](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure4.webp)

*英語のソース図、PDF p.72、#551.*

```text
a_ii >= 1
```

<!-- Source EN PDF p.72, block 552 -->

同時に主対角要素の値の差を小さくし、主対角要素以外の要素がマイナスになるようにしてください。

<!-- Source EN PDF p.72, block 553 -->

![英語版のソースコード、PDF p.72、#553](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure5.webp)

*英語のソース図、PDF p.72、#553.*

```text
a13
```

<!-- Source EN PDF p.72, block 554 -->

![英語版のソースコード、PDF p.72、#554](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure6.webp)

*英語のソース図、PDF p.72、#554.*

```text
a31
```

<!-- Source EN PDF p.72, block 555 -->

a13 が正の場合、彩度の高い赤は紫っぽくなります。 a31 が正の場合、彩度の高い青が紫っぽくなります。

<!-- Source EN PDF p.73, block 556 -->

![英語版のソースコード、PDF p.73、#556](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure1.webp)

*英語のソース図、PDF p.73、#556.*

```text
a21
```

<!-- Source EN PDF p.73, block 557 -->

ａ２１が負の場合、その絶対値が大きいほど補正後の赤Ｇ成分が小さくなり、赤の彩度が高くなる。 a23が負の場合、その絶対値が大きいほど補正青G成分が小さくなり、青の彩度が高くなります。

<!-- Source EN PDF p.73, block 558 -->

![英語版のソースコード、PDF p.73、#558](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure2.webp)

*英語のソース図、PDF p.73、#558.*

```text
a23
```

<!-- Source EN PDF p.73, block 560 -->

（2）よくある色かぶりのまとめ：

<!-- Source EN PDF p.73, block 561 -->

![英語版のソースコード、PDF p.73、#561](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure3.webp)

*英語のソース図、PDF p.73、#561.*

```text
a13
```

<!-- Source EN PDF p.73, block 562 -->

![英語版のソースコード、PDF p.73、#562](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure4.webp)

*英語のソース図、PDF p.73、#562.*

```text
a31
```

<!-- Source EN PDF p.73, block 563 -->

![英語版のソースコード、PDF p.73、#563](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure5.webp)

*英語のソース図、PDF p.73、#563.*

```text
a13
```

<!-- Source EN PDF p.73, block 564 -->

![英語版のソースコード、PDF p.73、#564](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure6.webp)

*英語のソース図、PDF p.73、#564.*

```text
a31
```

<!-- Source EN PDF p.73, block 565 -->

青（赤）が紫っぽく、a13（a31）がプラスの場合、a13（a31）をゼロに近い小さなプラスの値から小さなマイナスの値に変化させることでR（B）成分を低減します。

<!-- Source EN PDF p.73, block 566 -->

![英語版のソースコード、PDF p.73、#566](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure7.webp)

*英語のソース図、PDF p.73、#566.*

```text
a23
```

<!-- Source EN PDF p.73, block 567 -->

![英語版のソースコード、PDF p.73、#567](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure8.webp)

*英語のソース図、PDF p.73、#567.*

```text
a21
```

<!-- Source EN PDF p.73, block 568 -->

青（赤）が過飽和で、a23（a21）が負の場合は、a23（a21）の絶対値を小さくしてGを大きくします。

<!-- Source EN PDF p.73, block 569 -->

![英語版のソースコード、PDF p.73、#569](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure9.webp)

*英語のソース図、PDF p.73、#569.*

```text
a23
```

<!-- Source EN PDF p.73, block 570 -->

![英語版のソースコード、PDF p.73、#570](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure10.webp)

*英語のソース図、PDF p.73、#570.*

```text
a21
```

<!-- Source EN PDF p.73, block 572 -->

![英語版のソースコード、PDF p.73、#572](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure11.webp)

*英語のソース図、PDF p.73、#572.*

```text
a13
```

<!-- Source EN PDF p.73, block 573 -->

![英語版のソースコード、PDF p.73、#573](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure12.webp)

*英語のソース図、PDF p.73、#573.*

```text
a11
```

<!-- Source EN PDF p.73, block 574 -->

![英語版のソースコード、PDF p.73、#574](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure13.webp)

*英語のソース図、PDF p.73、#574.*

```text
a12
```

<!-- Source EN PDF p.73, block 575 -->

紫が青っぽい場合は、a13 を増やし、a11 と a12 を減らすことで R を増やします。または、a33 を減らし、a31 と a32 を増やすことで B を減らします。

<!-- Source EN PDF p.73, block 576 -->

![英語版のソースコード、PDF p.73、#576](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure14.webp)

*英語のソース図、PDF p.73、#576.*

```text
a33
```

<!-- Source EN PDF p.73, block 577 -->

![英語版のソースコード、PDF p.73、#577](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure15.webp)

*英語のソース図、PDF p.73、#577.*

```text
a31
```

<!-- Source EN PDF p.73, block 578 -->

![英語版のソースコード、PDF p.73、#578](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure16.webp)

*英語のソース図、PDF p.73、#578.*

```text
a32
```

<!-- Source EN PDF p.73, block 580 -->

![英語版のソースコード、PDF p.73、#580](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure17.webp)

*英語のソース図、PDF p.73、#580.*

```text
a21
```

<!-- Source EN PDF p.73, block 581 -->

![英語版のソースコード、PDF p.73、#581](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure18.webp)

*英語のソース図、PDF p.73、#581.*

```text
a22
```

<!-- Source EN PDF p.73, block 582 -->

赤がオレンジの場合、a21を減らし、a22を増やすことでGを減らします。

<!-- Source EN PDF p.73, block 583 -->

肌が黄緑色の場合、Gを減らしてBを増やす：a22を大きく減らしてa23を増やす、a21を微調整する。 a31 を大幅に増加し、a32 を減少させ、a33 を微調整します。

<!-- Source EN PDF p.73, block 584 -->

![英語版のソースコード、PDF p.73、#584](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure19.webp)

*英語のソース図、PDF p.73、#584.*

```text
a22
```

<!-- Source EN PDF p.73, block 585 -->

![英語版のソースコード、PDF p.73、#585](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure20.webp)

*英語のソース図、PDF p.73、#585.*

```text
a23
```

<!-- Source EN PDF p.73, block 586 -->

![英語版のソースコード、PDF p.73、#586](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure21.webp)

*英語のソース図、PDF p.73、#586.*

```text
a21
```

<!-- Source EN PDF p.73, block 587 -->

![英語版のソースコード、PDF p.73、#587](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure22.webp)

*英語のソース図、PDF p.73、#587.*

```text
a31
```

<!-- Source EN PDF p.73, block 588 -->

![英語版のソースコード、PDF p.73、#588](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure23.webp)

*英語のソース図、PDF p.73、#588.*

```text
a32
```

<!-- Source EN PDF p.73, block 589 -->

![英語版のソースコード、PDF p.73、#589](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure24.webp)

*英語のソース図、PDF p.73、#589.*

```text
a33
```

<!-- Source EN PDF p.73, block 591 -->

###### 3.4.3.2.4 CCM の調整例 {#34324-adjust-ccm-example}

<!-- Source EN PDF p.73, block 592 -->

(1) ケース 1 赤オレンジ:

<!-- Source EN PDF p.73, block 593 -->

![英語版のソースコード、PDF p.73、#593](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure25.webp)

*英語のソース図、PDF p.73、#593.*

<!-- Source EN PDF p.73, block 594 -->

Faststone を使用して RGB を調整したところ、G 成分を減らすことでオレンジのキャストの問題を改善できることがわかり、赤いプラスチック シートの目標 RGB 値は [212 63 79] でした。

<!-- Source EN PDF p.74, block 595 -->

![英語版のソースコード、PDF p.74、#595](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure1.webp)

*英語のソース図、PDF p.74、#595.*

<!-- Source EN PDF p.74, block 596 -->

赤枠内の赤いプラスチックシートはオレンジ色、RGB = [212, 78, 80] で、目標値 [212 63 79] に比べて G 成分が大きくなっています。経験が豊富な場合は、ファストストーンを取得する手順をスキップして、CCM を直接調整して G 成分を減らすことができます。

<!-- Source EN PDF p.74, block 597 -->

![英語版のソースコード、PDF p.74、#597](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure2.webp)

*英語のソース図、PDF p.74、#597.*

```text
G' = a21*R + a22*G + a23*B
```

<!-- Source EN PDF p.74, block 598 -->

,

<!-- Source EN PDF p.74, block 599 -->

![英語版のソースコード、PDF p.74、#599](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure3.webp)

*英語のソース図、PDF p.74、#599.*

```text
[a21,a22,a23] = [-0.2854,1.1496,0.1358]
```

<!-- Source EN PDF p.74, block 600 -->

元の補正係数:

<!-- Source EN PDF p.74, block 601 -->

![英語版のソースコード、PDF p.74、#601](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure4.webp)

*英語のソース図、PDF p.74、#601.*

```text
a21
```

<!-- Source EN PDF p.74, block 602 -->

赤いプラスチック シートの R 成分が最も大きいため、行の合計が 1 に等しくなるように a21 を減らし、a22 の絶対値を増やします。

<!-- Source EN PDF p.74, block 603 -->

![英語版のソースコード、PDF p.74、#603](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure5.webp)

*英語のソース図、PDF p.74、#603.*

```text
a22
```

<!-- Source EN PDF p.74, block 605 -->

![英語版のソースコード、PDF p.74、#605](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure6.webp)

*英語のソース図、PDF p.74、#605.*

```text
[a21,a22,a23] = [-0.385,1.2497,0.1358]
```

<!-- Source EN PDF p.74, block 606 -->

調整された補正係数:

<!-- Source EN PDF p.74, block 607 -->

![英語版のソースコード、PDF p.74、#607](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure7.webp)

*英語のソース図、PDF p.74、#607.*

<!-- Source EN PDF p.74, block 608 -->

赤いプラスチック シート: RGB = [208, 56, 76]。

<!-- Source EN PDF p.74, block 609 -->

(2) ケース 2 黄緑色の肌の色:

<!-- Source EN PDF p.75, block 610 -->

![英語版のソースコード、PDF p.75、#610](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure1.webp)

*英語のソース図、PDF p.75、#610.*

<!-- Source EN PDF p.75, block 611 -->

赤いボックス内の肌の色は黄緑色、RGB = [216, 174, 124]、G 成分が大きく、B 成分が小さいです。

<!-- Source EN PDF p.75, block 612 -->

![英語版のソースコード、PDF p.75、#612](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure2.webp)

*英語のソース図、PDF p.75、#612.*

```text
[[a21,a22,a23],[a31,a32,a33]] = [[-0.3192,1.6927,-0.3735],[0.0239,-0.5738,1.5499]]
```

<!-- Source EN PDF p.75, block 613 -->

元の補正係数:

<!-- Source EN PDF p.75, block 614 -->

![英語版のソースコード、PDF p.75、#614](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure4.webp)

*英語のソース図、PDF p.75、#614.*

```text
a23
```

<!-- Source EN PDF p.75, block 615 -->

![英語版のソースコード、PDF p.75、#615](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure3.webp)

*英語のソース図、PDF p.75、#615.*

```text
a22
```

<!-- Source EN PDF p.75, block 616 -->

![英語版のソースコード、PDF p.75、#616](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure5.webp)

*英語のソース図、PDF p.75、#616.*

```text
a21
```

<!-- Source EN PDF p.75, block 617 -->

ケース 1 と同様に、G を減らします。a22 を大きく減らし、a23 を増やし、a21 を微調整します。

<!-- Source EN PDF p.75, block 618 -->

![英語版のソースコード、PDF p.75、#618](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure6.webp)

*英語のソース図、PDF p.75、#618.*

<!-- Source EN PDF p.75, block 619 -->

この時の肌の色：RGB = [212, 169, 124];

<!-- Source EN PDF p.75, block 620 -->

![英語版のソースコード、PDF p.75、#620](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure7.webp)

*英語のソース図、PDF p.75、#620.*

```text
a31
```

<!-- Source EN PDF p.75, block 621 -->

Bを大きくするにはRが大きいのでa31を大幅に大きくします。行の合計 1 を維持するには、a32 と a33 を減らします。

<!-- Source EN PDF p.75, block 622 -->

![英語版のソースコード、PDF p.75、#622](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure8.webp)

*英語のソース図、PDF p.75、#622.*

```text
a32
```

<!-- Source EN PDF p.75, block 623 -->

![英語版のソースコード、PDF p.75、#623](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure9.webp)

*英語のソース図、PDF p.75、#623.*

```text
a33
```

<!-- Source EN PDF p.75, block 625 -->

![英語版のソースコード、PDF p.75、#625](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure10.webp)

*英語のソース図、PDF p.75、#625.*

<!-- Source EN PDF p.76, block 626 -->

![英語版のソースコード、PDF p.76、#626](/docs/rockchip-isp30-color-optimization/assets/en-p76-figure1.webp)

*英語のソース図、PDF p.76、#626.*

```text
[[a21,a22,a23],[a31,a32,a33]] = [[-0.3004,1.6375,-0.3371],[0.2127,-0.7294,1.5166]]
```

<!-- Source EN PDF p.76, block 627 -->

調整後の補正係数は以下の通りです。

<!-- Source EN PDF p.76, block 628 -->

この位置の肌の色: RGB = [214, 169, 146]。

<!-- Source EN PDF p.76, block 629 -->

## 4 高度な色調整3DLut {#4-advanced-color-adjustment-3dlut}

<!-- Source EN PDF p.76, block 630 -->

### 4.1 CCM VS 3DLut {#41-ccm-vs-3dlut}

<!-- Source EN PDF p.76, block 631 -->

CCM のタスクは、さまざまな光源の下での色を人間の目に似せることです。3DLut のタスクは、好みに応じて個々の色を調整することです。色調整における両者の長所と短所は次のとおりです。

<!-- Source EN PDF p.76, block 632 -->

|  | CCM | 3DLut |
|---|---|---|
| 長所 | 色の変化が自然でノイズが発生しにくい | 特定の色の色相と彩度を調整するのが簡単です。無関係な色には影響を与えません |
| 短所 | 好みに応じて CCM を変更すると、他の似ていない色が影響を受ける可能性があります。色の調整が難しくなる | 現在の9x9x9のサンプリングポイント数は小さすぎるため、色の変化が不自然になりやすく、値を調整するとピクセルのノイズ除去強度に影響し、ノイズが発生します。 |

<!-- Source EN PDF p.76, block 633 -->

どのオプションを選択するかについては、実際のプロジェクトでは色の好み、トランジション、ノイズを直接考慮します。

<!-- Source EN PDF p.76, block 634 -->

### 4.2 機能説明 {#42-function-description}

<!-- Source EN PDF p.76, block 635 -->

3Dルックアップテーブル 3次元ルックアップテーブル(3DLUT)

<!-- Source EN PDF p.77, block 636 -->

![英語版のソースコード、PDF p.77、#636](/docs/rockchip-isp30-color-optimization/assets/en-p77-figure1.webp)

*英語のソース図、PDF p.77、#636.*

<!-- Source EN PDF p.77, block 637 -->

図 9x9x9 バイパス 3DLUT の図

<!-- Source EN PDF p.77, block 638 -->

任意の色を別の値に個別にマッピングできます

<!-- Source EN PDF p.77, block 639 -->

![英語版のソースコード、PDF p.77、#639](/docs/rockchip-isp30-color-optimization/assets/en-p77-figure2.webp)

*英語のソース図、PDF p.77、#639.*

<!-- Source EN PDF p.77, block 640 -->

図 9x9x9 緑の強化された 3dlut の図

<!-- Source EN PDF p.77, block 641 -->

RK1109の3D LUTは9x9x9であり、テーブルに記録されていない値はトリリニア補によって得ることができます

<!-- Source EN PDF p.78, block 642 -->

### 4.3 主要パラメータ {#43-key-parameters}

<!-- Source EN PDF p.78, block 643 -->

パラメータは、IQ jsonファイルのlut3d_calibノードにリストされ、jsonパラメータは自動モードでのみ有効になります。

<!-- Source EN PDF p.78, block 644 -->

#### 4.3.1 イネーブル制御とモード選択 {#431-enable-control-and-mode-selection}

<!-- Source EN PDF p.78, block 645 -->

共通ノードの下

<!-- Source EN PDF p.78, block 646 -->

| パラメータ | 説明 |
|---|---|
| 有効にする | 3DLUT イネーブル スイッチ。1 はイネーブルを意味します。値は0または1です |
| wbgain_tolerance | 3DLUT ホワイトバランスゲイン変更の許容値: ホワイトバランスゲインの統計値の差がこのしきい値より小さい場合、ホワイトバランスゲインは 3DLUT の安定条件を満たすと見なされ、値の範囲は 0.0 ～ 1 です。 |
| gain_tolerance | 3DLUT 露出ゲイン変更の許容値: 露出ゲインの統計値の差がこのしきい値より小さい場合、露出ゲインは 3DLUT の安定条件を満たすと見なされ、値の範囲は 0.0 ～ 1 です。 |

<!-- Source EN PDF p.78, block 647 -->

#### 4.3.2 自動 3DLUT パラメータ {#432-automatic-3dlut-parameters}

<!-- Source EN PDF p.78, block 648 -->

ALut3D ノードの下

<!-- Source EN PDF p.78, block 649 -->

| パラメータ | 説明 |
|---|---|
| damp_en | 3DLUT スムーズ機能スイッチ、1 はこの機能を使用することを意味します。値は0または1です |

<!-- Source EN PDF p.78, block 650 -->

##### 4.3.2.1 3DLUTパラメータ {#4321-3dlut-parameters}

<!-- Source EN PDF p.78, block 651 -->

| パラメータ | 説明 |
|---|---|
| 名前 | 3DLUT名 |
| awbGain | キャリブレーション ツールによって生成された、対応する標準ホワイト バランス ゲインが 0 より大きい |
| ゲイン | ゲインアルファの露出ゲインコンポーネント、10 進数、0 より大きい値 |
| アルファ | 3DLUT 強度コンポーネントのゲインアルファ、10 進数、0 より大きい値 |
| look_up_table_r | R チャネル ルックアップ テーブル、値の範囲: [0,1023] |
| look_up_table_g | G チャネル ルックアップ テーブル、値の範囲: [0、4095] |
| look_up_table_b | B チャネル ルックアップ テーブル、値の範囲: [0,1023] |

<!-- Source EN PDF p.79, block 652 -->

### 4.4 3DLUTの校正と調整 {#44-3dlut-calibration-and-adjustment}

<!-- Source EN PDF p.79, block 653 -->

RKISP 3D-LutTool は、LAB カラー モデルに基づいて A-B (カラー チャネル) デカルト座標系を C (彩度)-H (色相) 極座標系に変換し、入力は jpg/bmp/png/yuv/nv12 形式をサポートします。図 4.4-2 に示すように、原点 O の彩度は 0 で、半径方向外側に向かって彩度が増加し、赤い矢印が反時計回りに回転して色相が変化します。 Rockchip_IQ_Tools_Guide_ISP2x_CN の第 2.6 章「3D-LUT ツール」では、そのインターフェイスとその使用方法を紹介しています。

<!-- Source EN PDF p.79, block 654 -->

![英語版のソースコード、PDF p.79、#654](/docs/rockchip-isp30-color-optimization/assets/en-p79-figure1.webp)

*英語のソース図、PDF p.79、#654.*

<!-- Source EN PDF p.80, block 655 -->

![英語版のソースコード、PDF p.80、#655](/docs/rockchip-isp30-color-optimization/assets/en-p80-figure1.webp)

*英語のソース図、PDF p.80、#655.*

<!-- Source EN PDF p.80, block 656 -->

図 4.4-1 強化された緑の彩度

<!-- Source EN PDF p.81, block 657 -->

![英語版のソースコード、PDF p.81、#657](/docs/rockchip-isp30-color-optimization/assets/en-p81-figure1.webp)

*英語のソース図、PDF p.81、#657.*

<!-- Source EN PDF p.82, block 658 -->

![英語版のソースコード、PDF p.82、#658](/docs/rockchip-isp30-color-optimization/assets/en-p82-figure1.webp)

*英語のソース図、PDF p.82、#658.*

<!-- Source EN PDF p.82, block 659 -->

図4.4-2 赤の色合いを変更する

<!-- Source EN PDF p.82, block 660 -->

#### 4.4.1 調整手順 {#441-adjustment-steps}

<!-- Source EN PDF p.82, block 661 -->

1\。画像を収集し、3DLUT とそのポストモジュール (YNR/SHARP/CNR など) を閉じます。3DLUT が他の効果を導入するかどうかの観察を容易にするために、yuv 画像を収集するのが最善です。

<!-- Source EN PDF p.82, block 662 -->

2\. インポート画像, Rockchip_IQ_Tools_Guide_ISP2x_CNのセクション2.6で「3D-LUTツール」の説明を参照してください。

<!-- Source EN PDF p.82, block 663 -->

3\。ホワイトバランスを維持し、中心の原点を右クリックすると、ドットが正方形になり、正常に修正されます。

<!-- Source EN PDF p.83, block 664 -->

4\。右の画像表示インターフェイスで調整するピクセルをクリックすると、左の座標系で表示されます。

<!-- Source EN PDF p.83, block 665 -->

5\。マウスをターゲット点に向かってドラッグします。座標系の点に近い点を滑らかにする必要があることに注意してください。

<!-- Source EN PDF p.83, block 666 -->

6\。 3DLUT パラメータを生成した後、そのパラメータをカラフルなシーンに適用して、色が期待どおりであるかどうかを確認します。

<!-- Source EN PDF p.83, block 667 -->

##### 4.4.1.1 注意事項 {#4411-note}

<!-- Source EN PDF p.83, block 668 -->

3DLUT プリモジュールが特に色に影響を与える調整を行ったら、3DLUT を再調整する必要があります。

<!-- Source EN PDF p.83, block 669 -->

##### 4.4.1.2 ケース {#4412-case}

<!-- Source EN PDF p.83, block 670 -->

顔の肌の色合いを調整します。

<!-- Source EN PDF p.83, block 671 -->

(1) グリッド分割 (8、12、16) を選択します。値が大きいほど、精度が高くなります。右の画像表示インターフェイスで顔の領域をクリックして、左の座標系を見つけます。

<!-- Source EN PDF p.83, block 672 -->

![英語版のソースコード、PDF p.83、#672](/docs/rockchip-isp30-color-optimization/assets/en-p83-figure1.webp)

*英語のソース図、PDF p.83、#672.*

<!-- Source EN PDF p.83, block 673 -->

(2)肌の色は黄緑色なので、図の(1)(2)のロゴのように、肌の色アンカーを赤の色相方向に移動させて彩度を下げる必要があります。 (3)ロゴをスムージング処理で若干調整しました

<!-- Source EN PDF p.84, block 674 -->

![英語版のソースコード、PDF p.84、#674](/docs/rockchip-isp30-color-optimization/assets/en-p84-figure1.webp)

*英語のソース図、PDF p.84、#674.*

<!-- Source EN PDF p.84, block 675 -->

(3) 効果比較：

<!-- Source EN PDF p.84, block 676 -->

![英語版のソースコード、PDF p.84、#676](/docs/rockchip-isp30-color-optimization/assets/en-p84-figure2.webp)

*英語のソース図、PDF p.84、#676.*

{% endraw %}
