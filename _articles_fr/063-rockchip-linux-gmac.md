---
title: 'Rockchip Linux GMAC : Guide complet de débogage PHY, adresse MAC, PTP et TX/RX'
description: Référence complète couvrant les pilotes GMAC/PHY, DTS, registres, adresses MAC, bouclage, RGMII, LED, WOL, Jumbo Frames, PTP et analyse des défauts.
translation_key: 063-rockchip-linux-gmac
slug: 063-rockchip-linux-gmac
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
excerpt: Référence complète couvrant les pilotes GMAC/PHY, DTS, registres, adresses MAC, bouclage, RGMII, LED, WOL, Jumbo Frames, PTP et analyse des défauts.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux GMAC : Guide complet de débogage PHY, adresse MAC, PTP et TX/RX

## Applicabilité d’ArmSoM {#armsom-applicability}

Il s'agit d'une référence de plate-forme Rockchip, et non d'un rapport de test matériel ArmSoM. L'adaptation nécessite de vérifier l'interface Ethernet de la carte particulière, le PHY, l'alimentation, la réinitialisation, l'IOMUX, les horloges de référence et le SDK/BSP cible. Il n'établit pas de support sur chaque carte ArmSoM. Aucune validation matérielle n'a été effectuée. Tous les journaux sources, les chiffres de débit et les résultats de synchronisation sont des exemples de sources et non des mesures ArmSoM.

La source couvre les puces Rockchip avec Linux 3.10 / 4.4 / 4.19. Les deux PDF sont V1.0.0 et 12 pages. Le chinois suit l'original chinois ; L'anglais suit l'original anglais ; Le russe traduit le texte anglais complet. La section de test des signaux matériels uniquement en chinois est fournie en tant que supplément clairement attribué. Aucune des deux sources ne contient d’illustrations techniques.

> Mises en garde concernant la source : plusieurs numéros de référence croisée horloge/RGMII sont incohérents ; le chemin Linux 3.10 indique driver/net plutôt que drivers/net. La relation entre MTU 9000 et ping -s 9000 nécessite une vérification. La formulation du diagnostic Link concernant la déconnexion du MDC/MDIO et la connexion directe à un PC est ambiguë : ne câblez pas les broches MDC/MDIO à un port Ethernet du PC sur cette base. Les informations originales sont conservées pour examen.

