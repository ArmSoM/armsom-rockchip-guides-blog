---
title: Sige3 上 ptp4l 已显示 s2，为什么偏差还会超过 6 µs？
description: 用 RK3568 与 PC 互换时钟角色的两组日志，演示如何在 ArmSoM Sige3 上检查硬件时间戳、计算 P95 和峰值，判断何时允许应用开始采样。
excerpt: 用 RK3568 与 PC 互换时钟角色的两组日志，演示如何在 ArmSoM Sige3 上检查硬件时间戳、计算 P95 和峰值，判断何时允许应用开始采样。
translation_key: sige3-ptp4l-s2-offset-window
slug: sige3-ptp4l-s2-offset-window
lang: zh
date: '2026-12-27'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568B2
- Linux
- PTP
- linuxptp
- Ethernet
- ptp4l
image: /assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp
social_image: /assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp
social_image_alt: RK3568 和 PC 分别作为客户端时，锁定后前 20 条偏差中有 6 条和 4 条超过 500 ns，后 20 条均未超限。
---

**别把第一条 `s2` 当成相机开始采样的信号。** 在 Rockchip 的 RK3568 客户端示例中，第一条锁定记录的偏差只有 350 ns，第三条却达到 6221 ns，也就是 6.221 µs。伺服器此时已经锁定，偏差仍在变化。应用如果要求每次偏差都在 500 ns 以内，就要连续检查一段时间。

