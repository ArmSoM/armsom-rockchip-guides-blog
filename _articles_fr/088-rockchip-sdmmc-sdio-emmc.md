---
title: 'Rockchip SDMMC, SDIO et eMMC: Guide complet de commutation et de compatibilité de mode'
description: Couverture complète V1.4.0 de la configuration de l'interface de stockage, contrôle dynamique de l'horloge, 52 boîtiers mmc_test, diagnostic de puissance et de forme d'onde, JTAG et fuite.
translation_key: 088-rockchip-sdmmc-sdio-emmc
slug: 088-rockchip-sdmmc-sdio-emmc
lang: fr
date: '2026-10-21'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- SDMMC
- SDIO
- eMMC
keywords: ArmSoM Rockchip SDMMC SDIO eMMC DTS mmc_test
excerpt: Couverture complète V1.4.0 de la configuration de l'interface de stockage, contrôle dynamique de l'horloge, 52 boîtiers mmc_test, diagnostic de puissance et de forme d'onde, JTAG et fuite.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip SDMMC, SDIO et eMMC: Guide complet de commutation et de compatibilité de mode

Référence plate-forme pour l'adaptation ArmSoM, pas une revendication que chaque carte supporte chaque fonctionnalité. Sources : Rockchip_Developer_Guide_SDMMC_SDIO_eMMC_CN.pdf (22 pages) et son homologue anglais (25 pages), tous deux V1.4.0, RK-KF-YF-121. Le chinois suit la source chinoise; l'anglais suit la source anglaise; le russe et l'allemand traduisent entièrement l'anglais, les différences étant identifiées localement. Le chinois utilise des chiffres de source chinoise; les autres éditions utilisent des originaux anglais-PDF. Le PDF anglais contient des annotations chinoises dans la figure de l'oscilloscope, qui n'ont pas été présentées comme des graphiques traduits. Vérifiez le tableau ArmSoM exact, SoC, SDK/BSP, noyau, DTS, tension IO, périphérique de stockage et câblage WiFi. Aucune validation matérielle n'a été effectuée; les journaux, les fréquences et les formes d'onde sont des exemples sources, et non des mesures ArmSoM.

> Sécurité : les procédures sources comprennent les changements d'état, le pilote non contraignant, les tests d'écriture/effacement, le formatage et la réparation de fsck. Elles peuvent détruire les données. Evaluez uniquement sur une carte de test dédiée sauvegardée, identifiée positivement, jamais aveuglément sur un disque système ou un périphérique de production. Aucune de ces opérations n'a été exécutée pendant l'édition.

| Jeu de puces | Version du noyau |
| --- | --- |
| Série complète (étendue de la source, pas une réclamation de soutien de ArmSoM) | 4.4, 4.19, 5.10, 6.1 |

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel) · [NOTES EDITORIELS](/docs/rockchip-sdmmc-sdio-emmc/EDITORIAL-NOTES.md)

<!-- Source EN PDF p.5; unit 0 -->

## 1. Configuration DTS {#1-dts-configuration}

<!-- Source EN PDF p.5; unit 1 -->

### 1.1 Guide de configuration du SDMMC DTS {#11-sdmmc-dts-configuration-guide}

<!-- Source EN PDF p.5; unit 2 -->

(1) `max-frequency = <150000000>;`

<!-- Source EN PDF p.5; unit 3 -->

Cette configuration définit la fréquence de fonctionnement de la carte SD. Bien que réglée sur 150MHz, des ajustements peuvent être nécessaires en fonction des différents modes de la carte SD. Les utilisateurs n'ont pas besoin d'être concernés par cette partie, car la fréquence de fonctionnement et la relation de module seront traitées par le logiciel associé. Le maximum ne dépasse pas 150MHz.

<!-- Source EN PDF p.5; unit 4 -->

(2) `supports-sd;`

<!-- Source EN PDF p.5; unit 5 -->

Cette configuration identifie la fente comme une fonction de carte SD, qui est une addition nécessaire. Sans elle, la carte SD ne peut pas être initialisée. Notez qu'après le noyau 4.19, cette configuration n'est plus utilisée, et plutôt, une combinaison de `no-sdio` et `no-mmc` est utilisée pour indiquer que cette fente de carte ne supporte pas SDIO et MMC, et est dédiée à la fonctionnalité SD.

<!-- Source EN PDF p.5; unit 6 -->

(3) `bus-width = <4>;`

<!-- Source EN PDF p.5; unit 7 -->

Cette configuration identifie la largeur du bus requise pour la carte SD. La carte SD supporte jusqu'à un mode 4 lignes, et si elle n'est pas configurée, elle est par défaut en mode 1 ligne. De plus, seules les valeurs 1 et 4 sont prises en charge; la configuration de toute autre valeur sera considérée comme illégale et forcera l'utilisation d'un mode 1 ligne.

<!-- Source EN PDF p.5; unit 8 -->

(4) `cap-mmc-highspeed; cap-sd-highspeed;`

<!-- Source EN PDF p.5; unit 9 -->

Ces configurations indiquent que la fente supporte les cartes SD à haute vitesse. Si elles ne sont pas configurées, cela implique que les cartes SD à haute vitesse ne sont pas prises en charge.

<!-- Source EN PDF p.5; unit 10 -->

(5) Configuration de l'utilisation de SD3.0

<!-- Source EN PDF p.5; unit 11 -->

Tout d'abord, assurez-vous que la puce supporte le mode SD3.0 et configurez l'alimentation en IO de la route vqmmc pour le contrôleur SDMMC, et ajoutez les modes de vitesse suivants SD3.0:

<!-- Source EN PDF p.5; unit 12 -->

| Mode | Fréquence maximale (valeur de source) | Remarques |
| --- | --- | --- |
| - Oui. | 24M |  |
| - Oui. | 50M |  |
| Le système de gestion des risques est un système de gestion des risques. | 100M |  |
| Sd-uhs-ddr50 | 50M | Échantillonnage à deux bords |
| Sd-uhs-sdr104 | 208M |  |

<!-- Source EN PDF p.5; unit 13 -->

(6) Configuration de l'alimentation 3V3 pour les périphériques de cartes SD

<!-- Source EN PDF p.5; unit 14 -->

Si le matériel utilise la broche de contrôle de puissance du contrôleur SDMMC de la puce comme broche de contrôle de puissance par défaut pour la carte SD : sdmmc_pwren, alors seulement besoin de configurer la pinctrl comme la pin fonctionnelle pour sdmmc_pwren et de la référez-la dans la pinctrl par défaut du noeud sdmmc, par exemple, en utilisant RK312X comme exemple :

<!-- Source EN PDF p.6; unit 15 -->

```text
sdmmc_pwren: sdmmc-pwren {
    rockchip,pins = <1 RK_PB6 1 &pcfg_pull_default>;
};
pinctrl-0 = <&sdmmc_pwr &sdmmc_clk &sdmmc_cmd &sdmmc_bus4>;
```

<!-- Source EN PDF p.6; unit 16 -->

Si le matériel utilise un autre GPIO comme broche de commande de puissance 3V3 pour le périphérique de carte SD, il doit être défini comme un régulateur pour l'utilisation et référencé dans l'alimentation vmmc dans le noeud sdmmc, par exemple:

<!-- Source EN PDF p.6; unit 17 -->