[Notes éditoriales](/docs/rockchip-linux-gmac/EDITORIAL-NOTES.md) · [ArmSoM Docs](https://docs.armsom.org/)

## Portée du produit source {#source-product-scope}

| Jeu de puces | Version du noyau |
| --- | --- |
| Rockchip | 3.10 / 4.4 / 4.19 |

<!-- source: EN PDF p3; unit 0 -->

## 1. Lieu du code {#1---code-location}

<!-- source: EN PDF p3; unit 1 -->

Le code de pilote lié au matériel pour le module Ethernet comprend principalement GMAC et PHY. Le pilote PHY utilise généralement un pilote PHY universel; s'il est nécessaire de modifier des registres spéciaux, veuillez utiliser le pilote PHY correspondant, et le code est situé dans les pilotes/net/phy. De plus, RK322x/RK3328 est livré avec une puce PHY intégrée de 100M.

<!-- source: EN PDF p3; unit 2 -->

Linux 3.10 Pilote de code du pilote GMAC/net/ethernet/rockchip/gmac/*

<!-- source: EN PDF p3; unit 3 -->

Autre code du pilote GMAC du noyau pour les versions supérieures à 3.10, l'emplacement du code du pilote GMAC est

<!-- source: EN PDF p3; unit 4 -->

pilotes/net/ethernet/stmicro/stmmac/*

<!-- source: EN PDF p3; unit 5 -->

Code du pilote EPHY interne RK drivers/net/phy/rockchip.c

<!-- source: EN PDF p3; unit 6 -->

## 2. DTS {#2---dts}

<!-- source: EN PDF p3; unit 7 -->

La configuration DTS fait référence à :

<!-- source: EN PDF p3; unit 8 -->

Documentation/devicetree/bindings/net/rockchip-dwmac.txt

<!-- source: EN PDF p4; unit 9 -->

```text
gmac: ethernet@ff290000 {
      compatible = "rockchip,rk3288-gmac";
      reg = <0xff290000 0x10000>;

      interrupts = <GIC_SPI 27 IRQ_TYPE_LEVEL_HIGH>;
      interrupt-names = "macirq";
      rockchip,grf = <&grf>;
      clocks = <&cru SCLK_MAC>,
           <&cru SCLK_MAC_RX>, <&cru SCLK_MAC_TX>,
           <&cru SCLK_MACREF>, <&cru SCLK_MACREF_OUT>,
           <&cru ACLK_GMAC>, <&cru PCLK_GMAC>;
      clock-names = "stmmaceth",
           "mac_clk_rx", "mac_clk_tx",
           "clk_mac_ref", "clk_mac_refout",
           "aclk_mac", "pclk_mac";
      phy-mode = "rgmii";

      pinctrl-names = "default";
      pinctrl-0 = <&rgmii_pins /*&rmii_pins*/>;

      clock_in_out = "input";
      snps,reset-gpio = <&gpio4 7 0>;
      snps,reset-active-low;
      snps,reset-delays-us = <0 10000 1000000>;

      assigned-clocks = <&cru SCLK_MAC>;
      assigned-clock-parents = <&ext_gmac>;
      tx_delay = <0x30>;
      rx_delay = <0x10>;


      status = "ok";
};
```

<!-- source: EN PDF p4; unit 10 -->

La configuration au niveau de la carte nécessite une attention particulière aux éléments suivants :

<!-- source: EN PDF p4; unit 11 -->

Mode physique : principalement divisé en modes RMII et RGMII

<!-- source: EN PDF p4; unit 12 -->

snps,reset-gpio : La broche de réinitialisation matérielle de PHY

<!-- source: EN PDF p4; unit 13 -->

snps,reset-delays-us: Le timing de remise à zéro de PHY, les trois fois représentent le timing de remise à zéro de différents stades de PHY, qui sont différents pour différents PHY. Si l'attribut snps,reset-active-low est utilisé, cela signifie que les trois fois représentent le temps où la broche de réinitialisation est tirée en haut, tiré en bas, puis tiré en haut; si l'attribut snps,reset-active-high est utilisé, c'est le contraire

<!-- source: EN PDF p4; unit 14 -->

phy-supply : si l'alimentation électrique du PHY est une méthode d'alimentation constante, elle n'a pas besoin d'être configurée ; sinon, le régulateur correspondant doit être configuré

<!-- source: EN PDF p4; unit 15 -->

Configuration de l'horloge : Veuillez vous référer au chapitre 3 de ce document

<!-- source: EN PDF p4; unit 16 -->

pinctrl: Les configurations sont différentes entre les modes RGMII et RMII, et pour les modes horloge, si la broche est une broche horloge de sortie, la force motrice de cette broche est généralement différente. Par exemple, en mode RMII, lorsque la broche ref_clock sort de l'horloge, la force de conduite est aussi configurée pour être plus grande

<!-- source: EN PDF p4; unit 17 -->

tx_delay/rx_delay: Cet attribut doit être configuré en mode RGMII, veuillez vous référer au chapitre 8 de la ligne de retard RGMII dans ce document

<!-- source: EN PDF p5; unit 18 -->

En raison de la variété de configurations sous différents modes pour différentes puces, veuillez vous référer à un autre document Rockchip_Developer_Guide_Linux_GMAC_Mode_Configuration_EN.pdf.

<!-- source: EN PDF p5; unit 19 -->

## 3. Déboguage PHY Enregistrer Lire et écrire {#3---debugging-phy-register-read-and-write}

<!-- source: EN PDF p5; unit 20 -->

Le pilote fournit des interfaces pour la lecture et l'écriture des registres, et il existe actuellement deux ensembles d'interfaces sur différentes versions du noyau. Chemin: /sys/bus/mdio_bus/devices/stmmac-0:00 , où stmmac-0:00 indique que l'adresse PHY est 0.

<!-- source: EN PDF p5; unit 21 -->

### 3.1Linux 3.10 {#31---linux-310}

<!-- source: EN PDF p5; unit 22 -->

```text
/sys/bus/mdio_bus/devices/stmmac-0:00/phy_reg
/sys/bus/mdio_bus/devices/stmmac-0:00/phy_regValue
```

<!-- source: EN PDF p5; unit 23 -->

Écrire

<!-- source: EN PDF p5; unit 24 -->

Par exemple, pour écrire 0xabcd dans Reg0

<!-- source: EN PDF p5; unit 25 -->

```text
echo 0x00 > /sys/bus/mdio_bus/devices/stmmac-0:00/phy_reg
echo 0xabcd > /sys/bus/mdio_bus/devices/stmmac-0:00/phy_regValue
```

<!-- source: EN PDF p5; unit 26 -->

Lire

<!-- source: EN PDF p5; unit 27 -->

Par exemple, pour lire la valeur de Reg0

<!-- source: EN PDF p5; unit 28 -->

```text
echo 0x00 > /sys/bus/mdio_bus/devices/stmmac-0:00/phy_reg
cat /sys/bus/mdio_bus/devices/stmmac-0:00/phy_regValue
```

<!-- source: EN PDF p5; unit 29 -->

### 3.2 Autres versions {#32---other-versions}

<!-- source: EN PDF p5; unit 30 -->

```text
/sys/bus/mdio_bus/devices/stmmac-0:00/phy_registers
```

<!-- source: EN PDF p5; unit 31 -->

Écrire

<!-- source: EN PDF p5; unit 32 -->

Par exemple, pour écrire 0xabcd dans Reg0 :

<!-- source: EN PDF p5; unit 33 -->

```text
echo 0x00 0xabcd > /sys/bus/mdio_bus/devices/stmmac-0:00/phy_registers
```

<!-- source: EN PDF p5; unit 34 -->

Lire

<!-- source: EN PDF p5; unit 35 -->

```text
cat /sys/bus/mdio_bus/devices/stmmac-0:00/phy_registers
```

<!-- source: EN PDF p5; unit 36 -->

Cette commande lira tous les registres de 0 à 31, afin que vous puissiez afficher les valeurs des registres correspondants.

<!-- source: EN PDF p6; unit 37 -->

## 4. Adresse MAC {#4---mac-address}

<!-- source: EN PDF p6; unit 38 -->

La stratégie actuelle de lecture des adresses MAC priorise l'adresse MAC au sein du DTB (à laquelle uboot écrit aussi), suivie de l'adresse MAC brûlée dans la BID. Si cette adresse est conforme aux spécifications, elle est utilisée; si elle ne se conforme pas ou n'est pas brûlée, une adresse générée au hasard est utilisée (l'adresse MAC changera lors du redémarrage). Dans les versions de RK3399, RK3328/RK3228H, et plus tard, la stratégie a été affinée: la priorité est donnée à l'adresse MAC brûlée dans la BID ou le stockage du fournisseur. Si cette adresse est conforme aux spécifications, elle est utilisée; si elle ne se conforme pas ou n'est pas brûlée, une adresse MAC générée au hasard est enregistrée à la partition du Vendeur et utilisée, qui ne sera pas perdue lors du redémarrage ou de la réinitialisation en usine.

<!-- source: EN PDF p6; unit 39 -->

Document de référence de l'outil de gravure d'adresses MAC : Rockchip_User_Guide_RKDevInfoWriteTool_EN.pdf.

<!-- source: EN PDF p6; unit 40 -->

## 5. Essai de loopback {#5---loopback-testing}

<!-- source: EN PDF p6; unit 41 -->

Les tests de loopback concernent principalement les boucles MAC et PHY, pour des détails précis se référer au document « Rockchip_Developer_Guide_Linux_GMAC_RGMII_Delayline_EN.pdf », qui fournit des explications pour les nœuds phy_lb et mac_lb.

<!-- source: EN PDF p6; unit 42 -->

## 6. RGMII Retard {#6---rgmii-delayline}

<!-- source: EN PDF p6; unit 43 -->

L'interface RGMII fournit des lignes de retard tx et rx pour ajuster le timing RGMII. Pour obtenir le Delayline RGMII approprié, veuillez vous référer au document « Rockchip_Developer_Guide_Linux_GMAC_RGMII_Delayline_CN.pdf ».

<!-- source: EN PDF p6; unit 44 -->

## 7. Lumières à DEL {#7---led-lights}

<!-- source: EN PDF p6; unit 45 -->

PHY a son propre contrôle LED. Voici les configurations macphy pour RK3228 et RK3328. Pour les autres PHY externes, veuillez consulter leurs fiches techniques respectives. Voici les configurations LED pour RK3228 et RK3328:

<!-- source: EN PDF p6; unit 46 -->

RK3228: Il est nécessaire d'appliquer le patch kernel_4.4_rk322x_phy_led_control.patch .

<!-- source: EN PDF p6; unit 47 -->

RK3328 : En configurant l'iomux dans les dts, par exemple, en contrôlant le led via rx et le lien, puis en configureant la pinctrl correspondante.

<!-- source: EN PDF p7; unit 48 -->

```text
phy: phy@0 {
      compatible = "ethernet-phy-id1234.d400", "ethernet-phy-ieee802.3-c22";
      reg = <0>;

      clocks = <&cru SCLK_MAC2PHY_OUT>;
      resets = <&cru SRST_MACPHY>;
      pinctrl-names = "default";
      pinctrl-0 = <&fephyled_rxm1 &fephyled_linkm1>;
      phy-is-integrated;
};
```

<!-- source: EN PDF p7; unit 49 -->

## 8. WOL {#8---wol}

<!-- source: EN PDF p7; unit 50 -->

La fonctionnalité de Wake On Lan varie dans les registres de configuration pour chaque PHY. Les correctifs actuellement inclus englobent RTL8211E/F et RTL8201F.

<!-- source: EN PDF p7; unit 51 -->

## 9. Connexion directe MAC à MAC {#9---mac-to-mac-direct-connection}

<!-- source: EN PDF p7; unit 52 -->

Se référer au document « Rockchip_Developer_Guide_Linux_MAC_TO_MAC_EN.pdf ».

<!-- source: EN PDF p7; unit 53 -->

## 10. Cadre Jumbo {#10---jumbo-frame}

<!-- source: EN PDF p7; unit 54 -->

À partir de la puce RV1126/1109, Jumbo Frame 9K est disponible et nécessite que le réseau de test MTU soit configuré à 9000. Voici les résultats des essais :

<!-- source: EN PDF p7; unit 55 -->

```text
<pre>[root@Puma:/]# ping -s 9000 192.168.1.100
PING 192.168.1.100 (192.168.1.100) 9000(9028) bytes of data.

