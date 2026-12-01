---
title: RockchipのAndroid 11の最適化:ブート、パフォーマンス、メモリおよび分析
description: RockchipのAndroid 11の最適化:ブート、パフォーマンス、メモリおよび分析 — V1.0.0、アート、ZRAM、ブートチャート、Perfetto
excerpt: RockchipのAndroid 11の最適化:ブート、パフォーマンス、メモリおよび分析
translation_key: 242-rockchip-android11-optimization
slug: 242-rockchip-android11-optimization
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド11
- 最適化
- ART
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipのAndroid 11の最適化:ブート、パフォーマンス、メモリおよび分析

ArmSoMプラットフォームのリファレンス、中国RockchipAndroidプラットフォームの最適化ガイド1.0.0(ドキュメント290、10ページ)をフル保存します。 そのファイル名はAndroid 11を指していますが、例ではRK3399 Android 7.1/Linux 4.4、Linux 4.19、Android 8.1+とRK3568もカバーしています。 BSPパッチセットとして扱うことはできません。 中国語、ロシア語、ドイツ語の英語は、唯一の中国語源を翻訳します。 技術的な数字は含まないので、発明されていない。 ArmSoM や他のハードウェアがテストされていない。全てのタイミング、スコア、メモリの数値はソース例である。

## 適応性とソースの洞窟 {#applicability-and-source-caveats}

- 比較する英語版はありません。 カーネル、知事、DTS、init 構文、ART、SDK に対して、それぞれの履歴例をチェックします。ノードは別の BSP に存在しません。 パフォーマンスの制作において、AVB を無効にしたり SELinux を弱めることはありません。 ソースは、明示的にCTSの ftrace を維持する必要があります。 ドライバーを非同期ハードウェアのみ削除し、非同期の初期化と.koローディングは依存性/順序検証が必要です。
- より高いタッチブースト周波数と低 target_loads は、電力と熱に影響を与えます。 ペンタは、未回収メモリを消費します。小さなDDRで注意が必要です。 ソース単心ワーディングは、RK3399の大きい/LITTLEと対比してあいまいです。CPUポリシーのトポロジーを1つのクラスターが1つの物理的なコアを意味します。
- file_contexts/genfs_contextsはファイルシステム・ラベル付けのアプリケーパビリティを考慮せずに変更できません。 32ビットシステムは、アプリケーションABI、認証、製品要件を満たしている必要があります。
- PRODUCT_DEXPREOPT_SPEED_APPS と PRODUCT_SYSTEM_SERVER_APPS のコメントが速度を指定したまま、ART のプロイズ名はスピードプロファイルです。 これらのフィルタは、無声に装備されていない。 `TARGET_ARCH_VARIANT := armv8-2a`は保存されます。SDKが受け入れていることを確認してください。
- ソース例は4つすべてで、A/Bテストを制御しない。 ペンタテーブルは、Android版も変更します。 キングス1.9Gインストールの名誉は約1:44 to 1:31です。 DDR 3G / 630MHzとGoogleは、2000msから1100msまでの約1GBの最適化は、約1分後に320MBから450Mまで。 不足している方法論や保証された利点は発明されていません。
- コードは、元のコメント/コミットを保持します。2つのクロスページパッチが結合され、PDFのみのラインラップが修復されました。 `...`、`do_something`および`xxxxx`は、実行可能パッチを完成させないプレースホルダーを維持します。 ブートチャートブロック内の説明文が移動し、翻訳されました。 書き込み、システム変更、猿テストは行いません。

## 1. . Uブート {#1-u-boot}

未使用のUボット機能を削除して読み込み時間を削減します。 ソースは、要件に応じて、Loader/U-Bootシリアルロギングを無効化し、AVB検証も提案します。 U-Boot AVB の設定を有効にします。 検証を解除すると、検証済みのブート信託チェーンが弱くなります。これは、生産や認定デバイスに対する推奨事項ではありません。

```text
CONFIG_ANDROID_AVB=y
CONFIG_AVB_LIBAVB=y
CONFIG_AVB_LIBAVB_AB=y
CONFIG_AVB_LIBAVB_ATX=y
CONFIG_AVB_LIBAVB_USER=y
CONFIG_RK_AVB_LIBAVB_USER=y
```

## 2. . カーネル {#2-kernel}

### ブートタイムの最適化 {#boot-time-optimization}

