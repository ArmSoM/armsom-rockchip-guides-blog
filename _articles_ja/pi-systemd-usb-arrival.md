---
title: データ収集サービスの起動に USB 機器の認識が間に合わないとき
description: 起動時に自動起動が失敗し、サービスの手動再起動が成功した場合、多くの場合、最初にデバイス列挙時間を確認する価値があります。
excerpt: 起動時に自動起動が失敗し、サービスの手動再起動が成功した場合、多くの場合、最初にデバイス列挙時間を確認する価値があります。 Raspberry Pi と Sige5 のそれぞれに起動タイムラインを残し、収集サービスがシリアル ポートまたはカメラを開いたときにシステムが対応するデバイスを作成したかどうかを確認します。
translation_key: pi-systemd-usb-arrival
slug: pi-systemd-usb-arrival
lang: ja
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Raspberry Pi と Sige5 のそれぞれに起動タイムラインを残し、収集サービスがシリアル ポートまたはカメラを開いたときにシステムが対応するデバイスを作成したかどうかを確認します。

## 同じクロックを使用してイベントをシーケンスする

journalctl -b -o short-monotonic を表示し、ドライバーの識別、デバイスの外観、アプリケーションの初期化、失敗した再試行をまとめて整理します。デバイスが起動する前にサービスが終了した場合、永続的な固定遅延を追加すると、次回のスロー スタートで障害が隠蔽されます。

## 安定したデバイス ID をバインドする

USB シリアル ポートは、まず /dev/serial/by-id に安定マークがあるかどうかを確認します。 2 つの同一のデバイスを接続するときに、識別子が本当に一意であるかどうかを確認します。 ttyUSB0 を固定のビジネス ロールとして扱うことを避けるために、アプリケーションのニーズに基づいてデバイスの準備状況イベントを使用するか、バックオフでロジックを再オープンします。

## 一度抜き差ししてからお届けします

開始後、デバイスのプラグを抜き、再度差し込んで収集プログラムが切断を認識できるかどうかを確認し、再度デバイスを開き、データの書き込みを続行します。テストログには、中断期間と失われたサンプルの数も示されている必要があります。これら 2 つの項目は、「プロセスが常にオンである」というよりも、収集システムの使用要件に近いものです。

## この起動中のカーネルとサービスのシーケンスを表示します

~~~sh
journalctl -b -k -o short-monotonic
journalctl -b -u your-collector.service -o short-monotonic
~~~

your-collector.service を実際のサービス名に置き換えます。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [systemd ユニットの依存関係と起動シーケンス](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [Raspberry Pi OS ソフトウェアのドキュメント](https://www.raspberrypi.com/documentation/computers/os.html)

## 関連する記事

- [Radxa で PCIe ネットワークカードが lspci に出てもインターフェースがないとき](/ja/articles/radxa-pcie-enumerates-no-interface/)
- [NanoPi NAS の USB ドライブが外れるとシステムディスクが埋まる理由](/ja/articles/nanopi-usb-nas-missing-mount/)
