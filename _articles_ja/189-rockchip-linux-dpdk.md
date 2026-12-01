---
title: RockchipLinux DPDKの設定、テストおよびパケット転送
description: RockchipLinux DPDKの設定、テスト、パケット転送 — V1.0.0
excerpt: RockchipLinux DPDKの設定、テストおよびパケット転送
translation_key: 189-rockchip-linux-dpdk
slug: 189-rockchip-linux-dpdk
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinux DPDKの設定、テストおよびパケット転送

供給された中国および英国のRockchipの源に基づくArmSoMのプラットホームの参照。 実際のボード、SOC、SDK/BSP、カーネル、周辺機器を個別にマッチさせる。これは、ArmSoMボードの全てのサポートを要求しません。 ソース例と測定はArmSoMテストではありません。 コマンドやハードウェアテストは実行されません。

ソースは、RK3588/RK3568/RK3566、Linux 4.19/5.10 をリストします。そのテスト環境は、DPDK 21.11 でDebian 11です。

ソースの洞窟: V1.0.0 と、すべての 8 章、6 テクニカル テーブルとログを保持します。§6 は§1.2 を引用しますが、ボードのコンパイルは §4.4 です。 RK3588Sテーブルの`PCIe Gen3 x 1 lane`などのリソースクレームを検証します。例えば、実際のチップTRM/SDKに対するPHY名とドライバーの動作など、ボードのサポートは確立しません。 パフォーマンステーブルと85%のマルチコアのエクスポーションは、ArmSoMテストではなく、ソースデータ/見積もりです。 スタンドアローンの技術的な数字はありません。

## 1. . DPDKの概要 {#1-dpdk-overview}

DPDKはIntelのデータ平面開発キット、Intelが提供する開発ツールキットの略です。 現在、ARM、X86、PowerPCなどのプロセッサアーキテクチャー用のユーザースペースで効率的なパケット処理をサポートし、ライブラリ機能とドライバーサポートを提供します。 汎用性のために設計されたLinuxシステムとは異なり、DPDKはネットワークアプリケーションにおける高性能パケット処理に重点を置いています。 ほとんどの Linux オペレーティングシステムで動作するように検証されています。 DPDK は、エンタープライズが独自のプロトコルスタックやアプリケーションをこのベースで実装するのを大いに促進する BSD ライセンスを使用します。 これは、高性能ネットワークアプリケーションを迅速に導入し、標準の中断ベースのカーネルネットワークスタックよりも効率的な計算を実現します。

## 2. . DPDK ワーキング原則 {#2-dpdk-working-principle}

DPDKは、パケットスループットを最適化するために様々な技術を利用していますが、その動作モード(およびその性能へのキー)は、カーネルバイパスとポーリングモードドライバ(PMD)に基づいています。 Kernel Bypass: NICからアプリケーションへのパスは、カーネルをバイパスするという言い換えれば、ユーザスペース内で作成されます。 ユーザスペースとカーネルスペース間でネットワークフレームを移動する際のコンテキスト切り替えを解除します。 さらに、NICドライバやカーネルネットワークスタック、パフォーマンスロスをなくすことで、さらなる利点を得ることができます。 ポーリングモードドライバ(PMD): CPUがフレームを受け取ると、NICから割込みをトリガーする代わりに、CPUはPMDを継続的に実行して新しいパケットのNICをポーリングします。 また、CPUの親和性、CPU分離、巨大なページメモリ、キャッシュラインアライメント、バルク操作など、DPDKは他の方法も使用し、最高のパフォーマンスを実現します。

## 3. . プラットフォームのサポート状況 {#3-platform-support-status}

Rockchip SOCプラットフォームは、GMAC/PCIeインターフェースを備えたネットワークカードをサポートしており、最大2ギガビットネットワークカードをサポートするGMACです。 PCIeは、X1/x2/x4タイプのネットワークカードをサポートしています。 RK3588は、最大6つの外部ネットワークカードをサポートしています:4 PCIe + 2 GMAC。 各チップの詳細なリソースは以下の通りです。

