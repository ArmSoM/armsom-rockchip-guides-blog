---
title: 移動中の Radxa ZERO 3W データロガーで Wi-Fi 切り替え時の通信断を測る
description: 2 つのアクセス ポイントに同じネットワーク名を使用しても、モバイル デバイスが 2 つの部屋の間で何の意味もなく切り替わることは保証されません。
excerpt: 2 つのアクセス ポイントに同じネットワーク名を使用しても、モバイル デバイスが 2 つの部屋の間で何の意味もなく切り替わることは保証されません。無線モジュールを装備した ZERO 3W または ArmSoM コレクタの場合、アプリケーション層は、利用可能なデータがどれくらいの期間存在しないのか、またデータが回復後に再度アップロードされるかどうかを考慮します。
translation_key: radxa-zero3w-wifi-roam-loss-window
slug: radxa-zero3w-wifi-roam-loss-window
lang: ja
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

無線モジュールを装備した ZERO 3W または ArmSoM コレクタの場合、アプリケーション層は、利用可能なデータがどれくらいの期間存在しないのか、またデータが回復後に再度アップロードされるかどうかを考慮します。

## まず、スイッチングが発生する場所を特定します

固定ルートに沿って移動し、クライアント接続のアクセス ポイント ID、信号変化、取得アドレス、アプリケーション再接続時間を記録します。ワイヤレス リンクが復元され、サービスがまだ長時間待機している場合は、アクセス ポイントの電力をすぐに増やすのではなく、アプリケーション バックオフ、DNS、およびセッションの回復を引き続き確認してください。

## 比較可能なサンプルを設計する

同じ端末の姿勢、歩行速度、アクセス ポイントの構成、データ周波数を使用して、各方向に数回歩きます。最長の停止、典型的な停止、データ ギャップを比較します。 ping の成功率だけを見ると、短期間に集中したパケット損失が平均化されるため、実際のサービス中断を表すことはできません。

## 結果をキャッシュ サイズに変更します

たとえば、1 秒あたり 10 レコードが収集される場合、15 秒の中断をカバーする必要があり、少なくとも 150 レコードと再試行マージンを予約する必要があります。容量例です。最終的な構成は、現場で測定した最長の電流遮断と許容範囲に基づいて決定する必要があります。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Radxa ZERO 3 シリーズ ハードウェア インターフェイス](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Linux Wireless の iw 使用法ドキュメント](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## 関連する記事

- [金属ケースに入れると Orange Pi 5B の Wi-Fi が切れるときのアンテナ検証](/ja/articles/orange-pi-5b-wifi-cabinet-antenna/)
- [Radxa ZERO 3E と 3W：データロガーの接続は有線か無線か](/ja/articles/radxa-zero-3e-3w-field-network/)