#### 準備:カーネル起動を測定する {#preparation-measure-kernel-startup}

最初のカーネルログから起動します。

```text
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
```

カーネルの読み込みが完了したときに終了します。

```text
[    1.259604] Freeing unused kernel memory: 3136K
```

2つのログ間の間隔は、カーネル起動時間を近づけます。 `CONFIG_RK_CONSOLE_THREAD`はデフォルトで有効化され、シリアル出力の影響を削減するため、タイムスタンプは100%正確ではなく、広範囲に経過した時間を反映します。

#### ドライバーの初期化をそれぞれ測定 {#measure-each-drivers-initialization}

`initcall_debug`をブートラグに追加して、ドライバーのロードを測定します。 このRK3568パッチは診断出力を可能にします:

```text
+++ b/arch/arm64/boot/dts/rockchip/rk3568-android.dtsi
@@ -6,7 +6,7 @@

 / {
        chosen: chosen {
-               bootargs = "earlycon=uart8250,mmio32,0xfe660000 console=ttyFIQ0";
+               bootargs = "earlycon=uart8250,mmio32,0xfe660000 console=ttyFIQ0 initcall_debug loglevel=8";
        };
```

#### 遅いドライバーを見つけて最適化 {#find-and-optimize-slow-drivers}

ドライバーモジュールを削除する2つの方法:

1. カーネルの設定を無効にします。 カーネルデバッグ機能を含む、DTSノードなしでモジュールのみのオプションです。

2. DTS ノードを無効にします。 config の削除は、初期化時間だけでなく、異なるデバイスツリーを介して異なるハードウェアでカーネルの再利用を防ぐだけでなく、カーネルのサイズを削減します。 ハードウェアがモジュールを使わないなら、コンパイルから除外するのは適切です。 次のインコールログは、遅いドライバーを示しています。

```text
[    3.723183] initcall rknand_driver_init+0x0/0x40 returned -1 after 2261968 usecs
```

ナンドは2.2sを要します。 NAND が不要な場合は、`CONFIG_RK_NAND` を削除します。

```text
[    3.212658] ov5695 4-0036-1: Unexpected sensor id(000000),ret(-5)
[    3.213655] probe of 4-0036-1 returned 0 after 599822 usecs

... ...

[    3.052600] gc8034 4-0037: gc8034 read reg:0xf0 failed !
[    3.852833] gc8034 4-0037: gc8034 read reg:0xf1 failed !
[    3.852874] gc8034 4-0037: Unexpected sensor id(000000), ret(-6)
[    3.853169] probe of 4-0037 returned 0 after 1598844 usecs
```

ov5695 と gc8034 センサー ID は失敗します。 これらのセンサーが物理的に不在の場合、`CONFIG_VIDEO_GC8034` と `CONFIG_VIDEO_OV5695` を削除し、DTS ノードを無効化します。

```text
[    0.412736] calling  tracer_init_tracefs+0x0/0x1d4 @ 1
[    0.524499] initcall tracer_init_tracefs+0x0/0x1d4 returned 0 after 109063 usecs
```

`CONFIG_TRACING`対応 パフォーマンスデバッグをサポートし、画像サイズと初期化時間を増加させます。 ソースは、`CONFIG_FTRACE`と`CONFIG_TRACING`を出荷ビルドで削除し、他のモジュールの起動時間をさらに削減する可能性もあります。 ただし、CTS の警告は、CTS のユーザに対して優先されます。 Linux 4.19 は、削除後のビルドエラーを回避するために、このパッチを必要とします。

```text
diff --git a/drivers/staging/android/ion/ion_trace.h b/drivers/staging/android/ion/ion_trace.h
index 8233691a73eb..4ac3c3786448 100644
--- a/drivers/staging/android/ion/ion_trace.h
+++ b/drivers/staging/android/ion/ion_trace.h
@@ -14,6 +14,7 @@
 #include <linux/tracepoint.h>

 #ifndef __ION_PTR_TO_HASHVAL
+#ifdef CONFIG_FTRACE
 static unsigned int __ion_ptr_to_hash(const void *ptr)
 {
        unsigned long hashval;
@@ -24,6 +25,7 @@ static unsigned int __ion_ptr_to_hash(const void *ptr)
        /* The hashed value is only 32-bit */
        return (unsigned int)hashval;
 }
+#endif
```

