---
title: RK3506 DDR、eMMCおよびFSPI:回路およびルーティング
description: RK3506 DDR、eMMCおよびFSPI:回路およびルーティング。 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
excerpt: 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
translation_key: rk3506-ddr-storage-hardware-design
slug: rk3506-ddr-storage-hardware-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- CM1
- Forge1
tags:
- RK3506
- ハードウェア設計
- ArmSoM
image: /assets/localized/figures/en/64993f05322c0f0d4cc5.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3506 DDR、eMMCおよびFSPI:回路およびルーティング

RK3506ハードウェア設計ガイドV1.0(2024-09)に基づく、G2とB/Jをカバー。 パッケージ、メモリ、レール、ピンをバリアントで確認し、ボードのドキュメントに対するCM1/Forge1インターフェイスを検証します。 このページの翻訳は、エンジニアリングのトピックの記事です。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。 実際のSDK/BSP、カーネル、ファームウェアの検証

RK3506ハードウェア設計Guide_V1.0_20240904_CN.pdf**・§2.1.6–2.1.8;§3.3.9–3.3.12

## 内部対外 DDR {#internal-versus-external-ddr}

G2 は統合します 128MB DDR3L 、供給された外部に 1.35V ローカルデコレーションで。 B/Jは外部に使用します DDR2/DDR3/DDR3L 16bit チャンネルで、文書化 1GB アドレス制限は、インストールされていないコントローラ機能です CM1 またはForge1メモリ。 典型的な DDR_VDDQ は、 1.5V のための DDR3, 1.35V のための DDR3L とりあえず 1.8V のための DDR2 . . . 再注文はしない CA. DQスワップは、グループ内でまたはグループ全体として、任意のリマッピングではなく、許可されます。 コントローラーを離れる DDR_RZQ 開くが、接続する DDR3 /3L装置 ZQ～240Ω1%を地上へ コントローラーを保って下さい DDR_VDDQ セルフリフレッシュ中にDRAM VDD/VDDQが搭載されています。

## DDR を PCB ルールに制限する {#put-ddr-limits-into-the-pcb-rules}

DDR2/3Lテーブルは、50Ω±10%のシングルエンドと100Ω±10%の差分を指定します。 バイト内で、DQ/DM-to-DQSの不一致は≤50milです;アドレス/制御-CLK ≤100mil;DQSおよびCLKの対対対対対対対の不一致≤12mil;DQSにCLK ≤450mil。 レイヤーを変更する際に信号の中央に25milのセンターを経由して地上に戻り、参照の継続を維持し、≥3Wの蛇口間隔を使用します。 ベンダーテンプレートは、DDRデバイスとファームウェアにマッチする必要があります。その資格は新しいボードを修飾しません。

## このeMMCを8ビットHS400として記述しないで下さい {#do-not-describe-this-emmc-as-eight-bit-hs400}

詳細はこちら eMMC SDMMC、指定4.51、1/4bitの幅を使用し、 DDR50 . . . SoCクロック出力でD0とCMDおよび22Ωに推奨10kΩのプルアップを追加。他のデータは内部プルアップを使用します。 ブートFSPIはNOR/NAND、SDRおよび1/2/4ワイヤーをオンに支えます VCCIO2 . . . CLKのSoC付近のD2/D3および22Ωの10kΩのプルアップを予約します。同じドメイン供給からのパワーフラッシュ。 PCBの参照: eMMC <3in、FSPI <4in、クロック/データ不一致で50Ω±10%のシングルエンド<100mil。 実際のSDKのデバイスリストに対する、コールドブート、リカバリ、持続的な読み取り/書き込みおよび電源損失の回復を検証します。

## DDR2/DDR3/DDR3Lのルーティング パラメータ {#ddr2--ddr3--ddr3l-routing-parameters}

