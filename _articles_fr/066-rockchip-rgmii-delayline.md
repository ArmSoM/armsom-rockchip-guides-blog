---
title: 'Rockchip RGMII Delayline : analyse Windows, rgmii-rxid et intégrité du signal'
description: Procédure complète de ligne de retard RGMII, commandes de bouclage, DTS, stockage du fournisseur, synchronisation de l'oscilloscope et sélection PHY.
translation_key: 066-rockchip-rgmii-delayline
slug: 066-rockchip-rgmii-delayline
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- RGMII
keywords: Ligne à retard ArmSoM Rockchip rockchip rgmii
excerpt: Procédure complète de ligne de retard RGMII, commandes de bouclage, DTS, stockage du fournisseur, synchronisation de l'oscilloscope et sélection PHY.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RGMII Delayline : analyse Windows, rgmii-rxid et intégrité du signal

## Applicabilité d’ArmSoM et portée de la source {#armsom-applicability-and-source-scope}

Plateforme de référence pour l'adaptation des systèmes ArmSoM, basée sur CN/EN V1.2.0. Aucune combinaison de carte, SDK/BSP, noyau ou câblage n'a été validée matériellement ici. La portée des sources ci-dessous ne prétend pas que chaque carte ou noyau ArmSoM prend en charge ces fonctionnalités. Vérifiez le SoC exact, le schéma de la carte, le SDK/BSP, le pilote du noyau et le pinmux. Les commandes, correctifs, journaux et mesures sont des exemples de sources, et non des résultats de tests ArmSoM.

Les chiffres chinois proviennent du PDF chinois ; Les chiffres anglais/russe proviennent du PDF anglais.

| SoC source | Portée du noyau source |
| --- | --- |
| TOUS les chipsets | Toutes les versions |

Rockchip Gigabit Ethernet utilise RGMII. Les lignes de retard TX/RX réglables compensent les différences entre les conceptions matérielles. Ce guide explique trouver une paire appropriée pour les performances Ethernet et améliorer le matériel pour agrandir la fenêtre de ligne de retard valide.

