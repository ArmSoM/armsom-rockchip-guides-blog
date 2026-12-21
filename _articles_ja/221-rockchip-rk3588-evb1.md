---
title: RockchipRK3588 EVB1完全なユーザー ガイド
description: RockchipRK3588 EVB1完全ユーザーガイド — V1.2、PMIC、MIPI、PCIe、SATA、USB、HDMI、JTAG
excerpt: RockchipRK3588 EVB1完全なユーザー ガイド
translation_key: 221-rockchip-rk3588-evb1
slug: 221-rockchip-rk3588-evb1
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: hardware
products: []
tags:
- ArmSoM
- Rockchip
- RK3588
- EVB1
- ハードウェア
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipRK3588 EVB1完全なユーザー ガイド

ArmSoMプラットフォーム参照: これは、ArmSoMボードの動作マニュアルではなく、RockchipRK3588 EVB1のためのメーカーガイドです。 電源、コネクタ、ボタン、PMIC、ピンの割り当ては、EVB1のソースを参照します。 ArmSoM ハードウェアに何かを適用する前に、SoC、回路図、ボードのリビジョンを確認します。 たとえば、Android を使用しますが、統一された SDK/BSP やカーネルバージョンは指定されていません。実際のターゲットボードにマッチするファームウェアやツールを使用してください。 ハードウェア検証は行いません。 製造業者の特徴およびスクリーンショットはArmSoMの測定ではないです。 フラッシュは、保存されたデータを上書きできます。ファームウェアをバックアップして検証します。

ソース:中国と英語RK3588 EVB1ユーザーガイドV1.2。 技術的な序文、頭字語、章1–4は、すべてで保持されます。 ソースの違いと未解決チェックは、最後にリストされています。

基本機能やハードウェア機能、多機能ハードウェア構成、ソフトウェアデバッグ操作方法を中心に紹介しています。 RK3588 EVB1 . . . デバッグの活用を支援する RK3588 EVB1 より速く、より正確に、そして精通して RK3588 チップ開発とアプリケーションソリューション

製品バージョン このドキュメントに対応する製品バージョンは以下の通りです。

| 品名(商品名) | 製品バージョン |
| --- | --- |
| RK3588 EVB1 | RK_EVB1_RK3588_LP4XD200P232SD10H1_V10_20210818 |

この文書で用いられる頭字語:

| 略語 | 英語の意味 | 中国語の意味 |
| --- | --- | --- |
| CPU | 中央処理ユニット | 中央処理装置 |
| NPU | 神経ネットワーク処理ユニット | ニューラルネットワーク処理装置 |
| VPU | ビデオ処理ユニット | ビデオ処理装置 |
| DDR | 二重データ率 | DDR 同期型ダイナミック RAM |
| eMMC | 組み込みマルチメディアカード | 組み込みマルチメディアカード（eMMC） |
| eDP | 埋め込まれた DisplayPort | 組み込みデジタル映像・音声インターフェース |
| HDMI | 高い定義マルチメディアのインターフェイス | 高精細マルチメディアインターフェース（HDMI） |
| I2C | 集積回路 | I²C（2 線式シリアル通信バス） |
| I2S | インターICサウンド | IC 間デジタルオーディオバス（I²S） |
| PMIC | パワーマネジメントIC | 電源管理 IC |
| LDO | 低い低下の線形調整装置 | 低ドロップアウトリニアレギュレーター |
| DCDC | 直接流れへの流れ | DC-DC 変換 |
| CAN | コントローラエリアネットワーク | コントローラーエリアネットワーク（CAN） |
| SARADC | 成功的な近似の登録アナログをデジタルコンバーターに | 逐次比較型 A/D コンバーター（SAR ADC） |
| UART | 普遍的な非同期受信機/送信機 | 汎用非同期送受信回路（UART） |
| JTAG | ジョイントテストアクショングループ | Joint Test Action Group（JTAG） |
| PWM | 脈拍幅の変調 | パルス幅変調（PWM） |
| MIPI | モバイル業界プロセッサインターフェイス | モバイル産業向けプロセッサーインターフェース（MIPI） |
| LVDS | 低電圧差動信号 | 低電圧差動信号（LVDS） |
| PMIC | パワーマネジメントIC | 電源管理 IC |
| PMU | パワーマネジメントユニット | 電源管理ユニット |
| RK/Rockchip | 岩盤チップ電子株式会社 | Rockchip Electronics Co., Ltd. |
| USB | ユニバーサルシリアルバス | ユニバーサルシリアルバス（USB） |
| SATA | シリアル高度な技術添付ファイル | Serial ATA（SATA） |
| PCIe | 周辺コンポーネント相互接続エクスプレス | PCI Express（PCIe） |
| RGB | 、赤く、緑;RGB色モードは企業で色の標準です | 赤・緑・青による RGB 色モデル。産業分野で用いられる色の表現方式です。 |
| VGA | ビデオ グラフィックスの配列 | コンピューター用ビデオ表示インターフェース |
| ADB | アンドロイドデバッグブリッジ | Android Debug Bridge（ADB） |
| IR | 赤外線放射線 | 赤外線 |
| SPDIF | ソニー/フィリップスデジタルインターフェース | Sony／Philips デジタルオーディオインターフェース |
| RTC | リアルタイムクロック | リアルタイムクロック（RTC） |
| RGMII | ギガビット媒体の独立したインターフェイスを減らして下さい | Reduced Gigabit Media Independent Interface（RGMII） |
| WIFI | ワイヤレス ファイデリティー | Wi-Fi |
| CIF | カメラインターフェイス | カメラインターフェース |

## 1 システム導入 {#1-system-introduction}

### 1.1 RK3588の紹介 {#11-rk3588-introduction}

