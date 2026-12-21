---
title: 'Pinctrl Linux Rockchip: GPIO complet, IOMUX, Drive Strength et DTS Guide'
description: 'Pinctrl Linux Rockchip: Complet GPIO, IOMUX, Drive Strength et DTS Guide — V1.0.0; Linux 4.19/5.10.'
translation_key: 116-rockchip-linux-pinctrl
slug: 116-rockchip-linux-pinctrl
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- Pinctrl
- GPIO
- IOMUX
excerpt: 'Pinctrl Linux Rockchip: Complet GPIO, IOMUX, Drive Strength et DTS Guide — V1.0.0; Linux 4.19/5.10.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Ce guide couvre PIN-CTRL et DTS, en utilisant le chinois V1.0.0 comme référence commune approuvée et en traduisant son matériel supplémentaire. Chinese ID RK-KF-YF-200; English ID RK-KF-YF-136. Portée: Linux-4.19 sur RK3568/RK3399/RK3368/RK3288/PX30/RK3128/RK3126/RV1126; Linux-5.10 sur RK3588/RV1106. Référence de la plate-forme uniquement: vérifier les broches de panneaux ArmSoM, VCCIO, SDK/BSP, noyau et TRM. Aucune validation matérielle. Cette version utilise la figure originale PDF anglaise.

