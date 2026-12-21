---
title: Rockchip EtherCAT IgH:リアルタイムカーネル、マスター開発、TTN、パフォーマンス
description: Rockchip EtherCAT IgH:リアルタイムカーネル、マスター開発、TTN、パフォーマンス — V1.0.3
excerpt: Rockchip EtherCAT IgH:リアルタイムカーネル、マスター開発、TTN、パフォーマンス
translation_key: 177-rockchip-linux-ethercat-igh
slug: 177-rockchip-linux-ethercat-igh
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: industrial
products: []
tags:
- ArmSoM
- Rockchip
- EtherCAT の特長
- TSN
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

中国のソースコメントの説明: STMMAC EtherCAT モジュールを有効にします。 CPU のスリープまたは CONFIG_ARM_PSCI_CPUIDLE を無効にします。例は CPU3 または CPU7 を隔離します。 gmac0 は、通常の Ethernet のままの Gmac1 で EtherCAT を使用できます。 実際のパスでツールチェーン、アーキテクチャ、カーネル間接およびインストールプレースホルダーを置き換える。実際の ifconfig 出力からmain_devices MACを入手してください。 パフォーマンスオプションでテストが有効になります。 PDOをサーボマニュアルに適応させ、未知のモーターではなく、app_runループはタイミング・ジッター・エクストリームを測定します。

# Rockchip EtherCAT IgH:リアルタイムカーネル、マスター開発、TTN、パフォーマンス

プラットホームの参照:CN/EN V1.0.3、RK-YH-YF-A18。 ソーススコープ: RK3588/Linux5.10; RK3576/Linux6.1; RK3568/Linux5.10 または4.19; RK3506/Linux6.1。 実際のArmSoM Ethernet、PHY、BSP、リアルタイムパッチを検証します。ハードウェアテストやユニバーサルサポートクレームはありません。 ZHは中国図を使用しています。EN/RU/DEの英数字。 性能値は、ArmSoM測定ではなく、ベンダーの例です。

ソースの曖昧さは保持されます:alias -p 0 0 0は、to1の変更としてアノテーションされます。 ec_stmmac.koは/userdata/にコピーされますが、insmodは/userdata/ethercat_out/を使用します。 ラインが完全なボディ/terminatorを欠いている間最終的なstmmac。 繰り返しのdiffヘッダーとプレースホルダーパスは、直接適用可能なパッチではなく保存されます。 [] 必須/<> オプションは、ソース条約です。 Preempt-RT のハード リアルタイムの保証は、ソースの説明だけである; 実際のシステムは最悪のケースレイテンシ検証が必要です。 モーター制御は、モーションリスクを伴います。例は実行されません。

