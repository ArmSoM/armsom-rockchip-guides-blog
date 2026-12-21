---
title: 'RK3588 USB およびタイプ C: コントローラー、PHYs および回復'
description: 'RK3588 USB およびタイプ C: コントローラー、PHYs および回復。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
excerpt: 'RK3588 USB およびタイプ C: コントローラー、PHYs および回復。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
translation_key: rk3588-usb-typec-hardware-design
slug: rk3588-usb-typec-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p93.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 USB およびタイプ C: コントローラー、PHYs および回復

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.3.4; 3.4§.10–3.4.11

## ポートからコントローラーを区別 {#distinguish-controllers-from-ports}

SoCには、USB3 OTG、1 USB3 HOSTと2つのUSB2 HOSTコントローラーがあります。 スタンドアローンUSB3 HOSTは埋め込まれたUSB2を持っていませんし、完全な港のためのUSB2のホストの仲間を必要としません。 OTG0 USB2のダウンロードパスを保存します。 設計タイプC USB3/DPの配分、オリエンテーションおよび外的な制御一緒に。

## 電源ロールとフルチャネルを検証 {#validate-power-roles-and-the-full-channel}

USB3 HOST2はSATA/PCIeでリソースを共有します。同時に3つすべてをカウントしません。 VBUS のソース/シンク ロール、バックパワー保護、コネクタ、ケーブルを確認します。 USB2回復を検証し、USB3の列挙、持続的な転送、ホットプラグ、およびType-Cの方向の両方。 キャリアの長さの予算はモジュールおよびコネクターを含んでいます。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| USB2の差動 | 90Ω ±10%; 対外 <20mil |
| USB3の差動 | 90Ω ±10%; 対外 <6mil |
| USB3の長さ/ビアス | <6in; 推奨 ≤2 |
| USB3 ESDのキャパシタンス | カートンのサイズ:≤2pF |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 USBとタイプC:コントローラ、PHY、回復・2-74](/assets/rk3588-hardware-series/rk3588-en-p93.webp)](/assets/rk3588-hardware-series/rk3588-en-p93.webp)

オリジナル・PDF 93・2-74

[![RK3588 USBとタイプC:コントローラ、PHY、回復・2-82](/assets/rk3588-hardware-series/rk3588-en-p96.webp)](/assets/rk3588-hardware-series/rk3588-en-p96.webp)

オリジナル・PDF 96・2-82

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 SDMMCおよびSDIO Wi-Fi:電圧切替と保護](/ja/articles/rk3588-sdmmc-sdio-wifi-design/)
- [RK3588 SATA: 3つのコントローラーと共有PHY](/ja/articles/rk3588-sata-hardware-design/)
