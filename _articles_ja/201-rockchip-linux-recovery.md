---
title: RockchipLinuxの回復アップグレード開発者ガイド
description: RockchipLinuxの回復アップグレード開発者ガイド — V1.2.1
excerpt: RockchipLinuxの回復アップグレード開発者ガイド
translation_key: 201-rockchip-linux-recovery
slug: 201-rockchip-linux-recovery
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
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinuxの回復アップグレード開発者ガイド

中国および英語 RK-KF-YF-353 V1.2.1 に基づく (2021-07-30)、技術的なベースラインとして中国語。 ソースターゲットRK3308、RK3226、RK3399、RK3288、RK3326、PX30および関連するLinux 4.4プラットフォーム。 このArmSoMリファレンスでは、実際のボード、SoC、SDK/BSP、パーティションレイアウト、ストレージの確認が必要です。 デバイスコマンドやハードウェア検証は行いません。 工場出荷時リセットとwipe_all/wipe_data消去データ。SD作成とファームウェアのフラッシュはメディアを上書きする可能性があります。 ターゲットをバックアップして検証します。 ソースの入門 “損失なし” クレームは、すべての手順がデータを保存するという意味ではありません.

## 1. . OTA アップグレード {#1-ota-upgrading}

### 1.1 概要 {#11-overview}

OTA(オーバーザエア)は、スペースダウンロード技術です。 OTAのアップグレードは、Androidシステムが提供する標準的なソフトウェアのアップグレード方法です。 主にWIFI、3G/4Gのようなネットワークを通して、システムをアップグレードし、OTAパッケージをダウンロードし、自動的にアップグレードするだけでなく、アップグレードするために、OTAパッケージをSDカードまたはUSBメモリドライブにダウンロードするサポートもサポートします。 OTAパッケージは、一般的に複数のMBから数十MBまで、非常に小さいです。 OTA技術を使ってアップグレードする際に、回収実行プロセスと技術的な詳細のローカルアップグレードプログラムを中心に紹介し、開発中のアップグレードプロセスや通知を顧客に理解するのに役立ちます。

### 1.2 ビルド {#12-build}

rootfs の主なシステム 更新は rootfs で有効にする必要があります。, 設定ファイルで BR2_PACKAGE_UPDATE=y を設定.

```text
source envsetup.sh
#choose a combo number to build rootfs according to platform chip
make menuconfig
```

詳細な設定は以下の通りです。

```text
Target packages  --->
[*] Rockchip BSP packages  --->
[*]   Rockchip OTA update for linux
```

リカバリ 異なるプラットフォームの回復構成は独立しています: ビルドルート/configs/rockchip/recovery.config システムのルートディレクトリで次のコマンドを実行します。

```text
./build.sh recovery
```

正常に実行すると、次のファイルを生成します。: buildroot/output/rockchip_rkxxxx_recovery/images/recovery.img rkxxxx は詳細なチップ名です。 次のコマンドを実行します。

```text
./mkfirmware.sh
```

生成されたファームウェアをロックデック/のディレクトリにコピーします。 回復に関連する主要なソースコードのパスは次のとおりです。外部/回復/ : リカバリバイナリファイルを生成し、リカバリモードの重要なプログラムです。外部/ rkupdate/ : rkupdateバイナリファイルを生成し、update.imgファームウェアの各パーティションの日付を解析し、各パーティションのアップグレードのキープログラムを実行します。 上記2つのディレクトリのソースファイルが変更された場合は、以下のビルド方法を参照してください。

1. ソース envsetup.sh

2. 1つのプラットフォームの回復設定を選択します

3. 回復汚れたきれいにして下さい &amp;&amp;の回復をして下さい

4. rkupdate-dirclean &amp;&amp;を作る rkupdateを作る

5. ./build.shの回復

6. ./mkfirmware.sh

7. フラッシュrecovery.img

### 1.3 プロセスのアップグレード {#13-upgrading-process}

#### 1.3.1 ファームウェアのアップグレードの準備 {#131-firmware-preparation-for-upgrade}

アップグレードする必要があるパーティション構成に基づいて、ツール/linux/Linux_Pack_Firmware/rockdev/package-file を変更し、ルートディレクトリで次のコマンドを実行します。

```text
./build.sh updateimg
```

成功すると、パッケージファイルで指定されたパーティションイメージがupdate.imgファームウェアを生成し、ロックデ/ディレクトリに設置され、このupdate.imgを使用して更新されます。 アップグレード中にエラー「エラー!imageHead.uiTag !=0x57464B52」が発生した場合、ファームウェアパッケージにエラーがあることがわかります。 上記手順に従って、update.imgおよび再生成を行います。

