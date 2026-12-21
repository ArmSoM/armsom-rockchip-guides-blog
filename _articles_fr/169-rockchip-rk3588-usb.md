---
title: 'RK3588 USB Developer Guide: Matériel, PHY Power, DTS et Type-C'
description: 'RK3588 USB Developer Guide: Matériel, alimentation PHY, DTS et type-C · CN/EN V1.3.0'
excerpt: 'RK3588 USB Developer Guide: Matériel, PHY Power, DTS et Type-C'
translation_key: 169-rockchip-rk3588-usb
slug: 169-rockchip-rk3588-usb
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- RK3588
- USB
- Type-C
- PHY
- DTS
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Référence plate-forme: matériel USB complet pour fournisseur pour RK3588/RK3588S (CN/EN V1.3.0), noyau de référence Linux-5.10+. Il explique le matériel de contrôleur/PHY, la puissance, les options d'interface et la configuration DTS pour le développement USB spécifique au produit. Les cartes ArmSoM et les SDK/BSP ne sont pas confirmées; aucune validation matérielle n'a été effectuée. Vérifier le schéma, SoC/kernel, les correctifs de pilote, les fournitures PHY, les GPIO, le contrôleur PD et le câblage de port. Les tables de puissance, les commandes et les exemples de signaux sont des matériaux fournisseurs, et non des mesures ArmSoM. ZH utilise des chiffres de source chinoise; EN/RU/DE utilisent des chiffres de source anglaise. Les différences de source et le code unique sont préservés, et non mélangés silencieusement.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

<!-- en PDF p.5; unit 0 -->

## 1. Contrôleur USB RK3588 et PHY Introduction {#1-rk3588-usb-controller-and-phy-introduction}

<!-- en PDF p.5; unit 1 -->

RK3588 prend en charge 5 contrôleurs USB indépendants, dont 2 contrôleurs HOST USB 2.0, 2 contrôleurs OTG USB 3.1 et 1 contrôleur HOST USB 3.1. RK3588S possède un contrôleur USB 3.1 OTG de moins que RK3588. Les types spécifiques de contrôleurs USB sont présentés dans le tableau 1 ci-dessous. Pour des caractéristiques plus détaillées des contrôleurs USB, veuillez consulter la fiche technique RK3588. Tableau 1 Liste des contrôleurs USB RK3588

<!-- en PDF p.5; unit 2 -->

| Chips/Contrôleur | HÔTE USB 2.0 (EHCI et OHCI) | USB 3.1 OTG (DWC3&xHCI) | USB 3.1 Hôte(xHCI) |
| --- | --- | --- | --- |
| RK3588 | 2 | 2 | 1 |
| RK3588S | 2 | 1 | 1 |

<!-- en PDF p.5; unit 3 -->

RK3588 prend en charge 7 PHYs USB indépendants, dont : 4 PHYs USB 2.0, 2 PHYs USB 3.1/DP et 1 PHYs USB <!-- en PDF p.5; unité 4 --> 3.1/SATA/PCIe Combo PHY. RK3588S possède un PHY USB 2.0 de moins et un PHY USB 3.1/DP Combo de moins par rapport à RK3588. Tableau 2 Liste de support USB PHY RK3588

<!-- en PDF p.5; unit 5 -->

| Chip/PHY | PHY USB 2.0 | ComboPHIE USB3.1/DP | USB 3.1/SATA/PCIe ComboPHY |
| --- | --- | --- | --- |
| RK3588 | 4 [1 × port] | 2 | 1 |
| RK3588S | 3 [1 × port] | 1 | 1 |

<!-- en PDF p.5; unit 6 -->

Remarque :

<!-- en PDF p.5; unit 7 -->

1. Dans le tableau, le nombre N indique la prise en charge des contrôleurs USB indépendants N et des PHY USB;

<!-- en PDF p.5; unit 8 -->

2. Dans le tableau, [1 × ports] indique qu'un seul PHY ne supporte que 1 port USB;

<!-- en PDF p.5; unit 9 -->

3. Dans le tableau, « EHCI&OHCI » indique que le contrôleur USB intègre un contrôleur EHCI et un contrôleur OHCI. « DWC3&xHCI » indique que le contrôleur USB intègre un contrôleur DWC3 et un contrôleur xHCI;

<!-- en PDF p.5; unit 10 -->

4. Le taux de transfert de couches physiques USB 3.1 Gen1 est 5Gbps, et le taux de transfert de couches physiques USB 2.0 est 480Mbps;

<!-- en PDF p.5; unit 11 -->

5. Le Combo PHY USB 3.1/DP prend en charge 4 voies x, qui peuvent simultanément prendre en charge les voies USB 3.1 + DP 2 x;

<!-- en PDF p.5; unit 12 -->

6. L'USB 3.1/SATA/PCIe Combo PHY ne peut supporter qu'un seul mode de travail à la fois, ce qui signifie que l'interface USB3.1 est mutuellement exclusive avec l'interface SATA/PCIe; Tableau 3 RK3588 Contrôleur USB et relation de connexion PHY

<!-- en PDF p.6; unit 13 -->

| Nom de l'interface USB (Schematic) | Contrôleur USB | PHY USB |
| --- | --- | --- |
| TYPEC0 | OTG0 (DWC3&xHCI) | USB3.1/DP ComboPHY0 + USB2.0 PHY0 |
| TYPEC1 | OTG1 (DWC3&xHCI) | USB3.1/DP ComboPHY1 + USB2.0 PHY1 |
| USB20_HOST0 | USB2.0 HOST0 (EHCI & OHMI) | USB2.0 PHY2 |
| USB20_HOST1 | USB2.0 HOST1 (EHCI & OHMI) | USB2.0 PHY3 |
| USB30_2 | USB3.1 HOST2 (xHCI) | USB3.1/SATA/PCIe ComboPHY2 |

<!-- en PDF p.6; unit 14 -->

Le tableau 4 ci-dessous montre la correspondance entre le contrôleur USB RK3588 et la broche de transfert de données USB côté puce. Tableau 4 Contrôleur USB RK3588 et correspondance par broche USB

<!-- en PDF p.6; unit 15 -->

| Contrôleur/pin USB | Pin de données USB RK3588 |
| --- | --- |
| USB 2.0 HOST0 | USB20_HOST0_DP/USB20_HOST0_DM |
| USB 2.0 HOST1 | USB20_HOST1_DP/USB20_HOST1_DM |
| USB 3.1 OTG0 | TYPEC0_USB20_OTG_DP/TYPEC0_USB20_OTG_DM, TYPEC0_SSRX1P/TYPEC0_SSRX1N, TYPEC0_SSTX1P/TYPEC0_SSTX1N, TYPEC0_SSRX2P/TYPEC0_SSRX2N, TYPEC0_SSTX2P/TYPEC0_SSTX2N |
| USB 3.1 OTG1 | TYPEC1_USB20_OTG_DP/TYPEC1_USB20_OTG_DM, TYPEC1_SSRX1P/TYPEC1_SSRX1N, TYPEC1_SSTX1P/TYPEC1_SSTX1N TYPEC1_SSRX2P/TYPEC1_SSRX2N, TYPEC1_SSTX2P/TYPEC1_SSTX2N |
| USB 3.1 HOST2 | USB30_2_SSTXP/USB30_2_SSTXN USB30_2_SSRXP/USB30_2_SSRXN |

<!-- en PDF p.6; unit 16 -->

La relation de connexion interne des contrôleurs et PHYs USB RK3588, ainsi que les interfaces physiques USB communes correspondantes, est illustrée à la figure 1 ci-dessous.

<!-- en PDF p.7; unit 17 -->

![Figure technique source anglaise · PDF p.7](/docs/rockchip-rk3588-usb/assets/en-p007-figure-01.webp)

<!-- en PDF p.7; unit 18 -->

Figure 1 Contrôleur USB RK3588 et diagramme de connexion PHY De la figure 1, on peut le voir :

<!-- en PDF p.7; unit 19 -->

1. RK3588 peut prendre en charge jusqu'à 2 interfaces de type C entièrement fonctionnelles, 2 interfaces USB 2.0 de type A et 1 interface USB 3.1 de type A (non compatible avec USB 2.0);

<!-- en PDF p.7; unit 20 -->

2. Le contrôleur USB 3.1 OTG et le contrôleur DP partagent la USB3.1/DP Combo PHY, qui peut former une interface de type C entièrement fonctionnelle ou être utilisée séparément (par exemple, interface USB 3.1 de type A commune + interface DP [2 x voies]);

<!-- en PDF p.7; unit 21 -->

3. Le contrôleur USB 3.1 HOST_2 prend uniquement en charge la fonctionnalité USB 3.1 et ne peut pas supporter USB 2.0 (parce qu'il n'a pas de PHY USB 2.0). USB 3.1 HOST2 peut être combiné avec USB 2.0 HOST_0 ou USB <!-- en PDF p.7; unité 22 --> 2.0 HOST_1 pour former une interface USB 3.1 complète de type A;

<!-- en PDF p.7; unit 23 -->

4. Le USB 3.1/DP Combo PHY ne peut supporter que USB 3.1 Gen1 et n'est pas compatible avec USB <!-- en PDF p.7; unité 24 --> 2.0. Par conséquent, dans la conception interne de la puce, il est en fait combiné avec le PHY USB 2.0 pour soutenir la fonctionnalité complète du protocole USB 3.1. Parmi eux, USB 3.1/DP Combo PHY0 est fixé en combinaison avec USB2 PHY0, et USB 3.1/DP Combo PHY1 est fixé en combinaison avec USB2 PHY1;

<!-- en PDF p.7; unit 25 -->

5. Le USB 3.1/SATA/PCIe Combo PHY ne peut supporter que USB 3.1 Gen1 et n'est pas compatible avec USB 2.0. De plus, dans la conception interne de la puce, elle n'est pas combinée avec le USB2 PHY. Par conséquent, USB3 HOST_2 doit être combiné avec l'interface USB2 HOST_0/1 (choisir une) pour supporter la fonctionnalité complète du protocole USB 3.1;

<!-- en PDF p.7; unit 26 -->

6. La différence entre les modules USB de RK3588 et RK3588S est que RK3588S a un type-C1 de moins (c.-à-d. 1 contrôleur OTG USB 3.1 + 1 contrôleur DP + 1 USB3.1/DP Combo PHY + 1 USB 2.0 PHY) par rapport à RK3588;

<!-- en PDF p.8; unit 27 -->

Il convient de noter que les types d'interfaces prises en charge par RK3588 USB ne sont pas limités aux types d'interfaces USB Type-C/A décrits à la figure 1, mais peuvent prendre en charge toutes les interfaces USB communes, y compris les interfaces USB Type-C <!-- en PDF p.8; unité 28 --> 2.0/3.1, Type-A USB 2.0/3.1, Micro USB 2.0/3.1, etc. Pour des informations spécifiques, veuillez vous référer aux types d'interfaces prises en charge par USB RK3588. Pour s'adapter aux différents types de circuits USB et d'interfaces, le pilote USB du noyau Linux-5.10 a été compatible avec les logiciels. Les développeurs n'ont besoin que de configurer correctement le DTS USB Linux en fonction du circuit matériel USB du produit pour activer la fonctionnalité d'interface USB correspondante. Pour les méthodes de configuration USB DTS détaillées, veuillez vous référer à la configuration RK3588 USB DTS Configuration.

<!-- en PDF p.8; unit 29 -->

## 2. Types d'interfaces prises en charge par USB RK3588 {#2-rk3588-usb-supported-interface-types}

<!-- en PDF p.8; unit 30 -->

L'USB RK3588 peut prendre en charge les types d'interface USB communs comme le montre la figure 2 ci-dessous. Lors de la conception d'un produit, le circuit matériel USB peut être conçu avec souplesse en fonction des exigences réelles du scénario d'application, et aussi longtemps que le DTS USB Linux est adapté.

<!-- en PDF p.8; unit 31 -->

![Figure technique source anglaise · PDF p.8](/docs/rockchip-rk3588-usb/assets/en-p008-figure-01.webp)

<!-- en PDF p.8; unit 32 -->

Figure 2 Types d'interfaces USB

<!-- en PDF p.8; unit 33 -->

### 2.1 Types d'interfaces de type C {#21-type-c-interface-types}

<!-- en PDF p.8; unit 34 -->

#### 2.1.1 Interface de fonctionnement complet USB 3.1/DP de type C {#211-type-c-usb-31dp-full-function-interface}

<!-- en PDF p.8; unit 35 -->

RK3588 Type-C0/1 peut prendre en charge toutes les fonctionnalités des interfaces Type-C[1], comme le montre la figure 3 ci-dessous, pour la conception de circuits matériels spécifiques, veuillez vous référer au circuit matériel Full-Function de type C USB 3.1/DP. Les principales fonctionnalités prises en charge sont les suivantes: Support pour PD Type-C (exige une puce externe de contrôleur Type-C) Support pour USB 3.1 Gen1 5Gbps transfert de données Support pour DP Mode alternatif

<!-- en PDF p.9; unit 36 -->

![Figure technique source anglaise · PDF p.9](/docs/rockchip-rk3588-usb/assets/en-p009-figure-01.webp)

<!-- en PDF p.9; unit 37 -->

Figure 3 Interface USB 3.1/DP de type C

<!-- en PDF p.9; unit 38 -->

![Figure technique source anglaise · PDF p.9](/docs/rockchip-rk3588-usb/assets/en-p009-figure-02.webp)

<!-- en PDF p.9; unit 39 -->

Figure 4 Définition de l'interface type-C par broche Tableau 5 Description de l'interface type-C

<!-- en PDF p.10; unit 40 -->

| Épingle | Nom | Descriptif | Épingle | Nom | Descriptif |
| --- | --- | --- | --- | --- | --- |
| A1 | GND | Sol | B12 | GND | Sol |
| A2 | SSTXp1 | Signal différentiel SuperSpeed TX1+ | B11 | SSRXp1 | Signal différentiel SuperSpeed RX1+ |
| A3 | SSTXn1 | Signal différentiel SuperSpeed TX1- | B10 | SSRXn1 | Signal différentiel SuperSpeed RX1- |
| A4 | VBUS | Puissance du bus USB | B9 | VBUS | Puissance du bus USB |
| A5 | CC1 | Chaîne de configuration | B8 | SBU2 | Utilisation du bandeau latéral (SBU) |
| A6 | Dp1 | Signal différentiel USB 2.0 D1+ | B7 | Dn2 | Signal différentiel USB 2.0 D2- |
| A7 | Dn1 | Signal différentiel USB 2.0 D1- | B6 | Dp2 | Signal différentiel USB 2.0 D2+ |
| A8 | SBU1 | Utilisation du bandeau latéral (SBU) | B5 | CC2 | Chaîne de configuration |
| A9 | VBUS | Puissance du bus USB | B4 | VBUS | Puissance du bus USB |
| A10 | SSRXn2 | Signal différentiel SuperSpeed RX2- | B3 | SSTXn2 | Signal différentiel SuperSpeed TX2- |
| A11 | SSRXp2 | Signal différentiel SuperSpeed RX2+ | B2 | SSTXp2 | Signal différentiel SuperSpeed TX2+ |
| A12 | GND | Sol | B1 | GND | Sol |

