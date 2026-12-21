---
title: Rockchip Android スタートアップ/シャットダウンアニメーションとサウンド
description: Androidのスタートアップとシャットダウンアニメーションアーカイブ、オーディオフォーマット、フレームタイミング、およびODMパッケージをカスタマイズします。
excerpt: Androidのスタートアップとシャットダウンアニメーションアーカイブ、オーディオフォーマット、フレームタイミング、およびODMパッケージをカスタマイズします。
translation_key: 260-rockchip-android-boot-shutdown-animation
slug: 260-rockchip-android-boot-shutdown-animation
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


出典:RK-SM-YF-202 V1.1、中国/英語の両立。 ドキュメントSDKでAndroid8.1以降に対応。V1.1ではAndroid Qの更新が行われます。 これらは、ArmSoMテストや後続バージョンの確認ではなく、Rockchipの指示です。 コマンドは実行されません。 両スクリーンショットは、中国語UIでバイリンガルPDFで一度に発生します。独立した英語スクリーンショットはありません。 それぞれの言語は、その原文をそのまま保存します。

## 1 概要 {#1-overview}

これにより、Androidの起動音、シャットダウン音、スタートアップアニメーション、シャットダウンアニメーションのカスタマイズがカバーされます。 クイックセットアップでは、§2を参照してください。

## 2 クイックセットアップ {#2-quick-setup}

### 2.1 有効化および無効化 {#21-enable-and-disable}

device/rockchip/common/BoardConfig.mkでは、偽から真にBOOT_SHUTDOWN_ANIMATION_RINGINGを変更します。 コンパイル時にファイルをファームウェアにパッケージ化できます。 false はビルドタイムパッケージが無効になります。

```make
BOOT_SHUTDOWN_ANIMATION_RINGING := true
```

### 2.2 ファイルの場所 {#22-file-locations}

Android7.0以降、アニメーションとサウンドが組み込まれています。 起動/シャットダウンアニメーションをコピーします。それぞれのソースパスに音を含む。 ビルド出力は、$OUT/odm/media/;flash odm.img で、追加材料が効果を発揮します。

| 利用条件 | ソースパス | デバイスパス |
| --- | --- | --- |
| スタートアップ | デバイス/ロックチップ/共通/ブートシュートダウン/ブータニメーション.zip | /odm/media/bootanimation.zip |
| シュトゥダウン | デバイス/ロックチップ/共通/ブートシュートダウン/シュートダウンアニメーション.zip | /odm/media/shutdownanimation.zip |

### 2.3 出力を造ります {#23-build-output}

コンパイルされたメディアは $OUT/odm/media/ の下に配置されます。 Flash odm.img では、アニメーションやサウンドファイルを追加した効果が期待できます。

## 3 ファイル要件 {#3-file-requirements}

スタートアップ音はWAV、シュートダウン音はWAV、OGGでなければなりません。 ディスプレイ解像度に適した色ビットの深さ8と寸法で画像はPNGでなければなりません。

### 3.1 bootanimation.zip ビルド {#31-build-bootanimationzip}

ブートアニメーションは、単一のGIFではなく、個々のPNGフレームのシーケンスです。 パッケージフレームは、ZIPストア(圧縮なし)を使用してbootanimation.zipとして。 desc.txtはANSI形式で保存され、画像サイズ、フレームレート、繰り返しカウントとフォルダ名を指定します。part0は最初のステージのPNGフレームを保持します。part1は2段フレームを保持しています。 アーカイブスクリーンショットには、part2も含まれていますが、記述例はpart0/part1のみを定義します。

![資料アーカイブ:バイリンガルソースの中国語UI](/assets/localized/figures/en/59ec24ec427c389cfaac.webp)

資料のアーカイブ:バイリンガルソースの中国語UI - 元のソース図、PDFページ7(BILINGUAL)。

```text
480 427 30
p 1 0 part0
p 0 10 part1
```

Line1 は width480,height427,30 フレーム/秒 を意味します。 各行はマーカー、繰り返しカウント、フレームの持続時間とディレクトリで一時停止です。 ソースはマーカーpが必要です。 Repeat0 は、そのステージの無限の繰り返しを意味します。 thus は、一時停止0で繰り返す、part1 は一時停止10 で無期限に繰り返されます。 一方フレームの at30fps lasts1/30s≈33.3ms、従ってpause10 は333ms について表します。 アニメーションプロセスのスリープを一時停止中、システム初期化のためのCPU時間を残す。 ソースノートは、起動速度を低下させるが、外観に影響を与えることができます。

連続アニメーションシーケンスを用意し、ターゲットパネルに合わせてフレームをサイズ変更し、例えば0000.png,0001.pngなどのシーケンシャル名でPNGをエクスポートします。 パート0/part1のフレームを置き、desc.txtを合わせて下さい。 ソーススクリーンショットは、番号付きPNGファイルを示しています。

![連続したPNGフレーム(ZIP設定ダイアログではなく)](/docs/rockchip-android-boot-shutdown-animation/images/zip-store.webp)

順次 PNG フレーム (ZIP 設定ダイアログではなく) - 元のソース図、PDF ページ 9 (BILINGUAL)。

最後にbootanimation.zip:アーカイブ形式はZIPでなければならず、メソッドはストアでなければなりません。また、記述されたシステムが読み込むことはできません。 オリジナルアニメーションを成功させた後に置き換えます。 中国語のテキストは、bootanimation.zipパーミッション755をさらに必要としています。この文を省略するパラレル英語パラグラフです。 中国語の要件を保ち、対象SDKの認証を行います。

{% endraw %}
