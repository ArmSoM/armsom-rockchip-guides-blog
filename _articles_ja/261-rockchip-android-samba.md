---
title: RockchipのAndroid Samba:クライアントとCIFSマウント
description: 'Rockchip Android Samba: クライアントと CIFS マウント — アンドロイド / Rockchip'
excerpt: 'Rockchip Android Samba: クライアントと CIFS マウント — アンドロイド / Rockchip'
translation_key: 261-rockchip-android-samba
slug: 261-rockchip-android-samba
lang: ja
date: '2026-10-30'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

ArmSoM 開発者向けプラットフォームリファレンス ソース: RK-SM-YF-295 V1.0.0. SoC、Android SDK/BSP、カーネルの設定、ベンダーのツールをボードにマッチさせる。 ソースは特定のArmSoMボードやカーネルリリースのサポートを確立しません。 ArmSoM ハードウェア検証は行いません。 たとえばスクリーンショットは、ArmSoMテスト結果ではなくソースからあります。

## ソーススコープ {#source-scope}

このV1.0.0ガイドでは、RockchipAndroid 10/11でSambaについて説明します。 ソースは、すべてのRockchipチップをリストしますが、これはソースプラットフォームスコープです。すべてのArmSoMイメージにはクライアントやCIFSのサポートが含まれると主張していません。 中国語PDFのみが提供され、4つのバージョンでは2つのオリジナルスクリーンショットを使用します。

## 1 サンドビッククライアント {#1-samba-client}

### 1.1 アンドロイドSambaの顧客用アプリケーション {#11-android-samba-client-application}

Googleは[samba-documents-provider](https://github.com/google/samba-documents-provider/)でオープンソースのAndroid Sambaクライアントを提供します。 ソースガイドは、公式のプレコンパイルされたAPKが提供されていないことを述べています: ソースからそれをビルドするか、他の人がコンパイルしたAPKを入手してください。 つまり、元のガイドは、現在のリリースの新鮮なチェックではなく、記述します。

![アンドロイドSambaクライアント接続フォーム](/docs/rockchip-android-samba/images/p002-01.webp)

※Android Samba クライアント接続フォーム — 中国語 原図、p 必須項目

Samba サーバーとアカウントの詳細で共有されたフォルダーを入力し、`MOUNT` を選択します。 マウントが成功すると、アプリはGoogleファイルを自動的に開き、マウントされた共有を閲覧できます。

![Googleファイルへの共有](/docs/rockchip-android-samba/images/p003-01.webp)

*Googleファイル共有 - 中国ソースPDF、元の図、p。 .* .

### 1.2 コマンドラインからSambaの共有をマウントする {#12-mount-a-samba-share-from-the-command-line}

カーネルは、CIFS をサポートしなければなりません。 次のカーネルオプションを有効にし、カーネルイメージを再構築してフラッシュします。 元の手順は、Android側の変更を必要としません。

```text
CONFIG_CIFS=y
```

最初にPCにSambaサーバーをセットアップする。サーバーのセットアップはソースガイドの外にあります。 デバイス上で、ADB シェルを入力し、マウントポイントを作成し、共有をマウントします。 2番目のマウントコマンドは、元のコンクリートの例です。 1つのマウントコマンドをサーバーに適切に使用してください。

```sh
adb shell
mkdir -p /sdcard/share
mount -t cifs -o username=<SMB_USER>,password=<SMB_PASSWORD>,vers=2.1 //<SMB_IP>/<SMB_PATH> /sdcard/share

mount -t cifs -o username=all,password=all,vers=2.1 //10.10.10.201/all /sdcard/share
```

マウント後、共有ディレクトリをリストします。 終了時にアンマウントします。

```sh
ls -l /sdcard/share
umount /sdcard/share
```

関連公式ドキュメント: [ArmSoM](https://docs.armsom.org/)・[Rockchip](https://www.rock-chips.com/)

{% endraw %}
