---
title: 'Guide complet de la puce à roche RK818 PMIC : broches, séquence de puissance, DTS et débogage'
description: 'Guide complet de la puce à roche RK818 PMIC: broches, séquence de puissance, DTS et débogage — V1.0.1'
excerpt: 'Guide complet de la puce à roche RK818 PMIC: broches, séquence de puissance, DTS et débogage — V1.0.1'
translation_key: 124-rockchip-rk818-pmic
slug: 124-rockchip-rk818-pmic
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

# Guide complet de la puce à roche RK818 PMIC : broches, séquence de puissance, DTS et débogage

Source chinoise V1.0.1; champ d'application du noyau 3.10 / 4.4 / 4.19. La portée de la préface technique comprend les concepts de module, les fonctions, la configuration et le dépannage. Aucun PDF anglais n'existe dans cette entrée : les quatre langues sont entièrement dérivées de la source chinoise et utilisent ses chiffres techniques originaux là où ils sont présents. Référence de la plate-forme ArmSoM uniquement : vérifier les spécifications réelles du tableau PMIC, SoC, SDK/BSP, noyau, arbre de puissance et batterie. Pas de tests matériels ou de réclamations de soutien de cartes.

> Code, paramètres et journaux sont des exemples de fabricant, pas des mesures ArmSoM. Les changements de puissance, de courant de charge, de tension ou de température peuvent entraîner des pertes de puissance, des dommages ou des risques de batterie; n'appliquez pas d'exemples aveuglément et ne désactivez jamais la protection thermique en utilisation normale. Les écarts de source sont conservés sans deviner les constantes ; voir cet article dans les notes rédactionnelles. L'orthographe de la source HDIM5V, 0,737,5 étape, la référence d'arrêt RK808 et les valeurs de relais de rampe restent en attente de vérification.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel)

## 1. Les bases {#1-basics}

### 1.1 Aperçu {#11-overview}

RK818 est un PCMI haute performance intégrant 4 DCDC à courant élevé, 1 BOOST à courant élevé, 9 LDO, 1 SWITCH, une sortie HDIM5V (orthographe source), une sortie OTG, 1 RTC, séquençage réglable, recharge de commutation, gestion intelligente du circuit électrique et un compteur de coulomb. Les alimentations du système sont généralement DCDC ou LDO; leurs caractéristiques suivent (consulter le matériel supplémentaire pour plus de détails).

1. DCDC : efficace à une grande différence de tension entrée/sortie, mais avec un ondulateur et un coût relativement élevés; donc utilisé pour les grosses chutes de tension et les charges de courant élevées. Deux modes communs sont PWM, avec une bonne réponse ondulatoire/transitoire mais une efficacité plus faible, et PFM, avec une efficacité plus élevée mais une capacité de charge plus faible.

2. LDO : faible efficacité à une grande différence de tension d'entrée/sortie, mais peu coûteuse. Optimisez le système pour améliorer l'efficacité de conversion : pour une sortie 1.1V LDO, son entrée peut être fournie par le DCDC VCCIO_3.3V. Lorsque le circuit le permet, connectez l'entrée LDO à une sortie DCDC, en tenant compte du séquençage de la puissance.

### 1.2 Fonctions {#12-functions}

Du point de vue utilisateur, les fonctions RK818 sont décrites comme quatre parties :

1. régulateur: contrôle l'état des fournitures individuelles DCDC et LDO.

2. rtc: fournit l'horlogerie, le timing et les fonctions connexes.

3. clk: deux sorties d'horloges 32.768KHZ; l'une est toujours allumée et ne peut pas être contrôlée, tandis que l'autre est contrôlée par un logiciel.

4. Les fonctions de charge et de jauge de carburant ne sont pas détaillées ici; voir Rockchip_RK818_RK816_Developer_Guide_Fuel_Gauge_CN.

### 1.3 Fonctions de broche {#13-pin-functions}

![Original chinois-PDF · p5](/docs/rockchip-rk818-pmic/assets/cn-p005-figure-01.webp)

* Original chinois-PDF · p5*

Faites une attention particulière aux épingles SLEEP et INT dans les descriptions suivantes.

![Original chinois-PDF · p5](/docs/rockchip-rk818-pmic/assets/cn-p005-figure-02.webp)

* Original chinois-PDF · p5*

![Original chinois-PDF · p6](/docs/rockchip-rk818-pmic/assets/cn-p006-figure-01.webp)

* Original chinois-PDF · p6*

![Original chinois-PDF · p6](/docs/rockchip-rk818-pmic/assets/cn-p006-figure-02.webp)

* Original chinois-PDF · p6*

