---
title: 'Rockchip RT-Thread I2C ガイド: ドライバー構成と IOMUX'
description: I2C 構成には、ドライバフレームワークと VENDOR の設定が2つあります。 必要な I2C バスを以下のように有効にします。 小さなメモリの費用で、すべてのバスが有効になります。
excerpt: I2C 構成には、ドライバフレームワークと VENDOR の設定が2つあります。 必要な I2C バスを以下のように有効にします。 小さなメモリの費用で、すべてのバスが有効になります。
translation_key: 133-rockchip-rtthread-i2c
slug: 133-rockchip-rtthread-i2c
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- RTスレッド
- I2C
- IOMUX
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RT-Thread I2C ガイド: ドライバー構成と IOMUX

中国RK-KF-YF-113 V1.0.2から完全な技術的な内容。 ソースは、RTスレッド3.1.3でRK2108 /Piscesをカバーしています。 いいえマッチングArmSoMボードの組み合わせが確認されていないため、これはプラットフォーム参照です。 SoC、RTスレッドBSP、バス番号、ピンマルチプレックス、電圧ドメイン、およびプルアップの使用前にチェックします。 Linux I2C の設定や、ユニバーサルボードのサポートは行いません。 中国のソースのみが、スタンドアローンの技術的な数字はありません。 設定と元のコードコメントを予約しながら、英語、ロシア語、ドイツ語を完全に翻訳します。 ハードウェア検証は行いません。

[ArmSoM Docs](https://docs.armsom.org/)

## 1. . 機能構成 {#1-functional-configuration}

I2C 構成には、ドライバフレームワークと VENDOR の設定が2つあります。 必要な I2C バスを以下のように有効にします。 小さなメモリの費用で、すべてのバスが有効になります。

```text
# I2C驱动框架
RT_USING_I2C [=y]
# VENDOR驱动，根据需求启用你需要的I2C总线，也可以全开，只是会浪费一点点的内存
RT_USING_I2C0 [=y]
RT_USING_I2C1 [=y]
RT_USING_I2C2 [=y]
```

## 2. . ボード構成 {#2-board-configuration}

RK2108とPisces I2C IOピンは多重化されています。IOMUXが関連するピンをI2Cモードに切り替えることを確実にします。RockchipRTスレッド開発ガイドのIOMUX章を参照してください。そのガイドへの元のPDFリンクは、不完全な相対アドレスです。ウェブサイトの記事URLは発明されていません。

## 3. . 開発ガイド {#3-development-guide}

RockchipI2Cドライバーは、標準のRTT I2Cドライバフレームワークに従います。 [公式RTT I2C開発ガイド](https://www.rt-thread.org/document/site/programming-manual/device/i2c/i2c/)に直接参照してください。

{% endraw %}
