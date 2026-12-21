---
title: RK3588 HDMI TX:FRL、TMDSおよび互換性回路
description: RK3588 HDMI TX:FRL、TMDSおよび互換性回路。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588 HDMI TX:FRL、TMDSおよび互換性回路。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-hdmi-tx-hardware-design
slug: rk3588-hdmi-tx-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p138.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 HDMI TX:FRL、TMDSおよび互換性回路

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.3.8.1;§3.4.8

## FRLとTMDSは異なる回路の状態を必要とします {#frl-and-tmds-need-different-circuit-states}

HDMI2.1はFRLを使用し、HDMI2.0と互換性がより早くTMDSを利用しています。 参照は220nFのカップリングおよびスイッチ バイアスを持っています;TMDSは受信機の偏差と590Ωを使用します。 MOS オフステートの動作とパラシティックキャパシタンスの問題。 作業画像は、制御回路を除去する正当化しません。 共有HDMI/eDP PHYsは、同時使用を制約します。

## 制御と高速パスを検証 {#validate-control-and-high-speed-paths}

REXTは8.2kΩ、1%です。 DDCは5Vの翻訳を必要とします。TX CECのリファレンスは27kΩを使用し、オフステートの漏洩に対する分離を使用します。 コネクター ピン 18 は 4.8–5.3V でなければなりません。 HDMI2.1 ESDの容量は0.2pFを超過しなければならなかった。 ホットプラグ、電源接続、複数のディスプレイ/ケーブルをテストします。 歴史のないサポートの不備なメモは、すべての現在のBSPではなく、このソースバージョンを記述します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| TXカップリング/バイアスリファレンス | 220nF/590Ω |
| REXT | 8.2kΩ ±1% |
| PCBの差動/長さ | 100Ω ±10%/<4in |
| ビアス/エアギャップ | 好まれる いいえ ビアス/≥7×の跡の幅 |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 HDMI TX:FRL、TMDS、互換性回路・2-139](/assets/rk3588-hardware-series/rk3588-en-p138.webp)](/assets/rk3588-hardware-series/rk3588-en-p138.webp)

オリジナル・PDF 138・2-139

[![RK3588 HDMI TX:FRL、TMDS、互換性回路・2-150](/assets/rk3588-hardware-series/rk3588-en-p144.webp)](/assets/rk3588-hardware-series/rk3588-en-p144.webp)

オリジナル・PDF 144・2-150

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 HDMI RX: キャプチャ入力、CEC、DDC レベル](/ja/articles/rk3588-hdmi-rx-hardware-design/)
- [RK3588 MIPI ディスプレイ: D-PHY, C-PHY, パネルの統合](/ja/articles/rk3588-mipi-display-hardware/)
