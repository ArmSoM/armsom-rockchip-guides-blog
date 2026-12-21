---
title: 'Guide complet Rockchip Devfreq : GPU, DDR et BUS DVFS'
description: Comprenez la configuration Rockchip GPU, DDR et BUS Devfreq, y compris les régulateurs, OPP/PVTM, IR-Drop, la compensation à basse température et la mise à l'échelle de la bande passante des scénarios/charges/VOP, avec des commandes complètes et des différences de version source.
translation_key: 058-rockchip-devfreq
slug: 058-rockchip-devfreq
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: power
products: []
tags:
- Rockchip
- Fréquence de développement
- DVFS
- OPP
- PVTM
- Linux
keywords: ArmSoM Rockchip Devfreq DVFS OPP PVTM Linux
excerpt: Comprenez la configuration Rockchip GPU, DDR et BUS Devfreq, y compris les régulateurs, OPP/PVTM, IR-Drop, la compensation à basse température et la mise à l'échelle de la bande passante des scénarios/charges/VOP, avec des commandes complètes et des différences de version source.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide complet Rockchip Devfreq : GPU, DDR et BUS DVFS

Il s'agit d'une référence de plateforme Rockchip Devfreq, pas d'un tutoriel éprouvé par ArmSoM. La table source de version produit liste toutes les puces et Linux 4.4 / 4.19; cette instruction n'établit pas de support pour chaque ArmSoM ou BSP actuel. Avant d'adapter les exemples, vérifiez la conception de la carte SoC, la conception de la puissance et le PMIC/régulateur, l'arborescence, la table OPP, le support eFuse/OTP/PVTM et le pilote SDK/BSP/kernel. Ne pas réutiliser directement les fréquences, les tensions ou les paramètres d'enregistrement sans validation. Les journaux, les conclusions d'essai et les limites de fréquence appartiennent à la source et ne sont pas des mesures ArmSoM. Aucune commande de fréquence/tension n'a été exécutée. Le chinois est V1.1.1 (26 pages), anglais V1.0.0 (30 pages). Les structures du chapitre correspondent, mais les étiquettes de version et certaines explications diffèrent; chaque corps entier est conservé sans réclamer les originaux sont la même version. Le chinois utilise la figure originale chinoise; l'anglais et le russe utilisent la figure originale anglaise. Le russe traduit l'ensemble de l'organisme technique anglais; les commentaires de code en langue source sont conservés.

| Portée de la puce source | Version du noyau |
| --- | --- |
| Toutes les puces (mention source ; validation par carte requise) | Linux 4.4 / Linux 4.19 |