```text
sdmmc_pwr: sdmmc-pwr {
    rockchip,pins = <7 11 RK_FUNC_GPIO &pcfg_pull_none>;
};
vcc_sd: sdmmc-regulator {
    compatible = "regulator-fixed";
    gpio = <&gpio7 11 GPIO_ACTIVE_LOW>;
    pinctrl-names = "default";
    pinctrl-0 = <&sdmmc_pwr>;
    regulator-name = "vcc_sd";
    regulator-min-microvolt = <3300000>;
    regulator-max-microvolt = <3300000>;
    startup-delay-us = <100000>;
    vin-supply = <&vcc_io>;
};
&sdmmc {
    vmmc-supply = <&vcc_sd>;
};
```

<!-- Source EN PDF p.6; unit 18 -->

(7) Configuration des broches de détection de l'écartement à chaud de la carte SD

<!-- Source EN PDF p.6; unit 19 -->

Si la broche de détection est directement connectée à la broche sdmmc_cd du contrôleur SDMMC de la puce, il suffit de configurer la broche comme une broche fonctionnelle et de la référez dans la pinctrl par défaut du noeud sdmmc.

<!-- Source EN PDF p.6; unit 20 -->

Si la broche de détection utilise un autre GPIO, elle doit être configurée en utilisant des cd-gpios dans le nœud sdmmc, par exemple:

<!-- Source EN PDF p.6; unit 21 -->

`cd-gpios = <&gpio4 24 GPIO_ACTIVE_LOW>;`

<!-- Source EN PDF p.6; unit 22 -->

Si une broche de détection GPIO est utilisée, mais qu'une méthode de détection inversée est nécessaire (c.-à-d. que la broche de détection est élevée lorsque la carte SD est insérée), ajouter:

<!-- Source EN PDF p.6; unit 23 -->

`cd-inverted;`

<!-- Source EN PDF p.6; unit 24 -->

### 1.2 Guide de configuration des SDIOD {#12-sdio-dts-configuration-guide}

<!-- Source EN PDF p.6; unit 25 -->

(1) `max-frequency = <150000000>;`

<!-- Source EN PDF p.6; unit 26 -->

Cet élément est le même que la configuration de la carte SD, avec la fréquence maximale de fonctionnement ne dépassant pas 150MHz; si un périphérique SDIO2.0 est connecté, il sera automatiquement compatible avec un maximum de 50MHz, et si un périphérique SDIO3.0 est connecté, il prendra en charge jusqu'à 150MHz.

<!-- Source EN PDF p.7; unit 27 -->

(2) `supports-SDIO;`

<!-- Source EN PDF p.7; unit 28 -->

Cette configuration identifie cette fente comme une fonction SDIO, qui est une addition requise. Sinon, le périphérique SDIO ne peut pas être initialisé. Notez qu'après le noyau 4.19, cette configuration n'est plus utilisée, et la combinaison de `no-sd` et `no-mmc` est utilisée pour indiquer que cette fente de carte ne supporte pas SDMMC et MMC, et est dédiée à la fonctionnalité SDIO.

<!-- Source EN PDF p.7; unit 29 -->

(3) `bus-width = <4>;`

<!-- Source EN PDF p.7; unit 30 -->

Cette configuration est la même que la fonctionnalité de carte SD.

<!-- Source EN PDF p.7; unit 31 -->

(4) `cap-sd-highspeed;`

<!-- Source EN PDF p.7; unit 32 -->

Cette configuration est la même que celle de la carte SD, et en tant que périphérique SDIO, elle distingue également s'il s'agit d'un périphérique SDIO à haute vitesse.

<!-- Source EN PDF p.7; unit 33 -->

(5) `cap-sdio-irq;`

<!-- Source EN PDF p.7; unit 34 -->

Cette configuration indique si le périphérique SDIO (généralement WiFi) supporte les interruptions de SDIO. Si votre périphérique est une interruption OOB, veuillez ne pas inclure cet article. Pour le type d'interruption pris en charge, veuillez contacter le fabricant du WiFi pour confirmer.

<!-- Source EN PDF p.7; unit 35 -->

(6) `keep-power-in-suspend;`

<!-- Source EN PDF p.7; unit 36 -->

Cette configuration indique si la puissance de repos est supportée, et cette option doit être ajoutée par défaut. WiFi a généralement des exigences de réveil profondes.

> Différence de source : CN p.6 dit explicitement de garder l'énergie pendant la suspension, tandis que EN p.7 dit -Sleep power-off. Le libellé original en anglais est conservé ci-dessus; vérifier la propriété par rapport au BSP réel.

<!-- Source EN PDF p.7; unit 37 -->

(7) `mmc-pwrseq = <&sdio_pwrseq>;`

<!-- Source EN PDF p.7; unit 38 -->

Cet article est le contrôle de puissance du périphérique SDIO (généralement WiFi) et est un élément requis, sinon, WiFi ne peut pas fonctionner et se mettre en marche. Veuillez vous référer à l'exemple ci-dessous, et la sélection de l'horloge cristalline et de l'activation de réinitialisation GPIO doit être configurée en fonction des exigences matérielles réelles au niveau du plateau.

<!-- Source EN PDF p.7; unit 39 -->

```text
sdio_pwrseq:sdio-pwrseq {
        compatible ="mmc-pwrseq-simple";
        clocks = <&rk808 1>;
        clock-names ="ext_clock";
        pinctrl-names ="default";
        pinctrl-0 =<&wifi_enable_h>;
        /*
        * On the module itself this is one of these (depending
        * on the actual card populated):
        * - SDIO_RESET_L_WL_REG_ON
        * - PDN (power down when low)
        */
        reset-gpios = <&gpio0 10GPIO_ACTIVE_LOW>; /* GPIO0_B2 */
};
```

<!-- Source EN PDF p.7; unit 40 -->

(8) `non-removable;`

<!-- Source EN PDF p.7; unit 41 -->

Cet élément indique que la fente est un appareil non amovible et qu'elle est un ajout requis pour les appareils SDIO.

<!-- Source EN PDF p.7; unit 42 -->

(9) `num-slots = <4>;`

<!-- Source EN PDF p.7; unit 43 -->

Cet élément est le même que la configuration de la carte SD.

<!-- Source EN PDF p.8; unit 44 -->

(10) `sd-uhs-sdr104;`

<!-- Source EN PDF p.8; unit 45 -->

Cette configuration détermine si le périphérique SDIO prend en charge le mode SDIO3.0. La condition préalable est que la tension IO du WiFi soit de 1,8v.

<!-- Source EN PDF p.8; unit 46 -->

### 1.3 Configuration DTS de eMMC {#13-emmcs-dts-configuration}

<!-- Source EN PDF p.8; unit 47 -->

(1) `max-frequency = <150000000>;`

<!-- Source EN PDF p.8; unit 48 -->

Ce réglage est le même que la configuration de la carte SD, avec la fréquence maximale de fonctionnement ne dépassant pas 150MHz; si elle fonctionne en mode haute vitesse eMMC, elle se décale automatiquement vers la compatibilité 50MHz, et si elle fonctionne en mode eMMC HS200, elle prend en charge jusqu'à 150MHz.

<!-- Source EN PDF p.8; unit 49 -->

(2) `supports-emmc;`

<!-- Source EN PDF p.8; unit 50 -->

Cette configuration identifie cette fente comme une fonction eMMC, qui est un ajout obligatoire. Sans elle, le périphérique eMMC ne peut pas être initialisé. Notez qu'après le noyau 4.19, cette configuration n'est plus utilisée, et plutôt, la combinaison de `no-sd` et `no-sdio` est utilisée pour indiquer que cette fente de carte ne supporte pas SDMMC et SDIO, dédié à la fonctionnalité eMMC.

<!-- Source EN PDF p.8; unit 51 -->

(3) `bus-width = <4>;`

<!-- Source EN PDF p.8; unit 52 -->

