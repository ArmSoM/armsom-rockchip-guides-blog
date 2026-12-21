---
title: 从香橙派 orangepi-build 迁移定制镜像，哪些改动属于应用层？
description: 许多量产镜像是在开发板上逐项改出来的。
excerpt: 许多量产镜像是在开发板上逐项改出来的。准备从 Orange Pi 移到 ArmSoM 时，先找到修改发生的位置。用户、服务、业务包和默认配置往往可以复用，启动链、设备树和内核补丁需要按目标板单独处理。
translation_key: orange-pi-build-board-file-diff
slug: orange-pi-build-board-file-diff
lang: zh
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige5
tags:
- 香橙派
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

准备从 Orange Pi 移到 ArmSoM 时，先找到修改发生的位置。用户、服务、业务包和默认配置往往可以复用，启动链、设备树和内核补丁需要按目标板单独处理。

## 从板级配置向外梳理

先读原构建仓库中该型号的板级配置，记录绑定的内核分支和设备树。再列出自己添加的软件包、服务文件、规则与业务资源。将上游原始版本和定制版本做差异比较，可以找到口头交接遗漏的改动。

## 用干净系统重装一次

在目标板官方镜像上仅部署业务层改动。若服务可启动但外设打不开，应回到设备路径、权限或内核支持。比直接移植完整系统盘更容易看清哪项修改真是应用的前提。

## 归档能重建的材料

保存上游提交号、软件包版本、镜像校验值和自己的安装步骤。让另一张空卡从这些材料生成可用环境，再把确实需要的板级改动归入各自产品分支。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Orange Pi 官方系统构建仓库](https://github.com/orangepi-xunlong/orangepi-build)
- [Orange Pi 5 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## 相关问题

- [从 Radxa rsetup 转到 ArmSoM，怎样复现已启用的硬件配置？](/zh/articles/radxa-rsetup-overlay-equivalent/)
- [Radxa 镜像同名文件太多，怎样为 ArmSoM 项目建立可追溯的版本表？](/zh/articles/radxa-download-image-provenance/)
