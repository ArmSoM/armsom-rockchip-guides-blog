---
title: Rockchip MPP 解码短视频，为什么片尾总少几帧？
description: 文件已经读到结尾时，解码器内部仍可能保留等待排序或输出的帧。
excerpt: 文件已经读到结尾时，解码器内部仍可能保留等待排序或输出的帧。离线抽帧项目若在最后一个输入包提交后立刻退出，短片尾部尤其容易少帧。先记录输入结束和输出结束两个不同的事件。
translation_key: rockchip-mpp-decoder-eos-drain
slug: rockchip-mpp-decoder-eos-drain
lang: zh
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

离线抽帧项目若在最后一个输入包提交后立刻退出，短片尾部尤其容易少帧。先记录输入结束和输出结束两个不同的事件。

## 把输入与输出分别计数

参照所用 MPP 版本的解码示例按接口约定传递 EOS，再继续取输出，直到获得输出侧结束标志或明确错误。一个压缩包未必对应一个显示帧，因此比较计数前要先统一对象和顺序。

## 用可读的帧号做样片

准备一段每帧带序号的短视频，用参考软件解码生成序号清单。分别检查板端第一帧、最后三帧和总显示顺序。若最后几帧总是丢失，检查排空逻辑。若从中间起就错位，继续检查送包和格式变化处理。

## 记录退出原因

把正常结束、读取超时、格式变化和错误分开计数。对长片、只有一两帧的短片都跑一次。这样上线后看到“生成 0 张缩略图”时，能判断是空输入还是解码流程提前终止。

## EOS 问题的最小回归样例

| 输入 | 要比对的结果 |
| --- | --- |
| 单帧视频 | 输出一次且能正常退出 |
| 带显示重排的短片 | 最后几个帧号齐全 |
| 两段文件连续处理 | 第一段排空后第二段能正常开始 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Rockchip MPP 及编解码示例](https://github.com/rockchip-linux/mpp)
- [Rockchip MPP 开发参考：媒体框架、编解码接口、内存与调试](https://blog.armsom.org/zh/articles/089-rockchip-mpp/)

## 相关问题

- [Rockchip 新镜像卡在启动标志，怎样从串口判断该查哪一段？](/zh/articles/rockchip-bootchain-stage-evidence/)
- [香橙派能播一部 4K，却播不顺另一部，怎样读懂视频规格？](/zh/articles/orange-pi-4k-codec-profile-limit/)
