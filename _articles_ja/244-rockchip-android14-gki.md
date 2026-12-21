---
title: Rockchip Android14 GKI:モジュール、ビルド、トラブルシューティング
description: Rockchip Android14 GKI:モジュール、ビルド、トラブルシューティング
excerpt: Rockchip Android14 GKI:モジュール、ビルド、トラブルシューティング
translation_key: 244-rockchip-android14-gki
slug: 244-rockchip-android14-gki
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

# Rockchip Android14 GKI:モジュール、ビルド、トラブルシューティング

ソーススコープ: Rockchip Android14 GKI、中国 RK-KF-YF-775 と 英語 RK-KF-YF-778、V1.1.1、各 21 ページ。 中国番号付けと完全な中国技術ボディは、メインラインです。 下記のとおり、英語の違いが確認されています。 これらは、現在のポリシーチェックやArmSoMボードのサポートが検証されていない、歴史的なSDK手順と認証ステートメントです。 コマンドは、ハードウェアテストを実行しない、ドキュメンタリー例です。 パーティションをフラッシュまたは変更する前にデータをバックアップします。

## 1.1 GKIの意味 {#11-what-gki-means}

GKI(Generic Kernel Image)は、一般的なコアカーネルをSoC/boardドライバで動かし、読みやすいモジュールに移行しました。 安定したカーネルモジュールインターフェースにより、モジュールとコアの独立した更新が許可されます。 インターフェイスは上流を拡張できます。 ベンダーは、定義されたインタフェースを使用する必要があります。新しいコアインターフェイスは、事前に計画する必要がある可能性のある長いプロセスであるGoogleに提出する必要があります。 ソースは、Android14 GMS/EDLA認証の難しさとして必須GKIを記述します。

![GKIの建築](/docs/rockchip-android14-gki/images/architecture-en.webp)

GKIアーキテクチャ - 元のソース図、PDFページ5(EN)。

## 1.2 GKIが必要な製品 {#12-products-requiring-gki}

ソースは、GMSとEDLAの認定を求める製品にGKIが必要です。 Android14、Android13、またはRK3588 / RK3588SZのAndroid12。 これらを望まない製品は、GKIを使用する必要はありません。

## 1.3 GKI対非GKI {#13-gki-versus-non-gki}

| アイテム | GKI | ノンギク |
| --- | --- | --- |
| boot.img | Googleは定期的にリリースします。このコードはローカルで変更することはできません。 | RK の源から造られる; 自由に修飾可能。 |
| ドライバーモジュール | KOローディング; 呼ばれたインターフェイスはGoogle boot.imgによって輸出されなければなりません。 | ブートに組み込まれたRKソースは、変更/新しいインターフェイスを可能にします。 |
| カーネルソース | RK ソースは、ドライバーKOのみをコンパイルします。 | RK ソースは、.o モジュールが埋め込まれた完全なカーネルとドライバをビルドします。 |

U-Boot は、ヘッダ V4 (ソースのスペル head4) をサポートしなければなりません。 GKIはvendor_boot、init_bootおよび資源の仕切りを加え、A/Bを可能にします。 上記は、英語カーネルコード表がドライバーモジュールテーブルを繰り返す。上述の中国カーネルコード比較は保持される。

## 2 適応ステータス {#2-adaptation-status}

ソースカーネルは6.1です。各リストされたチップが適応されます。 基板の認証ではなく、チップレベルのSDKステートメントです。

| チップ | ステータス |
| --- | --- |
| RK3562 | 適応 |
| RK3568 | 適応 |
| RK3566 | 適応 |
| RK3588 | 適応 |
| RK3588S | 適応 |
| RK3326 | 適応 |
| PX30 | 適応 |
| RK3399 | 適応 |
| RK3576 | 適応 |

## 3 アップストリームカーネルのダウンロードとビルド {#3-upstream-kernel-download-and-build}

Googleは、boot.imgを比較的長い間隔で公開します。 検証/デバッグ用に、上流カーネルをダウンロードして boot.img を構築します。 Googleサーバへのアクセスが必要です。その結果、out/boot.imgです。

```sh
repo init -u https://android.googlesource.com/kernel/manifest -b common-android14-6.1
tools/bazel run //common:kernel_aarch64_dist -- --dist_dir=out
```

## 4 SDK ディレクトリ {#4-sdk-directories}

