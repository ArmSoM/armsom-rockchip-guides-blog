---
title: RockchipUSBパフォーマンス:ホスト、ガジェット、トランスファーボトルネック
description: RockchipUSBパフォーマンス:ホスト、ガジェット、トランスファーボトルネック — V1.1.1
excerpt: RockchipUSBパフォーマンス:ホスト、ガジェット、トランスファーボトルネック
translation_key: 159-rockchip-usb-performance
slug: 159-rockchip-usb-performance
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: peripherals
products: []
tags:
- ArmSoM
- Rockchip
- USB
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipUSBパフォーマンス:ホスト、ガジェット、トランスファーボトルネック

ArmSoMプラットフォーム参照:中国RK-KF-YF-100 V1.1.1は30、32、33、PXシリーズ、ソフィア、RV1108をLinux 3.10/4.4でカバーします。 ArmSoMボードの全てのサポートは確立しません。 基板、SOC、BSP、配線、コントローラー、カーネルを検証します。 性能図は、ArmSoM測定ではなく、ハードウェア検証が行なわれず、ソース例です。 付属のペアに英語PDFが存在しない。中国語PDFから4つの言語が使われている。

ソースの洞窟:歴史的なUSB名、「400MBps」、Webcam 648×480 / UYVおよび1秒のサフィックスなしでKB / MBを保持し、現在の標準として主張されていません。 ソースrmのof=...、ehcoと空白の長いダッシュオプション/そのパス内のスペースは、疑わしいとトレーサビリティのために保持されます。 使用前に実際のツールの構文を確認してください。 ディスクは、キャッシュ・ドロップ、ガジェットの変更、CPUのオフリンディングおよび不適切なファイアウォールがシステムに影響を及ぼします。これらは、ソース・ラボの手順のみで実行されず、独立したテスト・セットアップが必要です。 HID プロトコル=2 とキーボードコメントを 使っていると、 未解決のままに 残っている。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

## 1. . 理論的なUSBの転送率 {#1-theoretical-usb-transfer-rates}

### 1.1 USB通信フロー {#11-usb-communication-flow}

図1-1 は、レイヤード USB 通信モデルを示します。ホスト/デバイス接続は、複数のレイヤーで接続で構成されます。 バスインターフェイスレイヤーは、物理的な接続を提供し、データを送受信します。 デバイス層は、一般的なデバイス操作のためにそれを使用USBシステムソフトウェアに表示されます。 アプリケーションレイヤーは、クライアントソフトウェアを連携することでホストに追加の機能を提供できます。 デバイスとアプリケーション層の通信は論理的です。バスインターフェイスレイヤーは、その対応する物理的な通信を行います。

![ソースコード — PDF p4](/docs/rockchip-usb-performance/assets/cn-p004-figure-01.webp)

図1-1. USB通信フロー

### 1.2 物理層率 {#12-physical-layer-rate}

物理的な層率は物理的なUSBバスの率です。 歴史のソースは、USB1.0、USB1.1、USB2.0、USB3.0(USB3.1 Gen1)、USB3.1 Gen2をリストします。 表1-1は、最大レートを提供します。

| USB版 | 最長料金 | スピード指定 |
| --- | --- | --- |
| USB 1.0 の | 1.5Mbps | 速度が低い(低速) |
| USB 1.1 の | 12Mbps | 速度(フルスピード) |
| USB 2.0 の | 480Mbps | 高速(高速) |
| USB 3.0(USB 3.1 Gen1) | 5Gbps | スーパースピード(スーパースピード) |
| USB 3.1 Gen2の特長 | 10Gbps | ソースではまだ定義されていない(スーパースピード+) |

### 1.3 プロトコル層率 {#13-protocol-layer-rate}

USBデバイスタイプは、異なるクラスプロトコルを使用します。ディスクはUSBマスストレージクラスサブクラスバルクオンリートランスポートを使用し、カメラはUSBビデオクラスを使用し、HIDはUSBヒューマンインターフェースデバイスクラスを使用しています。 USB-IF をより多くの仕様に相談してください。 プロトコルは異なるパケットフォーマットを定義します。コマンドとハンドシェイクパケットが必要です。 ディスクは、バルク、カメラの点火、HIDのインタールプトを使用する別の転送タイプも使用します。

USBは4つのタイプを支えます:

- 制御:接続やその他のデバイス固有の操作に関する列挙。
- 中断:キーボードおよびゲームパッドのような厳密な遅延の条件の信頼できる小さい移動。
- バルク:ディスクおよびイーサネット アダプターのような緩和された潜在性が付いている信頼できる大きい移動。
- 耐震性:カメラやオーディオなどの低信頼性要件でリアルタイム転送。

物理的なバスの動作は、メカニズム、ホストスケジューリング、帯域幅制限、および最大パケットの長さとの違いが異なります。 表1-2は4つのタイプを比較します。

