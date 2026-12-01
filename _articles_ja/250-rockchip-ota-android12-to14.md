---
title: Rockchipアンドロイド12〜Android 14 OTAアップグレードガイド
description: Rockchipアンドロイド12〜Android 14 OTAアップグレードガイド — RK3588 / RK356x / RK3399、BSP、パラメータ、fstab、ユーザーデータ
excerpt: Rockchipアンドロイド12〜Android 14 OTAアップグレードガイド
translation_key: 250-rockchip-ota-android12-to14
slug: 250-rockchip-ota-android12-to14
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
- RK3588
- RK356x
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchipアンドロイド12〜Android 14 OTAアップグレードガイド

ArmSoMプラットフォームリファレンスは、中国ソースRK-KF-YF-796 V1.0.0に基づいており、Android 12から14への非AB OTA移行をカバーしています。 製品表は、RK3326/RK3399/RK356x/RK3588 とカーネル 6.1/5.10/4.19 をリストします。 どのArmSoMボードでも、チップ/カーネルの組み合わせや直接アップグレードのサポートをサポートするためのサポートは確立していません。 実際のAndroid BSP、ランチターゲット、パーティション、暗号化、デバイス適応を確認してください。 ハードウェア検証は行いません。

警告: ソースには、FRP の無効化、SELinux のデバッグ設定、自動消去するパッチが含まれます。 認定デバイスに対する管理された開発のみを評価し、生産セキュリティを個別に検証し、データをバックアップします。 コマンドが実行されなかったり、ダウンロードしたパッチがインストールされていない。

| ソースにリストされているチップ | カーネルのバージョンは、ソースにリストされています |
| --- | --- |
| RK3326/RK3399/RK356x/RK3588 | 6.1, 5.10, 4.19 |

## 1. . プロフィール {#1-overview}

このドキュメントでは、Rockchip Android 12.0 から Android 14.0 への移行について説明しています。

## 2. . アンドロイド14.0パッチ {#2-android-140-patches}

下記のパッチをAndroid 14.0 SDKに適用する。 ソースは、https://pan.baidu.com/s/1IIvpiRiy6dTJ6R6Uf2ZSrQですべてのパッチを提供します。アクセスコード:`vgp7`;アーカイブパスワード:`rk12to14JDY39`。

### 2.1 RK3588 {#21-rk3588}

1. `device/rockchip/common`では、`jdy_device_rockchip_common_device.diff`と`jdy_device_rockchip_common_manifests.diff`を適用します。
2. `build/make`では、`jdy_build_make.diff`を適用します。
3. RK3588では、Android 14がデフォルトでFRPを有効化するソースの状態は、Android 12が動作しない状態です。 Android 12プロジェクトにマッチする際は、そのプロジェクトが実際にこの設定を使用する場合にのみFRPを無効にします。既存のプロジェクト構成は権限を付与します。

```diff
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

### 2.2 RK356X {#22-rk356x}

1. `device/rockchip/common`では、`jdy_device_rockchip_common_device.diff`と`jdy_device_rockchip_common_manifests.diff`を適用します。
2. `build/make`では、`jdy_build_make.diff`を適用します。
3. rk3568 では、`device/rockchip/rk356x` に `0001-Add-rk3568_s.patch` を適用します。

rk3566 では、`device/rockchip/rk356x` に `0002-Add-rk3566_s.patch` を適用します。

rk3566のGoの変形については、`device/rockchip/rk356x`で`0003-Add-rk3566_sgo.patch`を適用します。 `device/rockchip/rk356x/AndroidProducts.mk` に適切なエントリを追加してください。 rk3568 の例は次のとおりです。

```diff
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

4. RK356X の場合、Android 14 がデフォルトで FRP を有効化しているような状態のソースは、Android 12 が動作しない状態でも同様です。 実際のAndroid 12プロジェクト構成にマッチします。 FRPを分解する必要がある場合は、`device/rockchip/rk356x/XXX`の`BoardConfig.mk`に該当する`BUILD_WITH_GOOGLE_FRP := false`をセットしてください。

