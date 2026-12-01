---
title: ArmSoM Sige5 および Sige7 導入のための電力バジェット
description: Raspberry Pi または Jetson Nano ハードウェアを交換する際に、入力電圧、ピーク電流、冷却、およびケーブルドロップを検証するための反復可能な方法です。
translation_key: 014-power-budget-sige5-sige7
slug: power-budget-sige5-sige7
date: 2026-10-14
author: ArmSoM 編集部
category: power
products:
- Sige5
- Sige7
- CM5
tags:
- 力
- 熱
- Sige5
- Sige7
- RK3576
- RK3588
keywords: ArmSoM の消費電力、Sige5 の電力、Sige7 の熱
lang: ja
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# ArmSoM Sige5 および Sige7 導入のための電力バジェット

![パワー検証チェーン](/assets/014-power-budget.svg)

ArmSoM は Sige5 および Sige7 のための広い 5–23 V の入力範囲を文書化します。 推薦された CM5 モジュールの入力は 4 V であり、5.5 V を超過しないで下さい。 評価は板が受け入れるものを告げます; SSD、カメラ、USB 装置またはファンの現在のピークを知らせません。

## システム全体を測定する {#measure-the-complete-system}

ボードコネクタでインラインメーターまたはスコープを使用します。コールド ブート、CPU 負荷、NPU 負荷、ディスプレイ、ネットワーク トラフィック、ストレージを同時にテストします。アダプターだけでなく、ボードの電圧も記録します。

```bash
for z in /sys/class/thermal/thermal_zone*/temp; do
  printf '%s ' "$z"; cat "$z"; done
cat /sys/devices/system/cpu/cpufreq/policy*/scaling_cur_freq
```

ケーブル抵抗と過渡負荷に対してマージンを持った電源を選択してください。ベンチで機能する PD ネゴシエーションは、長いケーブルやエンクロージャのファンが同時に起動すると失敗する可能性があります。

## 移行境界 {#migration-boundary}

Raspberry Pi HAT の電力想定と Jetson Nano バレルジャックの想定は、ArmSoM コネクタと互換性がありません。コネクタのピン配置、PD プロファイル、サーマル インターフェイス、エンクロージャのエアフローを新しい設計入力として扱います。

## 参考資料 {#references}

- [Sige5 の製品資料](https://docs.armsom.org/armsom-sige5)
- [Sige7 の製品資料](https://docs.armsom.org/armsom-sige7)
- [Sige シリーズの電源ガイド](https://docs.armsom.org/sige-family-started)

## 公開前の確認 {#pre-publication-check}

- [ ] 電源、ケーブル、周辺負荷、周囲条件を報告します。
- [ ] 最悪の場合の複合ワークロードをテストします。
- [ ] 入力電圧範囲を消費電力の主張に変えないでください。