下面用 [ArmSoM Sige3](https://www.armsom.org/sige3)（RK3568B2、Linux 6.1）说明如何做这项验收。数字来自参考日志的重新统计，未在 Sige3 上做精度实测。500 ns 仅用于演示，项目应按实际采样误差预算设限。

## 先确认应用读取哪只钟

假设两台设备给同一件经过传送带的工件打时间戳。网卡通过硬件时间戳运行 PTP，`ptp4l` 调整的是客户端网卡的 PTP 硬件时钟（PHC）。如果采集程序调用 `clock_gettime(CLOCK_REALTIME, ...)`，两条时间路径之间还有一步。请另查 [phc2sys 的同步方向和时间尺度](https://www.linuxptp.org/documentation/phc2sys/)，并测量系统时钟与 PHC 的差值。相机若有自己的时钟，还要核对触发和曝光时间戳的来源。

按[板卡文档](https://docs.armsom.org/armsom-sige3)找到接线的网口，把下面的 `eth0` 换成实际名称。保留内核和 linuxptp 版本，方便复测。

```bash
uname -r
ptp4l -v
ip -br link
nic=eth0
ethtool -T "$nic"
```

在该接口上确认硬件发包时间戳、硬件收包时间戳、原始硬件时钟能力和非负的 `PTP Hardware Clock` 编号。缺项时先查[网口驱动](/zh/articles/063-rockchip-linux-gmac/)和[板级连接](/zh/articles/rk3568-ethernet-rgmii-qsgmii-hardware/)。换接口要重查，软件时间戳的数据应另列一组。

## 分两次采集客户端日志

A 组让 PC 提供时间，RK3568 做客户端。B 组交换角色，只采集 PC 的客户端日志。两端的 PTP 域、报文传输方式和延时机制必须匹配，先按 [GMAC PTP 配置指南](/zh/articles/062-rockchip-gmac-ptp1588/)确认时间源稳定。每次只留一个客户端实例，检查选中的主时钟身份在窗口内没有变化。

优先用现有服务的逐条日志。下面的命令适用于隔离测试网、默认 UDPv4/E2E、域 0，且没有其他进程调整该 PHC。启动时可能跳变时钟。先在新目录运行，取得足够样本后按 Ctrl+C 停止。B 组在新的客户端上重新选择网口，输出文件改成 `client-B.log`。

```bash
sudo ptp4l -i "$nic" -H -s -m -q 2>&1 | tee client-A.log
```

按 [ptp4l 手册](https://www.linuxptp.org/documentation/ptp4l/)，`-H` 选择硬件时间戳，`-s` 限制为客户端，`-m -q` 把消息发到终端并关闭 syslog 输出。看 `master offset` 后的带符号纳秒值。`path delay` 是路径延时。方括号内的单调时钟读数只用来核对本机采样间隔，不能拿两台机器的数值相减。

## 同一批数据，平均值和峰值给出不同答案

按 linuxptp 的[伺服状态定义](https://github.com/richardcochran/linuxptp/blob/master/servo.h)和[打印逻辑](https://github.com/richardcochran/linuxptp/blob/master/clock.c)，`s0` 表示未锁定，`s1` 对应跳变校时，`s2` 表示锁定。配置稳定性判据后还可能出现 `s3`。从每组首次锁定开始取连续 40 条，按 1–20、21–40 分开。约每秒一条时，20 个点的首尾相隔约 19 秒。

![RK3568 和 PC 分别作为客户端时，锁定后前 20 条偏差中有 6 条和 4 条超过 500 ns，后 20 条均未超限。](/assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp)

*每格代表一条绝对偏差。带白线的橙色格超过示例阈值，左右两列是同一次运行中相邻的两个窗口。*

A1 的带符号平均值是 `1621 / 20 = 81.05 ns`。正负偏差相互抵消，掩盖了 6 次超限。对每个窗口先取绝对值，再从小到大排列。最近秩法的 P95 取第 `ceil(0.95 × 20) = 19` 个值，峰值取第 20 个。下表两项均以 ns 计，最后一列统计严格大于 500 ns 的样本。

| 组 | P95 | 峰值 | >500 |
|---|---:|---:|---:|
| A1 | 1875 | 6221 | 6/20 |
| A2 | 142 | 150 | 0/20 |
| B1 | 1422 | 1832 | 4/20 |
| B2 | 280 | 326 | 0/20 |

若要求每条都达标，这四段中只有 A2 和 B2 通过。P95 会漏掉最大的一次偏差。两个后段都通过，也推不出所有设备开机等 20 秒就安全。

## 用 Python 复算自己的两个窗口

保存为 `windows.py`。输入为单次运行、单端口、约 1 Hz 的 `ptp4l[秒.小数]: master offset … s2 …` 逐行文本。只有 `rms` 汇总就要重新采集，汇总值无法还原分位数。脚本接受连续的 `s2` 和 `s3`，相邻读数超出 0.5–1.5 秒或失锁时会报错。它只读取前 40 个锁定样本，主时钟切换和进程重启仍需手动核查。

```python
import re
import sys

row = re.compile(
    r'ptp4l\[(\d+\.\d+)\]:\s+master offset\s+'
    r'([+-]?\d+)\s+s(\d+)\b'
)
values = []
last = None
for line in sys.stdin:
    if 'master offset' not in line:
        continue
    match = row.search(line)
    if not match:
        sys.exit('Unexpected offset format')
    stamp, offset, state = match.groups()
    if state not in ('2', '3'):
        if values:
            sys.exit('Lock lost or unknown state')
        if state in ('0', '1'):
            continue
        sys.exit('Unknown state')
    t = float(stamp)
    if last is not None and not 0.5 <= t - last <= 1.5:
        sys.exit('Check sample interval')
    last = t
    values.append(abs(int(offset)))
    if len(values) == 40:
        break

if len(values) != 40:
    sys.exit('Need 40 locked samples')
print('window p95_ns max_ns over_500')
for i in (0, 20):
    x = sorted(values[i:i + 20])
    print(i // 20 + 1, x[18], x[19], sum(v > 500 for v in x))
```

```bash
python3 windows.py < client-A.log
python3 windows.py < client-B.log
```

每次输出依次是窗口号、P95、峰值和超限次数。若配置了不同的同步周期，先核实实际日志频率，再调整间隔检查。不要把断开的记录拼在一起。

## 什么时候允许采样

在启动前约定观察时长和允许超限次数。按本例的规则，最近 20 个连续样本全部达标才允许采样，失锁、换源、缺样或超限后重新累计。正式运行应滚动检查，不能只执行一次上述离线脚本。

如果两端日志都好看，实际触发仍错位，先核对应用时钟，再检查链路往返不对称造成的固定偏差。可把同一外部脉冲送到两端具备捕获能力的输入，校准线缆延时后比较时间戳，并在实际网络负载下重复。这样才能把网络时钟误差与采集链路误差分开。

参考资料为 Rockchip, *ptp1588测试.pdf*，第 1–4 页，第 1.1–1.2 节，原件未标版本。两组统计分别取自第 2 页和第 4 页的客户端记录。
