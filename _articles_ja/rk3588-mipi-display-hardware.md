---
title: 'RK3588 MIPI ディスプレイ: D-PHY、C-PHY、パネルの統合'
description: 'RK3588 MIPI ディスプレイ: D-PHY、C-PHY、パネルの統合。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
excerpt: 'RK3588 MIPI ディスプレイ: D-PHY、C-PHY、パネルの統合。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
translation_key: rk3588-mipi-display-hardware
slug: rk3588-mipi-display-hardware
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
image: /assets/rk3588-hardware-series/rk3588-en-p147.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 MIPI ディスプレイ: D-PHY、C-PHY、パネルの統合

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.3.8.2;3.4§.12;§3.4.23

## 設計車線およびtriosは別に分けます {#design-lanes-and-trios-separately}

2つのD/CコンボPHYsは、D-PHYまたはC-PHYの3つのA / B / Cトリオスに4つの2線のデータレーンを提供します。 同じ PHY の TX と RX は、D-PHY または C-PHY の両方を混合モードではなく使用しなければなりません。 配線前のパネルプロトコル、レーン/トライオカウントとタイミングをチェックします。

## 速度データ以上のパネル {#a-panel-needs-more-than-high-speed-data}

バックライトの電源を一致させて下さい、I2Cに有効になり、調整し、接触して下さいおよび中断された電圧および順序を移して下さい。 D-PHY の差動および C-PHY の単一エンドのインピーダンスは別の DRC の規則を要求します。 実際のBSPでパネルの初期化を検証し、明るさの遷移、スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/セーブ表示。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| D-PHY の源率 | 4.5Gbps/車線 |
| C-PHY の源率 | 5.7Gbps/trioの |
| C-PHYインピーダンス | 50Ω±10% 単体 |
| C-PHYイントラトリオ/インタートリオ | <6mil/<100mil> |
| C-PHYの長さ | <5インチ |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 MIPI ディスプレイ: D-PHY、C-PHY、パネルの統合・2-153](/assets/rk3588-hardware-series/rk3588-en-p147.webp)](/assets/rk3588-hardware-series/rk3588-en-p147.webp)

オリジナル・PDF 147・2-153

[![RK3588 MIPIディスプレイ:D-PHY、C-PHY、パネルの統合・ 3-166](/assets/rk3588-hardware-series/rk3588-en-p285.webp)](/assets/rk3588-hardware-series/rk3588-en-p285.webp)

オリジナル・PDF 285・3-166

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 HDMI TX:FRL,TMDS,互換性回路](/ja/articles/rk3588-hdmi-tx-hardware-design/)
- [RK3588 DPとeDP:共有PHY、AUXとカップリング](/ja/articles/rk3588-dp-edp-hardware-design/)
