---
title: RK3588カメラ:CSI、D/C PHYおよびCIFの計画
description: RK3588カメラ:CSI、D/C PHY、CIFの計画。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588カメラ:CSI、D/C PHY、CIFの計画。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-camera-hardware-design
slug: rk3588-camera-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p118.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588カメラ:CSI、D/C PHYおよびCIFの計画

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.3.7.1–2.3.7.3;§3.4.12;§3.4.24

## センサーとPHYによるアソケート {#allocate-by-sensor-and-phy}

ガイドは、専用のMIPI DPHY CSI RXを好む。 2つのインターフェイスのそれぞれは、正しいクロックで4レーンまたは2レーングループをサポートしています。 D/C のコンボ PHYs に付加的なモード制限があります; 予備ピンは任意組合せを許可しません。 コネクターを選ぶ前にセンサーのフォーマット、率、力、調整、MCLKおよびI2Cを点検して下さい。

## CIFレベルとシステム検証 {#cif-levels-and-system-validation}

CIF は VCCIO5/VCCIO6 に及びます; 供給は I2C の引きups を含むセンサー IO と、一致しなければなりません。 MIPI 配線は BSP センサー サポートを確立しません: ドライバー、デバイスツリー、ISP 構成はまだ必要です。 スタートは1つのストリームで、ターゲットマルチストリームモード、持続的な操作、フレームをドロップし、クロックの安定性と温度を検証します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| 専用 DPHY RX ソースレート | 2.5Gbps/車線 |
| DPHY ターゲット インピーダンス | 100Ω ±10%; フォールバック95Ω ±10% |
| DPHY ペア/クロックデータ不一致 | <6mil/<12mil> |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588カメラ:CSI、D/C PHY、CIFの計画・2-110](/assets/rk3588-hardware-series/rk3588-en-p118.webp)](/assets/rk3588-hardware-series/rk3588-en-p118.webp)

オリジナル・PDF 118・2-110

[![RK3588カメラ:CSI、D/C PHY、CIF計画・2-117](/assets/rk3588-hardware-series/rk3588-en-p124.webp)](/assets/rk3588-hardware-series/rk3588-en-p124.webp)

オリジナル・PDF 124・2-117

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 PCIe:車線、参照時計および供給](/ja/articles/rk3588-pcie-hardware-design/)
- [RK3588 HDMI RX: キャプチャ入力、CEC、DDC レベル](/ja/articles/rk3588-hdmi-rx-hardware-design/)
