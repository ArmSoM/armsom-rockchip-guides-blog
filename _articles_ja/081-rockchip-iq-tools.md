---
title: 'Rockchip IQ ツール: 完全なキャプチャ、キャリブレーション、およびオンライン ISP チューニング ガイド'
description: 'すべての V1.0.1 技術章: RKISP チューナー、Raw/YUV、BLC/LSC/AWB/CCM/NR/FEC キャリブレーション、ガンマおよびオフライン シミュレーション。'
translation_key: 081-rockchip-iq-tools
slug: 081-rockchip-iq-tools
lang: ja
date: '2026-10-20'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: camera
products: []
tags:
- ArmSoM
- Rockchip
- IQツール
- RKISP
- カメラ
keywords: ArmSoMRockchipRK356x RK3588 RV1106 ISP IQツール
excerpt: 'すべての V1.0.1 技術章: RKISP チューナー、Raw/YUV、BLC/LSC/AWB/CCM/NR/FEC キャリブレーション、ガンマおよびオフライン シミュレーション。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip IQ ツール: 完全なキャプチャ、キャリブレーション、およびオンライン ISP チューニング ガイド

## ArmSoM の適用性とソース {#armsom-applicability-and-source}

唯一の供給されたRockchip_IQ_Tools_Guide_EN_v1.0.1.pdf(RK-SM-YF-609、81ページに基づいてArmを適応させるためのプラットフォームリファレンス。 中国語PDFは提供されていません。中国語、ロシア語、ドイツ語は完全に英語のソースを翻訳します。 英語版は、英語のオリジナルフィギュアを保持しています。ドイツ語は、正確に英語のイメージURLを使用します。 1.2 のソース製品スコープは、Linux/Android で RK356x/RKISP21、RK3588/RKISP30 と RV1106/RKISP32 です。カーネルバージョンは指定されていません。 正確なArmSoMボード、SoC、SDK/BSP、カーネル、センサー/レンズドライバ、ツールサーバー、チューナー、IQテンプレートバージョンを確認してください。 基板の適応や画像の品質がハードウェア検証されていない。 タイムス、ゲイン、比較、パラメータはArmSoMテスト結果ではなく、ソース例です。

ソースの例には、再起動、権限の変更、`setenforce 0` (SELinux 保護の低下) が含まれます。これらは完全を期すために保持されており、編集中には実行されず、実稼働システムに盲目的に適用すべきではありません。

[編集メモ](/docs/rockchip-iq-tools/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip AIQ](https://github.com/rockchip-toybrick/camera_engine_rkaiq)

<!-- Source EN PDF p.1, unit 0 -->

本稿では、RKISP2チューナーとISPチューニングプロセスの使い方をご紹介します。RKISPチューナーを使用するエンジニアが素早くスタートし、IQチューニング作業の参考書を提示できるよう支援します。

<!-- Source EN PDF p.4, unit 1 -->

## 1 はじめに {#1-introduction}

<!-- Source EN PDF p.4, unit 2 -->

### 1.1 概要 {#11-overview}

<!-- Source EN PDF p.4, unit 3 -->

RKISP Tuner (以下、Tuner) は、ユーザーが ISP パラメータを調整するためのツール セットを提供します。ユーザーはチューナー内のすべての ISP モジュールに対してキャリブレーション、チューニングなどを実行できます。ユーザーは、Tuner が提供するキャプチャ ツールを使用して、Raw 画像をキャプチャできます。キャリブレーション ツールで基本モジュールのキャリブレーションを完了します。 Tuner でデバイスを接続し、オンライン ISP パラメータ調整を実行します。

<!-- Source EN PDF p.4, unit 4 -->

### 1.2 関連バージョン {#12-related-versions}

<!-- Source EN PDF p.4, unit 5 -->

| チップス | システム | ISPのバージョン |
| --- | --- | --- |
| RK356x | Linux/アンドロイド | RKISP21 |
| RK3588 | Linux/アンドロイド | RKISP30 |
| RV1106 | Linux/アンドロイド | RKISP32 |

<!-- Source EN PDF p.4, unit 6 -->

ISP21、ISP30、およびISP32バージョンは、非常に互換性が向上しました。ユーザーは、ツールサーバーとRKISPチューナーのバージョンが一致できることを確認してください。ツールページのパラメータがデバイス側のパラメータファイルと異なる場合は、パラメータテンプレートファイルを更新するためにRockChipエンジニアにお問い合わせください。

<!-- Source EN PDF p.4, unit 7 -->

### 1.3 環境の準備 {#13-environment-preparations}

<!-- Source EN PDF p.4, unit 8 -->

##### 必要なコンピュータ環境 {#computer-environment-requirements}

<!-- Source EN PDF p.4, unit 9 -->

1. Tuner を実行しているコンピューターには、x64 バージョンの Windows 7 以降の 64 ビット Windows オペレーティング システムが必要です。

<!-- Source EN PDF p.4, unit 10 -->

2. チューナーを実行する前に、MCR_R2016aの64ビット版(9.0.1)はプリインストールされるべきです(このバージョンのみがサポートされています)、ダウンロードアドレス:https://ww2.mathworks.cn/products/compiler/matlab-runtime

<!-- Source EN PDF p.4, unit 11 -->

##### デバイス側の環境要件 {#environmental-requirements-on-the-device-side}

<!-- Source EN PDF p.4, unit 12 -->

1. イーサネット カードを備えており、有線、無線などを使用してローカル エリア ネットワークに接続できます。

<!-- Source EN PDF p.4, unit 13 -->

2. ネットワーク カードのないデバイスの場合は、RNDIS 機能をサポートする必要があります。この場合、デバイスはUSBネットワークカードとして認識され、PCとUSB接続できるようになります。

<!-- Source EN PDF p.5, unit 14 -->

### 1.4 インストールと構成 {#14-installation-and-configuration}

<!-- Source EN PDF p.5, unit 15 -->

RKISP2.xチューナーはインストールする必要はありません。 解凍ツールを使用して任意のディレクトリにそれを解凍することで直接使用することができますが、中国の文字でパスに解凍しないでください。

<!-- Source EN PDF p.5, unit 16 -->

セクション3では、MCR_R2016aは、チューナーを実行する前にプリインストールする必要があります。 インストール手順は次のとおりです。

<!-- Source EN PDF p.5, unit 17 -->

1. MCR_R2016a_x64.exeを開き、解凍が完了するまで待ちます

<!-- Source EN PDF p.5, unit 18 -->

![英語版PDF、ページ5の技術的な図](/docs/rockchip-iq-tools/assets/en-p005-figure-01.webp)

<!-- Source EN PDF p.5, unit 19 -->

図1-4-1

<!-- Source EN PDF p.5, unit 20 -->

2. 「次へ」をクリックし、規約に同意することを選択し、「次へ」をクリックします。「インストール」

<!-- Source EN PDF p.5, unit 21 -->

![英語版PDF、ページ5の技術的な図](/docs/rockchip-iq-tools/assets/en-p005-figure-02.webp)

<!-- Source EN PDF p.5, unit 22 -->

図1-4-2

<!-- Source EN PDF p.6, unit 23 -->

3. インストールが完了するまで待ちます

<!-- Source EN PDF p.6, unit 24 -->

![英語版PDF、6ページ目からの技術図](/assets/localized/figures/en/1586249be68d35cd742a.webp)

<!-- Source EN PDF p.6, unit 25 -->

図1-4-3

<!-- Source EN PDF p.6, unit 26 -->

4. インストール完了

<!-- Source EN PDF p.6, unit 27 -->

![英語版PDF、6ページ目からの技術図](/assets/localized/figures/en/d23379ededc7d5cb20f6.webp)

<!-- Source EN PDF p.6, unit 28 -->

図1-4-4

<!-- Source EN PDF p.7, unit 29 -->

## 2 機能紹介 {#2-function-introduction}

<!-- Source EN PDF p.7, unit 30 -->

### 2.1 概要 {#21-overview}

<!-- Source EN PDF p.7, unit 31 -->

チューニング作業を行う場合、ユーザーは次のプロセスに従う必要があります。

<!-- Source EN PDF p.7, unit 32 -->

![英語版PDF、ページ7の技術的な図](/docs/rockchip-iq-tools/assets/en-p007-figure-01.webp)

<!-- Source EN PDF p.7, unit 33 -->

図2-1-1

<!-- Source EN PDF p.7, unit 34 -->

準備段階では、ユーザーはツールで基本的な IQ ファイル (.json 形式) を生成する必要があります。このファイルには、ISP で調整可能なすべてのパラメーターが記録されます。調整が完了したら、ユーザーはファイルをファームウェアまたはデバイス内の対応する場所に置き換え、カメラ アプリケーションを再起動して最終的な画像効果を確認する必要があります。

<!-- Source EN PDF p.7, unit 35 -->

RAW キャプチャ、オンライン チューニング、パラメータの対話などのツールの機能はネットワーク プロトコルを通じて送信されるため、チューニング環境を準備する際、ユーザーは PC とデバイスを同じローカル エリア ネットワークに接続する必要があります。

<!-- Source EN PDF p.7, unit 36 -->

校正作業は次のようなワークフローに従う必要があります。

<!-- Source EN PDF p.7, unit 37 -->

![英語版PDF、ページ7の技術的な図](/docs/rockchip-iq-tools/assets/en-p007-figure-02.webp)

<!-- Source EN PDF p.7, unit 38 -->

図2-1-2

<!-- Source EN PDF p.7, unit 39 -->

一部の部分のキャリブレーションは、前回のキャリブレーション結果に依存するため、プロセスの順序に従ってキャリブレーション作業を完了する必要があります。 1 つのモジュールのキャリブレーションが完了したら、結果が正しいことを確認します。

<!-- Source EN PDF p.8, unit 40 -->

### 2.2 センサー構成 {#22-sensor-configuration}

<!-- Source EN PDF p.8, unit 41 -->

![英語版PDF、8ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p008-figure-01.webp)

<!-- Source EN PDF p.8, unit 42 -->

図2-2-1

<!-- Source EN PDF p.8, unit 43 -->

センサー設定 UI を図 2-2-1 に示します。これには 2 つの部分があります。

<!-- Source EN PDF p.8, unit 44 -->

1. パラメータ調整エリア: パラメータの説明については、Rockchip_Tuning_Guide_ISP21/30/32のセクション4.1.2.5の「sensorinfoパラメータ」を参照してください。 ユーザーは、センサーのデータシートを参照して入力する必要があります(この部分は、ドライバエンジニアの助けを必要とする場合があります)。

<!-- Source EN PDF p.8, unit 45 -->

2. メニューバー:SensorList.iniにインポートとエクスポートが含まれています

<!-- Source EN PDF p.9, unit 46 -->

### 2.3 RKISP キャプチャ ツール {#23-rkisp-capture-tool}

<!-- Source EN PDF p.9, unit 47 -->

![英語版PDF、ページ9の技術的な図](/docs/rockchip-iq-tools/assets/en-p009-figure-01.webp)

<!-- Source EN PDF p.9, unit 48 -->

図2-3-1

<!-- Source EN PDF p.9, unit 49 -->

RKISP Capture Tool のメイン UI を図 2-3-1 に示します。これには 3 つの部分があります。

<!-- Source EN PDF p.9, unit 50 -->

1. 機器側接続設定 機器のネットワークパラメータ設定、モード切替機能、テスト接続機能を提供します。

<!-- Source EN PDF p.9, unit 51 -->

2. キャプチャ設定 これには 2 つの部分があります: Raw キャプチャとオンライン キャプチャ: Raw キャプチャ: カメラの構成と露出制御を含むオフラインの RAW キャプチャ: カメラの構成: キャプチャに必要なセンサー露出パラメータ、モジュール/ライトのソース名、解像度およびゲイン/露出パラメータ範囲を提供します。露出制御：マニュアル露出と自動露出の両方に対応し、NRキャリブレーション専用の撮影機能も搭載。手動露出では、複数の露出の組み合わせを移動してキャプチャするためのステップ サイズを構成できます。自動露出: この機能は、ユーザーが設定した目標の明るさに達するまで露出パラメータを自動的に検索するために使用されます。 YNR キャプチャ: この機能は、YNR キャリブレーション用の生画像をキャプチャするために使用されます。詳細については、第 4.6.1 章を参照してください。オンライン キャプチャ: この機能はオンライン ストリームでのキャプチャに使用され、raw 形式と yuv 形式の両方をサポートします。

<!-- Source EN PDF p.9, unit 52 -->

3. Raw 画像のプレビューと統計 キャプチャされた Raw 画像 (グレースケールで表示)、ヒストグラム、ROI の明るさがここに表示されます。

<!-- Source EN PDF p.10, unit 53 -->

### 2.4 RKISP 校正ツール {#24-rkisp-calibration-tool}

<!-- Source EN PDF p.10, unit 54 -->

キャリブレーション ツールは、選択したチップとバージョン (図 2-4-1) の RKISP キャリブレーション ツール (図 2-4-2) をロードし、インポートされた IQ ファイルもチップとバージョンと一致する必要があります。

<!-- Source EN PDF p.10, unit 55 -->

![英語版PDF、ページ10の技術的な図](/docs/rockchip-iq-tools/assets/en-p010-figure-01.webp)

<!-- Source EN PDF p.10, unit 56 -->

図2-4-1

<!-- Source EN PDF p.10, unit 57 -->

![英語版PDF、ページ10の技術的な図](/docs/rockchip-iq-tools/assets/en-p010-figure-02.webp)

<!-- Source EN PDF p.10, unit 58 -->

図2-4-2

<!-- Source EN PDF p.10, unit 59 -->

RKISP キャリブレーション ツールのメイン UI を図 2-4-2 に示します。これには次のモジュールのキャリブレーション機能が含まれています。 BLC: 黒レベル補正 LSC: レンズ シェーディング補正 CCM: カラー補正マトリクス AWB: 自動ホワイト バランス補正

<!-- Source EN PDF p.11, unit 60 -->

GIC: グリーン チャネル バランス補正 (キャリブレーションはベイヤー NR モジュールに統合されています) ベイヤー NR: ロー ドメイン ノイズ リダクション (ベイヤー 2DNR、ベイヤー 3DNR を含む) YNR: Y チャネル ノイズ リダクション FEC: 魚眼キャリブレーション

<!-- Source EN PDF p.11, unit 61 -->

### 2.5 RKRAW ツール {#25-rkraw-tool}

<!-- Source EN PDF p.11, unit 62 -->

![英語版PDF、11ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p011-figure-01.webp)

<!-- Source EN PDF p.11, unit 63 -->

図2-5-1

<!-- Source EN PDF p.11, unit 64 -->

RKRAW ツールのメイン UI を図 2-5-1 に示します。 jpg/bmp/png、raw、RKRawV1、RKRawV2 形式での表示をサポートしています。このツールは 4 つの部分で構成されています。

<!-- Source EN PDF p.11, unit 65 -->

1. ファイル システム。表示する画像パスを選択します。

<!-- Source EN PDF p.11, unit 66 -->

2. 表示ウィンドウ: 図 2-5-2 に示すように、表示領域を右クリックして、GRAY/RGB、Normal/Hdr Short/Mid/Long (RKRawV2 形式のみをサポート) を切り替えます。 Ctrl キーを押したままホイールをインまたはアウトすると、ズームインまたはズームアウトできます。

<!-- Source EN PDF p.11, unit 67 -->

3. ヒストグラム表示: グレーチャンネルのヒストグラム統計

<!-- Source EN PDF p.11, unit 68 -->

4. RKRawV2 の情報: raw フォーマット、露出パラメータなど。

<!-- Source EN PDF p.11, unit 69 -->

5. 比較: 図 2-5-3 に示すように、Ctrl キーを押しながら同時に 2 つ以上の画像を選択し、比較ボタンをクリックします。

<!-- Source EN PDF p.12, unit 70 -->

![英語PDF、ページ12の技術的な図](/docs/rockchip-iq-tools/assets/en-p012-figure-01.webp)

<!-- Source EN PDF p.12, unit 71 -->

図2-5-2

<!-- Source EN PDF p.12, unit 72 -->

![英語PDF、ページ12の技術的な図](/docs/rockchip-iq-tools/assets/en-p012-figure-02.webp)

<!-- Source EN PDF p.12, unit 73 -->

図2-5-3

<!-- Source EN PDF p.13, unit 74 -->

### 2.6 RKISP 3D-LUT ツール {#26-rkisp-3d-lut-tools}

<!-- Source EN PDF p.13, unit 75 -->

![英語版PDF、13ページからの技術図](/docs/rockchip-iq-tools/assets/en-p013-figure-01.webp)

<!-- Source EN PDF p.13, unit 76 -->

図2-6-1

<!-- Source EN PDF p.13, unit 77 -->

RKISP 3D-LutTool のメイン UI を図 2-6-1 に示します。これには 2 つの部分が含まれます。左は LUT 領域、右はプレビュー領域です。

<!-- Source EN PDF p.13, unit 78 -->

1. ファイル: 画像のインポート、IQ パラメータのインポートと保存、LUT 情報のインポートと保存が含まれます。画像の読み込み: [画像の読み込み] をクリックしてインポートします (jpg/bmp/png/nv12 をサポート)。図 2-6-2 に示すように、画像が右側のプレビュー領域に表示されます。 IQ ファイルのロード: IQ ファイルのロードをクリックして IQ パラメータをインポートし、インポートするシーンと Lut3D テーブルを選択します。図2-6-3に示すとおりです。

<!-- Source EN PDF p.13, unit 79 -->

![英語版PDF、13ページからの技術図](/docs/rockchip-iq-tools/assets/en-p013-figure-02.webp)

<!-- Source EN PDF p.13, unit 80 -->

図2-6-2

<!-- Source EN PDF p.14, unit 81 -->

![英語PDF、14ページからの技術図](/docs/rockchip-iq-tools/assets/en-p014-figure-01.webp)

<!-- Source EN PDF p.14, unit 82 -->

![英語PDF、14ページからの技術図](/docs/rockchip-iq-tools/assets/en-p014-figure-02.webp)

<!-- Source EN PDF p.14, unit 83 -->

図2-6-3

<!-- Source EN PDF p.14, unit 84 -->

IQ ファイルの保存: [IQ ファイルの保存] をクリックすると、図 2-6-4 に示すように、IQ ファイル内の既存のテーブルを上書きするか、新しいテーブルを作成するかを選択できます。

<!-- Source EN PDF p.14, unit 85 -->

![英語PDF、14ページからの技術図](/docs/rockchip-iq-tools/assets/en-p014-figure-03.webp)

<!-- Source EN PDF p.14, unit 86 -->

図2-6-4

<!-- Source EN PDF p.14, unit 87 -->

2. カラー検索: 画像上でマウスを移動すると、図 2-6-5 に示すように、マウス ポイントに対応する色が左側の LUT にマークされます。現在の位置を左クリックして、マークされたカラーを LUT にロックします。 「Sat Adjust」「Hue Adjust」で色を調整するか、マークした点を直接ドラッグします。マークした点のAB、Sat、Hue、RGB値の前後と色の変化をLUT/プレビューで確認できます。

<!-- Source EN PDF p.15, unit 88 -->

![英語版PDF、ページ15の技術的な図](/docs/rockchip-iq-tools/assets/en-p015-figure-01.webp)

<!-- Source EN PDF p.15, unit 89 -->

図2-6-5

<!-- Source EN PDF p.15, unit 90 -->

3. Sat の調整: スライダーをドラッグすると、図 2-6-6 (a) に示すように、LUT 内のマークされた色が最も近い色とともに変化します。マークした色だけを変更し、他の色の位置を保持したい場合は、移動したくない色を右クリックし、ドットを正方形に変えた後、その位置をロックします。 「Adjust Sat」をドラッグすると、LUT 内のマークされた色のみが変更されます。図2-6-6(b)に示すとおりです。

<!-- Source EN PDF p.15, unit 91 -->

![英語版PDF、ページ15の技術的な図](/docs/rockchip-iq-tools/assets/en-p015-figure-02.webp)

<!-- Source EN PDF p.15, unit 92 -->

(a)

<!-- Source EN PDF p.16, unit 93 -->

![英語版PDF、16ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p016-figure-01.webp)

<!-- Source EN PDF p.16, unit 94 -->

(b)

<!-- Source EN PDF p.16, unit 95 -->

図2-6-6

<!-- Source EN PDF p.16, unit 96 -->

4. After & Before: 調整前と調整後の画像を表示します

<!-- Source EN PDF p.16, unit 97 -->

5. LUT のリセット: LUT のデフォルト値を復元します。

<!-- Source EN PDF p.16, unit 98 -->

6. 画像: 図 2-6-7 に示すように、画像の左右の回転、垂直/水平反転変換をサポートし、調整された画像を保存します。

<!-- Source EN PDF p.16, unit 99 -->

![英語版PDF、16ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p016-figure-02.webp)

<!-- Source EN PDF p.16, unit 100 -->

図2-6-7

<!-- Source EN PDF p.16, unit 101 -->

7. オプション: LUT 表示設定をサポートし、図 2-6-8 に示すように、マーカー ポイントのサイズと線幅を調整できます。

<!-- Source EN PDF p.16, unit 102 -->

![英語版PDF、16ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p016-figure-03.webp)

<!-- Source EN PDF p.16, unit 103 -->

図2-6-8

<!-- Source EN PDF p.17, unit 104 -->

### 2.7 RKISP 3A アナライザー ツール {#27-rkisp-3a-analyzer-tool}

<!-- Source EN PDF p.17, unit 105 -->

![英語PDF、17ページからの技術図](/docs/rockchip-iq-tools/assets/en-p017-figure-01.webp)

<!-- Source EN PDF p.17, unit 106 -->

図2-7-1

<!-- Source EN PDF p.17, unit 107 -->

クリックして、接続する rkaiq_tool_server、オープンRKISP 3AAnalyzerTool、メインUIは、図2-7-1として表示され、URLアドレスを変更し、プレビューを開始するために開くことを確認し、現在のバージョンでは、AEとAWBモジュールの統計データを取得することができます。

<!-- Source EN PDF p.17, unit 108 -->

TimerSet: データを取得する間隔を調整します

<!-- Source EN PDF p.17, unit 109 -->

色を反転: プレビュー パネル内のデータの色を変更します。

<!-- Source EN PDF p.17, unit 110 -->

AE ボタンをクリックして AE モジュールを開き、AE 統計ウィンドウに動的ヒストグラムを表示します。図 2-7-2 に示すように、メイン UI のプレビュー パネル内の画像は 15 * 15 の小さなグリッドに分割され、各グリッドには対応するブロックの統計値 (12 ビット) が表示されます。表示チャンネルはチャンネル リストで切り替えることができ、HDR モードは L/M/S フレームの統計表示をサポートします。

<!-- Source EN PDF p.18, unit 111 -->

![英語版PDF、ページ18のテクニカルフィギュア](/docs/rockchip-iq-tools/assets/en-p018-figure-01.webp)

<!-- Source EN PDF p.18, unit 112 -->

図2-7-2

<!-- Source EN PDF p.18, unit 113 -->

「AWB」ボタンをクリックします。 AWB Statistics ウィンドウでは、現在の AWB のステータス情報が動的に出力されます。次に、図 2-7-3 に示すように、メイン UI のプレビュー パネル内の画像が 15 * 15 の小さなグリッドに分割され、各グリッドには対応するブロックの白色点の数と WBGin が表示されます。

<!-- Source EN PDF p.18, unit 114 -->

![英語版PDF、ページ18のテクニカルフィギュア](/docs/rockchip-iq-tools/assets/en-p018-figure-02.webp)

<!-- Source EN PDF p.18, unit 115 -->

図2-7-3

<!-- Source EN PDF p.19, unit 116 -->

## 3 クイックスタート {#3-quick-start}

<!-- Source EN PDF p.19, unit 117 -->

### 3.1 準備 {#31-preparations}

<!-- Source EN PDF p.19, unit 118 -->

ISP のチューニングでは、デバイス側で多くの作業を行う必要があります。ここでは、Tuner と AIQ の間でデータを転送するためにデバイス側でサービス アプリケーションを実行する必要があります。また、生画像やその他の作業のキャプチャにも使用できます。これを行うには、チューニング ジョブを開始する前に、サービス アプリケーションとその他の関連ファイルをデバイスにプッシュして実行する必要があります。次の 2 つの部分では、Android および Linux でのチューニングに必要な準備について説明します。

<!-- Source EN PDF p.19, unit 119 -->

1. LAN接続

<!-- Source EN PDF p.19, unit 120 -->

2. rkaiq_tool_server とその他の環境設定ジョブを実行します(コマンド実行とファイル転送は、TFTP、シリアルポート、ADB などのプロトコルやツールを介して行うことができます。 ADBは例で使用されます。

<!-- Source EN PDF p.19, unit 121 -->

#### 3.1.1 アンドロイド {#311-android}

<!-- Source EN PDF p.19, unit 122 -->

##### 3.1.1.1 RK356X & RK3588 {#3111-rk356x--rk3588}

<!-- Source EN PDF p.19, unit 123 -->

有線ネットワークを使用して接続できるデバイスの場合:

<!-- Source EN PDF p.19, unit 124 -->

1. ネットワークケーブルを使用してデバイスをルーターに接続します

<!-- Source EN PDF p.19, unit 125 -->

2. ifconfig コマンドを使用してデバイスの IP アドレスを表示します

<!-- Source EN PDF p.19, unit 126 -->

3. PC も同じルーター (有線または無線) に接続されています。

<!-- Source EN PDF p.19, unit 127 -->

4. PC の IP アドレスを確認し、PC またはデバイスのコマンド ラインで ping を使用して、ネットワーク パスが正常であることを確認します。

<!-- Source EN PDF p.19, unit 128 -->

有線ネットワークで接続できない機器（タブレットなど）の場合：

<!-- Source EN PDF p.19, unit 129 -->

1. PCとEVBをUSBケーブルで接続します（ADBと同じポート）

<!-- Source EN PDF p.19, unit 130 -->

2. 電源を入れてシステムに入ります

<!-- Source EN PDF p.19, unit 131 -->

3. 設定を開く

<!-- Source EN PDF p.19, unit 132 -->

4. ネットワークとインターネットを入力してください

<!-- Source EN PDF p.19, unit 133 -->

5. ホットスポットとテザリングを入力してください

<!-- Source EN PDF p.19, unit 134 -->

6. USBテザリングをオンにする

<!-- Source EN PDF p.19, unit 135 -->

7. adb シェルをデバイス側に追加する

<!-- Source EN PDF p.19, unit 136 -->

8. ifconfig usb0 を実行して IP アドレスを表示します。

<!-- Source EN PDF p.19, unit 137 -->

9. PCまたはデバイス側のコマンドラインでpingを使用して、ネットワークパスが正常であることを確認します。

<!-- Source EN PDF p.20, unit 138 -->

rkaiq_tool_server(必要なサービスアプリケーションやその他の依存ファイルがデバイス側にある場合は、rkaiq_tool_serverを直接実行するだけです)を実行するために必要な操作:

<!-- Source EN PDF p.20, unit 139 -->

1. SDKでrkaiq_tool_serverとrkaiq_3A_serverをコンパイルして取得

<!-- Source EN PDF p.20, unit 140 -->

2. SDK のパス: 外部/rkaiq_tool_server、ファームウェアはユーザデバッグ版でなければなりません

<!-- Source EN PDF p.20, unit 141 -->

3. android.hardware.camera.provider@2.4-service.rc ファイルをボード上のパスの下の /vendor/etc/init/ にプッシュします。

<!-- Source EN PDF p.20, unit 142 -->

4. /vendor/etc/init/ パスを入力し、コマンドを実行して権限を変更します: chmod 644 android.hardware.camera.provider@2.4-service.rc

<!-- Source EN PDF p.20, unit 143 -->

5. rkaiq_tool_server と rkaiq_3A_server をボードの /vendor/bin/ パスにプッシュ

<!-- Source EN PDF p.20, unit 144 -->

6. /vendor/bin/ パスを入力して、コマンドを実行して、権限を変更します。chmod 755 rkaiq_tool_server (および rkaiq_3A_server)

<!-- Source EN PDF p.20, unit 145 -->

7. キャッシュのフラッシュ コマンドを実行します: sync

<!-- Source EN PDF p.20, unit 146 -->

8. デバイスを再起動します

<!-- Source EN PDF p.20, unit 147 -->

9. コマンド setenforce 0 を実行します。

<!-- Source EN PDF p.20, unit 148 -->

10. カメラAPKを開く

<!-- Source EN PDF p.20, unit 149 -->

11. rkaiq_tool_serverを実行します

<!-- Source EN PDF p.20, unit 150 -->

ADB 操作の例:

<!-- Source EN PDF p.20, unit 151 -->

```sh
#The following commands are run in cmd on the PC side
adb root
adb remount
adb push android.hardware.camera.provider@2.4-service.rc /vendor/etc/init/
adb push rkaiq_tool_server /vendor/bin/
adb shell

# The following commands are executed in adb shell terminal
chmod 644 /vendor/etc/init/android.hardware.camera.provider@2.4-service.rc
chmod 755 /vendor/bin/rkaiq_tool_server
sync
reboot

# After restart, enter adb shell again
# disable SELinux
setenforce 0
# Manually run the camera apk first
# Then run tool server
/vendor/bin/rkaiq_tool_server &
```

<!-- Source EN PDF p.20, unit 152 -->

複数のカメラの例:

<!-- Source EN PDF p.20, unit 153 -->

```sh
#If there are 2 sensors in the device and you need to switch to another sensor for tuning, run tool server as follows:
/vendor/bin/rkaiq_tool_server -d 1 &
```

<!-- Source EN PDF p.21, unit 154 -->

注: 「新規」機能によって生成された IQ パラメータの初期バージョンをデバイスにプッシュした後、次の操作を使用してカメラ アプリケーションをリセットし、ToolServer を再度実行します。クラッシュ、スタック、オンラインチューニングの失敗、プレビューできないなどの異常な問題が発生した場合は、次の手順に従ってツールを再接続してみてください。

<!-- Source EN PDF p.21, unit 155 -->

```sh
source /vendor/etc/camera/reset_camera.sh
# run camera apk
/vendor/bin/rkaiq_tool_server &
```

<!-- Source EN PDF p.21, unit 156 -->

#### 3.1.2 Linux {#312-linux}

<!-- Source EN PDF p.21, unit 157 -->

##### 3.1.2.1 RK356X & RK3588 & RV1106 {#3121-rk356x--rk3588--rv1106}

<!-- Source EN PDF p.21, unit 158 -->

有線ネットワークを使用して接続できるデバイスの場合:

<!-- Source EN PDF p.21, unit 159 -->

1. ネットワークケーブルを使用してデバイスをルーターに接続します

<!-- Source EN PDF p.21, unit 160 -->

2. ifconfig コマンドを使用してデバイスの IP アドレスを表示します

<!-- Source EN PDF p.21, unit 161 -->

3. PC も同じルーター (有線または無線) に接続されています。

<!-- Source EN PDF p.21, unit 162 -->

4. PC の IP アドレスを確認し、PC またはデバイスのコマンド ラインで ping を使用して、ネットワーク パスが正常であることを確認します。

<!-- Source EN PDF p.21, unit 163 -->

有線ネットワークを使用して接続できないデバイスの場合:

<!-- Source EN PDF p.21, unit 164 -->

1. RNDIS サービスを開始してみます

<!-- Source EN PDF p.21, unit 165 -->

2. ifconfig コマンドを使用してデバイスの IP アドレスを表示します

<!-- Source EN PDF p.21, unit 166 -->

3. PCまたはデバイス側のコマンドラインでpingを使用して、ネットワークパスが正常であることを確認します。

<!-- Source EN PDF p.21, unit 167 -->

rkaiq_tool_server(必要なサービスアプリケーションやその他の依存ファイルがデバイス側にある場合は、rkaiq_tool_serverを直接実行するだけです)を実行するために必要な操作:

<!-- Source EN PDF p.21, unit 168 -->

1. SDKでrkaiq_tool_serverとlibrkmedia.soをコンパイルして取得

<!-- Source EN PDF p.21, unit 169 -->

2. librkmedia.so ファイルをボードの /data/ パスにプッシュします

<!-- Source EN PDF p.21, unit 170 -->

3. /data/ パスを入力し、権限変更コマンドを実行します: chmod 777 librkmedia.so

<!-- Source EN PDF p.21, unit 171 -->

4. rkaiq_tool_server ファイルをボードの /data/ パスにプッシュします

<!-- Source EN PDF p.21, unit 172 -->

5. /data/ パスを入力し、権限変更コマンドを実行します: chmod 777 rkaiq_tool_server

<!-- Source EN PDF p.21, unit 173 -->

6. キャッシュのフラッシュ コマンドを実行します: sync

<!-- Source EN PDF p.21, unit 174 -->

7. デバイスを再起動します

<!-- Source EN PDF p.21, unit 175 -->

8. カメラアプリを実行する

<!-- Source EN PDF p.21, unit 176 -->

9. rkaiq_tool_serverを実行します

<!-- Source EN PDF p.22, unit 177 -->

ADB 操作の例:

<!-- Source EN PDF p.22, unit 178 -->

```sh
#The following commands are run in cmd on the PC side
adb root
adb remount
adb push librkmedia.so /data/
adb push rkaiq_tool_server /data/
adb shell

# The following commands are executed in adb shell
chmod 777 /data/rkaiq_tool_server
sync
reboot

# After restart, enter adb shell again
# Run the camera app first
/data/rkaiq_tool_server &
```

<!-- Source EN PDF p.22, unit 179 -->

### 3.2 ToolServer パラメーターの説明 {#32-toolserver-parameter-instructions}

<!-- Source EN PDF p.22, unit 180 -->

ここでは、rkaiq_tool_serverのパラメータと構成の簡単な説明です。

<!-- Source EN PDF p.22, unit 181 -->

-d: センサーの選択。デバイス内に調整する必要があるセンサーが複数ある場合、0/1/2 などのデバイス番号を使用して、使用するセンサーを選択できます。デフォルト値は 0 です。特定のデバイス番号のクエリ方法については、次の説明を参照してください。 media-ctl -p -d /dev/mediaX (X=0/1/2/3...) 出力にはトポロジ構造があり、その中のノードにはセンサー名が含まれます。たとえば、「m01_b_ov8858 2-0036」、m01 は mNN に対応し、NN は 2 桁のセンサー インデックスです。パラメータ設定は次のようになります。 -d 1、1は上記のNNに相当します。2桁未満の場合は前に0を付ける必要はありません

<!-- Source EN PDF p.22, unit 182 -->

-s: YUV キャプチャ用のビデオノードを選択します。デフォルト値は、自動的に iqtool ノードを検索するか、mainPath または selfPath に手動で指定できます。

<!-- Source EN PDF p.22, unit 183 -->

-r: RTSP スイッチ、0 はオフ、1 はオン、デフォルト値は 0、オンになった後、CaptureTool の Start RTSP 機能を使用できます。

<!-- Source EN PDF p.22, unit 184 -->

-i: IQ ファイル パス。パスが変更された場合、このパラメータは同期的に変更される必要があります。-r パラメータが 0 の場合は無視できます。

<!-- Source EN PDF p.22, unit 185 -->

-w/-h: RTSP ビデオ ストリーム プレビューの出力解像度を構成します。解像度は、要件を満たすために ISP 出力サイズに基づいてスケーリングされます。デフォルト値は 1920/1080 です。

<!-- Source EN PDF p.22, unit 186 -->

-n: 連続 Raw 画像のオンライン キャプチャに使用されるバッファの数。デフォルト値は 4 です。大量の連続 Raw 画像をキャプチャする必要がある場合は、このパラメータを増やすことをお勧めします。

<!-- Source EN PDF p.22, unit 187 -->

-f: オフラインフレーム機能の送信フレームレート。デフォルト値は10フレームです。

<!-- Source EN PDF p.23, unit 188 -->

### 3.3 プラットフォーム設定と IP アドレス {#33-platform-setting--ip-address}

<!-- Source EN PDF p.23, unit 189 -->

1. 図 3-3-1 に示すように、初期設定ウィンドウである RKISP Tuner を開きます。

<!-- Source EN PDF p.23, unit 190 -->

![英語PDF、23ページからの技術図](/docs/rockchip-iq-tools/assets/en-p023-figure-01.webp)

<!-- Source EN PDF p.23, unit 191 -->

図3-3-1

<!-- Source EN PDF p.23, unit 192 -->

2. チップを選択し、前のセクションで取得したIPアドレスを入力すると、ポート番号はデフォルトで5543です(特別な要件がなければ変更しないでください)、rkaiq_tool_serverが正しく実行されていることを確認してください。接続後、rkaiq_tool_serverに接続します。サードパーティのツールをプレビューする必要がある場合は、特定の操作の3章を参照してください。

<!-- Source EN PDF p.23, unit 193 -->

3. [OK] をクリックすると、図 3-3-2 に示すように、選択したチップとバージョンのチューニング UI が表示されます。

<!-- Source EN PDF p.23, unit 194 -->

![英語PDF、23ページからの技術図](/docs/rockchip-iq-tools/assets/en-p023-figure-02.webp)

<!-- Source EN PDF p.23, unit 195 -->

図3-3-2

<!-- Source EN PDF p.24, unit 196 -->

### 3.4 新しいセンサー構成と IQ ファイルの生成 {#34-generate-new-sensor-configuration-and-iq-file}

<!-- Source EN PDF p.24, unit 197 -->

1. 「ファイル」－「新規」ボタンをクリックします。

<!-- Source EN PDF p.24, unit 198 -->

![英語版PDFからの技術図、ページ24](/docs/rockchip-iq-tools/assets/en-p024-figure-01.webp)

<!-- Source EN PDF p.24, unit 199 -->

図3-4-1

<!-- Source EN PDF p.24, unit 200 -->

![英語版PDFからの技術図、ページ24](/docs/rockchip-iq-tools/assets/en-p024-figure-02.webp)

<!-- Source EN PDF p.24, unit 201 -->

図3-4-2

<!-- Source EN PDF p.24, unit 202 -->

2. センサーリストの右側にある「新規」ボタンをクリックして、センサー情報ページを開きます。

<!-- Source EN PDF p.24, unit 203 -->

![英語版PDFからの技術図、ページ24](/docs/rockchip-iq-tools/assets/en-p024-figure-03.webp)

<!-- Source EN PDF p.24, unit 204 -->

図3-4-3

<!-- Source EN PDF p.25, unit 205 -->

3. センサー情報を入力後、「ファイル」－「センサーリストにエクスポート」ボタンをクリックします。

<!-- Source EN PDF p.25, unit 206 -->

![英語PDF、25ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p025-figure-01.webp)

<!-- Source EN PDF p.25, unit 207 -->

図3-4-4

<!-- Source EN PDF p.25, unit 208 -->

4. 保存したセンサー名を入力し、「OK」をクリックして構成を保存します。

<!-- Source EN PDF p.25, unit 209 -->

![英語PDF、25ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p025-figure-02.webp)

<!-- Source EN PDF p.25, unit 210 -->

図3-4-5

<!-- Source EN PDF p.25, unit 211 -->

5. 設定ページを閉じると、[生成された新しい IQ ファイル] ウィンドウのセンサー リストに新しいセンサー名が表示されます。

<!-- Source EN PDF p.25, unit 212 -->

![英語PDF、25ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p025-figure-03.webp)

<!-- Source EN PDF p.25, unit 213 -->

図3-4-6

<!-- Source EN PDF p.25, unit 214 -->

6. センサーを選択し、「IQ ファイルの生成」をクリックすると、IQ ファイルが生成されます。

<!-- Source EN PDF p.25, unit 215 -->

### 3.5 パラメータとシーン選択のロードと保存 {#35-load-and-save-parameters--scene-selection}

<!-- Source EN PDF p.25, unit 216 -->

1. 「ファイル」－「開く...」をクリックし、読み込むIQファイルを選択します。

<!-- Source EN PDF p.25, unit 217 -->

![英語PDF、25ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p025-figure-04.webp)

<!-- Source EN PDF p.25, unit 218 -->

図3-5-1

<!-- Source EN PDF p.26, unit 219 -->

2. 「シーン選択」ウィンドウに、IQ ファイル内のシーンの各グループの名前が表示され、調整するシーンを選択して、「OK」をクリックします。

<!-- Source EN PDF p.26, unit 220 -->

![英語PDF、ページ26の技術的な図](/docs/rockchip-iq-tools/assets/en-p026-figure-01.webp)

<!-- Source EN PDF p.26, unit 221 -->

図3-5-2

<!-- Source EN PDF p.26, unit 222 -->

3. この時点で、IQ ファイルは UI テンプレート パラメータと比較され、それらの違いは異なるメンバー リストに表示されます。左側のリストは IQ ファイル内の欠落パラメータを示し、右側のリストは IQ ファイル内に存在するが UI テンプレートで削除または名前変更されたパラメータを示します。

<!-- Source EN PDF p.26, unit 223 -->

![英語PDF、ページ26の技術的な図](/docs/rockchip-iq-tools/assets/en-p026-figure-02.webp)

<!-- Source EN PDF p.26, unit 224 -->

図3-5-3

<!-- Source EN PDF p.27, unit 225 -->

4. 図 3-5-4 および 3-5-5 に示すように、[ファイル] - [名前を付けて保存...] をクリックすると、手順 2 で選択したシーン パラメータにパラメータを保存したり、新しいシーン パラメータとして保存したり、選択したモジュール パラメータのみの保存をサポートしたり、参照用に右側のリストに変更されたパラメータを表示したりできます。

<!-- Source EN PDF p.27, unit 226 -->

![英語版PDF、27ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p027-figure-01.webp)

<!-- Source EN PDF p.27, unit 227 -->

図3-5-4

<!-- Source EN PDF p.27, unit 228 -->

![英語版PDF、27ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p027-figure-02.webp)

<!-- Source EN PDF p.27, unit 229 -->

図3-5-5

<!-- Source EN PDF p.27, unit 230 -->

### 3.6 センサー情報の編集 {#36-edit-sensor-information}

<!-- Source EN PDF p.27, unit 231 -->

1. IQ パラメータ ファイルをロードするには、前のセクションの手順を参照してください。

<!-- Source EN PDF p.27, unit 232 -->

2. [調整] - [センサー情報の編集] をクリックして、センサー情報設定インターフェイスを開きます。

<!-- Source EN PDF p.27, unit 233 -->

![英語版PDF、27ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p027-figure-03.webp)

<!-- Source EN PDF p.27, unit 234 -->

図3-6-1

<!-- Source EN PDF p.28, unit 235 -->

![英語版PDF、28ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p028-figure-01.webp)

<!-- Source EN PDF p.28, unit 236 -->

図3-6-2

<!-- Source EN PDF p.28, unit 237 -->

3. 「ファイル」－「センサーリストからインポート」をクリックします。

<!-- Source EN PDF p.28, unit 238 -->

![英語版PDF、28ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p028-figure-02.webp)

<!-- Source EN PDF p.28, unit 239 -->

図3-6-3

<!-- Source EN PDF p.28, unit 240 -->

4. 以下に示すようにセンサーを選択します。

<!-- Source EN PDF p.28, unit 241 -->

![英語版PDF、28ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p028-figure-03.webp)

<!-- Source EN PDF p.28, unit 242 -->

図3-6-4

<!-- Source EN PDF p.29, unit 243 -->

5. 「OK」をクリックして構成パラメータをインポートします。

<!-- Source EN PDF p.29, unit 244 -->

6. 「センサー情報」ウィンドウを閉じます。

<!-- Source EN PDF p.29, unit 245 -->

7. センサー名がセンサー リストに見つからない場合、ユーザーはセンサー データ シートを参照して、[センサー情報] ウィンドウで新しい構成を作成できます。

<!-- Source EN PDF p.29, unit 246 -->

### 3.7 Raw および YUV イメージのキャプチャ {#37-capture-raw-and-yuv-images}

<!-- Source EN PDF p.29, unit 247 -->

#### 3.7.1 Raw 画像をオフラインでキャプチャする {#371-capture-raw-image-offline}

<!-- Source EN PDF p.29, unit 248 -->

1. 「ツール」－「RKキャプチャツール」をクリックします。

<!-- Source EN PDF p.29, unit 249 -->

![英語版PDF、29ページからの技術図](/docs/rockchip-iq-tools/assets/en-p029-figure-01.webp)

<!-- Source EN PDF p.29, unit 250 -->

図3-7-1-1

<!-- Source EN PDF p.29, unit 251 -->

2. デバイスIPアドレスが正しく入力されていることを確認してください。Tuneerがrkaiq_tool_serverと正しく接続されている場合は、「デバイスが準備完了」ボタンをクリックすると、

<!-- Source EN PDF p.29, unit 252 -->

![英語版PDF、29ページからの技術図](/docs/rockchip-iq-tools/assets/en-p029-figure-02.webp)

<!-- Source EN PDF p.29, unit 253 -->

図3-7-1-2

<!-- Source EN PDF p.29, unit 254 -->

3. [RTSP ストリーミングの開始] をクリックしてカメラをオンにし、RTSP ビデオ ストリーミングを開始します (オプション)

<!-- Source EN PDF p.30, unit 255 -->

1) Android: [RTSP ストリーミングの開始] をクリックした後、サードパーティの再生ツールを使用して rtsp://192.168.10.104:1234/v を開いてプレビューできます。このとき、デバイス上のカメラ APK は切断されます。カメラを使用したい場合は、まず [RTSP ストリーミングの停止] をクリックしてから、[チューニング モードに切り替える] をクリックしてカメラを開きます。

<!-- Source EN PDF p.30, unit 256 -->

2) Linux: ボード上で他のカメラ デバイスが実行されている場合は、ボードを終了してから ToolServer を実行します。 [RTSP ストリーミングの開始] をクリックした後、サードパーティの再生ツールを直接使用して rtsp://192.168.10.104/live/0 を開いてプレビューできます。

<!-- Source EN PDF p.30, unit 257 -->

4. チューニングするセンサーの名前を選択します。

<!-- Source EN PDF p.30, unit 258 -->

![英語PDF、30ページからの技術図](/docs/rockchip-iq-tools/assets/en-p030-figure-01.webp)

<!-- Source EN PDF p.30, unit 259 -->

図3-7-1-3

<!-- Source EN PDF p.30, unit 260 -->

5. 使用時に区別できるように、正しい解像度、光源、モジュール名を選択してください。

<!-- Source EN PDF p.30, unit 261 -->

6. ゲイン、露出時間、数値などのパラメータを設定します。

<!-- Source EN PDF p.30, unit 262 -->

7. 「手動キャプチャーの開始」ボタンをクリックします。

<!-- Source EN PDF p.30, unit 263 -->

8. キャプチャされた RAW 画像は、右側の [Raw プレビューと統計] に表示されます。

<!-- Source EN PDF p.30, unit 264 -->

9. ヒストグラム情報、最大/最小/平均輝度、グローバル WB ゲインなどもここで確認できます。

<!-- Source EN PDF p.30, unit 265 -->

10. 生の画像はデフォルトで./raw_capture/moduleの名前/に保存されます。

<!-- Source EN PDF p.31, unit 266 -->

![英語PDF、31ページからの技術図](/docs/rockchip-iq-tools/assets/en-p031-figure-01.webp)

<!-- Source EN PDF p.31, unit 267 -->

図3-7-1-4 Gain=5x ExpTime=0.01sでシングルフレームの生画像をキャプチャ

<!-- Source EN PDF p.31, unit 268 -->

#### 3.7.2 YUV 画像をオンラインでキャプチャする {#372-capture-yuv-image-online}

<!-- Source EN PDF p.31, unit 269 -->

1. カメラ アプリを開き、デバイスのプレビューが正しく動作することを確認します。

<!-- Source EN PDF p.31, unit 270 -->

2. ToolServer を実行し、ツールの IP アドレスを入力してデバイスに接続します。

<!-- Source EN PDF p.31, unit 271 -->

3. オンライン キャプチャに切り替え、センサー名に名前を入力します。これが YUV ファイル名のプレフィックスになります。

<!-- Source EN PDF p.31, unit 272 -->

4. 連続したフレームをキャプチャする必要がある場合は、Frame Num で数値を設定します。

<!-- Source EN PDF p.31, unit 273 -->

5. キャプチャ YUV をクリックすると、画像がプレビューできます。図 3-7-2-1 に示すように、ファイルは raw_capture/yuv/ に保存されます。

<!-- Source EN PDF p.31, unit 274 -->

![英語PDF、31ページからの技術図](/docs/rockchip-iq-tools/assets/en-p031-figure-02.webp)

<!-- Source EN PDF p.31, unit 275 -->

図3-7-2-1

<!-- Source EN PDF p.32, unit 276 -->

#### 3.7.3 オンラインで生画像をキャプチャする {#373-capture-raw-image-online}

<!-- Source EN PDF p.32, unit 277 -->

1. カメラ アプリを開き、デバイス上のプレビューが機能することを確認します。

<!-- Source EN PDF p.32, unit 278 -->

2. ToolServerを実行し、ツール側でIPアドレスを入力し、デバイスに接続します。

<!-- Source EN PDF p.32, unit 279 -->

3. オンライン キャプチャに切り替え、センサー名に名前を入力します。これが Raw ファイル名のプレフィックスになります。

<!-- Source EN PDF p.32, unit 280 -->

4. 連続フレームをキャプチャする必要がある場合は、Frame Num で数値を設定します。

<!-- Source EN PDF p.32, unit 281 -->

5. キャプチャの未加工をクリックすると、画像はプレビューで表示することができ、図3-3-1に示すように、ファイルはraw_capture/に保存されます。

<!-- Source EN PDF p.32, unit 282 -->

![英語版PDF、32ページからの技術図](/docs/rockchip-iq-tools/assets/en-p032-figure-01.webp)

<!-- Source EN PDF p.32, unit 283 -->

図3-7-3-1

<!-- Source EN PDF p.32, unit 284 -->

Rawオンライン撮影時の最大連続フレーム数について

<!-- Source EN PDF p.32, unit 285 -->

連続フレームの最大数は、適用されるキャッシュ バッファの数によって異なります。このパラメーターは、ToolServer の -n パラメーターを通じて構成できます。バッファの数が多いほど、1 回のパフォーマンスでより多くの連続フレームをキャプチャできます。バッファの数がキャプチャされたフレームの数より少ない場合、フレームがドロップされる可能性があります。構成できるバッファの数は、カーネルによって割り当てられたキャッシュの数とメモリ サイズによっても異なります。カーネル部分については、次の例を参照してください。

<!-- Source EN PDF p.33, unit 286 -->

![英語PDF、33ページからの技術図](/docs/rockchip-iq-tools/assets/en-p033-figure-01.webp)

パッチ画像を以下に完全に転写します。オリジナルは比較のために残されています。これはソースの断片であり、任意のカーネルへの適用が保証されたパッチではありません。

```diff
diff --git a/include/media/videobuf2-core.h b/include/media/videobuf2-core.h
index 3f4f171..ee359c5 100644
--- a/include/media/videobuf2-core.h
+++ b/include/media/videobuf2-core.h
@@ -19,7 +19,7 @@
 #include <linux/bitops.h>
 #include <media/media-request.h>

-#define VB2_MAX_FRAME (64)
+#define VB2_MAX_FRAME (128)
 #define VB2_MAX_PLANES (8)

 /**
diff --git a/include/uapi/linux/videodev2.h b/include/uapi/linux/videodev2.h
index d900af7..592fccc 100644
--- a/include/uapi/linux/videodev2.h
+++ b/include/uapi/linux/videodev2.h
@@ -70,7 +70,7 @@
 /*
  * Common stuff for both V4L1 and V4L2
  * Moved from videodev.h
  */
-#define VIDEO_MAX_FRAME        64
+#define VIDEO_MAX_FRAME        128
 #define VIDEO_MAX_PLANES       8
```

<!-- Source EN PDF p.34, unit 287 -->

## 4 校正の説明 {#4-descriptions-of-calibration}

<!-- Source EN PDF p.34, unit 288 -->

各モジュールの校正作業は 3 つの部分で構成されます。

<!-- Source EN PDF p.34, unit 289 -->

1. 画像のキャプチャ: 各モジュールのニーズに応じて、適切な露出を使用して、キャリブレーション ボードまたはシーンの生の画像をキャプチャします。

<!-- Source EN PDF p.34, unit 290 -->

2. キャリブレーション パラメーターの計算: 未処理の画像をインポートし、キャリブレーション パラメーターを計算します。必要に応じて、個々のモジュールで一部のパラメーターを微調整できます。

<!-- Source EN PDF p.34, unit 291 -->

3. パラメータを確認して保存します。各モジュールの規格に従って、校正パラメータが正しいかどうかを判断します。

<!-- Source EN PDF p.34, unit 292 -->

### 4.1 Raw 画像のキャプチャ {#41-capture-raw-images}

<!-- Source EN PDF p.34, unit 293 -->

セクション 3.6 の操作手順を参照してください。

<!-- Source EN PDF p.34, unit 294 -->

### 4.2 BLC キャリブレーション {#42-blc-calibration}

<!-- Source EN PDF p.34, unit 295 -->

#### 4.2.1 基本原則 {#421-basic-principles}

<!-- Source EN PDF p.34, unit 296 -->

センサーには黒レベルがあるため、外光がない場合でも一定の出力電圧があり、センサーの最終出力をこの値から差し引く必要があります。この値を測定するために、まったく露光されないいくつかのピクセルが予約されます。これらのピクセル値の大きさを読み取ることで、光学的黒レベルをリアルタイムで取得できます。このとき、センサーの出力は次のようになります。 Raw = センサー入力 - 光学的黒レベル

<!-- Source EN PDF p.34, unit 297 -->

また、センサー出力の信号対雑音比を考慮して、通常、センサー出力の上にベースペデスタルが配置され、このときの出力は、Raw = センサー入力 - 光学的黒レベル - ペデスタルとなります。

<!-- Source EN PDF p.34, unit 298 -->

センサー構成が異なるため、BLC モジュールの場合、完全な黒のシーンで RAW データをキャプチャすることで最終的な BLC 補正値を取得できます。

<!-- Source EN PDF p.34, unit 299 -->

ここでの補正値は主にゲインと温度の影響を受けるため、異なる ISO で個別に校正する必要があります。 BLC はオフセットであるため、他のモジュールはキャリブレーション時にオフセットを差し引く必要があります。そうしないと、正しいキャリブレーション パラメーターを取得できません。

<!-- Source EN PDF p.34, unit 300 -->

RV1106プラットフォーム:Bayer2DとBayer3Dノイズリダクション時により暗い情報を保持するために、BLCモジュールは、上記の台座であるセンサーOB構成を追加します。 一部のメーカーは、ドライバシーケンスの設定をサポートしているが、いくつかの値は固定値です。

<!-- Source EN PDF p.35, unit 301 -->

データシートまたはドライバーコードを問い合わせることによって確認できます。値の確認が難しい場合は、4.2.4 項の参考値、または Gain=1x で計算した各チャネルの BLC 平均値を使用してください。

<!-- Source EN PDF p.35, unit 302 -->

#### 4.2.2 Raw 画像の要件 {#422-raw-image-requirements}

<!-- Source EN PDF p.35, unit 303 -->

1. 撮影時はレンズを覆い、光が入らないようにしてください。

<!-- Source EN PDF p.35, unit 304 -->

2. キャプチャでは、Gain=1x、2x、4x、8x、16x...Max をトラバースする必要があります (ドライバーが 40x までの最大ゲインをサポートしている場合、Max=32)。

<!-- Source EN PDF p.35, unit 305 -->

3. 露光時間は BLC キャリブレーションに影響を与えず、10ms に統一できます。

<!-- Source EN PDF p.35, unit 306 -->

#### 4.2.3 Raw 画像のキャプチャ {#423-capture-raw-image}

<!-- Source EN PDF p.35, unit 307 -->

1. RK キャプチャ ツールを開き、セクション 3.1 および 3.2 の手順を参照してデバイスに接続し、光源名として不明 (光なし) を選択し、モジュール名として BLC を選択します。

<!-- Source EN PDF p.35, unit 308 -->

2. デバイスまたはモジュールを光のない環境に置き、黒い布やレンズカバーなどを使用してレンズをしっかりと覆ってください。

<!-- Source EN PDF p.35, unit 309 -->

3. [Manual Exposure] ページの [Step] と [2^n] を確認し、Gain Range に従って、Gain Begin=1.0 および Gain End=Max、および ExpTime=0.010 を設定します。

<!-- Source EN PDF p.35, unit 310 -->

4. [手動キャプチャの開始] をクリックして、2 の N 乗のステップで Raw 画像をキャプチャします。

<!-- Source EN PDF p.35, unit 311 -->

5. 右側にキャプチャしたRaw画像が表示されますので、ドロップダウンボックスを切り替えて閲覧したい画像を選択してください。

<!-- Source EN PDF p.35, unit 312 -->

![英語版PDF、ページ35の技術的な図](/docs/rockchip-iq-tools/assets/en-p035-figure-01.webp)

<!-- Source EN PDF p.35, unit 313 -->

図4-2-3-1

<!-- Source EN PDF p.36, unit 314 -->

#### 4.2.4 校正手順 {#424-calibration-procedure}

<!-- Source EN PDF p.36, unit 315 -->

![英語PDF、ページ36の技術的な図](/docs/rockchip-iq-tools/assets/en-p036-figure-01.webp)

<!-- Source EN PDF p.36, unit 316 -->

図4-2-4-1 BLC校正結果

<!-- Source EN PDF p.36, unit 317 -->

1. キャリブレーション ツールを開き、インターフェイスの左上にある [オプションの編集] をクリックして、設定インターフェイスを開き、生画像のサイズ、ビット幅、ベイヤー順を入力します。

<!-- Source EN PDF p.36, unit 318 -->

2. BLC ページを選択し、「Load Raw Files」をクリックして、Raw 画像を保存するフォルダーを選択します。

<!-- Source EN PDF p.36, unit 319 -->

3. インポートされたRaw画像が右側のリストに表示されます。

<!-- Source EN PDF p.36, unit 320 -->

4. カリブレートをクリックして起動します。 RV1106プラットフォーム: リニアモードの校正は、最初にセンサーOB値を入力する必要があります。 参照のために一般的に使用されるOB値は次のとおりです。

<!-- Source EN PDF p.36, unit 321 -->

| メーカー | 参考OB値 |
| --- | --- |
| ギャラクシーコア(gc) | 256 |
| オムニビジョン(ov/os) | 256 |
| サムスン(s5k) | 256 |
| スマートセンス(sc) | 256 |
| ソニー(imx) | ドライバー シーケンスは構成できますが、データシートとドライバー コードのどちらか実際のものを参照することをお勧めします。 |

<!-- Source EN PDF p.36, unit 322 -->

5. キャリブレーションで得られた黒レベルカーブが上軸に表示されます。

<!-- Source EN PDF p.36, unit 323 -->

6. 校正から得られるBLC値はテーブルに表示され、[保存]をクリックします。 注意:

<!-- Source EN PDF p.36, unit 324 -->

1. 機器自体に電源ランプやステータスインジケーターなどが付いている場合は、光漏れがないか注意してください。

<!-- Source EN PDF p.36, unit 325 -->

2. BLC 値が正しくないと、後続のすべてのモジュールのキャリブレーション結果に影響します。後続のキャリブレーションを実行する前に、BLC の結果が正しいことを確認してください。

<!-- Source EN PDF p.37, unit 326 -->

### 4.3 LSC キャリブレーション {#43-lsc-calibration}

<!-- Source EN PDF p.37, unit 327 -->

#### 4.3.1 基本原則 {#431-basic-principles}

<!-- Source EN PDF p.37, unit 328 -->

ルマ シェーディングは、レンズの光学特性によって発生します。レンズ全体としては凸レンズと考えてください。凸レンズの中心部の集光能力が角部よりもはるかに高いため、センサの中心部の光の強度は角部の光強度よりも大きくなります。歪みのないカメラの場合、画像周囲の照明の減衰は次の式に従います。

<!-- Source EN PDF p.37, unit 329 -->

![英語PDF、ページ37の技術的な図](/docs/rockchip-iq-tools/assets/en-p037-figure-01.webp)

<!-- Source EN PDF p.37, unit 330 -->

`cos^4(theta)`

<!-- Source EN PDF p.37, unit 331 -->

#### 4.3.2 Raw 画像の要件 {#432-raw-image-requirements}

<!-- Source EN PDF p.37, unit 332 -->

1. 撮影時はレンズを拡散板で覆ってください（またはDNPライトボックス、積分球などを使用してください）。

<!-- Source EN PDF p.37, unit 333 -->

2. 標準的な照明が付いているライト ボックスで捕獲して下さい、私達は7つの光源を較正することを推薦します:HZ、A、CWF、TL84、D50、D65、D75。

<!-- Source EN PDF p.37, unit 334 -->

3. AC 光源によるフリッカーの発生を防ぐには、10ms の整数倍を使用して露光時間を設定することをお勧めします。

<!-- Source EN PDF p.37, unit 335 -->

4. Raw 画像の最大輝度は約 200 (8 ビット) で、最小輝度は前のセクションで調整した黒レベル値より大幅に大きくなければなりません。

<!-- Source EN PDF p.37, unit 336 -->

5. 以下に示すようなディフューザーを使用することをお勧めします。

<!-- Source EN PDF p.37, unit 337 -->

![英語PDF、ページ37の技術的な図](/docs/rockchip-iq-tools/assets/en-p037-figure-02.webp)

<!-- Source EN PDF p.37, unit 338 -->

図4-3-2-1 オパールディフューザー

<!-- Source EN PDF p.37, unit 339 -->

#### 4.3.3 Raw 画像のキャプチャ {#433-capture-raw-image}

<!-- Source EN PDF p.37, unit 340 -->

1. RK キャプチャ ツールを開き、セクション 3.1 および 3.2 の手順を参照して、デバイスに接続し、モジュール名として LSC を選択します。

<!-- Source EN PDF p.37, unit 341 -->

2. モジュールをライトボックスに入れ、HZ ライトに切り替え、ディフューザーをレンズの近くに置きます。

<!-- Source EN PDF p.38, unit 342 -->

3. HZ 光源を選択し、自動露出ページで最大輝度 (8 ビット) による露出の検索にチェックを入れ、アンチフリッカー (50hz) にチェックを入れて、右側のターゲットの最大輝度を 200±10%、フレーム番号 = 1 に設定します。

<!-- Source EN PDF p.38, unit 343 -->

4. [自動キャプチャの開始] をクリックして未処理の画像をキャプチャします。その間、ツールはプリセットの最大輝度を満たすまで適切な露出を自動的に選択します。

<!-- Source EN PDF p.38, unit 344 -->

5. 光源を A に切り替え、光源の名前を A に変更し、すべての光源が終了するまで手順 4 を繰り返します。

<!-- Source EN PDF p.38, unit 345 -->

![英語版PDFからの技術図、ページ 38](/docs/rockchip-iq-tools/assets/en-p038-figure-01.webp)

<!-- Source EN PDF p.38, unit 346 -->

図4-3-3-1

<!-- Source EN PDF p.38, unit 347 -->

#### 4.3.4 校正手順 {#434-calibration-procedure}

<!-- Source EN PDF p.38, unit 348 -->

1. キャリブレーション ツールを開き、左上隅にある [編集オプション] をクリックし、設定インターフェイスを開き、生画像のサイズ、ビット幅、ベイヤー オーダーを入力します。

<!-- Source EN PDF p.38, unit 349 -->

2. LSC を選択し、「Load Raw Files」をクリックして、すべての RAW イメージをインポートします。

<!-- Source EN PDF p.38, unit 350 -->

3. インポートされた RAW 画像が上のウィンドウに表示されます。

<!-- Source EN PDF p.38, unit 351 -->

4. ライトフォールオフを 100% に変更します。

<!-- Source EN PDF p.38, unit 352 -->

5. 「調整」をクリックして開始します。

<!-- Source EN PDF p.38, unit 353 -->

6. キャリブレーションが完了すると、結果ページで各光源の生の画像を表示できます。

<!-- Source EN PDF p.38, unit 354 -->

7. 「保存」をクリックします。

<!-- Source EN PDF p.38, unit 355 -->

8. ライトフォールオフを 70% に変更し、手順 5 ～ 7 を繰り返します。

<!-- Source EN PDF p.39, unit 356 -->

![英語PDF、39ページからの技術図](/docs/rockchip-iq-tools/assets/en-p039-figure-01.webp)

<!-- Source EN PDF p.39, unit 357 -->

図4-3-4-1

<!-- Source EN PDF p.39, unit 358 -->

![英語PDF、39ページからの技術図](/docs/rockchip-iq-tools/assets/en-p039-figure-02.webp)

<!-- Source EN PDF p.39, unit 359 -->

図4-3-4-2

<!-- Source EN PDF p.39, unit 360 -->

注: 光が明るすぎるか暗すぎるため、ツールは適切な露出パラメータを見つけることができない場合があります。この場合、次の解決策を参照できます。

<!-- Source EN PDF p.39, unit 361 -->

1. 光源の明るさを調整します。

<!-- Source EN PDF p.39, unit 362 -->

2. NDフィルターを使用してください。

<!-- Source EN PDF p.40, unit 363 -->

3. レンズの向きを調整します。

<!-- Source EN PDF p.40, unit 364 -->

4. Gain Range または Exp Range を変更します。

<!-- Source EN PDF p.40, unit 365 -->

5. 自動露出の最大輝度またはしきい値を調整します。

<!-- Source EN PDF p.40, unit 366 -->

6. 代わりに手動露出を使用してください (選択の最小基準は、最小輝度が前のセクションで調整した黒レベル値よりも大幅に大きいことです)。

<!-- Source EN PDF p.40, unit 367 -->

### 4.4 AWB キャリブレーション {#44-awb-calibration}

<!-- Source EN PDF p.40, unit 368 -->

#### 4.4.1 はじめに {#441-introduction}

<!-- Source EN PDF p.40, unit 369 -->

XY、UV、YUVの生の白色点条件、単純なカラーアルゴリズムパラメータ、および標準光源下でのホワイトバランスゲインを校正します。

<!-- Source EN PDF p.40, unit 370 -->

#### 4.4.2 Raw 画像の要件 {#442-raw-image-requirements}

<!-- Source EN PDF p.40, unit 371 -->

RAW 画像をキャプチャするための準備:

<!-- Source EN PDF p.40, unit 372 -->

1. 装置: X-Rite 24 ColorChecker、ライト ボックス(D75、D65、D50、TL84、CWF、A、HZを含む)

<!-- Source EN PDF p.40, unit 373 -->

2. カラー内の最も明るい白いブロックの最大値が [150-240] になるように露出パラメータを調整します。この範囲内では明るいほど良いです (次の CCM で同じ RAW 画像を使用する場合は、より暗い方が良いです)。

<!-- Source EN PDF p.40, unit 374 -->

3. ColorChecker が画面の 1/9 以上を占める Raw 画像のキャプチャ方法:

<!-- Source EN PDF p.40, unit 375 -->

1. RKキャプチャツールを開き、章3.1と3.2を参照してください。デバイスに接続し、モジュールはCCM_AWBを選択します。

<!-- Source EN PDF p.40, unit 376 -->

2. デバイスと ColorChecker をライト ボックスに置き、位置を調整し、ColorChecker を画面の中央にして、できるだけ大きくキャプチャし、デバイスを動かさないでください。

<!-- Source EN PDF p.40, unit 377 -->

3. ライトボックスを開けて光源をHZライトに切り替えます。

<!-- Source EN PDF p.40, unit 378 -->

4. [HZ] を選択し、[自動露出] ページで [最大輝度による露出の検索 (8 ビット)] をチェックし、[アンチフリッカー (50hz)] をチェックして、右側のターゲットの最大輝度を 200±10%、フレーム番号 = 1 に設定します。 (ゲインが 1x の場合、10ms の整数倍では raw 画像をキャプチャできない場合は、アンチフリッカー (50hz) をオフにして再試行してください)

<!-- Source EN PDF p.41, unit 379 -->

![英語版PDF、41ページからの技術図](/docs/rockchip-iq-tools/assets/en-p041-figure-01.webp)

<!-- Source EN PDF p.41, unit 380 -->

図4-4-2-1

<!-- Source EN PDF p.41, unit 381 -->

5. [自動キャプチャの開始] をクリックすると、事前に設定された最大輝度に達するまで、ツールが適切な露出を自動的に選択します。

<!-- Source EN PDF p.41, unit 382 -->

6. 光源を A に切り替え、光源に A という名前を付け、すべての光源が終了するまで前の手順を繰り返します。

<!-- Source EN PDF p.41, unit 383 -->

たとえば、デモザイク後のキャリブレーション生画像は次のとおりです。

<!-- Source EN PDF p.41, unit 384 -->

![英語版PDF、41ページからの技術図](/docs/rockchip-iq-tools/assets/en-p041-figure-02.webp)

<!-- Source EN PDF p.41, unit 385 -->

図4-4-2-2

<!-- Source EN PDF p.42, unit 386 -->

#### 4.4.3 キャリブレーションツールの概要 {#443-calibration-tool-introduction}

<!-- Source EN PDF p.42, unit 387 -->

1. UV、XYドメインの白色点条件、YUVドメインのTH値を調整します。

<!-- Source EN PDF p.42, unit 388 -->

![英語版PDF、42ページからの技術図](/docs/rockchip-iq-tools/assets/en-p042-figure-01.webp)

<!-- Source EN PDF p.42, unit 389 -->

図4-4-3-1

<!-- Source EN PDF p.42, unit 390 -->

![英語版PDF、42ページからの技術図](/docs/rockchip-iq-tools/assets/en-p042-figure-02.webp)

<!-- Source EN PDF p.42, unit 391 -->

図4-4-3-2

<!-- Source EN PDF p.42, unit 392 -->

2. UV および XY ドメインの白色点条件を調整する手順

<!-- Source EN PDF p.42, unit 393 -->

a) マウスを使用して、座標系内の光源の白色点領域の四隅をドラッグし、位置とサイズを調整します。

