---
title: 'RK3399 Guide de développement USB : contrôleurs, PHYs, circuits d''interface et DTS'
description: 'Guide de développement USB RK3399: contrôleurs, PHYs, circuits d''interface et DTS — V2.0.0'
translation_key: 166-rockchip-rk3399-usb
slug: 166-rockchip-rk3399-usb
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- Type-C
- PHY
- DTS
excerpt: 'Guide de développement USB RK3399: contrôleurs, PHYs, circuits d''interface et DTS — V2.0.0'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Contenu technique complet de Rockchip RK3399 USB V2.0.0, éditions chinoise et anglaise. Portée : RK3399, Linux 4.4+. Il s'agit d'une référence de plateforme ArmSoM, pas d'une revendication de soutien sur chaque carte. Vérifier la carte, SDK/BSP, branche du noyau, broches USB/DP, alimentation VBUS et contrôleur Type-C. Aucune validation matérielle ArmSoM n'a été effectuée; les résultats et les sorties sont des exemples sources. Le chinois utilise des chiffres originaux chinois; l'anglais, le russe et l'allemand utilisent des chiffres originaux anglais.

Aperçu de la source : ce guide explique la configuration et l'utilisation de DTS USB RK3399 dans les versions du noyau Linux. RK3399 possède deux interfaces Type-C prenant en charge USB 3.1 Gen1 et DisplayPort, ainsi que deux interfaces USB 2.0 Host. Chaque interface Type-C possède son propre contrôleur USB 3.1 Gen1 OTG prenant en charge Périphérique et Host, avec une compatibilité vers l'arrière USB2.0/1.1/1.0. Les produits peuvent les simplifier en Type-A USB 3.0/2.0 + DP, Micro USB 3.0/2.0 et autres interfaces physiques. Les pilotes Kernel supportent les conceptions matérielles communes, mais USB DTS doit correspondre au circuit réel.

> Les états de soutien et de débogage décrivent la période de document source, et non le SDK actuel. La puissance et le câblage doivent être conformes aux cotes des composants. Les commandes doivent être revues et un dispositif de test adapté; aucune n'a été exécutée ici. La source contient RK3599, RK3588 Type-C0/1, R3399, USBDeviec et powr-role orthographe/copy inconsistances. Ils restent traçables, et non une preuve de l'appui du conseil; vérifiez la MRT RK3399 et le SDK réel.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

## 1. Contrôleur USB RK3399 et PHY Introduction {#1-rk3399-usb-controller-and-phy-introduction}

RK3599 prend en charge 5 contrôleurs USB indépendants, dont 2 contrôleurs HOST USB 2.0, 2 contrôleurs OTG USB 3.1 et 1 contrôleur HOST HSIC USB 2.0. Tableau 1-1 Liste des contrôleurs USB RK3399

| Chips/Contrôleur | HÔTE USB 2.0 (EHCI&amp;OHCI) | USB 3.1 OTG (DWC3&amp;xHCI) | HSIC (EHCI) d'accueil USB 2.0 |
| --- | --- | --- | --- |
| RK3399 | 2 | 2 | 1 |

RK3399 prend en charge 5 PHYs USB, y compris: 2 PHYs USB 2.0 Combo, 2 PHYs USB 3.1/DP Combo et 1 PHY HSIC. Tableau 1-2 RK3399 Liste de support USB PHY

| Chip/PHY | Combo USB 2.0 PHY | USB3.1/DP Combo PHY | PHY HSIC |
| --- | --- | --- | --- |
| RK3399 | 2 [2 × ports] | 2 | 1 |

Remarque :

1. Dans le tableau, le nombre N indique la prise en charge des contrôleurs USB indépendants N et des PHY USB;

2. Dans le tableau, [2 × ports] indique qu'un PHY prend en charge 2 ports USB, c'est-à-dire correspondant à 2 interfaces USB;

3. Dans le tableau, « EHCI&amp;OHCI » indique que le contrôleur USB intègre un contrôleur EHCI et un contrôleur OHCI, « DWC3&amp;xHCI » indique que le contrôleur USB intègre un contrôleur DWC3 et un contrôleur xHCI;

4. Le taux de transfert de couches physiques USB 3.1 Gen1 est 5Gbps, et le taux de transfert de couches physiques USB 2.0 est 480Mbps;