9008 bytes from 192.168.1.100: icmp_seq=1 ttl=64 time=0.784 ms
9008 bytes from 192.168.1.100: icmp_seq=2 ttl=64 time=0.675 ms
9008 bytes from 192.168.1.100: icmp_seq=3 ttl=64 time=0.666 ms
9008 bytes from 192.168.1.100: icmp_seq=4 ttl=64 time=0.656 ms
9008 bytes from 192.168.1.100: icmp_seq=5 ttl=64 time=0.677 ms
9008 bytes from 192.168.1.100: icmp_seq=6 ttl=64 time=0.637 ms
9008 bytes from 192.168.1.100: icmp_seq=7 ttl=64 time=0.641 ms
9008 bytes from 192.168.1.100: icmp_seq=8 ttl=64 time=0.692 ms
9008 bytes from 192.168.1.100: icmp_seq=9 ttl=64 time=0.656 ms
```

<!-- source: EN PDF p8; unit 56 -->

## 11.   PTP1588 {#11---ptp1588}

<!-- source: EN PDF p8; unit 57 -->

À partir de la puce RV1126/1109, PTP1588 est pris en charge. Voici les résultats des essais :

<!-- source: EN PDF p8; unit 58 -->

### 11.1 PC maître et esclave RK {#111---pc-master-and-rk-slave}

<!-- source: EN PDF p8; unit 59 -->

```text
ubuntu@thinkpad: sudo ptp4l -i enp0s31f6 -m -H
ptp4l[1790161.443]: selected /dev/ptp0 as PTP clock

