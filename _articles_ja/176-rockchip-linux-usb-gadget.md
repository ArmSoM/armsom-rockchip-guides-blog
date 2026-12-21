---
title: RockchipLinux USBガジェット:構成、オーディオ、ネットワーク、ストレージおよびコンポジットデバイス
description: RockchipLinux USBガジェット:構成、オーディオ、ネットワーク、ストレージ、コンポジットデバイス — V1.0.0
excerpt: RockchipLinux USBガジェット:構成、オーディオ、ネットワーク、ストレージおよびコンポジットデバイス
translation_key: 176-rockchip-linux-usb-gadget
slug: 176-rockchip-linux-usb-gadget
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- ガジェット
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinux USBガジェット:構成、オーディオ、ネットワーク、ストレージおよびコンポジットデバイス

中国語/英語V1.0.0、RK-JC-YF-316に基づくArmSoMプラットフォーム参照、Linux USBガジェットの使用方法を導入。 ソースプラットフォーム: Linux、カーネル v4.4。 実際のArmSoM SoC、BSP、カーネル、OTGポート、rkscript を検証します。ユニバーサルサポートは想定していません。 中国語は中国語の数字を使用しています。英語/ロシア語/ドイツ語はそれぞれ8つの英語の数字を使用します。 ハードウェア測定ではなく、ソースデータです。

USB の再起動は、ADB/network を切断する可能性があります。 UMS ブロックは、排他的なアクセスを必要とする。 コマンドの切り替え/マウントは実行されません。 ソースのプロスは、S50usbdevce と言ったり、S50usbdevice コマンドとは異なります。 最後のセクションでは、ADB+RNDIS が、コマンドは MTP+ADB を有効にします。 静かに修正されていない、または実行可能な RNDIS の例として扱われません。 Windows/UAC サポートは源の期間、現在の両立性の保証を記述します。

コード・コンメンテーションの意味: S50usbdevice は /etc/init.d/ に住んでおり、.usb_config を使用します。 usbdevice は /usr/bin/ に /lib/udev/rules.d/, /tmp/.usb_config のルールが生成されます。 ALSA デバイス構文は -D "hw:${card},${device}", 例えば hw:2,0; プラグインは、設定されたレートに再サンプルします。 RNDIS の例は 169.254.216.1 を修正しました。 UMS は、パーティションの代わりに /userdata/ums_shared.img を使うことができます。例は FAT/8M と automounts を生成します。 ACMはPCからechoテストを送って、デバイス上の猫で受け取ります。UVCのデフォルトは640x480です。

