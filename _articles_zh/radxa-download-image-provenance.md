---
title: Radxa 镜像同名文件太多，怎样为 ArmSoM 项目建立可追溯的版本表？
description: 现场说“用的是上次那个 Debian 镜像”，通常缺少足够信息复现。
excerpt: 现场说“用的是上次那个 Debian 镜像”，通常缺少足够信息复现。无论使用 Radxa 官方下载还是 ArmSoM 发布镜像，都应记录文件、来源、板型与后续改动。文件名和日期只适合辅助查找。
translation_key: radxa-download-image-provenance
slug: radxa-download-image-provenance
lang: zh
date: '2026-12-03'
author: ArmSoM
category: production
products:
- CM5
tags:
- Radxa
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

无论使用 Radxa 官方下载还是 ArmSoM 发布镜像，都应记录文件、来源、板型与后续改动。文件名和日期只适合辅助查找。

## 保留两层摘要

先保存下载页、发布版本和厂商提供的校验信息，再记录实际归档文件的 SHA-256。压缩包与解压后的镜像是两个对象，要注明算的是哪一个。自行计算的摘要能识别后续变化，来源可信度仍要靠发布渠道等证据。

## 把差异写成增量记录

原始镜像、应用安装包、板级覆盖层和现场参数分开编号。若试产人员在系统里手调了风扇策略，写明变更内容和对应验收。只存一份改过的整盘文件，很难解释下一版为何表现不同。

## 演练一次返修

只给维修同事设备编号和这张版本表，让其找出原始系统及所需配置，在备用板上恢复并完成业务自检。能从记录重建终端，比表格“填得很完整”更有说服力。

## 为手中的镜像生成本地摘要

~~~sh
sha256sum ./board-image.img
~~~

用实际文件名替换 board-image.img，并注明它是压缩包还是已解压镜像。

## 板卡与技术资料

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 硬件与接口手册](https://docs.armsom.org/zh/armsom-cm5) · [CM5 产品页](https://www.armsom.org/cm5)
- [Radxa ROCK 5B 官方下载页](https://docs.radxa.com/en/rock5/rock5b/download)
- [ArmSoM CM5 载板设计：从 Raspberry Pi 原型走向产品](https://blog.armsom.org/zh/articles/019-cm5-carrier-production/)

## 相关问题

- [香橙派 eMMC 备份做完了，怎样证明这份备份能恢复？](/zh/articles/orange-pi-emmc-backup-restorability/)
- [树莓派项目扩到多台 ArmSoM，母盘里哪些身份信息要单独生成？](/zh/articles/pi-golden-image-device-identity/)
