---
title: RK3506の最低システム:時計、リセットおよび回復
description: RK3506の最低システム:時計、リセットおよび回復。 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
excerpt: 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
translation_key: rk3506-clock-boot-reset-design
slug: rk3506-clock-boot-reset-design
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
image: /assets/localized/figures/en/21a76a0012720e82dfd6.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3506の最低システム:時計、リセットおよび回復

RK3506ハードウェア設計ガイドV1.0(2024-09)に基づく、G2とB/Jをカバー。 パッケージ、メモリ、レール、ピンをバリアントで確認し、ボードのドキュメントに対するCM1/Forge1インターフェイスを検証します。 このページの翻訳は、エンジニアリングのトピックの記事です。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。 実際のSDK/BSP、カーネル、ファームウェアの検証

RK3506ハードウェア設計Guide_V1.0_20240904_CN.pdf** ·§2.1.1–2.1.5;§2.3.2;§3.3.1

## 24MHzと睡眠時計 {#24mhz-and-the-sleep-clock}

OSC_XOUT で 22Ω抵抗器を保ち、XOUT と XIN の間で 1MΩ抵抗器を任意に変えないでください。 示された18pFの負荷コンデンサーは参照の水晶、ないすべての水晶に属します:CLおよび寄生虫からそれらを計算して下さい。 室温許容差を±20ppm以内に保って下さい;C0G/NP0コンデンサーおよび4ピン水晶は推薦されます。 同じ側にクリスタルを閉じ、その投影とXIN/XOUT領域から関連のないルートを維持し、連続隣接した地面を維持し、200〜300milごとにガードをステッチします。

## パワーアーキテクチャへのマッチリセット {#match-reset-to-the-power-architecture}

NPORは活動的な低さです。 ピンで10nFフィルタを置き、リモートボタンでのみフィルタリングするのではなく、ピンにフィルタをかけます。 外部のオープンドレインウォッチドッグは、分離供給設計でNPORに接続します。 RK801-1スキームは、参照回路に示すようにTSADC_CTRLも関与しています。 TSADC_CTRLはRM_IO21で固定され、移動できません。 IOドメイン電圧に周辺クロックを合わせます。 24MHzを停止する前に、ウェイクソースがそれに依存しないことを確認してください。 外部32.768kHzは、0.7×VDDからVDDへの±30ppm、45〜55%の義務と振幅を必要とします。

## 回復をアクセス可能に保って下さい {#keep-recovery-accessible}

SARADC_IN0は、一般的な入力ではなく、ブートの選択のために予約されます。 グラウンド化されたLEVEL1構成は、Somaromに入ります。 SARADC_IN1回復入力を10kΩに1.8Vに引き込み、ボタンやテストポイントを露出させます。 使用される ADC ピンは SoC の近く 1nF を必要とします; ボタン パスは 100Ω の前にESD の保護を渡します。 USB OTG0は、このガイドで実装されたダウンロードポートです。 SPI2APBはブートテーブルに現れますが、テキストはソフトウェアはまだ開発されていないと述べています。USBの回復パスを交換しないでください。 記録レール、24MHz、NPOR、シリアル出力、立ち上げ時にPCの列挙。

## ソース図とレビューページ {#source-figures-and-review-pages}

中国語のみのオリジナルは、このバッチでご利用いただけます。 同じソースイメージを4言語で使用し、図文を保持する。画像ラベルは翻訳されていない。 編集可能。 ページの数字は、物理的なPDFページです。

[![RK3506の最低システム:時計、リセットおよび回復・PDF 20](/assets/localized/figures/en/21a76a0012720e82dfd6.webp)](/assets/localized/figures/en/21a76a0012720e82dfd6.webp)

PDF 20 データシート

[![RK3506の最低システム:時計、リセットおよび回復•PDF 24](/assets/localized/figures/en/933351f5e3da0a514cee.webp)](/assets/localized/figures/en/933351f5e3da0a514cee.webp)

PDF 24 データシート

[![RK3506の最低システム:時計、リセットおよび回復・PDF 25](/assets/localized/figures/en/a57d4c1073e93e4e0d93.webp)](/assets/localized/figures/en/a57d4c1073e93e4e0d93.webp)

PDF 25 データシート

[![RK3506の最低システム:時計、リセットおよび回復・PDF 54](/assets/localized/figures/en/c6fdc238d23dfa8e2a8a.webp)](/assets/localized/figures/en/c6fdc238d23dfa8e2a8a.webp)

PDF 61 データシート

[![RK3506の最低システム:時計、リセットおよび回復・PDF 100](/assets/localized/figures/en/a247c7b91490f3ecc044.webp)](/assets/localized/figures/en/a247c7b91490f3ecc044.webp)

PDF 100 データシート

## ArmSoM製品とドキュメント {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1)・[CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1)・[Forge1 Docs](https://docs.armsom.org/armsom-forge1)

## 続きを読みます {#continue-reading}

- [シリーズ内容](/ja/articles/rk3506-hardware-design-series/)
- [RK3506 パワードメイン: G2, B/J およびキャリア境界](/ja/articles/rk3506-power-domains-design/)
- [RK3506 DDR、eMMCおよびFSPI:回路とルーティング](/ja/articles/rk3506-ddr-storage-hardware-design/)
- [RK3506 ディスプレイ, USB, RM_IO 割賦](/ja/articles/rk3506-display-usb-io-design/)
- [RK3506 音声設計:SAI、PDM、ASRC、DSM](/ja/articles/rk3506-audio-hardware-design/)
- [RK3506 産業用インターフェース:RMII、FlexBus、DSMC、制御](/ja/articles/rk3506-industrial-bus-hardware-design/)
- [RK3506 熱、ESDおよび生産レビュー](/ja/articles/rk3506-thermal-esd-production-design/)
