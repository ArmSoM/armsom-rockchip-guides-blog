---
title: 'Guide complet de la puce à roche RK816 PMIC : broches, séquence, DTS, puissance et débogage'
description: 'Guide complet de la puce à roche RK816 PMIC: Pins, séquence, DTS, puissance et débogage — V1.0.1'
excerpt: 'Guide complet de la puce à roche RK816 PMIC: Pins, séquence, DTS, puissance et débogage — V1.0.1'
translation_key: 122-rockchip-rk816-pmic
slug: 122-rockchip-rk816-pmic
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK816
- PMIC
- DTS
- régulateur
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide complet de la puce à roche RK816 PMIC : broches, séquence, DTS, puissance et débogage

Source chinoise V1.0.1, champ d'application du noyau 3.10 / 4.4 / 4.19. La préface technique introduit les concepts, fonctions, configuration DTS et dépannage du sous-module RK816 ; le corps technique complet est conservé. Pas de PDF en anglais est disponible. Les quatre langues utilisent des chiffres originaux chinois-PDF, certains portant déjà des étiquettes anglaises. Référence de la plate-forme uniquement : vérifier le ArmSoM PICC, SoC, l'arborescence de puissance, les broches, SDK/BSP et le noyau. Pas une revendication de soutien sur chaque ArmSoM board; aucun test matériel n'a été effectué.

> Les écritures en mode tension, pin et registre peuvent être éteintes ou endommagées; ce sont des exemples de sources non exécutés. Source `0.737.5`, différences entre les tables de tension/séquence, `regulator-ramp-delay` 12500 par rapport à l'exemple 6001, et les quatre fonctions par rapport au nombre réel de listes sont conservées sans que l'on puisse deviner les corrections. L'exemple de propriété principale reg = <0x18> diffère de 0x1a dans l'adresse complète DTS et I2C; conservé à la source et doit être vérifié avant utilisation. Le nom de la table des broches NRESPWON est également conservé dans la figure originale.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel)

## 1. Les bases {#1-basics}

### 1.1 Aperçu {#11-overview}

RK816 est un PCMI haute performance intégrant 4 DCDC à courant élevé, 1 convertisseur BOOST, 6 LDO, 1 sortie OTG, 1 RTC et séquençage de puissance réglable, plus recharge de commutation, gestion intelligente du circuit de puissance et un compteur de coulomb. Les alimentations du système sont divisées en DCDC et LDO; leurs caractéristiques générales suivent, avec des détails supplémentaires disponibles dans d'autres références.

1. DCDC : efficace à une grande différence de tension entrée/sortie, mais avec un ondulateur et un coût relativement élevés; donc utilisé pour les grosses chutes de tension et les charges de courant élevées. Deux modes communs sont PWM, avec une bonne réponse ondulatoire/transitoire mais une efficacité plus faible, et PFM, avec une efficacité plus élevée mais une capacité de charge plus faible.

2. LDO : faible efficacité à une grande différence de tension d'entrée/sortie, mais peu coûteuse. Optimisez le système pour améliorer l'efficacité de conversion : pour une sortie 1.1V LDO, son entrée peut être fournie par le DCDC VCCIO_3.3V. Lorsque le circuit le permet, connectez l'entrée LDO à une sortie DCDC, en tenant compte du séquençage de la puissance.

### 1.2 Fonctions {#12-functions}

Du point de vue utilisateur, les fonctions RK816 sont décrites comme quatre parties :

1. régulateur: contrôle l'état des fournitures individuelles DCDC et LDO.

2. rtc: fournit l'horlogerie, le timing et les fonctions connexes.

3. gpio: out1 et out2 sont des sorties push-pull utilisables comme GPIO ordinaires, mais uniquement en sortie.

4. pwrkey: détecte la pression/la sortie de la clé de puissance, en sauvegardant un AP GPIO.

5. Les fonctions de charge et de jauge de carburant ne sont pas détaillées ici; voir Rockchip_RK818_RK816_Developer_Guide_Fuel_Gauge_CN.

### 1.3 Fonctions de broche {#13-pin-functions}

![Original chinois PDF · p5](/docs/rockchip-rk816-pmic/assets/cn-p005-figure-01.webp)

