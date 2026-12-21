---
title: 'Rockchip RK801 PMIC Developer Guide: Puissance, DTS et enregistrement de débogage'
description: 'Rockchip RK801 PMIC Developer Guide: Power, DTS et Register Debugging — V1.1.0'
excerpt: 'Rockchip RK801 PMIC Developer Guide: Power, DTS et Register Debugging — V1.1.0'
translation_key: 117-rockchip-rk801-pmic
slug: 117-rockchip-rk801-pmic
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK801
- PMIC
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Référence de la plate-forme: RK-KF-YF-C57 V1.1.0, RK801 / Linux 6.1. Couvre les sous-modules, concepts, fonctions, DTS et diagnostic de problèmes communs. Vérifier la carte ArmSoM PMIC, SoC, SDK/BSP, noyau, conception de puissance et câblage; la compatibilité universelle des cartes n'est pas revendiquée. Des exemples n'ont pas été validés sur le matériel ArmSoM. Le chinois utilise des chiffres chinois; EN/RU/DE utilise des chiffres anglais. Les commandes matérielles sont documentées, non exécutées.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

<!-- en PDF p.5 -->

## 1. Les bases {#1-basics}

<!-- en PDF p.5 -->

### 1.1 Aperçu {#11-overview}

<!-- en PDF p.5 -->