Cette configuration est la même que la fonctionnalité de carte SD.

<!-- Source EN PDF p.8; unit 53 -->

(4) `mmc-ddr-1_8v;`

<!-- Source EN PDF p.8; unit 54 -->

Cette configuration indique la prise en charge du mode 50MDDR.

<!-- Source EN PDF p.8; unit 55 -->

(5) `mmc-hs200-1_8v;`

<!-- Source EN PDF p.8; unit 56 -->

Cette configuration indique la prise en charge du mode HS200.

<!-- Source EN PDF p.8; unit 57 -->

(6) `mmc-hs400-1_8v; mmc-hs400-enhanced-strobe`

<!-- Source EN PDF p.8; unit 58 -->

Ces deux configurations indiquent le support du mode HS400 et du mode HS400ES. Veuillez consulter les spécifications de la puce pour les détails spécifiques du support de la puce.

<!-- Source EN PDF p.8; unit 59 -->

(7) `non-removable;`

<!-- Source EN PDF p.8; unit 60 -->

Cet article indique que la fente est pour un appareil non-amovible. Il s'agit d'un ajout obligatoire.

<!-- Source EN PDF p.8; unit 61 -->

## 2. Commutateur de fréquence et de mode {#2-frequency-and-mode-switching}

<!-- Source EN PDF p.8; unit 62 -->

(1) Le changement de mode peut être réalisé en utilisant les éléments pertinents de la configuration DTS susmentionnée.

<!-- Source EN PDF p.8; unit 63 -->

(2) Si vous souhaitez changer de mode sans modifier le firmware, une méthode de commutation dynamique peut être utilisée.

<!-- Source EN PDF p.8-9; unit 64 -->

La source indique que le noyau 6.1 inclut ces commits par défaut; d'autres plateformes doivent les appliquer.

```text
commit 0c11160a3c03bcf41fd1217d5e44e68ff078c54b
Author: Shawn Lin <shawn.lin@rock-chips.com>
Date: Tue Nov 5 18:05:50 2024 +0800
    mmc: debugfs: Allow more host caps to be modified
    Change-Id: I2d5df7bc95eaa4a380b5107364aff8df3a759788
commit 478cdcd25cba8be5cfcf56b503b0e070f5aef245
Author: Vincent Whitchurch <vincent.whitchurch@axis.com>
Date: Fri Sep 29 09:45:09 2023 +0200
    UPSTREAM: mmc: debugfs: Allow host caps to be modified
    Change-Id: I6ea2fc093234785e05d05128556c60ef42da02a4
commit a5a3ea5e45d09cff84c04b515b5b71d4dd76524e
Author: Vincent Whitchurch <vincent.whitchurch@axis.com>
Date: Fri Sep 29 09:45:08 2023 +0200
    UPSTREAM: mmc: core: Always reselect card type
    Change-Id: Ie80514ade3b267901818f477d74d91cf7c13e103
```

<!-- Source EN PDF p.9; unit 66 -->

### 2.1 Commutation dynamique SD/SDIO {#21-sdsdio-dynamic-switching}

<!-- Source EN PDF p.9; unit 67 -->

(1) DTS configure selon le mode de taux maximum supporté. Identifiez l'ID et l'adresse du périphérique MMC à modifier depuis le journal, en prenant comme exemple une carte TF spécifique.

<!-- Source EN PDF p.9; unit 68 -->

```text
[ 5.739929] mmc_host mmc1: Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ div = 0)
[ 5.941037] mmc_host mmc1: Bus speed (slot 0) = 198000000Hz (slot req 200000000Hz, actual 198000000HZ div = 0)
[ 5.941682] dwmmc_rockchip 2a310000.mmc: Successfully tuned phase to 90
[ 5.941705] mmc1: new ultra high speed SDR104 SDHC card at address aaaa
[ 5.943229] mmcblk1: mmc1:aaaa SC32G 29.7 GiB
```

<!-- Source EN PDF p.9; unit 69 -->

Nous pouvons obtenir trois informations:

<!-- Source EN PDF p.9; unit 70 -->

L'identifiant du dispositif MMC est 1, c'est-à-dire mmc1

<!-- Source EN PDF p.9; unit 71 -->

L'adresse de la carte TF est aaaa, et la combinaison de chemin est mmc1:aaa

<!-- Source EN PDF p.9; unit 72 -->

Le mode d'exploitation actuel est le mode sdr104, avec une fréquence de 198MHz

<!-- Source EN PDF p.9; unit 73 -->

(2) Puisque ce périphérique est mmc1, exécutez `cd /sys/kernel/debug/mmc1` pour entrer le répertoire correspondant. Si c'était mmc0, vous entreriez le répertoire mmc0, et ainsi de suite.

<!-- Source EN PDF p.9; unit 74 -->

(3) Si vous souhaitez changer la fréquence en 100MHz dans le mode courant, utilisez la commande `echo 100000000 > clock`, et ainsi de suite.

<!-- Source EN PDF p.9; unit 75 -->

```text
root@rk3576-buildroot:/sys/kernel/debug/mmc1# echo 100000000 > clock
[ 86.451685] mmc_host mmc1: Bus speed (slot 0) = 100000000Hz (slot req 100000000Hz, actual 100000000HZ div = 0)
```

<!-- Source EN PDF p.9; unit 76 -->

(4) Passez en mode haute vitesse, avec une fréquence par défaut de 50MHz.

<!-- Source EN PDF p.10; unit 77 -->

```text
#Execute the following commands in the sys/kernel/debug/mmc1 directory:
echo $(($(cat caps) | (1 << 7))) > caps
echo on > /sys/bus/mmc/devices/mmc1\:aaaa/power/control
echo auto > /sys/bus/mmc/devices/mmc1\:aaaa/power/control
echo $(($(cat caps) & ~(1 << 19))) > caps
echo on > /sys/bus/mmc/devices/mmc1\:aaaa/power/control
#You can see the switch has occurred
[ 78.304578] mmc_host mmc1: Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ div = 0)
[ 78.501126] mmc_host mmc1: Bus speed (slot 0) = 50000000Hz (slot req 50000000Hz, actual 50000000HZ div = 0)
#Execute the following command to confirm the switch was successful
grep timing ios
timing spec: 2 (sd high-speed) #High speed mode now
```

<!-- Source EN PDF p.10; unit 78 -->

(5) Passez au mode vitesse par défaut, avec une fréquence par défaut de 25MHz.

<!-- Source EN PDF p.10; unit 79 -->

```text
#Execute the following commands in the sys/kernel/debug/mmc1 directory:
echo $(($(cat caps) | (1 << 7))) > caps
echo on > /sys/bus/mmc/devices/mmc1\:aaaa/power/control
echo auto > /sys/bus/mmc/devices/mmc1\:aaaa/power/control
echo $(($(cat caps) & ~(1 << 2))) > caps
echo on > /sys/bus/mmc/devices/mmc1\:aaaa/power/control
#You can see the switch has occurred
[ 287.590885] mmc_host mmc1: Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ div = 0)
[ 287.784531] mmc_host mmc1: Bus speed (slot 0) = 25000000Hz (slot req 25000000Hz, actual 25000000HZ div = 0)
#Execute the following command to confirm the switch was successful
grep timing ios
timing spec: 0 (legacy) #Default speed mode now
```

<!-- Source EN PDF p.10; unit 80 -->

### 2.2 Commutation dynamique de eMMC {#22-dynamic-switching-of-emmc}

<!-- Source EN PDF p.10; unit 81 -->

(1) DTS est configuré selon le mode de débit maximal supporté. Identifier l'ID et l'adresse du périphérique MMC à modifier depuis le journal, en prenant RK3588 eMMC comme exemple.