[ArmSoM Docs](https://docs.armsom.org/)・[IgH EtherCAT](https://docs.etherlab.org/ethercat/1.5/doxygen/index.html)

## 1. . プロフィール {#1-overview}

IgH EtherCATは、Linuxシステム上で動作するように設計されたオープンソースのEtherCATマスターステーションです。 IgH EtherCAT マスターは、Linux のキャラクターデバイスを構築することで、EtherCAT スレーブデバイスと通信し、アプリケーションが EtherCAT マスターモジュールを文字デバイスからアクセスできるようにします。 IgH EtherCAT開発パッケージには、Linuxアプリケーションレベルで実行できるさまざまなコマンドを提供するEtherCATツールが含まれています。 これらのコマンドは、スレーブアドレスの設定、バス構成の表示、PDOデータの表示、SDOパラメータの読み書きなど、スレーブデバイスの直接アクセスと設定を可能にします。

![ソース図](/docs/rockchip-linux-ethercat-igh/assets/en-p005-figure-01.webp)

詳細は、IgHの公式サイト:IgH EtherCATドキュメントをご覧ください。

## 2. . EtherCAT IgHソフトウェア環境入門 {#2-introduction-to-ethercat-igh-software-environment}

EtherCAT は、カーネル、ドライバー、ユーザースペース、EtherCAT アプリケーションの 4 つの部分に一般的に分けられます。 コンパイル済みのビンファイルを提供します。

|  | コンパイル済みです。 | 含まれているファイル | 機能 |
| --- | --- | --- | --- |
| ドライバー | Y | phylink.ko, pcs-xpcs.ko, ec_master.ko, ec_stmmac.ko | リアルタイムのドライバーの環境を提供して下さい |
| ユーザスペース | Y | エーテルキャット、libethercat.so | ethercatはEtherCAT IgHのデバッグツールで、libethercat.soはユーザーレベルのアプリケーションのための呼び出しインターフェイスを提供します |
| EtherCAT アプリケーション | N | libmadht1505ba1.so、rk_test、等。 | 層層層のアプリケーション |

### 2.1 カーネル {#21-kernel}

EtherCAT IgHは、リアルタイムで高いパフォーマンスを要求し、Preempt-RTはリアルタイムのパフォーマンスを最適化するLinuxカーネルです。 標準Linuxカーネルと比較して、Preempt-RTには以下のような利点があります。

1. リアルタイムパフォーマンス: Preempt-RT は、より信頼性が高く、正確なリアルタイム性能を提供します。 厳格な時間要件に応じてタスクを実行できるように、リアルタイムスケジューリング戦略とメカニズムを採用し、産業オートメーションやロボット制御などの高い予測性と低レイテンシを必要とするアプリケーションに適しています。

2. リアルタイムのハード機能: Preempt-RT は、他のタスクや中断から干渉することなく、タスクが指定された時間枠内で完了していることを保証するために、ハードリアルタイム機能を持っています。 航空宇宙や医療機器などの厳しい時間制約を必要とする用途に不可欠です。

3. タスクスケジューリング: Preempt-RT は、優先ベースリアルタイムスケジューリングアルゴリズムなどのより効率的かつ最適化されたタスクスケジューリングアルゴリズムを使用して、優先性の高いタスクが低優先タスクの影響を受けずに、タイムリーな方法で応答し、完了することを確実にします。

4. 中断処理: 中断処理のために Preempt-RT が最適化され、より短い割込み応答時間と外部イベントへの反応が高速になりました。

5. カーネルタイマー: Preempt-RT は、より正確で構成可能なカーネルタイマーを提供し、マイクロ秒レベルのタイミング精度を非常に高い時間要件でアプリケーションに適したようにします。

6. リアルタイム拡張: Preempt-RT は、ユーザーが簡単に特定のアプリケーションの条件を満たすようにカーネルをカスタマイズし、拡張できるように、リアルタイムの拡張メカニズムを提供します。 概要では、標準Linuxカーネルと比較してリアルタイムのパフォーマンス、信頼性、精度でPreempt-RTのエクセルが優れており、高リアルタイムのパフォーマンス要件を持つアプリケーションで広く使用されています。 Rockchip は、SDK 付属の Preempt-RT パッチを提供します。

### 2.2 ユーザースペース {#22-user-space}

ユーザスペースは主に2つのファイル、エーテルキャット、libethercat.soから構成されます。 EtherCAT IgHデバッグツールで、ユーザレベルのインターフェイスを提供するEtherCAT IgHダイナミックライブラリです。 ユーザスペースについては、https://gitlab.com/etherlab.org/ethercat/-/tree/master? ref_type=heads の IgH ソースコードを参照し、コンパイル後、エーテルキャットバイナリファイル、libethercat.so 、いくつかの例などを生成する。 ユーザスペースコンポーネントは、EtherCAT IgH バイナリファイルと libethercat.so のコンパイル済み EtherCAT IgH バイナリファイルも使用できます。

| ユーザースペース | 機能 | 貯蔵のパス |
| --- | --- | --- |
| libethercat.so | EtherCAT規格の実装、アプリケーションへのインターフェイスを提供 | SDK/外部/rk_ethercat_release/ethercat_igh/lib/ |
| エーテルキャット | Ethercat は EtherCAT IgH デバッグツールです。 | SDK/外部/rk_ethercat_release/ethercat_igh/bin/ |

### 2.3 ドライバー {#23-driver}

ドライバーは主にec_master.koとRKによって最適化された複数のカーネルモジュールで構成されています。

| ドライバー | 詳細な機能 |
| --- | --- |
| ec_master.ko | ec_master.koは、EtherCAT Masterの機能をサポートするLinuxカーネルモジュールです。 このモジュールは、EtherCATバスの通信管理、マスターとスレーブステーション間のデータ交換と同期の実装を担当しています。 |
| ec_stmmac.ko | stmmacはRKによるネットワークインターフェイスの根本的なネットワーク・ドライバーです。 |
| pcs-xpcs.ko | EtherCAT ネットワークカードの機能をサポートするために使用されます。 |
| phylink.ko | 物理的なレイヤーとネットワークインタフェースのレイヤーとリンクの通信の管理、および物理媒体に関連する設定とステータス管理に使用されます。 |

### 2.4 EtherCAT IgHアプリケーション {#24-ethercat-igh-application}

EtherCAT IgHアプリケーションは、実際のサーボドライブに基づいて実装する必要があります。この部分は汎用ではありません。 RK が提供する参照例は、次のサポートコンポーネントを使用します。

| コンポーネント | 名前 |
| --- | --- |
| マスター | RK3588/RK3576/RK3568の開発板 |
| スレーブドライバ | パナソニック MADHT1505BA1 |
| サーボ モーター | パナソニック MDMS012S1U |
| 接続方法 | パワー&エンコーダケーブル |

## 3. . EtherCAT IgHソフトウェアのコンパイルと展開 {#3-ethercat-igh-software-compilation-and-deployment}

### 3.1 カーネル {#31-kernel}

#### 3.1.1 ステップ1: プレエントRTパッチを追加 {#311-step-one-add-preempt-rt-patch}

Preempt-RTカーネルのソリューションを選択し、参照文書に従ってパッチを追加します。SDK/docs/Patches/Real-Time-Performance/README.md

#### 3.1.2 ステップ2: カーネルの構成を対応可能 {#312-step-two-enable-corresponding-kernel-configuration}

 3.1.2.1 5.10カーネル(例としてRK3568をタスク)

```text
#修改内核配置 把stmmac驱动设置为模块编译
--- a/arch/arm64/configs/rockchip_linux_defconfig
+++ b/arch/arm64/configs/rockchip_linux_defconfig
@@ -202,7 +202,7 @@ CONFIG_R8168=y
 # CONFIG_NET_VENDOR_SILAN is not set
 # CONFIG_NET_VENDOR_SIS is not set
 # CONFIG_NET_VENDOR_SMSC is not set
-CONFIG_STMMAC_ETH=y
+CONFIG_STMMAC_ETH=m
 # CONFIG_NET_VENDOR_SUN is not set
 # CONFIG_NET_VENDOR_SYNOPSYS is not set
 # CONFIG_NET_VENDOR_TEHUTI is not set

#把cpu休眠关闭（这⾥也可以通过关闭CONFIG_ARM_PSCI_CPUIDLE来阻⽌cpu休眠）
--- a/arch/arm64/boot/dts/rockchip/rk3568.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3568.dtsi
index 778752440303..dba79303e34b 100644
--- a/arch/arm64/boot/dts/rockchip/rk3568.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3568.dtsi
@@ -74,7 +74,7 @@
                        enable-method = "psci";
                        clocks = <&scmi_clk 0>;
                        operating-points-v2 = <&cpu0_opp_table>;
-                       cpu-idle-states = <&CPU_SLEEP>;
+                       //cpu-idle-states = <&CPU_SLEEP>;
                        #cooling-cells = <2>;
                        dynamic-power-coefficient = <187>;
                };
@@ -86,7 +86,7 @@
                        enable-method = "psci";
                        clocks = <&scmi_clk 0>;
                        operating-points-v2 = <&cpu0_opp_table>;
-                       cpu-idle-states = <&CPU_SLEEP>;
+                       //cpu-idle-states = <&CPU_SLEEP>;
                };

                cpu2: cpu@200 {
@@ -96,7 +96,7 @@
                        enable-method = "psci";
                        clocks = <&scmi_clk 0>;
                        operating-points-v2 = <&cpu0_opp_table>;
-                       cpu-idle-states = <&CPU_SLEEP>;
+                       //cpu-idle-states = <&CPU_SLEEP>;
                };

                cpu3: cpu@300 {
@@ -106,7 +106,7 @@
                        enable-method = "psci";
                        clocks = <&scmi_clk 0>;
                        operating-points-v2 = <&cpu0_opp_table>;
-                       cpu-idle-states = <&CPU_SLEEP>;
+                       //cpu-idle-states = <&CPU_SLEEP>;
                };

                idle-states {

#隔离cpu核⼼
--- a/arch/arm64/boot/dts/rockchip/rk3568-linux.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3568-linux.dtsi
@@ -13,7 +13,7 @@
        };

        chosen: chosen {
-               bootargs = "earlycon=uart8250,mmio32,0xfe660000 console=ttyFIQ0 root=PARTUUID=614e0000-0000 rw rootwait";
+               bootargs = "earlycon=uart8250,mmio32,0xfe660000 console=ttyFIQ0 root=PARTUUID=614e0000-0000 isolcpus=3 nohz_full=3 rw rootwait";
        };

        fiq-debugger {
diff --git a/arch/arm64/configs/rockchip_linux_defconfig b/arch/arm64/configs/rockchip_linux_defconfig
index 1a342fe17a5d..1d3a939659b1 100644
--- a/arch/arm64/configs/rockchip_linux_defconfig
+++ b/arch/arm64/configs/rockchip_linux_defconfig
@@ -649,3 +649,4 @@ CONFIG_RCU_CPU_STALL_TIMEOUT=60
 CONFIG_FUNCTION_TRACER=y
 CONFIG_BLK_DEV_IO_TRACE=y
 CONFIG_LKDTM=y
+CONFIG_NO_HZ_FULL=y
```

 3.1.2.2 6.1 カーネル(例としてRK3576を呼び出します)

```text
#修改内核配置 把stmmac驱动设置为模块编译：
--- a/arch/arm64/configs/rockchip_linux_defconfig
+++ b/arch/arm64/configs/rockchip_linux_defconfig
@@ -197,7 +197,7 @@ CONFIG_R8168=y
 # CONFIG_NET_VENDOR_SILAN is not set
 # CONFIG_NET_VENDOR_SIS is not set
 # CONFIG_NET_VENDOR_SMSC is not set
-CONFIG_STMMAC_ETH=y
+CONFIG_STMMAC_ETH=m
 # CONFIG_NET_VENDOR_SUN is not set
 # CONFIG_NET_VENDOR_SYNOPSYS is not set
 # CONFIG_NET_VENDOR_TEHUTI is not set

 --- a/arch/arm64/configs/rockchip_rt.config
+++ b/arch/arm64/configs/rockchip_rt.config
@@ -22,3 +22,4 @@ CONFIG_JUMP_LABEL=y
 CONFIG_HZ_PERIODIC=y
 CONFIG_HZ_1000=y
 CONFIG_PREEMPT_RT=y
+# CONFIG_DEBUG_PREEMPT is not set

#隔离cpu
--- a/arch/arm64/boot/dts/rockchip/rk3576-linux.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3576-linux.dtsi
@@ -6,7 +6,7 @@

 / {
        chosen: chosen {
-               bootargs = "earlycon=uart8250,mmio32,0x2ad40000 console=ttyFIQ0 clk_gate.always_on=1 pm_domains.always_on=1 root=PARTUUID=614e0000-0000 rw rootwait rcupdate.rcu_expedited=1 rcu_nocbs=all";
+               bootargs = "earlycon=uart8250,mmio32,0x2ad40000 console=ttyFIQ0 clk_gate.always_on=1 pm_domains.always_on=1 root=PARTUUID=614e0000-0000 isolcpus=7 nohz_full=7 rw rootwait rcupdate.rcu_expedited=1 rcu_nocbs=all";
        };

        fiq_debugger: fiq-debugger {
```

 3.1.2.3 6.1 カーネル (RK3506)

```text
diff --git a/arch/arm/configs/rk3506_defconfig b/arch/arm/configs/rk3506_defconfig
index e6d3ba608a77..3029973ade8c 100644
--- a/arch/arm/configs/rk3506_defconfig
+++ b/arch/arm/configs/rk3506_defconfig
@@ -2,6 +2,7 @@
 CONFIG_KERNEL_XZ=y
 CONFIG_DEFAULT_HOSTNAME="localhost"
 CONFIG_SYSVIPC=y
+CONFIG_NO_HZ_FULL=y
 CONFIG_NO_HZ=y
 CONFIG_HIGH_RES_TIMERS=y
 CONFIG_PREEMPT=y
@@ -119,12 +120,13 @@ CONFIG_NETDEVICES=y
 # CONFIG_NET_VENDOR_SOLARFLARE is not set
 # CONFIG_NET_VENDOR_SMSC is not set
 # CONFIG_NET_VENDOR_SOCIONEXT is not set
-CONFIG_STMMAC_ETH=y
+CONFIG_STMMAC_ETH=m
 # CONFIG_DWMAC_GENERIC is not set
 # CONFIG_NET_VENDOR_SYNOPSYS is not set
 # CONFIG_NET_VENDOR_VIA is not set
 # CONFIG_NET_VENDOR_WIZNET is not set
 # CONFIG_NET_VENDOR_XILINX is not set
+CONFIG_PHYLIB=y
 CONFIG_MOTORCOMM_PHY=y
 CONFIG_PPP=y
 # CONFIG_WLAN is not set
```

 3.1.2.4 デュアルネットワークポートサポート

デバイスがデュアルGMACネットワークポートを統合し、EtherCATマスターと標準 Ethernetインターフェースとして構成する必要がある場合は、次の設定を呼び出すことができます。

```text
gmac0⽤于ethercat，gmac1⽤于默认以太⽹：
    gmac0: ethernet@fe2a0000 {
-       compatible = "rockchip,rk3568-gmac", "snps,dwmac-4.20a";
+       compatible = "rockchip,rk3568-gmac-ethercat", "snps,dwmac-4.20a";
        reg = <0x0 0xfe2a0000 0x0 0x10000>;
```

#### 3.1.3 ステップ3:リアルタイムカーネルをコンパイルする {#313-step-three-compile-the-real-time-kernel}

すると、rt-linux README.md に基づいてリアルタイムカーネルを生成します。

### 3.2 ユーザースペース {#32-user-space}

Linux 環境でソースコードをコンパイルする方法は次のとおりです。

```text
#进⼊源码⽬录
cd source

#指定编译链路径（编译链在SDK中有提供）
export PATH=SDK/prebuilts/gcc/linux-x86/(arch)/gcc-arm-10.3-2021.07-x86_64-(arch)-none-linux-gnu/bin:$PATH

#配置,指定内核⽬录，选择SDK下的kernel-6.1或者kernel-5.10，这⾥使⽤kernel-6.1。
./bootstrap
./configure --prefix=（编译后你需要存放的⽬录） --host=(arch)-none-linux-gnu --with-linux-dir=SDK/kernel-6.1 --enable-8139too=no --enable-stmmac=yes --enable-generic=no --enable-wildcards=yes

#编译
make -j8
make install systemdsystemunitdir=（编译后你需要存放的⽬录，和configure命令上的prefix下跟的参数需要⼀
直）

#部署，从你指定的输出⽬录中拷⻉⽂件到开发板上
cp libethercat.so*  /usr/lib/(开发板上)
cp ethercat  /usr/bin/(开发板上)
```

### 3.3 ドライバー {#33-driver}

```text
cp phylink.ko /userdata/(开发板上)  内核编译
cp pcs-xpcs.ko /userdata/(开发板上) 内核编译
cp ec_master.ko /userdata/(开发板上)
cp ec_stmmac.ko /userdata/(开发板上)

#加载驱动
insmod /userdata/phylink.ko
insmod /userdata/pcs-xpcs.ko
insmod /userdata/ec_master.ko main_devices=62:36:B8:01:5B:59（这个是你的⽹⼝的物理地址，可以通过
ifconfig命令查看，如果mac地址没有给对，ethercat ⽆法使⽤）
insmod /userdata/ethercat_out/ec_stmmac.ko

#调整soc为性能模式
echo performance | tee $(find /sys/ -name *governor)
```

注意: 正しく動作しない場合は、次のログがロード時に表示されます。

```text
[  585.900540] rk_gmac-dwmac fe1c0000.ethernet: stmmac_dvr_probe: ecdev: 0x0
[  585.927904] rk_gmac-dwmac fe1c0000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-0
[  585.931176] rk_gmac-dwmac fe1c0000.ethernet eth0: yt8521_config_init done, phy addr: 0,
chip mode = 0, polling mode = 2
[  585.933386] rk_gmac-dwmac fe1c0000.ethernet eth0: PHY [stmmac-1:00] driver [YT8521
Ethernet] (irq=POLL)
[  585.934039] dwmac4: Master AXI performs any burst length
[  585.934057] rk_gmac-dwmac fe1c0000.ethernet eth0: No Safety Features support found
[  585.934075] rk_gmac-dwmac fe1c0000.ethernet eth0: IEEE 1588-2008 Advanced Timestamp
supported
[  585.934469] rk_gmac-dwmac fe1c0000.ethernet eth0: registered PTP clock
[  585.938567] rk_gmac-dwmac fe1c0000.ethernet eth0: FPE workqueue start
```

macアドレスが間違っています。 macアドレスをご確認ください。

### 3.4 EtherCAT IgH アプリケーション {#34-ethercat-igh-application}

EtherCAT IgH アプリケーションは、特定のサーバーに基づいて記述する必要があります。ユーザスペースでコンパイルされたEtherCAT IgH ツールを使用して、サーボ ドライバーの構成情報を取得してから、アプリケーション コードの開発を完了します。 詳細は、下記「EtherCAT IgH Application Developer Guide」をご覧ください。

## 4. . EtherCAT IgH ツールの紹介 {#4-ethercat-igh-tools-introduction}

EtherCAT IgH ツールは、エーテルキャット --help コマンドでチェックできます。これらのツールは、マスターステーションに接続されたスレーブに関するさまざまな情報を表示できます。 これらのツールは、マスターステーションアプリケーションの開発を支援することができます。 以下は、一般的に使用されるコマンドとパラメータで、 [ ] が必須パラメーターであり、 < > はオプションのパラメーターです。

```text
#设置别名地址(下⾯的例⼦代表设置位置0的别名修改为1)
ethercat alias -p 0 0

#设置别名地址(下⾯的例⼦代表别名0的别名修改为1)
ethercat alias -a 0 1

#以c语⾔的形式输出pdo信息
ethercat cstruct

#输出识别到的从站
ethercat slaves
0  0(别名)):0（位置）  PREOP  +  MADHT1505BA1

#输出pdo信息
ethercat pdos
```

追加のツールについては、公式のドキュメントhttps://docs.etherlab.org/ethercat/1.5/doxyge n/index.htmlを参照してください。

## 5. .. EtherCAT IgH アプリケーション開発リファレンス {#5-ethercat-igh-application-development-reference}

開発ボードのマスターとスレーブステーションをパワーアップし、サーボモータをスレーブステーションに接続した後、開発ボードにドライバーをロードし、通信が正常かどうかを確認するには、次のコマンドを使用します。

```text
#输出识别到的从站
ethercat slaves

#如果通讯成功，就会显⽰出识别到的从站位置信息，别名和型号，如下：
0  0(别名)):0（位置）  PREOP  +  MADHT1505BA1

#输出pdo信息，这些pdo信息只是默认的，具体要根据需求，参考伺服驱动器⼿册来编写
ethercat pdos

#以c语⾔的形式输出pdo信息
ethercat cstruct
```

上記で取得した基本情報では、コードを参照できるシンプルなEtherCAT IgHアプリケーションを記述することができます。 ethercat_igh \例\ dc_user\main.c . . . エーテルキャットの指示書で得られたPDO情報を交換します。 el3102_pdo_entries とりあえず el4102_pdos シンプルな初期化を行うための公式例 主工程は以下の通りです。

![ソース図](/docs/rockchip-linux-ethercat-igh/assets/en-p015-figure-01.webp)

以下はRKによる自己開発デモの例です。RKの自己開発デモのトポロジー図は以下です。

![ソース図](/docs/rockchip-linux-ethercat-igh/assets/en-p016-figure-02.webp)

マスターステーションは、イーサネットケーブルを介して1つのMADHT1505BA1に接続され、MADHT1505BA1は、電源ケーブルとエンコーダケーブルを使用してドライブMADHT1505BA1に接続されたモーターで、別のMADHT1505BA1に接続されています。 RK自己開発デモのアプリケーションは、次の場所から入手できます。

```text
SDK/external/rk_ethercat_release/demo
```

独自のカスタマイズアプリケーションを書くための参考として使用できます。 また、上記モーターテストプログラムと組み合わせて使用できるモーター制御UI用のデモデザインもご用意しています。 詳しくは、下記をご覧ください。

```text
SDK/app/lvgl_demo/motor_demo
```

## 6. .. ツルツル {#6-tsn}

現在、TSN機能をサポートするRK3576/RK3588のみです。 ドライバーコードの送信ポイントには、次の投稿が含まれます。

```text
commit f6349faa5303de458a0b9dc23eba1baf5d3e2fd1 (HEAD -> last, origin/master, origin/HEAD)
Author: ZiHan Huang <zack.huang@rock-chips.com>
Date:   Tue Jul 22 16:37:07 2025 +0800

    Support dual network ports

    Change-Id: I719e2271d3417c1dc3ba95dca0b0207edfc47615
    Signed-off-by: ZiHan Huang <zack.huang@rock-chips.com>
```

関数のパスはキューでサポートされていないので、ドライブデバイスツリーファイル1でキューを開く必要があります。例:arch/arm64 / boot/dts/rockchip/rk3576 dtsi

```text
gmac0: ethernet@2a220000 {
    ...
    gmac0_mtl_rx_setup: rx-queues-config {
        snps,rx-queues-to-use = <2>;
        queue0 {};
        queue1 {};
    };

    gmac0_mtl_tx_setup: tx-queues-config {
        snps,tx-queues-to-use = <2>;
        queue0 {};
        queue1 {};
    };
};
```

上位層のアプリケーションへの変更については、以下を参照してください。ソースコードディレクトリ/ demo/ec_master_test_RK3568_MADHT1505BA1.c . . . それらの中で、TSN関数を実装するために、それぞれ2つのメソッド、est、tbsが選択できます。est: est_qopt 設定パラメータは、エントリは、送信キューのゲートリストを表します。 gate_mask =0x2 (バイナリ10), interparult=800000 は、この時に 1 が開いているキューと 0 が閉じられることを示します。, 期間の 800us , しばらく gate_mask =0x1(バイナリ01) 間隔=200000の場合、この時刻にキュー1が閉じられ、キュー0が開いていることを示します。 200us. cycle_time エントリの期間を表す、つまり、ゲートされたリストループが実行される時間です。 次の例では、 cycle_time は、 1ms. "base_time " は、最初のエントリが初めて実行されるときに時刻のポイントを示します。 enable=1 は、est 関数が有効になっていることを示します。上記のパラメーターは、実際のニーズに応じてユーザーによって設定できます。 それらの中で、 est_qopt.base_time = TIMESPEC2NS(wakeupTime) + est_qopt.cycle_time + 200000, どこ 200us エントリー[1].interval 先頭のデータパケット送信の時刻点が一致している必要があります。 200us スリープサイクルタイムの後、データパケットは定期的に送信され、 cycle_time ゲートリストに。

```text
 diff --git a/demo/ec_master_test_RK3568_MADHT1505BA1.c b/demo/ec_master_test_RK3568_MADHT1505BA1.c
index 5bd3cef..d2d5559 100644
--- a/demo/ec_master_test_RK3568_MADHT1505BA1.c
+++ b/demo/ec_master_test_RK3568_MADHT1505BA1.c
@@ -22,7 +22,7 @@
 // Application parameters
 // #define FREQUENCY 250
 #define FREQUENCY 1000
-#define CLOCK_TO_USE CLOCK_MONOTONIC
+#define CLOCK_TO_USE CLOCK_REALTIME
 #define MEASURE_TIMING  1
 #define TARGET_VELOCITY        1124000 /*target velocity*/
@@ -418,14 +418,30 @@ void cyclic_task_velocity_mode()
              latency_min_ns = 0, latency_max_ns = 0,
              period_min_ns = 0, period_max_ns = 0,
              exec_min_ns = 0, exec_max_ns = 0;
+
+    ec_est_sched_entry_t est_entries[2];
+    ec_est_qopt_offload_t est_qopt;

     period_max_ns = 0;
     period_min_ns = 0xffffffff;
     latency_max_ns = 0;
     latency_min_ns = 0xffffffff;
+
+    est_entries[0].gate_mask = 0x2;
+    est_entries[0].interval = 800000;
+    est_entries[1].gate_mask = 0x1;
+    est_entries[1].interval = 200000;
+    est_qopt.num_entries = 2;
+    est_qopt.enable = 1;
+    est_qopt.entries = est_entries;
+    est_qopt.cycle_time = TIMESPEC2NS(cycletime);

     clock_gettime(CLOCK_TO_USE, &lastStartTime);
     clock_gettime(CLOCK_TO_USE, &wakeupTime);
+
+    est_qopt.base_time = TIMESPEC2NS(wakeupTime) + est_qopt.cycle_time + 200000;
+    ecrt_master_set_est(master, &est_qopt);
+
     while(app_run) {
         wakeupTime = timespec_add(wakeupTime, cycletime);
         clock_nanosleep(CLOCK_TO_USE, TIMER_ABSTIME, &wakeupTime, NULL);
```

tbs: tbs_qopt 設定パラメータを使用します。 enable=1 は、tbs 関数が有効になっていることを示します。queue=1 は、キュー 1 の tbs が有効になっていることを示します。 キューは、ecrt_master_application_time で設定したアプリ時間に基づいて、対応する時刻の時点でデータパケットを送信します。 ecrt_master_application_time(マスター、TIMESPEC2NS(wakeupTime)+ 200000)は、200usが200usの後にデータパケットを送ることを指し、ユーザーは自分で設定することができます。 睡眠の各サイクルが定期的なデータパケット送信を実現するために、この時間を設定します。

```text
 diff --git a/demo/ec_master_test_RK3568_MADHT1505BA1.c b/demo/ec_master_test_RK3568_MADHT1505BA1.c
index 5bd3cef..46b3588 100644
--- a/demo/ec_master_test_RK3568_MADHT1505BA1.c
+++ b/demo/ec_master_test_RK3568_MADHT1505BA1.c
@@ -22,7 +22,7 @@
 // Application parameters
 // #define FREQUENCY 250
 #define FREQUENCY 1000
-#define CLOCK_TO_USE CLOCK_MONOTONIC
+#define CLOCK_TO_USE CLOCK_REALTIME
 #define MEASURE_TIMING  1
 #define TARGET_VELOCITY        1124000 /*target velocity*/
@@ -419,13 +419,21 @@ void cyclic_task_velocity_mode()
              period_min_ns = 0, period_max_ns = 0,
              exec_min_ns = 0, exec_max_ns = 0;

+    ec_tbs_qopt_offload_t tbs_qopt;
+
     period_max_ns = 0;
     period_min_ns = 0xffffffff;
     latency_max_ns = 0;
     latency_min_ns = 0xffffffff;
+
+    tbs_qopt.enable = 1;
+    tbs_qopt.queue = 1;

     clock_gettime(CLOCK_TO_USE, &lastStartTime);
     clock_gettime(CLOCK_TO_USE, &wakeupTime);
+
+    ecrt_master_set_tbs(master, &tbs_qopt);
+
     while(app_run) {
         wakeupTime = timespec_add(wakeupTime, cycletime);
         clock_nanosleep(CLOCK_TO_USE, TIMER_ABSTIME, &wakeupTime, NULL);
@@ -435,7 +443,7 @@ void cyclic_task_velocity_mode()
         // It is a good idea to use the target time (not the measured time) as
         // application time, because it is more stable.
         //
-        ecrt_master_application_time(master, TIMESPEC2NS(wakeupTime));
+        ecrt_master_application_time(master, TIMESPEC2NS(wakeupTime) + 200000);

         /*Receive process data*/
         ecrt_master_receive(master);
```

また、アプリケーションレイヤーはシステム時間とgmac ptp時間を同期させる必要があります。 ptp0 は gmac0 を表します。

```text
phc2sys -s /dev/ptp0 -c CLOCK_REALTIME -O 0
```

## 7. . パフォーマンス {#7-performance}

### 7.1 テスト方法 {#71-test-method}

サイクルで費やす最大値と最小値の計算を実装するコードSDK/external/rk_ethercat_release/demo/ec_master_test_RK3568_MADHT1505BA1.cのcyclic_task_velocity_mode関数を参照してください。

```text
static int clean_cycle = 0;//5 * 60 * FREQUENCY;
void cyclic_task_velocity_mode()
{
    static unsigned int timeout_error = 0;
    struct timespec wakeupTime, time;
    uint16_t    status;
    int8_t      opmode;
    int32_t     cur_velocity;
    bool        print = false;

    struct timespec startTime, endTime, lastStartTime = {};
    uint32_t period_ns = 0, exec_ns = 0, latency_ns = 0,
             latency_min_ns = 0, latency_max_ns = 0,
             period_min_ns = 0, period_max_ns = 0,
             exec_min_ns = 0, exec_max_ns = 0;

    period_max_ns = 0;
    period_min_ns = 0xffffffff;
    latency_max_ns = 0;
    latency_min_ns = 0xffffffff;

    clock_gettime(CLOCK_TO_USE, &lastStartTime);
    clock_gettime(CLOCK_TO_USE, &wakeupTime);
    while(app_run) {//这⾥会⼀直在循环
        wakeupTime = timespec_add(wakeupTime, cycletime);
        clock_nanosleep(CLOCK_TO_USE, TIMER_ABSTIME, &wakeupTime, NULL);

        // Write application time to master
        //
        // It is a good idea to use the target time (not the measured time) as
        // application time, because it is more stable.
        //
        ecrt_master_application_time(master, TIMESPEC2NS(wakeupTime));

        /*Receive process data*/
        ecrt_master_receive(master);
        ecrt_domain_process(domain);
        // check process data state (optional)
        check_domain_state();

        if (counter) {
            counter--;
        }else {
            counter = FREQUENCY;
            check_master_state();
            check_slave_config_states();
            /*Check process data state(optional)*/

            EC_WRITE_U16(domain_pd + control_word, 0x80);
            // EC_WRITE_U8(domain_pd + modes_of_operation, 9);
            /*Read inputs*/
            status = EC_READ_U16(domain_pd + status_word);
            opmode = EC_READ_U8(domain_pd + modes_of_operation_display);
            cur_velocity = EC_READ_S32(domain_pd + current_velocity);
            printf_debug("madht:  act velocity = %d ,  status = 0x%x, opmode = 0x%x\n",
cur_velocity,  status, opmode);
            if( (status & 0x004f) == 0x0040) {
                printf_debug("0x06\n");
                EC_WRITE_U16(domain_pd + control_word, 0x0006);
                EC_WRITE_U8(domain_pd + modes_of_operation, 9);
            }

            else if( (status & 0x006f) == 0x0021) {
                printf_debug("0x07\n");
                EC_WRITE_U16(domain_pd + control_word, 0x0007);
            }

            else if( (status & 0x006f) == 0x0023) {
                printf_debug("0x0f\n");
                EC_WRITE_U16(domain_pd + control_word, 0x000f);
                EC_WRITE_S32(domain_pd + target_velocity, TARGET_VELOCITY);
            }

            //operation enabled
            else if( (status & 0x006f) == 0x0027) {
                printf_debug("0x1f\n");
                EC_WRITE_U16(domain_pd + control_word, 0x001f);
            }
        }

        clock_gettime(CLOCK_TO_USE, &time);
        ecrt_master_sync_reference_clock_to(master, TIMESPEC2NS(time));
        ecrt_master_sync_slave_clocks(master);
        // send process data
        ecrt_domain_queue(domain);
        ecrt_master_send(master);

        clock_gettime(CLOCK_TO_USE, &startTime);
        latency_ns = DIFF_NS(wakeupTime, startTime);
        period_ns = DIFF_NS(lastStartTime, startTime);
        //exec_ns = DIFF_NS(lastStartTime, endTime);
    /* clean */
        if (clean_cycle >= (5 * 60 * 1000)) {
            clean_cycle = 0;
            period_max_ns = 0;
            period_min_ns = 0xffffffff;
            latency_max_ns = 0;
            latency_min_ns = 0xffffffff;
        }

//计算抖动最⼤最⼩值
        if (latency_ns > latency_max_ns) {
            latency_max_ns = latency_ns;
        }
        if (latency_ns < latency_min_ns) {
            latency_min_ns = latency_ns;
        }

        if (period_ns > period_max_ns) {
            period_max_ns = period_ns;
            print = true;
        }
        if (period_ns < period_min_ns) {
            period_min_ns = period_ns;
            print = true;
        }

        clean_cycle++;
        lastStartTime = startTime;
        // output timing stats
        if (print) {
            printf("period     %10u ... %10u\n",
                    period_min_ns, period_max_ns);
        //printf("exec       %10u ... %10u\n",
        //        exec_min_ns, exec_max_ns);
        printf("latency    %10u ... %10u\n",
                latency_min_ns, latency_max_ns);
        }
        print = false;
    }
}
```

サイクルを想定したのは、1msで、最大ジッタは、マスターステーションのリアルタイム性能を評価するために使用できる最小値の最大値です。 注意: TSN 関数は、ドライバーの tx 関数が終了し、直接返すと、ハードウェアキューの送信時間を制御することで実装されているため、この時点でデータパケットはすぐに送信されません。 そのため、TTN を使用する場合は、アプリケーションレイヤーがすぐに機能を送信した後にジッタ時間を計算する時間を取得すると、比較的大きなエラーが発生します。 ログに比較的正確なジッタを表示する必要がある場合は、次のパッチコードをデバイス/stmmac/stmmac_main-6.1- ethercat.cに追加する必要があります。 振動子を使用してtxenの波形が観察された場合、このパッチは必要でず、より正確になります。

```text
diff --git a/devices/stmmac/stmmac_main-6.1-ethercat.c b/devices/stmmac/stmmac_main-6.1-ethercat.c
index d04856a..904c1eb 100644
--- a/devices/stmmac/stmmac_main-6.1-ethercat.c
+++ b/devices/stmmac/stmmac_main-6.1-ethercat.c
@@ -4628,6 +4628,11 @@ static netdev_tx_t stmmac_xmit(struct sk_buff *skb, struct net_device *dev)
        if (!priv->ecdev)
                stmmac_tx_timer_arm(priv, queue);

+       if (priv->ecdev && skb->tstamp) {
+               if ((priv->plat->est && priv->plat->est->enable) || (tx_q->tbs & STMMAC_TBS_EN))
+                       while(((readl(priv->ioaddr + 0x0114) & GENMASK(18,17)) >> 17) != 0x3)
+       }
+
        return NETDEV_TX_OK;

 dma_map_err:
```

### 7.2 テストデータ {#72-test-data}

1ms 制御サイクル内では、各プラットフォームのパフォーマンスデータは以下の通りです。

| SOC | サイクル | ジッタ・ディレイ | ジッタ・ディレイ(TSN) |
| --- | --- | --- | --- |
| RockchipRK3588 | 1ms | 15us | 1us |
| RockchipRK3576 | 1ms | 30us | 1us |
| RockchipRK3568 | 1ms | 50us | N/A |
| RockchipRK3506 | 1ms | 100us | N/A |

{% endraw %}