ptp4l[1790161.443]: port 1: INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[1790161.443]: port 0: INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[1790168.489]: port 1: LISTENING to MASTER on ANNOUNCE_RECEIPT_TIMEOUT_EXPIRES
ptp4l[1790168.489]: selected local clock 54e1ad.fffe.dfa454 as best master
ptp4l[1790168.490]: assuming the grand master role
```

<!-- source: EN PDF p8; unit 60 -->

```text
[root@Puma:/]# ptp4l -i eth0 -m -H -s
ptp4l[39.868]: selected /dev/ptp0 as PTP clock

[  39.871092] rk_gmac-dwmac ffc40000.ethernet eth0: stmmac_hwtstamp_set config flags:0x0,
tx_type:0x1, rx_filter:0xc
[  39.872029] stmmac_hwtstamp_set, value: 0x17e03
ptp4l[39.870]: port 1: INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[39.871]: port 0: INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[41.251]: port 1: new foreign master 54e1ad.fffe.dfa454-1
[  43.817340] rk_gmac-dwmac ffc40000.ethernet eth0: stmmac_hwtstamp_set config flags:0x0,
tx_type:0x1, rx_filter:0xc
[  43.818262] stmmac_hwtstamp_set, value: 0x17e03
ptp4l[45.251]: selected best master clock 54e1ad.fffe.dfa454
ptp4l[45.251]: port 1: LISTENING to UNCALIBRATED on RS_SLAVE
ptp4l[49.251]: master offset -1608 s0 freq +0 path delay 5691
ptp4l[50.251]: master offset -5579 s0 freq +0 path delay 9435

