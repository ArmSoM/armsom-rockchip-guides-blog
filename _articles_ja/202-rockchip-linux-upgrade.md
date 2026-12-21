---
title: RockchipLinux updateEngineアップグレードガイド
description: RockchipLinux updateEngineアップグレードガイド — V1.2.0
excerpt: RockchipLinux updateEngineアップグレードガイド
translation_key: 202-rockchip-linux-upgrade
slug: 202-rockchip-linux-upgrade
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: system
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- 回復
- OTA
- updateEngine
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinux updateEngineアップグレードガイド

中国語と英語のRK-KF-YF-348 V1.2.0(2023-03-06)に基づいて、ベースラインとして中国語。 ソースプラットフォームテーブル: RK3308/Linux 4.4 と RV1126/RV1109/Linux 4.19. 全8章、パーティション/構造/パラメータテーブル、コードとフローチャートは保持されます。 このArmSoMリファレンスでは、実際のボード、SDK、パーティション、ブートチェーンの確認が必要です。 アップグレードやハードウェアテストは行いません。 フラッシュ、SDの作成およびwipe_userdataはデータを上書きまたは消去します:バックアップし、ターゲットを検証します。 電源損失回復とA/Bフォールバックのソースの説明は、任意のデバイスが損傷することができないことを保証していません。

## 1. . 概要とコード {#1-overview-and-codes}

### 1.1 概要 {#11-overview}

Rockchip Linux プラットフォームは 2 つの起動モードをサポートしています: リカバリモードと Linux A/B モード:

1. 回復モード: 改善のための装置に別の仕切り(recovery.img)があります。

2. Linux A/B モード: 切り替え可能なデバイスに 2 つのファームウェアがあります。 ユーザーは、その利点と欠点の両方でモードの要件に応じて1つを選ぶことができます。

### 1.2 コード {#12-codes}

Rockchip Linuxプラットフォームは、2つのアップグレードモードをサポートしています。

| アップグレードモード | コードのパス | 回復モード | Linux A/Bモード | 説明 |
| --- | --- | --- | --- | --- |
| updateEngine | 外部/回復/update_engine 外部/回復 | サポート | サポート | RV1126/RV1109 のデフォルト使用 |
| rkupdateの使い方 | 外部/ rkupdate | サポート | 非サポート | その他、本書は紹介しません |

## 2. . 回復モード {#2-recovery-mode}

### 2.1 概要 {#21-overview}

デバイスにリカバリパーティションがあります。これは、カーネル+リソース+ラムディスクで構成されており、主に回復モードのマシン上のアップグレード操作に使用されます。 U-bootは、起動するシステムが誤ったパーティションに保存されているフィールドに基づいて、通常のシステムまたは回復システムであるかを決定します(詳細は、誤ったパーティションセクションを参照してください)。 システム独立性のため、リカバリモードはアップグレードプロセスが中断された場合でも、アップグレードの完全性を保証することができます。 電源が異常に下がっていると、アップグレードは引き続き続行できます。 利点:

1. アップグレードの完全性を保証することができます。 欠点:

1. システムでアップグレードするためにのみ使用される1つのパーティションがあります。

2. アップグレードプロセス中にシステムを回復モードに再起動し、通常のシステムに直接アップグレードしないでください。 仕切りの指示:

| 部分名 | お名前(ふりがな) | 説明 |
| --- | --- | --- |
| ロード | MiniLoaderAll.bin | 第一レベル積込み機 |
| u-boot の | uboot.img | 第二レベルの積込み機 |
| 信頼 | trust.img | OP-TEE、ATF(Some Platform)などのセキュアな環境は、信頼とubootを融合します。 |
| その他 | misc.img | ブート変数 仕切り |
| 回復 | recovery.img | ルートファイルシステム(Kernel+dtb+ramdisk) |
| ブート | boot.img | カーネル+dtb |
| ルーツフス | rootfs.img | ルートファイルシステム、読み取りのみ |
| OEM | oem.img | 製造業者のために使用される、読み、書きして下さい |
| ユーザデータ | userdata.img | ユーザに使用して、読み書き |

### 2.2 設定とコンパイル {#22-configure-and-compile}

buildroot: リカバリ設定ファイルは次の通り選択されます。(メニュー設定を行なって下さい):

```text
BR2_PACKAGE_RECOVERY=y  #turn on upgrade related functions
BR2_PACKAGE_RECOVERY_USE_UPDATEENGINE=y #use the new upgrade program, if not
configured, the original upgrade process will be used by default.
BR2_PACKAGE_RECOVERY_RECOVERYBIN=y  #turn on recovery bin file
BR2_PACKAGE_RECOVERY_UPDATEENGINEBIN=y #compile the new upgrade program
BR2_PACKAGE_RECOVERY_NO_UI=y # disable UI
```

buildroot: rootfs の設定ファイルは次の通り選択されます(メニュー設定を行なって下さい):

