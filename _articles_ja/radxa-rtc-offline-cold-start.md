---
title: オフラインの Radxa で起動後の日付が違うとき、RTC と NTP を切り分ける
description: デバイスがインターネットに接続されてから数秒後には時刻が正確になりますが、ネットワークなしでコールド スタートすると古い日付に戻ります。
excerpt: デバイスがインターネットに接続されてから数秒後には時刻が正確になりますが、ネットワークなしでコールド スタートすると古い日付に戻ります。電源を切るタイミングや起動時の時刻読み取りに問題がある可能性があります。 ROCK シリーズまたは ArmSoM 産業用ターゲットを検討する場合、ハードウェア クロッキング、システム クロッキング、およびネットワーク タイミングを個別に評価する必要があります。
translation_key: radxa-rtc-offline-cold-start
slug: radxa-rtc-offline-cold-start
lang: ja
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Forge1
tags:
- Radxa
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

電源を切るタイミングや起動時の時刻読み取りに問題がある可能性があります。 ROCK シリーズまたは ArmSoM 産業用ターゲットを検討する場合、ハードウェア クロッキング、システム クロッキング、およびネットワーク タイミングを個別に評価する必要があります。

## 4 つの観察を行う

インターネットに接続されているときにシステム時間と利用可能な RTC を記録します。正常なシャットダウンを実行し、外部電源を切断します。既知の期間保持します。インターネットをオフにして再度電源をオンにし、インターネットに接続する前に時間を読み取ります。ハードウェア クロックは動作しているがシステム時刻が間違っている場合、重要なのは起動時に同期することです。ハードウェアクロックも停止しています。電源設計を再度確認してください。

## タイムゾーンとバッテリー設計を確認してください

固定された 8 時間の差と完全な時間の巻き戻しは 2 つの現象です。システムのタイム ゾーン、RTC が UTC を使用するか現地時間を使用するか、およびオンボード バッテリー インターフェイスで許可されているバッテリーの種類、電圧、極性を確認してください。充電回路を備えたインターフェイスの場合は、メーカーが指定したアクセサリを使用する必要があります。

## ビジネス上の影響を伴う指標を設定する

温度レコーダは、切断後のデータのソートを考慮し、TLS クライアントも証明書検証クロックを考慮します。受け入れ条件は、「数時間の停電後、ネットワーク接続前の最初のレコードのエラーがプロジェクトの制限値未満である」と記述し、制限の原因を示すことができます。

## systemd を使用してデバイスのステータスを読み取り、RTC を提供する

~~~sh
timedatectl status
ls /sys/class/rtc/
cat /sys/class/rtc/rtc0/name
~~~

## ボードの技術資料

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-forge1) · [Forge1 · 製品ページ](https://www.armsom.org/product-page/forge1)
- [Radxa ROCK 5B シリーズ ハードウェア インターフェイス](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [systemd 時刻設定・同期ツール](https://www.freedesktop.org/software/systemd/man/latest/timedatectl.html)

## 関連する記事

- [Raspberry Pi から移行した画面なしの ArmSoM を初回起動時に見つける](/ja/articles/pi-headless-first-boot-address/)
- [NanoPi サーバーの安全なシャットダウンに必要な UPS 稼働時間を見積もる](/ja/articles/nanopi-ups-safe-shutdown-budget/)
