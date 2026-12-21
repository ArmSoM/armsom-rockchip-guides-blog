---
title: RK3576 GPIOとSARADC:電圧ドメイン、バックパワー、キーセンシング
description: RK3576 GPIOとSARADC:電圧ドメイン、バックパワー、キーセンシング。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
excerpt: RK3576 GPIOとSARADC:電圧ドメイン、バックパワー、キーセンシング。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
translation_key: rk3576-gpio-saradc-hardware
slug: rk3576-gpio-saradc-hardware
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p86.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 GPIOとSARADC:電圧ドメイン、バックパワー、キーセンシング

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1.11; §2.3.2

## GPIO の電圧は全ドメインに属します {#gpio-voltage-belongs-to-the-entire-domain}

PMUIO0 とりあえず VCCIO0 固定されます 1.8V. VCCIO7 利用条件 1.2V UFS および その他 1.8V ガイドごとに。 PMUIO1 とりあえず VCCIO1 -6サポート 1.8/ 3.3V . . . 1つのピンの機能を変更しても、同じドメインに異なる電圧の他のピンを与えません。 サブウェイス_u/_d/_z はプルアップ、プルダウン、ハイインピーダンスを記述します。 ブートプロービングやスリープ状態もチェックします。

## オフとスタンバイ状態のバックパワーを防止 {#prevent-back-power-in-off-and-standby-states}

ガイドは、コア電源オフとIOがまだ電源をOFFするだけでなく、コアとIOの両方がオフ時にフェイルセーフな入力をサポートしています。 動力を与えられた周辺機器は、高レベルを動力とする非電力ドメインに駆動してはならない。 プルアップ所有権を見直し、注文と分離を一緒に有効化します。 ピンドライブの強度を1つだけ推測するのではなく、GPIOごとにチェックします。

## SARADCキーとブートロール {#saradc-keys-and-boot-roles}

SARADCは12bit、最大1MS/s、8 0-1.8V入力を提供します。 IN0はブート構成を機能します。 IN1の回復はボタンなしで10kΩ、1%のプルアップを必要とします。 推奨キーの間隔は、300カウントを超えるか、132mVを1nFフィルタリングで使用できます。 参照の保護はコネクター→ESD→100Ω→1nF→の破片です。 3.3V信号をADCに直接接続しないでください。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| SARADC | 12ビット; 0–1.8V |
| IN1の引き | 10kΩ ±1% |
| キーレベルの分離 | >300 カウント/>132mV |
| フィルター コンデンサー | 1nFの |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 GPIOとSARADC:電圧ドメイン、バックパワー、キーセンシング・・・ 2-61](/assets/rk3576-hardware-series-2/rk3576-en-p86.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p86.webp)

オリジナル・PDF 86・2-61

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 イーサネット ハードウェア: RGMII 遅延、PHY クロックおよび保護](/ja/articles/rk3576-gmac-hardware-design/)
- [RK3576 制御インターフェース: UART、I2C/I3C、SPI、CAN、PWM](/ja/articles/rk3576-industrial-control-interfaces/)
