---
title: Rockchip RT-Thread USB 開発者ガイド
description: Rockchip RT-Thread USB 開発者ガイド — V1.3.0
excerpt: Rockchip RT-Thread USB 開発者ガイド — V1.3.0
translation_key: 138-rockchip-rtthread-usb
slug: 138-rockchip-rtthread-usb
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- RTスレッド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

RK RT-Thread SDK のRockchipプラットフォームリファレンスでは、RK2108/RK2118 を含むソースにリストされているチップをカバーしています。ArmSoM ボードのサポートと一致することは、未確認です。ハードウェア検証は行いません。SoC、SDK/BSP、RT-Thread バージョン、コントローラタイプ、IOMUX、配線、電圧ドメインのアダプターは適応前に行われます。コマンドとテスト結果は、ソース例ではなく、ArmSoM 測定ではなく、ハードウェアやフラッシュは実行されません。中国語の元の作業は、4つの言語のみが実行されます。

RK-KF-YF-106 · V1.3.0

| SoC | RTスレッド |
| --- | --- |
| RK2108 / RK625 / RK1808 / RK3308 / RK3358 / RK3568 | 3.1.x+ |
| RK2118 / RK3506 | 4.1.x |

[ArmSoM Docs](https://docs.armsom.org/)・[RT-Thread](https://github.com/RT-Thread/rt-thread)

<!-- cn PDF p.5 -->

## 1. . RockchipMCU USB {#1-rockchip-mcu-usb}

<!-- cn PDF p.5 -->

チップデータシートに応じて、フルスピード/低速の互換性、コントローラーDMA、デバイスまたはOTGモードで高速に対応。表1はMCU USB機能を表示します。

<!-- cn PDF p.5 -->

| チップ | コントローラー | モード | レート | トランスファー |
| --- | --- | --- | --- | --- |
| RK2108 | DWC2 | デバイスのみ | HS/FS; LSなし | DMA |
| RK2118 | DWC2 | OTG(デバイス/ホスト) | 装置HS/FS;ホストHS/FS/LS | DMA |
| RK625 | DWC2 | OTG(デバイス/ホスト) | 装置HS/FS;ホストHS/FS/LS | DMA |

<!-- cn PDF p.5 -->

注:

<!-- cn PDF p.5 -->

1. デバイス/ホストを切り替えるには、静的なメニュー設定選択が必要です。

<!-- cn PDF p.5 -->

2. デバイスは、高速にデフォルトで、フルスピードでそれをキャップするには、速度設定セクションを参照してください。

<!-- cn PDF p.5 -->

3. RK3308/RK3568 などの AP チップは、Rockchip_Developer_Guide_USB_CN を参照してください。

<!-- cn PDF p.5 -->

## 2. . ソフトウェア開発 {#2-software-development}

<!-- cn PDF p.5 -->

### 2.1 USB のソース・パス {#21-usb-source-paths}

<!-- cn PDF p.5 -->

rt-thread/components/drivers/usb の USB コンポーネントは、USB2.0 スタックを抽象化し、ホスト/デバイスをサポートしています。 ポートインターフェースは、ベンダーBSP HCD(ホストコントローラドライバ)とPCD(周辺コントローラードライバー)がRTスレッドに直接接続できるようにします。 フレームワークパス:

<!-- cn PDF p.5 -->

```text
components/drivers/usb/usbdevice/core  /* USB Device 核心代码，实现 Device 协议栈 */
components/drivers/usb/usbdevice/class /* USB Device 设备类驱动 */
components/drivers/usb/usbhost/core    /* USB Host 核心代码，实现 Host 协议栈 */
components/drivers/usb/usbhost/class   /* USB Host 设备类驱动 */
```

<!-- cn PDF p.5 -->

USB の適応層パス、RT スレッド v3.1.x:

<!-- cn PDF p.6 -->

```text
bsp/rockchip/common/drivers/drv_usbd.c    /* RT-Thread 与 HAL USB Device DWC2 控制 器驱动之间的适配层 */
bsp/rockchip/common/drivers/drv_usbh.c    /* RT-Thread 与 HAL USB Host DWC2 控制器 驱动之间的适配层 */
bsp/rockchip/common/drivers/drv_usbhost.c /* RT-Thread 与 HAL USB Host EHCI&OHCI 控制器驱动之间的适配层 */
```

<!-- cn PDF p.6 -->

RT-Thread v4.1.x:

<!-- cn PDF p.6 -->

```text
bsp/rockchip/common/drivers/drv_usbd.c    /* RT-Thread 与 HAL USB Device DWC2 控制 器驱动之间的适配层 */
bsp/rockchip/common/drivers/drv_usbotgh.c /* RT-Thread 与 HAL USB Host DWC2 控制器 驱动之间的适配层 */
bsp/rockchip/common/drivers/drv_usbhost.c /* RT-Thread 与 HAL USB Host EHCI&OHCI 控制器驱动之间的适配层 */
```

<!-- cn PDF p.6 -->

対応するUSBデバイスクラス:

<!-- cn PDF p.6 -->

1. CDC-ACM(通信機器クラス — アブストラクトコントロールモデル)、仮想シリアルポート。

<!-- cn PDF p.6 -->

2. CDC-ECM(通信機器クラス — イーサネットネットワーク制御モデル)、USB Ethernet イーサネット

<!-- cn PDF p.6 -->

3. HID (ヒューマンインターフェースデバイス):キーボード/マウス/一般のHID/メディアキーボード

<!-- cn PDF p.6 -->

4. MStorage(マスストレージ)。

<!-- cn PDF p.6 -->

5. RNDIS(リモートネットワークドライバインタフェース仕様)。

<!-- cn PDF p.6 -->

6. WINUSB(Windows USB)、マイクロソフトの一般的なUSB。

支えられたUSBのホストのクラス:

<!-- cn PDF p.6 -->

1. MStorage(マスストレージ)。

<!-- cn PDF p.6 -->

2. HUB: 基本的なドライバーは、デバッグの下の機能性支えられました。

<!-- cn PDF p.6 -->

3. HID: 基本的なドライバーは、デバッグの下の機能支えられました。

<!-- cn PDF p.6 -->

### 2.2 USB の建築 {#22-usb-architecture}

<!-- cn PDF p.6 -->

RT-Thread の I/O デバイスモデルに組み込まれています。 最下: I/O デバイス管理、RTT USB コンポーネント、RTT/HAL アダプター、HAL USB コントローラー ドライバー。

<!-- cn PDF p.7 -->

![中国のソース図(p.7)](/assets/localized/figures/en/3c9f689349e71ed9bdfd.webp)

*中国語のソース図(p.7)*

<!-- cn PDF p.7 -->

図1. I/O 管理によるアプリケーションアクセスクラスドライバー、データ/コントロールをコントローラーと交換します。 I/O 管理は標準のアプリケーション・インタフェースが付いているクラス ドライバーを包みます。 RTT USB は、ホスト/デバイススタックとクラスドライバーを実装します。クラスでは USB コアインターフェイスを使用し、スタックはアダプターインターフェースを使用します。 アダプターはRockchipハードウェアを構成し、HAL で初期化し、HAL を RTT 互換関数にラップします。 HALは低レベルの読み書きを実装し、異なるRTOSに対応できます。 ソースは RT-Thread フォーラムの概要 "USB组件之USB デバイス框架简单概览" を参照します。

<!-- cn PDF p.7 -->

### 2.3 USB の設定 {#23-usb-configuration}

<!-- cn PDF p.7 -->

#### 2.3.1 USBデバイスの設定 {#231-usb-device-configuration}

<!-- cn PDF p.7 -->

デバイスは、コンポジットデバイスとして1つのインターフェイスまたは複数のインタフェースを露出することができます。 RT_USB_DEVICE_COMPOSITEで構成を有効にします。

<!-- cn PDF p.8 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [ ] Using USB host
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0007) USB Product ID
            [ ]   Enable composite device
                    Device type (Using custom class by register interface)  --->
