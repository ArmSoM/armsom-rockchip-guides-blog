---
title: RK3588S GPIOとSARADC:ドメインとボタンの入力
description: RK3588S GPIOとSARADC:ドメインとボタン入力。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588S GPIOとSARADC:ドメインとボタン入力。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-gpio-saradc-hardware
slug: rk3588s-gpio-saradc-hardware
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- CM7s
- Sige7s
tags:
- RK3588S
- ハードウェア設計
- CM7s
- スカイプ7s
image: /assets/localized/figures/en/4089eeb956f322909b90.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S GPIOとSARADC:ドメインとボタンの入力

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.1.10;§2.3.2;§2.3.16

## 周辺機器を接続する前にドメインをチェック {#check-domains-before-connecting-peripherals}

PMUIO1、EMMCIOおよびVCCIO1は固定1.8Vです;PMUIO2、VCCIO2およびVCCIO4/5/6は1.8Vか3.3Vを選びます。 1.8Vのコンパニオンピンと選択可能なピンはS0/S3保持を混合してはならない。 一部のドメインの自動認識は、5V信号を許さない。

## ADCチャンネルがすべて無料でない {#not-all-adc-channels-are-free}

SARADCは12ビット、1MS/s、8つの入力が付いている0–1.8Vです;IN0_BOOTは熱心であり、IN1は10kΩの引き込みと回復を保ちます。 ボタンシリーズ抵抗器の前に使用済み入力とESDの近くで1nFを追加します。 ソースの ±35 キーコード/ 123mV 関係は 12 ビットの決断と不明確です; 想定された変換ではなく、実際のドライバーのスケーリングおよび測定電圧からしきい値を決定します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| SARADC | 12ビット; 1MS /秒; 0–1.8V |
| 定款入力 | IN0_BOOT;IN1の回復 |
| 入力フィルタ | 1nFの |
| 回復プルアップ | 10kΩ |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S GPIOとSARADC:ドメインとボタン入力・2-69](/assets/localized/figures/en/4089eeb956f322909b90.webp)](/assets/localized/figures/en/4089eeb956f322909b90.webp)

中国語オリジナル・PDF 81・2-69

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S イーサネット ハードウェア: GMAC、PHY およびクロックの方向](/ja/articles/rk3588s-gmac-hardware-design/)
- [RK3588S UART, SPI, CAN, I2C, PWM割り当て](/ja/articles/rk3588s-serial-control-hardware/)
