---
title: FriendlyWrt の LAN から NAS 名が外部 IP に解決されるときの DNS 確認
description: オフィスが NAS にアクセスする場合、社内のクライアントはイントラネット アドレスを取得することが期待されますが、外部のクライアントは引き続き公共の入り口を使用します。
excerpt: オフィスが NAS にアクセスする場合、社内のクライアントはイントラネット アドレスを取得することが期待されますが、外部のクライアントは引き続き公共の入り口を使用します。 NanoPi または ArmSoM ゲートウェイのトラブルシューティングを行う場合は、まずクライアントがクエリを送信している相手を確認し、次にそのリゾルバーによって提供されたレコードを確認します。ブラウザのキャッシュまたは暗号化された DNS により、実際のパスが変更される場合があります。
translation_key: friendlywrt-local-dns-split-horizon
slug: friendlywrt-local-dns-split-horizon
lang: ja
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

NanoPi または ArmSoM ゲートウェイのトラブルシューティングを行う場合は、まずクライアントがクエリを送信している相手を確認し、次にそのリゾルバーによって提供されたレコードを確認します。ブラウザのキャッシュまたは暗号化された DNS により、実際のパスが変更される場合があります。

## 2 人のパーサーにそれぞれ質問します

同じ完全なドメイン名を使用して、テスト クライアントは内部ネットワーク DNS と予期される外部リゾルバーに明示的にクエリを実行し、A、AAAA、および TTL を記録します。 A が内部ネットワークを指しているにもかかわらず、ブラウザが依然として外部に移動している場合は、AAAA、ブラウザの DNS 設定、およびキャッシュを確認してください。ルーティング パスについては、アドレスが選択された後にのみ説明されます。

## 証明書とサービス名を確認してください

サービスがイントラネット アドレスで実行されている場合でも、クライアントはアクセスされているドメイン名に基づいて TLS を検証します。統合されたホスト名を保持し、適切な証明書を構成して、検証をオフにして展開の問題のマスキングを回避します。プライベート ドメインを使用している場合は、内部信頼構成と公開範囲を記録します。

## リモートとオンサイトにそれぞれ 1 つのテストを残す

内部ネットワークと外部制御された接続のそれぞれから同じサービスにアクセスし、解析結果、接続先アドレス、サービス応答を記録します。 DNS は正しいのに接続が失敗する場合は、ファイアウォール、リスニング アドレス、およびストレージ サービスのステータスを確認してください。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [OpenWrt DHCP および DNS 構成](https://openwrt.org/docs/guide-user/base-system/dhcp)
- [Samba 設定マニュアル](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [OpenWrt のデフォルト DHCP 構成](https://github.com/openwrt/openwrt/blob/main/package/network/services/dnsmasq/files/dhcp.conf)

## 関連する記事

- [FriendlyELEC ゲートウェイの DHCP をオフィスネットワークから分離して試す](/ja/articles/friendlywrt-dhcp-second-router-isolated-test/)
- [複数ポートの NanoPi で管理要求への応答が別のインターフェースに出る理由](/ja/articles/nanopi-policy-route-management-return/)
