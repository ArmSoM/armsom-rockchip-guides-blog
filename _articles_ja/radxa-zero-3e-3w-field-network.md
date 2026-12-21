---
title: Radxa ZERO 3E と 3W：データロガーの接続は有線か無線か
description: Radxa ZERO 3E と ZERO 3W では、接続方法が異なる場所にあります。
excerpt: Radxa ZERO 3E と ZERO 3W では、接続方法が異なる場所にあります。キャビネットに固定する小型の基板を選択する場合、または ArmSoM 産業用端末の作成を準備する場合は、まず現場で敷設できるケーブルとメンテナンス チャネルを描画し、次に基板がどの程度小さいかを検討します。
translation_key: radxa-zero-3e-3w-field-network
slug: radxa-zero-3e-3w-field-network
lang: ja
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Forge1
tags:
- Radxa
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

キャビネットに固定する小型の基板を選択する場合、または ArmSoM 産業用端末の作成を準備する場合は、まず現場で敷設できるケーブルとメンテナンス チャネルを描画し、次に基板がどの程度小さいかを検討します。

## オンサイト障害からネットワークを逆転させる

キャビネット内の金属バリア、アクセス ポイントの交換、および単一の外部ネットワーク コンセントは、ワイヤレスの展開に影響を与えます。有線導入の場合は、スイッチの位置、ポート、ケーブルの長さを考慮する必要があります。設置場所が長期間固定されている場合、配線コストを一度に見積もることができます。機器を頻繁に移動する場合は、再接続と補助送信が主なコストとなります。

## ネットワーク切断の設計

デバイスに実際の頻度に従って収集させ、アップリンク接続を切断して 10 分後に復元し、最初のパケット回復時間、キャッシュ増加および履歴データ シーケンスをチェックします。ローカル収集が中断されたかどうか、およびクラウド内に欠落しているセグメントがあるかどうかを個別に記録します。 ping を実行するだけでは、重複レコードやアプリケーションの再接続は検出されません。

## 製品の境界を明確にする

要件にキャビネット内フィールドバスも含まれる場合、電気インターフェース、絶縁、端子台は個別に評価する必要があります。ネットワーク、収集インターフェイス、メンテナンス方法を 3 つの列に書くと、同じ小型端末が異なる種類のボードを使用する理由が説明できます。

## ボードの技術資料

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-forge1) · [Forge1 · 製品ページ](https://www.armsom.org/product-page/forge1)
- [Radxa ZERO 3 シリーズ ハードウェア インターフェイス](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Linux Wireless の iw 使用法ドキュメント](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## 関連する記事

- [移動中の Radxa ZERO 3W データロガーで Wi-Fi 切り替え時の通信断を測る](/ja/articles/radxa-zero3w-wifi-roam-loss-window/)
- [現場データ収集用に NanoPi ゲートウェイと ArmSoM ボードを選び分ける](/ja/articles/nanopi-router-or-sbc-acceptance/)
