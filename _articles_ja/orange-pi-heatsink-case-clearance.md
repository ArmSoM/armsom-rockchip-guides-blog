---
title: Orange Pi 対応のヒートシンクがケース内で SSD と干渉する理由
description: 開発ボード、ヒートシンク、SSD にはそれぞれ独自の寸法図があります。
excerpt: 開発ボード、ヒートシンク、SSD にはそれぞれ独自の寸法図があります。 3 つを同じケースに取り付ける場合は、積み重ねの高さ、留め具、エアダクトも確認する必要があります。 Orange Pi または Sige7S のケースを設計する場合は、正確なボード番号とコンポーネントのバージョンを選択し、断面図で最高点を確認してください。
translation_key: orange-pi-heatsink-case-clearance
slug: orange-pi-heatsink-case-clearance
lang: ja
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7S
tags:
- Orange Pi
- Sige7S
- RK3588S
image: /assets/rk3588s/sige7s.webp
---

3 つを同じケースに取り付ける場合は、積み重ねの高さ、留め具、エアダクトも確認する必要があります。 Orange Pi または Sige7S のケースを設計する場合は、正確なボード番号とコンポーネントのバージョンを選択し、断面図で最高点を確認してください。

## 同じ基準点から高さを測定します

PCB の上面に基づいて、チップの厚さ、圧縮後のサーマル パッド、ヒート シンクの高さ、M.2 デバイス、および固定カラムを記録します。両面 SSD の背面コンポーネント、ケーブルの曲がり、アンテナ コネクタも写真に含まれている必要があります。ネジを締めた後、各所にまだ隙間があることを確認してください。

## 実際の接触を確認する

付属品の説明書に従って組み立てた後、サーマルパッドと基板表面の接触状態に異常な曲がりがないか確認してください。厚いサーマルパッドで強く押すだけでは、ボードにストレスがかかる可能性があります。ファン付きのシャーシでは、吸気経路と排気経路があるかどうかも確認する必要があります。ファンが回れば熱気が排出できるわけではありません。

## 最終アセンブリとして再テスト

カバーを閉じ、最後のケーブルを差し込み、温度が安定するまで実負荷を実行し、周囲温度と周波数の変化を記録します。渡されたヒートシンク、SSD、およびシャーシの組み合わせを同じマテリアル バージョンにバインドします。

## ボードの技術資料

![ArmSoM Sige7S](/assets/rk3588s/sige7s.webp)

- [ArmSoM Sige7S · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7s) · [Sige7S · 製品ページ](https://www.armsom.org/sige7s)
- [Orange Pi 5 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [Linux カーネル温度制御インターフェイス](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)

## 関連する記事

- [Raspberry Pi の 40 ピン HAT を ArmSoM に載せる前に測る 4 か所](/ja/articles/pi-hat-standoff-pin-clearance/)
- [Radxa ROCK 5 のローカル DB で SSD の速度低下と SoC のクロック制限を切り分ける](/ja/articles/radxa-rock5-nvme-thermal-placement/)
