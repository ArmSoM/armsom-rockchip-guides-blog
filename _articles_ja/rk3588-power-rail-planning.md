---
title: 'RK3588の柵: 起動の条件および未使用PHYs'
description: 'RK3588 レール: 起動要件と未使用 PHYs. RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
excerpt: 'RK3588 レール: 起動要件と未使用 PHYs. RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
translation_key: rk3588-power-rail-planning
slug: rk3588-power-rail-planning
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
image: /assets/rk3588-hardware-series/rk3588-en-p68.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588の柵: 起動の条件および未使用PHYs

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.2.1;2§2.2.2

## 未使用機能は、非非破壊レールを禁止します {#unused-functions-do-not-imply-removable-rails}

表2-9はCPU、GPU、NPU、VDENC、DDR、PMU、SARADC、OTP、EMMCIO、VCCIO2、USB2 PHYおよびTYPEC0のための初期供給を要求します。 起動を記録し、実行し、睡眠、負荷、さざ波およびレールごとのdecoupling。 ソフトウェア電源ダウンは、初期供給要件を放棄しません。

## 特定のPHYをチェック {#check-the-particular-phy}

PCIe3.0ポートが使用される場合、両方のポートは0.75Vと1.8Vが必要です。 PCIe2.0 コロンボPHY ルールは変更できません。 MIPI CSIセクションは、0V75と0V9のピーク電流エントリを意図的に名前付けます。 これにより、ソースの問題が残されます。電圧を推測するのではなく、回路図や仕様に対して解決します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| PCIe3.0アナログのさざ波 | 0.75V: <20mV; 1.8V: <50mV |
| PCIe2.0アナログのさざ波 | 0.85V: <20mV; 1.8V: <50mV |
| PCIe3.0 1ポートアクティブ | 動力を与えられた港両方 |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 レール: 起動要件と未使用 PHYs · 2-49](/assets/rk3588-hardware-series/rk3588-en-p68.webp)](/assets/rk3588-hardware-series/rk3588-en-p68.webp)

英語オリジナル・PDF 68・2-49

[![RK3588レール:起動要件と未使用のPHYs・2-51](/assets/rk3588-hardware-series/rk3588-en-p70.webp)](/assets/rk3588-hardware-series/rk3588-en-p70.webp)

オリジナル・PDF 70・2-51

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 起動と回復: マスクローム, JTAG と UART](/ja/articles/rk3588-boot-debug-hardware/)
- [RK3588 電源シーケンシング:RESETn,S0/S3](/ja/articles/rk3588-power-sequencing-design/)
