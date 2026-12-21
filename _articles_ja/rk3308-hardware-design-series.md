---
title: RK3308ハードウェア設計シリーズ
description: RK3308のハードウェア設計シリーズ。 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
excerpt: 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
translation_key: rk3308-hardware-design-series
slug: rk3308-hardware-design-series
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
image: /assets/rk3308-hardware-series/rk3308-cn-p17.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3308ハードウェア設計シリーズ

RK3308ハードウェア設計ガイドV1.0(2018-09-14)に基づいて、2023 V1.1の互換性ノートを使用して、バリアント境界を特定します。 P2 Pro は RK3308B-S を使用します。歴史的な参照は、ボードのデザインを置き換えません。 このページの翻訳は、ページごとの完全ではありません。 ソース値はArmSoM測定ではありません。 実際のインターフェース、SDK/BSP、カーネル、ファームウェアを基板のリビジョンにチェックします。

## デザイン段階から読む {#read-by-design-stage}

- [RK3308 起動とストレージ:クロック、FLASH_SEL と回復](/ja/articles/rk3308-clock-boot-storage-design/)·§2.1;§2.4.1;§2.4.6〜2.4.7
- [RK3308 パワーと DDR: レール, スタンバイと S のバリエーション](/ja/articles/rk3308-power-ddr-hardware-design/) ・§2.1.6; §2.2; 互換性 V1.1
- [RK3308 マイク配列:アナログ、I2S、PDM、ループバック](/ja/articles/rk3308-audio-array-hardware-design/)・§2.3
- [RK3308 周辺機器:USB,RMII,表示・デバッグ](/ja/articles/rk3308-usb-network-peripheral-design/)・§2.4; 互換性V1.1 §7
- [RK3308 熱、ESD および生産レビュー](/ja/articles/rk3308-thermal-esd-production-design/)・§3–6

## ArmSoM製品とドキュメント {#armsom-products-and-documentation}

- [ArmSoM P2 Pro](https://www.armsom.org/product-page/p2pro)・[P2 Pro Docs](https://docs.armsom.org/armsom-p2pro)
