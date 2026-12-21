---
title: RK3506BデータシートV1.0:ダウンロード、アーキテクチャ、ピン、電気設計
description: この記事は、アップロードされた**RK3506BデータシートV1.0、日付2024-08-16、50ページ**、アーキテクチャ、パッケージ、ピン、電気的条件および熱設計をカバーするエンジニアリング読書ガイドを提供します。
excerpt: この記事は、アップロードされた**RK3506BデータシートV1.0、日付2024-08-16、50ページ**、アーキテクチャ、パッケージ、ピン、電気的条件および熱設計をカバーするエンジニアリング読書ガイドを提供します。
translation_key: rk3506b-datasheet-v10
slug: rk3506b-datasheet-v10
lang: ja
date: '2026-11-02'
last_modified_at: '2026-12-01'
author: ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK3506J
- RK3506B
- CM1
- Forge1
- Rockchip
- ArmSoM
image: /assets/rk3506/rk3506b-block.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![オリジナルイラスト — RK3506B V1.0](/assets/rk3506/rk3506b-block.webp)

この記事は、アップロードされた**RK3506BデータシートV1.0、日付2024-08-16、50ページ**、アーキテクチャ、パッケージ、ピン、電気的条件および熱設計をカバーするエンジニアリング読書ガイドを提供します。 ラインバイラインの翻訳ではありません。 完全なピンマルチプレックスと電気テーブルのためのオリジナルのPDFを参照してください。

CM1 と Forge1 は RK3506J を使用します。 このRK3506B文書は、J-variant電圧、温度、周波数、またはピン互換性を承認できません。**

## 地図のダウンロードと読書 {#download-and-reading-map}

[RK3506BデータシートV1.0のオリジナルPDFをダウンロード](/assets/rk3506/Rockchip-RK3506B-Datasheet-V1.0-20240816.pdf)

| ページの先頭へ | コンテンツ | レビューフォーカス |
|---|---|---|
| 7–14 | 建築と機能 | CPU、メモリ、ディスプレイ、オーディオ、周辺機器 |
| 15–17 | パッケージおよび印 | FBGA333L、方向、寸法、許容 |
| 17–26 | ピン番号リスト | ボールの割り当てと複数の名前 |
| 26–41 | パワーと機能IO | ドメイン、プル、マルチプレックス |
| 41–44 | マトリックスIOとFLEXBUS | ADC/DAC/DVP/QSPI LCD マッピング例 |
| 45–49 | 電気仕様 | 絶対限界、推薦された条件、レベル |
| 50 | 熱管理 | 接合温度と未指定のパラメータ |

## RK3506Bのアーキテクチャ {#rk3506b-architecture}

3つのArmv7-AのCortex-A7の中心はNEONおよびVFPv4-D32を支えます。 ドキュメントは、16KB L1命令キャッシュ、16KB L1データキャッシュ、128KB L2、Cortex-M0、Mailbox、Spinlock、DMAをリストします。 タスク割り当て用のマッチングSDKをコンサルティングします。

16ビットDDR2/DDR3/DDR3Lインターフェイスは1024MBまで置きます。 ストレージには、SPI NOR/NANDとSD/MMCが含まれています。ドキュメントは、eMMC 4.51、SD3.0、SDIO3.0、および4ビットバスのリストをリストします。 ボードは、すべての媒体をポップする必要はありません。

ディスプレイ機能には、1.5Gbps/lane、RGB/MCU、BT.656/BT.1120 の2車線 MIPI まで 1280×1280@60fps までが含まれます。 2Dエンジンはスケーリング、回転、ミラーリング、アルファブレンドをサポートしています。 別々に通貨とピン共有をチェックしてください。

## パッケージおよびPCBの設計 {#package-and-pcb-design}

![RK3506Bの印およびパッケージの上の眺め、元のページ15](/assets/rk3506/rk3506b-marking-top.webp)

![RK3506B の底および側面の眺め、元のページ 16](/assets/rk3506/rk3506b-bottom-side.webp)

パッケージはSnAgCuの球材料とFBGA333L、湿気の感受性のレベル3です。 描画を使用して、方向性を理解しますが、寸法表と現在のパッケージファイルからフットプリントを作成すると、Webイメージから撮影した測定値ではありません。

## 推奨条件対制限 {#recommended-conditions-versus-limits}

| アイテム | RK3506B V1.0 |
|---|---|
| おすすめの周囲のタ | -20 / 25 / 80°C、最小/タイプ/最大 |
| 保管温度 | △40 から 125°C |
| 最高の接合温度 | 125°C;熱支部はそれの下でとどまる必要があります |
| CPU供給 | 推奨最小 0.81V、タイプ 0.9V、最大TBD |
| θJA、θJB、θJC、 ANSIJT | TBD の全ての |

TBDを見積もりに置き換えないでください。 ジャンクション最大は周囲の動作温度ではありません。保管条件は作動しません。 特定されていないCPU供給の最大値は、別のバリアントから借りる必要はありません。

## 保有するソースの問題 {#source-issues-retained}

ページ 49 では、CODEC ADC の解像度行は 24 単位 °C で、機能セクションは 24 ビット ADC を状態にします。 温度仕様ではなく、未解決のソースユニットの問題としてこれを扱う。 5つのSAIコンポーネントには、内部接続が含まれており、5つの独立した外部オーディオポートを意味しません。

実装前に、正確なチップ、リリースされたドキュメント、BSP、電源シーケンシング、マルチプレックス、回路図、測定を確認します。 本記事ではArmSoM電気や熱ハードウェアのテストは行いません。

## 関連記事・公式リソース {#related-articles-and-official-resources}

- [RK3506J 説明:産業HMIと接続機器](/ja/articles/rk3506j-chip-guide/)
- [ArmSoM CM1: 産業用端末用RK3506Jモジュール](/ja/articles/cm1-rk3506j-industrial-module/)
- [ArmSoM Forge1:産業ゲートウェイ、HMI、データ取得](/ja/articles/forge1-industrial-hmi-gateway/)
- [RockchipRK3506](https://www.rock-chips.com/a/cn/product/RK35xilie/2025/1208/2125.html)
- [ArmSoM CM1](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://docs.armsom.org/armsom-forge1)
- [ArmSoM](https://www.armsom.org/)


<!-- datasheet-related-20261110 -->
## その他のチップデータシート {#other-chip-datasheets}

これらのリンクは、クロスプラットフォームの読み取りをサポートし、電気条件とピンは交換できません。

- [RK3576](/ja/articles/rk3576-datasheet-v10/)
- [RK3588](/ja/articles/rk3588-datasheet-v14/)
- [RK3528](/ja/articles/rk3528-datasheet-v10/)
- [RK3568](/ja/articles/rk3568-datasheet-v12/)
- [RK730](/ja/articles/rk730-audio-codec-design/)
