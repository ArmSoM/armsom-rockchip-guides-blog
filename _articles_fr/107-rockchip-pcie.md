---
title: 'Guide de développement de PCIe Rockchip: Ressources, DTS, EP, DMA, Débogue et dépannage'
description: 'Guide du développeur de l''IPCe Rockchip: Ressources, DTS, EP, DMA, Débogage et dépannage — V6.29.0'
excerpt: 'Guide du développeur de l''IPCe Rockchip: Ressources, DTS, EP, DMA, Débogage et dépannage — V6.29.0'
translation_key: 107-rockchip-pcie
slug: 107-rockchip-pcie
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- PCIe
- DMA
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide de développement de PCIe Rockchip: Ressources, DTS, EP, DMA, Débogue et dépannage

Référence de la plateforme Rockchip, source V6.29.0. Vérifier la conception réelle de la carte ArmSoM SoC, PCIe câblage/PHY, SDK/BSP, noyau, périphérique et de puissance; cela ne certifie pas le support universel de la carte. Des exemples, des registres et des correctifs sont du matériel source, et non de la validation matérielle ArmSoM. Le chinois utilise des chiffres chinois; d'autres langues utilisent des chiffres anglais.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

## Couverture de la puce source et du noyau {#source-chip-and-kernel-coverage}

<!-- Source PDF p.2: technical product-version table, not audience/revision history -->

| Puce | Version du noyau |
| --- | --- |
| RK1808 | 4.4, 4.19 |
| RK3528 | 4.19, 5.10, 6.1 |
| RK3562 | 5.10, 6.1 |
| RK3566/RK3568 | 4.19, 5.10, 6.1 |
| RK3576 | 6.1 |
| RK3588 | 5.4, 5.10, 6.1 |

RK3399 utilise un autre contrôleur PCIe IP et est en dehors de ce guide; se référer à Rockchip_RK3399_Developer_Guide_PCIe_CN.

<!-- en PDF p.11 -->

## 1. Introduction de la ressource de puce {#1-chip-resource-introduction}

<!-- en PDF p.11 -->

Pour les plages d'adresses des espaces BAR (Base Address Register) que chaque contrôleur peut attribuer à l'intérieur de la puce, veuillez consulter la section Cartographie interne des adresses dans le chapitre PCIe du MRT de la puce concernée (Manuel de référence technique). Le mot clé à rechercher est PCIe Outbound Memory . Chaque tableau correspondant de contrôleur comprend l'adresse de départ (Adresse de base) et la taille totale (Longueur de l'adresse) pour les BAR 32 bits et les BAR 64 bits. Remarque : L'espace de configuration périphérique, l'espace d'entrée/sortie et l'espace mémoire (MEM) partagent ce segment d'adresses, et l'espace MEM ne supporte pas la pré-installation.

<!-- en PDF p.11 -->

### 1.1 RK1808 {#11-rk1808}

<!-- en PDF p.11 -->

| Ressources | Mode | Séparer la voie | DMA | IOMMU | ASPM | Remarques | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 2 voies | RC/EP | Non | 2 canaux de lecture + 2 canaux d'écriture | Non | L0s/L1 | Horloge interne | 65535 |

<!-- en PDF p.11 -->

### 1.2 RK3528 {#12-rk3528}

<!-- en PDF p.11 -->

| Ressources | Mode | Séparer la voie | DMA | IOMMU | ASPM | Remarques | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1 voie | RC seulement | Non | Non | Non | ALL | Horloge interne | 32 |

<!-- en PDF p.11 -->

### 1.3 RK3562 {#13-rk3562}

<!-- en PDF p.11 -->

| Ressources | Mode | Séparer la voie | DMA | IOMMU | ASPM | Remarques | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1 voie | RC seulement | Non | Non | Non | ALL | Horloge interne | 32 |

<!-- en PDF p.12 -->

### 1.4 RK3566 {#14-rk3566}

<!-- en PDF p.12 -->

| Ressources | Mode | Séparer la voie | DMA | IOMMU | ASPM | Remarques | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1 voie | RC seulement | Non | Non | Non | L0s/L1 | Horloge interne | 65535 |

<!-- en PDF p.12 -->

### 1.5 RK3568 {#15-rk3568}

<!-- en PDF p.12 -->

#### 1.5.1 Contrôleur {#151-controller}

<!-- en PDF p.12 -->

| Ressources | Mode | Séparer la voie | DMA | IOMMU | ASPM | Remarques | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1 voie | RC seulement | Non | Non | Non | L0s/L1 | Horloge interne | 65535 |
| PCIe Gen3 x 2 voies | RC/EP | 1 voie RC + 1 voie RC | 2 Canaux de lecture + 2 Canaux d'écriture | Non | ALL | Oscillateur externe, Supporte uniquement pcie30phy | 65535 |
| PCIe Gen3 x 1 voie | RC | 1 voie RC | Non | Non | ALL | Oscillateur externe, Supporte uniquement pcie30phy | 65535 |

<!-- en PDF p.12 -->

#### 1.5.2 PHY {#152-phy}

<!-- en PDF p.12 -->

| Ressources | Numéro DTS | Horloge de référence | Séparer | Capacité de Combo |
| --- | --- | --- | --- | --- |
| Pcie30phy | phy@fe8c0000 | Externe | 2Lane: Par défaut 1Lane + 1Lane: puce à roche, bifurcation | PCIe Exclusive |
| combphy2_psq | phy@fe840000 | Interne/externe | - | Combo avec SATA/RGMII |

<!-- en PDF p.12 -->

Explication : la configuration par défaut de pcie30phy 2Lane est PCIe Gen3 x 2 lane, après scission, les contrôleurs "PCIe Gen3 x 2 lane" et "PCIe Gen3 x 1 lane" ont chacun 1Lane. pcie30phy prend en charge l'architecture de refclk séparée de SRNS No SSC, référence de configuration à la

<!-- en PDF p.13 -->

Annexe « RK3568 pcie30phy SRNS Patch », il est recommandé d'assurer la cohérence des signaux au moyen de trousses de mesure des signaux et de tests de contrainte périphérique.

<!-- en PDF p.13 -->

### 1.6 RK3576 {#16-rk3576}

<!-- en PDF p.13 -->

| Ressources | Mode | Partage de la voie pris en charge | Appui au DMA | OIMMU appuyée | ASPM pris en charge | Remarques | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1 voie | RC seulement | Non | Non | Oui | ALL | Horloge interne | 32 |
| PCIe Gen2 x 1 voie | RC seulement | Non | Non | Oui | ALL | Horloge interne | 32 |

<!-- en PDF p.13 -->

### 1.7 RK3588 {#17-rk3588}

<!-- en PDF p.13 -->

Le RK3588 dispose de cinq contrôleurs PCIe, qui partagent la même IP matérielle mais ont des configurations différentes. Un des contrôleurs en mode DM à 4 voies peut être utilisé comme un Endpoint (EP), tandis que les autres contrôleurs à 2 voies et trois contrôleurs à 1 voies ne peuvent fonctionner que comme des complexes racine (RC). Le RK3588 est équipé de deux types de PCIe PHYs. Un type est le PCIe 3.0 PHY, qui comprend deux ports avec un total de quatre voies. L'autre type est le PCIe 2.0 PHY, qui se compose de trois unités, chacune avec une seule Lane, et ils sont utilisés en conjonction avec SATA et USB. Le PCIe 3.0 à 4 voies peut être divisé en fonction des besoins réels. Après la séparation, les contrôleurs correspondants doivent être configurés correctement et toutes les configurations sont complétées dans l'arbre de périphérique source (DTS) sans avoir à modifier le pilote. Limites d'utilisation :

<!-- en PDF p.13 -->

1. Après avoir divisé le PCIe 3.0 PHY, le contrôleur PCIe 3.0 x4 ne peut être jumelé à fixe avec le port0 du PCIe 3.0 PHY lorsqu'il fonctionne en mode 2 voies, et ne peut être jumelé à fixe avec le port0 lane0 qu'en mode 1 voies;

<!-- en PDF p.13 -->

2. Après avoir divisé le PCIe 3.0 PHY, le contrôleur PCIe 3.0 x2 ne peut être jumelé à fixe avec le port1 du PCIe 3.0 PHY lorsqu'il fonctionne en mode 2 voies et ne peut être jumelé à fixe avec le port1 lane0 qu'en mode 1 voies;

<!-- en PDF p.13 -->

3. Lorsque le PCIe 3.0 PHY est divisé en quatre unités à 1 voies, la voie1 port0 du PCIe 3 PHY ne peut être jumelée à un contrôleur PCIe 2 x1 l0 et le port1 line1 ne peut être jumelé à un contrôleur PCIe 2 x1 l1;

<!-- en PDF p.13 -->

4. Le contrôleur PCIe 3.0 x4 fonctionnant en mode EP peut utiliser le mode 4 voies ou le mode 2 voies avec le port0 du PCIe 3.0 PHY, et les deux voies de port1 du PCIe 3.0 PHY peuvent être utilisées comme RC pour coopérer avec d'autres contrôleurs. Par défaut, lorsqu'il utilise une horloge commune comme horloge de référence, il n'est pas possible que la voie0 du port PCIe 3.0 PHY fonctionne en mode EP tandis que la voie1 fonctionne en mode RC pour coopérer avec d'autres contrôleurs, parce que les deux voies de Port0 partagent une horloge de référence commune et que l'utilisation simultanée de l'horloge par RC et EP peut causer des conflits.

<!-- en PDF p.13 -->

5. Si un seul port du RK3588 PCIe 3.0 PHY est utilisé, l'autre port doit encore être alimenté, et d'autres signaux comme refclk peuvent être mis à la terre.

<!-- en PDF p.14 -->

![Chiffre original en anglais — 14](/docs/rockchip-pcie/assets/en-p014-figure-01.webp)

* Figure originale anglaise — 14*

<!-- en PDF p.15 -->

#### 1.7.1 Contrôleur {#171-controller}

<!-- en PDF p.15 -->

| Ressources | Mode | Numéro DTS | PHY disponible | DMA interne | Appui à l'ASPM | Appui à l ' IOMMU | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen3 x 4 voies | RC/EP | pcie3x4: pcie@fe150000 | Pcie30phy | 2 canaux de lecture + 2 canaux d'écriture | ALL | Oui | 63353 |
| PCIe Gen3 x 2 voies | RC seulement | pcie3x2: pcie@fe160000 | Pcie30phy | Non | ALL | Oui | 63353 |
| PCIe Gen3 x 1 voie | RC seulement | pcie2x1l0: pcie@fe170000 | Pcie30phy, combphy1_ps | Non | ALL | Oui | 63353 |
| PCIe Gen3 x 1 voie | RC seulement | pcie2x1l1: pcie@fe180000 | Pcie30phy, combphy2_psu | Non | ALL | Oui | 63353 |
| PCIe Gen3 x 1 voie | RC seulement | pcie2x1l2: pcie@fe190000 | combphy0_ps | Non | ALL | Oui | 63353 |

<!-- en PDF p.15 -->

#### 1.7.2 PHY {#172-phy}

<!-- en PDF p.15 -->

| Ressources | Numéro DTS | Horloge de référence | Séparer | Soutien Combo |
| --- | --- | --- | --- | --- |
| Pcie30phy | phy@fee80000 | Externe | 4Lane1: PHY_MODE_PCIE_AGGREGATION 2Lane+2Lane: PHY_MODE_PCIE_NANBNB 2Lane+1Lane+1Lane: PHY_MODE_PCIE_NANBBI 1Lane4: PHY_MODE_PCIE_NABIBI | PCIe spécifique |
| combphy0_ps | phy@fee00000 | Interne/externe | - | Combiné avec SATA |
| combphy1_ps | phy@fee10000 | Interne/externe | - | Combiné avec SATA |
| combphy2_psu | phy@fee20000 | Interne/externe | - | Combiné avec SATA/USB3 |

<!-- en PDF p.15 -->

Explication : pcie30phy ne supporte pas l'architecture de refclk séparée.

<!-- en PDF p.15 -->

### 1.8 RK3588S {#18-rk3588s}

<!-- en PDF p.15 -->

L'interface PCIe de RK3588S est relativement simple, avec 2 contrôleurs mono-voie et 2 comboPHYs mono-voie qui peuvent être utilisés pour PCIe 2.0, avec une relation de correspondance un à un.

<!-- en PDF p.16 -->

#### 1.8.1 Contrôleur {#181-controller}

<!-- en PDF p.16 -->

| Ressources | Mode | Numéro DTS | PHY disponible | DMA interne | ASPM | IOMMU | MSI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PCIe Gen3 x 1 voie | RC seulement | pcie2x1l1: pcie@fe180000 | combphy2_psu | Non | ALL | Oui | 65535 |
| PCIe Gen3 x 1 voie | RC seulement | pcie2x1l2: pcie@fe190000 | combphy0_ps | Non | ALL | Oui | 65535 |

<!-- en PDF p.16 -->

#### 1.8.2 PHY {#182-phy}

<!-- en PDF p.16 -->

| Ressources | Numéro DTS | Horloge de référence | Séparer | Combo avec SATA/USB3 |
| --- | --- | --- | --- | --- |
| combphy0_ps | phy@fee00000 | Interne/externe | - | Combiné avec SATA |
| combphy2_psu | phy@fee20000 | Interne/externe | - | Combiné avec SATA/USB3 |

<!-- en PDF p.16 -->

## 2. Configuration DTS {#2-dts-configuration}

<!-- en PDF p.16 -->

### 2.1 Points clés de la configuration {#21-configuration-key-points}

<!-- en PDF p.16 -->

La configuration de PCIe est pour la plupart fixe, et il n'y a pas beaucoup de variables qui doivent être configurées au niveau du tableau DTS. Pour la configuration, se référer aux points clés suivants:

<!-- en PDF p.16 -->

1. Contrôleur/PHY Activer : Après avoir déterminé le schéma, activez le contrôleur et le PHY corrects selon le schéma. Notez que l'index du contrôleur et du PHY peut ne pas être assorti séquentiellement, comme le PCIe2x1l0 de RK3588 ne correspond pas au combphy0_ps;

<!-- en PDF p.16 -->

2. Contrôleur: Certains contrôleurs (comme les PCIe2x1l0 et PCIe2x1l1) de RK3588 ont plus d'une option PHY, configurez correctement le "phys" selon la conception du schéma;

<!-- en PDF p.16 -->

3. Contrôleur: En tant que RC, il est généralement nécessaire de configurer "reset-gpios", qui correspond au signal "PERSTn" de PCIE dans le schéma;

<!-- en PDF p.16 -->

4. Contrôleur: En tant que RC, il peut être nécessaire de configurer "vpcie3v3-approvisionnement", qui correspond au régulateur fixe contrôlé par le signal gpio "PWREN" de PCIE;

<!-- en PDF p.16 -->

5. Contrôleur: Lorsqu'il est utilisé comme EP, il est nécessaire de modifier "compatible" à la chaîne correspondante pour le mode EP;

<!-- en PDF p.16 -->

6. PHY: Le PCIe30phy a un total de 4 voies, qui peuvent être utilisées séparément, et il est nécessaire de configurer correctement le mode "rockchip, ppie30-phymode" selon le schéma.

<!-- en PDF p.17 -->

### 2.2 Configuration des DTS RK1808 {#22-rk1808-dts-configuration}

<!-- en PDF p.17 -->

La configuration DTS pour RK1808, tous les modes d'implémentation ont des exemples dans le code evb du SDK qui peuvent être référencés. Vous pouvez copier le contenu correspondant selon les modèles du tableau ci-dessous aux dts de niveau de la carte produit pour utilisation.

<!-- en PDF p.17 -->

| Ressources | Mode | Configuration de référence | Noeud du contrôleur | Noeud PHY | Remarques |
| --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 2 voies | RC | rk1808-evb.dtsi | Pcie0@fc400000 | peigne | Nécessité de désactiver usbdrd_dwc3 et usbdrd3 |
| PCIe Gen2 x 2 voies | EP | Ajouter compatible = "rockchip,rk1808-pcie-ep", "snps,dw-pcie" au nœud pcie0 dans rk1808-evb.dtsi; | Pcie0@fc400000 | peigne | Nécessité de désactiver usbdrd_dwc3 et usbdrd3 |

<!-- en PDF p.17 -->

### 2.3 Configuration des DTS RK3528 {#23-rk3528-dts-configuration}

<!-- en PDF p.17 -->

La configuration DTS pour RK3528, tous les modes d'implémentation ont des exemples dans le code evb de SDK pour référence, et vous pouvez copier le contenu correspondant selon les modes énumérés dans le tableau ci-dessous pour utiliser dans les dts de niveau de la carte produit.

<!-- en PDF p.17 -->

| Ressources | Mode | Configuration de référence | Noeud du contrôleur | Noeud PHY | Remarque |
| --- | --- | --- | --- | --- | --- |
| PCIe Gen2 x 1 voie | RC | rk3528-evb2-ddr3-v10.dtsi | Pcie2x1@fe4f0000 | combphy_pu | - |

<!-- en PDF p.17 -->

### 2.4 Configuration des DTS RK356X {#24-rk356x-dts-configuration}

<!-- en PDF p.17 -->

La configuration DTS pour RK356x, tous les modes d'implémentation ont des exemples dans le code evb de SDK pour référence, vous pouvez sélectionner le contenu correspondant selon le modèle du tableau ci-dessous et le copier au niveau DTS de la carte produit pour utilisation.

<!-- en PDF p.17 -->

#### 2.4.1 RK3562 dts {#241-rk3562-dts}

<!-- en PDF p.17 -->

| Ressources | Mode | Configuration de référence | Noeud du contrôleur | Noeud PHY |
| --- | --- | --- | --- | --- |
| PCIe Gen2 x 1 voie | RC | rk3562-evb1-lp4x-v10.dtsi | Pcie2x1@ff500000 | combphy_pu |

<!-- en PDF p.18 -->

#### 2.4.2 Dts RK3566 {#242-rk3566-dts}

<!-- en PDF p.18 -->

| Ressources | Mode | Configuration de référence | Noeud du contrôleur | Noeud PHY |
| --- | --- | --- | --- | --- |
| PCIe Gen2 x 1 voie | RC | rk3566-evb1-ddr4-v10.dtsi | pcie2x1@fe260000 | combphy2_psq |

<!-- en PDF p.18 -->

#### 2.4.3 Dts RK3568 {#243-rk3568-dts}

<!-- en PDF p.18 -->

| Ressources | Mode | Configuration de référence | Noeud du contrôleur | Noeud PHY |
| --- | --- | --- | --- | --- |
| PCIe Gen2 x 1 voie | RC | rk3568-evb2-lp4x-v10.dtsi | pcie2x1@fe260000 | combphy2_psq |
| PCIe Gen3 x 2 voies | RC | rk3568-evb1-ddr4-v10.dtsi | pcie3x2@fe280000 | Pcie30phy |
| PCIe Gen3 Split 1 voie + 1 voie | RC | rk3568-evb6-ddr3-v10.dtsi | Pcie3x2@fe280000 pcie3x1@fe270000 | Pcie30phy |
| PCIe Gen3 x 2 voies | EP | rk3568-iotest-ddr3-v10.dts | pcie3x2@fe280000 | Pcie30phy |

<!-- en PDF p.18 -->

#### 2.4.4 Dts RK3576 {#244-rk3576-dts}

<!-- en PDF p.18 -->

| Ressources | Mode | Configuration de référence | Noeud du contrôleur | Noeud PHY |
| --- | --- | --- | --- | --- |
| PCIe Gen2 x 1 voie | RC | rk3576-test1.dtsi | (en milliers de dollars des États-Unis) | combphy0_ps |
| PCIe Gen2 x 1 voie | RC | rk3576-test1.dtsi | Pcie1@2a210000 | combphy1_psu |

<!-- en PDF p.18 -->

### 2.5 Configuration des DTS RK3588 {#25-rk3588-dts-configuration}

<!-- en PDF p.18 -->

Le contrôleur RK3588 et PHY ont de nombreuses combinaisons, qui ne peuvent pas être énumérées de manière exhaustive dans le code evb du SDK. La configuration peut être faite en fonction des points clés, et plusieurs exemples typiques sont fournis ici pour référence. Remarque : Si vous divisez un PCIe 3.0 PHY, la broche d'activation de la puce d'horloge de référence pour le PHY 3.0 doit être contrôlée collectivement par tous les contrôleurs dédoublés via le nœud d'alimentation. Pour ce faire, il est possible de:

<!-- en PDF p.18 -->

1. Avoir tous les contrôleurs partagent une référence commune de fourniture vpcie3v3, ou

<!-- en PDF p.18 -->

2. Configuration du nœud de fourniture vpcie3v3 avec le régulateur de propriétés-toujours-en-main et le régulateur-boot-on. Sinon, le signal d'activation devrait être câblé à un état "toujours activé" dans la conception matérielle.

<!-- en PDF p.19 -->

#### 2.5.1 Exemple 1 Complexe racine 4-lanes PCIe 3.0 + 2 PCIe 2.0 (comboPHY) (RK3588 EVB1) {#251-example-1-pcie-30-4-lane-root-complex-rc--2-pcie-20-combophy-rk3588-evb1}

<!-- en PDF p.19 -->

```text
/ {
    vcc3v3_pcie30: vcc3v3-pcie30 {
        compatible = "regulator-fixed";
        regulator-name = "vcc3v3_pcie30";
        regulator-min-microvolt = <3300000>;
        regulator-max-microvolt = <3300000>;
        enable-active-high;
        gpios = <&gpio3 RK_PC3 GPIO_ACTIVE_HIGH>;
        startup-delay-us = <5000>;
        vin-supply = <&vcc12v_dcin>;
    };
};

&combphy1_ps {
    status = "okay";
};

&combphy2_psu {
    status = "okay";
};

&pcie2x1l0 {
    phys = <&combphy1_ps PHY_TYPE_PCIE>;
    reset-gpios = <&gpio4 RK_PA5 GPIO_ACTIVE_HIGH>;
    status = "okay";
};

&pcie2x1l1 {
    phys = <&combphy2_psu PHY_TYPE_PCIE>;
    reset-gpios = <&gpio4 RK_PA2 GPIO_ACTIVE_HIGH>;
    pinctrl-names = "default";
    pinctrl-0 = <&rtl8111_isolate>;
    status = "okay";
};

&pcie30phy {
    rockchip,pcie30-phymode = <PHY_MODE_PCIE_AGGREGATION>;
    status = "okay";
};

&pcie3x4 {
    reset-gpios = <&gpio4 RK_PB6 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};
```

<!-- en PDF p.20 -->

#### 2.5.2 Exemple 2 PCIe 3.0 PHY Découpé en 2 2-Lane RC, 3 PCIe 2.0 1-Lane (comboPHY) {#252-example-2-pcie-30-phy-split-into-2-2-lane-rc-3-pcie-20-1-lane-combophy}

<!-- en PDF p.20 -->

```text
/ {
    vcc3v3_pcie30: vcc3v3-pcie30 {
        compatible = "regulator-fixed";
        regulator-name = "vcc3v3_pcie30";
        regulator-min-microvolt = <3300000>;
        regulator-max-microvolt = <3300000>;
        enable-active-high;
        gpios = <&gpio3 RK_PC3 GPIO_ACTIVE_HIGH>;
        startup-delay-us = <5000>;
        vin-supply = <&vcc12v_dcin>;
    };
};

&combphy0_ps {
    status = "okay";
};

&combphy1_ps {
    status = "okay";
};

&combphy2_psu {
    status = "okay";
};

&pcie2x1l0 {
    phys = <&combphy1_ps PHY_TYPE_PCIE>;
    reset-gpios = <&gpio4 RK_PA5 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie2x1l1 {
    phys = <&combphy2_psu PHY_TYPE_PCIE>;
    reset-gpios = <&gpio4 RK_PA2 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie2x1l2 {
    reset-gpios = <&gpio4 RK_PC1 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie30phy {
    rockchip,pcie30-phymode = <PHY_MODE_PCIE_NANBNB>;
    status = "okay";
};
&pcie3x2 {
    reset-gpios = <&gpio4 RK_PB0 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie3x4 {
    num-lanes = <2>;
    reset-gpios = <&gpio4 RK_PB6 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};
```

<!-- en PDF p.21 -->

#### 2.5.3 Exemple 3 : PCIe 3.0 PHY fractionné en 4 voies simples, une utilisant PCIe 2.0 Voie unique (PHY Combo) {#253-example-3-pcie-30-phy-split-into-4-single-lanes-one-using-pcie-20-single-lane-combo-phy}

<!-- en PDF p.21 -->

NOTE: Sur le plan matériel, les interfaces pcie2x1l0/pcie2x1l1 avec les signaux correspondants TX/RX PCIe 3.0 PHY, et les dts désactivent les nœuds combphy1_ps/combphy2_psu. Code de référence:

<!-- en PDF p.21 -->

```text
/ {
    vcc3v3_pcie30: vcc3v3-pcie30 {
        compatible = "regulator-fixed";
        regulator-name = "vcc3v3_pcie30";
        regulator-min-microvolt = <3300000>;
        regulator-max-microvolt = <3300000>;
        enable-active-high;
        gpios = <&gpio3 RK_PC3 GPIO_ACTIVE_HIGH>;
        startup-delay-us = <5000>;
        vin-supply = <&vcc12v_dcin>;
    };
};

&combphy0_ps {
    status = "okay";
};

&pcie2x1l0 {
    phys = <&pcie30phy>;
    reset-gpios = <&gpio4 RK_PA5 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie2x1l1 {
    phys = <&pcie30phy>;
    reset-gpios = <&gpio4 RK_PA2 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie2x1l2 {
    reset-gpios = <&gpio4 RK_PC1 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie30phy {
    rockchip,pcie30-phymode = <PHY_MODE_PCIE_NABIBI>;
    status = "okay";
};

&pcie3x2 {
    num-lanes = <1>;
    reset-gpios = <&gpio4 RK_PB0 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};

&pcie3x4 {
    num-lanes = <1>;
    reset-gpios = <&gpio4 RK_PB6 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc3v3_pcie30>;
    status = "okay";
};
```

<!-- en PDF p.22 -->

#### 2.5.4 Activer le soutien de l'OIMMU {#254-enable-iommu-support}

<!-- en PDF p.22 -->

Ajouter PCIe Configuration IOMMU

<!-- en PDF p.22 -->

```text
# Enable PCIe IOMMU
--- a/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
@@ -3370,7 +3370,7 @@
mmu600_pcie: iommu@fc900000 {
    compatible = "arm,smmu-v3";
    reg = <0x0 0xfc900000 0x0 0x200000>;
    interrupts = <GIC_SPI 369 IRQ_TYPE_LEVEL_HIGH>,
                <GIC_SPI 371 IRQ_TYPE_LEVEL_HIGH>,
                <GIC_SPI 374 IRQ_TYPE_LEVEL_HIGH>,
                <GIC_SPI 367 IRQ_TYPE_LEVEL_HIGH>;
                interrupt-names = "eventq", "gerror", "priq", "cmdq-sync";
                #iommu-cells = <1>;
-               status = "disabled";
+               status = "okay";
};

# Controllers requiring IOMMU should reference iommu-map as needed, ensuring numerical matching with msi-map
--- a/arch/arm64/boot/dts/rockchip/rk3588.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588.dtsi
@@ -548,6 +548,7 @@
                num-viewport = <8>;
                max-link-speed = <3>;
                msi-map = <0x0000 &its1 0x0000 0x1000>;
+               iommu-map = <0x0000 &mmu600_pcie 0x0000 0x1000>;
                num-lanes = <4>;
                phys = <&pcie30phy>;
                phy-names = "pcie-phy";
@@ -603,6 +604,7 @@
                num-viewport = <8>;
                max-link-speed = <3>;
                msi-map = <0x1000 &its1 0x1000 0x1000>;
+               iommu-map = <0x1000 &mmu600_pcie 0x1000 0x1000>;
                num-lanes = <2>;
                phys = <&pcie30phy>;
                phy-names = "pcie-phy";
@@ -658,6 +660,7 @@
                num-viewport = <4>;
                max-link-speed = <2>;
                msi-map = <0x2000 &its0 0x2000 0x1000>;
+               iommu-map = <0x2000 &mmu600_pcie 0x2000 0x1000>;
                num-lanes = <1>;
                phys = <&combphy1_ps PHY_TYPE_PCIE>;
                phy-names = "pcie-phy";
diff --git a/arch/arm64/boot/dts/rockchip/rk3588s.dtsi b/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
index 9e19b61..b77a073 100644
--- a/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
@@ -6319,6 +6319,7 @@
                num-viewport = <4>;
                max-link-speed = <2>;
                msi-map = <0x3000 &its0 0x3000 0x1000>;
+               iommu-map = <0x3000 &mmu600_pcie 0x3000 0x1000>;
                num-lanes = <1>;
                phys = <&combphy2_psu PHY_TYPE_PCIE>;
                phy-names = "pcie-phy";
@@ -6373,6 +6374,7 @@
                num-viewport = <4>;
                max-link-speed = <2>;
                msi-map = <0x4000 &its0 0x4000 0x1000>;
+               iommu-map = <0x4000 &mmu600_pcie 0x4000 0x1000>;
                num-lanes = <1>;
                phys = <&combphy0_ps PHY_TYPE_PCIE>;
                phy-names = "pcie-phy";
```

<!-- en PDF p.23 -->

Obtenez le noyau5.10_PCIe_MMU_support.zip ou le noyau6.1_PCIe_MMU_support.zip à partir de l'adresse d'acquisition des ressources de développement mentionnée dans l'annexe du présent document, et appliquez les correctifs inclus dans le paquet compressé. Note : En raison de l'incapacité du noyau Linux à prendre en charge

<!-- en PDF p.24 -->

Plusieurs versions du système IOMMU simultanément, ce patch a été personnalisé pour être modifié. Si les graphiques d'affichage et les IP liés au multimédia ne sont pas requis, les correctifs peuvent être omis, et l'élément de configuration CONFIG_ROCKCHIP_IOMMU peut être désactivé.

<!-- en PDF p.24 -->

### 2.6 Description des biens DTS {#26-dts-property-description}

<!-- en PDF p.24 -->

#### 2.6.1 Configurations communes du DTS du contrôleur {#261-common-controller-dts-configurations}

<!-- en PDF p.24 -->

1. compatible = <?>; Optionnel de Configuration Item: Cet élément définit si l'interface PCIe utilise le mode RC ou EP. Pour RK3568 fonctionnant comme un RC, il doit être configuré comme compatible = "rockchip,rk3568-pcie", "snps,dw- pcie"; et s'il doit être modifié en mode EP, il devrait être modifié comme compatible = "rockchip,rk3568-pcie- e", "snps,dw-pcie"; de même pour RK1808, RK3588, remplacer le champ rk3568 par rk1808 et rk3588 respectivement.

<!-- en PDF p.24 -->

2. réinitialisation-gpios = <&gpio3 13 GPIO_ACTIVE_HIGH>; Élément de configuration obligatoire : cet élément définit le signal de réinitialisation PERSTN pour l'interface PCIe; que ce soit un emplacement ou un périphérique soudé, veuillez trouver la broche sur le schéma et le configurer correctement. Autrement, il est très probable que l'établissement de liaison ne sera pas stable. De plus, un rappel spécial, si plusieurs voies de l'interface PCIe sont divisées, chaque nœud de division doit être configuré avec une ligne de signal PERSTN différente.

<!-- en PDF p.24 -->

