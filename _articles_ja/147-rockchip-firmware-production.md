---
title: Rockchip生産ファームウェアの書き込み:USB、SD、プログラマーおよびトラブルシューティング
description: Rockchip生産ファームウェアの書き込み:USB、SD、プログラマー、トラブルシューティング — V1.2.3
excerpt: Rockchip生産ファームウェアの書き込み:USB、SD、プログラマーおよびトラブルシューティング
translation_key: 147-rockchip-firmware-production
slug: 147-rockchip-firmware-production
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: production
products: []
tags:
- ArmSoM
- Rockchip
- 工場ツール
- ファームウェア
- 製造工程
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip生産ファームウェアの書き込み:USB、SD、プログラマーおよびトラブルシューティング

中国語と英語のソースはV1.2.3です。 製造方法、工具段取り、トラブルシューティングはすべて保持されます。 ソーススコープ: RK3326/RK3399/RK3368/RK3288 Linux 4.4/4.19; RK3328は、Linux 3.10 をリストします。 ArmSoMプラットフォーム参照のみ: ボード、SDK/BSP、ローダー、ツールバージョン、ストレージデバイスを確認します。 書き込み、消去、パワーサイクル動作、ハードウェアテストは行いません。

> 既存のデータを上書きするFlashのアップグレードメディアや消去を作成、書き込み。 ターゲット、ローダー、イメージ、電源をバックアップし検証します。生産機器に直接例を実行しないでください。

