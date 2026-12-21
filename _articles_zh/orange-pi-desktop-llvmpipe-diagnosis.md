---
title: 香橙派桌面显示 llvmpipe，怎样确认 OpenGL 到底跑在哪里？
description: “桌面能动”与“应用使用 GPU”是两件事。
excerpt: “桌面能动”与“应用使用 GPU”是两件事。Mesa 的 llvmpipe 是软件光栅化器，若目标应用本来需要 GPU，首先要确认读到的渲染器属于哪个会话和图形 API。SSH 转发窗口与本地桌面可能走不同路径。
translation_key: orange-pi-desktop-llvmpipe-diagnosis
slug: orange-pi-desktop-llvmpipe-diagnosis
lang: zh
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- 香橙派
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Mesa 的 llvmpipe 是软件光栅化器，若目标应用本来需要 GPU，首先要确认读到的渲染器属于哪个会话和图形 API。SSH 转发窗口与本地桌面可能走不同路径。

## 在应用的真实环境采集

记录应用使用 OpenGL、OpenGL ES 还是 Vulkan，以及运行于 X11、Wayland 或直接显示。在同一会话检查相应工具报告的 vendor 与 renderer。只从远程终端执行 glxinfo，可能测到与现场应用不同的上下文。

## 核对内核与用户空间

检查 GPU 驱动是否成功加载、应用用户能否使用相应渲染节点，并核对镜像配套的图形库。容器内还须检查节点和库是否传入。先用发行版小型图形示例验证，再回到完整业务渲染。

## 用真实画面验收

选择应用中最慢的一帧或一段动画，记录帧时间和 CPU 占用。切换渲染路径后还要比对颜色与正确性。对 Orange Pi 与 Sige5 分别记录板型及镜像，不能把两套图形栈的结果拼在一起。

## 在实际桌面会话查看渲染器

~~~sh
glxinfo -B
~~~

此命令针对 GLX 上下文；Wayland 原生 EGL 或 Vulkan 应以对应 API 的诊断为准。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Mesa llvmpipe 驱动文档](https://docs.mesa3d.org/drivers/llvmpipe.html)
- [Orange Pi 官方系统构建仓库](https://github.com/orangepi-xunlong/orangepi-build)

## 相关问题

- [树莓派 Chromium 看板迁移到 Sige5，开机黑屏先查哪一层？](/zh/articles/pi-kiosk-wayland-startup/)
- [香橙派能播一部 4K，却播不顺另一部，怎样读懂视频规格？](/zh/articles/orange-pi-4k-codec-profile-limit/)