> Conflits conservés : l'indice de la pin par port est 0-7; l'anglais dit 0-31. Chinois dit mA avant RK3399 et Niveau après RK1808; Anglais dit mA avant RK1808 et Niveau de RK3399. Le corps conserve le libellé chinois, comportement de puce non vérifié: consulter le TRM spécifique et le pilote. Les détails du pilote, SMT, init transitions, PWM et FAQ 4.2/4.3 sont traduits. La puce de roche source, la broche (singulaire), 2cm0 et la parenthèse init/default restent non résolues, et non corrigées silencieusement.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerne Linux Rockchip](https://github.com/rockchip-linux/kernel)

## 1 Règles de désignation des épingles {#1-pin-naming-rules}

Un ID de broche Rockchip se compose de contrôleur (banque), de port et d'index de broche.

### 1.1 GPIO {#11-gpio}

Le nombre de banques correspond au nombre de contrôleurs GPIO. Les ports sont A, B, C et D; l'indice des broches par port est 0, 1, 2, 3, 4, 5, 6 ou 7. Par exemple, le chapitre 20 GPIO de RK3588-TRM.pdf déclare : Il y a cinq GPIO (GPIO0 dans PD_PMU, GPIO1/GPIO2/GPIO3/GPIO4 dans PD_BUS). Chacun des cinq contrôleurs contrôle 32 OI. En mode GPIO, le contrôleur GPIO enregistre le comportement de configuration du port.

### 1.2 IOMUX {#12-iomux}

Une broche Rockchip peut servir de fonctions multiples. Les autres itinéraires de broches pour un contrôleur sont généralement appelés m0, m1, m2, etc. Par exemple, un contrôleur I2C avec deux itinéraires a 2cm0 et i2cm1 (orthographe de la source conservée). Les registres Pinmux résident dans GRF/PMUGRF, appelé CIO sur RK3588. RK3588 exemple:

```text
BUS_IOC_GPIO1B_IOMUX_SEL_H
Address: Operational Base + offset (0x002C)
gpio1b7_sel
4'h0: GPIO
4'h2: MIPI_CAMERA2_CLK_M0
4'h3: SPDIF1_TX_M0
4'h4: PCIE30X2_PERSTN_M3
4'h5: HDMI_RX_CEC_M2
4'h6: SATA2_ACT_LED_M1
4'h9: I2C5_SDA_M3
4'ha: UART1_RX_M1
4'hb: PWM13_M2
```

RK3588 I2C5 IOMUX est montré ci-dessous.

![Routement RK3588 I2C5, chiffre source en anglais](/docs/rockchip-linux-pinctrl/assets/en-p006-figure-01.webp)

*Renvoi RK3588 I2C5, chiffre source en anglais*

Plusieurs itinéraires permettent une conception matérielle plus flexible : pour les périphériques fonctionnant à 1.8V ou 3.3V, des broches dans différents domaines de tension VCCIO peuvent être sélectionnées. Remarque : le réglage du registre de sélection de route affecte les broches de type RX, et non les broches de type TX.

### 1.3 PULLE {#13-pull}

Le biais de PAD IO de Rockchip prend normalement en charge trois modes : `bias-disable`, `bias-pull-up`, `bias-pull-down`. La configuration de tirage agit sur le PAD IO et s'applique donc à la fois aux modes GPIO et IOMUX.

### 1.4 ÉCRAN DE CONDUITE {#14-drive-strength}

Les forces de l'entraînement PAD IO soutenues dépendent de la technologie de processus. La source chinoise dit puces avant RK3399 configurer la force dans mA, tandis que les puces après RK1808 utilisent généralement Level, dont la valeur numérique est le paramètre de registre. RK3588 TRM donne l'exemple suivant de GPIO0_C7 (gpio0c7_ds, GPIO0C7 DS control Driver Strength Selection):

```text
3'b000: 100ohm
3'b100: 66ohm
```

Les forces restantes et leurs cartes au niveau des pilotes sont les suivantes:

```text
3'b010: 50ohm
3'b110: 40ohm
3'b001: 33ohm
3'b101: 25ohm

3'b000: Level0
3'b100: Level4
3'b010: Level2
3'b110: Level6
3'b001: Level1
3'b101: Level5
```

Dans DTS, `drive-strength=<5>;` sélectionne Level5, en écrivant `3'b101` dans le registre.

### 1.5 SMT (déclencheur Schmitt) {#15-smt-schmitt-trigger}

La plupart des puces Rockchip supportent IO PAD SMT, désactivé par défaut. Il permet de supprimer les astuces, d'élargir l'intervalle de tension VIH/VIL et d'améliorer la stabilité du signal. I2C SCL/SDA active normalement SMT par défaut.

## 2 Présentation du pilote {#2-driver-introduction}

La pinctrl de la puce de roche est constituée du pilote Pinctrl (`drivers/pinctrl/pinctrl-rockchip.c`) et du pilote GPIO (`drivers/gpio/gpio-rockchip.c`). Pinctrl est le premier pilote et expose les opérations d'OI pour PINMUX, PINCONF et GPIO. Le pilote GPIO implémente la fonctionnalité gpiochip, y compris GPIO et IRQ.

### 2.1 puce à broches {#21-pinctrl-rockchip}

`//TO-DO` — la source ne fournit aucun détail d'implémentation ici.

### 2.2 gpio-puce {#22-gpio-rockchip}

`//TO-DO` — la source ne fournit aucun détail d'implémentation ici.

## 3 DTS introduction {#3-dts-introduction}

Le point d'ancrage du nœud pinctrl est normalement placé dans soc.dtsi, par exemple rk3588s.dtsi, généralement le dernier noeud.

Le nœud pinctrl n'a pas de reg et n'est pas un périphérique standard de plate-forme. Sa base de registre est fournie par `rockchip,grf=<&grf>;`. Le pilote ajoute des offsets à cette base pour configurer IOMUX et PINCONF. GPIO utilise l'adresse gpio node reg. Exemple : `arch/arm64/boot/dts/rockchip/rk3588s.dtsi`.

```text
{
    pinctrl: pinctrl {
        compatible = "rockchip,rk3588-pinctrl";
        rockchip,grf = <&ioc>;
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;

        gpio0: gpio@fd8a0000 {
            compatible = "rockchip,gpio-bank";
            reg = <0x0 0xfd8a0000 0x0 0x100>;
            interrupts = <GIC_SPI 277 IRQ_TYPE_LEVEL_HIGH>;
            clocks = <&cru PCLK_GPIO0>, <&cru DBCLK_GPIO0>;

            gpio-controller;
            #gpio-cells = <2>;
            interrupt-controller;
            #interrupt-cells = <2>;
        };

        gpio1: gpio@fec20000 {
            compatible = "rockchip,gpio-bank";
            reg = <0x0 0xfec20000 0x0 0x100>;
            interrupts = <GIC_SPI 278 IRQ_TYPE_LEVEL_HIGH>;
            clocks = <&cru PCLK_GPIO1>, <&cru DBCLK_GPIO1>;

            gpio-controller;
            #gpio-cells = <2>;
            interrupt-controller;
            #interrupt-cells = <2>;
        };

        gpio2: gpio@fec30000 {
            compatible = "rockchip,gpio-bank";
            reg = <0x0 0xfec30000 0x0 0x100>;
            interrupts = <GIC_SPI 279 IRQ_TYPE_LEVEL_HIGH>;
            clocks = <&cru PCLK_GPIO2>, <&cru DBCLK_GPIO2>;

            gpio-controller;
            #gpio-cells = <2>;
            interrupt-controller;
            #interrupt-cells = <2>;
        };

        gpio3: gpio@fec40000 {
            compatible = "rockchip,gpio-bank";
            reg = <0x0 0xfec40000 0x0 0x100>;
            interrupts = <GIC_SPI 280 IRQ_TYPE_LEVEL_HIGH>;
            clocks = <&cru PCLK_GPIO3>, <&cru DBCLK_GPIO3>;
            gpio-controller;
            #gpio-cells = <2>;
            interrupt-controller;
            #interrupt-cells = <2>;
        };

        gpio4: gpio@fec50000 {
            compatible = "rockchip,gpio-bank";
            reg = <0x0 0xfec50000 0x0 0x100>;
            interrupts = <GIC_SPI 281 IRQ_TYPE_LEVEL_HIGH>;
            clocks = <&cru PCLK_GPIO4>, <&cru DBCLK_GPIO4>;

            gpio-controller;
            #gpio-cells = <2>;
            interrupt-controller;
            #interrupt-cells = <2>;
        };
    };
};
```

Le fichier `arch/arm64/boot/dts/rockchip/rk3588s-pinctrl.dtsi` est également inclus dans rk3588s.dtsi.

### 3.1 Créer des instances pinctrl {#31-create-pinctrl-instances}

rk3588s-pinctrl.dtsi énumère déjà toutes les instances RK3588s IOMUX ; les modules n'ont normalement pas besoin de créer de nouvelles instances. Les nouvelles instances doivent suivre ces règles :

1. Placez-le sous le nœud de la pinctrl.

2. Ajoutez-le dans la fonction + forme de groupe.

3. La fonction + format de groupe est:

```text
function {
    group {
        rockchip,pin = <bank gpio func &ref>;
    };
};
```

4. Suivez les autres règles de base du DTS.

### 3.2 Pinctrl de référence {#32-reference-pinctrl}

Un module de référence pinctrl à travers pinctrl-names et pinctrl-0, reliant le module au pilote pinctrl. Exemple RK3588 uart2 :

```text
{
    uart2: serial@feb50000 {
        compatible = "rockchip,rk3588-uart", "snps,dw-apb-uart";
        reg = <0x0 0xfeb50000 0x0 0x100>;
        interrupts = <GIC_SPI 333 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&cru SCLK_UART2>, <&cru PCLK_UART2>;
        clock-names = "baudclk", "apb_pclk";
        reg-shift = <2>;
        reg-io-width = <4>;
        dmas = <&dmac0 10>, <&dmac0 11>;
        pinctrl-names = "default";
        pinctrl-0 = <&uart2m1_xfer>;
        status = "disabled";
    };
};
```

uart2m1_xfer est un groupe pinctrl. Un module peut faire référence à plusieurs groupes simultanément. Exemple de RK3588 pdm1 :

```text
{
    pdm1: pdm@fe4c0000 {
        compatible = "rockchip,rk3588-pdm";
        reg = <0x0 0xfe4c0000 0x0 0x1000>;
        clocks = <&cru MCLK_PDM1>, <&cru HCLK_PDM1>;
        clock-names = "pdm_clk", "pdm_hclk";
        assigned-clocks = <&cru MCLK_PDM1>;
        assigned-clock-parents = <&cru PLL_AUPLL>;
        dmas = <&dmac1 4>;
        dma-names = "rx";
        power-domains = <&power RK3588_PD_AUDIO>;
        pinctrl-names = "default";
        pinctrl-0 = <&pdm1m0_clk
                 &pdm1m0_clk1
                 &pdm1m0_sdi0
                 &pdm1m0_sdi1
                 &pdm1m0_sdi2
                 &pdm1m0_sdi3>;
/* 等同于如下写法 */
/*
 *      pinctrl-0 = <&pdm1m0_clk>,
 *                  <&pdm1m0_clk1>,
 *                  <&pdm1m0_sdi0>,
 *                  <&pdm1m0_sdi1>,
 *                  <&pdm1m0_sdi2>,
 *                  <&pdm1m0_sdi3>;
 */
        #sound-dai-cells = <0>;
        status = "disabled";
    };
};
```

pinctrl-names prend en charge plusieurs états. Pinctrl définit quatre états standard :

```text
#define PINCTRL_STATE_DEFAULT "default"
#define PINCTRL_STATE_INIT "init"
#define PINCTRL_STATE_IDLE "idle"
#define PINCTRL_STATE_SLEEP "sleep"
```

La parenthèse source indique que si la sonde choisit un autre état, elle ne retournera pas à « init »; cette formulation est conservée pour vérification. les noms pinctrl peuvent être personnalisés et doivent être appariés et analysés par le pilote. Exemple de RK3588 pwm4 :

```text
{
    pwm4: pwm@febd0000 {
        compatible = "rockchip,rk3588-pwm", "rockchip,rk3328-pwm";
        reg = <0x0 0xfebd0000 0x0 0x10>;
        #pwm-cells = <3>;
        pinctrl-names = "active";
        pinctrl-0 = <&pwm4m0_pins>;
        clocks = <&cru CLK_PWM1>, <&cru PCLK_PWM1>;
        clock-names = "pwm", "pclk";
        status = "disabled";
    };
};
```

## 4 FAQ {#4-faq}

### 4.1 Configurer IOMUX à partir de l'espace utilisateur {#41-configure-iomux-from-userspace}

iomux est un binaire construit par gcc qui utilise ioctl sur le périphérique rockchip-pinctrl pour définir ou lire la valeur actuelle IOMUX. Construire :

```text
gcc tools/testing/selftests/rkpinctrl/iomux.c -o iomux
```

Exemple d'utilisation : définissez GPIO0_B7 à func1.

```text
[root@RK3588:/]# iomux 0 15 1
```

Exemple : lire la valeur actuelle de GPIO0_B7 IOMUX.

```text
[root@RK3588:/]# iomux 0 15
mux get (GPIO0-15) = 1
```

### 4.2 Définir un niveau GPIO {#42-set-a-gpio-level}

Un GPIO peut ne pas appartenir à un module particulier, mais plutôt agir comme un interrupteur de puissance, nécessitant un niveau élevé ou bas le plus tôt possible pendant le démarrage. Utilisez "fixé au régulateur", normalement utilisé pour un régulateur à tension fixe ou un commuté par un GPIO. Exemple: configurer GPIO2_A1 haut.

```text
/ {
    foo_name: foo-name {
        compatible = "regulator-fixed";
        pinctrl-names = "default";
        pinctrl-0 = <&gpio_foo>;
        regulator-name = "vcc-foo";
        regulator-always-on;
    };
};

&pinctrl {
    gpio-foo {
        gpio_foo: gpio-foo {
            rockchip,pins = <2 RK_PA1 RK_FUNC_GPIO &pcfg_output_high>;
        };
    };
};
```

### 4.3 Le module pinctrl-0 n'a aucun effet {#43-module-pinctrl-0-has-no-effect}

Les modules utilisent normalement les noms pinctrl et pinctrl-0 pour configurer les IOMUX ou IOCONFIG par défaut, mais ces propriétés ne peuvent pas être ajoutées indifféremment à tous les nœuds. Un module invoqué par driver_probe_device peut les utiliser. Pour débogage, ajouter la logation à pinctrl_bind_pins dans `drivers/base/dd.c` pour inspecter les appels.

{% endraw %}