<!-- Source EN PDF p.10; unit 82 -->

```text
[ 2.260445] mmc0: Command Queue Engine enabled
[ 2.260458] mmc0: new HS400 Enhanced strobe MMC card at address 0001
[ 2.260740] mmcblk0: mmc0:0001 BJTD4R 29.1 GiB
```

<!-- Source EN PDF p.10; unit 83 -->

Nous pouvons obtenir trois informations:

<!-- Source EN PDF p.10; unit 84 -->

L'ID du dispositif MMC est 0, c'est-à-dire mmc0

<!-- Source EN PDF p.10; unit 85 -->

L'adresse du périphérique eMMC est 0001, et la combinaison de chemin est mmc0:0001

<!-- Source EN PDF p.11; unit 86 -->

Le mode d'exploitation actuel est le mode HS400, avec la plate-forme eMMC fréquence par défaut 198MHz

<!-- Source EN PDF p.11; unit 87 -->

(2) Puisque ce périphérique est mmc0, exécutez `cd /sys/kernel/debug/mmc0` pour entrer le répertoire correspondant. Si c'était mmc1, vous entreriez le répertoire mmc1, et ainsi de suite.

<!-- Source EN PDF p.11; unit 88 -->

(3) Si vous souhaitez changer de fréquence dans le mode courant, utilisez la commande `echo 100000000 > clock`, et ainsi de suite.

<!-- Source EN PDF p.11; unit 89 -->

```text
# First confirm the default frequency and mode
root@rk3588-buildroot:/sys/kernel/debug/mmc0# grep clock ios
clock: 200000000 Hz actual clock: 198000000 Hz #Default 198MHz
root@rk3588-buildroot:/sys/kernel/debug/mmc0# grep timing ios
timing spec: 10 (mmc HS400 enhanced strobe) #HS400es mode
# Begin frequency switching
root@rk3588-buildroot:/sys/kernel/debug/mmc0# echo 100000000 > clock
root@rk3588-buildroot:/sys/kernel/debug/mmc0# grep clock ios
clock: 100000000 Hz actual clock: 100000000 Hz #Switched to 100MHz
root@rk3588-buildroot:/sys/kernel/debug/mmc0# grep timing ios
timing spec: 10 (mmc HS400 enhanced strobe) #Still HS400es mode
```

<!-- Source EN PDF p.11; unit 90 -->

(4) Passez au mode HS200, avec une fréquence par défaut de 198MHz.

<!-- Source EN PDF p.11; unit 91 -->

```text
# Execute the following commands in the sys/kernel/debug/mmc0 directory:
echo $(($(cat caps) | (1 << 7))) > caps
echo on > /sys/bus/mmc/devices/mmc0:0001/power/control
echo auto > /sys/bus/mmc/devices/mmc0:0001/power/control
echo $(($(cat caps2) & ~(1 << 15))) > caps2
echo on > /sys/bus/mmc/devices/mmc0:0001/power/control
# Execute the following command to confirm the switch was successful
grep timing ios
timing spec: 9 (mmc HS200) #HS200 mode now
```

<!-- Source EN PDF p.11; unit 92 -->

(5) Passez en mode haute vitesse, avec une fréquence par défaut de 50MHz.

<!-- Source EN PDF p.11; unit 93 -->

```text
# Execute the following commands in the sys/kernel/debug/mmc0 directory:
echo $(($(cat caps) | (1 << 7))) > caps
echo on > /sys/bus/mmc/devices/mmc0:0001/power/control
echo auto > /sys/bus/mmc/devices/mmc0:0001/power/control
echo $(($(cat caps) & ~(1 << 1))) > caps
echo on > /sys/bus/mmc/devices/mmc0:0001/power/control
# Execute the following command to confirm the switch was successful
grep timing ios
timing spec: 1 (mmc high-speed) #High speed mode now
```

<!-- Source EN PDF p.12; unit 94 -->

### 2.3 Renseignements supplémentaires {#23-additional-information}

<!-- Source EN PDF p.12; unit 95 -->

Outre le changement de fréquence et de mode, le changement de largeur de ligne (le changement vers le bas de plusieurs largeurs de ligne peut causer une dégradation automatique des modes), les commutateurs de support CMD23, CQE et DCMD sont également pris en charge. Prise en exemple du dispositif mmc0:0001:

<!-- Source EN PDF p.12; unit 96 -->

```text
# Execute the following commands in sequence in the sys/kernel/debug/mmc0 directory:
echo $(($(cat caps) | (1 << 7))) > caps
echo on > /sys/bus/mmc/devices/mmc0\:0001/power/control
echo auto > /sys/bus/mmc/devices/mmc0\:0001/power/control
# Select the following switching configurations as needed
echo $(($(cat caps) & ~(1 << 6))) > caps # Remove 8-bit support
echo $(($(cat caps) | (1 << 6))) > caps # Add 8-bit support
echo $(($(cat caps) & ~(1 << 0))) > caps # Remove 4-bit support
echo $(($(cat caps) | (1 << 0))) > caps # Add 4-bit support
echo $(($(cat caps) & ~(1 << 30))) > caps # Remove cmd23 support
echo $(($(cat caps) | (1 << 30))) > caps # Add cmd23 support
echo $(($(cat caps) & ~(1 << 30))) > caps # Remove cmd23 support
echo $(($(cat caps) | (1 << 30))) > caps # Add cmd23 support
echo $(($(cat caps2) & ~(1 << 23))) > caps2 # Remove cqe support
echo $(($(cat caps2) | (1 << 23))) > caps2 # Add cqe support
echo $(($(cat caps2) & ~(1 << 24))) > caps2 # Remove cqe dcmd support
echo $(($(cat caps2) | (1 << 24))) > caps2 # Add cqe dcmd support
# Execute this again
echo on > /sys/bus/mmc/devices/mmc0\:0001/power/control
# Confirm ios information, check the output results
cat ios
```

<!-- Source EN PDF p.12; unit 97 -->

Les informations bit prises en charge par les capsules et les capsules2 peuvent être posées dans le fichier noyau include/linux/mmc/host.h. Les casquettes et les casquettes2 actuellement pris en charge sont les suivants:

<!-- Source EN PDF p.12; unit 98 -->

| Casquettes | chapeaux2 |
| --- | --- |
| MMC_CAP_AGGRESSIVE_PM | MMC_CAP2_HS400_1_8V |
| MMC_CAP_SD_HIGHSPEED | MMC_CAP2_HS400_1_2V |
| MMC_CAP_MMC_HIGHSPEED | MMC_CAP2_HS400_ES |
| MMC_CAP_UHS | MMC_CAP2_HS200_1_8V_SDR |
| MMC_CAP_DDR | MMC_CAP2_HS200_1_2V_SDR |
| MMC_CAP_4_BIT_DATA | MMC_CAP2_CQE |
| MMC_CAP_8_BIT_DATA | MMC_CAP2_CQE_DCMD |
| MMC_CAP_CMD23 |  |

<!-- Source EN PDF p.13; unit 99 -->

Si vous avez besoin de configurations supplémentaires pour le projet, vous pouvez suivre la présentation `commit`` 0c11160a3c03bcf41fd1217d5e44e68ff078c54b ` susmentionnée pour les ajouter vous-même.

<!-- Source EN PDF p.13; unit 100 -->

## 3. Essai de compatibilité MMC {#3-mmc-test-compatibility-testing}

<!-- Source EN PDF p.13; unit 101 -->

Il est recommandé d'intégrer les produits dépendant des cartes SD dans les tests de compatibilité propres aux cartes SD.

