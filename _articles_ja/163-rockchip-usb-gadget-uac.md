---
title: RockchipUSBガジェットUAC:オーディオ構成、テスト、デバイス記述子
description: RockchipUSBガジェットUAC:オーディオ構成、テスト、デバイス記述子 — V1.3.1
excerpt: RockchipUSBガジェットUAC:オーディオ構成、テスト、デバイス記述子
translation_key: 163-rockchip-usb-gadget-uac
slug: 163-rockchip-usb-gadget-uac
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- UAC
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipUSBガジェットUAC:オーディオ構成、テスト、デバイス記述子

中国のRK-KF-YF-098 V1.3.1からのArmSoMのプラットホームの参照。 ソースは、MCUとLinux 4.4以降を除くRockchipをカバーします。これは、すべてのArmSoMボードの適応を確立しません。 基板、SOC、SDK/BSP、カーネルパッチ、USBインターフェイス、コーデックを確認します。 ログ/テストは、ArmSoM測定ではなく、ソース例です。ハードウェア検証は行いません。 中国語PDFのみが提供され、全ての言語は元の図を使用します。

残された源の包囲:フル/高速は12/480 MHzとして書かれています;176 kHzは1056バイトとして;132 Mbit/sとして60×24×96 kHz;SOFは128usとして期間を経ます。 これらの単位/計算は、無声取り替え点検を要求します。 Kernel-5.10のボリューム段落は、uvc_appと他の通路はuac_appと言う間言います。 Windows UAC2 機能ユニットは、実際の BSP で新しいカーネルのデフォルトに対する制限を検証します。 例では、コンフィグのリンクを削除し、USB機能を切り替え、ADBを中断する可能性はありました。 実行されたものはありません。

ソース技術面: UAC1/UAC2 サポート基本的な録音/再生; UAC1レガシーは、実際のサウンドカードを必要とし、再生のみをサポートしています。オーディオソースは15サンプルレートでのみ録画をサポートしています。 製品の用途に応じて選択します。 ボリューム/ミュートの物理デバイスボタンは、ソースで説明したSDKではサポートされていない追加のHID制御を必要としません。 開発の参照:

`Kernel/Documentation/usb/gadget-testing.txt` — 6 . HID機能

`Kernel/Documentation/ABI/testing/configfs-usb-gadget-hid`

ユニバーサルシリアルバスオーディオデバイスクラス基本オーディオデバイス向け仕様 — 8 HID 基本オーディオデバイス対応

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

## 1. . カーネル UAC の設定 {#1-kernel-uac-configuration}

### 1.1 関連カーネルコミット {#11-related-kernel-commits}

Kernel-5.10 UAC1/UAC2コードを、以下のコミットをフル機能に更新します。

```text
usb: gadget: u_audio: add uevent for ppm compensation
```

Kernel-4.4/4.19 UAC1/UAC2では、カーネルに次のパッチシリーズが含まれていることを確認します。 パッチが不在の場合、RockchipRedmineを通じて問題を報告するか、ソースドキュメントの著者に連絡してください。 パッチリスト:

```text
usb: gadget: f_uac1: set baInterfaceNr of ac_header_desc dynamically
usb: gadget: u_audio: fix dev_dbg information
usb: gadget: f_uac: fix volume control to uevent
usb: gadget: u_audio: disable eps when usb disconnect
usb: gadget: u_audio: add uevent for ppm compensation
usb: gadget: f_uac: update maxpacket in function bind
usb: gadget: f_uac: add pktsize calculating at setting playback srate
usb: gadget: f_uac: add volume and mute feature unit
UPSTREAM: usb: gadget: f_uac2: fix packet size calculation
usb: gadget: u_audio: fix the risk of strcpy out of bounds
usb: gadget: f_uac1: disable IN/OUT ep if unused
usb: gadget: u_audio: add uevent for set_alt and set_srate
FROMLIST: usb: gadget: f_uac*: Support multiple sampling rates
FROMLIST: usb: gadget: f_uac*: Reduce code duplication
FROMLIST: usb: gadget: f_uac1: Fix endpoint reading
```

### 1.2 関連構成 {#12-related-configuration}

CONFIG_USB_CONFIGFS_F_UAC1はUAC1を可能にします;CONFIG_USB_CONFIGFS_F_UAC2はUAC2を可能にします;CONFIG_USB_CONFIGFS_F_UAC1_LEGACYはUAC1の遺産を可能にします;CONFIG_USB_CONFIGFS_F_ACCは可聴周波源によって要求されます;CONFIG_USB_CONFIGFS_F_AUDIO_SRCは可聴周波源を可能にします。

### 1.3 関連文書 {#13-related-documents}

`Documentation/usb/gadget_configfs.txt`

`Documentation/usb/gadget-testing.txt`

`Documentation/ABI/testing/configfs-usb-gadget-uac1`

`Documentation/ABI/testing/configfs-usb-gadget-uac1_legacy`

`Documentation/ABI/testing/configfs-usb-gadget-uac2`

### 1.4 サポートリスト {#14-support-list}

表1-1. UAC1/UAC2 デバイスは、Rockchip上で動作します。

| 機能 | ウエベント制御 | 複数のサンプルレート | 複数のチャネル | 特徴 単位の容積 | クロック同期 |
| --- | --- | --- | --- | --- | --- |
| UAC1 | YES | YES | YES | YES | YES |
| UAC2 | YES | YES | YES | YES | YES |

[1] UEベントコントロールとは、カーネルがUACの起動/停止、サンプルレートおよびボリュームイベントをユーザスペースuac_appに送信してサウンドカードを制御することを意味します。 Ueventを参照してください。 [2] UAC2 機能ユニットの音量制御は、Windowsと互換性があります。 UAC1 で有効化し、UAC2 で無効にします。UAC の使用状況を参照してください。 [3] クロック同期は、USB ホストとオーディオデバイスクロックを同期させるために、オーディオクロックの周波数を動的に調整します。 ソースSDKでは、RV1126-Linux-4.19のみがこれをサポートし、PPM補正を参照してください。

## 2. . UAC1/UAC2 の使用とテスト {#2-uac1uac2-usage-and-tests}

### 2.1 UAC1情報 {#21-uac1-information}

USB 可聴周波クラス 1 標準(1998): ソースは、標準自体がサンプルレート制限を課さない間、最大 24 ビット/96 kHz を記述します。 クラス1は、ソースの12 MHzとして述べたUSB 1フルスピードに縛られます。 ミリ秒単位で1個ずつ、最大1023バイトのパケットが送られます。 2つのチャネル× 24ビット× 96000 Hz = 4608000ビット/秒または576バイト/ms、その限界の範囲内で。

ソースは、176 kHzなどのより高い共通率が1056バイトを必要とすること、パケットの制限を超えることを示しています。 ドライバのインストール、プラグアンドプレイ、24ビット/96 kHzの2つのチャネルをネイティブでサポートするOSXとLinuxサポートクラス1:ドライバのインストール、プラグアンドプレイなし。 Rockchip UAC1は、キャプチャと再生でUSBオーディオクラス仕様1.0を実装し、物理的なサウンドカードを必要としません。 bInterval=4 を設定します。 デフォルト:高速、再生/キャプチャ 48 KHz;各2つのチャネル;それぞれ16ビット。 [1]オーディオ 1.0は、USB 2.0を事前登録し、高速概念はありません。 強固なエンドポイントbInterval=4などの規則を強調し、特定のOSで高速化できます。 ソースは、Windows版のUAC2よりも、さまざまなプラットフォームで動作し、より優れた互換性を報告します。 [2]カーネルインターフェイスは、サンプルレート、チャネル、ビット深さを設定します。 UAC使用を参照してください。

