---
title: RKNN Runtime 更新後に Linux が読み込んだ librknnrt.so を確認する
description: ArmSoM Sige7 ではシステムとアプリの両方に RKNN Runtime が置かれることがあります。推論を一度実行し、その処理を担当したプロセスのマッピングを調べます。
excerpt: ArmSoM Sige7 ではシステムとアプリの両方に RKNN Runtime が置かれることがあります。推論を一度実行し、その処理を担当したプロセスのマッピングを調べます。
translation_key: rknn-runtime-loaded-librknnrt-linux
slug: rknn-runtime-loaded-librknnrt-linux
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: ai
products:
- Sige7
tags:
- RKNN
- librknnrt.so
- RK3588
image: /assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp
social_image: /assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp
social_image_alt: 二つの領域が同じファイルを参照し、置き換え後のファイルは別の inode を持つ例です。
---

## ワーカーを選ぶ

起動プログラムが子プロセスにモデルを読み込ませる場合があります。調査権限のあるワーカーの PID を指定します。コンテナでは PID とマウントの名前空間を合わせ、途中の再起動に気付けるよう開始時刻を控えます。

## 依存関係とマッピングを照合する

maps の各行には権限、デバイス番号、inode、パスが並びます。コードとデータは別の行に出るため、デバイス番号と inode でまとめます。`readelf` が示すのは実行ファイルの依存関係と検索パスです。プラグインが `dlopen` で開くライブラリは本体の `NEEDED` に出ないことがあります。

![二つの領域が同じファイルを参照し、置き換え後のファイルは別の inode を持つ例です。](/assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp)

*二つの領域が同じファイルを参照し、置き換え後のファイルは別の inode を持つ例です。*

```bash
read -r -p 'PID: ' pid
grep -F 'librknnrt.so' "/proc/$pid/maps"
readelf -d "/proc/$pid/exe" | grep -E 'NEEDED|RPATH|RUNPATH'
read -r -p 'Library path: ' lib
stat -Lc '%Hd %Ld %i' -- "$lib" |
  while read -r major minor inode; do
    printf 'dev=%02x:%02x inode=%s\n' "$major" "$minor" "$inode"
  done
```

二つ目の入力欄には maps の絶対パスから末尾の `(deleted)` を除いて指定します。GNU stat の出力からデバイス番号を 16 進数に変換して照合します。該当パスにファイルがなければその旨を記録します。

## 古い参照を調べる

ファイルを置き換えても以前のマッピングは残り得ます。`(deleted)` を含む行を記録し、同じパスの現行ファイルとデバイス番号、inode を比較します。計画した再起動後に同じ入力でマッピングとバージョンを再確認します。

**パスが同じなら同じバージョンですか？**

パスは再利用できます。配布物のチェックサムとアプリが示す RKNN API のバージョンも照合します。ドライバーは別に記録します。

## 技術資料と関連記事

- [ArmSoM Sige7 · 製品情報](https://www.armsom.org/sige7) · [ハードウェア資料](https://docs.armsom.org/armsom-sige7)
- [RKNN Runtime C API V2.5.0 — プラットフォーム、ヘッダー、リンク](/ja/articles/rknn-v250-runtime-api-overview-linking/)
- [Linux · proc_pid_maps](https://manpages.debian.org/trixie/manpages/proc_pid_maps.5.en.html)
- [glibc · ld.so](https://manpages.debian.org/trixie/manpages/ld.so.8.en.html)
- [GNU coreutils · stat](https://manpages.debian.org/trixie/coreutils/stat.1.en.html)
