---
title: RK3576のカメラのハードウェア:CSIのグループ化、DCPHYモードおよび力シーケンシング
description: RK3576のカメラのハードウェア:CSIのグループ化、DCPHYモードおよび力シーケンシング。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
excerpt: RK3576のカメラのハードウェア:CSIのグループ化、DCPHYモードおよび力シーケンシング。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
translation_key: rk3576-camera-hardware-design
slug: rk3576-camera-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p102.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576のカメラのハードウェア:CSIのグループ化、DCPHYモードおよび力シーケンシング

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** ·§2.3.7;カメラPCB

## 物理的なグループ化で始まります {#start-with-physical-grouping}

2つのDPHY CSIグループでは、4レーンまたは2+2分割を2.5Gbps/laneまでサポートしています。 CSI0 は DCPHY を使用します: 4.5Gbps/lane までの 4 つの DPHY レーンか 3 つの CPHY のtrios 5.7Gbps/trio; CSI0 は 2+2 に分裂しません。 DCPHY TX/RX は、DPHY または CPHY の両方を使用する必要があります。 これらは、SoCリソースです。CM5/Sige5コネクタの露出を別々にチェックします。

## 3つの供給電圧を盲目にコピーしないで下さい {#do-not-blindly-copy-three-supply-voltages}

センサーDVDDは1.2/1.5/1.8Vであるかもしれません。 参照シーケンス1.8→1.2→2.8Vは、ユニバーサルではありません。 PWDN、RESETおよびI2Cの引き込みをDOVDDに一致して下さい;リセット100nFおよびコネクターのdecouplingを保って下さい。 別々のバスに同じI2Cアドレスでセンサーを置きます。 DCPHY MIPI_DCPHY_VREG 1μFのコンデンサーを保って下さい。 現在の仕様に対して、レート依存のAVDDを検証します。 ソースのしきい値で平等は定義されません。

## ソースの競合と検証 {#source-conflict-and-validation}

CIF の節では VCCIO4、カメラの注記では VCCIO6 が割り当てられています。中国語 PDF の 98/100 ページと英語版の 105/107 ページに同じ不一致があります。本記事では、どちらの記載も確定した配線指示として扱いません。PinOut、ピンの多重化設定、最新の回路図を確認してください。コネクタの信号ペア間にグラウンド端子を設け、MCLK を分離します。低照度での撮影には DVDD のノイズ評価も必要です。複数カメラの同時動作、フレームエラー、露出変化、温度を検証してください。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| CSI DPHYグループ | 4レーン/2+2 |
| CSI0 DCPHYの特長 | 2+2 なし |
| VREG | 1μF |
| RESET | スタンダード |
| CIF ソースの競合 | VCCIO4 / VCCIO6 |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576のカメラのハードウェア:CSIのグループ化、DCPHYモードおよび力シーケンシング・ 2-98](/assets/rk3576-hardware-series-2/rk3576-en-p102.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p102.webp)

オリジナル・PDF 102・2-98

[![RK3576のカメラのハードウェア:CSIのグループ化、DCPHYモードおよび力シーケンシング・ 2-101](/assets/rk3576-hardware-series-2/rk3576-en-p104.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p104.webp)

オリジナル・PDF 104・2-101

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 SATA ハードウェア: PHY 共有、結合、および駆動電力](/ja/articles/rk3576-sata-hardware-design/)
- [RK3576 ディスプレイ ハードウェア: MIPI、RGB、バックライト、タッチ パワー](/ja/articles/rk3576-display-panel-hardware/)
