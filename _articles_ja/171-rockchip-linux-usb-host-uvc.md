---
title: RockchipLinux USBホストUVCトラブルシューティング:ツール、ドライバ、帯域幅、遅延
description: RockchipLinux USBホストUVCトラブルシューティング:ツール、ドライバ、帯域幅、遅延 — V1.0.0
excerpt: RockchipLinux USBホストUVCトラブルシューティング:ツール、ドライバ、帯域幅、遅延
translation_key: 171-rockchip-linux-usb-host-uvc
slug: 171-rockchip-linux-usb-host-uvc
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- UVC
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

中国RK-PC-YF-493 V1.0.0からの完全な技術的な内容。 そのスコープ表は、MCU と Linux4.19 以降を除くすべての Rockchip チップをリストしますが、主に Linux5.10 を使用する特定のデバッグ方法が使用されます。 ユニバーサルカーネルやArmSoMボードのサポートは、この限りではありません。 基板、SOC、SDK/BSP、ホストコントローラ、V4L2/libusb、カメラの設定を確認します。 ハードウェアコマンドやArmSoMテストは行いません。 対応する英語PDFが存在しません。英語/ロシア語/ドイツ語は中国語の5つの数字で完全な翻訳です。

> ソースの問題とリスク:H256は、可能なコーデックの名前のtypoとして保持されます。 ソースに定めるUSB2.0 80%制約から95%以上の逸脱を上げると、同じバスで非周期的なデバイスを破棄し、xHCIに適用されない。それは、比類のない一般的な修正ではありません。 高固定CPU/DDR周波数と無効なIDLE /自動サスペンド増加電力と熱。 結合/結合は活動的なUSBサービスを中断します。 バックアップを最初に確認し、SDK、回復パス、コンポーネントの評価を確認します。

> ソース uvc-data.py は、空白/短い行または 16 進数の構文を検証することなく、解析形式を想定して line[0]/line[1] にアクセスします。 十字線のeofの状態および最終的なフレームの節約は実データ検証を要求します。 元のアルゴリズムは保持されます。抽出が実行されず、検証されることはありません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

## 1. . UVC通信フロー {#1-uvc-communication-flow}

図1は、Linux UVC通信を示しています。 左側はUSBデバイスUVCモジュールとカーネルパスを識別します。右側はUSBホストのカウンターパートを示しています。 このガイドは、主にRockchipLinux-5.10でホスト側UVCドライバを診断します。この方法は必ずしもすべてのカーネルに適用されず、UVCアプリケーションを診断しません。 ホストアプリケーションは、UVCドライバまたは一般的なUSB Devioドライバでlibusbを介してV4L2を介して通信することができます。 Rockchipは両方をサポートしています。アプリケーションはどの用途で使われているかを判断します。

![中国原産の中国製オリジナル技術図](/docs/rockchip-linux-usb-host-uvc/assets/cn-p004-figure-01.webp)

図1. Linux UVC通信フロー

## 2. . 一般的なUVCデバッグツール {#2-common-uvc-debugging-tools}

### 2.1 USBプロトコルアナライザ {#21-usb-protocol-analyzer}

USBプロトコルアナライザは、パケットとプロトコル解析のリアルタイムでバストラフィックをキャプチャします。 図2は、一般的なUSB 2.0接続を示しています。デバイスとホスト間でのアナライザーを差し込み、PC上で対応する解析ソフトウェアをインストールします。 これは、障害がデバイスまたはホスト側にあるかどうかを識別するための最も直接かつ効果的な方法です。

![中国原産の中国製オリジナル技術図](/docs/rockchip-linux-usb-host-uvc/assets/cn-p005-figure-01.webp)

図2. USBの検光子の関係。 アナライザは、これらの一般的なUVCの問題を調査するのに役立ちます。

1. UVCプレビューを開く失敗。

2. UVCプレビューレイテンシ。

3. 凍結UVCプレビュー。

4. フレームレート統計と画像データデコード。

5. UVC ドライバーの読み込み障害。 これらの問題には、アナライザは適していません。

1. USB信号の質。

2. UVCの切断を期待していない。

3. UVC通信時のUSBコントローラーEMIエラー 帯域幅のオシロスコープを使用して、USB の目図、高速ハンドシェイク信号、VBUS 電圧の崩壊を測定し、信号の問題、予期しない接続と EMI を分析します。

### 2.2 usbmon キャプチャと分析ツール {#22-usbmon-capture-and-analysis-tools}

usbmon(USBモニター)はLinuxカーネルのパケットキャプチャツールです。 USBコアとUVCなどのクラスドライバーとUSBコアとホストコントローラドライバ間でのやり取りをキャプチャします。 カーネルUVC処理を理解し、UVC/Controller-driverの問題を見つけるために、vusb-analyzerまたはWiresharkを使用してusbmonパケットを分析します。 ドライバーはドライバー/usb/mon/の下にあります。 以下のように有効にします。

1. カーネルでCONFIG_USB_MONを有効にします。

2. マウントデバッファ:マウント -tデバッファ none_debugs /sys/kernel/debug. デバッグが既にインストールされているというメッセージが多岐に渡ります。 ほとんどのRockchipSDKリリースでは、デフォルトでusbmonを有効にします。ls /sys/kernel/debug/usb/usbmon/で確認してください。 https://vusb-analyzer.sourceforge.net/download.html. Ubuntuのインストールからvusb-analyzerをダウンロード: sudo apt-getインストールvusb-analyzer. 次の例では、RK3588 EVB1 USB2 HOST0のUVC周辺機器を使用します。

1. USBバス番号をusbmonに表示することを確認します。 ナンバー1/2/3など、プラットフォームバスを特定し、各USBデバイスは1つのバスに所属しています。 番号 0 は、すべてのバスをキャプチャします。 s/t/u は保存されたフォーマットを選択します。 u は通常使用されます。

```text
console:/sys/kernel/debug/usb/usbmon # ls
0s  1s  1u  2t  3s  3u  4t  5s  5u  6t
0u  1t  2s  2u  3t  4s  4u  5t  6s  6u
```

2. デバイスバスで、機器IDと製品IDでデバイスを区別し、lsusbを使用して監視できます。

```text
console:/sys/kernel/debug/usb/usbmon # lsusb
Bus 005 Device 001: ID 1d6b:0002
Bus 003 Device 001: ID 1d6b:0001
Bus 002 Device 005: ID 046d:0823
Bus 001 Device 001: ID 1d6b:0002
Bus 006 Device 001: ID 1d6b:0003
Bus 004 Device 001: ID 1d6b:0001
Bus 002 Device 001: ID 1d6b:0002
```

バス002はバス2を意味します。 ID 046d:0823 は、ベンダー/製品 ID によって監視されたデバイスを識別し、そのデバイスがバス2を使用するようにします。

3. ユーザのトラフィックをキャプチャ: cat /sys/kernel/debug/usb/usbmon/2u &gt; /data/usbmon.mon

4. パケットを分析: vusb-analyzer usbmon.mon

### 2.3 v4l2-ctl {#23-v4l2-ctl}