### 3.1 RK3566 {#31-rk3566}

| リソース | モード | SOC相互接続サポート | レーンの割れ目サポート | DMAサポート | MMUサポート |
| --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1 の | RCのみ | いいえ | いいえ | いいえ | いいえ |
| GMAC 1000M (x2) | RGMII | / | / | / | はい |

### 3.2 RK3568 {#32-rk3568}

| リソース | モード | SOC相互接続サポート | レーンの割れ目サポート | DMAサポート | MMUサポート |
| --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1レーン | RCのみ | いいえ | いいえ | いいえ | いいえ |
| PCIe Gen3 x 2レーン | RC/EP | はい | 1レーンRC + 1レーンRC | はい | いいえ |
| GMAC 1000M (x2) | RGMII | / | / | / | はい |

### 3.3 RK3588 {#33-rk3588}

| リソース | モード | サポート車線の割れ目 | 利用可能なPHY | 内部 DMA |
| --- | --- | --- | --- | --- |
| PCIe Gen3 x 4レーン | RC/EP | はい | pcie30phyの特長 | はい |
| PCIe Gen2 x 1レーン(x3) | RCのみ | いいえ | pcie30phy、combphy1_ps | いいえ |
| GMAC 1000M (x2) | RGMII | / | / | はい |

### 3.4 RK3588S {#34-rk3588s}

| リソース | モード | サポート車線の割れ目 | 利用可能なPHY | 内部 DMA |
| --- | --- | --- | --- | --- |
| PCIe Gen3 x 1レーン | RCのみ | いいえ | combphy2_psu | いいえ |
| PCIe Gen2 x 1レーン | RCのみ | いいえ | combphy0_ps | いいえ |
| GMAC 1000M (x2) | RGMII | / | / | はい |

## 4. . DPDKカーネル構成 {#4-dpdk-kernel-configuration}

Note: GMAC ソリューション: デフォルトで最新の SDK がサポートします。 旧SDKの場合、パッチが必要です。 SDK の external/dpdk/gmac/README.txt を参照し、カーネルバージョンに基づいて対応するパッチを適用してください。 PCIE ソリューション:SDK の external/dpdk/pcie/README.txt 。

### 4.1 DTSの {#41-dts}

GMAC ソリューションは、まず DTS の UIO ノードを、RK3568-evb1 で参照できるようにします。

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3568-evb1-ddr4-v10.dtsi b/arch/arm64/boot/dts/rockchip/rk3568-evb1-ddr4-v10.dtsi
index 0cb57e9d8529..c7729258e51d 100644
--- a/arch/arm64/boot/dts/rockchip/rk3568-evb1-ddr4-v10.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3568-evb1-ddr4-v10.dtsi
@@ -262,6 +262,14 @@
        status = "okay";
 };

