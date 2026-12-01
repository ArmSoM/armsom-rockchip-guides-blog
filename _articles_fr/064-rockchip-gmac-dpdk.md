---
title: 'Rockchip GMAC DPDK: RK3568 Construction, testpmd, l2fwd, l3fwd et Pktgen'
description: RK3568 Linux 4.19+ DPDK 21.11 référence complète pour le bâtiment, la commutation UIO, les pages géantes, les tests de renvoi et la configuration Pktgen.
translation_key: 064-rockchip-gmac-dpdk
slug: 064-rockchip-gmac-dpdk
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- Rockchip
- GMAC
- Ethernet
- Linux
keywords: ArmSoM Rockchip GMAC Ethernet RGMII RMII PHY
excerpt: RK3568 Linux 4.19+ DPDK 21.11 référence complète pour le bâtiment, la commutation UIO, les pages géantes, les tests de renvoi et la configuration Pktgen.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip GMAC DPDK: RK3568 Construction, testpmd, l2fwd, l3fwd et Pktgen

## Applicabilité d’ArmSoM {#armsom-applicability}

Il s'agit d'une référence de plate-forme Rockchip, et non d'un rapport de test matériel ArmSoM. L'adaptation nécessite de vérifier l'interface Ethernet de la carte particulière, le PHY, l'alimentation, la réinitialisation, l'IOMUX, les horloges de référence et le SDK/BSP cible. Il n'établit pas de support sur chaque carte ArmSoM. Aucune validation matérielle n'a été effectuée. Tous les journaux sources, les chiffres de débit et les résultats de synchronisation sont des exemples de sources et non des mesures ArmSoM.

La source spécifie RK3568, Linux 4.19+ et un environnement de test source de Debian 11 avec DPDK 21.11. Les deux éditions sont V1.0.0, avec 11 pages chinoises et 10 pages anglaises; les chapitres techniques correspondent. Le chinois suit sa source; l'anglais et le russe suivent la source anglaise. Aucun des originaux ne contient d'illustrations techniques.

> La différence de source : la cible de construction chinoise est rrk3568-evb1-ddr4-v10-linux.img, tandis que l'anglais utilise rk3568-evb1-ddr4-v10-linux.img. Chacun est retenu ; le r doublé est une typo source suspectée. Les boîtes de code mélangent configuration/instructions de flashing, exemples de push adb séparés par des virgules et répertoires de placeholder, de sorte qu'ils ne sont pas prêts à exécuter des scripts. policy4/policy6 et Pktgen core 6/7 doivent également vérifier par rapport à la portée RK3568 quatre-core.