v4l2-ctl は、Linux V4L2 ビデオ デバイス (/dev/video*) を制御し、サポートされているフォーマットのクエリや指定された解像度とフォーマットで画像のキャプチャを含みます。 Linux UVC ドライバーは V4L2 を使用します。 UVCアプリケーションが疑われる場合は、アプリケーションの影響を除外するためにv4l2-ctlでデバイスを操作します。

1. v4l2-ctl --list-devices は、V4L2 で登録されたすべてのビデオデバイスを含むすべてのデバイスをリストします。

例:

```text
console:/ # v4l2-ctl --list-devices
UVC Camera (046d:0823) (usb-fc800000.usb-1):
        /dev/video21
        /dev/video22
```

1つのUSBカメラは、画像/ビデオキャプチャとメタデータキャプチャの2つのデバイスに対応しています。

2. v4l2-ctl --list-formats-ext --device path/to/video_device は、指定されたデバイスに対してサポートされているプレビュー形式をリストします。 事例:

```text
console:/ # v4l2-ctl --list-formats-ext --device /dev/video21
ioctl: VIDIOC_ENUM_FMT
        Index       : 0
        Type        : Video Capture
        Pixel Format: 'YUYV'
        Name        : YUYV 4:2:2
                Size: Discrete 640x480
                        Interval: Discrete 0.033s (30.000 fps)
                        Interval: Discrete 0.042s (24.000 fps)
                        Interval: Discrete 0.050s (20.000 fps)
                        Interval: Discrete 0.067s (15.000 fps)
                        Interval: Discrete 0.100s (10.000 fps)
                        Interval: Discrete 0.133s (7.500 fps)
                        Interval: Discrete 0.200s (5.000 fps)
         ......
```

3. v4l2-ctl --all --device path/to/video_device は、指定されたデバイスに関する情報をすべて取得します。 事例:

```text
console:/ # v4l2-ctl --all --device /dev/video21
Driver Info:
        Driver name      : uvcvideo
        Card type        : UVC Camera (046d:0823)
        Bus info         : usb-fc800000.usb-1
        Driver version   : 5.10.198
        Capabilities     : 0x84a00001
                Video Capture
                Metadata Capture
                Streaming
                Extended Pix Format
                Device Capabilities
        Device Caps      : 0x04200001
                Video Capture
                Streaming
                Extended Pix Format
        ......
```

4. v4l2-ctl --device パス/to/video_device --set-fmt-video=width=width,height=height,pixelformat=MJPG --stream-to=path/to/output.jpg --stream-count=1 は、選択した解像度とフォーマットでイメージをキャプチャします。 例:video21から1920x1080 MJPGフレームをキャプチャし、/sdcard/DCIM/で保存します。

```text
v4l2-ctl --device /dev/video21 --set-fmt-video=width=1920,height=1080,pixelformat=MJPG --stream-mmap --stream-to=/sdcard/DCIM/output_1920.jpg --stream-count=1
```

5. v4l2-ctl --device パス/to/video_device --set-fmt-video=width=width,height=height,pixelformat=format --stream-to=path/to/output --stream-count=number_of_frames_to_capture は指定された解像度でストリームをキャプチャします。 例1:1920x1080 MJPGの100フレームをビデオ21からキャプチャし、/sdcard/DCIM/で保存します。

```text
v4l2-ctl --device /dev/video21 --set-fmt-video=width=1920,height=1080,pixelformat=MJPG --stream-mmap --stream-to=/sdcard/DCIM/output.mjpg --stream-count=100
```

例2:1920x1080 MJPGストリームをビデオ21から継続的にキャプチャします。

```text
v4l2-ctl --device /dev/video21 --set-fmt-video=width=1920,height=1080,pixelformat=MJPG --stream-mmap
```

## 3. . Kernel UVCデバッグインターフェース {#3-kernel-uvc-debugging-interfaces}

### 3.1 UVCドライバーデバッギングインターフェイス {#31-uvc-driver-debugging-interface}

UVCドライバーは、ドライバ/メディア/usb/uvc の対象となります。 システムモジュールインターフェイスは、デフォルトで無効にされたトレース情報を有効にします。: /sys/module/uvcvideo/parameters/trace. echo 0xffff &gt; /sys/module/uvcvideo/parameters/trace で有効にします。 メッセージを KERN_DEBUG で使用し、dmesg で表示できます。 シリアル端末に出力するには、プリントクレベルを変更します。 echo 8 &gt; /proc/sys/kernel/printk。

動的にトレースを無効に: echo 0 &gt; /sys/module/uvcvideo/parameters/trace. 次の例では、RK3588 USB2 HOST0のUVC周辺機器のプレビューを開くときにトレースを示しています。

```text
[   60.780597][  T477] uvcvideo: uvc_v4l2_open
[   60.843298][  T477] uvcvideo: Resuming interface 2
[   60.843318][  T477] uvcvideo: Resuming interface 3
[   60.852317][  T477] uvcvideo: uvc_v4l2_release
[   60.855127][  T477] uvcvideo: uvc_v4l2_open
[   60.877415][  T477] uvcvideo: Trying format 0x47504a4d (MJPG): 2592x1944.
[   60.877525][  T477] uvcvideo: Using default frame interval 100000.0 us (10.0
fps).
[   60.910575][  T477] uvcvideo: Device requested 3060 B/frame bandwidth.
[   60.910622][  T477] uvcvideo: Selecting alternate setting 11 (3060 B/frame
bandwidth).
[   60.913504][  T477] uvcvideo: Allocated 5 URB buffers of 32x3060 bytes each.
[   60.913836][  T477] uvcvideo: uvc_v4l2_poll
[   62.010310][    C0] uvcvideo: Frame complete (EOF found).
[   62.010438][    C0] uvcvideo: frame 1 stats: 1111/763/1876 packets,
1/1111/1876 pts (early initial), 1875/1876 scr, last pts/stc/sof
223854994/228661160/514
```

### 3.2 V4L2デバッギングインターフェイス {#32-v4l2-debugging-interface}

Linux UVC ドライバーは、カーネルとアプリケーション間でキュー buf と dequeue buf の V4L2 を使用します。 V4L2 は、キューバグ、デュー・バグ、バグの実行のためにカーネルトレースのトレースポイントを 1 に実装します。 これらのカーネルトレースの設定を有効にします。

```text
Kernel hacking  --->
    [*] Tracers  --->
        [*]   Trace process context switches and events
        [*]   Enable uprobes-based dynamic events
        [*]   Trace gpio events：
```

V4L2は、これらのトレースイベントをサポートしています。

```text
/sys/kernel/debug/tracing/events/vb2# ls
enable  filter  vb2_buf_done  vb2_buf_queue  vb2_dqbuf  vb2_qbuf
/sys/kernel/debug/tracing/events/v4l2]# ls
enable  v4l2_dqbuf  vb2_v4l2_buf_done   vb2_v4l2_dqbuf
filter  v4l2_qbuf   vb2_v4l2_buf_queue  vb2_v4l2_qbuf
```

詳細な使用方法は、 /sys/kernel/debug/tracing/README を参照してください。