<!-- Source EN PDF p.42, unit 394 -->

b) 座標系の空白領域でマウスをドラッグして、表示範囲を調整します。

<!-- Source EN PDF p.42, unit 395 -->

c) スクロール ホイールを使用してズームインおよびズームアウトし、スケールを調整します。

<!-- Source EN PDF p.42, unit 396 -->

d) Exclude WPC Range パラメータは、非白色点領域と追加光源白色点領域を設定できます。

<!-- Source EN PDF p.42, unit 397 -->

3. 「AWB シミュレーション」ボタンをクリックすると、この機能を使用して、元の画像の白色点を検出し、WB ゲインと白色点の数を計算し、指定したピクセルを UV および XY ドメインにマッピングして、正しい白色点の状態を確認できます。

<!-- Source EN PDF p.43, unit 398 -->

![英語版PDF、ページ43の技術的な図](/docs/rockchip-iq-tools/assets/en-p043-figure-01.webp)

<!-- Source EN PDF p.43, unit 399 -->

図4-4-3-3

<!-- Source EN PDF p.44, unit 400 -->

a) 以下に示すように、「LoadImage」をクリックして生画像をインポートすると、白色点情報が印刷されます。異なる光源の白色点は異なる色で表示されます。 WP Number、RGain、BGainの3つのテキストボックスに、中枠と大枠の白色点の数、RGain累積、BGain累積が表示されます。