[Source link](http://www.usb.org/developers/docs/devclass_docs/)

| 転送タイプ | USB 2.0 の | USB 3.0 の |
| --- | --- | --- |
| コントロール | 最大パケット: 64バイトバースト:サポートされていない フロー制御のみ(PING) | 最高パケット: 512バイトバースト:1フロー制御対応(ERDY) |
| インタールプト | 最高パケット: 0 〜 1024 × 3 バイト Max Transfer Speed:23.44MBps 破烈:サポートされていないフロー制御 | 最高パケット: 0 〜 1024 × 3 バイト Max Transfer Speed:23.44MBps Burst:1 ~ 3 フロー制御対応(ERDY) |
| バルク | 最高のパケット: 512バイトの最高の転送速度:53.25MBpsバースト:サポートされていないフロー制御だけ(PING) | 最高のパケット: 1024Bytes 最高の移動速度: 400MBpsか。 バースト:1〜16フロー制御対応(ERDY) |
| イスキャノス | 最高パケット: 0 〜 1024 × 3 バイト Max Transfer Speed:23.44MBps 破烈:サポートされていないフロー制御 | 最高パケット: 0 〜 1024 × 16 × 3バイト Max Transfer Speed:375.04MBps 破烈:1 _ 16 フロー制御対応(PING -> PING_RESPONSE) |

表1-2は、転送タイプにより最大理論率が異なることを示しています。 転送タイプの制限とデバイスクラスプロトコルの相互作用により、物理的なバスレートよりもはるかに低い実用的なスループットが実現します。

### 1.4 主なスループット要因 {#14-main-throughput-factors}

USB のスループットは次要因によって主に決まります:

1. 信号の質。 USB の目図を評価する。 貧しい信号は、パケットの損失と物理的なバスの回復を引き起こし、スループットを削減します。

2. コントローラー AHB CLKおよびDMAの破烈の長さ。 AHB CLK と DMA の大きいバーストは、DMA トランスファー効率を向上させることができます。

3. CPU 周波数はコードの実行と memcpy に影響します。 USB ドライバーとアプリケーション効率を向上し、スループットを向上できます。

4. URB(USBリクエストブロック)バッファサイズは、コントローラー転送ごとに要求されるデータブロックです。 ソース例は、USBディスクやUSB MTPなどのMSCに分類され、バッファが増えると、ストレージブロックサイズのエフェクトが保存されている場合の転送割り込みを削減できます。 eMMC /NANDの性能は無視されます。 ソースは、最大シングル転送を与えます 512KB のための DWC2 とりあえず 16MB - 1バイト DWC3.

5. ストレージ読み取り/書き込み性能。 ディスクなどのMSCデバイスは、ホストストレージとUSBディスク媒体の両方に依存します。

6. ファイルシステム形式。

一般的なフォーマットはVFAT、EXT4およびNTFSです。 ソーススタックでは、カーネルブロックレイヤーは小さなVFAT/EXT4ブロックを120Kにマージし、NTFSはブロックレイヤーマージなしでユーザースペースから書き込みます。 4KBなどの小型アプリケーション要求により、NTFSのコピー速度はVFAT/EXT4の直下で大幅に下回る可能性があります。 分析のセクション2.1を参照してください。

## 2. . USBホストのパフォーマンス分析 {#2-usb-host-performance-analysis}

### 2.1 USBディスクのスループット {#21-usb-disk-throughput}

試験方法。 USBホストへのインサートを仮定すると、次のパーティションが生成されます。

```text
/dev/block/sda1
```

マウントパス:

```text
/mnt/media_rw/0E64-5F76/
```

eMMCファイルパスをホスト: /sdcard/. 以下は、これらのパスを想定しています。

十分な大テストファイルを使用します。 4G DDR の 3399 EVB では、ソースは 2G をお勧めします。1024MB で不正確なレートを報告します。 その説明は、proc/sys/vm/dirty_background_ratio が一般的に5%で、同期の書き込みバックの前に 4G × 5% = 204.8MB 汚れたページを必要とすることです。 conv=fsync を dd に追加すると、キャッシュされたデータをディスクに書き込むことができます。

二つの方法に従う。 方法1:手動でまたはcpでムービーなどの大きなファイルをコピーし、経過時間と計算速度を測定します。 ステップ1は、ステップ2でddでテストファイルを作成します。

```text
busybox dd if=/dev/zero of=/mnt/media_rw/0E64-5F76/test bs=64K count=16K
```

ステップ2。 cp の操作を時間を計って下さい。

```text
echo 3 > /proc/sys/vm/drop_caches
time cp /mnt/media_rw/0E64-5F76/test /sdcard/.
```

ディスク読み取り速度をテストします。 パスを逆にテストする書き込み。 メソッド2はddを使用します。 ディスク読み取りでは、ステップ1は、その後のコピー用のテストファイルを作成します。

```text
busybox dd if=/dev/zero of=/mnt/media_rw/0E64-5F76/test bs=64K count=16K
```

ステップ2。 dd コマンドの前にキャッシュをクリアします。

```text
echo 3 > /proc/sys/vm/drop_caches
```

4Kブロックで読み取り速度をテストします。

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=4K count=256K
```

ステップ3。 dd コマンドの前にキャッシュをクリアします。

```text
echo 3 > /proc/sys/vm/drop_caches
```

64Kブロックで読み取り速度をテストします。

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=64K count=16K
```

ステップ4. dd コマンドの前にキャッシュをクリアします。

```text
echo 3 > /proc/sys/vm/drop_caches
```

読み取り速度を128Kブロックでテストします。

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=128K count=8K
```

ステップ5. dd コマンドの前にキャッシュをクリアします。

```text
echo 3 > /proc/sys/vm/drop_caches
```

読み取り速度を512Kブロックでテストします。

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=512K count=2K
```

USBディスク書き込みテスト:ステップ1. 各 dd コマンドの前にキャッシュをクリアします。

```text
echo 3 > /proc/sys/vm/drop_caches
```

4Kブロックで書き込み速度をテストします。

```text
busybox dd if=/dev/zero of=/mnt/media_rw/0E64-5F76/test bs=4K count=256K
```

ステップ2。

```text
rm of=/mnt/media_rw/0E64-5F76/test
```

```text
sync
```

```text
echo 3 > /proc/sys/vm/drop_caches
```

64Kブロックで書き込み速度をテストします。

```text
busybox dd if=/dev/zero of=/mnt/media_rw/0E64-5F76/test bs=64K count=16K
```

ステップ3。

```text
rm of=/mnt/media_rw/0E64-5F76/test
```

```text
sync
```

```text
echo 3 > /proc/sys/vm/drop_caches
```

書き込み速度を128Kブロックでテストします。

```text
busybox dd if=/dev/zero of=/mnt/media_rw/0E64-5F76/test bs=128K count=8K
```

ステップ4.

```text
rm of=/mnt/media_rw/0E64-5F76/test
```

```text
sync
```

```text
echo 3 > /proc/sys/vm/drop_caches
```

512Kブロックで書き込み速度をテストします。

```text
busybox dd if=/dev/zero of=/mnt/media_rw/0E64-5F76/test bs=512K count=2K
```

方法1は実際のファイルコピースループットを測定しますが、ホストストレージ、ファイルシステム、USB制御回路のエフェクトを組み合わせるので、コントローラのパフォーマンスを分離しません。 メソッド2は、ホストストレージ/ファイルシステムの影響を取り除き、コントローラーからディスク転送を測定しますが、USBデバイスファイルシステムはコピーに依然として影響します。 /dev/ の下の sd* パーティションノードにアクセスすると、既存のディスクデータを破壊できます。 極端な注意を使用する。 conv=fsync は、キャッシュされたデータをディスクに書きます。 十分な大きなファイルもキャッシュ効果を削減します。 ソースは、両方のメソッドをお勧めします。: メソッド1を試すと、スループットが期待通りに下がれば、コントローラーボトルネックを見つけます。

dd で元のソース結果: USB2.0 ホストは通常 25–35MBps; UAS のない USB3.0 ホスト 通常 60–100MBps; UAS ディスク 約 350MBps. ディスクは大きく変化し、書き込みよりも3〜5倍の読み込みが速くなります。 複数のモデルをテストし、同じディスクをUbuntu PC上で同じ方法と比較します。

RK3399/RK3328 USB3は、性能を大幅に向上させるUASP(USB Attached SCSI PROTOCOL)をサポートしています。 カーネルCONFIG_USB_UAS(カーネル3.10/4.4のデフォルトで有効)とディスクUASのサポートが必要です。 UAS が使用しているかどうかの列挙ログが表示されます。

```text
[80373.513866] usb 4-1: new SuperSpeed USB device number 2 using xhci_hcd
[80373.534854] usb 4-1: New USB device found, idVendor=174c, idProduct=55aa
[80373.534871] usb 4-1: New USB device strings: Mfr=2, Product=3, SerialNumber=1
[80373.534873] usb 4-1: Product: CHIPFANCIER
[80373.534874] usb 4-1: Manufacturer: WINTOGO
[80373.534876] usb 4-1: SerialNumber: 000001485761816
[80373.537036] scsi host6: uas （说明将以UAS协议进⾏通信）
[80373.537648] scsi 6:0:0:0: Direct-Access    WINTOGO  CHIPFANCIER      0    PQ: 0 ANSI: 6
```

結果解析と最適化例:RK3399 EVB読書/ライティング USB3ディスク. 同じ解析方法を使うこともできます。

ソースコードテストのセットアップ: RK3399 EVB、2G DDR + 16G eMMC; SanDisk Type-C USB3.0 32G フォーマット NTFS. シナリオ: USB3 ディスクから eMMC に cp/dd を使用して大きなファイルをコピーします。 USBマウントパス/mnt/media_rw/0E64-5F76/、eMMCパス/sdcard/。 4G DDR では、ソースは 2GB ファイルを推奨し、キャッシュ効果を削減します。conv=fsync はデータをディスクに強制的にキャッシュし、大きなファイルもキャッシュの影響を低減します。 ステップ1は、その後のコピーのためにddで1GBテストファイルを作成します。

```text
busybox dd if=/dev/zero of=/mnt/media_rw/0E64-5F76/test bs=64K count=16K
```

ステップ2は、USB3ディスクからeMMCへのコピーのテストです。 1GBのテストファイルでは、`0m48.42s real 0m00.29s user 0m18.17s system`、`1024M/48 = 21MBps`のソースレポートが、USB3の予想値の下にある。

ステップ3は、USBディスクファイルシステムを迂回し、/dev/block/sda1から/sdcard/testに直接コピーします。 ソースは20MBps程度を報告し、遅いコピーが3399ファイルシステム自体によって引き起こされないと結論付けます。

ステップ4は、ddと別々にUSBディスクとeMMCをテストします。 USB3 ディスク読み込みで起動します。各コマンドの前にキャッシュをクリアします。

```text
time cp /mnt/media_rw/0E64-5F76/test /sdcard/.
time cp /dev/block/sda1 /sdcard/test
```

```text
echo 3 > /proc/sys/vm/drop_caches
```

4Kブロックで読み取り速度をテストします。

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=4K count=256K
```

ソース結果: `1073741824 bytes (1.0GB) copied, 14.183164 seconds, 72.2MB/s`. 各 dd コマンドの前にキャッシュをクリアします。

```text
echo 3 > /proc/sys/vm/drop_caches
```

64Kブロックで読み取り速度をテストします。

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=64K count=16K
```

ソース結果: `1073741824 bytes (1.0GB) copied, 12.546069 seconds, 81.6MB/s`. 各 dd コマンドの前にキャッシュをクリアします。

```text
echo 3 > /proc/sys/vm/drop_caches
```

読み取り速度を128Kブロックでテストします。

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=128K count=8K
```

ソース結果: `1073741824 bytes (1.0GB) copied, 12.601817 seconds, 81.3MB/s`. 各 dd コマンドの前にキャッシュをクリアします。

```text
echo 3 > /proc/sys/vm/drop_caches
```

読み取り速度を512Kブロックでテストします。

```text
busybox dd if=/mnt/media_rw/0E64-5F76/test of=/dev/null bs=512K count=2K
```

ソース結果: `1073741824 bytes (1.0GB) copied, 12.402147 seconds, 82.6MB/s`. 次のテスト 3399 eMMC 書き込み; 各ddの前にキャッシュをクリアします。

```text
echo 3 > /proc/sys/vm/drop_caches
```

4Kブロックで書き込み速度をテストします。

```text
busybox dd if=/dev/zero of=/sdcard/test bs=4K count=256K
```

ソース結果: `1073741824 bytes (1.0GB) copied, 39.525297 seconds, 25.9MB/s`

```text
rm of=/sdcard/test
```

```text
sync
```

```text
echo 3 > /proc/sys/vm/drop_caches
```

64Kブロックで書き込み速度をテストします。

```text
busybox dd if=/dev/zero of=/sdcard/test bs=64K count=16K
```

ソース結果: `1073741824 bytes (1.0GB) copied, 37.505206 seconds, 27.3MB/s`

```text
rm of=/sdcard/test
```

```text
sync
```

```text
echo 3 > /proc/sys/vm/drop_caches
```

書き込み速度を128Kブロックでテストします。

```text
busybox dd if=/dev/zero of=/sdcard/test bs=128K count=8K
```

ソース結果: `1073741824 bytes (1.0GB) copied, 37.461603 seconds, 27.3MB/s`

```text
rm of=/sdcard/test
```

```text
sync
```

```text
echo 3 > /proc/sys/vm/drop_caches
```

512Kブロックで書き込み速度をテストします。

```text
busybox dd if=/dev/zero of=/sdcard/test bs=512K count=2K
```

ソース結果: `1073741824 bytes (1.0GB) copied, 37.086531 seconds, 27.6MB/s`. USB3 ディスク読み込みは、小さくても大きめのブロックに似ていますが、eMMC の書き込みはすべて遅くなります。 ソースは、ボトルネックとしてeMMC媒体を識別します。 ここに4K/64K/128K/512Kの書き込みはすべて遅くなりますが、RockchipeMMCの部分とUSB3ディスクは4Kでしか遅くありません。 4Kのみが遅い場合、ブロックサイズをさらに調べます。 ステップ5は、 straceとblktraceを使用してcpとブロックレイヤーの動作を調べます。

レースのcpを追跡:

```text
strace cp /mnt/media_rw/0E64-5F76/test /sdcard/.
```

ソースは、RK3399 の読み込み/書き込み 4KB ブロックに cp があることがわかります。 blktrace を使用してブロック層のマージを検査します。 重要なコピー関連パラメータ:

```text
max_hw_sectors_kb
```

```text
max_sectors_kb
```

max_hw_sectors_kb と max_sectors_kb は、ストレージに書かれているマージされたブロックサイズを制御します。一般的に、USBディスク用の 120KB と 512KB ソースの eMMC 用です。 eMMC パス:

```text
/sys/block/mmcblk1/queue/max_hw_sectors_kb
/sys/block/mmcblk1/queue/max_sectors_kb
```

USBディスク:

```text
/sys/block/sda/queue/max_hw_sectors_kb
/sys/block/sda/queue/max_sectors_kb
```

USBディスクmax_hw_sectors_kbはこのコードで設定されます:

```text
drivers/usb/storage/scsiglue.c
/*limit the total size of a transfer to 120 KB */
.max_sectors =  240, （单位为block512 bytes）
```

上部の層はこの変数を構成できます; RK3399 Type-C1 のための例のパス:

```text
/sys/devices/platform/usb@fe900000/fe900000.dwc3/xhci-hcd.9.auto/usb4/4-1/4-1:1.0/host0/target0:0:0/0:0:0:0/max_sectors
```

I/Oスケジューラのインスペクト:

```text
rk3399:/data# cat /sys/block/mmcblk1/queue/scheduler
```

`noop [cfq]`は、小さなブロックのマージが起こるべきことを意味するcfqを選択します。 Androidには空白が含まれているが、無効にすることができます。 mk ファイルを変更し、ツールと adb を /system/bin にプッシュします。 Android.mk では、最初の行の BUILD_BLKTRACE:= 偽から次のようになります。

```text
BUILD_BLKTRACE:= true
```

カーネルでCONFIG_BLK_DEV_IO_TRACEを有効にしてBLKTraceを使う:

```text
Kernel hacking  --->
    [*]Tracers  --->
        [*]  Support for tracing block IO actions
```

キャプチャの手順をBLKTrace例:

1. キャプチャされたデータ用のディレクトリを作成します。

```text
mkdir /dev/blktrace
```

2. blktrace キャプチャーを開始します。

```text
blktrace -d /dev/block/mmcxxx -o /dev/blktrace/blktrace &
```

/dev/block/mmcxxx は 3399 の mmcblk1 のような分析の下のブロック装置です。

3. コピーコマンドを実行します。

```text
busybox dd if=/dev/zero of=/data/test bs=4K count=256K
```

4. ブランクトレースを止めて下さい。 コピー後、スレッドを終了します。データは /dev/blktrace 下に保存されます。 あるいは、指定した秒数の後に停止するために -w を使う。 キャプチャされたデータを解析:

```text
blkparse –i /dev/blktrace/ blktrace.blktrace.0 –o /dev/blktrace/blkparse.txt
```

ソース統計は、cfq を 1024 のセクターに 4k ブロックをマージするか、eMMC が書き込む前に 512K を表示します。

![ソースコード — PDF p14](/docs/rockchip-usb-performance/assets/cn-p014-figure-01.webp)

図2-1. データのブレース ソースは3399ブロックレイヤーマージが正しく機能することを結論づけます。 詳細はリンクされたblktrace I/O解析を参照してください。

ソースはファイルシステム解析の「step5」を繰り返します。 VFAT/EXT4 は、カーネル内の小さなブロックをマージします。NTFS の実装では、FUSE、ユーザースペースの書き込み、追加のコピーを使用します。 4KBやCPU周波数のスケーリングなどの小さなリクエストで、NTFSは遅くなる可能性があります。 RK3399 Android cp は 4KB のみリクエストなので、NTFS USB3 ディスクは、そのセットアップで不十分実行します。

最適化要因は、USBディスク読み取り/書き込み性能、ホストストレージ、ホスト制御回路の性能、ファイルシステム形式、アプリケーション要求サイズ、CPU周波数です。 まず、これらのメソッドを使用してボトルネックを見つけ、最適化します。

[Source link](http://bean-li.github.io/blktrace-to-report/)

### 2.2 USB のイーサネット スループット {#22-usb-ethernet-throughput}

ツール:iperf、TCP/UDP帯域幅の品質のためのネットワーク機能ツール。 TCP 帯域幅を最大化し、多くのパラメータと UDP 機能を提供し、帯域幅、遅延変動、パケット損失を報告します。 公式サイト: https://iperf.fr/; Windows、アンドロイド、Ubuntu、macOSのためのダウンロード: https://iperf.fr/iperf-download.php。 Ubuntu にインストールします。

[Source link](https://iperf.fr/iperf-download.php)

```text
sudo apt install iperf
```

アンドロイドはiperf.apkをインストールすることができます。 指示: https://iperf.fr/iperf-doc.phpおよびhttp://man.linuxde.net/iperf。 UDPは帯域幅制限、ジッタ、パケットロスを測定するために一般的に使われます。 100Mbpsクライアント/サーバーリンクの-b 100Mなど、理論的なリンクレートで起動します。 測定された帯域幅を使用して再テストします。ジッタ/ロスは改善する必要があります。 繰り返しは、安定した実用的な帯域幅を収めます。

UDP の設定例: Ubuntu PC サーバー、RK3399 USB2/USB3 ホストが UGREEN USB3 Ethernet に接続し、イーサネット ケーブルを PC に接続します。 PC IPv4アドレス、サブネットマスク、ゲートウェイを図2-2として構成します。

[Source link](https://iperf.fr/iperf-doc.php)

![ソースコード — PDF p16](/assets/localized/figures/en/895c5456d07ea3d60bc7.webp)

図2-2. UbuntuのPC IPの設定。 スクリーンショット値: IPv4 メソッド**Manual**、`192.168.1.1`、サブネットマスク `255.255.255.0`、ゲートウェイ `192.168.1.1` 。 これらは、ユニバーサルネットワークの設定ではなく、ソーステストのセットアップです。 それから実行して下さい:

```text
wlf@wlf-ubuntu:~$ iperf -u -s
------------------------------------------------------------
Server listening on UDP port 5001
Receiving 1470 byte datagrams
UDP buffer size:  208 KByte (default)
------------------------------------------------------------
```

3399 クライアント: まず USB Ethernet アダプター情報をチェックします。

```text
eth1      Link encap:Ethernet  HWaddr 60:38:E0:E3:20:96
          inet6 addr: fe80::6238:e0ff:fee3:2096/64 Scope: Link
          UP BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:2 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:0 TX bytes:168
```

次に、IPアドレスを設定します。

```text
ifconfig eth1 192.168.1.2 up
```

帯域幅テストを始めて下さい:

```text
iperf -u -c 192.168.1.1 -b 1000M -t 60
```

-b はビット/秒の UDP 帯域幅です。 ソースは、USB2.0アダプタとUSB3.0の-b 1000Mの-b 100Mをお勧めします。 元のUGREEN USB3.0のイーサネット結果:

```text
------------------------------------------------------------
Client connecting to 192.168.1.2, UDP port 5001
Sending 1470 byte datagrams
UDP buffer size:  208 KByte (default)
------------------------------------------------------------
[  3] local 192.168.1.2 port 40116 connected with 192.168.1.1 port 5001
[ ID] Interval       Transfer     Bandwidth
[  3]  0.0-60.0 sec  5.61 GBytes   803 Mbits/sec
[  3] Sent 4096616 datagrams
```

同じ方法は、CISCO USB2.0 Ethernet の 95Mbits/sec について与えます。 両方の方向のソース参照レート: USB2.0 ホスト 95-100Mbits/sec; USB3.0 ホスト 750-800Mbits/sec. 製品の不足が生じた場合は、 ifconfig と tcpdump でエラーを調べてください。過度のエラーにより、USB の目書きのテストが信号の品質を検証します。

### 2.3 USBカメラのスループット {#23-usb-camera-throughput}

内蔵カメラAPKプレビューを使用して、ログカットを実行して、リアルタイムフレームレートを検査します。

```text
CameraHal: debugShowFPS(622): Camera 1312 Frames, 30.000 FPS
```

UVCドライバーのデバッグ:UVCトレース出力を有効にします。

```text
echo 0xffff > /sys/module/uvcvideo/parameters/trace
echo 8 > /proc/sysrq-trigger
```

消不能UVCの跡:

```text
ehco 0 > /sys/module/uvcvideo/parameters/trace
```

UVCデコード統計を調べる。 表2-1は、ソースの最大USBカメラフレームレートを提供します。

```text
cat /d/usb/uvcvideo/*/stats
```

|  | YUYVフォーマット | MJPEG形式 | H264フォーマット |
| --- | --- | --- | --- |
| USB 2.0 の | 640×480 @30fps | 720×720×30fps | 1920×1080 @30fps |
| USB 3.0 の | 640×480 @60fps | 720×720×60fps | 1920×1080 @60fps |

これらの料金は、USB コントローラーにつき 1 つのカメラを想定しています。 2台以上のカメラで実際の結果を測定します。 ほとんどのカメラは、誤った転送を使用します。 ソースの理論的USB2.0は、非凡な帯域幅は

23.44MBps、USB3.0 の 375.04MBps に対。 最大フレームレートは、主に(a)カメラ出力能力と(b)ホスト駆動性能に依存します。 PCでチェック(a)。 (b) では、USB QOS の優先度が高い、割込み応答が速い、より高いコントローラー AHB CLK および DMA が破裂するより長いことを考慮する。

## 3. . USBデバイス性能解析 {#3-usb-device-performance-analysis}

### 3.1 USB MTPのスループット {#31-usb-mtp-throughput}

ターゲットをPCにMTPモードに接続し、1GB上でムービーなど、大きなファイルを手動でコピーします。 平均レートを計算し、時間。 デバイスアイドルをデスクトップに保ち、停止を防止します。 接続後、コピーする前にメディアライブラリのスキャンを終了する(ログカットを見る)待ちます。

ソースコードテスト:RK3399 BOX SDK Android N + Kernel4.4 読みたいことは、RK3399 → PCを意味します。 書き込みはPC → RK3399を意味します。 16K, 64K, 1MはMTP Tx/Rxバッファ長です。 両芯は、最大周波数で固定された。 表3-1:RK3399箱SDK MTP率。

|  | 読みます 16K | 16K を書く | 64K を読んで下さい | 64K を書く | 1Mを読む | 1M を書く |
| --- | --- | --- | --- | --- | --- | --- |
| USB 2.0 の | ビットレート: 24.7 MBps | 2.8 MBpsの | 2.8 MBpsの | ビットレート: 21.5 MBps | ビットレート: 24.7 MBps | ビット数: 25.6 MBps |
| USB 3.0 の | 6.5 MBpsの | 3.1 MBpsの | 74.3 MBpsの | 容量: 107.5 MBps | 83.8 MBpsの | 日 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 分 時 分 時 分 時 分 分 分 分 時 分 分 時 分 分 時 分 分 分 分 時 分 時 時 分 分 分 分 分 時 時 分 分 時 時 時 分 分 分 分 時 分 時 時 分 分 分 時 時 時 時 時 時 時 時 時 分 時 時 分 分 時 分 分 分 分 分 時 時 分 時 時 時 時 時 分 分 分 分 時 時 分 分 分 時 時 分 分 分 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 分 分 時 時 分 分 分 分 分 分 時 時 分 分 分 分 時 時 分 時 時 時 分 分 分 分 時 時 分 分 分 分 分 分 分 分 時 時 時 分 時 時 分 時 時 分 分 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 分 分 時 時 時 分 分 分 分 分 時 時 分 分 分 分 分 時 時 時 時 時 分 時 時 時 時 時 時 分 分 時 時 時 時 時 分 分 時 時 時 時 時 分 分 時 |

ソースコードテスト:RK3126Cのプロトタイプ、Android O +カーネル4.4。 表3-2:MTP率。

|  | 読みます 16K | 16K を書く | 64K を読んで下さい | 64K を書く |
| --- | --- | --- | --- | --- |
| USB 2.0 の | 3.8 MBpsの | 7.1 MBpsの | 15.15 MBpsの | 7.8 MBpsの |

結果分析と最適化:

MTPはバルク転送を使用します。 ソースの見積もり USB2 .0 は 39MBps で約 39MBps (10 のトランザクション 125μs あたり 512 バイト) および USB3 400MBpsで.0が、実用的なMTPははるかに遅くなります。 高周波スケーリングをコピーするCPUの高周波が高頻度で向上しました。 ストレージのパフォーマンスを悪く制限する MTP; セクション 2.1 を参照してください。 Kernel4.4は、各々に費やした時間を割く vfs_read/vfs_write このステータスインターフェイスを介してMTP中に:

```text
cat /sys/kernel/debug/usb_mtp/status
```

統計情報を再設定する:

```text
echo 0 > /sys/kernel/debug/usb_mtp/status
```

ライジング USB2 コントローラー AHB CLKへの 150MHz DMAバーストを最大限に活用することで、DMAの効率性とスループットを向上できます。 DWC2 ほとんどのサポート 512KB 転送ごと; DWC3 支援サービス 16MB - 1B. より大きい MTP Tx/Rx バッファは割込みを削減します(ソースのデフォルト) 64KB ).. ソースは推奨します 64KB のための USB2 とりあえず 1MB のための USB3 . . . Kernel4.4 モジュールのパラメーター:

- `/sys/module/usb_f_mtp/parameters/mtp_tx_req_len`:Txの緩衝長さ、バイト。
- `/sys/module/usb_f_mtp/parameters/mtp_tx_reqs`: Txバッファの数。
- `/sys/module/usb_f_mtp/parameters/mtp_rx_req_len`:Rxの緩衝長さ、バイト。

### 3.2 USB MSCのスループット {#32-usb-msc-throughput}

例:Linux4.4 RK3399 EVB USB3.0 MSC. マスストレージをモジュールとして構成します。

```text
<*>   USB Gadget Support  --->
      <M>   USB Gadget Drivers
      <M>     Mass Storage Gadget
```

このカーネルパッチを適用します。

```text
index f3c7f15..5418d06 100644
--- a/arch/arm64/boot/dts/rockchip/rk3399.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3399.dtsi
@@ -404,7 +404,7 @@
                        compatible = "snps,dwc3";
                        reg = <0x0 0xfe800000 0x0 0x100000>;
                        interrupts = <GIC_SPI 105 IRQ_TYPE_LEVEL_HIGH 0>;
-                       dr_mode = "otg";
+                       dr_mode = "peripheral";
                        phys = <&u2phy0_otg>, <&tcphy0_usb3>;
                        phy-names = "usb2-phy", "usb3-phy";
                        phy_type = "utmi_wide";
```

カーネルをビルドし、Mass ストレージ モジュールを格納します。

```text
make ARCH=arm64 modules SUBDIRS=drivers/usb/gadget
```

生成モジュール:

```text
libcomposite.ko
```

```text
usb_f_mass_storage.ko
```

```text
g_mass_storage.ko
```

起動後、ddを使用してデータの下にlun0.imgを作成してからモジュールをロードします。

```text
insmod libcomposite.ko
insmod usb_f_mass_storage.ko
insmod g_mass_storage.ko  file=/data/lun0.img removable=1
```

Ubuntu PC を接続し、lun0 をフォーマットし、PC から大量ストレージにアクセスします。 読み取り速度テストには、次のループを使用します。

```text
while true;
do time dd iflag=direct,nonblock if=/media/wlf/4625f014-95f3-419c-96c9-a38f91186eb2/test0 of=/dev/null bs=1024k count=400;
done
```

USB3.0 の非晶質分析装置(図3-1)とのスループットを、また測定して下さい。

![ソースコード — PDF p22](/docs/rockchip-usb-performance/assets/cn-p022-figure-01.webp)

図3-1. 豊富なUSB3のスループットの測定。 ソース結果: RK3399周波数スケーリング、250MBps読み取り; 小さなコアは、1.8で固定され、300MBps読み取り。

```text
3399 关闭⼩核
echo 0 > /sys/devices/system/cpu/cpu0/online
echo 0 > /sys/devices/system/cpu/cpu1/online
echo 0 > /sys/devices/system/cpu/cpu2/online
echo 0 > /sys/devices/system/cpu/cpu3/online

3399 定频⼤核
echo userspace > /sys/devices/system/cpu/cpu4/cpufreq/scaling_governor
echo 1800000 >  /sys/devices/system/cpu/cpu4/cpufreq/scaling_setspeed
```

ソースは、CPU周波数がUSB MSCのスループットに強く影響することを結論付けます:より高い周波数は、より高い読み取り速度を与えます。

### 3.3 USBガジェットWebcamのスループット {#33-usb-gadget-webcam-throughput}

ツール: Windows上のAMCAP; Ubuntuのguvcview(sudo aptインストールguvcviewでインストール)。 リアルタイムフレームレート統計を表示する。

Gadget Webcam は、カーネルの UVC ガジェットドライバとアプリケーション UVC 処理の両方が必要です。 ソースSDK生成では、Kernel3.10/4.4サポートガジェットドライバが、RV1108のみがアプリケーション側UVCガジェットのサポートを持っています。他のプラットフォームは、RV1108またはリンクされたGitHub usbガジェットuvcドライバテストアプリケーションを適応させることができます。 Kernel3.10 UVCガジェットは、Isochronousとバルク転送をサポートしています。 デフォルトは125μsマイクロフレームごとの非晶質1KBです。 4つの構成は異なった帯域幅/フレームレートの限界を提供します。

構成 1 (デフォルト):125μsごとのisochronous 1KB、最高の帯域幅8000KB、すなわち。 ソースに書かれている7.8MB。 表3-3:RV1108の最大フレームレート、構成1。

[Source link](https://github.com/lintwins/uvc-gadget)

|  | YUYVフォーマット | MJPGフォーマット | H264フォーマット |
| --- | --- | --- | --- |
| USB 2.0 の | 640×480 @12fps | 1920×1080 @30fps | 1920×1080 @30fps |

UVCガジェット構成 2: いそつ 2KB 直径 125μs のマイクロフレームごとの。 下記のパッチを適用します。 帯域幅の増加により、画像のフリッカーが引き起こす可能性があります。この場合、USB QOS優先度、USB AHB CLK(USB AHB CLK)の上昇を検討してください。 aclk_peri とりあえず hclk_peri ) 上 150MHz 、および他の DMA 効率の改善。

```text
diff --git a/drivers/usb/gadget/f_uvc.c b/drivers/usb/gadget/f_uvc.c
index 382536d..17eac12 100644
--- a/drivers/usb/gadget/f_uvc.c
+++ b/drivers/usb/gadget/f_uvc.c
@@ -37,7 +37,7 @@ static unsigned int streaming_interval = 1;
 module_param(streaming_interval, uint, S_IRUGO|S_IWUSR);
 MODULE_PARM_DESC(streaming_interval, "1 - 16");

-static unsigned int streaming_maxpacket = 1024;
+static unsigned int streaming_maxpacket = 2048;
```

最高帯域幅: 16000KB、すなわち。 ソース表記の 15.62MB。 表3-4: RV1108の最大フレームレート、構成2。

|  | YUYVフォーマット | MJPGフォーマット | H264フォーマット |
| --- | --- | --- | --- |
| USB 2.0 の | 640×480 @ 24fps | 1920×1080 @30fps | 1920×1080 @30fps |

UVCガジェット構成3:

イスキャノス 3KB 直径 125μs のマイクロフレームごとの。 下記のパッチを適用します。 帯域幅の増加により、画像のフリッカーが引き起こす可能性があります。この場合、USB QOS優先度、USB AHB CLK(USB AHB CLK)の上昇を検討してください。 aclk_peri とりあえず hclk_peri ) 上 150MHz 、および他の DMA 効率の改善。

```text
diff --git a/drivers/usb/gadget/f_uvc.c b/drivers/usb/gadget/f_uvc.c
index 382536d..17eac12 100644
--- a/drivers/usb/gadget/f_uvc.c
+++ b/drivers/usb/gadget/f_uvc.c
@@ -37,7 +37,7 @@ static unsigned int streaming_interval = 1;
 module_param(streaming_interval, uint, S_IRUGO|S_IWUSR);
 MODULE_PARM_DESC(streaming_interval, "1 - 16");

-static unsigned int streaming_maxpacket = 1024;
+static unsigned int streaming_maxpacket = 3072;
```

最高帯域幅: 24000KB、すなわち。 ソース表記の 23.43MB。 表3-5:RV1108の最大フレームレート、構成3。

|  | UYV形式 | MJPGフォーマット | H264フォーマット |
| --- | --- | --- | --- |
| USB 2.0 の | 640×480 @30fps | 1920×1080 @30fps | 1920×1080 @30fps |

UVCガジェット構成4:バルク転送。 下記のパッチを適用します。 バルクモードは解像度の切り替えをサポートしていないため、複数の解像度が必要な場合はソースからアドバイスを行います。

```text
diff --git a/drivers/usb/gadget/f_uvc.c b/drivers/usb/gadget/f_uvc.c
index d146ce7..9eb7aad 100644
--- a/drivers/usb/gadget/f_uvc.c
+++ b/drivers/usb/gadget/f_uvc.c
@@ -45,7 +45,7 @@ static unsigned int streaming_maxburst;
 module_param(streaming_maxburst, uint, S_IRUGO|S_IWUSR);
 MODULE_PARM_DESC(streaming_maxburst, "0 - 15 (ss only)");

-static bool bulk_streaming_ep;
+static bool bulk_streaming_ep = true;
 module_param(bulk_streaming_ep, bool, S_IRUGO | S_IWUSR);
```

最大帯域幅: ソース表記の 35MB。 表3-6:RV1108の最大フレームレート、構成4。

|  | UYV形式 | MJPGフォーマット | H264フォーマット |
| --- | --- | --- | --- |
| USB 2.0 の | 648×480 > 30fps | 1920×1080 の 30fps | 1920×1080 の 30fps |

### 3.4 USB Rndisのスループット {#34-usb-rndis-throughput}

RndisはUSB上のTCP/IPです:デバイス上でTCP/IPを実行することでネットワークアダプタとして表示されます。 iperf(セクション2.2)でテストします。 Linux3.10 AndroidガジェットUSB Rndisのカーネル構成:

```text
Device Drivers  --->
   [*] USB support  --->
       <*>   USB Gadget Support  --->
           <*>   USB Gadget Drivers (Android Composite Gadget)  --->
                 Android Composite Gadget
```

ノードは、アダプターを構成する /sys/class/android_usb/android0/f_rndis の下に存在します。 Linux3.10 イーサネット ガジェット USB Rndis 構成:

```text
Device Drivers  --->
   [*] USB support  --->
       <*>   USB Gadget Support  --->
           <*>   USB Gadget Drivers (Ethernet Gadget (with CDC Ethernet support)) --->
                 Ethernet Gadget (with CDC Ethernet support)
```

Linux4.4 は USB Rndis の設定を構成します:

```text
Device Drivers  --->
   [*] USB support  --->
       <*>   USB Gadget Support  --->
           <*>   USB Gadget Drivers (USB functions configurable through configfs) --->
                  [*]       RNDIS
```

例:Linux3.10 AndroidガジェットUSB Rndis列挙ログ:

```text
shell@android:/ # setprop sys.usb.config rndis
[ 2445.809337] rndis_function_bind_config MAC: 36:C8:78:69:C5:D3
[ 2445.809532] android_usb gadget: using random self ethernet address
[ 2445.809666] android_usb gadget: using random host ethernet address
[ 2445.812255] rndis0: MAC 0a:d4:f2:e3:c5:c7
[ 2445.812330] rndis0: HOST MAC ea:88:5c:93:9d:b5   如连接window，则对应windows以太网卡MAC
[ 2446.208233] DWC_OTG: ********soft connect!!!*****************************************
[ 2446.541253] android_usb gadget: high speed config #1: android
[ 2446.542681] android_work: sent uevent USB_STATE=CONFIGURED
```

IP アドレスを設定し、 rndis を起動します。

```text
ifconfig rndis0 192.168.1.2 up
```

ソースは、同じサブネットにあるために192.168.1.2とPCを必要とし、192.168.XXXとしてそれを記述します。; 実際のサブネットマスクも一致しなければなりません。 設定/テストのセクション2.2を参照してください。 ソースは、pingが失敗した場合、Windowsファイアウォールを無効にすることを示唆しています。 これらを、一般的なセキュリティの推奨事項ではなく、歴史的に独立したテストのアドバイスとして保持します。

元の高速結果(スーパースピードがテストされていない): Linux3.10 Androidガジェット、20Mbps /ダウンロード40Mbpsをアップロードします。 Linux3.10 Ethernetガジェット、100Mbpsのどちらの方法も。 Linux4.4 Configfs、100Mbpsのどちらの方法。 ソースは、最適化を必要とする既知の問題として両方の指示でLinux3.10 Androidガジェット低スループットを識別します。

### 3.5 USBガジェットHIDスループット {#35-usb-gadget-hid-throughput}

ツール: Windows HidTest.exe、PortHelper1.7.exe、またはHID API; Linux3.10 Documentation/usb/gadget_hid.txtまたはHID APIからUbuntu hid_gadget_test。 ソースRK3188ガジェットHIDテスト、ケース1:report_length 512バイト、間隔1ms、ファイル10768KB、高速。 PC → 3188: 249KBps; 3188 → PC: 125KBps.

[Source link](http://www.signal11.us/oss/hidapi/)

ケース2:report_length 512バイト、間隔125us、ファイル10768KB、高速。 PC → 3188: 872KBps; 3188 → PC:2659KBps. 主に HID report_length および中断移動間隔に依存します。 ソースコードドライバ drivers/usb/gadget/hid.c は HID 記述子を提供していません。開発者は Documentation/usb/gadget_hid.txt の次の 1 つを実行しなければなりません。 report_length 512バイトの記述子の例:

```text
index 79afa82..a05ad79 100644
--- a/drivers/usb/gadget/hid.c
+++ b/drivers/usb/gadget/hid.c
@@ -271,10 +272,93 @@ MODULE_DESCRIPTION(DRIVER_DESC);
 MODULE_AUTHOR("Fabien Chouteau, Peter Korsgaard");
 MODULE_LICENSE("GPL");

+static struct hidg_func_descriptor rk_hidg_desc = {
+   .subclass       = 0, /* No subclass */
+   .protocol       = 2, /* Keyboard */
+   .report_length      = 512,
+   .report_desc_length = 38,
+   .report_desc        = {
+       0x06, 0x00, 0xFF,    /*USAGE_PAGE (Vendor Defined Page 1)*/
+       0x09, 0x01,     /*USAGE (Vendor Usage 1)*/
+       0xA1, 0x01,         /*COLLECTION (Application)*/
+       0x09, 0x02,     /*  USAGE (Vendor Usage 2)*/
+       0x09, 0x03,     /*USAGE (Vendor Usage 3)*/
+       0x15, 0x00,         /*LOGICAL_MINIMUM (0)*/
+       0x26, 0xFF, 0x00, /*LOGICAL_MAXIMUM (255)*/
+       0x75, 0x10,         /*REPORT_SIZE (16)*/
+       0x96, 0x00, 0x01, /* REPORT_COUNT (256) */
+       0x81, 0x02,         /*INPUT (Data,Var,Abs)  */
+       0x09, 0x04,     /*USAGE (Vendor Usage 4)*/
+       0x15, 0x00,         /*LOGICAL_MINIMUM (0)   */
+       0x26, 0xFF, 0x00, /*LOGICAL_MAXIMUM (255)   */
+       0x75, 0x10,         /*REPORT_SIZE (16)*/
+       0x96, 0x00, 0x01,   /*REPORT_COUNT (256)*/
+       0x91, 0x02,         /*OUTPUT (Data,Var,Abs) */
+       0xC0            /*END_COLLECTION*/
+   }
+};
```

report_length 1024バイトの場合、次のように変更します。

```text
@@ -275,7 +275,7 @@ MODULE_LICENSE("GPL");
 static struct hidg_func_descriptor rk_hidg_desc = {
    .subclass       = 0, /* No subclass */
    .protocol       = 2, /* Keyboard */
-   .report_length      = 512,
+   .report_length      = 1024,
    .report_desc_length = 38,
    .report_desc        = {
        0x06, 0x00, 0xFF,    /*USAGE_PAGE (Vendor Defined Page 1)*/
@@ -285,13 +285,13 @@ static struct hidg_func_descriptor rk_hidg_desc = {
        0x09, 0x03,     /*USAGE (Vendor Usage 3)*/
        0x15, 0x00,         /*LOGICAL_MINIMUM (0)*/
        0x26, 0xFF, 0x00, /*LOGICAL_MAXIMUM (255)*/
-       0x75, 0x10,         /*REPORT_SIZE (16)*/
+       0x75, 0x20,         /*REPORT_SIZE (32)*/
        0x96, 0x00, 0x01, /* REPORT_COUNT (256) */
        0x81, 0x02,         /*INPUT (Data,Var,Abs)  */
        0x09, 0x04,     /*USAGE (Vendor Usage 4)*/
        0x15, 0x00,         /*LOGICAL_MINIMUM (0)   */
        0x26, 0xFF, 0x00, /*LOGICAL_MAXIMUM (255)   */
-       0x75, 0x10,         /*REPORT_SIZE (16)*/
+       0x75, 0x20,         /*REPORT_SIZE (32)*/
        0x96, 0x00, 0x01,   /*REPORT_COUNT (256)*/
        0x91, 0x02,         /*OUTPUT (Data,Var,Abs) */
        0xC0            /*END_COLLECTION*/
```

hidg_hs_in_ep_descおよびhidg_hs_out_ep_descのbIntervalを通したHIDの中断移動間隔をdrivers/usb/gadget/f_hid.c調節して下さい。 ソースのデフォルトは4(1ms)です。 最小値は1(125us)です。

{% endraw %}