```

<!-- cn PDF p.8 -->

注:

<!-- cn PDF p.8 -->

1. ソースは、RockchipのユニークなUSB-IF VIDとして0x2207を識別します。別のベンダーに転送できません。 これは、開発/デバッグのためです。 USB-IF認証を求める製品は、USB-IFメンバーシップを通じて独自の認定ベンダーIDを取得する必要があります。

<!-- cn PDF p.8 -->

2. 製品のIDは0x0007です。0x00Xとしてそれを適応させ、高いバイトゼロを維持して、Smetrom/Loader PIDの競合を回避します。

<!-- cn PDF p.8 -->

3. CDC/MSC/HID/WINUSB/UAC1 を必要に応じて選択します。

<!-- cn PDF p.8 -->

4. MSC + CDC-ACM などのコンポジション用の複合装置を有効にします。1つの機能では不要です。

<!-- cn PDF p.8 -->

5. 装置は主にターゲットMCUの破片RK2108/RK2118/RK625を欠きます。

<!-- cn PDF p.8 -->

#### 2.3.2 USBホスト構成 {#232-usb-host-configuration}

<!-- cn PDF p.8 -->

ホストは現在、量産ストレージをサポートしています。HUB/HIDは開発中です。量産ストレージの設定:

<!-- cn PDF p.8 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [*] Using USB host
            [*]   Enable Udisk Drivers
            (/)     Udisk mount dir
            [ ]   Enable HID Drivers
            [ ] Using USB device
            (4096) usb thread stack size
```

<!-- cn PDF p.8 -->

ホストのアダプター構成:

<!-- cn PDF p.8 -->

```text
RT-Thread rockchip common drivers  --->
    RT-Thread rockchip USB Host driver  --->
        [ ] DWC2 HCD Support
        [ ] EHCI HCD Support
        [ ] OHCI HCD Support
```

<!-- cn PDF p.8 -->

注:

<!-- cn PDF p.8 -->

1. ホストは、MCUとAPをサポートしています。 実際のコントローラーに応じて、DWC2またはEHCI + OHCIを選択します。

<!-- cn PDF p.9 -->

2. アダプタの制限は、USBホストとUSBデバイスを同時に使用することを可能にし、機能障害を引き起こす。

<!-- cn PDF p.9 -->

### 2.4 USBデバイスの作成/登録 {#24-createregister-usb-device}

<!-- cn PDF p.9 -->

rt_device_register()は、RTスレッドI/O管理のコントローラーを登録します。HID/MStorageアクセスなどのクラスドライバーのみが直接アプリケーションにインストールされます。クラスは、アプリケーション用のデバイスを登録することができます。例えば、components/drivers/usb/usbdevice/class/hid.cはrt_device_registerでハイドを作成します。コントローラデバイスは、bsp/rockchip/common/drivers/drv_usbd.cで作成/登録され、RTT / HALアダプタ; 図2はシーケンスを示しています。

<!-- cn PDF p.9 -->

![中国のソース図(p.9)](/docs/rockchip-rtthread-usb/assets/cn-p009-figure-01.webp)

*中国語のソース図(p.9)*

図 API/シーケンス トランスクリプション(元の識別子と番号付け;実行可能コードではない)

```text
rt_device_register("usbd")
rt_usb_device_init()
  rt_usbd_core_init() -> USB message queue / USB device thread
  rt_usbd_device_new() -> udevice / cfg_list
  rt_device_find("usbd")
  rt_usbd_device_set_controller()
  rt_usbd_config_new()
  rt_usbd_function_create() -> Uclass from class_list (hid_class)
  rt_usbd_config_add_function()
  rt_usbd_device_set_descriptor()
  rt_usbd_device_add_config() -> udevice->cfg_list
rt_device_init()
usb_pcd_init()
```

<!-- cn PDF p.9 -->

図2。 登録されたUSBデバイスを参照するためにlist_deviceを使用します。

<!-- cn PDF p.10 -->

```text
msh />list_device
device           type         ref count
-------- -------------------- ----------
usbd     USB Slave Device     0
```

<!-- cn PDF p.10 -->

### 2.5 USBホストの作成/登録 {#25-createregister-usb-host}

<!-- cn PDF p.10 -->

ホストは、rt_device_register() を介してレジスタします。 USBHubスレッドモニターポートと変更時にデバイスを列挙します。 クラスドライバーリストは、ドライバを管理します。 RT-Threadアダプターは、DWC2/EHCI/OHCIをサポートし、上記パスを使用します。 図3は、DWC2を例として使用しています。

<!-- cn PDF p.10 -->

![中国のソース図(p.10)](/docs/rockchip-rtthread-usb/assets/cn-p010-figure-01.webp)

*中国語のソース図(p.10)*

図 API/シーケンス トランスクリプション(元の識別子と番号付け;実行可能コードではない)

```text
rt_device_register("usbh")
rt_usb_host_init()
  rt_usbh_hub_init()
  rt_usbh_class_driver_init()
  drv = rt_usbh_class_driver_storage()
  rt_usbh_class_driver_register()
rt_device_init()
usb_hcd_init()
```

<!-- cn PDF p.10 -->

図3。 EHCI/OHCIは、bsp/rockchip/common/drivers/drv_usbhost.cを本質的に同じ作成/登録シーケンスで使用しています。 list_deviceはホストデバイスを示しています。

<!-- cn PDF p.11 -->

```text
msh />list_device
device           type         ref count
-------- -------------------- ----------
usbh     USB Host Bus         0
```

<!-- cn PDF p.11 -->

### 2.6 USBデバイス例 {#26-usb-device-examples}

<!-- cn PDF p.11 -->

#### 2.6.1 デバイス管理インターフェイス {#261-device-management-interfaces}

<!-- cn PDF p.11 -->

RT-Thread I/O デバイス管理 API によるアプリケーションアクセス USB ハードウェア (Table 2):

<!-- cn PDF p.11 -->

| 機能 | 説明 |
| --- | --- |
| rt_device_find() | USBデバイスを探す |
| rt_device_open() | USBデバイスを開く |
| rt_device_read() | USBデータを読む |
| rt_device_write() | USBデータを書く |
| rt_device_control() | USBデバイスを制御 |

<!-- cn PDF p.11 -->

#### 2.6.2 HID の例 {#262-hid-example}

<!-- cn PDF p.11 -->

HIDはキーボード、マウス、一般的なHIDおよびメディアキーボードをサポートしています。必要に応じて選択します。 RK2108 USB HIDキーボードは例です。 scons --menuconfigを実行し、HIDを選択します。

<!-- cn PDF p.11 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [ ] Using USB host
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0007) USB Product ID
            [ ]   Enable composite device
                Device type (Enable to use device as HID device)  --->
            [*]   Use to HID device as Keyboard
            (1)     Number of Keyboard(max 3)
            [ ]   Use to HID device as Mouse
            [ ]   Use to HID device as General HID device
            [ ]   Use to HID device as media keyboard
