---
title: Rockchip非A / B OTA:Android 13からAndroid 14
description: 完全な非A/B OTAのデータ/keymasterのパッチ、造りのステップ、改善履歴の枝および仕切りの両立性の条件。
excerpt: 完全な非A/B OTAのデータ/keymasterのパッチ、造りのステップ、改善履歴の枝および仕切りの両立性の条件。
translation_key: 251-rockchip-ota-android13-to14
slug: 251-rockchip-ota-android13-to14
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

ArmSoMプラットフォーム参照:中国語の文書RK-KF-YF-788 V1.0.0から非A / B Android 13→14 OTA手順を完了します。 そのスコープは、RK3326/RK3399/RK356x/RK3588/RK3562およびカーネル 5.10 と 6.10 をリストします。 6.10 は、黙って 6.1 に変更されません。 これは任意のArmSoMボードを認証しません。 実際のボード、Android BSP、パーティション、セキュリティ設定をチェックしてください。ハードウェア検証は行われていません。 中国語のみのソースが利用可能です。 技術的なイラストは含まなかった。表とパッチは編集可能である。

> リスク: ソースパッチは、ユーザデータとデバッグ設定を消去し、SELinux の保護が弱まっています。 これらは、実行されたコマンドではなく、ソース例です。 データをバックアップし、ターゲットSDKを独立して見直し、それらを生産構成として扱うことはありません。

| ソース SoCs | ソースカーネル |
| --- | --- |
| RK3326/RK3399/RK356x/RK3588/RK3562 | 5.10, 6.10 |

## 1. . プロフィール {#1-overview}

このガイドでは、RockchipのAndroid 13.0非A / BシステムをOTAを介してAndroid 14.0非A / Bシステムにアップグレードすることについて説明します。

## 2. . アンドロイド14.0パッチ {#2-android-140-patches}

### 2.1 データパーティションとキーマスター {#21-data-partition-and-keymaster}

(1)メジャーバージョンのアップグレード後、ソースは、Androidが起動しないように、複雑な互換性の問題を回避するために、`data`を拭くことを強くお勧めします。 Android 14 SDK `build/make` リポジトリに以下の参照パッチを適用すると、アップグレード後に自動的に `data` を消去します。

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

(2) アップグレード後に`data`を保持するため:

. . セクション3でアップグレードを実行する Androidメインインターフェイスが正常に起動したら、bをスキップします。 それ以外の場合はbに従ってください。

. . 下記のソースダウンロードで`userdata_patches`から該当するパッチを入手し、対応するAndroid 14 SDKリポジトリにそれらを適用します。 正確な使用のために、そのディレクトリに`README.txt`に従ってください。

ソースダウンロード: [パッチ](https://pan.baidu.com/s/1HcH1QbUE4mAJplV5KoP-1w)、抽出コード`0nsa`。 現状の可用性は統一されています。ダウンロードまたは実行されたものは何もありません。

重要: これらのパッチは、既存のAndroid 13デバイスをAndroid 14にアップグレードするプロジェクトのみです。 新しいAndroid 14デバイスでは使用しないでください。

## 3. . アンドロイド13.0をAndroid 14.0にアップグレード {#3-upgrading-android-130-to-android-140}

RockchipAndroid 14.0プラットフォームで一致するOTAパッケージを生成し、RockchipAndroid 13.0デバイスにコピーして、通常のOTAアップグレードを実行します。 セクション4で注意を読んでください。

1. たとえば、`lunch rk3588_t-userdebug` または `lunch rk3568_t-userdebug` などの Android 13→14 `lunch` ターゲットを選択します。 対応するランチプロジェクトディレクトリは、通常、Android 13 SDK からコピーできます。
2. 通常のシステムを構築する: uboot とカーネルをコンパイルし、ランチを実行し、ソースコマンドを使用します。

```shell
make clean && make –j32 && make dist -j32 && ./mkimage.sh ota
```

最初の`–j32`は、ソースに非ASCIIダッシュが含まれているため、トレーサビリティのために保持されます。実行前に実際のオプションを確認してください。 直接コピーが機能する保証ではありません。

3. パッケージをステップ2から取り出し、`update.zip`に名前を付けます。
4. マッチングする`update.zip`をAndroid 13デバイスに置き、アップグレードします。

**アップグレード履歴:**

(1) 現在のAndroid 13.0が`Rockchip_Developer_Guide_OTA_from_Android12_to_Android13_CN`を使用してAndroid 12.0からアップグレードされた場合、さらに14.0にアップグレードすると、`Rockchip_Developer_Guide_OTA_from_Android12_to_Android14_CN`が次いでいます。`lunch rk3568_s-userdebug`や`lunch rk3588_s-userdebug`などの14.0ツリーでAndroid 12.0ランチターゲットを選択し、通常ビルドし、パッケージのスペルを`upddate.zip`をその段落が「Android 14.0デバイス」と呼び出すことで、アップグレードします。

(2) Android 13.0 が `Rockchip_Developer_Guide_OTA_from_Android11_to_Android13_CN` を使用して Android 11.0 から来た場合は、`Rockchip_Developer_Guide_OTA_from_Android11_to_Android14_CN` に従ってください。`lunch rk3568_r-userdebug` などの 14.0 ツリーで Android 11.0 ランチ ターゲットを選択し、通常ビルドし、その段落が「Android 14.0 デバイス」をアップグレードするために呼び出すものに対してソース スペル `upddate.zip` を配置します。

編集ノート: `upddate.zip` は、メインの手順で `update.zip` と競合します。, 「Android 14.0 デバイス」は、事前アップグレードされた Android 13.0 コンテキストと競合します。. ソースのディスクレパンチェは保持されます。実際のファイル名とターゲットデバイスを確認します。

## 4. . プレカテオン {#4-precautions}

1. 検証/デバッグのために、ソースは、Android 13.0/14.0などの各Androidプラットフォームで`userdebug`を要求し、次の変数で。 製造用に直接採用しない。

```make
BOARD_SELINUX_ENFORCING := false
```

2. OTAの前に、`parameter`の仕切りテーブルが一致していることを確認してください。 13.0→14.0 の場合、14.0 ファームウェアは 13.0 と同じ `parameter.txt` を使用する必要があります。
3. `fstab.rk30board` などの `fstab` で、データファイルシステムと暗号化のマッチングを図っています。 13.0→14.0 では、14.0 データファイルシステムと暗号化は 13.0 にマッチしなければなりません。
4. ファームウェア自体がOTAの前に動作していることを検証します。 13.0→14.0 では、`RKDevTool` などのツールで 14.0 ファームウェアをフラッシュし、通常の起動とすべての機能の正しい動作を確認します。

オフィシャル・背景:[AOSP 非A/B OTA](https://source.android.com/docs/core/ota/nonab)。 本リファレンスでは、現在のSDKに対して、ソースRockchipパッチを検証しません。

{% endraw %}
