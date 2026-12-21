---
title: RockchipLinuxソフトウェアとシステムテストガイド
description: RockchipLinuxソフトウェアとシステムテストガイド — V2.0.2
excerpt: RockchipLinuxソフトウェアとシステムテストガイド
translation_key: 200-rockchip-linux-software-test
slug: 200-rockchip-linux-software-test
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: system
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- 試験結果
- ビルドルート
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinuxソフトウェアとシステムテストガイド

中国語と英語のRK-SM-YF-352 V2.0.2(2024-05-16)に基づいて、中国は技術的なベースラインとして。 全部の5つの章、コマンド、テストパラメータ、スクリーンショットを保持します。 これはArmSoMプラットフォームのリファレンスです。実際のボード、SoC、SDK/BSP、周辺機器を確認します。 デバイステストは実行されません。 警告: ソースのddは、上書きパーティションを書き込みます, SDの作成/アップグレードには、フラッシュ消去を含みます, そして、回復メニューは、すべて拭きます. データをバックアップし、ターゲットを検証します。これらの例は、貴重なデータを含むデバイスで実行しません。キルオールバッシュは、関連のないバッシュプロセスも終了します。

## 1. . 関数 テスト {#1-functions-test}

### 1.1 ビルドルート {#11-buildroot}

#### 1.1.1 ビデオ {#111-video}

ビデオ:

```text
rkisp_demo --device=/dev/video1 --output=/tmp/isp.yuv --iqfile=/etc/iqfiles/OV5695.xml
```

再生ビデオ: /tmp/cif.yuv ディレクトリ内のファイルを PC に引きます。 adb プル /tmp/cif.yuv /tmp/cif.yuv 、 YUV ツールを介して再生します。

#### 1.1.2 記録 {#112-recording}

iscord -c チャネル -r のサンプリング周波数 -f のサンプリングビット -d 録画期間/記録ストレージパス/ファイル名. チャネルch_tbl="2 4 6 8"は間隔をあけます:fs_tbl="8000 11025 16000 22050 32000 44100 48000 64000 88200 96000 176400 192000」 見本抽出ビット:bits_tbl="S16_LE="S24_LE S32_LE" パッケージのフォーマット「wmv、wav、mp3、mp3、 など。例えば、録画の10秒後にタイムリミットされた録音が終了し、自動的に保存します。

```text
arecord -c 2 -r 44100 -f S16_LE –d 10 /tmp/record.wav
```

無制限の時間録画 -ctrl + c: 保存する終了:

```text
arecord -c 2 -r 44100 -f S16_LE /tmp/record.wav
```

録音ファイルを再生:

```text
aplay /tmp/record.wav
```

#### 1.1.3 Wi-Fi接続 {#113-wi-fi-connecting}

方法1: wifi_start.shスクリプト sdkがwifi_start.shスクリプトを統合すると、スクリプト直後にssidとパスワードを追加できます。

```text
wifi_start.sh WiFi-AP password
```

方法2:設定ファイルを変更する

```text
$ vi /data/cfg/wpa_supplicant.conf
ctrl_interface=/var/run/wpa_supplicant #It is not recommended to modify by default!
ap_scan=1
update_config=1 #This configuration enables the hotspots configured by the wpa_cli command to be saved in the
conf file (wpa_cli save_config)
#Encrypted wi-fi
network={
    ssid="WiFi-AP"   # Wi-Fi name
    psk="password"   # Wi-Fi password
    key_mgmt=WPA-PSK # Authentication method
}
#Unencrypted Wi-Fi:
network={
    ssid="WiFi-AP"  # Wi-Fi name
    key_mgmt=NONE   # Authentication method
}

#Let the wpa_supplicant process re-read the above configuration:
wpa_cli -i wlan0 -p /var/run/wpa_supplicant reconfigure
#Initiate connection:
wpa_cli -i wlan0 -p /var/run/wpa_supplicant reconnect
```

方法3:wpa_cli用具