3. num-lanes = <4>; Optionnel de configuration: Cette configuration définit le nombre de voies utilisées par le périphérique PCIe, qui a été configuré dans le niveau de puce dtsi par défaut, et n'a pas besoin d'être ajusté. Lorsqu'elle est utilisée en combinaison avec un phy splitable, il est recommandé de configurer en fonction du matériel réel.

<!-- en PDF p.24 -->

4. max-link-speed = <2>; Optionnel de configuration: Cette configuration définit la version de bande passante de PCIe, 1 indique Gen1, 2 indique Gen2, et 3 indique Gen3. Il convient de noter que cette configuration est liée à la puce, et en principe, elle n'a pas besoin d'être configurée pour chaque carte, donc nous l'avons déjà configuré dans le niveau de puce dtsi, comme un moyen de test, ou un moyen de dégradation après la conception du tableau du client est anormale.

<!-- en PDF p.24 -->

5. statut = <okay>; Élément de configuration obligatoire : Cette configuration doit être activée en même temps dans le nœud du contrôleur pcie et le noeud phy correspondant.

<!-- en PDF p.24 -->

6. vpcie3v3-Supply = <&vdd_pcie3v3>; Optional Configuration Item: Utilisé pour configurer l'alimentation 3V3 du périphérique PCIe (en principe, le schéma de référence matérielle de notre entreprise combine l'alimentation 12V et l'alimentation 3V3 de la fente PCIe pour le contrôle, donc après avoir configuré l'alimentation 3v3, l'alimentation 12V est contrôlée ensemble). Si le niveau de la carte doit contrôler le 3V3 du périphérique PCIe, définissez un régulateur correspondant comme indiqué dans l'exemple, et la configuration du régulateur se référer à Documentation/devicetree/bindings/regulateur/.

<!-- en PDF p.25 -->

Il faut aussi une attention particulière, si c'est un contrôleur PCIe3.0, généralement une puce de cristal externe de 100M est nécessaire, et l'alimentation de cette puce de cristal est partagée avec le 3V3 du périphérique PCIe dans la conception matérielle. Donc, après avoir configuré cet article, en plus de confirmer l'alimentation 3V3 du périphérique, il est également nécessaire de confirmer si la sortie de l'horloge de la puce de cristal externe est normale. Généralement, une puce de cristal externe a besoin d'une période stable pour produire l'horloge. Par conséquent, veuillez vous référer strictement à la valeur minimale spécifiée dans le manuel de la puce d'horloge et sur la base d'une marge de test, spécifier la valeur de l'attribut startup-delay-us dans le nœud d'alimentation. En outre, pour les conceptions de matériel qui s'épanouissent lentement après l'arrêt de l'alimentation, spécifiez la valeur de l'attribut off-on-delay-us dans le nœud d'alimentation pour s'assurer que l'alimentation en marche et hors marche est suffisante. En prenant rk3568 comme exemple, un exemple détaillé peut être renvoyé au nœud vcc3v3_pcie dans le fichier rk3568-evb1-ddr4-v10.dtsi.

<!-- en PDF p.25 -->

7. phys Optionnel Configuration Item: Utilisé pour configurer la référence phandle du phy utilisé par le contrôleur, certains contrôleurs peuvent diriger vers plusieurs phys (comme les pcie2x1l0 et pcie2x1l1) de RK3588, il convient de noter que différentes méthodes de référence phy peuvent varier, comboPHY doit spécifier le mode de travail du phy en même temps, comme suit:

<!-- en PDF p.25 -->

```text
phys = <&pcie30phy>;
phys = <&combphy1_ps PHY_TYPE_PCIE>;
```

<!-- en PDF p.25 -->

8. rockchip, bifurcation; Optionnel de configuration Item: Il s'agit d'une configuration unique pour la puce RK3568. Il peut diviser les 2 voies de pcie3x2 en deux contrôleurs à 1 voie pour utilisation. La méthode de configuration spécifique est d'activer les nœuds de contrôleur pcie3x1 et pcie3x2 et pcie30phy dans les dts, et d'ajouter la propriété rockchip,bifurcation aux nœuds pcie3x2 et pcie3x1. Pour référence, voir rk3568-evb6-ddr3-v10.dtsi. Sinon, par défaut, le contrôleur pcie3x1 ne peut pas être utilisé. Pour l'instant, le contrôleur pcie3x2 utilise la lie0 et le contrôleur pcie3x1 utilise la lie1 et la mise en page du matériel doit suivre strictement le schéma de notre entreprise. Notez également que sous ce mode, les deux contrôleurs à 1 voie doivent fonctionner simultanément en mode RC. Il faut également une attention particulière, après que PCIe 3.0 soit divisé en deux voies et connecté à deux périphériques différents, puisque le cristal et son alimentation sont commandés par la même voie. Pour l'instant, ne configurez pas la fourniture de vpcie3v3 à l'un des contrôleurs, sinon cela fera que le contrôleur qui a obtenu les droits de fonctionnement de tension 3v3 interfère avec l'initialisation normale du périphérique connecté à l'autre contrôleur. Pour l'instant, le régulateur correspondant à l'alimentation vpcie3v3 devrait être configuré comme régulateur-démarrage et régulateur-toujours-démarrage.

<!-- en PDF p.25 -->

9. prsnt-gpios = <&gpio4 15 GPIO_ACTIVE_LOW>; Optionnel de configuration : Utilisé pour déterminer s'il existe un circuit périphérique et un circuit périphérique connexe, si un niveau efficace est détecté, le processus de détection de l'appareil est ignoré. Selon le PCIe Electrical Caractéristiques Protocol Document, ce gpio indique qu'un appareil est connecté quand il est faible. Si la conception de la carte est contraire, elle peut être modifiée en GPIO_ACTIVE_HIGH pour indiquer qu'un niveau élevé indique qu'un appareil est connecté. Ce signal est utilisé pour supporter le même type de carte avec PCIe3 et sans PCIe3 avec le même jeu de logiciels, pour éviter l'exception système de décrochage rcu pendant l'initialisation du contrôleur pcie;

<!-- en PDF p.25 -->

10. la puce de roche, les ms-inactifs de laperst = <500>;

<!-- en PDF p.26 -->

Optionnel de configuration : Utilisé pour configurer le temps de réinitialisation du signal de réinitialisation #PERST, en millisecondes. Selon la spécification électromécanique PCIe Express Card, la puissance minimale requise pour stabiliser et relâcher le signal #PERST est de 100ms, si cet élément n'est pas configuré, le pilote RK par défaut à une configuration de 200ms. Si il ne répond toujours pas aux exigences de fonctionnement du périphérique, il peut être ajusté selon les besoins, en fonction des mesures réelles.

<!-- en PDF p.26 -->

11. rockchip,s2r-perst-inactive-ms = <1>; Optionnel: réinitialiser le temps de #PERST pendant le réveil du sommeil, en millisecondes. Si elle est omise, elle équivaut à rockchip,perst-inactive-ms. Si le périphérique reste alimenté pendant le sommeil, par exemple Wi-Fi, #PERST est déjà maintenu dans la réinitialisation; son temps de réinitialisation du réveil peut être raccourci, même à 0.

<!-- en PDF p.26 -->

<!-- en PDF p.26 -->

12. Rockchip,attendez-pour-link-ms = <1>; Optionnel de configuration: Utilisé pour configurer le temps d'attente après la sortie du signal #PERST réinitialiser en millisecondes. Cette configuration est utilisée pour certains périphériques qui nécessitent un délai plus long pour l'initialisation interne afin d'empêcher le système de se mettre à l'arrêt en raison de la longue initialisation interne des périphériques. Actuellement, les communes qui nécessitent cette configuration sont FPGA et certaines cartes de calcul AI.

<!-- en PDF p.26 -->

13. supporte-clkreq; Optionnel de Configuration Item: Valable uniquement en mode RC, veuillez confirmer que la pinctrl iomux CLKREQN a été configurée en fonction io, si cet attribut existe, il spécifie l'existence d'une route de signal du port racine au périphérique en aval CLKREQN, et le programme pilote de pont hôte peut être programmé selon l'existence du signal CLKREQN, par exemple, s'il n'y a pas de signal CLKREQN, le port racine est défini comme ne prenant pas en charge les sous-états PM L1.

<!-- en PDF p.26 -->

14. Rockchip, lpbk-master Configuration spéciale de débogage : Cette configuration est pour les tests de signal loopback, en utilisant le contrôleur PCIe pour construire un environnement master loopback simulé, permettant au périphérique en test d'entrer dans le modèle esclave, ne pas configurer si ce n'est une exigence de boucle RX de laboratoire de vérification simulé. Notez également que les contrôleurs Gen3 peuvent avoir besoin de configurer le mode de conformité au mode esclave loopback. Si le lecteur ne comprend pas ce qu'est le test loopback, cela signifie que ce n'est pas la configuration que vous recherchez, ne posez pas de questions sur cette configuration.

<!-- en PDF p.26 -->

15. Rockchip,compréhension-mode. Configuration spéciale de test de signal de conformité: mode de conformité de force ou entrez les essais en utilisant un montage SMA sans cycle de puissance. Le tableau à deux éléments spécifie le mode de test et le préréglage.<0 0>;. Pour les dispositifs soudés, fixer les deux valeurs : rockchip,compliance-mode=<mode preset>;. Modes 1, 2, 3 moyenne 2.5GT, 5.0GT, 8GT. Seulement en 5GT et 8GT, les préréglages 0-10 représentent les paramètres de mise en évidence du protocole P0–P10; voir l'annexe du préréglage de mise en valeur PCIe TX.

<!-- en PDF p.26 -->

<!-- en PDF p.26 -->

16. rocaille, maintien de la puissance dans le banc

<!-- en PDF p.27 -->

Optionnel de configuration: Valable uniquement en mode RC, utilisé pour ne pas éteindre la puissance du périphérique et le réinitialiser pendant le sommeil. Permet au périphérique de fonctionner hors ligne après le sommeil du système. Ce mode nécessite également le noeud pcie pour référence vpcie3v3-fourniture .

<!-- en PDF p.27 -->

#### 2.6.2 Configuration de comboPHY dts {#262-combophy-dts-configuration}

<!-- en PDF p.27 -->

Note : Les configurations suivantes ne s'appliquent pas au nœud combphy de RK1808. Le numéro combphy indique la relation Mux, et le suffixe indique la relation multiplexage, avec p, s, u, q représentant PCIe, SATA, USB et QSGMII respectivement.

<!-- en PDF p.27 -->

1. Rockchip,ext-refclk Configuration spéciale de débogage : Veuillez noter que cette configuration est spécifique à la combophie. Par défaut, combphy utilise le schéma d'horloge interne SoC. Par exemple, dans RK356X, vous pouvez vous référer au nœud rk3568.dtsi, qui utilise par défaut une source d'horloge 24MHz. En plus de la source d'horloge 24MHz, elle prend également en charge 25M et 100M, et vous devez seulement ajuster la valeur de l'horloge assignée = <24000000> à la fréquence souhaitée. Le schéma interne de source d'horloge est le plus rentable, il est donc utilisé comme le schéma par défaut SDK. Cependant, combphy réserve toujours l'option pour une entrée externe de chip clock. Si vous avez vraiment besoin d'utiliser une puce de cristal d'horloge externe pour fournir un schéma d'horloge, s'il vous plaît ajouter rockchip,ext-refclk dans le nœud combphy utilisé par le contrôleur PCIe dans les dts de niveau de la carte, et attention à ajouter des taux d'horloge assignés = dans le noeud pour spécifier la fréquence de l'entrée de puce d'horloge externe, toujours seulement supportant 24M, 25M, 100M trois engrenages.

<!-- en PDF p.27 -->

2. Configuration de débogue spéciale : Veuillez noter que cette configuration est spécifique au nœud combphy utilisé par PCIe. Par défaut, l'horloge de sortie combophy n'autorise pas l'horloge de spectre de diffusion. Si les utilisateurs doivent éviter certains problèmes EMI, ils peuvent essayer d'ajouter cet élément de configuration au noeud combphy correspondant pour activer SSC.

<!-- en PDF p.27 -->

#### 2.6.3 Configuration PCIe30 PHY DTS {#263-pcie30-phy-dts-configuration}

<!-- en PDF p.27 -->

1. Rockchip, ppie30-phymode Optionnel de configuration: Cette configuration est pour le mode d'utilisation combiné de PCIe30 PHY, qui doit être correctement configuré, avec la valeur par défaut 4Lane partagée. Pour un contenu optionnel détaillé, reportez-vous à include/dt-bindings/phy/phy-snps-pcie3.h :

<!-- en PDF p.28 -->

```text
/*
 * pcie30_phy_mode[2:0]
 * bit2: aggregation
 * bit1: bifurcation for port 1
 * bit0: bifurcation for port 0
 */
#define PHY_MODE_PCIE_AGGREGATION 4 /* PCIe3x4 */
#define PHY_MODE_PCIE_NANBNB    0   /* P1:PCIe3x2  +  P0:PCIe3x2 */
#define PHY_MODE_PCIE_NANBBI    1   /* P1:PCIe3x2  +  P0:PCIe3x1*2 */
#define PHY_MODE_PCIE_NABINB    2   /* P1:PCIe3x1*2 + P0:PCIe3x2 */
#define PHY_MODE_PCIE_NABIBI    3   /* P1:PCIe3x1*2 + P0:PCIe3x1*2 */
```

<!-- en PDF p.28 -->

### 2.7 Remplir le DTS à partir du diagramme schématique {#27-fill-dts-based-on-schematic-diagram}

<!-- en PDF p.28 -->

#### 2.7.1 Description des OI à faible vitesse {#271-low-speed-io-description}

<!-- en PDF p.28 -->

Les connexions de signal à puce du module PCIe, en plus des lignes de données et des paires différentielles d'horloges de référence, peuvent également inclure les OI à basse vitesse suivantes:

<!-- en PDF p.28 -->

| Nom de l'OI à faible vitesse | Fonction | Descriptif |
| --- | --- | --- |
| PERSTN | Produit GPIO | Obligatoire, configurer dts "reset-gpios" élément |
| WAKEN | Entrée GPIO (domaine PMU) | En option, le pilote de fonction enregistre la source d'interruption et de réveil GPIO correspondante, non traitée par le pilote de contrôleur PCIe |
| PWREN | Produit GPIO | Optionnel, configurer dts "vpcie3v3-fourniture" |
| CLKREQN | FUNCTION | Optionnel, utilisé pour la prise en charge de L1SS, configurer dts "supports-clkreq" |
| PRSNTN | Entrée GPIO | Optionnel, configurer dts "prsnt-gpios" élément |

<!-- en PDF p.28 -->

Explication : CLKREQN utilise la fonction de PCIe, ce signal n'est nécessaire que pour les fonctionnalités L1SS, sinon il peut être laissé non connecté, et l'attribut dts correspondant doit être ajouté lorsqu'il est utilisé ; Pour les pins GPIO, ne pas les configurer comme des fonctions PCIe dans pinctrl, se référer à la configuration dts correspondante pour une utilisation spécifique ; Le signal PERSTN est un signal obligatoire requis par le protocole, d'autres signaux sont configurés selon les exigences réelles du projet ; Pour les explications de pin en mode PCIe EP, se reporter aux sections pertinentes du document « Rockchip_Developer_Guide_PCIE_EP_Standard_Card_CN ».

<!-- en PDF p.29 -->

#### 2.7.2 Méthode de configuration DTS {#272-dts-configuration-method}

<!-- en PDF p.29 -->

Les diagrammes schématiques décrivent le matériel sous l'angle des signaux d'OI, qui sont fortement liés à l'indice PHY. Il a été mentionné plus tôt que le contrôleur et l'indice PHY de RK3588 peuvent ne pas être cohérents, donc une attention particulière est nécessaire lorsque l'on regarde les diagrammes schématiques. Voici quelques suggestions pour remplir et des exemples pour illustrer comment correspondre au PHY et au contrôleur du diagramme schématique au noeud DTS. Étapes recommandées pour remplir le DTS en fonction des schémas matériels :

<!-- en PDF p.29 -->

1. Confirmer avec les ingénieurs matériels combien de périphériques PCIe sont utilisés et comment les interfaces PCIe multiples de la puce sont attribuées;

<!-- en PDF p.29 -->

2. Identifier dans le schéma le résultat de PHY correspondant aux lignes de données PCIe utilisées par un appareil donné;

<!-- en PDF p.29 -->

3. Déterminer quel contrôleur et PHY le dispositif actuel utilise, et les activer dans DTS;

<!-- en PDF p.29 -->

4. S'assurer que l'attribut "phy" et le mode du contrôleur utilisé par l'interface PCIe actuelle dans DTS sont correctement sélectionnés, comme le contrôleur pcie2x1ln qui doit choisir comboPHY et spécifier PHY_TYPE_PCIE;

<!-- en PDF p.29 -->

5. ComboPHY peut être partagé par plusieurs contrôleurs tels que SATA, USB, RGMII, etc., veuillez confirmer que les autres contrôleurs correspondants sont désactivés dans DTS;

<!-- en PDF p.29 -->

6. Déterminer si le PHY actuel a plusieurs modes de travail et si la configuration est correcte, comme les différentes combinaisons de fractionnement de pcie30phy nécessitant une configuration de mode correcte;

<!-- en PDF p.29 -->

7. Déterminer quel est le signal «PERSTn» de GPIO utilisé par l'interface PCIe actuelle et le configurer correctement au nœud DTS du contrôleur;

<!-- en PDF p.29 -->

8. Déterminer quel GPIO contrôle le signal "PWREN" utilisé par l'interface PCIe actuelle, et le configurer correctement au nœud DTS du contrôleur (cette configuration peut également être placée dans le DTS des périphériques embarqués);

<!-- en PDF p.29 -->

9. Configurer d'autres matériels nécessaires pour le fonctionnement périphérique; La figure suivante est la RK3588 pcie30phy et ses contrôleurs possibles, avec la boîte rouge représentant le contrôleur, la boîte rose représentant le signal PHY, et la boîte verte représentant le signal périphérique; le contrôleur utilisé peut être confirmé par la connexion de signaux périphériques, ou vérifié auprès des ingénieurs du matériel pour comprendre si elle est correcte. La figure est de RK3588 evb1, avec un slot PCIe3.0 x4, donc le contrôleur utilisé est PCIe30X4 (DTS nommé pcie3x4), et les autres contrôleurs ne sont pas utilisés avec ce PHY.

<!-- en PDF p.30 -->

![Chiffre original en anglais — 30](/docs/rockchip-pcie/assets/en-p030-figure-01.webp)

* Figure originale anglaise — 30*

<!-- en PDF p.30 -->

La figure suivante est la RK3588 comboPHY et ses contrôleurs possibles, avec la boîte rouge représentant le contrôleur, la boîte rose représentant le signal PHY et la boîte verte représentant le signal périphérique; la commande utilisée peut être confirmée par la connexion de signaux périphériques, ou cochée avec les ingénieurs du matériel pour comprendre si elle est correcte. Dans cette figure, la PHY de Mux0 (combphy0_ps) fonctionne en mode SATA, non PCIe; la PHY de Mux1 (combphy1_ps) fonctionne avec PCIe30x1_0 (DTS nommé pcie2x1l0) et peut fonctionner en mode PCIe, qui doit être déterminée par l'appareil connecté; la PHY de Mux2 (combphy2_psu) fonctionne avec PCIe30x1_1 (DTS nommé pcie2x1l1) en mode PCIe pour connecter une carte réseau PCIe.

<!-- en PDF p.31 -->

![Chiffre original en anglais — 31](/docs/rockchip-pcie/assets/en-p031-figure-01.webp)

* Chiffre original en anglais — 31*

<!-- en PDF p.31 -->

La figure suivante montre l'alimentation d'interface PCIe3.0 de RK3588 evb1, qui peut être localisée par le signal PCIE30X4_PWREN_H correspondant au RK3588 GPIO, puis remplie dans le contrôleur Pcie3x4 DTS.

<!-- en PDF p.32 -->

![Chiffre original en anglais — 32](/docs/rockchip-pcie/assets/en-p032-figure-01.webp)

* Figure originale anglaise — 32*

<!-- en PDF p.32 -->

### 2.8 Exemple d'arborescence de périphérique du module Wi-Fi {#28-wi-fi-module-device-tree-writing-example}

<!-- en PDF p.32 -->

Grâce au module Wi-Fi qui se connecte généralement à l'interface PCIe2.0, ses relations de multiplexage combphy sont complexes et son utilisation de puissance, ses modes de sommeil et ses exigences de réinitialisation sont nettement différentes des autres appareils. Voici un exemple d'arborescence de périphérique pour référence.

<!-- en PDF p.32 -->

1. Revoir le schéma pour comprendre la combphy utilisée par le module Wi-Fi. Le nombre de nœuds combphy indique la relation Mux, et le suffixe indique la relation multiplexage, avec p, s, u, q représentant PCIe, SATA, USB et QSGMII, respectivement. En prenant ce diagramme comme exemple, le Wi-Fi est connecté au multiplexé PCIe et SATA PCIE20/SATA30 Mux0, de sorte que le nœud combphy0_ps doit être configuré.

<!-- en PDF p.33 -->

![Chiffre original en anglais — 33](/docs/rockchip-pcie/assets/en-p033-figure-01.webp)

* Figure originale anglaise — 33*

<!-- en PDF p.33 -->

2. Recherchez le fichier dts pour s'assurer que les autres nœuds de contrôleur utilisant cette fonction combphy sont désactivés pour empêcher toute interférence de signal.

<!-- en PDF p.33 -->

3. Déplacez le signal wifi_reg_on du nœud wireless_wlan vers le nœud de commande de puissance PCIe 3.3v.

<!-- en PDF p.33 -->

4. Si le Wi-Fi doit atteindre le mode de consommation d'énergie L1.x, veuillez consulter la section « Support des sous-états PM L1 en mode RC ».

<!-- en PDF p.33 -->

5. Si le Wi-Fi doit mettre en œuvre la fonctionnalité de réveil sans fil, assurez-vous que la broche wifi_reg_on reste haute pendant le sommeil et que la broche wifi_host_wake est connectée à la PMU IO non-power-off pour générer un réveil d'interruption au contrôleur principal. Pour des connexions matérielles détaillées et des modifications logicielles, veuillez consulter les sections pertinentes des documents de publication SDK de notre société, « Rockchip_Developer_Guide_Linux_WIFI_BT_CN.pdf ».

<!-- en PDF p.33 -->

```text
+ vcc3v3_pcie20_wifi: vcc3v3-pcie20-wifi {
+     compatible = "regulator-fixed";
+     regulator-name = "vcc3v3_pcie20_wifi";
+     regulator-min-microvolt = <3300000>;
+     regulator-max-microvolt = <3300000>;
+     enable-active-high;
+    /*
+     * wifi_reg_on is enabled after vbat and vddio are stable, pulled high before reset-gpios, so
+     * it is placed in the PCIe power node to meet the module timing, referring to wifi_poweren_gpio.
+     */
+     pinctrl-0 = <&wifi_poweren_gpio>;
+     startup-delay-us = <5000>;
+     vin-supply = <&vcc12v_dcin>;
+   };

    wireless_wlan: wireless-wlan {
        compatible = "wlan-platdata";
        wifi_chip_type = "ap6275p";
        pinctrl-names = "default";
        pinctrl-0 = <&wifi_host_wake_irq>;
        WIFI,host_wake_irq = <&gpio0 RK_PA0 GPIO_ACTIVE_HIGH>;
+       /* Note: The wifi_reg_on pin also needs to be configured here for the WiFi driver to control */
+       WIFI,poweren_gpio = <&gpio0 RK_PC7 GPIO_ACTIVE_HIGH>;
        status = "okay";
    };
+
+&sata0 {
+    status = "disabled" /* sata0 and pcie2x1l2 share combphy0_ps, ensure it is disabled */
+}
+
+&combphy0_ps {
+    status = "okay"; /* Ensure phy is enabled */
+};
+
+&pcie2x1l2 {
+    reset-gpios = <&gpio3 RK_PD1 GPIO_ACTIVE_HIGH>;
+    rockchip,skip-scan-in-resume;
+    rockchip,perst-inactive-ms = <500>; /* Refer to the Wi-Fi module manual for the required #PERST reset time */
+    vpcie3v3-supply = <&vcc3v3_pcie20_wifi>;
+    status = "okay";
+};

&pinctrl {
     wireless-wlan {
         wifi_poweren_gpio: wifi-poweren-gpio {
+            //PCIE REG ON: Be sure to configure it as pull-up
+            rockchip,pins = <0 RK_PC7 RK_FUNC_GPIO &pcfg_pull_up>;
         };
     };
};
```

<!-- en PDF p.34 -->

## 3. configuration de menuconfig {#3-menuconfig-configuration}

<!-- en PDF p.34 -->

1. Assurez-vous que les configurations suivantes sont activées pour utiliser correctement les fonctions liées à PCIe:

<!-- en PDF p.34 -->

```text
CONFIG_PCI=y
CONFIG_PCI_DOMAINS=y
CONFIG_PCI_DOMAINS_GENERIC=y
CONFIG_PCI_SYSCALL=y
CONFIG_PCI_BUS_ADDR_T_64BIT=y
CONFIG_PCI_MSI=y
CONFIG_PCI_MSI_IRQ_DOMAIN=y
CONFIG_PHY_ROCKCHIP_SNPS_PCIE3=y
CONFIG_PHY_ROCKCHIP_NANENG_COMBO_PHY=y
CONFIG_PCIE_DW=y
CONFIG_PCIE_DW_HOST=y
CONFIG_PCIE_DW_ROCKCHIP=y
CONFIG_PCIEPORTBUS=y
CONFIG_PCIE_PME=y
CONFIG_GENERIC_MSI_IRQ=y
CONFIG_GENERIC_MSI_IRQ_DOMAIN=y
CONFIG_IRQ_DOMAIN=y
CONFIG_IRQ_DOMAIN_HIERARCHY=y
```

<!-- en PDF p.35 -->

