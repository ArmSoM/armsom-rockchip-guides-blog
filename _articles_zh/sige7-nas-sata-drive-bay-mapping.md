---
title: Sige7 NAS 报警指向 /dev/sdb，怎样找到对应的 SATA 盘位？
description: 给 ArmSoM Sige7 的 SATA 扩展盘建立盘位表，用 WWN、序列号和 udev 的 ID_PATH 复核重启前后的硬盘身份，避免按旧盘符拔错盘。
excerpt: 给 ArmSoM Sige7 的 SATA 扩展盘建立盘位表，用 WWN、序列号和 udev 的 ID_PATH 复核重启前后的硬盘身份，避免按旧盘符拔错盘。
translation_key: sige7-nas-sata-drive-bay-mapping
slug: sige7-nas-sata-drive-bay-mapping
lang: zh
date: '2026-12-22'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- RK3588
- NAS
- Linux
- PCIe
- SATA
- udev
image: /assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp
social_image: /assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp
social_image_alt: Sige7 四盘位 NAS 的 03 号盘位在两次启动中保持 WWN W7 和路径 P2，设备名从 sdb 变为 sdc
---

昨晚监控报 `/dev/sdb` 读错误，今早 NAS 重启了。现在该查哪块盘？**先从告警发生时的记录找到那块盘的 WWN 或唯一序列号，再用当前的连接路径和机箱盘位表交叉核对。** 如果手上只剩旧盘符，先暂停换盘。今天的 `/dev/sdb` 可能装着完全不同的数据。