| チェック | 源の条件 |
| --- | --- |
| シングルエンドインピーダンス | 50Ω ±10% |
| 差分インピーダンス | 100Ω ±10% |
| バイト内: DQ/DM から DQS の不一致 | ≤50mil |
| CS/ODT/CKE から CLK の不一致 | ≤100mil |
| CLK の不一致への他のアドレス/制御 | ≤100mil |
| DQS_P/DQS_N;CLK_P/CLK_Nの対外不一致 | ≤12mil |
| DQS から CLK の不一致 | ≤450mil |
| バイト間、バイト内のDQ-to-DQ | ≥2W |
| DQ-to-DQSとCLK-to-otherの間隔 | 推薦された≥3W;最低2W |

出典:表3-17と3-18、PDF132–133。 Wはトレース幅です。 ミルを指定しながら、いくつかのソース見出しは長さの不一致 “遅延差” を呼び出します。長さの単位は時間として扱うのではなく保持します。

## 完全なRK3506B/J DDR PHY信号の地図 {#complete-rk3506bj-ddr-phy-signal-map}

| パッケージ ピン | DDR3 / DDR3L | DDR2 |
| --- | --- | --- |
| V23 | DDR3_A0 | DDR2_A3 |
| W20 | DDR3_A1 | DDR2_A4 |
| V22 | DDR3_A2 | DDR2_A7 |
| 1N13 | DDR3_A3 | DDR2_A1 |
| W18 | DDR3_A4 | DDR2_A2 |
| 1N14 | DDR3_A5 | DDR2_A5 |
| Y20 | DDR3_A6 | DDR2_A6 |
| T22 | DDR3_A7 | DDR2_A9 |
| Y21 | DDR3_A8 | DDR2_A8 |
| U22 | DDR3_A9 | DDR2_A12 |
| W17 | DDR3_A10 | DDR2_RASN |
| W22 | DDR3_A11 | DDR2_A11 |
| W23 | DDR3_A12 | DDR2_A0 |
| T23 | DDR3_A13 | DDR2_A13 |
| Y22 | DDR3_A14 | DDR2_A14 |
| Y17 | DDR3_A15 | DDR2_A15 |
| 1M9 | DDR3_WEN | DDR2_BA1 |
| 1N8 | DDR3_CASN | DDR2_BA0 |
| 1M8 | DDR3_RASN | DDR2_WEN |
| 1N12 | DDR3_BA0 | DDR2_A10 |
| Y18 | DDR3_BA1 | DDR2_CASN |
| 1N9 | DDR3_BA2 | DDR2_BA2 |
| W15 | DDR_CKE | DDR_CKE |
| 1M11 | DDR_CSN | DDR_CSN |
| 1N10 | DDR_ODT | DDR_ODT |
| 1M13 | DDR3_RESET | -- |
| Y14 | DDR_CLKP | DDR_CLKP |
| W14 | DDR_CLKN | DDR_CLKN |
| Y13 | DDR_DQ0 | DDR_DQ0 |
| Y12 | DDR_DQ1 | DDR_DQ1 |
| Y11 | DDR_DQ2 | DDR_DQ2 |
| 1M6 | DDR_DQ3 | DDR_DQ3 |
| 1M5 | DDR_DQ4 | DDR_DQ4 |
| 1N6 | DDR_DQ5 | DDR_DQ5 |
| W9 | DDR_DQ6 | DDR_DQ6 |
| 1N5 | DDR_DQ7 | DDR_DQ7 |
| 1N4 | DDR_DM0 | DDR_DM0 |
| Y10 | DDR_DQS0P | DDR_DQS0P |
| W10 | DDR_DQS0N | DDR_DQS0N |
| Y7 | DDR_DQ8 | DDR_DQ8 |
| W7 | DDR_DQ9 | DDR_DQ9 |
| Y6 | DDR_DQ10 | DDR_DQ10 |
| Y3 | DDR_DQ11 | DDR_DQ11 |
| W6 | DDR_DQ12 | DDR_DQ12 |
| Y2 | DDR_DQ13 | DDR_DQ13 |
| 1N1 | DDR_DQ14 | DDR_DQ14 |
| 1N2 | DDR_DQ15 | DDR_DQ15 |
| 1M4 | DDR_DM1 | DDR_DM1 |
| Y4 | DDR_DQS1P | DDR_DQS1P |
| W4 | DDR_DQS1N | DDR_DQS1N |

