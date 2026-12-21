---
title: Raspberry Pi のプロジェクトを複数の ArmSoM に展開するときの機器 ID 管理
description: 1 台のプロトタイプから 10 台の端末にコピーする場合、最も隠れたエラーは、10 台の端末すべてが起動できるにもかかわらず、機器リストやリモート保守システムでは同じ端末として表示されることです。
excerpt: 1 台のプロトタイプから 10 台の端末にコピーする場合、最も隠れたエラーは、10 台の端末すべてが起動できるにもかかわらず、機器リストやリモート保守システムでは同じ端末として表示されることです。 Raspberry Pi または ArmSoM の配信イメージを作成するときは、オペレーティング システムによって共有される構成と各デバイスの一意の ID を区別することから始めます。
translation_key: pi-golden-image-device-identity
slug: pi-golden-image-device-identity
lang: ja
date: '2026-12-03'
author: ArmSoM
category: production
products:
- CM5
tags:
- Raspberry Pi
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Raspberry Pi または ArmSoM の配信イメージを作成するときは、オペレーティング システムによって共有される構成と各デバイスの一意の ID を区別することから始めます。

## 3 つの独立した識別子をリストします

システム machine-id、SSH ホスト キー、ビジネス デバイス番号にはそれぞれ独自の目的があります。機能するモックアップがそれらを生成した可能性があります。リリース イメージの作成プロセスに従って machine-id の最初のブート セマンティクスを処理し、SSH キーとビジネス資格情報に独立した生成または発行手順があることを確認します。

## 物理検査用マスターディスクを2枚使用

同じイメージに書き込み、隔離されたテスト ネットワーク上で同時に開始し、システム ID、ホスト公開キーのフィンガープリント、ビジネス登録結果​​をそれぞれ読み取ります。 2 つの区別可能なレコードがサーバー上に表示されるはずです。そのうちの 1 つを再起動した後、そのアイデンティティを保持する必要があり、3 つ目のものになるべきではありません。

## メンテナンス時に事前にルールを設定する

システム ディスクが交換された場合、キャリア ボードのみが交換された場合、またはマシン全体が交換された場合は、資産番号の扱いが異なる場合があります。どの ID を再構築し、どの ID を制御された構成から復元するかを定義することで、アフターマーケットの交換により重複登録が発生したり、古い機器を誤って引き継いだりすることを回避できます。

## ボードの技術資料

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-cm5) · [CM5 · 製品ページ](https://www.armsom.org/cm5)
- [systemd の machine-id とミラーの初期化](https://www.freedesktop.org/software/systemd/man/latest/machine-id.html)
- [Raspberry Pi リモート アクセス ドキュメント](https://www.raspberrypi.com/documentation/computers/remote-access.html)
- [Raspberry Pi 公式 SSH 設定手順](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/remote-access/ssh.adoc)

## 関連する記事

- [Radxa と ArmSoM の OS イメージを入手元・チェックサム・基板版で管理する](/ja/articles/radxa-download-image-provenance/)
- [FriendlyWrt ゲートウェイを予備機で復旧するためにバックアップの中身を確かめる](/ja/articles/nanopi-friendlywrt-restore-cold-spare/)
