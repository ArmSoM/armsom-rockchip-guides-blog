---
title: 'Guide de développeur USB Linux Rockchip: Contrôleurs, PHY, DTS et dépannage'
description: 'Guide de développement USB Linux Rockchip : Contrôleurs, PHY, DTS et dépannage · V2.4.0 / V2.4.1'
excerpt: 'Guide de développeur USB Linux Rockchip: Contrôleurs, PHY, DTS et dépannage'
translation_key: 160-rockchip-linux-usb
slug: 160-rockchip-linux-usb
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- Linux
- PHY
- DWC2
- DWC3
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Référence de la plate-forme: fournisseur RK-KF-YF-096, chinois V2.4.0 et anglais V2.4.1, couvrant Rockchip non-MCU SoCs et Linux 4.4+ BSPs. Vérifier les données SoC, SDK/BSP, patchs du noyau, instance de contrôleur, PHY/IOMUX, circuits de puissance et de carte. Les cartes de correspondance ArmSoM ne sont pas confirmées; aucune validation matérielle n'a été effectuée. Les commandes, les formes d'onde et les demandes de prestations sont des exemples de fournisseurs, et non des mesures ArmSoM. Le corps chinois conserve sa source et ajoute des informations en anglais seulement; EN/RU/DE utilise le corps anglais plus les ajouts en chinois seulement. Les exemples de sources différentes ne sont pas remplacés silencieusement : l'appendice de code d'autres sources conserve des exemples uniques. ZH utilise des chiffres chinois; EN/RU/DE utilise des chiffres anglais, dont certains contiennent encore des étiquettes chinoises.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

<!-- en PDF p.8; unit 0 -->

## 1. Aperçu général {#1-overview}

<!-- en PDF p.8; unit 1 -->

### 1.1 Solution de contrôleurs USB RK {#11-rk-usb-controllers-solution}

<!-- en PDF p.8; unit 2 -->

Rockchip SoC a généralement plusieurs contrôleurs USB intégrés, et différents contrôleurs sont indépendants les uns des autres. Veuillez obtenir des informations détaillées dans la puce TRM. Comme certains contrôleurs USB ont des limites d'utilisation, il est important de clarifier les exigences du schéma et les limites du contrôleur avant de déterminer le schéma de conception de USB. Les contrôleurs USB intégrés de chaque puce sont présentés dans le tableau 1-1. Tableau 1-1 Liste des contrôleurs USB

<!-- en PDF p.9; unit 3 -->

| Puce | HÔTE USB 2.0 (EHCI et OHCI) | CISP USB (EHCI) | USB 2.0/3.0 OTG (DWC3/xHCI) | USB 2.0 OTG (DWC2) |
| --- | --- | --- | --- | --- |
| RK3399Pro | 2 | 1 | 2 | 0 |
| RK3399 | 2 | 1 | 2 | 0 |
| RK3368 | 1 | 1 | 0 | 1 |
| RK3366 | 1 | 0 | 1 | 1 |
| RK3328 | 1 | 0 | 1 | 1 |
| RK3288 | 0 | 1 | 0 | 2 (HOST+OTG) |
| RK3228 | 3 | 0 | 0 | 1 |
| RK312X | 1 | 0 | 0 | 1 |
| RK3188 | 1 | 1 | 0 | 1 |
| RK30XX | 1 | 0 | 0 | 1 |
| RK3308 | 1 | 0 | 0 | 1 |
| RK3326 | 0 | 0 | 0 | 1 |
| RK1808 | 1 | 0 | 1 | 0 |
| RK1108 | 1 | 0 | 0 | 1 |
| PX30 | 1 | 0 | 0 | 1 |
| RV1103 | 0 | 0 | 1 (OTG 2.0) | 0 |
| RV1103B | 0 | 0 | 1 (OTG 2.0) | 0 |
| RV1106 | 0 | 0 | 1 (OTG 2.0) | 0 |
| RV1109 | 1 | 0 | 1 (OTG 2.0) | 0 |
| RV1126 | 1 | 0 | 1 (OTG 2.0) | 0 |
| RV1126B | 1 | 0 | 1 (OTG 3.0) | 0 |
| RK3506 | 0 | 0 | 0 | 2 x OTG 2.0 |
| RK3528 | 1 | 0 | 1 (OTG 3.0) | 0 |
| RK3562 | 1 | 0 | 1 (OTG 3.0) | 0 |
| RK3576 | 0 | 0 | 2 (OTG 3.0) | 0 |
| RK3566 | 2 | 0 | 2 (OTG 2.0 + Hôte 3.0) | 0 |
| RK3568 | 2 | 0 | 2 (OTG 3.0+ Hôte 3.0) | 0 |

<!-- en PDF p.10; unit 4 -->

| Puce | HÔTE USB 2.0 (EHCI et OHCI) | CISP USB (EHCI) | USB 2.0/3.0 OTG (DWC3/xHCI) | USB 2.0 OTG (DWC2) |
| --- | --- | --- | --- | --- |
| RK3588 | 2 | 0 | 3 (2 x OTG 3.0 + 1 x Hôte 3.0) | 0 |
| RK3588S | 2 | 0 | 2 (1 x OTG 3.0 + 1 x Hôte 3.0) | 0 |

<!-- en PDF p.10; unit 5 -->

Remarque :

<!-- en PDF p.10; unit 6 -->

1. Dans le tableau, le nombre N indique qu'il prend en charge les contrôleurs USB indépendants N.

<!-- en PDF p.10; unit 7 -->

2. Dans le tableau, « EHCI/OHCI » indique que le contrôleur USB intègre le contrôleur EHCI et le contrôleur OHCI. « DWC3/xHCI » indique que le contrôleur USB intègre le contrôleur DWC3 et le contrôleur xHCI.

<!-- en PDF p.10; unit 8 -->

3. RK3288 prend en charge deux contrôleurs indépendants DWC2. Un DWC2 prend en charge la fonction OTG et l'autre DWC2 ne prend en charge que la fonction Host.

<!-- en PDF p.10; unit 9 -->

4. RV1103/RV1106/RV1109/RV1126/RK3566 Le contrôleur DWC3 prend uniquement en charge OTG 2.0, pas de prise en charge OTG 3.0, le taux de transfert maximal est 480 Mb/s (haute vitesse).

<!-- en PDF p.10; unit 10 -->

5. La différence entre les modules USB de RK3588 et RK3588S est que RK3588S ne supporte pas le type-C1 (1 x contrôleur OTG USB 3.0 + 1 x contrôleur DP + 1 x USB3.0/DP combo PHY + 1 x contrôleur USB 2.0 PHY).

<!-- en PDF p.10; unit 11 -->

6. Le contrôleur RK3588 et RK3588S Host 3.0 (interface USB30_2) ne prend en charge que USB 3.0 et non compatible vers le bas avec USB 2.0.

<!-- en PDF p.10; unit 12 -->

7. RV1103/RV1103B/RV1106 USB PHY ne supporte pas OTG_ID et ne supporte donc pas automatiquement le commutateur de périphérique/mode d'accueil OTG par le matériel. Si vous voulez changer de mode OTG, veuillez consulter le chapitre Commandes communes USB pour changer de mode OTG par logiciel.

<!-- en PDF p.10; unit 13 -->

8. Le RK3506 prend en charge deux contrôleurs OTG DWC2 entièrement fonctionnels, qui peuvent être appliqués aux formes de produits dual Device, mais seul OTG0 supporte la détection de charge BC1.2 et la détection de déconnexion de prise chaude de l'appareil. De plus, le matériel et le logiciel du SDK RK3506 peuvent supporter l'utilisation de GPIO pour détecter la tension VBUS et ID comme alternative aux broches USB PHY VBUSDET et OTG_ID.

<!-- en PDF p.10; unit 14 -->

### 1.2 Hôte USB 2.0 {#12-usb-20-host}

<!-- en PDF p.10; unit 15 -->

Spécifications compatibles Spécification universelle de bus série, Révision 2.0 spécification améliorée du contrôleur d'hôte (EHCI), Révision 1.0 spécification ouverte du contrôleur d'hôte (OHCI), Révision 1.0a Fonctions Support à haute vitesse(480Mbps), pleine vitesse(12Mbps) et basse vitesse(1.5Mbps). Le diagramme de bloc du contrôleur USB 2.0 Host est illustré à la figure 1-1.

<!-- en PDF p.11; unit 16 -->

![Figure technique source anglaise, PDF p.11](/docs/rockchip-linux-usb/assets/en-p011-figure-01.webp)

<!-- en PDF p.11; unit 17 -->

Figure 1-1 Schéma de bloc du contrôleur d'hôte USB 2.0

<!-- en PDF p.11; unit 18 -->

### 1.3 USB 2.0 OTG {#13-usb-20-otg}

<!-- en PDF p.11; unit 19 -->

Spécifications compatibles Universal Serial Bus Spécification, Révision 2.0 Caractéristiques Supporte le mode hôte et le mode périphérique Prise en charge de la détection OTG ID, et bascule automatiquement entre le mode hôte et le mode périphérique par statut ID Ne supporte pas les protocoles ADP/SRP/HNP Prise en charge de la vitesse élevée, de la vitesse totale et de la vitesse basse en mode hôte, et ne prend en charge que la vitesse élevée et la vitesse totale en mode périphérique Prise en charge 9 canaux en mode hôte 9 Paramètres du mode périphérique en plus du paramètre de contrôle 0, 4 in, 3 sorties et 2 entrées/sorties Un 1024x35 bits FIFO Interne DMA avec fonction de diffusion/collecte Prise en charge de l'allocation de mémoire dynamique de la FIFO basée sur un paquet pour l'utilisation flexible et efficace de RAM Support dynamique FIFO size Support Charge batterie dans le rôle du périphérique Support Uart Bypass Mode

<!-- en PDF p.12; unit 20 -->

![Figure technique de source anglaise, PDF p.12](/docs/rockchip-linux-usb/assets/en-p012-figure-01.webp)

<!-- en PDF p.12; unit 21 -->

Figure 1-2 Schéma de bloc USB 2.0 OTG

<!-- en PDF p.12; unit 22 -->

### 1.4 USB 3.0 OTG {#14-usb-30-otg}

<!-- en PDF p.12; unit 23 -->

Spécifications compatibles Universal Serial Bus 3.0 Spécification, Révision 1.0 Universal Serial Bus Spécification, Révision 2.0 eXtensible Host Controller Interface pour Universal Serial Bus (xHCI), Révision 1.1 DWC3 Caractéristiques Contrôle/Bulk(y compris le flux)/Interrupt/IsochronousTransfer Transfert simultané IN et OUT pour USB 3.0, jusqu'à 8Gbps bande passante Descripteur Caching et données Pré-détecteur USB 3.0 Caractéristiques du périphérique Jusqu'à 7 paramètres IN, y compris le paramètre de contrôle 0 Jusqu'à 6 paramètres OUT, y compris le paramètre de contrôle 0 Jusqu'à 13 ressources de transfert de paramètres, Chaque paramètre est utilisé pour chaque paramètre Configuration flexible des paramètres pour plusieurs applications/modes de configuration USB Gestion matérielle des paramètres ERDY et rafale en vrac par flux avec contrôleur initiant automatiquement le mouvement des données Paramètres isochrones avec des données isochrones dans les tampons de données Descripteur flexible avec un ensemble riche de fonctionnalités pour supporter la modération interruptive du tampon, les transferts multiples, isochrones, contrôle, et support de la mémoire partagée USB 3.0 Dual-Role Device(DRD) Caractéristiques Fonctionnement du périphérique statique Fonctionnement statique de l'hôte USB 3.0/USB 2.0 OTG Un périphérique et un périphérique B basé sur l'ID UFP/DFP et l'échange de rôles de données Défini dans la spécification USB TypeC Ne prend pas en charge le protocole de demande de session USB 3.0/USB 2.0 OTG (SRP), le protocole de négociation hôte (HNP) et

<!-- en PDF p.13; unit 24 -->

Role Swap Protocol(RSP) USB 3.0 xHCI Caractéristiques de l'hôte Support jusqu'à 64 périphériques Support 1 interrupteur Support 1 port USB 2.0 et 1 port Super-Speed Trafic USB 3.0/USB 2.0 concurrent, jusqu'à 8.48Gbps bande passante Support standard ou open-source xHCI et pilote de classe Support xHCI Capacité de débogage

<!-- en PDF p.13; unit 25 -->

![Figure technique source anglaise, PDF p.13](/docs/rockchip-linux-usb/assets/en-p013-figure-01.webp)

<!-- en PDF p.13; unit 26 -->

Figure 1-3 Schéma de bloc USB 3.0 OTG

<!-- en PDF p.13; unit 27 -->

### 1,5 USB 2.0 PHY {#15-usb-20-phy}

<!-- en PDF p.13; unit 28 -->

Le PHY USB 2.0 prend en charge deux conceptions, un port et deux ports. La figure 1-4 ci-dessous est un diagramme de blocs qui supporte deux ports.

<!-- en PDF p.14; unit 29 -->

![Figure technique source anglaise, PDF p.14](/docs/rockchip-linux-usb/assets/en-p014-figure-01.webp)

<!-- en PDF p.14; unit 30 -->

Figure 1-4 Port d'hôte de diagramme de bloc USB 2.0 PHY : connectez-vous à la commande USB 2.0 Host via le port OTG UTMI+ : connectez-vous à la commande USB 3.0 OTG ou au module logique USB 2.0 de la commande USB 2.0 OTG via UTMI+

<!-- en PDF p.14; unit 31 -->

### 1.6 Type C USB 3.0 PHY {#16-type-c-usb-30-phy}

<!-- en PDF p.14; unit 32 -->

Support USB 3.0 (SuperSpeed seulement) Support DisplayPort 1.3 (RBR, HBR et HBR2 uniquement) Support DisplayPort Aux canaux Assistance USB TypeC et DisplayPort Alt Mode SupportDisplayPort Alt Mode sur les pinassignations TypeC A, B, C, D, E et F Support Orientation normale et rabattable

<!-- en PDF p.14; unit 33 -->

![Figure technique source anglaise, PDF p.14](/docs/rockchip-linux-usb/assets/en-p014-figure-02.webp)

<!-- en PDF p.14; unit 34 -->

Figure 1-5 Diagramme de bloc de PHY de type C

<!-- en PDF p.15; unit 35 -->

## 2. Circuits et signaux matériels {#2-hardware-circuits-and-signals}

<!-- en PDF p.15; unit 36 -->

### 2.1 Circuits de matériel d'accueil USB 2.0 {#21-usb-20-host-hardware-circuits}

<!-- en PDF p.15; unit 37 -->

Ce chapitre présente la conception du circuit matériel et le signal de l'USB 2.0 HOST. Selon le type de USB

<!-- en PDF p.15; unit 38 -->

### 2.0 PHY utilisé, il peut être divisé en circuit matériel USB 2.0 HOST et circuit matériel USB 2.0 HSIC. {#20-phy-used-it-can-be-divided-into-common-usb-20-host-hardware-circuit-and-usb-20-hsic-hardware-circuit}

<!-- en PDF p.15; unit 39 -->

#### 2.1.1 Circuit matériel commun USB 2.0 {#211-usb-20-host-common-hardware-circuit}

<!-- en PDF p.15; unit 40 -->

USB 2.0 fonctionne à l'horloge 480MHz, il est suggéré que la largeur des lignes USB 2.0 DP/DM soit 7-8 MIL et 90 ↓ différentiel d'impédance. Il est préférable de placer la couche de surface et de couvrir le sol, et aucune source d'interférence sur le bord et aucune autre ligne de signal sur les couches supérieure et inférieure droite. Exemple (USB 2.0 conception de circuit matériel HOST de RK3399 SoC). Les broches SoC du contrôleur USB 2.0 Host sont montrées à la figure 2-1

<!-- en PDF p.15; unit 41 -->

![Figure technique source anglaise, PDF p.15](/assets/localized/figures/en/06232ec8ecf5a61a05d3.webp)

<!-- en PDF p.15; unit 42 -->

Figure 2-1 Pin HOST USB 2.0 dans SoC Le circuit de commande et le circuit d'interface de VBUS USB 2.0 hôte sont représentés dans les figures 2-2 et 2-3

<!-- en PDF p.16; unit 43 -->

![Figure technique source anglaise, PDF p.16](/docs/rockchip-linux-usb/assets/en-p016-figure-01.webp)

<!-- en PDF p.16; unit 44 -->

Figure 2-2 Circuit de commande et d'interface VBUS USB 2.0 Host

<!-- en PDF p.16; unit 45 -->

![Figure technique source anglaise, PDF p.16](/docs/rockchip-linux-usb/assets/en-p016-figure-02.webp)

<!-- en PDF p.16; unit 46 -->

Figure 2-3 Pignon de contrôleur USB 2.0 Host VBUS GPIO

<!-- en PDF p.16; unit 47 -->

#### 2.1.2 Circuit matériel USB 2.0 HSIC {#212-usb-20-hsic-hardware-circuit}

<!-- en PDF p.16; unit 48 -->

HSIC (High Speed Inter Chip) utilise le signal DDR 240 MHz, donc le taux de transmission est 480 Mbps, le même que USB 2.0, et l'impédance de ligne typique est 50 ↓. Il est suggéré que la longueur maximale de la ligne ne dépasse pas 10 cm sur le PCB. Comme le montre la figure 2-4, USIC_STROBE est une ligne de signal DDR 240MHz, USIC_DATA est une ligne de données. La tension d'alimentation est uniquement 0.9V et 1.2V, et la tension standard de transmission de signal est 1.2V, qui a une consommation d'énergie inférieure à USB 2.0 PHY. Exemple (conception de circuit matériel USB 2.0 HSIC de RK3399 SoC)

<!-- en PDF p.16; unit 49 -->

![Figure technique source anglaise, PDF p.16](/docs/rockchip-linux-usb/assets/en-p016-figure-03.webp)

<!-- en PDF p.16; unit 50 -->

Figure 2-4 Picot HSIC USB 2.0 en SoC

<!-- en PDF p.16; unit 51 -->

### 2.2 Circuits matériels USB OTG {#22-usb-otg-hardware-circuits}

<!-- en PDF p.16; unit 52 -->

#### 2.2.1 Circuit matériel USB 2.0 OTG {#221-usb-20-otg-hardware-circuit}

<!-- en PDF p.16; unit 53 -->

Signaux matériels USB 2.0 OTG: OTG_DP/OTG_DM: Signal différentiel USB D+/D-, doivent placer la résistance de la série 2.2. USB_DET: Signal d'entrée, utilisé pour le mode périphérique OTG pour déterminer s'il faut se connecter à un chargeur hôte ou USB. Par défaut, 0V est de niveau bas. Si vous vous connectez à un chargeur Host ou USB, le niveau élevé est de 3.0~3.2 V.

<!-- en PDF p.17; unit 54 -->

USB_ID: Signal d'entrée, utilisé pour déterminer s'il faut passer en mode Host ou Périphérique. Par défaut, 1.8V (pull-up inside chip), est de haut niveau et OTG fonctionne en mode périphérique. Le USB_ID sera tiré vers le sol si il est connecté au câble OTG-Host, et le pilote USB s'enclenchera en mode OTG vers Host si le niveau USB_ID passe de haute à basse tension. USB_RBIAS: Résistance de base de PHY USB 2.0. Comme la résistance de la résistance affectera l'amplitude du signal USB, veuillez donc suivre strictement la conception de la résistance du schéma de référence SDK. VCC5V0_OTG: Lorsque OTG fonctionne en mode périphérique, c'est le signal d'origine d'entrée de USB_DET. Lorsque OTG fonctionne en mode Host, il fournit VBUS 5V pour les périphériques USB. USB_AVDD_1V0/USB_AVDD_1V8/USB_AVDD_3V3: Alimentation pour USB 2.0 PHY. Alimentation USB 2.0 OTG PHY: USB_AVDD_1V0, USB_AVDD_1V8, USB_AVDD_3V3 Le circuit de référence USB 2.0 OTG complet est représenté dans les figures 2-5 ~ 2-8 (référence à PX30 EVB).

<!-- en PDF p.17; unit 55 -->

![Figure technique source anglaise, PDF p.17](/docs/rockchip-linux-usb/assets/en-p017-figure-01.webp)

<!-- en PDF p.17; unit 56 -->

Figure 2-5 Pin USB 2.0 OTG dans SoC

<!-- en PDF p.18; unit 57 -->

![Figure technique source anglaise, PDF p.18](/docs/rockchip-linux-usb/assets/en-p018-figure-01.webp)

<!-- en PDF p.18; unit 58 -->

Figure 2-6 Micro-interface USB 2.0 OTG

<!-- en PDF p.18; unit 59 -->

![Figure technique source anglaise, PDF p.18](/docs/rockchip-linux-usb/assets/en-p018-figure-02.webp)

<!-- en PDF p.18; unit 60 -->

Figure 2-7 Circuit USB 2.0 OTG_DET

<!-- en PDF p.19; unit 61 -->

![Figure technique source anglaise, PDF p.19](/docs/rockchip-linux-usb/assets/en-p019-figure-01.webp)

<!-- en PDF p.19; unit 62 -->

Figure 2-8 Circuit USB 2.0 OTG_DRV

<!-- en PDF p.19; unit 63 -->

#### 2.2.2 Circuit matériel USB 3.0 OTG {#222-usb-30-otg-hardware-circuit}

<!-- en PDF p.19; unit 64 -->

Le débit de transmission maximal d'OTG USB 3.0 est de 5Gbps, qui est compatible vers le bas avec la fonction OTG USB 2.0. L'interface physique est de type C ou de type A. L'OTG USB 3.0 prend en charge les lignes de signal différentiel à 4 fils jusqu'à 3 mètres et 11 pouces PCB. Afin d'éviter les interférences et de réduire les interférences électromagnétiques, le signal 5Gbps est transmis par un signal différentiel sur un câble long. La figure 2-9 ~ 2-14 est la conception de circuit connexe à Type-C USB 3.0 de la plate-forme RK3399.

<!-- en PDF p.19; unit 65 -->

![Figure technique source anglaise, PDF p.19](/docs/rockchip-linux-usb/assets/en-p019-figure-02.webp)

<!-- en PDF p.19; unit 66 -->

![Figure technique source anglaise, PDF p.19](/docs/rockchip-linux-usb/assets/en-p019-figure-03.webp)

<!-- en PDF p.20; unit 67 -->

![Figure technique source anglaise, PDF p.20](/docs/rockchip-linux-usb/assets/en-p020-figure-01.webp)

<!-- en PDF p.20; unit 68 -->

Figure 2-9 Définition de l'interface type-C

<!-- en PDF p.20; unit 69 -->

![Figure technique source anglaise, PDF p.20](/docs/rockchip-linux-usb/assets/en-p020-figure-02.webp)

<!-- en PDF p.20; unit 70 -->

Figure 2-10 Pin USB 3.0 OTG dans SoC

<!-- en PDF p.21; unit 71 -->

![Figure technique source anglaise, PDF p.21](/docs/rockchip-linux-usb/assets/en-p021-figure-01.webp)

<!-- en PDF p.21; unit 72 -->

Figure 2-11 Interface USB 3.0 OTG Type-C

<!-- en PDF p.21; unit 73 -->

![Figure technique source anglaise, PDF p.21](/docs/rockchip-linux-usb/assets/en-p021-figure-02.webp)

<!-- en PDF p.21; unit 74 -->

Figure 2-12 Circuit de détection USB 3.0 CC de type C (FUSB302)

<!-- en PDF p.21; unit 75 -->

![Figure technique source anglaise, PDF p.21](/docs/rockchip-linux-usb/assets/en-p021-figure-03.webp)

<!-- en PDF p.21; unit 76 -->

![Figure technique source anglaise, PDF p.21](/docs/rockchip-linux-usb/assets/en-p021-figure-04.webp)

<!-- en PDF p.21; unit 77 -->

Figure 2-13 Circuit de commande USB 3.0 VBUS-1 (commande par GPIO)

<!-- en PDF p.22; unit 78 -->

![Figure technique source anglaise, PDF p.22](/docs/rockchip-linux-usb/assets/en-p022-figure-01.webp)

<!-- en PDF p.22; unit 79 -->

Figure 2-14 Contrôle USB 3.0 VBUS-2 (contrôle par RK818)

<!-- en PDF p.22; unit 80 -->

### 2.3 Circuit de matériel USB GPIO {#23-usb-gpio-hardware-circuit}

<!-- en PDF p.22; unit 81 -->

Les scénarios d'utilisation USB GPIO incluent : VBUS Regulator GPIO : Utilisé pour la commande de tension VBUS en mode Host, pour la sortie ou l'arrêt de 5V ; VBUSDET GPIO : Utilisé pour la détection de la connexion à chaud en mode Device, pour la détection du niveau de tension USB VBUS, pour le contrôle de la logique de détection de charge USB et des stratégies de gestion de la consommation dynamique USB PHY ; OTG_ID GPIO : Utilisé pour la commutation dynamique entre les modes Device/Host, Utilisé pour les interfaces physiques Micro/Mini USB2.0. Si vous utilisez une interface physique de type C, un circuit de conversion CC à ID est nécessaire. Puisque la plateforme Rockchip est une méthode d'utilisation courante pour la régulateur VBUS, cette section ne décrit que la conception du circuit matériel pour les systèmes VBUSDET et OTG_ID GPIO. Pour les puces où les PIN VBUSDET et OTG_ID ne sont pas emballés (par exemple RK3506G), si le support pour la prise en charge de la prise à chaud et la commutation automatique entre les modes Device/Host basé sur les changements de niveau de tension d'identification d'interface physique USB est nécessaire, GPIO détection de VBUS USB et de niveau de tension d'identification est nécessaire.

<!-- en PDF p.22; unit 82 -->

#### 2.3.1 Conception du circuit de matériel USB VBUSDET GPIO {#231-usb-vbusdet-gpio-hardware-circuit-design}

<!-- en PDF p.22; unit 83 -->

VBUSDET GPIO est utilisé pour la détection de plug-up en mode Device, similaire à la PHY USB VBUSDET. Pour les puces où le PIN USB VBUSDET n'est pas emballé (par exemple RK3506G), le VBUSDET GPIO peut être considéré pour détecter des changements dans le niveau de tension de VBUS à l'interface physique USB, contrôler la logique de détection de charge USB et les stratégies de gestion de la consommation dynamique USB PHY. Évaluation des cas d'utilisation spécifique pour VBUSDET GPIO: Pour les puces où le PIN USB VBUSDET n'est pas emballé, VBUSDET GPIO n'est pas obligatoire, car le comportement d'initiation de connexion en mode périphérique ne dépend pas de VBUSDET GPIO; Scénarios nécessitant VBUSDET GPIO:

<!-- en PDF p.22; unit 84 -->

1. OTG en mode périphérique, nécessitant une fonctionnalité de détection de charge USB ou une gestion dynamique du mode PHY USB suspendu/normal pour réduire la consommation d'énergie opérationnelle;

<!-- en PDF p.22; unit 85 -->

2. OTG en mode périphérique, nécessitant la détection du comportement de déconnexion USB; Scénarios ne nécessitant pas VBUSDET GPIO:

<!-- en PDF p.22; unit 86 -->

1. Chips où le code PIN VBUSDET de l'USB PHY est emballé (par exemple RK3506B), pas de VBUSDET supplémentaire

<!-- en PDF p.23; unit 87 -->

GPIO est nécessaire;

<!-- en PDF p.23; unit 88 -->

2. OTG seulement en mode Host, pas d'exigence de mode de périphérique (sauf pour la gravure du firmware), pas de VBUSDET GPIO est nécessaire;

<!-- en PDF p.23; unit 89 -->

3. OTG en mode Device, mais sans la fonctionnalité de détection de charge USB et sans gestion dynamique de la consommation d'alimentation USB PHY (c.-à-d. permettant au système de fonctionner avec USB2 PHY toujours en mode Normal), VBUSDET GPIO peut être omis. Cependant, cela entraîne également l'incapacité de détecter le comportement de déconnexion USB. Si la détection du comportement de déconnexion USB est nécessaire, une modification manuelle du pilote du contrôleur USB est nécessaire, en fonction de l'interruption de suspension du contrôleur USB pour déterminer la déconnexion USB. En prenant comme exemple le schéma de conception matérielle RK3506G_EVB1, la conception du circuit VBUSDET GPIO est illustrée à la figure 2-15. Points à noter dans la conception du circuit: Un transistor est ajouté entre l'entrée de l'interface USB VBUS et VBUSDET GPIO, inversement du niveau de tension de l'entrée VBUS; Lorsque l'entrée de l'interface USB VBUS est à un niveau élevé, le GPIO correspondant est à un niveau faible; Lorsque l'entrée de l'interface USB VBUS est à un niveau bas, le GPIO correspondant est à un niveau élevé. Remarque : Le but de l'inversion du niveau de tension VBUS d'entrée est : Pour les appareils USB auto-alimentés, il peut empêcher le courant de fuite du VBUS de l'hôte vers le côté puce lorsque le périphérique n'est pas allumé, évitant ainsi les problèmes potentiels lorsque le périphérique USB est connecté à l'hôte.

<!-- en PDF p.23; unit 90 -->

![Figure technique source anglaise, PDF p.23](/docs/rockchip-linux-usb/assets/en-p023-figure-01.webp)

<!-- en PDF p.23; unit 91 -->

Figure 2-15 Schéma du circuit de matériel USB VBUSDET GPIO

<!-- en PDF p.23; unit 92 -->

#### 2.3.2 Conception du circuit matériel USB OTG_ID GPIO {#232-usb-otg_id-gpio-hardware-circuit-design}

<!-- en PDF p.23; unit 93 -->

Le OTG_ID GPIO est utilisé pour effectuer la commutation automatique entre les modes Device/Host et est généralement utilisé en conjonction avec les interfaces physiques Micro/Mini USB2.0. Si une interface physique de type C est utilisée, un circuit de conversion CC à ID est requis. Évaluation des cas d'utilisation spécifique pour OTG_ID GPIO:

<!-- en PDF p.24; unit 94 -->

Pour les puces où le code PIN d'ID de PHY USB n'est pas emballé, ID GPIO n'est pas obligatoire car la commutation entre les modes Device/Host peut également être réalisée par les commandes OTG décrites dans les commandes communes USB. Scénarios qui devraient prendre en compte ID GPIO: Il est nécessaire que l'OTG bascule entre les modes Device/Host et que le mode bascule automatiquement sur la base du câble USB inséré. Scénarios qui n'exigent pas l'utilisation de ID GPIO :

<!-- en PDF p.24; unit 95 -->

1. Les puces où le code PIN d'identification de l'USB PHY est emballé (par exemple RK3506B) ne nécessitent pas d'ID supplémentaire GPIO.

<!-- en PDF p.24; unit 96 -->

2. Bien que l'OTG ait besoin de passer d'un mode à l'autre, il est permis d'effectuer un changement dynamique entre les modes de l'appareil à l'autre par le biais de commandes de commutation logicielles. La figure 2-16 montre le schéma de conception matérielle RK3506G Test1 comme exemple, et le circuit de conception de circuit OTG_ID GPIO. Points à noter dans la conception du circuit: Aucune conception de circuit de traction n'est requise à l'extérieur pour l'identification. La conception de l'ID du câble standard USB est la suivante : L'ID du câble USB Device est laissé flottant ; l'ID du câble USB Host (OTG) est court-circuité vers GND, c'est-à-dire que l'ID est tiré bas, ce qui indique que l'OTG devrait fonctionner en mode Host. Pour être compatible avec ces câbles standard, la conception du circuit pour USB OTG_ID à GPIO nécessite que ID GPIO soit par défaut à une faible traction, correspondant au mode Device. Lorsqu'un câble d'adaptateur OTG est inséré, l'ID est tiré bas, passant en mode Host.

<!-- en PDF p.24; unit 97 -->

![Figure technique de source anglaise, PDF p.24](/docs/rockchip-linux-usb/assets/en-p024-figure-01.webp)

<!-- en PDF p.24; unit 98 -->

Figure 2-16 Schéma du circuit matériel USB OTG_ID GPIO

<!-- en PDF p.25; unit 99 -->

## 3. Cerf USB CONFIG {#3-kernel-usb-config}

<!-- en PDF p.25; unit 100 -->

La configuration et l'enregistrement du module USB sont les mêmes que pour les autres modules du noyau. Importer la configuration par défaut & #160;:

<!-- en PDF p.25; unit 101 -->