### 3.3 動的USBコントローラーのreinitialization {#33-dynamic-usb-controller-reinitialization}

/sys/bus/platform/drivers/[usb_controller_name]/bind, unbind. チップ固有のUSBコントローラー名で[usb_controller_name]を置き換えます。 UVC転送が失敗し、自動的に回復できないときは、手動で管理者を再初期化して、責任があるかどうかを調べます。 例:RK3588 EVB1.

```text
/* USB2 HOST0/1 OHCI 控制器驱动 */
console:/sys/bus/platform/drivers/ohci-platform # ls
bind  fc840000.usb  fc8c0000.usb  uevent  unbind

/* USB2 HOST0/1 EHCI 控制器驱动 */
console:/sys/bus/platform/drivers/ehci-platform # ls
bind  fc800000.usb  fc880000.usb  uevent  unbind

/* USB3 OTG1_HOST 控制器驱动 */
console:/sys/bus/platform/drivers/xhci-hcd # ls
bind  uevent  unbind  xhci-hcd.8.auto

/* USB3 OTG0/1 控制器驱动 */
console:/sys/bus/platform/drivers/dwc3 # ls
bind  fc000000.usb  fc400000.usb  uevent  unbind

执⾏如下命令，可以重新初始化 USB2 HOST0 接⼝对应的 OHCI/EHCI 控制器
echo fc840000.usb > /sys/bus/platform/drivers/ohci-platform/unbind
echo fc800000.usb > /sys/bus/platform/drivers/ehci-platform/unbind
echo fc800000.usb > /sys/bus/platform/drivers/ehci-platform/bind
echo fc840000.usb > /sys/bus/platform/drivers/ohci-platform/bind
```

## 4. . UVCデバッグ方法 {#4-uvc-debugging-methods}

### 4.1 USB割込みCPUの親和性 {#41-usb-interrupt-cpu-affinity}

目的:破損したプレビューまたは不安定なUVCフレームレートを低速USB割込み処理による高負荷で解析および解決します。 Linux は /proc/irq/[irq_num]/smp_affinity_list を CPU/interrupt の親和性のために提供します; それは非公式な CPU リストを含んでいます。 CPU 番号付けは、CPU0 や CPU1 などの 0 で始まります。 例:RK3588 EVB1 USB OTG0 を CPU1 に割込みます。

```text
console:/ # cat /proc/interrupts | grep dwc
153:         77          0          0          0          0          0          0
         0     GICv3 252 Level     dwc3
console:/ # echo 1 > /proc/irq/153/smp_affinity_list
```

### 4.2 UVCオートサスペンドを無効にする {#42-disabling-uvc-autosuspend}

目的:RockchipのUVC周辺機器の自律的な互換性の問題について調査します。 次のコマンドは、初期診断のためにUSBオートサスペンドを動的に無効にします。

```text
for i in $(find /sys -name control | grep usb);
do echo on > $i;
echo "echo on > $i";
done;
```

autosuspend を無効にすると、特定の周辺機器の問題を解決する場合には、Rockchipの不適合性を自動監視します。 USBドライバを変更して、その周辺機器をオートサスペンドブラックリストに追加します。 VID、PID=0x05a3,0x9230 の Linux-5.10 の例:

```text
diff --git a/drivers/usb/core/quirks.c b/drivers/usb/core/quirks.c
index 76ac5d6555ae..d799e93b9a0d 100644
--- a/drivers/usb/core/quirks.c
+++ b/drivers/usb/core/quirks.c
@@ -322,6 +322,9 @@ static const struct usb_device_id usb_quirk_list[] = {
        /* Alcor Micro Corp. Hub */
        { USB_DEVICE(0x058f, 0x9254), .driver_info = USB_QUIRK_RESET_RESUME },

+       /* HD Camera Manufacturer */
+       { USB_DEVICE(0x05a3, 0x9230), .driver_info = USB_QUIRK_AUTO_SUSPEND },
```

表1は、既知のオートサスペンド互換性の問題でUVC周辺機器をリストします。 表1. USBカメラ自動はブラックリストを中断します。

| ベンダーID(VID) | 商品ID(PID) | メーカー |
| --- | --- | --- |
| 0x05a3 | 0x9230 | マイクロディア |
| 0x05a3 | 0x9320 | マイクロディア |
| 0x0c45 | 0x6321 | ソンイックス |
| 0x0c45 | 0x636a | ソンイックス |
| 0x0c45 | 0x636b | ソンイックス |
| 0x0c45 | 普通 3x64ab | ソンイックス |
| 0x0c45 | 電圧: 0.7x64ac | ソンイックス |
| 0x0e8d | 0x7668 | インフォメーション |
| 普通 3x2bc5 | 0x051f | メディアテック |
| 0x1e10 | 0x4000 | ポイントグレーの研究 |
| 普通 3x15aa | 0x1555 | ギアウェイ電子 |

### 4.3 CPU IDLEを無効にする {#43-disabling-cpu-idle}

目的: 破損したプレビューまたは不安定なフレームレートを調べる。長時間CPU IDLE出口遅延がUSBの中断を遅らせる原因。 RK3588 EVB1 の例:

```text
cpunum=$(cat /proc/cpuinfo | grep processor | wc -l)
for i in `seq 0 $(($cpunum-1))`
do
echo 1 > /sys/devices/system/cpu/cpu$i/cpuidle/state0/disable
echo 1 > /sys/devices/system/cpu/cpu$i/cpuidle/state1/disable
done
```

state* ノードはプラットフォームによって異なります。 RK3399 、例えば、state0/1/2を支えます。

### 4.4 高CPU周波数の固定 {#44-fixed-high-cpu-frequency}

目的:高負荷下で不安定なUVCフレームレートを分析し、解決します。 CPU の知事を性能に置き、CPU を最高周波数で保持し、最高のパフォーマンスを発揮します。

```text
cpunum=$(cat /proc/cpuinfo | grep processor | wc -l)
for i in `seq 0 $(($cpunum-1))`
do
echo performance > /sys/devices/system/cpu/cpu$i/cpufreq/scaling_governor
done
```

### 4.5 固定高 DDR 周波数 {#45-fixed-high-ddr-frequency}

目的: DDR周波数スケーリングによるプレビュースタート障害、破損したプレビューまたは不安定なフレームレートを調査します。 ほとんどのRockchipプラットフォームは、電力を節約するためにDDRをスケールアップします。 2つのシナリオが影響を受ける可能性があります。プレビュー起動時に低いDDR周波数は、起動障害を断続的に引き起こすことができます。プレビュー中にフレームレートの不安定性や破損した圧縮画像を引き起こす可能性があります。 DDR の最高頻度を 2 つの方法セットして下さい。 方法1は主にUVC活動に関係なくDDRをデバッグし、保持するためにです。 方法2は生産に適します:DDRはUVCが活動的である間だけにとどまります、そうでなければ頻度は負荷依存します。 方法1:コマンドラインの設定、RK3588を例にしました。

