---
title: RK3588およびRK806:単一および二重PMIC力木
description: RK3588とRK806:シングルとデュアルPMICパワーツリー。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588とRK806:シングルとデュアルPMICパワーツリー。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-rk806-pmic-design
slug: rk3588-rk806-pmic-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p80.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588およびRK806:単一および二重PMIC力木

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.2.3–2.2.5

## 完全な参照を選択 {#select-the-complete-reference}

RK806-2とRK806-1のデュアルプラス外部供給は、異なるアーキテクチャであり、一つのチップが削除された設計ではありません。 出力割り当て、デフォルト、シーケンシング、制御バス、睡眠およびリセットを一緒に移行します。 PMIC 2.7-5.5V入力はArmSoMボードの入力仕様ではありません。

## 同期とレイアウト {#synchronization-and-layout}

EXT_ENはマスター/スレーブを割り当てます; SYNC/SYNC_CLKは示されるように接続されるVDC/PWRON/RESETとデュアル デザインを同期させます。 シングルPMICは、SYNC/SYNC_CLKでマスターモードを使用します。 電流の高いパスとコンデンサーの接地ループを優先し、熱濃度を管理します。 温度を一定に保つことで、最大電流は連続定格ではありません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| RK806入力 | 2.7–5.5V |
| パッケージ | 7×7mm QFN68 |
| デュアルリファレンス | RK806-2 |
| シングルリファレンス | RK806-1 +外部供給 |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588とRK806:シングルとデュアルPMICパワーツリー·2-60](/assets/rk3588-hardware-series/rk3588-en-p80.webp)](/assets/rk3588-hardware-series/rk3588-en-p80.webp)

オリジナル・PDF 80・2-60

[![RK3588とRK806:シングルとデュアルPMICパワーツリー・2-63](/assets/rk3588-hardware-series/rk3588-en-p83.webp)](/assets/rk3588-hardware-series/rk3588-en-p83.webp)

オリジナル・PDF 83・2-63

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 電源シーケンシング:RESETn,S0/S3](/ja/articles/rk3588-power-sequencing-design/)
- [RK3588 DDR回路:LPDDR4/4X/5および容量](/ja/articles/rk3588-ddr-circuit-design/)