```text
#EncryptedWi-Fi:
wpa_cli -i wlan0 -p /var/run/wpa_supplicant remove_network 0
wpa_cli -i wlan0 -p /var/run/wpa_supplicant ap_scan 1
wpa_cli -i wlan0 -p /var/run/wpa_supplicant add_network
wpa_cli -i wlan0 -p /var/run/wpa_supplicant set_network 0 ssid "WiFi-AP"
wpa_cli -i wlan0 -p /var/run/wpa_supplicant set_network 0 key_mgmt WPA-PSK
wpa_cli -i wlan0 -p /var/run/wpa_supplicant set_network 0 psk '"password"'
wpa_cli -i wlan0 -p /var/run/wpa_supplicant select_network 0
wpa_cli -i wlan0 -p /var/run/wpa_supplicant save_config #Save the above configuration to the conf file
#Unencrypted Wi-Fi:
wpa_cli -i wlan0 -p /var/run/wpa_supplicant remove_network 0
wpa_cli -i wlan0 -p /var/run/wpa_supplicant ap_scan 1
wpa_cli -i wlan0 -p /var/run/wpa_supplicant add_network
wpa_cli -i wlan0 -p /var/run/wpa_supplicant set_network 0 ssid "WiFi-AP"
wpa_cli -i wlan0 -p /var/run/wpa_supplicant set_network 0 key_mgmt NONE
wpa_cli -i wlan0 -p /var/run/wpa_supplicant select_network 0
wpa_cli -i wlan0 -p /var/run/wpa_supplicant save_config
```

接続状況をチェック:

```text
wpa_cli -i wlan0 -p /var/run/wpa_supplicant status
```

詳細はRockchip_Developer_Guide_Linux_WIFI_BT_CN.pdfをご覧ください

#### 1.1.4 ミュージックプレーヤー {#114-music-player}

```text
aplay /media/usb0/musicdemo.wmv
```

#### 1.1.5 システム時間 {#115-system-time}

```text
date                               #check system time
date --set='2018-12-24 15:17:42'   #Set system time
hwclock --show                     #check hardware time
hwclock --systohc                  #synchronous display of hardware time and system time
```

#### 1.1.6 RTC時計 {#116-rtc-clock}

時刻が現在の状態または再起動後に変更されたかどうかを確認します。

```text
cat /sys/class/rtc/rtc0/time
```

#### 1.1.7 ビデオ プレイバック {#117-video-playback}

単一のウィンドウでビデオ再生:

```text
gst-play-1.0 /oem/SampleVideo_1280x720_5mb.mp4
```

マルチウィンドウでビデオ再生:

```text
sh /rockchip-test/video/test_gst_multivideo.sh
```

#### 1.1.8 SDカードのアップグレードとブート {#118-sd-card-upgrade-and-boot}

PCにSDカードをインサートし、PC上でSD_Firmware_Tool.exeを実行し、ファームウェアのアップグレード/SDブートを選択し、ファームウェア- update.imgを選択し、作成を開始します。 SDKがマスクを入力し、フラッシュを消去した後、電源オフします。 準備したSDカードを入力し、SDKに電源を入れ、ファームウェアを自動的に焼く。

![RockchipLinuxソフトウェアとシステムテストガイド — en 6](/docs/rockchip-linux-software-test/assets/en-p006-figure-01.webp)

#### 1.1.9 ファイルを検索する {#119-search-the-file}

```text
find ./ -name ***
```

#### 1.1.10 メモリーズチェック {#1110-check-memories}

```text
cat /proc/meminfo or free –h
```

#### 1.1.11 ディスク使用量(ソース見出し: メモリ使用量をチェック) {#1111-check-disk-usage-source-heading-check-memory-usage}

```text
df -h
```

### 1.2 Debianの {#12-debian}

#### 1.2.1 ターミナル位置 {#121-terminal-position}

ターミナル位置:開始-&gt;システム ツール-&gt; LXTerminal

#### 1.2.2 Wi-Fi接続 {#122-wi-fi-connection}

シリアルポートに次のコマンドを入力します。

```text
nmcli r wifi on  #steps 1：turn on Wi-Fi
nmcli dev wifi   #steps 2：scan nearby AP
#steps 3：connect AP
nmcli dev wifi connect "DIR-803" password "839919060" ifname wlan0
nmcli r wifi off #steps 4：turn off Wi-Fi
```

#### 1.2.3 別の表示が付いている二重スクリーン {#123-dual-screen-with-different-display}

xrandr を使用して、多くのディスプレイデバイスがインストールされているかを確認します。 例えば、次の2つのデバイス、HDMI-1、DP-1を検知できます。

