---
title: 'RK3576 USB Developer Guide: Matériel, PHY Power, DTS et Type-C'
description: 'RK3576 USB Developer Guide: Matériel, PHY Power, DTS et Type-C · CN V1.1.0 / EN V1.2.0'
excerpt: 'RK3576 USB Developer Guide: Matériel, PHY Power, DTS et Type-C'
translation_key: 168-rockchip-rk3576-usb
slug: 168-rockchip-rk3576-usb
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- RK3576
- USB
- Type-C
- PHY
- DTS
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Référence plate-forme: matériel USB fournisseur complet pour RK3576 (CN V1.1.0 / EN V1.2.0), noyau de référence Linux-6.1. Il explique le matériel de contrôleur/PHY, la puissance, les options d'interface et la configuration DTS pour le développement USB spécifique au produit. Les cartes ArmSoM et les SDK/BSP ne sont pas confirmées; aucune validation matérielle n'a été effectuée. Vérifier le schéma, SoC/kernel, les correctifs de pilote, les fournitures PHY, les GPIO, le contrôleur PD et le câblage de port. Les tables de puissance, les commandes et les exemples de signaux sont des matériaux fournisseurs, et non des mesures ArmSoM. ZH utilise des chiffres de source chinoise; EN/RU/DE utilisent des chiffres de source anglaise. Les différences de source et le code unique sont préservés, et non mélangés silencieusement.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

<!-- en PDF p.5; unit 0 -->

## 1. Contrôleur USB RK3576 et PHY Introduction {#1-rk3576-usb-controller-and-phy-introduction}

<!-- en PDF p.5; unit 1 -->

RK3576 prend en charge 2 contrôleurs USB 3.1 OTG indépendants, 2 PHY USB 2.0 indépendants, 1 PHY USB 3.1/DP Combo et 1 PHY USB 3.1/SATA/PCIe. Pour des caractéristiques plus détaillées du contrôleur USB, veuillez consulter le TRM RK3576. L'USB RK3576 a ajouté les fonctionnalités suivantes:

<!-- en PDF p.5; unit 2 -->

1. Les deux OTG0/1 supportent MMU, permettant au matériel de contrôleur USB d'accéder à l'espace mémoire au-delà de 4G;

<!-- en PDF p.5; unit 3 -->

2. OTG1 prend en charge l'ICC pour assurer la cohérence de Cache, ce qui signifie qu'il n'est pas nécessaire que le processeur effectue des opérations de rinçage du cache (OTG0 ne supporte pas cela);

<!-- en PDF p.5; unit 4 -->

3. OTG0 DP/DM prend en charge le multiplexage avec UART/JTAG, et le SDK permet cette fonction par défaut, ce qui nécessite l'utilisation de la carte d'adaptateur USB RK à DEBUG. Remarque:

<!-- en PDF p.5; unit 5 -->

1. Le taux de transfert de couches physiques USB 3.1 Gen1 est 5Gbps, et le taux de transfert de couches physiques USB 2.0 est 480Mbps;

<!-- en PDF p.5; unit 6 -->

2. Le Combo PHY USB 3.1/DP prend en charge 4 voies, qui peuvent simultanément prendre en charge les voies USB 3.1 + DP 2;

<!-- en PDF p.5; unit 7 -->

3. Restriction d'utilisation : L'USB 3.1/SATA/PCIe Combo PHY ne peut supporter qu'un seul mode de travail à la fois, ce qui signifie que l'interface USB 3.1 est mutuellement exclusive avec l'interface SATA/PCIe. Tableau 1 Relation de connexion entre le contrôleur USB RK3576 et PHY

<!-- en PDF p.5; unit 8 -->

| Nom de l'interface USB (Schematic) | Contrôleur USB | PHY USB |
| --- | --- | --- |
| USB OTG0 | OTG0 (DWC3&xHCI) | USB3.1/DP ComboPHY + USB2.0 PHY0 |
| USB OTG1 | OTG1 (DWC3&xHCI) | USB3.1/SATA/PCIe ComboPHY1 + USB2.0 PHY1 |

<!-- en PDF p.5; unit 9 -->

La correspondance entre le contrôleur USB RK3576 et la transmission de données USB côté puce est présentée dans le tableau 2 ci-dessous. Tableau 2 Correspondance entre le contrôleur USB RK3576 et les pieds d'épingle USB

<!-- en PDF p.6; unit 10 -->

| Contrôleur USB/pieds de pin | Pin de données USB RK3576 |
| --- | --- |
| USB 3.1 OTG0 | USB2_OTG0_DP/USB2_OTG0_DM, USB3_OTG0_SSRX1P/USB3_OTG0_SSRX1N, USB3_OTG0_SSTX1P/USB3_OTG0_SSTX1N, USB3_OTG0_SSRX2P/USB3_OTG0_SSRX2N, USB3_OTG0_SSTX2P/USB3_OTG0_SSTX2N, |
| USB 3.1 OTG1 | USB2_OTG1_DP/USB2_OTG1_DM, USB3_OTG1_SSTXP/USB3_OTG1_SSTXN, USB3_OTG1_SSRXP/USB3_OTG1_SSRXN, |

<!-- en PDF p.6; unit 11 -->

La relation de connexion interne du contrôleur USB RK3576 et du PHY, ainsi que les interfaces physiques USB communes correspondantes, est illustrée à la figure 1 ci-dessous.

<!-- en PDF p.6; unit 12 -->

![Figure technique source anglaise · PDF p.6](/docs/rockchip-rk3576-usb/assets/en-p006-figure-01.webp)

<!-- en PDF p.6; unit 13 -->

Figure 1 Schéma de la commande USB RK3576 et de la connexion PHY Note :

<!-- en PDF p.6; unit 14 -->

1. Les types d'interfaces prises en charge par RK3576 USB ne se limitent pas aux types d'interfaces USB de type C/A décrits à la figure 1, et peuvent également prendre en charge toutes les interfaces USB communes, y compris USB 2.0/3.1 de type C, USB 2.0/3.1 de type A, Micro USB 2.0/3.1, etc. Pour s'adapter aux différents types de circuits USB et d'interfaces, le pilote USB du noyau Linux-6.1 a été compatible avec les logiciels, et les développeurs n'ont besoin que de configurer correctement le DTS USB Linux en fonction du circuit matériel USB du produit pour activer les fonctions d'interface USB correspondantes. Pour les méthodes de configuration USB DTS détaillées, veuillez vous référer à la configuration USB DTS RK3576.

<!-- en PDF p.6; unit 15 -->

2. Restrictions d'utilisation spéciales : L'accès au bus de contrôleur OTG1/PCIe1/SATA1 est mutuellement exclusif ; si les fonctions PCIe1 ou SATA1 ont été utilisées dans la conception du circuit matériel, les fonctions OTG1 USB2 et USB3 ne peuvent pas être utilisées.

<!-- en PDF p.7; unit 16 -->

## 2. Carte de configuration USB RK3576 {#2-rk3576-usb-config-map}

<!-- en PDF p.7; unit 17 -->

Les deux contrôleurs USB indépendants de RK3576 peuvent prendre en charge différentes formes de produits, comme le montrent les figures 2 à 4 ci-dessous. USB OTG0 peut supporter 5 conceptions de circuits matériels: Config0: Type-C0 USB3.1 OTG0 avec fonction DP Config1: USB 2.0 OTG0 + DP 4 x Lane (Swap off) Config2: USB 2.0 OTG0 + DP 4 x Lane (Swap on) Config3: USB 3.1 OTG0 + DP 2 x Lane (Swap on) Config4: USB 3.1 OTG0 + DP 2 x Lane (Swap off) USB OTG1 prend en charge 2 conceptions de circuits matériels: Config0: USB 2.0 seulement OTG1 Config1: USB 3.1 OTG1 Pour une carte de configuration USB plus détaillée, veuillez consulter la section de carte de configuration USB/DP du schéma de référence SDK EVB RK3576. Remarque:

<!-- en PDF p.7; unit 18 -->

1. USB 2.0/3.1 OTG1 ne peut pas être utilisé simultanément avec PCIe1/SATA1.

<!-- en PDF p.7; unit 19 -->

2. La correspondance des voies pour les configurations USBDP Swap on/off est la suivante : Swap off: Lane0/1/2/3 TxMappage de données vers Lane0/1/2/3_TXDP/N Swap on: Lane0/1/2/3 TxMappage de données vers Lane2/3/0/1_TXDP/N

<!-- en PDF p.7; unit 20 -->

![Figure technique source anglaise · PDF p.7](/docs/rockchip-rk3576-usb/assets/en-p007-figure-01.webp)

<!-- en PDF p.7; unit 21 -->

Figure 2 Carte de trajectoire USB RK3576

<!-- en PDF p.8; unit 22 -->

![Figure technique source anglaise · PDF p.8](/docs/rockchip-rk3576-usb/assets/en-p008-figure-01.webp)

<!-- en PDF p.8; unit 23 -->

Figure 3 Carte de trajectoire USBDP RK3576 OTG0

<!-- en PDF p.8; unit 24 -->

![Figure technique source anglaise · PDF p.8](/docs/rockchip-rk3576-usb/assets/en-p008-figure-02.webp)

<!-- en PDF p.8; unit 25 -->

Figure 4 Carte du chemin de la voie RK3576 OTG1 MULTI PHY

<!-- en PDF p.8; unit 26 -->

## 3. Conception du circuit de matériel USB RK3576 {#3-rk3576-usb-hardware-circuit-design}

<!-- en PDF p.8; unit 27 -->

Cette section décrit principalement les différents schémas de conception de circuits matériels que RK3576 USB peut prendre en charge dans des applications pratiques. Les interfaces que RK3576 peut prendre en charge sont les suivantes : USB30/DP1.4 MULTI0 USB30/PCIE2.0/SATA30 MULTI1

<!-- en PDF p.9; unit 28 -->

### 3.1 Alimentation et consommation d'énergie du contrôleur USB {#31-usb-controller-power-supply-and-power-consumption}

<!-- en PDF p.9; unit 29 -->

Gestion

<!-- en PDF p.9; unit 30 -->

Le contrôleur USB RK3576 est alimenté par VD_LOGIC. En outre, la puce a un domaine de puissance dédié conçu pour le contrôleur USB: USB3.1 OTG0 est situé dans PD_USB; USB3.1 OTG1 est situé dans PD_PHP. Dans les scénarios d'utilisation pratiques, le pilote de contrôleur USB Linux va changer dynamiquement la PD du contrôleur USB en fonction de l'état de fonctionnement de l'interface USB, en utilisant le mécanisme d'exécution PM Linux pour réduire la consommation d'énergie du contrôleur USB. Lorsque le système entre dans le standby de deuxième niveau, pour atteindre une consommation d'énergie optimale, le logiciel va arrêter de force tous les PD du contrôleur USB. Par conséquent, dans les scénarios d'application de produit réels, s'il est nécessaire de maintenir l'état de fonctionnement des registres du contrôleur USB pendant la veille de deuxième niveau, la fonction device_init_wakeup doit être appelée dans le pilote du contrôleur USB pour empêcher que la PD du contrôleur USB ne soit désactivée pendant la veille de deuxième niveau. La stratégie de contrôle de la consommation d'énergie du contrôleur USB est la suivante:

<!-- en PDF p.9; unit 31 -->

1. Pour les contrôleurs USB inutilisés, le nœud DTS correspondant du contrôleur doit être configuré comme désactivé;

<!-- en PDF p.9; unit 32 -->

2. Pour les contrôleurs USB activés par le noyau, le pilote USB du noyau prend déjà en charge la fonction de suspension automatique du contrôleur USB (lorsque l'interface USB HOST n'est pas connectée à des périphériques externes, le contrôleur entre automatiquement dans un état de suspension de faible puissance), donc, les développeurs n'ont pas besoin de déboguer la gestion dynamique de la puissance du contrôleur USB.

<!-- en PDF p.9; unit 33 -->

### 3.2 Gestion de l'alimentation électrique et de la consommation d'énergie USB PHY {#32-usb-phy-power-supply-and-power-consumption-management}

<!-- en PDF p.9; unit 34 -->

#### 3.2.1 Gestion de l'alimentation électrique et de la consommation d'énergie USB 2.0 PHY {#321-usb-20-phy-power-supply-and-power-consumption-management}

<!-- en PDF p.9; unit 35 -->

RK3576 prend en charge deux PHYs USB 2.0 indépendants. En interne, tous les PHY USB 2.0 appartiennent à VD_USBPHY, et tous les PHY USB 2.0 partagent les trois sources d'alimentation externe comme le montre la figure 5 ci-dessous. Par conséquent, pendant le fonctionnement du système, il n'est pas possible de réduire la consommation d'énergie des PHY USB 2.0 en éteignant simplement l'alimentation matérielle et en fermant la PD.

<!-- en PDF p.9; unit 36 -->

![Figure technique source anglaise · PDF p.9](/docs/rockchip-rk3576-usb/assets/en-p009-figure-01.webp)

<!-- en PDF p.9; unit 37 -->

Figure 5 Alimentation USB 2.0 PHY

<!-- en PDF p.10; unit 38 -->

