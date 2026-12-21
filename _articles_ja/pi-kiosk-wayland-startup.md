---
title: Raspberry Pi の Chromium サイネージが Sige5 の起動時に黒画面になるとき
description: デスクトップ上でダブルクリックするとブラウザを起動できますが、起動タスクを追加すると画面が真っ暗になります。
excerpt: デスクトップ上でダブルクリックするとブラウザを起動できますが、起動タスクを追加すると画面が真っ暗になります。一般的な理由は、プログラムの開始時に使用可能なグラフィックス セッションがないことです。 Raspberry Pi の情報画面を移植する場合、まず対象の画像が Wayland を使用しているか X11 を使用しているかを特定し、ログイン、ブラウザの起動、ページの復元を誰が担当するかを決定します。
translation_key: pi-kiosk-wayland-startup
slug: pi-kiosk-wayland-startup
lang: ja
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

一般的な理由は、プログラムの開始時に使用可能なグラフィックス セッションがないことです。 Raspberry Pi の情報画面を移植する場合、まず対象の画像が Wayland を使用しているか X11 を使用しているかを特定し、ログイン、ブラウザの起動、ページの復元を誰が担当するかを決定します。

## まずローカルページを表示します

サイト名と現在時刻を含むローカル HTML ページを準備し、ターゲット デスクトップ セッションでブラウザを起動します。表示できればブラウザと表示パスが利用可能であることが証明されます。リモート ページに戻った後に失敗する場合は、DNS、証明書時間、またはネットワーク準備時間を確認する必要があります。

## 固定遅延に依存しないようにする

ブート スクリプトが「10 秒待つ」に設定されている場合、ストレージの交換に失敗したり、ネットワークが切断されたりする可能性があります。セッションの準備ができた後にブラウザを起動し、ページの読み込みに失敗した場合にローカル プロンプトを準備します。アプリケーションは専用の一般ユーザーとして実行され、クリーンアップできる別のブラウザー構成ディレクトリーが保存されます。

## 現場での失敗を受け入れシナリオとして捉える

起動時にネットワークを切断し、その後ネットワークを復元し、自動的にダッシュボードに戻るかどうかを観察します。モニターを取り外して再度接続し、ウィンドウの位置と全画面状態を確認します。電源投入、ネットワークからの切断、画面の変更は、店舗の 3 つの一般的な現場状況に対応するために個別に渡されます。

## ローカルグラフィック端末上のセッション情報を表示する

~~~sh
printf '%s\n' "$XDG_SESSION_TYPE" "$WAYLAND_DISPLAY" "$DISPLAY"
~~~

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Raspberry Pi ハードウェアとシステム構成](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [DRM KMS の多表示はRockchip RK3588 および RK3576 で持ち上がります](https://blog.armsom.org/ja/articles/007-drm-kms-multi-display/)

## 関連する記事

- [Orange Pi のサイネージでテレビ交換後に文字がぼやけたら EDID と出力モードを確認する](/ja/articles/orange-pi-signage-edid-fallback/)
- [Radxa の 2 画面サイネージで再起動後も表示先を固定する](/ja/articles/radxa-dual-display-connector-identity/)