<!-- en PDF p.10; unit 41 -->

Tableau 6 Relation de connexion entre RK3588 Type-C0 et Interface Type-C

<!-- en PDF p.11; unit 42 -->

| Pin de type RK3588-C0 | Pin d'interface type-C | Description de la relation |
| --- | --- | --- |
| TYPEC0_SSRX1P/DP0_TX0P TYPEC0_SSRX1N/DP0_TX0N | B10/B11 | Connecté à RK3588 USBDP PHY lane0, peut être utilisé pour USB 3.1 Rx ou DP Tx |
| TYPEC0_SSTX1P/DP0_TX1P TYPEC0_SSTX1N/DP0_TX1N | A2/A3 | Connecté à RK3588 USBDP PHY lane1, peut être utilisé pour USB 3.1 Tx ou DP Tx |
| TYPEC0_SSRX2P/DP0_TX2P TYPEC0_SSRX2N/DP0_TX2N | A10/A11 | Connecté à RK3588 USBDP PHY lane2, peut être utilisé pour USB 3.1 Rx ou DP Tx |
| TYPEC0_SSTX2P/DP0_TX3P TYPEC0_SSTX2N/DP0_TX3N | B2/B3 | Connecté à RK3588 USBDP PHY lane3, peut être utilisé pour USB 3.1 Tx ou DP Tx |
| TYPEC0_OTG_DP/DM | A6/A7, B6/B7 | Connecté à RK3588 TYPEC0_OTG_DP/DM, où A6 et B6 sont parallèles, A7 et B7 sont parallèles. |
| TYPEC0_SBU1/TYPEC0_SBU2 | A8/B8 | Connecté à RK3588 USBDP PHY AUX, utilisé uniquement pour le mode alternatif DP |
| TYPEC0_SBU1_DC/TYPEC0_SBU2_DC | A8/B8 | Connecté à RK3588 GPIO, utilisé pour le contrôle logiciel de la traction pendant la transmission DP AUX. Aucune exigence pour la méthode de traction par défaut de GPIO |
| TYPEC0_CC1/TYPEC0_CC2 | A5/B5 | Connecté à la puce externe de contrôleur Type-C (HUSB311/FUSB302), non connectée à la R3588 SoC |

<!-- en PDF p.11; unit 43 -->

#### 2.1.2 Interface USB 3.1/DP de type C à type A {#212-type-c-to-type-a-usb-31dp-interface}

<!-- en PDF p.11; unit 44 -->

Le RK3588 Type-C0/1 peut être divisé en interfaces USB 3.1 de type A et en interfaces DP distinctes pour utilisation. Pour la conception de circuits matériels spécifiques, veuillez consulter Type-C à Type-A USB 3.1/DP Hardware Circuit. Prendre comme exemple la conception de l'interface USB 3.1/DP de type C à type A de RK3588 EVB2 : Type-C0 : Type-A USB 3.1 (en utilisant la voie du DB PHY00/1) + DP 1.4 (en utilisant la voie du DB PHY02/3); Type-C1 : Type-A USB 3.1 (en utilisant la voie du DB PHY10/1) + DP à VGA (en utilisant la voie du DB PHY12/3); Note: En théorie, le matériel peut attribuer Type-A USB 3.1 à utiliser lane2/3, et DP à utiliser lane0/1, tandis que le logiciel doit seulement modifier l'attribut rockchip,dp-lane-mux du noeud Linux usbdp_phy pour l'adaptation.

<!-- en PDF p.12; unit 45 -->

#### 2.1.3 Interface USB 2.0/DP de type C à type A {#213-type-c-to-type-a-usb-20dp-interface}

<!-- en PDF p.12; unit 46 -->

Le type-C0/1 RK3588 peut être divisé en interfaces USB 2.0 de type A et DP (4 x Lane) distinctes pour utilisation. Pour la conception de circuits matériels spécifiques, veuillez consulter Type-C pour le type-A USB 2.0/DP Hardware Circuit. Prise en compte de la conception de l'interface USB 2.0/DP de type C1 à type A de la carte NVR DEMO RK3588 comme exemple : Type C1 : Type A USB 2.0 (USBDP PHY non utilisé) + DP 4 x lane to HDMI2.0 (en utilisant la voie USBDP PHY10/1/2/3)

<!-- en PDF p.12; unit 47 -->

#### 2.1.4 Interface USB 2.0 de type C uniquement {#214-type-c-usb-20-only-interface}

<!-- en PDF p.12; unit 48 -->

RK3588 Type-C0/1 peut être simplifié vers une interface USB 2.0 de type C uniquement. Comme le montre la figure 5 ci-dessous : Prend en charge la PD de type C (exige une puce externe de contrôleur de type C) prend en charge le transfert de données USB 2.0 480Mbps Ne supporte pas le mode DP Alternative Cette approche de conception vise principalement à simplifier la conception du circuit matériel, mais elle réduira le taux de transfert USB maximum. De plus, pour pouvoir adapter cette interface, il faut apporter des modifications importantes au DTS USB Linux. Veuillez vous référer à la configuration USB 2.0 de type C uniquement DTS.

<!-- en PDF p.12; unit 49 -->

![Figure technique source anglaise · PDF p.12](/docs/rockchip-rk3588-usb/assets/en-p012-figure-01.webp)

<!-- en PDF p.12; unit 50 -->

Figure 5 Interface USB 2.0 uniquement

<!-- en PDF p.13; unit 51 -->

### 2.2 Type d'interface A {#22-type-a-interface-type}

<!-- en PDF p.13; unit 52 -->

#### 2.2.1 Interface USB de type A 3.1 {#221-type-a-usb-31-interface}

<!-- en PDF p.13; unit 53 -->

Le RK3588 peut supporter jusqu'à 3 interfaces USB 3.1 de type A, y compris: Type-C0 à Type-A USB 3.1 Type-C1 à Type-A USB 3.1 USB3_HOST2 + USB 2.0 HOST0/1 Pour une conception détaillée du circuit matériel, veuillez vous référer au Circuit matériel USB 3.1 de type A.

<!-- en PDF p.13; unit 54 -->

![Figure technique source anglaise · PDF p.13](/docs/rockchip-rk3588-usb/assets/en-p013-figure-01.webp)

<!-- en PDF p.13; unit 55 -->

Figure 6 Interface USB de type A 3.1

<!-- en PDF p.13; unit 56 -->

#### 2.2.2 Interface USB 2.0 de type A {#222-type-a-usb-20-interface}

<!-- en PDF p.13; unit 57 -->

Le RK3588 peut prendre en charge jusqu'à 4 interfaces USB 2.0 de type A, y compris: Type-C0 à Type-A USB 2.0 Type-C1 à Type-A USB 2.0 USB 2.0 HOST0 USB 2.0 HOST1 Pour une conception détaillée du circuit matériel, veuillez vous référer au Circuit matériel USB 2.0 de type A.

<!-- en PDF p.14; unit 58 -->

![Figure technique source anglaise · PDF p.14](/docs/rockchip-rk3588-usb/assets/en-p014-figure-01.webp)

<!-- en PDF p.14; unit 59 -->

Figure 7 Interface USB 2.0 de type A

<!-- en PDF p.14; unit 60 -->

### 2.3 Types d'interfaces micro {#23-micro-interface-types}

<!-- en PDF p.14; unit 61 -->

#### 2.3.1 Interface Micro USB 3.1 {#231-micro-usb-31-interface}

<!-- en PDF p.14; unit 62 -->

Le type-C0/1 RK3588 peut supporter la conception des interfaces Micro USB 3.1. Cependant, compte tenu de la zone PCB plus grande occupée par l'interface Micro USB 3.1, il est moins couramment utilisé dans les produits actuels. La différence entre les broches Micro USB 3.1 et Type-A USB 3.1 est principalement l'ajout de la broche OTG ID, qui est utilisée pour la détection matérielle automatique des niveaux de tension ID et la commutation entre les modes OTG Device/HOST. La broche OTG ID doit être connectée à la broche RK3588 USB20_OTG_ID. En interne, la puce a une traction par défaut d'ID à un niveau de haute tension de 1.8V, donc il n'est pas nécessaire de tirer le circuit externe.

<!-- en PDF p.14; unit 63 -->

![Figure technique source anglaise · PDF p.14](/docs/rockchip-rk3588-usb/assets/en-p014-figure-02.webp)

<!-- en PDF p.14; unit 64 -->

Figure 8 Interface micro USB 3.1

<!-- en PDF p.14; unit 65 -->

#### 2.3.2 Interface Micro USB 2.0 {#232-micro-usb-20-interface}

<!-- en PDF p.14; unit 66 -->

RK3588 Type-C0 peut supporter la conception d'interface de Micro USB 2.0. Le but principal de cette approche de conception est de simplifier la conception du circuit matériel, mais elle réduira le taux de transfert USB maximum.

<!-- en PDF p.15; unit 67 -->

La différence de broche entre Micro USB 2.0 et Type-A USB 2.0 implique principalement l'ajout de la broche ID OTG, qui est utilisée pour la détection matérielle automatique des niveaux de tension ID et la commutation entre les modes OTG Device/HOST. La broche OTG ID doit être connectée à la broche RK3588 USB20_OTG_ID. L'ID est tiré à l'intérieur jusqu'à un niveau de haute tension de 1.8V dans la puce, donc aucune traction externe n'est nécessaire dans le circuit.

<!-- en PDF p.15; unit 68 -->

![Figure technique source anglaise · PDF p.15](/docs/rockchip-rk3588-usb/assets/en-p015-figure-01.webp)

<!-- en PDF p.15; unit 69 -->

Figure 9 Interface Micro USB 2.0

<!-- en PDF p.15; unit 70 -->

## 3. Carte de configuration USB RK3588 {#3-rk3588-usb-config-map}

<!-- en PDF p.15; unit 71 -->

Le RK3588 dispose de 5 contrôleurs USB indépendants et de 7 PHY USB indépendants, qui peuvent supporter les méthodes de configuration énumérées à la figure 10 ci-dessous. Type-C0/1 peut supporter 4 configurations: Config0: Type-C0 avec fonction DP Config1: USB 2.0 OTG + DP 4 x Lane (Swap off) Config2: USB 2.0 OTG + DP 4 x Lane (Swap on) Config3: USB 3.1 OTG + DP 2 x Lane (Swap on) Config4: USB 3.1 OTG + DP 2 x Lane (Swap off) USB 2.0 Configurations prises en charge par HOST0/1 et USB3_HOST2: Config0: USB 2.0 HOST0 + USB 2.0 HOST1 (USB3_HOST2 non utilisé) Config1: USB 2.0 HOST0 + USB 2.0 HOST1 Combo avec USB3_HOST2 Config2: USB 2.0 HOST0 Combo avec USB3_HOST2 + USB 2.0 HOST1

<!-- en PDF p.16; unit 72 -->

![Figure technique source anglaise · PDF p.16](/docs/rockchip-rk3588-usb/assets/en-p016-figure-01.webp)

<!-- en PDF p.16; unit 73 -->

Figure 10 Carte de configuration USB RK3588 Pour une table de configuration USB plus détaillée, veuillez vous référer à la table de configuration du contrôleur USB dans le schéma de référence SDK EVB. Il est à noter que le contrôleur DP et les 4 voies de PHY d'USBDP supportent la cartographie arbitraire, comme le montre la figure 11, en modifiant le DTS de PHY d'USBDP pour l'adaptation. Si les développeurs ne savent pas comment adapter le logiciel, il est recommandé de se référer aux configurations classiques énumérées à la figure 10 pour la conception du circuit matériel.

<!-- en PDF p.16; unit 74 -->

![Figure technique source anglaise · PDF p.16](/docs/rockchip-rk3588-usb/assets/en-p016-figure-02.webp)

<!-- en PDF p.16; unit 75 -->

Figure 11 Carte des voies de la voie de la RK3588 DP

<!-- en PDF p.16; unit 76 -->

## 4. Conception du circuit de matériel USB RK3588 {#4-rk3588-usb-hardware-circuit-design}

<!-- en PDF p.16; unit 77 -->

Cette section décrit principalement les différentes solutions de conception de circuits matériels que RK3588 USB peut prendre en charge dans des applications pratiques. Comme le montre la figure 12 ci-dessous, les interfaces prises en charge par RK3588 sont les suivantes : USB20 HOST0 <!-- en PDF p.17; Unité 78 --> USB20 HOST1 USB30/DP1.4 MULTI0 USB30/DP1.4 MULTI1 USB30/PCIE2.0/SATA30 MULTI2 RK3588S manque de l'interface USB30/DP1.4 MULTI1.

<!-- en PDF p.17; unit 79 -->

![Figure technique source anglaise · PDF p.17](/docs/rockchip-rk3588-usb/assets/en-p017-figure-01.webp)

<!-- en PDF p.17; unit 80 -->

Figure 12 Schéma de bloc d'interface USB RK3588

<!-- en PDF p.17; unit 81 -->

### 4.1 Alimentation et consommation d'énergie du contrôleur USB {#41-usb-controller-power-supply-and-power-consumption}

<!-- en PDF p.17; unit 82 -->

Gestion

<!-- en PDF p.17; unit 83 -->

L'alimentation du contrôleur USB RK3588 est VDD_LOGIC. De plus, la puce a un domaine de puissance conçu en interne spécifiquement pour les contrôleurs USB, avec le domaine de puissance correspondant pour chaque contrôleur USB comme indiqué dans le tableau 7 ci-dessous. Tableau 7: Correspondance entre les contrôleurs USB et PD

<!-- en PDF p.18; unit 84 -->

| Contrôleur USB | Domaine de puissance |
| --- | --- |
| USB 2.0 HOST0/1 | PD_USB |
| USB 3.1 OTG0/1 | PD_USB |
| USB 3.1 HOST2 | PD_PHP |

<!-- en PDF p.18; unit 85 -->