![Original chinois-PDF · p7](/docs/rockchip-rk818-pmic/assets/cn-p007-figure-01.webp)

* Original chinois-PDF · p7*

transcription modifiable des tableaux originaux ci-dessus.

| Pas de broche. | Nom | Descriptif |
| --- | --- | --- |
| 1 | INT | Demande intermittente, faible activité |
| 2 | SLEEP | Changement d'entrée sommeil/non sommeil |
| 3 | H_5V | Sortie d'alimentation 5v pour HDMI |
| 4 | GND5 | Terrain électrique |
| 5 | SW5 | Sortie de commutation |
| 6,7 | BOOST | Sortie BOOST |
| 8,9 | USB | Entrée de puissance depuis USB |
| 10 | MIDU | Point médian de l'alimentation USB |
| 11,12 | SW6 | Sortie de commutation |
| 13 | GND6 | Terrain électrique |
| 14 | VLDO1 | Sortie LDO1 |
| 15 | VCC6 | Alimentation électrique de LDO |
| 16 | VLDO2 | Sortie LDO2 |
| 17 | XIN | 32.768KHz entrée oscillateur cristal |
| 18 | XOUT | 32.768KHz sortie oscillateur cristal |
| 19 | BOOT0 | Sélection de séquence de démarrage faible bit |
| 20 | BOOT1 | Sélection de séquence de démarrage haute bit |
| 21 | PWRON | Puissance active faible; traction interne 100K pour l'alimentation |
| 22 | VCC3 | Alimentation en DCDC3 |
| 23 | SW3 | Sortie du commutateur DCDC3 |
| 24 | GND3 | Terrain électrique |
| 25 | VFB3 | Tension de retour de sortie de DCDC3 |
| 26 | VFB2 | Tension de retour de sortie de DCDC2 |
| 27 | GND2 | Terrain électrique |
| 28,29 | SW2 | Sortie du commutateur DCDC2 |
| 30 | VCC2 | Alimentation en DCDC2 |
| 31 | CLK32K1 | Sortie d'horloge 1 de 32.768K, égout ouvert |
| 32 | CLK32K2 | Sortie de l'horloge 2, égout ouvert |
| 33 | VDDIO | Alimentation électrique en IO |
| 34 | NRESPWON | Réinitialisez après la mise en marche, actif bas |
| 35 | SCL | Entrée de l'horloge I2C |
| 36 | SDA | Entrée/sortie des données I2C |
| 37 | VPP | Alimentation d ' essai flottante en application |
| 38 | VFB1 | Tension de retour de sortie de DCDC1 |
| 39 | VCC1 | Alimentation en DCDC1 |
| 40,41 | SW1 | Sortie du commutateur DCDC1 |
| 42,43 | GND1 | Terrain électrique |
| 44 | VLDO7 | Sortie LDO7 |
| 45 | VCC7 | Alimentation électrique de LDO |
| 46 | VLDO5 | Sortie LDO5 |
| 47 | VLDO3 | Sortie LDO3 |
| 48 | VLDO4 | Sortie LDO4 |
| 49 | VLDO6 | Sortie LDO6 |
| 50 | VCC8 | Alimentation électrique de SWITCH |
| 51 | VLDO8 | Sortie LDO8 |
| 52 | VLDO9 | Sortie LDO9 |
| 53 | VCC9 | Alimentation électrique de LDO |
| 54 | VSWOUT | Sortie de commutation |
| 55 | VREF | Tension de référence interne |
| 56 | REFGND | Base de référence |
| 57 | SNSN | Terminal négatif de charge/décharge de la batterie |
| 58 | SNSP | Terminal positif de charge/décharge de batterie |
| 59,60 | BAT | Terminal positif pour batterie |
| 61,62 | SYS | Sortie du régulateur DC-DC pour la charge du système et la charge de la batterie |
| 63 | VCC4 | Alimentation en DCDC4 |
| 64 | SW4 | Sortie du commutateur DCDC4 |
| 65 | VFB4 | Tension de retour de sortie de DCDC4 |
| 66 | GND4 | Terrain électrique |
| 67 | TS1 | Entrée Thermistor1; brancher le thermistor au sol, généralement en batterie |
| 68 | TS2 | Thermistor2 entrée au sol; peut être interne ADC entrée analogique lorsque le bit de contrôle sélectionne ADC |
| Plaquette exposée | Terrain exposé | Doit se connecter au sol pour améliorer la température/électricité |

### 1.4 Concepts importants {#14-important-concepts}

I2C 7-bit adresse de l'esclave: 0x1c. Le PICM a trois modes de fonctionnement.

