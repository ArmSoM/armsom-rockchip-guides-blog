---
title: Radxa の USB-C モニターに信号がないとき映像・給電・タッチを順に調べる
description: USB-C ケーブルは複数の機能を同時に搭載することも、そのうちのいくつかのみをサポートすることもできます。
excerpt: USB-C ケーブルは複数の機能を同時に搭載することも、そのうちのいくつかのみをサポートすることもできます。 ROCK シリーズまたは ArmSoM 用のポータブル スクリーンを選択する場合は、ボード上のポートがビデオを出力できるかどうか、スクリーンが対応するモードを受け入れることができるかどうか、および両側の電源がどのように供給されているかを確認する必要があります。ジョイントの外観のみに基づいて結論を導くことはできません。
translation_key: radxa-usbc-monitor-no-signal
slug: radxa-usbc-monitor-no-signal
lang: ja
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

ROCK シリーズまたは ArmSoM 用のポータブル スクリーンを選択する場合は、ボード上のポートがビデオを出力できるかどうか、スクリーンが対応するモードを受け入れることができるかどうか、および両側の電源がどのように供給されているかを確認する必要があります。ジョイントの外観のみに基づいて結論を導くことはできません。

## まず方向表を作成します

ビデオソースと受信側、電源供給側と受電側、USB ホストとペリフェラルを項目ごとに入力します。画面がバックアップ入力として HDMI をサポートしている場合は、USB-C ビデオを試す前にディスプレイ機能を個別に検証できます。タッチ機能のある画面には、利用可能なデータ リターン パスも必要です。

## 既知のケーブルを使用して制御実験を行う

ケーブルが機能とターゲット解像度を明示的にサポートしていることを確認してください。画面のバックライトは電力が供給されていることを意味するだけです。 USB タッチ イベントの存在は、ビデオ チャネルが確立されたことを証明するものではありません。ボード端子がディスプレイコネクタを認識し、モードリストを取得し、テストパターンが正常に表示されたかどうかを記録します。

## 完全なパッケージを納品する

使用するボードポート、画面モデル、ケーブル、外部電源、検証タイミングを製品構成表に記載します。交換用アクセサリの購入によってマシン全体の電源状態が変化することを避けるために、モニターの USB ハブの負荷を増やした後、再度テストしてください。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Radxa ROCK 5B シリーズ ハードウェア インターフェイス](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Linux カーネル USB Type-C インターフェイス](https://docs.kernel.org/driver-api/usb/typec.html)

## 関連する記事

- [Raspberry Pi タッチ端末の画面選び：DSI と HDMI＋USB タッチの違い](/ja/articles/pi-dsi-hdmi-field-panel-choice/)
- [Orange Pi のサイネージでテレビ交換後に文字がぼやけたら EDID と出力モードを確認する](/ja/articles/orange-pi-signage-edid-fallback/)
