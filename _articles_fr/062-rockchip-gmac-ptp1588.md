---
title: 'Rockchip GMAC PTP1588: Timbres de matériel, synchronisation d''horloge et PPS'
description: Référence complète PTP1588 couvrant les équations de retard/de rupture, les registres d'horodatage GMAC, ptp4l, phc2sys, gPTP, PPS fixe/flexible, RT-Thread et le patch en mode maître Linux 4.19.
translation_key: 062-rockchip-gmac-ptp1588
slug: 062-rockchip-gmac-ptp1588
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- GMAC
- PTP1588
- PPS
- RK3576
- RK3588
keywords: ArmSoM Rockchip GMAC PTP1588 PPS RK3576 RK3588
excerpt: Référence complète PTP1588 couvrant les équations de retard/de rupture, les registres d'horodatage GMAC, ptp4l, phc2sys, gPTP, PPS fixe/flexible, RT-Thread et le patch en mode maître Linux 4.19.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip GMAC PTP1588: Timbres de matériel, synchronisation d'horloge et PPS

## Applicabilité d’ArmSoM {#armsom-applicability}

Ce document fournit un guide d'utilisation pour la fonctionnalité PTP1588 de l'interface Ethernet GMAC sur la plateforme Rockchip. Cet article complet suit le PDF anglais V1.0.0 (16 pages); aucun PDF chinois correspondant n'a été fourni. Le chinois et le russe sont des traductions complètes de cette source. Les six chiffres dans chaque langue proviennent du PDF anglais, dont les diagrammes et les captures d'écran des instruments conservent quelques étiquettes chinoises.

Il s'agit d'une référence de plateforme ArmSoM, pas d'un rapport de validation de la carte. Le tableau de produits source ci-dessous énumère SoCs et dit -ALL , c'est la portée de la source, pas une déclaration vérifiée que chaque noyau ou ArmSoM board prend en charge toutes les fonctionnalités. Vérifier la carte exacte, le câblage Ethernet/PHY, SDK/BSP, le pilote, `clk_ptp_ref`, PPS pinmux et l'horloge PTP disponible. La section 4 décrit séparément le fil RT sur RK2118. Aucune commande matérielle, synchronisation d'horloge ou patchs n'a été exécutée. Les logs, les formes d'onde et les résultats de sous-microsecondes sont des exemples sources, et non des mesures ArmSoM.

| Chipset source | Portée du noyau source |
| --- | --- |
| RK3588, RK3576, RK3568, RK3506, RV1126, RK2118 | ALL |

Les problèmes de source sont conservés et documentés : les chaînes d'adresses IPv6 au §1.3, le nom `phy2sys` au §2, le libellé CST/UTC au §2.2, l'extension gPTP et la valeur initiale de log RMS. Ne traitez pas ces valeurs silencieusement comme des valeurs de configuration vérifiées. Voir les notes de rédaction pour les pages sources et les corrections limitées à l'extraction/la mise en page.