[Notes éditoriales](/docs/rockchip-rgmii-delayline/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source EN PDF p.5, unit 0 -->

## 1. Comment obtenir RGMII ligne de retard {#1-how-to-get-rgmii-delayline}

<!-- Source EN PDF p.5, unit 1 -->

Si votre projet dispose d'un Gigabit Ethernet et utilise l'interface RGMII, tant qu'il existe une différence matérielle, vous devez réinitialiser la configuration de la ligne à retard. Parce que si la valeur de délai configurée ne correspond pas au matériel de votre projet, cela affectera vos performances Gigabit Ethernet et même les fonctions réseau normales.

<!-- Source EN PDF p.5, unit 2 -->

### 1.1 Vérification du code {#11-checking-code}

<!-- Source EN PDF p.5, unit 3 -->

Le code d'implémentation est entièrement dans le fichier drivers/net/ethernet/stmicro/stmmac/dwmac-rk-tool.c , il est donc également plus pratique de le transplanter. Si votre projet ne dispose pas de cette partie du code, veuillez demander un patch sur Redmine, qui a les versions kernel-4.4 et kernel-3.10, les autres après le kernel-4.4 auraient dû le prendre en charge.

<!-- Source EN PDF p.5, unit 4 -->

Patch Kernel-4.4: Rockchip_RGMII_Delayline_Kernel4.4.tar.gz Les performances du noyau-4.4 ont été optimisées, le code patch est généré en fonction du code courant. S'il y a un problème qu'il ne peut pas être compilé, essayez de patcher kernel4.4_stmmac_optimize_output_performances_20191119.zip au début.

<!-- Source EN PDF p.5, unit 5 -->

Patch Kernel-3.10: Rockchip_RGMII_Delayline_Kernel3.10.tar.gz

<!-- Source EN PDF p.5, unit 6 -->

### 1.2 Vérification du nœud {#12-checking-node}

<!-- Source EN PDF p.5, unit 7 -->

Une fois le code de l'étape précédente confirmé et compilé, il générera plusieurs nœuds sysfs. Si elle n'est pas générée, cela signifie qu'il y a un problème avec le patch. En prenant RK3399 comme exemple, vous pouvez voir ces nœuds dans le répertoire /sys/devices/platform/fe300000.ethernet :

<!-- Source EN PDF p.5, unit 8 -->

![Nœuds de sysfs de la ligne de retard RGMII — source FR PDF p.5](/docs/rockchip-rgmii-delayline/assets/en-p05-figure1.webp)

*Nœuds sysfs RGMII delayline — source EN PDF p.5.*

Extrait technique copiable de l'image ; Le texte des bords coupés et les lignes d'analyse graphique ne sont pas devinés. L'image source complète reste ci-dessus.

```text
rk3399_all:/ # ls -l /sys/devices/platform/fe300000.ethernet/
total 0
lrwxrwxrwx 1 root root    0 2013-01-18 20:21 driver -> ../../../bus/platform/drivers/rk_gmac-dwmac
-rw-r--r-- 1 root root 4096 2013-01-18 20:21 driver_override
--w------- 1 root root 4096 2013-01-18 20:21 mac_lb
drwxr-xr-x 3 root root    0 2013-01-18 08:50 mdio_bus
-r--r--r-- 1 root root 4096 2013-01-18 20:21 modalias
drwxr-xr-x 3 root root    0 2013-01-18 08:50 net
lrwxrwxrwx 1 root root    0 2013-01-18 20:21 of_node -> ../../../firmware/devicetree/base/ethernet@fe300000
--w------- 1 root root 4096 2013-01-18 20:21 phy_lb
--w------- 1 root root 4096 2013-01-18 20:21 phy_lb_scan
drwxr-xr-x 2 root root    0 2013-01-18 08:50 power
-rw-r--r-- 1 root root 4096 2013-01-18 20:21 rgmii_delayline
lrwxrwxrwx 1 root root    0 2013-01-18 20:21 subsystem -> ../../../bus/platform
-rw-r--r-- 1 root root 4096 2013-01-18 08:50 uevent
```

<!-- Source EN PDF p.5, unit 9 -->

### 1.3 Utilisation {#13-usage}

<!-- Source EN PDF p.5, unit 10 -->

Notez que si vous utilisez RTL8211E phy , vous devez supprimer le câble réseau avant de tester.

<!-- Source EN PDF p.6, unit 11 -->

#### 1.3.1 Fenêtre de la ligne de délai d'analyse {#131-scanning-delayline-window}

<!-- Source EN PDF p.6, unit 12 -->

Le balayage à travers le nœud phy_lb_scan aura une fenêtre, puis les coordonnées au centre de cette fenêtre, qui doit être scanné avec une vitesse Gigabit de 1000.

<!-- Source EN PDF p.6, unit 13 -->

```text
echo 1000 > phy_lb_scan
```

<!-- Source EN PDF p.6, unit 14 -->

L'axe horizontal représente la ligne de retard dans la direction TX (intervalle de coordonnées `<0x00, 0x7f>`), et l'axe vertical représente la ligne de retard dans la direction RX (la distance de coordonnées est également `<0x00, 0x7f>`). Le "O" indique que les coordonnées du point peuvent être OK, et tous les autres espaces vides indiquent une faille de boucle. Prendre RK3399 comme exemple, à travers la commande Gigabit scan, jeter des lignes ou des colonnes avec des espaces vides entre, vous pouvez obtenir une fenêtre rectangulaire, et obtenir les coordonnées du point central. Les coordonnées RX de l'axe vertical ont été imprimées, et les coordonnées de l'axe horizontal ne sont pas imprimées en raison de la largeur de l'écran. Il n'est pas affiché, vous devez le trouver manuellement, à partir de RX(0xXX): de:.

<!-- Source EN PDF p.6, unit 15 -->

![Fenêtre de balayage de retour en boucle TX/RX — source FR PDF p.6](/docs/rockchip-rgmii-delayline/assets/en-p06-figure1.webp)

*Fenêtre d'analyse de bouclage TX/RX — source EN PDF p.6.*

<!-- Source EN PDF p.6, unit 16 -->

Et le point central des coordonnées sera imprimé après la fenêtre de numérisation :

<!-- Source EN PDF p.6, unit 17 -->

![Coordonnées du centre de balayage de ligne de retard — source FR PDF p.6](/docs/rockchip-rgmii-delayline/assets/en-p06-figure2.webp)

*Coordonnées du centre du scan Delayline — source EN PDF p.6.*

Extrait technique copiable de l'image ; Le texte des bords coupés et les lignes d'analyse graphique ne sont pas devinés. L'image source complète reste ci-dessus.

```text
[42055.560261] RX(0x7d):
[42055.711729] RX(0x7e):
[42055.857406] RX(0x7f):
[42056.002810]
[42056.002810] Find suitable tx_delay = 0x2e, rx_delay = 0x0f
```

<!-- Source EN PDF p.6, unit 18 -->

Le signal matériel de la carte RK3399 testée sur cette image n'est pas très bon, donc la fenêtre n'est pas très grande. De même, RGMII 100M peut également obtenir une fenêtre. Echo 100 > phy_lb_scan peut voir que la fenêtre 100M est très grande, occupant presque toutes les coordonnées, parce que 100M n'est pas aussi exigeant que Gigabit sur le signal.

<!-- Source EN PDF p.7, unit 19 -->

#### 1.3.2 Test du résultat numérisé {#132-testing-scanned-result}

<!-- Source EN PDF p.7, unit 20 -->

Ensuite, configurer la valeur numérisée au nœud rgmii_delayline par la commande, puis vérifier si la transmission de données TX/RX sous cette configuration est normale par le test de nœud phy_lb, au moins ce test doit passer d'abord.

<!-- Source EN PDF p.7, unit 21 -->

```text
echo (tx delayline) (rx delayline) > rgmii_delayline
cat rgmii_delayline
echo 1000 > phy_lb
```

<!-- Source EN PDF p.7, unit 22 -->

![Ligne de retard configurée et résultat de boucle PHY — source FR PDF p.7](/docs/rockchip-rgmii-delayline/assets/en-p07-figure1.webp)

*Ligne de retard configurée et résultat du bouclage PHY — source EN PDF p.7.*

Extrait technique copiable de l'image ; Le texte des bords coupés et les lignes d'analyse graphique ne sont pas devinés. L'image source complète reste ci-dessus.

```text
[42265.031754] Set rgmii delayline tx: 0x2e, rx: 0xf
rk3399_all:/sys/devices/platform/fe300000.ethernet # cat rgmii_delayline
tx delayline: 0x2e, rx delayline: 0xf
rk3399_all:/sys/devices/platform/fe300000.ethernet # echo 1000 > phy_lb
[42270.042819] PHY loopback speed set to 1000
[42270.738739] PHY loopback: PASS
```

<!-- Source EN PDF p.7, unit 23 -->

Après la réussite des tests, remplissez la ligne de retard en dts respectivement : tx_delay = `<0x2e>`; et rx_delay = `<0x0f>`; , re-brûlez le firmware, puis continuez à tester le test de performance ping ou iperf, généralement tester à cette étape sera suffisant.

<!-- Source EN PDF p.7, unit 24 -->

```text
&gmac {
        phy-supply = <&vcc_lan>;
        clock_in_out = "output";
        assigned-clocks = <&cru SCLK_MAC>, <&cru SCLK_RMII_SRC>;
        assigned-clock-parents = <&cru PLL_NPLL>, <&cru SCLK_MAC>;
        assigned-clock-rates = <0>, <125000000>;
        phy-mode = "rgmii";
        pinctrl-names = "default";
        pinctrl-0 = <&rgmii_pins>;
        snps,reset-gpio = <&gpio3 RK_PB7 GPIO_ACTIVE_LOW>;
        snps,reset-active-low;
        snps,reset-delays-us = <0 10000 50000>;
        tx_delay = <0x2e>;
        rx_delay = <0x0f>;
        status = "okay";
};
```

<!-- Source EN PDF p.7, unit 25 -->

#### 1.3.3 Analyse automatique {#133-auto-scanning}

<!-- Source EN PDF p.7, unit 26 -->

Si un jeu de valeurs de diligeline ne peut pas être adapté à tout le matériel, la raison peut être un mauvais matériel et une petite fenêtre avec une faible redondance; vous pouvez activer la fonction de numérisation automatique et ouvrir CONFIG_DWMAC_RK_AUTO_DELAYLINE sur menuconfig. Il convient de noter ici que si le problème de la petite fenêtre n'est pas résolu, l'ouverture de cette macro ne résoudra pas complètement le problème. D'une manière générale, il n'est pas nécessaire d'ouvrir cette macro.

<!-- Source EN PDF p.7, unit 27 -->

```text
Device Drivers →
    Network device support →
        Ethernet driver support →
            [*] Auto search rgmii delayline
```

<!-- Source EN PDF p.8, unit 28 -->

Cette fonction effectuera une détection uniquement au premier démarrage et stockera la valeur de la ligne de retard dans le stockage du fournisseur après la détection. Chaque démarrage suivant obtiendra directement la valeur du stockage du fournisseur et remplacera la configuration dts. Ce n'est qu'une fois le stockage du fournisseur effacé que l'opération sera effectuée une fois après le prochain démarrage.

<!-- Source EN PDF p.8, unit 29 -->

Impression du journal pour le premier démarrage :

<!-- Source EN PDF p.8, unit 30 -->

```text
[ 23.532138] Find suitable tx_delay = 0x2f, rx_delay = 0x10
```

<!-- Source EN PDF p.8, unit 31 -->

Impression du journal pour un démarrage ultérieur :

<!-- Source EN PDF p.8, unit 32 -->

```text
[ 23.092358] damac rk read rgmii dl from vendor tx: 0x2f, rx: 0x10
```

<!-- Source EN PDF p.8, unit 33 -->

### 1.4 mode rgmii-rxid {#14-rgmii-rxid-mode}

<!-- Source EN PDF p.8, unit 34 -->

Lorsque le matériel permet le retard RX du PHY, comme RTL8211F :

<!-- Source EN PDF p.8, unit 35 -->

![Sélection interne de retard RX/TX PHY — source FR PDF p.8](/docs/rockchip-rgmii-delayline/assets/en-p08-figure1.webp)

*Sélection du délai RX/TX interne PHY — source EN PDF p.8.*

<!-- Source EN PDF p.8, unit 36 -->

Il faut désactiver le délai RX du GMAC, et le mode de configuration dts devient "rgmii-rxid", par exemple :

<!-- Source EN PDF p.8, unit 37 -->

```text
&gmac0 {
    /* Use rgmii-rxid mode to disable rx delay inside Soc */
    phy-mode = "rgmii-rxid";
    clock_in_out = "output";
    ......
}；
```

<!-- Source EN PDF p.8, unit 38 -->

Parcourez la méthode ci-dessus pour obtenir :

<!-- Source EN PDF p.8, unit 39 -->

![Scannage TX seulement en mode rgmii-rxid — source FR PDF p.8](/docs/rockchip-rgmii-delayline/assets/en-p08-figure2.webp)

*Scan TX uniquement en mode rgmii-rxid — source EN PDF p.8.*

Extrait technique copiable de l'image ; Le texte des bords coupés et les lignes d'analyse graphique ne sont pas devinés. L'image source complète reste ci-dessus.

```text
# echo 1000 > phy_lb_scan
[ 429.089639] Delayline scan speed set to 1000
[ 429.560194] dwmac4: Master AXI performs any burst length
[ 429.859831] Find available tx_delay = 0x43, rx_delay = disable
[ 430.104205] dwmac4: Master AXI performs any burst length
[ 430.104254] rk_gmac-dwmac fe1b0000.ethernet eth1: No Safety Features support found
[ 430.104282] rk_gmac-dwmac fe1b0000.ethernet eth1: IEEE 1588-2008 Advanced Timestamp supported
[ 430.104718] rk_gmac-dwmac fe1b0000.ethernet eth1: registered PTP clock
[ 430.104758] rk_gmac-dwmac fe1b0000.ethernet eth1: configuring for phy/rgmii-rxid link mode
```

<!-- Source EN PDF p.8, unit 40 -->

Pour l'instant, le délai RX étant corrigé par le matériel PHY, généralement 2ns, le délai RX ne sera pas scanné. Après le délai TX est scanné, le délai le plus approprié sera obtenu. Remplissez la propriété "tx_delay" dans le noeud gmac dts, et commentez pour désactiver rx_delay.

<!-- Source EN PDF p.9, unit 41 -->

```text
&gmac0 {
    /* Use rgmii-rxid mode to disable rx delay inside Soc */
    phy-mode = "rgmii-rxid";
    clock_in_out = "output";
    ......
    tx_delay = <0x43>;
    /* rx_delay = <0x42>; */
    phy-handle = <&rgmii_phy>;
    status = "okay";
}；
```

<!-- Source EN PDF p.9, unit 42 -->

## 2. Vérification des lièvres {#2-hareware-checking}

<!-- Source EN PDF p.9, unit 43 -->

### 2.1 Spécificités du timing du test RGMII {#21-test-rgmii-timing-specifics}

<!-- Source EN PDF p.9, unit 44 -->

Selon le dernier protocole RGMII, vous devez respecter les exigences de timing suivantes. Veuillez tester la conformité de votre carte. Si vous n'y connaissez rien en test ou n'avez pas d'oscilloscope pour tester, merci de faire une demande sur Redmine.

<!-- Source EN PDF p.9, unit 45 -->

![Exigences et notes relatives au calendrier de la MRII — source FR PDF p.9](/docs/rockchip-rgmii-delayline/assets/en-p09-figure1.webp)

*Exigences et notes de timing RGMII — source EN PDF p.9.*

| Symbole | Paramètre | Min. | Typique | Max. | Unités |
| --- | --- | --- | --- | --- | --- |
| TskewT | Désalignement de sortie données-horloge au niveau de l'émetteur, note 1 | -500 | 0 | 500 | ps |
| TskewR | Désalignement d'entrée données-horloge au niveau du récepteur, note 1 | 1 | 1.8 | 2.6 | ns |
| TsetupT | Configuration de sortie données vers horloge au niveau de l'émetteur, retard intégré, note 4 | 1.2 | 2.0 |  | ns |
| TholdT | Maintien de la sortie horloge-données sur l'émetteur, retard intégré, note 4 | 1.2 | 2.0 |  | ns |
| TsetupR | Configuration d'entrée données-horloge au niveau du récepteur, retard intégré, note 4 | 1.0 | 2.0 |  | ns |
| TholdR | Configuration de l'entrée données vers horloge au niveau du récepteur, retard intégré, note 4 (configuration des répétitions de la source) | 1.0 | 2.0 |  | ns |
| Tcyc | Durée du cycle d'horloge, note 2 | 7.2 | 8 | 8.8 | ns |
| Duty_G | Cycle de service Gigabit, note 3 | 45 | 50 | 55 | % |
| Duty_T | Cycle de service 10/100T, note 3 | 40 | 50 | 60 | % |
| Tr/Tf | Temps de montée/descente (20 à 80 %) |  |  | .75 | ns |

Remarque 1 : Avant RGMII 2.0, le routage PCB doit ajouter plus de 1.5 ns et moins de 2.0 ns de retard à l'horloge correspondante. Pour 10/100, le maximum n’est pas précisé.

Remarque 2 : à 10 Mbps et 100 Mbps, Tcyc évolue respectivement à 400 ns ±40 ns et 40 ns ±4 ns.

Remarque 3 : Le cycle de service peut s'étirer/réduire lors des changements de vitesse ou de la transition vers le domaine d'horloge des paquets reçus, à condition que le minimum soit respecté et que l'étirement ne dure pas plus de trois Tcyc de la vitesse inférieure.

Remarque 4 : TsetupT/TholdT permet un retard TXC/RXC interne dans l'émetteur, appelé RGMII-ID. Les appareils peuvent éventuellement l’activer/désactiver tout en restant conformes. La description du paramètre TholdR répète Setup dans l'image ; il n’est pas réécrit silencieusement.

<!-- Source EN PDF p.9, unit 46 -->

Par exemple, pour confirmer la qualité du signal CLK à Gigabit, vous devez mesurer les formes d'onde des signaux à proximité de l'extrémité de réception (ne pas mesurer à l'extrémité d'envoi, la réflexion du signal à l'extrémité d'envoi est sérieuse et la forme d'onde ne peut refléter la qualité réelle du signal). Mesurer le signal MAC_CLK, TX_CLK, RX_CLK, vous devez vous concentrer sur le cycle de service, l'amplitude et le temps de montée et d'automne, la bande passante de l'oscilloscope de mesure et de la sonde doit être plus de 5 fois de 125M. Pour les sondes à une extrémité, la boucle au sol doit être aussi courte que possible. Il est préférable d'utiliser une sonde différentielle pour contrôler le cycle de service à 45 % ~ 55 %. Lorsque l'environnement d'essai est normal, le signal mesuré doit être une onde carrée au lieu d'une onde sinusoïdale. En général, l'auto-test du client est une vague sinusale positive avec un cycle de service de 50%, ce qui est fondamentalement incorrect.

<!-- Source EN PDF p.10, unit 47 -->

#### 2.1.1 RX_CLK/MAC_CLK {#211-rx_clkmac_clk}

<!-- Source EN PDF p.10, unit 48 -->

MAC_CLK ou RXCLK est fourni par PHY. Si l'intégrité du signal de mesure CLK reçu présente des défauts, il n'y a généralement pas de registre à réguler côté PHY, il ne peut être ajusté que par le matériel. Vous pouvez enchaîner une inductance haute fréquence à l'extrémité de transmission pour améliorer le bord trop lent (la bande passante n'est disponible que si elle répond aux exigences, donc ici vous ne pouvez pas utiliser une inductance ordinaire), réguler le rapport cyclique et réduire l'amplitude en modifiant la tension par résistance à l'extrémité de transmission.

<!-- Source EN PDF p.10, unit 49 -->

#### 2.1.2 TX_CLK {#212-tx_clk}

<!-- Source EN PDF p.10, unit 50 -->

Si vous rencontrez un problème avec TX_CLK, le bord est trop lent, vous pouvez lire le registre correspondant via l'IO pour vérifier si la force de commande d'IO a été ajustée au maximum, vous pouvez le connecter avec un oscilloscope; en même temps, régler directement la force de commande par l'IO pour observer le changement de forme d'onde. Si l'amélioration n'est pas évidente en réglant le pilote, vous pouvez essayer l'inductance haute fréquence de chaîne, ou changer et augmenter la résistance de série 22ohm; si le cycle de service n'est pas dans la spécification et le contournement TX_CLK de MAC_CLK, vous pouvez ajuster le cycle de service TX_CLK en divisant l'amplitude de MAC_CLK, la valeur divisée est 100 ohm, la valeur de résistance au sol varie avec la mise en page, différentes cartes ont une valeur différente, vous pouvez régler jusqu'à 100, jusqu'à ce que l'oscilloscope constate que le cycle de service satisfait aux exigences. Si les méthodes ci-dessus ne sont pas significatives et que l'IO actuellement utilisé est 3.3V, dans le cas où la plate-forme PHY et RK supportent 1.8V IO, vous pouvez changer la puissance de l'IO en 1.8V et observer l'intégrité du signal car l'indicateur de signal de l'IO 1.8V est plus fort que 3.3V, 1.8V IO est recommandé.

<!-- Source EN PDF p.10, unit 51 -->

## 3. FAQ {#3-faq}

<!-- Source EN PDF p.10, unit 52 -->

### 3.1 Taille de la fenêtre de numérisation {#31-scanning-window-size}

<!-- Source EN PDF p.10, unit 53 -->

Nous espérons que plus la fenêtre est grande, mieux c'est, ce qui indique que le signal matériel est bon et que la redondance est grande. Si la fenêtre ne peut pas être numérisée ou si la fenêtre numérisée est trop petite, il y a généralement des problèmes matériels, veuillez vous référer à la section matériel.

<!-- Source EN PDF p.10, unit 54 -->

### 3.2 Sélection PHY {#32-phy-selection}

<!-- Source EN PDF p.10, unit 55 -->

Il n'existe pas d'exigences particulières pour la sélection des PHY, tant qu'elle est conforme à la norme RGMII. Toutefois, il y a deux points à noter :

<!-- Source EN PDF p.10, unit 56 -->

Si votre projet prévoit utiliser le PHY Gigabit RTL8211E, il est recommandé de changer pour RTL8211F ou un autre PHY, pour les raisons expliquées à la section 2.1 ci-dessus.

<!-- Source EN PDF p.10, unit 57 -->

Si le PHY que vous utilisez ne dispose pas de fonction de bouclage, veuillez vous référer à la méthode suivante pour obtenir la delayline :

<!-- Source EN PDF p.11, unit 58 -->

PHY peut être déboguer en fonction du signal de mesure de l'oscilloscope. Utilisez un oscilloscope avec une bande passante supérieure à 125M et 5 fois la bande passante pour mesurer la différence de phase entre TXC et TXD près de l'extrémité PHY. Régler la phase dans la plage de

<!-- Source EN PDF p.11, unit 59 -->

1.5ns ~ 2ns par la commande IO (la spécification est 1 ~ 2.6 ns doit être laissé dans une certaine quantité), TX sera bien; et en raison de RX retardé à l'intérieur de la SoC, comme le loopback n'est pas utilisé, il ne peut être jugé qu'à l'aide du débit. Lorsque le registre tx_delay est déterminé, d'abord défini rx_delay à 0x10. Après le changement, utilisez iperf pour exécuter le débit de liaison descendante. Le résultat peut être insatisfaisant au début, continuez à utiliser la commande IO pour changer le registre rxdelay et l'augmenter en étapes de 5 (0x10 ~ 0x7f intervalle). Après l'IO écrit le registre, quand il est mesuré que le débit est supérieur à 900M, puis rétrécissez par 2 étapes pour trouver l'intervalle de registre qui peut aller jusqu'à 900M, puis prenez la valeur intermédiaire et définissez-le à dts.

<!-- Source EN PDF p.11, unit 60 -->

Figure de forme d'onde de phase TXC&TXD :

<!-- Source EN PDF p.11, unit 61 -->

![Forme d'onde de mesure de phase TXC/TXD — source FR PDF p.11](/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp)

*Forme d'onde de mesure de phase TXC/TXD — source EN PDF p.11.*

{% endraw %}