```text
BR2_PACKAGE_RECOVERY=y #turn on upgrade related functions
BR2_PACKAGE_RECOVERY_USE_UPDATEENGINE=y #use the new upgrade program
BR2_PACKAGE_RECOVERY_UPDATEENGINEBIN=y  #compile the new upgrade program
BR2_PACKAGE_RECOVERY_NO_UI=y # disable UI
```

ディスプレイが現在RK3308だけとなく、他のチップセットの回復が表示を必要としないならば、ちょうどファイル「ビルドルート/パッケージ/ロックチップ/回復/回復」の次の項目を構成します:

```text
TARGET_MAKE_ENV += RecoveryNoUi=true
```

SDK は、上記の設定をデフォルトで有効化します。そのため、ユーザーは再度設定する必要はありません。 ソースコードは「外部/recovery/」ディレクトリにあります。変更が必要な場合は、次のようにコンパイルします。

```text
# Step1: run the following command:
source envsetup.sh
# Step2: choose the rootfs configuration of a platform,and then run the following
command:
make recovery-dirclean
source envsetup.sh
# Step3: choose the recovery configuration of a platform, and then run the
following command:
make recovery-dirclean
./build.sh
# Step4: flashing the firmware again.
```

SDKバージョンが比較的新しい場合、以下のようにコンパイルを試みることができます。

```text
./build.sh external/recovery
./build.sh
# flashing the firmware again.
```

### 2.3 OTAアップグレード {#23-ota-upgrade}

アップグレードはネットワークのアップグレードとローカルのアップグレードをサポートしており、アップグレードするパーティションを指定できます。 通常のシステムで次のコマンドを実行します。 ネットワークのアップグレード:

```text
# updateEngine --misc=update --image_url=firmware address --partition=0x3FFC00 --
version_url=version file address --savepath=/userdata/update.img --reboot
updateEngine --image_url=http://172.16.21.110:8080/recovery/update.img \
    --misc=update --savepath=/userdata/update.img --reboot &
```

ローカルアップグレード:

```text
updateEngine --image_url=/userdata/update.img --misc=update \
    --savepath=/userdata/update.img --reboot &
```

プロセス導入:

1. ファームウェアのバージョン比較(---version_url)

2. ファームウェア(---image_url)をダウンロードして、ローカルに保存します(---savepath)

3. アップグレード回復パーティション

4. 再起動(---reboot)

5. 回復モードを、改善して下さい仕切りを(-仕切り)入れて下さい

6. 正常にシステムにアップグレードし、再起動します。 任意変数:

1. --version_url: リモートアドレスまたはローカルアドレス。 このパラメータが設定されていない場合、バージョン比較は行いません。

2. --savepath: ファームウェアはパスを保存します。デフォルトでは "/tmp/update.img" です。 "/userdata/update.img" に設定することをお勧めします。

3. --partition: パーティションをアップグレードするように設定します。 0x3FFC00 にセットするのがおすすめです。 パラメータと loader パーティションをアップグレードするサポートは行いません。 パラメーターの章を参照してください。 詳細は紹介します。

4. --reboot:回復仕切りを改良した後、回復モードに再起動して下さい。

### 2.4 ログチェック {#24-log-checking}

1. シリアルポートでログをチェックする "buildroot/output/rockchip_***/target" ディレクトリに:

```text
touch .rkdebug
```

シリアルポートで、アップグレードされたログを回復モードで印刷するために、この隠しファイルを作成します。

2. 「userdata/recovery/Log」ファイルから確認: アップグレード後、デバイス内の「userdata/recovery」ディレクトリにあるログファイルを確認してください。

```text
cat userdata/recovery/Log
```

## 3. . 差分アップグレード {#3-differential-upgrade}

Linux SDK の下のツール/linux/Linux_Diff_Firmware/は、以下のように機能する差分パッケージを作るために使用できます。サポート uboot/trust/kernel パーティションは、スカッシュフットのパーティションと機能は準備が整えていません。例えば、読み書きパーティションなどです。 EXT2/3/4 は、MTD レイヤーのパーティションベースをファイルシステムに格納します。 UBI のファイルシステム 暗号化されたパーティション A/B モード OTA

### 3.1 依存関係と建物 {#31-dependencies-and-building}

差動パッケージの生産は、以下の通り、部分をドレスします。

```text
.
├── buildroot
│   └── 0001-package-recovery-add-bzip2-dependency.
│   └── 0002-bsdiff-use-mmap-to-save-memory-when-apply-patch.patch
├── external
│   └── recovery
│       └── 0001-update_engine-add-differ-ota-funcion.patch
│       └── 0002-update_engine-recover-from-unexpected-reboot-when-do.patch
└── tools
    └── 0001-ota-add-diff-firmware-script.patch
```

上記3つのプロジェクトが含まれていることを確認してください。 いない場合は、RKからsdkまたはパッチをリクエストすることができます。 PC側が従うツールには、bsdiff、md5sumが含まれます。 BSdiffは、次のコマンドでインストールできます。

```text
sudo apt install bsdiff
```

### 3.2 仕切りのサイズの条件 {#32-partition-size-requirements}

