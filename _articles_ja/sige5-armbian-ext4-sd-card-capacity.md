---
title: Sige5 の microSD を大きくしても Armbian のルートが 8 GiB のままになる理由
description: カード全体、ルートパーティション、ext4 の順で容量を比較します。最初に大きな差が出る境界が調査の出発点です。
excerpt: カード全体、ルートパーティション、ext4 の順で容量を比較します。最初に大きな差が出る境界が調査の出発点です。
translation_key: sige5-armbian-ext4-sd-card-capacity
slug: sige5-armbian-ext4-sd-card-capacity
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Sige5
tags:
- Sige5
- Armbian
- ext4
image: /assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp
social_image: /assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp
social_image_alt: 概算例ではカードとパーティションの間に大きな差があります。
---

## 測定対象のカードを確認する

Sige5 で `findmnt` を実行し、ルートのマウント元を確認します。NVMe が表示されたら df は別のドライブを見ています。例はパーティション上に直接 ext4 がある構成です。暗号化や LVM がある場合はその層も記録します。

## 三つの値を並べる

カードが 59.5 GiB、パーティションが 8 GiB、ファイルシステムが 7.8 GiB なら、大部分はパーティションの外です。直後の未割り当て領域を調べます。パーティションが 58 GiB に広がっても ext4 が 7.8 GiB のままなら、ファイルシステム拡張の工程を確認します。

単位もそろえます。公称 64 GB は約 59.6 GiB です。この換算だけで 8 GiB になることはありません。以下ではどちらもバイトで表示し、`lsblk` の SIZE と df の総容量を比較します。

![概算例ではカードとパーティションの間に大きな差があります。](/assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp)

*概算例ではカードとパーティションの間に大きな差があります。*

```bash
findmnt -no SOURCE,FSTYPE /
lsblk -b -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS
df -B1 -T /
```

## 変更前に境界を記録する

バックアップを取り、開始・終了セクターとマウント元を保存します。`resize2fs` が操作するのはファイルシステムです。末尾まで延ばすと復旧領域に重なる場合があります。イメージの手順で拡張後、同じコマンドで再確認します。

**Avail が Size よりずっと小さいのは？**

Used と予約ブロックを確認します。拡張の判定には合計容量を使います。ログやアプリのデータも空き容量に影響します。

## 技術資料と関連記事

- [ArmSoM Sige5 · 製品情報](https://www.armsom.org/sige5) · [ハードウェア資料](https://docs.armsom.org/armsom-sige5)
- [ArmSoM Sige5 の Armbian はどのストレージで動いているか](/ja/articles/sige5-identify-root-filesystem/)
- [Linux · lsblk](https://manpages.debian.org/trixie/util-linux/lsblk.8.en.html)
- [e2fsprogs · resize2fs](https://manpages.debian.org/trixie/e2fsprogs/resize2fs.8.en.html)
