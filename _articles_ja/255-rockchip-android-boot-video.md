---
title: RockchipAndroidブートビデオ
description: Rockchip Android のブートビデオファイル、再生時間、ボリューム、起動遅延の設定。
excerpt: Rockchip Android のブートビデオファイル、再生時間、ボリューム、起動遅延の設定。
translation_key: 255-rockchip-android-boot-video
slug: 255-rockchip-android-boot-video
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


ソース:RK-SM-YF-505 V1.0.0、中国語。 この文書 RockchipSDKブートビデオ操作、カスタマイズ、使用、ArmSoMテストや、より新しいSDKサポートではなく。 コマンドは実行されません。 中国語の元帳、英語のソースは付属していません。

## 1 概要 {#1-overview}

このガイドでは、Android の起動ビデオの動作原理、カスタマイズ、使用について説明します。 クイックセットアップのために、チャプター3に進みます。

## 2 ブートビデオ操作 {#2-boot-video-operation}

素早く使うためには、§3を参照してください。 ネイティブブートアニメーションは、bootvideoの再生/コントロールで拡張されます。 もう一つの重要な変更は、オーディオサービスでブートビデオオーディオを処理し、安定したボリュームを維持します。 元のフローチャートは、次の2つの画像オブジェクトに分割され、連続して表示されます。

![bootvideo フロー,上部](/docs/rockchip-android-boot-video/images/bootvideo-flow.webp)

Bootvideo の流れ,上部 - 元のソース図; PDF ページ 6 (CN).

![Bootvideo の流れ,継続](/docs/rockchip-android-boot-video/images/audio-flow.webp)

Bootvideo の流れ,継続 - 元のソース図; PDF ページ 6 (CN).

## 3 使用法 {#3-usage}

### 3.1 有効化および無効化 {#31-enable-and-disable}

説明 RKSDK は、既にブートビデオを統合しています。 device/rockchip/common/BoardConfig.mk:true でマクロを追加することで、偽の無効化が可能になります。 設定を一つ選択し、両方ではなく、設定を選択します。

```make
BOOT_VIDEO_ENABLE ?= true
```

```make
BOOT_VIDEO_ENABLE ?= false
```

### 3.2 ビデオファイルの場所 {#32-video-file-location}

準備された bootanimation.ts をデバイス/ロックチップ/common/bootvideo/bootanimation.ts で配置します。 デフォルトコードは、このファイル名を認識します。他のサポートされているフォーマットは、変換なしでbootanimation.tsに名前を変更することがあります。 変更はコーデックのサポートを行わない。 コピーをシステムパーティションのメディアディレクトリに作成します。 ソーススクリーンショットは、次の出力を表示します。

### 3.3 出力をビルドする {#33-build-output}

成功したビルドコピーbootanimation.tsをシステムパーティションのメディアディレクトリにコピーします。 ソーススクリーンショットは、このRK3328 BOX出力パスを示しています。

```text
out/target/product/rk3328_box/system/media/bootanimation.ts
```

![出力を造ります](/docs/rockchip-android-boot-video/images/installed-file.webp)

出力をビルド - 元のソース図、PDFページ7(CN)。

### 3.4 ビデオ要件 {#34-video-requirements}

原則、箱のローカル メディア センター アプリで正常に再生する任意のビデオが適しています。 ブートは高い負荷、howeverの下の多くのサービスを始めます、従って物質的な一致の破片の機能を選び、ハードウェア装飾可能なフォーマットを好む。 推奨最大:RK3328 / RK3228H 1080p; RK322x / RK312x 720p。

### 3.5 プロパティ制御 {#35-property-controls}

| プロパティ | 値と行動 |
| --- | --- |
| persist.sys.bootvideo.enable は、 | で真;偽りのオフ |
| persist.sys.bootvideo.showtime は、 | -2 デフォルト:read ビデオの長さと完全に再生します。 -1:no タイマー;システム終了リクエストですぐに停止します。 正の整数:秒、例えば20 plays20s はビデオがより早く終わる場合最後のフレームを保持します。 このモードでは&gt;0である必要があります。above120は120秒でキャップされます。 |
| パーシスト.sys.bootvideo.vol | 1～100;最大100 |
| persist.sys.bootvideo.delaytime は、 | デバッグ再生遅延 ≥0秒;5 平均 5s |

## 4 Q&A {#4-qa}

ソースは「追加する」と言います。Q&Aが提供されていません。

{% endraw %}
