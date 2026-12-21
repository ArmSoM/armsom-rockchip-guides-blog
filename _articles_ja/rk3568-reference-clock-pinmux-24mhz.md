---
title: RK3568 のクロックツリーは 24 MHz でも端子に波形が出ないとき
description: Sige3 などの RK3568 系基板で外部クロックを調べるときは、設定周波数、端子の機能、負荷側の実波形を順に確認します。
excerpt: Sige3 などの RK3568 系基板で外部クロックを調べるときは、設定周波数、端子の機能、負荷側の実波形を順に確認します。
translation_key: rk3568-reference-clock-pinmux-24mhz
slug: rk3568-reference-clock-pinmux-24mhz
lang: ja
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568
- CLK_WIFI
- Pinmux
image: /assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp
social_image: /assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp
social_image_alt: クロック源から端子を経由して負荷まで順に確認します。
---

## 基準クロックの配線をたどる

周辺機器の入力から SoC の端子まで回路図を逆にたどり、中間部品と多重化機能を調べます。資料の RK3568 の例は PMUCRU の `CLK_WIFI` です。実際の基板で信号が配線され、他の機能と競合しないことを確認します。出力可能な端子は限られます。

## 待機時と動作時を比べる

`debugfs` の閲覧権限がある評価環境で両方の状態を保存します。`clk_summary` で親クロック、周波数、有効化カウントを確認し、`pinmux-pins` で端子の使用者を調べます。検索結果が空なら BSP の名称と端子番号を使って一覧を確認します。

```bash
cd /sys/kernel/debug || exit 1
grep -iE 'wifi|clkout|cifout' clk/clk_summary
grep -iE 'wifi|clkout|cifout' pinctrl/*/pinmux-pins
```

![クロック源から端子を経由して負荷まで順に確認します。](/assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp)

*クロック源から端子を経由して負荷まで順に確認します。*

## 周期を測定する

24 MHz の周期は約 41.67 ns です。低負荷のプローブと短い接地線でテスト点と受信側を測ります。出力側だけで信号が出るなら直列抵抗、バッファの有効化、はんだを確認します。待機中だけ消える場合は電源管理を調べます。

起動時だけ失敗する場合はリセット解除をトリガーにし、クロックが安定する時刻と間隔を周辺機器の仕様と照合します。起動後だけの測定では見落とす場合があります。

**`assigned-clock-rates` だけで連続出力できますか？**

この属性は目標周波数を設定します。有効化するドライバー、端子設定、連続動作が必要な区間も確認します。

## 技術資料と関連記事

- Rockchip · GPIO Output Clocks V1.1.0 · RK-KF-YF-174 · p. 17–18
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 ハードウェア資料](https://docs.armsom.org/armsom-sige3)
- [Rockchip GPIO 出力クロック: ピン マッピング、DTS、およびテスト手順](/ja/articles/034-rockchip-gpio-output-clocks/)
- [Linux · Common Clock Framework](https://docs.kernel.org/driver-api/clk.html)
- [Linux · pinctrl](https://www.kernel.org/doc/html/latest/driver-api/pin-control.html)
