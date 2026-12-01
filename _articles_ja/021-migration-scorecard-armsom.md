---
title: ArmSoM 移行評価表：Sige5、Sige7、CM5、Forge1
description: Raspberry Pi や Jetson Nano からの移行に向け、インターフェース、性能、ソフトウェア移植、放熱コストを条件ごとに評価します。
translation_key: 021-migration-scorecard-armsom
slug: migration-scorecard-armsom
date: 2026-10-14
author: ArmSoM 編集部
category: migration
products:
- Sige5
- Sige7
- CM5
- Forge1
tags:
- 移行
- Sige5
- Sige7
- CM5
- Forge1
- ジェットソンナノ
- ラズベリーパイ
keywords: ArmSoM Raspberry Pi 代替、Jetson Nano 代替、ボード選択
lang: ja
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# ArmSoM 移行評価表：Sige5、Sige7、CM5、Forge1

![ArmSoMマイグレーションスコアカード](/assets/021-migration-cost.svg)

最良の代替品は、総合的なエンジニアリング リスクを最小限に抑えるボードです。インターフェイスとソフトウェアから始めて、アプリケーションのパフォーマンスを保証するものではなく、制約として CPU/GPU/NPU の数値を使用します。

## 四つの候補の特徴 {#four-candidate-profiles}

- **Sige5/RK3576:**完全なSBCの二重ギガビットのイーサネット、6 TOPS INT8 NPU、4Kクラスの媒体、5–23 Vの入力。
- **Sige7/RK3588:**より高いCPU/mediaのヘッドルーム、32 GBのメモリ、8Kクラスのコーデック機能、より要求する熱検証。
- **CM5/RK3576:**カスタムキャリアのための55の× 40 mmモジュール;キャリアの設計は主要な危険になります。
- **Forge1/RK3506J:**産業制御およびHMI、512 MB DDR3L、二重100 Mbのイーサネット、RS485/CAN、-40 °Cへの85 °C。

生産ユニットを注文する前に、このワークシートを使用してください。

```text
interface fit = connectors + voltage + timing + driver evidence
software delta = BSP + device tree + AI runtime + update/recovery
field cost = thermal + EMC + test fixtures + service plan
```

Raspberry Pi アクセサリにより機械的な作業が軽減される可能性がありますが、BCM の番号付けと libcamera の想定には依然としてポートが必要です。 Jetson CUDA/TensorRT アプリケーションには、意図的な Rockchip/RKNN の移行と精度/遅延の再検証が必要です。

## 参考資料 {#references}

- [Sige5](https://docs.armsom.org/armsom-sige5)
- [Sige7](https://docs.armsom.org/armsom-sige7)
- [CM5](https://docs.armsom.org/armsom-cm5)
- [鍛冶1](https://docs.armsom.org/zh/armsom-forge1)

## 公開前の確認 {#pre-publication-check}

- [ ] 測定されたインターフェイスとワークロードの証拠をスコアカードに記入します。
- [ ] BOM コストだけでなく、ソフトウェアの移行とフィールド リカバリの価格も設定します。
- [ ] 「互換性」、「ポータブル」、「ドロップイン」は個別の主張として保持してください。
