---
title: 两份 SquashFS 固件哈希不同，根文件系统到底改了什么？
description: 离线比较超级块、文件清单和指定文件内容，把封装差异与应用变更分开记录。
excerpt: 离线比较超级块、文件清单和指定文件内容，把封装差异与应用变更分开记录。
translation_key: squashfs-rootfs-release-comparison
slug: squashfs-rootfs-release-comparison
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- SquashFS
- rootfs
- firmware
image: /assets/engineering-notes-20261208/squashfs-rootfs-release-comparison.webp
social_image: /assets/engineering-notes-20261208/squashfs-rootfs-release-comparison-share.webp
social_image_alt: 同一轮固件比较中镜像、文件清单和文件内容三种不同的证据
---

同一产品的两份 rootfs 镜像哈希不同，只能确认这两个压缩文件的字节不同。要判断某个服务是否真的升级，最好从一个明确的问题入手，例如两个版本中的系统版本文件内容是否相同。

## 确认手里是独立的 SquashFS

先用 unsquashfs -s 查看两份镜像的超级块，记录压缩器、块大小、创建信息，再列出文件路径和权限。若输入是整盘镜像、Android sparse 或 OTA 包，要先识别并提取对应文件系统。命令里的文件名只是本地示例。

```bash
set -e -o pipefail
sha256sum rootfs-{a,b}.sqfs
for img in rootfs-{a,b}.sqfs; do
  unsquashfs -s "$img"
  unsquashfs -ll "$img" > "$img.list"
done
diff -u rootfs-{a,b}.sqfs.list || test "$?" -eq 1
```

![同一轮固件比较中镜像、文件清单和文件内容三种不同的证据](/assets/engineering-notes-20261208/squashfs-rootfs-release-comparison.webp)

## 比较实际交付的文件

在清单中确认常规文件路径。用 -cat 直接读取内容并计算摘要，不用挂载或写入设备。若 etc/os-release 是符号链接，先找其目标。启用管道错误检查，确认每次读取成功，否则空输入也会算出一个正常外观的哈希值。

先在两个清单里确认示例路径 usr/lib/os-release 都存在。若项目没有这个文件，可换成已知的服务二进制或项目配置文件，在两份镜像中使用同一相对路径。

```bash
set -e -o pipefail
for img in rootfs-{a,b}.sqfs; do
  printf '%s: ' "$img"
  unsquashfs -cat "$img" usr/lib/os-release | sha256sum
done
```

## 编写发布差异记录

把镜像整体摘要、元数据差异、选中文件的摘要分别列出。若选中文件相同，可说明该文件内容相同；程序权限、符号链接、扩展属性、其他配置及压缩参数仍需按验收范围另查。

## 技术资料与延伸阅读

- [Squashfs tools · unsquashfs](https://github.com/plougher/squashfs-tools)
- [Linux_Diff_Firmware：制作和验证 Rockchip 差分 OTA 包](/zh/articles/rockchip-tool-diff-firmware/)
