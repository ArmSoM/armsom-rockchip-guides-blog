---
title: 'RK3588 の電力シーケンシング: リセットおよび S0/S3'
description: 'RK3588 の電力シーケンシング: リセットと S0/S3. RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
excerpt: 'RK3588 の電力シーケンシング: リセットと S0/S3. RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
translation_key: rk3588-power-sequencing-design
slug: rk3588-power-sequencing-design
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
image: /assets/localized/figures/en/f72c6f61806e02f034c7.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 の電力シーケンシング: リセットおよび S0/S3

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.1.10.3;§2.2.1.2–2.2.1.3

## 明示的なシーケンスは優先的に取ります {#explicit-sequences-take-priority}

電圧優先の優先原則は、MIPI_D/C_PHY_VDD → 1.8V → 1.2Vなどの明示的な注文を置き換えません。 特定の電力ツリーを使用して、数値ソートではなく、特定の電力ツリーを使用します。 最終レールが固定された状態での修理中に再設定された≥1msを解放して下さい。 シャッターダウンでは、電源を外す前にリセットを主張します。

## 睡眠と後能力をテスト {#test-sleep-and-back-powering}

ドメインの固定1.8Vと選択可能な電圧ピンはS0またはS3の両方に所属しなければなりません。 USB、HDMI、外部コントローラーからバックアップパワーを点検し、冷間スタート、温暖なリセット、睡眠およびシャットダウンを測定します。 モジュールキャリアはモジュールの入力に従い、内部 SoC の供給を調節するのではなく条件を可能にします。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| リセットリリース | 最終的な柵の馬小屋の後の≥1ms |
| パワーダウン | リセットロー → 供給オフ |
| MIPI D/C リファレンス | 対決 → 1.8V → 1.2V |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 の電力シーケンシング: リセットと S0/S3 · 2-61](/assets/localized/figures/en/f72c6f61806e02f034c7.webp)](/assets/localized/figures/en/f72c6f61806e02f034c7.webp)

オリジナル・PDF 81・2-61

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 レール: 起動要件と未使用 PHYs](/ja/articles/rk3588-power-rail-planning/)
- [RK3588 と RK806: シングルとデュアル PMIC のパワーツリー](/ja/articles/rk3588-rk806-pmic-design/)