RK3588は高性能、低電力の塗布プロセッサの破片です。 4つのCortex-A76、4のCortex-A55および独立したネオン コプロセッサを統合します。 ARM PC、エッジコンピューティング、パーソナルモバイルインターネットデバイス、およびその他のマルチメディア製品に適しています。 RK3588は、さまざまな強力な組み込みハードウェアエンジンを組み込んでおり、ハイエンドアプリケーションに優れた性能を提供します。 8K@60fps H.265とVP9デコーダー、8k@30fps H.264デコーダーと4K@60fps AV1デコーダをサポートしています。 また、8K@30fps H.264およびH.265エンコーダ、高品質のJPEGエンコーダ/デコーダー、専用の画像プリプロセッサとポストプロセッサをサポートしています。 RK3588はOpenGL ES1.1/2.0/3.2、OpenCL 2.2およびVulkan 1.2と完全に互換性のある作り付けの3D GPUを持っています。 MMU の特別な 2D ハードウェア エンジンは表示性能を最大限に高め、滑らかな操作の経験を提供します。 RK3588は、ハードウェアをベースにした最大48MピクセルのISPを新たに生成しました。 HDR、3A、LCC、3DNR、2DNR、シャープニング、防具、魚眼補正、ガンマ補正など、多くのアルゴリズムアクセラレータを実装しています。 RK3588 に埋め込まれた NPU は INT4/INT8/INT16/FP16 の混合操作を支え、計算力は 6TOP までです。 また、TensorFlow/MXNet/PyTorch/Caffeなどのフレームワークをベースとしたネットワークモデルも簡単に変換できます。 RK3588は高性能4チャネルの外的な記憶インターフェイス(LPDDR4/LPDDR4X/LPDDR5)を持っています、そしてまたさまざまなクラスの適用を柔軟に支える周辺インターフェイスの完全なセットを提供します。

### 1.2 RK3588の破片のブロック図 {#12-rk3588-chip-block-diagram}

![RK3588 EVB1オリジナルフィギュア — 1](/docs/rockchip-rk3588-evb1/assets/en-p012-figure-01.webp)

図1-1 RK3588の破片のブロック図

### 1.3 システムフレームワーク {#13-system-framework}

#### 1.3.1 システム ブロック図 {#131-system-block-diagram}

RK3588 EVB1システムは、システムの中心チップとしてRK3588を使用し、2つの電源スキーム、RK806-2デュアルPMICまたはRK806-1シングルPMICを選択することができます。 LPDDR4X、eMMC、MIPI TX、SATA/PCIeなどの機能外部デバイスインターフェイスを使用して、安定した量産ソリューションを統合します。 詳細なシステムブロック図は以下の通りです。

![RK3588 EVB1オリジナルフィギュア — 2](/docs/rockchip-rk3588-evb1/assets/en-p013-system-block.webp)

図1-2 RK3588 EVB1システムブロック図

#### 1.3.2 機能概要 {#132-function-summary}

RK3588 EVB1には、以下の機能が含まれています。

- DC電源:DC 12Vのアダプターの電源インターフェイス;

- タイプC:システムファームウェアのアップグレード チャネルおよびDP1.4出力インターフェイスと互換性がある1つの完全なTYPECインターフェイス;

- USB2.0 HOST0/1:双方向USB2.0標準-Aインターフェイスは、マウス、Uディスク、USBハブおよび他の装置に接続することができます。

- MIPI DCPHY:4lane MIPI DPHYまたは3trio MIPICPHY信号入力の2つのチャネルのサポート2チャネル、80pinソケット経由でアクセス;

- MIPI DPHY: 4lane または 2lane MIPI 信号入力の 2 つのチャネルのサポート 2 チャネル、80pin ソケット経由でアクセス;

- HDMI2.1 出力: 2 つの HDMI2.1 出力標準 A インターフェイスは、単一のチャネル 8K@60Hz まで出力を支えることができます;

- MIPI DPHY0/1 TX:4lane MIPI信号出力の2つのチャネルを支えて下さい、FPCラインによってアクセスして下さい;

- VGA OUT: DP信号はVAG出力に変換

- PCIe Wi-Fi(2T2RWifi6&BT5.0): Wi-FiモデルはAP6275P/AP6275PR3、外部SMAのアンテナ、サポート無線インターネット機能です

- イーサネット:サポート2チャネルRJ45は10/100/1000Mのイーサネットを左舷に取ります;

- 可聴周波インターフェイス:サポート スピーカー、イヤホーンの出力音、単一のMICの録音

- SATA3.0 インターフェイス: 2 つの 7pin SATA インターフェイス

- PCIe3.0インターフェイス:PCIe装置を拡大するのに使用される1つの標準的なPCIex4インターフェイス;

- UART Debug: ログ情報を表示するユーザデバッグ、TYPECとMINI USBインターフェイスのサポート

- JTAG: システムのJTAGデバッグインターフェイス;

- システム キー: リセット、MASKROM、PWRON、V+/Recover、V-、メニュー、ESCボタンを含んで下さい;

- SPDIF:デジタル オーディオ インターフェイスを支えて下さい;

- RTC: HYM8563TSの破片を使用して、開発板かボタン電池によって動力を与えられることができます(CR1220-3V)

#### 1.3.3 機能インターフェイス {#133-functional-interface}

表1-1 PCBの機能インターフェイスの紹介のテーブル

| 機能 | 使用可能か否認しない |
| --- | --- |
| LPDDR4x (total 容量 8GB) | YES |
| eMMC (total 容量 32GB) | YES |
| SPIフラッシュ | デフォルトでパッチなし |
| DC 12V入力 | YES |
| USB3.0 OTG (1港) | YES |
| USB2.0 ホスト(2ポート) | YES |
| MIPI D/CPHY RXの特長 | YES |
| MIPI ジグ RX | YES |
| HDMI2.0 RXの特長 | YES |
| HDMI2.1 出力(2ポート) | YES |
| MIPI DPHY DSI TX1 (2x4lane) の特長 | YES |
| VGA アウト | YES |
| BT&PCIe Wifi(2x2 Wifi&BT5.0) | YES |
| 1000 Mbpsのイーサネット ポート10M/100M/1000M (2港) | YES |
| 音声(SPK、MIC、Earphone) | YES |
| SATA3.0 インターフェイス(2 港) | YES |
| PCIe3.0インターフェイス(4Lane) | YES |
| UART Debug(TPYEC/MINI USB) のデバッグ | YES |
| JTAG インターフェイス | YES |
| システムキー | YES |
| マスクロームキー | YES |

#### 1.3.4 機能モジュールのレイアウト {#134-function-module-layout}

EVB1の機能インターフェイス配分図:

![RK3588 EVB1オリジナルフィギュア — 3](/docs/rockchip-rk3588-evb1/assets/en-p015-figure-01.webp)

図1-3 EVB1機能インタフェース分布図(前)

![RK3588 EVB1オリジナルフィギュア — 4](/docs/rockchip-rk3588-evb1/assets/en-p015-figure-02.webp)