2. Activer les périphériques NVMe (SSD basés sur l'interface PCIe), PCIe-to-AHCI (SATA) et PCIe-to-USB (XHCI) sont tous activés dans la configuration par défaut, veuillez confirmer. Pour d'autres appareils tels que les cartes Ethernet, WiFi, etc., veuillez confirmer les paramètres de configuration pertinents vous-même.

<!-- en PDF p.35 -->

```text
CONFIG_BLK_DEV_NVME=y
CONFIG_SATA_PMP=y
CONFIG_SATA_AHCI=y
CONFIG_SATA_AHCI_PLATFORM=y
CONFIG_ATA_SFF=y
CONFIG_ATA=y
CONFIG_USB_XHCI_PCI=y
CONFIG_USB_XHCI_HCD=y
```

<!-- en PDF p.35 -->

Note spéciale : Le noyau par défaut ne prend en charge que les périphériques PCIe-to-SATA listés dans drivers/ata/ahci.c. Pour les périphériques au-delà de cette liste, veuillez demander l'aide du fabricant ou du distributeur original.

<!-- en PDF p.35 -->

## 4. Développement standard de la fonction EP {#4-standard-ep-function-development}

<!-- en PDF p.35 -->

Le contrôleur PCIe des puces de la série RK prend en charge le mode EP, permettant de développer les puces en produits standard PCIe EP. Pour la mise en œuvre de la fonctionnalité EP, veuillez vous référer au document "Rockchip_Developer_Guide_PCIE_EP_Standard_Card".

<!-- en PDF p.35 -->

## 5. Mode RC PM L1 Sous-états Support {#5-rc-mode-pm-l1-substates-support}

<!-- en PDF p.35 -->

Lorsqu'il est confirmé que le contrôleur principal RK et les périphériques connectés prennent en charge les sous-états PCIe PM L1, on peut optimiser davantage la consommation d'énergie en permettant la fonctionnalité PM L1 Substates. On insiste davantage sur le fait que s'il y a des périphériques parmi les périphériques cibles qui ne prennent pas en charge les sous-états PM L1, surtout si la conception de la carte mère implique des dispositifs non fixés reliés à des fentes, ne permettent pas la fonctionnalité PM L1, car certains appareils peuvent ne pas fonctionner correctement.

<!-- en PDF p.36 -->

Remarque La fonction RK PCIe L1SS a un timing Tpower_on inférieur à 10us, qui n'est pas réglable et est théoriquement compatible avec la plupart des périphériques. Cependant, certains périphériques ont des exigences strictes pour cette spécification, il est donc recommandé de confirmer les contraintes de spécification avec les fabricants d'équipement d'origine des périphériques concernés. Conception du circuit matériel Support PM L1 Sous-états: Schéma de référence interne: Le signal CLKREQN du complexe racine (RC) et le signal CLKREQN du point d'extrémité (EP) sont interconnectés aux deux extrémités. Schéma de référence externe: Le signal CLKREQN du complexe racine (RC) est connecté à la broche d'activation (OE) du CLOCK_GEN. Si la broche d'activation (OE) du CLOCK_GEN est haute, un inverseur doit être ajouté.

<!-- en PDF p.36 -->

![Chiffre original en anglais — 36](/docs/rockchip-pcie/assets/en-p036-figure-01.webp)

* Figure originale anglaise — 36*

<!-- en PDF p.36 -->

Le système n'autorise pas par défaut la prise en charge des sous-états PM L1. La propriété "supports-clkreq;" n'est pas ajoutée dans les dts. La configuration macro du noyau CONFIG_PCIEASPM_POWER_SUPERSAVE=n.

<!-- en PDF p.37 -->

Configuration matérielle du signal CLKREQN : S'assurer de la conformité avec les sous-états «Hardware Circuit Design Supporting PM L1». Configuration logicielle du signal CLKREQN : Configurez CLKREQN iomux pour fonctionner io. Configuration logicielle du nœud contrôleur ajoute la propriété «supports-clkreq»; pour plus de détails, reportez-vous à l'explication « DTS configurable Item 11 ». Activer le support des sous-états PM L1 : Méthode 1: Configuration macro du noyau CONFIG_PCIEASPM_POWER_SUPERSAVE=y Méthode 2: Certains périphériques, comme WIFI, supportent les sous-états PM L1 dans le pilote. Explication: Si les conditions ci-dessus ne sont pas strictement remplies et qu'une tentative est faite pour activer la configuration macro du noyau, le lien PCIe peut entrer dans un état anormal et échouer à se réveiller. Veuillez confirmer que le code source du noyau est à jour et inclut le correctif de support pour L1SS: commit e18dfa93 PCI: rockchip: dw: Support PM L1 clock remove.

<!-- en PDF p.37 -->

## 6. Mécanisme de détection GPIO pour les événements de prise et débranchement {#6-gpio-based-detection-mechanism-for-plug-and-unplug-events}

<!-- en PDF p.37 -->

### 6.1 Exigences relatives au matériel {#61-hardware-requirements}

<!-- en PDF p.37 -->

1. Le PRSNTN_1 de la fente PCIe doit être connecté à n'importe quel GPIO du contrôleur principal pour servir de broche de détection.

<!-- en PDF p.37 -->

2. L'alimentation électrique du dispositif PCIe doit être contrôlable par un logiciel pour l'alimentation en marche et en arrêt.

<!-- en PDF p.37 -->

### 6.2 Exigences en matière de logiciels {#62-software-requirements}

<!-- en PDF p.37 -->

1. Les présentations doivent comprendre au moins les éléments suivants, sinon, veuillez communiquer avec l'entreprise pour obtenir des correctifs :

<!-- en PDF p.38 -->

```text
commit 4de1a0c19e0f9804ba22e7f5e544fea317913957
Author: Shawn Lin <shawn.lin@rockchip.com>
Date:   Tue Mar 12 16:38:46 2024 +0800

    PCI: rockchip: dw: Add gpio based hotplug
    Change-Id: I49c57755d11cc43bbf7cf9eb23542f5e1e11aaa3

commit 86f3010d7f523c9f5a2e88d9f8f1871ed89da098
Author: Vidya Sagar <vidyas@nvidia.com>
Date:   Sat Oct 1 00:57:45 2022 +0530

    FROMLIST: PCI/hotplug: Add GPIO PCIe hotplug driver
    Change-Id: Iafa798ee4d98f195f5d33d80120da0c569132548
```

<!-- en PDF p.38 -->

2. Le noyau doit confirmer que les configurations suivantes sont activées:

<!-- en PDF p.38 -->

```text
CONFIG_HOTPLUG_PCI=y
CONFIG_HOTPLUG_PCI_GPIO=y
```

<!-- en PDF p.38 -->

3. Référence de configuration DTS comme suit

<!-- en PDF p.38 -->

```text
&pcie0 {
  reset-gpios = <&gpio4 RK_PC7 GPIO_ACTIVE_HIGH>;
  vpcie3v3-supply = <&vcc3v3_pcie0>;
  hotplug-gpios = <&gpio4 RK_PC4 IRQ_TYPE_EDGE_BOTH>;
  pinctrl-names = "default";
  pinctrl-0 = <&hot_plug0>;
  status = "okay";
};

&pinctrl {
  pcie {
      hot_plug0: hot-plug0 {
          rockchip,pins = <4 RK_PC4 RK_FUNC_GPIO &pcfg_pull_up>;
      };
  };
};
```

<!-- en PDF p.38 -->

### 6.3 Restrictions d'utilisation {#63-usage-restrictions}

<!-- en PDF p.38 -->

1. Le branchement à chaud des périphériques PCIe pendant qu'ils sont alimentés peut facilement endommager l'appareil et le contrôleur. Les procédures de déchargement et d'extinction après le retrait de l'appareil nécessitent un certain temps, si rapide est interdit le branchement à chaud. Attendez que le journal de suppression suivant apparaisse avant de réinsérer:

<!-- en PDF p.39 -->

```text
[   35.680289][  T134] pcieport 0000:00:00.0: Hot-UnPlug Event
[   35.680361][  T134] pcieport 0000:00:00.0: Power Status = 1
[   35.827183][  T134] rk-pcie 2a200000.pcie: rk_pcie_slot_disable
[   35.827303][  T134] pcieport 0000:00:00.0: Hot-UnPlug Event
[   35.827323][  T134] pcieport 0000:00:00.0: Power Status = 0
[   35.827334][  T134] pcieport 0000:00:00.0: Device is already removed
```

<!-- en PDF p.39 -->

2. Pour assurer l'intégrité des données et la stabilité du système, il faut s'assurer que le système cesse d'accéder à l'appareil à enlever.

<!-- en PDF p.39 -->

3. Le branchement à chaud individuel des périphériques situés en aval du commutateur n’est pas pris en charge par ce mécanisme. Si cette fonction est nécessaire, vérifiez d’abord que le commutateur la permet. Suivez ensuite la procédure de rescannage décrite dans la rubrique consacrée au rescannage ou au remplacement en ligne d’un périphérique aval ; elle permet d’obtenir un effet équivalent.

<!-- en PDF p.39 -->

4. Il n'est pas pris en charge pour détecter l'insertion ou le retrait des dispositifs dans un état de sommeil ou de veille.

<!-- en PDF p.39 -->

## 7. DMATEST du noyau {#7-kernel-dmatest}

<!-- en PDF p.39 -->

Avant de développer, veuillez confirmer si le contrôleur PCIe cible supporte le transfert DMA, consultez la section « Introduction des ressources de puce » pour plus de détails. RK PCIe DMA fournit un mécanisme de test basé sur le mécanisme module_para du noyau, similaire au cadre dmatest Linux, qui peut être développé plus avant pour les applications PCIe DMA au niveau du noyau. Exigences de version Kernel Inclure au moins le commit suivant, sinon, veuillez contacter l'entreprise pour les correctifs :

<!-- en PDF p.39 -->

```text
commit a7c40cb119703e566d9d5befb8c1a7b0533dd7b7
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Tue Jan 17 17:46:48 2023 +0800

    PCI: rockchip: dw-dmatest: Suppport rc dma

    1.Set rc dma as default
    2.Changet to ep dma by sending command:
            echo 0 > ./sys/module/pcie_dw_dmatest/parameters/is_rc

    Change-Id: I9b16c328c08f220772e487c7c796b8898d74ae10
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- en PDF p.39 -->

Tester la configuration de macro

<!-- en PDF p.39 -->

```text
CONFIG_PCIE_DW_DMATEST=y
CONFIG_ROCKCHIP_PCIE_DMA_OBJ=n
```

<!-- en PDF p.39 -->

Configuration du modèle d'interconnexion PCIe pour l'environnement :

<!-- en PDF p.40 -->

Les clients ont configuré l'environnement RK RC - FPGA EP sur leur propre configuration de test local RK est RK RC (configuration RK dmatest) - RK EP (configuration d'interconnexion de puces RK) Remarques : la configuration MPS est 256B La configuration RC et EP nécessitent une mémoire réservée, il est recommandé de réserver 64MB de la mémoire de test à 0x3c000000 (l'adresse de configuration par défaut pour les tests) Il est recommandé de désactiver d'autres contrôleurs PCIe indépendants Testez le code source pcie-dw-misc-dmatest.c pour plus de détails.

<!-- en PDF p.40 -->

```text
static int size = 0x20;
module_param(size, int, 0644);
MODULE_PARM_DESC(size, "each packet size in bytes");

static unsigned int cycles_count = 1;
module_param(cycles_count, uint, 0644);
MODULE_PARM_DESC(cycles_count, "how many erase cycles to do (default 1)");

static bool irq;
module_param(irq, bool, 0644);
MODULE_PARM_DESC(irq, "Using irq? (default: false)");

static unsigned int chn_en = 1;
module_param(chn_en, uint, 0644);
MODULE_PARM_DESC(chn_en, "Each bits for one dma channel, up to 2 channels, (default enable chanel 0)");

static unsigned int rw_test = 3;
module_param(rw_test, uint, 0644);
MODULE_PARM_DESC(rw_test, "Read/Write test, 1-read 2-write 3-both(default 3)");

static unsigned int bus_addr = 0x3c000000;
module_param(bus_addr, uint, 0644);
MODULE_PARM_DESC(bus_addr, "Dmatest chn0 bus_addr(remote), chn1 add offset 0x100000, (default 0x3c000000)");

static unsigned int local_addr = 0x3c000000;
module_param(local_addr, uint, 0644);
MODULE_PARM_DESC(local_addr, "Dmatest chn0 local_addr(local), chn1 add offset 0x100000, (default 0x3c000000)");

static unsigned int test_dev;
module_param(test_dev, uint, 0644);
MODULE_PARM_DESC(test_dev, "Choose dma_obj device,(default 0)");

static bool is_rc = true;
module_param_named(is_rc, is_rc, bool, 0644);
MODULE_PARM_DESC(is_rc, "Test port is rc(default true)");
```

<!-- en PDF p.41 -->

Exemple de référence 1: périphérique RC, canal 0, données écrites, granularité des données 1MB, compte de boucle 1000, adresse locale 0x3c000000, adresse distante 0x3c000000:

<!-- en PDF p.41 -->

```text
echo 0 > ./sys/module/pcie_dw_dmatest/parameters/test_dev
echo 1 > ./sys/module/pcie_dw_dmatest/parameters/is_rc
echo 1 > ./sys/module/pcie_dw_dmatest/parameters/chn_en
echo 1 > ./sys/module/pcie_dw_dmatest/parameters/rw_test
echo 0x100000 > ./sys/module/pcie_dw_dmatest/parameters/size
echo 1000 > ./sys/module/pcie_dw_dmatest/parameters/cycles_count
echo 0x3c000000 > ./sys/module/pcie_dw_dmatest/parameters/local_addr
echo 0x3c000000 > ./sys/module/pcie_dw_dmatest/parameters/bus_addr
echo run > ./sys/module/pcie_dw_dmatest/parameters/dmatest
```

<!-- en PDF p.41 -->

Exemple de référence 2: périphérique EP, canal 0/1 (opération double), données de lecture/écriture, granularité des données 8KB, compte de boucle 10000, adresse locale 0x3c000000, adresse distante 0x3c000000:

<!-- en PDF p.41 -->

```text
echo 0 > ./sys/module/pcie_dw_dmatest/parameters/test_dev
echo 0 > ./sys/module/pcie_dw_dmatest/parameters/is_rc
echo 3 > ./sys/module/pcie_dw_dmatest/parameters/chn_en
echo 3 > ./sys/module/pcie_dw_dmatest/parameters/rw_test
echo 0x2000 > ./sys/module/pcie_dw_dmatest/parameters/size
echo 10000 > ./sys/module/pcie_dw_dmatest/parameters/cycles_count
echo 0x3c000000 > ./sys/module/pcie_dw_dmatest/parameters/local_addr
echo 0x3c000000 > ./sys/module/pcie_dw_dmatest/parameters/bus_addr
echo run > ./sys/module/pcie_dw_dmatest/parameters/dmatest
```

<!-- en PDF p.41 -->

## 8. Statistiques de stabilité du noyau {#8-kernel-stability-statistics}

<!-- en PDF p.41 -->

Les dispositifs PCIe peuvent s'écarter du comportement attendu pendant une longue opération. Récupérer les renseignements pour les analyser. Assurez-vous de commit pcie: rockchip: dw: Add debugfs support is included; sinon obtenir 0001-pcie-rockchip-dw-Add-debugfs-support.patch de Redmine comme décrit dans l'annexe. Utilisation :

<!-- en PDF p.41 -->

<!-- en PDF p.41 -->

1. Identifier le nœud d'adresse du contrôleur du périphérique problématique, qui peut être trouvé dans le journal de dénombrement des démarrages ou directement à partir du dtsi.

<!-- en PDF p.41 -->

2. En prenant fe16000.pcie comme exemple, naviguez dans le répertoire /sys/kernel/debug/fe160000.pcie.

<!-- en PDF p.41 -->

3. echo désactive > err_event pour désactiver toutes les fonctions de statistiques d'événements.

<!-- en PDF p.41 -->

4. echo clear > err_event pour effacer tous les compteurs de statistiques d'événements.

<!-- en PDF p.41 -->

5. echo active > err_event pour activer toutes les fonctions de statistiques d'événements.

<!-- en PDF p.41 -->

6. Commencez le vieillissement de l'appareil pour reproduire votre cas exceptionnel. Après la reproduction, exécutez chat dumpfifo et chat err_event .

<!-- en PDF p.42 -->

7. Comparer les renseignements exportés avec le tableau d'analyse des renseignements sur l'exportation des débogueurs de l'annexe du présent document pour cerner le problème de façon approximative.

<!-- en PDF p.42 -->

## 9. Support AER et support pour les essais d'injection {#9-kernel-aer-support-and-injection-test-support}

<!-- en PDF p.42 -->

La fonction AER (Advanced Error Reporting) est un composant standard fourni par le framework Linux. Il signale les erreurs de communication sous-jacentes à divers démons de l'espace utilisateur et établit des mécanismes de manipulation tolérant les défauts. Dans des environnements d'affaires complexes, les tests d'injection AER peuvent simuler à l'avance divers événements AER afin d'améliorer les procédures de manipulation des exceptions.

<!-- en PDF p.42 -->

1. Activer le support AER et l'injection du noyau pour créer le nœud /dev/aer_inject dans le système:

<!-- en PDF p.42 -->

```text
CONFIG_PCIEAER=y
CONFIG_PCIEAER_INJECT=y
```

<!-- en PDF p.42 -->

2. Configurer la ligne cmd du noyau

<!-- en PDF p.42 -->

```text
#Use RK3588-EVB Linux for example,  add pcie_pme=nomsi
--- a/arch/arm64/boot/dts/rockchip/rk3588-linux.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-linux.dtsi
@@ -12,7 +12,7 @@ aliases {
        };

        chosen: chosen {
-               bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0 irqchip.gicv3_pseudo_nmi=0 root=PARTUUID=614e0000-0000 rw rootwait rcupdate.rcu_expedited=1 rcu_nocbs=all";
+               bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0 irqchip.gicv3_pseudo_nmi=0 root=PARTUUID=614e0000-0000 rw rootwait rcupdate.rcu_expedited=1 rcu_nocbs=all pcie_pme=nomsi";
        };
```

<!-- en PDF p.42 -->

3. Assurez-vous que nous l'avons bien et enregistrez le service aer irq

<!-- en PDF p.42 -->

```text
# check the cmdline for sure we set pcie_pme=nomsi
cat /proc/cmdline
# check the irq
root@debian:/userdata# cat /proc/interrupts | grep aerdrv
 60:      0      0      0      0      0      0     0     0     INTx   0 Edge      PCIe PME, aerdrv, PCIe bwctrl
 63:      0      0      0      1      0      0     0     0     INTx   0 Edge      PCIe PME, aerdrv
110:      0      0      0      0      0      0     0     0     INTx   0 Edge      PCIe PME, aerdrv
```

<!-- en PDF p.42 -->

4. Obtenir l'outil d'injection AER à partir de l'adresse « Acquisition de ressources en développement » mentionnée dans l'annexe du présent document.

<!-- en PDF p.43 -->

5. Interroger l'adresse du périphérique PCIe cible pour les tests :

<!-- en PDF p.43 -->

```text
# Use lspci to obtain the PCIe device address. Example with network card 01:00.0:
00:00.0 PCI bridge: Rockchip Electronics Co., Ltd Device 3576 (rev 01)
01:00.0 Network controller: Broadcom Inc. and subsidiaries Device 449d (rev 02)
```

<!-- en PDF p.43 -->

4. Créer un script de test (exemple):

<!-- en PDF p.43 -->

```text
# Example script name: aer.txt, content:

AER
BUS 1 DEV 0 FN 0        // BUS, DEV, FN correspond to the BDF of the DUT (Device Under Test)
COR_STATUS BAD_TLP      // Test correctable error: bad TLP
HEADER_LOG 0 1 2 3

AER
BUS 1 DEV 0 FN 0        // BUS, DEV, FN correspond to the BDF of the DUT
UNCOR_STATUS COMP_ABORT // Test uncorrectable error: completion abort
HEADER_LOG 4 5 6 7
```

<!-- en PDF p.43 -->

Pour les erreurs correctes, outre BAD_TLP , les types valides comprennent: RCVR , BAD_DLLP , REP_ROLL , REP_TIMER . Pour les erreurs non correctes, outre COMP_ABORT , les types valides incluent: TRAIN , DLP , POISON_TLP , FCP , COMP_TIME , UNX_COM , RX_OVE , MALF_TLP , ECRC , UNSUP . Un script unique peut exécuter différentes configurations d'injection. Personnaliser au besoin.

<!-- en PDF p.43 -->

5. Exécutez le script de test :

<!-- en PDF p.43 -->

```text
root@rk3576-buildroot:/data# ./aer-inject aer.txt
[  459.689869] pcieport 0000:00:00.0: aer_inject: Injecting errors 00000040/00000000 into device 0000:01:00.0
[  459.690302] pcieport 0000:00:00.0: AER: Corrected error message received from 0000:01:00.0
[  459.690376] pci 0000:01:00.0: PCIe Bus Error: severity=Corrected, type=Data Link Layer, (Receiver ID)
[  459.690404] pci 0000:01:00.0:   device [14e4:449d] error status/mask=00000040/00002000
[  459.690434] pci 0000:01:00.0:    [ 6] BadTLP
```

<!-- en PDF p.43 -->

## 10. Support de test d'injection d'erreur du noyau {#10-kernel-error-injection-test-support}

<!-- en PDF p.43 -->

Si le lien PCIe nécessite de tester le pilote de fonction de fin de gamme RC, le firmware de fin de gamme/le firmware de fin de gamme EP/la tolérance d'erreur matérielle duplex IP, des tests d'injection d'erreurs peuvent être activés pour simuler les types d'erreurs qui peuvent survenir pendant l'interaction entre les deux parties, et évaluer la stabilité du logiciel bi-fin et IP. Méthode d'utilisation :

<!-- en PDF p.43 -->

```text
(1) The following commit needs to be included
commit fe835d5fd3329ba629f8c4290c818ef4b8f9895d
Author: Shawn Lin <shawn.lin@rock-chips.com>
Date:   Wed Sep 4 17:04:37 2024 +0800

    PCI: rockchip: dw: Add fault injection support
    Change-Id: Ib214cc1be565bf16bafb6a847215572f35c43753

(2) The functionality described in the "Kernel Stability Statistical Information" section of this document needs to be enabled, and the corresponding controller directory needs to be entered

(3) echo "einj_number enable_or_disable error_type error_number" > fault_injection
    |-------------------|----------------------------------------------------------|
    | Value             |         Meaning                                            |
    |-------------------|----------------------------------------------------------|
    |einj_number:       |Error injection group number, only supports 0 to 6, other values are invalid                         |
    |-------------------|----------------------------------------------------------|
    |enable_or_disable: |Enable or disable error injection, 0 means disable, 1 means enable, other values are invalid      |
    |-------------------|----------------------------------------------------------|
    |error_type:        |Error injection type selection, choose the error type corresponding to the einj_number group number as described in the appendix|
    |-------------------|----------------------------------------------------------|
    |error_number:      |Error injection quantity, only supports 0 to 255, other values are invalid                         |
    |-------------------|----------------------------------------------------------|
    For example, echo "2 1 2 128" > fault_injection, represents enabling einj2 and injecting 128 NAK DLLP packets

(4) Start the PCIe link transmission, for example, NVMe: dd if=/dev/nvme0n1 of=/dev/null bs=1M count=5000

(5) Check if the error occurs: cat err_event
    Rx Recovery Request: 0x1f
    ...
    Tx Nak DLLP: 0x80

(6) Analyze the dual-end software and hardware to see if there are any unexpected software or hardware exceptions
```

<!-- en PDF p.44 -->

## 11. Support de perf pour le noyau {#11-kernel-pmu-perf-support}

<!-- en PDF p.44 -->

### 11.1 Logiciels et configuration {#111-software-and-configuration}

<!-- en PDF p.44 -->

```text
(1) The following five commits must be included:
commit 0270f32f207f5682a729c17e977eb87bba83823e
Author: Shuai Xue <xueshuai@linux.alibaba.com>
Date:   Fri Dec 8 10:56:50 2023 +0800
    UPSTREAM: PCI: Move pci_clear_and_set_dword() helper to PCI header
    Change-Id: I35125190a4dd8ba25e6ec14b4712750605c22285

commit 1b627c690ade9a72e3cd488e2e11edffb5d0e879
Author: Shuai Xue <xueshuai@linux.alibaba.com>
Date:   Fri Dec 8 10:56:49 2023 +0800

    UPSTREAM: PCI: Add Alibaba Vendor ID to linux/pci_ids.h
    Change-Id: I86188f119a42548ab777df0449f7d0a933f34d12

commit dcfa6c8947baeac74ab44ea8f03d3831a062c14b
Author: Shuai Xue <xueshuai@linux.alibaba.com>
Date:   Fri Dec 8 10:56:51 2023 +0800

    BACKPORT: drivers/perf: add DesignWare PCIe PMU driver
    Change-Id: I470f4dc2791168760517c77dd31a4dacd7dab591

commit 6cb6a00862fa29f815412634569e2015f86e397a
Author: Shawn Lin <shawn.lin@rock-chips.com>
Date:   Tue Sep 3 16:24:36 2024 +0800

    perf/dwc_pcie: Add support for Rockchip vendor devices
    Change-Id: I6fde80440d2fa058b38a7d927eb846f477812b5f

commit 50cb3fcd18fb9defe23ba95eb3962a287e957166
Author: Shawn Lin <shawn.lin@rock-chips.com>
Date:   Tue Sep 3 16:24:36 2024 +0800

    PCI: rockchip: dw: Add dwc pmu support for rockchip
    Change-Id: Ia27ee055aa3e63deeb7fd646411c3542b7019288

(2) The kernel must enable the CONFIG_PERF_EVENTS configuration.
(3) The system must integrate the perf tool; if not available, it can be downloaded from the development resource access address mentioned in the appendix of this document.
```

<!-- en PDF p.45 -->

### 11.2 Instructions d'utilisation {#112-usage-instructions}

<!-- en PDF p.45 -->

```text
(1) List all configurations supported by DWC PCIe PMU
root@rk3576-buildroot:/# /userdata/perf list | grep dwc_rootport
  dwc_rootport_0/CFG_RCVRY/                          [Kernel PMU event] #Percentage of time link is in rcvry state
  dwc_rootport_0/L0/                                 [Kernel PMU event] #Percentage of time link is in L0 state
  dwc_rootport_0/L1/                                 [Kernel PMU event] #Percentage of time link is in L1 state
  dwc_rootport_0/L1_1/                               [Kernel PMU event] #Percentage of time link is in L1.1 state
  dwc_rootport_0/L1_2/                               [Kernel PMU event] #Percentage of time link is in L1.2 state
  dwc_rootport_0/L1_AUX/                             [Kernel PMU event] #Status not supported by RK
  dwc_rootport_0/RX_L0S/                             [Kernel PMU event] #Percentage of time RX is in L0s state
  dwc_rootport_0/Rx_CCIX_TLP_Data_Payload/           [Kernel PMU event] #RK does not support CCIX data statistics
  dwc_rootport_0/Rx_PCIe_TLP_Data_Payload/           [Kernel PMU event] #RX TLP data volume
  dwc_rootport_0/TX_L0S/                             [Kernel PMU event] #Percentage of time TX is in L0s state
  dwc_rootport_0/TX_RX_L0S/                          [Kernel PMU event] #Percentage of time both TX and RX are in L0s state
  dwc_rootport_0/Tx_CCIX_TLP_Data_Payload/           [Kernel PMU event] #RK does not support CCIX data statistics
  dwc_rootport_0/Tx_PCIe_TLP_Data_Payload/           [Kernel PMU event] #TX TLP data volume
  dwc_rootport_0/one_cycle/                          [Kernel PMU event] #Not supported by RK
  dwc_rootport_0/rx_ack_dllp,lane=?/                 [Kernel PMU event] #Number of DLLPs acknowledged by RX
  dwc_rootport_0/rx_atomic,lane=?/                   [Kernel PMU event] #Not supported by RK
  dwc_rootport_0/rx_ccix_tlp,lane=?/                 [Kernel PMU event] #Not supported by RK
  dwc_rootport_0/rx_completion_with_data,lane=?/     [Kernel PMU event] #RX completion packets with data
  dwc_rootport_0/rx_completion_without_data,lane=?/  [Kernel PMU event] #RX completion packets without data
  dwc_rootport_0/rx_duplicate_tl,lane=?/             [Kernel PMU event] #Number of RX/TL dup errors
  dwc_rootport_0/rx_io_read,lane=?/                  [Kernel PMU event] #Number of ior packets on RX
  dwc_rootport_0/rx_io_write,lane=?/                 [Kernel PMU event] #Number of iow packets on RX
  dwc_rootport_0/rx_memory_read,lane=?/              [Kernel PMU event] #Number of memr packets on RX
  dwc_rootport_0/rx_memory_write,lane=?/             [Kernel PMU event] #Number of memw packets on RX
  dwc_rootport_0/rx_message_tlp,lane=?/              [Kernel PMU event] #Number of messages received on RX
  dwc_rootport_0/rx_nulified_tlp,lane=?/             [Kernel PMU event] #Number of TLPs discarded due to errors on RX
  dwc_rootport_0/rx_tlp_with_prefix,lane=?/          [Kernel PMU event] #Number of TLPs with prefix on RX
  dwc_rootport_0/rx_update_fc_dllp,lane=?/           [Kernel PMU event] #Number of flow control packets received on RX
  dwc_rootport_0/tx_ack_dllp,lane=?/                 [Kernel PMU event] #Number of DLLPs acknowledged by TX
  dwc_rootport_0/tx_atomic,lane=?/                   [Kernel PMU event] #Not supported by RK
  dwc_rootport_0/tx_ccix_tlp,lane=?/                 [Kernel PMU event] #Not supported by RK
  dwc_rootport_0/tx_completion_with_data,lane=?/     [Kernel PMU event] #TX completion packets with data
  dwc_rootport_0/tx_completion_without_data,lane=?/  [Kernel PMU event] #TX completion packets without data
  dwc_rootport_0/tx_configuration_read,lane=?/       [Kernel PMU event] #Number of cfg-r packets on TX
  dwc_rootport_0/tx_configuration_write,lane=?/      [Kernel PMU event] #Number of cfg-w packets on TX
  dwc_rootport_0/tx_io_read,lane=?/                  [Kernel PMU event] #Number of ior packets on TX
  dwc_rootport_0/tx_io_write,lane=?/                 [Kernel PMU event] #Number of iow packets on TX
  dwc_rootport_0/tx_memory_read,lane=?/              [Kernel PMU event] #Number of memr packets on TX
  dwc_rootport_0/tx_memory_write,lane=?/             [Kernel PMU event] #Number of memw packets on TX
  dwc_rootport_0/tx_message_tlp,lane=?/              [Kernel PMU event] #Number of messages received on TX
  dwc_rootport_0/tx_nulified_tlp,lane=?/             [Kernel PMU event] #Number of TLPs discarded due to errors on TX
  dwc_rootport_0/tx_tlp_with_prefix,lane=?/          [Kernel PMU event] #Number of TLPs with prefix sent by TX
  dwc_rootport_0/tx_update_fc_dllp,lane=?/           [Kernel PMU event] #Number of flow control packets sent by TX

(2) Start a perf feature, using time-based statistics for RX TLP as an example
 /userdata/perf stat -a -e dwc_rootport_0/Rx_PCIe_TLP_Data_Payload/

(3) Initiate transmission
root@rk3576-buildroot:/# dd if=/dev/nvme0n1 of=/dev/null bs=1M count=5000
dd if=/dev/nvme0n1 of=/dev/null bs=1M count=5000
5000+0 records in
5000+0 records out
5242880000 bytes (5.2 GB, 4.9 GiB) copied, 14.9016 s, 352 MB/s

(4) View statistics
Performance counter stats for 'system wide':
5221423060      dwc_rootport_0/Rx_PCIe_TLP_Data_Payload/     (50.01%)
28.298528222 seconds time elapsed

(5) Similarly, test the data volume of TX TLP, and calculate the average RX/TX bandwidth
PCIe RX Bandwidth = Rx_PCIe_TLP_Data_Payload / duration
PCIe TX Bandwidth = Tx_PCIe_TLP_Data_Payload / duration

(6) Statistics for Lane events
Since each Lane has the same events, to avoid generating a large amount of redundant information, it is recommended to specify the Lane ID, for example:
 /userdata/perf stat -a -e dwc_rootport_0/rx_memory_read,lane=1/
```

<!-- en PDF p.48 -->

## 12. Le Conseil de sécurité Questions communes relatives aux applications {#12-common-application-issues}

<!-- en PDF p.48 -->

### 12.1 Les voies peuvent-elles être entrelacées lorsque la position de routage n'est pas optimale? {#121-can-lanes-be-interwoven-when-the-routing-position-is-not-optimal}

<!-- en PDF p.48 -->

1. La prise en charge de l'intersoudure de voie (inversion de voie) est un comportement du protocole matériel, et aucun changement logiciel n'est nécessaire. Cependant, il y a les restrictions suivantes : Dans le cas de 4 voies, la plate-forme RK ne prend actuellement en charge que l'intersoulignement de ligne inverse complète, ce qui signifie que la voie de RC[0.1.2.3] correspond à la voie d'EP[3.2.1.0], et tous les autres scénarios ne sont pas pris en charge.

<!-- en PDF p.48 -->

![Chiffre original en anglais — 48](/docs/rockchip-pcie/assets/en-p048-figure-01.webp)

* Chiffre original en anglais — 48*

<!-- en PDF p.48 -->

Dans le cas de deux voies, la voie de RC[0,1] correspond à la voie de EP[1,0].

<!-- en PDF p.48 -->

2. Il n'est pas possible de combiner des signaux provenant de différents groupes de voies du même côté, comme la voie RC0 TX et la voie1 RX, et ne peut pas être combiné à un groupe de voies pour connecter des dispositifs externes.

<!-- en PDF p.49 -->

### 12.2 Les signaux différentiels sur la même voie peuvent-ils être entrelacés? {#122-can-differential-signals-on-the-same-lane-be-intertwined}

<!-- en PDF p.49 -->

Prend en charge l'inversion PN (polarité Lane), généralement RC TX+ se connecte à EP RX+, RC TX- se connecte à EP RX-, prend en charge le câblage d'inversion PN comme RC TX+ se connecte à EP RX-, et aucun traitement logiciel supplémentaire n'est nécessaire, car le contrôleur PCIe le détecte automatiquement. Ne supporte pas l'intertwining TX/RX, par exemple, RC lie1 TX ne peut pas être connecté à EP lie1TX.

<!-- en PDF p.49 -->

### 12.3 Une interface PCIe unique peut-elle être utilisée pour le fractionnement ou la fusion? {#123-can-a-single-pcie-interface-support-splitting-or-merging}

<!-- en PDF p.49 -->

Certains ports PCIe sur les puces RK peuvent supporter les fonctions de division et de fusion. Veuillez consulter la section « Introduction aux ressources de puce » pour plus de détails, et consultez l'exemple et les explications de dts pour des méthodes spécifiques.

<!-- en PDF p.49 -->

### 12.4 Quels sont les modes d'entrée de l'horloge? {#124-what-clock-input-modes-does-pcie-30-interface-support}

<!-- en PDF p.49 -->

Les modes d'horloge d'entrée pour le PHY de PCIe 3.0 peuvent être HCSL, LPHCSL ou d'autres signaux différentiels, tels que LVDS avec des implémentations supplémentaires de circuits de conversion de niveau, tous conçus pour répondre aux spécifications du PHY.

<!-- en PDF p.49 -->

![Chiffre original en anglais — 49](/docs/rockchip-pcie/assets/en-p049-figure-01.webp)

* Figure originale anglaise — 49*

<!-- en PDF p.49 -->

![Chiffre original en anglais — 49](/docs/rockchip-pcie/assets/en-p049-figure-02.webp)

* Figure originale anglaise — 49*

<!-- en PDF p.50 -->

![Chiffre original en anglais — 50](/docs/rockchip-pcie/assets/en-p050-figure-01.webp)

* Figure originale anglaise — 50*

<!-- en PDF p.50 -->



**Transcription des chiffres sources sous forme de publication**

| Symbole | Paramètre | Min. | Max. | Unités | Conditions |
| --- | --- | --- | --- | --- | --- |
| FREF_CLK | Fréquence de référence des horloges | 19.2 | 200 | MHz | Pas continu; par protocole comme indiqué dans le carnet de données |
| FREF_OFFSET | Dépassement de la fréquence de référence | -100 | 100 | ppm | Tous les protocoles sauf SATA |
| RMSJREF_CLK <= 8 Gbps | L'horloge de référence au hasard |  | 1.6 | ps_rms | RJ intégré de 12 kHz à 20 MHz |
| RMSJREF_CLK <= 8 Gbps | L'horloge de référence au hasard |  | 1.2 | ps_rms | RJ intégré de 2 MHz à 20 MHz |
| DJREF_CLK <= 8 Gbps | L'horloge de référence déterministe |  | 2.8 | Ps, ps | 0,75–10 MHz (déduction), a |
| DJREF_CLK <= 8 Gbps | L'horloge de référence déterministe |  | 5.6 | Ps, ps | 0,2–50 MHz (découplage), a |
| DCREF_CLK | Cycle d'essai | 40 | 60 | % |  |
| VCMREF_CLK | Niveau d'entrée en mode commun | 0 | vp | V | Entrées différentielles |
| VDREF_CLK | Variation différentielle d'entrée | 300 | 2*vp | mVppd | L'entrée différentielle doit satisfaire à la fois à VDREF_CLK et VDSEREF_CLK |
| VDSEREF_CLK | Tension à une seule extrémité de l'horloge différentielle | 0 | vp |  | L'entrée différentielle doit satisfaire à la fois à VDREF_CLK et VDSEREF_CLK |
| SKEWDIF_CLK | Ecran d'entrée différentiel |  | 100 | ps |  |
| SWREF_CLK | Taux d'entrée différentiel de l'horloge | 0.1 |  | V/n | 20–80% |

Pour PCIe, suivez les exigences de spécification du CEM. Note a : Les limites de bruit DJ s'appliquent à l'intérieur d'un décalage par rapport à l'horloge de référence divisée et à ses harmoniques. Les cellules vierges restent vierges comme dans la source.

Le support 1.2 V est en attente de caractérisation et de validation du silicium dans la source; ce n'est pas un point d'exploitation ArmSoM vérifié.

| VPH / vp/vpdig/vptxX | Min. | Tapez | Max. |
| --- | --- | --- | --- |
| VPH | 1.8 V -10% | 1.8 V | 1.8 V +10% |
| VPH | 1.5 V -5% | 1.5 V | 1.5 V +10% |
| VPH | 1.2 V -5% | 1.2 V | 1.2 V +10% |
| Vp/vpdig/vptxX | 0.9 V -7% | 0.9 V | 0.9 V +10% |

### 12.5 Le support de commutateur PCIe existe-t-il? Y a-t-il des recommandations de votre entreprise? {#125-does-pcie-switch-support-exist-are-there-any-recommendations-from-your-company}

<!-- en PDF p.50 -->

### 12.6 Comment déterminer la correspondance entre les contrôleurs et les appareils du système? {#126-how-to-determine-the-correspondence-between-controllers-and-devices-in-the-system}

<!-- en PDF p.50 -->

Prenant la puce RK3568 comme exemple : Le contrôleur PCIe2x1 répartit les adresses bus pour les périphériques entre 0x0~0xf, le contrôleur PCIe3x1 répartit les adresses bus entre 0x10~0x1f et le contrôleur PCIe3x2 répartit les adresses bus entre 0x20~0x2f. À partir de la sortie de lspci, vous pouvez voir les adresses de bus (hautes bits) attribuées à chaque appareil, ce qui vous permet de déterminer la correspondance. La deuxième colonne Classe est le type de dispositif et la troisième colonne VID:PID. Les types de classe peuvent être référencés à https://pci-ids.ucw.cz/read/PD/, et le fournisseur VID et le produit PID peuvent être référencés à http://pci-ids.ucw.cz/v2.2/pci.ids

<!-- en PDF p.50 -->

```text
console:/ # lspci
21:00.0 Class 0108: 144d:a808
20:00.0 Class 0604: 1d87:3566
11:00.0 Class 0c03: 1912:0014
10:00.0 Class 0604: 1d87:3566
01:00.0 Class 0c03: 1912:0014
00:00.0 Class 0604: 1d87:3566
```

<!-- en PDF p.50 -->

Nous pouvons voir que chaque contrôleur réserve 16 niveaux de bus en aval pour connecter des appareils, ce qui signifie que chaque contrôleur peut connecter 16 appareils en aval (y compris les commutateurs), répondant généralement aux exigences. Les lecteurs peuvent sauter l'explication suivante si ce n'est pas nécessaire. Si des ajustements sont en effet nécessaires, veuillez ajuster l'attribution de la portée des trois contrôleurs dans rk3568.dtsi et s'assurer qu'il n'y a pas de chevauchement.

<!-- en PDF p.51 -->

De plus, le réglage de la gamme de bus entraînera des changements dans les intervalles MSI(-X) RID des appareils, donc veuillez ajuster la msi-map en conséquence.

<!-- en PDF p.51 -->

```text
bus-range = <start address   end address>

msi-map = < start address in bus-range << 8
            &its
            start address in bus-range << 8
            total number of buses allocated in bus-range << 8>
```

<!-- en PDF p.51 -->

Par exemple, si la gamme de bus est ajustée à 0x30 ~ 0x60, ce qui signifie que les appareils en aval de ce contrôleur reçoivent des adresses de bus de 0x30 à 0x60, avec un total de bus de 0x30, vous pouvez configurer msi-map = <0x3000 &its 0x3000 0x3000> Et ainsi de suite, et il est essentiel de s'assurer que la gamme de bus et msi-map des trois contrôleurs ne se chevauchent pas, et que la gamme de bus et msi-map sont compatibles entre eux.

<!-- en PDF p.51 -->

### 12.7 Comment déterminer l'état du lien d'un appareil PCIe? {#127-how-to-determine-the-link-status-of-a-pcie-device}

<!-- en PDF p.51 -->

Utilisez l'outil lspci publié par le serveur pour exécuter lspci -vvv pour trouver le linkStat correspondant de l'appareil pour le visualiser; où Speed indique la vitesse, et Largeur se réfère au nombre de voies. Si vous avez besoin d'analyser d'autres informations, veuillez rechercher des références sur Internet.

<!-- en PDF p.51 -->

### 12,7a Capacité d'allocation des MSI (Supplément de source chinoise) {#127a-msi-allocation-capacity-chinese-source-supplement}

Ce paragraphe est présent dans le chinois V6.29.0 §12.8 (p.46) mais absent de l'édition anglaise correspondante. Le nombre assigné aux appareils PCIe dépend des ressources du contrôleur d'interruption. Pour tous les dispositifs en aval de chaque contrôleur, RK1808/RK3566/RK3568/RK3588 fournissent un total de 65535 interruptions MSI; RK3528/RK3562/RK3576 fournissent un total de 32. Ce sont des allégations sources, pas des résultats ArmSoM mesurés.

### 12.8 Est-ce qu'il supporte le mode INT Legacy? Comment forcer l'utilisation de l'INTA Legacy à des interruptions INTD? {#128-does-it-support-legacy-int-mode-how-to-force-the-use-of-legacy-inta-to-intd-interrupts}

<!-- en PDF p.51 -->

Il prend en charge le mode INT. Cependant, la priorité par défaut de la pile de protocole PCIe Linux est MSI-X, MSI, Legacy INT, donc les appareils disponibles conventionnellement ne redemanderont pas Legacy INT. Si le débogage et les tests sont nécessaires, veuillez vous référer au document Documentation/admin-guide/kernel-parameters.txt du noyau où "pci=option[, option...] [PCI] divers sous-systèmes PCI." décrit que MSI peut être désactivé dans la ligne cmd, et le système va forcer par défaut l'utilisation du mécanisme d'allocation d'INT Legacy. En prenant la plate-forme RK356X Android comme exemple, un élément supplémentaire pci=nomsi peut être ajouté aux paramètres cmdline dans arch/arm64/boot/dts/rockchip/rk3568-android.dtsi, en notant qu'il devrait y avoir un espace avant et après l'élément:

<!-- en PDF p.51 -->

```text
bootargs = "...... pci=nomsi ......";
```

<!-- en PDF p.51 -->

Si ajouté avec succès, lspci -vv montrera que les MSI et MSI-X de ce dispositif sont à la fois désactivés (Activable-), et INT Une interruption est attribuée, le numéro d'interruption étant 80. cat /proc/interruptions peut être utilisé pour afficher l'état de l'interruption 80.

<!-- en PDF p.52 -->

```text
01:00.0 Class 0108: Device 14a4:22f1 (rev 01) (prog-if 02)
        Subsystem: Device 1b4b:1093
...
        Interrupt: pin A routed to IRQ 80
...
        Capabilities: [50] MSI: Enable- Count=1/1 Maskable+ 64bit+
                Address: 0000000000000000  Data: 0000
                Masking: 00000000  Pending: 00000000
...
        Capabilities: [b0] MSI-X: Enable- Count=19 Masked-
                Vector table: BAR=0 offset=00002000
                PBA: BAR=0 offset=00003000
```

<!-- en PDF p.52 -->

### 12.9 Comment accéder à l'espace BAR si le processeur fonctionne en mode d'adresse 32 bits ? {#129-how-to-access-bar-space-if-the-cpu-runs-in-32-bit-address-mode}

<!-- en PDF p.52 -->

Par défaut, la puce alloue de l'espace BAR au contrôleur PCIe, qui se trouve au-delà de la plage d'adressage 32 bits. Cependant, notre puce a réservé une adresse BAR inférieure à 32 bits, avec des limitations différentes pour chaque contrôleur. Par exemple, la puce RK3568 n'a que 32MB d'adresse BAR basse position pour chaque contrôleur. Lorsque le processeur RK3568 fonctionne en mode d'adresse 32 bits, nous devrions permettre à l'espace d'adresse basse de réaffecter les plages de chaque nœud PCIe. L'exemple suivant a été modifié pour configurer un espace de configuration 1MB, un espace d'IO 1MB et un espace MEM 32 bits 30MB:

<!-- en PDF p.52 -->

```text
&pcie2x1 {
        ranges = <0x00000800 0x0 0xF4000000 0x0 0xF4000000 0x0 0x100000
                  0x81000000 0x0 0xF4100000 0x0 0xF4100000 0x0 0x100000
                  0x82000000 0x0 0xF4200000 0x0 0xF4200000 0x0 0x1e00000>;
}

&pcie3x1 {
        ranges = <0x00000800 0x0 0xF2000000 0x0 0xF2000000 0x0 0x100000
                  0x81000000 0x0 0xF2100000 0x0 0xF2100000 0x0 0x100000
                  0x82000000 0x0 0xF2200000 0x0 0xF2200000 0x0 0x1e00000>;
}

&pcie3x2 {
        ranges = <0x00000800 0x0 0xF0000000 0x0 0xF0000000 0x0 0x100000
                  0x81000000 0x0 0xF0100000 0x0 0xF0100000 0x0 0x100000
                  0x82000000 0x0 0xF0200000 0x0 0xF0200000 0x0 0x1e00000>;
}
```

<!-- en PDF p.52 -->

Si vous devez ajuster la taille de chaque espace, reportez-vous à la section « Description détaillée de la configuration de l'espace d'adresse PCIe » dans l'annexe.

<!-- en PDF p.53 -->

### 12.10 Comment voir l'adresse de domaine du CPU et l'adresse de domaine du bus PCIe attribuée aux périphériques par la puce, et comment sont-ils correspondants? {#1210-how-to-view-the-cpu-domain-address-and-pcie-bus-domain-address-allocated-to-peripherals-by-the-chip-and-how-do-they-correspond}

<!-- en PDF p.53 -->

En utilisant la commande lspci, vous pouvez afficher l'adresse de domaine CPU et l'adresse de domaine de bus PCIe de chaque périphérique.

<!-- en PDF p.53 -->

```text
root@linaro-alip: /home/linaro# lspci -Vs 0002:21:00.0 -X
0002:21 :00.0 Non-Volatile memory controller: Intel Corporation SSD Pro 7600p/ 760p/E 6100p Series (rev 03) (prog-if 02 [NVM Express] )
    Subsystem: Intel Corporation SSD Pro 7600p/ 760p/E 6100p Series
    Flags: bus master, fast devsel, latency 0, IRQ 114
    Memory at 380900000 (64-bit, non-prefetchable) [size=16K]
    Capabilities: [40] Power Management version 3
    ....

00: 86 80 a6 f1 06 04 10 00 03 02 08 01 00 00 00 00
10: 04 00 90 80 00 00 00 00 00 00 00 00 00 00 00 00
20: 00 00 00 00 00 00 00 00 00 00 00 00 86 80 0b 39
30: 00 00 00 00 40 00 00 00 00 00 00 00 72 01 00 00
```

<!-- en PDF p.53 -->

On peut observer que l'adresse de domaine CPU attribuée au périphérique par la puce est 0x380900000; si le processeur doit accéder au périphérique, il peut utiliser directement les commandes IO ou la commande devmem pour lire 0x380900000. L'adresse de domaine PCIe correspondant pour le bus 0x380900000 peut être lue à partir de l'adresse périphérique BAR0 du PCIe (à partir de la compensation 0x10 à 0x14) sous la forme de « 04 00 90 80 », soit 0x80900000 (le bit 04 le plus bas indique que le type de cette BAR est 64bit MEM). Par conséquent, lorsque le CPU émet un accès à l'adresse de domaine CPU 0x380900000, le service de traduction d'adresses PCIe (ATU), via la relation de sortie configurée, peut émettre l'adresse de domaine de bus PCIe 0x80900000, permettant ainsi au CPU d'accéder aux informations internes du périphérique PCIe. La correspondance entre les deux est définie dans rk3568.dtsi, en prenant pcie3x2 comme exemple:

<!-- en PDF p.53 -->

```text
ranges = <0x00000800 0x0 0x80000000 0x3 0x80000000 0x0 0x800000
          0x81000000 0x0 0x80800000 0x3 0x80800000 0x0 0x100000  IO space
          0x83000000 0x0 0x80900000 0x3 0x80900000 0x0 0x3f700000>; Memory space
```

<!-- en PDF p.53 -->

Par exemple, nous pouvons voir l'attribution détaillée du segment Mémoire. Le premier segment 0x83000000 indique que ce segment mémoire est un espace non préfabriqué 64 bits. 0x3 0x80900000 est l'adresse de domaine CPU attribuée par la puce, c'est-à-dire 0x0000000380900000; 0x0 0x80900000 est l'adresse de domaine PCIe correspondant à l'adresse de domaine CPU attribuée, c'est-à-dire 0x0000000080900000; 0x3f70000 est la taille totale de ce segment mémoire. Il existe donc une relation de décalage de 0x300000000 entre l'adresse d'accès CPU délivrée par le CPU et l'adresse de domaine PCIe convertie, qui est automatiquement convertie par l'ATU en matériel. Pour plus de détails sur la configuration de l'espace d'adresse, reportez-vous à la section « Description détaillée de la configuration de l'espace d'adresse PCIe » de l'annexe.

<!-- en PDF p.54 -->

### 12.11 Comment résilier un seul appareil en aval ou remplacer un appareil en ligne? {#1211-how-to-rescan-a-single-downstream-device-or-replace-a-device-online}

<!-- en PDF p.54 -->

S'il existe les deux prescriptions suivantes, il est nécessaire de réénumérer le dispositif en aval.

<!-- en PDF p.54 -->

1. Le dispositif en aval peut subir des changements d'espace de barre à différents stades;

<!-- en PDF p.54 -->

2. remplacement en ligne du dispositif en aval après qu'il a été endommagé;

<!-- en PDF p.54 -->

```text
(1) Identify the downstream device that needs to be replaced or rescanned. Currently, we take the device with BDF 01:00.0 as an example.
console:/ # /data/lspci -k
00:00.0 Class 0604: Device 1d87:3566 (rev 01)
        Kernel driver in use: pcieport
01:00.0 Class 0c03: Device 1912:0014 (rev 03)

(2) Perform the remove operation on the device, and you can see the corresponding device node and the PCIe driver it runs are uninitialized.
console:/ # echo 1 > /sys/bus/pci/devices/0000\:01\:00.0/remove
[   30.624938] xhci_hcd 0000:01:00.0: remove, state 4
[   30.624985] usb usb8: USB disconnect, device number 1
[   30.625741] xhci_hcd 0000:01:00.0: USB bus 8 deregistered
[   30.626115] xhci_hcd 0000:01:00.0: remove, state 4
[   30.626142] usb usb7: USB disconnect, device number 1
[   30.640977] xhci_hcd 0000:01:00.0: USB bus 7 deregistered
[   32.055886] vcc5v0_otg: disabling
[   32.055920] vcc3v3_lcd1_n: disabling

(3) Check again to confirm that the device is no longer detected.
console:/ # /data/lspci -k
00:00.0 Class 0604: Device 1d87:3566 (rev 01)
        Kernel driver in use: pcieport

(4) Initiate a bus rescan. You can choose either of the following two commands. After execution, the new device will be recognized.
console:/ #  echo 1 > /sys/bus/pci/devices/0000\:00\:00.0/rescan
console:/ #  echo 1 > /sys/bus/pci/rescan
[   33.222240] pci 0000:01:00.0: BAR 0: assigned [mem 0x300900000-0x300900fff 64bit]
[   33.222606] xhci_hcd 0000:01:00.0: xHCI Host Controller
[   33.224875] xhci_hcd 0000:01:00.0: new USB bus registered, assigned bus number 7
[   33.225468] xhci_hcd 0000:01:00.0: hcc params 0x002841eb hci version 0x100 quirks 0x0000000000000090
[   33.226318] usb usb7: New USB device found, idVendor=1d6b, idProduct=0002, bcdDevice= 4.19
[   33.226329] usb usb7: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[   33.226345] usb usb7: Product: xHCI Host Controller
[   33.226355] usb usb7: Manufacturer: Linux 4.19.172 xhci-hcd
[   33.226364] usb usb7: SerialNumber: 0000:01:00.0
[   33.227661] hub 7-0:1.0: USB hub found
[   33.227716] hub 7-0:1.0: 1 port detected
[   33.228252] xhci_hcd 0000:01:00.0: xHCI Host Controller
[   33.228581] xhci_hcd 0000:01:00.0: new USB bus registered, assigned bus number 8
[   33.226816] xhci_hcd 0000:01:00.0: Host supports USB 3.0 SuperSpeed
[   33.228678] usb usb8: We don't know the algorithms for LPM for this host, disabling LPM.
[   33.228783] usb usb8: New USB device found, idVendor=1d6b, idProduct=0003, bcdDevice= 4.19
[   33.228796] usb usb8: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[   33.228803] usb usb8: Product: xHCI Host Controller
[   33.228809] usb usb8: Manufacturer: Linux 4.19.172 xhci-hcd
[   33.228814] usb usb8: SerialNumber: 0000:01:00.0
[   33.229360] hub 8-0:1.0: USB hub found
[   33.229406] hub 8-0:1.0: 4 ports detected
[   33.556216] usb 7-1: new high-speed USB device number 2 using xhci_hcd
[   33.700886] usb 7-1: New USB device found, idVendor=2109, idProduct=3431, bcdDevice= 4.20
[   33.700913] usb 7-1: New USB device strings: Mfr=0, Product=1, SerialNumber=0
[   33.700920] usb 7-1: Product: USB2.0 Hub
[   33.702398] hub 7-1:1.0: USB hub found
[   33.702642] hub 7-1:1.0: 4 ports detected
```

<!-- en PDF p.55 -->

### 12.12 Comment gérer la cohérence des caches pour les périphériques PCIe et leurs pilotes de fonction? {#1212-how-to-handle-cache-coherence-for-pcie-peripherals-and-their-function-drivers}

<!-- en PDF p.55 -->

Selon les définitions de protocole PCIe de Snoop et No Snoop, lorsqu'un périphérique envoie une demande d'accès au système hôte, son paquet TLP doit définir le bit d'attribut No Snoop pour indiquer si l'assistance matérielle du système hôte est nécessaire pour maintenir la cohérence du cache.

<!-- en PDF p.55 -->

| Pas de snoop bit | Type de cohérence de cache | Modèle de gestion | Remarques |
| --- | --- | --- | --- |
| 0 | Snoop | Le matériel assure la cohérence du cache | Les paquets Cfg, E/S, Messages, MSI(-x) doivent être définis à 0 |
| 1 | Pas de snoop | Le pilote périphérique maintient la cohérence du cache | - |

<!-- en PDF p.55 -->

Lorsqu'un périphérique émet un paquet TLP à écrire à la mémoire hôte, si son bits No Snoop est 0, lors de l'entrée dans le système hôte, le RC vérifie si l'adresse en cours d'écriture se trouve dans le cache d'un autre processeur. Si oui, une opération d'invalidation doit être effectuée sur tous les processeurs qui ont cette adresse mise en cache après que les données sont écrites à la mémoire physique. Lorsqu'un périphérique envoie un paquet TLP pour récupérer les données de la mémoire hôte et les envoyer au périphérique, si son bits No Snoop est 0, le RC vérifie les caches de tous les processeurs pour déterminer si l'adresse où les données du paquet TLP sont situées a été mise en cache par un autre processeur. Si oui, une opération de chasse d'eau doit être effectuée avant de récupérer les données. Certains jetons de l'architecture de la plate-forme RK ne prennent pas en charge le type Snoop et sont traités uniformément avec No Snoop réglé sur 1. Par conséquent, les pilotes de fonction en cours d'exécution doivent maintenir eux-mêmes la cohérence du cache. Pour ceux qui prennent en charge le type Snoop, la puce peut assurer la cohérence du cache.

<!-- en PDF p.56 -->

| Plateformes ne soutenant pas PCIe Cache Cohérence | Plateformes d'appui à la cohérence PCIe Cache |
| --- | --- |
| RK1808, RK3528, RK3562, RK3566, RK3568, RK3588(s) | RK3576 |

<!-- en PDF p.56 -->

### 12.13 Est-ce que PCIe Support de périphérique utilisant la méthode Beacon pour réveiller le contrôleur d'hôte? {#1213-does-pcie-device-support-using-beacon-method-to-wake-up-the-host-controller}

<!-- en PDF p.56 -->

La plate-forme RK ne supporte pas le réveil du contrôleur hôte depuis l'état L2 en envoyant une balise depuis un périphérique PCIe. S'il y a un besoin de fonctionnalité de réveil, veuillez utiliser le signal #WAKE comme méthode source de réveil GPIO pour implémenter.

<!-- en PDF p.56 -->

### 12.14 Comment lancer des interruptions de MSI depuis RK PCIe EP via Command ? {#1214-how-to-initiate-msi-interrupts-from-rk-pcie-ep-via-command}

<!-- en PDF p.56 -->

Confirmations pré-test : Le pilote de fonction pour EP est en cours d'exécution sur RC et a demandé des interruptions de MSI Le registre client RK PCIe EP PCIE_CLIENT_MSI_GEN_CON prend en charge les interruptions de MSI, avec un registre 32 bits correspondant à 32 interruptions de MSI. Prendre RK3588 comme exemple:

<!-- en PDF p.56 -->

```text
io -4 0xFE150038 1
```

<!-- en PDF p.56 -->

En outre, il est également possible : De définir l'ATU sortant, CPU écrit pour lancer l'écriture de mémoire ou par le transfert DMA pour lancer l'écriture de mémoire Autres notes : Certains PC ne peuvent demander qu'une seule interruption MSI, y compris les systèmes Linux et Windows, principalement limitée par les configurations PC BIOS, comme : virtualisation Intel BIOS et configuration VT-d Prise en charge du remapper intermittent RK3588 RC peut demander jusqu'à 32 interruptions MSI

<!-- en PDF p.56 -->

### 12.15 Comment lancer des interruptions MSI-X depuis RK PCIe EP via Command ? {#1215-how-to-initiate-msi-x-interrupts-from-rk-pcie-ep-via-command}

<!-- en PDF p.56 -->

Principe Le PC configure la table MSI à travers le mapping standard de bouchon MSI-X BAR4. Exemple RK3568

<!-- en PDF p.57 -->

```text
# After loading the driver, the msix configuration status can be viewed from the device side by executing the following two commands to see the MSI-X table
io -4 0xfe280270 0x10001      # Enable Dbi writeable during testing
io -4 -l 0x100 0xf6300000
io -4 0xfe280270 0x10000

f6300000:  fee02004 00000000 00000024 00000000
f6300010:  fee08004 00000000 00000024 00000000
f6300020:  fee01004 00000000 00000024 00000000
f6300030:  fee02004 00000000 00000025 00000000
f6300040:  fee08004 00000000 00000025 00000000
f6300050:  fee01004 00000000 00000025 00000000
f6300060:  fee02004 00000000 00000026 00000000
f6300070:  fee04004 00000000 00000026 00000000
f6300080:  00000000 00000000 00000000 00000001
f6300090:  00000000 00000000 00000000 00000001
f63000a0:  00000000 00000000 00000000 00000001
f63000b0:  00000000 00000000 00000000 00000001
f63000c0:  00000000 00000000 00000000 00000001
f63000d0:  00000000 00000000 00000000 00000001
f63000e0:  00000000 00000000 00000000 00000001
f63000f0:  00000000 00000000 00000000 00000001

# Since the current business does not provide an MSI-X interface example, MSI-X can be triggered in the following way
# Set device outbound, the default RK EP outbound configuration CPU addr is 0xf0000000, unchanged during testing, or Bar outbound configuration can be completed through the kernel interface
io -4 0xf6300014 0xfee00000    # Points to the output address of the previous io -4 -l 0x100 0xf5300000
io -4 0xf6300018 0x0

# Trigger MSI-X
io -4 0xf0002004 0x24
io -4 0xf0008004 0x24
io -4 0xf0001004 0x24
io -4 0xf0002004 0x25
io -4 0xf0008004 0x25
io -4 0xf0001004 0x25
io -4 0xf0002004 0x26
io -4 0xf0004004 0x26
```

<!-- en PDF p.57 -->

Exemple de RK3588

<!-- en PDF p.57 -->

```text
# After loading the driver, the msix configuration status can be viewed from the device side by executing the following two commands to see the MSI-X table
io -4 0xfe150270 0x10001       # Enable Dbi writeable during testing
io -4 -l 0x100 0xf5300000
io -4 0xfe150270 0x10000

f5300000:  fee02004 00000000 00000024 00000000
f5300010:  fee08004 00000000 00000024 00000000
f5300020:  fee01004 00000000 00000024 00000000
f5300030:  fee02004 00000000 00000025 00000000
f5300040:  fee08004 00000000 00000025 00000000
f5300050:  fee01004 00000000 00000025 00000000
f5300060:  fee02004 00000000 00000026 00000000
f5300070:  fee04004 00000000 00000026 00000000
f5300080:  00000000 00000000 00000000 00000001
f5300090:  00000000 00000000 00000000 00000001
f53000a0:  00000000 00000000 00000000 00000001
f53000b0:  00000000 00000000 00000000 00000001
f53000c0:  00000000 00000000 00000000 00000001
f53000d0:  00000000 00000000 00000000 00000001
f53000e0:  00000000 00000000 00000000 00000001
f53000f0:  00000000 00000000 00000000 00000001

# Since the current business does not provide an MSI-X interface example, MSI-X can be triggered in the following way
# Set device outbound, the default RK EP outbound configuration CPU addr is 0xf0000000, unchanged during testing, or Bar outbound configuration can be completed through the kernel interface
io -4 0xf5300014 0xfee00000    # Points to the output address of the previous io -4 -l 0x100 0xf5300000
io -4 0xf5300018 0x0

# Trigger MSI-X
io -4 0xf0002004 0x24
io -4 0xf0008004 0x24
io -4 0xf0001004 0x24
io -4 0xf0002004 0x25
io -4 0xf0008004 0x25
io -4 0xf0001004 0x25
io -4 0xf0002004 0x26
io -4 0xf0004004 0x26
```

<!-- en PDF p.58 -->

### 12.16 Comment modifier et augmenter l'espace d'adresse de cartographie 32bits-np? {#1216-how-to-modify-and-increase-the-32bits-np-mapping-address-space}

<!-- en PDF p.58 -->

Contexte L'espace PCIe mmio est l'espace d'adresse cartographié pour les transferts PCIe initiés par le CPU, avec des adresses physiques dédiées, et Dram n'inclut pas ce segment d'espace. Chaque contrôleur PCIe dispose d'un espace dédié mmio, typiquement 32MB d'espace d'adresse 32bits et 1GB d'espace d'adresse 64bits. La plage PCIe est la cartographie entre l'adresse d'accès CPU et l'adresse virtuelle du domaine PCI. Le principe d'attribution pour la plage PCIe est : L'adresse de domaine ne doit pas se chevaucher avec l'adresse physique Dram pour éviter la confusion d'adresse EP end DMA conduisant à des erreurs d'accès ; L'adresse de domaine par défaut est attribuée au contrôleur PCIe correspondant mmio physique

<!-- en PDF p.59 -->

adresse, correspondant à un seul et même avec l'espace PCIe mmio Pour étendre l'espace limité d'adresse de domaine 32 bits non préfetchable (32 bits-np), partagez des adresses de domaine 32 bits-np entre les autres contrôleurs PCIe. Raison : Les adresses MMIO physiques requises pour étendre les domaines 32bits-np doivent être empruntées à l'espace MMIO physique *64bit du même contrôleur*. Les adresses MMIO physiques d'autres contrôleurs PCIe ne peuvent pas être utilisées. Pour élargir l'espace d'adresse de domaine 32bits-np, veuillez consulter la section Carte du système TRM-S pour identifier les grands blocs disponibles d'adresses physiques MMIO 32bits assignées à d'autres IP.Si disponibles, empruntez ces adresses pour servir d'adresses de domaine 32bits-np. Si vous n'êtes pas disponible, utilisez l'espace réservé de mémoire dans la gamme 4GB pour une allocation supplémentaire. La configuration par défaut est confirmée, en prenant RK3588 comme exemple :

<!-- en PDF p.59 -->

```text
[    5.325570] pci_bus 0000:00: root bus resource [mem 0xf0200000-0xf0ffffff]
           # RC 14MB 32bits-np mem
[    5.325577] pci_bus 0000:00: root bus resource [mem 0x900000000-0x93fffffff pref]
          # RC 1GB 64bits-pref mem
```

<!-- en PDF p.59 -->

Question : L'attribution par défaut de l'espace 32bits-np est insuffisante :

<!-- en PDF p.59 -->

```text
[   11.646077] pci 0000:01:00.0: reg 0x10: [mem 0x00000000-0x00ffffff 64bit]   # Dev requires a total of 26MB 32bits-np, and will eventually align to a requirement of 32MB space
[   11.646113] pci 0000:01:00.0: reg 0x18: [mem 0x00000000-0x007fffff 64bit]
[   11.646150] pci 0000:01:00.0: reg 0x20: [mem 0x00000000-0x001fffff 64bit]
...
[   11.971710] pci 0000:01:00.0: BAR 0: no space for [mem size 0x01000000 64bit]
[   11.971713] pci 0000:01:00.0: BAR 0: failed to assign [mem size 0x01000000 64bit]
[   11.971717] pci 0000:01:00.0: BAR 2: no space for [mem size 0x00800000 64bit]
[   11.971720] pci 0000:01:00.0: BAR 2: failed to assign [mem size 0x00800000 64bit]
[   11.971723] pci 0000:01:00.0: BAR 4: no space for [mem size 0x00200000 64bit]
[   11.971726] pci 0000:01:00.0: BAR 4: failed to assign [mem size 0x00200000 64bit]
```

<!-- en PDF p.59 -->

Référence de solution de patch Reportez-vous à la MRT pour confirmer l'espace mémoire dédié à PCIe, puis ajoutez les ressources manquantes de la gamme de mem. Exemple 1: La configuration de l'espace de cartographie RK3588 pcie3x4 de 240MB 32bits-np modifie l'attribut correspondant rk3588.dtsi de la plage de nœuds:

<!-- en PDF p.59 -->

```text
ranges = <0x00000800 0x0 0xff000000 0x0 0xf0000000 0x0 0x100000
          0x81000000 0x0 0xff100000 0x0 0xf0100000 0x0 0x100000
          0x82000000 0x0 0xf0000000 0x9 0x00000000 0x0 0x0f000000
          0xc3000000 0x9 0x10000000 0x9 0x10000000 0x0 0x30000000>;
```

<!-- en PDF p.59 -->

Exemple 2: La configuration de l'espace de cartographie RK3588s pcie2x1l2 de 240MB 32bits-np modifie l'attribut correspondant rk3588s.dtsi du noyau comme suit:

<!-- en PDF p.60 -->

```text
ranges = <0x00000800 0x0 0xff000000 0x0 0xf4000000 0x0 0x100000
          0x81000000 0x0 0xff100000 0x0 0xf4100000 0x0 0x100000
          0x82000000 0x0 0xf0000000 0xa 0x00000000 0x0 0x0f000000
          0xc3000000 0xa 0x10000000 0xa 0x10000000 0x0 0x30000000>;
```

<!-- en PDF p.60 -->

Exemple 3: modification de la configuration de l'espace de cartographie RK3588 pcie2x1l0 de 240MB 32bits-np, modifier l'attribut correspondant de la plage de nœuds rk3588.dtsi du noyau pour:

<!-- en PDF p.60 -->

```text
ranges = <0x00000800 0x0 0xff000000 0x0 0xff000000 0x0 0x100000
          0x81000000 0x0 0xff100000 0x0 0xff100000 0x0 0x100000
          0x82000000 0x0 0xf0000000 0x9 0x80000000 0x0 0x0f000000
          0xc3000000 0x9 0x90000000 0x9 0x90000000 0x0 0x30000000>;
```

<!-- en PDF p.60 -->

Exemple 4: modification de la configuration d'espace de cartographie de RK3568 pcie3x2 de 240MB 32bits-np, modifier l'attribut correspondant de la plage de nœuds rk356x.dtsi du noyau pour:

<!-- en PDF p.60 -->

```text
ranges = <0x00000800 0x0 0xff000000 0x0 0xf0000000 0x0 0x100000
          0x81000000 0x0 0xff100000 0x0 0xf0100000 0x0 0x100000
          0x82000000 0x0 0xf0000000 0x3 0x80000000 0x0 0x0f000000
          0xc3000000 0x3 0x90000000 0x3 0x90000000 0x0 0x30000000>;
```

<!-- en PDF p.60 -->

Exemple 5 : À partir de l'exemple 1, ajouter une mémoire de mappage 256M à 0x30000000 et réserver la mémoire au besoin :

<!-- en PDF p.60 -->

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi b/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
index a10dad37f9cf..d1b16e13c459 100644
--- a/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
@@ -233,6 +233,15 @@ wireless_wlan: wireless-wlan {
                WIFI,poweren_gpio = <&gpio3 RK_PB1 GPIO_ACTIVE_HIGH>;
                status = "okay";
        };
+
+       reserved-memory {
+               #address-cells = <2>;
+               #size-cells = <2>;
+               ranges;
+               pcie3x4_range: pcie3x4-range@30000000 {
+                       reg = <0x0 0xdfe00000 0x0 0x10200000>;
+               };
+       };
 };

 &backlight {
diff --git a/arch/arm64/boot/dts/rockchip/rk3588.dtsi b/arch/arm64/boot/dts/rockchip/rk3588.dtsi
index ad414c61fd38..096f16740e11 100644
--- a/arch/arm64/boot/dts/rockchip/rk3588.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588.dtsi
@@ -601,10 +601,11 @@ pcie3x4: pcie@fe150000 {
                phys = <&pcie30phy>;
                phy-names = "pcie-phy";
                power-domains = <&power RK3588_PD_PCIE>;
-               ranges = <0x00000800 0x0 0xf0000000 0x0 0xf0000000 0x0 0x100000
-                         0x81000000 0x0 0xf0100000 0x0 0xf0100000 0x0 0x100000
-                         0x82000000 0x0 0xf0200000 0x0 0xf0200000 0x0 0xe00000
-                         0xc3000000 0x9 0x00000000 0x9 0x00000000 0x0 0x40000000>;
+                ranges = <0x00000800 0x0 0xdfe00000 0x0 0xf0000000 0x0 0x100000
+                          0x81000000 0x0 0xdff00000 0x0 0xf0100000 0x0 0x100000
+                          0x82000000 0x0 0xe0000000 0x9 0x00000000 0x0 0x20000000 // Extended to 512MB
+                          0xc3000000 0x9 0x20000000 0x9 0x20000000 0x0 0x20000000>;
                reg = <0x0 0xfe150000 0x0 0x10000>,
                      <0xa 0x40000000 0x0 0x400000>;
                reg-names = "pcie-apb", "pcie-dbi";
```

<!-- en PDF p.61 -->

### 12.17 Comment configurer la taille maximale de la charge utile? {#1217-how-to-configure-maximum-payload-size}

<!-- en PDF p.61 -->

PCIe transmet des données sous forme de TLP, et la taille maximale de charge utile (appelée MPS) détermine le nombre maximal d'octets que le TLP d'un appareil PCIe peut transférer. La taille du MPS est négociée par les appareils aux deux extrémités du lien PCIe, et lorsqu'un périphérique PCIe envoie un TLP, sa charge utile maximale ne peut pas dépasser la valeur du MPS. Le noyau fournit une configuration basée sur DTS pour les différentes options de sous-systèmes PCI. Pour une référence détaillée, voir le document "Documentation/admin-guide/kernel-parameters.txt". Les configurations correspondantes sont les suivantes:

<!-- en PDF p.61 -->

```text
pcie_bus_tune_off  # Disable MPS adjustment, use the device's default value
pcie_bus_safe      # Enable MPS adjustment, set the maximum MPS value supported by all devices
pcie_bus_perf      # Enable MPS adjustment, set the maximum MPS based on the parent bus and its own capability
pcie_bus_peer2peer # Enable MPS adjustment, set all devices to have an MPS of 128B
```

<!-- en PDF p.61 -->

Explication : Le mécanisme de configuration par défaut du noyau pour la taille maximale de charge utile est pcie_bus_tune_off . Il est généralement possible d'ajouter directement l'attribut pci=pcie_bus_safe dans les bootargs dts.

<!-- en PDF p.61 -->

### 12.18 Comment corriger les numéros d'identification des appareils dénombrés? {#1218-how-to-fix-the-id-numbers-of-enumerated-devices}

<!-- en PDF p.61 -->

Lorsque plusieurs PCIe de même type apparaissent dans un système, comme plusieurs cartes réseau, l'ordre d'initialisation n'est pas fixé, de sorte que quel périphérique eth0 représente n'est pas corrigé. La même situation s'applique également aux NVMe, etc. Si les utilisateurs veulent corriger l'ID du périphérique énuméré, ils doivent modifier le pilote de fonction correspondant. La base théorique de la modification est que le numéro de bus de l'appareil est attribué par DTS. Les deux exemples suivants peuvent être cités :

<!-- en PDF p.61 -->

```text
If RK3588 is connected to three network cards and wants to fix the order as follows:
pcie2x1l0: pcie@fe170000 => eth1
pcie2x1l2: pcie@fe190000 => eth2
pcie2x1l1: pcie@fe180000 => eth3

By querying dtsi, it is known that:
pcie2x1l0 node: bus-range = <0x20 0x2f> -> The bus number allocated to the network card is 0x21 -> eth1
pcie2x1l2 node: bus-range = <0x40 0x4f> -> The bus number allocated to the network card is 0x41 -> eth2
pcie2x1l1 node: bus-range = <0x30 0x3f> -> The bus number allocated to the network card is 0x31 -> eth3

Modify the corresponding function driver to change the name registered to the network subsystem before the register_netdev function is called.
--- a/drivers/net/ethernet/realtek/r8168/r8168_n.c
+++ b/drivers/net/ethernet/realtek/r8168/r8168_n.c
@@ -25481,6 +25481,18 @@ static const struct net_device_ops rtl8168_netdev_ops = {
 };
 #endif

+static void pci_bus_nr_2_id(struct pci_dev *pdev, struct net_device *ndev )
+{
+
+       dev_info(&pdev->dev, "%s pdev->bus->number = 0x%x\n",
+                __func__, pdev->bus->number);
+
+       if(pdev->bus->number == 0x21)
+               strcpy(ndev->name, "eth1");
+       if(pdev->bus->number == 0x41)
+               strcpy(ndev->name, "eth2");
+       if(pdev->bus->number == 0x31)
+               strcpy(ndev->name, "eth3");
+}
+
 static int __devinit
 rtl8168_init_one(struct pci_dev *pdev,
                  const struct pci_device_id *ent)
@@ -25624,7 +25636,7 @@ rtl8168_init_one(struct pci_dev *pdev,
                 rtl8168_set_eeprom_sel_low(tp);

         rtl8168_get_mac_address(dev);
-
+        pci_bus_nr_2_id(pdev, dev); // The modification must be before register_netdev()
         tp->fw_name = rtl_chip_fw_infos[tp->mcfg].fw_name;

Similarly, NVMe storage can be modified in a similar way.
--- a/drivers/nvme/host/core.c
+++ b/drivers/nvme/host/core.c
@@ -5169,6 +5169,19 @@ static void nvme_free_ctrl(struct device *dev)
                nvme_put_subsystem(subsys);
 }

+static void pci_bus_nr_2_id(struct pci_dev *pdev, struct nvme_ctrl *ctrl)
+{
+       dev_info(&pdev->dev, "%s pdev->bus->number = 0x%x\n",
+                __func__, pdev->bus->number);
+
+       if(pdev->bus->number == 0x21)
+               ctrl->instance = 1; //pcie2x1l0 -> nvme1
+       if(pdev->bus->number == 0x41)
+               ctrl->instance = 2; //pcie2x1l2 -> nvme2
+       if(pdev->bus->number == 0x31)
+               ctrl->instance = 3; //pcie2x1l1 -> nvme3
+}
+
 /*
  * Initialize a NVMe controller structures.  This needs to be called during
  * earliest initialization so that we have the initialized structured around
@@ -5178,6 +5191,7 @@ int nvme_init_ctrl(struct nvme_ctrl *ctrl, struct device *dev,
                const struct nvme_ctrl_ops *ops, unsigned long quirks)
 {
        int ret;
+       struct pci_dev *pdev = container_of(dev, struct pci_dev, dev);

        ctrl->state = NVME_CTRL_NEW;
        clear_bit(NVME_CTRL_FAILFAST_EXPIRED, &ctrl->flags);
@@ -5214,6 +5228,8 @@ int nvme_init_ctrl(struct nvme_ctrl *ctrl, struct device *dev,
                goto out;
        ctrl->instance = ret;

+       pci_bus_nr_2_id(pdev, ctrl);
        device_initialize(&ctrl->ctrl_device);
        ctrl->device = &ctrl->ctrl_device;
        ctrl->device->devt = MKDEV(MAJOR(nvme_ctrl_base_chr_devt),
```

<!-- en PDF p.63 -->

### 12.19 Comment entrer dans le mode de test PCIe? {#1219-how-to-enter-pcie-test-mode}

<!-- en PDF p.63 -->

Suite de test standard Consultez la section « Configurations communes pour le contrôleur DTS » pour l'explication de la propriété rockchip,compliance-mode. Diagramme des yeux de signal TX périphérique filer directement le signal TX pour la mesure, et les résultats ne peuvent généralement pas être comparés directement avec les résultats de la suite d'essai standard, mais ne peuvent être utilisés que pour la comparaison entre les appareils du même modèle. Les mesures du signal doivent se référer au protocole standard PCIe. Aucune configuration logicielle spéciale n'est requise et des tests de bande passante peuvent être effectués après le recensement des appareils, comme l'utilisation de la commande fio pour NVMe pour tester la lecture et l'écriture. Paramètres PCIe 3.0 PHY Non pris en charge pour l'ajustement par le logiciel PCIe Gen3 utilise un PHY dédié, et les paramètres logiciels sont déjà les meilleurs paramètres d'ajustement, qui ne sont pas pris en charge pour l'ajustement.

<!-- en PDF p.64 -->

La plupart des paramètres TX/RX pour PCIe Gen3 sont le résultat d'un réglage PHY et ne sont pas pris en charge pour l'ajustement. PCIe 2.0 Paramètres PHY Non recommandé pour l'ajustement par logiciel PCIe Gen1/2 Les PHY utilisent généralement la combophie, et les paramètres logiciels sont déjà les meilleurs paramètres, qui ne permettent généralement pas d'autres ajustements. Si la qualité du signal est médiocre : confirmer si la méthode de test du signal est normalisée? confirmer si le PCB est conforme aux spécifications du dessin RK EVB? S'il est finalement confirmé qu'il y a un défaut important de signal, veuillez optimiser la conception du matériel PCB.

<!-- en PDF p.64 -->

### 12.20 Comment maintenir le PCIe opérationnel pendant l'état de sommeil secondaire {#1220-how-to-keep-pcie-operational-during-secondary-sleep-state}

<!-- en PDF p.64 -->

La stratégie par défaut de veille pour PCIe est actuellement la suivante : Envoyez un paquet PME_Turn_Off pour faire entrer les deux extrémités dans l'état L2. Arrêtez la sortie de l'horloge de référence, éteignez la puissance EP et les deux extrémités entrent dans l'état froid D3. Trust Firmware permet de réduire les bus et PLL concernés. Après s'être réveillé, l'appareil est réscanné et énuméré. Certains appareils, comme le Wi-Fi, doivent supporter la fonction de réveil de l'hôte, ils doivent garder leur puissance pendant la veille secondaire, de sorte que leurs nœuds de puissance ne sont pas configurés pour contrôler le noeud PCIe (vpcie3v3- approvisionnement), mais sont contrôlés par le pilote de fonction Wi-Fi. Si, en plus de la puissance, certains dispositifs ne permettent pas l'arrêt de l'horloge/lien, il est nécessaire de:

<!-- en PDF p.64 -->

1. Commenter la fonction veille-sommeil du pilote PCIe.

<!-- en PDF p.64 -->

```text
--- a/drivers/pci/controller/dwc/pcie-dw-rockchip.c
+++ b/drivers/pci/controller/dwc/pcie-dw-rockchip.c
@@ -1902,6 +1902,8 @@ static int __maybe_unused rockchip_dw_pcie_suspend(struct device *dev)
        struct dw_pcie *pci = rk_pcie->pci;
        u32 status;

+       return 0;
+
        /*
         * This is as per PCI Express Base r5.0 r1.0 May 22-2019,
         * 5.2 Link State Power Management (Page #440).
@@ -1997,6 +1999,8 @@ static int __maybe_unused rockchip_dw_pcie_resume(struct device *dev)
        struct dw_pcie *pci = rk_pcie->pci;
        int ret;

+       return 0;
```

<!-- en PDF p.64 -->

2. Gardez toujours le PCIe PD allumé, et la puissance du bus allumée.

<!-- en PDF p.64 -->

```text
# 1. Query the power-domains node referenced by the PCIe controller node in the dtsi
pcie0: pcie@2a200000 {
    ...
    power-domains = <&power RK3576_PD_PHP>;
    ...
};

# 2. Configure this power-domain node to always be on, and modify the power control in the sleep state
--- a/arch/arm64/boot/dts/rockchip/rk3576.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3576.dtsi
@@ -1717,11 +1717,8 @@
rockchip_suspend: rockchip-suspend {
    compatible = "rockchip,pm-config";
    status = "disabled";

    rockchip,sleep-debug-en = <0>;
    rockchip,sleep-mode-config = <
            (0
-           | RKPM_SLP_ARMOFF_LOGOFF
-           | RKPM_SLP_PMU_PMUALIVE_32K
-           | RKPM_SLP_PMU_DIS_OSC
+           | RKPM_SLP_ARMOFF_DDRPD
            | RKPM_SLP_PMIC_LP
-           | RKPM_SLP_32K_EXT
            )
    >;

@@ -2325,7 +2325,7 @@
power-domain@RK3576_PD_PHP {
    reg = <RK3576_PD_PHP>;
    #address-cells = <1>;
    #size-cells = <0>;
    pm_qos = <&qos_mmu0>,
             <&qos_mmu1>;
-
+   rockchip,always-on;
    power-domain@RK3576_PD_SUBPHP {
        reg = <RK3576_PD_SUBPHP>;
    };
```

<!-- en PDF p.65 -->

3. Contactez l'équipe technique pour obtenir le firmware bl31 mis à jour pour garder le bus et PLL en vie. Puis recompilez le micrologiciel U-boot.

<!-- en PDF p.66 -->

## 13. Anomalies de dépannage {#13-troubleshooting-anomalies}

<!-- en PDF p.66 -->

### 13.1 Défaillance du chargement du pilote {#131-driver-loading-failure}

<!-- en PDF p.66 -->

```text
[    0.417008] rk-pcie 3c0000000.pcie: Linked as a consumer to regulator.14
[    0.417477] rk-pcie 3c0800000.pcie: Linked as a consumer to regulator.14
[    0.417648] rk-pcie 3c0800000.pcie: phy init failed
```

<!-- en PDF p.66 -->

Motif de l'exception : Le nœud phy correspondant pour ce contrôleur n'est pas correctement activé dans les dts.

<!-- en PDF p.66 -->

```text
[    0.195567] rochchip_p3phy_init: lock failed 0x6890000, check input refclk and power supply
[    0.195585] phy phy-fe8c0000.phy.8: phy init failed --> -110
[    0.195599] rk-pcie 3c0800000.pcie: fail to init phy, err -110
[    0.195611] rk-pcie 3c0800000.pcie: phy init failed
```

<!-- en PDF p.66 -->

Motif de l'exception : L'alimentation électrique ou l'horloge d'entrée du PCIe 3.0 PHY est anormale, ce qui entraîne une défaillance du fonctionnement du physique.

<!-- en PDF p.66 -->

### 13.2 Défaut de formation {#132-training-failure}

<!-- en PDF p.66 -->

```text
PCIe Link Fail logs are repeatedly showing "PCIe Linking..." and the LTSSM state machine may differ

rk-pcie 3c0000000.pcie: PCIe Linking... LTSSM is 0x0
rk-pcie 3c0000000.pcie: PCIe Linking... LTSSM is 0x0
rk-pcie 3c0000000.pcie: PCIe Linking... LTSSM is 0x0

Alternatively, there may be a "PCIe Link up" printout, but the LTSSM state machine's bit16 and bit17 are not equal to 0x3, and the values from bit0 to bit8 are not greater than 0x11
[    3.108325] rk-pcie fe150000.pcie: Looking up vpcie3v3-supply from device tree
[    3.126926] rk-pcie fe150000.pcie: missing legacy IRQ resource
[    3.126940] rk-pcie fe150000.pcie: IRQ msi not found
[    3.126944] rk-pcie fe150000.pcie: use outband MSI support
[    3.126947] rk-pcie fe150000.pcie: Missing *config* reg space
[    3.126954] rk-pcie fe150000.pcie: host bridge /pcie@fe150000 ranges:
[    3.126965] rk-pcie fe150000.pcie:      err 0x00f0000000..0x00f00fffff -> 0x00f0000000
[    3.126972] rk-pcie fe150000.pcie:       IO 0x00f0100000..0x00f01fffff -> 0x00f0100000
[    3.126979] rk-pcie fe150000.pcie:      MEM 0x00f0200000..0x00f0ffffff -> 0x00f0200000
[    3.126984] rk-pcie fe150000.pcie:      MEM 0x0900000000..0x090fffffff -> 0x0900000000
[    3.127007] rk-pcie fe150000.pcie: Missing *config* reg space
[    3.127028] rk-pcie fe150000.pcie: invalid resource
[    3.387304] rk-pcie fe150000.pcie: PCIe Link up, LTSSM is 0x0

If the link is truly successful, logs similar to the following should be visible, with "PCIe Link up" printout and LTSSM state machine's bit16 and bit17 equal to 0x3, and values from bit0 to bit8 greater than or equal to 0x11
[    2.410536] rk-pcie 3c0000000.pcie: PCIe Link up, LTSSM is 0x130011
```

<!-- en PDF p.67 -->

Causes d'exception: échec de l'entraînement, périphérique non en état de travail ou anomalie de signal. Premièrement, vérifiez si la vitesse basse est configurée correctement : PERSTN : correspond à la propriété réinitialisable-gpios dans DTS, niveau doit basculer entre haut et bas CLKREQN : non utilisé par défaut ; niveau est normalement faible WAKEN : non utilisé par défaut ; niveau est normalement élevé Deuxièmement, vérifiez si l'alimentation électrique 3V3 du périphérique est fournie, si la capacité d'alimentation est suffisante, s'il y a un bruit anormal dans l'alimentation, et certains périphériques nécessitent une alimentation 12V. Enfin, vérifier si le signal de réinitialisation et le timing de la puissance sont en conflit avec les spécifications du dispositif. Si aucune de ces solutions ne fonctionne, il est probablement nécessaire de localiser les problèmes d'intégrité des signaux, exigeant que les tests de diagrammes oculaires et de BPC soient fournis au matériel de notre entreprise, et il est préférable que votre entreprise obtienne un rapport de test de signal de compatibilité TX d'un laboratoire. De plus, il est recommandé que les clients permettent à RK_PCIE_DBG dans pcie-dw-rockchip.c de saisir un journal pour analyse. Les lecteurs doivent noter que si plusieurs contrôleurs sont utilisés simultanément, veuillez désactiver les contrôleurs correspondant à des appareils qui ne sont pas utilisés ou qui n'ont aucun problème avant de saisir le journal, car cela facilitera l'analyse du journal. Le journal saisi contiendra des informations similaires à celles de «rk-pcie 3c0000000.pcie: fifo_status = 0x144001». Les deux derniers chiffres de fifo_status sont la machine d'état LTSSM du lien PCIe, qui peut être utilisée pour déterminer la situation approximative de l'anomalie. Les informations de la machine PCIe LTSSM de la puce peuvent être mentionnées dans l'annexe à la fin du document.

<!-- en PDF p.67 -->

### 13,3 PCIe3.0 Initialisation du contrôleur Exception du système de dispositif {#133-pcie30-controller-initialization-device-system-exception}

<!-- en PDF p.67 -->

```text
[   21.523506] rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:
[   21.523557] rcu:     1-...0: (0 ticks this GP) idle=652/1/0x4000000000000000 softirq=30/30 fqs=2097
[   21.523579] rcu:     3-...0: (5 ticks this GP) idle=4fa/1/0x4000000000000000 softirq=35/36 fqs=2097
[   21.523590] rcu:     (detected by 2, t=6302 jiffies, g=-1151, q=98)
[   21.523610] Task dump for CPU 1:
[   21.523622] rk-pcie         R  running task        0    55      2 0x0000002a
[   21.523640] Call trace:
[   21.523666]  __switch_to+0xe0/0x128
[   21.523682]  0x43752cfcfe820900
[   21.523694] Task dump for CPU 3:
[   21.523704] kworker/u8:0    R  running task        0     7      2 0x0000002a
[   21.523737] Workqueue: events_unbound enable_ptr_key_workfn
[   21.523751] Call trace:
[   21.523767]  __switch_to+0xe0/0x128
[   21.523786]  event_xdp_redirect+0x8/0x90
[   21.523816] rcu: INFO: rcu_sched detected stalls on CPUs/tasks:
[   21.523840] rcu:     1-...0: (50 ticks this GP) idle=652/1/0x4000000000000000 softirq=7/30 fqs=2099
[   21.523859] rcu:     3-...0: (55 ticks this GP) idle=4fa/1/0x4000000000000000 softirq=5/36 fqs=2099
[   21.523870] rcu:     (detected by 2, t=6302 jiffies, g=-1183, q=1)
[   21.523887] Task dump for CPU 1:
[   21.523898] rk-pcie         R  running task        0    55      2 0x0000002a
[   21.523915] Call trace:
[   21.523931]  __switch_to+0xe0/0x128
[   21.523944]  0x43752cfcfe820900
[   21.523955] Task dump for CPU 3:
[   21.523965] kworker/u8:0    R  running task        0     7      2 0x0000002a
[   21.523990] Workqueue: events_unbound enable_ptr_key_workfn
[   21.524004] Call trace:
```

<!-- en PDF p.68 -->

Cause de l'exception : Si le système est bloqué près de ce journal, il indique que le PHY de PCIe3.0 fonctionne anormalement. Vérifiez dans l'ordre : si l'entrée d'horloge de la puce cristalline externe est anormale. S'il n'y a pas d'horloge ou si l'amplitude est anormale, cela causera le défaut de verrouillage du physique. Vérifiez si les tensions de PCIE30_AVDD_0V9 et PCIE30_AVDD_1V8 répondent aux exigences. Vérifiez s'il y a des configurations IO à basse vitesse pour PCIe dans le DTS de niveau de carte. S'il y en a, veuillez les enlever et tester à nouveau; et consultez la section « Instructions IO à faible vitesse » pour comprendre l'utilisation spécifique de ces IO. Pour RK3588 pcie30phy, si un seul port est utilisé, l'autre port a également besoin d'alimentation. Vérifiez s'il satisfait aux exigences.

<!-- en PDF p.68 -->

### 13.4 PCIe2.0 Initialisation du contrôleur Exception du système de dispositif {#134-pcie20-controller-initialization-device-system-exception}

<!-- en PDF p.68 -->

```text
[   21.523870] rcu:     (detected by 2, t=6302 jiffies, g=-1183, q=1)
[   21.523887] Task dump for CPU 1:
[   21.523898] rk-pcie         R  running task        0    55      2 0x0000002a
[   21.523915] Call trace:
[   21.523931]  __switch_to+0xe0/0x128
[   21.523944]  0x43752cfcfe820900
[   21.523955] Task dump for CPU 3:
[   21.523965] kworker/u8:0    R  running task        0     7      2 0x0000002a
[   21.523990] Workqueue: events_unbound enable_ptr_key_workfn
[   21.524004] Call trace:
```

<!-- en PDF p.68 -->

Cause d'exception : Si le système est suspendu près de ce log, il indique que le PHY de PCIe2.0 fonctionne anormalement. En prenant comme exemple la PHY combphy2_psq de RK3568, veuillez vérifier dans l'ordre suivant : Vérifiez si les tensions de PCIE30_AVDD_0V9 et PCIE30_AVDD_1V8 répondent aux exigences. Vérifiez s'il existe une configuration pour PCIe IO à basse vitesse dans le DTS de niveau de carte, si oui, supprimez-la et testez à nouveau; et reportez-vous à la section « Instructions d'IO à faible vitesse » pour comprendre l'utilisation spécifique de ces IO. Modifier le pilote combphy2_psq phy-rockchip-naneng-combphy.c, ajouter le code suivant à la fin de la fonction rockchip_combphy_init pour vérifier certaines configurations internes du PHY:

<!-- en PDF p.69 -->

```text
val = readl(priv->mmio + (0x27 << 2));
dev_err(priv->dev, "TXPLL_LOCK is 0x%x PWON_PLL is 0x%x\n",
val & BIT(0), val & BIT(1));
val = readl(priv->mmio + (0x28 << 2));
dev_err(priv->dev, "PWON_IREF is 0x%x\n", val & BIT(7));
```

<!-- en PDF p.69 -->

Premièrement, vérifiez si TXPLL_LOCK est 1, sinon, il indique que le PHY n'a pas terminé le verrouillage. Deuxièmement, vérifiez si PWON_IREF est 1, sinon, il indique que l'horloge PHY est anormale. Pour l'instant, essayez de changer la fréquence de l'horloge combophique, modifiez les taux d'horloge assignés de combphy2_psq dans rk3568.dtsi et ajustez-la à 25M ou 100M pour tester. Si les étapes ci-dessus sont inefficaces, passer l'horloge interne PHY à la broche de signal différentiel de réfclk pour la mesure. Le contournement est ajouté à la fin de la fonction rockchip_combphy_pcie_init, et le code suivant est défini selon les différentes puces:

<!-- en PDF p.69 -->

```text
/* For RK356X, RK3588 */
u32 val;
val = readl(priv->mmio + (0xd << 2));
val |= BIT(5);
writel(val,priv->mmio + (0xd << 2));

/* For RK3528 */
u32 val;
val = readl(priv->mmio + 0x108);
val |= BIT(29);
writel(val, priv->mmio + 0x108);
```

<!-- en PDF p.69 -->

Après le réglage, veuillez configurer la fréquence de l'horloge combphy2_psq à 24M, 25M et 100M à tour de rôle, et utiliser un oscilloscope pour mesurer la situation de l'horloge à partir de la broche de signal différentiel de réfclk PCIe, en vérifiant si la fréquence, l'amplitude et le jitter répondent aux exigences. Attention spéciale: Puisque l'interface PCIe 2.0 est multiplexée avec l'interface SATA ou USB, si les deux sont mal activés en même temps, des journaux similaires apparaîtront également pendant le processus de démarrage ou le processus de réveil du sommeil:

<!-- en PDF p.69 -->

```text
naneng-combphy 2b060000.phy: phy type select 2 overwriting type 4
rk-pcie 2a210000.pcie: PHY is reused by other controller, check the dts
```

<!-- en PDF p.69 -->

### 13,5 Anomalies de la mémoire périphérique PCIe BAR Affectation des ressources {#135-pcie-peripheral-memory-bar-resource-allocation-anomalies}

<!-- en PDF p.69 -->

Les anomalies de l'allocation des ressources périphériques de mémoire sont principalement divisées en trois catégories : L'espace d'adresse dépasse les limites de la plate-forme. La taille de l'espace d'adresse pour chaque plateforme peut être consultée dans la section « Questions communes d'application » sous « Quelle est la taille du domaine d'adresse d'espace BAR supporté par la puce ». Le journal typique de ce type d'anomalie est montré ci-dessous, avec le mot-clé caractéristique pas d'espace pour , indiquant que le périphérique sur le bus 21 demande 3GB d'espace mémoire 64 bits de la plate-forme RK, dépassant la limite et entraînant l'incapacité d'affecter des ressources. Si c'est un appareil commercial, il ne sera pas pris en charge par la puce RK; si c'est un appareil personnalisé, veuillez contacter le fournisseur de l'appareil pour confirmer si l'encodage de capacité d'espace BAR peut être modifié.

<!-- en PDF p.70 -->

```text
3.286864] pci 0002:20:00.0: bridge configuration invalid ([bus 01-ff]), reconfiguring
3.286886] scanning [bus 00-00] behind bridge, pass 1
3.288165] pci 0002:21 :00.0: supports D1 D2
3.288170] pci 0002:21 :00.0: PME# supported from DO D1 D3hot
3.298238] pci bus 0002:21: busn res: [bus 21-2f] end is updated to 21
3.298441] pci 0002:21:00.0: BAR 1: no space for [mem size 0xe0000000 ]
3.298456] pci 0002:21:00.0: BAR 1: failed to assign [mem size 0xe0000000 ]
3.298473] pci 0002:21:00.0: BAR 2: assigned [mem 0x380900000- 0x38090ffff pref ]
3.298488] pci 0002:21:00.0: PCI bridge to [bus 21]
```

<!-- en PDF p.70 -->

Type de classe illégal. Son mot-clé caractéristique est la classe 0x000000 , et la sortie lspci montre que toutes ses ressources BAR sont dans un état non assigné. La bonne approche pour ce problème est de contacter le fournisseur du module et de configurer correctement le type de classe du module. S'il ne peut pas être modifié ou comme solution temporaire, vous pouvez se référer au patch montré pour essayer de réparer le type de classe du module, vous devez remplir le VID et PID de ce module d'exception, et la réparation de classe pour son type réel (se reporter à la section "Questions d'application communes" dans la rubrique "Comment déterminer la correspondance entre les contrôleurs et les appareils dans le système" pour la description des types de classe pour la configuration).

<!-- en PDF p.70 -->

```text
[    2.335899] pci 0000:02:04.0: [13fe:1730] type 00 class 0x000000
[    2.335986] pci 0000:02:04.0: reg 0x10: [io  0x0000-0x00ff]
[    2.336023] pci 0000:02:04.0: reg 0x14: [mem 0x00000000-0x0000007f]
[    2.336058] pci 0000:02:04.0: reg 0x18: [mem 0x00000000-0x000000ff]
[    2.342340] pci_bus 0000:02: busn_res: [bus 02-ff] end is updated to 02
[    2.342444] pci 0000:00:00.0: BAR 8: assigned [mem 0xf4200000-0xf42fffff]
[    2.342484] pci 0000:00:00.0: BAR 6: assigned [mem 0xf4300000-0xf430ffff pref]
[    2.342496] pci 0000:00:00.0: BAR 7: assigned [io  0x1000-0x1fff]
[    2.342510] pci 0000:01:00.0: BAR 8: assigned [mem 0xf4200000-0xf42fffff]
[    2.342519] pci 0000:01:00.0: BAR 7: assigned [io  0x1000-0x1fff]
[    2.342529] pci 0000:01:00.0: PCI bridge to [bus 02]
[    2.342546] pci 0000:01:00.0:   bridge window [io  0x1000-0x1fff]
[    2.342572] pci 0000:01:00.0:   bridge window [mem 0xf4200000-0xf42fffff]
[    2.342616] pci 0000:00:00.0: PCI bridge to [bus 01-ff]
[    2.342631] pci 0000:00:00.0:   bridge window [io  0x1000-0x1fff]
[    2.342645] pci 0000:00:00.0:   bridge window [mem 0xf4200000-0xf42fffff]
[    2.344896] pcieport 0000:00:00.0: Signaling PME with IRQ 87

lspci -vvv:

0000: 02:04.0 Non-VGA unclassified device: Advantech Co. Ltd Device 1730
Subsystem: Advantech Co. Ltd Device 1730
Flags: medium devsel, IRQ 255
I/O ports at[<unassigned> _disabled] [size=256]
Memory at <unassigned> (32-bit, non-prefetchabie) [disabled] [size=128]
Memory at <unassigned> (32-bit, non-prefetchable) [disabled] [size=256]
--- a/drivers/pci/quirks.c
+++ b/drivers/pci/quirks.c
@@ -207,6 +207,13 @@ static void quirk_mmio_always_on(struct pci_dev *dev)
 DECLARE_PCI_FIXUP_CLASS_EARLY(PCI_ANY_ID, PCI_ANY_ID,
                                PCI_CLASS_BRIDGE_HOST, 8, quirk_mmio_always_on);

+static void quirk_class_id_fixup(struct pci_dev *dev)
+{
+       dev->class = 0x123456; /* Fixup your own class id ! */
+}
+
+DECLARE_PCI_FIXUP_CLASS_EARLY(PCI_VENDOR_ID_FOO, PCI_DEVICE_ID_BAR, 8, quirk_class_id_fixup); /* Please Add Correct Vendor ID and Device ID ! */
```

<!-- en PDF p.71 -->

BAR périphérique vérifier les anomalies de l'enregistrement: assigné [mise à jour de la mémoire et des erreurs sont des mots-clés caractéristiques, et lspci affiche des BAR non assignées. L'écriture et la lecture de l'adresse BAR échouent parce que le périphérique est dans un état anormal. Les causes possibles incluent les problèmes de support de faible puissance, les problèmes avec l'exploitation non-Gen1 RC ou d'autres défauts de module.

<!-- en PDF p.71 -->

```text
[    2.460092] pci 0002:21:00.0: calc_l1ss_pwron: Invalid T_PwrOn scale: 3
[    2.472049] pci_bus 0002:21: busn_res: [bus 21-2f] end is updated to 21
[    2.472089] pci 0002:20:00.0: BAR 8: assigned [mem 0xf2200000-0xf23fffff]
[    2.472105] pci 0002:20:00.0: BAR 6: assigned [mem 0xf2400000-0xf240ffff pref]
[    2.472124] pci 0002:21:00.0: BAR 0: assigned [mem 0xf2200000-0xf23fffff 64bit]
[    2.472139] pci 0002:21:00.0: BAR 0: error updating (0xf2200004 != 0xffffffff)
[    2.472153] pci 0002:21:00.0: BAR 0: error updating (high 0x000000 != 0xffffffff)
```

<!-- en PDF p.71 -->

Pour ces questions, premier mesure si le calendrier de commande de l'alimentation du module, signal de réinitialisation #PERST et horloge de référence 100M satisfont aux exigences du manuel du module. Par exemple, si le module QCNFA765 utilise une méthode d'alimentation constante, il cause des anomalies de temps et conduit à des anomalies de travail du module, ce qui entraîne ce problème. Si la conception matérielle périphérique et le calendrier de l'interface répondent tous aux exigences du manuel du module, puis essayer les correctifs suivants dans l'ordre. Si elle est encore inefficace, contacter le fournisseur pour aider à analyser les raisons des anomalies du module.

<!-- en PDF p.71 -->

1. Désactive la fonction ASPM de ce module, où PID et VID doivent remplir le véritable ID du périphérique.

<!-- en PDF p.71 -->

```text
--- a/drivers/pci/quirks.c
+++ b/drivers/pci/quirks.c
@ -2356,6 +2356,7 @ static void quirk_disable_aspm_l0s_l1(struct pci_dev *dev) * disable both L0s and L1 for now to be safe.
*/
DECLARE_PCI_FIXUP_FINAL(PCI_VENDOR_ID_ASMEDIA, 0x1080, quirk_disable_aspm_l0s_l1);
+DECLARE_PCI_FIXUP_FINAL(PID, VID, quirk_disable_aspm_l0s_l1);  /* Please Add Correct Vendor ID and Device ID to disable L0s and L1 ASPM */
```

<!-- en PDF p.71 -->

2. Limiter le mode de commande correspondant à Gen1 et modifier la vitesse max-link du nœud correspondant en dtsi, comme indiqué dans l'exemple suivant:

<!-- en PDF p.72 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
@@ -4552,7 +4552,7 @@
        num-ib-windows = <8>;
        num-ob-windows = <8>;
        num-viewport = <4>;
-       max-link-speed = <2>;
+       max-link-speed = <1>;
        msi-map = <0x4000 &its0 0x4000 0x1000>;
                num-lanes = <1>;
                phys = <&combphy0_ps PHY_TYPE_PCIE>;
```

<!-- en PDF p.72 -->

3. Augmenter le temps de stabilité de l'alimentation périphérique et le temps de réinitialisation #PERST, comme indiqué dans l'exemple suivant:

<!-- en PDF p.72 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi
@@ -159,7 +159,7 @@
                regulator-max-microvolt = <3300000>;
                enable-active-high;
                gpios = <&gpio3 RK_PC3 GPIO_ACTIVE_HIGH>;
-               startup-delay-us = <5000>;
+               startup-delay-us = <500000>;
                vin-supply = <&vcc12v_dcin>;
        }; /* vcc3v3_pcie30 */

@@ -551,6 +551,7 @@
 &pcie3x4 {
        reset-gpios = <&gpio4 RK_PB6 GPIO_ACTIVE_HIGH>;
        vpcie3v3-supply = <&vcc3v3_pcie30>;
+       rockchip,perst-inactive-ms = <1000>;
        status = "okay";
 };
```

<!-- en PDF p.72 -->

4. On sait que certaines séries de modules WiFi Qualcomm ont des anomalies, y compris les paquets de modules touchés AR9xxx séries et QCA9xxx séries. Non-Qualcomm modules de série n'ont pas besoin de ce patch.

<!-- en PDF p.72 -->

```text
--- a/drivers/pci/pcie/aspm.c
+++ b/drivers/pci/pcie/aspm.c
@@ -192,12 +192,56 @@ static void pcie_clkpm_cap_init(struct pcie_link_state *link, int blacklist)
    link->clkpm_disable = blacklist ? 1 : 0;
 }

+static int pcie_downgrade_link_to_gen1(struct pci_dev *parent)
+{
+   u16 reg16;
+   u32 reg32;
+   int ret;
+
+   /* Check if link is capable of higher speed than 2.5 GT/s */
+   pcie_capability_read_dword(parent, PCI_EXP_LNKCAP, &reg32);
+   if ((reg32 & PCI_EXP_LNKCAP_SLS) <= PCI_EXP_LNKCAP_SLS_2_5GB)
+       return 0;
+
+   /* Check if link speed can be downgraded to 2.5 GT/s */
+   pcie_capability_read_dword(parent, PCI_EXP_LNKCAP2, &reg32);
+   if (!(reg32 & PCI_EXP_LNKCAP2_SLS_2_5GB)) {
+       pci_err(parent, "ASPM: Bridge does not support changing Link Speed to 2.5 GT/s\n");
+       return -EOPNOTSUPP;
+   }
+
+   /* Force link speed to 2.5 GT/s */
+   ret = pcie_capability_clear_and_set_word(parent, PCI_EXP_LNKCTL2,
+                        PCI_EXP_LNKCTL2_TLS,
+                        PCI_EXP_LNKCTL2_TLS_2_5GT);
+   if (!ret) {
+       /* Verify that new value was really set */
+       pcie_capability_read_word(parent, PCI_EXP_LNKCTL2, &reg16);
+       if ((reg16 & PCI_EXP_LNKCTL2_TLS) != PCI_EXP_LNKCTL2_TLS_2_5GT)
+           ret = -EINVAL;
+   }
+
+   if (ret) {
+       pci_err(parent, "ASPM: Changing Target Link Speed to 2.5 GT/s failed: %d\n", ret);
+       return ret;
+   }
+
+   pci_info(parent, "ASPM: Target Link Speed changed to 2.5 GT/s due to quirk\n");
+   return 0;
+}
+
 static bool pcie_retrain_link(struct pcie_link_state *link)
 {
    struct pci_dev *parent = link->pdev;
    unsigned long end_jiffies;
    u16 reg16;

+   if ((link->downstream->dev_flags & PCI_DEV_FLAGS_NO_RETRAIN_LINK_WHEN_NOT_GEN1) &&
+       pcie_downgrade_link_to_gen1(parent)) {
+       pci_err(parent, "ASPM: Retrain Link at higher speed is disallowed by quirk\n");
+       return false;
+   }
+
    pcie_capability_read_word(parent, PCI_EXP_LNKCTL, &reg16);
    reg16 |= PCI_EXP_LNKCTL_RL;
    pcie_capability_write_word(parent, PCI_EXP_LNKCTL, reg16);
diff --git a/drivers/pci/quirks.c b/drivers/pci/quirks.c
index 653660e3ba9e..4999ad9d08b8 100644
--- a/drivers/pci/quirks.c
+++ b/drivers/pci/quirks.c
@@ -3553,23 +3553,46 @@ static void mellanox_check_broken_intx_masking(struct pci_dev *pdev)
 DECLARE_PCI_FIXUP_FINAL(PCI_VENDOR_ID_MELLANOX, PCI_ANY_ID,
            mellanox_check_broken_intx_masking);

-static void quirk_no_bus_reset(struct pci_dev *dev)
+static void quirk_no_bus_reset_and_no_retrain_link(struct pci_dev *dev)
 {
-   dev->dev_flags |= PCI_DEV_FLAGS_NO_BUS_RESET;
+   dev->dev_flags |= PCI_DEV_FLAGS_NO_BUS_RESET |
+             PCI_DEV_FLAGS_NO_RETRAIN_LINK_WHEN_NOT_GEN1;
 }

 /*
- * Some Atheros AR9xxx and QCA988x chips do not behave after a bus reset.
+ * Atheros AR9xxx and QCA9xxx chips do not behave after a bus reset and also
+ * after retrain link when PCIe bridge is not in GEN1 mode at 2.5 GT/s speed.
  * The device will throw a Link Down error on AER-capable systems and
  * regardless of AER, config space of the device is never accessible again
  * and typically causes the system to hang or reset when access is attempted.
+ * Or if config space is accessible again then it contains only dummy values
+ * like fixed PCI device ID 0xABCD or values not initialized at all.
+ * Retrain link can be called only when using GEN1 PCIe bridge or when
+ * PCIe bridge has forced link speed to 2.5 GT/s via PCI_EXP_LNKCTL2 register.
+ * To reset these cards it is required to do PCIe Warm Reset via PERST# pin.
  * https://lore.kernel.org/r/20140923210318.498dacbd@dualc.maya.org/
+ * https://lore.kernel.org/r/87h7l8axqp.fsf@toke.dk/
+ * https://www.mail-archive.com/ath9k-devel@lists.ath9k.org/msg07529.html
  */
-DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0030, quirk_no_bus_reset);
-DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0032, quirk_no_bus_reset);
-DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x003c, quirk_no_bus_reset);
-DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0033, quirk_no_bus_reset);
-DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0034, quirk_no_bus_reset);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x002e,
+            quirk_no_bus_reset_and_no_retrain_link);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0030,
+            quirk_no_bus_reset_and_no_retrain_link);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0032,
+            quirk_no_bus_reset_and_no_retrain_link);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0033,
+            quirk_no_bus_reset_and_no_retrain_link);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0034,
+            quirk_no_bus_reset_and_no_retrain_link);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x003c,
+            quirk_no_bus_reset_and_no_retrain_link);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ATHEROS, 0x0042,
+            quirk_no_bus_reset_and_no_retrain_link);
+
+static void quirk_no_bus_reset(struct pci_dev *dev)
+{
+   dev->dev_flags |= PCI_DEV_FLAGS_NO_BUS_RESET;
+}

 /*
  * Root port on some Cavium CN8xxx chips do not successfully complete a bus
diff --git a/include/linux/pci.h b/include/linux/pci.h
index 86c799c97b77..fdbf7254e4ab 100644
--- a/include/linux/pci.h
+++ b/include/linux/pci.h
@@ -227,6 +227,8 @@ enum pci_dev_flags {
    PCI_DEV_FLAGS_NO_FLR_RESET = (__force pci_dev_flags_t) (1 << 10),
    /* Don't use Relaxed Ordering for TLPs directed at this device */
    PCI_DEV_FLAGS_NO_RELAXED_ORDERING = (__force pci_dev_flags_t) (1 << 11),
    /* Device does honor MSI masking despite saying otherwise */
    PCI_DEV_FLAGS_HAS_MSI_MASKING = (__force pci_dev_flags_t) (1 << 12),
+   /* Don't Retrain Link for device when bridge is not in GEN1 mode */
+   PCI_DEV_FLAGS_NO_RETRAIN_LINK_WHEN_NOT_GEN1 = (__force pci_dev_flags_t) (1 << 13),
 };
```

<!-- en PDF p.75 -->

Le port invalide du commutateur occupe quelques ressources. En prenant RK3588 comme exemple, chaque port racine de celui-ci ne peut attribuer que 16MB d'espace BAR 32 bits. Certains commutateurs, comme ASM2812, s'appliqueront pour 2MB d'espace BAR 32 bits comme indiqué dans le journal ci-dessous, peu importe s'il y a des dispositifs en aval du port. Selon les résultats lspci, il n'y a pas de dispositifs sous les ports 2/3/a/b du commutateur sous le bus 12, mais ils occupent un total supplémentaire de 8MB d'espace BAR 32 bits, ce qui entraîne des ressources BAR 32 bits insuffisantes pour les dispositifs normaux.

<!-- en PDF p.75 -->

```text
[   22.005666] pci 0001:12:00.0: BAR 8: no space for [mem size 0x00600000]
[   22.040400] pci 0001:12:00.0: BAR 8: failed to assign [mem size 0x00600000]
[   22.040402] pci 0001:12:08.0: BAR 8: no space for [mem size 0x00600000]
[   22.040406] pci 0001:12:08.0: BAR 8: failed to assign [mem size 0x00600000]
[   22.067370] pci 0001:12:00.0: BAR 9: assigned [mem 0x940000000-0x9401fffff 64bit pref]
[   22.067373] pci 0001:12:02.0: BAR 8: no space for [mem size 0x00200000]
[   22.080018] pci 0001:12:02.0: BAR 8: failed to assign [mem size 0x00200000]
[   22.080022] pci 0001:12:02.0: BAR 9: assigned [mem 0x940200000-0x9403fffff 64bit pref]
[   22.093658] pci 0001:12:03.0: BAR 8: no space for [mem size 0x00200000]
[   22.093661] pci 0001:12:03.0: BAR 8: failed to assign [mem size 0x00200000]
[   22.093663] pci 0001:12:03.0: BAR 9: assigned [mem 0x940400000-0x9405fffff 64bit pref]
[   22.106310] pci 0001:12:08.0: BAR 9: assigned [mem 0x940600000-0x9407fffff 64bit pref]
[   22.106313] pci 0001:12:0a.0: BAR 8: no space for [mem size 0x00200000]
[   22.120756] pci 0001:12:0a.0: BAR 8: failed to assign [mem size 0x00200000]
[   22.130702] pci 0001:12:0a.0: BAR 9: assigned [mem 0x940800000-0x9409fffff 64bit pref]
[   22.130705] pci 0001:12:0b.0: BAR 8: no space for [mem size 0x00200000]
[   22.144573] pci 0001:12:0b.0: BAR 8: failed to assign [mem size 0x00200000]

lspci -vvt
-+-[0003:30]---00.0-[31]----00.0  Realtek Semiconductor Co., Ltd. Device [10ec:8125]
 +-[0001:10]---00.0-[11-18]----00.0-[12-18]--+-00.0-[13]----00.0  Aquantia Corp. Device
 |                                           +-02.0-[14]--
 |                                           +-03.0-[15]--
 |                                           +-08.0-[16]----00.0  Aquantia Corp. Device
 |                                           +-0a.0-[17]--
 |                                           \-0b.0-[18]--
 \-[0000:00]---00.0-[01-ff]----00.0  ASMedia Technology Inc. Device [1b21:1164]

lspci -nn
0000:00:00.0 PCI bridge [0604]: Fuzhou Rockchip Electronics Co., Ltd Device [1d87:3588] (rev 01)
0000:01:00.0 SATA controller [0106]: ASMedia Technology Inc. Device [1b21:1164] (rev 02)
0001:10:00.0 PCI bridge [0604]: Fuzhou Rockchip Electronics Co., Ltd Device [1d87:3588] (rev 01)
0001:11:00.0 PCI bridge [0604]: ASMedia Technology Inc. Device [1b21:2812] (rev 01)
0001:12:00.0 PCI bridge [0604]: ASMedia Technology Inc. Device [1b21:2812] (rev 01)
0001:12:02.0 PCI bridge [0604]: ASMedia Technology Inc. Device [1b21:2812] (rev 01)
0001:12:03.0 PCI bridge [0604]: ASMedia Technology Inc. Device [1b21:2812] (rev 01)
0001:12:08.0 PCI bridge [0604]: ASMedia Technology Inc. Device [1b21:2812] (rev 01)
0001:12:0a.0 PCI bridge [0604]: ASMedia Technology Inc. Device [1b21:2812] (rev 01)
0001:12:0b.0 PCI bridge [0604]: ASMedia Technology Inc. Device [1b21:2812] (rev 01)
0001:13:00.0 Ethernet controller [0200]: Aquantia Corp. Device [1d6a:14c0] (rev 03)
0001:16:00.0 Ethernet controller [0200]: Aquantia Corp. Device [1d6a:14c0] (rev 03)
0003:30:00.0 PCI bridge [0604]: Fuzhou Rockchip Electronics Co., Ltd Device [1d87:3588] (rev 01)
0003:31:00.0 Ethernet controller [0200]: Realtek Semiconductor Co., Ltd. Device [10ec:8125] (rev 05)
```

<!-- en PDF p.76 -->

Pour régler ces problèmes, il est recommandé de négocier avec le fabricant du commutateur pour voir si la configuration du firmware du commutateur peut être modifiée afin de fermer l'espace BAR des ports sans dispositifs en aval. Si le firmware du commutateur ne peut pas être fermé et que la topologie du produit est relativement fixe (c.-à-d. qu'il n'y a pas d'insertion aléatoire de dispositifs dans chaque emplacement du commutateur), vous pouvez essayer les correctifs suivants pour le filtrage :

