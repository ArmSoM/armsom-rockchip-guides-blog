---
title: 完全なRockchipRK3576 UFSガイド:DTS、LUNs、ベンダーストレージとデバッグ
description: 完全なRockchipRK3576 UFSガイド:DTS、LUNs、ベンダーストレージとデバッギング — RK-KF-YF-C15 V1.5.0、カーネル6.1。
translation_key: 106-rockchip-ufs
slug: 106-rockchip-ufs
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- RK3576
- UFS
- Uブート
- LUN
- ベンダーの貯蔵
excerpt: 完全なRockchipRK3576 UFSガイド:DTS、LUNs、ベンダーストレージとデバッギング — RK-KF-YF-C15 V1.5.0、カーネル6.1。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# 完全なRockchipRK3576 UFSガイド:DTS、LUNs、ベンダーストレージとデバッグ

この記事では、RK-KF-YF-C15 V1.5.0の完全技術コンテンツを保存します。中国語ページ4〜15と英語ページ4の下部部分を17ページで保存します。 ソーススコープはRK3576、カーネル6.1です。 実際のArmSoM UFSルーティング、PHYサプライおよび参照クロック、SDK / BSP、U-Bootおよびサポートデバイスリストを確認します。 これはArmSoMハードウェア検証なしでプラットフォームリファレンスです。 コードは中国語のソースを4言語でフォローします。中国語は元の図を使用しますが、EN/RU/DEは英語PDFのカウンターパートを使います。パフォーマンスログは512GB UFS 3.1を使用してベンダーの例です。ArmSoM測定ではありません。

