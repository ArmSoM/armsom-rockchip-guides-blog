---
title: RK3576 HDMIハードウェア:FRL/TMDS、DDCレベルおよび保護
description: RK3576 HDMIハードウェア:FRL/TMDS、DDCレベルおよび保護。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
excerpt: RK3576 HDMIハードウェア:FRL/TMDS、DDCレベルおよび保護。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
translation_key: rk3576-hdmi-hardware-design
slug: rk3576-hdmi-hardware-design
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- ハードウェア設計
- CM5
- Sige5
image: /assets/rk3576-hardware-series-2/rk3576-en-p110.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 HDMIハードウェア:FRL/TMDS、DDCレベルおよび保護

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** ·§2.3.8.1;HDMI PCB

## 共有 PHY および出力モード {#shared-phy-and-output-modes}

HDMI と eDP は PHY を共有しているため、両方のモードを同時に提供できません。 HDMI 2.1 は FRL を使用します。低バージョンの互換性はTMDS を使用します。 8.2kΩ、1% HDMI/EDP_TX_REXT抵抗器をSOC付近に任意の値の変更なしで接地させます。 別のHDMIの破片の直接関係をコピーするのではなく、220nFチャネルのカップリングを使用して下さい。

## TMDSバイアスとDDC保護 {#tmds-bias-and-ddc-protection}

HDMI_TX_ON_Hは、参照MOS/590Ωのバイアスネットワークを制御する、TMDSのFRLおよび高いのために低いです。 外部タイプAとオンボード受信機は異なります。RK628Fのオンボードの簡素化は、外部コネクタテンプレートではありません。 DDCは5Vを、SoC IOが5Vの許容範囲ではありません。 レベルシフトと逆電流保護を維持します。 CEC/HPD ドメインと漏れを確認してください。

## 完全なチャネルを検証 {#validate-the-complete-channel}

コネクターの供給の参照はコネクターの1μFの4.8-5.3Vです。 高速ESDキャパシタンスは、最大0.2pF、ガイド内の1pFで使用している他の信号です。 地上および短段を保管し、590Ωパッドの下の参照の処置に続いて下さい。 ヒートプラグ、複数のケーブル/ディスプレイ、モード変更、およびウェイクアップを1つのライト表示を受け入れるのではなくテストします。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| ツディフ | 100Ω ±10% |
| 対外ミスマッチ | <6mil> |
| 対面ミスマッチ | <480mil> |
| トレイトの長さ | <4inch の |
| AC | 220nF ±20% |
| エアギャップ | ≥7W |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 HDMIハードウェア:FRL/TMDS、DDCレベルおよび保護・2-107](/assets/rk3576-hardware-series-2/rk3576-en-p110.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p110.webp)

オリジナル・PDF 110・2-107

[![RK3576 HDMIハードウェア:FRL/TMDS、DDCレベルおよび保護・2-113](/assets/rk3576-hardware-series-2/rk3576-en-p113.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p113.webp)

オリジナル・PDF 113・2-113

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 ディスプレイ ハードウェア: MIPI、RGB、バックライト、タッチ パワー](/ja/articles/rk3576-display-panel-hardware/)
- [RK3576 DP/eDP 設計: PHY 割り当て、AUX およびカップリングの不一致](/ja/articles/rk3576-dp-edp-hardware-design/)
