---
title: 'Guide complet de la puce à roche RK817 PMIC : broches, séquence de puissance, DTS et débogage'
description: 'Guide complet de la puce à roche RK817 PMIC: Pins, séquence de puissance, DTS et débogage — V1.0.0'
excerpt: 'Guide complet de la puce à roche RK817 PMIC: Pins, séquence de puissance, DTS et débogage — V1.0.0'
translation_key: 123-rockchip-rk817-pmic
slug: 123-rockchip-rk817-pmic
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- PMIC
- DTS
- batterie
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide complet de la puce à roche RK817 PMIC : broches, séquence de puissance, DTS et débogage

Source chinoise V1.0.0; portée du noyau 4.4 / 4.19. La portée de la préface technique comprend les concepts de module, les fonctions, la configuration et le dépannage. Aucun PDF anglais n'existe dans cette entrée : les quatre langues sont entièrement dérivées de la source chinoise et utilisent ses chiffres techniques originaux là où ils sont présents. Référence de la plate-forme ArmSoM uniquement : vérifier les spécifications réelles du tableau PMIC, SoC, SDK/BSP, noyau, arbre de puissance et batterie. Pas de tests matériels ou de réclamations de soutien de cartes.

> Code, paramètres et journaux sont des exemples de fabricant, pas des mesures ArmSoM. Les changements de puissance, de courant de charge, de tension ou de température peuvent entraîner des pertes de puissance, des dommages ou des risques de batterie; n'appliquez pas d'exemples aveuglément et ne désactivez jamais la protection thermique en utilisation normale. Les écarts de source sont conservés sans deviner les constantes ; voir cet article dans les notes rédactionnelles. Vérifier les chemins de commande source rl817, répertoire rockchi, étape de tension 0,737,5, nombre de fonctions et valeurs de rampe; aucune correction spéculative.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel)

## 1. Les bases {#1-basics}

### 1.1 Aperçu {#11-overview}

RK817 est un PCMI haute performance intégrant 4 DCDC à courant élevé, 9 LDO, 1 BOOST, 1 SWITCH, 1 RTC, 1 CODEC haute performance, séquençage réglable, charge de commutation, gestion intelligente du circuit de puissance et un compteur de coulomb. Les alimentations du système sont généralement DCDC ou LDO; leurs caractéristiques générales suivent (consulter le matériel supplémentaire pour plus de détails).

1. DCDC : efficace à une grande différence de tension entrée/sortie, mais avec un ondulateur et un coût relativement élevés; donc utilisé pour les grosses chutes de tension et les charges de courant élevées. Deux modes communs sont PWM, avec une bonne réponse ondulatoire/transitoire mais une efficacité plus faible, et PFM, avec une efficacité plus élevée mais une capacité de charge plus faible.

2. LDO : faible efficacité à une grande différence de tension d'entrée/sortie, mais peu coûteuse. Optimisez le système pour améliorer l'efficacité de conversion : pour une sortie 1.1V LDO, son entrée peut être fournie par le DCDC VCCIO_3.3V. Lorsque le circuit le permet, connectez l'entrée LDO à une sortie DCDC, en tenant compte du séquençage de la puissance.

### 1.2 Fonctions {#12-functions}

Du point de vue utilisateur, les fonctions RK817 sont décrites comme quatre parties :

1. régulateur: contrôle l'état des fournitures individuelles DCDC et LDO.

2. rtc: fournit l'horlogerie, le timing et les fonctions connexes.

3. gpio: fonctionnement GPIO ordinaire avec fonctionnalité pinctrl.

4. pwrkey: détecte la pression/la sortie de la clé de puissance, en sauvegardant un AP GPIO.

5. clk: deux sorties d'horloges 32.768KHZ; l'une est toujours allumée et ne peut pas être contrôlée, tandis que l'autre est contrôlée par un logiciel.

6. codec: taux d'échantillonnage jusqu'à 192KHZ, 16bit et 32bit support, DAC et ADC PDM. Non couvert ici; la source promet un document séparé.