5. La connexion interne des contrôleurs USB RK3399 et des PHY (à l'exclusion de HSIC), ainsi que les interfaces physiques USB correspondantes, sont montrées à la figure 1-1 ci-dessous.

![Figure technique originale 1, anglais PDF page 6](/docs/rockchip-rk3399-usb/assets/en-p006-figure-01.webp)

* Figure technique originale 1, anglais PDF page 6*

Figure 1-1 Schéma schématique des connexions USB et PHY RK3399 Remarque :

1. RK3399 peut prendre en charge jusqu'à 2 interfaces Type-C, 2 interfaces Type-A USB 2.0 et 1 interface USB 2.0 HSIC simultanément;

2. RK3399 prend en charge seulement 1 contrôleur DP, et la conception par défaut SDK relie le contrôleur DP au type- C0. Dans les applications réelles du produit, il peut être commuté en Type-C1 par logiciel, mais un seul peut être choisi.

3. Le contrôleur USB 3.1 OTG et le contrôleur DP partagent le USB3.1/DP Combo PHY, qui peut former une interface de type C entièrement fonctionnelle ou être utilisé indépendamment (par exemple, interface USB 3.1 type A commune + interface DP [2 x voies]);

4. Le USB 3.1/DP Combo PHY prend uniquement en charge USB 3.1 Gen1 et n'est pas compatible avec USB 2.0. Par conséquent, ils sont effectivement combinés avec le PHY USB 2.0 dans la conception de puces pour soutenir l'USB complète

3.1 fonction de protocole. Ces deux parties du PHY sont indépendantes dans le module matériel interne de la puce, et l'alimentation est également indépendante. Parmi eux, USB 3.1/DP Combo PHY0 est fixé pour combiner avec USB2 Combo PHY0 port0, et USB 3.1/DP Combo PHY1 est fixé pour combiner avec USB2 Combo PHY1 port0. Cette relation de combinaison se reflétera dans le DTS USB Linux;

5. Il convient de noter que les types d'interfaces prises en charge par RK3399 USB ne sont pas limités aux types d'interfaces USB de type C/A décrits à la figure 1-1, mais peuvent prendre en charge toutes les interfaces USB communes, y compris les interfaces USB 2.0/3.1 de type C, USB 2.0/3.1 de type A, Micro USB 2.0/3.1, etc. Pour des informations spécifiques, veuillez vous référer aux types d'interfaces prises en charge par USB RK3399. Pour s'adapter aux différents types de circuits USB et d'interface, le pilote USB du noyau Linux est compatible avec les logiciels, et les développeurs n'ont besoin que de configurer correctement le DTS USB Linux en fonction du circuit matériel USB du produit pour activer les fonctions d'interface USB correspondantes. Pour les méthodes de configuration USB DTS détaillées, veuillez vous référer à la configuration RK3399 USB DTS Configuration.

## 2. Types d'interfaces prises en charge par USB RK3399 {#2-rk3399-usb-supported-interface-types}

RK3399 USB peut prendre en charge les types d'interface USB communs comme le montre la figure 2-1. Lors de la conception du produit, le circuit matériel USB peut être conçu de manière flexible selon les exigences réelles du scénario d'application.

![Figure technique originale 2, anglais PDF page 7](/docs/rockchip-rk3399-usb/assets/en-p007-figure-01.webp)

* Figure technique originale 2, anglais PDF page 7*

Figure 2-1 Types d'interfaces USB pris en charge par RK3399

### 2.1 Types d'interfaces de type C {#21-type-c-interface-types}

#### 2.1.1 Interface de fonctionnement complet USB 3.1 et DP de type C {#211-type-c-usb-31--dp-full-function-interface}

Le type-C0/1 RK3588 prend en charge les fonctionnalités d'interface de type-C, comme le montre la figure 2-2 ci-dessous, avec les principales fonctionnalités prises en charge comme suit: Support pour PD Type-C (exige une puce de contrôleur de type-C externe) Support pour USB 3.1 Gen1 5Gbps support pour le mode alternatif DP

![Figure technique originale 3, anglais PDF page 8](/docs/rockchip-rk3399-usb/assets/en-p008-figure-01.webp)

* Figure technique originale 3, anglais PDF page 8*

Figure 2-2 Interface USB 3.1/DP de type C La définition de la broche pour les extrémités mâle et femelle de l'interface Type-C est présentée à la figure 2-3 ci-dessous.

![Figure technique originale 4, anglais PDF page 8](/docs/rockchip-rk3399-usb/assets/en-p008-figure-02.webp)

*Figure technique originale 4, anglais PDF page 8*

Figure 2-3 Définitions des broches pour l'interface de type C Tableau 2-1 Descriptions des broches pour l'interface de type C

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

Tableau 2-2 Relation de connexion entre RK3399 Type-C0 et Interface Type-C

| Pin de type RK3399-C0 | Pin d'interface type-C | Description de la relation |
| --- | --- | --- |
| TYPEC0_TX1P/TX1M | A2/A3 | Peut être utilisé pour USB 3.1 Tx1 ou DP Tx lane0 |
| TYPEC0_RX1P/RX1M | B11/B10 | Peut être utilisé pour USB 3.1 Rx1 ou DP Tx lane1 |
| TYPEC0_RX2P/RX2M | A11/A10 | Peut être utilisé pour USB 3.1 Rx2 ou DP Tx lane2 |
| TYPEC0_TX2P/TX2M | B2/B3 | Peut être utilisé pour USB 3.1 Tx2 ou DP Tx lane3 |
| TYPEC0_DP/DM | A6/A7, B6/B7 | Connecté à RK3399 TYPEC0_OTG_DP/DM, où A6 et B6 sont parallèles, A7 et B7 sont parallèles |
| TYPEC0_SBU1/SBU2 | A8/B8 | Connecté aux AUX de RK3399 USBDP PHY, utilisé uniquement pour le mode alternatif DP |
| TYPEC0_SBU1_DC/SBU2_DC | A8/B8 | Utilisé pour contrôler le retrait pendant la transmission DP AUX (Note : Pas besoin de se connecter à GPIO) |
| TYPEC0_CC1/CC2 | A5/B5 | Connecté à la puce externe de contrôleur Type-C (HUSB311/FUSB302), pas besoin de se connecter à CC1/CC2 de R3399 SoC |
| TYPEC0_U2VBUSDET | A4/A9/B4/B9 | Interface type-C VBUS est converti par un circuit de conversion de tension à 3V avant de se connecter à RK3399 SoC VBUSDET |

Remarque :

1. La puce CC1/CC2 de la puce RK3399 n'est pas utilisée; elle peut être laissée flottante par défaut pendant la conception du matériel;

2. Le PHY USBDP interne de la puce RK3399 peut supporter le contrôle de traction et de retrait de TYPEC0_SBU1_DC/SBU2_DC sans nécessiter de GPIO supplémentaire, qui est différent de RK3588;

3. La puce RK3399 prend en charge en interne un seul contrôleur DP, de sorte que Type-C0 et Type-C1 ne peuvent pas supporter simultanément les fonctions DP, ce qui est différent de RK3588 (RK3588 prend en charge deux contrôleurs DP indépendants);

4. Le pilote logiciel de type C RK3399 ne supporte pas le système d'alimentation constant pour TYPEC0_U2VBUSDET, par conséquent, la conception du circuit matériel doit connecter TYPEC0_U2VBUSDET à travers un circuit de conversion de tension à l'interface Type-C VBUS pour supporter le mode USB de raccordement à chaud et BC 1.2 fonctions de détection de charge, qui est différent de RK3588;

5. Les interfaces pleine fonction RK3399 et RK3588 supportent les interfaces USB&amp;DP, mais leurs relations de multiplexage de voies PHY USBDP diffèrent, comme le montre le tableau 2-3 ci-dessous. Tableau 2-3 Relations de multiplexage des voies USBDP PHY entre RK3399 et RK3588

| PHY Lane USBDP | RK3399 USB | RK3399 DP | RK3588 USB | RK3588 DP |
| --- | --- | --- | --- | --- |
| voie0 | USB3 Tx1 | DP TX0 | USB3 Rx1 | DP TX0 |
| voie1 | USB3 Rx1 | DP TX1 | USB3 Tx1 | DP TX1 |
| voie 2 | USB3 Rx2 | DP TX2 | USB3 Rx2 | DP TX2 |
| voie 3 | USB3 Tx2 | DP TX3 | USB3 Tx2 | DP TX3 |

#### 2.1.2 Interface USB et DP de type C à type A {#212-type-c-to-type-a-usb--dp-interface}

RK3399 Type-C0 peut être divisé en une interface USB 3.1 indépendante de type A et une interface DP, par exemple:

1. Type A USB 3.1 (en utilisant la voie 0/1 de l'USBDP PHY0 + DP 1.3 (en utilisant la voie 2/3 de l'USBDP PHY0);

2. Type-A USB 3.1 (en utilisant la voie 0/1 de l'USBDP PHY0 + DP à VGA (en utilisant la voie 2/3 de l'USBDP PHY0). RK3588 Type-C0 peut également être divisé en une interface USB 2.0 de type A indépendante et une interface DP (4 voies x), par exemple : Type-A USB 2.0 (sans utiliser USBDP PHY) + DP 4 x lane à HDMI2.0 (en utilisant USBDP PHY's lane0/1/2/3). Remarque:

1. Le pilote type-C du noyau SDK Linux-4.4/4.19 libéré par Rockchip ne supporte pas par défaut l'utilisation partagée d'USB et de DP. Pour les modifications logicielles, veuillez consulter Type-C pour la configuration USB &amp; DP DTS;

2. Considérant que RK3399 ne prend en charge qu'un seul contrôleur DP, Type-C0 et Type-C1 ne peuvent pas supporter simultanément les fonctionnalités DP. Par conséquent, dans la conception matérielle, il est recommandé de prioriser Type-C0 prenant en charge USB&amp;DP fonctionnalité et Type-C1 prenant en charge USB seulement, ce qui peut réduire la charge de travail du développement logiciel.

3. En théorie, RK3399 peut également prendre en charge une combinaison où Type-A USB 3.1 utilise lane2/lane3 et DP utilise lane0/lane1, mais il exige des développeurs de logiciels pour modifier la configuration du noyau DTS eux-mêmes, ce qui augmentera la charge de travail de développement. Par conséquent, à moins qu'il n'y ait des considérations particulières de conception matérielle, il est recommandé de prioriser les deux combinaisons conventionnelles fournies ci-dessus.

#### 2.1.3 Interface USB 2.0 de type C uniquement {#213-type-c-usb-20-only-interface}

Le RK3399 peut être simplifié vers une interface USB 2.0 de type C. Comme le montre la figure 2-4 : supporte la PD de type C (qui nécessite une puce externe de contrôleur de type C) supporte le transfert de données USB 2.0 480Mbps Ne supporte pas le mode DP Alternative Cette approche de conception vise principalement à simplifier la conception du circuit matériel, mais elle réduira le taux de transfert USB maximum. En même temps, pour pouvoir adapter cette interface, il faut apporter des modifications importantes au DTS USB Linux. Veuillez vous référer à la configuration USB 2.0 de type C uniquement DTS.

![Figure technique originale 5, anglais PDF page 12](/docs/rockchip-rk3399-usb/assets/en-p012-figure-01.webp)

* Figure technique originale 5, anglais PDF page 12*

Figure 2-4 Interface USB 2.0 de type C uniquement

### 2.2 Type d'interface A {#22-type-a-interface-type}

#### 2.2.1 Interface USB de type A 3.1 {#221-type-a-usb-31-interface}

Le RK3399 peut prendre en charge jusqu'à 2 interfaces USB 3.1 de type A, y compris: Type-C0 à Type-A USB 3.1 Type-C1 à Type-A USB 3.1

![Figure technique originale 6, anglais PDF page 12](/docs/rockchip-rk3399-usb/assets/en-p012-figure-02.webp)

*Figure technique originale 6, anglais PDF page 12*

Figure 2-5 Interface USB 3.1

#### 2.2.2 Interface USB 2.0 de type A {#222-type-a-usb-20-interface}

Le RK3399 peut prendre en charge jusqu'à 4 interfaces USB 2.0 de type A, y compris: Type-C0 à Type-A USB 2.0 Type-C1 à Type-A USB 2.0 USB 2.0 HOST0 USB 2.0 HOST1

![Figure technique originale 7, anglais PDF page 13](/docs/rockchip-rk3399-usb/assets/en-p013-figure-01.webp)

* Figure technique originale 7, anglais PDF page 13*

Figure 2-6 Interface USB 2.0 de type A

### 2.3 Types d'interfaces micro {#23-micro-interface-types}

#### 2.3.1 Interface Micro USB 3.1 {#231-micro-usb-31-interface}

Le type-C0/1 RK3399 peut supporter la conception de l'interface de Micro USB 3.1. Cependant, compte tenu de la plus grande surface de PCB occupée par l'interface Micro USB 3.1, elle est actuellement moins couramment utilisée dans les produits. La différence de broche entre Micro USB 3.1 et Type-A USB 3.1 est principalement l'ajout de la broche ID OTG, qui est utilisée pour la détection matérielle automatique des niveaux de tension ID et le changement automatique de logiciel de commutation du mode OTG Device/HOST. La broche OTG ID doit être connectée à la broche RK3399 TYPEC0_ID (Type_C1 correspond à TYPEC1_ID), et l'ID est tiré à l'intérieur jusqu'à un niveau de haute tension de 1.8V dans la puce, il n'est donc pas nécessaire de tirer le circuit externe.

![Figure technique originale 8, anglais PDF page 13](/docs/rockchip-rk3399-usb/assets/en-p013-figure-02.webp)

* Figure technique originale 8, anglais PDF page 13*

Figure 2-7 Interface micro USB 3.1

#### 2.3.2 Interface Micro USB 2.0 {#232-micro-usb-20-interface}

Le type-C0 RK3399 peut supporter la conception de l'interface de Micro USB 2.0. Cette approche de conception vise principalement à simplifier la conception du circuit matériel, mais elle réduira le taux de transfert USB maximal. La différence de broche entre Micro USB 2.0 et Type-A USB 2.0 est principalement l'ajout de la broche ID OTG, qui est utilisée pour la détection matérielle automatique des niveaux de tension ID et la commutation entre le mode OTG Device/HOST. La broche OTG ID doit être connectée à la broche RK3399 TYPEC0_ID. L'ID est déjà tiré à un niveau de haute tension de 1.8V internement dans la puce, il n'est donc pas nécessaire de tirer le circuit externe.

![Figure technique originale 9, anglais PDF page 14](/docs/rockchip-rk3399-usb/assets/en-p014-figure-01.webp)

* Figure technique originale 9, anglais PDF page 14*

Figure 2-8 Interface Micro USB 2.0

## 3. Notes d'utilisation USB de type C RK3399 {#3-rk3399-type-c-usb-usage-notes}

1. RK3399 Type-C USB 3.1 Séparer en USB 2.0 Port et USB 3.1 Notes d'utilisation du port Les caractéristiques du contrôleur USB 3.1 RK3399 comprennent : (1) Les fonctions de périphérique et d'hôte ne supportent pas l'utilisation simultanée ; (2) En mode hôte, le port hôte USB 2.0 et le port hôte USB 3.1 peuvent être utilisés indépendamment et simultanément ; (3) En mode périphérique, le périphérique USB 2.0 et le périphérique USB 3.1 ne peuvent pas fonctionner simultanément. Basé sur les caractéristiques de conception ci-dessus du contrôleur USB 3.1, dans les applications de produit, s'il est clair qu'après avoir divisé USB 3.1, il n'y a que les exigences d'application Host et aucune exigence d'application de périphérique, il est adapté à diviser et utiliser. Sinon, il est recommandé de ne pas diviser le port USB 2.0 et le port USB 3.1 de USB 3.1 pour éviter les restrictions sur la fonctionnalité du périphérique.

2. RK3399 Type-C USB 3.1 &amp; DP Séparer en interface indépendante Notes d'utilisation Le type-C RK3399 peut être divisé en une interface USB 3.1 indépendante de type A et une interface DP, avec les scénarios d'application principaux incluant: les voies USB 3.1 + DP 2 x et les voies USB 2.0 + DP 4 x. La solution logicielle SDK libérée par la plateforme Rockchip ne supporte pas pleinement la manière de diviser l'utilisation de &amp; DP USB. Pour des notes d'utilisation spécifiques, veuillez consulter la section Type-C à Type-A USB&amp;DP DTS Configuration.

3. RK3399 TYPEC0_U2VBUSDET Notes de conception matérielle TYPEC0_U2VBUSDET est utilisé pour les scénarios de périphériques USB pour détecter la connexion et la déconnexion des périphériques USB. Les notes de conception pour TYPEC0_USB20_VBUSDET sont les suivantes : (1) Pour supporter la fonction de téléchargement du firmware USB de Maskrom RK3399, il est nécessaire de s'assurer que TYPEC0_U2VBUSDET est tiré haut par défaut lorsque le système est alimenté et ne peut pas être laissé flottant; (2) La plage de haute tension de la puce RK3399 entrée en bout TYPEC0_U2VBUSDET est [1.4V ~ 3.3V]; (3) Le logiciel (y compris: Linux-4.4/4.19/5.10) ne supporte pas encore la solution d'interface Type-C où TYPEC0_U2VBUSDET est constamment alimenté (déploiement fixe). Il est donc nécessaire que dans la conception matérielle, un circuit de conversion de tension soit utilisé pour connecter TYPEC0_U2VBUSDET à la broche VBUS de l'interface Type-C. Si TYPEC0_U2VBUSDET est constamment alimenté, il causera des anomalies dans la fonction de branchement à chaud du périphérique USB et la détection de charge BC 1.2.

4. RK3399 Notes d'utilisation de l'interface double type-C RK3399 Les contrôleurs USB de type C0/1 prennent en charge la fonctionnalité USB 3.1 OTG et sont rétrocompatibles avec USB 2.0/1.1/1.0. Cependant, en raison des limites du cadre USB Gadget du noyau, un seul contrôleur USB est pris en charge comme fonctionnalité de périphérique, de sorte que le SDK par défaut pour Type-C0 prenant en charge le mode OTG, tandis que Type-C1 prend en charge uniquement le mode hôte. Dans les applications pratiques: (1) Le téléchargement de micrologiciels prend en charge uniquement l'utilisation de l'interface Type-C0 et ne peut pas être modifié; (2) ADB par défaut à l'utilisation de Type-C0. Si vous souhaitez changer à l'aide de Type-C1, veuillez vous référer à la section Méthode pour supporter le mode OTG pour Type-C1; (3) En théorie, la fonctionnalité OTG USB de type-C peut être supportée. Cependant, la plateforme Rockchip n'a pas encore pris en charge une solution logicielle pour le changement dynamique du mode de périphérique entre OTG0 /1. Il est donc recommandé de fixer l'utilisation du type-C0 ou du type-C1 comme mode de périphérique dans les produits. Si un produit doit supporter un système OTG de type C double, les développeurs doivent mettre en œuvre cette fonctionnalité. L'idée générale est : la couche d'application obtient le mode USB type-C0/C1 du noyau en temps réel, puis configure dynamiquement les nœuds du noyau en fonction du mode USB : /config/ usb_gadget /g1/UDC (la fonction est de lier le pilote USB Gadget et le pilote de contrôleur USB Type-C correspondant).

## 4. Configuration des DTS USB RK3399 {#4-rk3399-usb-dts-configuration}

La configuration USB DTS RK3399 comprend à la fois la configuration du contrôleur USB de niveau puce/DTSI de PHY et la configuration DTS de niveau de carte. La configuration de niveau puce gère principalement les ressources et attributs communs du contrôleur USB et PHY, y compris: reg, horloge, réinitialisation, grf, interruptions, et attributs spécifiques au contrôleur. La configuration de la carte configure principalement le contrôle VBUS, les puces de contrôleur Type-C (comme : FUSB302), et les attributs spéciaux liés au circuit matériel.

### 4.1 Configuration DTSI de niveau de puce USB {#41-usb-chip-level-dtsi-configuration}

Les nœuds principaux liés au contrôleur USB et au PHY dans le fichier RK3399 DTSI sont affichés dans le tableau ci-dessous, puisque la configuration du noeud USB DTSI concerne les ressources et attributs communs du contrôleur USB et PHY, les développeurs sont invités à ne pas les modifier. Tableau 4-1 Correspondance entre les interfaces USB RK3399 et les nœuds DTS USB

| Nom de l'interface USB (Schematic) | Nœud DTS de contrôleur USB | Nœud USB PHY DTS |
| --- | --- | --- |
| TYPEC0 | usbdrd3_0 usbdrd_dwc3_0 | u2phy0_otg tcphy0_usb3 |
| TYPEC1 | usbdrd3_1 usbdrd_dwc3_1 | u2phy1_otg tcphy1_usb3 |
| USB20_HOST0 | usb_host0_ehci usb_host0_ohci | u2phy0_host |
| USB20_HOST1 | usb_host1_ehci usb_host1_ohci | u2phy1_host |

Les nœuds DTSI de contrôleur USB sont les suivants (en utilisant le noyau Linux-4.19 comme exemple) arch/arm64/boot/dts/rockchip/rk3399.dtsi

```text
/* USB3.1 OTG0 DWC3 Controller, support USB3.1/2.0/1.1/1.0 */
usbdrd3_0: usb@fe800000 {
        compatible = "rockchip,rk3399-dwc3";
        ......
        usbdrd_dwc3_0: usb@fe800000 {
                compatible = "snps,dwc3";
                ......
                dr_mode = "otg"; /* Type-C0 defaults to OTG mode */
                phys = <&u2phy0_otg>, <&tcphy0_usb3>;  /* Configure USB2.0 and USB3.1 PHY
properties */
                phy-names = "usb2-phy", "usb3-phy";
                ......
        };
};

/* USB3.1 OTG1 DWC3 Controller, support USB3.1/2.0/1.1/1.0 */
usbdrd3_1: usb@fe900000 {
        compatible = "rockchip,rk3399-dwc3";
        ......
        usbdrd_dwc3_1: usb@fe900000 {
                compatible = "snps,dwc3";
                ......
                dr_mode = "host"; /* Type-C1 defaults to Host mode */
                phys = <&u2phy1_otg>, <&tcphy1_usb3>; /* Configure USB2.0 and USB3.1 PHY
properties */
                phy-names = "usb2-phy", "usb3-phy";
                ......
        };
};

/* USB2.0 HOST0 EHCI Controller, support USB2.0 only */
usb_host0_ehci: usb@fe380000 {
        compatible = "generic-ehci";
        ......
        phys = <&u2phy0_host>;
        ......
};

/* USB2.0 Host0 OHCI Controller, support USB1.1/1.0*/
usb_host0_ohci: usb@fe3a0000 {
        compatible = "generic-ohci";
        ......
        phys = <&u2phy0_host>;
        ......
};

/* USB2.0 HOST1 EHCI Controller, support USB2.0 only */
usb_host1_ehci: usb@fe3c0000 {
        compatible = "generic-ehci";
        ......
        phys = <&u2phy1_host>;
        ......
};

/* USB2.0 HOST1 OHCI Controller, support USB1.1/1.0 */
usb_host1_ohci: usb@fe3e0000 {
        compatible = "generic-ohci";
        ......
        phys = <&u2phy1_host>;
        ....
};
```

Les nœuds USB PHY DTSI sont les suivants (en utilisant le noyau Linux-4.19 comme exemple) arch/arm64/boot/dts/rockchip/rk3399.dtsi

```text
/* USB2.0 Combo PHY0/1 */
grf: syscon@ff770000 {
        compatible = "rockchip,rk3399-grf", "syscon", "simple-mfd";
        ......
        u2phy0: usb2-phy@e450 {
                compatible = "rockchip,rk3399-usb2phy";
                ......
                u2phy0_host: host-port { /* For USB2.0 HOST0 */
                        #phy-cells = <0>;
                        ......
                };

                u2phy0_otg: otg-port { /* For Type-C0 OTG's USB2 port */
                        #phy-cells = <0>;
                        ......
                };
        };

        u2phy1: usb2-phy@e460 {
                compatible = "rockchip,rk3399-usb2phy";
                ......
                u2phy1_host: host-port { /* For USB2.0 HOST1 */
                        #phy-cells = <0>;
                        ......
                };

                u2phy1_otg: otg-port { /* For Type-C1 OTG's USB2 port */
                        #phy-cells = <0>;
                        ......
                };
        };
};

/* USB3.1/DP Combo PHY0 */
tcphy0: phy@ff7c0000 {
        compatible = "rockchip,rk3399-typec-phy";
        ......
        tcphy0_dp: dp-port { /* For Type-C0's Display function */
                #phy-cells = <0>;
        };

        tcphy0_usb3: usb3-port { /* For Type-C0's USB3.1 function */
                #phy-cells = <0>;
        };
};

/* USB3.1/DP Combo PHY1 */
tcphy1: phy@ff800000 {
        compatible = "rockchip,rk3399-typec-phy";
        ......
        tcphy1_dp: dp-port {  /* For Type-C1's Display function */
                #phy-cells = <0>;
        };

        tcphy1_usb3: usb3-port { /* For Type-C1's USB3.1 function */
                #phy-cells = <0>;
        };
};
```

Remarque :

1. Les PHY USB et les contrôleurs USB ont une correspondance unique et doivent être configurés en paires. Pour la relation de connexion interne entre les PHY USB et les contrôleurs sur la puce, veuillez vous référer à RK3399 USB Controller et PHY Introduction. Dans les nœuds DTSI, le PHY USB correspondant est associé à la propriété "phys" du noeud de contrôleur USB;

2. À partir de Linux-4.19, le pilote de contrôleur USB DWC3 a subi des mises à niveau importantes, de sorte que la configuration de niveau puce du contrôleur DWC3 varie selon les versions du noyau, principalement reflétées dans: Dans le noyau Linux-4.4 rk3399.dtsi, l'attribut "power-domains" et l'attribut "resets" de DWC3 sont placés dans le nœud parent du contrôleur DWC3 usbdrd3_x, tandis que dans les versions Linux-4.19 et plus récentes du noyau, ces deux attributs sont déplacés dans le noeud enfant du contrôleur DWC3 usbdrd_dwc3_x (pour la plupart des développeurs d'applications USB, ce changement peut être ignoré);

3. Le SDK publié par la plateforme Rockchip est utilisé par défaut en mode Type-C0 en mode OTG, prenant en charge la commutation dynamique entre les modes Device/Host, tandis que le Type-C1 est limité au mode Host. Si votre produit nécessite l'utilisation du mode Type-C1 en mode OTG, comme la nécessité de prendre en charge la fonctionnalité ADB du périphérique USB Type-C1, veuillez consulter les sections RK3399 Notes d'utilisation USB Type-C et Méthode pour prendre en charge le mode OTG sur le type-C1 pour une compréhension détaillée des restrictions d'utilisation et des méthodes de modification logicielle.

### 4.2 Configuration DTS USB 3.1/DP à fonction intégrale du type C {#42-type-c-usb-31dp-full-function-dts-configuration}

Les interfaces pleine fonction USB 3.1/DP de type C nécessitent une coopération avec une puce externe de contrôleur Type-C pour réaliser des fonctions telles que la détection d'orientation, PD (Power Delivery), le changement de rôle USB et le mode DP Alternate. Pour prendre en charge différentes puces de contrôleur Type-C, les nœuds DTS pertinents de la puce de contrôleur Type-C doivent être correctement configurés. Le SDK Linux-4.4/Linux-4.19 n'est pas compatible avec le logiciel standard TCPM et le protocole TCPCI, il ne peut donc supporter que FUSB302. Les dernières versions du noyau Linux-4.19 et plus ont déjà pris en charge le cadre logiciel standard TCPM et le protocole TCPCI, de sorte qu'ils peuvent supporter plus de puces de contrôleur Type-C conçues sur la base du standard TCPCI (comme : HUSB311). Différentes versions du noyau ont différentes méthodes de configuration DTS pour les puces de contrôleur Type-C. Voici les méthodes de configuration DTS des principaux puces de contrôleur Type-C adaptées sur la plateforme Rockchip, FUSB302 et HUSB311, dans différentes versions du noyau Linux.

#### 4.2.1 Configuration DTS de type C USB 3.1 et DP à caractéristiques complètes [FUSB302] {#421-linux-44-type-c-usb-31--dp-full-feature-dts-configuration-fusb302}

Prise en exemple de l'interface Type-C0 de RK3399 IND EVB: arch/arm64/boot/dts/rockchip/rk3399-evb-ind.dtsi

```text
&i2c4 {
        fusb0: fusb30x@22 { /* Configure FUSB302 chip hardware information */
                compatible = "fairchild,fusb302";
                reg = <0x22>;
                pinctrl-names = "default";
                pinctrl-0 = <&fusb0_int>;
                int-n-gpios = <&gpio1 2 GPIO_ACTIVE_HIGH>;
                vbus-5v-gpios = <&gpio1 18 GPIO_ACTIVE_HIGH>;
                status = "okay";
        };
};

&tcphy0 { /* Enable Type-C0 USB3.1 PHY */
        extcon = <&fusb0>; /* Configure extcon property for receiving Type-C notifier from
FUSB302 driver */
        status = "okay";
};

&u2phy0 { /* Enable Type-C0 USB2.0 PHY */
        status = "okay";
        extcon = <&fusb0>; /* Configure extcon property for receiving Type-C DRD notifier
from FUSB302 driver */
        u2phy0_otg: otg-port {
                status = "okay";
        };
};

&usbdrd3_0 { /* Enable USB3 controller parent node */
        status = "okay";
        extcon = <&fusb0>; /* Configure extcon property for receiving Type-C DRD notifier
from FUSB302 driver */
};

&usbdrd_dwc3_0 { /* Enable USB3 controller child node */
        status = "okay";
};

&pinctrl {
    fusb30x { /* Configure interrupt and vbus gpio pinctrl for FUSB302 driver */
                fusb0_int: fusb0-int {
                        rockchip,pins = <1 2 RK_FUNC_GPIO &pcfg_pull_up>,
                                        <1 18 RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };
};
```

#### 4.2.2 Configuration DTS à fonction intégrale de type C USB 3.1 et DP Linux-4.19 [FUSB302] {#422-linux-419-type-c-usb-31--dp-full-function-dts-configurationfusb302}

La configuration DTS Linux-4.19 pour Type-C [FUSB302] est essentiellement la même que Linux-4.4, la seule différence étant l'emplacement de la référence d'attribut "extcon" pour le nœud de contrôleur DWC3.

```text
&usbdrd3_0 {
        status = "okay";
};

&usbdrd_dwc3_0 {
        status = "okay";
        extcon = <&fusb0>; /* In Linux-4.19, the extcon attribute is placed within the DWC3
sub-node */
};
```

#### 4.2.3 Configuration DTS à fonction intégrale du type C USB 3.1 &DP Linux-4.19[HUSB311] {#423-linux-419-type-c-usb-31dp-full-function-dts-configurationhusb311}

Le dernier noyau Linux-4.19 peut prendre en charge à la fois HUSB311 et ET7303, deux puces de contrôleur Type-C. Considérant que HUSB311 et ET7303 ont la même adresse de périphérique I2C de 4E, les configurations DTS sont essentiellement les mêmes, avec seulement le nom du noeud et l'attribut "compatible" devant être modifié. Par conséquent, cette section utilisera HUSB311 comme exemple d'explication. Recommandations de conception matérielle : Le FUSB302 sur le RK3399 EVB IND peut être remplacé directement par HUSB311. Notes de modification logicielle : Les deux puces HUSB311 et ET7303 sont basées sur le cadre du pilote Type-C du noyau TCCM, ce qui exige que Linux-4.19 soit synchronisé avec le dernier code de développement-4.19. Si le code du noyau complet n'est pas synchronisé, il faut au moins synchroniser les répertoires suivants :

```text
kernel/include/linux/usb
kernel/drivers/usb/typec
kernel/drivers/usb/dwc3
```

De plus, les correctifs suivants doivent être mis à jour manuellement:

```text
0001-usb-typec-tcpm-add-vdm-retry-mechanism.patch
0002-arm64-dts-rockchip-rk3399-ind-support-type-c-port-co.patch
0003-arm64-rockchip_defconfig-enable-tcpm-and-husb311-and.patch
```

Veuillez télécharger les documents de référence complets: "RK3399_Linux-4.19_TypeC-HUSB311-ET7303-Reference Design" pour modification. Lien de téléchargement: https://redmine.rockchip.com.cn/documents/113 Prise en compte de l'adaptation Type-C0 de HUSB311 sur le RK3399 IND EVB comme exemple: arch/arm64/boot/dts/rockchip/rk3399-evb-ind.dtsi

```text
/* Include header files */
#include "dt-bindings/usb/pd.h"

/* Optional configuration for hardware schemes where vbus is controlled by gpio */
vcc_otg_vbus: otg-vbus-regulator {
        compatible = "regulator-fixed";
        gpio = <&gpio1 RK_PC2 GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&otg_vbus_drv>;
        regulator-name = "vcc_otg_vbus";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
};

&i2c4 {
        /* For et7303, modify to usbc0: et7303@4e */
        usbc0: husb311@4e {
                /* For et7303, compatible = "etek,et7303" */
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                /* Interrupt gpio configuration, please modify according to the schematic
design */
                interrupt-parent = <&gpio1>;
                interrupts = <2 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&husb311_int>;
                /*
                 * Vbus configuration
                 * If vbus is controlled by gpio, then vbus-supply = <&vcc_otg_vbus>
configuration is needed;
                 * If vbus is output by RK817/RK818/bq25700/other charge ic, then no vbus-
supply = <&vcc_otg_vbus> configuration is needed;
                 */
                vbus-supply = <&vcc_otg_vbus>;
                status = "okay";

                usb_con: connector {
                        data-role = "dual";
                        power-role = "dual";
                        try-power-role = "sink";
                        /*
                         * source-pdos: PDO_FIXED(voltage(mV), current(mA),
PDO_FIXED_USB_COMM)
                         * When the motherboard acts as Source, the list of voltage/current
that the motherboard vbus can output, for RK platforms, use default values
                         */
                        source-pdos = <PDO_FIXED(5000, 2000, PDO_FIXED_USB_COMM)>;
                        /*
                         * sink-pdos: <PDO_FIXED(voltage(mV), current(mA),
PDO_FIXED_USB_COMM)>
                         * When the motherboard acts as Sink, the list of voltage/current
that the motherboard can support.
                         * If there is a PD fast-charging requirement, sink-pdos
configuration depends on the maximum voltage/current of the charger ic input and the
motherboard's capacity
                         * If the voltage is too high, it may burn the motherboard, please
communicate with the hardware engineer for this detail.
                         * Below is the configuration for the maximum charging
voltage(20v)/current(3A) supported by the motherboard, please modify appropriately according
to the hardware design and actual requirements.
                         * For example, if the motherboard only supports a maximum charging
voltage(12v)/current(3A), 15v/3A and 20V/3A must be removed.
                         */
                        sink-pdos = <PDO_FIXED(5000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(9000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(12000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(15000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(20000, 3000, PDO_FIXED_USB_COMM)>;
                         /* If there is no PD fast-charging requirement, sink-pdos
configuration can be as follows. */
                        sink-pdos = <PDO_FIXED(5000, 2000, PDO_FIXED_USB_COMM)>;
                        /* Charging power(op-sink-microwatt) = max_vol(mV) * max_cur(mA),
use default */
                        op-sink-microwatt = <10000000>;

                        /* RK3399 platform needs to configure dp altmodes, default
configuration is okay */
                        altmodes {
                                #address-cells = <1>;
                                #size-cells = <0>;

                                altmode@0 {
                                        reg = <0>;
                                        svid = <0xff01>;
                                        vdo = <0xffffffff>;
                                };
                        };
                };
        };
};

&pinctrl {
        husb311 {
                husb311_int: husb311-int {
                        rockchip,pins = <1 RK_PA2 RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };

        usb {
                otg_vbus_drv: otg-vbus-drv {
                        /* Optional, if there is no vcc_otg_vbus, this configuration is not
needed */
                        rockchip,pins = <1 RK_PC2 RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};

&cdn_dp {
        status = "okay";
        extcon = <&husb0>;
        phys = <&tcphy0_dp>;
};

bq25700: bq25700@6b {
        compatible = "ti,bq25703";
        reg = <0x6b>;
        extcon = <&husb0>;
        ......
};

&tcphy0 {
        extcon = <&husb0>;
        status = "okay";
};
&u2phy0 {
        status = "okay";
        extcon = <&husb0>;
};

&usbdrd_dwc3_0 {
        status = "okay";
        extcon = <&husb0>;
};
```

USB VBUS contrôlé par RK817/RK818/bq25700 et autres instructions de configuration du DTS

```text
/* rk818 */
rk818: pmic@1c {
        extcon = <&usbc0>;
};

/* rk817 */
rk817: pmic@20 {
        charger {
                extcon = <&usbc0>;
        };
};

/* bq25700 */
bq25700: bq25700@09 {
        extcon = <&usbc0>;
};
```

#### 4.2.4 Configuration DTS Linux-5.10 USB 3.1 et DP de type C [FUSB302] {#424-linux-510-type-c-usb-31--dp-full-function-dts-configuration-fusb302}

Le pilote Type-C Linux-5.10 utilise le cadre standard TCPM, qui diffère significativement de Linux-

4.19 et versions antérieures du noyau. Le pilote Type-C Linux-5.10 utilise le mécanisme de rappel à distance et d'enregistrement, remplaçant le mécanisme extcon précédent. Par conséquent, dans la configuration DTS liée à Linux-5.10 Type-C, la propriété "extcon" n'est plus requise. Il convient également de noter que la fonctionnalité DP de l'interface Type-C dans Linux-5.10 RK3399 n'est pas encore terminée. Par conséquent, la configuration du nœud dp_altmode n'a pas été ajoutée dans le noeud tcphy0 et le noeud usb_con de Linux-5.10. Prendre l'interface Type-C0 de la RK3399 IND EVB comme exemple: arch/arm64/boot/dts/rockchip/rk3399-evb-ind.dtsi

```text
/* Configure VBUS gpio regulator for Type-C USB Host mode VBUS 5V output control */
vbus_typec: vbus-typec-regulator {
        compatible = "regulator-fixed";
        enable-active-high;
        gpio = <&gpio1 18 GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_typec0_en>;
        regulator-name = "vbus_typec";
        vin-supply = <&vcc5v0_sys>;
};

/* Configure FUSB302 chip hardware information */
&i2c4 {
        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                interrupt-parent = <&gpio1>;
                interrupts = <RK_PA2 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus_typec>;
                status = "okay";

                ports {
                        #address-cells = <1>;
                        #size-cells = <0>;
                        /* Used to associate USB controller for USB role switching
functionality */
                        port@0 {
                                reg = <0>;
                                usbc0_role_sw: endpoint@0 {
                                        remote-endpoint = <&dwc3_0_role_switch>;
                                };
                        };
                };

                usb_con: connector { /* Used to describe PD protocol related information */
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        try-power-role = "sink";
                        op-sink-microwatt = <1000000>;
                        sink-pdos =
                                <PDO_FIXED(5000, 2500, PDO_FIXED_USB_COMM)>;
                        source-pdos =
                                <PDO_FIXED(5000, 1500, PDO_FIXED_USB_COMM)>;

                        ports {
                                #address-cells = <1>;
                                #size-cells = <0>;
                                /* Used to associate Type-C PHY for orientation switching
functionality */
                                port@0 {
                                        reg = <0>;
                                        usbc0_orien_sw: endpoint {
                                                remote-endpoint =
<&tcphy0_orientation_switch>;
                                        };
                                };
                                /* TODO Associate Type-C PHY for dp_altmode functionality */
                        };
                };
        };
};

/* Enable Type-C0 USB3.1 PHY */
&tcphy0 {
        status = "okay";
        orientation-switch; /* Used to enable Type-C PHY driver to register orientation
switch callback function */
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                tcphy0_orientation_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_orien_sw>; /* Associate FUSB302 for
orientation switching functionality */
                };
        };
};

/* Enable Type-C0 USB2.0 PHY */
&u2phy0 {
        status = "okay";

        u2phy0_otg: otg-port {
                status = "okay";
        };
};

/* Enable USB3 controller parent node */
&usbdrd3_0 {
        status = "okay";
};

/* Enable USB3 controller child node */
&usbdrd_dwc3_0 {
        status = "okay";
        usb-role-switch; /* Used to enable DWC3 driver to register USB Role Switch callback
function */
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                dwc3_0_role_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_role_sw>; /* Associate FUSB302 for USB
role switching functionality */
                };
        };
};
&pinctrl {
        usb-typec {
                usbc0_int: usbc0-int { /* Configure FUSB302 driver interrupt gpio pinctrl */
                        rockchip,pins = <1 RK_PA2 RK_FUNC_GPIO &pcfg_pull_up>;
                };

                vcc5v0_typec0_en: vcc5v0-typec0-en { /* Configure FUSB302 driver VBUS gpio
pinctrl */
                        rockchip,pins =
                                <1 RK_PC2 RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};
```

#### 4.2.5 Configuration DTS à fonction complète de type C USB 3.1 et DP [HUSB311] {#425-linux-510-type-c-usb-31--dp-full-function-dts-configurationhusb311}

Remplacer la puce FUSB302 par la puce HUSB311 en apportant des modifications simples sur la base de la configuration DTS à fonction complète de &amp; USB 3.1 de type C Linux-5.10 [FUSB302]. Voir les modifications :

```text
// Configure the external Type-C controller chip HUSB311
&i2c2 {
        usbc0: husb311@4e {
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                ......
        };
};
```

### 4.3 Configuration USB et DP DTS pour type-C à type-A {#43-usb--dp-dts-configuration-for-type-c-to-type-a}

La solution de conception matérielle pour les systèmes USB de type C à type A &amp; DP possède les caractéristiques suivantes : Type-C est divisé en deux interfaces indépendantes : USB et DP ; supporte les voies USB 3.1 + DP 2 x ; supporte les voies USB 2.0 + DP 4 x ; Ceci peut être détaillé en deux schémas d'implémentation différents, qui sont :

1. Configuration DTS DP USB 3.1 &amp; pour le type-C à type-A

2. USB 2.0 &amp; DP DTS Configuration pour Type-C à Type-A Note : Le noyau SDK Linux-4.4/4.19 de RK3399 libéré par Rockchip ne supporte pas la méthode par défaut de fractionnement de l'utilisation USB et DP, et nécessite l'ajout manuel d'un pilote spécial / extcon/extcon-pd- virtual.c . Le rôle de ce pilote est de remplacer le pilote de puce de contrôleur Type-C, en envoyant des notifications au pilote de PHY Type-C, au pilote de contrôleur DP et au pilote de contrôleur USB. Si vous avez cette exigence de fonctionnalité, veuillez soumettre l'exigence à la plateforme Redmine de Rockchip.

Le noyau SDK Linux-5.10 de RK3399 sorti par Rockchip ne supporte pas encore la division de l'utilisation USB et DP, et il est prévu de ne plus adopter la méthode d'ajout de pilotes spéciaux. La caractéristique est en cours de développement. L'adresse de téléchargement pour la conception de référence de RK3399 TypeC à USB2.0 + DP 4xlanes matériel et logiciel: https://redmine.rockchip.com.cn/documents/113

#### 4.3.1 Configuration USB 3.1 et DP DTS pour le type-C à type-A {#431-usb-31--dp-dts-configuration-for-type-c-to-type-a}

Cette solution prend en charge la norme USB 3.1 de type A (en utilisant la voie0/1 de la norme PHY du type C) + DP 1.3 (en utilisant la voie2/3 de la norme PHY du type C). Linux-4.4/4.19 Configuration de référence DTS pour les systèmes USB de type C0 à type A 3.1 DTS DP &amp; :

```text
/* Configure virtual pd driver to send notifications to Type-C PHY driver and DP driver */
vpd0:virtual-pd0{
        compatible = "linux,extcon-pd-virtual";
        pinctrl-names = "default";
        pinctrl-0 = <&vpd0_int>;
        dp-det-gpios = <&gpio4 25 GPIO_ACTIVE_LOW>; /* Configure DP hot-plug detection GPIO
*/
        hdmi-5v-gpios = <&gpio4 29 GPIO_ACTIVE_LOW>; /* Configure HDMI 5V control GPIO */

        /* 0: positive, 1: negative*/
        vpd,init-flip = <0>;
        /* 0: u2, 1: u3*/
        vpd,init-ss = <1>;
        /* 0: dfp, 1: ufp, 2: dp, 3: dp&ufp */
        vpd,init-mode = <3>;
        status = "okay";
};

&pinctrl {
        vpd {
                vpd0_int: vpd0-int { /* Configure GPIO pinctrl */
                        rockchip,pins =
                                <4 25 RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };
};

/* Enable DP controller */
&cdn_dp {
        status = "okay";
        extcon = <&vpd0>; /* Configure extcon property to receive notifications from virtual
PD driver */
        dp_vop_sel = <1>;
};

/* Enable Type-C0 PHY */
&tcphy0 {
        extcon = <&vpd0>; /* Configure extcon property to receive notifications from virtual
PD driver */
        status = "okay";
};

/* Enable USB2 PHY */
&u2phy0 {
        status = "okay";
        /* No need to configure extcon property here */

        u2phy0_otg: otg-port {
                status = "okay";
        };
};

/* Enable USB controller parent node */
&usbdrd3_0 {
        extcon = <&u2phy0>;  /* extcon is optional, only used for Linux-4.4 and Micro
interface. If using Type-A interface, no need to configure, see Note1 */
        status = "okay";
};

/* Enable USB controller child node */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* Configure as otg mode */
        phys = <&u2phy0_otg>, <&tcphy0_usb3>; /* Must configure U2 and U3 PHY */
        phy-names = "usb2-phy", "usb3-phy";
        extcon = <&u2phy0>;  /* extcon is only used for Linux-4.19 */
        status = "okay";
};
```

#### 4.3.2 Configuration DTS USB 2.0 et DP de type C à type A {#432-type-c-to-type-a-usb-20--dp-dts-configuration}

Cette solution prend en charge les voies USB 2.0 de type A (sans utiliser de PHY de type C) + DP 4 vers HDMI2.0 (en utilisant la voie 0/1/2/3 de PHY de type C). Linux-4.4/4.19 Type-C0 à Type-A USB 2.0 &amp; DP DTS Configuration de référence:

```text
/* Configure a virtual pd driver to send notifications to the Type-C PHY driver and DP
driver */
vpd0:virtual-pd0{
        compatible = "linux,extcon-pd-virtual";
        pinctrl-names = "default";
        pinctrl-0 = <&vpd0_int>;
        dp-det-gpios = <&gpio4 25 GPIO_ACTIVE_LOW>; /* Configure DP hot-plug detection GPIO
*/
        hdmi-5v-gpios = <&gpio4 28 GPIO_ACTIVE_LOW>; /* Configure HDMI 5V control GPIO */

        /* 0: positive, 1: negative*/
        vpd,init-flip = <0>;
        /* 0: u2, 1: u3*/
        vpd,init-ss = <0>;
        /* 0: dfp, 1: ufp, 2: dp, 3: dp&ufp */
        vpd,init-mode = <2>;
        status = "okay";
};

&pinctrl {
        vpd {
                vpd0_int: vpd0-int { /* Configure GPIO pinctrl */
                        rockchip,pins =
                                <4 25 RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };
};

/* Enable DP controller */
&cdn_dp {
        status = "okay";
        extcon = <&vpd0>; /* Configure extcon property for receiving notifications from the
virtual PD driver */
        dp_vop_sel = <1>;
};

/* Enable Type-C0 PHY */
&tcphy0 {
        extcon = <&vpd0>; /* Configure extcon property for receiving notifications from the
virtual PD driver */
        status = "okay";
};

/* Enable USB2 PHY */
&u2phy0 {
        status = "okay";
        /* No need to configure extcon property here */

        u2phy0_otg: otg-port {
                status = "okay";
        };
};

/* Enable USB controller parent node */
&usbdrd3_0 {
        extcon = <&u2phy0>;  /* extcon is optional, only used for Linux-4.4 and Micro
interface. If using Type-A interface, no configuration is needed, see Note1 */
        status = "okay";
};

/* Enable USB controller child node */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* Configure as otg mode */
        maximum-speed = "high-speed"; /* Configure to support high-speed */
        phys = <&u2phy0_otg>, <&tcphy0_usb3>; /* Must configure U2 and U3 PHY */
        phy-names = "usb2-phy", "usb3-phy";
        extcon = <&u2phy0>;  /* extcon is only used for Linux-4.19 */
        status = "okay";
};
```

Note1: Si vous utilisez une interface Type-A, après les démarrages du système, la couche d'application doit configurer le contrôleur USB pour fonctionner en mode périphérique ou en mode hôte à travers le nœud de commutation en mode OTG fourni par le noyau. Pour les méthodes de configuration, reportez-vous à la commande de commutateur de mode USB OTG RK3399.

### 4.4 Configuration DTS pour type C à type A uniquement avec USB {#44-usb-only-dts-configuration-for-type-c-to-type-a}

Le système de conception matérielle pour USB seul Type-C à Type-A a les caractéristiques suivantes: supporte uniquement la fonctionnalité USB3.1/2.0, ne supporte pas la fonctionnalité DP; ne supporte pas le passage automatique au mode OTG, mais prend en charge le passage à un mode OTG par un logiciel; n'a pas besoin d'une puce externe de contrôleur type-C; Plus précisément, il peut être détaillé en quatre différents schémas d'implémentation, qui sont:

1. Configuration DTS USB 3.1 OTG pour le type-C à type-A

2. USB 3.1 Configuration DTS pour le type-C à type-A

3. Configuration USB 2.0 OTG DTS pour Type-C à Type-A

4. Configuration DTS USB 2.0 pour le type C à type A

#### 4.4.1 Configuration DTS du type C à celui du type A USB 3.1 OTG {#441-type-c-to-type-a-usb-31-otg-dts-configuration}

La solution Type-C to Type-A USB 3.1 OTG est généralement appliquée à l'USB Type-C0 sur la plate-forme RK3399, prenant en charge la fonctionnalité Type-A USB 3.1 OTG mais pas la fonctionnalité DP. Après les démarrages du système, le contrôleur USB par défaut en mode OTG ou en mode Device et ne peut pas changer automatiquement entre les modes Device/Host. Si la conception nécessite que l'USB soit par défaut à la fonctionnalité Host après le démarrage, la couche d'application doit mettre activement le contrôleur USB en mode Host à travers l'interface fournie par le noyau. Pour les méthodes de commutation du mode OTG par le logiciel, veuillez vous référer à la section RK3399 USB OTG Mode Commutation Commande. Recommandations de conception matérielle : VBUS peut être conçu pour être constamment alimenté ou contrôlé par GPIO/PMIC, se référer à la section USB Host VBUS Control Method, et les trois alimentations de type C doivent être correctement activées. Linux-4.4 Configuration du logiciel DTS Remarques : Ne pas configurer la puce de contrôleur Type-C (par exemple FUSB302/HUSB311), car Type-A USB 3.1 n'exige pas de puce externe ; Dans le noyau Linux-4.4, ne pas configurer les nœuds tcphy et u2phy, ou le noeud parent de contrôleur USB usbdrd3 avec la propriété extcon ; La propriété "dr_mode" du contrôleur USB dans le noyau Linux-4.4 doit être configurée comme "otg";

Dans le noyau Linux-4.4 u2phy0_otg noeud, configurer la propriété "vbus-fourniture" (optionnel, utilisé pour OTG comme sortie en mode hôte) 5V ); Linux-4.19 Configuration du logiciel DTS Notes: Ne pas configurer la puce de contrôleur Type-C (par exemple, FUSB302/HUSB311 ) noeud, car Type-A USB 3.1 ne nécessite pas de puce externe; Dans le noyau Linux-4.19, ne configurez pas la propriété "extcon" pour les nœuds tcphy et u2phy; Dans le sous-noeud du contrôleur USB du noyau Linux-4.19 usbdrd_dwc3_0 , ajouter la propriété "extcon" pour supporter le changement de logiciel du mode OTG; dr_mode "La propriété du contrôleur USB dans le noyau Linux-4.19 doit être configurée comme "otg"; Dans le noyau Linux-4.19 u2phy0_otg noeud, configurer la propriété "vbus-fourniture" (optionnel, utilisé pour OTG comme sortie en mode hôte) 5V ); Linux-5.10 Configuration du logiciel DTS Notes: Ne pas configurer la puce de contrôleur Type-C (par exemple, FUSB302/HUSB311 ) noeud, car Type-A USB 3.1 ne nécessite pas de puce externe; Dans le noyau Linux-5.10, ne configurez pas le "switch d'orientation" et ses propriétés connexes pour le nœud tcphy; Dans le sous-noeud du contrôleur USB du noyau Linux-5.10 usbdrd_dwc3_0 , ne configurez pas le "usb-role-switch" et ses propriétés connexes, mais ajoutez la propriété "extcon" ; La " dr_mode "La propriété du contrôleur USB dans le noyau Linux-5.10 doit être configurée comme "otg"; Dans le noyau Linux-5.10 u2phy0_otg noeud, configurer la "vbus-fourniture" (optionnel, utilisé pour OTG comme sortie en mode Host) 5V ); Prise en exemple de USB Type-C0 configuré comme mode Type-C à Type-A USB 3.1 OTG (USB VBUS contrôlé par GPIO3_PC6)

```text
/* Configure VBUS gpio regulator for OTG USB Host mode control of VBUS 5V output */
vcc_otg_vbus: otg-vbus-regulator {
                compatible = "regulator-fixed";
                gpio = <&gpio3 RK_PC6 GPIO_ACTIVE_HIGH>;
                pinctrl-names = "default";
                pinctrl-0 = <&otg_vbus_drv>;
                regulator-name = "vcc_otg_vbus";
                regulator-min-microvolt = <5000000>;
                regulator-max-microvolt = <5000000>;
                enable-active-high;
};

&pinctrl {
        usb {
                otg_vbus_drv: otg-vbus-drv { /* Configure VBUS gpio pinctrl */
                        rockchip,pins = <3 RK_PC6 RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};

/* Enable Type-C0 USB3.1 PHY */
&tcphy0 {
        /* Do not configure extcon property, and do not configure orientation-switch and its
related properties */
        status = "okay";
};

/* Enable Type-C0 USB2.0 PHY */
&u2phy0 {
        /* Do not configure extcon property */
        status = "okay";

        u2phy0_otg: otg-port {
                vbus-supply = <&vcc_otg_vbus>; /* Optional configuration, used for PHY
driver control of OTG VBUS output 5V */
                status = "okay";
        };
};

/* Enable Type-C0 USB3.1 controller parent node */
&usbdrd3_0 {
        /* Do not configure parent node's extcon property */
        status = "okay";
};

/* Enable Type-C0 USB3.1 controller subnode */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* Used to support OTG device/host mode switching */
        extcon = <&u2phy0>; /* Optional configuration, only used for Linux-4.19/5.10 to
support software switching of OTG mode */
        status = "okay";
};
```

Remarque : Le VBUS GPIO est une configuration optionnelle. La plate-forme RK3399 peut supporter une conception matérielle où VBUS est constamment alimenté (c.-à-d. VBUS reste élevé après les bottes du système). Pour un schéma à alimentation continue, la propriété « vbus-fourniture » du nœud u2phy0_otg n'a pas besoin d'être configurée, mais la propriété « rockchip,vbus-always-on » doit être ajoutée; sinon, il peut y avoir des problèmes avec USB ADB ne se connecte pas correctement. En prenant comme exemple l'USB de type C0, la configuration DTS est la suivante (si c'est l'USB de type C1, le nœud u2phy1_otg correspondant doit être modifié):

```text
&u2phy0_otg {
        rockchip,vbus-always-on;
};
```

#### 4.4.2 Type-C à Type-A USB 3.1 Hôte uniquement la configuration DTS {#442-type-c-to-type-a-usb-31-host-only-dts-configuration}

La solution Type-C to Type-A USB 3.1 Host est largement appliquée sur la USB Type-C1 de la plate-forme RK3399. Par exemple, l'USB Type-C1 de la plateforme RK3399 IND EVB est conçu par défaut comme une interface USB 3.1 hôte. Recommandations de conception matérielle : Le VBUS 5V USB correspondant peut être une alimentation constante ou contrôlée par GPIO, et il est nécessaire que les trois alimentations du type C1 soient correctement activées pour supporter la fonction USB 3.1 Super-vitesse. Linux-4.4/4.19 Configuration du logiciel DTS Remarques : Ne pas configurer les nœuds de la puce de contrôleur Type-C (par exemple FUSB302/HUSB311), car Type-A USB 3.1 n'exige pas de puce externe ; Ne pas configurer l'attribut extcon pour les nœuds tcphy et u2phy, et le noeud parent du contrôleur USB usbdrd3 dans le noyau Linux-4.4/4.19 ; L'attribut "dr_mode" du contrôleur USB dans le noyau Linux-4.4/4.19 doit être configuré comme "hôte"; Dans le nœud u2phy du noyau Linux-4.4/4.19, configurer l'attribut "phy-fourniture" (optionnel, utilisé pour contrôler la sortie USB VBUS 5V); Linux-5.10 Configuration logicielle DTS Remarques: Ne pas configurer les nœuds de la puce de contrôleur Type-C (par exemple, FUSB302/HUSB311), car l'USB 3.1 de type A ne nécessite pas de puce externe; Ne pas configurer le "interrupteur d'orientation" et ses attributs connexes pour le nœud tcphy du noyau Linux-5.10; Ne pas configurer le "switch de rôle-usb" et ses attributs connexes, ni l'attribut "extcon" pour le noeud de contrôleur USB pour enfant usbdrd_dwc3_0 dans le noyau Linux-5.10; L'attribut "dr_mode" du contrôleur USB dans le noyau Linux-5.10 doit être configuré comme "hôte"; Dans le nœud u2phy du noyau Linux-5.10, configurer l'attribut "phy-fourniture" (optionnel, utilisé pour contrôler la sortie USB VBUS 5V); Prise en charge de la configuration de l'interface USB 3.1 Type-C1 à Type-A de la plate-forme RK3399 IND EVB comme exemple : arch/arm64/boot/dts/rockchip/rk3399-evb-ind.dtsi

```text
/* Enable Type-C1 USB3.1 PHY */
&tcphy1 {
        /* Do not configure extcon attribute */
        status = "okay";
};

/* Enable Type-C1 USB2.0 PHY */
&u2phy1 {
        status = "okay";
        /* Do not configure extcon attribute */

        u2phy1_otg: otg-port {
                status = "okay";
                /* phy-supply attribute is optional */
        };
};

/* Enable Type-C0 USB3.1 controller parent node */
&usbdrd3_1 {
        status = "okay";
};

/* Enable Type-C0 USB3.1 controller child node */
&usbdrd_dwc3_1 {
        dr_mode = "host"; /* Configure dr_mode as host, indicating support only for Host
only mode */
        status = "okay";
        /* Do not configure extcon attribute, nor usb-role-switch and its related attributes
*/
};
```

#### 4.4.3 Configuration du DTS USB 2.0 OTG de type C à type A {#443-type-c-to-type-a-usb-20-otg-dts-configuration}

La solution OTG Type-C to Type-A USB 2.0 est généralement appliquée à l'USB Type-C0 sur la plate-forme RK3399, qui peut être considérée comme une version simplifiée de l'OTG Type-C to Type-A USB 3.1, prenant en charge uniquement la fonctionnalité OTG Type-A USB 2.0. Après les démarrages du système, le contrôleur USB par défaut en mode OTG ou en mode Device et ne peut pas changer automatiquement entre les modes Device/Host. Si la conception nécessite que l'USB soit par défaut à la fonctionnalité Host après le démarrage, la couche d'application doit mettre activement le contrôleur USB en mode Host à travers l'interface fournie par le noyau. Pour le changement de logiciel du mode OTG, veuillez vous référer à la section RK3399 USB OTG Mode Commuting Command. Recommandations de conception du matériel : VBUS peut être conçu pour être constamment alimenté ou contrôlé par GPIO/PMIC, se référer à la section USB Host VBUS Méthode de contrôle, et les trois alimentations de type C doivent être désactivées pour réduire la consommation d'énergie du type C PHY. Pour la configuration logicielle de DTS, veuillez consulter Type-C à Type-A USB 3.1 OTG DTS Configuration, et en outre porter une attention particulière à:

1. Désactive le nœud tcphy;

2. Le nœud de contrôleur USB doit configurer la propriété "dr_mode", la propriété "vitesse maximale" et la propriété "phys". Prise en compte de la configuration USB Type-C0 comme exemple pour Type-C à Type-A USB 2.0 OTG (USB VBUS commandé par GPIO3_PC6):

```text
/* Configure VBUS gpio regulator for OTG USB Host mode control of VBUS 5V output */
vcc_otg_vbus: otg-vbus-regulator {
                compatible = "regulator-fixed";
                gpio = <&gpio3 RK_PC6 GPIO_ACTIVE_HIGH>;
                pinctrl-names = "default";
                pinctrl-0 = <&otg_vbus_drv>;
                regulator-name = "vcc_otg_vbus";
                regulator-min-microvolt = <5000000>;
                regulator-max-microvolt = <5000000>;
                enable-active-high;
};

&pinctrl {
        usb {
                otg_vbus_drv: otg-vbus-drv { /* Configure VBUS gpio pinctrl */
                        rockchip,pins = <3 RK_PC6 RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};

/* Disable Type-C0 USB3.1 PHY */
&tcphy0 {
        status = "disabled";
};

/* Enable Type-C0 USB2.0 PHY */
&u2phy0 {
        /* Do not configure extcon properties */
        status = "okay";

        u2phy0_otg: otg-port {
                vbus-supply = <&vcc_otg_vbus>; /* Optional configuration for PHY driver
control of OTG VBUS output 5V */
                status = "okay";
        };
};

/* Enable Type-C0 USB3.1 controller parent node */
&usbdrd3_0 {
        /* Do not configure parent node's extcon properties */
        status = "okay";
};

/* Enable Type-C0 USB3.1 controller child node */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* For supporting OTG device/host mode switching */
        maximum-speed = “high-speed”; /* maximum-speed property configured as high-speed */
        phys = <&u2phy0_otg>; /* phys property only references USB2 PHY node */
        phy-names = "usb2-phy";
        extcon = <&u2phy0>; /* Optional configuration, only used for Linux-4.19/5.10 support
software switching OTG mode */
        status = "okay";
};
```

#### 4.4.4 Configuration DTS USB 2.0 pour le type C à type A {#444-usb-20-host-only-dts-configuration-for-type-c-to-type-a}

La solution USB 2.0 Host-only pour Type-C à Type-A a la caractéristique qu'après avoir entré dans le système, il ne prend en charge que la fonctionnalité Host et ne supporte pas la fonctionnalité de périphérique, mais il peut supporter le firmware flashing. Étant donné que dans les produits réels, au moins la fonctionnalité ADB périphérique USB est généralement nécessaire, ce schéma est moins couramment utilisé dans les produits réels. Recommandations de conception matérielle : L'USB VBUS 5V peut être une alimentation constante ou contrôlée par GPIO, et les trois alimentations du type C doivent être désactivées pour réduire la consommation d'énergie du type C PHY. Veuillez consulter la configuration DTS USB 3.1 OTG pour les types C à A pour les aspects de configuration du logiciel et accorder une attention particulière à:

1. Désactive le nœud tcphy;

2. Le nœud de contrôleur USB doit configurer la propriété "dr_mode", la propriété "vitesse maximale" et la propriété "phys"; Prendre la configuration USB Type-C0 comme exemple pour Type-C à Type-A USB 2.0 Hôte seulement (avec USB VBUS conçu comme une alimentation constante):

```text
/* Disable Type-C0 USB3.1 PHY */
&tcphy0 {
        status = "disabled";
};

/* Enable Type-C0 USB2.0 PHY */
&u2phy0 {
        /* Do not configure the extcon property */
        status = "okay";

        u2phy0_otg: otg-port {
                /* The vbus-supply property is an optional configuration, not needed for
constant VBUS supply designs */
                status = "okay";
        };
};

/* Enable the parent node of Type-C0 USB3.1 controller */
&usbdrd3_0 {
        /* Do not configure the extcon property of the parent node */
        status = "okay";
};

/* Enable the child node of Type-C0 USB3.1 controller */
&usbdrd_dwc3_0 {
        dr_mode = "host"; /* Used to support OTG device/host mode switching */
        maximum-speed = “high-speed”; /* Configure the maximum-speed property as high-speed
*/
        phys = <&u2phy0_otg>; /* The phys property only references the USB2 PHY node */
        phy-names = "usb2-phy";
        /* The extcon property does not need to be configured, as OTG mode switching
functionality is not required */
        status = "okay";
};
```

### 4.5 Configuration DTS de type C à micro USB {#45-type-c-to-micro-usb-dts-configuration}

#### 4.5.1 Configuration DTS en mode type C à micro USB 3.1 OTG {#451-type-c-to-micro-usb-31-otg-mode-dts-configuration}

Micro USB 3.1 interfaces peuvent supporter matériel détection automatique de câbles OTG et le logiciel commutation automatique entre les appareils OTG / mode hôte, sans la nécessité d'une puce externe de contrôleur de type C. Par conséquent, par rapport aux interfaces Type-C, le coût de conception matérielle des interfaces Micro USB 3.1 est plus faible. Cependant, en raison de la taille physique plus grande des interfaces Micro USB 3.1 que celle du Type-C, elles ne sont pas propices à la conception de la plupart des dispositifs embarqués, d'où leur utilisation limitée dans les produits réels. Recommandations de conception matérielle : Le VBUS USB correspondant 5V est contrôlé par GPIO ; RK3399 TYPEC0_ID est connecté à la broche ID de l'interface Micro USB 3.1 pour détecter les changements dans la tension de la broche ID et changer les modes OTG. La configuration DTS en mode Type-C à Micro USB 3.1 OTG est essentiellement la même que celle en mode Type-C à Type-A USB

3.1 Configuration DTS OTG, avec trois principales différences:

1. Pour le noyau Linux-4.4 USB node parent de contrôleur usbdrd3, la propriété extcon doit être configurée comme suit:

```text
/* Enable Type-C0 USB3.1 controller parent node */
&usbdrd3_0 {
        extcon = <&u2phy0>; /* Only used for Linux-4.4 OTG mode switching */
        status = "okay";
};

/* Enable Type-C0 USB3.1 controller child node */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* Used to support OTG device/host mode */
        status = "okay";
};
```

2. Pour le noyau Linux-4.19/5.10 de contrôleur USB enfant usbdrd_dwc3, la propriété extcon doit être configurée comme suit:

```text
/* Enable Type-C0 USB3.1 controller parent node */
&usbdrd3_0 {
        status = "okay";
};

/* Enable Type-C0 USB3.1 controller child node */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* Used to support OTG device/host mode */
        extcon = <&u2phy0>; /* Only used for Linux-4.19/5.10 OTG mode switching */
        status = "okay";
};
```

3. Dans le nœud u2phy0_otg, la propriété « vbus-fourniture » est une option requise, utilisée pour contrôler le changement de VBUS 5V.

#### 4.5.2 Configuration DTS en mode type C à micro USB 2.0 OTG {#452-type-c-to-micro-usb-20-otg-mode-dts-configuration}

L'interface Micro USB 2.0 peut supporter la détection automatique matérielle des câbles OTG et la commutation automatique du logiciel entre les modes de périphérique OTG/hôte, sans avoir besoin d'une puce externe de contrôleur Type-C. Par conséquent, par rapport à l'interface Type-C, le coût de conception matérielle de l'interface Micro USB 2.0 est plus faible, mais le taux maximum ne prend en charge que USB 2.0 480Mbps. Recommandations de conception matérielle : L'USB VBUS 5V est contrôlé par GPIO ; RK3399 TYPEC0_ID est connecté à la broche d'identification de l'interface Micro USB 2.0 pour détecter les changements de tension de la broche d'identification et de commutation des modes OTG ; Les trois alimentations de type-C doivent être désactivées pour réduire la consommation d'énergie du PHY Type-C. La configuration DTS pour le mode OTG Type-C à Micro USB 2.0 est essentiellement la même que Type-C à Type-A USB

2.0 Configuration DTS OTG, avec trois principales différences:

1. Pour le noyau Linux-4.4 de contrôleur USB parent node usbdrd3, la propriété extcon doit être configurée, comme indiqué ci-dessous:

```text
/* Enable Type-C0 USB3.1 controller parent node */
&usbdrd3_0 {
        extcon = <&u2phy0>; /* Only used for Linux-4.4 OTG mode switching */
        status = "okay";
};

/* Enable Type-C0 USB3.1 controller child node */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* For supporting OTG device/host mode switching */
        maximum-speed = “high-speed”; /* The maximum-speed property is configured as
high-speed */
        phys = <&u2phy0_otg>; /* The phys property only references the USB2 PHY node
*/
        phy-names = "usb2-phy";
        status = "okay";
};
```

2. Pour le noyau Linux-4.19/5.10 de contrôleur USB enfant noeud usbdrd_dwc3, la propriété extcon doit être

configurés, comme indiqué ci-dessous:

```text
/* Enable Type-C0 USB3.1 controller parent node */
&usbdrd3_0 {
        status = "okay";
};

/* Enable Type-C0 USB3.1 controller child node */
&usbdrd_dwc3_0 {
        dr_mode = "otg"; /* For supporting OTG device/host mode switching */
        maximum-speed = “high-speed”; /* The maximum-speed property is configured as
high-speed */
        phys = <&u2phy0_otg>; /* The phys property only references the USB2 PHY node
*/
        phy-names = "usb2-phy";
        extcon = <&u2phy0>; /* Only used for Linux-4.19/5.10 OTG mode switching */
        status = "okay";
};
```

3. Dans le nœud u2phy0_otg, la propriété « vbus-fourniture » est une option requise pour contrôler l'activation/arrêt de VBUS 5V.

### 4.6 Configuration DTS d'hôte USB 2.0 de type A {#46-type-a-usb-20-host-dts-configuration}

Le RK3399 prend en charge deux interfaces d'accueil USB2.0, correspondant aux contrôleurs EHCI&amp;OHCI USB2.0. Par rapport aux différentes solutions de conception matérielle pour les interfaces Type-C, l'interface USB2.0 Host n'a généralement qu'une seule solution de conception, à savoir l'interface Type-A USB2.0 Host et sa configuration DTS correspondante, y compris la configuration DTS du contrôleur et la configuration PHY DTS. Dans les schémas réels, les développeurs doivent uniquement se référer à la conception du circuit matériel et à la section de configuration DTSI de niveau Chip USB Tableau 4-1 pour activer les nœuds de contrôleur USB2.0 correspondants et les nœuds PHY, et configurer correctement l'attribut "phy-Supply" des nœuds PHY. Cet attribut est utilisé pour le contrôle du pilote PHY de la sortie VBUS 5V. Les plateformes Rockchip prennent en charge plusieurs méthodes de contrôle VBUS, veuillez vous référer à la section Méthodes de contrôle VBUS USB Host. Les configurations DTS d'hôte USB 2.0 de type A sont les mêmes pour différentes versions du noyau. Prise en exemple de l'interface USB20_HOST0 de la RK3399 IND EVB: arch/arm64/boot/dts/rockchip/rk3399-evb-ind.dtsi

```text
rk809: pmic@20 {
        ....
        regulators {
                vcc5v0_usb: SWITCH_REG1 { /* Configure USB VBUS regulator */
                        regulator-always-on;
                        regulator-boot-on;
                        regulator-name = "vcc5v0_usb";
                        regulator-state-mem {
                                regulator-on-in-suspend;
                        };
                };
        };
};

&usb_host0_ehci { /* Enable USB2.0 EHCI Controller, supporting USB2.0 only */
        status = "okay";
};

&usb_host0_ohci { /* Enable USB2.0 OHCI Controller, supporting USB1.1/1.0 */
        status = "okay";
};

&u2phy0 {
        status = "okay";

        u2phy0_host: host-port {
                phy-supply = <&vcc5v0_usb>; /* Used for PHY driver control of USB VBUS
output 5V */
                status = "okay";
        };
};
```

Note : L'attribut "phy-Supply" est utilisé pour le contrôle du pilote de PHY des régulateurs USB VBUS activés/arrêts, et non pour le contrôle de l'alimentation du PHY lui-même.

## 5. RK3399 USB 3.1 Forçage vers USB 2.0 {#5-rk3399-usb-31-forcing-to-usb-20}

Cette fonctionnalité se réfère à la capacité de forcer USB à fonctionner à des vitesses USB 2.0 lorsqu'il est connecté avec USB 3.0 Tx/Rx. Ce scénario d'application est généralement utilisé lorsque des problèmes de conception matérielle causent un dysfonctionnement d'USB 3.0 ou dans des scénarios spécifiques où la fonctionnalité USB 3.0 doit être désactivée, avec seulement le support USB 2.0 requis. Comme ce n'est pas une fonctionnalité standard, le pilote SDK ne la supporte pas par défaut. Rockchip publie cette fonctionnalité sous la forme d'un patch séparé pour les clients ayant de telles exigences. Si vous avez besoin de cette fonctionnalité, veuillez soumettre votre demande à la plateforme Redmine de Rockchip.

## 6. Commandes de commutation USB en mode OTG RK3399 {#6-rk3399-usb-otg-mode-switching-commands}

Le SDK RK3399 prend en charge le passage de l'OTG USB au mode Host ou au mode périphérique par des méthodes logicielles, quel que soit le niveau d'identification OTG du circuit matériel USB ou de l'interface Type-C. Linux-4.4 Commandes de commutation de mode OTG USB Ancienne méthode d'utilisation de l'interface :

```text
#1.Force host mode
  echo host > /sys/kernel/debug/usb@fe800000/rk_usb_force_mode
#2.Force peripheral mode
  echo peripheral > /sys/kernel/debug/usb@fe800000/rk_usb_force_mode
```

Nouvelle méthode d'utilisation de l'interface :

```text
#1.Force host mode
  echo host > /sys/devices/platform/usb0/dwc3_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/usb0/dwc3_mode
```

Linux-4.19/5.10 Commandes de commutation de mode OTG USB (Legacy)

```text
#1.Force host mode
  echo host > /sys/devices/platform/ff770000.syscon/ff770000.syscon:usb2-phy@e450/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/ff770000.syscon/ff770000.syscon:usb2-phy@e450/otg_mode
```

Linux-5.10 Kernel Nouvelle commande de commutation

```text
#1.Force host mode
  echo host > /sys/kernel/debug/usb/fe800000.usb/mode
#2.Force peripheral mode
  echo device > /sys/kernel/debug/usb/fe800000.usb/mode
```

Remarque :

1. Les commandes de commutation en mode OTG ne s'appliquent qu'au contrôleur USB RK3399 Type-C0. Si les développeurs doivent utiliser Type-C1 comme OTG (non recommandé), remplacez simplement le nom du noeud USB dans la commande de commutation par le nœud USB correspondant pour Type-C1;

2. La nouvelle commande de commutation ajoutée dans le noyau Linux-5.10 peut résoudre les limites d'utilisation des anciennes commandes de commutation (dépendance de la configuration correcte du DTS USB et applicabilité uniquement aux conceptions de circuits matériels qui ne sont pas des interfaces Type-C).

## 7. Considérations de configuration des DTS USB RK3399 {#7-rk3399-usb-dts-configuration-considerations}

### 7.1 Différences dans la configuration DTS USB 3.0 entre Linux-4.4 et {#71-differences-in-usb-30-dts-configuration-between-linux-44-and}

Linux-4.19

Le pilote de contrôleur USB DWC3 dans Linux-4.19 a subi des mises à niveau importantes par rapport à Linux-4.4, ce qui a entraîné des modifications à la configuration DTS correspondante pour USB DWC3. Les principales différences entre DWC3 DTS dans Linux-4.4 et Linux-4.19 sont les suivantes:

1. Les propriétés "power-domains", "resets" et "extcon" de DWC3 ont des emplacements de référence différents. Dans le noyau Linux-4.4, ces trois propriétés sont placées dans le nœud parent du contrôleur DWC3 (usbdrd3), tandis que dans le noyau Linux-4.19, ces trois propriétés ont été déplacées vers le noeud enfant du contrôleur DWC3 (usbdrd_dwc3);

2. Lors de la configuration du DTS USB Type-C vers Type-A, le noyau Linux-4.19 nécessite l'ajout de la configuration de propriété "extcon" dans le nœud enfant du contrôleur USB (usbdrd_dwc3) pour supporter le changement de logiciel du mode OTG, ce qui n'est pas une exigence dans le noyau Linux-4.4.

### 7.2 Différences dans les configurations DTS de type C entre Linux-5.10 {#72-differences-in-type-c-dts-configurations-between-linux-510}

et les noyaux précédents

Le pilote Type-C de Linux-5.10 adopte un tout nouveau cadre TCPM, ce qui entraîne des différences significatives entre les pilotes de contrôleurs et les noyaux précédents. Par conséquent, les configurations DTS sont également différentes. TCPM communique avec USB PHY/Controller en utilisant un mécanisme de rappel, contrairement à la communication extcon dans les noyaux précédents. Les principales différences dans les configurations des DTS sont les suivantes:

1. Les puces de contrôleur de type C (par exemple FUSB302) ont ajouté un sous-noeud de ports pour associer avec usb-role-switch;

2. Les puces de contrôleur de type C (p. ex. FUSB302) ont ajouté un sous-noeud de connecteur pour décrire les informations relatives au rapport de données de type C, au rapport de puissance, aux pdos de puits, aux pdos sources et aux modes alt. Pour plus de détails, veuillez consulter Linux-5.10 Type-C USB 3.1&amp;DP Configuration DTS à fonction complète[FUSB302].

### 7.3 Attributs importants de DTS USB Linux {#73-important-attributes-of-linux-usb-dts}

1. L'attribut "usb-role-switch" pour les contrôleurs USB est utilisé uniquement pour les interfaces standard Type-C (avec une puce de contrôleur PD) et doit être utilisé en conjonction avec dr_mode = "otg". Si la propriété dr_mode est configurée comme "hôte", l'attribut "usb-role-switch" doit également être supprimé, sinon il peut causer des fonctionnalités DP anormales;

2. Les propriétés "vbus-fourniture" et "phy-fourniture" de USB2 PHY sont toutes deux utilisées pour contrôler la sortie VBUS de 5V, mais elles ont des usages différents. "vbus-fourniture" est utilisé pour le port OTG, supportant le changement dynamique de VBUS. "phy-fourniture" est utilisé pour le port USB2 HOST, et VBUS 5V est toujours allumé après que le système se soit activé;

3. L'une des principales fonctions de l'attribut "extcon" est de changer dynamiquement le mode OTG. Le Linux...

4.19 le noyau nécessite l'ajout de la configuration de l'attribut "extcon" dans le sous-node du contrôleur USB (usbdrd_dwc3) pour supporter le changement de logiciel du mode OTG;

4. Lorsque USB3.1 est forcé à USB2.0, les deux attributs de contrôleur USB suivants doivent être ajoutés:

```text
"snps,usb2-lpm-disable"   /* Compatible with USB drives that do not support U2 LPM */
"snps,dis_u2_susphy_quirk" /* Disable the USB controller's automatic suspend of usb2
phy functionality */
```

### 7.4 Méthode de support du mode OTG sur le type C1 {#74-method-for-supporting-otg-mode-on-type-c1}

Dans la section RK3399 Type-C USB Notes d'utilisation, il a été mentionné que du fait du noyau USB Gadget cadre de pilote ne prenant en charge qu'un contrôleur USB comme fonction de périphérique, le SDK RK3399 est configuré par défaut pour utiliser Type-C0 en mode OTG pour prendre en charge les fonctions périphériques USB, tandis que Type-C1 prend en charge uniquement le mode hôte. Dans les produits réels, Type-C1 peut être configuré en mode OTG pour supporter les fonctions périphériques USB en fonction des exigences de l'application. Remarque:

1. Dans la conception matérielle, TYPEC1_U2VBUSDET doit être connecté à la broche VBUS de l'interface USB; sinon, la fonction de périphérique OTG1 ne peut pas être utilisée correctement;

2. Le téléchargement de micrologiciels utilise toujours l'interface Type-C0 et ne peut être modifié;

3. Les solutions OTG USB dual Type-C ne sont pas encore prises en charge. Par conséquent, si vous souhaitez prendre en charge le mode Type-C1 OTG, veuillez également configurer l'attribut "dr_mode" du nœud de contrôleur USB correspondant pour Type-C0 à "hôte". Linux-4.4/4.19 Méthode de modification des DTS de type C1 OTG :

```text
&usbdrd_dwc3_0 {
        status = "okay";
        dr_mode = "host";  /* Configure Type-C0 USB controller as host mode */
        extcon = <&fusb1>; /* Note: The extcon property should be configured according to
the actual hardware circuit design */
};

&usbdrd_dwc3_1 {
        status = "okay";
        dr_mode = "otg";  /* Configure Type-C1 USB controller as OTG mode */
        extcon = <&fusb1>; /* Note: The extcon property should be configured according to
the actual hardware circuit design */
};
```

Linux-5.10 Type-C1 OTG Méthode de modification des DTS :

```text
&usbdrd_dwc3_0 {
        status = "okay";
        /delete-property/ usb-role-switch; /* The usb-role-switch property needs to be
deleted, otherwise it will cause DP anomalies */
        dr_mode = "host";  /* Configure Type-C0 USB controller as host mode */
};

&usbdrd_dwc3_1 {
        status = "okay";
        dr_mode = "otg";  /* Configure Type-C1 USB controller as OTG mode */
        usb-role-switch;  /* Configure Type-C related properties */
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                dwc3_1_role_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc1_role_sw>;
                };
        };
};
```

## 8. Méthodes de contrôle pour USB Host VBUS {#8-control-methods-for-usb-host-vbus}

La conception du circuit matériel pour l'alimentation USB VBUS sur la plate-forme RK3399 comprend principalement trois schémas:

1. Utilisation de GPIO pour contrôler la puce de régulateur d'alimentation pour produire la tension d'alimentation VBUS 5V; La commande VBUS GPIO est une solution commune pour les plateformes Rockchip et peut être utilisée pour les interfaces USB de type C, les interfaces USB de type A, les interfaces Micro USB, etc. Les différentes interfaces correspondent à différents schémas de configuration DTS, comme indiqué ci-dessous : (1) Pour la configuration VBUS GPIO DTS des interfaces USB de type C, veuillez vous référer à la configuration DTS de type C USB 3.1/DP Full-Function; (2) Pour la configuration DTS de VBUS GPIO de type A des interfaces USB, veuillez vous référer à la configuration DTS de type C de type A USB seulement; (3) Pour la configuration DTS de VBUS GPIO de micro-interfaces USB, Veuillez consulter la configuration DTS Type-C à Micro USB;

2. Utilisation du PICM (comme RK817/RK818) pour produire la tension d'alimentation VBUS 5V; (1) Si le PICM utilisé est RK8xx (sauf RK809), DTS n'a pas besoin de configurer les attributs VBUS. Si configuré, il peut conduire à une alimentation électrique anormale VBUS. Dans ce schéma, le pilote enverra des notifications EXTCON_USB_VBUS_EN au pilote PICM pour contrôler l'alimentation du VBUS. (2) Si le PICM utilise des puces d'autres fournisseurs, veuillez consulter l'implémentation du pilote dans drivers/power/rk818_charger.c pour recevoir la logique de notification EXTCON_USB_VBUS_EN. (3) Si le PICM utilise RK809, puisque ce PICM n'a que la fonction d'alimentation de sortie du VBUS 5V et aucune fonction de recharge, il n'est pas adapté pour utiliser la méthode d'envoi des notifications EXTCON_USB_VBUS_EN. Il devrait plutôt être configuré comme l'alimentation en vbus du nœud USB2 PHY, avec le commutateur USB2 PHY qui contrôle le commutateur RK809 VBUS. La configuration de référence est la suivante:

```text
rk809: pmic@20 {
        regulators {
                vcc5v0_host: SWITCH_REG1 {
                        regulator-name = "vcc5v0_host";
                };
        };
};
&u2phy {
        status = "okay";
        u2phy_host: host-port {
                status = "okay";
        };
        u2phy_otg: otg-port {
                vbus-supply = <&vcc5v0_host>;
                status = "okay";
        };
};
```

3. Après avoir allumé, le matériel produit directement la tension d'alimentation Vbus 5V sans avoir besoin de contrôle logiciel, généralement utilisé pour les interfaces USB Host.

## 9. Liste de support des puces de contrôleur de type C {#9-type-c-controller-chip-support-list}

Tableau 9-1 Liste de soutien des puces de contrôleur de type C

| Modèle de puce de contrôleur de type C | Linux-4.4 | Linux-4.19 | Linux-5.10 | Descriptif |
| --- | --- | --- | --- | --- |
| FUSB302 | Pris en charge | Pris en charge | Pris en charge | Le plus couramment utilisé sur la plate-forme RK |
| ET7301B | Pris en charge | Pris en charge | Pris en charge | Entièrement compatible avec le matériel et les logiciels de FUSB302note1 |
| ET7303 | Non pris en charge | Pris en charge | Pris en charge | Matériel compatible avec FUSB302, pilote logiciel très similaire à RT1711note2 |
| HUSB311 | Non pris en charge | Pris en charge | Pris en charge | Recommandé pour une utilisation prioritaire Matériel compatible avec FUSB302, mais le pilote logiciel n'est pas compatiblenote3 |
| RT1711H | Non pris en charge | Pris en charge | Pris en charge | Matériel compatible avec FUSB302, pilote logiciel très similaire à ET7303note4 |
| ANX7411 | Non pris en charge | Non pris en charge | Sous débogage | Adaptation RK3588 en cours |
| WUSB3801 | SDK Non supporté, utilisé dans certains projets | Non pris en charge | Non pris en charge | Mécanisme de communication à fil unique personnalisé, taux d'erreur élevé, incapable d'assurer une communication stable. |

Note 1. Linux-4.4 ne supporte pas le cadre logiciel TCPM, il ne peut donc supporter que FUSB302/ET7301B. Les deux peuvent être directement remplacés sans modifier le matériel ou les logiciels;

Linux-4.19/5.10 prend en charge le cadre logiciel et le protocole TCPCI, théoriquement compatibles avec toutes les puces de contrôleur Type-C conçues sur la base de la norme TCPCI (par exemple ET7303/HUSB311/RT1711H); note2. Le petit paquet ET7303 (il est entendu que l'usine originale ne fournit pas actuellement un gros paquet) a été vérifié sur la plate-forme RK. Le noyau doit activer CONFIG_TYPEC_ET7303 séparément, et la configuration DTS détaillée se réfère aux sections Linux-4.19 Type-C USB 3.1&amp;DP Full Function DTS Configuration[HUSB311] et Linux-5.10 Type-C USB 3.1&amp;DP Full Function DTS Configuration[HUSB311]. Puisque les adresses de périphériques I2C pour HUSB311 et ET7303 sont toutes deux 0x4E, les configurations DTS sont fondamentalement les mêmes, il suffit de modifier le nom du noeud et d'être compatible = "etek,et7303". note3. La conception du circuit FUSB302 de RK3399 n'est pas adaptée à HUSB311 et nécessite des fils volants. Le FUSB302 sur la carte RK3399 IND peut être remplacé directement par HUSB311. Le noyau doit utiliser CONFIG_TYPEC_HUSB311 séparément, et la configuration DTS détaillée se réfère aux sections Linux-4.19 Type-C USB 3.1&amp;DP Full Function DTS Configuration[HUSB311] et Linux-5.10 Type-C USB 3.1&amp;DP Full Function DTS Configuration[HUSB311]. note4. RT1711H est compatible avec FUSB302/ET7303 et le pilote logiciel est très similaire à ET7303. Le noyau doit activer CONFIG_TYPEC_RT1711H séparément, et la configuration DTS est fondamentalement la même que HUSB311/ET7303, avec les adresses de périphérique I2C toutes deux 0x4E, qui n'ont besoin que de modifier le nom du noeud et compatible = "richtek,rt1711h".

## 10. Documents de référence {#10-reference-documents}

1. kernel/Documentation/devicetree/bindings/usb/generic.txt

2. kernel/Documentation/devicetree/bindings/usb/dwc3.txt

3. noyau/Documentation/devicetree/liants/usb/puce à roche,dwc3.txt

4. kernel/Documentation/devicetree/bindings/usb/usb-ehci.txt

5. kernel/Documentation/devicetree/bindings/usb/usb-ohci.txt

6. kernel/Documentation/devicetree/bindings/phy/phy-rockchip-typec.txt

7. kernel/Documentation/devicetree/bindings/phy/phy-rockchip-inno-usb2.txt

8. noyau/Documentation/devicetree/liants/connecteur/usb-connector.yaml

9. noyau/Documentation/devicetree/liants/usb/fcs,fusb302.txt

{% endraw %}
