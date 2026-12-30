---
title: RK3576 的 64 GB eMMC 换到 RK3572，能沿用量产验证结果吗？
description: 同为 64 GB、eMMC 5.1、11.5 × 13 mm，两颗器件在 RK3576 与 RK3572 上的验证状态却正好相反。用两个真实料号和一组镜像大小算例，检查替代料能否进入试产。
excerpt: 同为 64 GB、eMMC 5.1、11.5 × 13 mm，两颗器件在 RK3576 与 RK3572 上的验证状态却正好相反。用两个真实料号和一组镜像大小算例，检查替代料能否进入试产。
translation_key: rk3576-rk3572-emmc-alternate-qualification
slug: rk3576-rk3572-emmc-alternate-qualification
lang: zh
date: '2026-12-30'
author: ArmSoM Editorial
category: storage
products:
- CM5
tags:
- RK3576
- RK3572
- eMMC
- AVL
- Linux
- BOM
image: /assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp
social_image: /assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp
social_image_alt: HIKSEMI 料号在 RK3576 为 T/A，在 RK3572 为 S/A。GRSILICAN 料号的两个状态相反。
---

**不能直接沿用。** 从 RK3576 迁到 RK3572，先按完整料号重查 RK3572 那一列。如果状态从 T/A 变成 S/A，量产前还缺目标平台的兼容性验证。样板成功启动一次，也不能代替这项验证。