Il convient de noter que dans les circuits réels, si la tension d'alimentation du PHY USB 2.0 dépasse la valeur maximale spécifiée ou tombe en dessous de la valeur minimale spécifiée, elle peut causer des connexions USB anormales. Tableau 3 Exigences en matière de tension d'alimentation USB 2.0 PHY

<!-- en PDF p.10; unit 39 -->

| Tension d'approvisionnement | Minimum | Normal | Maximum | Unité |
| --- | --- | --- | --- | --- |
| USB2_OTG_DVDD_0V75 | 0.6975 | 0.75 | 0.825 | V |
| USB2_OTG_AVDD_1V8 | 1.674 | 1.8 | 1.98 | V |
| USB2_OTG_AVDD_3V3 | 3.069 | 3.3 | 3.63 | V |

<!-- en PDF p.10; unit 40 -->

La stratégie de contrôle de la consommation d'énergie de PHY USB 2.0 est la suivante :

<!-- en PDF p.10; unit 41 -->

1. Pour supporter la fonction de téléchargement du firmware via Maskrom USB, il est nécessaire de s'assurer que les trois alimentations de l'USB 2.0 PHY sont normales;

<!-- en PDF p.10; unit 42 -->

2. Une fois le système allumé, tous les PHY USB 2.0 sont en mode normal par défaut. Le logiciel configure USB 2.0 PHY1/PHY2/PHY3 au mode IDDQ le plus faible consommation d'énergie pendant la phase U-Boot SPL (SDK est déjà pris en charge), et après avoir entré le système, le pilote USB du noyau réglera le PHY USB 2.0 correspondant pour sortir du mode IDDQ selon les exigences de l'application;

<!-- en PDF p.10; unit 43 -->

3. Pour le PHY USB 2.0 activé par le noyau, le pilote PHY USB 2.0 du noyau effectuera automatiquement le contrôle de la consommation dynamique sur le PHY. Lorsqu'un périphérique est détecté, il place automatiquement le mode PHY USB 2.0 en mode normal, et lorsqu'aucun périphérique n'est détecté, il place automatiquement le mode PHY USB 2.0 en mode Suspend; Les données de consommation d'énergie du PHY USB 2.0 en différents modes de travail sont présentées dans le tableau 4 ci-dessous. Tableau 4 Données sur la consommation d'énergie de PHY USB 2.0 (Statistiques relatives à la consommation d'une seule PHY USB 2.0)

<!-- en PDF p.10; unit 44 -->

| Tension d'approvisionnement | Données de lecture/écriture | Suspendre dynamique | PHY Handicapés | Démarrage secondaire | Unité |
| --- | --- | --- | --- | --- | --- |
| USB20_DVDD_0V75 | 8.9 | 2.8 | 0.05 | 0 | mA |
| USB20_AVDD_1V8 | 8.6 | 3.34 | 0.05 | 0 | mA |
| USB20_AVDD_3V3 | 2.5 | 0.14 | 0.05 | 0 | mA |

<!-- en PDF p.10; unit 45 -->

Remarque :

<!-- en PDF p.10; unit 46 -->

1. Le scénario d'essai de la consommation électrique des données de lecture/écriture: Copier les données avec un disque U2, PHY est en mode normal;

<!-- en PDF p.10; unit 47 -->

2. Le scénario de test pour la consommation d'énergie de suspension dynamique: USB 2.0 PHY DTS est activé, mais aucun périphérique USB n'est connecté, PHY est en mode Suspend;

<!-- en PDF p.10; unit 48 -->

3. Le scénario de test pour la consommation d'énergie hors fonction PHY: USB 2.0 PHY DTS est désactivé, PHY est en mode IDDQ;

<!-- en PDF p.10; unit 49 -->

4. Le scénario de test pour la consommation d'énergie secondaire en veille : Les trois sources d'alimentation de l'USB <!-- en PDF p.10; unité 50 --> 2.0 PHY sont désactivées.

<!-- en PDF p.11; unit 51 -->

#### 3.2.2 USB 3.1 Gestion de l'alimentation électrique et de la consommation d'énergie PHY {#322-usb-31-phy-power-supply-and-power-consumption-management}

<!-- en PDF p.11; unit 52 -->

RK3576 prend en charge deux types de PHYs USB 3.1 Combo:

<!-- en PDF p.11; unit 53 -->

1. USB 3.1/DP Combo PHY

<!-- en PDF p.11; unit 54 -->

2. USB 3.1/PCIe/SATA Combo PHY Les méthodes de contrôle de l'alimentation et de la consommation d'énergie pour ces deux USB 3.1 Combo PHY sont différentes et sont décrites séparément ci-dessous.

<!-- en PDF p.11; unit 55 -->

##### 3.2.2.1 Combo PHY USB 3.1/DP {#3221-usb-31dp-combo-phy}

<!-- en PDF p.11; unit 56 -->

RK3576 USB3.1 OTG0 utilise l'USB 3.1/DP Combo PHY. À l'intérieur de la puce, le Combo PHY USB 3.1/DP appartient à VD_USBDPPHY (Alive), et à l'extérieur, il existe deux sources d'alimentation indépendantes, comme le montre la figure 6 ci-dessous.

<!-- en PDF p.11; unit 57 -->

![Figure technique source anglaise · PDF p.11](/docs/rockchip-rk3576-usb/assets/en-p011-figure-01.webp)

<!-- en PDF p.11; unit 58 -->

Figure 6 RK3576 USBDP Combo PHY Tableau d'alimentation 5 USB 3.1/DP Combo PHY Exigences relatives à la tension d'alimentation

<!-- en PDF p.11; unit 59 -->

| Alimentation électrique | Minimum | Normal | Maximum | Unité |
| --- | --- | --- | --- | --- |
| VDD_0V85/VDDA_0V85 | 0.8075 | 0.85 | 0.8925 | V |
| VDDH_1V8 | 1.71 | 1.8 | 1.89 | V |

<!-- en PDF p.11; unit 60 -->

La stratégie de contrôle de la consommation d'énergie USB 3.1/DP Combo PHY est la suivante:

<!-- en PDF p.11; unit 61 -->

1. Après l'activation du système, le PHY USBDP est à l'état non initialisé avec la consommation d'énergie la plus faible;

<!-- en PDF p.11; unit 62 -->

2. Dans les scénarios prenant en charge USBDP, le pilote USBDP PHY du noyau effectuera automatiquement le contrôle de la consommation d'énergie dynamique sur le PHY. Lorsqu'un périphérique est détecté, il place automatiquement le PHY USBDP à l'état P0. Lorsqu'aucun périphérique n'est détecté, il met automatiquement le PHY USBDP à l'état P3 (pour les interfaces de type A) ou à l'état de réinitialisation (pour les interfaces de type C);

<!-- en PDF p.11; unit 63 -->

3. Pour les scénarios qui n'utilisent pas USBDP (c.-à-d. que ni USB3.1 ni DP n'est utilisé), l'alimentation du PHY USBDP peut être conçue pour alimenter ou couper la puissance conformément aux exigences du projet. (1) Si la fonctionnalité de téléchargement du firmware USB3.1 est requise, l'alimentation du PHY USBDP doit normalement être alimentée; (2) Si la fonctionnalité de téléchargement du firmware USB3.1 n'est pas requise, il est recommandé de couper à l'extérieur <!-- en PDF p.12; unité 64 --> l'alimentation du PHY USBDP, mais la configuration DTS doit être modifiée. Pour plus de détails, veuillez consulter la configuration DTS USB PHY Power Supply; (3) Si la fonctionnalité de téléchargement du firmware USB3.1 n'est pas requise et que l'alimentation du PHY USBDP est normalement alimentée, il est recommandé de configurer le nœud PHY USBDP comme désactivé, ce qui signifie que le PHY est à l'état non initialisé avec la consommation d'énergie la plus faible; Tableau 6 USB 3.1/DP Combo PHY Power Consumer Data

<!-- en PDF p.12; unit 65 -->

| Alimentation électrique | Données de lecture/écriture | Sommeil dynamique | PHY Handicapés | L2 En attente | Unité |
| --- | --- | --- | --- | --- | --- |
| VDD_0V85/VDDA_0V85 | 101.6 | 5 | 2 | 0 | mA |
| VDDH_1V8 | 29 | 0 | 0 | 0 | mA |

<!-- en PDF p.12; unit 66 -->

Remarque :

<!-- en PDF p.12; unit 67 -->

1. Le scénario de test de consommation d'énergie pour les données de lecture/écriture: copie des données d'un disque U3, PHY est en état P0;

<!-- en PDF p.12; unit 68 -->

2. Le scénario de test de consommation d'énergie pour le sommeil dynamique: Interface Type-C, pas de périphérique USB connecté, PHY est en état de réinitialisation;

<!-- en PDF p.12; unit 69 -->

3. Le scénario de test de consommation d'énergie pour les handicapés PHY : Le nœud DTS de PHY est configuré comme désactivé, PHY est à l'état non initialisé et, dans cet état, la consommation d'énergie est la plus basse ;

<!-- en PDF p.12; unit 70 -->

4. Le scénario de test de consommation d'énergie pour L2 Standby: Les deux alimentations du PHY sont désactivées; la méthode Kernel pour désactiver USBDP PHY est la suivante:

<!-- en PDF p.12; unit 71 -->

```text
&usbdp_phy {
        status = "disabled";
};

&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
};
```

<!-- en PDF p.12; unit 72 -->

##### 3.2.2.2 Combo PHY USB 3.1/PCIe/SATA {#3222-usb-31pciesata-combo-phy}

<!-- en PDF p.12; unit 73 -->

Le RK3576 USB3.1 OTG1 utilise un USB3.1/PCIe/SATA Combo PHY1. À l'intérieur de la puce, ce PHY appartient au PD_BUS (Alive), et à l'extérieur il possède deux sources d'alimentation indépendantes, comme le montre la figure <!-- en PDF p.12; unité 74 --> 7.

<!-- en PDF p.13; unit 75 -->

![Figure technique source anglaise · PDF p.13](/docs/rockchip-rk3576-usb/assets/en-p013-figure-01.webp)

<!-- en PDF p.13; unit 76 -->

Figure 7 RK3576 USB 3.1/PCIe/SATA Combo PHY Tableau d'alimentation 7 USB 3.1/PCIe/SATA Combo PHY Besoins en alimentation en tension

<!-- en PDF p.13; unit 77 -->

| Alimentation électrique | Minimum | Normal | Maximum | Unité |
| --- | --- | --- | --- | --- |
| AVDD_0V85 | 0.8 | 0.85 | 0.935 | V |
| AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |

<!-- en PDF p.13; unit 78 -->

Stratégie de contrôle de la consommation d'énergie pour USB 3.1/PCIe/SATA Combo PHY est comme suit:

<!-- en PDF p.13; unit 79 -->

1. Lorsque la puce est activée, l'USB 3.1/PCIe/SATA Combo PHY est dans l'état de travail par défaut. Le logiciel met le PHY à l'état de réinitialisation pendant la phase U-Boot SPL pour maintenir la consommation d'énergie la plus faible. Après avoir entré le noyau, le pilote du contrôleur USB libère la réinitialisation de PHY en appelant la fonction rockchip_combphy_init().

<!-- en PDF p.13; unit 80 -->

