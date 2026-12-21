---
title: RK3588のイーサネット ハードウェア:GMAC、PHYおよびクロック方向
description: RK3588のイーサネット ハードウェア:GMAC、PHYおよびクロック方向。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588のイーサネット ハードウェア:GMAC、PHYおよびクロック方向。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-gmac-hardware-design
slug: rk3588-gmac-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p171.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588のイーサネット ハードウェア:GMAC、PHYおよびクロック方向

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3 (2023-02-13)、EN**・§2.3.10;3.4§.19

## レベルとクロックソースを選択 {#choose-levels-and-clock-source}

GMAC2本は、外部のRGMII/RMII PHYに接続します。 GMAC0はVCCIO3を1.8Vだけ使用しました;GMAC1は固定1.8Vの供給を維持している間1.8V/3.3VでVCCIO5を使用します。 RMII 50MHz入力/出力構成は、MACとPHYの間で2つのドライバを避ける必要があります。

## 遅延および終了を別々に検証 {#validate-delay-and-termination-separately}

SoCでTX上で0Ωをリザーブし、PHYと1.5〜1.8kΩ MDIOプルアップでRXで22Ω使用。 PHY内部遅延、PCB遅延、BSP構成を一緒に確認して、二重補償を回避します。 速度をテストして下さい、方向性方向の交通を支えましたり、間違いおよび回復をリセットして下さい。 RGMIIはねじれ止めの港ではなく、RJ45に直接接続できません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| RGMII インピーダンス | 50Ω±10% 単体 |
| TX/RXグループを時計に | <120mil> |
| トレイトの長さ | <5インチ |
| MDIOの引き込み | 1.5–1.8kΩ |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588のイーサネット ハードウェア:GMAC、PHYおよびクロック方向・ 2-175](/assets/rk3588-hardware-series/rk3588-en-p171.webp)](/assets/rk3588-hardware-series/rk3588-en-p171.webp)

オリジナル・PDF 171・2-175

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 オーディオハードウェア:I2S、PDM、マイク配列](/ja/articles/rk3588-audio-hardware-design/)
- [RK3588 GPIOとSARADC:ドメインとボタン入力](/ja/articles/rk3588-gpio-saradc-hardware/)
