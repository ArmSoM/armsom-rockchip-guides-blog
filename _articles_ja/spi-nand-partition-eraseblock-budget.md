---
title: 16 MiB の SPI NAND 領域に 15.5 MiB のイメージは収まるか
description: 消去ブロックが 128 KiB で、資料の例どおり 5 ブロックを予備にすると残りは 15.375 MiB です。15.5 MiB では 1 ブロック足りません。
excerpt: 消去ブロックが 128 KiB で、資料の例どおり 5 ブロックを予備にすると残りは 15.375 MiB です。15.5 MiB では 1 ブロック足りません。
translation_key: spi-nand-partition-eraseblock-budget
slug: spi-nand-partition-eraseblock-budget
lang: ja
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- CM1
tags:
- SPI NAND
- MTD
- UBI
image: /assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp
social_image: /assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp
social_image_alt: 予備を引くと 128 ブロックのうち 123 が残り、必要な 124 に届きません。
---

## 消去単位を確認する

MTD を使う SLC NAND または SPI NAND で `/proc/mtd` を開き、対象の番号に合わせて `mtd0` を置き換えます。sysfs の `erasesize` はバイト単位です。eMMC や SPI NOR には同じ計算をそのまま適用できません。

## ブロック数に換算する

資料では各領域に 3～4 ブロック、10 MB を超える場合は 4 ブロックに全体の 1% を加えた値が目安です。ここでは 128 ブロックに対して予備 5 という例を使います。イメージは 124 ブロックなので、予備込みで 129 が必要です。ファイルシステムの管理領域は別途見積もります。

```bash
cat /proc/mtd
cat /sys/class/mtd/mtd0/erasesize
```

![予備を引くと 128 ブロックのうち 123 が残り、必要な 124 に届きません。](/assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp)

*予備を引くと 128 ブロックのうち 123 が残り、必要な 124 に届きません。*

## チップ末尾も確認する

この方式ではチップ末尾の 4 物理ブロックが全体の不良ブロック表に使われます。最後の領域はその手前で終え、各開始位置を消去境界にそろえます。将来の増分を見込み、UBI は利用可能な論理ブロックで再計算します。

CM1 のカスタム構成ではまず生の NAND を使うか確認します。消去単位が 128 から 256 KiB になると同じ領域は 64 ブロックになり、再計算が必要です。

**試作機で書ければ量産できますか？**

不良ブロックの分布が異なる個体と、最大サイズの更新用・復旧用イメージでも余裕を確認します。

## 技術資料と関連記事

- Rockchip · Linux Flash Open Source Solution V3.22.0 · RK-KF-YF-314 · p. 17
- [ArmSoM CM1](https://www.armsom.org/cm1) · [CM1 ハードウェア資料](https://docs.armsom.org/armsom-cm1)
- [SPI NAND の corrected_bits が増えたら交換が必要か](/ja/articles/spi-nand-mtd-ecc-counter-deltas/)
- [Linux · UBI](https://docs.kernel.org/filesystems/ubifs.html)