<!-- Source EN PDF p.44, unit 401 -->

![英語PDF、44ページからの技術図](/docs/rockchip-iq-tools/assets/en-p044-figure-01.webp)

<!-- Source EN PDF p.44, unit 402 -->

図4-4-3-4

<!-- Source EN PDF p.45, unit 403 -->

b) 画像内の任意の位置 (下図の黒い矢印) をクリックすると、UV ドメイン軸と XY ドメイン (小さな黒い四角形) にマッピングされ、その点が白色点の範囲内にあるかどうかを確認するのに便利です。同時に、その点の R G B U V X Y RGain BGain (赤枠部分) が表示され、その点以降の u と th が yuv 領域の各光源と標準白色点からの偏差距離 (緑枠部分の 3 列に相当) にマッピングされます。

<!-- Source EN PDF p.45, unit 404 -->

![英語版PDF、45ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p045-figure-01.webp)

<!-- Source EN PDF p.45, unit 405 -->

図4-4-3-5

<!-- Source EN PDF p.45, unit 406 -->

![英語版PDF、45ページ目からの技術図](/docs/rockchip-iq-tools/assets/en-p045-figure-02.webp)

<!-- Source EN PDF p.45, unit 407 -->

図4-4-3-6

<!-- Source EN PDF p.46, unit 408 -->