```

<!-- cn PDF p.12 -->

list_deviceはHIDのキャラクタデバイスを示しています。

<!-- cn PDF p.12 -->

```text
msh />list_device
device           type         ref count
-------- -------------------- ----------
hidd     Character Device     0
```

<!-- cn PDF p.12 -->

HID作成/登録シーケンス:

<!-- cn PDF p.12 -->

![中国のソース図(p.12)](/docs/rockchip-rtthread-usb/assets/cn-p012-figure-01.webp)

*中国語のソース図(p.12)*

図 API/シーケンス トランスクリプション(元の識別子と番号付け;実行可能コードではない)

```text
rt_usbd_class_register(hid_class)
rt_device_register("usbd")
rt_usb_device_init()
rt_usbd_function_create() -> rt_usbd_function_hid_create()
rt_usbd_function_new()
rt_usbd_interface_new()
rt_usbd_endpoint_new()
rt_device_register("hidg")
rt_usbd_config_add_function()
rt_usbd_device_set_descriptor()
rt_usbd_device_add_config()
rt_device_init()
usb_pcd_init()
```

<!-- cn PDF p.12 -->

図4. アプリケーション HID アクセスのシーケンス:

<!-- cn PDF p.13 -->

![中国のソース図(p.13)](/docs/rockchip-rtthread-usb/assets/cn-p013-figure-01.webp)

*中国語のソース図(p.13)*

図 API/シーケンス トランスクリプション(元の識別子と番号付け;実行可能コードではない)

```text
rt_device_find("hidd") -> rt_device_open()
function_enable -> rt_usbd_io_request()
rt_usbd_ep_read_prepare() -> usb_ep_read_prepare()
rt_usbd_ep_out_handler() -> rt_usbd_event_signal() -> usbd_thread
_data_notify() -> _ep_out_handler() -> hid_mq -> hid_thread -> HID_Report_Received()
rt_device_Read -> _hid_read()
rt_device_write -> _hid_write() -> rt_usbd_io_request()
rt_usbd_ep_write() -> usb_ep_write()
```

<!-- cn PDF p.13 -->

図5。 参照アプリケーション:RT-Thread/IoT_Board USBマウス例; RT-Thread RK2108 HID例。 HID転送の最適化:レポート記述子とINTエンドポイントFIFOの設定は、デフォルトの転送を64バイトに制限し、スループットが悪い。 エンドポイント FIFOの設定を調整して、転送ごとに1024バイトをサポートする。 RK2108の例。

<!-- cn PDF p.13 -->

```text
diff --git a/bsp/rockchip/rk2108/board/common/board_base.c b/bsp/rockchip/rk2108/board/common/board_base.c
index 79cc20854..a494d7528 100644
--- a/bsp/rockchip/rk2108/board/common/board_base.c
+++ b/bsp/rockchip/rk2108/board/common/board_base.c
@@ -484,8 +484,8 @@ RT_WEAK struct ep_id g_usb_ep_pool[] =
     { 0x2,  USB_EP_ATTR_BULK,       USB_DIR_OUT,    512,  ID_UNASSIGNED },
     { 0x3,  USB_EP_ATTR_ISOC,       USB_DIR_IN,     1024, ID_UNASSIGNED },
     { 0x4,  USB_EP_ATTR_ISOC,       USB_DIR_OUT,    512,  ID_UNASSIGNED },
-    { 0x5,  USB_EP_ATTR_INT,        USB_DIR_IN,     64,   ID_UNASSIGNED },
-    { 0x6,  USB_EP_ATTR_INT,        USB_DIR_OUT,    64,   ID_UNASSIGNED },
+    { 0x5,  USB_EP_ATTR_INT,        USB_DIR_IN,     1024,   ID_UNASSIGNED },
+    { 0x6,  USB_EP_ATTR_INT,        USB_DIR_OUT,    1024,   ID_UNASSIGNED },
     { 0xFF, USB_EP_ATTR_TYPE_MASK,  USB_DIR_MASK,   0,    ID_ASSIGNED   },
 };
 #endif
diff --git a/components/drivers/include/drivers/usb_common.h b/components/drivers/include/drivers/usb_common.h
index d16b42ea7..2370cdc88 100644
--- a/components/drivers/include/drivers/usb_common.h
+++ b/components/drivers/include/drivers/usb_common.h
@@ -508,7 +508,7 @@ typedef struct uhid_descriptor* uhid_desc_t;
 struct hid_report
 {
     rt_uint8_t report_id;
-    rt_uint8_t report[63];
+    ALIGN(32) rt_uint8_t report[1024];
     rt_uint8_t size;
 };
 typedef struct hid_report* hid_report_t;
diff --git a/components/drivers/usb/usbdevice/class/hid.c b/components/drivers/usb/usbdevice/class/hid.c
index f0e75178b..fdb12001e 100644
--- a/components/drivers/usb/usbdevice/class/hid.c
+++ b/components/drivers/usb/usbdevice/class/hid.c
@@ -194,14 +194,14 @@ const rt_uint8_t _report_desc[]=
     COLLECTION(1),      0x01,
     REPORT_ID(1),       HID_REPORT_ID_GENERAL,

-    REPORT_COUNT(1),    RT_USB_DEVICE_HID_GENERAL_IN_REPORT_LENGTH,
+    REPORT_COUNT(2),    0xff, 0x03,
     USAGE(1),           0x03,
     REPORT_SIZE(1),     0x08,
     LOGICAL_MINIMUM(1), 0x00,
     LOGICAL_MAXIMUM(1), 0xFF,
     INPUT(1),           0x02,

-    REPORT_COUNT(1),    RT_USB_DEVICE_HID_GENERAL_OUT_REPORT_LENGTH,
+    REPORT_COUNT(2),    0xff, 0x03,
     USAGE(1),           0x04,
     REPORT_SIZE(1),     0x08,
     LOGICAL_MINIMUM(1), 0x00,
@@ -347,7 +347,7 @@ const static struct uhid_comm_descriptor _hid_comm_desc =
         USB_DESC_TYPE_ENDPOINT,
         USB_DYNAMIC | USB_DIR_IN,
         USB_EP_ATTR_INT,
-        0x40,
+        1024,
         0x01,
     },

@@ -357,7 +357,7 @@ const static struct uhid_comm_descriptor _hid_comm_desc =
         USB_DESC_TYPE_ENDPOINT,
         USB_DYNAMIC | USB_DIR_OUT,
         USB_EP_ATTR_INT,
-        0x40,
+        1024,
         0x01,
     },
 };
