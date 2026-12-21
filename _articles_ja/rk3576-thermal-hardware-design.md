---
title: RK3576熱設計:熱抵抗、PCBの伝導および支えられた負荷
description: RK3576熱設計:熱抵抗、PCBの伝導および支えられた負荷。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
excerpt: RK3576熱設計:熱抵抗、PCBの伝導および支えられた負荷。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
translation_key: rk3576-thermal-hardware-design
slug: rk3576-thermal-hardware-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p254.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576熱設計:熱抵抗、PCBの伝導および支えられた負荷

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf**・第4章

## 耐熱性に定義された条件があります {#thermal-resistance-has-defined-conditions}

ヒートシンクなしで自然対流域のJEDEC 2S2Pボードのガイドレポートシミュレーション。 CM5、Sige5、カスタムエンクロージャは直接表現しません。θJA、θJB、θJC、および ANSIJTは異なるパスや特性条件を説明し、変更できません。 システム電力によるθJCをマルチプライすると、接合部から周囲温度上昇が生じることはありません。

## サーマルとパワーのレイアウトを組み合わせて最適化 {#optimize-thermal-and-power-layout-together}

参照 PMIC-to-SoC の間隔は 20–50mm のバランスをとる銅の損失および熱カップリングです。 パワー/グラウンド銅、熱ビアスとインターフェース材料はすべて熱路を形成します。金属板だけでは不十分です。 モジュールキャリアは、モジュールのメカニック、コンポーネントの高さ、マウントポイントを尊重し、サポートされていないコンポーネントの圧力を避けなければなりません。

## 記録の安定した状態および回転 {#record-steady-state-and-throttling}

CPU、NPU、ビデオおよび現実的な結合されたワークロードのための最終的なエンクロージャ、オリエンテーションおよび周囲温度を使用して下さい。 温度、頻度、力およびスループットを安定したまで時間に記録して下さい。 ショートピークは、持続的なパフォーマンスを確立しません。 ベンチマークの保護を阻害するのではなく、カーネルの熱管理を保持します。 新規ArmSoM測定は、こちらで請求されていません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| θJA(アット) | 15.84°C/W |
| θJB(オタク) | 6.96°C/W |
| θJC(日本) | 0.67°C/W |
| 公布工夫 | 0.031°C/W |
| PMIC-SoC リファレンス・スペーシング | 20–50mm |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576熱設計:熱抵抗、PCBの伝導および支えられた負荷・4-1](/assets/rk3576-hardware-series-2/rk3576-en-p254.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p254.webp)

オリジナル・PDF 254・4-1

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 パワー PCB および PDN: RK806S-5、フィードバックおよび高電流ループ](/ja/articles/rk3576-power-pcb-pdn-design/)
- [RK3576 ESD および EMI: コネクタの放電、リセット耐性および製造レビュー](/ja/articles/rk3576-esd-emi-reliability-design/)
