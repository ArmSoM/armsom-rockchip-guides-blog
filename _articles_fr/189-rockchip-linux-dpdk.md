---
title: Configuration DPDK Linux Rockchip, test et transmission de paquets
description: Configuration, essais et renvoi de paquets — V1.0.0
excerpt: Configuration DPDK Linux Rockchip, test et transmission de paquets
translation_key: 189-rockchip-linux-dpdk
slug: 189-rockchip-linux-dpdk
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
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

# Configuration DPDK Linux Rockchip, test et transmission de paquets

Référence de la plateforme ArmSoM basée sur les sources de Rockchip fournies en chinois et anglais. Correspondez individuellement au tableau, SoC, SDK/BSP, noyau et périphériques ; cela ne réclame pas de support pour chaque tableau ArmSoM. Les exemples de sources et les mesures ne sont pas des tests ArmSoM. Aucune commande ni aucun test matériel n'ont été exécutés.

La source liste RK3588/RK3568/RK3566, Linux 4.19/5.10; son environnement de test est Debian 11 avec DPDK 21.11.

Mises en garde : V1.0.0; les 8 chapitres, 6 tableaux techniques et les journaux conservés. §6 cite §1.2, mais la compilation de cartes est au §4.4. Vérifier les revendications de ressources telles que `PCIe Gen3 x 1 lane` dans la table RK3588S, par exemple les noms PHY et le comportement du pilote contre la puce réelle TRM/SDK; ils n'établissent pas le support de la carte. Les tableaux de performance et l'extrapolation multicore de 85 % sont des données/estimations sources, et non des tests ArmSoM. Pas de chiffres techniques autonomes.

## 1. DPDK Aperçu {#1-dpdk-overview}

DPDK est le kit de développement Intel Data Plane, une boîte à outils de développement fournie par Intel. Il prend actuellement en charge le traitement efficace des paquets dans l'espace utilisateur pour les architectures de processeurs telles que ARM, X86 et PowerPC, offrant des fonctions de bibliothèque et de support de pilote. Contrairement au système Linux conçu pour la généralité, DPDK se concentre sur la gestion de paquets à haute performance dans les applications réseau. Il a été vérifié pour fonctionner sur la plupart des systèmes d'exploitation Linux ; DPDK utilise la licence BSD, qui facilite grandement les entreprises à mettre en œuvre leurs propres piles de protocole ou applications sur cette base. Cela permet de déployer plus rapidement des applications réseau haute performance et d'obtenir un calcul plus efficace que la pile réseau standard basée sur l'interruption.

## 2. Principe de travail du DPDK {#2-dpdk-working-principle}

DPDK utilise une variété de techniques pour optimiser le débit des paquets, mais son mode de fonctionnement (et la clé de ses performances) est basé sur le contournement du noyau et le pilote de mode de vote (PMD). Perception du noyau : Un chemin de la NIC vers l'application est créé dans l'espace utilisateur, c'est-à-dire en contournant le noyau. Cela élimine la commutation de contexte lors du déplacement des cadres réseau entre l'espace utilisateur et l'espace noyau. De plus, des avantages supplémentaires peuvent être obtenus en éliminant le pilote NIC, la pile réseau du noyau et la perte de performance qu'ils présentent. Driver de mode de sondage (PMD) : Lorsque le CPU reçoit un cadre, au lieu de déclencher une interruption du NIC, le CPU exécute en continu le PMD pour effectuer un sondage sur le NIC pour de nouveaux paquets. De plus, DPDK utilise d'autres méthodes, telles que l'affinité du processeur, l'isolation du processeur, la mémoire de page énorme, l'alignement de la ligne de cache et les opérations en vrac, pour obtenir la meilleure performance possible.

## 3. État de l ' appui à la plate-forme {#3-platform-support-status}

Rockchip SOC supporte les cartes réseau avec des interfaces GMAC/PCIe, avec un support de GCAC jusqu'à deux cartes réseau gigabit; PCIe supporte les types x1/x2/x4 de cartes réseau. Le RK3588 prend en charge jusqu'à six cartes réseau externes : 4 PCIe + 2 GMAC. Les ressources détaillées pour chaque puce sont les suivantes:

### 3.1 RK3566 {#31-rk3566}

| Ressources | Mode | Soutien à l'interconnexion SOC | Soutien au fractionnement de la voie | Appui DMA | Soutien MMU |
| --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1 | RC seulement | Non | Non | Non | Non |
| CGAC 1000M (x2) | RGMII | / | / | / | Oui |

### 3.2 RK3568 {#32-rk3568}

| Ressources | Mode | Soutien à l'interconnexion SOC | Soutien au fractionnement de la voie | Appui DMA | Soutien MMU |
| --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1 voie | RC seulement | Non | Non | Non | Non |
| PCIe Gen3 x 2 voies | RC/EP | Oui | 1 voie RC + 1 voie RC | Oui | Non |
| CGAC 1000M (x2) | RGMII | / | / | / | Oui |

### 3.3 RK3588 {#33-rk3588}

| Ressources | Mode | Découpe de la voie de soutien | PHY disponible | DMA interne |
| --- | --- | --- | --- | --- |
| PCIe Gen3 x 4 voies | RC/EP | Oui | Pcie30phy | Oui |
| PCIe Gen2 x 1 voie (x3) | RC seulement | Non | Pcie30phy, combphy1_ps | Non |
| CGAC 1000M (x2) | RGMII | / | / | Oui |

### 3.4 RK3588S {#34-rk3588s}

| Ressources | Mode | Découpe de la voie de soutien | PHY disponible | DMA interne |
| --- | --- | --- | --- | --- |
| PCIe Gen3 x 1 voie | RC seulement | Non | combphy2_psu | Non |
| PCIe Gen2 x 1 voie | RC seulement | Non | combphy0_ps | Non |
| CGAC 1000M (x2) | RGMII | / | / | Oui |

## 4. Configuration du noyau DPDK {#4-dpdk-kernel-configuration}

Note : GCAC Solution : Le dernier SDK le supporte par défaut. Pour les SDK plus anciens, des correctifs sont requis. Veuillez consulter le external/dpdk/gmac/README.txt dans le SDK et appliquer les correctifs correspondants en fonction de la version du noyau. Solution PCIE : le external/dpdk/pcie/README.txt dans le SDK .

### 4.1 DTS {#41-dts}

La solution GMAC permet d'abord le nœud UIO en DTS, avec RK3568-evb1 comme référence:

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

### 4.2 Configuration du noyau {#42-kernel-configuration}

Les configurations suivantes sont activées dans defconfig :

```text
CONFIG_UIO=m
CONFIG_STMMAC_UIO=m
CONFIG_HUGETLBFS=y
```

### 4.3 Compiler l'objet en noyau (KO) {#43-compile-kernel-object-ko}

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

### 4.4 Compilation DPDK {#44-dpdk-compilation}

Les tests DPDK sont effectués sur une carte de développement fonctionnant sous Debian 11, avec la version 21.11. Pour la compilation, voir http://doc.dpdk.org/guides-21.11/linux_gsg/cross_build_dpdk_for_arm64.html

Compilation croisée sur PC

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

Compiler DPDK sur la carte de développement (approprié pour les systèmes Debian)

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

## 5. Exécution du programme DPDK {#5-running-dpdk-program}

### 5.1 Montage de pages énormes {#51-mounting-huge-pages}

```text
echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
```

### 5.2 Charger KO {#52-load-ko}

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

Par défaut, le trafic réseau après le démarrage passe toujours par le réseau natif du noyau. Ici, nous changeons entre DPDK et le réseau natif du noyau en utilisant insmod stmmac_uio.ko et rmmod pour le fichier .ko, ce qui signifie qu'après avoir déchargé le fichier .ko, il reviendra à l'état réseau original du noyau. Entrez le contrôle réseau DPDK :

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

Retour à la commande réseau du noyau :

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

### 5.3 Régler le mode de fonctionnement {#53-set-performance-mode}

```text
echo performance > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
echo performance > /sys/devices/system/cpu/cpufreq/policy4/scaling_governor
echo performance > /sys/devices/system/cpu/cpufreq/policy6/scaling_governor
echo performance > /sys/class/devfreq/dmc/governor
#or
echo performance | tee $(find /sys/ -name *governor) /dev/null || true
```

