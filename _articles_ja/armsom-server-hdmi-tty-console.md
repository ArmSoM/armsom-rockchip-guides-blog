---
title: ArmSoMサーバーローカルコンソール:HDMIとUSBキーボードでLinuxにログイン
description: 'ArmSoM Server デモで HDMI TTY アクセスを探索: Ubuntu Server / Debian 12、最初のログイン、ネットワークチェック、オンサイトのトラブルシューティング、オリジナルのビデオ。'
excerpt: 'ArmSoM Server デモで HDMI TTY アクセスを探索: Ubuntu Server / Debian 12、最初のログイン、ネットワークチェック、オンサイトのトラブルシューティング、オリジナルのビデオ。'
translation_key: armsom-server-hdmi-tty-console
slug: armsom-server-hdmi-tty-console
lang: ja
date: '2026-11-12'
author: ArmSoM 編集部
category: projects
products: []
tags:
- ArmSoM
- Linux
- サーバ
- ドビアン 12
- Ubuntuサーバー
- TTY
- HDMI
image: /assets/armsom-server-hdmi-tty-console/cover.jpg
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

サーバーイメージをフラッシュするだけで、ネットワークの設定は行っておりません。また、ボードのIPアドレスがまだ確認されていません。 ログアウトする方法 このArmSoMのデモは、HDMIディスプレイとUSBキーボードを接続し、ローカルTTYにサインインしてLinuxを使用して起動します。**

ArmSoM の投稿記事と映像をもとに、Ubuntu Server / Debian 12 イメージのローカルコンソールアクセスを紹介します。 撮影されたターミナルはDebian 12を明示的に示します。 付随する材料もUbuntuサーバーを記述します。 サポートされているボード、イメージバージョン、デフォルトアカウントの関連製品のダウンロードメモを確認してください。

![ArmSoM Server ローカル TTY デモ用オリジナル中国製カバー](/assets/armsom-server-hdmi-tty-console/cover.jpg)

## ブート・ツー・ターミナルのビデオショーとは何ですか? {#what-does-the-boot-to-terminal-video-show}

<video controls playsinline preload="metadata" width="1920" height="1080" poster="/assets/armsom-server-hdmi-tty-console/cover.jpg" style="display:block;width:100%;height:auto;aspect-ratio:16/9;margin:1.5rem auto;background:#101820" aria-label="ArmSoM Server local console: log in to Linux with HDMI and a USB keyboard">
  <source src="/assets/armsom-server-hdmi-tty-console/demo.mp4" type="video/mp4">
  <a href="/assets/armsom-server-hdmi-tty-console/demo.mp4">オリジナルデモのダウンロード・再生</a>
</video>

※中国製本ラベルを約20秒程度保持するオリジナルデモ。 HDMI ブート情報、サービス起動、Debian 12.* にログインした後のシェルプロンプトが表示されます。

画面上のテキストは、システムの進捗状況を追って表示することができます。 ログインプロンプトが表示されたら、キーボードでアカウントとパスワードを入力してローカルシェルに到達します。 また、映像はArmSoMのブランディング、システムバージョン、ステータス情報も表示しています。

初めての設定を行うには、システムをチェックし、ネットワークアドレスを見つけてSSHを確立する前に設定することができます。 映像は編集されます:その20秒の長さは、コールドブートベンチマークではありません。 ディスプレイの負荷、温度、時間値が単にその記録に示されている状態です。

## ローカルTTY、SSHまたはデスクトップ? {#local-tty-ssh-or-a-desktop}

ここでは、TTY は、署名後に Linux コマンドを実行できるローカルテキストコンソールを意味します。 `tty1`は、デモで使用される仮想コンソールを識別します。他の画像は異なるコンソール構成を使用する可能性があります。

| 方法 | 条件: | 便利なタスク |
| --- | --- | --- |
| HDMIとUSBキーボードでローカルTTY | ディスプレイ出力とローカルログインをサポートするイメージ、および適切なボードインターフェイス | 初回ログイン、ネットワークチェック、オンサイトログ検査 |
| SSH | 到達可能なネットワーク、利用可能なSSHサービスおよび有効なアカウント | リモートメンテナンス、導入および定期的な管理 |
| グラフィックデスクトップ | インストールされたデスクトップと作業表示ドライバ | 窓付きアプリケーションとグラフィカルツール |

ローカルコマンドを実行するにはデスクトップは必要ありません。 逆に、TTYは自動的にブラウザやグラフィカルウィンドウを提供していません。 窓のカメラのプレビューのために、必要なグラフィカルな環境で画像を選択します。

[![Debian のローカル端末とArmSoMシステム情報を録画で12個](/assets/armsom-server-hdmi-tty-console/demo-still.webp)](/assets/armsom-server-hdmi-tty-console/demo-still.webp)

