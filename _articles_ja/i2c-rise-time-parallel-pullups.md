---
title: I²C が 100 kHz では通り 400 kHz で NACK になるときのプルアップ計算
description: バス容量と最も弱い端子のシンク電流から抵抗範囲を決め、受信端の波形で確認します。
excerpt: バス容量と最も弱い端子のシンク電流から抵抗範囲を決め、受信端の波形で確認します。
translation_key: i2c-rise-time-parallel-pullups
slug: i2c-rise-time-parallel-pullups
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- I2C
- Fast-mode
- pull-up
image: /assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp
social_image: /assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp
social_image_alt: 200 pF の例におけるプルアップ抵抗の範囲と 4.7 kΩ 2 本の並列値
---

## 抵抗の上下限を求める

3.3 V、200 pF の Fast-mode で、電源電圧の 30% から 70% までの立ち上がり上限を 300 ns とします。RC モデルによる抵抗上限は約 1.77 kΩ です。最も弱い端子が 3 mA で VOL 0.4 V 以下を保証する条件なら、下限は約 0.97 kΩ です。実設計では各デバイスの定格に置き換えます。

## 拡張基板側も合算する

同じ電源につながる 4.7 kΩ が 2 本あれば合成抵抗は約 2.35 kΩ です。この例では約 398 ns となり上限を超えます。基板追加で寄生容量とプルアップの両方が増える場合があります。

```text
Rmin = (3.3 V − 0.4 V) / 3 mA ≈ 0.97 kΩ
Rmax = 300 ns / (0.8473 × 200 pF) ≈ 1.77 kΩ
4.7 kΩ ∥ 4.7 kΩ = 2.35 kΩ
tr ≈ 0.8473 × 2350 Ω × 200 pF ≈ 398 ns
```

![200 pF の例におけるプルアップ抵抗の範囲と 4.7 kΩ 2 本の並列値](/assets/engineering-notes-c-20261208/i2c-rise-time-parallel-pullups-en.webp)

## 受信端で確かめる

遠端で SDA と SCL の 30%～70% の時間をそれぞれ測り、弱い側の出力が Low を駆動したときの VOL も確認します。プローブ容量、配線、接続モジュールを記録します。規格内でも NACK が出るならアドレス、電源、通信手順を調べます。

同じ 2.35 kΩ でも、負荷が 100 pF なら計算値は約 199 ns です。配線を変えたときの実測値が 200 ns と 400 ns に近ければ、抵抗を変更する前にケーブルと拡張基板が加えた容量を調べます。

## 技術資料と関連記事

- [Texas Instruments · I²C Bus Pullup Resistor Calculation](https://www.ti.com/lit/an/slva689a/slva689a.pdf)
- [Rockchip I2C: コントローラーのフロー、タイミング、DTS および NACK/タイムアウトのデバッグ](/ja/articles/071-rockchip-i2c/)
