---
title: Orange Pi 5B の USB 周辺機器が Sige7S で同時に使えるか確かめる
description: どちらのボードも RK3588S を使用しますが、ケースの外側の USB 接続はそれぞれのボードレベルの設計によって決まります。
excerpt: どちらのボードも RK3588S を使用しますが、ケースの外側の USB 接続はそれぞれのボードレベルの設計によって決まります。スキャナ、カメラ、USB ディスクはそれぞれ独立して使用できますが、3 つすべてが同時に動作することは期待されていません。ボードを交換する前に、実際のポートとアップリンク トポロジを描画する必要があります。
translation_key: orange-pi-5b-to-sige7s-usb-layout
slug: orange-pi-5b-to-sige7s-usb-layout
lang: ja
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7S
tags:
- Orange Pi
- Sige7S
- RK3588S
image: /assets/rk3588s/sige7s.webp
---

スキャナ、カメラ、USB ディスクはそれぞれ独立して使用できますが、3 つすべてが同時に動作することは期待されていません。ボードを交換する前に、実際のポートとアップリンク トポロジを描画する必要があります。

## 周辺機器を事業別にグループ化する

まず、各ペリフェラルの電源、ピーク帯域幅、遅延要件に注目してください。 2 つのボードで lsusb -t を使用して、デバイスが接続されているコントローラーまたはハブとネゴシエーション レートを記録します。シェルの色とコネクタの形状は、列挙結果の代わりにはなりません。

## 製造業務が重なり合う瞬間

カメラを収集し続け、USB ディスクにテスト ファイルを書き込み、同時にスキャナーを継続的に読み取ります。カメラのフレームドロップ、入力偽陰性、USB リセット、ファイル検証を記録します。個別のテストは合格したが、同時テストが異常である場合は、ポートを変更するか、独立して電源供給される周辺機器を使用して比較してください。

## 配送ポート割り当てマップ

通過する組み合わせの絵を描き、「カメラがネットワーク ポートに近い側にある」などの物理的な位置を調整します。ハブまたはシャーシのフロント延長ケーブルを交換した後、再確認してください。ボード名をそのまま使用して、以前のバージョンのポート配置を継続することはできません。

## USB トポロジをリストし、ビジネス周辺機器を挿入します

~~~sh
lsusb -t
journalctl -k -b
~~~

## ボードの技術資料

![ArmSoM Sige7S](/assets/rk3588s/sige7s.webp)

- [ArmSoM Sige7S · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7s) · [Sige7S · 製品ページ](https://www.armsom.org/sige7s)
- [Orange Pi 5B 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Linux カーネル USB ドキュメント](https://docs.kernel.org/driver-api/usb/index.html)
- [Orange Pi 5 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## 関連する記事

- [USB ドライブ接続時に再起動する Raspberry Pi 5 の電源とケースを切り分ける](/ja/articles/pi5-usb-ssd-power-transients/)
- [金属ケースに入れると Orange Pi 5B の Wi-Fi が切れるときのアンテナ検証](/ja/articles/orange-pi-5b-wifi-cabinet-antenna/)
