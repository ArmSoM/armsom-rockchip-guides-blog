---
title: Rockchip Android 回復開発者ガイド
description: RockchipのAndroidの回復開発者ガイド — OTA、update.img、rkLoader、RKUpdateService、V1.2.0
excerpt: Rockchip Android 回復開発者ガイド
translation_key: 248-rockchip-android-recovery
slug: 248-rockchip-android-recovery
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- Rockchip
- ArmSoM
- アンドロイド
- 回復
- OTA
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android 回復開発者ガイド

ArmSoMプラットフォームのリファレンス。 ソース RK-YH-YF-209 V1.2.0 ターゲット Rockchip アンドロイド >= 12、主に非ABシステム。 その製品表は、RK3326/RK3399/RK356x/RK3588とカーネル4.19/5.10をリストします。 本体は、Android 14のデルタパッケージコマンドを追加します。 一般的なBSPタグを指定しないので、ArmSoMボードの全てのサポートは不可です。 ターゲットAndroid BSP、パーティション、ブートローダ、署名キーとカーネルの設定を検証して、適応前に確認します。 ハードウェア検証は行いません。 書き込み、工場出荷時リセット、更新メディア作成はデータを消去する場合があります。バックアップとターゲットを確認します。 ここには、このコマンドの実行は行いません。

| ソースにリストされているチップ | カーネルのバージョンは、ソースにリストされています |
| --- | --- |
| RK3326/RK3399/RK356x/RK3588 | 4.19, 5.10 |

## 1. . プロフィール {#1-overview}

このガイドでは、RockchipのAndroid >= 12.用のRockchipの回復について説明します。 回復モードは、内部デバイスデータまたはシステムを変更できます。新しいAndroidシステムをインストールし、既存のシステムをバックアップまたは更新したり、工場出荷時の設定を復元したりできます。 主に非ABシステムをカバーしています。 ABシステムでは、Rockchip_Developer_Guide_Android_AB_System_Upgrading_CN を参照してください。

## 2. . OTAパッケージの構築 {#2-building-ota-packages}

AB 機能は、ソースのRockchip Android プラットフォームでデフォルトで無効化されます。 Android、U-BOOT、カーネルDTSの設定が必要です。 Rockchip_Developer_Guide_Android_AB_System_Upgrading_CNを参照してください。 主にAB以外のシステムに懸念する。

### 2.1 OTA導入 {#21-ota-introduction}

OTA(Air上)は、標準的なAndroidソフトウェア更新機構です。 ローカルまたはネットワーク上のフルアップデート(パッケージを完成)と増分更新(デルタパッケージ)をサポート。

### 2.2 フルパッケージの作成 {#22-creating-a-full-package}

OTA(Air上)は、標準的なAndroidソフトウェア更新機構です。 ローカルまたはネットワーク上のフルアップデート(パッケージを完成)と増分更新(デルタパッケージ)をサポート。 コマンドのビルド: 

```text
非AB时：
make installclean && make -j16 && make dist -j16 && ./mkimage.sh ota
AB时：
make installclean && make -j16 && make dist -j16 && ./mkimage_ab.sh ota
```

あるいは:

```text
非AB时：
build.sh –AUCKuop
AB时：
build.sh -ABUCKuop
```

OTAパッケージ rkxxxx-ota-eng.root.zip は、out/target/product/rkxxxx/ で生成されます。 update.zip の名前を変更し、T カードまたは内部フラッシュにコピーして更新します。 各Androidプラットフォームは、build.shも使用できます。 -oオプションは、ソース例のbuild.sh –AUCKuopのように含めます。

ファームウェアは、./mkimage.sh ota を使用して、ブートとカーネルを一緒にパッケージ化する必要があります。カーネルは、別途フラッシュする必要はありません。 別のパッケージ化された生産ファームウェアは、デルタの更新が要求されていない限り、その後のデルタの更新に影響を与えます。 ./build.shでupdate.imgを包む場合、./build.sh -ou、ちょうど./build.sh -u。

