---
title: RockchipのAndroidパフォーマンスモード構成
description: package_performance.xmlパッケージ名を設定し、完全なビルドアウトプットの指示とソースodm/oem.imgの矛盾で値を有効にします。
excerpt: package_performance.xmlパッケージ名を設定し、完全なビルドアウトプットの指示とソースodm/oem.imgの矛盾で値を有効にします。
translation_key: 259-rockchip-android-performance-mode
slug: 259-rockchip-android-performance-mode
lang: ja
date: '2026-10-26'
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

バイリンガル文書RK-SM-YF-204 V1.1に基づくArmSoMプラットフォームの参照。 ソースは、Android 8.1以降、V1.1がAndroid Q用に更新された状態です。これは、すべての新しいリリースやArmSoMボードに対する保証をサポートしていない、歴史的なSDKスコープです。 検証済みボード、SoC、カーネルバージョンを指定していません。 実際のAndroid BSPが`package_performance.xml`を実装しているかどうかを確認してください。 ハードウェア、電源、性能試験は行いません。特定のアプリケーションに対するモードは測定結果ではありません。 ソースには技術的なイラストはありません。設定コードはコピー可能です。

## 1. . プロフィール {#1-overview}

この文書では、Antututuなどの特定のアプリケーションの性能を加速し、改善する方法について説明します。

## 2. . クイックスタート方式 {#2-quick-start-method}

### 2.1 有効化および無効化 {#21-enable-and-disable}

`package_performance.xml` を `device/rockchip/rk3xxx/` で構成し、パフォーマンスモードをノードに要求するパッケージ名を追加します。 ソースは、パッケージ名を取得するには、次のコマンドフォームを与えます。 `file_path.apk`は、ソースプレースホルダーです。使用前に実際のパスを確認してください。

```shell
aapt dump badging (file_path.apk)
```

ソースは、中国と英語のプレースホルダーテンプレートと同じくらいのものです。 このエディションは、英語の原文を使用する; 記述値が展開できないパラメーター:

```xml
<app package="the package name" mode="whether to enable the speedup, 1 means enable, 0 means disable"/>
```

`package`をアプリケーションパッケージ名に設定します。 `mode="1"`は加速および`mode="0"`がそれを無効にすることを可能にします。 ソースは、Antutuを例として使用します。

```xml
<app package="com.antutu.ABenchMark" mode="1"/>
<app package="com.antutu.benchmark.full" mode="1"/>
```

コンパイル時にファームウェアイメージにファイルがパッケージされます。

### 2.2 コンパイル結果 {#22-compiling-result}

コンパイル後、設定ファイルは`odm`パーティション(`$OUT/odm/etc/`)に出力されます。 ソース言語は、設定が有効になるように、それを追加した後、`oem.img`をフラッシュするように指示します。

> 編集の問題: `odm` パスと `oem.img` ファイル名の共存者の両方のソース言語で; 後者は、`odm.img` にサイレント変更されません。 ターゲットSDK包装規則と実際のパーティションマッピングを確認します。 書き込みしない

ツールの公式背景: [Android SDKビルドツール](https://developer.android.com/tools/releases/build-tools) これは、Rockchip BSPのパフォーマンスモードの実装や有効性を検証しません。

{% endraw %}
