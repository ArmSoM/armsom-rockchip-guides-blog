---
title: Rockchip Android Wi-Fi の設定と SDIO のトラブルシューティング
description: Rockchip Android Wi-Fi の設定と SDIO のトラブルシューティング
excerpt: Rockchip Android Wi-Fi の設定と SDIO のトラブルシューティング
translation_key: 274-rockchip-wifi-configuration
slug: 274-rockchip-wifi-configuration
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

バイリンガルRK-SM-YF-211 V1.6をベースに、Wi-Fi対応、モジュールビルド/ロード、SDIO診断をカバー。 ソースは、すべての現在のBSPではなく、Android 8/9/10/11およびLinux 4.4以降をカバーしています。 ArmSoM では、無線モジュール、SoC、BSP、ピン、カーネルをチェックします。 ハードウェア検証なしでプラットフォームリファレンスです。 同じバイリンガルソースからすべての数字が来る。別の英語セットが存在しません。

## 1 目的 {#1-purpose}

互換性フレームワークで構築されたファームウェアは、複数のマッチングモジュールをサポートしています。 ソースは、SDK、デバイスリスト、ハードウェアの前提に基づいて、さらにAndroid/kernelの設定は必要ありません。

### 1.1 カーネル {#11-kernel}

AP6xxx と Realtek は、kernel.img にビルドされていないモジュールでなければなりません。 組み込みの操作については、セクション6を参照してください(ソースは誤って7を言います)。 Defconfig:

```kconfig
CONFIG_WL_ROCKCHIP=y
CONFIG_WIFI_BUILD_MODULE=y
# CONFIG_WIFI_LOAD_DRIVER_WHEN_KERNEL_BOOTUP is not set
CONFIG_AP6XXX=m
CONFIG_RTL_WIRELESS_SOLUTION=y
CONFIG_RTL8188EU=m
CONFIG_RTL8188FU=m
CONFIG_RTL8189ES=m
CONFIG_RTL8189FS=m
CONFIG_RTL8723BS=m
CONFIG_RTL8723BU=m
CONFIG_RTL8723CS=m
CONFIG_RTL8723DS=m
```

```text
Device Drivers --->
    [*] Network device support --->
        [*] Wireless LAN --->
            [*] Rockchip Wireless LAN support --->
```

![テクニカル図1、ソースコードPDFページ6(原本)](/docs/rockchip-wifi-configuration/images/pdf-p06-1.webp)

テクニカル図1、ソースコードPDFページ6(原本)

ボードDTSチップタイプはオプションです。wifi_chip_typeではロードは使用できません。 非環境設計では、これらのピンを確認します。Linux 4.4 の電源から SDIO リセット - gpios で設定されます。

```dts
sdio_pwrseq: sdio-pwrseq {
    compatible = "mmc-pwrseq-simple";
    clocks = <&rk818 1>;
    clock-names = "ext_clock";
    pinctrl-names = "default";
    pinctrl-0 = <&wifi_enable_h>;
    /*
     * On the module itself this is one of these (depending
     * on the actual card populated):
     * - SDIO_RESET_L_WL_REG_ON
     * - PDN (power down when low)
     */
    reset-gpios = <&gpio3 4 GPIO_ACTIVE_LOW>; //wifi power
};
wireless-wlan {
    compatible = "wlan-platdata";
    wifi_chip_type ="ap6255"; //或者配置为 or configured as wifi_chip_type = "";
    WIFI,host_wake_irq = <&gpio0 GPIO_D4 GPIO_ACTIVE_HIGH>;
    status = "okay";
};
```

参照力制御は活動的な最高です;実際のピンおよび極性を確かめて下さい。 すべてのサポートされているモジュールについては、ボードの電源ピンとSDIOレベルを事前に確認します。セクション4を参照してください。

### 1.2 アンドロイド {#12-android}

カーネルビルドは、.ko ファイルを生成する。Android は、vendor.img の /vendor/lib/modules/ にコピーします。 ファイルvendor/rockchip/common/wifi/wifi.mk:

```make
WIFI_KO_FILES := $(shell find $(TOPDIR)kernel/drivers/net/wireless/rockchip_wlan -name "*.ko" -type f)
BOARD_VENDOR_KERNEL_MODULES += \
    $(foreach file, $(WIFI_KO_FILES), $(file))
```

