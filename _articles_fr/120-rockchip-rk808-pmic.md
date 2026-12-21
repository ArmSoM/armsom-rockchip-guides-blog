---
title: 'Guide complet de la puce à roche RK808 PMIC : broches, séquence, DTS, puissance et débogage'
description: 'Guide complet de la puce à roche RK808 PMIC: Pins, séquence, DTS, puissance et débogage — V1.0.1'
excerpt: 'Guide complet de la puce à roche RK808 PMIC: Pins, séquence, DTS, puissance et débogage — V1.0.1'
translation_key: 120-rockchip-rk808-pmic
slug: 120-rockchip-rk808-pmic
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK808
- PMIC
- DTS
- régulateur
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide complet de la puce à roche RK808 PMIC : broches, séquence, DTS, puissance et débogage

Source chinoise V1.0.1, champ d'application du noyau 3.10 / 4.4 / 4.19. La préface technique introduit les concepts, fonctions, configuration DTS et dépannage du sous-module RK808 ; le corps technique complet est conservé. Pas de PDF en anglais est disponible. Les quatre langues utilisent des chiffres originaux chinois-PDF, certains portant déjà des étiquettes anglaises. Référence de la plate-forme uniquement : vérifier le ArmSoM PICC, SoC, l'arborescence de puissance, les broches, SDK/BSP et le noyau. Pas une revendication de soutien sur chaque ArmSoM board; aucun test matériel n'a été effectué.

> Les écritures en mode tension, pin et registre peuvent être coupées ou endommagées; ce sont des exemples de sources non exécutés. Source `0.737.5`, différences entre les tables tension/séquence, `regulator-ramp-delay` 12500 par rapport à l'exemple 6001, et les quatre fonctions par rapport au nombre réel de listes sont conservées sans que l'on puisse deviner les corrections. Vérifier la valeur par défaut de pin-table active-high INT par rapport à active-faible prose, VCC11 dans la ligne VCC10, OSC32KOUT de type I et description VCCA incomplète par rapport à la feuille de données. LDO7 valeur de séquence 1.8/OFF omet V dans la source.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel)

## 1. Les bases {#1-basics}

### 1.1 Aperçu {#11-overview}

RK808 est un PCMI haute performance intégrant 4 DCDC à courant élevé, 8 LDO, 2 sorties SWITCH, 1 RTC et séquençage réglable. Les rails de puissance du système sont généralement divisés en types DCDC et LDO. Leurs caractéristiques générales suivent; consulter d'autres références pour plus de détails.

1. DCDC : efficace à une grande différence de tension entrée/sortie, mais avec un ondulateur et un coût relativement élevés; donc utilisé pour les grosses chutes de tension et les charges de courant élevées. Deux modes communs sont PWM, avec une bonne réponse ondulatoire/transitoire mais une efficacité plus faible, et PFM, avec une efficacité plus élevée mais une capacité de charge plus faible.

2. LDO : faible efficacité à une grande différence de tension d'entrée/sortie, mais peu coûteuse. Optimisez le système pour améliorer l'efficacité de conversion : pour une sortie 1.1V LDO, son entrée peut être fournie par le DCDC VCCIO_3.3V. Lorsque le circuit le permet, connectez l'entrée LDO à une sortie DCDC, en tenant compte du séquençage de la puissance.

### 1.2 Fonctions {#12-functions}

Du point de vue utilisateur, les fonctions RK808 sont décrites comme quatre parties :

1. régulateur: contrôle l'état des fournitures individuelles DCDC et LDO.

2. rtc: fournit l'horlogerie, le timing et les fonctions connexes.

3. clk: deux sorties d'horloges 32.768KHZ; l'une est toujours allumée et ne peut pas être contrôlée, tandis que l'autre est contrôlée par un logiciel.

### 1.3 Fonctions de broche {#13-pin-functions}

![Original chinois PDF · p5](/docs/rockchip-rk808-pmic/assets/cn-p005-figure-01.webp)

* Original chinois PDF · p5*

Faites une attention particulière aux épingles SLEEP et INT dans les descriptions suivantes.

![Original chinois PDF · p6](/docs/rockchip-rk808-pmic/assets/cn-p006-figure-01.webp)

* Original chinois PDF · p6*

![Original chinois PDF · p7](/docs/rockchip-rk808-pmic/assets/cn-p007-figure-01.webp)

* Original chinois en PDF · p7*

![Original chinois PDF · p8](/docs/rockchip-rk808-pmic/assets/cn-p008-figure-01.webp)

