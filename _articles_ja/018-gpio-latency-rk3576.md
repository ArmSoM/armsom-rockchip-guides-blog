---
title: ArmSoM RK3576のGPIOタイミング:40ピン類似性はリアルタイムの両立性ではないです
description: Sige5 または CM5 で Raspberry Pi コントローラーを交換する前に、有効なピン mux、電圧、レイテンシーを検証します。
translation_key: 018-gpio-latency-rk3576
slug: gpio-latency-rk3576
date: 2026-10-14
author: ArmSoM 編集部
category: interfaces
products:
- Sige5
- CM5
tags:
- GPIO
- RK3576
- Sige5
- CM5
- リアルタイム Linux
keywords: ArmSoM GPIOの両立性、RK3576 40のピン、Raspberry Piの移行
lang: ja
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# ArmSoM RK3576のGPIOタイミング:40ピン類似性はリアルタイムの両立性ではないです

![GPIOタイミング検証](/assets/018-gpio-realtime.svg)

Sige5 は Raspberry Pi 互換 40 ピン ヘッダを文書化し、 CM5 は、そのキャリアを通して同様の信号クラスを割く。 “Compatible” は、電圧、代替関数、プル状態、割込みルーティング、タイミングをチェックする必要があります。

## 1 つの信号を検証する {#validate-one-signal}

```bash
gpioinfo
gpiomon --num-events=1000 gpiochip0 4
```

エッジ・ツー・エッジ・レイテンシとジッタ用のオシロスコープまたはロジック・アナライザを使用します。ユーザー・スペース・ GPIO ループは、リアルタイムの厳しい保証ではありません。カーネル・ドライバ、PREEMPT_RT、または期限が問題の場合に専用の周辺機器を使用します。

## 移行境界 {#migration-boundary}

Raspberry Pi オーバーレイと BCM GPIO 番号は、Rockchip 名に直接マッピングされません。 Jetson GPIO ツールもプラットフォーム固有です。電気設計とデバイス ツリーを移植し、最終的なキャリアとケーブル ハーネスを使用して EMC テストとタイミング テストを再実行します。

## 参考資料 {#references}

- [Sige5ハードウェア](https://docs.armsom.org/armsom-sige5)
- [CM5ハードウェア](https://docs.armsom.org/armsom-cm5)
- [Linux GPIO ドキュメント](https://docs.kernel.org/driver-api/gpio/index.html)

## 公開前の確認 {#pre-publication-check}

- [ ] 電圧とピンマルチプレクサの証拠を公開します。
- [ ] 単一の最良の場合の数値ではなく、ジッターの分布を報告します。
- [ ] ハードウェア タイマーまたは MCU が必要な場所を特定します。
