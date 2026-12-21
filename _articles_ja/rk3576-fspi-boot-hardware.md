---
title: RK3576 FSPIのブートのハードウェア:NOR/NAND、電圧および破片選択のデフォルト
description: RK3576 FSPI ブートハードウェア:NOR/NAND、電圧およびチップ選択のデフォルト。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
excerpt: RK3576 FSPI ブートハードウェア:NOR/NAND、電圧およびチップ選択のデフォルト。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
translation_key: rk3576-fspi-boot-hardware
slug: rk3576-fspi-boot-hardware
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p45.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 FSPIのブートのハードウェア:NOR/NAND、電圧および破片選択のデフォルト

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1.10;FSPI PCB

## コントローラーと完全なmuxグループを選択します。 {#choose-a-controller-and-a-complete-mux-group}

SDR 1/2/4線式動作により、NOR/NAND対応の2つのFSPIコントローラーです。 FSPI0 は eMMC と VCCIO0 のピンを 1.8V だけ共有します。 FSPI1_M0 は VCCIO1 および M1 の使用 VCCIO3、1.8V または 3.3V を IO ドメイン全体で選択しました。 異なるmuxグループからCLK、CS、データが組み立てられません。

## パワーアップ時にチップを確実に {#make-chip-select-reliable-during-power-up}

D2/D3は単線操作の外的な10kΩの引き込みを要求します。 FSPI1_M0 CSN のデフォルトは低く、外部プルアップを必要とします: 表は 2.2kΩ を、プロスリストが 2.2kΩ/4.7kΩ です。 現在の参照 BOM およびタイミングを確かめて下さい。 IOドメインへのフラッシュ供給とCS高を供給する。 ブートのプロービングの変更はGPIO1_B0およびGPIO1_C2で引きます;敏感な機能のためにこれらを使用することを避けて下さい。

## ルーティングと回復性を一緒に検証 {#validate-routing-and-recoverability-together}

SoCでCLKに0Ωを予約します。 50Ωのシングルエンドルーティング、クロック/データミスマッチを200mil以下にチェックし、4inch未満の長さを下回ります。 独立したUSBの回復アクセスを保って下さい。 空白のフラッシュ、破損した画像、プログラミングと通常のコールドブートの周りの電力中断をテストします。 1つの成功したダウンロードは不十分です。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| FSPI0 | VCCIO0 = 1.8V |
| FSPI1_M0 / M1 | VCCIO1 / VCCIO3 |
| Z | 50Ω ±10% |
| CLK ↔ データ | <200mil> |
| トレイトの長さ | <4inch の |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 FSPI ブートハードウェア:NOR/NAND、電圧およびチップ選択のデフォルト・2-24](/assets/rk3576-hardware-series-2/rk3576-en-p45.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p45.webp)

オリジナル・PDF 45・2-24

[![RK3576 FSPI ブートハードウェア:NOR/NAND、電圧およびチップ選択のデフォルト・2-25](/assets/rk3576-hardware-series-2/rk3576-en-p47.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p47.webp)

オリジナル・PDF 47・2-25

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 UFS ハードウェア: デバイスの互換性、シーケンス、および差動ルーティング](/ja/articles/rk3576-ufs-hardware-design/)
- [RK3576 SD カードと SDIO Wi-Fi: 電圧切り替え、電源、RF レイアウト](/ja/articles/rk3576-sdio-wifi-hardware/)
