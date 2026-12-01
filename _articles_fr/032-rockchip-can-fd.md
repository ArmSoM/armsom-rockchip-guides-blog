---
title: 'Rockchip CAN FD : Guide DTS, SocketCAN, BRS et TDC'
description: 'Guide complet de Rockchip CAN FD : pilote RK3576, arborescence des périphériques, commandes SocketCAN FD, dépannage, chronométrage des bits et configuration TDC en boucle.'
translation_key: 032-rockchip-can-fd
slug: 032-rockchip-can-fd
lang: fr
date: '2026-10-15'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products:
- Sige5
- CM5
- AIM5
tags:
- PEUT FD
- SocketCAN
- RK3576
- BRS
- TDC
keywords: ArmSoM Rockchip CAN FD RK3576 SocketCAN BRS TDC
excerpt: RK3576 CAN FD driver, DTS, SocketCAN, BRS et référence TDC de Rockchip CAN FD Developer Guide V1.3.0.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip CAN FD : Guide DTS, SocketCAN, BRS et TDC

Il s'agit d'une référence de plate-forme pour la famille de RK3576/RK3506/RV1126B supportée par la source. Sur ArmSoM, il peut être pertinent pour Sige5, CM5 et AIM5 (RK3576), mais cela ne crée pas une interface CAN FD au niveau de la carte. Confirmer schéma, émetteur-récepteur, pinmux, terminaison, horloge et le 6.1 BSP libéré. Aucun test matériel ArmSoM n'a été effectué.

Source de référence : *Guide du développeur Rockchip CAN FD*, RK-KF-YF-162, V1.3.0, 08/04/2025. La source chinoise compte 9 pages et la source anglaise 11 pages car son historique de révision occupe une page séparée ; le contenu technique est aligné. Les deux ne contiennent aucune donnée technique indépendante. La couverture/le matériel juridique, le public visé et l’historique des révisions sont omis. [Notes éditoriales](/docs/rockchip-can-fd/EDITORIAL-NOTES.md).

## 1. pilote CAN FD {#1-can-fd-driver}

### 1.1 Fichier pilote et DTS {#11-driver-file-and-dts}

```text
drivers/net/can/rockchip/rk3576_canfd.c
```

```dts
interrupts = <GIC_SPI 121 IRQ_TYPE_LEVEL_HIGH>;
clocks = <&cru CLK_CAN0>, <&cru HCLK_CAN0>;
clock-names = "baudclk", "apb_pclk";
resets = <&cru SRST_CAN0>, <&cru SRST_H_CAN0>;
reset-names = "can", "can-apb";

&can0 {
    assigned-clocks = <&cru CLK_CAN0>;
    assigned-clock-rates = <200000000>;
    pinctrl-names = "default";
    pinctrl-0 = <&can0m0_pins>;
    status = "okay";
};
```

L'interruption suit la fin de la conversion. Les propriétés de l'horloge changent d'horloge et les propriétés de réinitialisation réinitialisent le bus. Configurez CAN-H/CAN-L IOMUX pour la fonction CAN.

```dts
&can0 { rockchip,rx-max-data = <4>; };
&can0 { rockchip,auto-retx-cnt = <100>; };
&can0 {
    dmas = <&dmac0 20>;
    dma-names = "rx";
};
```

