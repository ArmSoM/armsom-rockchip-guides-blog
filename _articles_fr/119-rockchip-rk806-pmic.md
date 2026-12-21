---
title: 'Rockchip RK806 PMIC Developer Guide: Puissance, DTS et débogage'
description: 'Rockchip RK806 PMIC Developer Guide: Puissance, DTS et débogage — V1.0.0'
excerpt: 'Rockchip RK806 PMIC Developer Guide: Puissance, DTS et débogage — V1.0.0'
translation_key: 119-rockchip-rk806-pmic
slug: 119-rockchip-rk806-pmic
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK806
- PMIC
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Source RK-KF-YF-199 V1.0.0, RK806, Linux 5.10. Couvre les sous-modules, concepts, fonctions, DTS et diagnostic de problèmes. Référence de la plate-forme uniquement : vérifier la carte ArmSoM PMIC, SoC, SDK/BSP, noyau, fournitures et câblage. Aucune validation matérielle ArmSoM. Seule une source chinoise est disponible; les quatre langues utilisent les chiffres originaux, y compris les étiquettes en anglais. Aucun PDF anglais correspondant n'existe dans ce lot. Les commandes matérielles sont documentées, non exécutées.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

<!-- cn PDF p.4 -->

## 1. Les bases {#1-basics}

<!-- cn PDF p.4 -->

### 1.1 Aperçu {#11-overview}

<!-- cn PDF p.4 -->

RK806 intègre 10 DCDC à haute tension, 5 NLDO, 6 PLDO et un séquençage réglable. Les alimentations du système sont généralement DCDC et LDO, avec les propriétés suivantes (consulter les références détaillées séparément).

<!-- cn PDF p.4 -->

1. DCDC : rendement élevé à de grandes différences de tension d'entrée/sortie, mais ondule et coût élevés; adapté pour les grandes différences de tension et les charges de courant élevées. PWM a une bonne réponse transitoire d'ondule mais moins efficace; PFM est efficace mais a une capacité de charge limitée.

<!-- cn PDF p.4 -->

2. PLDO: comme les précédents LDOs PMIC, entrée minimum 2.0V et maximum 5.5V.

<!-- cn PDF p.4 -->

3. NLDO: prend en charge des tensions d'entrée/sortie faibles et une perte moindre, par exemple 1.1V entrée et 0.9V sortie.

<!-- cn PDF p.4 -->

### 1.2 Fonctions {#12-functions}

<!-- cn PDF p.4 -->

Les fonctions RK806 se divisent en trois groupes :

<!-- cn PDF p.4 -->

1. Régulateur: contrôle chaque état de puissance DCDC/LDO.

<!-- cn PDF p.4 -->

2. GPIO : trois OIR peuvent mettre l'ensemble du PMIC en attente, contrôler indépendamment les disponibilités assignées ou servir de GPIO ordinaires.

<!-- cn PDF p.4 -->

3. Pwrkey: détectez la pression de bouton de puissance/libérer et enregistrez un AP GPIO.

<!-- cn PDF p.5 -->

### 1.3 Fonctions de la broche à puce {#13-chip-pin-functions}

<!-- cn PDF p.5 -->

![Figure originale du PDF chinois — p.5](/docs/rockchip-rk806-pmic/assets/cn-p005-figure-01.webp)

* Figure originale tirée du PDF chinois — p.5*

<!-- cn PDF p.5 -->

Faites une attention particulière au SLEEP et à l'INT dans la description suivante.

<!-- cn PDF p.6 -->

![Figure originale du PDF chinois — p.6](/docs/rockchip-rk806-pmic/assets/cn-p006-figure-01.webp)

* Figure originale tirée du PDF chinois — p.6*

<!-- cn PDF p.7 -->

![Figure originale du PDF chinois — p.7](/docs/rockchip-rk806-pmic/assets/cn-p007-figure-01.webp)

* Figure originale tirée du PDF chinois — p.7*

<!-- cn PDF p.7 -->