ボードエンドのddrとパーティションサイズのための要件、差動パッケージのサイズに関係なくDDRサイズのための要件はありません。 無料のパーティションのサイズは、例えばupdate_diff.imgとrootfs.imgファイルサイズの合計よりも小さくてはならない、例えば、update_diff.imgは/userdata/ディレクトリに保存されていると述べ、少なくとも、/userdatadata/ディレクトリに新しいrootfs.img画像を保存できるようにする必要があります

### 3.3 差分パッケージの構築 {#33-build-differential-package}

新しく、古いOTA画像とパッケージを区別し、パッケージ化することで、差分パッケージを作成します。

![RockchipLinux updateEngineアップグレードガイド — diff](/docs/rockchip-linux-upgrade/assets/en-differential-flow.webp)

差分の流れ: 古いと新しいupdate.imgを解凍し、計算uboot/trust/boot/rootfsの違いは、diff_imgに区別されていない新しい画像からパーティションとともにそれらの違いをパッケージ化します。

注意 新しい update.img は、古いファームウェアのためにアップグレードされるパーティションのみが含まれているので、すべてのパーティションを含む update.img を使用することをお勧めします。アップグレードされるパーティションは少なくとも含まれています。 古いファームウェアは、対象マシンのファームウェアと同じでなければなりません。

```text
cd tools/linux/Linux_Diff_Firmware/
./mk-diff-ota.sh update_old.img update_new.img update_diff.img
```

対象ボードに新しいupdate.imgをアップグレードするために交換できるupdate_diff.imgを生成します。 注意は、updateEngineをターゲットボードに使用してアップグレードを行うには、rkupdateはまだ異なるパッケージをサポートしていません。

## 4. . Linux A/Bモード {#4-linux-ab-mode}

### 4.1 概要 {#41-overview}

Linux A/B モードでフラッシュに保存されている 2 つの別々のシステムファームウェアを用意する必要があります。 スロットの1つから起動できます。 現在のスロットが起動できなかった場合、別のスロットから起動でき、システムアップグレードモードを入力せずに、システムが正常な状態に直接アップグレードできるため、アップグレードされたシステムを入力するようにシステムを再起動します。 次の利点は、2つのブートスロットによるLinux A/Bモードに含まれています。

1. マシンは、アップグレードモードに再起動することなく、現在のシステムに直接アップグレードできます。

2. 故障アップグレードのために機械がクラッシュするのを防ぐ。 アップグレードが失敗すると、マシンは現在のバージョンに戻すことができます。

3. 誤動作により、現在のシステムが破壊された場合、システムは自動的に別のスロットに切り替えます。 欠点:

1. Linux A/B モードには 2 つのスロットがあります。そのため、フラッシュ上でシステムファームウェアの使用量が増加します。 パーティション: 既にミニローダー、信頼、およびデバイス上のubootの複数のバックアップがあるので、これらのパーティションは、現在デュアルパーティションをサポートしていません。ブートとシステムのみがデュアルパーティションです。 パーティションテーブルは以下です。

| 参加条件 | コンテンツ | 説明 |
| --- | --- | --- |
| ロード | Miniloader.bin | 第一次レベルの積込み機は、装置に4バックアップあります |
| uboot_a | uboot.img | 2番目のレベルの loader は、デバイスに 2 つのバックアップがあり、「u- boot/make.sh」を変更することで、バックアップ番号を変更できます。 |
| uboot_b | uboot.img | uboot_aのバックアップ |
| 信頼 | trust.img | 安全に関連するデバイスには2つのバックアップがあり、"u- boot/make.sh"を変更することでバックアップ番号を変更できます(一部のプラットフォームは信頼とubootをマージします) |
| その他 | misc.img | ブート変数 仕切り |
| boot_a | boot.img | カーネル+dtb、system_aを起動 |
| boot_b | boot.img | カーネル+dtb、system_bを起動 |
| system_a | rootfs.img | ルートファイルシステム |
| system_b | rootfs.img | ルートファイルシステム |
| OEM | oem.img | 製造業者 プレハブ、読み、書き、バックアップ無し |
| ユーザデータ | userdata.img | データの読みやすく、書き込み可能で、バックアップなし |

### 4.2 ブートプロセス {#42-boot-process}

#### 4.2.1 データ形式とストレージ {#421-data-format-and-storage}

ストレージ位置は、誤ったパーティションから2Kオフセットで、AvbABSlotDataとAvbABDataのデータ構造はAvbABSlotData: slot_aとslot_bを格納する

| 日 名 | 利用条件 |
| --- | --- |
| 署名されていない文字優先 | パーティションの優先度は 0～15 です。0 は自動選択の対象外、15 は最優先です。 |
| 署名されていない文字 tries_remaining | 開始しようとする試みの数が7で、最も高いのは7です。変更することができます |
| 署名されていない文字 successful_boot | 0: 起動可能,1: 起動可能 |
| 署名されていない文字 is_update:1 | 0: アップグレードが失敗しました。 1: 正常にアップグレードし、最後の 7 ビットは予約済みデータです。 |

