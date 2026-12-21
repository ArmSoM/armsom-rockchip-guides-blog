---
title: RK3572 の A1 はどの角か。PCB フットプリントの向きを検図する
description: データシート V1.0 のマーキング図、上面図、底面図、側面図を使った出図前の確認手順。
excerpt: データシート V1.0 のマーキング図、上面図、底面図、側面図を使った出図前の確認手順。
translation_key: rk3572-ball-a1-footprint-orientation
slug: rk3572-ball-a1-footprint-orientation
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: production
products: []
tags:
- RK3572
- BGA
- PCB
image: /assets/rk3572-datasheet/marking-top.webp
social_image: /assets/rk3572-datasheet/marking-top.webp
social_image_alt: メーカー図面に記載された RK3572 のマーキングとパッケージ上面図
---

マーキング図で最初の端子を示す印は左下にありますが、パッケージ上面図では A1 は左上です。紙面上の回転が違うため、実装指示に角の名前だけを書くと読み違いが起きます。

## 図ごとに見る方向を確認する

図 2-1 は表面のマーキング、図 2-2 は上面、図 2-3 ははんだボールを手前にした底面です。図 2-4 の側面図にある A1 は機械寸法を示す記号です。

![メーカー図面に記載された RK3572 のマーキングとパッケージ上面図](/assets/rk3572-datasheet/marking-top.webp)

## CAD 上で 3 点を照合する

基板を上から見た図に A1 を記入します。端子表から、A1 と合わせて非対称の三角形になる信号を二つ選び、座標、パッド番号、回路図のネット名を突き合わせます。1 点だけの一致では反転を見逃します。

図番号は V1.0 に対応します。V1.1 以降でライブラリーを作った場合は、採用リビジョンの図、端子表、変更履歴を使って同じ 3 点照合を行います。

![RK3572 のボール面からの図と側面の機械寸法](/assets/rk3572-datasheet/package-bottom-side.webp)

## 実装担当者に渡す資料

1 番端子を明示した部品面の実装図と搭載座標ファイルを用意し、基板外形に対する回転角の基準を記載します。初品承認前に部品写真とも照合します。

## 技術資料と関連記事

- [Rockchip RK3572 Datasheet V1.0 (PDF) · Figures 2-1–2-4](https://blog.armsom.org/assets/rk3572-datasheet/RK3572-Datasheet-V1.0.pdf)
- [RK3572データシートV1.1:仕様、インターフェイス、およびリビジョンの変更](/ja/articles/rk3572-datasheet-v10/)
