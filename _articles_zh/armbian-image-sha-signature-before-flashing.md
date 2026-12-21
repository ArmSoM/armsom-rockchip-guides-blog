---
title: Armbian 镜像写卡前，怎样核对 SHA-256 和签名？
description: 拿到 ArmSoM 板卡镜像及同版校验文件后，先验证下载的字节与发布者，再交给写卡工具。
excerpt: 拿到 ArmSoM 板卡镜像及同版校验文件后，先验证下载的字节与发布者，再交给写卡工具。
translation_key: armbian-image-sha-signature-before-flashing
slug: armbian-image-sha-signature-before-flashing
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- Armbian
- SHA-256
- OpenPGP
image: /assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp
social_image: /assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp
social_image_alt: 同一个压缩镜像分别接受 SHA-256 摘要检查和发布签名检查
---

## 选准要校验的文件

在 Armbian 板卡下载页确认具体型号、内核分支和镜像版本。把同一发布项的 .img.xz、.sha、.asc 放在同一目录。清单中若写的是 .img.xz，验证对象就是下载下来的压缩文件；提前解压会得到完全不同的摘要。

## 分别读懂两个结果

在 Linux 主机上，把示例文件名改成实际名称。sha256sum 会逐项检查清单指定的文件。GnuPG 则用公钥校验签名；先从 Armbian 官方文档核对该发行签名密钥的完整指纹。仅从同一个陌生镜像站同时下载文件和摘要，不能证明发布者身份。

```bash
image='Armbian_EXAMPLE.img.xz'
sha256sum -c "$image.sha"
gpg --verify "$image.asc" "$image"
```

![同一个压缩镜像分别接受 SHA-256 摘要检查和发布签名检查](/assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp)

## 哪种情况应该重新下载？

若校验报找不到文件，先看是否重命名、混入另一个发行版或校验了错误目录。若文件名匹配而摘要仍不同，重新获取该发行项。通过后保存文件名、摘要、签名指纹和验证日期；写卡工具的写后校验是针对存储介质的另一项检查。

如果摘要通过，但 GnuPG 显示 `No public key`，此时还没有完成身份验证。按发行文档导入并核对密钥，在同一份压缩镜像上重新验证即可，无需为这个提示重新写卡。

## 技术依据与延伸阅读

- [Armbian · Choosing an image](https://docs.armbian.com/getting-started/choosing-an-image/)
- [GnuPG · Verifying signatures](https://gnupg.org/documentation/manuals/gnupg24/gpg.1.html)
- [ArmSoM × Armbian：从镜像选择到第一个 Linux 项目](/zh/articles/armsom-armbian-getting-started/)
