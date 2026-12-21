---
title: Rockchip RK3588 EVB7 ユーザーガイド
description: Rockchip RK3588 EVB7 ユーザーガイド — V1.0
excerpt: Rockchip RK3588 EVB7 ユーザーガイド
translation_key: 222-rockchip-rk3588-evb7-user-guide
slug: 222-rockchip-rk3588-evb7-user-guide
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: hardware
products: []
tags:
- ArmSoM
- Rockchip
- RK3588
- EVB7
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RK3588 EVB7 ユーザーガイド

V1.0中国語のソース(2023-06-20、44ページ)と英語のソース(2023-06-29、43ページ)から完全な技術的なテキストを完了し、製品バージョン、用語集、およびすべての4つの章を保持します。 法律、聴衆、リビジョン、コンテンツページは、登録完了です。 これは、ArmSoM製品仕様や現在のサポートコミットメントではなく、指定されたRockchip EVB7を記述します。 書き込み、配線、ハードウェアテストは行いません。 ファームウェアのアップグレードは、データを上書きする場合があります。ファームウェアとボードのバージョンを最初にバックアップして検証します。 ディスプレイや拡張ボードをホットプラグしないでください。最終章のESDとパワーの注意を観察してください。

ソースの違いと問題:中国語関数の要約と3.8は1つのSATAポートを指定してください。英語の要約と両方の関数テーブルは2つを言います。 実際の基板に対してのチェックには、ソース値が保持されます。 中国語表示の指定は1920×1080の英語1080×1920です。 中国語はエキストラ4.1サブヘッドを持っています。 英語図3-10/3-11/3-14キャプションUART/VGA/RS484は中国および写真を使用してSATA/DP/RS485に訂正されます。 Aggrekoハウジングは中国からのアクリルとして読まれます。 中国の唯一のデュアル4レーンDPHY /デュアル3-Trio CPHYサマリーと2.4のコネクタモデルが追加されています。 表3-1は、英語の中国語、DPHYでCDPHYを言います。 信号値が一致し、保存されます。 TBDは、未指定のソース値ではなく、編集者プレースホルダーを記述します。 オリジナルの図とインターフェイスには、英語/中国語のラベルが含まれており、完全にローカライズされたアートワークは含まれていません。

<!-- source:en p3 unit:0 -->

基本機能やハードウェア機能、多機能ハードウェア構成、ソフトウェアデバッグ操作方法を中心に紹介しています。 RK3588 EVB7 . . . デバッグの活用を支援する RK3588 EVB7 より速く、より正確に、そして精通して RK3588 チップ開発とアプリケーションソリューション

<!-- source:en p3 unit:1 -->

製品バージョン このドキュメントに対応する製品バージョンは以下の通りです。

<!-- source:en p3 unit:2 -->

| 品名(商品名) | 製品バージョン |
| --- | --- |
| <code>RK3588 EVB7</code> | <code>RK_EVB7_RK3588_LP4XD200P232SD8_V11_20230428</code> |

<!-- source:en p5 unit:3 -->

この文書で用いられる頭字語:

<!-- source:en p5 unit:4 -->

| 略語 | 英語の意味 | 中国語の意味 |
| --- | --- | --- |
| <code>CPU</code> | 中央処理ユニット | 中央処理装置 |
| <code>NPU</code> | 神経ネットワーク処理ユニット | ニューラルネットワーク処理装置 |
| <code>VPU</code> | ビデオ処理ユニット | ビデオ処理装置 |
| <code>DDR</code> | 二重データ率 | DDR 同期型ダイナミック RAM |
| <code>eMMC</code> | 組み込みマルチメディアカード | 組み込みマルチメディアカード（eMMC） |
| <code>eDP</code> | 埋め込まれた DisplayPort | 組み込みデジタル映像・音声インターフェース |
| <code>HDMI</code> | 高い定義マルチメディアのインターフェイス | 高精細マルチメディアインターフェース（HDMI） |
| <code>I2C</code> | 集積回路 | I²C（2 線式シリアル通信バス） |
| <code>I2S</code> | インターICサウンド | IC 間デジタルオーディオバス（I²S） |
| <code>PMIC</code> | パワーマネジメントIC | 電源管理 IC |
| <code>LDO</code> | 低い低下の線形調整装置 | 低ドロップアウトリニアレギュレーター |
| <code>DCDC</code> | 直接流れへの流れ | DC-DC 変換 |
| <code>CAN</code> | コントローラエリアネットワーク | コントローラーエリアネットワーク（CAN） |
| <code>SARADC</code> | 成功的な近似の登録アナログをデジタルコンバーターに | 逐次比較型 A/D コンバーター（SAR ADC） |
| <code>UART</code> | 普遍的な非同期受信機/送信機 | 汎用非同期送受信回路（UART） |
| <code>JTAG</code> | ジョイントテストアクショングループ | Joint Test Action Group（JTAG） |
| <code>PWM</code> | 脈拍幅の変調 | パルス幅変調（PWM） |
| <code>MIPI</code> | モバイル業界プロセッサインターフェイス | モバイル産業向けプロセッサーインターフェース（MIPI） |
| <code>LVDS</code> | 低電圧差動信号 | 低電圧差動信号（LVDS） |
| <code>PMIC</code> | パワーマネジメントIC | 電源管理 IC |
| <code>PMU</code> | パワーマネジメントユニット | 電源管理ユニット |
| <code>RK/Rockchip</code> | 岩盤チップ電子株式会社 | Rockchip Electronics Co., Ltd. |
| <code>USB</code> | ユニバーサルシリアルバス | ユニバーサルシリアルバス（USB） |
| <code>SATA</code> | シリアル高度な技術添付ファイル | Serial ATA（SATA） |
| <code>PCIe</code> | 周辺コンポーネント相互接続エクスプレス | PCI Express（PCIe） |
| <code>RGB</code> | 、赤く、緑;RGB色モードは企業で色の標準です | 赤・緑・青による RGB 色モデル。産業分野で用いられる色の表現方式です。 |
| <code>VGA</code> | ビデオ グラフィックスの配列 | コンピューター用ビデオ表示インターフェース |
| <code>ADB</code> | アンドロイドデバッグブリッジ | Android Debug Bridge（ADB） |
| <code>IR</code> | 赤外線放射線 | 赤外線 |
| <code>SPDIF</code> | ソニー/フィリップスデジタルインターフェース | Sony／Philips デジタルオーディオインターフェース |
| <code>RTC</code> | リアルタイムクロック | リアルタイムクロック（RTC） |
| <code>RGMII</code> | ギガビット媒体の独立したインターフェイスを減らして下さい | Reduced Gigabit Media Independent Interface（RGMII） |
| <code>WIFI</code> | ワイヤレス ファイデリティー | Wi-Fi |
| <code>CIF</code> | カメラインターフェイス | カメラインターフェース |

<!-- source:en p11 unit:6 -->

## 1 システム導入 {#1-system-introduction}

<!-- source:en p11 unit:7 -->

### 1.1 RK3588の紹介 {#11-rk3588-introduction}

<!-- source:en p11 unit:8 -->