#### 4.4.4 校正手順 {#444-calibration-procedure}

<!-- Source EN PDF p.46, unit 409 -->

1. キャリブレーション ツールを開き、[オプションの編集] をクリックして設定ウィンドウを開き、生画像のサイズ、センサー bpp、およびベイヤー次数を入力します。

<!-- Source EN PDF p.46, unit 410 -->

2. AWB キャリブレーションの前に、BLC および LSC キャリブレーションを完了する必要があります。

<!-- Source EN PDF p.46, unit 411 -->

3. ロード・ロー・ファイルをクリックして、A、CWF、D50、D65、D75、HZ、TL84(我々はこれらの7つの光源をお勧め)の生画像をインポートします。

<!-- Source EN PDF p.46, unit 412 -->

4. 「Find Chart」をクリックして、カラーブロック検索 GUI を開きます。インポートした画像がミラーリングされている場合は、右側の反転機能領域で反転できます。現在のバージョンでは、水平方向と垂直方向の反転がサポートされています。

<!-- Source EN PDF p.46, unit 413 -->

![英語版PDFからの技術図、ページ46](/docs/rockchip-iq-tools/assets/en-p046-figure-01.webp)

<!-- Source EN PDF p.46, unit 414 -->

図4-4-4-1

<!-- Source EN PDF p.46, unit 415 -->

