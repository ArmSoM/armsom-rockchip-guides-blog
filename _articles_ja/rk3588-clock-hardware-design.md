---
title: RK3588クロック:24MHz、32kHzおよびレイアウト
description: RK3588クロック:24MHz、32kHzおよびレイアウト。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588クロック:24MHz、32kHzおよびレイアウト。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-clock-hardware-design
slug: rk3588-clock-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p27.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588クロック:24MHz、32kHzおよびレイアウト

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.1.1;3.4§1

## 結晶へのマッチの負荷 {#match-load-to-the-crystal}

XOUT24M の 22Ω はドライブを制限します; 任意に XOUT24M と XIN24M 間の 510kΩを変えないで下さい。 水晶CLは12pFを超過してはならない。 説明18pFは参照の水晶に特異的です;C0G/NP0および4パッドの水晶を使用して好ましくCLおよび寄生虫からの実質の負荷を定める。 プローブキャパシタンスも振動に影響します。

## ウェイクアップとPCBを一緒にレビュー {#review-wake-up-and-pcb-together}

24MHzを停止する前に、ウェイクソースの依存関係を確認してください。 低電力パスは、PMU_PVTMまたは外部32.768kHzおよび関連するPMUIO1/2 IOウェイクアップを使用します。 可能な限り同じ側にSoCの近くにクリスタルを配置します。他の信号を水晶/XIN/XOUTの投影から保ち、隣接した地面とステッチガードグラウンドを200〜300milごとに維持します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| 24MHzの許容 | ≤20ppm |
| 32.768kHzの許容 | ±30ppmの |
| 32kHzの義務周期 | 45–55% |
| 32kHzの広さ | 0.7×VDD ... VDD = PMUIO1 |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588クロック:24MHz、32kHzとレイアウト・2-1](/assets/rk3588-hardware-series/rk3588-en-p27.webp)](/assets/rk3588-hardware-series/rk3588-en-p27.webp)

オリジナル・PDF 27・2-1

[![RK3588クロック:24MHz、32kHzとレイアウト・3-43](/assets/rk3588-hardware-series/rk3588-en-p211.webp)](/assets/rk3588-hardware-series/rk3588-en-p211.webp)

オリジナル・PDF 211・3-43

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 エッジ AI ハードウェア: ワークロードから検証まで](/ja/articles/rk3588-edge-ai-hardware-design/)
- [RK3588 リセット、 watchdog および熱保護](/ja/articles/rk3588-reset-watchdog-hardware/)