RK3588は高性能、低電力の塗布プロセッサの破片です。 4つのCortex-A76、4のCortex-A55および独立したネオン コプロセッサを統合します。 ARM PC、エッジコンピューティング、パーソナルモバイルインターネットデバイス、およびその他のマルチメディア製品に適しています。 RK3588は、さまざまな強力な組み込みハードウェアエンジンを組み込んでおり、ハイエンドアプリケーションに優れた性能を提供します。 8K@60fps H.265とVP9デコーダー、8k@30fps H.264デコーダーと4K@60fps AV1デコーダをサポートしています。 また、8K@30fps H.264およびH.265エンコーダ、高品質のJPEGエンコーダ/デコーダー、専用の画像プリプロセッサとポストプロセッサをサポートしています。 RK3588はOpenGL ES1.1/2.0/3.2、OpenCL 2.2およびVulkan 1.2と完全に互換性のある作り付けの3D GPUを持っています。 MMU の特別な 2D ハードウェア エンジンは表示性能を最大限に高め、滑らかな操作の経験を提供します。 RK3588は、ハードウェアをベースにした最大48MピクセルのISPを新たに生成しました。 HDR、3A、LCC、3DNR、2DNR、シャープニング、防具、魚眼補正、ガンマ補正など、多くのアルゴリズムアクセラレータを実装しています。 RK3588 に埋め込まれた NPU は INT4/INT8/INT16/FP16 の混合操作を支え、計算力は 6TOP までです。 また、TensorFlow/MXNet/PyTorch/Caffeなどのフレームワークをベースとしたネットワークモデルも簡単に変換できます。 RK3588は高性能4チャネルの外的な記憶インターフェイス(LPDDR4/LPDDR4X/LPDDR5)を持っています、そしてまたさまざまなクラスの適用を柔軟に支える周辺インターフェイスの完全なセットを提供します。

<!-- source:en p12 unit:10 -->

### 1.2 RK3588の破片のブロック図 {#12-rk3588-chip-block-diagram}

<!-- source:en p12 unit:11 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p012-figure-01.webp)

<!-- source:en p12 unit:12 -->

図1-1 RK3588の破片のブロック図

<!-- source:en p12 unit:13 -->

### 1.3 システムフレームワーク {#13-system-framework}

<!-- source:en p12 unit:14 -->

#### 1.3.1 システム ブロック図 {#131-system-block-diagram}

<!-- source:en p12 unit:15 -->

RK3588 EVB7システムはRK3588の破片をRK806-1単一のPMICの電源機構と使用します。 LPDDR4XとeMMCの併用により、保存した保存容量が異なります。 2xHDMI TX、1xDP OUT、1xHDMI RX、2xMIPI TX、SATA、PCIe30x4、TYPEC、2xRJ45など、さまざまな外部インタフェースをサポートしています。 システムは大量生産のための安定した、可能な解決を支えます。詳しいシステム ブロックの図は次です:

<!-- source:en p13 unit:17 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p013-system-block.webp)

<!-- source:en p13 unit:18 -->

図1-2 RK3588 EVB7システムブロック図

<!-- source:en p13 unit:19 -->

#### 1.3.2 機能概要 {#132-function-summary}

<!-- source:en p13 unit:20 -->

RK3588 EVB7には、以下の機能が含まれています。

<!-- source:en p13 unit:21 -->

- DC電源:DC 12Vのアダプターの電源インターフェイス

<!-- source:en p13 unit:22 -->

- タイプC:システムファームウェアのアップグレード チャネルおよびDP1.4出力インターフェイスと互換性がある1つの完全なTYPECインターフェイス

<!-- source:en p13 unit:23 -->

- USB2.0 HOST1:片道USB2.0の標準的なAインターフェイスは、マウス、Uディスク、USBハブおよび他の装置に接続できます

<!-- source:en p13 unit:24 -->

- USB2.0 OTG:片道USB2.0の標準的なAインターフェイスはOTGを支えます、PC、マウス、Uディスク、USB HUBおよび他の装置に接続できます

<!-- source:en p13 unit:25 -->

- USB3.0 のHOST:片道USB3.0標準Aインターフェイスは、マウス、Uディスク、USBハブおよび他の装置に、接続できます

- MIPI DCPHY RX(中国語ソース追加):2つの4レーンMIPI DPHY入力または2つの3-Trio MIPI CPHY入力を80ピンコネクタを介して入力します。

<!-- source:en p13 unit:26 -->

- MIPI DPHY RX:80pinコネクターによって接続される2つの4laneか4つの2lane MIPI信号の入力を支えて下さい。 基板外板RK_EVB_RK3588_EXTBOARD1_IMX415_V11_20211027でカメラ機能をサポート

<!-- source:en p13 unit:27 -->

- HDMI2.1 出力: 2 つの HDMI2.1 出力標準 A インターフェイスは、単一のチャネル 8K@60Hz 出力まで支えることができます

<!-- source:en p13 unit:28 -->

- DP OUT: 1つのDPOUT標準-Aインターフェイス、単一チャネルは4K@60Hz出力までサポートできます

<!-- source:en p13 unit:29 -->

- HDMI2.0 で:標準インターフェイスの1つのHMIは4K@60Hzのビデオ入力までサポートします

<!-- source:en p14 unit:31 -->

- MIPI DPHY0/1 TX:サポート2 4lane MIPI信号の出力、FPCラインによってアクセスして下さい

<!-- source:en p14 unit:32 -->

- Wi-Fi(2T2R MIMO):Wi-FiモデルはAP6398、外部SMAのアンテナ、サポート無線インターネット機能です

<!-- source:en p14 unit:33 -->

- イーサネット:サポート2チャネルRJ45は10/100/1000Mのイーサネットを左舷に取ります;

<!-- source:en p14 unit:34 -->

- 可聴周波インターフェイス:サポート スピーカー、イヤホーンの出力音、単一のMICの録音

<!-- source:en p14 unit:35 -->

- SATA3.0 インターフェイス: 2 つの 7pin SATA インターフェイス

<!-- source:en p14 unit:36 -->

- PCIe3.0インターフェイス:PCIe装置を拡大するのに使用される1つの標準的なPCIex4インターフェイス

<!-- source:en p14 unit:37 -->

- TFカード:TFカードの拡張、サポートSD3.0、MC ver4.51をサポート

<!-- source:en p14 unit:38 -->

- UART Debug: ログ情報を表示するユーザデバッグ、TYPECとMINI USBインターフェイスのサポート

<!-- source:en p14 unit:39 -->

- JTAG: システムのJTAGデバッグインターフェイス;

<!-- source:en p14 unit:40 -->

- システム キー: リセット、MASKROM、PWRON、V+/Recover、V-、メニュー、ESCボタンを含んで下さい;

<!-- source:en p14 unit:41 -->

- SPDIF:デジタル オーディオ インターフェイスを支えて下さい;

<!-- source:en p14 unit:42 -->

- RTC: HYM8563TSの破片を使用して、開発板かボタン電池によって動力を与えられることができます(CR1220-3V)

<!-- source:en p14 unit:43 -->

#### 1.3.3 機能インターフェイス {#133-functional-interface}

<!-- source:en p14 unit:44 -->

表1-1 PCBの機能インターフェイスの紹介のテーブル

<!-- source:en p14 unit:45 -->

