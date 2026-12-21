---
title: RK3576の表示ハードウェア:MIPI、RGBのバックライトおよび接触力
description: RK3576の表示ハードウェア:MIPI、RGBのバックライトおよび接触力。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
excerpt: RK3576の表示ハードウェア:MIPI、RGBのバックライトおよび接触力。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
translation_key: rk3576-display-panel-hardware
slug: rk3576-display-panel-hardware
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p116.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576の表示ハードウェア:MIPI、RGBのバックライトおよび接触力

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.8.2、§2.3.8.4–6; MIPI/RGB PCB

## インターフェイスでパネルを選択し、解像度だけでは選択しません {#select-a-panel-by-interface-not-resolution-alone}

MIPI TXは、2.5Gbps/lane または 1.7Gsps までの 3 つの CPHY のトリオスまで 4 つの DPHY レーンを提供しています。ガイドは 2560×1600@60 の機能のリストです。 DCPHY TX/RX は同じモードを使用する必要があります。 RGB/BT1120 はパネル対応の 1.8/3.3V で VCCIO5 を使用します。 RGB666/RGB565 マッピングは、上部のデータビットを使用する; D0 で配線が始まりは仮定しない。

## パネルとバックライトオフで始まります {#start-with-panel-and-backlight-off}

デフォルトでオフ制御可能なパネルの電源を使用します。 バックライト EN/PWM は、フラッシュを避けるために外部プルダウンでデフォルト値が低いはずです。 稼働および開荷条件のための率の上昇の誘導器、ダイオードおよびコンデンサー;1%の現在の設定FBの抵抗器を使用して下さい。 タッチI2Cは、専用のバスで、2.2kΩのプルアップをVCC3V3_TPに使用しています。 共有バスは、アドレス、シーケンシング、バックパワーチェックが必要です。

## DPHY と CPHY の制約を区別しないようにする {#keep-dphy-and-cphy-constraints-distinct}

ペアとしてDPHYをルートし、トリオスとしてCPHY, 通常の差分ペアではなく. チャネルにFPC、コネクター、ESDおよびテスト ポイントを含んで下さい;テスト スタブを短く保って下さい。 有効な風邪のブート、明るさ制御、睡眠/漏出、接触中断および延長された表示操作。 パネルの初期化は、SoCモデルだけでなく、実際のパネルに続いています。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| DPHY Zdiffの特長 | 好まれる100Ω ±10% |
| DPHY の intra-pair/CLK-data | <6mil/<12mil> |
| CPHY のジンジル | 50Ω ±10% |
| CPHYイントラトリオ/インタートリオ | <6mil/<100mil> |
| DPHY/CPHYの長さ | <6inch / <5inch> |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576の表示ハードウェア: MIPI、RGB、バックライトおよび接触力 · 2-118](/assets/rk3576-hardware-series-2/rk3576-en-p116.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p116.webp)

オリジナル・PDF 116・2-118

[![RK3576の表示ハードウェア: MIPI、RGB、バックライトおよび接触力 · 2-127](/assets/rk3576-hardware-series-2/rk3576-en-p123.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p123.webp)

オリジナル・PDF 123・2-127

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 カメラ ハードウェア: CSI グループ化、DCPHY モードおよび電源シーケンス](/ja/articles/rk3576-camera-hardware-design/)
- [RK3576 HDMI ハードウェア: FRL/TMDS、DDC レベルと保護](/ja/articles/rk3576-hdmi-hardware-design/)