7. Les fonctions de charge et de jauge de carburant ne sont pas couvertes ici; la source promet un document distinct.

### 1.3 Fonctions de broche {#13-pin-functions}

![Original chinois-PDF · p6](/docs/rockchip-rk817-pmic/assets/cn-p006-figure-01.webp)

* Original chinois-PDF · p6*

Faites une attention particulière au SLEEP et à l'INT; l'épingle de sommeil offre également une fonctionnalité GPIO étendue.

![Original chinois-PDF · p7](/docs/rockchip-rk817-pmic/assets/cn-p007-figure-01.webp)

* Original chinois-PDF · p7*

![Original chinois-PDF · p7](/docs/rockchip-rk817-pmic/assets/cn-p007-figure-02.webp)

* Original chinois-PDF · p7*

![Original chinois-PDF · p8](/docs/rockchip-rk817-pmic/assets/cn-p008-figure-01.webp)

* Original chinois-PDF · p8*

![Original chinois-PDF · p8](/docs/rockchip-rk817-pmic/assets/cn-p008-figure-02.webp)

* Original chinois-PDF · p8*

transcription modifiable des tableaux originaux ci-dessus.

| Pas de broche. | Nom | Descriptif |
| --- | --- | --- |
| 1 | SCL | Entrée de l'horloge I2C |
| 2 | SDA | Entrée/sortie de données I2C (sortie de flux ouvert) |
| 3 | LDO7 | Sortie LDO7 |
| 4 | VCC7 | Alimentation en LDO7/8/9 |
| 5 | LDO8 | Sortie LDO8 |
| 6 | LDO9 | Sortie LDO9 |
| 7 | INT | Demande d'interruption, égout ouvert |
| 8 | FB2 | Tension de retour de sortie de BUCK2 |
| 9 | SW2 | Noeud de commutation de BUCK2 |
| 10 | VCC2 | Alimentation en BUCK2 |
| 11 | VCC1 | Alimentation en BUCK1 |
| 12 | SW1 | Noeud de commutation de BUCK1 |
| 13 | FB1 | Tension de retour de sortie de BUCK1 |
| 14 | LRCLK | Horloge de cadrage I2S |
| 15 | BCLK | Horloge à bits I2S |
| 16 | MCLK | Entrée I2S de la montre principale |
| 17 | SDI | Données d'entrée du CAC I2S |
| 18 | SDO/PDMDATA | Données de sortie/DGP de l'ADC I2S pour la DSADC |
| 19 | PDMCLK | PDM CLK pour sortie DSADC |
| 20 | LDO3 | Sortie LDO3 |
| 21 | LDO2 | Sortie LDO2 |
| 22 | VCC5 | Alimentation en LDO1/2/3 |
| 23 | LDO1 | Sortie LDO1 |
| 24 | VCC3 | Alimentation en BUCK3 |
| 25 | SW3 | Noeud de commutation de BUCK3 |
| 26 | VBUCK3 | Sortie BUCK3 |
| 27 | FB3 | Tension de retour de sortie de BUCK3 |
| 28 | LDO4 | Sortie LDO4; alimentation interne pour I2S Pin14–Pin19 |
| 29 | LDO5 | Sortie LDO5 |
| 30 | VCC6 | Alimentation en LDO4/5/6 |
| 31 | LDO6 | Sortie LDO6 |
| 32 | SPKP_OUT | Sortie positive de l'enceinte-pilote |
| 33 | VCC_SPK_HP | Fourniture pour haut-parleur et casque |
| 34 | SPKN_OUT | Sortie négative du lecteur d'enceinte |
| 35 | VCC_CPVSS | Alimentation négative du casque |
| 36 | CPN | Noeud de commutation de pompe à charge négatif |
| 37 | CPP | Noeud de commutation de pompe à charge positive |
| 38 | VCC_CPVDD | Alimentation en casque positive |
| 39 | HPL_OUT | Sortie du canal d'écoute gauche |
| 40 | HP_SNS | Terrain de référence de l'écouteur |
| 41 | HPR_OUT | Sortie du canal droit du casque |
| 42 | MICIN | Entrée négative du microphone |
| 43 | MICIP | Entrée du microphone positif |
| 44 | VCC_1P8A | Fourniture pour circuit analogique interne 1.8V |
| 45 | VCC_RTC | Filtre d'alimentation électrique |
| 46 | VREF | Tension de référence interne |
| 47 | GNDREF | Base de référence |
| 48 | VCC_1P8D | Fourniture pour circuit numérique interne 1.8V |
| 49 | SLEEP | Entrée de commande en mode sommeil |
| 50 | XIN | 32.768KHz entrée oscillateur cristal |
| 51 | XOUT | 32.768KHz sortie oscillateur cristal |
| 52 | PWRON | Entrée de la clé de puissance, faible active, traction interne de 17k à VCC_RTC |
| 53 | SW5 | Noeud de commutation chargeur/boost |
| 54 | MIDU/BOOST | Sortie intermédiaire/boost d'alimentation USB |
| 55 | USB/OTG | Fourniture USB/sortie OTP |
| 56 | BAT | Terminal positif pour batterie |
| 57 | BAT | Terminal positif pour batterie |
| 58 | SYS | Sortie du régulateur DC-DC pour la charge du système et la charge de la batterie |
| 59 | SYS | Sortie du régulateur DC-DC pour la charge du système et la charge de la batterie |
| 60 | GATE/GPIO | Contrôler les PMOS externes pour réduire la résistance à la conduction, ou GPIO sélectionné par registre |
| 61 | TS/GPIO | Connectez le thermistor au sol; avec la sélection de contrôle ADC utiliser comme entrée analogique ADC interne, ou sélectionnez GPIO par registre |
| 62 | SNSP | Terminal positif de charge/décharge de batterie |
| 63 | SNSN | Terminal négatif de charge/décharge de la batterie |
| 64 | FB4 | Tension de retour de sortie de BUCK4 |
| 65 | SW4 | Noeud de commutation de BUCK4 |
| 66 | VCC4 | Alimentation en BUCK4 |
| 67 | RESETB | Réinitialisez après la mise en marche, actif bas |
| 68 | CLK32K | Sortie horloge 32.768KHz, égout ouvert |
| Plaquette exposée | Terrain exposé | Sol |

