---
title: ArmSoM に書き込む前に Armbian イメージの SHA-256 と署名を確認する
description: 圧縮ファイルの内容と署名元を確かめてからイメージライターに渡します。
excerpt: 圧縮ファイルの内容と署名元を確かめてからイメージライターに渡します。
translation_key: armbian-image-sha-signature-before-flashing
slug: armbian-image-sha-signature-before-flashing
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- Armbian
- SHA-256
- OpenPGP
image: /assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp
social_image: /assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp
social_image_alt: 圧縮イメージに対してハッシュと分離署名をそれぞれ検証する流れ
---

## 検証対象をそろえる

Armbian のダウンロードページでボード型番、カーネル系列、リリースを合わせます。同じ配布項目の .img.xz、.sha、.asc を一つのディレクトリーに置きます。一覧が圧縮ファイルを指している場合は展開前に計算します。展開後のハッシュは異なります。

## 二つの結果を読み分ける

Linux の実行例を実際のファイル名に置き換えます。チェックサムは一覧に記載されたファイルを検査し、GnuPG は公開鍵で署名を検証します。鍵の完全なフィンガープリントを Armbian の公式手順と照合します。出所不明のミラーが添えたハッシュだけでは配布者を特定できません。

```bash
image='Armbian_EXAMPLE.img.xz'
sha256sum -c "$image.sha"
gpg --verify "$image.asc" "$image"
```

![圧縮イメージに対してハッシュと分離署名をそれぞれ検証する流れ](/assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp)

## 不一致を処理する

ファイルが見つからなければ名前、作業場所、版を確認します。名前が正しくハッシュが違う場合は同じ配布項目を取得し直します。ファイル名、ハッシュ、指紋、日付を記録しましょう。書き込み後の読み戻し検証は媒体を確認する別の工程です。

ハッシュが一致しても、GnuPG が `No public key` と表示した段階では配布元の確認は済んでいません。公式手順に従って鍵を入手し、フィンガープリントを照合してから、同じ圧縮ファイルで再検証します。

## 技術資料と関連記事

- [Armbian · Choosing an image](https://docs.armbian.com/getting-started/choosing-an-image/)
- [GnuPG · Verifying signatures](https://gnupg.org/documentation/manuals/gnupg24/gpg.1.html)
- [ArmSoM × Armbian：イメージ選択から最初の Linux プロジェクトへ](/ja/articles/armsom-armbian-getting-started/)