警告: CTS ユーザーは、 ftrace を変更してはならない。 systraceや関連機能の防止、CTS障害の発生を防ぐため、削除します。

カーネルのトリムを実際のハードウェアに合わせ、オプションのモジュールの例を挙げます。 長いスタートアップで必要なモジュールについては、次の2つのアプローチを検討してください。

1. ドライバーの初期化をブロックせずに、高価な操作をLinux作業項目に動かします。

2. `.ko`モジュールとしてドライバをロードすることを検討してください。

### パフォーマンスの最適化 {#performance-optimization}

### タッチブースト {#touch-boost}

タッチ/マウスのアクティビティでCPU速度が向上します。 デフォルトは、電力と性能のバランスをとるための最大周波数を回避します。 レイテンシブなワークロードでは、ソースは関連する周波数を最大に上げることを示唆しています。このRK3399 Linux 4.4の例では、それを説明します。 サーマルとパワーの限界を最初にチェックします。

```text
diff --git a/drivers/cpufreq/cpufreq_interactive.c b/drivers/cpufreq/cpufreq_interactive.c
index 7a627216ac39..cad6026da0f5 100644
--- a/drivers/cpufreq/cpufreq_interactive.c
+++ b/drivers/cpufreq/cpufreq_interactive.c
@@ -1329,9 +1329,9 @@ static void rockchip_cpufreq_policy_init(struct cpufreq_policy *policy)
        if (policy->cpu == 0) {
                tunables->hispeed_freq = 1008000;
                tunables->touchboostpulse_duration_val = 500 * USEC_PER_MSEC;
-               tunables->touchboost_freq = 1200000;
+               tunables->touchboost_freq = 1416000;
        } else {
-               tunables->hispeed_freq = 816000;
+               tunables->hispeed_freq = 1800000;
        }

        index = (policy->cpu == 0) ? 0 : 1;
```

RK3399は、大きくて、LITTLEのコアを持っているので、例は2つの場所を変更します。 ソースのシングルコア/単一ポリシーケースの場合、このブランチを変更します。

```text
if (policy->cpu == 0)
```

変更をそのブランチ内で適用します。

### CPU target_loadsの {#cpu-target_loads}

選択した周波数の知事に加えて、Linuxは負荷で頻度をスケールします。 `target_loads` は、このノードで、このロードのしきい値を定義します。

```text
/sys/devices/system/cpu/cpufreq/policy0/interactive/target_loads
```

値が低いため、より高い周波数が到達しやすい。 記述されたデフォルトは90です:各頻度で、90%の負荷は増加を引き起こします。 パワーコストで、より低い値が応答性を有利にすることができます。 ほとんどの製品は両方必要です。そのため、複数の周波数ポイントの負荷ターゲットを設定してください。 次のRK3399 Android 7.1パッチは、このバランスを実証します。

```text
commit 0d73bc800b4fdd9a4b5d4a31d521e1e897b107e2
Author: Wenping Zhang <wenping.zhang@rock-chips.com>
Date:   Tue Dec 25 15:21:29 2018 +0800

    change the target_loads of cpu frequence policy for cpuB.

    previous target_loads is 65, which will cause cpu increase to
    high freqence when load is low, so we change the target_loads
    to make sure cpu will transmit to high frequence when cpu load
    is high and make sure cpu will stay in low frequence when load
    is low.

    Change-Id: I3c99039ac79d5915f1186994d7c2f58ffcbdd581
    Signed-off-by: Wenping Zhang <wenping.zhang@rock-chips.com>

diff --git a/init.tablet.rc b/init.tablet.rc
index faac269..8b535ec 100755
--- a/init.tablet.rc
+++ b/init.tablet.rc
@@ -19,7 +19,7 @@ on boot
     write /dev/cpuset/background/cpus 0
     write /dev/cpuset/system-background/cpus 0-3
     write /dev/cpuset/top-app/cpus 0-5
-    write /sys/devices/system/cpu/cpufreq/policy4/interactive/target_loads 65
+    write /sys/devices/system/cpu/cpufreq/policy4/interactive/target_loads "65 1008000:70 1200000:75 1416000:80 1608000:90"
     ioprio rt 4
service lan_bridge_on /system/bin/sh /system/bin/lan_bridge_on.sh
```

target_loads の詳細については、カーネルの `Documentation/cpu-freq/governors.txt` を参照してください。

