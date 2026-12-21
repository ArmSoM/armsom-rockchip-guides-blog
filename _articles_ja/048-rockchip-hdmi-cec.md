---
title: 'Rockchip HDMI-CEC 完全ガイド: Android HAL、Linux cec-ctl、メッセージ フローおよびデバッグ'
description: 'Rockchip HDMI-CEC 完全ガイド: Android HAL、Linux cec-ctl、メッセージ フローおよびデバッグ'
translation_key: 048-rockchip-hdmi-cec
slug: 048-rockchip-hdmi-cec
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
tags:
- HDMI-CEC
- Rockchip
- アンドロイド
- HAL
- Linux
- cec-ctl
keywords: ArmSoM Rockchip HDMI CEC Android HAL Linux cec-ctl
excerpt: 'Rockchip HDMI-CEC 完全ガイド: Android HAL、Linux cec-ctl、メッセージ フローおよびデバッグ'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip HDMI-CEC 完全ガイド: Android HAL、Linux cec-ctl、メッセージ フローおよびデバッグ

これは、中国語 V1.1.0 PDF (39 ページ) に基づく Rockchip HDMI-CEC プラットフォーム リファレンスです。英語の原本は提供されませんでした。英語とロシア語は技術本文を完全に翻訳しており、3 か国語すべてで中国語ソースの図とローカライズされた代替テキストが使用されています。このソースは、Android 5.x 以降、Linux カーネル 4.4/4.19、および RK322X/RK3328/RK3368/RK3399/RK3288 をカバーしています。これは、現在のすべての BSP または ArmSoM ボードでのサポートを確立するものではありません。実際の SoC、HDMI CEC 配線、HAL、CEC ドライバー、Android サービス、スタンバイ ファームウェアを確認します。 ArmSoM ハードウェアまたは TV の互換性テストは実行されませんでした。ログとプロシージャはソースの例です。