@@ -607,7 +607,7 @@ static rt_size_t _hid_write(rt_device_t dev, rt_off_t pos, const void *buffer, r
         rt_memcpy((void *)report.report,(void *)buffer,size);
         report.size = size;
         hiddev->ep_in->request.buffer = (void *)&report;
-        hiddev->ep_in->request.size = (size+1) > 64 ? 64 : size+1;
+        hiddev->ep_in->request.size = (size+1) > MAX_REPORT_SIZE ? MAX_REPORT_SIZE : size+1;
         hiddev->ep_in->request.req_type = UIO_REQUEST_WRITE;
         rt_usbd_io_request(hiddev->func->device, hiddev->ep_in, &hiddev->ep_in->request);
         return size;
diff --git a/components/drivers/usb/usbdevice/class/hid.h b/components/drivers/usb/usbdevice/class/hid.h
index 4d0f314a1..ea9938220 100644
--- a/components/drivers/usb/usbdevice/class/hid.h
+++ b/components/drivers/usb/usbdevice/class/hid.h
@@ -34,8 +34,8 @@ extern "C" {
 #define USB_HID_REQ_SET_IDLE        0x0a
 #define USB_HID_REQ_SET_PROTOCOL    0x0b

-#define MAX_REPORT_SIZE             64
-#define HID_RX_BUFSIZE              64
+#define MAX_REPORT_SIZE             1024
+#define HID_RX_BUFSIZE              1024

 /* HID Report Types */
 #define HID_REPORT_INPUT            0x01
```

<!-- cn PDF p.15 -->

#### 2.6.3 ADBの例 {#263-adb-example}

<!-- cn PDF p.15 -->

RT-Thread は、PC ファイル転送や USB/TCPIP 経由でシェルを転送するための ADBD (Android Debug Bridge daemon) を提供します。 USB ADB は、WINUSB を使用します。 ADBD は、コントローラーデータを交換するために /dev/winusb にアクセスします。 パッケージのドキュメント: https://packages.rt-thread.org/detail.html?package=adbd ; ソース: https://github.com/heyuanjie87/adbd .
ADBD は、packages/adbd-latest/core/adbusb.c で WINUSB クラスを実装しているため、カスタムクラスで USB を設定できます。推奨 0x0006 に製品 ID を設定し、Rockchip AP ADB と一致して、手動 PC ドライバーのインストールを回避します。

<!-- cn PDF p.16 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            -*- Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0006) USB Product ID
            [ ]   Enable composite device
                  Device type (Using custom class by register interface)  --->
                      (X) Using custom class by register interface
```

<!-- cn PDF p.16 -->

ADBD オンラインパッケージの設定:

<!-- cn PDF p.16 -->

```text
[*] Enable RT-Thread online packages  --->
    RT-Thread online packages  --->
        tools packages  --->
            [*] ADBD: Android Debug Bridge daemon implementation in RT-Thread  --
->
                [ ]   Using TCPIP transfer
                [*]   Using USB transfer
                (1280) Set transfer thread stack size
                [*]   Enable Shell service
                [*]   Enable File service
                (2304)  Set file service thread stack size
                (2000)  Set file service receive timeout(ms)
                [ ]   Enable external MOD
                [ ]   Enable ADB service discover
                      Version (latest)  --->
```

<!-- cn PDF p.16 -->

TCPIP転送を使用して無効に。 TCPIP への ADBD のデフォルトは、USB ADB に影響します。 必要な POSIX サポートの設定:

<!-- cn PDF p.16 -->

```text
RT_USING_LEGACY [=y]
RT_USING_DFS [=y]
DFS_USING_POSIX [=y]
RT_USING_POSIX_FS [=y]
RT_USING_POSIX_DEVIO [=y]
RT_USING_POSIX_STDIO [=y]
RT_USING_POSIX_POLL [=y]
RT_USING_POSIX_SELECT [=y]
RT_USING_POSIX_SOCKET [=y]
```

<!-- cn PDF p.16 -->

ADB プッシュ/プルで必要なファイルシステムを構成する。MSC 自動マウントテーブルセクションを参照してください。設定を保存して終了し、ADBD オンラインパッケージをダウンロードします。

<!-- cn PDF p.17 -->

RK2118 SDKの例:

<!-- cn PDF p.17 -->

```text
~/rt-thread/bsp/rockchip/rk2118$ source ~/.env/env.sh
~/rt-thread/bsp/rockchip/rk2118$ pkgs --update
[Use Gitee server - auto decision based on IP location]
Cloning into '/home/wlf/rt-thread/bsp/rockchip/rk2118/packages/adbd-latest'...
remote: Enumerating objects: 42, done.
remote: Counting objects: 100% (42/42), done.
remote: Compressing objects: 100% (39/39), done.
remote: Total 42 (delta 2), reused 37 (delta 2), pack-reused 0
Receiving objects: 100% (42/42), 10.13 MiB | 1.74 MiB/s, done.
Resolving deltas: 100% (2/2), done.
==============================>  ADBD latest is downloaded successfully.

/home/wlf/rt-thread/bsp/rockchip/rk2118/packages/adbd-latest
==============================>  adbd update done

Operation completed successfully.
```

<!-- cn PDF p.17 -->

ADBD パッケージのソースをRockchip に適応します。

<!-- cn PDF p.17 -->

```text
diff --git a/core/adbusb.c b/core/adbusb.c
index 29455d0..034e9bb 100644
--- a/core/adbusb.c
+++ b/core/adbusb.c
@@ -232,7 +232,7 @@ static rt_err_t _ep_out_handler(ufunction_t func, rt_size_t size)
 static rt_err_t _ep_in_handler(ufunction_t func, rt_size_t size)
 {
     winusb_device_t wd = (winusb_device_t)func->user_data;
-    wd->wrcnt -= size;
+    wd->wrcnt -= wd->ep_in->request.size;
     rt_wqueue_wakeup(&(wd->wq), (void *)POLLOUT);

     return RT_EOK;
@@ -284,13 +284,12 @@ static rt_err_t _interface_handler(ufunction_t func, ureq_t setup)
     return RT_EOK;
 }

-#ifdef RT_USING_POSIX
 static int _ep_alloc_request(uep_t ep)
 {
     int size;

     size = EP_MAXPACKET(ep);
-    ep->buffer = rt_malloc(size);
+    ep->buffer = rt_malloc_align(RT_ALIGN(size, USB_DMA_ALIGN_SIZE),
USB_DMA_ALIGN_SIZE);
     if (!ep->buffer)
         return -1;

@@ -300,7 +299,6 @@ static int _ep_alloc_request(uep_t ep)

     return 0;
 }
-#endif

 static rt_err_t _function_enable(ufunction_t func)
 {
@@ -316,7 +314,7 @@ static rt_err_t _function_enable(ufunction_t func)
         return -1;
     if (_ep_alloc_request(wd->ep_in) != 0)
     {
-        rt_free(wd->ep_out->buffer);
+        rt_free_align(wd->ep_out->buffer);
         return -1;
     }
     _readreq(func, wd);
@@ -331,8 +329,8 @@ static rt_err_t _function_disable(ufunction_t func)
     RT_ASSERT(func != RT_NULL);
     wd = func->user_data;

-    rt_free(wd->ep_out->buffer);
-    rt_free(wd->ep_in->buffer);
+    rt_free_align(wd->ep_out->buffer);
+    rt_free_align(wd->ep_in->buffer);
     wd->ep_out->buffer = 0;
     wd->ep_in->buffer = 0;

diff --git a/services/shell_service.c b/services/shell_service.c
index 6252942..80e6cb0 100644
--- a/services/shell_service.c
+++ b/services/shell_service.c
@@ -344,6 +344,7 @@ static bool send_ready(struct shell_ext *ext, char *args)

 extern int libc_stdio_set_console(const char* device_name, int mode);
 extern int libc_stdio_get_console(void);
+extern int ioctl(int fildes, int cmd, ...);

 static int _shell_open(struct adb_service *ser, char *args)
 {
```

<!-- cn PDF p.18 -->

list_device とマウントを使用して、winusb の作成とファイルシステムのインストールを確認します。

<!-- cn PDF p.18 -->

```text
msh />list_device
device           type         ref count
-------- -------------------- ----------
winusb   Miscellaneous Device 0
usbd     USB Slave Device     0
root     Block Device         1
snor     MTD Device           0
fspi0    Character Device     0
i2c0     I2C Bus              0
pin      Pin Device           0
uart0    Character Device     2

msh />mount
filesystem  device  mountpoint
----------  ------  ----------
devfs       (NULL)  /dev
elm         root    /
```

<!-- cn PDF p.19 -->

PC ADBツール/ドライバは、Adbd-latest/tools にあります。 adb push/pull と adb シェルがサポートされています。 adb シェルを入力すると、コンソールを物理的 UART から USB に切り替えます。

<!-- cn PDF p.19 -->

#### 2.6.4 MSC の例 {#264-msc-example}

<!-- cn PDF p.19 -->

MSC(Mass Storage Class)は、デバイスがファイルをコピーするためのPC上で取り外し可能なUSBドライブとして表示されます。 RK2108例:scons --menuconfigを実行し、マスストレージデバイスを選択します。

<!-- cn PDF p.19 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0007) USB Product ID
            [ ]   Enable composite device
                    Device type (Enable to use device as Mass Storage device)  --
->
            (root) msc class disk name
            (4096) msc buffer length
```

<!-- cn PDF p.19 -->

注:

<!-- cn PDF p.19 -->

1. msc クラスのディスク名を手動で root に設定します。

<!-- cn PDF p.19 -->

2. CONFIG_RT_USING_DFS_MNTTABLEを有効にします。

<!-- cn PDF p.19 -->

3. より大きいmscバッファの長さは通常、コントローラーのスループットを改善します。 512-65536の範囲。 MSCは自動ファイルシステムマウントテーブルに依存します。 列挙なしでは動作するかもしれませんが、読み書きが失敗します。 SDKはLittlefsとFAT / EXFATをサポートしています。 必須ファイルシステムを有効にするには、メニュー設定で、マウントテーブル用のボードレベルのmnt.cを作成します。 構成例:

<!-- cn PDF p.20 -->

```text
RT_USING_DFS [=y] #文件系统总开关 DFS_FILESYSTEMS_MAX [=2] #最大允许的挂载节点数目（即分区数目），因为devfs要占用一个，所以这 个值要>=（需要挂载的物理分区+1） DFS_FILESYSTEM_TYPES_MAX [=2] #最大允许的文件系统数目，支持elmfat和devfs，所以是2 DFS_FD_MAX [=16] #最大可同时操作的文件句柄
RT_USING_DFS_MNTTABLE [=y] #启用自动挂载表
RT_USING_DFS_ELMFAT [=y] #启用elmfat文件系统，兼容fat文件系统
RT_USING_DFS_DEVFS [=y] #启用设备文件系统，可以通过文件接口访问设备驱动
RT_DFS_ELM_MAX_SECTOR_SIZE [=4096] # 设置扇区大小为4096，以兼容底层spi flash的擦除块大 小
```

<!-- cn PDF p.20 -->

RK2108 EVBの参照:bsp/rockchip/rk2108/board/rk2108d_evb/mnt.c

<!-- cn PDF p.20 -->

```text
#ifdef RT_USING_DFS_MNTTABLE
#include <dfs_fs.h>

#define PARTITION_ROOT          "root"

/********************* Private Variable Definition ***************************/
/** @defgroup MNT_Private_Variable Private Variable
 *  @{
 */

/**
 * @brief  Config mount table of filesystem
 * @attention The mount_table must be terminated with NULL, and the partition's
name
 * must be the same as above.
 */
const struct dfs_mount_tbl mount_table[] =
{
    {PARTITION_ROOT, "/", "elm", 0, 0},
#if defined(RT_USING_LITTLEFS) && defined(RT_USING_SPINAND)
    {"spinand0", "/nand", "lfs", 0, 0},
#elif defined(RT_USING_SDIO0) && defined(RT_SDCARD_MOUNT_POINT)
    {"sd0", RT_SDCARD_MOUNT_POINT, "elm", 0, 0},
#endif
    {0}
};
#endif
```

<!-- cn PDF p.20 -->

dfs_mount_tblの構造:

<!-- cn PDF p.20 -->

```text
/* mount table */
struct dfs_mount_tbl
{
    const char   *device_name;    /* 设备节点名 */
    const char   *path;           /* 挂载点目录 */
    const char   *filesystemtype; /* 文件系统名字(elm对应fat) */
    unsigned long rwflag;         /* rw(1为读写，0为只读，elm不支持这个标识，填0) */
    const void   *data;           /* 文件系统私有数据(elm不支持，填0) */
};
```

<!-- cn PDF p.20 -->

MSCの操作:

<!-- cn PDF p.21 -->

PC接続なしで起動した後、ルートはローカルにマウントされ、デバイスはそれを読み書きすることができます。 USB接続では、ドライバーはローカルにrootをアンマウントします。 デバイスはアクセスできません。PCがUSBドライブを見、アクセスします。 切断時に、ドライバーはルートをマウントし、ローカルにそれをリマウントします。

<!-- cn PDF p.21 -->

#### 2.6.5 UAC1の例 {#265-uac1-example}

<!-- cn PDF p.21 -->

UAC(USBオーディオクラス)は、デバイスをPC/ホスト用の外部サウンドカードにします。 SDKは、V2.0ではなくUAC V1.0をサポートしています。 RT-Thread v3.1.x の設定:

<!-- cn PDF p.21 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [ ] Using USB host
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0019) USB Product ID
            [ ]   Enable composite device
                    Device type (Enable to use device as UAC1 device)  --->
            (es8388p) uac1 playback card name
            (pdmc) uac1 capture card name
            [ ]   Enable to use pll compensation for clock synchronization
```

<!-- cn PDF p.21 -->

UAC1 の設定、RT-Thread v4.1.x:

<!-- cn PDF p.21 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [ ] Using USB host
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0019) USB Product ID
            [ ]   Enable composite device
                    Device type (Enable to use device as UAC1 device)  --->
            (es8388p) uac1 playback card name
            (pdmc) uac1 capture card name
            [ ]   Enable to poll ep first transfer status
