---
title: 'RK3588 eMMC: クロック、プルアップ、ストロボ'
description: RK3588 eMMC:クロック、プルアップ、ストロボ。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588 eMMC:クロック、プルアップ、ストロボ。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-emmc-hardware-design
slug: rk3588-emmc-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p45.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 eMMC: クロック、プルアップ、ストロボ

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.1.8;3.4§.14

## V1.3クロック接続を適用 {#apply-the-v13-clock-connection}

表2-5は、RK3588と10pFでCLKで0Ωを0点に置き、eMMCで地面に接地します。 D0 および CMD は外部 10kΩ のプルアップを使用します。他のデータは内部のプルアップを使用します。 ストロボは装置で0Ω、予約済み47kΩのプルダウンを取得します。 ひとつのテンプレートを全ての信号に当てはめないでください。コンポーネントの場所の問題。

## 供給とモードの検証 {#validate-supplies-and-mode}

EMMCIOとデバイスデュアルサプライは異なる懸念事項です。正確な部品のためにシーケンシングデバイスを確認します。 サポートリストとLoader/BSPバージョンを確認し、ターゲットモード、コールドブート、持続的な転送とパワーロス回復をテストします。 AIM7/LM7 eMMCはモジュールにあります;取り替えか外的なアクセスはSoCのデッサンからの不本性モジュールの文書に、従わなければなりません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| CLK | SoCでの0Ω、eMMCの10pF |
| D0 / CMD | 10kΩプルアップ |
| ストロボ | eMMCの0Ω; 予備47kΩのプルダウン |
| PCBのインピーダンス/長さ | 50Ω ±10%/<3.5in |
| クロックデータ不一致 | <120mil> |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 eMMC:クロック、プルアップ、ストロボ・・・2-21](/assets/rk3588-hardware-series/rk3588-en-p45.webp)](/assets/rk3588-hardware-series/rk3588-en-p45.webp)

オリジナル・PDF 45・2-21

[![RK3588 eMMC:クロック、プルアップ、ストロボ・・・2-22](/assets/rk3588-hardware-series/rk3588-en-p46.webp)](/assets/rk3588-hardware-series/rk3588-en-p46.webp)

オリジナル・PDF 46・2-22

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 DDRルーティング:長さと遅延マッチング](/ja/articles/rk3588-ddr-pcb-routing/)
- [RK3588 FSPI フラッシュ: 起動, 供給とマッチング](/ja/articles/rk3588-fspi-boot-hardware/)