```text
console:/ # cd /sys/class/devfreq/dmc
console:/sys/class/devfreq/dmc # cat max_freq
2112000000
console:/sys/class/devfreq/dmc # echo userspace > governor
console:/sys/class/devfreq/dmc # echo 2112000000 > userspace/set_freq
```

方法2:UVCドライバを高DDR周波数[推奨]を選択するために変更します。 Linux-4.19 の変更:

```text
From 970e4749125d685dc03ea32e3ae77e6f0ab7cff7 Mon Sep 17 00:00:00 2001
From: "william.wu" <william.wu@rock-chips.com>
Date: Sat, 11 Nov 2023 15:41:10 +0800
Subject: [PATCH] media: uvcvideo: set system status to performance when stream
 on

For rockchip platforms, set performance frequency for the
memory controller when uvc stream on, and clear it after
uvc stream off. It can improve uvc streaming stability.

Signed-off-by: william.wu <william.wu@rock-chips.com>
Change-Id: I1dc0cf10c552bba2c3a0f8a1bb37d90f546eb4a3
---
 drivers/media/usb/uvc/uvc_video.c | 6 ++++++
 1 file changed, 6 insertions(+)

diff --git a/drivers/media/usb/uvc/uvc_video.c b/drivers/media/usb/uvc/uvc_video.c
index ef3832b03709..d2158c94ae47 100644
--- a/drivers/media/usb/uvc/uvc_video.c
+++ b/drivers/media/usb/uvc/uvc_video.c
@@ -25,6 +25,8 @@
 #include <media/v4l2-common.h>
 #include "uvcvideo.h"
+#include <dt-bindings/soc/rockchip-system-status.h>
+#include <soc/rockchip/rockchip-system-status.h>

 /* ------------------------------------------------------------------------
  * UVC Controls
@@ -2149,6 +2151,7 @@ int uvc_video_enable(struct uvc_streaming *stream, int
enable)
        }

        uvc_video_clock_cleanup(stream);
+       rockchip_clear_system_status(SYS_STATUS_PERFORMANCE);
        return 0;
    }

@@ -2161,6 +2164,8 @@ int uvc_video_enable(struct uvc_streaming *stream, int
enable)
    if (ret < 0)
        goto error_commit;

+   rockchip_set_system_status(SYS_STATUS_PERFORMANCE);
+
    ret = uvc_init_video(stream, GFP_KERNEL);
    if (ret < 0)
        goto error_video;
@@ -2168,6 +2173,7 @@ int uvc_video_enable(struct uvc_streaming *stream, int
enable)
    return 0;

 error_video:
+   rockchip_clear_system_status(SYS_STATUS_PERFORMANCE);
    usb_set_interface(stream->dev->udev, stream->intfnum, 0);
 error_commit:
    uvc_video_clock_cleanup(stream);
--
2.34.1
```

Linux-5.10 の変更:

```text
From ab0546fdd01a8a8df0f15d0c648fa73aba76d173 Mon Sep 17 00:00:00 2001
From: William Wu <william.wu@rock-chips.com>
Date: Wed, 8 Nov 2023 09:49:48 +0800
Subject: [PATCH] media: uvcvideo: set system status to performance when stream
 on

For rockchip platforms, set performance frequency for the
memory controller when uvc stream on, and clear it after
uvc stream off. It can improve uvc streaming stability.

Signed-off-by: William Wu <william.wu@rock-chips.com>
Change-Id: I1dc0cf10c552bba2c3a0f8a1bb37d90f546eb4a3
---
 drivers/media/usb/uvc/uvc_video.c | 6 ++++++
 1 file changed, 6 insertions(+)
diff --git a/drivers/media/usb/uvc/uvc_video.c b/drivers/media/usb/uvc/uvc_video.c
index 03dfe96bceba..79ffe93b19ae 100644
--- a/drivers/media/usb/uvc/uvc_video.c
+++ b/drivers/media/usb/uvc/uvc_video.c
@@ -20,6 +20,8 @@
 #include <media/v4l2-common.h>

 #include "uvcvideo.h"
+#include <dt-bindings/soc/rockchip-system-status.h>
+#include <soc/rockchip/rockchip-system-status.h>

 /* ------------------------------------------------------------------------
  * UVC Controls
@@ -2139,6 +2141,8 @@ int uvc_video_start_streaming(struct uvc_streaming *stream)
    if (ret < 0)
        goto error_commit;

+   rockchip_set_system_status(SYS_STATUS_PERFORMANCE);
+
    ret = uvc_video_start_transfer(stream, GFP_KERNEL);
    if (ret < 0)
        goto error_video;
@@ -2146,6 +2150,7 @@ int uvc_video_start_streaming(struct uvc_streaming *stream)
    return 0;

 error_video:
+   rockchip_clear_system_status(SYS_STATUS_PERFORMANCE);
    usb_set_interface(stream->dev->udev, stream->intfnum, 0);
 error_commit:
    uvc_video_clock_cleanup(stream);
@@ -2176,4 +2181,5 @@ void uvc_video_stop_streaming(struct uvc_streaming *stream)
    }

    uvc_video_clock_cleanup(stream);
+   rockchip_clear_system_status(SYS_STATUS_PERFORMANCE);
 }
--
2.34.1
```

### 4.6 UVCフレームのデコード {#46-decoding-uvc-frames}

目的: ホストの問題からデバイスを区別するために、UVC プレビューまたは録画の画像の破損を分析します。 例:ロジクールUVCカメラ(idVendor=046d、idProduct=0823)からMJPGフレームをデコードし、帯域幅の高域幅の誤転送をサポートします。 以下のように、キャプチャとデコードを解除します。

1. MJPGプレビュー中にUSBバスのトラフィックをキャプチャするために、Ellisys USB2.0アナライザを使用してください。

2. 図3に示すようにテキストをエクスポートし、保存:ファイル-&gt;エクスポート-&gt;トランザクションデータ-&gt;テキスト。

3. UVC txt ファイルをエディタで開き、UVC 仕様のペイロードヘッダのフォーマットに応じてフレームヘッダー情報を見つけます。 [2] 図4では、ヘッダー長は0x0Cで、ヘッダ情報は0x8Cです。

4. ヘッダー情報を Python スクリプト uvc-data.py に渡して、 txt ファイルを解析します。スクリプトは UVC イメージを自動的に .jpg ファイルに保存します。

![中国原産の中国製オリジナル技術図](/docs/rockchip-linux-usb-host-uvc/assets/cn-p016-figure-01.webp)

図3. UVCアナライザデータ

![中国原産の中国製オリジナル技術図](/docs/rockchip-linux-usb-host-uvc/assets/cn-p016-figure-02.webp)

図4. UVCテキストデータ。 Pythonフレームデコードスクリプトuvc-data.py:

