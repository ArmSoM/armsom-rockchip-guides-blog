---
title: RK3576 ESDおよびEMI:コネクターの排出、リセット免除および生産の検討
description: RK3576 ESDおよびEMI:コネクターの排出、リセット免除および生産の検討。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
excerpt: RK3576 ESDおよびEMI:コネクターの排出、リセット免除および生産の検討。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。
translation_key: rk3576-esd-emi-reliability-design
slug: rk3576-esd-emi-reliability-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p258.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576 ESDおよびEMI:コネクターの排出、リセット免除および生産の検討

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf**・第5～6

## 保護は実質の排出パスを必要とします {#protection-needs-a-real-discharge-path}

コネクターの記入項目でESD装置を置いて下さい従って破片に達する前に信号は保護を渡します。 地上排出を短時間で、敏感な回路から離れた状態に保って下さい。 高速保護はキャパシタンス、電圧条件を満たす必要があります。 一般的なESD抵抗器は、インターフェイス固有のHDMI、USB、またはSDIO値には交換しません。

## リセット、クロック、エンクロージャを一緒に見直します {#review-reset-clocks-and-enclosure-together}

ガイドは、リセット、クロック、割込みネットのボードエッジから少なくとも5mmを推奨します。 近くの地面でチップの近くでNPOR 100nFを置いて下さい。 時計を吸着し、内部ルーティングを連続リターンで好みます。 ヒートシンクやエンクロージャも放射する。繰り返し一般的なモードチョークを追加するのではなく、システムレベルで接地を検証します。

## 追跡可能なテストにガイダンスを回して下さい {#turn-guidance-into-traceable-tests}

レコードポート、極性、テストポイント、モード、障害症状。 ESDチェックリセット後、通信、ストレージ、および回復。 クラッシュの欠如はデータの完全性を証明しません。 生産の検討のはんだ付けする前に、湿気および包装。 源 MSL3の床の生命は任意包装のための貯蔵の約束ではない≤30°C/60%RHで168時間です。 対象製品規格からテストレベルを選択し、認証は主張しません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| 敏感な網の端の間隔 | ≥5mm |
| NPORフィルター | スタンダード |
| クロックの湿気がある間隔 | ≤400mil |
| MSL3の参照の床の生命 | 168h;≤30°C/60%RH |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 ESDおよびEMI:コネクターの排出、リセット免除および生産の検討 ·5-1](/assets/rk3576-hardware-series-2/rk3576-en-p258.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p258.webp)

オリジナル・PDF 258・5-1

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 熱設計: 熱抵抗、PCB の伝導、持続負荷](/ja/articles/rk3576-thermal-hardware-design/)