```text
make ARCH=arm64 rockchip_defconfig
```

<!-- en PDF p.25; unit 102 -->

Sélectionnez la configuration du noyau & #160;:

<!-- en PDF p.25; unit 103 -->

```text
make ARCH=arm64 menuconfig
```

<!-- en PDF p.25; unit 104 -->

Enregistrer la configuration & #160;:

<!-- en PDF p.25; unit 105 -->

```text
make ARCH=arm64 savedefconfig
```

<!-- en PDF p.25; unit 106 -->

Utilisez le defconfig au lieu du rockchip_defconfig

<!-- en PDF p.25; unit 107 -->

### 3.1 CONFIG PHY USB {#31-usb-phy-config}

<!-- en PDF p.25; unit 108 -->

```text
Device Drivers  --->
    PHY Subsystem  --->
        ...
        <*> Rockchip INNO USB2PHY Driver
        ...
        <*> Rockchip TYPEC PHY Driver
        ...
        <*> Rockchip INNO USB 3.0 PHY Driver
```

<!-- en PDF p.25; unit 109 -->

"Rockchip INNO USB2PHY Driver" est utilisé pour USB 2.0 PHY avec bloc IP Innosilicon; -Rockchip TYPEC PHY Driver , par exemple, est utilisé pour USB 3.0 PHY IP bloc, par exemple. RK3399; "Rockchip INNO USB 3.0 PHY Driver" est utilisé pour USB 3.0 PHY avec bloc IP Innosilicon, p.ex. RK3328;

<!-- en PDF p.25; unit 110 -->

### 3.2 CONFIG de l'hôte USB {#32-usb-host-config}

<!-- en PDF p.25; unit 111 -->

La configuration du module USB Host est située à

<!-- en PDF p.25; unit 112 -->

```text
Device Drivers  --->
        [*] USB support  --->
-*- Support for Host-side USB
...
<*> xHCI HCD (USB 3.0) support
-*- Generic xHCI driver for a platform device
...
<*> EHCI HCD (USB 2.0) support
[ ]     Root Hub Transaction Translators
[*]     Improved Transaction Translator scheduling
<*> Generic EHCI driver for a platform device
...
<*> OHCI HCD (USB 1.1) support
< >     OHCI support for PCI-bus USB controllers
<*>     Generic OHCI driver for a platform device
```

<!-- en PDF p.26; unit 114 -->

Sélectionnez le "assistance USB" pour ajouter le support de base pour USB. Sélectionnez le « Support pour USB côté hôte » pour ajouter le support de base pour USB HOST. Sélectionnez les configurations OHCI pour prendre en charge USB 1.1 HOST. Sélectionnez les configurations EHCI pour prendre en charge l'USB 2.0 HOST. Sélectionnez les configurations xHCI pour prendre en charge USB 3.0 HOST. Remarque : Pour couper le noyau du noyau, le rk3308_linux_defconfig utilisé pour RK3308 ne supporte pas l'USB HOST. Mais en fait, RK3308 SoC intègre un contrôleur USB 2.0 Host (EHCI &OHCI). Sélectionnez les configurations OHCI/EHCI et les pilotes de classe de périphérique associés si vous souhaitez utiliser l'interface HOST USB 2.0 sur RK3308 Board.

<!-- en PDF p.26; unit 115 -->

### 3.3 CONFIG USB OTG {#33-usb-otg-config}

<!-- en PDF p.26; unit 116 -->

Sélectionnez le support de base DRD -DRD -DesignWare USB2 et le mode pour pilote de contrôleur USB 2.0 OTG. Sélectionnez le support de base DRD -DSD -DesignWare USB3 et le mode pour pilote contrôleur USB 3.0 OTG.

<!-- en PDF p.26; unit 117 -->

```text
Device Drivers  --->
    -*- Support for Host-side USB
    [*] USB support  --->
        ...
        <*> DesignWare USB2 DRD Core Support
                DWC2 Mode Selection (Dual Role mode)
        ...
        <*> DesignWare USB3 DRD Core Support
                DWC3 Mode Selection (Dual Role mode)
```

<!-- en PDF p.27; unit 118 -->

### 3.4 Gadget USB CONFIG {#34-usb-gadget-config}

<!-- en PDF p.27; unit 119 -->

Les plateformes Rockchip prennent en charge l'USB Gadget ACM, RNDIS, MSC, MTP, PTP, Accessoire, ADB, MIDI, fonction audio par défaut. Les développeurs peuvent activer plus de fonctions Gadget USB selon les exigences réelles du produit, mais en même temps, les fichiers init dans le système Android doivent être modifiés. (init.rk30board.usb.rc et init.usb.configfs.rc).

<!-- en PDF p.27; unit 120 -->

```text
DeviceDrivers  --->
    [*]USB support  --->
        [*] USB Gadget Support  --->
            ...
            USBGadget Drivers (USB functions configurable through configfs)  --->
                [ ]       Generic serial bulk in/out
                [*]       Abstract Control Model (CDC ACM)
                [ ]       Object Exchange Model (CDC OBEX)
                [ ]       Network Control Model (CDC NCM)
                [ ]       Ethernet Control Model (CDC ECM)
                [ ]       Ethernet Control Model (CDC ECM) subset
                [*]       RNDIS
                [ ]       Ethernet Emulation Model (EEM)
                [*]       Mass storage
                [ ]       Loopback and sourcesink function (for testing)
                [*]       Function filesystem (FunctionFS)
                [*]       MTP gadget
                [*]         PTP gadget
                [*]       Accessory gadget
                [*]         Audio Source gadget
                [*]       Uevent notification of Gadget state
                [ ]       Audio Class 1.0
                [ ]       Audio Class 2.0
                [*]       MIDI function
                [ ]       HID function
                [ ]       USB Webcam function
                [ ]       Printer function
```

<!-- en PDF p.27; unit 121 -->

### 3.5 Classe de périphérique USB Driver CONFIG {#35-usb-device-class-driver-config}

<!-- en PDF p.27; unit 122 -->

#### 3.5.1 Classe de stockage en masse CONFIG {#351-mass-storage-class-config}

<!-- en PDF p.27; unit 123 -->

Le disque U appartient au périphérique SCSI, de sorte que les options SCSI doivent être configurées avant d'activer la configuration USB Mass Storage.

<!-- en PDF p.27; unit 124 -->

```text
Device Drivers --->
    SCSI device support --->
        <*> SCSI device support
[ ] SCSI: use blk-mq I/O path by default
[*] legacy /proc/scsi/ support
    *** SCSI support type (disk, tape, CD-ROM) ***
<*> SCSI disk support
< > SCSI tape support
< > SCSI OnStream SC-x0 tape support
< > SCSI CDROM support
<*> SCSI generic support
<*> SCSI media changer support
[*] Verbose SCSI error reporting (kernel size +=75K)
[*] SCSI logging facility
[*] Asynchronous SCSI scanning
    SCSI Transports  --->
[*] SCSI low-level drivers  --->
[ ] PCMCIA SCSI adapter support  ----
[ ] SCSI Device Handlers  ----
```

<!-- en PDF p.28; unit 126 -->

Après avoir ajouté le support de périphérique SCSI, vous pouvez activer le "USB Mass Storage support" dans "USB Support".

<!-- en PDF p.28; unit 127 -->

```text
Device Driver --->
    [*] USB support  --->
        <*> USB Mass Storage support
```

<!-- en PDF p.28; unit 128 -->

#### 3.5.2 Convertisseur de série USB CONFIG {#352-usb-serial-converter-config}

<!-- en PDF p.28; unit 129 -->

Prise en charge du modem USB 3G

<!-- en PDF p.28; unit 130 -->

```text
Device Driver --->
    [*] USB support  --->
        <*> USB Serial Converter support  --->
            <*>   USB driver for GSM and CDMA modems
```

<!-- en PDF p.28; unit 131 -->

```text
Device Driver --->
    [*] Network device support  --->
        <*>   PPP (point-to-point protocol) support
            <*>     PPP BSD-Compress compression
            <*>     PPP Deflate compression
            [*]     PPP filtering
            <*>     PPP MPPE compression (encryption)
            [*]     PPP multilink support
            <*>     PPP over Ethernet
            <*>     PPP over L2TP
            <*>     PPP on L2TP Access Concentrator
            <*>     PPP on PPTP Network Server
<*>     PPP support for async serial ports
<*>     PPP support for sync tty ports
```

<!-- en PDF p.29; unit 133 -->

Prise en charge PL2303 Sélectionnez la configuration suivante pour PL203, et désactivez simultanément la configuration du pilote USB pour les modems GSM et CDMA. Sinon, PL2303 peut être mal identifié comme un modem USB 3G.

<!-- en PDF p.29; unit 134 -->

```text
Device Driver --->
    [*] USB support  --->
        <*> USB Serial Converter support  --->
            <*> USB Prolific 2303 Single Port Serial Driver
```

<!-- en PDF p.29; unit 135 -->

Prise en charge du GPS USB (par exemple u-blox 6 - récepteur GPS)

<!-- en PDF p.29; unit 136 -->

```text
Device Drivers  --->
    [*] USB support --->
        [*] USB Modem (CDC ACM) support
```

<!-- en PDF p.29; unit 137 -->

#### 3.5.3 CONFIG USB HID {#353-usb-hid-config}

<!-- en PDF p.29; unit 138 -->

Sélectionnez la configuration HID suivante pour prendre en charge la souris et le clavier USB génériques.

<!-- en PDF p.29; unit 139 -->

```text
Device Drivers  --->
    [*] HID support
        [*] USB HID transport layer
        [ ] PID device support
        [*] /dev/hiddev raw HID device support
```

<!-- en PDF p.29; unit 140 -->

#### 3.5.4 CONFIG réseau USB {#354-usb-net-config}

<!-- en PDF p.29; unit 141 -->

CONFIG Bluetooth USB

<!-- en PDF p.30; unit 142 -->

```text
[*] Networking support  --->
    ...
    <*> Bluetooth subsystem support  --->
        Bluetooth device drivers  --->
            ...
            <*> HCI USB driver
            [*]   Broadcom protocol support (NEW)
            [*]   Realtek protocol support (NEW)
            ...
```

<!-- en PDF p.30; unit 143 -->

USB WIFI CONFIG Besoin d'ajouter WIFI Fournisseur pilote spécial. CONFIG Ethernet USB

<!-- en PDF p.30; unit 144 -->

```text
Device Driver --->
    [*] Network device support  --->
        <*> USB Network Adapters  --->
            <*> USB CATC NetMate-based Ethernet device support
            <*> USB KLSI KL5USB101-based ethernet device support
            <*> USB Pegasus/Pegasus-II based ethernet device support
            <*> USB RTL8150 based ethernet device support
            <*> Realtek RTL8152/RTL8153 Based USB Ethernet Adapters
            < > Microchip LAN78XX Based USB Ethernet Adapters
            <*> Multi-purpose USB Networking Framework
            <*>     ASIX AX88xxx Based USB 2.0 Ethernet Adapters
            <*>     ASIX AX88179/178A USB 3.0/2.0 to Gigabit Ethernet
            -*- CDC Ethernet support (smart devices such as cable modems)
            <*> CDC EEM support
            -*- CDC NCM support
            < > Huawei NCM embedded AT channel support
            <*> CDC MBIM support
            <*> Davicom DM96xx based USB 10/100 ethernet devices
            < > CoreChip-sz SR9700 based USB 1.1 10/100 ethernet devices
            < > CoreChip-sz SR9800 based USB 2.0 10/100 ethernet devices
            <*> SMSC LAN75XX based USB 2.0 gigabit ethernet devices
            <*> SMSC LAN95XX based USB 2.0 10/100 ethernet devices
            <*> GeneSys GL620USB-A based cables
            <*> NetChip 1080 based cables (Laplink, ...)
            <*> Prolific PL-2301/2302/25A1/27A1 based cables
            <*> MosChip MCS7830 based Ethernet adapters
            <*> Host for RNDIS and ActiveSync devices
            <*> Simple USB Network Links (CDC Ethernet subset)
            [*]     ALi M5632 based 'USB 2.0 Data Link' cables
            [*]     AnchorChips 2720 based cables (Xircom PGUNET, ...)
            [*]     eTEK based host-to-host cables (Advance, Belkin, ...)
            [*]     Embedded ARM Linux links (iPaq, ...)
            [*]     Epson 2888 based firmware (DEVELOPMENT)
            [*]     KT Technology KC2190 based cables (InstaNet)
<*> Sharp Zaurus (stock ROMs) and compatible
<*> Conexant CX82310 USB ethernet port
<*> Samsung Kalmia based LTE USB modem
<*> QMI WWAN driver for Qualcomm MSM based 3G and LTE modems
<*> Option USB High Speed Mobile Devices
<*> Intellon PLC based usb adapter
<*> Apple iPhone USB Ethernet driver
<*> USB-to-WWAN Driver for Sierra Wireless modems
< > LG VL600 modem dongle
< > QingHeng CH9200 USB ethernet support
```

<!-- en PDF p.31; unit 146 -->

#### 3.5.5 Caméra USB CONFIG {#355-usb-camera-config}

<!-- en PDF p.31; unit 147 -->

```text
Device Driver --->
    <*> Multimedia support  --->
        [*]   Media USB Adapters  --->
            *** Webcam devices ***
            <*> USB Video Class (UVC)
            [*] UVC input events device support
```

<!-- en PDF p.31; unit 148 -->

#### 3.5.6 CONFIG audio USB {#356-usb-audio-config}

<!-- en PDF p.31; unit 149 -->

```text
Device Driver --->
    <*> Sound card support  --->
        <*> Advanced Linux Sound Architecture --->
            ...
            [*] USB sound devices   --->
                [*] USB Audio /MIDI driver
```

<!-- en PDF p.31; unit 150 -->

#### 3.5.7 CONFIG USB HUB {#357-usb-hub-config}

<!-- en PDF p.31; unit 151 -->

Désactiver la configuration - Désactiver les HUB externes pour prendre en charge l'USB externe.

<!-- en PDF p.31; unit 152 -->

```text
Device Drivers --->
    [*] USB support --->
        -*- Support for Host-side USB
        ...
        [ ]     Disable external hubs
```

<!-- en PDF p.32; unit 153 -->

Il y a beaucoup d'autres périphériques USB qui peuvent être utilisés, tels que le GPS, l'imprimante, etc. Il peut avoir besoin de pilote personnalisé fournisseur ou de pilote de classe standard. Si vous avez besoin de soutenir ces périphériques USB, vous pouvez rechercher des méthodes par Internet pour les soutenir. Les plateformes Rockchip n'ont pas d'exigences particulières, vous pouvez directement se référer à ces méthodes.

<!-- en PDF p.33; unit 154 -->

## 4. Configuration DTS USB {#4-usb-dts-configuration}

<!-- en PDF p.33; unit 155 -->

### 4.1 STS PHY USB 2.0/3.0 {#41-usb-2030-phy-dts}

<!-- en PDF p.33; unit 156 -->

USB PHY est divisé en USB 2.0 PHY et USB 3.0 PHY. Ces deux PHY sont indépendants les uns des autres, et leurs caractéristiques sont très différentes, vous devez donc configurer DTS séparément. Note : La configuration USB PHY DTS du SoC RK3399 est plus flexible et compliquée, veuillez vous référer au document : Rockchip_RK3399_Developer_Guide_USB_DTS_CN

<!-- en PDF p.33; unit 157 -->

#### 4.1.1 DTS PHY USB 2.0 {#411-usb-20-phy-dts}

<!-- en PDF p.33; unit 158 -->

Les séries de puces de roche SoC utilisent principalement deux IP USB 2.0 PHY : l'IP Innosilicon et l'IP Synopsis. La conception matérielle de ces deux IP est différente, de sorte que la configuration PHY DTS correspondante est également différente. La plupart des PHYs USB 2.0 de la série Rockchip utilisent l'IP Innosilicon.

<!-- en PDF p.33; unit 159 -->

1. USB 2.0 PHY DTS Configuration Document Innosilicon Document de configuration USB 2.0 PHY DTS (pour les SoC autres que RK3188/RK3288) Documentation/devicetree/bindings/phy/phy-rockchip-inno-usb2.txt Synopsis Document de configuration USB 2.0 PHY DTS (pour RK3188/RK3288 SoC) Documentation/devicetree/bindings/phy/rockchip-usb-phy.txt

<!-- en PDF p.33; unit 160 -->

2. Exemple de DTS USB 2.0 PHY (RK3399 USB 2.0 PHY0 DTS) Nœud parent USB 2.0 PHY : RK3399 Les registres USB 2.0 PHY sont dans GRF, donc utilisez le nœud GRF comme parent de PHY USB 2.0 et utilisez l'adresse de base de GRF. USB 2.0 Nœud PHY : RK3399 L'USB 2.0 PHY est un peigne, il comprend un port Host et un port OTG. Et ces deux ports utilisent la même horloge de référence et la même 480MHz montre. Et aussi utiliser le même offset d'adresse de GRF pour la configuration USB PHY. Sous-noeud PHY USB 2.0 : Un sous-noeud est requis pour chaque port fourni par le phy. Le nom du sous-noeud est utilisé pour identifier le port hôte ou OTG, « otg-port » est le nom du port otg, « host-port » est le nom du port hôte. Ces deux ports ont des interruptions différentes.

<!-- en PDF p.33; unit 161 -->

```text
grf: syscon@ff770000 {
    compatible = "rockchip,rk3399-grf", "syscon", "simple-mfd";
    reg = <0x0 0xff770000 0x0 0x10000>;
    #address-cells = <1>;
    #size-cells = <1>;
    u2phy0: usb2-phy@e450 {
        compatible = "rockchip,rk3399-usb2phy";
        reg = <0xe450 0x10>;
        clocks = <&cru SCLK_USB2PHY0_REF>;
        clock-names = "phyclk";
        #clock-cells = <0>;
        clock-output-names = "clk_usbphy0_480m";
        status = "disabled";

        u2phy0_host: host-port {
            #phy-cells = <0>;
            interrupts = <GIC_SPI 27 IRQ_TYPE_LEVEL_HIGH 0>;
            interrupt-names = "linestate";
            status = "disabled";
        };

        u2phy0_otg: otg-port {
            #phy-cells = <0>;
            interrupts = <GIC_SPI 103 IRQ_TYPE_LEVEL_HIGH 0>,
                         <GIC_SPI 104 IRQ_TYPE_LEVEL_HIGH 0>,
                         <GIC_SPI 106 IRQ_TYPE_LEVEL_HIGH 0>;
            interrupt-names = "otg-bvalid", "otg-id",
                              "linestate";
            status = "disabled";
        };
    };
};
```

<!-- en PDF p.34; unit 163 -->

Pour le port hôte et le mode hôte du port OTG, nous pouvons avoir besoin de configurer le régulateur pour USB VBUS 5V dans le DTS de carte, c'est une propriété optionnelle. Exemple (propriété de régulateur VBUS USB 2.0 de RK3399 dans DTS) La méthode de contrôle de l'hôte VBUS USB 2.0 de RK3399 est : si GPIO est tiré haut, la sortie VBUS 5V est activée ; lorsque GPIO est tiré bas, la sortie VBUS 5V est fermée. Dans DTS, le régulateur est utilisé pour configurer GPIO. Parmi eux, l'attribut «régulateur-toujours-on» indique qu'après le démarrage du système, le GPIO est retiré pour activer la sortie VBUS 5V jusqu'à ce que le système soit arrêté.

<!-- en PDF p.34; unit 164 -->

```text
vcc5v0_host: vcc5v0-host-regulator {
    compatible = "regulator-fixed";
    enable-active-high;
    gpio = <&gpio4 25 GPIO_ACTIVE_HIGH>;
    pinctrl-names = "default";
    pinctrl-0 = <&host_vbus_drv>;
    regulator-name = "vcc5v0_host";
    regulator-always-on;
};

usb2 {
    host_vbus_drv: host-vbus-drv {
        rockchip,pins =
                <4 25 RK_FUNC_GPIO &pcfg_pull_none>;
    };
};
```

<!-- en PDF p.35; unit 166 -->

Réglez la propriété -phy-fourniture -au régulateur -vcc5v0_host-Z qui fournit de l'énergie à VBUS 5V. De cette façon, le code de base du cadre PHY analyse automatiquement l'attribut et contrôle le GPIO correspondant au VBUS USB.

<!-- en PDF p.35; unit 167 -->

```text
u2phy0_host: host-port {
    phy-supply = <&vcc5v0_host>;
    status = "okay";
};
```

<!-- en PDF p.35; unit 168 -->

#### 4.1.2 STS PHY USB 3.0 {#412-usb-30-phy-dts}

<!-- en PDF p.35; unit 169 -->

Les séries de puces de roche SoC utilisent principalement trois types d'IP PHY USB 3.0: IP PHY Type-C, IP PHY Innosilicon USB 3.0 et IP PHY Innosilicon USB 3.0 CombPhy. Ces trois IP ont des conceptions matérielles différentes, de sorte que leurs configurations correspondantes de PHY DTS sont également différentes.

<!-- en PDF p.35; unit 170 -->

1. USB 3.0 DTS PHY Configuration Document Type-C PHY DTS configuration document(pour RK3399/RK3399Pro SoC) Documentation/devicetree/bindings/phy/phy-rockchip-typec.txt Innosilicon USB 3.0 PHY DTS configuration document(pour RK3228H/RK3228 Soc) Documentation/devicetree/bindings/phy/phy-rockchip-inno-usb3.txt Innosilicon USB 3.0 Document de configuration de combphy (pour RK1808 SoC, Combphy USB 3.0 et PCIe) Documentation/devicetree/bindings/phy/phy-rockchip-inno-combophy.txt

<!-- en PDF p.35; unit 171 -->

2. Exemple de PHY PHY USB 3.0 (RK3399 Type-C0 PHY USB 3.0) Le PHY Type-C est une combinaison de PHY SuperSpeed USB 3.0 et de PHY DisplayPort Transmit. Ainsi, le tcphy0 a deux sous-nœuds "tcphy0_dp" et "tcphy0_usb3". description de l'attribut principal DTS: rockchip,grf : phandle to the syscon govering the "general register files" . rockchip,typec-conn-dir : le registre de la direction du connecteur type-c. rockchip,usb3tousb2-en : le registre de type-c force usb3 à usb2 activer. rockchip,externe-psm : le registre de type-c phy externe psm horloge. rockchip,pipe-status : le registre de type-c phy statut de pipe. rockchip,uphy-dp-sel : le registre de type-c phy sélection pour DP.

<!-- en PDF p.36; unit 172 -->

```text
tcphy0: phy@ff7c0000 {
    compatible = "rockchip,rk3399-typec-phy";
    reg = <0x0 0xff7c0000 0x0 0x40000>;
    rockchip,grf = <&grf>;
    #phy-cells = <1>;
    clocks = <&cru SCLK_UPHY0_TCPDCORE>,
             <&cru SCLK_UPHY0_TCPDPHY_REF>;
    clock-names = "tcpdcore", "tcpdphy-ref";
    assigned-clocks = <&cru SCLK_UPHY0_TCPDCORE>;
    assigned-clock-rates = <50000000>;
    power-domains = <&power RK3399_PD_TCPD0>;
    resets = <&cru SRST_UPHY0>,
             <&cru SRST_UPHY0_PIPE_L00>,
             <&cru SRST_P_UPHY0_TCPHY>;
    reset-names = "uphy", "uphy-pipe", "uphy-tcphy";
    rockchip,typec-conn-dir = <0xe580 0 16>;
    rockchip,usb3tousb2-en = <0xe580 3 19>;
    rockchip,usb3-host-disable = <0x2434 0 16>;
    rockchip,usb3-host-port = <0x2434 12 28>;
    rockchip,external-psm = <0xe588 14 30>;
    rockchip,pipe-status = <0xe5c0 0 0>;
    rockchip,uphy-dp-sel = <0x6268 19 19>;
    status = "disabled";

    tcphy0_dp: dp-port {
        #phy-cells = <0>;
    };

    tcphy0_usb3: usb3-port {
        #phy-cells = <0>;
    };
};
```

<!-- en PDF p.36; unit 173 -->

Note: Il existe 2 phys de type c pour RK3399, et ils sont presque identiques. Ce document décrit uniquement la configuration de RK3399 USB 3.0 Type-C PHY dans DTSI. En fait, il existe certaines configurations connexes dans DTS, comme l'attribut extcon et les attributs matériels de la puce CC (FUSB302). Pour plus de détails, veuillez consulter le document "Rockchip_RK3399_Developer_Guide_USB_CN"

<!-- en PDF p.36; unit 174 -->

### 4.2 Contrôleur USB 2.0 DTS {#42-usb-20-controller-dts}

<!-- en PDF p.36; unit 175 -->

Il existe deux contrôleurs d'architectures différents : EHCI (Enhanced Host Controller Interfac, uniquement compatible avec USB 2.0) et OHCI (Open Host Controller Interface, support USB 1.1 & 1.0) DWC2 (DesignWare Cores USB 2.0 Hi-Speed On-The-Go (OTG), support USB 2.0 & 1.1 & 1.0)

<!-- en PDF p.37; unit 176 -->

Ce qui suit décrit les deux architectures différentes du contrôleur USB 2.0 DTS.

<!-- en PDF p.37; unit 177 -->

#### 4.2.1 Contrôleur d'hôte USB 2.0 DTS {#421-usb-20-host-controller-dts}

<!-- en PDF p.37; unit 178 -->

1. USB 2.0 Host Controller DTS document de configuration Documentation/devicetree/bindings/usb/usb-ehci.txt Documentation/devicetree/bindings/usb/usb-ohci.txt

<!-- en PDF p.37; unit 179 -->

2. Exemple de DTS de contrôleur d'hôte USB 2.0 (DTS de RK3399 USB 2.0 Host0 EHCI & OHCI Controller) La compatibilité du contrôleur EHCI est fixée comme --ehci -generic, et la compatibilité du contrôleur OHCI est fixée comme -ohci -generic. De plus, EHCI et OHCI multiplient les mêmes horloges et les mêmes phys. L'attribut « Power-domains » doit être configuré uniquement lorsque le contrôleur USB 2.0 Host de SoC prend en charge la fonction Power-domains.

<!-- en PDF p.37; unit 180 -->

```text
usb_host0_ehci: usb@fe380000 {
    compatible = "generic-ehci";
    reg = <0x0 0xfe380000 0x0 0x20000>;
    interrupts = <GIC_SPI 26 IRQ_TYPE_LEVEL_HIGH 0>;
    clocks = <&cru HCLK_HOST0>, <&cru HCLK_HOST0_ARB>,
             <&cru SCLK_USBPHY0_480M_SRC>;
    clock-names = "hclk_host0", "hclk_host0_arb", "usbphy0_480m";
    phys = <&u2phy0_host>;
    phy-names = "usb";
    power-domains = <&power RK3399_PD_PERIHP>;
    status = "disabled";
};

usb_host0_ohci: usb@fe3a0000 {
    compatible = "generic-ohci";
    reg = <0x0 0xfe3a0000 0x0 0x20000>;
    interrupts = <GIC_SPI 28 IRQ_TYPE_LEVEL_HIGH 0>;
    clocks = <&cru HCLK_HOST0>, <&cru HCLK_HOST0_ARB>,
             <&cru SCLK_USBPHY0_480M_SRC>;
    clock-names = "hclk_host0", "hclk_host0_arb", "usbphy0_480m";
    phys = <&u2phy0_host>;
    phy-names = "usb";
    power-domains = <&power RK3399_PD_PERIHP>;
    status = "disabled";
};
```

<!-- en PDF p.38; unit 181 -->

#### 4.2.2 Contrôleur USB 2.0 OTG DTS {#422-usb-20-otg-controller-dts}

<!-- en PDF p.38; unit 182 -->

1. USB 2.0 OTG Controller DTS document de configuration L'OTG USB 2.0 utilise un contrôleur DWC2. Dans le noyau Linux-4.4, le pilote de contrôleur DWC2 possède deux versions (dwc2 driver et dwc_otg_310 driver). Parmi eux, le pilote dwc_otg_310 est une version ancienne du pilote utilisé uniquement pour RK3288/RK3368 SoC. Dans le noyau Linux-4.19, le contrôleur DWC2 utilise la version d'un pilote dwc2 pour tous les SoCs et n'est plus compatible avec l'ancien pilote dwc_otg_310. Fichier de configuration DTS pour pilote dwc2 (pour Linux-4.4 et les nouveaux noyaux) Documentation/devicetree/bindings/usb/dwc2.txt Documentation/devicetree/bindings/usb/generic.txt Document de configuration DTS pour pilote dwc_otg_310 (seulement pour Linux-4.4, RK3288/RK3368 SoC) Documentation/devicetree/bindings/usb/rockchip-usb.txt

<!-- en PDF p.38; unit 183 -->

2. Exemple de contrôleur USB 2.0 OTG (DTS de RK3328 USB 2.0 OTG) attribut principal comme suit: dr_mode: doit être un de "hôte", "périphérique" et "otg" (voir usb/generic.txt). g-rx-fifo-size: taille de la taille du fifo rx en mode gadget. g-np-tx-fifo-size: taille de la taille du fifo tx non périodique en mode gadget. g-tx-fifo-size: taille du fifo tx par point d'arrêt (sauf ep0) en mode gadget. g-use-dma: activer l'utilisation de dma dans le pilote gadget. phys: phy fournisseur de spécifications. phy-names: doit être "usb2-phy". Parmi eux, "g-np-tx-fifo-size", "g-rx-fifo-size" et "g-tx-fifo-size" sont utilisés pour la configuration fifo en mode périphérique, qui peut être configurée accroding à l'application de périphérique USB réelle du produit. Les prescriptions sont décrites comme suit:

<!-- en PDF p.38; unit 184 -->

1. "g-np-tx-fifo-size" configure le point d'arrivée 0 fifo du périphérique. Il est recommandé de le fixer à 16 (unité: 4Bytes);

<!-- en PDF p.38; unit 185 -->

2. "g-rx-fifo-size" configure le fifo récepteur du périphérique OUT Endpoint. Tous les points d'arrivée OUT partagent un fifo reçu. Il est recommandé de le fixer à 275 (unité: 4Bytes);

<!-- en PDF p.38; unit 186 -->

3. "g-tx-fifo-size" configure le fifo d'envoi du périphérique IN Endpoint, chaque IN Endpoint a un fifo d'envoi dédié. Le tx-fifo correspondant peut être configuré en fonction du nombre d'ENDpoints utilisés. Lors de la configuration du tx-fifo, il y a deux principes :

<!-- en PDF p.38; unit 187 -->

1. tx-fifo ne peut pas être plus petit que le paquet max EP;

<!-- en PDF p.38; unit 188 -->

2. Plus le tx-fifo est grand, plus la transmission est performante, si le tx-fifo est assez grand, il est recommandé de le configurer 2 fois ou plus que le paquet EP max;

<!-- en PDF p.38; unit 189 -->

```text
usb20_otg: usb@ff580000 {
    compatible = "rockchip,rk3328-usb", "rockchip,rk3066-usb",
                 "snps,dwc2";
    reg = <0x0 0xff580000 0x0 0x40000>;
    interrupts = <GIC_SPI 23 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&cru HCLK_OTG>, <&cru HCLK_OTG_PMU>;
    clock-names = "otg", "otg_pmu";
    dr_mode = "otg";
    g-np-tx-fifo-size = <16>;
    g-rx-fifo-size = <275>;
    g-tx-fifo-size = <256 128 128 64 64 32>;
    g-use-dma;
    phys = <&u2phy_otg>;
    phy-names = "usb2-phy";
    status = "disabled";
};
```

<!-- en PDF p.39; unit 191 -->

### 4.3 Contrôleur USB 3.0 DTS {#43-usb-30-controller-dts}

<!-- en PDF p.39; unit 192 -->

#### 4.3.1 Contrôleur d'hôte USB 3.0 DTS {#431-usb-30-host-controller-dts}

<!-- en PDF p.39; unit 193 -->

Le contrôleur USB 3.0 Host est xHCI, intégré dans l'IP DWC3 OTG, il n'est donc pas nécessaire de configurer séparément DTS pour xHCI. Nous n'avons besoin que de configurer DWC3 DTS, et de définir l'attribut "dr_mode" de DWC3 à "otg" ou "host".

<!-- en PDF p.39; unit 194 -->

#### 4.3.2 Contrôleur USB 3.0 OTG DTS {#432-usb-30-otg-controller-dts}

