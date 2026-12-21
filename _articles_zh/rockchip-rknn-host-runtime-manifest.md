---
title: Rockchip RKNN 移交给现场时，怎样让模型、运行库和镜像对得上？
description: 模型文件名叫“最新版”，在现场几乎无法用于定位故障。
excerpt: 模型文件名叫“最新版”，在现场几乎无法用于定位故障。一次可靠的 RKNN 交付要能回答模型为哪个 SoC 转换、用哪套工具生成、在哪个目标镜像验证。把这些事实跟模型一起交付，比单独存一个转换脚本有效。
translation_key: rockchip-rknn-host-runtime-manifest
slug: rockchip-rknn-host-runtime-manifest
lang: zh
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

一次可靠的 RKNN 交付要能回答模型为哪个 SoC 转换、用哪套工具生成、在哪个目标镜像验证。把这些事实跟模型一起交付，比单独存一个转换脚本有效。

## 给每个产物留身份

记录原模型和 RKNN 文件的校验值、转换工具版本、目标平台、输入尺寸、量化配置及示例输入。板端再记录实际加载的 runtime、驱动信息、系统镜像和应用版本。开发机安装的库不代表目标进程加载了那一份。

## 放一张具有辨识度的验收图

选一张位置、类别和数量容易人工检查的图片，保存输入预处理结果与期望输出的容差。部署后先跑官方参考程序，再跑业务程序。前者成功而后者失效时，可把范围缩小到输入处理、链接或后处理。

## 出现问题怎么回滚

成组保留上一次通过的模型、程序和运行环境说明。若更换模型后异常，先用原验收图复查，再做单变量回退。这个记录也能帮助两支团队确认“同一个模型”是否真是同一份文件。

## 部署交接时保存一行什么

| 对象 | 必须能回答的问题 |
| --- | --- |
| 模型 | 目标 SoC 与文件摘要是什么 |
| 转换 | 哪一版工具处理了哪套输入 |
| 板端 | 应用实际加载哪一份库 |
| 验收 | 固定输入对应什么输出与容差 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## 相关问题

- [RK3588 模型能直接放到 RK3576 吗？Rockchip 跨芯片交付的验证方法](/zh/articles/rockchip-npu-model-cross-target/)
- [Radxa 镜像同名文件太多，怎样为 ArmSoM 项目建立可追溯的版本表？](/zh/articles/radxa-download-image-provenance/)
