---
title: 'Rockchip MAC-to-MAC : câblage RMII/RGMII, liaisons fixes et ligne de retard'
description: Raccordement MAC sans PHY avec PX30/RV1126/RK3399 et logs TCP/UDP/ping originaux.
translation_key: 067-rockchip-mac-to-mac
slug: 067-rockchip-mac-to-mac
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- MAC à MAC
keywords: ArmSoM Rockchip rockchip mac à mac
excerpt: Raccordement MAC sans PHY avec PX30/RV1126/RK3399 et logs TCP/UDP/ping originaux.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip MAC-to-MAC : câblage RMII/RGMII, liaisons fixes et ligne de retard

## Applicabilité d’ArmSoM et portée de la source {#armsom-applicability-and-source-scope}

Plateforme de référence pour l'adaptation des systèmes ArmSoM, basée sur CN/EN V1.0.0. Aucune combinaison de carte, SDK/BSP, noyau ou câblage n'a été validée matériellement ici. La portée des sources ci-dessous ne prétend pas que chaque carte ou noyau ArmSoM prend en charge ces fonctionnalités. Vérifiez le SoC exact, le schéma de la carte, le SDK/BSP, le pilote du noyau et le pinmux. Les commandes, correctifs, journaux et mesures sont des exemples de sources, et non des résultats de tests ArmSoM.

Les chiffres chinois proviennent du PDF chinois ; Les chiffres anglais/russe proviennent du PDF anglais.

| SoC source | Portée du noyau source |
| --- | --- |
| Toutes les puces | Toutes les versions |

Il s'agit d'une solution de connexion MAC à MAC sans PHY pour deux points d'accès, ou d'un point d'accès MAC connecté à un commutateur MAC. Connecter deux points d’accès de cette manière peut éviter deux PHY. Les connexions RMII et RGMII sont couvertes.

