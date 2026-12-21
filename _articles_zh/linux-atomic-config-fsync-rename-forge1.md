---
title: Linux 断电后能开机，配置却变空了？给 Forge1 写一个可靠的保存流程
description: 如果 Forge1 网关还能挂载数据分区，却读到零字节的配置文件，先检查应用是否打开旧文件就截断。文件系统恢复了目录结构，应用仍有可能没写完数据。
excerpt: 如果 Forge1 网关还能挂载数据分区，却读到零字节的配置文件，先检查应用是否打开旧文件就截断。文件系统恢复了目录结构，应用仍有可能没写完数据。
translation_key: linux-atomic-config-fsync-rename-forge1
slug: linux-atomic-config-fsync-rename-forge1
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Forge1
tags:
- Forge1
- Linux
- fsync
image: /assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp
social_image: /assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp
social_image_alt: 数据同步、原子改名、目录同步对应三个不同的完成条件。
---

## 先把故障分成两类

在测试副本上区分挂载错误和内容错误。保存上次关机前的写入返回值、启动日志和文件大小。检查配置路径实际落在持久分区、临时文件系统还是每次启动都会重置的覆盖层。若出现介质 I/O 错误，先保全数据。

## 让旧配置留到新文件写完

以下 Python 例子只操作当前目录的演示文件。单写入进程先在目标目录生成临时文件，刷出用户态缓冲，再同步文件描述符。用同一文件系统内的原子替换切换文件名，随后同步父目录，最后才向调用者报告保存成功。

```python
import json
import os
from pathlib import Path
from tempfile import NamedTemporaryFile

def save_config(target, settings):
    tmp = None
    try:
        with NamedTemporaryFile(
            mode="w", encoding="utf-8", dir=target.parent, delete=False
        ) as f:
            tmp = Path(f.name)
            json.dump(settings, f, ensure_ascii=False, allow_nan=False)
            f.flush()
            os.fsync(f.fileno())
        os.replace(tmp, target)
        tmp = None
        fd = os.open(target.parent, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    finally:
        if tmp is not None:
            tmp.unlink(missing_ok=True)

save_config(Path("demo-settings.json"), {"revision": 2})
```

![数据同步、原子改名、目录同步对应三个不同的完成条件。](/assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp)

*数据同步、原子改名、目录同步对应三个不同的完成条件。*

## 分别检查三个时刻

在隔离的测试目录准备一份旧配置。先在替换之前停止进程，验证旧文件仍可读。再在替换后重开文件，核对新版本号。若目录同步报错，名称可能已经换过，持久性仍未确认。记录失败，不能盲目回滚。进程停止无法模拟存储器掉电。

尝试把示例的版本号从 2 改成 3，并让另一个进程一直持有原文件。它可能继续读到 2，而按路径重新打开后读到 3。给长期运行的服务设计重载通知时，应让读取端重新打开并校验新内容。

**能直接拿例子更新系统配置吗？**

示例使用临时文件的权限。正式服务还要处理属主、权限、标签、并发写入和旧文件描述符。最终在可恢复的测试介质上验证实际断电行为。

## 技术资料与延伸阅读

- Rockchip 文件系统 FAQ V1.2.0 · RK-PC-YF-025 · 第 4–6, 8–10 页
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 硬件文档](https://docs.armsom.org/armsom-forge1)
- [Rockchip 异常掉电保护：eMMC/UFS、PMIC 阈值与复位方案完整说明](/zh/articles/098-rockchip-power-loss-protection/)
- [fsync(2)](https://manpages.debian.org/trixie/manpages-dev/fsync.2.en.html)
- [rename(2)](https://manpages.debian.org/trixie/manpages-dev/rename.2.en.html)
