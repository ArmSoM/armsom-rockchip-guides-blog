---
title: 'Rockchip RK805 PMIC Developer Guide: Puissance, DTS et débogage'
description: 'Guide du développeur de la puce de roche RK805 PMIC: Puissance, DTS et débogage — V1.1.1'
excerpt: 'Guide du développeur de la puce de roche RK805 PMIC: Puissance, DTS et débogage — V1.1.1'
translation_key: 118-rockchip-rk805-pmic
slug: 118-rockchip-rk805-pmic
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK805
- PMIC
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Source RK-KF-YF-127 V1.1.1, RK805, Linux 3.10 / 4.4 / 4.19. Couvre les sous-modules, concepts, fonctions, DTS et diagnostic de problèmes. Référence de la plate-forme uniquement : vérifier la carte ArmSoM PMIC, SoC, SDK/BSP, noyau, fournitures et câblage. Aucune validation matérielle ArmSoM. Seule une source chinoise est disponible; les quatre langues utilisent les chiffres originaux, y compris les étiquettes en anglais. Aucun PDF anglais correspondant n'existe dans ce lot. Les commandes matérielles sont documentées, non exécutées.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

<!-- cn PDF p.4 -->

## 1. Les bases {#1-basics}

<!-- cn PDF p.4 -->

### 1.1 Aperçu {#11-overview}

<!-- cn PDF p.4 -->

RK805 est un PCM haute performance intégrant 4 DCDC à courant élevé, 3 LDO, 1 RTC et séquençage réglable. Les alimentations du système sont généralement DCDC ou LDO; leurs caractéristiques suivent (consulter les références détaillées séparément).

<!-- cn PDF p.4 -->

1. DCDC : rendement élevé à de grandes différences de tension d'entrée/sortie, mais ondule et coût élevés; adapté pour les grandes différences de tension et les charges de courant élevées. PWM a une bonne réponse transitoire d'ondule mais moins efficace; PFM est efficace mais a une capacité de charge limitée.

<!-- cn PDF p.4 -->

2. LDO: faible rendement à de grandes différences de tension et faible coût. Par exemple, une sortie LDO 1.1V peut être fournie à partir du DCDC VCCIO_3.3V pour améliorer l'efficacité. Lorsque le circuit le permet, alimenter le LDO à partir d'une sortie DCDC, en tenant compte du séquençage de puissance.

<!-- cn PDF p.4 -->

### 1.2 Fonctions {#12-functions}

<!-- cn PDF p.4 -->

Les fonctions RK805 peuvent être regroupées en quatre parties :

<!-- cn PDF p.4 -->

1. Régulateur: contrôle chaque état de puissance DCDC/LDO.

<!-- cn PDF p.4 -->

2. RTC: chronométrage et minuteries.

<!-- cn PDF p.4 -->

3. GPIO: out1 et out2 sont des broches de sortie push-pull, utilisables comme GPIO ordinaires mais uniquement en sortie.

<!-- cn PDF p.4 -->

4. Pwrkey: détectez la pression/la sortie du bouton de puissance, en sauvegardant un AP GPIO.

<!-- cn PDF p.5 -->

### 1.3 Fonctions de la broche à puce {#13-chip-pin-functions}

<!-- cn PDF p.5 -->

![Figure originale du PDF chinois — p.5](/docs/rockchip-rk805-pmic/assets/cn-p005-figure-01.webp)

* Figure originale tirée du PDF chinois — p.5*

<!-- cn PDF p.5 -->

Faites une attention particulière au SLEEP et à l'INT dans la description suivante.

<!-- cn PDF p.5 -->

![Figure originale du PDF chinois — p.5](/docs/rockchip-rk805-pmic/assets/cn-p005-figure-02.webp)

* Figure originale tirée du PDF chinois — p.5*

<!-- cn PDF p.6 -->

![Figure originale du PDF chinois — p.6](/docs/rockchip-rk805-pmic/assets/cn-p006-figure-01.webp)

* Figure originale tirée du PDF chinois — p.6*

<!-- cn PDF p.6 -->