Dans des scénarios d'application pratiques, le pilote de contrôleur USB Linux va changer dynamiquement la PD du contrôleur USB en fonction de l'état de fonctionnement de l'interface USB, en utilisant le mécanisme d'exécution Linux PM pour réduire la consommation d'énergie du contrôleur USB. Lorsque le système entre dans le standby de deuxième niveau, afin d'atteindre la consommation d'énergie optimale, le logiciel va arrêter de force tous les PD du contrôleur USB. Par conséquent, dans les scénarios d'application de produit réels, s'il est nécessaire de maintenir l'état de fonctionnement des registres du contrôleur USB pendant la veille de deuxième niveau, la fonction device_init_wakeup doit être appelée dans le pilote du contrôleur USB pour empêcher que la PD du contrôleur USB ne soit désactivée pendant la veille de deuxième niveau. La stratégie de contrôle de la consommation d'énergie du contrôleur USB est la suivante:

<!-- en PDF p.18; unit 86 -->

1. Pour les contrôleurs USB qui ne sont pas utilisés, le nœud DTS correspondant du contrôleur doit être configuré comme désactivé;

<!-- en PDF p.18; unit 87 -->

2. Pour les contrôleurs USB activés par le noyau, le pilote USB du noyau prend déjà en charge la fonction de suspension automatique du contrôleur USB (lorsque l'interface USB HOST n'est pas connectée à des périphériques externes, le contrôleur entre automatiquement dans un état de suspension de faible puissance), de sorte que les développeurs n'ont pas besoin de déboguer la gestion dynamique de la puissance du contrôleur USB. La méthode pour désactiver USB 2.0 HOST0/1 dans le noyau est la suivante:

<!-- en PDF p.18; unit 88 -->

```text
# Disable USB 2.0 HOST0
&usb_host0_ehci {
        status = "disabled";
};

&usb_host0_ohci {
        status = "disabled";
};

# Disable USB 2.0 HOST1
&usb_host1_ehci {
        status = "disabled";
};

&usb_host1_ohci {
        status = "disabled";
};
```

<!-- en PDF p.19; unit 89 -->

### 4.2 Gestion de l'alimentation électrique et de la consommation d'énergie en USB PHY {#42-usb-phy-power-supply-and-power-consumption-management}

<!-- en PDF p.19; unit 90 -->

#### 4.2.1 Gestion de l'alimentation électrique et de la consommation d'énergie USB 2.0 PHY {#421-usb-20-phy-power-supply-and-power-consumption-management}

<!-- en PDF p.19; unit 91 -->

Le RK3588 prend en charge quatre PHYs USB 2.0 indépendants. Le RK3588S possède une USB 2.0 PHY1 de moins que le RK3588. En interne, tous les PHY USB 2.0 appartiennent au PD_BUS (Alive), et tous les PHY USB 2.0 partagent les trois lignes d'alimentation comme le montre la figure 13 ci-dessous. Par conséquent, pendant le fonctionnement du système, il n'est pas possible de réduire la consommation d'énergie des PHY USB 2.0 en éteignant simplement l'alimentation matérielle et en fermant la PD.

<!-- en PDF p.19; unit 92 -->

![Figure technique source anglaise · PDF p.19](/docs/rockchip-rk3588-usb/assets/en-p019-figure-01.webp)

<!-- en PDF p.19; unit 93 -->

Figure 13 Alimentation en électricité USB 2.0 PHY Il convient de noter que dans les circuits réels, si la tension d'alimentation de la alimentation en électricité USB 2.0 PHY dépasse la valeur maximale spécifiée ou est inférieure à la valeur minimale spécifiée, elle peut causer des anomalies de connexion USB. Tableau 8 Exigences en matière d'alimentation en tension de PHY USB 2.0

<!-- en PDF p.19; unit 94 -->

| Alimentation électrique | Minimum | Normal | Maximum | Unité |
| --- | --- | --- | --- | --- |
| USB20_DVDD_0V75 | 0.6975 | 0.75 | 0.825 | V |
| USB20_AVDD_1V8 | 1.674 | 1.8 | 1.98 | V |
| USB20_AVDD_3V3 | 3.069 | 3.3 | 3.63 | V |

<!-- en PDF p.19; unit 95 -->

La stratégie de contrôle de la consommation d'énergie de PHY USB 2.0 est la suivante :

<!-- en PDF p.19; unit 96 -->

1. Pour soutenir la fonction de Maskrom USB firmware de téléchargement, il est nécessaire de s'assurer que l'alimentation de l'USB 2.0 PHY est normale;

<!-- en PDF p.19; unit 97 -->

2. Une fois le système allumé, tous les PHY USB 2.0 sont en mode normal par défaut. Le logiciel configure USB 2.0 PHY1/PHY2/PHY3 dans le mode de consommation d'énergie IDDQ le plus bas pendant la phase U-Boot SPL (SDK est déjà pris en charge). Après avoir entré dans le système, le pilote USB du noyau va régler le PHY USB 2.0 correspondant pour sortir du mode IDDQ selon les exigences de l'application;

<!-- en PDF p.19; unit 98 -->

3. Pour les PHY USB 2.0 inutilisés, les nœuds PHY USB 2.0 correspondants doivent être configurés comme désactivés (voir tableau 9);

<!-- en PDF p.19; unit 99 -->

4. Pour les PHY USB 2.0 activés par le noyau, le pilote USB 2.0 PHY du noyau effectuera automatiquement le contrôle de la consommation dynamique sur le PHY. Lorsqu'un périphérique est détecté, il règle automatiquement le mode <!-- en PDF p.20; unit 100 --> USB 2.0 PHY à Normal. Lorsqu'aucun périphérique n'est détecté, il met automatiquement le PHY USB 2.0 en mode Suspend; Les données de consommation d'énergie du PHY USB 2.0 dans différents modes de travail sont présentées dans le tableau 9 ci-dessous. Tableau 9 Données sur la consommation d'énergie de PHY USB 2.0 (Statistiques pour un seul PHY USB 2.0)

<!-- en PDF p.20; unit 101 -->

| Alimentation électrique | Données de lecture/écriture | Suspendre dynamique | PHY Handicapés | Détention de deuxième niveau | Unité |
| --- | --- | --- | --- | --- | --- |
| USB20_DVDD_0V75 | 7.1 | 2.6 | 0.05 | 0 | mA |
| USB20_AVDD_1V8 | 17.8 | 3.1 | 0.05 | 0 | mA |
| USB20_AVDD_3V3 | 3.3 | 0.05 | 0.05 | 0 | mA |

<!-- en PDF p.20; unit 102 -->

Note : Le scénario de test pour la consommation de données en lecture/écriture : Copier des données avec un disque U2, PHY est en mode normal ; Le scénario de test pour la consommation de suspension dynamique : USB 2.0 PHY DTS est activé, mais aucun périphérique USB n'est connecté, PHY est en mode Suspend ; Le scénario de test pour la consommation de puissance PHY désactivée : USB 2.0 PHY DTS est désactivé, PHY est en mode IDDQ ; Le scénario de test pour la consommation d'énergie de secours de deuxième niveau : Les trois lignes d'alimentation de l'USB <!-- en PDF p.20; unité 103 --> 2.0 PHY sont désactivées; Tableau 10 Relations entre l'USB 2.0 PHY et le contrôleur USB

<!-- en PDF p.20; unit 104 -->

| PHY USB 2.0 | Contrôleur USB |
| --- | --- |
| USB 2.0 PHY0 | USB 3.1 OTG0 |
| USB 2.0 PHY1 | USB 3.1 OTG1 |
| USB 2.0 PHY2 | USB 2.0 HOST0 |
| USB 2.0 PHY3 | USB 2.0 HOST1 |

<!-- en PDF p.20; unit 105 -->

La méthode pour désactiver USB 2.0 PHY2/3 dans le noyau est la suivante:

<!-- en PDF p.20; unit 106 -->

```text
&u2phy2 {
        status = "disabled";
};

&u2phy3 {
        status = "disabled";
};

&u2phy2_host {
        status = "disabled";
};

&u2phy3_host {
        status = "disabled";
};
```

<!-- en PDF p.21; unit 108 -->

#### 4.2.2 USB 3.1 Gestion de l'alimentation électrique et de la consommation d'énergie PHY {#422-usb-31-phy-power-supply-and-power-consumption-management}

<!-- en PDF p.21; unit 109 -->

RK3588 prend en charge deux types de PHYs USB 3.1 Combo:

<!-- en PDF p.21; unit 110 -->

1. USB 3.1/DP Combo PHY

<!-- en PDF p.21; unit 111 -->

2. USB 3.1/SATA/PCIe Combo PHY Tableau 11 Relation de connexion entre USB 3.1 Combo PHY et contrôleur USB

<!-- en PDF p.21; unit 112 -->

| USB 3.1 Combo PHY | Contrôleur USB |
| --- | --- |
| USB 3.1/DP Combo PHY0 | USB 3.1 OTG0 |
| USB 3.1/DP Combo PHY1 | USB 3.1 OTG1 |
| USB 3.1/SATA/PCIe Combo PHY2 | USB 3.1 HOST2 |

<!-- en PDF p.21; unit 113 -->

Les méthodes de régulation de l'alimentation et de la consommation d'énergie pour ces deux types de PHY USB 3.1 Combo sont différentes et sont décrites séparément ci-dessous.

<!-- en PDF p.21; unit 114 -->

##### 4.2.2.1 USB 3.1/DP Combo PHY {#4221-usb-31dp-combo-phy}

<!-- en PDF p.21; unit 115 -->

Le RK3588 prend en charge deux PHYs USB 3.1/DP Combo indépendants. Le RK3588S possède un USB 3.1/DP Combo PHY1 de moins que le RK3588. En interne, les PHY Combo USB 3.1/DP appartiennent tous deux au PD_BUS (Alive), et en externe, chaque PHY possède sa propre broche d'alimentation indépendante, comme le montre la figure 14.

<!-- en PDF p.22; unit 116 -->

![Figure technique source anglaise · PDF p.22](/docs/rockchip-rk3588-usb/assets/en-p022-figure-01.webp)

<!-- en PDF p.22; unit 117 -->

Figure 14 RK3588 USB 3.1/DP Combo PHY Tableau d'alimentation 12 USB 3.1/DP Combo PHY Exigences relatives à la tension d'alimentation

<!-- en PDF p.22; unit 118 -->

| Alimentation électrique | Minimum | Nominal | Maximum | Unité |
| --- | --- | --- | --- | --- |
| VDD_0V85/VDDA_0V85 | 0.8075 | 0.85 | 0.8925 | V |
| VDDH_1V8 | 1.71 | 1.8 | 1.89 | V |

<!-- en PDF p.22; unit 119 -->

La stratégie de contrôle de la consommation d'énergie USB 3.1/DP Combo PHY est la suivante:

<!-- en PDF p.22; unit 120 -->

1. Pour supporter la fonction de téléchargement du micrologiciel USB Maskrom, il est nécessaire de s'assurer que l'alimentation en courant de type-C0 USBDP PHY0 est normale;

<!-- en PDF p.22; unit 121 -->

2. Lorsque l'interface Type-C1 n'est pas utilisée, l'USBDP Type-C1 correspondant PHY1 peut être désactivé;

<!-- en PDF p.22; unit 122 -->

3. Une fois le système alimenté, la consommation d'énergie de PHY USBDP à l'état non initialisé est la plus faible;

<!-- en PDF p.22; unit 123 -->

4. Pour les PHY USBDP inutilisés, le nœud correspondant de PHY DTS USBDP doit être configuré comme désactivé, ce qui signifie que le PHY doit être maintenu à l'état non initialisé avec la consommation d'énergie la plus faible;

<!-- en PDF p.22; unit 124 -->

5. Pour les PHY USBDP activés par le noyau, le pilote USBDP PHY du noyau effectuera automatiquement le contrôle dynamique de la consommation d'énergie sur le PHY. Lorsqu'un périphérique est détecté, il place automatiquement le PHY USBDP à l'état P0. Lorsqu'aucun périphérique n'est détecté, il met automatiquement le PHY USBDP à l'état P3 (pour les interfaces de type A) ou réinitialise l'état (pour les interfaces de type C); Tableau 13 Données de consommation d'énergie USB 3.1/DP Combo PHY

<!-- en PDF p.23; unit 125 -->

