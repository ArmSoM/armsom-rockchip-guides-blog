---
title: DRM/KMS 双缓冲：提交翻页后，什么时候能重画旧帧？
description: 在单 CRTC、单平面、两个独立缓冲的直接显示程序中，用翻页完成事件决定旧缓冲的重用时刻。
excerpt: 在单 CRTC、单平面、两个独立缓冲的直接显示程序中，用翻页完成事件决定旧缓冲的重用时刻。
translation_key: linux-drm-page-flip-buffer-reuse
slug: linux-drm-page-flip-buffer-reuse
lang: zh
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: media
products: []
tags:
- DRM
- KMS
- page flip
image: /assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp
social_image: /assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp
social_image_alt: 常规翻页请求从 A 切换到 B，匹配的完成事件后再重用 A。
---

## 先给两块缓冲标清状态

假设 A 正在扫描输出，B 已画好。程序提交一次带 DRM_MODE_PAGE_FLIP_EVENT 的常规同步翻页请求，把 B 排队。提交函数成功返回表示请求被接受。此刻继续改 A，可能写进正在扫描的画面；改 B，也可能破坏即将显示的帧。

## 跟随完成事件交接

给请求附上帧序号，处理与这次请求、这条 CRTC 匹配的完成事件。例中此时 B 已接替 A 扫描，A 才回到可供绘制的池。两个缓冲必须有独立后备存储。如果另一显示器、平面或处理单元仍在用 A，需要同时满足那些消费者的释放条件。

![常规翻页请求从 A 切换到 B，匹配的完成事件后再重用 A。](/assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp)

*常规翻页请求从 A 切换到 B，匹配的完成事件后再重用 A。*

```text
t0     scanout(A)     render(B) complete
t1     flip(B, event requested) -> accepted
t2     flip-complete(B, same CRTC)
t3     render(A)
```

## 用日志检查偶发撕裂

记录请求编号、缓冲 ID、提交结果、收到事件的时间和下一次写入 A 的时间。若写入排在事件之前，先修复所有权交接。60 Hz 的周期约 16.67 ms，但进程可能错过一个刷新周期；固定休眠一个周期不能证明这次请求已完成。

若本次提交失败，将 A 保持在显示中，记录返回错误，并继续跟踪真正已排队的请求。把失败也当作成功推进缓冲索引，往往会在下一帧才看到破图。

**两个翻页请求的日志交错了，如何确认完成的是哪一次？**

在提交记录里同时写入请求编号、CRTC、旧缓冲和新缓冲，并用该编号关联回调。若日志只写“flip done”，先补齐对应关系，再用它判断哪个缓冲可以交给渲染线程。

## 技术依据与延伸阅读

- [Linux · KMS page flipping](https://docs.kernel.org/gpu/drm-kms.html)
- [Linux · DRM userspace API](https://docs.kernel.org/gpu/drm-uapi.html)
- [Rockchip RK3588 与 RK3576 的 DRM KMS 多显示器启动](/zh/articles/007-drm-kms-multi-display/)
