---
title: SD から SSD に複製した Orange Pi が実際に使っているルートディスクを調べる
description: 新しいディスクを接続して起動できるだけでは、ルート ファイル システムが新しいディスクから取得されるとは限りません。
excerpt: 新しいディスクを接続して起動できるだけでは、ルート ファイル システムが新しいディスクから取得されるとは限りません。ブートローダー、カーネル、およびルート ファイルシステムはそれぞれ異なるメディアから取得される場合があり、フルディスク クローンは同じパーティション ID をコピーする場合があります。 Orange Pi または ArmSoM ストレージの移行が完了したら、レイヤーごとに確認する必要があります。
translation_key: orange-pi-cloned-ssd-root-uuid
slug: orange-pi-cloned-ssd-root-uuid
lang: ja
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

ブートローダー、カーネル、およびルート ファイルシステムはそれぞれ異なるメディアから取得される場合があり、フルディスク クローンは同じパーティション ID をコピーする場合があります。 Orange Pi または ArmSoM ストレージの移行が完了したら、レイヤーごとに確認する必要があります。

## マウントされているオブジェクトを見つけ出す

findmnt / を使用してルート マウント ソースを表示し、lsblk -o NAME,MODEL,SIZE,FSTYPE,UUID,PARTUUID,MOUNTPOINTS を使用して物理メディアにマッピングします。現在のシステムの lsblk にフィールドがない場合は、フィールドを削除して再度確認できます。元のカードと新しいディスクのロゴを並べて保管します。

## 「成功しているように見える」状況の特定

2 つのファイル システムが同じ UUID を持っている場合、システムが識別によって検索すると、予想とは異なるメディアにヒットする可能性があります。まずバックアップしてブート構成に使用されている識別子を確認し、調整後に関連するスタートアップ構成とマウント構成を同期して更新します。電源投入時のトラブルシューティング中に、唯一使用可能なオリジナルのカードを変更しないでください。

## 2 つの結果をそれぞれ記録します

デバイスによってサポートされているブート トポロジで、ルート ファイル システムの場所と、ブートが依存するブート メディアを確認します。設計が元々カード上でのブートと SSD 上での実行を必要とする場合は、現場で誤ってブート カードを引き抜くことを避けるために、メンテナンス注文書に両方を明確にマークする必要があります。

## 実行中のルート パーティションとデバイス ID を確認します

~~~sh
findmnt -no SOURCE,FSTYPE,OPTIONS /
lsblk -o NAME,MODEL,SIZE,UUID,PARTUUID,MOUNTPOINTS
cat /proc/cmdline
~~~

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [lsblk util-linux のマニュアル ソース コード](https://github.com/util-linux/util-linux/blob/master/lsblk-cmd/lsblk.8.adoc)
- [Orange Pi公式システム構築倉庫](https://github.com/orangepi-xunlong/orangepi-build)

## 関連する記事

- [Radxa ROCK 5B を NVMe から起動するときの SPI ブートローダーの役割](/ja/articles/radxa-rock5b-spi-nvme-boot-chain/)
- [SD カード交換後の Orange Pi が rootfs を見つけられないときのログの読み方](/ja/articles/orange-pi-sd-boot-rootfs-panic/)
