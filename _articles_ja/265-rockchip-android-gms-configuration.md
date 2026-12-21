---
title: Rockchip Android GMS の設定、認証テスト、トラブルシューティング
description: Rockchip Android GMS の設定、認証テスト、トラブルシューティング
excerpt: Rockchip Android GMS の設定、認証テスト、トラブルシューティング
translation_key: 265-rockchip-android-gms-configuration
slug: 265-rockchip-android-gms-configuration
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

この記事では、一般的なベースラインとして中国語RK-YH-YF-237 V3.0(77ページ、Android 14)を使用しています。 歴史の違いを調べた英語RK-YH-YF-251 V1.3(16ページ、Android 11以降)は、英語のみの素材が別途保存されます。 規則とスケジュールは、これらのソースバージョンを記述します。, 必ずしも現在のGoogleポリシーではありません, そして、ほとんどGMS / EDLA認定のArmSoM製品. ArmSoM ボード、SoC、Android SDK/BSP、カーネル、ライセンスの資格を検証します。 コマンド、キープロビジョニング、認証テストは行いません。 古い英語のソースには技術的な数字はありません。唯一の技術的なスクリーンショットは中国語から明示的に供給されます。 [公式ArmSoMのドキュメント](https://docs.armsom.org/)を参照してください。

## 1 用語集 {#1-terminology}

| 用語集 | ソース定義 |
| --- | --- |
| GMS(Googleモバイルサービス) | Googleサービスフレームワーク、Play Store、Chromeなどのアプリケーションを含むGoogleモバイルサービス。 |
| MADA(モバイルアプリケーション配布契約) | 主に携帯電話/タブレットは、ハンドヘルド/タブレットタイプのすべてのCDD要件を満たしています。 スクリーン3.3〜18インチとバッテリーが必要です。 |
| EDLA(エンタープライズデバイスライセンス契約) | MADAと同様に、18〜70インチまたはバッテリーレスデバイス用のリラックスしたディスプレイ/バッテリー制限; メモリは2Gを超える必要があり、製品が直接消費者をターゲットにしてはならない。 |
| 3PLの | サードパーティのラボは、CDD、GMS要件、地域要件に対するGoogle認定を支援します。 フォックスコン、ハーマン、風川、ペガトロン、直接または販売を通じて連絡します。 |
| Googleパートナー | MADA/EDLA の署名とパートナーになり、パートナー文書へのアクセスと 3PL テストアプリケーションを有効にします。 |
| EEA | EUで販売されているデバイスは、EEA GMS認定が必要です。 状況とEMADA協定のコードのEEAタイプを設定します。 |
| xTS | 対応するバイナリを実行して、xTS-tradefed を入力し、テスト/リトライコマンドを発行します。 |
| 再試行 | 既存の結果から同じ指紋で続けてください。 `l r` は結果を表示します。最初の列はセッション ID です。 `run retry --retry session_id` は、`--retry-type` などの追加で使用してください。 |
| 単一テスト | デバッグ用の個々のケース。結果とログは`results`と`logs`に移動します。 |

[EEA](https://support.google.com/androidpartners_gms/answer/9071728?hl=en)・[CTS](https://source.android.com/compatibility/cts/run)

## 2 ハードウェア要件 {#2-hardware-requirements}

- 仮想ハードウェアRTCではなく、`/sys/class/rtc/rtc0/`が必要です。
- 内蔵マイクまたはUSBマイクが必要です。USB専用のマイクは内蔵で設定する必要があります。 録音を検証してテストする前に、録画を確認します。
- BLEは、Android 11+で近くの共有に必要です。
- どのタイプCポートでもOTGまたはGTSインタラクティブフェイルをサポートしなければなりません。ハードウェア設計中に確認します。
- 機能変更は、完全な再認証が必要です。認証後に機能を変更しないでください。

ソースレポート/ログパスは、フォローします。 `ASSUMPTION_FAILURE`は、パスとして扱われるスキップされたケースを示します。 ソースは、Googleが`FAILURE`だけをカウントすると言う。

```text
android-cts/logs/2023.05.04_14.13.15/inv_17873629097171453434/host_log_***.txt
android-cts/logs/2023.05.04_14.13.15/inv_17873629097171453434/device_logcat_test_PH0BEXGDPG_***.txt
```

## 3 版の条件 {#3-version-requirements}

### 3.1 Android 13 {#31-android-13}

アンドロイド13 +新しいデバイスは、少なくとも`2Gb` DDRが必要です。Goを含む小型デバイスは、認証できません。 RKPを追加 ソースは、Gb/GB/G 容量表記をミックスします。ここに保持され、該当する仕様に対してチェックする必要があります。

### 3.2 Android 14 {#32-android-14}

アンドロイド14+と`3Gb DDR`はGo GMSに適用できます。 デバイスIDの試着を追加しました。 新規デバイス GMS/EDLA は 64Bit のみをサポートしています。例:

```make
# device/rockchip/rk3588/rk3588s_u/BoardConfig.mk
DEVICE_IS_64BIT_ONLY := true
```

## 4 試験の前に {#4-before-testing}

Googleモバイルサービスを利用するには、GMS/EDLA認証と資格が必要です。 MADA/EDLA では、パートナー/アカウントアクセスに関する Google の連絡先を Google または 3PL で申し込むと、xTS の構成とテストがすべて行われます。 適格性がなければ、ODM MADA修飾された会社に連絡して下さい。 外部ソースリンクは、MADA/EDLAアクセスが必要です。 これらのコマンドを実行するだけで、認証を付与しません。

ソースは、AndroidのGoに2G以下のDDRを制限します, 一方、Android 13 +は2G以下を禁止します. 選択する `lunch *go`、例えば:

```sh
lunch rk3326_rgo-user
```

PX30は、GoogleがRK3326だけを記録しながら、同様の機能を備えた工業用RK3326の変形です。 したがって、ソースはRK3326として適用されます。 RK3568はRK356xに属し、RK3566/RK3568を使うことができる;RK3562は異なり、RK356xとして適用されてはならない。 PX30 の例:
1. サブライセンスアプリケーションでRK3326をマッチさせます。
2. PX30-2GB DDRビルド用`lunch rk3326_rgo-user`。
3. ワンステップ前に `./build.sh -UCA`、makefile を変更します。

```make
# device/rockchip/rk3326/BoardConfig.mk
PRODUCT_UBOOT_CONFIG := px30
```

EDLAは、内蔵のMIPIカメラではなくUSBカメラを一般的に使用しています。 3PLはモデルを記述しませんが、CTSは厳格です。 以前に認定されたセンサーについては、付属Aを参照してください。

## 5 試験前のアプリケーション {#5-applications-before-testing}

遅延を避けるために早めに適用して下さい:
1. 3PLサブライセンス(Keymaster & Optee)
2. 3PLキーボックス(アッテステーションキー)
3. 3PL GTS `APE_API_KEY` (GTS) の仕様
4. `android-partner-api@company.com` フォームと RKP (RKP) の Google アカウント。

## 6 承認窓 {#6-approval-windows}

[GMS Express/GO Ready Chipset](https://docs.google.com/spreadsheets/d/18cNgkWAlt6mYtZIgXS9yHflhMbE8pFB9CgYniqUsWR4/edit#gid=227777885)および[GMS承認ウィンドウ](https://docs.partner.android.com/gms/policies/domains/reqs?authuser=2#gms_approval_windows_by_release)でプラットフォームのサポートをオンにします。 歴史例:Android 12L AOSPは2022-03-07、GMSは2023-02-28を閉め、EDLAは2023-12-31を閉鎖しました。 現行の応募締切は、これらではありません。

## 7 認定スケジュール {#7-certification-schedule}

原資料の目安では、一般的なタブレットのハードウェアは比較的単純で、SDK が安定し、明らかなクラッシュのない実機が完成してから問題解決まで約 3〜4 週間かかります。Android 13 以降は GKI を使用します。標準の ABI リストに含まれないドライバーインターフェースは Google への申請が必要です。レビューとマージは通常 3〜4 日、月次の締め切りは 15 日で、署名済みの `boot.img` は月末に提供されます。15 日以降の申請ではリリースまで約 40 日かかる場合があります。テストでは一時的に [Google の日次 PAB boot.img](https://ci.android.com/builds/branches/aosp_kernel-common-android13-5.10/grid?legacy=1&selected-targets=kernel_aarch64) を利用できます。Android 13 以降の RKP は複雑で Google の支援を要するため、早めに申請してください。

EDLAには、より複雑なハードウェア/ドライバが搭載されています。GKIは4〜6週間追加する場合があります。 複数のサイズが提供されるとき、最大の画面を使用して、完全なデバイスをテストします。 ソースは、クラッシュなしで並列テストのために約5日を推定します。 明示的な単位のないテーブルの持続期間は印刷されるように残ります:

| 試験結果 | 提案された装置 | 期間 |
| --- | --- | --- |
| CTS | 3+ | 2～4日 |
| CTS-ON-GSI | 2 | 2 |
| VTS | 1 | 1 |
| CTS-Verifier(CTS-Verifier)の仕様 | 1 | 1 |
| GTS | 1 | 2 |
| GTS-Verifier(GTS-Verifier)の仕様 | 1 | 1 |
| APTS | 1 | 1 |
| STS | 1 | 1 |

## 8 Googleパッケージを入手 {#8-obtain-google-packages}

GMS、メインライン、プレビルドを統合します。 主行のドキュメントで必要となるパッチは、SDK やコンパイルに失敗する必要がございます。 最新メインライン: [Release Tracker](https://releasetracker.partner.android.com/)、パッケージ/SDKパッチ: [Release Note](https://docs.partner.android.com/mainline/release/release-notes)、GMSの有効/ダウンロード: [GMSのダウンロード](https://docs.partner.android.com/gms/building/integrating/gms-download)。

| パッケージ | ディレクトリ |
| --- | --- |
| GMS | `vendor/partner_gms` |
| 主流 | `vendor/partner_modules` |
| プレビルド | ファイルの一致のメインラインと `prebuilts/module_sdk` ディレクトリ全体を置換します。 |

GMS のバージョンを問い合わせる:

```text
getprop | grep ro.com.google.gmsversion

/vendor/partner_gms/products/gms_package_version.mk: GMS_PACKAGE_VERSION_ID := 13_202310
/vendor/partner_gms/products/gms.mk: ro.com.google.gmsversion=$(GMS_PACKAGE_VERSION_ID)
```

MADA/EDLA がなくても直接ダウンロードできず、Rockchipはパッケージを提供できません。3PL で入手できます。 修飾された顧客は、ソースの GMS Express Plus 要件を満たす同期パッケージが同期した Express (§11) を使用することをお勧めします。 マニュアルダウンロードでは、GMSを`vendor/partner_gms`に抽出します。 Android 11 +メインラインは、既設のアーカイブではなく、指示を持っています。 [ドライブの指示](https://drive.google.com/drive/folders/1gxxMalTC99Y2SvyRDUfiDFvY_k4OzjO5)ごとにrepoを使用する、例えば:

```sh
# 下载 manifest 文件
repo init -u https://partner-android.googlesource.com/platform/manifest -b r-aml-prebuilt-release
# 开始同步，同步前，请先检查 .repo/manifests/default.xml 中是否有内容
repo sync -c -j8
```

試験は、通常、最新の承認済みリリースが必要です。 リリースサマリーでgitタグを見つけます。 ソース例は`mainline_m_2020_dec_preload_5`です。 manifest のデフォルトリビジョンをそのタグに変更します。

```diff
diff --git a/default.xml b/default.xml
index 7be1f37..01ccba9 100644
--- a/default.xml
+++ b/default.xml
@@ -4,7 +4,7 @@
   <remote  name="ohd"
            fetch=".."
            review="https://partner-android-review.googlesource.com/" />
-  <default revision="r-aml-prebuilt-release"
+  <default revision="refs/tags/mainline_m_2020_dec_preload_5"
            remote="ohd" />
   <!-- Google-signed Mainline prebuilt module projects !-->
```

アンドロイド12 +プレビルドは、メインラインまたはコンパイルが失敗しなければいけません。 例:`T1003604/mainline_m_2022_feb_preload_5` を両方使用して下さい。

![不一致のメインライン/プレビルド、中国語PDF p.9 のためのビルドエラー例。英語のカウンターパートなし。](/docs/rockchip-android-gms-configuration/images/cn-p009-1.webp)

不一致のメインライン/プレビルド、中国語PDF p.9 のためのビルドエラー例。英語のカウンターパートなし。

## 9 試験パッケージを入手 {#9-obtain-test-packages}

ソースは、一般的に、最新のGoogleテストパッケージが必要です。2月/ 5月/ 8月で四半期更新されます。 [バージョン表](https://docs.qq.com/sheet/DVG5KcFNnU2ZFZG9j?tab=BB08J2&u=74e1e99829764a9b8a46607a5c6980cf)を参照してください。 リンクは、付録Bにあります。 RockchipセキュリティパッチFTP `GMS-Test-Suite/xTS`は、古いコピーを持っている可能性があります。 MADA/EDLA モジュールは、次のようになります。 PAB は、失敗が既に修正されているかどうかをチェックするための Google/test パッケージを毎日ビルドします。

| モジュール | ファームウェア | 注意事項 |
| --- | --- | --- |
| CTS | ユーザー | — |
| CTS-ON-GSI | ユーザー | グーグル署名 system.img |
| GTS | ユーザー | — |
| STS | userdebug ユーザデバッグ | 毎月第一水曜日更新 |
| VTS | ユーザー | グーグル署名system.imgおよびファームウェアvendor_boot-debug.img |
| CTS-Verifier(CTS-Verifier)の仕様 | ユーザー | — |
| GTS-Verifier(GTS-Verifier)の仕様 | ユーザー | アンドロイド13のみ |
| GTS インタラクティブ | ユーザー | アンドロイド13 +;アンドロイド-gts-11-R2以上 |
| チェックリスト | ユーザー | EDLA も必要です |
| BTS | ユーザー | — |
| GOATS | userdebug ユーザデバッグ | Android 11 以降で |
| APTS | userdebug ユーザデバッグ | Android 12以降で |

## 10 GMSファームウェアの構成 {#10-gms-firmware-configuration}

ログ、設定フラグメント、パス、コマンドは、このタスクから結果ではなく、ソース例です。 中国語のコードコメントは残っています。各言語で操作が説明されています。 フラグメントは、完全なスクリプトに展開されません。

### 10.1 構成チェッカー {#101-configuration-checker}

アンドロイド12+はランチ後の設定をチェックします。すべての項目は認証の前に渡さなければなりません。 `BOARD_WIDEVINE_OEMCRYPTO_LEVEL`を製品に設定します。 `PRODUCT_HAVE_RKAPPS`のAPK権限を確認します。

```text
source build/envsetup.sh
lunch rk3588s_t-user
source device/rockchip/common/scripts/check_gms_env.sh
```

u-boot マクロを構成しても失敗した場合は、u-boot を最初にコンパイルします。 行方不明の`.config`例では`./make.sh rk3588`を`Android_SDK/u-boot`で実行し、再チェックを行い、すべてのパスまで、他の不具合を解決します。

```text
Android_SDK$ source device/rockchip/common/scripts/check_gms_env.sh
grep: u-boot/.config: No such file or directory
 [Failed] "CONFIG_ANDROID_AB=y" Check Failed! Expect "CONFIG_ANDROID_AB=y"
 "Android 11+ MUST enable A/B update."
grep: u-boot/.config: No such file or directory
 [Failed] "CONFIG_ANDROID_WRITE_KEYBOX=y" Check Failed! Expect "CONFIG_ANDROID_WRITE_KEYBOX=y"
 "Attestation key MUST be enabled."

grep: u-boot/.config: No such file or directory
 [Failed] "CONFIG_ANDROID_KEYMASTER_CA=y" Check Failed! Expect "CONFIG_ANDROID_KEYMASTER_CA=y"
 "Keymaster in uboot MUST be enabled."
grep: u-boot/.config: No such file or directory
 [Failed] "CONFIG_OPTEE_CLIENT=y" Check Failed! Expect "CONFIG_OPTEE_CLIENT=y"
 "Optee MUST be enabled."
解决方法:Android_SDK/u-boot$ ./make.sh rk3588
```

### 10.2 カーネルのコンパイル {#102-kernel-compilation}

クラン、`./build.sh -CK`、またはVTS `KernelVersionTest#IsClang`が失敗します。 源の片:

```text
vts_kernel_toolchain
KernelVersionTest#IsClang
相关逻辑:Android_SDK/build.sh
if [ "$BUILD_KERNEL_WITH_CLANG" = true ] ; then
if [ "$KERNEL_ARCH" = "arm64" ]; then
    ADDON_ARGS="CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1"
else
    ADDON_ARGS="CC=clang LD=ld.lld"
```

`android-10.config`を`android-10-go.config`に置き換えてください。 Android 11は10から11に変更します。 アンドロイド13は`android-13.config`を使用します。 省略されたabsent `rkxxxx.config`。 後で設定をチェックしてください。 `device/rockchip/rkxxxx/BoardConfig.mk`.

```text
make ARCH=arm64 rockchip_defconfig android-10-go.config rk3326.config
make ARCH=arm64 rockchip_defconfig android-11-go.config rk3326.config
```

### 10.3 イージー {#103-eea}

EU EEA デバイスのみの設定、空白のままにします。 実際のEEAタイプでtype1を置換します。

```text
BUILD_WITH_EEA := true
BUILD_WITH_EEA_TYPE := type1 (根据自己的EEA类型配置)
```

### 10.4 GMS を有効にする {#104-enable-gms}

無線4Gデバイスのみ、MARKET_ALLを真に設定します。それ以外の場合は false です。 ユーザ RKAPPS 偽は、ストレスツールを削除し、それ以外の場合は起動が失敗します。

```text
device/rockchip/rk3588/BoardConfig.mk
BUILD_WITH_GOOGLE_MARKET := true
# 含radio的设备(即带有4G通讯功能)请配置以下配置,其余设备保持false
BUILD_WITH_GOOGLE_MARKET_ALL := true
# 编译user固件时,请把下面的宏设成false,RK的压力测试工具将会移除,否则无法正常启动。
PRODUCT_HAVE_RKAPPS := false
```

2G Go(Android13+は2Gb以下を除く)でこれを追加し、ソース/ルーンチ後にmkをクエリします。 `gms-mandatory`は、`vendor/partner_gms/products/gms-mandatory.mk`を意味します。 デフォルトでは、`gms.mk`はエクスプレスなしです。

```text
Android_SDK/device/rockchip/common$ git diff modules/gms.mk
   TMP_GMS_VAR := gms
   TMP_MAINLINE_VAR := mainline_modules
   ifeq ($(strip $(BUILD_WITH_GO_OPT)),true)
     # 2G A Go
- #TMP_GMS_VAR := $(TMP_GMS_VAR)_go_2gb
+ TMP_GMS_VAR := $(TMP_GMS_VAR)_go_2gb
```

```text
Android_SDK$ get_build_var TMP_GMS_VAR
gms-mandatory ##
vendor/partner_gms/products/gms-mandatory.mk
```

### 10.5 ハードウェア機能 {#105-hardware-features}

ハードウェア/ドライバーエンジニアで確認し、ジャイロスコープ/BLEなどの不在なハードウェアの機能を削除します。 Android11+ 近くの共有にはBLEが必要です。 マクロは、可能であればfeature.xmlを`frameworks/native/data/etc/`から削除します。

```text
BOARD_GRAVITY_SENSOR_SUPPORT := true
BOARD_COMPASS_SENSOR_SUPPORT := true
```

BLEを削除する例(必須BLE要件を上書きしない)

```text
BOARD_BLUETOOTH_LE_SUPPORT := false
```

USBのカメラの特徴:

```text
android.hardware.camera.any
android.hardware.camera.external
```

ネットロケーションでGPSが保持されていない場合でも、

```text
android.hardware.location
android.hardware.location.network
```

`pm list features | grep sensor`が空にならなければセンサーサービスを取り除いて下さい。 生成されたマニフェストは`/vendor/etc/vintf/manifest.xml`です。

```text
device/rockchip/common/device.mk:
-# Sensor HAL
-PRODUCT_PACKAGES += \
- android.hardware.sensors@1.0-service \
- android.hardware.sensors@1.0-impl \
- sensors.$(TARGET_BOARD_HARDWARE)
device/rockchip/common/manifests/manifest_level_33.xml:
- <hal format="hidl">
- <name>android.hardware.sensors</name>
- <transport>hwbinder</transport>
- <version>1.0</version>
- <interface>
- <name>ISensors</name>
- <instance>default</instance>
- </interface>
- </hal>
注:上述manifests配置文件生成目录/vendor/etc/vintf/manifest.xml
```

### 10.6 FRP(樹脂) {#106-frp}

FRP を有効にします。 `RKDocs/android/Rockchip_Introduction_Android_Factory_Reset_Protection_CN&EN.pdf` を参照してください。

```text
BUILD_WITH_GOOGLE_FRP := true
```

### 10.7 AVBとA/B {#107-avb-and-ab}

GMS は AVB が必要です。`RKDocs/android/Rockchip_Introduction_Android_Verify_Boot_CN&EN.pdf` を参照してください。 SDK デバッグのデフォルトでは、AVB/unlock bootloader を無効にし、認証後でも認証が解除される場合があります。 制作前に、キー書き込み中にロックするubootパッチを適用します。 デバッグや異なるファームウェアが起動しない場合があります。 AVBなしでロックしないでください。

```text
BOARD_AVB_ENABLE := true ## 若没有启用AVB则不能锁定机器,否则会导致机器无法开机

RKDocs/android/patches/gms/0001-libavb-Lock-the-device-when-the-device-init-or-write.patch
```

Android11+ は、仮想 A/B を有効にします。, 欠落した場合に、include ブロックを追加します。:

```text
BOARD_USES_AB_IMAGE := true
BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
# 下面这段在配置时如果没有,请一起添加
ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
  include device/rockchip/common/BoardConfig_AB.mk
  TARGET_RECOVERY_FSTAB := device/rockchip/rk356x/rk3566_rgo/recovery.fstab_AB
endif
```

Android13 GKIは、圧縮された仮想A / Bを必要とします:

```text
BOARD_ROCKCHIP_VIRTUAL_AB_COMPRESSION := true
```

パーティションが小さい場合は、手動でサイズを設定してください。オーバーレイは`BoardConfig_AB.mk`に続きます。

```text
Android_SDK/device/rockchip/rk3588$ git diff rk3588_s/BoardConfig.mk
ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
  include device/rockchip/common/BoardConfig_AB.mk
  TARGET_RECOVERY_FSTAB := device/rockchip/rk356x/rk3566_rgo/recovery.fstab_AB
endif
+ # 以下这段overlay必须要放到`include device/rockchip/common/BoardConfig_AB.mk`之后
+BOARD_SUPER_PARTITION_SIZE := 4294967296
+BOARD_ROCKCHIP_DYNAMIC_PARTITIONS_SIZE := $(shell expr $(BOARD_SUPER_PARTITION_SIZE) - 4194304)
```

RK3566/RK3568 u-boot の A/B を余りに有効活用して下さい:

```text
Android_SDK/u-boot$ git diff configs/rk3568_defconfig
+CONFIG_ANDROID_AB=y
 CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
```

AVB/A-B をクエリし、無効なAVB の失敗例を参照してください。

```sh
pm list features | grep android.software.verified_boot
ls -l /dev/block/by-name/
```

```text
CtsSecurityTestCases
android.security.cts.VerifiedBootTest#testVerifiedBootSupport
测试报错:java.lang.AssertionError: Verified boot must be supported on the device
```

AVB なしの `fastboot oem at-lock-vboot` は起動を防止します。 ソースの回復: (1) RKDevTool.exe→Advanced→Erase all→reboot (データが失われました); (2) 起動UART CTRL + Cのためのcmdline、シリアル`fastboot usb 0`、その後、`fastboot oem at-unlock-vboot`をadbポートを介して起動します。

```text
报错信息:Hit key to stop autoboot('CTRL+C'): 0
        ANDROID: reboot reason: "(none)"
        Vboot=0, AVB images, AVB verify
        read_is_device_unlocked() ops returned that device is LOCKED
        avb_slot_verify.c:763: ERROR: vbmeta: Error verifying vbmeta image: OK_NOT_SIGNED
        AVB verify failed ## AVB校验失败
        Android boot failed, error -1.
```

### 10.8 SELinuxの {#108-selinux}

機能的な問題については、`RKDocs/android/Rockchip_Developer_Guide_Android_SELinux(Sepolicy)_CN.pdf`を参照してください。 Android12+認定以前は、ツールREADME.md が説明するので、ユーザーデバッグを繰り返しスキャンします。 結果は、`BOARD_SEPOLICY_DIRS`ファイルに追加します。 `device/rockchip/rk3399/sepolicy_vendor/genfs_contexts`. の特長

```text
device/rockchip/common/BoardConfig.mk:
BOARD_SELINUX_ENFORCING ?= true

RKTools/linux/Android_Devices_SELinux_Tool

console:/ $ chmod +x ./data/local/rockchip_selinux_tools
console:/ $ ./data/local/rockchip_selinux_tools
Please USE the following cmd to confirm which files need to be update!
get_build_var BOARD_SEPOLICY_DIRS ## 工程source和lunch后执行该命令
Add the following result to file: [genfs_contexts]
----------------------------------------------------- ## 将下面扫描结果添加到genfs_contexts
genfscon sysfs /devices/platform/av1d-master/wakeup u:object_r:sysfs_wakeup:s0
genfscon sysfs /devices/platform/es8388-sound/extcon u:object_r:sysfs_extcon:s0

Android_SDK$ get_build_var BOARD_SEPOLICY_DIRS
device/rockchip/common/sepolicy/vendor device/rockchip/rk3399/sepolicy_vendor
....
```

`cat /vendor/etc/selinux/vendor_sepolicy.cil` で確認します。 `/device/rockchip` を修正し、`/system/sepolicy` を決して変更しません。 ユーザのadb-root `ro.debuggable`を変更しないでください。または、adbdは、テストをブロックし、ログ/レポートを失います。 スキャンが必要なログとケース:

```text
I init : starting service 'adbd'...
I init : Created socket '/dev/socket/adbd', mode 660, user 1000, group 1000
W adbd : type=1400 audit(0.0:27602): avc: denied { setcurrent } for scontext=u:r:adbd:s0 tcontext=u:r:adbd:s0 tclass=process permissive=0
F adbd : main.cpp:162] Could not set SELinux context
I init : Service 'adbd' (pid 10075) received signal 6
I init : Sending signal 9 to service 'adbd' (pid 10075) process group...
E init : process with updatable components 'adbd' exited 4 times in 4 minutes

netd_integration_test
NetdSELinuxTest#CheckProperMTULabels
SuspendSepolicyTests
SuspendSepolicyTests#SuspendSepolicyTests
CtsSecurityHostTestCases
android.security.cts.SELinuxHostTest#testNoBugreportDenials ## 需要打开宏
BOARD_SELINUX_ENFORCING ?= true
```

### 10.9 固定指紋(任意) {#109-fixed-fingerprint-optional}

ファームウェアが変更される前に指紋を固定して、再試行を許可します。 数字の文字列を選択します。

```text
Android_SDK/device/rockchip/common$ git diff prebuild.mk
 -include $(TARGET_DEVICE_DIR)/prebuild.mk
+ROCKCHIP_BUILD_NUMBER := 202001 (写一串数字即可,自己定)
```

### 10.10 の保証パッチのレベル {#1010-security-patch-level}

Partner_Security_Bulletin または Rockchip セキュリティ FTP からパッチを入手し、`getprop | grep ro.build.version.security_patch` をクエリします。 ガイド:FTP `/GMS-Test-Suite/xTS/tools/Rockchip_Android_Security_Patch_Guide.pdf`。 ソースの有効期間は3か月です。承認ウィンドウを確認してください。

```text
GtsOsTestCases
com.google.android.os.gts.SecurityPatchTest#testSecurityPatchDate
报错信息:ro.build.version.security_patch should be "2023-03" or later. Found "2022-07-05"
```

| アンドロイド | セキュリティブランチ |
| --- | --- |
| 12 / 12L | アンドロイド12セキュリティリリース |
| 13 | アンドロイド13セキュリティリリース |
| 14 | アンドロイド14-セキュリティリリース |

パッチをクロノロジー的に適用し、一致するレベルを更新します。日付だけを変更すると不十分です。 年月日または空 `--rollback_index` は vbmeta.img を破ります使用して下さい。 ソース値、フルエラー、ビルドチェーンフォロー。

```text
build/make/core/version_defaults.mk
PLATFORM_SECURITY_PATCH := 2020-03-05

[ 99% 8801/8803] Target vbmeta image: out/target/product/rk3588_t/vbmeta.img
FAILED: out/target/product/rk3588_t/vbmeta.img
usage: avbtool make_vbmeta_image [-h] [--output OUTPUT]
                               [--padding_size NUMBER]
                               [--algorithm ALGORITHM] [--key KEY]
                               [--signing_helper APP]
                               [--signing_helper_with_files APP]
                               [--public_key_metadata KEY_METADATA]
                               [--rollback_index ROLLBACK_INDEX]
                               [--rollback_index_location ROLLBACK_INDEX_LOCATION]
                               [--append_to_release_string STR]
                               [--prop KEY:VALUE]
                               [--prop_from_file KEY:PATH]
                               [--kernel_cmdline CMDLINE]
                               [--setup_rootfs_from_kernel IMAGE]
                               [--include_descriptors_from_image IMAGE]
                               [--print_required_libavb_version]
                               [--chain_partition PART_NAME:ROLLBACK_SLOT:KEY_PATH]
                               [--flags FLAGS]
                               [--set_hashtree_disabled_flag]
avbtool make_vbmeta_image: error: argument --rollback_index: expected one argument

build/make/core/version_util.mk:
ifndef PLATFORM_SECURITY_PATCH_TIMESTAMP
  # Used to indicate the matching timestamp for the security patch string in PLATFORM_SECURITY_PATCH.
  PLATFORM_SECURITY_PATCH_TIMESTAMP := $(shell date -d 'TZ="GMT" $(PLATFORM_SECURITY_PATCH)' +%s)
endif
device/rockchip/common/modules/avb.mk:
BOARD_AVB_ROLLBACK_INDEX ?= $(PLATFORM_SECURITY_PATCH_TIMESTAMP)
build/make/core/Makefile:
ifdef BOARD_AVB_ROLLBACK_INDEX
  BOARD_AVB_MAKE_VBMETA_IMAGE_ARGS += --rollback_index $(BOARD_AVB_ROLLBACK_INDEX)
endif

define build-vbmetaimage-target
  $(call pretty,"Target vbmeta image: $(INSTALLED_VBMETAIMAGE_TARGET)")
  $(hide) mkdir -p $(AVB_CHAIN_KEY_DIR)
  $(call extract-avb-chain-public-keys, $(AVB_CHAIN_KEY_DIR))
  $(hide) $(AVBTOOL) make_vbmeta_image \
    $(INTERNAL_AVB_MAKE_VBMETA_IMAGE_ARGS) \
    $(PRIVATE_AVB_VBMETA_SIGNING_ARGS) \
    $(BOARD_AVB_MAKE_VBMETA_IMAGE_ARGS) \
    --output $@
  $(hide) rm -rf $(AVB_CHAIN_KEY_DIR)
endef
```

### 10.11 ワイドバイン {#1011-widevine}

ソースは、RK3588/RK3399/RK356xのL1をリストします。 L3は、通常、タブレットの接尾辞を一覧表示します。 ユニバーサルボード認証ではなく、現在のL1サポート/パッチのRockchipを要求します。 キー パック: FTP `GMS-Test-Suite/xTS/tools/rkpacker2`。

```text
BOARD_WIDEVINE_OEMCRYPTO_LEVEL := 3
```

### 10.12 鍵マスター&オプティー {#1012-keymaster--optee}

ライセンス信託OS:RK3326/RK3562/RK356x/RK3588、V1 他のためのOptee V2。

```text
PRODUCT_HAVE_OPTEE := true
```

### 10.13 証明のキー/Googleのキーボックス {#1013-attestation-key--google-keybox}

試験の前に3PLを経由してGoogleキーボックスに適用し、rkpackerでパックし、プログラムします。 ツール: `RKTools/linux/Linux_AttestationKeyboxPack_Tool.rar`、`RKTools/windows/KeyBoxWrite_v1.53.zip`、FTP `GMS-Test-Suite/xTS/tools/KeyBoxWrite_v1.53.zip`。 `RKDocs/common/RKTools manuals/Rockchip_User_Guide_Keybox_Burning_EN.pdf` をご覧ください。 ビルド前にuboot書き込みを有効にします。 3566/3568 以下、RK3399の最後のマクロを省略します。

```text
Android_SDK/u-boot$ git diff configs/rk3568_defconfig
 CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
+CONFIG_ANDROID_WRITE_KEYBOX=y
+CONFIG_ANDROID_KEYMASTER_CA=y
+CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y ## RK3399不配置该宏
```

eMMCのセキュリティのキーは、フラッシュ消去ではなく、削除を生き残っています。 生産チェック: uboot FTP パッチ `/GMS-Test-Suite/Exp+/Attestation key`、その後 `ro.boot.deviceid`。 鍵は Android/SoC に及ぶが、制作にはプロジェクトキーボックスが必要です。 起動ローダーでプログラム, 電源オフの前に完了後約8秒待って. uboot少なくとも2022-03, シリアルret=0は成功を意味します. Android14+ ブートログカット: キーボックス/デバイス ID はい 暫定、未提案なし。

```text
write_key key_file=PrivateKey.RSA ret=0 ## 0表示烧写完成
write_key key_file=PrivateKey.EC ret=0
或
write attestation key: RSA ret_rsa=0

Provision google keybox:no,ID attestation:no ## yes表示已烧,no表示未烧
```

新規スイートには、検証やレポートの両方が不完全/非インストール可能です。 アプリケーション資料 with3PL: 1 ケースのレポート (`GtsEdiHostTestCases` ソース)、デバイス情報テンプレートと 1 行あたりの 1 つのデバイス ID を持つ txt、デバイスごとの 1 枚の ID を確認します。

```text
W/ApkInstrumentationPreparer: Target preparation step
com.android.compatibility.common.deviceinfo.KeystoreAttestationDeviceInfo#testCollectDeviceInfo failed.
junit.framework.AssertionFailedError: KeystoreAttestationDeviceInfo collection
completed. expected:<COMPLETED> but was:<FAILED>
```

識別子は、`[a-z][A-Z][0-9][_][-][.]`、空白の空白文字のみ、一意に1〜32文字でなければなりません。 Unix ASCII を使うと、同じ文字で意味のあるファイル名が使われます。 `Make_Model_Date_Quantity.txt`; ID のみ、コメント、ヘッダー、その他のコンテンツ、行ごとの 1 つ、重複なし、空白行またはスペース。

100000キーボックスはメモリを排出する可能性があります。 分割4、`</Keybox>`をカウントし、NumberOfKeyboxesを設定し、最終`</Certificate></CertificateChain></Key></Keybox>`の後、コンテンツを削除し、`</AndroidAttestation>`を、再パックします。 Source100 と 4 は、実際のカウントで置換する例です。

```text
$ chmod +x rkpacker
$ ./rkpacker attest_keyboxes.output -o keybox.kdb
55488 Data File Type : KEYBOX
Output File : keybox.kdb
Data File Num : 1
Total Key Num : 100000
out of memory at line 1
```

```sh
gzip -cdk 2023-01-01_***.output.gz > attest_keyboxes.output
split -n 4 attest_keyboxes.output --additional-suffix=.xml
cat xaa.xml | grep -w "</Keybox>" | wc -l
rkpacker xaa.xml -o keybox.kdb
```

```xml
<?xml version="1.0"?>
<AndroidAttestation>
<NumberOfKeyboxes>4</NumberOfKeyboxes>
<Keybox DeviceID="BW10RS23090001"><Key algorithm="ecdsa"><PrivateKey format="pem">......
......
-----END CERTIFICATE-----
</Certificate></CertificateChain></Key></Keybox>
</AndroidAttestation>
```

libcrypto が FTP `/GMS-Test-Suite/xTS/tools/libcrypto.so.1.0.0` を Ubuntu `/usr/lib/x86_64-linux-gnu/libcrypto.so.1.0.0` にコピーしないようにしました。 下記のケースでは、キーと`fastboot oem at-lock-vboot`が必要です。 ソースは、永続的な故障の消去/削除/リロックを示唆し、データ/キーを失うので、許可された手順を使用します。

```text
报错信息:error while loading shared libraries: libcrypto.so.1.0.0: cannot open
shared object file: No such file or directory

CtsAppSecurityHostTestCases
CtsDevicePolicyManagerTestCases
CtsKeystorePerformanceTestCases
CtsKeystoreTestCases
VtsAidlKeyMintTargetTest
```

### 10.14 Android13 RKP {#1014-android13-rkp}

Android13 + は、テストの前にデバイス情報を抽出します。, `android-partner-api@company.com` 経由でアップロード. 下記の`RKDocs/android/Rockchip_Android_Remote_key_Provisioning_Guide.pdf`をご覧ください。

```text
GtsGmscoreHostTestCases
com.google.android.gts.security.AttestationRootHostTest#testEcAttestationChainRemProvLength
com.google.android.gts.security.AttestationRootHostTest#testRsaAttestationChainRemProvLength
或
GtsGmscoreHostTestCases
com.google.android.gts.security.AttestationRootHostTest#testEcAttestationChainRemProvLengthTee
com.google.android.gts.security.AttestationRootHostTest#testRsaAttestationChainRemProvLengthTee
```

デバイスツール `/vendor/bin/rockchip_rkp_factory_extraction_tool`. SNを最初に書きます。SNが変更されていない場合は、新しいCSRは必要ありません。 結合されたキー/CSR:`RKTools/windows/KeyboxWriter-v1.55.7z`;別々:FTP `GMS-Test-Suite/xTS/tools/KeyBoxWrite_v1.53.zip`。 出典は、少なくとも1〜2週間のリードタイムを発生し、早期に申請します。

### 10.15 Android14 デバイス ID の証明 {#1015-android14-device-id-attestation}

Android14+ は、デバイス ID の 1 回、immutable をプログラムします。書き換える前に RKDevTool.exe で消去します。 `RKDocs/android/Rockchip_User_Guide_Android_Device_ID_Attestation_Flash_CN.pdf` を参照してください。FTP ツール `/GMS-Test-Suite/xTS/tools/RKDevInfoWriteTool-V1.2.1.7z`. SNは、両方の認証またはRKPが失敗を前にしなければなりません。 2つの機能と欠落データ障害フォロー。

```text
10:54:48:013 ReadRkp[15]: reading sn from device fail

pm list features | grep android.software.device_id_attestation
pm list features | grep android.hardware.device_unique_attestation

CtsKeystoreTestCases
android.keystore.cts.KeyAttestationTest#testRsaAttestation
android.keystore.cts.KeyAttestationTest#testEcAttestation
android.keystore.cts.DeviceOwnerKeyManagementTest#testAllVariationsOfDeviceIdAttestation
报错信息:java.lang.UnsupportedOperationException: Device does not support Device ID attestation.
```

### 10.16 GKI(ギル) {#1016-gki}

GKIは、Linux5.4以降でAndroid12から必要です。 ソースは、RK3588 Android12とすべてのAndroid13をカバーしています。 `RKDocs/android/Rockchip_Developer_Guide_GKI_CN.pdf` と AppendixB を参照してください。 Google リリース boot.img とソース ブートのパーティション size64Mb を使用します。コード67108864 は保持されます。 vendor_boot をチェックします。

```text
BOARD_BUILD_GKI := true

device/rockchip/common/build/rockchip/Partitions.mk:
  ifeq ($(BOARD_BUILD_GKI),true)
    BOARD_BOOTIMAGE_PARTITION_SIZE ?= 67108864
    BOARD_VENDOR_BOOTIMAGE_PARTITION_SIZE ?= 41943040
```

```text
ls -l /dev/block/by-name/vendor_boot*
```

```text
CtsHardwareTestCases
android.hardware.input.cts.tests.SonyDualSenseBluetoothTest#testAllKeys
vts_fs_test
fs#ErofsSupported
VtsBootconfigTest
VtsBootconfigTest#ProcCmdlineAndroidbootTest
```

### 10.17 カーネルのバージョン {#1017-kernel-versions}

アンドロイド12:RK3326、RK356x、RK3399、RK3288は5.10、;RK3588は5.10、ない4.19を使用します。 すべてのAndroid13は、カーネル-5.10を使用します。 編集前にディレクトリをチェックします。

### 10.18 増分FS {#1018-incremental-fs}

Android12 は、このステップだけを必要とする requiringV2. カーネル-4.19 は、古い互換性のためにそれをマージすることを避けます。 モジュールにはユーザー/ユーザデバッグディレクトリがあります。 カーネルの変更は、base.txtとパッチを使用して再構築するKOを無効化することができます。 事前のAndroid12の互換性がなければ、それを造り、そしてomit ko。

```text
vendor/rockchip/common/modular_kernel/4.19$ tree user*
user
`-- incrementalfs.ko
userdebug
`-- incrementalfs.ko
0 directories, 2 files

$ adb shell lsmod
Module Size Used by
bcmdhd 1150976 0
incrementalfs 77824 0

vendor/rockchip/common/modular_kernel/4.19/incrementalfs_patch

git log fs/incfs/

cat kernel-4.19/.config | grep CONFIG_INCREMENTAL_FS
# CONFIG_INCREMENTAL_FS is not set
```

`/sys/fs/incremental-fs/features/v2` または `pm list features | grep incremental` をチェックしてください。機能と故障は続きます。

```text
feature:android.software.incremental_delivery=2

GtsIncrementalInstallProxyHostTestCases
com.google.android.packageinstallerv2proxy.host.gts.ConcurrentInstallationHostTest#testConcurrentInstallWithOneFailure
报错信息:java.lang.AssertionError: expected:<SUCCESS> but was:<FAILURE>
关键打印:[incfs] Feature is not enabled
I InstallationHelper: Commit
I IncrementalService: createStorage: /data/app/vmdl1270450043.tmp | 5
W incfs : [incfs] Feature is not enabled
E IncrementalService: Vold::mountIncFs() failed: Status(-8,
EX_SERVICE_SPECIFIC): '-95: '
E InstallationHelper: Installation Failed. Error Code: 6, message:
INSTALL_FAILED_MEDIA_UNAVAILABLE: Couldn't create incremental storage at
/data/app/vmdl1270450043.tmp
```

### 10.19 署名 {#1019-signing}

ビルド/ターゲット/製品/セキュリティ/README を参照してください。 メディア/プラットフォーム/共有/テストキー、各ペム、pk8、x509.pem:12 ファイルを生成します。 パスワードが空か復号化が失敗する。 device/rockchip/common/mkimage.shのOTA_KEY_DIRは装置/ロック チップ/common/securityです。 Android11/12/14、デバイス/ロックチップ/common/security for Android13 のビルド/ターゲット/製品/セキュリティを置き換えます。

```text
build/target/product/security/README

  development/tools/make_key testkey '/C=CN/ST=Fujian/L=Fuzhou/O=Rockchip/OU=Rockchip/CN=Rockchip/emailAddress=gms@rock-chips.com'
  生成:testkey.pk8 testkey.x509.pem ## 文件在根目录下
  openssl pkcs8 -inform DER -nocrypt -in testkey.pk8 -out testkey.pem
  生成:testkey.pem

# Android 13替换到如下目录
device/rockchip/common/security/
# Android 14替换到如下目录
build/target/product/security/

Enter password for 'testkey' (blank for none; password will be visible):
 ## 不设密码直接回⻋Enter
报错信息:Error decrypting key
139:error:0D0680A8:asn1 encoding routines:asn1_check_tlen:wrong
tag:../crypto/asn1/tasn_dec.c:1149:
139:error:0D06C03A:asn1 encoding routines:asn1_d2i_ex_primitive:nested asn1
error:../crypto/asn1/tasn_dec.c:713:
139:error:0D08303A:asn1 encoding routines:asn1_template_noexp_d2i:nested asn1
error:../crypto/asn1/tasn_dec.c:646:Field=version, Type=PKCS8_PRIV_KEY_INFO
```

BTS の妥協キーチェックにはフレームワーク-res が含まれています。 platform.pk8 と x509.pem を置き換えます。 下記の3つのBluetooth証明書の場所は一致しなければなりません。

```text
Blocked app /system/framework/framework-res.apk
报错信息:This build contains pre-installed "android" at
/system/framework/framework-res.apk which has been signed by a certificate that
is known to be compromised and should be replaced.

device/rockchip/common/security/bluetooth.x509.pem
packages/modules/Bluetooth/android/app/certs/com.android.bluetooth.x509.pem
vendor/partner_modules/build/certificates/bluetooth.x509.pem
```

### 10.20 エーペックス署名 {#1020-apex-signing}

通常のGMSは、交換が必要です。 btservicesはパッケージ/モジュール/ Bluetooth / apexです。 i18n 初のソース/ルーンチでは、以下のコマンドを実行し、後方をきれいにします。 AlgorithmSHA256_RSA4096. の特長 失敗がターミナルを再開し、/tmp/ApexSignatureVerificationTest*** のキャッシュをチェックするかどうか。

```text
CtsAppSecurityHostTestCases
android.appsecurity.cts.ApexSignatureVerificationTest#testApexPubKeyIsNotWellKnownKey
报错信息:java.lang.AssertionError: must not use well known pubkey
        Expected: must not match well known key
         but: was
</tmp/ApexSignatureVerificationTest13030241211815479418/tests-apex_com.android.btservices874024/apex_pubkey>
GtsApexSignatureVerificationTest
android.appsecurity.cts.ApexSignatureVerificationTest#testApexPubKeyIsNotWellKnownKey
报错信息:1. com.rockchip.hardware.sensors must not use well known pubkey

          expected to be false
        7. com.android.rkpd must not use well known pubkey
          expected to be false
解决方法:根据报错信息替换apex_com.android.btservices签名(SDK目录
packages/modules/Bluetooth/apex)
GtsPackageSignatureTest
android.security.cts.PackageSignatureTest#testPackageSignatures
报错信息:These packages should not be signed with a well known key:
[com.android.bluetooth, com.android.btservices, com.android.i18n,
com.android.rkpd, com.android.runtime, com.android.uwb,
com.android.uwb.resources, com.android.virt, com.android.vndk.v34,
com.rockchip.hardware.sensors]

cd libcore/apex/
rm com.android.i18n.pem com.android.i18n.avbpubkey
openssl genrsa -out com.android.i18n.pem 4096 ## 注意换行
avbtool extract_public_key --key com.android.i18n.pem --output com.android.i18n.avbpubkey

报错信息:avbtool: Adding hashtree_footer failed: Key is wrong size for algorithm SHA256_RSA4096.
```

署名パス: i18n Android13/12 パッケージ/モジュール/ランタイムI18n/apex、Android11 libcore/apex; 実行時間は常にバイニック/apex; アートワークは、on13/12、アート/ビルド/apex on11 を必要としません。 ソーステーブルには、prose が 3 つのモジュールを言うが空の btservices 行も存在します。

### 10.21 プリインストールされたアプリケーション {#1021-preinstalled-applications}

ユーザはアプリケーション権限をチェックするビルドを行います。 以下にエラーが表示されていない:標準の API/permission の遵守を確認した後にのみチェックを削除します。 デバッグ中に、変更がログに強制されます。 ユーザが adb を持たない場合、 boot-debug.img をブート (A/B boot_a/boot_b) に使用してください。 GKI は vendor_boot-debug.img を vendor_boot_a/vendor_boot_b に使用します。

```text
error: Please note that all your apps MUST be able to get permissions, Otherwise android cannot boot!

Android_SDK/device/rockchip/common$ git diff modules/gms.mk
   ifeq ($(strip $(TARGET_BUILD_VARIANT)), user)
     ifneq ($(strip $(BUILD_WITH_GOOGLE_GMS_EXPRESS)),true)
       $(warning ****************************************)
- $(error Please note that all your apps MUST be able to get permissions, Otherwise android cannot boot!)
       $(warning After confirming your apps, please remove the above error line!)
       $(warning ****************************************)

device/rockchip/common/modules/gms.mk:
# Enforce privapp-permissions whitelist only for user build.
PRODUCT_PROPERTY_OVERRIDES += \
    ro.control_privapp_permissions=enforce --> 改为
ro.control_privapp_permissions=log
```

プリバップ権限の許可リストではなく検索; APKパーティションに権限を追加します。 system_ext壁紙例は以下です。 RKDeviceTest、Lightning、StressTest、RKUpdateService は含まれていません。

```text
W PackageManager: Privileged permission
android.permission.READ_WALLPAPER_INTERNAL for package
com.google.android.apps.wallpaper (/system_ext/priv-app/WallpaperGoogle) not in
privapp-permissions allowlist
W PackageManager: Privileged permission
android.permission.SET_WALLPAPER_COMPONENT for package
com.google.android.apps.wallpaper (/system_ext/priv-app/WallpaperGoogle) not in
privapp-permissions allowlist
W PackageManager: Privileged permission
android.permission.CHANGE_OVERLAY_PACKAGES for package
com.google.android.apps.wallpaper (/system_ext/priv-app/WallpaperGoogle) not in
privapp-permissions allowlist
W PackageManager: Privileged permission android.permission.WRITE_SECURE_SETTINGS
for package com.google.android.apps.wallpaper (/system_ext/priv-app/WallpaperGoogle) not in privapp-permissions allowlist

Android_SDK/vendor/partner_gms$ git diff etc/permissions/privapp-permissions-google-system-ext.xml
+ <privapp-permissions package="com.google.android.apps.wallpaper">
+ <permission name="android.permission.READ_WALLPAPER_INTERNAL"/>
+ <permission name="android.permission.SET_WALLPAPER_COMPONENT"/>
+ <permission name="android.permission.CHANGE_OVERLAY_PACKAGES"/>
+ <permission name="android.permission.WRITE_SECURE_SETTINGS"/>
+ </privapp-permissions>
 </permissions>
```

### 10.22 事前チェック {#1022-pre-checks}

セーフモード: 起動アニメーションまたはロングプレスリスタート時にボリュームダウンを保持します。 lockdown: パスワード、設定→セキュリティと位置→ロック画面の設定→ロックダウンオプションを表示 暗号化: 設定→セキュリティ→暗号化と認証→タブレットを暗号化する。

## 11 GMSエクスプレス {#11-gms-express}

GMS Expressは、月間セキュリティ更新プログラムを提供しています。 表は、ソースレギュラー/ゴーサポートを保持します。 防腐剤は未定義で、可用性の証拠ではありません。

| チップ | Android12 普通/囲碁 | Android13 普通/神 | Android14 普通/囲碁 |
| --- | --- | --- | --- |
| RK3288 | Y/N | */N | N/N |
| RK3326 | Y/Y | */Y | * |
| RK3399 | Y/N | */N | */N |
| RK3562 | N/N | Y/Y | Y/Y |
| RK3566 | Y/Y | Y/Y | Y/Y |
| RK3576 | N/N | N/N | */N |
| RK3588 | Y/N | Y/N | Y/N |

### 11.1 アプリケーションとメンテナンス {#111-application-and-maintenance}

MADA および該当する Go addendum の資格が必要です。EDLA プロジェクトでは、以下の特別な設定を使用します。 エクスプレスには、月間セキュリティパッチ、GMS、および重要なAOSPベースラインの変更が含まれます。 顧客とOTA-updateエンドデバイスまたはRockchipが対応するサポートを中止します。 Express SDK は、資格の証拠で Rockchip の販売を通じて適用されます。

### 11.2 SDKおよび構成 {#112-sdk-and-configuration}

Android10コードから共有: すべてを再びダウンロードせずにマニフェストを切り替えます。 下記のファイル名ケースは保持されます。

```text
repo init -m Android10_Express.xml
# Android 11请使用Android 11的xml
repo init -m Android11_Express.xml
# Android 12请使用Android 12的xml
repo init -m Android12_express.xml
# Android 13请使用Android 13的xml
repo init -m Android13_Express.xml
# Android 14请使用Android 14的xml
repo init -m Android14_Express.xml

repo init --repo-url=ssh://git@www.rockchip.com.cn:2222/repo-release/tools/repo.git -u ssh://git@www.rockchip.com.cn:2222/Android_Qt/manifests.git -m Android10_Express.xml
# Android 11
repo init --repo-url=ssh://git@www.rockchip.com.cn:2222/repo-release/tools/repo.git -u ssh://git@www.rockchip.com.cn:2222/Android_R/manifests.git -m Android11_Express.xml
# Android 12
repo init --repo-url=ssh://git@www.rockchip.com.cn:2222/repo-release/tools/repo.git -u ssh://git@www.rockchip.com.cn:2222/Android_S/manifests.git -m Android12_express.xml
# Android 13
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_T/manifests.git -m Android13_Express.xml
# Android 14
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/manifests.git -m Android14_Express.xml

BUILD_WITH_GOOGLE_GMS_EXPRESS := true
```

マクロはRKアプリを削除し、アプリケーションを追加します。 GMSEXPRESS_BUILDは機能、ベースラインExpPlusを制御します。 PLUSの変更の前にカスタマイズの後でGoogle Exp+の条件を点検して下さい。 ソースは、可能な補助金を言及: 相談3PL; ないEDLA、約束ではありません。

```text
Android_SDK/vendor/rockchip/common$ git diff gms-express.xml
  <!-- These are configurations that should exist on GMS Express devices. -->
  <config>
- <feature name="com.google.android.feature.GMSEXPRESS_BUILD " />
+ <feature name="com.google.android.feature.GMSEXPRESS_PLUS_BUILD" />
  </config>
```

EDLAはExpressを使わないが、真のマクロではgms-express.xmlでフォームファクタ機能が有効になります。 バッテリーレス機器は、FTP GMS-Test-Suite/Exp+/batteryless.diff が必要です。 下記の各名前はcom.google.android.featureを持っています。接頭辞: Batteryless other_form_factor,batteryless_device;表示のover18in other_form_factor、large_displayが付いている電池;電池を抜いたオーバーオール3;電池なしの別表示other_form_factor、batteryless_device、headless_device。

```text
Android_SDK/vendor/rockchip/common$ git diff gms-express.xml
  <!-- These are configurations that should exist on GMS Express devices. -->
  <config>
- <feature name="com.google.android.feature.GMSEXPRESS_BUILD " />
+ <feature name="com.google.android.feature.ENTERPRISE_DEVICE" />
+ <feature name="com.google.android.feature.batteryless_device"/>
  </config>
```

## 12 ホスト構成 {#12-host-configuration}

### 12.1 Ubuntu ホスト環境 {#121-ubuntu-host-environment}

ソースは、Windowsではなく、Java、Python、Adb、fastboot、Aaptの設定でUbuntuホストが必要です。 RockchipのセキュリティパッチFTPとソースのフォローで印刷されたアクセスの詳細。 それらは新しく検証済みの資格情報や可用性保証ではありません。 アンドロイド12 +一般的な修正とツールは、`GMS-Test-Suite/Exp+`の下にあります。

| 住所 | 会員アカウント | パスワード |
| --- | --- | --- |
| ftp://ftp.rock-chips.com の使い方 | ツイッター | V3qTwMQ4YVの特長 |

ソースは、FTPから`Android_O_cts_env.tar.gz`をアンパックし、これらの変数を`~/.bashrc`に追加するか、`env`として保存し、テストの前に`source env`を実行することをお勧めします。 `Your_Name`を取り替えて下さい。 その後、 §12.2 のように adb、apt、fastboot を更新します。 最小原因テストの問題の下のバージョン。

```sh
export JAVA_HOME=/home/Your_Name/Software/jdk1.8.0_77 ## 注意替换Your_Name
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=${JAVA_HOME}/bin:$PATH
export PATH=/home/Your_Name/Software/android-sdk-linux/tools:$PATH
export PATH=/home/Your_Name/Software/android-sdk-linux/platform-tools:$PATH
export PATH=/home/Your_Name/Software/android-sdk-linux/build-tools/19.0.0:$PATH

$ aapt version
$ adb --version
$ fastboot --version
$ java --version
```

| Androidリリース | 最小限の adb | 最小のfastboot |
| --- | --- | --- |
| アンドロイド 10.0 | 29.0.6+ | 29.0.6+ |
| アンドロイド 11.0 | 30 | 30 |
| アンドロイド 12.0 | 31 | 31 |
| アンドロイド 12.1 (アンドロイド 12L) | 31 | 31 |
| アンドロイド 13 | 33 | 33 |

aaptが利用できなくなったら、C++の互換性ライブラリをインストールします。そうしないとCtsDeqpTestCasesは失敗するかもしれません。 それから、Pythonの開発、プロトコルバッファと仮想環境ツールをインストールします。 Python 3 は、最終パッケージが必要な場合もあります。

```sh
$ sudo apt-get install lib32stdc++6 lib32z1
$ sudo apt-get install python-dev
$ sudo apt-get install python-protobuf
$ sudo apt-get install protobuf-compiler
$ sudo apt-get install python-virtualenv
$ sudo apt-get install python-pip
$ sudo apt install virtualenv
```

### 12.2 ホスト環境トラブルシューティング {#122-host-environment-troubleshooting}

・・・ 仮想環境は作成できません。** VTSが作成できない場合、 ソースは pip2 で pip を指し、 pip で virtualenv をインストールすることをお勧めします。 これらは、歴史ある環境の操作であり、ここで実行されていない。

```sh
$ sudo apt autoremove python-virtualenv
$ sudo apt autoremove virtualenv
$ sudo ln -sf ~/.local/bin/pip2 /usr/bin/pip
$ pip install --user virtualenv
```

2 . adb、aapt、fastboot を更新します。** SDK ツールでそれらを置き換えます。 `Rockchip_Android_*_development_guide_V*_CN.pdf` を参照してください。 adb では、対応するバイナリを交換する前にサーバーを見つけ、停止します。 FTP アーカイブは`GMS-Test-Suite/sdk_tools.tar.gz`です。 古いfastbootは、`fastboot reboot fastboot`の次のエラーを報告することがあります。

```text
$ whereis adb
adb: /home/rockchip/Software/android-sdk-linux/platform-tools/adb
$ adb kill-server
fastboot: usage: unknown reboot target fastboot
```

3。 新規テストスイートには aapt2 が必要です。** 以下に 2 つのエラーが表示されます。 apt を探し、SDK `out/host/linux-x86/bin/aapt2` を Ubuntu で `/home/rockchip/Software/sdk_tools/aapt2` にコピーし、`chmod 775 aapt2` を実行します。 ソースは、完全なクローズコンテキストなしで、ビルドの抜粋を下回ることもできます。

```text
java.io.IOException: Cannot run program "aapt2": error=2, No such file or directory
E/AaptParser: aapt2 dump badging stderr: W/ziparchive(2284292): Unable to open 'badging': No such file or directory
$ which aapt
/home/rockchip/Software/sdk_tools/aapt

prebuilts/sdk/tools/Android.bp
cc_prebuilt_binary {
    name: "aapt2",
    host_supported: true,
    prefer: true,
    target: {
        linux: {
            srcs: ["linux/bin/aapt2"],
        },
        darwin: {
            srcs: ["darwin/bin/aapt2"],
        },
        windows: {
            srcs: ["windows/bin/aapt2.exe"],
        },
    },
```

**4. adb デバイスは許可を報告しません。** lsusb で VID/PID を入手し、実際の値が udev ルールに追加し、 adb ケーブルを再接続し、再度クエリを取り戻します。 `1f3a:1001` 以下は、ユニバーサル値ではなく、ソース例です。

```text
$ adb devices
List of devices attached
CKP0KUIQQ1 no permissions(missing udev rules? user is in the plugdev group);
see http://developer.android.com/tools/device.html

$ lsusb
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 070: ID 1f3a:1001 Onda (unverified)
## 获取adb设备识别码1f3a:1001
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub

$ sudo vim /etc/udev/rules.d/android.rules
SUBSYSTEM=="usb",ATTRS{idVendor}=="1f3a",ATTRS{idProduct}=="1001",MODE="0666"
## 添加adb设备注意替换1f3a:1001

$ adb devices
List of devices attached
CKP0KUIQQ1 device
```

**5. 速い装置は許可を報告しません。** 速いブーム モードの lsusb を実行し、VID/PID を加えて下さい;fastboot および adb モードは別の ID を使用します。

```text
$ fastboot devices
no permissions(missing udev rules? user is in the plugdev group); see [......]
Android Fastboot
```

6 . CtsUsesNativeLibraryTest の JNI エラー。** ソースの救済は、FTP `/GMS-Test-Suite/openjdk-11+28_linux-x64_bin.tar.gz` を使用した JDK 更新です。 エラーと検証出力:

```text
java.lang.RuntimeException: Error: A JNI error has occurred, please check your installation and try again
Exception in thread "main" java.lang.UnsupportedClassVersionError:
com/android/signapk/SignApk has been compiled by a more recent version of the Java Runtime (class file version 55.0), this version of the Java Runtime only recognizes class file versions up to 52.0

$ java --version
openjdk 11 2018-09-25
OpenJDK Runtime Environment 18.9 (build 11+28)
OpenJDK 64-Bit Server VM 18.9 (build 11+28, mixed mode)
$ whereis java
java: /usr/share/java /home/Rockchip/Software/jdk-11/bin/java
```

7 . Ubuntuのヒープ排気。** ソースは、ホストRAMの少なくとも16 GBを必要とし、再試行の前に再起動を示唆します。

```text
E/CommandScheduler: Java heap space
java.lang.OutOfMemoryError: Java heap space
${JAVA_BINARY} $RDBG_FLAG -Xmx16g -XX:+HeapDumpOnOutOfMemoryError -cp ${JAR_PATH} -DCTS_ROOT=${CTS_ROOT}
```

### 12.3 ドッカーテスト環境 {#123-docker-test-environment}

上記のUbuntuのセットアップの代替として、FTP `GMS-Test-Suite/xTS/tools/Docker`からDockerコンテナを取得してテストを実行します。

## 13 GMS認証試験 {#13-gms-certification-tests}

### 13.1 テスト前の準備 {#131-preparation-before-testing}

1. RockchipのAndroid SDKリリースノートに記載されているようにDUTをフラッシュします。
2. GMS で最初に起動すると遅くなります。待ちます。Setup Wizard で米国英語を選択、Wi-Fi を初期にスキップし、アメリカタイムゾーンを選択し、サインインしないようにし、ホームに到達します。
3. その後、Wi-FiとVPNをデバイスとUbuntuのホストの両方に接続します。 ホストはSSRを介して直接接続する必要があります。
4. CTS/GTS の前に GMS にサインインしないでください。 EEA Go `GtsRegulationComplianceTestCases` の単一テスト例外は、EEA のテストアカウントと、EEA 文書によると DuckDuckGo などの非 Google 検索エンジンが必要です。
5. 設定 → セキュリティ → Screenlock を None に設定します。
6. 物理的なキーボードを使うと、言語と入力→物理キーボード→バーチャル キーボードを表示できます。
7. 設定 → タブレット(電話) → 数値を繰り返し作成して、開発者のオプションを明らかにします。
8. 開発者のオプションを有効に → 目を覚ます.
9. 設定 → 位置を有効にします。
10. ディスプレイ → 最長の間隔に眠り、長いテストのための表示を薄暗くします。
11. ディスプレイを有効にします → 適応明るさ (ソースのAndroid 13要件).
12. 新しくなったアンドロイドcts-media-versionリソースを使用して、§14を参照してください。
13. 媒体のパッケージから `source copy_media.sh && source copy_image.sh` を実行するか、または `/tmp/android-cts-media/android-cts-media-1.4` の下に置くか。 Android 11+ はメディア 1.5 を必要とします。
14. VTSの前に、センサーの口径測定を確かめて下さい。 校正は、ファームウェアのアップグレード後に再確認します。 デバイスレベルと固定状態を非較正し、vendor_boot-debug.img をフラッシュして、これらのコマンドを使用します。

```text
$ adb root
adbd is already running as root
$ adb shell
console:/ $ cat /sys/class/sensor_class/accel_calibration
read error ## 未校准
console:/ $ echo 1 > /sys/class/sensor_class/accel_calibration ## 机器水平静止放置
console:/ $
console:/ $ cat /sys/class/sensor_class/accel_calibration
accel calibration: 166, -309, -177 ## 校准成功
```

15. 縦に物理的な肖像画の表示を置き、横に表示します。
16. これらのテスト(`Device must have screen lock disabled`)の前にPINスクリーンロックを設定しないでください。
17. SNが再起動後に変更されていない状態にするか確認します。§15.4を参照してください。
18. 新規テストの前にこの設定を繰り返します。

Note: §13.10 は、CTS-Verifier のインタラクティブなテストで PIN を別途必要としており、テストコンテキストを区別します。

### 13.2 テストコンソールを入力 {#132-enter-the-test-consoles}

```sh
Rockchip@Rockchip-pc:~/android-cts/tools$ ./cts-tradefed ## CTS测试终端
Rockchip@Rockchip-pc:~/android-vts/tools$ ./vts-tradefed ## VTS测试终端
Rockchip@Rockchip-pc:~/android-gts/tools$ ./gts-tradefed ## GTS测试终端
Rockchip@Rockchip-pc:~/android-sts/tools$ ./sts-tradefed ## STS测试终端
Rockchip@Rockchip-pc:~/android-apts-go/tools$ ./apts-tradefed ## APTS测试终端
```

### 13.3 デバイス間でテストをシャード {#133-sharded-testing-across-devices}

ほとんどのテストは `--shard-count` をサポートします。 電源損失や一台のデバイス上のハングが、そのレポートとモジュールのカウントを失うと警告します。 デバイスを安定化し、10分間実行し、それを切断して完全なレポートを入手し、複数のデバイス間で報告を再試行することをお勧めします。

```sh
run cts --shard-count 3 -s SN1 -s SN2 -s SN3 ## 3台机器同时跑CTS
```

### 13.4 モジュールやケースを除外 {#134-exclude-a-module-or-case}

```sh
run cts --exclude-filter "CtsViewTestCases"
run cts --exclude-filter "CtsViewTestCases android.view.cts.SurfaceViewSyncTests#testEmptySurfaceView"
```

### 13.5 フラッシュ GSI {#135-flash-gsi}

デバイスがロック解除されていることを確認し、ファストブートとフラッシュGSI system.imgプラスファームウェア内蔵のmisc.img;回復は工場出荷時のリセットを実行します。 ステップ1: bootloaderとアンロックを入力します。AVBの公開鍵を持つデバイスは、対応するロック解除文書が必要です。 ステップ2:リセットしてfastbootdを入力します。 ステップ3: フラッシュGSI;スペースがタイトな場合、製品を削除したり、product_a / product_bをA / Bまたは仮想A / Bの両方削除したりします。 下記のソース手順は実行されません。

```sh
adb reboot bootloader
fastboot oem at-unlock-vboot ## 对于烧写过avb公钥的客户，请参考对应的文档解锁。
fastboot reboot fastboot ## 此时将进入fastbootd
## (可选)对于分区空间紧张的设备，可以先执行本条命令删除product分区后再烧写GSI
fastboot delete-logical-partition product
## 对于使用A/B，虚拟A/B的设备，需要同时删除product_a/product_b
fastboot delete-logical-partition product_a
fastboot delete-logical-partition product_b
fastboot flash system system.img
## 烧misc.img恢复出厂设置(否则机器开机可能卡在加载界面)，misc是固件一起编译出来的
fastboot flash misc misc.img
## VTS测试：GKI固件烧写vendor_boot-debug.img到vendor_boot分区；非GKI固件烧写boot-debug.img到boot分区
fastboot flash vendor_boot vendor_boot-debug.img
## 烧写成功后，重启
fastboot reboot
```

1. DSU(動的システム更新)は、別のオプションで、デフォルトで有効になっていると記述されます。 メモリを消費する。ソースのディスクワージは2G DDR以下で使用し、Androidのドキュメントを参照する。
2. VTSは、boot-debug.imgをブート、またはvendor_boot-debug.imgのvendor_bootでGKIに必要としており、デバイスのロック解除を続けます。
3. CTS-ON-GSI では、これらのデバッグイメージを必要としません。
4. 署名付きで始まる公式のGoogle GSI画像とリリースビルドGKIブートイメージを使用します。
5. GSIが起動しない場合は、適切なデバッグイメージをフラッシュし、adb/serial を介してログカットを収集します。

| ソースバージョン識別子 | ダウンロードの説明 |
| --- | --- |
| アンドロイド11-gsi | アンドロイド11 PAB GSI。 aosp_arm64-imgを検索 |
| アンドロイド12gsi | アンドロイド12 PAB GSI。 aosp_arm64-imgを検索 |
| アンドロイド13-gsi | アンドロイド13 PAB GSI。 aosp_arm64-imgを検索 |
| アンドロイド13-gsi | アンドロイド14 PAB GSI。 aosp_arm64-imgを検索 |

Android 14行はまだソースのAosp-android13-gsiと言います。 ダウンロードバージョンを推測するのではなく、矛盾が保持されます。

### 13.6 VTS/CTS-ON-GSI のためのロックの状態 {#136-lock-state-for-vts--cts-on-gsi}

- CTS/GTS:完全なOEMのファームウェア、`fastboot oem at-lock-vboot`のテストの前にロックを使用して下さい。
- CTS-on-GSI:ロック解除、フラッシュGSI、テストのためにロックします。 ソースは、明示的にGSI後にAndroid 13 +を解除することを拒否します。
- VTS:ロック解除、フラッシュブートデバッグ、GSI、ロック解除の滞在。

CTS-on-GSIは、SDKと同じくらい、セキュリティパッチレベルで署名済み- GSI を使用する必要があります。そうしないと、再起動は起動を防ぎます。 GSI の後、セキュリティパッチは元のファームウェアではなく GSI を反映しています。 アンドロイド11/12 CTSとCTS-on-GSIは、上記のようにロックするか、これらの障害を示す必要があります。 Android 13 + CTS-ON-GSIはロックを必要としません。

```text
CtsKeystoreTestCases
android.keystore.cts.KeyAttestationTest#testEcAttestation
android.keystore.cts.KeyAttestationTest#testRsaAttestation
android.keystore.cts.KeyAttestationTest#testEcAttestation_DeviceLocked
android.keystore.cts.KeyAttestationTest#testRsaAttestation_DeviceLocked

console:/ $ getprop | grep ro.boot.verifiedbootstate
[ro.boot.verifiedbootstate]: [orange] ## 属性值orange表示机器未锁定
[ro.boot.verifiedbootstate]: [green] ## 属性值green表示机器已锁定
console:/ $ getprop | grep ro.boot.vbmeta.device_state
[ro.boot.vbmeta.device_state]: [unlocked] ## 属性值unlocked表示机器未锁定
[ro.boot.vbmeta.device_state]: [locked] ## 属性值locked表示机器已锁定
```

### 13.7 VTSの {#137-vts}

また、Google、3PLまたはRockchip FTPとboot-debug.imgからAOSP system-xxx-signed.imgに署名しました。 AVB が有効になっていると、パッケージ化された出力はロックデック/Image-xxx の下にある。上記の GKI デバッグのバリアントを参照してください。

| 試験パッケージ | 実行する | 再試行 | 単一テスト |
| --- | --- | --- | --- |
| アンドロイドvts-xxx-arm_64zip | `run vts` | `run retry --retry 0` | `run vts -m module_name -t case_name` |

### 13.8 CTS-ON-GSI(ノンジ) {#138-cts-on-gsi}

上記にGSIを署名したフラッシュ。 ソースは、Android 10 以前で使用されるパッケージから現在のテーブルを区別します。

| 試験パッケージ | 実行する | 再試行 | 単一テスト |
| --- | --- | --- | --- |
| アンドロイドcts-xxx-arm_64.zip | `run cts-on-gsi` | `run retry --retry 0` | `run cts-on-gsi -m module_name -t case_name` |

アンドロイド10以前:

| 試験パッケージ | 実行する | 再試行 | 単一テスト |
| --- | --- | --- | --- |
| アンドロイドvts-xxx-arm_64zip | `run cts-on-gsi` | `run retry --retry 0` | `run cts-on-gsi -m module_name -t case_name` |

### 119. カートに入れる {#139-cts}

上記のように構成されている完全なユーザーのファームウェアを使用します。

| 試験パッケージ | 実行する | 再試行 | 単一テスト |
| --- | --- | --- | --- |
| アンドロイドcts-_xxx-linux_x86アーム.zip | `run cts` | `run retry --retry 0` | `run cts -m module_name -t case_name` |

### 13.10 CTS の整流器 {#1310-cts-verifier}

上記の完全なユーザーファームウェアを使用します。 パッケージ `android-cts-verifier-xx_xx-linux_x86-arm.zip` は手動実行、試行および単一テストを使用します。 各バージョンの状態を観察するために、次の順番を適用します。

1. インストールの前に:

```sh
adb shell settings put global hidden_api_policy 1
```

2. コマンドでインストールします。

```sh
adb install -r -g CtsVerifier.apk
```

3. アンドロイド10 +:

```sh
adb shell appops set com.android.cts.verifier android:read_device_identifiers allow
```

4. アンドロイド11 +:

```sh
adb shell appops set com.android.cts.verifier MANAGE_EXTERNAL_STORAGE 0
```

5. アンドロイド13 +:

```sh
adb shell am compat enable ALLOW_TEST_API_ACCESS com.android.cts.verifier
```

6. アンドロイド14 +:

```sh
adb shell appops set com.android.cts.verifier TURN_SCREEN_ON 0
```

7. システム時間を正しく設定して下さい。
8. CTS-Verifier では、フラッシュ後に設定ウィザードでPINを設定してください。 それ以外の場合は、エントリが欠落しているため、通知リスナーテストは失敗する可能性があります。
9. 報告: `/storage/emulated/0/VerifierReports/`。

パネルテストをコントロールするには、あらかじめPINが必要です。

### 13.11 GTSの特長 {#1311-gts}

構成されたユーザーのファームウェアを十分に使用して下さい。 設定ウィザードでVPN Wi-FiをGoogleに署名することなく接続します。 `echo $APE_API_KEY` でホスト環境と GTS キーを確認します。 3PLからkey.jsonを取得し、環境変数を設定。 ソースは、サービスアカウント認証の失敗とEDIの許可リスト登録をカバーします。

```text
$ vi .bashrc
export APE_API_KEY=/path/to/key.json ## 注意替换/path/to
Test failed due to failed service account authentication, please ensure service account key is installed and try again.

run gts -m GtsEdiHostTestCases
This device isn't Play Protect certified
Test failed due to unrecognized service account for this product, please submit an initial GTS report for this product with full EDI (run gts -m GtsEdiHostTestCases) at https://partner.android.com/approvals/upload-report and try again.
```

これを送る モジュールレポート(例:`android-gts/results/2023.01.01_01.01.01.zip`)を3PLにGoogleとEDIの許可リストにアップロードします。 応募作品は、こちらからの応募をお断りしております。

| 試験パッケージ | 実行する | 再試行 | 単一テスト |
| --- | --- | --- | --- |
| アンドロイド - Gts - xx.zip | `run gts` | `run retry --retry 0` | `run gts -m module_name -t case_name` |

検証キーのないデバイスは、ウィザードでVPN Wi-Fiを接続した後にこれを示すことができます。

```text
E/DynamiteLoaderV2Impl( 4625): gzh: Can't load code for GoogleCertificates.apk
E/GoogleCertificates( 4625): Failed to get Google certificates from remote
E/GoogleCertificates( 4625): amh: Remote load failed. No local fallback found.
D/AndroidRuntime( 4813): Shutting down VM
E/AndroidRuntime( 4813): FATAL EXCEPTION: main
E/AndroidRuntime( 4813): Process: com.google.android.apps.restore, PID: 4813
E/AndroidRuntime( 4813): java.lang.SecurityException: GoogleCertificatesRslt: module init: Remote load failed. No local fallback found. (go/gsrlt)
```

### 13.12 GTS の整流器 {#1312-gts-verifier}

ソースは、Android 14 +がGTS-Verifierをテストしなくなったと述べています。 [GTS-Verifier](https://docs.partner.android.com/gms/testing/gts/gts-verifier?hl=en)を参照してください。

### 13.13 GTS インタラクティブ {#1313-gts-interactive}

ソースは、マニュアルGTS-Verifierテストを置き換えるとして、このAndroid 13 +要件について説明します。 オンデバイスプロンプトに従ってください。

| 試験パッケージ | 実行する | 再試行 | 単一テスト |
| --- | --- | --- | --- |
| アンドロイド - Gts - xx.zip | `run gts-interactive` | `run retry --retry 0` | `run gts-interactive -m module_name -t case_name` |

### 13.14 STSの特長 {#1314-sts}

構成済みの userdebug ファームウェアを完全に使用してください。 不具合については、SDK Android のセキュリティパッチガイドを参照してください。 ソースは、STS ZIPパスワードとして`sts`を提供します。 [Androidのセキュリティ掲示板](https://source.android.com/docs/security/bulletin/asb-overview)で関連するパッチを見つけます。

| 試験パッケージ | 実行する | 再試行 | 単一テスト |
| --- | --- | --- | --- |
| アンドロイドsts-xx.zip | `sts-dynamic-full` | `run retry --retry 0` | `run sts -m module_name -t case_name` |

### 13.15 GOATSのパフォーマンステスト {#1315-goats-performance-test}

構成済みの userdebug ファームウェアを完全に使用してください。 カーネルをClangでコンパイルし、このソースパッチを適用します。 ライセンスヘッダは、コードのライセンスヘッダが保存されます。

```diff
diff --git a/drivers/video/rockchip/rga2/Kconfig b/drivers/video/rockchip/rga2/Kconfig
index efc1ef6..3458051 100644
--- a/drivers/video/rockchip/rga2/Kconfig
+++ b/drivers/video/rockchip/rga2/Kconfig
@@ -1,5 +1,5 @@
 # SPDX-License-Identifier: GPL-2.0
-menu "RGA2"
+menu "RGA2G"
 depends on ARCH_ROCKCHIP
 config ROCKCHIP_RGA2
```

### 13.16 APTS(アットホーム) {#1316-apts}

完全な userdebug ファームウェアを使用します。 Android 12+ Go デバイスは、GOATS ではなく新しいAPTSパフォーマンステストを使用します。 対応するユーザーファームウェアの指紋を供給し、再試行はサポートされていません。 ソースの指紋は、テキストを追加することなく保存された`user/release`で終了します。

| パッケージ | コマンドをテストする | 単一テスト |
| --- | --- | --- |
| アンドロイドapts-go.zip | `run test/approval-go --fingerprint-swap google/wembley/wembley:12/SP1A.210712.001/7539480:user/release` | `run test/approval-go --test-case app-start-cold-3p` |

### 13.17 BTSの {#1317-bts}

2018-04-01 の認証デバイスで必要となる Android BTS (Build Test Suite) のソースレコード。 [Partner ドキュメント](https://support.google.com/androidpartners_gms/answer/9027630?hl=en) を参照してください。 グーグルが解析できないupdate.imgをアップロードしないでください。 プロセスの3PLを参照してください。 これらの画像を、指紋後に名前を付けたディレクトリに置き、`:` と `/` を `~` に置き換えて、それを ZIP します。

```text
rockchip~rk3326_qgo~rk3326_qgo~10~QD1A.190821.014.C2~201911~user~release-keys$ ls
boot-debug.img boot.img dtbo.img misc.img recovery.img super.img vbmeta.img
```

仮想A/B GMSファームウェアはrecovery.imgがありません。 GKIはvendor_boot.imgおよびinit_boot.imgを取り替えるboot-debug.imgを、vendor_boot-debug.img要求します。

GMS 試験を通したにもかかわらず、BTS によって検出された PHA (有害なアプリケーション) で拒否されたソースレポート製品です。 事前にGoogle Playがインストールしたアプリのチェックを再生し、3PL / TAMと調整するのがおすすめです。 こちらからアプリやファームウェアがアップロードされていない

## 14 ローカルメディアパッケージテスト {#14-local-media-package-tests}

### 14.1 CTS ローカルメディア {#141-cts-local-media}

ローカルメディアはネットワークの問題やビデオスタートの遅延を回避します。 Google の指示に従って、または FTP `GMS-Test-Suite/xTS/CTS_local_media_package` から入手してください。

1. メディア1.5とオンラインテストメディアパッケージをダウンロードします。
2. デバイススカードにオンラインテストメディアをプッシュします。
3. 抽出媒体 1.5 に Ubuntu `/tmp/android-cts-media/android-cts-media-1.5`.
4. 実際のパスで、以下に単一テストコマンドを使用します。 ソース抽出パスは、そのコマンドパスと異なる。両方が保持され、使用前に調整する必要があります。

```sh
$ adb push CtsMediaTestCases /sdcard/
run cts -m CtsMediaTestCases \
--module-arg CtsMediaTestCases:config-url:https://storage.googleapis.com/cts_media/DynamicConfig_local.json \
--module-arg CtsMediaTestCases:local-media-path:/tmp/android-cts-media-1.5
```

### 14.2 GTS ローカルメディア {#142-gts-local-media}

ネットワークの問題やビデオスタートの遅延を回避するのは、同様に。 Google の指示か FTP `GMS-Test-Suite/xTS/GTS_local_media_package` によってそれを得て下さい。

1. GtsExoPlayerTestCases、GtsYouTubeTestCases、GtsMediaTestCasesをダウンロードしてください。
2. ローカルメディアをスカードに押します。
3. 下記のコマンドを実行します。
4. 単一テストでは、モジュール名を置き換えます。 ソース例は WvtsDeviceTestCases です。

```sh
$ adb push gts test wvmedia /sdcard/
run gts \
--module-arg GtsExoPlayerTestCases:config-url:https://storage.googleapis.com/exoplayer-test-media-1/gen-4/dynamic-config-sdcard-1.0.json \
--module-arg "GtsYouTubeTestCases:skip-media-download:true" \
--module-arg "GtsYouTubeTestCases:instrumentation-arg:media-path:=/sdcard/test" \
--module-arg "GtsMediaTestCases:instrumentation-arg:media-path:=file:///sdcard/wvmedia"

run gts -m WvtsDeviceTestCases \
--module-arg WvtsDeviceTestCases:config-url:https://storage.googleapis.com/exoplayer-test-media-1/gen-4/dynamic-config-sdcard-1.0.json \
--module-arg "WvtsDeviceTestCases:instrumentation-arg:media-path:=file:///sdcard/wvmedia"
```

ローカルメディアでソーステストを失敗する:

```text
WvtsDeviceTestCases
com.google.android.wvts.WidevineH264PlaybackTests#testL3WithUHD60
com.google.android.wvts.WidevineH264PlaybackTests#testClearWithUHD60
com.google.android.wvts.WidevineVP9WebMPlaybackTests#testVP9WebMCencSuperFramesL3WithUHD30
com.google.android.wvts.WidevineVP9WebMPlaybackTests#testVP9WebMProfile210bitCencSuperFramesL3With1080P30
com.google.android.wvts.WidevineVP9WebMPlaybackTests#testVP9WebMCencSubSampleL3WithUHD60
```

§12–14のソース参照(パートページは、認定アカウントが必要な場合があります):

- [EEA 選択画面](https://docs.partner.android.com/gms/policies/restricted/eea-builds?hl=en#choice-screen)
- [Android 11 GSI](https://ci.android.com/builds/branches/aosp-android11-gsi/grid?legacy=1&selected-targets=aosp_arm64-userdebug)
- [Android 12 GSI](https://ci.android.com/builds/branches/aosp-android12-gsi/grid?legacy=1&selected-targets=aosp_arm64-userdebug)
- [Android 13 GSI](https://ci.android.com/builds/branches/aosp-android13-gsi/grid?legacy=1&selected-targets=aosp_arm64-userdebug)
- [Android 14 GSI](https://ci.android.com/builds/branches/aosp-android14-gsi/grid?legacy=1&selected-targets=aosp_arm64-userdebug)
- [VTS/トレブル](https://docs.partner.android.com/gms/testing/vts/treble-compliance?hl=en#sample-test-flor-without-dsu)
- [CTS-Verifier 設定](https://source.android.com/docs/compatibility/cts/verifier?authuser=2#setup)
- [パートナービルド](https://partner.android.com/approvals/builds?a=1991659975&pli=1)
- [CTSローカルメディアの設定](https://source.android.com/docs/compatibility/cts/run-locally#sd-setup)
- [CTSメディア1.5](https://dl.google.com/dl/android/cts/android-cts-media-1.5.zip)
- [CtsMediaTestCases](https://storage.googleapis.com/cts_media/CtsMediaTestCases.zip)
- [GTSメディアテスト](https://docs.partner.android.com/gms/testing/gts/running-gts?hl=en#run-media-tests)
- [GtsExoPlayerTestCases media](https://storage.googleapis.com/exoplayer-test-media-1/gen-4/exoplayer-gts-media.zip) の動画を再生する
- [GtsYouTubeTestCases media](https://storage.googleapis.com/youtube-test-media/gts/GtsYouTubeTestCases-media-1.2.zip)
- [GtsMediaTestCases media](https://storage.googleapis.com/gts_media/wvmedia-gts-media.zip)

ソース DSU ハイパーリンクは、malformed: `http://https//source.android.com/devices/tech/ota/dynamic-system-updates`. クリック可能なリンクではなくテキストとして保持されます。 Android 14 GSIテーブルラベルは、PDFハイパーリンクターゲットアンドロイド14としてAndroid13と言います。 どちらも明示的に区別されます。

## 15 プロダクト カスタム化 {#15-product-customization}

### 15.1 GMSバンドルを更新 {#151-update-the-gms-bundle}

ソースは、バンドルをアンパックし、一致するAPKを削除し、バージョン管理にAPKを追加し、手動での比較と統合のためのローカル変更を検査します。 そのコメントは、`*x86*apk`の除去を呼び出します “32ビットアプリケーションを削除します”; このファイル名パターンは、すべての32ビットアプリケーションを選択するために仮定されなければなりません. オリジナルのコマンドとコメントは、検証のために保存されます。

```sh
Android_SDK$ unzip -o gms-oem-U-14-202403.zip -d vendor/
Android_SDK/vendor/partner_gms$ find . -name "*x86*apk" | xargs rm -rf ## 删除32Bit应用
Android_SDK/vendor/partner_gms$ find . -name "*.apk" | xargs git add
Android_SDK/vendor/partner_gms$ git status ./ ## 查到本地修改差异，手动比对再合入
```

### 15.2 システム構成の点検 {#152-inspect-system-configuration}

FTPツール`/GMS-Test-Suite/xTS/tools/OverlayTools.apk`はシステムとアプリケーションの設定を表示し、適切なデータタイプを選択します。

```sh
am start -n cn.jcassistant.overlaytools/.MainActivity --es pkg android --es cfg config_automatic_brightness_available
```

### 15.3 RKSDKバージョンを読み込む {#153-read-the-rksdk-version}

プロパティを読んでください。

```sh
getprop | grep ro.rksdk.version
```

```text
device/rockchip/common/device.mk:
ro.rksdk.version=ANDROID$(PLATFORM_VERSION)_RKR5
```

### 15.4 デバイスシリアル番号ネーミングルール {#154-device-serial-number-naming-rules}

SN をプログラムするために bootloader モードを入力します。 SDK ツールは `RKTools/windows/RKDevInfoWriteTool-1.3.0.7z` です。 ソースは、`.`や`_`などのシンボルを除く、6〜14バイトのRockchipの長さ制限、およびパターン`^[A-Za-z0-9]+$`が必要です。 パターン自体は、主要な数字を許し、ソースバッファの長さは33です。 これらは、偽物からの差が保持されます。 バッファサイズは、許可されたSNの長さとして解釈されてはならない。

```text
hardware/rockchip/drmservice/Android.mk:
# Verify sn with pattern "^[A-Za-z0-9]+$"
ifeq ($(BUILD_WITH_GOOGLE_MARKET), true)
LOCAL_CFLAGS += -DENABLE_SN_VERIFY
endif

hardware/rockchip/drmservice/drmservice.c:
#define SERIALNO_PATTERN "^[A-Za-z0-9]+$"
#define SERIALNO_BUF_LEN 33

CtsAppSecurityHostTestCases
android.appsecurity.cts.AccessSerialNumberTest#testGetSerialReturnsExpectedFormat
CtsUsbTests
com.android.cts.usb.TestUsbTest#testUsbSerialReadOnDeviceMatches
```

### 15.5 システム API レベルを変更 {#155-change-the-system-api-level}

現在の API レベルを読んで、以下の設定を使用して変更します。 ソースは、Android 14 + RockchipプラットフォームがGRFを追加し、`BOARD_SHIPPING_API_LEVEL`を必要とする状態を述べています。 そうでなければ、リストされたテストは失敗します。

```sh
getprop | grep first_api_level
```

```text
device/rockchip/rk3588/rk3588_t/rk3588_t.mk:
PRODUCT_SHIPPING_API_LEVEL := 34

build/make/core/main.mk:
ifdef PRODUCT_SHIPPING_API_LEVEL
ADDITIONAL_VENDOR_PROPERTIES += ro.product.first_api_level=$(PRODUCT_SHIPPING_API_LEVEL)
endif

device/rockchip/rk3588/BoardConfig.mk:
BOARD_SHIPPING_API_LEVEL := 34

build/make/core/main.mk:
ifdef BOARD_SHIPPING_API_LEVEL
ADDITIONAL_VENDOR_PROPERTIES += ro.board.first_api_level=$(BOARD_SHIPPING_API_LEVEL)
endif

GtsOsTestCases
com.google.android.os.gts.GoogleRequirementFreezeTest#testChipsetInfo
```

### 15.6 マッチシステムdpiとアプット {#156-match-system-dpi-and-aapt}

`ro.sf.lcd_density`と`PRODUCT_AAPT_PREF_CONFIG`の不一致により、以下の不具合が生じる; ソースを参照してGoogle標準を満たしている必要があります。 `wm size`の物理画面サイズと解像度から理想的なdpiを計算し、標準的なdpi/aaptマッピングを参照してください。 計算された200 dpiの場合、ソースは`PRODUCT_AAPT_CONFIG`にまた現わなければならない近くの213 dpi (tvdpi)を選びます。

```text
CtsThemeHostTestCases
android.theme.cts.ThemeHostTest#testThemes
FAILURE: junit.framework.AssertionFailedError: 36 failures in theme test

device/rockchip/rk3588/rk3588_t/rk3588_t.mk:
PRODUCT_PROPERTY_OVERRIDES += ro.sf.lcd_density=213
PRODUCT_AAPT_PREF_CONFIG := tvdpi

device/rockchip/common/device.mk:
PRODUCT_AAPT_CONFIG ?= normal large xlarge hdpi tvdpi xhdpi xxhdpi
```

### 15.7 クライアントベースを変更 {#157-change-clientidbase}

独自のMADA/EDLA認証情報に従って`ro.com.google.clientidbase`を設定してください。Rockchipの`android-rockchip`を使用しないでください。 以下は、ソースの例だけです。 ビルド結果は`out/target/product/rk3588s_t/system/build.prop`です。

```text
Android_SDK/vendor/rockchip/common$ git diff gms/gms.prop
+ro.com.google.clientidbase=android-rockchip

device/rockchip/common/modules/gms.mk:
ifeq ($(strip $(BUILD_WITH_GOOGLE_MARKET)), true)
......
$(warning Please set client id with your own MADA ID!)
TARGET_SYSTEM_PROP += vendor/rockchip/common/gms/gms.prop
```

### 15.8 ro.product.*** プロパティを変更 {#158-change-roproduct-properties}

```text
[ro.product.brand]: [rockchip]
[ro.product.device]: [rk3588_t]
[ro.product.manufacturer]: [rockchip]
[ro.product.model]: [rk3588_t]
[ro.product.name]: [rk3588_t]

build/make/core/product.mk:
_product_single_value_vars += \
    PRODUCT_SYSTEM_NAME \
    PRODUCT_SYSTEM_MODEL \
    PRODUCT_SYSTEM_DEVICE \
    PRODUCT_SYSTEM_BRAND \
    PRODUCT_SYSTEM_MANUFACTURER \

build/make/core/sysprop.mk:
$(if $(filter system,$(1)),\
    echo "ro.product.$(1).brand=$(PRODUCT_SYSTEM_BRAND)" >> $(2);\
    echo "ro.product.$(1).device=$(PRODUCT_SYSTEM_DEVICE)" >> $(2);\
    echo "ro.product.$(1).manufacturer=$(PRODUCT_SYSTEM_MANUFACTURER)" >> $(2);\
    echo "ro.product.$(1).model=$(PRODUCT_SYSTEM_MODEL)" >> $(2);\
    echo "ro.product.$(1).name=$(PRODUCT_SYSTEM_NAME)" >> $(2);\
,\
    echo "ro.product.$(1).brand=$(PRODUCT_BRAND)" >> $(2);\
    echo "ro.product.$(1).device=$(TARGET_DEVICE)" >> $(2);\
    echo "ro.product.$(1).manufacturer=$(PRODUCT_MANUFACTURER)" >> $(2);\
    echo "ro.product.$(1).model=$(PRODUCT_MODEL)" >> $(2);\
    echo "ro.product.$(1).name=$(TARGET_PRODUCT)" >> $(2);\ ## 工程lunch选项结果

build/make/core/product_config.mk:
TARGET_DEVICE := $(PRODUCT_DEVICE) ## 工程lunch选项结果
ifndef PRODUCT_SYSTEM_NAME
PRODUCT_SYSTEM_NAME := $(PRODUCT_NAME)
endif
ifndef PRODUCT_SYSTEM_DEVICE
PRODUCT_SYSTEM_DEVICE := $(PRODUCT_DEVICE)
endif
ifndef PRODUCT_SYSTEM_BRAND
PRODUCT_SYSTEM_BRAND := $(PRODUCT_BRAND)
endif
ifndef PRODUCT_SYSTEM_MODEL
PRODUCT_SYSTEM_MODEL := $(PRODUCT_MODEL)
endif
ifndef PRODUCT_SYSTEM_MANUFACTURER
PRODUCT_SYSTEM_MANUFACTURER := $(PRODUCT_MANUFACTURER)
endif

device/rockchip/rk3588/rk3588_t/rk3588_t.mk:
PRODUCT_NAME := rk3588_t
PRODUCT_DEVICE := rk3588_t
PRODUCT_BRAND := rockchip ## 修改PRODUCT_BRAND值
PRODUCT_MODEL := rk3588_t
PRODUCT_MANUFACTURER := rockchip

out/target/product/rk3588s_t/system/build.prop
out/target/product/rk3588s_t/vendor/build.prop
```

最終的な2つのパスは出力をビルドします。 これらは、完全なスタンドアローンの Makefile ではなく、省略されたコンテキストと元の continuations/comments でソース構成の抜粋です。

### 15.9 ビルド指紋を変更 {#159-change-the-build-fingerprint}

```text
build/make/core/sysprop.mk:
ifeq (,$(strip $(BUILD_FINGERPRINT)))
ifdef ROCKCHIP_BUILD_NUMBER
BF_BUILD_NUMBER := $(ROCKCHIP_BUILD_NUMBER)
else
ifeq ($(strip $(HAS_BUILD_NUMBER)),false)
BF_BUILD_NUMBER := $(BUILD_USERNAME)$$($(DATE_FROM_FILE) +%m%d%H%M)
else
BF_BUILD_NUMBER := $(file <$(BUILD_NUMBER_FILE))
endif
endif
BUILD_FINGERPRINT := $(PRODUCT_BRAND)/$(TARGET_PRODUCT)/$(TARGET_DEVICE):$(PLATFORM_VERSION)/$(BUILD_ID)/$(BF_BUILD_NUMBER):$(TARGET_BUILD_VARIANT)/$(BUILD_VERSION_TAGS)
endif
```

指紋フィールドを変更するには、下の場所にマクロを編集します。 `TARGET_PRODUCT` と `TARGET_BUILD_VARIANT` は、`lunch <product_name>-<build_variant>` から来ています。

```text
device/rockchip/rk3588/rk3588_t/rk3588_t.mk: PRODUCT_BRAND := rockchip
build/make/envsetup.sh: TARGET_PRODUCT=$product \
build/make/core/product_config.mk: TARGET_DEVICE := $(PRODUCT_DEVICE)
device/rockchip/rk3588/rk3588_t/rk3588_t.mk: PRODUCT_DEVICE := rk3588_t
build/make/core/version_util.mk: PLATFORM_VERSION := $(PLATFORM_VERSION_LAST_STABLE)
build/make/core/version_defaults.mk: PLATFORM_VERSION_LAST_STABLE := 13
build/make/core/build_id.mk: BUILD_ID=TQ3C.230805.001.B2
build/make/envsetup.sh: TARGET_BUILD_VARIANT=$variant \

```

ソースは、認証後に交換されていない、GMS/EDLA認定製品のためのユニークな指紋が必要です。 ASCII、スペースなし、および最初の`PRODUCT_BRAND`フィールドのアンダースコアなしの7ビットASCIIを指定する。それ以外の場合は、ストア認識を再生する。 失敗例は以下のとおりです。

```text
CtsOsTestCases
android.os.cts.BuildVersionTest#testBuildFingerprint
Rockchip_Worship_Player/rk3399_t/rk3399_t:13/TQ2B.230505.005.A1/202303:user/release-keys
junit.framework.ComparisonFailure: expected:<Rockchip[ Worship ]Player> but was:<Rockchip[_Worship_]Player>
PRODUCT_BRAND := Rockchip_Worship_Player
```

### 15.10 データファイルシステムの変更 {#1510-change-the-data-filesystem}

ソースは、GMS/EDLA が ext4 をサポートしていないと述べ、ユーザデータに対して暗号化された f2fs が必要です。 Android 14 では、カーネル-5.15 以降では、 /metadata と /data (userdata) の f2fs も必要です。 これらのステートメントは、ソースバージョンのスコープを保持し、すべてのAndroidリリースの現在の認証ルールを侵害しません。 チェック:

```sh
$ adb shell cat vendor/etc/fstab.rk30board | grep userdata
```

```text
CtsSecurityHostTestCases
android.security.cts.MetadataEncryptionTest#testMetadataEncryptionIsEnabled
java.lang.AssertionError: Metadata encryption must be enabled
```

解像度: userdata は暗号化フラグを運ぶ必要があります。 ソースは、デフォルト f2fs 設定が既に暗号化されていると言います。 フラグは続きます。

```text
fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,checkpoint=fs
```

- `fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized`:暗号化アルゴリズムと最適化。
- `keydirectory=/metadata/vold/metadata_encryption`: キーファイルディレクトリ。
- `checkpoint=fs`: UDC (ユーザーデータチェックポイント)、データ分割ロールバックをサポート。

起動が仮想 A/B を有効にした後に失敗した場合、ユーザデータファイルシステムの設定を一貫して保持します。 ソースログ:

```text
DEBUG: Cmdline: /system/bin/credstore /data/misc/credstore
DEBUG: pid: 720, tid: 720, name: credstore >>> /system/bin/credstore <<<
DEBUG: uid: 1076
DEBUG: tagged_addr_ctrl: 0000000000000001 (PR_TAGGED_ADDR_ENABLE)
DEBUG: signal 6 (SIGABRT), code -1 (SI_QUEUE), fault addr --------
DEBUG: Abort message: 'Check failed: chdir(data_dir.c_str()) != -1 chdir: /data/misc/credstore: No such file or directory' 
```

ソースは、同意するすべての3つの場所(すべてのf2fsまたはすべてのext4)を必要とします。 そのext4 言及は、ブート診断に懸念し、上記の認定要件と同じ要求ではありません。 認定例は f2fs のままです。

```text
device/rockchip/rk3588/device.mk:
BOARD_USERDATAIMAGE_FILE_SYSTEM_TYPE := f2fs

device/rockchip/rk3588/rk3588_t/recovery.fstab_AB:
/dev/block/by-name/userdata /data f2fs defaults defaults

device/rockchip/common/scripts/fstab_tools/fstab.in:
/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065
```

### 15.11 USBカメラを前後に構成 {#1511-configure-usb-camera-as-front-or-back}

フロントカメラとバックカメラ用のBACK用FRONTを使用します。 源のパッチ:

```diff
Android_SDK/hardware/interfaces/camera$ git diff device/3.4/default/ExternalCameraDevice.cpp
- const uint8_t facing = ANDROID_LENS_FACING_EXTERNAL;
+ const uint8_t facing = ANDROID_LENS_FACING_FRONT; ## 后摄配置ANDROID_LENS_FACING_BACK
UPDATE(ANDROID_LENS_FACING, &facing, 1);
```

### 15.12 USBマイクを内部マイクとして設定 {#1512-configure-usb-mic-as-an-internal-microphone}

デバイスには、内部またはUSBマイクが必要です。 USBマイクが唯一のマイクロフォンの場合、ソースは内部として設定する必要があります。 このセクションでは、これ以上のコマンドは提供しません。

### 15.13 バッテリーレス機器のパッチ {#1513-patches-for-batteryless-devices}

EDLA デバイスは、バッテリーが不足していることが多いです。 ソースは、`/GMS-Test-Suite/Exp+/batteryless.diff` と参照サポートのバッテリーレス デバイスが必要です。 パッチを適用してカーネルをコンパイルした後、GKIファームウェアのモジュールを置き換えます。

```sh
mv kernel-5.10/drivers/power/supply/test_power.ko mkcombinedroot/vendor_ramdisk/lib/modules/test_power.ko
```

```text
CtsStatsdAtomHostTestCases
android.cts.statsdatom.statsd.HostAtomTests#testFullBatteryCapacity
FAILURE: expected to be greater than: 0 but was: 0
```

ソースの解像度: `/sys/class/power_supply/***battery/charge_full` を 0 よりも大きいようにします。, 設定として説明 `battery_present=0`. CHARGE_FULLを0に設定するパッチで、両者をリコシエーションする必要があります。

```text
CtsStatsdAtomHostTestCases
android.cts.statsdatom.statsd.HostAtomTests#testRemainingBatteryCapacity
FAILURE: expected to be greater than: 0 but was: 0
```

`/sys/class/power_supply/test_battery/charge_counter`が0よりも大きいことを確認してください。

```text
VtsHalHealthV2_1TargetTest
PerInstance/HealthHidlTest#getHealthInfo_2_1/0_default
Expected: ((long)value.batteryFullChargeDesignCapacityUah) > (((long)100 * 1000)), actual: 100 vs 100000
batteryFullChargeDesignCapacityUah should be greater than 100 mAh, or 0 if unknown

Android_SDK/kernel-5.10/drivers/power/supply$ git diff test_power.c
-static int battery_status = POWER_SUPPLY_STATUS_DISCHARGING;
+static int battery_status = POWER_SUPPLY_STATUS_UNKNOWN;
 static int battery_health = POWER_SUPPLY_HEALTH_GOOD;
-static int battery_present = 1; /* true */
+static int battery_present = 0; /* true */
 case POWER_SUPPLY_PROP_CHARGE_FULL_DESIGN:
 case POWER_SUPPLY_PROP_CHARGE_FULL:
- val->intval = 100;
+ val->intval = 0;
```

ソースは、関連するAIDL健康テストの失敗を別々のパッチなしでリストします。 既にその16進数オブジェクトダンプが不完全であり、可視テキストは保持されます。

```text
VtsHalHealthTargetTest
Health/HealthAidl#getChargeCounterUah/0_android_hardware_health_IHealth_default
FAILURE:
hardware/interfaces/health/aidl/vts/functional/VtsHalHealthTargetTest.cpp:170: Failure
Value of: value
Expected: is >= 0
Actual: -1000

Health/HealthAidl#getHealthInfo/0_android_hardware_health_IHealth_default
FAILURE:
hardware/interfaces/health/aidl/vts/functional/VtsHalHealthTargetTest.cpp:413: Failure
Value of: value
Expected: is valid health info
Actual: 200-byte object <01-01 00-00 A0-25 26-00 40-4B 4C-00 03-00 00-00 02-00 00-00 01-00 00-00

Health/BatteryTest#ConnectedAgainstStatusFromHal/0_android_hardware_health_IHealth_default
FAILURE:
hardware/interfaces/health/aidl/vts/functional/VtsHalHealthTargetTest.cpp:592: Failure
Value of: SucceedOnce(gBatteryTestTimeout, testOnce)
Actual: false (BatteryStatus is DISCHARGING and power source is connected: ac=1, usb=1, wireless=0)
Expected: true
You may want to try again later when battery_status becomes stable.

Health/BatteryTest#ConnectedAgainstStatusInHealthInfo/0_android_hardware_health_IHealth_default
FAILURE:
hardware/interfaces/health/aidl/vts/functional/VtsHalHealthTargetTest.cpp:604: Failure
Value of: SucceedOnce(gBatteryTestTimeout, testOnce)
Actual: false (BatteryStatus is DISCHARGING and power source is connected: ac=1, usb=1, wireless=0)
Expected: true
You may want to try again later when getHealthInfo becomes stable.
```

### 15.14 ファームウェアとApex署名スクリプトを更新 {#1514-update-firmware-and-apex-signing-scripts}

Rockchipは、`/GMS-Test-Suite/xTS/tools/gms_certificate_tools.zip`でスクリプトを供給します。 PLATFORM_VERSIONを実際のAndroidリリースに設定します。 ソースは、`Enter password for`でプロンプトが表示された場合にEnterを押すと言います。 ソースの手順は、キーが生成されるか、置換されないだけ再現されます。

```text
Android_SDK/vendor$ unzip gms_certificate_tools.zip
Android_SDK/vendor$ cd gms_tools/
Android_SDK/vendor/gms_tools$ export PLATFORM_VERSION=14 ## 根据实际Android版本配置
Android_SDK/vendor/gms_tools$ ./apex_sig_gen.sh ## 提示输入密码"Enter password for"时直接Enter键
Android_SDK/vendor/gms_tools$ ./firmware_sig_gen.sh ## 提示输入密码"Enter password for"时直接Enter键

GtsApexSignatureVerificationTest
android.appsecurity.cts.ApexSignatureVerificationTest#testApexPubKeyIsNotWellKnownKey
GtsPackageSignatureTest
android.security.cts.PackageSignatureTest#testPackageSignatures
GtsPermissionTestCases
com.google.android.permission.gts.DefaultPermissionGrantPolicyTest#testDefaultGrantsWithRemoteExceptions
```

ソースの章で参照されるリンク(パート文書は、権限のあるアカウントが必要な場合があります):

- §15.4: [Android 13 CDD](https://source.android.com/docs/compatibility/13/android-13-cdd#32_soft_api_compatibility)
- §15.5: [Androidの要件/GRF](https://docs.partner.android.com/gms/policies/domains/reqs?authuser=3#updates_in_android_requirements_release)
- §15.6: [DPI計算機](https://ppi.ihei5.com/)
- §15.6: [Android 12 CDD dpi/aapt](https://source.android.com/docs/compatibility/12/android-12-cdd#37_runtime_compatibility)
- §15.9: [GMS 指紋](https://docs.partner.android.com/gms/building/integrating/gms-build#creating)
- §15.10: [アンドロイド14の仕切りの条件](https://docs.partner.android.com/gms/policies/vsr/vsr-14#device-partition-requirements)
- §15.13: [電池レス機器の対応](https://source.android.com/docs/core/power/batteryless)

## 16 共通テストの問題 {#16-common-test-issues}

### 16.1 プロキシエラー {#161-protobuf-error}

エラーログ:

```text
java.lang.NoSuchMethodError: 'com.google.protobuf.Parser
com.android.os.StatsLog$ConfigMetricsReportList.parser()'
at
android.media.mediaparser.cts.MediaParserHostSideTest.getAndClearReportList(MediaParserHostSideTest.java:294)
at
android.media.mediaparser.cts.MediaParserHostSideTest.setUp(MediaParserHostSideTest.java:79)
at junit.framework.TestCase.runBare(TestCase.java:140)
```

ソリューション:ターミナル構成は、SSH上のサーバーに転送することができます。 この環境変数をチェックしてください。

```text
env | grep LC_ALL
```

現時点では、それをアンインストールし、xTSパッケージを再度入力してください。例えば:

```text
unset LC_ALL
./cts-tradefed
```

### 16.2 多くのVTSモジュールは実行しません {#162-many-vts-modules-do-not-run}

エラーログ:

```text
xxx.config syntax error: unexpected 'newline'
```

書き込み可能なパーミッションまたはWindowsのフォーメーティングは、行末を変更できます。 Ubuntu で直接テストします。, WSL や仮想マシンではありません。. Ubuntu で unzip を使用してパッケージを抽出します。chmod 777 権限の変更を含む、それを変更しないでください。

### 16.3 セットアップウィザード Wi-Fi は、常にスキップできません {#163-setup-wizard-wi-fi-cannot-always-be-skipped}

パフォーマンスが悪いため、ソースはこのパッチを提供します。

```text
patch/frameworks/base/increase_waiting_time_for_setup_wizard.diff
```

### 承認後16.4認証は表示されません {#164-certification-not-displayed-after-approval}

プレイストア → 設定 → → 概要 → プレイ保護認証をチェックします。 典型的な原因は、プログラムされたキーまたはロック解除されたデバイスを欠落しています。 デフォルトは開発のために鍵が開きます。 パッチを生成する前に適用して、認証キーを書くとデバイスがロックされます。

```text
RKDocs/android/patches/gms/0001-libavb-Lock-the-device-when-the-device-init-or-write.patch
```

### 16.5 周囲光と適応性明るさ {#165-ambient-light-and-adaptive-brightness}

ターボ.apk と TurboOverlay.apk を組み合わせて統合するか、両方省略します。 省略した場合は、以下の差分でTURBO_PRELOADを削除してください。

```text
CtsDisplayTestCases
android.display.cts.BrightnessTest#testGetDefaultCurve
CtsDisplayTestCases
android.display.cts.BrightnessTest#testSetAndGetPerDisplay
java.lang.AssertionError: Failed to fetch first slider event. Is the
ambient brightness sensor working?
GtsFeaturesTestCases
com.google.android.features.gts.GoogleFeaturesTest#testFeatureTurboPreload
Device Health Services was missing but the
"com.google.android.feature.TURBO_PRELOAD" feature was found.
expected to be false
Device Health Services was found but the
"com.google.android.feature.TURBO_PRELOAD" feature was not, please reach out to
your Google contact
Android_SDK/vendor/partner_gms$ git diff etc/sysconfig/Android.bp
-prebuilt_etc {
- name: "sysconfig_turbo",
- product_specific: true,
- sub_dir: "sysconfig",
- src: "turbo.xml",
- filename_from_src: true,
-}
```

設定を有効にします → 表示 → 適応明るさ (Android 13の場合必須): `config_automatic_brightness_available`.

```text
dumpsys display | grep mAutoBrightnessAvailable
```

最初のクエリはtrueを返す必要があります。 下のマッピング戦略クエリは、物理MappingStrategy を表示すべきです。

```text
dumpsys display | grep MappingStrategy
PhysicalMappingStrategy
```

空の場合、TurboOverlay.apk がインストールされていることを確認してください。 `pm list package -f | grep turbo`を実行してTurbo.apkとTurboOverlay.apkをチェックします。

```text
package:/product/priv-app/Turbo/Turbo.apk=com.google.android.apps.turbo
package:/product/overlay/TurboOverlay.apk=com.rockchip.android.overlay.turbo
pm list features | grep com.google.android.feature.TURBO_PRELOAD
```

機能が提示されているかどうかを確認します。 配列 `config_autoBrightnessLevels` と `config_autoBrightnessDisplayValuesNits` は、同じ長さでなければなりません。上書きツール.apk でそれらを調べるか、下見を上書きしてください。

array-query メソッドを使用します。 6つのリストされた失敗のために、明るい周囲光のテストは、それから暗闇ライトで再試します。

```text
am start -n cn.jcassistant.overlaytools/.MainActivity --es pkg android --es cfg config_autoBrightnessLevels
am start -n cn.jcassistant.overlaytools/.MainActivity --es pkg android --es cfg config_autoBrightnessDisplayValuesNits

cmd overlay lookup android android:array/config_autoBrightnessLevels
cmd overlay lookup android android:array/config_autoBrightnessDisplayValuesNits
## 下面6个fail项需要:先调节环境光较亮测试,再调节环境光较暗retry测试
arm64-v8a CtsDisplayTestCases
android.display.cts.BrightnessTest#testNoColorSampleData
android.display.cts.BrightnessTest#testSliderEventsReflectCurves
armeabi-v7a CtsDisplayTestCases
android.display.cts.BrightnessTest#testSetAndGetPerDisplay
android.display.cts.BrightnessTest#testBrightnessSliderTracking
android.display.cts.BrightnessTest#testNoColorSampleData
android.display.cts.BrightnessTest#testSliderEventsReflectCurves
```

周囲の光センサーがなければ、設定で`android.hardware.sensor.light`を取除いて下さい:

```text
BOARD_LIGHT_SENSOR_SUPPORT := false
```

Turbo.apkは、Google Device Health Services、オプションのGMS要件機能に属しています。

### 16.6 再マウント障害 {#166-remount-failure}

固定されたデバイスは、これらのエラーを生成します。 再マウントする前にロック解除します。

```text
$ adb root
restarting adbd as root
$ adb remount
Skipping /system for remount
Skipping /vendor for remount
Skipping /product for remount
No partitions to remount
remount failed

$ adb remount
Device must be bootloader unlocked
```

### 16.7 失敗を造ります {#167-build-failures}

非4Gデバイスの設定:

```text
BUILD_WITH_GOOGLE_MARKET_ALL := false
```

ブランチは RK GMS Express ブランチではなく、 gms-mandatory.mk が欠如します。

Source method 1 は BUILD_WITH_GOOGLE_MARKET_ALL := を check_gms_env.sh の失敗にもかかわらず真に保ちます。 方法2はgms.mkをgms-mandatory.mkにコピーし、comms-suiteの包含を取除きます。 認証されたブランチをチェックしてください。

```text
device/rockchip/common/modules/gms.mk:100: error:
..."vendor/partner_gms/products/gms-mandatory.mk" does not exist.
Android_SDK/vendor/partner_gms/products$ cp gms.mk gms-mandatory.mk
Android_SDK/vendor/partner_gms/products$ git diff gms-mandatory.mk
-# GMS comms suite
-$(call inherit-product, $(ANDROID_PARTNER_GMS_HOME)/products/google_comms_suite.mk)
```

BOARD_SUPER_PARTITION_WARN_LIMIT:スーパーパーティションサイズを変更します。 ソースは、4Mb の複数の指定をします。 バイト評価の設定に対して、サイレント変換ではなく単位を検証します。

```text
RuntimeError: sum of sizes of ['system', 'system_dlkm', 'system_ext',
'vendor', 'vendor_dlkm', 'odm', 'odm_dlkm', 'product'] is greater than
BOARD_SUPER_PARTITION_SIZE:
977747968+15765504+207147008+251867136+8318976+897024+348160+2484719616 ==
3946811392 > 3932160000 == 3932160000
[ 99% 40908/40909] Target super fs image for debug:
out/target/product/rk3588s_s/super.img
Android_SDK/device/rockchip/common$ git diff BoardConfig_AB.mk
ifeq ($(PRODUCT_USE_DYNAMIC_PARTITIONS), true)
ifneq ($(PRODUCT_RETROFIT_DYNAMIC_PARTITIONS), true)
ifeq ($(BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE), true)
ifeq ($(BUILD_WITH_GO_OPT), true)
ifeq ($(strip $(TARGET_ARCH)), arm64) # arm64 go
BOARD_SUPER_PARTITION_SIZE := 2390753280
else # arm go
BOARD_SUPER_PARTITION_SIZE := 1971322880
endif
else # non-go
- BOARD_SUPER_PARTITION_SIZE := 3932160000
+ BOARD_SUPER_PARTITION_SIZE := 3963617280
endif
BOARD_ROCKCHIP_DYNAMIC_PARTITIONS_SIZE := $(shell expr $(BOARD_SUPER_PARTITION_SIZE) - 4194304)
```

ビルドエラー:ビルドシステムとマニフェスト間での`<uses-library>`タグで不一致。

```text
vendor/partner_gms/apps_go/FilesGoogle/FilesGoogle_arm64.apk )"
error: mismatch in the <uses-library> tags between the build system and the
manifest:
- required libraries in build system: []
vs. in the manifest: []
- optional libraries in build system: [org.apache.http.legacy]
vs. in the manifest: [org.apache.http.legacy,
androidx.window.extensions, androidx.window.sidecar]
- tags in the manifest
(vendor/partner_gms/apps_go/FilesGoogle/FilesGoogle_arm64.apk):
uses-library-not-required:'org.apache.http.legacy'
uses-library-not-required:'androidx.window.extensions'
uses-library-not-required:'androidx.window.sidecar'
Android_SDK/vendor/partner_gms$ git diff apps_go/FilesGoogle/Android.mk
-LOCAL_OPTIONAL_USES_LIBRARIES := org.apache.http.legacy
+LOCAL_OPTIONAL_USES_LIBRARIES := org.apache.http.legacy androidx.window.extensions androidx.window.sidecar
Android_SDK/vendor/partner_gms$ git diff apps_go/FilesGoogle/Android.mk
-LOCAL_OPTIONAL_USES_LIBRARIES := org.apache.http.legacy
+LOCAL_ENFORCE_USES_LIBRARIES := false
```

ビルドエラー: manifest_level_32.xml.

first_api_level=31 は Android12.0 を意味します。 32 は Android12.1 を意味します。 manifest_level_31.xmlをmanifest_level_32.xmlにコピーします。

```text
FAILED: ninja: 'device/rockchip/common/manifests/manifest_level_32.xml',
needed by
'out/target/product/rk3588_s/gen/ETC/vendor_manifest.xml_intermediates/manifest.xml', missing and no known rule to make it
Android_SDK/device/rockchip/common/manifests$ cp manifest_level_31.xml manifest_level_32.xml
```

主流統合後: 対談のターゲットは実行できません。

```text
warning: Missing compilation artifacts. Dexpreopting is not working
for some system server jars
out/host/linux-x86/obj/EXECUTABLES/dexdump_intermediates/dexdump:
error: Target of symlink is not executable
out/host/linux-x86/obj/EXECUTABLES/hiddenapi_intermediates/hiddenapi:
error: Target of symlink is not executable
chmod a+x prebuilts/module_sdk/art/current/host-exports/x86_64/bin/*
chmod a+x prebuilts/module_sdk/art/go/current/host-exports/x86_64/bin/*
```

### 16.8 ネットワーク障害 {#168-network-failures}

これらのテストでは、VPN/IPv6 が必要です。 Ubuntu ホストは、SSR を介したのではなく、VPN に直接接続する必要があります。

DashDownloadTest#download はローカルメディアパッケージを使用できません。 HTTP ダウンロードが必要です。

```text
## VPN
CtsNetTestCases
android.net.cts.MultinetworkApiTest#testResNApi
libcore.java.net.InetAddressTest#test_getByName_invalid
android.net.cts.MultinetworkApiTest#testNativeDatagramTransmission
NativeDnsAsyncTest#Async_NXDOMAIN
GtsExoPlayerTestCases
com.google.android.exoplayer.gts.DashDownloadTest#download ## 该项不能使用本地媒体包
java.lang.ClassCastException: sun.net.www.protocol.file.FileURLConnection cannot
be cast to java.net.HttpURLConnection
## IPv6
CtsNetTestCases
android.net.cts.DnsTest#testDnsWorks
CtsLibcoreTestCases
libcore.java.net.InetAddressTest#test_getByName_invalid[1]
libcore.java.net.SocketTest#testSocketTestAllAddresses
```

### 16.9 CTSの失敗 {#169-cts-failures}

設定ContainerProto: 互換性のないテストパッケージバージョン。

パッケージバージョン: Android12L (ro.build.version.sdk=32) は 12.1_r1 ではなく 12_r1 を必要とします。

```text
java.lang.NullPointerException: Attempt to read from field
'com.android.server.wm.nano.ConfigurationContainerProto
com.android.server.wm.nano.WindowContainerProto.configurationContainer' on a
null object reference
```

testGetMemoryClass: dalvik.vm.heapgrowthlimit は dpi=640 では VM メモリ要件を満たしていません。

エラーに応じて、dalvik.vm.heapgrowthlimit を 512m に設定します。シリアルコンソールで `getprop | grep dalvik.vm.heap` を確認してください。

```text
CtsAppTestCases
android.app.cts.ActivityManagerMemoryClassTest#testGetMemoryClass
AssertionFailedError: Expected to have at least 512mb of memory for
screen density 640
Android_SDK/frameworks/native/build$ git diff tablet-10in-xhdpi-2048-dalvik-heap.mk
PRODUCT_VENDOR_PROPERTIES += \
dalvik.vm.heapstartsize?=16m \
- dalvik.vm.heapgrowthlimit?=192m \
+ dalvik.vm.heapgrowthlimit?=512m \
```

testSensorFeatures:加速度計ハードウェア、ソフトウェアおよび機能宣言は不一致します。

加速度計でandroid.hardware.sensor.accelerometerを追加。1セットなしでBOARD_GRAVITY_SENSOR_SUPPORT := false。 以下は、ビルドロジック、元の不完全なコードの抜粋とすべての7つのセンサースイッチです。

```text
CtsAppTestCases
android.app.cts.SystemFeaturesTest#testSensorFeatures
java.lang.AssertionError:
PackageManager#hasSystemFeature(android.hardware.sensor.accelerometer) returns
false but SensorManager#getSensorList(1) shows sensors [Accelerometer sensor]
expected:<false> but was:<true>
hardware/rockchip/sensor/st/Android.mk
ifeq ($(BOARD_GRAVITY_SENSOR_SUPPORT), true)
LOCAL_CFLAGS += -DGRAVITY_SENSOR_SUPPORT
endif
hardware/rockchip/sensor/st/sensors.c
static const struct sensor_t sSensorList[] = {
#ifdef GRAVITY_SENSOR_SUPPORT
{ .name = "Accelerometer sensor",
.vendor = "The Android Open Source Project",
.version = 1,
.handle = SENSORS_HANDLE_BASE+ID_A,
.type = SENSOR_TYPE_ACCELEROMETER,
BOARD_GRAVITY_SENSOR_SUPPORT := false
BOARD_COMPASS_SENSOR_SUPPORT := false
BOARD_GYROSCOPE_SENSOR_SUPPORT := false
BOARD_PROXIMITY_SENSOR_SUPPORT := false
BOARD_LIGHT_SENSOR_SUPPORT := false
BOARD_PRESSURE_SENSOR_SUPPORT := false
BOARD_TEMPERATURE_SENSOR_SUPPORT := false
```

testGenerateKeyWhenCredentialAndBiometricEnrolled:テストの前に正常なPINの錠そして鍵を開けることを確かめて下さい。

ロック画面を無効にしないでください。`<bool name="def_lockscreen_disabled">false</bool>`を保持します。

```text
CtsBiometricsTestCases
android.server.biometrics.BiometricCryptoTests#testGenerateKeyWhenCredentialAndBiometricEnrolled
java.lang.IllegalStateException: Secure lock screen must be enabled to
create keys requiring user authentication
```

testManagedProfileSupported: 2G は機能を必要としますが、1.5G 以下で行く必要はありません。

```text
CtsContentTestCases
android.content.pm.cts.FeatureTest#testManagedProfileSupported
Device should support managed profiles, but
android.software.managed_users is not enabled
Android_SDK/device/rockchip/common$ git diff device.mk
ifneq ($(strip $(BUILD_WITH_GO_OPT)),true)
PRODUCT_COPY_FILES += \
frameworks/native/data/etc/tablet_core_hardware.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/tablet_core_hardware.xml
+else
+ PRODUCT_COPY_FILES += \
+
frameworks/native/data/etc/android.software.managed_users.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.software.managed_users.xml
```

CtsDeqpTestCases: Abort: Test は実行できません。

ホストの設定で aapt/aapt2 を構成します。まず、Mali バージョンを `getprop | grep sys.gmali.version` でチェックします。

```text
CtsDeqpTestCases
dEQP-EGL.info#version
Abort: Test cannot be executed
dEQP : Writing test log into /sdcard/TestLog.qpa
dEQP : ERROR: Unable to open test log output file
'/sdcard/TestLog.qpa'.
dEQP : Failed to create activity: Failed to open test log file
'/sdcard/TestLog.qpa'
getprop | grep sys.gmali.version
```

setDefaultSmsApplication_notSmsCapable_unchanged: `config_defaultSms` オーバーレイを設定します。

```text
CtsDevicePolicyTestCases
android.devicepolicy.cts.DefaultSmsApplicationTest#setDefaultSmsApplication_notSmsCapable_unchanged[IncludeRunOnDeviceOwnerUser]
expected: com.android.messaging
but was : com.android.bedstead.testapp.SmsApp
Android_SDK/device/rockchip/common$ git diff overlay/frameworks/base/core/res/res/values/config.xml
<resources>
+ <!-- The name of the package that will hold the SMS role by default. -->
+ <!-- Set it empty here -->
+ <string name="config_defaultSms" translatable="false"></string>
```

testOpenGlEsDeqpLevel: 障害に応じてandroid.software.opengles.deqp.levelを更新します。

```text
CtsGraphicsTestCases
android.graphics.cts.OpenGlEsDeqpLevelTest#testOpenGlEsDeqpLevel
Feature android.software.opengles.deqp.level must be present and have at
least version 132383489.
pm list features | grep android.software.opengles.deqp.level
Android_SDK/frameworks/native/data/etc$ cat android.software.opengles.deqp.level-2022-03-01.xml
<permissions>
<feature name="android.software.opengles.deqp.level" version="132514561" />
</permissions>
Android_SDK/device/rockchip/common$ git diff modules/gms.mk
ifneq ($(filter true yes, $(BUILD_WITH_GOOGLE_MARKET) $(PRODUCT_USE_PREBUILT_GTVS)),)
PRODUCT_COPY_FILES += \
- frameworks/native/data/etc/android.software.opengles.deqp.level-2021-03-01.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.software.opengles.deqp.level-2020-03-01.xml
+ frameworks/native/data/etc/android.software.opengles.deqp.level-2022-03-01.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.software.opengles.deqp.level-2022-03-01.xml
```

testAllKeys:Android 13.でGKIを有効にします。

GKI と 3 つのリストされている gki_defconfig オプションを有効にします。

```text
CtsHardwareTestCases
android.hardware.input.cts.tests.SonyDualSenseBluetoothTest#testAllKeys
android.hardware.input.cts.tests.SonyDualSenseBluetoothTest#testVibrator
android.hardware.input.cts.tests.SonyDualSenseBluetoothTest#testAllMotions
android.hardware.input.cts.tests.SonyDualSenseUsbTest#testAllKeys
android.hardware.input.cts.tests.SonyDualSenseUsbTest#testVibrator
android.hardware.input.cts.tests.SonyDualSenseUsbTest#testAllMotions
java.lang.RuntimeException: Did not receive device added notification in
time
kernel-5.10/arch/arm64/configs/gki_defconfig
CONFIG_HID_SONY=y
CONFIG_LEDS_CLASS=y
CONFIG_NEW_LEDS=y
```

CtsMediaDecoderTestCases: 宣言された測定されたフレームレート範囲をセットして、故障の詳細を使用して実際の測定値を含めるようにします。

c2.rk.avc.decoderを320x240で配置します。 134.16と129.51の125～140の範囲です。 出力は /vendor/etc/media_codecs_performance.xml です。 これらのソース測定はArmSoMの結果ではありません。

```text
CtsMediaDecoderTestCases
android.media.decoder.cts.VideoDecoderPerfTest#testPerf[0(c2.rk.avc.decoder:qvga)]
java.lang.AssertionError: Expected achievable frame rates for
c2.rk.avc.decoder video/avc 320x240: [600.0, 650.0].
Measured frame rate: [134.16529367461462, 129.51021865979183].
Android_SDK/vendor/rockchip/common/vpu/etc$ git diff media_codecs_performance_rk3588.xml
<MediaCodec name="c2.rk.avc.decoder" type="video/avc" update="true">
- <Limit name="measured-frame-rate-320x240" range="600-650" />
+ <Limit name="measured-frame-rate-320x240" range="125-140" />
```

SingleLayer_DepthTest_DepthAffectsDrawAcrossContexts_D32_FLOAT:パッチ`/GMS-Test-Suite/Exp+/AHardwareBufferNativeTests`。

```text
CtsNativeHardwareTestCases
android.hardware.nativehardware.cts.AHardwareBufferNativeTests#SingleLayer_DepthTest_DepthAffectsDrawAcrossContexts_D32_FLOAT
android.hardware.nativehardware.cts.AHardwareBufferNativeTests#SingleLayer_DepthTest_DepthCanBeSampled_D32_FLOAT
android.hardware.nativehardware.cts.AHardwareBufferNativeTests#MultipleLayers_DepthTest_DepthCanBeSampled_D32_FLOAT
```

testSocketKeepaliveUnprivileged:パッチ`/GMS-Test-Suite/Exp+/DisableKeepAliveMainlineBuild`。

```text
CtsNetTestCases
android.net.cts.ConnectivityManagerTest#testSocketKeepaliveUnprivileged
android.net.cts.ConnectivityManagerTest#testCreateTcpKeepalive
android.net.cts.ConnectivityManagerTest#testSocketKeepaliveLimitWifi
CtsHostsideNetworkTests
com.android.cts.net.HostsideVpnTests#testAutomaticOnOffKeepaliveModeNoClose
device/rockchip/common/device.mk:
PRODUCT_PACKAGES += \
RockchipTetheringNoKeepAliveOverlay \
RockchipTetheringNoKeepAliveMainlineOverlay
```

testPruneUnusedStaticSharedLibraries_reboot_fullModeは、作業用ハードウェアRTCが必要です。

```text
CtsOsHostTestCases
android.os.cts.StaticSharedLibsHostTests#testPruneUnusedStaticSharedLibraries_reboot_fullMode
android.os.cts.StaticSharedLibsHostTests#testPruneUnusedStaticSharedLibraries_reboot_instantMode
java.lang.AssertionError: Library foo.bar.lib.recursive should be
uninstalled
```

testProfiles/testRequestNotifications では、近くの時計などの発見可能なBLEデバイスを配置します。

```text
CtsOsTestCases
android.os.cts.CompanionDeviceManagerTest#testProfiles
android.os.cts.CompanionDeviceManagerTest#testRequestNotifications
FAILURE: java.lang.AssertionError: Test requires a discoverable
bluetooth device nearby
```

SELinuxNeverallowRulesTest: GMS/EDLA 認証は、/system/sepolicy の権限を変更してはならない。ユーザデバッグファームウェアでテストしないでください。

```text
CtsSecurityHostTestCases
android.security.cts.SELinuxNeverallowRulesTest#testNeverallowRules199
junit.framework.AssertionFailedError: The following errors were
encountered when validating the SELinuxneverallow rule:
libsepol.report_failure: neverallow violated by allow
hal_keymint_default serialno_prop:file { read getattr map open };
libsepol.check_assertions: 1 neverallow failures occurred
```

testNoRemovedCertificates: Googleのセキュリティパッチは、テストによって期待されるCA証明書を削除しました。

ソースは、名前付きTrustCorパッチを反転することを示唆しています。 この歴史的提案は、信頼の根を変化させ、現在のセキュリティ要件に対して見直しなければならない。それは、ソース証拠として保持される。

```text
CtsSecurityTestCases
android.security.cts.CertificateTest#testNoRemovedCertificates
junit.framework.AssertionFailedError: Missing CA certificates expected:
<[]> but was:<[B8:BE:6D:CB:56:F1...]>
bulletin_2023_08_preview/.../0001-Drop-TrustCor-certificates.bulletin.patch
```

testSystemMemoryAtomの失敗。

カーネル-4.19 では、リストされている dmabuf オプションを無効にします。Android13 以降には適用されません。

```text
CtsStatsdAtomHostTestCases
android.cts.statsdatom.memory.SystemMemoryStatsTests#testSystemMemoryAtom
FAILURE: expected to be at least: 0 but was: -1
Android_SDK/kernel-4.19$ git diff arch/arm64/configs/rockchip_defconfig
-CONFIG_DMABUF_HEAPS=y
-CONFIG_DMABUF_HEAPS_SYSTEM=y
-CONFIG_DMABUF_HEAPS_CMA=y
```

testRestart/testMultipleActivationsはハードウェアRTC(仮想ではない)および`/sys/class/rtc/rtc0/`を要求します。

実際のノード(またはAndroid_Devices_SELinux_Toolで検査)のSELinux権限を追加します。日付 -uとhwclock -rは同意します。

```text
CtsStatsdHostTestCases
android.cts.statsd.metric.MetricActivationTests#testRestart
android.cts.statsd.metric.MetricActivationTests#testMultipleActivations
console:/ $ ls -laZ /sys/class/rtc/
total 0
drwxr-xr-x 2 root root u:object_r:sysfs_rtc:s0 0 2023-08-12 18:19 .
drwxr-xr-x 82 root root u:object_r:sysfs:s0 0 2023-08-12 18:19 ..
lrwxrwxrwx 1 root root u:object_r:sysfs:s0 0 2023-08-12 18:53 rtc0 ->
../../devices/platform/feaa0000.i2c/i2c-2/2-0051/rtc/rtc0
Android_SDK/device/rockchip/rk3588$ git diff sepolicy_vendor/genfs_contexts
genfscon sysfs /devices/platform/fe2e0000.mmc/mmc_host/mmc0 u:object_r:sysfs_mmc:s0
+genfscon sysfs /devices/platform/feaa0000.i2c/i2c-2/2-0051/rtc/rtc0 u:object_r:sysfs_rtc:s0
```

testRefreshRateは表示フレーム率が不十分であるので失敗します。

```text
CtsViewTestCases
android.view.cts.DisplayRefreshRateTest#testRefreshRate
D DisplayRefreshRateTest: claimed 75.0 fps, achieved 65.0 fps
D DisplayRefreshRateTest: claimed 75.0 fps, achieved 60.63158 fps
D DisplayRefreshRateTest: claimed 75.0 fps, achieved 61.125 fps
E TestRunner: failed:
testRefreshRate(android.view.cts.DisplayRefreshRateTest)
```

AnrTests: システム ANR ダイアログを削除したり、 ANR タイミングを変更したりしないでください。

```text
CtsWindowManagerDeviceTestCases
android.server.wm.AnrTests#slowUiThreadWithKeyEventTriggersAnr
android.server.wm.AnrTests#slowOnCreateWithKeyEventTriggersAnr
android.server.wm.AnrTests#slowOnTouchEventHandleTriggersAnr
android.server.wm.AnrTests#slowOnKeyEventHandleTriggersAnr
android.server.wm.AnrTests#embeddedWindowTriggersAnr
FAILURE: java.lang.AssertionError: Could not find anr dialog
```

testSystemUiVisibilityCallbackCausedByInsets: `/GMS-Test-Suite/Exp+/12.1_CtsWindowManagerDeviceTestCases`.

```text
CtsWindowManagerDeviceTestCases
android.server.wm.WindowInsetsControllerTests#testSystemUiVisibilityCallbackCausedByInsets
```

CtsWindowManagerDeviceTestCases: ウィンドウアニメーションパラメータを 1.0 に設定します。

```text
CtsWindowManagerDeviceTestCases
android.server.wm.ActivityTransitionTests#testTaskTransitionOverride
android.server.wm.ActivityTransitionTests#testActivityTransitionDurationNoShortenAsExpected
android.server.wm.ActivityTransitionTests#testTaskTransitionOverrideDisabled
java.lang.AssertionError: Actual transition duration should be in the
range &lt;1900, 2900&gt; ms, actual=1012
Android_SDK/device/rockchip/rk3588$ git diff ./
--- a/overlay/frameworks/base/packages/SettingsProvider/res/values/defaults.xml
+++ b/overlay/frameworks/base/packages/SettingsProvider/res/values/defaults.xml
@@ -36,6 +36,6 @@
<integer name="def_wifi_sleep_policy">2</integer>
<!-- Decrease animation duration. -->
- <fraction name="def_window_animation_scale">50%</fraction>
- <fraction name="def_window_transition_scale">50%</fraction>
+ <fraction name="def_window_animation_scale">100%</fraction>
+ <fraction name="def_window_transition_scale">100%</fraction>
```

testMaxAspectRatioPreOActivity:アスペクト比は不適切です。 ポートレート/ランドスケープを切り替えたり、navigation_bar_heightを下げたりします。

元の計算: 1.9047619 = 1920/(1080-72)、1.77 = 1920/(1080-53); 保持されるおよその価値および変数。

```text
CtsWindowManagerSdk25TestCases
android.server.wm.AspectRatioSdk25Tests#testMaxAspectRatioPreOActivity
Expected: a value less than or equal to <1.87F>
but: <1.9047619F> was greater than <1.87F>
1.9047619 = 1920/(1080-72) 1.87 = 1920/(1080-53)
console:/ $ wm size
Physical size: 1920x1080
console:/ $ dumpsys SurfaceFlinger | grep NavigationBar
0xb400007eee0bd600: unknown | 1080 ( 0) x 72 | 1 | 1 |
0x40000000000b00 | NavigationBar0#0
Android_SDK/frameworks/base$ git diff core/res/res/values/dimens.xml
<!-- Height of the bottom navigation / system bar. -->
- <dimen name="navigation_bar_height">72dp</dimen>
+ <dimen name="navigation_bar_height">53dp</dimen>
```

BYOD管理されたプロビジョニング — カメラサポートクロスプロファイルビデオキャプチャ(追加の出力パス付き):null-pointerハング。

```text
Android_SDK/packages/apps/Camera2$ git diff src/com/android/camera/VideoModule.java
if (mIsVideoCaptureIntent) {
// if no file save is needed, we can show the post capture UI now
showCaptureResult();
- }
- if (mVideoFileDescriptor != null) {
+ }else if (mVideoFileDescriptor != null) {
saveVideo();
}
```

BYOD管理されたプロビジョニング — カメラサポートクロスプロファイルビデオキャプチャ(追加の出力パスなし)の失敗。

カメラがなければ、3つのリストされたクロスプロファイルカメラケースは現れません。 ソースはCamera2を削除します。

```text
Android_SDK/packages/apps/Camera2$ git diff src/com/android/camera/VideoModule.java
if (shouldAddToMediaStoreNow && !fail) {
- if (mIsVideoCaptureIntent) {
+ if (mIsVideoCaptureIntent && mActivity.getIntent().getExtras() != null)
{
// if no file save is needed, we can show the post capture UI now
Camera support cross profile image capture
Camera support cross profile video capture (with extra output path)
Camera support cross profile video capture (without extra output path)
Android_SDK/build/make$ git diff target/product/handheld_product.mk
- Camera2 \
```

Companion Device Service Test: 近くの時計のような発見可能なBLEデバイスを配置します。

同行者の名前のnRF Connect APKをインストールします。 アドヴェルタイザーを開き、+をタップし、表示名、ADD RECORD → ローカル名を補完し、接続可能でチェックします。 スイッチを有効にし、OKで広告の持続期間を受け入れます。 ターゲットの Companion Device Service Test を実行します。 障害は2分かかることがあります。デバイスが現れてデバイスが消えたダイアログが必須です。

```text
com.android.cts.verifier.companion.CompanionDeviceServiceTestActivity
/GMS-Test-Suite/xTS/tools/nrfconnect_v4.24.3_itmop.com.apk
```

デバイステストを中断: 2秒間ディープスリープに入り、正常にウェイクします。テスト中にADBを切断します。

```text
com.android.cts.verifier.sensors.DeviceSuspendTestActivity#testTimestampClockSource
SensorTest: [TestExecution] Delta between clock sources too small (0mS),
device must sleep more than 2 seconds
```

通知リスナー Testb: PIN を Setup Wizard に設定するか、PIN を設定して、システム → Reset オプション → アプリのリセット設定を使用します。

フラッシュ後にSetup WizardでPINを設定し、それ以外の場合は、通知リスナーテストはエントリを見つけることができません。

USB 付属品テスト: 仲間装置としてGoogleの電話が推薦されます。

USBアクセサリ: 仲間は、アクセサリーテストコンパニオン、ターゲットUSBアクセサリテストを開始します。 OTGの仲間HOST、ターゲットDEVICEをUSBで選択します。 同伴者でOKを受け入れます。 USBデバイス: 仲間は、デバイステストの仲間、ターゲットUSBデバイステストを選択します。 USB上のコンパニオンデバイスデバイスデバイスデバイス、ターゲットHOSTをONGに選択します。 ターゲットにOKを受け入れます。

### 16.10 GTS の失敗 {#1610-gts-failures}

GtsAssistantHostTestCase: 実際のハードウェアに一致しないカメラ機能を削除。 試験の前に、カメラを開き、許可を付与し、写真を取り、出口を離れます。

カメラはカメラを左に表示します。カメラはカメラを左に表示します。カメラはカメラの後ろにカメラを置きます。カメラはカメラの後ろにカメラを置きます。カメラはカメラの後ろにカメラを置いています。カメラはカメラの後ろにカメラを置きます。カメラはカメラの後ろにカメラを置いています。カメラはカメラの後ろにカメラを置いて下さい。カメラはカメラの後ろにカメラを置いて下さい。カメラの後ろにカメラを置いて下さい。カメラはカメラの後ろにカメラを左に、カメラを左に付けます。カメラはカメラの後ろにカメラを左にカメラを左につけます。

```text
GtsAssistantHostTestCases
com.google.android.assistant.gts.AssistantTest#testAssistantTakePhotoWithVoiceInteraction
com.google.android.assistant.gts.AssistantTest#testAssistantOpenRearCameraWithoutVoiceInteraction
com.google.android.assistant.gts.AssistantTest#testAssistantTakePhotoWithoutVoiceInteraction
com.google.android.assistant.gts.AssistantTest#testAssistantOpenRearCameraWithVoiceInteraction
console:/ $ pm list features | grep camera
feature:android.hardware.camera ## 后摄Camera
feature:android.hardware.camera.any ## 必须
feature:android.hardware.camera.external ## Usb Camera
feature:android.hardware.camera.front ## 前摄Camera
```

soundDoseReached_showsWarning: 行方不明 android.permission.MODIFY_AUDIO_SETTINGS_PRIVILEGED.

参照: https://android-review.googlesource.com/c/platform/frameworks/base/+/1261388。 シェル権限とマニフェストに欠落した権限を追加します。

```text
GtsAudioTestCases
com.google.android.audio.gts.SoundDoseTest#soundDoseReached_showsWarning
com.google.android.audio.gts.SoundDoseTest#momentaryExposure_showsWarning
com.android.bedstead.nene.exceptions.NeneException: Can not get required
permission
Running On User: User{id=0, name=Owner}
Permission: android.permission.MODIFY_AUDIO_SETTINGS_PRIVILEGED
Permission protection level: Permission not found
Permission state: -1
Instrumented Package: com.google.android.audio.gts
Requested Permissions:
[android.permission.QUERY_ALL_PACKAGES,
com.google.android.audio.gts.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION,
android.permission.REORDER_TASKS, android.permission.READ_EXTERNAL_STORAGE]
Can adopt shell permissions: true
Shell permissions:[android.permission.REQUEST_DELETE_PACKAGES,
android.permission.MANAGE_ROLLBACKS, ......
Android_SDK/frameworks/base$ git diff data/etc/privapp-permissions-platform.xml
<privapp-permissions package="com.android.shell">
+ <permission
name="android.permission.MODIFY_AUDIO_SETTINGS_PRIVILEGED"/>
<!-- Needed for test only -->
<permission name="android.permission.MODIFY_DAY_NIGHT_MODE"/>
Android_SDK/frameworks/base$ git diff packages/Shell/AndroidManifest.xml
<!-- Permission required for testing system audio effect APIs. -->
<uses-permission
android:name="android.permission.MODIFY_DEFAULT_AUDIO_EFFECTS"/>
+ <uses-permission
android:name="android.permission.MODIFY_AUDIO_SETTINGS_PRIVILEGED"/>
```

testTelephonyAudioAvailable:非calling、非-4G装置のためのテレフォニーの部品を取除いて下さい。

ログのAMは、Messages.apkを参照します。 ソースは、Google comms-suiteを含めるを削除します。

```text
GtsGmscoreHostTestCases
com.google.android.gts.audio.AudioHostTest#testTelephonyAudioAvailable
GtsNmgiarcTestCases
com.google.android.comms.MessagesTests#testMessagesVersionCheck
java.lang.RuntimeException: AM should be a privileged system app
Android_SDK/vendor/partner_gms$ git diff products/gms.mk
-# GMS comms suite
-$(call inherit-product, $(ANDROID_PARTNER_GMS_HOME)/products/google_comms_suite.mk)
```

testDisablingDeviceProvisioningPackage: ソースに述べたように、AndroidバージョンのOobConfig.apkを12以上統合しません。

```text
GtsGmscoreHostTestCases
com.google.android.gts.provisioning.ProvisioningHostTest#testDisablingDeviceProvisioningPackage
android.content.pm.PackageManager$NameNotFoundException:
com.google.android.apps.work.oobconfig
```

testSerialNumberAttestation: 検査キーをプログラムし、デバイス(`fastboot oem at-lock-vboot`)をロックします。

```text
GtsGmscoreHostTestCases
com.google.android.gts.security.DeviceIdAttestationHostTest#testSerialNumberAttestation
junit.framework.AssertionFailedError: The verified boot key must be non-
trivial, at least 32 bytes long.
```

testMbaPrivilegedPermission: AndroidManifest.xmlは`android:debuggable="true"`を宣言してはならない。

```text
GtsMbaPrivilegedPermissionTestCases
com.google.android.mbaprivilegedpermission.gts.GtsDebugCertificateTest#testMbaPrivilegedPermission
java.lang.RuntimeException: Violation of the Debug certificate policy
[com.rockchip.mirror] is debuggable.
```

testPolicy: エラーに応じてアプリケーションパッケージ名を変更します。

例を名前付けて下さい:com.google.android.apps.customization.pixe → com.rockchip.android.apps.customization.pixel。 ログはピクセルと言いますが、指示は最終的なlを省略します。このソースの不透明度を確認してください。

```text
GtsMbaPrivilegedPermissionTestCases
com.google.android.mbaprivilegedpermission.gts.GtsPackageNamespaceTest#testPolicy
java.lang.RuntimeException: Violation of the Package Namespace
[Package Name: com.google.android.apps.customization.pixel,
Certificates:
[3cc6c5f27c0b54f96507c2a5b31c404b3dbf065a2edb093eacd41147f2480f30]] contains
Google, but not owned by Google.
```

testNetworkStackの失敗。

方法1は、CaptivePortalLoginFrameworkOverlayGo.apkをconfig_defaultCaptivePortalLoginPackageNameに設定します。 方法2は、デフォルトでPOST_NOTIFICATIONSを付与し、ソース証明書の消化と固定=falseを保持します。

```text
GtsNetworkStackHostTestCases
com.google.android.gts.networkstack.NetworkStackHostTest#testNetworkStack

com.google.android.networkstack.gts.NetworkStackTest#testCaptivePortalAppInstalledAndHasPostNotificationsPermission:
java.lang.AssertionError: com.google.android.go.captiveportallogin does not have
android.permission.POST_NOTIFICATIONS permission. Check that its package name
was configured in config_defaultCaptivePortalLoginPackageName (typically via
overlay). expected:<0> but was:<-1>
Android_SDK/vendor/rockchip/common/gms/CaptivePortalLoginFrameworkOverlayGo$ cat res/values/config.xml
<string name="config_defaultCaptivePortalLoginPackageName"
translatable="false">com.google.android.go.captiveportallogin</string>
Android_SDK/vendor/partner_gms$ git diff etc/default-permissions/default-permissions-google.xml
+
+ <exception
+ package="com.google.android.go.captiveportallogin"
+ sha256-cert-digest="5F:A4:22:12:AD:40:3E:22:DD:6E:FE:75:F3:F3:11:84:05:1F:EF:74:4C:0B:05:BE:5C:73:ED:F6:0B:F6:2C:1E">
+ <!-- Notifications -->
+ <permission name="android.permission.POST_NOTIFICATIONS" fixed="false"/>
+ </exception>
</exceptions>
```

testDefaultGrantsWithRemoteExceptions: エラーによって示される影響を受けるアプリケーション権限を削除します。

```text
GtsPermissionTestCases
com.google.android.permission.gts.DefaultPermissionGrantPolicyTest#testDefaultGrantsWithRemoteExceptions
java.lang.AssertionError: packageName: com.google.android.contacts {
priv app: false
targetSDK: 33
uid: 10101
persistent: false
signature: 917F8719D4C2C892DBF26BBE2BDB179FFF0E0DDBEB8FF9F31A4DD98BB4A4D25D
on system image: true
has platform signature: false
message: cannot be granted by default to package {
permission: android.permission.POST_NOTIFICATIONS
}
}
```

testPreloadedAppsTargetSdkVersion: 障害に基づいてアプリケーションの`android:targetSdkVersion`を更新します。

有効なtargetSdkVersionの変更がまだ失敗すると、ソースは最新のro.product.first_api_levelにcompileSdkVersionを更新することを提案します;minSdkVersionの≤ targetSdkVersionの≤ compileSdkVersion。 実際のSDKに対するこのソース提案を検証します。

```text
GtsPermissionTestCases
com.google.android.permission.gts.PreloadAppsTargetSdkVersionTest#testPreloadedAppsTargetSdkVersion
All apps preloaded on DEVICEs launching with Android 11 MUST target API
level 29 or higher.
All apps preloaded on DEVICEs launching with Android 12 or 12L MUST
target API level 30 or higher.
All apps preloaded on DEVICEs launching with Android 13 MUST target API
level 31 or higher.
com.android.launcher3 must target 30 or higher, but targets 29
minSdkVersion(lowest possible) <= targetSdkVersion <=
compileSdkVersion(latest SDK)
Android_SDK/vendor/partner_gms$ git diff apps/SearchLauncher/AndroidManifest.xml
- <uses-sdk android:targetSdkVersion="29" android:minSdkVersion="28"/>
+ <uses-sdk android:targetSdkVersion="30" android:minSdkVersion="28"/>
```

testSystemAppsInstalled:非4Gデバイスは、AndroidAutoStub.apkを統合してはならない。

```text
GtsPlacementTestCases
com.google.android.placement.gts.InstalledAppsTest#testSystemAppsInstalled
java.lang.RuntimeException: Test failed for cases: [0]
Reasons include:
Message [0]: com.google.android.projection.gearhead should not be
installed on devices without Telephony
Android_SDK/vendor/partner_gms$ git diff products/gms.mk
# GMS mandatory core packages
PRODUCT_PACKAGES := \
- AndroidAutoStub \
```

testWidgetPresence: 起動者Google検索ウィジェットを削除しないでください。

関連する変数: /packages/apps/Launcher3/src_build_config/com/android/launcher3/BuildConfig.java の QSB_ON_FIRST_SCREEN。

```text
GtsSearchHostTestCases
com.google.android.search.gts.GoogleSearchWidgetTest#testWidgetPresence
FAILURE: java.lang.AssertionError: Launcher from package
com.android.launcher3 does not contain search widget provided by
com.google.android.googlequicksearchbox (Google App).
```

testZeroTouch_zeroTouchWrapperLaunched: セットアップウィザードでは、Googleに署名することなくVPN-WiFiに接続します。 認証キーがプログラムされていることを確認します。

```text
GtsSetupWizardHostTestCases
com.google.android.gts.setupwizard.SetupWizardZeroTouchTest#testZeroTouch_zeroTouchWrapperLaunched
FAILURE: junit.framework.AssertionFailedError: SetupWizard didn't launch
ZeroTouchWrapper.
On Android R+ or when com.google.android.apps.work.oobconfig is installed,
SetupWizard MUST launch ZeroTouchWrapper with intent action
com.google.android.setupwizard.ZERO_TOUCH_SETUP during normal SetupWizard flow
when WIFI/mobile data is connected.
```

testWidevineVersion:FTPパッチ`/GMS-Test-Suite/Exp+/WvtsDeviceTestCases`。

```text
WvtsDeviceTestCases
com.google.android.wvts.WidevineBusinessLogicTests#testWidevineVersion
FAILURE: java.lang.AssertionError: Unknown build number with cdm version
16.1.0
```

### 16.11 STS 障害 {#1611-sts-failures}

testPocBug_258188673:FTPパッチ`/GMS-Test-Suite/Exp+/testPocBug_258188673`。

```text
StsHostTestCases
android.security.sts.Bug_258188673#testPocBug_258188673
java.lang.AssertionError: PoC exited with bad exit code.. Actual: 113
```

### 16.12 VTS の失敗 {#1612-vts-failures}

ProcCmdlineAndroidbootTest: GKI (BOARD_BUILD_GKI) を有効にします。カーネルコマンドラインで androidboot.*** を使用して停止します。

```text
VtsBootconfigTest
VtsBootconfigTest#ProcCmdlineAndroidbootTest
Expected equality of these values:
cmdline.find("androidboot")
Which is: 18
cmdline.npos
Which is: 18446744073709551615
"androidboot" parameters are not allowed in the kernel cmdline for
devices using kernel version 5.10 or greater with Android S and beyond. These
parameters are to be placed in bootconfig.
```

audioPolicyConfigurationValidation: エラーに応じて正しいaudio_policy_configuration.xml。

BOARD_SUPPORT_MULTIAUDIO ?= false を設定し、複数のオーディオカード出力を無効にし、audio_policy_configuration_multiaudio.xml を省略します。

```text
VtsHalAudioV7_1TargetTest
CheckConfig#audioPolicyConfigurationValidation
1 error occurred during xml validation:
XML is not valid according to the xsd
While validating: xmlFilePath
Which is: /vendor/etc/audio_policy_configuration.xml
Against the schema: xsd
Which is: /data/local/tmp/audio_policy_configuration_V7_0.xsd
Libxml2 errors:
Error: Element 'devicePort', attribute 'type': 'AUDIO_DEVICE_OUT_HDMI_1'
is not a valid value of the union type 'extendableAudioDevice'.
BOARD_SUPPORT_MULTIAUDIO ?= false
```

KernelReleaseFormat: 公式Google GKIリリースboot.imgを使用します。

```text
vts_generic_boot_image_test
GenericBootImageTest#KernelReleaseFormat
GenericBootImageTest#GenericRamdisk
Value of: KernelRelease::Parse(release, true ).has_value()
Actual: false
Expected: true
Kernel release '5.10.168-maybe-dirty' does not have generic kernel image
(GKI) release format. It must match this regex:
^(?P<w>\d+)[.](?P<x>\d+)[.](?P<y>\d+)-(?P<z>android\d+)-(?P<k>\d+).*$
Example: 5.4.42-android12-0-something
```

GkiComplianceV2/GkiComplianceV2_kernel: 公式サイトで Google GKI Release boot.img を利用してください。

```text
vts_gki_compliance_test
GkiComplianceTest#GkiComplianceV2
GkiComplianceTest#GkiComplianceV2_kernel
KernelVersionTest#AgainstPlatformRelease
The GKI image descriptor is not signed by an official key.
```

VtsHalSensorsV1_0TargetTest:センサーを校正(事前準備を参照してください)。

```text
VtsHalSensorsV1_0TargetTest
PerInstance/SensorsHidlTest#AccelerometerStreamingOperationSlow/0_default
PerInstance/SensorsHidlTest#AccelerometerStreamingOperationNormal/0_default
Value of: checker.check(sensorEvents, &s)
Actual: false
Expected: true
Event @ 49513760914252 (8.6287, -0.603339, 1.13006) has norm 8.72328,
which is beyond range [8.80665, 10.8067]
echo 1 > /sys/class/sensor_class/accel_calibration
```

vts_kernel_net_tests:FTPパッチ`/GMS-Test-Suite/Exp+/vts_kernel_net_tests`。

```text
vts_kernel_net_tests
vts_kernel_net_tests#vts_kernel_net_tests
testVtiRekey_IPv4_in_IPv4 (xfrm_tunnel_test.XfrmVtiTest) ... ERROR
testVtiRekey_IPv4_in_IPv6 (xfrm_tunnel_test.XfrmVtiTest) ... ERROR
testVtiRekey_IPv6_in_IPv4 (xfrm_tunnel_test.XfrmVtiTest) ... ERROR
testVtiRekey_IPv6_in_IPv6 (xfrm_tunnel_test.XfrmVtiTest) ... ERROR
```

有効/vts_virtual_ab_test:仮想A / Bを有効にし、仮想A / Bを圧縮;下記のプロパティを確保します。

```text
ro.virtual_ab.userspace.snapshots.enabled=true
vts_libsnapshot_test
SnapshotUpdateTest#FullUpdateFlow
SnapshotUpdateTest#MergeCannotRemoveCow
vts_ota_config_test
VAB#Enabled
vts_virtual_ab_test
VirtualAbRequirementTest#EnabledOnLaunchT
build/make/target/product/virtual_ab_ota/compression.mk:
PRODUCT_VENDOR_PROPERTIES += ro.virtual_ab.userspace.snapshots.enabled=true
build/make/target/product/virtual_ab_ota/compression_with_xor.mk:
$(call inherit-product, $(SRC_TARGET_DIR)/product/virtual_ab_ota/compression.mk)
BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
BOARD_ROCKCHIP_VIRTUAL_AB_COMPRESSION := true
BOARD_BOOT_HEADER_VERSION := 4 ##
BOARD_BUILD_GKI := true
```

vts_treble_vintf_vendor_test: 空のハッシュは、current.txtでインターフェイスを凍結する必要があることを意味します。

hidl-gen では、ファイル名:path を hidl_package_root の定義と失敗した項目を持つインターフェイスに置き換えます。 隣接するcurrent.txt、多分/vendor/rockchip/hardware/interfaces/current.txtに出力を、加えます間違いに従って不足分記入項目を。 ソースは、idl_package_rootをスペルアウトし、それを検証します。

```text
vts_treble_vintf_vendor_test
DeviceManifest/SingleManifestTest#InterfacesAreReleased/0
rockchip.hardware.tv.input@1.0::ITvInput has an empty hash. This is
because it was compiled without being frozen in a corresponding current.txt
file.
hidl-gen -L hash -r rockchip.hardware:vendor/rockchip/hardware/interfaces -r android.hardware:hardware/interfaces -r android.hidl:system/libhidl/transport rockchip.hardware.tv.input@1.0::ITvInput
```

### 16.13 チェックリストの失敗 {#1613-checklist-failures}

M13 — デフォルトのホーム画面表示とM14 — Googleコレクションフォルダの配置は、GmsSampleIntegration.apkが必要です。

```text
vendor/partner_gms/apps/GmsSampleIntegration/res_dhs_full/xml/partner_default_layout.xml <folder title=......</folder>
```

Duo.apkとMeet.apkは`com.google.android.apps.tachyon`を共有していますが、異なるアイコンを持っています。 ひとつだけを統合し、それ以外の2つのアイコンが現れます。

```text
Android_SDK/vendor/partner_gms$ git diff products/gms.mk
PRODUCT_PACKAGES += \
Chrome \
Drive \
Gmail2 \
- Duo \
+ Meet \
```

Googleフォルダには、Videos.apkによって提供されるGoogle TV(旧Play Movies)が含まれている必要があります。

```text
package:/product/app/Videos/Videos.apk=com.google.android.videos
Android_SDK/vendor/partner_gms$ git diff apps/GmsSampleIntegration/res_dhs_full/xml/partner_default_layout.xml
- <favorite packageName="com.google.android.videos"
className="com.google.android.youtube.videos.EntryPoint"/>
+ <favorite packageName="com.google.android.videos"
className="com.google.android.videos.GoogleTvEntryPoint"/>
<favorite packageName="com.google.android.apps.tachyon"
className="com.google.android.apps.tachyon.MainActivity"/>
```

- M30 — セットアップウィザードで体験を復元: `/GMS-Test-Suite/Exp+/M30_A13_USB Data`
- M33 — 位置のプライバシー:GPSがない場合、スキップします。
- M53 — 安全・緊急の設定:`/GMS-Test-Suite/Exp+/M53_Emergency`
- M56 — Monochrome アプリのアイコン: `/GMS-Test-Suite/Exp+/M56_A13_0828.zip`

```text
Android_SDK/vendor/partner_gms$ git diff products/gms.mk
PRODUCT_PACKAGES += \
GmsSampleIntegration \
- SearchLauncherQuickStep
+ SearchLauncherQuickStep \
+ WallpaperGoogle
Android_SDK/vendor/partner_gms$ git diff etc/permissions/privapp-permissions-google-system-ext.xml
+ <privapp-permissions package="com.google.android.apps.wallpaper">
+ <permission name="android.permission.READ_WALLPAPER_INTERNAL"/>
+ <permission name="android.permission.SET_WALLPAPER_COMPONENT"/>
+ <permission name="android.permission.CHANGE_OVERLAY_PACKAGES"/>
+ <permission name="android.permission.WRITE_SECURE_SETTINGS"/>
+ <permission name="android.permission.MODIFY_DAY_NIGHT_MODE"/>
+ <permission name="android.permission.BIND_WALLPAPER"/>
+ </privapp-permissions>
```

M58 — コードスキャナー:`/GMS-Test-Suite/Exp+/M58_Code scanner`.

```text
Android_SDK/frameworks/base$ git diff core/res/res/values/config.xml
<!-- Default component for QR code scanner -->
- <string name="config_defaultQrCodeComponent"></string>
+ <string
name="config_defaultQrCodeComponent">com.google.android.gms/.mlkit.barcode.ui.PlatformBarcodeScanningActivityProxy</string>
Android_SDK/frameworks/base$ git diff packages/SystemUI/res/values/config.xml
<!-- The default tiles to display in QuickSettings -->
<string name="quick_settings_tiles_default" translatable="false">
-
wifi,bt,dnd,flashlight,rotation,battery,cell,airplane,night,screenrecord
+
wifi,bt,dnd,flashlight,rotation,battery,cell,qr_code_scanner,airplane,night,screenrecord
</string>
```

M60 — アシスタント教育への力で長いプレス: `/GMS-Test-Suite/Exp+/M60_Assistant Education`. EEA-V2 SearchSelectorにはアイコンがないし、無効にすることはできません(EEA設定を参照してください)。

```text
Android_SDK/packages/apps/Settings$ git diff src/com/android/settings/applications/ApplicationFeatureProviderImpl.java
keepEnabledPackages.add(euicc.packageName);
}
+
keepEnabledPackages.add("com.google.android.apps.setupwizard.searchselector");
keepEnabledPackages.addAll(getEnabledPackageAllowlist());
```

### 16.14 ユーザデバッグファームウェアの不具合 {#1614-userdebug-firmware-failures}

ユーザのファームウェアが、ユーザデバッグではなく、次のケースで必要です。

```text
CtsDrmTestCases
android.drm.cts.DRMTest#testForwardLockAccess
FAILURE: java.lang.RuntimeException: setDataSource failed: status =
0x80000000
CtsOsHostTestCases
android.os.cts.BuildHostTests#testIsSecureUserBuild
FAILURE: org.junit.ComparisonFailure: Must be a user build expected:
<user[debug]> but was:<user[]>
CtsOsTestCases
android.os.cts.BuildVersionTest#testBuildFingerprint
FAILURE: junit.framework.ComparisonFailure: Variant expected:<user[]>
but was:<user[debug]>
CtsPermission2TestCases
android.permission2.cts.PrivappPermissionsTest#privappPermissionsMustBeEnforced
java.lang.AssertionError: ro.control_privapp_permissions is not set to
enforce expected:<enforce> but was:<null>
CtsPermissionPolicyTestCases
android.permissionpolicy.cts.PrivappPermissionsTest#privappPermissionsMustBeEnforced
java.lang.AssertionError: ro.control_privapp_permissions is not set to
enforce expected:<enforce> but was:<null>
```

## 17 デバッグ {#17-debugging}

レイアウトやDPIに依存するケースもあります。 DPI を調節するか、テストの前に縦/横のスケープを転換して下さい。

wm 密度は DPI を調節します; user_rotation は 0/1/2/3 を受け入れます。

```text
wm density *** ## 调节机器dpi
settings get system user_rotation
settings put system user_rotation 1 ## user_rotation值为0/1/2/3
GtsPermissionControllerHostTestCases
android.permissioncontroller.gts.PermissionControllerHostTest#testDenyAppPermissionFragment
FAILURE: java.lang.AssertionError: Expected four atoms reported
```

CTSは個人モードと仕事モードを作成します。 個人的な→設定→パスワード&アカウント→作業→作業プロファイルを削除します。

## 18 のワイバーの適用 {#18-waiver-application}

製品のフォームがテスト条件を満たしていない場合は、Googleのwaiverを検討してください。 失敗したケースだけを実行し、結果とログを提供します。 バグ報告を以下のようにキャプチャします。

```text
adb bugreport
```

キャプチャされたレポートを、例えば提供して下さい `bugreport-rk3399_Android12-SQ3A.220705.003.A1-2023-05-10-04-58-08.zip`. の特長 `@***.corp-partner.google.com`アカウントでサインインし、発行Trackerで適用します。

## 19 付録A {#19-appendix-a}

ソースは、ArmSoM認証ではなく、既知のGMS/EDLA認証例としてこれらのモジュールをリストします。

| モジュール | モデル |
|---|---|
| カメラ | AR0230/ソニーIMS 179 |
| 無線LAN | AP6275P (PCIE)/ap6275S (sdio) |

元の綴りの`IMS 179`は保持されます;実際のセンサー モデルを確かめて下さい。

## 20 付録 B {#20-appendix-b}

| 試験パッケージ | URLをダウンロード | 必須 MADA/EDLA |
|---|---|---|
| GMS | [https://docs.partner.android.com/gms/building/integrating/gms-download](https://docs.partner.android.com/gms/building/integrating/gms-download) | Y |
| 取扱分野 | [https://drive.google.com/drive/folders/1gxxMalTC99Y2SvyRDUfiDFvY_k4OzjO5](https://drive.google.com/drive/folders/1gxxMalTC99Y2SvyRDUfiDFvY_k4OzjO5) | Y |
| CTS/CTSV | [https://source.android.com/docs/compatibility/cts/downloads](https://source.android.com/docs/compatibility/cts/downloads) | N |
| VTS/GSI | [https://docs.partner.android.com/gms/testing/vts](https://docs.partner.android.com/gms/testing/vts) | Y |
| STS | [https://drive.google.com/drive/folders/1xqPTtC6MWiQizfFVdG7Ho0f2oGsmH0e-](https://drive.google.com/drive/folders/1xqPTtC6MWiQizfFVdG7Ho0f2oGsmH0e-) | Y |
| GTS | [https://docs.partner.android.com/gms/testing/gts?hl=en](https://docs.partner.android.com/gms/testing/gts?hl=en) | Y |
| GTSV | [https://docs.partner.android.com/gms/testing/gts/gts-verifier?hl=en#download](https://docs.partner.android.com/gms/testing/gts/gts-verifier?hl=en#download) | ソースの空白 |
| GKI | [https://source.android.com/docs/core/architecture/kernel/gki-release-builds](https://source.android.com/docs/core/architecture/kernel/gki-release-builds) | N |
| APTS | [https://docs.partner.android.com/gms/testing/apts?hl=en](https://docs.partner.android.com/gms/testing/apts?hl=en) | Y |
| GOATS | [https://docs.partner.android.com/gms/testing/goats?hl=en](https://docs.partner.android.com/gms/testing/goats?hl=en) | Y |
| PAB | [https://ci.android.com/builds/branches/aosp-master/grid](https://ci.android.com/builds/branches/aosp-master/grid) | N |
| チェックリスト | [https://docs.partner.android.com/gms/policies/overview/manual-checklist?hl=en#](https://docs.partner.android.com/gms/policies/overview/manual-checklist?hl=en#) | Y |
| セキュリティパッチ | [https://drive.google.com/drive/u/0/folders/0B85mEDAGzAbsckRrZFhhV3YwTEk?resourcekey=0-6zNsbY0nWUmYsJO2TF-RZQ](https://drive.google.com/drive/u/0/folders/0B85mEDAGzAbsckRrZFhhV3YwTEk?resourcekey=0-6zNsbY0nWUmYsJO2TF-RZQ) | ソースの空白 |


| PAB | CTS/VTS |
|---|---|
| aosp-android11-tests-release - ダウンロードしてインストールします。 | [Android11](https://ci.android.com/builds/branches/aosp-android11-tests-release/grid?legacy=1&selected-targets=test_suites_arm64) |
| aosp-android12-tests-release - ダウンロードしてインストールします。 | [Android12](https://ci.android.com/builds/branches/aosp-android12L-tests-release/grid?legacy=1&selected-targets=test_suites_arm64) |
| aosp-android13-tests-release - ダウンロードしてインストールします。 | [Android13](https://ci.android.com/builds/branches/aosp-android13-tests-release/grid?legacy=1&selected-targets=test_suites_arm64) |

付録は、Android12をosp-android12-tests-releaseとしてラベルしますが、PDFハイパーリンクターゲットは、aosp-android12L-tests-releaseを対象としています。 どちらも保存され、区別されます。 GTSV およびセキュリティ パッチの MADA/EDLA セルは、ソースで空白です。値が発明されていません。 パートナーリンクは、アカウントアクセスを必要とする場合があります。

## 21 英語 V1.3 歴史追加と違い {#21-english-v13-historical-additions-and-differences}

次のレコードは2021英語のソースに属し、中国語V3.0を上書きせず、現在の認証要件ではありません。 上記に共有材料が統合され、ユニークなバージョン例と競合がここに追跡されます。

英語 pp2–3 では Go at2GB 以下が必要です。 PX30 は RK3326 のサブライセンス/Android を使用していますが、 PX30 uboot/kernel を使用します。 Page4 古い Widevine L1 リストは RK3288/RK3399 です; page5 OpteeV2 は RK3326/RK3566/RK3568、othersV1 をリストします。 新規のメインテキストにこれらの古いリストを置換しないでください。

pp7-9 は、一般的に 3 ヶ月有効なセキュリティ パッチを言う。古いツール RKTools/windows/KeyBoxWrite_v1.51_0109.zip と Rockchip_User_Guide_KeyWrite_CN.pdf. Keybox 素材は、中国 GtsEdiHostTestCases とは異なり、 CTS ケースを 1 つ指定します。 Android11 media1.5、古いパス/tmp/android-cts-media/android-cts-media-1.4。 これらはバージョン固有のままです。

英語 STS は、sts-engbuild と中国語のsts-dynamic-full を実行します。英語 VTS のリトライは vts --retry0 を実行しています。 実際のスイートをチェックし、混入しないでください。 GOATSは、クランとRGA2→RGA2Gパッチが必要です。 2018年4月1日以降は、update.imgとPHA/3PL/TAMのガイドではなくZIPが保持されます。

| 歴史 Android11 プラットフォーム | ゴーエクスプレス | 正規表現 |
| --- | --- | --- |
| RK3326 | フィードバック | WIP |
| RK3566 | フィードバック | フィードバック |
| RK3368a | WIP | WIP |
| RK3288 | N/A | WIP |
| RK3399 | N/A | WIP |

Ready/WIP/N/A は歴史ある状態です。 下記のソースコードは、古いSDK値を保持するために英語ページで保持されます。重複は実証を保持します。 英語コードコメントは変更されません。

英語版のソースコードページ2 コード:

```text
lunch rk3326_rgo-user
```

英語版のソースコード3:

```text
device/rockchip/rk3326/BoardConfig.mk
PRODUCT_UBOOT_CONFIG := px30
```

```text
https://docs.partner.android.com/gms/building/integrating/gms-download
```

```text
https://drive.google.com/drive/folders/1gxxMalTC99Y2SvyRDUfiDFvY_k4OzjO5
```

```text
# Initialize with repo
repo init -u https://partner-android.googlesource.com/platform/manifest -b r-aml-prebuilt-release
# Starting synchronize, please check if `.repo/manifests/default.xml` exists.
repo sync -c -j8
```

英語版のソースコードページ4:

```text
diff --git a/default.xml b/default.xml
index 7be1f37..01ccba9 100644
--- a/default.xml
+++ b/default.xml
@@ -4,7 +4,7 @@
   <remote name="ohd"
            fetch=".."
            review="https://partner-android-review.googlesource.com/" />
- <default revision="r-aml-prebuilt-release"
+ <default revision="refs/tags/mainline_m_2020_dec_preload_5"
            remote="ohd" />
   <!-- Google-signed Mainline prebuilt module projects !-->
```

```text
BOARD_WIDEVINE_OEMCRYPTO_LEVEL := 3
```

```text
BUILD_WITH_EEA := true
BUILD_WITH_EEA_TYPE := type1 (Please config according to your EEA type)
```

英語版のソースコードページ5:

```text
BUILD_WITH_GOOGLE_MARKET := true
# Only change the following macro when your product has radio
BUILD_WITH_GOOGLE_MARKET_ALL := true
# When creating the user build, please set this macro to false to delete the
Rockchip StressTest tool, otherwise the device may not start normally.
PRODUCT_HAVE_RKAPPS := false
```

```text
diff --git a/device.mk b/device.mk
index 63bb4ac..4340170 100644
--- a/device.mk
+++ b/device.mk
@@ -899,7 +899,7 @@ ifeq ($(strip $(BUILD_WITH_GOOGLE_MARKET)), true)
     OVERRIDE_TARGET_FLATTEN_APEX := true
     PRODUCT_PROPERTY_OVERRIDES += ro.apex.updatable=false
     # 2G A Go
- #TMP_GMS_VAR := $(TMP_GMS_VAR)_2gb
+ TMP_GMS_VAR := $(TMP_GMS_VAR)_2gb
   endif
   ifeq ($(strip $(BUILD_WITH_EEA)),true)
     BUILD_WITH_GOOGLE_MARKET_ALL := true
```

```text
PRODUCT_HAVE_OPTEE := true
```

```text
BOARD_GRAVITY_SENSOR_SUPPORT := true
BOARD_COMPASS_SENSOR_SUPPORT := true
```

```text
BOARD_BLUETOOTH_LE_SUPPORT := false
```

```text
BUILD_WITH_GOOGLE_FRP := true
```

英語版のソースコードページ6 コード:

```text
BOARD_AVB_ENABLE := true
```

```text
RKDocs/android/patches/gms/0001-libavb-Lock-the-device-when-the-device-init-or-write.patch
```

```text
BOARD_USES_AB_IMAGE := true
BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := true
# Please add the following changes if it does not exist:
ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
  include device/rockchip/common/BoardConfig_AB.mk
  TARGET_RECOVERY_FSTAB := device/rockchip/rk356x/rk3566_rgo/recovery.fstab_AB
endif
```

```text
ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
  include device/rockchip/common/BoardConfig_AB.mk
  TARGET_RECOVERY_FSTAB := device/rockchip/rk356x/rk3566_rgo/recovery.fstab_AB
endif
+ # The following overlay must be placed after `include
device/rockchip/common/BoardConfig_AB.mk`
+BOARD_SUPER_PARTITION_SIZE := 3263168512
+BOARD_ROCKCHIP_DYNAMIC_PARTITIONS_SIZE := $(shell expr $(BOARD_SUPER_PARTITION_SIZE) - 4194304)
```

```text
diff --git a/configs/rk3568_defconfig b/configs/rk3568_defconfig
index b7d433a..a87e2e3 100644
--- a/configs/rk3568_defconfig
+++ b/configs/rk3568_defconfig
@@ -204,6 +204,7 @@ CONFIG_AVB_LIBAVB=y
 CONFIG_AVB_LIBAVB_AB=y
 CONFIG_AVB_LIBAVB_ATX=y
 CONFIG_AVB_LIBAVB_USER=y
+CONFIG_ANDROID_AB=y
 CONFIG_RK_AVB_LIBAVB_USER=y
 CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
```

英語版のソースコードページ7:

```text
device/rockchip/common/BoardConfig.mk:
BOARD_SELINUX_ENFORCING ?= true
```

```text
diff --git a/prebuild.mk b/prebuild.mk
index 28391f6..7f38922 100644
--- a/prebuild.mk
+++ b/prebuild.mk
@@ -4,3 +4,4 @@ $(warning You can disable this by removing this and setting
BOARD_RECORD_COMMIT_
 $(shell test -d .repo && .repo/repo/repo manifest -r -o
$(OUT_DIR)/commit_id.xml)
 -include $(TARGET_DEVICE_DIR)/prebuild.mk
+ROCKCHIP_BUILD_NUMBER := 202001 (Some numbers)
```

```text
build/make:
core/version_defaults.mk
PLATFORM_SECURITY_PATCH := 2020-03-05
```

```text
diff --git a/configs/rk3568_defconfig b/configs/rk3568_defconfig
index 46440b6..22831d2 100644
```

英語版のソースコードページ8コード:

```text
--- a/configs/rk3568_defconfig
+++ b/configs/rk3568_defconfig
@@ -205,6 +205,10 @@ CONFIG_AVB_LIBAVB=y
 CONFIG_AVB_LIBAVB_AB=y
 CONFIG_AVB_LIBAVB_ATX=y
 CONFIG_AVB_LIBAVB_USER=y
 CONFIG_RK_AVB_LIBAVB_USER=y
 CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
+CONFIG_ANDROID_WRITE_KEYBOX=y
+CONFIG_ANDROID_KEYMASTER_CA=y
+CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
```

```text
1. A single testcase report from CTS.
2. Device information (Ask 3pl for a template).
3. A file ends with .txt and includes Device ID.
Google Requests to use Device ID to apply the key:
Device ID within the file should meet the following properties:
    1. Unique and cannot be duplicate of another Device IDs within the file
    2. Must be between 1-32 characters in length
    3. Only following characters allowed [a-z][A-Z][0-9][_][-][.]
    4. No whitespaces allowed
Device ID files have the following requirements:
    1. ASCII text file in unix format.
    2. File name should be created with the following characters [a-z][A-Z][0-
9][_][-][.] in a meaningful way (e.g. Make_Model_Date_Quantity.txt)
    3. Must only contain Device IDs. No comments, headers, or other
information
    4. One Device ID per line
    5. No duplicate Device IDs within file
    6. No blank lines
    7. No white spaces
```

英語版のソースコード10コード:

```text
In Ubuntu, you can add the following content to ~/.bashrc or edit the
following into a file such as env, then source env before testing:
export JAVA_HOME=/home/Your_Name/Software/jdk1.8.0_77
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=${JAVA_HOME}/bin:$PATH
export PATH=/home/Your_Name/Software/android-sdk-linux/tools:$PATH
export PATH=/home/Your_Name/Software/android-sdk-linux/platform-tools:$PATH
export PATH=/home/Your_Name/Software/android-sdk-linux/build-tools/19.0.0:$PATH
```

```text
sudo apt-get install lib32stdc++6 lib32z1
```

```text
$ sudo apt-get install python-dev
```

```text
$ sudo apt-get install python-protobuf
$ sudo apt-get install protobuf-compiler
```

```text
$ sudo apt-get install python-virtualenv
$ sudo apt-get install python-pip
```

```text
$ sudo apt install virtualenv
```

```text
sudo apt autoremove python-virtualenv
sudo apt autoremove virtualenv
sudo ln -sf ~/.local/bin/pip2 /usr/bin/pip
pip install --user virtualenv
```

英語版のソースコードページ11コード:

```text
Q: Replace your adb/fastboot
A: Take adb as an example, type in the terminal:
whereis adb
$ adb: /home/rockchip/Software/android-sdk-linux/platform-tools/adb
adb kill-server
After confirming the location of adb/fastboot, replace the adb/fastboot binary
```

```text
run cts --shard-count 3 -s SN1 -s SN2 -s SN3
```

```text
CtsKeystoreTestCases
android.keystore.cts.KeyAttestationTest#testEcAttestation
android.keystore.cts.KeyAttestationTest#testRsaAttestation
android.keystore.cts.KeyAttestationTest#testEcAttestation_DeviceLocked
android.keystore.cts.KeyAttestationTest#testRsaAttestation_DeviceLocked
```

英語のソースページ12コード:

```text
adb shell settings put global hidden_api_policy 1
```

```text
adb install -r -g CtsVerifier.apk
```

英語版のソースコード13コード:

```text
adb shell appops set com.android.cts.verifier android:read_device_identifiers allow
```

```text
adb shell appops set com.android.cts.verifier MANAGE_EXTERNAL_STORAGE 0
```

```text
$ vi .bashrc
export APE_API_KEY=/path/to/key.json
```

英語のソース ページ14 コード:

```text
diff --git a/drivers/video/rockchip/rga2/Kconfig b/drivers/video/rockchip/rga2/Kconfig
index efc1ef6..3458051 100644
--- a/drivers/video/rockchip/rga2/Kconfig
+++ b/drivers/video/rockchip/rga2/Kconfig
@@ -1,5 +1,5 @@
 # SPDX-License-Identifier: GPL-2.0
-menu "RGA2"
+menu "RGA2G"
        depends on ARCH_ROCKCHIP
 config ROCKCHIP_RGA2
```

```text
rockchip~rk3326_qgo~rk3326_qgo~10~QD1A.190821.014.C2~201911~user~release-keys$
ls
boot-debug.img boot.img dtbo.img misc.img recovery.img super.img
vbmeta.img
```

英語のソースページ15コード:

```text
repo init -m Android10_Express.xml
# For Android 11
repo init -m Android11_Express.xml
```

```text
repo init --repo-url=ssh://git@www.rockchip.com.cn:2222/repo-release/tools/repo.git -u ssh://git@www.rockchip.com.cn:2222/Android_Qt/manifests.git -m Android10_Express.xml
# Android 11
repo init --repo-url=ssh://git@www.rockchip.com.cn:2222/repo-release/tools/repo.git -u ssh://git@www.rockchip.com.cn:2222/Android_R/manifests.git -m Android11_Express.xml
```

```text
BUILD_WITH_GOOGLE_GMS_EXPRESS := true
```

英語版のソースコードページ16 コード:

```text
diff --git a/gms-express.xml b/gms-express.xml
index 78f4d99..de93557 100644
--- a/gms-express.xml
+++ b/gms-express.xml
@@ -16,5 +16,5 @@
  -->
  <!-- These are configurations that should exist on GMS Express devices. -->
  <config>
- <feature name="com.google.android.feature.GMSEXPRESS_BUILD " />
+ <feature name="com.google.android.feature.GMSEXPRESS_PLUS_BUILD" />
  </config>
```

```text
patch/frameworks/base/increase_waiting_time_for_setup_wizard.diff
```

```text
patches/gms/0001-libavb-Lock-the-device-when-the-device-init-or-write.patch
```

## 22 ソース技術リンクインデックス {#22-source-technical-link-index}

PDFページから保持される技術リンク。 パートナーアクセスが必要で、ログインや操作が試みられなかった。

- [CN PDF p.4](https://docs.partner.android.com/gms/policies/domains/reqs?authuser=2#nearby-share)

- [CN PDF p.5](https://docs.partner.android.com/gms/policies/domains/reqs?authuser=3#10_android_go)

- [CN PDF p.5](https://docs.partner.android.com/gms/policies/domains/reqs?authuser=3#64-bit-gms)

- [CN PDF p.11](https://docs.partner.android.com/gms/policies/regional/eea-builds)

- [CN PDF p.17](https://cs.android.com/android/platform/superproject/+/android12-security-release:)

- [CN PDF p.17](https://cs.android.com/android/platform/superproject/+/android13-security-release:)

- [CN PDF p.17](https://cs.android.com/android/platform/superproject/+/android14-security-release:)

- [CN PDF p.26](https://source.android.com/docs/core/ota/apex?authuser=2#vbmeta-signing)

- [CN PDF p.30](https://docs.google.com/document/d/1SK2LvrqvTQDEvK8WlB-EujCVvyEogiz4O83gtNkd_sU/edit)

- [CN PDF p.30](https://docs.partner.android.com/gms/policies/edla/edla-other-form)

- [CN PDF p.54](https://docs.partner.android.com/gms/policies/domains/reqs?authuser=2&hl=zh-cn#app-standby-buckets)

- [CN PDF p.67](https://docs.partner.android.com/gms/building/enterprise/zero-touch/implementing?hl=en#remove-oobconfig)

- [CN PDF p.75](https://docs.partner.android.com/gms/policies/regional/eea-builds?hl=en#v2-build-reqs)

- [CN PDF p.76](https://issuetracker.google.com/)

- [PDF p.11](https://support.google.com/androidpartners_gms/answer/9380762?hl=en)

{% endraw %}