Pour les trames CAN classiques, `<4>` permet la prise en charge de 8 octets RX et donne 64 entrées RX FIFO. Les trames CAN FD peuvent utiliser `<18>` (prise en charge de l'octet RX 64) et donner 14 trames FIFO. En cas d'omission, les tentatives d'émission sont illimitées ; `1` à `0xffff` limite les tentatives. RX DMA est facultatif ; supprimez les deux propriétés DMA pour les désactiver.

### 1.2 Noyau et outils de test {#12-kernel-and-test-tools}

```text
+CONFIG_CAN=y
+CONFIG_CANFD_RK3576=y
BR2_PACKAGE_CAN_UTILS=y
BR2_PACKAGE_IPROUTE2=y
```

`canutils` contient `canconfig`, `candump`, `canecho`, `cansend` et `cansequence` ; utilisez le `iproute2` complet, pas BusyBox `ip`.

### 1.3 Configurer, envoyer et recevoir {#13-configure-send-and-receive}

```sh
ifconfig -a
ip link set can0 down
ip link set can0 type can bitrate 1000000 dbitrate 3000000 fd on
ip -details link show can0
ip link set can0 up

# CAN FD standard and extended data frames
cansend can0 123##1DEADBEEF
cansend can0 00000123##1DEADBEEF
candump can0 &
```

Le premier débit est le segment d'arbitrage (ici 1 Mbit/s) ; `dbitrate` est le segment de données (ici 3 Mbit/s).

### 1.4 Commandes communes CAN/CAN FD {#14-common-cancan-fd-commands}

```sh
ip link set can0 down
ip link set can0 type can bitrate 500000 sample-point 0.8 dbitrate 2000000 dsample-point 0.8 fd on
ip -details -statistics link show can0
ip link set can0 up
echo 4096 > /sys/class/net/can0/tx_queue_len
candump can0 &

# Classic CAN: extended, standard, remote-standard, remote-extended
cangen can0 -g 1 -e -I i -L i -D r
cangen can0 -g 1 -I i -L i -D r
cangen can0 -g 1 -R -I i -L i -D r
cangen can0 -g 1 -e -R -I i -L i -D r

# CAN FD without bitrate switching: extended then standard
cangen can0 -g 1 -e -f -I i -L i -D i
cangen can0 -g 1 -e -f -I r -L i -D r
cangen can0 -g 1 -f -I i -L i -D i
cangen can0 -g 1 -f -I r -L i -D r

# CAN FD BRS: extended then standard
cangen can0 -g 1 -e -f -b -I i -L i -D i
cangen can0 -g 1 -e -f -b -I r -L i -D r
cangen can0 -g 1 -f -b -I i -L i -D i
cangen can0 -g 1 -f -b -I r -L i -D r
```

## 2. Dépannage {#2-troubleshooting}

### 2.1 Impossible d'envoyer ou de recevoir {#21-cannot-send-or-receive}

```sh
ip link set can0 down
ip link set can0 type can bitrate 500000 sample-point 0.8 dbitrate 2000000 dsample-point 0.8 fd on loopback on
ip -details -statistics link show can0
ip link set can0 up
echo 4096 > /sys/class/net/can0/tx_queue_len
candump can0 &
```

Si le bouclage permet à `candump` de recevoir une trame envoyée, inspectez l'IOMUX, le câblage, la terminaison de 120 ohms et l'émetteur-récepteur. Pour les pannes intermittentes, utilisez `ip -details -statistics link show can0` pour vérifier le taux réel et maintenir la cohérence des points d'échantillonnage sur tout le réseau.

## 3. Taux de bit et point d'échantillonnage {#3-bit-rate-and-sampling-point}

```c
/* Use CiA recommended sample points */
if (bt->sample_point) {
    sample_point_nominal = bt->sample_point;
} else {
    if (bt->bitrate > 800000)
        sample_point_nominal = 750;
    else if (bt->bitrate > 500000)
        sample_point_nominal = 800;
    else
        sample_point_nominal = 875;
}
```

```text
BitRate = clk_can / (2 *(brq + 1) / ((tseg2 + 1) + (tseg1 + 1) + 1)
Sample = (1 + (tseg1 + 1)) / (1 + (tseg1 + 1) + (tseg2 + 1))
```

`brq`, `tseg1` et `tseg2` sont dans le registre CAN cible `BITTIMING`. Vérifiez toutes les limites de champ dans le TRM/BSP correspondant.

## 4. Variation de vitesse et TDC {#4-speed-variation-and-tdc}

La source avertit que les vitesses supérieures à 5 Mbit/s peuvent devenir instables. Mesurer le délai de boucle avant de configurer TDC :

```sh
io -4 0x2ac00108 0x80
cansend 001#aaaaaaaa
io -4 0x2ac00110
```

La valeur lue depuis `0x2ac00110` est le délai de boucle. Configurez ensuite TDC :

```sh
io -4 0x2ac00108 0x19
```

Réglez `tdc_offset` sur la moitié du délai de boucle mesuré et activez `tdc_enable`. Reportez-vous au registre cible TRM CANFD `RKCAN_FD_TDC`, puis implémentez la valeur finale dans la configuration `tdc` dans `rk3576_canfd_set_bittiming()`. Gardez les points d'échantillonnage cohérents sur un réseau CAN FD à vitesse variable, sinon la réception des bits BRS peut échouer.

```sh
ip link set can0 type can bitrate 500000 sample-point 0.8 dbitrate 2000000 dsample-point 0.8 fd on
```
{% endraw %}
