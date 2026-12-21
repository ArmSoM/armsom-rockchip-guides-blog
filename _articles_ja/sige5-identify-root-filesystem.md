---
title: "ArmSoM Sige5 の Armbian はどのストレージで動いているか"
description: "microSD、eMMC、NVMe のどれにルートファイルシステムがあるかを特定し、カードなしで起動できるかを別途確認します。"
excerpt: "microSD、eMMC、NVMe のどれにルートファイルシステムがあるかを特定し、カードなしで起動できるかを別途確認します。"
translation_key: "sige5-identify-root-filesystem"
slug: "sige5-identify-root-filesystem"
lang: "ja"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: ["Sige5"]
tags: ["Armbian", "Sige5", "eMMC", "NVMe"]
image: "/assets/rk3576/sige5.webp"
social_image: "/assets/rk3576/sige5.webp"
social_image_alt: "ArmSoM Sige5 シングルボードコンピューター"
---

書き込んだばかりの microSD を Sige5 に挿したのに、以前のアプリがデスクトップに残っている。こうしたときは `/` にマウントされたデバイスから調べます。ファイルマネージャーでカードや SSD が見えることは、Linux がそれを認識したという情報です。


![ArmSoM Sige5 シングルボードコンピューター](/assets/rk3576/sige5.webp)

## ルートのパーティションを物理ディスクまでたどる

```bash
findmnt -no SOURCE,FSTYPE,OPTIONS /
lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS,MODEL,UUID,PARTUUID
cat /proc/cmdline
```

最初の出力でマウント元を読み、二つ目の出力で親ディスクを探します。`/dev/nvme0n1p2` なら、その NVMe ドライブにルートがあります。`mmcblk0p2` の場合は、この起動で `mmcblk0` がどの機器に割り当てられたかを確認します。番号はカーネルや検出順によって変わります。暗号化や LVM を使っていれば対応関係を物理ディスクまでたどります。`overlay` と出たら、コンテナ内のシェルで実行していないか確認してください。

## SD カードと eMMC を見分ける

```bash
for dev in /sys/block/mmcblk[0-9]*; do
  [ -r "$dev/device/type" ] || continue
  printf '%s  ' "${dev##*/}"
  cat "$dev/device/type"
done
```

出力の `SD` または `MMC` を見て、デバイス名、容量、ボードの実装をマウント中のパーティションと照合します。ディスク全体を複製するとファイルシステムの UUID や PARTUUID が重複する場合があります。カーネルの起動引数でこの識別子を使っていたら、今回実際にマウントされたデバイスも確認します。

## 用途に合った方法で確かめる

アプリの保存先が SSD かを知りたい場合は、`findmnt -T /var/lib` のパスを実際のデータディレクトリに置き換えます。カードなしでの起動を確認する場合は、復旧用カードを用意し、正常にシャットダウンしてカードを取り外し、同じ電源でコールドブートします。シリアルログを保存して先の三つのコマンドを再実行します。ルートが NVMe にあることと、SD カードだけを外して起動できることは個別に記録します。 [Sige5 ハードウェアガイド](https://docs.armsom.org/armsom-sige5) · [Armbian 入門](https://docs.armbian.com/User-Guide_Getting-Started/)