a) 図 4-4-4-1 に示すように、左上、右上、左下、右下の赤枠中央の点をドラッグして統計領域を調整し、統計領域が各カラー ブロックの中心に来るようにしてください。

<!-- Source EN PDF p.46, unit 416 -->

b) 図 4-4-4-2 に示すように、[FindChart] をクリックしてすべての光源のカラー ブロックを特定します。

<!-- Source EN PDF p.47, unit 417 -->

![英語PDF、ページ47の技術的な図](/docs/rockchip-iq-tools/assets/en-p047-figure-01.webp)

<!-- Source EN PDF p.47, unit 418 -->

図4-4-4-2

<!-- Source EN PDF p.47, unit 419 -->

c) メニューから別の光源を選択し、カラーパッチの検出結果が正しいことを確認します。検出が正しければ、図 4-4-4-4 に示すようになります。図4-4-4-3のように検出結果の位置が間違っている場合は、別途再検出すればよいだけです。モードで「現在のチャートを検索」を選択し、検出結果が正しくなるまで手順 a) と b) を繰り返します。

<!-- Source EN PDF p.47, unit 420 -->

![英語PDF、ページ47の技術的な図](/docs/rockchip-iq-tools/assets/en-p047-figure-02.webp)

<!-- Source EN PDF p.47, unit 421 -->

図4-4-4-3

<!-- Source EN PDF p.48, unit 422 -->

![英語版PDF、ページ48の技術的な図](/docs/rockchip-iq-tools/assets/en-p048-figure-01.webp)

<!-- Source EN PDF p.48, unit 423 -->

図4-4-4-4

<!-- Source EN PDF p.48, unit 424 -->

d) 保存ボタンをクリックして検出を完了します。

<!-- Source EN PDF p.48, unit 425 -->

5. 「調整」をクリックして開始します。 30秒ほどかかります。以下の初期白色点条件とその他のパラメータが得られます。 UV および XY ドメインの座標系における異なる色のドットは、UV および XY 色空間内の各光源によってキャプチャされた ColorChecker 内のカラー ブロック値の位置を表し、長方形のボックスはさまざまな光源の白色点の状態を表します。

<!-- Source EN PDF p.48, unit 426 -->

![英語版PDF、ページ48の技術的な図](/docs/rockchip-iq-tools/assets/en-p048-figure-02.webp)

<!-- Source EN PDF p.48, unit 427 -->

図4-4-4-5

<!-- Source EN PDF p.49, unit 428 -->

![英語PDF、ページ49の技術的な図](/docs/rockchip-iq-tools/assets/en-p049-figure-01.webp)

<!-- Source EN PDF p.49, unit 429 -->

図4-4-4-6

<!-- Source EN PDF p.49, unit 430 -->

6. AWBシミュレーションをクリックし、A、CWF、D50、D65、D75、HZ、TL84の生画像を白点検出精度をチェックします。

<!-- Source EN PDF p.49, unit 431 -->

7. UV ドメイン、XY ドメイン、または YUV の TH のフレームを変更して、各光源下での ColorChecker の白色点検出をより正確にします。

<!-- Source EN PDF p.49, unit 432 -->

8. [保存] をクリックし、AWB シミュレーション インターフェイスで [シミュレータの実行] をクリックして、インポートされた光源イメージの白色点検出結果を表示します。

<!-- Source EN PDF p.49, unit 433 -->

9. 各光源の白色点検出が適切になるまで、手順 6 ～ 8 を繰り返します。

<!-- Source EN PDF p.50, unit 434 -->

注:

<!-- Source EN PDF p.50, unit 435 -->

1. 条件を調整し、白い点 (19、20、21、および 22 ブロックでマークされた点) がボックスの内側に、白くない点がボックスの外側になるように最善を尽くします。

<!-- Source EN PDF p.50, unit 436 -->

2. 黒い人体ローカスの全ての光源の中央ボックスは、x方向で連続しています。 下の例のようにエラー例:大きなボックス間の小さな間隔が大きいが、中間ボックス間の大きな間隔

<!-- Source EN PDF p.50, unit 437 -->

![英語版PDF、ページ50の技術的な図](/docs/rockchip-iq-tools/assets/en-p050-figure-01.webp)

<!-- Source EN PDF p.50, unit 438 -->

正しい例は次のとおりです。

<!-- Source EN PDF p.50, unit 439 -->

![英語版PDF、ページ50の技術的な図](/docs/rockchip-iq-tools/assets/en-p050-figure-02.webp)

<!-- Source EN PDF p.50, unit 440 -->

3. A および HZ 光源は、XY ドメインの Y 方向でわずかに小さくすることができ、D50 と D65 は、XY ドメインの Y 方向でわずかに大きくすることができます。

<!-- Source EN PDF p.50, unit 441 -->

4. 非常に近い色温度(CWFおよびTL84)が付いている2つの光源はYの方向に隣接するあるために変えることができます。

<!-- Source EN PDF p.50, unit 442 -->

5. UV ドメインでは、2 つの光源の間にギャップがあってはなりません。

<!-- Source EN PDF p.50, unit 443 -->

6. 異なる光源の領域は重複する可能性がありますが、XY ドメインと UV ドメインの両方で同時に重複することはありません。

<!-- Source EN PDF p.50, unit 444 -->

7. 白色以外の点を除外する場合は、XY 領域の分布を参考に UV 領域を調整します。

<!-- Source EN PDF p.51, unit 445 -->

たとえば、下の図で丸で囲まれた D75 の 7 番目のブロックは HZ 範囲内にあるため、白色点として誤って検出されます。

<!-- Source EN PDF p.51, unit 446 -->