```text
# -*- coding: utf-8 -*-
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('--file', '-f', type=str, required=True, default='',
help='The txt format file of uvc data')
parser.add_argument('--header_len', '-l', type=str, required=True, default='',
help='Length of uvc header in bytes')
parser.add_argument('--header_info','-i', type=str, required=True, default='',
help='Information of uvc header')
parser.add_argument('--count', '-n', type=int, default=10, help='The count of images to saved')
args = parser.parse_args()

def get_photo(cnt = 0):
    src = open(args.file, 'r')
    uvc_header_len = int(args.header_len, 16)
    uvc_header_info = int(args.header_info, 16)
    uvc_header_even_frame = uvc_header_info & 0xFC
    uvc_header_even_frame_eof = uvc_header_even_frame | 0x02
    uvc_header_odd_frame = (uvc_header_info & 0xFC) | 0x01
    uvc_header_odd_frame_eof = (uvc_header_odd_frame | 0x02)
    pic = []
    num = 0
    eof = 0
    uvc_first_frame = 0
    uvc_payload_offset = 0

    print('UVC Header Length:        ', hex(uvc_header_len), 'Bytes')
    print('UVC Header EVEN Frame:    ', hex(uvc_header_even_frame))
    print('UVC Header EVEN Frame EOF:', hex(uvc_header_even_frame_eof))
    print('UVC Header ODD Frame:     ', hex(uvc_header_odd_frame))
    print('UVC Header ODD Frame EOF: ', hex(uvc_header_odd_frame_eof))

    for line in src:
        line = line.split(' ')
        data0 = int(line[0], 16)
        data1 = int(line[1], 16)

        if ((data0 == uvc_header_len) and
            ((data1 == uvc_header_even_frame) or (data1 ==
uvc_header_odd_frame))):
            uvc_payload_offset = uvc_header_len
            uvc_first_frame = 1
        elif ((data0 == uvc_header_len) and
            ((data1 == uvc_header_even_frame_eof) or
            (data1 == uvc_header_odd_frame_eof) or
            (data1 == ((uvc_header_even_frame_eof & 0x0F) | 0x10)) or
            (data1 == ((uvc_header_odd_frame_eof & 0x0F) | 0x10)))):
            uvc_payload_offset = uvc_header_len
            uvc_first_frame = 0
            eof = 1
        else:
            uvc_payload_offset = 0
            uvc_first_frame = 0
            eof = 0

        if (eof == 1 and uvc_first_frame == 1):
            path = 'photo_' + str(num) + '.jpg'
            print(path + ' Saved ' + str(len(pic)) + 'Bytes')
            dst = open(path, 'wb+')
            dst.write(bytes.fromhex(''.join(pic)))
            dst.close()
            num += 1
            pic = []
            eof = 0
            if (cnt != 0 and cnt == num):
                break
        if (len(line) > uvc_payload_offset):
            for i in range(uvc_payload_offset, len(line)):
                pic.append(line[i])

    src.close()

get_photo(args.count)
```

使用例：

```text
# 查看 uvc-data.py 使⽤⽅法
# -f: 待解析的 uvc 数据⽂本⽂件，必要参数；
# -l: 待解析的  帧头⻓度，必要参数；
# -i: 待解析的 uvc 帧头信息，必要参数；
# -n：待解析和保存的 uvc 帧图像数量；
python uvc-data.py -h
usage: uvc-data.py [-h] --file FILE --header_len HEADER_LEN --header_info
HEADER_INFO [--count COUNT]

options:
  -h, --help            show this help message and exit
  --file FILE, -f FILE  The txt format file of uvc data
  --header_len HEADER_LEN, -l HEADER_LEN
                        Length of uvc header in bytes
  --header_info HEADER_INFO, -i HEADER_INFO
                        Information of uvc header
  --count COUNT, -n COUNT
                        The count of images to saved
# 解析 uvcdata.txt，uvc 帧头⻓度为 0x0c，uvc 帧头信息为 0x8c，保存 5 张图象
python uvc-data.py -f uvcdata.txt -l 0c -i 8c -n 5
UVC Header Length:         0xc Bytes
UVC Header EVEN Frame:     0x8c
UVC Header EVEN Frame EOF: 0x8e
UVC Header ODD Frame:      0x8d
UVC Header ODD Frame EOF:  0x8f
photo_0.jpg Saved 516573Bytes
photo_1.jpg Saved 827193Bytes
photo_2.jpg Saved 827585Bytes
photo_3.jpg Saved 3120193Bytes
photo_4.jpg Saved 188340Bytes
```

### 4.7 UVCドライバーの最適化 {#47-optimizing-the-uvc-driver}

1. UVCURBの回数を増やします。 目的:より大きいUSBのコントローラーの中断応答の潜在能力を許容して下さい。 影響:URBの緩衝フレームのデータおよび増加の下検分レイテンシ。 Linux-4.19 の例:

```text
diff --git a/drivers/media/usb/uvc/uvcvideo.h b/drivers/media/usb/uvc/uvcvideo.h
index 96632cc58d77..3761946af110 100644
--- a/drivers/media/usb/uvc/uvcvideo.h
+++ b/drivers/media/usb/uvc/uvcvideo.h
@@ -173,7 +173,7 @@
 #define DRIVER_VERSION         "1.1.1"

 /* Number of isochronous URBs. */
-#define UVC_URBS               5
+#define UVC_URBS               32
 /* Maximum number of packets per URB. */
 #define UVC_MAX_PACKETS                32
 /* Maximum status buffer size in bytes of interrupt URB. */
```

2. デフォルトのusb_alloc_coherentからkmallocにUVC DMAバッファの割り当てを変更して、ソフトウェアの読み込みと解析効率を改善します。 影響: USB のドライバーは DMA バッファーのキャッシュの一貫性を保障しなければなりません。 Rockchip USB ドライバーは、デフォルトで既にサポートしています。ソフトウェアの変更は必要ありません。

```text
diff --git a/drivers/media/usb/uvc/uvc_video.c b/drivers/media/usb/uvc/uvc_video.c
index d2158c94ae47..fff3c710bc97 100644
--- a/drivers/media/usb/uvc/uvc_video.c
+++ b/drivers/media/usb/uvc/uvc_video.c
@@ -1604,7 +1604,7 @@ static void uvc_free_urb_buffers(struct uvc_streaming
*stream)
                struct uvc_urb *uvc_urb = &stream->uvc_urb[i];

                if (uvc_urb->buffer) {
-#ifndef CONFIG_DMA_NONCOHERENT
+#if 0
                        usb_free_coherent(stream->dev->udev, stream->urb_size,
                                        uvc_urb->buffer, uvc_urb->dma);
 #else
@@ -1651,7 +1651,7 @@ static int uvc_alloc_urb_buffers(struct uvc_streaming
*stream,
                        struct uvc_urb *uvc_urb = &stream->uvc_urb[i];

                        stream->urb_size = psize * npackets;
-#ifndef CONFIG_DMA_NONCOHERENT
+#if 0
                        uvc_urb->buffer = usb_alloc_coherent(
                                stream->dev->udev, stream->urb_size,
                                gfp_flags | __GFP_NOWARN, &uvc_urb->dma);
@@ -1768,7 +1768,7 @@ static int uvc_init_video_isoc(struct uvc_streaming
*stream,
                urb->context = uvc_urb;
                urb->pipe = usb_rcvisocpipe(stream->dev->udev,
                                ep->desc.bEndpointAddress);
-#ifndef CONFIG_DMA_NONCOHERENT
+#if 0
                urb->transfer_flags = URB_ISO_ASAP | URB_NO_TRANSFER_DMA_MAP;
                urb->transfer_dma = uvc_urb->dma;
 #else
@@ -1834,7 +1834,7 @@ static int uvc_init_video_bulk(struct uvc_streaming
*stream,

                usb_fill_bulk_urb(urb, stream->dev->udev, pipe, uvc_urb->buffer,
                                  size, uvc_video_complete, uvc_urb);
-#ifndef CONFIG_DMA_NONCOHERENT
+#if 0
                urb->transfer_flags = URB_NO_TRANSFER_DMA_MAP;
                urb->transfer_dma = uvc_urb->dma;
 #endif
```

