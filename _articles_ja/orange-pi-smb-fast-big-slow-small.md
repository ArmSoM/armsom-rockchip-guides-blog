---
title: Orange Pi NAS で写真一覧だけ遅いとき Sige7 への移行前に測ること
description: 映画のコピーには継続的な送信が含まれ、何千枚もの写真を開くにはディレクトリの横断、サムネイル、許可のクエリ、およびクライアントのキャッシュも含まれます。
excerpt: 映画のコピーには継続的な送信が含まれ、何千枚もの写真を開くにはディレクトリの横断、サムネイル、許可のクエリ、およびクライアントのキャッシュも含まれます。 Orange Pi NAS の速度が写真の閲覧時のみに遅い場合は、まずどこで待機が発生しているかを特定し、次にネットワーク、ディスクをアップグレードするか、マザーボードを交換するかを決定します。
translation_key: orange-pi-smb-fast-big-slow-small
slug: orange-pi-smb-fast-big-slow-small
lang: ja
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Orange Pi NAS の速度が写真の閲覧時のみに遅い場合は、まずどこで待機が発生しているかを特定し、次にネットワーク、ディスクをアップグレードするか、マザーボードを交換するかを決定します。

## 3つの入力を用意する

同じ共有ディレクトリ内の単一の大きなファイル、同じ合計容量を持つ小さなファイルの集合をテストし、ファイルを開かずにディレクトリを参照するだけです。完了時間とクライアントの種類を記録します。サムネイルを一度オフまたはオンにして、プレビューの生成がエクスペリエンスに与える影響を観察してください。

## サーバーとクライアントを分離する

サーバー上の同じディレクトリをローカルに読み取り、ファイルの列挙時間を比較し、アクセスするクライアントを変更します。ローカル マシンも遅い場合は、ディスク、メタデータ、および同時タスクに注意を払う必要があります。特定のクライアントだけが遅い場合は、インデックス、ウイルス対策スキャン、プレビュー キャッシュを確認してください。

## ユーザーアクションと同じ承認を行います

アルバムのホームページを開いて次の画面に進み、写真セット全体をコピーするまでにかかる時間を記録し、バックグラウンド バックアップがディスクを占有しているかどうかも確認します。この時間をかけて Sige7 候補構成を再テストすると、2 つのボードの単一ネットワーク ポートのピーク値を比較するよりもエクスペリエンスをよりよく説明できます。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Samba 設定マニュアル](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [ユーザー事例：Sige7 で構築するモジュール式ポータブル NAS「ArmSoMNAS」](https://blog.armsom.org/ja/articles/armsomnas-sige7-portable-nas/)

## 関連する記事

- [FriendlyELEC NAS で Windows と Linux が共有するソースには SMB と NFS のどちらが向くか](/ja/articles/nanopi-smb-nfs-linux-build-share/)
- [Raspberry Pi 5 と ArmSoM Sige7 で考える、2 ドライブ NAS の配線](/ja/articles/pi5-sige7-nas-wiring/)