[ArmSoM Docs](https://docs.armsom.org/)・[Linux Gadget](https://www.kernel.org/doc/htmldocs/gadget/intro.html)

## 1. . Linux-USB ガジェット APIフレームワーク {#1-linux-usb-gadget-api-framework}

USB Gadgetは、USB周辺機器内で動作するシステムで、通常はUSBプロトコル処理を処理するためにカーネル内の少なくとも3層のレイヤーを持ち、ユーザースペースコードに追加のレイヤーを持つことができます。 ガジェットAPIは、ミドルレイヤーで、最も低いレベル(ハードウェアを直接処理する)とやり取りします。 Linux では、下から下まで、これらのレイヤーは USB コントローラーです。これは最も低いソフトウェアレベルです。 ハードウェアに話せる唯一のレイヤーです。 エンドポイントオブジェクトを介してハードウェアが露出し、イン/アウトバッファのストリームを受け付け、ガジェットドライバとやり取りするコールバックを通して。 USB Gadget: このドライバーの低境界は、コントローラードライバへの呼び出しを使用して、ハードウェアニュートラルUSB機能を実行します。 例えば、クラス固有の機能を含むEP0プロトコル応答を使用して関数をセットアップし、現在有効なエンドポイントでINおよびOut転送を管理します。 レベル:ほとんどのガジェットドライバは、LinuxのいくつかのLinuxドライバやフレームワークに接続する上位境界を持っています。 その境界線は、ガジェットドライバーがUSB経由でプロトコル転送を介して生成および/または消費するデータが流れます。 追加のレイヤー:他のレイヤーが存在する可能性があります。 これらには、ネットワークプロトコルスタックや、オープン()、クローズ()、 read()、 write() などの標準POSIXシステムコールAPI上に構築するユーザーモードアプリケーションなど、カーネルレイヤーも含まれます。

![ソースコード — PDF p5](/docs/rockchip-linux-usb-gadget/assets/en-p005-figure-01.webp)

注意: 参照文書: https://www.kernel.org/doc/htmldocs/gadget/intro.html

### 1.1 カーネルの構成 {#11-kernel-configuration}

USB Gadget 関数は、以下のようにメニュー設定で設定します。

```text
Location:
  -> Device Drivers
    -> USB support
      -> USB Gadget Support
        -> USB Gadget Drivers
```

RK Linux の 1 つの自動設定スクリプトのセットがあります。次の自動設定機能を実現します。

```text
CONFIG_USB_CONFIGFS_ACM
CONFIG_USB_CONFIGFS_RNDIS
CONFIG_USB_CONFIGFS_MASS_STORAGE
CONFIG_USB_CONFIGFS_F_FS
CONFIG_USB_CONFIGFS_F_MTP
CONFIG_USB_CONFIGFS_F_UAC1
CONFIG_USB_CONFIGFS_F_UAC2
CONFIG_USB_CONFIGFS_F_UVC
```

### 1.2 USB のコンフィグ {#12-usb-configfs}

configfs は sysfs の機能性のコンバースを提供する ram ベースのファイルシステムです。 sysfs はカーネルオブジェクトのファイルシステムベースのビューである場合、configfs はカーネルオブジェクトの filesystem ベースのマネージャー、または config_items です。 sysfs では、オブジェクトはカーネル(例えばデバイスが発見されたとき)で作成され、sysfs で登録されます。 その属性は sysfs に現れ、userspace が readdir/read を使って属性を読み込みます。 いくつかの属性は、書き込みを介して変更されるようにすることができます。 重要なポイントは、オブジェクトがカーネルで作成され、破壊されることです。カーネルはsysfs 表現のライフサイクルを制御し、 sysfs は単なるウィンドウです。 configfs config_item は、明示的なユーザスペース操作で作成されます。mkdir です。 rmdirで破壊されます。 mkdir 時刻に属性が現れ、読み込みや書き込みで読み書きしたり変更したりできます。 sysfs と同様に、readdir は項目と/または属性のリストを問い合わせます。symlink はグループ項目にまとめて使用できます。 sysfsとは異なり、表現の寿命は完全にユーザースペースによって駆動されます。 アイテムをバックアップするカーネルモジュールは、この対応に必要です。

## 2. . USBガジェットの使用 {#2-usb-gadget-usage}

### 2.1 USB管理プロセス {#21-usb-management-process}

RKScript パッケージには3つのUSB関連ファイルがあります。

```text
S50usbdevice # /etc/init.d/ 使⽤时，配合同级⽬录的.usb_config使⽤
usbdevice # /usr/bin/
61-usbdevice.rules # /lib/udev/rules.d/
#还有两个相关⽂件需要⽤⼾⾃建或修改
.usb_config # /etc/init.d/
/tmp/.usb_config # S50usbdevice ⾃动⽣成
```

![ソースコード — PDF p7](/docs/rockchip-linux-usb-gadget/assets/en-p007-figure-01.webp)

.usb_config を直接変更し、必要に応じて S50usbdevce スクリプトを実行して、USB 機能を設定できます。 USB機能が正常に設定された後、USBが準備されるように、次のログが表示されます。

```text
[   66.178517] android_work: sent uevent USB_STATE=CONNECTED
[   66.179977] configfs-gadget gadget: high-speed config #1: b
[   66.180663] android_work: sent uevent USB_STATE=CONFIGURED
```

### 2.2 機能構成 {#22-function-configuration}

USB 機能構成は /etc/init.d/.usb_config で書かれています。 実行中の状態で /tmp/.usb_config を変更し、/etc/init.d/S50usbdevice を再起動することで USB 機能を変更できます。 現在 USB Gadget の自動設定は .usb_config の次のオプションをサポートしています:

```text
usb_adb_en
usb_uac1_en
usb_uac2_en
usb_rndis_en
usb_mtp_en
usb_ums_en
usb_acm_en
usb_uvc_en
```

/etc/init.d/.usb_configと/tmp/.usb_configの違い:

/etc/init.d/.usb_config はデフォルト設定で、システムが読み取り専用システムであり、ファイルの変更はできません。 そのため、特別なケースを除いて、このファイルを実行状態に変更することはお勧めできません。 /tmp/.usb_config は /etc/init.d/.usb_config のコピーファイルです。 起動後、S50usbdeviceは/etc/init.d/.usb_configを/tmpにコピーし、ラムスペースであり、いつでも変更できます。 実行状態のUSB機能を変更する必要がある場合は、このファイルを変更し、/etc/init.d/S50usbdeviceでUSB機能をリセットすることができます。

#### 2.2.1 ADB(Android Debug Bridge) {#221-adb-android-debug-bridge}

ADBはファイル転送、Unix Shellログインなどの機能に使用できる汎用コマンドラインデバッグツールです。 ADBは、上層アプリケーション・アdbd で正しく起動し、アdbd のコンパイルスイッチはビルドルートでオンにする必要があります。

```text
BR2_PACKAGE_ANDROID_TOOLS_ADBD
```

システムで実行されているアdbd が確保された後、次のコマンドを実行し、PC に接続します。

```text
echo usb_adb_en > /tmp/.usb_config
/etc/init.d/S50usbdevice restart
```

adb デバイスを実行し、PC 上でデバイスを取得できます。 Note: Linux の下の adb デバイスでデバイスが見つからない場合は、次のコマンドを実行します。

```text
adb kill-server
sudo adb devices
```

Windows システムでは、ADB のドライバーは取付けるべきです、必要に応じて adb 装置は管理者として動く必要があります。

#### 2.2.2 UAC(USBオーディオクラス) {#222-uac-usb-audio-class}

UACは、USB仮想標準PCMインターフェースを介してホストデバイスとデバイス間音声伝送の機能を実装しています。 UACには2つのバージョン、UAC1とUAC2があります。 UAC2とUAC1の違いは次のとおりです。 UAC2の帯域幅はUAC1よりも高くなります(各プラットフォームの実装は実際のテストに依存しています) Windows 7と一部のWindows 10システムは、デフォルトではUAC2をサポートしていません。 ドライバーを手動でインストールする必要がありますが、UAC1 をサポートしているのは、すべてです。 次のコマンドを実行することでUACを有効にすることができます。

```text
echo usb_uac1_en > /tmp/.usb_config # or usb_uac2_en
/etc/init.d/S50usbdevice restart
```

UACテストでは、サードパーティのオープンソースライブラリALSAが必要です。 再生 -l または iscord -l を使用して、再生または録音に使用するサポートされているサウンドカードを見つけます。

```text
# aplay -l
card 2: rk3xxx [rk3xxx], device 0: USB Audio [USB Audio]
  Subdevices: 1/1
  Subdevice #0: subdevice #0

# 指定设备设⽤ -D "hw:${card},${device}" (上述信息即可写为 -D "hw:2,0")
```

UAC テスト プロセスは、オーディオ データストリームのループバックをビルドし、UAC プレイバックとキャプチャ機能を同時にテストする必要があります。

![ソースコード — PDF p9](/docs/rockchip-linux-usb-gadget/assets/en-p009-figure-01.webp)

(1) PC は、デバイス Linux にオーディオを再生します。

```text
aplay -D "plughw:2,0" -f S16_LE -r 48000 -c 2 /userdata/test.wav
# plughw 如果⾳频采样率和设置的不符，alsa将对⾳频进⾏重采样，保证输出⾳频采样率和设置的⼀致
```

Windows: 右下隅にあるサウンドアイコンを右クリック→ [サウンド設定を開く] - > [出力デバイスを選択]を選択し、デバイスを選択します(通常、その名前はWindowsバージョンに関連するソース/シンクです)。そして、プレーヤーを開いて音楽を再生します。

![ソースコード — PDF p9](/assets/localized/figures/en/1ade6270601b9ba29147.webp)

(2) デバイスは、UAC Playbackからキャプチャにオーディオをリダイレクトします

```text
arecord -D "hw:3,0" -f S16_LE -r 48000 -c 2 -t raw -N |  aplay -D "hw:3,0" -f S16_LE -r 48000 -c 2 -t raw -N
```

(3) PCはUAC Captureから通常のスピーカーLinuxにオーディオをリダイレクトします

```text
arecord -D "hw:2,0" -f S16_LE -r 44100 -c 2 -t raw -N | aplay -D "hw:1,0" -f S16_LE -r 44100 -c 2 -t raw -N
```

Windows: 右下隅にあるサウンドアイコンを右クリック→「サウンド設定を開く」->入力デバイスを選択し、デバイスを選択します(一般的に、その名前はWindowsバージョンに関連するソース/シンクです)

![ソースコード — PDF p10](/docs/rockchip-linux-usb-gadget/assets/en-p010-figure-01.webp)

デバイスプロパティ→デバイスプロパティーをクリックし、アイテムを選択してこのデバイスを聞いて、再生をクリックしてPCの元の再生デバイスを選択します。

![ソースコード — PDF p10](/docs/rockchip-linux-usb-gadget/assets/en-p010-figure-02.webp)

このようにして、PCのスピーカーからテストオーディオを聴くことができます。

#### 2.2.3 RNDIS(リモートネットワークドライバインタフェース仕様) {#223-rndis-remote-network-driver-interface-specification}

RNDISはUSBに基づくネットワークインターフェース仕様を提供します。 デバイスとホスト間のデータやり取りは、ネットワークコマンド(SSHなど)で行えます。 RNDIS 機能を有効にするには、次のコマンドを実行します。

```text
echo usb_rndis_en > /tmp/.usb_config
/etc/init.d/S50usbdevice restart
```

ifconfig でホストとデバイスの両方に新しいネットワークカードを見つけることができます。

```text
# Host Linux
ifconfig
enp0s20u3u4u4 Link encap:Ethernet  HWaddr d6:11:03:17:c3:97
          inet6 addr: fe80::3fa6:da84:77bd:122a/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:61 errors:0 dropped:0 overruns:0 frame:0
          TX packets:187 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:7198 (7.1 KB)  TX bytes:41844 (41.8 KB)
# Device
ifconfig
usb0      Link encap:Ethernet  HWaddr 46:26:71:47:E3:9F
          inet addr:169.254.216.27  Bcast:169.254.255.255  Mask:255.255.0.0
          inet6 addr: fe80::9e72:7f20:cc68:4a34/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:606 errors:606 dropped:0 overruns:0 frame:606
          TX packets:125 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:100024 (97.6 KiB)  TX bytes:30346 (29.6 KiB)
```

ホストは、ifconfigコマンドを手動で指定できるIPv4アドレスを割り当てませんでした。

```text
#固定RNDIS地址为169.254.216.1
ifconfig enp0s20u3u4u4 down
ifconfig enp0s20u3u4u4 169.254.216.1
ifconfig enp0s20u3u4u4 up
```

今度は、デバイスまたはホストでpingコマンドを使用して、互いにやり取りすることができます。 注:IPV4アドレスはWindowsの下の手動割り当てなしで自動的にそして首尾よく割り当てられます。

#### 2.2.4 MTP(メディア転送プロトコル) {#224-mtp-media-transfer-protocol}

MTPは、Microsoftが提案するメディアファイル転送プロトコルで、デバイスとホスト間でメディアファイルを便利に共有することができます。 MTP は、通常、上層アプリケーションの mtp-server に依存して起動できます。ビルドルートの mtp-server コンピレーションスイッチが有効になります。

```text
BR2_PACKAGE_MTP
```

システムにmtp-serverがあることを確認してください。次のコマンドを実行し、PCに接続します。

```text
echo usb_mtp_en > /tmp/.usb_config
/etc/init.d/S50usbdevice restart
```

すると、LinuxとWindowsで同じであるPC上で「--- MODEL ---」デバイスが表示されます。 注意: MTP属性名はビルドルート/パッケージ/ロックチップ/mtp で変更できます。パッチを参照してください。 /userdata ディレクトリはデフォルトで共有されます。

#### 2.2.5 UMS (USBのマス ストレージ) {#225-ums-usb-mass-storage}

UMS はホストデバイス用の大容量の外部ストレージを提供します。 UMSとMTPの違いは、UMSがブロックで動作しますが、MPPはファイルで動作します。 UMS が動作する際、マルチユーザが同じブロックを操作するとエラーが発生します。ただし、マルチユーザの動作をサポートしている場合には、ターゲットブロックは独占的に動作します。 UMS を有効にするには、次のコマンドを実行します。

```text
echo usb_ums_en > /tmp/.usb_config
echo "ums_block=/dev/block/by-name/userdata" >> /tmp/.usb_config # 可⽤镜像⽂件替换具体分区，例如/userdata/ums_shared.img
/etc/init.d/S50usbdevice restart
```

パソコンに新しいUSBドライブが表示されます。 UMS Block は、S50usbdevice が独占的に機能するので、デバイスが正しく動作しないように PC に接続されている場合は、UMS Block がデバイスからアンインストールされるようにする新しいプロパティを提供します。PC が切断されたときに、/mnt/ums に再マウントされます。 .usb_config の次のプロパティを有効にできます。

```text
echo "ums_block_auto_mount=on" >> /tmp/.usb_config
```

UMS をロードするために論理パーティションを使用したくない場合は、論理パーティションの代わりにイメージファイルを使うことができます。画像は、自分で生成するか、S50usbdeviceスクリプトによって自動的に生成できます。

```text
# ⾃动⽣成⼀个 fat 格式， 8M ⼤⼩的image⽂件，并开启UMS⾃动挂载
echo usb_ums_en > /tmp/.usb_config
echo "ums_block=/userdata/ums_shared.img" >> /tmp/.usb_config
echo "ums_block_size=8" >> /tmp/.usb_config #Unit M
echo "ums_block_type=fat" >> /tmp/.usb_config
echo "ums_block_auto_mount=on" >> /tmp/.usb_config
/etc/init.d/S50usbdevice restart
```

上記の操作は、このパスでBuildroot で設定できます。対象パッケージ-> Rockchip BSP パッケージ-> lockchip usb の大量保存。 設定後、RKscriptを再ビルドして /etc/init.d/.usb_configを自動的に生成します。

![ソースコード — PDF p12](/docs/rockchip-linux-usb-gadget/assets/en-p012-figure-01.webp)

#### 2.2.6 ACM(CDC-ACM:通信機器クラス - 抽象的な制御モデル) {#226-acm-cdc---acm-communication-device-class---abstract-control-model}

USB の仮想シリアルポートとして理解でき、デバイスとホストの両方で TTY デバイスを生成できます。 ACM を有効にするには、次のコマンドを実行します。

```text
echo usb_acm_en > /tmp/.usb_config
/etc/init.d/S50usbdevice restart
```

ACM を有効にした後、 /dev/ttyGS0 デバイスがデバイスに表示され、 /dev/ttyACM0 デバイスは PC 上で表示されます。

```text
#PC上运⾏
echo test > /dev/ttyACM0
#Device上运⾏
cat /dev/ttyGS0 #得到 test 输出
```

#### 2.2.7 UVC(USBビデオクラス) {#227-uvc-usb-video-class}

UVC機能ではUVCアプリケーションを正常に起動させる必要があります。 ビルドルートでテストデモ(uvc_app)が提供され、対応するコンパイルスイッチはビルドルートでオンにする必要があります。

```text
BR2_PACKAGE_UVC_APP
```

S50usbdeviceスクリプトを手動で変更し、追加するには:

```text
-       # Add uvc app here with start-stop-daemon
+       if [ $UVC_EN = on ];then
+               start-stop-daemon --start --quiet --background --exec
/usr/bin/uvc_app -- 640 480
+       fi
```

UVCを有効にするには、次のコマンドを使用します。

```text
echo usb_uvc_en > /tmp/.usb_config #默认输出640x480格式图像
/etc/init.d/S50usbdevice restart
```

ホストのツールをチェック: Linux で guvcview を使用することをお勧めします。Windows では、デバイス-> UVC カメラ/オプション-> プレビュー

![ソースコード — PDF p13](/docs/rockchip-linux-usb-gadget/assets/en-p014-figure-01.webp)

左下隅にフレームレートが表示される。 注:uvc_appは正式なアプリケーションではなく、テストデモです。 それは4つの固体色のストリップを表示します。 ユーザーは、このデモに従ってアプリケーションを変更することができます。 UVC機能を利用する際のUVCアプリケーションが必要です。UVC機能を始めて、異常なUSB機能が発生します。 システムが読み取り専用ファイルシステムの場合、システムがパッケージ化される前にS50usbdeviceは事前に変更されるべきですUVCはフレンドリーなサポートホットプラグではありません。 USB Gadget がアンバインド動作を完了すると、V4L2 の登録機構によって発生する UVC は正常に使用されません。

### 2.3 USBの合成装置 {#23-usb-composite-device}

ポートと帯域幅の許可の条件がない場合、USBガジェットの複合機能を使用して複数のUSBガデグット機能を1つのUSBポートに結合できます。 例えば、ADB + RNDIS を組み合わせる:

```text
echo usb_mtp_en > /tmp/.usb_config
echo usb_adb_en >> /tmp/.usb_config
/etc/init.d/S50usbdevice restart
```

{% endraw %}