AvbABData: slot_a および slot_b のブート情報

| 日 名 | 利用条件 |
| --- | --- |
| 符号なしの文字マジック[AVB_AB_MAGIC_LEN] | 構造のヘッダー情報:\0AB0 |
| 署名されていない文字 version_major | バージョン情報 |
| 署名されていない文字 version_minor | バージョン情報 |
| 未署名の文字1[2] | データの保存 |
| AvbABSlotData スロット[2] | パーティションブート情報 |
| 署名されていない文字 last_boot | 最後の時間に首尾よく起動された仕切り: 0->slot_a、1->slot_b |
| 未署名の文字を予約2[11] | データの保存 |
| 符号なし char crc32 | rcデータ検証 |

#### 4.2.2 2つのブート モード {#422-two-boot-modes}

上位ブートコントロールプログラムの設定方法によると、successful_bootとリセットリトライの2つのブートモードがあります。 2つのモードの違いは次のとおりです。

| モード | メリット | 欠点 | パラメータは、起動時に設定する必要があります(ブート) | アップグレード時にパラメータを設定する必要があります(ブート、Bアップグレード) |
| --- | --- | --- | --- | --- |
| 成功のブート | システムの起動が正常に行われる限り、古いバージョンのファームウェアに戻りません。 | デバイスが長時間動作した後、メモリが異常に保存されている場合は、システムは常に再起動します。 | tries_remaining=0 successful_boot=1 last_boot=0 | A:優先=14 B:優先=15 |
| リセットのリトライ | 常にリトライ機構を維持することで、ストレージの問題の修正が可能 | 1. マシンは、制御されないかもしれない古いバージョンに戻ります。 2. 再試行が何度も繰り返してユーザの操作を誤って、現在のパーティションが起動可能であることを誤認します。 | tries_remaining=7 last_boot=0 | A:優先=14 B:優先=15 |

#### 4.2.3 ブートプロセスフローチャート {#423-boot-process-flow-chart}

![RockchipLinux updateEngineアップグレードガイド — en 14](/docs/rockchip-linux-upgrade/assets/en-p014-figure-01.webp)

### 4.3 コンパイル構成 {#43-compilation-configuration}

#### 4.3.1 uboot {#431-uboot}

以下のように設定して defconfig に追加し、 rk3308 64bit を 取ります。例えば "u-boot/configs/rk3308_defconfig" です。

```text
CONFIG_AVB_LIBAVB=y
CONFIG_AVB_LIBAVB_AB=y
CONFIG_AVB_LIBAVB_ATX=y
CONFIG_AVB_LIBAVB_USER=y
CONFIG_RK_AVB_LIBAVB_USER=y
CONFIG_ANDROID_AB=y
```

#### 4.3.2 ビルドルート {#432-buildroot}

```text
BR2_PACKAGE_RECOVERY=y  #enable recovery function
BR2_PACKAGE_RECOVERY_BOOTCONTROL=y  #enable the boot control script
BR2_PACKAGE_RECOVERY_RETRY=y
#The boot mode is retry mode. it is successful_boot mode by default when not
configured.
BR2_PACKAGE_RECOVERY_USE_UPDATEENGINE=y  #Use the new upgrade program
BR2_PACKAGE_RECOVERY_UPDATEENGINEBIN=y
BR2_PACKAGE_RECOVERY_NO_UI=y # disable UI
#compile the new upgrade program
```

注意: 設定を終了すると、以下のように再コンパイルする必要があります。

```text
make recovery-dirclean
make recovery
./build.sh
```

SDKバージョンが比較的新しい場合、以下のようにコンパイルを試みることができます。

```text
./build.sh external/recovery
./build.sh
# flashing the firmware again.
```

#### 4.3.3 仕切りテーブル {#433-partition-table}

対応するBoardConfig.mkのパラメータパーティションテーブルを以下のように設定します。

```text
#choose device/rockchip/rk3308/parameter-ab-64bit.txt file
# parameter for GPT table
export RK_PARAMETER=parameter-ab-64bit.txt
```

64bit: /device/rockchip/rk3308/parameter-ab-64bit.txt 32bit を参照してください。 /device/rockchip/rk3308/parameter-ab-32bit.txt

#### 4.3.4 ファームウェア出力 {#434-firmware-output}

対応するボード構成(BoardConfig***-ab.mkなど)を選択します。 ABシステムモードをアップグレードするためにSDカード起動ディスクを使用する場合は、次の方法があります。

```text
# enable build update_sdcard.img
export RK_UPDATE_SDCARD_ENABLE_FOR_AB=true
```

上記設定をクリアした後に次のコマンドを実行します。

```text
./build.sh
```

次のファームウェアが生成されます。

```text
tree rockdev/
rockdev/
├── boot.img
├── MiniLoaderAll.bin
├── misc.img
├── oem.img
├── parameter.txt
├── rootfs.img
├── uboot.img
├── update_ab.img
├── update_sdcard.img
├── update_ota.img
└── userdata.img
```

