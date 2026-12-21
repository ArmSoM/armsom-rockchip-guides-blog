---
title: RK3588 SDMMCおよびSDIO Wi-Fi:電圧切換えおよび保護
description: RK3588 SDMMCおよびSDIO Wi-Fi:電圧切換えおよび保護。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588 SDMMCおよびSDIO Wi-Fi:電圧切換えおよび保護。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-sdmmc-sdio-wifi-design
slug: rk3588-sdmmc-sdio-wifi-design
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- ハードウェア設計
- AIM7
- Sige7
- LM7
image: /assets/rk3588-hardware-series/rk3588-en-p88.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 SDMMCおよびSDIO Wi-Fi:電圧切換えおよび保護

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.3.1;3.4§.15–3.4.16;§3.4.21

## IO電圧からの分離されたカード力 {#separate-card-power-from-io-voltage}

SDカードVDDは3.3Vです。 VCCIO2をSD3.0の交渉の後で1.8Vに転換することは1.8Vにカード力を変えるという意味ではありません。 SDMMC/JTAG ブート選択も SDMMC_DET に依存します。 参照は、ソケットの近くでデータ/CMD/CLK、DETおよびデカップリングの100Ωの22Ωを使用して下さい。

## Wi-Fi は、時計と RF のレビューも必要です。 {#wi-fi-also-needs-clock-and-rf-review}

モジュール IO、UART/PCM の方向および 32.768kHz の広さを点検して下さい; アンテナ π の一致を予約して下さい。 モジュールの水晶ローディングを選んで下さい;ガイドはWi-Fiのための10ppm部屋温度の許容を与えます。 SD3.0 保護キャパシタンスは <1pF である必要があります、従ってESD の付加は任意にバスを荷を積む必要はなかったです。 接続、スループット、スリープ/スリープ/スリープ/パワーサイクルをテストします。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| SDカードVDD | 3.3V |
| SD3.0 ESDの容量 | <1pF> |
| SD2.0のみESDリファレンス | ≤9pF |
| データ/CMD/CLK;DET | 22Ω; 100Ω |
| PCBのインピーダンス/長さ | 50Ω ±10%/<4in |
| クロックデータ不一致 | <120mil> |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 SDMMCおよびSDIO Wi-Fi:電圧切換および保護 · 2-67](/assets/rk3588-hardware-series/rk3588-en-p88.webp)](/assets/rk3588-hardware-series/rk3588-en-p88.webp)

オリジナル・PDF 88・2-67

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 FSPI フラッシュ: 起動, 供給とマッチング](/ja/articles/rk3588-fspi-boot-hardware/)
- [RK3588 USBとタイプC:コントローラ、PHY、回復](/ja/articles/rk3588-usb-typec-hardware-design/)