<!-- en PDF p.76 -->

```text
diff --git a/drivers/pci/probe.c b/drivers/pci/probe.c
index ece90a2..53bef6b 100644
--- a/drivers/pci/probe.c
+++ b/drivers/pci/probe.c
@@ -2794,6 +2794,37 @@ void __weak pcibios_fixup_bus(struct pci_bus *bus)
        /* nothing to do, expected to be removed in the future */
 }

+struct scan_blacklist_devfn {
+       u8 bus; /* bus number */
+       u8 dev; /* device number */
+       u8 func; /* function number */
+};
+
+#define ANY 0xff
+
+/* Please fill in the actual devices to be filtered in the sbl table, taking the above log as an example, filtering ports 2/3/a/b of bus12 */
+static struct scan_blacklist_devfn sbl[] = {
+       {12, 0x2, ANY},
+       {12, 0x3, ANY},
+       {12, 0xa, ANY},
+       {12, 0xb, ANY},
+};
+
+static bool pci_scan_check_blacklist(u8 bus, unsigned int devfn)
+{
+       int i;
+
+       for (i = 0; i < ARRAY_SIZE(sbl); i++) {
+               if (bus == sbl[i].bus && PCI_SLOT(devfn) == sbl[i].dev) {
+                       if (sbl[i].func == ANY)
+                               return true;
+                       else
+                               return sbl[i].func == PCI_FUNC(devfn);
+               }
+       }
+
+       return false;
+}
+
 /**
  * pci_scan_child_bus_extend() - Scan devices below a bus
  * @bus: Bus to scan for devices
@@ -2819,6 +2850,9 @@ static unsigned int pci_scan_child_bus_extend(struct pci_bus *bus,

        /* Go find them, Rover! */
        for (devfn = 0; devfn < 256; devfn += 8) {
+               if (pci_scan_check_blacklist(bus->number, devfn))
+                       continue;
+
                nr_devs = pci_scan_slot(bus, devfn);
```