Définition des broches (ligne transcrite par ligne à partir des figures ci-dessus; noms de sources et marqueurs d'entrées/sorties retenus)

| - Non, pas d'épingle. | Nom de la broche | Descriptif |
| --- | --- | --- |
| 1 | EN | Puissance active/arrêt, haute, interne 800k traction au sol |
| 2 | SLEEP | Entrée de commande du mode sommeil |
| 3 | LDO1 | Sortie LDO1 |
| 4 | VCC5 | Alimentation en LDO1/2 |
| 5 | LDO2 | Sortie LDO2 |
| 6 | INT | Pin de requête intermittent, égout ouvert |
| 7 | SCL | Entrée de l'horloge I2C |
| 8 | SDA | Entrée et sortie des données I2C |
| 9 | RESETB | Reset pin après l'alimentation, actif bas |
| 10 | FB2 | Tension de retour de sortie de $2 |
| 11 | SW2 | Nœud de commutation de $2 |
| 12 | VCC2 | Alimentation en énergie de 2 dollars |
| 13 | VCC1 | Alimentation électrique de 1 dollar |
| 14 | SW1 | Nœud de commutation de $1 |
| 15 | FB1 | Tension de retour de sortie de $1 |
| 16 | OUT1 | Ping de sortie numérique générale1, sortie CMOS, haut niveau est VFB4 |
| 17 | OUT2 | Ping de sortie numérique générale2, sortie CMOS, haut niveau est VFB4 |
| 18 | XIN | 32.768KHz entrée oscillateur cristal |
| 19 | XOUT | 32.768KHz sortie oscillateur cristal |
| 20 | VREF | Tension de référence interne |
| 21 | REFGND | Base de référence |
| 22 | VCCA | Alimentation électrique du contrôleur |
| 23 | VCC6 | Alimentation en LDO3 |
| 24 | LDO3 | Sortie LDO3 |
| 25 | CLK32K | Sortie horloge 32.768KHz, égout ouvert |
| 26 | FB4 | Tension de retour de sortie de $4 |
| 27 | SW4 | Nœud de commutation de $4 |
| 28 | VCC4 | Alimentation en énergie de 4 dollars |
| 29 | VCC3 | Alimentation en énergie de 3 dollars |
| 30 | SW3 | Nœud de commutation de $3 |
| 31 | FB3 | Tension de retour de sortie de $3 |
| 32 | PWRON | Puissance sur entrée clé, faible actif, traction interne de 17k à VCCA |
| Plaquette exposée | Terrain exposé | Sol |

### 1.4 Concepts importants {#14-important-concepts}

<!-- cn PDF p.6 -->

I2C 7-bit adresse de l'esclave: 0x18. Le PICM a trois modes de fonctionnement.

<!-- cn PDF p.6 -->

1. Mode normal: pendant le fonctionnement normal du système, le mode PICM est en mode normal et pmic_sleep est faible.

<!-- cn PDF p.6 -->

2. Mode sommeil : pour minimiser la puissance de veille, le PMIC réduit sa propre consommation, réduit les tensions de sortie sélectionnées ou éteindre les sorties selon les besoins du produit. AP configure pmic_sleep pour dormir via I2C, puis le soulève pour entrer dans le sommeil. Sur le réveil SoC, il retourne bas et le PMIC sort du sommeil.

<!-- cn PDF p.6 -->

3. Mode d'arrêt : AP configure pmic_sleep pour l'arrêt via I2C et le fait passer pour éteindre tout le système.

- pmic_sleep: faible signifie fonctionnement normal; haute sélection le sommeil ou l'arrêt.
- pmic_int : normalement élevé, faible en interruption et reste bas jusqu'à ce qu'il soit manipulé.
- out1/out2: sortie GPIO générale à poussoir seulement.
- pmic_pwron : connectez le bouton d'alimentation ; le pilote détecte la pression/la sortie.
- DCDC prend en charge PWM (force PWM), PFM et AUTO basculement entre eux. AUTO est efficace mais a une réponse transitoire plus faible en ondulation. Pour la stabilité, l'exécution utilise PWM et le sommeil utilise AUTO PWM/PFM.
- Réglage de la tension DCDC3:

<!-- cn PDF p.7 -->

La tension DCDC3 ne peut être modifiée par des registres, uniquement par des résistances de diviseurs externes. Changez le matériel périphérique si nécessaire; Rockchip l'utilise généralement pour VCC_DDR. Les plages de réglage DCDC/LDO suivent.

<!-- cn PDF p.7 -->

1. La plage de tension du DCDC est discontinue:

<!-- cn PDF p.7 -->

| Plage de tension (V) | Étape(mV) | Valeurs(V) |
| --- | --- | --- |
| 0.7125 ~ 1.45 | 12.5 | 0.7125、0.725、0.737.5、 ......、1.45 |
| 1.8 ~ 2.2 | 200 | 1.8、 2.0、2.2 |
| 2.3 | Aucun | 2.3 |

<!-- cn PDF p.7 -->

2. La plage de tension LDO est continue:

<!-- cn PDF p.7 -->

| Plage de tension (V) | Étape(mV) | Valeurs(V) |
| --- | --- | --- |
| 0.8 ~ 3.4 | 100 | 0.8、 0.9、1.0、1.1、 1.2、 ...... 3.4 |

<!-- cn PDF p.7 -->

### 1.5 Conditions et séquence de mise en marche {#15-power-on-conditions-and-sequence}

<!-- cn PDF p.7 -->

1. Puissance: toute condition suffit: la EN passe de faible à élevée; la EN reste élevée et l'alarme du CCF se déclenche; la EN reste élevée et PWRON est pressé.

<!-- cn PDF p.7 -->

2. Différentes plateformes SoC peuvent nécessiter différentes séquences d'alimentation. Consultez la dernière fiche technique pour les séquences disponibles suivantes.

<!-- cn PDF p.7 -->

![Figure originale du PDF chinois — p.7](/docs/rockchip-rk805-pmic/assets/cn-p007-figure-01.webp)

* Figure originale tirée du PDF chinois — p.7*

<!-- cn PDF p.8 -->

Transcrire la source de l'information de façon modifiable Tableau 4-1 : RK805-0 AP=Null, BOOT(OTP)=0; RK805-1 AP=RK3228, BOOT(OTP)=1; RK805-2 AP=RK1108, BOOT(OTP)=1.

| Sortie | Plage de tension (étape) | Courant max | Tension / séquence RK805-0 | Tension / séquence RK805-1 | Tension / séquence RK805-2 |
| --- | --- | --- | --- | --- | --- |
| BUCK1 | 0.7125V–1.45V (12.5mV) / 1.8V / 2V / 2.2V / 2.3V | 2.5A | 1.0V / 2 | 1.1V / 2 | 1.0V / 2 |
| BUCK2 | 0.7125V–1.45V (12.5mV) / 1.8V / 2V / 2.2V / 2.3V | 2.5A | 1.0V / 2 | 1.1V / 2 | 1.0V / X |
| BUCK3 | Set par résistances externes | 1.5A | X / 3 | X / 3 | X / 3 |
| BUCK4 | 0.8V–3.5V (0.1V) | 1.5A | 3.3V / 5 | 3.3V / 5 | 3.3V / 5 |
| LDO1 | 0.8V–3.4V (0.1V) | 300mA | 1.0V / 1 | 1.8V / 4 | 1.0V / 1 |
| LDO2 | 0.8V–3.4V (0.1V) | 300mA | 1.8V / 4 | 1.8V / 4 | 1.8V / 4 |
| LDO3 | 0.8V–3.4V (0.1V) | 100mA | 1.0V / 1 | 1.0V / 1 | 1.0V / 1 |
| RESETB |  |  | X / 8 | X / 10 | X / 10 |

## 2. Configuration {#2-configuration}

<!-- cn PDF p.8 -->

### 2.1 pilote et menuconfig {#21-driver-and-menuconfig}

<!-- cn PDF p.8 -->

Configuration du noyau 3.10. RK805 réutilise le pilote RK816:

<!-- cn PDF p.8 -->

```text
drivers/mfd/rk816.c
drivers/input/misc/rk816-pwrkey.c
drivers/rtc/rtc-rk816.c
drivers/gpio/gpio-rk816.c
drivers/regulator/rk816-regulator.c
```

<!-- cn PDF p.8 -->

Options de menuconfig correspondantes :

<!-- cn PDF p.8 -->

```text
CONFIG_MFD_RK816
CONFIG_GPIO_RK816
CONFIG_RTC_RK816
CONFIG_REGULATOR_RK816
CONFIG_INPUT_RK816_PWRKEY
```

<!-- cn PDF p.8 -->

Configuration du noyau 4.4. Fichiers pilotes RK805 :

<!-- cn PDF p.8 -->

```text
drivers/mfd/rk808.c
drivers/input/misc/rk8xx-pwrkey.c
drivers/rtc/rtc-rk808.c
drivers/gpio/gpio-rk8xx.c
drivers/regulator/rk818-regulator.c
drivers/clk/clk-rk808.c
```

<!-- cn PDF p.8 -->

Options de menuconfig correspondantes :

<!-- cn PDF p.8 -->

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_GPIO_RK8XX
CONFIG_REGULATOR_RK818
CONFIG_INPUT_RK8XX_PWRKEY
CONFIG_COMMON_CLK_RK808
```

<!-- cn PDF p.8 -->

Configuration du noyau 4.19. Fichiers pilotes RK805 :

<!-- cn PDF p.9 -->

```text
drivers/mfd/rk808.c
drivers/input/misc/rk805-pwrkey.c       // 跟4.4内核不同
drivers/rtc/rtc-rk808.c
drivers/pinctrl/pinctrl-rk805.c         // 跟4.4内核不同
drivers/regulator/rk808-regulator.c     // 跟4.4内核不同
drivers/clk/clk-rk808.c
```

<!-- cn PDF p.9 -->

Options de menuconfig correspondantes :

<!-- cn PDF p.9 -->

```text
CONFIG_MFD_RK808
CONFIG_RTC_RK808
CONFIG_PINCTRL_RK805
CONFIG_REGULATOR_RK808
CONFIG_INPUT_RK805_PWRKEY
CONFIG_COMMON_CLK_RK808
```

<!-- cn PDF p.9 -->

### 2.2 Configuration des DTS {#22-dts-configuration}

<!-- cn PDF p.9 -->

Amandes 3.10 DTS comprend l'attache I2C, le noeud principal, le régulateur, la rtc et l'alimentation.

<!-- cn PDF p.9 -->

```text
&i2c1 {
    rk805: rk805@18 {
        reg = <0x18>;
        status = "okay";
    };
};

#include "../../../arm/boot/dts/rk805.dtsi"
&rk805 {
    gpios = <&gpio2 GPIO_A6 GPIO_ACTIVE_HIGH>, <&gpio2 GPIO_D2 GPIO_ACTIVE_LOW>;
    rk805,system-power-controller;
    gpio-controller;
    #gpio-cells = <2>;

    rtc {
        status = "disabled";
    };

    regulators {
        rk805_dcdc1_reg: regulator@0 {
            regulator-name = "vdd_logic";
            regulator-min-microvolt = <700000>;
            regulator-max-microvolt = <1500000>;
            regulator-initial-mode = <0x1>;
            regulator-initial-state = <3>;
            regulator-boot-on;
            regulator-always-on;
            regulator-state-mem {
                regulator-state-mode = <0x2>;
                regulator-state-enabled;
                regulator-state-uv = <1000000>;
            };
        };
        rk805_dcdc2_reg: regulator@1 {
                    .............
        };
        rk805_dcdc3_reg: regulator@2 {
                    .............
        };
        .................................
    };
};
```

<!-- cn PDF p.10 -->

1. Joindre le nœud rk805 complet sous son noeud I2C et définir l'état = "OK".

<!-- cn PDF p.10 -->

2. Noeud principal: les éléments suivants ne doivent pas être modifiés.

<!-- cn PDF p.10 -->

```text
rk805,system-power-controller：声明RK805具备管理系统下电的功能；
gpio-controller：声明RK805具有GPIO的功能；
#gpio-cells：使⽤者引⽤RK805的GPIO时需要指定的参数个数;
```

<!-- cn PDF p.10 -->

Pour référencer un RK805 GPIO, utilisez gpios = <&rk805 0 GPIO_ACTIVE_LOW>;. Le paramètre 1 est fixe &rk805; le paramètre 2 est 0 (out1) ou 1 (out2) ; le paramètre 3 est la polarité. Les gpios modifiables dans le nœud principal spécifient pmic_int d'abord et pmic_sleep de seconde.

<!-- cn PDF p.10 -->

3. Propriétés du régulateur:

- nom du régulateur: nom de l'alimentation, de préférence correspondant au schéma; jumelé par regulator_get.
- régulateur-min-microvolt / régulateur-max-microvolt: tension d'exécution minimale/maximum.
- mode régulateur-initial-mode: mode DCDC d'exécution, généralement 1; 1 force pwm, 2 auto pwm/pfm.
- d'un régulateur-mode état: mode DCDC de sommeil, généralement 2; mêmes valeurs.
- régulateur-état initial: mode de suspension, doit être 3.
- régulateur-boot-on: activer lors de l'enregistrement.
- d'un régulateur à l'autre: interdire l'arrêt des opérations et permettre l'enregistrement.
- d'un régulateur-facile : garder le moteur dans le sommeil; remplacer par un régulateur-état-disable pour éteindre.
- régulateur-état-uv: tension de veille lorsque le sommeil ne coupe pas la puissance.

<!-- cn PDF p.11 -->

Lorsque le régulateur-min-microvolt et le régulateur-max-microvolt sont égaux, l'enregistrement détermine automatiquement cette tension et permet l'alimentation. le régulateur-boot-on ou le régulateur-toujours-on provoque également automatiquement l'activation : limites égales fixent la tension spécifiée; limites inégales maintiennent la tension de puissance du matériel par défaut PMIC.

<!-- cn PDF p.11 -->

4. RTC : pour désactiver le RTC, par exemple dans un produit de boîte, ajoutez son noeud et définissez explicitement l'état = "désactivé". Pour l'activer, supprimez l'ensemble du nœud du RTC ou défini l'état = "OK".

<!-- cn PDF p.11 -->

5. Puissance

<!-- cn PDF p.11 -->

```text
gpio_poweroff {
    compatible = "gpio-poweroff";
    gpios = <&gpio2 GPIO_D2 GPIO_ACTIVE_HIGH>;
    status = "okay";
};
```

<!-- cn PDF p.11 -->

RK805 active l'ensemble du PCIM en soulevant pmic_sleep. Ajoutez ce nœud sous la racine; gpios est modifiable et identifie pmic_sleep.

<!-- cn PDF p.11 -->

Amandes 4.4 DTS comprend l'attache I2C, noeud principal, rtc, pwrkey, gpio et régulateur.

<!-- cn PDF p.11 -->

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
    rk805: rk805@18 {
        compatible = "rockchip,rk805";
        status = "okay";
        reg = <0x18>;
        interrupt-parent = <&gpio2>;
        interrupts = <6 IRQ_TYPE_LEVEL_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&pmic_int_l>;
        rockchip,system-power-controller;
        wakeup-source;
        gpio-controller;
        #gpio-cells = <2>;
        rtc {
            status = "disabled";
        };
        pwrkey {
            status = "disabled";
        };
        gpio {
            status = "okay";
        };
        regulators {
            compatible = "rk805-regulator";
            status = "okay";
            #address-cells = <1>;
            #size-cells = <0>;
            vdd_logic: RK805_DCDC1@0 {
                regulator-compatible = "RK805_DCDC1";
                regulator-name = "vdd_logic";
                regulator-init-microvolt = <1100000>;
                regulator-min-microvolt = <712500>;
                regulator-max-microvolt = <1450000>;
                regulator-initial-mode = <0x1>;
                regulator-ramp-delay = <12500>;
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-mode = <0x2>;
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <1000000>;
                };
            };

            vdd_arm: RK805_DCDC2@1 {
                .................
            };
            vcc_ddr: RK805_DCDC3@2 {
                .................
            };
            .............................
        };
    };
};
```

<!-- cn PDF p.12 -->

1. Joindre le nœud rk805 complet sous son noeud I2C et définir l'état = "OK".

<!-- cn PDF p.12 -->

2. Noeud principal: les éléments suivants ne doivent pas être modifiés.

<!-- cn PDF p.12 -->

```text
compatible = "rockchip,rk805";
reg = <0x18>;
rockchip,system-power-controller;
wakeup-source;
gpio-controller;
#gpio-cells = <2>;
```

<!-- cn PDF p.12 -->

Les champs modifiables suivent les règles de pinctrl :

<!-- cn PDF p.13 -->

interruption-parent: contrôleur GPIO possédant pmic_int; interruptions: indice de broche et polarité au sein de ce contrôleur; pinctrl-names: fixe "default"; pinctrl-0: référence à pmic_int définie dans pinctrl.

<!-- cn PDF p.13 -->

3. rtc, pwrkey, gpio: si sélectionné dans menuconfig mais pas nécessaire, ajouter les nœuds DTS correspondants avec statut = "désactivé". Les pilotes restent désactivés; les journaux d'erreur de démarrage peuvent apparaître et peuvent être ignorés. Pour activer, supprimer le noeud correspondant ou l'état d'utilisation = "OKY".

<!-- cn PDF p.13 -->

4. Régulateur:

- compatible avec le régulateur : nom de la correspondance d'enregistrement; ne peut pas changer, ou le chargement échoue.
- nom-régulateur: nom de la fourniture, de préférence correspondant au matériel; regulator_get l'utilise.
- régulateur-init-microvolt: tension initiale u-boot, inefficace dans le noyau.
- régulateur-min-microvolt / régulateur-max-microvolt: durée d'exécution minimale/maximum.
- mode régulateur-initial-mode: mode DCDC d'exécution, généralement 1; 1 force pwm, 2 auto pwm/pfm.
- mode régulateur: mode DCDC sommeil, généralement 2; mêmes valeurs.
- régulateur-état initial: mode de suspension, doit être 3.
- régulateur-boot-on: activer lors de l'enregistrement.
- d'un régulateur à l'autre: interdire l'arrêt des opérations et permettre l'enregistrement.
- régulateur-ramp-relais: temps de montée de tension DCDC, fixe 12500.
- régulateur-sur-en-suspend: garder l'énergie pendant le sommeil; remplacer par régulateur-en-suspend pour éteindre.
- régulateur-suspend-microvolt: tension de veille si la puissance reste allumée.

<!-- cn PDF p.13 -->

Kernel 4.19: suivre le 4.4 DTS. Différence: le nœud enfant gpio n'est plus nécessaire, mais d'autres modules renvoient toujours les broches RK805 avec gpios = <&rk805 0 GPIO_ACTIVE_LOW>;.

<!-- cn PDF p.13 -->

### 2.3 Interfaces fonctionnelles {#23-function-interfaces}

<!-- cn PDF p.13 -->

Les interfaces suivantes couvrent le régulateur ordinaire marche/arrêt, la tension de réglage et la lecture.

<!-- cn PDF p.13 -->

1. Obtenir régulateur: régulateur de structure *regulator_get(appareil de construction *dev, const char *id). dev peut être NULL; id correspond au nom du régulateur dans DTS.

<!-- cn PDF p.13 -->

2. Sortie: vide regulator_put(régulateur de structure *régulateur)

<!-- cn PDF p.14 -->

3. Activer : int regulator_enable(régulateur de structure *régulateur)

<!-- cn PDF p.14 -->

4. Désactiver: int regulator_disable(régulateur de structure *régulateur)

<!-- cn PDF p.14 -->

5. Tension de lecture: int regulator_get_voltage(régulateur de structure *régulateur)

<!-- cn PDF p.14 -->

6. Réglage tension: int regulator_set_voltage(régulateur de structure *régulateur, int min_uV, int max_uV). L'appelant doit s'assurer que min_uV = max_uV.

<!-- cn PDF p.14 -->

7. Exemple

<!-- cn PDF p.14 -->

```text
struct regulator *rdev_logic;

rdev_logic = regulator_get(NULL, "vdd_logic");          // 获取vdd_logic
regulator_enable(rdev_logic);                           // 使能vdd_logic
regulator_set_voltage(rdev_logic, 1100000, 1100000);    // 设置电压1.1v
regulator_disable(rdev_logic);                          // 关闭vdd_logic
regulator_put(rdev_logic);                              // 释放vdd_logic
```

<!-- cn PDF p.14 -->

Les noyaux 4.4 et 4.19 fournissent également des interfaces devm_ régulateur pour la gestion des ressources allouées.

<!-- cn PDF p.14 -->

## 3. Déboguement {#3-debugging}

<!-- cn PDF p.14 -->

### 3.1 Amandes 3.10 {#31-kernel-310}

<!-- cn PDF p.14 -->

La logique d'utilisation du pilote PICM est simple; la configuration finale du registre est cruciale. Inspect RK805 enregistre par /sys/rk816/rk816_test. Lire: `echo r [addr] > /sys/rk816/rk816_test`. Écrivez: `echo w [addr] [value] > /sys/rk816/rk816_test`. Exemple: `echo r 0x2f > /sys/rk816/rk816_test` lit le registre 0x2f, affiché comme 0x9b.

<!-- cn PDF p.14 -->

![Figure originale du PDF chinois — p.14](/docs/rockchip-rk805-pmic/assets/cn-p014-figure-01.webp)

Transcription du contenu lisible source-image (exemple source; fragments de bords clippés illisibles ne sont pas devinés):

```text
1|shell@rk3228h:/ # echo r 0x2f > /sys/rk816/rk816_test
[  283.091704]  [2:             sh:  618] ------zhangqing: get cmd = r
[  283.091766]  [2:             sh:  618] CMD : r 2f
[  283.091914]  [2:             sh:  618]
[  283.091914]  [2:             sh:  618] 2f 9b
```

*Figure originale du PDF chinois — p.14*

<!-- cn PDF p.14 -->

`echo w 0x2f 0x9c > /sys/rk816/rk816_test` set register 0x2f à 0x9c.

<!-- cn PDF p.15 -->

Relisez après avoir écrit pour confirmer le succès.

<!-- cn PDF p.15 -->

![Figure originale du PDF chinois — p.15](/docs/rockchip-rk805-pmic/assets/cn-p015-figure-01.webp)

Transcription du contenu lisible source-image (exemple source; fragments de bords clippés illisibles ne sont pas devinés):

```text
1|shell@rk3228h:/ # echo r 0x2f > /sys/rk816/rk816_test
[  283.091704]  [2:             sh:  618] ------zhangqing: get cmd = r
[  283.091766]  [2:             sh:  618] CMD : r 2f
[  283.091914]  [2:             sh:  618]
[  283.091914]  [2:             sh:  618] 2f 9b
```

* Figure originale tirée du PDF chinois — p.15*

<!-- cn PDF p.15 -->

### 3.2 Amandes 4.4 {#32-kernel-44}

<!-- cn PDF p.15 -->

La syntaxe des commandes correspond au noyau 3.10, mais le noyau 4.4 utilise /sys/rk8xx/rk8xx_dbg.

<!-- cn PDF p.15 -->

### 3.3 Amandes 4.19 {#33-kernel-419}

<!-- cn PDF p.15 -->

Se référer aux commandes du noyau 4.4.

Note éditoriale : la table de tension source contient 0,737.5, une typo apparente conservée sans deviner une correction. Les captures d'écran enregistrées sont des exemples sources, et non des mesures ArmSoM.

{% endraw %}