```text
root@linaro-alip:/# xrandr
Screen 0: minimum 320 x 200, current 1920 x 1920, maximum 16384 x 16384
HDMI-1 connected primary 1920x1080+0+0 (normal left inverted right x axis y axis) 0mm x 0mm
   1920x1080     60.00 +  60.00*   50.00    30.00    24.00
   1920x1080i    60.00    50.00    50.00
   1280x1024     60.02
   1280x720      60.00    50.00    50.00
   720x576       50.00    50.00
   720x576i      50.00
   720x480       59.94    59.94
   720x480i      59.94
HDMI-2 disconnected (normal left inverted right x axis y axis)
```

```text
DSI-1 connected 1080x1920+0+0 (normal left inverted right x axis y axis) 0mm x 0mm
   1080x1920     59.90*+
DP-1 disconnected (normal left inverted right x axis y axis)
DP-2 disconnected (normal left inverted right x axis y axis)
```

xrandr は 2 つの画面間の関係を設定するために使用されます。

```text
su linaro-c "DISPLAY=:0 xrandr--output HDMI-1--above DSI-1"
```

--aboveは右、左、下、同じように、好まれる、等と取り替えることができます。 詳しくはRockchip_Developer_Guide_Linux_Graphics_CN.pdfをご覧ください

#### 1.2.4 別の可聴周波の二重スクリーン {#124-dual-screen-with-different-audio}

方法1:左下隅にあるSound&amp;Video----&gt;PulseAudioの音量コントロールを開きます。

![RockchipLinuxソフトウェアとシステムテストガイド — en 7](/assets/localized/figures/en/d8716d33a4874489035d.webp)

方法2:サウンドカードを確認し、再生するためにサウンドカードを選択します。

```text
root@linaro-alip:/# aplay -l
**** List of PLAYBACK Hardware Devices ****
card 0: rockchipdp0 [rockchip,dp0], device 0: rockchip,dp0 spdif-hifi-0 [rockchip,dp0 spdif-hifi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 1: rockchipes8388 [rockchip-es8388], device 0: dailink-multicodecs ES8323.7-0011-0 [dailink-multicodecs
ES8323.7-0011-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 2: rockchiphdmi0 [rockchip-hdmi0], device 0: rockchip-hdmi0 i2s-hifi-0 [rockchip-hdmi0 i2s-hifi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0

dp0: aplay-Dplughw:0,0/dev/urandom
es8388: aplay-Dplughw:1,0/dev/urandom
hdmi0: aplay-Dplughw:2,0/dev/urandom
```

方法3:曲を開き、メイン画面から二次画面にドラッグし、メイン画面の同じ方法で再生するサウンドカードを選択して、異なるオーディオ機能でデュアルスクリーンを完了します。 詳しくはRockchip_Developer_Guide_Linux_Graphics_CN.pdfをご覧ください

#### 1.2.5 ディスプレイの回転 {#125-display-rotation}

回転 ノーマル/左/右:

```text
vi /etc/X11/xorg.conf.d/20-modesetting.conf
```

ノーマルを左/右/に変更し、再起動後に効果が出る。

## 2. . 性能試験 {#2-performance-test}

### 2.1 ディスクはテストを読み、書きします {#21-disk-read-and-write-test}

fdisk -l でデバイスノードを最初にチェックします。 ソースは、eMMCの性能テストの書き込み可能なユーザーデータとして、最後のパーティション、mmcblk0p8(14.6G)を使用します。 これにより、すべてのボードの最後のパーティションが書き込み可能であることは確立されません。次の書き込みテストはデータを上書きします。

```text
root@linaro-alip:~# fdisk -l
Disk /dev/mmcblk0: 29.1 GiB, 31268536320 bytes, 61071360 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 1124E418-9008-41F8-9E3D-8D872216C8A1
Device           Start      End  Sectors  Size Type
/dev/mmcblk0p1    16384    24575     8192    4M unknown
/dev/mmcblk0p2    24576    32767     8192    4M unknown
/dev/mmcblk0p3    32768   163839   131072   64M unknown
/dev/mmcblk0p4   163840   425983   262144  128M unknown
/dev/mmcblk0p5   425984   491519    65536   32M unknown
/dev/mmcblk0p6   491520 29851647 29360128   14G unknown
/dev/mmcblk0p7 29851648 30113791   262144  128M unknown
/dev/mmcblk0p8 30507008 61071295 30564288 14.6G unknown
```

#### 2.1.1 eMMC 読書および記述 {#211-emmc-read-and-write}

書きます:

```text
dd if=/dev/zero of=/dev/mmcblk0p8 bs=1M count=2000 oflag=direct,nonblock
```