<!-- en PDF p.39; unit 195 -->

1. USB 3.0 OTG Controller DTS Configuration Document L'OTG USB 3.0 utilise un contrôleur DWC3. Linux-4.4 et Linux-4.19 ou versions ultérieures du noyau ont différents USB

<!-- en PDF p.39; unit 196 -->

3.0 Configurations DTS OTG parce que le pilote de contrôleur DWC3 USB Linux-4.19 a été mis à niveau de façon significative par rapport à Linux-4.4 (pour des différences spécifiques, Veuillez vous référer à USB 3.0 OTG Driver) Linux-4.4 USB 3.0 OTG controller DTS document de configuration Documentation/devicetree/bindings/usb/dwc3.txt (DWC3 Controller description de configuration d'attributs communs) Documentation/devicetree/bindings/usb/generic.txt (USB Controller description de configuration d'attributs communs) Documentation/devicetree/bindings/usb/rockchip,dwc3.txt (pour RK3399/RK1808 SoC) Documentation/devicetree/bindings/usb/rockchip-inno,dwc3.txt (pour RK3328/RK3228H SoC) Linux-4.19 et nouveau noyau USB 3.0 OTG Controller DTS document de configuration Documentation/devicetree/bindings/usb/dwc3.txt (Description de configuration d'attributs communs au contrôleur DWC3) Documentation/devicetree/bindings/usb/generic.txt (Description de configuration d'attributs communs au contrôleur de l'USB)

<!-- en PDF p.40; unit 197 -->

Documentation/devicetree/bindings/usb/rockchip-inno,dwc3.txt (pour RK3328/RK3228H SoC) Différences de configuration DTS entre les contrôleurs Linux-4.4 et 4.19 USB 3.0 Les domaines de puissance, les restes et l'attribut extcon de DWC3 ont des emplacements de référence différents. Dans le noyau Linux-4.4, ces trois attributs sont placés sur le nœud parent (usbdrd3) du contrôleur DWC3, tandis que dans le noyau Linux-4.19, ces trois attributs sont déplacés vers les nœuds enfants (usbdrd_dwc3) du contrôleur DWC3; Lorsque vous configurez Type-C en Type-A USB 2.0/3.0 OTG DTS, il est nécessaire d'ajouter la configuration de l'attribut extcon dans le sous-node du contrôleur USB (usbdrd_dwc3) pour prendre en charge le changement de mode OTG dans le noyau Linux-4.19, mais pas dans le noyau Linux-4.4.

<!-- en PDF p.40; unit 198 -->

2. Exemple de DTS de contrôleur USB 3.0 OTG (RK3399 USB 3.0 OTG DTS dans le noyau Linux-4.4) Le DTS d'OTG USB 3.0 comprend un nœud parent "usbdrd3_0" et un noeud enfant "usbdrd_dwc3_0". Pour toutes les SoCs, sauf pour RK3328/RK3228H supportant le contrôleur DWC3, l'attribut compatible dans le nœud parent doit ajouter "rockchip, rk3399-dwc3". Les nœuds enfants de tous les SoC sont configurés comme "snps, dwc3". Le rôle du nœud parent est de configurer les attributs liés au niveau de puce, tels que les horloges, les domaines de puissance et de réinitialisation. Le rôle du nœud enfant est de configurer les attributs liés au contrôleur dans lesquels l'attribut quirk est applicable aux contrôleurs DWC3 de tous les SoCs.

<!-- en PDF p.40; unit 199 -->

```text
usbdrd3_0: usb0 {
        compatible = "rockchip,rk3399-dwc3";
        clocks = <&cru SCLK_USB3OTG0_REF>, <&cru SCLK_USB3OTG0_SUSPEND>,
             <&cru ACLK_USB3OTG0>, <&cru ACLK_USB3_GRF>;
        clock-names = "ref_clk", "suspend_clk",
                  "bus_clk", "grf_clk";
        power-domains = <&power RK3399_PD_USB3>;
        resets = <&cru SRST_A_USB3_OTG0>;
        reset-names = "usb3-otg";
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;
        status = "disabled";

        usbdrd_dwc3_0: dwc3@fe800000 {
            compatible = "snps,dwc3";
            reg = <0x0 0xfe800000 0x0 0x100000>;
            interrupts = <GIC_SPI 105 IRQ_TYPE_LEVEL_HIGH 0>;
            dr_mode = "otg";
            phys = <&u2phy0_otg>, <&tcphy0_usb3>;
            phy-names = "usb2-phy", "usb3-phy";
            phy_type = "utmi_wide";
            snps,dis_enblslpm_quirk;
            snps,dis-u2-freeclk-exists-quirk;
            snps,dis_u2_susphy_quirk;
            snps,dis-del-phy-power-chg-quirk;
            snps,tx-ipgap-linecheck-dis-quirk;
            snps,xhci-slow-suspend-quirk;
            snps,xhci-trb-ent-quirk;
            snps,usb3-warm-reset-on-resume-quirk;
        status = "disabled";
    };
};
```

<!-- en PDF p.41; unit 201 -->

### 4.4 DTS GPIO USB {#44-usb-gpio-dts}

<!-- en PDF p.41; unit 202 -->

À partir de Linux-6.1, le Rockchip SDK prend en charge la fonctionnalité USB VBUSDET/GPIO, en utilisant le pilote drivers/extcon/extcon-usb-gpio.c . Ce pilote gère l'initialisation et interrompt la gestion des interruptions VBUSDET/GPIO et envoie des notifications au pilote USB PHY via le mécanisme de gestion des messages extcon. Par la suite, dans le pilote USB PHY, basé sur l'état de EXTCON_USB/EXTCON_USB_HOST, il complète la détection de prise chaude pour le commutateur USB et le mode OTG. Pour les procédures de traitement des logiciels détaillées, veuillez vous référer à la section pertinente du pilote USB GPIO et du flux de traitement des logiciels.

<!-- en PDF p.41; unit 203 -->

#### 4.4.1 USB VBUSDET GPIO DTS {#441-usb-vbusdet-gpio-dts}

<!-- en PDF p.41; unit 204 -->

En prenant comme exemple le design RK3506G EVB1, basé sur le design USB VBUSDET GPIO Hardware Circuit Design, le VBUSDET GPIO correspond à GPIO1_C5, et la configuration de référence DTS est la suivante:

<!-- en PDF p.41; unit 205 -->

```text
extcon_usb: extcon-usb {
        compatible = "linux,extcon-usb-gpio";
        /* The hardware design inverts the voltage level, so it must be configured as
GPIO_ACTIVE_LOW here. */
        vbus-gpio = <&gpio1 RK_PC5 GPIO_ACTIVE_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&usb_extcon_vbus>;
        status = "okay";
};

&pinctrl {
        usb {
                usb_extcon_vbus: usb-extcon-vbus {
                rockchip,pins = <1 RK_PC5 RK_FUNC_GPIO &pcfg_pull_none>;
            };
        };
};

&u2phy_otg0 {
        /* Add the property rockchip,gpio-vbus-det, indicating that the PHY driver supports
VBUS GPIO detection method. */
        rockchip,gpio-vbus-det;
        status = "okay";
};

&usb2phy {
        extcon = <&extcon_usb>;
        status = "okay";
};
```

<!-- en PDF p.42; unit 206 -->

Remarque : Pour les PIN USB VBUSDET PHY qui ne sont pas emballés et les conceptions matérielles qui ne supportent pas les circuits VBUSDET GPIO, la configuration VBUSDET GPIO DTS susmentionnée n'est pas requise. Cependant, il est nécessaire d'ajouter l'attribut "rockchip,vbus-toujours-on" dans le nœud u2phy_otg0, indiquant la désactivation de la fonction de détection de charge et la fonction dynamique de suspension d'entrée du port USB2 PHY OTG0.

<!-- en PDF p.42; unit 207 -->

```text
&u2phy_otg0 {
        rockchip,vbus-always-on;
};
```

<!-- en PDF p.42; unit 208 -->

#### 4.4.2 USB OTG_ID GPIO DTS {#442-usb-otg_id-gpio-dts}

<!-- en PDF p.42; unit 209 -->

En prenant comme exemple le design RK3506G TEST1, basé sur le design USB OTG_ID GPIO Hardware Circuit Design, l'ID GPIO correspond à GPIO3_B4 et la configuration de référence DTS est la suivante:

<!-- en PDF p.42; unit 210 -->

```text
extcon_usb: extcon-usb {
        compatible = "linux,extcon-usb-gpio";
        id-gpio = <&gpio3 RK_PB4 GPIO_ACTIVE_HIGH>;
        /* Must set pinctrl-names to "default", otherwise the pcfg_pull_up configuration
will not take effect. */
        pinctrl-names = "default";
        pinctrl-0 = <&usb_extcon_id>;
        status = "okay";
};

&pinctrl {
        usb {
                usb_extcon_id: usb-extcon-id {
                        /* The ID should be internally pulled high by default, so it should
be configured as pcfg_pull_up. */
                        rockchip,pins = <3 RK_PB4 RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };
};

&u2phy_otg0 {
        /* Add the property rockchip,gpio-id-det, indicating that the PHY driver supports ID
GPIO detection method. */
        rockchip,gpio-id-det;
        status = "okay";
};

&usb2phy {
        extcon = <&extcon_usb>;
        status = "okay";
};
```

<!-- en PDF p.43; unit 211 -->

#### 4.4.3 USB VBUSDET/OTG_ID GPIO DTS {#443-usb-vbusdetotg_id-gpio-dts}

<!-- en PDF p.43; unit 212 -->

Pour les puces où ni le code PIN ID ni le code PIN USB_VBUSDET ne sont emballés (comme RK3506G), si le matériel doit supporter à la fois la détection GPIO VBUS et la détection GPIO ID, la configuration de référence DTS correspondante basée sur la conception de référence RK3506G TEST1 est la suivante:

<!-- en PDF p.43; unit 213 -->

```text
extcon_usb: extcon-usb {
        compatible = "linux,extcon-usb-gpio";
        vbus-gpio = <&gpio3 RK_PB2 GPIO_ACTIVE_LOW>;
        id-gpio = <&gpio3 RK_PB4 GPIO_ACTIVE_HIGH>;
        /* Must set pinctrl-names to "default", otherwise the pcfg_pull_up configuration
will not take effect. */
        pinctrl-names = "default";
        /* pinctrl-0 references both usb_extcon_vbus and usb_extcon_id simultaneously. */
        pinctrl-0 = <&usb_extcon_vbus &usb_extcon_id>;
        status = "okay";
};

&pinctrl {
        usb {
                usb_extcon_id: usb-extcon-id {
                        rockchip,pins = <3 RK_PB4 RK_FUNC_GPIO &pcfg_pull_up>;
                };

                usb_extcon_vbus: usb-extcon-vbus {
                        rockchip,pins = <3 RK_PB2 RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};

&u2phy_otg0 {
        rockchip,gpio-vbus-det;
        rockchip,gpio-id-det;
        status = "okay";
};

&usb2phy {
        extcon = <&extcon_usb>;
        status = "okay";
};
```

<!-- en PDF p.44; unit 214 -->

## 5. Développement de pilotes USB {#5-usb-driver-development}

<!-- en PDF p.44; unit 215 -->

### 5.1 Cadre du pilote USB Linux {#51-linux-usb-driver-framework}

<!-- en PDF p.44; unit 216 -->

La pile de protocole USB Linux est une architecture en couches, comme le montre la figure 5-1 ci-dessous. La gauche est le pilote de périphérique USB, la droite est le pilote hôte USB, et la couche inférieure est le pilote pour les différents contrôleurs USB et PHYs des SoC Rockchip.

<!-- en PDF p.44; unit 217 -->

![Figure technique de source anglaise, PDF p.44](/docs/rockchip-linux-usb/assets/en-p044-figure-01.webp)

<!-- en PDF p.44; unit 218 -->

Figure 5-1 Cadre de pilote USB Linux

<!-- en PDF p.44; unit 219 -->

### 5.2 Pilotes USB PHY {#52-usb-phy-drivers}

<!-- en PDF p.44; unit 220 -->

Ce chapitre introduit principalement le code de conduite de PHY brièvement. Si vous souhaitez en savoir plus sur le cadre matériel, la description d'enregistrement, le réglage du signal de PHY, veuillez consulter la puce TRM et la documentation de l'outil USB SQ "Rockchip_Introduction_USB_SQ_Tool_CN".

<!-- en PDF p.44; unit 221 -->

#### 5.2.1 Driver USB 2.0 PHY {#521-usb-20-phy-driver}

<!-- en PDF p.44; unit 222 -->

Les SoC Rockchip utilisent principalement deux IP USB 2.0 PHY : l'IP Innosilicon et l'IP Synopsis. La conception matérielle de ces deux IP est différente, donc un pilote USB PHY séparé est nécessaire. En même temps, les SoCs avec le même port USB 2.0 PHY IP utilisent le même pilote, au lieu de chaque SoC ayant un pilote dédié.

<!-- en PDF p.45; unit 223 -->

1. Code de pilote USB 2.0 PHT Innosilicon Code de pilote USB 2.0 PHY Code de pilote drivers/phy/phy-rockchip-inno-usb2.c Synopsis USB 2.0 PHY Code de pilote (utilisé uniquement pour RK3188/RK3288): drivers/phy/rockchip/phy-rockchip-usb.c Pour l'instant, la plupart des SoC sauf RK3188/RK3288 utilisent l'IP Innosilicon, donc ce chapitre introduit principalement l'IP Innosilicon.

<!-- en PDF p.45; unit 224 -->

2. Caractéristique IP de l'Innosilicon USB 2.0 PHY Entièrement conforme aux spécifications USB Rev 2.0 Support 480Mbps/12Mbps/1.5Mbps transmission de données série Supporter tous les modes de test définis dans USB2.0 Spécifications Supporter un port d'un PHY, ou deux ports d'un PHY (Comprise avec un port OTG et un port hôte) OTG Port supporter le périphérique double-rôle complètement support Charge de batterie 1.2 Spécifications

<!-- en PDF p.45; unit 225 -->

3. Structure importante du pilote USB 2.0 PHY Dans le pilote USB 2.0 PHY, il existe une structure importante rockchip_usb2phy_cfg, qui est principalement utilisée pour faire fonctionner les registres USB PHY. Lors de l'ajout d'un nouveau support SoC pour Innosilicon USB 2.0 PHY, la tâche principale est d'ajouter la structure rkxxxx_phy_cfgs correspondante.

<!-- en PDF p.45; unit 226 -->

```text
struct rockchip_usb2phy_cfg {
        unsigned int    reg;
        unsigned int    num_ports;
        int (*phy_tuning)(struct rockchip_usb2phy *);
        struct usb2phy_reg      clkout_ctl;
        const struct rockchip_usb2phy_port_cfg  port_cfgs[USB2PHY_NUM_PORTS];
        const struct rockchip_chg_det_reg       chg_det;
};
```

<!-- en PDF p.45; unit 227 -->

Les membres de la structure rockchip_usb2phy_cfg sont décrits comme suit : reg: l'adresse offset du PHY USB dans le module GRF. Cette adresse doit être la même que l'attrbute correspondant du DTS USB 2.0 PHY. L'objectif est de correspondre à la configuration du PHY DTS et du PHY dans le pilote. num_ports : définit le nombre de ports pris en charge par le PHY USB. Par exemple, si le port OTG et le port Host sont pris en charge, num_ports est 2. phy_tuning: utilisé pour le réglage du signal PHY USB, comme l'augmentation de pré-accentuation et l'amplitude du signal. clkout_ctl: contrôle l'horloge de sortie 480MHz de la PHY USB. port_cfgs: configuration d'enregistrement du port USB PHY. chg_det: configuration d'enregistrement liée à la détection de charge.

<!-- en PDF p.46; unit 228 -->

4. USB 2.0 PHY La machine d'état Le pilote USB 2.0 PHY a trois fonctions qui sont utilisées pour manipuler différentes machines d'état: rockchip_chg_detect_work: fonction de détection de charge pour le mode périphérique du port OTG; rockchip_usb2phy_otg_sm_work: détecter l'état de connexion du port OTG et contrôler la suspension de PHY pour entrer/sortie; rockchip_usb2phy_sm_work: détecter l'état de connexion du port hôte et contrôler la suspension de PHY pour entrer/sortie; Dans le pilote, Le journal dev_dbg a été ajouté dans des endroits clés, ce qui facilite la vision de la rotation de la machine d'état pendant la connexion et la déconnexion du périphérique.

<!-- en PDF p.46; unit 229 -->

5. Exemple de développement de pilote USB 2.0 PHY (driver USB 3.0 PHY RK3399) RK3399 prend en charge deux PHY USB 2.0 indépendants. Chaque PHY comprend un port OTG et un port hôte. Le port OTG est utilisé pour le contrôleur OTG USB3.0 avec USB 3.0 PHY de type C pour être entièrement compatible Type-C. Le port hôte est utilisé pour le contrôleur hôte USB2.0. Le code de structure rk3399_phy_cfgs détaillé est le suivant : Les registres dans port_cfgs est principalement utilisé pour le contrôle de mode suspendu PHY, la détection de niveau VBUS, la détection de niveau OTG ID, la détection de niveau DP/DM, etc. Pour la description de fonction spécifique de chaque membre, veuillez consulter les notes des membres de structure dans le pilote.

<!-- en PDF p.46; unit 230 -->

```text
static const struct rockchip_usb2phy_cfg rk3399_phy_cfgs[] = {
        {
                .reg            = 0xe450,
                .num_ports      = 2,
                .phy_tuning     = rk3399_usb2phy_tuning,
                .clkout_ctl     = { 0xe450, 4, 4, 1, 0 },
                .port_cfgs      = {
                        [USB2PHY_PORT_OTG] = {
                                .phy_sus = { 0xe454, 8, 0, 0x052, 0x1d1 },
                                .bvalid_det_en  = { 0xe3c0, 3, 3, 0, 1 },
                                .bvalid_det_st  = { 0xe3e0, 3, 3, 0, 1 },
                                .bvalid_det_clr = { 0xe3d0, 3, 3, 0, 1 },
                                .bypass_dm_en   = { 0xe450, 2, 2, 0, 1 },
                                .bypass_sel     = { 0xe450, 3, 3, 0, 1 },
                                .idfall_det_en  = { 0xe3c0, 5, 5, 0, 1 },
                                .idfall_det_st  = { 0xe3e0, 5, 5, 0, 1 },
                                .idfall_det_clr = { 0xe3d0, 5, 5, 0, 1 },
                                .idrise_det_en  = { 0xe3c0, 4, 4, 0, 1 },
                                .idrise_det_st  = { 0xe3e0, 4, 4, 0, 1 },
                                .idrise_det_clr = { 0xe3d0, 4, 4, 0, 1 },
                                .ls_det_en      = { 0xe3c0, 2, 2, 0, 1 },
                                .ls_det_st      = { 0xe3e0, 2, 2, 0, 1 },
                                .ls_det_clr     = { 0xe3d0, 2, 2, 0, 1 },
                                .utmi_avalid    = { 0xe2ac, 7, 7, 0, 1 },
                                .utmi_bvalid    = { 0xe2ac, 12, 12, 0, 1 },
                                .utmi_iddig     = { 0xe2ac, 8, 8, 0, 1 },
                                .utmi_ls        = { 0xe2ac, 14, 13, 0, 1 },
                                .vbus_det_en    = { 0x449c, 15, 15, 1, 0 },
                },
                [USB2PHY_PORT_HOST] = {
                        .phy_sus        = { 0xe458, 1, 0, 0x2, 0x1 },
                        .ls_det_en      = { 0xe3c0, 6, 6, 0, 1 },
                        .ls_det_st      = { 0xe3e0, 6, 6, 0, 1 },
                        .ls_det_clr     = { 0xe3d0, 6, 6, 0, 1 },
                        .utmi_ls        = { 0xe2ac, 22, 21, 0, 1 },
                        .utmi_hstdet    = { 0xe2ac, 23, 23, 0, 1 }
                }
        },
        .chg_det = {
                .opmode         = { 0xe454, 3, 0, 5, 1 },
                .cp_det         = { 0xe2ac, 2, 2, 0, 1 },
                .dcp_det        = { 0xe2ac, 1, 1, 0, 1 },
                .dp_det         = { 0xe2ac, 0, 0, 0, 1 },
                .idm_sink_en    = { 0xe450, 8, 8, 0, 1 },
                .idp_sink_en    = { 0xe450, 7, 7, 0, 1 },
                .idp_src_en     = { 0xe450, 9, 9, 0, 1 },
                .rdm_pdwn_en    = { 0xe450, 10, 10, 0, 1 },
                .vdm_src_en     = { 0xe450, 12, 12, 0, 1 },
                .vdp_src_en     = { 0xe450, 11, 11, 0, 1 },
        },
},
{
        .reg            = 0xe460,
        .num_ports      = 2,
        .phy_tuning     = rk3399_usb2phy_tuning,
        .clkout_ctl     = { 0xe460, 4, 4, 1, 0 },
        .port_cfgs      = {
                [USB2PHY_PORT_OTG] = {
                        .phy_sus = { 0xe464, 8, 0, 0x052, 0x1d1 },
                        .bvalid_det_en  = { 0xe3c0, 8, 8, 0, 1 },
                        .bvalid_det_st  = { 0xe3e0, 8, 8, 0, 1 },
                        .bvalid_det_clr = { 0xe3d0, 8, 8, 0, 1 },
                        .idfall_det_en  = { 0xe3c0, 10, 10, 0, 1 },
                        .idfall_det_st  = { 0xe3e0, 10, 10, 0, 1 },
                        .idfall_det_clr = { 0xe3d0, 10, 10, 0, 1 },
                        .idrise_det_en  = { 0xe3c0, 9, 9, 0, 1 },
                        .idrise_det_st  = { 0xe3e0, 9, 9, 0, 1 },
                        .idrise_det_clr = { 0xe3d0, 9, 9, 0, 1 },
                        .ls_det_en      = { 0xe3c0, 7, 7, 0, 1 },
                        .ls_det_st      = { 0xe3e0, 7, 7, 0, 1 },
                        .ls_det_clr     = { 0xe3d0, 7, 7, 0, 1 },
                        .utmi_avalid    = { 0xe2ac, 10, 10, 0, 1 },
                        .utmi_bvalid    = { 0xe2ac, 16, 16, 0, 1 },
                        .utmi_iddig     = { 0xe2ac, 11, 11, 0, 1 },
                        .utmi_ls        = { 0xe2ac, 18, 17, 0, 1 },
                        .vbus_det_en    = { 0x451c, 15, 15, 1, 0 },
                },
                [USB2PHY_PORT_HOST] = {
                        .phy_sus        = { 0xe468, 1, 0, 0x2, 0x1 },
                        .ls_det_en      = { 0xe3c0, 11, 11, 0, 1 },
                        .ls_det_st      = { 0xe3e0, 11, 11, 0, 1 },
                                .ls_det_clr     = { 0xe3d0, 11, 11, 0, 1 },
                                .utmi_ls        = { 0xe2ac, 26, 25, 0, 1 },
                                .utmi_hstdet    = { 0xe2ac, 27, 27, 0, 1 }
                        }
                },
                .chg_det = {
                        .opmode         = { 0xe464, 3, 0, 5, 1 },
                        .cp_det         = { 0xe2ac, 5, 5, 0, 1 },
                        .dcp_det        = { 0xe2ac, 4, 4, 0, 1 },
                        .dp_det         = { 0xe2ac, 3, 3, 0, 1 },
                        .idm_sink_en    = { 0xe460, 8, 8, 0, 1 },
                        .idp_sink_en    = { 0xe460, 7, 7, 0, 1 },
                        .idp_src_en     = { 0xe460, 9, 9, 0, 1 },
                        .rdm_pdwn_en    = { 0xe460, 10, 10, 0, 1 },
                        .vdm_src_en     = { 0xe460, 12, 12, 0, 1 },
                        .vdp_src_en     = { 0xe460, 11, 11, 0, 1 },
                },
        },
        { /* sentinel */ }
};
```

<!-- en PDF p.48; unit 233 -->

6. Interface de débogage USB 2.0 PHY

<!-- en PDF p.48; unit 234 -->

```text
/sys/devices/platform/[u2phy dev name] # ls
driver          extcon   of_node  phy   subsystem
driver_override modalias otg_mode power uevent
```

<!-- en PDF p.48; unit 235 -->

Le nœud "otg_mode" est utilisé pour changer le mode OTG Device/Host par logiciel, et il n'est pas affecté par l'état de niveau OTG ID. Par exemple : Force hôte mode écho hôte > /sys/devices/platform/[u2phy dev name]/otg_mode Force périphérique du mode écho périphérique > /sys/devices/platform/[u2phy dev name]/otg_mode Force otg mode echo otg > /sys/devices/platform/[u2phy dev name]/otg_mode À la même occasion temps, le nœud est toujours compatible avec l'ancien ordre de Linux-3.10 et plus tôt, à savoir : Force du mode hôte echo 1 > /sys/devices/platform/[u2phy dev name]/otg_mode Force du mode périphérique echo 2 > /sys/devices/platform/[u2phy dev name]/otg_mode Force du mode otg echo 0 > /sys/devices/platform/[u2phy dev name]/otg_mode

<!-- en PDF p.49; unit 236 -->

Remarque :

<!-- en PDF p.49; unit 237 -->

1. [U2phy dev name] dans le chemin complet USB 2.0 PHY doit être modifié pour le nom spécifique du noeud PHY correspondant au SoC.

<!-- en PDF p.49; unit 238 -->

2. RV1126/RV1109 USB OTG a besoin d'opérations supplémentaires pour le mode force. RV1126/RV1109 USB OTG force Déconnecter l'écho en mode hôte > /sys/class/udc/ffd00000.dwc3/soft_connect (débrancher le périphérique USB) écho-hôte > /sys/devices/platform/ff4c0000.usb2-phy/otg_mode RV1126/RV1109 USB OTG force écho périphérique > /sys/devices/platform/ff4c0000.usb2-phy/otg_mode echo connect > /sys/class/udc/ffd00000.dwc3/soft_connect (connect usb device) RV1126/RV1109 USB OTG force OTG mode echo otg > /sys/devices/platform/ff4c0000.usb2-phy/otg_mode echo connect > /sys/class/udc/ffd00000.dwc3/soft_connect (connectez le périphérique USB)

<!-- en PDF p.49; unit 239 -->

#### 5.2.2 Pilotes USB 3.0 PHY {#522-usb-30-phy-drivers}

<!-- en PDF p.49; unit 240 -->

Les SOC Rockchip utilisent principalement trois types d'IP PHY USB 3.0 : IP PHY Type-C, IP PHY Innosilicon USB 3.0 et IP PHY Innosilicon USB 3.0. Ces trois IP ont des conceptions matérielles différentes, donc ils ont besoin de pilotes PHY USB séparés. Notez que les trois IP USB 3.0 PHY ne prennent en charge que SuperSpeed, de sorte qu'ils doivent être utilisés avec USB 2.0 PHY pour supporter entièrement le protocole USB 3.0 (supportant HighSpeed/FullSpeed/LowSpeed). Les trois différents pilotes USB 3.0 PHY IP sont brièvement décrits ci-dessous.

<!-- en PDF p.49; unit 241 -->

1. Type-C PHY Driver Type-C USB 3.0 PHY driver code drivers/phy/rockchip/phy-rockchip-typec.c Type-C USB 3.0 PHY exemple de pilote Exemple (RK3399 Type-C PHY) Type-C PHY est une combinaison de PHY USB 3.0 SuperSpeed et DisplayPort Transmit PHY. Veuillez consulter la page PHY USB 3.0 de Type-C pour en savoir plus sur les fonctionnalités de PHY de Type-C. Dans la fonction de sonde du pilote PHY Type-C, rockchip_dp_phy_ops de "dp-port" et rockchip_usb3_phy_ops de "usb3-port" sont créés respectivement, c'est-à-dire que les fonctions de fonctionnement de PHY USB 3.0 et DP PHY tels que power_on et power_off sont indépendantes et ne se touchent pas. Le pilote Type-C PHY peut supporter les 4 modes de travail suivants : USB 3.0 seulement : ne fonctionne qu'en mode USB 3.0, comme un câble d'adaptateur Type-C à Type-A USB 3.0 ; DP seulement : ne fonctionne qu'en mode DP, comme la connexion d'un câble DP ; USB 3.0 + DP 2 voies : supporte les voies USB 3.0 et DP 2 fonctionnent en même temps, comme la connexion de type C ;

<!-- en PDF p.50; unit 242 -->

USB 2.0 + DP 4 voies: prendre en charge les voies USB 2.0 et DP 4 fonctionnent en même temps, comme la connexion du casque VR Type- C; Pour supporter les quatre modes de travail ci-dessus, le type-C PHY doit être combiné avec une puce CC (la puce FUSB302 est recommandée) pour détecter le type de câble Type-C inséré. La puce CC envoie un message au PHY de type C en utilisant le mécanisme de notification extcon. Important USB 3.0 phy_ops: rockchip_usb3_phy_power_on: utilisé pour le contrôleur USB 3.0 pour alimenter sur USB 3.0 PHY Type C. rockchip_usb3_phy_power_off: utilisé pour le contrôleur USB 3.0 pour éteindre le type C USB 3.0 PHY. Autres fonctions importantes pour USB 3.0: tcphy_cfg_usb3_to_usb2_only: utilisé pour forcer USB 3.0 fonctionne sur USB 2.0 seulement. tcphy_cfg_usb3_pll: configurer PHY PLL pour USB 3.0.

<!-- en PDF p.50; unit 243 -->

2. Innosilicon USB 3.0 PHY Driver Innosilicon USB 3.0 PHY driver code drivers/phy/rockchip/phy-rockchip-inno-usb3.c Innosilicon USB 3.0 PHY driver exemple Exemple (RK3328 USB 3.0 PHY). RK3328 USB 3.0 PHY est une combinaison de PHY USB 3.0 et USB 2.0 PHY. Certaines caractéristiques clés du USB3.0 PHY sont : Prise en charge du taux de transmission des données série 5.0Gb/s Utilise 8 bits, Interface parallèle 16 bits ou 32 bits pour transmettre et recevoir des données USB SuperSpeed Permet l'intégration de composants à grande vitesse dans un bloc fonctionnel unique vu par le concepteur de périphérique Récupération de données et d'horloges du flux série sur le bus USB SuperSpeed Holding registres pour transmettre et recevoir des données Supporte le contrôle de disparité directe pour l'utilisation dans la transmission de patron 8b/10b encode/décode et indication d'erreur Ne peut pas détecter la déconnexion périphérique Le pilote USB 3.0 PHY Innosilicon a deux caractéristiques spéciales: Les fonctions d'exploitation USB 3.0 PHY sont mises en œuvre en même temps (bien que les deux PHY soient indépendants du matériel), ce qui est différent des autres PHY USB 3.0. Dans le pilote, -U3PHY_TYPE_UTMI -ZX et -U3PHY_TYPE_PIPE - sont utilisés comme index de PHY USB 2.0 et USB

<!-- en PDF p.50; unit 244 -->

3.0 PHY respectivement. Pour plus de détails, veuillez consulter les fonctions suivantes du code de pilote : rockchip_u3phy_port_init (): Initialise le port USB 2.0 et le port USB 3.0 de USB 3.0. rockchip_u3phy_power_on (): Activez l'horloge, et configurez le PHY USB 2.0 en mode normal, et configurez le PHY USB 3.0 pour entrer dans l'état P0. rockchip_u3phy_power_off (): Configurez le PHY USB 2.0 pour suspendre le mode, configurez le PHY USB 3.0 pour entrer dans l'état P3, et éteignez l'horloge pour économiser la consommation d'énergie globale du PHY.

<!-- en PDF p.51; unit 245 -->

Afin de résoudre le PHY USB 3.0 ne peut pas détecter l'état de déconnexion du périphérique, une fonction spéciale a été ajoutée, qui est différente des autres PHY USB 3.0. Pour plus de détails, veuillez consulter les fonctions suivantes du pilote : rockchip_u3phy_on_disconnect (): Lorsque le pilote de cœur USB HUB détermine que le périphérique a été déconnecté en détectant des changements dans l'état de la liaison, il appellera la fonction déconnectée par l'intermédiaire du notifiant enregistré par le PHY pour compléter une série d'opérations de déconnexion douce. rockchip_u3phy_on_shutdown (): Cette fonction est fournie à l'appel du pilote de contrôleur DWC3, et son rôle est de réinitialiser le PHY USB3 pendant le processus de déconnexion. rockchip_u3phy_on_init (): Cette fonction est fournie à l'appel du pilote du contrôleur DWC3. Son rôle est de libérer le signal de réinitialisation du PHY USB 3.0 à la fin du processus de déconnexion souple; Le PHY Innosilicon USB 3.0 prend en charge les commandes logicielles pour forcer le PHY à fonctionner uniquement en mode USB 2.0 : Commande pour configurer USB 3.0 PHY à USB 2.0 seulement echo u2> /sys/kernel/debug/[nom physique]/u3phy_mode Commande pour configurer USB 3.0 PHY pour prendre en charge à la fois le mode USB 3.0 et USB 2.0 (défaut après initialisation du pilote) echo u3> /sys/kernel/debug/[phy nom]/u3phy_mode Remarque : [nom physique] doit être modifié pour le nom spécifique du noeud PHY correspondant à la SoC.

<!-- en PDF p.51; unit 246 -->

3. Innosilicom USB 3.0 CombPhy Driver Innosilicon USB 3.0 CombPhy code de pilote drivers/phy/rockchip/phy-rockchip-inno-combphy.c Innosilicon USB 3.0 CombPhy exemple de pilote Exemple (RK1808 USB 3.0 combphy) RK1808 USB 3.0 combphy est une combinaison de PHY USB 3.0 SuperSpeed et PCIe PHY, et le PHY USB 3.0 et PCIe PHY ne peut pas fonctionner en même temps. Dans le pilote, la fonction d'interface PHY rockchip_combphy_xlate() est enregistrée et fournie au pilote de contrôleur USB 3.0 et au pilote PCIe pour configurer l'USB 3.0 CombPHY pour fonctionner au type requis par le contrôleur. Si vous utilisez USB 3.0, configurer l'attribut phys du contrôleur USB 3.0

<!-- en PDF p.51; unit 247 -->

```text
phys = <&u2phy_otg>, <&combphy PHY_TYPE_USB3>;
phy-names = "usb2-phy", "usb3-phy";
```

<!-- en PDF p.51; unit 248 -->

Si vous utilisez PCIe, configurez l'attribut phys du contrôleur PCIe DTS à

<!-- en PDF p.51; unit 249 -->

```text
phys = <&combphy PHY_TYPE_PCIE>;
phy-names = "pcie-phy";
```

<!-- en PDF p.51; unit 250 -->

Pour USB 3.0 PHY, il ne prend en charge que SuperSpeed, et il fonctionne avec USB 2.0 PHY OTG port pour comprendre comme tout USB 3.0/2.0/1.1/1.0. Certaines caractéristiques clés du USB3.0 CombPhy sont:

<!-- en PDF p.52; unit 251 -->

Prend en charge 5.0Gb/s transmission de données série Interface parallèle 16 bits ou 32 bits pour transmettre et recevoir des données USB SuperSpeed Permet l'intégration de composants à grande vitesse dans un bloc fonctionnel unique vu par le concepteur de périphérique Récupération de données et d'horloges depuis le flux série sur le bus USB SuperSpeed Holding registres pour transmettre et recevoir des données Étapes de contrôle de la disparité directe pour l'utilisation dans la transmission du modèle de conformité 8b/10b encode/décode et indication d'erreur Important USB 3.0 PHY multiplex PHY phy_ops: rockchip_combphy_init: préparer l'horloge de référence PHY, définir le type et init PHY regitsters rockchip_combphy_exit: unprépare PHY référence horloge rockchip_combphy_power_on: utilisé pour le contrôleur USB 3.0 pour alimenter sur USB 3.0 PHY bloc rockchip_combphy_power_off: utilisé pour le contrôleur USB 3.0 pour alimenter USB 3.0 PHY bloc pour économiser l'énergie Autres fonctions importantes pour USB 3.0: rk1808_combphy_low_power_control: utilisé pour la commande de puissance inférieure pour USB 3.0 PHY lorsque le système entre en profondeur u3phy_mode_store/u3phy_mode_show: utilisé pour forcer USB 3.0 à fonctionner sur USB 2.0 uniquement via "u3phy_mode" dans des sysfs. Il doit réinitier le xHCI lorsque le commutateur entre USB 2.0 seulement et USB 2.0/3.0 mode dynamiquement. Pour réinitialiser le xHCI, nous utilisons le nœud "otg_mode" dans les sysfs pour supprimer/ajouter le HCD xHCI.

<!-- en PDF p.52; unit 252 -->

```text
#1. Default is USB 3.0 OTG mode, config to USB 2.0 only mode
   echo u2 > /sys/devices/platform/[u3phy dev name]/u3phy_mode
   echo host > /sys/devices/platform/[u2phy dev name]/otg_mode

#2. Default is USB 3.0 Host mode, config to USB 2.0 only mode
   echo otg > /sys/devices/platform/[u2phy dev name]/otg_mode
   echo u2 > /sys/devices/platform/[u3phy dev name]/u3phy_mode
   echo host > /sys/devices/platform/[u2phy dev name]/otg_mode

#3. Default is USB 2.0 only Host mode, config to USB 3.0 mode
   echo otg > /sys/devices/platform/[u2phy dev name]/otg_mode
   echo u3 > /sys/devices/platform/[u3phy dev name]/u3phy_mode
   echo host > /sys/devices/platform/[u2phy dev name]/otg_mode
```

<!-- en PDF p.52; unit 253 -->

Note: [u3phy dev name] et [u2phy dev name] doivent être modifiés pour les noms spécifiques de nœud PHY correspondant au mode par défaut de SoC; USB, qui est déterminé par l'attribut "dr_mode" dans le DTS du contrôleur DWC3;

<!-- en PDF p.53; unit 254 -->

### 5.3 Pilotes de contrôleur USB {#53-usb-controller-drivers}

<!-- en PDF p.53; unit 255 -->

#### 5.3.1 Driver USB 2.0 OTG {#531-usb-20-otg-driver}

<!-- en PDF p.53; unit 256 -->

5.3.1.1 Cadre de pilotage USB 2.0 OTG

<!-- en PDF p.53; unit 257 -->

L'OTG USB 2.0 utilise un contrôleur DWC2. Le diagramme de bloc au niveau du système est présenté à la figure 5-2 ci-dessous. Le contrôleur DWC2 possède à la fois l'interface maître AHB et l'interface esclave AHB. C'est parce que le contrôleur DWC2 a DMA interne pour déplacer les données entre USB FIFO et Memory via le bus AHB. En même temps, veuillez noter que la case verte de la figure est la fonction matérielle IP optionnelle. Le contrôleur DWC2 du Rockchip SoC ne supporte pas la fonction DMA externe et endp_multi_proc_interrupt. Le protocole d'interface pour la communication avec le PHY USB est UTMI +.

<!-- en PDF p.53; unit 258 -->

![Figure technique source anglaise, PDF p.53](/docs/rockchip-linux-usb/assets/en-p053-figure-01.webp)

<!-- en PDF p.53; unit 259 -->

Figure 5-2 Schéma de bloc du système de contrôleur DWC2 La figure 5-3 ci-dessous illustre la hiérarchie de manipulation des interruptions du contrôleur DWC2. On peut voir à partir de la figure que DWC2 supporte l'interruption/l'interruption/l'interruption/l'interruption de l'hôte. Ces trois types d'interruptions comprennent également les sous-interruptions. Toutes les interruptions sont reliées au module de traitement d'interruption de la puce par un signal d'interruption total.

<!-- en PDF p.54; unit 260 -->

![Figure technique de source anglaise, PDF p.54](/assets/localized/figures/en/fae42477e2abd8c5501a.webp)

<!-- en PDF p.54; unit 261 -->

Figure 5-3 Niveau d'interruption du contrôleur DWC2

<!-- en PDF p.54; unit 262 -->

5.3.1.2 Aperçu du pilote USB 2.0 OTG

<!-- en PDF p.54; unit 263 -->

1. Code du pilote USB 2.0 OTG Controller La plateforme Rockchip dispose de deux ensembles de pilotes de contrôleur DWC2 : pilote dwc2 et pilote dwc_otg_310 dwc2 : (utilisé pour la plupart des SoCs) pilotes/usb/dwc2/* pilote dwc_otg_310 : (driver Legacy, utilisé uniquement pour les pilotes RK3288/RK3368)/usb/dwc_otg_310/*

<!-- en PDF p.54; unit 264 -->

2. Description du code de pilote de contrôleur USB 2.0 OTG Compte tenu de Linux-4.19 et du nouveau noyau, les contrôleurs DWC2 de toutes les puces ont utilisé le pilote dwc2 au lieu de l'ancien pilote dwc_otg_310, donc ce document se concentre sur le pilote dwc2.

<!-- en PDF p.55; unit 265 -->

USB OTG 2.0 est un contrôleur de périphériques double-rôle, qui prend en charge les fonctions de l'appareil et de l'hôte et est entièrement conforme aux spécifications OTG Supplement à USB2.0, et supporte le transfert à grande vitesse (480Mbps), à pleine vitesse (12Mbps), à basse vitesse (1.5Mbps). La structure du code de conduite dwc2 est la suivante:

<!-- en PDF p.55; unit 266 -->

```text
~/src/android_Q/kernel/drivers/usb/dwc2$ tree .
├── core.c (dwc2 core reset, configure core param and other general operations)
├── core.h
├── core_intr.c (dwc2 general interrupt events, including otg intr, id intr, wakeup intr,
etc.)
├── debugfs.c (dwc2 debug interface, such as printing register information)
├── debug.h
├── gadget.c (all tasks related to dwc2 gadget mode, such as gadget initialization, gadget
interrupt event)
├── hcd.c (dwc2 host mode related tasks and core init, phy init, device/host mode switching)
├── hcd_ddma.c (dwc2 descriptor DMA related tasks)
├── hcd.h
├── hcd_intr.c (handling of all interrupt events in dwc2 host mode)
├── hcd_queue.c (dwc2 host mode transmission queue processing)
├── hw.h
├── Kconfig
├── Makefile
├── pci.c (initialization of pci bus interface, Rockchip dwc2 uses AHB bus)
└── platform.c (implement dwc2 probe, initialize dwc2 lowlevel hw resources according to
core_params configuration of different chips)
```

<!-- en PDF p.55; unit 267 -->

5.3.1.3 Interface de débogage USB 2.0 OTG

<!-- en PDF p.55; unit 268 -->

Exemple d'interface de débogage du pilote DWC2 (RK3328 SoC) :

<!-- en PDF p.55; unit 269 -->

```text
rk3328_box:/sys/kernel/debug/ff580000.usb # ls
ep0   ep2out ep4out ep6out ep8in  ep9in  fifo    state
ep1in ep3in  ep5in  ep7in  ep8out ep9out regdump testmode
```

<!-- en PDF p.55; unit 270 -->

ep*in/out: Affiche l'état du paramètre donné (un est enregistré pour chaque paramètre disponible). fifo: Affiche les informations FIFO pour le fifo global et toutes les FIFO de transmission périodique. état: montre l'état général du matériel et quelques informations générales sur chacun des paramètres disponibles pour le système. regdump: Gets register valeurs of core. testmode: Modifie le mode de test usb actuel. Exemple d'interface de débogage du pilote DWC_OTG_310 (RK3288 SoC) :

<!-- en PDF p.56; unit 271 -->

```text
rk3288:/sys/devices/platform/ff580000.usb # ls
busconnected  fr_interval gsnpsid   modalias       regoffset     uevent
buspower      gadget      guid      mode           regvalue      usb5
bussuspend    ggpio       gusbcfg   mode_ch_tim_en remote_wakeup wr_reg_test
devspeed      gnptxfsiz   hcd_frrem pools          spramdump
disconnect_us gotgctl     hcddump   power          subsystem
driver        gpvndctl    hprt0     rd_reg_test    test_sq
enumspeed     grxfsiz     hptxfsiz  regdump        udc

rk3328_box:/sys/devices/platform/ff580000.usb/driver # ls
bind       dwc_otg_conn_en force_usb_mode uevent vbus_status
debuglevel ff580000.usb    op_state       unbind versio
```

<!-- en PDF p.56; unit 272 -->

busconnecté: Get ou définit le registre de statut de contrôle de base. fr_interval: En lecture, affiche la valeur de l'intervalle de trame HFIR. En écriture, rechargez dynamiquement le registre HFIR pendant l'exécution. L'application ne peut écrire une valeur à ce registre qu'après que le Port Enable bit du registre de contrôle et d'état du port hôte (HPRT.PrtEnaPort) a été défini. gsnpsid: obtient la valeur du Synopsys ID Regester. regoffset: définit l'offset du registre pour le prochain accès au registre. buspower: obtient ou définit l'état de puissance du bus (0 - Off ou 1 - On). guid: obtient ou définit la valeur du registre d'identification utilisateur. regvalue: Get ou définit la valeur du registre à l'offset dans l'attribut regoffset. bussuspend: Suspend le bus USB. ggpio: Get ou fixe la valeur dans les 16 bits inférieurs du Registre général des IO ou les 16 bits supérieurs. gsbcfg: Get ou définit le Registre de configuration USB de base. mode_ch_tim_en : Ce bit est utilisé pour activer ou désactiver le noyau hôte pour attendre 200 cycles d'horloges PHY à la fin de Resume pour changer le signal d'opmode en PHY à 00 après Suspend ou LPM. remote_wakeup: En lecture, affiche l'état du réveil à distance. En écriture, initie un réveil à distance de l'hôte. Lorsque bit 0 est 1 et Remote Wakeup est activé, le bit de signalisation Remote Wakeup dans le registre de contrôle des périphériques est réglé pour 1 milli-seconde. wr_reg_test: Affiche le temps nécessaire pour écrire le registre NGPTXFSIZ plusieurs fois (la sortie indique le nombre de fois que le registre est écrit). devspeed: obtient ou définit la vitesse du périphérique dans le registre DCFG. gnptxfsiz: obtient ou définit le registre non périodique des tailles de transmission. spramdump: vide le contenu des registres de cœur. disconnect_us: En lecture, affiche l'état de disconnect_device_us. En écriture, définit disconnect_us qui provoque une déconnexion douce pour 100us. Applicable uniquement pour le mode de fonctionnement de l'appareil. getgctl: Obtient ou définit le registre d'état du contrôle de base. hcddump: Dompte l'état HCD actuel.

<!-- en PDF p.57; unit 273 -->

gpvndctl : obtient ou définit le registre de contrôle des fournisseurs PHY. hprt0 : obtient ou définit la valeur dans le registre de contrôle et d'état du port hôte. rd_reg_test: Affiche le temps nécessaire pour lire le registre GPNTXFSIZ à plusieurs reprises (la sortie indique le nombre de fois que le registre est lu). test_sq: obtient ou définit l'utilisation du contrôleur USB attribut test_sq. enumspeed: obtient le dénombrement de l'appareil Vitesse. grxfsiz: obtient ou définit le registre des tailles de la FIFO Receive. hptxfsiz: obtient la valeur de l'hôte Transmet périodiquement FIFO. regdump: vide le contenu des registres de base. dwc_otg_conn_en : Activer ou désactiver la connexion au PC en mode périphérique. force_usb_mode: Mode de travail de force du noyau (0 - Normal, 1 - Hôte, 2 - Appareil). vbus_status: obtient la tension de VBUS. debuglevel: obtient ou définit le niveau de débogueur du pilote. op_state: Get ou set the operational State, pendant les transations (a_host>>a_peripherial et b_device=>b_host) cela peut ne pas correspondre au noyau mais permet au logiciel de déterminer les transitions. version: Gets the Driver Version.

<!-- en PDF p.57; unit 274 -->

#### 5.3.2 Pilote hôte USB 2.0 {#532-usb-20-host-driver}

<!-- en PDF p.57; unit 275 -->

5.3.2.1 Cadre du contrôleur d'hôte USB 2.0

<!-- en PDF p.57; unit 276 -->

Le contrôleur USB 2.0 Host est composé d'un contrôleur USB 2.0 EHCI et d'un contrôleur USB 1.1 OHCI. La case verte de la figure 5-4 est la fonction matérielle IP optionnelle. Le contrôleur USB 2.0 Host du Rockchip SoC est configuré comme un contrôleur EHCI et un contrôleur OHCI, et communique avec le PHY USB par l'interface UTMI +. EHCI et OHCI utilisent le DMA interne pour accéder à la mémoire du système via le bus AHB. EHCI est responsable de la gestion des transactions de transmission à haute vitesse, et OHCI est responsable de la gestion des transactions de transmission à grande vitesse et à faible vitesse.

<!-- en PDF p.58; unit 277 -->

![Figure technique de source anglaise, PDF p.58](/docs/rockchip-linux-usb/assets/en-p058-figure-01.webp)

<!-- en PDF p.58; unit 278 -->

Figure 5-4 Schéma de bloc du système de contrôleur EHCI et OHCI

<!-- en PDF p.58; unit 279 -->

5.3.2.2 Aperçu du pilote hôte USB 2.0

<!-- en PDF p.58; unit 280 -->

1. USB 2.0 Driver code d'hôte / pilote USB/hôte/ehci* (USB 2.0 Driver hôte) drivers/usb/host/ohci* (USB 1.1/1.0 Driver hôte)

<!-- en PDF p.58; unit 281 -->

2. Description de la structure du code de pilote d'hôte USB 2.0 La structure du code de pilote driver ehci est la suivante : Les autres fichiers de pilotes driver ehci non listés sont des pilotes de plate-forme ehci mis en œuvre par différents fournisseurs, tels que ehci- exynos.c. La conception du contrôleur EHCI de Rockchip est conforme aux spécifications standard du contrôleur EHCI, de sorte que le pilote général de plate-forme ehci "ehci-platform.c" est utilisé.

<!-- en PDF p.59; unit 282 -->

```text
~/src/android_Q/kernel/drivers/usb/host$ tree
├── ehci-dbg.c (ehci debugfs debugging interface, such as printing ehci register
information)
├── ehci.h
├── ehci-hcd.c (Initialization of ehci controller, interrupt event processing, urb queue
management, etc.)
├── ehci-hub.c (control and status query of ehci root hub, bus suspend/resume)
├── ehci-mem.c (allocation and initialization of ehci mem, allocation and initialization of
qtd/qh resources)
├── ehci-pci.c (Initialization of pci bus interface, Rockchip ehci uses AHB bus, does not
use this driver)
├── ehci-platform.c (ehci universal platform driver, implement ehci probe, register ehci hcd
with usb bus, enable ehci controller)
├── ehci-q.c (processing of ehci qtd/qh transmission queue)
├── ehci-sched.c (cyclic transmission scheduling processing of ehci interrupt, iso, split
iso)
├── ehci-sysfs.c (ehci sysfs debugging interface, display companion controller, display
uframe_periodic_max)
├── ehci-timer.c (task processing related to ehci timer)
```

<!-- en PDF p.59; unit 283 -->

Structure importante de l'EHCI :

<!-- en PDF p.59; unit 284 -->

```text
static const struct hc_driver ehci_hc_driver = {
    .description =      hcd_name,
    .product_desc =     "EHCI Host Controller",
    .hcd_priv_size =    sizeof(struct ehci_hcd),
    /*
     * generic hardware linkage
     */
    .irq =          ehci_irq,
    .flags =        HCD_MEMORY | HCD_USB2 | HCD_BH,
    /*
     * basic lifecycle operations
     */
    .reset =        ehci_setup,
    .start =        ehci_run,
    .stop =         ehci_stop,
    .shutdown =     ehci_shutdown,
    /*
     * managing i/o requests and associated device resources
     */
    .urb_enqueue =      ehci_urb_enqueue,
    .urb_dequeue =      ehci_urb_dequeue,
    .endpoint_disable = ehci_endpoint_disable,
    .endpoint_reset =   ehci_endpoint_reset,
    .clear_tt_buffer_complete = ehci_clear_tt_buffer_complete,
    /*
     * scheduling support
     */
    .get_frame_number = ehci_get_frame,
    /*
     * root hub support
     */
    .hub_status_data =  ehci_hub_status_data,
    .hub_control =      ehci_hub_control,
    .bus_suspend =      ehci_bus_suspend,
    .bus_resume =       ehci_bus_resume,
    .relinquish_port =  ehci_relinquish_port,
    .port_handed_over = ehci_port_handed_over,
    /*
     * device support
     */
    .free_dev =     ehci_remove_device,
};
```

<!-- en PDF p.60; unit 286 -->

La structure du code de pilote ochi est la suivante : Les autres fichiers de pilotes ohci non listés sont les pilotes ohci de plate-forme mis en œuvre par différents fournisseurs, tels que ohci- exynos.c. La conception du contrôleur OHCI de la puce Rockchip est conforme aux spécifications standard du contrôleur OHCI, de sorte que le pilote général de plate-forme ohci "ohci-platform.c" est utilisé.

<!-- en PDF p.60; unit 287 -->

```text
~/src/android_Q/kernel/drivers/usb/host$ tree
├── ohci-dbg.c (ohci debugfs debugging interface, such as printing ohci register
information)
├── ohci.h
├── ohci-hcd.c (initialization of ohci controller, interrupt event processing, urb queue
management, etc.)
├── ohci-hub.c (control and status query of ohci root hub, bus suspend/resume)
├── ohci-mem.c (allocation and initialization of ohci mem, allocation and initialization of
td/ed resources)
├── ohci-pci.c (Initialization of pci bus interface, Rockchip ohci uses AHB bus, does not
use this driver file)
├── ohci-platform.c (ohci universal platform driver, implement ohci probe, register ohci hcd
with usb bus, enable ohci controller)
├── ohci-q.c (handling of ohci td/ed transmission queue)
```

<!-- en PDF p.60; unit 288 -->

Structures importantes de l'ICHO :

<!-- en PDF p.60; unit 289 -->

```text
static const struct hc_driver ohci_hc_driver = {
    .description =          hcd_name,
    .product_desc =         "OHCI Host Controller",
    .hcd_priv_size =        sizeof(struct ohci_hcd),
    /*
     * generic hardware linkage
    */
    .irq =                  ohci_irq,
    .flags =                HCD_MEMORY | HCD_USB11,
    /*
    * basic lifecycle operations
    */
    .reset =                ohci_setup,
    .start =                ohci_start,
    .stop =                 ohci_stop,
    .shutdown =             ohci_shutdown,
    /*
     * managing i/o requests and associated device resources
    */
    .urb_enqueue =          ohci_urb_enqueue,
    .urb_dequeue =          ohci_urb_dequeue,
    .endpoint_disable =     ohci_endpoint_disable,
    /*
    * scheduling support
    */
    .get_frame_number =     ohci_get_frame,
    /*
    * root hub support
    */
    .hub_status_data =      ohci_hub_status_data,
    .hub_control =          ohci_hub_control,
#ifdef CONFIG_PM
    .bus_suspend =          ohci_bus_suspend,
    .bus_resume =           ohci_bus_resume,
#endif
    .start_port_reset = ohci_start_port_reset,
};
```

<!-- en PDF p.61; unit 291 -->

5.3.2.3 Interface de débogage d'hôte USB 2.0

<!-- en PDF p.61; unit 292 -->

Exemple (RK3399 USB 2.0 EHCI/OHCI) Interface de débogage du pilote EHCI (nécessite d'activer CONFIG_DYNAMIC_DEBUG)

<!-- en PDF p.61; unit 293 -->

```text
rk3399_box:/sys/kernel/debug/usb/ehci/fe380000.usb # ls
async bandwidth periodic registers