> FIO は、`/dev/block/sda` にデバイスデータを上書きする書き込みをします。 データを保存するディスク上で実行しないでください。 LUN の設定、プログラミング、および電力方向の変更も、ターゲット固有の検証が必要です。 ソース `status = <okay>;` は DTS の構文の問題として保持されます。 HS-GEAR4 テーブル値は、RK3576 G4 サポートを確立しません。 リソーステーブルリスト G1–G3 のみ。 フットノートマーカー (2)/(3) は、ソースにテキストを同行していません。その意味は劣らない。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinuxカーネル](https://github.com/rockchip-linux/kernel)

## 1. . チップリソース {#1-chip-resources}

RK3576

| リソース | UFS対応バージョン | フィレート | PHYの供給 | 注意事項 |
| --- | --- | --- | --- | --- |
| UFS | 3.1、2.2、3.0、3.1 | HS G1-G3およびPWM G1-G3 | 0.85vおよび1.8v |  |

注意事項:

1. PHYが無電力の場合、UFSを初期化しないでください。システムがハングされます。

2. UFS が未使用の場合、DTS ノードを「無効化」に設定して、起動を遅くするのを避けることができます。

## 2. . DTSの設定 {#2-dts-configuration}

RK3576

| リソース | 参考構成 | コントローラーノード | PHY ノード |
| --- | --- | --- | --- |
| UFS | rk3576.dtsi | ufs: ufs@2a2d0000 | -- |

1. `compatible = "rockchip,rk3576-ufs";` 必須のデフォルト設定; ドライバ: `drivers/ufs/host/ufs-rockchip.c`.

2. 必要な `assigned-clock-parents = <&cru CLK_REF_MPHY_26M>`: デフォルトでPPLL 26MHz参照時計を選択します。独立した外部の26MHzオシレーターを使用して、`assigned-clock-parents = <&clk_gpio_mphy_i>;`を使用し、さらにDTSのI/O入力クロックと周波数を指定してください。

```text
clk_gpio_mphy_i: clk_gpio_mphy_i{
            compatible = "fixed-clock";
            #clock-cells = <0>;
            clock-frequency = <26000000>;
            clock-output-names = "clk_gpio_mphy_i";
};
```

3. `status = <okay>;` 必須: UFS を有効にします。プロジェクトが UFS を使用しない場合は、起動速度に影響しないと「無効」を設定してください。

4. `pinctrl-0 = <&ufs_refclk>;` 必須:UFS_REFCLKを機能I/Oとして構成し、UFS装置への参照時計を出力します。

5. `reset-gpios = <&gpio4 RK_PD0 GPIO_ACTIVE_HIGH>;`

必須: ドライバーがデバイスリセットを制御するため、GPIOとしてUFS_RSTNを設定してください。

6. `vcc-supply = <&vcc_ufs_s0>;` 任意:主要な UFS 装置供給。

7. `vccq-supply = <&vcc1v2_ufs_vccq_s0>;` 任意: UFS VCCQ の供給。

8. `vccq2-supply = <&vcc1v8_ufs_vccq2_s0>;` の任意: UFS VCCQ2 の供給。

9. `freq-table-hz = <50000000 250000000>, <0 0>, <0 0>, <0 0>;` 任意: UFS DVFS クロック範囲を設定します。各配列要素は、dtsi の UFS ノードによって参照される時計の順番で、最小限と最大クロックを定義します。I/O なし、クロックは最小限に落ち、伝送前に最大に上昇します。ダイナミックな調整を必要としないクロックでは、最小値と最大値の両方を 0 に設定します。

## 3. メニュー設定 {#3-menuconfig-configuration}

次のオプションを有効にします。

```text
CONFIG_SCSI_UFSHCD=y
CONFIG_SCSI_UFS_BSG=y
CONFIG_SCSI_UFS_HWMON=y
CONFIG_SCSI_UFSHCD_PLATFORM=y
CONFIG_SCSI_UFS_ROCKCHIP=y
```

## 4. . UFS の U ボット サポート {#4-u-boot-support-for-ufs}

ソースSDKはデフォルトでUFSをサポートしています。 UFSサポートを直接コンパイルします。

### 4.1 DTSの変更 {#41-dts-changes}

ノード構成はカーネルにマッチします。U-Boot用のrk3576-u-boot.dtsiで有効にします。

```text
&ufs {
    u-boot,dm-spl;
    status = "okay";
};
```

### 4.2 設定設定 {#42-config-configuration}

UFSはSCSIプロトコルのサポートが必要です。SCSIをそれに応じて設定します。

```text
CONFIG_SPL_UFS_SUPPORT=y
CONFIG_CMD_UFS=y
CONFIG_UFS=y
CONFIG_ROCKCHIP_UFS=y
CONFIG_SCSI=y
CONFIG_DM_SCSI=y
```

### 4.3 UFS MPHYの電力検出 {#43-ufs-mphy-power-detection}

UFS MPHY にアクセスすると、システムがハングすることなくレジスタが登録されます。 UFS の初期化前に、usbplug と uboot チェック MPHY パワー。 この検出は、以前の UFS デバイスと互換性がないため、uboot は以下のようにパッチに示すように、無効にするオプションを提供します。

```text
diff --git a/configs/rk3576-usbplug.config b/configs/rk3576-usbplug.config
index 822967e7cf5..26cfa5956fe 100644
--- a/configs/rk3576-usbplug.config
+++ b/configs/rk3576-usbplug.config
@@ -101,3 +101,4 @@ CONFIG_SCSI=y
 CONFIG_CMD_UFS=y
 CONFIG_ROCKCHIP_UFS=y
 CONFIG_CMD_SCSI=y
+CONFIG_ROCKCHIP_UFS_DISABLED_LINKUP_TEST=y
diff --git a/configs/rk3576_defconfig b/configs/rk3576_defconfig
index 3ec1fdefe00..15d0451ddc9 100644
--- a/configs/rk3576_defconfig
+++ b/configs/rk3576_defconfig
@@ -223,3 +223,4 @@ CONFIG_RK_AVB_LIBAVB_USER=y
 CONFIG_OPTEE_CLIENT=y
 CONFIG_OPTEE_V2=y
 CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y
+CONFIG_ROCKCHIP_UFS_DISABLED_LINKUP_TEST=y
```

変更後のusbplugとubootを再構築:

```text
#echo 编译usbplug
./make.sh rk3576-usbplug
#echo 拷⻉usbplug.bin到rkbin替换对应⽂件，下⾯⽂件名只是参考
cp usbplug.bin ../rkbin/bin/rk35/rk3576_usbplug_v1.02.bin
#重新编译uboot和loader
./make.sh rk3576
```

## 5. .. UFS LUNのカスタム化 {#5-ufs-lun-customization}

UFS を使用する前に LUN を設定します。デフォルト SDK は、次の 4 つの LUN を構成します。

| 会員ID | 名前 | サイズ | FLASHモード | BOOTサポート | 目的 |
| --- | --- | --- | --- | --- | --- |
| 0 | ユーザ(sda) | 総容量 − 48MB | XLC | いいえ | システムファームウェアとユーザーデータ |
| 1 | boot0 (sdb) の | 4MB | SLC | はい | 積込み機の貯蔵 |
| 2 | boot1 (sdc) の起動 | 4MB | SLC | はい | バックアップローダー |
| 3 | データの(sdd) | 8MB | SLC | いいえ | ユーザー定義の使用 |

デフォルトが不適切であれば、uboot 関数 ufs_lu_configuration で LUN の設定を変更します。その後、以下のように usbplug を再ビルドします。

```text
#echo 编译usbplug
./make.sh rk3576-usbplug
#echo 拷⻉usbplug.bin到rkbin替换对应⽂件，下⾯⽂件名只是参考
cp usbplug.bin ../rkbin/bin/rk35/rk3576_usbplug_v1.02.bin
#重新编译uboot和loader
./make.sh rk3576
```

## 6. .. ベンダーストレージサポート {#6-vendor-storage-support}

### 6.1 Uboot {#61-uboot}

Ubootは、制限なしでデフォルトでベンダーストレージをサポートしています。

### 6.2 カーネル {#62-kernel}

カーネル UFS ドライバーは Vendor ストレージをサポートしていませんが、カーネルステージ中にドライバが読み込まれる必要があります。 「ram-vendor-storage」ノードを定義し、DTS でメモリを予約します。 uboot はカーネルドライバが消費するデータを渡します。

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3576-android.dtsi b/arch/arm64/boot/dts/rockchip/rk3576-android.dtsi
index 4e6574156dc0..b4ec015c2638 100644
--- a/arch/arm64/boot/dts/rockchip/rk3576-android.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3576-android.dtsi
@@ -55,6 +55,17 @@ ramoops: ramoops@40110000 {
                        ftrace-size = <0x00000>;
                        record-size = <0x14000>;
                };
+
+               vendor_storage_rm: vendor-storage-rm@00000000 {
+                       compatible = "rockchip,vendor-storage-rm";
+                       reg = <0x0 0x0 0x0 0x0>;
+               };
+       };
+
+       vendor_storage: vendor-storage {
+               compatible = "rockchip,ram-vendor-storage";
+               memory-region = <&vendor_storage_rm>;
+               status = "okay";
        };
 };