(Statistiques pour une seule consommation d'électricité USB 3.1/DP Combo PHY)

<!-- en PDF p.23; unit 126 -->

| Alimentation électrique | Données de lecture/écriture | Sommeil dynamique[1] | Sommeil dynamique[2] | PHY Handicapés | En attente | Unité |
| --- | --- | --- | --- | --- | --- | --- |
| VDD_0V85/VDDA_0V85 | 115.7 | 6.8 | 7.9 | 2 | 0 | mA |
| VDDH_1V8 | 29.4 | 0 | 2 | 0 | 0 | mA |

<!-- en PDF p.23; unit 127 -->

Note : Le scénario de test de consommation d'énergie pour les données de lecture/écriture : Copie des données d'un disque U3, PHY est en état P0 ; Le scénario de test de consommation d'énergie pour la puissance dynamique de sommeil[1] : Interface Type-C, pas de périphérique USB connecté, PHY est en état de réinitialisation ; Le scénario de test de consommation d'énergie pour la puissance dynamique de sommeil[2] : Interface Type-A, pas de périphérique USB connecté, PHY est en état P3 ; Le scénario de test de consommation d'énergie pour PHY désactivé : Le nœud DTS de PHY est configuré comme désactivé, PHY est à l'état non initialisé avec la consommation d'énergie la plus faible ; Le scénario de test de consommation d'énergie pour une surveillance en profondeur : Les deux alimentations de PHY sont désactivées ; Méthode pour désactiver USBDP PHY1 dans le noyau est la suivante :

<!-- en PDF p.23; unit 128 -->

```text
&usbdp_phy1 {
        status = "disabled";
};

&usbdp_phy1_dp {
        status = "disabled";
};

&usbdp_phy1_u3 {
        status = "disabled";
};
```

<!-- en PDF p.23; unit 129 -->

##### 4.2.2.2 Combo PHY USB 3.1/SATA/PCIe {#4222-usb-31satapcie-combo-phy}

<!-- en PDF p.23; unit 130 -->

RK3588 prend en charge 1 USB3.1/SATA/PCIe Combo PHY. À l'intérieur de la puce, ce PHY appartient à PD_BUS (Alive), et à l'extérieur, le PHY dispose d'une alimentation indépendante comme le montre la figure 15.

<!-- en PDF p.24; unit 131 -->

![Figure technique source anglaise · PDF p.24](/docs/rockchip-rk3588-usb/assets/en-p024-figure-01.webp)

<!-- en PDF p.24; unit 132 -->

Figure 15 RK3588 USB 3.1/SATA/PCIe Combo PHY Tableau d'alimentation 14 USB 3.1/SATA/PCIe Combo PHY Exigences relatives à la tension d'alimentation

<!-- en PDF p.24; unit 133 -->

| Alimentation électrique | Minimum | Normal | Maximum | Unité |
| --- | --- | --- | --- | --- |
| AVDD_0V85 | 0.8 | 0.85 | 0.935 | V |
| AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |

<!-- en PDF p.24; unit 134 -->

USB 3.1/SATA/PCIe Combo PHY La stratégie de contrôle de la consommation d'énergie est la suivante:

<!-- en PDF p.24; unit 135 -->

1. Lorsque la puce est activée, l'USB 3.1/SATA/PCIe Combo PHY par défaut est à l'état de travail. Le logiciel configure le PHY pour être en état de réinitialisation pendant la phase U-Boot SPL pour maintenir la consommation d'énergie la plus faible du PHY. Après avoir entré le noyau, le pilote du contrôleur USB libère la réinitialisation de PHY en appelant la fonction rockchip_combphy_init().

<!-- en PDF p.24; unit 136 -->

2. Contrôle dynamique de la consommation de courant du PHY : Lorsque le PHY Combo fonctionne en mode USB, l'état PIPE (P0/P1/P2/P3) du PHY est automatiquement contrôlé par le matériel du contrôleur USB, entrant et sortant dynamiquement P0/P1/P2/P3 se situe selon différents scénarios de travail. Par exemple, lorsqu'aucun périphérique USB n'est inséré, le PIPE est en état P3; lorsqu'un disque U3 est inséré, il passe à l'état P0; lorsqu'un U3 HUB est connecté, tant que le port aval du HUB n'est pas connecté à d'autres périphériques USB, l'état PIPE entre automatiquement dans la faible puissance de l'état P3. Lorsqu'un périphérique USB est inséré dans l'U3 HUB, l'état PIPE passe automatiquement à P0. (Note : P0 est l'état de fonctionnement normal, P3 est l'état de puissance le plus bas)

<!-- en PDF p.24; unit 137 -->

3. Lorsqu'il est clair que l'interface USB 3.1 HOST2 n'est pas utilisée, l'USB 3.1/SATA/PCIe Combo PHY correspondant peut être déalimentée;

<!-- en PDF p.24; unit 138 -->

4. Lorsque le PHY est alimenté, si ce PHY n'est pas utilisé, le nœud correspondant du PHY DTS doit être configuré comme désactivé, ce qui signifie que le PHY est réinitialisé avec la plus faible consommation d'énergie; Tableau 15 USB 3.1/SATA/PCIe Combo PHY Données de consommation d'énergie

<!-- en PDF p.24; unit 139 -->

| Alimentation électrique | Données de lecture/écriture | Sommeil dynamique | PHY Handicapés | Détention de deuxième niveau | Unité |
| --- | --- | --- | --- | --- | --- |
| AVDD_0V85 | 43.4 | 43.3 | 0.4 | 0 | mA |
| AVDD_1V8 | 4.3 | 4.1 | 0.2 | 0 | mA |

<!-- en PDF p.25; unit 140 -->

Note : Le scénario de test pour la consommation de données en lecture/écriture : Connexion d'un disque U3 pour copier des données, avec PHY dans l'état P0. Le scénario de test pour le sommeil dynamique: PHY DTS est activé, mais aucun périphérique USB n'est connecté, avec PHY dans l'état P3; Le scénario de test pour PHY désactivé: Le noeud DTS de PHY est configuré comme désactivé, avec PHY dans l'état de réinitialisation; Le scénario de test pour la consommation d'énergie de secours de deuxième niveau: Les deux alimentations de PHY sont désactivées; Méthode pour désactiver USB 3.1/SATA/PCIe Combo PHY dans le noyau est la suivante:

<!-- en PDF p.25; unit 141 -->

```text
&combphy2_psu {
        status = "disabled";
};
```

<!-- en PDF p.25; unit 142 -->

### 4.3 Conception du circuit de matériel USB {#43-usb-hardware-circuit-design}

<!-- en PDF p.25; unit 143 -->

#### 4.3.1 Conception du circuit TYPEC0_USB20_VBUSDET {#431-typec0_usb20_vbusdet-circuit-design}

<!-- en PDF p.25; unit 144 -->

TYPEC0_USB20_VBUSDET est utilisé pour les scénarios de périphériques USB, en détectant la connexion et la déconnexion des périphériques USB. Les considérations de conception pour TYPEC0_USB20_VBUSDET sont les suivantes : Lorsque le type-C0 est conçu pour supporter la fonctionnalité PD comme une interface Type-C, c'est-à-dire pour supporter une puce externe de contrôleur Type-C (comme : FUSB302 ou HUSB311), se référer à la conception du circuit de RK3588 EVB1 Type- C0 (TYPEC0_USB20_VBUSDET est tiré à VCC_3V3_S0), le pilote logiciel peut détecter la connexion et la déconnexion des périphériques USB par le biais du CC de la puce de contrôleur Type-C; Pour d'autres schémas de conception de circuits qui ne prennent pas en charge une puce de contrôleur Type-C externe (comme Type- C0 USB 2.0 seulement, Type-A USB 3.1, Micro USB 2.0/3.1), il est nécessaire que TYPEC0_USB20_VBUSDET continue de suivre la conception traditionnelle du circuit de division de tension, connecté à la broche VBUS de l'interface USB, et VBUSDET n'est pas conçu comme une alimentation constante (si il y a un besoin pour USB HOST, une commande indépendante GPIO ou PMIC VBUS est nécessaire, non partagée avec d'autres interfaces USB HOST); Il est nécessaire que la plage de haut niveau de la puce entrée TYPEC0_USB20_VBUSDET est [0.9V ~ 3.3V].

<!-- en PDF p.25; unit 145 -->

#### 4.3.2 Conception du circuit USB de Maskrom {#432-maskrom-usb-circuit-design}

<!-- en PDF p.25; unit 146 -->

Le RK3588 Maskrom utilise systématiquement la technologie USB 2.0 de type C0 pour le téléchargement de micrologiciels. La conception du circuit est présentée à la figure 16 ci-dessous. Pour assurer le fonctionnement normal de la fonction de téléchargement USB Maskrom, les exigences suivantes doivent être satisfaites : TYPEC0_USB20_VBUSDET doit supporter la traction externe et ne doit pas être laissé flottant; L'alimentation pour la PHY USBDP TypeC0 (TYPEC0_DP0_VDD_0V85/TYPEC0_DP0_VDDA_0V85/TYPEC0_DP0_VDDH_1V8) et la référence externe <!-- en PDF p.26; unité 147 --> résistance (TYPEC0_DP0_REXT) doivent être correctement connectées. Après avoir entré dans le système, le logiciel effectuera un traitement de faible puissance sur le PHY USBDP TypeC0.

<!-- en PDF p.26; unit 148 -->

![Figure technique source anglaise · PDF p.26](/docs/rockchip-rk3588-usb/assets/en-p026-figure-01.webp)

<!-- en PDF p.26; unit 149 -->

Figure 16 RK3588 Maskrom USB2 firmware Download Port Circuit

<!-- en PDF p.26; unit 150 -->

#### 4.3.3 Circuit de matériel plein fonctionnement USB 3.1/DP de type C {#433-type-c-usb-31dp-full-function-hardware-circuit}

<!-- en PDF p.26; unit 151 -->

Cette solution est applicable aux types-C0 et-C1 de RK3588. Prise en compte de la conception du circuit matériel de RK3588 EVB1 Type-C0 comme exemple.

<!-- en PDF p.26; unit 152 -->

1. Pour la relation de connexion détaillée entre chaque broche de type-C0 de RK3588 et l'interface Type-C, veuillez consulter le tableau 5 de l'interface Full-Function USB 3.1/DP;

<!-- en PDF p.26; unit 153 -->

2. Le circuit Type-C nécessite une puce externe de contrôleur Type-C pour atteindre la pleine fonctionnalité de Type-C (y compris: détection des deux côtés, haute tension et interaction de protocole PD à haut courant, etc.). RK3588 peut prendre en charge les puces de contrôleur Type-C les plus couramment utilisées, pour plus de détails, veuillez consulter la liste de support de puces de contrôleur Type-C;

<!-- en PDF p.26; unit 154 -->

3. Pour soutenir les fonctions de charge haute tension et réduire le risque de circuits matériels, TYPEC0_USB20_VBUSDET ne doit pas être connecté au VBUS de l'interface Type-C, une traction fixe à <!-- en PDF p.26; unité 155 --> 3.3V est suffisante (comme le montre la figure 17 TYPEC0_USB20_VBUSDET connecté à VCC_3V3_S0), mais il ne doit pas être laissé flottant;

<!-- en PDF p.26; unit 156 -->

4. TYPEC0_USB20_OTG_ID est utilisé uniquement pour les fonctions OTG des types d'interface Micro, il n'est pas nécessaire pour les circuits de type C, laissez-le flotter.

<!-- en PDF p.26; unit 157 -->

5. TYPEC0_SBU1/TYPEC0_SBU2 est uniquement utilisé pour la communication AUX en mode alternatif DP. Selon <!-- en PDF p.27; unité 158 --> les exigences du protocole AUX, SBU1/SBU2 doit être tiré jusqu'au niveau de tension correspondant en fonction de l'insertion de l'interface Type-C avant et arrière. Puisque la puce RK3588 n'implémente pas de traction automatique pour SBU1/SBU2 en interne, il est nécessaire d'ajouter deux commandes GPIO externes dans le circuit matériel (correspondant à TYPEC0_SBU1_DC/TYPEC0_SBU2_DC dans la figure 19). Il n'y a pas de conditions pour les méthodes de traction par défaut de GPIO, n'importe quel GPIO peut être choisi. Dans le logiciel, il est nécessaire de modifier les propriétés sbu1-dc-gpios et sbu2-dc-gpios du noeud usbdp_phy pour l'adaptation;

<!-- en PDF p.27; unit 159 -->

6. Pour la configuration logicielle du DTS USB Type-C, veuillez vous référer à la configuration DTS Full-Function Type-C USB 3.1/DP;

<!-- en PDF p.27; unit 160 -->

![Figure technique source anglaise · PDF p.27](/docs/rockchip-rk3588-usb/assets/en-p027-figure-01.webp)

<!-- en PDF p.27; unit 161 -->

Figure 17 Circuit de type C0 RK3588

<!-- en PDF p.27; unit 162 -->

![Figure technique source anglaise · PDF p.27](/docs/rockchip-rk3588-usb/assets/en-p027-figure-02.webp)

<!-- en PDF p.27; unit 163 -->

Figure 18 Circuit de contrôleur PD et circuit de commande VBUS de type RK3588

<!-- en PDF p.28; unit 164 -->

![Figure technique source anglaise · PDF p.28](/docs/rockchip-rk3588-usb/assets/en-p028-figure-01.webp)

<!-- en PDF p.28; unit 165 -->

Figure 19 Interface de type-C0 RK3588

<!-- en PDF p.28; unit 166 -->

#### 4.3.4 Circuit de matériel USB 3.1/DP de type C à type A {#434-type-c-to-type-a-usb-31dp-hardware-circuit}

<!-- en PDF p.28; unit 167 -->

Cette solution est applicable aux interfaces RK3588 Type-C0 et Type-C1, et peut être divisée en interfaces USB 3.1 de type A et DP (2 x Lane) indépendantes pour utilisation. Prendre comme exemple la conception du circuit matériel RK3588 EVB2 Type-C0 à Type-A USB 3.1/DP.

<!-- en PDF p.28; unit 168 -->

1. Type-A USB 3.1 utilise TYPEC0_SSRX1P/N et TYPEC0_SSTX1P/N (correspondant à la voie0/1 de la puce USBDP PHY interne), tandis que DP utilise DP0_TX2P/N et DP0_TX3P/N (correspondant à la voie2/3 interne de la puce USBDP PHY);

<!-- en PDF p.28; unit 169 -->

2. Si l'OTG USB a des scénarios pour les applications de périphériques/HOST, il est recommandé que TYPEC0_OTG_VBUSDET soit connecté au VBUS de l'interface USB Type-A par une résistance de 30K.

<!-- en PDF p.28; unit 170 -->

3. L'alimentation pour VBUS Type A (VCC5V0_USB30_HOST2) est contrôlée par GPIO, éteignant la sortie VBUS lorsque OTG est en mode Device. Lorsque OTG est en mode HOST, la sortie VBUS est activée. En outre, le courant de sortie de la puce de réglage de tension SY6280AAC est déterminé par la résistance connectée à la broche OCB, avec le courant maximal Ilim(A) = 6800/Rset(ohm), comme indiqué à la figure 21 ci-dessous, et la limite de courant de sortie VBUS est de 1A;

<!-- en PDF p.28; unit 171 -->

4. Pour la configuration DTS correspondante de Type-C à Type-A USB 3.1/DP, veuillez vous référer à Type-C à Type-A USB 3.1/DP DTS Configuration. Note: En théorie, le circuit matériel peut également être conçu pour utiliser lane2/3 pour USB de type A 3.1 et lane0/1 pour DP, mais le logiciel doit modifier l'attribut rockchip,dp-lane-mux du noeud usbdp_phy pour s'adapter à la conception matérielle.

<!-- en PDF p.29; unit 172 -->

![Figure technique source anglaise · PDF p.29](/docs/rockchip-rk3588-usb/assets/en-p029-figure-01.webp)

<!-- en PDF p.29; unit 173 -->

Figure 20 Circuit USB 3.1/DP de type RK3588

<!-- en PDF p.29; unit 174 -->

![Figure technique source anglaise · PDF p.29](/docs/rockchip-rk3588-usb/assets/en-p029-figure-02.webp)

<!-- en PDF p.29; unit 175 -->

Figure 21 Interface RK3588 Type A USB3.1/DP

<!-- en PDF p.30; unit 176 -->

#### 4.3.5 Circuit de matériel USB 2.0/DP de type C à type A {#435-type-c-to-type-a-usb-20dp-hardware-circuit}

<!-- en PDF p.30; unit 177 -->

Cette solution s'applique aux interfaces RK3588 Type-C0 et Type-C1, qui peuvent être séparées en interfaces USB 2.0 de type A et DP (4 x Lane) pour utilisation. Prendre comme exemple la conception du circuit matériel USB 2.0/DP de type C1 de la carte de démonstration NVR de RK3588.

<!-- en PDF p.30; unit 178 -->

1. La 4 x Lane de TYPEC1 USBDP PHY est entièrement utilisée pour l'interface DP, et USB n'utilise pas la USBDP PHY;

<!-- en PDF p.30; unit 179 -->

2. Lorsque TYPEC1 USB est utilisé uniquement en mode HOST, TYPEC1_USB20_OTG_ID et TYPEC1_USB20_VBUSDET peuvent être laissés flottants;

<!-- en PDF p.30; unit 180 -->

3. L'alimentation électrique pour le type A VBUS (VCC5V0_USB20_HOST) est contrôlée par GPIO, et lorsque OTG est en mode HOST, la sortie VBUS est activée. De plus, le courant de sortie de la puce de réglage de tension SY6280AAC est déterminé par la résistance connectée à la broche OCB, avec le courant maximal Ilim(A) = 6800/Rset(ohm), comme indiqué à la figure 23 ci-dessous, et la limite de courant de sortie VBUS est de 1,45A;

<!-- en PDF p.30; unit 181 -->

4. Pour la configuration DTS correspondante de Type-C à Type-A USB 2.0/DP, veuillez vous référer à Type-C à Type-A USB 2.0/DP DTS Configuration.

<!-- en PDF p.30; unit 182 -->

![Figure technique source anglaise · PDF p.30](/docs/rockchip-rk3588-usb/assets/en-p030-figure-01.webp)

<!-- en PDF p.30; unit 183 -->

Figure 22 Circuit USB 2.0/DP de type RK3588

<!-- en PDF p.31; unit 184 -->

![Figure technique source anglaise · PDF p.31](/docs/rockchip-rk3588-usb/assets/en-p031-figure-01.webp)

<!-- en PDF p.31; unit 185 -->

Figure 23 Interface RK3588 Type-A USB2/DP vers HDMI

<!-- en PDF p.31; unit 186 -->

#### 4.3.6 Circuit matériel USB de type A 3.1 {#436-type-a-usb-31-hardware-circuit}

<!-- en PDF p.31; unit 187 -->

Cette solution est applicable aux RK3588 Type-C0, Type-C1 et USB 3.1 HOST2. Pour la conception du circuit matériel correspondant à la norme USB 3.1 de Type-C0/C1, veuillez vous référer à la section de conception du circuit USB 3.1 de la norme USB 3.1/DP. Cette section est consacrée à la conception du circuit matériel de type A USB 3.1 correspondant à l'USB 3.1 HOST2. Dans les sections précédentes de ce guide de développement Introduction au contrôleur USB RK3588 et PHY, il a été mentionné que le contrôleur USB 3.1 HOST_2 (aussi connu sous le nom de USB30_2) n'est pas livré avec un PHY USB 2.0, donc USB 3.1 HOST_2 doit être combiné avec USB 2.0 HOST0/1 pour former une interface USB 3.1 complète. Prenons comme exemple la conception du circuit matériel RK3588 EVB2 USB30_2 HOST.

<!-- en PDF p.31; unit 188 -->

1. USB 3.1 HOST2 forme une interface USB 3.1 complète avec USB 2.0 HOST1;

<!-- en PDF p.31; unit 189 -->

2. Selon la conception de puces de RK3588, USB 3.1 HOST2 peut également être combiné avec l'USB 2.0 de Type- C0/1, mais étant donné que le Type-C0/C1 peut aussi être utilisé comme périphérique USB, et que les fonctions de périphérique et d'hôte du contrôleur USB 3.1 OTG ne peuvent pas être utilisées simultanément[2], donc, pour simplifier la conception du logiciel et du matériel, il est recommandé de combiner USB 3.1 HOST2 uniquement avec USB <!-- en PDF p.31; unité 190 --> 2.0 HOST0/1;

<!-- en PDF p.31; unit 191 -->

3. La configuration DTS correspondant à la configuration USB 3.1 de type A est indiquée dans la configuration USB 3.1 de type A.

<!-- en PDF p.32; unit 192 -->

![Figure technique source anglaise · PDF p.32](/docs/rockchip-rk3588-usb/assets/en-p032-figure-01.webp)

<!-- en PDF p.32; unit 193 -->

Graphique 24 RK3588 USB 3.1 HOST2 Circuit

<!-- en PDF p.32; unit 194 -->

![Figure technique source anglaise · PDF p.32](/docs/rockchip-rk3588-usb/assets/en-p032-figure-02.webp)

<!-- en PDF p.32; unit 195 -->

Figure 25 Interface USB 3.1 HOST2 RK3588

<!-- en PDF p.32; unit 196 -->

#### 4.3.7 Circuit matériel USB 2.0 de type A {#437-type-a-usb-20-hardware-circuit}

<!-- en PDF p.32; unit 197 -->

Cette solution est applicable à RK3588 USB 2.0 HOST0/1. Prise en compte de la conception du circuit matériel de RK3588 EVB1 USB 2.0 HOST0/1 comme exemple.

<!-- en PDF p.32; unit 198 -->

1. USB 2.0 HOST0/1 partage l'alimentation VBUS (VCC5V0_USB20_HOST), contrôlée par GPIO pour réguler la sortie de la puce de régulation de tension SY6280AAC pour VBUS. Le courant de sortie maximal est déterminé par la résistance connectée à la broche OCB de la puce de réglage de tension, avec le courant maximal Ilim(A)=6800/Rset(ohm), comme le montre la figure 26 ci-dessous, la limite de courant de sortie VBUS est de 1,45A;

<!-- en PDF p.32; unit 199 -->

2. Pour la configuration DTS correspondant à la configuration USB 2.0 de type A, veuillez vous référer à la configuration DTS de type A;

<!-- en PDF p.33; unit 200 -->

![Figure technique source anglaise · PDF p.33](/docs/rockchip-rk3588-usb/assets/en-p033-figure-01.webp)

<!-- en PDF p.33; unit 201 -->

Figure 26 Circuit HOST USB 2.0 de type RK3588

<!-- en PDF p.33; unit 202 -->

## 5. Configuration des DTS USB RK3588 {#5-rk3588-usb-dts-configuration}

<!-- en PDF p.33; unit 203 -->

La configuration USB DTS RK3588 comprend : la configuration USB de niveau puce/PHY DTSI et la configuration DTS de niveau carte. Pour les méthodes de configuration détaillées, veuillez consulter la documentation du noyau:

<!-- en PDF p.33; unit 204 -->

1. noyau/Documentation/devicetree/liants/usb/snps,dwc3.yaml

<!-- en PDF p.33; unit 205 -->

2. noyau/Documentation/devicetree/liants/usb/generic-ohci.yaml

<!-- en PDF p.33; unit 206 -->

3. noyau/Documentation/devicetree/liants/usb/generic-ehci.yaml

<!-- en PDF p.33; unit 207 -->

4. noyau/Documentation/devicetree/liants/connecteur/usb-connector.yaml

<!-- en PDF p.33; unit 208 -->

5. noyau/Documentation/devicetree/liants/phy/phy-rockchip-inno-usb2.yaml

<!-- en PDF p.33; unit 209 -->

6. noyau/Documentation/devicetree/liants/phy/phy-rockchip-usbdp.yaml

<!-- en PDF p.33; unit 210 -->

7. kernel/Documentation/devicetree/bindings/phy/phy/phy-rockchip-naneng-combphy.txt

<!-- en PDF p.33; unit 211 -->

### 5.1 Configuration DTSI de niveau puce USB {#51-usb-chip-level-dtsi-configuration}

<!-- en PDF p.33; unit 212 -->

Les nœuds principaux liés au contrôleur USB et au PHY dans le fichier RK3588 DTSI sont indiqués ci-dessous. Comme la configuration USB DTSI se rapporte aux ressources et attributs communs du contrôleur USB et PHY, il est recommandé que les développeurs ne fassent pas de modifications.

<!-- en PDF p.34; unit 213 -->

Les configurations DTSI pour USB 3.1 OTG0, USB 2.0 HOST0/1 et USB 3.1 HOST2 sont placées dans rk3588s- evb.dtsi . La configuration DTSI pour USB 3.1 OTG1 est placée dans rk3588-evb.dts . Les chemins DTSI correspondants sont les suivants : arch/arm64/boot/dts/rockchip/rk3588s.dtsi arch/arm64/boot/dts/rockchip/rk3588.dtsi Note : Tous les contrôleurs USB et PHY de RK3588/RK3588S sont configurés comme état = "okay" dans rk3588s-evb.dtsi et rk3588-evb.dtsi . Si le fichier DTS de niveau de carte du produit inclut ces deux fichiers DTSI EVB, il est seulement nécessaire de configurer les nœuds USB inutilisés comme "désactivés" dans le fichier DTS de niveau de carte. La correspondance entre les interfaces USB et les nœuds DTS USB est présentée dans le tableau 16 ci-dessous. Tableau 16 Correspondance entre les interfaces USB RK3588 et les nœuds DTS USB

<!-- en PDF p.34; unit 214 -->

| Nom de l'interface USB (Schematic) | Nœud DTS de contrôleur USB | Nœud USB PHY DTS |
| --- | --- | --- |
| TYPEC0 | usbdrd3_0 usbdrd_dwc3_0 | u2phy0 u2phy0_otg usbdp_phy0 usbdp_phy0_u3 |
| TYPEC1 | usbdrd3_1 usbdrd_dwc3_1 | u2phy1 u2phy1_otg usbdp_phy1 usbdp_phy1_u3 |
| USB20_HOST0 | usb_host0_ehci usb_host0_ohci | u2phy2 u2phy2_host |
| USB20_HOST1 | usb_host1_ehci usb_host1_ohci | U2phy3 u2phy3_host |
| USB30_2 | usbhost3_0 usbhost_dwc3_0 | combphy2_psu |

<!-- en PDF p.34; unit 215 -->

Les nœuds DTSI de contrôleur USB sont les suivants:

<!-- en PDF p.34; unit 216 -->

```text
#USB3.1 OTG0 Controller
usbdrd3_0: usbdrd3_0 {
        compatible = "rockchip,rk3588-dwc3", "rockchip,rk3399-dwc3";
        ......
        usbdrd_dwc3_0: usb@fc000000 {
                compatible = "snps,dwc3";
                ......
        };
};
#USB2.0 HOST0 Controller
usb_host0_ehci: usb@fc800000 {
        compatible = "generic-ehci";
        ......
};

usb_host0_ohci: usb@fc840000 {
        compatible = "generic-ohci";
        ......
};

#USB2.0 HOST1 Controller
usb_host1_ehci: usb@fc880000 {
        compatible = "generic-ehci";
        ......
};

usb_host1_ohci: usb@fc8c0000 {
        compatible = "generic-ohci";
        ......
};

#USB3.1 HOST2 Controller
usbhost3_0: usbhost3_0 {
        compatible = "rockchip,rk3588-dwc3", "rockchip,rk3399-dwc3";
        ......
        usbhost_dwc3_0: usb@fcd00000 {
                compatible = "snps,dwc3";
                ......
        };
};

#USB3.1 OTG1 Controller
usbdrd3_1: usbdrd3_1 {
        compatible = "rockchip,rk3588-dwc3", "rockchip,rk3399-dwc3";
        ......
        usbdrd_dwc3_1: usb@fc400000 {
                compatible = "snps,dwc3";
                ......
        };
};
```

<!-- en PDF p.35; unit 218 -->

Les nœuds USB PHY DTSI sont les suivants : Remarque : Les PHY USB et les contrôleurs USB ont une correspondance individuelle et doivent être configurés en paires. À l'intérieur de la puce, la relation de connexion entre PHY USB et contrôleur, veuillez vous référer au contrôleur USB RK3588 et PHY Introduction Figure 1 et tableau 16. Dans le nœud DTSI, le PHY USB correspondant est associé à travers l'attribut "phys" du noeud de contrôleur USB.

<!-- en PDF p.35; unit 219 -->

```text
#USB2.0 PHY0
usb2phy0_grf: syscon@fd5d0000 {
                compatible = "rockchip,rk3588-usb2phy-grf", "syscon",
                             "simple-mfd";
                ......
                u2phy0: usb2-phy@0 {
                        compatible = "rockchip,rk3588-usb2phy";
                        ......
                        u2phy0_otg: otg-port {
                                #phy-cells = <0>;
                                status = "disabled";
                        };
                };
        };

#USB2.0 PHY1
usb2phy1_grf: syscon@fd5d4000 {
    ......
};

#USB2.0 PHY2
usb2phy2_grf: syscon@fd5d8000 {
    ......
};

#USB2.0 PHY3
usb2phy3_grf: syscon@fd5dc000 {
    ......
};

#USB3.1/DP Combo PHY0
usbdp_phy0: phy@fed80000 {
        compatible = "rockchip,rk3588-usbdp-phy";
        ......
        usbdp_phy0_dp: dp-port {
                #phy-cells = <0>;
                status = "disabled";
        };

        usbdp_phy0_u3: u3-port {
                #phy-cells = <0>;
                status = "disabled";
        };
};

#USB3.1/DP Combo PHY1
usbdp_phy1: phy@fed90000 {
    ......
};

#USB3.1/SATA/PCIe PHY2
combphy2_psu: phy@fee20000 {
        compatible = "rockchip,rk3588-naneng-combphy";
        ......
};
```

<!-- en PDF p.37; unit 221 -->

### 5.2 Configuration DTS à fonction intégrale USB 3.1/DP du type C {#52-type-c-usb-31dp-full-function-dts-configuration}

<!-- en PDF p.37; unit 222 -->

Reportez-vous à la configuration DTS de l'interface Type-C0 dans arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi .

<!-- en PDF p.37; unit 223 -->

```text
#USB2.0 PHY configuration attribute "rockchip,typec-vbus-det", indicating support for
hardware design where Type-C VBUS_DET is always pulled high
&u2phy0_otg {
        rockchip,typec-vbus-det;
};

#USB3.1/DP PHY0, configure properties "sbu1-dc-gpios" and "sbu2-dc-gpios" according to
hardware design
&usbdp_phy0 {
        orientation-switch;
        svid = <0xff01>;
        sbu1-dc-gpios = <&gpio4 RK_PA6 GPIO_ACTIVE_HIGH>;
        sbu2-dc-gpios = <&gpio4 RK_PA7 GPIO_ACTIVE_HIGH>;

        port {
                #address-cells = <1>;
                #size-cells = <0>;
                usbdp_phy0_orientation_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_orien_sw>;
                };

                usbdp_phy0_dp_altmode_mux: endpoint@1 {
                        reg = <1>;
                        remote-endpoint = <&dp_altmode_mux>;
                };
        };
};

#USB3.1 OTG0 Controller
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        usb-role-switch;
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                dwc3_0_role_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};

#VBUS GPIO configuration, controlled by the Type-C controller chip driver
vbus5v0_typec: vbus5v0-typec {
        compatible = "regulator-fixed";
        regulator-name = "vbus5v0_typec";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PD0 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&typec5v_pwren>;
};

#Configure external Type-C controller chip FUSB302
#Configure properties "I2C/interrupts/vbus-supply/usb_con" according to actual hardware
design
&i2c2 {
        status = "okay";
        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                interrupt-parent = <&gpio3>;
                interrupts = <RK_PB4 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";

                ports {
                        #address-cells = <1>;
                        #size-cells = <0>;

                        port@0 {
                                reg = <0>;
                                usbc0_role_sw: endpoint@0 {
                                        remote-endpoint = <&dwc3_0_role_switch>;
                                };
                        };
                };

                usb_con: connector {
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        try-power-role = "sink";
                        op-sink-microwatt = <1000000>;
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
                            ......
                        };
                };
        };
};
```

<!-- en PDF p.39; unit 226 -->

Remarque : Si vous utilisez la puce HUSB311 pour remplacer la puce FUSB302, modifiez simplement la configuration DTS en fonction de FUSB302, reportez-vous à la modification :

<!-- en PDF p.39; unit 227 -->

```text
#Configure external Type-C controller chip HUSB311
&i2c2 {
        usbc0: husb311@4e {
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                ......
        };
};
```

<!-- en PDF p.39; unit 228 -->

### 5.3 Configuration USB 3.1/DP DTS pour le type C à type A {#53-usb-31dp-dts-configuration-for-type-c-to-type-a}

<!-- en PDF p.39; unit 229 -->

Voir arch/arm64/boot/dts/rockchip/rk3588-evb2-lp4.dtsi pour la configuration DTS de Type-C0 à Type-A USB 3.1/DP.

<!-- en PDF p.39; unit 230 -->

```text
#Configure the "phy-supply" property for USB2.0 PHY0 to control the 5V VBUS output
#Note: Using phy-supply does not allow for dynamic switching of VBUS. If the OTG exclusively
uses a GPIO and does not share it with other HOSTs, and if OTG needs to support both
Device/HOST, it should be configured as "vbus-supply = <&vcc5v0_otg>" to achieve dynamic
VBUS switching.
&u2phy0_otg {
        phy-supply = <&vcc5v0_host>;
};

#Configure the VBUS GPIO, which is controlled by the USB2.0 PHY driver
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PA1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#USB3.1/DP PHY0, only need to configure DP to use lane2/3, the driver will automatically
allocate lane0/1 for USB3.1 Rx/Tx
#If the hardware design uses DP on lane0/1, this should be configured as "rockchip,dp-lane-
mux = <0 1>"
#Note: In actual circuitry, even if DP is not supported, "rockchip,dp-lane-mux" must be
configured, otherwise the USBDP PHY driver cannot automatically allocate lanes to USB3.1
&usbdp_phy0 {
        rockchip,dp-lane-mux = <2 3>;
};

#USB3.1 OTG0 Controller
#Set "dr_mode" to "otg" and configure the "extcon" property to support software switching
between Device/Host modes
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        extcon = <&u2phy0>;
        status = "okay";
};
```

<!-- en PDF p.40; unit 232 -->

### 5.4 Configuration USB 2.0/DP DTS pour le type C à type A {#54-usb-20dp-dts-configuration-for-type-c-to-type-a}

<!-- en PDF p.40; unit 233 -->

Consultez arch/arm64/boot/dts/rockchip/rk3588-nvr-demo.dtsi pour la configuration DTS de Type-C1 à Type-A USB 2.0/DP.

<!-- en PDF p.40; unit 234 -->

```text
#Configure the "phy-supply" property for USB2.0 PHY1 to control the 5V VBUS output
&u2phy1_otg {
        phy-supply = <&vcc5v0_host>;
        status = "okay";
};

#Configure the VBUS GPIO, controlled by the USB2.0 PHY driver
vcc5v0_host: vcc5v0-host-regulator {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PB0 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_sys>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};
#USB3.1/DP PHY1, configure DP to use lanes 0/1/2/3
#Adjust the "rockchip,dp-lane-mux" property according to the actual hardware design
#Set the "maximum-speed" property to inform the USBDP driver to limit USB to USB2.0 only
&usbdp_phy1 {
        maximum-speed = "high-speed";
        rockchip,dp-lane-mux = < 0 1 2 3 >;
        status = "okay";
};

&usbdp_phy1_dp {
        status = "okay";
};

&usbdp_phy1_u3 {
        status = "okay";
};

#Set the "maximum-speed" property to inform the DWC3 driver to limit USB to USB2.0 only
&usbdrd_dwc3_1 {
        dr_mode = "host";
        maximum-speed = "high-speed";
        status = "okay";
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
};
```

<!-- en PDF p.41; unit 236 -->

### 5.5 Configuration USB 2.0 de type C uniquement DTS {#55-type-c-usb-20-only-dts-configuration}

<!-- en PDF p.41; unit 237 -->

Configuration 1. Circuit matériel avec puce externe de contrôleur Type-C, support PD Référez-vous à arch/arm64/boot/dts/rockchip/rk3588s-tablet-rk806-single.dtsi pour la configuration USB 2.0 OTG DTS

<!-- en PDF p.41; unit 238 -->

```text
#USB2.0 PHY0 registers typec orientation switch, used to interact with the TCPM subsystem,
to obtain USB hot-plug information
&u2phy0 {
        orientation-switch;
        status = "okay";

        port {
                #address-cells = <1>;
                #size-cells = <0>;
                u2phy0_orientation_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_orien_sw>;
                };
        };
};

#USB2.0 PHY0 OTG configuration
#Configure attribute "rockchip,sel-pipe-phystatus", indicating the selection of GRF control
pipe phystatus, replacing the control of USBDP PHY
#Configure attribute "rockchip,typec-vbus-det", indicating support for Type-C VBUS_DET
hardware design with a constant pull-up
#Configure attribute "rockchip,dis-u2-susphy", indicating the disabling of USB2 PHY driver's
dynamic entry into suspend mode
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,typec-vbus-det;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#Disable all related nodes of USBDP PHY0, keeping USBDP PHY0 in an uninitialized state to
achieve the lowest power consumption
&usbdp_phy0 {
        status = "disabled";
};

&usbdp_phy0_dp {
        status = "disabled";
};

&usbdp_phy0_u3 {
        status = "disabled";
};

&dp0 {
        status = "disabled";
};

&usbdrd3_0 {
        status = "okay";
}

#Configure USB3.1 OTG0 Controller
#Configure "phys = <&u2phy0_otg>", i.e., not referencing USBDP PHY
#Configure maximum-speed = "high-speed", notifying the DWC3 driver to restrict USB to USB2.0
only
#Configure "snps,dis_u2_susphy_quirk", disabling the controller's hardware suspend usb2 phy
function, improving USB communication stability
#Configure "snps,usb2-lpm-disable", disabling the controller's Host mode LPM function,
improving USB peripheral compatibility
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        status = "okay";

        maximum-speed = "high-speed";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        usb-role-switch;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                dwc3_0_role_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};

#Configure external Type-C controller chip FUSB302
#Need to configure "I2C/interrupts/vbus-supply/usb_con" properties according to the actual
hardware design
#Need to configure the property remote-endpoint = <&u2phy0_orientation_switch> for
usbc0_orien_sw
&i2c8 {
        status = "okay";
        pinctrl-names = "default";
        pinctrl-0 = <&i2c8m2_xfer>;

        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                interrupt-parent = <&gpio0>;
                interrupts = <RK_PC4 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";

                ports {
                        #address-cells = <1>;
                        #size-cells = <0>;

                        port@0 {
                                reg = <0>;
                                usbc0_role_sw: endpoint@0 {
                                        remote-endpoint = <&dwc3_0_role_switch>;
                                };
                        };
                };

                usb_con: connector {
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        ......
                        ports {
                                #address-cells = <1>;
                                #size-cells = <0>;

                                port@0 {
                                        reg = <0>;
                                        usbc0_orien_sw: endpoint {
                                                remote-endpoint =
<&u2phy0_orientation_switch>;
                                        };
                                };
                        };

                };
        };
```

<!-- en PDF p.44; unit 242 -->

Configuration 2. Circuit matériel sans puce externe de contrôleur Type-C, support de périphérique uniquement Référez-vous à arch/arm64/boot/dts/rockchip/rk3588-evb5-lp4.dtsi pour la configuration DTS du périphérique USB 2.0 de type C0

<!-- en PDF p.44; unit 243 -->

```text
#USB2.0 PHY0 OTG configuration
#Configure attribute "rockchip,sel-pipe-phystatus", indicating the selection of GRF control
pipe phystatus, replacing the control of USBDP PHY
#Configure attribute "rockchip,dis-u2-susphy", indicating the disabling of USB2 PHY driver's
dynamic entry into suspend mode
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#Disable all related nodes of USBDP PHY0, keeping USBDP PHY0 in an uninitialized state to
achieve the lowest power consumption
&usbdp_phy0 {
        status = "disabled";
};

&usbdp_phy0_dp {
        status = "disabled";
};

&usbdp_phy0_u3 {
        status = "disabled";
}

#Configure USB3.1 OTG0 Controller
#Configure dr_mode = "peripheral", notifying the DWC3 driver to initialize in Device only
mode
#Configure "phys = <&u2phy0_otg>", i.e., not referencing USBDP PHY
#Configure maximum-speed = "high-speed", notifying the DWC3 driver to restrict USB to USB2.0
only
&usbdrd_dwc3_0 {
        dr_mode = "peripheral";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
};
```

<!-- en PDF p.45; unit 245 -->

Configuration 3. Circuit matériel sans puce externe de contrôleur Type-C, support OTG (le circuit de conversion de niveau CC à ID est nécessaire)

<!-- en PDF p.45; unit 246 -->

```text
#USB2.0 PHY0 OTG configuration
#Configure attribute "rockchip,sel-pipe-phystatus", indicating the selection of GRF control
pipe phystatus, replacing the control of USBDP PHY
#Configure attribute "rockchip,dis-u2-susphy", indicating the disabling of USB2 PHY driver's
dynamic entry into suspend mode
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#Disable all related nodes of USBDP PHY0, keeping USBDP PHY0 in an uninitialized state to
achieve the lowest power consumption
&usbdp_phy0 {
        status = "disabled";
};

&usbdp_phy0_dp {
        status = "disabled";
};

&usbdp_phy0_u3 {
        status = "disabled";
}

#Configure USB3.1 OTG0 Controller
#Configure dr_mode = "otg"
#Configure "phys = <&u2phy0_otg>", i.e., not referencing USBDP PHY
#Configure maximum-speed = "high-speed", notifying the DWC3 driver to restrict USB to USB2.0
only
#Configure "extcon" attribute, to support automatic switching between Device/Host mode
#Configure "snps,dis_u2_susphy_quirk", disabling the controller's hardware suspend usb2 phy
function, improving USB communication stability
#Configure "snps,usb2-lpm-disable", disabling the controller's Host mode LPM function,
improving USB peripheral compatibility
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        extcon = <&u2phy0>;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
};
```

<!-- en PDF p.46; unit 247 -->

### 5.6 Configuration USB 3.1 DTS du type A {#56-type-a-usb-31-dts-configuration}

<!-- en PDF p.46; unit 248 -->

Consultez arch/arm64/boot/dts/rockchip/rk3588-evb2-lp4.dtsi pour la configuration DTS de USB30_2 HOST.

<!-- en PDF p.46; unit 249 -->

```text
#USB2.0 PHY3 configuration for "phy-supply" attribute, used to control the VBUS output of 5V
&u2phy3_host {
        phy-supply = <&vcc5v0_host>;
}

#VBUS GPIO configuration, controlled by this GPIO in the USB2.0 PHY driver
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PA1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#Enable USB3.1/SATA/PCIe Combo PHY
&combphy2_psu {
        status = "okay";
};

#Configure USB3.1 HOST2 Controller
&usbhost3_0 {
        status = "okay";
};

&usbhost_dwc3_0 {
        dr_mode = "host";
        status = "okay";
};
```

<!-- en PDF p.46; unit 250 -->

### 5.7 Configuration USB 2.0 DTS pour le type A {#57-usb-20-dts-configuration-for-type-a}

<!-- en PDF p.46; unit 251 -->

Reportez-vous à la configuration DTS de USB 2.0 HOST0/1 dans arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi .

<!-- en PDF p.46; unit 252 -->

```text
#USB2.0 PHY2/3 configuration for "phy-supply" attribute, used to control 5V VBUS output
&u2phy2_host {
        phy-supply = <&vcc5v0_host>;
};
&u2phy3_host {
        phy-supply = <&vcc5v0_host>;
};

#VBUS GPIO configuration, controlled by this GPIO in the USB2.0 PHY driver
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PB0 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#USB2.0 HOST0/1 Controller
&usb_host0_ehci {
        status = "okay";
};

&usb_host0_ohci {
        status = "okay";
};

&usb_host1_ehci {
        status = "okay";
};

&usb_host1_ohci {
        status = "okay";
};
```

<!-- en PDF p.47; unit 254 -->

### 5.8 Configuration micro USB DTS {#58-micro-usb-dts-configuration}

<!-- en PDF p.47; unit 255 -->

L'OTG RK3588 peut supporter la conception d'interface de Micro USB 2.0. Prenez le fichier arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi comme exemple. Dans la configuration DT, les nœuds et propriétés suivants doivent être supprimés:

<!-- en PDF p.47; unit 256 -->

1. Le nœud USBc0 et ses nœuds d'enfant;

<!-- en PDF p.47; unit 257 -->

2. la propriété d'orientation-switch et le sous-noeud de port dans le noeud usbdp_phy0;

<!-- en PDF p.47; unit 258 -->

3. La propriété usb-role-switch et le sous-noeud de port dans le noeud usbdrd_dwc3_0;

<!-- en PDF p.47; unit 259 -->

4. La propriété rockchip, typec-vbus-det dans le nœud u2phy0_otg;

<!-- en PDF p.47; unit 260 -->

5. Le sous-noeud USB dans le noeud pinctrl. Dans la configuration DT, les nœuds et propriétés suivants doivent être ajoutés:

<!-- en PDF p.48; unit 261 -->

1. Le nœud vcc5v0_otg est utilisé pour contrôler l'alimentation en vbus;

<!-- en PDF p.48; unit 262 -->

2. Le nœud u2phy0_otg ajoute la propriété de fourniture vbus;

<!-- en PDF p.48; unit 263 -->

3. Le nœud usbdrd_dwc3_0 ajoute l'extcon = &lt;&u2phy0&gt;; propriété.

<!-- en PDF p.48; unit 264 -->

```text
[...]
# VBUS GPIO Configuration, control this GPIO in the USB2.0 PHY driver
vcc5v0_otg: vcc5v0-otg {
    compatible = "regulator-fixed";
    regulator-name = "vcc5v0_otg";
    regulator-min-microvolt = <5000000>;
    regulator-max-microvolt = <5000000>;
    enable-active-high;
    gpio = <&gpio4 RK_PA7 GPIO_ACTIVE_HIGH>;
    vin-supply = <&vcc5v0_sys>;
    pinctrl-names = "default";
    pinctrl-0 = <&vcc5v0_otg_en>;
};

&pinctrl {
    usb {
        [...]
        vcc5v0_otg_en: vcc5v0-otg-en {
            rockchip,pins = <4 RK_PA7 RK_FUNC_GPIO &pcfg_pull_up>;
        };
    };
};

[...]

# Configure status according to the actual design. If neither USB3 nor DP is used, it is
recommended to close all related nodes of USBDP PHY0 to reduce power consumption
&usbdp_phy0 {
    maximum-speed = "high-speed";
    status = "okay";
};

&usbdp_phy0_dp {
    status = "okay";
};

&usbdp_phy0_u3 {
    status = "okay";
};

&u2phy0 {
    status = "okay";
};

&u2phy0_otg {
    vbus-supply = <&vcc5v0_otg>;
    rockchip,sel-pipe-phystatus;
    rockchip,dis-u2-susphy;
    status = "okay";
};

&usbdrd_dwc3_0 {
    status = "okay";
    dr_mode = "otg";
    maximum-speed = "high-speed";
    extcon = <&u2phy0>;
    snps,dis_u2_susphy_quirk;
    snps,usb2-lpm-disable;
};
```

<!-- en PDF p.49; unit 266 -->

### 5.9 Considérations concernant la configuration DT USB Linux {#59-considerations-for-linux-usb-dt-configuration}

<!-- en PDF p.49; unit 267 -->

#### 5.9.1 Attributs importants de l'explication USB DT {#591-important-attributes-of-usb-dt-explanation}

<!-- en PDF p.49; unit 268 -->

##### 5.9.1.1 Contrôleur USB {#5911-usb-controller}

<!-- en PDF p.49; unit 269 -->

1. Le "switch-usb-role" est exclusivement utilisé pour les interfaces standard Type-C (équipées d'une puce de contrôleur PD), et l'attribut dr_mode doit être configuré comme "otg"; si le dr_mode n'est pas en mode "otg", ne pas configurer le "switch-usb-role".

<!-- en PDF p.49; unit 270 -->

2. L'une des principales fonctions de l'attribut « extcon » est de changer dynamiquement le mode OTG, adapté aux conceptions de circuits matériels d'interfaces de type C non standard (équipées d'une puce de contrôleur PD), telles que les interfaces Micro USB ou les interfaces de type A, et dans les schémas où le contrôleur est configuré en mode « otg », pour obtenir un changement dynamique du mode OTG.

<!-- en PDF p.49; unit 271 -->

3. « snps, dis_u2_susphy_quirk », désactive la fonction de suspension automatique du matériel de contrôleur USB pour usb2, principalement utilisée en USB 2.0 seulement pour améliorer la stabilité de la communication USB.

<!-- en PDF p.49; unit 272 -->

4. "snps,usb2-lpm-disable", désactive la fonction LPM du contrôleur USB en mode Host, principalement utilisé dans les systèmes USB 2.0 uniquement pour améliorer la compatibilité avec les périphériques USB.

<!-- en PDF p.49; unit 273 -->

##### 5.9.1.2 PHY USB2 {#5912-usb2-phy}

<!-- en PDF p.49; unit 274 -->

1. "vbus-approvisionnement" et "phy-approvisionnement" sont tous deux utilisés pour contrôler la sortie VBUS de 5V, mais ils ont des scénarios d'utilisation différents. "vbus-approvisionnement" est utilisé pour le port OTG et supporte le changement dynamique de VBUS. "phy- approvisionnement" est utilisé pour le port USB2 HOST, et après que le système se soit développé, VBUS 5V est toujours allumé;

<!-- en PDF p.49; unit 275 -->

2. "rockchip,sel-pipe-phystatus", cette propriété est utilisée pour configurer le registre de commande USB GRF, en sélectionnant le phystatus de la conduite de commande GRF, remplaçant le contrôle du PHY USBDP. Il est principalement utilisé pour les solutions USB 2.0 uniquement. Si le PHY USBDP n'est pas activé, cette propriété doit être ajoutée; sinon, le périphérique USB ne peut pas fonctionner correctement;

<!-- en PDF p.49; unit 276 -->

3. "rockchip,typec-vbus-det", utilisé pour soutenir les conceptions matérielles où le type-C VBUS_DET est toujours tiré haut;

<!-- en PDF p.49; unit 277 -->

4. "rockchip,dis-u2-susphy", désactive l'entrée dynamique du pilote PHY USB2 en mode suspendu, principalement utilisé pour les solutions USB 2.0 seulement, pour garder l'horloge de sortie PHY USB2 pour le contrôleur USB.

<!-- en PDF p.50; unit 278 -->

##### 5.9.1.3 Combo PHY USBDP {#5913-usbdp-combo-phy}

<!-- en PDF p.50; unit 279 -->

1. "rockchip,dp-lane-mux", dans une solution de type-C non-fonctionnelle, configure le numéro de la voie pour la cartographie DP. DP prend en charge 2 ou 4 voies, par exemple, "rockchip,dp-lane-mux = &lt;2, 3&gt;;" indique que DP Lane0 est mapé à Lane2 du PHY USBDP, et DP Lane1 est mapé à Lane3 du PHY USBDP; de même, "rockchip,dp-lane-mux = &lt;0, 1, 2, 3&gt;;" indique que DP Lane0 est mapé à Lane0 de l'USBDP PHY, et ainsi de suite, suivant le même motif.

<!-- en PDF p.50; unit 280 -->

## 6. Commandes de commutation USB en mode OTG RK3588 {#6-rk3588-usb-otg-mode-switching-commands}

<!-- en PDF p.50; unit 281 -->

Le SDK RK3588 prend en charge le fait que l'OTG USB est obligé de passer en mode Host ou en mode périphérique par des méthodes logicielles, indépendamment de l'interface OTG ID ou Type-C du circuit matériel USB. Le noyau RK3588 Linux-5.10 commute le contrôleur USB OTG pour fonctionner en mode périphérique ou en mode hôte de deux manières. Note: La méthode 1 repose sur la configuration correcte de DTS USB et n'est applicable qu'aux conceptions de circuits matériels sans interfaces Type-C. La méthode 2 n'a pas de restrictions. Par conséquent, lorsqu'il est difficile de déterminer si le logiciel et le matériel sont correctement adaptés, il est recommandé d'utiliser la méthode 2 en premier. Méthode 1. [Légué]

<!-- en PDF p.50; unit 282 -->

```text
#1.Force host mode
  echo host > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-phy@0/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-
phy@0/otg_mode
```

<!-- en PDF p.50; unit 283 -->

Méthode 2. [Nouvelle]

<!-- en PDF p.50; unit 284 -->

```text
#1.Force host mode
  echo host > /sys/kernel/debug/usb/fc000000.usb/mode
#2.Force peripheral mode
  echo device > /sys/kernel/debug/usb/fc000000.usb/mode
```

<!-- en PDF p.50; unit 285 -->

## 7. Liste de support des puces de contrôleur de type C {#7-type-c-controller-chip-support-list}

<!-- en PDF p.50; unit 286 -->

Tableau 17 Liste de soutien pour puces de contrôleur de type C

<!-- en PDF p.51; unit 287 -->

| Modèle de puce de contrôleur de type C | Linux-4.4 | Linux-4.19 | Linux-5.10 | Linux-6.1 | Descriptif |
| --- | --- | --- | --- | --- | --- |
| ANX7411 | Non pris en charge | Non pris en charge | Non pris en charge | Lors des essais | Linux-6.1 pilote logiciel est pris en charge, fonctionnalité à être encore déboguer. |
| AW35615 | Pris en charge | Pris en charge | Pris en charge | Pris en charge | Recommandé pour une utilisation, bonne compatibilité avec le mode Alt DisplayPort Complètement compatible avec FUSB302 |
| ET7301B | Pris en charge | Pris en charge | Pris en charge | Pris en charge | Entièrement compatible avec FUSB302note1 |
| ET7303 | Non pris en charge | Pris en charge | Pris en charge | Pris en charge | Matériel compatible avec FUSB302, pilote logiciel très similaire à RT1711note2 |
| FUSB302 | Pris en charge | Pris en charge | Pris en charge | Pris en charge | La puce utilisée par défaut dans RK3588 EVB. |
| HUSB311 | Non pris en charge | Pris en charge | Pris en charge | Pris en charge | Recommandé pour l'utilisation Matériel compatible avec FUSB302, mais le pilote logiciel est incompatiblenote3 |
| RT1711H | Non pris en charge | Pris en charge | Pris en charge | Pris en charge | Matériel compatible avec FUSB302, pilote logiciel très similaire à ET7303note4 |
| WUSB3801 | SDK non supporté, utilisé dans certains projets | Non pris en charge | Non pris en charge | Non pris en charge | Mécanisme de communication à fil unique personnalisé, taux d'erreur élevé, incapable d'assurer une communication stable. |

<!-- en PDF p.51; unit 288 -->

Note 1. Linux-4.4 ne supporte pas le cadre logiciel TCPM, il ne peut donc que prendre en charge FUSB302/ET7301B, qui peut être directement remplacé sans modifier le matériel ou le logiciel; Linux-4.19/5.10 prend en charge le cadre logiciel TCPM et le protocole TCPCI, théoriquement compatibles avec toutes les puces de contrôleur Type-C conçues sur la base de la norme TCPCI (par exemple ET7303/HUSB311/RT1711H); note2. Le petit paquet ET7303 (il est entendu que l'usine originale ne fournit pas de gros colis) a été vérifié sur la plate-forme RK. Le noyau doit activer séparément CONFIG_TYPEC_ET7303. Pour une configuration DTS détaillée, veuillez vous référer à la section Type-C USB 3.1/DP Full Function DTS Configuration pour le noeud usbc0, seul le nom du noeud, l'adresse de la rég et les attributs compatibles doivent être modifiés. note3. FUSB302 peut être remplacé directement par HUSB311. Le noyau doit utiliser CONFIG_TYPEC_HUSB311 séparément, et les notes de configuration DTS sont les mêmes que dans la note2.

<!-- en PDF p.52; unit 289 -->

Note 4. RT1711H est compatible avec le matériel FUSB302/ET7303, et le pilote logiciel est très similaire à ET7303. Le noyau doit activer CONFIG_TYPEC_RT1711H séparément, et les notes de configuration DTS sont les mêmes que dans la note2.

<!-- en PDF p.52; unit 290 -->

## 8. Documents de référence {#8-reference-documents}

<!-- en PDF p.52; unit 291 -->

1. Spécifications universelles de câble et de connecteur de type C pour bus série

<!-- en PDF p.52; unit 292 -->

2. Guide du développeur Rockchip USB FR

## Différences de sources et notes d'adaptation {#source-differences-and-adaptation-notes}

Les exemples de sources diffèrent dans le cas du chemin, les noms de noeuds, les commentaires et les scissions de page. L'appendice conserve les blocs de code de source alternative séparément; ce sont des exemples indépendants, pas un script exécutable. Les données de puissance ne s'appliquent qu'aux scénarios d'essai déclarés par le fournisseur et ne sont pas validées par le présent site.

Les deux sources sont V1.3.0. §3 indique quatre configurations mais liste Config0–4; §5.1 Les noms de fichiers EVB diffèrent des chemins DTSI de puces listés par la suite; la table de broches sort R3588; §4.3.3 cite le tableau 5 bien que la table de connexion soit le tableau 6. Ces corrections sont conservées et marquées, et non devinées. Maskrom utilise le type-C0 USB2.0 et nécessite des fournitures USBDP PHY0 et REXT : ne remplacez pas le système de Maskrom RK3576 USB3.1.

## Annexe du code original de source alternative {#alternate-source-original-code-appendix}

**CN PDF p.18 · #102**

```text
&u2phy2 {
        status = "disabled";
};

&u2phy3 {
        status = "disabled";
};

&u2phy2_host {
        status = "disabled";
};

&u2phy3_host {
        status = "disabled";
};
```

**CN PDF p.29 · #209**

```text
#USB3.1 OTG0 Controller
usbdrd3_0: usbdrd3_0 {
        compatible = "rockchip,rk3588-dwc3", "rockchip,rk3399-dwc3";
        ......
        usbdrd_dwc3_0: usb@fc000000 {
                compatible = "snps,dwc3";
                ......
        };
};

#USB2.0 HOST0 Controller
usb_host0_ehci: usb@fc800000 {
        compatible = "generic-ehci";
        ......
};

usb_host0_ohci: usb@fc840000 {
        compatible = "generic-ohci";
        ......
};

#USB2.0 HOST1 Controller
```

**CN PDF p.30 · #210**

```text
usb_host1_ehci: usb@fc880000 {
        compatible = "generic-ehci";
        ......
};

usb_host1_ohci: usb@fc8c0000 {
        compatible = "generic-ohci";
        ......
};

#USB3.1 HOST2 Controller
usbhost3_0: usbhost3_0 {
        compatible = "rockchip,rk3588-dwc3", "rockchip,rk3399-dwc3";
        ......
        usbhost_dwc3_0: usb@fcd00000 {
                compatible = "snps,dwc3";
                ......
        };
};

#USB3.1 OTG1 Controller
usbdrd3_1: usbdrd3_1 {
        compatible = "rockchip,rk3588-dwc3", "rockchip,rk3399-dwc3";
        ......
        usbdrd_dwc3_1: usb@fc400000 {
                compatible = "snps,dwc3";
                ......
        };
};
```

**CN PDF p.30 · #212**

```text
#USB2.0 PHY0
usb2phy0_grf: syscon@fd5d0000 {
                compatible = "rockchip,rk3588-usb2phy-grf", "syscon",
                             "simple-mfd";
                ......
                u2phy0: usb2-phy@0 {
                        compatible = "rockchip,rk3588-usb2phy";
                        ......
                        u2phy0_otg: otg-port {
                                #phy-cells = <0>;
                                status = "disabled";
                        };
                };
        };

#USB2.0 PHY1
usb2phy1_grf: syscon@fd5d4000 {
    ......
};
```

**CN PDF p.31 · #213**

```text
#USB2.0 PHY2
usb2phy2_grf: syscon@fd5d8000 {
    ......
};

#USB2.0 PHY3
usb2phy3_grf: syscon@fd5dc000 {
    ......
};

#USB3.1/DP Combo PHY0
usbdp_phy0: phy@fed80000 {
        compatible = "rockchip,rk3588-usbdp-phy";
        ......
        usbdp_phy0_dp: dp-port {
                #phy-cells = <0>;
                status = "disabled";
        };

        usbdp_phy0_u3: u3-port {
                #phy-cells = <0>;
                status = "disabled";
        };
};

#USB3.1/DP Combo PHY1
usbdp_phy1: phy@fed90000 {
    ......
};

#USB3.1/SATA/PCIe PHY2
combphy2_psu: phy@fee20000 {
        compatible = "rockchip,rk3588-naneng-combphy";
        ......
};
```

**CN PDF p.31 · #216**

```text
#USB2.0 PHY配置属性"rockchip,typec-vbus-det"，表⽰⽀持Type-C VBUS_DET常拉⾼的硬件设计
&u2phy0_otg {
        rockchip,typec-vbus-det;
};

#USB3.1/DP PHY0，需要根据硬件设计，配置属性"sbu1-dc-gpios"和"sbu2-dc-gpios"
&usbdp_phy0 {
        orientation-switch;
        svid = <0xff01>;
        sbu1-dc-gpios = <&gpio4 RK_PA6 GPIO_ACTIVE_HIGH>;
        sbu2-dc-gpios = <&gpio4 RK_PA7 GPIO_ACTIVE_HIGH>;
```

**CN PDF p.32 · #217**

```text
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                usbdp_phy0_orientation_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_orien_sw>;
                };

                usbdp_phy0_dp_altmode_mux: endpoint@1 {
                        reg = <1>;
                        remote-endpoint = <&dp_altmode_mux>;
                };
        };
};

#USB3.1 OTG0 Controller
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        usb-role-switch;
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                dwc3_0_role_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};

#VBUS GPIO配置，在Type-C控制器芯⽚驱动中控制该GPIO
vbus5v0_typec: vbus5v0-typec {
        compatible = "regulator-fixed";
        regulator-name = "vbus5v0_typec";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PD0 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&typec5v_pwren>;
};

#配置外置Type-C控制器芯⽚FUSB302
#需要根据实际的硬件设计，配置"I2C/interrupts/vbus-supply/usb_con"的属性
&i2c2 {
        status = "okay";
        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                interrupt-parent = <&gpio3>;
                interrupts = <RK_PB4 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";
```

**CN PDF p.33 · #218**

```text
        ports {
                #address-cells = <1>;
                #size-cells = <0>;

                port@0 {
                        reg = <0>;
                        usbc0_role_sw: endpoint@0 {
                                remote-endpoint = <&dwc3_0_role_switch>;
                        };
                };
        };

        usb_con: connector {
                compatible = "usb-c-connector";
                label = "USB-C";
                data-role = "dual";
                power-role = "dual";
                try-power-role = "sink";
                op-sink-microwatt = <1000000>;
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
                    ......
                };
        };
};
```

**CN PDF p.33 · #220**

```text
#配置外置Type-C控制器芯⽚HUSB311
&i2c2 {
        usbc0: husb311@4e {
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                ......
        };
};
```

**CN PDF p.34 · #223**

```text
#USB2.0 PHY0配置"phy-supply"属性，⽤于控制VBUS输出5V
#注意：使⽤phy-supply，⽆法实现VBUS的动态开关。如果OTG独占GPIO，不与其他HOST共⽤，并且OTG需
要⽀持Device/HOST，则应该配置为"vbus-supply = <&vcc5v0_otg>"，才能实现VBUS动态开关。
&u2phy0_otg {
        phy-supply = <&vcc5v0_host>;
};

#VBUS GPIO配置，在USB2.0 PHY驱动中控制该GPIO
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PA1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#USB3.1/DP PHY0，只需配置DP使⽤lane2/3，驱动会⾃动分配lane0/1给USB3.1 Rx/Tx
#如果硬件设计DP使⽤lane0/1，则此处应配置"rockchip,dp-lane-mux = <0 1>"
#注意：实际电路中，即使未⽀持DP，也需要配置"rockchip,dp-lane-mux"，否则USBDP PHY驱动⽆法⾃
动分配lane给USB3.1
&usbdp_phy0 {
        rockchip,dp-lane-mux = <2 3>;
};

#USB3.1 OTG0 Controller
#配置"dr_mode"为"otg"，同时配置"extcon"属性，才能⽀持软件切换Device/Host mode
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        extcon = <&u2phy0>;
        status = "okay";
};
```

**CN PDF p.34 · #226**

```text
#USB2.0 PHY1配置"phy-supply"属性，⽤于控制VBUS输出5V
&u2phy1_otg {
        phy-supply = <&vcc5v0_host>;
```

**CN PDF p.35 · #227**

```text
        status = "okay";
};

#VBUS GPIO配置，在USB2.0 PHY驱动中控制该GPIO
vcc5v0_host: vcc5v0-host-regulator {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PB0 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_sys>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#USB3.1/DP PHY1，配置DP使⽤lane0/1/2/3
#需要根据实际的硬件设计，配置属性"rockchip,dp-lane-mux"
#配置属性"maximum-speed"，通知USBDP驱动将USB限制为USB2.0 only
&usbdp_phy1 {
        maximum-speed = "high-speed";
        rockchip,dp-lane-mux = < 0 1 2 3 >;
        status = "okay";
};

&usbdp_phy1_dp {
        status = "okay";
};

&usbdp_phy1_u3 {
        status = "okay";
};

#配置属性"maximum-speed"，通知DWC3驱动将USB限制为USB2.0 only
&usbdrd_dwc3_1 {
        dr_mode = "host";
        maximum-speed = "high-speed";
        status = "okay";
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
};
```

**CN PDF p.35 · #230**

```text
#USB2.0 PHY0注册typec orientation switch，⽤于与TCPM⼦系统交互，获取USB热拔插的信息
&u2phy0 {
```

**CN PDF p.36 · #231**

```text
        orientation-switch;
        status = "okay";

        port {
                #address-cells = <1>;
                #size-cells = <0>;
                u2phy0_orientation_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_orien_sw>;
                };
        };
};

#USB2.0 PHY0 OTG配置
#配置属性"rockchip,sel-pipe-phystatus"，表⽰选择GRF控制pipe phystatus，替代USBDP PHY的
控制
#配置属性"rockchip,typec-vbus-det"，表⽰⽀持Type-C VBUS_DET常拉⾼的硬件设计
#配置属性"rockchip,dis-u2-susphy"，表⽰关闭USB2 PHY驱动动态进⼊suspend mode的功能
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,typec-vbus-det;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#disable USBDP PHY0的所有相关节点，让USBDP PHY0处于未初始化状态，达到最低功耗的⽬的
&usbdp_phy0 {
        status = "disabled";
};

&usbdp_phy0_dp {
        status = "disabled";
};

&usbdp_phy0_u3 {
        status = "disabled";
};

&dp0 {
        status = "disabled";
};

&usbdrd3_0 {
        status = "okay";
}

#配置USB3.1 OTG0 Controller
#配置"phys = <&u2phy0_otg>"，即不引⽤USBDP PHY
#配置maximum-speed = "high-speed"，通知DWC3驱动将USB限制为USB2.0 only
#配置"snps,dis_u2_susphy_quirk"，关闭控制器硬件suspend usb2 phy的功能，提⾼USB通信的稳定
性
#配置"snps,usb2-lpm-disable"，关闭控制器Host mode的LPM功能，提⾼USB外设的兼容性
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        status = "okay";
```

**CN PDF p.37 · #232**

```text
        maximum-speed = "high-speed";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        usb-role-switch;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                dwc3_0_role_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};

#配置外置Type-C控制器芯⽚FUSB302
#需要根据实际的硬件设计，配置"I2C/interrupts/vbus-supply/usb_con"的属性
#需要配置usbc0_orien_sw的属性remote-endpoint = <&u2phy0_orientation_switch>
&i2c8 {
        status = "okay";
        pinctrl-names = "default";
        pinctrl-0 = <&i2c8m2_xfer>;

        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                interrupt-parent = <&gpio0>;
                interrupts = <RK_PC4 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";

                ports {
                        #address-cells = <1>;
                        #size-cells = <0>;

                        port@0 {
                                reg = <0>;
                                usbc0_role_sw: endpoint@0 {
                                        remote-endpoint = <&dwc3_0_role_switch>;
                                };
                        };
                };

                usb_con: connector {
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        ......
                        ports {
                                #address-cells = <1>;
                                #size-cells = <0>;
```

**CN PDF p.38 · #233**

```text
                                port@0 {
                                        reg = <0>;
                                        usbc0_orien_sw: endpoint {
                                                remote-endpoint =
<&u2phy0_orientation_switch>;
                                        };
                                };
                        };

                };
        };
```

**CN PDF p.38 · #235**

```text
#USB2.0 PHY0 OTG配置
#配置属性"rockchip,sel-pipe-phystatus"，表⽰选择GRF控制pipe phystatus，替代USBDP PHY的
控制
#配置属性"rockchip,dis-u2-susphy"，表⽰关闭USB2 PHY驱动动态进⼊suspend mode的功能
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#disable USBDP PHY0的所有相关节点，让USBDP PHY0处于未初始化状态，达到最低功耗的⽬的
&usbdp_phy0 {
        status = "disabled";
};

&usbdp_phy0_dp {
        status = "disabled";
};

&usbdp_phy0_u3 {
        status = "disabled";
}

#配置USB3.1 OTG0 Controller
#配置dr_mode = "peripheral"，通知DWC3驱动初始化为Device only mode
#配置"phys = <&u2phy0_otg>"，即不引⽤USBDP PHY
#配置maximum-speed = "high-speed"，通知DWC3驱动将USB限制为USB2.0 only
#配置"snps,dis_u2_susphy_quirk"，关闭控制器硬件suspend usb2 phy的功能，提⾼USB通信的稳定
性
&usbdrd_dwc3_0 {
        dr_mode = "peripheral";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
};
```

**CN PDF p.39 · #237**

```text
#USB2.0 PHY0 OTG配置
#配置属性"rockchip,sel-pipe-phystatus"，表⽰选择GRF控制pipe phystatus，替代USBDP PHY的
控制
#配置属性"rockchip,dis-u2-susphy"，表⽰关闭USB2 PHY驱动动态进⼊suspend mode的功能
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#disable USBDP PHY0的所有相关节点，让USBDP PHY0处于未初始化状态，达到最低功耗的⽬的
&usbdp_phy0 {
        status = "disabled";
};

&usbdp_phy0_dp {
        status = "disabled";
};

&usbdp_phy0_u3 {
        status = "disabled";
}

#配置USB3.1 OTG0 Controller
#配置dr_mode = "otg"
#配置"phys = <&u2phy0_otg>"，即不引⽤USBDP PHY
#配置maximum-speed = "high-speed"，通知DWC3驱动将USB限制为USB2.0 only
#配置"extcon"属性，才能⽀持⾃动切换Device/Host mode
#配置"snps,dis_u2_susphy_quirk"，关闭控制器硬件suspend usb2 phy的功能，提⾼USB通信的稳定
性
#配置"snps,usb2-lpm-disable"，关闭控制器Host mode的LPM功能，提⾼USB外设的兼容性
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        extcon = <&u2phy0>;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
};
```

**CN PDF p.39 · #240**

```text
#USB2.0 PHY3配置"phy-supply"属性，⽤于控制VBUS输出5V
&u2phy3_host {
        phy-supply = <&vcc5v0_host>;
}

#VBUS GPIO配置，在USB2.0 PHY驱动中控制该GPIO
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
```

**CN PDF p.40 · #241**

```text
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PA1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#使能USB3.1/SATA/PCIe Combo PHY
&combphy2_psu {
        status = "okay";
};

#配置USB3.1 HOST2 Controller
&usbhost3_0 {
        status = "okay";
};

&usbhost_dwc3_0 {
        dr_mode = "host";
        status = "okay";
};
```

**CN PDF p.40 · #244**

```text
#USB2.0 PHY2/3配置"phy-supply"属性，⽤于控制VBUS输出5V
&u2phy2_host {
        phy-supply = <&vcc5v0_host>;
};

&u2phy3_host {
        phy-supply = <&vcc5v0_host>;
};

#VBUS GPIO配置，在USB2.0 PHY驱动中控制该GPIO
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PB0 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
```

**CN PDF p.41 · #245**

```text
};

#USB2.0 HOST0/1 Controller
&usb_host0_ehci {
        status = "okay";
};

&usb_host0_ohci {
        status = "okay";
};

&usb_host1_ehci {
        status = "okay";
};

&usb_host1_ohci {
        status = "okay";
};
```

**CN PDF p.41 · #256**

```text
[...]
# VBUS GPIO 配置，在USB2.0 PHY驱动中控制该 GPIO
vcc5v0_otg: vcc5v0-otg {
    compatible = "regulator-fixed";
    regulator-name = "vcc5v0_otg";
    regulator-min-microvolt = <5000000>;
    regulator-max-microvolt = <5000000>;
    enable-active-high;
    gpio = <&gpio4 RK_PA7 GPIO_ACTIVE_HIGH>;
    vin-supply = <&vcc5v0_sys>;
    pinctrl-names = "default";
    pinctrl-0 = <&vcc5v0_otg_en>;
};
```

**CN PDF p.42 · #257**

```text
&pinctrl {
    usb {
        [...]
        vcc5v0_otg_en: vcc5v0-otg-en {
            rockchip,pins = <4 RK_PA7 RK_FUNC_GPIO &pcfg_pull_up>;
        };
    };
};

[...]

# 按实际设计配置 status. 如果 USB3 和 DP 都不使⽤，建议关闭 USBDP PHY0 的所有相关节点，以降
低功耗
&usbdp_phy0 {
    maximum-speed = "high-speed";
    status = "okay";
};

&usbdp_phy0_dp {
    status = "okay";
};

&usbdp_phy0_u3 {
    status = "okay";
};

&u2phy0 {
    status = "okay";
};

&u2phy0_otg {
    vbus-supply = <&vcc5v0_otg>;
    rockchip,sel-pipe-phystatus;
    rockchip,dis-u2-susphy;
    status = "okay";
};

&usbdrd_dwc3_0 {
    status = "okay";
    dr_mode = "otg";
    maximum-speed = "high-speed";
    extcon = <&u2phy0>;
    snps,dis_u2_susphy_quirk;
    snps,usb2-lpm-disable;
};
```

**CN PDF p.44 · #276**

```text
#1.Force host mode
  echo host > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-
phy@0/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-
phy@0/otg_mode
```

{% endraw %}
