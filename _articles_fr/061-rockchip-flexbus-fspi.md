---
title: 'Guide Rockchip FLEXBUS FSPI : SPI NOR Flash, noyau et DTS'
description: 'Guide Rockchip FLEXBUS FSPI : SPI NOR Flash, Kernel et DTS avec sections techniques complètes, code, paramètres et mises en garde sur la source.'
translation_key: 061-rockchip-flexbus-fspi
slug: 061-rockchip-flexbus-fspi
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- Rockchip
- FLEXBUS
keywords: ArmSoM Rockchip rockchip-flexbus-fspi
excerpt: 'Guide Rockchip FLEXBUS FSPI : SPI NOR Flash, Kernel et DTS avec sections techniques complètes, code, paramètres et mises en garde sur la source.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide Rockchip FLEXBUS FSPI : SPI NOR Flash, noyau et DTS

Cet article technique complet basé sur la source est une référence de la plateforme ArmSoM. Portée source : SoC prenant en charge FLEXBUS selon la source ; le support de la carte reste à vérifier, noyau Linux 6.1. Vérifiez la carte réelle, le SoC, la branche SDK/BSP, les broches et les périphériques avant utilisation. Aucune validation matérielle au niveau de la carte n'a été effectuée et la prise en charge sur toutes les cartes ArmSoM n'est pas implicite. Les sorties et les mesures sont des exemples de sources, et non des résultats de tests ArmSoM.

Le chinois suit la source chinoise ; L'anglais suit la source anglaise ; Le russe traduit entièrement le corps technique anglais. Le code, les commentaires et les sorties de commandes conservent leur langue source. L'organisme technique source ne contient aucune figure ou tableau technique indépendant ; aucun n’a été inventé.

Les deux versions sources sont V1.0.0.

**Attention opérationnelle :** la mémoire réservée, le DMA, le multiplexage des broches et les écritures sur les appareils affectent le matériel. Des commandes sont fournies pour la lecture ; aucune opération matérielle n'a été exécutée. Vérifiez le schéma, l'alimentation, la synchronisation et le périphérique réel. Tout xxx ou points de suspension dans DTS est un espace réservé source, et non une configuration complète utilisable.

Sources et réparations : [NOTES-ÉDITORIALES](/docs/rockchip-flexbus-fspi/EDITORIAL-NOTES.md)。Références officielles : [ArmSoM](https://docs.armsom.org/), [Rockchip Linux](https://github.com/rockchip-linux).

Tableau des versions du produit source (PDF p.2 ; portée de la source, pas de validation au niveau de la carte) :

| Jeu de puces | Version du noyau |
| --- | --- |
| Tous les SOC prennent en charge FLEXBUS | 6.1 |

<!-- Source EN PDF p.5, block 0 -->

## 1. Mode FSPI FLEXBUS {#1-flexbus-fspi-mode}

<!-- Source EN PDF p.5, block 1 -->

### 1.1 Aperçu {#11-overview}

<!-- Source EN PDF p.5, block 2 -->

Le mode FLEXBUS FSPI fait référence à la mise en œuvre des fonctions correspondantes en simulant RK FSPI (Flexible Serial Peripheral Interface) via FLEXBUS, telles que :

<!-- Source EN PDF p.5, block 3 -->

Sortie ligne unique/entrée quatre lignes, répondant à la configuration typique du pilote Linux MTD Quad SPI Flash

<!-- Source EN PDF p.5, block 4 -->

La caractéristique clé :

<!-- Source EN PDF p.5, block 5 -->

Une fréquence d'horloge jusqu'à 100MHz

<!-- Source EN PDF p.5, block 6 -->

### 1.2 Configuration {#12-configuration}

<!-- Source EN PDF p.5, block 7 -->

#### 1.2.1 Configuration du noyau {#121-kernel-configuration}

<!-- Source EN PDF p.5, block 8 -->

Le mode FLEXBUS FSPI est implémenté par le pilote de structure SPI standard et implémente uniquement la structure spi-mem, prenant en charge le Flash SPI externe ou les périphériques prenant en charge le protocole spi-mem :

<!-- Source EN PDF p.5, block 9 -->

```text
CONFIG_SPI=y
CONFIG_SPI_ROCKCHIP_FLEXBUS_FSPI=y
```

<!-- Source EN PDF p.5, block 10 -->

#### 1.2.2 Configuration DTS {#122-dts-configuration}

<!-- Source EN PDF p.5, block 11 -->

En prenant le sous-périphérique flash externe SPI Nor comme exemple :

<!-- Source EN PDF p.5, block 12 -->

```text
&flexbus {
    rockchip,flexbus0-opmode = <ROCKCHIP_FLEXBUS0_OPMODE_SPI>;
    rockchip,flexbus1-opmode = <ROCKCHIP_FLEXBUS1_OPMODE_NULL>;
    status = "okay";
};
&flexbus_fspi {
    pinctrl-names = "default";
    pinctrl-0 = <&flexbus0m1_pins &flexbus0_clk_pins
                 &flexbus0_d0_pins &flexbus0_d1_pins
                 &flexbus0_d2_pins &flexbus0_d3_pins>;
    status = "okay";
    flash@0 {
        compatible = "jedec,spi-nor";
        reg = <0>;
        spi-max-frequency = <100000000>;
        spi-rx-bus-width = <4>;
        spi-tx-bus-width = <1>;
    };
};
```

<!-- Source EN PDF p.6, block 14 -->

Explication :

<!-- Source EN PDF p.6, block 15 -->

mode_bits est SPI_RX_QUAD:

<!-- Source EN PDF p.6, block 16 -->

Il prend en charge la configuration de spi-rx-bus-width sur 4

<!-- Source EN PDF p.6, block 17 -->

La configuration par défaut est le mode SPI 0, le mode MSB, les paramètres pertinents du dts ne sont pas réglables, veuillez vous référer au manuel du contrôleur pour un développement ultérieur

<!-- Source EN PDF p.6, block 18 -->

#### 1.2.3 Fichier du pilote {#123-driver-file}

<!-- Source EN PDF p.6, block 19 -->

Le fichier du pilote est drivers/spi/spi-rockchip-flexbus-fspi.c .

{% endraw %}
