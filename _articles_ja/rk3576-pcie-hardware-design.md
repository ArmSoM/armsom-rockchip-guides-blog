---
title: RK3576 PCIeの設計:根コンプレックス モード、共有PHYsおよびエンドポイント力
description: RK3576 PCIeの設計:根コンプレックス モード、共有PHYsおよびエンドポイント力。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
excerpt: RK3576 PCIeの設計:根コンプレックス モード、共有PHYsおよびエンドポイント力。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
translation_key: rk3576-pcie-hardware-design
slug: rk3576-pcie-hardware-design
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- ハードウェア設計
- CM5
- Sige5
image: /assets/rk3576-hardware-series-2/rk3576-en-p98.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 PCIeの設計:根コンプレックス モード、共有PHYsおよびエンドポイント力

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf**・§2.3.6;PCIe PCB

## インターフェイスリソースを最初に割り当てる {#allocate-interface-resources-first}

RK3576 は 2 つの PCIe 2.1 x1 の根コンプレックスをエンドポイント モードなしで提供します。 PCIe0 は、コンボ PHY0 と SATA0 を発行しました。PCIe1 は、コンボ PHY1 と SATA1 および USB3 OTG1 を共有しています。 コネクター、時計および装置木を割り当てる前にプロダクト機能を選んで下さい。 共有機能が同時に利用できるポートとして一緒に追加することはできません。

## 制御ピンおよびカップリング {#control-pins-and-coupling}

TX、直接RX接続、方向チェックでREFCLK配線の100nFを使用してください。 CLKREQNは、通常のGPIOではなく、専用の機能を使用する必要があります。 ガイドに応じて、PERSTN、WWKEN、PRSNTは、適切なGPIOを使用する場合があります。 標準スロット制御信号は3.3Vです。選択したSoC IOドメインを確認してください。 PHY全体が未使用の場合だけ、未使用のPHYパワーとデバイスツリー処理を適用します。

## 初回のみの審査となります。 {#enumeration-is-only-the-first-check}

データのペアは85Ωと参照クロック100Ωを使用し、インピーダンスルールを1つ適用しません。 エンドポイントの供給、リセットリリース、参照クロック、および低電力の回復を持続する前のチェック。 記録は、幅、速度、エラーを交渉しました。 単一の成功した列挙は、長期保存またはネットワークの安定性を確立しません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| データ Zdiff | 85Ω ±10% |
| 再燃性Zdiff | 100Ω ±10% |
| データの完全修理 | <6mil> |
| REFCLK の修理 | <12mil> |
| トレイトの長さ | <6inch の |
| TX ACの | 100nF ±20% |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 PCIe デザイン: 根コンプレックスモード、共有PHYとエンドポイントパワー・2-87](/assets/rk3576-hardware-series-2/rk3576-en-p98.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p98.webp)

オリジナル・PDF 98・2-87

[![RK3576 PCIeの設計:根コンプレックス モード、共有PHYsおよびエンドポイント パワー・2-90](/assets/rk3576-hardware-series-2/rk3576-en-p99.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p99.webp)

オリジナル・PDF 99・2-90

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 SD カードと SDIO Wi-Fi: 電圧切り替え、電源、RF レイアウト](/ja/articles/rk3576-sdio-wifi-hardware/)
- [RK3576 SATA ハードウェア: PHY 共有、結合、および駆動電力](/ja/articles/rk3576-sata-hardware-design/)