ptp4l[51.251]: master offset -4831 s2 freq +748 path delay 9435
ptp4l[51.251]: port 1: UNCALIBRATED to SLAVE on MASTER_CLOCK_SELECTED
ptp4l[52.251]: master offset 12189 s2 freq +12937 path delay 7563
ptp4l[53.251]: master offset 14413 s2 freq +18818 path delay 8287
ptp4l[54.251]: master offset 10712 s2 freq +19441 path delay 8861
ptp4l[55.251]: master offset 7185 s2 freq +19127 path delay 8861
ptp4l[56.251]: master offset 3234 s2 freq +17332 path delay 9435
ptp4l[57.251]: master offset 1787 s2 freq +16855 path delay 9454
ptp4l[58.251]: master offset 785 s2 freq +16389 path delay 9454
ptp4l[59.251]: master offset 89 s2 freq +15928 path delay 9473
ptp4l[60.251]: master offset 31 s2 freq +15897 path delay 9454
ptp4l[61.251]: master offset -71 s2 freq +15804 path delay 9454

ptp4l[62.251]: master offset -100 s2 freq +15754 path delay 9406
ptp4l[63.251]: master offset -27 s2 freq +15797 path delay 9406
ptp4l[64.251]: master offset -69 s2 freq +15747 path delay 9395
ptp4l[65.251]: master offset 29 s2 freq +15824 path delay 9395
ptp4l[66.251]: master offset -73 s2 freq +15731 path delay 9395
ptp4l[67.251]: master offset 32 s2 freq +15814 path delay 9388
ptp4l[68.251]: master offset -20 s2 freq +15772 path delay 9388
ptp4l[69.251]: master offset -104 s2 freq +15682 path delay 9395
ptp4l[70.251]: master offset -56 s2 freq +15699 path delay 9395
ptp4l[71.251]: master offset 24 s2 freq +15762 path delay 9388
ptp4l[72.251]: master offset 11 s2 freq +15756 path delay 9395
```

<!-- source: EN PDF p9; unit 61 -->

<!-- source: EN PDF p9; unit 62 -->

### 11.2 Maître RK et esclave PC {#112---rk-master-and-pc-slave}

<!-- source: EN PDF p9; unit 63 -->

```text
[root@Puma:/]# ptp4l -i eth0 -m -H
ptp4l[15.668]: selected /dev/ptp0 as PTP clock
ptp4l[15.670]: port 1: INITIALIZING to LISTENING on INIT_COMPLETE

ptp4l[15.670]: port 0: INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[22.120]: port 1: LISTENING to MASTER on ANNOUNCE_RECEIPT_TIMEOUT_EXPIRES
ptp4l[22.120]: selected local clock aadc46.fffe.5da6d9 as best master
ptp4l[22.121]: assuming the grand master role
```

<!-- source: EN PDF p9; unit 64 -->

```text
ubuntu@thinkpad: sudo ptp4l -i enp0s31f6 -m -H -s
ptp4l[1879661.603]: selected /dev/ptp0 as PTP clock

ptp4l[1879661.603]: port 1: INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[1879661.603]: port 0: INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[1879662.249]: port 1: new foreign master aadc46.fffe.5da6d9-1
ptp4l[1879665.849]: selected best master clock aadc46.fffe.5da6d9
ptp4l[1879665.849]: port 1: LISTENING to UNCALIBRATED on RS_SLAVE
ptp4l[1879667.649]: master offset 49 s0 freq -9515 path delay 9364
ptp4l[1879668.549]: master offset 128 s2 freq -9436 path delay 9338
ptp4l[1879668.549]: port 1: UNCALIBRATED to SLAVE on MASTER_CLOCK_SELECTED
ptp4l[1879669.449]: master offset 256 s2 freq -9180 path delay 9338
ptp4l[1879670.349]: master offset -230 s2 freq -9589 path delay 9338
ptp4l[1879671.249]: master offset -399 s2 freq -9827 path delay 9360
ptp4l[1879672.149]: master offset 142 s2 freq -9406 path delay 9360
ptp4l[1879673.049]: master offset 232 s2 freq -9273 path delay 9347