### 1.4 Concepts importants {#14-important-concepts}

Adresse I2C : adresse esclave 7 bits `0x20`. Le PICM a trois modes d'exploitation.

1. Mode normal PMIC: pendant le fonctionnement normal du système, le mode normal du PMIC et le pmic_sleep sont bas.

2. Le mode de sommeil PMIC réduit la consommation de PMIC pendant la suspension du système. Selon les exigences du produit, certaines tensions de rail sont abaissées ou les sorties désactivées. Pendant la veille, l'AP configure pmic_sleep comme dormir sur I2C et le élève pour entrer dans le sommeil. Lorsque le SoC se réveille, pmic_sleep retourne bas et le PMIC sort du sommeil.

3. Mode d'arrêt du PMIC : le PMIC active l'ensemble du système. L'AP configure pmic_sleep comme arrêt sur I2C et soulève la broche. Normalement, pmic_sleep est faible pour le mode normal; les aiguillages élevés vers le sommeil ou l'arrêt. Sur RK817 cette broche est multiplexée, avec la fonction requise sélectionnée en utilisant pinctrl:

1. SLEEP: changez de mode SLEEP.

2. Puissance d'arrêt : puissance d'arrêt.

3. Réinitialisez : RESET.

4. Idle: aucun effet.

**pmic_int:** normalement élevé, faible quand l'interruption se produit et reste faible jusqu'à ce que manipulé.

