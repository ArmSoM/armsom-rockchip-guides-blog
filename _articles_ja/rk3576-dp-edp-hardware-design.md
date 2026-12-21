---
title: 'RK3576 DP/eDPの設計: PHYの配分、AUXおよびカップリングの矛盾'
description: 'RK3576 DP/eDPの設計: PHYの配分、AUXおよびカップリングの矛盾。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。'
excerpt: 'RK3576 DP/eDPの設計: PHYの配分、AUXおよびカップリングの矛盾。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。'
translation_key: rk3576-dp-edp-hardware-design
slug: rk3576-dp-edp-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p115.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 DP/eDPの設計: PHYの配分、AUXおよびカップリングの矛盾

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.8.1、§2.3.8.3;DP/eDP PCB

## DPとeDPは異なるリソースを使用します {#dp-and-edp-use-different-resources}

DP 1.4は、USB3 OTG0とコンボPHYを共有し、1.62/2.7/5.4/8.1Gbpsで1/2/4レーンをサポートしています。 eDP 1.3 は HDMI と PHY を共有し、1.62/2.7/5.4Gbps の 1/2/4 レーンを支え、ガイドは車線スワップを危険にさらす。 実際のmuxとボードの露出をMST、複数のディスプレイ、またはType-Cではなく、表示出力を単独でカウントします。

## AUXとソース・コンデンサーの競合 {#aux-and-a-source-capacitor-conflict}

DPデータとAUX使用100nF。 AUXコンデンサをコネクタの近くに配置します。 リファレンス抵抗は8.2kΩ、1%です。 eDPの回路図のガイダンスは100nFを言いますが、PCBのテーブルは220nF±20%を言う:CN PDF 106–107/222;英語の回路図およびPDF 244はまた異なります。 どちらもここにあります。 BOM を選択する前に、現在の参照設計、受信機、ベンダーから解決します。

## パワーチェック、リンクトレーニング {#check-power-as-well-as-link-training}

参照インピーダンスは、USBと共有した専用のDP、95Ω、およびケーブルに合わせたeDPの90Ωの100Ωです。 AUX、HPD、トレーニング、パネル/バックライトシーケンシング、ウェイクアップを確認します。 黒い画面では、AUXの欠如、トレーニング障害、および無効なバックライトを区別し、ビデオのタイミングを繰り返し変更します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| DP/eDP Zdiff | 100Ω(95Ω共有)/90Ω |
| 対外ミスマッチ | <6mil> |
| トレイトの長さ | <6inch の |
| eDP AC: 未解決 | 100nF/220nF ±20% |
| カウントで推奨 | ≤2 |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 DP/eDPの設計: PHYの配分、AUXおよびカップリングの矛盾 · 2-116](/assets/rk3576-hardware-series-2/rk3576-en-p115.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p115.webp)

オリジナル・PDF 115・2-116

[![RK3576 DP/eDPの設計: PHYの配分、AUXおよびカップリングの矛盾 · 2-121](/assets/rk3576-hardware-series-2/rk3576-en-p118.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p118.webp)

オリジナル・PDF 118・2-121

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 HDMI ハードウェア: FRL/TMDS、DDC レベルと保護](/ja/articles/rk3576-hdmi-hardware-design/)
- [RK3576 オーディオ ハードウェア: SAI、PDM、ASRC およびマイク レイアウト](/ja/articles/rk3576-audio-hardware-design/)