rk3399:/sys/devices/platform/fe380000.usb # ls
companion driver_override of_node power     uevent              usb5
driver    modalias        pools   subsystem uframe_periodic_max usbmon
```

<!-- en PDF p.61; unit 294 -->

async: Domptez un instantané de l'Async Schedule. bande passante: Dump the HS Bandwidth Table. preparely: Dump a snapshot of the Périodique Schedule. registers: Dump Capacity Registers, Interrupt Params and Operational Registers. company: Print EHCI's company controller information uframe_periodic_max: Affiche la bande passante maximale utilisable pour la transmission périodique EHCI, la valeur par défaut est de 100 (unité: microsecondes), et le maximum peut être configuré à 125 microsecondes

<!-- en PDF p.62; unit 295 -->

Interface de débogage du pilote OHCI (nécessaire pour activer CONFIG_DYNAMIC_DEBUG)

<!-- en PDF p.62; unit 296 -->

```text
rk3399_box:/sys/kernel/debug/usb/ohci/fe3a0000.usb # ls
async periodic registers
```

<!-- en PDF p.62; unit 297 -->

async: Display Control and Bulk Lists unit, pour une simplicité périodique: Domptez un instantané des registres Périodiques (et chargez): Dump driver info, puis enregistrez dans l'ordre Spec et d'autres registres affectent principalement les horaires de la trame

<!-- en PDF p.62; unit 298 -->

#### 5.3.3 Driver USB 3.0 OTG {#533-usb-30-otg-driver}

<!-- en PDF p.62; unit 299 -->

5.3.3.1 Cadre de contrôleur USB 3.0 OTG

<!-- en PDF p.62; unit 300 -->

Le contrôleur USB 3.0 OTG est le contrôleur DWC3, comme le montre la figure 5-5 ci-dessous.

<!-- en PDF p.62; unit 301 -->

![Figure technique source anglaise, PDF p.62](/docs/rockchip-linux-usb/assets/en-p062-figure-01.webp)

<!-- en PDF p.62; unit 302 -->

Figure 5-5 Contrôleur DWC3 diagramme de bloc de niveau système USB 3.0 OTG Contrôleur est Synopsys DesignWare Core USB 3.0 contrôleur intégré avec xHCI USB 3.0 contrôleur hôte. Il peut agir comme hôte statique, périphérique statique, USB2.0/3.0 OTG Un périphérique ou périphérique B se basant sur l'état de l'ID d'entrée de USB2.0 PHY ou DFP/UFP/Data Role Swap défini dans la spécification USB TypeC. Il peut effectuer la transmission de données entre l'hôte et le périphérique comme hôte ou périphérique pour Super-Speed/High-Speed/Full-Speed/Low-Speed. Les caractéristiques du contrôleur USB3.0 sont les suivantes: Support USB 3.0/2.0/1.1/1.0

<!-- en PDF p.63; unit 303 -->

Contrôleur d'hôte xHCI intégré Seul le mode DRD (rôle dule) est pris en charge, Le mode OTG n'est pas pris en charge Les fonctions de périphérique et d'hôte ne peuvent pas être utilisées simultanément Le port USB2.0 et le port USB3.0 Le port d'hôte peuvent être utilisés indépendamment en même temps Le port USB2.0 et le port USB3.0 Le port d'appareil ne peut pas être utilisé indépendamment en même temps Seul le mode DMA est pris en charge, Le mode esclave n'est pas pris en charge Nécessite la mémoire système (Sram/Dram) xHCI est un contrôleur d'hôte standard USB3.0, avec l'interface PC USB 3.0. Et, il peut prendre en charge Force USB2.0 seulement en mode.

<!-- en PDF p.63; unit 304 -->

5.3.3.2 Aperçu du pilote USB 3.0 OTG

<!-- en PDF p.63; unit 305 -->

1. USB 3.0 OTG drivers/usb/dwc3/* (USB 3.0 OTG Global core and Peripheral driver) drivers/usb/host/xhci* (USB 3.0 Host driver)

<!-- en PDF p.63; unit 306 -->

2. Description de la structure du code de pilote USB 3.0 OTG Linux-4.19 Le pilote de contrôleur USB DWC3 a été considérablement amélioré par rapport à Linux-4.4, mais la structure du fichier de code reste fondamentalement la même. Les différences se reflètent principalement dans : Linux-4.19 ajouté fichier pilote drd.c pour la commutation dynamique du mode rote dule ; Linux-4.19 supprime le fichier dwc3-rockchip.c et utilise le pilote générique dwc3-of-simple.c à la place ; Linux-4.19 conserve toujours dwc3-rockchip-inno.c, qui est dédié à la puce RK3328/RK3228H ; Linux-4.19 La structure du code de pilote DWC3 et xHCI est la suivante:

<!-- en PDF p.63; unit 307 -->

```text
~/src/kernel-4.19/drivers/usb/dwc3$ tree .
├── core.c (implementation of dwc3 core probe, allocate various resources, initialize
controller, PM runtime management)
├── core.h
├── debugfs.c (implementation of dwc3 debugfs debug interface)
├── debug.h
├── drd.c (dwc3 drd/otg mode dynamic switching processing)
├── dwc3-of-simple.c (dwc3 universal platform driver, realize the first level
dwc3_of_simple_probe of dwc3, and call the second level dwc3_probe of dwc3 core through
of_platform_populate)
├── dwc3-pci.c (Initialization of pci bus interface, Rockchip dwc3 uses AXI bus, does not
use this driver file)
├── dwc3-rockchip-inno.c (glue layer for RK3328/RK3228H, increase the realization of
disconnect work)
├── ep0.c (task processing of dwc3 gadget ep0)
├── gadget.c (dwc3 gadget endpoint task processing except ep0, interrupt entry function
implementation)
├── gadget.h
├── host.c (dwc3 host resource allocation, and call xhci_plat_probe of xHCI through
platform_device_add)
├── io.h
├── Kconfig
├── Makefile
├── trace.c (Dwc3 trace implementation, Linux-based trace interface)
├── trace.h
└── ulpi.c (code implementation of ulpi phy interface, Rockchip dwc3 does not use ulpi)

~/src/kernel-4.19/drivers/usb/host$ tree
├── xhci.c (initialize xhci_hc_driver, start xHCI controller, manage urb queue, etc.)
├── xhci-dbg.c (realize debug function for printing log)
├── xhci-dbgcap.c (xHCI hardware module debug capability function is not supported by
Rockchip)
├── xhci-dbgcap.h
├── xhci-debugfs.c (xHCI debugfs debugging interface)
├── xhci-debugfs.h
├── xhci-ext-caps.c (xHCI extended capability function implementation, not supported by
Rockchip)
├── xhci-ext-caps.h
├── xhci.h
├── xhci-hub.c (xHCI root hub control and status query, bus suspend/resume)
├── xhci-mem.c (xHCI mem management, including allocation, initialization, release and other
operations)
├── xhci-pci.c (Initialization of pci bus interface, Rockchip xHCI uses AXI bus, does not
use this driver file)
├── xhci-plat.c (xHCI universal platform driver, implement xhci_plat_probe, Rockchip uses
this driver)
├── xhci-plat.h
├── xhci-ring.c (management of xHCI transfer/command/event ring)
├── xhci-trace.c (xHCI trace implementation, Linux-based trace interface)
└── xhci-trace.h
```

<!-- en PDF p.64; unit 309 -->

Structure Gadget importante :

<!-- en PDF p.64; unit 310 -->

```text
static const struct usb_gadget_ops dwc3_gadget_ops = {
    .get_frame      = dwc3_gadget_get_frame,
    .wakeup         = dwc3_gadget_wakeup,
    .set_selfpowered    = dwc3_gadget_set_selfpowered,
    .pullup         = dwc3_gadget_pullup,
    .udc_start      = dwc3_gadget_start,
    .udc_stop       = dwc3_gadget_stop,
};
```

<!-- en PDF p.64; unit 311 -->

Structure importante de l'hôte :

<!-- en PDF p.64; unit 312 -->

```text
static const struct hc_driver xhci_hc_driver = {
    .description =      "xhci-hcd",
    .product_desc =     "xHCI Host Controller",
    .hcd_priv_size =    sizeof(struct xhci_hcd *),
    /*
     * generic hardware linkage
     */
    .irq =          xhci_irq,
    .flags =        HCD_MEMORY | HCD_USB3 | HCD_SHARED,
    /*
     * basic lifecycle operations
     */
    .reset =        NULL, /* set in xhci_init_driver() */
    .start =        xhci_run,
    .stop =         xhci_stop,
    .shutdown =     xhci_shutdown,
    /*
     * managing i/o requests and associated device resources
     */
    .urb_enqueue =      xhci_urb_enqueue,
    .urb_dequeue =      xhci_urb_dequeue,
    .alloc_dev =        xhci_alloc_dev,
    .free_dev =     xhci_free_dev,
    .alloc_streams =    xhci_alloc_streams,
    .free_streams =     xhci_free_streams,
    .add_endpoint =     xhci_add_endpoint,
    .drop_endpoint =    xhci_drop_endpoint,
    .endpoint_reset =   xhci_endpoint_reset,
    .check_bandwidth =  xhci_check_bandwidth,
    .reset_bandwidth =  xhci_reset_bandwidth,
    .address_device =   xhci_address_device,
    .enable_device =    xhci_enable_device,
    .update_hub_device =    xhci_update_hub_device,
    .reset_device =     xhci_discover_or_reset_device,
    /*
     * scheduling support
     */
    .get_frame_number = xhci_get_frame,
    /*
     * root hub support
     */
    .hub_control =      xhci_hub_control,
    .hub_status_data =  xhci_hub_status_data,
    .bus_suspend =      xhci_bus_suspend,
    .bus_resume =       xhci_bus_resume,
    /*
     * call back when device connected and addressed
     */
    .update_device =        xhci_update_device,
    .set_usb2_hw_lpm =  xhci_set_usb2_hardware_lpm,
    .enable_usb3_lpm_timeout =  xhci_enable_usb3_lpm_timeout,
    .disable_usb3_lpm_timeout = xhci_disable_usb3_lpm_timeout,
    .find_raw_port_number = xhci_find_raw_port_number,
};
```

<!-- en PDF p.66; unit 314 -->

5.3.3.3 Interface de débogage USB 3.0 OTG

<!-- en PDF p.66; unit 315 -->

Exemple (Linux-4.19 RK3399 USB 3.0 OTG0)

<!-- en PDF p.66; unit 316 -->

```text
console:/sys/kernel/debug/fe800000.dwc3 # ls
ep0in  ep1in  ep2in  ep3in  ep4in  ep5in  ep6out     lsp_dump regdump
ep0out ep1out ep2out ep3out ep4out ep5out link_state mode     testmode

