---
title: 'RKNN2 V2.5.0 クイックスタート 2: ハードウェア接続と ADB チェック'
description: 'RKNN2 V2.5.0 クイックスタート 2: ハードウェア接続と ADB チェック · RKNN2 V2.5.0'
excerpt: 'RKNN2 V2.5.0 クイックスタート 2: ハードウェア接続と ADB チェック'
translation_key: rknn-v250-sdk-quickstart-hardware
slug: rknn-v250-sdk-quickstart-hardware
lang: ja
date: '2026-10-29'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RKNN
- ツールキット2
- RK3588
- RK3576
- V2.5.0
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

規模:RKNN2 V2.5.0プラットフォーム参照カバーRK3562、RK3566/3568/3576/3588シリーズおよびRV1126B。 同じ SoC を持つ ArmSoM ボードは、BSP、NPU ドライバーとランタイムのマッチングが必要です。Rockchip EVB パワー、USB またはファームウェアの前提を直接コピーしないでください。 ホストおよびドライバーの条件は次リストされています。 ArmSoM ハードウェア検証は行いません。

中国語と英語のV2.5.0ソースから適応し、セクション番号を保持します。 中国語は中国語の数字を使用しています。英語、ロシア語、ドイツ語は英語のソース図を使用します。 PDF ラップ、テーブルの継続、コードのインデントが復元されます。 出力例はArmSoMテストではありません。

