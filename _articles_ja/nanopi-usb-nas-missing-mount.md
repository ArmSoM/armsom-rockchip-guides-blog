---
title: NanoPi NAS の USB ドライブが外れるとシステムディスクが埋まる理由
description: 共有サービスはディレクトリ パスを書き込みます。
excerpt: 共有サービスはディレクトリ パスを書き込みます。もともとこのパス上にあった USB ディスクが切断されている場合、アプリケーションが失敗するか、再起動時にシステム ディスクの同じ名前の通常のディレクトリに書き込まれる可能性があります。 NanoPi または ArmSoM の小型 NAS の場合、ディレクトリが存在することを確認するだけでは十分ではありません。
translation_key: nanopi-usb-nas-missing-mount
slug: nanopi-usb-nas-missing-mount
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

もともとこのパス上にあった USB ディスクが切断されている場合、アプリケーションが失敗するか、再起動時にシステム ディスクの同じ名前の通常のディレクトリに書き込まれる可能性があります。 NanoPi または ArmSoM の小型 NAS の場合、ディレクトリが存在することを確認するだけでは十分ではありません。

## 実際の実装オブジェクトを確認する

findmnt -T を使用して、共有ディレクトリが現在どのマウントに属しているかを確認し、ソース デバイスとファイル システムの ID を記録します。正式サービス開始前に予想されるデータ量を確認してください。一致しない場合は書き込みが中断され、アラームが発行されます。システム ディスク上の同じ名前の空のディレクトリは、データ ディスクと最も間違われやすいオブジェクトです。

## ディスクなしでブートを練習する

バックアップ テスト環境では、システムを通常どおりにシャットダウンし、データ ディスクを取り外してから、システムを再起動します。共有サービスが設計どおりに書き込みを拒否するかどうか、およびシステムのディスク領域が安定しているかどうかを確認してください。このプロセスは、書き込み中のディスクを直接取り外すよりも安全に再現する方が簡単です。

## 回復後に急いでマージしないでください

基礎となるディレクトリに誤ってデータが書き込まれた場合、ディレクトリの内容とデータディスクの内容をバックアップで個別にチェックし、ビジネスルールに従って復元する必要があります。マウントとリカバリ後に基盤となるファイルがカバーされて長時間領域を占有することを避けるために、欠落ディスク保護、アラーム、およびリカバリの手順を一緒に確認してください。

## 共有ディレクトリが実際にどのファイル システムに属しているかを確認する

~~~sh
findmnt -T /srv/share -o TARGET,SOURCE,FSTYPE,OPTIONS
df -h /srv/share
~~~

/srv/share を実際の共有ディレクトリに置き換えます。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [systemd ユニットの依存関係と起動シーケンス](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [Samba 設定マニュアル](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)

## 関連する記事

- [Orange Pi の eMMC バックアップから復旧できることを確かめる](/ja/articles/orange-pi-emmc-backup-restorability/)
- [NanoPi サーバーの安全なシャットダウンに必要な UPS 稼働時間を見積もる](/ja/articles/nanopi-ups-safe-shutdown-budget/)
