---
title: RK3576力PCBおよびPDN:RK806S-5、フィードバックおよび高現在のループ
description: 'RK3576 力 PCB および PDN: RK806S-5、フィードバックおよび高現在のループ。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。'
excerpt: 'RK3576 力 PCB および PDN: RK806S-5、フィードバックおよび高現在のループ。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。'
translation_key: rk3576-power-pcb-pdn-design
slug: rk3576-power-pcb-pdn-design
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
image: /assets/rk3576-hardware-series-2/rk3576-en-p195.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576力PCBおよびPDN:RK806S-5、フィードバックおよび高現在のループ

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §3.5.2

## 入力と接地ループで始まります {#start-with-input-and-ground-loops}

RK806S-5を、SoCへのハイ・現在のBUCKパスが直接残っているように配置します。 入力コンデンサは、両方の端末で十分なビアスを伴ったチップに近く、プラスサイドバイスだけではインピーダンスループは作成しません。 ePad リファレンスは、0503 または 0402 ビアの 8×8 の 7×7 以上で、PMIC に近い RESETB 10nF を要求します。 実際の穴の構成および製作と現在の容量を確認します。

## フィードバックトポロジーを混入しない {#do-not-mix-feedback-topologies}

ローカル、慣習的なリモートおよびPCBインダクタンス ベースの遠隔フィードバックは別のコンデンサーの配置および補償を要求します。 後者は、主コンデンサーを負荷に動かします。再設計せずに、コンバーターコンデンサの削除を承認しません。 CPU_BIGは13mΩの下の推薦されたDCRと慣習的な遠隔フィードバックを保持します;20mΩの下のCPU_LIT。 各レールを独自のテンプレートから見直し、全てのBUCKにコピーされたNPUトポロジーではなく、各レールを見直します。

## 過渡荷重下でPDNを検証 {#validate-pdn-under-transient-load}

CPU_BIG参照のインピーダンスのターゲットはArmSoMの測定ではなく、下周波数帯で0.025/0.035/0.11Ωです。 銅の首を、低下によって点検して下さい、コンデンサーは道および負荷ステップを戻します。 負荷および記録の調査方法、帯域幅およびワークロードの近くで測定して下さい; PMICの安定した州の電圧は不十分です。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| CPU_BIG DCRの特長 | <13mΩ |
| CPU_LIT DCRの特長 | <20mΩ |
| CPU_BIG 100kHz–1MHz | ≤0.025Ω |
| CPU_BIG 1–30MHz | ≤0.035Ω |
| CPU_BIG 30–100MHz | ≤0.11Ω |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 パワー基板と PDN: RK806S-5、フィードバック、高電流ループ ・ 3-48](/assets/rk3576-hardware-series-2/rk3576-en-p195.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p195.webp)

オリジナル・PDF 195・3-48

[![RK3576 パワー基板と PDN: RK806S-5、フィードバック、高電流ループ ・ 3-59](/assets/localized/figures/en/c79a9b07f345124b063d.webp)](/assets/localized/figures/en/c79a9b07f345124b063d.webp)

オリジナル・PDF 202・359

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 高速インターフェイス: インピーダンス、リターン パス、スタブ、チャネルのレビュー](/ja/articles/rk3576-high-speed-interface-design/)
- [RK3576 熱設計: 熱抵抗、PCB の伝導、持続負荷](/ja/articles/rk3576-thermal-hardware-design/)