### 2.2 UAC2情報 {#22-uac2-information}

USB オーディオ クラス 2 (2009) は、96 kHz を超える 32 ビットと共通率をさらにサポートしています。 それは源の480 MHzとして示される高速、USB 2か3.を要求します使用します 40回フルスピードで60チャンネル×24ビット×96 kHz(ソースの132 Mbit/s)を記録する。 ソースは、クラス1との再生分解制限と後方互換性を説明していません。 OSX 10.6.4 と Linux は、クラス 2 ドライバーを 2010 年中以降、最大 384 kHz をサポートしました。 マイクロソフトは、当初はUAC2を欠いていました。 4月のWindows 10アップデートは、ネイティブドライバを追加しました。 古いWindowsはサードパーティのドライバが必要です。 Rockchip UAC2は、物理サウンドカードなしでオーディオクラス2.0、キャプチャ/プレイバックを実行します。 デフォルト:高速、再生/キャプチャ 48 KHz と 2 つのチャネル。

ビット深さ:再生とキャプチャのための16ビット。 [1] ネイティブWindows UAC2のサポートは、Windows 10バージョン1703から始まります。 [2] WindowsとLinuxは、オーディオイベントに若干異なる対応し、互換性の取り扱いが必要です。 LinuxはAndroidのように動作します。 [3] Windowsは、デバイスドライバを記憶します:設定の変更後、できればデバイスを再調整する。 [4]カーネルインターフェイスは速度、チャンネル、深さを設定し、UACの使用を参照してください。

### 2.3 UACの使用 {#23-uac-usage}

RockchipUAC1/UAC2の設定と機能がほぼ同じです。互換性とプロトコルは異なります。 CONFIG_USB_CONFIGFS_F_UAC1=y を UAC1 や CONFIG_USB_CONFIGFS_F_UAC2=y に UAC2 をカーネルの defconfig に追加します。 Linux configfs: カーネル4.4/4.19 スクリプトの次の例

```text
#!/bin/sh

UAC=uac2

USB_ATTRIBUTE=0x409
USB_GROUP=rockchip
USB_SKELETON=b.1

CONFIGFS_DIR=/sys/kernel/config
USB_CONFIGFS_DIR=${CONFIGFS_DIR}/usb_gadget/${USB_GROUP}
USB_STRINGS_DIR=${USB_CONFIGFS_DIR}/strings/${USB_ATTRIBUTE}
USB_FUNCTIONS_DIR=${USB_CONFIGFS_DIR}/functions
USB_CONFIGS_DIR=${USB_CONFIGFS_DIR}/configs/${USB_SKELETON}

function_init()
{
    mkdir ${USB_FUNCTIONS_DIR}/${UAC}.gs0
}

configfs_init()
{
    echo "Debug: configfs_init"
    mkdir /dev/usb-ffs

    mount -t configfs none ${CONFIGFS_DIR}
    mkdir ${USB_CONFIGFS_DIR} -m 0770
    echo 0x2207 > ${USB_CONFIGFS_DIR}/idVendor
    echo 0x0310 > ${USB_CONFIGFS_DIR}/bcdDevice
    echo 0x0200 > ${USB_CONFIGFS_DIR}/bcdUSB
    mkdir ${USB_STRINGS_DIR}   -m 0770
    SERIAL=`cat /proc/cpuinfo | grep Serial | awk '{print $3}'`
    if [ -z $SERIAL ];then
        SERIAL=0123456789ABCDEF
    fi
    echo $SERIAL > ${USB_STRINGS_DIR}/serialnumber
    echo "rockchip"  > ${USB_STRINGS_DIR}/manufacturer
    echo "uac-test"  > ${USB_STRINGS_DIR}/product

    function_init

    mkdir ${USB_CONFIGS_DIR}  -m 0770
    mkdir ${USB_CONFIGS_DIR}/strings/${USB_ATTRIBUTE}  -m 0770
}

parameter_init()
{
    if [ "$UAC" == "uac2" ]; then
        CONFIG_STRING=uac2
        echo "parameter_init ${CONFIG_STRING}"
    elif [ "$UAC" == "uac1" ];then
        CONFIG_STRING=uac1
        echo "parameter_init ${CONFIG_STRING}"
    else
        echo "parameter_init ${UAC} is invalid"
    fi
}

config_init()
{
    UAC_GS0=${USB_FUNCTIONS_DIR}/$1.gs0
    echo 3 > ${UAC_GS0}/p_chmask
    echo 2 > ${UAC_GS0}/p_ssize
    echo 8000,16000,44100,48000 > ${UAC_GS0}/p_srate
    echo ${FU} > ${UAC_GS0}/p_feature_unit
    echo 3 > ${UAC_GS0}/c_chmask
    echo 2 > ${UAC_GS0}/c_ssize
    echo 8000,16000,44100,48000 > ${UAC_GS0}/c_srate
    echo ${FU} > ${UAC_GS0}/c_feature_unit
}

syslink_function()
{
    ln -s ${USB_FUNCTIONS_DIR}/$1 ${USB_CONFIGS_DIR}/f${USB_FUNCTIONS_CNT}
    let USB_FUNCTIONS_CNT=USB_FUNCTIONS_CNT+1
}

bind_functions()
{
    USB_FUNCTIONS_CNT=1

    if [ "$UAC" == "uac2" ]; then
        syslink_function uac2.gs0
    elif [ "$UAC" == "uac1" ];then
        syslink_function uac1.gs0
    else
        echo "parameter_init ${UAC} is invalid"
    fi

    echo ${CONFIG_STRING} > ${USB_CONFIGS_DIR}/strings/${USB_ATTRIBUTE}/configuration
}

program_kill()
{
    P_PID=`ps | grep $1 | grep -v grep | awk '{print $1}'`
    test -z ${P_PID} || kill -9 ${P_PID}
}

usb_device_stop()
{
    echo "none" > ${USB_CONFIGFS_DIR}/UDC
    program_kill adbd
    program_kill mtp-server
    ls ${USB_CONFIGS_DIR} | grep f[0-9] | xargs -I {} rm ${USB_CONFIGS_DIR}/{}
}

case "$1" in
start)
    echo "usb_config in $1"
    DIR=$(cd `dirname $0`; pwd)
    parameter_init
    if [ -z $CONFIG_STRING ]; then
        echo "$0: no function be selected"
        exit 0
    fi
    test -d ${USB_CONFIGFS_DIR} || configfs_init
    echo 0x0019 > ${USB_CONFIGFS_DIR}/idProduct
    config_init
    bind_functions
    sleep 1
    UDC=`ls /sys/class/udc/| awk '{print $1}'`
    echo $UDC > ${USB_CONFIGFS_DIR}/UDC
    ;;
stop)
    usb_device_stop
    ;;
restart|reload)
    # Do restart usb by udev
    echo "USB_FORCE_CHANGED" >> /tmp/.usb_config
    usb_device_stop
    sleep 1
    $0 start
    # Don't forget to clear "USB_FORCE_CHANGED"
    sed -i "/USB_FORCE_CHANGED/d" /tmp/.usb_config
    ;;
*)
    echo "Usage: $0 {start|stop|restart}"
    exit 1
esac

exit 0
```

