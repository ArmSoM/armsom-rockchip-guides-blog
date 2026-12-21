---
title: Radxa ROCK 5B と 5B+ でケースを共用できるか、端子の位置から確認する
description: ボード名はプラス記号だけが異なりますが、シャーシの開口部によってデザイン全体を再利用できるかどうかが決まります。
excerpt: ボード名はプラス記号だけが異なりますが、シャーシの開口部によってデザイン全体を再利用できるかどうかが決まります。 ROCK 5B、5B+ をレビューする場合、または同じ産業用ケースを ArmSoM 端末に変換する場合は、まず PCB リビジョンを決定し、対応する機械図とインターフェイス レイアウトを取得してから、モールドを使用するかどうかを決定します。
translation_key: radxa-rock5b-plus-enclosure-reuse
slug: radxa-rock5b-plus-enclosure-reuse
lang: ja
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

ROCK 5B、5B+ をレビューする場合、または同じ産業用ケースを ArmSoM 端末に変換する場合は、まず PCB リビジョンを決定し、対応する機械図とインターフェイス レイアウトを取得してから、モールドを使用するかどうかを決定します。

## 穴位置の座標データを求める

透明な取り付け穴の中心を原点として、ネットワーク ポート、USB、ディスプレイ ポート、および PCB の端の中心を測定します。異なる図面の画角は互いに鏡像になる場合があります。図面を比較すると、最初のピンとコンポーネントの表面が同時にマークされています。穴が合っているかどうかは、プラグが完全に挿入できるかどうかによって決まります。

## 付属品を取り付けた後、音量を確認してください

SSD、ヒートシンク、ファン、アンテナテール、電源ケーブル、HDMI ケーブルの曲げ半径が含まれます。ケーブルを筐体側面から折り返す必要がある場合は、実際の経路を描きます。組み立て工程も同様に重要で、最後のネジがしっかり締められるかどうかを確認する必要があります。

## 再検討可能な判断を下す

等比率の穴テンプレートまたはケーシングの最初のバージョンを使用してテスト取り付けし、各インターフェイスの抜き差し、ロック、分解の結果を記録します。固定穴が一致していれば、ブラケットの一部のみを再利用できます。シェル全体を再利用できるかどうかは、すべての外部インターフェースと放熱条件に依存します。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Radxa ROCK 5B シリーズの説明](https://docs.radxa.com/en/rock5/rock5b/getting-started/introduction)
- [Radxa ROCK 5B シリーズ ハードウェア インターフェイス](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)

## 関連する記事

- [Raspberry Pi の 40 ピン HAT を ArmSoM に載せる前に測る 4 か所](/ja/articles/pi-hat-standoff-pin-clearance/)
- [Orange Pi 対応のヒートシンクがケース内で SSD と干渉する理由](/ja/articles/orange-pi-heatsink-case-clearance/)