| 目的 | パス |
| --- | --- |
| カーネルKOファイル | mkcombinedroot/vendor_ramdisk/lib/modules/ |
| グーグル boot.img | mkcombinedroot/prebuilts/boot-6.1.img |
| AOSP 保護済み KO | カーネル/ビルド/6.1/arm64/ |
| Kernel-6.1 KOのスタートアップ注文 | mkcombinedroot/res/vendor_ramdisk_modules.load |
| アンドロイドのinit KOの順序 | mkcombinedroot/res/vendor_modules.load |

## 5 ビルド環境 {#5-build-environment}

中国語の§5および英語の§9に従ってUbuntu20.04かnewerおよびpahole1.25を使用して下さい。 代わりに、英語の§5はpahole1.25またはnewerを言う; この違いは、黙って解決されていません。 英語 §9 は、これらの要件を繰り返し、その後のチャプター番号を 1 つずつシフトします。

## 6.1 GKIを有効にする {#61-enable-gki}

Androidデバイス製品ディレクトリにBOARD_BUILD_GKIを設定。 RK3562_UGOは既に有効になっています。 スタンドアローンU-Bootコンパイルでは、A/Bを構成で有効化します。完全なbuild.shビルドは、A/Bマクロを自動的に追加します。 ソースパッチは、rk3568/rk3588ファイル名をミックスし、Android13のチェックアウトとフェルールとして偽りをスペルミスします。 これらのソースリテラルは保持され、関連のないターゲットを選択する指示はありません。

```diff
~/a2_Android14_sdk/device/rockchip/rk3562$ git diff
diff --git a/rk3562_u/BoardConfig.mk b/rk3562_u/BoardConfig.mk
old mode 100644
new mode 100755
index 50da541..06da5f3
--- a/rk3562_u/BoardConfig.mk
+++ b/rk3562_u/BoardConfig.mk
@@ -15,10 +15,21 @@
#
include device/rockchip/rk3562/BoardConfig.mk
BUILD_WITH_GO_OPT := false
-BOARD_BUILD_GKI := fasle
+BOARD_BUILD_GKI := true
```

```diff
~/a2_Android13_sdk/u-boot$ git diff
diff --git a/configs/rk3568_defconfig b/configs/rk3568_defconfig
index fbd9820acc..e23e438792 100644
--- a/configs/rk3588_defconfig
+++ b/configs/rk3588_defconfig
@@ -207,6 +207,7 @@ CONFIG_RSA_N_SIZE=0x200
CONFIG_RSA_E_SIZE=0x10
CONFIG_RSA_C_SIZE=0x20
CONFIG_SHA512=y
CONFIG_LZ4=y
CONFIG_LZMA=y
CONFIG_SPL_GZIP=y
@@ -220,3 +221,4 @@ CONFIG_RK_AVB_LIBAVB_USER=y
CONFIG_OPTEE_CLIENT=y
CONFIG_OPTEE_V2=y
CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
+CONFIG_ANDROID_AB=y
```

## 6.2 画像を作成する {#62-build-images}

完全コンパイルは非GKIと同じです。 ローカルカーネルビルドでは、resource.img と KO モジュールを vendor_boot.img にパッケージ化し、実際のカーネルは Google の mkcombinedroot/prebuilts/boot-6.1.img です。 その結果、update.imgをフラッシュします。 デバッグ中、vendor_boot.imgは独自に構築することができます。

```sh
source build/envsetup.sh
lunch rk3562_ugo-userdebug
./build.sh -ACUKup
# output: rockdev/Image-rk3562_ugo/update.img
make installclean;make vendorbootimage -j12
# output: out/target/product/rk3562_ugo/vendor_boot.img
```

## 6.3 書き込み {#63-flashing}

Rockchip開発ツールでrockdev/Image-rk3562_ugo/update.imgをフラッシュするか、別々の画像をフラッシュします。 別々の画像については、ツールの空白エリア→インポート設定→TXT→parameter.txtを右クリックします。 対応する画像ごとに A と B が同じ画像を使用します。 偽名は、ロックデフ/Image-rk3588_t/が、そのツリー名はrk3562_ugo; 実際の製品を選択し、混合例ではありません。

![完全画像の書き込み](/docs/rockchip-android14-gki/images/flash-complete-en.webp)

完全画像の書き込み - 元のソース図、PDFページ9(EN)。

![インポートパーティションの設定](/docs/rockchip-android14-gki/images/flash-import-en.webp)

