---
title: 'Domaine IO Rockchip : mappage d''alimentation, registres de tension et débogage DTS'
description: Guide complet du domaine IO avec cartographie de l'alimentation, GRF/PMUGRF, régulateurs fixes et contrôles de tension RK3399.
translation_key: 072-rockchip-io-domain
slug: 072-rockchip-io-domain
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: power
products: []
tags:
- ArmSoM
- Rockchip
- Domaine IO
keywords: Domaine io ArmSoM Rockchip rockchip
excerpt: Guide complet du domaine IO avec cartographie de l'alimentation, GRF/PMUGRF, régulateurs fixes et contrôles de tension RK3399.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Domaine IO Rockchip : mappage d'alimentation, registres de tension et débogage DTS

## Applicabilité d’ArmSoM et portée de la source {#armsom-applicability-and-source-scope}

Plateforme de référence pour l'adaptation des systèmes ArmSoM, basée sur CN V1.0.1 ; pas de FR PDF. Aucune combinaison de carte, SDK/BSP, noyau ou câblage n'a été validée matériellement ici. La portée des sources ci-dessous ne prétend pas que chaque carte ou noyau ArmSoM prend en charge ces fonctionnalités. Vérifiez le SoC exact, le schéma de la carte, le SDK/BSP, le pilote du noyau et le pinmux. Les commandes, correctifs, journaux et mesures sont des exemples de sources, et non des résultats de tests ArmSoM.

Aucun PDF en anglais n'a été fourni. Anglais/Russe traduisent entièrement la source chinoise et utilisent ses figures chinoises originales, avec des légendes localisées.

| SoC source | Portée du noyau source |
| --- | --- |
| RK3188 | 4.4 |
| RK3288 | 4.4 |
| RK3036 | 4.4 |
| RK312x | 4.4 |
| RK322x | 4.4 |
| RK3368 | 3.10 |
| RK3368 | 4.4 |
| RK3366 | 4.4 |
| RK3399 | 4.4 |
| RV1108 | 3.10 |
| RV1108 | 4.4 |
| RK3228H | 3.10 |
| RK3328 | 4.4 |
| RK3326/PX30 | 4.4 |
| RK3308 | 4.4 |

Les alimentations IO peuvent utiliser 1,8 V, 3,3 V, 2,5 V ou 5,0 V ; certaines E/S prennent en charge plusieurs niveaux. Le domaine IO configure les registres du domaine de tension en fonction de la plage de tension matérielle réelle. Des réglages incorrects empêchent le fonctionnement normal. Le tableau source suivant répertorie les puces nécessitant une configuration ; il ne s'agit pas d'une garantie de tolérance de tension pour aucune broche.