読む:

```text
dd if=/dev/mmcblk0p8 of=/dev/null bs=1M count=2000 iflag=direct,nonblock
```

#### 2.1.2 Uディスク 読み書き {#212-u-disk-read-and-write}

書きます:

```text
dd if=/dev/zero of=/dev/sda1 bs=1M count=2000 oflag=direct,nonblock
```

読む:

```text
dd if=/dev/sda1 of=/dev/null bs=1M count=2000 iflag=direct,nonblock
```

### 2.2 設定性能モード {#22-set-performance-mode}

```text
echo performance | tee $(find /sys/ -name *governor)
```

### 2.3 CPU DDRの頻度を点検して下さい {#23-check-cpu-ddr-frequency}

```text
cat /sys/kernel/debug/clk/clk_summary |grep -E "cpu|arm|ddr"
```

### 2.4 glmark2 パフォーマンススコア {#24-glmark2-performance-score}

ビルドルート glmark2 表示画面のパフォーマンススコア:

```text
sh /rockchip-test/gpu/test_fullscreen_glmark2.sh
```

スクリーンのパフォーマンス スコアを表示しないで下さい:

```text
sh /rockchip-test/gpu/test_offscreen_glmark2.sh
```

## 3. . ハードウェア安定性試験 {#3-hardware-stability-test}

### 3.1 IO-DOMAINS(オドマイン) {#31-io-domains}

ハードウェア供給電圧は、ソフトウェア構成に合わせて、GPIO のすべての電源ドメインが必要です。 量産前のプロジェクトの電圧設定の正しい状態を再検討してください。特に、Wi-Fi、FLASH、およびイーサネットIO電源の設定。 それ以外の場合、次の問題が発生します。ソフトウェア構成が1.8Vであるが、ハードウェア電源は3.3Vであり、過電圧状態で動作する低抵抗電圧回路を引き起こし、チップセットは長時間の作業後に破損します。 ソフトウェア構成が3.3Vの場合、ハードウェア電源は1.8Vで、回路は異常に動作します。設定チェック方法は、対応するチッププラットフォームのドキュメントを参照してください。 例えば、RK3568 では、Rockchip_RK356X_Introduction_IO_Power_Domains_Configuration_CN.pdf の参照先をどうぞ。

### 3.2 電源 {#32-power-supply}

プロジェクトのハードウェアの電源設計は、当社の参考デザインを使用することをお勧めします。 特に、当社のマッチングされたPMIC電源ソリューションではなく、離散電源ソリューションやコンポーネント選択の電源ソリューションや差異の変化がある場合、必要なテスト(コールドスタート時に電力供給シーケンスをテストし、再起動、電圧、および高負荷条件下でripple)チップブートに関連するすべてのコア電源で行われる必要があります。 VDD_LOGIC, VDD_ARM, VCC_PMU, VCC_DDR 供給等

### 3.3 信号 {#33-signal}

プロジェクトのハードウェア回路図が完了したら、当社のエンジニアがレビューするRedmineシステムを通じてそれらを提出することをお勧めします。特にDDRセクションは、厳密に私たちのテンプレートを設計のためにフォローする必要があります。 同時に、DDR、EMMC、およびFLASHチップの選定は、Redmineを通じて入手できるAVLから行ってください。

### 3.4 高低温度テスト {#34-high-and-low-temperature-test}

室温での安定性試験に加えて、顧客はCPUのストレス、DDRの圧力、再起動の圧力、および高温環境で製品が高低の温度で動作する温度環境で、製品の安定性を高く、低温で動作する環境を確保することを推奨しています。

## 4. . ソフトウェア安定性試験 {#4-software-stability-test}

本セクションでは、主にRockchipテストスイートとRockchipテストスイートの使い方を基本に紹介し、製品のソフトウェア安定性試験を完了させます。

### 4.1 基本的なツール {#41-basic-tools}

#### 4.1.1 ストレステスト {#411-stressapptest}

##### 4.1.1.1 概要 {#4111-overview}

ストレステストは、直接ディスクにコピーして読み書きするスレッドを作成します。 より効果的なテストを実施する限り、システムのメモリ負荷を最大限に高めることを目指しています。 また、プロセッサーとI/Oからメモリへデータをランダム化し、シミュレーションされた現実環境を生成し、現在のハードウェアデバイスの安定性をテストすることを目指しています。 しばらくの間Googleで使用されており、apache 2.0ライセンスの下で利用可能です。 ストレステストは、次の目的のために使用できます: ストレステスト: 説明する ここに. ハードウェアの資格とデバッグ。 メモリインターフェイステスト:この背後にある理論を参照してください。 ディスクテスト。