```

アプリケーションレベルのベンダーストレージの読み込み/書き込みについては、Android hardware/rockchip/libvendor_storage/vendor_storage_test.cを参照してください。カーネルの書き込みには、アプリケーションレイヤープロキシが必要です。これは面倒です。カーネルの書き込みインターフェイスはメモリのみを記述し、UFSにデータを主張しません。

## 7. . UFSインターフェイス性能 {#7-ufs-interface-performance}

ソースは、512GB UFS 3.1デバイスで、追加のファイルシステムや暗号化/復号化オーバーヘッドなしで、SDA上で直接FIOを使用します。 下記の結果は、ArmSoM測定ではなく、ベンダーの例です。

### 7.1 シーケンシャル書き込み {#71-sequential-write}

コマンドをテスト:

```text
/data/fio -filename=/dev/block/sda -direct=1 -iodepth 32 -thread -rw=write  -bs=1024k -size=1G -numjobs=8 -runtime=180 -group_reporting -name=seq_100write_1024k
```

源のテストの結果:

```text
seq_100write_1024k: (g=0): rw=write, bs=(R) 1024KiB-1024KiB, (W) 1024KiB-1024KiB,
(T) 1024KiB-1024KiB, ioengine=psync, iodepth=32
...
fio-2.20
Starting 8 threads
Jobs: 7 (f=1): [W(1),f(3),_(1),f(3)][100.0%][r=0KiB/s,w=966MiB/s][r=0,w=965 IOPS]
[eta 00m:00s]
seq_100read_1024k: (groupid=0, jobs=8): err= 0: pid=2389: Wed Jun 26 16:34:04
2024
  write: IOPS=946, BW=947MiB/s (993MB/s)(8192MiB/8652msec)
    clat (msec): min=3, max=32, avg= 8.25, stdev= 2.53
     lat (msec): min=3, max=32, avg= 8.42, stdev= 2.53
    clat percentiles (usec):
     |  1.00th=[ 7072],  5.00th=[ 7136], 10.00th=[ 7200], 20.00th=[ 7264],
     | 30.00th=[ 7264], 40.00th=[ 7264], 50.00th=[ 7264], 60.00th=[ 7328],
     | 70.00th=[ 7392], 80.00th=[ 9536], 90.00th=[ 9920], 95.00th=[14400],
     | 99.00th=[14912], 99.50th=[25728], 99.90th=[29824], 99.95th=[32384],
     | 99.99th=[32384]
   bw (  KiB/s): min=89495, max=126959, per=0.01%, avg=121531.16, stdev=7781.67
    lat (msec) : 4=0.02%, 10=90.32%, 20=9.12%, 50=0.54%
  cpu          : usr=2.04%, sys=5.14%, ctx=16467, majf=0, minf=0
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwt: total=0,8192,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=32

