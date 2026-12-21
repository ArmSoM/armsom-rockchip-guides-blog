---
title: 複数ポートの NanoPi で管理要求への応答が別のインターフェースに出る理由
description: When multiple WANs or multiple management subnets coexist, requests can come in, but there is no guarantee that replies will be returned along the same path.
excerpt: When multiple WANs or multiple management subnets coexist, requests can come in, but there is no guarantee that replies will be returned along the same path. FriendlyELEC または ArmSoM ゲートウェイで「ローカル サービスは正常ですが、特定のネットワーク セグメントに接続できない」という問題が発生した場合、送信元アドレス、ルーティング テーブル、およびポリシー ルールから実際のパスを復元できます。
translation_key: nanopi-policy-route-management-return
slug: nanopi-policy-route-management-return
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

FriendlyELEC または ArmSoM ゲートウェイで「ローカル サービスは正常ですが、特定のネットワーク セグメントに接続できない」という問題が発生した場合、送信元アドレス、ルーティング テーブル、およびポリシー ルールから実際のパスを復元できます。

## カーネルにルーティング結果を与えさせます

まず、クライアントアドレス、管理サービスリスニングアドレス、および着信インターフェースを決定する。対応するネットワーク名前空間の ip rule を確認し、ip route get を使用して実際の宛先アドレスと送信元アドレスをクエリします。ポリシーがタグにも依存している場合、通常のクエリではすべての条件が再現されない可能性があるため、ルールを実際のトラフィック記録と比較する必要があります。

## テストクライアントによるレビュー

Request the same service from two network segments in its own isolated network, and record the arrival interface, selected exit and return source address.同じネットワーク セグメントが 2 つのポートで再利用されているか、ポリシーの優先順位が上書きされているか、またはアップストリームが特定の送信元アドレスのみを受け入れているかどうかを確認します。

## まず管理チャネルを維持します

変更前のローカル コンソールと元のルーティング構成を保持し、小規模な検証後に拡張します。受け入れ中に、ゲートウェイが「まだ転送できるが保守できない」ことを避けるために、デフォルトのエクスポート スイッチングと保守ネットワーク セグメントが常に管理サービスにアクセスできるかどうかの両方がテストされます。

## 独自の実験ネットワークでリターン パスを確認してください

~~~sh
ip rule show
ip route show table all
ip route get 192.0.2.50 from 192.0.2.1
~~~

The example address belongs to the document network segment and should be replaced with the real management address of the machine and the address of the client authorized to test.

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [iproute2 ルーティング クエリ マニュアル](https://github.com/iproute2/iproute2/blob/main/man/man8/ip-route.8.in)
- [OpenWrt マルチ WAN とポリシー ルーティング](https://openwrt.org/docs/guide-user/network/wan/multiwan/mwan3)
- [OpenWrt mwan3 ソフトウェア パッケージ](https://github.com/openwrt/packages/tree/master/net/mwan3)

## 関連する記事

- [NanoPi のデュアル WAN でケーブルを抜く試験の次に確認すべきこと](/ja/articles/nanopi-dual-wan-upstream-health/)
- [NanoPi の LAN1 はどのインターフェースか、リンク変化から対応表を作る](/ja/articles/nanopi-lan-port-physical-map/)