<!-- en PDF p.77 -->

### 13,6 I.O. périphérique BAR Anomalie de l'allocation des ressources {#136-pcie-peripheral-io-bar-resource-allocation-anomaly}

<!-- en PDF p.77 -->

Lors du dénombrement, les anomalies d'écriture d'espace d'adresses suivantes se produisent, et des journaux d'erreurs similaires sont signalés, avec des mots clés caractéristiques tels que la mise à jour [io et erreur , ou bogue firmware . Il est recommandé de vérifier le manuel de l'appareil pour les restrictions sur l'espace d'adresse de la BAR IO:

<!-- en PDF p.77 -->

```text
dmesg | grep "0002:22"
[    2.324600] pci_bus 0002:22: extended config space not accessible
[    2.324764] pci 0002:22:00.0: [13f6:0111] type 00 class 0x040100
[    2.324873] pci 0002:22:00.0: [Firmware Bug]: reg 0x10: invalid BAR (can't size)
[    2.325445] pci 0002:22:00.0: supports D1 D2
[    2.331041] pci_bus 0002:22: busn_res: [bus 22-2f] end is updated to 22
```

<!-- en PDF p.77 -->

ou:

<!-- en PDF p.77 -->

```text
console:/ $ dmesg | grep "0002:22"
[    2.434085] [  T117] pci_bus 0002:22: extended config space not accessible
[    2.434629] [  T117] pci 0002:22:00.0: [13f6:0111] type 00 class 0x040100
[    2.434842] [  T117] pci 0002:22:00.0: reg 0x10: initial BAR value 0x0000d000 invalid
[    2.434869] [  T117] pci 0002:22:00.0: reg 0x10: [io  size 0x0100]
[    2.435536] [  T117] pci 0002:22:00.0: supports D1 D2
[    2.458229] [  T117] pci_bus 0002:22: busn_res: [bus 22-2f] end is updated to 22
[    2.458542] [  T117] pci 0002:22:00.0: BAR 0: assigned [io  0x1000-0x10ff]
[    2.458581] [  T117] pci 0002:22:00.0: BAR 0: error updating (0x80801001 != 0x001001)
[    2.463002] [  T117] snd_cmipci 0002:22:00.0: enabling device (0080 -> 0081)
```

<!-- en PDF p.78 -->

Commentaires : Les journaux ci-dessus sont des impressions anormales lors de l'utilisation de la carte son PCI CMI8738. Le design natif de PCI est destiné à l'architecture X86, de sorte que la longueur de l'adresse de l'IO BAR est généralement petite. L'adresse de la carte son CMI8738 IO BAR0 est limitée à 0xFF00, de sorte que le patch suivant peut être référencé:

<!-- en PDF p.78 -->

```text
diff --git a/arch/arm64/boot/dts/rockchip/rk3568.dtsi b/arch/arm64/boot/dts/rockchip/rk3568.dtsi
index 9dc057637177..a060dcbf7df5 100644
--- a/arch/arm64/boot/dts/rockchip/rk3568.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3568.dtsi
@@ -2311,7 +2311,7 @@
                phy-names = "pcie-phy";
                power-domains = <&power RK3568_PD_PIPE>;
                ranges = <0x00000800 0x0 0x80000000 0x3 0x80000000 0x0 0x800000
-                         0x81000000 0x0 0x80800000 0x3 0x80800000 0x0 0x100000
+                         0x81000000 0x0 0x00000000 0x3 0x80800000 0x0 0x100000
                          0x83000000 0x0 0x80900000 0x3 0x80900000 0x0 0x3f700000>;
                reg = <0x3 0xc0800000 0x0 0x400000>,
                      <0x0 0xfe280000 0x0 0x10000>;
```

<!-- en PDF p.78 -->

### 13,7 Insuffisance de l'ISM/MSI-X {#137-msimsi-x-unavailability}

<!-- en PDF p.78 -->

Pendant le processus de développement du portage périphérique du pilote (principalement en référence au WiFi), on pense que le pilote de fonction côté hôte ne peut pas utiliser les interruptions MSI ou MSI-X, ce qui entraîne un processus anormal. Suivez le processus de dépannage ci-dessous : Confirmez les configurations mentionnées dans le menuconfig précédent, en particulier celles relatives au MSI, pour s'assurer qu'elles sont correctement sélectionnées. Confirmez si le nœud de rk3568.dtsi est désactivé. Exécutez lspci -vvv pour vérifier si le périphérique correspondant supporte et a activé MSI ou MSI-X. Prenez ce périphérique comme exemple, ses capacités rapportées montrent qu'il supporte 32 MSI 64 bits, actuellement utilisant seulement 1, mais Activer- indique qu'il n'est pas activé. Si correctement activé, vous devriez voir Activer+, et l'adresse devrait afficher une adresse similaire à 0x00000000fd4400XX. Cette situation est généralement causée par le pilote de périphérique qui n'est pas chargé ou qui ne demande pas MSI ou MSI-X lors du chargement. Veuillez consulter d'autres pilotes, utiliser des fonctions telles que pci_alloc_irq_vectors pour les demander, et les détails peuvent être combinés avec les pratiques des pilotes périphériques matures PCIe et se référer au document Documentation/PCI/MSI- HOWTO.txt du noyau pour l'écriture et le dépannage des exceptions.

<!-- en PDF p.78 -->

```text
Capabilities: [58] MSI: Enable- Count=1/32 Maskable- 64bit+
                Address: 0000000000000000  Data: 0000
```

<!-- en PDF p.78 -->

Si MSI ou MSI-X est correctement appliqué, vous pouvez utiliser la commande suivante pour exporter les nombres d'interruptions et vérifier s'ils sont normaux : chat /proc/interruptions . Trouvez les interruptions ITS-MSI correspondantes du pilote (en fonction du nom du pilote de la dernière colonne, par exemple, xhci_hcd le pilote demande ces interruptions ici). En théorie, chaque transmission de communication augmentera ITS. Si le périphérique n'a pas de communication ou de communication est anormale, vous verrez le nombre d'interruptions comme 0, ou il y a une valeur mais le nombre d'interruptions n'augmente pas après avoir initié la communication.

<!-- en PDF p.79 -->

```text
229: 0 0 0 0 0 0 ITS-MSI 524288 Edge xhci_hcd
```

<!-- en PDF p.79 -->

Si c'est un événement probabiliste qui provoque le pilote de fonction à ne pas recevoir d'interruptions MSI ou MSI-X, vous pouvez essayer ce qui suit. D'abord, exécutez /proc/interruptions pour afficher le numéro d'interruption correspondant. En prenant 229 comme exemple, migrez l'interruption vers un autre CPU pour tester. Par exemple, basculez vers CPU2 en utilisant la commande echo 2 > /proc/irq/229/smp_affinity_list . Utilisez un analyseur de protocole pour capturer les signaux du protocole et vérifier si le périphérique ne parvient pas à envoyer des interruptions MSI ou MSI-X à l'hôte, ce qui entraîne des exceptions. Il convient de noter que les analyseurs de protocole ne supportent généralement pas l'acquisition de signaux pour les dispositifs soudés. Vous devez acheter une carte de carte de doigt en or du fournisseur de l'appareil et effectuer des tests et l'acquisition de signal sur l'EVB de notre entreprise. Notez également que l'EVB de notre entreprise ne prend en charge que les cartes standard d'interface en or. Si l'appareil en cours d'essai est un dispositif d'interface M.2 (les types courants comprennent la clé A, la clé B, la clé M, la clé B+M, la clé E), veuillez consulter la section « Interface matérielle M.2 » de l'annexe pour l'apparence et la taille des différentes clés, et acheter le modèle correspondant de la carte d'adaptateur.

<!-- en PDF p.79 -->

### 13.8 Signalement d'erreurs pendant le dénombrement et la communication périphériques {#138-error-reporting-during-peripheral-enumeration-and-communication}

<!-- en PDF p.79 -->

Ci-dessous se trouve le journal d'un appareil NVMe sur RK3566-EVB2 qui a rencontré une erreur de périphérique subite lors d'une énumération normale. Indépendamment du périphérique, s'il peut être normalement énuméré et activé, vous pouvez voir des journaux semblables à nvme 0000:01:00.0: activing device (0000 -> 0002) . Après cela, si l'appareil signale une erreur pendant la communication, considérez les trois aspects suivants : Utilisez un oscilloscope pour mesurer l'alimentation du périphérique déclenché pour éliminer toute chute de tension. Utilisez un oscilloscope pour mesurer le signal #PERST du périphérique déclenché pour exclure tout réinitialisateur d'appareil en raison d'une mauvaise exploitation. Utilisez un oscilloscope pour mesurer les alimentations 0v9 et 1v8 du PCIe PHY déclenché pour éliminer toute anomalie de l'alimentation PHY. Rappel spécial : RK EVB a beaucoup de multiplexage de signal, utilisez des sauteurs pour multipler le signal de contrôle PCIe #PERST avec d'autres IO périphériques, veuillez confirmer avec le matériel. Par exemple, il est connu que certains sauteurs RK3566- EVB2 sont anormaux et doivent être corrigés.

<!-- en PDF p.79 -->

```text
[    2.426038] pci 0000:00:00.0:   bridge window [mem 0x300900000-0x3009fffff]
[    2.426183] pcieport 0000:00:00.0: of_irq_parse_pci: failed with rc=-22
[    2.427493] pcieport 0000:00:00.0: Signaling PME with IRQ 106
[    2.427712] pcieport 0000:00:00.0: AER enabled with IRQ 115
[    2.427899] pcieport 0000:00:00.0: of_irq_parse_pci: failed with rc=-22
[    2.428202] nvme nvme0: pci function 0000:01:00.0
[    2.428259] nvme 0000:01:00.0: enabling device (0000 -> 0002)
[    2.535404] nvme nvme0: missing or invalid SUBNQN field.
[    2.535522] nvme nvme0: Shutdown timeout set to 8 seconds
...
[   48.129408] print_req_error: I/O error, dev nvme0n1, sector 0
[   48.137197] nvme 0000:01:00.0: enabling device (0000 -> 0002)
[   48.137299] nvme nvme0: Removing after probe failure status: -19
[   48.147182] Buffer I/O error on dev nvme0n1, logical block 0, async page read
[   48.162900] nvme nvme0: failed to set APST feature (-19)
```

<!-- en PDF p.80 -->

### 13.9 Exception relative au firmware pendant le processus de dénombrement périphérique {#139-firmware-exception-during-peripheral-enumeration-process}

<!-- en PDF p.80 -->

Si un appareil signale l'un des deux types d'erreurs suivants lors du recensement lors de l'attribution de l'espace BAR, il est généralement dû à l'incompatibilité entre l'espace BAR de l'appareil et le protocole, nécessitant une manipulation spéciale. Il est nécessaire de modifier le fichier drivers/pci/quirks.c pour ajouter le traitement correspondant de quirk. Des informations spécifiques doivent être consultées avec le fabricant de l'appareil. Actuellement, on sait que la solution fournie par la puce JMB585 est de lire l'espace BAR à plusieurs reprises pour résoudre leur exception Firmware. Ceci peut être fait en utilisant echo 1 > /sys/bus/pci/rescan pour rescaner le bus, qui peut résoudre le problème.

<!-- en PDF p.80 -->

```text
Type 1:
[    2.379768] rk-pcie 3c0000000.pcie: PCIe Link up, LTSSM is 0x30011
[    2.380155] rk-pcie 3c0000000.pcie: PCI host bridge to bus 0000:00
[    2.380187] pci_bus 0000:00: root bus resource [bus 00-0f]
[    2.380204] pci_bus 0000:00: root bus resource [??? 0x300000000-0x3007fffff flags 0x0] (bus address [0x00000000-0x007fffff])
[    2.380217] pci_bus 0000:00: root bus resource [io  0x0000-0xfffff] (bus address
[0x800000-0x8fffff])
[    2.380230] pci_bus 0000:00: root bus resource [mem 0x300900000-0x33fffffff] (bus address
[0x00900000-0x3fffffff])
[    2.394983] pci 0000:01:00.0: [Firmware Bug] reg 0x10: invalid BAR (can't size)

Type 2:
[    2.548219] pci 0000:01:00.0: [10ec:b723] type 00 class 0x028000
[    2.548389] pci 0000:01:00.0: reg 0x10: initial BAR value 0x00000000 invalid
[    2.548426] pci 0000:01:00.0: reg 0x10: [io  size 0x0100]
[    2.548549] pci 0000:01:00.0: reg 0x18: [mem 0x00000000-0x00003fff 64bit]
[    2.549132] pci 0000:01:00.0: supports D1 D2
[    2.549138] pci 0000:01:00.0: PME# supported from D0 D1 D2 D3hot D3cold
```

<!-- en PDF p.80 -->

### 13.10 Accès au périphérique PCIe BAR Espace d'adresse après le remappage Causes Exceptions {#1310-accessing-pcie-device-bar-address-space-after-remapping-causes-exceptions}

<!-- en PDF p.80 -->

1. Si le noyau utilise ioremap pour cartographier l'adresse BAR attribuée à un périphérique PCIe et utilise ensuite memset ou memcpy pour les opérations de lecture et d'écriture, il générera une erreur de défaut d'alignement. Sinon, si mmap est utilisé pour cartographier l'adresse BAR attribuée à un périphérique PCIe dans l'espace utilisateur et que memset ou memcpy est utilisé pour les opérations de lecture et d'écriture, il générera une erreur sigbug. La raison est que memcpy a des problèmes d'optimisation d'alignement ou memset utilise des instructions comme DC ZVA sur ARM64, qui ne prennent pas en charge le type de mémoire du périphérique (nGnRE).

<!-- en PDF p.81 -->

```text
[    69.195811] Unhandled fault: alignment fault (0x96000061) at 0xffffff8009800000
[    69.195829] Internal error: : 96000061 [#1] PREEMPT SMP
[    69.363352] Modules linked in:
[    69.363655] CPU: 0 PID: 1 Comm: swapper/0 Not tainted 4.19.172 #691
[    69.364205] Hardware name: Rockchip rk3568 evb board (DT)
[    69.364688] task: ffffffc00a300000 task.stack: ffffffc00a2dc000
[    69.365227] PC is at __memset+0x16c/0x190
[    69.365593] LR is at snda_alloc_res+0xac/0xfc
[    69.366054] pc : [<ffffff800839a2ac>] lr : [<ffffff80085055b8>] pstate: 404000c5
[    69.366713] sp : ffffffc00a2df810
```

<!-- en PDF p.81 -->

Solution : Utilisez plutôt les API memset_io ou memset_fromio/memset_toio. Si des opérations d'espace utilisateur sont nécessaires, utilisez l'attribution de boucle pour copier ou effacer la mémoire. En outre, en raison des exigences d'accès aligné, si votre programme déclenche les exceptions ci-dessus, il est fortement recommandé d'activer la configuration CONFIG_ROCKCHIP_ARM64_ALIGN_FAULT_FIX dans la configuration du noyau.

<!-- en PDF p.81 -->

2. Deuxièmement, pour RK3588, si l'opération d'assignation d'espace BAR déclenche les exceptions suivantes, c'est parce que le compilateur optimise l'accès consécutif à quatre adresses en un accès de 16 octets que la plate-forme ne supporte pas.

<!-- en PDF p.81 -->

```text
[14037.477507][    C3] SError Interrupt on CPU3, code 0xbe000011 -- SError
[14037.477512][    C3] CPU: 3 PID: 2037 Comm: memtest Not tainted 5.10.110 #1690
[14037.477514][    C3] Hardware name: Rockchip RK3588 EVB1 LP4 V10 Board (DT)
[14037.477516][    C3] pstate: 00001000 (nzcv daif -PAN -UAO -TCO BTYPE=--)
[14037.477518][    C3] pc : 0000000000405d58
[14037.477519][    C3] lr : 0000000000405fb4
[14037.477521][    C3] sp : 0000007fc48effd0
[14037.477522][    C3] x29: 0000007fc48effd0 x28: 0000000000000000
[14037.477529][    C3] x27: 0000000000452000 x26: 000000000048b000
[14037.477533][    C3] x25: 000000000048b000 x24: 0000000000000018
[14037.477537][    C3] x23: 0000000000489030 x22: 0000000000400280
[14037.477541][    C3] x21: 0000000000000000 x20: 0000000000400eb8
[14037.477545][    C3] x19: 0000000000400df0 x18: 0000000000000000
[14037.477549][    C3] x17: 0000000000417e00 x16: 0000000000489030
[14037.477554][    C3] x15: 000000000572c738 x14: 0000000000000000
[14037.477558][    C3] x13: 0000000000000150 x12: 000000000048b000
[14037.477562][    C3] x11: 0000000000000000 x10: 0000200000000000
[14037.477566][    C3] x9 : 00003fffffffffff x8 : 00000000000000de
[14037.477570][    C3] x7 : 0000000000000000 x6 : 000000000048af30
[14037.477574][    C3] x5 : 00000000f0000000 x4 : 0000000000000000
[14037.477578][    C3] x3 : 0000000000000001 x2 : 0000000000000001
[14037.477582][    C3] x1 : 0000000000489058 x0 : 0000000000000000
[14037.477587][    C3] Kernel panic - not syncing: Asynchronous SError Interrupt
[14037.477589][    C3] CPU: 3 PID: 2037 Comm: memtest Not tainted 5.10.110 #1690
[14037.477590][    C3] Hardware name: Rockchip RK3588 EVB1 LP4 V10 Board (DT)
[14037.477592][    C3] Call trace:
[14037.477593][    C3]  dump_backtrace+0x0/0x1a8
[14037.477594][    C3]  show_stack+0x18/0x28
[14037.477596][    C3]  dump_stack_lvl+0xcc/0xf4
[14037.477598][    C3]  dump_stack+0x18/0x58
[14037.477600][    C3]  panic+0x170/0x36c
[14037.477602][    C3]  nmi_panic+0x8c/0x90
[14037.477603][    C3]  arm64_serror_panic+0x78/0x84
[14037.477605][    C3]  arm64_is_fatal_ras_serror+0x34/0xc8
[14037.477607][    C3]  do_serror+0x6c/0x98
[14037.477608][    C3]  el0_error_naked+0x14/0x1c
[14037.477622][    C2] CPU2: stopping
[14037.477684][    C0] CPU0: stopping
[14037.477711][    C1] CPU1: stopping
[14037.477718][    C1] CPU: 1 PID: 0 Comm: swapper/1 Not tainted 5.10.110 #1690
[14037.477720][    C1] Hardware name: Rockchip RK3588 EVB1 LP4 V10 Board (DT)
[14037.477722][    C1] Call trace:
[14037.477729][    C1]  dump_backtrace+0x0/0x1a8
[14037.477734][    C1]  show_stack+0x18/0x28
[14037.477739][    C7] CPU7: stopping
[14037.477744][    C1]  dump_stack_lvl+0xcc/0xf4
[14037.477749][    C6] CPU6: stopping
[14037.477753][    C1]  dump_stack+0x18/0x58
[14037.477760][    C1]  local_cpu_stop+0x60/0x70
[14037.477764][    C1]  ipi_handler+0x1a4/0x310
[14037.477769][    C4] CPU4: stopping
[14037.477778][    C1]  handle_percpu_devid_fasteoi_ipi+0x7c/0x1c8
```

<!-- en PDF p.82 -->

Si l'addr est l'adresse de la barre de périphérique PCIe remapper dans votre programme, et que votre programme effectue une opération d'assignation d'adresses quatre fois consécutive sur cette adresse, veuillez ajouter une barrière de mémoire() à l'un des points de code 1, 2 ou 3.

<!-- en PDF p.82 -->

```text
/* If used in user space, the following implementation of barrier is required */
# define barrier() __asm__ __volatile__("": : :"memory")

*((u32 *)((void *)addr + 0x0)) = 0x11111111;
/* Code Point 1 */
*((u32 *)((void *)addr + 0x4)) = 0x44444444;
/* Code Point 2 */
*((u32 *)((void *)addr + 0x8)) = 0x88888888;
/* Code Point 3 */
*((u32 *)((void *)addr + 0xc)) = 0xcccccccc;
```

<!-- en PDF p.82 -->

3. Pour accéder à toutes les adresses PCIe de BAR, il est généralement nécessaire de respecter strictement deux conditions : Interdire les adresses non-même alignées L'adresse accessible doit être un multiple de la longueur d'accès, par exemple, si la longueur est un accès DWord, l'adresse ne peut pas être alignée sur le mot et doit être au moins DWord ou QWord aligné Aussi, attention aux optimisations du compilateur, Ainsi, si les programmes d'espace utilisateur nécessitent l'utilisation de -O0 niveau d'optimisation de compilation pour éviter l'optimisation des commandes de lecture et d'écriture. Si c'est une bibliothèque liée, il est également nécessaire d'éteindre LTO (Link-Time Optimization), qui est généralement de chercher le drapeau -flto dans le Makefile.

<!-- en PDF p.83 -->

### 13.11 PCIe à USB Driver Device (xhci) Exception de chargement {#1311-pcie-to-usb-device-driver-xhci-loading-exception}

<!-- en PDF p.83 -->

Certains PCIe à puces USB disponibles sur le marché, comme VL805, font l'expérience d'exceptions de chargement de pilotes après l'établissement de la liaison. Le point d'exception principal est le défaut de terminer l'attente de la réinitialisation de la puce xHCI, ce qui est probablement dû à la nécessité de mettre à niveau le firmware sur la puce de conversion. Les essais peuvent être effectués sur une plate-forme PC, et si une mise à niveau du firmware est confirmée nécessaire, contactez le fournisseur.

<!-- en PDF p.83 -->

```text
[ 6.289987] pci 0000:01:00.0: xHCI HW not ready after 5 sec (HC bug?) status = 0x811
[ 6.531098] xhci_hcd 0000:01:00.0: xHCI Host Controller
[ 6.531803] xhci_hcd 0000:01:00.0: new USB bus registered, assigned bus number 3
[ 16.532539] xhci_hcd 0000:01:00.0: can't setup: -110
[ 16.533033] xhci_hcd 0000:01:00.0: USB bus 3 deregistered
[ 16.533712] xhci_hcd 0000:01:00.0: init 0000:01:00.0 fail, -110
[ 16.534281] xhci_hcd: probe of 0000:01:00.0 failed with error -110
```

<!-- en PDF p.83 -->

Si le problème persiste, vous pouvez essayer le patch suivant pour drivers/usb/host/pci-quirks.c

<!-- en PDF p.83 -->

```text
diff --git a/drivers/usb/host/pci-quirks.c b/drivers/usb/host/pci-quirks.c
index 3ea435c..cca536d 100644
--- a/drivers/usb/host/pci-quirks.c
+++ b/drivers/usb/host/pci-quirks.c
@@ -1085,8 +1085,11 @@ static void quirk_usb_early_handoff(struct pci_dev *pdev)
    /* Skip Netlogic mips SoC's internal PCI USB controller.
     * This device does not need/support EHCI/OHCI handoff
     */
-   if (pdev->vendor == 0x184e) /* vendor Netlogic */
+   if ((pdev->vendor == 0x184e) ||
+       (pdev->vendor == PCI_VENDOR_ID_VIA && pdev->device == 0x3483)) {
+       /* Taking VL805 as an example, other chips should fill in the correct vendor ID and device ID */
+       dev_warn(&pdev->dev, "bypass xhci quirk for VL805\n");
        return;
+   }
    if (pdev->class != PCI_CLASS_SERIAL_USB_UHCI &&
            pdev->class != PCI_CLASS_SERIAL_USB_OHCI &&
            pdev->class != PCI_CLASS_SERIAL_USB_EHCI &&
```

<!-- en PDF p.83 -->

### 13.12 Anomalie du système d'interface PCIe 3.0 pendant le réveil du sommeil {#1312-pcie-30-interface-system-anomaly-during-sleep-wake-up}

<!-- en PDF p.83 -->

Le test de réveil du sommeil est montré dans le journal suivant, et la raison est que l'alimentation électrique du cristal d'horloge a été anormalement affectée lorsque l'alimentation de 3,3v a été éteinte pendant le sommeil. Veuillez aborder le problème à partir de trois aspects : La configuration de l'alimentation électrique de vpcie3v3-approvisionnement dans les dts, si les configurations max et min de l'alimentation sont déraisonnables, conduisant à des opérations d'alimentation anormales Mesurez le cristal d'horloge pour déterminer si elle a été éteint avant le sommeil, ou si elle n'a pas été allumée après une panne de sommeil, ou si la chute d'énergie était insuffisante, provoquant un mauvais fonctionnement de la puce de cristal d'horloge Changer l'alimentation électrique de l'alimentation de 3,3v et du cristal à l'alimentation extérieure en énergie.

<!-- en PDF p.84 -->

éliminer les anomalies

<!-- en PDF p.84 -->

```text
[   17.406781] PM: suspend entry (deep)
[   17.406839] PM: Syncing filesystems ... done.
[   17.471710] Freezing user space processes ... (elapsed 0.002 seconds) done.
[   17.474337] OOM killer disabled.
[   17.474343] Freezing remaining freezable tasks ... (elapsed 0.001 seconds) done.
[   17.476200] Suspending console(s) (use no_console_suspend to debug)
[   17.479152] android_work: sent uevent USB_STATE=DISCONNECTED
[   17.480290] [WLAN_RFKILL]: Enter rfkill_wlan_suspend
[   17.501382] rk-pcie 3c0000000.pcie: fail to set vpcie3v3 regulator
[   17.501406] dpm_run_callback(): genpd_suspend_noirq+0x0/0x18 returns -22
[   17.501418] PM: Device 3c0000000.pcie failed to suspend noirq: error -22
[   38.506580] rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:
[   38.506601] rcu:  1-...0: (1 GPs behind) idle=25a/1/0x4000000000000000 softirq=4657/4657 fqs=2100
[   38.506604] rcu:  (detected by 0, t=6302 jiffies, g=4609, q=17)
[   38.506613] Task dump for CPU 1:
[   38.506617] kworker/u8:4    R  running task        0  1380      2 0x0000002a
[   38.506642] Workqueue: events_unbound async_run_entry_fn
[   38.506647] Call trace:
[   38.506657]  __switch_to+0xe4/0x138
[   38.506667]  pci_pm_resume_noirq+0x0/0x120
[  101.523233] rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:
[  101.523250] rcu:  1-...0: (1 GPs behind) idle=25a/1/0x4000000000000000 softirq=4657/4657 fqs=8402
[  101.523253] rcu:  (detected by 0, t=25207 jiffies, g=4609, q=17)
[  101.523260] Task dump for CPU 1:
[  101.523264] kworker/u8:4    R  running task        0  1380      2 0x0000002a
[  101.523284] Workqueue: events_unbound async_run_entry_fn
[  101.523288] Call trace:
[  101.523297]  __switch_to+0xe4/0x138
[  101.523307]  pci_pm_resume_noirq+0x0/0x120
```

<!-- en PDF p.84 -->

### 13.13 La transition de l'appareil PCIe au mode PM provoque une exception au module {#1313-pcie-device-transition-to-pm-mode-causes-module-exception}

<!-- en PDF p.84 -->

On a observé que certains modules Wi-Fi ne changent pas leurs réglages de D3 chaud à D0 au moment du réveil du sommeil, ce qui entraîne une défaillance du processus de veille. Considérant que le pilote du contrôleur PCIe forcera le lien à entrer L2 et à se réinitialiser, le lien et le périphérique peuvent revenir aux états L0 et D0 après le réveil, de sorte que si la pile de protocole peut régler avec succès le module à l'état D0 n'affecte pas l'utilisation après le réveil. Par conséquent, le patch fourni peut être utilisé pour tenter des réparations en séquence.

<!-- en PDF p.84 -->

```text
[ 848.869840] PM: Some devices failed to suspend, or early wake event detected
[ 848.871600] rtl88x2ce 0000:01:00.0: Refused to change power state, currently in D3
[ 848.946128] rtl88x2ce 0000:01:00.0: Refused to change power state, currently in D3
[ 848.962770] rtl88x2ce 0000:01:00.0: Refused to change power state, currently in D3
--- a/drivers/pci/quirks.c
+++ b/drivers/pci/quirks.c
@@ -1859,6 +1865,15 @@ static void quirk_d3hot_delay(struct pci_dev *dev, unsigned int delay)
                 dev->d3_delay);
 }

+ /* Some devices report short delay it actually need, fix them! */
+static void quirk_wifi_pm(struct pci_dev *dev)
+{
+       /* Ask your vendor how long it takes for D3 to D0 !!! */
+       if (dev->vendor == PCI_VENDOR_ID_FOO && dev->device == PCI_DEVICE_ID_BAR)
+               quirk_d3hot_delay(dev, 200); /* e.g 200ms, can be more for test */
+}
+
+DECLARE_PCI_FIXUP_FINAL(PCI_VENDOR_ID_FOO, PCI_DEVICE_ID_BAR, quirk_wifi_pm);
+/* Please Add your own PID and VID */
--- a/drivers/pci/quirks.c
+++ b/drivers/pci/quirks.c
@@ -1334,6 +1334,12 @@ DECLARE_PCI_FIXUP_CLASS_EARLY(PCI_VENDOR_ID_AL, PCI_ANY_ID,
 DECLARE_PCI_FIXUP_CLASS_EARLY(PCI_VENDOR_ID_VIA, PCI_ANY_ID,
                                PCI_CLASS_STORAGE_IDE, 8, quirk_no_ata_d3);

+/* Some Wireless devices cannot transit from D3 to D0 by writing PCI_PM_CTRL */
+DECLARE_PCI_FIXUP_CLASS_EARLY(PCI_VENDOR_ID_FOO, PCI_DEVICE_ID_BAR,
+                             PCI_CLASS_NOT_DEFINED, 8, quirk_no_ata_d3);
+/* Please Add your own PID and VID */
--- a/drivers/pci/pci.c
+++ b/drivers/pci/pci.c
@@ -818,7 +818,7 @@ static int pci_raw_set_power_state(struct pci_dev *dev, pci_power_t state)
        if (!dev->pm_cap)
            return -EIO;
+       /* Block all requests to D3hot */
+       if (state == PCI_D3hot)
+           return 0;
```

<!-- en PDF p.85 -->

### 13.14 Échec de la veille périphérique PCIe et problèmes de connectivité {#1314-pcie-peripheral-sleep-wake-up-failures-and-connectivity-issues}

<!-- en PDF p.85 -->

En principe, les périphériques PCIe devraient être éteints pendant le sommeil. Si les limitations matérielles entraînent un ralentissement du processus de réduction de puissance, un réveil rapide peut facilement conduire à une suppression de puissance insuffisante suivie d'une réenclenchement, ce qui cause un mauvais fonctionnement du module périphérique. Ce problème est fréquent mais non limité aux modules NVMe, qui, pour prévenir une perte de puissance anormale, ont ajouté quelques gros condensateurs de couplage à l'alimentation, rendant le problème relativement important. Le dispositif de contrôle des risques suivant peut être appliqué; s'il y a la question susmentionnée, il peut généralement être reproduit rapidement.

<!-- en PDF p.85 -->

```text
--- a/kernel/cpu.c
+++ b/kernel/cpu.c
@@ -1724,11 +1724,11 @@ int freeze_secondary_cpus(int primary)
                if (cpu == primary)
                        continue;

-               if (pm_wakeup_pending()) {
+               //if (pm_wakeup_pending()) {
                        pr_info("Wakeup pending. Abort CPU freeze\n");
                        error = -EBUSY;
                        break;
-               }
+               //}

                trace_suspend_resume(TPS("CPU_OFF"), cpu, true);
                error = _cpu_down(cpu, 1, CPUHP_OFFLINE);
```

<!-- en PDF p.86 -->

Pour résoudre ces problèmes, il faut adopter une approche à deux volets : Modifier le circuit de décharge du module PCIe du côté matériel pour assurer une durée de décharge raisonnable, en fournissant la durée maximale de décharge optimale t. Du côté logiciel, ajouter un délai pour la mise en marche et la réduction de puissance des périphériques pour s'assurer que t a passé avant de réalimenter le système au réveil, comme le montre l'exemple ci-dessous:

<!-- en PDF p.86 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3568-evb1-ddr4-v10.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3568-evb1-ddr4-v10.dtsi
@@ -63,6 +63,7 @@
                enable-active-high;
                gpio = <&gpio0 RK_PD4 GPIO_ACTIVE_HIGH>;
                startup-delay-us = <5000>;
+               off-on-delay-us = <500000>; //The maximum duration t provided by hardware
                vin-supply = <&dc_12v>;
        };