##### 4.1.1.2 利用方法 {#4112-usage}

実行するには、典型的なコマンドは次のようになります。

```text
stressapptest -s 20 -M 256 -m 8 -W    # Test 256MB, running 8 "warm copy" threads. Exit after 20 seconds.
stressapptest --help                  # list the available arguments.
```

一般的な引数

| 選択オプション | 意味/デフォルト |
|---|---|
| `-M mbytes` | 測定するRAMメガバイト; 利用可能なメモリを自動的に検出 |
| `-s seconds` | 実行する秒数; 20 |
| `-m threads` | メモリコピースレッド; CPU カウントを自動的に検出 |
| `-W` | CPU 集中コピーのコピーが増える; false |
| `-n ipaddr` | ipaddr に接続するネットワークスレッド。 どれも |
| `--listen` | ネットワークスレッドを listen して応答する。 0 |
| `-f filename` | 一時的なファイル名を使用してディスクスレッド。 どれも |
| `-F` | トランザクションを全てチェックしないで下さい。libc memcpy を使用します。false |
| `-l logfile` | ログ出力ファイル; どれも |
| `-v level` | 汎用性 0～20; デフォルト 8 |

#### 4.1.2 メステスタ {#412-memtester}

##### 4.1.2.1 概要 {#4121-overview}

障害物に対するメモリサブシステムをテストするためのユーザースペースユーティリティ。 ポータブルで、任意の32ビットまたは64ビットUnixのようなシステム上でコンパイルして動作する必要があります。 (はい、奇妙な、独自のUnices、さらにはMac OS X) 組み込みシステム開発者にとって、memtesterは、memtesterバージョン4.1.0の特定の物理的アドレスから始まるメモリをテストするために伝えることができます。

##### 4.1.2.2 利用方法 {#4122-usage}

```text
memtester [-p physaddrbase [-d device]] <mem>[B|K|M|G] [loops]
```

ループ内の詳細なテスト項目:

```text
Stuck Address
Random Value
Compare XOR
Compare SUB
Compare MUL
Compare DIV
Compare OR
Compare AND
Sequential Increment
Solid Bits
Block Sequential
Checkerboard
Bit Spread
Bit Flip
Walking Ones
Walking Zeroes
8-bit Writes
16-bit Writes
```

### 4.2 Rockchipテスト {#42-rockchip-test}

Rockchipテストストレステスト用のログ出力パスは/userdata/rockchip-testなので、テスト前にディレクトリが読み書き権限を持っていることを確認してください。 完全なシリアルポートログは、より良い分析と問題の場所に役立ちます。 そのため、テスト中に、シリアルポートと接続する必要があります。シリアルポートホストマシンは、すべてのログを保存できる機能を持っている必要があります。

#### 4.2.1 構成の有効化 {#421-configuration-enablement}

buildroot では、Rockchip-test パッケージを有効にするには、次の設定を有効にする必要があります。

```text
#  - stress test on cpu and memory
BR2_PACKAGE_STRESSAPPTEST=y
#  - memtest used to testing the memory subsystem for faults
BR2_PACKAGE_MEMTESTER=y
#  - audio, reboot, bluetooth, ddr, dvfs, flash, suspend/resume, wifi
BR2_PACKAGE_ROCKCHIP_TEST=y
```

#### 4.2.2 テスト リスト {#422-test-list}

現在サポートしているストレステストリストは以下の通りです。

```text
# bash /rockchip-test/rockchip_test.sh
"******************************************************"
"***                                                ***"
"***          *****************************         ***"
"***          *     ROCKCHIP TEST TOOLS    *         ***"
"***          *  V2.0 updated on 20220928  *         ***"
"***          *****************************         ***"
"***                                                ***"
"*****************************************************"

"*****************************************************"
"ddr test:              1 (ddr stress test)"
"cpu test:              2 (cpu stress test)"
"gpu test:              3 (gpu stress test)"
"npu test:              4 (npu stress test)"
"suspend_resume test:   5 (suspend resume test)"
"reboot test:           6 (auto reboot test)"
"power lost test:       7 (power lost test)"
"flash stress test:     8 (flash stress test)"
"recovery test:         9 (recovery wipe all test)"
"audio test:           10 (audio test)"
"camera test:          11 (camera test)"
"video test:           12 (video test)"
"bluetooth test:       13 (bluetooth on off test)"
"wifi test:            14 (wifi on off test)"
"chromium test:        15 (chromium with video test)"
"*****************************************************"
```

