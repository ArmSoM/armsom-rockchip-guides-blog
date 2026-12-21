---
title: RK3506の表示、USBおよびRM_IOの配分
description: RK3506の表示、USBおよびRM_IOの配分。 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
excerpt: 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
translation_key: rk3506-display-usb-io-design
slug: rk3506-display-usb-io-design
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
image: /assets/localized/figures/en/afab3e8a30201a13f20f.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3506の表示、USBおよびRM_IOの配分

RK3506ハードウェア設計ガイドV1.0(2024-09)に基づく、G2とB/Jをカバー。 パッケージ、メモリ、レール、ピンをバリアントで確認し、ボードのドキュメントに対するCM1/Forge1インターフェイスを検証します。 このページの翻訳は、エンジニアリングのトピックの記事です。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。 実際のSDK/BSP、カーネル、ファームウェアの検証

RK3506ハードウェア設計Guide_V1.0_20240904_CN.pdf**・§2.3.4–2.3.6;§3.3.3–3.3.4;§3.3.11

## 最初に表示パスを選択 {#select-one-display-path-first}

VOP は 1 つの港、文書化された最高 1280×1280@60Hz の RGB/BT1120/BT656/MCU か MIPI を、支えます。 インターフェイス名は同時表示を約束するために一緒に追加することはできません。 液晶CはVCCIO1に属し、パネルの電圧に一致しなければなりません。HSYNC/VSYNCおよびCLKの22Ωのソース側33Ωは推薦されます。 MIPI DSI TX には、1.5Gbps/Lane に 2 つのデータレーンがあります。 GPO として MIPI ピンを再利用すると、一般的な双方向 GPIO ではなく、 1.8V 出力を提供します。

## USBポートと保護 {#usb-ports-and-protection}

USB2.0 OTGポートの2つのうち、書き込みするためのOTG0を保存します。 G2は、B/Jが実行している間、OTG0 ID/VBUSDETを暴露しません。GPIOベースの検出は、PCが接続されているときにバックパワーを回避する必要がありますが、ボードはオフです。 DP/DMおよび100Ωの2.2ΩをIDで保持し、ホスト5Vのための現在の制限されたスイッチを使用して下さい。 回路の章は、PCBの章が≤0.4pFを推薦する3pFまでのESDの容量を可能にします。 参照を目視し、厳密な予算を eye-diagram の検証と使用して下さい。 USBルーティング:90Ω±10%、対面ミスマッチ<20mil、長さ<6in、できれば4倍以上6倍以上。

## RM_IOの柔軟性はまだ限界があります {#rm_io-flexibility-still-has-limits}

RM_IO0-31は、機能ID0-98を選択することができますが、特定の機能マップは1つのRM_IOピンだけを選択することができます。 行列は、PMUIOとVCCIO1に及ぶ。ドメイン間でのタイミング感度SAI/PDM/SPIを分割しないようにする。 I2Cの割れ目は等しい電圧を要求し、PMUIOは3.3Vで固定されます。 MIPI PCB の参照は 100Ω±10% の差動、対面ミスマッチ <6mil、クロックペアミスマッチ <18mil、長さ <6in およびできれば ≤4 ビアスです。 コネクターを割り当てる前に信号/機能/動力ドメインの行列を造り、そして船長だけより完全なチャネルを確かめて下さい。

## ソース図とレビューページ {#source-figures-and-review-pages}

中国語のみのオリジナルは、このバッチでご利用いただけます。 同じソースイメージを4言語で使用し、図文を保持する。画像ラベルは翻訳されていない。 編集可能。 ページの数字は、物理的なPDFページです。

[![RK3506ディスプレイ、USB、RM_IO割り当て・PDF 56](/assets/localized/figures/en/afab3e8a30201a13f20f.webp)](/assets/localized/figures/en/afab3e8a30201a13f20f.webp)

PDF 61 データシート

[![RK3506の表示、USBおよびRM_IOの配分 · PDF 60](/assets/localized/figures/en/30a821c00eb65a90a38d.webp)](/assets/localized/figures/en/30a821c00eb65a90a38d.webp)

PDF 60 データシート

[![RK3506ディスプレイ、USB、RM_IOの割り当て・PDF 62](/assets/localized/figures/en/2a179311b4b2f4c9cf0e.webp)](/assets/localized/figures/en/2a179311b4b2f4c9cf0e.webp)

PDF 61 データシート

[![RK3506ディスプレイ、USB、RM_IOの割り当て・PDF 64](/assets/localized/figures/en/8901a1ce89aed113b4f7.webp)](/assets/localized/figures/en/8901a1ce89aed113b4f7.webp)

PDF 64 データシート

[![RK3506ディスプレイ、USB、RM_IOの割り当て・PDF 121](/assets/localized/figures/en/4d08103334eccd577975.webp)](/assets/localized/figures/en/4d08103334eccd577975.webp)

PDF 121 データシート

[![RK3506ディスプレイ、USB、RM_IOの割り当て・PDF 122](/assets/localized/figures/en/2a26e94a35ce9050ca4a.webp)](/assets/localized/figures/en/2a26e94a35ce9050ca4a.webp)

PDF 122 データシート

## ArmSoM製品とドキュメント {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1)・[CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1)・[Forge1 Docs](https://docs.armsom.org/armsom-forge1)

## 続きを読みます {#continue-reading}

- [シリーズ内容](/ja/articles/rk3506-hardware-design-series/)
- [RK3506 最小システム:クロック、リセット、回復](/ja/articles/rk3506-clock-boot-reset-design/)
- [RK3506 パワードメイン: G2, B/J およびキャリア境界](/ja/articles/rk3506-power-domains-design/)
- [RK3506 DDR、eMMCおよびFSPI:回路とルーティング](/ja/articles/rk3506-ddr-storage-hardware-design/)
- [RK3506 音声設計:SAI、PDM、ASRC、DSM](/ja/articles/rk3506-audio-hardware-design/)
- [RK3506 産業用インターフェース:RMII、FlexBus、DSMC、制御](/ja/articles/rk3506-industrial-bus-hardware-design/)
- [RK3506 熱、ESDおよび生産レビュー](/ja/articles/rk3506-thermal-esd-production-design/)