Run status group 0 (all jobs):
  WRITE: bw=947MiB/s (993MB/s), 947MiB/s-947MiB/s (993MB/s-993MB/s), io=8192MiB
(8590MB), run=8652-8652msec

Disk stats (read/write):
  sda: ios=0/16382, merge=0/0, ticks=0/126485, in_queue=126485, util=98.29%
```

### 7.2 シーケンシャル読み取り {#72-sequential-read}

コマンドをテスト:

```text
/data/fio -filename=/dev/block/sda -direct=1 -iodepth 32 -thread -rw=read  -bs=1024k -size=1G -numjobs=8 -runtime=180 -group_reporting -name=seq_100read_1024k
```

源のテストの結果:

```text
seq_100read_1024k: (g=0): rw=read, bs=(R) 1024KiB-1024KiB, (W) 1024KiB-1024KiB,
(T) 1024KiB-1024KiB, ioengine=psync, iodepth=32
...
fio-2.20
Starting 8 threads
Jobs: 8 (f=8): [R(8)][100.0%][r=1020MiB/s,w=0KiB/s][r=1020,w=0 IOPS][eta 00m:00s]
seq_100read_1024k: (groupid=0, jobs=8): err= 0: pid=2368: Wed Jun 26 16:31:59
2024
   read: IOPS=1001, BW=1002MiB/s (1050MB/s)(8192MiB/8177msec)
    clat (msec): min=5, max=32, avg= 7.96, stdev= 1.69
     lat (msec): min=5, max=33, avg= 7.96, stdev= 1.69
    clat percentiles (usec):
     |  1.00th=[ 7584],  5.00th=[ 7712], 10.00th=[ 7712], 20.00th=[ 7776],
     | 30.00th=[ 7840], 40.00th=[ 7840], 50.00th=[ 7840], 60.00th=[ 7840],
     | 70.00th=[ 7840], 80.00th=[ 7904], 90.00th=[ 7968], 95.00th=[ 7968],
     | 99.00th=[ 8160], 99.50th=[20096], 99.90th=[33024], 99.95th=[33024],
     | 99.99th=[33024]
   bw (  KiB/s): min=96256, max=132395, per=0.01%, avg=128637.07, stdev=8204.70
    lat (msec) : 10=99.44%, 20=0.06%, 50=0.50%
  cpu          : usr=0.38%, sys=3.85%, ctx=24282, majf=0, minf=2048
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwt: total=8192,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=32

Run status group 0 (all jobs):
   READ: bw=1002MiB/s (1050MB/s), 1002MiB/s-1002MiB/s (1050MB/s-1050MB/s),
io=8192MiB (8590MB), run=8177-8177msec

Disk stats (read/write):
  sda: ios=16384/0, merge=0/0, ticks=119146/0, in_queue=119145, util=98.96%
