---
title: Rockchip の DTBO が適用できないとき、足りないラベルをオフラインで探す
description: Sige5 に dtoverlay の設定を移すときは、実際に起動に使う DTB と DTBO を作業用ディレクトリにコピーし、参照関係から確認します。
excerpt: Sige5 に dtoverlay の設定を移すときは、実際に起動に使う DTB と DTBO を作業用ディレクトリにコピーし、参照関係から確認します。
translation_key: rockchip-dtoverlay-dtbo-missing-symbols
slug: rockchip-dtoverlay-dtbo-missing-symbols
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products:
- Sige5
tags:
- dtoverlay
- DTBO
- Rockchip
image: /assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp
social_image: /assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp
social_image_alt: i2c3 の参照にはベースまたは先行オーバーレイの定義が必要です。
---

## オーバーレイが必要とするもの

周辺機器が `&i2c3` を参照していれば、通常は `/__fixups__` に外部参照が現れます。`fdtget` でプロパティ名を列挙します。`target-path` を使い、ほかに外部参照がなければこのノードがない場合もあります。

## ベース側が公開するもの

`/__symbols__` の `i2c3` を読みます。`i2c2` だけがある場合は、置き換える前に回路図、端子、基板版を照合します。ラベル指定ではベースのビルド時に `dtc -@` でシンボルを生成したかも確認します。

![i2c3 の参照にはベースまたは先行オーバーレイの定義が必要です。](/assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp)

*i2c3 の参照にはベースまたは先行オーバーレイの定義が必要です。*

## コピーで起動順を再現する

dtc のあるホストで下記のファイル名を置き換えます。先行するオーバーレイがラベルを供給することもあるので、複数なら起動順に `fdtoverlay` に渡します。出力のノードパス、status、ピン設定を調べます。

```bash
fdtget -p add.dtbo /__fixups__
fdtget -p base.dtb /__symbols__
fdtget -t s base.dtb /__symbols__ i2c3
out=$(mktemp -d) &&
  fdtoverlay -i base.dtb -o "$out/merged.dtb" add.dtbo &&
  dtc -I dtb -O dts "$out/merged.dtb" > "$out/merged.dts" &&
  printf '%s\n' "$out/merged.dts"
```

二つ目のオーバーレイが単独で失敗し、一つ目の後で成功するなら、最初の合成結果を新しいベースにしてシンボルを列挙します。差分から最初のオーバーレイが追加したラベルが分かります。

**合成してもデバイスが出ない？**

稼働中のツリーと出力を比べます。ノードが一致すれば、次はドライバーの照合と probe ログを確認します。

## 技術資料と関連記事

- [ArmSoM Sige5 · 製品情報](https://www.armsom.org/sige5) · [ハードウェア資料](https://docs.armsom.org/armsom-sige5)
- [Raspberry Pi の config.txt にある dtoverlay を Rockchip Linux に移す](/ja/articles/pi-config-txt-to-rockchip-overlays/)
- [Linux · Overlay notes](https://docs.kernel.org/devicetree/overlay-notes.html)
- [Linux · Dynamic resolver](https://docs.kernel.org/devicetree/dynamic-resolution-notes.html)
- [dtc · fdtoverlay](https://github.com/dgibson/dtc/blob/main/fdtoverlay.c)
