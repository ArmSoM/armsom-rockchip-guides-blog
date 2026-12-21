---
title: RK817 の表示が 1.8 V なのに負荷端が 0 V のとき、どこを測るか
description: Linux の設定値、イネーブル状態、実際の供給電圧を分けて調べます。
excerpt: Linux の設定値、イネーブル状態、実際の供給電圧を分けて調べます。
translation_key: rk817-regulator-enable-versus-voltage
slug: rk817-regulator-enable-versus-voltage
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: power
products: []
tags:
- RK817
- PMIC
- regulator
image: /assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp
social_image: /assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp
social_image_alt: 設定電圧、レギュレーター出力、負荷端子を別の観測点として示した例
---

## 同じ電源レールを特定する

周辺機器の電源端子からネット名、ロードスイッチ、RK817 の出力へ回路図を逆にたどります。該当基板のデバイスツリーで supply の参照を確認します。regulator.N の番号は変わり得るため名前と接続で照合します。

## 設定と有効状態を記録する

regulator_get_voltage は出力が無効でも設定電圧を返す場合があります。公開されていれば status や debugfs の regulator_summary を読み、時刻、利用カウント、周辺機器の動作状態を控えます。共有レールは一つのドライバーが要求を解除しても有効な場合があります。

```bash
for rail in /sys/class/regulator/regulator.*; do
  [ -r "$rail/name" ] || continue
  printf '%s: ' "$rail"
  cat "$rail/name"
done
# debugfs
cat /sys/kernel/debug/regulator/regulator_summary
```

![設定電圧、レギュレーター出力、負荷端子を別の観測点として示した例](/assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp)

## 供給経路の両端で測る

同じ動作状態でレギュレーター出力と負荷の電源端子を測ります。設定 1.8 V、出力 1.8 V、負荷 0 V なら、間のスイッチ、ジャンパー、配線を先に調べます。起動時だけの降下はオシロスコープでトリガーして確認します。

サスペンド時と復帰時を別行にし、設定値、ドライバーの有効化要求、出力端と負荷端の電圧を記入します。復帰中だけ不具合が出る場合は、同じトリガーで波形をそろえ、先に電圧が落ちる箇所を探します。

## 技術資料と関連記事

- [Linux · Regulator Consumer Driver Interface](https://docs.kernel.org/power/regulator/consumer.html)
- [Linux · Regulator API](https://docs.kernel.org/driver-api/regulator.html)
- [完全なRockchipRK817 PMICガイド:ピン、力シーケンシング、DTSおよびデバッギング](/ja/articles/123-rockchip-rk817-pmic/)