```

### 7.3 ランダム書き込み {#73-random-write}

コマンドをテスト:

```text
/data/fio -filename=/dev/block/sda -direct=1 -iodepth 32 -thread -rw=randwrite  -bs=4k -size=1G -numjobs=8 -runtime=180 -group_reporting -name=rand_100write_4k
```

源のテストの結果:

```text
rand_100write_4k: (g=0): rw=randwrite, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T)
4096B-4096B, ioengine=psync, iodepth=32
...
fio-2.20
Starting 8 threads
Jobs: 7 (f=7): [_(1),w(7)][100.0%][r=0KiB/s,w=270MiB/s][r=0,w=69.0k IOPS][eta
00m:00s]
seq_100read_1024k: (groupid=0, jobs=8): err= 0: pid=2402: Wed Jun 26 16:35:55
2024
  write: IOPS=55.2k, BW=215MiB/s (226MB/s)(8192MiB/38022msec)
    clat (usec): min=35, max=18933, avg=137.53, stdev=421.10
     lat (usec): min=36, max=18935, avg=138.68, stdev=421.21
    clat percentiles (usec):
     |  1.00th=[   49],  5.00th=[   56], 10.00th=[   61], 20.00th=[   68],
     | 30.00th=[   75], 40.00th=[   82], 50.00th=[   88], 60.00th=[   96],
     | 70.00th=[  108], 80.00th=[  127], 90.00th=[  183], 95.00th=[  278],
     | 99.00th=[  532], 99.50th=[  796], 99.90th=[ 6688], 99.95th=[ 6944],
     | 99.99th=[11584]
   bw (  KiB/s): min=22220, max=39863, per=0.01%, avg=27702.29, stdev=2097.44
    lat (usec) : 50=1.25%, 100=62.00%, 250=30.71%, 500=4.86%, 750=0.66%
    lat (usec) : 1000=0.07%
    lat (msec) : 2=0.03%, 4=0.01%, 10=0.40%, 20=0.02%
  cpu          : usr=3.73%, sys=13.05%, ctx=3190681, majf=0, minf=0
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwt: total=0,2097152,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=32

Run status group 0 (all jobs):
  WRITE: bw=215MiB/s (226MB/s), 215MiB/s-215MiB/s (226MB/s-226MB/s), io=8192MiB
(8590MB), run=38022-38022msec

Disk stats (read/write):
  sda: ios=0/2096660, merge=0/13, ticks=0/180540, in_queue=180540, util=99.93%
```

### 7.4 ランダム読み込み {#74-random-read}

コマンドをテスト:

```text
/data/fio -filename=/dev/block/sda -direct=1 -iodepth 32 -thread -rw=randread  -bs=4k -size=1G -numjobs=8 -runtime=180 -group_reporting -name=rand_100read_4k
```

源のテストの結果:

```text
rand_100read_4k: (g=0): rw=randread, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T)
4096B-4096B, ioengine=psync, iodepth=32
...
fio-2.20
Starting 8 threads
[ 1393.016346][  T542] healthd: battery l=50 v=3300 t=2.6 h=2 st=3 c=-1600 fc=100
chg=au
Jobs: 8 (f=8): [r(8)][100.0%][r=223MiB/s,w=0KiB/s][r=56.0k,w=0 IOPS][eta 00m:00s]
seq_100read_1024k: (groupid=0, jobs=8): err= 0: pid=2412: Wed Jun 26 16:37:30
2024
   read: IOPS=57.5k, BW=224MiB/s (235MB/s)(8192MiB/36499msec)
    clat (usec): min=60, max=2949, avg=133.28, stdev=34.67
     lat (usec): min=61, max=2949, avg=133.69, stdev=34.78
    clat percentiles (usec):
     |  1.00th=[   95],  5.00th=[   99], 10.00th=[  103], 20.00th=[  108],
     | 30.00th=[  113], 40.00th=[  118], 50.00th=[  124], 60.00th=[  131],
     | 70.00th=[  141], 80.00th=[  153], 90.00th=[  173], 95.00th=[  197],
     | 99.00th=[  262], 99.50th=[  294], 99.90th=[  374], 99.95th=[  418],
     | 99.99th=[  580]
   bw (  KiB/s): min=27040, max=29907, per=0.01%, avg=28834.42, stdev=390.23
    lat (usec) : 100=5.06%, 250=93.56%, 500=1.36%, 750=0.02%, 1000=0.01%
    lat (msec) : 2=0.01%, 4=0.01%
  cpu          : usr=3.61%, sys=13.20%, ctx=3825319, majf=0, minf=8
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwt: total=2097152,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=32