インポートパーティション構成 - 元のソース図、PDFページ10(EN)。

![別々の画像の書き込み](/docs/rockchip-android14-gki/images/flash-parts-en.webp)

別々の画像の書き込み - 元のソース図、PDFページ10(EN)。

```text
rockdev/Image-rk3562_ugo
├── baseparameter.img
├── boot.img
├── dtbo.img
├── init_boot.img
├── MiniLoaderAll.bin
├── misc.img
├── parameter.txt
├── resource.img
├── super.img
├── uboot.img
├── update.img
├── vbmeta.img
└── vendor_boot.img
```

## 7.1 ドライバーモジュールの追加と構築 {#71-adding-and-building-driver-modules}

1. 適切なカーネル-6.1 ディレクトリに新しいドライバを配置します。 gt1x タッチスクリーンでは、ドライバ/input/touchscreen/ を使用し、Makefile と Kconfig を正常に追加します。 2. . アーチ/arm64/configs/xxx_gki.configを作成し、CONFIG_TOUCHSCREEN_GT1X=mを加えて下さい;mはKOを造ります。 3. . 適切な .load リストにファイル名を追加します。

| .load ファイル | 参加条件 | メイキングファイル | ロードステージ |
| --- | --- | --- | --- |
| vendor_ramdisk_modules.loadの特長 | vendor_boot | vendor_ramdisk_gki.mk | ラムディスク・インシット |
| vendor_modules.loadの特長 | ベンダー | vendor_gki.mk | Android スタートアップ |
| recovery_modules.loadの特長 | 回復 | recovery_gki.mk | 回復 |

タッチスクリーン/センサーなどの初期負荷要件のないドライバーは、Androidステージのロードを好む。 mkcombinedroot を入力し、xxx_tp.ko を以下のように再/vendor_modules.load に追加し、super.img をビルドしてフラッシュします。 このようなKOファイルはvendor_dlkm/lib/modules/に格納されます。デバッグ中に、コンパイル済みのKOをそこに押して、自動的にロードするように再起動します。 mkcombinedroot/res/vendor_ramdisk_modules.load の既存の順序を変更しないでください。これは起動を防ぐことができます。 モジュールを必然的に追加しないでください。 より多くの ramdisk モジュールが遅いブート。 vendor_modules.load は影響が少なくなります。

```sh
cd mkcombinedroot
```

```diff
diff --git a/res/vendor_modules.load b/res/vendor_modules.load
index e69de29..a53449f 100644
--- a/res/vendor_modules.load
+++ b/res/vendor_modules.load
@@ -0,0 +1,4 @@
pcie-dw-rockchip.ko
cfg80211.ko
+xxx_tp.ko
```

4. カーネルの変更のための優先./build.sh -K:それは自動的にmkcombinedroot/vendor_ramdisk/lib/modulesにKOをコピーします。そこから完全なビルドはvendor_boot.imgかsuper.imgを詰めます。 カーネルのスタンドアローンビルドはコピーしません。 mkcombinedroot を入力して ./copy_modules.sh を実行してください。 5. .. プロジェクトルートから、以下のコマンドでvendor_boot.imgをパックし、出力をフラッシュします。 ベンダーパーティションKOは、super.imgビルド/フラッシュを完全に要求する代わりに、必要です。 6. .. ブートして検証します。 起動後にテスト用に、ベンダーKOをプッシュして手動でマウントすることができます。 DTSが変更された場合、kernel-6.1/resource.imgもフラッシュします。 中国語のソースは、認証のためのステップ番号5を繰り返します。 英語番号6。

```sh
make installclean;make vendorbootimage -j12
# output: out/target/product/rk3562_ugo/vendor_boot.img
```

| ブートモード | ストレージ | ディスプレイ | キーパッド | バッテリー | PMIC | TP | センサー | NFC/Wi-Fi/BT の特長 | カメラ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 回復 | Y | Y | Y | Y | Y | N | N | N | N |
| 充電器 | Y | Y | Y | Y | Y | N | N | N | N |
| アンドロイド | Y | Y | Y | Y | Y | Y | Y | Y | Y |

AOSPローディング段階の行列:Y は読み込まれることを意味します;N は荷を積むことを意味しません。

## 8.1 Uボットログ {#81-u-boot-logs}