| 機能 | 使用可能か否認しない |
| --- | --- |
| LPDDR4x (total 容量 8GB) | <code>YES</code> |
| eMMC (total 容量 32GB) | <code>YES</code> |
| DC 12V入力 | <code>YES</code> |
| TYPEC | <code>YES</code> |
| USB3.0 OTG (x1 港) | <code>YES</code> |
| USB2.0 ホスト(x1ポート) | <code>YES</code> |
| USB2.0 OTG (x1 港) | <code>YES</code> |
| MIPI D/CPHY RXの特長 | <code>YES</code> |
| MIPI ジグ RX | <code>YES</code> |
| HDMI2.0 RXの特長 | <code>YES</code> |
| HDMI2.1 出力(2ポート) | <code>YES</code> |
| MIPI DPHY DSI TX1 (2x4lane) の特長 | <code>YES</code> |
| DP アウト | <code>YES</code> |
| BT&amp;Wi-Fi (2x2 Wifi&amp;BT5.0) | <code>YES</code> |
| 1000 Mbpsのイーサネット ポート10M/100M/1000M (2港) | <code>YES</code> |
| 音声(SPK、MIC、Earphone) | <code>YES</code> |
| SATA3.0 インターフェイス(2 港) | <code>YES</code> |
| PCIe3.0インターフェイス(4Lane) | <code>YES</code> |
| UART Debug(TPYEC/MINI USB) のデバッグ | <code>YES</code> |
| JTAG インターフェイス | <code>YES</code> |
| システムキー | <code>YES</code> |
| マスクロームキー | <code>YES</code> |

<!-- source:en p15 unit:48 -->

#### 1.3.4 機能モジュールのレイアウト {#134-function-module-layout}

<!-- source:en p15 unit:49 -->

EVB7の機能インターフェイス配分図:

<!-- source:en p15 unit:50 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p015-figure-01.webp)

<!-- source:en p15 unit:51 -->

図1-3 EVB7機能インタフェース分布図(前)

<!-- source:en p16 unit:53 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p016-figure-01.webp)

<!-- source:en p16 unit:54 -->

図1-4 EVB7機能インタフェース分布図(バック)

<!-- source:en p16 unit:55 -->

### 1.4 モジュール {#14-module}

<!-- source:en p16 unit:56 -->

RK3588 EVB7キットには、次のアイテムが含まれます。

<!-- source:en p16 unit:57 -->

- RK3588 EVB7

<!-- source:en p16 unit:58 -->

- 電源アダプタ、デフォルト仕様:100V AC〜240V AC、50Hzの入力。出力12V DC、3A

<!-- source:en p16 unit:59 -->

- ディスプレイ、仕様: MIPI; サイズ: 5.5 インチ/垂直スクリーン; 解像度: 1080 * 1920

<!-- source:en p16 unit:60 -->

- 1つの2.4G/5Gのデュアル バンドSMAの男性のコネクターのアンテナ

<!-- source:en p16 unit:61 -->

- IMX415の単眼カメラ モジュール(EVB_RK3588_EXTBOARD1_IMX415_V11_20211027)

<!-- source:en p16 unit:62 -->

### 1.5 電源オン/オフ/スタンバイ {#15-power-on-and-off-and-standby}

<!-- source:en p16 unit:63 -->

EVB7 の電源、電源遮断およびスタンバイ方法は次の通り導入されます:

<!-- source:en p16 unit:64 -->

- 電源: DC 12V 電源を使用して、メイン電源スイッチをオンにします。 Android インターフェイスを入力するのを待ちます。デフォルトのファームウェアが正常に起動していることを意味します。

<!-- source:en p16 unit:65 -->

- 電源遮断: 電源ボタンを6秒間押したまま、システムをシャットダウンします。

<!-- source:en p16 unit:66 -->

- スタンバイ:電源ボタンを押し、システムが最初のレベルのスタンバイ状態に入ります。 USB OTG接続がない場合、他の操作(キー操作など)がない場合、ソフトウェアにはWake_Lockソースはありません。 3秒後には、最初のレベルのスタンバイから2番目のレベルのスタンバイ状態に切り替えます。 電源ボタンでスタンバイモードを外すことができます。

<!-- source:en p17 unit:68 -->

### 1.6 ファームウェアのアップグレード {#16-firmware-upgrade}

<!-- source:en p17 unit:69 -->

#### 1.6.1 USB のドライバーの取付け {#161-usb-driver-installation}

<!-- source:en p17 unit:70 -->

EVBドライバのアップグレード前にドライバをインストールする必要があります。 以下は、Windowsシステム下にあるドライバのインストールプロセスについて説明します。 提供されたツールフォルダにあるDriverAssitant_v5.1.1を見つけて、DriverInstall.exeをクリックして次のインターフェイスをポップアップします。 「ドライバのインストール」をクリックし、ドライバーを正常にインストールするプロンプトを待ちます。 古いドライバがインストールされている場合は、「ドライバのアンインストール」をクリックし、ドライバを再インストールしてください。

<!-- source:en p17 unit:71 -->

![RK3588 EVB7](/assets/localized/figures/en/4517bf2bb55ded10b633.webp)

<!-- source:en p17 unit:72 -->

図1-5 成功ドライバーのインストールの回路図

<!-- source:en p17 unit:73 -->

#### 1.6.2 ファームウェアのアップグレード方法 {#162-firmware-upgrade-method}

<!-- source:en p17 unit:74 -->

RK3588 EVB7ファームウェアをアップグレードする方法は2つあります。

<!-- source:en p17 unit:75 -->

- 積込み機のアップグレードモードを入力してください。システムが動力を与えられた前に、SARADC_IN1は低めに保たれ、システムは積込み機の状態に入ります。 具体的な手順は以下の通りです。

<!-- source:en p17 unit:76 -->

1) パソコンにTYPECポートを接続し、メインボードのV+ /RECボタンを押し続けます。

<!-- source:en p17 unit:77 -->

2) EVBは12Vによって動力を与えられる。 電源が切れた場合はリセットボタンを押して下さい。

<!-- source:en p17 unit:78 -->

3) プログラミングツールが「Loaderデバイスが見つかる」と表示した後、V+/RECボタンを解放します。 ツールの赤い長方形領域で、右クリックして「インポート設定」を選択し、ファームウェアパスを見つけて、設定ファイルを選択します。

<!-- source:en p17 unit:79 -->

4) プログラミングツールは、ローダー、パラメータ、Ubootなどのファイルを選択するに対応しています。

<!-- source:en p17 unit:80 -->

5) [実行] をクリックしてアップグレード状態を入力します。 ツールの右側は、ダウンロード進捗状況と検証ステータスを表示する進行状況表示バーです。

<!-- source:en p18 unit:82 -->

![RK3588 EVB7](/assets/localized/figures/en/5299183841e28e860a94.webp)

<!-- source:en p18 unit:83 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p018-figure-02.webp)

<!-- source:en p18 unit:84 -->

図1-6 積込み機プログラミングモードの入力の回路図

<!-- source:en p18 unit:85 -->

- MASKROM のアップグレードモードを入力してください。システムが稼働する前に、SARADC_IN0 は低くなります。MASKROM の状態を入力します。 具体的な手順は以下の通りです。

<!-- source:en p18 unit:86 -->

1) パソコンにTYPECポートを接続し、ボード上のMASKROMボタンを押し続けます。

<!-- source:en p18 unit:87 -->

2) EVBは12Vによって動力を与えられる。 電源が切れた場合はリセットボタンを押して下さい。

<!-- source:en p18 unit:88 -->

3) プログラミングツールが「MASKROMデバイスが見つかった」と表示した後、MASKROMボタンを解放します。 ツールの赤い長方形領域で、右クリックして「インポート設定」を選択し、ファームウェアパスを見つけて、config.cfgファイルを選択します。

