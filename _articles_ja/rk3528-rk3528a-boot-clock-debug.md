---
title: RK3528/RK3528Aのブートおよびデバッハ:クロック、リセット、マスクロームおよびUART
description: 'RK3528/RK3528A ブートおよびデバッハ: クロック、リセット、マスクロームおよび UART。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。'
excerpt: 'RK3528/RK3528A ブートおよびデバッハ: クロック、リセット、マスクロームおよび UART。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。'
translation_key: rk3528-rk3528a-boot-clock-debug
slug: rk3528-rk3528a-boot-clock-debug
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
image: /assets/localized/figures/en/e08c4db7ca03d1f4b835.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3528/RK3528Aのブートおよびデバッハ:クロック、リセット、マスクロームおよびUART

このエンジニアリングトピックは、中国RK3528 V1.0(2023-05-25)とRK3528A V1.0(2023-07-12)のハードウェアガイドに基づいています。 PDFの逐次翻訳ではありません。 議論された章は、ドロップインチップの互換性を確立しない密接に整列されます。 オフィシャル[Sige1ボードのドキュメンテーション](https://docs.armsom.org/armsom-sige1)は、ArmSoM [Sige1](https://www.armsom.org/sige1)でRK3528を識別し、関連するアプリケーションを評価する製品を提供します。 これは、RK3528AボードとしてSige1を識別したり、チップの交換性を確立しません。 SoC 参照回路は Sige1 の回路図ではありません。 実際の製品にピン、パッケージ、BSP/SDK、カーネル、ボードリビジョンを確認します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**§2.1.1–2.1.5;§2.3.2;PDF 18–23, 54–55**

## 24MHzオシレータは、スタートアップチェックよりも多くのニーズに対応 {#a-24mhz-oscillator-needs-more-than-a-startup-check}

XOUT24M の 22Ω 電流制限抵抗器を保ち、XOUT24M と XIN24M 間の 1MΩ 抵抗器を任意に変更しないでください。 水晶CLは12pFを超過してはならない。 示された18pFコンデンサーは参照の水晶に属します;選択された水晶およびPCBのparasiticsのための再計算のローディング。 ガイドは、C0G/NP0コンデンサーと4パッドのクリスタルをよく接続します。 起動、周波数、振幅、温度動作を確認します。プローブの読み込みは結果を変更できます。

## 生産によるブート構成を保存 {#preserve-boot-configuration-through-production}

NPORは活動的な低域であり、外部プルアップはPMUIO_VCC3V3ドメインを使用する必要があります。 ブートメディアには、FSPI、eMMC、SDMMCが含まれています。 USB2 OTGは、有効なブートイメージが利用できない場合は、コードをダウンロードします。 SARADC_IN0はブートオーダーを予約し、再割り当てされてはならない。 LEVEL1 ソース構成は、Smemarom の低速化を引き出します。SARADC_IN1 は、Recovery を機能し、1.8V への 10kΩ プルアップが必要です。 これらの信号、OTG、VBUSDETをエンクロージャアセンブリの後にアクセス可能な回復パスとして保存します。

## SD検出はまたデバッグ機能を選びます {#sd-detection-also-selects-the-debug-function}

リセットリリース時、 SDMMC_DETN 低いはSDMMCおよび高い選択CPU JTAGを、従ってパワーアップの前にレベルを確立します。 後日、IOMUXの制御を取ることができます。 デフォルトデバッグポートは UART0_RX_M0 / UART0_TX_M0 1500000bps で、同じ M0 グループを両方信号に使用してください。 ガイドは100Ωシリーズ抵抗とAを推薦します 2.54mm ヘッダー、またはテストポイントより大きい 0.7mm ヘッダーが非現実的である場合。 ガイドリビジョンでは、MCU JTAGはご利用者様向けに公開しておりません。

## 参照パラメータ {#reference-parameters}

| アイテム | ソース値 |
| --- | --- |
| 水晶CLの限界 | 12pFの |
| 24MHzの許容 | ±0.20ppm |
| SARADC入力レンジ | 0–1.8V;10bit;1MS/s |
| ドウガウアート | UART0_M0;1500000bps |


## ソースイラストと場所 {#source-illustrations-and-locations}

対応する英語の原本は供給されません。 中国語PDFは、以下の4つの言語で、チップと物理的なページごとにラベルを付けて使用しています。 RK3528の画像はRK3528Aイメージとして提示されていません。

[![RK3528・RK3528/RK3528A 起動とデバッグ:クロック、リセット、マスク、UART・PDF 18](/assets/localized/figures/en/e08c4db7ca03d1f4b835.webp)](/assets/localized/figures/en/e08c4db7ca03d1f4b835.webp)

RK3528・CN・PDF 18

[![RK3528・RK3528/RK3528A 起動とデバッグ:クロック、リセット、マスクローム、UART・PDF 20](/assets/localized/figures/en/3d6a4abb8685dd006751.webp)](/assets/localized/figures/en/3d6a4abb8685dd006751.webp)

RK3528・CN・PDF 20

[![RK3528・RK3528/RK3528A ブートとデバッグ:クロック、リセット、マスクローム、UART・PDF 19](/assets/localized/figures/en/cc0b81223ea3698544db.webp)](/assets/localized/figures/en/cc0b81223ea3698544db.webp)

RK3528・CN・PDF 19

[![RK3528A・RK3528/RK3528A 起動とデバッグ:クロック、リセット、マスク、UART・PDF 18](/assets/localized/figures/en/9e4c17f6536f255085d6.webp)](/assets/localized/figures/en/9e4c17f6536f255085d6.webp)

RK3528A・CN・PDF 18

[![RK3528A・RK3528/RK3528A 起動とデバッグ:クロック、リセット、マスクローム、UART・PDF 20](/assets/localized/figures/en/955db56ab7d87f16e415.webp)](/assets/localized/figures/en/955db56ab7d87f16e415.webp)

RK3528A・CN・PDF 20

[![RK3528A・RK3528/RK3528A ブートとデバッグ:クロック、リセット、マスクローム、UART・PDF 19](/assets/localized/figures/en/3ed939ce07fb691be03f.webp)](/assets/localized/figures/en/3ed939ce07fb691be03f.webp)

RK3528A・CN・PDF 19

## 開発・文書化 {#development-and-documentation}

独自のドキュメントからArmSoM製品を選択します。このシリーズは、ArmSoMがRK3528 / RK3528Aボードを提供すると主張していません。 既存のArmSoMボードのインターフェースとソフトウェア経験により、ワークフローを通知できますが、これらの電圧、ピン、PCBルールは変更できません。

- [ArmSoM](https://www.armsom.org/)・[ArmSoM Docs](https://docs.armsom.org/)
- [RK3528/RK3528A ハードウェア設計:9つの工学トピック](/ja/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528/RK3528A パワーデザイン:レールを分離、シーケンシング、ロードチェック](/ja/articles/rk3528-rk3528a-power-sequencing/)