| コンテンツ | ヘッダーバージョン |
| --- | --- |
| vendor_ramdisk (v-ramdisk) の | V3+ |
| bootconfig(ブートコンフィグ) | V4+ |

```text
## Booting Android Image at 0x003ff000 ...
Kernel: 0x00400000 - 0x03088ffc (45604 KiB)
v-ramdisk: 0x0a200000 - 0x0a6944c8 (4690 KiB)
ramdisk: 0x0a6944c8 - 0x0a7e54df (1349 KiB)
bootconfig: 0x0a7e54df - 0x0a7e559c (1 KiB)
bootparams: 0x0a7e559c - 0x0a7e759c
```

## 8.2 Androidログとbootconfig {#82-android-logs-and-bootconfig}

ソースは、その例を呼び出します GKI バージョン 5.10.117-android13-9-00037-gbc08447eb7bd, しかし、ログはアンドロイド12を言います; どちらも、Android14/6.1ビルドバージョンではなく、歴史的なサンプルです。 Header V4 はカーネルコマンドラインで androidboot.xxx を運ぶ必要はありません。これらは bootconfig に所属し、 cat /proc/bootconfig で検査します。

```text
[ 0.000000][ T0] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[ 0.000000][ T0] Linux version 5.10.117-android12-9-00037-gbc08447eb7bd
(build-user@build-host) (Android (7284624, based on r416183b) clang version
12.0.5 (https://android.googlesource.com/toolchain/llvm-project
c935d99d7cf2016289302412d708641d52d2f7ee), LLD 12.0.5
(/buildbot/src/android/llvm-toolchain/out/llvm-project/lld c935d99d7cf2016289302412d708641d52d2f7ee)) #1 SMP PREEMPT
Thu Aug 25 15:24:20 UTC 2022
```

```text
[ 0.000000][ T0] Kernel command line: stack_depot_disable=on
kasan.stacktrace=off kvm-arm.mode=protected cgroup_disable=pressure
cgroup.memory=nokmem storagemedia=emmc console=ttyFIQ0 firmware_class.path=/vendor/etc/firmware
init=/init rootwait ro loop.max_part=7 bootconfig buildvariant=userdebug earlycon=uart8250,mmio32,0xfeb50000 irqchip.gicv3_pseudo_nmi=0
```

## 8.3 成功したKOローディング {#83-successful-ko-loading}

```text
[ 1.034730][ T1] Run /init as init process
[ 1.036190][ T1] init: init first stage started!
[ 1.040534][ T1] init: Loading module /lib/modules/io-domain.ko with args
''
[ 1.042038][ T1] init: Loaded kernel module /lib/modules/io-domain.ko
```

## 8.4 KOローディングエラー {#84-ko-loading-errors}

```text
[ 0.805736][ T1] cryptodev: Unknown symbol crypto_ahash_final (err -2)
[ 0.806383][ T1] cryptodev: Unknown symbol sg_nents (err -2)
[ 0.806972][ T1] cryptodev: Unknown symbol crypto_alloc_akcipher (err -2)
[ 0.819768][ T1] Kernel panic - not syncing: Attempted to kill init!
exitcode=0x00007f00
```

不明なsymbol エラーは、boot.img が crypto_ahash_final、sg_nents および crypto_alloc_akcipher をエクスポートしないということを示しています。 別のエクスポートされたインタフェース(カーネル-6.1/アンドロイドを検索)、またはインターフェイスが §10 のように拡張子を提出する必要がある場合。 英語版 §8.4 は、この通常は発生せず、このPDFから非公開のセクション「ABI」を参照していると述べています。 中国の解像度とExecのフォーマットエラーケースの後に保持されます。英語は後者を省略します。