**pmic_pwron:** la clé de puissance matérielle doit se connecter ici; le pilote détecte la presse/libération à travers cette broche.

** Modes DCDC :** PWM (force PWM) et PFM, avec un changement de direction de l'AUTO dynamique. Le PMIC prend en charge PWM et AUTO PWM/PFM. AUTO est efficace mais a une réponse moins rapide/transitoire. Pour la stabilité utiliser PWM pendant le fonctionnement, passer à AUTO PWM/PFM pendant la suspension.

**La tension DCDC3:** ne peut pas être changée via des registres; les résistances de diviseurs externes le définissent. Changez le matériel externe pour une tension différente. Rockchip l'utilise couramment pour VCC_DDR.

** Plages de tension de fonctionnement DCDC/LDO :**

1. Plages de tension continues en DCDC:

| Plage de tension (V) | Étape (mV) | Paramètres de tension (V) |
| --- | --- | --- |
| 0.7125 ~ 1.5 | 12.5 | 0.7125、0.725、0.737.5、 ......、1.5 |
| 1.6 ~ 2.4 | 100 | 1.6、1.7、1.8、1.9、......、2.4 |

2. Tensions continues de DL:

| Plage de tension (V) | Étape (mV) | Paramètres de tension (V) |
| --- | --- | --- |
| 0.6 ~ 3.4 | 25 | 0.6、0.625、0.65、0.675、...... 、3.4 |

### 1.5 Conditions et séquence de mise en marche {#15-power-on-conditions-and-sequence}

1. Conditions de mise en marche: l'une des puissances suivantes sur le PICI:

- Les transitions de la PE de bas à haut.
- La EN reste élevée et une interruption d'alarme du CCF se produit.
- La EN reste élevée et la touche PWRON est pressée.
- EN reste haut et un chargeur est inséré.

2. Séquence de mise en marche : Les plateformes SoC peuvent nécessiter différentes séquences de rail. Les séquences actuelles sont indiquées ci-dessous ; consultez la dernière fiche technique applicable pour connaître les détails.

![Original chinois-PDF · p10](/docs/rockchip-rk817-pmic/assets/cn-p010-figure-01.webp)

* Original chinois-PDF · p10*


| Sortie | Plage de sortie | Courant maximal | Tension par défaut RK817-1 | Séquence RK817-1 |
| --- | --- | --- | --- | --- |
| BUCK1 | 0.5V–2.4V | 2.5A | 1.1V | 1 |
| BUCK2 | 0.5V–2.4V | 2.5A | 1.1V | 1 |
| BUCK3 | X (diviseur externe) / 0.5V–2.4V (diviseur interne) | 1.5A | x | 3 |
| BUCK4 | 0.5V–3.4V | 1.5A | 3.0V | 4 |
| BOOST | 4.7V–5.4V | 1.5A | 5.0V | OFF |
| LDO1 | 0.6V–3.4V | 400mA | 1.0V | 1 |
| LDO2 | 0.6V–3.4V | 400mA | 1.8V | 2 |
| LDO3 | 0.6V–3.4V | 100mA | 1.0V | 1 |
| LDO4 | 0.6V–3.4V | 400mA | 3.0V | 4 |
| LDO5 | 0.6V–3.4V | 400mA | 3.0V | 4 |
| LDO6 | 0.6V–3.4V | 400mA | 3.0V | 4 |
| LDO7 | 0.6V–3.4V | 400mA | 2.8V | OFF |
| LDO8 | 0.6V–3.4V | 400mA | 1.8V | OFF |
| LDO9 | 0.6V–3.4V | 400mA | 1.5V | OFF |
| OTG | = BOOST | 1.5A | 5.0V | OFF |

## 2. Configuration {#2-configuration}

### 2.1 Pilotes et menuconfig {#21-drivers-and-menuconfig}

Configuration du noyau 4.4. Fichiers pilotes RK817 :

