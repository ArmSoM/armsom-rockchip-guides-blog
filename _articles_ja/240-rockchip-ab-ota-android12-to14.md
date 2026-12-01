---
title: RockchipA / B OTA:Android 12からAndroid 14アップグレードガイド
description: RockchipA / B OTA:Android 12からAndroid 14アップグレードガイド - A / B、バーチャルA / B、BSP、キーマスター、ユーザーデータ
excerpt: RockchipA / B OTA:Android 12からAndroid 14アップグレードガイド
translation_key: 240-rockchip-ab-ota-android12-to14
slug: 240-rockchip-ab-ota-android12-to14
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- Rockchip
- ArmSoM
- アンドロイド
- OTA
- A/B
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipA / B OTA:Android 12からAndroid 14アップグレードガイド

中国のソースRK-KF-YF-795 V1.0.0に基づくArmSoMプラットフォームの参照。 その製品表は、RK3326/RK3399/RK356x/RK3588 とカーネル6.1/5.10/4.9 をリストします。これらの元の値は、すべてのチップ/カーネルの組み合わせまたはArmSoMボードのサポートを確立しません。 実際のAndroid BSP、ランチターゲット、A/Bモード、パーティション、暗号化を確認します。 ハードウェア検証は行いません。

フラッシュとセキュリティ設定は、認定開発デバイスとバックアップが必要です。 ソース userdebug/SELinux の設定は、リファレンスのデバッグ、セキュリティの推奨を生成しないものです。 コマンドが実行されなかったり、ダウンロードしたパッチがインストールされていない。

| ソースにリストされているチップ | カーネルのバージョンは、ソースにリストされています |
| --- | --- |
| RK3326/RK3399/RK356x/RK3588 | 6.1, 5.10, 4.9 |

## 1. . プロフィール {#1-overview}

このドキュメントでは、RockchipのAndroid 12.0 A/BからAndroid 14.0 A/BへのOTA移行について説明します。

## 2. . アンドロイド14.0パッチ {#2-android-140-patches}

下記のパッチをAndroid 14.0 SDKに適用する。 ソースは、https://pan.baidu.com/s/1IIvpiRiy6dTJ6R6Uf2ZSrQですべてのパッチを提供します。アクセスコード:`vgp7`;アーカイブパスワード:`rk12to14JDY39`。

### 2.1 RK3588 {#21-rk3588}

1. `device/rockchip/common`では、`jdy_device_rockchip_common_device.diff`と`jdy_device_rockchip_common_manifests.diff`を適用します。
2. `build/make`では、`jdy_build_make.diff`を適用します。
3. RK3588では、Android 14がデフォルトでFRPを有効化するソースの状態は、Android 12が動作しない状態です。 Android 12プロジェクトにマッチする際は、そのプロジェクトが実際にこの設定を使用する場合にのみFRPを無効にします。既存のプロジェクト構成は権限を付与します。

```text
diff --git a/rk3588_s/BoardConfig.mk b/rk3588_s/BoardConfig.mk
index a1c5c20..64afecc 100644
--- a/rk3588_s/BoardConfig.mk
+++ b/rk3588_s/BoardConfig.mk
@@ -37,3 +37,5 @@ PRODUCT_KERNEL_DTS := rk3588-evb1-lp4-v10
 BOARD_GSENSOR_MXC6655XA_SUPPORT := true
 BOARD_CAMERA_SUPPORT_EXT := true
 BOARD_HS_ETHERNET := true
+
+BUILD_WITH_GOOGLE_FRP := false
```

FRPが無効にする必要がある場合は、`packages/apps/Settings`の`jdy_packages_apps_Settings.diff`も適用します。

(4) `device/rockchip/rk3588` で対応する A/B の設定を有効にします。元の Android 12 プロジェクトと一致しなければなりません。 ソース例:

```text
-BOARD_USES_AB_IMAGE := false
-BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
```

### 2.2 RK356X {#22-rk356x}

1. `device/rockchip/common`では、`jdy_device_rockchip_common_device.diff`と`jdy_device_rockchip_common_manifests.diff`を適用します。
2. `build/make`では、`jdy_build_make.diff`を適用します。
3. rk3568 では、`device/rockchip/rk356x` に `0001-Add-rk3568_s.patch` を適用します。