[1] uac.sh を再起動して UAC1/UAC2 に切り替えます。 [2] ${UAC} は UAC1 または UAC2 を選択します。 [3] 別の USB 機能 ID と衝突することなく、製品のための idProduct を定義します。 [4] Windows はデバイス ドライバーをキャッシュします。設定を変更した後、ドライバを赤切替えます。 Kernel-5.10は /oem/usr/bin/usb_config.sh で設定を統合します。

```text
[...]

uac1_device_config()
{
  UAC=$1
  mkdir ${USB_FUNCTIONS_DIR}/${UAC}.gs0
  UAC_GS0=${USB_FUNCTIONS_DIR}/${UAC}.gs0
  echo 3 > ${UAC_GS0}/p_chmask
  echo 2 > ${UAC_GS0}/p_ssize
  echo 1 > ${UAC_GS0}/p_mute_present
  echo 1 > ${UAC_GS0}/p_volume_present
  echo -5120 > ${UAC_GS0}/p_volume_min #-20db min must > -96db
  echo 8000,16000,44100,48000 > ${UAC_GS0}/p_srate

  echo 3 > ${UAC_GS0}/c_chmask
  echo 2 > ${UAC_GS0}/c_ssize
  echo 4 > ${UAC_GS0}/req_number
  echo 1 > ${UAC_GS0}/c_mute_present
  echo 1 > ${UAC_GS0}/c_volume_present
  echo -3200 > ${UAC_GS0}/c_volume_min #-12.5db
  echo 0 > ${UAC_GS0}/c_volume_max   #0db
  echo 32 > ${UAC_GS0}/c_volume_res #0.125db
  echo 8000,16000,44100,48000 > ${UAC_GS0}/c_srate

  ln -s ${UAC_GS0} ${USB_CONFIGS_DIR}/f2
}
uac2_device_config()
{
  UAC=$1
  mkdir ${USB_FUNCTIONS_DIR}/${UAC}.gs0
  UAC_GS0=${USB_FUNCTIONS_DIR}/${UAC}.gs0
  echo 3 > ${UAC_GS0}/p_chmask
  echo 2 > ${UAC_GS0}/p_ssize
  echo 1 > ${UAC_GS0}/p_mute_present
  echo 1 > ${UAC_GS0}/p_volume_present
  echo -5120 > ${UAC_GS0}/p_volume_min #-20db min must > -96db
  echo 8000,16000,44100,48000 > ${UAC_GS0}/p_srate

  echo 3 > ${UAC_GS0}/c_chmask
  echo 2 > ${UAC_GS0}/c_ssize
  echo 4 > ${UAC_GS0}/req_number
  echo 1 > ${UAC_GS0}/c_mute_present
  echo 1 > ${UAC_GS0}/c_volume_present
  echo -3200 > ${UAC_GS0}/c_volume_min #-12.5db
  echo 0 > ${UAC_GS0}/c_volume_max   #0db
  echo 32 > ${UAC_GS0}/c_volume_res #0.125db
  echo 8000,16000,44100,48000 > ${UAC_GS0}/c_srate

  ln -s ${UAC_GS0} ${USB_CONFIGS_DIR}/f2
}

[...]
```

#### 2.3.1 変数 {#231-parameters}

Kernel-4.4/4.19 UAC1/UAC2 関数ディレクトリは、これらのパラメータインタフェースを明示します。

```text
[root@RV1126_RV1109:/sys/kernel/config/usb_gadget/rockchip/functions/uac1.gs0]# ls
c_chmask        c_srate  p_chmask        p_srate  req_number
c_feature_unit  c_ssize  p_feature_unit  p_ssize
```

c は、ホストの再生に対応する USB の仮想サウンドカードをキャプチャすることを意味します。 p は、ホスト録画に対応するバーチャルカードの再生を意味します。 これらは独立しています。 サンプルレート: p_srate/c_srate デフォルトで単一の 48000 レート; 複数のレートはコンマ区切り、例えば。 `echo 8000,16000,44100,48000 > ${UAC_GS0}/c_srate`. の特長 チャンネル: c_chmask/p_chmask デフォルト 3 (ステレオ); 複数のチャネルまたは方向を不満させるサポート. 再生せずに5.1の録音デバイスの場合:`echo 0x3F > p_chmask`、その後`echo 0 > c_chmask`。 ビット深さ: p_ssize/c_ssize デフォルトで 2 バイト(16 ビット)。 ボリューム: c_feature_unit / p_feature_unit デフォルトで0(オフ)。 1を書くと制御が有効になります。

UAC2の特徴の単位の容積制御はWindowsと互換性がありません、従ってUAC1のためにそれを可能にし、UAC2のためにそれを無効にします。 req_numberはUACのドライバーがUSBのコントローラーに送信する緩衝の数です。 USB は、非整形デバイスが準備されていないデータがある場合に、データパケットを許可しませんが、macOS はこの動作と互換性がありません。 高CPU負荷で、req_number を増加させ、バッファリングとOSの互換性を高めます。 Kernel-5.10 関数ディレクトリは、次の通り 4.4/4.19 と異なる:

```text
#ls /sys/kernel/config/usb_gadget/rockchip/functions/uac1.gs0/
c_chmask          p_ssize           p_volume_max      c_volume_max
c_srate           req_number        p_volume_res      c_volume_res
c_ssize           p_mute_present    c_mute_present    function_name
p_chmask          p_volume_present  c_volume_present
p_srate           p_volume_min      c_volume_min
```

ボリューム/ミュートにより、c_feature_unit/p_feature_unitからp_mute_present/p_volume_presentおよびc_mute_present/c_volume_presentにノードが変更可能になります。 カーネルはデフォルトでボリューム/ミュートを有効にします。SDK uac_appはデフォルトでは制御しません。 MIN_DB/MAX_DB/RES_DB は-100 dB/0 dB/1 dB に変わります。 ノードp_volume_max/p_volume_min/p_volume_resおよびc_volume_max/c_volume_min/c_volume_resはプロダクト彼らのコーデックに値を合わせます。 [1] uac_appを合わせればPCのスライダーはより線形に出力されるコーデックを制御します; ウィンドウズ オーディオ・テーパーのボリュームコントロールを参照してください。 [2] デバイスは、列挙中に MIN_DB/MAX_DB を報告します。 PC は、スライダー 0/100 をそれらのエンドポイントにマップします。

#### 2.3.2 植生 {#232-uevent}

正確な音声起動/停止、複数のサンプルレートとボリュームコントロールでは、ユーザスペース uac_app はカーネルイベントを受信し、応答しなければなりません。 Uevents はユーザスペースを通知します。uac ノードを監視し、キーの文字列を抽出します。 開始/停止:

```text
g_audio_work: sent uac uevent USB_STATE=SET_INTERFACE STREAM_DIRECTION=IN STREAM_STATE=OFF
g_audio_work: sent uac uevent USB_STATE=SET_INTERFACE STREAM_DIRECTION=OUT STREAM_STATE=ON
```

多数のサンプル率:

```text
g_audio_work: sent uac uevent USB_STATE=SET_SAMPLE_RATE STREAM_DIRECTION=OUT SAMPLE_RATE=44100
```

ボリューム/メートル:

```text
g_audio_work: sent uac uevent USB_STATE=SET_VOLUME STREAM_DIRECTION=IN VOLUME=-1154
g_audio_work: sent uac uevent USB_STATE=SET_VOLUME STREAM_DIRECTION=IN VOLUME=-350
g_audio_work: sent uac uevent USB_STATE=SET_VOLUME STREAM_DIRECTION=IN VOLUME=0
g_audio_work: sent uac uevent USB_STATE=SET_VOLUME STREAM_DIRECTION=IN VOLUME=1739
g_audio_work: sent uac uevent USB_STATE=SET_VOLUME STREAM_DIRECTION=IN VOLUME=2612
```

