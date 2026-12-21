---
title: orangepi-build のカスタムイメージでアプリとボード固有の変更を見分ける
description: 大量生産されたイメージの多くは、開発ボード上の項目ごとに変更されます。
excerpt: 大量生産されたイメージの多くは、開発ボード上の項目ごとに変更されます。 Orange Pi から ArmSoM に移行する準備をするときは、まず変更が行われた場所を見つけます。ユーザー、サービス、ビジネス パッケージ、およびデフォルト構成は多くの場合再利用できますが、ブート チェーン、デバイス ツリー、カーネル パッチはターゲット ボードに応じて個別に処理する必要があります。
translation_key: orange-pi-build-board-file-diff
slug: orange-pi-build-board-file-diff
lang: ja
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Orange Pi から ArmSoM に移行する準備をするときは、まず変更が行われた場所を見つけます。ユーザー、サービス、ビジネス パッケージ、およびデフォルト構成は多くの場合再利用できますが、ブート チェーン、デバイス ツリー、カーネル パッチはターゲット ボードに応じて個別に処理する必要があります。

## 基板レベルの構成から整理する

まず、元のビルド ウェアハウスにあるこのモデルのボードレベルの構成を読み取り、バインドされたカーネル ブランチとデバイス ツリーを記録します。次に、追加したソフトウェア パッケージ、サービス ファイル、ルール、ビジネス リソースをリストします。上流のオリジナル バージョンとカスタマイズされたバージョンの違いを比較することで、口頭での引き継ぎでは見逃された変更を見つけることができます。

## クリーンなシステムで再インストールします

ビジネス層の変更のみがターゲット ボードの公式イメージに展開されます。サービスは開始できるが、ペリフェラルを開けない場合は、デバイス パス、アクセス許可、またはカーネル サポートにフォールバックする必要があります。システム ディスク全体を直接移植するよりも、どの変更が実際にアプリケーションの前提条件であるかを確認する方が簡単です。

## 再構築可能なマテリアルのアーカイブ

上流の提出番号、ソフトウェア パッケージのバージョン、イメージ検証値、および独自のインストール手順を保存します。別の空のカードでこれらのマテリアルから使用可能な環境を生成し、実際に必要なボードレベルの変更をそれぞれの製品ブランチに分類します。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Orange Pi公式システム構築倉庫](https://github.com/orangepi-xunlong/orangepi-build)
- [Orange Pi 5 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## 関連する記事

- [Radxa rsetup で有効にしたハードウェア設定を ArmSoM で再現する](/ja/articles/radxa-rsetup-overlay-equivalent/)
- [Radxa と ArmSoM の OS イメージを入手元・チェックサム・基板版で管理する](/ja/articles/radxa-download-image-provenance/)
