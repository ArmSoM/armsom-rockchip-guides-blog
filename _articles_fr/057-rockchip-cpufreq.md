---
title: 'Guide complet Rockchip CPUFreq : CPU DVFS, OPP, PVTM et dépannage'
description: Configurer les horloges, les régulateurs et les tables OPP du processeur Rockchip ; suivez les exemples de sélection de tension de fuite/PVTM, de compensation de chute IR, de gestion de la température et de débogage. Une plateforme de référence pour évaluer les adaptations ArmSoM.
translation_key: 057-rockchip-cpufreq
slug: 057-rockchip-cpufreq
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: power
products: []
tags:
- Rockchip
- Fréquence CPU
- DVFS
- OPP
- PVTM
- Linux
keywords: ArmSoM Rockchip CPUFreq DVFS OPP PVTM Linux
excerpt: Configurer les horloges, les régulateurs et les tables OPP du processeur Rockchip ; suivez les exemples de sélection de tension de fuite/PVTM, de compensation de chute IR, de gestion de la température et de débogage. Une plateforme de référence pour évaluer les adaptations ArmSoM.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide complet Rockchip CPUFreq : CPU DVFS, OPP, PVTM et dépannage

Il s'agit d'une référence de plateforme de Rockchip CPUFreq, pas d'un tutoriel éprouvé par ArmSoM. La table source de version produit liste toutes les puces et Linux 4.4 / 4.19; cette instruction n'établit pas de support pour chaque ArmSoM ou BSP actuel. Avant d'adapter les exemples, vérifiez la conception de la carte SoC, la conception de la puissance et le PMIC/régulateur, l'arborescence, la table OPP, le support eFuse/OTP/PVTM et le pilote SDK/BSP/kernel. Ne pas réutiliser directement les fréquences, les tensions ou les paramètres d'enregistrement sans validation. Les journaux, les conclusions d'essai et les limites de fréquence appartiennent à la source et ne sont pas des mesures ArmSoM. Aucune commande de fréquence/tension n'a été exécutée. Les deux originaux sont V1.1.1 (Chinese 21 pages / Anglais 25 pages); chaque corps est conservé et les incohérences de source sont documentées. Le chinois utilise la figure originale chinoise; l'anglais et le russe utilisent la figure originale anglaise. Le russe traduit l'ensemble de l'organisme technique anglais; les commentaires de code en langue source sont conservés.

| Portée de la puce source | Version du noyau |
| --- | --- |
| Toutes les puces (mention source ; validation par carte requise) | Linux 4.4 / Linux 4.19 |