```

<!-- cn PDF p.21 -->

UAC1 + HIDコンポジット構成(RT-Thread v4.1.x)。 注意:

<!-- cn PDF p.21 -->

1. UAC1が有効になっている場合、VADを無効にします。#CONFIG_RT_USING_VADは設定されていません。

<!-- cn PDF p.21 -->

2. RT_USB_AUDIO_P_NAMEは、物理的な再生装置と一致しなければなりません。オーディオハードウェアに適応します。 RK2108リファレンスはes8388pを使用します。

<!-- cn PDF p.22 -->

3. RT_USB_AUDIO_C_NAMEは録音ハードウェアに一致しなければなりません。 RK2108の参照はpdmcを使用します。

<!-- cn PDF p.22 -->

4. RT_USB_AUDIO_PLL_COMPENSATIONは、再生のための動的デバイスクロック調整を可能にします。 USBホストSOFとデバイスI2Sは、バッファオーバーラン/アンダーランを引き起こすことができる異なるクロックを持っています。 補償は、Windows / Linux / MAC OSの独立して、処理速度をホストし、互換性を改善します。 それはSoC固有のクロックソフトウェアを必要とし、クロック設計で制約を受ける可能性があります。 現在、主にRK2108。

<!-- cn PDF p.22 -->

5. RT_USB_AUDIO_USING_EP_POLLは、ストリームの開始を検出するためにHALオーディオエンドポイントポーリングと中断を置き換えます。 合成UAC1(例えば、UAC1 + HID)のために、デフォルトでホスト動作に応じて、可能なエンドポイント割込み嵐を避けることができます。 ポーリングはレイテンシを追加します:EP_STATUS_POLL_INTERVAL_MSのデフォルトは5msに、遅延に敏感な製品のための調整。

<!-- cn PDF p.22 -->

6. RT-Thread v3.1.x UAC1 はデフォルトでポーリングを欠いています。 パッチ: https://redmine.rock-chips.com/attachments/1217535 。 再生デバイスを欠損すると、列挙が実行できなくなります。 録画デバイスが不足していると、障害が発生します。 UAC1 チェックサウンドデバイスを有効にする前に、list_device チェックします。 RK2108 たとえば、再生および pdmc のレコード (ソースの es8388p から異なる) で動作します。 不在の場合、オーディオ設定メニューを有効にしてください。

<!-- cn PDF p.22 -->

```text
msh />list_device
device          type         ref count
------- -------------------- ----------
es8311c Sound Device         0
es8311p Sound Device         1
audpwmp Sound Device         0
pdmc    Sound Device         0
adcc    Sound Device         0
usbd    USB Slave Device     0
root    Block Device         1
snor    MTD Device           0
pwm0    Miscellaneous Device 0
dmac0   Miscellaneous Device 0
i2c0    I2C Bus              0
pin     Miscellaneous Device 0
uart2   Character Device     0
uart0   Character Device     2
```

<!-- cn PDF p.22 -->

#### 2.6.6 UVC例 {#266-uvc-example}

<!-- cn PDF p.22 -->

UVC(USBビデオクラス)はUSBビデオキャプチャデバイスを作ります。 Rockchip RT-Thread は、UVC 1.1 を実装し、MJPEG/YUYV と最大 3 つの UVC 複合チャネルをサポートしています。 制限事項:

<!-- cn PDF p.22 -->

1. バルクのみ、ISOCなし。

<!-- cn PDF p.22 -->

2. RK625 のみ。

<!-- cn PDF p.23 -->

UVC 構成:

<!-- cn PDF p.23 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0007) USB Product ID
            [*]   Enable composite device
            [*]     Enable to use device as UVC device
            [*]   Use to UVC device as RGB
            [ ]   Use to UVC device as DEPTH
            [ ]   Use to UVC device as IR
            (10240) uvc device max buffer length
```