![テクニカル図1、ソースコードPDFページ7(原本)](/docs/rockchip-wifi-configuration/images/pdf-p07-2.webp)

テクニカル図1、ソースコードPDFページ7(原本)

## 2 互換性の原則 {#2-compatibility-principle}

### 2.1 識別 {#21-identification}

1. 電源オンとスキャンSDIOブート時に.
2. Wi-Fi では、sys/bus/sdio、sys/bus/usb、および sys/bus/pic (PCIe) で uevent を読み込みます。 pic はスペルミス、実際の PCI パスを確認します。
3. .koをVID/PIDでロードします。
4. 型でwpa_supplicant引数を選択します。 コアディレクトリ:

```text
android/frameworks/opt/net/wifi
kernel/net/rfkill/rfkill-wlan.c
hardware/broadcom
external/wpa_supplicant_8
```

## 3 新しいモジュール {#3-new-modules}

SDKには既にフレームワークが含まれているため、これらのポイントを変更します。

### 3.1 ポーティング {#31-porting}

ドライバはカーネル/ドライバ/net/wireless/rockchip_wlan にあります。 カーネル/ドライバ/net/wireless で Kconfig/Makefile を追加。一部のドライバーは、独自のファイルが必要である。 Realtek のポートングガイドを参照してください。 カーネルビルドは、.ko を正しく生成しなければいけません。ネットワーク設定の変更後に再構築して、スタックの不一致を回避します。

### 3.2 互換性マッピング {#32-compatibility-mapping}

frameworks/opt/net/wifi/libwifi_hal/rk_wifi_ctrl.cpp に名前と VID/PID を supported_wifi_devices[] に追加します。 uevent から ID を読みます。 AP6255は、プロセの02d0:09bfですが、スクリーンショットと後で例で02d0:a9bfです。実際の列挙を確認してください。

```cpp
typedef struct _wifi_devices
{
    char wifi_name[64];
    char wifi_vid_pid[64];
} wifi_device;

static wifi_device supported_wifi_devices[] = {
    {"RTL8188EU", "0bda:8179"},
    {"RTL8188EU", "0bda:0179"},
    {"RTL8723BU", "0bda:b720"},
    {"RTL8723BS", "024c:b723"},
    {"RTL8822BS", "024c:b822"},
    {"RTL8723CS", "024c:b703"},
    {"RTL8723DS", "024c:d723"},
    {"RTL8188FU", "0bda:f179"},
    {"RTL8822BU", "0bda:b82c"},
    {"RTL8189ES", "024c:8179"},
    {"RTL8189FS", "024c:f179"},
    {"RTL8192DU", "0bda:8194"},
    {"RTL8812AU", "0bda:8812"},
    {"SSV6051", "3030:3030"},
    {"ESP8089", "6666:1111"},
    {"AP6354", "02d0:4354"},
    {"AP6330", "02d0:4330"},
    {"AP6356S", "02d0:4356"},
    {"AP6335", "02d0:4335"},
    {"AP6255", "02d0:a9bf"},
    {"RTL8822BE", "10ec:b822"},
};
```

![テクニカル図1、ソースコードPDFページ9(原本)](/docs/rockchip-wifi-configuration/images/pdf-p09-3.webp)

テクニカル図1、ソースコードPDFページ9(原本)