ファームウェアのアップグレードは、ロックデフとインテージディレクトリーでは、OTAアップグレード用のupdate_ota.imgがあります。 映像パッケージにはboot.imgとrootfs.imgが含まれています。 実際の原因に応じて、ツール/linux/Linux_Pack_Firmware/rockdev/rv1126_rv1109-package-file-2-otaファイルが変更できます。 以下に示すように:

```text
# NAME        Relative path
#
#HWDEF        HWDEF
package-file  package-file
bootloader    Image/MiniLoaderAll.bin
parameter     Image/parameter.txt
uboot_a       Image/uboot.img
boot_a        Image/boot.img
system_a      Image/rootfs.img
oem           Image/oem.img
```

ファームウェアの書き込み update_ab.img は、フラッシュに用いられるロックデフと IMAGE ディレクトリの両方で生成されます。 必要に応じてファイルツール/linux/Linux_Pack_Firmware/rockdev/rv1126_rv1109-package-file-2-abファイルを変更します。 以下に示すように:

```text
# NAME          Relative path
#
#HWDEF          HWDEF
package-file    package-file
bootloader      Image/MiniLoaderAll.bin
parameter       Image/parameter.txt
misc            Image/misc.img
uboot_a         Image/uboot.img
uboot_b         Image/uboot.img
boot_a          Image/boot.img
boot_b          Image/boot.img
system_a        Image/rootfs.img
system_b        Image/rootfs.img
oem             Image/oem.img
```

### 4.4 OTAアップグレード {#44-ota-upgrade}

オンラインアップグレード:

```text
# updateEngine --update --image_url=firmware address --partition=0x3FFC00 --
version_url=version file address --savepath=save the firmware address --reboot
updateEngine --image_url=http://172.16.21.110:8080/linuxab/update_ota.img --
update --reboot
```

ローカルでアップグレード:

```text
# updateEngine --update --image_url=firmware address(update_ab.img or
update_ota.img) --partition=0x3FFC00 --version_url=version file address --
savepath=save the firmware address --reboot
updateEngine --image_url=/userdata/update_ota.img --update --reboot
```

プロセス導入:

1. ファームウェアバージョンの比較

2. ファームウェア(--image_url)をダウンロードして、ローカルに保存します(---savepath)

3. 指定したパーティション(---partition)をアップグレードします。

4. アップグレードパーティションをパーティションに設定してアップグレードする

5. 再起動

6. アップグレードされたパーティションのオプションパラメータを起動してください。

1. --partition: パーティションをアップグレードするように設定します。 Linux A/B モードでは、uboot_a/uboot_b boot_a/boot_b と system_a/system_b だけアップグレードすることをお勧めします。0xFC00 に設定します。 パラメータと loader パーティションをアップグレードするサポートは行いません。 詳細はパラメータの指示を参照してください。

2. --version: このパラメータが設定されていない場合は、バージョン比較はありません。

3. --savepath:ファームウェアはパスを保存します。 デフォルトでは "/tmp/update.img" です。デフォルト値を使用することをお勧めします。

4. --reboot: アップグレード後に再起動します

### 4.5 パーティションブート設定 {#45-partition-boot-settings}

#### 4.5.1 起動可能な設定 {#451-bootable-settings}

起動可能な状態を、誤った状態で設定し、システムが正常に起動した後に実行します。 下記スクリプトをご覧ください。

```text
$external/recovery/update_engine$ cat S99_bootcontrol
case "$1" in
start)
/usr/bin/updateEngine --misc=now
```

```text
;;
stop)
printf "stop finished\n"
;;
*)
echo "Usage: $0 {start|stop}"
exit 1
;;
esac
exit 0
```

#### 4.5.2 アップグレードのパーティション設定 {#452-upgrade-partition-settings}

```text
updateEngine --misc=other --reboot
```

プロセス導入:

1. 別のパーティションを起動するために、誤差から4Kオフセットを位置にコマンドを書く

2. 任意変数を再起動して下さい:

1. --reboot は、マシンがすぐに再起動し、次のリブートまで、デフォルトで効果を取らない。 注: OTA アップグレードが完了すると、updateEngine プログラムが自動的に設定されます。設定を繰り返す必要はありません。

## 5. .. SDカードアップグレードディスクを作成する {#5-create-a-sd-card-upgrade-disk}

アップグレードディスクを作成すると、SDDiskToolカード作成ツールによって作成されるSDカードをマシンにアップグレードするための設定が示されます。このセクションでは、アップグレードディスクの作成方法とアップグレードの問題について詳しく紹介します。 アップグレードディスクを作成する 下の図のように、プロジェクトディレクトリの「tools\windows\SDDiskTool」でツールを使用して、アップグレードディスクを作成します。

![RockchipLinux updateEngineアップグレードガイド — en 20](/docs/rockchip-linux-upgrade/assets/en-p020-figure-01.webp)

