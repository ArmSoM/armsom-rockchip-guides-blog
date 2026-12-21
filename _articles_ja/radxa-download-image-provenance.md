---
title: Radxa と ArmSoM の OS イメージを入手元・チェックサム・基板版で管理する
description: シーンには「前回使用した Debian イメージ」と書かれていますが、通常、再現するのに十分な情報が不足しています。
excerpt: シーンには「前回使用した Debian イメージ」と書かれていますが、通常、再現するのに十分な情報が不足しています。 Radxa 公式ダウンロードを使用する場合でも、ArmSoM リリース イメージを使用する場合でも、ファイル、ソース、ボード タイプ、およびその後の変更を記録する必要があります。ファイル名と日付は、補助検索にのみ適しています。
translation_key: radxa-download-image-provenance
slug: radxa-download-image-provenance
lang: ja
date: '2026-12-03'
author: ArmSoM
category: production
products:
- CM5
tags:
- Radxa
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Radxa 公式ダウンロードを使用する場合でも、ArmSoM リリース イメージを使用する場合でも、ファイル、ソース、ボード タイプ、およびその後の変更を記録する必要があります。ファイル名と日付は、補助検索にのみ適しています。

## 2 レベルの要約を保持する

まず、メーカーが提供するダウンロード ページ、リリース バージョン、検証情報を保存し、次に実際のアーカイブ ファイルの SHA-256 を記録します。圧縮されたパッケージと解凍されたイメージは 2 つのオブジェクトです。どちらがカウントされるかを示す必要があります。自己計算された概要はその後の変更を特定できますが、情報源の信頼性は依然として公開チャネルなどの証拠に依存します。

## 差分を増分レコードとして書き込みます

元のイメージ、アプリケーション インストール パッケージ、ボード レベルのオーバーレイ、およびフィールド パラメータには個別に番号が付けられます。試作担当者がシステム内のファン戦略を手動で調整する場合は、変更内容と対応する承諾を書き留めます。ファイル全体の変更されたコピーが 1 つだけ存在するため、次のバージョンの動作が異なる理由を説明することが困難になります。

## 修理を練習する

メンテナンス担当者に機器番号とこのバージョン テーブルだけを渡し、元のシステムと必要な構成を見つけさせ、それを予備ボードに復元してビジネス セルフテストを完了させます。記録から端末を再構築できることは、「完全に記入された」フォームよりも説得力があります。

## 手持ちの画像のローカルサマリーを生成します

~~~sh
sha256sum ./board-image.img
~~~

board-image.img を実際のファイル名に置き換え、それが圧縮パッケージであるか解凍されたイメージであるかを示します。

## ボードの技術資料

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-cm5) · [CM5 · 製品ページ](https://www.armsom.org/cm5)
- [Radxa ROCK 5B 公式ダウンロードページ](https://docs.radxa.com/en/rock5/rock5b/download)
- [ArmSoM CM5 キャリアボード設計：Raspberry Pi の試作から製品へ](https://blog.armsom.org/ja/articles/019-cm5-carrier-production/)

## 関連する記事

- [Orange Pi の eMMC バックアップから復旧できることを確かめる](/ja/articles/orange-pi-emmc-backup-restorability/)
- [Raspberry Pi のプロジェクトを複数の ArmSoM に展開するときの機器 ID 管理](/ja/articles/pi-golden-image-device-identity/)
