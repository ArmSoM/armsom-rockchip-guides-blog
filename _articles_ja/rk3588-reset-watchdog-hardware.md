---
title: RK3588のリセット、watchdogおよび熱保護
description: RK3588は、監視犬および熱保護を調節しました。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588は、監視犬および熱保護を調節しました。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-reset-watchdog-hardware
slug: rk3588-reset-watchdog-hardware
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
image: /assets/rk3588-hardware-series/rk3588-en-p29.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588のリセット、watchdogおよび熱保護

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.1.2;3.4§1

## 起動遅延とは、パルス幅が分離されます。 {#pulse-width-is-separate-from-startup-delay}

M31のNPOR_uは、低速で動作します。 ガイドは、24MHzの100サイクルを規定し、少なくとも4μs。 100/24MHz≈4.167μs、つまり4.000μsが不足しています。 ピンの周りに100nFを配置し、PMUIO1_1V8まで引きます。 最後のレールが安定した後、リセットを解放する前に≥1msを待ってから別の要件です。

## リセットネットワーク全体を有効にします {#validate-the-whole-reset-network}

RK806-1/2は起動の遅れの後でRESETBを解放します;操作の間にそれ低い引きか睡眠は力のシーケンシングを繰り返します。 watchdog と 7 つの TSADC 温度モジュールもリセット保護に参加します。 再設定、レール、UARTを一緒に観察します。 ボタン→ TVS→100Ω→フィルター→CPU/PMIC、DC/DC、金属コネクターおよび端から離れた残っていることを確認し。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| NPOR_u | M31;活動的な低い |
| 最小リセット | 100サイクル@24MHz ≈4.167μs |
| フィルター コンデンサー | スタンダード |
| プルアップ | PMUIO1_1V8 |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 リセット、 watchdog および熱保護 ・ 2-3](/assets/rk3588-hardware-series/rk3588-en-p29.webp)](/assets/rk3588-hardware-series/rk3588-en-p29.webp)

英語オリジナル・PDF 29・2-3

[![RK3588 リセット、 watchdog および熱保護 · 2-5](/assets/rk3588-hardware-series/rk3588-en-p30.webp)](/assets/rk3588-hardware-series/rk3588-en-p30.webp)

オリジナル・PDF 30・2-5

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588クロック:24MHz、32kHzとレイアウト](/ja/articles/rk3588-clock-hardware-design/)
- [RK3588 起動と回復: マスクローム, JTAG と UART](/ja/articles/rk3588-boot-debug-hardware/)
