---
title: Raspberry Pi から移行した画面なしの ArmSoM を初回起動時に見つける
description: スクリーンのないデバイスは、「電源は入っていますが、インターネットに接続されているかどうかはわかりません」という状態になる可能性が最も高くなります。
excerpt: スクリーンのないデバイスは、「電源は入っていますが、インターネットに接続されているかどうかはわかりません」という状態になる可能性が最も高くなります。最初の導入を 4 つのタスク (起動完了、アドレス取得、サービス監視、ID 確認) に分割することで、サイトでのシステムの再インストールを繰り返す必要がなくなります。さまざまなイメージのデフォルト ユーザーと SSH 有効化方法は、リリース ノートに従って処理する必要があります。
translation_key: pi-headless-first-boot-address
slug: pi-headless-first-boot-address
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

最初の導入を 4 つのタスク (起動完了、アドレス取得、サービス監視、ID 確認) に分割することで、サイトでのシステムの再インストールを繰り返す必要がなくなります。さまざまなイメージのデフォルト ユーザーと SSH 有効化方法は、リリース ノートに従って処理する必要があります。

## 制御可能なネットワークで最初の起動を実行します

新しいボードを 1 つだけテスト ネットワークに接続し、ルータの DHCP リースに表示されるアドレスと MAC を記録します。リースがない場合は、まずシリアル ポートを使用して起動を観察し、ネットワーク ポートのリンクを確認します。 mDNS 名を使用できるかどうかは、デバイスとクライアントが関連サービスをサポートしているかどうかによっても異なります。

## ホストの指紋でペアリングされたデバイスを確認します

シリアル ポートまたはローカル端末を通じて初めてホスト公開キーのフィンガープリントを読み取り、それを SSH プロンプトと比較します。バッチ デバイスが同じイメージを使用する場合、システムがデバイスごとに独立したホスト キーを生成するようにしてください。そうしないと、現場でボードを交換した後、リモート保守記録で 2 つのデバイスを区別することが困難になります。

## インストーラーに回復パスを提供する

納品書には、リースの見方、シリアルポートの接続方法、初めてアカウントを設定するプロセスが記載されています。シャットダウンし、スイッチ ポートを交換して再試行すると、インストーラーはモニターなしで独立して同じ承認を完了できます。

## ローカル端末内の既存の SSH ホスト公開キーのフィンガープリントを読み取ります

~~~sh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
~~~

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Raspberry Pi リモート アクセス ドキュメント](https://www.raspberrypi.com/documentation/computers/remote-access.html)
- [ArmSoM × Armbian：イメージ選択から最初の Linux プロジェクトへ](https://blog.armsom.org/ja/articles/armsom-armbian-getting-started/)
- [Raspberry Pi 公式 SSH 設定手順](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/remote-access/ssh.adoc)

## 関連する記事

- [Raspberry Pi のプロジェクトを複数の ArmSoM に展開するときの機器 ID 管理](/ja/articles/pi-golden-image-device-identity/)
- [NanoPi の FriendlyWrt 設定を新しいゲートウェイに移す](/ja/articles/friendlywrt-cross-device-config-migration/)