<!-- cn PDF p.23 -->

注:

<!-- cn PDF p.23 -->

1. ハードウェアに応じてRGB/DEPTH/IRの設定。RK625はRGB UVCをサポートしています;RK625 + RK1608は3つのUVCチャネルをサポートしています。

<!-- cn PDF p.23 -->

2. uvc デバイス max バッファ長は 4K–16K に対応しています。UVC は RT-Thread USB Framework 上にスレッド、ドライバー、バッファ管理、例外処理が組み込まれています。

<!-- cn PDF p.23 -->

![中国のソース図(p.23)](/assets/localized/figures/en/8be9f0480af8629f726c.webp)

*中国語のソース図(p.23)*

<!-- cn PDF p.23 -->

図6. UVCアーキテクチャ。

<!-- cn PDF p.24 -->

各UVCチャンネルには、VC/VSリクエストを扱う独自のスレッドがあります。ドライバは、ディスクリプタ/解像度を定義し、バッファの状態を管理し、ビデオ転送をスケジュールし、例外を処理する。 スレッド/ドライバーはRT-スレッドOSイベントと通信します。 USB IOを介してUVC / USBドライバ。 ログを調べるには、デバイスをオープンカメラで起動し、カメラの初期化後にシリアルログを観察します。

<!-- cn PDF p.24 -->

```text
[...1...]
INF: uvc(1) set format fcc 1196444237 width 640 height 480
VIDEO_OPEN(1)
INF: uvc(1) open camera device...
Open camera id width height 1 640 480
[...2...]
INF: uvc(1) buffer(0) addr 0x2006787c
INF: uvc(1) buffer(1) addr 0x2006987c
INF: uvc(1) buffer(2) addr 0x2006b87c
INF: uvc(1) buffer(3) addr 0x2006d87c
INF: uvc(1) mjpeg header addr 0x20087c00
INF: uvc(1) buffer size 8064
[...]
[...3...]
VIDEO_CLOSE(1)
INF: uvc(1) close camera device...
Close camera id 1
close rgb success
[...]
[...4...]
uvc(1) buffer: (0-1) (1-1) (2-1) (3-2)
ERR: uvc(1) buffer overflow irq 0x000100f0
```

<!-- cn PDF p.24 -->

ログ1: カメラFCC、幅/高さ。 ログ2:リングバッファカウント、アドレスとサイズ; MJPEGは、ヘッダバッファ情報を追加して印刷します。 両方のログの後、センサーデータはバッファスケジューリングとホスト転送を引き起こします。 ログ3:ホストはカメラを閉じます。 ログ4:AMCAP / GUVCViewは、終了時にEP Haltだけを送信できます。 EP HaltはUVCバッファオーバーフローをトリガーします。 管理者はバッファチャネルを閉じ、USB転送を停止します。

<!-- cn PDF p.24 -->

#### 2.6.7 WINUSBの例 {#267-winusb-example}

<!-- cn PDF p.24 -->

WINUSBはWindowsの一般的なUSBドライバで、別のドライバのインストールなしでバルク転送を提供します。 構成:

<!-- cn PDF p.25 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [ ] Using USB host
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0007) USB Product ID
            [ ]   Enable composite device
                    Device type (Enable to use device as winusb device)  --->
            ({6860DC3C-C05F-4807-8807-1CA861CC1D66}) Guid for winusb
            (16384) winusb transfer length
```

<!-- cn PDF p.25 -->

list_deviceはWINUSBを示します:

<!-- cn PDF p.25 -->

```text
msh />list_device
device           type         ref count
-------- -------------------- ----------
winusb   Miscellaneous Device 0
usbd     USB Slave Device     0
```

<!-- cn PDF p.25 -->

RockchipPCテストデモ:https://redmine.rock-chips.com/attachments/1213728

<!-- cn PDF p.25 -->

#### 2.6.8 CDC_VCOM 例 {#268-cdc_vcom-example}

<!-- cn PDF p.25 -->

CDC_VCOMはホストの送受信のためのCDC-ACMに基づいてUSBのバーチャル シリアル ポートを取付けます。 構成:

<!-- cn PDF p.25 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
            [ ] Using USB host
            [*] Using USB device
            (4096) usb thread stack size
            (0x2207) USB Vendor ID
            (0x0007) USB Product ID
            [ ]   Enable composite device
                    Device type (Enable to use device as CDC device)  --->
            (512) virtual com thread stack size
            (128) virtual com rx buffer size
            [ ]   Enable to use dma for vcom tx
            (32021919830108) serial number of virtual co
            (14)  serial number length of virtual com
            (1000) tx timeout(ticks) of virtual com
```

<!-- cn PDF p.25 -->