rk3566 では、`device/rockchip/rk356x` に `0002-Add-rk3566_s.patch` を適用します。

rk3566のGoの変形については、`device/rockchip/rk356x`で`0003-Add-rk3566_sgo.patch`を適用します。 `device/rockchip/rk356x/AndroidProducts.mk` に適切なエントリを追加してください。 rk3568 の例は次のとおりです。

```text
diff --git a/AndroidProducts.mk b/AndroidProducts.mk
index 70af8e4..eaa4c50 100644
--- a/AndroidProducts.mk
+++ b/AndroidProducts.mk
@@ -15,11 +15,14 @@
 #

 PRODUCT_MAKEFILES := \
+        $(LOCAL_DIR)/rk3568_s/rk3568_s.mk \
         $(LOCAL_DIR)/rk3566_tgo/rk3566_tgo.mk \
         $(LOCAL_DIR)/rk3566_t/rk3566_t.mk \
         $(LOCAL_DIR)/rk3568_t/rk3568_t.mk

 COMMON_LUNCH_CHOICES := \
+    rk3568_s-userdebug \
+    rk3568_s-user \
     rk3566_tgo-userdebug \
     rk3566_tgo-user \
     rk3566_t-userdebug \
```

(4) このソース段落は、Android 13 SDK がデフォルトで FRP を有効としていると述べています。ただし、Android 12 は使用できません。実際の Android 12 プロジェクトにマッチします。 必要に応じて`BUILD_WITH_GOOGLE_FRP := false`で`device/rockchip/rk356x/XXX/BoardConfig.mk`を設定してください。 「Android 13」は、ドキュメントのAndroid 14ターゲットと競合し、検証のために保持されます。

```text
+BUILD_WITH_GOOGLE_FRP := false
```

FRPが無効にする必要がある場合は、`packages/apps/Settings`の`jdy_packages_apps_Settings.diff`も適用します。

(5) `device/rockchip/rk356x/XXX` で対応する A/B の設定を有効にします。元の Android 12 プロジェクトと一致する必要があります。 ソース例:

```text
-BOARD_USES_AB_IMAGE := false
-BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
```

### 2.3 RK3399のような他の破片、 {#23-other-chips-such-as-rk3399}

1. `device/rockchip/common`では、`jdy_device_rockchip_common_device.diff`と`jdy_device_rockchip_common_manifests.diff`を適用します。
2. `build/make`では、`jdy_build_make.diff`を適用します。
3. 対応するAndroid 12プロジェクトランチエントリーをAndroid 12 SDKから`rk3399_Android12`、`rk3568_s`、`rk3588_s`などのAndroid 14 SDKにコピーします。
4. ソースは、Android 14がデフォルトでFRPを有効にしている状態です。Android 12は使用していません。 必要に応じて、FRP を無効にして、実際の Android 12 の設定に合わせます。 ソースは、この参照パッチを使用します。

```text
diff --git a/rk3588_s/BoardConfig.mk b/rk3588_s/BoardConfig.mk
index a1c5c20..64afecc 100644
--- a/rk3588_s/BoardConfig.mk
+++ b/rk3588_s/BoardConfig.mk
@@ -37,3 +37,5 @@ PRODUCT_KERNEL_DTS := rk3588-evb1-lp4-v10
 BOARD_GSENSOR_MXC6655XA_SUPPORT := true
 BOARD_CAMERA_SUPPORT_EXT := true
 BOARD_HS_ETHERNET := true
+
+BUILD_WITH_GOOGLE_FRP := false
```

FRPが無効にする必要がある場合は、`packages/apps/Settings`の`jdy_packages_apps_Settings.diff`も適用します。

(4) `device/rockchip/rk3588` で対応する A/B の設定を有効にします。元の Android 12 プロジェクトと一致しなければなりません。 ソース例:

```text
-BOARD_USES_AB_IMAGE := false
-BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
```

## 3. . アンドロイド12.0をAndroid 14.0にアップグレード {#3-upgrading-android-120-to-android-140}

以下に、RockchipAndroid 14.0プラットフォームでOTAパッケージを生成し、RockchipAndroid 12.0デバイスに配置し、通常のOTAアップデートを実行します。 セクション4を読む, 注意, 最初に (ソースは誤って「3」を参照します. 注意)。

