---
title: ArmSoM W3 的 HDMI IN 采几帧就卡住，如何追踪 V4L2 缓冲区？
description: HDMI 预览能显示前几帧，接入推理后却停住。先用同一信号源做一次纯采集，对照应用每次取走和归还的缓冲区编号。
excerpt: HDMI 预览能显示前几帧，接入推理后却停住。先用同一信号源做一次纯采集，对照应用每次取走和归还的缓冲区编号。
translation_key: rk3588-w3-hdmi-in-v4l2-buffer-starvation
slug: rk3588-w3-hdmi-in-v4l2-buffer-starvation
lang: zh
date: '2026-12-15'
author: ArmSoM Editorial
category: camera
products:
- W3
tags:
- RK3588
- HDMI RX
- V4L2
image: /assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp
social_image: /assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp
social_image_alt: 示例中编号 0 到 3 均被应用占用，只有消费完成并重新入队才能复用。
---

## 把输入变化和处理积压分开

W3 用 RK3588 的原生 HDMI RX。连接稳定、无内容保护的测试源，停止其他采集程序，按设备名称找到接收节点。下例的 `videoX` 需要替换。检查输入时序，再把 120 帧送往空设备，绕开显示和推理。

## 给每个缓冲区记账

先看驱动实际分到多少个缓冲区。成功 `DQBUF` 后，把 index、sequence 和单调时间记入日志。等最后一个消费者用完，再以同一编号 `QBUF`，记录是否成功。若四个缓冲区都已取出而一个都没归还，驱动就没有新的空缓冲区。

```bash
v4l2-ctl --list-devices
dev=/dev/videoX
v4l2-ctl -d "$dev" -D
v4l2-ctl -d "$dev" --query-dv-timings
v4l2-ctl -d "$dev" --get-fmt-video
v4l2-ctl -d "$dev" --stream-mmap=4 --stream-poll \
  --stream-count=120 --stream-to=/dev/null
```

![示例中编号 0 到 3 均被应用占用，只有消费完成并重新入队才能复用。](/assets/fae-engineering-20261215/rk3588-w3-hdmi-in-v4l2-buffer-starvation-en.webp)

*示例中编号 0 到 3 均被应用占用，只有消费完成并重新入队才能复用。*

## 在异步处理处做对照

暂时复制一帧到应用自有内存，复制完成就归还原缓冲区。若卡顿消失，检查异步推理、异常退出和丢帧分支是否都能释放引用。零拷贝路径须等待使用结束，过早归还可能让下一帧覆盖正在读的数据。

对支持输入时序查询的驱动，ENOLINK 表示未检测到信号，ENOLCK 表示看到了信号但未能锁定，ERANGE 提示时序超出接收端支持范围。

**纯采集也停怎么办？**

前后各读一次输入时序，核对源是否切换分辨率和驱动是否上报变化事件。记录最后一次成功操作和错误码，别仅凭一次非阻塞 `EAGAIN` 判断掉线。

## 技术资料与延伸阅读

- Rockchip HDMI RX 开发指南 V1.1.7 · RK-KF-YF-321 · 第 12–13、23 页
- [ArmSoM W3](https://www.armsom.org/product-page/lm7-development-kit) · [W3 硬件文档](https://docs.armsom.org/armsom-w3)
- [Rockchip HDMI RX 完整指南：RK3588 接收、TIF/Camera、HDCP 与排障](/zh/articles/070-rockchip-hdmi-rx/)
- [V4L2 · QBUF / DQBUF](https://docs.kernel.org/userspace-api/media/v4l/vidioc-qbuf.html)
- [V4L2 · QUERY_DV_TIMINGS](https://docs.kernel.org/userspace-api/media/v4l/vidioc-query-dv-timings.html)