ソース:テーブル2-4、PDF28-30。 `1N13`や`1M9`などのピンのスペルは正確に保持されます。 主要な文字を除去するのではなくPCB製造前の公式B / JパッケージPinOutを確認します。 CATアドレス/コマンド信号は交換できません。 DQは、参照設計と初期化設定の対象としてグループ全体またはグループ内で交換できます。 `DDR_RZQ` を開いたままにします。DDR3/DDR3L デバイス ZQ を 240Ω、1% を介して地面に接続します。 自己リフレッシュ保持には、コントローラー`DDR_VDDQ`とデバイス`VDD/VDDQ`の両方が必要です。 この表は、G2 の外部 DDR ピンを記述したり、CM1/Forge1 がこれらの信号を露出していることを証明したりしません。

## ソース図とレビューページ {#source-figures-and-review-pages}

中国語のみのオリジナルは、このバッチでご利用いただけます。 同じソースイメージを4言語で使用し、図文を保持する。画像ラベルは翻訳されていない。 編集可能。 ページの数字は、物理的なPDFページです。

[![RK3506 DDR、eMMCおよびFSPI:回路とルーティング・PDF 28](/assets/localized/figures/en/64993f05322c0f0d4cc5.webp)](/assets/localized/figures/en/64993f05322c0f0d4cc5.webp)

PDF 112 データシート

[![RK3506 DDR、eMMCおよびFSPI:回路とルーティング・PDF 30](/assets/localized/figures/en/f7080a0d32f506552ed1.webp)](/assets/localized/figures/en/f7080a0d32f506552ed1.webp)

PDF 30 データシート

[![RK3506 DDR、eMMCおよびFSPI:回路とルーティング・PDF 32](/assets/localized/figures/en/07f73b678aebefd2aa07.webp)](/assets/localized/figures/en/07f73b678aebefd2aa07.webp)

PDF 32 データシート

[![RK3506 DDR、eMMCおよびFSPI:回路とルーティング・PDF 34](/assets/localized/figures/en/1e8bd6999aa07ed02d22.webp)](/assets/localized/figures/en/1e8bd6999aa07ed02d22.webp)

PDF 346 データシート

[![RK3506 DDR、eMMCおよびFSPI:回路とルーティング・PDF 130](/assets/localized/figures/en/a8e251b7e372be2fb891.webp)](/assets/localized/figures/en/a8e251b7e372be2fb891.webp)

PDF 135 データシート

## ArmSoM製品とドキュメント {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1)・[CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1)・[Forge1 Docs](https://docs.armsom.org/armsom-forge1)

## 続きを読みます {#continue-reading}

- [シリーズ内容](/ja/articles/rk3506-hardware-design-series/)
- [RK3506 最小システム:クロック、リセット、回復](/ja/articles/rk3506-clock-boot-reset-design/)
- [RK3506 パワードメイン: G2, B/J およびキャリア境界](/ja/articles/rk3506-power-domains-design/)
- [RK3506 ディスプレイ, USB, RM_IO 割賦](/ja/articles/rk3506-display-usb-io-design/)
- [RK3506 音声設計:SAI、PDM、ASRC、DSM](/ja/articles/rk3506-audio-hardware-design/)
- [RK3506 産業用インターフェース:RMII、FlexBus、DSMC、制御](/ja/articles/rk3506-industrial-bus-hardware-design/)
- [RK3506 熱、ESDおよび生産レビュー](/ja/articles/rk3506-thermal-esd-production-design/)
