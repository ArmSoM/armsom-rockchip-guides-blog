---
title: FriendlyELEC ゲートウェイの DHCP をオフィスネットワークから分離して試す
description: 事前設定されたテストゲートウェイは、ブート後にアクティブにアドレスを発行する場合があります。
excerpt: 事前設定されたテストゲートウェイは、ブート後にアクティブにアドレスを発行する場合があります。 NanoPi または ArmSoM 用の FriendlyWrt/OpenWrt の DHCP を検証するには、まず独立したスイッチまたは直接接続されたテスト用ラップトップを使用して、分離されたネットワーク セグメントを構築し、実験がオフィス内の通常のゲートウェイや印刷機器に影響を与えないようにします。
translation_key: friendlywrt-dhcp-second-router-isolated-test
slug: friendlywrt-dhcp-second-router-isolated-test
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

NanoPi または ArmSoM 用の FriendlyWrt/OpenWrt の DHCP を検証するには、まず独立したスイッチまたは直接接続されたテスト用ラップトップを使用して、分離されたネットワーク セグメントを構築し、実験がオフィス内の通常のゲートウェイや印刷機器に影響を与えないようにします。

## クライアントからのリースの監視

クライアントによって取得されたアドレス、マスク、デフォルト ゲートウェイ、DNS、およびリース期間を記録し、ゲートウェイ上の対応するリースを確認します。管理ページを開くことができるということは、そのページがローカルでアクセス可能であることを示すだけであり、デフォルトの出口または DNS 構成が正しいことを証明するものではありません。 DHCP をテストするときは、パスの混乱を避けるためにクライアント上の他のインターネット接続を閉じてください。

## アップリンクとダウンリンクの境界を確認する

アップリンクを指定ポートに接続する前に、インターフェースが属するエリアと DHCP サービス バインディングを確認してください。デュアル ネットワーク ポート デバイスが逆方向に接続されている場合、テスト エンドが予期したアドレスを取得できない可能性があり、既存のネットワークでも冗長ブロードキャストが表示される可能性があります。物理ポート図と単一のテスト行を使用して、最初に ID を検証します。

## 切り替え後にリースのスポットチェックを行う

制御されたオンラインウィンドウで、通常の端末を選択してアドレスを再度取得し、発行者と期待されるサービスを確認します。元の構成のスナップショットとロールバックの手順を保持し、構成が変更されたときにどちらの側を復元する必要があるかだけを認識します。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [OpenWrt DHCP および DNS 構成](https://openwrt.org/docs/guide-user/base-system/dhcp)
- [FriendlyWrt の構築と FriendlyELEC のリリース](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [OpenWrt のデフォルト DHCP 構成](https://github.com/openwrt/openwrt/blob/main/package/network/services/dnsmasq/files/dhcp.conf)

## 関連する記事

- [NanoPi の FriendlyWrt 設定を新しいゲートウェイに移す](/ja/articles/friendlywrt-cross-device-config-migration/)
- [FriendlyWrt の LAN から NAS 名が外部 IP に解決されるときの DNS 確認](/ja/articles/friendlywrt-local-dns-split-horizon/)