<!-- source:en p18 unit:89 -->

4) プログラミングツールは、Loader、パラメータ、Ubootなどのファイルを選択します。

<!-- source:en p18 unit:90 -->

5) [実行] をクリックしてアップグレード状態を入力します。 ツールの右側は、ダウンロード進捗状況と検証ステータスを表示する進行状況表示バーです。

<!-- source:en p19 unit:92 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p019-figure-01.webp)

<!-- source:en p19 unit:93 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p019-figure-02.webp)

<!-- source:en p19 unit:94 -->

図1-7 MASKROMプログラミングモードの入力の回路図

<!-- source:en p19 unit:95 -->

### 1.7 シリアルデバッグ {#17-serial-debugging}

<!-- source:en p19 unit:96 -->

#### 1.7.1シリアルポートツール {#171-serial-port-tool}

<!-- source:en p19 unit:97 -->

開発ボードのMINI USB Debugデバッグインターフェイスをコンピュータに接続し、PCエンドのデバイスマネージャで現在のポートCOM番号を取得します。

<!-- source:en p20 unit:99 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p020-figure-01.webp)

<!-- source:en p20 unit:100 -->

図1-8 現在のポートCOM番号を取得する

<!-- source:en p20 unit:101 -->

シリアルポートツールを開き、「クイックコネクト」インターフェイスの下に、最初にシリアルポートを選択し、対応するシリアルポート番号を選択し、バウドレートを1.5Mに変更します(RK3588はデフォルトで1.5Mバウドレートをサポートしています)、およびシリアルでフロー制御を閉じます。 最後に、シリアルポートデバッグインターフェイスに「オープン」ボタンを押してください。

<!-- source:en p21 unit:103 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p021-figure-01.webp)

<!-- source:en p21 unit:104 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p021-figure-02.webp)

<!-- source:en p21 unit:105 -->

図1-9 シリアルポートツール構成インターフェイス

<!-- source:en p22 unit:107 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p022-figure-01.webp)

<!-- source:en p22 unit:108 -->

図1-10 シリアルポートツールデバッグインターフェイス

<!-- source:en p22 unit:109 -->

#### 1.7.2 ADB Debug(デバブ) {#172-adb-debug}

<!-- source:en p22 unit:110 -->

1) ドライバーが正常にインストールされていることを確認し、PCは開発ボードの電源と同じ側にTYPE_Cポートに接続されています。

<!-- source:en p22 unit:111 -->

2) 開発板の電源をし、システムに進入して下さい;

<!-- source:en p22 unit:112 -->

3) PC側でadbツールを開きます。

<!-- source:en p22 unit:113 -->

4) adb デバッグを入力するには "adb シェル" を入力します。

<!-- source:en p22 unit:114 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p022-figure-02.webp)

<!-- source:en p22 unit:115 -->

図1-11 ADB 接続は正常

<!-- source:en p23 unit:116 -->

## 2 ハードウェア導入 {#2-hardware-introduction}

<!-- source:en p23 unit:117 -->

### 2.1 写真 {#21-the-pictures}

<!-- source:en p23 unit:118 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p023-figure-01.webp)

<!-- source:en p23 unit:119 -->

図2-1 RK3588 EVB7映像

<!-- source:en p24 unit:120 -->

### 2.2 パワーブロック図 {#22-power-block-diagram}

<!-- source:en p24 unit:121 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p024-figure-01.webp)

<!-- source:en p24 unit:122 -->

図2-2 RK3588 EVB7のブロック図

<!-- source:en p24 unit:123 -->

### 2.3 I2Cアドレス {#23-i2c-address}

<!-- source:en p24 unit:124 -->

開発ボードは、周辺機器の豊富なインターフェースを保有しています。 I2C 周辺機器をデバッグするユーザは I2C チャネルの多重化を伴います。 表2-1は、既存の開発ボードデバイスに対応するI2Cアドレスとレベル値を示します。 表2-1 I2Cチャネルに取付けられる周辺住所およびIOのレベルの価値の対応表

<!-- source:en p24 unit:125 -->

| I2Cチャンネル | デバイス | I2Cアドレス | パワードメイン |
| --- | --- | --- | --- |
| <code>I2C0_M2</code> | <code>RK860-2/RK860-3</code> | <code>0x42/0x43</code> | <code>3.3V</code> |
| <code>I2C1_M2</code> | <code>RK860-2</code> | <code>0x42</code> | <code>3.3V</code> |
| <code>I2C2_M4</code> | <code>MIPI DCPHY0/DCPHY1</code> | <code>TBD</code> | <code>1.8V</code> |
| <code>I2C3_M0</code> | <code>MIPI CSI0/MIPI CSI1</code> | <code>TBD</code> | <code>1.8V</code> |
| <code>I2C4_M1</code> | <code>STK3311-A/ICM-42607</code> | <code>TBD</code> | <code>1.8V</code> |
| <code>I2C5_M0</code> | <code>Touch Panel</code> | <code>TBD</code> | <code>3.3V</code> |
| <code>I2C6_M0</code> | <code>HYM8563TS</code> | <code>0xA3</code> | <code>3.3V</code> |
| <code>I2C7_M0</code> | <code>ES8388</code> | <code>0x10</code> | <code>1.8V</code> |
| <code>HDMITX0_I2C</code> | <code>HDMI_TX0</code> | <code>TBD</code> | <code>3.3V</code> |
| <code>HDMITX1_I2C</code> | <code>HDMI_TX1</code> | <code>TBD</code> | <code>3.3V</code> |
| <code>HDMIRX_I2C</code> | <code>HDMI_RX</code> | <code>TBD</code> | <code>3.3V</code> |

<!-- source:en p24 unit:126 -->

注意: 拡張ボードを使用する場合は、開発ボードのI2Cアドレスと競合しないことを確認してください。

<!-- source:en p25 unit:127 -->

### 2.4 延長コネクター情報 {#24-extension-connector-information}

<!-- source:en p25 unit:128 -->

実際の利用では、拡張ボードを作ることができます。 開発ボードコネクタのモデルは、U4600とU4700は、0.3mmピンと0.8mmスパッシングを備えた垂直ダブルロー80PINカードソケットです。 寸法は以下です。

中国の源のコネクター モデル:板61082-081402LF;合う拡張板のコネクター61083-081402LF。

<!-- source:en p25 unit:129 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p025-figure-01.webp)

<!-- source:en p25 unit:130 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p025-figure-02.webp)

<!-- source:en p26 unit:131 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p026-figure-01.webp)

<!-- source:en p26 unit:132 -->

図2-3ピッチ0.8mm縦の二重列80 PIN PCBのパッケージ

<!-- source:en p26 unit:133 -->

### 2.5 参照図 {#25-reference-diagram}

<!-- source:en p26 unit:134 -->

EVB7に対応した参考図とPCB設計情報は以下の通りです。

<!-- source:en p26 unit:135 -->

- 参照図: RK_EVB7_RK3588_LP4XD200P232SD8_V11_20230428RZF.DSN

<!-- source:en p26 unit:136 -->

- PCBの設計: RK_EVB7_RK3588_LP4XD200P232SD8_V11_20230428YWQ_final.brd

<!-- source:en p27 unit:137 -->

## 3モジュールの報告書 {#3-module-brief}

<!-- source:en p27 unit:138 -->

### 3.1 電源入力 {#31-power-input}