Run status group 0 (all jobs):
   READ: bw=224MiB/s (235MB/s), 224MiB/s-224MiB/s (235MB/s-235MB/s), io=8192MiB
(8590MB), run=36499-36499msec

Disk stats (read/write):
  sda: ios=2088272/0, merge=16/0, ticks=222685/0, in_queue=222685, util=99.91%
```

## 8. . UFSデバイス情報と操作 {#8-ufs-device-information-and-operations}

Linux カーネルプラットフォームでは、UFS デバイスを照会し、操作するために ufs-utils を使用します。 一般的なコマンドは続きます。

1. デバイスヘルスを問い合わせる

```text
ufs-utils  desc -t 9 -p /dev/bsg/ufs-bsg0  #Linux平台
ufs-utils  desc -t 9 -p /dev/ufs-bsg0      #Android平台
Device Health Descriptor: [Byte offset 0x0]: bLength = 0x25
Device Health Descriptor: [Byte offset 0x1]: bDescriptorType = 0x9
Device Health Descriptor: [Byte offset 0x2]: bPreEOLInfo = 0x1
Device Health Descriptor: [Byte offset 0x3]: bDeviceLifeTimeEstA = 0x1
Device Health Descriptor: [Byte offset 0x4]: bDeviceLifeTimeEstB = 0x1

bPreEOLInfo：
Pre End of Life Information
00h: Not defined
01h: Normal
02h: Warning. Consumed 80% of reserved blocks.
03h: Critical. Consumed 90% of reserved blocks.
Others: Reserved

bDeviceLifeTimeEstA
bDeviceLifeTimeEstB：
provides an indication of the device life time  based on the amount of performed
program/erase cycles
00h: Information not available
01h: 0% - 10% device life time used
02h: 10% - 20% device life time used
03h: 20% - 30% device life time used
04h: 30% - 40% device life time used
05h: 40% - 50% device life time used
06h: 50% - 60% device life time used
07h: 60% - 70% device life time used
08h: 70% - 80% device life time used
09h: 80% - 90% device life time used
0Ah: 90% - 100% device life time used
0Bh: Exceeded its maximum estimated device life time
Others: Reserved
```

2. 現在のプロトコルバージョン、速度、レーン数をクエリします。

```text
#查询当前双⽅运⾏的协议版本：
ufs-utils  desc -t 9 -p /dev/bsg/ufs-bsg0  #Linux平台
ufs-utils  desc -t 9 -p /dev/ufs-bsg0      #Android平台

#查询链接状态
ufs-utils uic -t 1 -a -p /dev/bsg/ufs-bsg0 #Linux平台
ufs-utils uic -t 1 -a -p /dev/ufs-bsg0     #Android平台

1. 速度(HS Gear接⼝速度请查看附录)：
Gear: 1：Gear1  2:Gear2  3:Gear3  4:Gear4
HSSeries: 1: rate A  2: rate B
[0x1568]PA_TxGear                : local = 0x00000001, peer = 0x00000001
[0x1583]PA_RxGear                : local = 0x00000001, peer = 0x00000001
[0x156a]PA_HSSeries              : local = 0x00000002, peer = 0x00000002

2. Lane数量：
双⽅可以提供的物理层lane数量
[0x1520]PA_AvailTxDataLanes      : local = 0x00000002, peer = 0x00000002
[0x1540]PA_AvailRxDataLanes      : local = 0x00000002, peer = 0x00000002
双⽅实际物理层链接上的lane数量
[0x1561]PA_ConnectedTxDataLanes  : local = 0x00000002, peer = 0x00000002
[0x1581]PA_ConnectedRxDataLanes  : local = 0x00000002, peer = 0x00000002
双⽅实际通信使⽤到的lane数量
[0x1560]PA_ActiveTxDataLanes     : local = 0x00000001, peer = 0x00000001
[0x1580]PA_ActiveRxDataLanes     : local = 0x00000001, peer = 0x00000001