### 2.3 デルタパッケージの作成 {#23-creating-a-delta-package}

デルタOTAパッケージには違いが限られているため、小さいものもあります。 オンラインOTAに主に使われますが、ローカルTカードの更新にも対応しています。 特別な手動ビルドプロセスが必要です。

(1)ファームウェアv1を解放し、フルパッケージを下記のように作成して下さい:

```text
非AB时：
make installclean && make -j16 && make dist -j16 && ./mkimage.sh ota
AB时：
make installclean && make -j16 && make dist -j16 && ./mkimage_ab.sh ota
```

あるいは:

```text
非AB时：
build.sh –AUCKuop
AB时：
build.sh -ABUCKuop
```

(2) 保存/target/product/rkxxxx/obj/packAGING/target_files_intermediates/rkxxx-target_files-eng.xxx.zip として rkxxxx-target_files-v1.zip, ベース対象ファイルパッケージ v1. デバイスをフラッシュします。 ファームウェア 生成されたロックデフで生成されたステップ1で; これは不可欠です。

(3) カーネルまたはAndroidコードの変更、v2 のリリース、およびパッケージのフルパッケージの作成

```text
make installclean && make -j16 && make otapackage -j16
```

あるいは:

```text
非AB时：
build.sh –AUCKuop
AB时：
build.sh -ABUCKuop
```

(4) 保存/target/product/rkxxxx/obj/packAGING/target_files_intermediates/rkxxx-target_files-eng.xxx.zip として rkxxxx-target_files-v2.zip, v2 のベースパッケージ.

(5) たとえば、v1-to-v2 デルタパッケージを生成します。

```text
./build/tools/releasetools/ota_from_target_files -v -i ./rockdev/v1/rk3588_t-target_files-eng.jdy.zip --block -p ./out/host/linux-x86  ./rockdev/v2/rk3588_t-target_files-eng.jdy.zip  ./rockdev/v1v2.zip
```

アンドロイド13はpython3が必要です:

```text
python3 ./build/tools/releasetools/ota_from_target_files -v -i ./rockdev/v1/rk3588_t-target_files-eng.jdy.zip --block -p ./out/host/linux-x86 ./rockdev/v2/rk3588_t-target_files-eng.jdy.zip  ./rockdev/v1v2.zip
```

アンドロイド >= 14の場合:

```text
out/host/linux-x86/bin/ota_from_target_files -v -i ./rockdev/V1/rk3588_u-target_files-eng.jdy.zip  --block -p ./out/host/linux-x86 ./rockdev/V2/rk3588_u-target_files-eng.jdy.zip  ./rockdev/v1v2.zip
```

デルタパッケージコマンドの構文:

- ota_from_target_files:パッケージジェネレーター。
- -v -i:比較に使用する以前のターゲットファイル。
- --block: OTAの更新をブロック ベースの。
- -p: ホストビルド環境。
- -k:包装のキー。 Android 13 は、デバイス/ロックチップ/common/security/testkey のデフォルトで、他の Android プラットフォームは、ビルド/作成/ターゲット/製品/セキュリティ/テストキーにデフォルトで設定します。
- 次の位置引数: 新規ターゲットファイル。
- 最終的な位置引数:出力OTAのデルタのパッケージ。

### 2.4 重要なノート {#24-important-notes}

完全な更新パッケージと対象ファイルパッケージは異なります。 デルタパッケージは、2つのバージョンのターゲットファイルパッケージを比較します。 そのため、全てのファームウェアリリースは、obj の対象となるファイルパッケージ、完全なアップデートパッケージ、および ./mkimage.sh ota が生成するすべての画像を保持しなければなりません。

## 3. . rkLoaderの更新 {#3-updating-rkloader}

