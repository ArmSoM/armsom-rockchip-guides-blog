---
title: 高出力 USB-C 充電器でも Orange Pi が電力不足になる理由
description: 充電器の公称最大ワット数は、基板端子が取得できる電圧および電流と等しくありません。
excerpt: 充電器の公称最大ワット数は、基板端子が取得できる電圧および電流と等しくありません。 Orange Pi または Sige7 用の産業用端末電源を構成する場合は、正確なモデルの入力要件、ケーブル機能、電源ネゴシエーションの有無を確認し、周辺機器の起動負荷を考慮する必要があります。
translation_key: orange-pi-type-c-power-budget
slug: orange-pi-type-c-power-budget
lang: ja
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Orange Pi または Sige7 用の産業用端末電源を構成する場合は、正確なモデルの入力要件、ケーブル機能、電源ネゴシエーションの有無を確認し、周辺機器の起動負荷を考慮する必要があります。

## 電圧レベルによるチェック

まず、対応するバージョンのマニュアルとボードの電源銘板を読み、ボードが必要とする電圧範囲で電源が十分な電流を供給しているかどうかを確認します。 65 W とラベル付けされた電源装置は、より高い電圧範囲で最大電力を発揮する傾向があります。設計上の正当な理由がない限り、固定入力に高い電圧を印加しないでください。

## ワイヤーも実験条件として使用

同じ電源にそれぞれ短い配線と最終配線が装備されており、ディスプレイ、ストレージ、無線が同時に動作しているときの基板端の電源性能が記録されます。測定にはインターフェイス要件を満たす機器またはメーカーのテスト ポイントを使用し、密集したコネクタを電気でプローブすることは避けてください。電源の無負荷出力のみを測定することの意味は限られています。

## 受諾を材料リストに追加します

組み合わせの電源型式、出力ギア、ライン長、周辺構成を記録します。充電器を現場で交換できる場合は、異なる店舗で同じハードウェアが誤って再起動する可能性を減らすために、最小入力要件と指定されたケーブルも設置シートに含める必要があります。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Orange Pi 5 Plus 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Linux カーネル USB Type-C インターフェイス](https://docs.kernel.org/driver-api/usb/typec.html)

## 関連する記事

- [USB ドライブ接続時に再起動する Raspberry Pi 5 の電源とケースを切り分ける](/ja/articles/pi5-usb-ssd-power-transients/)
- [Radxa ROCK 5B の PoE 給電でスイッチ・受電モジュール・負荷を合わせる](/ja/articles/radxa-rock5b-poe-supply-chain/)