図1-4 EVB1機能インタフェース分布図(バック)

### 1.4 モジュール {#14-module}

RK3588 EVB1キットには、次のアイテムが含まれます。

- RK3588 EVB1

- 電源アダプタ、デフォルト仕様:100V AC〜240V AC、50Hzの入力。出力12V DC、3A

- ディスプレイ、仕様: MIPI; サイズ: 5.5 インチ/垂直スクリーン; 解像度: 1080 * 1920

- 1つの2.4G/5Gのデュアル バンドSMAの男性のコネクターのアンテナ

- IMX415の単眼カメラ モジュール

### 1.5 電源オン/オフ/スタンバイ {#15-power-on-and-off-and-standby}

EVB1 の電源、電源遮断およびスタンバイ方法は次の通り導入されます:

- 電源: DC 12V 電源を使用して、メイン電源スイッチをオンにします。 Android インターフェイスを入力するのを待ちます。デフォルトのファームウェアが正常に起動していることを意味します。

- 電源遮断: 電源ボタンを6秒間押したまま、システムをシャットダウンします。

- スタンバイ:電源ボタンを押し、システムが最初のレベルのスタンバイ状態に入ります。 USB OTG接続がない場合、他の操作(キー操作など)がない場合、ソフトウェアにはWake_Lockソースはありません。 3秒後には、最初のレベルのスタンバイから2番目のレベルのスタンバイ状態に切り替えます。 電源ボタンでスタンバイモードを起動できます。

### 1.6 ファームウェアのアップグレード {#16-firmware-upgrade}

#### 1.6.1 USB のドライバーの取付け {#161-usb-driver-installation}

EVB1ドライバがアップグレードされる前にドライバをインストールする必要があります。 以下は、Windowsシステム下にあるドライバのインストールプロセスについて説明します。 提供されたツールフォルダにあるDriverAssitant_v5.1.1を見つけて、DriverInstall.exeをクリックして次のインターフェイスをポップアップします。 「ドライバのインストール」をクリックし、ドライバーを正常にインストールするプロンプトを待ちます。 古いドライバがインストールされている場合は、「ドライバのアンインストール」をクリックし、ドライバを再インストールしてください。

![RK3588 EVB1オリジナルフィギュア — 5](/assets/localized/figures/en/4517bf2bb55ded10b633.webp)

図1-5. ドライバーの設置が成功

#### 1.6.2 ファームウェアのアップグレード方法 {#162-firmware-upgrade-method}

RK3588 EVB1ファームウェアをアップグレードする方法は2つあります。

- 積込み機のアップグレードモードを入力してください。システムが動力を与えられた前に、SARADC_IN1は低めに保たれ、システムは積込み機の状態に入ります。 具体的な手順は以下の通りです。

1. TYPE_Cポートをコンピュータに接続し、メインボードのV + / RECボタンを押し続けます。

2. EVB1は、12Vの運営会社です。 電源が切れた場合はリセットボタンを押して下さい。

3. プログラミングツールが「Loaderデバイスが見つかる」と表示した後、V+/RECボタンを解放します。 ツールの赤い長方形領域で、右クリックして「インポート設定」を選択し、ファームウェアパスを見つけて、設定ファイルを選択します。

4. プログラミングツールは、ローダー、パラメータ、Ubootなどのファイルを選択するに対応しています。

5. [実行] をクリックしてアップグレード状態を入力します。 ツールの右側は、ダウンロード進捗状況と検証ステータスを表示する進行状況表示バーです。

![RK3588 EVB1オリジナルフィギュア — 6](/assets/localized/figures/en/5299183841e28e860a94.webp)

![RK3588 EVB1オリジナルフィギュア — 7](/docs/rockchip-rk3588-evb1/assets/en-p017-figure-02.webp)

図1-6 積込み機プログラミングモードの入力の回路図

- MASKROMのアップグレードモードを入力してください:

システムが動力を与えられた前に、SARADC_IN0は低速でMASKROM状態に入ります。 具体的な手順は以下の通りです。

1. TYPE_Cポートをコンピュータに接続し、ボード上のMASKROMボタンを押し続けます。

2. EVB1は、12Vの運営会社です。 電源が切れた場合はリセットボタンを押して下さい。

3. プログラミングツールが「MASKROMデバイスが見つかった」と表示した後、MASKROMボタンを解放します。 ツールの赤い長方形領域で、右クリックして「インポート設定」を選択し、ファームウェアパスを見つけて、config.cfgファイルを選択します。

4. プログラミングツールは、Loader、パラメータ、Ubootなどのファイルを選択します。

5. [実行] をクリックしてアップグレード状態を入力します。 ツールの右側は、ダウンロード進捗状況と検証ステータスを表示する進行状況表示バーです。

![RK3588 EVB1オリジナルフィギュア - 8](/docs/rockchip-rk3588-evb1/assets/en-p018-figure-01.webp)

![RK3588 EVB1オリジナルフィギュア — 9](/docs/rockchip-rk3588-evb1/assets/en-p018-figure-02.webp)

図1-7 MASKROMプログラミングモードの入力の回路図

### 1.7 シリアルデバッグ {#17-serial-debugging}

#### 1.7.1シリアルポートツール {#171-serial-port-tool}

開発ボードのMINI USB Debugデバッグインターフェイスをコンピュータに接続し、PCエンドのデバイスマネージャで現在のポートCOM番号を取得します。

![RK3588 EVB1オリジナルフィギュア — 10](/docs/rockchip-rk3588-evb1/assets/en-p019-figure-01.webp)

図1-8 現在のポートCOM番号を取得する

シリアルポートツールを開き、「クイックコネクト」インターフェイスの下に、最初にシリアルポートを選択し、対応するシリアルポート番号を選択し、バウドレートを1.5Mに変更します(RK3588はデフォルトで1.5Mバウドレートをサポートしています)、およびシリアルでフロー制御を閉じます。 最後に、シリアルポートデバッグインターフェイスに「オープン」ボタンを押してください。

![RK3588 EVB1オリジナルフィギュア — 11](/docs/rockchip-rk3588-evb1/assets/en-p020-figure-01.webp)

![RK3588 EVB1オリジナルフィギュア — 12](/docs/rockchip-rk3588-evb1/assets/en-p020-figure-02.webp)

図1-9 シリアルポートツール構成インターフェイス