1. `rk3568_s`や`rk3588_s`などの12.0から14.0までの移行のためのランチターゲットを選択します。 プロジェクトのディレクトリは、通常、Android 12 SDK から直接コピーできます。

2. 通常のシステムを構築:ubootとカーネルをビルドし、ランチを実行し、次のソースコマンドを実行します。

```text
make clean && make –j32 && make dist -j32 && ./mkimage_ab.sh ota
```

3. ステップ2で生成された更新パッケージを取り、`update.zip`に名前を付けます。

4. 対応する`update.zip`をAndroid 12デバイスに置き、更新します。

注: 現在のAndroid 12.0のインストールが`Rockchip_Developer_Guide_AB_System_OTA_from_Android11_to_Android12_CN`を使用してAndroid 11.0からアップグレードされた場合、さらにAndroid 14.0への移行は`Rockchip_Developer_Guide_AB_System_OTA_from_Android11_to_Android14_CN`に続きます。`rk3399_Android11`などのAndroid 14.0 SDKでAndroid 11.0ランチターゲットを選択し、正常にビルドし、その結果をAndroid 12.0デバイスにパッケージに入れます。 ソースは、`update.zip`とは異なり、ここにこのパッケージ`upddate.zip`をスペルします。実際のファイル名を確認してください。

## 4. . プレカテオン {#4-precautions}

1. 検証とデバッグのために、Android 12.0 や 14.0 などの各 Android プラットフォームで userdebug ビルドを使用し、`BOARD_SELINUX_ENFORCING := false` を設定します。 ソーステストの設定は、生産セキュリティの推奨事項ではありません。

2. OTAの前に、`parameter`のパーティションテーブルが同一であることを確認します。 12.0から14.0までの移行には、ビルドした14.0ファームウェアは、12.0と同じ`parameter`を使用する必要があります。

3. OTAの前に、`fstab.rk30board`などのfstabのデータファイルシステムと暗号化モードが一致しなければなりません。 12.0から14.0までの移行には、ビルドされた14.0ファームウェアは12.0データファイルシステムと暗号化モードを保持する必要があります。

4. ファームウェア自体がOTAの前に動作していることを検証します。 12.0から14.0までの移行のために、RKDevToolなどのツールを使用してビルドされた14.0ファームウェアをフラッシュし、通常のブートとすべての機能の正しい操作を確認します。

5. データとキーマスター

. . セクション3を最初にフォローします。 Android が更新後にメイン画面に到達すると、項目 b を無視します。そうしないとそれに従ってください。

. . https://pan.baidu.com/s/1kugy2rNZWu9w-aAG6qlRtA (アクセスコード`jset`) の `userdata_patches` ディレクトリから関連するパッチを取得し、対応する Android 14 SDK リポジトリにそれらを適用します。 利用手順については、`userdata_patches/README.txt` をご覧ください。

**これらのパッチは、既存のAndroid 12デバイスをAndroid 14にアップグレードするプロジェクトのみに適用されます。新しいAndroid 14デバイスを開発する際に使用しないでください。**

## 編集とソースのメモ {#editorial-and-source-notes}

完全な中国語のテキストを翻訳する英語、ロシア語、ドイツ語のマッチングなし。 技術的な図が存在しません。製品表のスコープは上記に保持されます。 ノンテクニカルカバー、聴衆および修正は省略されます。 ソース`–j32`はU + 2013を使用し、無声に書き換えられていない、保持されている、;実行前に確認します。 `upddate.zip`と`update.zip`の矛盾は明示的です。 ソースに由来するリンクやコードをダウンロードし、検証されていない。

セクション2.2はAndroid 13のデフォルトFRPがAndroid 14のトピックにもかかわらず述べています。 セクション 2.3 は rk3588 パスを使用し、項目を繰り返す (4) を使用します。 ソース参照 3. 注意」は、チャプター4を意味します。 これらの問題は保持されます。 rk3588 の設定は、rk3399 で変更されていない有効と仮定されていません。 カーネル4.9は4.19に静かに変更されません。 A/B のソースには、非AB ガイドからの自動データワイプパッチが含まれていません。 どれも混在しません。

[Rockchip](https://www.rock-chips.com/)・[ArmSoM](https://docs.armsom.org/)・[AOSP OTA](https://source.android.com/docs/core/ota/tools)・[AOSP A/B](https://source.android.com/docs/core/ota/ab)

{% endraw %}