パッケージしたupdate.imgファイルを選択します。 その後、「作成」ボタンをクリックします。 作成が成功すると、プロンプトが表示されます。 この時点で、SDカードのルートディレクトリに2つのファイルがあり、アップグレードされたファームウェアupdate.imgはsdupdate.imgという名前になります。 準備完了後、SDカードをデバイスに差し込み、電源を入れます。

### 5.1 回復システム モードのSDカード ブート ディスクを作るための指示 {#51-instructions-for-making-sd-card-boot-disk-in-recovery-system-mode}

回復システムモードでSDカードのブート ディスクを作るためには、SDDiskToolを使用してsdupdate.imgに直接update.imgを作るだけです。

### 5.2 ABシステムモードでSDカードブートディスクを作成するための手順 {#52-instructions-for-making-sd-card-boot-disk-in-ab-system-mode}

SDK が AB システム モードをコンパイルすると、./build.sh updateimg コマンドは、次の 3 update.img をパッケージ化します。update_ab.img: 完全な AB システム パーティションが付属しており、完全な燃焼 update_ota.img に使用できます。A スロット パーティション システムまたは B スロット パーティション システム update_sdcard.img: AB システム モードの SD カード ブート ディスクを作成するためにのみ使用できます。

ABシステムモードでSDカードブートディスクを作成するときは、SDDiskToolを使用してupdate_sdcard.imgをロードします。 SDカードのブートディスクを作成した後、update_ab.imgまたはupdate_ota.imgをSDカードのブートディスクにコピーします。

```text
rksdfw.tag
sd_boot_config.config
sdupdate.img
update_ab.img  # first priority
update_ota.img # second priority
```

## 6. .. 工場出荷時の設定を復元 {#6-restore-the-factory-settings}

読み書きできる設定ファイルは、userdata パーティションに保存されます。 工場ファームウェアは、デフォルトで設定パラメータを設定します。 期間を経過した後、設定ファイルが生成または変更されます。 時には、ユーザーはデータを消去する必要があります。この時点で、工場の構成を復元する必要があります。 SDK の実装: 機能キー "RECOVERY + VOLUMEUP" を使用して、工場構成を復元します。これらのディレクトリのコードを参照してください。 buildroot/board/rockchip/rk3308/fs-overlay/etc/input-event-daemon.conf ボード/ロックチップ/ rk3308/fs-overlay/usr/sbin/factory_reset_cfg

```text
updateEngine --misc=wipe_userdata --reboot
```

プロセス導入:

1. フォーマットコマンドを、誤ったパーティションから4kオフセットする位置へ書き込みます

2. 再起動(---reboot)

3. S21mountall.sh は、誤ったコマンドのフォーマットを識別するために使われます。

4. userdata の任意変数をフォーマットして下さい:

1. --reboot: このパラメータが設定されていない場合は、マシンの次の再起動後に工場出荷時の設定が復元されます。

## 7. . アップグレードプログラムの詳細 {#7-details-of-the-upgrade-program}

### 7.1 変数 {#71-parameters}

updateEngineは主に改善の仕切りを含み、Misc構成機能を書きます、命令変数は次のとおりです:

```text
*** update_engine: Version V1.1.0 ***.
--misc=now             Linux A/B mode: Setting the current partition to bootable.
--misc=other           Linux A/B mode: Setting another partition to bootable.
--misc=update          Recovery mode: Setting the partition to be upgraded.
--misc=wipe_userdata   Format data partition.
--update               Upgrade mode.
--partition=0x3FFC00   Set the partition to be upgraded.(NOTICE: OTA not support
upgrade loader and parameter)
                       0x3FFC00: 0011 1111 1111 1100 0000 0000.
                                 uboot trust boot recovery rootfs oem
                                 uboot_a uboot_b boot_a boot_b system_a system_b.
                       000000000000000000000000: reserved
                       100000000000000000000000: Upgrade loader
                       010000000000000000000000: Upgrade parameter
                       001000000000000000000000: Upgrade uboot
                       000100000000000000000000: Upgrade trust
                       000010000000000000000000: Upgrade boot
                       000001000000000000000000: Upgrade recovery
                       000000100000000000000000: Upgrade rootfs
                       000000010000000000000000: Upgrade oem
                       000000001000000000000000: Upgrade uboot_a
                       000000000100000000000000: Upgrade uboot_b
                       000000000010000000000000: Upgrade boot_a
                       000000000001000000000000: Upgrade boot_b
                       000000000000100000000000: Upgrade system_a
                       000000000000010000000000: Upgrade system_b
                       000000000000001000000000: Upgrade misc
                       000000000000000100000000: Upgrade userdata
--reboot               Restart the machine at the end of the program.
--version_url=url      The path to the file of version.
--image_url=url        Path to upgrade firmware.
--savepath=url         save the update.img to url.
```

--misc now: Linux A/B モードの起動可能なパーティションとして現在のパーティションを設定するために使用しました。 "external/recovery/update_engine/S99bootcontrol" スクリプトは、起動の最後にこのコマンドを実行します。 起動可能なパーティションとして現在のパーティションを設定し、有効にする必要があります。