[Notes éditoriales](/docs/rockchip-cpufreq/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. Aperçu général {#1-overview}

CPUFreq est un modèle de cadre défini par le développeur du noyau pour changer dynamiquement la fréquence et la tension du processeur en fonction du régulateur spécifié. Il peut être efficace pour réduire la consommation d'énergie du CPU en tenant compte des performances du CPU. Le cadre du CPUFreq est composé de gouverneurs, de membres de base, de chauffeurs, de statistiques. L'architecture du logiciel est la suivante:

![Diagramme d'architecture de l'original anglais, PDF p. 5](/docs/rockchip-cpufreq/assets/en-p5-1.webp)

Le gouverneur du CPUFreq :Il sert à déterminer quand changer la fréquence du CPU et à quelle fréquence elle sera modifiée. Le noyau comprend le régulateur suivant:

- conservateur : changez la fréquence de manière dynamique en fonction de la charge du processeur, augmentez ou diminuez la fréquence en douceur dans une certaine proportion.

- à la demande : changez la fréquence de manière dynamique en fonction de la charge du processeur. La fréquence peut changer avec une grande plage, par exemple, changer directement de la fréquence la plus élevée à la fréquence la plus basse.

- interactif : changez la fréquence de manière dynamique en fonction de la charge du processeur, par rapport à la demande, la réponse est plus rapide, plus de paramètres et plus flexible.

- Espace utilisateur : une interface utilisateur est fournie pour que l'application en mode utilisateur puisse modifier la fréquence.

- Power Save : préférez la consommation d’énergie et réglez toujours la fréquence à la valeur la plus basse.

- Performance : préférez les performances et réglez toujours la fréquence à la valeur la plus élevée.

- schedutil：Un gouverneur spécial pour EAS. EAS (Energy Aware Scheduling) est une nouvelle génération de stratégie de planification de tâches, combinée à la stratégie CPUFreq et CPU Idle, lorsqu'elle sélectionne le CPU en cours d'exécution pour une tâche, qui prend en compte à la fois les performances et la consommation d'énergie, garantissant la consommation d'énergie du système la plus faible et n'aura pas d'impact sur les performances.

Noyau CPUFreq ： Encapsulez et résumez les gouverneurs cpufreq, les pilotes cpufreq et définissez une interface claire.

Pilote CPUFreq : utilisé pour initialiser la table de fréquence du processeur et définir la fréquence du processeur.

Statistiques CPUFreq ： Fournit des statistiques sur cpufreq.

## 2. Chemin du code {#2-code-path}

Code associé au gouverneur :

```text
drivers/cpufreq/cpufreq_conservative.c /* conservative governor */
drivers/cpufreq/cpufreq_ondemand.c /* ondemand governor */
drivers/cpufreq/cpufreq_interactive.c /* interactive governor */

drivers/cpufreq/cpufreq_userspace.c /* userspace governor */
drivers/cpufreq/cpufreq_performance.c /* performance governor */
kernel/sched/cpufreq_schedutil.c /* schedutil governor */
```

Code relatif aux statistiques :

```text
drivers/cpufreq/cpufreq_stats.c
```

Code associé au noyau :

```text
drivers/cpufreq/cpufreq.c
```

Code associé au pilote :

```text
drivers/cpufreq/cpufreq-dt.c     /* platform driver */
drivers/cpufreq/rockchip-cpufreq.c /* platform device */
drivers/soc/rockchip/rockchip_opp_select.c /* interface for changing opp */
```

## 3. Configuration {#3-configuration}

### 3.1 Configuration du menu {#31-menuconfig}

```text
CPU Power Management --->
   CPU Frequency scaling --->
      [*] CPU Frequency scaling

      <*> CPU frequency translation statistics /* cpufreq stats */
[ ]  CPU frequency translation statistics details
[*] CPU frequency time-in-state statistics
   Default CPUFreq governor (interactive) ---> /* cpufreq governor */

<*> 'performance' governor
<*> 'powersave' governor
<*> 'userspace' governor for userspace frequency scaling
<*> 'ondemand' cpufreq policy governor
-*- 'interactive' cpufreq policy governor
<*> 'conservative' cpufreq governor
[ ] 'schedutil' cpufreq policy governor
   *** CPU frequency scaling drivers ***
<*> Generic DT based cpufreq driver /* platform driver */
< > Generic ARM big LITTLE CPUfreq driver
<*> Rockchip CPUfreq driver        /* platform device */
```

Grâce au « gouverneur CPUFreq par défaut », vous pouvez sélectionner le régulateur de mise à l'échelle de fréquence et le modifier en fonction des exigences réelles du produit.

### 3.2 Configuration de l'horloge {#32-clock-configuration}

Selon la situation réelle de la plateforme, ajoutez la propriété "clock" au nœud CPU, dans lequel se trouve généralement le fichier DTSI. Si vous avez besoin de plus de détails sur la description de la configuration de l'horloge, veuillez vous référer à la documentation de développement de l'horloge Rockchip associée.

Pour les plates-formes de base non grandes, telles que RK3326, RK3328, veuillez ajouter "clocks = &lt;&cru ARMCLK&gt;;" au nœud CPU0. Prenez RK3328 comme exemple :

```text
cpu0: cpu@0 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";

   ...
   clocks = <&cru ARMCLK>;
};
```

Pour les plates-formes de base LETTLE telles que RK3368, RK3399, veuillez ajouter "clocks = &lt;&cru ARMCLKB&gt;;" à chaque nœud CPU du gros noyau et ajouter "clocks = &lt;&cru ARMCLKL&gt;;" au noeud CPU de chaque petit noyau, en prenant comme exemple RK3399:

```text
cpu_l0: cpu@0 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";

   ...
   clocks = <&cru ARMCLKL>;
};

cpu_l1: cpu@1 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";
   ...
   clocks = <&cru ARMCLKL>;
};
cpu_l2: cpu@2 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";

   ...
   clocks = <&cru ARMCLKL>;
};

cpu_l3: cpu@3 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";
   ...
   clocks = <&cru ARMCLKL>;
};

cpu_b0: cpu@100 {

   device_type = "cpu";
   compatible = "arm,cortex-a72", "arm,armv8";
   ...
   clocks = <&cru ARMCLKB>;
};

cpu_b1: cpu@101 {
   device_type = "cpu";
   compatible = "arm,cortex-a72", "arm,armv8";
   ...
   clocks = <&cru ARMCLKB>;
};
```

Remarque : Si l'horloge n'est pas configurée, le pilote CPUFreq échouera et affichera l'erreur suivante :

```text
cpu cpu0: failed to get clock: -2
cpufreq-dt: probe of cpufreq-dt failed with error -2
```

### 3.3 Configuration du régulateur {#33-regulator-configuration}

Selon la solution d'alimentation matérielle réelle du produit, ajoutez la propriété « cpu-supply » au nœud CPU, dans lequel se trouve généralement le fichier DTS au niveau de la carte. Pour des instructions de configuration détaillées du régulateur, veuillez vous référer à la documentation de développement relative au régulateur et au PMIC.

Pour les plateformes de base non-big.LETTLE, veuillez ajouter la propriété « cpu-fourniture » au nœud CPU0, en prenant RK3328 comme exemple:

```text
&i2c1 {
   status = "okay";
   rk805: rk805@18 {

      compatible = "rockchip,rk805";
      status = "okay";
      ...
      regulators {
         compatible = "rk805-regulator";
         status = "okay";
         ...
         vdd_arm: RK805_DCDC2 {
           regulator-compatible = "RK805_DCDC2";
           regulator-name = "vdd_arm";
           regulator-init-microvolt = <1225000>;

           regulator-min-microvolt = <712500>;
           regulator-max-microvolt = <1450000>;
           regulator-initial-mode = <0x1>;
           regulator-ramp-delay = <12500>;
           regulator-boot-on;
           regulator-always-on;
           regulator-state-mem {
              regulator-mode = <0x2>;
              regulator-on-in-suspend;
              regulator-suspend-microvolt = <950000>;
           };
         };

         ...
      };
   };
};

&cpu0 {
   cpu-supply = <&vdd_arm>;
};
```

Pour les plates-formes de base de Big.LETTLE, veuillez ajouter --approvisionnement de cpu à chaque nœud CPU, en prenant RK3399 comme exemple:

```text
&cpu_l0 {
   cpu-supply = <&vdd_cpu_l>;

};

&cpu_l1 {
   cpu-supply = <&vdd_cpu_l>;
};

&cpu_l2 {
   cpu-supply = <&vdd_cpu_l>;
};

&cpu_l3 {
   cpu-supply = <&vdd_cpu_l>;
};


&cpu_b0 {
   cpu-supply = <&vdd_cpu_b>;
};

&cpu_b1 {
   cpu-supply = <&vdd_cpu_b>;
};
```

Remarque : Si le régulateur n'est pas configuré, le pilote cpufreq peut toujours être chargé avec succès. On considère que la fréquence du processeur sera modifiée sans changer la tension. Mais lorsque la fréquence dépasse une certaine valeur, elle peut tomber en panne à cause de la basse tension.

### 3.4 Configuration des tables OPP {#34-opp-table-configuration}

Le noyau place la configuration associée de fréquence et de tension dans l'arborescence des périphériques. Ces nœuds constitués d'informations de configuration sont appelés table OPP. Le nœud OPP Table contient la fréquence et la tension des nœuds OPP, les propriétés de configuration des fuites et les propriétés de configuration PVTM.

Pour obtenir des instructions de configuration détaillées d'OPP, reportez-vous aux documents suivants :

```text
Documentation/devicetree/bindings/opp/opp.txt
Documentation/power/opp.txt
```

#### 3.4.1 Ajouter une table OPP {#341-add-opp-table}

Selon la situation réelle de la plateforme, ajouter un nœud de table OPP et ajouter la propriété "operation-points-v2" sous chaque noeud CPU, généralement dans le fichier DTSI. Prenez RK3328 comme exemple:

```text
cpu0: cpu@0 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";

   ...
   operating-points-v2 = <&cpu0_opp_table>;
};
cpu1: cpu@1 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";
   ...
   operating-points-v2 = <&cpu0_opp_table>;
};
cpu2: cpu@2 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";

   ...
   operating-points-v2 = <&cpu0_opp_table>;
};
cpu3: cpu@3 {
   device_type = "cpu";
   compatible = "arm,cortex-a53", "arm,armv8";
   ...
   operating-points-v2 = <&cpu0_opp_table>;
};

cpu0_opp_table: opp_table0 {
   compatible = "operating-points-v2";
   opp-shared; /* indicate the OPP Table is shared by multiple CPUs. */


   /*
   * The frequency conversion factor, it will be converted into a frequency by
a
   * certain algorithm, indicating the highest frequency limited by this
platform, and
   * the higher frequency will be deleted. For example, "13" is converted to
   * frequency "1296MHz", the frequency more than 1296MHz in the OPP Table will
be
   * deleted. It is used to prevent the error of filling in a high frequency

which
   * isn't supported by the platform and it would be no need generally.
   */
   rockchip,avs-scale = <13>;

   opp-408000000 {
      opp-hz = /bits/ 64 <408000000>; /* Hz */
      opp-microvolt = <950000 950000 1350000>;/* uV, <target min max> */
      /* ns, the time required to complete the transformation */
      clock-latency-ns = <40000>;
      /*
      * when suspend or the entire big or little cores are shut down, the CPU

      * frequency will be set to the OPP freqency. Only one OPP node contains
this
      * property in a OPP Table.
      */
      opp-suspend;
   };
   ...
   opp-1296000000 {
      opp-hz = /bits/ 64 <1296000000>;
      opp-microvolt = <1350000 1350000 1350000>;
      clock-latency-ns = <40000>;
   };
}
```

Remarque : Si la table OPP ne contient pas "operating-points-v2", cpufreq ne parviendra pas à s'initialiser, le système ne pourra pas modifier la fréquence et la tension et imprimer l'erreur comme ci-dessous :

```text
cpu cpu0: OPP-v2 not supported
cpu cpu0: couldn't find opp table for cpu:0, -19
```

#### 3.4.2 Supprimer OPP {#342-delete-opp}

Si le développeur doit supprimer certains points de fréquence, la méthode suivante peut être utilisée.

Méthode 1 : ajoutez « status = « disabeld » ; » au nœud OPP correspondant, par exemple :

Note éditoriale : l'explication de la source indique ceci désactivé, alors que le code utilise désactivé. L'écart d'origine est conservé ; vérifiez la configuration réelle par rapport au pilote.

```text
cpu0_opp_table: opp_table0 {
   compatible = "operating-points-v2";
   opp-shared;


   opp-408000000 {
      opp-hz = /bits/ 64 <408000000>;
      opp-microvolt = <950000 950000 1350000>;
      clock-latency-ns = <40000>;
   };
   ...
   opp-1296000000 {
      opp-hz = /bits/ 64 <1296000000>;
      opp-microvolt = <1350000 1350000 1350000>;
      clock-latency-ns = <40000>;
      status = "disabled";

   };
}
```

Méthode 2 : citez à nouveau le nœud "OPP Table" dans le DTS au niveau de la carte et ajoutez "status = "disabeld";" au nœud OPP correspondant, par exemple :

Note éditoriale : l'explication de la source indique ceci désactivé, alors que le code utilise désactivé. L'écart d'origine est conservé ; vérifiez la configuration réelle par rapport au pilote.

```text
&cpu0_opp_table {
   opp-1296000000 {

      status = "disabled";
   }；
};
```

### 3.5 Modifier le tableau OPP en fonction des fuites {#35-modify-opp-table-according-to-leakage}

IDDQ (Integrated Circuit Quiescent Courant) , nous l'appelons aussi fuite. La fuite du CPU signifie le courant quiescent du CPU lorsqu'il fournit une tension spécifique. À la production de puces, la valeur de fuite sera écrite à eFuse ou OTP.

#### 3.5.1 Modifier la tension en fonction des fuites {#351-modify-voltage-according-to-leakage}

Contexte : nous constatons que le Vmin des puces à petite fuite est plus grand que celui des puces à grande fuite lors des tests, nous pouvons donc réduire la tension des puces à grande fuite afin de réduire la consommation d'énergie et d'améliorer les performances.

Description de la fonction : obtenir la valeur de fuite du processeur de eFuse ou OTP et obtenir le sélecteur de tension correspondant à la fuite d'une table particulière, puis nous pouvons trouver une propriété "opp-microvolt-&lt;selector&gt;" dans chaque OPP, c'est la tension cible pour l'OPP.

Configurer la méthode : Premièrement, vous devez ajouter le code associé pour eFuse ou OTP. Pour plus de détails, veuillez consulter les documents connexes de eFuse et OTP. Ensuite, ajoutez trois propriétés "rockchip,leak-voltage-sel", "nvmem-cells" et "nvmem-cell-names" au nœud de table OPP. Entre-temps, ajouter la propriété "opp-microvolt-&lt;name&gt;" au nœud OPP selon les conditions réelles. Ces configurations sont généralement dans le fichier "DTSI". Prenez RK3328 comme exemple:

```text
cpu0_opp_table: cpu0-opp-table {
   compatible = "operating-points-v2";

   opp-shared;

   /*
   * Get CPU leakage from eFuse or OTP
   */
   nvmem-cells = <&cpu_leakage>;
   nvmem-cell-names = "cpu_leakage";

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

   opp-408000000 {
      opp-hz = /bits/ 64 <408000000>;

      opp-microvolt = <950000 950000 1350000>;
      opp-microvolt-L0 = <950000 950000 1350000>;
      opp-microvolt-L1 = <950000 950000 1350000>;
      clock-latency-ns = <40000>;
      opp-suspend;
   };
   ...
   opp-1296000000 {
      opp-hz = /bits/ 64 <1296000000>;
      opp-microvolt = <1350000 1350000 1350000>;
      opp-microvolt-L0 = <1350000 1350000 1350000>;
      opp-microvolt-L1 = <1300000 1300000 1350000>;
      clock-latency-ns = <40000>;

   };
};
```

Pour désactiver cette fonctionnalité, vous pouvez supprimer la propriété "rockchip,leak-voltage-sel", puis OPP utilisera la tension spécifiée par "opp-microvolt".

Note éditoriale : l'explication de la source utilise rockchip,leak-voltage-sel, mais le code et l'original chinois utilisent rockchip,leakage-voltage-sel. Cet écart est conservé à des fins de traçabilité.

### 3.6 Modifier la table OPP selon PVTM {#36-modify-opp-table-according-to-pvtm}

CPU PVTM (Process-Voltage-Temperature Monitor) est un module situé à proximité du CPU, qui peut refléter la différence de performances entre les puces. Il est affecté par le processus, la tension et la température.

#### 3.6.1 Modifier la tension selon PVTM {#361-modify-voltage-according-to-pvtm}

Contexte : nous constatons que le Vmin des petites puces PVTM est plus grand que celui des grosses puces PVTM lors des tests, nous pouvons donc réduire la tension des grosses puces PVTM afin de réduire la consommation d'énergie et d'améliorer les performances.

Description de la fonction : obtenez la valeur PVTM à la tension et à la fréquence spécifiées et convertissez-la en valeur PVTM à la température de référence, et obtenez le sélecteur de tension correspondant au PVTM à partir d'un tableau particulier, puis nous pouvons trouver une propriété "opp-microvolt-&lt;selector&gt;" dans chaque OPP, c'est la tension cible pour l'OPP.

Configurer la méthode : Premièrement, ajouter le code correspondant pour PVTM. Pour les détails du code, veuillez consulter les documents connexes de PVTM. Ajouter ensuite les propriétés "rockchip,pvtm-voltage-sel", "rockchip,thermal-zone" et "rockchip,pvtm-&lt;name&gt;" au nœud de la table OPP, dans le cas de différents processus, ajouter la propriété "nvmem-cells" et "nvmem-cell-names", et ajouter la propriété "opp-microvolt-&lt;name&gt;" au nœud OPP selon les conditions réelles. Ces configurations sont généralement dans le fichier DTSI. Prenez RK3288 comme exemple:

```text
cpu0_opp_table: opp_table0 {
   compatible = "operating-points-v2";
   opp-shared;


   ...
   /*
   * Get CPU process infomation from eFuese or OTP
   * If only contains one process, you should do nothing with process_version.
   * If contains more than one's, need to adding below
   */
   nvmem-cells = <&process_version>;
   nvmem-cell-names = "process";

   /*
   * IF only one process，please add property "rockchip,pvtm-voltage-sel" to OPP

Table
   * node, and add "opp-microvolt-L0","opp-microvolt-L1" to OPP node for
distinguish
   * voltage.
   * If more than one process: for example process0 and process1, if this 2
process
   * configuration different with each other, please add "rockchip,p0-pvtm-
voltage-
   * sel","rockchip,p1-pvtm-voltage-sel" to OPP Table and add "opp-microvolt-
P0-L0",
   * "opp-microvolt-P1-L0" to OPP node for distinguish voltage
   * If this 2 process are the same process configuration, adding
"rockchip,pvtm-

   * voltage-sel" is eghough.
   *
   * If PVTM value is between 0 and 14300, OPP will use the voltage specified
by "opp-
   * microvolt-L0"
   * If PVTM value is between 14301 and 15000, OPP will use the voltage
specified by
   * "opp-microvolt-L1"
   * If PVTM value is between 15001 and 16000, OPP will use the voltage
specified by
   * "opp-microvolt-L2"
   * If PVTM value is between 15001 and 16000, OPP will use the voltage

specified by
   * "opp-microvolt-L3"
   *
   * If deleted "rockchip,pvtm-voltage-sel" or PVTM value exceeds the range of
the
   * table, OPP will use the voltage specified by "opp-microvolt".
   */
   rockchip,pvtm-voltage-sel = <
      0     14300 0
      14301 15000 1
      15001 16000 2

      16001 99999 3
   >;
   /* Before get PVTM value, chang CPU frequency to 408000Khz */
   rockchip,pvtm-freq = <408000>;
   /* Before get PVTM value, change CPU voltage to 1000000uV */
   rockchip,pvtm-volt = <1000000>;
   /* PVTM channel, format <channel sel> */
   rockchip,pvtm-ch = <0 0>;
   rockchip,pvtm-sample-time = <1000>; /* PVTM sampling time, unit is us */
   rockchip,pvtm-number = <10>; /* PVTM sampling number */
   rockchip,pvtm-error = <1000>; /* error can be afford between sampling
data */

   rockchip,pvtm-ref-temp = <35>; /* refrence temperature */
   /*
   * Proportional coefficient of temperature, when below reference temperature
use the
   * first coefficient, when higher use the second one
   */
   rockchip,pvtm-temp-prop = <(-18) (-18)>;
   rockchip,thermal-zone = "soc-thermal"; /* get temperature from soc-thermal
*/

   opp-126000000 {
      opp-hz = /bits/ 64 <126000000>;
      opp-microvolt = <950000 950000 1350000>;

      opp-microvolt-L0 = <950000 950000 1350000>;
      opp-microvolt-L1 = <950000 950000 1350000>;
      opp-microvolt-L2 = <950000 950000 1350000>;
      opp-microvolt-L3 = <950000 950000 1350000>;
      clock-latency-ns = <40000>;
   };
   ...
   opp-1608000000 {
      opp-hz = /bits/ 64 <1608000000>;
      opp-microvolt = <1350000 1350000 1350000>;
      opp-microvolt-L0 = <1350000 1350000 1350000>;
      opp-microvolt-L1 = <1350000 1350000 1350000>;

      opp-microvolt-L2 = <1300000 1300000 1350000>;
      opp-microvolt-L3 = <1250000 1250000 1350000>;
      clock-latency-ns = <40000>;
   };
};
```

Pour désactiver cette fonctionnalité, vous pouvez supprimer la propriété "rockchip,pvtm-voltage-sel", OPP utilisera la tension spécifiée par "opp-microvolt".

### 3.7 Modifier la table OPP en fonction de IR-Drop {#37-modify-opp-table-according-to-ir-drop}

IR-Drop est un phénomène de chute ou d'augmentation de tension dans les réseaux d'alimentation et de terre dans les circuits intégrés. Ici, nous le considérons comme le cas de tension d'ondulation en fonction de l'ondulation de puissance et de la disposition de la carte.

Contexte : Il a été constaté que les solutions de certains clients présentaient une mauvaise tension d'ondulation. Si vous utilisez la même table OPP que EVB, la tension d'une certaine fréquence sera faible, ce qui affecte la stabilité du système. Dans ce cas, la table OPP doit être ajustée en fonction de IR-Drop.

Description de la fonction : La différence entre l'ondulation de l'EVB et l'ondulation de la carte prototype à chaque fréquence est la tension qui doit être ajoutée pour cette fréquence.

Méthode de configuration : ajoutez les propriétés "rockchip, max-volt", "rockchip, evb-irdrop" et "rockchip, board-irdrop" au nœud de la table OPP, "rockchip, board-irdrop" est généralement configuré dans le fichier DTS au niveau de la carte, les autres sont configurés dans le fichier DTSI.

Prenons RK3326 comme exemple, le DTSI est configuré comme suit:

```text
cpu0_opp_table: cpu0-opp-table {
   compatible = "operating-points-v2";

   opp-shared;

   rockchip,max-volt = <1350000>; /* the highest voltage, unit is uV */
   rockchip,evb-irdrop = <25000>; /* ripple voltage of EVB or SDK */
}
```

Le DTS au niveau de la carte est configuré comme suit :

```text
&cpu0_opp_table {
   /*
   * max IR-drop values on different freq condition for this board!

   */
   /*
   * ripple voltage at diffrent frequencies
   * If frequency is between 0MHz-815MHz, ripple voltage is 37500uV, the target
   * voltage will add 12500uV(37500-25000(EVB ripple voltage))
   * If frequency is between 816Mhz-1119MHz, ripple voltage is 50000uV, the
target
   * voltage will add 25000uV(50000-25000(EVB ripple voltage))
   * If frequency is between 816Mhz-1119MHz, ripple voltage is 50000uV, the
target
   * voltage will add 50000uV(75000-25000(EVB ripple voltage))
   */

   rockchip,board-irdrop = <
   /*MHz MHz  uV */
      0    815   37500
      816  1119  50000
      1200 1512  75000
   >;
};
```

Pour désactiver cette fonctionnalité, supprimez la propriété « rockchip,board-irdrop ».

### 3.8 Configuration de température étendue {#38-wide-temperature-configuration}

Une température large signifie généralement que la température ambiante est comprise entre − 40 ℃ et + 85 ℃.

Contexte : Il a été constaté que certaines plates-formes sont instables dans un environnement à basse température et peuvent fonctionner de manière stable après une tension élevée à une certaine fréquence. Dans ce cas, la tension doit être ajustée en fonction de la température. On constate également que la durée de vie de la puce sera raccourcie à haute température et haute tension, il est donc également nécessaire de limiter la fréquence et la tension en fonction de la température.

Description de la fonction : Lorsque le système détecte que la température est inférieure à une valeur spécifique, il augmente la tension de chaque fréquence. Si la tension d'une certaine fréquence dépasse la tension maximale limitée par le système, ces fréquences seront interdites, c'est-à-dire qu'il sera interdit de travailler sans ces fréquences. Lorsque la température revient à la température normale, la tension revient à l'état par défaut. Lorsque le système détecte que la température est supérieure à une certaine valeur, la fréquence à laquelle la tension dépasse une certaine valeur sera limitée. La température redevient normale, la limite de fréquence est libérée.

Méthode de configuration : pour prendre en charge les basses températures, ajoutez les propriétés "rockchip,temp-hysteresis", "rockchip,low-temp", "rockchip,low-temp-min-volt", "rockchip,low-temp-adjust-volt", "rockchip,max-volt" au nœud de la table OPP. Pour prendre en charge des températures élevées, ajoutez les propriétés « rockchip,temp-hysteresis », « rockchip,high-temp » et « rockchip,high-temp-max-volt » au nœud de la table OPP. Ces configurations se trouvent généralement dans le fichier DTSI.

```text
cpu0_opp_table: opp_table0 {
   compatible = "operating-points-v2";

   opp-shared;

   /*
   * Hysteresis parameter, unit is millicelusius, prevent from entry into low
   * temperatures or high temperatures frequently
   * For example, when temperature less than 0 Celsius degrees, work on the low
   * temperature state, higher than 5 Celsius degrees, return to normal state.
   * Temperature is higher than 85 Celsius degrees work on the high temperature
state,
   * less than 80 Celsius degrees to return to normal state.
   */
   rockchip,temp-hysteresis = <5000>;
   rockchip,low-temp = <0>; /* Threshold for low temperature, millicelsius*/

   rockchip,low-temp-min-volt = <900000>; /* Minimum voltage at low
temperature, uV */
   /* In lower temperature state, add 25mV to frequency at 0-1800MHz */
   rockchip,low-temp-adjust-volt = <
      /* MHz MHz  uV */
        0    1800 25000
   >;
   /* highest voltage, unit is uV */
   rockchip,max-volt = <1250000>;

   rockchip,high-temp = <85000>; /* Threshold for high temperature,
millicelsius */

   /*
   * the highest voltage at high temperature state, if value exceeds which, the
   * frequency will be ristricted
   */
   rockchip,high-temp-max-volt = <1200000>;
   ...

}
```

## 4. Introduction de l'interface utilisateur {#4-user-interface-introduction}

Les plates-formes non-big, telles que RK3288, RK3326, RK3328, toutes les cœurs partagent une horloge et ont la même interface utilisateur "/sys/devices/system/cpu/cpufreq/policy0/".

Les petites plateformes, telles que RK3368, RK3399, contiennent deux clusters, chacun ayant sa propre horloge indépendante et interface utilisateur. Par exemple, cluster0 est peu de cœurs, et l'interface est dans le répertoire "/sys/devices/system/cpu/cpufreq/ Dans la politique0/", cluster1 est de gros cœurs, et l'interface est dans le répertoire" /sys/devices/system/cpu/cpufreq/policy4/ ".

Grâce à l'interface utilisateur, vous pouvez changer le régulateur, vérifier la fréquence actuelle et modifier la fréquence, etc. comme suit :

```text
related_cpus          /* All CPUs at the same cluster*/
affected_cpus         /* All online CPUs at the same cluster */
cpuinfo_transition_latency /* the transition time of two frequencies, unit is

ns */
cpuinfo_max_freq      /* the maximun operated frequency */
cpuinfo_min_freq      /* the minimun operated frequency */
cpuinfo_cur_freq      /* current frequency get from hardware */
scaling_available_frequencies /* available frequencies */
scaling_available_governors /* available cpufreq governors */
scaling_governor      /* current cpufreq governor */
scaling_cur_freq      /* the last frequency set by software*/
scaling_max_freq      /* the maximum frequency restricted on software*/
scaling_min_freq      /* the minimum frequency restricted on software*/
scaling_setspeed      /* used to change frequency when governor is
userspace */
stats/time_in_state   /* record work time at each frequency, unit is 10ms

*/
stats/total_trans     /* record frequency scaling times */
stats/trans_table     /* record frequency scaling times of each frequency
*/
```

## 5. FAQ {#5-faq}

### 5.1 Fréquence maximale des différentes plateformes {#51-maximum-frequency-of-different-platforms}

| Jeu de puces | Noyau ARM | la fréquence maximale |
| --- | --- | --- |
| RK312x | 4 * A7 | 1200MHz |
| RK322x | 4 * A7 | 1464MHz |
| RK3288 | 4 * A17 | 1608MHz |
| RK3328 | 4 * A53 | 1296MHz |
| RK3368 | 4 * A53 + 4 * A53 | 1512MHz(grand) + 1200MHz(petit) |
| RK3399 | 2 * A72 + 4 * A53 | 1800MHz(grand) + 1416MHz(petit) |

### 5.2 Comment vérifier le tableau OPP {#52-how-to-check-opp-table}

Commande de saisie ci-dessous :

```text
cat /sys/kernel/debug/opp/opp_summary
```

Prenez PX30 comme exemple

```text
 device          rate(Hz) target(uV) min(uV) max(uV)
-------------------------------------------------------------------
 cpu0

                408000000  950000   950000  1350000
                600000000  950000   950000  1350000
                816000000  1000000 1000000  1350000
               1008000000  1125000 1125000  1350000
               1200000000  1275000 1275000  1350000
               1248000000  1300000 1300000  1350000
               1296000000  1350000 1350000  1350000
               1416000000  1350000 1350000  1350000
               1512000000  1350000 1350000  1350000
```

### 5.3 Comment changer la tension de l'OPP {#53-how-to-change-voltage-of-opp}

Méthode 1 : modifier directement chaque tension d’OPP.

Par exemple, ajoutez 25000uV pour 816MHz. Par défaut comme ci-dessous par exemple :

```text
opp-816000000 {
   opp-hz = /bits/ 64 <816000000>;

   opp-microvolt = <1075000 1075000 1350000>;
   opp-microvolt-L0 = <1075000 1075000 1350000>;
   opp-microvolt-L1 = <1050000 1050000 1350000>;
   opp-microvolt-L2 = <1000000 1000000 1350000>;
   opp-microvolt-L3 = <950000 950000 1350000>;
   clock-latency-ns = <40000>;
   opp-suspend;
};
```

Après changement comme ci-dessous :

```text
opp-816000000 {
   opp-hz = /bits/ 64 <816000000>;
   /* Unit is uV, format <target min max>, add 25000000 to target and min,

   * max is the highest voltage, don't change it.
   */
   opp-microvolt = <1100000 1100000 1350000>;
   opp-microvolt-L0 = <1100000 1100000 1350000>;
   opp-microvolt-L1 = <107500 1075000 1350000>;
   opp-microvolt-L2 = <1025000 1025000 1350000>;
   opp-microvolt-L3 = <975000 975000 1350000>;
   clock-latency-ns = <40000>;
   opp-suspend;
};
```

Méthode 2 : Modifier la configuration IR-Drop pour changer la tension, reportez-vous au document ici chapitre 3.7.

Par exemple, augmenter 25000uV à la fréquence du processeur sous 408MHz. IR-Drop par défaut comme ci-dessous par exemple:

```text
&cpu0_opp_table {
   /*

   * max IR-drop values on different freq condition for this board!
   */
   /*
   * ripple voltage at diffrent frequencies
   * 0Mhz-815MHz，ripple voltage is 37500uV，the target voltage will increase by
   * 12500uV（37500-25000(EVB ripple voltage))
   * 816Mhz-1119MHz，ripple voltage is 50000uV，the target voltage will increase
by
   * 12500uV（50000-25000(EVB ripple voltage))
   * 1200Mhz-1512MHz，ripple voltage is 75000uV，the target voltage will
increase by
   * 50000uV (75000-25000(EVB ripple voltage))
   */

   rockchip,board-irdrop = <
   /*MHz MHz  uV */
      0    815   37500
      816  1119  50000
      1200 1512  75000
   >;
};
```

Après changement :

```text
&cpu0_opp_table {
   /*
   * max IR-drop values on different freq condition for this board!

   */
   /*
   * ripple voltage at diffrent frequencies
   * 0Mhz-408Mhz,ripple voltage is 62500uV, the target voltage will increase by
   * 37500uV(62500-25000(EVB ripple voltage)
   * 409Mhz-815MHz，ripple voltage is 37500uV，the target voltage will increase
by
   * 12500uV(37500-25000(EVB ripple voltage))
   * 816Mhz-1119MHz，ripple voltage is 50000uV，the target voltage will increase
by

   * 12500uV(50000-25000(EVB ripple voltage))
   * 1200Mhz-1512MHz，ripple voltage is 75000uV，the target voltage will
increase by
   * 50000uV((75000-25000(EVB ripple voltage))
   */
   rockchip,board-irdrop = <
   /*MHz MHz  uV */
      0    408   62500 /* from 37500 to 62500 */
      409  815   37500
      816  1119  50000
      1200 1512  75000
   >;

};
```

### 5.4 Comment corriger la fréquence {#54-how-to-fix-frequency}

Méthode 1 : définissez le gouverneur sur l'espace utilisateur dans menuconfig et définissez la fréquence du processeur dans le nœud cru devicetree.

Méthode 2 : Désactiver les PPO dont vous n'avez pas besoin à la table PPO, laissez ce dont vous avez besoin seul. Prenez RK3308 comme exemple, fixez la fréquence CPU à1008Mhz, codez comme ci-dessous:

```text
cpu0_opp_table: cpu0-opp-table {
      compatible = "operating-points-v2";
      opp-shared;


      opp-408000000 {
         opp-hz = /bits/ 64 <408000000>;
         opp-microvolt = <950000 950000 1340000>;
         clock-latency-ns = <40000>;
         opp-suspend;
         status = "disabled";
      };
      opp-600000000 {
         opp-hz = /bits/ 64 <600000000>;
         opp-microvolt = <950000 950000 1340000>;
         clock-latency-ns = <40000>;

         status = "disabled";
      };
      opp-816000000 {
         opp-hz = /bits/ 64 <816000000>;
         opp-microvolt = <1025000 1025000 1340000>;
         clock-latency-ns = <40000>;
         status = "disabled";
      };
      opp-1008000000 {
         opp-hz = /bits/ 64 <1008000000>;
         opp-microvolt = <1125000 1125000 1340000>;
         clock-latency-ns = <40000>;
      };
   opp-1200000000 {
      opp-hz = /bits/ 64 <1200000000>;
      opp-microvolt = <1250000 1250000 1340000>;

      clock-latency-ns = <40000>;
      status = "disabled";
   };
   opp-1296000000 {
      opp-hz = /bits/ 64 <1296000000>;
      opp-microvolt = <1300000 1300000 1340000>;
      clock-latency-ns = <40000>;
      status = "disabled";
   };
};
```

Méthode 3 : via une commande au moment de l'exécution de l'appareil :

Les chipsets de noyau non -big.LETTLE, comme les commandes RK3288, sont les suivants :

```text
/* set governor to userspace */
echo userspace > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor

/* set frequency to 216MHz */
echo 216000 > /sys/devices/system/cpu/cpufreq/policy0/scaling_setspeed
```

Pour les chipsets de noyau de Big.LETTLE , comme RK3399, les commandes sont les suivantes :

```text
/* set LITTLE core governor to userspace */
echo userspace > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
/* set LITTLE core frequency to 216Mhz */

echo 216000 > /sys/devices/system/cpu/cpufreq/policy0/scaling_setspeed

/* set big core governor to userspace */
echo userspace > /sys/devices/system/cpu/cpufreq/policy4/scaling_governor
/* set big core frequceny to 408Mhz */
echo 408000 > /sys/devices/system/cpu/cpufreq/policy4/scaling_setspeed
```

Remarque : Le réglage de la fréquence du processeur via le nœud cpufreq modifie généralement la tension en même temps, sauf que deux fréquences maintiennent la même tension.

### 5.5 Comment vérifier la fréquence actuelle {#55-how-to-check-current-frequency}

L'interface utilisateur de cpufreq et l'interface debugfs de clock permettent de vérifier la fréquence.

Pour le chipset non big.LITTLE core, les commandes sont les suivantes

```text
/* Method 1: cpufreq userspace interface */
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_cur_freq


/* Method 2: clock debug interface */
cat /sys/kernel/debug/clk/armclk/clk_rate
```

Pour le chipset big.LITTLE core, les commandes sont les suivantes

```text
/* Method 1: cpufreq userspace interface */
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_cur_freq /* LITTLE core
frequency */

cat /sys/devices/system/cpu/cpufreq/policy4/scaling_cur_freq /* big core
frequency */

/* Method 2: clock debug interface*/
cat /sys/kernel/debug/clk/armclkl/clk_rate /* LITTLE core frequency*/
cat /sys/kernel/debug/clk/armclkb/clk_rate /* big core frequency */
```

### 5.6 Comment vérifier la tension actuelle {#56-how-to-check-current-voltage}

Pour le chipset non big.LITTLE core, les commandes sont les suivantes

```text
/* here vdd_core is not the fixing name, please modify */
cat /sys/kernel/debug/regulator/vdd_core/voltage
```

Pour le chipset big.LITTLE core, les commandes sont les suivantes

```text
/* here vdd_core_l and vdd_core_b are not the fixing name, please modify */
cat /sys/kernel/debug/regulator/vdd_core_l/voltage /* LITTLE core voltage*/

cat /sys/kernel/debug/regulator/vdd_core_b/voltage /* big core voltage*/
```

### 5.7 Comment régler séparément la tension et la fréquence {#57-how-to-set-voltage-and-frequency-separately}

Définissez le gouverneur cpufreq sur l'espace utilisateur, reportez-vous au chapitre 5.4, méthode 3.

Réglez la fréquence, utilisez l'interface de débogage d'horloge comme ci-dessous :

```text
/* For non big.LITTLE core chipset,like RK3288, set frequency to 216MHz */
echo 216000000 > /sys/kernel/debug/clk/armclk/clk_rate /* set frequency */

cat /sys/kernel/debug/clk/armclkl/clk_rate /* get frequency */

/*
 * For big.LITTLE core chipset, such as RK3399, set LITTLE core frequncy to
216MHz, set
 * big core frequency to 408MHz
 */
echo 216000000 > /sys/kernel/debug/clk/armclkl/clk_rate /* set LITTLE core
frequency */
cat /sys/kernel/debug/clk/armclkl/clk_rate /* get LITTLE core
frequency*/
echo 408000000 > /sys/kernel/debug/clk/armclkb/clk_rate /* set big core frequency
*/

cat /sys/kernel/debug/clk/armclkb/clk_rate /* get big core
frequency*/
```

Réglez la tension, utilisez l'interface de débogage du régulateur comme ci-dessous :

```text
/*
 * For non big.LITTLE core chipset,like RK3288, set voltage to 950mV
 * vdd_core is not the fixed name, please modify according to the actual

regulator
 * configuration
 */
echo 950000 > /sys/kernel/debug/regulator/vdd_core/voltage /* set voltage */
cat /sys/kernel/debug/regulator/vdd_core/voltage /* get voltage */

/*
 * For big.LITTLE core chipset, such as RK3399, LITTLE core set to 950mV, big
core set
 * to 1000mV
 * vdd_core_l and vdd_core_b are not the fixed name, please modify according to
the

 * actual regulator configuration
 */
/* set LITTLE core voltage */
echo 950000 > /sys/kernel/debug/regulator/vdd_core_l/voltage
/* get LITTLE core voltage */
cat /sys/kernel/debug/regulator/vdd_core_l/voltage
echo 950000 > /sys/kernel/debug/regulator/vdd_core_b/voltage /* set big core
voltage */
cat /sys/kernel/debug/regulator/vdd_core_b/voltage /* get big core
voltage */
```

Remarque : Avant d'augmenter la fréquence, augmentez d'abord la tension. Avant de réduire la fréquence, diminuez la fréquence puis diminuez la tension.

### 5.8 Comment vérifier la tension de l'OPP {#58-how-to-check-the-voltage-of-the-opp}

Si vous prenez en charge la modification de la tension selon PVTM, saisissez la commande ci-dessous :

```text
dmesg | grep pvtm
```

Prenez RK3399 comme exemple, il va imprimer comme ci-dessous:

```text
[  0.669456] cpu cpu0: temp=22222, pvtm=138792 (140977 + -2185)
/* pvtm-volt-sel=0, opp-microvolt-L0 property will be used in little cpu OPP
table */

[  0.670601] cpu cpu0: pvtm-volt-sel=0
[  0.683008] cpu cpu4: temp=22222, pvtm=148761 (150110 + -1349)
/* pvtm-volt-sel=1, opp-microvolt-L1 property will be used in big cpu OPP table
*/
[  0.683109] cpu cpu4: pvtm-volt-sel=1
[  1.495247] rockchip-dmc dmc: Failed to get pvtm
[  3.366028] mali ff9a0000.gpu: temp=22777, pvtm=120824 (121698 + -874)
[  3.366915] mali ff9a0000.gpu: pvtm-volt-sel=0
```

De même, si vous prenez en charge la modification de la tension en fonction des fuites, entrez la commande suivante et vous obtiendrez une sortie d'impression similaire.

```text
dmesg | grep leakage
```

### 5.9 Comment vérifier les fuites de courant {#59-how-to-check-current-leakage}

Commande de saisie ci-dessous

```text
dmesg | grep leakage
```

Prenez le processeur RK3399 comme exemple, il sera imprimé comme ci-dessous:

```text
[  0.656175] cpu cpu0: leakage=10 /* leakage=10，little cpu leakage is 10mA */
[  0.671092] cpu cpu4: leakage=20 /* leakage=20，big cpu leakage is 20mA */
[  1.492769] rockchip-dmc dmc: Failed to get leakage

[  3.341084] mali ff9a0000.gpu: leakage=15
```

{% endraw %}