+&gmac_uio0 {
+       status = "okay";
+};
+
+&gmac_uio1 {
+       status = "okay";
+};
+
 /*
  * The power-supply should switch to vcc3v3_lcd1_n
  * when the MIPI panel is connected to DSI1.
```

### 4.2カーネルの構成 {#42-kernel-configuration}

defconfig で次の設定が有効になっています。

```text
CONFIG_UIO=m
CONFIG_STMMAC_UIO=m
CONFIG_HUGETLBFS=y
```

### 4.3 カーネルオブジェクト(KO) {#43-compile-kernel-object-ko}

```text
# Modify according to the actual situation for different platforms
make CROSS_COMPILE=aarch64-linux-gnu- ARCH=arm64 rockchip_linux_defconfig
# Open the configuration for section 4.2
make CROSS_COMPILE=aarch64-linux-gnu- ARCH=arm64 menuconfig
make CROSS_COMPILE=aarch64-linux-gnu- ARCH=arm64 rk3568-evb1-ddr4-v10-linux.img -j8

# Flash boot.img and push related ko
adb push igb_uio.ko  #Refer to the SDK's external/dpdk/pcie/README.txt
adb push drivers/uio/uio.ko
adb push drivers/net/ethernet/stmicro/stmmac/stmmac_uio.ko
```

### 4.4 DPDK コンパイル {#44-dpdk-compilation}

DPDK は、DPDK バージョン 21.11 で Debian 11, を実行している開発ボードでテストを実施します。 コンパイルについては、http://doc.dpdk.org/guides-21.11/linux_gsg/cross_build_dpdk_for_arm64.htmlを参照してください。

PC上でのクロスコンパイル

```text
wget https://developer.arm.com/-/media/Files/downloads/gnu-a/9.2-2019.12/binrel/gcc-arm-9.2-2019.12-x86_64-aarch64-none-linux-gnu.tar.xz
tar -xvf gcc-arm-9.2-2019.12-x86_64-aarch64-none-linux-gnu.tar.xz

export PATH=$PATH:<cross_install_dir>/gcc-arm-9.2-2019.12-x86_64-aarch64-none-linux-gnu/bin

apt install build-essential
apt install pkg-config-aarch64-linux-gnu
apt-get install python3 python3-pip
apt install meson
apt install ninja-build

#Special attention: Modify the name of the compilation chain in the file below to be consistent with the one downloaded and installed. If not, change it to be consistent, otherwise it cannot be compiled!
config/arm/arm64_armv8_linux_gcc

meson aarch64-build-gcc --cross-file config/arm/arm64_armv8_linux_gcc
meson --reconfigure aarch64-build-gcc --cross-file config/arm/arm64_armv8_linux_gcc -Dbuildtype=debug -Dplatform=arm64 -Dexamples=l2fwd,l3fwd
ninja -C aarch64-build-gcc
```

開発ボード上のコンパイルDPDK(Debianシステムに適しています)

```text
apt-get install python3 python3-pip
apt install meson
apt install ninja-build
pip3 install meson ninja
apt-get install libdpkg-perl
apt-get install build-essential
apt-get install python3-pyelftools
apt install libnuma-dev
apt install libpcap-dev

meson setup -Dplatform=generic build
cd build
ninja
ninja install
```

## 5. .. DPDKプログラムの実行 {#5-running-dpdk-program}

### 5.1 巨大なページを取り付ける {#51-mounting-huge-pages}

```text
echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
```

### 5.2 ロードKO {#52-load-ko}

```text
# Load UIO modules
insmod uio.ko
insmod stmmac_uio.ko  # GMAC
insmod igb_uio.ko     # PCIe

# Load GMAC PMD network card driver
dpdk/usertools/dpdk-devbind.py -b igb_uio 0000:01:00.0
dpdk/usertools/dpdk-devbind.py -b igb_uio 0000:01:00.1

# Load PCIe PMD network card driver (replace 0000:01:00.X with actual values)
dpdk/usertools/dpdk-devbind.py -b igb_uio 0000:01:00.0
dpdk/usertools/dpdk-devbind.py -b igb_uio 0000:01:00.1
dpdk/usertools/dpdk-devbind.py -b igb_uio 0000:01:00.2
dpdk/usertools/dpdk-devbind.py -b igb_uio 0000:01:00.3
... ...

# Enable performance mode (ignore any error messages)
echo performance | tee $(find /sys/ -name *governor) /dev/null || true

# Start huge page support
echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# Start testing, --txpkts=1500 can set the packet size
dpdk-testpmd -l 5,6,7,8 -n 4 -- -i --nb-cores=1 --forward-mode=flowgen --txpkts=1500
```

デフォルトでは、起動後のネットワークトラフィックはネイティブカーネルネットワークを経由しています。 ここでは、.ko ファイルの insmod stmmac_uio.ko と rmmod を使用して DPDK とネイティブカーネルネットワークを切り替えます。つまり、.ko ファイルをアンロードした後、元のカーネルネットワーク状態に戻します。 DPDKネットワーク制御を入力します。

```text
// Taking GMAC as an example:
root@linaro-alip:/home/linaro# insmod stmmac_uio.ko
[   41.232761] Generic PHY stmmac-1:00: attached PHY driver [Generic PHY]
(mii_bus:phy_addr=stmmac-1:00, irq=POLL)
[   41.236447] dwmac4: Master AXI performs any burst length
[   41.236497] rk_gmac-dwmac fe010000.ethernet eth0: No Safety Features support found
[   41.236886] rockchip_eth_uio_drv fe010000.uio: Registered uio_eth0 uio devices, 3 register maps attached
[   41.241453] Generic PHY stmmac-0:00: attached PHY driver [Generic PHY]
(mii_bus:phy_addr=stmmac-0:00, irq=POLL)
[   41.257084] dwmac4: Master AXI performs any burst length
[   41.257138] rk_gmac-dwmac fe2a0000.ethernet eth1: No Safety Features support found
[   41.257523] rockchip_eth_uio_drv fe2a0000.uio: Registered uio_eth1 uio devices, 3 register maps attached
```

カーネルネットワーク制御に戻ります。

```text
// Taking GMAC as an example:
root@linaro-alip:/home/linaro# rmmod stmmac_uio
[ 2200.304636] Generic PHY stmmac-0:00: attached PHY driver [Generic PHY]
(mii_bus:phy_addr=stmmac-0:00, irq=POLL)
[ 2200.318163] dwmac4: Master AXI performs any burst length
[ 2200.318205] rk_gmac-dwmac fe2a0000.ethernet eth1: No Safety Features support found
[ 2200.318227] rk_gmac-dwmac fe2a0000.ethernet eth1: IEEE 1588-2008 Advanced Timestamp supported
[ 2200.318443] rk_gmac-dwmac fe2a0000.ethernet eth1: registered PTP clock
[ 2200.319414] IPv6: ADDRCONF(NETDEV_UP): eth1: link is not ready
[ 2200.322971] Generic PHY stmmac-1:00: attached PHY driver [Generic PHY]
(mii_bus:phy_addr=stmmac-1:00, irq=POLL)
[ 2200.324883] dwmac4: Master AXI performs any burst length
[ 2200.324921] rk_gmac-dwmac fe010000.ethernet eth0: No Safety Features support found
[ 2200.324945] rk_gmac-dwmac fe010000.ethernet eth0: IEEE 1588-2008 Advanced Timestamp supported
[ 2200.325468] rk_gmac-dwmac fe010000.ethernet eth0: registered PTP clock
[ 2200.325814] IPv6: ADDRCONF(NETDEV_UP): eth0: link is not ready
[ 2205.385406] IPv6: ADDRCONF(NETDEV_CHANGE): eth0: link becomes ready
```

### 5.3 設定パフォーマンスモード {#53-set-performance-mode}

```text
echo performance > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
echo performance > /sys/devices/system/cpu/cpufreq/policy4/scaling_governor
echo performance > /sys/devices/system/cpu/cpufreq/policy6/scaling_governor
echo performance > /sys/class/devfreq/dmc/governor
#or
echo performance | tee $(find /sys/ -name *governor) /dev/null || true
```

### 5.4 実行テストpmd {#54-running-testpmd}

転送モード テストコマンド --vdev=net_stmmac0 --vdev=net_stmmac1 は指定された仮想デバイスを表し、現在名前が固定されています(PCIe は指定する必要はありません) --main-lcore=0 は、コア 0 が管理に使用され、コア 2 と 3 は、デバイスが iommu をサポートしていないため、 --iova-mode=pa を転送するために使われます。 iova-mode は pa モードに設定されます。 eal パラメータと testpmd パラメーターを分離するために使われます。dpdk-testpmd コマンドの対話モードに入ることを示します。

```text
# Taking GMAC as an example:
root@linaro-alip:/home/linaro# ./dpdk-testpmd  --iova-mode=pa --vdev=net_stmmac0 --vdev=net_stmmac1 -l 0,2,3 --main-lcore=0 -- -i
EAL: Detected CPU lcores: 4
EAL: Detected NUMA nodes: 1
EAL: Detected static linkage of DPDK
EAL: Multi-process socket /var/run/dpdk/rte/mp_socket
EAL: Selected IOVA mode 'PA'
TELEMETRY: No legacy callbacks, legacy socket not created
Interactive-mode selected
Warning: NUMA should be configured manually by using --port-numa-config and --ring-numa-config parameters along with --numa.
testpmd: create a new mbuf pool <mb_pool_0>: n=163456, size=2176, socket=0
testpmd: preferred mempool ops selected: ring_mp_mc
Configuring Port 0 (socket 0)
stmmac_net: stmmac_eth_link_update()Port (0) link is Up
Port 0: BA:A0:3F:FD:B2:8C
Configuring Port 1 (socket 0)
stmmac_net: stmmac_eth_link_update()Port (1) link is Up
Port 1: B6:A0:3F:FD:B2:8C
Checking link statuses...
stmmac_net: stmmac_eth_link_update()Port (0) link is Up
stmmac_net: stmmac_eth_link_update()Port (1) link is Up
Done
```

転送モードテストの開始

```text
testpmd> start
io packet forwarding - ports=2 - cores=1 - streams=2 - NUMA support enabled, MP
allocation mode: native
Logical Core 2 (socket 0) forwards packets on 2 streams:
  RX P=0/Q=0 (socket 0) -> TX P=1/Q=0 (socket 0) peer=02:00:00:00:00:01
  RX P=1/Q=0 (socket 0) -> TX P=0/Q=0 (socket 0) peer=02:00:00:00:00:00

  io packet forwarding packets/burst=32
  nb forwarding cores=1 - nb forwarding ports=2
  port 0: RX queue number: 1 Tx queue number: 1
    Rx offloads=0x0 Tx offloads=0x0
    RX queue: 0
      RX desc=0 - RX free threshold=0
      RX threshold registers: pthresh=0 hthresh=0  wthresh=0
      RX Offloads=0x0
    TX queue: 0
      TX desc=0 - TX free threshold=0
      TX threshold registers: pthresh=0 hthresh=0  wthresh=0
      TX offloads=0x0 - TX RS bit threshold=0
  port 1: RX queue number: 1 Tx queue number: 1
    Rx offloads=0x0 Tx offloads=0x0
    RX queue: 0
      RX desc=0 - RX free threshold=0
      RX threshold registers: pthresh=0 hthresh=0  wthresh=0
      RX Offloads=0x0
    TX queue: 0
      TX desc=0 - TX free threshold=0
      TX threshold registers: pthresh=0 hthresh=0  wthresh=0
      TX offloads=0x0 - TX RS bit threshold=0
```

転送データの表示:

```text
testpmd> show port stats all

######################## NIC statistics for port 0  ########################
RX-packets: 5240160    RX-missed: 0          RX-bytes:  314409600
RX-errors: 0
RX-nombuf:  0
TX-packets: 0          TX-errors: 0          TX-bytes:  0

Throughput (since last show)
Rx-pps:            0          Rx-bps:            0
Tx-pps:            0          Tx-bps:            0
############################################################################

######################## NIC statistics for port 1  ########################
RX-packets: 0          RX-missed: 0          RX-bytes:  0
RX-errors: 0
RX-nombuf:  0
TX-packets: 5180224    TX-errors: 0          TX-bytes:  310813440
Throughput (since last show)
Rx-pps:            0          Rx-bps:            0
Tx-pps:            0          Tx-bps:            0
############################################################################
testpmd> show port stats all

######################## NIC statistics for port 0  ########################
RX-packets: 6382336    RX-missed: 0          RX-bytes:  382940160
RX-errors: 0
RX-nombuf:  0
TX-packets: 0          TX-errors: 0          TX-bytes:  0

Throughput (since last show)
Rx-pps:       681809          Rx-bps:    327268480
Tx-pps:            0          Tx-bps:            0
############################################################################

######################## NIC statistics for port 1  ########################
RX-packets: 0          RX-missed: 0          RX-bytes:  0
RX-errors: 0
RX-nombuf:  0
TX-packets: 6322397    TX-errors: 0          TX-bytes:  379343820

Throughput (since last show)
Rx-pps:            0          Rx-bps:            0
Tx-pps:       681810          Tx-bps:    327269160
############################################################################
```

その他の共通設定: --nb-cores は、dpdk-testpmd で指定されたコア数を示します。-rxd はキュー記述子 --txd の送信行列記述子 --rxq が dpdk-testpmd に指定された受信行の数を表しています。 RK3568 には 1 個の行列 --txq が dpdk-testpmd で指定された送信行列の数を示します。 RK3568 は 1 つの列を持っています

### 5.5 ランニング l2fwd {#55-running-l2fwd}

l2fwd はデフォルトで転送をテストするために少なくとも 2 つの中心を要求します。

```text
./dpdk-l2fwd -l 0,2,3  --main-lcore=0 --iova-mode=pa --vdev=net_stmmac0 --vdev=net_stmmac1 -- -q 1 -p 0x3
```

l2fwd のコンソール情報は、10秒ごとに更新され、パケットロスが生じる可能性があります。 コンソール情報をファイルへリダイレクトするのが推奨されます。

Note: --vdev=net_stmmac0 --vdev=net_stmmac1 は、現在固定名(PCIe は指定しない)を持つ指定された仮想デバイスを示します。

### 5.6 ランニング l3fwd {#56-running-l3fwd}

```text
./dpdk-l3fwd -l 3 -n 1 --iova-mode=pa --vdev=net_stmmac0 --vdev=net_stmmac1 -- -p 0x3 -P --config="(0,0,3),(1,0,3)" --parse-ptype
```

-p PortMask パラメータは、使用するポートマスクを指定します。 --vdev=net_stmmac0 --vdev=net_stmmac1 は、現在名前で固定されている指定された仮想デバイスを示します(PCIe は指定する必要はありません)。 -P パラメータは、すべてのポートを予感度モードに設定して、すべてのパケットを受信します。 --config (port,queue,lcore),[(port,queue,lcore)] パラメータは、ポート、キュー、コア間の通信を構成するために使用されます。 例えば --config(0,0,3) は、0 のキューをコア 3 で処理するポートを意味します。上記の出力が l3fwd のデフォルトのルーティングルールを印刷したことに注意する価値があります。

```text
LPM: Adding route 198.18.0.0 / 24 (0) [net_stmmac0]
LPM: Adding route 198.18.1.0 / 24 (1) [net_stmmac1]
LPM: Adding route 2001:200:: / 64 (0) [net_stmmac0]
LPM: Adding route 2001:200:0:1:: / 64 (1) [net_stmmac1]
```

つまり、198.18.0.0/24 セグメントの IP の宛先 IP を持つパケットはポート 0 で転送され、 198.18.1.0/24 セグメントの宛先 IP のパケットはポート 1 を介して転送されます。 上記のデフォルトルーティングルールはソースコードで設定されているため、l3fwd をテストするときは、テストデータの宛先 IP とソース IP を適切に設定する必要があります。

## 6. .. プクッゲン {#6-pktgen}

DPDKに基づくボード上でのPktgenを実行し、DPDKを最初にコンパイルしてインストールする必要があります。 コンパイルについては、開発ボードのDPDKコンパイルに関するセクション1.2を参照してください。

### 6.1 pktgen-dpdkソースコードをダウンロード {#61-download-pktgen-dpdk-source-code}

```text
git clone http://dpdk.org/git/apps/pktgen-dpdk
apt-get install libpcap-dev
apt-get install libnuma-dev
apt install meson
apt install ninja-build pkg-config
```

### 6.2 DPDK コンパイル {#62-dpdk-compilation}

```text
cd build
ninja
ninja install
ldconfig
export PKG_CONFIG_PATH=/usr/local/lib/aarch64-linux-gnu/pkgconfig/
```

### 6.3 Pktgenのコンパイル {#63-pktgen-compilation}

```text
cd pktgen-dpdk
meson build
cd build
ninja
```

### 6.4 Pktgenプログラムを実行 {#64-running-the-pktgen-program}

```text
./build/app/pktgen --iova-mode=pa --vdev=net_stmmac0 -l 6,7 --proc-type auto --log-level debug -- -P -m 7.0
```

EALオプションセクションでは、DPDK EALパラメーターを参照することができます。 最も重要なパラメータは -l オプションで、コアの一覧を使用できる例として指定するために使用されます。例えば: -l 1,2 または -l 1-2 で、コアの使用を示す 1 と 2. pktgen では、少なくとも 2 つのコアが pktgen に指定されなければならないことに注意する価値があります。pktgen は、テストプロセス中にユーザ入力に対応するため、ユーザーとやり取りするために 1 つのコアが必要です。 pktgen の独自のパラメータの最も重要なパラメーターは、ネットワークポートとコア間の通信を指定するのに使われます。例えば:-m 2.0 : ネットワークポート 0 を扱うのは、コア 2 が責任を負います。 複数の通信(複数のネットワークカードと複数のコアを使用して)を指定したい場合は、-m オプションを複数回使用する必要があります。 パケットを受信したい場合、 -P オプションも指定するのが最善です。すべてのネットワークポートが、すべてのデータパケットを受け取るために、予感モードに入ることを示します。 パケット形式の設定とPktgenの起動:

```text
set 0 size 64
set 0 src ip 198.18.0.100/24
set 0 dst ip 198.18.1.101
set 0 dst mac ba:a0:3f:fd:b2:8c
start 0
```

## 7. . 性能のメートル {#7-performance-metrics}

| 環境(単心) | L2 フォワード | L3 フォワード |
| --- | --- | --- |
| RK3588 GMAC + 64バイト | 650ビット/秒 | 530Mbit/sの |
| RK3588 GMAC + 1500バイト | 940Mbit/sの | 940Mbit/sの |
| RK3588 Intel I210/350 PCIe + 64バイト | N/A | 737Mbit/sの |
| RK3588 Intel I210/350 PCIe + 1500バイト | 940Mbit/sの | 940Mbit/sの |
| RK3568 GMAC + 64バイト | 600ビット/秒 | 580ビット/秒 |
| RK3568 GMAC + 1500バイト | 940Mbit/sの | 940Mbit/sの |

注:

1. マルチコアの場合、効率は1コアが1000Mbpsの場合、例えば約85%で変換できます。8コアは1000 x 8 x 0.85 = 6.8Gbit/sになります。

2. N/A は、実際のテストデータはまだ提供されていないことを示します。後から補うが、L2 はルーティングテーブルを調べる動作が欠けているため、L3 よりも一般的に大きいです。

## 8. . ネットワークカードサポートリスト {#8-network-card-support-list}

| モジュール | インターフェース | レート |
| --- | --- | --- |
| GMAC+PHY | GMII | 1000M |
| インテルI210 | PCIe x1 の | 1000M |
| インテル I350 | PCIe x4 の | 1000M x4 |
| RTL8111H | PCIe x1 の | 1000M |

## ソース参照リンク {#source-reference-links}

[ArmSoM Docs](https://docs.armsom.org/)

[http://doc.dpdk.org/guides-21.11/linux_gsg/cross_build_dpdk_for_arm64.html](http://doc.dpdk.org/guides-21.11/linux_gsg/cross_build_dpdk_for_arm64.html)

{% endraw %}