```text
BR2_PACKAGE_RECOVERY_BOOTCONTROL=y
```

他: 改善された仕切りとして別の仕切りを、Linux A/B モードの再起動の後で別の仕切りからブートを試みるのに使用されて。

注:updateEngineがアップグレードに使用されている場合は、アップグレードが完了した後に自動的に設定されます。設定を繰り返す必要はありません。更新:通常のシステムでリカバリパーティションをアップグレードし、Recoveryモードで回復システム内の残りのパーティションをアップグレードするために使用されます。 表示:デバッグするために使用され、誤ったパーティションのデータ構造を表示します。 --update sdboot:sdbootのアップグレードプロセスを実行します。つまり、パーティションコンセプトなしでフラッシュを直接動作させます。 パラメータなし:主にLinux A / Bモードで使用し、現在のモードで直接アップグレードします。 --partition=0x0000 パーティションをアップグレードするように設定し、デフォルト値は0x3FFC00で、uboot、trust、bootをアップグレードします。 回復、rootfs、oem、uboot_a、uboot_b、boot_a、boot_b、system_a、system_bの仕切り。 16bit以上は既に使用しており、8ビット未満のビットは拡張できる予約ビットです。 1: アップグレード、0:アップグレードされていない

| ビット | 参加条件 |
| --- | --- |
| 23 | ロード |
| 22 | パラメータ |
| 21 | ユーブート |
| 20 | 信頼 |
| 19 | ブート |
| 18 | 回復 |
| 17 | ルーツフス |
| 16 | OEM |
| 15 | uboot_a |
| 14 | uboot_b |
| 13 | boot_a |
| 12 | boot_b |
| 11 | system_a |
| 10 | system_b |
| 9 | その他 |
| 8 | ユーザデータ |
| 7~0 | 予約済み |

--reboot updateEngineが正常に動作した後、マシンは再起動します。 -vsersion_url 設定されている場合は、アップグレード前に "/etc/version" ファイルに RK_VERSION= バージョン値と比較して表示されます。 ローカルパス:ファームウェアからバージョン番号を読みます。 リモートパス: リモートからバージョンファイルをダウンロードし、リモートバージョンのファイル形式は "/etc/version" と一致しなければなりません。 --image_url アップグレードファームウェアのパスを設定します。これはリモートまたはローカルパスです。 --savepath ファームウェアが保存されるパスを設定します。 設定されていないとアップグレードされたファームウェアパスがリモートアドレスの場合、デフォルト値は /tmp/update.img です。

### 7.2 アップグレードはパーティションをカスタマイズします {#72-upgrade-customize-partition}

```text
typedef struct {
char name[32];      //firmware name
bool need_update;   //need to upgrade
bool is_ab;         //whether it is A/B dual patition
long long size;     //firmware size
long long offset;   //Offset position in update.img
long long flash_offset; //Offset position in flash
char dest_path[100];    //Target path
update_func cmd;        //Upgrade function
}UPDATE_CMD, *PUPDATE_CMD;
```

カスタマイズパーティション「工場」をアップグレードするには、以下の行を追加します。--partition は、対応するビット値を1に設定する必要があります。

```text
{"factory", false, false, 0, 0, 0, "", flash_normal},
```

external/recovery/update_engine/update.cpp

```text
UPDATE_CMD update_cmd[] = {
           {"bootloader" , false , false , 0 , 0 , 0 , "" , flash_bootloader} ,
           {"parameter"  , false , false , 0 , 0 , 0 , "" , flash_parameter}  ,
           {"uboot"      , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"trust"      , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"boot"       , false , true  , 0 , 0 , 0 , "" , flash_normal}     ,
           {"recovery"   , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"rootfs"     , false , true  , 0 , 0 , 0 , "" , flash_normal}     ,
           {"oem"        , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"uboot_a"    , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"uboot_b"    , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"boot_a"     , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"boot_b"     , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"system_a"   , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"system_b"   , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"misc"       , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
           {"userdata"   , false , false , 0 , 0 , 0 , "" , flash_normal}     ,
```

中国のソースから復元されたクローズライン:

```text
};
```

## 8. . エクステンション {#8-appendix}

### 8.1 ファームウェアのパッケージの用具 {#81-firmware-package-tools}

#### 8.1.1 Windowsのパッケージツール {#811-windows-package-tool}

Windows パッケージ ツールは、ツール\windows\AndroidTool\rockdev ディレクトリにあります。 パッケージにアップグレードされるイメージを追加するには、まずパッケージファイルを修正します。 ここのパスは相対パスであることに注意してください。

mkupdate.bat バッチプログラムは、root ディレクトリのロックデフディレクトリに "tools\windows\AndroidTool\rockdev\Image" をリンクします。 そのため、対応するイメージがロックデックの下に存在していることを確認してください。 その後、rootディレクトリの下のロックデフで対応する画像をupdate.imgにパッケージ化し、ルートディレクトリの下にロックデフに保存されるmkupdate.batを実行します。

