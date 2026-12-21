---
title: RK3568 DDRの設計:装置、トポロジー、ECCおよびルーティングの制約
description: RK3568 DDRの設計:装置、トポロジー、ECCおよびルーティングの制約 — ソースベースの回路、インターフェイスの制約、PCBおよび検証境界。
translation_key: rk3568-ddr-topology-routing
slug: rk3568-ddr-topology-routing
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige3
tags:
- RK3568
- ハードウェア設計
- PCB
image: /assets/localized/figures/en/21ea0cbd306bb7b4d2cb.webp
excerpt: RK3568 DDRの設計:装置、トポロジー、ECCおよびルーティングの制約 — ソースベースの回路、インターフェイスの制約、PCBおよび検証境界。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3568 DDRの設計:装置、トポロジー、ECCおよびルーティングの制約

本シリーズでは、RK3568 Hardware Design Guide V1.1（中国語、2021-06-08）と、別冊の High Speed PCB Design Guide V1.0.0（英語、2021-04-12）を、設計時の疑問に沿って整理します。ArmSoM [Sige3](https://www.armsom.org/sige3) は RK3568B2 を搭載しています。[ボードの資料](https://docs.armsom.org/armsom-sige3)は、各設計テーマを学び評価する際の製品側の参考になります。SoC のリファレンス回路は、Sige3 の全回路や利用可能な全インターフェースを示すものではありません。SDK/BSP、カーネル、シリコンのリビジョン、ファームウェア、周辺機器の組み合わせを確認してください。数値は原資料に基づく参考値であり、ArmSoM によるハードウェア実測値ではありません。

**CN V1.1 §2.1.7;§3.2.2 · EN PCB V1.0.0 §1.20–1.26**

## メモリタイプを選択し、最初にマッピングする {#choose-memory-type-and-mapping-first}

ガイドは、DDR3/DDR3L/LPDDR3/DDR4/LPDDR4/LPDDR4X、32ビットバス、2ランク、8GBアドレスまでのリストを一覧表示します。 その8ビットECCサポートは、すべてのタイプではなく、リストされたDDR3 / DDR3L / DDR4モードに適用されます。 PDFページのPHYマッピング 26–28はメモリタイプで変更されます。 LPDDR4 のネットマップを DDR4 として再使用しないでください。回路図、トレーニングデータ、トポロジー、およびサポートデバイスリストは同意しなければなりません。

## トポロジーは、ルーティングの利便性よりも優れています {#topology-is-more-than-routing-convenience}

中国語ガイドでは、DDR3/DDR3LとDDR4のTとフライバイのアレンジ、LPDDR3/4Xのポイントツーポイント接続を図っています。 審査終了、VREF、RZQ、解凍、シーケンシングを組み合わせて行います。 LPDDR4/4X対応設計は、DDRPHY_VDDQ/VDDQLとDRAMレールを点検し、ソフトウェア部品番号を変更することは不十分である必要があります。 能力、温度グレード、ランクカウント、配置の変更をトレーニングとストレス検証に含めます。

## LPDDRマッチングルールを正しく読み込む {#read-lpddr-matching-rules-correctly}

英国PCBテーブルでは、DQ/DM-to-DQSの差をLPDDR3/4/4Xと比べると600mil以下のバイトで、DQ/DMを長くしないと明示的に言うDQS:それらが短く保つ。 LPDDR3 CA-CLKは<30milとDQS–CLK <1500mil; LPDDR4/4Xはそれぞれ<500milおよび<1200milをそれぞれ使用します。 DQSとCLKの不規則なミスマッチは<12mil>です。 これらのルールは、DDR3/DDR4 のセグメント化された T/fly-by 制約を置き換えません。

## PCB ルールを繰り返し検証に変える {#turn-pcb-rules-into-repeatable-validation}

参照インピーダンスは50Ω±10%の単一味方され、100Ω±10%の差動です。 バイト単位で、DQ-to-DQ をバイト単位で指定し、CA の間隔は少なくとも 2W です。 DQ-to-DQS とクロックツー・ザー・スペーシングは、3W の最小 2W を好む。 ネットグループでトポロジー、スタックアップ、ビアスで制約レポートを作成し、コールドスタート、繰り返しパワーサイクル、温度制限、ターゲット周波数負荷を検証します。 いいえArmSoM測定帯域幅やエラーレートデータが要求されていません。

## ピンスワッピングとRZQ制限 {#pin-swapping-and-rzq-restrictions}

DDR3/DDR3L と DDR4 は、バイト内で交換する全バイトスワップと DQ を割り当てるが、CAT の交換は行わない。 ECC バイトは通常のバイトと交換できません。 DDR4 ECC DQ 注文も固定されます。 LPDDR3は、最初のD0-D7バイトと関連するDQS / DMを保存しなければなりません。 他のバイトは、ソーススワップ規則に従います。 LPDDR4/4XはDQおよびCAのスワップを禁止します。 DDR_RZQ (H7) は 120Ω、1% を DDR3/DDR3L/DDR4/ZLPDDR3 に、DDRPHY_VDDQ に LPDDR4/4X. 同一の抵抗は同じ終了を意味しません。

## ソースECC配線の問題 {#source-ecc-wiring-issue}

中国語ページ 28 は DDR3/DDR3L DQSU が供給する両方を接続し、そして地上に、正式な名前を繰り返すと言います。 配線指示に変換されないため、図2～12と極性のための実際のDRAMデータシートを確認してください。 以下の表は、ユニバーサルDRAMの回路図ではなく、ネットバイネットレビュー用のテーブル2〜5からすべての85 PHY行を保持します。

| PHY | DDR4 | LPDDR4/LPDDR4x | DDR3 | LPDDR3 |
| --- | --- | --- | --- | --- |
| DDR_DQ0_A | DDR4_DQL0_A | LPDDR4_DQ0_A | DDR3_DQ0 | LPDDR3_D15 |
| DDR_DQ1_A | DDR4_DQL2_A | LPDDR4_DQ1_A | DDR3_DQ1 | LPDDR3_D14 |
| DDR_DQ2_A | DDR4_DQL4_A | LPDDR4_DQ2_A | DDR3_DQ2 | LPDDR3_D10 |
| DDR_DQ3_A | DDR4_DQL6_A | LPDDR4_DQ3_A | DDR3_DQ3 | LPDDR3_D9 |
| DDR_DQ4_A | DDR4_DQL7_A | LPDDR4_DQ4_A | DDR3_DQ4 | LPDDR3_D13 |
| DDR_DQ5_A | DDR4_DQL5_A | LPDDR4_DQ5_A | DDR3_DQ5 | LPDDR3_D12 |
| DDR_DQ6_A | DDR4_DQL3_A | LPDDR4_DQ6_A | DDR3_DQ6 | LPDDR3_D8 |
| DDR_DQ7_A | DDR4_DQL1_A | LPDDR4_DQ7_A | DDR3_DQ7 | LPDDR3_D11 |
| DDR_DM0_A | DDR4_DML_A | LPDDR4_DM0_A | DDR3_DM0 | LPDDR3_DM1 |
| DDR_DQS0P_A | DDR4_DQSL_P_A | LPDDR4_DQS0P_A | DDR3_DQS0P | LPDDR3_DQS1P |
| DDR_DQS0N_A | DDR4_DQSL_N_A | LPDDR4_DQS0N_A | DDR3_DQS0N | LPDDR3_DQS1N |
| DDR_DQ8_A | DDR4_DQU3_A | LPDDR4_DQ8_A | DDR3_DQ8 | LPDDR3_D25 |
| DDR_DQ9_A | DDR4_DQU1_A | LPDDR4_DQ9_A | DDR3_DQ9 | LPDDR3_D24 |
| DDR_DQ10_A | DDR4_DQU7_A | LPDDR4_DQ10_A | DDR3_DQ10 | LPDDR3_D28 |
| DDR_DQ11_A | DDR4_DQU5_A | LPDDR4_DQ11_A | DDR3_DQ11 | LPDDR3_D29 |
| DDR_DQ12_A | DDR4_DQU2_A | LPDDR4_DQ12_A | DDR3_DQ12 | LPDDR3_D26 |
| DDR_DQ13_A | DDR4_DQU4_A | LPDDR4_DQ13_A | DDR3_DQ13 | LPDDR3_D31 |
| DDR_DQ14_A | DDR4_DQU6_A | LPDDR4_DQ14_A | DDR3_DQ14 | LPDDR3_D30 |
| DDR_DQ15_A | DDR4_DQU0_A | LPDDR4_DQ15_A | DDR3_DQ15 | LPDDR3_D27 |
| DDR_DM1_A | DDR4_DMU_A | LPDDR4_DM1_A | DDR3_DM1 | LPDDR3_DM3 |
| DDR_DQS1P_A | DDR4_DQSU_P_A | LPDDR4_DQS1P_A | DDR3_DQS1P | LPDDR3_DQS3P |
| DDR_DQS1N_A | DDR4_DQSU_N_A | LPDDR4_DQS1N_A | DDR3_DQS1N | LPDDR3_DQS3N |
| DDR_DQ0_B | DDR4_DQU7_B | LPDDR4_DQ0_B | DDR3_DQ16 | LPDDR3_D1 |
| DDR_DQ1_B | DDR4_DQU5_B | LPDDR4_DQ1_B | DDR3_DQ17 | LPDDR3_D5 |
| DDR_DQ2_B | DDR4_DQU3_B | LPDDR4_DQ2_B | DDR3_DQ18 | LPDDR3_D6 |
| DDR_DQ3_B | DDR4_DQU1_B | LPDDR4_DQ3_B | DDR3_DQ19 | LPDDR3_D4 |
| DDR_DQ4_B | DDR4_DQU0_B | LPDDR4_DQ4_B | DDR3_DQ20 | LPDDR3_D2 |
| DDR_DQ5_B | DDR4_DQU6_B | LPDDR4_DQ5_B | DDR3_DQ21 | LPDDR3_D3 |
| DDR_DQ6_B | DDR4_DQU4_B | LPDDR4_DQ6_B | DDR3_DQ22 | LPDDR3_D7 |
| DDR_DQ7_B | DDR4_DQU2_B | LPDDR4_DQ7_B | DDR3_DQ23 | LPDDR3_D0 |
| DDR_DM0_B | DDR4_DMU_B | LPDDR4_DM0_B | DDR3_DM2 | LPDDR3_DM0 |
| DDR_DQS0P_B | DDR4_DQSU_P_B | LPDDR4_DQS0P_B | DDR3_DQS2P | LPDDR3_DQS0P |
| DDR_DQS0N_B | DDR4_DQSU_N_B | LPDDR4_DQS0N_B | DDR3_DQS2N | LPDDR3_DQS0N |
| DDR_DQ8_B | DDR4_DQL0_B | LPDDR4_DQ8_B | DDR3_DQ24 | LPDDR3_D18 |
| DDR_DQ9_B | DDR4_DQL2_B | LPDDR4_DQ9_B | DDR3_DQ25 | LPDDR3_D19 |
| DDR_DQ10_B | DDR4_DQL4_B | LPDDR4_DQ10_B | DDR3_DQ26 | LPDDR3_D22 |
| DDR_DQ11_B | DDR4_DQL6_B | LPDDR4_DQ11_B | DDR3_DQ27 | LPDDR3_D23 |
| DDR_DQ12_B | DDR4_DQL7_B | LPDDR4_DQ12_B | DDR3_DQ28 | LPDDR3_D16 |
| DDR_DQ13_B | DDR4_DQL5_B | LPDDR4_DQ13_B | DDR3_DQ29 | LPDDR3_D17 |
| DDR_DQ14_B | DDR4_DQL1_B | LPDDR4_DQ14_B | DDR3_DQ30 | LPDDR3_D20 |
| DDR_DQ15_B | DDR4_DQL3_B | LPDDR4_DQ15_B | DDR3_DQ31 | LPDDR3_D21 |
| DDR_DM1_B | DDR4_DML_B | LPDDR4_DM1_B | DDR3_DM3 | LPDDR3_DM2 |
| DDR_DQS1P_B | DDR4_DQSL_P_B | LPDDR4_DQS1P_B | DDR3_DQS3P | LPDDR3_DQS2P |
| DDR_DQS1N_B | DDR4_DQSL_N_B | LPDDR4_DQS1N_B | DDR3_DQS3N | LPDDR3_DQS2N |
| DDR_ECC_DQ0 | DDR4_ECC_DQ7 | - | DDR3_ECC_DQ0 | - |
| DDR_ECC_DQ1 | DDR4_ECC_DQ0 | - | DDR3_ECC_DQ1 | - |
| DDR_ECC_DQ2 | DDR4_ECC_DQ2 | - | DDR3_ECC_DQ2 | - |
| DDR_ECC_DQ3 | DDR4_ECC_DQ1 | - | DDR3_ECC_DQ3 | - |
| DDR_ECC_DQ4 | DDR4_ECC_DQ6 | - | DDR3_ECC_DQ4 | - |
| DDR_ECC_DQ5 | DDR4_ECC_DQ4 | - | DDR3_ECC_DQ5 | - |
| DDR_ECC_DQ6 | DDR4_ECC_DQ3 | - | DDR3_ECC_DQ6 | - |
| DDR_ECC_DQ7 | DDR4_ECC_DQ5 | - | DDR3_ECC_DQ7 | - |
| DDR_ECC_DM | DDR4_ECC_DM | - | DDR3_ECC_DM | - |
| DDR_ECC_DQSP | DDR4_ECC_DQSP | - | DDR3_ECC_DQSP | - |
| DDR_ECC_DQSN | DDR4_ECC_DQSN | - | DDR3_ECC_DQSN | - |
| AC0 | DDR4_A0 | LPDDR4_CLKP_B | DDR3_A9 | - |
| AC1 | DDR4_A1 | - | DDR3_A2 | - |
| AC2 | DDR4_A2 | LPDDR4_A1_A | DDR3_A4 | LPDDR3_A6 |
| AC3 | DDR4_A3 | LPDDR4_CKE1_A | DDR3_A3 | - |
| AC4 | DDR4_A4 | LPDDR4_A3_B | DDR3_BA1 | LPDDR3_A3 |
| AC5 | DDR4_A5 | LPDDR4_A5_B | DDR3_A11 | LPDDR3_A2 |
| AC6 | DDR4_A6 | LPDDR4_A1_B | DDR3_A13 | LPDDR3_A1 |
| AC7 | DDR4_A7 | LPDDR4_ODT0_CA_B | DDR3_A8 | - |
| AC8 | DDR4_A8 | LPDDR4_ODT0_CA_A | DDR3_A6 | LPDDR3_A9 |
| AC9 | DDR4_A9 | LPDDR4_CLKN_B | DDR3_A5 | - |
| AC10 | DDR4_A10 | LPDDR4_CKE0_B | DDR3_A10 | - |
| AC11 | DDR4_A11 | LPDDR4_A0_A | DDR3_A7 | LPDDR3_A8 |
| AC12 | DDR4_A12 | LPDDR4_A3_A | DDR3_BA2 | - |
| AC13 | DDR4_A13 | LPDDR4_A0_B | DDR3_A14 | LPDDR3_A0 |
| AC14 | DDR4_A14_WEN | LPDDR4_A4_A | DDR3_A15 | LPDDR3_A5 |
| AC15 | DDR4_A15_CASN | LPDDR4_A2_A | DDR3_A0 | - |
| AC16 | DDR4_A16_RASN | LPDDR4_A5_A | DDR3_RASN | LPDDR3_A7 |
| AC17 | DDR4_ACTN | LPDDR4_CKE1_B | DDR3_CASN | - |
| AC18 | DDR4_BA0 | LPDDR4_A2_B | DDR3_A1 | - |
| AC19 | DDR4_BA1 | LPDDR4_A4_B | DDR3_A12 | LPDDR3_A4 |
| AC20 | DDR4_BG0 | LPDDR4_ODT1_CA_B | DDR3_WEN | - |
| AC21 | DDR4_BG1 | LPDDR4_ODT1_CA_A | DDR3_BA0 | - |
| AC22 | DDR4_CKE | LPDDR4_CKE0_A | DDR3_CKE | LPDDR3_CKE |
| AC23 | DDR4_CLKP | LPDDR4_CLKP_A | DDR3_CLKP | LPDDR3_CLKP |
| AC24 | DDR4_CLKN | LPDDR4_CLKN_A | DDR3_CLKN | LPDDR3_CLKN |
| AC25 | DDR4_CS0N | LPDDR4_CS0N_A | DDR3_ODT1 | LPDDR3_ODT0 |
| AC26 | DDR4_CS1N | LPDDR4_CS1N_A | DDR3_CS1N | LPDDR3_ODT1 |
| AC27 | DDR4_ODT0 | LPDDR4_CS1N_B | DDR3_ODT0 | LPDDR3_CS1N |
| AC28 | DDR4_ODT1 | LPDDR4_CS0N_B | DDR3_CS0N | LPDDR3_CS0N |
| AC29 | DDR4_RESETN | LPDDR4_RESETN | DDR3_RESETN | - |


## DDR3/DDR4およびECCのルーティング・テーブルを区分しました {#segmented-ddr3ddr4-and-ecc-routing-tables}

英語版のPCBページ32-43は、データを分離し、制御し、コマンドルーティングを処理します。 DDR3/DDR4 および ECC データ表は、以下のデータ規則を共有しますが、ECC 制御トポロジーの M 領域は 43Ω±10% で、通常の 50Ω ではありません。 対応する図を使ってM、L1、L2a、L2bを解釈します。誤ったブランチに制限を加えることは無効です。 ソースは、ショートコントロール/コマンドのルートとCAスペーシング≥2Wが必要です。

| モード | インピーダンス | 源の長さの制約 |
| --- | --- | --- |
| DDR3/DDR3 ECC/DDR4/DDR4 ECC:データ | 50Ω±10% / 100Ω±10% | DQ-DQS <600mil;DM-DQS <600mil;DQS–CLK <1500mil;P/N <12mil> |
| DDR3制御 | 50Ω±10% / 100Ω±10% | CSn/CKE/ODT-CLK <30mil; L2a–L2b ≤20mil; L2a (CSn/CKE/ODT/CLK) ≤600mil |
| DDR4制御 | 50Ω±10% / 100Ω±10% | CSn/CKE/ODT-CLK <30mil; L2a–L2b ≤20mil; L2a (CSn/CKE/ODT) ≤600mil |
| DDR3/DDR4 コマンド | 50Ω±10% | L1(コマンド–CLK) <600mil; L2a–L2b ≤20mil; L2a (コマンド) ≤600mil |
| DDR3 ECC/DDR4 ECC制御 | M:43Ω±10%; 外部M:50Ω±10%; 差分:100Ω±10% | CSn/CKE/ODT-CLK <60mil> の |
| DDR3 ECC/DDR4 ECC コマンド | M:50Ω±10% 外部M:50Ω±10% | コマンド–CLK <600mil> |


## ソースパラメータと制約 {#source-parameters-and-constraints}

| アイテム | ソース参照 |
| --- | --- |
| LPDDR3 CA-CLK/DQS-CLK の特長 | <30mil/<1500mil> |
| LPDDR4/4X CA-CLK/DQS-CLK | <500mil/<1200mil> |
| DQ/DM-DQS(DQ/DM-DQS) | <600mil> |
| DQS P/N;CLK P/N | <12mil> |

## ソース図 {#source-figures}

ソースページスクリーンショットは、回路ラベルとコンテキストを保存します。 記事のテキストとパラメータテーブルは編集可能になります。 中国語ガイドの英語版は付属していませんので、その数字は中国語を4つの言語で残しています。 別々の英語PCBガイドからのイメージはそれに応じて分類されます。 ページの参照は、物理的なPDFページです。

[![RK3568 DDRの設計:装置、トポロジー、ECCおよびルーティングの制約—中国のハードウェアガイド、PDF 31](/assets/localized/figures/en/21ea0cbd306bb7b4d2cb.webp)](/assets/localized/figures/en/21ea0cbd306bb7b4d2cb.webp)

中国語のハードウェアガイド・PDF 31

[![RK3568 DDRの設計:装置、トポロジー、ECCおよびルーティングの制約—中国のハードウェアガイド、PDF 34](/assets/localized/figures/en/6c280492fd9637669faa.webp)](/assets/localized/figures/en/6c280492fd9637669faa.webp)

中国語のハードウェアガイド・PDF 34

[![RK3568 DDRの設計:装置、トポロジー、ECCおよびルーティングの制約—英語高速PCBガイド、PDF 44](/assets/rk3568-hardware-series/rk3568-pcb-en-p44.webp)](/assets/rk3568-hardware-series/rk3568-pcb-en-p44.webp)

英語高速PCBガイド・PDF 44

[![RK3568 DDRの設計:装置、トポロジー、ECCおよびルーティングの制約—英語高速PCBガイド、PDF 33](/assets/rk3568-hardware-series/rk3568-pcb-en-p33.webp)](/assets/rk3568-hardware-series/rk3568-pcb-en-p33.webp)

日英高速PCBガイド・PDF 33

[![RK3568 DDRの設計:装置、トポロジー、ECCおよびルーティングの制約—英語高速PCBガイド、PDF 34](/assets/rk3568-hardware-series/rk3568-pcb-en-p34.webp)](/assets/rk3568-hardware-series/rk3568-pcb-en-p34.webp)

日英高速PCBガイド・PDF 34

[![RK3568 DDRの設計:装置、トポロジー、ECCおよびルーティングの制約—英語高速PCBガイド、PDF 36](/assets/rk3568-hardware-series/rk3568-pcb-en-p36.webp)](/assets/rk3568-hardware-series/rk3568-pcb-en-p36.webp)

日英高速PCBガイド・PDF 36

[![RK3568 DDRの設計:装置、トポロジー、ECCおよびルーティングの制約—英語高速PCBガイド、PDF 37](/assets/rk3568-hardware-series/rk3568-pcb-en-p37.webp)](/assets/rk3568-hardware-series/rk3568-pcb-en-p37.webp)

英語高速PCBガイド・PDF 37

## さらなる読書と開発リソース {#further-reading-and-development-resources}

- [RK3568のハードウェア設計:10回路、PCBおよび生産のトピック](/ja/articles/rk3568-hardware-design-series/)
- [RK3568 パワーとIOドメイン: RK809-5、離散レールとスタンバイ](/ja/articles/rk3568-power-io-domain-hardware/)
- [RK3568 ブートストレージ: eMMC、FSPI、NAND、SDMMC回路](/ja/articles/rk3568-storage-emmc-fspi-sdmmc-hardware/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
