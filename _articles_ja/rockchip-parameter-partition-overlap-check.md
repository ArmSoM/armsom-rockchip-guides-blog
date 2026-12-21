---
title: Rockchip の parameter.txt で拡張後の 2 MiB の重複を見つける
description: CM5 向けの boot 領域を 4 MiB から 6 MiB に増やすと、次の領域はどうなるでしょうか。イメージ作成前に境界を計算します。
excerpt: CM5 向けの boot 領域を 4 MiB から 6 MiB に増やすと、次の領域はどうなるでしょうか。イメージ作成前に境界を計算します。
translation_key: rockchip-parameter-partition-overlap-check
slug: rockchip-parameter-partition-overlap-check
lang: ja
date: '2026-12-18'
author: ArmSoM Editorial
category: storage
products:
- CM5
tags:
- GPT
- parameter.txt
- eMMC
image: /assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp
social_image_alt: 20 MiB の境界を越え、次の領域と 2 MiB 重なります。
---

## @ の前後を確認する

資料の 0x2000@0x8000(boot) は長さが先で、開始位置が 0x8000 です。この形式は 1 セクターが 512 バイトです。元の領域は 16 MiB から 20 MiB の直前までです。次の領域は 0xA000 から新しい終端より先まで続くと仮定します。

## 終端を含めずに計算する

長さを 0x3000 セクターにすると終端は 0xB000、使用する最後のセクターは 0xAFFF です。0xA000 から 0xAFFF までの 4096 セクターが重なります。以下の計算でデバイスへの書き込みは発生しません。

```python
size, start, next_start = 0x3000, 0x8000, 0xA000
end = start + size
overlap = max(0, end - next_start)
print(hex(end), overlap * 512 // (1024**2))
# 0xb000 2
```

![20 MiB の境界を越え、次の領域と 2 MiB 重なります。](/assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp)

*20 MiB の境界を越え、次の領域と 2 MiB 重なります。*

## 完成したイメージと照合する

GPT の名前、開始位置、サイズを確認します。実機では `lsblk -b -o NAME,START,SIZE,PARTLABEL` を使い、列ごとの単位も確認します。後続領域、アラインメント、総容量、更新方法を確認し、データのバックアップと復旧イメージを残します。

計算上の `next_start` を 0xB000 に変えると重複はゼロになります。実際に移行するには後続データとディスク末尾の空きを別に確認します。

**どのアドレスも 512 倍しますか？**

同じセクター定義の項目に限ります。旧形式のオフセットやバイト単位の表示に注意し、例の値で書き込まないでください。

## 技術資料と関連記事

- Rockchip · Partition Layout V1.5.1 · RK-SM-YF-015 · p. 7–8
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 ハードウェア資料](https://docs.armsom.org/armsom-cm5)
- [Rockchipの仕切り:完全な変数、GPT、CMDLINEおよびフラッシュ アドレス ガイド](/ja/articles/146-rockchip-partition/)
- [Linux · lsblk(8)](https://man7.org/linux/man-pages/man8/lsblk.8.html)