[Notes éditoriales](/docs/rockchip-mac-to-mac/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source EN PDF p.4, unit 0 -->

## 1. Interface indépendante réduite des médias {#1-reduced-media-independent-interface}

<!-- Source EN PDF p.4, unit 1 -->

### 1.1 Connexion matérielle {#11-hardware-connection}

<!-- Source EN PDF p.4, unit 2 -->

La connexion directe de RMII est montrée ci-dessous, où RX_ERR doit être mis à la terre.

<!-- Source EN PDF p.4, unit 3 -->

```text
MAC0 --RMII-- MAC1
TXD[1:0] -------- RXD[1:0]
TX_EN -------- RX_DV
REF_CLK -------- REF_CLK
RXD[1:0] -------- TXD[1:0]
RX_DV -------- TX_EN
RX_ERR -------- GND
GND -------- RX_ERR
```

<!-- Source EN PDF p.4, unit 4 -->

### 1.2 Configuration du logiciel {#12-software-configuration}

<!-- Source EN PDF p.4, unit 5 -->

En prenant PX30 et RV1126 comme exemples, RV1126 produit une horloge de référence de 50M et PX30 est configuré en mode d'entrée d'horloge.

<!-- Source EN PDF p.4, unit 6 -->

Sortie d'horloge rv1126 :

<!-- Source EN PDF p.4, unit 7 -->

Ce correctif concerne le noyau Linux 4.19.

<!-- Source EN PDF p.4, unit 8 -->

```diff
diff --git a/arch/arm/boot/dts/rv1126-evb-v10.dtsi b/arch/arm/boot/dts/rv1126-evb-v10.dtsi
index 396ef1516054..a384e657ebac 100644
--- a/arch/arm/boot/dts/rv1126-evb-v10.dtsi
+++ b/arch/arm/boot/dts/rv1126-evb-v10.dtsi
@@ -568,26 +568,21 @@
 };
 &gmac {
- phy-mode = "rgmii";
- clock_in_out = "input";
+ phy-mode = "rmii";
+ clock_in_out = "output";
- snps,reset-gpio = <&gpio3 RK_PA0 GPIO_ACTIVE_LOW>;
- snps,reset-active-low;
- /* Reset time is 20ms, 100ms for rtl8211f */
- snps,reset-delays-us = <0 20000 100000>;
-
- assigned-clocks = <&cru CLK_GMAC_SRC>, <&cru CLK_GMAC_TX_RX>, <&cruCLK_GMAC_ETHERNET_OUT>;
- assigned-clock-parents = <&cru CLK_GMAC_SRC_M1>, <&cru RGMII_MODE_CLK>;
- assigned-clock-rates = <125000000>, <0>, <25000000>;
+ assigned-clocks = <&cru CLK_GMAC_SRC_M1>, <&cru CLK_GMAC_SRC>, <&cruCLK_GMAC_TX_RX>;
+ assigned-clock-rates = <0>, <50000000>;
+ assigned-clock-parents = <&cru CLK_GMAC_RGMII_M1>, <&cru CLK_GMAC_SRC_M1>, <&cruRMII_MODE_CLK>;
        pinctrl-names = "default";
- pinctrl-0 = <&rgmiim1_pins &clk_out_ethernetm1_pins>;
-
- tx_delay = <0x2a>;
- rx_delay = <0x1a>;
+ pinctrl-0 = <&rmiim1_pins &gmac_clk_m1_drv_level0_pins>;
- phy-handle = <&phy>;
        status = "okay";
+ fixed-link {
+ speed = <100>;
+ full-duplex;
+ };
 };
 &i2c0 {
```

<!-- Source EN PDF p.5, unit 10 -->

Entrée horloge px30 :

<!-- Source EN PDF p.5, unit 11 -->

Ce changement concerne le correctif du noyau Linux 4.4.

<!-- Source EN PDF p.5, unit 12 -->

```diff
diff --git a/arch/arm64/boot/dts/rockchip/px30-evb-ddr3-v10-linux.dts b/arch/arm64/boot/dts/rockchip/px30-evb-ddr3-v10-linux.dts
index 7693764a0dbe..6f548808e3ec 100644
--- a/arch/arm64/boot/dts/rockchip/px30-evb-ddr3-v10-linux.dts
+++ b/arch/arm64/boot/dts/rockchip/px30-evb-ddr3-v10-linux.dts
@@ -326,11 +326,17 @@
 &gmac {
        phy-supply = <&vcc_phy>;
- clock_in_out = "output";
- snps,reset-gpio = <&gpio2 13 GPIO_ACTIVE_LOW>;
- snps,reset-active-low;
- snps,reset-delays-us = <0 50000 50000>;
+ clock_in_out = "input";
+ assigned-clocks = <&cru SCLK_GMAC>;
+ assigned-clock-parents = <&gmac_clkin>;
+ pinctrl-names = "default";
+ pinctrl-0 = <&rmii_pins &mac_refclk>;
        status = "okay";
+
+ fixed-link {
+ speed = <100>;
+ full-duplex;
+ };
 };
&gpu {
diff --git a/arch/arm64/configs/px30_linux_defconfig b/arch/arm64/configs/px30_linux_defconfig
index b73d05c8ad26..486e971c2d90 100644
--- a/arch/arm64/configs/px30_linux_defconfig
+++ b/arch/arm64/configs/px30_linux_defconfig
@@ -136,6 +136,7 @@ CONFIG_STMMAC_ETH=y
 # CONFIG_NET_VENDOR_VIA is not set
 # CONFIG_NET_VENDOR_WIZNET is not set
 CONFIG_ROCKCHIP_PHY=y
+CONFIG_FIXED_PHY=y
 CONFIG_USB_RTL8150=y
 CONFIG_USB_RTL8152=y
 CONFIG_USB_NET_CDC_MBIM=y
```

<!-- Source EN PDF p.6, unit 15 -->

### 1.3 Résultats des tests {#13-test-results}

<!-- Source EN PDF p.6, unit 16 -->

Résultats de tests pour PX30 et RV1126 comme exemples.

<!-- Source EN PDF p.6, unit 17 -->

#### 1.3.1 Tests TCP {#131-tcp-testing}

<!-- Source EN PDF p.6, unit 18 -->

RV1126 -> PX30

<!-- Source EN PDF p.6, unit 19 -->

```text
[root@RV1126_RV1109:/]# iperf -c 192.168.1.101 -i 1 -t 10
------------------------------------------------------------
Client connecting to 192.168.1.101, TCP port 5001
TCP window size: 43.8 KByte (default)
------------------------------------------------------------
[ 3] local 192.168.1.100 port 48618 connected with 192.168.1.101 port 5001
[ ID] Interval Transfer Bandwidth
[ 3] 0.0- 1.0 sec 11.6 MBytes 97.5 Mbits/sec
[ 3] 1.0- 2.0 sec 11.0 MBytes 94.3 Mbits/sec
[ 3] 2.0- 3.0 sec 11.1 MBytes 93.3 Mbits/sec
[ 3] 3.0- 4.0 sec 11.3 MBytes 93.3 Mbits/sec
[ 3] 4.0- 5.0 sec 11.2 MBytes 94.4 Mbits/sec
[ 3] 5.0- 6.0 sec 11.3 MBytes 94.3 Mbits/sec
[ 3] 6.0- 7.0 sec 11.2 MBytes 94.3 Mbits/sec
[ 3] 7.0- 8.0 sec 11.3 MBytes 93.3 Mbits/sec
[ 3] 8.0- 9.0 sec 11.1 MBytes 94.3 Mbits/sec
[ 3] 9.0-10.0 sec 11.2 MBytes 93.3 Mbits/sec
[ 3] 0.0-10.0 sec 112 MBytes 94.0 Mbits/sec
```

<!-- Source EN PDF p.6, unit 20 -->

PX30 -> RV1126

<!-- Source EN PDF p.6, unit 21 -->

```text
[root@px30_64:/]# iperf -c 192.168.1.100 -i 1 -t 10
------------------------------------------------------------
Client connecting to 192.168.1.100, TCP port 5001
TCP window size: 45.0 KByte (default)
------------------------------------------------------------
[ 3] local 192.168.1.101 port 52690 connected with 192.168.1.100 port 5001
[ ID] Interval Transfer Bandwidth
[ 3] 0.0- 1.0 sec 11.5 MBytes 96.5 Mbits/sec
[ 3] 1.0- 2.0 sec 11.2 MBytes 94.4 Mbits/sec
[ 3] 2.0- 3.0 sec 11.4 MBytes 95.4 Mbits/sec
[ 3] 3.0- 4.0 sec 11.1 MBytes 93.3 Mbits/sec
[ 3] 4.0- 5.0 sec 11.2 MBytes 94.4 Mbits/sec
[ 3] 5.0- 6.0 sec 11.1 MBytes 93.3 Mbits/sec
[ 3] 6.0- 7.0 sec 11.4 MBytes 95.4 Mbits/sec
[ 3] 7.0- 8.0 sec 11.2 MBytes 94.4 Mbits/sec
[ 3] 8.0- 9.0 sec 11.1 MBytes 93.3 Mbits/sec
[ 3] 9.0-10.0 sec 11.2 MBytes 94.4 Mbits/sec
[ 3] 0.0-10.0 sec 113 MBytes 94.4 Mbits/sec
```

<!-- Source EN PDF p.7, unit 23 -->

#### 1.3.2 Tests UDP {#132-udp-testing}

<!-- Source EN PDF p.7, unit 24 -->

RV1126 -> PX30

<!-- Source EN PDF p.7, unit 25 -->

```text
[root@RV1126_RV1109:/]# iperf -c 192.168.1.101 -i 1 -t 10 -u -b 100M
------------------------------------------------------------
Client connecting to 192.168.1.101, UDP port 5001
Sending 1470 byte datagrams, IPG target: 112.15 us (kalman adjust)
UDP buffer size: 160 KByte (default)
------------------------------------------------------------
[ 3] local 192.168.1.100 port 48888 connected with 192.168.1.101 port 5001
[ ID] Interval Transfer Bandwidth
[ 3] 0.0- 1.0 sec 11.5 MBytes 96.3 Mbits/sec
[ 3] 1.0- 2.0 sec 11.4 MBytes 95.7 Mbits/sec
[ 3] 2.0- 3.0 sec 11.4 MBytes 95.9 Mbits/sec
[ 3] 3.0- 4.0 sec 11.4 MBytes 95.5 Mbits/sec
[ 3] 4.0- 5.0 sec 11.4 MBytes 95.6 Mbits/sec
[ 3] 5.0- 6.0 sec 11.4 MBytes 95.6 Mbits/sec
[ 3] 6.0- 7.0 sec 11.4 MBytes 95.6 Mbits/sec
[ 3] 7.0- 8.0 sec 11.4 MBytes 96.0 Mbits/sec
[ 3] 8.0- 9.0 sec 11.4 MBytes 95.7 Mbits/sec
[ 3] 9.0-10.0 sec 11.4 MBytes 95.6 Mbits/sec
[ 3] 0.0-10.0 sec 114 MBytes 95.7 Mbits/sec
[ 3] Sent 81437 datagrams
[ 3] Server Report:
[ 3] 0.0-10.0 sec 114 MBytes 95.7 Mbits/sec 0.000 ms 0/81437 (0%)
```

<!-- Source EN PDF p.7, unit 26 -->

PX30 -> RV1126

<!-- Source EN PDF p.7, unit 27 -->

```text
[root@px30_64:/]# iperf -c 192.168.1.100 -i 1 -t 10 -u -b 100M
------------------------------------------------------------
Client connecting to 192.168.1.100, UDP port 5001
Sending 1470 byte datagrams, IPG target: 112.15 us (kalman adjust)
UDP buffer size: 208 KByte (default)
------------------------------------------------------------
[ 3] local 192.168.1.101 port 41144 connected with 192.168.1.100 port 5001
[ ID] Interval Transfer Bandwidth
[ 3] 0.0- 1.0 sec 11.3 MBytes 95.0 Mbits/sec
[ 3] 1.0- 2.0 sec 11.4 MBytes 95.6 Mbits/sec
[ 3] 2.0- 3.0 sec 11.4 MBytes 95.6 Mbits/sec
[ 3] 3.0- 4.0 sec 11.3 MBytes 95.0 Mbits/sec
[ 3] 4.0- 5.0 sec 11.4 MBytes 96.0 Mbits/sec
[ 3] 5.0- 6.0 sec 11.2 MBytes 94.3 Mbits/sec
[ 3] 6.0- 7.0 sec 11.4 MBytes 95.6 Mbits/sec
[ 3] 7.0- 8.0 sec 11.4 MBytes 95.6 Mbits/sec
[ 3] 8.0- 9.0 sec 11.4 MBytes 95.7 Mbits/sec
[ 3] 0.0-10.0 sec 114 MBytes 95.4 Mbits/sec
[ 3] Sent 81133 datagrams
[ 3] Server Report:
[ 3] 0.0-10.0 sec 114 MBytes 95.4 Mbits/sec 0.000 ms 0/81133 (0%)
```

<!-- Source EN PDF p.8, unit 29 -->

#### 1.3.3 Test PING {#133-ping-test}

<!-- Source EN PDF p.8, unit 30 -->

RV1126 -> PX30

<!-- Source EN PDF p.8, unit 31 -->

```text
[root@RV1126_RV1109:/]# ping -s 65500 192.168.1.101 -c 100
PING 192.168.1.101 (192.168.1.101) 65500(65528) bytes of data.
65508 bytes from 192.168.1.101: icmp_seq=1 ttl=64 time=12.5 ms
65508 bytes from 192.168.1.101: icmp_seq=2 ttl=64 time=13.1 ms
65508 bytes from 192.168.1.101: icmp_seq=3 ttl=64 time=50.8 ms
65508 bytes from 192.168.1.101: icmp_seq=4 ttl=64 time=12.5 ms
65508 bytes from 192.168.1.101: icmp_seq=5 ttl=64 time=12.6 ms
65508 bytes from 192.168.1.101: icmp_seq=6 ttl=64 time=12.5 ms
.............................................................
65508 bytes from 192.168.1.101: icmp_seq=95 ttl=64 time=12.7 ms
65508 bytes from 192.168.1.101: icmp_seq=96 ttl=64 time=12.5 ms
65508 bytes from 192.168.1.101: icmp_seq=97 ttl=64 time=12.6 ms
65508 bytes from 192.168.1.101: icmp_seq=98 ttl=64 time=14.5 ms
65508 bytes from 192.168.1.101: icmp_seq=99 ttl=64 time=46.6 ms
65508 bytes from 192.168.1.101: icmp_seq=100 ttl=64 time=12.9 ms
--- 192.168.1.101 ping statistics ---
100 packets transmitted, 100 received, 0% packet loss, time 99155ms
rtt min/avg/max/mdev = 12.369/15.634/15.890/0.572 ms
```

<!-- Source EN PDF p.8, unit 32 -->

PX30 -> RV1126

<!-- Source EN PDF p.8, unit 33 -->

```text
[root@px30_64:/]# ping -s 65500 192.168.1.100 -c 100
PING 192.168.1.100 (192.168.1.100) 65500(65528) bytes of data.
65508 bytes from 192.168.1.100: icmp_seq=1 ttl=64 time=12.8 ms
65508 bytes from 192.168.1.100: icmp_seq=2 ttl=64 time=12.9 ms
65508 bytes from 192.168.1.100: icmp_seq=3 ttl=64 time=12.5 ms
65508 bytes from 192.168.1.100: icmp_seq=4 ttl=64 time=12.8 ms
65508 bytes from 192.168.1.100: icmp_seq=5 ttl=64 time=12.4 ms
65508 bytes from 192.168.1.100: icmp_seq=6 ttl=64 time=13.1 ms
65508 bytes from 192.168.1.100: icmp_seq=7 ttl=64 time=12.3 ms
65508 bytes from 192.168.1.100: icmp_seq=8 ttl=64 time=12.6 ms
.............................................................
65508 bytes from 192.168.1.100: icmp_seq=95 ttl=64 time=12.3 ms
65508 bytes from 192.168.1.100: icmp_seq=96 ttl=64 time=13.0 ms
65508 bytes from 192.168.1.100: icmp_seq=97 ttl=64 time=12.7 ms
65508 bytes from 192.168.1.100: icmp_seq=98 ttl=64 time=12.6 ms
65508 bytes from 192.168.1.100: icmp_seq=99 ttl=64 time=12.8 ms
65508 bytes from 192.168.1.100: icmp_seq=100 ttl=64 time=12.6 ms
--- 192.168.1.100 ping statistics ---
100 packets transmitted, 100 received, 0% packet loss, time 99184ms
rtt min/avg/max/mdev = 12.177/12.748/14.039/0.384 ms
```

<!-- Source EN PDF p.9, unit 35 -->

## 2. MRJII {#2-rgmii}

<!-- Source EN PDF p.9, unit 36 -->

### 2.1 Connexions matérielles {#21-hardware-connections}

<!-- Source EN PDF p.9, unit 37 -->

La connexion directe du RGMII est illustrée comme suit.

<!-- Source EN PDF p.9, unit 38 -->

```text
MAC0 --RGMII-- MAC1
TXD[3:0] --------- RXD[3:0]
TX_EN --------- RX_DV
TX_CLK --------- RX_CLK
RXD[3:0] --------- TXD[3:0]
RX_DV --------- TX_EN
RX_CLK --------- TX_CLK
```

<!-- Source EN PDF p.9, unit 39 -->

### 2.2 Configuration du logiciel {#22-software-configuration}

<!-- Source EN PDF p.9, unit 40 -->

En prenant deux connexions directes RK3399 comme exemple, il est nécessaire de produire une horloge TXC 125M, configurée en mode de sortie d'horloge. Ce patch est pour le noyau Linux 4.4.

<!-- Source EN PDF p.9, unit 41 -->

```diff
diff --git a/arch/arm64/boot/dts/rockchip/rk3399-sapphire.dtsi b/arch/arm64/boot/dts/rockchip/rk3399-sapphire.dtsi
index a4076b888f7d..27a853b48c8a 100644
--- a/arch/arm64/boot/dts/rockchip/rk3399-sapphire.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3399-sapphire.dtsi
@@ -216,17 +216,23 @@
 &gmac {
        phy-supply = <&vcc_phy>;
        phy-mode = "rgmii";
- clock_in_out = "input";
+ clock_in_out = "output";
        snps,reset-gpio = <&gpio3 15 GPIO_ACTIVE_LOW>;
        snps,reset-active-low;
        snps,reset-delays-us = <0 10000 50000>;
        assigned-clocks = <&cru SCLK_RMII_SRC>;
- assigned-clock-parents = <&clkin_gmac>;
+ assigned-clock-parents = <&cru SCLK_MAC>;
+ assigned-clock-rates = <125000000>;
        pinctrl-names = "default";
        pinctrl-0 = <&rgmii_pins>;
        tx_delay = <0x28>;
        rx_delay = <0x11>;
        status = "okay";
+
+ fixed-link {
+ speed = <1000>;
+ full-duplex;
+ }
 };
```

<!-- Source EN PDF p.10, unit 43 -->

### 2.3 Configuration de la ligne de retard {#23-delayline-configuration}

<!-- Source EN PDF p.10, unit 44 -->

Les interfaces RGMII nécessitent la configuration de Delayline. La pratique courante consiste à balayer cette fenêtre à travers le PHY, mais en mode MAC vers MAC, il n'y a pas de PHY, donc maintenant le TX Delayline est mesuré à l'aide d'un oscilloscope. Fermez la ligne de délai RX des deux MAC et ajustez la ligne de délai TX pour obtenir un délai compris entre 1,5 et 2ns.

<!-- Source EN PDF p.11, unit 45 -->

![Forme d'onde de phase TXC/TXD MAC-to-MAC — source FR PDF p.11](/docs/rockchip-mac-to-mac/assets/en-p11-figure1.webp)

*Forme d'onde de phase MAC à MAC TXC/TXD — source EN PDF p.11.*

{% endraw %}
