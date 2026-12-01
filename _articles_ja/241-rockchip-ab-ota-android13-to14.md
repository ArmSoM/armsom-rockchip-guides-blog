---
title: RockchipA / B OTA:Android 13からAndroid 14アップグレードガイド
description: 'Rockchip A/B OTA: Android 13 から Android 14 アップグレードガイド — A/B、仮想 A/B、BSP、キーマスター、ユーザーデータ'
excerpt: RockchipA / B OTA:Android 13からAndroid 14アップグレードガイド
translation_key: 241-rockchip-ab-ota-android13-to14
slug: 241-rockchip-ab-ota-android13-to14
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

# RockchipA / B OTA:Android 13からAndroid 14アップグレードガイド

中国のソースRK-KF-YF-787 V1.0.0に基づくArmSoMプラットフォームの参照。 その製品表は、RK3326/RK3399/RK356x/RK3588/RK3562およびカーネル 5.10/6.10 をリストします。 これらの元の値は、すべてのチップ/カーネルの組み合わせまたはArmSoMボードのサポートを確立しません。 実際のAndroid BSP、ランチターゲット、A/Bモード、パーティション、暗号化を確認します。 ハードウェア検証は行いません。

フラッシュとセキュリティ設定は、認定開発デバイスとバックアップが必要です。 ソース userdebug/SELinux の設定は、リファレンスのデバッグ、セキュリティの推奨を生成しないものです。 コマンドが実行されなかったり、ダウンロードしたパッチがインストールされていない。

| ソースにリストされているチップ | カーネルのバージョンは、ソースにリストされています |
| --- | --- |
| RK3326/RK3399/RK356x/RK3588/RK3562 | 5.10, 6.10 |

## 1. . プロフィール {#1-overview}

このドキュメントでは、RockchipのAndroid 13.0 A / BからAndroid 14.0 A / BへのOTA移行について説明します。

## 2. . アンドロイド14.0パッチ {#2-android-140-patches}

### 2.1 A/B の設定 {#21-ab-configuration}

プロジェクトBoardConfig.mkでA/Bを有効にします。 Android 14 は、Android 13 A/B の設定にマッチしなければなりません。Android 13 で仮想 A/B が有効になっていなかった場合は、Android 14 では有効にしないでください。 A/B 参照構成:

```text
-BOARD_USES_AB_IMAGE := false
+BOARD_USES_AB_IMAGE := true
 BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
```

バーチャル A/B の参照構成:

```text
-BOARD_USES_AB_IMAGE := false
-BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false
+BOARD_USES_AB_IMAGE := true
+BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
```

### 2.2 データとキーマスター {#22-data-and-keymaster}

. . 最初にチャプター3に従う。 Android が更新後にメイン画面に到達したら、b を無視します。そうしないと b に従ってください。

. . 下記のリンクからuserdata_patchesディレクトリからパッチを取得し、対応するAndroid 14 SDKリポジトリにそれらを適用します。 使用法はディレクトリREADME.txtで記述されます。

リンク: https://pan.baidu.com/s/1HcH1QbUE4mAJplV5KoP-1w;アクセス コード: `0nsa`。

既存のAndroid 13デバイスをAndroid 14にアップグレードするプロジェクトのみ。 新しく開発されたAndroid 14デバイス用のパッチを使用しないでください。

## 3. . アンドロイド13.0をAndroid 14.0にアップグレード {#3-upgrading-android-130-to-android-140}

RockchipAndroid 14.0でOTAパッケージを生成し、RockchipAndroid 13.0デバイスに置き、通常のOTAアップデートを実行します。 最初に章4の注意を読んでください。

1. `lunch rk3588_t-userdebug`や`lunch rk3568_t-userdebug`などの13.0〜14.0マイグレーション用のランチターゲットを選択します。 プロジェクトのディレクトリは、通常、Android 13 SDK から直接コピーできます。