[編集メモ](/docs/rockchip-hdmi-cec/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. . CEC導入事例 {#1-cec-introduction}

### 1.1 CEC の意味 {#11-what-cec-means}

CEC は Consumer Electronics Control の略です。 HDMI で接続された家庭用オーディオビジュアル機器の高度な制御を提供し、ユーザーは 1 つのリモコンで相互接続されたデバイスを制御できます。

![中国産の原料、p.の技術的な図。 日 時](/assets/localized/figures/en/4c7735dafa07fb598492.webp)

図に示すように、テレビのリモコンまたはセットトップ ボックスのリモコンのいずれかで、テレビとボックスの両方を制御できます。

### 1.2 CEC プロトコルの概要 {#12-cec-protocol-overview}

CEC は、すべてのオーディオビジュアル ソースが直接的または間接的にルート ディスプレイに接続していることを前提としています。 HDMI 接続はトップダウン ツリーを形成します。ディスプレイがルート、スイッチング デバイスがブランチ、ソースがリーフです。 CEC がアドレス指定して制御できるように、すべてのデバイスに 1 つの物理アドレスが必要です。ソフトウェアは、EDID を使用して CEC ネットワーク全体に物理アドレスを割り当てます。

![中国産の原料、p.の技術的な図。 日 時](/assets/localized/figures/en/11793de7a0a49289f119.webp)

CEC バス上のすべてのデバイスは、そのタイプを識別する論理アドレスをバインドする必要があります。各論理アドレスは、アドレス 15 を除き、1 つのデバイスのみに属することができます。ほとんどのデバイスは 1 つの論理アドレスを使用します。いくつかは最大 2 つまで使用できます。

![中国産の原料、p.の技術的な図。 5月5日](/docs/rockchip-hdmi-cec/assets/cn-p5-1.webp)

| 住所 | デバイス |
| --- | --- |
| 0 | TV |
| 1 | 録音装置1 |
| 2 | 録音装置2 |
| 3 | チューナー1 |
| 4 | 再生デバイス1 |
| 5 | オーディオシステム |
| 6 | チューナー2 |
| 7 | チューナー3 |
| 8 | 再生デバイス2 |
| 9 | 録音装置3 |
| 10 | チューナー4 |
| 11 | 再生デバイス3 |
| 12 | 予約済み |
| 13 | 予約済み |
| 14 | 特定の用途 |
| 15 | 未登録 (開始者) / ブロードキャスト (宛先) |

論理アドレスの割り当てを以下に示します。同一の SRC アドレスと DST アドレスを持つ POLL MSG は、別のデバイスがそのアドレスをすでに占有しているかどうかをチェックします。

![中国産の原料、p.の技術的な図。 6 の 6](/docs/rockchip-hdmi-cec/assets/cn-p6-1.webp)

CEC デバイスは、CEC メッセージを送信することによって通信します。

![中国産の原料、p.の技術的な図。 6 の 6](/docs/rockchip-hdmi-cec/assets/cn-p6-2.webp)

CEC メッセージには 1 つ以上のブロックが含まれます。各ブロックには 8 つのヘッダー/データ ビット、EOM ビット、および ACK ビットがあります。 EOM=1 は、それ以上データのない最終ブロックをマークします。送信者は ACK を 1 に設定します。メッセージを正常に受信した受信者は、メッセージを肯定応答として 0 に設定します。

![中国産の原料、p.の技術的な図。 6 の 6](/docs/rockchip-hdmi-cec/assets/cn-p6-3.webp)

ヘッダー ブロックは最初のブロックです。上位 4 つの情報ビットには送信者の論理アドレスが含まれ、下位 4 つの情報ビットには宛先アドレスが含まれます。データ ブロックには、その情報ビットにオペコードまたはパラメータが含まれています。

## 2. . CEC導入事例 {#2-cec-implementation}

### 2.1 Android CEC フレームワーク {#21-android-cec-framework}

#### 2.1.1 フレームワークの概要 {#211-framework-overview}

多くのメーカーが HDMI-CEC を実装しているため、ベンダー間の運用が可能になります。ただし、実装と機能の違いにより、完全な互換性は妨げられます。 CEC 対応として宣伝されている 2 つの製品は、必ずしも相互運用できるわけではありません。 Android TIF (TV 入力フレームワーク) を使用すると、HDMI-CEC は互換性の問題を最小限に抑えながら、接続されたデバイス間の通信を可能にします。 Android では、この目的のために HdmiControlService が導入されました。 Android エコシステムの一部として、すべてのベンダーに標準の HDMI-CEC 実装を提供し、非互換性を減らすことを目的としています。以前は、ベンダーは独自の実装を開発するか、サードパーティのソリューションを使用していました。ソースでは、HdmiControlService は、互換性調査と経験豊富な業界パートナーからの提案に基づいて、広く使用されている HDMI-CEC デバイスでテストされた Android サービスであると説明されています。これは、標準と、すでにユーザーの家にある製品に必要な修正とのバランスをとります。これらはソース ステートメントであり、この記事のために実行された互換性テストではありません。

##### 2.1.1.1 HdmiControlサービス {#2111-hdmicontrolservice}

HdmiControlService は、TIF、オーディオ サービス、電源管理、その他のシステム コンポーネントと連携して CEC を実装します。この図は、カスタム CEC コントローラーからよりシンプルな HDMI-CEC ハードウェア抽象化レイヤーへの移行を示し、HDMI 制御サービスの詳細を示しています。主要なコンポーネントは次のとおりです。

HdmiControlManager は、承認されたアプリケーションに API を提供します。 TV 入力マネージャーやオーディオ サービスなどのシステム サービスは、このクラスを直接使用できます。

ソースパス:

```text
frameworks/base/core/java/android/hardware/hdmi
```

このサービスは、複数の論理デバイス タイプをサポートするように設計されています。

ソースパス:

```text
frameworks/base/services/core/java/com/android/server/hdmi
```

HDMI-CEC は、HAL を介してハードウェアにアクセスし、プロトコルとシグナリングにおけるデバイスの違いを抽象化します。ベンダーは、既存のインターフェイス定義を使用して独自の HAL を実装できます。

![中国産の原料、p.の技術的な図。 日 時 分](/docs/rockchip-hdmi-cec/assets/cn-p8-1.webp)

![中国産の原料、p.の技術的な図。 日 時 分](/docs/rockchip-hdmi-cec/assets/cn-p8-2.webp)

##### 2.1.1.2 HDMI-CEC HAL {#2112-hdmi-cec-hal}

操作するCECサービスのために、Androidの定義に従ってHDMI-CEC HALを実装します。 ハードウェアの差異を抽象化し、APIによる配分、読み込み、書き込みなどの生の操作を公開します。 デバイスメーカーは、これらの API をサポートしなければなりません。 TX/RX/events:

send_message

register_event_callback

情報:

get_physical_address

get_version

get_vendor_id

get_port_info

論理アドレス:

add_logical_address

clear_logical_address

状態:

is_connected; set_option

set_audio_return_channel

HDMI-CEC HAL API 定義からの抜粋:

```text
#ifndef ANDROID_INCLUDE_HARDWARE_HDMI_CEC_H
#define ANDROID_INCLUDE_HARDWARE_HDMI_CEC_H


...

/*
 * HDMI-CEC HAL interface definition.
 */
typedef struct hdmi_cec_device {
   /**
   * Common methods of the HDMI-CEC device. This *must* be the first member of
   * hdmi_cec_device as users of this structure will cast a hw_device_t to
hdmi_cec_device
   * pointer in contexts where it's known the hw_device_t references a
hdmi_cec_device.

   */
   struct hw_device_t common;

   /*
   * (*add_logical_address) passes the logical address that will be used
   * in this system.
   *
   * HAL may use it to configure the hardware so that the CEC commands
addressed
   * the given logical address can be filtered in. This method can be called
   * as many times as necessary in order to support multiple logical devices.
   * addr should be in the range of valid logical addresses for the call
   * to succeed.

   *
   * Returns 0 on success or -errno on error.
   */
   int (*add_logical_address)(const struct hdmi_cec_device* dev,
cec_logical_address_t addr);

   /*
   * (*clear_logical_address) tells HAL to reset all the logical addresses.
   *
   * It is used when the system doesn't need to process CEC command any more,
   * hence to tell HAL to stop receiving commands from the CEC bus, and change
    * the state back to the beginning.
    */
   void (*clear_logical_address)(const struct hdmi_cec_device* dev);


   /*
    * (*get_physical_address) returns the CEC physical address. The
    * address is written to addr.
    *
    * The physical address depends on the topology of the network formed
    * by connected HDMI devices. It is therefore likely to change if the cable
    * is plugged off and on again. It is advised to call get_physical_address
    * to get the updated address when hot plug event takes place.
    *
    * Returns 0 on success or -errno on error.
    */

   int (*get_physical_address)(const struct hdmi_cec_device* dev, uint16_t*
addr);

   /*
    * (*send_message) transmits HDMI-CEC message to other HDMI device.
    *
    * The method should be designed to return in a certain amount of time not
    * hanging forever, which can happen if CEC signal line is pulled low for
    * some reason. HAL implementation should take the situation into account
    * so as not to wait forever for the message to get sent out.
    *
    * It should try retransmission at least once as specified in the standard.
    *

    * Returns error code. See HDMI_RESULT_SUCCESS, HDMI_RESULT_NACK, and
    * HDMI_RESULT_BUSY.
    */
   int (*send_message)(const struct hdmi_cec_device* dev, const cec_message_t*);

   /*
    * (*register_event_callback) registers a callback that HDMI-CEC HAL
    * can later use for incoming CEC messages or internal HDMI events.
    * When calling from C++, use the argument arg to pass the calling object.
    * It will be passed back when the callback is invoked so that the context
    * can be retrieved.
    */

   void (*register_event_callback)(const struct hdmi_cec_device* dev,
         event_callback_t callback, void* arg);

   /*
    * (*get_version) returns the CEC version supported by underlying hardware.
    */
   void (*get_version)(const struct hdmi_cec_device* dev, int* version);

   /*
    * (*get_vendor_id) returns the identifier of the vendor. It is
    * the 24-bit unique company ID obtained from the IEEE Registration
    * Authority Committee (RAC).
    */

   void (*get_vendor_id)(const struct hdmi_cec_device* dev, uint32_t*
vendor_id);
   /*
   * (*get_port_info) returns the hdmi port information of underlying hardware.
   * info is the list of HDMI port information, and 'total' is the number of

   * HDMI ports in the system.
   */
   void (*get_port_info)(const struct hdmi_cec_device* dev,
         struct hdmi_port_info* list[], int* total);

   /*
   * (*set_option) passes flags controlling the way HDMI-CEC service works down
   * to HAL implementation. Those flags will be used in case the feature needs
   * update in HAL itself, firmware or microcontroller.
   */
   void (*set_option)(const struct hdmi_cec_device* dev, int flag, int value);


   /*
   * (*set_audio_return_channel) configures ARC circuit in the hardware logic
   * to start or stop the feature. Flag can be either 1 to start the feature
   * or 0 to stop it.
   *
   * Returns 0 on success or -errno on error.
   */
   void (*set_audio_return_channel)(const struct hdmi_cec_device* dev, int
flag);

   /*
   * (*is_connected) returns the connection status of the specified port.
   * Returns HDMI_CONNECTED if a device is connected, otherwise

HDMI_NOT_CONNECTED.
   * The HAL should watch for +5V power signal to determine the status.
   */
   int (*is_connected)(const struct hdmi_cec_device* dev, int port);

   /* Reserved for future use to maximum 16 functions. Must be NULL. */
   void* reserved[16 - 11];
} hdmi_cec_device_t;

#endif /* ANDROID_INCLUDE_HARDWARE_HDMI_CEC_H */
```

これらの API を通じて、CEC サービスはハードウェア リソースを使用して HDMI-CEC コマンドの送受信、設定の構成、および必要に応じて Android がスタンバイ状態にあるときに CEC 制御を担当する低レベルのマイクロプロセッサと通信します。

#### 2.1.2 関連するソースパス {#212-related-source-paths}

CEC 関連のコード パスとその機能:

| パス | 説明 |
| --- | --- |
| kernel/drivers/media/cec/cec-adap.c | コア CEC ドライバー: 物理/論理アドレスをバインドし、CEC イベントとメッセージ TX/RX を管理します。 |
| kernel/drivers/media/cec/cec-api.c | IOCTL 呼び出しをユーザー空間に提供します。 |
| kernel/drivers/media/cec/cec-core.c | CEC デバイスを登録します。 |
| kernel/drivers/media/cec/cec-notifier.c | CEC ドライバーに物理アドレスの変更を通知します。 |
| kernel/drivers/media/cec/cec-edid.c | EDID ヘルパー。主に物理アドレスを抽出します。 |
| kernel/drivers/gpu/drm/bridge/synopsys/dw-hdmi-cec.c | DW-HDMI CEC ドライバー。主に DW-HDMI CEC レジスタを操作します。 |

Android のソース パス:

| パス | 説明 |
| --- | --- |
| hardware/rockchip/hdmicec/hdmi_cec.cpp | 標準の CEC HAL インターフェイスを実装します。 |
| hardware/rockchip/hdmicec/hdmicec_event.cpp | スレッドはカーネル CEC メッセージ/イベントを監視し、上向きにレポートします。 |
| フレームワーク/base/services/core/java/com/android/server/hdmi/HdmiControlService.java | HDMI 制御メッセージと CEC コマンドを送信および処理するサービス。 |
| フレームワーク/base/services/core/java/com/android/server/hdmi/HdmiCecController.java | CEC コマンドと操作を管理します。ユーザーコマンドを HAL 用の CEC に変換します。受信メッセージを解析し、モジュールにディスパッチします。 |
| フレームワーク/base/services/core/java/com/android/server/hdmi/HdmiCecLocalDevice.java | 論理 CEC デバイスをモデル化して初期化し、受信したメッセージに対してデバイス固有のハンドラーを呼び出します。 |
| Frameworks/base/services/core/java/com/android/server/hdmi/HdmiCecLocalDevicePlayback.java | PLAYBACK デバイスを抽象化し、そのインターフェイスを公開します。 |

### 2.2 Linux HDMI CEC アプリケーション {#22-linux-hdmi-cec-applications}

Linux では、v4l-utils の cec-ctl がコマンド ラインから CEC デバイスを制御します。

#### 2.2.1 v4l-utils のインストール {#221-installing-v4l-utils}

Debian では、次のコマンドを使用して v4l-utils をインストールします。

```text
sudo apt-get install v4l-utils
```

Buildroot で、次のビルド オプションを有効にします。

```text
BR2_PACKAGE_LIBV4L=y
BR2_PACKAGE_LIBV4L_UTILS=y
```

#### 2.2.2 コマンド {#222-commands}

再生コマンド:

```text
[root@rk3288:/]#cec-ctl --playback -o Rockchip -V 0xaabbcc -M -T
```

部分的な出力:

```text
CEC_ADAP_G_CAPS returned 0 (Success)
CEC_ADAP_G_PHYS_ADDR returned 0 (Success)

CEC_ADAP_S_LOG_ADDRS returned 0 (Success)
CEC_ADAP_S_LOG_ADDRS returned 0 (Success)
CEC_ADAP_G_LOG_ADDRS returned 0 (Success)
Driver Info:
Driver Name : dwhdmi-rockchip
Adapter Name : dw_hdmi
Capabilities : 0x0000000e
Logical Addresses
Transmit
Passthrough
Driver version : 4.4.167
Available Logical Addresses: 4
Physical Address : 1.0.0.0

Logical Address Mask : 0x0010
CEC Version : 2.0
Vendor ID : 0xaabbcc
Logical Address : 4 (Playback Device 1)
Primary Device Type : Playback
Logical Address Type : Playback
All Device Types : Playback
RC TV Profile : None
Device Features : None
Monitor All mode is not supported, falling back to regular monitoring
CEC_S_MODE returned 0 (Success)
CEC_DQEVENT returned 0 (Success)
```

CEC の初期化では、ベンダー ID、OSD 名、CEC バージョンなどの基本情報が交換されます。

```text
Received from TV to Playback Device 1 (0 to 4): CEC_MSG_GIVE_DEVICE_VENDOR_ID
(0x8c)
CEC_RECEIVE returned 0 (Success)

Transmitted by Playback Device 1 to all (4 to 15): CEC_MSG_DEVICE_VENDOR_ID
(0x87):
vendor-id: 11189196 (0x00aabbcc)
CEC_RECEIVE returned 0 (Success)

Received from TV to Playback Device 1 (0 to 4): CEC_MSG_GIVE_OSD_NAME (0x46)
CEC_RECEIVE returned 0 (Success)
Transmitted by Playback Device 1 to TV (4 to 0): CEC_MSG_SET_OSD_NAME (0x47):
name: Rockchip
CEC_RECEIVE returned 0 (Success)
```

TV がスタンバイ状態になると、SoC にスタンバイ メッセージを送信します。

```text
Received from TV to all (0 to 15): CEC_MSG_STANDBY (0x36)
CEC_RECEIVE returned 0 (Success)
```

テレビが入力ソースを切り替えると、次のメッセージが送信されます。

```text
Received from TV to all (0 to 15): CEC_MSG_SET_STREAM_PATH (0x86):
phys-addr: 2.0.0.0

CEC_RECEIVE returned 0 (Success)
Received from TV to all (0 to 15): CEC_MSG_ROUTING_CHANGE (0x80):
orig-phys-addr: 0.0.0.0
new-phys-addr: 2.0.0.0
CEC_RECEIVE returned 0 (Success)
```

ワンタッチ再生コマンド:

```text
[root@rk3288:/]# cec-ctl --help-one-touch-play
One Touch Play Feature:

--active-source=phys-addr=<val> Send ACTIVE_SOURCE message (0x82)
--image-view-on Send IMAGE_VIEW_ON message (0x04)
--text-view-on Send TEXT_VIEW_ON message (0x0d)
```

テレビを起こしてください:

```text
[root@rk3288:/]#cec-ctl --image-view-on -to 0
```

スタンバイコマンド：

```text
[root@rk3288:/]# cec-ctl --standby --to 0
```

その他のユーザー空間コマンドについては、「cec-ctl --help」を参照してください。

注意事項

ソース実装は、TV スタンバイ/ウェイクアップによる SoC のサスペンド/ウェイクアップをまだサポートしていません。

サスペンドの場合は、§2.2.2 の再生例に従います。CEC_MSG_STANDBY を受信した後、echo mem > /sys/power/state を呼び出して、SoC を同期的にサスペンドします。ウェイクアップには、スタンバイ中の信頼、cec-clk、および HDMI PHY の処理が含まれており、ソース実装では十分にサポートされていません。

すべての HDMI デバイスが CEC をサポートしているわけではありません。まず、CEC のサポートと、TV または HDMI ディスプレイ上の特定のコマンドのサポートを確認します。

### 2.3 CEC ソフトウェアの流れ {#23-cec-software-flows}

#### 2.3.1 CEC の初期化 {#231-cec-initialization}

##### 2.3.1.1 CECドライバーの登録 {#2311-cec-driver-registration}

![中国産の原料、p.の技術的な図。 日 時 分](/docs/rockchip-hdmi-cec/assets/cn-p15-1.webp)

上図は CEC ドライバーの登録を示しています。

dw_hdmi_cec_probe:

CEC ドライバーを初期化し、抽象システム デバイスを実際の CEC ハードウェアに接続します。また、CEC レジスタを初期化し、メッセージ TX/RX 割り込み (cec->irq) を登録します。

cec_allocate_adapter:

(1) アダプターを作成および構成します。

アダプターの構造:

```text
struct cec_adapter {
      struct module *owner;

      char name[32];
      struct cec_devnode devnode;
      struct mutex lock;
      struct rc_dev *rc;
      struct list_head transmit_queue;
      unsigned int transmit_queue_sz;

      struct list_head wait_queue;
      struct cec_data *transmitting;

      struct task_struct *kthread_config;
      struct completion config_completion;

      struct task_struct *kthread;
      wait_queue_head_t kthread_waitq;
      wait_queue_head_t waitq;

      const struct cec_adap_ops *ops;
      void *priv;

      u32 capabilities;
      u8 available_log_addrs;
     u32 monitor_all_cnt;
      u32 monitor_pin_cnt;
      u32 follower_cnt;
      struct cec_fh *cec_follower;
      struct cec_fh *cec_initiator;
      bool passthrough;
      struct cec_log_addrs log_addrs;

      u32 tx_timeouts;

#ifdef CONFIG_CEC_NOTIFIER

      struct cec_notifier *notifier;
#endif
#ifdef CONFIG_CEC_PIN
      struct cec_pin *pin;
#endif

      struct dentry *cec_dir;
      struct dentry *status_file;

      u16 phys_addrs[15];
      u32 sequence;


      char input_name[32];
      char input_phys[32];
      char input_drv[32];
};
```

重要な構造メンバーを以下に説明します。

| 名前 | 説明 |
| --- | --- |
| transmit_queue | 保留中の CEC 送信キュー。 |
| transmit_queue_sz | 保留中の送信キューの長さ。 |
| wait_queue | 応答待ちが要求された場合、応答待ちのメッセージを格納します。このバージョンでは未使用です。 |
| 送信する | 現在送信中の CEC メッセージ。 |
| kthread_config | CEC 初期化構成を実行するスレッド。 |
| config_completion | CEC の初期化を待機するために使用される完了オブジェクト (ソースではこれをセマフォと呼びます)。 |
| kスレッド | CEC 送信キューを管理する cec_thread_func の記述子。 |
| kthread_waitq | cec_thread_func のキューを待ちます。 |
| 作戦 | アダプターのコールバック。 kernel/drivers/gpu/drm/bridge/synopsys/dw-hdmi-cec.cを参照。 |
| 能力 | 構成されたアダプター機能。 |
| available_log_addrs | 割り当て可能な論理アドレスの最大数。 |
| phys_addr | 現在の物理アドレス。 |
| is_configuring | 初期化構成が進行中です。 |
| is_configured | 初期化設定が完了しました。 |
| follower_cnt | フォロワー数;ソース溶液中に1。 |
| cec_follower | 現在の cec_follower;このバージョンでは fh です。 |
| cec_initiator | 現在の cec_initiator;このバージョンでは fh です。 |
| パススルー | 現在の cec_follower がパススルーを使用するかどうか。 |
| log_addrs | 現在割り当てられている 1 つ以上の論理アドレス。 |
| tx_timeouts | CEC 送信タイムアウト数。普通に珍しい。 |
| 通知者 | CEC通知者。 |
| phys_addrs | 複数の論理アドレスの場合の物理アドレス。 |
| シーケンス | アダプター送信シーケンス番号。応答を待っているメッセージを追跡するために使用されます。 |

(2) cec_thread_func を実行して、CEC メッセージ送信キューを管理します。

(3) 以下で説明するアダプター機能を構成します。

| 名前 | 説明 |
| --- | --- |
| CEC_CAP_PHYS_ADDR | ユーザー空間は物理アドレスを設定する必要があります。 |
| CEC_CAP_LOG_ADDRS | ユーザー空間では論理アドレスを設定する必要があります。 |
| CEC_CAP_TRANSMIT | ユーザー空間が CEC メッセージを送信できるようにします。 |
| CEC_CAP_PASSTHROUGH | ドライバーは、受信したメッセージを処理せずにユーザー空間に直接転送します。 |
| CEC_CAP_RC | CECのリモコンドライバー制御に対応。 |
| CEC_CAP_MONITOR_ALL | 通常はデバッグのために、他の人に宛てられたメッセージを含むすべての CEC メッセージを受信します。 |
| CEC_CAP_NEEDS_HPD | HDMI HPD が High の間のみ CEC を有効にします。 |
| CEC_CAP_MONITOR_PIN | CEC ピンの変化を監視します。 |

cec_register_adapter:

(1) CECデバイスノードを登録します。

(2) CEC デバッグノードを登録します。

cec_register_cec_notifier:

CEC 通知機能を登録し、アダプターにバインドします。

##### 2.3.1.2 CEC初期化設定 {#2312-cec-initialization-settings}

CEC には正しい初期化が必要です。関連するスイッチを有効にし、論理アドレスをバインドして保存し、ドライバー構成を完了します。 FRAMEWORK、JNI、および HAL のフローを以下に示します。

![中国産の原料、p.の技術的な図。 日 時](/docs/rockchip-hdmi-cec/assets/cn-p19-1.webp)

重要な段階:

initializeCec:

initializeCecは、主流の初期化段階です。 起動時に実行し、再開後、CECが設定で有効になっているとき。 ローカルデバイスを初期化し、論理的アドレスを割り当て、CECスイッチを有効にします。 ソースAndroidの実装では、テレビとPLAYBACKデバイスのみがサポートされています。 Rockchipは主にPLAYBACKを使用します。

initializeLocalDevices:

(1) CEC ローカルデバイス HdmiCecLocalDevicePlayback を作成し、初期化します。 (2) localDevice.init は getPreferredAddress を呼び出してpersist.sys.hdmi.addr.playbackを読み取ります。以前に割り当てられたアドレスが最初に試行されます。それ以外の場合、割り当てはデバイス タイプの最初のアドレス (PLAYBACK の場合は 0x4) から始まります。 (3) localDevices.add は、初期化されたデバイスを localDevices リストに追加します。

hdmi_cec_set_option:

初期化では HAL を呼び出して、次の CEC オプションを有効にします。

| 名前 | 説明 |
| --- | --- |
| HDMI_OPTION_WAKEUP | false の場合、Image View On/Text View On およびその他のウェイクアップ メッセージはシステムをウェイクアップしません。 CEC システム ウェイクアップが実装されていないため、このスイッチはソース バージョンでは実際的な効果はありません。 |
| HDMI_OPTION_ENABLE_CEC | マスターCECスイッチ。 false の場合、HAL は CEC メッセージを送受信しません。設定の CEC マスター スイッチによって制御されます。 |
| HDMI_OPTION_SYSTEM_CEC_CONTROL | 一時停止の場合は false を設定し、再開の場合は true を設定します。 False は、Android が報告された CEC メッセージの処理を停止し、低レベルのソフトウェアが引き継ぐことを意味します。現時点では実際的な効果はありません。将来の CEC ウェイクアップ サポートではこれが使用される可能性があります。 |

allocateLogicalAddress:

主に論理アドレスを割り当てます。

(1) HAL hdmi_cec_send_message を呼び出して、POLL メッセージを送信します。すべての試行が NACK を受信した場合、そのアドレスが選択されます。試行回数は HdmiConfig.ADDRESS_ALLOCATION_RETRY です。

(2) HAL hdmi_cec_add_logical_address を呼び出して、選択したアドレスをドライバーに渡します。

(3) 割り当て後、onAddressAllocated は ReportPhysicalAddress を含むいくつかの CEC メッセージを送信します。

これにより、フローの不一致が生じます。 CEC 論理アドレスの割り当てには POLL メッセージが必要です。NACK は、アドレスが空いており、選択できることを意味します。

Android FRAMEWORK は、HAL hdmi_cec_send_message を呼び出して、いくつかの POLL メッセージを直接送信します。何も応答されない場合は、アドレスが選択され、それがドライバーに渡されます。代わりに、カーネル CEC ドライバーは最初に初期化/構成を必要とし、ソースで説明されているように IOCTL CEC_ADAP_S_PHYS_ADDR を通じて割り当てを完了し、アドレスを上向きに報告します。その前に、直接の send_message POLL 送信を禁止します。ソースの後の詳細なフローでは CEC_ADAP_S_LOG_ADDRS を使用します。この区別は検証のために保持されます。

HAL はこれらの異なるフローを適応させます。 FRAMEWORK が hdmi_cec_send_message を通じて POLL を要求すると、HAL は CEC_ADAP_G_LOG_ADDRS を使用してカーネル アドレスをクエリします。アドレスが割り当てられていない場合 (CEC_LOG_ADDR_INVALID)、CEC_ADAP_S_LOG_ADDRS を通じてアドレスが割り当てられます。カーネルのアドレスが要求された POLL アドレスと一致する場合、HAL は NACK を返します。それ以外の場合は成功を返します。次に、FRAMEWORK は、その選択がカーネルのものと一致するまで、次のアドレスをポーリングします。

カーネル CEC 初期化フロー:

![中国産の原料、p.の技術的な図。 日 時 時](/docs/rockchip-hdmi-cec/assets/cn-p21-1.webp)

HAL は、IOCTL CEC_ADAP_S_LOG_ADDRS を通じて cec_adap_s_log_addrs を呼び出します。

cec_claim_log_addrs は cec_config_thread_func を開始し、wait_for_completion(&adap->config_completion) で完了を待ちます。

```text
static void cec_claim_log_addrs(struct cec_adapter *adap, bool block)
{

   if (WARN_ON(adap->is_configuring || adap->is_configured))
      return;
   init_completion(&adap->config_completion);

   /* Ready to kick off the thread */

   adap->is_configuring = true;
   adap->kthread_config = kthread_run(cec_config_thread_func, adap,
                 "ceccfg-%s", adap->name);
   if (IS_ERR(adap->kthread_config)) {
      adap->kthread_config = NULL;
   } else if (block) {
      mutex_unlock(&adap->lock);
      wait_for_completion(&adap->config_completion);
      mutex_lock(&adap->lock);
   }
}
```

cec_config_thread_func は、cec_transmit_msg_fh を通じて POLL をキューに入れて送信します。確認応答が受信されない場合、そのアドレスが割り当てられます。

adap->ops->adap_log_addr コールバックは、dw_hdmi_cec_log_addr を呼び出して、割り当てられたアドレスを CEC レジスタに書き込みます。

初期化が完了しました(adap->is_configured=true)。 cec_post_state_eventは、ドライバの状態が上方に変化する報告をします。

cec_msg_report_physical_addr は、レポート物理アドレス メッセージを作成し、キューに入れて送信します。

complete(&adap->config_completion) は、構成を待機しているスレッドをウェイクアップします。

#### 2.3.2 CEC メッセージの送信 {#232-transmitting-cec-messages}

上位層の送信は簡単です。図に示すように、sendCecCommand を呼び出します。

![中国産の原料、p.の技術的な図。 日 時 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 分 時 分 時 時 分 時 分 時 分 時 分 時 分 時 時 時 分 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 分 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時](/docs/rockchip-hdmi-cec/assets/cn-p22-1.webp)

sendCecCommand の HdmiCecMessage パラメータについては、次を参照してください。

```text
frameworks/base/services/core/java/com/android/server/hdmi/HdmiCecMessageBuilder.java
```

カーネルフロー:

![中国産の原料、p.の技術的な図。 日 時 時 分](/docs/rockchip-hdmi-cec/assets/cn-p23-1.webp)

HAL は最終的に、IOCTL CEC_TRANSMIT を通じてドライバーの cec_transmit を呼び出します。

```text
static long cec_transmit(struct cec_adapter *adap, struct cec_fh *fh,
         bool block, struct cec_msg __user *parg)
{

   struct cec_msg msg = {};
   long err = 0;

   if (!(adap->capabilities & CEC_CAP_TRANSMIT))
      return -ENOTTY;
   if (copy_from_user(&msg, parg, sizeof(msg)))
      return -EFAULT;

   /* A CDC-Only device can only send CDC messages */
   if ((adap->log_addrs.flags & CEC_LOG_ADDRS_FL_CDC_ONLY) &&
      (msg.len == 1 || msg.msg[1] != CEC_MSG_CDC_MESSAGE))
      return -EINVAL;


   mutex_lock(&adap->lock);
   if (adap->log_addrs.num_log_addrs == 0)
      err = -EPERM;
   else if (adap->is_configuring)
      err = -ENONET;
   else if (!adap->is_configured &&
      (adap->needs_hpd || msg.msg[0] != 0xf0))
      err = -ENONET;
   else if (cec_is_busy(adap, fh))
      err = -EBUSY;
   else
      err = cec_transmit_msg_fh(adap, &msg, fh, block);
   mutex_unlock(&adap->lock);
   if (err)

      return err;
   if (copy_to_user(parg, &msg, sizeof(msg)))
      return -EFAULT;
   return 0;
}
```

一連のチェックにより、まずドライバーがメッセージを送信できるかどうかが判断されます。 cec_transmit_msg_fh は、それを送信保留キューに追加します。メッセージ構造:

```text
struct cec_msg {
      __u64 tx_ts;

      __u64 rx_ts;
      __u32 len;
      __u32 timeout;
      __u32 sequence;
      __u32 flags;
      __u8 msg[CEC_MAX_MSG_SIZE];
      __u8 reply;
      __u8 rx_status;
      __u8 tx_status;
      __u8 tx_arb_lost_cnt;
      __u8 tx_nack_cnt;
      __u8 tx_low_drive_cnt;
      __u8 tx_error_cnt;

};
```

構造フィールド:

| 名前 | 説明 |
| --- | --- |
| tx_ts | 送信完了後に設定されるナノ秒のタイムスタンプ。 |
| rx_ts | 受信完了後に設定されるナノ秒のタイムスタンプ。 |
| レン | メッセージの長さ。 |
| シーケンス | フレームワークによって割り当てられた送信シーケンス番号。以前のメッセージへの応答を追跡するために使用されます。 |
| メッセージ | CEC メッセージ ペイロードを格納します。 |
| 返信する | TX のみ: 応答を待っているゼロ以外のリクエスト。例:デバイスの電源ステータスを与えるには、電源ステータスのレポートが必要です。ソース実装は常に 0 を設定し、ドライバー内での応答を待ちません。 |
| rx_status | 完了後に設定された受信ステータス: CEC_RX_STATUS_OK、CEC_RX_STATUS_TIMEOUT、CEC_RX_STATUS_FEATURE_ABORT。 |
| tx_status | 完了後に設定される送信ステータス: CEC_TX_STATUS_OK、CEC_TX_STATUS_ARB_LOST、CEC_TX_STATUS_NACK、CEC_TX_STATUS_LOW_DRIVE、CEC_TX_STATUS_ERROR、CEC_TX_STATUS_MAX_RETRIES。 |
| tx_arb_lost_cnt | 送信後の調停損失エラー数。 |
| tx_nack_cnt | 送信後のNot Acknowledgedエラー数。 |
| tx_low_drive_cnt | Low Drive 送信後に検出されたエラー数。 |
| tx_error_cnt | 送信後のエラー数。 |

cec_thread_func は送信キューを管理します。メッセージが送信されていない場合は、新しいメッセージを待ちます。

```text
wait_event_interruptible(adap->kthread_waitq,
  kthread_should_stop ||
  (!adap->transmitting &&

   !list_empty(&adap->transmit_queue)));
```

cec_transmit_msg_fh がメッセージをキューに入れた後、アクティブな送信がない場合は cec_thread_func を起動します。それ以外の場合、メッセージは現在の送信が完了するまでキュー内で待機します。

```text
if (fh)
   list_add_tail(&data->xfer_list, &fh->xfer_list);
list_add_tail(&data->list, &adap->transmit_queue);
adap->transmit_queue_sz++;
if (!adap->transmitting)

   wake_up_interruptible(&adap->kthread_waitq);

/* All done if we don't need to block waiting for completion */
if (!block)
   return 0;

/*
* If we don't get a completion before this time something is really
* wrong and we time out.
*/
timeout = CEC_XFER_TIMEOUT_MS;
/* Add the requested timeout if we have to wait for a reply as well */

if (msg->timeout)
   timeout += msg->timeout;

/*
* Release the lock and wait, retake the lock afterwards.
*/
mutex_unlock(&adap->lock);
res = wait_for_completion_killable_timeout(&data->c,
                msecs_to_jiffies(timeout));
mutex_lock(&adap->lock);

if (data->completed) {
   /* The transmit completed (possibly with an error) */

   *msg = data->msg;
   kfree(data);
   return 0;
}
```

adap->ops->adap_transmit コールバックは dw_hdmi_cec_transmit を呼び出して CEC レジスタをプログラムし、送信を開始します。

送信が終了するとCEC割り込みが発生します。 dw_hdmi_cec_hardirq はレジスタを読み取り、成功またはエラーの種類を tx_status に記録します。

cec_transmit_done_ts はエラーを収集し、必要に応じて試行に応じて再試行します。エラーがなければ、cec_data_completed は送信を終了し、次のメッセージのために cec_thread_func を起動します。

#### 2.3.3 CEC メッセージの受信 {#233-receiving-cec-messages}

![中国産の原料、p.の技術的な図。 27 日](/docs/rockchip-hdmi-cec/assets/cn-p27-1.webp)

CEC メッセージが受信されると、割り込みがトリガーされます。 dw_hdmi_cec_hardirq は、CEC RX DATA レジスタを読み取って取得します。

cec_received_msg_ts は、受信したメッセージが使用可能かどうかを確認します。

パススルー モードが有効になっていない限り、cec_receive_notify は CEC に従って自動的に応答します。ソース実装は常にパススルーを使用するため、受信したメッセージを cec_queue_msg_fh でキューに入れ、poll_wait を起動してユーザー空間に通知します。

```text
 */
static void cec_queue_msg_fh(struct cec_fh *fh, const struct cec_msg *msg)

{
   static const struct cec_event ev_lost_msgs = {
      .event = CEC_EVENT_LOST_MSGS,
      .lost_msgs.lost_msgs = 1,
   };
   struct cec_msg_entry *entry;

   mutex_lock(&fh->lock);
   entry = kmalloc(sizeof(*entry), GFP_KERNEL);
   if (entry) {
      entry->msg = *msg;
      /* Add new msg at the end of the queue */
      list_add_tail(&entry->list, &fh->msgs);


      if (fh->queued_msgs < CEC_MAX_MSG_RX_QUEUE_SZ) {
         /* All is fine if there is enough room */
         fh->queued_msgs++;
         mutex_unlock(&fh->lock);
         wake_up_interruptible(&fh->wait);
         return;
      }
      /*
      * if the message queue is full, then drop the oldest one and

      * send a lost message event.
      */
      entry = list_first_entry(&fh->msgs, struct cec_msg_entry, list);
      list_del(&entry->list);
      kfree(entry);
   }
   mutex_unlock(&fh->lock);

   /*
   * We lost a message, either because kmalloc failed or the queue
   * was full.
   */

   cec_queue_event_fh(fh, &ev_lost_msgs, ktime_get_ns);
}
```

HAL のイベント監視スレッド uevent_loop がメッセージ イベントを受信すると、IOCTL CEC_RECEIVE を通じてキューに入れられたメッセージをフェッチします。

![中国産の原料、p.の技術的な図。 日 時 間 時](/docs/rockchip-hdmi-cec/assets/cn-p28-1.webp)

FRAMEWORK は受信したメッセージをレイヤーを介して上方に渡します。図に示すように、onMessage は最終的に各オペコードを対応するハンドラーにディスパッチします。

#### 2.3.4 CEC イベント処理 {#234-cec-event-handling}

ドライバーは、次のイベント タイプを通じて状態の変化を報告します。

| 名前 | 説明 |
| --- | --- |
| CEC_EVENT_STATE_CHANGE | アダプターの状態が変更されました。例:構成済みから未構成へ。 |
| CEC_EVENT_LOST_MSGS | 受信キューが時間内に読み取られなかったためにメッセージが失われました。 |
| CEC_EVENT_PIN_CEC_LOW | CEC ピンが Low になります。ソースバージョンでは未使用です。 |
| CEC_EVENT_PIN_CEC_HIGH | CEC ピンが High になります。ソースバージョンでは未使用です。 |
| CEC_EVENT_PIN_HPD_LOW | ソースによれば、HPD は通常 HDMI プラグインで高くなるそうです。これは LOW イベント名と競合します。検証待ちのままです。 |
| CEC_EVENT_PIN_HPD_HIGH | ソースによると、HPD が低くなり、通常は HDMI が抜かれるとのことです。これは HIGH イベント名と競合します。検証待ちのままです。 |

HDMI ホットプラグの例:

![中国産の原料、p.の技術的な図。 日 時 時 分](/docs/rockchip-hdmi-cec/assets/cn-p29-1.webp)

HDMI のプラグ/アンプラグは HDMI 割り込みをトリガーし、cec_queue_pin_hpd_event を呼び出して HPD CEC イベントを作成します。

cec_queue_event_fh はイベントをキューに入れ、poll_wait を起動してそれを報告します。

HAL は、IOCTL CEC_DQEVENT を通じて cec_dqevent を呼び出して、イベントを取得し、通知を完了します。

![中国産の原料、p.の技術的な図。 日 時 時](/docs/rockchip-hdmi-cec/assets/cn-p30-1.webp)

HAL はさまざまなイベント タイプを個別に処理します。 HPDは上昇を続けています。

onHotplug は最終処理を実行します。プラグインの場合、基本的に §2.3.1.2 に従って、allocateLogicalAddress を呼び出して論理アドレスを再割り当てします (ソースは誤って §2.2.1.2 を参照しています)。

### 2.4 CEC 機能を追加するためのインターフェイス {#24-interfaces-for-adding-cec-features}

Android の元のコードはすでに多くの CEC 機能をサポートしています。サポートされていない機能を追加するには、次のインターフェイスを使用します。

CEC メッセージの開始:

```text
frameworks/base/services/core/java/com/android/server/hdmi/HdmiControlService.java
```

```text
   /**
   * Transmit a CEC command to CEC bus.
   *

   * @param command CEC command to send out
   * @param callback interface used to the result of send command
   */
   @ServiceThreadOnly
   void sendCecCommand(HdmiCecMessage command, @Nullable SendMessageCallback
callback) {
      assertRunOnServiceThread;
      if (mMessageValidator.isValid(command) == HdmiCecMessageValidator.OK) {
         mCecController.sendCommand(command, callback);
      } else {
         HdmiLogger.error("Invalid message type:" + command);
         if (callback != null) {

           callback.onSendCompleted(SendMessageResult.FAIL);
         }
      }
   }

   @ServiceThreadOnly
   void sendCecCommand(HdmiCecMessage command) {
      assertRunOnServiceThread;
      sendCecCommand(command, null);
}
```

次の対応するインターフェイスを介して HdmiCecMessage コマンド パラメータを作成します。

```text
frameworks/base/services/core/java/com/android/server/hdmi/HdmiCecMessageBuilder.java
```

```text
  @Override
   @ServiceThreadOnly
   protected void onStandby(boolean initiatedByCec, int standbyAction) {

      assertRunOnServiceThread;
      if (!mService.isControlEnabled || initiatedByCec || !mAutoTvOff) {
         return;
      }
      switch (standbyAction) {
         case HdmiControlService.STANDBY_SCREEN_OFF:
           Slog.e(TAG, "send standby eee");
           /* cec cts specification requires that standby message must be
broadcast */
           mService.sendCecCommand(
                 HdmiCecMessageBuilder.buildStandby(mAddress,
Constants.ADDR_BROADCAST));
           break;

         case HdmiControlService.STANDBY_SHUTDOWN:
           // ACTION_SHUTDOWN is taken as a signal to power off all the
devices.
           mService.sendCecCommand(
                 HdmiCecMessageBuilder.buildStandby(mAddress,
Constants.ADDR_BROADCAST));
           break;
      }
}
```

ボックスに TV をスタンバイ状態にさせるには、CEC はスタンバイ メッセージを必要とします。この例では、HdmiCecMessageBuilder.buildStandby によって作成されたメッセージを使用して sendCecCommand を呼び出します。

CEC メッセージ処理の追加:

システムはすでにメッセージを受信し、報告しています。受信メッセージのハンドラーがない場合は、ハンドラーを追加します。受信したメッセージは onMessage に到達し、message.getOpcode がオペコードを取得し、handlexxxxx 関数が対応するメッセージを処理します。

```text
frameworks/base/services/core/java/com/android/server/hdmi/HdmiCecLocalDevice.java
```

```text
@ServiceThreadOnly
 protected final boolean onMessage(HdmiCecMessage message) {
    assertRunOnServiceThread;

    if (dispatchMessageToAction(message)) {
   return true;
}
switch (message.getOpcode) {

   case Constants.MESSAGE_ACTIVE_SOURCE:
      return handleActiveSource(message);
   case Constants.MESSAGE_INACTIVE_SOURCE:
      return handleInactiveSource(message);
   case Constants.MESSAGE_REQUEST_ACTIVE_SOURCE:
      return handleRequestActiveSource(message);
   case Constants.MESSAGE_GET_MENU_LANGUAGE:
      return handleGetMenuLanguage(message);
   case Constants.MESSAGE_SET_MENU_LANGUAGE:
      return handleSetMenuLanguage(message);
   case Constants.MESSAGE_GIVE_PHYSICAL_ADDRESS:
      return handleGivePhysicalAddress;

   case Constants.MESSAGE_GIVE_OSD_NAME:
      return handleGiveOsdName(message);
   case Constants.MESSAGE_GIVE_DEVICE_VENDOR_ID:
      return handleGiveDeviceVendorId;
   case Constants.MESSAGE_GET_CEC_VERSION:
      return handleGetCecVersion(message);
   case Constants.MESSAGE_REPORT_PHYSICAL_ADDRESS:
      return handleReportPhysicalAddress(message);
   case Constants.MESSAGE_ROUTING_CHANGE:
      return handleRoutingChange(message);
   case Constants.MESSAGE_ROUTING_INFORMATION:
      return handleRoutingInformation(message);
   case Constants.MESSAGE_INITIATE_ARC:

      return handleInitiateArc(message);
   case Constants.MESSAGE_TERMINATE_ARC:
      return handleTerminateArc(message);
   case Constants.MESSAGE_SET_SYSTEM_AUDIO_MODE:
      return handleSetSystemAudioMode(message);
   case Constants.MESSAGE_SYSTEM_AUDIO_MODE_STATUS:
      return handleSystemAudioModeStatus(message);
   case Constants.MESSAGE_REPORT_AUDIO_STATUS:
      return handleReportAudioStatus(message);
   case Constants.MESSAGE_STANDBY:
      return handleStandby(message);
   case Constants.MESSAGE_TEXT_VIEW_ON:

      return handleTextViewOn(message);
   case Constants.MESSAGE_IMAGE_VIEW_ON:
      return handleImageViewOn(message);
   case Constants.MESSAGE_USER_CONTROL_PRESSED:
      return handleUserControlPressed(message);
   case Constants.MESSAGE_USER_CONTROL_RELEASED:
      return handleUserControlReleased;
   case Constants.MESSAGE_SET_STREAM_PATH:
      return handleSetStreamPath(message);
   case Constants.MESSAGE_GIVE_DEVICE_POWER_STATUS:
      return handleGiveDevicePowerStatus(message);
   case Constants.MESSAGE_MENU_REQUEST:
      return handleMenuRequest(message);

   case Constants.MESSAGE_MENU_STATUS:
      return handleMenuStatus(message);
   case Constants.MESSAGE_VENDOR_COMMAND:
        return handleVendorCommand(message);
      case Constants.MESSAGE_VENDOR_COMMAND_WITH_ID:
        return handleVendorCommandWithId(message);

      case Constants.MESSAGE_SET_OSD_NAME:
        return handleSetOsdName(message);
      case Constants.MESSAGE_RECORD_TV_SCREEN:
        return handleRecordTvScreen(message);
      case Constants.MESSAGE_TIMER_CLEARED_STATUS:
        return handleTimerClearedStatus(message);
      case Constants.MESSAGE_REPORT_POWER_STATUS:
        return handleReportPowerStatus(message);
      case Constants.MESSAGE_TIMER_STATUS:
        return handleTimerStatus(message);
      case Constants.MESSAGE_RECORD_STATUS:
        return handleRecordStatus(message);

      default:
        return false;
   }
}
```

したがって、新しい CEC メッセージをサポートするには、対応するハンドラーをスイッチに追加します。

## 3. . 一般的なデバッグ方法 {#3-common-debugging-methods}

CEC が正しく動作しない場合は、次の順序でデバッグします。

デバッグ スクリプトを実行して、デバッグ ノードの状態とログをキャプチャします。

ノードの状態を使用して、正しい初期化と通常の動作を確認します。

カーネル ログを調べて、CEC の送信/受信が成功したことを確認します。

Android ログを調べて、機能が正しく処理されていることを確認します。

### 3.1 デバッグスクリプト {#31-debug-script}

CEC デバッグ スクリプト:

```text
#!/system/bin/sh

log ************start cec debug script**************

echo 2 > sys/module/cec/parameters/debug

if [ -f "/data/cec_status.txt" ]
then
rm /data/cec_status.log
fi

if [ -f "/data/cec_log.txt" ]
then
rm /data/cec_log.txt
fi
cat /sys/kernel/debug/cec/cec0/status >> /data/cec_status.txt
cat /sys/kernel/debug/dw-hdmi/ctrl >> /data/cec_status.txt


logcat -b all -f /data/cec_log.txt
```

使用法:

cec_debug.sh を /system/bin にプッシュします。

障害を再現する前に ./system/bin/cec_debug.sh を実行します。ソースの相対パスは保持されます。

ログ マーカー ****start cec debug script****** は、スクリプトがいつ開始されるかを示します。

障害を再現する操作を実行します。

CEC デバッグノードの状態は /data/cec_status.txt に保存されます。

同期されたカーネルと logcat の出力は /data/cec_log.txt に保存されます。

#### 3.1.1 ログについて {#311-understanding-logs}

このスクリプトは、デバッグノードの状態とログをキャプチャします。ノードの詳細は §3.1.2 にあります。次の 3 つのログ カテゴリに注目してください。

cec-dw_hdmi を含むメッセージはカーネル ログです。

```text
04-11 11:44:50.969 0 0 I cec-dw_hdmi: cec_transmit_msg_fh: 44
```

次のコマンドを使用して手動でキャプチャします。

```text
dmesg | grep cec-dw_hdmi
```

hdmicec を含むメッセージは HAL ログです。

```text
04-11 12:39:59.015 281 281 I hdmicec : hdmi_cec_set_option: system_control:
value: 0
```

次のコマンドを使用して手動でキャプチャします。

```text
logcat | grep hdmicec
```

HDMI を含むメッセージはフレームワーク ログです。

```text
04-11 11:44:50.565 391 494 W HdmiCecController: Failed to send <Give Device
Power Status> src: 4, dst: 0 with errorCode=-1
```

次のコマンドを使用して手動でキャプチャします。

```text
logcat | grep Hdmi
```

ログ分析の例については、§3.2 を参照してください。

#### 3.1.2 CEC デバッグノード {#312-cec-debug-nodes}

CEC ステータスのデバッグ ノード パス:

```text
/sys/kernel/debug/cec/cec0/status
```

cat で読むと次のようになります。

![中国産の原料、p.の技術的な図。 日 時 分](/docs/rockchip-hdmi-cec/assets/cn-p35-1.webp)

```text
configured: 0
configuring: 0
phys_addr: f.f.f.f
number of LAs: 1
LA mask: 0x0000
has CEC follower (in passthrough mode)
pending transmits: 0
```

パラメータの説明:

| 名前 | 説明 |
| --- | --- |
| 設定済み | 1: 正しく構成されています。 0: 正しく構成されていません。 |
| 構成する | 1: 構成が進行中です。 0: 開始または完了していません。 |
| phys_addr | TV EDID から読み取られる物理アドレス。 f.f.f.f は、CEC が初期化されていない、またはアドレスの取得に失敗したことを意味します。 |
| LAマスク | 論理アドレスマスク: 初期化前は 0x0000。 0x1 を与えるシフトはアドレスを識別します。例えば0x0010 >> 4 = 0x1 は論理アドレス 0x4 を意味します。 |
| CEC フォロワーあり (パススルー モード) | CEC ドライバーはメッセージを直接処理しません。 |
| 送信保留中 | 送信を待機している CEC メッセージの数。 |

HDMI コントローラー レジスタ ノード:

```text
/d/dw-hdmi/ctrl
```

このノードの cat は HDMI コントローラー レジスタを表示します。 CEC 関連のレジスタを調べ、定義については HDMI コントローラのデータシートを参照してください。

#### 3.1.3 CEC カーネルログの有効化 {#313-enabling-cec-kernel-logs}

```text
echo 2 > /sys/module/cec/parameters/debug
```

CEC メッセージの TX/RX ログを有効にします。

```text
echo 1 > /sys/module/cec/parameters/debug
```

他の CEC ログを有効にします。

### 3.2 一般的な障害のトラブルシューティング {#32-troubleshooting-common-failures}

#### 3.2.1 すべての CEC 機能が失敗する {#321-all-cec-functions-fail}

一部の CEC 機能のみが失敗する場合でも、これらのチェックを実行します。

設定/入力の下の CEC スイッチが有効になっていることを確認します。

hdmi_cec_device_open オープン エラーを探してください。ログに記録され、ls -l /dev/cec0 を実行します。

```text
130|rk3328_box:/ # ls -l /dev/cec0

crw-rw---- 1 system system 250, 0 2016-01-21 08:50 /dev/cec0
```

cec0 の権限が少なくとも表示されている権限であることを確認します。不十分な場合は、次の変更を確認してください。

```text
diff --git a/ueventd.rockchip.rc b/ueventd.rockchip.rc
index a7d1356..9eb824d 100755

--- a/ueventd.rockchip.rc
+++ b/ueventd.rockchip.rc
@@ -96,6 +96,7 @@

 #for hdmi cec
 /dev/cec 0666 system system
+/dev/cec0 0660 system system
 #sofia
 /dev/dcc 0666 system system
 /dev/pmem_gfx 0666 system system
```

/sys/kernel/debug/cec/cec0/status で通常の状態を確認します (§3.1.2。ソースは §3.1.1 を参照し、status という単語を分割しています)。典型的な失敗は次のとおりです。

(1) phys_addr=f.f.f.f: EDID 読み取りと TV CEC サポートを確認します。 (2) LAマスク=0x0000: 論理アドレスの割り当てに失敗しました。まず次のものを探します。

```text
04-11 08:56:51.764 296 296 E hdmicec : can't make kernel addr done
```

存在する場合は、EDID の読み取りが正しいことを確認します。それ以外の場合は、以下を探してください。

```text
04-11 08:56:51.764 296 296 D hdmicec : kernel logic addr:ff, preferred logic
addr:04
04-11 08:56:51.764 296 296 I hdmicec : kernel logaddr is not existing

04-11 08:56:51.764 296 296 D hdmicec : set_kernel_logical_address, logic
addr:04
```

論理アドレスは 04 である必要はありませんが、04、08、または 0b のいずれかでなければなりません。このログが存在しない場合は、次のコードをトレースします。

```text
Hardware/rockchip/hdmicec/hdmi_cec.cpp
```

上記のログが存在したら、次の点を確認します。

```text
04-11 08:35:37.297 0 0 I cec-dw_hdmi: new physical address 3.0.0.0
04-11 08:35:37.297 0 0 I cec-dw_hdmi: physical address: 3.0.0.0, claim 1

logical addresses
```

存在しない場合は、次の場所で cec_adap_s_log_addrs をトレースします。

```text
Kernel/drivers/media/cec/cec-api.c
```

次に、これらのログを確認します。最初の行の 44 は POLL アドレスです。 88 または bb の場合もあり、3 つすべてのログが発生する可能性があります。テレビに接続されている CEC デバイスの数をアドレスと照合して確認します。完全なプロセスについては、HDMI 仕様の CEC の章を参照してください。 2 行目のステータスを調べます。アドレスが空いていることは確認されるが、ステータスが 04 (NACK) でない場合は、CEC 波形とともに HDMI コントローラー レジスタを解析します。

```text
04-11 08:35:37.297 0 0 I cec-dw_hdmi: cec_transmit_msg_fh: 44
04-11 08:35:37.326 0 0 I cec-dw_hdmi: cec_transmit_done_ts: status 04
```

#### 3.2.2 テレビはスタンバイ状態になりますが、ボックスは起動したままです {#322-tv-enters-standby-but-the-box-stays-awake}

Android はデフォルトで CEC トリガーのボックス スタンバイを無効にします。次のように、persist.sys.hdmi.keep_awake を false に設定するか、デフォルトを false に変更します。

```text
diff --git
--- a/services/core/java/com/android/server/hdmi/HdmiCecLocalDevicePlayback.java

+++ b/services/core/java/com/android/server/hdmi/HdmiCecLocalDevicePlayback.java
@@ -210,7 +210,7 @@
   private ActiveWakeLock getWakeLock {
      assertRunOnServiceThread;
      if (mWakeLock == null) {
-        if (SystemProperties.getBoolean(Constants.PROPERTY_KEEP_AWAKE,
true)) {
+        if (SystemProperties.getBoolean(Constants.PROPERTY_KEEP_AWAKE,
false)) {
            mWakeLock = new SystemWakeLock;
         } else {
            // Create a dummy lock object that doesn't do anything about
wake lock,
```

キャプチャされたログをチェックして、ボックスがスタンバイ (0x36) を受信したかどうかを確認します。

```text
[ 3465.670484] cec-dw_hdmi: cec_received_msg_ts: 0f 36
[ 3465.670617] cec-dw_hdmi: cec_receive_notify: 0f 36
01-21 09:47:47.675 0 0 I cec-dw_hdmi: cec_received_msg_ts: 0f 36

04-11 09:16:32.963 299 342 D hdmicec : poll revent:41
01-21 09:47:47.675 0 0 I cec-dw_hdmi: cec_receive_notify: 0f 36
04-11 09:16:32.963 299 342 D hdmicec : poll receive msg
04-11 09:16:32.963 299 342 D hdmicec : poll receive msg[0]:0f
04-11 09:16:32.963 299 342 D hdmicec : poll receive msg[1]:36
```

そうでない場合は、CEC バス上のオシロスコープを使用して、TV が実際にスタンバイを送信したかどうかを確認します。

#### 3.2.3 ボックスはスタンバイ状態になりますが、テレビは起動したままです {#323-box-enters-standby-but-the-tv-stays-awake}

テレビの電源を入れた直後にこの問題が発生する場合は、15 秒待ってからもう一度試してください。一部のテレビは、電源投入後のスタンバイ メッセージを短時間無視します。

次のログをチェックして、スタンバイ フローを確認します。

```text
04-11 08:37:13.823 394 394 V HdmiControlService: On standby-action cleared:4
04-11 08:37:13.823 394 394 V HdmiControlService: onStandbyCompleted

04-11 08:37:13.927 296 296 I hdmicec : send msg LEN:2,opcode:36,addr:4f
```

存在しない場合、または最初の 2 行のみが表示される場合は、次のコードをトレースします。

```text
frameworks/base/services/core/java/com/android/server/hdmi/HdmiControlService.java
```

次に、これらのログをチェックして、スタンバイ メッセージの送信が成功したことを確認します。

```text
04-11 08:37:13.928 0 0 I cec-dw_hdmi: cec_transmit_msg_fh: 4f 36
04-11 08:37:13.991 0 0 I cec-dw_hdmi: cec_transmit_done_ts: status 01
```

存在しない場合は、次のパスの hdmi_cec_send_message が正しく呼び出され、IOCTL CEC_TRANSMIT が正常に呼び出されているかどうかを確認します。

```text
Hardware/rockchip/hdmicec/hdmi_cec.cpp
```

両方のログが表示されても、cec_transmit_done_ts ステータスが 01 でない場合は、送信中に CEC バス エラーが発生しました。 HDMI コントローラー レジスターと CEC 信号を一緒に分析します。

#### 3.2.4 ボックスは起動しますが、テレビは起動しません {#324-box-wakes-but-the-tv-does-not}

§3.2.1 に従って、通常のボックスの再開を確認し、CEC の初期化を確認します。

CEC ウェイクアップ メッセージが正常に送信されたかどうかを確認します。

```text
04-11 09:27:37.540 0 0 I cec-dw_hdmi: cec_transmit_msg_fh: 40 0d
04-11 09:27:37.593 0 0 I cec-dw_hdmi: cec_transmit_done_ts: status 01
04-11 09:27:37.594 0 0 I cec-dw_hdmi: cec_transmit_msg_fh: 4f 82 30 00

04-11 09:27:37.707 0 0 I cec-dw_hdmi: cec_transmit_done_ts: status 01
```

両方のログが表示されても送信に失敗した場合 (ステータスが 01 ではない)、HDMI コントローラー レジスタと CEC 信号を分析します。存在しない場合は、次の onAddressAllocated から始まる ActiveSource および TextViewOn 送信フローをトレースします。

```text
Frameworks/base/services/core/java/com/android/server/hdmi/HdmiCecLocalDevicePlayback.java
```

#### 3.2.5 テレビのリモコンでボックス UI を制御できない {#325-tv-remote-cannot-control-the-box-ui}

テレビのブランドやモデルは大きく異なるため、普遍的な解決策はありません。以下の経験に基づいた提案は、すべてのテレビに適用できるわけではありません。

専用の CEC 入力ソースを確認します。一部の Samsung TV では、この機能を使用するには Anynet 入力に切り替える必要があります。

TV が安定した動作状態に達したら、たとえばシステムの onetouchplay インターフェイスを通じて ActiveSource を送信します。

```text
Frameworks/base/services/core/java/com/android/server/hdmi/OneTouchPlayAction.java
```

## 4. . リファレンス {#4-references}

HDMISpecification1_4b.pdf

RockchipAndroid5.x_HDMI_CEC_软件说明.doc (ソースファイル名)

[HDMI-CEC コントロールサービス (Android ドキュメント)](https://source.android.google.cn/devices/tv/hdmi-cec)

{% endraw %}