console:/sys/kernel/debug/fe800000.dwc3/ep0in # ls
descriptor_fetch_queue rx_info_queue    trb_ring
event_queue            rx_request_queue tx_fifo_queue
rx_fifo_queue          transfer_type    tx_request_queue

console:/sys/kernel/debug/usb/xhci/xhci-hcd.0.auto # ls
command-ring ports          reg-ext-legsup:00   reg-op
devices      reg-cap        reg-ext-protocol:00 reg-runtime
event-ring   reg-ext-dbc:00 reg-ext-protocol:01
```

<!-- en PDF p.66; unit 317 -->

Nœuds de débogage communs: mode: dr_mode read or store testmode: Set DWC3 pour entrer le mode de test HighSpeed pour le test du diagramme d'oeil link_state: Lien état read or store regdump: Dump registres of DWC3 ep*in/out: Directory of EP debug files descriptor_fetch_queue: Dump the available DescFetchQ space of EP rx_info_queue: Domptez l'espace RXInfoQ disponible d'EP trb_ring: Dumpez le bassin TRB d'EP event_queue: Dump l'espace EventQ avaliable d'EP rx_request_queue: Dump l'espace RxReqQ avaliable d'EP tx_fifo_queue: Dump l'espace TxFIFO avaliable d'EP rx_fifo_queue: Domptez l'espace RxFIFO avalable d'EP transfer_type: Imprimer le Type de Transfert d'EP tx_request_queue: Dump l'espace TxReqQ abaliable de l'anneau de commande EP: Imprimer les informations d'état de l'anneau de commande xHCI: Imprimer les informations d'état de l'anneau d'événement xHCI reg-op: Imprimer l'information d'état de l'enregistrement xHCI USB 3.0 Point de repère OTG

<!-- en PDF p.67; unit 318 -->

sys/kernel/debug/tracing/events/xhci-hcd sys/kernel/debug/tracing/events/dwc3 Pour plus de détails, veuillez consulter: sys/kernel/debug/tracing/README USB 3.0 OTG switch fonction: via la méthode logicielle, forcez OTG à travailler en mode hôte ou en mode périphérique sans être affecté par le circuit matériel USB. Commande de commutateur OTG 3.0 Linux-4.4 (utilisée uniquement pour RK3399) :

<!-- en PDF p.67; unit 319 -->

```text
#RK3399 Type-C0 USB OTG switch command
#1.Force host mode
  echo host > sys/kernel/debug/usb@fe800000/rk_usb_force_mode
#2.Force peripheral mode
  echo peripheral > sys/kernel/debug/usb@fe800000/rk_usb_force_mode
```

<!-- en PDF p.67; unit 320 -->

Linux-4.4 nouvelle commande (utilisée uniquement pour RK3399/RK1808):

<!-- en PDF p.67; unit 321 -->

```text
#RK3399 Type-C0 USB OTG switch command
#1.Force host mode
  echo host > sys/devices/platform/usb0/dwc3_mode
#2.Force peripheral mode
  echo peripheral > sys/devices/platform/usb0/dwc3_mode

#RK1808 USB OTG switch command
#1.Force host mode
  echo host > sys/devices/platform/usb/dwc3_mode
#2.Force peripheral mode
  echo peripheral > sys/devices/platform/usb/dwc3_mode
```

<!-- en PDF p.67; unit 322 -->

Commande de commutateur OTG USB 3.0 Linux-4.19 (utilisée pour tous les SoC avec contrôleur DWC3)

<!-- en PDF p.67; unit 323 -->

```text
#RK3399 Type-C0 USB OTG switch command
#1.Force host mode
  echo host > sys/devices/platform/ff770000.syscon/ff770000.syscon:usb2-phy@e450/otg_mode
#2.Force peripheral mode
  echo peripheral > sys/devices/platform/ff770000.syscon/ff770000.syscon:usb2-
phy@e450/otg_mode

#For other SoCs, the method is similar, just search for the "otg_mode" node under the
sys/devices/platform path, and then set the node.
```

<!-- en PDF p.68; unit 324 -->

Commande de commutateur OTG USB 3.0 Linux-5.10 (utilisée pour tous les SoC avec contrôleur DWC3)

<!-- en PDF p.68; unit 325 -->

```text
#RK3588 Type-C0 USB OTG switch command
#Method1. [Legacy] use usb phy node
#1.Force host mode
  echo host > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-phy@0/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-
phy@0/otg_mode

#Method2.[New] use usb controller node
#1.Force host mode
  echo host > /sys/kernel/debug/usb/fc000000.usb/mode
#2.Force peripheral mode
  echo device > /sys/kernel/debug/usb/fc000000.usb/mode

#For other SoCs, the method is similar, just search for the "otg_mode" or "mode" node under
the sys path, and then set the node.
```

<!-- en PDF p.68; unit 326 -->

### 5.4 Débit de traitement du pilote et du logiciel GPIO USB {#54-usb-gpio-driver-and-software-processing-flow}

<!-- en PDF p.68; unit 327 -->

Linux prend en charge les pilotes USB GPIO, y compris:

<!-- en PDF p.68; unit 328 -->

1. Le pilote USB-conn-gpio Documentation/devicetree/bindings/connector/usb-connector.yaml drivers/usb/common/usb-conn-gpio.c Il gère les interruptions vbus/id GPIO et met le mode USB Device/Host à travers usb_role_switch, en prenant en charge la fonction de notification de rôle de recharge SDP.

<!-- en PDF p.68; unit 329 -->

2. Le pilote extcon-usb-gpio Documentation/devicetree/bindings/extcon/extcon-usb-gpio.txt drivers/extcon/extcon-usb-gpio.c Il gère les interruptions vbus/id GPIO et définit l'état EXTCON_USB/EXTCON_USB_HOST à travers des événements extcon.

<!-- en PDF p.68; unit 330 -->

3. Le pilote phy-gpio-vbus-usb drivers/usb/phy/phy-gpio-vbus-usb.c Il gère le régulateur vbus et gère la connexion gadget USB (usb_gadget_vbus_connect/usb_gadget_vbus_disconnect) en fonction de l'état vbus. Le Rockchip SDK utilise le pilote extcon-usb-gpio.c pour interagir avec le PHY et le contrôleur USB2 par extcon, en complétant la détection de prise à chaud USB et le commutation de mode OTG.

<!-- en PDF p.69; unit 331 -->

#### 5.4.1 Débit de traitement logiciel USB VBUSDET GPIO {#541-usb-vbusdet-gpio-software-processing-flow}

<!-- en PDF p.69; unit 332 -->

Sur la base du design RK3506G EVB1, se référant au design USB VBUSDET GPIO Hardware Circuit Design, un transistor est ajouté entre l'entrée USB interface VBUS et le VBUSDET GPIO, qui inverse le niveau d'entrée VBUS. Le flux de traitement logiciel pour le branchement à chaud du périphérique USB est le suivant:

<!-- en PDF p.69; unit 333 -->

1. Connexion USB vers PC : transitions VBUS de bas à haut niveau --> déclenche l'interruption GPIO --> exécute la fonction de gestionnaire d'interruption GPIO, vérifie que GPIO est de bas niveau --> envoie un message extcon au pilote USB2 PHY --> appelle rockchip_usb2phy_usb_bvalid_enable() pour définir le signal valide GRF haut --> déclenche l'interruption de montée bvalid --> exécute la fonction de gestionnaire d'interruption rockchip_usb2phy_bvalid_irq, appels otg_sm_work --> effectue la détection de charge et exécute reprendre l'opération phy --> Pullup DP et le dénombrement de démarrage.

<!-- en PDF p.69; unit 334 -->

2. Déconnection USB depuis PC : transitions VBUS de niveau élevé à faible --> déclenche l'interruption GPIO --> exécute la fonction de gestionnaire d'interruption GPIO, vérifie que GPIO est de haut niveau --> envoie un message extcon au pilote USB2 PHY --> appelle rockchip_usb2phy_usb_bvalid_enable() pour contrôler le signal GRF bvalid faible (simultanément, il déclenchera également DWC2 contrôleur périphérique déconnecter interruption) --> otg_sm_work sondages GRF bvalid état de registre, détecte bvalid signal low --> exécute suspendre l'opération physique.

<!-- en diagram text units 335–348: transcribed in flow appendix -->

![Flux original; transcription modifiable à la fin, PDF p.70](/docs/rockchip-linux-usb/assets/en-p070-flow.webp)

![Flux original; transcription modifiable à la fin, PDF p.71](/docs/rockchip-linux-usb/assets/en-p071-flow.webp)

<!-- en PDF p.71; unit 349 -->

#### 5.4.2 Débit de traitement logiciel USB OTG_ID GPIO {#542-usb-otg_id-gpio-software-processing-flow}

<!-- en PDF p.71; unit 350 -->

1. Insertion du câble OTG : l'ID passe du niveau élevé par défaut au niveau bas --> déclenche l'interruption GPIO --> exécute la fonction de manipulation d'interruption GPIO, vérifie que l'ID est de faible niveau --> envoie un message extcon au pilote PHY USB2 --> définit le registre GRF IDDIG à faible --> déclenche l'interruption du contrôleur DWC2 --> effectue l'initialisation du mode hôte OTG.

<!-- en PDF p.71; unit 351 -->

2. Suppression du câble OTG : l'ID passe de niveau bas à niveau élevé --> déclenche l'interruption GPIO --> exécute la fonction de manipulation d'interruption GPIO, vérifie que l'ID est de niveau élevé --> envoie un message extcon au pilote USB2 PHY - -> définit le registre GRF IDDIG à niveau élevé --> déclenche l'interruption du contrôleur DWC2 --> effectue l'initialisation du mode périphérique OTG.

<!-- en diagram text units 352–362: transcribed in flow appendix -->

![Flux original; transcription modifiable à la fin, PDF p.72](/docs/rockchip-linux-usb/assets/en-p072-flow.webp)

![Flux original; transcription modifiable à la fin, PDF p.73](/docs/rockchip-linux-usb/assets/en-p073-flow.webp)

<!-- en PDF p.74; unit 363 -->

## 6. Configuration Gadget USB Android {#6-android-usb-gadget-configuration}

<!-- en PDF p.74; unit 364 -->

### 6.1 Cadre de Configfs Gadget USB {#61-usb-gadget-configfs-framework}

<!-- en PDF p.74; unit 365 -->

Depuis Linux-3.11, les Gadgets USB ont été configurés dans le cadre de Configfs, et le fichier android.c dans le répertoire Gadget a été supprimé du noyau. Les pilotes de classe de périphérique qui prennent en charge le cadre Configfs sont déplacés vers le répertoire drivers/usb/gadget/fonction . Pour savoir comment utiliser les Gadgets ConfigFS Android, veuillez consulter les documents Linux : Documentation/ABI/testing/configfs-usb-gadget-xxxx.txt Documentation/filesystems/configfs/configfs.txt Documentation/usb/gadget_configfs.txt Documentation/usb/gadget-testing.txt Serre-tout USB Configfs Interface TIZEN USB https://wiki.linaro.org/LMG/Kernel/AndroidConfigFSGadgets

<!-- en PDF p.74; unit 366 -->

### 6.2 Fichier de configuration Gadget USB {#62-usb-gadget-configuration-file}

<!-- en PDF p.74; unit 367 -->

Les scripts USB dans Android incluent:

<!-- en PDF p.74; unit 368 -->

```text
init.usb.rc
init.usb.configfs.rc
init.rk30board.usb.rc
fstab.rk30board.bootmode.emmc
```

<!-- en PDF p.74; unit 369 -->

1. init.usb.rc: fichiers RC standard Android, pas besoin de changement.

<!-- en PDF p.74; unit 370 -->

2. fstab.rk30board.bootmode.emmc: fichier fstab Android, il peut être utilisé pour configurer les chemins de montage de sdcard et de stockage USB. Sur la plateforme Rockchip, la Vold peut utiliser wildcard pour rechercher et faire correspondre automatiquement les chemins de montage USB.

<!-- en PDF p.74; unit 371 -->

```text
# for USB 2.0
/devices/platform/*.usb*         auto vfat defaults     voldmanaged=usb:auto
# for USB 3.0
/devices/platform/usb@*/*.dwc3*    auto vfat defaults     voldmanaged=usb:auto
```

<!-- en PDF p.75; unit 372 -->

3. init.rk30board.usb.rc et init.usb.configfs.rc: utilisé pour la configuration des fonctions USB.

<!-- en PDF p.75; unit 373 -->

```text
on boot
    mkdir /dev/usb-ffs 0770 shell shell
    mkdir /dev/usb-ffs/adb 0770 shell shell
    mount configfs none /config
    mkdir /config/usb_gadget/g1 0770 shell shell
    write /config/usb_gadget/g1/idVendor 0x2207
    write /config/usb_gadget/g1/bcdDevice 0x0310
    write /config/usb_gadget/g1/bcdUSB 0x0200
    mkdir /config/usb_gadget/g1/strings/0x409 0770
    write /config/usb_gadget/g1/strings/0x409/serialnumber ${ro.serialno}
    write /config/usb_gadget/g1/strings/0x409/manufacturer ${ro.product.manufacturer}
    write /config/usb_gadget/g1/strings/0x409/product ${ro.product.model}
    mkdir /config/usb_gadget/g1/functions/accessory.gs2
    mkdir /config/usb_gadget/g1/functions/audio_source.gs3
    mkdir /config/usb_gadget/g1/functions/ffs.adb
    mkdir /config/usb_gadget/g1/functions/mtp.gs0
    mkdir /config/usb_gadget/g1/functions/ptp.gs1
    mkdir /config/usb_gadget/g1/functions/rndis.gs4
    write /config/usb_gadget/g1/functions/rndis.gs4/wceis 1
    mkdir /config/usb_gadget/g1/functions/midi.gs5
    mkdir /config/usb_gadget/g1/configs/b.1 0770 shell shell
    mkdir /config/usb_gadget/g1/configs/b.1/strings/0x409 0770 shell shell
    write /config/usb_gadget/g1/os_desc/b_vendor_code 0x1
    write /config/usb_gadget/g1/os_desc/qw_sign "MSFT100"
    write /config/usb_gadget/g1/configs/b.1/MaxPower 500
    symlink /config/usb_gadget/g1/configs/b.1 /config/usb_gadget/g1/os_desc/b.1
    mount functionfs adb /dev/usb-ffs/adb uid=2000,gid=2000
    setprop sys.usb.configfs 1
    setprop sys.usb.controller "fe800000.dwc3"

on property:sys.usb.config=none && property:sys.usb.configfs=1
    write /config/usb_gadget/g1/os_desc/use 0
    setprop sys.usb.ffs.ready 0

on property:init.svc.adbd=stopped
    setprop sys.usb.ffs.ready 0

on property:sys.usb.config=mtp && property:sys.usb.configfs=1
    write /config/usb_gadget/g1/functions/mtp.gs0/os_desc/interface.MTP/compatible_id "MTP"
    write /config/usb_gadget/g1/os_desc/use 1
    write /config/usb_gadget/g1/idProduct 0x0001

on property:sys.usb.config=mtp,adb && property:sys.usb.configfs=1
    write /config/usb_gadget/g1/functions/mtp.gs0/os_desc/interface.MTP/compatible_id "MTP"
    write /config/usb_gadget/g1/os_desc/use 1
    write /config/usb_gadget/g1/idProduct 0x0011
```

<!-- en PDF p.76; unit 374 -->

Les trois attributs du numéro de série, fabricant et produit sont configurés dynamiquement par la couche d'application Android. Si le numéro de série n'est pas configuré avec succès, il peut faire en sorte que ADB soit inutilisable. "setprop sys.usb.controller" est utilisé pour activer le contrôleur USB correspondant de Gadget. Pour RK3399, il dispose de deux contrôleurs OTG, tous deux peuvent supporter la fonction de Gadget USB. Mais parce que l'architecture actuelle du pilote Gadget USB ne prend en charge qu'un seul contrôleur USB, il est nécessaire de configurer le contrôleur USB correspondant en fonction des exigences réelles du produit, comme RK3399 Android SDK, qui configure le Type-C0 comme la fonction Gadget USB par défaut.

<!-- en PDF p.76; unit 375 -->

```text
setprop sys.usb.controller "fe800000.usb"
```

<!-- en PDF p.76; unit 376 -->

Remarque : Le Cadre en Gadget USB ne prend en charge qu'un seul Gadget USB en même temps. Et RK3399 prend en charge deux contrôleurs USB 3.0 OTG (Type-C0 et Type-C1). Si vous souhaitez utiliser Type-C1 USB 3.0 comme Gadget USB au lieu de Type-C0, il suffit de changer deux configurations:

<!-- en PDF p.76; unit 377 -->

1. Utilisez le nom de contrôleur Type-C1 "fe900000.usb" au lieu de -fe800000.usb. dans init.rk30board.usb.rc.

<!-- en PDF p.76; unit 378 -->

```text
setprop sys.usb.controller "fe900000.usb"
```

<!-- en PDF p.76; unit 379 -->

2. définir dr_mode = "otg" dans le nœud usbdrd_dwc3_1 dans DTS.

<!-- en PDF p.76; unit 380 -->

```text
&usbdrd_dwc3_1 {
        status = "okay";
        dr_mode = "otg";  /* Configure Type-C1 USB Controller to OTG mode */
        extcon = <&fusb1>; /* Note: extcon should be configured according to actual
hardware */
};
```

<!-- en PDF p.76; unit 381 -->

### 6.3 Configuration de la carte USB VID et de l'ID {#63-usb-vid-and-pid-configuration}

<!-- en PDF p.76; unit 382 -->

La configuration USB VID et PID doit suivre les principes suivants : VID est fixé à 0x2207 (autorisé par USB-IF) PID peut être défini selon les exigences du produit, mais les 8 bits supérieurs doivent être 0 pour éviter les conflits avec Maskrom/Loader USB PID VID et PID d'accessoires doivent être configurés comme défini par Google USB-IF stipule que VID est unique à chaque fournisseur, et le même VID ne peut être autorisé pour différents fournisseurs VID et PID couramment utilisés dans la plate-forme Andorid sont définis comme suit:

<!-- en PDF p.77; unit 383 -->

| Fonction USB | VID | PID |
| --- | --- | --- |
| MTP | 0x2207 | 0x0001 |
| PTP | 0x2207 | 0x0002 |
| RNDIS | 0x2207 | 0x0003 |
| MIDI | 0x2207 | 0x0004 |
| UVC | 0x2207 | 0x0005 |
| ADB | 0x2207 | 0x0006 |
| MTP,ADB | 0x2207 | 0x0011 |
| PTP,ADB | 0x2207 | 0x0012 |
| RNDIS,ADB | 0x2207 | 0x0013 |
| MIDI,ADB | 0x2207 | 0x0014 |
| UVC,ADB | 0x2207 | 0x0015 |
| ACCESSORY | 0x18d1 | 0x18d1 |
| ACCESSORY,ADB | 0x18d1 | 0x2d01 |

<!-- en PDF p.77; unit 384 -->

### 6.4 Interface de débogage Gadget USB {#64-usb-gadget-debug-interface}

<!-- en PDF p.77; unit 385 -->

Configurer l'interface de configuration de Configfs Le noyau fournit des nœuds de périphérique pour afficher les informations de configuration de clé pour les Gadgets USB, comme suit:

<!-- en PDF p.77; unit 386 -->

```text
root@rk3399:/config/usb_gadget/g1 # ls
UDC          bDeviceProtocol bMaxPacketSize0 bcdUSB  functions idVendor strings
bDeviceClass bDeviceSubClass bcdDevice       configs idProduct os_desc
```

<!-- en PDF p.77; unit 387 -->

Se référer à Documentation/usb/gadget_configfs.txt Pour activer le gadget, il doit être lié à un contrôleur de périphériques UDC (USB Device Controller).

<!-- en PDF p.77; unit 388 -->

```text
echo <udc name> > UDC
#where <udc name> is one of those found in /sys/class/udc/*
```

<!-- en PDF p.77; unit 389 -->

Exemple : Contoller USB de type C0 à bind dans RK3399 vers UDC

<!-- en PDF p.78; unit 390 -->

```text
echo fe800000.dwc3 > config/usb_gadget/g1/UDC
```

<!-- en PDF p.78; unit 391 -->

Contrôleur de périphérique USB non-bind

<!-- en PDF p.78; unit 392 -->

```text
echo none > config/usb_gadget/g1/UDC
```

<!-- en PDF p.78; unit 393 -->

Afficher l'état de connexion du périphérique USB

<!-- en PDF p.78; unit 394 -->

```text
rk3399:/sys/class/udc/fe800000.dwc3 # ls
a_alt_hnp_support device          is_selfpowered srp
a_hnp_support     function        maximum_speed  state
b_hnp_enable      is_a_peripheral power          subsystem
current_speed     is_otg          soft_connect   uevent

rk3399:/sys/class/android_usb/android0 # ls
f_audio_source f_midi power state subsystem uevent
```

<!-- en PDF p.79; unit 395 -->

## 7. Méthodes et commandes de débogage communes USB {#7-usb-common-debug-methods-and-commands}

<!-- en PDF p.79; unit 396 -->

### 7.1 Méthodes de débogage courantes USB {#71-usb-common-debug-methods}

<!-- en PDF p.79; unit 397 -->

1. Outils et outils de débogage USB communs Multimètre : pour un test de tension simple, tels que : USB VBUS, OTG_ID et USB PHY alimentation. Oscilloscope à large bande : utilisé pour mesurer la qualité du signal du diagramme d'oeil USB, la détection de charge USB et les signaux de poignées de main, l'effondrement de tension USB VBUS, etc. Analyseur de protocole USB : analysez le flux du protocole de communication USB et localisez s'il s'agit d'un problème hôte ou d'un problème périphérique. Outils Windows: BusHound logiciel est utilisé pour saisir des paquets de bus USB; Usbview logiciel est utilisé pour voir l'information de descripteur détaillée des périphériques USB. Outils Linux : usbmon est un outil pour saisir les paquets de bus USB ; l'outil graphique vusb-analyseur est utilisé pour analyser les données capturées par usbmon ; la commande lsusb est utilisée pour afficher les informations de descripteur détaillées des périphériques USB. Pour plus d'informations, veuillez consulter la documentation: Documentation/usb/usbmon.txt Débogage et techniques de profilage USB

<!-- en PDF p.79; unit 398 -->

2. Entrée commune de l'interface de débogage USB Sysfs dans l'hôte: /sys/bus/usb/* (voir les périphériques USB et les pilotes pris en charge par le système) Entrée de débogage dans l'hôte: /sys/kernel/debug/usb/devices (voir toutes les informations sur le périphérique USB sur le bus USB) /sys/kernel/debug/*.dwc3 (interface de débogage du contrôleur DWC3) /sys/kernel/debug/usb/usbmon (outil de capture de paquets USBMon) /sys/kernel/debug/usb/xhci (interface de débogage du contrôleur xHCI) /sys/kernel/debug/usb/uvcvideo (interface de débogage du périphérique UVC) Débogues pour contrôleurs: se référer à l'interface de débogage USB 2.0 OTG, interface de débogage d'hôte USB 2.0, USB 3.0 OTG Débogus Trace d'interface pour usb gadget/dwc3/xHCI: /sys/kernel/debug/tracing/events/gadget (trace Gadget Driver interagissant avec le pilote de contrôleur de périphérique) /sys/kernel/debug/tracing/events/dwc3 (trace DWC3 process de transmission de contrôleur) /sys/kernel/debug/tracing/events/xhci-hcd (trace xHCI controller transmission process) Imprimer le log uvc d'hôte usb: echo 0xffff>/sys/module/uvcvideo/parameters/trace Imprimer le log driver usb devio: echo 1>/sys/module/usbcore/parameters/usbfs_snoop

<!-- en PDF p.80; unit 399 -->

### 7.2 Commandes communes USB {#72-usb-common-commands}

<!-- en PDF p.80; unit 400 -->

Ce chapitre décrit principalement les commandes spécifiques pour le pilote USB Rockchip, y compris la commande 2.0 OTG, la commande USB 3.0 OTG, la commande USB 3.0 force USB 2.0 et la commande de test de diagramme d'oeil USB. Commande USB 2.0 OTG switch Fonction : Grâce à la méthode logicielle, forcez USB 2.0 OTG en mode hôte ou en mode périphérique sans être affecté par le niveau ID d'OTG. Pour la commande OTG USB 2.0, veuillez vous référer à la description de l'interface de débogage USB 2.0 PHY dans le pilote USB 2.0 PHY. Commande USB 3.0 OTG fonction de commutation : Grâce à la méthode logicielle, forcez USB 3.0 OTG en mode hôte ou mode périphérique sans être affecté par le niveau d'identifiant OTG ou l'interface Type-C. Pour la commande OTG USB 3.0, veuillez vous référer à la description de commande OTG USB 3.0 dans l'interface de débogage OTG USB 3.0. USB 3.0 force la commande USB 2.0 uniquement Fonction: Forcez le contrôleur USB 3.0 et PHY à fonctionner en mode USB 2.0 seulement. Pour la commande USB 3.0 force USB 2.0 uniquement, veuillez vous référer aux pilotes PHY USB 3.0. Commande de test de diagramme d'oeil USB Fonction: Réglez le contrôleur USB 3.0/2.0 en mode test. Pour la commande de test de diagramme d'oeil USB, veuillez consulter le document: "Rockchip_Developer_Guide_USB_SQ_Test_CN"

<!-- en PDF p.80; unit 401 -->

### 7.3 Méthodes pour désactiver le mécanisme USB de faible puissance {#73-methods-to-disable-usb-low-power-mechanism}

<!-- en PDF p.80; unit 402 -->

Afin de contrôler la consommation dynamique d'énergie du module USB, la plateforme Rockchip SDK prend en charge nativement un mécanisme de faible puissance appelé USB auto-suspend. Lorsque l'USB n'est pas connecté ou qu'il n'y a pas de transfert de données, le contrôleur USB et PHY entrent automatiquement en mode suspendu pour réduire la consommation d'énergie. Il est important de noter que pour que le mécanisme USB à faible puissance fonctionne correctement, l'hôte USB et le périphérique doivent adhérer au comportement auto-suspend et reprendre le protocole USB. Si le produit se concentre davantage sur la stabilité et la compatibilité de la communication USB, envisager de désactiver le mécanisme de faible puissance USB.

<!-- en PDF p.80; unit 403 -->

#### 7.3.1 Désactiver la fonction de dépôt automatique de l'hôte USB et des périphériques {#731-disable-the-auto-suspend-feature-of-usb-host-and-peripherals}

<!-- en PDF p.80; unit 404 -->

Portée applicable : Tous les contrôleurs USB Host (DWC2/DWC3-xHCI/EHCI/OHCI), tous les HUB USB externes, appareils USB spécifiques. TIPS: Lorsque vous débogez les problèmes de compatibilité autosuspend, vous pouvez désactiver dynamiquement toutes les fonctionnalités d'autosuspend USB en utilisant les commandes suivantes pour résoudre rapidement le problème. pour i dans $(find /sys -name control &#124; grep usb);do echo on > $i;echo "echo on > $i";done;

<!-- en PDF p.81; unit 405 -->

Désactiver l'autosuspend pour tous les contrôleurs USB et tous les périphériques USB HUB Note: Cette méthode ne peut pas désactiver la fonction autosuspend des caméras USB Méthode 1. Ajouter usbcore.autosuspend=-1 dans CMDLINE Prenez RK3588 Linux-5.10 comme exemple :

<!-- en PDF p.81; unit 406 -->

```text
arch/arm64/boot/dts/rockchip/rk3588-android.dtsi
chosen: chosen {
        bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0
irqchip.gicv3_pseudo_nmi=0 rcupdate.rcu_expedited=1 rcu_nocbs=all
usbcore.autosuspend=-1";
};
```

<!-- en PDF p.81; unit 407 -->

Méthode 2. Modifier le usb_autosuspend_delay dans le pilote Prenez Linux-5.10 comme exemple :

<!-- en PDF p.81; unit 408 -->

```text
diff --git a/drivers/usb/core/usb.c b/drivers/usb/core/usb.c
index 3500e3c94c4b..3a90d3a92c0a 100644
--- a/drivers/usb/core/usb.c
+++ b/drivers/usb/core/usb.c
@@ -63,7 +63,7 @@ EXPORT_SYMBOL_GPL(usb_disabled);

 #ifdef CONFIG_PM
 /* Default delay value, in seconds */
-static int usb_autosuspend_delay = CONFIG_USB_AUTOSUSPEND_DELAY;
+static int usb_autosuspend_delay = -1;
 module_param_named(autosuspend, usb_autosuspend_delay, int, 0644);
 MODULE_PARM_DESC(autosuspend, "default autosuspend delay");
```

<!-- en PDF p.81; unit 409 -->

Désactiver l'autosuspend pour les périphériques USB HUB spécifiques Méthode : Ajoutez le hub USB spécifique à hub_id_table[] et définissez id->driver_info = HUB_QUIRK_DISABLE_AUTOSUSPEND Exemple : Désactiver la fonction autosuspend pour CYPRESS CY7C65632 USB HUB (VID = 0x04b4, PID = 0x6570)

<!-- en PDF p.81; unit 410 -->

```text
diff --git a/drivers/usb/core/hub.c b/drivers/usb/core/hub.c
index fc7d6cdacf16..df8e69e60aaf 100644
--- a/drivers/usb/core/hub.c
+++ b/drivers/usb/core/hub.c
@@ -41,6 +41,8 @@
 #define USB_VENDOR_GENESYS_LOGIC               0x05e3
 #define USB_VENDOR_SMSC                                0x0424
 #define USB_PRODUCT_USB5534B                   0x5534
+#define USB_VENDOR_CYPRESS                     0x04b4
+#define USB_PRODUCT_CY7C65632                  0x6570
 #define HUB_QUIRK_CHECK_PORT_AUTOSUSPEND       0x01
 #define HUB_QUIRK_DISABLE_AUTOSUSPEND          0x02

@@ -5697,6 +5699,11 @@ static const struct usb_device_id hub_id_table[] = {
       .idProduct = USB_PRODUCT_USB5534B,
       .bInterfaceClass = USB_CLASS_HUB,
       .driver_info = HUB_QUIRK_DISABLE_AUTOSUSPEND},
