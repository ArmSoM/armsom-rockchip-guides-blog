---
title: Android に rockchip rk30sdk と出たとき、実装された SoC を確認する方法
description: 製品名、Android の SoC プロパティー、デバイスツリー、基板リビジョンを照合します。
excerpt: 製品名、Android の SoC プロパティー、デバイスツリー、基板リビジョンを照合します。
translation_key: rk30sdk-android-model-soc-identity
slug: rk30sdk-android-model-soc-identity
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- rk30sdk
- Device Tree
image: /assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp
social_image: /assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp
social_image_alt: 製品名、動作中のデバイスツリー、実装 BOM で識別を照合する図
---

## 識別情報をそのまま控える

端末情報のモデル名は製品ビルドの設定で決まる場合があります。rk30sdk と出たらモデル、ボードプラットフォーム、ビルド指紋、基板の印字を記録します。新しい Android では ro.soc.model が設定されることもあります。古いイメージで空欄でもチップを特定したことにはなりません。

## 起動中のデバイスツリーを読む

ルートの compatible は通常、個別の基板から汎用の互換名へ並ぶ、ヌル文字区切りの文字列です。読める開発イメージでは実行例で一行ずつ表示できます。ツリーが示すのはファームウェア側の想定であり、移植中には選択を誤る場合もあります。

```bash
adb shell getprop ro.product.model
adb shell getprop ro.board.platform
adb shell getprop ro.soc.model
adb shell getprop ro.build.fingerprint
adb exec-out cat /sys/firmware/devicetree/base/compatible | tr '\000' '\n'
```

![製品名、動作中のデバイスツリー、実装 BOM で識別を照合する図](/assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp)

## 基板資料を確定する

組立品番、PCB の版、BOM から回路図を探し、ツリーと SoC プロパティーに照合します。製品ラベル、ソフトが報告したプラットフォーム、確認した実装部品を別々に記録します。不一致を解決してから対応マニュアルを選びます。

二枚の基板がともに rk30sdk と表示しても、PCB のリビジョンが違えば別々に記録します。システムプロパティとデバイスツリーは同じファームウェアに由来し得るので、各基板の実装部品でも照合します。

## 技術資料と関連記事

- [Android · Build.MODEL / SOC_MODEL](https://developer.android.com/reference/android/os/Build)
- [Linux · Devicetree usage model](https://docs.kernel.org/devicetree/usage-model.html)
- [Rockchip Android 回復開発者ガイド](/ja/articles/248-rockchip-android-recovery/)