RK801 est un PCMI haute performance qui intègre 4 DCDC à courant élevé, 2 LDO, 1 SWITCH, 1 PWRON, une séquence d'alimentation réglable et d'autres fonctions. Les alimentations du système sont généralement divisées en deux types : DCDC et LDO. Les caractéristiques générales des deux alimentations sont les suivantes (pour plus d'informations, veuillez rechercher par vous-même):

<!-- en PDF p.5 -->

1. DCDC : Haute efficacité lorsque la différence de tension entrée-sortie est importante, mais a le problème d'un grand ondulateur et de coût élevé, donc il est utilisé pour une grande différence de tension et de grandes charges de courant. Il y a généralement deux modes de travail : le mode PWM (bonne réponse transitoire en ondulateur, faible efficacité) et le mode PFM (haut rendement, mais faible capacité de charge).

<!-- en PDF p.5 -->

2. LDO: Faible efficacité lorsque la différence de tension entrée-sortie est importante, peu coûteuse. Pour améliorer l'efficacité de conversion de LDO, le système fera des optimisations connexes telles que: lorsque la tension sortie LDO est 1.1V, pour améliorer l'efficacité, sa tension d'entrée peut être fournie à partir du DCDC de VCCIO_3.3V. Par conséquent, si le circuit le permet, essayez de connecter le LDO au circuit sortie DCDC, mais attention à la séquence de puissance-on.

<!-- en PDF p.5 -->

### 1.2 Fonctions de puce {#12-chip-functions}

<!-- en PDF p.5 -->

Du point de vue de l'utilisateur, les fonctions de RK801 peuvent être divisées en 2 parties :

<!-- en PDF p.5 -->

1. Fonction de régulateur: Contrôler l'état de puissance de chaque DCDC et AAL;

<!-- en PDF p.5 -->

2. Fonction Pwrkey : Détectez la pression/la sortie du bouton d'alimentation, qui peut enregistrer un GPIO pour l'AP.

<!-- en PDF p.6 -->

### 1.3 Pinces à puce {#13-chip-pins}

<!-- en PDF p.6 -->

![Figure originale anglaise — p.6](/docs/rockchip-rk801-pmic/assets/en-p006-figure-01.webp)

* Figure originale anglaise — p.6*

<!-- en PDF p.6 -->

Dans la description suivante, les épingles PWRCTRL et INT doivent faire l'objet d'une attention particulière:

<!-- en PDF p.7 -->

![Chiffre original en anglais — p.7](/docs/rockchip-rk801-pmic/assets/en-p007-figure-01.webp)

* Figure originale anglaise — p.7*

<!-- en PDF p.7 -->

![Chiffre original en anglais — p.7](/docs/rockchip-rk801-pmic/assets/en-p007-figure-02.webp)

* Figure originale anglaise — p.7*

<!-- en PDF p.7 -->

Définition des broches (ligne transcrite par ligne à partir des figures ci-dessus; noms de sources et marqueurs d'entrées/sorties retenus)

| - Non, pas d'épingle. | Nom de la broche | Descriptif |
| --- | --- | --- |
| 1 | VCC4 | Alimentation en BUCK4 |
| 2 | SCL | Entrée d'horloge I2C (sortie de drain ouverte) |
| 3 | SDA | Entrée et sortie de données I2C (sortie de drain ouvert) |
| 4 | RESETB | Reset pin après l'alimentation, actif bas |
| 5 | VCCA | Alimentation en courant du circuit intérieur |
| 6 | BST2 | Condensateur de botte de haute tension BUCK2 |
| 7 | INT | Pin de requête intermittent (sortie de vidange ouverte) |
| 8 | SW2 | Noeud de commutation de haute tension BUCK2 |
| 9 | VCCH2 | Alimentation en haute tension BUCK2 |
| 10 | VOUT2 | Tension de retour de sortie de haute tension BUCK2 |
| 11 | PWRCTLR | Entrée de commande PWRCTL |
| 12 | VOUT1 | Tension de retour de sortie de haute tension BUCK1 |
| 13 | VCCH1 | Alimentation en haute tension BUCK1 |
| 14 | SW1 | Noeud de commutation de haute tension BUCK1 |
| 15 | BST1 | Condensateur de botte de haute tension BUCK1 |
| 16 | LDO2 | Sortie LDO2 |
| 17 | VCC6 | Alimentation en LDO2 |
| 18 | VCC5 | Alimentation en LDO1 |
| 19 | LDO1 | Sortie LDO1 |
| 20 | VDC | Entrée VDC |
| 21 | VCC3 | Alimentation en BUCK3 |
| 22 | SW3 | Noeud de commutation de BUCK3 |
| 23 | VFB3 | Tension de retour de sortie de BUCK3 |
| 24 | VSW | Sortie SWITCH |
| 25 | PWRON | Puissance sur entrée clé, faible actif, résistance interne 22k tirer haut vers VCCA |
| 26 | VCC7 | Alimentation électrique de SWITCH |
| 27 | VOUT4 | Tension de retour de sortie de BUCK4 |
| 28 | SW4 | Noeud de commutation de BUCK4 |
| Plaquette exposée | Terrain exposé | Sol |

### 1.4 Concepts importants {#14-important-concepts}

<!-- en PDF p.7 -->

I2C Adresse 7 bits adresse esclave: 0x27 PMIC a 3 modes de travail

<!-- en PDF p.7 -->

1. Mode normal PMIC Lorsque le système fonctionne normalement, le mode normal est en mode normal et, à ce moment, pmic_pwrctrl est à un niveau bas.

<!-- en PDF p.7 -->

2. Mode de sommeil PMIC Lorsque le système entre en mode veille, la consommation d'énergie de veille doit être aussi faible que possible. Le PMIC passera en mode veille pour réduire sa propre consommation d'énergie. À ce moment, il réduira généralement la tension de sortie de certains chemins ou éteindrea directement la sortie, qui peut être configurée en fonction des exigences réelles du produit. Lorsque le système est en attente, le

<!-- en PDF p.8 -->

AP configure pmic_pwrctrl en mode sommeil à travers les instructions I2C, puis tire vers le haut pmic_pwrctrl pour laisser le PMIC entrer dans l'état de sommeil; lorsque le SoC se réveille, pmic_pwrctrl retourne à un niveau bas, et le PMIC sort du mode sommeil.

<!-- en PDF p.8 -->

3. Mode d'arrêt du PMIC Lorsque le système entre dans le processus d'arrêt, le PMIC doit terminer le fonctionnement de l'ensemble du système. L'AP configure pmic_pwrctrl en mode d'arrêt à travers les instructions I2C, puis tire pmic_pwrctrl pour laisser le PMIC entrer l'état d'arrêt. Actuellement, le pilote bascule automatiquement entre les modes ci-dessus selon la configuration et les scénarios DTS, de sorte que les utilisateurs n'ont pas besoin d'être concernés à ce sujet. Pin pmic_pwrctrl Normalement à bas niveau, le PICM est en mode normal. Lorsque la broche est tirée haut, il passe au mode sommeil ou arrêt. Pin pmic_int Normalement à haut niveau, il devient bas niveau lorsqu'une interruption se produit. Si l'interruption n'est pas gérée, il restera à bas niveau. Pin pmic_pwron La fonction pwrkey nécessite du matériel pour connecter le bouton d'alimentation à cette broche, et le pilote utilise cette pin pour détecter la pression de bouton/release. Modes de travail de chaque DCDC DCDC a PWM (également appelé PWM force) et PFM modes, mais PMIC a un mode qui bascule dynamiquement entre PWM et PFM, ce que nous appelons habituellement mode AUTO. Pour des raisons de stabilité du système, il est réglé en mode PWM pendant l'exécution, et le système passera à AUTO PWM/PFM lors de l'entrée dans le sommeil. Le réglage de tension DCDC3 DCDC3 alimentation est spéciale - la tension ne peut pas être modifiée par des registres, il ne peut être réglé que par les résistances de diviseur de tension dans le circuit externe. Par conséquent, si vous avez besoin de modifier la tension, veuillez modifier le matériel périphérique. Dans la solution de Rockchip, il est généralement utilisé comme VCC_DDR. La plage de réglage de tension de l'autonomie de DCDC et LDO DCDC est discontinue (voir commentaires ou fiche technique):

<!-- en PDF p.8 -->

```text
// BUCK1
static const struct linear_range rk801_buck1_voltage_ranges[] = {
   REGULATOR_LINEAR_RANGE(500000,   0, 80, 12500), /* 0.5V - 1.5V, step 12.5mV */
   REGULATOR_LINEAR_RANGE(1800000, 81, 82, 400000),/* 1.8V - 2.2V */
   REGULATOR_LINEAR_RANGE(3300000, 83, 83, 0), /* 3.3V */
   REGULATOR_LINEAR_RANGE(5000000, 84, 84, 0), /* 5.0V */
   REGULATOR_LINEAR_RANGE(5250000, 85, 85, 0), /* 5.25V */
};

// BUCK2
static const struct linear_range rk801_buck2_voltage_ranges[] = {
   REGULATOR_LINEAR_RANGE(800000,  0, 2, 50000),   /* 0.8V - 0.9V */
   REGULATOR_LINEAR_RANGE(1800000, 3, 4, 400000),  /* 1.8V - 2.2V */
   REGULATOR_LINEAR_RANGE(3300000, 5, 5, 0),   /* 3.3V */
   REGULATOR_LINEAR_RANGE(5000000, 6, 6, 0),   /* 5.0V */
   REGULATOR_LINEAR_RANGE(5250000, 7, 7, 0),   /* 5.25V */
};

// BUCK4
static const struct linear_range rk801_buck4_voltage_ranges[] = {
   REGULATOR_LINEAR_RANGE(500000,   0, 80, 12500), /* 0.5V - 1.5V */
   REGULATOR_LINEAR_RANGE(1800000, 81, 82, 400000),/* 1.8V - 2.2V */
   REGULATOR_LINEAR_RANGE(2500000, 83, 83, 0), /* 2.5V */
   REGULATOR_LINEAR_RANGE(2800000, 84, 84, 0), /* 2.8V */
   REGULATOR_LINEAR_RANGE(3000000, 85, 85, 0), /* 3.0V */
   REGULATOR_LINEAR_RANGE(3300000, 86, 86, 0), /* 3.3V */
};
```

<!-- en PDF p.9 -->

La tension LDO est continue:

<!-- en PDF p.9 -->

| Plage de tension (V) | Étape(mV) |
| --- | --- |
| 0.5 ~ 3.4 | 50 |

<!-- en PDF p.9 -->

### 1.5 Conditions de marche et séquence {#15-power-on-conditions-and-sequence}

<!-- en PDF p.9 -->

1. Conditions de puissance Le PMIC peut être activé aussi longtemps que l'une des conditions suivantes est remplie : Pin VDC est de haut niveau Appuyez sur la touche PWRON en état de panne pour déclencher

<!-- en PDF p.9 -->

2. Séquence de puissance Chaque plate-forme SOC peut avoir des exigences différentes pour la séquence de puissance sur chaque alimentation. Actuellement, il y a les séquences de puissance sur suivantes. Pour plus de détails, veuillez consulter la dernière fiche technique.

<!-- en PDF p.9 -->

## 2. Configuration {#2-configuration}

<!-- en PDF p.9 -->

### 2.1 pilote et menuconfig {#21-driver-and-menuconfig}

<!-- en PDF p.9 -->

Fichiers du pilote & #160;:

<!-- en PDF p.9 -->

```text
drivers/mfd/rk808.c
drivers/regulator/rk801-regulator.c
drivers/input/misc/rk805-pwrkey.c
```

<!-- en PDF p.9 -->

configuration de menuconfig & #160;:

<!-- en PDF p.10 -->

```text
CONFIG_MFD_RK808
CONFIG_REGULATOR_RK801
CONFIG_INPUT_RK805_PWRKEY
```

<!-- en PDF p.10 -->

### 2.2 Version du pilote {#22-driver-version}

<!-- en PDF p.10 -->

Veuillez mettre à jour au moins la version suivante pour assurer l'intégrité et la stabilité des fonctions du pilote. drivers/mfd/rk808.c:

<!-- en PDF p.10 -->

```text
commit 0439f30ead1393813d69a01587530652908c9171
Author: Joseph Chen <chenjh@rock-chips.com>
Date:   Fri Jun 13 17:19:25 2025 +0800

    mfd: rk808: Print full chip id of rk801

    Signed-off-by: Joseph Chen <chenjh@rock-chips.com>
    Change-Id: I195858d23c862d0f961acb4c04bb1102ab9954c9
```

<!-- en PDF p.10 -->

drivers/regulator/rk801-regulator.c:

<!-- en PDF p.10 -->

```text
commit 1a81f4f6344f7cd4203be508150daeedc00fbedb
Author: Joseph Chen <chenjh@rock-chips.com>
Date:   Thu May 29 11:39:58 2025 +0800

    mfd: rk801: Add support for pwrctrl active pol set and reboot rst

    - Don't require pwrctrl dvs if hw compatible version >= 3.
    - Auto parse pwrctrl active pol from GPIO_ACTIVE_{HIGH,LOW} flag.
    - Reset pmic and soc when system reboot if required.

    Signed-off-by: Joseph Chen <chenjh@rock-chips.com>
    Change-Id: I29e60c2a717cee5c9d1e3c6e46ee687352d4a1be
```

<!-- en PDF p.10 -->

### 2.3 Configuration DTS {#23-dts-configuration}

<!-- en PDF p.10 -->

La configuration DTS comprend: montage I2C, corps principal, régulateur et autres parties. Ce qui suit prend arch/arm/boot/dts/rk3506-rk801.dts comme exemple. Conception du matériel :

<!-- en PDF p.11 -->

![Chiffre original en anglais — p.11](/docs/rockchip-rk801-pmic/assets/en-p011-figure-01.webp)

* Chiffre original en anglais — p.11*

<!-- en PDF p.11 -->

Configuration DTS :

<!-- en PDF p.11 -->

```text
&i2c0 {
    status = "okay";
    ......

    rk801: rk801@27 {
        // Cannot be modified.
        compatible = "rockchip,rk801";
        status = "okay";
        reg = <0x27>;

        // PMIC_INT pin configuration. Here is GPIO0_C2, active low.
        interrupt-parent = <&gpio0>;
        interrupts = <RK_PC2 IRQ_TYPE_LEVEL_LOW>;

        // PWRCTRL pin configuration. Here is GPIO0_C1, active high.
        pwrctrl-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;

        // Pinctrl configuration.
        pinctrl-names = "default", "pmic-reset";
        // Initialize pmic_int pin state.
        pinctrl-0 = <&pmic_int>;
        // Set the state of pwrctrl when rebooting. After this configuration, PMIC will reset its various voltages together with the SoC.
        pinctrl-1 = <&soc_pwrctrl_reset>;

        // Cannot be modified. Declare that RK801 has the function of managing system power-down.
        rockchip,system-power-controller;

        // Cannot be modified. Declare PMIC_INT as a wake-up source.
        wakeup-source;

        // Input sources for each regulator.
        // vcc1~7 correspond to: BUCK1/2/3/4, LDO1/2, SWITCH.
        vcc1-supply = <&vcc12v_dc>;
        vcc2-supply = <&vcc12v_dc>;
        vcc3-supply = <&vcc5v0_sys>;
        vcc4-supply = <&vcc5v0_sys>;
        vcc5-supply = <&vcc3v3_sys>;
        vcc6-supply = <&vcc3v3_sys>;
        vcc7-supply = <&vcc3v3_sys>;
        regulators {
            vcc3v3_sys: DCDC_REG1 {
                regulator-name = "vcc3v3_sys";
                regulator-min-microvolt = <3300000>;
                regulator-max-microvolt = <3300000>;
                regulator-initial-mode = <0x1>;
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-mode = <0x2>;
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <3300000>;
                };
            };

            vcc5v0_sys: DCDC_REG2 {
                regulator-name = "vcc5v0_sys";
                regulator-min-microvolt = <5000000>;
                regulator-max-microvolt = <5000000>;
                regulator-initial-mode = <0x1>;
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-mode = <0x2>;
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <5000000>;
                };
            };

            vcc_ddr: DCDC_REG3 {
                regulator-name = "vcc_ddr";
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-mode = <0x2>;
                    regulator-on-in-suspend;
                };
            };

            vdd_cpu: DCDC_REG4 {
                regulator-name = "vdd_cpu";
                regulator-min-microvolt = <500000>;
                regulator-max-microvolt = <1500000>;
                regulator-initial-mode = <0x1>;
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-mode = <0x2>;
                    regulator-off-in-suspend;
                };
            };
            vdd0v9_sys: LDO_REG1 {
                regulator-name = "vdd0v9_sys";
                regulator-min-microvolt = <900000>;
                regulator-max-microvolt = <900000>;
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <900000>;
                };
            };

            vcc_1v8: LDO_REG2 {
                regulator-name = "vcc_1v8";
                regulator-min-microvolt = <1800000>;
                regulator-max-microvolt = <1800000>;
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-on-in-suspend;
                    regulator-suspend-microvolt = <1800000>;
                };
            };

            vcc_3v3: SWITCH_REG {
                regulator-name = "vcc_3v3";
                regulator-boot-on;
                regulator-always-on;
                regulator-state-mem {
                    regulator-on-in-suspend;
                };
            };
        };
    };
};

&pinctrl {
    ......

    pmic {
        // pmic_int is set to normally high level, that is, active low.
        pmic_int: pmic-int {
            rockchip,pins = <0 RK_PC2 RK_FUNC_GPIO &pcfg_pull_up>;
        };

        // The level state that the pwrctrl pin should maintain during system reset, must be opposite to the SoC's default power-on state.
        // For example: if the default power-on is down, configure as output high; otherwise, configure as output low.
        soc_pwrctrl_reset: soc-pwrctrl-reset {
            rockchip,pins = <0 RK_PC1 RK_FUNC_GPIO &pcfg_output_high>;
        };
    };
};
```

<!-- en PDF p.14 -->

d'alimentation : compatible avec le régulateur : Le nom qui doit être adapté lorsque le pilote est enregistré, ne peut pas être modifié, sinon la charge échouera ; d'alimentation : Le nom de l'alimentation, il est recommandé de le maintenir en cohérence avec le schéma matériel, ce nom doit être adapté lors de l'utilisation de l'interface regulator_get ; d'alimentation-init-microvolt : Tension d'initialisation en phase de démarrage u, invalide en phase de noyau ; d'alimentation-min-microvolt : La tension minimale pouvant être réglée pendant l'exécution ; d'alimentation-max-microvolt : La tension maximale pouvant être réglée pendant l'exécution ; d'alimentation-initiale : mode de fonctionnement DCDC pendant l'exécution, généralement configurée comme 1. 1: force pwm, 2: auto pwm/pfm; d'alimentation-régulateur : mode de fonctionnement DCDC pendant le sommeil, généralement configuré comme 2. 1: force pwm, 2: auto pwm/pfm; d'alimentation-boot-on : Lorsque cet attribut existe, cette alimentation sera activée lorsque le pilote sera en veille. enregistrement du régulateur; régulateur-toujours-on : Lorsque cet attribut existe, cela signifie que cette alimentation ne peut pas être éteinte pendant l'exécution et sera activée lors de l'enregistrement du régulateur; régulateur-on-in-suspend : Garder l'alimentation sur l'état pendant le sommeil. Pour désactiver cette alimentation, changez-la en « régulateur-off-in-suspend»; régulateur-suspend-microvolt : Tension de veille lorsque l'alimentation n'est pas coupée pendant le sommeil. Description: Si les tensions du régulateur-min-microvolt et du régulateur-max-microvolt sont égales, le cadre système réglera cette tension et permettra cette alimentation par défaut lors de l'enregistrement de ce régulateur, sans intervention de l'utilisateur. Si le régulateur-boot-on ou le régulateur-toujours-on existe, le cadre système permettra par défaut lors de l'enregistrement de ce régulateur. À ce moment, la tension de ce régulateur comporte 2 situations: si les tensions du régulateur-min-microvolt et du régulateur-max-microvolt sont égales, le cadre système fixera cette tension à la valeur de tension actuelle; si le régulateur-min-microvolt et le régulateur-max-microvolt diffèrent, la tension matérielle par défaut du PICM est utilisée.

<!-- en PDF p.14 -->

items de configuration pwrkey : Si le noeud pwrkey n'est pas spécifié sous le nœud rk801, il est équivalent à activer. Si vous êtes sûr de l'éteindre, veuillez ajouter manuellement le noeud et le spécifier comme désactivé.

<!-- en PDF p.14 -->

```text
rk801: rk801@27 {

    ......

    pwrkey {
        status = "disabled";
    };
};
```

<!-- en PDF p.15 -->

### 2.4 Interfaces de fonction {#24-function-interfaces}

<!-- en PDF p.15 -->

Les interfaces suivantes peuvent fondamentalement répondre à l'utilisation quotidienne, y compris le régulateur sur, hors tension, réglage de tension, accumulateur de tension, etc.:

<!-- en PDF p.15 -->

1. Obtenir le régulateur: régulateur de structure *regulator_get(struct device *dev, const char *id) dev peut être rempli avec NULL par défaut, id correspond à l'attribut d'un nom de régulateur dans dts.

<!-- en PDF p.15 -->

2. Rupture de régulateur regulator_put(régulateur de structure *régulateur)

<!-- en PDF p.15 -->

3. Activer le régulateur int regulator_enable(régulateur de structure *régulateur)

<!-- en PDF p.15 -->

4. Désactive le régulateur int regulator_disable(régulateur de structure *régulateur)

<!-- en PDF p.15 -->

5. Obtenez la tension du régulateur int regulator_get_voltage(régulateur de structure *régulateur)

<!-- en PDF p.15 -->

6. Réglez la tension du régulateur inte regulator_set_voltage(régulateur de structure *régulateur, int min_uV, int max_uV) Les paramètres passés doivent garantir min_uV = max_uV, garanti par l'appelant.

<!-- en PDF p.15 -->

7. Exemple

<!-- en PDF p.15 -->

```text
struct regulator *rdev_logic;

rdev_logic = regulator_get(NULL, "vdd_logic");          // Get vdd_logic
regulator_enable(rdev_logic);                           // Enable vdd_logic
regulator_set_voltage(rdev_logic, 1100000, 1100000);    // Set voltage 1.1v
regulator_disable(rdev_logic);                          // Disable vdd_logic
regulator_put(rdev_logic);                              // Release vdd_logic
```

<!-- en PDF p.15 -->

Description: Les noyaux 4.4 et plus fournissent également des interfaces de régulateur commençant par devm_ pour aider les développeurs à gérer les ressources dont ils ont besoin pour postuler.

<!-- en PDF p.15 -->

## 3. Déboguement {#3-debugging}

<!-- en PDF p.15 -->

Comme les pilotes impliqués dans le PICM ne sont pas compliqués en termes de logique d'utilisation, l'accent est mis sur les paramètres finaux du registre. Les utilisateurs peuvent utiliser la commande i2cdump intégrée du noyau, ou ils peuvent utiliser la méthode suivante : Noeud: /sys/rk8xx/rk8xx_dbg

<!-- en PDF p.16 -->

```text
# Read register
echo r [addr]  > /sys/rk8xx/rk8xx_dbg
# Write register
echo w [addr] [value] > /sys/rk8xx/rk8xx_dbg
```

<!-- en PDF p.16 -->

Exemple d'utilisation :

<!-- en PDF p.16 -->

```text
echo r 0x2f > /sys/rk8xx/rk8xx_dbg          # Read the value of register 0x2f
echo w 0x2f 0x9c > /sys/rk8xx/rk8xx_dbg     # Set the value of register 0x2f to 0x9c
```

<!-- en PDF p.16 -->

Il est recommandé de le lire à nouveau après l'opération d'écriture pour confirmer si l'écriture a été réussie.

Note éditoriale : la table de broches utilise le PWRCTR, tandis que la prose utilise le PWRCTRL. Les orthographes sources sont conservées; vérifier la documentation matérielle avant l'adaptation.

{% endraw %}
