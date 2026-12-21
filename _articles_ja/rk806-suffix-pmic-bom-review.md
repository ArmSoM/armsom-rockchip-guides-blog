---
title: RK806 の末尾は省ける？ RK3576 と RK3588 の電源部品表を点検する
description: 発注欄に RK806 とだけ書くと代替品の判断ができません。SoC の正式型番、電源 IC の末尾、数量、併用する外部レギュレータを一緒に記録します。
excerpt: 発注欄に RK806 とだけ書くと代替品の判断ができません。SoC の正式型番、電源 IC の末尾、数量、併用する外部レギュレータを一緒に記録します。
translation_key: rk806-suffix-pmic-bom-review
slug: rk806-suffix-pmic-bom-review
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: power
products:
- CM5
- Sige7
tags:
- RK806
- PMIC
- RK3576
- RK3588
image: /assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp
social_image: /assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp
social_image_alt: 各行は独立した構成例です。代替の可否は別途確認します。
---

## 版と型番を照合する

表紙は V1.14、対応表は V4.26 です。RK3576/J/S の行には RK806S-5、RK3576M には RK806M-5 が載っています。RK3572 にも RK806S-5 が登場しますが、周辺回路は個別に確認します。

## 同じ行を横に読む

RK3588 の一例は RK806-2 を 2 個使います。別の RK3588/J/S の行では RK806-1 と外部 RK860 を組み合わせています。数量だけを 1 個にすると外部へ移した電源系統を追えません。

![各行は独立した構成例です。代替の可否は別途確認します。](/assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp)

*各行は独立した構成例です。代替の可否は別途確認します。*

## 代替の根拠を残す

系統ごとに出力、電圧、ピーク電流、起動順、ソフト側ノードを記録します。パッケージ、OTP 初期値、起動ドライバを調べます。コールドブートと復帰を試し、負荷時の電圧と温度を記録します。

たとえば購買表が U12 と U13 をまとめている場合、各部品の電源ネットを分けて書き、代替案の出力端子まで追います。対応しない系統があれば確認はまだ終わっていません。

**CM5 のキャリアにも同じ構成が必要？**

モジュールの境界を描き、入力電源と周辺負荷を確認します。内部の電源回路はモジュールの版によって決まります。

## 技術資料と関連記事

- Rockchip SOC & PMIC Matching Solution V1.14 · V4.26 · p. 2–3
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 ハードウェア資料](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 ハードウェア資料](https://docs.armsom.org/armsom-sige7)
- [RK3576およびRK806S-5: PMICの選択、制御ピンおよびフィードバック](/ja/articles/rk3576-rk806s5-pmic-design/)