1. Mode normal PMIC: pendant le fonctionnement normal du système, le mode normal du PMIC et le pmic_sleep sont bas.

2. Le mode de sommeil PMIC réduit la consommation de PMIC pendant la suspension du système. Selon les exigences du produit, certaines tensions de rail sont abaissées ou les sorties désactivées. Pendant la veille, l'AP configure pmic_sleep comme dormir sur I2C et le élève pour entrer dans le sommeil. Lorsque le SoC se réveille, pmic_sleep retourne bas et le PMIC sort du sommeil.

3. Mode d'arrêt du PMIC : pendant l'arrêt, le PMIC active le système. L'AP sélectionne l'arrêt pour pmic_sleep sur I2C, puis élève pmic_sleep.

**pmic_sleep:** normalement bas en mode normal; le relèvement sélectionne le sommeil ou l'arrêt.

**pmic_int:** normalement élevé, conduit bas sur interruption; reste faible jusqu'à ce que manipulé.

**pmic_pwron:** la clé de puissance matérielle doit se connecter ici; le pilote détecte la presse/libération à travers cette broche.

** Modes DCDC :** PWM (force PWM) et PFM, avec un changement de direction de l'AUTO dynamique. Le PMIC prend en charge PWM et AUTO PWM/PFM. AUTO est efficace mais a une réponse moins rapide/transitoire. Pour la stabilité utiliser PWM pendant le fonctionnement, passer à AUTO PWM/PFM pendant la suspension.

**La tension DCDC3:** ne peut pas être changée via des registres; les résistances de diviseurs externes le définissent. Changez le matériel externe pour une tension différente. Rockchip l'utilise couramment pour VCC_DDR.

** Plages de tension de fonctionnement DCDC/LDO :**

1. Plages de tension continues en DCDC:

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

![Original chinois-PDF · p9](/assets/localized/figures/en/5b5b2b2721a244f0ec48.webp)

* Original chinois-PDF · p9*

![Original chinois-PDF · p9](/docs/rockchip-rk818-pmic/assets/cn-p009-figure-02.webp)

* Original chinois-PDF · p9*


Carte AP : BOOT11 = RK3188/RK3168/RK3188M/RK3168M/RK3028A/RK3028/RK2928; BOOT10 = OTP partiel (BUCK1–4, LDO3/LDO4/LDO5/LDO7); BOOT01 = RK3066; BOOT00 RK818-1 = RK3288/RK3368; BOOT00 RK818-2 = S-Product.

| Chemin de fer | Tension BOOT11 | Séquence BOOT11 | Tension BOOT10 | Séquence BOOT10 | Tension BOOT01 | Séquence BOOT01 | BOOT00 RK818-1 Tension | Séquence BOOT00 RK818-1 | BOOT00 RK818-2 Tension | Séquence BOOT00 RK818-2 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BUCK1 | 1.1V | 3 | OTP | OTP | 1.2V | 3 | 1.1V | 3 | 1.0V | 12 |
| BUCK2 | 1.1V | 1 | OTP | OTP | 1.2V | 1 | 1.1V | 1 | 1.0V | 12 |
| BUCK3 | x | 4 | x | OTP | x | 4 | X | 3 | X | 13 |
| BUCK4 | 3.0V | 1 | OTP | OTP | 3.0V | 1 | 3.3V | 4 | 3.3V | 14 |
| LDO1 | 3.3V | x | 3.3V | x | 3.3V | x | 3.3V | x | 1.8V | 11 |
| LDO2 | 3.0V | x | 3V | x | 3.0V | x | 3.0V | x | X | X |
| LDO3 | 1.1V | 1 | OTP | OTP | 1.1V | 1 | 1.1V | x | 1.8V | 15 |
| LDO4 | 2.5V | 2 | OTP | OTP | 2.5V | 2 | 2.5V | x | 1.8V | 1 |
| LDO5 | 3V | 1 | OTP | OTP | 3.0V | 2 | 1.8V | 4 | 1.8V | 11 |
| LDO6 | 1.2V | x | 1.2V | x | 1.1V | x | 1.1V | x | X | X |
| LDO7 | 1.8V | 2 | OTP | OTP | 1.8V | 2 | 1.8V | 3 | 1.1V | 15 |
| LDO8 | 1.8V | x | 1.8V | x | 1.8V | x | 1.8V | x | 3.0V | 14 |
| LDO9 | 3.0V | 4 | 3.0V | 5 | 3.0V | 4 | 3.3V | 10 | 1.8V | 15 |
| SWITCH | x | x | x | x | x | x | x | 10 | x | x |
| OTG | 5V | x | 5V | x | 5V | x | 5V | x | 5V | x |
| HDMI_5V | 5V | x | 5V | x | 5V | x | 5V | x | 5V | x |