![英語版PDF、ページ51のテクニカルフィギュア](/docs/rockchip-iq-tools/assets/en-p051-figure-01.webp)

<!-- Source EN PDF p.51, unit 447 -->

再調整後、D75 光源の 7 番目のブロックは、xy および uv 空間で同じ光源に存在せず、白色点として認識されなくなります。

<!-- Source EN PDF p.51, unit 448 -->

![英語版PDF、ページ51のテクニカルフィギュア](/docs/rockchip-iq-tools/assets/en-p051-figure-02.webp)

<!-- Source EN PDF p.51, unit 449 -->

8. 非白色点が XY および UV の白色点範囲に含まれる場合、TH を下げるか、非白色点範囲を増やすことによって非白色点を除外することもできます。

<!-- Source EN PDF p.51, unit 450 -->

9. 白色点がXY、UVの白色点範囲内に入っていても白色点ではない場合は、輝度範囲を超えているか、非白色点範囲内に入っているか、TH未満で白色点範囲内に入っていないため除外される可能性があります。 YUV ドメインの白色点間隔内。

<!-- Source EN PDF p.52, unit 451 -->

#### 4.4.5 AWB キャリブレーション結果の例 {#445-example-of-awb-calibration-results}

<!-- Source EN PDF p.52, unit 452 -->

最終的な白色点条件:

<!-- Source EN PDF p.52, unit 453 -->

![英語PDF、ページ52の技術的な図](/docs/rockchip-iq-tools/assets/en-p052-figure-01.webp)

<!-- Source EN PDF p.52, unit 454 -->

図4-4-5-1

<!-- Source EN PDF p.52, unit 455 -->

各光源の白色点検出結果は次のとおりです。

<!-- Source EN PDF p.52, unit 456 -->

![英語PDF、ページ52の技術的な図](/docs/rockchip-iq-tools/assets/en-p052-figure-02.webp)

<!-- Source EN PDF p.53, unit 457 -->

図4-4-5-1A

<!-- Source EN PDF p.53, unit 458 -->

![英語PDF、ページ53の技術的な図](/docs/rockchip-iq-tools/assets/en-p053-figure-01.webp)

<!-- Source EN PDF p.53, unit 459 -->

図4-4-5-2 CWF

<!-- Source EN PDF p.53, unit 460 -->

![英語PDF、ページ53の技術的な図](/docs/rockchip-iq-tools/assets/en-p053-figure-02.webp)

<!-- Source EN PDF p.54, unit 461 -->

図4-4-5-3 D50

<!-- Source EN PDF p.54, unit 462 -->

![英語PDF、ページ54の技術的な図](/docs/rockchip-iq-tools/assets/en-p054-figure-01.webp)

<!-- Source EN PDF p.54, unit 463 -->

図4-4-5-4 D65

<!-- Source EN PDF p.54, unit 464 -->

![英語PDF、ページ54の技術的な図](/docs/rockchip-iq-tools/assets/en-p054-figure-02.webp)

<!-- Source EN PDF p.55, unit 465 -->

図4-4-5-5 D75

<!-- Source EN PDF p.55, unit 466 -->

![英語版PDF、ページ55のテクニカルフィギュア](/docs/rockchip-iq-tools/assets/en-p055-figure-01.webp)

<!-- Source EN PDF p.55, unit 467 -->

図4-4-5-6 HZ

<!-- Source EN PDF p.55, unit 468 -->

![英語版PDF、ページ55のテクニカルフィギュア](/docs/rockchip-iq-tools/assets/en-p055-figure-02.webp)

<!-- Source EN PDF p.55, unit 469 -->

図 4-4-5-7 TL84

<!-- Source EN PDF p.56, unit 470 -->

### 4.5 CCM キャリブレーション {#45-ccm-calibration}

<!-- Source EN PDF p.56, unit 471 -->

#### 4.5.1 Raw 画像の要件 {#451-raw-image-requirements}

<!-- Source EN PDF p.56, unit 472 -->

RAW イメージの要件については、第 4.4 章を参照してください。CCM は AWB の RAW イメージをキャリブレーションに使用できます。また、ガンマカーブは CCM の結果に影響を与えるため、ガンマカーブを変更した場合には CCM パラメータの再調整が必要になる場合があります。この場合、次の章を参照してください。

<!-- Source EN PDF p.56, unit 473 -->

4.5.2、ポイント 12。

<!-- Source EN PDF p.56, unit 474 -->

#### 4.5.2 CCM 校正手順 {#452-ccm-calibration-procedure}

<!-- Source EN PDF p.56, unit 475 -->

1. キャリブレーション ツールを開き、CCM を選択し、[Load Raw Files] をクリックしてすべての RAW イメージをインポートします。インポートされた生の画像がリストに表示されます。

<!-- Source EN PDF p.56, unit 476 -->

![英語PDF、ページ56の技術的な図](/docs/rockchip-iq-tools/assets/en-p056-figure-01.webp)

<!-- Source EN PDF p.56, unit 477 -->

図4-5-2-1

<!-- Source EN PDF p.57, unit 478 -->

2. 「Find Chart」をクリックして、カラーブロック検索 GUI を開きます。

<!-- Source EN PDF p.57, unit 479 -->

![英語PDF、ページ57の技術的な図](/docs/rockchip-iq-tools/assets/en-p057-figure-01.webp)

<!-- Source EN PDF p.57, unit 480 -->

図4-5-2-2

<!-- Source EN PDF p.57, unit 481 -->

3. 左上、右上、左下、右下の赤枠中央の点をドラッグしてサンプリング範囲を調整し、サンプリング範囲が各カラーブロックの中央になるようにしてください。

<!-- Source EN PDF p.57, unit 482 -->

4. 「Find Chart」をクリックしてカラーブロック値のカウントを開始すると、統計エリアが緑色でマークされます。

<!-- Source EN PDF p.57, unit 483 -->

5. リスト内の各光源を確認し、統計領域が正しいかどうかを確認します。

<!-- Source EN PDF p.57, unit 484 -->

![英語PDF、ページ57の技術的な図](/docs/rockchip-iq-tools/assets/en-p057-figure-02.webp)

<!-- Source EN PDF p.57, unit 485 -->

図4-5-2-3

<!-- Source EN PDF p.57, unit 486 -->

6. 検索が完了したら、「保存」をクリックして終了します。

<!-- Source EN PDF p.57, unit 487 -->

7. 図 4-5-2-4 に示すように、彩度を 100% に設定します。

<!-- Source EN PDF p.58, unit 488 -->

![英語版PDF、ページ58のテクニカルフィギュア](/docs/rockchip-iq-tools/assets/en-p058-figure-01.webp)

<!-- Source EN PDF p.58, unit 489 -->

図4-5-2-4

<!-- Source EN PDF p.58, unit 490 -->

8. 「Calibrate」をクリックしてキャリブレーションを開始します。 20秒くらいかかります。

<!-- Source EN PDF p.58, unit 491 -->

9. キャリブレーションが完了すると、計算結果が結果ページに表示されます。

<!-- Source EN PDF p.58, unit 492 -->

10. 「保存」ボタンをクリックします。

<!-- Source EN PDF p.58, unit 493 -->

11. 彩度を 74% に変更し、手順 8 ～ 10 を繰り返します。

<!-- Source EN PDF p.58, unit 494 -->

![英語版PDF、ページ58のテクニカルフィギュア](/docs/rockchip-iq-tools/assets/en-p058-figure-02.webp)

<!-- Source EN PDF p.58, unit 495 -->

図4-5-2-5

<!-- Source EN PDF p.58, unit 496 -->

12. ΔE が大きすぎると、生画像が明るすぎる可能性があります。図 4-5-2-5 の右側にある ColorChecker 画像を右クリックし、[現在を保存] をクリックして画像を保存し、各カラー パッチが露出オーバーか特定のチャンネルが飽和していないかを確認できます (ガンマ カーブを適用した後の CCM キャリブレーションにより、キャリブレーション パッチの飽和が発生する可能性があります)。

<!-- Source EN PDF p.58, unit 497 -->

a) 明るすぎるまたは飽和しすぎるという問題がある場合は、光源のカラー チャートを再キャプチャし、露出を減らし、再校正する必要があります。

<!-- Source EN PDF p.58, unit 498 -->

b) カラーブロックの明るさが正常な場合、問題の原因としては、BLC パラメータの異常、LSC パラメータの異常、レンズの光漏れ (赤外線) などが考えられます。

<!-- Source EN PDF p.58, unit 499 -->

13. 具体的なチューニング方法については、Rockchip_Color_Optimization_Guideを参照してください。

<!-- Source EN PDF p.59, unit 500 -->

### 4.6 NR キャリブレーション {#46-nr-calibration}

<!-- Source EN PDF p.59, unit 501 -->

#### 4.6.1 Raw 画像の要件 {#461-raw-image-requirements}

<!-- Source EN PDF p.59, unit 502 -->

NR モジュールの生画像キャプチャ手順:

<!-- Source EN PDF p.59, unit 503 -->

1. 標準光源を備えたライトボックスで撮影します。明るさを調整できる DC 光源を使用することをお勧めします。

<!-- Source EN PDF p.59, unit 504 -->

2. 図 4-6-1-1 に示すように、グレースケール グラデーション カードを使用する必要があります。

<!-- Source EN PDF p.59, unit 505 -->

![英語PDF、ページ59の技術的な図](/docs/rockchip-iq-tools/assets/en-p059-figure-01.webp)

<!-- Source EN PDF p.59, unit 506 -->

図4-6-1-1

<!-- Source EN PDF p.59, unit 507 -->

3. 露出は、Gain=1x、2x、4x、8x、16x...Max を通過する必要があります (たとえば、最大ゲインが 40x までサポートされている場合、Max=32)。

<!-- Source EN PDF p.59, unit 508 -->

4. 各ゲインで 4 つの Raw 画像、つまりハイライト スタック フレーム、ハイライト シングル フレーム、ローライト スタック フレーム、およびローライト シングル フレームをキャプチャする必要があります。

<!-- Source EN PDF p.59, unit 509 -->

5. ハイライトとローライトは露光時間やライトの明るさを調整することで区別でき、ツール処理により複数フレームと単一フレームが生成されます。

<!-- Source EN PDF p.59, unit 510 -->

6. 次の輝度値はすべて 8 ビットです。

<!-- Source EN PDF p.59, unit 511 -->

7. 低照度画像の要件: 図 4-6-1-1 の最も明るいブロックのピクセル値が 30 に達し (各色ブロックの境界が明確に見えるようにするため、満たさない場合は適切に増やすことができます)、最も暗いブロックのピクセル値が黒レベルに達します (最も明るいブロックのピクセル値がちょうど 30 に達すると満たされます)。

<!-- Source EN PDF p.59, unit 512 -->

8. ハイライト画像の要件: 図 4-6-1-1 の最も明るいブロックのピクセル値は 255 に達し、最も暗いブロックのピクセル値は一般に 60 ～ 70 程度です。

<!-- Source EN PDF p.59, unit 513 -->

9. RK キャプチャ ツールは、最も暗いブロックと最も明るいブロックの設定の明るさに基づいて適切な露出の組み合わせを自動的に検索できる YNR キャプチャ機能を提供します。

<!-- Source EN PDF p.59, unit 514 -->

#### 4.6.2 Raw 画像のキャプチャ {#462-capture-raw-image}

<!-- Source EN PDF p.59, unit 515 -->

1. RK Capture Tool を開き、セクション 3.1 および 3.2 の手順を参照してデバイスを接続します。

<!-- Source EN PDF p.59, unit 516 -->

2. デバイスまたはモジュールをライト ボックスに置き、グラデーション チャートをライト ボックスに貼り付けます。

<!-- Source EN PDF p.59, unit 517 -->

3. グラデーション チャートが画面の中央に移動し、できるだけ写真に近づくようにデバイスの位置を調整します。

<!-- Source EN PDF p.60, unit 518 -->

4. 光源をTL84かCWFに転換して下さい。

<!-- Source EN PDF p.60, unit 519 -->

5. 光源名を TL84 または CWF に変更し、モジュール名を NR_Normal に変更します。

<!-- Source EN PDF p.60, unit 520 -->

6. センサーが Gain=1 ～ 24 をサポートしていると仮定すると、1x 2x 4x 8x 16x をキャプチャする必要があります。

<!-- Source EN PDF p.60, unit 521 -->

7. YNR キャプチャを選択し、最初に生の画像を取得し、右側のプレビューを右クリックして [ROI の描画] を選択し、プレビュー画像で最も明るいブロックと最も暗いブロック (後で黒と白のブロックで表されます) を順番に選択し、長方形をダブルクリックします。再描画し、画像の位置と長方形の位置を修正して、NR キャプチャを実行します (図を参照)。

<!-- Source EN PDF p.60, unit 522 -->

図4-6-2-1。

<!-- Source EN PDF p.60, unit 523 -->

![英語版PDF、ページ60の技術的な図](/docs/rockchip-iq-tools/assets/en-p060-figure-01.webp)

<!-- Source EN PDF p.60, unit 524 -->

図4-6-2-1

<!-- Source EN PDF p.60, unit 525 -->

8. 低照度の RAW 画像のキャプチャ: ライト ボックスの明るさは約 800lux に調整されます。ツールの Gain Range の値を 1.0 ～ 1.0 に変更すると、Exp Range は変更されません。マルチフレームと低光量をチェックします。 YNR Capture ページを選択し、白黒の四角形のしきい値を入力します。 FrameNumber=32 を設定します。黒ブロック平均輝度: 黒ブロックによって達成される目標値。最初は BLC(8 ビット)+1 として入力されます。 White Block Mean Luma: 白いブロックによって達成される目標値、初期塗りつぶしは次のとおりです。

<!-- Source EN PDF p.60, unit 526 -->

30.

<!-- Source EN PDF p.60, unit 527 -->

![英語版PDF、ページ60の技術的な図](/docs/rockchip-iq-tools/assets/en-p060-figure-02.webp)

<!-- Source EN PDF p.60, unit 528 -->

図4-6-2-2

<!-- Source EN PDF p.61, unit 529 -->

a) 開始 YNR キャプチャ ボタンをクリックし、キャプチャを開始します。 2 つの長方形 ボックスの現在の平均ピクセル値と対応する露出パラメータは、ログ ボックスで印刷されます。 meanValue[0]: 黒ブロックの現在の平均ピクセル値; meanValue[1]: 白いブロックの現在の平均ピクセル値; blackTarget: 満たされた黒いブロックの平均 Luma しきい値; whiteTarget: 満たされた白ブロック 平均 Luma しきい値。

<!-- Source EN PDF p.61, unit 530 -->

b) しきい値が図4-6-2-3に示すように、画像をキャプチャできないとき、ログをチェックして、その値を見つける meanValue [1] より大きい meanValue [0] の whiteTarget 、および黒いブロックの平均Lumaにこの値を置く(騒音の干渉のしきい値を避けるために、 meanValue [0] はわずかに増加させることができます。図4-6-2-4で示されているように。

<!-- Source EN PDF p.61, unit 531 -->

![英語PDF、61ページからの技術図](/docs/rockchip-iq-tools/assets/en-p061-figure-01.webp)

<!-- Source EN PDF p.61, unit 532 -->

図4-6-2-3

<!-- Source EN PDF p.61, unit 533 -->

![英語PDF、61ページからの技術図](/docs/rockchip-iq-tools/assets/en-p061-figure-02.webp)

<!-- Source EN PDF p.61, unit 534 -->

図4-6-2-4

<!-- Source EN PDF p.62, unit 535 -->

c) 条件を満たす閾値を見つけたら、再度「YNR キャプチャ開始」ボタンをクリックしてキャプチャを開始します。キャプチャが完了すると、図 4-6-2-5 に示すように、複数および単一のサフィックスが付いた 1 つの Raw 画像が取得されます。

<!-- Source EN PDF p.62, unit 536 -->

![英語PDF、ページ62の技術的な図](/docs/rockchip-iq-tools/assets/en-p062-figure-01.webp)

<!-- Source EN PDF p.62, unit 537 -->

図4-6-2-5

<!-- Source EN PDF p.62, unit 538 -->