wifi_ko_file_name module_list[] は、wifi_hal_common.cpp の格納パスと引数で、XXXX_DRIVER_MODULE_PATH という名前の。 引数なしでは、UNKKOWN_DRIVER_MODULE_ARG(ソースのスペル)を使用します。 それ以外の場合は、ドライバーの指示に従ってください。 名称は、ソースのsupported_wifi_devices[]と一致し、また、ソースでsupported_wifi_devies[を誤記する必要があります。

```cpp
#define RTL8188EU_DRIVER_MODULE_PATH "/vendor/lib/modules/8188eu.ko"
#define RTL8723BU_DRIVER_MODULE_PATH "/vendor/lib/modules/8723bu.ko"
#define RTL8723BS_DRIVER_MODULE_PATH "/vendor/lib/modules/8723bs.ko"
#define RTL8723BS_VQ0_DRIVER_MODULE_PATH "/vendor/lib/modules/8723bs-vq0.ko"
#define RTL8723CS_DRIVER_MODULE_PATH "/vendor/lib/modules/8723cs.ko"
#define RTL8723DS_DRIVER_MODULE_PATH "/vendor/lib/modules/8723ds.ko"
#define RTL8188FU_DRIVER_MODULE_PATH "/vendor/lib/modules/8188fu.ko"
#define RTL8822BU_DRIVER_MODULE_PATH "/vendor/lib/modules/8822bu.ko"
#define RTL8822BS_DRIVER_MODULE_PATH "/vendor/lib/modules/8822bs.ko"
#define RTL8189ES_DRIVER_MODULE_PATH "/vendor/lib/modules/8189es.ko"
#define RTL8189FS_DRIVER_MODULE_PATH "/vendor/lib/modules/8189fs.ko"
#define RTL8192DU_DRIVER_MODULE_PATH "/vendor/lib/modules/8192du.ko"
#define RTL8812AU_DRIVER_MODULE_PATH "/vendor/lib/modules/8812au.ko"
#define RTL8822BE_DRIVER_MODULE_PATH "/vendor/lib/modules/8822be.ko"
#define SSV6051_DRIVER_MODULE_PATH "/vendor/lib/modules/ssv6051.ko"
#define ESP8089_DRIVER_MODULE_PATH "/vendor/lib/modules/esp8089.ko"
#define BCM_DRIVER_MODULE_PATH "/vendor/lib/modules/bcmdhd.ko"
#define DRIVER_MODULE_PATH_UNKNOW ""

#define RTL8188EU_DRIVER_MODULE_NAME "8188eu"
#define RTL8723BU_DRIVER_MODULE_NAME "8723bu"
#define RTL8723BS_DRIVER_MODULE_NAME "8723bs"
#define RTL8723BS_VQ0_DRIVER_MODULE_NAME "8723bs-vq0"
#define RTL8723CS_DRIVER_MODULE_NAME "8723cs"
#define RTL8723DS_DRIVER_MODULE_NAME "8723ds"
#define RTL8188FU_DRIVER_MODULE_NAME "8188fu"
#define RTL8822BU_DRIVER_MODULE_NAME "8822bu"
#define RTL8822BS_DRIVER_MODULE_NAME "8822bs"
#define RTL8189ES_DRIVER_MODULE_NAME "8189es"
#define RTL8189FS_DRIVER_MODULE_NAME "8189fs"
#define RTL8192DU_DRIVER_MODULE_NAME "8192du"
#define RTL8812AU_DRIVER_MODULE_NAME "8812au"
#define RTL8822BE_DRIVER_MODULE_NAME "8822be"
#define SSV6051_DRIVER_MODULE_NAME "ssv6051"
#define ESP8089_DRIVER_MODULE_NAME "esp8089"
#define BCM_DRIVER_MODULE_NAME "bcmdhd"
#define DRIVER_MODULE_NAME_UNKNOW ""
```

![テクニカル図1、ソースコードPDFページ10(原本)](/docs/rockchip-wifi-configuration/images/pdf-p10-4.webp)

テクニカル図1、ソースコードPDFページ10(原本)

![テクニカル図2、ソースコードPDFページ10(原本)](/docs/rockchip-wifi-configuration/images/pdf-p10-5.webp)

テクニカル図2、ソースコードPDFページ10(原本)

```cpp
wifi_ko_file_name module_list[] =
{
    {"RTL8723BU", RTL8723BU_DRIVER_MODULE_NAME, RTL8723BU_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8188EU", RTL8188EU_DRIVER_MODULE_NAME, RTL8188EU_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8192DU", RTL8192DU_DRIVER_MODULE_NAME, RTL8192DU_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8822BU", RTL8822BU_DRIVER_MODULE_NAME, RTL8822BU_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8822BS", RTL8822BS_DRIVER_MODULE_NAME, RTL8822BS_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8188FU", RTL8188FU_DRIVER_MODULE_NAME, RTL8188FU_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8189ES", RTL8189ES_DRIVER_MODULE_NAME, RTL8189ES_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8723BS", RTL8723BS_DRIVER_MODULE_NAME, RTL8723BS_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8723CS", RTL8723CS_DRIVER_MODULE_NAME, RTL8723CS_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8723DS", RTL8723DS_DRIVER_MODULE_NAME, RTL8723DS_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8812AU", RTL8812AU_DRIVER_MODULE_NAME, RTL8812AU_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8189FS", RTL8189FS_DRIVER_MODULE_NAME, RTL8189FS_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"RTL8822BE", RTL8822BE_DRIVER_MODULE_NAME, RTL8822BE_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"SSV6051", SSV6051_DRIVER_MODULE_NAME, SSV6051_DRIVER_MODULE_PATH, SSV6051_DRIVER_MODULE_ARG},
    {"ESP8089", ESP8089_DRIVER_MODULE_NAME, ESP8089_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"AP6335", BCM_DRIVER_MODULE_NAME, BCM_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"AP6330", BCM_DRIVER_MODULE_NAME, BCM_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"AP6354", BCM_DRIVER_MODULE_NAME, BCM_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"AP6356S", BCM_DRIVER_MODULE_NAME, BCM_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"AP6255", BCM_DRIVER_MODULE_NAME, BCM_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"APXXX", BCM_DRIVER_MODULE_NAME, BCM_DRIVER_MODULE_PATH, UNKKOWN_DRIVER_MODULE_ARG},
    {"UNKNOW", DRIVER_MODULE_NAME_UNKNOW, DRIVER_MODULE_PATH_UNKNOW, UNKKOWN_DRIVER_MODULE_ARG},
};
```

![テクニカル図1、ソースコードPDFページ11(原本)](/docs/rockchip-wifi-configuration/images/pdf-p11-6.webp)

テクニカル図1、ソースコードPDFページ11(原本)

### 3.3 wpa_supplicant引数 {#33-wpa_supplicant-arguments}

init.connectivity.rc は /vendor/etc/wifi/wpa_config.txt を読みます:

```text
service wpa_supplicant /vendor/bin/hw/wpa_supplicant \
    /vendor/etc/wifi/wpa_config.txt
    # we will start as root and wpa_supplicant will switch to user wifi
    # after setting up the capabilities required for WEXT
    # user wifi
    # group wifi inet keystore
    interface android.hardware.wifi.supplicant@1.0::ISupplicant default
    interface android.hardware.wifi.supplicant@1.1::ISupplicant default
    interface android.hardware.wifi.supplicant@1.2::ISupplicant default
    class main
    socket wpa_wlan0 dgram 660 wifi wifi
    disabled
    oneshot
```

ソースパス deivice/rockchip/common/wpa_config.txt は、スペルミスデバイスに表示されています。 wpa_supplicant/main.cはチップで選択します。APxxxはBROADCOM_MODULE_NAMEを使用して[broadcom]を検索します。

```c
int main(int argc, char *argv[])
{
    int ret = -1;
    char module_type[20]={0};
    wpa_printf(MSG_INFO,"argc = %d\n",argc);
    if(argc == 2) {
        if (wifi_type[0] == 0) {
            check_wifi_chip_type_string(wifi_type);
        }
        wpa_printf(MSG_INFO,"Current wifi chip is %s\n",wifi_type);
        if (0 == strncmp(wifi_type, "RTL", 3)) {
            wpa_printf(MSG_INFO,"Start rtl wpa_supplicant\n");
            ret = read_wpa_param_config(REALTEK_MODULE_NAME,argv[1]);
        } else if (0 == strncmp(wifi_type, "AP", 2)) {
            wpa_printf(MSG_INFO,"Start bcm wpa_supplicant\n");
            ret = read_wpa_param_config(BROADCOM_MODULE_NAME,argv[1]);
        } else if (0 == strncmp(wifi_type, "SSV", 3)) {
            wpa_printf(MSG_INFO,"Start ssv wpa_supplicant\n");
            ret = read_wpa_param_config(SSV_MODULE_NAME,argv[1]);
        } else if (0 == strncmp(wifi_type, "ESP", 3)) {
            wpa_printf(MSG_INFO,"Start esp wpa_supplicant\n");
            ret = read_wpa_param_config(ESP_MODULE_NAME,argv[1]);
        } else {
            wpa_printf(MSG_INFO,"Start wpa_supplicant\n");
            sprintf(module_type,"[%s]",wifi_type);
            ret = read_wpa_param_config(module_type,argv[1]);
        }
    } else {
        wpa_printf(MSG_INFO,"Start wpa_supplicant\n");
        ret = main_loop(argc, argv);
    }
    return ret;
}
#define BROADCOM_MODULE_NAME "[broadcom]"
```

```text
[broadcom]
/vendor/bin/hw/wpa_supplicant
-O/data/vendor/wifi/wpa/sockets
-puse_p2p_group_interface=1
-g@android:wpa_wlan0
```

![テクニカル図1、ソースコードPDFページ12(原本)](/docs/rockchip-wifi-configuration/images/pdf-p12-7.webp)

テクニカル図1、ソースコードPDFページ12(原本)

![テクニカル図2、ソースコードPDFページ12(原本)](/docs/rockchip-wifi-configuration/images/pdf-p12-8.webp)

テクニカル図2、ソースコードPDFページ12(原本)

![テクニカル図3、ソースコードPDFページ12(原本)](/docs/rockchip-wifi-configuration/images/pdf-p12-9.webp)

テクニカル図3、ソースコードPDFページ12(原本)

[broadcom]、[realtek]、[ssv]、[esp]パラメータが存在します。この形式の他のモジュールを追加します。

## 4 ハードウェア/ソフトウェアの互換性 {#4-hardwaresoftware-compatibility}

ワンソースSDKファームウェアは、最大50M / 150MまでのクロックでSDIO2.0 / 3.0をサポートしています。 Rockchip-Developer-Guide-linux4.4-SDMMC-SDIO-eMMC.pdf と Rockchip-Developer-Guide-linux4.4-PCIe.pdf を参照してください。

## 5 建物 .ko {#5-building-ko}

.ko は kernel.img のネットワーク構成に一致しなければなりません。 デバッグが変更された場合、mkimage.sh を実行し、vendor.img を再生成し、両方フラッシュをフラッシュします。

## 6 ドライバーのローディング {#6-driver-loading}

自動互換性がなければ、ドライバーは内蔵できます。 AP6255 例(名前はCONFIG_をソースに欠いている;Kconfigをチェックする):

```kconfig
WIFI_BUILD_MODULE = n
CONFIG_AP6XXX = y
```

![テクニカル図1、ソースコードPDFページ14(原本)](/docs/rockchip-wifi-configuration/images/pdf-p14-10.webp)

テクニカル図1、ソースコードPDFページ14(原本)

## 7 Wi-Fi が起動できません {#7-wi-fi-cannot-start}

起動後にUSB/SDIOがインストールされていることを確認します。 ノーマルログ:

```text
mmc2: new ultra high speed SDR104 SDIO card at address 0001
usb 2-1: new high-speed USB device number 2 using ehci-platform
usb 2-1: New USB device found, idVendor=0bda, idProduct=b82c
usb 2-1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
usb 2-1: Product: 802.11ac NIC
```

不在の場合、電源、列挙、ハードウェア、DTSピンをチェックします。 身分証明書の提示が必要です。 sys/bus/sdio/devices や sys/bus/usb/devices の下の uevent を調べます。 AP6255の例:

```text
cat /sys/bus/sdio/devices/mmc1\:0001\:3/uevent
SDIO_CLASS=02
SDIO_ID=02D0:A9BF
MODALIAS=sdio:c02v02D0dA9BF
```

![テクニカル図1、ソースコードPDFページ15(原本)](/docs/rockchip-wifi-configuration/images/pdf-p15-11.webp)

テクニカル図1、ソースコードPDFページ15(原本)

![テクニカル図2、ソースコードPDFページ15(原本)](/docs/rockchip-wifi-configuration/images/pdf-p15-12.webp)

テクニカル図2、ソースコードPDFページ15(原本)

識別チェックローディング後、図は準備が整えていない表示します。 ソースマッピングは保持されます。 RTL8188EU→8188fu.koは間違っています。 android/frameworks/opt/net/wifi/libwifi_hal/wifi_hal_common.cpp をチェックします。

| モジュール | .ko .ko . .ko . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . |
|---|---|
| AP6xxx (SDIO)の | bcmdhd.ko |
| RTL8723BU(USB) | 8723bu.ko |
| RTL8188EU(USB) | 8188eu.ko |
| RTL8188EU(USB) | 8188fu.ko |
| RTL8723BS (SDIO)の | 8723bs.ko |
| RTL8723CS (SDIO)の | 8723cs.ko |
| RTL8723DS (SDIO)の | 8723ds.ko |
| RTL8189ES (SDIO)の | 8189es.ko |
| RTL8189FS (SDIO)の | 8189fs.ko |

ファイルのrevisit1.1/1.2を誤って/終了させるため。 古いスクリーンショットは、/vendor/lib/modules/wifi と /vendor/lib/modules/ を prose で使用しています。実際の SDK パッケージを確認してください。 再構築せずにネットワーク変更は、カーネルパニックを引き起こす可能性があります。See5.

![テクニカル図1、ソースコードPDFページ16(原本)](/docs/rockchip-wifi-configuration/images/pdf-p16-13.webp)

テクニカル図1、ソースコードPDFページ16(原本)

## 8 SDIO診断 {#8-sdio-diagnosis}

### 8.1 ハードウェア {#81-hardware}

緑の箱に焦点を合わせて下さい:

![テクニカル図2、ソースコードPDFページ16(原本)](/docs/rockchip-wifi-configuration/images/pdf-p16-14.webp)

テクニカル図2、ソースコードPDFページ16(原本)

![テクニカル図1、ソースコードPDF 17ページ(原本)](/docs/rockchip-wifi-configuration/images/pdf-p17-15.webp)

テクニカル図1、ソースコードPDF 17ページ(原本)

![テクニカル図2、ソースコードPDFページ17(原本)](/docs/rockchip-wifi-configuration/images/pdf-p17-16.webp)

テクニカル図2、ソースコードPDFページ17(原本)

- WIFI_D0~3データおよびWIFI_CMDコマンドラインは、通常VCCIO_WL電圧で高いです。
- WIFI_CLKは、通常、VCCIO_WLレベルでも低くなります。
- VBAT_WLは、高値を維持します。 ソースワーディング “print3.3Vに必要” は不明です。 Retain3.3V およびモジュールの指定を点検して下さい。
- VCCIO_WLは、データ/CMD/CLK at3.3V/1.8Vを供給します。 ソースは1.8V forSDIO3.0を必要とします。
- WIFI_REG_ONは3.3Vの作動、0Vの無効にしました。
- 32K および 26M/37.4M の発振器は波形を出力するべきです。

電圧および発振器を最初に点検して下さい。 常に共有時にVBAT_WL/VCCIO_WLは、障害を引き起こします。 VCC_IOは、図内の複数の周辺機器に供給します。

![テクニカル図1、ソースコードPDFページ18(原本)](/assets/localized/figures/en/a2fd6de6a324e9f9f686.webp)

テクニカル図1、ソースコードPDFページ18(原本)

### 8.2 ソフトウェアおよび波形 {#82-software-and-waveforms}

コマンド/応答形式には、開始、送信、コンテンツ、CRC、エンドビットが含まれます。 長応答と全幅の図が保持されます。

![テクニカル図2、ソースコードPDFページ18(原本)](/docs/rockchip-wifi-configuration/images/pdf-p18-18.webp)

テクニカル図2、ソースコードPDFページ18(原本)

![テクニカル図3、ソースコードPDFページ18(原本)](/docs/rockchip-wifi-configuration/images/pdf-p18-19.webp)

テクニカル図3、ソースコードPDFページ18(原本)

![テクニカル図1、ソースコードPDFページ19(原本)](/docs/rockchip-wifi-configuration/images/pdf-p19-20.webp)

テクニカル図1、ソースコードPDFページ19(原本)

![テクニカル図2、ソースコードPDFページ19(原本)](/docs/rockchip-wifi-configuration/images/pdf-p19-21.webp)

テクニカル図2、ソースコードPDFページ19(原本)

ソースは、ホストとカードから48個のクロック/ 48ビットを要約します。実際の長さは、すべての応答ではなく、コマンドに依存します。 上記はマルチブロックの読み込み/書き込み下にある。

![テクニカル図1、ソースコードPDFページ20(原本)](/docs/rockchip-wifi-configuration/images/pdf-p20-22.webp)

テクニカル図1、ソースコードPDFページ20(原本)

![テクニカル図2、ソースコードPDFページ20(原本)](/docs/rockchip-wifi-configuration/images/pdf-p20-23.webp)

テクニカル図2、ソースコードPDFページ20(原本)

例:緑SDMMC_CLK、黄色SDMMC_CMD、アイドル高。 ソースはホストコマンドとしてハイ/ロースタートを識別し、カード応答として2つの低値が低い。ビットタイミングで解釈します。 パケットの表示は一般的に48ビット/クロックです。カードの応答を確認します。 DTS SDIOはピン・ミュークスの衝突無しで大丈夫です。

![テクニカル図1、ソースコードPDFページ21(原本)](/docs/rockchip-wifi-configuration/images/pdf-p21-24.webp)

テクニカル図1、ソースコードPDFページ21(原本)

### 8.3 典型的なエラー {#83-typical-errors}

1. 電圧: WIFI_DATA および VCCIO_WL を点検して下さい。

```text
[ 100.086615] slot->flags = 3
[ 100.086628] CPU: 0 PID: 113 Comm: kworker/u8:3 Tainted: P W O 3.10.0 #250
[ 100.086644] Workqueue: kmmcd mmc_rescan
[ 100.086663] [<c0013e04>] (unwind_backtrace+0x0/0xe0) from [<c0011720>]
(show_stack+0x10/0x14)
[ 100.086677] [<c0011720>] (show_stack+0x10/0x14) from [<c050d3b4>]
(dw_mci_set_ios+0x9c/0x21c)
[ 100.086689] [<c050d3b4>] (dw_mci_set_ios+0x9c/0x21c) from [<c04fabd4>]
(mmc_power_up+0x60/0xa0)
[ 100.086700] [<c04fabd4>] (mmc_power_up+0x60/0xa0) from [<c04faeac>]
(mmc_rescan_try_freq+0x14/0xd0)
[ 100.086710] [<c04faeac>] (mmc_rescan_try_freq+0x14/0xd0) from [<c04fb7b4>]
(mmc_rescan+0x204/0x298)
[ 100.086722] [<c04fb7b4>] (mmc_rescan+0x204/0x298) from [<c00471f0>]
(process_one_work+0x29c/0x458)
[ 100.086734] [<c00471f0>] (process_one_work+0x29c/0x458) from [<c0047540>]
(worker_thread+0x194/0x2d4)
[ 100.086745] [<c0047540>] (worker_thread+0x194/0x2d4) from [<c004ca28>] (kthread+0xa0/0xac)
[ 100.086759] [<c004ca28>] (kthread+0xa0/0xac) from [<c000da98>] (ret_from_fork+0x14/0x3c)
[ 100.086767] 1400..dw_mci_set_ios: wait for unbusy timeout....... STATUS = 0x206 [mmc2]
[ 102.546615] 1009..mci_send_cmd: wait for unbusy timeout.......[mmc2]

[ 102.595819] mmc_host mmc1: Timeout sending command (cmd 0x202000 arg 0x0 status
0x80202000)
```

2. Wi-Fi 障害: VBAT_WL、WIFI_REG_ON および発振器をチェックして下さい; または長い跡は信号を劣化させます:頻度/改良ハードウェアを減らします。

```text
dwmmc_rockchip 10218000.rksdmmc: req failed (CMD52): error = 110, timeout = 8000ms
[mmc2] - Timeout recovery procedure start --
rk_sdmmc: BOOT dw_mci_setup_bus: argue clk_mmc workaround out 800000Hz for init[mmc2]
mmc_host mmc2: Bus speed (slot 0) = 37500000Hz (slot req 400000Hz, actual 398936HZ div = 47)
rk_sdmmc: BOOT dw_mci_setup_bus: argue clk_mmc workaround out 800000Hz for init[mmc2]
[mmc2] -- Timeout recovery procedure finished --
```

3. 長い痕跡/気孔波形:頻度を減らして下さいまたはハードウェアを改良して下さい。

```text
[ 200.731403] [mmc2] Data transmission error !!!! MINTSTS: [0x00000080]
[ 200.731426] [mmc2] host was already tuning, Don't need to retry tune again ignore 0.
```

4. 異常な WIFI_REG_ON。

```text
rk_sdmmc: BOOT dw_mci_setup_bus: argue clk_mmc workaround out 800000Hz for init[mmc2]
rk_sdmmc: BOOT dw_mci_setup_bus: argue clk_mmc workaround out 400000Hz for init[mmc2]
rk_sdmmc: BOOT dw_mci_setup_bus: argue clk_mmc workaround out 600000Hz for init[mmc2]
```

## リファレンス {#reference}

[ArmSoM ドキュメント](https://docs.armsom.org/)、RK-SM-YF-211 V1.6、PDF ページ5–22。

{% endraw %}
