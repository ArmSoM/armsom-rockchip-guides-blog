---
title: Radxa OS や ArmSoM のカーネル更新前にカメラの動作を検証する
description: アップグレード後に SSH にログインできることは、必ずしも専用周辺機器が引き続き動作できることを意味するわけではありません。
excerpt: アップグレード後に SSH にログインできることは、必ずしも専用周辺機器が引き続き動作できることを意味するわけではありません。カメラを備えた端末は、カーネル ドライバー、デバイス ツリー、ファームウェア、およびユーザー スペース ツールに依存します。 ROCK 5B または ArmSoM デバイスをアップグレードする場合は、まず同じハードウェアのプロトタイプで完全なビジネス回帰を実行します。
translation_key: radxa-os-kernel-upgrade-canary
slug: radxa-os-kernel-upgrade-canary
lang: ja
date: '2026-12-03'
author: ArmSoM
category: linux
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

カメラを備えた端末は、カーネル ドライバー、デバイス ツリー、ファームウェア、およびユーザー スペース ツールに依存します。 ROCK 5B または ArmSoM デバイスをアップグレードする場合は、まず同じハードウェアのプロトタイプで完全なビジネス回帰を実行します。

## アップグレードする前にベースラインを残す

カーネルのバージョン、ブート構成、メディア トポロジ、カメラの実際のモード、および元の画像を記録します。元の構成に復元できるメディアまたはイメージを保持し、それらの読み取り可能性を確認します。同じ名前のデバイス ノードは、アップグレード後に番号が変更される可能性があるため、回帰スクリプトはデバイス ID によってそれらを検索する必要があります。

## 順序の変更を確認する

センサーの識別、メディアリンク、単一フレームのキャプチャ、継続的な収集、およびアプリケーション再起動後の回復を順番にチェックします。最初の 2 つのステップは成功したが、1 つのフレームが失敗した場合、ネゴシエーション形式は保存されます。スクリーンショットは成功したがアプリケーションが空の場合は、アプリケーションがまだ古いノード番号を使用しているかどうかを確認してください。

## 導入を拡大するかどうかを決定する

パイロット機器に電源オフの起動、長期の取得、カメラの再接続を体験させ、記録に基づいて次のバッチに拡張します。アップグレード リストには、さまざまなメーカーのボードで繰り返し実行できるように、回復可能なバージョンとビジネス受け入れサンプルも示されています。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [rsetup Radxa OS マニュアル](https://docs.radxa.com/en/rock5/rock5b/radxa-os/rsetup)
- [V4L2 と GStreamer を使用した再現可能なカメラ パイプラインの構築](https://blog.armsom.org/ja/articles/005-v4l2-gstreamer-camera-pipeline/)

## 関連する記事

- [Raspberry Pi カメラが Sige7 で映らないときにメディア経路をたどる](/ja/articles/pi-camera-to-rk-media-graph/)
- [FriendlyWrt ゲートウェイを予備機で復旧するためにバックアップの中身を確かめる](/ja/articles/nanopi-friendlywrt-restore-cold-spare/)