## 5. .. 一般的なUVCの問題 {#5-common-uvc-problems}

### 5.1 プレビュー起動障害 {#51-preview-startup-failure}

プレビュースタート失敗は一般的に5つのケースに分類されます。 ケース1:USB高速ハンドシェイク故障。 ほとんどのUVC装置は、高速・超高速でのみ動作します。 信号の問題がフルスピードへの接続を低下させると、プレビューは正常に動作しません。 シリアルポートを介したUSBの列挙を調べる。以下のようなフルスピードメッセージでハンズハク障害を示します。

```text
usb 3: new full-speed USB device number 3 using ohci-platform
usb 3: not running at top speed; connect to a high speed hub
```

救済: 原因を決定するために、高速ハンドシェイク信号をoscilloscopeで調べ、ハードウェアの最適化とソフトウェアPHY登録調整を組み合わせます。 ケース2:UVCプローブ制御/コンミット制御帯域幅交渉エラー。 プレビューの前に、ホストとデバイスは図5に示すように4つのステージで交渉します。

1. ホストは、デバイス(PROBE)に目的の設定を送信します。

2. デバイスは、その機能にそれらの設定を調整し、それらを返します(PROBE)。

3. ホストが設定を承諾した場合、それらを送信(COMMIT)。

4. デバイスは、ホストCOMMITによると、フォーマット、解像度、帯域幅、およびその他のパラメータを設定します。

![中国原産の中国製オリジナル技術図](/docs/rockchip-linux-usb-host-uvc/assets/cn-p021-figure-01.webp)

図5. UVCパラメータ交渉。 救済:分析者または usbmon を使用して、列挙とプレビュースタートの交換全体をキャプチャし、交渉を検証します。 問題としてプローブ/コミットが確認された場合、対応するドライバやアプリケーションロジックを変更します。

ケース3:異常なホスト操作。 USB 2.0 は、ホストがすべてのトランザクションを開始する必要があります。デバイスは、データを自発的に送信することはできません。 ホストがストリーミングオンのSetInterfaceを省略したり、その後のストリームエンドポイントにパケットを送らないと、デバイスは画像を転送できません。 救済: アナライザで完全なUSBトランザクションをキャプチャします。 一つなく、ホストの動作をusbmonセクションで監視します。

場合4:Autosuspendの互換性。 Rockchip UVC Host はデフォルトで自動監視機能を有効にして電力を節約しますが、一部の周辺機器は互換性がないためプレビューが失敗します。 UVCオートサスペンドを解除するセクションを参照してください。

ケース5:DDRスケーリングがキャプチャを破壊する。 低DDR周波数は、USB制御バスレイテンシを上げます。UVCの閉塞率を超えると、プレビュー起動を防ぐことができます。 固定高DDR周波数のセクションを参照してください。

### 5.2 不安定なプレビューフレームレート {#52-unstable-preview-frame-rate}

フレームレートはUSBの中断応答時間、USBバスアクセスの待ち時間、UVCフレームparsingの時間および他の要因によって決まります。 耐圧性は高負荷下で顕著です。 救済:USB割込みの親和性、CPU IDLEの無効化、固定高CPU周波数および固定高DDR周波数でセクションを使用して、中断応答、バスレイテンシ、CPU性能を改善します。

### 5.3 破損したプレビュー画像 {#53-corrupted-preview-images}

ほとんどのUVC周辺機器は、USB転送の非連続使用: タイムリーに信頼性が低い、失われたまたは破損したデータの再送信なし。 アナライザは診断をスピードアップします。 フォーマットには、非圧縮YUVと圧縮されたMJPG / H264 / H256(ソースのスペル)が含まれています。 破損の原因は異なります。 ケース1:破損した非圧縮プレビュー。 ドライバーは、フレームサイズを完全チェックし、受信したサイズが理論的なサイズと異なるフレームを破棄し、物理的なバスのエラーやフレームを紛失することを避けます。 そのため、コントローラドライバによる信号品質の問題や遅延の発生処理は、当初は除外することができます。 分析のステップ:

1. 写真を眺めながら、継続的に不必要なプレビュートラフィックをキャプチャします。 破損時は、解析を速やかに停止し、フレームデコードセクションで説明したPythonスクリプトでデータを保存し、画像を抽出します。

2. キャプチャしたデータとデコードされた画像が正しい場合は、問題はホスト上にあります。 それ以外の場合、周辺機器が送信したソースデータは既に異常です。デバイスを調べます。

3. ホスト上で、USB-Controller DMA-buffer キャッシュの一貫性を優先します。

4. アプリケーションの関与をチェックするためにv4l2-ctlキャプチャを使用します。 ケース2:破損した圧縮プレビュー。 圧縮フレームサイズが異なるため、ドライバーは実際の受信サイズを検証できません。 分析のステップ:

1. 画像を観察しながら、圧縮されたプレビュートラフィックを継続的にキャプチャします。 破損が発生した場合は、キャプチャを速やかに停止し、データを保存し、フレームデコードのPythonスクリプトを使用して画像を抽出します。

2. アナライザがCRCエラーや不完全なパケットなどの明らかな伝送エラーが表示された場合、USB信号の品質を優先します。

3. アナライザデータから解読した画像も破損している場合、物理バスデータは既に異常です。 関連するトランザクションを探します。 ホストが複数の連続マイクロフレームにパケットを送らない場合、ホスト制御装置が整列処理される遅延が生じる場合があります。 ホスト転送動作が正常の場合、デバイスソースデータが不断になる場合があります。デバイスを調べます。

4. アナライザでデコレーションされた画像が正しい場合は、ホストUSB-Controller DMAキャッシュコヒーレント、USB/CPUバス優先(QOS)、UVCアプリケーション処理などの要因を調べます。

5. アプリケーションの関与をテストするためにv4l2-ctlキャプチャを使用します。 救済:

1. 信号品質の問題:USB HSの目図を測定し、レポート[4]に従ってハードウェアとドライバPHYパラメータを最適化します。

2. 遅延コントローラーの誤差処理:中断機能、CPU IDLE、固定CPU周波数および固定DDR周波数セクションを使用してUSBの中断応答、バスレイテンシおよびCPU性能を改善します。

3. USB/CPUバス優先度(QOS)を増加させます。

