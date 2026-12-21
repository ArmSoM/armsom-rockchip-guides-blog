---
title: NanoPi の FriendlyWrt 設定を新しいゲートウェイに移す
description: 古い FriendlyWrt バックアップを別のゲートウェイに復元すると、古いポート名とボード パラメータを使用して簡単に復元できます。
excerpt: 古い FriendlyWrt バックアップを別のゲートウェイに復元すると、古いポート名とボード パラメータを使用して簡単に復元できます。移行前に、元のデバイスの利用可能な復旧ポイントを保持し、構成をビジネス ポリシー、インターフェイス バインディング、デバイス ID に分割し、それらを新しいシステムに 1 つずつ転送します。
translation_key: friendlywrt-cross-device-config-migration
slug: friendlywrt-cross-device-config-migration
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

移行前に、元のデバイスの利用可能な復旧ポイントを保持し、構成をビジネス ポリシー、インターフェイス バインディング、デバイス ID に分割し、それらを新しいシステムに 1 つずつ転送します。

## ポリシーをネットワーク関係に変換する

たとえば、「ゲスト ネットワークはインターネットにアクセスできるが、オフィス ネットワークにはアクセスできない」という意図は移行可能です。特定の eth 番号がどの物理ポートに属しているかは、新しいボード上で確認する必要があります。まずネットワーク エリアとフローの方向を描画し、次にアドレス プール、DNS、およびファイアウォール エリアを新しいインターフェイスにマッピングします。

## 隔離されたネットワークでの演習

バックアップ コンピュータを新しいデバイスに個別に接続し、まずローカル管理用に構成してから、LAN クライアントがアドレスを取得して必要なサービスにアクセスすることを確認します。元の構成に VPN 秘密キーまたは管理資格情報が含まれている場合は、それらを公開ハンドオーバー ファイルに混合せずに、管理されたバックアップから復元し、アクセスを制限します。

## 出金可能なリザーブスイッチポイント

正式なスイッチオーバーの前に、元のゲートウェイ ケーブルにマークを付け、ネットワーク セグメント、アドレス リース、およびサービス開始を記録します。移行後に各ビジネス領域からのアクセスの許可とブロックをテストし、管理者が引き続きオンサイトの回復アクセス権を持っていることを確認します。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [FriendlyWrt の構築と FriendlyELEC のリリース](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [OpenWrt のバックアップとリカバリ](https://openwrt.org/docs/guide-user/troubleshooting/backup_restore)
- [OpenWrt sysupgrade とバックアップの実装](https://github.com/openwrt/openwrt/blob/main/package/base-files/files/sbin/sysupgrade)

## 関連する記事

- [FriendlyELEC ゲートウェイの DHCP をオフィスネットワークから分離して試す](/ja/articles/friendlywrt-dhcp-second-router-isolated-test/)
- [FriendlyWrt ゲートウェイを予備機で復旧するためにバックアップの中身を確かめる](/ja/articles/nanopi-friendlywrt-restore-cold-spare/)