* Original chinois PDF · p5*

Faites une attention particulière aux épingles SLEEP et INT dans les descriptions suivantes.

![Original chinois PDF · p6](/docs/rockchip-rk816-pmic/assets/cn-p006-figure-01.webp)

* Original chinois PDF · p6*

![Original chinois PDF · p6](/docs/rockchip-rk816-pmic/assets/cn-p006-figure-02.webp)

* Original chinois PDF · p6*

transcription modifiable des tableaux originaux ci-dessus.

| Pas de broche. | Nom | Descriptif |
| --- | --- | --- |
| 1 | SCL | Entrée de l'horloge I2C |
| 2 | SDA | Entrée/sortie des données I2C |
| 3 | INT | Demande d'interruption |
| 4 | SW5 | Noeud de commutation chargeur/boost |
| 5 | MIDU | Sortie intermédiaire/boost d'alimentation USB |
| 6 | USB | Alimentation en USB |
| 7 | VCC3 | Alimentation en BUCK3 |
| 8 | SW3 | Noeud de commutation de BUCK3 |
| 9 | VFB3 | Tension de retour de sortie de BUCK3 |
| 10 | XIN | 32.768KHz entrée oscillateur cristal |
| 11 | XOUT | 32.768KHz sortie oscillateur cristal |
| 12 | PWRON | Puissance active faible; traction interne de 20k pour l'alimentation |
| 13 | VCC2 | Alimentation en BUCK2 |
| 14 | SW2 | Noeud de commutation de BUCK2 |
| 15 | VFB2 | Tension de retour de sortie de BUCK2 |
| 16 | VCC1 | Alimentation en BUCK1 |
| 17 | SW1 | Noeud de commutation de BUCK1 |
| 18 | VFB1 | Tension de retour de sortie de BUCK1 |
| 19 | NRESPWON | Réinitialisez après la mise en marche, actif bas |
| 20 | CLK32K | Sortie horloge 32.768KHz, égout ouvert |
| 21 | LDO3 | Sortie LDO3 |
| 22 | VCC5 | Alimentation en LDO1/2/3 |
| 23 | LDO1 | Sortie LDO1 |
| 24 | LDO2 | Sortie LDO2 |
| 25 | REFGND | Base de référence |
| 26 | VREF | Tension de référence interne |
| 27 | LDO4 | Sortie LDO4 |
| 28 | LDO5 | Sortie LDO5 |
| 29 | VCC6 | Alimentation en LDO4/5/6 |
| 30 | LDO6 | Sortie LDO6 |
| 31 | VCCRTC | Alimentation en CCF; découpler avec le GND avec un condensateur 1uF |
| 32 | SNSN | Terminal négatif de charge/décharge de la batterie |
| 33 | SNSP | Terminal positif de charge/décharge de batterie |
| 34 | TS(GPIO1) | Entrée de thermistor; connecter thermistor au sol, généralement à l'intérieur du pack de batterie; multifonction GPIO1 |
| 35 | BAT | Terminal positif pour batterie |
| 36 | SYS | Terminal système |
| 37 | SW4 | Noeud de commutation de BUCK4 |
| 38 | VFB4 | Tension de retour de sortie de BUCK4 |
| 39 | VCC4 | Alimentation en BUCK4 |
| 40 | SLEEP | Entrée de commande en mode sommeil |
| Plaquette exposée | Terrain exposé | Sol |

### 1.4 Concepts importants {#14-important-concepts}

Adresse I2C : adresse esclave 7 bits `0x1a`. Le PICM a trois modes d'exploitation.

1. Mode normal PMIC: pendant le fonctionnement normal du système, le mode normal du PMIC et le pmic_sleep sont bas.

2. Le mode de sommeil PMIC réduit la consommation de PMIC pendant la suspension du système. Selon les exigences du produit, certaines tensions de rail sont abaissées ou les sorties désactivées. Pendant la veille, l'AP configure pmic_sleep comme dormir sur I2C et le élève pour entrer dans le sommeil. Lorsque le SoC se réveille, pmic_sleep retourne bas et le PMIC sort du sommeil.