### 5.4 複数のUVCストリームを備えた不十分な帯域幅 {#54-insufficient-bandwidth-with-multiple-uvc-streams}

十分な帯域幅は通常、USB2.0 UVCカメラがホストポートをハブを介して共有したときに発生します。プレビューが失敗し、カーネルレポート:

1. USB3.0 ホストエラーログ

```text
usb 5-1.4: Not enough bandwidth for new device state.
usb 5-1.4: Not enough bandwidth for altsetting 11
VIDIOC_STREAMON: failed: No space left on device
```

2. USB2.0 ホストエラーログ

```text
uvcvideo: Failed to submit URB 0 (-28).
VIDIOC_STREAMON: failed: No space left on device
```

事例:RK3588 USB2.0ホストは、下流港にロジクールHD C93とUVCカメラ(046d:0823)でハブを介して展開されます。 再生産:

```text
# step1. 查看 UVC video 节点信息
console:/ # v4l2-ctl --list-devices
罗技⾼清⽹络摄像机 C93 (usb-fc880000.usb-1.1):
        /dev/video21
        /dev/video22

UVC Camera (046d:0823) (usb-fc880000.usb-1.4):
        /dev/video23
        /dev/video24

# step2. 两路 UVC 同时以分辨率 1920*1080 图像格式 MJPG ⽅式取流
console:/ # v4l2-ctl --device /dev/video21 --set-fmt-video=width=1920,height=1080,pixelformat=MJPG --stream-mmap &
console:/ # v4l2-ctl --device /dev/video23 --set-fmt-video=width=1920,height=1080,pixelformat=MJPG --stream-mmap &
# step3. video21 取流成功，但 video23 取流失败，串⼝提⽰log
console:/ # uvcvideo: Failed to submit URB 0 (-28).
console:/ # VIDIOC_STREAMON: failed: No space left on device
```

分析:

```text
# 查看 UVC 设备的端点信息
console:/ # cat /sys/kernel/debug/usb/devices
# 对应 罗技⾼清⽹络摄像机 C93 设备
T:  Bus=02 Lev=02 Prnt=02 Port=00 Cnt=01 Dev#=  3 Spd=480  MxCh= 0
D:  Ver= 2.00 Cls=ef(misc ) Sub=02 Prot=01 MxPS=64 #Cfgs=  1
P:  Vendor=046d ProdID=0891 Rev= 0.19
S:  Product=罗技⾼清⽹络摄像机 C930c
S:  SerialNumber=83FBB5EE
......
I:* If#= 1 Alt= 0 #EPs= 0 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
I:  If#= 1 Alt= 1 #EPs= 1 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
E:  Ad=81(I) Atr=05(Isoc) MxPS= 192 Ivl=125us
I:  If#= 1 Alt= 2 #EPs= 1 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
......
I:  If#= 1 Alt=10 #EPs= 1 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
E:  Ad=81(I) Atr=05(Isoc) MxPS=2688 Ivl=125us
I:  If#= 1 Alt=11 #EPs= 1 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
E:  Ad=81(I) Atr=05(Isoc) MxPS=3072 Ivl=125us

# 对应 UVC Camera (046d:0823) 设备
T:  Bus=02 Lev=02 Prnt=02 Port=03 Cnt=02 Dev#=  4 Spd=480  MxCh= 0
D:  Ver= 2.00 Cls=ef(misc ) Sub=02 Prot=01 MxPS=64 #Cfgs=  1
P:  Vendor=046d ProdID=0823 Rev= 0.10
S:  SerialNumber=7F65EA20
......
I:* If#= 3 Alt= 0 #EPs= 0 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
I:  If#= 3 Alt= 1 #EPs= 1 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
E:  Ad=81(I) Atr=05(Isoc) MxPS= 192 Ivl=125us
......
E:  Ad=81(I) Atr=05(Isoc) MxPS=1984 Ivl=125us
I:  If#= 3 Alt=10 #EPs= 1 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
E:  Ad=81(I) Atr=05(Isoc) MxPS=3060 Ivl=125us
I:  If#= 3 Alt=11 #EPs= 1 Cls=0e(video) Sub=02 Prot=00 Driver=uvcvideo
E:  Ad=81(I) Atr=05(Isoc) MxPS=3060 Ivl=125us
```

エンドポイント情報は、ロジクールカメラがダイナミックな帯域幅をサポートする両方の情報を表示します。 最小Maxpacketサイズは192バイトです。最大サイズは3072と3060バイトです。 ここに最大パケットサイズは、USBマイクロフレームで最大カメラペイロードです。 ダイナミックな帯域幅は、解像度とフォーマットに応じて変更されます。 ドライバーデバッグセクションで説明されているようにUVCトレースを有効にして、プレビュー起動時に選択した帯域幅を決定します。

```text
# 查看 UVC 设备占⽤的 USB 总线带宽信息
console:/ # echo 0xffff > /sys/module/uvcvideo/parameters/trace
console:/ # echo 8 > /proc/sys/kernel/printk
console:/ # v4l2-ctl --device /dev/video21 --set-fmt-video=width=1920,height=1080,pixelformat=MJPG --stream-mmap

# 罗技⾼清⽹络摄像机 C93 设备的 trace 关键信息如下：
uvcvideo: Selecting alternate setting 11 (3072 B/frame bandwidth).

# 同样的操作⽅法，UVC Camera (046d:0823) 设备的 trace 关键信息如下：
uvcvideo: Selecting alternate setting 11 (3060 B/frame bandwidth).
```

追跡はカメラ046d:0823のためのロジクールHD C93および3060 B/frameのための1920*1080 MJPGが3072 B/frameを要求する示します。 ここにフレームは、125マイクロ秒のUSBマイクロフレームを意味します。 USB2.0 [5]、セクション 5.6.4 点火移動バスアクセスコンストレーナーは、マイクロフレームの80%で定期的な転送に割り当てる高速エンドポイントを許可します。 そのため、制限は125 us * 80% = 100usです。残りは非周期的装置のために予約されます。 セクション5.11.3バス取引タイムズの状態を計算する:

```text
High-speed (Input)
Isochronous Transfer (No Handshake)
= (38 * 8 * 2.083) + (2.083 * Floor(3.167 + BitStuffTime(Data_bc))) +
Host_Delay
```

Linux USB ドライバーは、USB 2.0 の要件を厳密に追っています。 その実装は:

```text
include/linux/usb/hcd.h
/*
 * Ceiling [nano/micro]seconds (typical) for that many bytes at high speed
 * ISO is a bit less, no ACK ... from USB 2.0 spec, 5.11.3 (and needed
 * to preallocate bandwidth)
 */
#define USB2_HOST_DELAY 5       /* nsec, guess */
#define HS_NSECS(bytes) (((55 * 8 * 2083) \
        + (2083UL * (3 + BitTime(bytes))))/1000 \
        + USB2_HOST_DELAY)
#define HS_NSECS_ISO(bytes) (((38 * 8 * 2083) \
        + (2083UL * (3 + BitTime(bytes))))/1000 \
        + USB2_HOST_DELAY)
#define HS_USECS(bytes)         NS_TO_US(HS_NSECS(bytes))
#define HS_USECS_ISO(bytes)     NS_TO_US(HS_NSECS_ISO(bytes))

drivers/usb/core/hcd.c
long usb_calc_bus_time (int speed, int is_input, int isoc, int bytecount)
{
        unsigned long   tmp;
        ......
        case USB_SPEED_HIGH:    /* ISOC or INTR */
                /* FIXME adjust for input vs output */
                if (isoc)
                        tmp = HS_NSECS_ISO (bytecount);
                else
                        tmp = HS_NSECS (bytecount);
        ......
}
```

