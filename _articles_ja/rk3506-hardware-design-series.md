---
title: RK3506ハードウェア設計シリーズ
description: RK3506のハードウェア設計シリーズ。 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
excerpt: 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
translation_key: rk3506-hardware-design-series
slug: rk3506-hardware-design-series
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
image: /assets/rk3506-hardware-series/rk3506-cn-p20.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3506ハードウェア設計シリーズ

RK3506ハードウェア設計ガイドV1.0(2024-09)に基づく、G2とB/Jをカバー。 パッケージ、メモリ、レール、ピンをバリアントで確認し、ボードのドキュメントに対するCM1/Forge1インターフェイスを検証します。 このページの翻訳は、エンジニアリングのトピックの記事です。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。 実際のSDK/BSP、カーネル、ファームウェアの検証

## デザイン段階から読む {#read-by-design-stage}

- [RK3506 最小システム:クロック、リセット、回復](/ja/articles/rk3506-clock-boot-reset-design/)・§2.1.1–2.1.5;§2.3.2;§3.3.1
- [RK3506 パワードメイン: G2、B/J およびキャリア境界](/ja/articles/rk3506-power-domains-design/)・§1.2;§2.1.9; §2.2; §3.3.2
- [RK3506 DDR、eMMCおよびFSPI:回路とルーティング](/ja/articles/rk3506-ddr-storage-hardware-design/)・§2.1.6〜2.1.8;§3.3.9〜3.3.12
- [RK3506 ディスプレイ、USB および RM_IO 割り当て](/ja/articles/rk3506-display-usb-io-design/) ・§2.3.4–2.3.6;§3.3.3–3.3.4;§3.3.11
- [RK3506 音声設計:SAI、PDM、ASRC、DSM](/ja/articles/rk3506-audio-hardware-design/)・§2.3.7;§3.3.13
- [RK3506 産業用インターフェース:RMII、FlexBus、DSMC、制御](/ja/articles/rk3506-industrial-bus-hardware-design/)・§2.3.8–2.3.17;§3.3.5–3.3.7
- [RK3506 熱、ESDおよび生産レビュー](/ja/articles/rk3506-thermal-esd-production-design/)・§3.1–3.2;§4–7

## ArmSoM製品とドキュメント {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1)・[CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1)・[Forge1 Docs](https://docs.armsom.org/armsom-forge1)
