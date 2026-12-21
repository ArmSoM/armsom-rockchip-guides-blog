---
title: Raspberry Pi の Docker イメージを Sige7 に移す前の 3 つの確認
description: Web サービスは 2 つの ARM64 ボードで開始できますが、同じ画像内のカメラ取得も機能するという意味ではありません。
excerpt: Web サービスは 2 つの ARM64 ボードで開始できますが、同じ画像内のカメラ取得も機能するという意味ではありません。 Raspberry Pi コンテナーの移行をチェックするときは、イメージ アーキテクチャ、ホスト デバイス、およびビジネス データのボリュームを個別にチェックして、問題の境界を明確に特定します。
translation_key: pi-container-arm64-device-access
slug: pi-container-arm64-device-access
lang: ja
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Raspberry Pi コンテナーの移行をチェックするときは、イメージ アーキテクチャ、ホスト デバイス、およびビジネス データのボリュームを個別にチェックして、問題の境界を明確に特定します。

## どのイメージをプルするかを決定します

docker buildx imagetools inspect を使用してイメージ タグに含まれるプラットフォームを表示し、ボード上で実際に実行されているイメージ アーキテクチャを確認します。タグは複数のリストを指す場合があり、異なる時間に更新される場合があります。導入記録には、詳細の概要とホスト システムのバージョンを保持する必要があります。

## アプリケーションが本当に必要とするデバイスのみをマップします

まず、ホスト上の最小限の例でカメラまたはアクセラレータを検証し、次にコンテナに必要なデバイス ノード、共有ライブラリ、およびユーザー グループを確認します。アプリケーションにビデオ ノードが 1 つだけ必要な場合は、これから始めてください。権限を 1 つずつ追加すると、不足している機器、不足しているドライバー インターフェイス、不足しているユーザー空間ライブラリを区別できるようになります。

## 承認のためにビジネス結果を使用する

サービスに固定入力を処理させ、出力を古いデプロイメントと比較し、コンテナーが再構築された後も永続データが存在することを確認します。 HTTP 200 を返すことができるということは、プロセスがリッスンしていることを示すだけであり、ハードウェア パスとデータ ストレージのチェックを置き換えることはできません。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Docker マルチプラットフォーム イメージの手順](https://docs.docker.com/build/building/multi-platform/)
- [Raspberry Pi OS ソフトウェアのドキュメント](https://www.raspberrypi.com/documentation/computers/os.html)

## 関連する記事

- [Raspberry Pi から ArmSoM に移す Python 環境で入れ直す依存パッケージ](/ja/articles/pi-python-venv-native-extensions/)
- [orangepi-build のカスタムイメージでアプリとボード固有の変更を見分ける](/ja/articles/orange-pi-build-board-file-diff/)