3. Mode d'arrêt du circuit PMIC : pendant l'arrêt du système, le circuit d'arrêt du circuit PMIC active l'ensemble du système. L'AP configure pmic_sleep pour l'arrêt sur I2C, puis élève pmic_sleep pour entrer dans l'arrêt.

Pin pmic_sleep :

Normalement bas, garder le CMI en mode normal; le lever passe au sommeil ou à l'arrêt.

**pmic_int:** normalement élevé; une interruption la conduit bas, et reste basse jusqu'à ce que l'interruption soit gérée.

**pmic_pwron:** connecter la clé d'alimentation matérielle à cette broche; le pilote détecte la presse/libérer à travers elle.

** Modes DCDC :** outre PWM (force PWM) et PFM, AUTO bascule dynamiquement entre PWM et PFM. Le PMIC prend en charge PWM et AUTO PWM/PFM. AUTO a une efficacité plus élevée mais une réponse moins ondulante/transiente. Pour la stabilité, utiliser PWM pendant le fonctionnement et passer à AUTO PWM/PFM pendant la suspension.

** tension DCDC3 :** ce rail spécial ne peut pas changer de tension à travers les registres ; les résistances de diviseur externe le règlent. Changez le matériel externe pour changer la tension. Les conceptions de puces de roche l'utilisent généralement pour VCC_DDR.

**Plages de réglage de tension de courant de DCDC et de LDO:**

**out1/out2:** ce sont des GPIO à poussoir ordinaire qui ne prennent en charge que le mode de sortie.

1. Plages de tension continues en DCDC:

| Plage de tension (V) | Étape (mV) | Paramètres de tension (V) |
| --- | --- | --- |
| 0.7125 ~ 1.45 | 12.5 | 0.7125、0.725、0.737.5、 ......、1.45 |
| 1.8 ~ 2.2 | 200 | 1.8、 2.0、2.2 |
| 2.3 | Aucun | 2.3 |

2. Tensions continues de DL:

| Plage de tension (V) | Étape (mV) | Paramètres de tension (V) |
| --- | --- | --- |
| 0.8 ~ 3.4 | 100 | 0.8、 0.9、1.0、1.1、 1.2、 ...... 3.4 |

### 1.5 Conditions et séquence de mise en marche {#15-power-on-conditions-and-sequence}

1. Conditions de mise en marche: l'une des puissances suivantes sur le PICI:

- Les transitions de la PE de bas à haut.
- La EN reste élevée et une interruption d'alarme du CCF se produit.
- La EN reste élevée et la touche PWRON est pressée.

2. Séquence de mise en marche : Les plateformes SoC peuvent nécessiter différentes séquences de rail. Les séquences actuelles sont indiquées ci-dessous ; consultez la dernière fiche technique applicable pour connaître les détails.

![Original chinois PDF · p8](/docs/rockchip-rk816-pmic/assets/cn-p008-figure-01.webp)

* Original chinois en PDF · p8*


Table de séquence transcrite à partir de l'image originale; les blancs, x, OTP et ON/OFF sont conservés.

| Chemin de fer | Plage de sortie | Courant maximal | 1 (RK816B-1) Tension par défaut | 1 (RK816B-1) Séquence | 0 (RK816B-2) Tension par défaut | Séquence 0 (RK816B-2) | 0 (RK816B-3) Tension par défaut | Séquence 0 (RK816B-3) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BUCK1 | 0.7125V-2.3V (0.7125-1.45V, étape 12.5mV) | 2A | 1.1V | 2 | 1.0V | 3 | 1.1V | 2 |
| BUCK2 | 0.7125V-2.3V (0.7125-1.45V, étape 12.5mV) | 2A | 1.1V | 1 | 2.2V | 1 | 1.1V | 1 |
| BUCK3 | résistances extérieures | 1A | x | 3 | x | 4 | x | 3 |
| BUCK4 | 0.8V-3.5V (étape 0.1V) | 1A | 3.3V | 1 | 3.3V | 6 | 3.3V | 1 |
| BOOST | 4.7V-5.4V (étape 0.1V) | 2A | 5V | OFF | 5V | OFF | 5V | OFF |
| LDO1 | 0.8V-3.4V (étape 0.1V) | 300mA | 1.0V | OFF | 1.0V | 2 | 1.8V | OFF |
| LDO2 | 0.8V-3.4V (étape 0.1V) | 300mA | 1.8V | 1 | 1.8V | 5 | 1.8V | 1 |
| LDO3 | 0.8V-3.4V (étape 0.1V) | 100mA | 1.1V | 1 | 1.0V | 2 | 1.1V | 1 |
| LDO4 | 0.8V-3.4V (étape 0.1V) | 300mA | 1.0V | OFF | 3.3V | 6 | 3.3V | OFF |
| LDO5 | 0.8V-3.4V (étape 0.1V) | 300mA | 3.0V | 4 | 1.8V | OFF | 3.3V | 4 |
| LDO6 | 0.8V-3.4V (étape 0.1V) | 300mA | 3.0V | 4 | 2.8V | OFF | 3.3V | 4 |