以 [ArmSoM CM5](https://www.armsom.org/cm5) 为例，[CM5 硬件文档](https://docs.armsom.org/armsom-cm5) 列有 RK3576 和 64 GB 板载 eMMC 配置。采购成品模块时，按模块型号、硬件版本和批次向供应商确认物料变更。下面讨论的是为 RK3572 定制主板评审物料清单（BOM）时，如何使用一份 RK3576 项目的历史记录。文中的两颗器件是选型案例，不代表 CM5 的实际用料，也无需拆焊模块。

## 两个规格相同的料号，为什么要分开审批？

Rockchip 的器件认可清单（AVL）第 19 页有两行相邻记录。两者均为 64 GB、3D TLC、eMMC 5.1，封装外形均为 11.5 × 13 mm。把询价单上的完整料号抄到评审表，保留所有字母和后缀。

- **A** 为 HIKSEMI `HSEMSDY9S2B64G`。
- **B** 为 GRSILICAN `SCEMMC064GYW96`。

| 料号 | RK3576 | RK3572 |
|---|---|---|
| A | T/A | S/A |
| B | S/A | T/A |

![HIKSEMI 料号在 RK3576 为 T/A，在 RK3572 为 S/A。GRSILICAN 料号的两个状态相反。](/assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp)

*按完整料号找到行，再沿目标 SoC 所在列读取状态。两颗器件的标称容量、接口版本和封装外形相同。*

第 2 页把 **T/A** 定义为该平台已完整测试、适用并具备量产准备条件。**S/A** 表示样品已通过可靠性测试，量产前仍需验证平台兼容性。清单另用 **√** 标注已量产状态。S/A 本身并不说明器件测试失败。

如果采购希望保留 A，把 RK3572 兼容性报告列为待办，写明由谁提供、对应哪版板卡和启动固件。如果项目优先缩短验证周期，可以先安排 B 做板级试产。两条路径都要核对球位、电源与时序。对照 [RK3576 eMMC 供电和布线](/zh/articles/rk3576-emmc-hardware-design/) 与 [RK3572 存储及启动设计](/zh/articles/rk3572-storage-boot-design/)，逐项记录新板的变化。

## 样机跑起来后，先确认读的是哪块盘

以下检查面向有 sysfs 的 Linux 6.1 系统，使用 Bash、util-linux 和 GNU coreutils。先执行 [lsblk](https://man7.org/linux/man-pages/man8/lsblk.8.html) 和 [findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html) 查块设备与当前根文件系统来源。命令只读取信息。

```bash
uname -r
lsblk -b -o NAME,TYPE,SIZE,MOUNTPOINT
findmnt -n -o SOURCE --target /
```

如果根文件系统在 NVMe、SD 卡或映射设备上，把它单独记录。挂载在 `/` 的设备只能说明当前根文件系统的来源。要确认引导程序从哪里加载，还要看启动串口日志。不要默认 `mmcblk0` 就是板载 eMMC。

```bash
for dev in /sys/block/mmcblk*; do
    id=${dev##*/mmcblk}
    case "$id" in ''|*[!0-9]*) continue ;; esac
    card="$dev/device"
    [ "$(cat "$card/type" 2>/dev/null)" = MMC ] || continue
    printf '%s\n' "${dev##*/}"
    for key in name manfid oemid; do
        value=$(cat "$card/$key" 2>/dev/null) || value='?'
        printf '  %s=%s\n' "$key" "$value"
    done
done
```

这段循环只检查名称为 `mmcblk` 加数字的主设备，跳过 SD、分区、`boot0`、`boot1` 和 `rpmb`。按 [Linux MMC 属性说明](https://docs.kernel.org/6.1/driver-api/mmc/mmc-dev-attrs.html)，`name`、`manfid`、`oemid` 分别提供产品名、厂商标识和 OEM 标识。把它们和板号、批次、启动日志一起保存，再通过来料标签和贴装记录还原完整订货号。仅凭短名称无法确认 A 或 B。

没有输出时，先核对 `lsblk` 中是否有 MMC 设备，以及 `device/type` 是否可读。问号表示某项属性读取失败。先补齐证据，再判断替代料是否异常。

## 都标 64 GB，整盘镜像为什么还会放不下？

举一个与上述两个料号无关的假设算例。准备给新板写入**适配目标板、未压缩的逐字节整盘镜像**。在主机用 `stat -c %s board.img` 取得文件字节数，在目标板读取 `lsblk -b` 中 eMMC 主设备的 SIZE。不要取分区容量、文件系统剩余空间或压缩包大小。

把镜像字节数放在前，设备字节数放在后。下面的 Python 3 命令只做减法，不访问磁盘。

```bash
python3 - 62914560000 62537072640 <<'PY'
import sys
image, target = map(int, sys.argv[1:])
if min(image, target) <= 0:
    raise SystemExit("Check both sizes")
gap = target - image
print(f"{gap:+d} bytes ({gap / 2**20:+.2f} MiB)")
print("TOO LARGE" if gap < 0 else "SIZE ONLY: OK")
PY
```

```text
-377487360 bytes (-360.00 MiB)
TOO LARGE
```

目标用户区比镜像小 **360 MiB**。即使源文件系统还有空闲块，逐字节写入仍会超出设备末端。应按最小目标容量重新生成分区布局和镜像，核对末分区边界以及 GPT 备份表的位置。不要直接截断镜像。正余量或零余量只说明字节数能放下，启动兼容性仍需单独验证。稀疏镜像与升级包应按展开后的分区写入范围检查。

## 试产时怎样判断可以放行？

1. **对照样机。** 在同一版目标板上固定启动固件、内核、设备树和镜像，保留已认可用料作对照。记录完整料号、批次、用户区字节数及实际协商的总线模式。
2. **区分故障阶段。** 冷启动偶发找不到盘时，先查上电、复位和引导阶段的枚举日志。进入 Linux 后才出现超时或 CRC 错误时，对照两组的总线模式和负载，复查供电与信号。寿命区间可另查 [EXT_CSD 读法](/zh/articles/emmc-ext-csd-life-estimate-bands/)，它不能证明平台兼容。
3. **写清验收条件。** 试验前约定样本量、温度范围、冷启动和热重启次数、读写负载及校验方法。要求所有计划内启动成功、测试数据校验一致、无未解释的超时或 CRC 错误。S/A 项还要补齐目标平台兼容性报告，记录批准人和适用批次。

## 用哪一版清单回查？

参考 *Rockchip EMMC Approved Vendor List*, Ver 1.98 (2026-08-28)。第 1 页给出版本与日期，第 2 页解释状态，第 7 页记录 1.95 新增 RK3572，第 19 页给出 A、B 的逐平台状态。旧表缺少某个平台时，应查更新的清单，不能把缺列解读为不支持。本文未对两颗器件进行实板测试，采购前请按当前清单和项目验证报告复核。