9. ハイライトの RAW 画像の撮影: ライト ボックスの明るさは約 800lux に調整されています。インターフェイスの Gain Range の値を 1.0 ～ 1.0 に変更しても、Exp Range は変更されません。マルチフレームとハイライトにチェックを入れます。 [YNR Capture] ページを選択し、しきい値として次の 2 つのボックスに入力します。黒ブロック平均輝度: 最も暗いブロックによって達成される目標値を示します。初期塗りつぶしは 60 です。 白ブロック平均輝度: 最も明るいブロックによって達成される目標値を示し、255 に固定されます。 set FrameNumber=32

<!-- Source EN PDF p.63, unit 539 -->

![英語版PDF、ページ63の技術的な図](/docs/rockchip-iq-tools/assets/en-p063-figure-01.webp)

<!-- Source EN PDF p.63, unit 540 -->

図4-6-2-6

<!-- Source EN PDF p.63, unit 541 -->

a) 開始 YNR キャプチャ ボタンをクリックし、キャプチャを開始します。そして、ツールのログは、各露出調整後に ROI 領域の平均値、暴露、利益を表示します。 meanValue[0]: 最暗いブロックの現在の平均ピクセル値。 meanValue[1]: 現在の平均ピクセル値が最も明るいブロックです。 blackTarget: 満たされたブラック ブロック 平均 Luma しきい値。 whiteTarget: 満たされたホワイト ブロック 平均 Luma しきい値。

<!-- Source EN PDF p.63, unit 542 -->

b) 図 4-6-2-7 に示すように、露出とゲインが最大に達しても、最も明るいブロックの輝度がまだ 255 に達しない場合は、ライト ボックスの輝度を手動で調整し、条件が満たされた後、[YNR キャプチャの開始] をクリックして再キャプチャする必要があります。図 4-6-2-8 に示すように、複数および単一のサフィックスを持つ Raw 画像を取得します。

<!-- Source EN PDF p.63, unit 543 -->

![英語版PDF、ページ63の技術的な図](/docs/rockchip-iq-tools/assets/en-p063-figure-02.webp)

<!-- Source EN PDF p.63, unit 544 -->

図4-6-2-7

<!-- Source EN PDF p.64, unit 545 -->

![英語版PDF、ページ64の技術的な図](/docs/rockchip-iq-tools/assets/en-p064-figure-01.webp)

<!-- Source EN PDF p.64, unit 546 -->

図4-6-2-8

<!-- Source EN PDF p.64, unit 547 -->

10. ゲイン範囲の値を 2x に変更し、すべてのゲインのキャプチャが完了するまで手順 8 と 9 を繰り返します。

<!-- Source EN PDF p.64, unit 548 -->

11. ゲインは増加し続けるため、黒ブロックのしきい値はノイズの影響を大きく受けます。黒ブロックのしきい値は、印刷されたログに応じてわずかに調整できます。

<!-- Source EN PDF p.65, unit 549 -->

#### 4.6.3 校正手順 {#463-calibration-procedure}

<!-- Source EN PDF p.65, unit 550 -->

GIC および BayerNR モジュールと YNR および MFNR モジュールは、同じ Raw イメージのセットを共有します。

<!-- Source EN PDF p.65, unit 551 -->

1. キャリブレーション ツールを開き、左上隅にある [オプションの編集] ボタンをクリックし、Raw 画像のサイズ、ビット幅、ベイヤー オーダーを入力します。

<!-- Source EN PDF p.65, unit 552 -->

2. 「GIC & Bayer NR」ページを選択し、「Load Raw Files」ボタンをクリックしてすべての Raw 画像をインポートすると、インポートされた Raw 画像が下のリストに表示されます。

<!-- Source EN PDF p.65, unit 553 -->

3. 図 4-6-3-1 に示すように、[ROI の検索] をクリックしてグラデーション チャートの位置を枠付けし、長方形の枠がカラー ブロック内にあることを確認します。

<!-- Source EN PDF p.65, unit 554 -->

![英語版PDF、ページ65の技術的な図](/docs/rockchip-iq-tools/assets/en-p065-figure-01.webp)

<!-- Source EN PDF p.65, unit 555 -->

図4-6-3-1

<!-- Source EN PDF p.65, unit 556 -->

4. 「調整」ボタンをクリックして開始します。

<!-- Source EN PDF p.65, unit 557 -->

5. 図 4-6-3-2 に示すように、キャリブレーション完了後に得られた BayerNR ノイズ カーブが右ウィンドウに表示されます。

<!-- Source EN PDF p.65, unit 558 -->

![英語版PDF、ページ65の技術的な図](/docs/rockchip-iq-tools/assets/en-p065-figure-02.webp)

<!-- Source EN PDF p.65, unit 559 -->

図4-6-3-2

<!-- Source EN PDF p.66, unit 560 -->

6. 「保存」をクリックします。

<!-- Source EN PDF p.66, unit 561 -->

7. 「YNR&MFNR」ページを選択し、「Load Raw Files」ボタンをクリックしてすべての Raw 画像をインポートすると、インポートされた Raw が下のリストに表示されます。

<!-- Source EN PDF p.66, unit 562 -->

8. 「YUV を計算」ボタンをクリックすると、Raw 画像がシミュレーターによって YUV 画像に処理されます。

<!-- Source EN PDF p.66, unit 563 -->

9. [キャリブレーション] ボタンをクリックし、[キャリブレーション前に YNRCurve Print] をオンにして、各 ISO のキャリブレーション パラメーターとサンプリング ポイントを保存します。

<!-- Source EN PDF p.66, unit 564 -->

10. 図 4-6-3-3 に示すように、キャリブレーションから得られた YNR ノイズ曲線が右側のウィンドウに表示されます。

<!-- Source EN PDF p.66, unit 565 -->

11. 「保存」をクリックします。

<!-- Source EN PDF p.66, unit 566 -->

![英語版PDF、ページ66の技術的な図](/docs/rockchip-iq-tools/assets/en-p066-figure-01.webp)

<!-- Source EN PDF p.66, unit 567 -->

図4-6-3-3

<!-- Source EN PDF p.66, unit 568 -->

注: 生成されたノイズ曲線が図 4-6-3-3 の曲線と大きく異なる場合は、ハイライトまたはローライトの輝度が間違っている可能性があります。カーブの異常な位置に応じて判断できます。左側の間違ったカーブは、低照度の明るさが適切ではないことを意味します。右側の間違ったカーブは、ハイライトの明るさが適切ではないことを意味します。使用する光源の色温度は高すぎたり低すぎたりしないでください。そうでないと、YUV の計算結果が不正確になる可能性があります。ライトボックスの最小輝度が撮影要件を満たせない場合は、減光フィルムを使用して撮影を補助できます。

<!-- Source EN PDF p.67, unit 569 -->

### 4.7 FEC/LDCH {#47-fecldch}

<!-- Source EN PDF p.67, unit 570 -->

FEC/LDCH モジュールを使用するには、マップ テーブルが必要です。画像の水平x/y方向の座標のみをもつマップテーブルであり、ダウンサンプリング後のマッピングテーブルです。マップ テーブルを取得するには、カメラ レンズの関連パラメータを知る必要があります。一連のチェッカーボード画像をキャプチャし、キャリブレーション ツールを使用してキャリブレーションする必要があります。

<!-- Source EN PDF p.67, unit 571 -->

#### 4.7.1 キャリブレーション画像の要件 {#471-calibration-image-requirements}

<!-- Source EN PDF p.67, unit 572 -->

チェッカーボードをキャプチャすると、チェッカーボードのサイズは変更可能で、キャリブレーション画像は jpg、bmp、png 形式のみをサポートします。チェッカーボードのキャプチャには 2 つのモードがあります。 方法 1: 1 つの画像にチェッカーボードが 1 つだけ含まれます (高精度、推奨)。方法 2: 1 つの画像には n 個のチェッカーボードが含まれています (キャリブレーションの便宜上、n=4)。

<!-- Source EN PDF p.67, unit 573 -->

1. 準備 (1) チェッカーボードは標準校正ボードである必要があります。自分でチェッカーボードを印刷する場合は、実際のサイズに注意してください。自己印刷されたチェッカーボードは平らな表面を持つ必要があり、できれば平らなボードに固定されます。チェッカーボードのグリッドの数は、水平および垂直のグリッドとはできる限り異なる必要があります。これは、キャリブレーション ツールが方向を識別するのに便利です。 (2) 適切な照明条件と撮影環境: 撮影プロセス中にあらゆる角度からの画像が鮮明であることを保証するために、照明は適度であり、チェッカーボードに反射やぼやけがあってはなりません。全体のプロセスにおいて、カメラの絞りと焦点距離は固定されている必要があり、カメラに入る光の量と焦点距離も固定されている必要があります。

<!-- Source EN PDF p.67, unit 574 -->

2. 運用ルール (1) 適切な比率: キャプチャされたチェッカーボード画像がカメラの視野全体の 1/4 ～ 1/8 を占めるようにします。 (2) 適切な数: すべての画像のチェッカーボードがカメラの視野全体をカバーできることを確認します。通常、数は約 15 です。数量が少なすぎると、キャリブレーション パラメータが不正確になります。その後のスクリーニングと不適格な画像の置換を容易にするために、同じ位置で 3 ～ 4 枚の写真を撮影することをお勧めします。 (3) 適切な分布: 図 2-1 に示すように、キャリブレーション ボードの撮影画像がカメラの視野のすべての領域と隅に均等に分布していることを確認し、視野の端に近い場合はチェッカーボードをできる限り端に近づけますが、チェッカーボードが画像の視野からはみ出さないように注意してください。 (4) 異なる傾斜角: レンズ面に平行に画像をキャプチャするだけでなく、異なる傾斜角で画像をキャプチャする必要があります。

<!-- Source EN PDF p.68, unit 575 -->

3. キャプチャデモ

<!-- Source EN PDF p.68, unit 576 -->

キャプチャ方法は 2 つあります。 (1) 方法 1 (推奨) 4 つのキャリブレーション画像。チェッカーボードはキャリブレーション画像の左上、右上、左下、右下の 4 つの位置を占め、特定の順序はありません。

<!-- Source EN PDF p.68, unit 577 -->

![英語版PDF、ページ68の技術的な図](/docs/rockchip-iq-tools/assets/en-p068-figure-01.webp)

<!-- Source EN PDF p.68, unit 578 -->

![英語版PDF、ページ68の技術的な図](/docs/rockchip-iq-tools/assets/en-p068-figure-02.webp)

<!-- Source EN PDF p.68, unit 579 -->

![英語版PDF、ページ68の技術的な図](/docs/rockchip-iq-tools/assets/en-p068-figure-03.webp)

<!-- Source EN PDF p.69, unit 580 -->

![英語PDF、ページ69の技術的な図](/docs/rockchip-iq-tools/assets/en-p069-figure-01.webp)

<!-- Source EN PDF p.69, unit 581 -->

図4-7-1-1

<!-- Source EN PDF p.69, unit 582 -->

(2) 方法 2 キャリブレーション画像の左上、右上、左下、右下の隅を市松模様で覆います。

<!-- Source EN PDF p.69, unit 583 -->

![英語PDF、ページ69の技術的な図](/docs/rockchip-iq-tools/assets/en-p069-figure-02.webp)

<!-- Source EN PDF p.69, unit 584 -->

図4-7-1-2

<!-- Source EN PDF p.70, unit 585 -->

#### 4.7.2 校正手順 {#472-calibration-procedure}

<!-- Source EN PDF p.70, unit 586 -->

![英語版PDF、ページ70の技術的な図](/docs/rockchip-iq-tools/assets/en-p070-figure-01.webp)

<!-- Source EN PDF p.70, unit 587 -->

図4-7-2-1

<!-- Source EN PDF p.70, unit 588 -->

1. Raw オプションで解像度を設定します。ビットとベイヤーパターンは無視できます。

<!-- Source EN PDF p.70, unit 589 -->

2. キャリブレーション画像のフォルダーをインポートします。 jpg、bmp、png 形式をサポートします。

<!-- Source EN PDF p.70, unit 590 -->

3. キャリブレーション設定パラメータを調整します。

<!-- Source EN PDF p.70, unit 591 -->

a) 正方形のサイズ: チェッカーボードの各グリッドの実際のサイズ、通常は 30mm または 25mm。

<!-- Source EN PDF p.70, unit 592 -->

b) 水平/垂直: チェッカーボードの水平 (水平) と垂直 (垂直) の内側の角のポイントの数:

<!-- Source EN PDF p.70, unit 593 -->

c) チェックボード番号: 各画像内のチェッカーボードの数は 1 または 4 です。

<!-- Source EN PDF p.70, unit 594 -->

d) レベル: 歪み補正のレベルを 256 段階に分けて設定します。 Level = 0 は、今回得られたマッピング テーブルに補正効果がない (つまり、出力画像が入力画像と同じである) ことを意味し、Level = 255 は、マッピング テーブルが LDCH が達成できる最大の補正度であることを意味します。

<!-- Source EN PDF p.70, unit 595 -->

e) 正しい方向: マッピング テーブルが FEC モジュール用に生成されている場合、さまざまな修正を設定することもできます。 Correct X のみをチェックします: 水平方向のみを修正します。効果は LDCH と同様です。 ii. 「Y を修正」のみにチェックを入れると、垂直方向のみが修正されます。 iii.両方の修正 X と修正 Y: 水平方向と垂直方向の両方が修正されます。

<!-- Source EN PDF p.70, unit 596 -->

4. 「調整」をクリックします。

<!-- Source EN PDF p.70, unit 597 -->

5. 結果を保存します。

<!-- Source EN PDF p.71, unit 598 -->

市松模様の角と内側の角の見分け方（図4-7-2-2参照）。下の図は、水平方向に 12 個、垂直方向に 9 個のグリッドがあるチェッカーボードを示しています。水平コーナーの数は 13、水平内側コーナーの数は 11 などです。したがって、水平 = 11、垂直 = 8 となります。

<!-- Source EN PDF p.71, unit 599 -->

![英語版PDF、ページ71のテクニカルフィギュア](/docs/rockchip-iq-tools/assets/en-p071-figure-01.webp)

<!-- Source EN PDF p.71, unit 600 -->

図4-7-2-2 市松模様の角と内側の角

<!-- Source EN PDF p.71, unit 601 -->

（コーナー部分は赤と緑の部分が含まれますが、内側のコーナーは赤の部分のみが含まれます）

<!-- Source EN PDF p.71, unit 602 -->

注:

<!-- Source EN PDF p.71, unit 603 -->

1. ツールパスに「result」フォルダーが存在することを確認します。存在しない場合は、「result」という名前の新しいフォルダーを作成し、キャリブレーション ツールと同じディレクトリに配置する必要があります。

<!-- Source EN PDF p.71, unit 604 -->

2. チェス盤の一番外側の円は確かに計算されています。ただし、画像をキャプチャする場合、プレビューでは最も外側の円内の黒と白のブロックを完全にブロックすることはできません。

<!-- Source EN PDF p.71, unit 605 -->

3. 水平方向のコーナーポイントの数は、水平方向の黒と白のブロックの数から 1 を引いた値に等しくなります。

<!-- Source EN PDF p.71, unit 606 -->

4. 垂直方向のコーナーポイントの数は、垂直方向の黒と白のブロックの数から 1 を引いたものに等しくなります。

<!-- Source EN PDF p.71, unit 607 -->

5. FEC はデフォルトで両方向に修正されます。キャリブレーション時に方向を選択できます。

<!-- Source EN PDF p.71, unit 608 -->

6. 画像を保存するフォルダー。センサー名 + レンズ名/焦点距離 + 解像度に基づいた名前が望ましい。ツールはこの名前に従ってキャリブレーション ファイルを保存するフォルダーを生成します。

<!-- Source EN PDF p.72, unit 609 -->

#### 4.7.3 校正結果の例 {#473-example-of-calibration-results}

<!-- Source EN PDF p.72, unit 610 -->