## 2. Configuration {#2-configuration}

### 2.1 Pilotes et menuconfig {#21-drivers-and-menuconfig}

Configuration du noyau 3.10. Fichiers de pilotes RK816 (réutilisation du pilote RK816):

```text
drivers/mfd/rk816.c
drivers/input/misc/rk816-pwrkey.c
drivers/rtc/rtc-rk816.c
drivers/gpio/gpio-rk816.c
drivers/regulator/rk816-regulator.c
drivers/power/rk816_battery.c
```

Référence fichier DTS RK816:

```text
arch/arm/boot/dts/rk816.dtsi
arch/arm/boot/dts/rk3126-86v-rk816.dts
```

Symboles de menuconfig correspondants :

```text
CONFIG_MFD_RK816
CONFIG_GPIO_RK816
CONFIG_RTC_RK816
CONFIG_REGULATOR_RK816
CONFIG_INPUT_RK816_PWRKEY
CONFIG_BATTERY_RK816
```

Configuration du noyau 4.4. Fichiers pilotes RK816 :

```text
drivers/mfd/rk808.c
drivers/input/misc/rk8xx-pwrkey.c
drivers/rtc/rtc-rk808.c
drivers/gpio/gpio-rk8xx.c
drivers/regulator/rk808-regulator.c
drivers/clk/clk-rk808.c
drivers/power/rk816_battery.c
```

Symboles de menuconfig correspondants :

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_GPIO_RK8XX
CONFIG_REGULATOR_RK808
CONFIG_INPUT_RK8XX_PWRKEY
CONFIG_COMMON_CLK_RK808
CONFIG_BATTERY_RK816
```

Configuration du noyau 4.19. Fichiers pilotes RK816 :

```text
drivers/mfd/rk808.c
drivers/input/misc/rk816-pwrkey.c       // 跟4.4内核不同
drivers/rtc/rtc-rk808.c
drivers/pinctrl/pinctrl-rk816.c         // 跟4.4内核不同
drivers/regulator/rk808-regulator.c     // 跟4.4内核不同
drivers/clk/clk-rk808.c
drivers/power/rk816_battery.c
```

Symboles de menuconfig correspondants :

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_PINCTRL_RK816
CONFIG_REGULATOR_RK808
CONFIG_INPUT_RK816_PWRKEY
CONFIG_COMMON_CLK_RK808
CONFIG_BATTERY_RK816
```

### 2.2 Configuration des DTS {#22-dts-configuration}

Configuration du noyau 3.10

La configuration DTS se compose de pièces d'attache I2C, de propriétés principales, de régulateur, de rtc et de sections de coupure.