<!-- Source EN PDF p.13; unit 102 -->

### 3.1 Confirmation de la configuration du noyau {#31-kernel-configuration-confirmation}

<!-- Source EN PDF p.13; unit 103 -->

Assurez-vous que `CONFIG_MMC_TEST=y` est activé :

```text
Device Drivers -->
   <*> MMC/SD/SDIO card support -->
   [*] MMC host test driver
```

Si configuré comme un module, exécuter `insmod mmc_test.ko` après le démarrage.

<!-- Source EN PDF p.13; unit 104 -->

### 3.2 Utilisation {#32-usage}

<!-- Source EN PDF p.13; unit 105 -->

(1) Lister tous les dispositifs mmc.

```text
ls /sys/bus/mmc/devices/
```

(2) Identifier l'appareil d'essai, par exemple une carte SD, et obtenir son chemin combiné à partir du journal.

```text
mmc1:aaaa
```

(3) Retirez la carte SD du pilote mmcblk.

```text
echo 'mmc1:aaaa' > /sys/bus/mmc/drivers/mmcblk/unbind
```

(4) Relier la carte SD à mmc_test.

```text
echo 'mmc1:aaaa' > /sys/bus/mmc/drivers/mmc_test/bind
```

(5) Le journal suivant devrait maintenant apparaître.

```text
mmc_test mmc1:aaaa: Card claimed for testing.
```

(6) Vérifier les cas d'essai disponibles.

```text
cat /sys/kernel/debug/mmc1/mmc1:aaaa/testlist
```

(7) Sélectionnez le numéro d'essai N au besoin; voir les descriptions complètes de l'essai ci-dessous.

```text
echo N > /sys/kernel/debug/mmc1/mmc1:aaaa/test
```

<!-- Source EN PDF p.14; unit 106 -->

### 3.3 Résultats {#33-output-results}

<!-- Source EN PDF p.14; unit 107 -->

| Sortie | Signification |
| --- | --- |
| mrc1: Résultat: OK | Essai terminé |
| mrc1: Résultat: FAIBLE | Essai échoué |
| mrc1 : résultat : UNSUPPORTÉ (par hôte) | Configuration du contrôleur non prise en charge |
| mrc1 : résultat : UNSUPPORTÉ (par carte) | Carte non prise en charge |

<!-- Source EN PDF p.15; unit 108 -->

### 3.4 Description de l ' essai {#34-test-description}

<!-- Source EN PDF p.15; unit 109 -->

Les noms de test originaux en anglais sont conservés pour une comparaison exacte avec la sortie de la liste de test.

| N | Nom original de l'essai | Descriptif |
| --- | --- | --- |
| 0 | Exécuter tous les essais | Exécuter tous les essais |
| 1 | Écrire de base (pas de vérification des données) | Essai d'écriture sans vérification des données |
| 2 | Lecture de base (pas de vérification des données) | Lire l'essai sans vérification des données |
| 3 | Écrire de base (avec vérification des données) | Essai écrit avec vérification des données |
| 4 | Lecture de base (avec vérification des données) | Essai de lecture avec vérification des données |
| 5 | Écrire plusieurs blocs | Écrire plusieurs blocs |
| 6 | Lecture de plusieurs blocs | Lecture à plusieurs blocs |
| 7 | Puissance de deux blocs écrit | Même le bloc de puissance écrit |
| 8 | Puissance de deux blocs lit | Même les lectures de bloc de puissance |
| 9 | Block de taille bizarre écrit | Différentes tailles de blocs impairs écriture |
| 10 | Lits de blocs de taille bizarre | Différentes tailles de blocs impairs lecture |
| 11 | Écrire mal aligné | Adresse mal alignée écrire un bloc |
| 12 | Mauvaise harmonisation lire | Adresse mal alignée bloc unique lu |
| 13 | Écrire mal alignée multi-blocs | Adresse mal alignée multi-blocs écrire |
| 14 | Mauvaise alignement multi-blocs lu | Adresse mal alignée multi-blocs lus |
| 15 | xfer_size approprié à l'écriture (défaut de démarrage) | Créer intentionnellement un type de transfert incorrect, par exemple en utilisant la commande de transfert à bloc unique pour écrire plusieurs blocs |
| 16 | xfer_size approprié à lire (défaut de démarrage) | Créer intentionnellement un type de transfert incorrect, par exemple, en utilisant la commande de transfert à bloc unique pour lecture multiblocs |
| 17 | xfer_size approprié à l'écriture (défaut de mi-chemin) | Même que 15, mais insérer une erreur d'écriture au milieu du transfert multiblocs |
| 18 | xfer_size approprié à lire (défaut de voie intermédiaire) | Même que 16, mais insérer erreur de lecture au milieu du transfert multiblocs |
| 19 | Écrire | Exécuter des données d'écriture de bloc unique en utilisant la page mémoire haute |
| 20 | Haut-mème lu | Exécuter les données lues par bloc unique en utilisant la page de mémoire haute |

<!-- Source EN PDF p.16; unit 110 -->

Les noms de test originaux en anglais sont conservés pour une comparaison exacte avec la sortie de la liste de test.

| N | Nom original de l'essai | Descriptif |
| --- | --- | --- |
| 21 | Écrire un highmem multiblocs | Exécuter des données d'écriture multi-blocs en utilisant la page mémoire haute |
| 22 | Haut-mème multiblocs lu | Exécuter des données de lecture multi-blocs en utilisant la page mémoire haute |
| 23 | Meilleure performance de lecture | Effectuer 512K lecture séquentielle, adresse continue, sans mode sg |
| 24 | Meilleure performance d'écriture | Effectuer 512K écriture séquentielle, adresse continue, sans mode sg |
| 25 | Meilleure performance de lecture en pages dispersées | Effectuer 512K lecture séquentielle, activer le mode sg |
| 26 | Meilleure performance d'écriture de pages dispersées | Effectuer 512K écriture séquentielle, activer le mode sg; CN p.14 décrit la lecture à la place. |
| 27 | Performances de lecture unique par taille de transfert | Performance de lecture d'un bloc unique |
| 28 | Performances d'écriture unique par taille de transfert | Performance d'écriture de bloc unique |
| 29 | Performance de la garniture unique par taille de transfert | Efficacité d'effacement de bloc unique |
| 30 | Performance de lecture consécutive par taille de transfert | Performance de lecture continue |
| 31 | Performances consécutives d'écriture par taille de transfert | Performances continues d'écriture |
| 32 | Performances de coupe consécutives par taille de transfert | Effacement continu des performances |
| 33 | Performance de lecture aléatoire par taille de transfert | Performances de lecture aléatoire |
| 34 | Performances aléatoires d'écriture par taille de transfert | Performances d'écriture aléatoire |
| 35 | Grande série lue en pages dispersées | Grand test de lecture continue en mode sg |
| 36 | Grandes écritures séquentielles à partir de pages dispersées | Grand test d'écriture continue en mode sg |
| 37 | Ecrire les performances avec le blocage req 4k à 4MB | Test de blocage des performances d'écriture avec différentes longueurs de transfert de 4K à 4MB |

<!-- Source EN PDF p.17; unit 111 -->

Les noms de test originaux en anglais sont conservés pour une comparaison exacte avec la sortie de la liste de test.

