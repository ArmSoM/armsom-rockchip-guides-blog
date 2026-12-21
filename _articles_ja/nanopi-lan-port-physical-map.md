---
title: NanoPi の LAN1 はどのインターフェースか、リンク変化から対応表を作る
description: FriendlyELEC シャーシのシルク スクリーン、Linux インターフェイス名、およびビジネス WAN/LAN の役割は、3 つの異なる識別子のセットです。
excerpt: FriendlyELEC シャーシのシルク スクリーン、Linux インターフェイス名、およびビジネス WAN/LAN の役割は、3 つの異なる識別子のセットです。特にファームウェアを変更したりボードを変更したりする場合、経験によれば、eth0 を WAN として使用すると、管理サービスが間違ったネットワークに配置される可能性があります。まず、本番ネットワークから切り離されたプロトタイプ上で対応関係を確立します。
translation_key: nanopi-lan-port-physical-map
slug: nanopi-lan-port-physical-map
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

特にファームウェアを変更したりボードを変更したりする場合、経験によれば、eth0 を WAN として使用すると、管理サービスが間違ったネットワークに配置される可能性があります。まず、本番ネットワークから切り離されたプロトタイプ上で対応関係を確立します。

## 一度に 1 本のワイヤのみを接続してください

ローカル コンソールにアクセスし、ip monitor link を実行し、物理ポートにテスト ラインを 1 つずつ挿入して、どのインターフェイスのキャリア ステータスが変化するかを観察します。ネゴシエートされたレートで MAC を同期的に読み取ります。スイッチング チップまたは DSA が使用されている場合は、ブリッジが物理ソケットとして扱われないように、ユーザー ポートとブリッジの間の関係を記録します。

## 役割を決める

図中の「電源ポート別」や「USB 別」などの目に見える位置と、現在のファームウェア インターフェイス名をマークします。プロジェクトに応じて外部ネットワーク、内部ネットワーク、保守ネットワークを割り当て、テストマシンを使用してアドレス取得、ルーティング、管理アクセス範囲を検証します。

## ファームウェアのアップグレード後に 1 回繰り返します

ボード番号、シャーシのバージョン、ファームウェアのバージョン、ポートの写真を保存します。アップグレード後に名前が変更された場合は、実際のリンク測定結果に従って構成を更新します。このポート図は、ディスプレイのないゲートウェイの配線交換やメンテナンスをガイドするために直接使用することもできます。

## ローカルコンソールでプラグインの対応関係を観察する

~~~sh
ip -br link
ip monitor link
~~~

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPi R6S マニュアル](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [iproute2 リンク管理マニュアル](https://github.com/iproute2/iproute2/blob/main/man/man8/ip-link.8.in)

## 関連する記事

- [NanoPi R6S と ArmSoM Sige7 をゲートウェイに使うとき、3 番目の LAN ポートは何に役立つか](/ja/articles/friendlyelec-r6s-sige7-network-roles/)
- [FriendlyWrt とスイッチ間で Tagged・Untagged・PVID を設定する](/ja/articles/friendlywrt-vlan-tagged-untagged-port/)