*Debian は、元の録音のローカルコンソール12台です。 カーネル、アカウント、ステータス値が、各ボードやイメージではなく、このデモンストレーションに所属しています。*

## 初めてのログインの準備 {#what-to-prepare-for-the-first-login}

- ボードとHDMIローカルコンソールをサポートする公式ArmSoM Serverイメージ。
- ブートは、その製品の指示に従って準備しました。
- HDMIディスプレイとケーブルで、ディスプレイ出力ポートに接続します。
- USB のホスト ポートおよび正しい電源に接続されるキーボード。

電源を入れる前に表示入ケーブルを点検して下さい。 お使いのイメージに文書化されたアカウントを使用します。 通常、パスワードはLinux端末で不可視です。 最初のログイン後、デプロイに必要なデフォルト認証情報を変更します。

[ArmSoMイメージリソース](https://docs.armsom.org/getting-start/cloud-disk)と[スタートアップとログインガイド](https://docs.armsom.org/getting-start/startup)で続行します。 Ubuntu または Debian を含むファイル名は、すべての製品と互換性を確立しません。

## 読み取り専用チェックをいくつか使用開始 {#start-with-a-few-read-only-checks}

以下は、一般的なLinux検査例で、ベンチマーク出力をキャプチャしていません。 ボード上で個別に実行します。 可用性は、インストールされたツールに依存します。 `systemctl`は、システム化されたシステムに適用される。

```bash
cat /etc/os-release
uname -r
tty
ip -br address
df -h
free -h
systemctl --failed --no-pager
```

| チェック | あなたに言うこと |
| --- | --- |
| 分布とカーネル | 実際のソフトウェアバージョンは、ドキュメントと一致します |
| 現在のターミナル | ローカルTTYのセッションが行われるかどうか |
| ネットワークアドレス | リモートアクセス時にアドレスが利用可能かどうか |
| ストレージとメモリ | 基本容量と資源状態 |
| 失敗したサービス | ログ検査が必要なスタートアップの問題 |

実際のネットワークアドレスを知ったら、公式の指示を使ってリモートアクセスを設定してください。 ローカルでデバイスを初期化し、リモートメンテナンスに移動し、最初のログインを行わずに、既に作業中のネットワーク設定に依存します。

## この助けとなる3つの状況 {#three-situations-where-this-helps}

**Workbenchで最初に起動します。** スタートアップを観察し、ソフトウェアのバージョン、ストレージ、ネットワークをチェックし、アプリケーションを展開します。 教えるために、端末を大きな表示に置き、実行するようにコマンドを説明してください。

**プロジェクトサイトでの初期設定。** 対象ネットワークにまだ参加していないデバイスは、ローカルで検査できます。 ネットワーク変更時、ローカルコンソールはリモート接続が失われた場合も、設定を継続するのに役立ちます。

**オンサイトサービストラブルシューティング。**システムがまだブートやローカルコンソールが動作している場合は、ログインしてサービスやログを検査します。 初期化を表示する前に、またはシステムが使用可能なログイン状態に達する前に失敗すると、シリアルデバッグが必要となる場合があります。 HDMI TTYは、低レベルの診断ツールを交換しません。

## ログインプロンプトが表示されない場合 {#if-no-login-prompt-appears}

電源、モニター入力、HDMIポートの方向を最初にチェックし、ボード、イメージ、ブートメディアを確認します。 システムテキストが現れても、ユーザビリティのログインプロンプトがない場合、そのイメージのコンソール設定を確認してください。 キーボード入力が失敗した場合は、キーボードがUSBホストポートに接続されていることを確認します。

サーバーとデスクトップの画像は異なる動作をすることができますので、このだけでハードウェアの故障を確立しません。 サポートに問い合わせる際は、ボードモデル、イメージファイル名、接続の表示、可視エラーなどが含まれます。

## 開発ワークフローのローカルアクセス部分を作る {#make-local-access-part-of-your-development-workflow}

ローカルTTYは、ログインとオンサイトを直接操作します。 ハードウェアを選択するときは、ディスプレイ、USB、ネットワーク、アプリケーションインターフェイスを一緒に検討し、マッチングイメージを選択します。

- [ArmSoM開発プラットフォームの探索](https://www.armsom.org/)
- [AIM7とAIM-IOの探索](https://www.armsom.org/aim7) - 購入やデプロイ前に、必要なサーバーイメージとキャリアのサポートをチェック
- [画像リソースとダウンロード](https://docs.armsom.org/getting-start/cloud-disk)
- [スタートアップ、ログイン、リモートアクセス](https://docs.armsom.org/getting-start/startup)
- [端末から視力開発へ:AIM7 4カメラケース](/ja/articles/armsom-aim7-four-camera-preview/)

基板モデル、グラフィックインターフェイスの要件とオンサイトワークフローをイメージまたはプラットフォーム選択、 [sales@ArmSoM.org](mailto:sales@armsom.org) にご連絡ください。
