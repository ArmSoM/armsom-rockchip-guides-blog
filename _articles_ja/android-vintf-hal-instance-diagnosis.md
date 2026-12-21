---
title: Android BSP 移植の VINTF 不一致を HAL インスタンス単位で調べる
description: 最初に満たされなかった要求を framework 側の行から端末側の宣言まで追います。
excerpt: 最初に満たされなかった要求を framework 側の行から端末側の宣言まで追います。
translation_key: android-vintf-hal-instance-diagnosis
slug: android-vintf-hal-instance-diagnosis
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- VINTF
- HAL
image: /assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp
social_image: /assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp
social_image_alt: framework 側が要求するインスタンスと端末 manifest が宣言するインスタンスの対応
---

## 名前を省略せずに記録する

system、vendor、ODM のビルド識別子と最初のエラーを保存します。パッケージ、バージョン、インターフェース、インスタンス名を控えます。名前に camera や audio が含まれていても同じサービスとは限りません。VINTF スキーマの版と HAL の版も区別します。

## 要求側から提供側へたどる

framework 互換性マトリックスには端末への要求が記載されます。端末 manifest は適用対象の vendor、ODM、各フラグメントの宣言を集約します。実際の SKU と対象 FCM レベルの最終生成物を比較します。明示的に default が必要なら同じインターフェースの external だけでは足りません。

```bash
adb shell getprop ro.build.fingerprint
adb shell getprop ro.vendor.build.fingerprint
adb shell getprop ro.boot.product.hardware.sku
adb shell ls /vendor/etc/vintf
adb shell ls /odm/etc/vintf
adb shell ls /system/etc/vintf
```

![framework 側が要求するインスタンスと端末 manifest が宣言するインスタンスの対応](/assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp)

## 宣言の次に起動を調べる

system と vendor が対応する組み合わせかを確かめ、そのブランチの VINTF 検査を実行します。一致したサービスも起動に失敗することがあります。実装の同梱、起動ログ、クライアントが要求する名前を順に調べます。

引き継ぎにはマトリクスの要求、統合したマニフェストの該当行、実行時のサービス名を添えます。三つを照合すれば、製品側の宣言、サービス起動、クライアント側の要求のどこを調べるか判断できます。

## 技術資料と関連記事

- [AOSP · VINTF](https://source.android.com/docs/core/architecture/vintf)
- [AOSP · Manifests](https://source.android.com/docs/core/architecture/vintf/objects)
- [AOSP · Matching rules](https://source.android.com/docs/core/architecture/vintf/match-rules)
- [RockchipのAndroid SDKの選択:フルSDK、SSI、GRFの説明](/ja/articles/rockchip-android-sdk-ssi-grf-selection/)
