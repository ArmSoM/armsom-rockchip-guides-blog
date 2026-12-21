---
title: RK3528/RK3528Aの貯蔵および無線インターフェイス:eMMC、FSPI、SDMMCおよびSDIO
description: RK3528/RK3528Aの貯蔵および無線インターフェイス:eMMC、FSPI、SDMMCおよびSDIO。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。
excerpt: RK3528/RK3528Aの貯蔵および無線インターフェイス:eMMC、FSPI、SDMMCおよびSDIO。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。
translation_key: rk3528-rk3528a-storage-sdio-design
slug: rk3528-rk3528a-storage-sdio-design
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
image: /assets/localized/figures/en/562003e82eddaa67d5c1.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3528/RK3528Aの貯蔵および無線インターフェイス:eMMC、FSPI、SDMMCおよびSDIO

このエンジニアリングトピックは、中国RK3528 V1.0(2023-05-25)とRK3528A V1.0(2023-07-12)のハードウェアガイドに基づいています。 PDFの逐次翻訳ではありません。 議論された章は、ドロップインチップの互換性を確立しない密接に整列されます。 オフィシャル[Sige1ボードのドキュメンテーション](https://docs.armsom.org/armsom-sige1)は、ArmSoM [Sige1](https://www.armsom.org/sige1)でRK3528を識別し、関連するアプリケーションを評価する製品を提供します。 これは、RK3528AボードとしてSige1を識別したり、チップの交換性を確立しません。 SoC 参照回路は Sige1 の回路図ではありません。 実際の製品にピン、パッケージ、BSP/SDK、カーネル、ボードリビジョンを確認します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**§2.1.7–2.1.8;§2.3.1; PDF 32–36、50–54、145–147**

## eMMCとFSPIを共有リソースとして計画する {#plan-emmc-and-fspi-as-shared-resources}

eMMC および VCCIO1_VCC (1.8V/3.3V) のFSPI 共有ピン; それらを 2 つの無条件同時同時同時同時インターフェイスとして扱いません。 eMMCは5.1、1/4/8bitおよびHS400を支えます。 CMDとD0、SoCのCLKで22Ω、eMMCでのストロボで0Ωを外部10kΩのプルアップを準備し、47kΩのプルダウンを規定します。 SoC IO の単一供給は記憶装置 VCC/VCCQ の配列の条件を取除いません。 デバイス置換には、サポートリストとブートファームウェアのレビューも必要です。

## ブートの貯蔵のためのFSPIを使用して下さい {#use-fspi-for-boot-storage}

FSPIは、シリアルNOR/NAND、SDR、1/2/4線モードをサポートしています。通常のSPI周辺機器に使用しているガイドは、ディスクリージャーをサポートします。 IOドメインにFlashサプライがマッチする必要がございます。 SoC で CLK 上で D2/D3 と 22Ω の外部プルアップを 10kΩ にリザーブします。 eMMCのルーティングの参照は50Ω±10%、CLK/STRB-toデータ不一致<120mil、長さ<3inおよび好ましく2つのビアをです。 FSPIは50Ω±10%、CLK-toデータ不一致<200milと長さ<4in.)を使用します。 コネクターや娘ボードを含む完全なチャネルに制限を適用します。

## SDIOワイヤレスからSDMMCを分離 {#separate-sdmmc-boot-from-sdio-wireless}

SDIO0/1はVCCIO0/VCCIO3に属し、システムブートをサポートしていません。SDMMCは、サンプルされたSDMMC_DET状態にも依存します。 SDMMCデータ、コマンド、クロック使用22Ωシリーズ抵抗器、DET 100Ω。 SDIO CLK で 22Ω を保ち、短トレース信号の完全性からのデータ/コマンド抵抗を決定します。 SDMMC/SDIO ルーティングは、50Ω±10%、クロックツーデータ不一致 <120mil;長さ <4in のための 50MHz<CLK≤200MHz および CLK≤50MHz の <6in。 無線統合は、UART / PCMの方向、32.768kHzの広さとアンテナマッチングチェックも必要です。アンテナのキープを保持します。