```text
[ 1.825070][ T1] init: Failed to insmod '/lib/modules/gc05a2.ko' with args
'': Exec format error
[ 1.825094][ T1] init: LoadWithAliases was unable to load gc05a2
[ 1.826118][ T1] init: Failed to load kernel modules
[ 1.827032][ T1] init: InitFatalReboot: signal 6
[ 1.836535][ T1] init: #00 pc 000000000031fe7c /init
(unwindstack::AndroidLocalUnwinder::InternalUnwind(std::__1::optional<int>,
unwindstack::AndroidUnwinderData&)+92) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836603][ T1] init: #01 pc 000000000031444c /init
(android::init::InitFatalReboot(int)+204) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836638][ T1] init: #02 pc 0000000000314b00 /init
(android::init::InstallRebootSignalHandlers()::$_0::__invoke(int)+32) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836658][ T1] init: #03 pc 0000000000000860 [vdso]
[ 1.836685][ T1] init: #04 pc 00000000004ddfb0 /init (abort+176)
(BuildId: aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836719][ T1] init: #05 pc 0000000000319dac /init
(android::init::InitAborter(char const*)+44) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836760][ T1] init: #06 pc 000000000049eed0 /init
(android::base::SetAborter(std::__1::function<void (char
const*)>&&)::$_0::__invoke(char const*)+80) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836793][ T1] init: #07 pc 000000000049e664 /init
(android::base::LogMessage::~LogMessage()+356) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836824][ T1] init: #08 pc 000000000030adc8 /init
(android::init::FirstStageMain(int, char**)+8696) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836870][ T1] init: #09 pc 00000000004dbd9c /init
(__real_libc_init(void*, void (*)(), int (*)(int, char**, char**),
structors_array_t const*, bionic_tcb*)+716) (BuildId:
aec5ebfd90cec4000c74ac83c809ae14)
[ 1.836887][ T1] init: Reboot ending, jumping to kernel
```

Exec 形式のエラーロード gc05a2.ko はビルド環境の不一致、通常は間違ったパホールバージョンを示します。 チェック pahole --version の v1.25 です。 ソースは、以下のようにダウンロード/ビルドのpaholeを提案します。 ドワーフがインストールされている場合、その除去はホスト環境に影響を与えます。 「latest」クローンはピン留めされていないので、結果バージョンを記載された1.25要件に対して確認します。 ビルドが失敗すると、中国ソースはhttps://pan.baidu.com/s/1JP1F0EjzSn25ZVUsbO89Zg(コードzy6z)を提供し、 /usr/local/bin/paholeを置き換えます。 これは、テストされたバイナリの推奨事項ではなく、統一された歴史のダウンロードです。

```sh
pahole --version
git clone https://git.kernel.org/pub/scm/devel/pahole/pahole.git
sudo apt-get install cmake
sudo apt-get install libdw-dev
sudo apt-get --purge remove dwarves
# Run the following in the cloned pahole directory
mkdir build
cd build/
cmake -D__LIB=lib -DBUILD_SHARED_LIBS=OFF ..
sudo make install
pahole --version
```

## 8.5 bootcmdline 解析エラー {#85-bootcmdline-parsing-error}

```text
Failed to parse bootconfig: Value is redefined at 416.
```

デバイスは、cmdlineフィールドが重複しているため、リカバリを起動したり、入力したりできません。 U-Boot のシリアルコンソールで Ctrl+P を押しながら、すべての cmdline 情報を表示します。 重複フィールドを探し、デバイスとカーネルのDTSで定義を検索し、重複した定義を削除します。

## 8.6 マリKO障害 {#86-mali-ko-failure}

ミスマッチしたGPU KOは、ログカットの「Rockchipカーネル」とクラッシュサーフェスフリンガーで表示を残すことができます。 下記の診断サンプルを保存します。 lr/sp ラインは既に、ソース PDF で中断/破損しており、再構築されていません。 GPU KO をコンパイルし、対応するベンダー/Rockchip/common/gpu ディレクトリにコピーします。 デバイス製品ディレクトリに、チップ固有のGPU構成をPRODUCT_KERNEL_CONFIGに追加します。