2. uboot とカーネルを正常にビルドし、ランチを実行し、このソースビルドコマンドを使用します。

```text
make clean && make –j32 && make dist -j32 && ./mkimage_ab.sh ota
```

3. ステップ2 update.zipからパッケージ名をつけます。
4. Android 13 デバイスにインストールして更新します。

注1: 現在のAndroid 13が`Rockchip_Developer_Guide_AB_System_OTA_from_Android12_to_Android13_CN`を介してAndroid 12から来た場合は、次の移行のために`Rockchip_Developer_Guide_AB_System_OTA_from_Android12_to_Android14_CN`に従ってください。 Android 14 SDKでは、`lunch rk3568_s-userdebug`や`lunch rk3588_s-userdebug`などの元のAndroid 12ランチターゲットを選択し、正常にビルドします。 ソースは、`upddate.zip`を「Android 14.0デバイス」に置くと言います。 つまり、update.zip とファイル名が競合し、デバイスバージョンは更新前の Android 13 と競合します。 ご使用前に、これらの矛盾を保存し、確認します。

注2: Android 13が`Rockchip_Developer_Guide_AB_System_OTA_from_Android11_to_Android13_CN`経由でAndroid 11から来た場合は、`Rockchip_Developer_Guide_AB_System_OTA_from_Android11_to_Android14_CN`に従ってください。 オリジナルのAndroid 11ランチターゲットをAndroid 14 SDKで選択します。`lunch rk3568_r-userdebug`などの通常ビルドを行います。 ソースは、再び名前 `upddate.zip` と “Android 14.0 デバイス”; 同じ矛盾は、検証が必要です.

## 4. . プレカテオン {#4-precautions}

1. 検証とデバッグのために、Android 13.0 や 14.0 などの各 Android プラットフォームで userdebug ビルドを使用し、`BOARD_SELINUX_ENFORCING := false` を設定します。 ソーステストの設定は、生産セキュリティの推奨事項ではありません。

2. OTAの前に、`parameter.txt`のパーティションテーブルが同一であることを確認します。 13.0から14.0までの移行には、ビルドされた14.0ファームウェアは13.0と同じ`parameter.txt`を使用する必要があります。

3. OTAの前に、`fstab.rk30board`などのfstabのデータファイルシステムと暗号化モードが一致しなければなりません。 13.0から14.0までの移行には、14.0のファームウェアは13.0のデータファイルシステムと暗号化モードを保持する必要があります。

4. ファームウェア自体がOTAの前に動作していることを検証します。 13.0から14.0までの移行のために、RKDevToolなどのツールを使用してビルドされた14.0ファームウェアをフラッシュし、すべての機能の通常の起動と正しい操作を確認します。

## 編集とソースのメモ {#editorial-and-source-notes}

完全な中国語のテキストを翻訳する英語、ロシア語、ドイツ語のマッチングなし。 技術的な図が存在しません。製品表のスコープは上記に保持されます。 ノンテクニカルカバー、聴衆および修正は省略されます。 ソース`–j32`はU + 2013を使用し、無声に書き換えられていない、保持されている、;実行前に確認します。 `upddate.zip`と`update.zip`の矛盾は明示的です。 ソースに由来するリンクやコードをダウンロードし、検証されていない。

カーネル6.0.10と表示されている製品表は、6.1を意味すると推測されていない。 第3章では、現在のAndroid 13にもかかわらず、歴史的なアップグレード対象デバイスAndroid 14を呼び出します。すべての言語は、この競合を明らかにします。 古いデバイスA/B と仮想A/Bモードを保存します。 新規デバイスと最終ページ-5検証条件のパッチに対するエンド・オブ・ページ-4制限が保持されます。

[Rockchip](https://www.rock-chips.com/)・[ArmSoM](https://docs.armsom.org/)・[AOSP OTA](https://source.android.com/docs/core/ota/tools)・[AOSP A/B](https://source.android.com/docs/core/ota/ab)

{% endraw %}