[1] ホストの録音を意味します。出力はホストの再生を意味します。 [2] Kernel-4.4/4.19 UAC1/UAC2は、生のPCのボリュームコントロール値をパーセンテージに変換し、ueventによってuac_appに報告します。 [3] Kernel-5.10は、生のPC値を直接報告します。 uvc_app(ソースのスペル)は、次の式を使用して、コーデックdB値に変換する必要があります。

```text
// volume control 与 db 的转换公式
#define VOLUME_USB_TO_DB(v_usb) (v_usb <= 0x7FFF) ? v_usb : (-(((rt_int16_t)0xFFFF - v_usb) + 1))

// uac_app 将 db 转化为⾳量的⽅法
P：百分⽐；a：当前⾳量分⻉值；m：最⼤⾳量分⻉值
P = 10 ^ [(a - m)/10]
a = 10 * lg(P) + m
```

#### 2.3.3 PPM補償 {#233-ppm-compensation}

USB タイミングはホストから来る。コーデックのタイミングは装置から来ます。 独立時計は、定期的なALSAアンダーラン/オーバーランメッセージとして見られる失われたオーディオデータを引き起こします。 PPM 補正は、ホスト SOF パケットがすべて送信されるのを比較します。 128us (ソース値) システム時間で、 PPM の間隔を計算し、 uevent を通して報告します。

```text
g_audio_work: sent uac uevent USB_STATE=SET_AUDIO_CLK PPM=12
g_audio_work: sent uac uevent USB_STATE=SET_AUDIO_CLK PPM=-1
```

USB接続時にPPMを継続的に計算します。 Userspace は、uevent 値のリスニングを行い、そのインターフェースを通じてコーデッククロックを調整します。 推定値は、時間とともに安定し、通常10分後に新しいPMM値が報告されていない。 USB の切断は、SOF カウントを再起動します。 PPM は 0 に戻り、新しい値にセットします。 厳重なリアルタイム要件のないアプリケーションは、補償レポートを無視する場合があります。

#### 2.3.4 互換性 {#234-compatibility}

Windows の UAC2 では、c_feature_unit と p_feature_unit を 0 に設定することでボリュームコントロールを無効にします。それ以外の場合は、Windows は正しく UAC2 ドライバを読み込むことができません。 表2-1:UACボリュームコントロールのホストシステムサポート

|  | ウィンドウズ10 | Linux(ubuntu) の | マックオース |
| --- | --- | --- | --- |
| UAC1 | サポートされています | サポートされていません | サポートされています |
| UAC2 | ドライバーの故障 | サポートされていません | サポートされています |

### 2.4 UACテスト {#24-uac-tests}

UAC1 と UAC2 は、同一のテスト手順を使用します。 UAC1 は例です。 成功した構成の後で、USBをPCに接続して下さい。 図2-1(Windows)、2-2(Ubuntu出力)、2-3(Ubuntu入力)に示すようにUSBオーディオを認識する必要があります。

![ソースコード — PDF p16](/docs/rockchip-usb-gadget-uac/assets/cn-p016-figure-01.webp)

図2-1. Windows USB の可聴周波クラス 1.

![ソースコード — PDF p17](/assets/localized/figures/en/8903b8389a72e376f41b.webp)

図2-2. Ubuntu USB オーディオ クラス 1 出力。

![ソースコード — PDF p17](/assets/localized/figures/en/9b5367fec920c54b5cf8.webp)

図2〜3〜3 Ubuntu USB オーディオ クラス 1 入力。 RK3308 UARTは、次の通り、UAC1の列挙を成功させました。

```text
dwc2 ff400000.usb: new device is high-speed
dwc2 ff400000.usb: new address 19
android_work: sent uevent USB_STATE=CONNECTED
configfs-gadget gadget: high-speed config #1: b
android_work: sent uevent USB_STATE=CONFIGURED
```

音符のUAC1情報を見極めます。 この例では、再生ノードpcmC2D0pとノードpcmC2D0cを格納したカード2(UAC1Gadget)です。

```text
# cat /proc/asound/cards
 0 [rockchiprk3308v]: rockchip_rk3308 - rockchip,rk3308-vad
                      rockchip,rk3308-vad
 1 [rockchiprk3308p]: rockchip_rk3308 - rockchip,rk3308-pcm
                      rockchip,rk3308-pcm
 2 [UAC1Gadget     ]: UAC1_Gadget - UAC1_Gadget
                      UAC1_Gadget 0
 7 [Loopback       ]: Loopback - Loopback
                      Loopback 1

# ls -lh /proc/asound/card2
-r--r--r--    1 root     root           0 Dec 31 19:14 id
dr-xr-xr-x    3 root     root           0 Dec 31 19:14 pcm0c
dr-xr-xr-x    3 root     root           0 Dec 31 19:14 pcm0p

# ls /dev/snd/
controlC0  controlC7  pcmC1D0c   pcmC2D0p   pcmC7D1c
controlC1  pcmC0D0c   pcmC1D0p   pcmC7D0c   pcmC7D1p
controlC2  pcmC0D0p   pcmC2D0c   pcmC7D0p   timer
```

#### 2.4.1 Windows UACテスト {#241-windows-uac-tests}

Windows の健全な設定を開け、図2-4 のように出力および入出力/マイクロフォンとして USB 可聴周波を、選ぶ。

![ソースコード — PDF p19](/assets/localized/figures/en/4a960f1f9c8be3d48c89.webp)

図2-4. Windows のオーディオ設定。 Windows UAC1の再生をテストするために、RK3308 UARTを使用して次のコマンドを実行します。

```text
arecord -f dat -t wav -r 48000 -c 2 -D hw:2,0 | aplay -f dat -r 48000 -c 2 -D hw:0,0
```

Card2(USB Audio)のコマンドレコードを、ローカルカード0で再生します。 Windowsで音楽を再生する。 RK3308はリアルタイムで出力します。 Windows UAC1の録音テストのために、ADBの押しか iscordを使用して再生可能な音声を準備して下さい:48のKHz、2つのチャネル、16ビット。

例えば、test.wav を保存するために、RK3308 UART を経由して実行します。

```text
arecord -f dat -t wav -r 48000 -c 2 -D hw:2,0 /tmp/test.wav
```

test.wav を保存した後、UAC1 の録画コマンドを実行します。

```text
aplay /tmp/test.wav -c 2 -r 48000 -D hw:2,0
```

その後、内蔵のWindowsボイスレコーダーを使用して、図2-5のように録画を保存します。

![ソースコード — PDF p20](/assets/localized/figures/en/97b25989ff7244d475c7.webp)

図2-5. Windows の音声レコーダー。 あるいは、録音をリアルタイムで監視します。サウンド設定→サウンドコントロールパネル→録画→プロパティ→リスニング→聴取→聴取→聴取→再生スピーカーを選択して下さい。 図6～2～7を参照。

![ソースコード — PDF p21](/docs/rockchip-usb-gadget-uac/assets/cn-p021-figure-01.webp)

図2-6. Windowsの録音のモニター、ステップ1。

![ソースコード — PDF p22](/docs/rockchip-usb-gadget-uac/assets/cn-p022-figure-01.webp)

図2-7. Windowsの録音のモニター、ステップ2。