```text
04-27 22:45:27.653 366 366 F DEBUG : *** *** *** *** *** *** *** *** ***
*** *** *** *** *** *** ***
04-27 22:45:27.653 366 366 F DEBUG : Build fingerprint:
'rockchip/rk3562_t/rk3562_t:13/TQ2A.230305.008.F1/eng.wlq.20230427.101925:userdebug/release-keys'
04-27 22:45:27.653 366 366 F DEBUG : Revision: '0'
04-27 22:45:27.653 366 366 F DEBUG : ABI: 'arm64'
04-27 22:45:27.653 366 366 F DEBUG : Timestamp: 2023-04-27
22:45:27.509738048+0000
04-27 22:45:27.653 366 366 F DEBUG : Process uptime: 2s
04-27 22:45:27.653 366 366 F DEBUG : Cmdline: /system/bin/surfaceflinger
04-27 22:45:27.653 366 366 F DEBUG : pid: 335, tid: 360, name:
surfaceflinger >>> /system/bin/surfaceflinger <<<
04-27 22:45:27.653 366 366 F DEBUG : uid: 1000
04-27 22:45:27.653 366 366 F DEBUG : tagged_addr_ctrl: 0000000000000001
(PR_TAGGED_ADDR_ENABLE)
04-27 22:45:27.653 366 366 F DEBUG : signal 6 (SIGABRT), code -1
(SI_QUEUE), fault addr --------
04-27 22:45:27.653 366 366 F DEBUG : Abort message: 'no suitable EGLConfig
found, giving up'
04-27 22:45:27.653 366 366 F DEBUG : x0 0000000000000000 x1
0000000000000168 x2 0000000000000006 x3 000000710899d340
04-27 22:45:27.654 366 366 F DEBUG : x4 7568661f2b636d74 x5
7568661f2b636d74 x6 7568661f2b636d74 x7 7f7f7f7f7f7f7f7f
04-27 22:45:27.654 366 366 F DEBUG : x8 00000000000000f0 x9
000000739bcbda00 x10 0000000000000001 x11 000000739bcff6a0
04-27 22:45:27.654 366 366 F DEBUG : x12 000000710899d310 x13
0000000000000027 x14 000000710899d4e0 x15 00000000197b1a4f
04-27 22:45:27.654 366 366 F DEBUG : x16 000000739bd6dd58 x17
000000739bd48770 x18 0000007108812000 x19 00000000000000ac
04-27 22:45:27.654 366 366 F DEBUG : x20 00000000000000b2 x21
000000000000014f x22 0000000000000168 x23 00000000ffffffff
04-27 22:45:27.654 366 366 F DEBUG : x24 b4000071bbca60b0 x25
000000710899dcb0 x26 000000710899dff8 x27 00000000000fe000
04-27 22:45:27.654 366 366 F DEBUG : x28 000000710899daf0 x29
000000710899d3c0
04-27 22:45:27.654 366 366 F DEBUG : lr 000000739bcef3f4 sp
00000071089ndroid.runtime/lib64/bionic/libc.so (__pthread_start(void*)+208)
(BuildId: e2429c64ab29f2d0ffc5a8f42c0c1b80)
04-27 22:45:27.655 366 366 F DEBUG : #09 pc 0000000000054c50
/apex/com.android.runtime/lib64/bionic/libc.so (__start_thread+64) (BuildId:
e2429c64ab29f2d0ffc5a8f42c0c1b80)
```

| チップ | PRODUCT_KERNEL_CONFIG |
| --- | --- |
| RK3588 | gki_defconfig rockchip_gki.config の特長 |
| RK356X/RK3562 | gki_defconfig rockchip_gki.config rk356x.config の特長 |
| RK3326/RK3326-S; PX30/PX30-S | gki_defconfig rockchip_gki.config rk3326.config の特長 |
| RK3399 | gki_defconfig rockchip_gki.config rk3399.config の特長 |

RK3399 は、次のように rk3399.config を変更します。./build.sh -CK を実行し、その結果を Mali KO をベンダーにコピーします。

```diff
wlq@sys2_206:~/a0_Android13_gki/mkcombinedroot$ git diff configs/
diff --git a/configs/rk3399.config b/configs/rk3399.config
old mode 100644
new mode 100755
index 0d66674..a003ba5
--- a/configs/rk3399.config
+++ b/configs/rk3399.config
@@ -1,4 +1,11 @@
-CONFIG_MALI_MIDGARD=y
+CONFIG_MALI_MIDGARD=m
+CONFIG_MALI_PLATFORM_THIRDPARTY_NAME="rk"
+CONFIG_MALI_PLATFORM_THIRDPARTY=y
+CONFIG_MALI_DEBUG=y
+CONFIG_MALI_DEVFREQ=y
+CONFIG_MALI_DT=y
+CONFIG_MALI_EXPERT=y
+CONFIG_MALI_SHARED_INTERRUPTS=y
```

## 8.7 カーネルビルドの失敗 {#87-kernel-build-failure}

