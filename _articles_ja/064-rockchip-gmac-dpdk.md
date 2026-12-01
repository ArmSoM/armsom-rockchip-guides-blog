---
title: 'RockchipGMAC DPDK: RK3568ビルド、testpmd、l2fwd、l3fwdとPktgen'
description: 建物、UIOの転換、巨大ページ、促進テストおよびPktgen構成のための完全なRK3568 Linux 4.19+ DPDK 21.11参照を完了して下さい。
translation_key: 064-rockchip-gmac-dpdk
slug: 064-rockchip-gmac-dpdk
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- Rockchip
- GMAC
- イーサネット
- Linux
keywords: ArmSoM Rockchip GMAC イーサネット RGMII RMII PHY
excerpt: 建物、UIOの転換、巨大ページ、促進テストおよびPktgen構成のための完全なRK3568 Linux 4.19+ DPDK 21.11参照を完了して下さい。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipGMAC DPDK: RK3568ビルド、testpmd、l2fwd、l3fwdとPktgen

## ArmSoM の適用性 {#armsom-applicability}

これは Rockchip プラットフォームのリファレンスであり、ArmSoM ハードウェア テスト レポートではありません。適応するには、特定のボードのイーサネット インターフェイス、PHY、電源、リセット、IOMUX、基準クロック、およびターゲット SDK/BSP を確認する必要があります。すべての ArmSoM ボードでのサポートを確立するわけではありません。ハードウェア検証は実行されませんでした。すべてのソース ログ、スループット数値、タイミング結果はソースの例であり、ArmSoM の測定値ではありません。

原資料の対象は RK3568 と Linux 4.19 以降で、記載された検証環境は Debian 11 と DPDK 21.11 です。中国語版 11 ページ、英語版 10 ページはいずれも V1.0.0 で、技術章の内容は対応しています。中国語記事は中国語資料、英語・ロシア語記事は英語資料に基づきます。どちらの原資料にも独立した技術図はありません。

> ソースの差:中国ビルドターゲットはrrk3568-evb1-ddr4-v10-linux.imgです。一方、英語はrk3568-evb1-ddr4-v10-linux.imgを使用します。それぞれが保持されます。ダブルドrは疑わしいソースtypoです。コードボックスは構成/フラッシュ命令、コンマ区切りのadbプッシュ例とプレースホルダーディレクトリを混合しますので、それらは準備が整ったスクリプトではありません。ポリシー4 / policy6とPktgenコア6 / 7は、4コアRK3568スコープに対してチェックする必要があります。 Umod / トラフィックを中断またはネットワークを変更することはできません。

[編集メモ](/docs/rockchip-gmac-dpdk/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/)

## ソース製品の範囲 {#source-product-scope}

| チップセット | カーネルのバージョン |
| --- | --- |
| RK3568 | 4.19+ |

<!-- source: EN PDF p3; unit 0 -->

## 1. . コード 編集 {#1---code-compilation}

<!-- source: EN PDF p3; unit 1 -->

### 1.1 カーネル {#11---kernel}

<!-- source: EN PDF p3; unit 2 -->

まず、DTS の UIO ノードを RK3568-evb1 を参照して有効にします。

<!-- source: EN PDF p3; unit 3 -->

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3568-evb1-ddr4-v10.dtsi b/arch/arm64/boot/dts/rockchip/rk3568-evb1-ddr4-v10.dtsi

index 0cb57e9d8529..c7729258e51d 100644
--- a/arch/arm64/boot/dts/rockchip/rk3568-evb1-ddr4-v10.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3568-evb1-ddr4-v10.dtsi
@@ -262,6 +262,14 @@
      status = "okay";
 };