[Notes éditoriales](/docs/rockchip-devfreq/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. Présentation {#1-introduction}

Devfreq est un modèle de cadre défini par le développeur du noyau pour changer dynamiquement la fréquence et la tension selon le régulateur spécifié. Il peut être efficace pour réduire la consommation d'énergie en tenant compte des performances. Devfreq est similaire à CPUFreq, mais CPUFreq n'est utilisé que pour le CPU, et Devfreq est utilisé pour les modules qui nécessitent un changement dynamique de fréquence en plus du CPU. Le cadre Devfreq est composé de gouverneur, de chef de file, de chauffeur et d'événement. Le cadre logiciel est le suivant:

![Diagramme d'architecture de l'original anglais, PDF p. 5](/docs/rockchip-devfreq/assets/en-p5-1.webp)

Devfreq gouverneur:Il est utilisé pour déterminer quand changer la fréquence et à quelle fréquence sera changée. Le noyau comprend le régulateur suivant:

- simple à la demande : changez la fréquence de manière dynamique en fonction de la charge.

- Espace utilisateur : une interface utilisateur fournie pour que l'application en mode utilisateur puisse changer de fréquence.

- Power Save : préférez la consommation d’énergie et réglez toujours la fréquence à la valeur la plus basse.

- Performance : préférez les performances et réglez toujours la fréquence à la valeur la plus élevée.

- dmc à la demande : basé sur une simple demande et prenant en charge le changement de fréquence en fonction des scènes et de la bande passante VOP, il est dédié à la mise à l'échelle de la fréquence DDR.

Noyau Devfreq： Encapsulez et résumez les gouverneurs devfreq, les pilotes devfreq et définissez une interface claire.

Pilote Devfreq : à utiliser pour initialiser la table de fréquence et définir la fréquence cible.

Événement Devfreq ： Il est utilisé pour surveiller les informations de charge de l'appareil.

## 2. Chemin du code {#2-code-path}

Code associé au gouverneur :

```text
drivers/devfreq/governor_simpleondemand.c /* simple ondemand governor */
drivers/devfreq/governor_performance.c /* performance governor */

drivers/devfreq/governor_powersave.c /* powersave governor */
drivers/devfreq/governor_userspace.c /* userspace governor */
drivers/devfreq/rockchip_dmc.c     /* dmc ondemand governor */
```

Code associé à l'événement :

```text
drivers/devfreq/devfreq-event.c
drivers/devfreq/event/rockchip-dfi.c /* monitor DDR read and write cycles */
drivers/devfreq/event/rockchip-nocp.c /* monitor bytes accessed by each module */
```

Code associé au noyau :

```text
drivers/devfreq/devfreq.c
```

Code associé au pilote :

```text
drivers/devfreq/rockchip_dmc.c                  /* DMC driver
*/

drivers/gpu/arm/midgard/backend/gpu/mali_kbase_devfreq.c /* GPU driver
*/
drivers/gpu/arm/bifrost_for_linux/backend/gpu/mali_kbase_devfreq.c /* GPU driver
*/
drivers/gpu/arm/bifrost/backend/gpu/mali_kbase_devfreq.c /* GPU driver
*/
drivers/gpu/arm/mali400/mali/linux/mali_devfreq.c /* GPU driver
*/
drivers/devfreq/rockchip_bus.c                  /* bus driver
*/
drivers/soc/rockchip/rockchip_opp_select.c    /* interface for
opp */
```

## 3. Configuration de menuconfig {#3-menuconfig-configuration}

```text
Device Drivers --->
   [*] Generic Dynamic Voltage and Frequency Scaling (DVFS) support --->
      --- Generic Dynamic Voltage and Frequency Scaling (DVFS) support

         *** DEVFREQ Governors *** /* devfreq governor */
      -*- Simple Ondemand
<*> Performance
<*> Powersave
   *** DEVFREQ Drivers ***

<*> ARM ROCKCHIP BUS DEVFREQ Driver /* bus devfreq driver */
<*> ARM ROCKCHIP DMC DEVFREQ Driver /* dmc devfreq driver */
[*] DEVFREQ-Event device Support --->
   --- DEVFREQ-Event device Support
   -*- ROCKCHIP DFI DEVFREQ event Driver /* dfi event driver */
   /* nocp event driver */
   <*> ROCKCHIP NoC (Network On Chip) Probe DEVFREQ event Driver
```

Veuillez modifier la configuration pour différentes plates-formes en fonction de la situation réelle.

## 4. Configuration de l'arborescence des périphériques {#4-device-tree-configuration}

### 4.1 Configuration GPU-DVFS {#41-gpu-dvfs-configuration}

#### 4.1.1 Configuration de l'horloge {#411-clock-configuration}

Selon la situation réelle de la plate-forme, ajouter les propriétés "clock" et "clock-names" au nœud GPU, qui est généralement dans le fichier DTSI. Si vous avez besoin de plus de détails sur la description de configuration de l'horloge, veuillez consulter la documentation de développement Rockchip horloge. Prenez RK3399 comme exemple:

```text
gpu: gpu@ff9a0000 {
   compatible = "arm,malit860",

            "arm,malit86x",
            "arm,malit8xx",
            "arm,mali-midgard";
   ...
   clocks = <&cru ACLK_GPU>;
   clock-names = "clk_mali";
   ...
};
```

#### 4.1.2 Configuration du régulateur {#412-regulator-configuration}

Selon la solution de puissance du matériel produit, ajouter la propriété -Approvisionnement - -Mali au nœud GPU, qui est généralement le fichier DTS de niveau de carte. Pour des instructions de configuration détaillées pour l'organisme de réglementation, veuillez consulter la documentation de développement relative à l'organisme de réglementation et au CMI. Prenez RK3399 comme exemple:

```text
&i2c0 {
   ...
   vdd_gpu: syr828@41 {

      compatible = "silergy,syr828";
      reg = <0x41>;
      vin-supply = <&vcc5v0_sys>;
      regulator-compatible = "fan53555-reg";
      pinctrl-0 = <&vsel2_gpio>;

      vsel-gpios = <&gpio1 14 GPIO_ACTIVE_HIGH>;
      regulator-name = "vdd_gpu";
      regulator-min-microvolt = <712500>;
      regulator-max-microvolt = <1500000>;
      regulator-ramp-delay = <1000>;
      fcs,suspend-voltage-selector = <1>;
      regulator-always-on;
      regulator-boot-on;
      regulator-initial-state = <3>;
         regulator-state-mem {
         regulator-off-in-suspend;
      };

   };
};

&gpu {
   status = "okay";
   mali-supply = <&vdd_gpu>;
};
```

#### 4.1.3 Configuration des tables OPP {#413-opp-table-configuration}

Le noyau place la configuration associée de fréquence et de tension dans l'arborescence des périphériques. Ces nœuds constitués d'informations de configuration sont appelés table OPP. Le nœud OPP Table contient la fréquence et la tension des nœuds OPP, les propriétés de configuration des fuites et les propriétés de configuration PVTM.

Pour obtenir des instructions de configuration détaillées d'OPP, reportez-vous aux documents suivants :

```text
Documentation/devicetree/bindings/opp/opp.txt
Documentation/power/opp.txt
```

##### 4.1.3.1 Ajouter une table OPP {#4131-add-opp-table}

Selon la situation réelle de la plateforme, ajouter un nœud de table OPP et ajouter "exploitation-points-v2" propriété au noeud GPU, généralement dans le fichier DTSI. Prenez RK3399 comme exemple:

```text
&gpu {
   operating-points-v2 = <&gpu_opp_table>;

};

gpu_opp_table: opp-table2 {
   compatible = "operating-points-v2";

   opp-200000000 {
      opp-hz = /bits/ 64 <200000000>; /* unit in Hz */
      opp-microvolt = <800000>;    /* unit in uV */
   };
   ...
   opp-800000000 {
      opp-hz = /bits/ 64 <800000000>;

      opp-microvolt = <1100000>;
   };
}
```

##### 4.1.3.2 Supprimer OPP {#4132-delete-opp}

Si le développeur doit supprimer certains points de fréquence, la méthode suivante peut être utilisée.

Méthode 1 : ajoutez « status = « disabeld » ; » au nœud OPP correspondant, par exemple :

Note éditoriale : l'explication de la source indique ceci désactivé, alors que le code utilise désactivé. L'écart d'origine est conservé ; vérifiez la configuration réelle par rapport au pilote.

```text
gpu_opp_table: opp-table2 {
   compatible = "operating-points-v2";


   opp-200000000 {
      opp-hz = /bits/ 64 <200000000>; /* unit in Hz */
      opp-microvolt = <800000>;    /* unit in uV */
   };
   ...
   opp-800000000 {
      opp-hz = /bits/ 64 <800000000>;
      opp-microvolt = <1100000>;
      status = "disabled";
   };
}
```

Méthode 2 : citez à nouveau le nœud de la table OPP dans le DTS au niveau de la carte et ajoutez "status = "disabeld";" au nœud OPP correspondant, par exemple :

Note éditoriale : l'explication de la source indique ceci désactivé, alors que le code utilise désactivé. L'écart d'origine est conservé ; vérifiez la configuration réelle par rapport au pilote.

```text
&gpu_opp_table {
   opp-800000000 {

      status = "disabled";
   }；
};
```

#### 4.1.4 Modifier le tableau OPP en fonction des fuites {#414-modify-opp-table-according-to-leakage}

IDDQ (Integrated Circuit Quiescent Courant) , nous l'appelons aussi fuite. La fuite du GPU signifie le courant quiescent de GPU lorsqu'il fournit une tension spécifique. Si le GPU est en logique VD, la fuite du GPU est équivalente à la fuite logique, ce qui signifie fournir une tension spécifique à la logique VD, et obtenir la valeur du courant quiescent. À la production de puce, la valeur de fuite sera écrite à eFuse ou OTP.

##### 4.1.4.1 Modifier la tension en fonction des fuites {#4141-modify-voltage-according-to-leakage}

Contexte : nous constatons que le Vmin des puces à petite fuite est plus grand que celui des puces à grande fuite lors des tests, nous pouvons donc réduire la tension des puces à grande fuite afin de réduire la consommation d'énergie et d'améliorer les performances.

Description de la fonction : obtenir la valeur de fuite GPU de eFuse ou OTP et obtenir le sélecteur de tension correspondant à la fuite d'une table particulière, puis nous pouvons trouver une propriété "opp-microvolt-&lt;selector&gt;" dans chaque OPP, c'est la tension cible pour l'OPP.

Méthode de configuration : Premièrement, vous devez ajouter le code associé pour eFuse ou OTP. Pour plus de détails, veuillez consulter les documents connexes de eFuse et OTP. Puis ajouter trois propriétés "rockchip,leak-voltage-sel", "nvmem-cells" et "nvmem-cell-names" au nœud de la table OPP. En même temps, ajouter "opp-microvolt-&lt;name&gt;" au nœud OPP selon les conditions réelles. Ces configurations sont généralement dans le fichier DTSI. Prenez RK3328 comme exemple:

Note éditoriale : l'explication de la source utilise rockchip,leak-voltage-sel, mais le code et l'original chinois utilisent rockchip,leakage-voltage-sel. Cet écart est conservé à des fins de traçabilité.

```text
gpu_opp_table: gpu-opp-table {
   compatible = "operating-points-v2";


   /*
   * Get GPU leakage from eFuse or OTP
   */
   nvmem-cells = <&gpu_leakage>;
   nvmem-cell-names = "gpu_leakage";

   /*
   * If leakage is between 1mA and 10mA, OPP will use the voltage specified by
   * opp-microvolt-L0.
   * If leakage is between 11mA and 254mA, OPP will use the voltage specified
by
   * opp-microvolt-L1

   *
   * If delete "rockchip,leakage-voltage-sel" or leakage exceed the range, OPP
will
   * use the voltage specified by "opp-microvolt".
   */
   rockchip,leakage-voltage-sel = <
      1  10  0
      11 254 1
   >;

   opp-200000000 {
      opp-hz = /bits/ 64 <200000000>;
      opp-microvolt = <950000>;

      opp-microvolt-L0 = <950000>;
      opp-microvolt-L1 = <950000>;
   };
   ...
   opp-500000000 {
      opp-hz = /bits/ 64 <500000000>;
      opp-microvolt = <1150000>;
      opp-microvolt-L0 = <1150000>;
      opp-microvolt-L1 = <1100000>;
   };
};
```

Pour désactiver cette fonctionnalité, vous pouvez supprimer la propriété "rockchip,leak-voltage-sel", puis OPP utilisera la tension spécifiée par "opp-microvolt".

Note éditoriale : l'explication de la source utilise rockchip,leak-voltage-sel, mais le code et l'original chinois utilisent rockchip,leakage-voltage-sel. Cet écart est conservé à des fins de traçabilité.

#### 4.1.5 Modifier la table OPP selon PVTM {#415-modify-opp-table-according-to-pvtm}

GPU PVTM (Process-Voltage-Temperature Monitor) est un module situé à proximité du GPU, qui peut refléter la différence de performances entre les puces. Il est affecté par le processus, la tension et la température.

##### 4.1.5.1 Modifier la tension selon PVTM {#4151-modify-voltage-according-to-pvtm}

Contexte : nous constatons que le Vmin des petites puces PVTM est plus grand que celui des grosses puces PVTM lors des tests, nous pouvons donc réduire la tension des grosses puces PVTM afin de réduire la consommation d'énergie et d'améliorer les performances.

Description de la fonction : obtenez la valeur PVTM à la tension et à la fréquence spécifiées et convertissez-la en valeur PVTM à la température de référence, et obtenez le sélecteur de tension correspondant au PVTM à partir d'un tableau particulier, puis nous pouvons trouver une propriété "opp-microvolt-&lt;selector&gt;" dans chaque OPP, c'est la tension cible pour l'OPP.

Configurer la méthode : Premièrement, ajouter le code correspondant pour PVTM. Pour les détails du code, veuillez consulter les documents connexes de PVTM. Ajouter ensuite les propriétés "rockchip,pvtm-voltage-sel", "rockchip,thermal-zone" et "rockchip,pvtm-&lt;name&gt;" au nœud de la table OPP, dans le cas de différents processus, ajouter la propriété "nvmem-cells" et "nvmem-cell-names", et ajouter la propriété "opp-microvolt-&lt;name&gt;" au nœud OPP selon les conditions réelles. Ces configurations sont généralement dans le fichier DTSI. Prenez RK3399 comme exemple:

```text
gpu_opp_table: opp-table2 {
   compatible = "operating-points-v2";


   /*
   * If PVTM value is between 0 and 121000, OPP will use the voltage specified
by
   * "opp-microvolt-L0"
   * If PVTM value is between 121001 and 125500, OPP will use the voltage
specified by
   * "opp-microvolt-L1"
   * If PVTM value is between 125501 and 128500, OPP will use the voltage
specified by
   * "opp-microvolt-L2"
   * If PVTM value is between 128501 and 999999, OPP will use the voltage
specified by

   * "opp-microvolt-L3"
   *
   * If deleted "rockchip,pvtm-voltage-sel" or PVTM value exceeds the range of
the
   * table, OPP will use the voltage specified by "opp-microvolt".
   */
   rockchip,pvtm-voltage-sel = <
      0     121000 0
      121001 125500 1
      125501 128500 2

      128501 999999 3
   >;
   /* Before get PVTM value, change GPU frequency to 200000Khz */
   rockchip,pvtm-freq = <200000>;
   /* Before get PVTM value, change GPU voltage to 900000uV */
   rockchip,pvtm-volt = <900000>;
   /* PVTM channel, format <channel sel> */
   rockchip,pvtm-ch = <3 0>;
   rockchip,pvtm-sample-time = <1000>; /* PVTM sampling time, unit is us */
   rockchip,pvtm-number = <10>; /* PVTM sampling number */
   rockchip,pvtm-error = <1000>; /* error can be afford between sampling
data */

   rockchip,pvtm-ref-temp = <41>; /* refrence temperature */
   /*
   * Proportional coefficient of temperature, when below reference temperature
use the
   * first coefficient, when higher use the second one
   */
   rockchip,pvtm-temp-prop = <46 12>;
   rockchip,thermal-zone = "gpu-thermal"; /* get temperature from soc-thermal
*/

   opp-200000000 {
      opp-hz = /bits/ 64 <200000000>;
      opp-microvolt = <800000>;

      opp-microvolt-L0 = <800000>;
      opp-microvolt-L1 = <800000>;
      opp-microvolt-L2 = <800000>;
      opp-microvolt-L3 = <800000>;
   };
   ...
   opp-800000000 {
      opp-hz = /bits/ 64 <800000000>;
      opp-microvolt = <1100000>;
      opp-microvolt-L0 = <1100000>;
      opp-microvolt-L1 = <1075000>;
      opp-microvolt-L2 = <1050000>;

      opp-microvolt-L3 = <1025000>;
   };
};
```

Pour désactiver cette fonctionnalité, vous pouvez supprimer la propriété "rockchip,pvtm-voltage-sel", OPP utilisera la tension spécifiée par "opp-microvolt".

#### 4.1.6 Modifier la table OPP en fonction de IR-Drop {#416-modify-opp-table-according-to-ir-drop}

IR-Drop est un phénomène de chute ou d'augmentation de tension dans les réseaux d'alimentation et de terre dans les circuits intégrés. Ici, nous le considérons comme le cas de tension d'ondulation en fonction de l'ondulation de puissance et de la disposition de la carte.

Contexte : Il a été constaté que les solutions de certains clients présentaient une mauvaise tension d'ondulation. Si vous utilisez la même table OPP que EVB, la tension d'une certaine fréquence sera faible, ce qui affecte la stabilité du système. Dans ce cas, la table OPP doit être ajustée en fonction de IR-Drop.

Description de la fonction : La différence entre l'ondulation de l'EVB et l'ondulation de la carte prototype à chaque fréquence est la tension qui doit être ajoutée pour cette fréquence.

Supplément traduit du CN PDF p. 11, §4.1.6 : si la tension résultante dépasse la tension maximale autorisée, ce point de fonctionnement est supprimé.

Méthode de configuration : ajoutez les propriétés "rockchip, max-volt", "rockchip, evb-irdrop" et "rockchip, board-irdrop" au nœud de la table OPP, "rockchip, board-irdrop" est généralement configuré dans le fichier DTS au niveau de la carte, les autres sont configurés dans le fichier DTSI.

En prenant RK3326 comme exemple, le DTSI est configuré comme suit :

```text
gpu_opp_table: gpu-opp-table {
   compatible = "operating-points-v2";


   rockchip,max-volt = <1175000>; /* the highest voltage, unit is uV */
   rockchip,evb-irdrop = <25000>; /* ripple voltage of EVB or SDK */
   ...
}
```

Le DTS au niveau de la carte est configuré comme suit :

```text
&gpu_opp_table {
   /*

   * max IR-drop values on different freq condition for this board!
   */
   /*
   * ripple voltage at diffrent frequencies
   * If frequency is between 200Mhz-520MHz, ripple voltage is 50000uV, the
target
   * voltage will add 25000uV(50000-25000(EVB ripple voltage))
   */
   rockchip,board-irdrop = <
      /* MHz MHz uV */
        200 520 50000
   >;
};
```

Pour désactiver cette fonctionnalité, supprimez la propriété « rockchip,board-irdrop ».

#### 4.1.7 Configuration de température étendue {#417-wide-temperature-configuration}

Une température large signifie généralement que la température ambiante est comprise entre − 40 ℃ et + 85 ℃.

Contexte : Il a été constaté que certaines plates-formes sont instables dans un environnement à basse température et peuvent être stables après une tension élevée à une certaine fréquence. Dans ce cas, la tension doit être ajustée en fonction de la température.

Description de la fonction : Lorsque le système détecte que la température est inférieure à une valeur spécifique, il augmente la tension de chaque fréquence. Si la tension d'une certaine fréquence dépasse la tension maximale limitée par le système, ces fréquences seront interdites, c'est-à-dire qu'il sera interdit de travailler sans ces fréquences. Lorsque la température revient à la température normale, la tension revient à l'état par défaut.

Méthode de configuration : pour prendre en charge les basses températures, ajoutez les propriétés "rockchip,temp-hysteresis", "rockchip,low-temp", "rockchip,low-temp-min-volt", "rockchip,low-temp-adjust-volt", "rockchip,max-volt" au nœud de la table OPP.

Ces configurations sont généralement dans le fichier DTSI, prenez RK3399 comme exemple:

```text
gpu_opp_table: opp-table2 {
   compatible = "operating-points-v2";


   /*
   * Hysteresis parameter, unit is millicelusius, prevent from entry into low
   * temperatures or high temperatures frequently
   * For example, when temperature less than 0 Celsius degrees, work on the low
   * temperature state, higher than 5 Celsius degrees, return to normal state.
   */
   rockchip,temp-hysteresis = <5000>;
   rockchip,low-temp = <0>; /* Threshold for low temperature,
millicelsius */
   rockchip,low-temp-min-volt = <900000>; /* Minimum voltage at low temperature,
uV */
   /* At lower temperature state, add 25mV to frequency at 0-800MHz */

   rockchip,low-temp-adjust-volt = <
      /* MHz MHz  uV */
        0    800  25000
   >;
   rockchip,max-volt = <1150000>; /* highest voltage, unit is uV */
   ...
}
```

#### 4.1.8 Configuration des seuils ascendants et descendants {#418-upthreshold-and-downdifferential-configuration}

Contexte : Le régulateur à la demande simple a deux paramètres, un seuil ascendant et un différentiel descendant, les valeurs par défaut sont 90 et 5. Lorsque la charge dépasse 90 %, la fréquence est ajustée à la fréquence la plus élevée. Lorsque la charge est inférieure à 90 % et supérieure à 90 %-5 %, ne modifiez pas la fréquence actuelle. Lorsque la charge est inférieure à 90 %-5 %, la fréquence sera ajustée à la valeur appropriée, de sorte que la charge soit presque 90 %-5 %/2. Avec la configuration par défaut, dans certains scénarios, le GPU n'augmentera pas la fréquence en temps opportun, ce qui entraînera une perte de trames. Il faut donc modifier la configuration.

Méthode de configuration : ajoutez les propriétés « upthreshold » et « downdifférential » au nœud GPU.

Ces configurations sont généralement dans le fichier DTSI, prenez RK3288 comme exemple:

```text
gpu: gpu@ffa30000 {
   compatible = "arm,malit764",
            "arm,malit76x",

            "arm,malit7xx",
            "arm,mali-midgard";
   reg = <0x0 0xffa30000 0x0 0x10000>;

   upthreshold = <75>;
   downdifferential = <10>;
   ...
}
```

### 4.2 Configuration DMC-DVFS {#42-dmc-dvfs-configuration}

DMC (Contrôleur de mémoire dynamique) DVFS signifie mise à l'échelle dynamique de la tension et de la fréquence DDR.

#### 4.2.1 Configuration de l'horloge {#421-clock-configuration}

Selon la situation réelle de la plateforme, ajouter la propriété "clock" au nœud DMC, qui est généralement le fichier DTSI. Si vous avez besoin de plus de détails sur la description de configuration de l'horloge, veuillez consulter la documentation de développement Rockchip horloge. Prenez RK3399 comme exemple:

```text
dmc: dmc {
   compatible = "rockchip,rk3399-dmc";
   ...

   clocks = <&cru SCLK_DDRCLK>;
   clock-names = "dmc_clk";
   ...
};
```

#### 4.2.2 Configuration du régulateur {#422-regulator-configuration}

Selon la solution d'alimentation matérielle du produit, ajoutez la propriété -approvisionnement de -centre au nœud DMC, qui est généralement dans le fichier DTS de niveau de la carte. Pour les instructions détaillées de configuration de l'organisme de réglementation, veuillez consulter la documentation de développement relative à l'organisme de réglementation et au CMI. Prenez RK3399 comme exemple:

```text
&i2c0 {
   ...

   rk808: pmic@1b {
      ...
      regulators {
         vdd_center: DCDC_REG1 {
           regulator-always-on;
           regulator-boot-on;
           regulator-min-microvolt = <750000>;
           regulator-max-microvolt = <1350000>;
           regulator-ramp-delay = <6001>;
           regulator-name = "vdd_center";
           regulator-state-mem {

              regulator-off-in-suspend;
           };
         };
      };
   };
};

&dmc {
   status = "okay";
   center-supply = <&vdd_center>;
};
```

#### 4.2.3 Configuration des tables OPP {#423-opp-table-configuration}

Le noyau place la configuration associée de fréquence et de tension dans l'arborescence des périphériques. Ces nœuds constitués d'informations de configuration sont appelés table OPP. Le nœud OPP Table contient la fréquence et la tension des nœuds OPP, les propriétés de configuration des fuites et les propriétés de configuration PVTM.

Pour obtenir des instructions de configuration détaillées d'OPP, reportez-vous aux documents suivants :

```text
Documentation/devicetree/bindings/opp/opp.txt
Documentation/power/opp.txt
```

##### 4.2.3.1 Ajouter une table OPP {#4231-add-opp-table}

Selon la situation réelle de la plateforme, ajouter un nœud de table OPP et ajouter la propriété « operation-points-v2 » au noeud DMC, généralement dans le fichier DTSI. Prenez RK3399 comme exemple:

```text
&dmc {
   operating-points-v2 = <&dmc_opp_table>;

};

dmc_opp_table: opp-table3 {
   compatible = "operating-points-v2";

   opp-200000000 {
      opp-hz = /bits/ 64 <200000000>; /* Hz */
      opp-microvolt = <900000>;    /* uV */
   };
   ...
   opp-800000000 {
      opp-hz = /bits/ 64 <800000000>;
      opp-microvolt = <900000>;

   };
};
```

##### 4.2.3.2 Supprimer OPP {#4232-delete-opp}

Si le développeur doit supprimer certains points de fréquence, la méthode suivante peut être utilisée.

Méthode 1 : ajoutez « status = « disabeld » ; » au nœud OPP correspondant, par exemple :

Note éditoriale : l'explication de la source indique ceci désactivé, alors que le code utilise désactivé. L'écart d'origine est conservé ; vérifiez la configuration réelle par rapport au pilote.

```text
dmc_opp_table: opp-table3 {
   compatible = "operating-points-v2";


   opp-200000000 {
      opp-hz = /bits/ 64 <200000000>; /* Hz */
      opp-microvolt = <800000>;    /* uV */
   };
   ...
   opp-800000000 {
      opp-hz = /bits/ 64 <800000000>;
      opp-microvolt = <900000>;
      status = "disabled";
   };
}
```

Méthode 2 : citez à nouveau le nœud "OPP Table" dans le DTS au niveau de la carte et ajoutez "status = "disabeld";" au nœud OPP correspondant, par exemple :

Note éditoriale : l'explication de la source indique ceci désactivé, alors que le code utilise désactivé. L'écart d'origine est conservé ; vérifiez la configuration réelle par rapport au pilote.

```text
&dmc_opp_table {
   opp-800000000 {
      status = "disabled";

   };
};
```

#### 4.2.4 Modifier le tableau OPP en fonction des fuites {#424-modify-opp-table-according-to-leakage}

IDDQ (Integrated Circuit Quiescent Courant) , nous l'appelons aussi fuite. La fuite du DDR signifie le courant quiescent du DDR lorsqu'il fournit une tension spécifique. À la production de puces, la valeur de fuite sera écrite à eFuse ou OTP.

Supplément traduit du CN PDF p. 15, §4.2.4 : lorsque le DDR appartient à la logique VD, la fuite DDR est équivalente à la fuite logique, mesurée comme le courant statique lorsqu'une tension spécifiée est fournie au domaine logique.

##### 4.2.4.1 Modifier la tension en fonction des fuites {#4241-modify-voltage-according-to-leakage}

Contexte : nous constatons que le Vmin des puces à petite fuite est plus grand que celui des puces à grande fuite lors des tests, nous pouvons donc réduire la tension des puces à grande fuite afin de réduire la consommation d'énergie et d'améliorer les performances.

Description de la fonction : obtenir la valeur de fuite DDR de eFuse ou OTP et obtenir le sélecteur de tension correspondant à la fuite d'une table particulière, puis nous pouvons trouver une propriété "opp-microvolt-&lt;selector&gt;" dans chaque OPP, c'est la tension cible pour l'OPP.

Configurer la méthode : Premièrement, vous devez ajouter le code associé pour eFuse ou OTP. Pour plus de détails, veuillez consulter les documents connexes de eFuse et OTP. Ensuite, ajoutez trois propriétés "rockchip,leakage-voltage-sel", "nvmem-cells" et "nvmem-cell-names" au nœud de table OPP. Entre-temps, ajouter la propriété "opp-microvolt-&lt;name&gt;" au nœud OPP selon les conditions réelles. Ces configurations sont généralement dans le fichier "DTSI". Prenez RK3328 comme exemple:

```text
dmc_opp_table: dmc-opp-table {
   compatible = "operating-points-v2";


   /*
   * Get DDR leakage from eFuse or OTP
   */
   nvmem-cells = <&logic_leakage>;
   nvmem-cell-names = "ddr_leakage";

   /*
   * If leakage is between 1mA and 10mA, OPP will use the voltage specified by
   * opp-microvolt-L0.
   * If leakage is between 11mA and 254mA, OPP will use the voltage specified
by
   * opp-microvolt-L1

   *
   * If delete "rockchip,leakage-voltage-sel" or leakage exceed the range, OPP
will
   * use the voltage specified by "opp-microvolt".
   */
   rockchip,leakage-voltage-sel = <
      1  10  0
      11 254 1
   >;

   opp-400000000 {
      opp-hz = /bits/ 64 <400000000>;
      opp-microvolt = <950000>;

      opp-microvolt-L0 = <950000>;
      opp-microvolt-L1 = <950000>;
   };
   ...
   opp-1066000000 {
      opp-hz = /bits/ 64 <1066000000>;
      opp-microvolt = <1175000>;
      opp-microvolt-L0 = <1175000>;
      opp-microvolt-L1 = <1150000>;
   };
};
```

Pour désactiver cette fonctionnalité, vous pouvez supprimer la propriété "rockchip,leakage-voltage-sel", puis OPP utilisera la tension spécifiée par "opp-microvolt".

#### 4.2.5 Modifier OPP selon PVTM {#425-modify-opp-according-to-pvtm}

##### 4.2.5.1 Modifier la tension selon PVTM {#4251-modify-voltage-according-to-pvtm}

Contexte : nous constatons que le Vmin des petites puces PVTM est plus grand que celui des grosses puces PVTM lors des tests, nous pouvons donc réduire la tension des grosses puces PVTM afin de réduire la consommation d'énergie et d'améliorer les performances.

Description de la fonction : obtenez la valeur PVTM à la tension et à la fréquence spécifiées et convertissez-la en valeur PVTM à la température de référence, et obtenez le sélecteur de tension correspondant au PVTM à partir d'un tableau particulier, puis nous pouvons trouver une propriété "opp-microvolt-&lt;selector&gt;" dans chaque OPP, c'est la tension cible pour l'OPP.

Configurer la méthode : Premièrement, ajouter le code correspondant pour PVTM. Pour les détails du code, veuillez consulter les documents connexes de PVTM. Ajouter ensuite les propriétés "rockchip,pvtm-voltage-sel", "rockchip,thermal-zone" et "rockchip,pvtm-&lt;name&gt;" au nœud de la table OPP, dans le cas de différents processus, ajouter la propriété "nvmem-cells" et "nvmem-cell-names", et ajouter la propriété "opp-microvolt-&lt;name&gt;" au nœud OPP selon les conditions réelles. Ces configurations sont généralement dans le fichier DTSI. Prenez PX30 comme exemple:

```text
dmc_opp_table: dmc-opp-table {
   compatible = "operating-points-v2";


   /*
   * If PVTM value is between 0 and 50000, OPP will use the voltage specified
by "opp-
   * microvolt-L0"
   * If PVTM value is between 50001 and 54000, OPP will use the voltage
specified by
   * "opp-microvolt-L1"
   * If PVTM value is between 54001 and 60000, OPP will use the voltage
specified by
   * "opp-microvolt-L2"
   * If PVTM value is between 60001 and 99999, OPP will use the voltage
specified by

   * "opp-microvolt-L3"
   *
   * If deleted "rockchip,pvtm-voltage-sel" or PVTM value exceeds the range of
the
   * table, OPP will use the voltage specified by "opp-microvolt".
   */
   rockchip,pvtm-voltage-sel = <
      0     50000 0
      50001 54000 1
      54001 60000 2
      60001 99999 3
   >;

   /* PVTM channel, format <channel sel>, here reuse the PVTM value of the CPU
*/
   rockchip,pvtm-ch = <0 0>;

   opp-194000000 {
      opp-hz = /bits/ 64 <194000000>;
      opp-microvolt = <950000>;
      opp-microvolt-L0 = <950000>;
      opp-microvolt-L1 = <950000>;
      opp-microvolt-L2 = <950000>;
      opp-microvolt-L3 = <950000>;
   };
   ...

   opp-786000000 {
      opp-hz = /bits/ 64 <786000000>;
      opp-microvolt = <1100000>;
      opp-microvolt-L0 = <1100000>;
      opp-microvolt-L1 = <1050000>;
      opp-microvolt-L2 = <1025000>;

      opp-microvolt-L3 = <1000000>;
      status = "disabled";
   };
};
```

Pour désactiver cette fonctionnalité, vous pouvez supprimer la propriété "rockchip,pvtm-voltage-sel", OPP utilisera la tension spécifiée par "opp-microvolt".

#### 4.2.6 Modifier la table OPP en fonction de IR-Drop {#426-modify-opp-table-according-to-ir-drop}

IR-Drop est un phénomène de chute ou d'augmentation de tension dans les réseaux d'alimentation et de terre dans les circuits intégrés. Ici, nous le considérons comme le cas de tension d'ondulation en fonction de l'ondulation de puissance et de la disposition de la carte.

Contexte : Il a été constaté que les solutions de certains clients présentaient une mauvaise tension d'ondulation. Si vous utilisez la même table OPP que EVB, la tension d'une certaine fréquence sera faible, ce qui affecte la stabilité du système. Dans ce cas, la table OPP doit être ajustée en fonction de IR-Drop.

Description de la fonction : La différence entre l'ondulation de l'EVB et l'ondulation de la carte prototype à chaque fréquence est la tension qui doit être ajoutée pour cette fréquence.

Supplément traduit du CN PDF p. 17, §4.2.6 : si la tension résultante dépasse la tension maximale autorisée, ce point de fonctionnement est supprimé.

Méthode de configuration : Ajouter les propriétés "rockchip,max-volt", "rockchip,evb-irdrop" et "rockchip,board-irdrop" au nœud de table OPP, "rockchip,board-irdrop" est généralement configuré dans le fichier DTS de niveau de carte, d'autres sont configurés dans le fichier DTSI. En prenant RK3326 comme exemple, le DTSI est configuré comme suit :

```text
dmc_opp_table: dmc-opp-table {
   compatible = "operating-points-v2";


   rockchip,max-volt = <1150000>; /* the highest voltage, unit is uV */
   rockchip,evb-irdrop = <25000>; /* ripple voltage of EVB or SDK */
   ...
}
```

Le DTS au niveau de la carte est configuré comme suit :

```text
&dmc_opp_table {
   /*

   * max IR-drop values on different freq condition for this board!
   */
   /*
   * ripple voltage at diffrent frequencies
   * If frequency is between 451Mhz-800MHz, ripple voltage is 75000uV, the
target
   * voltage will add 50000uV(75000-25000(EVB ripple voltage))
   */
   rockchip,board-irdrop = <
      /* MHz MHz uV */
        451 800 75000
   >;
};
```

Pour désactiver cette fonctionnalité, supprimez la propriété « rockchip,board-irdrop ».

#### 4.2.7 Fréquence de changement Selon scénario {#427-change-frequency-according-to-scenario}

Contexte : Si la fréquence DDR est fixe, plus la fréquence est élevée, plus la consommation d'énergie est élevée et la fréquence est basse, plus les performances sont médiocres, il est difficile de répondre aux exigences du produit. Pour certains scénarios où la bande passante DDR est relativement claire, comme le benchmark, la vidéo, la veille, etc., augmenter ou diminuer dynamiquement la fréquence DDR pour répondre à leurs différents besoins de performances ou de consommation d'énergie.

Description de la fonction : Lorsque le système entre dans certaines scènes spéciales, modifiez la fréquence de DDR à la fréquence spécifiée par le scénario. Si vous entrez plusieurs scènes en même temps, il faut la valeur maximale. Il est noté que dans les scénarios SYS_STATUS_DUALVIEW et SYS_STATUS_DUALVIEW, il ne peut pas supporter l'échelle de fréquence de DDR, de sorte qu'après avoir entré ces deux scénarios, même si vous entrez dans la scène avec une fréquence de DDR plus élevée, la fréquence de DDR se maintiendra jusqu'à la sortie de ces deux scénarios.

Méthode de configuration : Ajouter la propriété -system-status-freq--au nœud DMC, en prenant RK3399 comme exemple :

```text
&dmc {
   status = "okay";
   ...

   system-status-freq = <
      /* system status freq(KHz) */
      /*
      * Except for the scenarios defined below, this frequency is constant
used in
      * other scenarios
      */
      SYS_STATUS_NORMAL 800000
      SYS_STATUS_REBOOT 528000 /* set frequency before reboot */
      SYS_STATUS_SUSPEND 200000 /* set frequency after screen is off */
      SYS_STATUS_VIDEO_1080P 200000 /* set frequency before play 1080p video
*/
      SYS_STATUS_VIDEO_4K 600000 /* set frequency before play 4k video*/

      SYS_STATUS_VIDEO_4K_10B 800000 /* set frequency before play 4k 10bit
video */
      SYS_STATUS_PERFORMANCE 800000 /* set frequency before run benchmark */
      /* modified the minimum frequency after touching the screen */
      SYS_STATUS_BOOST 400000
      /* fixed DDR frequency before the second screen display*/
      SYS_STATUS_DUALVIEW 600000
      SYS_STATUS_ISP   600000 /* fix DDR frequency before ISP work */
   >;
}
```

#### 4.2.8 Changer la fréquence en fonction de la charge {#428-change-frequency-according-to-load}

Contexte : Peu de scénarios peuvent être couverts, les autres nécessitent de modifier dynamiquement la fréquence DDR en fonction de l'utilisation de la DDR pour optimiser les performances et la consommation d'énergie.

Description de la fonction : elle peut détecter l'utilisation du DDR régulièrement, sélectionner une fréquence cible selon l'algorithme ondeman simple en tenant compte des exigences spécifiques du scénario pour la bande passante DDR, une valeur maximale sera finalement sélectionnée. Il convient de noter que, dans le scénario SYS_STATUS_DUALVIEW et SYS_STATUS_ISP, la fréquence DDR est fixe.

Méthode de configuration : ajouter les propriétés "devfreq-events", "upthreshold", "downdifférencial", "System-status-freq", "auto-min-freq" et "auto-freq-en" au nœud DMC, en prenant RK3399 comme exemple :

```text
&dmc {
   status = "okay";
   ...

   devfreq-events = <&dfi>;  /* Monitor DDR utilization through dfi */
   /*
   * When the load exceeds 40%, change to the highest frequency,
   * When the load is less than 40% and greater than 40% -20%, maintain the
current
   * frequency
   * When the load is less than 40% -20%, it will be change to a frequency so
that
   * the load is almost equals to 40% - 20% / 2.
   */
   upthreshold = <40>;
   downdifferential = <20>;
   system-status-freq = <

      /* system status freq(KHz) */
      /*
      * Except for the scenarios defined below, this frequency is constant
used in
      * other scenarios
      */
      SYS_STATUS_NORMAL 800000
      SYS_STATUS_REBOOT 528000 /* set frequency before reboot */
      SYS_STATUS_SUSPEND 200000 /* set frequency after screen is off */
      SYS_STATUS_VIDEO_1080P 200000 /* set frequency before play 1080p video
*/
      SYS_STATUS_VIDEO_4K 600000 /* set frequency before play 4k video*/

      SYS_STATUS_VIDEO_4K_10B 800000 /* set frequency before play 4k 10bit
video */
      SYS_STATUS_PERFORMANCE 800000 /* set frequency before run benchmark */
      /* modified the minimum frequency after touching the screen */
      SYS_STATUS_BOOST 400000
      /* fixed DDR frequency before the second screen display*/
      SYS_STATUS_DUALVIEW 600000
      SYS_STATUS_ISP   600000 /* fix DDR frequency before ISP work */
   >;
   /*
   * In addition to the scenarios defined above, set the minimum frequency for
other
   * scenarios to prevent the screen splash.

   */
   auto-min-freq = <400000>;
   auto-freq-en = <1>;       /* 1 is enabled, 0 is disabled */
};
```

#### 4.2.9 Modifier la fréquence en fonction de la bande passante VOP {#429-change-frequency-according-to-vop-bandwidth}

Contexte : Après avoir activé l'auto-freq, la propriété "auto-min-freq" doit être ajoutée pour limiter la fréquence minimale afin d'éviter les écrans de démarrage. Il reste donc de la place pour optimiser la puissance dans ces scénarios, nous pouvons modifier la fréquence DDR en fonction de la bande passante VOP.

Description de la fonction : Avant chaque trame affichée, le pilote VOP calcule d'abord le besoin en bande passante DDR de cette trame, puis modifie la fréquence minimale de DDR en fonction de la bande passante.

Méthode de configuration : Ajouter la propriété "vop-bw-dmc-freq" au nœud DMC, en prenant RK3399 comme exemple :

```text
&dmc {
   status = "okay";
   ...

   /*
   * bandwidth is 0-577MB/s, the minimum DDR frequency is 200MHz.
   * bandwidth is 578-1701MB/s, the minimum DDR frequency is 300MHz.
   * bandwidth is 1702-99999MB/s, the minimum DDR frequency is 400MHz.
   */
   vop-bw-dmc-freq = <
   /* min_bw(MB/s) max_bw(MB/s) freq(KHz) */
      0    577    200000
      578  1701   300000
      1702 99999  400000
   >;
   /*

   * After support changing frequency according to VOP bandwidth, this value can
be
   * changed to a low frequency.
   */
   auto-min-freq = <200000>;
};
```

### 4.3 Configuration du BUS DVFS {#43-bus-dvfs-configuration}

En plus du GPU et du DMC, certains modules doivent également changer de fréquence et de tension de manière dynamique, comme PLL, CCI, etc., nous les classerons en BUS DVFS.

#### 4.3.1 Configuration PLL-DVFS {#431-pll-dvfs-configuration}

Contexte : Il s'avère que lorsque la fréquence de la PLL dépasse une certaine valeur sur certaines plates-formes, le domaine de tension dans lequel se trouve la PLL doit augmenter la tension, la tension doit donc être modifiée en fonction de la fréquence de la PLL.

Description de la fonction : Surveillez la fréquence PLL en enregistrant le notificateur d'horloge. Si la fréquence PLL augmente, augmentez d'abord la tension, puis augmentez la fréquence. Si la fréquence PLL diminue, diminuez d'abord la fréquence, puis diminuez la tension.

Méthode de configuration : ajoutez les propriétés "rockchip, busfreq-policy", "clocks", "clock-names", "operating-points-v2" et "Bus-supply" au nœud de l'appareil.

Prenons PX30 comme exemple, la configuration du fichier DTSI est la suivante:

```text
bus_apll: bus-apll {
   compatible = "rockchip,px30-bus";

   /*
   * Use clkfreq policy to monitor PLL frequency. If PLL frequency is raising,
   * first raise the voltage and then increase the frequency. If PLL frequency
is
   * going down, first decrease the frequency and then decrease the voltage.
   */
   rockchip,busfreq-policy = "clkfreq";
   clocks = <&cru PLL_APLL>;       /* Clock configuration */
   clock-names = "bus";
   operating-points-v2 = <&bus_apll_opp_table>; /* OPP Table configuration */
   status = "disabled";
};


bus_apll_opp_table: bus-apll-opp-table {
   compatible = "operating-points-v2";
   opp-shared;
   /*
   * If PLL frequency less than or equal to 1008MHz, voltage is 950mV,
   * if greater than 1008MHz, voltage is 1000mV
   */
   opp-1512000000 {
      opp-hz = /bits/ 64 <1512000000>;
      opp-microvolt = <1000000>;
   opp-1008000000 {
      opp-hz = /bits/ 64 <1008000000>;

      opp-microvolt = <950000>;
   };
};
```

La configuration de la carte est la suivante :

```text
&i2c0 {
   status = "okay";

   rk809: pmic@20 {
      compatible = "rockchip,rk809";
      reg = <0x20>;
      ...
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
      }

   }
}

&bus_apll {
   /*
   * regulator configuration,
   * it should be modified according to the actual product hardware power
solution
   */
   bus-supply = <&vdd_logic>;
   status = "okay";
};
```

## 5. Introduction de l'interface utilisateur {#5-user-interface-introduction}

Une fois que l'appareil a enregistré avec succès devfreq, il générera un sous-répertoire contenant l'interface du mode utilisateur dans le répertoire "/sys/class/devfreq/" , tel que "ff9a0000.gpu", vous pouvez changer de régulateur via l'interface du mode utilisateur, vérifier la fréquence actuelle, modifier la fréquence, etc., comme suit :

```text
available_frequencies /* available frequencies */
available_governors  /* available devfreq governors */

cur_freq             /* the current frequency */
governor             /* current devfreq governor */
load                 /* current load */
max_freq             /* the maximum frequency */
min_freq             /* the minimum frequency */
polling_interval     /* the polling interval in ms. 0 disables polling */
target_freq          /* the last frequency set by software*/
trans_stat           /* scaling times and running time at each frequency
*/
```

## 6. FAQ {#6-faq}

### 6.1 Comment vérifier le tableau OPP {#61-how-to-check-opp-table}

Commande de saisie ci-dessous :

```text
cat /sys/kernel/debug/opp/opp_summary
```

Prenez PX30 comme exemple:

```text
 device          rate(Hz) target(uV) min(uV) max(uV)
-------------------------------------------------------------------
 platform-dmc

                194000000  950000   950000   950000
                328000000  950000   950000   950000
                450000000  950000   950000   950000
                528000000  975000   975000   975000
                666000000  1000000 1000000  1000000
 platform-ff400000.gpu
                200000000  950000   950000   950000
                300000000  950000   950000   950000
                400000000  1025000 1025000  1025000
                480000000  1100000 1100000  1100000
 platform-bus-apll
               1008000000  950000   950000   950000

               1512000000  1000000 1000000  1000000
```

### 6.2 Comment corriger la fréquence {#62-how-to-fix-frequency}

Méthode 1: Désactiver les POP que vous n'avez pas besoin à la table OPP, laissez ce dont vous avez besoin seul. Prenez PX30 comme exemple, fixer la fréquence GPU à 400MHz.

```text
gpu_opp_table: gpu-opp-table {
   compatible = "operating-points-v2";
   ...

   opp-200000000 {
      opp-hz = /bits/ 64 <200000000>;
      opp-microvolt = <950000>;
      opp-microvolt-L0 = <950000>;
      opp-microvolt-L1 = <950000>;
      opp-microvolt-L2 = <950000>;
      opp-microvolt-L3 = <950000>;
      status = "disabled";
   };
   opp-300000000 {
      opp-hz = /bits/ 64 <300000000>;
      opp-microvolt = <975000>;

      opp-microvolt-L0 = <975000>;
      opp-microvolt-L1 = <950000>;
      opp-microvolt-L2 = <950000>;
      opp-microvolt-L3 = <950000>;
      status = "disabled";

   };
   opp-400000000 {
      opp-hz = /bits/ 64 <400000000>;
      opp-microvolt = <1050000>;
      opp-microvolt-L0 = <1050000>;
      opp-microvolt-L1 = <1025000>;
      opp-microvolt-L2 = <975000>;
      opp-microvolt-L3 = <950000>;
   };
   opp-480000000 {
      opp-hz = /bits/ 64 <480000000>;
      opp-microvolt = <1125000>;

      opp-microvolt-L0 = <1125000>;
      opp-microvolt-L1 = <1100000>;
      opp-microvolt-L2 = <1050000>;
      opp-microvolt-L3 = <1000000>;
      status = "disabled";
   };
};
```

Méthode 2: Par commande au moment de fonctionnement du périphérique. Prenons PX30 comme exemple, les commandes sont les suivantes :

```text
/* set governor to userspace */
echo userspace > /sys/class/devfreq/ff400000.gpu/governor

/* set frequency to 400MHz */
echo 400000000 > /sys/class/devfreq/ff400000.gpu/userspace/set_freq
/* check the current frequency */
cat /sys/class/devfreq/ff400000.gpu/cur_freq
```

### 6.3 Comment vérifier la fréquence actuelle {#63-how-to-check-the-current-frequency}

L'interface utilisateur de devfreq et l'interface debugfs de clock permettent de vérifier la fréquence.

Prenez PX30 comme exemple, les commandes sont les suivantes:

```text
/* Method 1: devfreq userspace interface */
cat /sys/class/devfreq/ff400000.gpu/cur_freq


/* Method 2: clock debug interface */
cat /sys/kernel/debug/clk/aclk_gpu/clk_rate
```

### 6.4 Comment vérifier la tension actuelle {#64-how-to-check-the-current-voltage}

Vous pouvez vérifier la tension à travers l'interface de débogage du régulateur. Prenez PX30 comme exemple, vérifiez la tension de GPU, la commande est la suivante:

```text
/* here vdd_logic is not fixed name, please modify */
cat /sys/kernel/debug/regulator/vdd_logic/voltage
```

### 6.5 Comment régler séparément la tension et la fréquence {#65-how-to-set-voltage-and-frequency-separately}

Prenez le GPU PX30 comme exemple, définissez la fréquence à 400MHz et la tension à 1000mV.

```text
/* set governor to userspace */
echo userspace > /sys/class/devfreq/ff400000.gpu/governor


/* set frequency to 400MHz */
echo 400000000 > /sys/kernel/debug/clk/aclk_gpu/clk_rate
cat /sys/kernel/debug/clk/aclk_gpu/clk_rate

/* set voltage to 1000mV */
echo 1000000 > /sys/kernel/debug/regulator/vdd_logic/voltage
cat /sys/kernel/debug/regulator/vdd_logic/voltage
```

Remarque : Lorsque vous augmentez la fréquence, augmentez d'abord la tension, puis augmentez la fréquence. Lorsque la fréquence diminue, réduisez d'abord la fréquence, puis diminuez la tension.

### 6.6 Comment vérifier la tension de l'OPP {#66-how-to-check-the-voltage-of-the-opp}

Si vous prenez en charge la modification de la tension selon PVTM, saisissez la commande ci-dessous :

```text
dmesg | grep pvtm
```

Prenez RK3399 comme exemple, il va imprimer comme ci-dessous:

```text
[  0.669456] cpu cpu0: temp=22222, pvtm=138792 (140977 + -2185)
[  0.670601] cpu cpu0: pvtm-volt-sel=0

[  0.683008] cpu cpu4: temp=22222, pvtm=148761 (150110 + -1349)
[  0.683109] cpu cpu4: pvtm-volt-sel=0
[  1.495247] rockchip-dmc dmc: Failed to get pvtm
[  3.366028] mali ff9a0000.gpu: temp=22777, pvtm=120824 (121698 + -874)
/* pvtm-volt-sel = 0, opp-microvolt-L0 property will be used in GPU OPP table */
[  3.366915] mali ff9a0000.gpu: pvtm-volt-sel=0
```

De même, si vous prenez en charge la modification de la tension en fonction des fuites, entrez la commande suivante et vous obtiendrez une sortie d'impression similaire.

```text
dmesg | grep leakage
```

### 6.7 Comment vérifier les fuites de courant {#67-how-to-check-current-leakage}

Commande de saisie ci-dessous

```text
dmesg | grep leakage
```

Prenez le processeur RK3399 comme exemple, il sera imprimé comme ci-dessous:

```text
[  0.656175] cpu cpu0: leakage=10
[  0.671092] cpu cpu4: leakage=20

[  1.492769] rockchip-dmc dmc: Failed to get leakage
/* leakage=15，GPU's leakage is 15mA*/
[  3.341084] mali ff9a0000.gpu: leakage=15
```

### 6.8 Comment changer la tension de l'OPP {#68-how-to-change-voltage-of-opp}

Méthode 1 : modifier directement chaque tension d’OPP.

Par exemple, ajoutez 25000uV pour 200MHz. Par défaut comme ci-dessous par exemple :

```text
opp-200000000 {
   opp-hz = /bits/ 64 <200000000>;
   opp-microvolt = <800000>;

   opp-microvolt-L0 = <800000>;
   opp-microvolt-L1 = <800000>;
   opp-microvolt-L2 = <800000>;
   opp-microvolt-L3 = <800000>;
};
```

Après changement comme ci-dessous :

```text
opp-200000000 {
   opp-hz = /bits/ 64 <200000000>;

   /* Add 25000uV for each property */
   opp-microvolt = <825000>;
   opp-microvolt-L0 = <825000>;
   opp-microvolt-L1 = <825000>;
   opp-microvolt-L2 = <825000>;
   opp-microvolt-L3 = <825000>;
};
```

Méthode 2 : Modifier la configuration IR-Drop pour changer la tension, reportez-vous au document ici chapitre 4.2.6.

Par exemple, augmenter 25000uV à la fréquence GPU 200MHz. IR-Drop par défaut comme ci-dessous par exemple:

```text
&gpu_opp_table {
   /*
   * max IR-drop values on different freq condition for this board!

   */
   /*
   * ripple voltage at diffrent frequencies
   * 200Mhz-520MHz，ripple voltage is 50000uV，the target voltage will increase
by
   * 25000uV（50000-25000(EVB ripple voltage))

   */
   rockchip,board-irdrop = <
      /* MHz MHz uV */
        200 520 50000
   >;
};
```

Après changement :

```text
&gpu_opp_table {
   /*

   * max IR-drop values on different freq condition for this board!
   */
   /*
   * ripple voltage at diffrent frequencies
   * 200Mhz-299MHz，ripple voltage is 50000uV，the target voltage will increase
by
   * 50000uV（75000-25000(EVB ripple voltage))
   * 300Mhz-520MHz，ripple voltage is 50000uV，the target voltage will increase
by
   * 25000uV（50000-25000(EVB ripple voltage))
   */
   rockchip,board-irdrop = <
      /* MHz MHz uV */

        200 299 75000 /* from 50000 to 75000 */
        300 520 50000
   >;
};
```

{% endraw %}
