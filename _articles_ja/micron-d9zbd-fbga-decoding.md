---
title: D9ZBD はどのメモリーか。Micron の刻印と RK3566 の電源条件を照合する
description: FBGA 刻印から発注型番を特定し、1 パッケージの容量と Rockchip DDR 対応表の注記 11 を確認します。
excerpt: FBGA 刻印から発注型番を特定し、1 パッケージの容量と Rockchip DDR 対応表の注記 11 を確認します。
translation_key: micron-d9zbd-fbga-decoding
slug: micron-d9zbd-fbga-decoding
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: production
products: []
tags:
- Micron
- D9ZBD
- DDR
- RK3566
image: /assets/engineering-notes-20261208/micron-d9zbd-fbga-decoding.webp
social_image: /assets/engineering-notes-20261208/micron-d9zbd-fbga-decoding-share.webp
social_image_alt: D9ZBD の刻印、発注型番、RK3566 の評価条件の対応
---

基板のメモリーに見えるのは D9ZBD の 5 文字でも、購入記録には長い発注型番が載っています。まず刻印を撮影し、刻印、発注型番、対象 SoC での評価を分けて記録します。刻印だけでは基板全体のメモリー容量は決まりません。

## パッケージを特定する

Micron の FBGA デコーダーに D9ZBD を入力し、Rockchip DDR AVL の MT53E512M32D4NQ-053 RS WT:F と照合します。記載は 200 ボール、構成は 512M×32 です。16 Gbit を 8 で割ると 1 個当たり約 2 GiB です。基板全体の容量には実装個数とアドレス空間への接続も確認します。

![D9ZBD の刻印、発注型番、RK3566 の評価条件の対応](/assets/engineering-notes-20261208/micron-d9zbd-fbga-decoding.webp)

## RK3566 欄の評価を読む

部品のタイプは LPDDR4/LPDDR4X ですが、RK3566 欄は T/A [11] です。注記 11 では評価対象を VDDQ 1.1 V の LPDDR4 モードに限定しており、0.6 V の LPDDR4X モードの安定動作は保証されません。他の SoC 欄が空白なら、この評価を転用できません。

例として、BOM は 4 GiB なのに写真に D9ZBD が一つしか写っていないとします。誤実装と判断する前に基板裏面、実装位置、回路図を確認します。部品単体の容量、実装容量、Linux が利用できる容量はそれぞれ異なります。

## 部品変更の根拠を残す

刻印写真、発注型番、該当する SoC 欄、注記をまとめ、基板リビジョンに対応する回路図と BOM を添えます。末尾の記号が欠けていたり、図面の VDDQ と異なったりする場合は、採用前にメーカー資料を確認します。刻印の情報だけで実装済み基板の電源電圧を変更しないでください。

## 技術資料と関連記事

- [Micron · FBGA Parts Decoder](https://www.micron.com/sales-support/design-tools/fbga-parts-decoder)
- [Rockchip DDR 認定ベンダー リスト: 完全な互換性マトリックス](/ja/articles/025-rockchip-ddr-avl/)
