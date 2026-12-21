---
title: RKNN Runtime 升级后，怎样确认 Linux 进程加载了哪份 librknnrt.so？
description: 在 ArmSoM Sige7 上，系统目录和应用目录可能各有一份 RKNN Runtime。让目标进程完成一次推理，再查它实际映射的文件。
excerpt: 在 ArmSoM Sige7 上，系统目录和应用目录可能各有一份 RKNN Runtime。让目标进程完成一次推理，再查它实际映射的文件。
translation_key: rknn-runtime-loaded-librknnrt-linux
slug: rknn-runtime-loaded-librknnrt-linux
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: ai
products:
- Sige7
tags:
- RKNN
- librknnrt.so
- RK3588
image: /assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp
social_image: /assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp
social_image_alt: 示例中两个内存段来自同一文件，磁盘上同路径的新文件已有另一个 inode。
---

## 选对运行推理的进程

例如启动器派生了一个工作进程，模型由后者加载。对自己有权限检查的工作进程输入 PID。若使用容器，在同一 PID 和挂载命名空间内执行检查，记录启动时间，避免进程重启后看错对象。

## 把映射和依赖分开看

maps 每行有权限、设备号、inode 和路径。同一文件的代码段和数据段常占多行，先按设备号和 inode 分组。`readelf` 展示主程序声明的依赖和搜索路径。插件用 `dlopen` 延迟打开的库可能不会出现在主程序的 `NEEDED` 中。

![示例中两个内存段来自同一文件，磁盘上同路径的新文件已有另一个 inode。](/assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp)

*示例中两个内存段来自同一文件，磁盘上同路径的新文件已有另一个 inode。*

```bash
read -r -p 'PID: ' pid
grep -F 'librknnrt.so' "/proc/$pid/maps"
readelf -d "/proc/$pid/exe" | grep -E 'NEEDED|RPATH|RUNPATH'
read -r -p 'Library path: ' lib
stat -Lc '%Hd %Ld %i' -- "$lib" |
  while read -r major minor inode; do
    printf 'dev=%02x:%02x inode=%s\n' "$major" "$minor" "$inode"
  done
```

第二个提示处输入 maps 中的绝对路径，去掉行尾的 `(deleted)` 标记。最后一段用 GNU stat 读取当前文件，并把设备号转成十六进制，便于逐列比较。若该路径已经不存在，保留缺失记录即可。

## 解释更新后仍然用旧库的原因

若旧文件被替换，原进程仍可保留旧映射。看到 `(deleted)` 时记下原记录，再把当前路径的设备号与 inode 同映射对照。安排一次受控重启，重复相同输入并重新记录映射及运行时版本。

**路径相同就能确定版本相同吗？**

路径可以被复用。对版本敏感的部署，再核对发布包校验值和应用报告的 RKNN API 版本，驱动版本另记。

## 技术资料与延伸阅读

- [ArmSoM Sige7 · 产品页](https://www.armsom.org/sige7) · [硬件文档](https://docs.armsom.org/armsom-sige7)
- [RKNN Runtime C API V2.5.0 — 平台支持、头文件与编译链接](/zh/articles/rknn-v250-runtime-api-overview-linking/)
- [Linux · proc_pid_maps](https://manpages.debian.org/trixie/manpages/proc_pid_maps.5.en.html)
- [glibc · ld.so](https://manpages.debian.org/trixie/manpages/ld.so.8.en.html)
- [GNU coreutils · stat](https://manpages.debian.org/trixie/coreutils/stat.1.en.html)