中国語は中国語の数字を使用しています。EN/RU/DEは対応する英語の数字を使用します。 中国語 IDB 障害セクションには 2 つの画像が作成され、英語に 1 つにまとめられます。各ソースのレイアウトは保持されます。 スクリーンショットコマンドは、コピー可能なソース例として記述されます。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipツール](https://github.com/rockchip-linux/rkdeveloptool)

## 1. . 生産の書き込み方法 {#1-production-flashing-methods}

### 1.1 USB のアップグレード {#11-usb-upgrade}

1. update.imgアップグレードファームウェアを作成します。
2. FactoryTool でバッチでフラッシュデバイス。

### 1.2 SDのアップグレード {#12-sd-upgrade}

1. update.img を作成します。
2. SD_Firmware_ToolでファームウェアアップグレードSDカードを作成します。
3. ファームウェアをフラッシュするカードとサイクルパワーをインサートします。

### 1.3プログラマーのアップグレード {#13-programmer-upgrade}

1. update.img を作成します。
2. SpiImageToolを使用してプログラマーファイルを作成する。
3. ストレージチップをプログラマに接続し、それをフラッシュします。

## 2. . ツールの使用 {#2-tool-usage}

### 2.1 FactoryToolバッチ書き込み {#21-factorytool-batch-flashing}

![英語版ツールスクリーンショット](/docs/rockchip-firmware-production/assets/en-p004-figure-01.webp)

*英語のツールスクリーンショット*

使用法:
1. ファームウェアのファームウェアをクリックし、アップグレードを選択します。
2. デモを任意にチェックして、デモ画像を選択します。画像作成のために、以下のOemToolを参照してください。
3. クリック 開始 アップグレードデバイスを自動的に検出します。
4. デバイスを接続し、検出されたときに自動的に書き込みが始まります。

### 2.2 OemTool:デモ画像作成 {#22-oemtool-demo-image-creation}

![英語版ツールスクリーンショット](/assets/localized/figures/en/eb6f90a9ee6f0790ed28.webp)

*英語のツールスクリーンショット*

デモ画像作成手順:

1. [選択] をクリックし、デモディレクトリを選択します。

2. Fat32 をチェックしてください。現在、Fat32 の画像のみがサポートされています。

3. ディスクサイズをユーザのパーティション容量よりも大きい設定、100Mに整列。

4. スタートをクリック; 成功後, OemImage.img ツールディレクトリに表示されます.

### 2.3 SD_Firmware_Tool:SDのアップグレード カード {#23-sd_firmware_tool-sd-upgrade-cards}

![英語版ツールスクリーンショット](/docs/rockchip-firmware-production/assets/en-p006-figure-01.webp)

*英語のツールスクリーンショット*

SDのアップグレード カード作成:

1. 対象のSDカードまたはUSBドライブをドロップダウンから選択します。

2. ファームウェアのアップグレードを確認してください。

3. ファームウェアを選択し、update.imgを選択します。

4. 作成をクリックします。

### 2.4 SpiImageTool:プログラマーイメージ {#24-spiimagetool-programmer-images}

![英語版ツールスクリーンショット](/assets/localized/figures/en/983578382c2aab2e5af9.webp)

*英語のツールスクリーンショット*

プログラマーイメージの作成:

1. ファームウェアを選択し、update.imgを選択します。

2. Emmc ストレージについては、保存データエリアを確認してください。

3. ブランクを 0 に Emmc または 0xFF に nandflash で指定します。

4. ファイルの生成をクリックします。 成功すると、boot0.binとdata.binはツールディレクトリに表示されます。 Emmc は data.bin だけを使用し、nandflash は boot0.bin と data.bin の両方を要求します。

## 3. . アップグレードファームウェアを作成する {#3-create-upgrade-firmware}

### 3.1 ステップ {#31-steps}

1. Android のソースディレクトリで、mkimage.sh をota 引数で実行して system.img、boot.img、recovery.img などのファイルを生成する。 それらをロックデ/イメージにコピーします。

2. AndroidTool/rockdev では、mkupdate.bat を実行して update.img を生成します。 Ubuntu では mkupdate.sh を実行します。 スクリーンショットはmkupdate.batを示しています:

![英語版ツールスクリーンショット](/docs/rockchip-firmware-production/assets/en-p007-figure-01.webp)

*英語のツールスクリーンショット*

```bat
Afptool -pack ./ Image\update.img
RKImageMaker.exe -RK31 RK3188Loader(L)_V2.10.bin Image\update.img update.img -os_type:androidos
```

-RK31に特に注意を払って下さい:それは装置に一致しなければなりません。 未知の場合は、AndroidToolを開き、高度な機能を入力し、プラットフォームのローダーファイルを選択してダウンロードをクリックします。

![英語版ツールスクリーンショット](/docs/rockchip-firmware-production/assets/en-p007-figure-02.webp)

*英語のツールスクリーンショット*

チップの読み込み情報をクリックします。 右側に情報が表示されます。画像チップフラグは必須パラメータです。

![英語版ツールスクリーンショット](/docs/rockchip-firmware-production/assets/en-p007-figure-03.webp)

*英語のツールスクリーンショット*

## 4. . プログラマー構成 {#4-programmer-configuration}

### 4.1 EMMCプログラミングデータ {#41-emmc-programming-data}

EMMCは、USER、BOOT1、BOOT2領域を持っています。 SpiImageToolで生成されたdata.binを使用して、USERのみプログラミングが必要です。

### 4.2 EMMC EXT_CSDの設定 {#42-emmc-ext_csd-settings}

デフォルト値をすべて使用し、設定は必要ありません。

```text
EXT_CSD[167] = 0x1f（默认值）

EXT_CSD[162] = 0x0 (默认值)

EXT_CSD[177] = 0x0 (默认值)

EXT_CSD[178] = 0x0 (默认值)

EXT_CSD[179] = 0x0 (默认值)
```

## 5. .. 一般的なアップグレードの問題 {#5-common-upgrade-problems}

### 5.1 ダウンロード ブートの失敗: ケース 1 {#51-download-boot-failure-case-1}

![英語版ツールスクリーンショット](/docs/rockchip-firmware-production/assets/en-p008-figure-01.webp)

*英語のツールスクリーンショット*

ログメッセージ:

![英語版ツールスクリーンショット](/docs/rockchip-firmware-production/assets/en-p009-figure-01.webp)

*英語のツールスクリーンショット*

考えられる原因:

1. USB 信号をかかわって下さい: USB ライン コンデンサー/抵抗器の価値および USB 力を確認してください。

2. コントローラーまたは電源供給の問題のポアはんだジョイント。

### 5.2 ダウンロード ブートの失敗: ケース 2 {#52-download-boot-failure-case-2}

![英語版ツールスクリーンショット](/docs/rockchip-firmware-production/assets/en-p009-figure-02.webp)

*英語のツールスクリーンショット*

原因: DDR コンポーネントまたはルーティング。

### 5.3 IDBの失敗を準備する {#53-prepare-idb-failure}

![英語版ツールスクリーンショット](/docs/rockchip-firmware-production/assets/en-p009-figure-03.webp)

*英語のツールスクリーンショット*

原因: 悪いフラッシュはんだの接合箇所か支えがない破片をはめます。

### 5.4 IDBの失敗をダウンロード {#54-download-idb-failure}

![英語版ツールスクリーンショット](/docs/rockchip-firmware-production/assets/en-p010-figure-01.webp)

*英語のツールスクリーンショット*

考えられる原因:

1. USB通信の問題: パワーサイクルと再試行; 電源付きUSBハブを使用してください。

2. DDR 安定性の問題: DDR テストツールで安定性テストを実行します。

### 5.5 ファームウェアのダウンロードの失敗 {#55-firmware-download-failure}

![英語版ツールスクリーンショット](/docs/rockchip-firmware-production/assets/en-p010-figure-02.webp)

*英語のツールスクリーンショット*

考えられる原因:

1. USB通信の問題: パワーサイクルと再試行; 電源付きUSBハブを使用してください。

2. Flashの問題: AndroidToolとretryでフラッシュを消去します。

{% endraw %}
