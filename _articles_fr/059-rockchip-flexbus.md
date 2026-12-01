---
title: 'Guide Rockchip FLEXBUS : modes de fonctionnement, configuration du noyau et du DTS'
description: 'Guide Rockchip FLEXBUS : modes de fonctionnement, configuration du noyau et DTS avec sections techniques complètes, code, paramètres et mises en garde sur la source.'
translation_key: 059-rockchip-flexbus
slug: 059-rockchip-flexbus
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- Rockchip
- FLEXBUS
keywords: ArmSoM Rockchip rockchip-flexbus
excerpt: 'Guide Rockchip FLEXBUS : modes de fonctionnement, configuration du noyau et DTS avec sections techniques complètes, code, paramètres et mises en garde sur la source.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide Rockchip FLEXBUS : modes de fonctionnement, configuration du noyau et du DTS

Cet article technique basé sur la source complète est une référence de plateforme ArmSoM. Portée de la source : RK3576, noyau Linux 6.1. Vérifier la carte, SoC, SDK/BSP, pins et périphériques avant utilisation. Aucune validation matérielle au niveau du tableau n'a été effectuée, et le support sur tous les tableaux ArmSoM n'est pas implicite. Les sorties et les mesures sont des exemples sources, et non des résultats d'essais ArmSoM.

Le chinois suit la source chinoise ; L'anglais suit la source anglaise ; Le russe traduit entièrement le corps technique anglais. Le code, les commentaires et les sorties de commandes conservent leur langue source. L'organisme technique source ne contient aucune figure ou tableau technique indépendant ; aucun n’a été inventé.

Les deux versions sources sont V1.0.0.

**Attention opérationnelle :** la mémoire réservée, le DMA, le multiplexage des broches et les écritures sur les appareils affectent le matériel. Des commandes sont fournies pour la lecture ; aucune opération matérielle n'a été exécutée. Vérifiez le schéma, l'alimentation, la synchronisation et le périphérique réel. Tout xxx ou points de suspension dans DTS est un espace réservé source, et non une configuration complète utilisable.

Sources et réparations : [NOTES-ÉDITORIALES](/docs/rockchip-flexbus/EDITORIAL-NOTES.md)。Références officielles : [ArmSoM](https://docs.armsom.org/), [Rockchip Linux](https://github.com/rockchip-linux).

Tableau des versions du produit source (PDF p.2 ; portée de la source, pas de validation au niveau de la carte) :

| Jeu de puces | Version du noyau |
| --- | --- |
| RK3576 | 6.1 |

<!-- Source EN PDF p.5, block 0 -->

## 1. Aperçu général de FLEXBUS {#1-flexbus-overview}

<!-- Source EN PDF p.5, block 1 -->

Le module FLEXBUS se compose de deux parties : FLEXBUS0 et FLEXBUS1. FLEXBUS0 prend en charge TX, et TX alors RX est pris en charge dans certains modes. FLEXBUS1 prend en charge seulement RX. FLEXBUS0 et FLEXBUS1 peuvent se connecter à un seul périphérique respectivement. Vous pouvez utiliser FLEXBUS0 et FLEXBUS1, ou vous pouvez utiliser uniquement FLEXBUS0 ou FLEXBUS1.

<!-- Source EN PDF p.5, block 2 -->

FLEXBUS0 prend en charge les modes suivants:

<!-- Source EN PDF p.5, block 3 -->

1\. Parallèle à grande vitesse DAC (DAC pour les courts)

<!-- Source EN PDF p.5, block 4 -->

2\. Emuler le protocole SPI, principalement utilisé pour la transmission SPI Single/Quad, prend en charge l'écran externe SPI Flash et QSPI

<!-- Source EN PDF p.5, block 5 -->

FLEXBUS1 prend en charge les modes suivants:

<!-- Source EN PDF p.5, block 6 -->

1\. ADC parallèle à grande vitesse (ADC pour les courts)

<!-- Source EN PDF p.5, block 7 -->

2\. DVP

<!-- Source EN PDF p.5, block 8 -->

FLEXBUS0 et FLEXBUS1 ont chacun 1 broches de données CLK, 1 CSn et 16 broches de données. Les broches réelles qui peuvent être utilisées dépendent des limites de la plate-forme et de la configuration IOMUX.

<!-- Source EN PDF p.5, block 9 -->

## 2. Utilisation de FLEXBUS {#2-use-of-flexbus}

<!-- Source EN PDF p.5, block 10 -->

### 2.1 Configuration du noyau {#21-kernel-configuration}

<!-- Source EN PDF p.5, block 11 -->

`Device Drivers -> Multifunction device drivers -> Rockchip Flexbus`

<!-- Source EN PDF p.5, block 12 -->

### 2.2 configuration dtsi {#22-dtsi-configuration}

<!-- Source EN PDF p.5, block 13 -->

Prenez la plate-forme RK3576 et la carte RK3576 TEST1, FLEXBUS0 pour DAC, FLEXBUS1 pour ADC comme exemple.

<!-- Source EN PDF p.5, block 14 -->

En rk3576.dtsi :

<!-- Source EN PDF p.5, block 15 -->

```text
flexbus: flexbus@2a2f0000 {
    compatible = "rockchip,rk3576-flexbus";
    reg = <0x0 0x2a2f0000 0x0 0x200>;
    interrupts = <GIC_SPI 369 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&cru CLK_HSGPIO_TX>, <&cru CLK_HSGPIO_RX>,
    <&cru ACLK_HSGPIO>, <&cru HCLK_HSGPIO>;
    clock-names = "tx_clk_flexbus", "rx_clk_flexbus",
    "aclk_flexbus", "hclk_flexbus";
    rockchip,grf = <&ioc_grf>; // GRF needs to be configured for FLEXBUS
    status = "disabled";
    flexbus_adc: adc {
        ......
    };
    flexbus_dac: dac {
        ......
    };
};
```

<!-- Source EN PDF p.6, block 17 -->

Modifier la configuration du nœud enfant (par exemple flexbus_adc et flexbus_dac) en fonction du mode requis. Pour plus de détails, voir les documents correspondant à chaque mode. D'autres configurations ne doivent généralement pas être modifiées.

<!-- Source EN PDF p.6, block 18 -->

En arch/arm64/boot/dts/rockchip/rk3576-test1.dtsi :

<!-- Source EN PDF p.6, block 19 -->

```text
&flexbus {
    rockchip,flexbus0-opmode = <ROCKCHIP_FLEXBUS0_OPMODE_DAC>; // FLEXBUS0 selects DAC mode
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

<!-- Source EN PDF p.6, block 20 -->

Réglez "rockchip,flexbus0-opmode" et "rockchip,flexbus1-opmode" sur les modes réels utilisés par FLEXBUS0 et FLEXBUS1. Le mode est défini dans include/dt-bindings/mfd/rockchip-flexbus.h. Si ce n'est pas utilisé, définissez-le à ROCKCHIP_FLEXBUS0_OPMODE_NULL ou ROCKCHIP_FLEXBUS1_OPMODE_NULL .

<!-- Source EN PDF p.7, block 21 -->

### 2.3 Fichier du pilote {#23-driver-file}

<!-- Source EN PDF p.7, block 22 -->

Le fichier du pilote est drivers/mfd/rockchip-flexbus.c. Seules les opérations de base telles que la lecture/écriture du registre et l'initialisation sont incluses ici. Les codes de chaque mode se trouvent dans les cadres correspondants. Veuillez vous référer aux documentations correspondantes pour chaque mode.

{% endraw %}