```text
drivers/mfd/rk808.c
drivers/input/misc/rk8xx-pwrkey.c
drivers/rtc/rtc-rk808.c
drivers/gpio/gpio-rk8xx.c
drivers/regulator/rk808-regulator.c
drivers/clk/clk-rk808.c
drivers/power/rl817_battery.c
drivers/power/rl817_charger.c
sound/soc/codecs/rl817_codec.c
```

Référence fichier DTS RK817:

```text
arch/arm64/boot/dts/rockchi/rk3326-evb-lp3-v10.dtsi
```

Symboles de menuconfig correspondants :

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_GPIO_RK8XX
CONFIG_REGULATOR_RK818
CONFIG_INPUT_RK8XX_PWRKEY
CONFIG_COMMON_CLK_RK808
CONFIG_BATTERY_RK817
CONFIG_CHARGER_RK817
SND_SOC_RK817
```

Configuration du noyau 4.19. Fichiers pilotes RK817 :

```text
drivers/mfd/rk808.c
drivers/input/misc/rk805-pwrkey.c       // 跟4.4内核不同
drivers/rtc/rtc-rk808.c
drivers/pinctrl/pinctrl-rk805.c         // 跟4.4内核不同
drivers/regulator/rk808-regulator.c     // 跟4.4内核不同
drivers/clk/clk-rk808.c
drivers/power/rl817_battery.c
drivers/power/rl817_charger.c
sound/soc/codecs/rl817_codec.c
```

Référence fichier DTS RK817:

```text
arch/arm64/boot/dts/rockchi/rk3326-evb-lp3-v10.dtsi
```

Symboles de menuconfig correspondants :

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_PINCTRL_RK805
CONFIG_REGULATOR_RK808
CONFIG_INPUT_RK805_PWRKEY
CONFIG_COMMON_CLK_RK808
CONFIG_BATTERY_RK817
CONFIG_CHARGER_RK817
SND_SOC_RK817
```

### 2.2 Configuration des DTS {#22-dts-configuration}

Configuration du noyau 4.4 DTS: fixation i2c, propriétés principales, rtc, pwrkey, gpio et régulateur.