## 3. . アンドロイド {#3-android}

### ブートタイムの最適化 {#boot-time-optimization-1}

`init.rc`は、デフォルトで起動時に固定CPU/DDRの周波数をサポートしています。 ソースは、顕著なスタートアップ改善を報告します。

追加アクションの場合は、`init.rc` に追加します。

```text
on early-init
    do_something

on property:sys.boot_completed=1
    do_some_resume
```

### I/Oの効率を改善して下さい {#improve-io-efficiency}

ブートは相当数の I/O を含みます。 読み方調整は、スループットとブート時間を改善することができます。 SDK の例では、`mmcblk2` と複数の重く読み込まれたパーティションを使用します。 実際のデバイスパーティションを確認し、アナログの変更を適用して、追加の重く読み込まれたパーティションを追加します。

```text
on late-fs
    # boot time fs tune
    write /sys/block/mmcblk2/queue/iostats 0
    write /sys/block/mmcblk2/queue/read_ahead_kb 2048
    write /sys/block/mmcblk2/queue/nr_requests 256
    write /sys/block/dm-0/queue/read_ahead_kb 2048

on property:sys.boot_completed=1
    # end boot time fs tune
    write /sys/block/mmcblk2/queue/read_ahead_kb 128
    write /sys/block/mmcblk2/queue/nr_requests 128
    write /sys/block/dm-0/queue/read_ahead_kb 128
    write /sys/block/mmcblk2/queue/iostats 1
```

DTS は EMMC の初期化の順序を結合できます:

```text
aliases {
    mmc0 = &sdmmc0;
    mmc1 = &sdmmc1;
    mmc2 = &sdhci;
    mmc3 = &sdmmc2;
};
```

#### 起動時に異常なサービス待ち時間をチェック {#check-for-abnormal-service-waits-during-boot}

ブートログでbootchartを関連付けます。 単一のスレッドで1つのタスクが実行されると、起動シーケンスをブロックするかを決定します。

### SELinuxポリシーの最適化 {#optimize-selinux-policy}

ソースは、file_contexts または genfs_contexts を介してラベル付けデバイスノードを記述し、次のようにそれらに対比します。 実際のアプリケーパビリティはファイルシステムやポリシーのコンテキストに依存します。それらは自由に変更できません。

1. file_contextsは正規表現のマッチングをサポートしていますが、ソースは遅くとも記述します。

2. genfs_contextsは正規表現をサポートせず、より高速に記述しています。 不要なワイルドカードマッチングを避け、ポリシー読み込み時間を削減できるgenfs_contextsを使用。

### パフォーマンスの最適化 {#performance-optimization-1}

### ペンタサービス {#pinner-service}

アンドロイド7.1以降は、繰り返しの動作/リロードを避けるために、メモリ内のモジュールを選択することもできます。 Rockchip Android 11 は、以下のモジュールを頻繁に使用しました。

```text
vendor/rockchip/common/apps:
RockchipPinnerService
```

このアプリは、オーバーレイモジュールです。ビルドは32ビットと64ビットシステムを自動的に区別します。 `device.mk` に追加することで有効にします。

```text
PRODUCT_PACKAGES += RockchipPinnerService
```

1. Android 10.0 以降では、この APK ソースに相談し、フレームワーク/ベースで `config.xml` を直接変更し、32ビット/ 64ビットファイルを選択します。

2. `lsof` を使用してライブラリの使用を調べます。 リファレンスライブラリは、system_server やその他のプロセスで広く利用されており、ピン留めが便利です。 ライブラリを視覚的に無駄にし、パフォーマンスを低下させる可能性がある。 ワークロードへの選択肢を調整します。

3. ピンニングはメモリを消費します。DDRが少ないデバイスで試すことを避けます。

4. ソースは、RAMが十分な場合、AnTuTuスコアが高く、それを考慮することを示唆しています。 下記の「RK3399」のPinnerServiceを有効にした後の比較。これは異なるAndroidバージョンを比較し、サービスの効果を分離しません。

| Android版 | AnTuTu スコア |
| --- | --- |
| アンドロイド10.0 | 約13ワット(130,000) |
| アンドロイド 11.0 | 約14.3w (143,000) |

#### ワークロード固有の最適化 {#workload-specific-optimization}

ソースの AOSP 参照を参照してください。: https://source.android.com/devices/bootloader/boot-image-profiles

