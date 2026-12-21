---
title: 'RV1103/RV1106 RKNN クイックスタート 2: ハードウェア接続とデバイスチェック'
description: RV1103/RV1106 RKNN クイックスタート 2:ハードウェア接続とデバイスチェック・RKNN2 V2.5.0
excerpt: 'RV1103/RV1106 RKNN クイックスタート 2: ハードウェア接続とデバイスチェック'
translation_key: rknn-v250-rv1106-hardware
slug: rknn-v250-rv1106-hardware
lang: ja
date: '2026-10-29'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RKNN
- ツールキット2
- RV1103
- RV1106
- 最小限のランタイム
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RKNN2 V2.5.0 RV1103/RV1103B/RV1106/RV1106Bのクイックスタートのためのプラットホームの参照、一致板SDK、RKNPU2のドライバーおよびlibrknnmrt.soを使用して。 対応するArmSoMボードが確認されていません。 ソースLinux 5.10.160ログと推論出力は、ArmSoMのハードウェアテストではなく、例です。 実際のボードBSPに対して、電源、接続、ドライバーを確認します。

出典: 現地の中国と英語V2.5.0 PDF 中国語は中国語のテキストと数字を使用しています。英語、ロシア語、ドイツ語は英語のソースを使用します。 技術的な章、コマンド、テーブルはすべて保持されます。PDF行ラップとディレクトリツリーのインデントは復元されます。 サンプルログの古いドライバは推奨バージョンではありません。 下記のソースの推奨事項を参照してください。 未導入のダウンロードと、実際のSDKに対するピップのインストールをチェックします。

[Rockchipソース](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

[RV1103/RV1106 RKNN クイックスタート1:展開フロー、プラットフォーム、リポジトリ](/ja/articles/rknn-v250-rv1106-deployment-flow/)

**RV1103/RV1106 RKNN クイックスタート 2:ハードウェア接続とデバイスチェック**

[RV1103/RV1106 RKNN クイックスタート 3:ホスト環境とミニランタイム](/ja/articles/rknn-v250-rv1106-host-runtime/)

[RV1103/RV1106 RKNN クイックスタート 4:YOLOv5変換、Python、C 展開](/ja/articles/rknn-v250-rv1106-yolov5/)

[RV1103/RV1106 RKNN クイックスタート 5: Docker, 初回実行の問題と参照](/ja/articles/rknn-v250-rv1106-docker-faq/)

{% raw %}

## 2. . ハードウェア接続とチェック {#2-hardware-connection-and-check}

この章では、最初の実行に必要なハードウェア接続とデバイス可視性チェックのみがカバーされます。 ADBを通じてコンピュータから開発ボードが認識できるか確認した後、環境インストールとモデル変換を継続します。

### 2.1 ハードウェアチェックリスト {#21-hardware-checklist}

ガイドの例を実行するには、次のハードウェアが必要です。

| ハードウェア | 数量: |
| --- | --- |
| Ubuntu コンピューター | 1 |
| RV1103/RV1103B/RV1106/RV1106Bの開発板 | 1 |
| マイクロUSBのデータ ケーブル | 1 |
| 12V-2Aの電源アダプタ | 1 |

### 2.2 開発ボードと接続ツールの紹介 {#22-introduction-to-development-board-and-connection-tools}

RV1103開発ボード

![英語版のソースコード・PDF 10](/assets/images/rknn-v250/rv1106/en/p010-figure-01.webp)

*英語のソース図・PDF 10*

図2-1 RV1103開発ボード

RV1103B開発ボード

![英語版のソースコード・PDF 10](/assets/images/rknn-v250/rv1106/en/p010-figure-02.webp)

*英語のソース図・PDF 10*

図2-2 RV1103B開発ボード

RV1106開発ボード

![英語版のソースコード・PDF 11](/assets/images/rknn-v250/rv1106/en/p011-figure-01.webp)

*英語のソース図・PDF 11*

図2-3 RV1106開発ボード

マイクロ USB のデータ ケーブル

![英語版のソースコード・PDF 11](/assets/images/rknn-v250/rv1106/en/p011-figure-02.webp)

*英語のソース図・PDF 11*

図2-4 マイクロUSBデータケーブル

電源アダプタ

![英語版のソースコード・PDF 12](/assets/images/rknn-v250/rv1106/en/p012-figure-01.webp)

*英語のソース図・PDF 12*

図2-5 12V-2A出力付き電源アダプタ

### 2.3 開発ボードを接続 {#23-connect-the-development-board}

次の手順では、開発ボードをコンピュータに接続する方法を説明するために、RV1106 を使用します。

1. Ubuntu 18.04 / Ubuntu 20.04 / Ubuntu 22.04を実行しているコンピュータを用意します。

2. 開発ボードに電源コネクタを取り付け、電源アダプタを接続します。

3. 開発ボードをコンピュータに接続するためにデータケーブルを使用します。 量産バッチの違いにより、データケーブルコネクタの機種や位置が異なる場合があります。 一般的に、基板上のOTGマークされたコネクタは、データケーブルコネクタです。

4. 電源スイッチをオンにして開発ボードシステムが起動するのを待ちます。

![英語版のソースコード・PDF 13](/assets/images/rknn-v250/rv1106/en/p013-figure-01.webp)

*英語のソース図・PDF 13*

図2-6 RV1106開発ボード

### 2.4 デバイス接続状況をチェック {#24-check-the-device-connection-status}

コンピューター端末で次のコマンドを実行します。

```text
# Install adb if it is not already installed
sudo apt install adb

# Query ADB devices
adb devices
```

接続が成功すると、出力は以下のようなものになります。 421ca310c9b9242bは、この例のRV1106デバイスIDです。実際のデバイスIDは、ボードによって異なります。

```text
List of devices attached
421ca310c9b9242b device
```

インストールとモデル変換を継続する前に、以下のチェックを少なくとも確認してください。

| チェック項目 | コマンド | 期待される結果 |
| --- | --- | --- |
| ADB は利用できます | adbバージョン | ADB版の情報は正しく表示されています |
| 開発ボードは可視 | adb デバイス | ボードはステータスデバイスでリストに表示されます |

adb デバイスでデバイスが表示されない場合は、6.1 デバイスを認識できません。

{% endraw %}