| N | Nom original de l'essai | Descriptif |
| --- | --- | --- |
| 38 | Ecrire les performances avec req 4k à 4MB sans blocage | Tester les performances d'écriture non-bloquantes avec différentes longueurs de transfert de 4K à 4MB |
| 39 | Lire les performances avec le blocage req 4k à 4MB | Essai de blocage des performances de lecture avec différentes longueurs de transfert de 4K à 4MB |
| 40 | Lire les performances avec req 4k à 4MB non-bloquant | Tester les performances de lecture non-bloquantes avec différentes longueurs de transfert de 4K à 4MB |
| 41 | Écrire le blocage des performances req 1 à 512 sg enlems | Performance d'écriture de blocage d'essai avec des éléments de 1 à 512 sg |
| 42 | Écrire les performances non-bloquantes req 1 à 512 sg enlems | Tester les performances d'écriture non-bloquante avec des éléments de 1 à 512 sg |
| 43 | Lire les valeurs de blocage des performances req 1 à 512 sg | Performance de lecture du blocage d'essai avec des éléments de 1 à 512 sg |
| 44 | Lire les performances non-bloquantes req 1 à 512 sg enlems | Essai de performance de lecture non-bloquante avec des éléments de 1 à 512 sg; CN p.15 décrit plutôt l'écriture. |
| 45 | Réinitialiser l'essai | Réinitialiser l'élément d'essai |
| 46 | Commandes pendant la lecture - pas de nombre de blocs de configuration (CMD23) | Envoyer diverses commandes pendant la lecture (méthode non-CMD23) |
| 47 | Commandes pendant l'écriture - aucun nombre de blocs de configuration (CMD23) | Envoyer diverses commandes pendant l'écriture (méthode non-CMD23) |
| 48 | Commandes pendant la lecture - utilisez Set Block Count (CMD23) | Envoyer diverses commandes pendant la lecture (méthode CMD23) |
| 49 | Commandes pendant l'écriture - utilisez Set Block Count (CMD23) | Envoyer diverses commandes pendant l'écriture (méthode CMD23) |
| 50 | Commandes pendant la lecture non-bloquante - utilisez Set Block Count (CMD23) | Envoyer diverses commandes lors de la lecture non-bloquante (méthode CMD23) |
| 51 | Commandes pendant l'écriture non-bloquante - utilisez Set Block Count (CMD23) | Envoyer diverses commandes pendant l'écriture non-bloquante (méthode CMD23) |

<!-- Source EN PDF p.18; unit 112 -->

## 4. Dépannage de problèmes communs {#4-troubleshooting-common-issues}

<!-- Source EN PDF p.18; unit 113 -->

### 4.1 Analyse des problèmes matériels {#41-hardware-issue-analysis}

<!-- Source EN PDF p.18; unit 114 -->

(1) Carte SD

<!-- Source EN PDF p.18; unit 115 -->

![Acheminement et broches de détection de cartes SD originales](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p018-X101.webp)

*Pincles de routage et de détection des cartes SD originales — Source de la figure originale: EN PDF p.18.*

<!-- Source EN PDF p.18; unit 116 -->

De gauche à droite, ils sont :

<!-- Source EN PDF p.18; unit 117 -->

Pin de détection de DET ----

<!-- Source EN PDF p.18; unit 118 -->

DATA1 ---- Ligne de données

<!-- Source EN PDF p.18; unit 119 -->

DATA0

<!-- Source EN PDF p.18; unit 120 -->

GND

<!-- Source EN PDF p.18; unit 121 -->

CLK ---- Horloge

<!-- Source EN PDF p.18; unit 122 -->

Alimentation de carte SD VCC_SD ----

<!-- Source EN PDF p.18; unit 123 -->

VCCIO_SD ---- Alimentation de la ligne de données IO

<!-- Source EN PDF p.18; unit 124 -->

CMD ---- Ligne de commande

<!-- Source EN PDF p.18; unit 125 -->

DATA3

<!-- Source EN PDF p.18; unit 126 -->

DATA2

<!-- Source EN PDF p.18; unit 127 -->

À l'exception de DET/CLK/GND, les autres DATA0-3/VCC_SD/VCCIO_SD/CMD doivent tous être d'environ 3,3v et le minimum ne doit pas être inférieur à 3v; la broche DET est basse lorsqu'elle est insérée et élevée lorsqu'elle est enlevée; La tension de DATA0-3/CMD est fournie par VCCIO_SD, donc DATA0-3/CMD doit être compatible avec VCCIO_SD et VCC_SD et VCCIO_SD doivent être cohérentes (NOTE: SD 3.0 exige que VCCIO_SD soit 1,8v);

<!-- Source EN PDF p.18; unit 128 -->

Si l'alimentation électrique de VCC_SD/VCCIO_SD est à long terme, veuillez vous assurer que VCC_SD et VCCIO_SD ne s'effondreront pas lorsque la carte sera insérée ou retirée;

<!-- Source EN PDF p.18; unit 129 -->

2) SDIO

<!-- Source EN PDF p.19; unit 130 -->

![Données et circuits de commande originaux SDIO](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p019-X108.webp)

*Data original et circuit de commande SDIO — Source de la figure originale: EN PDF p.19.*

<!-- Source EN PDF p.19; unit 131 -->

![Circuits d'alimentation et de contrôle d'origine WiFi IO](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p019-X109.webp)

*Circuit d'alimentation et de contrôle WiFi original — Source de la figure originale: EN PDF p.19.*

<!-- Source EN PDF p.19; unit 132 -->

