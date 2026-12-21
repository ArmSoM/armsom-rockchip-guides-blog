---
title: RockchipAndroidのMagiskインストール:パイとQリファレンス
description: 歴史のブートイメージとTWRPインストール手順、ラムディスク構成とSafetyNetソースノートを完了します。
excerpt: 歴史のブートイメージとTWRPインストール手順、ラムディスク構成とSafetyNetソースノートを完了します。
translation_key: 268-rockchip-android-magisk
slug: 268-rockchip-android-magisk
lang: ja
date: '2026-10-30'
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

## スコープと歴史のソース {#scope-and-historical-source}

これは、RockchipAndroid PieとAndroid Qの付属の英語マギスクインストールガイドの完全な技術適応です。 そのカバーはV1.0.1と言いますが、そのリビジョンテーブルはV1.0.2に達します。両方の識別子はソースの不透明度として保持されます。 指示は、歴史あるMagiskManager、Magisk Hide、SafetyNetワークフローを記述します。 それらは現在のインストールの推奨事項ではありません。または、整合性チェックが渡される可能性があることを保証しません。 特定のArmSoMボード、BSPビルド、またはカーネルバージョンが検証されていないため、実際の起動イメージレイアウトとマッチングSDKを最初に確認します。 フラッシュ、ルートインストール、ハードウェアテストは行いません。 中国語PDFが供給されていないため、英語のソーススクリーンショットは4言語で使用されます。

## 1 はじめに {#1-introduction}

ソースは、Android 5.0(API 21)以降をサポートする、AndroidをカスタマイズするためのオープンソースツールキットとしてMagiskを説明します。 ルート、ブートスクリプト、SELinuxパッチ、AVB2.0の削除、dm-verity、および強制暗号化をカバーしています。 システムレスインターフェイスは、実際のパーティションをそのまま残しながらシステムやベンダーの動作を変更します。 歴史テキストは、銀行アプリケーション、企業監視アプリケーション、ゲームアンチチートシステム、Google SafetyNetの完全性チェックから修正を隠すことも説明しています。これは、ソースクレームであり、検証済みの現在機能ではありません。