```

<!-- en PDF p.86 -->

### 13.15 Appareil affecté au numéro d'interruption historique 0 {#1315-device-allocated-to-legacy-interrupt-number-0}

<!-- en PDF p.86 -->

```text
0002:21:00.0 Serial controller: Device 1c00:3853 (rev 10) (prog-if 05 [16850])
        Subsystem: Device 1c00:3853
        Control: I/O- Mem- BusMaster- SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR- FastB2B- DisINTx-
        Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-
        Interrupt: pin A routed to IRQ 0
        Region 0: I/O ports at 1000 [disabled] [size=256]
        Region 1: Memory at 380900000 (32-bit, prefetchable) [disabled] [size=32K]
        Region 2: I/O ports at 100100 [disabled] [size=4]
        [virtual] Expansion ROM at 380908000 [disabled] [size=32K]
        Capabilities: [60] Power Management version 3
```

<!-- en PDF p.87 -->

On peut observer que la broche A est attribuée au numéro d'interruption 0, qui est en fait l'état non assigné par défaut. En principe, indépendamment de la question de savoir si les interruptions MSI sont désactivées dans le noyau cmdline, la pile de protocole PCIe appellera la fonction pci_assign_irq lorsque le pilote de bus pci sera chargé, en lisant le registre 0x3d de l'espace de configuration périphérique pour déterminer la valeur de la broche. En fonction de la valeur de la broche de lecture, la cartographie est effectuée et le numéro d'interruption virtuel mapdé est attribué, écrit dans le registre 0x3c de l'espace de configuration périphérique. Par conséquent, il n'est généralement pas prévu de rencontrer une situation où le numéro d'interruption ne peut être interrogé. Dans ce cas, le périphérique ne pourra normalement pas émettre des interruptions de type historique, affectant l'exécution normale du pilote de périphérique. Actuellement, il a été constaté que certains clients n'ont pas bien adapté au modèle de pilote de bus pci lors du portage des pilotes PCIe de périphériques des plates-formes non Linux à Linux, ce qui a conduit à la fonction pci_assign_irq ne pas être appelée, conduisant à la non-attribution d'interruptions de l'héritage.

<!-- en PDF p.87 -->

### 13.16 Incapacité d'accéder à l'espace d'adresse des OI attribué aux périphériques {#1316-inability-to-access-the-io-address-space-allocated-to-peripherals}

<!-- en PDF p.87 -->

```text
0002:21:00.0 Serial controller: Device 1c00:3853 (rev 10) (prog-if 05 [16850])
        Subsystem: Device 1c00:3853
        Control: I/O- Mem- BusMaster- SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR- FastB2B- DisINTx-
        Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-
        Interrupt: pin A routed to IRQ 0
        Region 0: I/O ports at 1000 [disabled] [size=256]
        Region 1: Memory at 380900000 (32-bit, prefetchable) [disabled] [size=32K]
        Region 2: I/O ports at 100100 [disabled] [size=4]
        [virtual] Expansion ROM at 380908000 [disabled] [size=32K]
        Capabilities: [60] Power Management version 3

