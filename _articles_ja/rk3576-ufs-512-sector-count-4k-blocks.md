---
title: RK3576 で UFS 容量が 8 倍になる理由。YMUS9B2TE3A2C1 とセクターの単位
description: 独自基板の検査では blockdev --getsize64 で対象 LUN のバイト数を確認します。--getsz の値に 4096 を掛けると容量を 8 倍に見積もる場合があります。
excerpt: 独自基板の検査では blockdev --getsize64 で対象 LUN のバイト数を確認します。--getsz の値に 4096 を掛けると容量を 8 倍に見積もる場合があります。
translation_key: rk3576-ufs-512-sector-count-4k-blocks
slug: rk3576-ufs-512-sector-count-4k-blocks
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products: []
tags:
- RK3576
- UFS
- YMUS9B2TE3A2C1
image: /assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp
social_image: /assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp
social_image_alt: 単位を合わせると二つの数え方で同じ容量になります。
---

## 部品とデバイスを対応付ける

Rockchip の一覧ではこの部品は 256 GB です。実装表と部品を照合し、起動ログと SCSI アドレスでユーザー LUN を特定します。各製品の搭載ストレージは個別に確認します。

## 同じ容量を二通りで数える

`--getsz` が 500,000,000、`--getss` が 4096 とします。前者は常に 512 バイト単位、後者は論理セクターのサイズです。合計 256,000,000,000 バイト、約 238.42 GiB で、4 KiB の論理ブロックなら 62,500,000 個です。

![単位を合わせると二つの数え方で同じ容量になります。](/assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp)

*単位を合わせると二つの数え方で同じ容量になります。*

## 検査票にはバイト数を残す

確認した LUN 全体のパスを入力し、`--getsz` × 512 と `--getsize64` を照合します。パーティション、ファイルシステム、空き容量は別々に記録します。

```bash
lsblk -b -o NAME,TYPE,HCTL,SIZE,LOG-SEC,MODEL
read -r -p 'LUN path: ' dev
sudo blockdev --getsz "$dev"
sudo blockdev --getss "$dev"
sudo blockdev --getsize64 "$dev"
```

検収表ではバイト数を論理セクターサイズで割って論理ブロック数を出し、掛け戻して元の値になるか確認します。ちょうど 8 倍の差なら表の計算式が使う単位を最初に調べます。

**256 GB なら必ずこのバイト数になる？**

図は計算用の例です。ユーザー領域、ほかの LUN、予約領域は該当ロットの設定と照合します。

## 技術資料と関連記事

- [RK3576 用の YMUS9B2TE3A2C1 と YMUS9B4TF2D1C1 は置換できるか。UFS の電源を比較する](/ja/articles/rk3576-ymtc-ufs-power-rails/)
- [Rockchip UFS 承認ベンダーリスト: RK3576 デバイス選択参照](/ja/articles/030-rockchip-ufs-avl/)
- [util-linux · blockdev](https://manpages.debian.org/trixie/util-linux/blockdev.8.en.html)
- [util-linux · lsblk](https://manpages.debian.org/trixie/util-linux/lsblk.8.en.html)
