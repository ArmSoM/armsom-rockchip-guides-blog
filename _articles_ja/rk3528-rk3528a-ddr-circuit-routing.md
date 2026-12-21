---
title: RK3528/RK3528A DDR:トポロジー、レール、交換ルールとPCB
description: RK3528/RK3528A DDR:トポロジー、レール、交換ルールとPCB。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。
excerpt: RK3528/RK3528A DDR:トポロジー、レール、交換ルールとPCB。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。
translation_key: rk3528-rk3528a-ddr-circuit-routing
slug: rk3528-rk3528a-ddr-circuit-routing
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige1
tags:
- RK3528
- RK3528A
- ハードウェア設計
image: /assets/localized/figures/en/dba7dcbb4eafdc1fdb96.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3528/RK3528A DDR:トポロジー、レール、交換ルールとPCB

このエンジニアリングトピックは、中国RK3528 V1.0(2023-05-25)とRK3528A V1.0(2023-07-12)のハードウェアガイドに基づいています。 PDFの逐次翻訳ではありません。 議論された章は、ドロップインチップの互換性を確立しない密接に整列されます。 オフィシャル[Sige1ボードのドキュメンテーション](https://docs.armsom.org/armsom-sige1)は、ArmSoM [Sige1](https://www.armsom.org/sige1)でRK3528を識別し、関連するアプリケーションを評価する製品を提供します。 これは、RK3528AボードとしてSige1を識別したり、チップの交換性を確立しません。 SoC 参照回路は Sige1 の回路図ではありません。 実際の製品にピン、パッケージ、BSP/SDK、カーネル、ボードリビジョンを確認します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**§2.1.6;§3.3.3; PDF 23–32、127–141**

## メモリを選択する際にトポロジーを凍結する {#freeze-the-topology-when-selecting-memory}

コントローラーはDDR3/DDR3L/LPDDR3/DDR4/LPDDR4/LPDDR4X、32bit総計バス、2つのランクおよび4GBのアドレスまでの支えます。 16bitの半分は32bitチャネルを形成します。 ソースは非対称1GB+2GBのアレンジを言及します。 4 DDR3/DDR4 デバイスは、DQ および CA 用のハイブリッド Fly-by+T の T トポロジーを使用します。 2 つの 16 ビット デバイスは、ポイントツーポイント DQ と Flyby CA を使用します。 単一LPDDRデバイスは、そのマッチングポイントツーポイントテンプレートを使用します。 容量またはパッケージカウントの変更は、BOMだけでなく、トポロジー、終了およびトレーニングに影響を与えます。

## 別の SoC からスワップや ZQ ルールをインポートしないでください {#do-not-import-swapping-and-zq-rules-from-another-soc}

DDR3/DDR3L/DDR4 バイト単位のスワップとDQがバイト単位で交換できるわけではありませんが、CAスワップは16bit、16/32bit対応のデザインではベンダーテンプレートが必要です。 LPDDR3 D0-D7 および DQS/DM の関連付けは、固定状態のままでなければなりません。他のバイトは、変更規則に従います。 LPDDR4 /4X は DQ や CA のスワップを許さない。 ソーク DDR_RZQ 120Ω、1%: 地面に DDR3/3L/4/LPDDR3 とりあえず DDRPHY_VDDQ のための LPDDR4 /4X. 記憶装置 ZQ は 240Ω、1% を、地面に接続しました使用しましたり、 VCC_DDR または VCC0V6_DDR 装置のタイプに従って。

## 別々のレールとマッチングルールをメモリータイプで {#separate-rail-and-matching-rules-by-memory-type}

LPDDR4は1.1VとVDDQLの両方でDDRPHY_VDDQを使用しています。 LPDDR4Xは1.1V / 0.6Vを使用します。 参照抵抗器 R3004 および R3012 は相互に排他的な人口の選択です。 DDR3/DDR3Lは1.5V/1.35V、DDR4 1.2Vを使用します。 LPDDR3 のソースリストでは、1.2V と実際の 1.25V の互換性設定を一覧表示します。選択したデバイス制限を確認します。 LPDDR4X PCBテーブルは、50Ωのシングルエンドと100Ωの差分を、±10%;DQ/DM-to-DQSをバイトの≤600mil、イントラDQSおよびイントラCLK ≤12mil、DQS-to-CLK ≤1700milの範囲で指定します。 メモリタイプは別々のテーブルを持っています。

## 参照パラメータ {#reference-parameters}

| アイテム | ソース値 |
| --- | --- |
| 集合バス・アドレス | 32bit / 4GB |
| ソークRZQ | 120Ω ±1% |
| メモリデバイス ZQ | 240Ω ±1% |
| LPDDR4X VDDQ / VDDQL | 1.1V / 0.6V |

## 完全なDDR PHY信号マッピング {#complete-ddr-phy-signal-mapping}

PDF ページ 24–26 には、抽出されたソーステーブルと同一の 74 行が含まれています。 識別子は、明らかなソースtypos `DDR33_A15`と`DDR33_ODT1`を含む保存されます。新しいネット名を作成するのではなく、PinOut/TRMに対してこれらを解決します。 `------` は、ソースがマッピングを提供していないことを意味します。 上記信号を重ねる制限を上書きしないテーブル。

| DDRPHY | DDR4 | LPDDR4 / LPDDR4X | DDR3 | LPDDR3 |
| --- | --- | --- | --- | --- |
| DDRPHY_A_DQ0 | DDR4_DQL6_A | LPDDR4_DQ0_A | DDR3_D4 | LPDDR3_D0 |
| DDRPHY_A_DQ1 | DDR4_DQL2_A | LPDDR4_DQ1_A | DDR3_D0 | LPDDR3_D1 |
| DDRPHY_A_DQ2 | DDR4_DQL0_A | LPDDR4_DQ2_A | DDR3_D2 | LPDDR3_D2 |
| DDRPHY_A_DQ3 | DDR4_DQL1_A | LPDDR4_DQ3_A | DDR3_D1 | LPDDR3_D3 |
| DDRPHY_A_DQ4 | DDR4_DQL4_A | LPDDR4_DQ4_A | DDR3_D6 | LPDDR3_D4 |
| DDRPHY_A_DQ5 | DDR4_DQL5_A | LPDDR4_DQ5_A | DDR3_D7 | LPDDR3_D5 |
| DDRPHY_A_DQ6 | DDR4_DQL7_A | LPDDR4_DQ6_A | DDR3_D5 | LPDDR3_D6 |
| DDRPHY_A_DQ7 | DDR4_DQL3_A | LPDDR4_DQ7_A | DDR3_D3 | LPDDR3_D7 |
| DDRPHY_A_DM0 | DDR4_DML_A | LPDDR4_DM0_A | DDR3_DM0 | LPDDR3_DM0 |
| DDRPHY_A_DQS0 | DDR4_DQSL_P_A | LPDDR4_DQS0P_A | DDR3_DQS0P | LPDDR3_DQS0P |
| DDRPHY_A_DQSB0 | DDR4_DQSL_N_A | LPDDR4_DQS0N_A | DDR3_DQS0N | LPDDR3_DQS0N |
| DDRPHY_A_DQ8 | DDR4_DQU1_A | LPDDR4_DQ8_A | DDR3_D12 | LPDDR3_D19 |
| DDRPHY_A_DQ9 | DDR4_DQU5_A | LPDDR4_DQ9_A | DDR3_D14 | LPDDR3_D16 |
| DDRPHY_A_DQ10 | DDR4_DQU0_A | LPDDR4_DQ10_A | DDR3_D15 | LPDDR3_D21 |
| DDRPHY_A_DQ11 | DDR4_DQU2_A | LPDDR4_DQ11_A | DDR3_D9 | LPDDR3_D17 |
| DDRPHY_A_DQ12 | DDR4_DQU7_A | LPDDR4_DQ12_A | DDR3_D10 | LPDDR3_D20 |
| DDRPHY_A_DQ13 | DDR4_DQU3_A | LPDDR4_DQ13_A | DDR3_D8 | LPDDR3_D23 |
| DDRPHY_A_DQ14 | DDR4_DQU4_A | LPDDR4_DQ14_A | DDR3_D13 | LPDDR3_D22 |
| DDRPHY_A_DQ15 | DDR4_DQU6_A | LPDDR4_DQ15_A | DDR3_D11 | LPDDR3_D18 |
| DDRPHY_A_DM1 | DDR4_DMU_A | LPDDR4_DM1_A | DDR3_DM1 | LPDDR3_DM2 |
| DDRPHY_A_DQS1 | DDR4_DQSU_P_A | LPDDR4_DQS1P_A | DDR3_DQS1P | LPDDR3_DQS2P |
| DDRPHY_A_DQSB1 | DDR4_DQSU_N_A | LPDDR4_DQS1N_A | DDR3_DQS1N | LPDDR3_DQS2N |
| DDRPHY_B_DQ0 | DDR4_DQU4_B | LPDDR4_DQ0_B | DDR3_D29 | LPDDR3_D14 |
| DDRPHY_B_DQ1 | DDR4_DQU0_B | LPDDR4_DQ1_B | DDR3_D31 | LPDDR3_D12 |
| DDRPHY_B_DQ2 | DDR4_DQU1_B | LPDDR4_DQ2_B | DDR3_D28 | LPDDR3_D13 |
| DDRPHY_B_DQ3 | DDR4_DQU5_B | LPDDR4_DQ3_B | DDR3_D30 | LPDDR3_D8 |
| DDRPHY_B_DQ4 | DDR4_DQU7_B | LPDDR4_DQ4_B | DDR3_D26 | LPDDR3_D9 |
| DDRPHY_B_DQ5 | DDR4_DQU3_B | LPDDR4_DQ5_B | DDR3_D24 | LPDDR3_D15 |
| DDRPHY_B_DQ6 | DDR4_DQU6_B | LPDDR4_DQ6_B | DDR3_D27 | LPDDR3_D10 |
| DDRPHY_B_DQ7 | DDR4_DQU2_B | LPDDR4_DQ7_B | DDR3_D25 | LPDDR3_D11 |
| DDRPHY_B_DM0 | DDR4_DMU_B | LPDDR4_DM0_B | DDR3_DM3 | LPDDR3_DM1 |
| DDRPHY_B_DQS0 | DDR4_DQSU_P_B | LPDDR4_DQS0P_B | DDR3_DQS3P | LPDDR3_DQS1P |
| DDRPHY_B_DQSB0 | DDR4_DQSU_N_B | LPDDR4_DQS0N_B | DDR3_DQS3N | LPDDR3_DQS1N |
| DDRPHY_B_DQ8 | DDR4_DQL1_B | LPDDR4_DQ8_B | DDR3_D17 | LPDDR3_D27 |
| DDRPHY_B_DQ9 | DDR4_DQL3_B | LPDDR4_DQ9_B | DDR3_D19 | LPDDR3_D26 |
| DDRPHY_B_DQ10 | DDR4_DQL4_B | LPDDR4_DQ10_B | DDR3_D18 | LPDDR3_D30 |
| DDRPHY_B_DQ11 | DDR4_DQL6_B | LPDDR4_DQ11_B | DDR3_D22 | LPDDR3_D31 |
| DDRPHY_B_DQ12 | DDR4_DQL0_B | LPDDR4_DQ12_B | DDR3_D16 | LPDDR3_D28 |
| DDRPHY_B_DQ13 | DDR4_DQL2_B | LPDDR4_DQ13_B | DDR3_D20 | LPDDR3_D24 |
| DDRPHY_B_DQ14 | DDR4_DQL7_B | LPDDR4_DQ14_B | DDR3_D21 | LPDDR3_D25 |
| DDRPHY_B_DQ15 | DDR4_DQL5_B | LPDDR4_DQ15_B | DDR3_D23 | LPDDR3_D29 |
| DDRPHY_B_DM1 | DDR4_DML_B | LPDDR4_DM1_B | DDR3_DM2 | LPDDR3_DM3 |
| DDRPHY_B_DQS1 | DDR4_DQSL_P_B | LPDDR4_DQS1P_B | DDR3_DQS2P | LPDDR3_DQS3P |
| DDRPHY_B_DQSB1 | DDR4_DQSL_N_B | LPDDR4_DQS1N_B | DDR3_DQS2N | LPDDR3_DQS3N |
| DDRPHY_A0 | DDR4_A0 | LPDDR4_ODT1_CA_B | DDR3_A9 | LPDDR3_ODT2 |
| DDRPHY_A1 | DDR4_A1 | LPDDR4_CKE1_A | DDR3_A14 | ------ |
| DDRPHY_A2 | DDR4_A2 | LPDDR4_ODT0_CA_B | DDR3_A13 | LPDDR3_ODT3 |
| DDRPHY_A3 | DDR4_A3 | LPDDR4_CKE0_A | DDR3_A1 | ------ |
| DDRPHY_A4 | DDR4_A4 | LPDDR4_A0_B | DDR3_A2 | LPDDR3_A5 |
| DDRPHY_A5 | DDR4_A5 | LPDDR4_A1_A | DDR3_A4 | ------ |
| DDRPHY_A6 | DDR4_A6 | LPDDR4_CS1N_B | DDR3_A3 | LPDDR3_CSN2 |
| DDRPHY_A7 | DDR4_A7 | LPDDR4_A4_A | DDR3_A6 | ------ |
| DDRPHY_A8 | DDR4_A8 | LPDDR4_A4_B | DDR3_A5 | LPDDR3_A6 |
| DDRPHY_A9 | DDR4_A9 | LPDDR4_CLKP_A | DDR3_A11 | LPDDR3_A2 |
| DDRPHY_A10 | DDR4_A10 | LPDDR4_A1_B | DDR3_A0 | ------ |
| DDRPHY_A11 | DDR4_A11 | LPDDR4_A5_B | DDR3_A7 | LPDDR3_A7 |
| DDRPHY_A12 | DDR4_A12 | LPDDR4_A2_A | DDR3_A10 | LPDDR3_A4 |
| DDRPHY_A13 | DDR4_A13 | LPDDR4_CLKN_A | DDR3_A8 | LPDDR3_A3 |
| DDRPHY_A14 | DDR4_WEN/A14 | LPDDR4_CS0N_B | DDR3_ODT0 | LPDDR3_CSN3 |
| DDRPHY_A15 | DDR4_CASN/A15 | LPDDR4_A3_A | DDR3_BA1 | LPDDR3_A0 |
| DDRPHY_A16 | DDR4_RASN/A16 | LPDDR4_A0_A | DDR3_CKE0 | ------ |
| DDRPHY_ACTN | DDR4_ACTN | LPDDR4_A2_B | DDR3_CSN0 | LPDDR3_A9 |
| DDRPHY_BA0 | DDR4_BA0 | LPDDR4_CKE0_B | DDR3_BA2 | LPDDR3_CKE0 |
| DDRPHY_BA1 | DDR4_BA1 | LPDDR4_A5_A | DDR3_A12 | LPDDR3_A1 |
| DDRPHY_BG0 | DDR4_BG0 | LPDDR4_A3_B | DDR3_BA0 | LPDDR3_A8 |
| DDRPHY_BG1 | DDR4_BG1 | ------ | DDR33_A15 | ------ |
| DDRPHY_CKE | DDR4_CKE | LPDDR4_CKE1_B | DDR3_RASN | ------ |
| DDRPHY_CK | DDR4_CLKP | LPDDR4_CLKP_B | DDR3_CLKP | LPDDR3_CLKP |
| DDRPHY_CKB | DDR4_CLKN | LPDDR4_CLKN_B | DDR3_CLKN | LPDDR3_CLKN |
| DDRPHY_CSB0 | DDR4_CSN0 | LPDDR4_CS1N_A | DDR3_CASN | LPDDR3_CSN1 |
| DDRPHY_CSB1 | DDR4_CSN1 | LPDDR4_CS0N_A | DDR3_CSN1 | LPDDR3_CSN0 |
| DDRPHY_ODT0 | DDR4_ODT0 | LPDDR4_ODT1_CA_A | DDR3_WEN | LPDDR3_ODT0 |
| DDRPHY_ODT1 | DDR4_ODT1 | LPDDR4_ODT0_CA_A | DDR33_ODT1 | LPDDR3_ODT1 |
| DDRPHY_RESETN | DDR4_RESETN | LPDDR4_RESETN | DDR3_RESETN | ------ |


## ソースイラストと場所 {#source-illustrations-and-locations}

対応する英語の原本は供給されません。 中国語PDFは、以下の4つの言語で、チップと物理的なページごとにラベルを付けて使用しています。 RK3528の画像はRK3528Aイメージとして提示されていません。

[![RK3528 · RK3528/RK3528A DDR:トポロジー、レール、交換ルールとPCB・PDF 27](/assets/localized/figures/en/dba7dcbb4eafdc1fdb96.webp)](/assets/localized/figures/en/dba7dcbb4eafdc1fdb96.webp)

RK3528・CN・PDF 27

[![RK3528 · RK3528/RK3528A DDR:トポロジー、レール、交換ルールとPCB・PDF 30](/assets/localized/figures/en/2d26c25e25245b6663f9.webp)](/assets/localized/figures/en/2d26c25e25245b6663f9.webp)

RK3528・CN・PDF 30

[![RK3528 · RK3528 / RK3528A DDR:トポロジー、レール、交換ルールとPCB·PDF 28](/assets/localized/figures/en/59b746606d7f9d0949a0.webp)](/assets/localized/figures/en/59b746606d7f9d0949a0.webp)

RK3528・CN・PDF 28

[![RK3528 · RK3528/RK3528A DDR:トポロジー、レール、交換ルールとPCB・PDF 31](/assets/localized/figures/en/96f65c58022113330e91.webp)](/assets/localized/figures/en/96f65c58022113330e91.webp)

RK3528・CN・PDF 31

[![RK3528 · RK3528/RK3528A DDR:トポロジー、レール、交換ルールとPCB・PDF 32](/assets/localized/figures/en/08e8f343f86572e5f5c4.webp)](/assets/localized/figures/en/08e8f343f86572e5f5c4.webp)

RK3528・CN・PDF 32

[![RK3528A · RK3528/RK3528A DDR:トポロジー、レール、交換ルールとPCB・PDF 27](/assets/localized/figures/en/17facd0f1a8c86252b10.webp)](/assets/localized/figures/en/17facd0f1a8c86252b10.webp)

RK3528A・CN・PDF 27

[![RK3528A · RK3528/RK3528A DDR:トポロジー、レール、交換ルールとPCB・PDF 30](/assets/localized/figures/en/1b9ef39233f9ecfb5bc6.webp)](/assets/localized/figures/en/1b9ef39233f9ecfb5bc6.webp)

RK3528A・CN・PDF 30

[![RK3528A · RK3528 / RK3528A DDR:トポロジー、レール、交換ルールとPCB·PDF 28](/assets/localized/figures/en/6d576043db758bc41382.webp)](/assets/localized/figures/en/6d576043db758bc41382.webp)

RK3528A・CN・PDF 28

[![RK3528A · RK3528/RK3528A DDR:トポロジー、レール、交換ルールとPCB・PDF 31](/assets/localized/figures/en/c11332ce23887cfa2620.webp)](/assets/localized/figures/en/c11332ce23887cfa2620.webp)

RK3528A・CN・PDF 31

[![RK3528A · RK3528/RK3528A DDR:トポロジー、レール、交換ルールとPCB・PDF 32](/assets/localized/figures/en/dd1e8fca90aa10eff9e3.webp)](/assets/localized/figures/en/dd1e8fca90aa10eff9e3.webp)

RK3528A・CN・PDF 32

## 開発・文書化 {#development-and-documentation}

独自のドキュメントからArmSoM製品を選択します。このシリーズは、ArmSoMがRK3528 / RK3528Aボードを提供すると主張していません。 既存のArmSoMボードのインターフェースとソフトウェア経験により、ワークフローを通知できますが、これらの電圧、ピン、PCBルールは変更できません。

- [ArmSoM](https://www.armsom.org/)・[ArmSoM Docs](https://docs.armsom.org/)
- [RK3528/RK3528A ハードウェア設計:9つの工学トピック](/ja/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528/RK3528A パワーデザイン:レールを分離、シーケンシング、ロードチェック](/ja/articles/rk3528-rk3528a-power-sequencing/)
- [RK3528/RK3528A ストレージおよびワイヤレスインターフェース: eMMC、FSPI、SDMMC、SDIO](/ja/articles/rk3528-rk3528a-storage-sdio-design/)