#### 2.4.2 Ubuntu UACテスト {#242-ubuntu-uac-tests}

Ubuntu のサウンド設定を開き、出力と入力/マイクの両方で USB オーディオを選択します。 図 2-8 と 2-9 を参照してください。

![ソースコード — PDF p23](/assets/localized/figures/en/8903b8389a72e376f41b.webp)

図2-8. Ubuntu のオーディオ出力設定。

![ソースコード — PDF p23](/assets/localized/figures/en/9b5367fec920c54b5cf8.webp)

図2-9. Ubuntu のオーディオ入力設定。 UAC1の再生をテストするには、このコマンドをRK3308 UARTで実行します。

```text
arecord -f dat -t wav -r 48000 -c 2 -D hw:2,0 | aplay -f dat -r 48000 -c 2 -D hw:0,0
```

コマンドレコードカード2(USBオーディオ)とローカルカード0を介して再生します。 Ubuntu と RK3308 で音楽を再生すると、リアルタイムで出力されます。 録音には、再生可能な48キロヘルツ、2チャンネル、ADBプッシュまたは iscordを使用して16ビットオーディオを用意します。 例: 保存テスト.wav と iscord を RK3308 UART で行います。

```text
arecord -f dat -t wav -r 48000 -c 2 -D hw:2,0 /tmp/test.wav
```

test.wav を保存した後、UAC1 の録画コマンドを実行します。

```text
aplay /tmp/test.wav -c 2 -r 48000 -D hw:2,0
```

コマンドを実行した後、テストの余計な状態などのUbuntuレコーダーを開きます。 余分を取付けて下さい:

```text
sudo apt install audacity
```

図2-10は、audacity録画インターフェースを表示します。

![ソースコード — PDF p24](/docs/rockchip-usb-gadget-uac/assets/cn-p024-figure-01.webp)

図2-10. Ubuntuの無機性。

## 3. . UAC1 のレガシーの使用およびテスト {#3-uac1-legacy-usage-and-tests}

### 3.1 UAC1のレガシーの使用 {#31-uac1-legacy-usage}

デフォルト変数意味: audio_buf_sizeは可聴周波緩衝サイズ、48000です; fn_capはPCM `/dev/snd/pcmC0D0c`を捕獲します; fn_cntlは制御装置`/dev/snd/controlC0`です; fn_playは再生PCM `/dev/snd/pcmC0D0p`です; req_buf_sizeはISOの出力要求の緩衝サイズ、200です; req_countはISOの要求の計算です、 256. の

Rockchip UAC1 LegacyはAudio Class 1.0を実装していますが、再生のみをサポートし、物理的なサウンドカード、デフォルト/dev/snd/pcmC0D0pが必要です。 デフォルト: 高速、再生 48 KHz (設定不可)、2 つのチャネル(設定不可)、16 ビット。 カーネルの defconfig に CONFIG_USB_CONFIGFS_F_UAC1_LEGACY=y を追加します。 RK3308 EVBの設定例:

```text
mount -t configfs none /sys/kernel/config
mkdir /sys/kernel/config/usb_gadget/rockchip  -m 0770
echo 0x2207 > /sys/kernel/config/usb_gadget/rockchip/idVendor
echo 0x0019 > /sys/kernel/config/usb_gadget/rockchip/idProduct
echo 0x0100 > /sys/kernel/config/usb_gadget/rockchip/bcdDevice
mkdir /sys/kernel/config/usb_gadget/rockchip/strings/0x409   -m 0770
echo "0123456789ABCDEF" > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/serialnumber
echo "rockchip"  > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/manufacturer
echo "USB Audio Device"  > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/product
mkdir /sys/kernel/config/usb_gadget/rockchip/configs/b.1  -m 0770
mkdir /sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409  -m 0770
echo 500 > /sys/kernel/config/usb_gadget/rockchip/configs/b.1/MaxPower
echo "uac1" > /sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409/configuration
mkdir /sys/kernel/config/usb_gadget/rockchip/functions/uac1_legacy.gs0
ln -s /sys/kernel/config/usb_gadget/rockchip/functions/uac1_legacy.gs0
/sys/kernel/config/usb_gadget/rockchip/configs/b.1/uac1_legacy.gs0
echo ff400000.usb > /sys/kernel/config/usb_gadget/rockchip/UDC
```

ADB セットアップスクリプトが RK3308 起動時に実行されると、上記の設定は失敗します。 デバッグ中に、UAC1 Legacy を以下のコマンドで手動で設定します。 最終製品については、要件に応じてADBとUAC1レガシースクリプトを統合します。

```text
rm -rf /sys/kernel/config/usb_gadget/rockchip/configs/b.1/ffs.adb

mkdir /sys/kernel/config/usb_gadget/rockchip/functions/uac1_legacy.gs0
echo 0x0019 > /sys/kernel/config/usb_gadget/rockchip/idProduct
echo 0x0100 > /sys/kernel/config/usb_gadget/rockchip/bcdDevice
echo "USB Audio Device" > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/product
echo "uac1" > /sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409/configuration
cd /sys/kernel/config/usb_gadget/rockchip/configs/b.1
ln -s ../../functions/uac1_legacy.gs0

echo ff400000.usb > ../../UDC
```

idProductは製品定義が行われるかもしれませんが、他のUSB機能と衝突してはならない。 UDCは、/sys/class/udc/ の下のコントローラー名です。 Windows はドライバーをキャッシュします。設定が変更した後、ドライバを赤切ってアンインストールします。 セットアップが成功したら、USBをPCに接続します。図3-1でUSBオーディオを認識します。

![ソースコード — PDF p26](/assets/localized/figures/en/933f41a67e7fbefdd890.webp)

図3-1. Windows USB の可聴周波クラス 1 の足場。 RK3308 UARTの成功の列挙のログ:

```text
configfs-gadget gadget: Hardware params: access 3, format 2, channels 2, rate 48000
dwc2 ff400000.usb: bound driver configfs-gadget
dwc2 ff400000.usb: new device is high-speed
dwc2 ff400000.usb: new address 25
android_work: sent uevent USB_STATE=CONNECTED
configfs-gadget gadget: high-speed config #1: b
android_work: sent uevent USB_STATE=CONFIGURED
```

UAC1 Legacyは、これらの設定インターフェイスを公開します。 変更は動的に適用されず、UAC設定スクリプトで実行する必要があります。

```text
# ls -lh /sys/kernel/config/usb_gadget/g1/functions/uac1_legacy.gs0/
-rw-r--r--    1 root     root        4.0K Dec 31 19:08 audio_buf_size
-rw-r--r--    1 root     root        4.0K Dec 31 19:08 fn_cap
-rw-r--r--    1 root     root        4.0K Dec 31 19:08 fn_cntl
-rw-r--r--    1 root     root        4.0K Dec 31 19:08 fn_play
-rw-r--r--    1 root     root        4.0K Dec 31 19:08 req_buf_size
-rw-r--r--    1 root     root        4.0K Dec 31 19:08 req_count

audio_buf_size - audio buffer size 默认设置为 48000
fn_cap - capture pcm device file name 默认设置为 /dev/snd/pcmC0D0c
fn_cntl - control device file name 默认设置为 /dev/snd/controlC0
fn_play - playback pcm device file name 默认设置为 /dev/snd/pcmC0D0p
req_buf_size - ISO OUT endpoint request buffer size 默认设置为 200
req_count - ISO OUT endpoint request count 默认设置为 256
```

