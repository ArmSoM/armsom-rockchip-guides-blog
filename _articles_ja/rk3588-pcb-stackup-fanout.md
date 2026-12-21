---
title: RK3588の積み重ねおよびfanout:HDIは穴を通してversusをversus
description: RK3588の積み重ねおよびfanout:HDIは穴を通してversusをversus。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588の積み重ねおよびfanout:HDIは穴を通してversusをversus。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-pcb-stackup-fanout
slug: rk3588-pcb-stackup-fanout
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
image: /assets/rk3588-hardware-series/rk3588-en-p184.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588の積み重ねおよびfanout:HDIは穴を通してversusをversus

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3 (2023-02-13)、EN**・§3.1;§3.2

## レイヤーカウントは決定だけではありません {#layer-count-is-not-the-only-decision}

ガイドは10層の第一次HDI、10層の第2注文HDIおよび8層PSTを写し出します。 スタックは、レイヤー数に合わせるのではなく、シングルエンド/差分インピーダンス、パス、銅、製造およびコストを満足させる必要があります。 信号の横の好ましい地面は、隣接した信号層のカップリングを制御し、対称性を保持します。 素材や厚さの変更後に、ファクショナーでジオメトリを再計算します。

## 製造への情熱を想起させる {#relate-fanout-to-fabrication}

外側の2つのボール列は、4milエスケープトを記述します。チャンネル全体に普遍的なインピーダンス幅ではありません。 ビア、アンチパッド、電源接続、DDRテンプレートをチェックします。 AIM7/LM7 キャリアは、SoC BGA エスケープの生成ではなく、モジュール コネクタまたは LGA パッドを使用します。モジュール アセンブリおよび接続文書からプロセスを導きます。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| リファレンス・スタッカップ | 10層HDI; 8層PST |
| 板厚例 | 1.6mm |
| ローカルエスケープの外列 | 4milの |
| ルーティング長さスコープ | PCB +ビア+パッケージ |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588の積み重ねおよびfanout:HDIは穴を通る/3-1をversus](/assets/rk3588-hardware-series/rk3588-en-p184.webp)](/assets/rk3588-hardware-series/rk3588-en-p184.webp)

オリジナル・PDF 184・3-1

[![RK3588の積み重ねおよびfanout:HDIは穴を通る・3-5をversus](/assets/rk3588-hardware-series/rk3588-en-p186.webp)](/assets/rk3588-hardware-series/rk3588-en-p186.webp)

オリジナル・PDF 186・3-5

[![RK3588の積み重ねおよびfanout:HDIは穴を通る・3-9をversus](/assets/rk3588-hardware-series/rk3588-en-p188.webp)](/assets/rk3588-hardware-series/rk3588-en-p188.webp)

オリジナル・PDF 188・3-9

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 UART, SPI, CAN, I2C, PWM割り当て](/ja/articles/rk3588-serial-control-hardware/)
- [RK3588 高速基板: 8GT/s を超えるパッドとビア](/ja/articles/rk3588-high-speed-pcb-review/)
