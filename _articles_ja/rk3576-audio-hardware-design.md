---
title: RK3576の可聴周波ハードウェア:SAI、PDM、ASRCおよびマイクロフォンのレイアウト
description: 'RK3576 の可聴周波ハードウェア: SAI、PDM、ASRC およびマイクロフォンのレイアウト。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。'
excerpt: 'RK3576 の可聴周波ハードウェア: SAI、PDM、ASRC およびマイクロフォンのレイアウト。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。'
translation_key: rk3576-audio-hardware-design
slug: rk3576-audio-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p126.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576の可聴周波ハードウェア:SAI、PDM、ASRCおよびマイクロフォンのレイアウト

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** ·§2.3.9;可聴周波PCB

## 内部および外部リソースを別々にカウントする {#count-internal-and-external-resources-separately}

SoCには10個のSAIブロックが搭載されていますが、外部インタフェースは5つ、PDMグループ2つ、外部SPDIF TX/RXグループ2つ、DSMの4つの外部インターフェースがあります。 オーディオリソースは、ビデオインターフェイスを提供します。 DSM が使用したときに外部 SAI4 は利用できません。 PCM/I2S/TDM では、マスター/スレーブ、クロックの方向、スロットおよび幅を定義し、達成可能なサンプルレートを選択する前に定義します。

## 予算帯域幅と非同期クロック {#budget-bandwidth-and-asynchronous-clocks}

IO レート/(slots×width) を 1レーンのサンプルレートで追記します。 TDM16 32bit/48kHz は 24.576MHz SCLK を必要とします; TDM32 は 49.152MHz を必要とします。 限界はマスターTX/RXおよびスレーブRXのための50MHzですが、信号の完全性を伴ってスレーブTXのための25MHzです。 四 ASRC ブロックは、サンプルレートまたは非同期クロック変換を処理します。IO ポートが追加ではありません。

## ルーティング、アンプ、検証 {#routing-amplifiers-and-validation}

ソースとダイアシーチェーンの近くの参照22Ωクロック抵抗器を使用して、複数のデバイス; 2つのフェーズ内PDMクロックは、長い枝を減らすことができます。 アナログマイクをDDR、LCD、インダクタ、RFから偽りなく離れたルート。 コネクターの近くでヘッドホン/マイクの保護を置いて下さい。 プログラミングのコーデック、アンプ、ジャック検知をソフトウェアで行います。 再生、録音、ループバック、スイッチングポップと干渉をテストします。 DSMは、高性能なDACではなく、低コストのパスです。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| SAI 外部 | 5 |
| PDM | 2 グループ |
| TDM16: 32ビット×48kHz | 24.576MHz |
| スレーブTX SCLK | ≤25MHz |
| ASRC | 8–384kHz |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 オーディオハードウェア:SAI、PDM、ASRC、マイクレイアウト・2-129](/assets/rk3576-hardware-series-2/rk3576-en-p126.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p126.webp)

オリジナル・PDF 126・2-129

[![RK3576 オーディオハードウェア:SAI、PDM、ASRC、マイクレイアウト・2-137](/assets/rk3576-hardware-series-2/rk3576-en-p143.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p143.webp)

オリジナル・PDF 143・2-137

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 DP/eDP 設計: PHY 割り当て、AUX およびカップリングの不一致](/ja/articles/rk3576-dp-edp-hardware-design/)
- [RK3576 イーサネット ハードウェア: RGMII 遅延、PHY クロックおよび保護](/ja/articles/rk3576-gmac-hardware-design/)