<!-- source:en p27 unit:139 -->

電源アダプタは、フロントエンドのバックコンバーター電源を通過した後、12V/3A電源を入力し、システム電源VCC4V0_SYSが取得され、システム電圧はPMICパワーマネジメントチップに提供され、異なる電圧はシステム使用のために出力されます。 力のアダプターの入力港、フロントエンドのバック・コンバーターおよびPMICの破片:

<!-- source:en p27 unit:140 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p027-figure-01.webp)

<!-- source:en p27 unit:141 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p027-figure-02.webp)

<!-- source:en p27 unit:142 -->

図3-1 DC12V入力、フロントエンドバックコンバータとPMICチップ

<!-- source:en p28 unit:143 -->

### 3.2 メモリ {#32-memory}

<!-- source:en p28 unit:144 -->

- eMMC:開発ボード上のストレージタイプはeMMC FLASHであり、デフォルト容量は32GBです。

<!-- source:en p28 unit:145 -->

- DDR:開発板DDRは4GB LPDDR4xの2部分を、8GBの総容量と採用します。

<!-- source:en p28 unit:146 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p028-figure-01.webp)

<!-- source:en p28 unit:147 -->

図3-2 LPDDR4xの所在地

<!-- source:en p28 unit:148 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p028-figure-02.webp)

<!-- source:en p28 unit:149 -->

図3-3 eMMCのロケーション EVBのキー位置をMASKROMプログラミングに:

<!-- source:en p28 unit:150 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p028-figure-03.webp)

<!-- source:en p28 unit:151 -->

図3-4 MASKROMプログラミングへのEVBの重要な位置

<!-- source:en p29 unit:152 -->

### 3.3 RTC回路 {#33-rtc-circuit}

<!-- source:en p29 unit:153 -->

RTC回路は、開発ボードまたは独自のボタンバッテリー(デフォルトでは含まれていません)によって供給することができるHYM8563TSチップを採用し、CR1220-3Vボタン電池をユーザで購入する必要があります)、ボードが電源オフにしても正確な時間を提供し続けることができることを確認し、I2C信号を介してマスターと通信する必要があります。

<!-- source:en p29 unit:154 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p029-figure-01.webp)

<!-- source:en p29 unit:155 -->

図3-5 RTC回路

<!-- source:en p29 unit:156 -->

### 3.4 主入力 {#34-key-input}

<!-- source:en p29 unit:157 -->

開発ボードは、RECOVERの検出ポートとしてSARADC_IN1を使用し、12ビット解像度をサポートし、V + /RECボタンを介してLOADERプログラミングモードを入力することができます。 また、ボードには、ハードウェアを介してマシンをリセットし、再起動するのに便利なRESETボタンもあります。 ほかにも、一般的にはいくつかのボタン:V +、V-、ESC、MENU、PWRON。 鍵の位置は次の通りです。

<!-- source:en p29 unit:158 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p029-figure-02.webp)

<!-- source:en p29 unit:159 -->

図3-6 主位置

<!-- source:en p30 unit:160 -->

### 3.5 SATAの電力ソケット {#35-sata-power-socket}

<!-- source:en p30 unit:161 -->

開発ボード出力12V/5Vによって使用されるSATA装置電源ポートはそれぞれ。

<!-- source:en p30 unit:162 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p030-figure-01.webp)

<!-- source:en p30 unit:163 -->

図3-7 スタタ出力 12V/5V 出力

<!-- source:en p30 unit:164 -->

### 3.6 PCIeのソケット {#36-pcie-socket}

<!-- source:en p30 unit:165 -->

開発ボードは、通信用の外部PCIeカードに接続できる標準PCIe3.0コネクタを使用しています。

<!-- source:en p30 unit:166 -->

- 作業モード:エンドポイント(EP)&ルートコンプレックス(RC)を終了します。

<!-- source:en p30 unit:167 -->

- リンクは4レーンのデータインタフェースをサポートしています。

<!-- source:en p30 unit:168 -->

- 100MHzクロックは、外部クロックチップAU5426によって提供されます。

<!-- source:en p30 unit:169 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p030-figure-02.webp)

<!-- source:en p30 unit:170 -->

図 3-8 PCIex4ソケット

<!-- source:en p30 unit:171 -->

### 3.7 イーサネットポート {#37-ethernet-port}

<!-- source:en p30 unit:172 -->

開発板は2つのRJ45港を支えます、二重ギガビットのイーサネット接続機能を提供できます。

<!-- source:en p31 unit:173 -->

ギガビットのイーサネット MAC および PCIe2.0 はそれぞれ外的な PHY の破片と接続するのに使用されています。 PHYモデルはRTL8211F-CG/RTL8111HSです。 特性は次の通りです:

<!-- source:en p31 unit:174 -->

- IEEE802.3標準、サポート双方向通信および半二重操作、サポート十字の検出および自己適応と互換性がある。

<!-- source:en p31 unit:175 -->

- 10/100/1000Mのデータ転送速度を支えて下さい。

<!-- source:en p31 unit:176 -->

- インターフェイスは分離の変圧器および表示燈が付いているRJ45インターフェイスの組合せを採用します。

<!-- source:en p31 unit:177 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p031-figure-01.webp)

<!-- source:en p31 unit:178 -->

図3-9ギガビットネットワークインターフェイス

<!-- source:en p31 unit:179 -->

### 3.8 SATAインターフェイス {#38-sata-interface}

<!-- source:en p31 unit:180 -->

開発ボードは7P SATAポート1個を配布しています。

<!-- source:en p31 unit:181 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p031-figure-02.webp)

<!-- source:en p31 unit:182 -->

図3-10 SATAインターフェイス

<!-- source:en p31 unit:183 -->

### 3.9 DPの出力 {#39-dp-output}

<!-- source:en p31 unit:184 -->

開発板は4K@60のビデオ出力までのDPインターフェイスのビデオ出力を支えます。

<!-- source:en p32 unit:185 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p032-figure-01.webp)

<!-- source:en p32 unit:186 -->

図3-11 DPのビデオ出力インターフェイス

<!-- source:en p32 unit:187 -->

### 3.10 BT/WIFIインターフェイス {#310-btwifi-interface}

<!-- source:en p32 unit:188 -->

ボード上のWIFI+BTモジュールはAMPAK AP6398Sを採用し、特性は次のとおりです。

<!-- source:en p32 unit:189 -->

- 2x2WIFI (2.4G および 5G、802.11 a/b/g/n/ac)、BT5.0 機能および 2 つの外的な SMA インターフェイス アンテナを支えて下さい。

<!-- source:en p32 unit:190 -->

- BTデータではUART通信モードを採用しています。

<!-- source:en p32 unit:191 -->

- BT 音声はマスター I2S インターフェイスに接続されます。

<!-- source:en p32 unit:192 -->

- WIFI データは SDIO インターフェイスを採用します。 RK3588 EVB7は1つの2.4GHz/5GHzのデュアル モードのアンテナが装備されています。

<!-- source:en p32 unit:193 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p032-figure-02.webp)

<!-- source:en p32 unit:194 -->

図3-12 BT/WIFIのアンテナ インターフェイス

<!-- source:en p33 unit:195 -->

### 3.11 Debugインターフェイス {#311-debug-interface}

<!-- source:en p33 unit:196 -->

開発ボードには、MINI USBデバッグインターフェースをサポートする内蔵USB-to-UARTチップがあります。

