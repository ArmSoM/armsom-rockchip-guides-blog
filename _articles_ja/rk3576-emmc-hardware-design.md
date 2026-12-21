---
title: RK3576 eMMCのハードウェア:供給、引き込みおよびHS400のrouting
description: RK3576 eMMCのハードウェア:供給、プルアップおよびHS400のルーティング。 回路、PCBのルーティングおよび検証は、CM5およびSige5開発リンクとチェックします。
excerpt: RK3576 eMMCのハードウェア:供給、プルアップおよびHS400のルーティング。 回路、PCBのルーティングおよび検証は、CM5およびSige5開発リンクとチェックします。
translation_key: rk3576-emmc-hardware-design
slug: rk3576-emmc-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p39.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 eMMCのハードウェア:供給、引き込みおよびHS400のrouting

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** ·§2.1.8;eMMC PCB

## 完全なブートストレージリンクを計画する {#plan-the-complete-boot-storage-link}

RK3576 支援サービス eMMC 5.1、5.0、4.51および4.41、を含む HS400ES, HS400, HS200 とりあえず DDR50 . . . コントローラーは、そのモードでメモリ部分とPCBを検証するのではなく、単独でサポートします。 部品、積込み機、IO供給およびルーティングを選択し、交渉された操作を確認します。 eMMC ピンをシェアする FSPI0 ;これらは、同じピンを同時に占有できる独立したブートインターフェイスではありません。

## CMD、D0を扱い、別に調節して下さい {#treat-cmd-d0-and-reset-separately}

VCCIO0は1.8Vで固定されています。 独自の仕様とシーケンスに応じてメモリコアとIOサプライを接続します。 CMDは外部10kΩのプルアップが必要です。 D0 で 10kΩ プルアップを準備します。他のデータラインは、参照内の内部プルアップを使用します。 SOC付近のCLK 0Ω抵抗器を置き、装置で10pFを予約します。 本体のSTRB 0Ω付近に設置し、47kΩのプルダウンを予約します。 GPIO制御リセットは、デバイスで100nFを保持します。 GPIO がなければ、RST_n はプルアップを要求します。

## ルーティングレビューから検証まで {#from-routing-review-to-validation}

下の制約を適用し、レイヤー変更時にグラウンドリターンパスを保存します。 中断された力の後で風邪のブート、支えられた読み書き、再開および回復を点検して下さい。 部分、実際のバスモード、イメージ版および間違いを記録して下さい。 低い頻度での操作は、供給および信号積分点検のための代りではなく診断手掛かりです。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| Z | 50Ω ±10% |
| CLK ↔ データ | <120mil> |
| トレイトの長さ | <3.5inch> |
| エアギャップ | ≥2W |
| カウントで推奨 | ≤2 |
| 経由GND | ≤30mil |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 eMMC ハードウェア: 供給、プルアップ、HS400 ルーティング・2-18](/assets/rk3576-hardware-series-2/rk3576-en-p39.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p39.webp)

オリジナル・PDF 39・2-18

[![RK3576 eMMCハードウェア:供給、プルアップ、HS400ルーティング・2-19](/assets/rk3576-hardware-series-2/rk3576-en-p40.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p40.webp)

オリジナル・PDF 40・2-19

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 UFS ハードウェア: デバイスの互換性、シーケンス、および差動ルーティング](/ja/articles/rk3576-ufs-hardware-design/)