## 2. Configuration {#2-configuration}

### 2.1 Pilotes et menuconfig {#21-drivers-and-menuconfig}

Configuration du noyau 3.10 — Fichiers pilotes RK818:

```text
drivers/mfd/rk818.c
drivers/mfd/rk818-irq.c
drivers/rtc/rtc-rk818.c
drivers/power/rk818-battery.c
```

Référence fichier DTS RK818:

```text
arch/arm/boot/dts/rk818.dtsi
arch/arm64/boot/dts/rk3368-p9_818.dts
```

Symboles de menuconfig correspondants :

```text
CONFIG_MFD_RK818
CONFIG_RTC_RK818
CONFIG_BATTERY_RK818
```

Configuration du noyau 4.4. Fichiers pilotes RK818 :

```text
drivers/mfd/rk808.c
drivers/rtc/rtc-rk808.c
drivers/regulator/rk808-regulator.c
drivers/clk/clk-rk808.c
drivers/power/rk818_charger.c
drivers/power/rk818_battery.c
```

Symboles de menuconfig correspondants :

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_REGULATOR_RK808
CONFIG_BATTERY_RK818
CONFIG_CHARGER_RK818
CONFIG_COMMON_CLK_RK808
```

Configuration du noyau 4.19. Fichiers pilotes RK818 :

```text
drivers/mfd/rk808.c
drivers/rtc/rtc-rk808.c
drivers/regulator/rk808-regulator.c     // 跟4.4内核不同
drivers/clk/clk-rk808.c
drivers/power/supply/rk818_battery.c
drivers/power/supply/rk818_charger.c
```

Symboles de menuconfig correspondants :

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_REGULATOR_RK808
CONFIG_BATTERY_RK818
CONFIG_CHARGER_RK818
CONFIG_COMMON_CLK_RK808
```

### 2.2 Configuration des DTS {#22-dts-configuration}

Kernel 3.10 La configuration DTS comprend l'attache I2C, les propriétés principales, le régulateur, le RTC et la coupure.

```text
&i2c1 {
    rk818: rk818@1c {
        reg = <0x1c>;
        status = "okay";
    };
};

/include/ "../../../arm/boot/dts/rk818.dtsi"
&rk818 {
    gpios =<&gpio0 GPIO_A1 GPIO_ACTIVE_HIGH>,<&gpio0 GPIO_A0 GPIO_ACTIVE_LOW>;
    rk818,system-power-controller;
    pinctrl-names = "default";
    pinctrl-0 = <&gpio0_c1>;

    regulators {
        rk818_dcdc1_reg: regulator@0{
            regulator-name= "vdd_arm";/*vcc arm*/
            regulator-min-microvolt = <700000>;/*<725000>;*/
            regulator-max-microvolt = <1500000>;
            regulator-initial-mode = <0x2>;
            regulator-initial-state = <3>;
            regulator-state-mem {
                regulator-state-mode = <0x2>;
                regulator-state-disabled;
                regulator-state-uv =<900000>;
            };
        };

        rk818_dcdc2_reg: regulator@1 {
            regulator-name= "vdd_logic";/*vcc gpu*/
            regulator-min-microvolt = <700000>;
            regulator-max-microvolt = <1200000>;
            regulator-initial-mode = <0x2>;
            regulator-initial-state = <3>;
            regulator-state-mem {
                regulator-state-mode = <0x2>;
                regulator-state-enabled;
                regulator-state-uv = <1200000>;
            };
        };
        rk818_dcdc3_reg: regulator@2 {
                    .............
        };
        .................................
    };
};
```

1. Pièce jointe I2C : placez le nœud RK818 complet sous le noeud i2c approprié et définissez `status = "okay";`.

2. Propriétés principales — ne modifiez pas les éléments suivants:

`rk818,system-power-controller` déclare la gestion de l'alimentation du système RK818.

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

5. activation: la source indique que le pilote RK808 intercepte l'arrêt et écrit I2C pour désactiver les sorties de PMIC. rk818_shutdown est enregistré comme arrêt de syscore pour des actions préparatoires, telles que des interruptions de RTC invalidantes.

```text
static void rk818_shutdown(void)
{
    int ret;
    struct rk818 *rk818 = g_rk818;

    pr_info("%s\n", __func__);
    ret = rk818_set_bits(rk818, RK818_INT_STS_MSK_REG1,(0x3<<5),(0x3<<5));
//close rtc int when power off
    ret = rk818_clear_bits(rk818, RK818_RTC_INT_REG,(0x3<<2)); //close rtc int when power off
    /*disable otg_en*/
    ret = rk818_clear_bits(rk818, RK818_DCDC_EN_REG, (0x1<<7));

    mutex_lock(&rk818->io_lock);
    mdelay(100);
}

static struct syscore_ops rk818_syscore_ops = {
    .shutdown = rk818_shutdown,
};
```