0002:21:00.0 Serial Controler; device 1c00:3853 (rev 10)
00: 00 1c 53 38 00 00 10 00 10 05 00 07 00 00 00 00
10: 01 00 80 80 08 00 90 80 01 01 80 80 00 00 00 00
20: 00 00 00 00 00 00 00 00 00 00 00 00 00 1c 53 38
30: 00 00 00 00 60 00 00 00 00 00 00 00 00 01 00 00

console:/ # cat /proc/ioports
00000000-000fffff : I/O
  00001000-00001fff : PCI Bus 0002:21
    00001000-00001007 : 0002:21:00.0
    00001008-0000100f : 0002:21:00.2
    00001010-00001017 : 0002:21:00.2
```

<!-- en PDF p.87 -->

On peut observer que lspci affiche l'adresse d'allocation de port IO pour ce périphérique est 0x1000, tandis que le bus PCIe correspondant est 0x80800000. Cela ne correspond pas à la définition dans rk3568.dtsi. En prenant PCIe3x2 comme exemple, l'adresse de départ physique définie pour le port IO est 0x380800000, ce qui correspond à l'adresse de départ du bus PCIe de 0x80800000. Par conséquent, il n'est pas possible d'utiliser directement la commande IO ou devmem pour accéder à l'adresse physique 0x1000, ou un logiciel pour accéder à l'adresse après ioremap, sinon une exception se produira.

<!-- en PDF p.88 -->

Cette situation est due à des raisons historiques. Dans le x86 PCIe, l'adresse de port IO et l'adresse de port mémoire sont séparées, le segment d'adresses en dessous de 16M étant l'adresse de port IO. Le port d'adresse PCIe IO utilisé sur la plate-forme ARM est simulé par le port mémoire. Par conséquent, la pile de protocole PCIe, afin de limiter son adresse à moins de 16M et de la rendre plus cohérente dans sa forme avec la plateforme x86, a fait une couche de conversion lors du calcul de l'adresse port IO. Le principe de la conversion est d'utiliser 0x1000, aligné à 4K, comme adresse de départ du port IO. En d'autres termes, l'adresse de port IO 0x1000 vue en lspci correspond à l'adresse physique 0x380800000. Par conséquent, si vous utilisez la commande IO ou devmem, vous pouvez accéder directement à 0x380800000. De même, si l'adresse de port IO attribuée est 0x1010, selon ce principe, l'adresse physique réelle requise à accéder est 0x380800010. Si vous écrivez votre propre pilote et que vous souhaitez obtenir l'adresse de port IO pour accéder, vous pouvez vous référer aux pilotes de port série 8250_port.c et 8250_pci.c, en utilisant la combinaison des fonctions pci_ioremap_bar et request_region pour obtenir l'adresse physique réelle du port IO et de l'adresse CPU après l'iomap.

<!-- en PDF p.88 -->

### 13.17 Les numéros de disque PCIe to SATA de périphérique ne sont pas fixes {#1317-pcie-to-sata-device-disk-numbers-are-not-fixed}

<!-- en PDF p.88 -->

En raison de l'initialisation du pilote en fonction du thread, l'ordre d'initialisation des puces SATA externes connectées à plusieurs contrôleurs PCIe n'est pas fixé. En fait, les identifiants de disque dur multiples sous chaque puce SATA sont corrigés, mais les identifiants de disque dur entre plusieurs puces SATA ne sont pas corrigés. Par exemple, lors d'une seule mise en marche, les quatre disques durs sous la première puce SATA peuvent être sda~sdd, et les quatre disques durs sous la deuxième puce SATA peuvent être sde~sdh; la prochaine mise en marche pourrait être de quatre disques durs sous la première puce SATA étant sde~sdh, et les quatre disques durs sous la seconde puce SATA étant sda~sdd. Pour fixer complètement l'ordre de ces disques durs, on peut traverser les chemins du disque dur à la couche d'application et fixer les puces SATA selon l'adresse du contrôleur (par exemple fe160000.pcie), créant ainsi des liens symboliques pour fixer l'ordre. Si vous voulez simplifier la couche d'application, vous pouvez également désactiver l'initialisation du thread en supprimant CONFIG_PCIE_RK_THREADED_INIT.

<!-- en PDF p.88 -->

```text
ls -al /sys/block/sd*

rwxrwxrwx    1 root     root             0 Jan  1 00:00 /sys/block/sda -> ../devices/platform/fe160000.pcie/pci0001:10/0001:10:00.0/0001:11:00.0/ata2/host1/target1:0:0/1:0:0:0/block/sda

lrwxrwxrwx    1 root     root             0 Jan  1 00:00 /sys/block/sdb -> ../devices/platform/fe160000.pcie/pci0001:10/0001:10:00.0/0001:11:00.0/ata3/host2/target2:0:0/2:0:0:0/block/sdb

lrwxrwxrwx    1 root     root             0 Jan  1 00:03 /sys/block/sdc -> ../devices/platform/fe160000.pcie/pci0001:10/0001:10:00.0/0001:11:00.0/ata4/host3/target3:0:0/3:0:0:0/block/sdc

lrwxrwxrwx    1 root     root             0 Jan  1 00:00 /sys/block/sdd -> ../devices/platform/fe160000.pcie/pci0001:10/0001:10:00.0/0001:11:00.0/ata5/host4/target4:0:0/4:0:0:0/block/sdd
```

<!-- en PDF p.89 -->

### 13.18 Les périphériques PCIe peuvent être reliés mais ne peuvent pas énumérer {#1318-pcie-devices-can-link-but-fail-to-enumerate}

<!-- en PDF p.89 -->

Si un périphérique peut se lier mais n'est pas énuméré, par exemple, lspci peut voir le bus 0 du port racine, mais pas le bus 1 de niveau suivant, etc.

<!-- en PDF p.89 -->

```text
rk-pcie fe150000.pcie: PCIe Link up, LTSSM is 0x30011
rk-pcie fe150000.pcie: PCI host bridge to bus 0000:00
pci_bus 0000:00: root bus resource [bus 00-0f]
pci_bus 0000:00: root bus resource [??? 0xf0000000-0xf00fffff flags 0x0]
pci_bus 0000:00: root bus resource [io  0x300000-0x3fffff] (bus address [0xf0100000-0xf01fffff])
pci_bus 0000:00: root bus resource [mem 0xf0200000-0xf0ffffff]
pci_bus 0000:00: root bus resource [mem 0x900000000-0x93fffffff pref]
pci 0000:00:00.0: [1d87:3588] type 01 class 0x060400
pci 0000:00:00.0: reg 0x10: [mem 0x00000000-0x3fffffff]
pci 0000:00:00.0: reg 0x14: [mem 0x00000000-0x3fffffff]
pci 0000:00:00.0: reg 0x38: [mem 0x00000000-0x0000ffff pref]
pci 0000:00:00.0: supports D1 D2
pci 0000:00:00.0: PME# supported from D0 D1 D3hot