UAC1 Legacyは、RK3308上で対応するサウンドカードデバイスノードを作成していません。

### 3.2 UAC1レガシーテスト {#32-uac1-legacy-tests}

PC 再生設定では、Windows または Ubuntu UAC テストセクションを参照してください。 RK3308では、USB接続後、UAC1レガシーはローカルカード0を自動再生するために開いています。

## 4. . 音声ソースの使用とテスト {#4-audio-source-usage-and-tests}

### 4.1 音声ソースの使用 {#41-audio-source-usage}

Rockchip Audio Sourceは、オーディオクラス1.0を実装していますが、録音のみをサポートしています。 デフォルト:高速;再生速度44.1キロヘルツ、PCによって動的に構成可能次の15レートで。

```text
8000, 11025, 16000, 22050, 24000,
32000, 40000, 44100, 48000, 56000,
64000, 72000, 80000, 88200, 96000,
```

再生バックには2つのチャンネル(設定不可)と16ビットの深さがあります。 オーディオソースで必要な CONFIG_USB_CONFIGFS_F_ACC=y と、カーネルの defconfig に CONFIG_USB_CONFIGFS_F_AUDIO_SRC=y を追加。

RK3308 EVB オーディオソース構成例:

```text
mount -t configfs none /sys/kernel/config
mkdir /sys/kernel/config/usb_gadget/rockchip  -m 0770
echo 0x2207 > /sys/kernel/config/usb_gadget/rockchip/idVendor
echo 0x0019 > /sys/kernel/config/usb_gadget/rockchip/idProduct
mkdir /sys/kernel/config/usb_gadget/rockchip/strings/0x409   -m 0770
echo "0123456789ABCDEF" > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/serialnumber
echo "rockchip"  > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/manufacturer
echo "USB Audio Device"  > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/product
mkdir /sys/kernel/config/usb_gadget/rockchip/configs/b.1  -m 0770
mkdir /sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409  -m 0770
echo 500 > /sys/kernel/config/usb_gadget/rockchip/configs/b.1/MaxPower
echo "audio" >
/sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409/configuration
mkdir /sys/kernel/config/usb_gadget/rockchip/functions/audio_source.gs0
ln -s /sys/kernel/config/usb_gadget/rockchip/functions/audio_source.gs0
/sys/kernel/config/usb_gadget/rockchip/configs/b.1/audio_source.gs0
echo ff400000.usb > /sys/kernel/config/usb_gadget/rockchip/UDC
```

RK3308が自動的にADB設定スクリプトを起動すると、上記の設定は失敗します。 デバッグのために、以下のコマンドで手動でAudio Sourceを設定してください。 ADBとAudio Sourceスクリプトを最終製品に適切に統合します。

```text
rm -rf /sys/kernel/config/usb_gadget/rockchip/configs/b.1/ffs.adb

mkdir /sys/kernel/config/usb_gadget/rockchip/functions/audio_source.gs0
echo 0x0019 > /sys/kernel/config/usb_gadget/rockchip/idProduct
echo 0x0100 > /sys/kernel/config/usb_gadget/rockchip/bcdDevice
echo "USB Audio Device" > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/product
echo "audio" >
/sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409/configuration
cd /sys/kernel/config/usb_gadget/rockchip/configs/b.1
ln -s ../../functions/audio_source.gs0

echo ff400000.usb > ../../UDC
```

idProductは、他のUSB機能と競合することなく製品定義できます。 UDCは、/sys/class/udc/ の下のコントローラー名です。 変更後、キャッシュされたWindowsドライバをデバイスを再検出します。 設定したら、USB:PCは図4-1と4-2でUSBオーディオを認識します。

![ソースコード — PDF p29](/assets/localized/figures/en/10c0cbab7993c3feab93.webp)

図4-1. Windows USB の可聴周波源。

![ソースコード — PDF p29](/assets/localized/figures/en/bf61213d8eeb72db6d65.webp)

図4-2. Ubuntu USBオーディオソース。 通常のオーディオソース列挙のRK3308 UARTログ:

```text
dwc2 ff400000.usb: new device is high-speed
dwc2 ff400000.usb: new address 23
android_work: sent uevent USB_STATE=CONNECTED
configfs-gadget gadget: high-speed config #1: b
android_work: sent uevent USB_STATE=CONFIGURED
```

オーディオソースは、構成可能なカーネルインターフェイスを明示しません。 次のように情報をチェックします。例は、再生ノードpcmC2D0pのみで、カード2(オーディオソース)です。

```text
# cat /proc/asound/cards
 0 [rockchiprk3308v]: rockchip_rk3308 - rockchip,rk3308-vad
                      rockchip,rk3308-vad
 1 [rockchiprk3308p]: rockchip_rk3308 - rockchip,rk3308-pcm
                      rockchip,rk3308-pcm
 2 [audiosource    ]: audio_source - audio_source
                      USB accessory audio source
 7 [Loopback       ]: Loopback - Loopback
                      Loopback 1

# ls -lh /proc/asound/card2
-r--r--r--    1 root     root           0 Dec 31 19:06 id
dr-xr-xr-x    3 root     root           0 Dec 31 19:06 pcm0p

# ls /dev/snd/
controlC0  controlC2  pcmC0D0c   pcmC1D0c   pcmC2D0p   pcmC7D0p   pcmC7D1p
controlC1  controlC7  pcmC0D0p   pcmC1D0p   pcmC7D0c   pcmC7D1c   timer
```

### 4.2 音声ソーステスト {#42-audio-source-tests}

音声ソースの録音には、Windows または Ubuntu の録画設定を先に記述します。 RK3308テストコマンド、デフォルト44.1KHzを仮定します。

```text
aplay /tmp/test.wav -r 44100 -c 2 -D hw:2,0
```

test.wav は、録画と同じサンプルレートを持っている必要があります。そうしないとノイズやサイレンスが生じることがあります。 パソコンは、15のレートで動的に選択できます。 サウンド設定 → サウンドコントロールパネル → 録画 → プロパティ → アドバンスト、速度(図4-3)を選択します。

![ソースコード — PDF p31](/docs/rockchip-usb-gadget-uac/assets/cn-p031-figure-01.webp)

図4-3. Windows USB オーディオ ソースの設定。

## 5. .. UAC1のレガシーおよび可聴周波源の合成の使用およびテスト {#5-uac1-legacy-and-audio-source-composite-usage-and-tests}

### 5.1 複合デバイスの使用 {#51-composite-device-usage}

UAC1のレガシーおよび可聴周波源は録音およびプレーバックが付いている1つの合成USB装置を形作ることができます。 CONFIG_USB_CONFIGFS_F_UAC1_LEGACY=y、CONFIG_USB_CONFIGFS_F_ACC=y(Audio Source dependency)、CONFIG_USB_CONFIGFS_F_AUDIO_SRC=y をカーネルのデフコンフィグに追加します。 また、別途support_uac1_legacy_and_audio_source.patchを適用します。 例 RK3308 EVB 複合設定:

