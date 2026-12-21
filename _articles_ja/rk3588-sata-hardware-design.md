---
title: 'RK3588 SATA: 3つのコントローラーおよび共有PHYs'
description: 'RK3588 SATA: 3つのコントローラーおよび共有PHYs。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
excerpt: 'RK3588 SATA: 3つのコントローラーおよび共有PHYs。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
translation_key: rk3588-sata-hardware-design
slug: rk3588-sata-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p102.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 SATA: 3つのコントローラーおよび共有PHYs

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.3.5;§3.4.9

## 最初に mux の行列を引く {#draw-the-mux-matrix-first}

SATA0/1/2はPCIeと共有されるPIPE_PHY0/1/2を使用します;PHY2はまたUSB3 HOST2を伴います。 ガイドは、1.5/3/6Gbps とポートの乗数をリストします。, すべてのArmSoMボード上の 3 つの露出した SATA ポートまたはすべての添付デバイスのための完全な帯域幅. ソフトウェアおよびコネクターの割り当ての前に港を選んで下さい。

## 信号を検証し、電源を別々に駆動 {#validate-signals-and-drive-power-separately}

リファレンスは、TXとRXの両方で10nFを使用し、できれば0201;PCIeコンデンサをコピーしないでください。 SATA_CP_DET、MP_SWITCHおよびCP_PODは共有された制御資源です、従って熱プラグはdeliberateの設計を要求します。 供給およびテスト ドライブは外的な流れを回します; 支えられた記述、間違い、熱プラグおよび力の損失の回復を点検して下さい。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| SATAカップリング | 10nF ±20%;TXおよびRX |
| 差分ターゲット | 100Ω±10%; ソースフォールバック 90Ω±10% |
| 全長/イントラペア | <6in / <6mil> |
| カウントで推奨 | 推奨 ≤2 |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 SATA: 3つのコントローラーおよび共有PHYs · 2-94](/assets/rk3588-hardware-series/rk3588-en-p102.webp)](/assets/rk3588-hardware-series/rk3588-en-p102.webp)

オリジナル・PDF 102・2-94

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 USBとタイプC:コントローラ、PHY、回復](/ja/articles/rk3588-usb-typec-hardware-design/)
- [RK3588 PCIe:車線、参照時計および供給](/ja/articles/rk3588-pcie-hardware-design/)