#### 4.2.3 試験スケール {#423-testing-scale}

各テストプロジェクトは、10単位* 24時間以上、プロジェクトの必要な安定性の程度に応じて調整して配置されていることを推奨します。

#### 4.2.4 試験方法 {#424-testing-methods}

以下は、memtester を使用して DDR ストレステストの各ユニットのテスト方法の例です。 ユニットテストは、rockchip_testスクリプトから実行するか、対応するスクリプトを直接実行することで実行できます。

##### 4.2.4.1 Rockchipテスト {#4241-rockchip-test}

```text
bash rockchip-test/rockchip_test.sh
```

入力応力テストリストでDDRテストに対応する番号1を入力してください

```text
"*****************************************************"
"***                                               ***"
"***            DDR TEST                           ***"
"***                                               ***"
"*****************************************************"
"*****************************************************"
"memtester:                                      1"
"stressapptest:                                  2"
"stressapptest + memtester:                      3"
"ddr auto scaling:                               4"
"stressapptest + memtester + ddr auto scaling:   5"
"*****************************************************"
```

それからテスト項目memtesterに一致する番号1をテストを始めるために入れて下さい。

##### 4.2.4.2 直接実行 {#4242-execute-directly}

```text
bash /rockchip-test/ddr/memtester_test.sh
```

#### 4.2.5 テストの細部 {#425-test-details}

##### 4.2.5.1 DDRテスト {#4251-ddr-testing}

DDR ストレステストでは、以下の 5 つのテストシナリオをサポートしています。

```text
"memtester:                                      1"
"stressapptest:                                  2"
"stressapptest + memtester:                      3"
"DDR auto scaling:                               4"
"stressapptest + memtester + DDR auto scaling:   5"
```

製品を周波数のスケーリングをサポートしていない場合は、テストのためにsessapptest + memtesterスケーリングを使用するオプション3を選択できます。 製品を周波数スケーリングをサポートしている場合は、オプション5を選択できます。これは、テスト用のstressapptest + memtester + DDR自動周波数のバリエーションシナリオを使用することです。 CPU のストレステストは、エントリースクリプト ddr_test.sh と次の 3 つのスクリプトで構成されます。

```text
/rockchip-test/ddr/ddr_freq_scaling.sh
/rockchip-test/ddr/memtester_test.sh
/rockchip-test/ddr/stressapptest_test.sh
```

###### 4.2.5.1.1 DDR周波数スケーリング {#42511-ddr-frequency-scaling}

引数なし、DDR周波数スケーリングスクリプトは周波数を自動的に変更します。

```text
bash /rockchip-test/ddr/ddr_freq_scaling.sh
cnt: 0, ddr freq: success change to 528000000 Hz
..
cnt:100, ddr freq: success change to 324000000 Hz
```

スクリプトがサポートされている周波数内である周波数引数で実行されると、対応する頻度にスケールされます。

```text
bash /rockchip-test/ddr/ddr_freq_scaling.sh 528000000
ddr freq: success change to 528000000 Hz
```

スクリプトがサポートされている周波数内でない周波数引数で実行されている場合、利用可能な周波数と現在の周波数をプリントします。

```text
bash /rockchip-test/ddr/ddr_freq_scaling.sh 1
ddr freq: 1 is not in available frequencies: 324000000 528000000
ddr freq: now 528000000 Hz
```

試験を中止する

```text
killall bash
```

###### 4.2.5.1.2 stressapptest_test {#42512-stressapptest_test}

デフォルトでは、stressapptest は利用可能なメモリの半分を使用し、24 時間後に停止します。 テストを止めて下さい:

```text
killall stressapptest
```

###### 4.2.5.1.3 memtester_test {#42513-memtester_test}

デフォルトでは、memtester は利用可能なメモリの半分を使用します。 テストを止めて下さい:

```text
killall memtester
```

Note: エラーが発生した場合、Memtesterはテストを自動的に停止しません。プログラムの実行中のプロセスのログを監視する必要があります。

##### 4.2.5.2 CPUテスト {#4252-cpu-testing}

CPU の圧力テストは次の 3 つのテスト シナリオを支えます:

```text
"stressapptest test:                               1"
"cpu auto scaling:                                 2"
"stressapptest + cpu auto scaling:                 3"
```

製品の周波数の変動をサポートしていない場合は、テスト用のstressapptestシナリオを使用するオプション2を選択できます。 製品の頻度変動をサポートしている場合は、テスト用にCPU自動周波数スケーリングと組み合わせて、Stresapptestを使用するオプション3を選択できます。 CPU の圧力テストはエントリースクリプト cpu_test.sh と cpu_freq_scaling.sh から構成されます。

###### 4.2.5.2.1 CPU周波数スケーリング {#42521-cpu-frequency-scaling}

引数なしで、スクリプトは周波数を自動的に変更します。

```text
bash /rockchip-test/cpu/cpu_freq_scaling.sh
cnt: 0, cpu freq policy:0 success change to 816000 KHz
...
cnt: 100, cpu freq policy:0 success change to 1104000 KHz
```

サポートされている周波数内で実行される頻度引数でスクリプトが実行されている場合、対応する周波数にスケールします。

```text
bash /rockchip-test/cpu/cpu_freq_scaling.sh 1104000
cpu freq policy:0 success change to 1104000 KHz
```

サポートされている周波数内でない周波数引数でスクリプトを実行している場合、サポートされている周波数ポイントと現在の頻度をプリントします。

```text
bash /rockchip-test/cpu/cpu_freq_scaling.sh 1
cpu freq: 1 is not in available frequencies: 600000 816000 1008000 1104000 1416000
cpu freq: now 1104000 Hz
```

テストを止めて下さい:

```text
killall bash
```

##### 4.2.5.3 フラッシュテスト {#4253-flash-testing}

ソースコードは、5MB 内の 7 個のランダムなソースデータを $test_dir/src_test_data で生成し、$test_dir/des_test_data の 5 つのサブディレクトリにコピーし、md5 値を比較して、200 回ループします。

##### 4.2.5.4スタンバイ&amp;Wakeupテスト {#4254-standbywake-up-test}

自動スタンバイを有効にする&amp;wake-upは、正しく機能する必要がありますシステム内のRTC(リアルタイムクロック)の存在が必要です。 デフォルトでは、システムは、終了前のスタンバイ&amp;wake-upプロセス10,000回を実行し、各ウェイクアップ期間は3〜6秒間のランダムな数になります。

##### 4.2.5.5 再起動テスト {#4255-reboot-testing}

デフォルト動作は、起動後8秒を自動シャットダウンして10,000回再起動後にテストを停止することです。 事前のテスト停止

```text
echo off > /userdata/rockchip_test/reboot_cnt
```

システムが CONFIG_PSTORE_RAM が有効になっている場合、各起動後のシャットダウンプロセス中にクラッシュやその他の異常のログが確認され、見つかった場合はテストを自動的に停止します。

##### 4.2.5.6 GPUテスト {#4256-gpu-testing}

GPU ストレステストは、主に実行フォワードパラメーターで glmark- es2 を実行している test_stress_glmark2.sh スクリプトを利用し、 glmark-es2 を実装しています。 glmark-es2 は OpenGL ES 2.0 のベンチマークです。 OpenGL ES 2.0 と互換性のある OpenGL 2.0 API のサブセットのみを採用しています。

##### 4.2.5.7 カメラのテスト {#4257-camera-testing}

次の2つの方法のいずれかを使用してカメラの応力テストを実行できます。

1. camera_stresstest_rkisp_demo.sh ビルドルートに次の設定が有効になっていることを確認します。

```text
BR2_PACKAGE_CAMERA_ENGINE_RKAIQ_RKISP_DEMO=y
```

rkisp_demo では、メディア・カルトを通して ISP パイプラインの設定を必要としません。 USBカメラでは、ストレステストを行いません。 試験プロセスは、各100フレームのISP CIFインターフェイスからカメラデータをキャプチャするループを含みますが、ファイルサイズを検証しません。

2. camera_stresstest_v4l2.sh ビルドルートに次の設定が有効になっていることを確認します。

```text
BR2_PACKAGE_LIBV4L_UTILS=y
```

v4l2-ctl を使うと、メディア・ctl で ISP パイプラインの設定が必要になる場合があります。 USBカメラでストレステストを行う方法 試験プロセスは、それぞれ5フレームの640x480の解像度でループ内のUSB ISP CIFインターフェイスからカメラデータをキャプチャし、ファイルサイズを検証します。 実際のアプリケーションシナリオに基づいて上記の方法のいずれかを選択します。