![Oscillateur WiFi original et circuits d'approvisionnement](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p019-X110.webp)

*Oscillateur et circuit d'approvisionnement WiFi original — Source de la figure originale: EN PDF p.19.*

<!-- Source EN PDF p.19; unit 133 -->

Tout d'abord, regardons le matériel: les parties principales sont toutes dans la place verte

<!-- Source EN PDF p.19; unit 134 -->

WIFI_D0~3: Les lignes de données, normalement haute tension, dépendent de la tension de VCCIO_WL;

<!-- Source EN PDF p.19; unit 135 -->

WIFI_CMD: La ligne de commande, normalement haute, tension dépend de la tension de VCCIO_WL;

<!-- Source EN PDF p.19; unit 136 -->

WIFI_CLK: L'horloge, normalement basse, tension dépend de la tension de VCCIO_WL;

<!-- Source EN PDF p.19; unit 137 -->

VBAT_WL: alimentation du module WIFI, toujours élevée, doit imprimer 3.3v;

<!-- Source EN PDF p.19-20; unit 138 -->

VCCIO_WL: alimentation en IO pour DATA/CMD/CLK, peut être de 3,3 ou 1,8v, mais SDIO3.0 doit être de 1,8v;

<!-- Source EN PDF p.20; unit 140 -->

WIFI_REG_ON: 3.3v lorsque le fonctionnement normal est effectué, 0v lorsque le WiFi est désactivé;

<!-- Source EN PDF p.20; unit 141 -->

Deux oscillateurs de cristal: 32K et 26M/37.4M, les deux seront en forme d'onde lorsque le travail est normal;

<!-- Source EN PDF p.20; unit 142 -->

(3) eMMC

<!-- Source EN PDF p.20; unit 143 -->

![Circuits et fournitures originaux eMMC](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p020-X113.webp)

*Cycle et fournitures eMMC originaux — Source de la figure originale: EN PDF p.20.*

<!-- Source EN PDF p.20; unit 144 -->

Combinaisons de tension valides eMMC:

<!-- Source EN PDF p.20; unit 145 -->

![Tableau des combinaisons de tension originales eMMC](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p020-X114.webp)

*Tableau des combinaisons de tension originales eMMC — Source de la figure originale: EN PDF p.20.*

| VCC / VCCQ | 1.1 V–1.3 V | 1.70 V–1.95 V | 2.7 V–3.6 V |
| --- | --- | --- | --- |
| 2.7 V–3.6 V | Valide | Valide | Valable (1) |
| 1.7 V–1.95 V | Valide | Valide | Pas de VALEUR |

NOTE 1: La plage de 3.3 V VCCQ (I/O) n'est pas prise en charge dans les appareils HS200 ou HS400.

<!-- Source EN PDF p.20; unit 146 -->

VCC_FLASH correspond à VCC;

<!-- Source EN PDF p.20; unit 147 -->

VCC_IO correspond à VCCQ;

<!-- Source EN PDF p.20; unit 148 -->

S'assurer que les tensions de eMMC_CMD/DATA0~7/VCC_IO sont cohérentes (1,8 ou 3,3v);

<!-- Source EN PDF p.20; unit 149 -->

S'assurer que les tensions de VCC_FLASH/VCC_IO restent stables pendant le démarrage, le fonctionnement ou le sommeil et le réveil, sans effondrement ni ondulation excessive;

<!-- Source EN PDF p.20; unit 150 -->

Si possible, mesurez la qualité de forme d'onde de clk, cmd et les données pour assurer la forme d'onde est normale.

<!-- Source EN PDF p.20; unit 151 -->

### 4.2 Analyse de la forme d'onde {#42-waveform-analysis}

<!-- Source EN PDF p.20; unit 152 -->

Le diagramme suivant est le diagramme de chronométrage de la forme d'onde lorsque la carte SD est reconnue en mode (le même pour sdio et emmc).

<!-- Source EN PDF p.21; unit 153 -->

Une brève explication de la façon d'identifier une carte SD : Le contrôleur envoie 48clk et transporte des données 48bit à la carte SD, et la carte SD doit répondre au contrôleur avec des données 48clk et 48bit; comme le montre la figure ci-dessous :

<!-- Source EN PDF p.21; unit 154 -->

![Commande originale et chronométrage de la réponse](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p021-X118.webp)

*Calendrier de la commande et de la réponse originale — Source de la figure originale: EN PDF p.21.*

<!-- Source EN PDF p.21; unit 155 -->

![Capture originale de l'oscilloscope hôte-commande et de la réponse carte](/docs/rockchip-sdmmc-sdio-emmc/assets/en-p021-X119.webp)

*Création originale de l'oscilloscope hôte-commande et de la carte-réponse — Source de la figure originale: EN PDF p.21.*

<!-- Source EN PDF p.21; unit 156 -->

Vert: SDMMC_CLK

<!-- Source EN PDF p.21; unit 157 -->

Jaune: SDMMC_CMD: SDMMC_CMD reste à un niveau élevé lorsque le moteur est au ralenti;

<!-- Source EN PDF p.21; unit 158 -->

La forme d'onde envoyée par le contrôleur : Lorsque les deux premiers niveaux ont un haut et un bas, il indique la commande envoyée par le contrôleur;

<!-- Source EN PDF p.21; unit 159 -->

La réponse de la forme d'onde de la carte SD : Lorsque les deux premiers niveaux ont deux niveaux inférieurs consécutifs, elle indique que le côté carte a répondu;

<!-- Source EN PDF p.21; unit 160 -->

Deuxièmement, le contrôleur et la réponse incluent généralement 48 bits de données, donc 48 clks constituent un paquet complet. Ce qui doit être confirmé est: après que le contrôleur envoie le paquet de commande, si le côté carte SD répond.

<!-- Source EN PDF p.21; unit 161 -->

### 4.3 Analyse de LOG {#43-log-analysis}

<!-- Source EN PDF p.21; unit 162 -->

(1) Identifier correctement le LOG de la carte SD

<!-- Source EN PDF p.22; unit 163 -->

```text
[ 293.194013] mmc1: new high speed SDXC card at address 59b4
[ 293.198185] mmcblk1: mmc1:59b4 00000 59.6 GiB
[ 293.204351] mmcblk1: p1
```

<!-- Source EN PDF p.22; unit 164 -->

Si de tels impressions sont vues dans le noyau, cela indique que la carte SD a été correctement identifiée et possède une partition disponible p1.

<!-- Source EN PDF p.22; unit 165 -->

Si le périphérique de carte SD n'est pas visible dans l'interface utilisateur ou est inutilisable, veuillez dépanner le démon disque espace utilisateur, comme vold.

<!-- Source EN PDF p.22; unit 166 -->

En outre, vérifier manuellement si la partition est utilisable

<!-- Source EN PDF p.22; unit 167 -->

```text
mount -t vfat /dev/block/mmcblk1p1 /mnt
```

<!-- Source EN PDF p.22; unit 168 -->

ou

<!-- Source EN PDF p.22; unit 169 -->

```text
mount -t vfat /dev/block/mmcblk1 /mnt
```

<!-- Source EN PDF p.22; unit 170 -->

Ensuite, allez dans le répertoire mnt pour voir s'il y a des fichiers de la carte SD.

<!-- Source EN PDF p.22; unit 171 -->

(2) Pas de lecture de carte au démarrage, OK quand l'échauffement chaud pendant l'exécution: Probablement un problème d'alimentation

<!-- Source EN PDF p.22; unit 172 -->

Par exemple : Débranchez toutes les sources d'énergie et trouvez qu'il y a fuite sur la carte VCC_SD lorsque HDMI est branché; ou testez avec une alimentation externe.

<!-- Source EN PDF p.22; unit 173 -->

(3) Défaillance du montage :

<!-- Source EN PDF p.22; unit 174 -->

Si vous avez vu le LOG en (1), mais voyez la défaillance suivante du montage LOG

<!-- Source EN PDF p.22; unit 175 -->

```text
[ 2229.405694] FAT-fs (mmcblk1p1): bogus number of reserved sectors
[ 2229.405751] FAT-fs (mmcblk1p1): Can't find a valid FAT filesystem
```

<!-- Source EN PDF p.22; unit 176 -->

Veuillez formater la carte SD dans le système de fichiers FAT32;

<!-- Source EN PDF p.22; unit 177 -->

Ou NTFS: make menuconfig pour sélectionner le support du système de fichiers NTFS;

<!-- Source EN PDF p.22; unit 178 -->

4) Non-reconnaissance probabiliste:

<!-- Source EN PDF p.22; unit 179 -->

```text
mmc1: new high speed SD card at address b368
mmcblk1: mmc1:b368 SMI 486 MiB
[mmc1] Data transmission error !!!! MINTSTS: [0x00002000]
dwmmc_rockchip ff0c0000.rksdmmc: data FIFO error (status=00002000)
mmcblk1: error -110 sending status command, retrying
need_retune:0,brq->retune_retry_done:0.
```

<!-- Source EN PDF p.22; unit 180 -->

Réduire la fréquence et augmenter le délai de détection des cartes pour améliorer la stabilité de l'alimentation. Si la réduction de fréquence fonctionne bien, veuillez vérifier la disposition du matériel;

<!-- Source EN PDF p.22; unit 181 -->

```text
&sdmmc {
    card-detect-delay = <1200>;
}
```

<!-- Source EN PDF p.23; unit 182 -->

(5) La carte TF a été montée, mais ne peut pas accéder au répertoire de la carte TF, il semble que ce soit un problème de système de fichiers de carte, mais la carte peut être consultée sous Windows.

<!-- Source EN PDF p.23; unit 183 -->

Veuillez essayer d'utiliser fsck pour réparer la carte TF.

<!-- Source EN PDF p.23; unit 184 -->

6) Problème matériel, tension IO anormale

<!-- Source EN PDF p.23; unit 185 -->

