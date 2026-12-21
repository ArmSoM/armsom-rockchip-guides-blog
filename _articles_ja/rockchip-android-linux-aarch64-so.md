---
title: 同じ ARM64 でも Rockchip Linux の .so を Android APK にそのまま入れられない理由
description: 同じ CPU 命令セットは、バイナリ互換性の条件にすぎません。
excerpt: 同じ CPU 命令セットは、バイナリ互換性の条件にすぎません。 Android の C ライブラリ、ダイナミック リンカー、NDK API レベル、および APK パッケージ化ルールは、デスクトップ Linux ディストリビューションとは異なります。 RKNN または他のネイティブ ライブラリのクロスエンド統合を行う場合は、それぞれ公式のターゲット ビルドを選択する必要があります。
translation_key: rockchip-android-linux-aarch64-so
slug: rockchip-android-linux-aarch64-so
lang: ja
date: '2026-12-03'
author: ArmSoM
category: android
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Android の C ライブラリ、ダイナミック リンカー、NDK API レベル、および APK パッケージ化ルールは、デスクトップ Linux ディストリビューションとは異なります。 RKNN または他のネイティブ ライブラリのクロスエンド統合を行う場合は、それぞれ公式のターゲット ビルドを選択する必要があります。

## 最初にライブラリの依存関係を読み取ります

開発マシンで readelf -h および readelf -d を使用して、マシン タイプと必要な共有ライブラリを確認します。 glibc のライブラリが Android ビルドに混在している場合、ファイル名を変更しても依存関係は変更されません。 ABI ディレクトリと APK 内の実際のプロセス ビット数を確認し、依存ライブラリが完全であることを確認します。

## 完全なアプリケーションよりも小規模な実験を行う

まず、最小限の JNI メソッドにターゲット ライブラリをロードさせてバージョンを返し、次に固定入力を追加して推論を実行します。ライブラリはロードできるが、デバイスを開けない場合、次のステップは、ターゲット イメージによって公開されているデバイスと許可された呼び出しパスを確認することです。 APK ファイル名を繰り返し変更する必要はありません。

## 2 セットの配信カタログを修正しました

Linux および Android のヘッダー ファイル、ランタイム ライブラリ、サンプル、ライセンス情報をターゲットごとにグループ化します。必要なシステム バージョン、アプリケーション ABI、およびターゲット イメージを記録すると、インテグレータはディレクトリからどのファイル セットを取得するかを決定できます。

## 開発マシンに移植する必要があるネイティブ ライブラリを確認する

~~~sh
readelf -h ./libexample.so
readelf -d ./libexample.so
~~~

./libexample.so をチェックする共有ライブラリに置き換えます。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Android NDK でサポートされる ABI](https://developer.android.com/ndk/guides/abis)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)

## 関連する記事

- [Raspberry Pi から ArmSoM に移す Python 環境で入れ直す依存パッケージ](/ja/articles/pi-python-venv-native-extensions/)
- [Rockchip RKNN のモデル、ランタイム、システムイメージをそろえて現場に渡す](/ja/articles/rockchip-rknn-host-runtime-manifest/)