![RK3588 EVB1オリジナルフィギュア — 13](/docs/rockchip-rk3588-evb1/assets/en-p021-figure-01.webp)

図1-10 シリアルポートツールデバッグインターフェイス

#### 1.7.2 ADB Debug(デバブ) {#172-adb-debug}

1. ドライバーが正常にインストールされていることを確認し、PCは開発ボードの電源と同じ側にTYPE_Cポートに接続されています。

2. 開発板の電源をし、システムに進入して下さい;

3. PC側でadbツールを開きます。

4. 保存先のデバッグに「`adb shell`」を入力。

![RK3588 EVB1オリジナルフィギュア — 14](/docs/rockchip-rk3588-evb1/assets/en-p021-figure-02.webp)

図1-11 ADB 接続は正常

## 2 ハードウェア導入 {#2-hardware-introduction}

### 2.1 写真 {#21-the-pictures}

![RK3588 EVB1オリジナルフィギュア — 15](/docs/rockchip-rk3588-evb1/assets/en-p022-figure-01.webp)

図2-1 RK3588 EVB 1Picture

### 2.2 パワーブロック図 {#22-power-block-diagram}

![RK3588 EVB1オリジナルフィギュア — 16](/docs/rockchip-rk3588-evb1/assets/en-p023-figure-01.webp)

図2-2 RK3588 EVB1のブロック図

### 2.3 I2Cアドレス {#23-i2c-address}

開発ボードは、周辺機器の豊富なインターフェースを保有しています。 I2C 周辺機器をデバッグするユーザは I2C チャネルの多重化を伴います。 表2-1は、既存の開発ボードデバイスに対応するI2Cアドレスとレベル値を示します。 表2-1 I2Cチャネルに取付けられる周辺住所およびIOのレベルの価値の対応表

| I2Cチャンネル | デバイス | I2Cアドレス | パワードメイン |
| --- | --- | --- | --- |
| I2C0 | N/A | N/A | N/A |
| I2C1 | N/A | N/A | N/A |
| I2C2 | HYM8563TS (RTC) の | 普通 3xA3 | 1.8V |
| I2C2 | FUSB302B (TYPEC)の | 普通 3xD6 | 1.8V |
| I2C2 | RTD2166(VGA)の特長 | TBD | 1.8V |
| I2C3 | ミラー CSI0 | TBD | 1.8V |
| I2C4 | ミラー CSI1 | TBD | 1.8V |
| I2C5 | ミラピ DCPHY0/1 | TBD | 1.8V |
| I2C6 | タッチパネル | TBD | 3.3V |
| I2C7 | ES8388 (CODEC) の | TBD | 1.8V |
| HDMITX0_I2C | HDMI TX0の | TBD | 3.3V |
| HDMITX1_I2C | HDMI TX1の | TBD | 1.8V |
| HDMIRX_I2C | HDMIRX | TBD | 1.8V |

注意: 拡張ボードを使用する場合は、開発ボードのI2Cアドレスと競合しないことを確認してください。

### 2.4 延長コネクター情報 {#24-extension-connector-information}

実際の利用では、拡張ボードを作ることができます。 開発ボードコネクタのモデルは、U4600とU4700は、0.3mmピンと0.8mmスパッシングを備えた垂直ダブルロー80PINカードソケットです。 寸法は以下です。

![RK3588 EVB1オリジナルフィギュア — 17](/docs/rockchip-rk3588-evb1/assets/en-p024-figure-01.webp)

![RK3588 EVB1オリジナルフィギュア — 18](/docs/rockchip-rk3588-evb1/assets/en-p024-figure-02.webp)

![RK3588 EVB1オリジナルフィギュア — 19](/docs/rockchip-rk3588-evb1/assets/en-p025-figure-01.webp)

図2-3ピッチ0.8mm縦の二重列80 PIN PCBのパッケージ

### 2.5 参照図 {#25-reference-diagram}

EVB1に対応した参考図とPCB設計情報は以下の通りです。

- 参照図: RK_EVB1_RK3588_LP4XD200P232SD10H1_V11_20211213RZF.DSN;

- PCBの設計: RK_EVB1_RK3588_LP4XD200P232SD10H1_V11_20211213_final_lint.brd。

## 3モジュールの報告書 {#3-module-brief}

### 3.1 電源入力 {#31-power-input}

電源アダプタは、フロントエンドのバックコンバーター電源を通過した後、12V/3A電源を入力し、システム電源VCC5V0_SYSが取得され、システム電圧はPMICパワーマネジメントチップに提供され、異なる電圧はシステム使用のために出力されます。 力のアダプターの入力港、フロントエンドのバック・コンバーターおよびPMICの破片:

![RK3588 EVB1オリジナルフィギュア - 20](/docs/rockchip-rk3588-evb1/assets/en-p026-figure-01.webp)

![RK3588 EVB1オリジナルフィギュア — 21](/docs/rockchip-rk3588-evb1/assets/en-p026-figure-02.webp)

図3-1 DC12V入力、フロントエンドバックコンバータとPMICチップ

### 3.2 メモリ {#32-memory}

- eMMC:開発ボード上のストレージタイプはeMMC FLASHであり、デフォルト容量は32GBです。

- SPI フラッシュ:開発ボードは、SPI デバイスの場所を予約します。

- DDR:開発板DDRは4GB LPDDR4xの2部分を、8GBの総容量と採用します。

![RK3588 EVB1オリジナルフィギュア — 22](/docs/rockchip-rk3588-evb1/assets/en-p027-figure-01.webp)

図3-2 LPDDR4xとeMMCのロケーション

![RK3588 EVB1オリジナルフィギュア - 23](/docs/rockchip-rk3588-evb1/assets/en-p027-figure-02.webp)

図 3-3 SPI フラッシュの保存場所 EVB1 のキー位置 MASKROM プログラミング:

![RK3588 EVB1オリジナルフィギュア - 24](/docs/rockchip-rk3588-evb1/assets/en-p027-figure-03.webp)

図3-4 MASKROMプログラミングにEVB1のキー位置

### 3.3 RTC回路 {#33-rtc-circuit}

RTC回路は、開発ボードまたは独自のボタンバッテリー(デフォルトでは含まれていません)によって供給できるHYM8563TSチップを採用し、CR1220-3Vボタン電池を自分で購入する必要があります)、ボードが電源オフにしても正確な時間を提供し続けることができることを確認し、I2C信号を介してマスターと通信する必要があります。