* Original chinois en PDF · p8*

![Original en PDF chinois · p9](/docs/rockchip-rk808-pmic/assets/cn-p009-figure-01.webp)

* Original chinois en PDF · p9*

transcription modifiable des tableaux originaux ci-dessus.

| Pas de broche. | Nom | Fournitures | Bloc fonctionnel | Tapez | I/O | Descriptif | PU/PD |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 9 | VCCRTC | VCCRTC/AGND | RTC | Puissance | O | Alimentation en courant du CCF | NO |
| 65 | OSC32KIN | VCCRTC/DGND | RTC | Analogique | I | Entrée d'oscillateur cristal 32KHz | NO |
| 66 | OSC32KOUT | VCCRTC/DGND | RTC | Analogique | I | Sortie de l'oscillateur cristal 32KHz | NO |
| 68 | CLK32KOUT1 | VCCRTC/DGND | RTC | Numérique | O | Sortie de l'horloge 32KHz 1, égout ouvert, toujours sur | NO |
| 67 | CLK32KOUT2 | VCCRTC/DGND | RTC | Numérique | O | 32KHz sortie horloge 2, égout ouvert | PD |
| 37 | VREF | VCCA/REFGND | REFERENCE | Analogique | O | Tension de bande | PD |
| 64 | VREFGND | REFGND | REFERENCE | Analogique | Gnd | Base de référence | NO |
| 36 | VCCA | VCCA/GNDA | Puissance analogique | Puissance | I | Alimentation électrique pour (source incomplète) | NO |
| 6 | VPPOTP | VPPOTP/GNDA | Puissance analogique | Puissance | I | Alimentation électrique de l'OTP | NO |
| 45 | VCC1 | VCC1/GND1 | BUCK1 | Puissance | I/O | Alimentation en BUCK1 DC-DC | NO |
| 44 | VCC1 | VCC1/GND1 | BUCK1 | Puissance | I/O | Alimentation en BUCK1 DC-DC | NO |
| 43 | SW1 | VCC1/GND1 | BUCK1 | Puissance | I/O | Sortie du commutateur à courant continu BUCK1 | PD |
| 42 | SW1 | VCC1/GND1 | BUCK1 | Puissance | I/O | Sortie du commutateur à courant continu BUCK1 | PD |
| 41 | GND1 | VCC1/GND1 | BUCK1 | Puissance | Gnd | Sol | NO |
| 40 | GND1 | VCC1/GND1 | BUCK1 | Puissance | Gnd | Sol | NO |
| 39 | VFB1 | VCC1/REFGND | BUCK1 | Analogique | I | Tension de retour de sortie du commutateur DC-DC BUCK1 | PD |
| 23 | VCC2 | VCC2/GND2 | BUCK2 | Puissance | I | Alimentation en BUCK2 DC-DC | NO |
| 24 | VCC2 | VCC2/GND2 | BUCK2 | Puissance | I | Alimentation en BUCK2 DC-DC | NO |
| 25 | SW2 | VCC2/GND2 | BUCK2 | Puissance | I/O | Sortie du commutateur à courant continu BUCK2 | PD |
| 26 | SW2 | VCC2/GND2 | BUCK2 | Puissance | I/O | Sortie du commutateur à courant continu BUCK2 | PD |
| 27 | GND2 | VCC2/GND2 | BUCK2 | Puissance | Gnd | Sol | NO |
| 28 | GND2 | VCC2/GND2 | BUCK2 | Puissance | Gnd | Sol | NO |
| 29 | VFB2 | VCC2/REFGND | BUCK2 | Analogique | I | Tension de retour de sortie du commutateur DC-DC BUCK2 | PD |
| 59 | VCC3 | VCC3/GND3 | BUCK3 | Puissance | I | Alimentation en BUCK3 DC-DC | NO |
| 58 | SW3 | VCC3/GND3 | BUCK3 | Puissance | I/O | Sortie du commutateur à courant continu BUCK3 | PD |
| 57 | GND3 | VCC3/GND3 | BUCK3 | Puissance | Gnd | Sol | NO |
| 56 | VFB3 | VCC3/REFGND | BUCK3 | Analogique | I | Tension de retour de sortie du commutateur DC-DC BUCK3 | PD |
| 60 | VCC4 | VCC4/GND4 | BUCK4 | Puissance | I | Alimentation en BUCK4 DC-DC | NO |
| 61 | SW4 | VCC4/GND4 | BUCK4 | Puissance | I/O | Sortie du commutateur à courant continu BUCK4 | PD |
| 62 | GND4 | VCC4/GND4 | BUCK4 | Puissance | Gnd | Sol | NO |
| 63 | VFB4 | VCC4/REFGND | BUCK4 | Analogique | I | Tension de retour de sortie du commutateur DC-DC BUCK4 | PD |
| 47 | NC |  |  |  |  |  |  |
| 46 | GND5 | VCCA/GND5 | LDO1–8, SWITCH1,2 | Puissance | Gnd | Sol | NO |
| 48 | NC |  |  |  |  |  |  |
| 32 | VCC6 | VCC6/AGND | LDO1–8, SWITCH1,2 | Puissance | I | Alimentation en LDO1, LDO2 | NO |
| 4 | VCC7 | VCC7/AGND | LDO1–8, SWITCH1,2 | Puissance | I | Alimentation en LDO3, LDO7 | NO |
| 8 | VCC8 | VCC8/AGND | LDO1–8, SWITCH1,2 | Puissance | I | Alimentation en SWITCH1 | NO |
| 13 | VCC9 | VCC9/AGND | LDO1–8, SWITCH1,2 | Puissance | I | Alimentation en LDO4, LDO5 | NO |
| 1 | VCC10 | VCC11/AGND | LDO1–8, SWITCH1,2 | Puissance | I | Alimentation en LDO6 | NO |
| 16 | VCC11 | VCC11/AGND | LDO1–8, SWITCH1,2 | Puissance | I | Alimentation en LDO8 | NO |
| 10 | VCC12 | VCC12/AGND | LDO1–8, SWITCH1,2 | Puissance | I | Alimentation en SWITCH2 | NO |
| 31 | VLDO1 | VCC7/AGND | LDO1–8, SWITCH1,2 | Puissance | O | Sortie du régulateur LDO1 | PD |
| 33 | VLDO2 | VCC7/AGND | LDO1–8, SWITCH1,2 | Puissance | O | Sortie du régulateur LDO2 | PD |
| 3 | VLDO3 | VCC8/AGND | LDO1–8, SWITCH1,2 | Puissance | O | Sortie du régulateur LDO3 | PD |
| 12 | VLDO4 | VCC9/AGND | LDO1–8, SWITCH1,2 | Puissance | O | Sortie du régulateur LDO4 | PD |
| 14 | VLDO5 | VCC10/AGND | LDO1–8, SWITCH1,2 | Puissance | O | Sortie du régulateur LDO5 | PD |
| 2 | VLDO6 | VCC9/AGND | LDO1–8, SWITCH1,2 | Puissance | O | Sortie du régulateur LDO6 | PD |
| 5 | VLDO7 | VCC11/AGND | LDO1–8, SWITCH1,2 | Puissance | O | Sortie du régulateur LDO7 | PD |
| 15 | VLDO8 | VCC11/AGND | LDO1–8, SWITCH1,2 | Puissance | O | Sortie du régulateur LDO8 | PD |
| 7 | VSWOUT1 | VCC8/AGND | LDO1–8, SWITCH1,2 | Puissance | O | Sortie SWITCH1 | PD |
| 11 | VSWOUT2 | VCC12/AGND | LDO1–8, SWITCH1,2 | Puissance | O | Sortie SWITCH2 | PD |
| 30 | AGND | POUVOIR PAD | Sol analogique | Puissance | Gnd | Sol analogique | NO |
| 35 | VLDOA | POUVOIR PAD | LDOA | Puissance | I/O | Fourniture pour circuit analogique interne | NO |
| 38 | DGND | POUVOIR PAD | Base numérique | Puissance | Gnd | Base numérique | NO |
| 17 | VDDIO | VDDIO/DGND | IO | Puissance | I/O | Fourniture d'E/S numérique | NO |
| 50 | SLEEP | VDDIO/DGND | IO | Numérique | I | Signal de contrôle de transition actif/sommeil | NO |
| 20 | NRESPWRON | VDDIO/DGND | IO | Numérique | I/O | Réinitialisation de l'arrêt d'alimentation pour la réinitialisation du noyau numérique AP / externe (à l'exclusion du CCF) | PD en état d'arrêt |
| 49 | INT | VDDIO/DGND | IO | Numérique | O | Drapeau d'interruption; polarité programmable par I2C, actif par défaut haut | PU/PD programmable |
| 51 | PWRON | VCCRTC/DGND | IO | Numérique | I | Commande externe de déclenchement (bouton ON) | NO |
| 18 | SDA | VDDIO/DGND | IO | Numérique | I/O | Signal de données I2C | NO |
| 19 | SCL | VDDIO/DGND | IO | Numérique | I/O | Signal d'horloge I2C | NO |
| 52 | BOOT0 | VCCRTC/DGND | IO | Numérique | I | Sélection de la séquence d'alimentation | NO |
| 53 | BOOT1 | VCCRTC/DGND | IO | Numérique | I | Sélection de la séquence d'alimentation | NO |
| 55 | EXT_EN | VCCRTC/DGND | IO | Numérique | O | Sortie active pour l'application externe BUCK dans une application à deux piles | PD |
| 22 | DVS1 | VDDIO/DGND | IO | Numérique | I | BUCK1 DVS/transition à tension normale; polarité programmable I2C, haute activité par défaut | NO |
| 21 | DVS2 | VDDIO/DGND | IO | Numérique | I | BUCK2 DVS/transition à tension normale; polarité programmable I2C, haute activité par défaut | NO |
| 54 | DVSOK | VDDIO/DGND | IO | Numérique | O | BUCK1/BUCK2 Power-Bood Drapeau après réglage de tension dynamique | PD |
| 34 | VDC | VDC/AGND | IO | Numérique | I | Entrée de détection adaptateur-tension | NO |

### 1.4 Concepts importants {#14-important-concepts}

Adresse I2C : adresse esclave 7 bits `0x1b`. Le PICM a trois modes d'exploitation.

1. Mode normal PMIC: pendant le fonctionnement normal du système, le mode normal du PMIC et le pmic_sleep sont bas.

2. Mode de sommeil PMIC : le PMIC entre dans le sommeil pour réduire sa consommation lorsque le système suspend. Habituellement, certaines sorties sont réduites ou désactivées, configurables pour le produit. Raising pmic_sleep pendant la veille entre dans le sommeil; quand le SoC se réveille, pmic_sleep retourne bas et le PMIC sort du sommeil.

3. Mode d'arrêt du circuit PMIC : pendant l'arrêt du système, le circuit d'arrêt du circuit PMIC active l'ensemble du système. L'AP configure pmic_sleep pour l'arrêt sur I2C, puis élève pmic_sleep pour entrer dans l'arrêt.

Pin pmic_sleep :

Normalement bas, garder le CMI en mode normal; le lever passe au sommeil ou à l'arrêt.

**pmic_int:** normalement élevé; une interruption la conduit bas, et reste basse jusqu'à ce que l'interruption soit gérée.

**pmic_pwron:** connecter la clé d'alimentation matérielle à cette broche; le pilote détecte la presse/libérer à travers elle.

** Modes DCDC :** outre PWM (force PWM) et PFM, AUTO bascule dynamiquement entre PWM et PFM. Le PMIC prend en charge PWM et AUTO PWM/PFM. AUTO a une efficacité plus élevée mais une réponse moins ondulante/transiente. Pour la stabilité, utiliser PWM pendant le fonctionnement et passer à AUTO PWM/PFM pendant la suspension.

** tension DCDC3 :** ce rail spécial ne peut pas changer de tension à travers les registres ; les résistances de diviseur externe le règlent. Changez le matériel externe pour changer la tension. Les conceptions de puces de roche l'utilisent généralement pour VCC_DDR.

**Plages de réglage de tension de courant de DCDC et de LDO:**

1. Plages de tension continues en DCDC:

| Plage de tension (V) | Étape (mV) | Paramètres de tension (V) |
| --- | --- | --- |
| 0.7125 ~ 1.45 | 12.5 | 0.7125、0.725、0.737.5、 ......、1.45 |
| 1.8 ~ 3.3 | 100 | 1.8、1.9、2.0、2.2....、3.3 |

2. Tensions continues de DL:

| Plage de tension (V) | Étape (mV) | Paramètres de tension (V) |
| --- | --- | --- |
| 0.8 ~ 3.4 | 100 | 0.8、0.9、1.0、1.1、1.2、 ...... 3.4 |

### 1.5 Conditions et séquence de mise en marche {#15-power-on-conditions-and-sequence}

1. Conditions de mise en marche: l'une des puissances suivantes sur le PICI:

- Les transitions de la PE de bas à haut.
- La EN reste élevée et une interruption d'alarme du CCF se produit.
- La EN reste élevée et la touche PWRON est pressée.

2. Séquence de mise en marche : Les plateformes SoC peuvent nécessiter différentes séquences de rail. Les séquences actuelles sont indiquées ci-dessous ; consultez la dernière fiche technique applicable pour connaître les détails.

![Original chinois PDF · p11](/docs/rockchip-rk808-pmic/assets/cn-p011-figure-01.webp)

* Original chinois PDF · p11*


Table de séquence transcrite à partir de l'image originale; les blancs, x, OTP et ON/OFF sont conservés.

| Chemin de fer | 00 Séquence | 00 Tension par défaut | Séquence 01 | 01 Tension par défaut | 10 Séquence | 10 Tension par défaut | 11 Séquence | 11 Tension par défaut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BUCK1 | 4 | 1.1V/ON | 4 | 1.2V/ON | 4 | 1.0V/ON | OTP | OTP |
| BUCK2 | 5 | 1.1V/ON | 5 | 1.2V/ON | 4 | 1.0V/ON | OTP | OTP |
| BUCK3 | 2 | 1.2V/ON | 2 | 1.2V/ON | 3 | 1.2V/ON | OTP | OTP |
| BUCK4 | 1 | 3.0V/ON | 1 | 3.0V/ON | 1 | 3.0V/ON | OTP | OTP |
| LDO1 |  | 3.3V/OFF |  | 3.3V/OFF | 1 | 3.3V/ON | OTP | OTP |
| LDO2 |  | 3.3V/OFF | 2 | 3.3V/ON |  | 3.3V/OFF | OTP | OTP |
| LDO3 | 3 | 1.1V/ON | 3 | 1.2V/ON | 2 | 1.0V/ON | OTP | OTP |
| LDO4 | 3 | 2.5V/ON |  | 2.5V/OFF | 2 | 1.8V/ON | OTP | OTP |
| LDO5 |  | 2.8V/OFF |  | 2.8V/OFF |  | 2.8V/OFF | OTP | OTP |
| LDO6 |  | 1.2V/OFF |  | 1.2V/OFF |  | 1.2V/OFF | OTP | OTP |
| LDO7 |  | 1.8/OFF |  | 1.8V/OFF |  | 1.8V/OFF | OTP | OTP |
| LDO8 |  | 3.3V/OFF |  | 1.8V/OFF |  | 3.3V/OFF | OTP | OTP |
| SWITCH1 | 1 | 3.0V/ON | 1 | 3.0V/ON | 5 | 3.0V/ON | OTP | OTP |
| SWITCH2 |  | 3.0V/OFF |  | 3.0V/OFF |  | 3.0V/OFF | OTP | OTP |

## 2. Configuration {#2-configuration}

### 2.1 Pilotes et menuconfig {#21-drivers-and-menuconfig}

#### 2.1.1 3.10 kernelConfiguration {#211-310-kernelconfiguration}

Fichiers pilotes RK808 :

```text
drivers/mfd/rk808.c
drivers/mfd/rk808-irq.c
drivers/rtc/rtc-rk808.c
```

Référence fichier DTS RK808:

```text
arch/arm/boot/dts/rk808.dtsi
arch/arm/boot/dts/rk3288-evb-android-rk808-edp.dts
```

Symboles de menuconfig correspondants :

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
```

#### 2.1.2 4.4 kernelConfiguration {#212-44-kernelconfiguration}

Fichiers pilotes RK808 :

```text
drivers/mfd/rk808.c
drivers/rtc/rtc-rk808.c
drivers/regulator/rk808-regulator.c
drivers/clk/clk-rk808.c
```

Référence fichier DTS RK808:

```text
arch/arm64/boot/dts/rockchip/rk3399-evb-rev3.dtsi
```

Symboles de menuconfig correspondants :

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_REGULATOR_RK808
CONFIG_COMMON_CLK_RK808
```

#### 2.1.3 4.19 kernelConfiguration {#213-419-kernelconfiguration}

Fichiers pilotes RK808 :

```text
drivers/mfd/rk808.c
drivers/rtc/rtc-rk808.c
drivers/regulator/rk808-regulator.c     // 跟4.4内核不同
drivers/clk/clk-rk808.c
```

Symboles de menuconfig correspondants :

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_REGULATOR_RK808
CONFIG_COMMON_CLK_RK808
```

### 2.2 Configuration des DTS {#22-dts-configuration}

#### 2.2.1 3.10 configuration du noyau DTS {#221-310-kernel-dts-configuration}

La configuration DTS se compose de pièces d'attache I2C, de propriétés principales, de régulateur, de rtc et de sections de coupure.

```text
&i2c1 {
    rk808: rk808@1b {
        reg = <0x1b>;
        status = "okay";
    };
};

/include/ "rk808.dtsi"
&rk808 {
    gpios = <&gpio0 GPIO_A4 GPIO_ACTIVE_HIGH>,
            <&gpio0 GPIO_B3 GPIO_ACTIVE_LOW>;
    rk808,system-power-controller;

    rtc {
        status = "disabled";
    };

    regulators {
        rk808_dcdc1_reg: regulator@0 {
            regulator-always-on;
            regulator-boot-on;
            regulator-min-microvolt = <750000>;
            regulator-max-microvolt = <1400000>;
            regulator-init-microvolt = <1300000>;
            regulator-name = "vdd_arm";
            regulator-state-mem {
                regulator-off-in-suspend;
            };
        };
        rk808_dcdc2_reg: regulator@1 {
                    .............
        };
        rk808_dcdc3_reg: regulator@2 {
                    .............
        };
        .................................
    };
};
```

1. Pièce jointe I2C : placez le nœud RK808 complet sous le noeud i2c approprié et définissez `status = "okay";`.

2. Propriétés principales — ne modifiez pas les éléments suivants:

`rk808,system-power-controller`: déclare que RK808 gère l'alimentation du système.

Configurable : gpios spécifie pmic_int d'abord et pmic_sleep de seconde.

3. régulateur

- `regulator-name`: Nom de la source; correspond au schéma. regulator_get utilise ce nom.

- `regulator-min-microvolt`: Tension minimale réglable pendant le fonctionnement.

- `regulator-max-microvolt`: Tension maximale réglable pendant le fonctionnement.

- `regulator-initial-mode`: mode DCDC, normalement 1: 1 = force PWM; 2 = auto PWM/PFM.

- `regulator-state-mode`: mode de suspension DCDC, normalement 2: 1 = force PWM; 2 = auto PWM/PFM.

- `regulator-initial-state`: État de suspension; doit être 3.

- `regulator-boot-on` : Activez le rail lors de l'enregistrement du régulateur.

- `regulator-always-on`: Ne pas autoriser l'arrêt du rail pendant l'exploitation et le permettre lors de l'immatriculation.

- `regulator-state-enabled`: Gardez la motorisation pendant la suspension; remplacez par un régulateur-état-désactivé pour la coupure.

- `regulator-state-uv`: Tension de veille lorsque le rail reste alimenté.

Remarques :

Lorsque le régulateur-min-microvolt est égal au régulateur-max-microvolt, le cadre fixe cette tension et permet le rail lors de l'enregistrement, sans intervention de l'utilisateur.

Avec le régulateur-démarrage ou le régulateur-toujours-sur présent, le cadre permet le rail lors de l'enregistrement. Si les tensions minimales et maximales sont égales, il définit cette tension. S'ils diffèrent, le rail reste à la tension de mise en marche du matériel par défaut du PMIC.

4. rtc: si le RTC n'est pas nécessaire (par exemple sur un produit de boîte), ajoutez le nœud ci-dessus et définissez explicitement `status = "disabled"`. Pour activer le RTC, supprimez le noeud complet du RTC ou défini `status = "okay"`.

5. extinction: le pilote RK808 intercepte l'arrêt et écrit sur I2C pour désactiver les sorties PMIC. rk808_shutdown est enregistré comme arrêt de système pour les travaux préparatoires, tels que les tensions d'arrêt d'impression et les interruptions RTC invalidantes.

```text
static void rk808_shutdown(void)
{
    int ret,i,val;
    u16 reg = 0;
    struct rk808 *rk808 = g_rk808;

    printk("%s\n",__func__);
    /***************get dc1\dc2 voltage *********************/
    for(i=0;i<2;i++){
    reg = rk808_reg_read(rk808,rk808_BUCK_SET_VOL_REG(i));
    reg &= BUCK_VOL_MASK;
    val = 712500 + reg * 12500;
    printk("%s,line=%d dc[%d]= %d\n", __func__,__LINE__,(i+1),val);
    }
    /*****************************************************/
    ret = rk808_set_bits(rk808, RK808_INT_STS_MSK_REG1,(0x3<<5),(0x3<<5));
//close rtc int when power off
    ret = rk808_clear_bits(rk808, RK808_RTC_INT_REG,(0x3<<2)); //close rtc int when power off
    mutex_lock(&rk808->io_lock);
    mdelay(100);
}

static struct syscore_ops rk808_syscore_ops = {
    .shutdown = rk808_shutdown,
};
```

rk808_device_shutdown effectue l'écriture réelle de I2C pour désactiver les sorties de PMIC.

```text
static void rk808_device_shutdown(void)
{
    int ret,i;
    u8 reg = 0;
    struct rk808 *rk808 = g_rk808;
    for(i=0;i < 10;i++){
        printk("%s\n",__func__);
        ret = rk808_i2c_read(rk808,RK808_DEVCTRL_REG,1,&reg);
        if(ret < 0)
            continue;
        ret = rk808_i2c_write(rk808, RK808_DEVCTRL_REG, 1,(reg |(0x1 <<3)));
        if (ret < 0) {
            printk("rk808 power off error!\n");
            continue;
        }
    }
    while(1)wfi();
}
EXPORT_SYMBOL_GPL(rk808_device_shutdown);
```

#### 2.2.2 4.4 Configuration du DTS du noyau {#222-44-kernel-dts-configuration}

DTS comprend l'attache i2c, les propriétés principales, rtc, clk et les sections régulateurs.

```text
&i2c1 {
    status = "okay";
    rk808: pmic@1b {
        compatible = "rockchip,rk808";
        reg = <0x1b>;
        interrupt-parent = <&gpio1>;
        interrupts = <21 IRQ_TYPE_LEVEL_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&pmic_int_l &pmic_dvs2>;
        rockchip,system-power-controller;
        wakeup-source;
        #clock-cells = <1>;
        clock-output-names = "rk808-clkout1", "rk808-clkout2";

        vcc1-supply = <&vcc3v3_sys>;
        vcc2-supply = <&vcc3v3_sys>;
        vcc3-supply = <&vcc3v3_sys>;
        vcc4-supply = <&vcc3v3_sys>;
        vcc6-supply = <&vcc3v3_sys>;
        vcc7-supply = <&vcc3v3_sys>;
        vcc8-supply = <&vcc3v3_sys>;
        vcc9-supply = <&vcc3v3_sys>;
        vcc10-supply = <&vcc3v3_sys>;
        vcc11-supply = <&vcc3v3_sys>;
        vcc12-supply = <&vcc3v3_sys>;
        vddio-supply = <&vcc1v8_pmu>;

        regulators {
            vdd_log: DCDC_REG1 {
                regulator-always-on;
                regulator-boot-on;
                regulator-min-microvolt = <750000>;
                regulator-max-microvolt = <1350000>;
                regulator-ramp-delay = <6001>;
                regulator-name = "vdd_log";
                regulator-state-mem {
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <900000>;
                };
            };
            vdd_cpu_l: DCDC_REG2 {
                regulator-always-on;
                regulator-boot-on;
                regulator-min-microvolt = <750000>;
                regulator-max-microvolt = <1350000>;
                regulator-ramp-delay = <6001>;
                regulator-name = "vdd_cpu_l";
                regulator-state-mem {
                    regulator-off-in-suspend;
                };
            };
            vcc_ddr: DCDC_REG3 {
                .................
            };
            .............................
        };
    };
};
```

1. i2c pièce jointe : placez le nœud RK808 complet sous le noeud i2c correspondant et définissez `status = "okay";`.

2. Propriétés principales

Ne modifiez pas :

```text
compatible = "rockchip,rk808";
reg = <0x1b>;
rockchip,system-power-controller;
wakeup-source;
#clock-cells = <1>;
```

Configurable selon les règles de pinctrl:

- parent-interrompant: contrôleur GPIO possédant pmic_int.
- interruptions: indice de broche et polarité de pmic_int sur ce contrôleur.
- pinctrl-names: ne modifiez pas; fixez comme "default".
- pinctrl-0: référence à la pin pmic_int définie dans pinctrl.

3. rtc : si sélectionné dans menuconfig mais pas nécessaire, ajoutez un noeud rtc dans DTS et définissez explicitement `status = "disabled"`. Le pilote ne sera pas activé ; les journaux d'erreur au démarrage peuvent être ignorés dans ce cas. Pour l'activer, supprimez le nœud ou définissez `status = "okay"`.

4. régulateur

- `regulator-compatible` : Nom requis pour la correspondance du pilote ; le changement entraîne une défaillance du chargement.

- `regulator-name`: Nom de la source; correspond au schéma. regulator_get utilise ce nom.

- `regulator-init-microvolt`: Tension initiale en U-Boot; inefficace dans le noyau.

- `regulator-min-microvolt`: Tension minimale réglable pendant le fonctionnement.

- `regulator-max-microvolt`: Tension maximale réglable pendant le fonctionnement.

- `regulator-initial-mode`: mode DCDC, normalement 1: 1 = force PWM; 2 = auto PWM/PFM.

- `regulator-mode`: mode de suspension DCDC, normalement 2: 1 = force PWM; 2 = auto PWM/PFM.

- `regulator-initial-state`: État de suspension; doit être 3.

- `regulator-boot-on` : Activez le rail lors de l'enregistrement du régulateur.

- `regulator-always-on`: Ne pas autoriser l'arrêt du rail pendant l'exploitation et le permettre lors de l'immatriculation.

- `regulator-ramp-delay`: temps de montée de tension DCDC; valeur fixe de la source 12500.

- `regulator-on-in-suspend`: Gardez la puissance pendant la suspension; remplacez par le régulateur-off-in-suspend pour la coupure.

- `regulator-suspend-microvolt`: Tension de veille lorsque le rail reste alimenté.

5. puissance hors tension

Le noyau 4.4 utilise pm_power_off_prepare pour des actions préparatoires telles que désactivation des interruptions de CCF et configuration de registres spéciaux. L'arrêt du système enregistré effectue la puissance réelle de l'alimentation du PCIC.

6. clk: un noeud utilisant une horloge RK808 le référent comme suit:

`clocks = <&rk808 1>;`

Premier argument: &rk808, fixe. Deuxième argument: index de l'horloge, seulement 0 ou 1; 0 = rk808-clkout1, 1 = rk808-clkout2.

#### 2.2.3 Configuration du DTS du noyau 4.19 {#223-419-kernel-dts-configuration}

Voir la configuration du noyau 4.4 DTS. Différence : le noyau 4.19 n'a plus besoin d'un nœud gpio enfant, mais d'autres modules renvoient toujours des broches RK808 en utilisant `gpios = <&rk808 0 GPIO_ACTIVE_LOW>;`.

### 2.3 Interfaces fonctionnelles {#23-function-interfaces}

Les interfaces suivantes couvrent les opérations communes de régulateur: activer, désactiver, régler la tension et obtenir la tension.

1. Obtenez un régulateur:

`struct regulator *regulator_get(struct device *dev, const char *id)`

Utilisez NULL pour dev par défaut; id correspond au nom du régulateur dans DTS.

2. Régulateur de libération:

`void regulator_put(struct regulator *regulator)`

3. Activer le régulateur & #160;:

`int regulator_enable(struct regulator *regulator)`

4. Désactive le régulateur:

`int regulator_disable(struct regulator *regulator)`

5. Obtenez le régulateur de tension:

`int regulator_get_voltage(struct regulator *regulator)`

6. Réglage de la tension du régulateur:

`int regulator_set_voltage(struct regulator *regulator, int min_uV, int max_uV)`

L'appelant doit s'assurer que min_uV = max_uV.

7. Exemple

```text
struct regulator *rdev_logic;

rdev_logic = regulator_get(NULL, "vdd_logic");          // 获取vdd_logic
regulator_enable(rdev_logic);                           // 使能vdd_logic
regulator_set_voltage(rdev_logic, 1100000, 1100000);    // 设置电压1.1v
regulator_disable(rdev_logic);                          // 关闭vdd_logic
regulator_put(rdev_logic);                              // 释放vdd_logic
```

Les noyaux 4.4 et 4.19 fournissent également des interfaces de régulateur préfixées devm_ pour gérer les ressources allouées aux développeurs.

## 3. Débogues {#3-debug}

### 3.1 3.10 amande {#31-310-kernel}

La logique du pilote PMIC est relativement simple; les paramètres finals du registre sont le point de mire principal. Une méthode de débogage courante consiste à inspecter les registres RK808 via `/sys/rk808/rk808_test`.

Lire: `echo r [addr] > /sys/rk808/rk808_test`

Écrire: `echo w [addr] [value] > /sys/rk808/rk808_test`

Après un écrit, relisez-le pour vérifier le succès.

### 3.2 4.4 Amandes {#32-44-kernel}

Le format de commande est inchangé par rapport au noyau 3.10; seul le chemin diffère. Le noyau 4.4 utilise `/sys/rk8xx/rk8xx_dbg`.

### 3.3 4.19 amande {#33-419-kernel}

Se référer aux commandes du noyau 4.4.

{% endraw %}
