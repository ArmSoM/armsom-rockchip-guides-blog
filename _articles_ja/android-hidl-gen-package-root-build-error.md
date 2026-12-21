---
title: Rockchip Android のビルドで hidl-gen が探しているファイルを特定する
description: ログ末尾に「hidl-gen compilation failed check above errors」と出たら、失敗したコマンドの -r と完全修飾名から検索先を復元します。
excerpt: ログ末尾に「hidl-gen compilation failed check above errors」と出たら、失敗したコマンドの -r と完全修飾名から検索先を復元します。
translation_key: android-hidl-gen-package-root-build-error
slug: android-hidl-gen-package-root-build-error
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- HIDL
- Rockchip
image: /assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp
social_image: /assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp
social_image_alt: パッケージルートとバージョンから ICapture.hal の場所を求めます。
---

## 失敗した処理に絞る

HIDL を使う Rockchip Android のブランチでは、並列ビルドの出力が混在します。FAILED に続く生成物を探し、その `hidl-gen` 呼び出しの最初の診断を読みます。パッケージ名、バージョン、行番号、すべての -r を控えます。

## 名前をパスに変換する

架空の例で `vendor.demo.camera@1.0::ICapture` に `-r vendor.demo:vendor/demo/interfaces` が指定されています。`vendor.demo` を右側のディレクトリに置き換え、camera、1.0、`ICapture.hal` をつなぎます。実際のパスに読み替え、ソースツリーのルートで宣言を確認します。

![パッケージルートとバージョンから ICapture.hal の場所を求めます。](/assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp)

*パッケージルートとバージョンから ICapture.hal の場所を求めます。*

```bash
grep -nE -C 3 'hidl-gen|ERROR:|FAILED:' build.log
grep -nE '^[[:space:]]*(package|import)[[:space:]]' \
  vendor/demo/interfaces/camera/1.0/ICapture.hal
```

## 検索エラーとハッシュの不一致を切り分ける

ファイルがあれば大文字小文字と package 宣言を照合します。import 先で失敗したら、依存先のパッケージルートで同じ確認をします。固定済みのハッシュが違えば、インターフェースと `current.txt` をリリースブランチと比較します。

camera/1.1 しかないのに camera/1.0 が要求される場合、1.0 を参照する import を探し、製品のマニフェストと照合します。1.1 のフォルダー名を変えても旧版の宣言や仕様は復元できません。

**`current.txt` にハッシュを追記してもよいですか？**

まず互換性を確認します。公開済みのインターフェースを非互換に変更する場合は新しいバージョンが必要です。単純な追記ではブランチの混在を見逃します。

## 技術資料と関連記事

- [Rockchip Android GMS の設定、認証テスト、トラブルシューティング](/ja/articles/265-rockchip-android-gms-configuration/)
- [AOSP · Interfaces and packages](https://source.android.com/docs/core/architecture/hidl/interfaces)
- [AOSP · Interface hashing](https://source.android.com/docs/core/architecture/hidl/hashing)