ptp4l[1879673.949]: master offset -303 s2 freq -9739 path delay 9347
ptp4l[1879674.849]: master offset -267 s2 freq -9794 path delay 9338
ptp4l[1879675.749]: master offset 327 s2 freq -9280 path delay 9335
ptp4l[1879676.649]: master offset 405 s2 freq -9104 path delay 9335
ptp4l[1879677.549]: master offset -156 s2 freq -9543 path delay 9335
ptp4l[1879678.449]: master offset -178 s2 freq -9612 path delay 9335
ptp4l[1879679.349]: master offset -100 s2 freq -9587 path delay 9335
ptp4l[1879680.249]: master offset -73 s2 freq -9590 path delay 9335
ptp4l[1879681.149]: master offset -79 s2 freq -9618 path delay 9344
ptp4l[1879682.049]: master offset -76 s2 freq -9639 path delay 9344
ptp4l[1879682.949]: master offset -59 s2 freq -9645 path delay 9329
ptp4l[1879683.849]: master offset -31 s2 freq -9634 path delay 9329
ptp4l[1879684.750]: master offset 22 s2 freq -9591 path delay 9329

ptp4l[1879685.650]: master offset -9 s2 freq -9615 path delay 9337
ptp4l[1879686.550]: master offset -31 s2 freq -9640 path delay 9337
ptp4l[1879687.450]: master offset -3 s2 freq -9621 path delay 9337
ptp4l[1879688.350]: master offset -15 s2 freq -9634 path delay 9351
```

## Supplément de source chinoise : test du signal matériel {#chinese-source-supplement-hardware-signal-testing}

Cette section apparaît en chinois V1.0.0, p9, chapitre 12, mais est absente de l'édition anglaise. Reportez-vous aux documents de test de signal publiés par l'ingénierie matérielle Rockchip, couvrant les tests de diagramme oculaire RMII/RGMII et PHY : `瑞芯硬件部100base-t测试指南-V1.1.doc` et `瑞芯硬件部1000base-t测试指南_V1.0.doc`. Les noms de fichiers originaux sont conservés à des fins de traçabilité. Le chapitre anglais suivant conserve son numéro d'origine 12 (homologue chinois : chapitre 13).

<!-- source: EN PDF p10; unit 65 -->

## 12. Le Conseil de sécurité Analyse des problèmes {#12---problem-analysis}

<!-- source: EN PDF p10; unit 66 -->

### 12.1 Échec de l'initialisation du DMA {#121---dma-initialization-failed}

<!-- source: EN PDF p10; unit 67 -->

Si le journal de démarrage du pilote GMAC affiche : L'initialisation moteur DMA a échoué, on peut considérer qu'il y a un problème avec l'horloge de travail du GMAC. Premièrement, vous devez mesurer s'il y a une horloge sur la broche d'horloge, et si la fréquence et l'amplitude de l'horloge sont normales. Les principaux éléments à confirmer sont les suivants :

<!-- source: EN PDF p10; unit 68 -->

Erreur IOMUX, vérifiez si la valeur du registre de la broche d'horloge est correcte

<!-- source: EN PDF p10; unit 69 -->

Le sens et la configuration de l'horloge ne correspondent pas au matériel, reportez-vous aux paramètres de l'horloge au chapitre 4 de ce document.

<!-- source: EN PDF p10; unit 70 -->

Vérifiez l'arborescence de l'horloge et les registres CRU pour confirmer la fréquence d'horloge et si l'horloge est activée.

<!-- source: EN PDF p10; unit 71 -->

### 12.2 Échec de l'initialisation PHY {#122---phy-initialization-failure}

<!-- source: EN PDF p10; unit 72 -->

Si le journal de démarrage du pilote GMAC affiche des messages tels que « Aucun PHY trouvé » ou « Impossible de joindre PHY », cela indique que le PHY n'est pas détecté. Le pilote va d'abord lire l'identifiant du PHY par l'intermédiaire du MDIO. Il est possible de mesurer les formes d'onde MDC et MDIO pour vérifier si elles sont normales; ce bus est similaire à I2C, avec une exigence selon laquelle la fréquence MDC est inférieure à 2,5M. En général, il y a plusieurs raisons pour lesquelles le PHY pourrait ne pas être trouvé:

<!-- source: EN PDF p10; unit 73 -->

Vérifiez si les valeurs du registre MDC/MDIO IOMUX sont correctes.

<!-- source: EN PDF p10; unit 74 -->

Vérifiez si l'alimentation PHY est normale.

<!-- source: EN PDF p10; unit 75 -->

Configuration incorrecte de la réinitialisation des E/S.

<!-- source: EN PDF p10; unit 76 -->

Le timing de réinitialisation des E/S ne répond pas aux exigences de la fiche technique PHY ; différents PHY ont des exigences de synchronisation variables. Pour des configurations spécifiques, reportez-vous à la section DTS de ce document.

<!-- source: EN PDF p10; unit 77 -->

Testez si les formes d'onde MDIO/MDC sont anormales, la fréquence d'horloge MDC devant être inférieure à

<!-- source: EN PDF p10; unit 78 -->

2.5M.

<!-- source: EN PDF p10; unit 79 -->

### 12.3 Problèmes de lien {#123---link-issues}

<!-- source: EN PDF p10; unit 80 -->

Si un problème de liaison se produit, une méthode d'exclusion peut être appliquée en déconnectant le MDC/MDIO du contrôleur principal et en le connectant directement à un ordinateur pour vérifier si le même problème persiste du côté de l'ordinateur, ce qui exclut les interférences logicielles. Cela nous permet de nous concentrer sur l’étude de l’impact du matériel. Tout d’abord, testez si TXN/P et RXN/P ont des formes d’onde Link.

<!-- source: EN PDF p10; unit 81 -->

S'il y a une occurrence continue de Link up/Link down, les raisons possibles peuvent être que le PHY a reçu des données incorrectes :

<!-- source: EN PDF p10; unit 82 -->

En mode EEE, la forme d'onde envoyée avec une configuration de ligne à retard incorrecte peut provoquer une liaison montante/descendante continue.

<!-- source: EN PDF p10; unit 83 -->

Une alimentation incorrecte de l'horloge du PHY peut également entraîner ce problème.

<!-- source: EN PDF p11; unit 84 -->

### 12.4 Incohérence des données {#124---data-inconsistency}

<!-- source: EN PDF p11; unit 85 -->

Tout d’abord, vérifiez s’il s’agit d’un problème TX ou RX, ou si les deux posent problème.

<!-- source: EN PDF p11; unit 86 -->

#### 12.4.1 Émission {#1241---tx}

<!-- source: EN PDF p11; unit 87 -->

Vérifiez si les paquets TX de l'interface eth0 augmentent en permanence en utilisant ifconfig -a. Si elle est 0, elle peut indiquer que le câble réseau n'est pas relié. En examinant le nœud, vous pouvez déterminer si le câble réseau est connecté; la carte porteuse 1 indique le lien vers le haut, tandis que le 0 indique le lien vers le bas. Par exemple, RK3328:

<!-- source: EN PDF p11; unit 88 -->

```text
console:/ # cat /sys/devices/platform/ff550000.ethernet/net/eth0/carrier
1
```

<!-- source: EN PDF p11; unit 89 -->

```text
eth0   Link encap:Ethernet HWaddr 16:21:8d:d9:67:0b Driver rk_gmac-dwmac
       inet6 addr: fe80::c43d:3e5d:533:b7ea/64 Scope: Link

       UP BROADCAST RUNNING MULTICAST MTU:1500 Metric:1
       RX packets:0 errors:0 dropped:0 overruns:0 frame:0
       TX packets:19 errors:0 dropped:0 overruns:0 carrier:0
       collisions:0 txqueuelen:1000
       RX bytes:0 TX bytes:2848
       Interrupt:45
