---
title: "Rockchip Driver Assistant 装好了，RKDevTool 为什么还找不到板？"
description: "用 Windows 设备管理器和 SetupAPI 日志区分 USB 未枚举、驱动绑定失败和板卡启动模式错误，再决定是否重装驱动。"
excerpt: "用 Windows 设备管理器和 SetupAPI 日志区分 USB 未枚举、驱动绑定失败和板卡启动模式错误，再决定是否重装驱动。"
translation_key: "rockusb-windows-setupapi-log"
slug: "rockusb-windows-setupapi-log"
lang: "zh"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: []
tags: ["Rockusb", "Windows", "RKDevTool", "SetupAPI"]
image: "/assets/guides-20261208/rockusb-en.webp"
social_image: "/assets/guides-20261208/rockusb-en.webp"
social_image_alt: "ArmSoM 驱动安装环节示意"
---

RKDevTool 的设备列表为空时，最有用的线索是插线那一刻 Windows 发生了什么。先关掉烧录任务，只接一块板，记下时间。接下来要回答三个问题：电脑看到了新设备吗，它给这个设备绑定了哪个驱动，板子当时运行在什么模式？

![ArmSoM 驱动安装环节示意](/assets/guides-20261208/rockusb-en.webp)

## 第一次拔插只看设备管理器

打开设备管理器，切到“按连接查看设备”，展开正在使用的 USB 控制器。用已知能传数据的线连接板卡手册指定的下载口。记录新出现的设备、设备状态以及“详细信息”里的硬件 ID。名称会随驱动包和系统语言变化，硬件 ID 与插入时间更适合对照日志。

| 插线后的现象 | 下一步 |
| --- | --- |
| 设备树没有变化 | 换已验证的数据线，确认下载口和板卡供电。先让电脑看到设备。 |
| 出现未知设备或告警图标 | 记录设备状态代码，到安装日志里找同一次插入。 |
| 出现 Android ADB 接口 | 系统已进入 Android 的 USB 配置。按板卡手册进入 Loader，再观察一次枚举。 |
| RKDevTool 已显示 Loader 或 Maskrom | 识别环节已经完成。若后续报错，再核对镜像类型和板卡型号。 |

## 用一段日志判断要不要重装驱动

在 PowerShell 输入下面的命令，打开 Windows 自己记录的设备安装日志。用刚才抄下的硬件 ID 搜索，从最近一次与插线时间吻合的记录开始读。

```powershell
notepad "$env:windir\inf\setupapi.dev.log"
```

保留这段记录中的设备实例、选中的 INF、安装结束状态和时间。系统可能沿用已装驱动，一次拔插未必产生新的安装段；此时查看设备属性里的“驱动程序提供商”和“驱动程序版本”。若日志显示没有匹配的驱动包，核对安装包、Windows 架构和签名。若已经绑定正确，重装的收益很小，可换直连 USB 口再复查一次。[Microsoft 的 SetupAPI 日志说明](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/setupapi-device-installation-log-entries)

## 把问题交给下一位工程师

一份可复查的记录可以很短，例如“板型和版本／所用 USB 口／进入 Loader 的方式／设备状态代码／RKDevTool 窗口状态”。附同一时刻的设备属性截图和日志段。这样另一台 Windows 机器只要重复识别步骤，就能比较差异，全程无需写入板上存储。[ArmSoM 驱动包与版本目录](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/driver-assistant) · [Driver Assistant 安装指南](/zh/articles/rockchip-tool-driver-assistant/)