```text
mount -t configfs none /sys/kernel/config
mkdir /sys/kernel/config/usb_gadget/rockchip  -m 0770
echo 0x2207 > /sys/kernel/config/usb_gadget/rockchip/idVendor
echo 0x0019 > /sys/kernel/config/usb_gadget/rockchip/idProduct
echo 0x0100 > /sys/kernel/config/usb_gadget/rockchip/bcdDevice
mkdir /sys/kernel/config/usb_gadget/rockchip/strings/0x409   -m 0770
echo "0123456789ABCDEF" > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/serialnumber
echo "rockchip"  > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/manufacturer
echo "USB Audio Device"  > /sys/kernel/config/usb_gadget/rockchip/strings/0x409/product
mkdir /sys/kernel/config/usb_gadget/rockchip/configs/b.1  -m 0770
mkdir /sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409  -m 0770
echo 500 > /sys/kernel/config/usb_gadget/rockchip/configs/b.1/MaxPower
echo "uac1" > /sys/kernel/config/usb_gadget/rockchip/configs/b.1/strings/0x409/configuration
mkdir /sys/kernel/config/usb_gadget/rockchip/functions/uac1_legacy.gs0
ln -s /sys/kernel/config/usb_gadget/rockchip/functions/uac1_legacy.gs0
/sys/kernel/config/usb_gadget/rockchip/configs/b.1/uac1_legacy.gs0
mkdir /sys/kernel/config/usb_gadget/rockchip/functions/audio_source.gs0
ln -s /sys/kernel/config/usb_gadget/rockchip/functions/audio_source.gs0
/sys/kernel/config/usb_gadget/rockchip/configs/b.1/audio_source.gs0
echo ff400000.usb > /sys/kernel/config/usb_gadget/rockchip/UDC
```

他の設定とデバッグ方法については、UAC1 Legacy の使用法と音声ソースの使用を参照してください。

### 5.2 コンポジットデバイステスト {#52-composite-device-tests}

UAC1の足場テストおよび可聴周波源テストを見て下さい。

## 6. .. リファレンス {#6-references}

USB-IF から USB プロトコル:

- ユニバーサルシリアルバス仕様、改訂2.0
- ユニバーサルシリアルバスオーディオデバイスクラス 基本オーディオデバイス向け仕様
- ユニバーサルシリアルバスデバイスクラス オーディオデバイス、リリース1.0の定義
- ユニバーサルシリアルバスデバイスクラス オーディオデバイス、リリース2.0の定義
- 音声データフォーマット(USBオーディオデータフォーマット)のユニバーサルシリアルバスデバイスクラス定義
- ターミナルタイプ(USBオーディオターミナルタイプ)のユニバーサルシリアルバスデバイスクラス定義

その他の参考文献:

- ウェルテンパーコンピューター(コンピュータオーディオ入門) — USB
- Windows USB の可聴周波 2.0 のドライバー
- Windows の可聴周波先を細くされた容積制御

## 7. . 付録A:UAC1装置記述子 {#7-appendix-a-uac1-device-descriptor}

```text
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0
  bDeviceProtocol         0
  bMaxPacketSize0        64
  idVendor           0x2207
  idProduct          0x0019
  bcdDevice            1.00
  iManufacturer           1 rockchip
  iProduct                2 USB Audio Device
  iSerial                 3 0123456789ABCDEF
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength          174
    bNumInterfaces          3
    bConfigurationValue     1
    iConfiguration          4 audio
    bmAttributes         0x80
      (Bus Powered)
    MaxPower              500mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass         1 Audio
      bInterfaceSubClass      1 Control Device
      bInterfaceProtocol      0
      iInterface              5 AC Interface
      AudioControl Interface Descriptor:
        bLength                10
        bDescriptorType        36
        bDescriptorSubtype      1 (HEADER)
        bcdADC               1.00
        wTotalLength           52
        bInCollection           2
        baInterfaceNr( 0)       1
        baInterfaceNr( 1)       2
      AudioControl Interface Descriptor:
        bLength                12
        bDescriptorType        36
        bDescriptorSubtype      2 (INPUT_TERMINAL)
        bTerminalID             1
        wTerminalType      0x0101 USB Streaming
        bAssocTerminal          0
        bNrChannels             2
        wChannelConfig     0x0003
          Left Front (L)
          Right Front (R)
        iChannelNames           7 Playback Channels
        iTerminal               6 Playback Input terminal
      AudioControl Interface Descriptor:
        bLength                 9
        bDescriptorType        36
        bDescriptorSubtype      3 (OUTPUT_TERMINAL)
        bTerminalID             2
        wTerminalType      0x0301 Speaker
        bAssocTerminal          0
        bSourceID               1
        iTerminal               8 Playback Output terminal
      AudioControl Interface Descriptor:
        bLength                12
        bDescriptorType        36
        bDescriptorSubtype      2 (INPUT_TERMINAL)
        bTerminalID             3
        wTerminalType      0x0201 Microphone
        bAssocTerminal          0
        bNrChannels             2
        wChannelConfig     0x0003
          Left Front (L)
          Right Front (R)
        iChannelNames          10 Capture Channels
        iTerminal               9 Capture Input terminal
      AudioControl Interface Descriptor:
        bLength                 9
        bDescriptorType        36
        bDescriptorSubtype      3 (OUTPUT_TERMINAL)
        bTerminalID             4
        wTerminalType      0x0101 USB Streaming
        bAssocTerminal          0
        bSourceID               3
        iTerminal              11 Capture Output terminal
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol      0
      iInterface             12 Playback Inactive
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       1
      bNumEndpoints           1
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol      0
      iInterface             13 Playback Active
      AudioStreaming Interface Descriptor:
        bLength                 7
        bDescriptorType        36
        bDescriptorSubtype      1 (AS_GENERAL)
        bTerminalLink           1
        bDelay                  1 frames
        wFormatTag              1 PCM
      AudioStreaming Interface Descriptor:
        bLength                11
        bDescriptorType        36
        bDescriptorSubtype      2 (FORMAT_TYPE)
        bFormatType             1 (FORMAT_TYPE_I)
        bNrChannels             2
        bSubframeSize           2
        bBitResolution         16
        bSamFreqType            1 Discrete
        tSamFreq[ 0]        48000
      Endpoint Descriptor:
        bLength                 9
        bDescriptorType         5
        bEndpointAddress     0x02  EP 2 OUT
        bmAttributes            9
          Transfer Type            Isochronous
          Synch Type               Adaptive
          Usage Type               Data
        wMaxPacketSize     0x00c8  1x 200 bytes
        bInterval               4
        bRefresh                0
        bSynchAddress           0
        AudioControl Endpoint Descriptor:
          bLength                 7
          bDescriptorType        37
          bDescriptorSubtype      1 (EP_GENERAL)
          bmAttributes         0x01
            Sampling Frequency
          bLockDelayUnits         1 Milliseconds
          wLockDelay              1 Milliseconds
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        2
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol      0
      iInterface             14 Capture Inactive
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        2
      bAlternateSetting       1
      bNumEndpoints           1
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol      0
      iInterface             15 Capture Active
      AudioStreaming Interface Descriptor:
        bLength                 7
        bDescriptorType        36
        bDescriptorSubtype      1 (AS_GENERAL)
        bTerminalLink           4
        bDelay                  1 frames
        wFormatTag              1 PCM
      AudioStreaming Interface Descriptor:
        bLength                11
        bDescriptorType        36
        bDescriptorSubtype      2 (FORMAT_TYPE)
        bFormatType             1 (FORMAT_TYPE_I)
        bNrChannels             2
        bSubframeSize           2
        bBitResolution         16
        bSamFreqType            1 Discrete
        tSamFreq[ 0]        48000
      Endpoint Descriptor:
        bLength                 9
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            5
          Transfer Type            Isochronous
          Synch Type               Asynchronous
          Usage Type               Data
        wMaxPacketSize     0x00c8  1x 200 bytes
        bInterval               4
        bRefresh                0
        bSynchAddress           0
        AudioControl Endpoint Descriptor:
          bLength                 7
          bDescriptorType        37
          bDescriptorSubtype      1 (EP_GENERAL)
          bmAttributes         0x01
            Sampling Frequency
          bLockDelayUnits         0 Undefined
          wLockDelay              0 Undefined
Device Qualifier (for other device speed):
  bLength                10
  bDescriptorType         6
  bcdUSB               2.00
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0
  bDeviceProtocol         0
  bMaxPacketSize0        64
  bNumConfigurations      1
Device Status:     0x0000
  (Bus Powered)
```