警告: 1つのユーザーシナリオのみがデバイス起動とAPK実行を遅くする代わりに、プロファイルを変更することができます。

### 32ビットシステムを使用する {#use-a-32-bit-system}

ソースは、低容量または低周波数DDRデバイス上の32ビットのAndroidで全体的な応答性を報告します。 アプリケーションとプラットフォームの要件をチェックした後、`BoardConfig.mk`に追加します。

```text
TARGET_ARCH := arm
TARGET_ARCH_VARIANT := armv8-2a
TARGET_CPU_ABI := armeabi-v7a
TARGET_CPU_ABI2 := armeabi

TARGET_2ND_ARCH :=
TARGET_2ND_ARCH_VARIANT :=
TARGET_2ND_CPU_ABI :=
TARGET_2ND_CPU_ABI2 :=
TARGET_2ND_CPU_VARIANT :=
```

### Configure ARTのコンパイル {#configure-art-compilation}

ソースは、`speed-profile`を使用してコアアプリの一覧とプロファイルガイドのコンパイルを提案し、起動/実行時間パフォーマンスを改善します。 代わりに、リストされたアプリの`speed`フィルタを選択します。この区別を保ちましょう。 コメントは、コアアプリ、システムUIなどの居住用アプリを再起動後に別のプロファイルガイドの機会のみ取得し、それらのために常にAOTを使用することができる利点を記述します。 システムサーバのアプリもデフォルトで速度を上げます。

```text
# ⼀个应⽤列表，⽤于列出哪些应⽤已被确定为产品的核⼼应⽤。
# 添加后将使⽤ speed 编译过滤器对其进⾏编译。
# 注意，常驻应⽤（如 SystemUI）只有在下次系统重新启动时才有机会使⽤配置⽂件引导型编译。
# 因此对于产品来说，让这些应⽤始终采⽤ AOT 编译可能会更好。
PRODUCT_DEXPREOPT_SPEED_APPS += \
    Settings \
    Camera2 \
    ...

# 系统服务器加载的应⽤的列表。这些应⽤将默认使⽤ speed 编译过滤器进⾏编译
PRODUCT_SYSTEM_SERVER_APPS += \
    FilesGoogle \
    Settings \
    ...
```

ソース起動時間比較前に/有効化後、DDR 3G/630MHz:

| ファイルのGoogle | 開始時間:午前開始-S -W |
| --- | --- |
| PRODUCT_DEXPREOPT_SPEED_APPS は追加しません | 2000msの特長 |
| PRODUCT_DEXPREOPT_SPEED_APPS を追加しました | 1100msの特長 |

ソースは、PRODUCT_SYSTEM_SERVER_APPSが低周波数DDRデバイス上の32ビットシステムでより良い動作すると言う.

それ以外の場合、システムストレージの使用を明らかな利点なしに増加する可能性があります。

#### 手動コンパイルテスト {#manual-compilation-test}

```text
adb shell cmd package compile -m speed-profile -f com.android.settings
```

#### コンパイルスレッドとCPUの親和性 {#compilation-threads-and-cpu-affinity}

Android 11 以降、コンパイルオプションでは複数のコンパイラスレッドが選択した CPU セットで使用できます。

1. `dalvik.vm.boot-dex2oat-cpu-set`: 起動時にデックス2oatスレッド用のCPU。

2. `dalvik.vm.image-dex2oat-cpu-set`: 起動イメージをコンパイルしながら、デックス2oat用のCPU。

3. `dalvik.vm.dex2oat-cpu-set`: 起動後のデックス2oatスレッド用のCPU。

4. `dalvik.vm.dex2oat-threads`: 多読コンパイル. 事例:

```text
PRODUCT_PRODUCT_PROPERTIES += \
    dalvik.vm.dex2oat-cpu-set=0,1,2,3 \
    dalvik.vm.boot-dex2oat-threads=4 \
    dalvik.vm.dex2oat-threads=4
```

不要なCPUとI/Oのコンテンツを避けるために、選択したCPU数にデックス2oatスレッドの数を一致させます。

複数のスレッドは、特に大きなAPKのために、APKインストール速度を向上させることができます。 ソース比較:

| キングス名誉(1.9G) | 時間 adb は *.apk をインストールします。 |
| --- | --- |
| N/A | について 1:44 |
| 4 スレッド | 約1:31 |