如果双⽅物理层链接上lane数量⼩于双⽅可以提供的物理层lane数量，则说明信号不佳导致有lane训练失
败，或者实际硬件只接了⼀个lane。
如果双⽅实际通信使⽤的lane数量⼩于双⽅实际物理层链接上的lane数量，说明配置信息被修改过，可以是
ufs驱动修改pwr_info或者通过ufs-utils修改。
```

これらのクエリでは、ギア1/2/3/4はGear1/Gear2/Gear3、およびHSSeries 1/2を意味します。 A /レートB. PA_AvailTxDataLanes/PA_AvailRxDataLanesは物理的に利用可能な車線です。 PA_ConnectedTxDataLanes/PA_ConnectedRxDataLanesは接続車線です。 PA_ActiveTxDataLanes/PA_ActiveRxDataLanesは実際の通信に使用される車線です。 利用可能な車線よりも接続された羽根は、ワイヤーで1レーンのみの信号やハードウェアからの故障したトレーニングを示しています。 接続された車線よりもアクティブに羽根は、UFSドライバpwr_infoまたはufs-utilsを介して、変更された構成を示します。

## 9. . 共通の問題 {#9-common-issues}

### 9.1 ブートはファームウェアのアップグレード後に失敗します: GPT エラー {#91-boot-fails-after-firmware-upgrade-gpt-error}

UFSは4Kブロックを使用するので、GPTは4Kブロックサイズで生成する必要があります。以下のバージョンにツールを更新します。

```text
RKDevTool_v3.28_for_window

FactoryTool_v1.88