```text
&i2c1 {
    rk816: rk816@1a {
        reg = <0x1a>;
        status = "okay";
    };
};

/include/ "rk816.dtsi"
&rk816 {
    gpios = <&gpio1 GPIO_A5 GPIO_ACTIVE_HIGH>, <&gpio1 GPIO_A1 GPIO_ACTIVE_LOW>;
    rk816,system-power-controller;
    rk816,support_dc_chg = <1>;/*1: dc chg; 0:usb chg*/
    io-channels = <&adc 0>;
    gpio-controller;
    #gpio-cells = <2>;
    rtc {
        status = "okay";
    };

    regulators {
        rk816_dcdc1_reg: regulator@0{
            regulator-name= "vdd_arm";
            regulator-min-microvolt = <700000>;
            regulator-max-microvolt = <1500000>;
            regulator-initial-mode = <0x1>;
            regulator-initial-state = <3>;
            regulator-always-on;
            regulator-state-mem {
                regulator-state-mode = <0x2>;
                regulator-state-disabled;
                regulator-state-uv = <900000>;
            };
        };

        rk816_dcdc2_reg: regulator@1 {
            regulator-name= "vdd_logic";
            regulator-min-microvolt = <700000>;
            regulator-max-microvolt = <1500000>;
            regulator-initial-mode = <0x1>;
            regulator-initial-state = <3>;
            regulator-always-on;
            regulator-state-mem {
                regulator-state-mode = <0x2>;
                regulator-state-enabled;
                regulator-state-uv = <1000000>;
            };
        };
        rk816_dcdc3_reg: regulator@2 {
                    .............
        };
        .................................
    };
};
```

1. Pièce jointe I2C : placez le nœud RK816 complet sous le noeud i2c approprié et définissez `status = "okay";`.

2. Propriétés principales — ne modifiez pas les éléments suivants:

`rk816,system-power-controller`: déclare que RK816 gère l'alimentation du système.

`gpio-controller`: déclare la fonctionnalité RK816 GPIO.

`#gpio-cells` : nombre d'arguments requis pour référencer les GPIO RK816.

Pour référencer un RK816 GPIO, utilisez `gpios = <&rk816 0 GPIO_ACTIVE_LOW>;`. Premier argument : &rk816, corrigé. Deuxième : indice GPIO, 0 = out1 ou 1 = out2 seulement. Troisième : polarité GPIO. Propriété gpios principale configurable : première pmic_int, puis pmic_sleep.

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

5. puissance hors tension

```text
gpio_poweroff {
    compatible = "gpio-poweroff";
    gpios = <&gpio2 GPIO_D2 GPIO_ACTIVE_HIGH>;
    status = "okay";
};
```

RK816 peut éteindre l'ensemble du PCIC en soulevant pmic_sleep, donc ajoutez ce nœud à la racine. La propriété gpios configurable identifie pmic_sleep. Sans enregistrer cette fonction, RK816 est également disponible, suivant le même processus que RK808 et RK818.

Configuration du noyau 4.4 DTS: fixation i2c, propriétés principales, rtc, pwrkey, gpio et régulateur.

```text
&pinctrl {
    pmic {
        pmic_int_l: pmic-int-l {
        rockchip,pins =
            <2 6 RK_FUNC_GPIO &pcfg_pull_up>;   /* gpio2_a6 */
        };
    };
};
&i2c1 {
    status = "okay";
    rk816: pmic@1a {
        compatible = "rockchip,rk816";
        reg = <0x1a>;
        interrupt-parent = <&gpio0>;
        interrupts = <2 IRQ_TYPE_LEVEL_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&pmic_int_l>;
        rockchip,system-power-controller;
        wakeup-source;
        gpio-controller;
        #gpio-cells = <2>;
        #clock-cells = <1>;
        clock-output-names = "rk816-clkout1", "rk816-clkout2";
        extcon = <&u2phy>;
        vcc1-supply = <&vcc_sys>;
        vcc2-supply = <&vcc_sys>;
        vcc3-supply = <&vcc_sys>;
        vcc4-supply = <&vcc_sys>;
        vcc5-supply = <&vcc_io>;
        vcc6-supply = <&vcc_sys>;
        gpio {
            status = "okay";
        };
        pwrkey {
            status = "okay";
        };
        rtc {
            status = "okay";
        };
        battery {
            compatible = "rk816-battery";
            ocv_table = < 3500 3625 3685 3697 3718 3735 3748
                    3760 3774 3788 3802 3816 3834 3853
                    3877 3908 3946 3975 4018 4071 4106>;
            design_capacity = <2500>;
            design_qmax = <2750>;
            bat_res = <100>;
            max_input_current = <1500>;
            max_chrg_current = <1300>;
            max_chrg_voltage = <4200>;
            sleep_enter_current = <300>;
            sleep_exit_current = <300>;
            sleep_filter_current = <100>;
            power_off_thresd = <3500>;
            zero_algorithm_vol = <3850>;
            max_soc_offset = <60>;
            monitor_sec = <5>;
            virtual_power = <0>;
            power_dc2otg = <0>;
            dc_det_adc = <0>;
        };

        regulators {

            vdd_arm: DCDC_REG1{
                regulator-name= "vdd_arm";
                regulator-min-microvolt = <750000>;
                regulator-max-microvolt = <1500000>;
                regulator-ramp-delay = <6001>;
                regulator-initial-mode = <1>;
                regulator-always-on;
                regulator-boot-on;
                regulator-state-mem {
                    regulator-off-in-suspend;
                    regulator-suspend-microvolt = <900000>;
                };
            };

            vdd_log: DCDC_REG2 {
                regulator-name= "vdd_logic";
                regulator-min-microvolt = <750000>;
                regulator-max-microvolt = <1500000>;
                regulator-ramp-delay = <6001>;
                regulator-initial-mode = <1>;
                regulator-always-on;
                regulator-boot-on;
                regulator-state-mem {
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <1000000>;
                };
            };
            vcc_ddr: RK816_DCDC3@2 {
                .................
            };
            .............................
        };
    };
};
```