![RK3588 EVB1オリジナルフィギュア — 25](/docs/rockchip-rk3588-evb1/assets/en-p028-figure-01.webp)

図3-5 RTC回路

### 3.4 主入力 {#34-key-input}

開発ボードは、RECOVERの検出ポートとしてSARADC_IN1を使用し、12ビット解像度をサポートし、V + /RECボタンを介してLOADERプログラミングモードを入力することができます。 また、ボードには、ハードウェアを介してマシンをリセットし、再起動するのに便利なRESETボタンもあります。 ほかにも、一般的にはいくつかのボタン:V +、V-、ESC、MENU、PWRON。 鍵の位置は次の通りです。

![RK3588 EVB1オリジナルフィギュア — 26](/docs/rockchip-rk3588-evb1/assets/en-p028-figure-02.webp)

図3-6 主位置

### 3.5 SATAの電力ソケット {#35-sata-power-socket}

開発ボード出力12V/5Vによって使用されるSATA装置電源ポートはそれぞれ。

![RK3588 EVB1オリジナルフィギュア - 27](/docs/rockchip-rk3588-evb1/assets/en-p029-figure-01.webp)

図3-7 スタタ出力 12V/5V 出力

### 3.6 PCIeのソケット {#36-pcie-socket}

開発ボードは、通信用の外部PCIeカードに接続できる標準PCIe3.0コネクタを使用しています。

- 作業モード:エンドポイント(EP)&ルートコンプレックス(RC)を終了します。

- リンクは4レーンのデータインタフェースをサポートしています。

- 100MHzクロックは、外部クロックチップPI6C557-05BLEによって提供されます。

![RK3588 EVB1オリジナルフィギュア — 28](/docs/rockchip-rk3588-evb1/assets/en-p029-figure-02.webp)

図 3-8 PCIex4ソケット

### 3.7 イーサネットポート {#37-ethernet-port}

開発板は2つのRJ45港を支えます、二重ギガビットのイーサネット接続機能を提供できます。 ギガビットのイーサネット MAC および PCIe2.0 はそれぞれ外的な PHY の破片と接続するのに使用されています。 PHYモデルはRTL8211F-CG/RTL8111HSです。 特性は次の通りです:

- IEEE802.3標準、サポート双方向通信および半二重操作、サポート十字の検出および自己適応と互換性がある。

- 10/100/1000Mのデータ転送速度を支えて下さい。

- インターフェイスは分離の変圧器および表示燈が付いているRJ45インターフェイスの組合せを採用します。

![RK3588 EVB1オリジナルフィギュア — 29](/docs/rockchip-rk3588-evb1/assets/en-p030-figure-01.webp)

図3-9ギガビットネットワークインターフェイス

### 3.8 SATAインターフェイス {#38-sata-interface}

開発ボードは、7P SATAポートを2個用意しています。

![RK3588 EVB1オリジナルフィギュア30](/docs/rockchip-rk3588-evb1/assets/en-p030-figure-02.webp)

図3-10 UARTデバッグインターフェイス

### 3.9 VGA出力 {#39-vga-output}

開発板は標準的なVGAインターフェイスのビデオ出力を支え、デフォルトでRTD2166の破片と貼られます。

![RK3588 EVB1オリジナルフィギュア - 31](/docs/rockchip-rk3588-evb1/assets/en-p031-figure-01.webp)

図3-11 VGAのビデオ出力インターフェイス

### 3.10 BT/WIFIインターフェイス {#310-btwifi-interface}

ボード上のWIFI+BTモジュールはAMPAK AP6275Pを採用し、特性は次のとおりです。

- 2x2WIFI (2.4G および 5G、802.11 a/b/g/n/ac)、BT5.0 機能および 2 つの外的な SMA インターフェイス アンテナを支えて下さい。

- BTデータではUART通信モードを採用しています。

- BT 音声はマスター I2S インターフェイスに接続されます。

- WIFIデータがPCIeのデータバスを採用しています。 RK3588 EVB1は、デフォルトで2つの2.4GHz / 5GHzデュアルモードアンテナが装備されています。

![RK3588 EVB1オリジナルフィギュア — 32](/docs/rockchip-rk3588-evb1/assets/en-p031-figure-02.webp)

図3-12 BT/WIFIのアンテナ インターフェイス

### 3.11 Debugインターフェイス {#311-debug-interface}

開発ボードは、TYPECとMINI USBデバッグインターフェースをサポートしています。

![RK3588 EVB1オリジナルフィギュア — 33](/docs/rockchip-rk3588-evb1/assets/en-p032-figure-01.webp)

図3-13 Debugインターフェイス

### 3.12 JTAGインターフェイス {#312-jtag-interface}

開発ボードは2xJTAGインタフェースを保有しており、下記の図の予約インターフェイスはARM JTAGです。 標準のJTAGソケットは、DIPスイッチで切り替えることができるARM/MCU JTAGをサポートしています。スイッチ1/2がオンになって3/4がオフになっていると、ARM JTAGをサポートし、スイッチ1/2がオフになったとき、そして3/4がオンになったときにMCU JTAGをサポートしています。

![RK3588 EVB1オリジナルフィギュア — 34](/docs/rockchip-rk3588-evb1/assets/en-p033-figure-01.webp)

図3-14 JTAGソケット

![RK3588 EVB1オリジナルフィギュア — 35](/docs/rockchip-rk3588-evb1/assets/en-p033-figure-02.webp)

図3-15 DIPスイッチ

### 3.13 MIPI D/CPHY の入力インターフェイス {#313-mipi-dcphy-input-interface}

MIPI D/CPHY の入力インターフェイスは 0.8mm のピッチが付いている縦 80pin ソケット (61082-081402LF のセクション 2.4 を、見ます)採用し、二重 MIPI D/CPHY インターフェイスの入力を支えます。 2方向4Lane DPHYモジュール入力または双方向3trio CPHYモジュール入力をサポートできます。 MIPI DPHY/CPHY は 4.5Gbps/Lane および 5.7Gbps/Trio までそれぞれ対応します。 この80pinソケットのためのソケットモデルは61083-081402LFです。 パッケージサイズ仕様は、第2.4章をご参照ください。 拡張ボードは必要に応じて作ることができます。

![RK3588 EVB1オリジナルフィギュア — 36](/docs/rockchip-rk3588-evb1/assets/en-p034-figure-01.webp)