流出の参照: [Magisk](https://github.com/topjohnwu/Magisk)。

## 2 インストール方法 {#2-installation-methods}

ソースは2つの統合メソッドを提供します。

1. Magisk マネージャーがパッチを当てたブートイメージをフラッシュします。
2. TWRPなどのサードパーティの回復を介してMagisk ZIPをフラッシュします。

## 3 ブートイメージをMagisk Managerでパッチ適用 {#3-flash-a-boot-image-patched-by-magisk-manager}

ソースは、ほとんどのRockchipデバイスが非A / Bであると言う。 Android Pieでは、非A / Bデバイスは、`boot.img`でラムディスクなしでシステムとしてrootを使用しています。 Magisk はブートイメージのラムディスクにファイルを置きますので、そのラムディスクは存在しなければなりません。 Android Qでは、 ramdisk は `boot.img` に戻ります。 A/B-deviceのアレンジを追って、`boot.img`にラムディスクを追加し、cmdlineで`skip_initramfs`をスキップすることができます。

### 3.1 準備 {#31-preparation}

`boot.img`をラムディスクでビルド:`BOOTIMG_SUPPORT_MAGISK`を有効にして、ブートイメージを構築します。 ソースは、ボードコンフィグの位置を`device/rockchip/rk3328/rk3328_box BoardConfig.mk`(スペース付き)として印刷します。このコマンドを解釈する代わりに、実際のファイルパスを確認します。

```make
BOOTIMG_SUPPORT_MAGISK := true
```

```sh
make bootimage
```

Android Q では、このビルド準備手順をスキップします。`boot.img` は既に ramdisk が含まれているためです。 [upstream releases](https://github.com/topjohnwu/Magisk/releases)からMagiskManagerをダウンロードし、この履歴ワークフローにマッチするバージョンを選択します。

### 3.2 インストール {#32-installation}

1. `boot.img`をデバイスにプッシュします。

```sh
adb push path/to/boot.img /storage/emulated/0/Download
```

2. MagiskManager をインストールします。

```sh
adb install /path/to/MagiskManager.apk
```

3. MagiskManager で、**install → Patch Boot Image File** を選択し、ステップ 1 でコピーした `boot.img` を選択します。 MagiskManager は、Magisk ZIP をダウンロードし、自動的に画像をパッチします。
4. パッチを当てた画像をPCに引きます。

```sh
adb pull /storage/emulated/0/Download/boot_patched.img
```

5. AndroidToolsで起動パーティションに`boot_patched.img`をフラッシュします。

ソースノート:

1. パッチブートイメージファイルを選択すると、APKがクラッシュした場合、ソースは、サードパーティのファイルエクスプローラをインストールし、ESファイルエクスプローラファイルマネージャを歴史的な例として与えることを示唆しています。
2. インストール後に adb が利用できなくなった場合は、**Settings → Settings → Magisk Hide** を無効にし、再起動します。
3. MagiskManager をインストールした後、ネットワークに接続します。 ネットワークアクセスがなければ、インストールボタンは図1のように欠落するかもしれません。

![図1. インストールボタンのないMagiskManager。 元のPDF、ページ5。](/docs/rockchip-android-magisk/images/magisk-manager.webp)

図1. インストールボタンのないMagiskManager。 元のPDF、ページ5。

## 4 フラッシュ マグリスクZIP を TWRP で {#4-flash-the-magisk-zip-through-twrp}

### 4.1 準備 {#41-preparation}

- [Rockchip TWRP](https://github.com/rockchip-software/TWRP) ビルドします。
- 上記に示すように、`boot.img` を ramdisk でビルドします。
- `Magisk.zip` を [Magisk releases](https://github.com/topjohnwu/Magisk/releases)からダウンロードします。

### 4.2 インストール {#42-installation}

1. Flash TWRP(`recovery.img`)と`boot.img`(AndroidTool)
2. `Magisk.zip`をデバイスにプッシュします。

```sh
adb push /path/to/Magisk.zip /sdcard/
```

3. 回復に再起動します。

```sh
adb reboot recovery
```

4. インストールする `Magisk.zip` TWRP.
5. デバイスを再起動します。
6. MagiskManager をインストールします。

```sh
adb install /path/to/MagiskManager.apk
```

## 5 SafetyNetチェック — 歴史のソース手順 {#5-safetynet-check--historical-source-procedure}

ソースは、CTSの互換性と基本的完全性にSafetyNetを分割します。 サーバ側のチェックとして、セキュリティの低いデバイス側チェックとして、スプーフィングや基本的完全性を阻害するのが難しいCTSです。 一部のアプリケーションは、基本的完全性のみを使用し、完全なSafetyNetチェックが失敗しても動作する場合があります。 これらの記述は、歴史上の文脈で保持されます。

ソースは、基本の完全性が真であるが、SafetyNetが失敗すると、Googleはデバイスを信頼できないと言います。 提案された救済策は、その理由で、渡るROMにプロパティ値に一致することです `ro.build.fingerprint` 、MagiskHide Props Config モジュールを使用して。 認証の確立や、成功チェックを保証するものではありません。

オリジナルのインストールオプションは、Magisk Manager ダウンロードセクション、またはManager/module サポートスレッドからZIPが**Magisk Manager → Modules**またはTWRPなどの回復を介してインストールされています。 モジュールをインストールして再起動した後、ソースは以下を与えます。

```sh
adb shell
su
props
```

認定されたリストから認証された指紋を選択します。 ソース参照 [MagiskHide SafetyNet ドキュメント](https://www.didgeridoohan.com/magisk/MagiskHideSafetyNet) と [MagiskHidePropsConf](https://github.com/Magisk-Modules-Repo/MagiskHidePropsConf).

ソースノート: 最初に他の統合ルートツールを削除します。

ArmSoMプラットフォームのドキュメント: [docs.ArmSoM.org](https://docs.armsom.org/)。

{% endraw %}
