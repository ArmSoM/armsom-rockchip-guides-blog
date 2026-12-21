---
title: "SDDiskTool 制卡成功之后，怎样确认 Rockchip 板真的完成了升级？"
description: "给 SD 升级卡建立可重复的验收方法，记录制卡模式、目标镜像、拔卡冷启动后的版本与板载数据。"
excerpt: "给 SD 升级卡建立可重复的验收方法，记录制卡模式、目标镜像、拔卡冷启动后的版本与板载数据。"
translation_key: "sddisktool-upgrade-card-handoff"
slug: "sddisktool-upgrade-card-handoff"
lang: "zh"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: []
tags: ["SDDiskTool", "Rockchip", "生产测试", "固件升级"]
image: "/assets/guides-20261208/sd-upgrade-en.webp"
social_image: "/assets/guides-20261208/sd-upgrade-en.webp"
social_image_alt: "从制作 SD 升级卡到拔卡复核版本的步骤"
---

卡写完后看到 `Success`，只能签收 PC 端这一步。现场真正要交付的是另一件事：升级卡拔掉、板子重新上电，运行的仍是约定的固件。尤其是要把卡寄给客户时，要事先说明它是从卡启动，还是会改写板载存储。

![从制作 SD 升级卡到拔卡复核版本的步骤](/assets/guides-20261208/sd-upgrade-en.webp)

## 给每张交付卡写明用途

| 卡的用途 | 插卡后希望发生什么 | 交付时要留下什么 |
| --- | --- | --- |
| SD Boot | 从支持的卡镜像启动 | 卡镜像版本、启动结果、取卡后的预期行为 |
| Upgrade Firmware | 按产品升级流程写入目标存储 | 原版本、目标版本、升级结束标志、取卡后的版本 |
| PCBA Test | 运行对应测试环境 | 工装版本、测试项目与结果 |

这三项来自 Rockchip 工具的模式设置。按对应 BSP 指南确认目标板支持所选模式。工具版本、制卡成功截图和完整镜像文件名都应保留。若现场每次都拿到名叫 `update.img` 的文件，再记录供货方发布的校验值，并在 Windows 主机上用 `Get-FileHash -Algorithm SHA256 .\update.img` 对照。[SDDiskTool 工具目录](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/sd-disk-tool) · [三种模式的界面说明](/zh/articles/rockchip-tool-sd-disk-tool/)

## 设计一个新旧版本不会混淆的检查

选一块可擦写的测试板，记录硬件修订、当前系统版本、应保留的数据和恢复方法。新版最好有可读取的构建编号。Android 可查看 `adb shell getprop ro.build.fingerprint`；Linux 可使用产品镜像提供的发行编号。若新旧镜像的 `/etc/os-release` 一样，应核对随产品发布的构建标识或软件包版本。只比较开机画面可能看不出两次启动的差异。

## 三个时间点都要记录

1. **插卡前**读取旧版本，把串口接好，备份该板需要保留的数据。
2. **升级过程中**按板卡指南观察约定的成功提示，记录写入目标和日志末尾。在写入完成前保持供电。
3. **依指南关机、拔卡再上电**，重新读取版本，打开一项只在新版出现的功能，并检查约定保留的设置。

若插卡是新版、拔卡还是旧版，优先对照卡模式和启动日志，再确认写入了哪块板载存储。若拔卡不能启动，保留首次失败日志与介质信息；在定位镜像、分区布局或启动介质之前，重复制卡很难解释原因。