図3-16 MIPI D/CPHY RX 入力インターフェイス MIPI D/CPHY_RXインターフェイス信号のシーケンスは次のとおりです。表3-1 MIPID/CPHY_RX信号の定義テーブル

| ピン | DPHY (単一) | DPHY (デュアル) | CPHY(単一) | CPHY (デュアル) | ピン |
| --- | --- | --- | --- | --- | --- |
| 1 | GND | GND | GND | GND | 2 |
| 3 | MIPI_DPHY0_RX_D0N | MIPI_DPHY1_RX_D0N | MIPI_CPHY0_RX_TRIO0_A | MIPI_CPHY1_RX_TRIO0_A | 4 |
| 5 | MIPI_DPHY0_RX_D0P | MIPI_DPHY1_RX_D0P | MIPI_CPHY0_RX_TRIO0_B | MIPI_CPHY1_RX_TRIO0_B | 6 |
| 7 | GND | GND | GND | GND | 8 |
| 9 | MIPI_DPHY0_RX_D1N | MIPI_DPHY1_RX_D1N | MIPI_CPHY0_RX_TRIO0_C | MIPI_CPHY1_RX_TRIO0_C | 10 |
| 11 | MIPI_DPHY0_RX_D1P | MIPI_DPHY1_RX_D1P | MIPI_CPHY0_RX_TRIO1_A | MIPI_CPHY1_RX_TRIO1_A | 12 |
| 13 | GND | GND | GND | GND | 14 |
| 15 | MIPI_DPHY0_RX_CLKN | MIPI_DPHY1_RX_CLKN | MIPI_CPHY0_RX_TRIO1_B | MIPI_CPHY1_RX_TRIO1_B | 16 |
| 17 | MIPI_DPHY0_RX_CLKP | MIPI_DPHY1_RX_CLKP | MIPI_CPHY0_RX_TRIO1_C | MIPI_CPHY1_RX_TRIO1_C | 18 |
| 19 | GND | GND | GND | GND | 20 |
| 21 | MIPI_DPHY0_RX_D2N | MIPI_DPHY1_RX_D2N | MIPI_CPHY0_RX_TRIO2_A | MIPI_CPHY1_RX_TRIO2_A | 22 |
| 23 | MIPI_DPHY0_RX_D2P | MIPI_DPHY1_RX_D2P | MIPI_CPHY0_RX_TRIO2_B | MIPI_CPHY1_RX_TRIO2_B | 24 |
| 25 | GND | GND | GND | GND | 26 |
| 27 | MIPI_DPHY0_RX_D3N | MIPI_DPHY1_RX_D3N | MIPI_CPHY0_RX_TRIO2_C | MIPI_CPHY1_RX_TRIO2_C | 28 |
| 29 | MIPI_DPHY0_RX_D3P | MIPI_DPHY1_RX_D3P | NO_USE | NO_USE | 30 |
| 31 | GND | GND | GND | GND | 32 |
| 33 | NC | NC | NC | NC | 34 |
| 35 | NC | NC | NC | NC | 36 |
| 37 | GND | GND | GND | GND | 38 |
| 39 | MIPI_CAM1_CLKOUT | MIPI_CAM2_CLKOUT | MIPI_CAM1_CLKOUT | MIPI_CAM2_CLKOUT | 40 |
| 41 | NC | NC | NC | NC | 42 |
| 43 | GND | GND | GND | GND | 44 |
| 45 | I2C5_SDA_M0_MIPI | I2C5_SDA_M0_MIPI | I2C5_SDA_M0_MIPI | I2C5_SDA_M0_MIPI | 46 |
| 47 | I2C5_SCL_M0_MIPI | I2C5_SCL_M0_MIPI | I2C5_SCL_M0_MIPI | I2C5_SCL_M0_MIPI | 48 |
| 49 | NC | NC | NC | NC | 50 |
| 51 | MIPI_DCPHY0_RX_PDN_H | MIPI_DCPHY1_RX_PDN_H | MIPI_DCPHY0_RX_PDN_H | MIPI_DCPHY1_RX_PDN_H | 52 |
| 53 | NC | NC | NC | NC | 54 |
| 55 | NC | NC | NC | NC | 56 |
| 57 | MIPI_DPHY_FSYNC | MIPI_DPHY_FSYNC | MIPI_DPHY_FSYNC | MIPI_DPHY_FSYNC | 58 |
| 59 | MIPI_DPHY_HSYNC | MIPI_DPHY_HSYNC | MIPI_DPHY_HSYNC | MIPI_DPHY_HSYNC | 60 |
| 61 | VCC_1V8_S3 | VCC_3V3_S3 | VCC_1V8_S3 | VCC_3V3_S3 | 62 |
| 63 | NC | NC | NC | NC | 64 |
| 65 | MIPI_DCPHY0_PWREN0_H | MIPI_DCPHY0_PWREN1_H | MIPI_DCPHY0_PWREN0_H | MIPI_DCPHY0_PWREN1_H | 66 |
| 67 | IRC_AIN | NC | IRC_AIN | NC | 68 |
| 69 | IRC_BIN | NC | IRC_BIN | NC | 70 |
| 71 | NC | NC | NC | NC | 72 |
| 73 | NC | NC | NC | NC | 74 |
| 75 | GND | GND | GND | GND | 76 |
| 77 | VCC5V0_SYS | GND | VCC5V0_SYS | GND | 78 |
| 79 | VCC5V0_SYS | VCC12V_DCIN | VCC5V0_SYS | VCC12V_DCIN | 80 |

### 3.14 MIPI DPHYの入力インターフェイス {#314-mipi-dphy-input-interface}

MIPI DPHY入力インターフェースは、0.8mm(61082-081402LFのピッチで縦80pinソケットを採用し、仕様については2.4節参照)。 2方向4Lane MIPI DPHYモジュール入力または4つの2Lane MIPI DPHY信号入力をサポートできます。 MIPI DPHYは、それぞれ2.5Gbps/Laneまで対応しています。 MIPI D/CPHY と共に、最大 6 つのモジュールの入力を形作ることができます。 この80pinソケットのためのソケットモデルは61083-081402LFです。 パッケージサイズ仕様は、第2.4章をご参照ください。

![RK3588 EVB1オリジナルフィギュア — 37](/docs/rockchip-rk3588-evb1/assets/en-p036-figure-01.webp)

