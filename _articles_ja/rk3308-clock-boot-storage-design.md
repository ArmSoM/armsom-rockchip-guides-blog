---
title: RK3308のブートおよび貯蔵:クロック、FLASH_SELおよび回復
description: RK3308のブートおよび貯蔵:クロック、FLASH_SELおよび回復。 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
excerpt: 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
translation_key: rk3308-clock-boot-storage-design
slug: rk3308-clock-boot-storage-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- P2pro
tags:
- RK3308
- ハードウェア設計
- ArmSoM
image: /assets/localized/figures/en/96aca57fba4eadca2baf.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3308のブートおよび貯蔵:クロック、FLASH_SELおよび回復

RK3308ハードウェア設計ガイドV1.0(2018-09-14)に基づいて、2023 V1.1の互換性ノートを使用して、バリアント境界を特定します。 P2 Pro は RK3308B-S を使用します。歴史的な参照は、ボードのデザインを置き換えません。 このページの翻訳は、ページごとの完全ではありません。 ソース値はArmSoM測定ではありません。 実際のインターフェース、SDK/BSP、カーネル、ファームウェアを基板のリビジョンにチェックします。

**RK3308硬件设计指南_V1.0_20180914.pdf** · §2.1; §2.4.1; §2.4.6–2.4.7

## 歴史あるスコープを明示的に保つ {#keep-the-historical-scope-explicit}

2018 V1.0ガイドは、P2 Proで使用しているRK3308B-Sの完全要件ではなく、RK3308/RK3308Gを説明しています。 その時計の参照は24MHz、±20ppmおよびESR≤40Ωです。 15pFローディングはクリスタル固有の例です。 NPORは、1.8Vドメインで有効です。参照先はNPOR_BYPASSで内部リセットを有効にします。 リファレンス3.3Vにとどまる内部リセットのために監視されるVCC_IOを、3.0V要求します。 S のバリアントでは、新しい互換性文書もチェックします。

## ブート媒体および電圧を一緒に点検して下さい {#check-boot-media-and-voltage-together}

ドキュメントの起動優先順位はNANDです。 eMMC 、SPI のフラッシュ/SFC、SDMMC のそして USB OTG 装置。 FLASH_SEL は、 GPIO0_A4 (R3) 電源オンでサンプルされる: 0 は対応します VCCIO3=3.3V と 1 に 1.8V . . . リセット時に、このレベルを解除しないようにしてください。 eMMC は 8bit、4.5.1 です HS200 CMDキーなし、CLKで22Ω位、CMD/データが直接接続します。 SFCはNOR/NANDブートをサポートし、CLKでは22Ωも使用しています。 フラッシュデバイスをブートローダ、DDRの初期化とサポートリストにマッチします。マッチングインターフェイス標準はサポートを確立しません。

## SDカード対UARTデバッグ {#sd-card-versus-uart-debugging}

デフォルト UART2_M1 は SDMMC のピンを共有します。 TFカードが使用される場合、元のデバッグポートを想定するのではなく、UART2_M0をリザーブし、ソフトウェアで切り替えます。 SARADC_IN1は、ファームウェアの現在では、0Vで、起動中に100mVよりも多く保持し、PCがロックスブを検出した後、1.8Vにリリースします。 プルアップを保存し、35を超えるADCキーコードの間隔を使用します。 起動時に、デバイスをブラインドに置き換える前に、ROM、DDR初期化、ストレージ、またはカーネルで障害が発生したかどうかを識別します。

## ソース図とレビューページ {#source-figures-and-review-pages}

中国語のみのオリジナルは、このバッチでご利用いただけます。 同じソースイメージを4言語で使用し、図文を保持する。画像ラベルは翻訳されていない。 編集可能。 ページの数字は、物理的なPDFページです。

[![RK3308 ブートとストレージ: クロック, FLASH_SEL と回復 · PDF 17](/assets/localized/figures/en/96aca57fba4eadca2baf.webp)](/assets/localized/figures/en/96aca57fba4eadca2baf.webp)

PDF 17 データシート

[![RK3308のブートおよび貯蔵:時計、FLASH_SELおよび回復・PDF 18](/assets/localized/figures/en/10f6bee487be0ad98bae.webp)](/assets/localized/figures/en/10f6bee487be0ad98bae.webp)

PDF 18 データシート

[![RK3308のブートおよび貯蔵:時計、FLASH_SELおよび回復・PDF 20](/assets/localized/figures/en/5a0b0deabb4d4b0bec0d.webp)](/assets/localized/figures/en/5a0b0deabb4d4b0bec0d.webp)

PDF 20 データシート

[![RK3308 ブートとストレージ: クロック, FLASH_SEL と回復 · PDF 49](/assets/localized/figures/en/3956c0dee2d634fd79fa.webp)](/assets/localized/figures/en/3956c0dee2d634fd79fa.webp)

PDF 49 データシート

[![RK3308のブートおよび貯蔵:時計、FLASH_SELおよび回復・PDF 50](/assets/localized/figures/en/8ce5d565399a957c8778.webp)](/assets/localized/figures/en/8ce5d565399a957c8778.webp)

PDF 50 データシート

## ArmSoM製品とドキュメント {#armsom-products-and-documentation}

- [ArmSoM P2 Pro](https://www.armsom.org/product-page/p2pro)・[P2 Pro Docs](https://docs.armsom.org/armsom-p2pro)

## 続きを読みます {#continue-reading}

- [シリーズ内容](/ja/articles/rk3308-hardware-design-series/)
- [RK3308 パワーと DDR: レール、スタンバイ、S バリアント](/ja/articles/rk3308-power-ddr-hardware-design/)
- [RK3308 マイク配列:アナログ、I2S、PDM、ループバック](/ja/articles/rk3308-audio-array-hardware-design/)
- [RK3308周辺機器:USB、RMII、ディスプレイ、デバッグ](/ja/articles/rk3308-usb-network-peripheral-design/)
- [RK3308 熱、ESDおよび生産レビュー](/ja/articles/rk3308-thermal-esd-production-design/)