#### 8.1.2 Linuxパッケージツール {#812-linux-package-tool}

Linux パッケージ ツールは "tools/linux/" で利用できます。 Linux_Pack_Firmware /rockdev"ディレクトリ。 パッケージにアップグレードされるイメージを追加するには、まずパッケージファイルを修正します。 ここのパスは相対パスであることに注意してください。 ツール/Linux/ Linux_Pack_Firmware /rockdev/Image は root ディレクトリの下のロックデフにリンクします。 そのため、ロックデベロッパーのイメージが残っていることを確認してください。 それから実行して下さい mkupdate.sh ルートディレクトリの下のロックデフで対応するイメージをパッケージ化します。 update.img ルートディレクトリの下にロックデフに保存します。

### 8.2 ミスクパーティション {#82-misc-partition}

Miscパーティションはファイルシステムなしでパーティションです。 起動設定パラメータをいくつか保存するために使われます。 現行の構造は、次の通りです。 詳細は「external/recovery/bootloader.h」と「external/recovery/update_engine/rkbootloader.cpp」をご覧ください。

| オフセットアドレス | 利用条件 |
| --- | --- |
| 2k | Linux A/B パーティション ブート情報 |
| 4k | フォーマットコマンド |
| 16k | 回復システムと正常なシステム間の通信 |

## ソースの調整と実装境界 {#source-reconciliation-and-implementation-boundaries}

- ソースは V1.2.0: 中国語 21 ページ, 英語 25. 中国語の章5は5.1の作成、5.2回復および5.3 A / Bを持っています。 英語は導入で作成を置き、5.1 / 5.2を使用しています。 コンテンツの保存は、すべて完了です。 英語では、EXT3とUBIを除外します。中国語はext2/ext4とMTD NANDを言います。 差分 A/B、暗号化されたおよび書き込み可能な仕切りは支えません。 中国語は、完全なダウンロード画像ではなく、新しいOTAイメージを必要とします, 英語よりも強いルール “のみ含まれている” アップグレードされたパーティション; 中国ベースラインに従ってください.
- ベクトル差動フローチャートは、独立したテキストラベルに置き換えられていない元のページ(CN 8, EN 9)からエクスポートされました。 英語 A/B の図は、successful_boot=1、tries_remaining=0、last_boot=1 と slot_b を成功させるユニークなアノテートです。 初期値 優先度 = 15、B = 14、successful_boot = 0、tries_remaining = 7。 失敗したCRCは、誤りを初期化します。 優先順位と成功/リトリー状態はスロットを選択します。排気セットはゼロに優先順位を置き、両方の優先順位がゼロである場合は、図はlast_bootを使用します。
- ubootはデュアルパーティションではなく、テーブルとパッケージの例にはuboot_a / uboot_bが含まれています。 プラットフォームをチェックします。 英語では、OEMがバックアップがないと明示的に言う。単一のoemもuserdataもA/B冗長である。 OTAのprose名は boot/rootfs のみですが、パッケージ例には、uboot/oem:package-file が実際の内容を決定します。
- --version と misspelled --vsersion_url は、ヘルプの --version_url と競合します。 S99bootcontrol/S99_bootcontrol も異なります。 英語の回復/回復は中国が提供する.mk延長を欠きます。 コードブロックはコメントとPDFのラッピングを保存します。 --update とシェルの行を分割して実行前にチェックする必要があります。 外部の HTTP アドレスはアクセスできないソース例です。
- 誤差オフセット:2K A/Bデータ、4Kフォーマットコマンド、16Kリカバリ/ノーマ通信。 セクション 4.5.2 スロット切換えのための無記法の要求 4K。 この矛盾に基づいて、未加工オフセットを記述しないでください。 rkbootloader.cpp を検査します。 ソースコード型 unsigned char crc32 は、CRC32 の疑似性で、実際の定義を検証します。 successful_boot=0 は絶対に起動できません。フローチャートは、tries_remaining を使用して試みることを可能にします。 再試行の不利な不利益を誤ってリセットすると、再試行の排気は起動可能としてスロットを識別し、実行に対する動作を確認します。
- このページは、英語のUPDATE_CMD update_cmd[]を閉じています。 元の抜粋は保持され、中国は別に供給しました。 カスタムファクトリービットは、実際の配列の順序とマスクマッピングにマッチしなければなりません。 最低8ビットの予約 0x3FFC00 は、A/B でドキュメント化したデフォルトグループです。0xFC00 は A/B に推奨されます。 助けはローダー/パラメータビットをリストしますが、偽りなくこれらのパーティションのOTA更新を除外します。
- どちらのソースも、0001-package-recovery-add-bzip2-dependencyで最初のパッチツリー名をトランク付けします。SDKを調べます。 デフォルトヘッドレス構成とRK3308のみが、ヘッドレスミックスの歴史的デフォルトであると主張。 BR2_PACKAGE_RECOVERY_NO_UIを検査します。 実際のログファイル名のケースを確認します。

{% endraw %}
