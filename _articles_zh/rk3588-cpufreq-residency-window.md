---
title: RK3588 压测时只看到一次高频，怎样计算真正的频率驻留比例？
description: 在同一个 CPUFreq 策略上记录工作负载前后的 time_in_state，按计数差求出各档占比。
excerpt: 在同一个 CPUFreq 策略上记录工作负载前后的 time_in_state，按计数差求出各档占比。
translation_key: rk3588-cpufreq-residency-window
slug: rk3588-cpufreq-residency-window
lang: zh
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
social_image_alt: 示例中两档驻留时间之比为 1 比 4，加权平均为 1.56 GHz。
---

## 先找到任务所在的策略

在 Sige7 等 RK3588 板上，从 policy 目录的 related_cpus 核对哪些逻辑 CPU 共享调频策略。保存策略路径、governor、最低和最高频率，并记下任务实际运行在哪些 CPU。读一次 scaling_cur_freq 只得到一个时刻的信息。

## 用差值算占比

内核提供统计时，在工作负载启动前和结束后各保存一份 time_in_state。按频率值匹配两份表并相减。假设 600 MHz 增加 200 个计数，1.8 GHz 增加 800 个，两档占该区间 20% 和 80%；按驻留时间加权得到 1.56 GHz。单位在求占比时抵消。

![示例中两档驻留时间之比为 1 比 4，加权平均为 1.56 GHz。](/assets/engineering-notes-d-20261208/rk3588-cpufreq-residency-window-en.webp)

*示例中两档驻留时间之比为 1 比 4，加权平均为 1.56 GHz。*

```bash
for p in /sys/devices/system/cpu/cpufreq/policy*; do
  printf '%s: ' "$p"
  cat "$p/related_cpus"
done
cat /sys/devices/system/cpu/cpufreq/policy0/stats/time_in_state
```

## 避免过度解释平均值

如果还有其他频点，把它们全部纳入分母。同一次启动、同一策略的计数才可直接相减。平均频率不能代替任务完成时间，驻留也包含空闲时段。将结果与任务耗时、温度和 CPU 迁移信息并列保存。未提供 stats 目录的内核不能用这一方法追溯历史。

若区间内各档差值之和为零，就没有可以计算占比的采样。共享同一策略的多个 CPU 会指向同一组统计，汇总时按策略计一次。

**两个核心的驻留时间增量完全一样，要合计两次吗？**

先看这两个核心是否属于同一 policy。若共享同一套统计，其中某档增量是 40、该策略各档增量合计是 100，则该档占这段时间的 40%。在报告中按策略列一行，再列出它覆盖的核心。

## 技术依据与延伸阅读

- [Linux · CPUFreq statistics](https://docs.kernel.org/cpu-freq/cpufreq-stats.html)
- [Linux · CPU performance scaling](https://docs.kernel.org/admin-guide/pm/cpufreq.html)
- [ArmSoM · Sige7](https://docs.armsom.org/armsom-sige7)
- [Rockchip CPUFreq 完整指南：CPU DVFS、OPP、PVTM 与调频调压排障](/zh/articles/057-rockchip-cpufreq/)
