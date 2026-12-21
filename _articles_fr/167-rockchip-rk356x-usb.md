---
title: 'RK356x Guide de développement USB : contrôleurs, PHYs, circuits d''interface et DTS'
description: 'RK356x USB guide de développement: contrôleurs, PHYs, circuits d''interface et DTS — V1.4.0'
translation_key: 167-rockchip-rk356x-usb
slug: 167-rockchip-rk356x-usb
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
reference_products:
- Sige3
- CM3
- AIM3
- KVM
products: []
tags:
- ArmSoM
- Rockchip
- USB
- Type-C
- PHY
- DTS
excerpt: 'RK356x USB guide de développement: contrôleurs, PHYs, circuits d''interface et DTS — V1.4.0'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Contenu technique complet de Rockchip RK356x USB V1.4.0, éditions chinoise et anglaise. Portée: RK356x, Linux 4.19+. Il s'agit d'une référence de plateforme ArmSoM, pas d'une revendication de soutien sur chaque carte. Vérifier la carte, SDK/BSP, branche du noyau, broches USB/DP, alimentation VBUS et contrôleur Type-C. Aucune validation matérielle ArmSoM n'a été effectuée; les résultats et les sorties sont des exemples sources. Le chinois utilise des chiffres originaux chinois; l'anglais, le russe et l'allemand utilisent des chiffres originaux anglais.

Aperçu de la source : comprendre le design matériel et logiciel-pilote des contrôleurs USB RK356x et des PHY USB pour une conception USB flexible et un développement rapide. Table de vision originale : RK3566 et RK3568, Linux-4.19 et plus tard.

> Les états de soutien et de débogage décrivent la période de document source, et non le SDK actuel. La puissance et le câblage doivent être conformes aux cotes des composants. Les commandes doivent être revues et un dispositif de test adapté; aucune n'a été exécutée ici.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

## 1. Contrôleur USB RK356x et PHY Introduction {#1-rk356x-usb-controller-and-phy-introduction}

La liste de support du contrôleur USB RK356x est présentée dans le tableau 1 ci-dessous. Tableau 1 Liste des contrôleurs USB RK356x

| Chips/Contrôleur | HÔTE USB 2.0 (EHCI/OHCI) | USB 3.0/2.0 OTG (DWC3/xHCI) |
| --- | --- | --- |
| RK3566 | 2 | 2 (OTG 2.0 + Hôte 3.0) |
| RK3568 | 2 | 2 (OTG 3.0 + Hôte 3.0) |

La liste des supports USB PHY RK356x est présentée dans le tableau 2 ci-dessous. Tableau 2 Liste des PHY USB RK356x

| Chip/PHY | USB 2.0 ComboPHY | USB 3.0/SATA/QSGMII ComboPHIE |
| --- | --- | --- |
| RK3566 | 2 [2 × port] | 1 |
| RK3568 | 2 [2 × port] | 2 |

Remarque :

1. Dans le tableau, le numéro N indique le support des contrôleurs USB indépendants N;

2. Dans le tableau, [2 × ports] indique qu'un PHY prend en charge deux ports USB;

3. Dans le tableau, « EHCI/OHCI » indique que le contrôleur USB intègre un contrôleur EHCI et un contrôleur OHCI; « DWC3/xHCI » indique que le contrôleur USB intègre un contrôleur DWC3 et un contrôleur xHCI;

4. Le contrôleur DWC3 OTG de RK3566 ne prend en charge que l'OTG 2.0 et ne supporte pas l'OTG 3.0, ce qui signifie qu'il ne peut supporter que le transfert USB 2.0 480Mbps; La différence entre les modules USB de RK3566 et RK3568 est que RK3568 prend en charge l'OTG 3.0, tandis que RK3566 prend en charge uniquement l'OTG 2.0, mais les deux prennent en charge 1 hôte USB 3.0 et 2 hôtes USB 2.0. Comme le montre la figure 1-1, qui est un diagramme de connexion des contrôleurs USB et PHY RK3568. À partir de la figure 1-1, on peut constater que :

1. Le contrôleur USB 3.0 OTG est multiplexé avec le contrôleur SATA_0 en utilisant le Combo USB3/SATA PHY_0;

2. Le contrôleur USB 3.0 Host_1 est multiplexé avec le contrôleur SATA_1/QSGMII en utilisant le contrôleur USB3/SATA/QSGMII Combo PHY_1;

3. Le contrôleur USB 3.0 OTG et le contrôleur USB 3.0 Host_1 utilisent respectivement le port0 et le port1 du Comb USB 2.0 PHY_0;

4. Le contrôleur USB 2.0 Host_2 et le contrôleur USB 2.0 Host_3 utilisent respectivement le port0 et le port1 du Comb USB 2.0 PHY_1;

Il convient de noter que USB3/SATA Combo PHY_0 et USB3/SATA/QSGMII Combo PHY_1 ne peut supporter qu'un seul mode de travail en même temps, ce qui signifie que les interfaces USB3 et SATA, QSGMII sont mutuellement exclusives. Les développeurs peuvent configurer le DTS du noyau avec souplesse selon la forme du produit pour activer les interfaces périphériques correspondantes. Pour la méthode de configuration de DTS USB, veuillez vous référer à la configuration de DTS USB RK356x.

![Figure technique originale 1, anglais PDF page 6](/docs/rockchip-rk356x-usb/assets/en-p006-figure-01.webp)

* Figure technique originale 1, anglais PDF page 6*

Figure 1-1 Diagramme de connexion des contrôleurs et des PHY USB RK3568

## 2. Conception du circuit de matériel USB RK356x {#2-rk356x-usb-hardware-circuit-design}

Cette section illustre principalement les différents schémas de conception de circuits matériels que RK356x USB peut supporter dans des applications pratiques. Comme le montre la figure 2-1 ci-dessous, le diagramme d'interface USB RK3568 indique que RK3568 USB supporte un total de 4 interfaces périphériques USB, dont 1 interface USB 3.0 OTG, 1 interface USB 3.0 Host et 2 interfaces USB 2.0 Host. De même, RK3566 USB prend également en charge 4 interfaces périphériques USB, dont 1 interface USB 2.0 OTG, 1 interface USB 3.0 Host et 2 interfaces USB 2.0 Host.

![Figure technique originale 2, anglais PDF page 7](/docs/rockchip-rk356x-usb/assets/en-p007-figure-01.webp)

* Figure technique originale 2, anglais PDF page 7*

Figure 2-1 Schéma des interfaces périphériques USB RK3568

### 2.1 RK356x USB 2.0/3.0 Alimentation et consommation d'énergie {#21-rk356x-usb-2030-power-supply-and-power-consumption}

Contrôle

Les principes de la régulation de la consommation d'énergie sont les suivants:

1. Dans la conception du circuit matériel, s'il est possible de déconnecter directement l'alimentation électrique d'USB 2.0 PHY ou Combo PHY, alors la consommation d'énergie de PHY est de 0, et la configuration du nœud DTS correspondant doit être désactivée;

2. Dans la conception du circuit matériel, s'il est nécessaire d'assurer l'alimentation en USB 2.0 PHY, alors dans DTS, les deux nœuds de port correspondant au PHY doivent être configurés comme activés, de sorte que le pilote PHY puisse définir des ports inutilisés pour entrer en mode suspendu;

3. Pour les contrôleurs USB inutilisés, le nœud DTS correspondant du contrôleur doit être configuré comme désactivé;

4. Pour les PHY Combo inutilisés, le nœud correspondant de PHY DTS Combo doit être configuré comme désactivé.

#### 2.1.1 RK356x USB 2.0/3.0 Contrôleur Alimentation et contrôle de la consommation d'énergie {#211-rk356x-usb-2030-controller-power-supply-and-power-consumption-control}

L'alimentation du contrôleur USB 2.0/3.0 RK356x est de VDD_LOGIC, et le contrôleur USB 3.0 partage le domaine de puissance interne PD_PIPE avec PCIE/SATA/XPCS, qui peut contrôler dynamiquement le commutateur de PD_PIPE en fonction de l'état de fonctionnement de l'interface USB 3.0 pour réduire la consommation d'énergie du contrôleur USB 3.0. Cependant, le contrôleur USB 2.0 n'a pas de domaine de puissance. Il est à noter que le noyau Linux RK356x prend déjà en charge le commutateur dynamique de PD_PIPE d'OTG 3.0 USB et prend en charge la fonction de suspension automatique d'Host USB (se référant au contrôleur d'Host USB entrant automatiquement dans un état de suspension de faible puissance lorsqu'aucun périphérique externe n'est connecté à l'interface d'Host USB), de sorte que les développeurs n'ont pas besoin de déboguer le contrôle de consommation d'énergie des contrôleurs USB 2.0/3.0. Si toutes les interfaces USB ne sont pas requises sur le produit, il est recommandé de configurer le DTS des contrôleurs USB inutilisés pour désactiver dans le noyau afin de réduire la consommation d'énergie des contrôleurs USB. La méthode suivante est la méthode pour désactiver USB 2.0 Host_2 et USB 2.0 Host_3:

```text
&usb_host0_ehci {
        status = "disabled";
};

&usb_host0_ohci {
        status = "disabled";
};
&usb_host1_ehci {
        status = "disabled";
};

&usb_host1_ohci {
        status = "disabled";
};
```

#### 2.1.2 RK356x USB 2.0 PHYs Alimentation et contrôle de la consommation d'énergie {#212-rk356x-usb-20-phys-power-supply-and-power-consumption-control}

RK356x comprend 2 PHYs USB 2.0 Combo. Plus précisément, USB OTG et USB Host_1 utilisent le USB 2.0 Combo PHY_0; tandis que USB Host_2 et USB Host_3 utilisent le USB 2.0 Combo PHY_1. Chaque Combo PHY USB 2.0 est alimenté par trois rails de tension : 3.3V, 1.8V et 0.9V, comme le montre le tableau 3 ci-dessous. Il est important de noter que dans les circuits réels, les valeurs de tension supérieures au maximum spécifié ou inférieures au minimum spécifié (avec une tolérance de tension de ±10 %) peuvent conduire à des connexions USB anormales. Tableau 3 Fournitures d'alimentation USB 2.0 PHY

| Tension d'approvisionnement | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- |
| USB_AVDD_3V3 | 3.0 | 3.3 | 3.6 | V |
| USB_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| USB_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |

![Figure technique originale 3, anglais PDF page 8](/docs/rockchip-rk356x-usb/assets/en-p008-figure-01.webp)

* Figure technique originale 3, anglais PDF page 8*

Figure 2-2 Circuit d'alimentation USB 2.0 Combo PHY_0 (pour OTG et Host_1)

![Figure technique originale 4, anglais PDF page 9](/docs/rockchip-rk356x-usb/assets/en-p009-figure-01.webp)

* Figure technique originale 4, anglais PDF page 9*

Figure 2-3 Circuit d'alimentation USB 2.0 Combo PHY_1 (pour Host_2 et Host_3) Après l'alimentation, les PHYs USB 2.0 Combo sont configurés pour fonctionner normalement par défaut, de sorte que le contrôle dynamique de la consommation d'énergie au sein du pilote USB PHY est nécessaire (avec le code du pilote PHY), ou l'alimentation des PHY USB doit être déconnectée. Il convient de noter que USB 2.0 Combo PHY_0 est utilisé pour USB OTG, car il doit supporter le téléchargement du micrologiciel USB au minimum, de sorte que l'alimentation en USB 2.0 Combo PHY_0 ne doit pas être interrompue. Dans les produits RK356x réels, un scénario commun pour l'optimisation de la consommation de PHY USB 2.0 est le suivant : Le produit doit seulement prendre en charge la fonction OTG USB et ne nécessite pas USB 3.0 Host_1/USB 2.0 Host_2/USB 2.0 Host_3. Il est recommandé d'optimiser la consommation d'énergie USB 2.0 PHY comme suit:

1. Désactiver le nœud u2phy0_host dans le noyau DTS Le but est d'empêcher l'initialisation de u2phy0_host pendant le processus de sonde du pilote PHY, ce qui augmenterait la consommation de puissance de u2phy0_host.

2. Débranchez l'alimentation électrique de USB 2.0 Combo PHY_1 Comme le montre la figure 2-4 du circuit matériel, écrasez les trois rails électriques de Combo PHY_1.

![Figure technique originale 5, anglais PDF page 10](/docs/rockchip-rk356x-usb/assets/en-p010-figure-01.webp)

*Figure technique originale 5, anglais PDF page 10*

Figure 2-4 Circuit d'alimentation de déconnexion pour USB 2.0 Combo PHY_1 (pour Host_2 et Host_3) Puisque Combo PHY_1 correspond à un host2 USB 2.0 et USB 2.0, il est nécessaire de modifier le DTS du noyau en conséquence pour désactiver les nœuds PHY u2phy1_host et u2phy1_otg, ainsi que les nœuds de contrôleur USB correspondants usb_host1_ehci et usb_host1_ohci dans le noyau DTS, comme indiqué ci-dessous:

```text
&usb_host1_ehci {
    status = "disabled";
};

&usb_host1_ohci {
    status = "disabled";
};

&u2phy1_host {
    status = "disabled";
};

&u2phy1_otg {
    status = "disabled";
};
```

Il est particulièrement important de noter que si le PHY USB n'est pas alimenté et que les nœuds du contrôleur USB correspondants dans le noyau DTS ne sont pas désactivés, l'initialisation du noyau sera suspendue à l'initialisation du contrôleur USB. Le log typique est le suivant:

```text
[    1.240101] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    1.241896] ohci-platform: OHCI generic platform driver
[    1.242698] ohci-platform fd8c0000.usb: Generic Platform OHCI controller
[    1.243686] ohci-platform fd8c0000.usb: new USB bus registered, assigned bus number 3
```

#### 2.1.3 RK356x USB 3.0 PHYs Alimentation et contrôle de la consommation d'énergie {#213-rk356x-usb-30-phys-power-supply-and-power-consumption-control}

RK3566 USB 3.0 Host_1 utilise le USB3/SATA/QSGMII Combo PHY_1 (correspondant à MULTI_PHY1 dans le schéma); RK3568 USB 3.0 OTG utilise le USB3/SATA Combo PHY_0 (correspondant à MULTI_PHY0 dans le schéma), et USB 3.0 Host_1 utilise le USB3/SATA/QSGMII Combo PHY_1 (correspondant au MULTI_PHY1 dans le schéma); RK356x MULTI_PHY0/MULTI_PHY1/MULTI_PHY2 utilise la même alimentation, comme indiqué à la figure 2-5, avec deux alimentations : 0.9V et 1.8V. Pour connaître les exigences de tension de ces deux alimentations, veuillez consulter le tableau 4. Tableau 4 Fournitures électriques USB 3.0 Combo PHY

| Tension d'approvisionnement | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- |
| MULTI_PHY_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| MULTI_PHY_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |

![Figure technique originale 6, anglais PDF page 11](/docs/rockchip-rk356x-usb/assets/en-p011-figure-01.webp)

* Figure technique originale 6, anglais PDF page 11*

Figure 2-5 Circuit d'alimentation multipHYs RK356x Lorsque la puce est allumée, les trois MULTI_PHY0/MULTI_PHY1/MULTI_PHY2 sont dans l'état de fonctionnement par défaut. Dans UBoot, les trois PHY seront réglés à l'état de réinitialisation par des paramètres logiciels pour maintenir le PHY à la consommation d'énergie la plus faible. Après avoir entré le noyau, le pilote de contrôleur USB 3.0/SATA/PCIE/QSGMII appellera la fonction rockchip_combphy_init() pour libérer la réinitialisation du PHY. Lorsque le PHY Combo fonctionne en mode USB 3.0, l'état PIPE de PHY (P0/P1/P2/P3) est automatiquement contrôlé par le matériel du contrôleur USB 3.0, entrant et sortant dynamiquement P0/P1/P2/P3 se positionne selon différents scénarios de travail. Par exemple, lorsqu'aucun périphérique USB n'est inséré dans l'hôte USB 3.0, le PIPE est dans l'état P3; lorsqu'un disque U3 est inséré, il passe à l'état P0; lorsqu'un USB 3.0 HUB est connecté, tant que le port en aval du HUB n'est pas connecté à un autre périphérique USB, l'état PIPE entre automatiquement dans l'état P3. Lorsqu'un périphérique USB est inséré dans le USB3 HUB, l'état PIPE passe à P0. (Note : P0 est l'état normal de fonctionnement et P3 est l'état de consommation d'énergie le plus bas)

Lorsque le PHY Combo n'est pas utilisé pour une fonction quelconque, il est recommandé de désactiver le contrôleur USB 3.0 et les nœuds PHY correspondants dans le DTS du noyau pour s'assurer que le PHY est à l'état de consommation d'énergie le plus bas. Pour la méthode de configuration de DTS, veuillez vous référer à la section RK356x USB DTS Configuration.

### 2.2 Circuit matériel USB 2.0 OTG Micro-B Interface RK3566 {#22-rk3566-usb-20-otg-micro-b-interface-hardware-circuit}

Le circuit matériel d'interface RK3566 USB 2.0 OTG Micro-B est représenté aux figures 2-6 à 2-8 et est similaire à la conception commune du circuit USB 2.0 OTG dans les SDK d'autres plateformes Rockchip. Par conséquent, les principes de la conception du circuit ne sont pas détaillés ici. Trois points méritent d'être examinés:

1. DP/DM doit être connecté en série avec une résistance de 2,2 γ chacun pour améliorer la résistance à la contrainte/décharge électrostatique de DP/DM;

2. Si des fonctions de détection dynamique de la prise USB et de la charge sont nécessaires, la broche VBUSDET doit être connectée à l'interface USB Micro;

3. Si les fonctions de détection dynamique de la prise USB et de la charge du type de détection ne sont pas requises, il est permis de fixer la broche VBUSDET à 3.3V ou de la laisser flottante (il est recommandé de tirer jusqu'à 3.3V). Puisque la connexion de RK356x Maskrom USB ne dépend pas de la détection du signal VBUSDET, même si la broche VBUSDET est laissée flottante, Maskrom USB peut toujours fonctionner normalement et télécharger le firmware;

![Figure technique originale 7, anglais PDF page 12](/docs/rockchip-rk356x-usb/assets/en-p012-figure-01.webp)

* Figure technique originale 7, anglais PDF page 12*

Figure 2-6 RK3566 USB2.0 Pins OTG

![Figure technique originale 8, anglais PDF page 12](/docs/rockchip-rk356x-usb/assets/en-p012-figure-02.webp)

*Figure technique originale 8, anglais PDF page 12*

Figure 2-7 Interface micro-B OTG RK3566 USB2.0

![Figure technique originale 9, anglais PDF page 13](/docs/rockchip-rk356x-usb/assets/en-p013-figure-01.webp)

*Figure technique originale 9, anglais PDF page 13*

Figure 2-8 RK3566 USB2.0 OTG VBUS et OTG_ID Circuit de commande

### 2.3 Circuits matériels d'interface USB 2.0 OTG Type-C RK3566 {#23-rk3566-usb-20-otg-type-c-interface-hardware-circuitry}

#### 2.3.1 Conception du circuit de matériel uniquement pour USB 2.0 de type RK3566[Pas de PD] {#231-rk3566-type-c-usb-20-only-hardware-circuit-designno-pd}

La conception du circuit matériel pour RK3566 Type-C USB2 seulement est présentée dans les figures 2-9 à 2-11. Les caractéristiques de ce circuit sont les suivantes:

1. Prise en charge de la détection du mode USB 2.0 OTG et de la commutation automatique;

2. Pas de prise en charge pour la PD de type C (livraison d'énergie);

3. Pas besoin d'une puce externe de contrôleur Type-C, ce qui permet d'économiser les coûts matériels; Dans cette conception de circuit, les interfaces Type-C DP1/DM1 et DP2/DM2 sont directement connectées à la puce RK3566 USB_OTG0_DP/USB_OTG0_DM, éliminant ainsi la nécessité de détecter l'orientation de la fiche Type-C. Le point clé de la conception du circuit est de détecter les types UFP/DFP (correspondant au mode USB Device/Host) par CC1/CC2, comme indiqué dans la figure 2-11. Le principe de conception du circuit de détection CC est basé sur les spécifications de conception du document USB Type-C[1] pour l'assemblage de câble USB Type-C à USB 2.0 standard-A et 3.6.1 USB Type-C à USB 3.1 Adaptateur de récepteur Standard-A :

1. Le câble standard A de type C à USB 2.0, broche A5 (CC) de la prise USB de type C doit être raccordé à VBUS par une résistance Rp (56 k Φ ± 5%);

2. 3.1 Réceptacle standard A, broche A5 (CC) de la prise USB Type C doit être connecté au GND

par une résistance Rd (5,1 k χ 20 %) ;

![Figure technique originale 10, anglais PDF page 14](/docs/rockchip-rk356x-usb/assets/en-p014-figure-01.webp)

* Figure technique originale 10, anglais PDF page 14*

Figure 2-9 RK3566 USB2.0 Pins OTG

![Figure technique originale 11, anglais PDF page 14](/docs/rockchip-rk356x-usb/assets/en-p014-figure-02.webp)

*Figure technique originale 11, anglais PDF page 14*

Figure 2-10 Interface USB 2.0 OTG type-C RK3566

![Figure technique originale 12, anglais PDF page 14](/assets/localized/figures/en/99bf24fc0e061ec6e54d.webp)

* Figure technique originale 12, anglais PDF page 14*

Figure 2-11 Circuit de détection USB 2.0 OTG type-C CC RK3566 Note :

1. La tension de traction interne de la puce RK3566 USB_OTG0_ID est de 1.8V, avec une résistance de traction interne de 155K ohm;

2. Lorsqu'un câble de type C à USB 2.0 standard-A est inséré, la ligne CC du câble est faiblement tirée jusqu'à VBUS 5V, ce qui garantit que USB_OTG0_ID est à un niveau élevé, de sorte que USB 2.0 OTG fonctionne en mode Device;

3. Lorsqu'un câble de type C à USB 2.0 Standard-A est inséré, la ligne CC du câble est faiblement abaissée au GND, et USB_OTG0_ID est aussi tiré à un niveau bas, de sorte que USB 2.0 OTG passe en mode Host en fonction de l'interruption ID.

#### 2.3.2 Circuit de matériel USB 2.0 + PD de type RK3566 {#232-rk3566-type-c-usb-20--pd-hardware-circuit}

La conception du circuit matériel pour RK3566 Type-C USB2 + PD est illustrée aux figures 2-12 à 2-14. Les caractéristiques de cette conception de circuit comprennent:

1. Prise en charge de la détection du mode USB 2.0 OTG et de la commutation automatique;

2. Prise en charge de la PD de type C (livraison d'énergie);

3. Exigences relatives à une puce de contrôleur externe pour le type C;

4. Exigences relatives à un circuit de régulation de tension VBUS 5V (pour supporter la charge à haute tension de PD);

![Figure technique originale 13, anglais PDF page 15](/docs/rockchip-rk356x-usb/assets/en-p015-figure-01.webp)

*Figure technique originale 13, anglais PDF page 15*

Figure 2-12 Interface USB 2.0 + PD de type RK3566

![Figure technique originale 14, anglais PDF page 15](/docs/rockchip-rk356x-usb/assets/en-p015-figure-02.webp)

*Figure technique originale 14, anglais PDF page 15*

Figure 2-13 RK3566 Type-C FUSB302 Circuit

![Figure technique originale 15, anglais PDF page 16](/docs/rockchip-rk356x-usb/assets/en-p016-figure-01.webp)

*Figure technique originale 15, anglais PDF page 16*

Figure 2-14 Circuit de régulation de la tension de type C de RK3566 VBUS 5V

### 2.4 Circuit matériel d'interface USB 2.0 RK356x {#24-rk356x-usb-20-host-type-a-interface-hardware-circuit}

Le circuit matériel d'interface USB 2.0 Type A de RK356x est illustré aux figures 2-15 et 2-16, comme le circuit d'accueil USB 2.0 commun dans les SDK d'autres plateformes Rockchip. Par conséquent, les principes de la conception du circuit ne sont pas détaillés ici. Il est à noter que si l'hôte USB 2.0 n'est pas utilisé dans le produit, il est recommandé de débrancher l'alimentation du PHY USB 2.0 hôte. Pour des méthodes spécifiques, voir la section RK356x USB 2.0 PHYs Power Supply and Power Consumer Control et la conception du circuit dans la figure 5.

![Figure technique originale 16, anglais PDF page 16](/docs/rockchip-rk356x-usb/assets/en-p016-figure-02.webp)

* Figure technique originale 16, anglais PDF page 16*

Figure 2-15 Pins USB 2.0 USB RK356x

![Figure technique originale 17, anglais PDF page 17](/docs/rockchip-rk356x-usb/assets/en-p017-figure-01.webp)

*Figure technique originale 17, anglais PDF page 17*

Figure 2-16 Interface hôte USB 2.0 RK356x

### 2.5 Circuit matériel USB 3.0 OTG Type-A d'interface RK3568 {#25-rk3568-usb-30-otg-type-a-interface-hardware-circuit}

La conception du circuit d'interface pour RK3568 USB 3.0 OTG Type-A est présentée dans les figures 2-17 à 2-19. L'avantage de cette conception de circuit est que l'interface physique est plus petite que Micro USB 3.0 et est pratique pour connecter des périphériques USB. Cependant, l'inconvénient est qu'il ne supporte pas la détection de USB3_OTG0_ID, donc il ne peut pas supporter le passage automatique matériel en mode OTG Host. Le changement de mode doit être effectué par le biais du logiciel, avec la commande de commutation référencée dans la section RK356x USB OTG Mode Commutateur Commandes. Dans des circonstances normales, USB 3.0 OTG est configuré par défaut en mode OTG, et lorsqu'il est connecté à un PC en mode Device, le pilote USB prend en charge la commutation automatique en mode Device. Si un périphérique USB (comme un lecteur flash USB) doit être connecté, le mode doit être commuté de force en mode Host via un logiciel. Lors du retour du mode Host au mode Device, un commutateur de force logiciel est également nécessaire. Il est à noter que certains périphériques USB 3.0 (comme les disques durs mécaniques USB 3.0 et les caméras USB 3.0) ont des exigences actuelles élevées. Par conséquent, lorsque USB 3.0 OTG fonctionne en mode Host, il est nécessaire de s'assurer que le courant d'alimentation VBUS dépasse 1A, comme le montre la figure 2-19. La puce de puissance SY6280AAC est configurée pour limiter le courant de sortie à 1,446 A, répondant aux exigences actuelles pour la plupart des périphériques USB 3.0. Quatre points doivent être pris en considération :

1. DP/DM doit être connecté en série avec une résistance de 2,2 Φ pour améliorer les capacités de protection contre la contrainte/électrostatique de DP/DM;

2. Si les fonctions de détection de plug dynamique et de détection de type de charge pour USB Device doivent être prises en charge, la broche VBUSDET doit être connectée à l'interface USB de type A;

3. Si les fonctions de détection dynamique de la prise et de charge du type de détection pour USB Device ne sont pas nécessaires, il est permis de maintenir la broche VBUSDET fixée à 3.3V ou flottante (il est recommandé de tirer jusqu'à 3.3V). Puisque la connexion de RK356x Maskrom USB ne dépend pas de la détection du signal VBUSDET, même si la broche VBUSDET est flottante, Maskrom USB peut toujours fonctionner normalement et télécharger le firmware;

4. USB3_OTG0_ID n'est pas utilisé, il peut donc être laissé flottant, la puce étant tirée en interne jusqu'à 1.8V;

![Figure technique originale 18, anglais PDF page 18](/docs/rockchip-rk356x-usb/assets/en-p018-figure-01.webp)

*Figure technique originale 18, anglais PDF page 18*

Figure 2-17 Pins USB 3.0 OTG RK3568

![Figure technique originale 19, anglais PDF page 18](/docs/rockchip-rk356x-usb/assets/en-p018-figure-02.webp)

*Figure technique originale 19, anglais PDF page 18*

Figure 2-18 Interface USB 3.0 OTG Type-A RK3568

![Figure technique originale 20, anglais PDF page 19](/docs/rockchip-rk356x-usb/assets/en-p019-figure-01.webp)

*Figure technique originale 20, anglais PDF page 19*

Figure 2-19 RK3568 USB 3.0 OTG VBUS et circuit de contrôle d'identification OTG

### 2.6 Circuits matériels d'interface USB 3.0 OTG Type-C RK3568 {#26-rk3568-usb-30-otg-type-c-interface-hardware-circuitry}

Le SDK RK3568 ne fournit pas de circuit de référence matérielle pour l'interface USB 3.0 OTG Type-C. Si les développeurs souhaitent prendre en charge cette interface, ils doivent ajouter une puce de commutateur USB 3.1 (comme FUSB340) et une puce de communication CC (comme FUSB302) entre les interfaces RK3568 USB 3.0 OTG et Type-C.

### 2.7 Circuit matériel d'interface USB 3.0 HOST Type A de RK356x {#27-rk356x-usb-30-host-type-a-interface-hardware-circuit}

Le circuit matériel de la RK3566/RK3568 USB 3.0 HOST Type-A interface est essentiellement la même que la RK3568 Circuit matériel USB 3.0 OTG Type-A d'interface décrit dans les sections précédentes, la différence étant que le RK3566/RK3568 USB 3.0 HOST manque de la broche VBUSDET et de la broche ID. Pour des considérations de conception, veuillez vous référer à la RK3568 Circuit matériel USB 3.0 OTG Type-A Interface.

![Figure technique originale 21, anglais PDF page 20](/docs/rockchip-rk356x-usb/assets/en-p020-figure-01.webp)

* Figure technique originale 21, anglais PDF page 20*

Figure 2-20 RK356x USB3.0 HOST1 Pins

![Figure technique originale 22, anglais PDF page 20](/docs/rockchip-rk356x-usb/assets/en-p020-figure-02.webp)

*Figure technique originale 22, anglais PDF page 20*

Figure 2-21 Interface de type A RK356x USB3.0 HOST1

![Figure technique originale 23, anglais PDF page 20](/docs/rockchip-rk356x-usb/assets/en-p020-figure-03.webp)

*Figure technique originale 23, anglais PDF page 20*

Figure 2-22 RK356x USB3.0 HOST1 Circuit de commande VBUS

## 3. Configuration des DTS USB RK356x {#3-rk356x-usb-dts-configuration}

Le circuit matériel USB RK356x se caractérise par sa diversité, notamment le circuit matériel port USB OTG flexible et variable, ainsi que les relations complexes de multiplexage USB 3.0/SATA/QSGMII Combo PHY. Il est donc recommandé que les développeurs comprennent la conception du circuit matériel pour configurer correctement les contrôleurs USB et les nœuds PHY DTS. Ce document illustre principalement la méthode de configuration pour USB DTS, sans détailler les pilotes pour les contrôleurs USB et PHYs. Si les développeurs doivent comprendre la conception détaillée des contrôleurs USB et des PHY, veuillez consulter le Guide du développeur USB dans le SDK[2].

### 3.1 Contrôleur USB RK3568 et nœuds DTSI PHY {#31-rk3568-usb-controller-and-phy-dtsi-nodes}

Pour les méthodes de configuration détaillées du contrôleur USB RK3568 et du DTS de PHY, veuillez consulter la documentation du noyau[4]~[10]. Le code suivant est le nœud principal lié au contrôleur USB et PHY dans le DTSI.

```text
/* USB 3.0 OTG/SATA Combo PHY_0 */
combphy0_us: phy@fe820000 {
        compatible = "rockchip,rk3568-naneng-combphy";
        reg = <0x0 0xfe820000 0x0 0x100>;
        #phy-cells = <1>;
        clocks = <&pmucru CLK_PCIEPHY0_REF>, <&cru PCLK_PIPEPHY0>,
                 <&cru PCLK_PIPE>;
        clock-names = "refclk", "apbclk", "pipe_clk";
        assigned-clocks = <&pmucru CLK_PCIEPHY0_REF>;
        assigned-clock-rates = <24000000>;
        resets = <&cru SRST_P_PIPEPHY0>, <&cru SRST_PIPEPHY0>;
        reset-names = "combphy-apb", "combphy";
        rockchip,pipe-grf = <&pipegrf>;
        rockchip,pipe-phy-grf = <&pipe_phy_grf0>;
        status = "disabled";
};
/* USB 3.0 Host/SATA/QSGMII Combo PHY_1 */
combphy1_usq: phy@fe830000 {
        compatible = "rockchip,rk3568-naneng-combphy";
        reg = <0x0 0xfe830000 0x0 0x100>;
        #phy-cells = <1>;
        clocks = <&pmucru CLK_PCIEPHY1_REF>, <&cru PCLK_PIPEPHY1>,
                 <&cru PCLK_PIPE>;
        clock-names = "refclk", "apbclk", "pipe_clk";
        assigned-clocks = <&pmucru CLK_PCIEPHY1_REF>;
        assigned-clock-rates = <24000000>;
        resets = <&cru SRST_P_PIPEPHY1>, <&cru SRST_PIPEPHY1>;
        reset-names = "combphy-apb", "combphy";
        rockchip,pipe-grf = <&pipegrf>;
        rockchip,pipe-phy-grf = <&pipe_phy_grf1>;
        status = "disabled";
};
/* USB OTG/USB Host_1 USB 2.0 Comb PHY_0 */
usb2phy0: usb2-phy@fe8a0000 {
        compatible = "rockchip,rk3568-usb2phy";
        reg = <0x0 0xfe8a0000 0x0 0x10000>;
        interrupts = <GIC_SPI 135 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&pmucru CLK_USBPHY0_REF>;
        clock-names = "phyclk";
        #clock-cells = <0>;
        assigned-clocks = <&cru USB480M>;
        assigned-clock-parents = <&usb2phy0>;
        clock-output-names = "usb480m_phy";
        rockchip,usbgrf = <&usb2phy0_grf>;
        status = "disabled";

        u2phy0_host: host-port {
                #phy-cells = <0>;
                status = "disabled";
        };

        u2phy0_otg: otg-port {
                #phy-cells = <0>;
                status = "disabled";
        };
};
/* USB Host_1/USB Host_2 USB 2.0 Comb PHY_0 */
usb2phy1: usb2-phy@fe8b0000 {
        compatible = "rockchip,rk3568-usb2phy";
        reg = <0x0 0xfe8b0000 0x0 0x10000>;
        interrupts = <GIC_SPI 136 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&pmucru CLK_USBPHY1_REF>;
        clock-names = "phyclk";
        #clock-cells = <0>;
        rockchip,usbgrf = <&usb2phy1_grf>;
        status = "disabled";

        u2phy1_host: host-port {
                #phy-cells = <0>;
                status = "disabled";
        };

        u2phy1_otg: otg-port {
                #phy-cells = <0>;
                status = "disabled";
        };
};
/* USB 3.0 OTG controller */
usbdrd30: usbdrd {
        compatible = "rockchip,rk3568-dwc3", "rockchip,rk3399-dwc3";
        clocks = <&cru CLK_USB3OTG0_REF>, <&cru CLK_USB3OTG0_SUSPEND>,
                 <&cru ACLK_USB3OTG0>, <&cru PCLK_PIPE>;
        clock-names = "ref_clk", "suspend_clk",
                      "bus_clk", "pipe_clk";
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;
        status = "disabled";

        usbdrd_dwc3: dwc3@fcc00000 {
                compatible = "snps,dwc3";
                reg = <0x0 0xfcc00000 0x0 0x400000>;
                interrupts = <GIC_SPI 169 IRQ_TYPE_LEVEL_HIGH>;
                dr_mode = "otg";
                phys = <&u2phy0_otg>, <&combphy0_us PHY_TYPE_USB3>;
                phy-names = "usb2-phy", "usb3-phy";
                phy_type = "utmi_wide";
                power-domains = <&power RK3568_PD_PIPE>;
                resets = <&cru SRST_USB3OTG0>;
                reset-names = "usb3-otg";
                snps,dis_enblslpm_quirk;
                snps,dis-u1-entry-quirk;
                snps,dis-u2-entry-quirk;
                snps,dis-u2-freeclk-exists-quirk;
                snps,dis-del-phy-power-chg-quirk;
                snps,dis-tx-ipgap-linecheck-quirk;
                snps,dis_rxdet_inp3_quirk;
                snps,xhci-trb-ent-quirk;
                status = "disabled";
        };
};
/* USB 3.0 Host_1 controller */
usbhost30: usbhost {
        compatible = "rockchip,rk3568-dwc3", "rockchip,rk3399-dwc3";
        clocks = <&cru CLK_USB3OTG1_REF>, <&cru CLK_USB3OTG1_SUSPEND>,
                 <&cru ACLK_USB3OTG1>, <&cru PCLK_PIPE>;
        clock-names = "ref_clk", "suspend_clk",
                      "bus_clk", "pipe_clk";
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;
        status = "disabled";

        usbhost_dwc3: dwc3@fd000000 {
                compatible = "snps,dwc3";
                reg = <0x0 0xfd000000 0x0 0x400000>;
                interrupts = <GIC_SPI 170 IRQ_TYPE_LEVEL_HIGH>;
                dr_mode = "host";
                phys = <&u2phy0_host>, <&combphy1_usq PHY_TYPE_USB3>;
                phy-names = "usb2-phy", "usb3-phy";
                phy_type = "utmi_wide";
                power-domains = <&power RK3568_PD_PIPE>;
                resets = <&cru SRST_USB3OTG1>;
                reset-names = "usb3-host";
                snps,dis_enblslpm_quirk;
                snps,dis-u2-freeclk-exists-quirk;
                snps,dis-del-phy-power-chg-quirk;
                snps,dis-tx-ipgap-linecheck-quirk;
                snps,dis_rxdet_inp3_quirk;
                snps,xhci-trb-ent-quirk;
                status = "disabled";
        };
};
/* USB 2.0 Host_2 EHCI controller for high speed */
usb_host0_ehci: usb@fd800000 {
        compatible = "generic-ehci";
        reg = <0x0 0xfd800000 0x0 0x40000>;
        interrupts = <GIC_SPI 130 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&cru HCLK_USB2HOST0>, <&cru HCLK_USB2HOST0_ARB>,
                 <&cru PCLK_USB>, <&usb2phy1>;
        clock-names = "usbhost", "arbiter", "pclk", "utmi";
        phys = <&u2phy1_otg>;
        phy-names = "usb2-phy";
        status = "disabled";
};
/* USB 2.0 Host_2 OHCI controller for full/low speed */
usb_host0_ohci: usb@fd840000 {
        compatible = "generic-ohci";
        reg = <0x0 0xfd840000 0x0 0x40000>;
        interrupts = <GIC_SPI 131 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&cru HCLK_USB2HOST0>, <&cru HCLK_USB2HOST0_ARB>,
                 <&cru PCLK_USB>, <&usb2phy1>;
        clock-names = "usbhost", "arbiter", "pclk", "utmi";
        phys = <&u2phy1_otg>;
        phy-names = "usb2-phy";
        status = "disabled";
};
/* USB 2.0 Host_3 EHCI controller for high speed */
usb_host1_ehci: usb@fd880000 {
        compatible = "generic-ehci";
        reg = <0x0 0xfd880000 0x0 0x40000>;
        interrupts = <GIC_SPI 133 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&cru HCLK_USB2HOST1>, <&cru HCLK_USB2HOST1_ARB>,
                 <&cru PCLK_USB>, <&usb2phy1>;
        clock-names = "usbhost", "arbiter", "pclk", "utmi";
        phys = <&u2phy1_host>;
        phy-names = "usb2-phy";
        status = "disabled";
};
/* USB 2.0 Host_3 OHCI controller for full/low speed */
usb_host1_ohci: usb@fd8c0000 {
        compatible = "generic-ohci";
        reg = <0x0 0xfd8c0000 0x0 0x40000>;
        interrupts = <GIC_SPI 134 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&cru HCLK_USB2HOST1>, <&cru HCLK_USB2HOST1_ARB>,
                 <&cru PCLK_USB>, <&usb2phy1>;
        clock-names = "usbhost", "arbiter", "pclk", "utmi";
        phys = <&u2phy1_host>;
        phy-names = "usb2-phy";
        status = "disabled";
};
```

### 3.2 RK3568 USB 3.0 OTG à USB 2.0 seulement Configuration {#32-rk3568-usb-30-otg-to-usb-20-only-configuration}

Le PHY USB 3.0 de l'OTG USB 3.0 partage le Comb PHY_0 avec le contrôleur SATA_0. Lorsque Comb PHY_0 est configuré pour SATA_0, USB 3.0 OTG doit fonctionner en mode USB 2.0 uniquement. La configuration DTS correspondante est la suivante (aucun changement n'est requis pour le contrôleur et les pilotes PHY):

```text
&usbdrd_dwc3 {
        phys = <&u2phy0_otg>; /* Configure the phys property to reference only the USB 2.0
phy node */
        phy-names = "usb2-phy";
        extcon = <&usb2phy0>;
        maximum-speed = "high-speed"; /* Configure the dwc3 controller to support up to high
speed */
        snps,dis_u2_susphy_quirk; /* Configure the dwc3 controller to not support automatic
suspend of usb2 phy */
        snps,usb2-lpm-disable; /* Configure the dwc3 host mode to not support LPM
functionality */
};

&combphy0_us {
        rockchip,dis-u3otg0-port; /* Configure the dwc3_0 controller to support up to high
speed */
        status = "okay";
};

&u2phy0_otg {
        rockchip,dis-u2-susphy; /* Optional, used to disable the PHY's dynamic entry into
suspend mode, improving USB hot-plug stability */
        status = "okay";
};
```

### 3.3 RK356x USB 3.0 Hôte à USB 2.0 uniquement Configuration {#33-rk356x-usb-30-host-to-usb-20-only-configuration}

Le PHY USB 3.0 de l'hôte USB 3.0 partage le Comb PHY_1 avec le contrôleur SATA_1/QSGMII. Lorsque Comb PHY_1 est configuré pour SATA_1 ou QSGMII, l'hôte USB 3.0 doit fonctionner en mode USB 2.0 seulement. La configuration DTS correspondante est la suivante (aucun changement n'est nécessaire pour le contrôleur et les pilotes PHY):

```text
&usbhost_dwc3 {
        phys = <&u2phy0_host>; /* Configure the phys property to reference only the USB 2.0
PHY node */
        phy-names = "usb2-phy";
        maximum-speed = "high-speed"; /* Configure the dwc3 controller to support up to high
speed */
        snps,dis_u2_susphy_quirk; /* Configure the dwc3 controller to not support automatic
suspend of USB2 PHY */
        snps,usb2-lpm-disable; /* Configure the dwc3 host mode to not support LPM
functionality */
        status = "okay";
};

&combphy1_usq {
        rockchip,dis-u3otg1-port; /* Configure the dwc3_1 controller to support up to high
speed */
        status = "okay";
};
```

### 3.4 Configuration des DTS USB de type C RK356x {#34-rk356x-type-c-usb-dts-configuration}

Les systèmes de conception de type C communs RK356x comprennent les cinq types suivants:

1. RK3566 Type-C USB 2.0 seulement;

2. RK3568 Type-C USB 2.0 seulement;

3. RK3566 Type-C USB 2.0 + PD;

4. RK3568 Type-C USB 2.0 + PD;

5. RK3568 Type-C USB 3.0 + PD; Pour les schémas 1 et 2, le circuit matériel peut se référer à la section RK3566 Type-C USB 2.0 seulement Conception de circuit matériel[No PD], qui adopte un circuit de conversion matérielle de CC à OTG_ID, et le principe de détection interne du mode OTG par la puce est le même que l'interface USB Micro-B. Par conséquent, la configuration USB DTS pour les schémas 1 et 2 peut se référer à la conception commune de l'interface RK356x OTG Micro-USB /Type-A. Pour les schémas 3 et 4, le circuit matériel peut se référer à la section RK3566 Type-C USB 2.0 + PD Hardware Circuit, qui utilise une puce de contrôleur externe Type-C pour supporter la communication PD. La configuration USB DTS pour ces deux schémas est essentiellement la même. Cette section est axée sur l'explication de la méthode de configuration USB DTS pour le schéma 3 (RK3566 Type-C USB 2.0 + PD). Scheme 4 doit uniquement se référer à la section RK3568 USB 3.0 OTG to USB 2.0 uniquement Configuration sur cette base, pour configurer le contrôleur USB pour fonctionner en mode USB 2.0 seulement. Pour le schéma 5, considérant que le RK3568 USB3 PHY ne supporte pas la commutation avant et arrière de type C, il est nécessaire d'ajouter deux puces externes dans le circuit matériel, à savoir : une puce de commutateur USB3 (comme FUSB340) et une puce de contrôleur Type-C (comme FUSB302). La configuration DTS de la puce de contrôleur Type-C peut se référer aux schémas 3 et 4, tandis que le contrôle de la puce de commutateur USB 3.1 doit être développé en fonction de la sélection du schéma matériel.

#### 3.4.1 Configuration de DTS Linux-4.19 RK3566 Type-C USB 2.0 + FUSB302 {#341-linux-419-rk3566-type-c-usb-20--fusb302-dts-configuration}

Le noyau Linux-4.19 prend en charge deux ensembles de pilotes FUSB302, à savoir : drivers/mfd/fusb302.c [Legacy] drivers/usb/typec/tcpm/fusb302.c [Nouveau] Le SDK Linux-4.19 par défaut pour utiliser le pilote Legacy, et rockchip_defconfig a activé la configuration du pilote correspondant CONFIG_FUSB_30X. Ce pilote a été promu et produit en série sur la plateforme RK3399, et il est recommandé de l'utiliser de manière préférentielle. Si le nouveau pilote est utilisé, reportez-vous à Linux-

4.19 Configuration de RK3566 Type-C USB 2.0 + HUSB311 DTS pour mettre à jour les patchs de la série Type-C TCPM du noyau. En prenant comme exemple l'adaptation du pilote Legacy FUSB302, la configuration de référence pour Linux-4.19 DTS est la suivante:

```text
/* Modify according to the actual hardware design of FUSB302 I2C */
&i2cx {
        fusb0: fusb30x@22 { /* Configure hardware information of FUSB302 chip */
                compatible = "fairchild,fusb302";
                reg = <0x22>;
                pinctrl-names = "default";
                pinctrl-0 = <&fusb0_int>;
                int-n-gpios = <&gpiox RK_Pxx GPIO_ACTIVE_HIGH>; /* Modify according to the
actual connected GPIO of FUSB302 INT */
                vbus-5v-gpios = <&gpiox RK_Pxx GPIO_ACTIVE_HIGH>; /* Modify according to the
actual connected GPIO of Type-C VBUS */
                status = "okay";
        };
};

/* Enable USB2.0 PHY */
&usb2phy0 {
        status = "okay";
        extcon = <&fusb0>; /* Configure extcon property to receive Type-C DRD notifier from
FUSB302 driver */
};

/* Enable USB2.0 PHY OTG port */
&u2phy0_otg {
        rockchip,dis-u2-susphy; /* Optional, used to disable the dynamic suspend function of
PHY to improve USB hot-plug stability */
        status = "okay";
};

/* Enable parent node of USB3 controller */
&usbdrd30 {
        status = "okay";
};

/* Enable child node of USB3 controller */
&usbdrd_dwc3 {
        extcon = <&fusb0>; /* Configure extcon property to receive Type-C DRD notifier from
FUSB302 driver */
        status = "okay";
};

&pinctrl {
         fusb30x { /* Configure interrupt and vbus gpio pinctrl for FUSB302 driver */
                fusb0_int: fusb0-int {
                        rockchip,pins = <gpiox RK_Pxx RK_FUNC_GPIO &pcfg_pull_up>,
                                        <gpiox RK_Pxx RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };
};
```

#### 3.4.2 Configuration de DTS Linux-4.19 RK3566 Type-C USB 2.0 + HUSB311 {#342-linux-419-rk3566-type-c-usb-20--husb311-dts-configuration}

Le dernier noyau Linux-4.19 pour RK3568 supporte déjà les puces de contrôleur Type-C HUSB311 et ET7303. Considérant que HUSB311 et ET7303 ont tous deux la même adresse de périphérique I2C de 4E, et que leurs configurations DTS sont essentiellement les mêmes, seuls les noms de nœuds et l'attribut "compatible" doivent être modifiés. Par conséquent, cette section utilise HUSB311 comme exemple d'explication. Les puces HUSB311 et ET7303 sont basées sur le cadre du pilote Type-C du noyau TCCM, ce qui exige que Linux-4.19 soit synchronisé avec le dernier code de développement-4.19. Si le code du noyau complet n'est pas synchronisé, il faut au moins synchroniser les répertoires suivants :

```text
kernel/include/linux/usb
kernel/drivers/usb/typec
kernel/drivers/usb/dwc3
```

De plus, mettez à jour manuellement les correctifs suivants :

```text
0001-usb-typec-tcpm-add-vdm-retry-mechanism.patch
0002-arm64-rockchip_defconfig-enable-tcpm-and-husb311-and.patch
```

Veuillez télécharger le matériel de référence complet: "RK356x_Linux-4.19_TypeC-HUSB311-ET7303-Reference Design" pour modification. Lien de téléchargement : https://redmine.rockchip.com.cn/documents/113 En prenant comme exemple l'adaptation du pilote HUSB311 sur RK3566, la configuration de référence Linux-4.19 DTS est la suivante :

```text
/* Include necessary header files */
#include "dt-bindings/usb/pd.h"

/* Optional configuration for hardware solutions where vbus is controlled through gpio */
vcc_otg_vbus: otg-vbus-regulator {
        compatible = "regulator-fixed";
        gpio = <&gpiox RK_PXX GPIO_ACTIVE_HIGH>; /* Modify according to the actual GPIO
connected to Type-C VBUS */
        pinctrl-names = "default";
        pinctrl-0 = <&otg_vbus_drv>;
        regulator-name = "vcc_otg_vbus";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
};

/* Modify according to the actual hardware design of HUSB311 I2C */
&i2cx {
        /* For et7303, change to usbc0: et7303@4e */
        usbc0: husb311@4e {
                /* For et7303, compatible = "etek,et7303"*/
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                /* Modify according to the actual GPIO connected to HUSB311 INT */
                interrupt-parent = <&gpiox>;
                interrupts = <X IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&husb311_int>;
                /*
                 * vbus configuration
                 * If vbus is controlled through gpio, then vbus-supply = <&vcc_otg_vbus>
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
that the motherboard vbus can output; for RK platform, use default values
                         */
                        source-pdos = <PDO_FIXED(5000, 2000, PDO_FIXED_USB_COMM)>;
                        /*
                         * sink-pdos: <PDO_FIXED(voltage(mV), current(mA),
PDO_FIXED_USB_COMM)>
                         * When the motherboard acts as Sink, the list of voltage/current
that the motherboard can support.
                         * If there is a PD fast-charging requirement, sink-pdos
configuration depends on the maximum voltage/current of charger ic charging input and the
motherboard's endurance
                         * If the voltage is too high, it may burn the motherboard;
communicate with the hardware engineer for this detail.
                         * Below is the configuration for the maximum charging
voltage(20v)/current(3A) supported by the motherboard; modify according to hardware design
and actual requirements.
                         * For example, if the motherboard only supports a maximum charging
voltage(12v)/current(3A), remove 15v/3A and 20V/3A.
                         */
                        sink-pdos = <PDO_FIXED(5000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(9000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(12000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(15000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(20000, 3000, PDO_FIXED_USB_COMM)>;
                         /* If there is no PD fast-charging requirement, the sink-pdos
configuration can be as follows. */
                        sink-pdos = <PDO_FIXED(5000, 2000, PDO_FIXED_USB_COMM)>;
                        /* Charging power(op-sink-microwatt) = max_vol(mV) * max_cur(mA),
use default */
                        op-sink-microwatt = <10000000>;
                };
        };
};

&pinctrl {
        husb311 {
                husb311_int: husb311-int {
                        rockchip,pins = <X RK_PXX RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };

        usb {
                otg_vbus_drv: otg-vbus-drv {
                        /* Optional, if there is no vcc_otg_vbus, this configuration is not
needed */
                        rockchip,pins = <RK_XX RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};

/* Enable PMIC */
bq25700: bq25700@6b {
        compatible = "ti,bq25703";
        reg = <0x6b>;
        extcon = <&usbc0>; /* Configure extcon property to receive TCPM driver's PD notifier
*/
        ......
};

/* Enable USB2.0 PHY */
&u2phy0 {
        status = "okay";
        extcon = <&usbc0>; /* Configure extcon property to receive TCPM driver's Type-C DRD
notifier */
};
/* Enable USB2.0 PHY OTG port */
&u2phy0_otg {
        rockchip,dis-u2-susphy; /* Optional, used to disable the PHY's dynamic suspend
function to improve USB hot-plug stability */
        status = "okay";
};

/* Enable USB3 controller parent node */
&usbdrd30 {
        status = "okay";
};

/* Enable USB3 controller child node */
&usbdrd_dwc3 {
        status = "okay";
        extcon = <&usbc0>; /* Configure extcon property to receive TCPM driver's Type-C DRD
notifier */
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

#### 3.4.3 Configuration des DTS Linux-5.10 RK3566 Type-C USB 2.0 + FUSB302 {#343-linux-510-rk3566-type-c-usb-20--fusb302-dts-configuration}

Le pilote Type-C Linux-5.10 utilise le cadre standard de TCPM, et la différence la plus significative par rapport aux versions Linux-4.19 et précédentes du noyau est que le pilote Type-C Linux-5.10 utilise le mécanisme de point distant et l'enregistrement des fonctions de rappel, remplaçant le mécanisme extcon précédent. Par conséquent, dans la configuration DTS liée à Linux-5.10 Type-C, la propriété "extcon" n'est plus requise. En prenant comme exemple l'adaptation RK3566 du pilote FUSB302, la configuration de référence pour Linux-

5.10 Le DTS est le suivant:

```text
/* Configure VBUS gpio regulator for Type-C USB Host mode VBUS 5V output control */
vbus_typec: vbus-typec-regulator {
        compatible = "regulator-fixed";
        enable-active-high;
        gpio = <&gpiox RK_PXX GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_typec0_en>;
        regulator-name = "vbus_typec";
        vin-supply = <&vcc5v0_sys>;
};

/* Configure FUSB302 chip hardware information */
&i2cX { /* Modify according to the actual hardware design of FUSB302 I2C */
        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                interrupt-parent = <&gpix>; /* Modify according to the actual GPIO
connection of FUSB302 INT */
                interrupts = <RK_PXX IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus_typec>;
                status = "okay";

                ports {
                        #address-cells = <1>;
                        #size-cells = <0>;
                        /* Used to associate USB controllers to implement USB role switching
functionality */
                        port@0 {
                                reg = <0>;
                                usbc0_role_sw: endpoint@0 {
                                        remote-endpoint = <&dwc3_role_switch>;
                                };
                        };
                };

                usb_con: connector { /* Used to describe PD protocol-related information */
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
                };
        };
};

/* Enable Type-C0 USB2.0 PHY */
&u2phy0 {
        status = "okay";
};

&u2phy0_otg {
        rockchip,dis-u2-susphy; /* Optional, used to disable the PHY's dynamic suspend entry
feature, improving USB hot-plug stability */
        status = "okay";
};

/* Enable USB3 controller parent node */
&usbdrd30 {
        status = "okay";
};

/* Enable USB3 controller child node */
&usbdrd_dwc3 {
        status = "okay";
        usb-role-switch; /* Used to enable DWC3 driver to register USB Role Switch callback
functions */
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                dwc3_role_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_role_sw>; /* Associate with FUSB302 to
implement USB role switching functionality */
                };
        };
};

&pinctrl {
        usb-typec {
                usbc0_int: usbc0-int { /* Configure FUSB302 driver's interrupt gpio pinctrl
*/
                        rockchip,pins = <X RK_PXX RK_FUNC_GPIO &pcfg_pull_up>;
                };

                vcc5v0_typec0_en: vcc5v0-typec0-en { /* Configure FUSB302 driver's VBUS gpio
pinctrl */
                        rockchip,pins =
                                <X RK_PXX RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};
```

#### 3.4.4 Configuration de DTS Linux-5.10 RK3566 Type-C USB 2.0 + HUSB311 {#344-linux-510-rk3566-type-c-usb-20--husb311-dts-configuration}

Remplacer la puce FUSB302 par la puce HUSB311, et simplement modifier en fonction de Linux-5.10 RK3566 Type-C USB

2.0 + FUSB302 DTS Configuration. Voir les modifications :

```text
/* Configure the external Type-C controller chip HUSB311 */
&i2cx {
        usbc0: husb311@4e {
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                ......
        };
};
```

### 3.5 Configuration USB VBUS {#35-usb-vbus-configuration}

Le circuit de commande USB VBUS de la plateforme Rockchip a principalement trois schémas[3]:

1. Utiliser GPIO pour contrôler la tension d'alimentation Vbus 5V;

2. Utiliser le PICM (comme RK809/RK817/RK818) pour produire la tension d'alimentation Vbus 5V;

3. Après avoir allumé, le matériel produit directement la tension d'alimentation Vbus 5V sans avoir besoin de contrôle logiciel, généralement utilisée pour les interfaces USB Host; Le SDK RK356x utilise principalement le premier schéma, prenant comme exemple les ports OTG et HOST de la configuration VBUS de RK3568 EVB:

```text
vcc5v0_host: vcc5v0-host-regulator {
        compatible = "regulator-fixed";
        enable-active-high;
        gpio = <&gpio0 RK_PA6 GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
        regulator-name = "vcc5v0_host";
        regulator-always-on; /* Host Vbus is always powered, so the configuration attribute
is regulator-always-on */
};

vcc5v0_otg: vcc5v0-otg-regulator {
        compatible = "regulator-fixed";
        enable-active-high;
        gpio = <&gpio0 RK_PA5 GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_otg_en>;
        regulator-name = "vcc5v0_otg";
};

&pinctrl {
        usb {
                vcc5v0_host_en: vcc5v0-host-en {
                        rockchip,pins = <0 RK_PA6 RK_FUNC_GPIO &pcfg_pull_none>;
                };

                vcc5v0_otg_en: vcc5v0-otg-en {
                        rockchip,pins = <0 RK_PA5 RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};

/* Note: The host controls the vbus attribute as phy-supply */
&u2phy0_host {
        phy-supply = <&vcc5v0_host>;
        status = "okay";
};

/* Note: The otg controls the vbus attribute as vbus-supply */
&u2phy0_otg {
        vbus-supply = <&vcc5v0_otg>;
        status = "okay";
};

&u2phy1_host {
        phy-supply = <&vcc5v0_host>;
        status = "okay";
};

&u2phy1_otg {
        phy-supply = <&vcc5v0_host>;
        status = "okay";
};
```

### 3.6 Considérations concernant la configuration DT USB Linux {#36-considerations-for-linux-usb-dt-configuration}

#### 3.6.1 Attributs importants de l'explication USB DT {#361-important-attributes-of-usb-dt-explanation}

##### 3.6.1.1 USB 3.1 Propriétés du contrôleur DT {#3611-usb-31-controller-dt-properties}

1. "snps,dis_rxdet_inp3_quirk": Une propriété unique du contrôleur USB 3.1 RK356x, utilisé pour désactiver la fonction de détection du récepteur (Rx-detect) dans l'état P3. Après avoir ajouté cette propriété, lors de la détection du récepteur, l'état USB3 PHY passera d'abord de P3 à P2, et une fois la détection du récepteur (qui prend environ 30us) terminée, l'état PHY reviendra à P3. Cette propriété peut résoudre des problèmes de compatibilité avec certains lecteurs USB3 qui ne peuvent pas être reconnus.

2. "snps,dis_u2_susphy_quirk" : Configure le contrôleur USB 3.1 pour ne pas suspendre automatiquement le PHY USB2. Dans les scénarios où USB 3.1 est obligé d'utiliser comme USB 2.0, cette propriété doit être ajoutée; sinon, elle peut conduire à une fonctionnalité USB2 anormale. Dans d'autres scénarios, l'ajout de cette propriété n'affectera pas la fonctionnalité USB mais augmentera la consommation d'énergie dans les scénarios USB autosuspend.

3. "snps,usb2-lpm-disable": Configure le contrôleur USB 3.1 pour désactiver la fonction USB2 LPM. Dans les scénarios où USB 3.1 est forcé d'utiliser comme USB 2.0, cette propriété doit être ajoutée pour être compatible avec les lecteurs USB qui ne prennent pas en charge USB2 LPM.

4. "usb-role-switch": utilisé uniquement pour Linux-5.10 et lorsque l'interface physique USB est une interface Type-C standard (avec une puce de contrôleur PD), et que la propriété dr_mode doit être configurée comme "otg"; si dr_mode n'est pas en mode "otg", ne pas configurer "usb-role-switch".

5. "extcon": l'une des fonctions principales est de changer dynamiquement le mode OTG, adapté au matériel

conceptions de circuits avec interfaces Type-C non standard (avec puce de contrôleur PD), telles que les interfaces Micro USB ou les interfaces Type-A, et dans les solutions où le contrôleur est configuré en mode "otg", pour obtenir un changement dynamique du mode OTG.

##### 3.6.1.2 Propriétés de USB2 PHY DT {#3612-usb2-phy-dt-properties}

1. "vbus-fourniture" et "phy-fourniture": les deux propriétés sont utilisées pour contrôler la sortie de 5V VBUS, mais elles ont des scénarios d'utilisation différents. "vbus-fourniture" est utilisé pour le port OTG, supportant le changement dynamique de VBUS. "phy-fourniture" est utilisé pour le port USB2 HOST, où VBUS 5V est toujours activé après que le système se soit mis en marche;

2. "rockchip,vbus-toujours-on": Cette propriété est utilisée pour les interfaces OTG où VBUS est constamment alimenté. L'ajout de cette propriété peut résoudre des problèmes avec les périphériques USB (par exemple, USB ADB) non reconnus. Cependant, il va également désactiver la fonction autosuspend USB2 PHY, augmentant la consommation dynamique d'énergie d'exécution de la USB2 PHY;

3. "rockchip,dis-u2-susphy", désactive la capacité du pilote USB2 PHY à entrer dynamiquement en mode suspendu. Ceci est principalement utilisé dans les solutions USB 2.0 uniquement pour maintenir l'horloge de sortie USB2 PHY à la commande USB.

##### 3.6.1.3 Propriétés USB 3.0/SATA/QSGMII ComboPHY DT {#3613-usb-30sataqsgmii-combophy-dt-properties}

1. "rockchip,dis-u3otg0-port": Désactive le port racine USB3 de USB3_OTG0, utilisé pour les scénarios où USB3_OTG0 est forcé d'utiliser USB 2.0;

2. "rockchip,dis-u3otg1-port": Désactive le port racine USB3 de USB3_HOST1, utilisé pour les scénarios où USB3_HOST1 est forcé d'utiliser USB 2.0.

## 4. Commandes de commutation USB en mode OTG RK356x {#4-rk356x-usb-otg-mode-switching-commands}

Le SDK RK356x prend en charge le passage de l'USB 2.0/3.0 OTG en mode Host ou Périphérique par des méthodes logicielles, indépendamment du niveau d'identification OTG ou de l'interface Type-C dans le circuit matériel USB. Linux-4.19/5.10 Commandes de commutation de mode OTG USB (Legacy)

```text
#1.Force host mode
  echo host > /sys/devices/platform/fe8a0000.usb2-phy/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/fe8a0000.usb2-phy/otg_mode
#3.Force otg mode
  echo otg > /sys/devices/platform/fe8a0000.usb2-phy/otg_mode
```

Linux-5.10 Kernel Nouvelles commandes de commutation

```text
#1.Force host mode
  echo host > /sys/kernel/debug/usb/fcc00000.usb/mode
#2.Force peripheral mode
  echo device > /sys/kernel/debug/usb/fcc00000.usb/mode
```

Note : Les nouvelles commandes de commutation ajoutées dans le noyau Linux-5.10 peuvent traiter les limitations d'utilisation des anciennes commandes de commutation (qui dépendent de la configuration correcte de l'attribut "extcon" dans le DTS USB).

## 5. Liste de support des puces de contrôleur de type C {#5-type-c-controller-chip-support-list}

Tableau 5-1 Liste de soutien pour puces de contrôleur de type C

| Modèle de puce de contrôleur de type C | Linux-4.4 | Linux-4.19 | Linux-5.10 | Descriptif |
| --- | --- | --- | --- | --- |
| FUSB302 | Pris en charge | Pris en charge | Pris en charge | Le plus couramment utilisé sur les plateformes RK |
| ET7301B | Pris en charge | Pris en charge | Pris en charge | Entièrement compatible avec le matériel et les logiciels de FUSB302note1 |
| ET7303 | Non pris en charge | Pris en charge | Pris en charge | Matériel compatible avec FUSB302, pilote logiciel très similaire à RT1711note2 |
| HUSB311 | Non pris en charge | Pris en charge | Pris en charge | Recommandé pour une utilisation prioritaire Matériel compatible avec FUSB302, mais le pilote logiciel n'est pas compatiblenote3 |
| RT1711H | Non pris en charge | Pris en charge | Pris en charge | Matériel compatible avec FUSB302, pilote logiciel très similaire à ET7303note4 |
| ANX7411 | Non pris en charge | Non pris en charge | Dans le débogage | Adaptation RK3588 en cours |
| WUSB3801 | SDK Non supporté, utilisé dans certains projets | Non pris en charge | Non pris en charge | Un mécanisme de communication à fil unique personnalisé, taux d'erreur élevé, ne peut garantir une communication stable. |

Note 1.

Linux-4.4 ne supporte pas le cadre logiciel TCPM, il ne peut donc supporter que FUSB302/ET7301B. Les deux peuvent être remplacés directement sans qu'il soit nécessaire de modifier le matériel ou le logiciel; Linux-4.19/5.10 prend en charge le cadre logiciel et le protocole TCPCI, théoriquement compatibles avec toutes les puces de contrôleur Type-C conçues selon la norme TCPCI (par exemple ET7303/HUSB311/RT1711H); note2. Le petit paquet ET7303 (il est entendu que l'usine originale ne fournit pas actuellement un gros paquet) a été vérifié sur la plate-forme RK. Le noyau doit activer séparément CONFIG_TYPEC_ET7303 et la configuration détaillée du DTS se référer aux sections Linux-4.19 RK3566 Type-C USB

2.0 + HUSB311 DTS Configuration et Linux-5.10 RK3566 Type-C USB 2.0 + HUSB311 DTS Configuration, parce que HUSB311 et ET7303 ont toutes deux des adresses de périphérique I2C de 0x4E, la configuration DTS est fondamentalement la même, seul le nom du noeud et compatible = "etek,et7303" attribut doit être modifié. note3. Le noyau doit activer CONFIG_TYPEC_HUSB311 séparément, et la configuration DTS détaillée se référer aux sections Linux-4.19 RK3566 Type-C USB 2.0 + HUSB311 DTS Configuration et Linux-

5.10 Configuration du DTS USB 2.0 + HUSB311 de type XXZ RK3566. note4. RT1711H est compatible avec FUSB302/ET7303, et le pilote logiciel est très similaire à ET7303. Le noyau doit activer CONFIG_TYPEC_RT1711H séparément, et la configuration DTS est fondamentalement la même que HUSB311/ET7303, avec des adresses de périphérique I2C toutes deux 0x4E, seul le nom du noeud et l'attribut compatible = "richtek,rt1711h" doivent être modifiés.

## 6. Références {#6-references}

1. Spécifications universelles de câble et de connecteur de type C pour bus série

2. Guide de développement Rockchip USB CN

3. Rockchip RK3399 Guide de développement USB CN

4. kernel/Documentation/devicetree/bindings/usb/generic.txt

5. kernel/Documentation/devicetree/bindings/usb/dwc3.txt

6. noyau/Documentation/devicetree/liants/usb/puce à roche,dwc3.txt

7. kernel/Documentation/devicetree/bindings/usb/usb-ehci.txt

8. kernel/Documentation/devicetree/bindings/usb/usb-ohci.txt

9. kernel/Documentation/devicetree/bindings/phy/phy-rockchip-naneng-combphy.txt

10. kernel/Documentation/devicetree/bindings/phy/phy-rockchip-inno-usb2.txt

{% endraw %}