### 5.4 Essai de marche par minuted {#54-running-testpmd}

Commande de test de mode de renvoi --vdev=net_stmmac0 --vdev=net_stmmac1 indique les périphériques virtuels spécifiés, actuellement les noms sont fixes (PCIe n'a pas besoin d'être spécifié) --main-lcore=0 indique que le noyau 0 est utilisé pour la gestion, et les cœurs 2 et 3 sont utilisés pour le renvoi --iova-mode=pa parce que le périphérique ne supporte pas iommu, le mode iova est défini en mode pa -- est utilisé pour séparer les paramètres eal et testpmd -i indique entrer dans le mode interactif de la commande dpdk-testpmd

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

Démarrage du test du mode de transfert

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

Affichage des données de transfert :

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

Autres paramètres communs : --nb-cores indique le nombre de cœurs spécifiés pour dpdk-testpmd à utiliser pour la transmission de travaux --rxd receive file descripteur --txd remit file descripteur --rxq indique le nombre de files de réception spécifiées pour dpdk-testpmd, RK3568 a 1 file --txq indique le nombre de files de transmission spécifiées pour dpdk-testpmd, RK3568 a 1 file d'attente

### 5.5 Exécution de l'essai {#55-running-l2fwd}

l2fwd nécessite au moins deux carottes pour tester la transmission par défaut.

```text
./dpdk-l2fwd -l 0,2,3  --main-lcore=0 --iova-mode=pa --vdev=net_stmmac0 --vdev=net_stmmac1 -- -q 1 -p 0x3
```

Les informations de console de l2fwd sont mises à jour toutes les 10 secondes, ce qui peut entraîner une perte de paquets. Il est recommandé de rediriger les informations de console vers un fichier.

Note : --vdev=net_stmmac0 --vdev=net_stmmac1 indique les périphériques virtuels spécifiés, qui ont actuellement des noms fixes (PCIe n'a pas besoin d'être spécifié).

### 5.6 Exécution de l'essai {#56-running-l3fwd}

```text
./dpdk-l3fwd -l 3 -n 1 --iova-mode=pa --vdev=net_stmmac0 --vdev=net_stmmac1 -- -p 0x3 -P --config="(0,0,3),(1,0,3)" --parse-ptype
```

-p Le paramètre PortMask spécifie le masque de port utilisé; --vdev=net_stmmac0 --vdev=net_stmmac1 indique les périphériques virtuels spécifiés, qui sont actuellement fixés en nom (PCIe n'a pas besoin d'être spécifié); -P signifie que le paramètre définir tous les ports en mode promiscuous pour recevoir tous les paquets; --config (port,queue,lcore),[(port,queue,lcore)] est utilisé pour configurer la correspondance entre les ports, les files d'attente et les cœurs. Par exemple, --config (0,0,3) signifie que la file 0 du port 0 est traitée par le noyau 3 ; Il convient de noter que la sortie ci-dessus a imprimé les règles de routage par défaut de l3fwd, c'est-à-dire

```text
LPM: Adding route 198.18.0.0 / 24 (0) [net_stmmac0]
LPM: Adding route 198.18.1.0 / 24 (1) [net_stmmac1]
LPM: Adding route 2001:200:: / 64 (0) [net_stmmac0]
LPM: Adding route 2001:200:0:1:: / 64 (1) [net_stmmac1]
```

C'est-à-dire que les paquets avec une adresse IP de destination du segment 198.18.0.0/24 seront transmis par le port 0, et les paquets avec une adresse IP de destination du segment 198.18.1.0 / 24 seront transmis par le port 1. Les règles de routage par défaut ci-dessus sont configurées dans le code source, de sorte que lors du test l3fwd, il est nécessaire de définir correctement l'IP de destination et l'IP source des données de test.

## 6. Pktgen {#6-pktgen}

Exécuter Pktgen sur le tableau, qui est basé sur DPDK, nécessite d'abord compiler et installer DPDK. Pour la compilation, voir la section 1.2 sur la compilation de la DPDK pour le conseil de développement.

### 6.1 Télécharger le code source pktgen-dpdk {#61-download-pktgen-dpdk-source-code}

