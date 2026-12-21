---
title: Raspberry Pi Imager から Rockchip ボードに移るときの OS イメージ選び
description: カード書き込みプログラムは成功を示します。
excerpt: カード書き込みプログラムは成功を示します。これは、指定されたバイトがメディアに書き込まれたことのみを証明します。 Raspberry PiからSige5に乗り換える際に最初に確認するのは、どのボード用のファイルなのか、どのブートメディアを用意しているのか、リリースノートにどのような書き込み方法が記載されているのか、ということです。このチェックにより、起動の失敗を SD カードの破損と誤認することを防ぐことができます。
translation_key: pi-imager-to-rockchip-image-identification
slug: pi-imager-to-rockchip-image-identification
lang: ja
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

これは、指定されたバイトがメディアに書き込まれたことのみを証明します。 Raspberry PiからSige5に乗り換える際に最初に確認するのは、どのボード用のファイルなのか、どのブートメディアを用意しているのか、リリースノートにどのような書き込み方法が記載されているのか、ということです。このチェックにより、起動の失敗を SD カードの破損と誤認することを防ぐことができます。

## 2 種類の成果物を区別する

カード全体のディスク イメージには通常、説明されているパーティション レイアウトがあり、メーカーのアップグレード パッケージでは解析に特別なツールが必要な場合があります。同じ拡張子だけでは、この 2 つを区別するのに十分ではありません。リリース ノートを開いて、ファイル名、ボード モデル、メディアを確認してください。解凍または書き込みを行う前に、ソース ファイルのチェック値をメモしておいてください。

## 初回起動時のリファレンスを残す

元の Raspberry Pi カードを保管し、空のカードを使用してターゲット ボード システムを作成します。初めて電源を入れるときは、必要な周辺機器のみを接続し、シリアル ポートまたは画面に表示される最初の有効なメッセージを記録します。カーネル ログがすでに存在する場合、次のステップでは、イメージを最初から書き直すのではなく、ルート ファイル システムとサービスをチェックする必要があります。

## リカバリカードをアーカイブする

成功後、イメージソース、チェック値、ブートメディア、ログイン可能なボードバージョンを一緒に書き込みます。アプリケーション構成は、レガシー システムから選択的に移行されます。このようにして、デバイスの次のバッチが異なるストレージ容量を使用する場合でも、既知のブート可能なベースラインからチェックできます。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Raspberry Pi システム インストール ガイド](https://www.raspberrypi.com/documentation/computers/getting-started.html)
- [ArmSoM × Armbian：イメージ選択から最初の Linux プロジェクトへ](https://blog.armsom.org/ja/articles/armsom-armbian-getting-started/)
- [Raspberry Pi公式インストールドキュメントのソースファイル](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/getting-started/install.adoc)

## 関連する記事

- [Rockchip が起動ロゴで止まったときシリアルログから停止段階を特定する](/ja/articles/rockchip-bootchain-stage-evidence/)
- [Orange Pi の eMMC バックアップから復旧できることを確かめる](/ja/articles/orange-pi-emmc-backup-restorability/)