## 4. . 低記憶装置最適化 {#4-low-memory-device-optimization}

1GB デバイスでは、ZRAM の活用と定期的にファイルのキャッシュと背景プロセスの匿名ページを返済します。 ソースは、一般的な1GB使用のための許容全体的なメモリレベルを報告します。 パッチアーカイブを下から入手し、そのREADMEに従ってそれを適用して下さい。

```text
RKDocs/android/patches/memory_optimization/MemoryReclaim_*.tar.gz
```

| 起動後のメモリと1つのアイドル分 | シェルダンプsys meminfo |
| --- | --- |
| N/A | 320MBの特長 |
| 最適化後 | 約450m |

アーカイブには、いくつかの機能トリミングが含まれています。実際の製品ニーズに合わせて調整します。

## 5. .. 解析ツール {#5-analysis-tools}

### ブートチャート {#bootchart}

bootchart は Linux の起動を解析し、各プロセスの開始時間と CPU/I/O アクティビティを収集し、イメージをレンダリングします。 アンドロイドは使用しても良いです。 コストの高いサービスとターゲットのブートタイム最適化を識別するために、次のコマンドで手動で有効にします。 ソースは CPU/ROM リソースの使用も参照します。

```text
adb shell 'touch /data/bootchart/enabled'
adb reboot
# 开机后，pull出相关数据⽂件
adb shell 'tar -czf /sdcard/bootchart.tgz /data/bootchart'
adb pull /sdcard/bootchart.tgz .
bootchart bootchart.tgz -o bootchart.png
```

コマンドは、サービスリソース使用のイメージを生成します。 SDKスクリプト`./system/extras/boottime_tools/bootanalyze/bootanalyze.py -h` を使用するか、`-b` を追加してブートチャートをキャプチャします。

### CPU/I/Oの優先度とスタートアップの発注を調節し、同時的なコンテンツを回避 {#adjust-cpuio-priority-and-startup-ordering-to-avoid-simultaneous-contention}

CPU と I/O の優先度を調整するために init.rc で `priority` と `ioprio` を使用します。 ソースの特権サービスの例は次のとおりです。これらの値は、ユニバーサルセーフなデフォルトではありません。

```text
service xxxxx /vendor/bin/hw/xxxx
    user root
    group root system
    priority -20
    ioprio rt 0
    writepid /dev/cpuset/foreground/tasks
```

### 記憶解析 {#memory-analysis}

Android 11 カーネルは、dmabuf 情報を収集して DMA メモリを分析することができます。

```text
cat /d/dma_buf/bufinfo
cat /d/dma_buf/bufprocs
```

SDK は、低記憶条件下で dmabuf 情報をキャプチャするサルオプションを追加します。 失敗が発生したときに、次のパッチを参考として使用し、猿を修正して有用な証拠をキャプチャします。

```text
development:
commit f82c5582bfc5f1fb9fcf46c9716e5f414bf89c84
Author: Bian Jin chen <kenjc.bian@rock-chips.com>
Date:   Fri Apr 2 16:20:38 2021 +0800

    Capture dmabuf info when the device is in low memory.

    Use: monkey ** --dump-dmabuf
    Example: monkey --throttle 200 --ignore-crashes \
            --ignore-timeouts --ignore-security-exceptions --dump-dmabuf -v -v 5000000

    Signed-off-by: Bian Jin chen <kenjc.bian@rock-chips.com>
    Change-Id: Ic0c0629158ef45db2cea4bbe30b9147cf4023363
```

### Perfetto でトレースをキャプチャ {#capture-traces-with-perfetto}

Android 9.0以降は、ファイルを取り引き、ブラウザで表示することで、デバイス側のトレースをサポートしました。

1. 開発者オプションでシステムトレースを有効にします。 必要に応じて、クイック設定タイルを表示して、通知シェードにキャプチャスイッチを追加します。

2. キャプチャ後、 adb でトレースファイルをプルします。

```text
adb pull data/local/traces .
```

3. https://ui.perfetto.dev/#!/ を開いた

4. キャプチャされたデータを調べるために、トレースファイルを開きます。

5. ソースのOpen withレガシーUIオプションは、古い形式のsystraceを表示します。 インターフェースの空き状況は2021ガイドと異なる場合があります。

[Rockchip](https://www.rock-chips.com/)・[ArmSoM](https://docs.armsom.org/)

{% endraw %}