OTAは通常、rkloaderの更新を必要としません。 必要に応じて、ローダーを$(TARGET_DEVICE_DIR)/ota/loaderでRKLoader.binとして更新(書き込みツールによって使用されるミニローダー)に置きます。 OTAパッケージには、これが含まれます。 $(TARGET_DEVICE_DIR)を決定するために、SDKのルートでソースbuild/envsetup.shとランチxxxを実行し、その後、get_build_var TARGET_DEVICE_DIR。

## 4. . 回復で直接update.imgの更新 {#4-updating-updateimg-directly-in-recovery}

通常のupdate.imgはツールによって点滅します。 回復内でインストールするには、アプリケーションロジックの適切な点でRockchipリカバリーdo_rk_mode_updateインターフェイスを呼び出します。 USB の貯蔵の update.img のために、最初に USB 装置が、あなた自身かを取付けられていることを保障して下さい:

```text
prksdboot->ensure_usb_mounted();
```

do_rk_mode_update の update.img の事例使用は USB ストレージに:

```text
+ auto ui = device->GetUI();
+ InstallResult result = INSTALL_SUCCESS;

+ prksdboot->sdboot_set_bSDBoot(false);
+ prksdboot->sdboot_set_bUsbBoot(true);
+ /*FileName是相对于U盘根目录的路径，比如update.img位于U盘根目录abc子目录下，则设置
FileName为“/abc/update.img”即可*/
+ result = (InstallResult)do_rk_mode_update(FileName, prksdboot, ui);
```

## 5. .. 設定 {#5-configuration}

### 5.1 ログリダイレクト {#51-log-redirection}

1. ログはシリアルポート、SDカード、/cache/recovery/の3つの宛先に書き込むことができます。

2. bootable/recovery/Android.bp の設定:

- -DLogToSerial:シリアルポートに出力します。
- -DLogToCache: /cache/recovery/ で書きます。
- -DLogToSDCard:SDカードにrecovery.logを書きます。

### 5.2 スクリーンの回転 {#52-screen-rotation}

1. 回復は0°、90°、180°および270°の回転を支えます。

2. device/rockchip/XXXX/BoardConfig.mk を編集します。 一つの割り当てを選択します。

- TARGET_RECOVERY_DEFAULT_ROTATION := ROTATION_NONE — 回転なし
- TARGET_RECOVERY_DEFAULT_ROTATION := ROTATION_LEFT — 270°.
- TARGET_RECOVERY_DEFAULT_ROTATION := ROTATION_RIGHT — 90°.
- TARGET_RECOVERY_DEFAULT_ROTATION := ROTATION_DOWN — 180°.

### 5.3 ファイル保存 {#53-preserving-files}

ソースは /cache/recovery/Recovery_* として保存されたファイルがフォーマットで削除されていない状態です。

### 5.4 NTFS USB/SD媒体からの更新 {#54-updating-from-ntfs-usbsd-media}

ソースは、NTFSがデフォルトではサポートされていない状態です。なぜなら、知的財産の問題とユーザーを指示して、使用前に関連する承認を取得できるようにします。 デフォルトのカーネルはNTFS USBストレージをマウントできません。そのため、Recoverは使用できません。 サポートを追加するには、対応するカーネルの設定を有効にします。

## 6. .. 更新手順 {#6-update-procedure}

Rockchipは、プラットフォーム検証用のデフォルト更新クライアントとしてRKUpdateServiceを供給します。 下記の手順に従ってください。 ABシステムでは、Rockchip_Developer_Guide_Android_AB_System_Upgrading_CN を経由して動作します。

1. OTAパッケージをセクション2に作成し、update.zipの名前を変更します。

2. USB/SD ストレージのルートに update.zip をコピーするか、 /data/media/0/ へコピーします。

3. パッケージは自動的に検出され、更新ダイアログが表示されます。 検出されていない場合は、USBケーブルを再接続するか、再起動します。

4. デバイスはRecoveryに再起動し、OTAパッケージを自動的にインストールします。 完了後、Androidホーム画面に再起動します。

## 7. . メディア掲載 {#7-update-media}

### 7.1 SDの更新カード {#71-sd-update-card}