```text
&pinctrl {
    pmic {
        pmic_int: pmic_int {
            rockchip,pins =
                <0 RK_PA7 RK_FUNC_GPIO &pcfg_pull_up>;
        };
        soc_slppin_gpio: soc_slppin_gpio {
            rockchip,pins =
                <0 RK_PA4 RK_FUNC_GPIO &pcfg_output_low>;
        };
        soc_slppin_slp: soc_slppin_slp {
            rockchip,pins =
                <0 RK_PA4 RK_FUNC_1 &pcfg_pull_none>;
        };
        soc_slppin_rst: soc_slppin_rst {
            rockchip,pins =
                <0 RK_PA4 RK_FUNC_2 &pcfg_pull_none>;
        };
    };
};
&i2c1 {
    status = "okay";
    rk817: pmic@20 {
        compatible = "rockchip,rk817";
        reg = <0x20>;
        interrupt-parent = <&gpio0>;
        interrupts = <7 IRQ_TYPE_LEVEL_LOW>;
        pinctrl-names = "default", "pmic-sleep",
                "pmic-power-off", "pmic-reset";
        pinctrl-0 = <&pmic_int>;
        pinctrl-1 = <&soc_slppin_slp>, <&rk817_slppin_slp>;
        pinctrl-2 = <&soc_slppin_gpio>, <&rk817_slppin_pwrdn>;
        pinctrl-3 = <&soc_slppin_rst>, <&rk817_slppin_rst>;
        rockchip,system-power-controller;
        wakeup-source;
        #clock-cells = <1>;
        clock-output-names = "rk808-clkout1", "rk808-clkout2";
        //fb-inner-reg-idxs = <2>;
        /* 1: rst regs (default in codes), 0: rst the pmic */
        pmic-reset-func = <1>;
        vcc1-supply = <&vccsys>;
        vcc2-supply = <&vccsys>;
        vcc3-supply = <&vccsys>;
        vcc4-supply = <&vccsys>;
        vcc5-supply = <&vccsys>;
        vcc6-supply = <&vccsys>;
        vcc7-supply = <&vcc_3v0>;
        vcc8-supply = <&vccsys>;
        vcc9-supply = <&dcdc_boost>;
        pwrkey {
            status = "okay";
};
pinctrl_rk8xx: pinctrl_rk8xx {
    gpio-controller;
    #gpio-cells = <2>;
    rk817_ts_gpio1: rk817_ts_gpio1 {
        pins = "gpio_ts";
        function = "pin_fun1";
        /* output-low; */
        /* input-enable; */
    };
    rk817_gt_gpio2: rk817_gt_gpio2 {
        pins = "gpio_gt";
        function = "pin_fun1";
    };
    rk817_pin_ts: rk817_pin_ts {
        pins = "gpio_ts";
        function = "pin_fun0";
    };
    rk817_pin_gt: rk817_pin_gt {
        pins = "gpio_gt";
        function = "pin_fun0";
    };
    rk817_slppin_null: rk817_slppin_null {
        pins = "gpio_slp";
        function = "pin_fun0";
    };
    rk817_slppin_slp: rk817_slppin_slp {
        pins = "gpio_slp";
        function = "pin_fun1";
    };
    rk817_slppin_pwrdn: rk817_slppin_pwrdn {
        pins = "gpio_slp";
        function = "pin_fun2";
    };
    rk817_slppin_rst: rk817_slppin_rst {
        pins = "gpio_slp";
        function = "pin_fun3";
    };
};
regulators {
    vdd_logic: DCDC_REG1 {
        regulator-always-on;
        regulator-boot-on;
        regulator-min-microvolt = <950000>;
        regulator-max-microvolt = <1350000>;
        regulator-ramp-delay = <6001>;
        regulator-initial-mode = <0x2>;
        regulator-name = "vdd_logic";
        regulator-state-mem {
            regulator-on-in-suspend;
            regulator-suspend-microvolt = <950000>;
        };
    };
    vdd_arm: DCDC_REG2 {
        regulator-always-on;
        regulator-boot-on;
        regulator-min-microvolt = <950000>;
        regulator-max-microvolt = <1350000>;
        regulator-ramp-delay = <6001>;
        regulator-initial-mode = <0x2>;
        regulator-name = "vdd_arm";
        regulator-state-mem {
            regulator-off-in-suspend;
            regulator-suspend-microvolt = <950000>;
        };
    };
    vcc_ddr: RK817_DCDC3@2 {
        .................
    };
    .............................
};
battery {
    compatible = "rk817,battery";
    ocv_table = <3500 3625 3685 3697 3718 3735 3748
    3760 3774 3788 3802 3816 3834 3853
    3877 3908 3946 3975 4018 4071 4106>;
    design_capacity = <2500>;
    design_qmax = <2750>;
    bat_res = <100>;
    sleep_enter_current = <300>;
    sleep_exit_current = <300>;
    sleep_filter_current = <100>;
    power_off_thresd = <3500>;
    zero_algorithm_vol = <3850>;
    max_soc_offset = <60>;
    monitor_sec = <5>;
    sample_res = <10>;
    virtual_power = <1>;
};
charger {
    compatible = "rk817,charger";
    min_input_voltage = <4500>;
    max_input_current = <1500>;
    max_chrg_current = <2000>;
    max_chrg_voltage = <4200>;
    chrg_term_mode = <0>;
    chrg_finish_cur = <300>;
    virtual_power = <0>;
    dc_det_adc = <0>;
    extcon = <&u2phy>;
        };

        rk817_codec: codec {
            #sound-dai-cells = <0>;
            compatible = "rockchip,rk817-codec";
            clocks = <&cru SCLK_I2S1_OUT>;
            clock-names = "mclk";
            pinctrl-names = "default";
            pinctrl-0 = <&i2s1_2ch_mclk>;
            hp-volume = <20>;
            spk-volume = <3>;
            status = "okay";
        };
    };
};
```

