---
title: Sige7 的 NVMe 是否经历了异常断电？对比两份 SMART 记录
description: 在 Sige7 NAS 上用同一块 SSD 的前后快照判断异常关机和介质错误是否增加。
excerpt: 在 Sige7 NAS 上用同一块 SSD 的前后快照判断异常关机和介质错误是否增加。
translation_key: sige7-nvme-smart-counter-deltas
slug: sige7-nvme-smart-counter-deltas
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products:
- Sige7
tags:
- Sige7
- NVMe
- SMART
image: /assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas.webp
social_image: /assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas-share.webp
social_image_alt: 同一 NVMe 控制器前后两次 SMART 快照的示例差值
---

调试便携 NAS 时，看到异常关机计数为 17 并不能说明今天的供电有问题。计数可能从更换主机之前就已累积。要回答“这段运行期间发生了什么”，需要测试前后的两份记录。

## 锁定同一块控制器

用 nvme list 确认型号和序列号，记录时间、内核、固件与供电方式，再读取控制器的健康日志。重启后设备编号可能改变，必须按序列号配对。保留原始 JSON；比较温度时也记下工具采用的单位。

```bash
nvme list
date -Is
sudo nvme smart-log /dev/nvme0 -o json > smart-before.json
# t1
nvme list
date -Is
sudo nvme smart-log /dev/nvme0 -o json > smart-after.json
jq '{unsafe_shutdowns,media_errors,num_err_log_entries}' smart-{before,after}.json
```

![同一 NVMe 控制器前后两次 SMART 快照的示例差值](/assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas.webp)

## 算差值，再解释含义

举例，unsafe_shutdowns 从 17 变成 18，media_errors 两次都是 0。这说明设备新记录了一次非正常关机，同时该次快照未显示新增介质错误。它无法单独定位电源故障，也没有验证文件系统或备份完整性。

命令里的 before 和 after 要分两个时刻执行。每次都要复核控制器路径；若第一份记录读的是外接测试盘，两份 JSON 即使字段齐全也不能相减。

## 把日志对到同一条时间线

找出两次读取间的掉电、重启和内核 NVMe 超时记录。错误日志条目数还可能包含命令层错误，应查看具体条目；如需判断文件是否损坏，要和已知校验值比较。把正常关机后的快照留作下一次基线。

![ArmSoMNAS 用户案例中的 Sige7 便携 NAS](/assets/armsomnas-case/compact-desktop.webp)

## 技术资料与延伸阅读

- [ArmSoM Docs · Sige7](https://docs.armsom.org/armsom-sige7)
- [nvme-cli · nvme-smart-log](https://github.com/linux-nvme/nvme-cli/blob/master/Documentation/nvme-smart-log.txt)
- [libnvme · SMART / Health Information](https://github.com/linux-nvme/libnvme/blob/master/doc/rst/types.rst)
- [ArmSoM Sige7：从社区公开测试到 RK3588 应用实践](/zh/articles/armsom-sige7-community-linux-projects/)