Définition des broches (ligne transcrite par ligne à partir des figures ci-dessus; noms de sources et marqueurs d'entrées/sorties retenus)

| - Non, pas d'épingle. | Nom de la broche | Descriptif | I/O |
| --- | --- | --- | --- |
| 1 | VCC9 | Alimentation en énergie de 9 dollars | I |
| 2 | SYNC | Signal de synchronisation maître/esclave | I/O |
| 3 | SYNC_CLK | 32k synchronisation clk | I/O |
| 4 | PWRON | Puissance sur la clé; traction interne environ 45K | I |
| 5 | VOUT8 | Tension de retour de sortie de $8 | O |
| 6 | SW8 | Nœud de commutation de $8 | O |
| 7 | VCC8 | Alimentation en énergie de 8 $ | I |
| 8 | NLDO5 | Sortie NMOS LDO5 | O |
| 9 | VCC14 | Alimentation en NLDO3/4/5 | I |
| 10 | NLDO4 | Sortie NMOS LDO4 | O |
| 11 | NLDO3 | Sortie NMOS LDO3 | O |
| 12 | NLDO2 | Sortie NMOS LDO2 | O |
| 13 | VCC13 | Alimentation en NLDO1/2 | I |
| 14 | NLDO1 | Sortie NMOS LDO1 | O |
| 15 | MOSI/SCL | SPI MOSI, I2C SCL | I/O |
| 16 | MISO/SDA/PWRCRTL3 | SPI MISO, I2C SDA, PWRCRTL3 contrôle | I/O |
| 17 | CLK | CLK SPI | O |
| 18 | CS | Sélectionnez I2C/SPI; connecté à VCCA sélectionne I2C | I |
| 19 | INT | Interruption | O |
| 20 | VCCIO/PLDO6 | PMOS LDO6 sortie; VCCIO pour interface SPI/I2C | O |
| 21 | VCCA | Alimentation analogique; alimentation électrique de PLDO6 et logique du système | I |
| 22 | VCC4 | Alimentation en énergie de 4 dollars | I |
| 23 | SW4 | Nœud de commutation de $4 | O |
| 24 | VOUT4 | Tension de retour de sortie de $4 | O |
| 25 | VOUT10 | Tension de retour de sortie de $10 | O |
| 26 | SW10 | Nœud de commutation de $10 | O |
| 27 | VCC10 | Alimentation en énergie de 10 $ | I |
| 28 | VCC6 | Alimentation en énergie de 6 dollars | I |
| 29 | SW6 | Nœud de commutation de $6 | O |
| 30 | VOUT6 | Tension de retour de sortie de $6 | O |
| 31 | FB6 | Tension de retour de résistance du mode diviseur externe de $6 | O |
| 32 | VDC | Puissance VDC sur signal | I |
| 33 | VCC2 | Alimentation en énergie de 2 dollars | I |
| 34 | VCC2 | Alimentation en énergie de 2 dollars | I |
| 35 | SW2 | Nœud de commutation de $2 | O |
| 36 | SW2 | Nœud de commutation de $2 | O |
| 37 | VOUT2 | Tension de retour de sortie de $2 | O |
| 38 | FB2 | Tension de retour de résistance du mode diviseur externe de $2 | O |
| 39 | EXT_EN | Commande étendue DCDC activable; sélection maître/esclave | I |
| 40 | RESETB | Réinitialiser AP | I/O |
| 41 | VOUT7 | Tension de retour de sortie de $7 | O |
| 42 | SW7 | Nœud de commutation de $7 | O |
| 43 | VCC7 | Alimentation en énergie de 7 dollars | I |
| 44 | VCC5 | Alimentation électrique de 5 dollars | I |
| 45 | SW5 | Nœud de commutation de $5 | O |
| 46 | VOUT5 | Tension de retour de sortie de $5 | O |
| 47 | FB5 | Tension de retour de résistance du mode diviseur externe de $5 | O |
| 48 | FB1 | Tension de retour du mode résistance du diviseur externe de $1 | O |
| 49 | VOUT1 | Tension de retour de sortie de $1 | O |
| 50 | SW1 | Nœud de commutation de $1 | O |
| 51 | SW1 | Nœud de commutation de $1 | O |
| 52 | VCC1 | Alimentation électrique de 1 dollar | I |
| 53 | VCC1 | Alimentation électrique de 1 dollar | I |
| 54 | VCC3 | Alimentation en énergie de 3 dollars | I |
| 55 | SW3 | Nœud de commutation de $3 | O |
| 56 | VOUT3 | Tension de retour de sortie de $3 | O |
| 57 | PLDO3 | Sortie PMOS LDO3 | O |
| 58 | PLDO2 | Sortie PMOS LDO2 | O |
| 59 | VCC11 | Alimentation en PLDO1/2/3 | I |
| 60 | PLDO1 | Sortie PMOS LDO1 | O |
| 61 | PWRCRTL2 | Contrôle PWRCRTL2 | I/O |
| 62 | PWRCRTL1 | Contrôle PWRCRTL1 | I/O |
| 63 | PLDO4 | Sortie PMOS LDO4 | O |
| 64 | VCC12 | Alimentation en PLDO4/5 | I |
| 65 | PLDO5 | Sortie PMOS LDO5 | O |
| 66 | FB9 | Tension de retour du mode résistance du diviseur externe de $9 | O |
| 67 | VOUT9 | Tension de retour de sortie de $9 | O |
| 68 | SW9 | Nœud de commutation de $9 | O |
| Exposé | ePAD | Sol |  |

### 1.4 Concepts importants {#14-important-concepts}

<!-- cn PDF p.7 -->

La communication SPI et I2C est prise en charge par la puce. Le logiciel documenté supporte uniquement SPI, avec la fréquence SPI par défaut 1M. Le PMIC a trois modes d'exploitation.

<!-- cn PDF p.7 -->

1. Mode normal : pendant le fonctionnement normal, le niveau actif de pmic_sleep est configurable.

<!-- cn PDF p.8 -->

2. Mode sommeil : réduction de la consommation de veille en réduisant les sorties sélectionnées ou les fournitures invalidantes selon les exigences du produit. AP configure pmic_sleep pour dormir via SPI, puis le soulève ; sur le réveil SoC il retourne faible et PMIC sort du sommeil.

<!-- cn PDF p.8 -->

3. Arrêt : AP configure pmic_sleep par SPI et le soulève pour désactiver l'alimentation du système.

- int: normalement élevé, faible pendant une interruption jusqu'à ce que la manipulation soit effectuée.
- pwrcrtl1/pwrcrtl2/pwrcrtl3: utilisable comme GPIO ordinaires. La source dit - ces deux pins , malgré l'inscription trois; conserver cette divergence pour la vérification.
- pwron: connectez le bouton d'alimentation pour la détection de presse/libération.
- DCDC : PWM (force PWM), PFM et changement AUTO. AUTO est efficace mais pire pour la réponse transitoire en ondulation. Runtime utilise PWM pour la stabilité; le sommeil utilise AUTO PWM/PFM.
- PLDO6: fournit des équipements de type PMIC/AP VCCIO. Ces IO nécessitent une alimentation chaque fois qu'ils sont utilisés, au moins 1.8V; PLDO6 ne doit donc normalement pas être inférieur à 1.8V ou être désactivé en veille.
- Les plages de tension d'exécution DCDC/LDO suivent.

<!-- cn PDF p.8 -->

1. La plage de tension du DCDC est discontinue:

<!-- cn PDF p.8 -->

| Plage de tension (V) | Étape(mV) | Valeurs(V) |
| --- | --- | --- |
| 0.7125 ~ 1.45 | 6.25 | 0.5、0.50625、 ...... 1.5 |
| 1.5~ 3.4 | 25 | 1.5、1.525、...... 3.4 |

<!-- cn PDF p.8 -->

2. La plage de tension NLDO/PLDO est continue:

<!-- cn PDF p.8 -->

| Plage de tension (V) | Étape(mV) | Valeurs(V) |
| --- | --- | --- |
| 0.5 ~ 3.4 | 12.5 | 0.5125、0.525、...... 3.4 |

<!-- cn PDF p.8 -->

### 1.5 Fonctionnement double-PMI {#15-dual-pmic-operation}

<!-- cn PDF p.8 -->

Master/slave est déterminé par EXT_EN au premier démarrage : EXT_EN raccourci à VCCA sélectionne Esclave; flottant ou tiré sélectionne Master. Pour deux RK806s connecter SYNC_CLK et SYNC entre les puces. Master fournit SYNC_CLK près de 32K; Slave reçoit. Synchronise les impulsions SYNC sur l'alimentation, la coupure, la remise en marche et le séquençage.

<!-- cn PDF p.9 -->

Connectez les broches Master/Slave PWRON ensemble et les broches RESETB ensemble pour activer l'alimentation et l'entrée de bouton de réinitialisation externe. Les broches VDC peuvent être connectées ensemble, ou Slave VDC peut se connecter à Master EXT_EN.

<!-- cn PDF p.9 -->

## 2. Configuration {#2-configuration}

<!-- cn PDF p.9 -->

### 2.1 pilote et menuconfig {#21-driver-and-menuconfig}

<!-- cn PDF p.9 -->

Fichiers pilotes RK806 :

<!-- cn PDF p.9 -->

```text
drivers/mfd/rk806-core.c
drivers/mfd/rk806-spi.c
drivers/pinctrl/pinctrl-rk806.c
drivers/regulator/rk806-regulator.c
```

<!-- cn PDF p.9 -->

Options de menuconfig correspondantes :

<!-- cn PDF p.9 -->

```text
CONFIG_PINCTRL_RK806=y
CONFIG_MFD_RK806_SPI=y
CONFIG_REGULATOR_RK806=y
```

<!-- cn PDF p.9 -->

### 2.2 Configuration des DTS {#22-dts-configuration}

<!-- cn PDF p.9 -->

Le noyau 5.10 DTS comprend l'attache SPI, le GPIO et le régulateur. STS mono-RK806:

<!-- cn PDF p.9 -->

```text
&pinctrl {
         pmic {
                soc_slppin_gpio: soc_slppin_gpio {
                        rockchip,pins = <0 RK_PA2
                                RK_FUNC_GPIO &pcfg_output_low>;
                };
                soc_slppin_shutdown: soc_slppin_shutdown {
                        rockchip,pins = <0 RK_PA2
                                RK_FUNC_GPIO &pcfg_output_high>;
                };
        };
};

&spi2 {
        status = "okay";
        assigned-clocks = <&cru CLK_SPI2>;
        assigned-clock-rates = <200000000>;
        num-cs = <&spi2 {
        status = "okay";
        assigned-clocks = <&cru CLK_SPI2>;
        assigned-clock-rates = <200000000>;
        num-cs = <2>;

        rk806single@0 {
                compatible = "rockchip,rk806";
                spi-max-frequency = <1000000>;
                reg = <0x0>;

                interrupt-parent = <&gpio0>;
                interrupts = <7 IRQ_TYPE_LEVEL_LOW>;

                pinctrl-names = "default", "pmic-sleep", "pmic-power-off", "pmic-reset";
                pinctrl-0 = <&soc_slppin_gpio>, <&rk806_dvs1_null>, <&rk806_dvs2_null>, <&rk806_dvs3_null>;
                pinctrl-1 = <&soc_slppin_gpio>, <&rk806_dvs1_slp>, <&rk806_dvs2_null>, <&rk806_dvs3_null>;
                pinctrl-2 = <&rk806_dvs1_pwrdn>, <&rk806_dvs2_null>, <&rk806_dvs3_null>;
                pinctrl-3 = <&rk806_dvs1_rst>, <&rk806_dvs2_null>, <&rk806_dvs3_null>;

                /* 2800mv-3500mv */
                low_voltage_threshold = <3000>;
                /* 2700mv-3400mv */
                shutdown_voltage_threshold = <2700>;
                /* 140 160 */
                shutdown_temperture_threshold = <160>;
                hotdie_temperture_threshold = <115>;

                /* 0: restart PMU;
                 * 1: reset all the power off reset registers,
                 *    forcing the state to switch to ACTIVE mode;
                 * 2: Reset all the power off reset registers,
                 *    forcing the state to switch to ACTIVE mode,
                 *    and simultaneously pull down the RESETB PIN for 5mS before releasing
                 */
                pmic-reset-func = <1>;

                vcc1-supply = <&vcc5v0_sys>;
                vcc2-supply = <&vcc5v0_sys>;
                vcc3-supply = <&vcc5v0_sys>;
                vcc4-supply = <&vcc5v0_sys>;
                vcc5-supply = <&vcc5v0_sys>;
                vcc6-supply = <&vcc5v0_sys>;
                vcc7-supply = <&vcc5v0_sys>;
                vcc8-supply = <&vcc5v0_sys>;
                vcc9-supply = <&vcc5v0_sys>;
                vcc10-supply = <&vcc5v0_sys>;
                vcc11-supply = <&vcc_2v0_pldo_s3>;
                vcc12-supply = <&vcc5v0_sys>;
                vcc13-supply = <&vcc_1v1_nldo_s3>;
                vcc14-supply = <&vcc_1v1_nldo_s3>;
                vcca-supply = <&vcc5v0_sys>;2>;

                regulators {
                        vdd_gpu_s0: vdd_gpu_mem_s0: DCDC_REG1 {
                                regulator-always-on;
                                regulator-boot-on;
                                regulator-min-microvolt = <550000>;
                                regulator-max-microvolt = <950000>;
                                regulator-ramp-delay = <12500>;
                                regulator-name = "vdd_gpu_s0";
                                regulator-state-mem {
                                        regulator-off-in-suspend;
                                };
                        };

                        vdd_cpu_lit_s0: vdd_cpu_lit_mem_s0: DCDC_REG2 {
                                regulator-always-on;
                                regulator-boot-on;
                                regulator-min-microvolt = <550000>;
                                regulator-max-microvolt = <950000>;
                                regulator-ramp-delay = <12500>;
                                regulator-name = "vdd_cpu_lit_s0";
                                regulator-state-mem {
                                        regulator-off-in-suspend;
                                };
                        };

                        vdd_log_s0: DCDC_REG3 {
                            .................
                        };

                        vdd_vdenc_s0: vdd_vdenc_mem_s0: DCDC_REG4 {
                            .................
                       };
                       .............................
               };
        };
};
```

<!-- cn PDF p.11 -->

DTS double-RK806 :

<!-- cn PDF p.11 -->

```text
&pinctrl {
    pmic {
            soc_slppin_gpio: soc_slppin_gpio {
                    rockchip,pins = <0 RK_PA2
                            RK_FUNC_GPIO &pcfg_output_low>;
            };
            soc_slppin_shutdown: soc_slppin_shutdown {
                    rockchip,pins = <0 RK_PA2
                            RK_FUNC_GPIO &pcfg_output_high>;
            };
    };
};

&spi2 {
        status = "okay";
        assigned-clocks = <&cru CLK_SPI2>;
        assigned-clock-rates = <200000000>;
        num-cs = <2>;
        rk806master@0 {
                compatible = "rockchip,rk806";
                spi-max-frequency = <1000000>;
                reg = <0x0>;

                interrupt-parent = <&gpio0>;
                interrupts = <7 IRQ_TYPE_LEVEL_LOW>;
                /* 0: restart PMU;
                 * 1: reset all the power off reset registers,
                 *    forcing the state to switch to ACTIVE mode;
                 * 2: Reset all the power off reset registers,
                 *    forcing the state to switch to ACTIVE mode,
                 *    and simultaneously pull down the RESETB PIN for 5mS before releasing
                 */
                pmic-reset-func = <1>;

                vcc1-supply = <&vcc5v0_sys>;
                vcc2-supply = <&vcc5v0_sys>;
                .................
                vcca-supply = <&vcc5v0_sys>;
                regulators {
                        vdd_gpu_s0: DCDC_REG1 {
                                regulator-always-on;
                                regulator-boot-on;
                                regulator-min-microvolt = <550000>;
                                regulator-max-microvolt = <950000>;
                                regulator-ramp-delay = <12500>;
                                regulator-name = "vdd_gpu_s0";
                                regulator-state-mem {
                                        regulator-off-in-suspend;
                                };
                      };
                        vdd_npu_s0: DCDC_REG2 {
                        .................
                        }；
                        .................
              };
       };
       rk806slave@1 {
                compatible = "rockchip,rk806";
                spi-max-frequency = <1000000>;
                reg = <0x01>;

                interrupt-parent = <&gpio0>;
                interrupts = <7 IRQ_TYPE_LEVEL_LOW>;
                /* 0: restart PMU;
                 * 1: reset all the power off reset registers,
                 *    forcing the state to switch to ACTIVE mode;
                 * 2: Reset all the power off reset registers,
                 *    forcing the state to switch to ACTIVE mode,
                 *    and simultaneously pull down the RESETB PIN for 5mS before releasing
               */
                pmic-reset-func = <1>;

                vcc1-supply = <&vcc5v0_sys>;
                vcc2-supply = <&vcc5v0_sys>;
                .................
                vcca-supply = <&vcc5v0_sys>;

                pwrkey {
                        status = "disabled";
                };
                regulators {
                        vdd_cpu_big1_s0: DCDC_REG1 {
                                regulator-always-on;
                                regulator-boot-on;
                                regulator-min-microvolt = <550000>;
                                regulator-max-microvolt = <950000>;
                                regulator-ramp-delay = <12500>;
                                regulator-name = "vdd_cpu_big1_s0";
                                regulator-state-mem {
                                        regulator-off-in-suspend;
                                };
                        };
                        vdd_cpu_big0_s0: DCDC_REG2 {
                        .................
                        };
                        .................
                };
       };
};
```

<!-- cn PDF p.13 -->

1. Joindre le nœud complet rk806 sous son noeud SPI et définir le statut = "OK".

<!-- cn PDF p.13 -->

2. Noeud principal: les éléments suivants ne doivent pas être modifiés.

<!-- cn PDF p.13 -->

```text
compatible = "rockchip,rk806";
spi-max-frequency = <1000000>;
reg = <0x0>;

interrupt-parent = <&gpio0>;
interrupts = <7 IRQ_TYPE_LEVEL_LOW>;
```

<!-- cn PDF p.13 -->

Règles de pinctrl modifiables et suivantes : interruption-parent sélectionne le contrôleur GPIO de pmic_int ; interruptions définit son index de pin et sa polarité au sein de ce contrôleur.

<!-- cn PDF p.13 -->

3. pwrkey/gpio: si non utilisé, ajoutez ces nœuds DTS avec statut = "désactivé". Les pilotes ne seront pas activés; les journaux d'erreurs de démarrage résultants peuvent être ignorés.

<!-- cn PDF p.14 -->

```text
pwrkey {
        status = "disabled";
};
```

<!-- cn PDF p.14 -->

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

<!-- cn PDF p.14 -->

Configuration du noyau 5.10: se référer à la configuration du noyau 5.10 DTS ci-dessus.

<!-- cn PDF p.14 -->

### 2.3 Interfaces fonctionnelles {#23-function-interfaces}

<!-- cn PDF p.14 -->

Les interfaces suivantes couvrent le régulateur ordinaire marche/arrêt, la tension de réglage et la lecture.

<!-- cn PDF p.14 -->

1. Obtenir le régulateur: `struct regulator *devm_regulator_get_optional(struct device *dev, const char *id)`. dev est l'appareil courant; id correspond à la propriété DTS -fourniture.

<!-- cn PDF p.14 -->

2. Sortie: vide regulator_put(régulateur de structure *régulateur)

<!-- cn PDF p.14 -->

3. Activer : int regulator_enable(régulateur de structure *régulateur)

<!-- cn PDF p.14 -->

4. Désactiver: int regulator_disable(régulateur de structure *régulateur)

<!-- cn PDF p.14 -->

5. Obtenez la tension du régulateur

<!-- cn PDF p.15 -->

`int regulator_get_voltage(struct regulator *regulator)`

<!-- cn PDF p.15 -->

6. Tension de réglage : `int regulator_set_voltage(struct regulator *regulator, int min_uV, int max_uV)`. L'appelant doit s'assurer que min_uV <= max_uV.

<!-- cn PDF p.15 -->

7. Exemple

<!-- cn PDF p.15 -->

```text
struct regulator *vdd_ana;

vdd_ana = devm_regulator_get_optional(dev, "power");
/* 从dts获取power-supply
   power-supply = <&vcc3v3_lcd0_n> */
regulator_enable(vdd_ana);
regulator_disable(vdd_ana);                         // 关闭vdd_ana
regulator_put(vdd_ana);                             // 释放vdd_ana
```

<!-- cn PDF p.15 -->

## 3. Déboguement {#3-debugging}

<!-- cn PDF p.15 -->

### 3.1 Amandes {#31-kernel}

<!-- cn PDF p.15 -->

La logique du pilote PMIC est simple; les paramètres finals du registre sont centraux. Une entrée de débogage courante est /sys/kernel/debug/regulateur.

<!-- cn PDF p.15 -->

![Figure originale du PDF chinois — p.15](/docs/rockchip-rk806-pmic/assets/cn-p015-figure-01.webp)

Transcription du contenu lisible source-image (exemple source; fragments de bords clippés illisibles ne sont pas devinés):

```text
console:/ # ls /sys/kernel/debug/regulator/
avcc_1v8_codec_s0         vcc5v0_sys             vdd_0v75_s3
avcc_1v8_s0               vcc5v0_usb             vdd_0v85_s0
avdd1v8_ddr_pll_s0        vcc5v0_usbdcin         vdd_1v8_pll_s0
avdd_0v75_s0              vcc_1v1_nldo_s3        vdd_2v0_pldo_s3
avdd_0v85_s0              vcc_1v8_cam_s0         vdd_cpu_big0_mem_s0
avdd_1v2_cam_s0           vcc_1v8_s0             vdd_cpu_big0_s0
avdd_1v2_s0               vcc_2v8_cam_s0         vdd_cpu_big1_mem_s0
pcie20_avdd0v85           vcc_3v3_s0             vdd_cpu_big1_s0
pcie20_avdd1v8            vcc_3v3_s3             vdd_cpu_lit_mem_s0
pcie30_avdd0v75           vcc_3v3_sd_s0          vdd_cpu_lit_s0
pcie30_avdd1v8            vcc_mipicsi0           vdd_ddr_pll_s0
pldo6_s3                  vcc_mipicsi1           vdd_ddr_s0
reg-dummy-regulator-dummy vcc_mipidcphy0         vdd_gpu_mem_s0
regulator_summary        vccio_1v8_s3           vdd_gpu_s0
supply_map               vccio_sd_s0            vdd_log_s0
vbus5v0_typec             vdd1_1v8_ddr_s3        vdd_npu_mem_s0
vcc12v_dcin               vdd2_ddr_s3            vdd_npu_s0
vcc3v3_lcd0_n             vdd21_0v9_ddr_s3       vdd_vdenc_mem_s0
vcc3v3_pcie30             vdd_0v75_hdmi_edp_s0   vdd_vdenc_s0
vcc5v0_host               vdd_0v75_pll_s0        vddq_ddr_s0
```

* Figure originale tirée du PDF chinois — p.15*

<!-- cn PDF p.15 -->

/sys/kernel/debug/regulateur/regulator_summary

<!-- cn PDF p.16 -->

![Figure originale du PDF chinois — p.16](/docs/rockchip-rk806-pmic/assets/cn-p016-figure-01.webp)

Transcription du contenu lisible source-image (exemple source; fragments de bords clippés illisibles ne sont pas devinés):

```text
 regulator                    use open bypass opmode  voltage current min max
 regulator-dummy                5 5 0 unknown 0mV 0mA 0mV 0mV
    fe210000.sata-target         1                 0mA 0mV 0mV
    fe210000.sata-phy            1                 0mA 0mV 0mV
    fe210000.sata-ahci           1                 0mA 0mV 0mV
    backlight-power             1                 0mA 0mV 0mV
    regulator-dummy             0                 0mA 0mV 0mV
 vcc12v_dcin                    3 4 0 unknown 12000mV 0mA 12000mV 12000mV
    vcc12v_dcin                  0                 0mA 0mV 0mV
    vcc5v0_sys                  30 30 0 unknown 5000mV 0mA 5000mV 5000mV
       vcc5v0_sys                0                 0mA 0mV 0mV
       vdd_gpu_s0                1 3 0 normal 750mV 0mA 550mV 950mV
          fb000000.gpu-mali      0                 0mA 750mV 950mV
          fb000000.gpu-mali      0                 0mA 0mV 0mV
          vdd_gpu_s0             0                 0mA 0mV 0mV
       vdd_npu_s0                1 1 0 normal 750mV 0mA 550mV 950mV
          vdd_npu_s0             0                 0mA 0mV 0mV
       vdd_log_s0                1 1 0 normal 750mV 0mA 750mV 750mV
          vdd_log_s0             0                 0mA 0mV 0mV
       vdd_vdenc_s0              1 1 0 normal 750mV 0mA 550mV 950mV
          vdd_vdenc_s0           0                 0mA 0mV 0mV
       vdd_gpu_mem_s0            1 3 0 normal 750mV 0mA 675mV 950mV
          fb000000.gpu-mem       0                 0mA 750mV 950mV
          fb000000.gpu-mem       0                 0mA 0mV 0mV
          vdd_gpu_mem_s0         0                 0mA 0mV 0mV
       vdd_npu_mem_s0            1 1 0 normal 750mV 0mA 675mV 950mV
          vdd_npu_mem_s0         0                 0mA 0mV 0mV
       vdd_2v0_pldo_s3           9 9 0 normal 2000mV 0mA 2000mV 2000mV
          vdd_2v0_pldo_s3        0                 0mA 0mV 0mV
          avcc_1v8_s0            1 3 0 unknown 1800mV 0mA 1800mV 1800mV
             avcc_1v8_s0         0                 0mA 0mV 0mV
             pcie20_avdd1v8      0 1 0 unknown 1800mV 0mA 1800mV 1800mV
                pcie20_avdd1v8   0                 0mA 0mV 0mV
             pcie30_avdd1v8      0 1 0 unknown 1800mV 0mA 1800mV 1800mV
                pcie30_avdd1v8   0                 0mA 0mV 0mV
          vdd1_1v8_ddr_s3        1 1 0 unknown 1800mV 0mA 1800mV 1800mV
             vdd1_1v8_ddr_s3     0                 0mA 0mV 0mV
          avcc_1v8_codec_s0      1 1 0 unknown 1800mV 0mA 1800mV 1800mV
             avcc_1v8_codec_s0   0                 0mA 0mV 0mV
          avdd_1v2_cam_s0        1 1 0 unknown 1200mV 0mA 1200mV 1200mV
             avdd_1v2_cam_s0     0                 0mA 0mV 0mV
          avdd_1v2_s0            1 1 0 unknown 1200mV 0mA 1200mV 1200mV
             avdd_1v2_s0         0                 0mA 0mV 0mV
          vcc_1v8_cam_s0         1 1 0 unknown 1800mV 0mA 1800mV 1800mV
             vcc_1v8_cam_s0      0                 0mA 0mV 0mV
          avdd1v8_ddr_pll_s0     1 1 0 unknown 1800mV 0mA 1800mV 1800mV
             avdd1v8_ddr_pll_s0  0                 0mA 0mV 0mV
          vdd_1v8_pll_s0         1 1 0 unknown 1800mV 0mA 1800mV 1800mV
             vdd_1v8_pll_s0      0                 0mA 0mV 0mV
       vdd_vdenc_mem_s0          1 1 0 normal 750mV 0mA 675mV 950mV
          vdd_vdenc_mem_s0       0                 0mA 0mV 0mV
       vdd2_ddr_s3               1 1 0 normal 1100mV 0mA 0mV 0mV
          vdd2_ddr_s3            0                 0mA 0mV 0mV
       vcc_1v1_nldo_s3           6 6 0 normal 1100mV 0mA 1100mV 1100mV
          vcc_1v1_nldo_s3        0                 0mA 0mV 0mV
       avdd_0v75_s0              1 2 0 unknown 750mV 0mA 750mV 750mV
```

* Figure originale tirée du PDF chinois — p.16*

<!-- cn PDF p.16 -->

Chaque fonction d'alimentation et chaque tension peuvent être trouvées dans le nœud suivant:

<!-- cn PDF p.16 -->

![Figure originale du PDF chinois — p.16](/docs/rockchip-rk806-pmic/assets/cn-p016-figure-02.webp)

Transcription du contenu lisible source-image (exemple source; fragments de bords clippés illisibles ne sont pas devinés):

```text
console:/sys/kernel/debug/regulator/vdd_gpu_mem_s0 # ls
bypass_count  fb000000.gpu-mem  mode        vdd_gpu_mem_s0
consumers     force_disable   open_count  voltage
enable        load            use_count
```

* Figure originale tirée du PDF chinois — p.16*

<!-- cn PDF p.16 -->

### 3.2 Amandes 5.10 {#32-kernel-510}

<!-- cn PDF p.16 -->

Se référer aux commandes du noyau 5.10.

Note éditoriale : la table source BUCK indique 0,7125–1,45 mais énumère 0,5–1,5; la plage NLDO commence à 0,5 mais sa première valeur répertoriée est 0,5125. La prose décrit trois broches PWRCTRL mais aussi deux. Les noms d'épingles utilisent PWRCTL, et SPI CLK est marqué O. Tous sont conservés sans corrections spéculatives; vérifier avant l'adaptation.

Source DTS mise en garde : la page 9 se termine littéralement par `num-cs = <&spi2 {`, suivie de propriétés SPI répétées ; la page 12 contient également un point-virgule complet. Ce n'est pas un DTS complet directement compilable. Ces problèmes de source sont conservés plutôt que de deviner; vérifier par rapport à la source BSP correspondante. Le titre initial de la section 3.1 indique seulement -Kernel, sans version.

{% endraw %}
