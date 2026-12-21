---
title: Radxa rsetup で有効にしたハードウェア設定を ArmSoM で再現する
description: rsetup は、Radxa OS の構成エントリを提供します。
excerpt: rsetup は、Radxa OS の構成エントリを提供します。 「3番目の事項を確認してください」という引継ぎシートは、システムや基板を変更すると使いにくい。オプションによって実際に有効になっているコントローラー、ピン、デバイス、およびドライバーを記録し、ターゲット ボードでサポートされている構成方法にマッピングする必要があります。
translation_key: radxa-rsetup-overlay-equivalent
slug: radxa-rsetup-overlay-equivalent
lang: ja
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

「3番目の事項を確認してください」という引継ぎシートは、システムや基板を変更すると使いにくい。オプションによって実際に有効になっているコントローラー、ピン、デバイス、およびドライバーを記録し、ターゲット ボードでサポートされている構成方法にマッピングする必要があります。

## まず変更前後の状態を保存します

オペレーティング システムのバージョン、ボード タイプ、有効なオーバーレイ、および再起動後に表示されるデバイスに注目してください。 SPI ペリフェラルを例に挙げると、バス、チップ セレクト、電源、ロジック レベル、および割り込みが記録されます。メニューのアップグレード後も構成の目的を理解できるように、実際の機能をメニューのコピーから分離します。

## ターゲットボード上でビジネスアクションを再現します

Sige5 に対応するピン多重化およびミラー起動設定をクエリし、必要なデバイスのみを有効にします。まずドライバー バインディングとデバイス ノードの存在を証明し、次に読み取り専用モデル レジスタの読み取りなど、元のペリフェラルの明示的な機能をテストします。ノードが表示されても、ペリフェラルが応答したことを意味するわけではありません。

## 停電後も有効であることを確認する

正常にシャットダウンし、停電後に起動し、機器と業務の動作を再確認します。現在の設定を保存し、メソッドを元に戻します。これにより、将来的には実際の機能を再テストするだけで済み、すべてのプラットフォームで同じ構成メニューを提供する必要がなくなります。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [rsetup Radxa OS マニュアル](https://docs.radxa.com/en/rock5/rock5b/radxa-os/rsetup)
- [RK3576およびRK3588のGPIO I2CおよびSPIのための装置木の上敷](https://blog.armsom.org/ja/articles/004-device-tree-overlays-gpio-i2c-spi/)

## 関連する記事

- [Raspberry Pi の config.txt にある dtoverlay を Rockchip Linux に移す](/ja/articles/pi-config-txt-to-rockchip-overlays/)
- [Radxa の 40 ピンヘッダーで SPI と UART を同時に使うと競合する理由](/ja/articles/radxa-header-pinmux-spi-uart-conflict/)
