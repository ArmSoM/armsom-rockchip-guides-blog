---
title: "64 ビット専用の RK3668 に Android APK を移す前に、ネイティブコードを調べる"
description: "RK3668 REL02 の仕様に合わせて、JNI ライブラリ、ABI 別の分割 APK、同梱実行ファイルを棚卸しします。"
excerpt: "RK3668 REL02 の仕様に合わせて、JNI ライブラリ、ABI 別の分割 APK、同梱実行ファイルを棚卸しします。"
translation_key: "rk3668-64-bit-apk-audit"
slug: "rk3668-64-bit-apk-audit"
lang: "ja"
date: "2026-12-08"
author: "ArmSoM"
category: "android"
products: []
tags: ["RK3668", "Android", "APK", "arm64-v8a"]
image: "/assets/rk3668-rel02/en/page-4.webp"
social_image: "/assets/rk3668-rel02/en/page-4.webp"
social_image_alt: "RK3668 REL02 に記載された CPU 構成とアプリケーション対応"
---

Android アプリが非公開のカメラ SDK を使うなら、早めに供給元に `arm64-v8a` 版の有無を確認します。Rockchip の RK3668 Application REL02 は 64 ビット専用のプラットフォームを示しています。Java や Kotlin の画面を再ビルドしても、同梱の 32 ビットライブラリや補助プログラムは変換されません。 [Rockchip RK3668 Application REL02](https://blog.armsom.org/downloads/rk3668/RK3668-SoC-Application-REL02-20261009.pdf)


![RK3668 REL02 に記載された CPU 構成とアプリケーション対応](/assets/rk3668-rel02/en/page-4.webp)

## 実際に配布するパッケージを調べる

`unzip` のある開発機で、リリース APK 内のネイティブライブラリを一覧にします。

```bash
unzip -Z1 app-release.apk | grep -E '^lib/[^/]+/[^/]+\.so$' | sort
```

`lib/armeabi-v7a/` と `lib/arm64-v8a/` をライブラリ名ごとに比較します。自社の JNI ラッパーには両方あってカメラ SDK には前者しかない場合は、SDK を独立した移行課題として記録します。一覧が空なら配布方式を確認します。App Bundle ではベース APK のほかに ABI 別の分割 APK が配信されることがあります。アセットから展開する実行ファイルや製品イメージに同梱したプログラムも対象です。 [Android 公式 64 ビット移行ガイド](https://developer.android.com/google/play/requirements/64-bit)

## ELF と依存ライブラリを確認する

展開したディレクトリで実際のファイル名に置き換えて `readelf -h lib/arm64-v8a/libcamera.so` を実行し、`ELF64` と `AArch64` を確認します。`readelf -d` で `NEEDED` に列挙された共有ライブラリを調べます。アプリ独自のものとシステム提供のものは梱包方法と参照範囲が異なるため分けて記録します。64 ビットのラッパーでも依存先がなければロードできません。

## SDK をロードする機能まで動かす

機能ごとにライブラリ、供給元の版、ABI、合格とする操作を一行にまとめます。バーコードならカメラを開き既知のラベルを読み取ります。ホーム画面を表示しただけでは SDK がロードされないことがあります。64 ビット専用 Android 環境で先に梱包不備を洗い出し、HAL、カメラ、アクセラレーター関連は対象 RK3668 と BSP が利用できる段階で再試験します。結果には使用機材とビルドを併記します。 [ArmSoM の RK3668 解説](/ja/articles/rk3668-application-guide-rel02/)