RT-Thread 3.1.x USB システム コンソールの変更:

<!-- cn PDF p.25 -->

```text
diff --git a/components/libc/compilers/newlib/libc.c b/components/libc/compilers/newlib/libc.c
index 2234c36f98..07ba2bafeb 100644
--- a/components/libc/compilers/newlib/libc.c
+++ b/components/libc/compilers/newlib/libc.c
@@ -23,6 +23,7 @@ int   _EXFUN(putenv,(char *__string));

 int libc_system_init(void)
 {
+    rt_console_set_device("vcom");
 #if defined(RT_USING_DFS) & defined(RT_USING_DFS_DEVFS) & defined(RT_USING_CONSOLE)
     rt_device_t dev_console;

@@ -47,4 +48,4 @@ int libc_system_init(void)

     return 0;
 }
-INIT_COMPONENT_EXPORT(libc_system_init);
+INIT_APP_EXPORT(libc_system_init);
```

<!-- cn PDF p.26 -->

RT-Thread 4.1.x USB システム コンソールの変更は POSIX の設定を必要とします:

<!-- cn PDF p.26 -->

```text
RT_USING_POSIX_FS [=y]
RT_USING_POSIX_DEVIO [=y]
RT_USING_POSIX_STDIO [=y]
diff --git a/components/libc/posix/io/stdio/libc.c b/components/libc/posix/io/stdio/libc.c
index cc891574f3..b12e24610b 100644
--- a/components/libc/posix/io/stdio/libc.c
+++ b/components/libc/posix/io/stdio/libc.c
@@ -20,6 +20,7 @@

 int libc_system_init(void)
 {
+    rt_console_set_device("vcom");
 #ifdef RT_USING_POSIX_STDIO
     rt_device_t dev_console;

@@ -31,7 +32,8 @@ int libc_system_init(void)
 #endif /* RT_USING_POSIX_STDIO */
     return 0;
 }
-INIT_COMPONENT_EXPORT(libc_system_init);
+INIT_APP_EXPORT(libc_system_init);
```

<!-- cn PDF p.26 -->

CDC_VCOMの互換性:Rockchipデバイスは、ホストからシリアルデータを受信しますが、正しく送信できません。 修正:

<!-- cn PDF p.26 -->

```text
Subject: [PATCH] [COMPONENTS]: drivers: usb: cdc_vcom: Fix connected state
The current cdc vcom driver depends the setup wValue of
the request CDC_SET_CONTROL_LINE_STATE to set the connected
state. Refer to CDC Spec V1.2 Chapter 6.3.12 SetControlLineState,
the Bit0 of the wValue is used to indicates to DCE if DTE
(Data Terminal Equipment, for example, a Personal Computer)
is present or not. However, some DTE always set the Bit0 of
the wValue to 0, this cause cdc vcom failed to send message to
DTE. This patch ignores the Bit0 of wValue, and set the
connected state to true directly if it receives the request
CDC_SET_CONTROL_LINE_STATE.

diff --git a/components/drivers/usb/usbdevice/class/cdc_vcom.c b/components/drivers/usb/usbdevice/class/cdc_vcom.c
index df5e03f54c..e201742747 100644
--- a/components/drivers/usb/usbdevice/class/cdc_vcom.c
+++ b/components/drivers/usb/usbdevice/class/cdc_vcom.c
@@ -463,7 +463,7 @@ static rt_err_t _interface_handler(ufunction_t func, ureq_t setup)
         _cdc_get_line_coding(func->device, setup);
         break;
     case CDC_SET_CONTROL_LINE_STATE:
-        data->connected = (setup->wValue & 0x01) > 0?RT_TRUE:RT_FALSE;
+        data->connected = RT_TRUE;
         RT_DEBUG_LOG(RT_DEBUG_USB, ("vcom state:%d \n", data->connected));
         dcd_ep0_send_status(func->device->dcd);
         break;
```

<!-- cn PDF p.27 -->

#### 2.6.9 デバイス速度の設定 {#269-device-speed-configuration}

<!-- cn PDF p.27 -->

デバイスは高速にデフォルト設定されます。UAC製品では、フルスピードを強制するには、#define RT_USING_USBD_SPEED_FULLを設定します。

<!-- cn PDF p.27 -->

#### 2.6.10 エンドポイント FIFO 構成 {#2610-endpoint-fifo-configuration}

<!-- cn PDF p.27 -->

エンドポイント FIFO は、コントローラーのハードウェアリソースです。すべての Rx エンドポイントは 1 つの RxFIFO を共有し、各 Tx エンドポイントには独自の TxFIFO があります。 設定はDWC2装置アダプターおよび板コードにあります。 RK2118 のデフォルトは rt-thread/bsp/rockchip/rk2118/board/common/board_base.c の 2 BULK、2 ISOC および 2 INT のエンドポイントの g_usb_ep_pool を定義します。 他社の複合機では、エンドポイントカウント/タイプを実際のニーズに合わせます。

<!-- cn PDF p.28 -->

```text
#ifdef RT_USING_USB_DEVICE
RT_WEAK struct ep_id g_usb_ep_pool[] =
{
    { 0x0,  USB_EP_ATTR_CONTROL,    USB_DIR_INOUT,  64,   ID_ASSIGNED   },
    { 0x1,  USB_EP_ATTR_BULK,       USB_DIR_IN,     1024, ID_UNASSIGNED },
    { 0x2,  USB_EP_ATTR_BULK,       USB_DIR_OUT,    512,  ID_UNASSIGNED },
    { 0x3,  USB_EP_ATTR_ISOC,       USB_DIR_IN,     1024, ID_UNASSIGNED },
    { 0x4,  USB_EP_ATTR_ISOC,       USB_DIR_OUT,    512,  ID_UNASSIGNED },
    { 0x5,  USB_EP_ATTR_INT,        USB_DIR_IN,     64,   ID_UNASSIGNED },
    { 0x6,  USB_EP_ATTR_INT,        USB_DIR_OUT,    64,   ID_UNASSIGNED },
    { 0xFF, USB_EP_ATTR_TYPE_MASK,  USB_DIR_MASK,   0,    ID_ASSIGNED   },
};
#endif
```

<!-- cn PDF p.28 -->

ハラールフィフコンフィギュレーション:rt-thread/bsp/rockchip/common/drivers/drv_usbd.c。 HAL_PCDEx_SetRxFiFoはRxFIFO、HAL_PCDEx_SetTxFiFoセットTxFIFO、両方使用4バイト単位。

<!-- cn PDF p.28 -->

```text
static void usb_pcd_lowlevel_hw_init(struct PCD_HANDLE *pcd)
{
    uint8_t i;

    /* Initialize Low Level Driver */
    HAL_PCD_Init(pcd);

#ifndef RT_USB_DEVICE_UVC
    HAL_PCDEx_SetRxFiFo(pcd, 0x118);
#else
    /*
     * Set smaller RxFiFo for 3 * UVC interfaces, then
     * it can assign enough TxFiFo size (1024 Bytes)
     * for each UVC streaming IN endpoint to get higher
     * performance.
     */
    HAL_PCDEx_SetRxFiFo(pcd, 0x8C);
#endif

    /* Set TxFIFOs according to the g_usb_ep_pool array */
    for (i = 0; i < pcd->cfg.epNum + 1; i++)
    {
        if (g_usb_ep_pool[i].addr == 0xFF)
            break;

        if (g_usb_ep_pool[i].dir == USB_DIR_IN || g_usb_ep_pool[i].dir ==
USB_DIR_INOUT)
            HAL_PCDEx_SetTxFiFo(pcd, g_usb_ep_pool[i].addr,
                                (g_usb_ep_pool[i].maxpacket >> 2));
    }

    HAL_PCD_Start(pcd);
}
```

