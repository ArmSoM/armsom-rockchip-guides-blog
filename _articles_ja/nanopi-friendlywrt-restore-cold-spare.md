---
title: FriendlyWrt ゲートウェイを予備機で復旧するためにバックアップの中身を確かめる
description: A configuration compressed package may be able to restore routing rules, but it may not contain the originally installed plug-ins, private certificates or device-specific files.
excerpt: A configuration compressed package may be able to restore routing rules, but it may not contain the originally installed plug-ins, private certificates or device-specific files. NanoPi バックアップ マシンを準備するときは、どのビジネス機能を復元するかを定義し、対応するシステム バージョン、パッケージ、および構成が利用可能であることを確認する必要があります。
translation_key: nanopi-friendlywrt-restore-cold-spare
slug: nanopi-friendlywrt-restore-cold-spare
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

NanoPi バックアップ マシンを準備するときは、どのビジネス機能を復元するかを定義し、対応するシステム バージョン、パッケージ、および構成が利用可能であることを確認する必要があります。

## 3種類の素材の在庫

最初のカテゴリは正確なフォーム ファクタのブート可能イメージ、2 番目のカテゴリはインストール パッケージと構成、3 番目のカテゴリは認証情報とデバイス ID の制御されたストレージです。実際にバックアップ ツールにどのようなファイルが含まれているかを確認し、対応するパッケージが回復環境で利用できることを確認します。ボードの種類やメジャー バージョンが異なる場合は、個別に確認する必要があります。

## オフラインのワークステーションで練習

バックアップ マシンと分離スイッチを使用してリカバリを完了し、物理ポート図に従ってテスト クライアントにアクセスします。アドレスの取得、解決、ルーティング、ビジネス サービスを順番に検証します。プライベート証明書が存在するだけでなく、有効期間とデバイス時間が正しいことも確認する必要があります。

## 真の回復ウィンドウの測定

タイミングは、空のスタンバイ マシンの取得から始まり、ビジネス クライアントが最初に成功した要求を完了するまで続きます。最も時間のかかる手順、必要な配線、情報の提供者を記録します。回復時間が許容ダウンタイム枠を超えた場合は、事前にミラーリングをプロビジョニングするか、検証済みのスタンバイ マシンを準備できます。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [OpenWrt のバックアップとリカバリ](https://openwrt.org/docs/guide-user/troubleshooting/backup_restore)
- [FriendlyWrt の構築と FriendlyELEC のリリース](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [OpenWrt sysupgrade とバックアップの実装](https://github.com/openwrt/openwrt/blob/main/package/base-files/files/sbin/sysupgrade)

## 関連する記事

- [NanoPi の FriendlyWrt 設定を新しいゲートウェイに移す](/ja/articles/friendlywrt-cross-device-config-migration/)
- [Radxa と ArmSoM の OS イメージを入手元・チェックサム・基板版で管理する](/ja/articles/radxa-download-image-provenance/)