```text
Workqueue: kmmcd mmc_rescan
[<c0013e24>] (unwind_backtrace+0x0/0xe0) from [<c001172c>] (show_stack+0x10/0x14)
[<c001172c>] (show_stack+0x10/0x14) from [<c04fa444>] (dw_mci_set_ios+0x9c/0x21c)
[<c04fa444>] (dw_mci_set_ios+0x9c/0x21c) from [<c04e7748>] (mmc_set_chip_select+0x18/0x1c)
[<c04e7748>] (mmc_set_chip_select+0x18/0x1c) from [<c04ebd5c>] (mmc_go_idle+0x94/0xc4)
[<c04ebd5c>] (mmc_go_idle+0x94/0xc4) from [<c0748d80>] (mmc_rescan_try_freq+0x54/0xd0)
[<c0748d80>] (mmc_rescan_try_freq+0x54/0xd0) from [<c04e85d0>] (mmc_rescan+0x2c4/0x390)
[<c04e85d0>] (mmc_rescan+0x2c4/0x390) from [<c004d738>] (process_one_work+0x29c/0x458)
[<c004d738>] (process_one_work+0x29c/0x458) from [<c004da88>] (worker_thread+0x194/0x2d4)
[<c004da88>] (worker_thread+0x194/0x2d4) from [<c0052fb4>] (kthread+0xa0/0xac)
[<c0052fb4>] (kthread+0xa0/0xac) from [<c000da98>] (ret_from_fork+0x14/0x3c)
1409..dw_mci_set_ios: wait for unbusy timeout....... STATUS = 0x306 [mmc1]
```

<!-- Source EN PDF p.23; unit 186 -->

Veuillez vérifier si la tension de la ligne CMD et des données est élevée dans des conditions d'absence de charge. Et vérifiez si la tension d'IO est trop basse, et si la tension d'IO et la configuration du domaine de puissance sont cohérentes. S'il s'agit d'une interface SDIO, il est recommandé de dépanner la tension VCCIO_WL, VBAT_WL et WIFI_REG_ON ainsi que de déterminer si l'oscillateur cristallin est normal. Essayez également de dépanner si le long câblage conduit à une mauvaise qualité de forme d'onde, et testez en réduisant la fréquence.

<!-- Source EN PDF p.23; unit 187 -->

### 4.4 Autres questions {#44-other-issues}

<!-- Source EN PDF p.23; unit 188 -->

(1) La carte SD fonctionne normalement en mode 1-Wire mais signale des erreurs en mode 4-Wire

> Contexte de la CN p.20 : cette question est explicitement décrite comme se produisant dans u-boot; ce contexte est absent du titre anglais.

<!-- Source EN PDF p.23; unit 189 -->

La plupart des cartes SD de SOC partagent des lignes avec JTAG, et quand aucune carte n'est insérée, le SOC bascule automatiquement la fonctionnalité IO vers JTAG.

<!-- Source EN PDF p.23; unit 190 -->

Le tableau de référence EVB est conçu selon les exigences de la carte SOC, avec l'insertion de carte SD DET à faible niveau. Certains clients peuvent modifier les schémas pour concevoir SD DET à haut niveau pour l'insertion de la carte, ce qui fait que la SOC a mal jugé et commuté la fonctionnalité IO en JTAG.

<!-- Source EN PDF p.23; unit 191 -->

Solution : Recherchez la définition de l'enregistrement GRF de puce correspondante et configurez force_jtag comme Désactiver pour désactiver la commutation automatique de JTAG IO.

<!-- Source EN PDF p.23; unit 192 -->

Code de référence pour RV1126:

<!-- Source EN PDF p.23-24; unit 193 -->

```text
diff --git a/arch/arm/mach-rockchip/rv1126/rv1126.c b/arch/arm/mach-rockchip/rv1126/rv1126.c
index 311310d3f2..29b694df9c 100644
--- a/arch/arm/mach-rockchip/rv1126/rv1126.c
+++ b/arch/arm/mach-rockchip/rv1126/rv1126.c
@@ -544,6 +544,9 @@ void board_debug_uart_init(void)
 #ifndef CONFIG_TPL_BUILD
 int arch_cpu_init(void)
 {
+ struct rv1126_grf * const grf = (void *)GRF_BASE;
+
+ writel(0x00100000, &grf->iofunc_con3);
        /*
         * CONFIG_DM_RAMDISK: for ramboot that without SPL.
         */
```

<!-- Source EN PDF p.24; unit 195 -->

(2) La fuite de la carte SD provoque une panne de fonctionnement de la carte

<!-- Source EN PDF p.24; unit 196 -->

Lorsque l'alimentation en IO du module SD est incontrôlable, si une carte est insérée avant la fourniture de l'alimentation 3V3, des fuites peuvent survenir à partir de l'IO, provoquant une tension de demi-niveau dans l'alimentation 3V3 de la carte SD, ce qui peut entraîner des anomalies sporadiques dans certaines cartes, se manifestant comme une mauvaise compatibilité de plate-forme. Pour résoudre le problème de fuite, le pilote va régler la carte SD IO pour tirer vers le bas lorsque la carte est insérée, relâcher la fuite, puis alimenter l'alimentation de la carte SD 3V3. Une fois la carte SD mise en marche, l'IO est restaurée dans les broches de fonction SD et le pull-up est configuré pour éviter une série d'anomalies qui peuvent être causées par des fuites. Les clients ayant des exigences de compatibilité élevées pour les cartes SD, veuillez confirmer que le fichier drivers/mmc/host/dw_mmc.c du noyau SDK inclut la soumission « mmc : dw_mmc : Ajoutez le contrôle normal et le contrôle par pinctrl ralenti » et se référer à l'exemple suivant pour modifier votre propre noeud DTS, en ajoutant un mode par pinctrl ralenti, qui devrait être configuré selon l'utilisation réelle du tableau avec les lignes de données, click, cmd et click requises :

<!-- Source EN PDF p.24-25; unit 197 -->

```text
--- a/arch/arm/boot/dts/rv1126-evb-v10.dtsi
+++ b/arch/arm/boot/dts/rv1126-evb-v10.dtsi
    wireless_wlan: wireless-wlan {
@@ -104,9 +99,14 @@ sdmmc_pwren: sdmmc-pwren {
            rockchip,pins = <0 RK_PA1 RK_FUNC_GPIO &pcfg_pull_none>;
        };
+ sdmmc0_idle_pins: sdmmc-idle-pins {
+ rockchip,pins =
+ <3 RK_PA2 RK_FUNC_GPIO &pcfg_pull_down>,
+ <3 RK_PA3 RK_FUNC_GPIO &pcfg_pull_down>,
+ <3 RK_PA4 RK_FUNC_GPIO &pcfg_pull_down>,
+ <3 RK_PA5 RK_FUNC_GPIO &pcfg_pull_down>,
+ <3 RK_PA6 RK_FUNC_GPIO &pcfg_pull_down>,
+ <3 RK_PA7 RK_FUNC_GPIO &pcfg_pull_down>;
+ };
    };
@@ -140,21 +140,18 @@ &sdio {
 };
 &sdmmc {
    max-frequency = <200000000>;
    no-sdio;
    no-mmc;
    bus-width = <4>;
    cap-mmc-highspeed;
    cap-sd-highspeed;
    disable-wp;
- pinctrl-names = "default";
+ pinctrl-names = "normal", "idle";
    pinctrl-0 = <&sdmmc0_clk &sdmmc0_cmd &sdmmc0_det &sdmmc0_bus4>;
+ pinctrl-1 = <&sdmmc0_idle_gpios &sdmmc0_det>;
    vmmc-supply = <&vcc3v3_sd>;
    vqmmc-supply = <&vccio_sd>;
    status = "okay";
 };
```

{% endraw %}