##### 4.2.5.8 ビデオ テスト {#4258-video-testing}

ビデオストレステストは、/mnt/udisk/videos または /userdata/videos ディレクトリにあるビデオファイルを継続的に再生することを含みます。 試験の前に、上記のディレクトリのいずれかでビデオファイルをテストする。 /userdata/videosディレクトリは最初にチェックされます。 2つのディレクトリが存在しない場合、テストはメッセージと終了を促します。

##### 4.2.5.9 Wi-Fi BTテスト {#4259-wi-fi-bt-testing}

Wi-Fi BT テストはテストのオンおよびオフ自動を含む。

### 4.3 ユーザーシナリオテスト {#43-user-scenario-testing}

システム機能に対する前述のユニットテストに加えて、ストレステストを実行するために現実的なシナリオをシミュレートすることもできます。システム安定性試験に補足として役立つ。 例えば、辞書ペンの商品形態では、典型的なユーザーシナリオは次のようになります。

→ スキャンして認識→翻訳を再生→後、第二レベルのスタンバイ→ウェイクまでアイドルを残して、ランダムなWi-Fi / BTトグルで再び使用.

上記の基本スクリプトからこの現実的なシナリオを構成するためにコマンドを使うことができます。

電源オン→ループ(v4l2キャプチャ→再生再生再生再生→午後-サスペンド→RTCウェイク)、無作為のWi-Fi/BTで切り替えながら、awake.

## 5. .. やろう {#5-to-do}

### 5.1 一般的な問題解析方法の追加 {#51-adding-common-problem-analysis-methods}

### 5.2 NPU、回復、可聴周波、ブラウザ、電源遮断のテストの指示を加えます {#52-adding-npu-recovery-audio-browser-power-off-test-instructions}

## ソースの差、ソース欠陥、実行制限 {#source-differences-source-defects-and-execution-limits}

- どちらのソースもV2.0.2:中国語20ページ、英語14です。 英語では、ファイル検索を1.1.9に独自に追加し、メモリ/ディスクサブセクションを1つずつシフトします。 そのdf -h は、誤ってメモリ使用を言う; 中国は正しくディスク容量を言います。
- 二つのシナリオは、英語ページ14のレイアウトをオーバーフローし、抽出されたテキストから欠席しています。 中国語ページ20から復元され、コードではなく、偽物として扱われます。 第5章は、NPU、回復、オーディオ、ブラウザ、またはパワー損失テストの指示を完了しない、TODOのソースです。
- レコードの書き込み/tmp/isp.yuvが、再生プル/tmp/cif.yuv:使用前にファイル名を再コンパイルします。 印刷された –d は iscord と –h は、 ASCII -d と -h を自由に必要とします。 “or” はシェル演算子ではありません。 wmv/mp3 コンテナリストと aplay musicdemo.wmv は、フォーマットのサポートを保証するものではありません。
- 中国語のテキストと実際のxrandr出力はHDMI-1とDSI-1を識別します。 英語の偽りなくDP-1を言います。 英 xrandr と aplay-Dplughw の例省略スペース。 中国語はsu linaro -c "DISPLAY=:0 xrandr --output HDMI-1 --above DSI-1"およびaplay -Dplughw:0,0 /dev/urandom (該当する場合のカード1か2)を提供します。 --preferred/-offは選択を置きません機械的に代用することはできません。
- DDR段落が誤ってCPUのストレスを言う。 CPUメニューは1=stressapptest、2=cpuオートスケーリング、3=コンビネーションがマッピングされますが、どちらのプロスバージョンも2つの周波数スケーリングなしで推奨します。 実際のスクリプトメニューをチェックしてください。 CPU の例は、一般的に、最終的な無効周波数出力が Hz と述べている間、KHz を使用します。 DDR は Hz を使用します。 ユニットを混同しないでください。
- デフォルトは、"wrong" と false です。中国の誤訳は false を "wrong" と定義します。このパラメータテーブルは、無効なデフォルトを明らかにします。 /userdata/rockchip-test ログと /userdata/rockchip_test/reboot_cnt は、異なるセパレータを使用します。実際のスクリプトを確認してください。 元のコードコメント、診断出力、SSID、パスワードはソース例のみです。 実行または使用しませんでした。

{% endraw %}