```diff
+BUILD_WITH_GOOGLE_FRP := false
```

FRPが無効にする必要がある場合は、`packages/apps/Settings`の`jdy_packages_apps_Settings.diff`も適用します。

### 2.3 RK3399のような他の破片、 {#23-other-chips-such-as-rk3399}

1. `device/rockchip/common`では、`jdy_device_rockchip_common_device.diff`と`jdy_device_rockchip_common_manifests.diff`を適用します。
2. `build/make`では、`jdy_build_make.diff`を適用します。
3. 対応するAndroid 12プロジェクトランチエントリーをAndroid 12 SDKから`rk3399_Android12`、`rk3568_s`、`rk3588_s`などのAndroid 14 SDKにコピーします。
4. ソースは、Android 14がデフォルトでFRPを有効にしている状態です。Android 12は使用していません。 必要に応じて、FRP を無効にして、実際の Android 12 の設定に合わせます。 ソースは、この参照パッチを使用します。

```diff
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

## 3. . アンドロイド12.0をAndroid 14.0にアップグレード {#3-upgrading-android-120-to-android-140}

以下に、RockchipAndroid 14.0プラットフォームでOTAパッケージを生成し、RockchipAndroid 12.0デバイスに配置し、通常のOTAアップデートを実行します。 セクション4を読む, 注意, 最初に (ソースは誤って「3」を参照します. 注意)。

1. `rk3568_s`や`rk3588_s`などの12.0から14.0までの移行のためのランチターゲットを選択します。 プロジェクトのディレクトリは、通常、Android 12 SDK から直接コピーできます。

2. 通常のシステムを構築:ubootとカーネルをビルドし、ランチを実行し、次のソースコマンドを実行します。

```text
make clean && make –j32 && make dist -j32 && ./mkimage.sh ota
```

3. ステップ2で生成された更新パッケージを取り、`update.zip`に名前を付けます。

4. 対応する`update.zip`をAndroid 12デバイスに置き、更新します。

注: 現在のAndroid 12.0のインストールが`Rockchip_Developer_Guide_OTA_from_Android11_to_Android12_CN`を使用してAndroid 11.0からアップグレードされた場合、さらにAndroid 14.0への移行は`Rockchip_Developer_Guide_OTA_from_Android11_to_Android14_CN`に続きます。`rk3399_Android11`などのAndroid 14.0 SDKでAndroid 11.0ランチターゲットを選択し、正常にビルドし、その結果をAndroid 12.0デバイスにパッケージに入れます。 ソースは、`update.zip`とは異なり、ここにこのパッケージ`upddate.zip`をスペルします。実際のファイル名を確認してください。

## 4. . プレカテオン {#4-precautions}

1. 検証とデバッグのために、Android 12.0 や 14.0 などの各 Android プラットフォームで userdebug ビルドを使用し、`BOARD_SELINUX_ENFORCING := false` を設定します。 ソーステストの設定は、生産セキュリティの推奨事項ではありません。

2. OTAの前に、`parameter`のパーティションテーブルが同一であることを確認します。 12.0から14.0までの移行には、ビルドした14.0ファームウェアは、12.0と同じ`parameter`を使用する必要があります。

3. OTAの前に、`fstab.rk30board`などのfstabのデータファイルシステムと暗号化モードが一致しなければなりません。 12.0から14.0までの移行には、ビルドされた14.0ファームウェアは12.0データファイルシステムと暗号化モードを保持する必要があります。

4. ファームウェア自体がOTAの前に動作していることを検証します。 12.0から14.0までの移行のために、RKDevToolなどのツールを使用してビルドされた14.0ファームウェアをフラッシュし、通常のブートとすべての機能の正しい操作を確認します。

5. データとキーマスター

(1)メジャーバージョンのアップグレード後、Androidが起動しないように、複雑な互換性の問題を回避するために、ソースはデータを消去することを強く推奨します。 Android 14 SDK `build/make`リポジトリの次の参照パッチは、更新後に自動的にデータを消去します。 **ユーザデータを破壊し、使用前に承認をバックアップして取得します**

```diff
diff --git a/tools/releasetools/ota_from_target_files.py b/tools/releasetools/ota_from_target_files.py
index d1b935845f..a3f2e28af0 100755
--- a/tools/releasetools/ota_from_target_files.py
+++ b/tools/releasetools/ota_from_target_files.py
@@ -279,7 +279,7 @@ logger = logging.getLogger(__name__)
 OPTIONS = ota_utils.OPTIONS
 OPTIONS.verify = False
 OPTIONS.patch_threshold = 0.95
