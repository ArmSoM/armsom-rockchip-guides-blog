---
title: 'RK3576 PCBの積み重ねおよびfanout: 6/eight層および混合ピッチBGA'
description: 'RK3576 PCBの積み重ねおよびfanout: 6/eight層および混合ピッチBGA。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。'
excerpt: 'RK3576 PCBの積み重ねおよびfanout: 6/eight層および混合ピッチBGA。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。'
translation_key: rk3576-pcb-stackup-fanout
slug: rk3576-pcb-stackup-fanout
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p170.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 PCBの積み重ねおよびfanout: 6/eight層および混合ピッチBGA

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §3.1–3.2

## スタックアップは、あらゆるインピーダンスを満足させます {#make-the-stackup-satisfy-every-impedance}

ガイドは、すべての製品に必須の厚さが1つではなく、6層、擬似視層6層および8層の基準を提供します。 誘電、銅および層分布の対称性を保って下さい。 コンポーネントレイヤーと、電源横の地面に隣接するプレファ連続的な地面。 異なる製作材料または厚さの変更幅/ギャップ; スクリーンショットをコピーするのではなく、内部/アウターのシングルエンドおよび差分インピーダンスを再計算します。

## 混合されたピッチはローカル脱出のroutingを要求します {#mixed-pitch-requires-local-escape-routing}

RK3576は0.55/0.60/0.65mmのピッチが付いている698の球を備えています。 外側の2列と3分の部分は、少なくとも3.5milでローカルをエスケープすることができ、その後、インピーダンス制御幅に迅速に移行することができます。 定期的に内部を整理し、地面と電力の継続のために2〜4列ごとにチャネルを残します。 最小のエスケープ幅は、高速ルート全体への推奨ではありません。

## 製造と電気的レビューを組み合わせる {#combine-fabrication-and-electrical-reviews}

八層の基準は、トップGND-POWER-POWER/SIGNAL-GND-SIGNAL-GND-BOTTOM; 1.6mmおよび1ozで、その参照を記述します。 レイヤー数を単独で最小化するのではなく、実際の6層のコストとリターンパスの品質を比較します。 リリース前に、ドリル、はんだ・マスク橋、銅、および製作者とのインピーダンスを確認し、エスケープ・ビアスによって作られた平面首を検査します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| BGA | 698 ボール |
| ピッチ | 0.55 / 0.60 / 0.65mm |
| ローカルエスケープの幅 | ≥3.5mil |
| 参照層の計算 | 6/8層 |
| 参照の銅の重量 | 1オンス |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 PCBの積み重ねおよびfanout: 6/eight層および混合ピッチBGA・テーブル3-1](/assets/rk3576-hardware-series-2/rk3576-en-p170.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p170.webp)

オリジナル・PDF 170・テーブル3-1

[![RK3576 PCBの積み重ねおよびfanout: 6/eight層および混合ピッチBGA・3-3-3-4](/assets/rk3576-hardware-series-2/rk3576-en-p173.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p173.webp)

オリジナル・PDF 173・3-3・4

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 FlexBus および DSMC: FPGA、PSRAM およびパラレル ルーティング](/ja/articles/rk3576-flexbus-dsmc-hardware/)
- [RK3576 高速インターフェイス: インピーダンス、リターン パス、スタブ、チャネルのレビュー](/ja/articles/rk3576-high-speed-interface-design/)