![アップグレードパッケージエラーログ](/docs/rockchip-linux-recovery/assets/en-p006-figure-01.webp)

#### 1.3.2 アップグレード {#132-upgrading}

SDカードまたはUディスクのルートディレクトリにあるファームウェアupdate.imgをアップグレードするか、デバイスの/userdataディレクトリに置く。 プログラムを実行します。: 通常のシステムでota /xxx/update.imgを更新し、デバイスは回復モードに入り、使用可能なパスをアップグレードする起動します。 Uディスクマウントパス: /udisk SDカードマウントパス: /mnt/sdcard/または/sdcardフラッシュマウントパス: /userdata/`アップグレードが正常に行われると、デバイスは正常なシステムに再起動します。 フローチャートのアップグレードは以下の通りです。

![OTAアップグレードフロー](/docs/rockchip-linux-recovery/assets/en-p007-figure-01.webp)

### 1.4 工場モードを復元 {#14-restore-the-factory-mode}

読みやすく、書き込み可能な設定ファイルはuserdataパーティションに保存されます。 工場のファームウェアとユーザがデフォルト設定パラメータは、一定期間使用した後に設定ファイルを生成または変更する場合があります。 時々、ユーザーはこれらのデータを消去し、工場構成を復元する必要があります。 パラメータを追加したり、工場/リセットパラメータを追加せずに直接更新を実行して、工場モードを復元します。

### 1.5 通知 {#15-notices}

update.imgを詰めるとき、そのに注意を払う必要があります。完全な仕切りのアップグレードはファームウェアのアップグレードのために必要ではないです、改善する必要性のない仕切りを取除くためにパッケージ ファイルを変えることができます。この方法では、パッケージ(update.img)のアップグレードのサイズを減らすでしょう。 recovery.imgがパッケージファイルで詰め込まれている場合、回復モードではアップグレードされません。他のパーティションがrecovery.imgのアップグレード中に電源オフに正常にアップグレードできないことを防止するために、このパーティションのアップグレードは通常のシステムで行われます、つまり、更新コマンドを実行する前にupdate.imgパッケージにrecovery.imgが詰まっているかどうかを確認します。 それは回復仕切りをアップグレードし、それから他の仕切りのイメージを改善するために回復モードに入ります。 update.imgに誤ったパーティションをパックすることをお勧めしません。 パックしても、アップグレードプログラムをロードしながらもチェックして無視します。 誤ったパーティションがアップグレードされた場合でも、正常にアップグレードした後、回復プログラムは、誤ってパーティションのすべてのコマンドとパラメータをクリアします。その結果、予想される結果は達成できません。 フラッシュのユーザデータパーティションに update.img パッケージを置く場合、userdata.img がパッケージファイルにはパッケージされていないことを確認する必要があります。 ファイル拡張子がファイルシステムに与える影響があり、oemやuserdataパーティションが正常にアップグレード後にマウントできないようにする可能性があるため。 SDカードやUディスクからアップグレードする場合は、ユーザデータパーティションを更新するためにuserdata.imgをパックできます。 アップグレード後にユーザデータパーティションをリサイズします。

## 2. . デバッグ {#2-debugging}

### 2.1 回復モードのログを確認します {#21-check-the-log-of-recovery-mode}

ディレクトリに隠しファイルを作成します。: buildroot/output/rockchip_rkxxxx_recovery/target:

```text
touch .rkdebug
```

シリアルポートを介してリカバリモードのアップグレードログを印刷するつもりです。

![回復ログの有効化](/docs/rockchip-linux-recovery/assets/en-p009-figure-01.webp)

それ以外の方法は、userdata/recovery/Log ファイルから確認できます。 正常にアップグレードした後、デバイス上のuserdata/recoveryのディレクトリにあるログファイルを確認してください。

```text
cat userdata/recovery/log
```

### 2.2 パネルなしで {#22-with-and-without-panels}

回復プロセス中に失敗し、ログの下のプロンプトを要求した場合:

```text
failed to read font: res=-1, fall back to the compiled-in font
cannot find/open a drm device: No such file or directory
```

ログは、パネルを持つデバイスである場合、DRMデバイスが見つけたり開くことができないことを意味します。 そうでない場合は、次の設定を実行する必要があります。 デバイスは、SDKコードの回復設定でデフォルトでパネルなしですべてです。

```text
cd Path_to_SDK/buildroot/package/rockchip/recovery