1. キャリブレーション結果が失敗した場合、一般に、チェッカーボードが不鮮明にキャプチャされているため、コーナー検出が不正確または不完全になります。したがって、最初に各画像チェッカーボードの角が完全かつ正確に検出されているかどうかを確認する必要があり、完全な検出の数が 3 未満であってはなりません。

<!-- Source EN PDF p.72, unit 611 -->

2. キャリブレーションが成功すると、図 4-7-3-1 に示す結果が表示されます。左側の「ログ」に校正された歪みパラメータが表示されます。 6 つのパラメータの意味は上から順に、カメラの中心座標 (cx、cy)、カメラの歪みパラメータ (a0、a2、a3、a4) です。

<!-- Source EN PDF p.72, unit 612 -->

3. 「結果」では、各画像のチェッカーボード コーナーの検出結果を確認できます。検出結果が不正確な場合は、画像を削除し、再調整してより正確な結果を取得します。生成された FEC と LDCH マッピング テーブルは、「結果」の下の対応するフォルダーに保存されます。

<!-- Source EN PDF p.72, unit 613 -->

![英語版PDF、ページ72のテクニカルフィギュア](/docs/rockchip-iq-tools/assets/en-p072-figure-01.webp)

<!-- Source EN PDF p.72, unit 614 -->

図4-7-3-1

<!-- Source EN PDF p.73, unit 615 -->

## 5 オンラインチューニング {#5-online-tuning}

<!-- Source EN PDF p.73, unit 616 -->

### 5.1 チューニング GUI の導入 {#51-introduction-of-tuning-gui}

<!-- Source EN PDF p.73, unit 617 -->

![英語版PDF、ページ73のテクニカルフィギュア](/docs/rockchip-iq-tools/assets/en-p073-figure-01.webp)

<!-- Source EN PDF p.73, unit 618 -->

図 5-1-1 RKISP Tuner v2 のメイン UI

<!-- Source EN PDF p.73, unit 619 -->

図 5-1-1 に示すように、このインターフェイスは典型的な使用状態です。つまり、UI のロードとチューニングが完了し、IQ パラメータがインポートされた後のインターフェイスです。以下に、図にマークされた数字の UI の意味と機能を簡単に紹介します。

<!-- Source EN PDF p.73, unit 620 -->

1. モジュールツリー構造図：一番上に表示される「normal:day」はIQパラメータロード時にロードするために選択したシーン名で、「normal」がメインシーン名、dayがサブシーン名です。

<!-- Source EN PDF p.73, unit 621 -->

2. ISP モジュール: シーンには複数のモジュールを含めることができ、モジュールにはいくつかのページを含めることができます。

<!-- Source EN PDF p.73, unit 622 -->

3. チューニング ページ: モジュール ノードには複数のチューニング ページを含めることができ、チューニング ページにはいくつかのチューニング ユニットを含めることができます。

<!-- Source EN PDF p.73, unit 623 -->

4. チューニングユニット: たとえば、ユニット名は InitExp で、これには 5 つの数値メンバーパラメータが含まれます。

<!-- Source EN PDF p.73, unit 624 -->

5. チューニングユニットの読み取りおよび書き込みボタン: ユニット全体のすべてのパラメーターに対してオンラインの読み取りおよび書き込み機能を提供します。

<!-- Source EN PDF p.74, unit 625 -->

6. 自動書き込み機能:チェックが行われると、ツールがrkaiq_tool_serverに接続されている場合、すべてのパラメータ変更は自動的にデバイスに送信され、設定が有効になります。

<!-- Source EN PDF p.74, unit 626 -->

7. ページ/モジュール読み取り/書き込みボタン: ページ全体またはモジュール全体に対するオンライン読み取りおよび書き込み機能を提供します。

<!-- Source EN PDF p.74, unit 627 -->

8. 元に戻す/やり直し機能: 最後の変更操作を元に戻すことができます。自動書き込みがチェックされている場合、デバイスは操作も同期します。

<!-- Source EN PDF p.74, unit 628 -->

9. 検索機能: キーワードに従ってパラメータが配置されているページを検索します。

<!-- Source EN PDF p.74, unit 629 -->

### 5.2 プラットフォーム＆ネットワーク設定機能 {#52-platform--network-configuration-function}

<!-- Source EN PDF p.74, unit 630 -->

次の図に示すように、ツールを初めて起動するとき、またはメニュー バーの [プロジェクト] - [ネットワークとプラットフォームの設定] ボタンをクリックするときに、プラットフォームとネットワークの構成ウィンドウを開きます。

<!-- Source EN PDF p.74, unit 631 -->

![英語版PDF、ページ74の技術的な図](/docs/rockchip-iq-tools/assets/en-p074-figure-01.webp)

<!-- Source EN PDF p.74, unit 632 -->

図5-2-1

<!-- Source EN PDF p.74, unit 633 -->

1.Platform設定: チップを選択すると、UIのチューニングの異なる構成ファイルをロードします。 異なるプラットフォームと設定ファイル間の通信は、config/config.iniで記録されます

<!-- Source EN PDF p.74, unit 634 -->

2. ネットワーク構成: デバイスのネットワーク アドレスを構成します。ポート番号はデフォルトで 5543 です。特別な要件がない限り、変更しないでください。

<!-- Source EN PDF p.74, unit 635 -->

接続ボタンをクリックすると、デバイス内のrkaiq_tool_serverへの接続が確立されますので、rkaiq_tool_serverが正常に動作していることを確認してください

<!-- Source EN PDF p.75, unit 636 -->

### 5.3 レジスタとアルゴリズムパラメータ {#53-registers-and-algorithm-parameters}

<!-- Source EN PDF p.75, unit 637 -->

各チューニング ユニットにはレジスタまたはアルゴリズム パラメータが含まれています。さまざまなパラメータの形式と値の範囲に応じて、さまざまなコントロールが使用されます。通常、コントロールには次の 4 つのカテゴリがあります。

<!-- Source EN PDF p.75, unit 638 -->

1. 数値: 特定の範囲の値を持つ整数または浮動小数点値。値を直接変更します。 上下の矢印を使用して値を調整します。 右側のスライダーを使用して値を調整します。

<!-- Source EN PDF p.75, unit 639 -->

![英語版PDF、ページ75の技術的な図](/docs/rockchip-iq-tools/assets/en-p075-figure-01.webp)

<!-- Source EN PDF p.75, unit 640 -->

図5-3-1

<!-- Source EN PDF p.75, unit 641 -->

2. Boolean：値が0または1のパラメータで、主に各種機能スイッチなどに使用されます。Enableの場合は1、Disableの場合は0となります。

<!-- Source EN PDF p.75, unit 642 -->

![英語版PDF、ページ75の技術的な図](/docs/rockchip-iq-tools/assets/en-p075-figure-02.webp)

<!-- Source EN PDF p.75, unit 643 -->

図5-3-2

<!-- Source EN PDF p.75, unit 644 -->

3. リスト: 主にさまざまな機能モード、ISO、デイ/ナイト、LCG/HCG ギア選択用のプリセット オプションの 1 つを選択します。

<!-- Source EN PDF p.75, unit 645 -->

![英語版PDF、ページ75の技術的な図](/docs/rockchip-iq-tools/assets/en-p075-figure-03.webp)

<!-- Source EN PDF p.75, unit 646 -->

図5-3-3

<!-- Source EN PDF p.75, unit 647 -->

4. テーブル: NxM 行列パラメータ。行列要素は整数または浮動小数点数です。チューニング ユニットの [データを表示] または [配列テーブルを入力] をクリックして展開します。

<!-- Source EN PDF p.75, unit 648 -->

![英語版PDF、ページ75の技術的な図](/docs/rockchip-iq-tools/assets/en-p075-figure-04.webp)

<!-- Source EN PDF p.75, unit 649 -->

図5-3-4

<!-- Source EN PDF p.76, unit 650 -->

### 5.4 ガンマパラメータのオンライン調整 {#54-online-tuning-of-gamma-parameters}

<!-- Source EN PDF p.76, unit 651 -->

#### 5.4.1 ガンマビジュアルチューニング {#541-gamma-visual-tuning}

<!-- Source EN PDF p.76, unit 652 -->

1. 図 5-4-1-1 で示すように、GhamaTuningPara ページを入力し、Gamma_Curve パラメータの「Edit Curve」をクリックして、Ghamma ビジュアルチューニング UI を開きます。

<!-- Source EN PDF p.76, unit 653 -->

![英語版PDF、ページ76のテクニカルフィギュア](/docs/rockchip-iq-tools/assets/en-p076-figure-01.webp)

<!-- Source EN PDF p.76, unit 654 -->

図5-4-1-1 ガンマUI

<!-- Source EN PDF p.76, unit 655 -->

2. 図 5-4-1-2 に示すように、ガンマ ビジュアル チューニング UI には次の機能が含まれています。

<!-- Source EN PDF p.76, unit 656 -->

1) カーブ調整エリア: 赤い点をマウスでドラッグしてカーブを調整します。 AutoWrite にチェックを入れると、各調整がリアルタイムでボード端に設定されます。

<!-- Source EN PDF p.76, unit 657 -->

2) Curve Coeff: 係数に基づいたガンマ カーブの生成をサポートします。なお、ここでの修正後は係数に対応するカーブが自動生成され、元々手動で調整したカーブが上書きされる可能性があります。

<!-- Source EN PDF p.76, unit 658 -->

3. 位置制御: ドット上でマウスを移動すると、座標が X ボックスと Y ボックスに更新され、ポイントの Y 値を手動で設定できます。

<!-- Source EN PDF p.76, unit 659 -->

4. コントロールポイント数: コントロールポイントの数を調整し、4 種類 (49、45、24、13) をサポートします。

<!-- Source EN PDF p.76, unit 660 -->

5. 軸範囲: 座標軸のスケールを調整します。X 軸と Y 軸の両方が調整をサポートしており、主に暗いエリア ノードの密集したエリアの調整に使用されます。

<!-- Source EN PDF p.76, unit 661 -->

6. エクスポート/インポート: ガンマ カーブをファイルとしてエクスポートして保存したり、ファイルからガンマ カーブを読み込んだりすることをサポートします。

<!-- Source EN PDF p.77, unit 662 -->

![英語版PDF、ページ77のテクニカルフィギュア](/docs/rockchip-iq-tools/assets/en-p077-figure-01.webp)

<!-- Source EN PDF p.77, unit 663 -->

図5-4-1-2 ガンマビジュアルチューニングウィンドウ

<!-- Source EN PDF p.77, unit 664 -->

#### 5.4.2 ガンマカーブのチューニング方法 {#542-tuning-method-of-gamma-curve}

<!-- Source EN PDF p.77, unit 665 -->

軸上には 2 つの曲線があり、青い曲線は元の曲線、赤い曲線は現在の調整曲線です。ポインタが赤い曲線上の点に移動すると、上下の矢印として表示され、点をドラッグして上下に移動できます。図 5-4-2-1 に示すように、赤い曲線は点の位置に応じて変化します。

<!-- Source EN PDF p.77, unit 666 -->

![英語版PDF、ページ77のテクニカルフィギュア](/docs/rockchip-iq-tools/assets/en-p077-figure-02.webp)

<!-- Source EN PDF p.77, unit 667 -->

図5-4-2-1 点をドラッグした後の曲線

<!-- Source EN PDF p.78, unit 668 -->

Curve Coeff の「Gamma Coeff」を 1.5 に変更し、「Enter」を押すと、図 5-4-2-2 に示すように、係数に従って新しいカーブが生成されます。

<!-- Source EN PDF p.78, unit 669 -->

![英語版PDFからの技術図、ページ78](/docs/rockchip-iq-tools/assets/en-p078-figure-01.webp)

<!-- Source EN PDF p.78, unit 670 -->

図5-4-2-2 係数を使用した曲線の生成

<!-- Source EN PDF p.79, unit 671 -->

## 6 その他の機能 {#6-other-functions}

<!-- Source EN PDF p.79, unit 672 -->

### 6.1 IQファイルインポート機能 {#61-iq-file-import-function}

<!-- Source EN PDF p.79, unit 673 -->

メニューバーの「ファイル転送」-「デバイスにファイルを送信」をクリックし、転送するIQファイルを選択し、デバイスにIQファイルを保存するパスを入力します。図6-1-1に示すように、「送信」をクリックすると、転送が完了すると、ターゲットパスにファイルが見つかります。

<!-- Source EN PDF p.79, unit 674 -->

![英語版PDFからの技術図、ページ 79](/docs/rockchip-iq-tools/assets/en-p079-figure-01.webp)

<!-- Source EN PDF p.79, unit 675 -->

図6-1-1 転送パスの設定

<!-- Source EN PDF p.79, unit 676 -->

![英語版PDFからの技術図、ページ 79](/docs/rockchip-iq-tools/assets/en-p079-figure-02.webp)

<!-- Source EN PDF p.79, unit 677 -->

図6-1-2 ファイル転送成功

<!-- Source EN PDF p.79, unit 678 -->

### 6.2 オフライン生シミュレーション {#62-offline-raw-simulation}

<!-- Source EN PDF p.79, unit 679 -->

この関数は、生の画像をボードにインポートして戻し、ISP を実行して処理するために使用されます。

<!-- Source EN PDF p.79, unit 680 -->

1. 「ファイル - RAW 画像をデバイスに送信」をクリックして設定ウィンドウを開きます。

<!-- Source EN PDF p.80, unit 681 -->

![英語版PDF、ページ80からの技術図](/docs/rockchip-iq-tools/assets/en-p080-figure-01.webp)

<!-- Source EN PDF p.80, unit 682 -->

図 6-2-1 Raw 構成ページを開く

<!-- Source EN PDF p.80, unit 683 -->

2. 「追加」をクリックして生ファイルをロードします

<!-- Source EN PDF p.80, unit 684 -->

![英語版PDF、ページ80からの技術図](/docs/rockchip-iq-tools/assets/en-p080-figure-02.webp)

<!-- Source EN PDF p.80, unit 685 -->

図 6-2-2 Raw 画像のロード

<!-- Source EN PDF p.80, unit 686 -->

注: この機能は「.rkraw」形式のみをサポートしており、内部データは「compact+256align256」です。 RKRAW Toolを使用してバッチで他のフォーマットを変換できます。 また、「config.ini」の「RKRawV2」を1に作成して、 Raw をキャプチャする際に設定してください。 (未加工のオンラインキャプチャ方法は、セクション3.7.2の記述を参照してください)

<!-- Source EN PDF p.81, unit 687 -->

3. Raw イメージをデバイスに「送信」をクリックすると、「/tmp」の下に構成ファイルが生成されます。

<!-- Source EN PDF p.81, unit 688 -->

![英語版PDF、ページ 81 からの技術図](/docs/rockchip-iq-tools/assets/en-p081-figure-01.webp)

<!-- Source EN PDF p.81, unit 689 -->

図 6-2-3 Raw 画像をデバイスに送信する

<!-- Source EN PDF p.81, unit 690 -->

5. このウィンドウを閉じずにカメラ アプリを再起動してください。デバイスが構成ファイルを検出すると、オフライン シミュレーション モードに切り替わります。

<!-- Source EN PDF p.81, unit 691 -->

6. 「実行」をクリックしてシミュレーションプロセスを開始します。

<!-- Source EN PDF p.81, unit 692 -->

7. RAW画像は1枚ずつISPに送信され、処理された画像はカメラアプリのプレビューで確認できます。この状態では、オンライン チューニング パラメータの読み取りと書き込み、および YUV イメージのキャプチャがサポートされます。

<!-- Source EN PDF p.81, unit 693 -->

8. RAW ファイルを置き換える必要がある場合は、次の手順を参照してください。

<!-- Source EN PDF p.81, unit 694 -->

1) オフライン シミュレーションを一時停止するには、[停止] をクリックします。

<!-- Source EN PDF p.81, unit 695 -->

2) 「追加」をクリックして生ファイルをロードします。

<!-- Source EN PDF p.81, unit 696 -->

3) [送信] をクリックして生ファイルを送信します。

<!-- Source EN PDF p.81, unit 697 -->

4) 「実行」をクリックしてオフラインシミュレーションを開始します。

{% endraw %}
