---
title: FriendlyELEC NAS で Windows と Linux が共有するソースには SMB と NFS のどちらが向くか
description: 写真の共有、ファームウェアの配信、およびネットワーク ディレクトリでのソース コードの直接コンパイルには、アクセス許可とファイル セマンティクスに関するさまざまな要件があります。
excerpt: 写真の共有、ファームウェアの配信、およびネットワーク ディレクトリでのソース コードの直接コンパイルには、アクセス許可とファイル セマンティクスに関するさまざまな要件があります。 NanoPi または ArmSoM NAS の場合は SMB または NFS を選択し、最初にファイルの作成者、プログラムの実行者、シンボリック リンクと大文字化に依存するかどうかを指定します。
translation_key: nanopi-smb-nfs-linux-build-share
slug: nanopi-smb-nfs-linux-build-share
lang: ja
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

NanoPi または ArmSoM NAS の場合は SMB または NFS を選択し、最初にファイルの作成者、プログラムの実行者、シンボリック リンクと大文字化に依存するかどうかを指定します。

## プロジェクトに付属の小さなディレクトリを使用してテストします

通常のファイル、実行可能スクリプト、シンボリック リンク、長いパス、中国語名と英語名を準備し、Windows 側と Linux 側の両方で予期される作成、読み取り、名前変更アクションを実行します。レコードの所有者、権限、タイムスタンプ、およびファイル名の表現。 2 台のコンピュータがディレクトリを参照できますが、これは共有の入り口に到達可能であることを証明するだけです。

## 一度に 1 つの変数を変更します

クライアント、ストレージ、およびネットワークを修正し、最初にプロトコルを比較し、次にマウントパラメータを比較します。ソース コードのビルドはメタデータのラウンドトリップの影響を受けますが、ファームウェアの配布では継続的な読み取りに重点が置かれます。フルビルドとベールコピーのタイミングを別々に調整することにより、後者は前者を予測できません。

## 書き込み競合のルールを設定する

同じディレクトリが 2 つのプロトコルを通じて同時に開かれる場合は、権限マッピング、ファイルのロック、およびバックアップの一貫性をチェックしてください。ファームウェアのリリースに焦点を当てたシナリオの場合、ビルドはローカルで完了でき、製品のみが共有ディレクトリに配置されるため、クロスプラットフォームのファイル セマンティクスによって発生するメンテナンス コストが削減されます。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Samba 設定マニュアル](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [Linux カーネル NFS 管理ドキュメント](https://docs.kernel.org/admin-guide/nfs/index.html)

## 関連する記事

- [Orange Pi NAS で写真一覧だけ遅いとき Sige7 への移行前に測ること](/ja/articles/orange-pi-smb-fast-big-slow-small/)
- [NanoPi NAS の USB ドライブが外れるとシステムディスクが埋まる理由](/ja/articles/nanopi-usb-nas-missing-mount/)