2. Contrôle dynamique de la consommation de courant du PHY : Lorsque le PHY Combo fonctionne en mode USB, l'état PIPE (P0/P1/P2/P3) du PHY est automatiquement contrôlé par le matériel du contrôleur USB, entrant et sortant dynamiquement P0/P1/P2/P3 se situe selon différents scénarios de travail. Par exemple, lorsqu'aucun périphérique USB n'est inséré, le PIPE est en état P3; lorsqu'un disque U3 est inséré, il passe à l'état P0; lorsqu'un U3 HUB est connecté, tant que le port aval du HUB ne se connecte pas à d'autres périphériques USB, l'état PIPE entre automatiquement en état P3 pour une faible consommation d'énergie. Lorsqu'un périphérique USB est inséré dans l'U3 HUB, l'état PIPE passe automatiquement à P0. (Note : P0 est l'état normal de fonctionnement, P3 est l'état de consommation d'énergie le plus bas)

<!-- en PDF p.13; unit 81 -->

3. Lorsqu'il est clair que l'interface USB 3.1 OTG1/PCIe/SATA n'est pas utilisée, le PHY Combo correspondant peut être déalimenté, mais le DTS doit modifier la configuration, veuillez vous référer à la configuration DTS USB PHY Power Supply Non Actived;

<!-- en PDF p.13; unit 82 -->

4. Lorsque le PHY est alimenté, si ce PHY n'est pas utilisé, le nœud correspondant du PHY DTS doit être configuré comme désactivé, ce qui signifie que le PHY est à nouveau à l'état de réinitialisation avec la plus faible consommation d'énergie. Tableau 8 Données sur la consommation d'électricité de l'USB 3.1/SATA/PCIe Combo PHY

<!-- en PDF p.14; unit 83 -->

| Alimentation électrique | Données de lecture/écriture | Sommeil dynamique | PHY Handicapés | Détention de deuxième niveau | Unité |
| --- | --- | --- | --- | --- | --- |
| AVDD_0V85 | 44.5 | 9.6 | 0.4 | 0 | mA |
| AVDD_1V8 | 5.2 | 0.5 | 0.2 | 0 | mA |

<!-- en PDF p.14; unit 84 -->

Remarque :

<!-- en PDF p.14; unit 85 -->

1. Le scénario de test de consommation d'énergie pour les données de lecture/écriture : Copier les données avec un disque U3, PHY est en état P0;

<!-- en PDF p.14; unit 86 -->

2. Le scénario de test de consommation d'énergie pour le sommeil dynamique: PHY DTS est activé, mais aucun périphérique USB n'est connecté, PHY est dans l'état P3;

<!-- en PDF p.14; unit 87 -->

3. Le scénario de test de consommation d'énergie pour PHY désactivé : le nœud DTS de PHY est configuré comme désactivé, PHY est en état de réinitialisation;

<!-- en PDF p.14; unit 88 -->

4. Le scénario de test de consommation d'énergie pour le second niveau de secours : Les deux sources d'alimentation du PHY sont désactivées. La méthode pour désactiver USB 3.1/PCIe/SATA Combo PHY dans le noyau est la suivante:

<!-- en PDF p.14; unit 89 -->

```text
&combphy1_psu {
        status = "disabled";
};
```

<!-- en PDF p.14; unit 90 -->

### 3.3 Conception du circuit de matériel USB {#33-usb-hardware-circuit-design}

<!-- en PDF p.14; unit 91 -->

#### 3.3.1 Conception du circuit USB2_OTG0_VBUSDET {#331-usb2_otg0_vbusdet-circuit-design}

<!-- en PDF p.14; unit 92 -->

USB2_OTG0_VBUSDET est utilisé pour détecter la connexion et la déconnexion des périphériques lorsque USB fonctionne comme un périphérique. Les considérations de conception sont les suivantes:

<!-- en PDF p.14; unit 93 -->

1. Pour les conceptions supportant la fonctionnalité PD avec une interface Type-C, c'est-à-dire supportant les puces externes de contrôleur Type-C (comme FUSB302 ou HUSB311), se référer à la conception du circuit de RK3576 EVB1 Type-C (USB2_OTG0_VBUSDET est tiré à VCC_3V3_S0). Le pilote logiciel peut détecter la connexion et la déconnexion des périphériques USB par l'intermédiaire des broches CC de la puce de contrôleur Type-C;

<!-- en PDF p.14; unit 94 -->

2. Pour les autres systèmes de conception de circuits sans support pour les puces de contrôleur externes de type C (comme Type-C USB 2.0 seulement, Type-A USB 3.1, Micro USB 2.0/3.1), USB2_OTG0_VBUSDET doit toujours être conçu selon le circuit de diviseur de tension traditionnel, connecté à la broche VBUS de l'interface USB. VBUSDET ne devrait pas être conçu comme une alimentation constante (si la fonctionnalité USB HOST est nécessaire, un contrôle indépendant GPIO ou PMIC VBUS est requis, et non pas le partage avec d'autres circuits de contrôle USB HOST VBUS);

<!-- en PDF p.14; unit 95 -->

3. La plage de tension de haut niveau de la puce entrée USB2_OTG0_VBUSDET est nécessaire pour être [0.9V ~ 3.3V].

<!-- en PDF p.15; unit 96 -->

#### 3.3.2 Conception du circuit USB de Maskrom {#332-maskrom-usb-circuit-design}

<!-- en PDF p.15; unit 97 -->

Maskrom prend en charge le téléchargement de firmware via USB3.1, tout en étant rétrocompatible avec les téléchargements de firmware USB2.0. Les exigences en matière de conception du matériel sont les suivantes :

<!-- en PDF p.15; unit 98 -->

1. L'alimentation électrique pour USB 2.0 PHY doit être alimentée, pour plus de détails, veuillez consulter la gestion de l'alimentation et de la consommation d'énergie de USB 2.0 PHY;

<!-- en PDF p.15; unit 99 -->

2. L'alimentation pour USBDP PHY peut être choisie entre alimentation normale ou coupure en fonction des exigences réelles du projet, pour plus de détails, veuillez consulter la gestion de l'alimentation et de la consommation d'énergie USB 3.1 PHY; Si le téléchargement du firmware USB3.1 est pris en charge, l'alimentation pour USBDP PHY doit être alimentée, et USB3_OTG0_TX1/RX1 doit être connecté au port de téléchargement USB.

<!-- en PDF p.15; unit 100 -->

3. Le dénombrement de Maskrom USB ne dépend pas du niveau de USB2_OTG0_VBUSDET;

<!-- en PDF p.15; unit 101 -->

4. Instructions de configuration du micrologiciel (1) La fonctionnalité du téléchargement du micrologiciel USB 3.1 doit être utilisée conjointement avec l'outil Windows v3.28 ou Linux v2.30 ou versions plus récentes, et modifier manuellement le config.ini de l'outil de micrologiciel. Modification Config.ini pour l'outil Windows: USB3_TRANSFER=TRUE Modification Config.ini pour l'outil Linux: usb3_transfer_on=true (2) Dans la conception de circuits matériels, si seulement OTG0 USB2 est supporté et le PHY USBDP n'est pas alimenté (c.-à-d. USB3_OTG0_DP_TX_AVDD0V85, USB3_OTG0_DP_TX_DVDD0V85, USB3_OTG0_DP_TX_AVDD1V8 ces trois routes ne sont pas alimentées), la fonctionnalité USB3 de l'outil d'écriture du firmware doit être désactivée, sinon, cela fera échouer le téléchargement du firmware Maskrom.

<!-- en PDF p.15; unit 102 -->

#### 3.3.3 Réveillez-vous du système de conception de circuit USB2 {#333-usb2-circuit-design-supporting-system-wake-up}

<!-- en PDF p.15; unit 103 -->

USB2 prend en charge le réveil du système via DP/DM, et cette fonction a des besoins spécifiques d'alimentation pour le mode veille de deuxième niveau, comme indiqué ci-dessous:

<!-- en PDF p.15; unit 104 -->

1. Les trois alimentations externes pour USB2 PHY (USB2_OTG_DVDD_0V75, USB2_OTG_AVDD_1V8, USB2_OTG_AVDD_3V3) doivent rester alimentées;

<!-- en PDF p.15; unit 105 -->

2. Le VBUS de l'interface USB doit continuer à alimenter les périphériques USB;

<!-- en PDF p.15; unit 106 -->

3. L'alimentation externe pour l'OSC de RK3576 (OSC_AVDD1V8) doit rester alimentée;

<!-- en PDF p.15; unit 107 -->

4. L'alimentation externe pour le PMU de RK3576 doit rester alimentée;

<!-- en PDF p.15; unit 108 -->

5. L'alimentation externe pour la Logic de RK3576 peut être alimentée ou déconnectée. Il est recommandé de déconnecter la Logique pour réduire la consommation d'énergie en mode veille de deuxième niveau.

<!-- en PDF p.16; unit 109 -->

#### 3.3.4 Circuit de matériel plein fonctionnement USB 3.1/DP de type C {#334-type-c-usb-31dp-full-function-hardware-circuit}

<!-- en PDF p.16; unit 110 -->

Prise en compte de la conception du circuit matériel de RK3576 EVB1 USB 3.1 OTG0 Type-C comme exemple.

<!-- en PDF p.16; unit 111 -->

1. Le circuit Type-C doit être jumelé à une puce externe de contrôleur Type-C pour atteindre la pleine fonctionnalité du Type-C (y compris : détection des deux côtés, négociation de charge PD, négociation de mode alternatif). RK3576 peut prendre en charge les puces de contrôleur Type-C les plus couramment utilisées, pour plus de détails, veuillez consulter la liste de support des puces de contrôleur Type-C;

<!-- en PDF p.16; unit 112 -->

2. Pour supporter les fonctions de charge à haute tension tout en réduisant le risque de circuit matériel, USB2_OTG0_VBUSDET ne doit pas être connecté au VBUS de l'interface Type-C, juste tiré à 3.3V (comme le montrent les figures 8 et 9, USB2_OTG0_VBUSDET connecté à VCC_3V3_S0), mais ne doit pas être laissé flottant;

<!-- en PDF p.16; unit 113 -->

3. USB2_OTG0_ID est utilisé uniquement pour la fonction OTG du type d'interface Micro, le circuit Type-C n'a pas besoin de l'utiliser, laissez-le flotter.

<!-- en PDF p.16; unit 114 -->

4. TYPEC_SBU1/TYPEC0_SBU2 est uniquement utilisé pour la communication AUX en mode alternatif DP. Conformément aux exigences du protocole de AUX, le SBU1/SBU2 doit être tiré au niveau correspondant en fonction de l'insertion avant et arrière du type-C. Puisque la puce RK3576 n'implémente pas la traction automatique de SBU1/SBU2 en interne, il est nécessaire d'ajouter deux commandes GPIO externes dans le circuit matériel (correspondant à TYPEC_SBU1/TYPEC_SBU2 dans la figure 9). Il n'y a pas d'exigence pour la méthode de retrait par défaut de GPIO, n'importe quel GPIO peut être choisi. Dans le logiciel, les propriétés sbu1-dc-gpios et sbu2-dc-gpios du nœud usbdp_phy doivent être modifiées pour être adaptées;

<!-- en PDF p.16; unit 115 -->

5. La configuration logicielle du DTS USB Type-C, veuillez vous référer à la configuration DTS Full-Function Type-C USB 3.1/DP;

<!-- en PDF p.16; unit 116 -->

![Figure technique source anglaise · PDF p.16](/docs/rockchip-rk3576-usb/assets/en-p016-figure-01.webp)

<!-- en PDF p.17; unit 117 -->

Figure 8 Circuit de type C RK3576

<!-- en PDF p.17; unit 118 -->

![Figure technique source anglaise · PDF p.17](/docs/rockchip-rk3576-usb/assets/en-p017-figure-01.webp)

<!-- en PDF p.17; unit 119 -->

Figure 9 Interface de type C RK3576

<!-- en PDF p.17; unit 120 -->

![Figure technique source anglaise · PDF p.17](/docs/rockchip-rk3576-usb/assets/en-p017-figure-02.webp)

<!-- en PDF p.17; unit 121 -->

Figure 10 Circuit de commande VBUS de type C RK3576

<!-- en PDF p.17; unit 122 -->

#### 3.3.5 Circuit de matériel USB 3.1/DP de type C à type A {#335-type-c-to-type-a-usb-31dp-hardware-circuit}

<!-- en PDF p.17; unit 123 -->

Cette solution est applicable à RK3576 USB 3.1 OTG0 Type-C, qui peut être divisé en interfaces USB 3.1 de type A et DP (2 x Lane) distinctes pour utilisation. Prise en compte de la conception du circuit matériel de RK3576 EVB2 Type-C à Type-A USB 3.1/DP comme exemple.

<!-- en PDF p.17; unit 124 -->

1. USB de type A 3.1 utilise USB3_OTG0_SSRX1P/N et USB3_OTG0_SSTX1P/N (correspondant à la voie0/1 du PHY USBDP interne de la puce), tandis que DP utilise DP_TX_D2P/N et DP_TX_D3P/N (correspondant à la voie2/3 du PHY USBDP interne de la puce);

<!-- en PDF p.17; unit 125 -->

2. Si l'OTG USB a des scénarios où il est utilisé comme périphérique/HOST, il est recommandé de connecter USB2_OTG0_VBUSDET au VBUS de l'interface USB Type-A à travers une résistance de 30K.

<!-- en PDF p.17; unit 126 -->

3. L'alimentation pour VBUS Type A (VCC5V0_USB30_HOST0) est contrôlée par GPIO. Lorsque OTG est en mode Device, la sortie VBUS est désactivée. Lorsque OTG est en mode HOST, la sortie VBUS est activée. De plus, le courant de sortie du régulateur de tension SGM2590D est déterminé par la résistance <!-- en PDF p.18; unité 127 --> connectée à la broche OCB, avec le courant maximal Ilim(A) = 6612/RILIM^0.982, comme le montre la figure 12 ci-dessous, avec une limite de courant de sortie VBUS de 2,3A;

<!-- en PDF p.18; unit 128 -->

4. Pour la configuration DTS correspondante de Type-C à Type-A USB 3.1/DP, veuillez vous référer à Type-C à Type-A USB 3.1/DP DTS Configuration. Note: En théorie, le circuit matériel peut également être conçu pour utiliser lane2/3 pour USB de typeA 3.1 et lane0/1 pour DP, mais le logiciel doit modifier la propriété rockchip,dp-lane-mux du noeud usbdp_phy pour s'adapter à la conception matérielle.

<!-- en PDF p.18; unit 129 -->

![Figure technique source anglaise · PDF p.18](/docs/rockchip-rk3576-usb/assets/en-p018-figure-01.webp)

<!-- en PDF p.18; unit 130 -->

Figure 11 Circuit USB 3.1/DP de type RK3576

<!-- en PDF p.18; unit 131 -->

![Figure technique source anglaise · PDF p.18](/docs/rockchip-rk3576-usb/assets/en-p018-figure-02.webp)

<!-- en PDF p.18; unit 132 -->

Figure 12 Interface de type RK3576 A USB3.1

<!-- en PDF p.19; unit 133 -->

#### 3.3.6 Circuit de matériel USB 2.0/DP type-C à type A/Micro {#336-type-c-to-type-amicro-usb-20dp-hardware-circuit}

<!-- en PDF p.19; unit 134 -->

