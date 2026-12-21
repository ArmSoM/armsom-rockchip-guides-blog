---
title: Rockchip 的 DTBO 合并失败，怎样离线查出缺少的设备树标签？
description: 在 Sige5 上迁移 dtoverlay 配置时，把实际启动的 DTB 和待加载的 DTBO 复制到工作目录。先检查符号引用，再试合并，全程只写临时文件。
excerpt: 在 Sige5 上迁移 dtoverlay 配置时，把实际启动的 DTB 和待加载的 DTBO 复制到工作目录。先检查符号引用，再试合并，全程只写临时文件。
translation_key: rockchip-dtoverlay-dtbo-missing-symbols
slug: rockchip-dtoverlay-dtbo-missing-symbols
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products:
- Sige5
tags:
- dtoverlay
- DTBO
- Rockchip
image: /assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp
social_image: /assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp
social_image_alt: 覆盖层引用 i2c3，基础树要提供对应标签或由更早的覆盖层补足。
---

## 先问覆盖层需要什么

示例外设引用 `&i2c3`。编译后的覆盖层通常在 `/__fixups__` 中列出外部引用。用 `fdtget` 列出属性名，记录每一个标签。使用 `target-path` 且没有其他外部引用的覆盖层可能没有这一节点。

## 再问基础树导出了什么

在基础树的 `/__symbols__` 下读取 `i2c3`。若只导出 `i2c2`，即使能找到另一个 I²C 控制器也不能直接替换。回到原理图核对引脚、控制器和板卡版本。用标签寻址时，还要确认基础树构建时通过 `dtc -@` 生成了符号。

![覆盖层引用 i2c3，基础树要提供对应标签或由更早的覆盖层补足。](/assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp)

*覆盖层引用 i2c3，基础树要提供对应标签或由更早的覆盖层补足。*

## 用副本复现启动顺序

在装有 dtc 工具的主机运行下方命令，文件名替换成副本。多层覆盖按引导器顺序传给 `fdtoverlay`，前一层可能提供后一层需要的标签。合并成功后核对输出树里的目标路径、status 和引脚配置。

```bash
fdtget -p add.dtbo /__fixups__
fdtget -p base.dtb /__symbols__
fdtget -t s base.dtb /__symbols__ i2c3
out=$(mktemp -d) &&
  fdtoverlay -i base.dtb -o "$out/merged.dtb" add.dtbo &&
  dtc -I dtb -O dts "$out/merged.dtb" > "$out/merged.dts" &&
  printf '%s\n' "$out/merged.dts"
```

例如单独合并第二个 DTBO 失败，按启动顺序先加载第一个再合并却成功。可以把第一个合并结果当作新的基础树，重新列出它的符号表。两次列表的差异能说明是谁提供了缺失标签。

**合并成功，为什么板端还没设备？**

再看运行中的设备树是否有同样的节点。若节点一致，转查驱动匹配和探测日志。离线合并只验证文件之间的关系。

## 技术资料与延伸阅读

- [ArmSoM Sige5 · 产品页](https://www.armsom.org/sige5) · [硬件文档](https://docs.armsom.org/armsom-sige5)
- [树莓派 config.txt 里的 dtoverlay，怎样迁移到 Rockchip Linux？](/zh/articles/pi-config-txt-to-rockchip-overlays/)
- [Linux · Overlay notes](https://docs.kernel.org/devicetree/overlay-notes.html)
- [Linux · Dynamic resolver](https://docs.kernel.org/devicetree/dynamic-resolution-notes.html)
- [dtc · fdtoverlay](https://github.com/dgibson/dtc/blob/main/fdtoverlay.c)
