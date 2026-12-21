---
title: Sige7 NAS でハッシュが同じバックアップの使用量が 6 GiB 増える理由
description: ArmSoM Sige7 上で二つのイメージを読み出すとバイト列が同じでも、使用量は異なることがあります。GNU du でファイル長と割り当て量を比べます。
excerpt: ArmSoM Sige7 上で二つのイメージを読み出すとバイト列が同じでも、使用量は異なることがあります。GNU du でファイル長と割り当て量を比べます。
translation_key: sige7-nas-sparse-image-copy-space
slug: sige7-nas-sparse-image-copy-space
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- Sige7
- NAS
- Linux
image: /assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp
social_image: /assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp
social_image_alt: 両方の長さは 8 GiB ですが、コピー先の割り当て量は 6 GiB 増えています。
---

## 比較する時点をそろえる

書き込みを止めるか、整合性のあるスナップショットを使います。例では `disk.img` と `/mnt/backup/disk.img` を比較します。ネットワーク共有ではクライアントへの報告値が変わることがあるため、できれば NAS 側のファイルシステムでも確認します。

## 8 GiB と 2 GiB の差を読む

スパースファイルの穴は読み出すとゼロになり、通常データブロックを消費しません。長さ 8 GiB、使用量 2 GiB のイメージを考えます。コピー時に穴をゼロで埋めて書き込むと、コピー先では 8 GiB を使っても SHA-256 は一致します。

![両方の長さは 8 GiB ですが、コピー先の割り当て量は 6 GiB 増えています。](/assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp)

*両方の長さは 8 GiB ですが、コピー先の割り当て量は 6 GiB 増えています。*

```bash
du -B1 --apparent-size -- disk.img /mnt/backup/disk.img
du -B1 -- disk.img /mnt/backup/disk.img
sha256sum -- disk.img /mnt/backup/disk.img
```

## 一つのイメージで復元まで試す

コピー先がスパースファイルに対応していれば、新しいファイル名で GNU `cp --sparse=always` を試し、容量とハッシュを再確認します。一括移行の前に隔離環境で復元し、パーティションテーブルと主要ファイルを確認します。

初回は全体を展開できる空きを確保します。コピー先に 5 GiB しか空きがない場合、元で 2 GiB しか使わない長さ 8 GiB のファイルでも容量不足で止まる可能性があります。

**差分はすべて穴の分ですか？**

圧縮、ブロック共有、割り当て単位も影響します。単一の du の値からスナップショット削除で空く容量は予測できません。

## 技術資料と関連記事

- [ArmSoM Sige7 · 製品情報](https://www.armsom.org/sige7) · [ハードウェア資料](https://docs.armsom.org/armsom-sige7)
- [ユーザー事例：Sige7 で構築するモジュール式ポータブル NAS「ArmSoMNAS」](/ja/articles/armsomnas-sige7-portable-nas/)
- [GNU coreutils · du](https://manpages.debian.org/trixie/coreutils/du.1.en.html)
- [GNU coreutils · cp](https://manpages.debian.org/trixie/coreutils/cp.1.en.html)
