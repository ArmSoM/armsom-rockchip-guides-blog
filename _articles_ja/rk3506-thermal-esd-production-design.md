---
title: RK3506熱、ESDおよび生産レビュー
description: RK3506熱、ESDおよび生産の検討。 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
excerpt: 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
translation_key: rk3506-thermal-esd-production-design
slug: rk3506-thermal-esd-production-design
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
image: /assets/localized/figures/en/f9cb32cffa6eda5d5014.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3506熱、ESDおよび生産レビュー

RK3506ハードウェア設計ガイドV1.0(2024-09)に基づく、G2とB/Jをカバー。 パッケージ、メモリ、レール、ピンをバリアントで確認し、ボードのドキュメントに対するCM1/Forge1インターフェイスを検証します。 このページの翻訳は、エンジニアリングのトピックの記事です。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。 実際のSDK/BSP、カーネル、ファームウェアの検証

**RK3506ハードウェア設計Guide_V1.0_20240904_CN.pdf**・§3.1–3.2;§4–7

## サーマルデータにはテストボード境界があります {#thermal-data-has-a-test-board-boundary}

ソース熱抵抗は、ArmSoMボード測定ではなく、指定されたパッケージ、PCBおよび環境のシミュレーションリファレンスです。 板面積、銅、気流、隣接する電力機器、ヒートシンクの温度変化、単体θJAは冷却ニーズを判断できません。 記録最大周囲、エンクロージャ、実際のワークロード、周波数および熱方針は、両方のダイ温度と重要なコンポーネントの表面を測定します。 ソフトウェア回転、緊急停止および通常の操作の冷却は別の保護装置であり、別の1を取り替えません。

## ESDは、コンポーネントだけでなく、排出経路を必要とします {#esd-needs-a-discharge-path-not-just-a-component}

コネクターおよび排出の記入項目の近くの保護を、地面への短い、連続的なリターンと置いて下さい。 地上のコネクターおよび盾は確実に;敏感な時計、調整し、騒音および板端から離れた可聴周波保ちます。 EMIのフィルタキャパシタンスを高速完全性を犠牲にしない。 TVSデバイス、共通モードチョーク、コネクタの変更後に信号の品質をリセットします。 システム受諾はESDおよび支えられたワークロード、録音の調整、可聴周波騒音およびコミュニケーションの間違いの後の熱プラグ、回復を含むべきです。

## 累積水分曝露を追跡 {#track-cumulative-moisture-exposure}

ガイドは、168時間の累積床寿命を≤30°C/60%RHでMSL3を仕様します。 時計は、ロットが行に戻すたびに再起動しません。 密封された貯蔵の参照は≤40°C、<90%RHおよび12か月です。 露出限界が超過されるか、湿気の表示が異常なら、パッケージの厚さ、過剰な露出および温度のための残余条件を選んで下さい。 ガイドには、MSL1の「≤300°C」のエントリーが疑わしいものがあります。ストレージの設定として使用することはありません。 はんだペースト、基板熱量、パッケージプロセスのリフロープロファイルを修飾し、測定されたプロファイルとロットレコードを保持します。

## ソースのrebakeの参照 {#source-rebake-reference}

| 温度 | 床寿命オーバーラン >72h | 床ライフオーバーラン ≤72h |
| --- | --- | --- |
| 125°C +10/-0°C | 9h | 7h |
| 90°C +8/-0°C | 33h | 23h |
| 40°C +5/-0°C | 13d | 9d |

ソース条件のためだけ: MSL3、パッケージのボディ厚さ≤1.4mm。 時間は、低温ベーキングが優先されると、記載された最小値です。 トレイとコンポーネントの温度制限をチェックします。 別のパッケージまたは組み立てられた板のためのプロシージャを妨げないで下さい。

## ソース図とレビューページ {#source-figures-and-review-pages}

中国語のみのオリジナルは、このバッチでご利用いただけます。 同じソースイメージを4言語で使用し、図文を保持する。画像ラベルは翻訳されていない。 編集可能。 ページの数字は、物理的なPDFページです。

[![RK3506熱、ESDおよび生産レビュー・PDF 91](/assets/localized/figures/en/f9cb32cffa6eda5d5014.webp)](/assets/localized/figures/en/f9cb32cffa6eda5d5014.webp)

PDF 91 データシート

[![RK3506熱、ESDおよび生産レビュー・PDF 95](/assets/localized/figures/en/4fdc1df707e8c66ab30f.webp)](/assets/localized/figures/en/4fdc1df707e8c66ab30f.webp)

PDF 156 データシート

[![RK3506熱、ESDおよび生産レビュー・PDF 135](/assets/localized/figures/en/32bcc0952615d0f8dc3b.webp)](/assets/localized/figures/en/32bcc0952615d0f8dc3b.webp)

PDF 135 データシート

[![RK3506熱、ESDおよび生産レビュー・PDF 143](/assets/localized/figures/en/92caea8d636655afc35f.webp)](/assets/localized/figures/en/92caea8d636655afc35f.webp)

PDF 143 データシート

[![RK3506熱、ESDおよび生産レビュー・PDF 145](/assets/localized/figures/en/afc977d9f13f0b903195.webp)](/assets/localized/figures/en/afc977d9f13f0b903195.webp)

PDF 145 データシート

[![RK3506熱、ESDおよび生産レビュー・PDF 146](/assets/localized/figures/en/bf5fcdd97ec3c2caa3f0.webp)](/assets/localized/figures/en/bf5fcdd97ec3c2caa3f0.webp)

PDF 146 データシート

## ArmSoM製品とドキュメント {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1)・[CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1)・[Forge1 Docs](https://docs.armsom.org/armsom-forge1)

## 続きを読みます {#continue-reading}

- [シリーズ内容](/ja/articles/rk3506-hardware-design-series/)
- [RK3506 最小システム:クロック、リセット、回復](/ja/articles/rk3506-clock-boot-reset-design/)
- [RK3506 パワードメイン: G2, B/J およびキャリア境界](/ja/articles/rk3506-power-domains-design/)
- [RK3506 DDR、eMMCおよびFSPI:回路とルーティング](/ja/articles/rk3506-ddr-storage-hardware-design/)
- [RK3506 ディスプレイ, USB, RM_IO 割賦](/ja/articles/rk3506-display-usb-io-design/)
- [RK3506 音声設計:SAI、PDM、ASRC、DSM](/ja/articles/rk3506-audio-hardware-design/)
- [RK3506 産業用インターフェース:RMII、FlexBus、DSMC、制御](/ja/articles/rk3506-industrial-bus-hardware-design/)