[Notes éditoriales](/docs/rockchip-io-domain/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source CN PDF p.4, unit 0 -->

## 1. Fichier du pilote et nœuds DTS {#1-driver-file-and-dts-nodes}

<!-- Source CN PDF p.4, unit 1 -->

### 1.1 Fichier du pilote {#11-driver-file}

<!-- Source CN PDF p.4, unit 2 -->

Localisation du pilote : `drivers/power/avs/rockchip-io-domain.c`.

<!-- Source CN PDF p.4, unit 3 -->

### 1.2 Nœuds DTS {#12-dts-nodes}

<!-- Source CN PDF p.4, unit 4 -->

Dans le noyau 3.10, les nœuds DTS sont combinés :

<!-- Source CN PDF p.4, unit 5 -->

```text
io-domains {
    compatible = "rockchip,rk3368-io-voltage-domain";
    rockchip,grf = <&grf>;
    rockchip,pmugrf = <&pmugrf>;
    /*GRF_IO_VSEL*/
    dvp-supply = <&ldo7_reg>; /* DVPIO_VDD */
    wifi-supply = <&ldo7_reg>; /* APIO2_VDD */
    audio-supply = <&dcdc2_reg>; /* APIO3_VDD */
    sdcard-supply = <&ldo1_reg>; /* SDMMC0_VDD */
    gpio30-supply = <&dcdc2_reg>; /* APIO1_VDD */
    gpio1830-supply = <&dcdc2_reg>;/* ADIO4_VDD */
    /*PMU_GRF_IO_VSEL*/
    pmu-supply = <&ldo5_reg>; /* PMUIO_VDD */
    vop-supply = <&ldo5_reg>; /* LCDC_VDD */
};
```

<!-- Source CN PDF p.4, unit 6 -->

Dans le noyau 4.4, les nœuds GRF et PMUGRF DTS sont distincts :

<!-- Source CN PDF p.4, unit 7 -->

```text
&io_domains {
    status = "okay";
    dvp-supply = <&vcc_18>;
    audio-supply = <&vcc_io>;
    gpio30-supply = <&vcc_io>;
    gpio1830-supply = <&vcc_io>;
    sdcard-supply = <&vccio_sd>;
    wifi-supply = <&vccio_wl>;
};
&pmu_io_domains {
    status = "okay";
    pmu-supply = <&vcc_io>;
    vop-supply = <&vcc_io>;
};
```

<!-- Source CN PDF p.5, unit 8 -->

## 2. Descriptions dans la MRT {#2-descriptions-in-the-trm}

<!-- Source CN PDF p.5, unit 9 -->

Si les registres du domaine io sont difficiles à localiser dans le TRM, recherchez dans les chapitres GRF/PMUGRF `vsel`, `VSEL` ou `volsel`. Le domaine io s'enregistre dans le contrôle PMUGRF PMU IO.

<!-- Source CN PDF p.5, unit 10 -->

Deux plages de tension configurables sont décrites : 1,8 V et 3,3 V.

<!-- Source CN PDF p.5, unit 11 -->

Une valeur de registre de 1 correspond généralement à 1,62 V – 1,98 V, avec une tension typique de 1,8 V.

<!-- Source CN PDF p.5, unit 12 -->

Une valeur de registre de 0 correspond généralement à 3,00 V – 3,60 V, avec une tension typique de 3,3 V.

<!-- Source CN PDF p.5, unit 13 -->

Utilisez la fiche technique de la puce réelle pour connaître les limites de tension exactes.

<!-- Source CN PDF p.5, unit 14 -->

## 3. Flux de logiciels du pilote {#3-driver-software-flow}

<!-- Source CN PDF p.5, unit 15 -->

Le flux de pilotes `rockchip-io-domain.c` comprend deux parties principales :

<!-- Source CN PDF p.5, unit 16 -->

### 3.1 Initialisation {#31-initialization}

<!-- Source CN PDF p.5, unit 17 -->

En sonde, le driver utilise le nom de la fourniture pour obtenir le régulateur défini sous le nom de la fourniture correspondant dans DTS. Il configure ensuite le registre io-domain à partir de la tension du régulateur : le bit est mis à 1 pour la gamme 1,8v et à 0 pour la gamme 3,3v.

<!-- Source CN PDF p.6, unit 18 -->

![Figure technique — 072, source CN PDF p.6, cn-p06-initialisation-flow.png](/assets/localized/figures/en/698df68ba451aabc04bd.webp)

*Figure technique — 072, source CN PDF p.6, cn-p06-initialization-flow.png.*

Flow: start → match Supply_Name → obtenir régulateur? Si non, jetez; si oui, configurez io-domaine. Continuez? Si oui, traitez la prochaine alimentation; si non, terminez.

<!-- Source CN PDF p.6, unit 25 -->

### 3.2 Configuration dynamique {#32-dynamic-configuration}

<!-- Source CN PDF p.6, unit 26 -->

Lors de l'initialisation, le pilote se lie au régulateur et enregistre un notificateur. Chaque fois que la tension de ce régulateur change, le notificateur demande au pilote du domaine io de mettre à jour le registre concerné, permettant ainsi une configuration dynamique du domaine de tension.

<!-- Source CN PDF p.6, unit 27 -->

## 4. Configuration du domaine {#4-configuring-io-domain}

<!-- Source CN PDF p.6, unit 28 -->

Tous les domaines d'alimentation IO ne nécessitent pas de configuration : certains ont des tensions fixes. Les trois étapes suivantes décrivent la configuration logicielle de io-domain.

<!-- Source CN PDF p.7, unit 29 -->

### 4.1 Trouvez le nom de l'approvisionnement dans rockchip-io-domain.txt {#41-find-the-supply-name-in-rockchip-io-domaintxt}

<!-- Source CN PDF p.7, unit 30 -->

Les domaines d'alimentation IO nécessitant une configuration DTS sont décrits dans `Documentation/devicetree/bindings/power/rockchip-io-domain.txt` dans l'arborescence du noyau Linux. Un domaine peut avoir des noms différents dans le TRM et le schéma matériel ; ce document contraignant cartographie ces noms.

<!-- Source CN PDF p.7, unit 31 -->

Pour RK3399, le texte source liste bt565, audio, sdmmc, gpio1830 et pmu1830 dans PMUGRF. L'extrait de liaison ci-dessous utilise `bt656-supply`, pas bt565; cette divergence de source est conservée. La phrase «L'approvisionnement connecté à ***_VDD=» identifie le rail schématique correspondant.

<!-- Source CN PDF p.7, unit 32 -->

Fournitures possibles pour le rk3399 :

<!-- Source CN PDF p.7, unit 33 -->

`bt656-supply`: l'alimentation connectée à APIO2_VDD.

<!-- Source CN PDF p.7, unit 34 -->

`audio-supply`: l'alimentation connectée à APIO5_VDD.

<!-- Source CN PDF p.7, unit 35 -->

`sdmmc-supply`: l'alimentation connectée à SDMMC0_VDD.

<!-- Source CN PDF p.7, unit 36 -->

`gpio1830-supply`: l'alimentation connectée à APIO4_VDD.

<!-- Source CN PDF p.7, unit 37 -->

Fournitures possibles pour les domaines pmu rk3399 :

<!-- Source CN PDF p.7, unit 38 -->

`pmu1830-supply`: l'alimentation connectée à PMUIO2_VDD.

<!-- Source CN PDF p.7, unit 39 -->

### 4.2 Trouver la tension de domaine réelle dans le schéma {#42-find-the-actual-domain-voltage-in-the-schematic}

<!-- Source CN PDF p.7, unit 40 -->

En utilisant le domaine schématique et bt656 de RK3399-EVB comme exemple, les cartes de liaison bt656 à APIO2_VDD. Le traçage APIO2_VDD dans le schéma montre qu'il est fourni par VCC1V8_DVP de RK808.

<!-- Source CN PDF p.7, unit 41 -->

![Figure technique — 072, source CN PDF p.7, cn-p07-figure1.png](/docs/rockchip-io-domain/assets/cn-p07-figure1.webp)

*Figure technique — 072, source CN PDF p.7, cn-p07-figure1.png.*

<!-- Source CN PDF p.8, unit 42 -->

![Figure technique — 072, source CN PDF p.8, cn-p08-figure1.png](/docs/rockchip-io-domain/assets/cn-p08-figure1.webp)

*Figure technique — 072, source CN PDF p.8, cn-p08-figure1.png.*

<!-- Source CN PDF p.8, unit 43 -->

### 4.3 Configurer DTS {#43-configure-dts}

<!-- Source CN PDF p.8, unit 44 -->

Avec le nom de l'approvisionnement et la source physique identifiée, localisez le régulateur `vcc1v8_dvp` dans DTS et ajoutez `bt656-supply = `<&vcc1v8_dvp>`;` dans `rk3399-evb.dtsi`. Configurez d'autres domaines de la même manière.

<!-- Source CN PDF p.8, unit 45 -->

## 5. Les domaines contrôlés par des broches matérielles sont normalement laissés non configurés {#5-domains-controlled-by-hardware-pins-are-normally-left-unconfigured}

<!-- Source CN PDF p.8, unit 46 -->

Certains domaines Rockchip IO sont déjà contrôlés par une broche matérielle. Le noyau DTS ne les configure normalement pas, de sorte que l'état matériel existant est préservé. Flash et eMMC domaines IO sont généralement contrôlés de cette façon.

<!-- Source CN PDF p.8, unit 47 -->

Les descriptions du registre TRM identifient les domaines contrôlés par les broches et expliquent comment la tension d'entrée de la broche détermine la configuration du domaine. La configuration via GRF est l'alternative, offrant deux méthodes de contrôle possibles.

<!-- Source CN PDF p.8, unit 48 -->

Par exemple, le schéma RK3368 TRM et RK3368-EVB contiennent les définitions suivantes de la ligne d'enregistrement et de la ligne matérielle.

<!-- Source CN PDF p.8, unit 49 -->

Descriptions du registre TRM :

<!-- Source CN PDF p.8, unit 50 -->

![Figure technique — 072, source CN PDF p.8, cn-p08-figure2.png](/docs/rockchip-io-domain/assets/cn-p08-figure2.webp)

*Figure technique — 072, source CN PDF p.8, cn-p08-figure2.png.*

Transcription modifiable de la figure source visible ; les en-têtes sont éditoriaux, les valeurs des registres sont inchangées.

| Peu | Accès | Réinitialiser | Champ / signification |
| --- | --- | --- | --- |
| 14 | RW | 0x0 | flash_poc_control Flash IO domaine POC sélection de contrôle 0: contrôlé par gpio_0b5 pad 1: contrôlé par bit 2 de IO_VSEL |

<!-- Source CN PDF p.8, unit 51 -->

![Figure technique — 072, source CN PDF p.8, cn-p08-figure3.png](/docs/rockchip-io-domain/assets/cn-p08-figure3.webp)

*Figure technique — 072, source CN PDF p.8, cn-p08-figure3.png.*

Transcription modifiable de la figure source visible ; les en-têtes sont éditoriaux, les valeurs des registres sont inchangées.

| Peu | Accès | Réinitialiser | Champ / signification |
| --- | --- | --- | --- |
| 2 | RW | 0x1 | flash0_v18sel FLASH0 Domaine IO 1.8V sélection de tension 1'b0: 3.3V/2.5V 1'b1: 1.8V |

<!-- Source CN PDF p.8, unit 52 -->

Schéma matériel :

<!-- Source CN PDF p.9, unit 53 -->

![Figure technique — 072, source CN PDF p.9, cn-p09-figure1.png](/docs/rockchip-io-domain/assets/cn-p09-figure1.webp)

*Figure technique — 072, source CN PDF p.9, cn-p09-figure1.png.*

<!-- Source CN PDF p.9, unit 54 -->

![Figure technique — 072, source CN PDF p.9, cn-p09-figure2.png](/docs/rockchip-io-domain/assets/cn-p09-figure2.webp)

*Figure technique — 072, source CN PDF p.9, cn-p09-figure2.png.*

Transcription modifiable de la figure source visible ; les en-têtes sont éditoriaux, les valeurs des registres sont inchangées.

| FLASH_VOL_SEL | Tension FLASH_IO |
| --- | --- |
| 1.8V ou 2.5V ou 3.3V | 1.8V E/S du pilote |
| 0V | 3.3V E/S du pilote |

Le schéma indique également `FLASH_VOLTAGE_SEL=0 FLASH_IO=3.3V` et `FLASH_VOLTAGE_SEL=1 FLASH_IO=1.8V`. Il s'agit d'annotations de circuit source et non de tolérances universelles de broches.

<!-- Source CN PDF p.9, unit 55 -->

## 6. Traitement d'un régulateur manquant de DTS {#6-handling-a-regulator-missing-from-dts}

<!-- Source CN PDF p.9, unit 56 -->

Si le régulateur approprié ne peut pas être trouvé, la conception peut n'utiliser aucun PMIC et connecter à la place une simple alimentation fixe. Ajoutez des définitions de régulateur fixe à DTS. Habituellement, deux régulateurs, 3,3 V et 1,8 V, suffisent.

<!-- Source CN PDF p.9, unit 57 -->

L'exemple suivant est de `rk3229-evb.dts`. Déterminer si le matériel utilisé utilise 1.8v ou 3.3v, puis sélectionner le régulateur correspondant:

<!-- Source CN PDF p.9, unit 58 -->

```text
    regulators {
       compatible = "simple-bus";
       #address-cells = <1>;
       #size-cells = <0>;
       vccio_1v8_reg: regulator@0 {
           compatible = "regulator-fixed";
           regulator-name = "vccio_1v8";
           regulator-min-microvolt = <1800000>;
           regulator-max-microvolt = <1800000>;
           regulator-always-on;
       };
       vccio_3v3_reg: regulator@1 {
           compatible = "regulator-fixed";
           regulator-name = "vccio_3v3";
           regulator-min-microvolt = <3300000>;
           regulator-max-microvolt = <3300000>;
           regulator-always-on;
       };
    };
&io_domains {
    status = "okay";
    vccio1-supply = <&vccio_3v3_reg>;
    vccio2-supply = <&vccio_1v8_reg>;
    vccio4-supply = <&vccio_3v3_reg>;
};
```

<!-- Source CN PDF p.10, unit 60 -->

## 7. Foire aux questions {#7-frequently-asked-questions}

<!-- Source CN PDF p.10, unit 61 -->

### 7.1 Vérifier si le registre de domaine d'un code PIN est correct {#71-check-whether-a-pins-domain-register-is-correct}

<!-- Source CN PDF p.10, unit 62 -->

Une tension inattendue de la broche peut indiquer un problème de configuration du secteur de puissance. Par exemple, sur RK3399 logiciels, GPIO2_B1 est élevé, mais la tension mesurée est fausse. Si le registre lit confirmer le mode GPIO mux et une sortie élevée, io-domaine peut être mal configuré. Vérifiez le registre de domaine en inversant les étapes de configuration décrites ci-dessus.

<!-- Source CN PDF p.10, unit 63 -->

Identifiez d'abord le domaine du schéma ou de la feuille de données. Dans cet exemple RK3399 GPIO2_B1 appartient à APIO2_VDD, connecté à VCC1V8_DVP.

<!-- Source CN PDF p.10, unit 64 -->

![Figure technique — 072, source CN PDF p.10, cn-p10-figure1.png](/docs/rockchip-io-domain/assets/cn-p10-figure1.webp)

*Figure technique — 072, source CN PDF p.10, cn-p10-figure1.png.*

<!-- Source CN PDF p.11, unit 65 -->

![Figure technique — 072, source CN PDF p.11, cn-p11-figure1.png](/docs/rockchip-io-domain/assets/cn-p11-figure1.webp)

*Figure technique — 072, source CN PDF p.11, cn-p11-figure1.png.*

<!-- Source CN PDF p.11, unit 66 -->

Recherchez le nom du logiciel correspondant dans `rockchip-io-domain.txt` ; ici le nom de domaine est `bt656`.

<!-- Source CN PDF p.11, unit 67 -->

![Figure technique — 072, source CN PDF p.11, cn-p11-figure2.png](/docs/rockchip-io-domain/assets/cn-p11-figure2.webp)

*Figure technique — 072, source CN PDF p.11, cn-p11-figure2.png.*

Extrait de liaison copiable de la capture d'écran (la source écrit `gpio1830` sans suffixe `-supply` ni deux-points ; ne le normalisez pas silencieusement) :

```text
Possible supplies for rk3368 pmu-domains:
- pmu-supply:    The supply connected to PMUIO_VDD.
- vop-supply:    The supply connected to LCDC_VDD.

Possible supplies for rk3399:
- bt656-supply:  The supply connected to APIO2_VDD.
- audio-supply:  The supply connected to APIO5_VDD.
- sdmmc-supply:  The supply connected to SDMMC0_VDD.
- gpio1830      The supply connected to APIO4_VDD.

Possible supplies for rk3399 pmu-domains:
- pmu1830-supply:The supply connected to PMUIO2_VDD.
```

RK3368 PMU domaines map pmu/vop à PMUIO_VDD/LCDC_VDD. RK3399 cartes bt656/audio/sdmmc/gpio1830 à APIO2_VDD/APIO5_VDD/SDMMC0_VDD/APIO4_VDD; ses cartes PMU fournissent à PMUIO2_VDD.

<!-- Source CN PDF p.11, unit 68 -->

Localisez le registre dans le TRM et lisez-le avec `io` ou un autre outil approprié; la base est normalement GRF ou PMUGRF. Ici bt656 est bit0 à offset `0xe640`, avec la base GRF `0xff770000`. Exécutez `io -4 0xff77e640` dans le terminal série. Si bit0 est 1, la plage configurée est 1.8v, en accord avec VCC1V8_DVP et l'entrée DTS est correcte. Si bit0 est 0, il sélectionne 3.3v, en contradiction avec VCC1V8_DVP, de sorte que l'entrée est erronée. Ces adresses s'appliquent à l'exemple RK3399 de la source, et non aux tableaux arbitraires.

<!-- Source CN PDF p.11, unit 69 -->

![Figure technique — 072, source CN PDF p.11, cn-p11-figure3.png](/docs/rockchip-io-domain/assets/cn-p11-figure3.webp)

*Figure technique — 072, source CN PDF p.11, cn-p11-figure3.png.*

Transcription modifiable de la figure source visible ; les en-têtes sont éditoriaux, les valeurs des registres sont inchangées.

| Peu | Accès | Réinitialiser | Champ / signification |
| --- | --- | --- | --- |
| 3 | RW | 0x0 | gpio1833_gpio4cd_ms |
| 2 | RW | 0x0 | sdmmc_gpio4b_ms |
| 1 | RW | 0x0 | audio_gpio3d4a_ms |
| 0 | RW | 0x0 | bt656_gpio2ab_ms |

La capture d'écran montre `gpio1833_gpio4cd_ms`, alors que la capture d'écran de liaison utilise `gpio1830` ; conserver les deux orthographes sources et vérifier par rapport au TRM/BSP correspondant.

<!-- Source CN PDF p.12, unit 70 -->

### 7.2 Registres de domaine io incorrects {#72-incorrect-io-domain-registers}

<!-- Source CN PDF p.12, unit 71 -->

Les causes courantes d'une configuration de registre incorrecte incluent :

<!-- Source CN PDF p.12, unit 72 -->

La tension du régulateur configurée est erronée.

<!-- Source CN PDF p.12, unit 73 -->

Le régulateur n'est pas configuré ou n'est pas activé.

<!-- Source CN PDF p.12, unit 74 -->

Le régulateur se charge plus tard que le pilote io-domain, son obtention échoue donc.

{% endraw %}