<!-- cn PDF p.29 -->

#### 2.6.11 VBUSの検出 {#2611-vbus-detection}

<!-- cn PDF p.29 -->

3つの方法:
- GPIOの検出:USB_VBUS_PIN;RK2118のevbの参照rt-thread/bsp/rockchip/rk2118/board/evb/board.h。
- PMICの検出:RT_USING_USB_PMIC_VBUS;RK2108 recording_penの参照rt-thread/bsp/rockchip/rk2108/board/recording_pen_v10/board.h。
- USB PHYの検出:RT_USING_BVALID_IRQ;RK2118のiotestの参照rt-thread/bsp/rockchip/rk2118/board/iotest/board.h。

<!-- cn PDF p.29 -->

### 2.7 USBホストの例 {#27-usb-host-examples}

<!-- cn PDF p.29 -->

#### 2.7.1 ホストMSC例 {#271-host-msc-example}

<!-- cn PDF p.29 -->

MSC コンポーネント構成をホスト:

<!-- cn PDF p.29 -->

```text
RT-Thread Components  --->
    Device Drivers  --->
        Using USB  --->
        [*] Using USB host
        [*]   Enable Udisk Drivers
        (/)     Udisk mount dir (NEW)
        [ ]   Enable HID Drivers (NEW)
        [ ] Using USB device
        (4096) usb thread stack size
```

<!-- cn PDF p.29 -->

実際のチップコントローラーとRT-Threadバージョンのホストアダプタを設定します。 RT-Thread v3.1.x:

<!-- cn PDF p.29 -->

```text
RT-Thread rockchip common drivers  --->
    RT-Thread rockchip USB Host driver  --->
        [ ] DWC2 HCD Support
        [ ] EHCI HCD Support
        [ ] OHCI HCD Support
```

<!-- cn PDF p.29 -->

注:

<!-- cn PDF p.29 -->

1. DWC2 HCD サポートはDWC2のアダプターを選びます。

<!-- cn PDF p.29 -->

2. EHCI HCD サポートとOHCI HCDサポートは、USB2ホストEHCI / OOHCIアダプタを選択します。

<!-- cn PDF p.30 -->

RT-Thread v4.1.x から、ホストアダプタの設定は、一般的なプラットフォームドライバからチップドライバーに移動し、複数の同時ホストポートをサポートしました。 RK3506 の例では、ホストとして OTG0/1 を挙げます。

<!-- cn PDF p.30 -->

```text
RT-Thread rockchip RK3506 drivers  --->
    Enable USB HOST  --->
        [*] Enable USB OTG HOST
        [*]   Enable USB OTG0 HOST
        [*]   Enable USB OTG1 HOST
```

<!-- cn PDF p.30 -->

MSC で必要なファイルシステム構成:

<!-- cn PDF p.30 -->

```text
RT-Thread Components  --->
    [*] DFS: device virtual file system  ----
        [*]   Enable elm-chan fatfs
            elm-chan's FatFs, Generic FAT Filesystem Module  --->
```

<!-- cn PDF p.30 -->

RT-Thread は、現在 FAT-32 USB ドライブのみに対応しています。 必要なキャッシュ構成:

<!-- cn PDF p.30 -->

```text
RT-Thread rockchip common drivers  --->
    [*] Enable cache
```

<!-- cn PDF p.30 -->

ホストMSC登録/列挙:

<!-- cn PDF p.31 -->

![中国のソース図(p.31)](/docs/rockchip-rtthread-usb/assets/cn-p031-figure-01.webp)

*中国語のソース図(p.31)*

図 API/シーケンス トランスクリプション(元の識別子と番号付け;実行可能コードではない)

```text
rt_device_register("usbh")
rt_usb_host_init()
rt_usbh_hub_init()
rt_usbh_class_driver_init()
rt_usbh_class_driver_register()
rt_device_init()
usb_hcd_init()
rt_usbh_hub_port_change()
rt_usbh_alloc_instance()
rt_usbh_hub_get_port_status()
rt_usbh_attach_instance()
rt_usbh_class_driver_find()
rt_usbh_class_driver_enable()
```

<!-- cn PDF p.31 -->

図7. 適用 MSCのアクセス順序:

<!-- cn PDF p.31 -->

![中国のソース図(p.31)](/docs/rockchip-rtthread-usb/assets/cn-p031-figure-02.webp)

*中国語のソース図(p.31)*

図 API/シーケンス トランスクリプション(元の識別子と番号付け;実行可能コードではない)

```text
open()
read() -> dfs_file_read() -> dfs_elm_read() -> f_read() -> disk_read()
  -> rt_device_read() -> rt_udisk_read() -> rt_usb_hcd_pipe_xfer() -> drv_pipe_xfer()
write() -> dfs_file_write() -> dfs_elm_write() -> f_write() -> disk_write()
  -> rt_device_write() -> rt_udisk_write() -> rt_usb_hcd_pipe_xfer() -> drv_pipe_xfer()
```

<!-- cn PDF p.31 -->

図8. MSCデバイスへのアプリケーションアクセス

<!-- cn PDF p.32 -->

#### 2.7.2 ホスト VBUS 制御 {#272-host-vbus-control}

<!-- cn PDF p.32 -->

VBUS 5V 出力は GPIO で制御できます。ボードヘッダーに対応する GPIOBANK_PIN マクロを追加します。

<!-- cn PDF p.32 -->

1. USB2.0 OTGホストVBUS GPIO:RK3506 EVB1は、bsp/rockchip/rk3506-32/board/evb1/board.hでVBUSを定義します。

<!-- cn PDF p.32 -->

```text
#define USB_OTG_HOST0_VBUS_PIN        BANK_PIN(GPIO_BANK1, 20)
#define USB_OTG_HOST1_VBUS_PIN        BANK_PIN(GPIO_BANK1, 24)
```

<!-- cn PDF p.32 -->

2. USB2.0 ホスト VBUS GPIO: RK3568 EVB1 は bsp/rockchip/rk3568-32/board/rk3568_evb1/board.h の VBUS を定義します。

<!-- cn PDF p.32 -->

```text
#define USB_HOST_VBUS_PIN        BANK_PIN(GPIO_BANK0, 6)
```


## ソースからの技術的なリンク {#technical-links-from-the-source}

- [PDF参照1](https://www.rt-thread.org/document/site/programming-manual/device/device/)
- [PDF参照2](https://www.rt-thread.org/qa/forum.php?mod=viewthread&tid=5651&highlight=usb)
- [PDF参照3](https://github.com/RT-Thread/IoT_Board/tree/master/examples/10_component_usb_mouse)
- [PDF参照4](https://redmine.rock-chips.com/attachments/1758822)
- [PDF参照5](https://packages.rt-thread.org/detail.html?package=adbd)
- [PDF参照6](https://github.com/heyuanjie87/adbd)
- [PDF参照7](https://redmine.rock-chips.com/attachments/1217535)
- [PDF参照8](https://redmine.rock-chips.com/attachments/1213728)

{% endraw %}
