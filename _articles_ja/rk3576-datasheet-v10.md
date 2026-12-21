---
title: RK3576データシートV1.0:ダウンロード、パッケージ、電気および熱ガイド
description: RK3576データシートV1.0:ダウンロード、パッケージ、電気および熱ガイド。 仕様、製品文書および統合条件、イラストとさらに読む。
excerpt: RK3576データシートV1.0:ダウンロード、パッケージ、電気および熱ガイド。 仕様、製品文書および統合条件、イラストとさらに読む。
translation_key: rk3576-datasheet-v10
slug: rk3576-datasheet-v10
lang: ja
date: '2026-11-02'
last_modified_at: '2026-12-01'
author: ArmSoM
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- CM5
- Sige5
- Rockchip
- ArmSoM
image: /assets/rk3576/block-diagram.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

** RK3576データシートV1.0、日付2024-03-15は、46ページ**アーキテクチャ、パッケージ、ピン、電気的条件をカバーしています。 本記事は、ラインバイラインの翻訳ではなく、初期リビジョンが最新の仕様であることを主張する読書ガイドです。

[PDFファイルのダウンロード](/assets/rk3576/Rockchip-RK3576-Datasheet-V1.0-20240315.pdf)

## ドキュメントマップ {#document-map}

| オリジナルページ | コンテンツ | 目的 |
|---|---|---|
| 6–22 | CPU、メモリ、システムブロック、マルチメディア、インターフェイスおよび図 | 建築・インターフェース計画 |
| 23–25 | マーキング、図面、寸法、MSL、ボール素材 | パッケージおよび製造の参照 |
| 26–37 | ピン番号テーブル | パワードメインとシグナルレビュー |
| 38 | 絶対評価 | 制限、推奨動作ポイントなし |
| 39–45 | 推奨条件とインターフェイス特性 | パワーと信号の設計 |
| 46 | サーマルマネジメントと条件 | 冷却の参照 |

## 建築と記憶 {#architecture-and-memory}

![RK3576 V1.0ブロック図](/assets/rk3576/block-diagram.webp)

V1.0は、それぞれ1MBと512KBの4つのCortex-A72および4つのCortex-A53コアをそれぞれ共有しました。 16ビットのメモリチャネルはLPDDR4/4X-4266およびLPDDR5-4800を16GBアドレス空間までサポートします。 ストレージオプションには、eMMC 5.1、UFS 2.0、シリアルフラッシュ、ボード接続は設計によって異なります。

## 保持する3つの修正の細部 {#three-revision-details-to-retain}

- **周波数:** ページ 41 マーク最大 A72, A53, GPU および NPU 周波数 TBD. 現行の製品頻度は、元のV1.0値として提示されてはならない。
- **NPU:** ページ 11 リスト 6 TOPS* INT8 スペシャリティフットノートで保持, 新しい公式のブリーフV1.2に保持. プロモーション素材でこの資格を保管してください。
- **グラフィックとビデオ:** V1.0はVulkan 1.1とOpenCL 2.0をリストします。 より簡単なリストVulkan 1.2とOpenCL 2.1は異なるビデオの制限を提示します。 ドライバーのサポートと実際のコーデック、ビット深さ、モードを確認します。

## パッケージおよびピン {#package-and-pins}

![マーク・パッケージトップビュー、23ページ](/assets/rk3576/marking-top.webp)

![パッケージの底および側面の眺め、ページ24](/assets/rk3576/package-bottom-side.webp)

![パッケージ次元、ページ 25](/assets/rk3576/package-dimensions.webp)

V1.0はFCCSP698L、16.1の× 17.2mmボディ、0.30mmの球および混合された0.55/0.60/0.65mmピッチを指定します。 MSLは3つであり、球材料はSnAgCuです。 単純化された単一ピッチの説明からフットプリントを生成しないでください。元の寸法表と公式のデザインファイルを使用します。

## 電気・熱条件 {#electrical-and-thermal-conditions}

絶対評価と推奨動作条件は別々のテーブルです。 コア、メモリ、一般的なIOドメインは1つの電圧として処理できず、ボードの5V入力は5V耐性SoCピンを暗示していません。 39ページ目は、デザインサインオフ前に、TBDのままで確認が必要です。

このページ 46 は、周囲温度ではなく 125°C の下の接合温度を必要とします。 パッケージ参照値は θJA=15.84、θJB=6.96、θJC=0.67、および ANSIJT=0.031°C/W が指定された条件; テキストは物理検証の対象となるシミュレーションデータについて説明します。 通常の熱抵抗として、θJAを任意のエンクロージャに転送したり、 783JT を処理したりしないでください。

## CM5とSige5のインプリケーション {#implications-for-cm5-and-sige5}

既製のボードのために、ボードレベルの電力、ピンアウトおよび冷却要件から始めて下さい。 CM5 キャリアでは、モジュールのコネクターの定義と参照の設計は SoC ボール テーブルではなく使用します。 独自に再検査を行なっていない電気特性。 オリジナルのPDFは、図の原点を含むそのまま保存されます。

## シリーズ・製品リンク {#series-and-product-links}

- [RK3576 説明: 8 CPU コアから ArmSoM エッジ AI 製品まで](/ja/articles/rk3576-chip-guide/)
- [ArmSoM CM5 は Raspberry Pi CM4/CM5 の代替: 選択と移行](/ja/articles/cm5-raspberry-pi-cm4-cm5-alternative/)
- [Sige5 で何ができる？ RK3576 を使った六つのエッジコンピューティング用途](/ja/articles/sige5-rk3576-applications/)
- [ArmSoMCM5](https://www.armsom.org/cm5) · [ArmSoMSige5](https://docs.armsom.org/armsom-sige5)

## 参考資料 {#references}

- [RockchipRK3576](https://www.rock-chips.com/a/en/products/RK35_Series/2024/1212/2033.html)
- [RK3576 簡略 V1.2 (2025-08-28)](https://www.rock-chips.com/uploads/pdf/2024.3.18/191/RK3576%20Brief%20Datasheet%20V1.2-20250828.pdf)
- [ArmSoM CM5](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://docs.armsom.org/armsom-sige5)
- [ラズベリーパイCM5](https://www.raspberrypi.com/products/compute-module-5/)


<!-- datasheet-related-20261110 -->
## その他のチップデータシート {#other-chip-datasheets}

これらのリンクは、クロスプラットフォームの読み取りをサポートし、電気条件とピンは交換できません。

- [RK3506B](/ja/articles/rk3506b-datasheet-v10/)
- [RK3588](/ja/articles/rk3588-datasheet-v14/)
- [RK3528](/ja/articles/rk3528-datasheet-v10/)
- [RK3568](/ja/articles/rk3568-datasheet-v12/)
- [RK730](/ja/articles/rk730-audio-codec-design/)
