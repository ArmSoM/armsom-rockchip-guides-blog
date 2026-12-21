---
title: Linux の DMA-BUF は合計何バイトか。inode で共有バッファーの重複を除く
description: カメラと表示が共有するオブジェクトを一度だけ数え、論理サイズを求める。
excerpt: カメラと表示が共有するオブジェクトを一度だけ数え、論理サイズを求める。
translation_key: linux-dmabuf-unique-inode-accounting
slug: linux-dmabuf-unique-inode-accounting
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- Linux
- DMA-BUF
- inode
image: /assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting.webp
social_image: /assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting-share.webp
social_image_alt: 共有された 4 MiB と別の 2 MiB を inode 単位で合計すると 6 MiB になる例
---

カメラと表示のプロセスは同じバッファーを参照できます。ファイル記述子ごとにサイズを足すと過大になります。観測時刻と範囲を決め、そのとき見えるオブジェクトごとに集計します。

## カーネルの統計を確認する

CONFIG_DMABUF_SYSFS_STATS が有効なら /sys/kernel/dmabuf/buffers の下に inode ごとのディレクトリーが現れます。size と exporter_name を読みます。見えないときは設定と権限を確認します。統計がないことは使用量ゼロを意味しません。

```bash
root=/sys/kernel/dmabuf/buffers
for obj in "$root"/*; do
  [ -r "$obj/size" ] || continue
  bytes=$(cat "$obj/size") || continue
  exporter=$(cat "$obj/exporter_name") || continue
  printf '%s\t%s\t%s\n' "${obj##*/}" "$bytes" "$exporter"
done
```

![共有された 4 MiB と別の 2 MiB を inode 単位で合計すると 6 MiB になる例](/assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting.webp)

## 三つの参照から二つの実体を数える

二つのプロセスが 4 MiB の inode 410 を参照し、別に 2 MiB の inode 411 があるとします。参照単位では 10 MiB、重複を除くと 6 MiB です。再起動をまたぐ記録や離れた時刻の inode を同一視しないようにします。

エクスポーター名は生成元の分類に使えますが、利用者をすべて表すものではありません。カメラが 8 個をエクスポートし表示側が 3 個だけインポートすれば、両側の個数が異なるのは自然です。

## 取得前後の変化を見る

取得前、ストリーミング中、停止後に採取し、エクスポーターごとに比較します。列挙中にオブジェクトが解放されることもあります。論理サイズ、プロセス専有量、物理メモリー常駐量、CMA の空き容量は別々の指標です。

## 技術資料と関連記事

- [Linux kernel · DMA-BUF statistics](https://docs.kernel.org/driver-api/dma-buf.html)
- [Linux kernel · procfs](https://docs.kernel.org/filesystems/proc.html)
- [Rockchip Linux DMA-BUF: メモリ リーク、IOVA、ピーク使用量のデバッグ](/ja/articles/084-rockchip-linux-dmabuf/)
