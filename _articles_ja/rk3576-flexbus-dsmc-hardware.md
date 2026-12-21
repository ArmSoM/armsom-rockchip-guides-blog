---
title: RK3576 FlexBusとDSMC:FPGA、PSRAM、並列ルーティング
description: RK3576 FlexBusとDSMC:FPGA、PSRAM、並列ルーティング。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
excerpt: RK3576 FlexBusとDSMC:FPGA、PSRAM、並列ルーティング。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
translation_key: rk3576-flexbus-dsmc-hardware
slug: rk3576-flexbus-dsmc-hardware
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p156.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 FlexBusとDSMC:FPGA、PSRAM、並列ルーティング

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.11–12;DSMC/FlexBus PCB

## まずはバスを配布 {#distinguish-the-buses-first}

FlexBus0 は送信または受け取る; FlexBus1 は 2/4/8/16bit モードおよび 100MHz の参照の最高時計と受諾だけ、です。 DSMC は 8/16bit の DDR PSRAM か FPGA を目標にしましたり、4 つの破片は 100MHz までの時計および選ばれます。 等幅はコントローラーを交換できません。ピアプロトコル、サンプリングエッジ、ソフトウェアと一致します。

## IOドメインとデータパッキング {#io-domains-and-data-packing}

FlexBus は主に VCCIO5 を使用します。, VCCIO2 の余分なピン; 両方の使用時に電圧を一致させます。. メモリに標準外の幅が広く梱包される場合があります。 3bit は 4bit と 5/6/7bit を 8bit に搭載します。 ピン幅だけでバッファレイアウトを定義しません。 DSMC は VCCIO5 を使用します。 INT0/1 には、INT2/3 では、遅延予算に影響を与えるソフトウェア処理を使用します。

## 地域別トップロジによるブランチの見直し {#review-branches-by-topology}

DSMCは、合計の長さを制限します:500milの下のL2 / L3、1inchの下のL4、100milの下のL5;L1は5inchの下の適当な主要な枝、100milの下のTブランチの不一致を模倣します。 ソースL1-L5の定義を保持します。数字は異なるトポロジーに転送できません。 固定パターン、境界長さ、ビットオーダー、クロックエッジ、梱包エラーの連続転送を検証します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| 時計 | ≤100MHz |
| ディスクロージャー | 50Ω 単体/100Ω差動±10% |
| DSMC CLKデータ | <120mil> |
| FlexBus CLK-data の特長 | <180mil> |
| 主要な道の長さ | <5inch> |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 FlexBusとDSMC:FPGA、PSRAM、並列ルーティング・2-153](/assets/rk3576-hardware-series-2/rk3576-en-p156.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p156.webp)

オリジナル・PDF 156・2-153

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 制御インターフェース: UART、I2C/I3C、SPI、CAN、PWM](/ja/articles/rk3576-industrial-control-interfaces/)
- [RK3576 PCB スタックアップとファンアウト: 6/8 層および混合ピッチ BGA](/ja/articles/rk3576-pcb-stackup-fanout/)
