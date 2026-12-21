---
title: FriendlyWrt とスイッチ間で Tagged・Untagged・PVID を設定する
description: NanoPi ゲスト ネットワークを展開するときは、まず、ワイヤーに接続されているデバイスが VLAN タグを送信するかどうかを確認します。
excerpt: NanoPi ゲスト ネットワークを展開するときは、まず、ワイヤーに接続されているデバイスが VLAN タグを送信するかどうかを確認します。通常の端末はデフォルトのネットワークに接続することが多いです。ゲートウェイと管理対象スイッチ間の 1 本のワイヤで複数の VLAN を伝送することができます。実際のメニューは、ターゲットの FriendlyWrt のバージョンとハードウェアによって異なります。
translation_key: friendlywrt-vlan-tagged-untagged-port
slug: friendlywrt-vlan-tagged-untagged-port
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

通常の端末はデフォルトのネットワークに接続することが多いです。ゲートウェイと管理対象スイッチ間の 1 本のワイヤで複数の VLAN を伝送することができます。実際のメニューは、ターゲットの FriendlyWrt のバージョンとハードウェアによって異なります。

## 2 つの VLAN を使用した例を描く

オフィス ネットワークが 10 を使用し、ゲスト ネットワークが 20 を使用すると仮定します。通常のゲスト コンピュータにのみ接続するポートは、発信側がラベルなしで、着信側のラベルなしトラフィックが 20 に分類されるように設計できます。上位レベルのスイッチに接続するリンクがラベル 10 と 20 を伝送することに同意する場合、両端は同じ合意に従って構成する必要があります。

## 第 2 層と第 3 層をそれぞれ検証します

テストポートからクライアントにアクセスし、まず期待した DHCP ネットワークセグメントが取得されているかどうかを観察し、次に到達可能なゲートウェイと許可されたサービスをチェックします。アドレスの取得が成功した場合は、ブロードキャスト パスが部分的に遮断されていないことを証明するだけであり、2 つのネットワーク間のアクセス ポリシーはファイアウォールで検証する必要があります。

## 保護管理入口

バックアップデバイスまたは独立したコンソールがあるときに最初に試し、利用できることがわかっているメンテナンスパスを維持してください。スイッチを交換した場合に完全な再構築を容易にするために、各物理ポートの受信 PVID、送信ラベル、および上位レベルのポート構成を書き留めてください。

## アップリンクとアクセスポートの構成例

| ポートの役割 | インバウンド | アウトバウンド |
| --- | --- | --- |
| 訪問者端末アクセスポート | タグなしフレームは VLAN 20 に属します | タグなしフレームを端末に送信する |
| 管理スイッチのアップリンク | 両当事者は、10 と 20 を許可することに同意した | 両端が同じタグ付き VLAN を送信します |
| メンテナンスチャネル | By independent design | まず確認してから他のポートを変更します |

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [OpenWrt DSA and VLAN configuration](https://openwrt.org/docs/guide-user/network/dsa/dsa-mini-tutorial)
- [FriendlyWrt の構築と FriendlyELEC のリリース](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [Linux kernel DSA configuration example](https://docs.kernel.org/networking/dsa/configuration.html)

## 関連する記事

- [FriendlyELEC ゲートウェイの DHCP をオフィスネットワークから分離して試す](/ja/articles/friendlywrt-dhcp-second-router-isolated-test/)
- [複数ポートの NanoPi で管理要求への応答が別のインターフェースに出る理由](/ja/articles/nanopi-policy-route-management-return/)
