---
title: NanoPi の PPPoE で閲覧はできてもアップロードが止まるとき MTU を検証する
description: いくつかのサイトまたは大きなファイルのアップロードが失敗します。
excerpt: いくつかのサイトまたは大きなファイルのアップロードが失敗します。これは、パス MTU、断片化、または必要な制御メッセージの返信の失敗に関連する場合がありますが、症状だけから原因を判断することはできません。まず、小さなリクエスト、大きなリクエスト、および管理しているリンク上の別のネットワークからアップロードされた同じファイルの結果を比較します。
translation_key: friendlywrt-pppoe-mtu-large-upload
slug: friendlywrt-pppoe-mtu-large-upload
lang: ja
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- FriendlyELEC
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

これは、パス MTU、断片化、または必要な制御メッセージの返信の失敗に関連する場合がありますが、症状だけから原因を判断することはできません。まず、小さなリクエスト、大きなリクエスト、および管理しているリンク上の別のネットワークからアップロードされた同じファイルの結果を比較します。

## 共通の 1492 がどこから来たのかを計算します

一般的な 1500 バイトのイーサネット ペイロードでは、PPPoE ヘッダーと PPP プロトコル フィールドを合わせて 8 バイトを占めることが多く、IP の一般的な MTU は 1492 になります。より大きな負荷を使用できるかどうかは、リンク全体がその負荷をサポートできるかどうかによって決まります。単一の数値がどの行に対しても適切な修正であるとは考えないでください。

## 構成からビジネスまで

PPP インターフェイスの実際の MTU、WAN 接続方法、オペレータ要件を表示します。独自のテスト エンドポイントの現在のプロトコルに適したパス MTU 診断を使用して、さまざまなサイズのデータ​​のパフォーマンスを記録します。ターゲットが ICMP に応答しない場合、単一のプローブの失敗は、MTU に問題があることを直接証明するものではありません。

## 修正後の双方向再テスト

元の値を保存し、一度に 1 つの項目のみを変更します。アップロード、ダウンロード、IPv4、実際に有効になっている IPv6 を個別にテストし、他のサイトやサービスを確認します。障害が 1 つのサービスにのみ関連している場合は、アプリケーションのタイムアウト、プロキシまたはサーバーの制限などの他の説明を保留する必要があります。

## 混同されやすい 2 つの項目の長さ

| オブジェクト | 代表的な値 | の前提 |
| --- | --- | --- |
| 一般的なイーサネット IP ペイロード | 1500バイト | 途中のリンクはこの MTU に従って設定されます |
| PPPoE の共通 IP MTU | 1492バイト | 最下層の負荷上限は 1500 で、一般的なパッケージを使用 |

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [IETF の PPPoE プロトコル説明 RFC 2516](https://datatracker.ietf.org/doc/html/rfc2516)
- [OpenWrt WAN プロトコルとインターフェイスのオプション](https://openwrt.org/docs/guide-user/network/wan/wan_interface_protocols)
- [OpenWrt 用 PPP プロトコル スクリプト](https://github.com/openwrt/openwrt/blob/main/package/network/services/ppp/files/ppp.sh)

## 関連する記事

- [FriendlyWrt の SQM で最大速度が下がっても通話が安定する理由](/ja/articles/friendlywrt-sqm-loaded-latency/)
- [NanoPi のデュアル WAN でケーブルを抜く試験の次に確認すべきこと](/ja/articles/nanopi-dual-wan-upstream-health/)
