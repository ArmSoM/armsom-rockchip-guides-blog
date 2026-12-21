---
title: RK3588 で NVMe を更新しても U-Boot が旧版のままになる理由
description: Sige7 の Linux は新しくなったのに起動直後の表示が変わらない場合、ブートローダー、カーネル、ルートファイルシステムの読み出し元を分けて調べます。
excerpt: Sige7 の Linux は新しくなったのに起動直後の表示が変わらない場合、ブートローダー、カーネル、ルートファイルシステムの読み出し元を分けて調べます。
translation_key: rk3588-nvme-image-uboot-version-spi-nor
slug: rk3588-nvme-image-uboot-version-spi-nor
lang: ja
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- RK3588
- NVMe
- SPI NOR
- U-Boot
image: /assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp
social_image: /assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp
social_image_alt: シリアル表示でローダーの版を、マウント情報でルートの所在を確認します。
---

## 電源投入時からシリアルログを取る

SPI NOR から起動し、NVMe にシステムを置く RK3588 の例では、BootROM が NOR から初期コードを読み込み、後から U-Boot が PCIe を初期化して SSD を検出します。手元の Sige7 の構成を確認し、SPL と U-Boot の版、起動項目、カーネルの読み出し元を記録します。

## ルートの実体を調べる

以下は読み取り専用の確認です。ルートのマウント元とパーティション UUID を起動引数と照合します。overlay やマッパーの場合は下層のデバイスまで追います。カーネルの版だけではローダーの格納先は分かりません。

```bash
findmnt -no SOURCE,FSTYPE /
lsblk -o NAME,TYPE,PARTUUID,UUID,MOUNTPOINT
cat /proc/cmdline
cat /proc/mtd
```

![シリアル表示でローダーの版を、マウント情報でルートの所在を確認します。](/assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp)

*シリアル表示でローダーの版を、マウント情報でルートの所在を確認します。*

## 更新対象と照らし合わせる

ルートだけを更新したなら、旧版の起動表示は想定どおりです。NVMe の検出で止まる場合は、先に U-Boot 側の PCIe 対応と組み込みデバイスツリーを調べます。Linux を書き直しても検出条件は変わりません。

たとえばカーネルは eMMC から読み、ルートの PARTUUID が NVMe を指す場合、SSD 上のカーネルだけを更新しても反映されません。両方の場所を更新手順に残します。

**`/proc/mtd` がなければ NOR は未搭載ですか？**

回路図、MTD 設定、SPI NOR の検出ログを確認してください。ブートローダー更新前には復旧手段と基板に合ったバックアップを用意します。

## 技術資料と関連記事

- Rockchip · Dual Storage V1.4.0 · RK-KF-YF-461 · p. 3, 5, 10–11
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 ハードウェア資料](https://docs.armsom.org/armsom-sige7)
- [完全なRockchipデュアルストレージガイド:NOR + EMMC / NVMe、PCIe EP、パッケージングおよびOTA](/ja/articles/102-rockchip-dual-storage/)
- [Linux · findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html)