[Notes éditoriales](/docs/rockchip-gmac-ptp1588/EDITORIAL-NOTES.md) · [ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source EN PDF p.4, unit 0 -->

## 1. Principe de mise en œuvre de PTP1588 {#1-ptp1588-implementation-principle}

<!-- Source EN PDF p.4, unit 1 -->

PTP1588, officiellement connu sous le nom de norme Precision Time Protocol pour les systèmes de mesure et de contrôle de réseau, sert essentiellement à synchroniser toutes les horloges d'un réseau distribué avec l'horloge la plus précise. Il définit un protocole horaire précis, PTP (Precision Time Protocol), pour synchroniser les horloges dans Ethernet standard ou d'autres terminaux prenant en charge la multidiffusion à un niveau inférieur à la microseconde. Le PTP1588 de l'IEEE est utilisé dans les systèmes distribués locaux qui nécessitent une précision d'horloge supérieure à celle proposée par NTP. Le contrôleur GMAC prend en charge les versions PTP1588 v1 et v2.

<!-- Source EN PDF p.4, unit 2 -->

Processus de synchronisation commun PTP1588 Mécanisme de demande de délai-réponse :

<!-- Source EN PDF p.4, unit 3 -->

### 1.1 Processus de transmission et de réception des messages pour le mécanisme de réponse aux retards {#11-message-transmission-and-reception-process-for-delay-response-mechanism}

<!-- Source EN PDF p.4, unit 4 -->

![Diagramme de chronométrage des demandes de retard-réponse](/assets/localized/figures/en/7119b22d10c59c249e63.webp)

*Diagramme de synchronisation des requêtes et des réponses — PDF anglais, p.4.*

<!-- Source EN PDF p.4, unit 5 -->

1. Le périphérique maître diffuse périodiquement des messages de synchronisation PTP à tous ses nœuds. Ce message quitte le système du périphérique maître à l'instant t1. Enregistrez l'heure t1 à laquelle ce paquet quitte le port Ethernet sur GMII ou MII.
2. Le dispositif esclave reçoit le message de synchronisation et capture l'heure précise t2 à l'aide de sa référence temporelle.
3. Le périphérique maître envoie un message Follow_up au périphérique esclave, qui contient les informations t1 pour une utilisation ultérieure. (Comme le message synchronisé ne peut pas porter l'heure de départ précise du message, nous encapsulons l'horodatage précis du message synchronisé, t1, dans le message Follow_up suivant et l'envoyons à l'horloge esclave).
4. Le périphérique esclave envoie un message Delay_Req au périphérique maître et enregistre le temps exact t3 lorsque ce paquet quitte l'interface GMII ou MII.
5. Le périphérique maître reçoit le message et capture l'heure précise t4 lorsque le message entre dans son système.
6. Le périphérique maître envoie les informations t4 au périphérique esclave dans le message Delay_Resp.
7. Le périphérique esclave utilise les quatre valeurs t1, t2, t3 et t4 pour synchroniser sa référence de synchronisation locale avec la référence de synchronisation du périphérique maître.

<!-- Source EN PDF p.5, unit 12 -->

### 1.2 Décalage d'horloge et latence du réseau {#12-clock-skew--network-latency}

<!-- Source EN PDF p.5, unit 13 -->

offset : Clock Skew (il existe une différence de temps entre les horloges maître et esclave, et la valeur d'écart est le décalage)

<!-- Source EN PDF p.5, unit 14 -->

delay : Network Latency (Le délai causé par la transmission des messages sur le réseau)

<!-- Source EN PDF p.5, unit 15 -->

L'horloge esclave peut obtenir le décalage d'horloge maître-esclave et le délai de transmission grâce à quatre horodatages précis t1, t2, t3, t4 :

<!-- Source EN PDF p.5, unit 16 -->

![équations de retard et de compensation](/docs/rockchip-gmac-ptp1588/assets/en-p05-figure1.webp)

*Équations de retard et de décalage — PDF anglais, p.5.*

```text
delay  = ((t2 - t1) + (t4 - t3)) / 2
offset = ((t2 - t1) - (t4 - t3)) / 2
```

<!-- Source EN PDF p.5, unit 17 -->

Une fois que l'horloge esclave a obtenu le décalage et le retard, elle peut synchroniser l'heure en corrigeant l'horloge locale.

<!-- Source EN PDF p.5, unit 18 -->

### 1.3 Messages PTP {#13-ptp-messages}

<!-- Source EN PDF p.5, unit 19 -->

Paquets PTP sur IPv4

<!-- Source EN PDF p.5, unit 20 -->

Adresse IP de multidiffusion (IEEE 1588 version 1), adresses IPv4 de multidiffusion autorisées :

- `224.0.1.129`
- `224.0.1.130`
- `224.0.1.131`
- `224.0.1.132`

<!-- Source EN PDF p.6, unit 22 -->

Adresse IP de multidiffusion (IEEE 1588 version 2) :

- Adresse de multidiffusion principale PTP : `224.0.1.129`
- Adresse de multidiffusion PTP Pdelay : `224.0.0.107`

Trames PTP sur IPv6 : la source répertorie ces chaînes hexadécimales :

- Adresse de multidiffusion principale PTP : `FF0x:0:0:0:0:0:0:0:0:181`
- Adresse de multidiffusion PTP Pdelay : `FF02:0:0:0:0:0:0:0:0:6B`

<!-- Source EN PDF p.6, unit 23 -->

Paquets PTP sur Ethernet

<!-- Source EN PDF p.6, unit 24 -->

Tous les messages PTP peuvent utiliser l'une des adresses de multidiffusion suivantes :

- `01-1B-19-00-00-00`
- `01-80-C2-00-00-0E`

<!-- Source EN PDF p.6, unit 25 -->

### 1.4 Principe de travail de GMAC PTP1588 {#14-gmac-ptp1588-working-principle}

<!-- Source EN PDF p.6, unit 26 -->

Le module générateur de temps du système de GMAC PTP1588 est mis à jour en utilisant l'horloge de référence (`clk_ptp_ref`), qui est la source pour capturer des instantanés (timestampes) de paquets de données Ethernet envoyés ou reçus sur l'interface \*GMII/RMII.

<!-- Source EN PDF p.6, unit 27 -->

L'heure système se compose de deux parties, existant dans les registres `MAC_System_Time_Seconds` et `MAC_System_Time_Nanoseconds`, le champ nanosecondes prenant en charge les deux modes suivants :

<!-- Source EN PDF p.6, unit 28 -->

Mode de survol numérique : dans ce mode, la valeur maximale du champ nanosecondes est `0x3B9A_C9FF`, soit (10^9-1) nanosecondes.

<!-- Source EN PDF p.6, unit 29 -->

Mode de basculement binaire : dans ce mode, le champ des nanosecondes inverse et incrémente le champ après `0x7FFF_FFFF`, avec une précision d'environ 0.466 ns par bit.

<!-- Source EN PDF p.6, unit 30 -->

L'heure du système est mise à jour en définissant le bit `TSUPDT`, ce qui nécessite (en ajoutant ou en soustrayant) la valeur spécifiée dans les registres `MAC_System_Time_Seconds_Update` et `MAC_System_Time_Nanoseconds_Update` avant le réglage.

<!-- Source EN PDF p.6, unit 31 -->

Si seule l'heure du système est mise à jour, cette méthode entraîne une erreur de gigue relativement importante, c'est pourquoi une méthode plus précise de mise à jour de l'heure est fournie.

<!-- Source EN PDF p.7, unit 32 -->

![Registres d'accumulateur et d'accroissement du temps-système GMAC](/docs/rockchip-gmac-ptp1588/assets/en-p07-figure1.webp)

*Accumulateur de temps système GMAC et registres d'incrémentation — PDF anglais, p.7.*

<!-- Source EN PDF p.7, unit 33 -->

Comme le montre la figure ci-dessus, dans la méthode de correction du temps du système de GMAC PTP1588, le décalage ou la dérive de fréquence de l'horloge (`clk_ptp_ref`) par rapport à l'horloge principale (définie dans IEEE 1588-2002) est corrigé sur une période de temps. Cela permet de maintenir le temps linéaire et n'entraîne pas de changements radicaux (ou de gros décalages) dans le temps de référence entre les intervalles de synchronisation PTP. Dans cette méthode, l'accumulateur ajoute le contenu du registre d'additif, comme le montre la figure ci-dessus, et la charge arithmétique générée par l'accumulateur sert d'impulsion pour augmenter le compteur de temps du système. L'accumulateur est un registre 32 bits qui agit comme un multiplicateur de fréquence ou un diviseur de haute précision.

<!-- Source EN PDF p.7, unit 34 -->

Généralement, une valeur d'ajout par défaut est définie ici, par exemple, définie sur `0x80000000`, de sorte qu'après tous les deux cycles d'horloge `clk_ptp_ref`, l'accumulateur 32 bits débordera ; sur la figure, on peut voir que si l'accumulateur déborde, le registre sous-seconde augmentera d'une unité de configuration du registre `incr_sub_sec`, s'il s'agit d'une horloge 100M, ici la valeur du registre `MAC_Sub_Second_Increment` doit être réglée à deux fois le cycle d'horloge : `0x14` ; bien sûr, c'est pour le mode numérique, si c'est le mode binaire, une transformation est nécessaire. En mode numérique, lorsqu'elle atteint `0x3B9A_C9FF`, la valeur du deuxième registre correspondante augmente de 1, indiquant que le temps s'est accumulé de 1 s ; s'il s'agit d'un mode binaire, lorsqu'il atteint `0x7FFF_FFFF`, la valeur du deuxième registre augmente de 1.

<!-- Source EN PDF p.8, unit 35 -->

Lors de la synchronisation PTP1588, à chaque cycle d'horloge `clk_ptp_ref`, la valeur du registre addend est ajoutée à l'accumulateur et en modifiant la valeur du registre addend, l'accumulation de Sub-seconde est affectée, ce qui peut simplement être considéré comme modifiant l'horloge ptp, affectant finalement le changement dans le temps du système; le logiciel doit calculer la dérive de fréquence selon le message de synchronisation et mettre à jour le registre addend en conséquence.

<!-- Source EN PDF p.8, unit 36 -->

### 1.5 Acquisition d'un timbre GMAC PTP1588 {#15-gmac-ptp1588-timestamp-acquisition}

<!-- Source EN PDF p.8, unit 37 -->

Du point de vue du processus de transmission et de réception des messages du mécanisme de réponse de retard PTP1588, il est crucial d'obtenir l'heure précise où les messages sont envoyés et reçus sur la carte réseau; dans la mise en œuvre matérielle, GMAC enregistre les données du système timestamp du moment de l'envoi et de la réception à la mémoire spécifiée lors de l'envoi et de la réception des paquets réseau, et cette mémoire spécifiée est le descripteur de transmission et de réception correspondant à ses paquets de données, comme le descripteur tx suivant:

<!-- Source EN PDF p.8, unit 38 -->

![La disposition des timestamps de descripteur TX](/docs/rockchip-gmac-ptp1588/assets/en-p08-figure1.webp)

*Mise en page de l'horodatage du descripteur TX — PDF anglais, p.8.*

| Mot descripteur | Morceaux | Signification |
| --- | --- | --- |
| TDES0 | 31:0 | Horodatage bas |
| TDES1 | 31:0 | Horodatage élevé |
| TDES2 | 31:0 | Réservé |
| TDES3 | 31 | OWN |
| TDES3 | 30:0 | Statut[30:0] |

<!-- Source EN PDF p.8, unit 39 -->

Extrait de code :

<!-- Source EN PDF p.8, unit 40 -->

```c
static inline void dwmac4_get_timestamp(void *desc, u32 ats, u64 *ts)
{
    struct dma_desc *p = (struct dma_desc *)desc;
    u64 ns;
    ns = le32_to_cpu(p->des0);
    /* convert high/sec time stamp value to nanosecond */
    ns += le32_to_cpu(p->des1) * 1000000000ULL;
    *ts = ns;
}
```

<!-- Source EN PDF p.8, unit 41 -->

Les types de messages pour lesquels le matériel enregistre des horodatages lors de la réception et de la transmission doivent être définis dans le registre `MAC_Timestamp_Control`.

<!-- Source EN PDF p.9, unit 42 -->

## 2. Essais PTP1588 {#2-ptp1588-testing}

<!-- Source EN PDF p.9, unit 43 -->

Vérifiez si les horodatages matériels sont pris en charge à l'aide d'ethtool ; pour la prise en charge de l'horodatage matériel, la liste des paramètres doit inclure :

<!-- Source EN PDF p.9, unit 44 -->

- `SOF_TIMESTAMPING_RAW_HARDWARE`

<!-- Source EN PDF p.9, unit 45 -->

- `SOF_TIMESTAMPING_TX_HARDWARE`

<!-- Source EN PDF p.9, unit 46 -->

- `SOF_TIMESTAMPING_RX_HARDWARE`

<!-- Source EN PDF p.9, unit 47 -->

```text
root@linaro-alip:/# ethtool -T eth0
Time stamping parameters for eth0:
Capabilities:
        hardware-transmit (SOF_TIMESTAMPING_TX_HARDWARE)
        software-transmit (SOF_TIMESTAMPING_TX_SOFTWARE)
        hardware-receive (SOF_TIMESTAMPING_RX_HARDWARE)
        software-receive (SOF_TIMESTAMPING_RX_SOFTWARE)
        software-system-clock (SOF_TIMESTAMPING_SOFTWARE)
        hardware-raw-clock (SOF_TIMESTAMPING_RAW_HARDWARE)
PTP Hardware Clock: 0
Hardware Transmit Timestamp Modes:
        off
        on
Hardware Receive Filter Modes:
        none
        all
        ptpv1-l4-event
        ptpv1-l4-sync
        ptpv1-l4-delay-req
        ptpv2-l4-event
        ptpv2-l4-sync
        ptpv2-l4-delay-req
        ptpv2-event
        ptpv2-sync
```

<!-- Source EN PDF p.9, unit 48 -->

Les logiciels de test courants incluent ptp4l, phy2sys fournis par Linuxptp et ptp4l synchronise l'horloge matérielle PTP avec l'horloge principale via des horodatages matériels ou synchronise l'horloge système avec l'horloge principale via des horodatages logiciels ; phc2sys réalise la synchronisation entre l'horloge système et l'horloge matérielle de la carte réseau (uniquement en mode horodatage matériel) ; d'autres logiciels de test incluent ptpd2, etc.

<!-- Source EN PDF p.9, unit 49 -->

### 2.1 Test ptp4l {#21-ptp4l-testing}

<!-- Source EN PDF p.9, unit 50 -->

Esclave :

<!-- Source EN PDF p.9, unit 51 -->

```text
ptp4l -i eth0 -m -H -s
```

<!-- Source EN PDF p.9, unit 52 -->

Maître :

<!-- Source EN PDF p.10, unit 53 -->

```text
ptp4l -i eth0 -m -H
```

<!-- Source EN PDF p.10, unit 54 -->

```text
ptp4l[420.071]: selected /dev/ptp0 as PTP clock
ptp4l[420.077]: port 1 (eth0): new foreign master 54e1ad.fffe.dfa454-1
ptp4l[424.077]: selected best master clock 54e1ad.fffe.dfa454
ptp4l[424.078]: port 1 (eth0): LISTENING to UNCALIBRATED on RS_SLAVE
ptp4l[425.084]: master offset -1466 s2 freq -20216 path delay 13117
ptp4l[425.084]: port 1 (eth0): UNCALIBRATED to SLAVE on MASTER_CLOCK_SELECTED
ptp4l[426.084]: master offset -6 s2 freq -19196 path delay 13117
ptp4l[427.085]: master offset 491 s2 freq -18701 path delay 13020
ptp4l[428.084]: master offset 330 s2 freq -18714 path delay 13026
ptp4l[429.084]: master offset 365 s2 freq -18580 path delay 13041
ptp4l[430.084]: master offset 116 s2 freq -18720 path delay 13050
ptp4l[431.084]: master offset 30 s2 freq -18771 path delay 13041
ptp4l[432.084]: master offset 24 s2 freq -18768 path delay 13032
ptp4l[433.084]: master offset 29 s2 freq -18756 path delay 13032
ptp4l[434.084]: master offset 39 s2 freq -18737 path delay 13032
ptp4l[435.084]: master offset -71 s2 freq -18836 path delay 13032
ptp4l[437.085]: master offset 201 s2 freq -18585 path delay 13015
ptp4l[438.085]: master offset -70 s2 freq -18796 path delay 13021
ptp4l[439.085]: master offset -30 s2 freq -18777 path delay 13041
ptp4l[440.085]: master offset 29 s2 freq -18727 path delay 13032
ptp4l[441.085]: master offset -41 s2 freq -18788 path delay 13037
ptp4l[442.085]: master offset -61 s2 freq -18820 path delay 13037
ptp4l[443.085]: master offset 54 s2 freq -18723 path delay 13007
ptp4l[444.085]: master offset -31 s2 freq -18792 path delay 13007
ptp4l[445.085]: master offset -6 s2 freq -18777 path delay 13007
ptp4l[446.085]: master offset 61 s2 freq -18711 path delay 13045
ptp4l[447.085]: master offset -89 s2 freq -18843 path delay 13045
ptp4l[448.085]: master offset 41 s2 freq -18740 path delay 13030
ptp4l[449.085]: master offset -4 s2 freq -18772 path delay 13030
ptp4l[450.085]: master offset -47 s2 freq -18817 path delay 13023
ptp4l[451.085]: master offset 5 s2 freq -18779 path delay 13026
ptp4l[452.085]: master offset 55 s2 freq -18727 path delay 13026
ptp4l[453.085]: master offset 93 s2 freq -18673 path delay 13023
ptp4l[454.085]: master offset -57 s2 freq -18795 path delay 13023
ptp4l[455.086]: master offset -32 s2 freq -18787 path delay 13023
ptp4l[456.085]: master offset 33 s2 freq -18732 path delay 13023
ptp4l[457.086]: master offset -26 s2 freq -18781 path delay 13037
ptp4l[458.086]: master offset -55 s2 freq -18817 path delay 13026
ptp4l[459.086]: master offset -5 s2 freq -18784 path delay 13026
ptp4l[460.086]: master offset -33 s2 freq -18813 path delay 13024
```

<!-- Source EN PDF p.10, unit 55 -->

Le décalage maître indique la différence de temps entre les points de terminaison maître et esclave, l'unité étant la nanoseconde (ns). s0 , s1 , s2 représentent différents états du protocole 1588, où s0 signifie non verrouillé, s1 signifie synchronisation et s2 signifie verrouillé. freq désigne l'ajustement de la fréquence de l'horloge en parties par milliard (ppb), et le délai de chemin représente le retard anticipé du message de synchronisation envoyé par l'horloge maître en nanosecondes, qui peut être mesuré via la méthode E2E ou P2P, E2E étant la valeur par défaut.

<!-- Source EN PDF p.11, unit 56 -->

### 2.2 Synchroniser les horloges système {#22-synchronize-system-clocks}

<!-- Source EN PDF p.11, unit 57 -->

Synchronisez l'horloge de la carte réseau avec le système d'exploitation :

<!-- Source EN PDF p.11, unit 58 -->

Horloge maîtresse

<!-- Source EN PDF p.11, unit 59 -->

```text
sudo phc2sys -m -s CLOCK_REALTIME -c end0 -w &
sudo ptp4l -i end0 -m -H
```

<!-- Source EN PDF p.11, unit 60 -->

Horloge esclave

<!-- Source EN PDF p.11, unit 61 -->

```text
phc2sys -m -s eth0 -c CLOCK_REALTIME -w --step_threshold=1 &
ptp4l -i eth0 -m -H -s
```

<!-- Source EN PDF p.11, unit 62 -->

Temps sur les deux cartes avant synchronisation :

<!-- Source EN PDF p.11, unit 63 -->

```text
root@linaro-alip:/# date
July 8, 2024, Monday, 19:48:25 CST
root@buildroot:/# date
Thu Jan 1 00:14:02 UTC 1970
```

<!-- Source EN PDF p.11, unit 64 -->

Heure sur les deux cartes après synchronisation (l'heure normale de Chine CST est exactement 8 fuseaux horaires derrière le temps universel coordonné UTC) : la formulation source « derrière » est en conflit avec l'exemple ci-dessous ; ceci est retenu comme problème source, et non corrigé silencieusement.

<!-- Source EN PDF p.11, unit 65 -->

```text
root@linaro-alip:/# date
July 8, 2024, Monday, 19:51:52 CST
root@buildroot:/# date
Mon Jul 8 11:51:52 UTC 2024
```

<!-- Source EN PDF p.11, unit 66 -->

### 2.3 Essais gPTP {#23-gptp-testing}

<!-- Source EN PDF p.11, unit 67 -->

gPTP, abréviation du protocole de temps précis général, est un dérivé du protocole PTP, également connu sous le nom de 802.1AS. Le but de gPTP est de s'assurer que tous les nœuds d'un réseau local sont parfaitement synchronisés dans le temps. Le protocole gPTP est basé sur la propagation de couches L2, qui détermine une caractéristique qu'il ne peut propager qu'au sein d'un réseau local.

<!-- Source EN PDF p.11, unit 68 -->

Esclave :

<!-- Source EN PDF p.11, unit 69 -->

```text
ptp4l -i eth0 -m -H -f ./gPTP.cfg --step_threshold=1 -s
```

<!-- Source EN PDF p.11, unit 70 -->

Maître :

<!-- Source EN PDF p.11, unit 71 -->

```text
ptp4l -i end0 -m -H -f ./gPTP.cfg --step_threshold=1
```

<!-- Source EN PDF p.12, unit 73 -->

```text
ptp4l[196.636]: selected /dev/ptp0 as PTP clock -f gPTP.cfg --step_threshold=1 -s
ptp4l[196.670]: port 1 (eth0): INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[196.671]: port 0 (/var/run/ptp4l): INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[196.671]: port 0 (/var/run/ptp4lro): INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[200.262]: port 1 (eth0): new foreign master 9ae370.fffe.1cb4e0-1
ptp4l[200.547]: selected local clock 568583.fffe.b70879 as best master
ptp4l[202.262]: selected best master clock 9ae370.fffe.1cb4e0
ptp4l[202.262]: port 1 (eth0): LISTENING to UNCALIBRATED on RS_SLAVE
ptp4l[202.942]: port 1 (eth0): UNCALIBRATED to SLAVE on MASTER_CLOCK_SELECTED
ptp4l[203.568]: rms 853264659523145600 max 1706529319046291712 freq -4554 +/- 1736 delay 15780 +/- 0
ptp4l[204.570]: rms 305 max 360 freq -5595 +/- 53 delay 15780 +/- 0
ptp4l[205.571]: rms 205 max 290 freq -5713 +/- 37 delay 15770 +/- 0
ptp4l[206.573]: rms 53 max 129 freq -5592 +/- 58 delay 15769 +/- 0
ptp4l[207.574]: rms 46 max 85 freq -5572 +/- 63 delay 15765 +/- 0
ptp4l[208.576]: rms 62 max 115 freq -5510 +/- 73 delay 15765 +/- 0
ptp4l[209.577]: rms 52 max 95 freq -5502 +/- 66 delay 15765 +/- 0
ptp4l[210.579]: rms 49 max 75 freq -5545 +/- 66 delay 15765 +/- 0
ptp4l[211.580]: rms 56 max 115 freq -5506 +/- 75 delay 15765 +/- 0
ptp4l[212.582]: rms 42 max 65 freq -5552 +/- 53 delay 15765 +/- 0
ptp4l[213.584]: rms 53 max 114 freq -5553 +/- 72 delay 15774 +/- 0
ptp4l[214.585]: rms 51 max 106 freq -5513 +/- 66 delay 15774 +/- 0
ptp4l[215.587]: rms 59 max 74 freq -5552 +/- 81 delay 15774 +/- 0
ptp4l[216.588]: rms 57 max 96 freq -5503 +/- 71 delay 15764 +/- 0
ptp4l[217.590]: rms 50 max 99 freq -5566 +/- 62 delay 15779 +/- 0
ptp4l[218.591]: rms 68 max 101 freq -5538 +/- 93 delay 15779 +/- 0
ptp4l[219.593]: rms 66 max 106 freq -5538 +/- 91 delay 15774 +/- 0
ptp4l[220.595]: rms 56 max 106 freq -5551 +/- 78 delay 15774 +/- 0
ptp4l[221.596]: rms 55 max 84 freq -5575 +/- 72 delay 15784 +/- 0
ptp4l[222.598]: rms 36 max 71 freq -5539 +/- 47 delay 15789 +/- 0
ptp4l[223.599]: rms 53 max 76 freq -5561 +/- 74 delay 15784 +/- 0
ptp4l[224.601]: rms 65 max 116 freq -5533 +/- 87 delay 15784 +/- 0
ptp4l[225.602]: rms 64 max 136 freq -5577 +/- 86 delay 15784 +/- 0
ptp4l[226.604]: rms 66 max 136 freq -5538 +/- 88 delay 15784 +/- 0
ptp4l[227.606]: rms 46 max 61 freq -5553 +/- 63 delay 15779 +/- 0
ptp4l[228.607]: rms 58 max 139 freq -5547 +/- 80 delay 15779 +/- 0
ptp4l[229.609]: rms 42 max 61 freq -5553 +/- 58 delay 15779 +/- 0
```

<!-- Source EN PDF p.12, unit 74 -->

L'affichage quadratique moyen (RMS) du décalage est utilisé ici pour une représentation plus fluide.

<!-- Source EN PDF p.12, unit 75 -->

## 3. PPS {#3-pps}

<!-- Source EN PDF p.12, unit 76 -->

### 3.1 SPA fixe {#31-fixed-pps}

<!-- Source EN PDF p.12, unit 77 -->

PPS : impulsion par seconde ; Par défaut, GMAC fonctionne dans un mode de sortie d'impulsion par seconde fixe, indiquant un intervalle de 1 seconde. La fréquence de sortie PPS peut être modifiée en définissant le champ `PPSCTRL0` dans le registre `MAC_PPS_Control`. Dans ce mode, tant que l'iomux est correctement configuré, le signal de sortie d'impulsion PPS peut être testé. La valeur par défaut de `PPSCTRL` est 0000, le PPS produisant une impulsion par seconde et la largeur d'impulsion étant d'un cycle `clk_ptp_ref`.

<!-- Source EN PDF p.13, unit 79 -->

![Capture de l'oscilloscope source du jitter résiduel de la PPS](/docs/rockchip-gmac-ptp1588/assets/en-p13-figure1.webp)

*Capture par oscilloscope source de la gigue résiduelle PPS — PDF anglais, p.13.*

<!-- Source EN PDF p.13, unit 80 -->

À partir du diagramme ci-dessus, on peut observer qu'après la synchronisation via PTP1588, le signal PPS émis par deux appareils, comme on le voit sur un oscilloscope après une période de temps, présente un temps de résidus de jitter qui est essentiellement compatible avec les résultats de décalage de temps master testés par ptp4l.

<!-- Source EN PDF p.13, unit 81 -->

### 3.2 Mode binaire vs. Mode numérique {#32-binary-mode-vs-digital-mode}

<!-- Source EN PDF p.13, unit 82 -->

Les sections précédentes ont expliqué qu'il existe des différences dans les mises à jour de l'heure système dans ces deux modes, et pour la sortie PPS, la fréquence et le rapport cyclique diffèrent entre ces modes : Pour d'autres valeurs de `PPSCTRL`, la sortie PPS générera des horloges avec les fréquences suivantes :

<!-- Source EN PDF p.13, unit 83 -->

| PPSCTRL | Mode de roulement binaire | Mode de survol numérique |
| --- | --- | --- |
| 0001 | 2 Hz | 1 Hz |
| 0010 | 4 Hz | 2 Hz |
| 0011 | 8 Hz | 4 Hz |
| 0100 | 16 Hz | 8 Hz |
| ... | ... | ... |
| 1111 | 32,768 kHz | 16,384 kHz |

<!-- Source EN PDF p.14, unit 89 -->

En mode flip binaire, la sortie PPS (`ptp_pps_o`) a un rapport cyclique de 50 % à ces fréquences.

<!-- Source EN PDF p.14, unit 90 -->

En mode flip numérique, la fréquence de sortie du PPS est une moyenne. La fréquence réelle de l'horloge varie et est synchronisée chaque seconde. Par exemple:

<!-- Source EN PDF p.14, unit 91 -->

Lorsque `PPSCTRL` = 0001, la période basse PPS (1 Hz) est de 537 millisecondes et la période haute est de 463 millisecondes.

<!-- Source EN PDF p.14, unit 92 -->

Lorsque `PPSCTRL` = 0010, PPS (2 Hz) est la séquence suivante : une horloge avec un rapport cyclique de 50 % et une période de 537 millisecondes, la seconde horloge a une période de 463 millisecondes (268 millisecondes basse, 195 millisecondes haute).

<!-- Source EN PDF p.14, unit 93 -->

Lorsque `PPSCTRL` = 0011, PPS (4 Hz) est la séquence suivante : trois horloges avec un rapport cyclique de 50 % et une période de 268 millisecondes, la quatrième horloge a une période de 195 millisecondes (134 millisecondes en bas, 61 millisecondes en haut).

<!-- Source EN PDF p.14, unit 94 -->

Par conséquent, en mode numérique, la période de sortie PPS n’est pas uniforme ; si une sortie à période uniforme est requise, elle doit être configurée en mode binaire.

<!-- Source EN PDF p.14, unit 95 -->

Il est à noter que lorsque `PPSCTRL` >= 1, le signal PPS part ici d'un niveau bas, ce qui signifie qu'il est aligné sur le front descendant :

<!-- Source EN PDF p.14, unit 96 -->

![Forme d'onde source montrant un alignement de la PPS à la fin](/docs/rockchip-gmac-ptp1588/assets/en-p14-figure1.webp)

*Forme d'onde source montrant l'alignement du front descendant PPS — PDF anglais, p.14.*

<!-- Source EN PDF p.15, unit 97 -->

### 3.3 PPS flexible {#33-flex-pps}

<!-- Source EN PDF p.15, unit 98 -->

Comparé au PPS fixe qui génère des impulsions à des secondes fixes, le PPS flexible est plus flexible avec des options de sortie comprenant l'heure de démarrage, le rapport cyclique, la fréquence, etc.

<!-- Source EN PDF p.15, unit 99 -->

Activer PPS :

<!-- Source EN PDF p.15, unit 100 -->

```text
echo "0 0 0 1 1" > /sys/class/ptp/ptp0/period
```

<!-- Source EN PDF p.15, unit 101 -->

Alternativement, vous pouvez définir l'heure de début du PPS, par exemple, sur 100 s :

<!-- Source EN PDF p.15, unit 102 -->

```text
echo "0 100 0 1 1" > /sys/class/ptp/ptp0/period
```

<!-- Source EN PDF p.15, unit 103 -->

Après avoir synchronisé l'heure sur deux appareils, commencez à exécuter PPS

<!-- Source EN PDF p.15, unit 104 -->

Exécutez ptp4l en arrière-plan :

<!-- Source EN PDF p.15, unit 105 -->

```text
ptp4l -i eth0 -m -H &
ptp4l -i eth0 -m -H -s &
```

<!-- Source EN PDF p.15, unit 106 -->

Acceptez de démarrer PPS au même moment, par exemple à 200 s, et saisissez respectivement sur les deux machines :

<!-- Source EN PDF p.15, unit 107 -->

```text
echo "0 200 0 1 1" > /sys/class/ptp/ptp0/period
```

<!-- Source EN PDF p.15, unit 108 -->

Les signaux PPS des deux appareils sont émis vers le même oscilloscope, et lorsque le temps du système GMAC est égal à 200 s, les signaux PPS seront émis simultanément. Le temps de gigue mesuré entre les deux est de l'ordre de cent ns, ce qui est cohérent avec les données de test de ptp4l.

<!-- Source EN PDF p.15, unit 109 -->

### 3.4 Puces prenant en charge PPS {#34-chips-supporting-pps}

<!-- Source EN PDF p.15, unit 110 -->

Actuellement, parmi les puces qui prennent en charge PTP1588, toutes sauf RK3568 et RV1126 prennent en charge la fonction PPS.

<!-- Source EN PDF p.15, unit 111 -->

## 4. Fonctionnalité PTP1588 sous RT-Thread {#4-ptp1588-functionality-under-rt-thread}

<!-- Source EN PDF p.15, unit 112 -->

En plus de Linux, la fonctionnalité PTP1588 peut également être prise en charge sous RT-Thread, par exemple, la puce RK2118 utilise RT-Thread.

<!-- Source EN PDF p.16, unit 113 -->

## 5. Questions communes {#5-common-issues}

<!-- Source EN PDF p.16, unit 114 -->

### 5.1 Expiration du délai d'émission {#51-tx-timeout}

<!-- Source EN PDF p.16, unit 115 -->

Pour certaines versions de ptp4l qui rencontrent l'erreur "timed out while scrute for tx timestamp", vous pouvez modifier le paramètre tx_timestamp_timeout dans le fichier ptp4l.conf à 400 . Ensuite, spécifiez le fichier de configuration ptp4l.conf modifié en utilisant le drapeau -f, ou configurez-le directement avec la commande :

<!-- Source EN PDF p.16, unit 116 -->

```text
--tx_timestamp_timeout=400
```

<!-- Source EN PDF p.16, unit 117 -->

### 5.2 4.19 Le noyau ne prend pas en charge le mode maître {#52-419-kernel-does-not-support-master-mode}

<!-- Source EN PDF p.16, unit 118 -->

Appliquer le patch :

<!-- Source EN PDF p.16, unit 119 -->

```diff
diff --git a/drivers/net/ethernet/stmicro/stmmac/stmmac_main.c b/drivers/net/ethernet/stmicro/stmmac/stmmac_main.c
index 0511062a9e0d..1e6078a17511 100644
--- a/drivers/net/ethernet/stmicro/stmmac/stmmac_main.c
+++ b/drivers/net/ethernet/stmicro/stmmac/stmmac_main.c
@@ -644,7 +644,8 @@ static int stmmac_hwtstamp_set(struct net_device *dev, struct ifreq *ifr)
 			config.rx_filter = HWTSTAMP_FILTER_PTP_V2_EVENT;
 			ptp_v2 = PTP_TCR_TSVER2ENA;
 			snap_type_sel = PTP_TCR_SNAPTYPSEL_1;
-			ts_event_en = PTP_TCR_TSEVNTENA;
+			if (priv->synopsys_id < DWMAC_CORE_4_10)
+				ts_event_en = PTP_TCR_TSEVNTENA;
 			ptp_over_ipv4_udp = PTP_TCR_TSIPV4ENA;
 			ptp_over_ipv6_udp = PTP_TCR_TSIPV6ENA;
 			ptp_over_ethernet = PTP_TCR_TSIPENA;
```

{% endraw %}