## 8. . 付録B:UAC2装置記述子 {#8-appendix-b-uac2-device-descriptor}

```text
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0
  bDeviceProtocol         0
  bMaxPacketSize0        64
  idVendor           0x2207
  idProduct          0x0019
  bcdDevice            2.00
  iManufacturer           1 rockchip
  iProduct                2 USB Audio Device
  iSerial                 3 0123456789ABCDEF
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength          219
    bNumInterfaces          3
    bConfigurationValue     1
    iConfiguration          4 audio
    bmAttributes         0x80
      (Bus Powered)
    MaxPower              500mA
    Interface Association:
      bLength                 8
      bDescriptorType        11
      bFirstInterface         0
      bInterfaceCount         3
      bFunctionClass          1 Audio
      bFunctionSubClass       0
      bFunctionProtocol      32
      iFunction               5 Source/Sink
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass         1 Audio
      bInterfaceSubClass      1 Control Device
      bInterfaceProtocol     32
      iInterface              6 Topology Control
      AudioControl Interface Descriptor:
        bLength                 9
        bDescriptorType        36
        bDescriptorSubtype      1 (HEADER)
        bcdADC               2.00
        bCategory               8
        wTotalLength           83
        bmControl            0x00
      AudioControl Interface Descriptor:
        bLength                 8
        bDescriptorType        36
        bDescriptorSubtype     10 (CLOCK_SOURCE)
        bClockID                6
        bmAttributes         0x01 Internal fixed Clock
        bmControls           0x01
          Clock Frequency Control (read-only)
        bAssocTerminal          0
        iClockSource            7 48000Hz
      AudioControl Interface Descriptor:
        bLength                 8
        bDescriptorType        36
        bDescriptorSubtype     10 (CLOCK_SOURCE)
        bClockID                5
        bmAttributes         0x01 Internal fixed Clock
        bmControls           0x01
          Clock Frequency Control (read-only)
        bAssocTerminal          0
        iClockSource            8 64000Hz
      AudioControl Interface Descriptor:
        bLength                17
        bDescriptorType        36
        bDescriptorSubtype      2 (INPUT_TERMINAL)
        bTerminalID             1
        wTerminalType      0x0101 USB Streaming
        bAssocTerminal          0
        bCSourceID              5
        bNrChannels             2
        bmChannelConfig   0x00000003
          Front Left (FL)
          Front Right (FR)
        bmControls    0x0003
          Copy Protect Control (read/write)
        iChannelNames           0
        iTerminal               9 USBH Out
      AudioControl Interface Descriptor:
        bLength                17
        bDescriptorType        36
        bDescriptorSubtype      2 (INPUT_TERMINAL)
        bTerminalID             2
        wTerminalType      0x0201 Microphone
        bAssocTerminal          0
        bCSourceID              6
        bNrChannels             2
        bmChannelConfig   0x00000003
          Front Left (FL)
          Front Right (FR)
        bmControls    0x0003
          Copy Protect Control (read/write)
        iChannelNames           0
        iTerminal              10 USBD Out
      AudioControl Interface Descriptor:
        bLength                12
        bDescriptorType        36
        bDescriptorSubtype      3 (OUTPUT_TERMINAL)
        bTerminalID             4
        wTerminalType      0x0101 USB Streaming
        bAssocTerminal          0
        bSourceID               2
        bCSourceID              6
        bmControls         0x0003
          Copy Protect Control (read/write)
        iTerminal              11 USBH In
      AudioControl Interface Descriptor:
        bLength                12
        bDescriptorType        36
        bDescriptorSubtype      3 (OUTPUT_TERMINAL)
        bTerminalID             3
        wTerminalType      0x0301 Speaker
        bAssocTerminal          0
        bSourceID               1
        bCSourceID              5
        bmControls         0x0003
          Copy Protect Control (read/write)
        iTerminal              12 USBD In
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol     32
      iInterface             13 Playback Inactive
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       1
      bNumEndpoints           1
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol     32
      iInterface             14 Playback Active
      AudioStreaming Interface Descriptor:
        bLength                16
        bDescriptorType        36
        bDescriptorSubtype      1 (AS_GENERAL)
        bTerminalLink           1
        bmControls           0x00
        bFormatType             1
        bmFormats         0x00000001
          PCM
        bNrChannels             2
        bmChannelConfig   0x00000003
          Front Left (FL)
          Front Right (FR)
        iChannelNames           0
      AudioStreaming Interface Descriptor:
        bLength                 6
        bDescriptorType        36
        bDescriptorSubtype      2 (FORMAT_TYPE)
        bFormatType             1 (FORMAT_TYPE_I)
        bSubslotSize            2
        bBitResolution         16
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x02  EP 2 OUT
        bmAttributes            9
          Transfer Type            Isochronous
          Synch Type               Adaptive
          Usage Type               Data
        wMaxPacketSize     0x0100  1x 256 bytes
        bInterval               4
        AudioControl Endpoint Descriptor:
          bLength                 8
          bDescriptorType        37
          bDescriptorSubtype      1 (EP_GENERAL)
          bmAttributes         0x00
          bmControls           0x00
          bLockDelayUnits         0 Undefined
          wLockDelay              0
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        2
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol     32
      iInterface             15 Capture Inactive
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        2
      bAlternateSetting       1
      bNumEndpoints           1
      bInterfaceClass         1 Audio
      bInterfaceSubClass      2 Streaming
      bInterfaceProtocol     32
      iInterface             16 Capture Active
      AudioStreaming Interface Descriptor:
        bLength                16
        bDescriptorType        36
        bDescriptorSubtype      1 (AS_GENERAL)
        bTerminalLink           4
        bmControls           0x00
        bFormatType             1
        bmFormats         0x00000001
          PCM
        bNrChannels             2
        bmChannelConfig   0x00000003
          Front Left (FL)
          Front Right (FR)
        iChannelNames           0
      AudioStreaming Interface Descriptor:
        bLength                 6
        bDescriptorType        36
        bDescriptorSubtype      2 (FORMAT_TYPE)
        bFormatType             1 (FORMAT_TYPE_I)
        bSubslotSize            2
        bBitResolution         16
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes           13
          Transfer Type            Isochronous
          Synch Type               Synchronous
          Usage Type               Data
        wMaxPacketSize     0x00c0  1x 192 bytes
        bInterval               4
        AudioControl Endpoint Descriptor:
          bLength                 8
          bDescriptorType        37
          bDescriptorSubtype      1 (EP_GENERAL)
          bmAttributes         0x00
          bmControls           0x00
          bLockDelayUnits         0 Undefined
          wLockDelay              0
Device Qualifier (for other device speed):
  bLength                10
  bDescriptorType         6
  bcdUSB               2.00
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0
  bDeviceProtocol         0
  bMaxPacketSize0        64
  bNumConfigurations      1
Device Status:     0x0000
  (Bus Powered)
```

{% endraw %}
