---
title: 香橙派串口数据看板断网后补传，怎样避免曲线重复？
description: 一台 Orange Pi 采集器迁到 ArmSoM Forge1 时，串口协议往往比较容易保留，难的是断网之后如何恢复历史曲线。
excerpt: 一台 Orange Pi 采集器迁到 ArmSoM Forge1 时，串口协议往往比较容易保留，难的是断网之后如何恢复历史曲线。先决定每条采样记录的唯一标识，再设计本地队列和服务端确认，才能避免重复点或中间缺段。
translation_key: orange-pi-serial-dashboard-offline-cache
slug: orange-pi-serial-dashboard-offline-cache
lang: zh
date: '2026-12-03'
author: ArmSoM
category: industrial
products:
- Forge1
tags:
- 香橙派
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

先决定每条采样记录的唯一标识，再设计本地队列和服务端确认，才能避免重复点或中间缺段。

## 让采样身份独立于墙上时间

记录设备编号、采样序号和采集时间。设备刚上电时若还未校时，时间戳可能跳变。单靠“时间相同即重复”会丢掉有效数据。序号跨重启如何延续也要明确，可结合会话标识区分。

## 模拟最容易重复的瞬间

让服务端已经写入一批记录，却故意不把确认送回采集器。采集器恢复后会重试同一批。服务端应按唯一标识识别重复，本地队列收到明确确认才回收对应记录。

## 把存储上限算出来

按每条记录的实际落盘大小、采样频率和最长断网时间估容量，并预留索引开销。验收时对照发送端与服务端记录数，抽查断网前后首尾序号，让曲线连续性有证据。

## 板卡与技术资料

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 硬件与接口手册](https://docs.armsom.org/zh/armsom-forge1) · [Forge1 产品页](https://www.armsom.org/product-page/forge1)
- [Orange Pi 官方系统构建仓库](https://github.com/orangepi-xunlong/orangepi-build)
- [SQLite 事务语义](https://www.sqlite.org/lang_transaction.html)

## 相关问题

- [Rockchip 工业终端每天向 eMMC 写多少日志？从文件增长算起](/zh/articles/rockchip-emmc-log-write-budget/)
- [友善之臂软路由接入办公室前，怎样避免测试 DHCP 干扰现网？](/zh/articles/friendlywrt-dhcp-second-router-isolated-test/)
