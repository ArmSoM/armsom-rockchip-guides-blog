---
title: Rockchip Android 播放器有声音没画面，怎样验证 MediaCodec 输出？
description: 音频正常可以排除部分输入问题，却不能证明视频解码、颜色转换和 Surface 显示路径都正常。
excerpt: 音频正常可以排除部分输入问题，却不能证明视频解码、颜色转换和 Surface 显示路径都正常。在 Rockchip Android 设备做播放器移植，应从应用实际选择的编解码组件和输出目标入手。
translation_key: rockchip-android-mediacodec-output-surface
slug: rockchip-android-mediacodec-output-surface
lang: zh
date: '2026-12-03'
author: ArmSoM
category: android
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

在 Rockchip Android 设备做播放器移植，应从应用实际选择的编解码组件和输出目标入手。

## 记录一次播放的基本事实

保存视频 MIME 类型、分辨率、profile、实际 codec 名称，以及输出到 Surface 还是由应用读取缓冲。选择系统能力范围内的短片作为基线。Linux 下同一芯片的 MPP 示例能播放，只能作硬件能力线索。

## 沿首帧查到显示

确认是否收到输出格式变化、是否拿到输出缓冲以及释放缓冲时是否要求渲染。转屏、切后台或重建页面时，Surface 生命周期可能改变。先在不切换页面的情况下播放，再复现切换动作。

## 验证恢复而非只看首播

测试暂停继续、前后台恢复、横竖屏切换和第二次播放。将每次 Surface 创建销毁与首帧记录对应起来。这样才能分辨视频不受支持与界面恢复后画面丢失两类问题。

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Android MediaCodec API](https://developer.android.com/reference/android/media/MediaCodec)
- [Rockchip MPP 及编解码示例](https://github.com/rockchip-linux/mpp)

## 相关问题

- [香橙派能播一部 4K，却播不顺另一部，怎样读懂视频规格？](/zh/articles/orange-pi-4k-codec-profile-limit/)
- [FriendlyELEC NanoPC-T6 与 ArmSoM Sige7 做会议终端，先验哪几路信号？](/zh/articles/friendlyelec-nanopc-t6-meeting-terminal/)