```text
BTF .btf.vmlinux.bin.o
Segmentation fault (core dumped)
LD .tmp_vmlinux.kallsyms1
KSYMS .tmp_vmlinux.kallsyms1.S
AS .tmp_vmlinux.kallsyms1.S
LD .tmp_vmlinux.kallsyms2
KSYMS .tmp_vmlinux.kallsyms2.S
AS .tmp_vmlinux.kallsyms2.S
LD vmlinux
BTFIDS vmlinux
FAILED: load BTF from vmlinux: Unknown error -22Makefile:1293: recipe for target
'vmlinux' failed
make[1]: *** [vmlinux] Error 255
arch/arm64/Makefile:214: recipe for target 'rk3588-evb1-lp4-v10.img' failed
make: *** [rk3588-evb1-lp4-v10.img] Error 2
failed to build some targets (21 seconds)
```

BTFのセグメンテーションの欠陥/間違い-22のために、ソースは§8.4のpaholeの取付けのプロシージャを繰り返します:クローンは、cmake/libdw-devをインストールし、既存のドワーフを削除し、ビルド/を作成し、-DBUILD_SHARED_LIBS=OFFと静的なコンパイルを構成します、sudoはインストールをし、バージョンを確認します。 建物が失敗した場合、中国は、事前ビルドされたダウンロード/コードを§8.4から繰り返します。 フォールバックと代わりにUbuntu20.04 + /pahole1.25を§9で繰り返す英語のオムツ。

## 9.1 モジュール読み込みログ {#91-more-module-loading-logs}

非表示のKOエラーを明らかにするために、initロギング率制限をリラックスしてください。 ソースは、device/rockchip/common/BoardConfig.mkにprintk.devkmsg=onを追加することでこれを実行します。

```diff
xxx@sys2_206:~/a0_Android13_gki/device/rockchip/common$ vim BoardConfig.mk
xxx@sys2_206:~/a0_Android13_gki/device/rockchip/common$ git diff
diff --git a/BoardConfig.mk b/BoardConfig.mk
index 0d1c886..1761ed0 100755
--- a/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -392,3 +392,5 @@ ifeq ($(strip $(BOARD_BASEPARAMETER_SUPPORT)), true)
endif
BOARD_WITH_SPECIAL_PARTITIONS := baseparameter:1M
endif
+
+BOARD_KERNEL_CMDLINE += printk.devkmsg=on
```

## 9.2 デバッグをパックする boot.img {#92-pack-a-debug-bootimg}

カーネルを通常ビルドして、arch/arm64/boot/Image を生成し、ヘッダ4 でパックします。

```sh
mkbootimg --kernel arch/arm64/boot/Image --header_version 4 --output ../mkcombinedroot/prebuilts/boot-6.1.img
```

## 9.3 公開カーネルインターフェイス {#93-published-kernel-interfaces}

標準インターフェイス定義は、上流共通/アンドロイドディレクトリにあります。

```text
:~/a5_google_kenrel/common$ tree a
android/ arch/
wlq@sys2_206:~/a5_google_kenrel/common$ tree android/
android/
├── abi_gki_aarch64
├── abi_gki_aarch64_core
├── abi_gki_aarch64_db845c
├── abi_gki_aarch64_exynos
├── abi_gki_aarch64_fips140
├── abi_gki_aarch64_galaxy
├── abi_gki_aarch64_generic
├── abi_gki_aarch64_hikey960
├── abi_gki_aarch64_rockchip
├── abi_gki_aarch64_type_visibility
├── abi_gki_aarch64_virtual_device
├── abi_gki_aarch64.xml
├── abi_gki_modules_exports
├── abi_gki_modules_protected
├── gki_aarch64_fips140_modules
├── gki_aarch64_modules
└── gki_system_dlkm_modules
```

## 10 インターフェイスを上流に提出する {#10-submit-interfaces-upstream}

新しいインターフェイスのパッチを生成し、レビューのためにRockchipRedmineを通じてそれを提出し、RockchipはGoogleにまとめて提出します。 r8168.ko で必要な例:

```diff
diff --git a/android/abi_gki_aarch64_rockchip b/android/abi_gki_aarch64_rockchip
index 85bd8bc134cf..3344cf064e06 100644
--- a/android/abi_gki_aarch64_rockchip
+++ b/android/abi_gki_aarch64_rockchip
@@ -2144,6 +2144,15 @@
mmc_pwrseq_register
mmc_pwrseq_unregister
+# required by r8168.ko
+ pci_set_mwi
+ pci_clear_mwi
+ proc_get_parent_data
+ skb_checksum_help
+ __skb_gso_segment
+ remove_proc_subtree
+ pci_choose_state
+
# required by reboot-mode.ko
devres_release
kernel_kobj
```