1. i2c pièce jointe : placez le nœud RK816 complet sous le noeud i2c correspondant et définissez `status = "okay";`.

2. Propriétés principales — ne modifiez pas les éléments suivants:

```text
compatible = "rockchip,rk816";
reg = <0x18>;
rockchip,system-power-controller;
wakeup-source;
gpio-controller;
#gpio-cells = <2>;
```

Configurable selon les règles de pinctrl:

- parent-interrompant: contrôleur GPIO possédant pmic_int.
- interruptions: indice de broche et polarité de pmic_int sur ce contrôleur.
- pinctrl-names: ne modifiez pas; fixez comme "default".
- pinctrl-0: référence à la pin pmic_int définie dans pinctrl.

3. rtc, pwrkey et gpio: lorsque sélectionné dans menuconfig mais non nécessaire, ajoutez les nœuds correspondants dans DTS et définissez explicitement `status = "disabled"`. Les pilotes ne chargent pas; les journaux d'erreur de démarrage résultants peuvent être ignorés dans ce cas. Pour les activer, supprimez les nœuds ou définissez `status = "okay"`.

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

Configuration du noyau 4.19 DTS

Voir la configuration du noyau 4.4 DTS. Différence : le noyau 4.19 n'a plus besoin d'un nœud gpio enfant, mais d'autres modules renvoient toujours des broches RK816 en utilisant `gpios = <&rk816 0 GPIO_ACTIVE_LOW>;`.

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

La logique du pilote PMIC est relativement simple; les paramètres finals du registre sont le point de mire principal. Une méthode de débogage courante consiste à inspecter les registres RK816 via `/sys/rk816/rk816_test`.

Lire: `echo r [addr] > /sys/rk816/rk816_test`

Écrire: `echo w [addr] [value] > /sys/rk816/rk816_test`

Exemple : `echo r 0x2f > /sys/rk816/rk816_test` lit le registre 0x2f; le résultat source est 0x9b.

![Original chinois PDF · p16](/docs/rockchip-rk816-pmic/assets/cn-p016-figure-01.webp)

* Original chinois PDF · p16*

`echo w 0x2f 0x9c > /sys/rk816/rk816_test` set register 0x2f à 0x9c. Après avoir écrit, relisez pour vérifier le succès.

![Original chinois PDF · p17](/docs/rockchip-rk816-pmic/assets/cn-p017-figure-01.webp)

* Original chinois PDF · p17*

> Contrôle de source : l'exemple d'écriture spécifie 0x9c, mais l'image originale suivante lit toujours 0x9b et répète la capture d'écran précédente. Elle ne démontre pas un écriture réussie; vérifier séparément sur le matériel réel en utilisant une procédure sûre.

### 3.2 4.4 Amandes {#32-44-kernel}

Le format de commande est inchangé par rapport au noyau 3.10; seul le chemin diffère. Le noyau 4.4 utilise `/sys/rk8xx/rk8xx_dbg`.

### 3.3 4.19 amande {#33-419-kernel}

Se référer aux commandes du noyau 4.4.

{% endraw %}
