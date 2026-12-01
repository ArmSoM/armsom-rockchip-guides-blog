---
title: RockchipAndroidアプリケーションプレインストール
description: RockchipAndroidアプリケーションプレインストール
excerpt: RockchipAndroidアプリケーションプレインストール
translation_key: 254-rockchip-android-application-preinstallation
slug: 254-rockchip-android-application-preinstallation
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- Rockchip
- ArmSoM
- アンドロイド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipAndroidアプリケーションプレインストール

完全な技術的なページ 6–7 バイリンガル RK-SM-YF-203 V1.2. 技術的なスコープは、Android 8.1以降で、Android Qアップデートで: ターゲットBSP検証が必要な歴史的ソーススコープ。 中国語/英語はそれぞれのテキストに従い、抽出-照合された英語の間隔を修復します。ロシア語/ドイツ語は完全な翻訳です。 技術的なイメージ/テーブルは存在しません。 カバーの日付、免責者、連絡先、聴衆および修正履歴は削除されます。 コマンド、フラッシュ、ハードウェアテストは行いません。

監査: インストールの動作、ディレクトリと出力ディレクトリは、元の順序で残っています。ページ分割対応が加わります。 ソーススクリプトパスが供給されていないので、どれも推測しません。 ソースは、odm/odm.img と $OUT/oem をペアリングします。これを保持し、ターゲット SDK を確認します。 システムの制限とネイティブ mk の統合リファレンスは残っています。 書き込みはデータを消去する可能性があります:許可されたデバイスを使用して、画像をバックアップおよび検証します。 この文書は、サードパーティのAPKの再配布の権利を付与しません。

<!-- source:bilingual p6 unit:0 -->

## 1 概要 {#1-overview}

<!-- source:bilingual p6 unit:1 -->

アンドロイドアプリケーションプリインストールは、メーカーの要件に応じて製品を構成するときに、Androidにサードパーティのアプリケーションを用意しました。

<!-- source:bilingual p6 unit:2 -->

プレインストールには以下が含まれます:

<!-- source:bilingual p6 unit:3 -->

1. アンインストールできないアプリケーションをインストールします。

<!-- source:bilingual p6 unit:4 -->

2. 永久にアンインストールできるアプリケーションをインストールします。

<!-- source:bilingual p6 unit:5 -->

3. 工場出荷時再インストール後に自動的に復元されるアプリケーションをインストールします。

<!-- source:bilingual p6 unit:6 -->

## 2 機能により指示が可能 {#2-function-enable-instruction}

<!-- source:bilingual p6 unit:7 -->

### 2.1 構成および使用法 {#21-configuration-and-usage}

<!-- source:bilingual p6 unit:8 -->

ソースの後、デバイス/ロックチップ/ rk3126c/ などの対応する対象ディレクトリを見つけるには、次のコマンドを入力します。

<!-- source:bilingual p6 unit:9 -->

```text
get_build_var TARGET_DEVICE_DIR
```

<!-- source:bilingual p6 unit:10 -->

対象ディレクトリには3つのフォルダーが含まれています。

<!-- source:bilingual p6 unit:11 -->

```text
1. preinstall
2. preinstall_del_forever
3. preinstall_del
```

<!-- source:bilingual p6 unit:12 -->

それぞれ、概要の型に対応します。 適切なフォルダにアプリケーションを置く。 プリファー英語APKファイル名とスペースを回避します。

<!-- source:bilingual p6 unit:13 -->

成功すると、対応するフォルダーは $OUT/oem で生成されます。

<!-- source:bilingual p6 unit:14 -->

```text
1. bundled_persist-app
2. bundled_uninstall_gone-app
3. bundled_uninstall_back-app
```

<!-- source:bilingual p6 unit:15 -->

これらは、概要で説明するタイプにも対応します。

<!-- source:bilingual p7 unit:16 -->

書き込みした後、システムは自動的に対応するディレクトリにこれらのアプリケーションをインストールします。

<!-- source:bilingual p7 unit:17 -->

Note: systemuid によるアプリケーションのプリインストールはサポートされていません。 ネイティブのAndroidメソッドを使用してmkファイルを書きます。vendor/rockchip/common/apps/RkDeviceTest/の下の統合を参照してください。

<!-- source:bilingual p7 unit:18 -->

### 2.2 コンパイル結果 {#22-compiling-result}

<!-- source:bilingual p7 unit:19 -->

コンパイル後、設定ファイルはodmのパーティション($OUT/oem/)に出力されます。 それらを追加した後、odm.imgがそれらに効果を取るために点滅していることを確認してください。

{% endraw %}