Cette solution est applicable pour RK3576 USB 3.1 OTG0 Type-C qui peut être divisé en une interface USB 2.0 de type A indépendante et une interface DP (4 x Lane). Prendre comme exemple la conception du circuit matériel USB 2.0/DP de type C de RK3576 TEST2.

<!-- en PDF p.19; unit 135 -->

1. La voie 4 x de TYPEC USBDP PHY est utilisée entièrement pour l'interface DP, et USB n'utilise pas USBDP PHY;

<!-- en PDF p.19; unit 136 -->

2. Lorsque TYPEC USB est utilisé uniquement en mode HOST, USB2_OTG0_ID et USB2_OTG0_VBUSDET peuvent être laissés flottants;

<!-- en PDF p.19; unit 137 -->

3. L'alimentation pour VBUS Type A (VCC5V0_USB2_OTG0) est contrôlée par GPIO. Lorsque OTG est en mode HOST, la sortie VBUS est activée. En outre, le régulateur de tension SGM2590D a également une configuration limiteur de courant;

<!-- en PDF p.19; unit 138 -->

4. Pour la configuration DTS correspondante de Type-C à Type-A USB 2.0/DP, veuillez vous référer à Type-C à Type-A/Micro USB 2.0/DP DTS Configuration.

<!-- en PDF p.19; unit 139 -->

![Figure technique source anglaise · PDF p.19](/docs/rockchip-rk3576-usb/assets/en-p019-figure-01.webp)

<!-- en PDF p.19; unit 140 -->

Figure 13 Circuit USB 2.0/DP de type RK3576

<!-- en PDF p.20; unit 141 -->

![Figure technique source anglaise · PDF p.20](/docs/rockchip-rk3576-usb/assets/en-p020-figure-01.webp)

<!-- en PDF p.20; unit 142 -->

Graphique 14 RK3576 Type A/Micro USB2 Interface

<!-- en PDF p.20; unit 143 -->

#### 3.3.7 Circuit de matériel USB3.1 OTG1 {#337-type-a-usb31-otg1-hardware-circuit}

<!-- en PDF p.20; unit 144 -->

Comme mentionné précédemment, la différence clé entre RK3576 USB3.1 OTG0 et OTG1 réside dans la connexion à différents PHY USB3. Par conséquent, le circuit matériel non-type C pour RK3576 USB 3.1 OTG1 est essentiellement le même que le circuit USB 3.1 OTG0; pour un circuit type C complet, une puce de commutation USB3.1 supplémentaire (comme FUSB340) et un contrôleur Type-C (comme FUSB302) sont requis entre OTG1 et l'interface Type-C.

<!-- en PDF p.20; unit 145 -->

![Figure technique source anglaise · PDF p.20](/docs/rockchip-rk3576-usb/assets/en-p020-figure-02.webp)

<!-- en PDF p.20; unit 146 -->

Figure 15 Interface RK3576 USB3.1 Interface OTG1

<!-- en PDF p.20; unit 147 -->

## 4. Configuration des DTS USB RK3576 {#4-rk3576-usb-dts-configuration}

<!-- en PDF p.20; unit 148 -->

La configuration USB DTS RK3576 comprend : la configuration USB de niveau puce/PHY DTSI et la configuration DTS de niveau carte. Pour les méthodes de configuration détaillées, veuillez consulter la documentation du noyau suivante:

<!-- en PDF p.21; unit 149 -->

1. noyau/Documentation/devicetree/liants/usb/snps,dwc3.yaml

<!-- en PDF p.21; unit 150 -->

2. noyau/Documentation/devicetree/liants/connecteur/usb-connector.yaml

<!-- en PDF p.21; unit 151 -->

3. noyau/Documentation/devicetree/liants/phy/phy-rockchip-inno-usb2.yaml

<!-- en PDF p.21; unit 152 -->

4. noyau/Documentation/devicetree/liants/phy/phy-rockchip-usbdp.yaml

<!-- en PDF p.21; unit 153 -->

5. kernel/Documentation/devicetree/bindings/phy/phy/phy-rockchip-naneng-combphy.txt

<!-- en PDF p.21; unit 154 -->

### 4.1 Configuration DTSI de niveau de puce USB {#41-usb-chip-level-dtsi-configuration}

<!-- en PDF p.21; unit 155 -->

Les nœuds principaux liés au contrôleur USB et au PHY dans le fichier RK3576 DTSI sont affichés dans le tableau ci-dessous. Comme la configuration du nœud USB DTSI implique les ressources et attributs communs du contrôleur USB et PHY, il est recommandé que les développeurs ne fassent pas de changements. Le chemin complet du DTSI correspondant est le suivant : arch/arm64/boot/dts/rockchip/RK3576.dtsi Tableau 9 Correspondance entre les interfaces USB RK3576 et les nœuds DTS USB

<!-- en PDF p.21; unit 156 -->

| Nom de l'interface USB (Schematic) | Nœud DTS de contrôleur USB | Nœud USB PHY DTS |
| --- | --- | --- |
| USB3 OTG0 | usb_drd0_dwc3 | u2phy0 u2phy0_otg usbdp_phy usbdp_phy_u3 |
| USB3 OTG1 | usb_drd1_dwc3 | UCPHY1 u2phy1_otg combphy1_psu |

<!-- en PDF p.21; unit 157 -->

Les nœuds DTSI de contrôleur USB sont les suivants:

<!-- en PDF p.21; unit 158 -->

```text
#USB3.1 OTG0 Controller
usb_drd0_dwc3: usb@23000000 {
        compatible = "rockchip,rk3576-dwc3", "snps,dwc3";
        ......
};

#USB3.1 OTG1 Controller
usb_drd1_dwc3: usb@23400000 {
        compatible = "rockchip,rk3576-dwc3", "snps,dwc3";
        ......
};
```

<!-- en PDF p.21; unit 159 -->

Les nœuds USB PHY DTSI sont les suivants : Remarque : Les contrôleurs USB PHY et USB ont une correspondance individuelle et doivent être configurés en paires. Pour la relation de connexion interne entre PHY USB et contrôleur dans la puce, veuillez vous référer au contrôleur USB RK3576 et au PHY Introduction Figure 1 et tableau 9. Dans le nœud DTSI, le PHY USB correspondant est associé à travers la propriété "phys" du noeud de contrôleur USB.

<!-- en PDF p.22; unit 160 -->

```text
usb2phy_grf: syscon@2602e000 {
        compatible = "rockchip,RK3576-usb2phy-grf", "syscon",
                     "simple-mfd";
        ......

        // USB2.0 PHY0
        u2phy0: usb2-phy@0 {
                compatible = "rockchip,RK3576-usb2phy";
                ......
                u2phy0_otg: otg-port {
                        #phy-cells = <0>;
                        status = "disabled";
                };
        };

        // USB2.0 PHY1
        u2phy1: usb2-phy@2000 {
                compatible = "rockchip,RK3576-usb2phy";
                ......
                u2phy1_otg: otg-port {
                        #phy-cells = <0>;
                        status = "disabled";
                };
        };
};

#USB3.1/DP Combo PHY
usbdp_phy: phy@2b010000 {
        compatible = "rockchip,rk3576-usbdp-phy";
        ......
        usbdp_phy_dp: dp-port {
                #phy-cells = <0>;
                status = "disabled";
        };

        usbdp_phy_u3: u3-port {
                #phy-cells = <0>;
                status = "disabled";
        };
};

#USB3.1/SATA/PCIe PHY1
combphy1_psu: phy@2b060000 {
        compatible = "rockchip,rk3576-naneng-combphy";
        ......
};
```

<!-- en PDF p.23; unit 161 -->

### 4.2 Configuration DTS USB 3.1/DP à fonction complète {#42-usb-31dp-full-function-dts-configuration}

<!-- en PDF p.23; unit 162 -->

Reportez-vous à la configuration DTS de l'interface usbc0 dans arch/arm64/boot/dts/rockchip/rk3576-evb1.dtsi .

<!-- en PDF p.23; unit 163 -->

```text
// USB2.0 PHY Configuration Property "rockchip,typec-vbus-det", indicating support for
hardware designs with Type-C VBUS_DET constantly pulled high
&u2phy0_otg {
        rockchip,typec-vbus-det;
};

// USB3.1/DP PHY, configure properties "sbu1-dc-gpios" and "sbu2-dc-gpios" according to
hardware design
&usbdp_phy {
        orientation-switch;
        svid = <0xff01>;
        sbu1-dc-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
        sbu2-dc-gpios = <&gpio2 RK_PA7 GPIO_ACTIVE_HIGH>;

        port {
                #address-cells = <1>;
                #size-cells = <0>;
                usbdp_phy_orientation_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_orien_sw>;
                };

                usbdp_phy_dp_altmode_mux: endpoint@1 {
                        reg = <1>;
                        remote-endpoint = <&dp_altmode_mux>;
                };
        };
};

// USB3.1 OTG0 Controller
&usb_drd0_dwc3 {
        dr_mode = "otg";
        usb-role-switch;
        port {
                usb_drd0_role_switch: endpoint {
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};

// VBUS GPIO Configuration, controlled by the Type-C controller chip driver
vbus5v0_typec: vbus5v0-typec {
        compatible = "regulator-fixed";
        regulator-name = "vbus5v0_typec";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio0 RK_PD1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_device>;
        pinctrl-names = "default";
        pinctrl-0 = <&usb_otg0_pwren>;
};

// Configure external Type-C controller chip HUSB311
// Configure properties "I2C/interrupts/vbus-supply/usb_con" according to actual hardware
design
&i2c2 {
        status = "okay";

        usbc0: husb311@4e {
                compatible = "hynetek,husb311"; // Note 1
                reg = <0x4e>;
                interrupt-parent = <&gpio0>;
                interrupts = <RK_PA5 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";

                port {
                        usbc0_role_sw: endpoint {
                                remote-endpoint = <&usb_drd0_role_switch>;
                        };
                };

                usb_con: connector {
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        try-power-role = "sink";
                        op-sink-microwatt = <1000000>;

                        // Configure charging/supplying capability according to actual
hardware design
                        sink-pdos =
                                <PDO_FIXED(5000, 1000, PDO_FIXED_USB_COMM)>;
                        source-pdos =
                                <PDO_FIXED(5000, 3000, PDO_FIXED_USB_COMM)>;

                        altmodes {
                                #address-cells = <1>;
                                #size-cells = <0>;

                                altmode@0 {
                                        reg = <0>;
                                        svid = <0xff01>;
                                        vdo = <0xffffffff>;
                                };
                        };
                        ports {
                                #address-cells = <1>;
                                #size-cells = <0>;

                                port@0 {
                                        reg = <0>;
                                        usbc0_orien_sw: endpoint {
                                                remote-endpoint =
<&usbdp_phy_orientation_switch>;
                                        };
                                };

                                port@1 {
                                        reg = <1>;
                                        dp_altmode_mux: endpoint {
                                                remote-endpoint =
<&usbdp_phy_dp_altmode_mux>;
                                        };
                                };
                        };
                };
        };
};
```

<!-- en PDF p.25; unit 166 -->

Remarque : Modification du logiciel utilisant les puces FUSB302/AW35615/AW35615 comme remplacement des puces HUSB311

<!-- en PDF p.25; unit 167 -->

1. Modification DTS: Des modifications simples basées sur la configuration DTS de HUSB311 sont suffisantes, comme indiqué ci-dessous:

<!-- en PDF p.25; unit 168 -->

```text
// Configure external Type-C controller chip HUSB311
&i2c2 {
        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                ...... // The rest is the same as HUSB311
        };
};
```

<!-- en PDF p.25; unit 169 -->

2. Modification du logiciel de pilote: Modifier le mécanisme de réveil irq du pilote FUSB302 pour prendre en charge divers scénarios d'application tels que l'arrêt de l'alimentation en mode VBUS en veille ou l'alimentation.

<!-- en PDF p.25; unit 170 -->

```text
diff --git a/drivers/usb/typec/tcpm/fusb302.c b/drivers/usb/typec/tcpm/fusb302.c
index 77a050cd2e88..72bef94887b4 100644
--- a/drivers/usb/typec/tcpm/fusb302.c
+++ b/drivers/usb/typec/tcpm/fusb302.c
@@ -105,6 +105,7 @@ struct fusb302_chip {
        bool vbus_on;
        bool charge_on;
        bool vbus_present;
+       bool wakeup;
        enum typec_cc_polarity cc_polarity;
        enum typec_cc_status cc1;
        enum typec_cc_status cc2;
@@ -1769,7 +1770,8 @@ static int fusb302_probe(struct i2c_client *client,
                dev_err(dev, "cannot request IRQ for GPIO Int_N, ret=%d", ret);
                goto tcpm_unregister_port;
        }
-       enable_irq_wake(chip->gpio_int_n_irq);
+       chip->wakeup = device_property_read_bool(dev, "wakeup-source");
+       device_init_wakeup(dev, true);
        i2c_set_clientdata(client, chip);

        return ret;
@@ -1788,7 +1790,7 @@ static void fusb302_remove(struct i2c_client *client)
 {
        struct fusb302_chip *chip = i2c_get_clientdata(client);

-       disable_irq_wake(chip->gpio_int_n_irq);
+       device_init_wakeup(chip->dev, false);
        free_irq(chip->gpio_int_n_irq, chip);
        kthread_destroy_worker(chip->irq_worker);
        cancel_delayed_work_sync(&chip->bc_lvl_handler);
@@ -1809,6 +1811,11 @@ static int fusb302_pm_suspend(struct device *dev)

        /* Make sure any pending irq_work is finished before the bus suspends */
        kthread_flush_worker(chip->irq_worker);
+
+       if (device_may_wakeup(dev) && (!chip->vbus_on || chip->wakeup))
+               enable_irq_wake(chip->gpio_int_n_irq);
+       else
+               disable_irq(chip->gpio_int_n_irq);
        return 0;
 }

@@ -1819,6 +1826,11 @@ static int fusb302_pm_resume(struct device *dev)
        u8 pwr;
        int ret = 0;

+       if (device_may_wakeup(dev) && (!chip->vbus_on || chip->wakeup))
+               disable_irq_wake(chip->gpio_int_n_irq);
+       else
+               enable_irq(chip->gpio_int_n_irq);
+
        /*
         * When the power of fusb302 is lost or i2c read failed in PM S/R
         * process, we must reset the tcpm port first to ensure the devices
```