[Rockchipソース](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

[RKNN2 V2.5.0 クイックスタート1:展開フロー、プラットフォーム、SDKリポジトリ](/ja/articles/rknn-v250-sdk-quickstart-deployment-flow/)

**RKNN2 V2.5.0 クイックスタート 2: ハードウェア接続と ADB チェック**

[RKNN2 V2.5.0 クイックスタート 3: Toolkit, Android/Linux Runtime and compilers](/ja/articles/rknn-v250-sdk-quickstart-environment/)

[RKNN2 V2.5.0 クイックスタート 4: MobileNet 変換と展開](/ja/articles/rknn-v250-sdk-quickstart-mobilenet/)

[RKNN2 V2.5.0 クイックスタート 5:YOLOv5 検出と精度評価](/ja/articles/rknn-v250-sdk-quickstart-yolov5/)

[RKNN2 V2.5.0 クイックスタート 6: Docker, スタートアップの問題と参照](/ja/articles/rknn-v250-sdk-quickstart-docker-faq/)

{% raw %}

## 2. . ハードウェア接続とチェック {#2-hardware-connection-and-checks}

この章では、最初の実行に必要なハードウェア接続とデバイス可視性チェックのみがカバーされます。

### 2.1 ハードウェアチェックリスト {#21-hardware-checklist}

このドキュメントでプログラムを実行するには、次のハードウェアが必要です。

| ハードウェア | 数量: | 説明 |
| --- | --- | --- |
| コンピュータ | 1 | 投稿ナビゲーション |
| 開発ボード | 1 | RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B |
| データ ケーブル | 1 | 種類は開発ボードに依存し、セクション2.2を参照してください。 |
| パワーアダプター | 1 | 仕様は開発ボードに依存し、セクション2.2を参照してください。 |

注: 開発ボードのデータケーブルインターフェースの異なる生産バッチ、タイプ、位置が変更される場合があります。 通常、その上で印刷された単語OTGのインターフェイスはデータ ケーブル インターフェイスです。

### 2.2 開発ボードと接続ツールの紹介 {#22-introduction-to-the-development-board-and-connection-tools}

・・・ 開発ボード**

RK3562の開発板:

![英語版のソースコード・PDF 8](/assets/images/rknn-v250/sdkquick/en/p008-figure-01.webp)

*英語のソース図・PDF 8*

図2-1 RK3562開発ボード

RK3566の開発板:

![英語版のソースコード・PDF 9](/assets/images/rknn-v250/sdkquick/en/p009-figure-01.webp)

*英語のソース図・PDF 9*

図2-2 RK3566開発ボード

RK3568の開発板:

![英語版のソースコード・PDF 9](/assets/images/rknn-v250/sdkquick/en/p009-figure-02.webp)

*英語のソース図・PDF 9*

図2-3 RK3568開発ボード

RK3588の開発板:

![英語版のソースコード・PDF 9](/assets/images/rknn-v250/sdkquick/en/p009-figure-03.webp)

*英語のソース図・PDF 9*

図2-4 RK3588開発ボード

RK3576の開発板:

![英語版のソースコード・PDF 10](/assets/images/rknn-v250/sdkquick/en/p010-figure-01.webp)

*英語のソース図・PDF 10*

図2-5 RK3576開発ボード

RV1126Bの開発板:

![英語版のソースコード・PDF 10](/assets/images/rknn-v250/sdkquick/en/p010-figure-02.webp)

*英語のソース図・PDF 10*

図2-6 RV1126B開発ボード

RV1126Bの開発板(側面図):

![英語版のソースコード・PDF 10](/assets/images/rknn-v250/sdkquick/en/p010-figure-03.webp)

*英語のソース図・PDF 10*

図2-7 RV1126B開発ボード(サイドビュー)

2 . データケーブル**

USB-Aのデータ ケーブル(RK3562/RK3568の開発板のため):

![英語版のソースコード・PDF 11](/assets/images/rknn-v250/sdkquick/en/p011-figure-01.webp)

*英語のソース図・PDF 11*

図2-8 USB-Aデータケーブル(RK3562/RK3568開発ボード用)

マイクロUSBデータケーブル(RK3566開発ボード用):

![英語版のソースコード・PDF 11](/assets/images/rknn-v250/sdkquick/en/p011-figure-02.webp)

*英語のソース図・PDF 11*

図2-9 マイクロUSBデータケーブル(RK3566開発ボード用)

USB-Cデータケーブル(RK3576/RK3588開発ボード用)

![英語版のソースコード・PDF 11](/assets/images/rknn-v250/sdkquick/en/p011-figure-03.webp)

*英語のソース図・PDF 11*

図2-10 USB-Cデータケーブル(RK3576/RK3588開発ボード用)

3。 電源アダプタ**

12V-2A出力付き電源アダプタ(RK3562/RK3566/RK3568開発ボード用)

![英語版のソースコード・PDF 12](/assets/images/rknn-v250/sdkquick/en/p012-figure-01.webp)

*英語のソース図・PDF 12*

図2-11 12V-2A出力付きパワーアダプター(RK3562/RK3566/RK3568開発ボード用)

12V-3A出力付き電源アダプタ(RK3576/RK3588開発ボード用)

![英語版のソースコード・PDF 12](/assets/images/rknn-v250/sdkquick/en/p012-figure-02.webp)

*英語のソース図・PDF 12*

図2-12 12V-3A出力付き電源アダプタ(RK3576/RK3588開発ボード用)

### 2.3 開発ボードを接続 {#23-connect-the-development-board}

RK3568をコンピュータに開発ボードを接続する方法を説明する例として挙げます。

1. Ubuntu 18.04 / Ubuntu 20.04 / Ubuntu 22.04オペレーティングシステムでコンピュータを用意します。

2. 映像のパワーインターフェイスの場所を見つけ、開発板力のアダプターを接続して下さい。

3. 開発ボードとコンピュータを接続するためにデータケーブルを使用します。(開発ボードのデータケーブルインターフェイスの種類と場所が変更される可能性があるため注意してください。 通常、ONG が印刷した単語のインターフェイスはデータ ケーブル インターフェイスです。)

4. 電源スイッチをオンにして開発ボードシステムが起動するまで待ちます。

5. 開発ボードがコンピュータに接続されているか確認してください

コンピュータのターミナル ウィンドウ (コマンド ライン インターフェイス) で、次のコマンドを実行します。

```text
# If adb has not been installed, please install it first using 'sudo apt install adb'
adb devices
```

成功した接続の出力情報は、13af7b28115662cdがRK3568のデバイスIDである(例値;実際の値は、お使いのマシンによって異なります)次のとおりです。 デバイスが表示されていない場合は、6.1 adbデバイスを参照してトラブルシューティングのデバイスを表示しないでください。

```text
List of devices attached
13af7b28115662cd device
```

### 2.4 デバイス接続状況をチェック {#24-check-device-connection-status}

インストールとモデル変換を継続する前に、以下のチェックパスの少なくともすべてを確認してください。

| チェック項目 | コマンド | パス基準 |
| --- | --- | --- |
| ADB ツールが利用可能 | adbバージョン | adbバージョン情報は通常表示されます。 |
| ボードデバイス可視 | adb デバイス | デバイスの状態でデバイスリストに開発ボードが表示される |

上記すべてのチェックパスを済ませた後、ホスト側とボードサイドの環境準備を続けてください。

{% endraw %}
