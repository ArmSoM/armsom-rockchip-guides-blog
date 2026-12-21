---
title: RK3588 PCIe:車線、参照時計および供給
description: RK3588 PCIe:車線、参照時計および供給。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588 PCIe:車線、参照時計および供給。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-pcie-hardware-design
slug: rk3588-pcie-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p106.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 PCIe:車線、参照時計および供給

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.3.6;§2.2.2.16;§3.4.5–3.4.6

## コントローラー機能は独立した港の計算ではないです {#controller-capability-is-not-independent-port-count}

共有リソースを持つ2つのPCIe3 PHYと3 PCIe2コンボPHYsに5つのコントローラーマップ。 独立したリンクとしてx4、x2、およびx1のすべての幅を加えないで下さい。 PCIe3 REFCLK は入力専用で、迎合的な HCSL が必要です。 PCIe2 REFCLK は、入力/出力とデフォルトをサポートし、エンドポイントに出力します。 ROMはPCIe SSDから直接起動しません。

## 制御ピンとパワーのレビュー {#review-control-pins-and-power}

PCIe2 CLKREQn/WAKEn は、同じ Mx グループから関数ピンを必要とする。 PERSTnはGPIOを使うかもしれませんが、その専用の関数はグループと一致しなければなりません。 標準的なスロット制御は3.3Vです;実際のIOのドメインに翻訳します。 PCIe3ポートは、アクティブにしても供給が必要です。 デバイスの存在だけでなく、冷間列挙、ターゲット速度、睡眠および長い転送をテストして下さい。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| PCIeデータインピーダンス | 85Ω ±10% |
| REFCLKインピーダンス | 100Ω ±10% |
| PCIe2/PCIe3 カップリング | 100nF/220nF;±20% |
| データ/REFCLK の修理 | <6mil/<12mil> |
| 全長/ビアス | <6in/推薦された≤2 |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 PCIe:車線、参照時計および供給 · 2-96](/assets/rk3588-hardware-series/rk3588-en-p106.webp)](/assets/rk3588-hardware-series/rk3588-en-p106.webp)

オリジナル・PDF 106・2-96

[![RK3588 PCIe:車線、参照時計および供給 · 2-99](/assets/rk3588-hardware-series/rk3588-en-p112.webp)](/assets/rk3588-hardware-series/rk3588-en-p112.webp)

オリジナル・PDF 112・2-99

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 SATA: 3つのコントローラーと共有PHY](/ja/articles/rk3588-sata-hardware-design/)
- [RK3588カメラ:CSI、D/C PHY、CIF計画](/ja/articles/rk3588-camera-hardware-design/)