```

<!-- source: EN PDF p11; unit 90 -->

En supposant que les paquets TX augmentent continuellement, cela indique que les données TX sont envoyées depuis le GMAC.

<!-- source: EN PDF p11; unit 91 -->

Connectez la carte de carte au même réseau local que le PC, et ping le PC de la carte de carte de carte de carte tout en capturant les paquets sur le PC fin à l'aide d'un outil de capture de paquets (comme Wireshark). Si les données de la carte de bord sont saisies, elles indiquent que les données TX passent. Dans la négative, il est nécessaire de confirmer l'endroit où l'anomalie TX s'est produite dans le lien et de tester la forme d'onde des données TX et TX de la GCAC afin d'exclure si la MAC ou PHY est le problème. La MAC peut être vérifiée dans les aspects suivants :

<!-- source: EN PDF p11; unit 92 -->

Vérifiez l'iomux de l'horloge TX/des données TX

<!-- source: EN PDF p11; unit 93 -->

Si l'horloge TXC est correcte

<!-- source: EN PDF p11; unit 94 -->

En mode RGMII, si la configuration de Tx Delayline est correcte

<!-- source: EN PDF p11; unit 95 -->

Le côté PHY peut également tester les signaux TXN/P du PHY pour confirmer si le PHY envoie des données ; pour différents PHY, leurs configurations peuvent varier, et il est nécessaire de se référer à leur Datasheet respective.

<!-- source: EN PDF p11; unit 96 -->

#### 12.4.2 Réception {#1242---rx}

<!-- source: EN PDF p11; unit 97 -->

Une fois que le dépannage ci-dessus a confirmé qu'il ne s'agit pas d'un problème TX, concentrez-vous sur le dépannage RX ; connectez le câble réseau et vérifiez si les paquets RX de l'interface eth0 augmentent continuellement via ifconfig - a. S'il est égal à 0, cela indique que GMAC RX n'a ​​pas reçu de données.

<!-- source: EN PDF p12; unit 98 -->

```text
eth0   Link encap:Ethernet HWaddr 16:21:8d:d9:67:0b Driver rk_gmac-dwmac
       inet6 addr: fe80::c43d:3e5d:533:b7ea/64 Scope: Link
       UP BROADCAST RUNNING MULTICAST MTU:1500 Metric:1

       RX packets:341 errors:0 dropped:0 overruns:0 frame:0
       TX packets:26 errors:0 dropped:0 overruns:0 carrier:0
       collisions:0 txqueuelen:1000
       RX bytes:48928 TX bytes:3741
       Interrupt:355
