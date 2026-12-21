---
title: RK3588 は高い CPU 周波数にどのくらい滞在したか
description: 負荷の前後で CPUFreq 統計を保存し、各周波数帯の滞在割合を求めます。
excerpt: 負荷の前後で CPUFreq 統計を保存し、各周波数帯の滞在割合を求めます。
translation_key: rk3588-cpufreq-residency-window
slug: rk3588-cpufreq-residency-window
lang: ja
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: power
products:
- Sige7
tags:
- RK3588
- CPUFreq
- Linux
image: /assets/engineering-notes-d-20261208/rk3588-cpufreq-residency-window-en.webp
social_image: /assets/engineering-notes-d-20261208/rk3588-cpufreq-residency-window-en.webp
social_image_alt: 滞在時間の比が 1 対 4 の例で、加重平均は 1.56 GHz です。
---

## 対象のポリシーを特定する

Sige7 などの RK3588 ボードで policy ごとの related_cpus を読み、同じ周波数制御を共有する CPU を調べます。ポリシー、ガバナー、周波数の上下限、タスクが使った CPU を記録します。一度の scaling_cur_freq の読み出しで分かるのは一時点の値です。

## 周波数ごとの差を取る

カーネルが time_in_state を提供していれば負荷の直前と直後に保存し、周波数をキーとして行をそろえます。600 MHz が 200 カウント、1.8 GHz が 800 カウント増えた二状態の例では、割合は 20% と 80%、時間加重平均は 1.56 GHz です。単位は割合の計算で相殺されます。

![滞在時間の比が 1 対 4 の例で、加重平均は 1.56 GHz です。](/assets/engineering-notes-d-20261208/rk3588-cpufreq-residency-window-en.webp)

*滞在時間の比が 1 対 4 の例で、加重平均は 1.56 GHz です。*

```bash
for p in /sys/devices/system/cpu/cpufreq/policy*; do
  printf '%s: ' "$p"
  cat "$p/related_cpus"
done
cat /sys/devices/system/cpu/cpufreq/policy0/stats/time_in_state
```

## 結果と一緒に残す情報

他の周波数帯も分母に含めます。同じ起動中の同じポリシーで比較し、アイドル期間もカウントされることに注意します。タスクの経過時間、温度、CPU 間の移動も別途記録します。stats がない環境ではこの方法で過去の実行を再構成できません。

差分の合計がゼロなら、その区間の滞在率は計算できません。複数 CPU が同じポリシーの統計を共有するため、集計はポリシーごとに一度だけ行います。

**二つの CPU で同じ差分が出たら、2 回分として集計する？**

まず、二つが同じ policy に属するかを確認します。カウンタを共有し、ある周波数の増分が 40、policy 全体の増分が 100 なら、その時間帯の滞在率は 40% です。集計表は policy ごとに 1 行とし、対象 CPU を併記します。

## 技術資料と関連記事

- [Linux · CPUFreq statistics](https://docs.kernel.org/cpu-freq/cpufreq-stats.html)
- [Linux · CPU performance scaling](https://docs.kernel.org/admin-guide/pm/cpufreq.html)
- [ArmSoM · Sige7](https://docs.armsom.org/armsom-sige7)
- [Rockchip CPUFreq 完全ガイド: CPU DVFS、OPP、PVTM およびトラブルシューティング](/ja/articles/057-rockchip-cpufreq/)