```text
git clone http://dpdk.org/git/apps/pktgen-dpdk
apt-get install libpcap-dev
apt-get install libnuma-dev
apt install meson
apt install ninja-build pkg-config
```

### 6.2 Compilation DPDK {#62-dpdk-compilation}

```text
cd build
ninja
ninja install
ldconfig
export PKG_CONFIG_PATH=/usr/local/lib/aarch64-linux-gnu/pkgconfig/
```

### 6.3 Compilation de Pktgen {#63-pktgen-compilation}

```text
cd pktgen-dpdk
meson build
cd build
ninja
```

### 6.4 Exécution du programme Pktgen {#64-running-the-pktgen-program}

```text
./build/app/pktgen --iova-mode=pa --vdev=net_stmmac0 -l 6,7 --proc-type auto --log-level debug -- -P -m 7.0
```

Dans la section Options EAL, vous pouvez vous référer aux paramètres DPDK EAL. Le paramètre le plus important est l'option -l, qui sert à spécifier la liste des carottes à utiliser, par exemple: -l 1,2 ou -l 1-2, indiquant l'utilisation des carottes 1 et 2. Il convient de noter qu'au moins deux carottes doivent être spécifiées pour pktgen, car pktgen nécessite un noyau pour interagir avec les utilisateurs, comme répondre à l'entrée de l'utilisateur pendant le processus d'essai. Le paramètre le plus important dans les paramètres propres de pktgen est l'option -m, qui est utilisée pour spécifier la correspondance entre les ports réseau et les cœurs, par exemple: -m 2.0 : Cela signifie que le noyau 2 est responsable de la gestion du port réseau 0. Il est intéressant de noter que si vous voulez spécifier plusieurs correspondances (en utilisant plusieurs cartes réseau et plusieurs cœurs), vous devez utiliser l'option -m plusieurs fois. Si vous souhaitez recevoir des paquets, il est préférable de spécifier l'option -P, en indiquant que tous les ports réseau entrent en mode promiscuous pour recevoir tous les paquets de données. Réglage du format de paquet et démarrage de Pktgen:

```text
set 0 size 64
set 0 src ip 198.18.0.100/24
set 0 dst ip 198.18.1.101
set 0 dst mac ba:a0:3f:fd:b2:8c
start 0
```

## 7. Mesure des performances {#7-performance-metrics}

| Environnement (Couleur unique) | L2 Transaction | L3 Transaction |
| --- | --- | --- |
| RK3588 GCAC + 64 octets | 650Mbit/s | 530Mbit/s |
| RK3588 GCAC + 1500 octets | 940Mbit/s | 940Mbit/s |
| RK3588 Intel I210/350 PCIe + 64 octets | N/A | 737Mbit/s |
| RK3588 Intel I210/350 PCIe + 1500 octets | 940Mbit/s | 940Mbit/s |
| RK3568 GCAC + 64 octets | 600Mbit/s | 580Mbit/s |
| RK3568 GCAC + 1500 octets | 940Mbit/s | 940Mbit/s |

Remarque :

1. Pour les multi-cores, l'efficacité peut être convertie à environ 85%, par exemple, si un seul noyau est 1000Mbps, alors 8 carottes seraient 1000 x 8 x 0,85 = 6,8Gbit/s;

2. S.O. indique que les données réelles d'essai n'ont pas encore été fournies et seront complétées plus tard, mais L2 est généralement plus grande que L3 car il ne fonctionne pas pour rechercher le tableau de routage.

## 8. Liste de support de carte réseau {#8-network-card-support-list}

| Module | Interface | Taux |
| --- | --- | --- |
| GMAC+PHY | GMII | 1000M |
| Intel I210 | PCIe x1 | 1000M |
| Intel I350 | PCIe x4 | 1000M x4 |
| RTL8111H | PCIe x1 | 1000M |

## Liens de référence des sources {#source-reference-links}

[ArmSoM Docs](https://docs.armsom.org/)

[http://doc.dpdk.org/guides-21.11/linux_gsg/cross_build_dpdk_for_arm64.html](http://doc.dpdk.org/guides-21.11/linux_gsg/cross_build_dpdk_for_arm64.html)

{% endraw %}