<!-- source:en p33 unit:197 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p033-figure-01.webp)

<!-- source:en p33 unit:198 -->

図3-13 Debugインターフェイス

<!-- source:en p33 unit:199 -->

### 3.12 RS485&RS232 {#312-rs485rs232}

<!-- source:en p33 unit:200 -->

EVBボードは、RS485と1つのRS232インターフェイスを予約しました。

<!-- source:en p33 unit:201 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p033-figure-02.webp)

<!-- source:en p33 unit:202 -->

図3-14 RS485ソケット

<!-- source:en p34 unit:203 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p034-figure-01.webp)

<!-- source:en p34 unit:204 -->

図3-15 RS232ソケット

<!-- source:en p34 unit:205 -->

### 3.13 MIPI D/CPHY の入力インターフェイス {#313-mipi-dcphy-input-interface}

<!-- source:en p34 unit:206 -->

MIPI D/CPHY の入力インターフェイスは 0.8mm のピッチが付いている縦 80pin ソケット (61082-081402LF のセクション 2.4 を、見ます)採用し、二重 MIPI D/CPHY インターフェイスの入力を支えます。 2方向4Lane DPHYモジュール入力または双方向3trio CPHYモジュール入力をサポートできます。 MIPI DPHY/CPHY は 4.5Gbps/Lane および 5.7Gbps/Trio までそれぞれ対応します。 この80pinソケットのためのソケットモデルは61083-081402LFです。 パッケージサイズ仕様は、第2.4章をご参照ください。 拡張ボードは必要に応じて作ることができます。

<!-- source:en p34 unit:208 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p034-figure-02.webp)

<!-- source:en p34 unit:209 -->

図3-16 MIPI D/CPHY RX入力インターフェイス

<!-- source:en p35 unit:210 -->

MIPI D/CPHY_RX インターフェイス信号のシーケンスは次のとおりです。 表 3-1 MIPID/CPHY_RX 信号の定義テーブル

<!-- source:en p35 unit:211 -->

| ピン | DPHY (単一) | DPHY (デュアル) | ピン |
| --- | --- | --- | --- |
| <code>1</code> | <code>GND</code> | <code>GND</code> | <code>2</code> |
| <code>3</code> | <code>MIPI_DPHY1_RX_D0N/MIPI_CPHY1_RX_TRIO0_A</code> | <code>MIPI_DPHY0_RX_D0N/MIPI_CPHY0_RX_TRIO0_A</code> | <code>4</code> |
| <code>5</code> | <code>MIPI_DPHY1_RX_D0P/MIPI_CPHY1_RX_TRIO0_B</code> | <code>MIPI_DPHY0_RX_D0P/MIPI_CPHY0_RX_TRIO0_B</code> | <code>6</code> |
| <code>7</code> | <code>GND</code> | <code>GND</code> | <code>8</code> |
| <code>9</code> | <code>MIPI_DPHY1_RX_D1N/MIPI_CPHY1_RX_TRIO0_C</code> | <code>MIPI_DPHY0_RX_D1N/MIPI_CPHY0_RX_TRIO0_C</code> | <code>10</code> |
| <code>11</code> | <code>MIPI_DPHY1_RX_D1P/MIPI_CPHY1_RX_TRIO1_A</code> | <code>MIPI_DPHY0_RX_D1P/MIPI_CPHY0_RX_TRIO1_A</code> | <code>12</code> |
| <code>13</code> | <code>GND</code> | <code>GND</code> | <code>14</code> |
| <code>15</code> | <code>MIPI_DPHY1_RX_CLKN/MIPI_CPHY1_RX_TRIO1_B</code> | <code>MIPI_DPHY0_RX_CLKN/MIPI_CPHY0_RX_TRIO1_B</code> | <code>16</code> |
| <code>17</code> | <code>MIPI_DPHY1_RX_CLKP/MIPI_CPHY1_RX_TRIO1_C</code> | <code>MIPI_DPHY0_RX_CLKP/MIPI_CPHY0_RX_TRIO1_C</code> | <code>18</code> |
| <code>19</code> | <code>GND</code> | <code>GND</code> | <code>20</code> |
| <code>21</code> | <code>MIPI_DPHY1_RX_D2N/MIPI_CPHY1_RX_TRIO2_A</code> | <code>MIPI_DPHY0_RX_D2N/MIPI_CPHY0_RX_TRIO2_A</code> | <code>22</code> |
| <code>23</code> | <code>MIPI_DPHY1_RX_D2P/MIPI_CPHY1_RX_TRIO2_B</code> | <code>MIPI_DPHY0_RX_D2P/MIPI_CPHY0_RX_TRIO2_B</code> | <code>24</code> |
| <code>25</code> | <code>GND</code> | <code>GND</code> | <code>26</code> |
| <code>27</code> | <code>MIPI_DPHY1_RX_D3N/MIPI_CPHY1_RX_TRIO2_C</code> | <code>MIPI_DPHY0_RX_D3N/MIPI_CPHY0_RX_TRIO2_C</code> | <code>28</code> |
| <code>29</code> | <code>MIPI_DPHY1_RX_D3P/NO_USE</code> | <code>MIPI_DPHY0_RX_D3P/NO_USE</code> | <code>30</code> |
| <code>31</code> | <code>GND</code> | <code>GND</code> | <code>32</code> |
| <code>33</code> | <code>NC</code> | <code>NC</code> | <code>34</code> |
| <code>35</code> | <code>NC</code> | <code>NC</code> | <code>36</code> |
| <code>37</code> | <code>GND</code> | <code>GND</code> | <code>38</code> |
| <code>39</code> | <code>MIPI_CAM1_CLKOUT</code> | <code>MIPI_CAM2_CLKOUT</code> | <code>40</code> |
| <code>41</code> | <code>NC</code> | <code>NC</code> | <code>42</code> |
| <code>43</code> | <code>GND</code> | <code>GND</code> | <code>44</code> |
| <code>45</code> | <code>I2C2_SDA_M4_MIPI</code> | <code>I2C2_SDA_M4_MIPI</code> | <code>46</code> |
| <code>47</code> | <code>I2C2_SCL_M4_MIPI</code> | <code>I2C2_SCL_M4_MIPI</code> | <code>48</code> |
| <code>49</code> | <code>NC</code> | <code>NC</code> | <code>50</code> |
| <code>51</code> | <code>MIPI_CAM1_PDN_L</code> | <code>MIPI_CAM2_PDN_L</code> | <code>52</code> |
| <code>53</code> | <code>NC</code> | <code>NC</code> | <code>54</code> |
| <code>55</code> | <code>NC</code> | <code>NC</code> | <code>56</code> |
| <code>57</code> | <code>MIPI_DPHY_FSYNC</code> | <code>MIPI_DPHY_FSYNC</code> | <code>58</code> |
| <code>59</code> | <code>MIPI_DPHY_HSYNC/PWM15_M2</code> | <code>MIPI_DPHY_HSYNC</code> | <code>60</code> |
| <code>61</code> | <code>VCC_1V8_S3</code> | <code>VCC_3V3_S3</code> | <code>62</code> |
| <code>63</code> | <code>NC</code> | <code>NC</code> | <code>64</code> |
| <code>65</code> | <code>MIPI_CAM1_PWREN_H</code> | <code>MIPI_CAM2_PWREN_H</code> | <code>66</code> |
| <code>67</code> | <code>IRC_AIN</code> | <code>NC</code> | <code>68</code> |
| <code>69</code> | <code>IRC_BIN</code> | <code>NC</code> | <code>70</code> |
| <code>71</code> | <code>NC</code> | <code>NC</code> | <code>72</code> |
| <code>73</code> | <code>NC</code> | <code>NC</code> | <code>74</code> |
| <code>75</code> | <code>GND</code> | <code>GND</code> | <code>76</code> |
| <code>77</code> | <code>VCC_5V0</code> | <code>GND</code> | <code>78</code> |
| <code>79</code> | <code>VCC_5V0</code> | <code>VCC12V_DCIN</code> | <code>80</code> |