-OPTIONS.wipe_user_data = False
+OPTIONS.wipe_user_data = True
 OPTIONS.extra_script = None
 OPTIONS.worker_threads = multiprocessing.cpu_count() // 2
 if OPTIONS.worker_threads == 0:
@@ -1498,14 +1498,15 @@ def main(argv):
   else:
     OPTIONS.info_dict = ParseInfoDict(args[0])

-  if OPTIONS.wipe_user_data:
+  '''if OPTIONS.wipe_user_data:
     if not OPTIONS.vabc_downgrade:
       logger.info("Detected downgrade/datawipe OTA."
                   "When wiping userdata, VABC OTA makes the user "
                   "wait in recovery mode for merge to finish. Disable VABC by "
                   "default. If you really want to do VABC downgrade, pass "
                   "--vabc_downgrade")
-      OPTIONS.disable_vabc = True
+      OPTIONS.disable_vabc = True'''
+  if OPTIONS.downgrade:
     # We should only allow downgrading incrementals (as opposed to full).
     # Otherwise the device may go back from arbitrary build with this full
     # OTA package.
```

(2) 更新後にデータを保存する必要がある場合

. . セクション3を最初にフォローします。 Android が更新後にメイン画面に到達すると、項目 b を無視します。そうしないとそれに従ってください。

. . https://pan.baidu.com/s/1kugy2rNZWu9w-aAG6qlRtA (アクセスコード`jset`) の `userdata_patches` ディレクトリから関連するパッチを取得し、対応する Android 14 SDK リポジトリにそれらを適用します。 利用手順については、`userdata_patches/README.txt` をご覧ください。

**これらのパッチは、既存のAndroid 12デバイスをAndroid 14にアップグレードするプロジェクトのみに適用されます。新しいAndroid 14デバイスを開発する際に使用しないでください。**

## 編集とソースのメモ {#editorial-and-source-notes}

- 中国語のテクニカルボディから英語、ロシア語、ドイツ語を翻訳する、英語PDFが提供されていません。 技術的な数字はありません。 上記に商品表のスコープが保持されます。
- PDFページの4～7章は、全て保存されます。ページ8は空白です。 ノンテクニカルカバー材、聴衆およびリビジョン履歴は省略されます。 新しいAndroid 14デバイス上のuserdataパッチを使用するための最終制限は、ページの最後の行から復元されます。 7
- ソースビルドコマンドは、ASCII hyphen ではなく、`–j32` (U+2013) を使用します。 ソーステキストとして保持されます。実行前に確認し、それをブラインドしてコピーしません。 ビジュアルにラップされた最初の差分行が結合されます。他のコードパラメータは変更されません。
- セクション3は「3」に誤ってポイントを指しています。 注意」; これはセクション4です。 `upddate.zip`は`update.zip`と競合し、検証されたファイル名として扱われません。
- セクション2.3は、パスフレーズを繰り返し、RK3588の例を再使用します。 RK3399への直接的な適用性は証明しません。 リンクをダウンロードし、アクセスコードとPDFのパスワードが生成されたアーカイブをダウンロードして、ダウンロードまたは検証されていない。ローカル資格情報ではありません。

[Rockchip](https://www.rock-chips.com/)・[ArmSoM](https://docs.armsom.org/)・[AOSP OTA](https://source.android.com/docs/core/ota/tools)・[AOSP A/B](https://source.android.com/docs/core/ota/ab)

{% endraw %}
