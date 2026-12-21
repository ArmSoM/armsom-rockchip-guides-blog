---
title: RK3588 DDRルーティング:長さと遅延マッチング
description: RK3588 DDRルーティング:長さと遅延マッチング。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588 DDRルーティング:長さと遅延マッチング。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-ddr-pcb-routing
slug: rk3588-ddr-pcb-routing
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
image: /assets/rk3588-hardware-series/rk3588-en-p262.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 DDRルーティング:長さと遅延マッチング

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3 (2023-02-13)、EN**・§3.4.3

## スタックアップのルールを選択してください {#choose-rules-for-the-stackup}

テンレイヤーHDIはLPDDR5に好まれ、使用されます。 内部層信号は長さの一致を使用します;8層のスルーホールLPDDR4/4Xは表面、内部の層、ビアスおよびパッケージの伝搬が異なっているので遅れの一致を必要とします。 16psは16milではありません。変換は材料によって異なります。 テンプレート、メモリ、DDRファームウェアのバージョンを一緒に記録します。

## バイトグループ制約をエンコード {#encode-byte-group-constraints}

LPDDR5テーブル3-13は、DQ/DMをバイト≤25mil内のDQS / WCLKに与え、CLKの≤40milにアドレス/制御、および逆ペア≦5mil。 横層LPDDR4Xテーブル3-16は、バイト内の≦16psとペア内の≤1psを提供します。 トレーニングログ、ターゲット周波数のストレス、温度、および繰り返しコールドブートを検証します。 1つのブートはマージンを確立しません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| LPDDR5 DQ/DMインピーダンス | 40Ω ±10% |
| LPDDR5アドレス/制御 | 40–50Ω ±10% |
| LPDDR5の差動ターゲット | 80Ω±10%; ソースフォールバック 90Ω±10% |
| 8層LPDDR4Xバイトミスマッチ | ≤16ps |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 DDRルーティング:長さと遅延マッチング・3-131](/assets/rk3588-hardware-series/rk3588-en-p262.webp)](/assets/rk3588-hardware-series/rk3588-en-p262.webp)

オリジナル・PDF 262・3131

[![RK3588 DDRルーティング:長さと遅延マッチング・テーブル:3-13](/assets/rk3588-hardware-series/rk3588-en-p260.webp)](/assets/rk3588-hardware-series/rk3588-en-p260.webp)

英語オリジナル・PDF 260・テーブル:3-13

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 DDR回路:LPDDR4/4X/5および容量](/ja/articles/rk3588-ddr-circuit-design/)
- [RK3588 eMMC:時計、プルアップ、ストロボ](/ja/articles/rk3588-emmc-hardware-design/)
