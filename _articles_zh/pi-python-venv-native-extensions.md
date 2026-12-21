---
title: 树莓派 Python 程序迁移到 ArmSoM，哪些依赖必须重新安装？
description: requirements.txt 记录包和版本，却不能把旧板上的二进制扩展直接变成新系统能加载的文件。
excerpt: requirements.txt 记录包和版本，却不能把旧板上的二进制扩展直接变成新系统能加载的文件。先在源板记录 Python 小版本、系统位数和依赖来源，再在目标镜像新建虚拟环境。源代码和测试输入可以随项目迁移。
translation_key: pi-python-venv-native-extensions
slug: pi-python-venv-native-extensions
lang: zh
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige5
tags:
- 树莓派
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

先在源板记录 Python 小版本、系统位数和依赖来源，再在目标镜像新建虚拟环境。源代码和测试输入可以随项目迁移。

## 读懂一个 wheel 文件名

例如 cp311 与 cp310 分别面向不同的 CPython 接口，aarch64 与 x86_64 表示不同架构。就算处理器都支持 64 位，实际运行的用户空间仍会影响可用包。用 python -m pip debug --verbose 查看目标环境接受的标签。

## 把安装故障和运行故障分开

安装器提示找不到匹配版本时，先查包是否提供该组合的 wheel。包已安装但导入时报共享库缺失，则核对系统依赖和加载路径。对接 GPIO、摄像头或 NPU 的扩展，还需要在目标板上做一次实际设备调用。

## 交付一份可重建的环境

保存 Python 版本、依赖锁定文件以及输入样本和期望输出。ARM 主机离线部署前，可在相同系统和架构上准备 wheel 集合，再在干净环境试装，避免生产时临时编译大型依赖。

## 在源板和目标板分别执行

~~~sh
uname -m
getconf LONG_BIT
python3 -VV
python3 -m pip debug --verbose
~~~

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Raspberry Pi OS 软件文档](https://www.raspberrypi.com/documentation/computers/os.html)
- [Python Packaging 平台兼容标签](https://packaging.python.org/en/latest/specifications/platform-compatibility-tags/)
- [Raspberry Pi OS 官方 Python 环境说明](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/os/using-python.adoc)

## 相关问题

- [同是 ARM64，Rockchip Linux 的 .so 为什么不能直接放进 Android APK？](/zh/articles/rockchip-android-linux-aarch64-so/)
- [树莓派 Docker 镜像可以搬到 Sige7 吗？用三项检查拆开看](/zh/articles/pi-container-arm64-device-access/)