図3-17 MIPI DPHYビデオ入力インターフェイス

表3-2 MIPI DPHY_RXの定義テーブル

| ピン | DPHY (単一) | DPHY (デュアル) | ピン |
| --- | --- | --- | --- |
| 1 | GND | GND | 2 |
| 3 | MIPI_CSI0_RX_D0N | MIPI_CSI1_RX_D0N | 4 |
| 5 | MIPI_CSI0_RX_D0P | MIPI_CSI1_RX_D0P | 6 |
| 7 | GND | GND | 8 |
| 9 | MIPI_CSI0_RX_D1N | MIPI_CSI1_RX_D1N | 10 |
| 11 | MIPI_CSI0_RX_D1P | MIPI_CSI1_RX_D1P | 12 |
| 13 | GND | GND | 14 |
| 15 | MIPI_CSI0_RX_CLK0N | MIPI_CSI1_RX_CLK0N | 16 |
| 17 | MIPI_CSI0_RX_CLK0P | MIPI_CSI1_RX_CLK0P | 18 |
| 19 | GND | GND | 20 |
| 21 | MIPI_CSI0_RX_D2N | MIPI_CSI1_RX_D2N | 22 |
| 23 | MIPI_CSI0_RX_D2P | MIPI_CSI1_RX_D2P | 24 |
| 25 | GND | GND | 26 |
| 27 | MIPI_CSI0_RX_D3N | MIPI_CSI1_RX_D3N | 28 |
| 29 | MIPI_CSI0_RX_D3P | MIPI_CSI1_RX_D3P | 30 |
| 31 | GND | GND | 32 |
| 33 | MIPI_CSI0_RX_CLK1N | MIPI_CSI1_RX_CLK1N | 34 |
| 35 | MIPI_CSI0_RX_CLK1P | MIPI_CSI1_RX_CLK1P | 36 |
| 37 | GND | GND | 38 |
| 39 | MIPI_CAM3_CLKOUT | MIPI_CAM4_CLKOUT | 40 |
| 41 | NC | NC | 42 |
| 43 | GND | GND | 44 |
| 45 | I2C3_SDA_M0_MIPI | I2C4_SDA_M3_MIPI | 46 |
| 47 | I2C3_SCL_M0_MIPI | I2C4_SCL_M3_MIPI | 48 |
| 49 | NC | NC | 50 |
| 51 | MIPI_CSI0_PDN0_H | MIPI_CSI1_PDN0_H | 52 |
| 53 | NC | NC | 54 |
| 55 | MIPI_CSI0_PDN1_H | MIPI_CSI1_PDN1_H | 56 |
| 57 | MIPI_DPHY_FSYNC | MIPI_DPHY_FSYNC | 58 |
| 59 | MIPI_DPHY_HSYNC | MIPI_DPHY_HSYNC | 60 |
| 61 | VCC_1V8_S3 | VCC_3V3_S3 | 62 |
| 63 | NC | NC | 64 |
| 65 | MIPICSI0_PWREN_H | MIPICSI1_PWREN_H | 66 |
| 67 | IRC_AIN | NC | 68 |
| 69 | IRC_BIN | NC | 70 |
| 71 | NC | NC | 72 |
| 73 | NC | NC | 74 |
| 75 | GND | GND | 76 |
| 77 | VCC5V0_SYS | GND | 78 |
| 79 | VCC5V0_SYS | VCC12V_DCIN | 80 |

### 3.15 TypeCインターフェイス {#315-typec-interface}

開発ボードは、完全なTYPECインターフェイスをサポートし、次の機能をサポートしています。

- このインターフェイスのTYPEC0_USB20_OTGはファームウェアをダウンロードするのに使用することができます

- サポートTYPEC機能

- DP1.4の出力を支えて下さい

![RK3588 EVB1オリジナルフィギュア — 38](/docs/rockchip-rk3588-evb1/assets/en-p038-figure-01.webp)

図3-18 TYPECインターフェイス

### 3.16 USB3.0インターフェイス {#316-usb30-interface}

開発ボードは、USB3.0 OTGインタフェースをサポートしています。インターフェイスは、開発者がUSB3.0 Uディスクやその他のUSB3.0デバイスにアクセスするのに便利です。

![RK3588 EVB1オリジナルフィギュア — 39](/docs/rockchip-rk3588-evb1/assets/en-p038-figure-02.webp)

図3-19 USB3.0 OTGインターフェイス

### 3.17 USB2.0のホスト インターフェイス {#317-usb20-host-interface}

開発ボードは、USB2.0の2つのチャネルをサポートしています。それは二重層USBデバイスに統合され、マウス、Uディスク、およびBluetoothなどのUSBデバイスの接続をサポートすることができます。

![RK3588 EVB1オリジナルフィギュア — 40](/docs/rockchip-rk3588-evb1/assets/en-p039-figure-01.webp)

図3-20 USB2.0ホストインターフェイス

### 3.18 HDMIの出力インターフェイス {#318-hdmi-output-interface}

開発板は2つのHDMI標準A出力インターフェイス、HDMI2.1までのおよび8K@60fpsのビデオ出力まで支えます。

![RK3588 EVB1オリジナルフィギュア — 41](/docs/rockchip-rk3588-evb1/assets/en-p039-figure-02.webp)

図3-21 HDMI TXインターフェイス

### 3.19 HDMIの入力インターフェイス {#319-hdmi-input-interface}

開発板はHDMI2.0のビデオ入力までの1つのHDMIの入力インターフェイスを、支えます。

![RK3588 EVB1オリジナルフィギュア — 42](/docs/rockchip-rk3588-evb1/assets/en-p040-figure-01.webp)

図3-22 HDMI RXインターフェイス

### 3.20 ファンの電源コネクタ {#320-fan-power-connector}

開発板はファン インターフェイスを、サポートします12V/5Vファンを予約し、調節可能な速度を支えます。 開発ボードは、デフォルトで12Vファンと装備しています。 左から右へ続くインターフェイスラインは、GND、12V、センサー、制御です。

![RK3588 EVB1オリジナルフィギュア — 43](/docs/rockchip-rk3588-evb1/assets/en-p040-figure-02.webp)

図3-23ファンの電源インターフェイス

### 3.21 センサー モジュールの拡張 {#321-sensor-module-expansion}

800W ピクセルまでのサポートが可能な IMX415 モジュールが開発ボードに搭載されています。

