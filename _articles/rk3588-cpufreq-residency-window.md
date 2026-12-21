---
title: RK3588 reached a high CPU frequency. How long did it actually stay there?
description: Take two CPUFreq residency snapshots around a workload and calculate the share of time in each state.
excerpt: Take two CPUFreq residency snapshots around a workload and calculate the share of time in each state.
translation_key: rk3588-cpufreq-residency-window
slug: rk3588-cpufreq-residency-window
lang: en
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
social_image_alt: The example spends one part in five at 600 MHz, giving a weighted mean of 1.56 GHz.
---

## Locate the policy running the work

On an RK3588 board such as Sige7, read related_cpus under each policy to find the CPUs sharing frequency control. Record the policy path, governor, frequency limits and CPUs used by the task. A single scaling_cur_freq sample tells you little about the rest of the run.

## Calculate differences by frequency

When the kernel exposes time_in_state, save it immediately before and after the workload. Match rows by frequency and subtract their counters. Suppose 600 MHz gains 200 ticks and 1.8 GHz gains 800. In this two-state example the shares are 20% and 80%. Their residency-weighted mean is 1.56 GHz. The tick unit cancels in the ratio.

![The example spends one part in five at 600 MHz, giving a weighted mean of 1.56 GHz.](/assets/engineering-notes-d-20261208/rk3588-cpufreq-residency-window-en.webp)

*The example spends one part in five at 600 MHz, giving a weighted mean of 1.56 GHz.*

```bash
for p in /sys/devices/system/cpu/cpufreq/policy*; do
  printf '%s: ' "$p"
  cat "$p/related_cpus"
done
cat /sys/devices/system/cpu/cpufreq/policy0/stats/time_in_state
```

## Interpret the result

Include every observed state in the denominator. Compare snapshots from the same boot and policy. Residency also includes idle periods and does not measure application throughput. Keep elapsed task time, temperature and any CPU migrations alongside the result. If stats are unavailable, this interface cannot reconstruct the past run.

If all deltas sum to zero, there is no measured distribution for that window. Several CPUs can point to the same policy statistics. Count that policy once when summarising the run.

**Two CPUs show identical residency deltas. Should both be counted?**

Check whether they belong to the same policy. If they share the counters and one frequency gained 40 ticks out of 100 for the policy, its share of the interval is 40%. Report one row for that policy and list the CPUs it covers.

## Sources and related reading

- [Linux · CPUFreq statistics](https://docs.kernel.org/cpu-freq/cpufreq-stats.html)
- [Linux · CPU performance scaling](https://docs.kernel.org/admin-guide/pm/cpufreq.html)
- [ArmSoM · Sige7](https://docs.armsom.org/armsom-sige7)
- [Rockchip CPUFreq Complete Guide: CPU DVFS, OPP, PVTM and Troubleshooting](/articles/057-rockchip-cpufreq/)