## eMMCクロック抵抗器一貫性 {#emmc-clock-resistor-inconsistency}

PDFページ33の図2-23は、CLKシリーズ抵抗0Ωをラベル付けし、表2-5は22Ωを推奨します。 テキストはテーブルの推奨事項とイメージが変更されていないまま保存します。 ソース図をサイレント編集するのではなく、選択したデバイス、BSP、波形測定を介して実際の人口を解決します。

## 参照パラメータ {#reference-parameters}

| アイテム | ソース値 |
| --- | --- |
| eMMCの長さ | <3in の |
| FSPIの長さ | <4インチ |
| eMMC CMD/D0の引き | 10kΩ |
| SDIO ブート | サポートされていません |


## ソースイラストと場所 {#source-illustrations-and-locations}

対応する英語の原本は供給されません。 中国語PDFは、以下の4つの言語で、チップと物理的なページごとにラベルを付けて使用しています。 RK3528の画像はRK3528Aイメージとして提示されていません。

[![RK3528 · RK3528/RK3528A ストレージとワイヤレスインターフェイス: eMMC、FSPI、SDMMC、SDIO・PDF 33](/assets/localized/figures/en/562003e82eddaa67d5c1.webp)](/assets/localized/figures/en/562003e82eddaa67d5c1.webp)

RK3528・CN・PDF 33

[![RK3528 · RK3528/RK3528A ストレージとワイヤレスインターフェイス: eMMC、FSPI、SDMMC、SDIO・PDF 52](/assets/rk3528-hardware-series/rk3528-p52.webp)](/assets/rk3528-hardware-series/rk3528-p52.webp)

RK3528・CN・PDF 52

[![RK3528 · RK3528/RK3528A ストレージとワイヤレスインターフェイス: eMMC、FSPI、SDMMC、SDIO・PDF 35](/assets/localized/figures/en/e8ebfa6ca96512cf017d.webp)](/assets/localized/figures/en/e8ebfa6ca96512cf017d.webp)

RK3528・CN・PDF 35

[![RK3528A · RK3528/RK3528A ストレージとワイヤレスインターフェイス: eMMC、FSPI、SDMMC、SDIO・PDF 33](/assets/localized/figures/en/e20eb148771342295177.webp)](/assets/localized/figures/en/e20eb148771342295177.webp)

RK3528A・CN・PDF 33

[![RK3528A · RK3528/RK3528A ストレージとワイヤレスインターフェイス: eMMC、FSPI、SDMMC、SDIO・PDF 52](/assets/rk3528-hardware-series/rk3528a-p52.webp)](/assets/rk3528-hardware-series/rk3528a-p52.webp)

RK3528A・CN・PDF 52

[![RK3528A · RK3528/RK3528A ストレージとワイヤレスインターフェイス: eMMC、FSPI、SDMMC、SDIO・PDF 35](/assets/localized/figures/en/9b20c2551f0c1bfadac1.webp)](/assets/localized/figures/en/9b20c2551f0c1bfadac1.webp)

RK3528A・CN・PDF 35

## 開発・文書化 {#development-and-documentation}

独自のドキュメントからArmSoM製品を選択します。このシリーズは、ArmSoMがRK3528 / RK3528Aボードを提供すると主張していません。 既存のArmSoMボードのインターフェースとソフトウェア経験により、ワークフローを通知できますが、これらの電圧、ピン、PCBルールは変更できません。

- [ArmSoM](https://www.armsom.org/)・[ArmSoM Docs](https://docs.armsom.org/)
- [RK3528/RK3528A ハードウェア設計:9つの工学トピック](/ja/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528/RK3528A DDR:トポロジー、レール、交換ルールとPCB](/ja/articles/rk3528-rk3528a-ddr-circuit-routing/)
- [RK3528 / RK3528A USBとPCIe:共有PHYとチャンネルレビュー](/ja/articles/rk3528-rk3528a-usb-pcie-design/)