- 自動白いバランス、3D騒音低減、HDR をサポート

- RAW10/RAW12のデータ出力を支えて下さい;

- センサー モジュールの昼と夜モードを制御することができる統合されたIRCUTの切換え回路;

- 必要に応じてステレオビジョンアプリケーションに拡張できるモジュールに24pin MIPIインターフェースの1セットが予約されます。

![RK3588 EVB1オリジナルフィギュア - 44](/docs/rockchip-rk3588-evb1/assets/en-p041-figure-01.webp)

図3-24 IMX415モジュールボードIMX415モジュール拡張インターフェース信号シーケンスは次のとおりです。表3-3 IMX415モジュール拡張インターフェイス信号定義テーブル

| ピン | DPHY |
| --- | --- |
| 1 | GND |
| 2 | GND |
| 3 | NC |
| 4 | MIPI_DCPHY1_RX_RST_L |
| 5 | I2C5_SDA_M0_MIPI |
| 6 | I2C5_SCL_M0_MIPI |
| 7 | GND |
| 8 | GND |
| 9 | MIPI_DPHY1_RX_D0N |
| 10 | MIPI_DPHY1_RX_D0P |
| 11 | MIPI_DPHY1_RX_D1N |
| 12 | MIPI_DPHY1_RX_D1P |
| 13 | MIPI_DPHY1_RX_D2N |
| 14 | MIPI_DPHY1_RX_D2P |
| 15 | MIPI_DPHY1_RX_D3N |
| 16 | MIPI_DPHY1_RX_D3P |
| 17 | GND |
| 18 | MIPI_DPHY1_RX_CLKN |
| 19 | MIPI_DPHY1_RX_CLKP |
| 20 | GND |
| 21 | MIPI_CAM2_CLKOUT |
| 22 | VCC_3V3_O |
| 23 | VCC_3V3_D |
| 24 | VCC_3V3_A |

### 3.22 スピーカー インターフェイス {#322-speaker-interface}

開発ボードは2つのスピーカーポートを保有しています。

![RK3588 EVB1オリジナルフィギュア — 45](/docs/rockchip-rk3588-evb1/assets/en-p042-figure-01.webp)

図3-25 SPKソケット

## 4 注意事項 {#4-precautions}

RK3588 EVB1は実験室か工学環境のために、操作の前に次の注意事項を読んで下さい:

- 状況がなければ、画面インターフェイスと拡張ボードはホットスワップできます。

- 開発ボードをアンパックし、インストールする前に、開発ボードハードウェアに静電放電(ESD)の損傷を避けるために、必要な帯電防止対策を講じます。

- 開発板を握るときは、開発板の端を握り、開発板の露出した金属部分に触れないようにしてください。静電気によって引き起こされる開発板のコンポーネントへの損傷を避けるためです。

- 発熱源、電磁妨害源および放射線源、電磁波の敏感な装置(医療機器のような)、等からそれらを保つために乾燥した表面に開発板を置いて下さい。

## ソースの違いとオープンチェック {#source-differences-and-open-checks}

どちらのエディションもV1.2:中国語45ページと英語43を述べています。 中国語は中国語のソース図を使用しています。英語、ロシア語、ドイツ語は英語PDFの数字を使用します。 中国語のUIテキストは英語PDFのスクリーンショットの一部に含まれています。 PDFは変更されません。 テーブルは編集可能で、80ピンテーブルと24ピンテーブルの信号セルが比較され、ソース全体に合意しました。

- セクション1.3.1は、中国でデュアルRK806-2 PMICを仕様しています。英語は、RK806-1オプションを1つ提供しています。 中国語は2xHDMI TX、1xHDMI RX、MIPI TX、VGA、SATA、PCIe30x4、TYPECおよび2xRJ45を明示的にリストします。 物理的なEVB1に電力トポロジーを交換することはできません。
- 中国語 1.3.2 は、付属の IMX415 単眼の娘板を使用して写真/ビデオも追加的に説明しています。 2レーンまたは4レーンのDPHY入力を2レーンで指定します。英語の概要は2レーン、2レーンと3.14セクションの両方が4ランを言います。 中国語はCPHY 3lane/3Lane、英語3trioを呼ぶ;3.13セクション両方5.7Gbps/Trioを与えます。 これらの違いは、黙って再調整されていない明示的です。
- 縦のディスプレイ解像度は1920*1080で、中国語と1080*1920で英語です。 キットリストは、両方のアンテナを指定します。中国語 3.10 は 1 つと英語の 2 つで、どちらも 2 つの SMA コネクタを記述します。 実際のBOMとキットを確認します。
- 中国語 2.5 参照 `RK_EVB1_RK3588_LP4XD200P232SD10H1_V10_20210818RZF.DSN` および `RK_EVB1_RK3588_LP4XD200P232SD10H1_V10_20210817_final_lint.brd`; 英語は `RK_EVB1_RK3588_LP4XD200P232SD10H1_V11_20211213RZF.DSN` および `RK_EVB1_RK3588_LP4XD200P232SD10H1_V11_20211213_final_lint.brd` を参照します。 プレファス製品リビジョンはV10のままです。 異なるボードのリビジョンは、サイレントにマージされてはならない。
- 3.8:J8302の中国だけのアセンブリ指示はデフォルトで非populatedです;それを使用するためには、C8310-C8313に合い、C1820/C1821/C6800/C6801は/unpopulated去ります。 これは、一致するEVB1の回路図/BOMにのみ適用されます。, 統一されていないArmSoMの変更ではありません. 英語図3-10は、UARTデバッグインターフェイスを誤ってラベル付けします。中国語はSATAにラベルを付けます。
- I2C値 0xA3, 0xD6 が保持されます。 ソースは、7ビット/ 8ビットのエンコーディングを記述しません。ドライバで使用する前にチェックします。 TBDアドレスは発明されていません。 重複した PMIC 頭字語行が保持されます。 ソースはTPYECとVAGが異なるインタフェースを確立しません。
- ソースは、3.52の「800W」ピクセルを使用します。 ソース表記として保持され、静かにハードウェア検証済みのピクセル仕様に変換されません。 実際の IMX415 モジュールのドキュメントを確認してください。 機能クレームはメーカーステートメントであり、ここでテストが行われるわけではありません。


公正な参考:[Rockchip](https://www.rock-chips.com/)・[ArmSoM](https://docs.armsom.org/)

{% endraw %}