vim recovery.mk
```

以下に示すように、ビルドルート/パッケージ/ロックチップ/回復の回復 Makefile を開きます。

![Headless ビルド構成](/docs/rockchip-linux-recovery/assets/en-p010-figure-01.webp)

上記図に示すように、BR2_PACKAGE_RECOVERY_NO_UIが構成されている場合は、マクロRecoveryNoUiは真と定義されます。 関係ライブラリがリンクされ、表示されていない場合。

```text
ifeq ($(BR2_PACKAGE_RECOVERY_NO_UI),y)
TARGET_MAKE_ENV += RecoveryNoUi=true
else
RECOVERY_BUILD_OPTS += -lz -lpng -ldrm
RECOVERY_DEPENDENCIES += libzlib libpng libdrm
endif
```

そのため、パネルのないデバイスでは、回復設定でBR2_PACKAGE_RECOVERY_NO_UIの構成を有効にする必要があります。 変更後のビルド:

1. ソース envsetup.sh rockchip_xxxx_recovery (xxxx は詳細なチッププラットフォームです)

2. メニュー設定をし、設定を回復のためのUI無しにして下さい。

3. 回復汚れたきれいにして下さい &amp;&amp; は回復をします

4. ./build.shの回復

5. ./mkimage.sh

6. フラッシュrockdev/recovery.img

#### 2.2.1 パネルが付いている装置の回転そして表示 {#221-rotation-and-display-of-device-with-panels}

ディスプレイデバイスの方向に応じて、リカバリアップグレードプロセス中にいくつかの回転を行う必要がある場合は、以下の導入に従うことができます。

1. 最新リカバリーコードの更新

2. パラメータの変更 gr_rotate インターフェイス機能によって呼ばれる gr_init 機能の minui/graphics.c . . . 回転変数: ROTATION_NONE : デフォルトで回転しません ROTATION_RIGHT : 時計回り90 °を回して下さい ROTATION_DOWN : 右回り180度回転 ROTATION_LEFT : 回転 270 ° 時計回り

3. 回復を再構築し、回復パーティションファームウェアを生成し、フラッシュ. UIディスプレイの明るさを調整する必要がある場合は、gr_colorインターフェイスで最後のパラメータアルファ透明度を変更できます。 最大255は不透明、最低0は完全に透明を意味します。 回復中のUIに表示された背景画像を置き換えます。 外部/回復/画像ディレクトリにイメージファイルを自分で置き換え、ファイル名を変更せずに保存できます。

### 2.3 DebianとUbuntuシステムでアップグレード {#23-upgrade-in-debian-and-ubuntu-system}

Buildrootのリカバリアップグレードと同様に、このリカバリOTAアップグレードソリューションは、DebianまたはUbuntuシステムでアップグレードをサポートしています。 リカバリモードでのアップグレードには、デバイスの各パーティションノードを介して異なるデバイスのパーティションノードのファームウェアデータを識別し、書き込む必要があります。Buildrootシステムは、デバイスパーティションノードをユニバーサルで識別しやすくするために、udevのaliasメソッド(by-name)を使用します。 Debian または Ubuntu システムにはそのような方法が欠けています。, 回復が正しく動作しない状況につながる練習. そのため、DebianやBuildrootシステムなどのUbuntuシステム内のデバイスパーティションのノードを識別するだけで、回復が正常に動作します。 変更する詳細な方法は、ビルドルート/出力/ rockchip_rkxxxx /target/lib/udev/rules.d/61-partition-init.rules , またはビルドroot/output/ rockchip_rkxxxx_recovery /target/lib/udev/rules.d/61-partition-init.rules Debian または Ubuntu の下の対応するパスへのコピー、rootfs/overlay-debug/lib/udev-rules.d/ のような、rkxxxx は Rockchipet の 1 つ () RK3308, RK3328, RK3399, RK3326 等)、変更の目的は/dev/mmcblk0p0、/dev/mmcBlk0p1、/dev/mmblk0p2、/dev/mmmcblk0p2の/dev/mmcbalk0p3のような各仕切りノードを...DebianシステムかUbuntuシステムに/dev/block/by-name/uboot、/dev/block/be-name/miscに変えることです、 /dev/block/by-name/boot、/dev/block/byname/rootfs... 起動後。 同様のデバイスノードがまだ現れた場合:

```text
root@linaro-alip :~# ls /dev/block/
179:0 179:3 179:5 179:7 179:96 7:0 7:3 7:6
179:1 179:32 179:6 179:8 1:0 7:1 7:4 7:7
179:2 179:4 179:64 179:9 254:0 7:2 7:5
```

Debian や Ubuntu /etc/udev/rules.d/ または /lib/udev/rules.d/ に 61-partition-init.rules を 61-partition-init.rules に 配置してください。

## 3. . SDカード ブート ディスクによるアップグレード {#3-upgrade-by-sd-card-boot-disk}

この章は、SDカードの起動ディスクとSDカードを使用して、ベールチップのアップグレード要件を満たすために、相対的なアップグレードの問題を作成する方法を中心に説明します。 プロジェクトディレクトリのSDカードブートディスクアップグレード作成ツール\windows\SDDiskToolを使用してSDカードブートディスクを作成する

![SDアップグレードカードの作成](/docs/rockchip-linux-recovery/assets/en-p012-figure-01.webp)

ファームウェアにupdate.imgファイルを選択します。 準備作業が完了したら、作成開始をクリックして作成し、作成が成功するとプロンプトが表示されます。 今度はSDカードのルートディレクトリに2つのファイルがあります。update.imgをアップグレードする画像はsdupdate.imgとして名前を変更します。 準備作業が終わったら、SDカードをデバイスに差し込み、再び電源を入れます。 ログに以下の情報が発生した場合、デバイスがSDカードで正常に起動されることを意味します。

```text
U-Boot 2017.09-g1bee468 (Oct 11 2018 - 16:53:06 +0800) V1.000
Model: USM-110 a102-1
Board:Advantech usm110_rk3288 Board,HW version:0
DRAM: 2 GiB
Relocation Offset is: 7ff5a000
PMIC: RK808
vdd_arm 1100000 uV
vdd_gpu 1100000 uV
vcc_io 3300000 uV
regulator(LDO_REG2) init 3300000 uV
regulator(LDO_REG3) init 1100000 uV
regulator(LDO_REG4) init 1800000 uV
regulator(LDO_REG5) init 3300000 uV
```

```text
regulator(LDO_REG6) init 1100000 uV
regulator(LDO_REG7) init 1800000 uV
regulator(LDO_REG8) init 1800000 uV
MMC: dwmmc@ff0c0000: 1, dwmmc@ff0f0000: 0
SF: Detected w25q32bv with page size 256 Bytes, erase size 4 KiB, total 4 MiB
*** Warning - bad CRC, using default environment
In: serial
Out: serial
Err: serial
switch to partitions #0, OK
mmc1 is current device
do_rkimg_test found IDB in SDcard
Boot from SDcard
enter Recovery mode!
SF: Detected w25q32bv with page size 256 Bytes, erase size 4 KiB, total 4 MiB
Skipped ethaddr assignment due to invalid,using default!
Net: No ethernet found.
Hit any key to stop autoboot: 0
ANDROID: reboot reason: "recovery"
FDT load addr 0x10f00000 size 263 KiB
Booting kernel at 0x3575c70 with fdt at 42cf470...
```

シリアルポートを介してログが印刷されている場合は、SDカード起動によるベアチップの回復画像のアップグレードプロセスが進行中であることを意味します。

```text
firmware update will from SDCARD.
is_sdcard_update out
sdupdate_package = /mnt/sdcard/sdupdate.img
Command: "/usr/bin/recovery"
sdboot update will update from /mnt/sdcard/sdupdate.img
start with main.
```

## 4. . エクステンション {#4-appendix}

### 4.1 ミスクパーティションの紹介 {#41-the-misc-partition-introduction}

ミスは、実際には雑種の最初の4文字です。これは、太陽、混合物、そして混乱を意味します。 ミスックパーティションの概念は、Androidシステムから来ています。 通常、システムアップグレードやLinuxシステム内の工場構成に復元するために使用されます。 誤ったパーティションの書き込み/読み込み: 誤ったパーティションは、次の場合に書き込まれ/読み込みます。

1. Uboot: デバイスがオンになっていると、最初に起動します。uboot でミスックパーティションの内容を読み込みます。 それから決定は誤った仕切りのコマンドに従って正常なシステムか回復モードを書き入れます。 コマンドが "boot-recovery" の場合、リカバリモードが入力されます。 コマンドが空の場合、通常のシステムに入力します。

2. 回復:デバイスが回復モードに入ると、それは誤ったパーティションの回復部分の内容を読み込み、そして、ユーザーデータをアップグレードまたは消去するなどのさまざまなアクションを実行することができます。 ミスクパーティションの構造と内容:誤ったパーティションの構造は、以下に示す。

![ミスックブートローダーMsgレイアウト](/docs/rockchip-linux-recovery/assets/en-p014-figure-01.webp)

以下にRK3308の誤ったパーティションを例として取り、winhexやultraEditなどのツールを使用して、misc.imgファイルをバイナリ形式で開くと、ファイルの開始位置から16K(16384バイト)バイトオフセットで始まるstruct BootLoader Msgのコンテンツを保存します。

![バイナリオフセット例](/docs/rockchip-linux-recovery/assets/en-p014-figure-02.webp)

回復中のサポートされているコマンドについては、external/recovery/recovery.cのstruct OPTIONSの内容を参照してください。

#### 4.1.1 misc.img を選択 {#411-select-miscimg}

misc.imgはSDKのルート ディレクトリ装置/rockchip/rockimgの頻繁に使用されるファイルです。 ファームウェアを生成する場合は、設定に基づいてコピーするmisc.imgファイルを選択します。

```text
.
├ ── blank-misc.img     #blank misc partition file
├── pcba_small_misc.img #infrequently used
├── pcba_whole_misc.img #infrequently used
└── wipe_all-misc.img   #format the misc partition file used by the user
partition
```

misc.img の使用を構成する特定のチップの BoardConfig.mk ファイルを開きます。

```text
cd device/rockchip/rkxxxx
vim BoardConfig.mk
```

![BoardConfig.mkで誤りを選択](/docs/rockchip-linux-recovery/assets/en-p015-figure-01.webp)

上記の図のように、wipe_all-misc.imgはデフォルトで誤ったパーティションのファームウェアとして使用されます。 このミスクファームウェアをフラッシュした後、ユーザ(/userdata または /data)のパーティションとカスタマイズ(/ oem)のパーティションがフォーマットされます。 回復モードに行かないで正常なシステムに起動したい場合は、BoardConfig.mkの誤った画像の特定のファイルをblank-misc.imgとして変更することができます。 それから新しいファームウェアを生成するために再構築します。

### 4.2 異なるケースでの回復使用 {#42-recovery-usage-in-different-cases}

#### 4.2.1 第一次電力 {#421-first-power-up}

デバイスは、misc.imgとrecovery.imgが点滅し、最初のパワーアッププロセスに入ります。 シリアルポートは、次のログをプリントします。

```text
Boot command: boot-recovery
Got arguments from boot message
Command: "recovery" "--wipe_all"
format '/dev/block/by-name/userdata' to ext2 filesystem
executing '/sbin/mke2fs'
executed '/sbin/mke2fs' done
executed '/sbin/mke2fs' return 0
executing '/sbin/e2fsck'
e2fsck 1.43.9 (8-Feb-2018)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
/dev/block/by-name/userdata: 11/2304 files (0.0% non-contiguous), 82/2299 blocks
executed '/sbin/e2fsck' done
executed '/sbin/e2fsck' return 0
executing '/usr/sbin/e2fsck'
e2fsck 1.43.9 (8-Feb-2018)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
```

```text
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
/dev/block/by-name/oem: 18/2448 files (0.0% non-contiguous), 513/16384 blocks
executed '/usr/sbin/e2fsck' done
executed '/usr/sbin/e2fsck' return 1
executing '/usr/sbin/resize2fs'
resize2fs 1.43.9 (8-Feb-2018)
The filesystem is already 16384 (1k) blocks long. Nothing to do!
executed '/usr/sbin/resize2fs' done
executed '/usr/sbin/resize2fs' return 0
```

#### 4.2.2 工場構成を復元 {#422-restore-the-factory-configuration}

コマンドラインで更新プログラムを実行し、デバイスは回復モードに入り、フォーマットを開始します。そして、フォーマット後に自動的に通常のシステムを入力することになります。

```text
update (or update reset)
```

シリアルポートは、次のログをプリントします。

```text
I:Boot command: boot-recovery
I:Got arguments from boot message
Command: "recovery" "--wipe_data"
format '/dev/block/by-name/userdata' to ext2 filesystem
executing '/sbin/mke2fs'
[ 4.692437] vendor storage:20160801 ret = -1
[ 6.030842] phy phy-ff008000.syscon:usb2-phy@100.0: charger =
USB_SDP_CHARGER
[ 10.891460] random: nonblocking pool is initialized
```

#### 4.2.3 アップグレード {#423-upgrade}

更新のota/xxx/update.imgを、装置入って下さい回復を進水し、改善を始めて下さい。

```text
update ota /udisk/update.img
```

Uディスクからアップグレードする例として、シリアルポートは次のログを印刷することができます。

```text
I:Boot command: boot-recovery
I:Got arguments from boot message
Command: "recovery" "--update_package=/udisk/update.img"
。。。。
librkupdate_ui_print = parameter writing....
########### RKA_Gpt_Download #########
librkupdate_###### Download trust ... #######
```

### 4.3 よくある質問 {#43-faq}

#### 4.3.1 「DRM装置が見つかり、開くことができません」 {#431-cannot-find-or-open-a-drm-device-}

非RK3308プラットフォームの場合、デバイスが回復モードに入ると、通常はシリアルポートから印刷されたログの下に表示されます。

```text
we are in recovery, skip init oem/userdata
start debug recovery...
Starting recovery on Fri Jan 18 09:19:51 2013
failed to read font: res=-1, fall back to the compiled-in font
Starting network: cannot find/open a drm device: No such file or directory
```

この場合、ソリューションは、サポートされているディスプレイパネルまたはHDMIデバイスをデバイスに接続することです。 解析:ログからDRMデバイスを探し、開くことができません。 なぜなら、RK3308 以外のプラットフォームでは、回復プログラムのビルドは、回復モードに入ると表示装置を開くことができない場合は、デフォルトの UI 表示を有効にします。 RK3399、RK3288などの非RK3308プラットフォームを表示せずにリカバリアップグレード機能をサポートしたい場合は、以下の方法に従ってユーザーが実行できます。

1. ソース envsetup.sh

2. 現在のプラットフォームの回復を使用して、番号を設定し、入力します

3. メニュー設定をし、回復構成のためのUI無しを有効にして下さい

```text
> Target packages  --->
[*] Rockchip BSP packages  --->
[*]   Rockchip recovery for linux
[*]   No UI for recovery
[ ]   Linux AB bool control
Linux A/B bringup features. (successful_boot)  --->
choice the update bin of recovery. (rkupdate)  --->
-*-   recovery bin
[ ]   updateEngine bin
```

外部/回復/Makefile に表示関連コードをビルドするつもりはない。

![RecoveryNoUi で制御されるオブジェクト](/docs/rockchip-linux-recovery/assets/en-p018-figure-01.webp)

4. 回復パッケージを再構築

```text
make recovery-dirclean && make recovery
```

5. 回復ファームウェアの再生

```text
./build.sh recovery
```

6. ファームウェアを生成します。

```text
./mkfirmware.sh
```

#### 4.3.2 デフォルトは、誤ったパーティションファームウェア変更のためのコマンド {#432-default-command-for-misc-partition-firmware-modification}

異なる回復コマンドを誤ったファームウェアにパッケージ化したり、空の誤ったパーティションファームウェアを使用したい場合は。 プロジェクトのルートディレクトリのmkfirmware.shを変更してください:

![mkfirmware.shで誤りを選択](/docs/rockchip-linux-recovery/assets/en-p019-figure-01.webp)

#### 4.3.3 ユーザデータパーティションをvfatファイルシステムとして設定する {#433-set-userdata-partition-as-vfat-file-system}

デフォルトではSDKのuserdataパーティションはext2/ext4ファイルシステムで、vfat32ファイルシステムに変更したい場合、以下の変更を参照してください。

1. ボード/ロックチップ/ rkxxxx/fs-overlay-recovery/etc/fstab を修正: modificaiton の前に:

```text
/dev/block/by-name/userdata /userdata ext2 defaults0
```

modificaitonの後で:

```text
/dev/block/by-name/userdata /userdata vfat defaults0 0
```

2. configs/rockchip_rkxxxx_release_defconfig を修正: 下記の設定を追加します。

```text
BR2_PACKAGE_DOSFSTOOLS=y
BR2_PACKAGE_DOSFSTOOLS_FATLABEL=y
BR2_PACKAGE_DOSFSTOOLS_FSCK_FAT=y
BR2_PACKAGE_DOSFSTOOLS_MKFS_FAT=y
```

3. パッケージ/ロックチップ/usbdevice/S50usbdevice を修正

```text
start)
mkdir /dev/usb-ffs -m 0770
mkdir /dev/usb-ffs/adb -m 0770
mount -t configfs none /sys/kernel/config
mkdir /sys/kernel/config/usb_gadget/rockchip -m 0770
echo 0x2207 > /sys/kernel/config/usb_gadget/rockchip/idVendor
echo "ums_adb" >
/sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409/configuration
mount -t functionfs adb /dev/usb-ffs/adb
mount -t vfat /dev/disk/by-partlabel/userdata /media/usb0
export service_adb_tcp_port=5555
adbd &
sleep 1
```

4. パッチの更新は、以下のパッチが既に更新されていることを確認してください。 0001-common-mk-userdata-Fix-wrong-FS_TYPE-check.patch

```text
case $FS_TYPE in
ext[2-4])
$COMMON_DIR/mke2img.sh $USERDATA_DIR $USERDATA_IMG
;;
fat|vfat)
SIZE=$(du -h -BM --max-depth=1 $USERDATA_DIR|awk '{print int($1)}')
# echo "create image size=${SIZE}M"
dd if=/dev/zero of=$USERDATA_IMG bs=1M count=$SIZE >/dev/null 2>&1
mkfs.vfat $USERDATA_IMG >/dev/null 2>&1
mcopy -i $USERDATA_IMG $USERDATA_DIR/* ::/ >/dev/null 2>&1
;;
*)
echo "file system: $FS_TYPE not support."
exit 1
;;
Esac
```

5. common/mk-userdata.shの修正

```text
SIZE=$(du -h -BM --max-depth=1 $USERDATA_DIR|awk '{print int($1)}')
# echo "create image size=${SIZE}M"
dd if=/dev/zero of=$USERDATA_IMG bs=1M count=$SIZE >/dev/null 2>&1
mkfs.vfat -F 32 $USERDATA_IMG >/dev/null 2>&1
mcopy -i $USERDATA_IMG $USERDATA_DIR/* ::/ >/dev/null 2>&1
;;
*)
```

6. rk3308/BoardConfig.mkの輸出RK_USERDATA_FS_TYPE=ext2を修飾して下さい

```text
# Set userdata partition type, including ext2, fat
export RK_USERDATA_FS_TYPE=vfat
```

#### 4.3.4 ユーザデータやデータパーティションをフォーマットしない {#434-do-not-format-the-userdata-or-data-partition}

wipe_all-misc.imgはBoardConfig.mkで構成されていますが、時々ユーザーはユーザーまたはカスタム(userdataまたはoem)のパーティションをフォーマットしたくない。この場合、回復コードexternal/recovery/reocvery.cは修正する必要があります:主な機能のコードは、下の赤いボックスにコードを削除し、回復パーティションファームウェアを再構築し、ファームウェアをフラッシュします。

![wipe_all ブランチ](/docs/rockchip-linux-recovery/assets/en-p021-figure-01.webp)

#### 4.3.5 SDカードのアップグレード {#435-sd-card-upgrade}

実際のプロジェクト開発では、起動ディスクをベアチップをアップグレードしたり、フラッシュファームウェアをアップグレードしたりするためにSDカードが頻繁に使用されます。 第三章では、SDカードを記述して起動ディスクを作成し、回復モードに入り、正常にアップグレードすることができます。 しかし、実際の使用ではSDカードのアップグレードが正常に実行できず、シリアルポートが出力されていないとよく遭遇します。 このセクションでは、このシナリオのターゲットを絞った説明を提供します。 ここでは、例えば、他のRKプラットフォームチップ(rk3288、rk3399、rk3399pro)としてrk1808プラットフォームを服用しているのは似ています。 SDカード ピンおよびUART 2のデバッハのシリアル ポートIOの多重化の後で、SDカードはブート カードを改善する解決として使用されます。

1. まず、SDカードのGPIOピンがUART2シリアルポートピンでマルチプレックスされているかどうかを確認するために、ハードウェアオリジナルの回路図を確認してください。 ハードウェアが多重化されている場合は、uboot の下の dtsi を調節し、SDMMC を有効にし、UART2 (システムはデフォルトで UART2 をデバッグシリアルポートとして使用しています) を無効にします。 複数重ならずの場合には、SDカードの電源と初期化部分を確認してください。

2. ローダーを変更し、ローダー内のUARTのプリントを再構成し、SDK/rkbin/ツール/ddrbin_ param.txt UART IDを変更します。 シリアルフライラインがuart1 M0に接続できる場合は、UART ID = 1;uart1 M1に飛び込むと、UART ID = 1, UART iomux = 1.

3. ddr.bin を再生し、次のコマンドを実行します。

```text
cd SDK/rkbin/tools
rkbin/tools$./ddrbin_tool ddrbin_param.txt
../bin/rk1x/rk1808_ddr_933MHz_v1.04.bin
```

1808_ ddr_ 933MHz_ v1.04.binファイルは、SDKの現在のrkbin/bin/rk1xディレクトリにあるファイル名と一致しています。 異なるプラットフォームディレクトリは異なる場合があります。実際のチッププラットフォームの最初の2桁に従って名前付けられます。 ddrbin_tool パラメータの詳細については、SDK /rkbin/tools/ddrbin_ tool_user_guide.txt を参照してください。

4. カーネル DTS の設定を変更します。 ddr.bin変更に加えて、デバッグシリアルポートを修正し、カーネルは修正する必要があります。

![FIQデバッガ UART 設定](/docs/rockchip-linux-recovery/assets/en-p022-figure-01.webp)

5. 起動パラメータのcmdlineを修正:kernel/arch/arm64/boot/dts/rockchip/rk1808-evb-v10.dts

```text
chosen {
    bootargs = "earlycon=uart8250,mmio32,0xff550000 console=ttyFIQ0
root=PARTUUID=614e0000-0000 rootfstype=ext4 rootwait swiotlb=1 kpti=0
snd_aloop.index=7";
};
```

アドレス 0xff550000 は、実際のシリアルポートに従って変更されます。 異なるシリアルアドレスは、対応するプラットフォームのデバイスツリーファイルを検索することで、他のプラットフォームと同様に、arch/arm64/boot/dts/rockchip/rk1808.dtsiファイルで見つけることができます。 例えば、RK1808プラットフォームuart2:Serial@ff550000、uart1:Serial@ff540000。

![RK1808 UARTのレジスタアドレス](/docs/rockchip-linux-recovery/assets/en-p022-figure-02.webp)

6. コンパイルファームウェア Uboot コンパイル: ./build.sh uboot または u-boot ディレクトリに入力し、 ./make.sh rk1808 コンパイル後の生成されたファイルは u-boot ディレクトリにあります。

```text
u-boot/
├── rk1808_loader_v1.03.104.bin
├── trust.img
└── uboot.img
```

ケネルコンパイル: . /build.shカーネルRecoyコンパイル: . /build.sh回復最終 . /build.sh更新 .

7. ファームウェアを正常に書き込みした後:

1. パッケージ生成 update.img は、SD カードに update.img をフラッシュするために「SDDiskTool_v1.62」またはより新しいバージョンを使用する。

2. 開発ボードを電源遮断し、SDカードと電源をオンにします。この時、シリアルポートは、現在フライトラインで指定されたuart1または他のシリアルポートからログを印刷し、ログに従ってSDカードのアップグレード問題を分析することができます。

## ソースの調整と制限 {#source-reconciliation-and-limitations}

- ソースは V1.2.1 です。 中国語のコンテンツは、ページ4で英語4ページ目から始まります。すべての4章、5つのFAQと技術的な数字が保持されます。 中国の明示的に、回復が内部でrkupdateを呼び出すことと一般的に使用されるテンプレートとしてblank-misc.imgとwipe_all-misc.imgを識別する状態を述べています。 これらの詳細は、英語のテキストを補足します。
- 英語の再構築オムツは回復汚れた && 回復を作る; 中国は回復汚れた && 回復を作ると言う. 最終的な英語カーネル/回復コマンドは ". /build.sh" を持っている; 中国は ./build.sh を確認します。 エラーが発生したときには、コードをそのまま保存します。 セクション2.2は./mkimage.sh、他のセクション./mkfirmware.shを使用します:変更の可能性を仮定するのではなく実際のSDKを確認してください。
- セクション2.2は、ヘッドレスがデフォルトであると言う。FAQ 4.3.1は、RK3308以外のデフォルトではUIが有効になっていると述べています。 両方のソースは、この矛盾が含まれています。 BR2_PACKAGE_RECOVERY_NO_UI と実際の Makefile をチェックします。 gr_color アルファは、ハードウェアバックライトではなく、透明性(255 不透明、0 透明)をコントロールします。
- external/recovery/reocvery.cは4.3.4のrecovery.cのソースtypoです。 中国語は、赤いボックスコードをコメントアウトすると、英語はそれを削除します。 wipe_allブランチを変更します。 消去経路を全て無効にしません。 スクリーンショットは、実際にerase_volume("/userdata")とresize_volume("/oem")を呼び出します。 両方のパーティションを実装に対してフォーマットするクレームを解釈します。
- fstab のいずれもデフォルト値 0 / defaults0 0 を連結します。実際の fstab フィールドの間隔を確認してください。 英語は、エスカではなく、エスカと発症するシェルケースを終了します。元のコードはこの警告で残っています。 ログ対ログは別のソースケースの不一致です。更新(または更新リセット)は、括弧を含むリテラルシェルコマンドではなく、代替手段を記述します。
- 誤った図は1088バイトの合計です。コマンド32、ステータス32、Recovery 768、保存された256。 RK3308の例は16384バイトで始まります。 図形ラベルの誤りとwip_allはタイポスです。 実装されているように、誤った、wipe_all、およびOPTIONSを使用します。 英国流速船は、回復できない画像バイパスを省略します。 偽物は、パッケージ内の存在に条件を更新する回復を行います。
- SD/UART トラブルシューティングには、U-Boot ピンマックス、ローダー UART ID/IOMUX、カーネルの fiq デバッガ ロックチップ、シリアル ID、および cmdline アドレスが組み込まれています。 RK1808のスクリーンショットのシリアルID 2は実際の配線に一致しなければなりません。 UART2=0xff550000、UART1=0xff540000。 これらのソースプラットフォームの例は、ArmSoMアドレスをユニバーサルにしていません。

{% endraw %}
