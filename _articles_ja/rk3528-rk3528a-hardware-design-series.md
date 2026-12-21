---
title: RK3528/RK3528Aのハードウェア設計:9つの工学トピック
description: RK3528/RK3528Aのハードウェア設計:9つの工学トピック。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。
excerpt: RK3528/RK3528Aのハードウェア設計:9つの工学トピック。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。
translation_key: rk3528-rk3528a-hardware-design-series
slug: rk3528-rk3528a-hardware-design-series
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
image: /assets/rk3528-hardware-series/rk3528-p18.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3528/RK3528Aのハードウェア設計:9つの工学トピック

このエンジニアリングトピックは、中国RK3528 V1.0(2023-05-25)とRK3528A V1.0(2023-07-12)のハードウェアガイドに基づいています。 PDFの逐次翻訳ではありません。 議論された章は、ドロップインチップの互換性を確立しない密接に整列されます。 オフィシャル[Sige1ボードのドキュメンテーション](https://docs.armsom.org/armsom-sige1)は、ArmSoM [Sige1](https://www.armsom.org/sige1)でRK3528を識別し、関連するアプリケーションを評価する製品を提供します。 これは、RK3528AボードとしてSige1を識別したり、チップの交換性を確立しません。 SoC 参照回路は Sige1 の回路図ではありません。 実際の製品にピン、パッケージ、BSP/SDK、カーネル、ボードリビジョンを確認します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。

## デザイン段階から読む {#read-by-design-stage}

1. [RK3528/RK3528A 起動とデバッグ:クロック、リセット、マスクローム、UART](/ja/articles/rk3528-rk3528a-boot-clock-debug/)
2. [RK3528/RK3528A パワーデザイン:レールを分離、シーケンシング、ロードチェック](/ja/articles/rk3528-rk3528a-power-sequencing/)
3. [RK3528/RK3528A DDR:トポロジー、レール、交換ルールとPCB](/ja/articles/rk3528-rk3528a-ddr-circuit-routing/)
4. [RK3528/RK3528A ストレージおよびワイヤレスインターフェース: eMMC、FSPI、SDMMC、SDIO](/ja/articles/rk3528-rk3528a-storage-sdio-design/)
5. [RK3528 / RK3528A USBとPCIe:共有PHYとチャンネルレビュー](/ja/articles/rk3528-rk3528a-usb-pcie-design/)
6. [RK3528/RK3528A ディスプレイとオーディオ:HDMI、CVBS、TSI、アナログレイアウト](/ja/articles/rk3528-rk3528a-display-audio-design/)
7. [RK3528/RK3528A ネットワーキングと制御: RGMII、PHY、UART、I2C、PWM](/ja/articles/rk3528-rk3528a-ethernet-control-interfaces/)
8. [RK3528/RK3528A PCBレビュー: スタックアップ、ファンアウト、パスと保護](/ja/articles/rk3528-rk3528a-pcb-stackup-signal-integrity/)
9. [RK3528/RK3528A熱設計と生産:冷却、リフロー、湿気制御](/ja/articles/rk3528-rk3528a-thermal-assembly-storage/)

## 2つのソースが使用される方法 {#how-the-two-sources-are-used}

RK3528 と RK3528A それぞれ別の 164 ページ V1.0 ガイドがあります。 チップ固有のソースイメージを保持しながら、密接に整列されたエンジニアリングトピックを1つの読み取りパスに結合します。 同様の章では、同一のパッケージ、ピン、ファームウェアが確立されていないため、選択した部分のPinOut、TRM、SDKを確認してください。

## 開発・文書化 {#development-and-documentation}

独自のドキュメントからArmSoM製品を選択します。このシリーズは、ArmSoMがRK3528 / RK3528Aボードを提供すると主張していません。 既存のArmSoMボードのインターフェースとソフトウェア経験により、ワークフローを通知できますが、これらの電圧、ピン、PCBルールは変更できません。

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)
