---
title: SPI NAND の corrected_bits が増えたら交換が必要か
description: W25N 系部品を Linux で評価するときは、同じ MTD パーティションで三つの指標を読み比べます。
excerpt: W25N 系部品を Linux で評価するときは、同じ MTD パーティションで三つの指標を読み比べます。
translation_key: spi-nand-mtd-ecc-counter-deltas
slug: spi-nand-mtd-ecc-counter-deltas
lang: ja
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: storage
products: []
tags:
- SPI NAND
- ECC
- MTD
image: /assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp
social_image: /assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp
social_image_alt: 同じ MTD の観測区間で増えたのは訂正ビット数の 6 だけです。
---

## カウンターの対象を合わせる

/proc/mtd のパーティション名を mtdX の name と type に照合します。隣の番号は別パーティションや別チップの場合があります。corrected_bits は訂正したビット数、ecc_failures は訂正不能な ECC イベント、bad_blocks は不良ブロック数です。

## 同じ起動中に差分を取る

対象領域、読み取り量、二つの採取時刻を記録します。corrected_bits が 17 から 23、ecc_failures は両方 0、bad_blocks は両方 2 なら、区間中に 6 ビットが訂正されています。二つの不良ブロックは観測開始前から数えられていたものです。

![同じ MTD の観測区間で増えたのは訂正ビット数の 6 だけです。](/assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp)

*同じ MTD の観測区間で増えたのは訂正ビット数の 6 だけです。*

```bash
cat /proc/mtd
m=/sys/class/mtd/mtd0
for key in name type corrected_bits ecc_failures bad_blocks; do
  if [ -r "$m/$key" ]; then
    printf '%s: ' "$key"
    cat "$m/$key"
  fi
done
```

## 詳しく調べる条件

訂正不能の値とアプリの読み取りエラーが同時に増えたら、オフセット、カーネルログ、コントローラー設定を保存し、該当部品の ECC 要件と照合します。バックグラウンドの読み取りも計数に影響します。累積訂正数だけで残り寿命は算出できません。

訂正された 6 ビットは複数ページ、複数の ECC 単位、異なる読み出しに分散した可能性があります。単位ごとの訂正限界との余裕を知るには、より細かな記録が必要です。

**二つの NAND で訂正ビットが 6 ずつ増えた。どちらが健全？**

読み出し量も記録します。例えば A は 16 MiB、B は 128 MiB なら、同じ「+6」でも負荷が異なります。範囲、回数、ECC 設定をそろえてから、訂正ビット数と訂正不能エラー数の差分を別々に比較します。

## 技術資料と関連記事

- [Linux · MTD sysfs ABI](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-class-mtd)
- [Rockchip フラッシュ承認ベンダー リスト: SPI NOR、SPI NAND、および SLC](/ja/articles/028-rockchip-flash-avl/)
