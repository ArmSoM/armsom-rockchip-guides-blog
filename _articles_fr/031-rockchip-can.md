---
title: 'Rockchip CAN : pilote, arborescence des périphériques et guide SocketCAN'
description: 'Guide Rockchip CAN complet : sélection du pilote, propriétés DTS, configuration du noyau, commandes SocketCAN, dépannage et formules de bit-timing.'
translation_key: 031-rockchip-can
slug: 031-rockchip-can
lang: fr
date: '2026-10-15'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products:
- Sige7
- Sige5
- CM5
- AIM7
- AIM5
tags:
- CAN
- SocketCAN
- Arborescence des périphériques
- Rockchip
- RK3576
keywords: ArmSoM Rockchip CAN SocketCAN RK3576 RK3588 arborescence de périphérique
excerpt: Pilote, arborescence des périphériques, test SocketCAN et référence de synchronisation des bits du guide du développeur Rockchip CAN V1.3.0.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip CAN : pilote, arborescence des périphériques et guide SocketCAN

Il s'agit d'une référence de plate-forme, et non d'une affirmation selon laquelle chaque carte ArmSoM expose un connecteur CAN ou possède un émetteur-récepteur prêt à l'emploi. Sige7/AIM7 utilise RK3588; Sige5/CM5/AIM5 utilise RK3576. Correspond au schéma exact de la carte, pinmux, le câblage de puissance/de veille du émetteur-récepteur et le BSP libéré. La source liste le noyau 5.10 pour RK3588 et 6.1 pour RK3576; elle ne certifie pas une image ArmSoM particulière. Aucun test matériel ArmSoM n'a été effectué.

Source de référence : *Guide du développeur Rockchip CAN*, RK-KF-YF-C44, V1.3.0, 2025-10-09. Les fichiers chinois et anglais fournis font tous deux 9 pages et ne contiennent aucune figure technique indépendante ; aucun chiffre n’a donc été extrait. La couverture/les documents juridiques, le public visé et l'historique des révisions sont délibérément omis. [Notes éditoriales](/docs/rockchip-can/EDITORIAL-NOTES.md).

## 1. pilote CAN {#1-can-driver}

### 1.1 Fichiers du pilote {#11-driver-files}

| SoC | Fichier du pilote |
| --- | --- |
| RV1126/RV1109 | `drivers/net/can/rockchip/rockchip_can.c` |
| RK3568/RK3588 | `drivers/net/can/rockchip/rk3568_can.c` |
| RK3562 | `drivers/net/can/rockchip/rk3562_can.c` |
| RK3576/RK3506/RV1126B | `drivers/net/can/rockchip/rk3576_can.c` |

### 1.2 Configuration du nœud DTS {#12-dts-node-configuration}

```dts
interrupts = <GIC_SPI 100 IRQ_TYPE_LEVEL_HIGH>;

assigned-clocks = <&cru CLK_CAN>;
assigned-clock-rates = <200000000>;
clocks = <&cru CLK_CAN>, <&cru PCLK_CAN>;
clock-names = "baudclk", "apb_pclk";

&can {
    pinctrl-names = "default";
    pinctrl-0 = <&canm0_pins>;
    status = "okay";
};
```

L'interruption est générée une fois la conversion terminée. La source recommande une horloge CAN 300 MHz pour un débit de 1 Mbit/s pour une meilleure stabilité du signal ; 200 MHz suffit en dessous de 1 Mbit/s. Choisissez un multiple pair du taux cible lorsque cela est possible afin que le taux puisse être divisé avec précision.

Les chaînes de compatibilité sont `"rockchip,can-1.0"` pour RV1126/RV1109, `"rockchip,rk3568-can-2.0"` pour RK3568, `"rockchip,can-2.0"` pour RK3588, `"rockchip,rk3562-can"` pour RK3562, `"rockchip,rk3576-can"` pour RK3576/RK3506 et `"rockchip,rv1126b-can"` pour RV1126B.