## 11 AOSP 起動と保護されたモジュールを更新 {#11-update-aosp-boot-and-protected-modules}

AOSP は boot.img と、それに対応する保護対象の KO を定期的に公開します。https://source.android.com/docs/core/architecture/kernel/gki-android14-6_1-release-builds を開き、対象の Android14-6.1 リリースから boot-6.1.img をダウンロードし、mkcombinedroot/prebuilts/boot-6.1.img にコピーします。Android14 以降は、boot.img と一致する保護対象モジュールも同時に入手してください。対応していないモジュールは正常にロードできません。カーネルのリンクから system_dlkm_staging_archive.tar.gz を取得し、flatten/lib/modules/ 内の KO を展開して kernel/prebuilts/6.1/arm64/ にコピーします。kernel/prebuilts/6.1/arm64/modules.load は更新しないでください。置き換えるとモジュールがロードできなくなる場合があります。展開・コピー時に上書きされる可能性があるため、作業後に確認してください。

![AOSP ブートリリースのダウンロード](/docs/rockchip-android14-gki/images/aosp-boot-en.webp)

AOSP ブートリリースのダウンロード - 元のソース図、PDF ページ 19 (EN).

![保護されたモジュールの一致](/docs/rockchip-android14-gki/images/aosp-modules-en.webp)

保護されたモジュールのマッチング - 元のソース図、PDFページ19(EN)。

## 12.1 スタンドアローン vendor_boot: コンパイル KO {#121-standalone-vendor_boot-compile-ko}

5段の流れはKO→KO→コピー→マッチングベースvendor_boot.img→mkgki4.sh→フラッシュで再パック→確認します。 Android14/kernel6.1 では、カーネルディレクトリ、エクスポートクラン、ビルドを入力します。

```sh
cd kernel-6.1
export PATH=../prebuilts/clang/host/linux-x86/clang-r487747c/bin:$PATH
make CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1 ARCH=arm64 gki_defconfig rockchip_gki.config && make CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1 ARCH=arm64 rk3562-rk817-tablet-v10.img -j32
```

## 12.2 コピーはKOを除去しました {#122-copy-stripped-ko}

```sh
llvm-objcopy --strip-debug drivers/xxx.ko ../mkcombinedroot/vendor_ramdisk/lib/modules/xxx.ko
```

## 12.3 ベースイメージをコピーする {#123-copy-the-base-image}

ベースvendor_boot.imgをmkcombinedrootにコピーし、スタンドアローンboot.imgはboot_sample.imgを使用します。 対象となるデバイスで現在 vendor_boot.img と一致しなければなりません。対応する GKI ファームウェアから入手してください。

## 12.4 再梱包 {#124-repack}

DTS は、ボード DTS の名前で、res/board/ で定義されているロード名を使用する必要があります。 ソースは、RK3562ビルドの例からRK3568に切り替えます。 それらを混合するのではなく、実際のマッチングボードを選択します。 出力はmkcombinedroot/new_vendor_boot.imgです。

```sh
cd ../mkcombinedroot/
./mkgki4.sh DTS=rk3568-evb1-ddr4-v10
```

## 12.5 フラッシュと検証 {#125-flash-and-verify}

フラッシュnew_vendor_boot.imgとブートが確認します。 GKIのファームウェアは一般にA/Bです、従ってvendor_boot_aおよびvendor_boot_b両方を更新して下さい。 繰り返し異常がすでに強制的なfastbootを再起動すると、ソースはフラグをクリアするためにmisc.imgをフラッシュする必要があります。 これらは、ステート変更操作です。マッチング画像とバックアップデータを使用できます。 文字通り下の Ubuntu の例には、上記の生成された単一ファイルパスと競合する new_vendor_boot.img/vendor_boot.img が含まれています。 ソースの欠陥として保存され、既定のパスではありません。 実際のファイルを使用する前に、そのファイルを確認します。 ベンダーKOは、起動後に押し込まれる/手動に取り付けることができます。 DTSは、kernel-6.1/resource.imgをさらに要求します。

```sh
sudo ./upgrade_tool di -vendor_boot_a mkcombinedroot/new_vendor_boot.img/vendor_boot.img
sudo ./upgrade_tool di -vendor_boot_b mkcombinedroot/new_vendor_boot.img/vendor_boot.img;
sudo ./upgrade_tool rd
```

{% endraw %}
