---
title: eMMC の寿命はあとどのくらいか。EXT_CSD の寿命区分と PRE_EOL_INFO を読む
description: 二つの摩耗区分と予備ブロック警告を記録し、根拠のない残日数への換算を避けます。
excerpt: 二つの摩耗区分と予備ブロック警告を記録し、根拠のない残日数への換算を避けます。
translation_key: emmc-ext-csd-life-estimate-bands
slug: emmc-ext-csd-life-estimate-bands
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: storage
products: []
tags:
- eMMC
- EXT_CSD
- PRE_EOL_INFO
image: /assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp
social_image: /assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp
social_image_alt: eMMC の A・B の寿命区分と予備ブロック状態を独立した項目で表示した例
---

## 対象の eMMC を特定する

lsblk で候補を見つけ、sysfs の type と CID を確認してから MMC デバイス全体の EXT_CSD を読みます。microSD が mmcblk0 になることもあります。実行例は既存フィールドを読む操作です。

## 正確な百分率ではなく範囲を読む

対応デバイスはタイプ A と B の寿命推定値を返します。0x01 は推定使用済み寿命 0～10%、0x02 は 10～20%、0x00 は未定義です。A、B がどの領域に対応するかは部品資料で照合します。二値の加算や平均で残り寿命は求まりません。

```bash
lsblk -o NAME,TYPE,SIZE,MODEL
cat /sys/block/mmcblk0/device/type
cat /sys/block/mmcblk0/device/cid
sudo mmc extcsd read /dev/mmcblk0 | grep -Ei 'life.*time|pre.?eol'
```

![eMMC の A・B の寿命区分と予備ブロック状態を独立した項目で表示した例](/assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp)

## 点検記録を残す

A=0x02、B=0x01、PRE_EOL_INFO=0x01 なら、各区分と予備ブロックの正常状態を個別に記録します。正常、警告、緊急の区分は予備ブロックに関する別の指標です。同じ CID を継続観測し、負荷、I/O エラー、バックアップと照合します。区分の変化だけから交換日を予測することはできません。

一か月おいた二回の測定で A がともに 0x02 なら、分かるのは同じ区間内にあったことまでです。区間内でも消耗は進み得ます。日付、CID、A、B、PRE_EOL、負荷を一緒に記録しておくと次の変化を解釈できます。

## 技術資料と関連記事

- [Linux mmc-utils · EXT_CSD](https://kernel.googlesource.com/pub/scm/utils/mmc/mmc-utils/+/c6692d5f9bf1ab6fbf5694a0b61477621cc4d016/mmc_cmds.c)
- [Rockchip 端末のログが eMMC に書き込む 1 日の量を見積もる](/ja/articles/rockchip-emmc-log-write-budget/)
