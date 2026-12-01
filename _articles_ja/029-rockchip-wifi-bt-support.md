---
title: 'Rockchip Linux Wi-Fi および Bluetooth: 完全なチップおよびモジュールのサポート リスト'
description: 完全に編集可能なコンポーネント テーブル、オリジナルのステータス定義、ArmSoM ハードウェア選択に関する技術ノート。ボードレベルの検証が必要です。
translation_key: 029-rockchip-wifi-bt-support
slug: 029-rockchip-wifi-bt-support
lang: ja
date: '2026-10-15'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products:
- Sige7
- CM5
tags:
- Rockchip
- AVL
- Wi-Fi-BT
- ハードウェア
keywords: 'Rockchip Linux Wi-Fi および Bluetooth: 完全なチップおよびモジュールのサポート リスト、ArmSoM、BSP'
excerpt: 完全に編集可能なコンポーネント テーブル、オリジナルのステータス定義、ArmSoM ハードウェア選択に関する技術ノート。ボードレベルの検証が必要です。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip Linux Wi-Fi および Bluetooth: 完全なチップおよびモジュールのサポート リスト

<style>.article-content{overflow-wrap:anywhere}.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:20px 0}.article-content table{font-size:13px}.article-content th,.article-content td{white-space:nowrap}.article-content mark{background:#fff2a8;color:inherit}</style>

これは、ArmSoMプロジェクト用のプラットフォームレベルのコンポーネント選択リファレンスで、すべてのArmSoMボードで検証された交換可能な部品のリストではありません。 Sige7(RK3588)とCM5(RK3576)は、SOCの正確な列、回路図、ポップステッドBOM、パッケージ、パワーレール、ボードリビジョンを参照してください。 ボードレベルの信号の完全性および生産検証は必要とされます。 ソースは、ユニバーサルSDK/BSPまたはカーネルバージョンを指定しません。リリースされたBSP、ブートファームウェア、ドライバにマッチし、パート固有のノートをクリアします。 本記事ではハードウェアテストが行なわれず、ソースの状態や例はArmSoM測定ではありません。

Sige7 の公式説明は AP6275P をリストします。Sige7 のこのリストのすべてのモジュールを検証しません。SDIO/PCIe/USB、BT UART/PCM、ファームウェア、ドライバ、アンテナ設計、および厳密な BSP に一致して下さい。 SS、ST および DS は証拠の異なったレベルです。

出典: `Rockchip_Support_List_Linux_WiFi_BT_Ver2.0_20250619.pdf`、V2.0。

中国語と英語のフォルダーで提供されるファイルはバイトが同一で、主に英語です。 3 つのエディションはすべて同じオリジナルの図を使用しています。個別の中国語の図はありません。表紙・法文・改訂履歴は省略しております。技術的な脚注は保持されます。

[ArmSoM Sige7](https://docs.armsom.org/armsom-sige7)・[ArmSoM CM5](https://docs.armsom.org/armsom-cm5)・[編集ノート](/docs/rockchip-avl-wifi-bt/EDITORIAL-NOTES.md)

## 1. . このリストを読む方法 {#1-how-to-read-this-list}

ステータス シンボルは、ボードの自動承認ではなく、ソース検証の範囲を表します。空のセルは空のままです。それらをサポートとして解釈しないでください。部品番号、接尾辞、数量、プラットフォームのステータスは保持されます。 EOL は製品寿命の終了を意味します。 AUTO と IT は、新たに認定された資格ではなく、ソース ラベルとして保持されます。

- 他の AP/Realtek モデルについては、Wi-Fi/BT 開発ドキュメントの移植セクションを参照してください。

- 他のメーカーのチップまたはモジュールの場合は、ドライバーの移植に関するサポートについてメーカーにお問い合わせください。 Wi-Fi/BT 開発ドキュメントにも移植について説明されています。

- 開発ガイドとサポート リストは https://redmine.rock-chips.com/documents/52 から入手できます。

- BT は Bluetooth を意味します。 ac は Wi-Fi 5 を示し、ax は Wi-Fi 6 を示します。

- 状態は、RK プラットフォームの検証ステータスまたはサポート モードを示します。SS = SDK サポート。 ST = サンプルテスト済み。 DS = データシートのサポート。 DS は、プラットフォームの詳細な検証を主張するものではありません。

- アンテナとは Wi-Fi アンテナを指します。一部のモジュールは別個の単一 BT アンテナを使用します。Wi-Fi は 2T2R ですが、Bluetooth は独立して 1T1R である場合があります。選択およびハードウェア設計時にこれを考慮してください。

## 完全な互換性テーブル {#complete-compatibility-tables}

テーブルはトレーサビリティのためにソース ページごとに区切られており、短縮されません。水平にスクロールして、すべての SoC 列を表示します。重複するソース エントリは、競合する重複も含めて保持されます。

### ソースページ 1 {#source-page-1}

| ベンダー | Wi-Fiチップ/モジュール | Wi-Fiインターフェース | Wi-Fiの生成 | IEEE 802.11規格 | 最大データレート | 低消費電力MCU | 2.4GHzバンド | 5.0GHzバンド | 6.0GHzバンド | アンテナ | BT規格 | BTインターフェース | 州 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rockchip | RK960 | SDIO | Wi-Fi4 | 802.11b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.3 | UART/PCM | SS |  |
| Rockchip | RK962 | SDIO | Wi-Fi4 | 802.11b/g/n | 72Mbps | √ | √ | × | × | 1T1R | 5.3 | UART/PCM | SS |  |
| Rockchip | RK915 | SDIO | Wi-Fi4 | 802.11b/g/n | 65Mbps |  | √ | × | × | 1T1R | × | × | SS |  |
| シナプティクス (IC) | SYN43756E | SDIO/PCIe | Wi-Fi 6E | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | √ | 2T2R | 5.4 | UART/PCM | DS |  |
| シナプティクス (IC) | SYN43711 | SDIO/PCIe | Wi-Fi 6E | 802.11a/b/g/n/ac/ax | 600Mbps |  | √ | √ | √ | 1T1R | 5.4 | UART/PCM | DS |  |
| シナプティクス (IC) | SYN43752 | SDIO/PCIe | Wi-Fi6 | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | 5.4 | UART/PCM | DS |  |
| シナプティクス (IC) | SYN43598 | SDIO/PCIe | Wi-Fi5 | 802.11 a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.2 | UART/PCM | DS |  |
| シナプティクス (IC) | SYN43456 | SDIO | Wi-Fi5 | 802.11 a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | DS |  |
| シナプティクス (IC) | SYN43436 | SDIO | Wi-Fi4 | 802.11b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.4 | UART/PCM | DS |  |
| シナプティクス (IC) | BCM430132 | SDIO | Wi-Fi4 | 802.11a/b/g/n | 72Mbps |  | √ | √ | × | 1T1R | 5.4 | UART/PCM | DS |  |
| リアルテック (IC) | RTL8852C | PCIe/USB | Wi-Fi 6E | 802.11 a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | √ | 2T2R | 5.3 | UART/USB/PCM | DS |  |
| リアルテック (IC) | RTL8852B | SDIO/PCIe/USB | Wi-Fi6 | 802.11 a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | 5.2 | UART/USB/PCM | DS |  |
| リアルテック (IC) | RTL8832BU | USB | Wi-Fi6 | 802.11 a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | × | × | DS |  |
| リアルテック (IC) | RTL8851B | SDIO/PCIe/USB | Wi-Fi6 | 802.11 a/b/g/n/ac/ax | 600Mbps |  | √ | √ | × | 1T1R | 5.3 | UART/USB/PCM | DS |  |
| リアルテック (IC) | RTL8822C | SDIO/PCIe/USB | Wi-Fi5 | 802.11 a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5 | UART/USB/PCM | SS |  |
| リアルテック (IC) | RTL8822E | SDIO/USB | Wi-Fi5 | 802.11 a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.3 | UART/PCM | SS |  |
| リアルテック (IC) | RTL8821C | SDIO/PCIe/USB | Wi-Fi5 | 802.11 a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 4.2 | UART/USB/PCM | DS |  |
| リアルテック (IC) | RTL8812CU | USB | Wi-Fi5 | 802.11 a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | × | × | DS | EFEM |
| リアルテック (IC) | RTL8812EU | USB | Wi-Fi5 | 802.11 a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | × | × | DS |  |
| リアルテック (IC) | RTL8811CU | USB | Wi-Fi5 | 802.11 a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | × | × | DS |  |
| リアルテック (IC) | RTL8192E | SDIO/USB | Wi-Fi4 | 802.11 b/g/n | 300Mbps |  | √ | × | × | 2T2R | × | × | DS | EFEM |

### ソースページ 2 {#source-page-2}

| ベンダー | Wi-Fiチップ/モジュール | Wi-Fiインターフェース | Wi-Fiの生成 | IEEE 802.11規格 | 最大データレート | 低消費電力MCU | 2.4GHzバンド | 5.0GHzバンド | 6.0GHzバンド | アンテナ | BT規格 | BTインターフェース | 州 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| リアルテック (IC) | RTL8192F | SDIO/USB | Wi-Fi4 | 802.11 b/g/n | 300Mbps |  | √ | × | × | 2T2R | × | × | DS |  |
| リアルテック (IC) | RTL8733B | SDIO/USB | Wi-Fi4 | 802.11 a/b/g/n | 150Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | DS |  |
| リアルテック (IC) | RTL8723D | SDIO/USB | Wi-Fi4 | 802.11 b/g/n | 150Mbps |  | √ | × | × | 1T1R | 4.2 | UART/USB/PCM | SS |  |
| リアルテック (IC) | RTL8731B | SDIO/USB | Wi-Fi4 | 802.11 a/b/g/n | 150Mbps |  | √ | √ | × | 1T1R | × | × | DS |  |
| リアルテック (IC) | RTL8189FTV | SDIO | Wi-Fi4 | 802.11 b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | SS |  |
| リアルテック (IC) | RTL8189ES/EM | SDIO | Wi-Fi4 | 802.11 b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | DS |  |
| リアルテック (IC) | RTL8188FTV | USB | Wi-Fi4 | 802.11 b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | SS |  |
| リアルテック (IC) | RTL8761BTV | × | × | × | × |  | × | × | × | × | 5.0 | UART | ST |  |
| リアルテック (IC) | RTL8188EUS-VH | USB | Wi-Fi4 | 802.11 b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | DS | EFEM |
| インフィニオン (IC) | CYW55572 | SDIO/PCIe | Wi-Fi6 | 802.11 a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | √ | 2T2R | 5.4 | UART/PCM | DS |  |
| インフィニオン (IC) | CYW55513 | SDIO/SPI | Wi-Fi 6E | 802.11 a/b/g/n/ac/ax | 600Mbps |  | √ | √ | √ | 1T1R | 5.4 | UART/PCM | DS |  |
| インフィニオン (IC) | CYW54591 | SDIO/PCIe | Wi-Fi5 | 802.11 a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.4 | UART/PCM | DS |  |
| インフィニオン (IC) | CYW43455 | SDIO | Wi-Fi5 | 802.11 a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.3 | UART/PCM | ST |  |
| インフィニオン (IC) | CYW4373 | SDIO/PCIe/USB | Wi-Fi5 | 802.11 a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.4 | UART/PCM | DS |  |
| インフィニオン (IC) | CYW43438 | SDIO | Wi-Fi4 | 802.11 b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.2 | UART/PCM | ST |  |
| インフィニオン (IC) | CYW43012 | SDIO/SPI | Wi-Fi4 | 802.11a/b/g/n | 72Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | DS |  |
| インフィニオン (IC) | CYW43439 | SDIO | Wi-Fi4 | 802.11 b/g/n | 65Mbps |  | √ | × | × | 1T1R | 5.2 | UART/PCM | DS |  |
| AIC（アイシーシー） | AIC8800D80 | SDIO/PCIe/USB | Wi-Fi6 | 802.11a/b/g/n/ac/ax | 600Mbps |  | √ | √ | × | 1T1R | 5.4 | UART/PCM | DS |  |
| AIC（アイシーシー） | AIC8800D | SDIO/USB | Wi-Fi6 | 802.11b/g/n/ax | 286.80Mbps |  | √ | × | × | 1T1R | 5.2 | UART/PCM | ST |  |
| シークウェーブ (IC) | EA6621Q | SDIO | Wi-Fi6 | 802.11a/b/g/n/ac/ax | 600Mbps |  | √ | √ | × | 1T1R | 5.0 | UART/PCM | ST |  |
| ユニソック（IC） | UWE5621DS | SDIO | Wi-Fi5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.0 | UART/PCM | DS |  |
| iComm (IC) | SSV6155P | USB | Wi-Fi4 | 802.11b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | DS |  |
| iComm (IC) | SV6158 | SDIO | Wi-Fi4 | 802.11b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | DS |  |
| iComm (IC) | SV6256 | SDIO | Wi-Fi4 | 802.11a/b/g/n | 150Mbps |  | √ | √ | × | 1T1R | × | × | DS |  |
| アルトビーム (IC) | ATBM603x | SDIO/USB | Wi-Fi4 | 802.11b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | ST |  |
| アルトビーム (IC) | ATBM6441 | SDIO | Wi-Fi4 | 802.11b/g/n | 72Mbps | √ | √ | × | × | 1T1R | × | × | ST |  |
| アルトビーム (IC) | ATBM6461 | SDIO | Wi-Fi6 | 803.11b/g/n/ax | 286.8Mbps | √ | √ | × | × | 1T1R | 5.0 | × | ST |  |
| ハイシリコン (IC) | Hi3861L | SDIO | Wi-Fi4 | 802.11b/g/n | 72Mbps | √ | √ | × | × | 1T1R | × | × | SS |  |
| ハイシリコン (IC) | Hi3853 | SDIO | Wi-Fi6 | 802.11b/g/n/ax | 150Mbps | √ | √ | × | × | 1T1R | 5.3 | × | ST |  |
| アンパック（モジュール） | AP6275 (SYN43752) | SDIO/PCIe | Wi-Fi6 | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | 5.3 | UART/PCM | SS |  |
| アンパック（モジュール） | AP6611 （SYN43711） | SDIO/PCIe | Wi-Fi 6E | 802.11a/b/g/n/ac/ax | 600Mbps |  | √ | √ | √ | 1T1R | 5.3 | UART/PCM | ST |  |
| アンパック（モジュール） | AP6281 (SYN4381) | SDIO/PCIe | Wi-Fi 6E | 802.11a/b/g/n/ac/ax | 600Mbps |  | √ | √ | √ | 1T1R | 5.3 | UART/PCM | DS |  |
| アンパック（モジュール） | AP6276 (SYN43756E） | SDIO/PCIe | Wi-Fi 6E | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | √ | 2T2R | 5.3 | UART/PCM | ST |  |
| アンパック（モジュール） | AP6398S (SYN43598) | SDIO | Wi-Fi5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.2 | UART/PCM | SS |  |
| アンパック（モジュール） | AP6256 (SYN43456) | SDIO | Wi-Fi5 | 802.11a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | SS |  |
| アンパック（モジュール） | AP6203BM (BCM430132) | SDIO | Wi-Fi4 | 802.11b/g/n | 72Mbps |  | √ | √ | × | 1T1R | 5.4 | UART/PCM | ST |  |
| アンパック（モジュール） | AP6212 （BCM43438） | SDIO | Wi-Fi4 | 802.11b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.4 | UART/PCM | SS |  |

### ソースページ 3 {#source-page-3}

| ベンダー | Wi-Fiチップ/モジュール | Wi-Fiインターフェース | Wi-Fiの生成 | IEEE 802.11規格 | 最大データレート | 低消費電力MCU | 2.4GHzバンド | 5.0GHzバンド | 6.0GHzバンド | アンテナ | BT規格 | BTインターフェース | 州 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ITON（モジュール） | BW3752-50BX (SYN43752) | SDIO/PCIe | Wi-Fi6 | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | 5.2 | UART/PCM | ST |  |
| ITON（モジュール） | BW756E-50B2 (SYN43756E) | SDIO/PCIe | Wi-Fi 6E | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | √ | 2T2R | 5.3 | UART/PCM | ST |  |
| ITON（モジュール） | BW3598-50BX (SYN43598) | SDIO/PCIe | Wi-Fi5 | 802.11 a/b/g/n/ac | 867Mbps |  | √ | √ | × | 2T2R | 5.2 | UART/PCM | ST |  |
| ITON（モジュール） | BW3456-44B1 (SYN43456) | SDIO | Wi-Fi5 | 802.11 a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | ST |  |
| ITON（モジュール） | BW0132-44B1 (BCM430132) | SDIO | Wi-Fi4 | 802.11a/b/g/n | 72Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | ST |  |
| ITON（モジュール） | BW436S-44B1 (SYN43436) | SDIO | Wi-Fi4 | 802.11b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.2 | UART/PCM | ST |  |
| AzureWave (モジュール) | AW-XM606 (CYW55513) | SDIO/SPI | Wi-Fi 6E | 802.11 a/b/g/n/ac/ax | 600Mbps |  | √ | √ | √ | 1T1R | 5.3 | UART/PCM | DS |  |
| AzureWave (モジュール) | AW-XM650 (CYW55512) | SDIO/SPI | Wi-Fi6 | 802.11 a/b/g/n/ac/ax | 600Mbps |  | √ | √ | × | 1T1R | 5.3 | UART/PCM | DS |  |
| AzureWave (モジュール) | AW-XM643 (CYW55573) | SDIO/PCIE | Wi-Fi 6E | 802.11 a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | √ | 2T2R | 5.3 | UART/PCM | DS |  |
| AzureWave (モジュール) | AW-XM612 (CYW55572) | SDIO/PCIE | Wi-Fi6 | 802.11 a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | 5.3 | UART/PCM | ST |  |
| AzureWave (モジュール) | AW-XM632 (CYW55571) | SDIO/PCIE | Wi-Fi6 | 802.11 a/b/g/n/ac/ax | 600Mbps |  | √ | √ | √ | 1T1R | 5.3 | UART/PCM | DS |  |
| AzureWave (モジュール) | AW-CM467 (CYW4373) | SDIO/USB | Wi-Fi5 | 802.11 a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM/USB | DS |  |
| AzureWave (モジュール) | AW-CM572 (CYW54591) | SDIO | Wi-Fi5 | 802.11 a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.1 | UART/PCM | DS |  |
| AzureWave (モジュール) | AW-CM256SM (CYW43455) | SDIO | Wi-Fi5 | 802.11 a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.3 | UART/PCM | DS |  |
| AzureWave (モジュール) | AW-AM497 (CYW43012) | SDIO | Wi-Fi4 | 802.11 b/g/n/ac フレンドリー | 78Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | DS |  |
| AzureWave (モジュール) | AW-NM372SM (CYW43438) | SDIO | Wi-Fi4 | 802.11 b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.1 | UART/PCM | DS |  |
| AzureWave (モジュール) | AW-NM512 (CYW43439) | SDIO | Wi-Fi4 | 802.11 b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.2 | UART/PCM | DS |  |
| ククテル (モジュール) | FCS866R (RTL8852BS-CG) の | SDIO | Wi-Fi6 | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | 5.2 | UART/PCM | DS |  |
| ククテル (モジュール) | FCE863R (RTL8852BE-VR-CG) | PCIe | Wi-Fi6 | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | 5.2 | UART/PCM | DS |  |
| ククテル (モジュール) | FCU760K/FCS960K (AIC8800D80) | USB/SDIO | Wi-Fi6 | 802.11a/b/g/n/ac/ax | 600Mbps |  | √ | √ | × | 1T1R | 5.4 | UART/PCM | DS |  |
| ククテル (モジュール) | FCS961K (AIC8800DC) | SDIO | Wi-Fi6 | 802.11 b/g/n/ax | 286Mbps |  | √ | × | × | 1T1R | 5.2 | UART/PCM | DS |  |
| ククテル (モジュール) | FC80A (CYW54591) | SDIO | Wi-Fi5 | 802.11 a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.1 | UART/PCM | DS |  |
| ククテル (モジュール) | FCS850R (RTL8822CS-VS-CG) の | SDIO | Wi-Fi5 | 802.11 a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.0 | UART/PCM | DS |  |
| ククテル (モジュール) | FCS851U (UWE5621) | SDIO | Wi-Fi5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.0 | UART/PCM | DS |  |
| ククテル (モジュール) | FCS950R (RTL8821CS-CG) の | SDIO | Wi-Fi5 | 802.11 a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 4.2 | UART/PCM | DS |  |
| ククテル (モジュール) | FC905A (CYW43455) | SDIO | Wi-Fi5 | 802.11 a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.0 | UART/PCM | DS |  |
| ククテル (モジュール) | FCS940R (RTL8723DS-CG) の | SDIO | Wi-Fi4 | 802.11 b/g/n | 150Mbps |  | √ | × | × | 1T1R | 5.0 | UART/PCM | DS |  |

### ソースページ 4 {#source-page-4}

| ベンダー | Wi-Fiチップ/モジュール | Wi-Fiインターフェース | Wi-Fiの生成 | IEEE 802.11規格 | 最大データレート | 低消費電力MCU | 2.4GHzバンド | 5.0GHzバンド | 6.0GHzバンド | アンテナ | BT規格 | BTインターフェース | 州 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ククテル (モジュール) | FC908A (CYW43438) | SDIO | Wi-Fi4 | 802.11 b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.1 | UART/PCM | ST |  |
| ククテル (モジュール) | FCS945R (RTL8733BS-CG) の | SDIO | Wi-Fi4 | 802.11a/b/g/n | 150Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | DS |  |
| ククテル (モジュール) | FCU741R (RTL8731BU-CG) の | USB | Wi-Fi4 | 802.11a/b/g/n | 150Mbps |  | √ | √ | × | 1T1R | × | × | DS |  |
| ククテル (モジュール) | FC30R (RTL8189EM-VI-CG) の | SDIO | Wi-Fi4 | 802.11 b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | DS |  |
| CVTE（モジュール） | SKI.WB800DS2.1 (AIC8800D) の特長 | SDIO/USB | Wi-Fi6 | 802.11 a/b/g/n/ac/ax | 286Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | ST |  |
| CVTE（モジュール） | SKI.WB800D80S.1 (AIC8800D80) の特長 | SDIO/USB | Wi-Fi6 | 802.11 a/b/g/n/ac/ax | 600Mbps |  | √ | √ | × | 1T1R | 5.3 | UART/PCM | ST |  |
| 村田（モジュール） | SP-ZZ1ZC-C (CYW88459) | PCIe | Wi-Fi5 | 802.11 a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.1 | UART/PCM | ST | 自動車 |
| nFore (モジュール) | NF3205PQ | PCIe | Wi-Fi5 | 802.11 a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.0 | UART/PCM | DS | 自動車 |

## 公式リファレンス {#official-references}

[Rockchipレッドマイン](https://redmine.rock-chips.com/documents/52)

一部の Redmine リソースには、承認されたアカウントが必要です。このエディションは提供されたバージョンに基づいており、それが最新リリースであると主張するものではありません。

{% endraw %}
