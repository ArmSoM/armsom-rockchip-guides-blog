---
title: RK3576 SDカードおよびSDIO Wi-Fi:電圧切換え、力およびRFのレイアウト
description: RK3576 SDカードとSDIO Wi-Fi:電圧切替、電源およびRFレイアウト。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
excerpt: RK3576 SDカードとSDIO Wi-Fi:電圧切替、電源およびRFレイアウト。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
translation_key: rk3576-sdio-wifi-hardware
slug: rk3576-sdio-wifi-hardware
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p82.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 SDカードおよびSDIO Wi-Fi:電圧切換え、力およびRFのレイアウト

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.1;SDMMC/SDIO PCB;§3.5.25

## SDMMC1 の別のブート可能な SDMMC0 {#separate-boot-capable-sdmmc0-from-sdmmc1}

コントローラーは4ビットSDIO 3.0/MMC 4.51およびSDR104までの200MHzの時計を支えます。 SDMMC0はVCCIO1を使用し、起動することができます。 SDMMC1はVCCIO3またはVCCIO4を使用し、同じブートポートではありません。 カード供給は3.3Vにとどまります。 ネゴティエートSD 3.0スイッチングは、IO電圧を変更します。, ない1.8Vへのカード供給.

## 電源切替・インサート {#power-switching-and-insertion}

参照はD/CMD/CLKおよびDETNの100Ωの22Ωを使用します;SD 3.0の保護容量は1pFの下である必要があります。 ブートのプロービングはGPIO0_B6/PWRENを、従って逆転の負荷スイッチ制御を使用し、reinsertionのための排出を提供します。 DETNは低電力で高いインピーダンスになることができます。その外部プルアップが意図したウェイクスキームの常にオン供給を必要とするかどうかを判断します。

## Wi-Fi は RF およびピーク電流の検証も必要です {#wi-fi-also-needs-rf-and-peak-current-validation}

マッチモジュールVDDIO、32.768kHzのクロック電圧およびUART/PCMの方向。 DDR、HDMI、電源インダクタからモジュールを離れた状態に保ちます。 枝なしの50ΩのRFをルートし、マッチングコンポーネントを予約します。アンテナクリアランスはサプライヤーに従います。 実際のモジュールのピーク電流のサイズの供給、平均電流。 近くの高速周辺機器とレコードのスループット、損失、切断、および供給ドロップと一緒にエクササイズWi-Fi。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dmz dm dmb dmz dmz dj dmz dmz dm | 50Ω ±10% |
| CLK ↔ データ | <120mil> |
| トレイトの長さ | <4inch の |
| RF Zの | 50Ω ±10% |
| SD3 ESDの特長 | <1pF> |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 SDカードとSDIO Wi-Fi:電圧切替、電源、RFレイアウト・2-57](/assets/rk3576-hardware-series-2/rk3576-en-p82.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p82.webp)

オリジナル・PDF 82・2-57

[![RK3576 SDカードとSDIO Wi-Fi:電圧切替、電源、RFレイアウト・3-145](/assets/rk3576-hardware-series-2/rk3576-en-p250.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p250.webp)

オリジナル・PDF 250・3-145

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 FSPI ブート ハードウェア: NOR/NAND、電圧およびチップセレクトのデフォルト](/ja/articles/rk3576-fspi-boot-hardware/)
- [RK3576 PCIe 設計: ルートコンプレックス モード、共有 PHY、エンドポイント電源](/ja/articles/rk3576-pcie-hardware-design/)
