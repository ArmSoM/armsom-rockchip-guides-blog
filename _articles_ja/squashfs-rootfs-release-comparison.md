---
title: 二つの SquashFS イメージでハッシュが異なるとき、rootfs の変更点をどう探すか
description: スーパーブロック、ファイル一覧、個別ファイルをオフラインで比較する。
excerpt: スーパーブロック、ファイル一覧、個別ファイルをオフラインで比較する。
translation_key: squashfs-rootfs-release-comparison
slug: squashfs-rootfs-release-comparison
lang: ja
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
social_image_alt: イメージ、ディレクトリー情報、ファイル本体の三段階で比較する流れ
---

イメージ全体のハッシュが異なると、圧縮済みファイルのバイト列が違うことは分かります。リリース判定では、たとえば OS のバージョンファイルが実際に変わったかを調べると範囲を絞れます。

## 独立したファイルシステムを確認する

両方のイメージで unsquashfs -s を実行し、圧縮方式、ブロックサイズ、作成情報を記録します。次にパスと権限を一覧にします。ディスク全体、Android sparse、OTA パッケージなら、対象ファイルシステムを先に取り出します。

```bash
set -e -o pipefail
sha256sum rootfs-{a,b}.sqfs
for img in rootfs-{a,b}.sqfs; do
  unsquashfs -s "$img"
  unsquashfs -ll "$img" > "$img.list"
done
diff -u rootfs-{a,b}.sqfs.list || test "$?" -eq 1
```

![イメージ、ディレクトリー情報、ファイル本体の三段階で比較する流れ](/assets/engineering-notes-20261208/squashfs-rootfs-release-comparison.webp)

## 出荷されたファイルを比較する

両方に存在する通常ファイルを選び、-cat で取り出した内容を直接ハッシュ化します。etc/os-release がリンクなら先に実体を探します。空の入力でもハッシュ値は出るため、パイプライン全体が成功したことを確認します。

例の usr/lib/os-release が両方の一覧にあることを確認します。含まれない場合はサービスの実行ファイルや設定ファイルを選び、同じ相対パスで比較します。

```bash
set -e -o pipefail
for img in rootfs-{a,b}.sqfs; do
  printf '%s: ' "$img"
  unsquashfs -cat "$img" usr/lib/os-release | sha256sum
done
```

## リリース記録にまとめる

イメージ全体のハッシュ、メタデータの差分、個別ファイルのハッシュを分けて記録します。比較したファイルの内容が一致しても、権限、シンボリックリンク、拡張属性や他の設定は別途確認が必要です。

## 技術資料と関連記事

- [Squashfs tools · unsquashfs](https://github.com/plougher/squashfs-tools)
- [Linux_Diff_Firmware:Rockchipの差動OTAパッケージをビルドする](/ja/articles/rockchip-tool-diff-firmware/)