upgrade_tool_v2.30_for_linux
```

### 9.2 ブートは、シリアル出力なしでアップグレード後に失敗します {#92-boot-fails-after-upgrade-without-serial-output}

"BOOT MODE CONFIG" が間違っている: UFS 起動を選択するためにその名の回路図テーブルを使用します。 サポートされていない UFS デバイスは別の原因です。別のモデルの新しいデバイスを試してください。

### 9.3 カーネル老化テスト中のエラー統計 {#93-error-statistics-during-kernel-aging-tests}

```text
bash-5.2# cat /sys/kernel/debug/ufshcd/2a2d0000.ufs/stats
PHY Adapter Layer errors (except LINERESET): 0  #UECPA类型
Data Link Layer errors: 0                       #UECDL类型
Network Layer errors: 0                         #UECN类型
Transport Layer errors: 0                       #UECT类型
Generic DME errors: 0                           #UECDME类型
Auto-hibernate errors: 0                        #UHES和UHXS类型
IS Fatal errors (CEFES, SBFES, HCFES, DFES): 0
DME Link Startup errors: 0                      #DME link startup错误
PM Resume errors: 0                             #唤醒失败
PM Suspend errors : 0                           #待机失败
Logical Unit Resets: 1                          #复位设备次数，开机、休眠唤醒、出错处理
均会增加
Host Resets: 0                                  #复位控制器重新初始化次数，出错会增加
SCSI command aborts: 0                          #SCSI命令通信出错次数
```

### 9.4 カーネルは起動後にパーティションをマウントできません {#94-kernel-cannot-mount-partitions-after-boot}

```text
[    3.220417]  sda: sda1 sda2 sda3 sda4 sda5 sda6 sda7 sda8 sda9
[    3.221108] sd 0:0:0:0: [sda] Attached SCSI disk
[    3.467971] EXT4-fs (sda7): bad block size 1024
[    3.468341] EXT4-fs (sda7): bad block size 1024
[    3.468528] EXT4-fs (sda7): bad block size 1024
[    3.468733] FAT-fs (sda7): utf8 is not a recommended IO charset for FAT
filesystems, filesystem will be case sensitive!
[    3.468903] ISOFS: unsupported/invalid hardware sector size 4096
[    3.470737] EXT4-fs (sda7): bad block size 1024
[    3.471013] EXT4-fs (sda7): bad block size 1024
[    3.471260] EXT4-fs (sda7): bad block size 1024
[    3.471494] FAT-fs (sda7): utf8 is not a recommended IO charset for FAT
filesystems, filesystem will be case sensitive!
[    3.471659] ISOFS: unsupported/invalid hardware sector size 4096
[    3.472991] List of all partitions:
[    3.473009] 0100            4096 ram0
[    3.473014]  (driver?)
[    3.473035] 0800       124936192 sda
[    3.473039]  driver: sd
[    3.473050]   0801            8192 sda1 17b18c43-1d24-4484-8883-d0c618e42411
[    3.473054]
[    3.473065]   0802            8192 sda2 97c64638-8824-46d3-d83e-582a6a48d4fb
[    3.473070]
[    3.473080]   0803            4096 sda3 e6edc612-f94f-44b7-b9f1-1561474fafbb
[    3.473084]
[    3.473095]   0804           65536 sda4 d04a9010-9d09-4d47-96ba-3fa854d3c5c5
[    3.473099]
[    3.473110]   0805          131072 sda5 f2d9eb7f-2700-4ba8-9422-0e502db7c35c
[    3.473114]
[    3.473124]   0806           32768 sda6 1382357d-a655-48e7-f1da-99e05054ea34
[    3.473129]
[    3.473139]   0807        14680064 sda7 614e0000-0000-4b53-8000-1d28000054a9
[    3.473143]
[    3.473153]   0808          131072 sda8 d5f63744-ff57-4447-c9ee-b98e63e9b69b
[    3.473158]
[    3.473168]   0809       109871084 sda9 ec8c0d6e-d426-462e-bfc0-366c6e064804
[    3.473172]
[    3.473185] 0810            4096 sdb
[    3.473189]  driver: sd
[    3.473201] 0820            4096 sdc
[    3.473205]  driver: sd
[    3.473217] 0830            8192 sdd
```

誤ったファイルシステムブロックサイズを指定した画像ツール。上のログでは、UFSは1KBブロックで作られていましたが、UFSは4KBブロックのサポートが必要です。

### 9.5 U-BootがUFSを検出できない {#95-u-boot-fails-to-detect-ufs}

デュアルストレージブートでは、UFSの非プライマリでeMMC+UFSなどの、失敗した検出は、U-BootがDTBでUFSを無効にする原因となります。 カーネルは、UFS制御回路の初期化出力を示さない。 これは通常、UFSハードウェアの問題を示しています。 最初にデバイスがベンダーAVLにあることを確認し、マスクROMのアップグレードモードに暫定されています。 その後、参照回路から電源と周辺コンポーネントをチェックします。

```text
Timedout waiting for UIC response
Host controller enable failed
ufshcd_pltfrm_init() failed -5
FDT: UFS was not detected, disabling UFS.
```

## 日 時 エクステンション {#10-appendix}

### 10.1 ufs-utils の取得 {#101-obtaining-ufs-utils}

Redmineアクセスを取得したら、 [ソースリンク](https://redmine.rock-chips.com/documents/108)からufs-utilsをダウンロードしてください。 アクセスと可用性は、ここで検証されていません。

### 10.2 HSギヤ情報 {#102-hs-gear-information}

![HSギヤ: オリジナルの英語PDF](/docs/rockchip-ufs/assets/en-p017-figure-01.webp)

※HSギア:英語PDFオリジナル*

| HS-GEAR | レート Aシリーズ(f_ref 19.2/26/38.4 MHz) | レートBシリーズ(f_ref 19.2/38.4 MHz) | レートBシリーズ(f_ref 26 MHz) | レートAシリーズ(MIPI-M-PHY、f_ref 19.2/26/38.4 MHzから) | レートBシリーズ (3)(MIPI-M-PHY、f_ref 19.2/26/38.4 MHzから) | ユニット |
| --- | --- | --- | --- | --- | --- | --- |
| HS-GEAR1 | 1248 (2) | 1459.2 | 1456.0 | 1248 | 1457.6 | Mbps |
| HS-GEAR2 | 2496 | 2918.4 | 2912.0 | 2496 | 2915.2 | Mbps |
| HS-GEAR3 | 4992 | 5836.8 | 5824.0 | 4992 | 5830.4 | Mbps |
| HS-GEAR4 | 9984 | 11673.6 | 11648.0 | 9984 | 11660.8 | Mbps |

{% endraw %}