```

<!-- source: EN PDF p12; unit 99 -->

De même, vous pouvez tester le RXN/P de PHY, ainsi que les données RX Clock/RX de la GCAC, afin d'exclure si c'est un problème MAC ou PHY. La MAC peut être vérifiée dans les aspects suivants :

<!-- source: EN PDF p12; unit 100 -->

Vérifiez l'iomux de l'horloge RX/des données RX

<!-- source: EN PDF p12; unit 101 -->

Si l'horloge RXC est correcte

<!-- source: EN PDF p12; unit 102 -->

Si la configuration RGMII Tx Delayline est correcte

<!-- source: EN PDF p12; unit 103 -->

Si la configuration Rx Delayline est correcte en mode RGMII

<!-- source: EN PDF p12; unit 104 -->

En supposant que les paquets TX augmentent continuellement, mais que Ethernet ne communique toujours pas normalement, cela peut être dû aux raisons suivantes :

<!-- source: EN PDF p12; unit 105 -->

En mode RMII, l'horloge de référence du MAC et du PHY n'est pas la même

<!-- source: EN PDF p12; unit 106 -->

La configuration du mode PHY est incorrecte, par exemple, le matériel est configuré en mode MII

<!-- source: EN PDF p12; unit 107 -->

### 12,5 Délai d'expiration de la file d'attente 0 {#125---tx-queue0-timeout}

<!-- source: EN PDF p12; unit 108 -->

On croit que TX ne peut pas transmettre, ce qui est généralement causé par des exceptions de contrôleur. Ces exceptions peuvent être dues aux raisons suivantes :

<!-- source: EN PDF p12; unit 109 -->

Problèmes d'horloge : Vérifiez si la configuration de l'horloge est correcte, reportez-vous au chapitre 3 de ce document.

<!-- source: EN PDF p12; unit 110 -->

Problèmes de synchronisation PHY : une synchronisation de réinitialisation incorrecte de PHY entraîne une horloge incorrecte fournie par PHY.

<!-- source: EN PDF p12; unit 111 -->

Problèmes matériels PHY : une détection de conflit se produit, empêchant la transmission de données.

<!-- source: EN PDF p12; unit 112 -->

La tension logique est trop faible.

{% endraw %}
