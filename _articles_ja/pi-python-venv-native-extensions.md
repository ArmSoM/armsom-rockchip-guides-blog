---
title: Raspberry Pi から ArmSoM に移す Python 環境で入れ直す依存パッケージ
description: requirements.txt はパッケージとバージョンを記録しますが、古いボード上のバイナリ拡張子を新しいシステムでロードできるファイルに直接変換することはできません。
excerpt: requirements.txt はパッケージとバージョンを記録しますが、古いボード上のバイナリ拡張子を新しいシステムでロードできるファイルに直接変換することはできません。まず、Python のマイナー バージョン、システム ビット、依存関係ソースをソース ボードに記録し、次にターゲット イメージに新しい仮想環境を作成します。ソース コードとテスト入力はプロジェクトとともに移行できます。
translation_key: pi-python-venv-native-extensions
slug: pi-python-venv-native-extensions
lang: ja
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

まず、Python のマイナー バージョン、システム ビット、依存関係ソースをソース ボードに記録し、次にターゲット イメージに新しい仮想環境を作成します。ソース コードとテスト入力はプロジェクトとともに移行できます。

## ホイールのファイル名を理解する

たとえば、cp311 と cp310 はそれぞれ異なる CPython インターフェイスに面しており、aarch64 と x86_64 は異なるアーキテクチャを表します。プロセッサが 64 ビット対応であっても、実際に実行されているユーザー空間は利用可能なパッケージに影響します。 python -m pip debug --verbose を使用して、ターゲット環境で受け入れられるタグを表示します。

## インストールの失敗と動作の失敗を個別に分ける

インストーラが、一致するバージョンが見つからないことを示すプロンプトを表示した場合、まずパッケージがこの組み合わせ用のホイールを提供しているかどうかを確認します。パッケージはインストールされていますが、インポート時に共有ライブラリがありません。システムの依存関係とロード パスを確認してください。 GPIO、カメラ、または NPU 拡張機能とインターフェイスするには、ターゲット ボード上で実際のデバイス呼び出しを行う必要もあります。

## 再構築可能な環境を提供する

Python バージョン、依存関係ロック ファイル、入力サンプルと予想される出力を保存します。 ARM ホストをオフラインでデプロイする前に、同じシステムとアーキテクチャ上でホイール コレクションを準備し、クリーンな環境でテストインストールして、運用中に大規模な依存関係が一時的にコンパイルされることを回避できます。

## ソースボードとターゲットボードで別々に実行

~~~sh
uname -m
getconf LONG_BIT
python3 -VV
python3 -m pip debug --verbose
~~~

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Raspberry Pi OS ソフトウェアのドキュメント](https://www.raspberrypi.com/documentation/computers/os.html)
- [Python パッケージング プラットフォーム互換性タグ](https://packaging.python.org/en/latest/specifications/platform-compatibility-tags/)
- [Raspberry Pi OS公式Python環境説明](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/os/using-python.adoc)

## 関連する記事

- [同じ ARM64 でも Rockchip Linux の .so を Android APK にそのまま入れられない理由](/ja/articles/rockchip-android-linux-aarch64-so/)
- [Raspberry Pi の Docker イメージを Sige7 に移す前の 3 つの確認](/ja/articles/pi-container-arm64-device-access/)