1. i2c pièce jointe : placez le nœud RK817 complet sous le noeud i2c correspondant et définissez `status = "okay";`.

2. Propriétés principales — ne modifiez pas les éléments suivants:

```text
compatible = "rockchip,rk817";
reg = <0x20>;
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

5. extinction : RK817 peut s'éteindre directement par un signal d'E/S. Le noyau enregistre pm_shutdown_prepare_fn pour la préparation, principalement désinterrompant les interruptions du CCF et configurant les I/S IOMUX spéciaux. La source indique que l'arrêt réel se produit - - dans PCIE , où pm_power_off change directement l'entrée/le contrôle en arrêt.

```text
static int rk817_shutdown_prepare(struct rk808 *rk808)
{
    int ret;

    /* close rtc int when power off */
    regmap_update_bits(rk808->regmap,
               RK817_INT_STS_MSK_REG1,
               (0x3 << 5), (0x3 << 5));
    regmap_update_bits(rk808->regmap,
               RK817_RTC_INT_REG,
               (0x3 << 2), (0x0 << 2));

    if (rk808->pins && rk808->pins->p && rk808->pins->power_off) {
        ret = regmap_update_bits(rk808->regmap,
                     RK817_SYS_CFG(3),
                     RK817_SLPPIN_FUNC_MSK,
                     SLPPIN_NULL_FUN);
        if (ret) {
            pr_err("shutdown: config SLPPIN_NULL_FUN error!\n");
            return 0;
        }

        ret = regmap_update_bits(rk808->regmap,
                     RK817_SYS_CFG(3),
                     RK817_SLPPOL_MSK,
                     RK817_SLPPOL_H);
        if (ret) {
            pr_err("shutdown: config RK817_SLPPOL_H error!\n");
            return 0;
        }
        ret = pinctrl_select_state(rk808->pins->p,
                       rk808->pins->power_off);
        if (ret)
            pr_info("%s:failed to activate pwroff state\n",
                __func__);
        else
            return ret;
    }

    /* pmic sleep shutdown function */
    ret = regmap_update_bits(rk808->regmap,
                 RK817_SYS_CFG(3),
                 RK817_SLPPIN_FUNC_MSK, SLPPIN_DN_FUN);
    return ret;
}
```

6. clk: un noeud utilisant une horloge RK817 le référent comme suit:

`clocks = <&rk817 1>;`

Premier argument: &rk817, fixe. Deuxième argument: index de l'horloge, seulement 0 ou 1; 0 = rk817-clkout1, 1 = rk817-clkout2.

Configuration du noyau 4.19 DTS

Voir la configuration du noyau 4.4 DTS. Différence : le noyau 4.19 n'a plus besoin d'un nœud gpio enfant, mais d'autres modules renvoient toujours des broches RK817 en utilisant `gpios = <&rk817 0 GPIO_ACTIVE_LOW>;`.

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

rdev_logic = regulator_get(NULL, "vdd_logic");      // 获取vdd_logic
regulator_enable(rdev_logic);               // 使能vdd_logic
regulator_set_voltage(rdev_logic, 1100000, 1100000);    // 设置电压1.1v
regulator_disable(rdev_logic);              // 关闭vdd_logic
regulator_put(rdev_logic);              // 释放vdd_logic
```

Les noyaux 4.4 et 4.19 fournissent également des interfaces de régulateur préfixées devm_ pour gérer les ressources allouées aux développeurs.

## 3. Débogues {#3-debug}

### 3.1 noyau {#31-kernel}

Le format de commande est inchangé par rapport au noyau 3.10; seul le chemin diffère. Le noyau 4.4 utilise `/sys/rk8xx/rk8xx_dbg`.

### 3.2 noyau {#32-kernel}

Se référer aux commandes du noyau 4.4.

{% endraw %}