<!-- en PDF p.27; unit 172 -->

### 4.3 Configuration USB 3.1/DP DTS pour le type-C à type-A {#43-usb-31dp-dts-configuration-for-type-c-to-type-a}

<!-- en PDF p.27; unit 173 -->

Consultez arch/arm64/boot/dts/rockchip/RK3576-evb2.dtsi pour la configuration DTS de Type-C à Type-A USB 3.1/DP.

<!-- en PDF p.27; unit 174 -->

```text
#USB2.0 PHY configuration for "phy-supply" attribute, used to control VBUS output at 5V
&u2phy0_otg {
        phy-supply = <&vcc5v0_otg>;
};

#VBUS GPIO configuration, controlled by this GPIO in the USB2.0 PHY driver
vcc5v0_otg: vcc5v0-otg {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_otg";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio0 RK_PD1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_device>;
        pinctrl-names = "default";
        pinctrl-0 = <&usb_otg0_pwren>;
};

#USB3.1/DP PHY0, configure DP to use lane2/3, the driver will automatically allocate lane0/1
for USB3.1 Rx/Tx
#If the hardware design uses DP on lane0/1, then "rockchip,dp-lane-mux = <0 1>" should be
configured here
#Note: Even if DP is not supported in the actual circuit, "rockchip,dp-lane-mux" must be
configured, otherwise the USBDP PHY driver cannot automatically allocate lanes to USB3.1
&usbdp_phy {
        rockchip,dp-lane-mux = <2 3>;
};

#USB3.1 OTG0 Controller
#Set "dr_mode" to "otg" and configure the "extcon" attribute to support software switching
between Device/Host mode
&usb_drd0_dwc3 {
        dr_mode = "otg";
        extcon = <&u2phy0>;
        status = "okay";
};
```

<!-- en PDF p.27; unit 175 -->

### 4.4 Configuration DTS de type C à type A/Micro USB 2.0/DP {#44-type-c-to-type-amicro-usb-20dp-dts-configuration}

<!-- en PDF p.27; unit 176 -->

Consultez arch/arm64/boot/dts/rockchip/RK3576-test2.dtsi pour la configuration DTS de Type-C à Type-A USB 2.0/DP.

<!-- en PDF p.27; unit 177 -->

```text
# USB2.0 PHY0 Configuration
# Configure the property "phy-supply" to control the VBUS output of 5V
# Configure the property "rockchip,sel-pipe-phystatus", indicating the selection of GRF to
control the pipe phystatus, replacing the control of USBDP PHY
# Configure the property "rockchip,dis-u2-susphy", where otg mode is an option, indicating
the function to close the USB2 PHY driver dynamically entering suspend mode is optional
&u2phy0_otg {
        vbus-supply = <&vcc5v0_otg>;
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

# VBUS GPIO Configuration, controlling this GPIO in the USB2.0 PHY driver
vcc5v0_otg: vcc5v0-otg {
        ...
};

# USB3.1/DP PHY, configure DP to use lanes 0/1/2/3
# According to the actual hardware design, configure the property "rockchip,dp-lane-mux"
# Configure the property maximum-speed = "high-speed", to notify the USBDP PHY driver to
restrict USB to USB2.0 only
&usbdp_phy {
        maximum-speed = "high-speed";
        rockchip,dp-lane-mux = < 0 1 2 3 >;
        status = "okay";
};

&usbdp_phy_dp {
        status = "okay";
};

&usbdp_phy_u3 {
        status = "okay";
};

# Configure the property "maximum-speed", to notify the DWC3 driver to restrict USB to
USB2.0 only
# Configure the property "snps,dis_u2_susphy_quirk", to disable the controller hardware's
suspend usb2 phy function, improving the stability of USB communication
# Configure the property "snps,usb2-lpm-disable", to disable the controller's Host mode LPM
function, improving the compatibility of USB peripherals
&usb_drd0_dwc3 {
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        extcon = <&u2phy0>;
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        status = "okay";
};
```

<!-- en PDF p.29; unit 179 -->

### 4.5 Configuration USB 2.0 de type C uniquement DTS {#45-type-c-usb-20-only-dts-configuration}

<!-- en PDF p.29; unit 180 -->

Configuration 1. Circuit hardware intègre une puce externe de contrôleur Type-C, supportant PD

<!-- en PDF p.29; unit 181 -->

```text
#USB2.0 PHY0 registers typec orientation switch, used for interaction with the TCPM
subsystem, to obtain USB hot-plug information
&u2phy0 {
        orientation-switch;
        status = "okay";

        port {
                u2phy0_orientation_switch: endpoint {
                        remote-endpoint = <&usbc0_orien_sw>;
                };
        };
};

#USB2.0 PHY0 OTG configuration
#Configuration property "rockchip,sel-pipe-phystatus", indicates the selection of GRF
control pipe phystatus, replacing the control of USBDP PHY
#Configuration property "rockchip,typec-vbus-det", indicates support for Type-C VBUS_DET
hardware designs that are always pulled high
#Configuration property "rockchip,dis-u2-susphy", optional, indicates disabling the USB2 PHY
driver's dynamic entry into suspend mode function
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,typec-vbus-det;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#Configure the USBDP CombPHY parent node
#Note: The usbdp_phy node must be correctly configured according to whether the actual
hardware circuit USBDP CombPHY is powered.
#Case 1. If the actual hardware circuit CombPHY is designed to be powered, then disable all
relevant parent nodes and child nodes of usbdp_phy, keeping the USBDP PHY in an
uninitialized state to achieve the lowest power consumption
&usbdp_phy {
        status = "disabled";
};
#Case 2. If the actual hardware circuit CombPHY is not powered, then enable the usbdp_phy
node and disable related child nodes to prevent system startup exceptions or USB download
function exceptions
&usbdp_phy {
        rockchip,usbdpphy-clamp; /* To avoid power-off affecting bus access and Logic
leakage to USBDP PHY */
        maximum-speed = "high-speed"; /* Limit u2 only, to avoid initializing USBDP PHY */
        status = "okay";
};

#Configure the USBDP CombPHY child nodes
&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
};

#Configure the DP controller
&dp {
        status = "disabled";
};

#Configure the USB3.1 OTG0 Controller
#Configure "phys = <&u2phy0_otg>", which means not to reference the USBDP PHY
#Configure maximum-speed = "high-speed", to inform the DWC3 driver to limit USB to USB2.0
only
#Configuration property "snps,dis_u2_susphy_quirk", to disable the controller's hardware
suspend usb2 phy function, improving the stability of USB communication
#Configuration property "snps,usb2-lpm-disable", to disable the controller's Host mode LPM
function, improving the compatibility of USB peripherals
&usb_drd0_dwc3 {
        dr_mode = "otg";
        status = "okay";
        maximum-speed = "high-speed";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        usb-role-switch;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        port {
                usb_drd0_role_switch: endpoint {
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};

#Configure the external Type-C controller chip HUSB311
#Properties "I2C/interrupts/vbus-supply/usb_con" must be configured according to the actual
hardware design
#The property usbc0_orien_sw's remote-endpoint must be set to <&u2phy0_orientation_switch>
&i2c2 {
        status = "okay";
        usbc0: husb311@4e {
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                interrupt-parent = <&gpio0>;
                interrupts = <RK_PC4 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";

                port {
                usbc0_role_sw: endpoint {
                        remote-endpoint = <&usb_drd0_role_switch>;
                };
        };

        usb_con: connector {
                compatible = "usb-c-connector";
                label = "USB-C";
                data-role = "dual";
                power-role = "dual";
                ......
                port {
                        usbc0_orien_sw: endpoint {
                                remote-endpoint = <&u2phy0_orientation_switch>;
                        };
                };
        };
};
```

<!-- en PDF p.31; unit 184 -->

Configuration 2. Circuit matériel sans puce externe de contrôleur Type-C, support uniquement périphérique Type-C USB 2.0 Configuration DTS du périphérique

<!-- en PDF p.31; unit 185 -->

```text
#USB2.0 PHY0 OTG configuration
#Configuration property "rockchip,sel-pipe-phystatus", indicates the selection of GRF
control pipe phystatus, replacing the control of USBDP PHY
#Configuration property "rockchip,dis-u2-susphy", a required option, indicates disabling the
USB2 PHY driver's dynamic entry into suspend mode function
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#Configure the USBDP CombPHY parent node
#Note: The usbdp_phy node must be correctly configured according to whether the actual
hardware circuit USBDP CombPHY is powered.
#Case 1. If the actual hardware circuit CombPHY is designed to be powered, then disable all
relevant parent nodes and child nodes of usbdp_phy, keeping the USBDP PHY in an
uninitialized state to achieve the lowest power consumption
&usbdp_phy {
        status = "disabled";
};
#Case 2. If the actual hardware circuit CombPHY is not powered, then enable the usbdp_phy
node and disable related child nodes to prevent system startup exceptions or USB download
function exceptions
&usbdp_phy {
        rockchip,usbdpphy-clamp; /* To avoid power-off affecting bus access and Logic
leakage to USBDP PHY */
        maximum-speed = "high-speed"; /* Limit u2 only, to avoid initializing USBDP PHY */
        status = "okay";
};
#Configure the USBDP CombPHY child nodes
&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
};

#Configure the DP controller
&dp {
        status = "disabled";
};

#Configure the USB3.1 OTG0 Controller
#Configure dr_mode = "peripheral", to inform the DWC3 driver to initialize in Device only
mode
#Configure "phys = <&u2phy0_otg>", which means not to reference the USBDP PHY
#Configure maximum-speed = "high-speed", to inform the DWC3 driver to limit USB to USB2.0
only
#Configuration property "snps,dis_u2_susphy_quirk", to disable the controller's hardware
suspend usb2 phy function, improving the stability of USB communication
&usb_drd0_dwc3 {
        dr_mode = "peripheral";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
        status = "okay";
};
```

<!-- en PDF p.32; unit 187 -->

Configuration 3. Circuit matériel sans puce externe de contrôleur Type-C, support OTG (le circuit de conversion de niveau CC à ID est nécessaire)

<!-- en PDF p.32; unit 188 -->

```text
#USB2.0 PHY0 OTG configuration
#Configuration property "rockchip,sel-pipe-phystatus", indicates the selection of GRF
control pipe phystatus, replacing the control of USBDP PHY
#Configuration property "rockchip,dis-u2-susphy", otg mode is an optional, indicates
disabling the USB2 PHY driver's dynamic entry into suspend mode function
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#Configure the USBDP CombPHY parent node
#Note: The usbdp_phy node must be correctly configured according to whether the actual
hardware circuit USBDP CombPHY is powered.
#Case 1. If the actual hardware circuit CombPHY is designed to be powered, then disable the
parent node and child nodes of usbdp_phy, keeping the USBDP PHY in an uninitialized state to
achieve the lowest power consumption
&usbdp_phy {
        status = "disabled";
};
#Case 2. If the actual hardware circuit CombPHY is not powered, then enable the usbdp_phy
node and disable related child nodes to prevent system startup exceptions or USB download
function exceptions
&usbdp_phy {
        rockchip,usbdpphy-clamp; /* To avoid power-off affecting bus access and Logic
leakage to USBDP PHY */
        maximum-speed = "high-speed"; /* Limit u2 only, to avoid initializing USBDP PHY */
        status = "okay";
};

#Configure the USBDP CombPHY child nodes
&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
};

#Configure the DP controller
&dp {
        status = "disabled";
};

#Configure the USB3.1 OTG0 Controller
#Configure dr_mode = "otg"
#Configure "phys = <&u2phy0_otg>", which means not to reference the USBDP PHY
#Configure maximum-speed = "high-speed", to inform the DWC3 driver to limit USB to USB2.0
only
#Configure "extcon" property, to support automatic switching between Device/Host mode
#Configuration property "snps,dis_u2_susphy_quirk", to disable the controller's hardware
suspend usb2 phy function, improving the stability of USB communication
#Configuration property "snps,usb2-lpm-disable", to disable the controller's Host mode LPM
function, improving the compatibility of USB peripherals
&usb_drd0_dwc3 {
        dr_mode = "otg";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        extcon = <&u2phy0>;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        status = "okay";
};
```

