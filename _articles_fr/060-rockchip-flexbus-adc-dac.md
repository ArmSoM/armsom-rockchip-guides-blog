---
title: 'Guide Rockchip FLEXBUS ADC/DAC : Convertisseurs parallèles, DMA et IIO'
description: 'Guide Rockchip FLEXBUS ADC/DAC : Convertisseurs parallèles, DMA et IIO avec sections techniques complètes, code, paramètres et mises en garde sur la source.'
translation_key: 060-rockchip-flexbus-adc-dac
slug: 060-rockchip-flexbus-adc-dac
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- Rockchip
- FLEXBUS
keywords: ArmSoM Rockchip rockchip-flexbus-adc-dac
excerpt: 'Guide Rockchip FLEXBUS ADC/DAC : Convertisseurs parallèles, DMA et IIO avec sections techniques complètes, code, paramètres et mises en garde sur la source.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide Rockchip FLEXBUS ADC/DAC : Convertisseurs parallèles, DMA et IIO

Cet article technique basé sur la source complète est une référence de plateforme ArmSoM. Portée de la source : RK3576, noyau Linux 6.1. Vérifier la carte, SoC, SDK/BSP, pins et périphériques avant utilisation. Aucune validation matérielle au niveau du tableau n'a été effectuée, et le support sur tous les tableaux ArmSoM n'est pas implicite. Les sorties et les mesures sont des exemples sources, et non des résultats d'essais ArmSoM.

Le chinois suit la source chinoise ; L'anglais suit la source anglaise ; Le russe traduit entièrement le corps technique anglais. Le code, les commentaires et les sorties de commandes conservent leur langue source. L'organisme technique source ne contient aucune figure ou tableau technique indépendant ; aucun n’a été inventé.

Les deux versions sources sont V1.0.0.

**Attention opérationnelle :** la mémoire réservée, le DMA, le multiplexage des broches et les écritures sur les appareils affectent le matériel. Des commandes sont fournies pour la lecture ; aucune opération matérielle n'a été exécutée. Vérifiez le schéma, l'alimentation, la synchronisation et le périphérique réel. Tout xxx ou points de suspension dans DTS est un espace réservé source, et non une configuration complète utilisable.

**Problèmes sources :** Le §2.3.1 en anglais indique iio:device1, alors que sa commande et l'explication chinoise utilisent iio:device2. Dans les deux sources, §2.3.2 devient périphérique0 mais l'invite suivante est périphérique2. Ces valeurs d'origine sont conservées. Identifiez le DAC à l'aide de son nom de fichier avant d'écrire ; ne copiez pas aveuglément les numéros d’appareil.