+&gmac_uio0 {
+     status = "okay";
+};
+
+&gmac_uio1 {
+     status = "okay";

+};
+
 /*
 * power-supply should switch to vcc3v3_lcd1_n
 * when mipi panel is connected to dsi1.
```

<!-- source: EN PDF p4; unit 4 -->

カーネルモジュールをコンパイルする (KO)

<!-- source: EN PDF p4; unit 5 -->

```text
make CROSS_COMPILE=aarch64-linux-gnu- ARCH=arm64 rockchip_linux_defconfig
make CROSS_COMPILE=aarch64-linux-gnu- ARCH=arm64 menuconfig, configure CONFIG_UIO=m,
CONFIG_STMMAC_UIO=m, CONFIG_HUGETLBFS=y

make CROSS_COMPILE=aarch64-linux-gnu- ARCH=arm64 rk3568-evb1-ddr4-v10-linux.img -j8
Flash boot.img
adb push drivers/uio/uio.ko, adb push drivers/net/ethernet/stmicro/stmmac/stmmac_uio.ko
```

<!-- source: EN PDF p4; unit 6 -->

### 1.2 DPDKのコンパイル {#12---compiling-dpdk}

<!-- source: EN PDF p4; unit 7 -->

DPDK テストに使用される開発ボードで実行されているシステムは、DPDK バージョン 21.11 の Debian 11 です。コンパイルについては、http://doc.dpdk.org/guides-21.11/linux_gsg/cross_build_dpdk_for_arm64.htmlを参照してください。

<!-- source: EN PDF p4; unit 8 -->

PC上でのクロスコンパイル

<!-- source: EN PDF p4; unit 9 -->

```text
wget https://developer.arm.com/-/media/Files/downloads/gnu-a/9.2-2019.12/binrel/gcc-arm-9.2-2019.12-x86_64-aarch64-none-linux-gnu.tar.xz
tar -xvf gcc-arm-9.2-2019.12-x86_64-aarch64-none-linux-gnu.tar.xz

export PATH=$PATH:<cross_install_dir>/gcc-arm-9.2-2019.12-x86_64-aarch64-none-linux-gnu/bin

apt install build-essential
apt install pkg-config-aarch64-linux-gnu
apt-get install python3 python3-pip
apt install meson
apt install ninja-build

meson aarch64-build-gcc --cross-file config/arm/arm64_armv8_linux_gcc
meson --reconfigure aarch64-build-gcc --cross-file config/arm/arm64_armv8_linux_gcc -Dbuildtype=debug -Dplatform=arm64 -Dexamples=l2fwd,l3fwd
ninja -C aarch64-build-gcc
```

<!-- source: EN PDF p4; unit 10 -->

開発ボードでの DPDK のコンパイル

<!-- source: EN PDF p4; unit 11 -->

```text
apt-get install python3 python3-pip
apt install meson

apt install ninja-build
apt-get install libdpkg-perl
apt-get install build-essential
apt-get install python3-pyelftools

meson -Ddisable_drivers='common/cnxk' build
cd build
ninja
ninja install
```

<!-- source: EN PDF p5; unit 12 -->

## 2. . DPDKプログラムの実行 {#2---running-dpdk-programs}

<!-- source: EN PDF p5; unit 13 -->

### 2.1 HugePagesのマウント {#21---mounting-hugepages}

<!-- source: EN PDF p5; unit 14 -->

```text
echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
```

<!-- source: EN PDF p5; unit 15 -->

### 2.2 KOのロード {#22---loading-ko}

<!-- source: EN PDF p5; unit 16 -->

```text
insmod uio.ko
insmod stmmac_uio.ko
```

<!-- source: EN PDF p5; unit 17 -->

デフォルトでは、起動後のネットワークトラフィックはネイティブカーネルネットワークを使用します。ここでは、DPDKとstmmac_uio.koモジュールをインスモディングして、ネイティブカーネルネットワーク間で切り替えることを実現します。つまり、KOモジュールをアンロードした後、元のカーネルネットワーク状態に戻します。

<!-- source: EN PDF p5; unit 18 -->

DPDK ネットワーク制御の開始:

<!-- source: EN PDF p5; unit 19 -->

```text
root@linaro-alip:/home/linaro# insmod stmmac_uio.ko
[  41.232761] Generic PHY stmmac-1:00: attached PHY driver [Generic PHY]

(mii_bus:phy_addr=stmmac-1:00, irq=POLL)
[  41.236447] dwmac4: Master AXI performs any burst length
[  41.236497] rk_gmac-dwmac fe010000.ethernet eth0: No Safety Features support found
[  41.236886] rockchip_eth_uio_drv fe010000.uio: Registered uio_eth0 uio devices, 3
register maps attached
[  41.241453] Generic PHY stmmac-0:00: attached PHY driver [Generic PHY]
(mii_bus:phy_addr=stmmac-0:00, irq=POLL)
[  41.257084] dwmac4: Master AXI performs any burst length
[  41.257138] rk_gmac-dwmac fe2a0000.ethernet eth1: No Safety Features support found
[  41.257523] rockchip_eth_uio_drv fe2a0000.uio: Registered uio_eth1 uio devices, 3
register maps attached
```

<!-- source: EN PDF p5; unit 20 -->

カーネル ネットワーク制御に戻ります。

<!-- source: EN PDF p5; unit 21 -->

```text
root@linaro-alip:/home/linaro# rmmod stmmac_uio
[ 2200.304636] Generic PHY stmmac-0:00: attached PHY driver [Generic PHY]

(mii_bus:phy_addr=stmmac-0:00, irq=POLL)
[ 2200.318163] dwmac4: Master AXI performs any burst length
[ 2200.318205] rk_gmac-dwmac fe2a0000.ethernet eth1: No Safety Features support found
[ 2200.318227] rk_gmac-dwmac fe2a0000.ethernet eth1: IEEE 1588-2008 Advanced Timestamp
supported
[ 2200.318443] rk_gmac-dwmac fe2a0000.ethernet eth1: registered PTP clock
[ 2200.319414] IPv6: ADDRCONF(NETDEV_UP): eth1: link is not ready
[ 2200.322971] Generic PHY stmmac-1:00: attached PHY driver [Generic PHY]
(mii_bus:phy_addr=stmmac-1:00, irq=POLL)
[ 2200.324883] dwmac4: Master AXI performs any burst length
[ 2200.324921] rk_gmac-dwmac fe010000.ethernet eth0: No Safety Features support found
[ 2200.324945] rk_gmac-dwmac fe010000.ethernet eth0: IEEE 1588-2008 Advanced Timestamp
supported
[ 2200.325468] rk_gmac-dwmac fe010000.ethernet eth0: registered PTP clock

[ 2200.325814] IPv6: ADDRCONF(NETDEV_UP): eth0: link is not ready
[ 2205.385406] IPv6: ADDRCONF(NETDEV_CHANGE): eth0: link becomes ready
```

<!-- source: EN PDF p6; unit 22 -->

<!-- source: EN PDF p6; unit 23 -->

### 2.3 パフォーマンスモードの設定 {#23---setting-performance-mode}

<!-- source: EN PDF p6; unit 24 -->

```text
echo performance > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
echo performance > /sys/devices/system/cpu/cpufreq/policy4/scaling_governor

echo performance > /sys/devices/system/cpu/cpufreq/policy6/scaling_governor
echo performance > /sys/class/devfreq/dmc/governor
```

<!-- source: EN PDF p6; unit 25 -->

### 2.4 testpmdの実行 {#24---running-testpmd}

<!-- source: EN PDF p6; unit 26 -->

転送モードのテストコマンド

<!-- source: EN PDF p6; unit 27 -->

--vdev=net_stmmac0 --vdev=net_stmmac1 は、現在固定名を持つ指定された仮想デバイスを示します。

<!-- source: EN PDF p6; unit 28 -->

--main-lcore=0 は、コア 0 が管理に使用され、コア 2 と 3 が転送に使用されることを示します。

<!-- source: EN PDF p6; unit 29 -->

--iova-mode=pa デバイスは iommu をサポートしていないため、iova-mode は pa モードに設定されます。

<!-- source: EN PDF p6; unit 30 -->

-- は、eal パラメータと testpmd パラメータを分離するために使用されます。

<!-- source: EN PDF p6; unit 31 -->

-i は、dpdk-testpmd コマンドの対話モードに入ることを示します。

<!-- source: EN PDF p6; unit 32 -->

```text
root@linaro-alip:/home/linaro# ./dpdk-testpmd --iova-mode=pa --vdev=net_stmmac0 --vdev=net_stmmac1 -l 0,2,3 --main-lcore=0 -- -i

EAL: Detected CPU lcores: 4
EAL: Detected NUMA nodes: 1
EAL: Detected static linkage of DPDK
EAL: Multi-process socket /var/run/dpdk/rte/mp_socket
EAL: Selected IOVA mode 'PA'
TELEMETRY: No legacy callbacks, legacy socket not created
Interactive-mode selected
Warning: NUMA should be configured manually by using --port-numa-config and --ring-numa-
config parameters along with --numa.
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

<!-- source: EN PDF p7; unit 33 -->

<!-- source: EN PDF p7; unit 34 -->

転送モードテストの開始

<!-- source: EN PDF p7; unit 35 -->

```text
testpmd> start
io packet forwarding - ports=2 - cores=1 - streams=2 - NUMA support enabled, MP allocation
mode: native

Logical Core 2 (socket 0) forwards packets on 2 streams:
 RX P=0/Q=0 (socket 0) -> TX P=1/Q=0 (socket 0) peer=02:00:00:00:00:01
 RX P=1/Q=0 (socket 0) -> TX P=0/Q=0 (socket 0) peer=02:00:00:00:00:00

 io packet forwarding packets/burst=32
 nb forwarding cores=1 - nb forwarding ports=2
 port 0: RX queue number: 1 Tx queue number: 1
   Rx offloads=0x0 Tx offloads=0x0
   RX queue: 0
    RX desc=0 - RX free threshold=0
    RX threshold registers: pthresh=0 hthresh=0 wthresh=0
    RX Offloads=0x0
   TX queue: 0

    TX desc=0 - TX free threshold=0
    TX threshold registers: pthresh=0 hthresh=0 wthresh=0
    TX offloads=0x0 - TX RS bit threshold=0
 port 1: RX queue number: 1 Tx queue number: 1
   Rx offloads=0x0 Tx offloads=0x0
   RX queue: 0
    RX desc=0 - RX free threshold=0
    RX threshold registers: pthresh=0 hthresh=0 wthresh=0
    RX Offloads=0x0
   TX queue: 0
    TX desc=0 - TX free threshold=0
    TX threshold registers: pthresh=0 hthresh=0 wthresh=0

    TX offloads=0x0 - TX RS bit threshold=0
```

<!-- source: EN PDF p7; unit 36 -->

転送データの表示:

<!-- source: EN PDF p7; unit 37 -->

```text
testpmd> show port stats all


######################## NIC statistics for port 0 ########################
RX-packets: 5240160 RX-missed: 0 RX-bytes: 314409600
RX-errors: 0
RX-nombuf: 0
TX-packets: 0    TX-errors: 0    TX-bytes: 0

Throughput (since last show)
Rx-pps:       0       Rx-bps:       0
Tx-pps:       0       Tx-bps:       0
############################################################################

######################## NIC statistics for port 1 ########################
RX-packets: 0    RX-missed: 0    RX-bytes: 0

RX-errors: 0
RX-nombuf: 0
TX-packets: 5180224 TX-errors: 0 TX-bytes: 310813440


Throughput (since last show)
Rx-pps:       0       Rx-bps:       0
Tx-pps:       0       Tx-bps:       0
############################################################################
testpmd> show port stats all

######################## NIC statistics for port 0 ########################
RX-packets: 6382336 RX-missed: 0 RX-bytes: 382940160
RX-errors: 0
RX-nombuf: 0
TX-packets: 0    TX-errors: 0    TX-bytes: 0


Throughput (since last show)
Rx-pps:   681809      Rx-bps: 327268480
Tx-pps:       0       Tx-bps:       0
############################################################################

######################## NIC statistics for port 1 ########################
RX-packets: 0    RX-missed: 0    RX-bytes: 0
RX-errors: 0
RX-nombuf: 0
TX-packets: 6322397 TX-errors: 0 TX-bytes: 379343820

Throughput (since last show)
Rx-pps:       0       Rx-bps:       0

Tx-pps:   681810      Tx-bps: 327269160
############################################################################
```

<!-- source: EN PDF p8; unit 38 -->

<!-- source: EN PDF p8; unit 39 -->

その他の一般的な設定:

<!-- source: EN PDF p8; unit 40 -->

--nb-cores は、dpdk-testpmd が転送作業に使用するコアの数を示します。

<!-- source: EN PDF p8; unit 41 -->

--rxd はキュー記述子を受信するためのものです。

<!-- source: EN PDF p8; unit 42 -->

--txd はキュー記述子を送信するためのものです。

<!-- source: EN PDF p8; unit 43 -->

--rxq は、dpdk-testpmd の受信キュー数を、RK3568 で指定します。

<!-- source: EN PDF p8; unit 44 -->

--txq は、dpdk-testpmd の送信キュー数を指定します。RK3568 では、キューカウントが 1 になります。

<!-- source: EN PDF p8; unit 45 -->

### 2.5 l2fwd の実行 {#25---running-l2fwd}

<!-- source: EN PDF p8; unit 46 -->

l2fwd では、デフォルトでパケット転送をテストするには少なくとも 2 つのコアが必要です。

<!-- source: EN PDF p8; unit 47 -->

```text
./dpdk-l2fwd -l 0,2,3 --main-lcore=0 --iova-mode=pa --vdev=net_stmmac0 --vdev=net_stmmac1 -- -q 1 -p 0x3
```

<!-- source: EN PDF p9; unit 48 -->

l2fwd のコンソール情報は 10 秒ごとに更新されるため、パケット損失が発生する可能性があります。コンソール情報をファイルにリダイレクトすることをお勧めします。

<!-- source: EN PDF p9; unit 49 -->

### 2.6 l3fwd の実行 {#26---running-l3fwd}

<!-- source: EN PDF p9; unit 50 -->

```text
./dpdk-l3fwd -l 3 -n 1 --iova-mode=pa --vdev=net_stmmac0 --vdev=net_stmmac1 -- -p 0x3 -P --config="(0,0,3),(1,0,3)" --parse-ptype
```

<!-- source: EN PDF p9; unit 51 -->

-p PortMask パラメータは、ネットワーク インターフェイスに使用されるポート マスクを指定します。

<!-- source: EN PDF p9; unit 52 -->

-P パラメータは、すべてのネットワーク インターフェイスがすべてのパケットを受信するために無差別モードに設定されていることを示します

<!-- source: EN PDF p9; unit 53 -->

--config (port,queue,lcore),[(port,queue,lcore)] パラメーターは、ネットワーク インターフェイス、キュー、コア間の対応関係を構成するために使用されます。たとえば、 --config (0,0,3) は、ネットワーク インターフェイス 0 のキュー 0 がコア 3 によって処理されることを意味します。

<!-- source: EN PDF p9; unit 54 -->

上記の出力では、l3fwd のデフォルトのルーティング ルールが出力されることに注意してください。

<!-- source: EN PDF p9; unit 55 -->

```text
LPM: Adding route 198.18.0.0 / 24 (0) [net_stmmac0]
LPM: Adding route 198.18.1.0 / 24 (1) [net_stmmac1]

LPM: Adding route 2001:200:: / 64 (0) [net_stmmac0]
LPM: Adding route 2001:200:0:1:: / 64 (1) [net_stmmac1]
```

<!-- source: EN PDF p9; unit 56 -->

これは、IP 範囲 198.18.0.0/24 宛てのパケットはネットワーク インターフェイス 0 を通じて転送され、IP 範囲 198.18.1.0 / 24 宛てのパケットはネットワーク インターフェイス 1 を通じて転送されることを意味します。上記のデフォルトのルーティング ルールはソース コードで設定されているため、l3fwd をテストする場合は、テスト データの宛先 IP と送信元 IP を正しく設定する必要があります。

<!-- source: EN PDF p9; unit 57 -->

## 3. . プクッゲン {#3---pktgen}

<!-- source: EN PDF p9; unit 58 -->

ボード上での Pktgen の実行は DPDK に基づいているため、最初に DPDK をコンパイルしてインストールする必要があります。コンパイルについては、開発ボード用の DPDK のコンパイルに関するセクション 1.2 を参照してください。

<!-- source: EN PDF p9; unit 59 -->

### 3.1 pktgen-dpdk ソースコードのダウンロード {#31---download-pktgen-dpdk-source-code}

<!-- source: EN PDF p9; unit 60 -->

```text
git clone http://dpdk.org/git/apps/pktgen-dpdk
apt-get install libpcap-dev

apt-get install libnuma-dev
apt install meson
apt install ninja-build pkg-config
```

<!-- source: EN PDF p10; unit 61 -->

### 3.2 DPDKのコンパイル {#32---compiling-dpdk}

<!-- source: EN PDF p10; unit 62 -->

```text
cd build
ninja
ninja install

ldconfig
export PKG_CONFIG_PATH=/usr/local/lib/aarch64-linux-gnu/pkgconfig/
```

<!-- source: EN PDF p10; unit 63 -->

### 3.3 Pktgen のコンパイル {#33---compiling-pktgen}

<!-- source: EN PDF p10; unit 64 -->

```text
cd pktgen-dpdk
meson build

cd build
ninja
```

<!-- source: EN PDF p10; unit 65 -->

### 3.4 Pktgen プログラムの実行 {#34---running-pktgen-program}

<!-- source: EN PDF p10; unit 66 -->

```text
./build/app/pktgen --iova-mode=pa --vdev=net_stmmac0 -l 6,7 --proc-type auto --log-level debug -- -P -m 7.0
```

<!-- source: EN PDF p10; unit 67 -->

EAL オプション セクションでは、DPDK EAL パラメータを参照できます。最も重要なパラメータは -l パラメータで、使用するコアのリストを指定するために使用されます。たとえば、 -l 1,2 または -l 1-2 は、コア 1 と 2 の使用を示します。

<!-- source: EN PDF p10; unit 68 -->

pktgen では、テスト プロセス中にユーザー入力に応答するなど、ユーザーと対話するために 1 つのコアが必要であるため、pktgen には少なくとも 2 つのコアを指定する必要があることに注意してください。 pktgen 独自のパラメータ セクションで最も重要なパラメータは -m パラメータです。これは、ネットワーク ポートとコアの間の対応を指定するために使用されます。たとえば、 -m 2.0 : これは、コア 2 がネットワーク ポート 0 の処理を​​担当することを意味します。複数の対応を指定する場合 (複数のネットワーク カードと複数のコアを使用する)、-m パラメータを複数回使用する必要があることに注意することが重要です。パケットを受信したい場合は、すべてのデータ パケットを受信するためにすべてのネットワーク ポートが無差別モードに入る必要があることを示す -P パラメータも指定することをお勧めします。

<!-- source: EN PDF p10; unit 69 -->

パケット形式を設定し、Pktgen を開始します。

<!-- source: EN PDF p10; unit 70 -->

```text
set 0 size 64
set 0 src ip 198.18.0.100/24
set 0 dst ip 198.18.1.101

set 0 dst mac ba:a0:3f:fd:b2:8c
start 0
```

{% endraw %}