<!-- en PDF p.34; unit 190 -->

### 4.6 Configuration DTS USB 3.1 pour le type A {#46-usb-31-dts-configuration-for-type-a}

<!-- en PDF p.34; unit 191 -->

Consultez la configuration arch/arm64/boot/dts/rockchip/rk3576-evb1.dtsi pour la configuration USB3 OTG1 DTS.

<!-- en PDF p.34; unit 192 -->

```text
#USB2.0 PHY1 configuration for "phy-supply" attribute to control VBUS output at 5V
&u2phy1_otg {
        phy-supply = <&vcc5v0_host>;
}

#VBUS GPIO configuration to control this GPIO in the USB2.0 PHY driver
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio0 RK_PC7 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_device>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#Enable USB3.1/SATA/PCIe Combo PHY
&combphy1_psu {
        status = "okay";
};

#Configure USB3.1 OTG1 Controller
&usb_drd1_dwc3 {
        dr_mode = "host";
        status = "okay";
};
```

<!-- en PDF p.34; unit 193 -->

### 4.7 Configuration DTS pour PHY USB sans alimentation {#47-dts-configuration-for-usb-phy-without-power-supply}

<!-- en PDF p.34; unit 194 -->

L'alimentation externe pour les multiplexages USBDP PHY (OTG0 USB3.1 et DP) et ComboPHY1 (OTG1 USB3.1 et PCIe1/SATA1) peut être laissée sans puissance pour réduire la consommation d'énergie opérationnelle du système et simplifier la conception du circuit matériel. Cependant, il est nécessaire de modifier la configuration DTS correspondante dans le logiciel pour éviter les exceptions de démarrage du système ou les anomalies de fonctionnalité USB.

<!-- en PDF p.35; unit 195 -->

#### 4.7.1 Configuration des DTS PHY USBDP sans alimentation {#471-usbdp-phy-dts-configuration-without-power-supply}

<!-- en PDF p.35; unit 196 -->

```text
&usbdp_phy {
        rockchip,usbdpphy-clamp; /* Prevent power-off from affecting bus access and Logic
leakage to USBDP PHY */
        maximum-speed = "high-speed"; /* Restrict u2 only, to avoid initializing USBDP PHY
*/
        status = "okay";
};

&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
};
```

<!-- en PDF p.35; unit 197 -->

Registre d'activation du noyau

<!-- en PDF p.35; unit 198 -->

```text
rockchip-usbdp-phy 2b010000.phy: Failed to enable usbdpphy because clamp is set
rockchip-usbdp-phy: probe of 2b010000.phy failed with error -95
```

<!-- en PDF p.35; unit 199 -->

De plus, l'outil clignotant doit désactiver la fonction de téléchargement USB3; sinon, il y aura un problème avec l'échec du firmware de téléchargement de Maskrom. La méthode de modification est la suivante : Pour l'outil Windows config.ini modification : USB3_TRANSFER=FALSE Pour l'outil Linux config.ini modification : usb3_transfer_on=false

<!-- en PDF p.35; unit 200 -->

#### 4.7.2 Configuration de DTS sans puissance ComboPHY1 {#472-combophy1-powerless-dts-configuration}

<!-- en PDF p.35; unit 201 -->

ComboPHY1 est utilisé pour l'USB 3.1 de OTG1, mais il affecte également l'accès OTG1 à USB2 au bus SoC. Par conséquent, la configuration DTS doit être effectuée en fonction de l'utilisation de OTG1 USB2.0.

<!-- en PDF p.35; unit 202 -->

1. OTG1 USB 3.1 n'est pas utilisé, mais la fonctionnalité USB 2.0 est requise

<!-- en PDF p.35; unit 203 -->

```text
&combphy1_psu {
        rockchip,dis-u3otg1-port;
        status = "okay";
};

&usb_drd1_dwc3 {
        dr_mode = "host";
        phys = <&u2phy1_otg>, <&combphy1_psu PHY_TYPE_USB3>;  /* This must reference
combphy1_psu */
        phy-names = "usb2-phy", "usb3-phy";
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        status = "okay";
};
```

<!-- en PDF p.36; unit 205 -->

2. OTG1 USB 2.0 et USB 3.1 ne sont pas tous les deux utilisés

<!-- en PDF p.36; unit 206 -->

```text
&combphy1_psu {
        status = "disabled";
};

&usb_drd1_dwc3 {
        status = "disabled";
};
```

<!-- en PDF p.36; unit 207 -->

### 4.8 Considérations pour configurer le DT USB Linux {#48-considerations-for-configuring-linux-usb-dt}

<!-- en PDF p.36; unit 208 -->

#### 4.8.1 Principales propriétés de l'USB DT {#481-important-properties-of-usb-dt}

<!-- en PDF p.36; unit 209 -->

##### 4.8.1.1 Attributs du contrôleur USB {#4811-usb-controller-attributes}

<!-- en PDF p.36; unit 210 -->

1. Le "switch-usb-role" est exclusivement utilisé pour les interfaces standard de type C équipées d'une puce de contrôleur PD, et l'attribut dr_mode doit être configuré comme "otg"; si dr_mode n'est pas en mode "otg", ne pas configurer le "switch-usb-role";

<!-- en PDF p.36; unit 211 -->