以下以 [ArmSoM Sige7](https://www.armsom.org/sige7)（RK3588）为例。[硬件文档](https://docs.armsom.org/armsom-sige7)列出的 M.2 Key M 提供 PCIe 3.0 ×4。这里假设你已单独验证 PCIe 转 SATA 控制卡、驱动、线缆及硬盘供电。无源转接线不能完成协议转换。示例环境为带 systemd-udev、util-linux 和 Python 3.8 或以上版本的 Linux，控制器须向系统逐块呈现硬盘。

## 1. 先给盘和盘位分别建档

Rockchip 的指南举了一个多控制器的例子。多组 PCIe 外接 SATA 芯片并行初始化，完成顺序可能变化，连带整组磁盘的名称一起变动。单卡系统也值得建表，但仅凭盘符变化，无法判断控制器是否故障。

![Sige7 四盘位 NAS 的 03 号盘位在两次启动中保持 WWN W7 和路径 P2，设备名从 sdb 变为 sdc](/assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp)

*图中 W7、P2 是缩写。03 是机箱标签，P2 是实地核对过的连接路径，两者的数字没有对应关系。*

在组阵列前，用一块序列号清晰的备用盘逐位核对。每次移动前正常关机并断电，按机箱丝印给托架和线缆两端贴标。装好正式硬盘后，再把每块盘的完整序列号、WWN、路径、盘位和接线照片存到另一台机器上。

- **认盘**时，优先核对 `ID_WWN` 和 `/dev/disk/by-id/` 中对应的链接。没有 WWN 时，先确认 `ID_SERIAL_SHORT` 唯一且与盘身一致。克隆文件系统可能复制 UUID。
- **认位置**时，看 `ID_PATH` 和 `/dev/disk/by-path/`。换插槽、控制卡或线缆后要重新核对。即使软件路径没变，交换线缆的机箱端也会改变盘位对应关系。

## 2. 在同一次启动中保存只读快照

先确认所有预期硬盘已经上电并完成识别。下面的 `sdb` 只是例子，换成当前要查的整盘名。第一条列出设备，第二条显示 udev 属性，第三条沿 sysfs 查看上级控制器。

```bash
udevadm settle && lsblk -d -o NAME,TYPE,SIZE,MODEL,SERIAL,WWN,TRAN
udevadm info --query=property --name=/dev/sdb
readlink -f /sys/class/block/sdb
```

`udevadm settle` 等待当前队列清空，不能证明所有硬盘都已就绪。把下面的脚本保存为 `bays.py`。它只查询整盘名形如 `sdX` 的设备，跳过分区和 NVMe。USB 和 SAS 盘也可能入表，应按控制器路径筛选。硬件 RAID 若只暴露逻辑卷，须改查控制器自己的盘位清单。

```python
from datetime import datetime, timezone
from pathlib import Path
import re
import subprocess

subprocess.run(["udevadm", "settle"], check=True)
boot = Path("/proc/sys/kernel/random/boot_id").read_text().strip()
stamp = datetime.now(timezone.utc).isoformat()
rows = []
for node in Path("/sys/class/block").glob("sd*"):
    if not re.fullmatch(r"sd[a-z]+", node.name):
        continue
    dev = "/dev/" + node.name
    raw = subprocess.check_output(
        ["udevadm", "info", "--query=property", "--name=" + dev],
        text=True
    )
    props = dict(s.split("=", 1) for s in raw.splitlines() if "=" in s)
    keys = ("ID_PATH", "ID_WWN", "ID_SERIAL_SHORT")
    rows.append([props.get(k) or "-" for k in keys] + [dev])

if not rows:
    raise SystemExit("No sd disks found")
print("#", stamp, boot)
print("PATH", "WWN", "SERIAL", "DEVICE", sep="\t")
for row in sorted(rows):
    print(*row, sep="\t")
```

在可信目录下使用未占用的文件名，第一次采集后把文件另存到 NAS 之外。首行记录 UTC 时间和启动 ID，可用来核对告警所属的启动周期。

```bash
python3 bays.py > boot-A.tsv && cat boot-A.tsv
```

下一次计划重启后，在接线未变且硬盘全部就绪时再次采集。期间不要插拔。若命令报错或有设备上下线，丢弃这次采集并重新核对。

```bash
python3 bays.py > boot-B.tsv && diff -u boot-A.tsv boot-B.tsv
```

两次快照的首行会不同，`diff` 返回 1 表示存在差异。重点看下面几列。短横线代表属性缺失，不能作为匹配条件。

## 3. 对照记录判断哪些东西变了

假设告警当时的记录是 `03 / P2 / W7 / sdb`。先按 W7 找盘，再回头检查 P2 上是谁。

| 当前观察 | 下一步 |
|---|---|
| W7、P2、sdc | 核查 03 号盘的错误记录。 |
| W7 移到 P4 | 重查接线和端口。 |
| P2 出现 W9 | 查换盘记录，找 W7。 |
| 缺号或重号 | 暂停换盘，核实身份。 |

第一行的前提是接线没动过，且编号唯一。盘符改变无法证明读错误已消失。若控制卡或接线改过，重新核对端口和托架的对应关系。找不到 W7 时要查遍所有路径，再检查供电、链路、控制卡能否透传硬盘标识和盘身标签。

四盘机箱即使仍能看到四块盘，也可能少了原来的一块。例如原集合是 W1、W3、W5、W7，现在是 W1、W3、W5、W9。原集合减去当前集合得到 W7，反过来得到 W9。只数盘会漏掉这次变化。

## 4. 换盘前做最后一次确认

把告警时间、启动 ID 和当时的盘符对应起来，排除同一次启动中掉盘重连导致的改名。最好让监控在告警时直接记录 WWN、序列号和路径。只有盘身、维护记录和当前路径能互相印证，才把盘位交给维护人员。盘已离线时，应另外核对阵列成员记录和托架标签。

定位盘位不等于可以直接拔盘。先核对备份、阵列冗余和重建状态，按存储软件的维护流程处理。未确认整条链路支持热插拔时，正常关机断电后再操作。

## 5. 参考资料与延伸阅读

- Rockchip, *Rockchip Linux PCIe Trouble Shooting Guide*, RK-KF-YF-C63, V1.0.0 (2026-03-05), §2.6.1，第 50–51 页。多控制器的枚举顺序见该节，盘位表和脚本是本文的应用示例。
- Linux 工具手册 [lsblk](https://man7.org/linux/man-pages/man8/lsblk.8.html) 和 [udevadm](https://man7.org/linux/man-pages/man8/udevadm.8.html)。
- [Rockchip PCIe 资源与故障排查](/zh/articles/107-rockchip-pcie/) · [Sige7 双盘 NAS 布线规划](/zh/articles/pi5-sige7-nas-wiring/)。