[Notes éditoriales](/docs/rockchip-gmac-dpdk/EDITORIAL-NOTES.md) · [ArmSoM Docs](https://docs.armsom.org/)

## Portée du produit source {#source-product-scope}

| Jeu de puces | Version du noyau |
| --- | --- |
| RK3568 | 4.19+ |

<!-- source: EN PDF p3; unit 0 -->

## 1. Compilation de code {#1---code-compilation}

<!-- source: EN PDF p3; unit 1 -->

### 1.1 Noyau {#11---kernel}

<!-- source: EN PDF p3; unit 2 -->

Premièrement, activer le noeud UIO dans DTS en référence à RK3568-evb1:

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

Compilez le module noyau (KO)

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

### 1.2 Compilation du DPDK {#12---compiling-dpdk}

<!-- source: EN PDF p4; unit 7 -->

Le système utilisé pour les tests DPDK est Debian 11, avec la version 21.11. Pour la compilation, voir http://doc.dpdk.org/guides-21.11/linux_gsg/cross_build_dpdk_for_arm64.html

<!-- source: EN PDF p4; unit 8 -->

Compilation croisée sur PC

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

Compilation de DPDK sur la carte de développement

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

## 2. Exécution des programmes DPDK {#2---running-dpdk-programs}

<!-- source: EN PDF p5; unit 13 -->

### 2.1 Montage de HugePages {#21---mounting-hugepages}

<!-- source: EN PDF p5; unit 14 -->

```text
echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
```

<!-- source: EN PDF p5; unit 15 -->

### 2.2 Chargement de KO {#22---loading-ko}

<!-- source: EN PDF p5; unit 16 -->

```text
insmod uio.ko
insmod stmmac_uio.ko
```

<!-- source: EN PDF p5; unit 17 -->

Par défaut, le trafic réseau après démarrage utilise toujours le réseau natif du noyau. Ici, nous obtenons la commutation entre DPDK et le réseau natif du noyau en insmodding et rmmodding le module stmmac_uio.ko. C'est-à-dire, après le déchargement du module KO, il reviendra à l'état réseau du noyau d'origine.

<!-- source: EN PDF p5; unit 18 -->

Accès au contrôle réseau DPDK :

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

Revenir au contrôle du réseau du noyau :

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

### 2.3 Définition du mode performances {#23---setting-performance-mode}

<!-- source: EN PDF p6; unit 24 -->

```text
echo performance > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
echo performance > /sys/devices/system/cpu/cpufreq/policy4/scaling_governor

echo performance > /sys/devices/system/cpu/cpufreq/policy6/scaling_governor
echo performance > /sys/class/devfreq/dmc/governor
```

<!-- source: EN PDF p6; unit 25 -->

### 2.4 Exécution de testpmd {#24---running-testpmd}

<!-- source: EN PDF p6; unit 26 -->

Commandes de test du mode de transfert

<!-- source: EN PDF p6; unit 27 -->

--vdev=net_stmmac0 --vdev=net_stmmac1 indique les périphériques virtuels spécifiés, qui ont actuellement des noms fixes.

<!-- source: EN PDF p6; unit 28 -->

--main-lcore=0 signifie que le cœur 0 est utilisé pour la gestion, tandis que les cœurs 2 et 3 sont utilisés pour le transfert.

<!-- source: EN PDF p6; unit 29 -->

--iova-mode=pa car l'appareil ne prend pas en charge iommu, donc iova-mode est défini sur le mode pa.

<!-- source: EN PDF p6; unit 30 -->

-- est utilisé pour séparer les paramètres eal des paramètres testpmd.

<!-- source: EN PDF p6; unit 31 -->

-i indique l'entrée dans le mode interactif de la commande dpdk-testpmd.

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

Démarrage du test du mode de transfert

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

Affichage des données de transfert :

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

Autres paramètres courants :

<!-- source: EN PDF p8; unit 40 -->

--nb-cores indique le nombre de cœurs que dpdk-testpmd utilise pour le travail de transfert.

<!-- source: EN PDF p8; unit 41 -->

--rxd sert à recevoir des descripteurs de file d'attente.

<!-- source: EN PDF p8; unit 42 -->

--txd sert à transmettre des descripteurs de file d'attente.

<!-- source: EN PDF p8; unit 43 -->

--rxq spécifie le nombre de files d'attente reçues pour dpdk-testpmd, avec RK3568 ayant un nombre de files d'attente de 1.

<!-- source: EN PDF p8; unit 44 -->

--txq spécifie le nombre de files d'attente pour dpdk-testpmd, avec RK3568 ayant un nombre de files d'attente de 1.

<!-- source: EN PDF p8; unit 45 -->

### 2.5 Exécution de l2fwd {#25---running-l2fwd}

<!-- source: EN PDF p8; unit 46 -->

l2fwd nécessite au moins deux cœurs pour tester le transfert de paquets par défaut.

<!-- source: EN PDF p8; unit 47 -->

```text
./dpdk-l2fwd -l 0,2,3 --main-lcore=0 --iova-mode=pa --vdev=net_stmmac0 --vdev=net_stmmac1 -- -q 1 -p 0x3
```

<!-- source: EN PDF p9; unit 48 -->

Les informations de la console de l2fwd sont actualisées toutes les 10 secondes, ce qui peut entraîner une perte de paquets. Il est recommandé de rediriger les informations de la console vers un fichier.

<!-- source: EN PDF p9; unit 49 -->

### 2.6 Exécution de l3fwd {#26---running-l3fwd}

<!-- source: EN PDF p9; unit 50 -->

```text
./dpdk-l3fwd -l 3 -n 1 --iova-mode=pa --vdev=net_stmmac0 --vdev=net_stmmac1 -- -p 0x3 -P --config="(0,0,3),(1,0,3)" --parse-ptype
```

<!-- source: EN PDF p9; unit 51 -->

Le paramètre -p PortMask spécifie le masque de port utilisé pour les interfaces réseau

<!-- source: EN PDF p9; unit 52 -->

Le paramètre -P indique que toutes les interfaces réseau sont définies en mode promiscuité pour recevoir tous les paquets

<!-- source: EN PDF p9; unit 53 -->

Le paramètre --config (port,queue,lcore),[(port,queue,lcore)] est utilisé pour configurer la correspondance entre les interfaces réseau, les files d'attente et les cœurs, par exemple, --config (0,0,3) signifie que la file d'attente 0 de l'interface réseau 0 est traitée par le cœur 3.

<!-- source: EN PDF p9; unit 54 -->

Il convient de noter que la sortie ci-dessus imprime les règles de routage par défaut de l3fwd, c'est-à-dire

<!-- source: EN PDF p9; unit 55 -->

```text
LPM: Adding route 198.18.0.0 / 24 (0) [net_stmmac0]
LPM: Adding route 198.18.1.0 / 24 (1) [net_stmmac1]

LPM: Adding route 2001:200:: / 64 (0) [net_stmmac0]
LPM: Adding route 2001:200:0:1:: / 64 (1) [net_stmmac1]
```

<!-- source: EN PDF p9; unit 56 -->

Cela signifie que les paquets destinés à la plage IP 198.18.0.0/24 seront transmis via l'interface réseau 0 et que les paquets destinés à la plage IP 198.18.1.0/24 seront transmis via l'interface réseau 1. Les règles de routage par défaut ci-dessus sont configurées dans le code source, donc lors du test de l3fwd, il est nécessaire de définir correctement l'IP de destination et l'IP source des données de test.

<!-- source: EN PDF p9; unit 57 -->

## 3. Pktgen {#3---pktgen}

<!-- source: EN PDF p9; unit 58 -->

L'exécution de Pktgen sur la carte est basée sur DPDK, il est donc nécessaire de d'abord compiler et installer DPDK. Pour la compilation, reportez-vous à la section 1.2 sur la compilation de DPDK pour la carte de développement.

<!-- source: EN PDF p9; unit 59 -->

### 3.1 Télécharger le code source de pktgen-dpdk {#31---download-pktgen-dpdk-source-code}

<!-- source: EN PDF p9; unit 60 -->

```text
git clone http://dpdk.org/git/apps/pktgen-dpdk
apt-get install libpcap-dev

apt-get install libnuma-dev
apt install meson
apt install ninja-build pkg-config
```

<!-- source: EN PDF p10; unit 61 -->

### 3.2 Compilation du DPDK {#32---compiling-dpdk}

<!-- source: EN PDF p10; unit 62 -->

```text
cd build
ninja
ninja install

ldconfig
export PKG_CONFIG_PATH=/usr/local/lib/aarch64-linux-gnu/pkgconfig/
```

<!-- source: EN PDF p10; unit 63 -->

### 3.3 Compilation de Pktgen {#33---compiling-pktgen}

<!-- source: EN PDF p10; unit 64 -->

```text
cd pktgen-dpdk
meson build

cd build
ninja
```

<!-- source: EN PDF p10; unit 65 -->

### 3.4 Exécution du programme Pktgen {#34---running-pktgen-program}

<!-- source: EN PDF p10; unit 66 -->

```text
./build/app/pktgen --iova-mode=pa --vdev=net_stmmac0 -l 6,7 --proc-type auto --log-level debug -- -P -m 7.0
```

<!-- source: EN PDF p10; unit 67 -->

Dans la section Options EAL, vous pouvez vous référer aux paramètres DPDK EAL. Le paramètre le plus important est le paramètre -l, qui permet de préciser la liste des cœurs à utiliser, par exemple : -l 1,2 ou -l 1-2 , indiquant l'utilisation des cœurs 1 et 2.

<!-- source: EN PDF p10; unit 68 -->

Il convient de noter qu'au moins deux cœurs doivent être spécifiés pour pktgen, car pktgen nécessite un cœur pour interagir avec l'utilisateur, par exemple pour répondre aux entrées de l'utilisateur pendant le processus de test. Le paramètre le plus important dans la section des paramètres de pktgen est le paramètre -m, qui est utilisé pour spécifier la correspondance entre les ports réseau et les cœurs, par exemple : -m 2.0 : Cela signifie que le cœur 2 est responsable du traitement du port réseau 0. Il est important de noter que si vous souhaitez spécifier plusieurs correspondances (en utilisant plusieurs cartes réseau et plusieurs cœurs), vous devez utiliser le paramètre -m plusieurs fois. Si vous souhaitez recevoir des paquets, il est préférable de spécifier également le paramètre -P, indiquant que tous les ports réseau doivent passer en mode promiscuité pour recevoir tous les paquets de données.

<!-- source: EN PDF p10; unit 69 -->

Définissez le format du paquet et démarrez Pktgen :

<!-- source: EN PDF p10; unit 70 -->

```text
set 0 size 64
set 0 src ip 198.18.0.100/24
set 0 dst ip 198.18.1.101

set 0 dst mac ba:a0:3f:fd:b2:8c
start 0
```

{% endraw %}