lspci
0000:00:00.0 PCI bridge: Fuzhou Rockchip Electronics Co., Ltd Device 3588 (rev 01) (prog-if 00 [Normal decode])
```

<!-- en PDF p.89 -->

La raison en est que l'ID du fournisseur du périphérique de niveau suivant, c'est-à-dire le bus 1, est une valeur illégale. Veuillez ajouter une confirmation d'impression dans la fonction pci_bus_generic_read_dev_vendor_id du fichier drivers/pci/probe.c, car la pile de protocole par défaut à quatre types d'ID illégal.

<!-- en PDF p.89 -->

```text
--- a/drivers/pci/probe.c
+++ b/drivers/pci/probe.c
@@ -2314,6 +2314,8 @@ bool pci_bus_generic_read_dev_vendor_id(struct pci_bus *bus, int devfn, u32 *l,
        if (pci_bus_read_config_dword(bus, devfn, PCI_VENDOR_ID, l))
                return false;

+       dev_info(&bus->dev, "vendor id is 0x%x\n", *l);
+
        /* Some broken boards return 0 or ~0 if a slot is empty: */
        if (*l == 0xffffffff || *l == 0x00000000 ||
            *l == 0x0000ffff || *l == 0xffff0000)
```

<!-- en PDF p.89 -->

On sait actuellement que la puce de commutation ZX-200 nécessite un temps plus long pour charger et exécuter la corbeille après la réinitialisation, ce qui peut entraîner une identification illégale de 0 lorsque le RC énumère après la connexion, car ses programmes internes n'ont pas complètement exécuté. Si une situation similaire se produit, essayez de la corriger avec le patch suivant. Si le patch ne peut toujours pas résoudre le problème, il est recommandé de contacter le fabricant de l'appareil pour aider à enquêter sur les raisons spécifiques.

<!-- en PDF p.90 -->

```text
--- a/drivers/pci/controller/dwc/pcie-dw-rockchip.c
+++ b/drivers/pci/controller/dwc/pcie-dw-rockchip.c
@@ -814,7 +814,7 @@ static int rk_pcie_establish_link(struct dw_pcie *pci)
                         * that LTSSM max timeout is 24ms per period, we can wait a bit
                         * more for Gen switch.
                         */
-                       msleep(50);
+                       msleep(1000);
                        /* In case link drop after linkup, double check it */
                        if (dw_pcie_link_up(pci)) {
                                dev_info(pci->dev, "PCIe Link up, LTSSM is 0x%x\n",
```

<!-- en PDF p.90 -->

### 13.19 Les appareils PCIe peuvent être dénombrés mais l'accès est anormal {#1319-pcie-devices-can-be-enumerated-but-access-is-abnormal}

<!-- en PDF p.90 -->

Certains appareils peuvent ne pas avoir suffisamment de temps de réinitialisation #PERST, ce qui pourrait probabilistement conduire à un dénombrement par le système mais une opération anormale. Par exemple, un client utilisant un commutateur PCIe pour étendre puis connecter une carte réseau RTL8111 a rencontré les informations anormales suivantes. Dans ce cas, il est nécessaire d'augmenter le temps de réinitialisation #PERST en ajoutant la propriété rockchip,perst-inactive-ms dans le DTS. Pour plus de détails, reportez-vous à la section description de propriété DTS.

<!-- en PDF p.90 -->

```text
[    8.739794] enP4p67s0f0: 0xffffffc0127bd000, 86:41:ff:d2:48:a0, IRQ 133
[   10.178084] ------------[ cut here ]------------
[   10.178100] WARNING: CPU: 6 PID: 691 at drivers/net/ethernet/realtek/r8168/r8168_n.c:7291 rtl8168_wait_phy_ups_resume+0x6c/0x88
[   10.178104] Modules linked in:
[   10.178112] CPU: 6 PID: 691 Comm: dhcpcd Not tainted 5.10.66 #1
[   10.178116] Hardware name: Rockchip RK3588 NVR DEMO LP4 V10 Board (DT)
[   10.178121] pstate: 60400089 (nZCv daIf +PAN -UAO -TCO BTYPE=--)
[   10.178127] pc : rtl8168_wait_phy_ups_resume+0x6c/0x88
[   10.178132] lr : rtl8168_wait_phy_ups_resume+0x54/0x88
[   10.178135] sp : ffffffc01358ba30
[   10.178139] x29: ffffffc01358ba30 x28: 0000000000001043
[   10.178145] x27: 0000000000000000 x26: 0000000000008914
[   10.178151] x25: 0000000000000000 x24: ffffff8102e10c38
[   10.178157] x23: 0000000000418958 x22: 0000000000000002
[   10.178163] x21: ffffff8102e109c0 x20: 0000000000000064
[   10.178168] x19: 0000000000000007 x18: 0000000000000000
[   10.178174] x17: 0000000000000000 x16: 0000000000000000
[   10.178179] x15: 000000000000000a x14: 00000000000b49d2
[   10.178186] x13: 0000000000000006 x12: ffffffffffffffff
[   10.178191] x11: 0000000000000010 x10: ffffffc09358b767
[   10.178197] x9 : ffffffc0104d3868 x8 : 0000000000000000
[   10.178202] x7 : 663a31343a363820 x6 : 00000000ffff0000
[   10.178208] x5 : 0000000000000004 x4 : 000000000000ffff
[   10.178213] x3 : 0000000000000006 x2 : ffffffc011dcbbb8
[   10.178219] x1 : ffffffc01358b9f0 x0 : 0000000000005dc3
[   10.178225] Call trace:
[   10.178231]  rtl8168_wait_phy_ups_resume+0x6c/0x88
[   10.178236]  rtl8168_exit_oob+0x2e8/0x36c
[   10.178241]  rtl8168_open+0x1c8/0x37c
[   10.178247]  __dev_open+0x154/0x17c
[   10.178252]  __dev_change_flags+0xfc/0x1ac
[   10.178257]  dev_change_flags+0x30/0x70
[   10.178263]  devinet_ioctl+0x288/0x51c
[   10.178268]  inet_ioctl+0x1b8/0x1e8

Output of lspci -vvv:
0003:31:00.0 Class 0108: Device 8086:f1a5 (rev ff) (prog-if ff)
        !!! Unknown header type 7f
```

<!-- en PDF p.91 -->

### 13.20 L'appareil NVMe présente des anomalies en cours d'exploitation à long terme {#1320-nvme-device-exhibits-anomalies-under-long-term-operation}

<!-- en PDF p.91 -->

```text
[186825.261896] nvme nvme0: Abort status: 0x0
[187047.435152] nvme nvme0: Abort status: 0x0
[187052.740828] nvme nvme0: I/O 256 QID 1 timeout, aborting
[187082.743811] nvme nvme0: I/O 256 QID 1 timeout, reset controller
[187092.649150] nvme nvme0: Abort status: 0x0
[187389.590726] nvme nvme0: I/O 709 QID 2 timeout, aborting
[187396.088472] nvme nvme0: Abort status: 0x0
[187419.670448] nvme nvme0: I/O 736 QID 2 timeout, aborting
[187430.034886] nvme nvme0: Abort status: 0x0
[187449.750258] nvme nvme0: I/O 736 QID 2 timeout, reset controller
```

<!-- en PDF p.91 -->

Lors de l'essai de résistance, des anomalies sont observées dans le dispositif NVMe. À partir des journaux ci-dessus, on peut voir que l'état du dispositif retourné par le dispositif NVMe est 0, ce qui serait 0xf s'il y avait une anomalie de liaison, excluant ainsi les problèmes de liaison à ce moment. Dans ce cas, considérez la température de fonctionnement du dispositif comme une priorité. D'abord, activez la configuration de régulation de température du noyau NVMe CONFIG_NVME_HWMON. Deuxièmement, itérez à travers les IDs hwmon pour trouver le nœud de régulation de température enregistré par NVMe, en utilisant 8 comme exemple cat /sys/class/hwmon/hwmon8/name, et si elle retourne nvme, c'est le noeud de régulation de température pour le dispositif NVMe. Lisez le nombre de température de chaque cat /sys/class/hwmon/hwmon8/*input , observez les changements de température pendant l'essai de résistance et vérifiez si elle dépasse la température de fonctionnement nominale du dispositif. S'il est déterminé que la température de fonctionnement dépasse la limite, améliorer les conditions de refroidissement ou exécuter les stratégies correspondantes de contrôle de la température du disque dur dans l'espace utilisateur.

<!-- en PDF p.91 -->

```text
[ 3836.614828] sysrq: Show Blocked State
[ 3836.614921] task:binder:306_2    state:D stack:    0 pid:  329 ppid:     1 flags:0x04000009
[ 3836.614925] Call trace:
[ 3836.614932] __switch_to+0x118/0x148
[ 3836.614936] __schedule+0x538/0x7a4
[ 3836.614938] schedule+0x9c/0xe0
[ 3836.614940] schedule_timeout+0x8c/0xf4
[ 3836.614942] io_schedule_timeout+0x48/0x6c
[ 3836.614944] wait_for_common_io+0x7c/0x100
[ 3836.614945] wait_for_completion_io_timeout+0x10/0x1c
[ 3836.614949] submit_bio_wait+0x70/0xb4
[ 3836.614952] blkdev_issue_discard+0x88/0xd8
[ 3836.614954] blk_ioctl_discard+0x100/0x108
[ 3836.614955] blkdev_common_ioctl+0x388/0x664
[ 3836.614957] blkdev_ioctl+0x16c/0x20c
[ 3836.614959] block_ioctl+0x34/0x44
[ 3836.614962] __arm64_sys_ioctl+0x90/0xc8
[ 3836.614964] el0_svc_common+0xac/0x1ac
[ 3836.614965] do_el0_svc+0x1c/0x28
[ 3836.614968] el0_svc+0x10/0x1c
[ 3836.614970] el0_sync_handler+0x68/0xac
[ 3836.614972] el0_sync+0x160/0x180
```

<!-- en PDF p.92 -->

En dehors de nvme nvme0: I/O 736 QID 2 timeout, avortant, si l'impression ci-dessus est également déclenchée. À ce moment, il faut analyser si un format de disque complet ou la suppression synchrone de lots et d'autres opérations ont été effectuées avant l'anomalie, surtout si la MNVe à grande capacité est plus susceptible de déclencher une fois qu'elle est plus complète. La solution est la suivante:

<!-- en PDF p.92 -->

```text
(1) Set the CONFIG_DEFAULT_HUNG_TASK_TIMEOUT to a slightly larger number of seconds, for example, 120, to avoid the block-mq blockage detection
(2) Adjust the software timeout times for the admin queue and io queue in the NVMe protocol stack
--- a/drivers/nvme/host/core.c
+++ b/drivers/nvme/host/core.c
@@ -41,12 +41,12 @@ struct nvme_ns_info {
        bool is_removed;
 };

-unsigned int admin_timeout = 60;
+unsigned int admin_timeout = 120;
 module_param(admin_timeout, uint, 0644);
 MODULE_PARM_DESC(admin_timeout, "timeout in seconds for admin commands");
 EXPORT_SYMBOL_GPL(admin_timeout);

-unsigned int nvme_io_timeout = 30;
+unsigned int nvme_io_timeout = 120;
 module_param_named(io_timeout, nvme_io_timeout, uint, 0644);
```

<!-- en PDF p.92 -->

Si des journaux semblables à ceux qui suivent apparaissent, cela indique une anomalie dans le dispositif NVMe. Si la cause racine ne peut pas être identifiée et résolue, une procédure de réinitialisation peut être tentée.

<!-- en PDF p.92 -->

```text
nvme nvme0: I/O 528 QID 10 timeout, reset controller
nvme nvme0: controller is down; will reset: CSTS=0xffffffff, PCI_STATUS=0x10
--- a/drivers/nvme/host/pci.c
+++ b/drivers/nvme/host/pci.c
@@ -11,6 +11,9 @@
 #include <linux/blk-mq.h>
 #include <linux/blk-mq-pci.h>
 #include <linux/blk-integrity.h>
+#ifdef CONFIG_ARCH_ROCKCHIP
+#include <linux/aspm_ext.h>
+#endif
 #include <linux/dmi.h>
 #include <linux/init.h>
 #include <linux/interrupt.h>
@@ -132,6 +135,7 @@ struct nvme_dev {
        void __iomem *bar;
        unsigned long bar_mapped_size;
        struct work_struct remove_work;
+       struct pci_saved_state *state;
        struct mutex shutdown_lock;
        bool subsystem;
        u64 cmb_size;
@@ -1324,6 +1328,21 @@ static void nvme_warn_reset(struct nvme_dev *dev, u32 csts)
                 "Try \"nvme_core.default_ps_max_latency_us=0 pcie_aspm=off pcie_port_pm=off\" and report a bug\n");
 }
+
+static struct pci_dev *nvme_get_rc(struct pci_dev *pdev)
+{
+       struct pci_dev *rc;
+
+       /* Walk bus to get root port */
+       rc = pdev;
+       while (rc->bus->parent) {
+               rc = rc->bus->self;
+               if (!rc)
+                       break;
+       }
+
+       return rc;
+}
+
 static enum blk_eh_timer_return nvme_timeout(struct request *req)
 {
        struct nvme_iod *iod = blk_mq_rq_to_pdu(req);
@@ -1344,6 +1363,9 @@ static enum blk_eh_timer_return nvme_timeout(struct request *req)
         * Reset immediately if the controller is failed
         */
        if (nvme_should_reset(dev, csts)) {
+               rockchip_dw_pcie_pm_ctrl_for_user(nvme_get_rc(to_pci_dev(dev->dev)),
+                                                 ROCKCHIP_PCIE_PM_CTRL_RESET);
+               pci_restore_state(to_pci_dev(dev->dev));
                nvme_warn_reset(dev, csts);
                nvme_dev_disable(dev, false);
                nvme_reset_ctrl(&dev->ctrl);
@@ -1839,9 +1861,18 @@ static int nvme_pci_configure_admin_queue(struct nvme_dev *dev)
        lo_hi_writeq(nvmeq->sq_dma_addr, dev->bar + NVME_REG_ASQ);
        lo_hi_writeq(nvmeq->cq_dma_addr, dev->bar + NVME_REG_ACQ);

+       pci_save_state(to_pci_dev(dev->dev));
+
        result = nvme_enable_ctrl(&dev->ctrl);
-       if (result)
-               return result;
+       if (result) {
+               rockchip_dw_pcie_pm_ctrl_for_user(nvme_get_rc(to_pci_dev(dev->dev)),
+                                                 ROCKCHIP_PCIE_PM_CTRL_RESET);
+               pci_restore_state(to_pci_dev(dev->dev));
+               /* Try again */
+               result = nvme_enable_ctrl(&dev->ctrl);
+               if (result)
+                       return result;
+       }

        nvmeq->cq_vector = 0;
        nvme_init_queue(nvmeq, 0);
@@ -3135,10 +3166,12 @@ static unsigned long check_vendor_combination_bug(struct pci_dev *pdev)
 static void nvme_async_probe(void *data, async_cookie_t cookie)
 {
        struct nvme_dev *dev = data;
+       struct pci_dev *pdev = to_pci_dev(dev->dev);

        flush_work(&dev->ctrl.reset_work);
        flush_work(&dev->ctrl.scan_work);
        nvme_put_ctrl(&dev->ctrl);
+       dev->state = pci_store_saved_state(pdev);
 }
```

<!-- en PDF p.94 -->

## 14. Annexe {#14-appendix}

<!-- en PDF p.94 -->

### 14.1 Machine d'État LTSSM {#141-ltssm-state-machine}

<!-- en PDF p.94 -->

| Descripteur d'État | Code de l'État (6'h) | Remarques |
| --- | --- | --- |
| S_DETECT_QUIET | 0x00 | Aucune résistance périphérique de terminaison RX détectée, dispositif ne fonctionnant pas normalement |
| S_DETECT_ACTIVE | 0x01 | - |
| S_POLL_ACTIVE | 0x02 | - |
| S_POLL_COMPLIANCE | 0x03 | Mode d'essai de conformité. Entrée erronée en raison d'anomalies de signal en mode non-essai |
| S_POLL_CONFIG | 0x04 | - |
| S_PRE_DETECT_QUIET | 0x05 | - |
| S_DETECT_WAIT | 0x06 | - |

<!-- en PDF p.95 -->

| Descripteur d'État | Code de l'État (6'h) | Remarques |
| --- | --- | --- |
| S_CFG_LINKWD_START | 0x07 | - |
| S_CFG_LINKWD_ACEPT | 0x08 | Processus de détection de séquence de voies |
| S_CFG_LANENUM_WAIT | 0x09 | - |
| S_CFG_LANENUM_ACEPT | 0x0a | - |
| S_CFG_COMPLETE | 0x0b | Détection de couches physiques terminée |
| S_CFG_IDLE | 0x0c | - |
| S_RCVRY_LOCK | 0x0d | Processus de commutation des tarifs |
| S_RCVRY_SPEED | 0x0e | - |
| S_RCVRY_RCVRCFG | 0x0f | - |
| S_RCVRY_IDLE | 0x10 | - |
| S_RCVRY_EQ0 | 0x20 | - |
| S_RCVRY_EQ1 | 0x21 | - |
| S_RCVRY_EQ2 | 0x22 | - |
| S_RCVRY_EQ3 | 0x23 | - |
| S_L0 | 0x11 | Lien état normal de fonctionnement L0 |
| S_L0S | 0x12 | - |
| S_L123_SEND_EIDLE | 0x13 | - |
| S_L1_IDLE | 0x14 | - |
| S_L2_IDLE | 0x15 | - |
| S_L2_WAKE | 0x16 | - |
| S_DISABLED_ENTRY | 0x17 | - |
| S_DISABLED_IDLE | 0x18 | - |
| S_DISABLED | 0x19 | - |
| S_LPBK_ENTRY | 0x1a | - |
| S_LPBK_ACTIVE | 0x1b | Mode de test Loopback, généralement entré dans des environnements de test |
| S_LPBK_EXIT | 0x1c | - |
| S_LPBK_EXIT_TIMEOUT | 0x1d | - |

<!-- en PDF p.96 -->

| Descripteur d'État | Code de l'État (6'h) | Remarques |
| --- | --- | --- |
| S_HOT_RESET_ENTRY | 0x1e | Périphérique lance le processus de réinitialisation à chaud |
| S_HOT_RESET | 0x1f | - |

<!-- en PDF p.97 -->

### 14.2 Tableau d'analyse des données exportées sur les débogueurs {#142-debugfs-exported-information-analysis-table}

<!-- en PDF p.97 -->

| Symbole d'événement | Signification |
| --- | --- |
| EBUF Dépassement | - |
| EBUF Sous-exécution | - |
| Erreur de décodage | Erreur de décodage du paquet, anomalie du signal |
| Erreur de disparité en cours d'exécution | Erreur de polarité, déséquilibre dans le rapport 0s à 1s en codage 8bit/10bit, anomalie du signal de Gen2 |
| Erreur de parité de SKP OS | Erreur de parité de séquence SKP, anomalie du signal Gen3 |
| Erreur d'en-tête SYNC | Erreur d'en-tête de paquet asynchrone, problème de signal |
| Erreur de parité de l'OS de SKP CTL | Contrôler l'erreur de parité de séquence SKP, anomalie du signal Gen3 |
| Détecter l'indice d'IE | Détection de la crosstalk de signal |
| Erreur du récepteur | Erreur de fin de récepteur |
| Demande de récupération Rx | Le signal RX reçoit une demande du périphérique, entrant dans l'état de récupération pour la correction du signal |
| Heure d'arrêt N_FTS | n_fts du périphérique ne répond pas à la norme, L0s retourne à l'anomalie L0 et entre dans l'état de récupération |
| Erreur de mise en forme | Erreur de décodage du format de cadre, anomalie du signal |
| Erreur de Deskew | Erreur de bureau, anomalie du signal |
| TLP DE LA BANDE | Réception d'un paquet TLP incorrect |
| Erreur LCRC | Lien CRC, anomalie de signal |
| DÉSIGNATION DE LA BAD | Paquet DLLP incorrect, anomalie du signal |
| Rejouer le nombre de roulements | Trop de paquets de retransmission accumulés, rejouer le débord du tampon |
| Rejouer le timeout | Erreur de délai de retransmission du paquet |
| Rx Nak DLLP | Réception d'un DLLP en aval et rejet de son accès |
| Tx Nak DLLP | Un DLLP envoyé en aval est rejeté |
| Réessayer le PLT | Nombre de paquets TLP retransmis, peut indiquer le taux d'erreur |
| Temps d'arrêt du FC | Temps d'arrêt de la mise à jour du contrôle de flux |
| TLP empoisonné | Signaler un type de TLP incorrect, peut-être en raison de liens raisons ou bit flips dans RAM |

<!-- en PDF p.98 -->

| Symbole d'événement | Signification |
| --- | --- |
| Erreur ECRC | Fin de CRC, anomalie du signal |
| Demande non prise en charge | La réception d'un paquet TLP d'un type de requête non pris en charge, éventuellement l'accès au périphérique est refusée |
| Complète Avorter | L'appareil reçoit une demande du CR, mais rencontre une erreur interne, nécessitant la résiliation de la demande d'accès. |
| Délai d'achèvement | Lecture des ressources périphériques, temps de retour du PDT |
| État du signal commun à l'événement | Lecture du mode PM du contrôleur actuel |

<!-- en PDF p.99 -->

### 14.3 Tableau de comparaison de la configuration d'injection d'erreur {#143-error-injection-configuration-comparison-table}

<!-- en PDF p.99 -->

| Numéro de groupe einj_number | Description du groupe | Type d'erreur error_type | Signification d'une erreur |
| --- | --- | --- | --- |
| 0 | Erreur CRC | 0x0 | Paquet d'erreur TLP LCRC |
| 0 | Erreur CRC | 0x1 | 16b CRC de ACK/NAK DLLP Error Packet |
| 0 | Erreur CRC | 0x2 | 16b CRC de Update-FC DLLP Error Packet |
| 0 | Erreur CRC | 0x3 | Paquet d'erreur ECRC TLP |
| 0 | Erreur CRC | 0x4 | Paquet d'erreur TLP FCCR (128b/130bit encodage) |
| 0 | Erreur CRC | 0x5 | Erreur de polarité TSOS (128b/130bit encodage) |
| 0 | Erreur CRC | 0x6 | Erreur de polarité TX SKPOS (128b/130bit encodage) |
| 0 | Erreur CRC | 0x8 | Packet d'erreur RX LCRC |
| 0 | Erreur CRC | 0xb | Packet d'erreur RX ECRC |
| 1 | Erreur de séquence du paquet | 0x0 | Erreur TLP SEQ# |
| 1 | Erreur de séquence du paquet | 0x1 | Erreur DLLP SEQ# ACK_NAK_DLLP |
| 2 | Erreur DLLP | 0x0 | Transmission par blocs de l'emballage DLLP ACK/NAK[1] |
| 2 | Erreur DLLP | 0x1 | Transmission par blocs de la mise à jour FC DLLP Packet[1] |
| 2 | Erreur DLLP | 0x2 | Toujours envoyer NAK DLLP Packet[1] |
| 3 | Erreur de symbole | 0x0 | En-tête de synchronisation inversée (128bit/130bit encodage) |
| 3 | Erreur de symbole | 0x1 | Erreur de réglage de la commande TS1 |
| 3 | Erreur de symbole | 0x2 | Erreur de réglage de la commande TS2 |
| 3 | Erreur de symbole | 0x3 | Erreur de réglage de l'ordre FTS |
| 3 | Erreur de symbole | 0x4 | Erreur de réglage de l'ordre de l'aide électronique |

<!-- en PDF p.100 -->

| Numéro de groupe einj_number | Description du groupe | Type d'erreur error_type | Signification d'une erreur |
| --- | --- | --- | --- |
| 3 | Erreur de symbole | 0x5 | Erreur de symbole END/EDB |
| 3 | Erreur de symbole | 0x6 | Erreur de symbole STP/SDP |
| 3 | Erreur de symbole | 0x7 | Erreur de réglage de la commande SKP |
| 4 | Erreur FC de contrôle de débit | 0x0 | En-tête de PLT affiché |
| 4 | Erreur FC de contrôle de débit | 0x1 | Crédit en-tête de PLT non posté |
| 4 | Erreur FC de contrôle de débit | 0x2 | En-tête de la PDT |
| 4 | Erreur FC de contrôle de débit | 0x4 | Crédit de données TLP affiché |
| 4 | Erreur FC de contrôle de débit | 0x5 | Crédit de données TLP non posté |
| 4 | Erreur FC de contrôle de débit | 0x6 | Crédit de données TLP pour l'achèvement |
| 5 | Erreur spéciale de PLT | 0x0 | Traiter ACK DLLP comme NAK DLLP pour générer des paquets TLP duplicata |
| 5 | Erreur spéciale de PLT | 0x1 | Créer des paquets TLP non valides, des paquets originaux envoyés pour réessayer le processus |
| 6 | En-tête de paquet Vérifier l'erreur | 0x0 | Génère l'erreur d'en-tête TLP |
| 6 | En-tête de paquet Vérifier l'erreur | 0x1 | Générer une erreur dans le premier ensemble de quatre mots-clés dans le préfixe TLP |
| 6 | En-tête de paquet Vérifier l'erreur | 0x2 | Erreur dans le deuxième jeu de mots-clés dans le préfixe TLP |

<!-- en PDF p.100 -->

[1] Ne s'arrête pas en comptant à zéro, la commande manuelle est nécessaire pour s'arrêter.

<!-- en PDF p.101 -->

### 14.4 Tableau de valeurs préréglées PCIe TX {#144-pcie-tx-emphasis-preset-value-table}

<!-- en PDF p.101 -->

| Numéro de préréglage | Présoudre(dB) | Dé-accentuation(dB) |
| --- | --- | --- |
| P0 | 0 | -6.0 ± 1.5 dB |
| P1 | 0 | -3.5 ± 1 dB |
| P2 | 0 | -4.4 ± 1.5 dB |
| P3 | 0 | -2.5 ± 1 dB |
| P4 | 0 | 0 |
| P5 | 1.9 ± 1 dB | 0 |
| P6 | 2.5 ± 1 dB | 0 |
| P7 | 3.5 ± 1 dB | -6.0 ± 1.5 dB |
| P8 | 3.5 ± 1 dB | -3.5 ± 1 dB |
| P9 | 3.5 ± 1 dB | 0 |
| P10 | 0 | x |

<!-- en PDF p.101 -->

### 14.5 Adresse de l'acquisition des ressources de développement {#145-development-resource-acquisition-address}

<!-- en PDF p.101 -->

Après avoir obtenu les autorisations Redmine, vous pouvez accéder directement à https://redmine.rock-chips.com/documents/107 pour obtenir les différents matériaux mentionnés plus haut.

<!-- en PDF p.101 -->

### 14.6 Explication détaillée de la configuration de l'espace d'adresse PCIe {#146-detailed-explanation-of-pcie-address-space-configuration}

<!-- en PDF p.101 -->

Pour la configuration détaillée de l'espace d'adresse PCIe dans DTS, veuillez consulter le lien suivant pour interprétation ou modification : https://elinux.org/Device_Tree_Usage#PCI_Host_Bridge

<!-- en PDF p.101 -->

### 14,7 M.2 Matériel d'interface {#147-m2-interface-hardware}

<!-- en PDF p.101 -->

Les doigts dorés de la clé B+M peuvent utiliser la fente de la carte d'adaptateur Key B ou Key M, et les doigts dorés de la clé A+E peuvent utiliser la fente de la carte d'adaptateur Key A ou Key E. Pour d'autres types de cartes d'adaptateur doré, veuillez sélectionner strictement la fente correspondante de la carte d'adaptateur selon l'interface.

<!-- en PDF p.102 -->

![Chiffre original en anglais — 102](/docs/rockchip-pcie/assets/en-p102-figure-01.webp)

* Figure originale anglaise — 102*

<!-- en PDF p.102 -->

### 14.8 Calendrier configurable au niveau de la carte {#148-board-level-configurable-timing}

<!-- en PDF p.102 -->

![Chiffre original en anglais — 102](/docs/rockchip-pcie/assets/en-p102-figure-02.webp)

* Figure originale anglaise — 102*

<!-- en PDF p.103 -->

| Temps réglable | Icône | Biens DTS | Description (phase de noyau de Linux) |
| --- | --- | --- | --- |
| Stable en puissance | t1 | start-up-delay-us | Cette propriété est configurée dans le nœud de puissance référencé par l'alimentation vpcie3v3 du noeud PCIe. |
| Tpvperl | t2 | rocaille, erpès inactif | Cette propriété est configurée dans le nœud PCIe. Si elle n'est pas configurée, elle est par défaut sur 200ms et prend effet au moment du démarrage. |
| Tpvperl | t2 | rocaille,s2r-perst-inactive-ms | Cette propriété est configurée dans le nœud PCIe. Si elle n'est pas configurée, elle est par défaut à la même valeur que rockchip,perst-inactive-ms et prend effet lors de la reprise de l'hibernation. |
| Hors de la poche électrique | t3 | rocaille, attendez-moi pour les liens | Cette propriété est configurée dans le nœud PCIe. Si elle n'est pas configurée, elle est par défaut sur 1ms et sert à attendre que le lien soit lancé à chaque fois. |

<!-- en PDF p.103 -->

### 14,9 RK3568 PCIe30PHY SRNS Patch {#149-rk3568-pcie30phy-srns-patch}

<!-- en PDF p.103 -->

```text
diff --git a/drivers/phy/rockchip/phy-rockchip-snps-pcie3.c b/drivers/phy/rockchip/phy-rockchip-snps-pcie3.c
index 2392bcb..fa3244e 100644
--- a/drivers/phy/rockchip/phy-rockchip-snps-pcie3.c
+++ b/drivers/phy/rockchip/phy-rockchip-snps-pcie3.c
@@ -19,12 +19,15 @@
 #include <dt-bindings/phy/phy.h>

 #define GRF_PCIE30PHY_CON4 0x10
+#define GRF_PCIE30PHY_CON5 0x14
 #define GRF_PCIE30PHY_CON6 0x18

@@ -97,6 +100,17 @@
                 (0x1 << 15) | (0x1 << 31));
    }

+
+   /* rx0_cmn_refclk_mode disabled */
+   regmap_write(priv->phy_grf, GRF_PCIE30PHY_CON5, (0x0) | (0x1 << 25));
+   /* rx1_cmn_refclk_mode disabled */
+   regmap_write(priv->phy_grf, GRF_PCIE30PHY_CON6, (0x0) | (0x1 << 25));
+
    regmap_write(priv->phy_grf, GRF_PCIE30PHY_CON4,
             (0x0 << 14) | (0x1 << (14 + 16))); //sdram_ld_done
    regmap_write(priv->phy_grf, GRF_PCIE30PHY_CON4,
```

{% endraw %}