<!-- source:en p36 unit:212 -->

### 3.14 MIPI DPHYの入力インターフェイス {#314-mipi-dphy-input-interface}

<!-- source:en p36 unit:213 -->

MIPI DPHY入力インターフェースは、0.8mm(61082-081402LFのピッチで縦80pinソケットを採用し、仕様については2.4節参照)。 2つの4Lane MIPI DPHYモジュールの入力か4つの2Lane MIPI DPHY信号の入力を支えることができます。 MIPI DPHYは、それぞれ2.5Gbps/Laneまで対応しています。 MIPI D/CPHY と共に、最大 6 つのモジュールの入力を形作ることができます。 この80pinソケットのためのソケットモデルは61083-081402LFです。 パッケージサイズ仕様は、第2.4章をご参照ください。

<!-- source:en p36 unit:214 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p036-figure-01.webp)

<!-- source:en p36 unit:215 -->

図3-17 MIPI DPHYのビデオ入力インターフェイス表3-2 MIPI DPHY_RX信号の定義テーブル

<!-- source:en p36 unit:216 -->

| ピン | DPHY (単一) | DPHY (デュアル) | ピン |
| --- | --- | --- | --- |
| <code>1</code> | <code>GND</code> | <code>GND</code> | <code>2</code> |
| <code>3</code> | <code>MIPI_CSI0_RX_D0N</code> | <code>MIPI_CSI1_RX_D0N</code> | <code>4</code> |
| <code>5</code> | <code>MIPI_CSI0_RX_D0P</code> | <code>MIPI_CSI1_RX_D0P</code> | <code>6</code> |
| <code>7</code> | <code>GND</code> | <code>GND</code> | <code>8</code> |
| <code>9</code> | <code>MIPI_CSI0_RX_D1N</code> | <code>MIPI_CSI1_RX_D1N</code> | <code>10</code> |
| <code>11</code> | <code>MIPI_CSI0_RX_D1P</code> | <code>MIPI_CSI1_RX_D1P</code> | <code>12</code> |
| <code>13</code> | <code>GND</code> | <code>GND</code> | <code>14</code> |
| <code>15</code> | <code>MIPI_CSI0_RX_CLK0N</code> | <code>MIPI_CSI1_RX_CLK0N</code> | <code>16</code> |
| <code>17</code> | <code>MIPI_CSI0_RX_CLK0P</code> | <code>MIPI_CSI1_RX_CLK0P</code> | <code>18</code> |
| <code>19</code> | <code>GND</code> | <code>GND</code> | <code>20</code> |
| <code>21</code> | <code>MIPI_CSI0_RX_D2N</code> | <code>MIPI_CSI1_RX_D2N</code> | <code>22</code> |
| <code>23</code> | <code>MIPI_CSI0_RX_D2P</code> | <code>MIPI_CSI1_RX_D2P</code> | <code>24</code> |
| <code>25</code> | <code>GND</code> | <code>GND</code> | <code>26</code> |
| <code>27</code> | <code>MIPI_CSI0_RX_D3N</code> | <code>MIPI_CSI1_RX_D3N</code> | <code>28</code> |
| <code>29</code> | <code>MIPI_CSI0_RX_D3P</code> | <code>MIPI_CSI1_RX_D3P</code> | <code>30</code> |
| <code>31</code> | <code>GND</code> | <code>GND</code> | <code>32</code> |
| <code>33</code> | <code>MIPI_CSI0_RX_CLK1N</code> | <code>MIPI_CSI1_RX_CLK1N</code> | <code>34</code> |
| <code>35</code> | <code>MIPI_CSI0_RX_CLK1P</code> | <code>MIPI_CSI1_RX_CLK1P</code> | <code>36</code> |
| <code>37</code> | <code>GND</code> | <code>GND</code> | <code>38</code> |
| <code>39</code> | <code>MIPI_CAM3_CLKOUT</code> | <code>MIPI_CAM4_CLKOUT</code> | <code>40</code> |
| <code>41</code> | <code>NC</code> | <code>NC</code> | <code>42</code> |
| <code>43</code> | <code>GND</code> | <code>GND</code> | <code>44</code> |
| <code>45</code> | <code>I2C3_SDA_M0_MIPI</code> | <code>I2C3_SDA_M0_MIPI</code> | <code>46</code> |
| <code>47</code> | <code>I2C3_SCL_M0_MIPI</code> | <code>I2C3_SCL_M0_MIPI</code> | <code>48</code> |
| <code>49</code> | <code>NC</code> | <code>NC</code> | <code>50</code> |
| <code>51</code> | <code>MIPI_CAM3_PDN_L</code> | <code>MIPI_CAM5_PDN_L</code> | <code>52</code> |
| <code>53</code> | <code>NC</code> | <code>NC</code> | <code>54</code> |
| <code>55</code> | <code>MIPI_CAM4_PDN_L</code> | <code>MIPI_CAM6_PDN_L</code> | <code>56</code> |
| <code>57</code> | <code>MIPI_DPHY_FSYNC</code> | <code>MIPI_DPHY_FSYNC</code> | <code>58</code> |
| <code>59</code> | <code>MIPI_DPHY_HSYNC/PWM15_M2</code> | <code>MIPI_DPHY_HSYNC</code> | <code>60</code> |
| <code>61</code> | <code>VCC_1V8_S3</code> | <code>VCC_3V3_S3</code> | <code>62</code> |
| <code>63</code> | <code>NC</code> | <code>NC</code> | <code>64</code> |
| <code>65</code> | <code>MIPI_CAM3/4_PWREN_H</code> | <code>MIPI_CAM5/6_PWREN_H</code> | <code>66</code> |
| <code>67</code> | <code>IRC_AIN</code> | <code>NC</code> | <code>68</code> |
| <code>69</code> | <code>IRC_BIN</code> | <code>NC</code> | <code>70</code> |
| <code>71</code> | <code>NC</code> | <code>NC</code> | <code>72</code> |
| <code>73</code> | <code>NC</code> | <code>NC</code> | <code>74</code> |
| <code>75</code> | <code>GND</code> | <code>GND</code> | <code>76</code> |
| <code>77</code> | <code>VCC_5V0</code> | <code>GND</code> | <code>78</code> |
| <code>79</code> | <code>VCC_5V0</code> | <code>VCC12V_DCIN</code> | <code>80</code> |

<!-- source:en p37 unit:217 -->

### 3.15 TypeCインターフェイス {#315-typec-interface}

<!-- source:en p37 unit:218 -->

開発ボードは、完全なTYPECインターフェイスをサポートし、次の機能をサポートしています。

<!-- source:en p37 unit:219 -->

- このインターフェイスのTYPEC0_USB20_OTGはファームウェアをダウンロードするのに使用することができます