```dts
&can0 { rockchip,rx-max-data = <4>; };
&can0 { rockchip,auto-retx-cnt = <100>; };
&can0 {
    dmas = <&dmac0 20>;
    dma-names = "rx";
};
```

`rx-max-data = <4>` est approprié pour les champs CAN classiques (le champ RX supporte 8) et donne une profondeur de 64 FIFO RX. Pour les cadres CAN FD, la source utilise 18 (RX supporte 64) et 14 cadres FIFO. `auto-retx-cnt` par défaut pour une réessayer illimitée lorsqu'elle est omise; `1` via `0xffff` arrête de réessayer au seuil configuré. RX DMA est optionnel : supprimer les propriétés DMA pour l'éviter. RV1126B supporte DMA. Configurer la fonction CAN-H/CAN-L IOMUX pour CAN.

### 1.3 Configuration du noyau {#13-kernel-configuration}

Activer le contrôleur Rockchip CAN à partir de **Support réseau → Support sous-système de bus CAN → pilotes de périphériques CAN → Pilotes plate-forme CAN avec support Netlink**. La source donne:

```text
CONFIG_CAN_RK3562=y
CONFIG_CAN_RK3576=y
```

Les dépendances Kconfig pertinentes sont `NET=y && CAN=y && CAN_DEV=y && ARCH_ROCKCHIP=y`.

## 2. LES ESSAIS DE COMMUNICATION {#2-can-communication-test-tools}

`canutils` fournit `canconfig` (taux d'interface/mode), `candump` (cadres récepteurs/impression hexadécimaux), `canecho` (cadres reçus de nouveau), `cansend` (envoyer un cadre) et `cansequence` (valeurs d'accroissement d'envoi/de vérification). Utiliser l'utilitaire `iproute2` `ip` complet: BusyBox `ip` ne supporte pas les opérations CAN. Pour Buildroot, activez :

```text
BR2_PACKAGE_CAN_UTILS=y
BR2_PACKAGE_IPROUTE2=y
```

## 3. Interface de commande commune {#3-common-command-interface}

```sh
# List devices
ifconfig -a

# Stop, configure 500 kbit/s, inspect, then start
ip link set can0 down
ip link set can0 type can bitrate 500000
ip -details -statistics link show can0
ip link set can0 up

# Standard data / remote frames
cansend can0 123#DEADBEEF
cansend can0 123#R

# Extended data / remote frames
cansend can0 00000123#12345678
cansend can0 00000123#R

# Receive
candump can0
```

## 4. Dépannage {#4-troubleshooting}

### 4.1 Impossible d'envoyer ou de recevoir {#41-cannot-send-or-receive}

Activer le bouclage du contrôleur après le démarrage de CAN ; utilisez l’adresse de base DTS CAN réelle.

```sh
io -4 0xfe580000 0x8415
```

Si `candump` reçoit une trame `cansend` suivante en bouclage, le contrôleur fonctionne. Inspectez ensuite l'IOMUX, le câblage physique, la résistance de terminaison de 120 ohms et l'émetteur-récepteur.

### 4.2 Panne intermittente {#42-intermittent-failure}

Vérifiez le taux réellement calculé, puis ajustez l'horloge d'entrée si elle est inexacte :

```sh
ip -details -statistics link show can0
```

Gardez les points d’échantillonnage cohérents sur le même réseau CAN pour améliorer la stabilité.

## 5. Calcul de la vitesse bit et du point d'échantillonnage {#5-bit-rate-and-sampling-point-calculation}

Le pilote calcule les valeurs à partir de l'horloge d'entrée et du taux demandé. La recommandation du CiA utilisée par la source est la suivante :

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

Recherchez `brq`, `tseg1` et `tseg2` dans le registre CAN `BITTIMING` du SoC TRM cible. Confirmez les formules et enregistrez les largeurs de champ par rapport au noyau et au TRM correspondants avant de modifier un BSP.
{% endraw %}