その計算を使用して、異なるISOC Maxパケットサイズは、これらのバス時間を必要とします。

| 最大パケットサイズ(バイト/uframe) | バス時間(例) |
| --- | --- |
| 256 | 5 |
| 640 | 13 |
| 1024 | 20 |
| 1920 | 37 |
| 3072 | 60 |

帯域幅が3072バイト/uframeなど、高帯域幅でストリーミングするUVCデバイスは、100usの最大USB2.0を超えるため、帯域幅から実行できます。 方法1:UVC帯域幅配分ポリシーを最適化します。 [優先]. 目的:特定のデバイスの最大の帯域幅要求を削減します。 影響: 圧縮されていない YUV フレーム率は減少するかもしれません。 Linux-5.10 の例:

```text
diff --git a/drivers/media/usb/uvc/uvc_video.c b/drivers/media/usb/uvc/uvc_video.c
index f6373d678d25..ee798b778255 100644
--- a/drivers/media/usb/uvc/uvc_video.c
+++ b/drivers/media/usb/uvc/uvc_video.c
@@ -1845,6 +1845,7 @@ static int uvc_video_start_transfer(struct uvc_streaming *stream,
        struct usb_interface *intf = stream->intf;
        struct usb_host_endpoint *ep;
        struct uvc_urb *uvc_urb;
+       struct usb_device *udev = interface_to_usbdev(intf);
        unsigned int i;
        int ret;

@@ -1866,6 +1867,13 @@ static int uvc_video_start_transfer(struct uvc_streaming *stream,
                /* Isochronous endpoint, select the alternate setting. */
                bandwidth = stream->ctrl.dwMaxPayloadTransferSize;

+               if ((le16_to_cpu(udev->descriptor.idVendor) == 0x2bdf) &&
+                   (le16_to_cpu(udev->descriptor.idProduct) == 0x0293) &&
+                   (bandwidth > 1600)){
+                       printk("UVC_DBG: limit bandwidth from %u to 1600B\n", bandwidth);
+                       bandwidth = 1600;
+               }
+
                if (bandwidth == 0) {
                        uvc_trace(UVC_TRACE_VIDEO, "Device requested null "
                                "bandwidth, defaulting to lowest.\n");
```

方法2:利用可能な周期帯域幅を増加させるために、USB定期的な転送予約を95%以上引き上げます。 影響: USB の貯蔵のような同じバスの非周期装置、もはや仕事無し普通。 制限:USB3.0ホストxHCIに該当しない。 USB2.0 ホスト EHCI ドライバーの例:

```text
diff --git a/drivers/usb/host/ehci-hcd.c b/drivers/usb/host/ehci-hcd.c
index 8aff19ff8e8f..bed879a4ab5b 100644
--- a/drivers/usb/host/ehci-hcd.c
+++ b/drivers/usb/host/ehci-hcd.c
@@ -475,7 +475,7 @@ static int ehci_init(struct usb_hcd *hcd)
         * by default set standard 80% (== 100 usec/uframe) max periodic
         * bandwidth as required by USB 2.0
         */
-       ehci->uframe_periodic_max = 100;
+       ehci->uframe_periodic_max = 125;

        /*
         * hw default: 1K periodic list heads, one per frame.
```

USB2.0 ホスト DWC2 の例:

```text
diff --git a/drivers/usb/dwc2/hcd_queue.c b/drivers/usb/dwc2/hcd_queue.c
index b2e0721a3eb8..e8b394bd9aae 100644
--- a/drivers/usb/dwc2/hcd_queue.c
+++ b/drivers/usb/dwc2/hcd_queue.c
@@ -119,7 +119,7 @@ static int dwc2_check_periodic_bandwidth(struct
dwc2_hsotg *hsotg,
                 * High speed mode
                 * Max periodic usecs is 80% x 125 usec = 100 usec
                 */
-               max_claimed_usecs = 100 - qh->host_us;
+               max_claimed_usecs = 125 - qh->host_us;
        } else {
                /*
                 * Full speed mode
```

### 5.5 プレビューレイテンシ {#55-preview-latency}

UVCイメージパスは長き、各モジュールのレイテンシは全プレビュー遅延に影響します。 まず、起動ストリーム全体をキャプチャして、デバイスまたはホストのボトルネックを見つけます。 ホストのために、個々のモジュールのレイテンシを破壊します。 ケーススタディ:ホストバッファリングは、MJPEG 1080Pで構造化されたライトモジュールを遅延させます。 APK libuvc はカーネルのイメージを受信し、独自のフレームキューに memcopy を使用し、カーネルの 10 URB に非同期で画像をサイクリティカルに受信します。 Slow Host 1080Pソフトウェアのデコードと表示は、カーネルとlibuvcが最初に表示される前に6〜7フレームをキュートして受信したことを意味します。 バッファされたフレームは遅延を引き起こします。 治療:ホストソフトウェアの解読効率を改善し、蓄積されたイメージ緩衝を避けて下さい。

### 5.6 UVC EMIの問題 {#56-uvc-emi-problems}

EMIはUSBデバイスハードウェアには通常関連しており、UVCを破壊したり、プレビューを防ぎたり、凍結したりすることができます。 Linuxホストは、通常、報告します。 usb usb 1 ポート1: ハブ(EMI?)で無効に、再エナブル... EHCIなどのホストコントローラでポートを繰り返しチェックすることで検出が動作します。 接続レジスタがデバイスをレポートしている間、突然ポートが無効になった場合、ドライバはEMIを疑ってログを記録します。 このメッセージは、EMIが故障を引き起こしたという証拠ではなく、重要な診断リードです。 救済:

1. USB の目図をオシロスコープで測定し、ハードウェアおよび USB ドライバー エンジニアにレポートを提供します。 回路を調整するために使用し、PHYは、信号の品質とEMIの動作を改善するために登録します。

2. DP/DMの単一味方されたおよび差動信号を測定して下さい。 過度の騒音は品質を低下させ、EMIを誘発する可能性があります。 3つのハードウェアオプション: (1) 共通モードチョークを DP/DM で追加します。 (2) は、デバイスとホスト間で共有グラウンドを改善します。 (3) より大きい DP/DM の接触区域と USB ホストの受容器を使用します。

## 6. .. リファレンス {#6-references}

1. カーネル/ドキュメント/トレース/フレース.rst

2. USBビデオクラスv1.1

3. Rockchip_Developer_Guide_USB_CN

4. Rockchip_Introduction_USB_SQ_Tool_CN

5. USB 2.0の指定

{% endraw %}
