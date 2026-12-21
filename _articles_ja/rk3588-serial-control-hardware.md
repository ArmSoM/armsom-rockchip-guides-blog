---
title: RK3588 UART、SPI、CAN、I2C、PWMの割り当て
description: RK3588 UART、SPI、CAN、I2C、PWMの割り当て。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588 UART、SPI、CAN、I2C、PWMの割り当て。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-serial-control-hardware
slug: rk3588-serial-control-hardware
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
image: /assets/rk3588-hardware-series/rk3588-en-p177.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 UART、SPI、CAN、I2C、PWMの割り当て

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.3.11–2.3.15

## ミックスしないでください。 {#do-not-mix-mux-groups}

UART、SPI、CAN、I2C の M0/M1/M2 の場所は、追加の独立したコントローラーではなく、mux の選択です。 サポートされているシグナルグループを選択し、供給ドメインを確認します。 SPI2はPMICにデフォルトで割り当てられ、気にしないでよいです。 外部トランシーバーが必要です。 SoC TX/RXは差動バス線ではありません。

## ピンテーブルからプロトコルを別々に検証 {#verify-protocols-separately-from-pin-tables}

I2Cは2.2kΩ参照のプルアップ、バスのローディングおよび電圧のために調節しました;HDMI DDCは熱心です。 V1.3 は、CAN FD クレームではなく 1Mbps で CAN2.0B を記述します。 I2Cテーブルには、ドメインテーブルと矛盾するPMUIO3/4/5/6の名前が含まれています。 ピン設定の前に、実際のTRMと回路図に対してこれらを解決します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| UART/一般SPI | 10 / 5コントローラー |
| CAN ソーススコープ | 3つのコントローラー;CAN2.0B;1Mbps |
| I2C 参照 | 400Kbit/sまで;2.2kΩの引き込み |
| PWMのソースカウント | 4つのコントローラー×4チャネル |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 UART、SPI、CAN、I2C、PWMの割り当て・テーブル:2-50](/assets/rk3588-hardware-series/rk3588-en-p177.webp)](/assets/rk3588-hardware-series/rk3588-en-p177.webp)

英語オリジナル・PDF 177・テーブル:2-50

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 GPIOとSARADC:ドメインとボタン入力](/ja/articles/rk3588-gpio-saradc-hardware/)
- [RK3588 スタッキングとファンアウト:HDI 対ルーホール](/ja/articles/rk3588-pcb-stackup-fanout/)