<!-- source:en p37 unit:220 -->

- サポートTYPEC機能

<!-- source:en p37 unit:221 -->

- DP1.4の出力を支えて下さい

<!-- source:en p38 unit:222 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p038-figure-01.webp)

<!-- source:en p38 unit:223 -->

図3-18 TYPECインターフェイス

<!-- source:en p38 unit:224 -->

### 3.16 USB3.0インターフェイス {#316-usb30-interface}

<!-- source:en p38 unit:225 -->

開発ボードは、USB3.0 OTGインタフェースをサポートしています。インターフェイスは、開発者がUSB3.0 Uディスクやその他のUSB3.0デバイスにアクセスするのに便利です。

<!-- source:en p38 unit:226 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p038-figure-02.webp)

<!-- source:en p38 unit:227 -->

図3-19 USB3.0 OTGインターフェイス

<!-- source:en p38 unit:228 -->

### 3.17 USB2.0 OTG/Hostインターフェイス {#317-usb20-otghost-interface}

<!-- source:en p38 unit:229 -->

開発ボードは1つをサポートしています USB2 .0 と 1 つ USB2 .0 OTG、マウス、Uディスク、BluetoothなどのUSBデバイスの接続をサポート。

<!-- source:en p39 unit:230 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p039-figure-01.webp)

<!-- source:en p39 unit:231 -->

図3-20 USB2.0インターフェイス

<!-- source:en p39 unit:232 -->

### 3.18 HDMIの出力インターフェイス {#318-hdmi-output-interface}

<!-- source:en p39 unit:233 -->

開発板は2つのHDMI標準A出力インターフェイス、HDMI2.1までのおよび8K@60fpsのビデオ出力まで支えます。

<!-- source:en p39 unit:234 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p039-figure-02.webp)

<!-- source:en p39 unit:235 -->

図3-21 HDMI TXインターフェイス

<!-- source:en p39 unit:236 -->

### 3.19 HDMIの入力インターフェイス {#319-hdmi-input-interface}

<!-- source:en p39 unit:237 -->

開発板は1つのHDMIの入力インターフェイスを支えます、4K60fpsのビデオ入力までのHDMI2.0のビデオ入力を、支えます。

<!-- source:en p40 unit:238 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p040-figure-01.webp)

<!-- source:en p40 unit:239 -->

図3-22 HDMI RXインターフェイス

<!-- source:en p40 unit:240 -->

### 3.20 ファンの電源コネクタ {#320-fan-power-connector}

<!-- source:en p40 unit:241 -->

開発板はファン インターフェイスを、サポートします12V/5Vファンを予約し、調節可能な速度を支えます。 12Vファンと開発ボードが装備されています。 左から右へ続くインターフェイスラインは、GND、12V、センサー、制御です。

<!-- source:en p40 unit:242 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p040-figure-02.webp)

<!-- source:en p40 unit:243 -->

図3-23ファンの電源インターフェイス

<!-- source:en p40 unit:244 -->

### 3.21 センサー モジュールの拡張 {#321-sensor-module-expansion}

<!-- source:en p40 unit:245 -->

800W ピクセルまでのサポートが可能な IMX415 モジュールが開発ボードに搭載されています。

<!-- source:en p40 unit:246 -->

- 自動白いバランス、3D騒音低減、HDR をサポート

<!-- source:en p40 unit:247 -->

- RAW10/RAW12のデータ出力を支えて下さい;

<!-- source:en p40 unit:248 -->

- センサー モジュールの昼と夜モードを制御することができる統合されたIRCUTの切換え回路;

<!-- source:en p40 unit:249 -->

- 必要に応じてステレオビジョンアプリケーションに拡張できるモジュールに24pin MIPIインターフェースの1セットが予約されます。

<!-- source:en p41 unit:250 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p041-figure-01.webp)

<!-- source:en p41 unit:251 -->

図3-24 IMX415モジュールボードIMX415モジュール拡張インターフェース信号シーケンスは次のとおりです。表3-3 IMX415モジュール拡張インターフェイス信号定義テーブル

<!-- source:en p41 unit:252 -->

| ピン | DPHY |
| --- | --- |
| <code>1</code> | <code>GND</code> |
| <code>2</code> | <code>GND</code> |
| <code>3</code> | <code>NC</code> |
| <code>4</code> | <code>MIPI_DCPHY1_RX_RST_L</code> |
| <code>5</code> | <code>I2C5_SDA_M0_MIPI</code> |
| <code>6</code> | <code>I2C5_SCL_M0_MIPI</code> |
| <code>7</code> | <code>GND</code> |
| <code>8</code> | <code>GND</code> |
| <code>9</code> | <code>MIPI_DPHY1_RX_D0N</code> |
| <code>10</code> | <code>MIPI_DPHY1_RX_D0P</code> |
| <code>11</code> | <code>MIPI_DPHY1_RX_D1N</code> |
| <code>12</code> | <code>MIPI_DPHY1_RX_D1P</code> |
| <code>13</code> | <code>MIPI_DPHY1_RX_D2N</code> |
| <code>14</code> | <code>MIPI_DPHY1_RX_D2P</code> |
| <code>15</code> | <code>MIPI_DPHY1_RX_D3N</code> |
| <code>16</code> | <code>MIPI_DPHY1_RX_D3P</code> |
| <code>17</code> | <code>GND</code> |
| <code>18</code> | <code>MIPI_DPHY1_RX_CLKN</code> |
| <code>19</code> | <code>MIPI_DPHY1_RX_CLKP</code> |
| <code>20</code> | <code>GND</code> |
| <code>21</code> | <code>MIPI_CAM2_CLKOUT</code> |
| <code>22</code> | <code>VCC_3V3_O</code> |
| <code>23</code> | <code>VCC_3V3_D</code> |
| <code>24</code> | <code>VCC_3V3_A</code> |

<!-- source:en p42 unit:253 -->

### 3.22 スピーカー インターフェイス {#322-speaker-interface}

<!-- source:en p42 unit:254 -->

開発ボードは、スピーカーポート2個、一般的なスピーカーはアクリルハウジングにプレインストールされています。

<!-- source:en p42 unit:255 -->

![RK3588 EVB7](/docs/rockchip-rk3588-evb7/assets/en-p042-figure-01.webp)

<!-- source:en p42 unit:256 -->

図3-25 SPKソケット

<!-- source:en p43 unit:257 -->

## 4 注意事項 {#4-precautions}

<!-- source:en p43 unit:258 -->

RK3588 EVB7は実験室か工学環境のために、操作の前に次の注意事項を読んで下さい:

<!-- source:en p43 unit:259 -->

- 状況がなければ、画面インターフェイスと拡張ボードはホットスワップできます。

<!-- source:en p43 unit:260 -->

- 開発ボードをアンパックし、インストールする前に、開発ボードハードウェアに静電放電(ESD)の損傷を避けるために、必要な帯電防止対策を講じます。

<!-- source:en p43 unit:261 -->

- 開発板を握るときは、開発板の端を握り、開発板の露出した金属部分に触れないようにしてください。静電気によって引き起こされる開発板のコンポーネントへの損傷を避けるためです。

<!-- source:en p43 unit:262 -->

- 発熱源、電磁妨害源および放射線源、電磁波の敏感な装置(医療機器のような)、等からそれらを保つために乾燥した表面に開発板を置いて下さい。

{% endraw %}