SDDiskToolを使用して、生産ファームウェアupdate.imgから更新カードを作成します。 ファームウェアアップグレード機能を選択し、マッチングupdate.imgを選択し、[作成を開始]をクリックして待機します。 完成したカードを対応するデバイススロットとパワーサイクルにインサートします。 ABシステムでは、SDDiskTool config で UPGRADE_PROGRAM_PARTITION=boot_b を設定し、SDDiskTool の設定を解除します。

### 7.2 USB の更新ドライブ {#72-usb-update-drive}

USB アップデート メディアを使用するには、まず U ボットで CONFIG_ROCKCHIP_USB_BOOT を有効にします。U ボットとデバイスに U ボットを設定したフラッシュを再構築します。 ビルドしたupdate.imgでアップデートドライブを作成します。 rk3588 の U ボット構成例:

```text
diff --git a/configs/rk3588_defconfig b/configs/rk3588_defconfig
index 67a8c357f0..be47518735 100644
--- a/configs/rk3588_defconfig
+++ b/configs/rk3588_defconfig
@@ -234,3 +234,4 @@ CONFIG_RK_AVB_LIBAVB_USER=y
 CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
 CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
+CONFIG_ROCKCHIP_USB_BOOT=y
```

SDDiskToolを使用して、update.imgをUSBアップデートドライブに変えます。 ファームウェアのアップグレードを選択し、マッチングupdate.imgを選択し、[作成を開始]をクリックして待機します。 完成したドライブを対応するハードウェアポートとパワーサイクルにインサートします。 ABシステムでは、SDDiskToolの設定でUPGRADE_PROGRAM_PARTITION=boot_bを設定し、SDDiskToolの構成を編集して再オープンします。

## ソースと編集チェック {#source-and-editorial-checks}

中国語版 Rockchip_Developer_Guide_Android_Recovery_CN.pdfのみ提供 本文は4–8ページ目、9ページ目は空白です。 ソース版を分離しない、英語、ロシア語、ドイツ語は完全な翻訳です。 抽出する技術的な数字はありません。 製品表のチップとカーネルの値は、アプリケータビリティステートメントで保存されます。

- ソースコマンド `build.sh –AUCKuop` には、ASCII のハイフンではなく U+2013 が含まれている。 文字通り保持されます。 シェルに失敗する可能性があります。 ソースコマンドを静かに変更するのではなく、実際のスクリプトオプションを確認してください。
- OTAコマンドの長いコマンドでビジュアルPDFラップを1行に組み込まれ、`rk3588_t-target_files`と`rk3588_u-target_files`、下段の`v1/v2`と上段の`V1/V2`でリテラルハイフンを保存します。
- do_rk_mode_update の例では、diff `+` 接頭辞と中国語のコードコメントを保持しています。 つまり、`/abc/update.img` などの USB ルートに相対的に FileName を定義します。 これは、完全な実行可能ソースファイルではなくパッチフラグメントです。
- ソースグループ `-v -i` 別々の説明なし. デフォルトは、テストキーパスは開発例で、プロダクションキーの推奨事項ではありません。
- `/cache/recovery/Recovery_*` の保存に関するクレームは、すべてのフォーマットや消去操作ではなく、ソースの回復実装について説明します。 外部バックアップを保ちましょう。
- NTFS の承認とデフォルトサポートステートメントは、現在の法的評価ではなく、歴史あるソースステートメントです。 実際のBSPおよび該当する認証を確認してください。
- カバー日付/分類、法的/連絡先セクション、オーディエンスおよびリビジョンテーブルが削除されます。テクニカルバージョン、アプリケータビリティ、およびすべての7章は残ります。 OTA導入を繰り返して、ソースに存在し、保持されます。


オフィシャル・リファレンス: [Rockchip](https://www.rock-chips.com/)・[ArmSoM](https://docs.armsom.org/)・[AOSP OTA](https://source.android.com/docs/core/ota/tools)・[AOSP A/B](https://source.android.com/docs/core/ota/ab)

{% endraw %}