2. La fonction principale de l'attribut «extcon» est de changer dynamiquement le mode OTG, adapté aux conceptions de circuits matériels d'interfaces de type C non standard (équipées d'une puce de contrôleur PD), telles que les interfaces Micro USB ou les interfaces de type A, et dans les schémas où le contrôleur est configuré en mode «otg», pour obtenir un changement dynamique du mode OTG;

<!-- en PDF p.36; unit 212 -->

3. "snps,dis_u2_susphy_quirk", désactive la fonction de suspension automatique du matériel de contrôleur USB pour le phy usb2, principalement utilisé en solutions USB 2.0 uniquement pour améliorer la stabilité de la communication USB;

<!-- en PDF p.36; unit 213 -->

4. "snps,usb2-lpm-disable", désactive la fonction LPM du contrôleur USB en mode Host, principalement utilisée dans les solutions USB 2.0 uniquement pour améliorer la compatibilité des périphériques USB.

<!-- en PDF p.36; unit 214 -->

##### 4.8.1.2 Attributs de PHY USB2 {#4812-usb2-phy-attributes}

<!-- en PDF p.36; unit 215 -->

1. "vbus-approvisionnement" et "phy-approvisionnement" sont tous deux utilisés pour contrôler la sortie de 5V VBUS, mais ils ont différents scénarios d'utilisation. "vbus-approvisionnement" est utilisé pour le port OTG, supportant le changement dynamique de VBUS. "phy- approvisionnement" est utilisé pour le port USB HOST, où VBUS 5V est toujours allumé après que le système se soit activé;

<!-- en PDF p.36; unit 216 -->

2. "rockchip,sel-pipe-phystatus", cet attribut est utilisé pour configurer le registre de contrôle USB GRF, en sélectionnant le phystatus de tube de contrôle GRF, remplaçant le contrôle du PHY USBDP. Il est principalement utilisé dans les solutions USB 2.0 seulement. Si le PHY USBDP n'est pas activé, cet attribut doit être ajouté; sinon, le périphérique USB ne peut pas fonctionner correctement;

<!-- en PDF p.36; unit 217 -->

3. "rockchip,typec-vbus-det", utilisé pour soutenir les conceptions matérielles où le type-C VBUS_DET est toujours tiré haut;

<!-- en PDF p.36; unit 218 -->

4. "rockchip,dis-u2-susphy", désactive l'entrée dynamique du pilote USB2 PHY en mode suspendu, principalement <!-- en PDF p.37; unité 219 --> utilisée dans les solutions USB 2.0 seulement, pour maintenir l'horloge de sortie USB2 PHY à la commande USB.

<!-- en PDF p.37; unit 220 -->

##### 4.8.1.3 Propriétés du Combo PHY USBDP {#4813-usbdp-combo-phy-properties}

<!-- en PDF p.37; unit 221 -->

1. "rockchip, dp-lane-mux", dans les solutions de type C non-complètes, configure le numéro de la voie pour la cartographie DP. DP prend en charge 2 ou 4 voies, par exemple, "rockchip,dp-lane-mux = &lt;2, 3&gt;;" indique que DP Lane0 est mapé à Lane2 du PHY USBDP, et DP Lane1 est mapé à Lane3 du PHY USBDP; de même, "rockchip,dp-lane-mux = &lt;0, 1, 2, 3&gt;;" indique que DP Lane0 est cartographié à Lane0 du PHY USBDP, et ainsi de suite, et ainsi de suite. Note: Dans les circuits réels, si seulement USB3.1 est pris en charge mais pas DP, "rockchip,dp-lane-mux" doit encore être configuré; sinon, le pilote USBDP PHY ne peut pas attribuer automatiquement des voies à USB3.1.

<!-- en PDF p.37; unit 222 -->

2. vitesse maximale = "haute vitesse"; cette propriété limite l'USB à USB2.0 uniquement dans le pilote PHY USBDP, notez que cette propriété est configurée dans le nœud parent usbdp_phy.

<!-- en PDF p.37; unit 223 -->

##### 4.8.1.4 Propriétés de l'USBC {#4814-usbc-properties}

<!-- en PDF p.37; unit 224 -->

1. Le noeud USBc agit généralement comme un nœud enfant de i2c, et en plus des propriétés de base telles que compatible et reg, il comprend également deux nœuds enfants: port et connecteur. Le nœud de port est utilisé pour configurer la propriété de commutateur de rôle qui interagit avec le contrôleur USB; le noeud de connecteur, outre la configuration des propriétés de base de PD, comprend également altmodes et ports (utilisés pour configurer le commutateur d'orientation et altmode mux ) 2 nœuds enfants.

<!-- en PDF p.37; unit 225 -->

2. Dans le nœud de connecteur, les propriétés évier-pdos et source-pdos sont utilisées pour configurer les niveaux de tension/courant et d'autres capacités de puissance supportées par RK3576 lorsqu'ils agissent comme un Sink et Source, respectivement. Il est important de noter que les niveaux de tension/courant doivent être compatibles avec les capacités du CI de charge. Les champs des propriétés évier-pdos et source-pdos doivent adhérer au Spec PD, et les champs clés doivent utiliser les macros définies dans le fichier suivant. include/dt-bindings/usb/pd.h

<!-- en PDF p.37; unit 226 -->

## 5. Commandes de commutation USB en mode OTG RK3576 {#5-rk3576-usb-otg-mode-switching-commands}

<!-- en PDF p.37; unit 227 -->

Le SDK RK3576 prend en charge le passage de l'OTG USB au mode Host ou périphérique par des méthodes logicielles, indépendamment de la broche OTG ID du circuit matériel USB ou de l'interface Type-C. Il existe deux méthodes pour changer le noyau Linux-6.1 de RK3576 : Note : La méthode 1 repose sur la configuration correcte du DTS USB et n'est applicable qu'aux conceptions de circuits matériels sans interfaces Type-C. La méthode 2 n'a pas de restrictions. Par conséquent, lorsque vous ne savez pas si le matériel et les logiciels sont adaptés correctement, la méthode 2 est recommandée. Méthode 1. [Légué]

<!-- en PDF p.38; unit 228 -->

```text
#1.Force host mode
  echo host > /sys/devices/platform/2602e000.syscon/2602e000.syscon:usb2-phy@0/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/2602e000.syscon/2602e000.syscon:usb2-
phy@0/otg_mode
```

<!-- en PDF p.38; unit 229 -->

Méthode 2. [Nouvelle]

<!-- en PDF p.38; unit 230 -->

```text
#1.Force host mode
  echo host > /sys/kernel/debug/usb/23000000.usb/mode
#2.Force peripheral mode
  echo device > /sys/kernel/debug/usb/23000000.usb/mode
```

<!-- en PDF p.38; unit 231 -->

## 6. Liste de support des puces de contrôleur de type C {#6-type-c-controller-chip-support-list}

<!-- en PDF p.38; unit 232 -->

Tableau 17 Liste de soutien pour puces de contrôleur de type C

<!-- en PDF p.38; unit 233 -->

| Modèle de puce de contrôleur de type C | Linux-6.1 | Descriptif |
| --- | --- | --- |
| ANX7411 | Lors des essais | Le pilote logiciel est pris en charge, fonctionnalité à tester plus avant |
| AW35615 | Pris en charge | Recommandé pour une utilisation prioritaire, bonne compatibilité avec le mode Alt DisplayPort Entièrement compatible avec le matériel et le logiciel FUSB302 |
| ET7301B | Pris en charge | Entièrement compatible avec le matériel et le logiciel FUSB302note1 |
| ET7303 | Pris en charge | Matériel compatible avec FUSB302, pilote logiciel très similaire à RT1711note2 |
| FUSB302 | Pris en charge | Chip commun utilisé dans la plate-forme RKnote2 |
| HUSB311 | Pris en charge | Chip par défaut de RK3576 EVB utilisé Matériel compatible avec FUSB302, mais le pilote logiciel n'est pas compatiblenote3 |
| RT1711H | Pris en charge | Matériel compatible avec FUSB302, pilote logiciel très similaire à ET7303note4 |
| WUSB3801 | Non pris en charge | Un mécanisme de communication à fil unique personnalisé, taux d'erreur élevé, ne peut garantir une communication stable. |

<!-- en PDF p.38; unit 234 -->

Note 1. Linux-6.1 adopte le cadre logiciel et le protocole TCPCI du TCCM, qui peuvent théoriquement être <!-- en PDF p.39; unité 235 --> compatibles avec toutes les puces de contrôleur Type-C conçues sur la base de la norme TCPCI (par exemple ET7303/HUSB311/RT1711H); note2. La ET7303 (il est entendu que l'usine originale ne fournit pas actuellement un grand paquet) a été vérifiée par le biais de la plate-forme RK. Le noyau doit activer séparément CONFIG_TYPEC_ET7303. Pour une configuration DTS détaillée, veuillez vous référer à la section Type-C USB 3.1/DP Full Function DTS Configuration pour le noeud usbc0, seul le nom du noeud, l'adresse de la rég et les attributs compatibles doivent être modifiés. note3. FUSB302 peut être directement remplacé par HUSB311. Le noyau doit utiliser CONFIG_TYPEC_HUSB311 séparément, et les points de configuration DTS à noter sont les mêmes que la note précédente2. note4. RT1711H est compatible avec FUSB302/ET7303 et le pilote logiciel est très similaire à ET7303. Le noyau doit activer CONFIG_TYPEC_RT1711H séparément, et les points de configuration DTS à noter sont les mêmes que la note précédente2.

<!-- en PDF p.39; unit 236 -->

## 7. Documents de référence {#7-reference-documents}

<!-- en PDF p.39; unit 237 -->

1. Spécifications universelles de câble et de connecteur de type C pour bus série

<!-- en PDF p.39; unit 238 -->

2. Spécification de la livraison de puissance de bus série universelle

<!-- en PDF p.39; unit 239 -->

3. Guide du développeur Rockchip USB FR

<!-- en PDF p.39; unit 240 -->

4. Manuel de référence technique de Rockchip RK3576

<!-- en PDF p.39; unit 241 -->

5. Schéma schématique du matériel RK3576 EVB1/EVB2/TEST1/TEST2

## Différences de sources et notes d'adaptation {#source-differences-and-adaptation-notes}

Les exemples de sources diffèrent dans le cas du chemin, les noms de noeuds, les commentaires et les scissions de page. L'appendice conserve les blocs de code de source alternative séparément; ce sont des exemples indépendants, pas un script exécutable. Les données de puissance ne s'appliquent qu'aux scénarios d'essai déclarés par le fournisseur et ne sont pas validées par le présent site.

Anglais V1.2.0 élargit spécifiquement §4.5 Type-C USB2-seulement avec des boîtiers USBDP alimentés/non alimentés et des exemples de cailloux, de pinces de typeusbdpphy / d'explications de vitesse maximale. Son code complet est conservé; les exemples précédents chinois restent à tracer séparément. Les deux sources mentionnent seulement deux PHYS USB2 mais listent PHY1/PHY2/PHY3 au paragraphe 3.2.1 : une incohérence de source non résolue. La phrase anglaise extcon dit ambiguëment que le type-C n'est pas standard avec un contrôleur PD, alors que le contexte chinois exclut le schéma type-C standard PD. Vérifiez le câblage Micro/Type-A réel, dr_mode et l'implémentation du pilote. Les chemins AW35615, phy/phy et topcase RK3576 répétés restent des orthographes sources.

## Annexe du code original de source alternative {#alternate-source-original-code-appendix}

**CN PDF p.18 · #159**

```text
usb2phy_grf: syscon@2602e000 {
        compatible = "rockchip,RK3576-usb2phy-grf", "syscon",
                     "simple-mfd";
        ......

        // USB2.0 PHY0
        u2phy0: usb2-phy@0 {
                compatible = "rockchip,RK3576-usb2phy";
                ......
                u2phy0_otg: otg-port {
                        #phy-cells = <0>;
                        status = "disabled";
                };
        };

        // USB2.0 PHY1
        u2phy1: usb2-phy@2000 {
                compatible = "rockchip,RK3576-usb2phy";
                ......
                u2phy1_otg: otg-port {
                        #phy-cells = <0>;
                        status = "disabled";
                };
        };
};

#USB3.1/DP Combo PHY
usbdp_phy: phy@2b010000 {
        compatible = "rockchip,rk3576-usbdp-phy";
        ......
        usbdp_phy_dp: dp-port {
                #phy-cells = <0>;
                status = "disabled";
        };
```

**CN PDF p.19 · #160**

```text
        usbdp_phy_u3: u3-port {
                #phy-cells = <0>;
                status = "disabled";
        };
};

#USB3.1/SATA/PCIe PHY1
combphy1_psu: phy@2b060000 {
        compatible = "rockchip,rk3576-naneng-combphy";
        ......
};
```

**CN PDF p.19 · #163**

```text
#USB2.0 PHY配置属性"rockchip,typec-vbus-det"，表⽰⽀持Type-C VBUS_DET常拉⾼的硬件设计
&u2phy0_otg {
        rockchip,typec-vbus-det;
};

#USB3.1/DP PHY，需要根据硬件设计，配置属性"sbu1-dc-gpios"和"sbu2-dc-gpios"
&usbdp_phy {
        orientation-switch;
        svid = <0xff01>;
        sbu1-dc-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
        sbu2-dc-gpios = <&gpio2 RK_PA7 GPIO_ACTIVE_HIGH>;

        port {
                #address-cells = <1>;
                #size-cells = <0>;
                usbdp_phy_orientation_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_orien_sw>;
                };

                usbdp_phy_dp_altmode_mux: endpoint@1 {
                        reg = <1>;
                        remote-endpoint = <&dp_altmode_mux>;
                };
        };
};

#USB3.1 OTG0 Controller
&usb_drd0_dwc3 {
        dr_mode = "otg";
        usb-role-switch;
        port {
                usb_drd0_role_switch: endpoint {
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};
```

**CN PDF p.20 · #164**

```text
#VBUS GPIO配置，在Type-C控制器芯⽚驱动中控制该GPIO
vbus5v0_typec: vbus5v0-typec {
        compatible = "regulator-fixed";
        regulator-name = "vbus5v0_typec";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio0 RK_PD1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_device>;
        pinctrl-names = "default";
        pinctrl-0 = <&usb_otg0_pwren>;
};

#配置外置Type-C控制器芯⽚HUSB311
#需要根据实际的硬件设计，配置"I2C/interrupts/vbus-supply/usb_con"的属性
&i2c2 {
        status = "okay";

        usbc0: husb311@4e {
                compatible = "hynetek,husb311"; // 注意本 Note 1
                reg = <0x4e>;
                interrupt-parent = <&gpio0>;
                interrupts = <RK_PA5 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";

                port {
                        usbc0_role_sw: endpoint {
                                remote-endpoint = <&usb_drd0_role_switch>;
                        };
                };

                usb_con: connector {
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        try-power-role = "sink";
                        op-sink-microwatt = <1000000>;

                        // 须根据实际的硬件设计进⾏配置充电/供电能⼒
                        sink-pdos =
                                <PDO_FIXED(5000, 1000, PDO_FIXED_USB_COMM)>;
                        source-pdos =
                                <PDO_FIXED(5000, 3000, PDO_FIXED_USB_COMM)>;

                        altmodes {
                                #address-cells = <1>;
                                #size-cells = <0>;

                                altmode@0 {
                                        reg = <0>;
                                        svid = <0xff01>;
```

**CN PDF p.21 · #165**

```text
                                        vdo = <0xffffffff>;
                                };
                        };

                        ports {
                                #address-cells = <1>;
                                #size-cells = <0>;

                                port@0 {
                                        reg = <0>;
                                        usbc0_orien_sw: endpoint {
                                                remote-endpoint =
<&usbdp_phy_orientation_switch>;
                                        };
                                };

                                port@1 {
                                        reg = <1>;
                                        dp_altmode_mux: endpoint {
                                                remote-endpoint =
<&usbdp_phy_dp_altmode_mux>;
                                        };
                                };
                        };
                };
        };
```

**CN PDF p.21 · #168**

```text
#配置外置Type-C控制器芯⽚HUSB311
&i2c2 {
        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                ...... // 其它同HUSB311
        };
};
```

**CN PDF p.21 · #170**

```text
diff --git a/drivers/usb/typec/tcpm/fusb302.c b/drivers/usb/typec/tcpm/fusb302.c
index 77a050cd2e88..72bef94887b4 100644
--- a/drivers/usb/typec/tcpm/fusb302.c
+++ b/drivers/usb/typec/tcpm/fusb302.c
@@ -105,6 +105,7 @@ struct fusb302_chip {
        bool vbus_on;
        bool charge_on;
        bool vbus_present;
+       bool wakeup;
        enum typec_cc_polarity cc_polarity;
        enum typec_cc_status cc1;
        enum typec_cc_status cc2;
```

**CN PDF p.22 · #171**

```text
@@ -1769,7 +1770,8 @@ static int fusb302_probe(struct i2c_client *client,
                dev_err(dev, "cannot request IRQ for GPIO Int_N, ret=%d", ret);
                goto tcpm_unregister_port;
        }
-       enable_irq_wake(chip->gpio_int_n_irq);
+       chip->wakeup = device_property_read_bool(dev, "wakeup-source");
+       device_init_wakeup(dev, true);
        i2c_set_clientdata(client, chip);

        return ret;
@@ -1788,7 +1790,7 @@ static void fusb302_remove(struct i2c_client *client)
 {
        struct fusb302_chip *chip = i2c_get_clientdata(client);

-       disable_irq_wake(chip->gpio_int_n_irq);
+       device_init_wakeup(chip->dev, false);
        free_irq(chip->gpio_int_n_irq, chip);
        kthread_destroy_worker(chip->irq_worker);
        cancel_delayed_work_sync(&chip->bc_lvl_handler);
@@ -1809,6 +1811,11 @@ static int fusb302_pm_suspend(struct device *dev)

        /* Make sure any pending irq_work is finished before the bus suspends */
        kthread_flush_worker(chip->irq_worker);
+
+       if (device_may_wakeup(dev) && (!chip->vbus_on || chip->wakeup))
+               enable_irq_wake(chip->gpio_int_n_irq);
+       else
+               disable_irq(chip->gpio_int_n_irq);
        return 0;
 }

@@ -1819,6 +1826,11 @@ static int fusb302_pm_resume(struct device *dev)
        u8 pwr;
        int ret = 0;

+       if (device_may_wakeup(dev) && (!chip->vbus_on || chip->wakeup))
+               disable_irq_wake(chip->gpio_int_n_irq);
+       else
+               enable_irq(chip->gpio_int_n_irq);
+
        /*
         * When the power of fusb302 is lost or i2c read failed in PM S/R
         * process, we must reset the tcpm port first to ensure the devices
```

**CN PDF p.22 · #174**

```text
#USB2.0 PHY配置"phy-supply"属性，⽤于控制VBUS输出5V
&u2phy0_otg {
        phy-supply = <&vcc5v0_otg>;
};
```

**CN PDF p.23 · #175**

```text
#VBUS GPIO配置，在USB2.0 PHY驱动中控制该GPIO
vcc5v0_otg: vcc5v0-otg {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_otg";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio0 RK_PD1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_device>;
        pinctrl-names = "default";
        pinctrl-0 = <&usb_otg0_pwren>;
};

#USB3.1/DP PHY0，只需配置DP使⽤lane2/3,驱动会⾃动分配lane0/1给USB3.1 Rx/Tx
#如果硬件设计DP使⽤lane0/1，则此处应配置"rockchip,dp-lane-mux = <0 1>"
#注意：实际电路中，即使未⽀持DP，也需要配置"rockchip,dp-lane-mux"，否则USBDP PHY驱动⽆法⾃
动分配lane给USB3.1
&usbdp_phy {
        rockchip,dp-lane-mux = <2 3>;
};

#USB3.1 OTG0 Controller
#配置"dr_mode"为"otg"，同时配置"extcon"属性，才能⽀持软件切换Device/Host mode
&usb_drd0_dwc3 {
        dr_mode = "otg";
        extcon = <&u2phy0>;
        status = "okay";
};
```

**CN PDF p.23 · #178**

```text
#USB2.0 PHY0配置
#配置属性"phy-supply"，⽤于控制VBUS输出5V
#配置属性"rockchip,sel-pipe-phystatus"，表⽰选择GRF控制pipe phystatus，替代USBDP PHY的
控制
#配置属性"rockchip,dis-u2-susphy"，otg mode为可选项，表⽰关闭USB2 PHY驱动动态进⼊suspend
mode的功能
&u2phy0_otg {
        vbus-supply = <&vcc5v0_otg>;
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#VBUS GPIO配置，在USB2.0 PHY驱动中控制该GPIO
vcc5v0_otg: vcc5v0-otg {
        ...
};
```

**CN PDF p.24 · #179**

```text
#USB3.1/DP PHY，配置DP使⽤lane0/1/2/3
#需要根据实际的硬件设计，配置属性"rockchip,dp-lane-mux"
#配置属性maximum-speed = "high-speed"，通知USBDP PHY驱动将USB限制为USB2.0 only
&usbdp_phy {
        maximum-speed = "high-speed";
        rockchip,dp-lane-mux = < 0 1 2 3 >;
        status = "okay";
};

&usbdp_phy_dp {
        status = "okay";
};

&usbdp_phy_u3 {
        status = "okay";
};

#配置属性"maximum-speed"，通知DWC3驱动将USB限制为USB2.0 only
#配置属性"snps,dis_u2_susphy_quirk"，关闭控制器硬件suspend usb2 phy的功能，提⾼USB通信的
稳定性
#配置属性"snps,usb2-lpm-disable"，关闭控制器Host mode的LPM功能，提⾼USB外设的兼容性
&usb_drd0_dwc3 {
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        extcon = <&u2phy0>;
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        status = "okay";
};
```

**CN PDF p.24 · 188**

```text
#USB2.0 PHY0注册typec orientation switch，⽤于与TCPM⼦系统交互，获取USB热拔插的信息
&u2phy0 {
        orientation-switch;
        status = "okay";

        port {
                u2phy0_orientation_switch: endpoint {
                        remote-endpoint = <&usbc0_orien_sw>;
                };
        };
};

#USB2.0 PHY0 OTG配置
#配置属性"rockchip,sel-pipe-phystatus",表⽰选择GRF控制pipe phystatus，替代USBDP PHY的
控制
#配置属性"rockchip,typec-vbus-det"，表⽰⽀持Type-C VBUS_DET常拉⾼的硬件设计
#配置属性"rockchip,dis-u2-susphy"，可选项，表⽰关闭USB2 PHY驱动动态进⼊suspend mode的功能
&u2phy0_otg {
```

**CN PDF p.25 · #183**

```text
        rockchip,sel-pipe-phystatus;
        rockchip,typec-vbus-det;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#disable USBDP PHY0的所有相关节点，让USBDP PHY0处于未初始化状态，达到最低功耗的⽬的
&usbdp_phy {
        status = "disabled";
};

&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
};

&dp {
        status = "disabled";
};

#配置USB3.1 OTG0 Controller
#配置"phys = <&u2phy0_otg>",即不引⽤USBDP PHY
#配置maximum-speed = "high-speed"，通知DWC3驱动将USB限制为USB2.0 only
#配置属性"snps,dis_u2_susphy_quirk"，关闭控制器硬件suspend usb2 phy的功能，提⾼USB通信的
稳定性
#配置属性"snps,usb2-lpm-disable"，关闭控制器Host mode的LPM功能，提⾼USB外设的兼容性
&usb_drd0_dwc3 {
        dr_mode = "otg";
        status = "okay";
        maximum-speed = "high-speed";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        usb-role-switch;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        port {
                usb_drd0_role_switch: endpoint {
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};

#配置外置Type-C控制器芯⽚HUSB311
#需要根据实际的硬件设计，配置"I2C/interrupts/vbus-supply/usb_con"的属性
#需要配置usbc0_orien_sw的属性remote-endpoint = <&u2phy0_orientation_switch>
&i2c2 {
        status = "okay";
        usbc0: husb311@4e {
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                interrupt-parent = <&gpio0>;
                interrupts = <RK_PC4 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
```

**CN PDF p.26 · #184**

```text
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";

                port {
                        usbc0_role_sw: endpoint {
                                remote-endpoint = <&usb_drd0_role_switch>;
                        };
                };

                usb_con: connector {
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        ......
                        port {
                                usbc0_orien_sw: endpoint {
                                        remote-endpoint =
<&u2phy0_orientation_switch>;
                                };
                        };
                };
        };
```

**CN PDF p.26 · #186**

```text
#USB2.0 PHY0 OTG配置
#配置属性"rockchip,sel-pipe-phystatus",表⽰选择GRF控制pipe phystatus，替代USBDP PHY的
控制
#配置属性"rockchip,dis-u2-susphy"，必选项，表⽰关闭USB2 PHY驱动动态进⼊suspend mode的功能
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#disable USBDP PHY的所有相关节点，让USBDP PHY0处于未初始化状态，达到最低功耗的⽬的
&usbdp_phy {
        status = "disabled";
};

&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
}

#配置USB3.1 OTG0 Controller
#配置dr_mode = "peripheral"，通知DWC3驱动初始化为Device only mode
#配置"phys = <&u2phy0_otg>",即不引⽤USBDP PHY
```

**CN PDF p.27 · #187**

```text
#配置maximum-speed = "high-speed"，通知DWC3驱动将USB限制为USB2.0 only
#配置属性"snps,dis_u2_susphy_quirk"，关闭控制器硬件suspend usb2 phy的功能，提⾼USB通信的
稳定性
&usb_drd0_dwc3 {
        dr_mode = "peripheral";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
        status = "okay";
};
```

**CN PDF p.27 · #189**

```text
#USB2.0 PHY0 OTG配置
#配置属性"rockchip,sel-pipe-phystatus",表⽰选择GRF控制pipe phystatus，替代USBDP PHY的
控制
#配置属性"rockchip,dis-u2-susphy"，otg mode为可选项，表⽰关闭USB2 PHY驱动动态进⼊suspend
mode的功能
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#disable USBDP PHY的所有相关节点，让USBDP PHY0处于未初始化状态，达到最低功耗的⽬的
&usbdp_phy {
        status = "disabled";
};

&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
}

#配置USB3.1 OTG0 Controller
#配置dr_mode = "otg"
#配置"phys = <&u2phy0_otg>",即不引⽤USBDP PHY
#配置maximum-speed = "high-speed"，通知DWC3驱动将USB限制为USB2.0 only
#配置"extcon"属性，才能⽀持⾃动切换Device/Host mode
#配置属性"snps,dis_u2_susphy_quirk"，关闭控制器硬件suspend usb2 phy的功能，提⾼USB通信的
稳定性
#配置属性"snps,usb2-lpm-disable"，关闭控制器Host mode的LPM功能，提⾼USB外设的兼容性
&usb_drd0_dwc3 {
        dr_mode = "otg";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        extcon = <&u2phy0>;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        status = "okay";
```

**CN PDF p.28 · #190**

```text
};
```

**CN PDF p.28 · #193**

```text
#USB2.0 PHY1配置"phy-supply"属性，⽤于控制VBUS输出5V
&u2phy1_otg {
        phy-supply = <&vcc5v0_host>;
}

#VBUS GPIO配置，在USB2.0 PHY驱动中控制该GPIO
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio0 RK_PC7 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_device>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#使能USB3.1/SATA/PCIe Combo PHY
&combphy1_psu {
        status = "okay";
};

#配置USB3.1 OTG1 Controller
&usb_drd1_dwc3 {
        dr_mode = "host";
        status = "okay";
};
```

**CN PDF p.29 · #197**

```text
&usbdp_phy {
        rockchip,usbdpphy-clamp; /* 避免断电影响到总线访问和Logic漏电到USBDP PHY */
        maximum-speed = "high-speed"; /* 限制 u2 only，避免初始化 USBDP PHY */
        status = "okay";
};

&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
};
```

**CN PDF p.29 · #204**

```text
&combphy1_psu {
        rockchip,dis-u3otg1-port;
        status = "okay";
};

&usb_drd1_dwc3 {
        dr_mode = "host";
        phys = <&u2phy1_otg>, <&combphy1_psu PHY_TYPE_USB3>;  /* 这⾥必须要引⽤
combphy1_psu */
        phy-names = "usb2-phy", "usb3-phy";
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        status = "okay";
};
```

**CN PDF p.31 · #228**

```text
#1.Force host mode
  echo host > /sys/devices/platform/2602e000.syscon/2602e000.syscon:usb2-
phy@0/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/2602e000.syscon/2602e000.syscon:usb2-
phy@0/otg_mode
```

{% endraw %}


<!-- rk3576-hardware-v11-deep-20261109 -->

## Supplément matériel USB et Type-C RK3576 : multiplexage, récupération et protection {#rk3576-usb-and-type-c-hardware-supplement-multiplexing-recovery-and-protection}

Cette section ajoute des contraintes de circuit du Guide de conception du matériel V1.1 tout en préservant le guide USB et DTS existant. Le nombre de contrôleurs n'est pas le nombre de ports de produits utilisables simultanément : résoudre le multiplexage PHY, les rôles d'hôte/dispositif et la puissance en premier.

Basé sur le guide de conception matérielle RK3576 V1.1 (2024-05-28) en chinois et en anglais, pour la conception de cartes SoC. Les supports CM5 doivent suivre l'interface du module ; Sige5 peut établir une référence logicielle/périphérique. Ce guide ne prescrit pas un SDK/BSP ou un noyau pour chaque produit ; vérifiez chaque carte. Les valeurs sont des références sources, pas des mesures ArmSoM.

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.4

## Limites de multiplexage {#multiplexing-boundaries}

OTG0 USB3 partage un PHY Combo avec DP. USB2 possède un PHY séparé, mais USB2 et USB3 sur le même contrôleur ne peuvent pas avoir des rôles d'hôte/dispositif opposés. OTG1 ComboPHY1 actions PCIe1/SATA1. Le guide indique explicitement que la sélection PCIe/SATA désactive également USB2 OTG1; ne présumez pas que sa portion à basse vitesse demeure indépendante.

## Réserver les voies et les broches de détection à droite {#reserve-the-right-lanes-and-detection-pins}

Même un produit uniquement hôte devrait conserver USB2_OTG0_DP/DM et VBUSDET pour téléchargement/débogue. Le téléchargement du firmware USB3 utilise le SSRX1/SSTX1; un DP à deux voies simultané nécessite l'échange d'information. L'orientation du type C, le contrôle PD et l'attribution DP doivent être en accord avec le circuit réel et le BSP, et non pas seulement avec l'aspect du connecteur.

## VBUSDET et protection {#vbusdet-and-protection}

VBUSDET a environ 40k. Le niveau élevé en mode périphérique est de 2,7–3.3V, généralement 3V; un seuil de détection au-dessus de 2.3V ne rend pas la broche tolérante 5V. Le guide utilise le filtrage 100nF; la traction de type C 4.7k. . à 3.3V est une connexion de référence particulière. La capacité ESD USB2 est ≤3pF et SS ≤0,3pF. SS TX utilise un couplage AC 100nF et RX un lien de référence 0. L'hôte 5V a besoin de limiter et de filtrer le courant; la capacité en vrac du disque dur nécessite également une évaluation par inrush.

## Paramètres de conception et tableau d ' examen {#design-parameters-and-review-table}

| Article | Valeur ou montant net | Note de réexamen |
| --- | --- | --- |
| Résistance de la série USB2 | 2.2Ω | DP/DM par schéma de référence |
| Protection des ID | 100 Écus + EDD | Vers 12k-.Pull-up interne vers USB 1.8V |
| Raccordement SS TX | 100nF | 0201 recommandé; protection près du connecteur |
| Filtre d'hôte | 22μF + 100nF | Référence du disque dur ≥ 100μF; évaluer l'inrush |

## Circuits et figures de référence {#reference-circuits-and-figures}

Les pages de référence ci-dessous contiennent les chiffres de circuit ou de chronométrage pertinents ; cliquez pour la pleine résolution. Les désignateurs et les valeurs des composants appartiennent à la conception de référence et non à un schéma de produit ArmSoM.

[![RK3576 référence de conception-guide · 2-71 / 2-72](/assets/rk3576-hardware-series/rk3576-en-p90.webp)](/assets/rk3576-hardware-series/rk3576-en-p90.webp)

Original anglais · PDF 90 · 2-71 / 2-72

## Produits ArmSoM et trajectoire de développement {#armsom-products-and-development-path}

CM5 apporte le calcul intégré à un support personnalisé; Sige5 prend en charge l'évaluation initiale Linux et périphérique. La capacité d'interface SoC ne signifie pas que les deux produits l'exposent. Vérifiez les connecteurs, la révision du tableau et l'image du système avant d'acheter ou de mettre en page.

- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## Ordre de lecture des séries {#series-reading-order}

- [Série de conception matérielle RK3576: du système minimum au DDR et à l'USB](/fr/articles/rk3576-hardware-design-series/)
- [RK3576 système minimum : de l'examen schématique au premier démarrage répétable](/fr/articles/rk3576-hardware-bringup/)
- [RK3576 horloges de conception: 24MHz cristal, 32kHz horloges de garde et périphériques](/fr/articles/rk3576-clock-circuit-design/)
- [Conception de réinitialisation RK3576 : NPOR, RK806S-5, chien de garde et arrêt thermique](/fr/articles/rk3576-reset-watchdog-design/)
- [RK3576 conception de démarrage et de débogage : straps, Maskrom, UART et JTAG](/fr/articles/rk3576-boot-debug-design/)
- [RK3576 rails et découplage : planification des approvisionnements CPU, GPU, NPU et LOGIC](/fr/articles/rk3576-power-domain-design/)
- [RK3576 et RK806S-5 : sélection PMIC, broches de contrôle et retour](/fr/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 séquençage de l'alimentation et veille : réinitialisation, rails et chemins de réveil conservés](/fr/articles/rk3576-power-sequencing-standby/)
- [Circuits DDR RK3576 et alimentation : LPDDR4, LPDDR4X et LPDDR5](/fr/articles/rk3576-ddr-circuit-power/)
- [RK3576 Routage PCB DDR : impédance, longueur, chemins de retour et PDN](/fr/articles/rk3576-ddr-pcb-routing/)