+    { .match_flags = USB_DEVICE_ID_MATCH_VENDOR
+                   | USB_DEVICE_ID_MATCH_PRODUCT,
+      .idVendor = USB_VENDOR_CYPRESS,
+      .idProduct = USB_PRODUCT_CY7C65632,
+      .driver_info = HUB_QUIRK_DISABLE_AUTOSUSPEND},
```

<!-- en PDF p.82; unit 412 -->

Désactiver la fonction auto-suspend pour des caméras USB spécifiques (UVC & UAC) Le mécanisme permettant d'activer auto-suspend pour les caméras USB est implémenté par le pilote drivers/media/usb/uvc/uvc_driver.c appelant l'interface usb_enable_autosuspend. Par défaut, le pilote permet de sous-pender automatiquement pour tous les appareils USB. Pour désactiver la fonction auto-suspend pour une caméra USB spécifique, vous devez ajouter USB_QUIRK_AUTO_SUSPEND. Note: Le dernier pilote de ligne principale d'Upstream utilise UVC_QUIRK_DISABLE_AUTOSUSPEND. Exemple. Désactive la fonction auto-suspend pour appareil USB (VID = 0x05a3, PID = 0x9230)

<!-- en PDF p.82; unit 413 -->

```text
diff --git a/drivers/usb/core/quirks.c b/drivers/usb/core/quirks.c
index 76ac5d6555ae..d799e93b9a0d 100644
--- a/drivers/usb/core/quirks.c
+++ b/drivers/usb/core/quirks.c
@@ -322,6 +322,9 @@ static const struct usb_device_id usb_quirk_list[] = {
        /* Alcor Micro Corp. Hub */
        { USB_DEVICE(0x058f, 0x9254), .driver_info = USB_QUIRK_RESET_RESUME },

+       /* HD Camera Manufacturer */
+       { USB_DEVICE(0x05a3, 0x9230), .driver_info = USB_QUIRK_AUTO_SUSPEND },
```

<!-- en PDF p.82; unit 414 -->

#### 7.3.2 Désactiver DWC3 Mode hôte USB2 Caractéristiques LPM {#732-disable-dwc3-host-mode-usb2-lpm-feature}

<!-- en PDF p.82; unit 415 -->

Portée applicable : Toutes les puces qui prennent en charge les contrôleurs DWC3, ne sont efficaces que lorsque DWC3 fonctionne en mode Host. Méthode : Ajouter la propriété snps,usb2-lpm-disable dans le nœud de contrôle dtsi usb dwc3. Prenons comme exemple RK3568 Linux-5.10:

<!-- en PDF p.82; unit 416 -->

```text
&usbdrd_dwc3 {
        snps,usb2-lpm-disable;
};

&usbhost_dwc3 {
        snps,usb2-lpm-disable;
};
```

<!-- en PDF p.83; unit 417 -->

#### 7.3.3 Désactiver le mode périphérique DWC3 USB2 LPM {#733-disable-dwc3-device-mode-usb2-lpm-feature}

<!-- en PDF p.83; unit 418 -->

Portée applicable : Toutes les puces qui prennent en charge les contrôleurs DWC3, ne sont efficaces que lorsque DWC3 fonctionne en mode Device. Méthode : Ajouter la propriété snps,usb2-gadget-lpm-disable dans le nœud de contrôle dtsi usb dwc3. Prenons comme exemple RK3568 Linux-5.10:

<!-- en PDF p.83; unit 419 -->

```text
&usbdrd_dwc3 {
        snps,usb2-gadget-lpm-disable;
};
```

<!-- en PDF p.83; unit 420 -->

#### 7.3.4 Désactiver la fonction DWC3 Suspendre USB2/USB3 PHY {#734-disable-dwc3-suspend-usb2usb3-phy-feature}

<!-- en PDF p.83; unit 421 -->

Portée applicable : Toutes les puces qui prennent en charge les contrôleurs DWC3, efficaces dans les modes Host et Device. Méthode : Ajouter les propriétés snps,dis_u2_susphy_quirk et snps,dis_u3_susphy_quirk dans le nœud de contrôle dtsi usb dwc3. Prenez RK3568 Linux-5.10 comme exemple :

<!-- en PDF p.83; unit 422 -->

```text
&usbdrd_dwc3 {
        snps,dis_u2_susphy_quirk;
        snps,dis_u3_susphy_quirk;
};

&usbhost_dwc3 {
        snps,dis_u2_susphy_quirk;
        snps,dis_u3_susphy_quirk;
};
```

<!-- en PDF p.83; unit 423 -->

#### 7.3.5 Désactiver la détection de charge de PHY USB 2.0 et la fonctionnalité de suspension dynamique {#735-disable-usb-20-phy-charging-detection-and-dynamic-suspend-feature}

<!-- en PDF p.83; unit 424 -->

Portée applicable : Toutes les puces utilisant le pilote drivers/phy/rockchip/phy-rockchip-inno-usb2.c Exemple 1. Désactiver la fonction de détection de charge de rk3568 usb2 phy0 otg port (qui désactivera également l'entrée dynamique dans la fonction suspension)

<!-- en PDF p.83; unit 425 -->

```text
&u2phy0_otg {
        rockchip,vbus-always-on;
};
```

<!-- en PDF p.83; unit 426 -->

Exemple 2. Désactiver l'entrée dynamique dans la suspension pour le port rk3568 usb2 phy0 otg tout en conservant le mécanisme de détection de charge.

<!-- en PDF p.84; unit 427 -->

```text
&u2phy0_otg {
        rockchip,dis-u2-susphy;
};
```

<!-- en PDF p.84; unit 428 -->

### 7.4 Méthode d'ajout de quirques périphériques USB {#74-method-for-adding-usb-peripheral-quirks}

<!-- en PDF p.84; unit 429 -->

Pour améliorer la compatibilité du pilote USB Linux avec différents périphériques, les pilotes de la classe de périphériques USB et de la classe de périphériques USB supportent l'ajout d'informations de quirks pour des périphériques spécifiques pour gérer des problèmes avec des périphériques spéciaux. Les périphériques USB communs comprennent: lecteurs flash USB, HUB USB, HID USB, caméras USB, appareils audio USB.

<!-- en PDF p.84; unit 430 -->

#### 7.4.1 Ajout de quirques USB dans le noyau Linux {#741-adding-usb-quirks-in-the-linux-kernel}

<!-- en PDF p.84; unit 431 -->

Il existe deux méthodes principales pour ajouter des quirks périphériques USB dans le noyau Linux :

<!-- en PDF p.84; unit 432 -->

1. Modifier les Quirks directement dans le fichier du pilote : Cette méthode implique l'édition directe du fichier du pilote quirks et convient aux plateformes non-GKI (Général Kernel Interface).

<!-- en PDF p.84; unit 433 -->

2. Utilisation des paramètres du module : Cette méthode implique le passage de paramètres au module et est applicable tant pour les plates-formes GKI que non-GKI. Méthode 1: Modifier directement les quirks dans le fichier du pilote

<!-- en PDF p.84; unit 434 -->

1. Identifier l'appareil : Déterminer l'ID du fournisseur (IDV) et l'ID du produit (IDP) de l'appareil USB qui nécessite une interrogation.

<!-- en PDF p.84; unit 435 -->

2. Localiser le tableau Quirks : Trouvez le tableau de quirks approprié dans le code source du pilote USB. Cela peut être dans des fichiers comme drivers/usb/core/quirks.c pour les périphériques généraux ou drivers/usb/storage/unusual_devs.h pour les périphériques USB de stockage de masse.

<!-- en PDF p.84; unit 436 -->

3. Ajouter une nouvelle entrée : Ajouter une nouvelle entrée à la table des quirks avec le VID, le PID et les drapeaux de quirk spécifiques nécessaires. Exemple.

<!-- en PDF p.84; unit 437 -->

1. Ajouter des quirks USB

<!-- en PDF p.84; unit 438 -->

```text
include/linux/usb/quirks.h
drivers/usb/core/quirks.c

/* Lists of quirky USB devices */
static const struct usb_device_id usb_quirk_list[] = {
        { USB_DEVICE(0x0204, 0x6025), .driver_info = USB_QUIRK_RESET_RESUME },
        { USB_DEVICE(0x21c4, 0x0cd1), .driver_info = USB_QUIRK_NO_LPM },
};

static const struct usb_device_id usb_interface_quirk_list[] = {
        { USB_VENDOR_AND_INTERFACE_INFO(0x046d, USB_CLASS_VIDEO, 1, 0),
          .driver_info = USB_QUIRK_RESET_RESUME },
};

static const struct usb_device_id usb_endpoint_ignore[] = {
        { USB_DEVICE_INTERFACE_NUMBER(0x06f8, 0xb000, 5), .driver_info = 0x01 },
};
```

<!-- en PDF p.85; unit 440 -->

2. Ajouter des quirks de stockage USB

<!-- en PDF p.85; unit 441 -->

```text
include/linux/usb_usual.h
drivers/usb/storage/unusual_devs.h   /* Driver for USB Mass Storage compliant devices
*/
drivers/usb/storage/unusual_uas.h    /* Driver for USB Attached SCSI devices - Unusual
Devices File */

/* Example of USB Mass Storage unusual device */
UNUSUAL_DEV(0x0951, 0x1697, 0x0100, 0x0100,
                    "Kingston",
                    "DT Ultimate G3",
                    USB_SC_DEVICE, USB_PR_DEVICE, NULL,
                    US_FL_NO_WP_DETECT)

/* Example of USB Attached SCSI unusual device */
UNUSUAL_DEV(0x0b05, 0x1932, 0x0000, 0x9999,
                    "ASUS",
                    "External HDD",
                    USB_SC_DEVICE, USB_PR_DEVICE, NULL,
                    US_FL_IGNORE_UAS)
```

<!-- en PDF p.85; unit 442 -->

3. Ajouter des quirks USB HUB

<!-- en PDF p.85; unit 443 -->

```text
drivers/usb/core/hub.c

/* Example of USB HUB unusual device */
static const struct usb_device_id hub_id_table[] = {
        { .match_flags = USB_DEVICE_ID_MATCH_VENDOR
                       | USB_DEVICE_ID_MATCH_PRODUCT
                       | USB_DEVICE_ID_MATCH_INT_CLASS,
          .idVendor = USB_VENDOR_SMSC,
          .idProduct = USB_PRODUCT_USB5534B,
          .bInterfaceClass = USB_CLASS_HUB,
          .driver_info = HUB_QUIRK_DISABLE_AUTOSUSPEND},
};
```

<!-- en PDF p.85; unit 444 -->

4. Ajouter des rugus USB HID

<!-- en PDF p.85; unit 445 -->

```text
include/linux/hid.h
drivers/hid/hid-quirks.c

/* Example of USB HID unusual device */
static const struct hid_device_id hid_quirks[] = {
        { HID_USB_DEVICE(USB_VENDOR_ID_LOGITECH, USB_DEVICE_ID_LOGITECH_C007),
HID_QUIRK_ALWAYS_POLL },
};
```

<!-- en PDF p.85; unit 446 -->

5. Ajouter des périphériques USB

<!-- en PDF p.86; unit 447 -->

```text
drivers/media/usb/uvc/uvcvideo.h
drivers/media/usb/uvc/uvc_driver.c

/* Example of USB Camera unusual device */
static const struct usb_device_id uvc_ids[] = {
        { .match_flags          = USB_DEVICE_ID_MATCH_DEVICE
                                | USB_DEVICE_ID_MATCH_INT_INFO,
          .idVendor             = 0x05c8,
          .idProduct            = 0x0403,
          .bInterfaceClass      = USB_CLASS_VIDEO,
          .bInterfaceSubClass   = 1,
          .bInterfaceProtocol   = 0,
          .driver_info          = (kernel_ulong_t)&uvc_quirk_fix_bandwidth },
};
```

<!-- en PDF p.86; unit 448 -->

6. Ajouter des quirks audio USB

<!-- en PDF p.86; unit 449 -->

```text
sound/usb/usbaudio.h
sound/usb/quirks.c

/* Example of USB Audio unusual device */
static const struct usb_audio_quirk_flags_table quirk_flags_table[] = {
        DEVICE_FLG(0x046d, 0x084c, /* Logitech ConferenceCam Connect */
                   QUIRK_FLAG_GET_SAMPLE_RATE | QUIRK_FLAG_CTL_MSG_DELAY_1M),
};
```

<!-- en PDF p.86; unit 450 -->

Méthode 2. Passage des paramètres à travers les paramètres du module Document de référence du noyau : Documentation/admin-guide/kernel-parameters.txt pour les descriptions relatives à usbcore, usbhid et usb-stockage. Mécanisme de travail:

<!-- en PDF p.86; unit 451 -->

1. Parse usb quirks: Pendant la phase de démarrage du noyau, appelez quirks_param_ops -> quirks_param_set -> Créez un quirk_list et analysez usb quirks à partir des paramètres cmdline, puis ajoutez les informations parsed quirk à quirk_list;

<!-- en PDF p.86; unit 452 -->

2. Correspondez à des quirks usb: Pendant la phase de dénombrement USB, Lorsque vous recensez des périphériques usb, le pilote drivers/usb/core/hub.c exécute hub_port_init -> usb_detect_quirks -> usb_detect_dynamic_quirks, recherche la vid/pid du périphérique usb dans le quirk_list, si une correspondance est trouvée, les drapeaux correspondants du quirk_list sont passés au pilote de la classe de périphériques USB. Exemple 1. GKI Platform Désactive la fonction USB auto-suspend sur la plate-forme GKI, désactive la fonction LPM pour VID:PID(325d:6410), désactive la fonction de réinitialisation de veille pour VID:PID(058f:6387), désactive la fonction REPORT_OPCODES pour VID:PID(174c:x55a), désactive la fonction UAS pour VID:PID(0bc2:2321), et définir les attributs de quirk MAX_SECTORS_64 et IGNORE_RESIDUE pour VID:PID(05e3:0749). Ajouter des quirks dans device/rockchip/common/modules/make_boot.mk.

<!-- en PDF p.87; unit 453 -->

```text
ifeq ($(BOARD_BUILD_GKI),true)
# When GKI enable, pass param to usb through cmdline
# ref:Documentation/admin-guide/kernel-parameters.txt
BOARD_KERNEL_CMDLINE += usbcore.autosuspend=-1
BOARD_KERNEL_CMDLINE += usbcore.quirks=325d:6410:k,058f:6387:e
BOARD_KERNEL_CMDLINE += usb-storage.quirks=174c:x55aa:f,0bc2:2321:u,05e3:0749:mr
endif
```

<!-- en PDF p.87; unit 454 -->

Exemple 2. Plateforme non GKI Désactive la fonction USB auto-suspend sur la plate-forme RK3588.

<!-- en PDF p.87; unit 455 -->

```text
arch/arm64/boot/dts/rockchip/rk3588-android.dtsi
chosen: chosen {
        bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0
irqchip.gicv3_pseudo_nmi=0 rcu  usbcore.autosuspend=-1";
};
```

<!-- en PDF p.87; unit 456 -->

#### 7.4.2 Vue des écuries USB {#742-view-usb-quirks}

<!-- en PDF p.87; unit 457 -->

Après les démarrages du système, vérifiez les informations de l'USB quirks à travers les nœuds suivants du noyau.

<!-- en PDF p.87; unit 458 -->

```text
cat /proc/cmdline
cat /sys/module/usbcore/parameters/quirks
cat /sys/module/usb_storage/parameters/quirks
cat /sys/module/usbhid/parameters/quirks
cat /sys/module/uvcvideo/parameters/quirks
cat /sys/module/snd_usb_audio/parameters/quirk_flags
```

<!-- en PDF p.88; unit 459 -->

## 8. Analyse des questions USB communes {#8-analysis-of-common-usb-questions}

<!-- en PDF p.88; unit 460 -->

### 8.1 Registre de dénombrement des appareils {#81-device-enumeration-log}

<!-- en PDF p.88; unit 461 -->

#### 8.1.1 Registre normal de démarrage USB 2.0 OTG {#811-usb-20-otg-normal-boot-log}

<!-- en PDF p.88; unit 462 -->

Le mode par défaut est un périphérique lors du démarrage sans câble USB.

<!-- en PDF p.88; unit 463 -->

```text
[    8.764441]otg id chg last id -1 currentid 67108864
[    8.764925] PortPower off
[    8.866923] Using Buffer DMA mode
[    8.867280] Periodic Transfer Interrupt Enhancement- disabled
[    8.867787] Multiprocessor InterruptEnhancement - disabled
[    8.868294] OTG VER PARAM: 0, OTG VER FLAG: 0
[    8.868700] ^^^^^^^^^^^^^^^^^Device Mode
```

<!-- en PDF p.88; unit 464 -->

#### 8.1.2 Registre de connexion normal du périphérique USB 2.0 {#812-usb-20-device-normal-connection-log}

<!-- en PDF p.88; unit 465 -->

```text
[  133.368479] ***vbusdetect*
[ 133.500590] Using Buffer DMA mode
[  133.500886] Periodic Transfer InterruptEnhancement - disabled
[  133.501391] Multiprocessor InterruptEnhancement - disabled
[  133.501875] OTG VER PARAM: 0, OTG VER FLAG: 0
[  133.502255] ^^^^^^^^^^^^^^^^^Device Mode
[  133.502630] ***************softconnect!!!*******************
[  133.618581] USB RESET
[  133.710877] android_work: sent ueventUSB_STATE=CONNECTED
[  133.714269] USB RESET
[  133.947001] configfs-gadget gadget: high-speed config #1: b
[  133.947649] android_work: sent ueventUSB_STATE=CONFIGURED
[  133.995447] mtp_open
```

<!-- en PDF p.89; unit 466 -->

#### 8.1.3 Déconnecter le journal des périphériques USB 2.0 {#813-usb-20-device-disconnect-log}

<!-- en PDF p.89; unit 467 -->

```text
[  187.085682] ********session end ,softdisconnect***********
[  187.086486] android_work: sent ueventUSB_STATE=DISCONNECTED
[  187.087217] mtp_release
```

<!-- en PDF p.89; unit 468 -->

#### 8.1.4 L'hôte USB 2.0 recense le journal des périphériques LS {#814-usb-20-host-enumerate-ls-device-log}

<!-- en PDF p.89; unit 469 -->

```text
[  325.412454] usb 2-1: new low-speed USB device number 2 using ohci-platform
[  325.619507] usb 2-1: New USB device found,idVendor=046d, idProduct=c077
[  325.620116] usb 2-1: New USB device strings:Mfr=1, Product=2, SerialNumber=0
[  325.620809] usb 2-1: Product: USB OpticalMouse
[  325.621222] usb 2-1: Manufacturer: Logitech
```

<!-- en PDF p.89; unit 470 -->

#### 8.1.5 Log des périphériques FS de l'hôte USB 2.0 {#815-usb-20-host-enumerate-fs-device-log}

<!-- en PDF p.89; unit 471 -->

```text
[  370.896519] usb 2-1: new full-speed USB device number 3 using ohci-platform
[  371.109574] usb 2-1: New USB device found,idVendor=1915, idProduct=0199
[  371.110183] usb 2-1: New USB device strings:Mfr=1, Product=2, SerialNumber=0
[  371.110832] usb 2-1: Product: Memsartcontroller
[  371.111251] usb 2-1: Manufacturer: Memsart
[  371.123172] input: Memsart Memsart controlleras /
```

<!-- en PDF p.89; unit 472 -->

#### 8.1.6 Énumérer le registre des périphériques HS d'USB 2.0 {#816-usb-20-host-enumerate-hs-device-log}

<!-- en PDF p.89; unit 473 -->

```text
[  405.400521] usb 1-1: new high-speed USB device number 5 using ehci-platform
[  405.536569] usb 1-1: New USB device found,idVendor=0951, idProduct=1687
[  405.537178] usb 1-1: New USB device strings:Mfr=1, Product=2, SerialNumber=3
[  405.537815] usb 1-1: Product: DT R400
[  405.538151] usb 1-1: Manufacturer: Kingston
[  405.538533] usb 1-1: SerialNumber:0018F3D97D02BB91517E017D
[  405.541111] usb-storage 1-1:1.0: USB MassStorage device detected
[  405.542472] scsi host1: usb-storage 1-1:1.0
[  406.584573] scsi 1:0:0:0: Direct-AccessKingston DT R400 PMAP PQ: 0 ANSI: 0 CCS
[  406.586425] sd 1:0:0:0: Attached scsi genericsg0 type 0
[  408.171256] sd 1:0:0:0: [sda] 15646720512-byte logical blocks: (8.01 GB/7.46 GiB)
[  408.172788] sd 1:0:0:0: [sda] Write Protectis off
[  408.173970] sd 1:0:0:0: [sda] No Caching modepage found
[  408.174453] sd 1:0:0:0: [sda] Assuming drivecache: write through
[  408.223001] sda: sda1
[  408.229280] sd 1:0:0:0: [sda] Attached SCSIremovable disk
```

<!-- en PDF p.90; unit 475 -->

#### 8.1.7 Déconnecter le registre des périphériques USB 2.0 Host-LS/FS/HS {#817-usb-20-host-lsfshs-device-disconnect-log}

<!-- en PDF p.90; unit 476 -->

```text
[  443.151067] usb 1-1: USB disconnect, devicenumber 3
```

<!-- en PDF p.90; unit 477 -->

#### 8.1.8 Registre de connexion normal des périphériques USB 3.0 {#818-usb-30-device-normal-connection-log}

<!-- en PDF p.90; unit 478 -->

```text
[   72.310531] android_work: sent ueventUSB_STATE=CONNECTED
[   72.689120] configfs-gadget gadget: super-speed config #1: b
[   72.690110] android_work: sent ueventUSB_STATE=CONFIGURED
[   72.767950] mtp_open
```

<!-- en PDF p.90; unit 479 -->

#### 8.1.9 Log des périphériques SS de l'hôte USB 3.0 {#819-usb-30-host-enumerate-ss-device-log}

<!-- en PDF p.90; unit 480 -->

```text
[   26.715320] usb 8-1: new SuperSpeed USB device number 2 using xhci-hcd
[   26.732190] usb 8-1: New USB device found,idVendor=0bc2, idProduct=2320
[   26.732812] usb 8-1: New USB device strings:Mfr=2, Product=3, SerialNumber=1
[   26.733515] usb 8-1: Product: Expansion
[   26.733885] usb 8-1: Manufacturer: Seagate
[   26.734263] usb 8-1: SerialNumber: NA45HT1K
[   26.738410] usb-storage 8-1:1.0: USB MassStorage device detected
[   26.740446] scsi host0: usb-storage 8-1:1.0
[   27.745028] scsi 0:0:0:0: Direct-Access     Seagate Expansion        0608 PQ: 0 ANSI:6
[   27.753066] sd 0:0:0:0: [sda] 1953525167512-byte logical blocks: (1.00 TB/932 GiB)
[   27.754245] sd 0:0:0:0: [sda] Write Protectis off
[   27.754982] sd 0:0:0:0: Attached scsi genericsg0 type 0
[   27.755281] sd 0:0:0:0: [sda] Write cache:enabled, read cache: enabled, doesn't support
DPO or FUA
[   27.783395] sda: sda1
[   27.791561] sd 0:0:0:0: [sda] Attached SCSIdisk
```

<!-- en PDF p.91; unit 481 -->

### 8.2 Analyse des questions communes {#82-analysis-of-common-questions}

<!-- en PDF p.91; unit 482 -->

#### 8.2.1 Problème de circuit matériel USB {#821-usb-hardware-circuit-problem}

<!-- en PDF p.91; unit 483 -->

1. Utilisez multimètre pour mesurer la tension de l'alimentation en PHY, VCC5V0_OTG, USB_DET, USB_ID.

<!-- en PDF p.91; unit 484 -->

2. Mesure de tension ondulatoire de l'alimentation en PHY avec oscilloscope.

<!-- en PDF p.91; unit 485 -->

3. Testez le diagramme des yeux USB avec l'oscilloscope.

<!-- en PDF p.91; unit 486 -->

#### 8.2.2 Problème de périphérique USB {#822-usb-device-problem}

<!-- en PDF p.91; unit 487 -->

Le phénomène que le périphérique USB est normalement connecté au PC comprend principalement:

<!-- en PDF p.91; unit 488 -->

1. Le journal de connexion standard du port série, voir le registre de connexion Normol de périphérique USB 2.0;

<!-- en PDF p.91; unit 489 -->

2. La lettre de lecteur apparaît sur le PC, mais il ne peut pas être accédé par défaut; (Windows 7 et MAC OS peut seulement apparaître dans le gestionnaire de périphérique);

<!-- en PDF p.91; unit 490 -->

3. Le logo «USB connecté» apparaît dans la barre d'état de l'interface utilisateur de l'appareil;

<!-- en PDF p.91; unit 491 -->

4. Ouvrez la fenêtre d'invite de USB connectée. La valeur par défaut est le mode chargeur uniquement. Après avoir sélectionné « MTP » ou « PTP », le PC peut accéder à la lettre de lecteur. Question 1 : Lorsque l'USB est branché, le PC ne répond pas, et aucun journal de dénombrement USB. Tout d'abord, assurez-vous que vous avez sélectionné "MTP", "PTP" ou "ADB" sur le côté de l'appareil. Deuxièmement, vérifiez si le contrôleur USB a fonctionné en mode périphérique via l'interface de débogage du noyau. Troisièmement, vérifiez le circuit matériel USB et les signaux D+/D- USB. Question 2 : Le PC ne reconnaît pas le périphérique USB et dépose la connexion suivante sur le côté de l'appareil :

<!-- en PDF p.91; unit 492 -->

```text
[36.682587] DWC_OTG: ********softconnect!!!*****************************************
[36.688603] DWC_OTG: USB SUSPEND
[36.807373] DWC_OTG: USB RESET
```

<!-- en PDF p.91; unit 493 -->

C'est peut-être un problème de qualité du signal USB. Veuillez tester le diagramme des yeux USB et vérifier le circuit matériel USB. Question 3 : Après la connexion au PC, le registre de dénombrement USB du noyau est normal, mais PC ne peut pas accéder au pilote USB périphérique est OK, peut-être que c'est problème de serveur USB Andorid. Besoin de dump android log pour analyser ce problème. Question 4 : Lorsque le câble USB est débranché, la barre d'état de l'interface utilisateur affiche toujours « USB Connected », et vide le journal suivant :

<!-- en PDF p.91; unit 494 -->

```text
[25.330017] DWC_OTG: USB SUSPEND
```

<!-- en PDF p.91; unit 495 -->

Sans le journal suivant:

<!-- en PDF p.91; unit 496 -->

```text
[25.514407] DWC_OTG: session end intr, softdisconnect
```

<!-- en PDF p.92; unit 497 -->

Ce problème est toujours causé par l'anomalie de tension USB_DET. Utilisez le multimètre pour mesurer la tension de USB_DET. Normalement, la tension est basse (0V) lorsque le câble USB est débranché. Si la tension est toujours élevée (~3V) après le débranchement du câble USB, cela causera un problème de déconnexion.

<!-- en PDF p.92; unit 498 -->

#### 8.2.3 Problème d'hôte USB {#823-usb-host-problem}

<!-- en PDF p.92; unit 499 -->

Question 1 : Pas de registre de dénombrement USB lorsque le périphérique USB se branche dans le port USB Host. Premièrement, utiliser un multimètre pour mesurer la tension de VBUS, normalement, la tension de VBUS doit être 5V. Deuxièmement, vérifiez si le pilote USB Kernel a le pilote USB Host et le pilote de classe USB. Se référer à la clé USB CONFIG Issue 2 : Le disque USB ne peut pas être monté Premièrement, vérifiez si le noyau a identifié les informations de partition du disque U. Deuxièmement, vérifiez si le patch de montage dans le script fstab est correct. Question 3 : adresse URL transfer_buffer non alignée

<!-- en PDF p.92; unit 500 -->

```text
DWC_OTG:dwc_otg_hcd_urb_enqueue urb->transfer_buffer address not align to 4-byte0xd6eab00a
DWC_OTG:dwc_otg_hcd_urb_enqueue urb->transfer_buffer address not align to 4-byte0xccf6140a
```

<!-- en PDF p.92; unit 501 -->

Le pilote dwc2 otg exige que l'adresse tampon de transfert de l'urb soit alignée sur 4 octets. Généralement, l'adresse tampon de l'urb est attribuée dans les pilotes de classe USB, donc essayez de résoudre ce problème dans le pilote de classe USB correspondant.

<!-- en PDF p.92; unit 502 -->

#### 8.2.4 Problème de caméra USB {#824-usb-camera-problem}

<!-- en PDF p.92; unit 503 -->

1. La caméra USB ne peut pas être activée.Tout d'abord, vérifiez s'il y a un nœud de périphérique de caméra vidéo0 ou Video1 dans le répertoire /dev. Si non, vérifiez si le noyau est configuré correctement. S'il y a des nœuds, assurez-vous que la caméra USB est insérée avant les bottes du système, parce que Rockchip SDK ne prend pas en charge la prise à chaud de la caméra USB par défaut. Si vous voulez prendre en charge le plug-in USB Camera, veuillez contacter l'ingénieur responsable de Camera pour vous soutenir. Le pilote USB n'a pas besoin d'être modifié.

<!-- en PDF p.92; unit 504 -->

2. Image jitter, aucune image et sortie anormale de l'application de la caméra Il peut être causé par la perte de cadre du pilote USB. Vous devez utiliser l'analyseur USB pour analyser les données de communication USB réelles.

<!-- en PDF p.92; unit 505 -->

#### 8.2.5 Détection de charge USB {#825-usb-charge-detection}

<!-- en PDF p.92; unit 506 -->

USB 2.0 PHY prend en charge la détection de charge de la norme BC1.2. Il peut détecter quatre types de charge : SDP/CDP/norme DCP (connection D+/D-short) et DCP non standard (connection D+/D-pas court). Voir drivers/phy/rockchip/phy-rockchip-inno-usb2.c SDP : Port standard en aval

<!-- en PDF p.93; unit 507 -->

Selon la spécification USB 2.0, lorsqu'un périphérique USB est en état de non-connection ou de suspension, un port standard en aval peut fournir un courant moyen ne dépassant pas 2.5mA au périphérique; lorsque le périphérique est connecté et ne dort pas, le courant peut atteindre un maximum de 100mA (USB 3.0 150mA); et lorsque le périphérique est configuré et ne dort pas, le courant maximum peut être 500 mA (USB 3.0 900 mA). CDP: Charger Port Downstream Il est compatible avec la spécification USB 2.0 et optimisé interface USB de liaison descendante pour la charge USB. Il fournit le courant d'alimentation maximum de 1,5A pour répondre aux besoins de charge rapide de courant élevé. DCP: Port de recharge dédié (USB Charger) BC1.2 spec exige que D + et D - dans USB Charger soit connecté court pour correspondre à l'action de reconnaissance des périphériques USB, mais il n'a pas la capacité de communiquer avec les périphériques USB. Le processus de détection du type de charge USB est illustré dans la figure suivante:

<!-- en PDF p.93; unit 508 -->

![Figure technique de source anglaise, PDF p.93](/assets/localized/figures/en/83a8b999338ef973b019.webp)

<!-- en PDF p.93; unit 509 -->

Figure 8-1 Processus de détection de charge USB Dans le processus de détection SDP typique, les signaux D+/D- sont représentés comme suit:

<!-- en PDF p.94; unit 510 -->

![Figure technique de source anglaise, PDF p.94](/assets/localized/figures/en/5e0941a3fb8008191597.webp)

<!-- en PDF p.94; unit 511 -->

Figure 8-2 Signaux de détection SDP Dans le processus de détection DCP typique, les signaux D+/D- sont représentés comme suit:

<!-- en PDF p.95; unit 512 -->

![Figure technique source anglaise, PDF p.95](/assets/localized/figures/en/60deeb567af56d83f79d.webp)

<!-- en PDF p.95; unit 513 -->

Figure 8-3 Signaux de détection DCP Si on est connecté à un chargeur USB, mais on constate que la charge est lente, le DCP peut être mal détecté sous forme de SDP, ce qui entraîne une charge de courant réglée à 500 mA. Ce problème peut se produire lorsque la connexion au câble USB est instable ou lorsque le pilote de détection de charge est incorrect. Essayez de le réparer étape par étape:

<!-- en PDF p.95; unit 514 -->

1. Capturez le log uart lors de la connexion au chargeur USB et jugez le type de charge par l'invite du log. Le journal de type de charge normal devrait être DCP.

<!-- en PDF p.95; unit 515 -->

2. Si le journal indique que le type de charge est SDP, une détection d'erreur s'est produite. Tout d'abord, essayez de changer un câble USB, et testez à nouveau, si ce problème sort encore, s'il vous plaît utiliser l'oscilloscope pour capturer les signaux D+/D- lorsque le câble USB se branche, et envoyez-nous les signaux du noyau d'erreur et D+/D-.

<!-- en PDF p.95; unit 516 -->

3. Si la connexion est un chargeur USB et que les journaux indiquent qu'il s'agit d'un DCP, cela indique que le logiciel détecte normalement, mais si la charge est encore lente, il peut être un problème de charge IC ou batterie.

<!-- en PDF p.95; unit 517 -->

#### 8.2.6 Problème de taux de transfert USB {#826-usb-transfer-rate-problem}

<!-- en PDF p.95; unit 518 -->

Les principaux facteurs qui influent sur la vitesse de transmission: la qualité du signal USB contrôleur USB fréquence bus

<!-- en PDF p.96; unit 519 -->

Fréquence de fonctionnement CPU/DRD Lecture et écriture des performances des supports de stockage Format du système de fichiers du périphérique de stockage Driver de classe USB Référence: "Rockchip_Developer_Guide_Linux_USB_Performance_Analysis_CN"

<!-- en PDF p.96; unit 520 -->

#### 8.2.7 Taux de dénombrement USB {#827-usb-enumeration-rate}

<!-- en PDF p.96; unit 521 -->

Faites attention au journal imprimé du dénombrement USB. « haute vitesse » signifie reconnu comme USB 2.0, et « super-vitesse » signifie reconnu comme USB 3.0.

<!-- en PDF p.96; unit 522 -->

#### 8.2.8 Problème reconnu USB3.0 {#828-usb30-recognized-problem}

<!-- en PDF p.96; unit 523 -->

Après le branchement du périphérique USB3.0, rien ne se passe, comment résoudre les problèmes ? Selon la définition du processus de dénombrement USB3.0, il est généralement bloqué au processus de formation de lien de PHY USB 3.0, c'est-à-dire le problème du signal PHY USB. Vous pouvez utiliser l'analyseur USB3.0 pour capturer le processus d'entraînement Link et le combiner avec la machine d'état LTSSM décrite dans la spécification USB 3.0 pour l'analyse.

<!-- en PDF p.96; unit 524 -->

#### 8.2.9 Problème de copie de disque USB 3.0 {#829-usb-30-disk-copy-problem}

<!-- en PDF p.96; unit 525 -->

Vérifier si le courant d'alimentation VBUS satisfait aux exigences Sur le côté PC, effectuer la même opération pour comparaison Utilisez l'analyseur USB 3.0 pour capturer le protocole de communication Réduire la taille du bloc de données transmis une fois, mettre à jour le pilote xHCI et ouvrir le journal de débogage xHCI

<!-- en PDF p.96; unit 526 -->

#### 8.2.10 Problème de transmission de la caméra USB3.0 {#8210-usb30-camera-transmission-problem}

<!-- en PDF p.96; unit 527 -->

Il est généralement lié à l'efficacité de l'accès USB au bus DDR. Optimisation signifie : fréquence fixe ddr 800MHz ; Améliorer la QOS USB ; Optimiser l'efficacité de traitement d'interruption du pilote uvc, mettre opération mémcpy dans la moitié inférieure ; tampon urb utilise l'allocation kmalloc au lieu de la méthode par défaut dma_alloc_coherent ; Si la plate-forme RK est pour UVC Gadget, vous pouvez allouer dynamiquement TxFIFO pour augmenter la taille de TxFIFO ;

<!-- en PDF p.97; unit 528 -->

### 8.3 À propos du pilote USB PC {#83-about-pc-usb-driver}

<!-- en PDF p.97; unit 529 -->

Les développeurs utilisent souvent le mode de téléchargement USB (rockusb) et le mode de débogage USB (ADB) sur les plateformes Rockchip pendant la phase de développement.

<!-- en PDF p.97; unit 530 -->

1. PC Windows USB Driver Besoin d'installer Rockchip fournisseur spécial pilote USB dans Windows. Rockchip fournit un outil - -DriverAssistant - pour vous d'installer Rockchip fournisseur spécial pilote USB.

<!-- en PDF p.97; unit 531 -->

2. PC Ubuntu USB Driver Pas besoin d'installer fournisseur spécial USB driver.

<!-- en PDF p.98; unit 532 -->

## 9. Essai de qualité du signal USB {#9-usb-signal-quality-test}

<!-- en PDF p.98; unit 533 -->

Voir les documents « Rockchip_Developer_Guide_USB_SQ_Test_CN » et « Rockchip_Introduction_USB_SQ_Tool_CN ». Outil USB SQ Rockchip: https://redmine.rockchip.com.cn/documents/113

## Chine V2,4.0 ajouts techniques et différences de sources {#chinese-v240-technical-additions-and-source-differences}

La table de contrôleur diffère : RK3288 EHCI/OHCI est 1 en chinois et 0 en anglais. La bande passante globale chinoise xHCI est 8Gbps versus 8.48Gbps en anglais; la valeur de fin de mesure de l'appareil chinois nécessite le manuel de puce, alors que la liste anglaise 7 IN / 6 OUT / 13 ressources. Il s'agit de différences de source non résolues, et non de limites matérielles vérifiées. Le paragraphe 1.6 chinois limite la PHY du type C décrite à RK3399/RK3399Pro. Anglais §1.3 décrit en outre l'allocation dynamique de la FIFO basée sur les paquets. Ne pas extrapoler aucun exemple à toutes les cartes ArmSoM.

### VID/PID et outils de programmation {#vidpid-and-programming-tools}

Chinois §6.3 limite explicitement l'utilisation de Rockchip VID 0x2207 au développement/débogage de produits. Un produit qui demande une certification USB-IF doit obtenir son propre identifiant de fournisseur unique autorisé par l'entremise de l'adhésion USB-IF. Maskrom/Loader Rockusb PID et Google Accessory VID/PID ne doivent pas être modifiés. Pour les PID personnalisés, la source recommande zéro haut 8 bits et d'éviter les PID habituels ci-dessous afin que les outils de programmation Rockchip ne mal identifier les périphériques; cela n'affecte normalement pas le chargement du pilote PC ou la fonctionnalité d'application USB. Le tableau plus ancien anglais donne ACCESSOIRE PID 0x18d1, tandis que le tableau chinois donne 0x2d00; les deux valeurs de source restent visibles. Le tableau chinois détaillé et le tableau de l'outil de programmation suivent.

Les outils de programmation Rockchip identifient la fonction de l'appareil par VID/PID et peuvent effectuer des actions telles que le changement de mode. Sous Windows, config.ini permet d'ajouter VID/PID personnalisé; suivez ses instructions de configuration.

### Interfaces de débogage supplémentaires de chinois §7.1 {#additional-debugging-interfaces-from-chinese-71}

Remplacer [nom du contrôleur USB] par le nom réel du contrôleur de périphériques. Déconnectez et reconnectez Gadget avec soft_connect; current_speed affiche la vitesse négociée, et l'état affiche des états tels que non attachés/configurés:

```sh
echo disconnect > /sys/class/udc/[usb controller name]/soft_connect
echo connect > /sys/class/udc/[usb controller name]/soft_connect
cat /sys/class/udc/[usb controller name]/current_speed
cat /sys/class/udc/[usb controller name]/state
```

Chaque nœud USB* sous /sys/bus/usb/drivers/usb représente un contrôleur Host. Son interface lie/non libende le réinitialise et réénumère les périphériques attachés. Les contrôleurs Gadget exposent de la même façon /sys/bus/platform/drivers/[nom du contrôleur USB]/bind et unbind; la séquence chinoise de récupération RV1126 UVC est conservée dans le supplément code source ci-dessous. Le chapitre lie également USB SQ Tool à https://redmine.rockchip.com.cn/documents/109; le chapitre final en anglais plutôt que des liens /documents/113. Ces liens de source distincts sont conservés.

### Analyse supplémentaire des défauts de la Chine §8.2 {#additional-fault-analysis-from-chinese-82}

Lorsque plusieurs contrôleurs partagent un port physique, ou qu'un contrôleur dessert plusieurs ports, les commutateurs électroniques peuvent acheminer les signaux et la puissance. Les commandes de puissance du contrôleur doivent rester indépendantes et la connexion commutée doit être valide. Scénario 1: un port physique utilise USB 2.0 Host pour Host et USB 2.0 OTG pour Device. Dans Host, diriger les signaux vers le contrôleur Host et utiliser son alimentation VBUS sans perturber la détection VBUS de périphérique; dans Device, route vers OTG et prendre VBUS du PC. Scénario 2 : Un contrôleur OTG sert des ports Host et Device séparés. Dans la route de l'hôte DP/DM vers le port hôte avec 5V/500mA; dans la route de l'appareil DP/DM vers le port de l'appareil et détecter uniquement le 5V fourni par PC.

Non Log de périphérique: confirmer Mode de périphérique, circuits et signaux, puis vérifier USB_DET monte bas à haut en cas d'insertion. Recensement normal du noyau mais pas d'accès à l'application : sélectionnez MTP/PTP, capturez logcat, et demandez au responsable de la vold/mtpserver Android de déboguer. Résoudre les erreurs de copie après une connexion réussie : tester le diagramme oculaire et capturer le trafic USB ; vérifier les chronométrages Flash/SD (la source décrit les journaux de reconnection environ toutes les 10 avec Windows XP) ; vérifier les erreurs de partition si la défaillance se produit toujours à la même position de copie. La source propose `chkdsk E: /f` pour une partition montée sous la forme de E:. Cela modifie le système de fichiers ; il est conservé comme matériel source et n'a pas été exécuté. Le VBUS élevé persistant après le débranchement affecte également la suspension/réveil et nécessite une enquête matérielle.

Un Host fonctionnel fournit 5V et au moins 500mA, puis enregistre le dénombrement standard. Pas de journal: vérifier le câblage commuté, le mode hôte et l'alimentation. Énumération sans logs de classe-pilote : activez le pilote de classe du noyau requis. Logs complets du noyau et nœuds de périphérique, mais aucun accès Android: l'intégration Android peut être incomplète. Pour le stockage, vold doit monter /dev/block/sda à /udisk pour l'utilisation de la bibliothèque multimédia/gestionnaire de fichiers; HID nécessite également une prise en charge Android. Inspecter /system/etc/vold.fstab. Le chemin de montage source peut en fait avoir besoin du contrôleur usb20_OTG ou d'un suffixe usb1 ; sa commande originale dev_mount est conservée ci-dessous. Consultez le responsable Android. transfer_buffer doit être aligné à quatre octets; cela s'applique également à l'argument de données de usb_control_msg. Détection de défaillance OTG-as-Host : vérifiez la configuration du noyau OTG, le niveau d'identification bas et 5V VBUS, puis collectez les journaux de défaillance.

Pour une caméra qui échoue toujours après la configuration et les contrôles d'insertion du démarrage, fournir des journaux au responsable USB/Camera. Caméra hotplug nécessite Android Modification de caméra, pas USB-driver. Pour la détection erronée du chargeur, le chinois demande en outre de vérifier le court-métrage D+/D- avec un multimètre après avoir changé le câble. Pour les pilotes PC rockusb, Chinese exige explicitement DriverAssistant v4.4 pour RK3399; les puces non programmées ou à mode de mise à jour utilisent rockusb, tandis qu'un périphérique de fonctionnement avec débogage USB activé utilise ADB.

## 10. Ressources de développement USB {#10-usb-development-resources}

Chinese §10 localise les documents USB, les designs de référence et les solutions à problèmes communs dans Redmine → Projet FAE → Documents : https://redmine.rockchip.com.cn/documents/113. L'accès peut nécessiter un compte. Cette section est absente de l'édition anglaise.


## Transcription modifiable du pinout de type C {#editable-transcription-of-type-c-pinout}

| Épingle | Signal | Épingle | Signal |
| --- | --- | --- | --- |
| A1 | GND | B1 | GND |
| A2 | TX1+ | B2 | TX2+ |
| A3 | TX1− | B3 | TX2− |
| A4 | VBUS | B4 | VBUS |
| A5 | CC1 | B5 | CC2 |
| A6 | D+ | B6 | D+ |
| A7 | D− | B7 | D− |
| A8 | SBU1 | B8 | SBU2 |
| A9 | VBUS | B9 | VBUS |
| A10 | RX2− | B10 | RX1− |
| A11 | RX2+ | B11 | RX1+ |
| A12 | GND | B12 | GND |

## Différences de code d'origine de remplacement {#alternate-source-code-differences}

Les blocs chinois suivants diffèrent de façon textuelle des blocs anglais, y compris les scindes de pages ou les différences de commentaires. Ce sont des exemples originaux alternatifs, pas un seul script à exécuter. Les paramètres sont conservés pour comparaison.

<!-- cn PDF p.25; unit 149 -->

**CN · PDF p.25 · #149**

```text
Device Drivers  --->
    -*- Support for Host-side USB
```

<!-- cn PDF p.26; unit 150 -->

**CN · PDF p.26 · #150**

```text
[*] USB support  --->
    ...
    <*> xHCI HCD (USB 3.0) support
    -*- Generic xHCI driver for a platform device
    ...
    <*> EHCI HCD (USB 2.0) support
    [ ]     Root Hub Transaction Translators
    [*]     Improved Transaction Translator scheduling
    <*> Generic EHCI driver for a platform device
    ...
    <*> OHCI HCD (USB 1.1) support
    < >     OHCI support for PCI-bus USB controllers
    <*>     Generic OHCI driver for a platform device
```

<!-- cn PDF p.26; unit 156 -->

**CN · PDF p.26 · #156**

```text
DeviceDrivers  --->
    [*]USB support  --->
        [*] USB Gadget Support  --->
            ...
```

<!-- cn PDF p.27; unit 157 -->

**CN · PDF p.27 · #157**

```text
USBGadget Drivers (USB functions configurable through configfs)  --->
    [ ]       Generic serial bulk in/out
    [*]       Abstract Control Model (CDC ACM)
    [ ]       Object Exchange Model (CDC OBEX)
    [ ]       Network Control Model (CDC NCM)
    [ ]       Ethernet Control Model (CDC ECM)
    [ ]       Ethernet Control Model (CDC ECM) subset
    [*]       RNDIS
    [ ]       Ethernet Emulation Model (EEM)
    [*]       Mass storage
    [ ]       Loopback and sourcesink function (for testing)
    [*]       Function filesystem (FunctionFS)
    [*]       MTP gadget
    [*]         PTP gadget
    [*]       Accessory gadget
    [*]         Audio Source gadget
    [*]       Uevent notification of Gadget state
    [ ]       Audio Class 1.0
    [ ]       Audio Class 2.0
    [*]       MIDI function
    [ ]       HID function
    [ ]       USB Webcam function
    [ ]       Printer function
```

<!-- cn PDF p.27; unit 162 -->

**CN · PDF p.27 · #162**

```text
Device Drivers --->
    SCSI device support --->
        <*> SCSI device support
        [ ] SCSI: use blk-mq I/O path by default
        [*] legacy /proc/scsi/ support
            *** SCSI support type (disk, tape, CD-ROM) ***
        <*> SCSI disk support
        < > SCSI tape support
        < > SCSI OnStream SC-x0 tape support
        < > SCSI CDROM support
        <*> SCSI generic support
        <*> SCSI media changer support
        [*] Verbose SCSI error reporting (kernel size +=75K)
        [*] SCSI logging facility
```

<!-- cn PDF p.28; unit 163 -->

**CN · PDF p.28 · #163**

```text
[*] Asynchronous SCSI scanning
    SCSI Transports  --->
[*] SCSI low-level drivers  --->
[ ] PCMCIA SCSI adapter support  ----
[ ] SCSI Device Handlers  ----
```

<!-- cn PDF p.28; unit 170 -->

**CN · PDF p.28 · #170**

```text
Device Driver --->
    [*] Network device support  --->
        <*>   PPP (point-to-point protocol) support
            <*>     PPP BSD-Compress compression
            <*>     PPP Deflate compression
            [*]     PPP filtering
            <*>     PPP MPPE compression (encryption)
            [*]     PPP multilink support
            <*>     PPP over Ethernet
            <*>     PPP over L2TP
            <*>     PPP on L2TP Access Concentrator
            <*>     PPP on PPTP Network Server
            <*>     PPP support for async serial ports
            <*>     PPP support for sync tty ports
```

<!-- cn PDF p.30; unit 183 -->

**CN · PDF p.30 · #183**

```text
Device Driver --->
    [*] Network device support  --->
        <*> USB Network Adapters  --->
            <*> USB CATC NetMate-based Ethernet device support
            <*> USB KLSI KL5USB101-based ethernet device support
            <*> USB Pegasus/Pegasus-II based ethernet device support
            <*> USB RTL8150 based ethernet device support
            <*> Realtek RTL8152/RTL8153 Based USB Ethernet Adapters
            < > Microchip LAN78XX Based USB Ethernet Adapters
            <*> Multi-purpose USB Networking Framework
            <*>     ASIX AX88xxx Based USB 2.0 Ethernet Adapters
            <*>     ASIX AX88179/178A USB 3.0/2.0 to Gigabit Ethernet
            -*- CDC Ethernet support (smart devices such as cable modems)
            <*> CDC EEM support
            -*- CDC NCM support
            < > Huawei NCM embedded AT channel support
            <*> CDC MBIM support
            <*> Davicom DM96xx based USB 10/100 ethernet devices
            < > CoreChip-sz SR9700 based USB 1.1 10/100 ethernet devices
            < > CoreChip-sz SR9800 based USB 2.0 10/100 ethernet devices
            <*> SMSC LAN75XX based USB 2.0 gigabit ethernet devices
            <*> SMSC LAN95XX based USB 2.0 10/100 ethernet devices
            <*> GeneSys GL620USB-A based cables
            <*> NetChip 1080 based cables (Laplink, ...)
            <*> Prolific PL-2301/2302/25A1/27A1 based cables
            <*> MosChip MCS7830 based Ethernet adapters
            <*> Host for RNDIS and ActiveSync devices
            <*> Simple USB Network Links (CDC Ethernet subset)
            [*]     ALi M5632 based 'USB 2.0 Data Link' cables
            [*]     AnchorChips 2720 based cables (Xircom PGUNET, ...)
            [*]     eTEK based host-to-host cables (Advance, Belkin, ...)
            [*]     Embedded ARM Linux links (iPaq, ...)
            [*]     Epson 2888 based firmware (DEVELOPMENT)
            [*]     KT Technology KC2190 based cables (InstaNet)
            <*> Sharp Zaurus (stock ROMs) and compatible
            <*> Conexant CX82310 USB ethernet port
            <*> Samsung Kalmia based LTE USB modem
            <*> QMI WWAN driver for Qualcomm MSM based 3G and LTE modems
            <*> Option USB High Speed Mobile Devices
            <*> Intellon PLC based usb adapter
            <*> Apple iPhone USB Ethernet driver
            <*> USB-to-WWAN Driver for Sierra Wireless modems
            < > LG VL600 modem dongle
            < > QingHeng CH9200 USB ethernet support
```

<!-- cn PDF p.31; unit 190 -->

**CN · PDF p.31 · #190**

```text
Device Drivers --->
    [*] USB support --->
        -*- Support for Host-side USB
        ...
        [*]     Disable external hubs
```

<!-- cn PDF p.32; unit 199 -->

**CN · PDF p.32 · #199**

```text
grf: syscon@ff770000 {
    compatible = "rockchip,rk3399-grf", "syscon", "simple-mfd";
    reg = <0x0 0xff770000 0x0 0x10000>;
    #address-cells = <1>;
    #size-cells = <1>;

    u2phy0: usb2-phy@e450 {
        compatible = "rockchip,rk3399-usb2phy";
```

<!-- cn PDF p.33; unit 200 -->

**CN · PDF p.33 · #200**

```text
        reg = <0xe450 0x10>;
        clocks = <&cru SCLK_USB2PHY0_REF>;
        clock-names = "phyclk";
        #clock-cells = <0>;
        clock-output-names = "clk_usbphy0_480m";
        status = "disabled";

        u2phy0_host: host-port {
            #phy-cells = <0>;
            interrupts = <GIC_SPI 27 IRQ_TYPE_LEVEL_HIGH 0>;
            interrupt-names = "linestate";
            status = "disabled";
        };

        u2phy0_otg: otg-port {
            #phy-cells = <0>;
            interrupts = <GIC_SPI 103 IRQ_TYPE_LEVEL_HIGH 0>,
                         <GIC_SPI 104 IRQ_TYPE_LEVEL_HIGH 0>,
                         <GIC_SPI 106 IRQ_TYPE_LEVEL_HIGH 0>;
            interrupt-names = "otg-bvalid", "otg-id",
                              "linestate";
            status = "disabled";
        };
    };
};
```

<!-- cn PDF p.33; unit 202 -->

**CN · PDF p.33 · #202**

```text
vcc5v0_host: vcc5v0-host-regulator {
    compatible = "regulator-fixed";
    enable-active-high;
    gpio = <&gpio4 25 GPIO_ACTIVE_HIGH>;
    pinctrl-names = "default";
    pinctrl-0 = <&host_vbus_drv>;
    regulator-name = "vcc5v0_host";
    regulator-always-on;
};

usb2 {
    host_vbus_drv: host-vbus-drv {
        rockchip,pins =
                <4 25 RK_FUNC_GPIO &pcfg_pull_none>;
    };
};
```

<!-- cn PDF p.34; unit 209 -->

**CN · PDF p.34 · #209**

```text
tcphy0: phy@ff7c0000 {
    compatible = "rockchip,rk3399-typec-phy";
    reg = <0x0 0xff7c0000 0x0 0x40000>;
    rockchip,grf = <&grf>;
    #phy-cells = <1>;
```

<!-- cn PDF p.35; unit 210 -->

**CN · PDF p.35 · #210**

```text
    clocks = <&cru SCLK_UPHY0_TCPDCORE>,
             <&cru SCLK_UPHY0_TCPDPHY_REF>;
    clock-names = "tcpdcore", "tcpdphy-ref";
    assigned-clocks = <&cru SCLK_UPHY0_TCPDCORE>;
    assigned-clock-rates = <50000000>;
    power-domains = <&power RK3399_PD_TCPD0>;
    resets = <&cru SRST_UPHY0>,
             <&cru SRST_UPHY0_PIPE_L00>,
             <&cru SRST_P_UPHY0_TCPHY>;
    reset-names = "uphy", "uphy-pipe", "uphy-tcphy";
    rockchip,typec-conn-dir = <0xe580 0 16>;
    rockchip,usb3tousb2-en = <0xe580 3 19>;
    rockchip,usb3-host-disable = <0x2434 0 16>;
    rockchip,usb3-host-port = <0x2434 12 28>;
    rockchip,external-psm = <0xe588 14 30>;
    rockchip,pipe-status = <0xe5c0 0 0>;
    rockchip,uphy-dp-sel = <0x6268 19 19>;
    status = "disabled";

    tcphy0_dp: dp-port {
        #phy-cells = <0>;
    };

    tcphy0_usb3: usb3-port {
        #phy-cells = <0>;
    };
};
```

<!-- cn PDF p.37; unit 226 -->

**CN · PDF p.37 · #226**

```text
usb20_otg: usb@ff580000 {
    compatible = "rockchip,rk3328-usb", "rockchip,rk3066-usb",
                 "snps,dwc2";
    reg = <0x0 0xff580000 0x0 0x40000>;
    interrupts = <GIC_SPI 23 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&cru HCLK_OTG>, <&cru HCLK_OTG_PMU>;
    clock-names = "otg", "otg_pmu";
    dr_mode = "otg";
    g-np-tx-fifo-size = <16>;
    g-rx-fifo-size = <275>;
    g-tx-fifo-size = <256 128 128 64 64 32>;
    g-use-dma;
    phys = <&u2phy_otg>;
    phy-names = "usb2-phy";
    status = "disabled";
};
```

<!-- cn PDF p.38; unit 233 -->

**CN · PDF p.38 · #233**

```text
usbdrd3_0: usb0 {
        compatible = "rockchip,rk3399-dwc3";
        clocks = <&cru SCLK_USB3OTG0_REF>, <&cru SCLK_USB3OTG0_SUSPEND>,
```

<!-- cn PDF p.39; unit 234 -->

**CN · PDF p.39 · #234**

```text
         <&cru ACLK_USB3OTG0>, <&cru ACLK_USB3_GRF>;
    clock-names = "ref_clk", "suspend_clk",
              "bus_clk", "grf_clk";
    power-domains = <&power RK3399_PD_USB3>;
    resets = <&cru SRST_A_USB3_OTG0>;
    reset-names = "usb3-otg";
    #address-cells = <2>;
    #size-cells = <2>;
    ranges;
    status = "disabled";

    usbdrd_dwc3_0: dwc3@fe800000 {
        compatible = "snps,dwc3";
        reg = <0x0 0xfe800000 0x0 0x100000>;
        interrupts = <GIC_SPI 105 IRQ_TYPE_LEVEL_HIGH 0>;
        dr_mode = "otg";
        phys = <&u2phy0_otg>, <&tcphy0_usb3>;
        phy-names = "usb2-phy", "usb3-phy";
        phy_type = "utmi_wide";
        snps,dis_enblslpm_quirk;
        snps,dis-u2-freeclk-exists-quirk;
        snps,dis_u2_susphy_quirk;
        snps,dis-del-phy-power-chg-quirk;
        snps,tx-ipgap-linecheck-dis-quirk;
        snps,xhci-slow-suspend-quirk;
        snps,xhci-trb-ent-quirk;
        snps,usb3-warm-reset-on-resume-quirk;
        status = "disabled";
    };
};
```

<!-- cn PDF p.39; unit 239 -->

**CN · PDF p.39 · #239**

```text
extcon_usb: extcon-usb {
        compatible = "linux,extcon-usb-gpio";
        /* 硬件设计对电平做了反向处理，这⾥必须配置为 GPIO_ACTIVE_LOW */
        vbus-gpio = <&gpio1 RK_PC5 GPIO_ACTIVE_LOW>;
        pinctrl-names = "default";
```

<!-- cn PDF p.40; unit 240 -->

**CN · PDF p.40 · #240**

```text
        pinctrl-0 = <&usb_extcon_vbus>;
        status = "okay";
};

&pinctrl {
        usb {
                usb_extcon_vbus: usb-extcon-vbus {
                rockchip,pins = <1 RK_PC5 RK_FUNC_GPIO &pcfg_pull_none>;
            };
        };
};

&u2phy_otg0 {
        /* 添加属性 rockchip,gpio-vbus-det，表⽰ phy 驱动⽀持 VBUS GPIO 检测⽅式 */
        rockchip,gpio-vbus-det;
        status = "okay";
};

&usb2phy {
        extcon = <&extcon_usb>;
        status = "okay";
};
```

<!-- cn PDF p.40; unit 245 -->

**CN · PDF p.40 · #245**

```text
extcon_usb: extcon-usb {
        compatible = "linux,extcon-usb-gpio";
        id-gpio = <&gpio3 RK_PB4 GPIO_ACTIVE_HIGH>;
        /* 注意 pinctrl-names 要设置为 default, 否则 pinctrl 节点的 pcfg_pull_up 配置会不⽣效 */
        pinctrl-names = "default";
        pinctrl-0 = <&usb_extcon_id>;
        status = "okay";
};

&pinctrl {
        usb {
                usb_extcon_id: usb-extcon-id {
```

<!-- cn PDF p.41; unit 246 -->

**CN · PDF p.41 · #246**

```text
                        /* ID 默认要内部拉⾼，配置为 pcfg_pull_up */
                        rockchip,pins = <3 RK_PB4 RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };
};

&u2phy_otg0 {
        rockchip,gpio-id-det;
        status = "okay";
};

&usb2phy {
        extcon = <&extcon_usb>;
        status = "okay";
};
```

<!-- cn PDF p.41; unit 249 -->

**CN · PDF p.41 · #249**

```text
extcon_usb: extcon-usb {
        compatible = "linux,extcon-usb-gpio";
        vbus-gpio = <&gpio3 RK_PB2 GPIO_ACTIVE_LOW>;
        id-gpio = <&gpio3 RK_PB4 GPIO_ACTIVE_HIGH>;
        /* 注意 pinctrl-names 要设置为 default, 否则 pinctrl 节点的 pcfg_pull_up 配置会不⽣效 */
        pinctrl-names = "default";
        /* 注意 pinctrl-0 同时引⽤ usb_extcon_vbus 和 usb_extcon_id */
        pinctrl-0 = <&usb_extcon_vbus &usb_extcon_id>;
        status = "okay";
};

&pinctrl {
        usb {
                usb_extcon_id: usb-extcon-id {
                        rockchip,pins = <3 RK_PB4 RK_FUNC_GPIO &pcfg_pull_up>;
                };

                usb_extcon_vbus: usb-extcon-vbus {
                        rockchip,pins = <3 RK_PB2 RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};

&u2phy_otg0 {
        rockchip,gpio-vbus-det;
        rockchip,gpio-id-det;
        status = "okay";
};

&usb2phy {
```

<!-- cn PDF p.42; unit 250 -->

**CN · PDF p.42 · #250**

```text
        extcon = <&extcon_usb>;
        status = "okay";
};
```

<!-- cn PDF p.45; unit 268 -->

**CN · PDF p.45 · #268**

```text
static const struct rockchip_usb2phy_cfg rk3399_phy_cfgs[] = {
        {
                .reg            = 0xe450,
                .num_ports      = 2,
                .phy_tuning     = rk3399_usb2phy_tuning,
                .clkout_ctl     = { 0xe450, 4, 4, 1, 0 },
                .port_cfgs      = {
                        [USB2PHY_PORT_OTG] = {
                                .phy_sus = { 0xe454, 8, 0, 0x052, 0x1d1 },
                                .bvalid_det_en  = { 0xe3c0, 3, 3, 0, 1 },
                                .bvalid_det_st  = { 0xe3e0, 3, 3, 0, 1 },
                                .bvalid_det_clr = { 0xe3d0, 3, 3, 0, 1 },
                                .bypass_dm_en   = { 0xe450, 2, 2, 0, 1 },
                                .bypass_sel     = { 0xe450, 3, 3, 0, 1 },
                                .idfall_det_en  = { 0xe3c0, 5, 5, 0, 1 },
                                .idfall_det_st  = { 0xe3e0, 5, 5, 0, 1 },
                                .idfall_det_clr = { 0xe3d0, 5, 5, 0, 1 },
                                .idrise_det_en  = { 0xe3c0, 4, 4, 0, 1 },
                                .idrise_det_st  = { 0xe3e0, 4, 4, 0, 1 },
                                .idrise_det_clr = { 0xe3d0, 4, 4, 0, 1 },
                                .ls_det_en      = { 0xe3c0, 2, 2, 0, 1 },
                                .ls_det_st      = { 0xe3e0, 2, 2, 0, 1 },
                                .ls_det_clr     = { 0xe3d0, 2, 2, 0, 1 },
                                .utmi_avalid    = { 0xe2ac, 7, 7, 0, 1 },
                                .utmi_bvalid    = { 0xe2ac, 12, 12, 0, 1 },
                                .utmi_iddig     = { 0xe2ac, 8, 8, 0, 1 },
                                .utmi_ls        = { 0xe2ac, 14, 13, 0, 1 },
                                .vbus_det_en    = { 0x449c, 15, 15, 1, 0 },
                        },
                        [USB2PHY_PORT_HOST] = {
                                .phy_sus        = { 0xe458, 1, 0, 0x2, 0x1 },
                                .ls_det_en      = { 0xe3c0, 6, 6, 0, 1 },
                                .ls_det_st      = { 0xe3e0, 6, 6, 0, 1 },
                                .ls_det_clr     = { 0xe3d0, 6, 6, 0, 1 },
                                .utmi_ls        = { 0xe2ac, 22, 21, 0, 1 },
                                .utmi_hstdet    = { 0xe2ac, 23, 23, 0, 1 }
                        }
```

<!-- cn PDF p.46; unit 269 -->

**CN · PDF p.46 · #269**

```text
        },
        .chg_det = {
                .opmode         = { 0xe454, 3, 0, 5, 1 },
                .cp_det         = { 0xe2ac, 2, 2, 0, 1 },
                .dcp_det        = { 0xe2ac, 1, 1, 0, 1 },
                .dp_det         = { 0xe2ac, 0, 0, 0, 1 },
                .idm_sink_en    = { 0xe450, 8, 8, 0, 1 },
                .idp_sink_en    = { 0xe450, 7, 7, 0, 1 },
                .idp_src_en     = { 0xe450, 9, 9, 0, 1 },
                .rdm_pdwn_en    = { 0xe450, 10, 10, 0, 1 },
                .vdm_src_en     = { 0xe450, 12, 12, 0, 1 },
                .vdp_src_en     = { 0xe450, 11, 11, 0, 1 },
        },
},
{
        .reg            = 0xe460,
        .num_ports      = 2,
        .phy_tuning     = rk3399_usb2phy_tuning,
        .clkout_ctl     = { 0xe460, 4, 4, 1, 0 },
        .port_cfgs      = {
                [USB2PHY_PORT_OTG] = {
                        .phy_sus = { 0xe464, 8, 0, 0x052, 0x1d1 },
                        .bvalid_det_en  = { 0xe3c0, 8, 8, 0, 1 },
                        .bvalid_det_st  = { 0xe3e0, 8, 8, 0, 1 },
                        .bvalid_det_clr = { 0xe3d0, 8, 8, 0, 1 },
                        .idfall_det_en  = { 0xe3c0, 10, 10, 0, 1 },
                        .idfall_det_st  = { 0xe3e0, 10, 10, 0, 1 },
                        .idfall_det_clr = { 0xe3d0, 10, 10, 0, 1 },
                        .idrise_det_en  = { 0xe3c0, 9, 9, 0, 1 },
                        .idrise_det_st  = { 0xe3e0, 9, 9, 0, 1 },
                        .idrise_det_clr = { 0xe3d0, 9, 9, 0, 1 },
                        .ls_det_en      = { 0xe3c0, 7, 7, 0, 1 },
                        .ls_det_st      = { 0xe3e0, 7, 7, 0, 1 },
                        .ls_det_clr     = { 0xe3d0, 7, 7, 0, 1 },
                        .utmi_avalid    = { 0xe2ac, 10, 10, 0, 1 },
                        .utmi_bvalid    = { 0xe2ac, 16, 16, 0, 1 },
                        .utmi_iddig     = { 0xe2ac, 11, 11, 0, 1 },
                        .utmi_ls        = { 0xe2ac, 18, 17, 0, 1 },
                        .vbus_det_en    = { 0x451c, 15, 15, 1, 0 },
                },
                [USB2PHY_PORT_HOST] = {
                        .phy_sus        = { 0xe468, 1, 0, 0x2, 0x1 },
                        .ls_det_en      = { 0xe3c0, 11, 11, 0, 1 },
                        .ls_det_st      = { 0xe3e0, 11, 11, 0, 1 },
                        .ls_det_clr     = { 0xe3d0, 11, 11, 0, 1 },
                        .utmi_ls        = { 0xe2ac, 26, 25, 0, 1 },
                        .utmi_hstdet    = { 0xe2ac, 27, 27, 0, 1 }
                }
        },
        .chg_det = {
                .opmode         = { 0xe464, 3, 0, 5, 1 },
                .cp_det         = { 0xe2ac, 5, 5, 0, 1 },
                .dcp_det        = { 0xe2ac, 4, 4, 0, 1 },
```

<!-- cn PDF p.47; unit 270 -->

**CN · PDF p.47 · #270**

```text
                        .dp_det         = { 0xe2ac, 3, 3, 0, 1 },
                        .idm_sink_en    = { 0xe460, 8, 8, 0, 1 },
                        .idp_sink_en    = { 0xe460, 7, 7, 0, 1 },
                        .idp_src_en     = { 0xe460, 9, 9, 0, 1 },
                        .rdm_pdwn_en    = { 0xe460, 10, 10, 0, 1 },
                        .vdm_src_en     = { 0xe460, 12, 12, 0, 1 },
                        .vdp_src_en     = { 0xe460, 11, 11, 0, 1 },
                },
        },
        { /* sentinel */ }
};
```

<!-- cn PDF p.54; unit 301 -->

**CN · PDF p.54 · #301**

```text
~/src/android_Q/kernel/drivers/usb/dwc2$ tree
.
├── core.c        (dwc2 core reset, 配置 core param等通⽤操作)
├── core.h
├── core_intr.c   (dwc2 通⽤中断事件，包括otg intr，id intr，wakeup intr等)
├── debugfs.c     (dwc2 调试接⼝，⽐如打印寄存器信息)
├── debug.h
├── gadget.c      (dwc2 gadget mode相关的所有任务，如 gadget 初始化，gadget 中断事件)
├── hcd.c         (dwc2 host mode相关任务以及core init，phy init，device/host mode切换)
├── hcd_ddma.c    (dwc2 descriptor DMA相关的任务)
├── hcd.h
├── hcd_intr.c    (dwc2 host mode的所有中断事件处理)
├── hcd_queue.c   (dwc2 host mode的传输队列处理)
├── hw.h
├── Kconfig
├── Makefile
├── pci.c         (pci 总线接⼝的初始化，Rockchip dwc2使⽤ AHB 总线)
└── platform.c    (实现dwc2 probe，根据不同芯⽚的core_params配置，初始化dwc2 lowlevel hw
resources)
```

<!-- cn PDF p.54; unit 306 -->

* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *

```text
rk3288:/sys/devices/platform/ff580000.usb # ls
busconnected  fr_interval gsnpsid   modalias       regoffset     uevent
buspower      gadget      guid      mode           regvalue      usb5
bussuspend    ggpio       gusbcfg   mode_ch_tim_en remote_wakeup wr_reg_test
```

<!-- cn PDF p.55; unit 307 -->

**CN · PDF p.55 · #307**

```text
devspeed      gnptxfsiz   hcd_frrem pools          spramdump
disconnect_us gotgctl     hcddump   power          subsystem
driver        gpvndctl    hprt0     rd_reg_test    test_sq
enumspeed     grxfsiz     hptxfsiz  regdump        udc

rk3288:/sys/devices/platform/ff580000.usb/driver # ls
bind       dwc_otg_conn_en force_usb_mode uevent vbus_status
debuglevel ff580000.usb    op_state       unbind versio
```

<!-- cn PDF p.56; unit 317 -->

**CN · PDF p.56 · #317**

```text
~/src/android_Q/kernel/drivers/usb/host$ tree
├── ehci-dbg.c      (ehci debugfs调试接⼝，如打印 ehci 寄存器信息)
├── ehci.h
├── ehci-hcd.c      (ehci 控制器的初始化，中断事件处理，urb 队列的管理等)
├── ehci-hub.c      (ehci root hub 的控制和状态查询，bus suspend/resume)
├── ehci-mem.c      (ehci mem 的分配和初始化，qtd/qh资源的分配和初始化)
├── ehci-pci.c      (pci 总线接⼝的初始化，Rockchip ehci使⽤ AHB 总线，不使⽤该驱动)
├── ehci-platform.c (ehci 通⽤平台驱动，实现ehci probe，向usb bus注册ehci hcd，使能ehci控制器)
├── ehci-q.c        (ehci qtd/qh传输队列的处理)
├── ehci-sched.c    (ehci interrupt, iso, split iso的周期传输调度处理)
├── ehci-sysfs.c    (ehci sysfs调试接⼝，显⽰ companion 控制器，显⽰ uframe_periodic_max)
├── ehci-timer.c    (ehci timer相关的任务处理)
```

<!-- cn PDF p.56; unit 319 -->

**CN · PDF p.56 · #319**

```text
static const struct hc_driver ehci_hc_driver = {
    .description =      hcd_name,
    .product_desc =     "EHCI Host Controller",
    .hcd_priv_size =    sizeof(struct ehci_hcd),
    /*
     * generic hardware linkage
     */
    .irq =          ehci_irq,
    .flags =        HCD_MEMORY | HCD_USB2 | HCD_BH,
    /*
     * basic lifecycle operations
     */
    .reset =        ehci_setup,
    .start =        ehci_run,
    .stop =         ehci_stop,
    .shutdown =     ehci_shutdown,
    /*
     * managing i/o requests and associated device resources
     */
    .urb_enqueue =      ehci_urb_enqueue,
```

<!-- cn PDF p.57; unit 320 -->

**CN · PDF p.57 · #320**

```text
    .urb_dequeue =      ehci_urb_dequeue,
    .endpoint_disable = ehci_endpoint_disable,
    .endpoint_reset =   ehci_endpoint_reset,
    .clear_tt_buffer_complete = ehci_clear_tt_buffer_complete,
    /*
     * scheduling support
     */
    .get_frame_number = ehci_get_frame,
    /*
     * root hub support
     */
    .hub_status_data =  ehci_hub_status_data,
    .hub_control =      ehci_hub_control,
    .bus_suspend =      ehci_bus_suspend,
    .bus_resume =       ehci_bus_resume,
    .relinquish_port =  ehci_relinquish_port,
    .port_handed_over = ehci_port_handed_over,
    /*
     * device support
     */
    .free_dev =     ehci_remove_device,
};
```

<!-- cn PDF p.57; unit 322 -->

**CN · PDF p.57 · #322**

```text
~/src/android_Q/kernel/drivers/usb/host$ tree
├── ohci-dbg.c     (ohci debugfs调试接⼝，如打印 ohci 寄存器信息)
├── ohci.h
├── ohci-hcd.c     (ohci 控制器的初始化，中断事件处理，urb 队列的管理等)
├── ohci-hub.c     (ohci root hub 的控制和状态查询，bus suspend/resume)
├── ohci-mem.c     (ohci mem 的分配和初始化，td/ed资源的分配和初始化)
├── ohci-pci.c     (pci 总线接⼝的初始化，Rockchip ohci使⽤ AHB 总线，不使⽤该驱动⽂件)
├── ohci-platform.c(ohci 通⽤平台驱动，实现ohci probe，向usb bus注册ohci hcd，使能ohci控制器)
├── ohci-q.c       (ohci td/ed传输队列的处理)
```

<!-- cn PDF p.57; unit 324 -->

**CN · PDF p.57 · #324**

```text
static const struct hc_driver ohci_hc_driver = {
    .description =          hcd_name,
    .product_desc =         "OHCI Host Controller",
    .hcd_priv_size =        sizeof(struct ohci_hcd),
    /*
     * generic hardware linkage
    */
    .irq =                  ohci_irq,
    .flags =                HCD_MEMORY | HCD_USB11,
```

<!-- cn PDF p.58; unit 325 -->

**CN · PDF p.58 · #325**

```text
    /*
    * basic lifecycle operations
    */
    .reset =                ohci_setup,
    .start =                ohci_start,
    .stop =                 ohci_stop,
    .shutdown =             ohci_shutdown,
    /*
     * managing i/o requests and associated device resources
    */
    .urb_enqueue =          ohci_urb_enqueue,
    .urb_dequeue =          ohci_urb_dequeue,
    .endpoint_disable =     ohci_endpoint_disable,
    /*
    * scheduling support
    */
    .get_frame_number =     ohci_get_frame,
    /*
    * root hub support
    */
    .hub_status_data =      ohci_hub_status_data,
    .hub_control =          ohci_hub_control,
#ifdef CONFIG_PM
    .bus_suspend =          ohci_bus_suspend,
    .bus_resume =           ohci_bus_resume,
#endif
    .start_port_reset = ohci_start_port_reset,
};
```

<!-- cn PDF p.58; unit 328 -->

**CN · PDF p.58 · #328**

```text
rk3399:/sys/kernel/debug/fe380000.usb # ls
async bandwidth periodic registers

rk3399:/sys/devices/platform/fe380000.usb # ls
companion driver_override of_node power     uevent              usb5
driver    modalias        pools   subsystem uframe_periodic_max usbmon
```

<!-- cn PDF p.59; unit 331 -->

**CN · PDF p.59 · #331**

```text
rk3399:/sys/kernel/debug/usb/ohci/fe3a0000.usb # ls
async periodic registers
```

<!-- cn PDF p.60; unit 342 -->

**CN · PDF p.60 · #342**

```text
~/src/kernel-4.19/drivers/usb/dwc3$ tree
.
├── core.c              (dwc3 core probe的实现，分配各种资源，初始化控制器，PM runtime 管理)
├── core.h
├── debugfs.c           (dwc3 debugfs调试接⼝的实现)
├── debug.h
├── drd.c               (dwc3 dule role mode/otg mode 动态切换的处理)
├── dwc3-of-simple.c    (dwc3 通⽤平台驱动，实现dwc3的第⼀级dwc3_of_simple_probe，并通过
of_platform_populate 调⽤dwc3 core的第⼆级dwc3_probe)
├── dwc3-pci.c          (pci 总线接⼝的初始化，Rockchip dwc3使⽤AXI总线，不使⽤该驱动⽂件)
├── dwc3-rockchip-inno.c(RK3328/RK3228H专⽤的glue layer，增加了disconnect work的实现)
├── ep0.c               (dwc3 gadget ep0的任务处理)
├── gadget.c            (dwc3 gadget 除ep0外的端点任务处理，中断的⼊⼝函数实现)
├── gadget.h
├── host.c              (dwc3 host资源分配，并通过platform_device_add调⽤xHCI的xhci_plat_probe)
├── io.h
├── Kconfig
```

<!-- cn PDF p.61; unit 343 -->

**CN · PDF p.61 · #343**

```text
├── Makefile
├── trace.c              (dwc3 trace的实现，基于linux的trace接⼝)
├── trace.h
└── ulpi.c               (ulpi phy接⼝的代码实现，Rockchip dwc3不使⽤ulpi)

~/src/kernel-4.19/drivers/usb/host$ tree
├── xhci.c               (初始化xhci_hc_driver，启动xHCI控制器，管理urb队列等)
├── xhci-dbg.c           (实现打印log的调试函数)
├── xhci-dbgcap.c        (xHCI 硬件模块 debug capability的功能实现，Rockchip 不⽀持)
├── xhci-dbgcap.h
├── xhci-debugfs.c       (xHCI debugfs调试接⼝)
├── xhci-debugfs.h
├── xhci-ext-caps.c      (xHCI extended capability的功能实现，Rockchip 不⽀持)
├── xhci-ext-caps.h
├── xhci.h
├── xhci-hub.c           (xHCI root hub 的控制和状态查询，bus suspend/resume)
├── xhci-mem.c           (xHCI mem 管理，包括分配，初始化，释放等操作)
├── xhci-pci.c           (pci 总线接⼝的初始化，Rockchip xHCI使⽤AXI总线，不使⽤该驱动⽂件)
├── xhci-plat.c          (xHCI 通⽤平台驱动，实现xhci_plat_probe，Rockchip 使⽤该驱动)
├── xhci-plat.h
├── xhci-ring.c          (xHCI transfer/command/event ring 的管理)
├── xhci-trace.c         (xHCI trace的实现，基于linux的trace接⼝)
└── xhci-trace.h
```

<!-- cn PDF p.61; unit 347 -->

**CN · PDF p.61 · #347**

```text
static const struct hc_driver xhci_hc_driver = {
    .description =      "xhci-hcd",
    .product_desc =     "xHCI Host Controller",
    .hcd_priv_size =    sizeof(struct xhci_hcd *),
    /*
     * generic hardware linkage
     */
    .irq =          xhci_irq,
    .flags =        HCD_MEMORY | HCD_USB3 | HCD_SHARED,
    /*
     * basic lifecycle operations
```

<!-- cn PDF p.62; unit 348 -->

**CN · PDF p.62 · #348**

```text
     */
    .reset =        NULL, /* set in xhci_init_driver() */
    .start =        xhci_run,
    .stop =         xhci_stop,
    .shutdown =     xhci_shutdown,
    /*
     * managing i/o requests and associated device resources
     */
    .urb_enqueue =      xhci_urb_enqueue,
    .urb_dequeue =      xhci_urb_dequeue,
    .alloc_dev =        xhci_alloc_dev,
    .free_dev =     xhci_free_dev,
    .alloc_streams =    xhci_alloc_streams,
    .free_streams =     xhci_free_streams,
    .add_endpoint =     xhci_add_endpoint,
    .drop_endpoint =    xhci_drop_endpoint,
    .endpoint_reset =   xhci_endpoint_reset,
    .check_bandwidth =  xhci_check_bandwidth,
    .reset_bandwidth =  xhci_reset_bandwidth,
    .address_device =   xhci_address_device,
    .enable_device =    xhci_enable_device,
    .update_hub_device =    xhci_update_hub_device,
    .reset_device =     xhci_discover_or_reset_device,
    /*
     * scheduling support
     */
    .get_frame_number = xhci_get_frame,
    /*
     * root hub support
     */
    .hub_control =      xhci_hub_control,
    .hub_status_data =  xhci_hub_status_data,
    .bus_suspend =      xhci_bus_suspend,
    .bus_resume =       xhci_bus_resume,
    /*
     * call back when device connected and addressed
     */
    .update_device =        xhci_update_device,
    .set_usb2_hw_lpm =  xhci_set_usb2_hardware_lpm,
    .enable_usb3_lpm_timeout =  xhci_enable_usb3_lpm_timeout,
    .disable_usb3_lpm_timeout = xhci_disable_usb3_lpm_timeout,
    .find_raw_port_number = xhci_find_raw_port_number,
};
```

<!-- cn PDF p.63; unit 351 -->

**CN · PDF p.63 · #351**

```text
console:/sys/kernel/debug/fe800000.dwc3 # ls
ep0in  ep1in  ep2in  ep3in  ep4in  ep5in  ep6out     lsp_dump regdump
ep0out ep1out ep2out ep3out ep4out ep5out link_state mode     testmode

console:/sys/kernel/debug/usb/xhci/xhci-hcd.0.auto # ls
command-ring ports          reg-ext-legsup:00   reg-op
devices      reg-cap        reg-ext-protocol:00 reg-runtime
event-ring   reg-ext-dbc:00 reg-ext-protocol:01
```

<!-- cn PDF p.63; unit 353 -->

**CN · PDF p.63 · #353**

```text
#RK3399 Type-C0 USB OTG 切换命令
#1.Force host mode
  echo host > sys/kernel/debug/usb@fe800000/rk_usb_force_mode
#2.Force peripheral mode
  echo peripheral > sys/kernel/debug/usb@fe800000/rk_usb_force_mode
```

<!-- cn PDF p.64; unit 355 -->

**CN · PDF p.64 · #355**

```text
#RK3399 Type-C0 USB OTG 切换命令
#1.Force host mode
  echo host > sys/devices/platform/usb0/dwc3_mode
#2.Force peripheral mode
  echo peripheral > sys/devices/platform/usb0/dwc3_mode

#RK1808 USB OTG 切换命令
#1.Force host mode
  echo host > sys/devices/platform/usb/dwc3_mode
#2.Force peripheral mode
  echo peripheral > sys/devices/platform/usb/dwc3_mode
```

<!-- cn PDF p.64; unit 357 -->

**CN · PDF p.64 · #357**

```text
#RK3399 Type-C0 USB OTG 切换命令
#1.Force host mode
  echo host > sys/devices/platform/ff770000.syscon/ff770000.syscon:usb2-phy@e450/otg_mode
#2.Force peripheral mode
  echo peripheral > sys/devices/platform/ff770000.syscon/ff770000.syscon:usb2-
phy@e450/otg_mode

#其他芯⽚，⽅法类似，只要在 sys/devices/platform 路径下，搜索 otg_mode 节点，然后设置该节点即可。
```

<!-- cn PDF p.64; unit 359 -->

**CN · PDF p.64 · #359**

```text
#RK3588 Type-C0 USB OTG 切换命令
#⽅式1. [Legacy] 通过 USB PHY 节点切换
#1.Force host mode
  echo host > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-phy@0/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-
phy@0/otg_mode

#⽅式2.[New] 通过 USB 控制器节点切换
#1.Force host mode
  echo host > /sys/kernel/debug/usb/fc000000.usb/mode
#2.Force peripheral mode
  echo device > /sys/kernel/debug/usb/fc000000.usb/mode

#其他芯⽚，⽅法类似，只要在 sys/ 路径下，搜索 otg_mode 或者 mode 节点，然后设置该节点即可。
```

<!-- cn PDF p.72; unit 413 -->

**CN · PDF p.72 · #413**

```text
&usbdrd_dwc3_1 {
        status = "okay";
        dr_mode = "otg";  /* 配置Type-C1 USB控制器为OTG mode */
        extcon = <&fusb1>; /* 注意：extcon 属性要根据实际的硬件电路设计来配置 */
};
```

<!-- cn PDF p.74; unit 427 -->

**CN · PDF p.74 · #427**

```text
echo none > config/usb_gadget/g1/UDC
echo fe900000.dwc3 > config/usb_gadget/g1/UDC
```

<!-- cn PDF p.77; unit 435 -->

**CN · PDF p.77 · #435**

```text
echo usb2 > /sys/bus/usb/drivers/usb/unbind
echo usb2 > /sys/bus/usb/drivers/usb/bind
```

<!-- cn PDF p.78; unit 437 -->

**CN · PDF p.78 · #437**

```text
1. kill uvc_app #杀掉 uvc 应⽤
2. rm -rf /sys/kernel/config/usb_gadget/rockchip/configs/b.1/f* #移除已绑定的usb func
3. echo ffd00000.dwc3  > /sys/bus/platform/drivers/dwc3/unbind #remove usb 控制器
4. echo ffd00000.dwc3  > /sys/bus/platform/drivers/dwc3/bind #probe usb 控制器
5. cd /sys/kernel/config/usb_gadget/rockchip/configs/b.1 #绑定 usb function
   ln -s ../../functions/rndis.gs0 f1
   ln -s ../../functions/uvc.gs6/ f2
6. echo ffd00000.dwc3 > /sys/kernel/config/usb_gadget/rockchip/UDC #使能 usb 控制器连接
7. restart uvc_app #启动 uvc 应⽤
```

<!-- cn PDF p.79; unit 445 -->

**CN · PDF p.79 · #445**

```text
arch/arm64/boot/dts/rockchip/rk3588-android.dtsi
chosen: chosen {
    bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0
irqchip.gicv3_pseudo_nmi=0 rcupdate.rcu_expedited=1 rcu_nocbs=all
usbcore.autosuspend=-1";
};
```

<!-- cn PDF p.79; unit 449 -->

**CN · PDF p.79 · #449**

```text
diff --git a/drivers/usb/core/hub.c b/drivers/usb/core/hub.c
```

<!-- cn PDF p.80; unit 450 -->

**CN · PDF p.80 · #450**

```text
index fc7d6cdacf16..df8e69e60aaf 100644
--- a/drivers/usb/core/hub.c
+++ b/drivers/usb/core/hub.c
@@ -41,6 +41,8 @@
 #define USB_VENDOR_GENESYS_LOGIC               0x05e3
 #define USB_VENDOR_SMSC                                0x0424
 #define USB_PRODUCT_USB5534B                   0x5534
+#define USB_VENDOR_CYPRESS                     0x04b4
+#define USB_PRODUCT_CY7C65632                  0x6570
 #define HUB_QUIRK_CHECK_PORT_AUTOSUSPEND       0x01
 #define HUB_QUIRK_DISABLE_AUTOSUSPEND          0x02

@@ -5697,6 +5699,11 @@ static const struct usb_device_id hub_id_table[] = {
       .idProduct = USB_PRODUCT_USB5534B,
       .bInterfaceClass = USB_CLASS_HUB,
       .driver_info = HUB_QUIRK_DISABLE_AUTOSUSPEND},
+    { .match_flags = USB_DEVICE_ID_MATCH_VENDOR
+                   | USB_DEVICE_ID_MATCH_PRODUCT,
+      .idVendor = USB_VENDOR_CYPRESS,
+      .idProduct = USB_PRODUCT_CY7C65632,
+      .driver_info = HUB_QUIRK_DISABLE_AUTOSUSPEND},
```

<!-- cn PDF p.82; unit 477 -->

**CN · PDF p.82 · #477**

```text
include/linux/usb/quirks.h
drivers/usb/core/quirks.c

/* Lists of quirky USB devices */
static const struct usb_device_id usb_quirk_list[] = {
        { USB_DEVICE(0x0204, 0x6025), .driver_info = USB_QUIRK_RESET_RESUME },
        { USB_DEVICE(0x21c4, 0x0cd1), .driver_info = USB_QUIRK_NO_LPM },
};

static const struct usb_device_id usb_interface_quirk_list[] = {
        { USB_VENDOR_AND_INTERFACE_INFO(0x046d, USB_CLASS_VIDEO, 1, 0),
          .driver_info = USB_QUIRK_RESET_RESUME },
};
```

<!-- cn PDF p.83; unit 478 -->

**CN · PDF p.83 · #478**

```text
static const struct usb_device_id usb_endpoint_ignore[] = {
        { USB_DEVICE_INTERFACE_NUMBER(0x06f8, 0xb000, 5), .driver_info = 0x01 },
};
```

<!-- cn PDF p.83; unit 480 -->

**CN · PDF p.83 · #480**

```text
include/linux/usb_usual.h
drivers/usb/storage/unusual_devs.h   /* Driver for USB Mass Storage compliant devices */
drivers/usb/storage/unusual_uas.h    /* Driver for USB Attached SCSI devices - Unusual
Devices File */

/* Example of USB Mass Storage unusual device */
UNUSUAL_DEV(0x0951, 0x1697, 0x0100, 0x0100,
                    "Kingston",
                    "DT Ultimate G3",
                    USB_SC_DEVICE, USB_PR_DEVICE, NULL,
                    US_FL_NO_WP_DETECT)

/* Example of USB Attached SCSI unusual device */
UNUSUAL_DEV(0x0b05, 0x1932, 0x0000, 0x9999,
                    "ASUS",
                    "External HDD",
                    USB_SC_DEVICE, USB_PR_DEVICE, NULL,
                    US_FL_IGNORE_UAS)
```

<!-- cn PDF p.90; unit 540 -->

**CN · PDF p.90 · #540**

```text
dev_mount udisk /mnt/udisk 1 /devices/platform/usb20_Host/usb2
```

## Diagrammes de flux vectoriaux originaux {#original-vector-flow-diagrams}

Chaque diagramme est conservé sous la forme de deux fragments de page PDF originaux, et non comme un remplacement du texte de corps modifiable. VBUS: Bougie de l'appareil → Changement de tension VBUS → Interruption GPIO → Vérifiez GPIO inversé. Faible envoie EXTCON_USB Vrai; PHY définit bvalid high; horaires d'interruption à la hausse otg_sm_work; détection de chargeur; reprendre PHY; tirer DP et énumérer. High envoie EXTCON_USB False; PHY définit bvalid low; déconnecteur de contrôleur interruption; Déconnecteur Gadget callback; suspendre PHY; fin. ID: plug-in OTG câble → ID GPIO interrompre. Faible envoie EXTCON_USB_HOST True; PHY définit IDDIG bas; contrôleur ID interruption de la ligne de retrait; initialisation de l'hôte; activer le régulateur VBUS. High envoie EXTCON_USB_HOST Faux; PHY sets IDDIG high; contrôleur ID uping-edge interruption; initialisation du périphérique; désactiver le régulateur VBUS; fin.

![Diagrammes de flux vectoriaux originaux · EN PDF p.70](/docs/rockchip-linux-usb/assets/en-p070-flow.webp)

![Diagrammes de flux vectoriels originaux · EN PDF p.71](/docs/rockchip-linux-usb/assets/en-p071-flow.webp)

![Diagrammes de flux vectoriaux originaux · EN PDF p.72](/docs/rockchip-linux-usb/assets/en-p072-flow.webp)

![Diagrammes de flux vectoriaux originaux · EN PDF p.73](/docs/rockchip-linux-usb/assets/en-p073-flow.webp)

## Compléter les tableaux V2.4.0 VID/PID chinois {#complete-chinese-v240-vidpid-tables}

Ces derniers complètent le tableau précédent en anglais §6.3; les DIP dupliqués sont conservés tels qu'ils ont été publiés, et non résolus par inférence. Source: PDF chinois, p. 73 à 74.

| Fonction USB | VID | PID | Remarques |
| --- | --- | --- | --- |
| UMS | 0x2207 | 0x0000 | Stockage de masse SDK Linux |
| MTP | 0x2207 | 0x0001 | Android Q + noyau 4.4 et les SDK antérieurs, plus Linux SDK |
| PTP | 0x2207 | 0x0002 | Android Q + noyau 4.4 et les SDK antérieurs |
| RNDIS | 0x2207 | 0x0003 | Android/Linux SDK |
| MIDI | 0x2207 | 0x0004 | SDK Android |
| UVC | 0x2207 | 0x0005 | SDK Android |
| ADB | 0x2207 | 0x0006 | Android/Linux SDK |
| MTP | 0x2207 | 0x0007 | Android Q + noyau 4.19 et SDKs plus récents |
| PTP | 0x2207 | 0x0008 | Android Q + noyau 4.19 et SDKs plus récents |
| NTB | 0x2207 | 0x0009 | Réservé pour la prochaine génération de calcul stick |
| UMS,ADB | 0x2207 | 0x0010 | Kernel 3.10 et SDK antérieurs |
| UMS | 0x2207 | 0x0010 | U-Boot UMS |
| MTP,ADB | 0x2207 | 0x0011 | Android Q + noyau 4.4 et les SDK antérieurs, plus Linux SDK |
| PTP,ADB | 0x2207 | 0x0012 | Android Q + noyau 4.4 et les SDK antérieurs |
| RNDIS,ADB | 0x2207 | 0x0013 | SDK Android |
| MIDI,ADB | 0x2207 | 0x0014 | SDK Android |
| UVC,ADB | 0x2207 | 0x0015 | Appareil composite Android SDK UVC |
| UVC, ADB [UAC, RNDIS] | 0x2207 | 0x0016 | Appareil composite Linux SDK UVC |
| MTP,ADB | 0x2207 | 0x0017 | Android Q + noyau 4.19 et SDKs plus récents |
| PTP,ADB | 0x2207 | 0x0018 | Android Q + noyau 4.19 et SDKs plus récents |
| UMS,ADB | 0x2207 | 0x0018 | SDK Linux |
| NTB | 0x2207 | 0x0018 | Pont de transfert NPU par voie de calcul |
| NTB [RNDIS, HID] | 0x2207 | 0x0019 | Réservé pour le périphérique composite USB de nouvelle génération |
| DFU | 0x2207 | 0x0107 | U-Boot USB Device Firmware mise à jour |
| Rocheusesb | 0x2207 | 0x1xxx/0x2xxx/0x3xxx | MASKROM/LOADER périphérique pour le téléchargement de micrologiciels |
| ACCESSORY | 0x18d1 | 0x2d00 | Défini par Google |
| ACCESSORY,ADB | 0x18d1 | 0x2d01 | Défini par Google |

| Fonction USB | VID | PID |
| --- | --- | --- |
| MSC | 0x2207 | 0x0000/0x0010 |
| MTP | 0x2207 | 0x0001 |
| ADB | 0x2207 | 0x0006/0x0011 |
| UVC | 0x2207 | 0x0016 |
| MASKROM | 0x2207 | 0x1xxx/0x2xxx/0x3xxx |
| LOADER | 0x2207 | 0x1xxx/0x2xxx/0x3xxx |

## Formatage copieable des commandes intégrées dans la prose source {#copyable-formatting-of-commands-embedded-in-source-prose}

Ces commandes apparaissent dans la prose ordinaire PDF et sont reproduites en tant que code copiable sans changer leurs arguments. Adapter les paramètres du chemin à la SoC actuelle. Aucun n'a été exécuté.

```text
echo host > /sys/devices/platform/[u2phy dev name]/otg_mode
echo peripheral > /sys/devices/platform/[u2phy dev name]/otg_mode
echo otg > /sys/devices/platform/[u2phy dev name]/otg_mode
```

```text
echo 1 > /sys/devices/platform/[u2phy dev name]/otg_mode
echo 2 > /sys/devices/platform/[u2phy dev name]/otg_mode
echo 0 > /sys/devices/platform/[u2phy dev name]/otg_mode
```

```text
echo disconnect > /sys/class/udc/ffd00000.dwc3/soft_connect
echo host > /sys/devices/platform/ff4c0000.usb2-phy/otg_mode
```

```text
echo peripheral > /sys/devices/platform/ff4c0000.usb2-phy/otg_mode
echo connect > /sys/class/udc/ffd00000.dwc3/soft_connect
```

```text
echo otg > /sys/devices/platform/ff4c0000.usb2-phy/otg_mode
echo connect > /sys/class/udc/ffd00000.dwc3/soft_connect
```

```text
echo u2 > /sys/kernel/debug/[phy name]/u3phy_mode
```

```text
echo u3 > /sys/kernel/debug/[phy name]/u3phy_mode
```

```text
echo 0xffff > /sys/module/uvcvideo/parameters/trace
echo 1 > /sys/module/usbcore/parameters/usbfs_snoop
```

```text
for i in $(find /sys -name control | grep usb);do echo on > $i;echo "echo on > $i";done;
```

{% endraw %}
<!-- render160-part-12 -->