Sources et réparations : [NOTES-ÉDITORIALES](/docs/rockchip-flexbus-adc-dac/EDITORIAL-NOTES.md)。Références officielles : [ArmSoM](https://docs.armsom.org/), [Rockchip Linux](https://github.com/rockchip-linux).

Tableau des versions du produit source (PDF p.2 ; portée de la source, pas de validation au niveau de la carte) :

| Jeu de puces | Version du noyau |
| --- | --- |
| RK3576 | 6.1 |

<!-- Source EN PDF p.5, block 0 -->

## 1. Mode ADC FLEXBUS {#1-flexbus-adc-mode}

<!-- Source EN PDF p.5, block 1 -->

### 1.1 Aperçu {#11-overview}

<!-- Source EN PDF p.5, block 2 -->

Le mode ADC FLEXBUS est un appareil parallèle à haute vitesse d'interface FLEXBUS1, tel que TI ADS6144 (https://www.ti.com/product/ADS6144) et ADI LTC2207 (https://www.analog.com/en/products/ltc2207.html). Les appareils ADC avec des types d'interfaces tels que SPI et I2C ne sont pas pris en charge.

<!-- Source EN PDF p.5, block 3 -->

Fréquence d'horloge jusqu'à 100MHz

<!-- Source EN PDF p.5, block 4 -->

Résolution jusqu'à 16 bits

<!-- Source EN PDF p.5, block 5 -->

### 1.2 Configuration {#12-configuration}

<!-- Source EN PDF p.5, block 6 -->

#### 1.2.1 Configuration matérielle {#121-hardware-configuration}

<!-- Source EN PDF p.5, block 7 -->

Le LSB du périphérique ADC doit être connecté à FLEXBUS1_D0, comme les ADC 10 bits à FLEXBUS1_D[9:0], les ADC 16 bits à FLEXBUS1_D[15:0]

<!-- Source EN PDF p.5, block 8 -->

Le mode esclave indique que l'appareil fournit CLK à FLEXBUS1, et le mode maître indique que FLEXBUS1 fournit CLK à l'appareil

<!-- Source EN PDF p.5, block 9 -->

#### 1.2.2 Configuration du noyau {#122-kernel-configuration}

<!-- Source EN PDF p.5, block 10 -->

Le mode FLEXBUS ADC repose sur le framework iio/adc.

<!-- Source EN PDF p.5, block 11 -->

`Device Drivers -> Multifunction device drivers -> Rockchip Flexbus`

<!-- Source EN PDF p.5, block 12 -->

`Device Drivers -> Industrial I/O support -> Analog to digital converters -> Rockchip Flexbus ADC opmode driver`

<!-- Source EN PDF p.5, block 13 -->

#### 1.2.3 Configuration du dtsi {#123-dtsi-configuration}

<!-- Source EN PDF p.5, block 14 -->

Prenez la plateforme RK3576 et la carte RK3576 TEST1, FLEXBUS1 pour ADC comme exemple.

<!-- Source EN PDF p.5, block 15 -->

En rk3576.dtsi :

<!-- Source EN PDF p.5, block 16 -->

```text
flexbus: flexbus@2a2f0000 {
    ......
    flexbus_adc: adc {
        compatible = "rockchip,flexbus-adc";
        #io-channel-cells = <0>;
        rockchip,slave-mode; // Configuring this is the slave mode, not configuring this is the master mode
        rockchip,free-sclk; // Configuring this is clock keeps output, not configuring this is clock follows data
        rockchip,auto-pad; // Default configuration
        rockchip,cpol; // Configuring this is CPOL = 1, not configuring this is 0
        rockchip,cpha; // Configuring this is CPHA = 1, not configuring this is 0
        rockchip,dfs = <16>; // data frames
        status = "disabled";
    };
    flexbus_dac: dac {
        ......
    };
};
```

<!-- Source EN PDF p.6, block 18 -->

rockchip, mode esclave: Avec la configuration de ce mode est esclave, l'appareil fournit CLK à FLEXBUS1; Sans la configuration de ce mode maître, FLEXBUS1 fournit CLK à l'appareil

<!-- Source EN PDF p.6, block 19 -->

rockchip,free-sclk : En configurant ceci, l'horloge conserve la sortie ; Sans configurer cela, l'horloge suit les données (cette configuration n'est valable qu'en mode maître)

<!-- Source EN PDF p.6, block 20 -->

rockchip,cpol, rockchip,cpha : identiques aux définitions du protocole SPI, configurées selon le chronogramme dans la fiche technique de l'appareil

<!-- Source EN PDF p.6, block 21 -->

rockchip,dfs : trames de données, prend uniquement en charge les configurations 4, 8, 16 ; Si la résolution de l'appareil n'est pas de 4, 8 ou 16, elle doit être arrondie ; Par exemple, lors de l'utilisation de périphériques ADC avec une résolution de 14 bits, rockchip, dfs doit être configuré sur 16, et seules les données de 14 bits sont obtenues via le traitement logiciel lors de la réception des données.

<!-- Source EN PDF p.6, block 22 -->

En arch/arm64/boot/dts/rockchip/rk3576-test1.dtsi :

<!-- Source EN PDF p.6, block 23 -->

```text
&flexbus {
    rockchip,flexbus0-opmode = <ROCKCHIP_FLEXBUS0_OPMODE_xxx>;
    rockchip,flexbus1-opmode = <ROCKCHIP_FLEXBUS1_OPMODE_ADC>; // FLEXBUS1 selects ADC mode
    status = "okay"; // Enable FLEXBUS
};
&flexbus_adc {
    pinctrl-names = "default";
    pinctrl-0 = <&flexbus1m4_csn &flexbus1_clk
             &flexbus1_d0 &flexbus1_d1 &flexbus1_d2 &flexbus1_d3
             &flexbus1_d4 &flexbus1_d5 &flexbus1_d6 &flexbus1_d7
             &flexbus1_d8 &flexbus1_d9 &flexbus1_d10 &flexbus1_d11
             &flexbus1m1_d12 &flexbus1m1_d13 &flexbus1m1_d14 &flexbus1m1_d15>;
// Configure IOMUX for FLEXBUS1 ADC mode
    status = "okay"; // Enable ADC mode
};
```

<!-- Source EN PDF p.7, block 24 -->

#### 1.2.4 Fichier du pilote {#124-driver-file}

<!-- Source EN PDF p.7, block 25 -->

Le fichier du pilote est drivers/iio/adc/rockchip-flexbus-adc.c.

<!-- Source EN PDF p.7, block 26 -->

rockchip_flexbus_adc_read_block() est une fonction de lecture des données du périphérique ADC. Les principales opérations sont les suivantes :

<!-- Source EN PDF p.7, block 27 -->

(1) `rockchip_flexbus_writel(rkfb, FLEXBUS_RX_NUM, num_of_dfs);`

<!-- Source EN PDF p.7, block 28 -->

Configurer le nombre de RX dans dfs (rockchip,dfs dans dtsi)

<!-- Source EN PDF p.7, block 29 -->

(2) `rockchip_flexbus_writel(rkfb, FLEXBUS_DMA_DST_ADDR0, (ulong)dst_phys >> 2);`

<!-- Source EN PDF p.7, block 30 -->

Configurer l'adresse physique du tampon dst

<!-- Source EN PDF p.7, block 31 -->

(3) `rockchip_flexbus_writel(rkfb, FLEXBUS_DMA_DST_LEN0, dst_len);`

<!-- Source EN PDF p.7, block 32 -->

Configurer la longueur du tampon dst

<!-- Source EN PDF p.7, block 33 -->

(4) `rockchip_flexbus_writel(rkfb, FLEXBUS_ENR, FLEXBUS_RX_ENR);`

<!-- Source EN PDF p.7, block 34 -->

Activer le transfert RX

<!-- Source EN PDF p.7, block 35 -->

(5) `wait_for_completion_timeout(&rkfb_adc->completion, FLEXBUS_ADC_TIMEOUT)`

<!-- Source EN PDF p.7, block 36 -->

Attendez que le transfert RX complète et génère une interruption (le gestionnaire d'interruption est rockchip_flexbus_adc_isr())

<!-- Source EN PDF p.7, block 37 -->

(6) `rockchip_flexbus_writel(rkfb, FLEXBUS_ENR, FLEXBUS_RX_DIS);`

<!-- Source EN PDF p.7, block 38 -->

Désactiver le transfert RX

<!-- Source EN PDF p.7, block 39 -->

### 1.3Interface commune {#13-common-interface}

<!-- Source EN PDF p.7, block 40 -->

#### 1.3.1 Vérifier l'appareil correspondant à FLEXBUS ADC {#131-check-the-device-corresponding-to-flexbus-adc}

<!-- Source EN PDF p.7, block 41 -->

Par exemple :

<!-- Source EN PDF p.7, block 42 -->

```text
root@rk3576-buildroot:/# cat /sys/bus/iio/devices/iio\:device0/name
2a2f0000.flexbus:adc
```

<!-- Source EN PDF p.7, block 43 -->

FLEXBUS ADC correspond à iio:device0.

<!-- Source EN PDF p.7, block 44 -->

#### 1.3.2 Obtenir la valeur ADC {#132-get-adc-value}

<!-- Source EN PDF p.7, block 45 -->

```text
root@rk3576-buildroot:/# cd /sys/bus/iio/devices/iio\:device0
root@rk3576-buildroot:/sys/bus/iio/devices/iio:device0# cat in_voltage_raw
33004
```

<!-- Source EN PDF p.8, block 46 -->

#### 1.3.3 Obtenir et modifier la fréquence d'horloge {#133-get-and-change-clock-frequency}

<!-- Source EN PDF p.8, block 47 -->

Obtenez la fréquence d'horloge :

<!-- Source EN PDF p.8, block 48 -->

```text
root@rk3576-buildroot:/# cd /sys/bus/iio/devices/iio\:device0
root@rk3576-buildroot:/sys/bus/iio/devices/iio:device0# cat in_voltage_sampling_frequency
99000000
```

<!-- Source EN PDF p.8, block 49 -->

La fréquence d'horloge actuelle est 99MHz.

<!-- Source EN PDF p.8, block 50 -->

Changer la fréquence d'horloge :

<!-- Source EN PDF p.8, block 51 -->

```text
root@rk3576-buildroot:/sys/bus/iio/devices/iio:device0# echo 25000000 > in_voltage_sampling_frequency
```

<!-- Source EN PDF p.8, block 52 -->

La fréquence d'horloge est modifiée en 25MHz。

<!-- Source EN PDF p.8, block 53 -->

Remarque :

<!-- Source EN PDF p.8, block 54 -->

Seul le mode maître supporte l'obtention et le changement de fréquence d'horloge. Le mode CLK de l'esclave provient du dispositif ADC

<!-- Source EN PDF p.8, block 55 -->

Fréquence d'horloge jusqu'à 100MHz

<!-- Source EN PDF p.8, block 56 -->

## 2. Mode DAC FLEXBUS {#2-flexbus-dac-mode}

<!-- Source EN PDF p.8, block 57 -->

### 2.1 Aperçu {#21-overview}

<!-- Source EN PDF p.8, block 58 -->

Le mode DAC FLEXBUS est des dispositifs DAC parallèles à haute vitesse à interface FLEXBUS0 tels que les ADI max5885 (https://www.analog.com/en/products/max5885.html) et ADI AD9744 (https://www.analog.com/en/products/ad9744.html). DAC les appareils avec des types d'interfaces tels que SPI et I2C ne sont pas pris en charge.

<!-- Source EN PDF p.8, block 59 -->

Fréquence d'horloge jusqu'à 100MHz

<!-- Source EN PDF p.8, block 60 -->

Résolution jusqu'à 16 bits

<!-- Source EN PDF p.8, block 61 -->

### 2.2 Configuration {#22-configuration}

<!-- Source EN PDF p.8, block 62 -->

#### 2.2.1 Configuration matérielle {#221-hardware-configuration}

<!-- Source EN PDF p.8, block 63 -->

Le LSB du dispositif DAC doit être connecté à FLEXBUS0_D0, comme 10-Bit DAC à FLEXBUS0_D[9:0], 16-Bit DAC à FLEXBUS0_D[15:0]

<!-- Source EN PDF p.9, block 64 -->

#### 2.2.2 Configuration du noyau {#222-kernel-configuration}

<!-- Source EN PDF p.9, block 65 -->

Le mode FLEXBUS DAC s'appuie sur le framework iio/dac.

<!-- Source EN PDF p.9, block 66 -->

`Device Drivers -> Multifunction device drivers -> Rockchip Flexbus`

<!-- Source EN PDF p.9, block 67 -->

`Device Drivers -> Industrial I/O support -> Digital to analog converters -> Rockchip Flexbus DAC opmode driver`

<!-- Source EN PDF p.9, block 68 -->

#### 2.2.3 Configuration du dtsi {#223-dtsi-configuration}

<!-- Source EN PDF p.9, block 69 -->

Prenez la plate-forme RK3576 et la carte RK3576 TEST1, FLEXBUS0 pour DAC comme exemple.

<!-- Source EN PDF p.9, block 70 -->

En rk3576.dtsi :

<!-- Source EN PDF p.9, block 71 -->

```text
flexbus: flexbus@2a2f0000 {
    ......
    flexbus_adc: adc {
        ......
    };
    flexbus_dac: dac {
        compatible = "rockchip,flexbus-dac";
        #io-channel-cells = <0>;
        rockchip,free-sclk; // Configuring this is clock keeps output, not configuring this is clock follows data
        rockchip,cpol; // Configuring this is CPOL = 1, not configuring this is 0
        rockchip,cpha; // Configuring this is CPHA = 1, not configuring this is 0
        rockchip,dfs = <16>; // data frames
        status = "disabled";
    };
};
```

<!-- Source EN PDF p.9, block 72 -->

rockchip,free-sclk : En configurant ceci, l'horloge conserve la sortie ; Sans configurer cela, l'horloge suit les données

<!-- Source EN PDF p.9, block 73 -->

rockchip,cpol, rockchip,cpha : identiques aux définitions du protocole SPI, configurées selon le chronogramme dans la fiche technique de l'appareil

<!-- Source EN PDF p.9, block 74 -->

rockchip,dfs : trames de données, prend uniquement en charge les configurations 4, 8, 16 ; Si la résolution de l'appareil n'est pas de 4, 8 ou 16, elle doit être arrondie ; Par exemple, lors de l'utilisation de périphériques DAC avec une résolution de 14 bits, rockchip,dfs doit être configuré sur 16 et les bits 15 et 14 des données envoyées sont remplacés par 0.

<!-- Source EN PDF p.9, block 75 -->

En arch/arm64/boot/dts/rockchip/rk3576-test1.dtsi :

<!-- Source EN PDF p.9, block 76 -->

```text
&flexbus {
    rockchip,flexbus0-opmode = <ROCKCHIP_FLEXBUS0_OPMODE_DAC>; // FLEXBUS0 selects DAC mode
    rockchip,flexbus1-opmode = <ROCKCHIP_FLEXBUS1_OPMODE_xxx>;
    status = "okay"; // Enable FLEXBUS
};
&flexbus_dac {
    pinctrl-names = "default";
    pinctrl-0 = <&flexbus0m4_csn &flexbus0_clk
             &flexbus0_d0 &flexbus0_d1 &flexbus0_d2 &flexbus0_d3
             &flexbus0_d4 &flexbus0_d5 &flexbus0_d6 &flexbus0_d7
             &flexbus0_d8 &flexbus0_d9 &flexbus0_d10 &flexbus0_d11
             &flexbus0_d12 &flexbus0m0_d13 &flexbus0m0_d14 &flexbus0m0_d15>;
// Configure IOMUX for FLEXBUS0 DAC mode
    status = "okay"; // Enable DAC mode
};
```

<!-- Source EN PDF p.10, block 78 -->

#### 2.2.4 Fichier du pilote {#224-driver-file}

<!-- Source EN PDF p.10, block 79 -->

Le fichier du pilote est drivers/iio/dac/rockchip-flexbus-dac.c.

<!-- Source EN PDF p.10, block 80 -->

rockchip_flexbus_dac_write_block() est une fonction d'envoi de données à l'appareil DAC. Les principales opérations sont les suivantes :

<!-- Source EN PDF p.10, block 81 -->

(1) `rockchip_flexbus_writel(rkfb, FLEXBUS_TX_NUM, num_of_dfs);`

<!-- Source EN PDF p.10, block 82 -->

Configurer le nombre de TX dans dfs (rockchip,dfs dans dtsi)

<!-- Source EN PDF p.10, block 83 -->

(2) `rockchip_flexbus_writel(rkfb, FLEXBUS_TXWAT_START, val);`

<!-- Source EN PDF p.10, block 84 -->

Configurer la ligne de flottaison

<!-- Source EN PDF p.10, block 85 -->

(3) `rockchip_flexbus_writel(rkfb, FLEXBUS_DMA_SRC_ADDR0, (ulong)src_phys >> 2);`

<!-- Source EN PDF p.10, block 86 -->

Configurer l'adresse physique du tampon src

<!-- Source EN PDF p.10, block 87 -->

(4) `rockchip_flexbus_writel(rkfb, FLEXBUS_DMA_SRC_LEN0, src_len);`

<!-- Source EN PDF p.10, block 88 -->

Configurer la longueur du tampon src

<!-- Source EN PDF p.10, block 89 -->

(5) `rockchip_flexbus_writel(rkfb, FLEXBUS_ENR, FLEXBUS_TX_ENR);`

<!-- Source EN PDF p.10, block 90 -->

Activer le transfert TX

<!-- Source EN PDF p.10, block 91 -->

(6) `wait_for_completion_timeout(&rkfb_dac->completion, FLEXBUS_DAC_TIMEOUT)`

<!-- Source EN PDF p.10, block 92 -->

Attendez que le transfert TX complète et génère une interruption (le gestionnaire d'interruption est rockchip_flexbus_dac_isr())

<!-- Source EN PDF p.10, block 93 -->

(7) `rockchip_flexbus_writel(rkfb, FLEXBUS_ENR, FLEXBUS_TX_DIS);`

<!-- Source EN PDF p.10, block 94 -->

Désactiver le transfert TX

<!-- Source EN PDF p.10, block 95 -->

### 2.3 Interface commune {#23-common-interface}

<!-- Source EN PDF p.10, block 96 -->

#### 2.3.1 Vérifier l'appareil correspondant au FLEXBUS DAC {#231-check-the-device-corresponding-to-flexbus-dac}

<!-- Source EN PDF p.10, block 97 -->

Par exemple :

<!-- Source EN PDF p.10, block 98 -->

```text
root@rk3576-buildroot:/# cat /sys/bus/iio/devices/iio\:device2/name
2a2f0000.flexbus:dac
```

<!-- Source EN PDF p.11, block 99 -->

FLEXBUS DAC correspond à iio:device1.

<!-- Source EN PDF p.11, block 100 -->

#### 2.3.2 Envoyer des données au DAC {#232-send-data-to-dac}

<!-- Source EN PDF p.11, block 101 -->

```text
root@rk3576-buildroot:/# cd /sys/bus/iio/devices/iio\:device0
root@rk3576-buildroot:/sys/bus/iio/devices/iio:device2# echo 16383 > out_voltage_raw
```

<!-- Source EN PDF p.11, block 102 -->

#### 2.3.3 Obtenir et modifier la fréquence d'horloge {#233-get-and-change-clock-frequency}

<!-- Source EN PDF p.11, block 103 -->

Obtenez la fréquence d'horloge :

<!-- Source EN PDF p.11, block 104 -->

```text
root@rk3576-buildroot:/# cd /sys/bus/iio/devices/iio\:device2
root@rk3576-buildroot:/sys/bus/iio/devices/iio:device2# cat out_voltage_sampling_frequency
99000000
```

<!-- Source EN PDF p.11, block 105 -->

La fréquence d'horloge actuelle est 99MHz.

<!-- Source EN PDF p.11, block 106 -->

Changer la fréquence d'horloge :

<!-- Source EN PDF p.11, block 107 -->

```text
root@rk3576-buildroot:/sys/bus/iio/devices/iio:device2# echo 25000000 > out_voltage_sampling_frequency
```

<!-- Source EN PDF p.11, block 108 -->

La fréquence d'horloge est modifiée en 25MHz。

<!-- Source EN PDF p.11, block 109 -->

Remarque :

<!-- Source EN PDF p.11, block 110 -->

Fréquence d'horloge jusqu'à 100MHz

{% endraw %}