rk808_device_shutdown effectue l'écriture réelle de I2C pour désactiver les sorties de PMIC.

```text
void rk818_device_shutdown(void)
{
    int ret, i;
    u8 reg = 0;
    struct rk818 *rk818 = g_rk818;

    for (i = 0; i < 10; i++) {
        pr_info("%s\n", __func__);
        ret = rk818_i2c_read(rk818, RK818_DEVCTRL_REG, 1, &reg);
        if (ret < 0)
            continue;
        ret = rk818_i2c_write(rk818, RK818_DEVCTRL_REG, 1,
                     (reg | (0x1 << 0)));
        if (ret < 0) {
            pr_err("rk818 power off error!\n");
            continue;
        }
    }
    while(1) wfi();
}
EXPORT_SYMBOL_GPL(rk818_device_shutdown);
```

Amandes 4.4 DTS comprend l'attache I2C, les propriétés principales, RTC, clk, régulateur, chargeur et batterie.

```text
&i2c1 {
    status = "okay";
    rk818: pmic@1c {
        compatible = "rockchip,rk818";
        reg = <0x1c>;
        status = "okay";

        clock-output-names = "rk818-clkout1", "wifibt_32kin";
        interrupt-parent = <&gpio0>;
        interrupts = <1 IRQ_TYPE_LEVEL_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&pmic_int_l>;
        rockchip,system-power-controller;
        wakeup-source;
        #clock-cells = <1>;

        vcc1-supply = <&vcc_sys>;
        vcc2-supply = <&vcc_sys>;
        vcc3-supply = <&vcc_sys>;
        vcc4-supply = <&vcc_sys>;
        vcc6-supply = <&vcc_sys>;
        vcc7-supply = <&vcc_sys>;
        vcc8-supply = <&vcc_sys>;
        vcc9-supply = <&vcc_io>;

        regulators {
            vdd_logic: DCDC_REG1 {
                regulator-name = "vdd_logic";
                regulator-always-on;
                regulator-boot-on;
                regulator-min-microvolt = <750000>;
                regulator-max-microvolt = <1450000>;
                regulator-ramp-delay = <6001>;
                regulator-state-mem {
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <1000000>;
                };
            };

            vdd_gpu: DCDC_REG2 {
                regulator-name = "vdd_gpu";
                regulator-always-on;
                regulator-boot-on;
                regulator-min-microvolt = <800000>;
                regulator-max-microvolt = <1250000>;
                regulator-ramp-delay = <6001>;
                regulator-state-mem {
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <1000000>;
                };
            };
            vcc_ddr: RK818_DCDC3@2 {
                .................
            };
            .............................
        };
    };
};
```

1. i2c pièce jointe : placez le nœud RK818 complet sous le noeud i2c correspondant et définissez `status = "okay";`.

2. Propriétés principales — ne modifiez pas les éléments suivants:

```text
compatible = "rockchip,rk818";
reg = <0x1c>;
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

6. clk: un noeud utilisant une horloge RK818 le référent comme suit:

`clocks = <&rk818 1>;`

Premier argument: &rk818, fixé. Deuxième argument: index d'horloge, seulement 0 ou 1; 0 = rk818-clkout1, 1 = rk818-clkout2.

Configuration du noyau 4.19 DTS

Voir la configuration du noyau 4.4 DTS. Différence : le noyau 4.19 n'a plus besoin d'un nœud gpio enfant, mais d'autres modules renvoient toujours des broches RK818 en utilisant `gpios = <&rk818 0 GPIO_ACTIVE_LOW>;`.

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

La logique du pilote PMIC est relativement simple; les paramètres finals du registre sont centraux. Une méthode de débogage courante est d'inspecter les registres RK818 via `/sys/rk818/rk818_test`.

Lire: `echo r [addr] > /sys/rk818/rk818_test`

Écrire: `echo w [addr] [value] > /sys/rk818/rk818_test`

### 3.2 4.4 Amandes {#32-44-kernel}

Le format de commande est inchangé par rapport au noyau 3.10; seul le chemin diffère. Le noyau 4.4 utilise `/sys/rk8xx/rk8xx_dbg`.

### 3.3 4.19 amande {#33-419-kernel}

Se référer aux commandes du noyau 4.4.

{% endraw %}
