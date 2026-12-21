---
title: Raspberry Pi の I²C 温度センサーが Sige5 で応答しても温度を読めないとき
description: バス上で応答があり、運転手が拘束されており、正しい温度を読み取ることができ、これらは 3 つの独立した結論です。
excerpt: バス上で応答があり、運転手が拘束されており、正しい温度を読み取ることができ、これらは 3 つの独立した結論です。 Raspberry Pi プローブを移行する場合、正確なセンサー モデル、アドレス ジャンパー、ドライバー名を新しいボードに取り込むことで、16 進アドレスのみに基づいて障害を推測する時間を短縮できます。
translation_key: pi-i2c-sensor-address-occupied
slug: pi-i2c-sensor-address-occupied
lang: ja
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Raspberry Pi プローブを移行する場合、正確なセンサー モデル、アドレス ジャンパー、ドライバー名を新しいボードに取り込むことで、16 進アドレスのみに基づいて障害を推測する時間を短縮できます。

## まず、誰がデバイスを使用しているかを特定します

システムで公開されているアダプターをi2cdetect -lで確認し、実際の配線は基板マニュアルで確認してください。アドレスがカーネル ドライバーによって占有されている可能性があります。この場合、まずドライバーが提供する hwmon または IIO インターフェイスを確認してください。ステータスに敏感なデバイスまたは敏感なデバイスの場合、ランダムなスキャンを避けるために、データシートに指定されているレジスタを読み取る必要があります。

## 読み方から単位まで

たとえば、上位層アプリケーションが 25000 を 25000°C として表示する場合、問題は摂氏ミリ度の変換にある可能性があります。まず対応する属性の単位を確認し、元の値、変換結果、基準温度を並べて保存します。正しいアドレスは、デバイスの ID と範囲の検証に代わることはできません。

## 修復が有効かどうかを判断します

周囲温度と温度と温度の2つの状態でサンプリングし、数値の変化方向と更新周期を確認します。停電後に再度読み取って再起動し、デバイス ツリーの宣言、アドレス設定、およびアプリケーションのアクセス許可がすべてシステムで復元できることを確認します。

## アダプターと登録済みデバイスを表示する

~~~sh
i2cdetect -l
ls /sys/bus/i2c/devices/
~~~

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Raspberry Pi ハードウェアとシステム構成](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [Linux カーネル I²C ユーザー空間インターフェイス](https://docs.kernel.org/i2c/dev-interface.html)

## 関連する記事

- [Raspberry Pi の SPI 液晶を Rockchip に移すと spidev があっても映らない理由](/ja/articles/pi-spi-lcd-driver-binding/)
- [Radxa rsetup で有効にしたハードウェア設定を ArmSoM で再現する](/ja/articles/radxa-rsetup-overlay-equivalent/)
