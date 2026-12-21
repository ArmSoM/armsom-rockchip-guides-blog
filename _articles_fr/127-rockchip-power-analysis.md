---
title: 'Analyse et optimisation de la puissance des puces de roche : mesure, processeur, DDR et contrôle thermique'
description: 'Analyse et optimisation de la puissance des puces de roche: mesure, processeur, DDR et commande thermique — V1.0.1'
excerpt: 'Analyse et optimisation de la puissance des puces de roche : mesure, processeur, DDR et contrôle thermique'
translation_key: 127-rockchip-power-analysis
slug: 127-rockchip-power-analysis
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: power
products: []
tags:
- ArmSoM
- Rockchip
- DVFS
- CPUFREQ
- DEVFREQ
- DDR
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Analyse et optimisation de la puissance des puces de roche : mesure, processeur, DDR et contrôle thermique

Texte technique complet de la version chinoise RK-KF-YF-176 et de la version anglaise RK-KF-YF-177, tous deux V1.0.1. Bien que la source indique tous les chips/kernels, ses exemples concernent RK3399, RK3126/RK816, RK3326, PX30 et les anciennes interfaces de calibrage de fréquences Linux/Android et cgroup. Traitez cela comme une référence de plate-forme pour ArmSoM : vérifiez les interfaces SoC, les rails de puissance, PMIC, BSP, les interfaces du noyau et les points de mesure. Ne pas réutiliser directement les paramètres de tension ou les chemins d'enregistrement. Toutes les mesures sont des exemples sources, et non des tests ArmSoM; aucun changement de tension, arrêt du noyau ou essais matériels n'a été effectué. Les chiffres chinois proviennent du PDF chinois; EN/RU/DE utilisent les chiffres PDF anglais, dont certaines étiquettes de matériel restent chinoises.

> Les ambiguïtés de source conservées : section 1.3 imprime `80%90%`; Chinese section 3.1 dit explicitement `~80%-90%`. Un séparateur manquant n'est pas traité comme une plage vérifiée. Les commentaires du CPU attribuent -10ms cycle - -`cpu.cfs_quota_us=10000` et -5ms temps de fonctionnement -`cpu.cfs_period_us=5000`, un conflit sémantique. Commentaires DDR `40%-2%/2` est également en conflit avec `downdifferential=<20>`. Certaines lignes de commande source se terminent vraiment dans un bloc autonome `<`; les extraits DTS ne sont pas des supports de fermeture. Ils sont conservés, non présentés comme des scripts directement exécutables. L'orthographe originale `Contex`, les étiquettes cpustats kHz et la revendication que cpu.shares n'affecte pas la puissance ne sont pas corrigées silencieusement. Vérifier contre le noyau et le pilote avant utilisation.

[ArmSoM Docs](https://docs.armsom.org/) · [Documentation du noyau Linux](https://docs.kernel.org/)

## 1. Concept de base {#1-basic-concept}

### 1.1 Fréquence (clk) et tension {#11-frequency-clk-and-voltage}

En général, il y a beaucoup de modules à l'intérieur de SoC, tels que ARM, GPU, DDR, I2C, SPI, USB, etc. Lorsque chaque module fonctionne, la partie logique numérique nécessite une fréquence appropriée et une tension correspondante. Plus la fréquence du module est élevée, plus la tension est élevée. La fréquence et la tension sont deux paramètres importants de consommation d'énergie.

### 1.2 Domaine de tension (VD) et domaine de puissance (PD) {#12-voltage-domainvd-and-power-domainpd}

En général, tous les modules de SoC ont une partie logique numérique et une partie IO. La partie logique numérique est principalement responsable de l'informatique et du contrôle de l'état, et la partie IO est principalement responsable de la transmission du signal d'interface (certains modules n'ont pas d'IO, comme ARM, GPU, etc.). Généralement, les alimentations de la logique numérique et des OI sont séparées. La consommation d'énergie de la pièce IO est généralement fixe, tandis que la consommation d'énergie de la partie logique numérique change beaucoup en raison de l'influence de la fréquence et de la tension. Afin d'optimiser la consommation d'énergie, la partie logique numérique à l'intérieur de la puce est divisée en domaine de tension et domaine de puissance selon le module. Le domaine tension signifie le domaine où plusieurs modules à l'intérieur de la puce partagent une alimentation externe. Il peut régler ou allumer/éteindre la tension indépendamment. Généralement, les modules avec une tension de fonctionnement similaire et une consommation d'énergie peu élevée peuvent être placés dans le même domaine de tension. Mais si la consommation d'énergie est très importante, il est préférable d'utiliser un domaine de tension séparé, qui est pratique pour gérer la consommation d'énergie et aussi éviter le courant de pointe dépassant la limite de l'alimentation externe. Pour que tous les modules puissent fonctionner normalement, il faut régler la tension du domaine de tension à la tension requise du module avec la plus haute tension requise (à l'exclusion du module fermé). Un domaine de tension peut contenir de nombreux modules et ces modules ne fonctionnent généralement pas en même temps. Avec l'alimentation électrique, les modules ne fonctionnant pas auront des fuites. Afin de réduire les fuites, nous allons généralement diviser un domaine de tension en plusieurs zones, et chaque zone peut allumer/éteindre indépendamment l'alimentation. Après que certaines zones ont coupé l'alimentation électrique, elle sera isolée des autres modules et réduira considérablement les fuites. Ce type de zone est appelé domaine de puissance. Prenons par exemple RK3399, il y a 6 VD : VD_CORE_B : incluant deux gros cœurs Contex-A72, la consommation d'énergie est relativement grande, donc séparer un domaine de tension. VD_CORE_L : y compris quatre petites carottes Contex-A53, la consommation d'énergie est relativement grande, donc séparer un domaine de tension. VD_LOGIC: comprenant certains contrôleurs périphériques et bus système, tels que USB, EMMC, GMAC, SPI, I2C, EDP, VOP, AXI, AHB, APB, etc. VD_CENTER: y compris le contrôleur vdpu, vepu, iep, rga et DDR.

VD_GPU: y compris GPU, la consommation d'énergie est relativement grande, donc séparer un domaine de tension. VD_PMU: y compris PMU, SRAM, GPIO, PVTM et autres modules relatifs au processus de suspension et de reprise. Le diagramme de bloc est comme ci-dessous:

![RK3399 domaines tension et puissance](/docs/rockchip-power-analysis/assets/en-p005-figure-01.webp)

*RK3399 domaines de tension et d'alimentation*

### 1.3 DCDC (courant direct) et OAL (régulateur de faible taux d'abandon) {#13-dcdc-direct-current-and-ldo-low-dropout-regulator}

Les alimentations extérieures de la SoC comprennent principalement DCDC et LDO. DCDC signifie généralement une alimentation de commutation avec un haut rendement de conversion; la source imprime son efficacité à 80%90% sans séparateur clair. Utilisez DCDC pour améliorer l'efficacité à des courants élevés. Avec LDO, le courant d'entrée est égal au courant de sortie, donc l'efficacité est la tension de sortie/entrée. Pour les entrées 3.8V et 1.0V, l'efficacité est de 1V/3.8V=26,3%, ce qui est faible. Dans le système RK3126+RK816, les quatre sorties RK816 BUCK fournissent ARM, LOG, DDR et IO parce que ces courants sont relativement importants (BUCK est un DCDC progressif). Ses six AMT fournissent des PLL, des PHY et des périphériques avec des courants généralement plus petits. Le diagramme suit.

![Alimentation en RK3126 et RK816](/docs/rockchip-power-analysis/assets/en-p006-figure-01.webp)

* Alimentation en RK3126 et RK816*

### 1.4 Consommation statique et consommation dynamique {#14-static-power-consumption-and-dynamic-power-consumption}

La consommation d'énergie statique est la consommation d'énergie consommée par la fuite de transistor lorsque les modules internes de SoC ne fonctionnent pas. La consommation d'énergie statique augmentera avec l'augmentation de la température et de la tension. La consommation d'énergie dynamique est la consommation d'énergie consommée par la conversion du circuit interne lorsque les modules internes de SoC fonctionnent. La consommation d'énergie dynamique augmentera avec l'augmentation de la fréquence et de la tension.

Formule de puissance dynamique : C est constant, V est tension et F est fréquence.

```text
    /* C is constant, V is voltage, F is frequency*/
    P(d)= C * V^2 * F
```

### 1.5 DVFS (Voltage dynamique et calibrage de fréquence), CPUFREQ et DEVFREQ {#15-dvfsdynamic-voltage-and-frequency-scaling-cpufreq-and-devfreq}

Plus la fréquence de fonctionnement du module et la tension sont élevées, plus la consommation d'énergie est élevée. Il faut donc ajuster dynamiquement la fréquence et la tension pour optimiser la consommation d'énergie. Lorsque le système est au ralenti, réduire la fréquence et la tension, lorsque le système est occupé, augmenter la fréquence et la tension.

DVFS est la technologie de tension dynamique et de mise à l'échelle des fréquences, qui est la mise en œuvre de la technologie de base de CPUFREQ et DEVFREQ. CPUFREQ est le cadre logiciel de l'échelle dynamique des fréquences du processeur, y compris plusieurs stratégies d'échelle de fréquence différentes. Pour plus de détails, veuillez consulter le document --Rockchip-Developer-Guide-Linux4.4-CPUFreq-CN. DEVFREQ est le cadre logiciel de la mise à niveau dynamique des fréquences périphériques (sans compter les CPU), y compris plusieurs stratégies de mise à niveau de fréquences différentes. Pour plus de détails, veuillez consulter le guide de -Rockchip-Developer-Guide-Linux4.4-Devfreq.

## 2. Mesure de la consommation d'énergie {#2-power-consumption-measurement}

Avant d'optimiser la consommation d'énergie, il faut mesurer la tension et le courant de chaque alimentation, analyser les données et ensuite optimiser en conséquence. Note: la température est un paramètre important qui affecte la consommation d'énergie, il faut donc enregistrer la température en temps réel lors de la mesure de la consommation d'énergie. La commande d'acquérir la température est la suivante:

```text
cat /sys/class/thermal/thermal_zone0/temp
```

### 2.1 Méthode de mesure {#21-measurement-method}

Série brancher une résistance R dans le circuit pour mesurer la différence de tension U entre les deux côtés de la résistance, puis le courant I=U/R. Généralement ici nous utilisons la résistance avec 0,01 ohm, mais vous devez ajuster la résistance en fonction du courant. Prenez RK3399 EVB board par exemple, par cette méthode, la série relie 0,01 ohm résistance à la sortie de VDD_CPU_B, VDD_CPU_L, VCC_1V8 et VCC_DDR, comme indiqué dans l'image ci-dessous:

![Circuit de mesure du courant de l'EVB RK3399](/docs/rockchip-power-analysis/assets/en-p007-figure-01.webp)

* Circuit de mesure du courant de RK3399 EVB*

### 2.2 Outil de mesure {#22-measurement-tool}

Comme il y a de nombreux canaux de puissance nécessaires pour être mesurés, utiliser un capteur de tension/courant multicanaux peut améliorer efficacement l'efficacité des essais. PowerMeterage est l'outil de collecte de tension/courant développé par RockChip et il peut mesurer 20 canaux de données de consommation d'énergie en même temps. L'interface est la suivante:

![Exemple d'interface source PowerMeterage](/docs/rockchip-power-analysis/assets/en-p008-figure-01.webp)

*Exemple d'interface source PowerMeterage*

La connexion matérielle de PowerMeterage est la suivante :

![Connexion matérielle PowerMeterage](/assets/localized/figures/en/53535584b41b635e6817.webp)

* Connexion matérielle PowerMeterage

## 3. Analyse des données de consommation d'énergie {#3-power-consumption-data-analysis}

### 3.1 Calculer la consommation d'énergie théorique {#31-calculate-theoretical-power-consumption}

Utilisez PowerMeterage pour séparer la consommation de rail. Convertir DCDC en batterie en utilisant l'efficacité de la source imprimée à 80%90% (la section chinoise 3.1 écrit explicitement ~80%-90%). Le courant de sortie LDO est égal au courant d'entrée. Convertir les fournitures DCDC, LDO et autres au côté batterie et les additionner pour estimer la consommation totale. Une grande différence par rapport à la consommation de batterie mesurée peut indiquer une fuite et nécessite une analyse plus approfondie. Ce qui suit est l'exemple de bureautique statique de RK3326 EVB.

Note : Comme le résultat de chaque essai doit être converti en consommation de la batterie, il est donc plus pratique de comparer le courant effectivement mesuré de la batterie avec le courant théorique sur la batterie.

| Tapez | alimentation électrique | Tension (V) | courant(mA) | Courant théorique sur batterie- 3.8V(mA) | Remarque |
| --- | --- | --- | --- | --- | --- |
| DC/DC | VDD_ARM | 0.96 | 10.20 | 3.23 | Avec 80% d'efficacité, formule de conversion: V * I / efficacité / tension de la batterie |
| DC/DC | VDD_LOG | 0.96 | 89.30 | 28.20 | Par exemple: courant théorique de VDD_LOG sur batterie (3.8V) = 0,96 * 89,3 / 0,8 / 3,8 = 28,2 |
| DC/DC | VCC_DDR | 1.26 | 38.50 | 15.91 |  |
| DC/DC | VCC_IO | 2.99 | 4.50 | 4.43 |  |
| LDO | VCC_1V8 | 1.81 | 28.80 | 28.80 | Le courant de sortie de LDO est égal au courant d'entrée |
| LDO | VDD_1V0 | 1.00 | 10.90 | 10.90 |  |
| LDO | VCC3V0_PMU | 3.01 | 1.20 | 1.20 |  |
| batterie | VBAT | 3.81 | 94.60 | 92.67 | La valeur théorique est similaire à la valeur réellement mesurée |

### 3.2 Comparer avec les données EVB {#32-compare-with-evb-data}

Divisez les données de consommation d'énergie de chaque trajet, comparez avec les données d'EVB dans le même scénario et vérifiez s'il y a problème. Par exemple, voici la comparaison de la consommation statique d'énergie de bureau entre RK3326 EVB et l'appareil client, on peut voir que la consommation d'énergie de l'ARM et de LOG du conseil client est anormale et doit analyser plus avant.

| Tapez | Fourniture | Tension EVB (V) | Courant EVB (mA) | Tension du client (V) | Client actuel (mA) |
| --- | --- | --- | --- | --- | --- |
| DC/DC | VDD_ARM | 0.96 | 10.20 | 1.10 | 212.50 |
| DC/DC | VDD_LOG | 0.96 | 89.30 | 1.00 | 151.30 |
| DC/DC | VCC_DDR | 1.26 | 38.50 | 1.27 | 40.50 |
| DC/DC | VCC_IO | 2.99 | 4.50 | 2.99 | 4.80 |
| LDO | VCC_1V8 | 1.81 | 28.80 | 1.81 | 29.80 |
| LDO | VDD_1V0 | 1.00 | 10.90 | 1.00 | 10.20 |
| LDO | VCC3V0_PMU | 3.01 | 1.20 | 3.01 | 1.40 |
| batterie | VBAT | 3.81 | 94.60 | 3.81 | 191.6 |

### 3.3 Analyse des données pour chaque chemin {#33-data-analysis-for-each-path}

#### 3.3.1 VDD_CORE/VDD_CPU/VDD_ARM {#331-vdd_corevdd_cpuvdd_arm}

Ces trois noms sont le même pouvoir, c'est-à-dire le noyau de l'ARM. Cette consommation d'énergie peut être analysée principalement sous les aspects suivants : Confirmer si la table de tension de fréquence (opp-table) est normale ou non, si la tension mesurée est conforme ou non à la tension définie. Les commandes relatives sont les suivantes :

```text
/* Acquire the frequency voltage table, target column means the voltage required
by some frequency */
cat /sys/kernel/debug/opp/opp_summary
 device                rate(Hz)    target(uV)    min(uV)    max(uV)
-------------------------------------------------------------------
...
 cpu0
                      408000000       950000      950000     1350000
                      600000000       950000      950000     1350000
                      816000000      1000000     1000000     1350000
                     1008000000      1125000     1125000     1350000
                     1200000000      1275000     1275000     1350000
                     1248000000      1300000     1300000     1350000
                     1296000000      1350000     1350000     1350000

/* Check the frequency scaling strategy currently used by cpufreq, cpu frequency
scaling is enabled with the default interactive strategy */
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
interactive
/* Set userspace strategy to fix the frequency of cpu, then set different
frequencies, compare the set voltage with the measured voltage */
echo userspace > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
userspace

/* Check the frequency point supported by cpufreq */
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_frequencies
408000 600000 816000 1008000 1200000 1248000 1296000

/* Set the fixed frequency */
echo 408000 > /sys/devices/system/cpu/cpu0/cpufreq/scaling_setspeed

/* Confirm current frequency*/
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
408000

/* Confirm current voltage, and compare with measured value, vdd_arm represents
the name of regulator, which is differnt for differnt projects*/
cat /sys/kernel/debug/regulator/vdd_arm/voltage
950000

/* Acquire current voltages of all regulators*/
cat /sys/kernel/debug/regulator/regulator_summary
 regulator                      use open bypass voltage current     min     max
-------------------------------------------------------------------------------
...
 vcc3v8_sys                       0   12      0  3800mV     0mA  3800mV  3800mV
    deviceless                                                      0mV     0mV
    vdd_logic                     0    4      0   950mV     0mA   950mV  1350mV
       dmc                                                        950mV  1350mV
       ff400000.gpu                                               950mV  1350mV
       bus-apll                                                   950mV  1350mV
       deviceless                                                   0mV     0mV
    vdd_arm                       0    2      0   950mV     0mA   950mV  1350mV
       cpu0                                                       950mV  1350mV
       deviceless                                                   0mV     0mV
...
```

Vérifiez le chargement de cpu, analysez s'il y a une tâche irrégulière ou interrompez.

```text
/* Use top command to check the task loading, the output of top with different
versions will have difference, this version of top supports to check the thread
and the running cpu of the thread */
top -m 5 -t
User 51%, System 2%, IOW 0%, IRQ 0%
User 712 + Nice 0 + Sys 33 + Idle 634 + IOW 0 + IRQ 0 + SIRQ 0 = 1379

/* PR column represents currently running cpu of the thread, the sum of all cpu
loading percentage is equal to 100%, so the highest loading percentage of each
cpu is 100%/NR_CPU, the highest loading percentage of each CPU of SoC with 4
cores is 25% */
  PID   TID PR CPU% S     VSS     RSS PCY UID      Thread          Proc
 2631  2631  3  25% R   3104K    552K  fg root     busybox         busybox
 2632  2632  2  25% R   3104K    552K  fg root     busybox         busybox
 2633  2633  1   3% R    740K    400K  fg root     top             /data/top
  255   476  0   0% S  15492K   4988K  fg system   HwBinder:255_1  /vendor/bin/hw/android.hardware.sensors@1.0-service
  419   478  1   0% S 3770752K 256884K  fg system   SensorService   system_server

/* Use cpustats to observe the frequency change of cpu */
cpustats
Total: User 600 + Nice 0 + Sys 3 + Idle 591 + IOW 0 + IRQ 0 + SIRQ 0 = 1194
  408000kHz 0 +
  600000kHz 0 +
  816000kHz 0 +
  1008000kHz 0 +
  1200000kHz 0 +
  1248000kHz 0 +
  1296000kHz 0 +
  1416000kHz 0 +
  1512000kHz 1200 = 1200 /* within the statistic time, there are 1200 system
jiffies in total, 1512M running for 1200 jiffies */
/* from below, we can see the loading status of each cpu, including user mode,
kernel mode, interrupt and idle time */
cpu0: User 0 + Nice 0 + Sys 1 + Idle 294 + IOW 0 + IRQ 0 + SIRQ 0 = 295
cpu1: User 299 + Nice 0 + Sys 1 + Idle 0 + IOW 0 + IRQ 0 + SIRQ 0 = 300
cpu2: User 1 + Nice 0 + Sys 1 + Idle 296 + IOW 0 + IRQ 0 + SIRQ 0 = 298
cpu3: User 300 + Nice 0 + Sys 1 + Idle 0 + IOW 0 + IRQ 0 + SIRQ 0 = 301

/* check the ratio of running time for each frequency through cpufreq node, time
unit: jiffies */
cat /sys/devices/system/cpu/cpu0/cpufreq/stats/time_in_state
408000 718186
600000 548
816000 368
1008000 1578
1200000 1104
1248000 84
1296000 101
1416000 678
1512000 47495

/* check the inturrupt quantity of all peripherals */
cat /proc/interrupts
           CPU0       CPU1       CPU2       CPU3
  1:          0          0          0          0     GICv2  29 Edge     arch_timer
  2:     181898     165057     636772     839244     GICv2  30 Edge     arch_timer
  5:     180743      39000      28905      65189     GICv2  62 Level     rk_timer
 13:     260634          0          0          0     GICv2  39 Level     ff180000.i2c
 14:     354805          0          0          0     GICv2  40 Level     ff190000.i2c
 15:          0          0          0          0     GICv2  41 Level     ff1a0000.i2c
...
```

#### 3.3.2 VDD_GPU {#332-vdd_gpu}

La consommation de puissance de VDD_GPU confirme principalement si la table de tension de fréquence est normale ou non, si la tension mesurée est compatible avec la tension définie ou non, en utilisant le nœud devfreq. Remarque : certains modules GPU de puces ne possèdent pas de VD séparé et il mettra GPU dans VDD_LOGIC, ici est nécessaire pour confirmer si la tension de VDD_LOGIC est normale ou non.

```text
/* acquire the frequency voltage table */
cat /sys/kernel/debug/opp/opp_summary
 device                rate(Hz)    target(uV)    min(uV)    max(uV)
-------------------------------------------------------------------
...
 platform-ff400000.gpu
                      200000000       950000      950000      950000
                      300000000       950000      950000      950000
                      400000000      1025000     1025000     1025000
                      480000000      1100000     1100000     1100000
                      520000000      1150000     1150000     1150000
...

/* check the frequency scaling strategy currently used by gpu devfreq, gpu
frequency scaling is enabled with the default simple_ondemand strategy */
cat /sys/class/devfreq/ff400000.gpu/governor
simple_ondemand

/* Set userspace strategy to fix the frequency of gpu, then set different
frequencies, compare the set voltage with measured voltage */
echo userspace > /sys/class/devfreq/ff400000.gpu/governor
cat /sys/class/devfreq/ff400000.gpu/governor
userspace

/* check the frequency points supported by gpu devfreq */
cat /sys/class/devfreq/ff400000.gpu/available_frequencies
520000000 480000000 400000000 300000000 200000000

/* set the fixed frequency */
echo 200000000 > /sys/class/devfreq/ff400000.gpu/userspace/set_freq

/* confirm current frequency */
cat /sys/class/devfreq/ff400000.gpu/cur_freq
200000000

/* confirm current voltage, and compare with measued value */
cat /sys/kernel/debug/regulator/vdd_gpu/voltage
950000

/* check gpu loading */
cat /sys/class/devfreq/ff400000.gpu/load
0@200000000Hz
```

ff400000 est l'adresse du registre GPU, donc ff400000.gpu varie par puce.

#### 3.3.3 VDD_LOGIC {#333-vdd_logic}

Généralement VDD_LOGIC contiendra de nombreux modules, afin de gérer la consommation d'énergie de façon pratique, il sera divisé en plusieurs PD en interne. La consommation d'énergie peut être analysée principalement à partir des aspects suivants : Confirmer la fréquence de fonctionnement et l'état de commutation de chaque module.

```text
cat /sys/kernel/debug/clk/clk_summary
   clock                         enable_cnt  prepare_cnt        rate   accuracy phase
----------------------------------------------------------------------------------------
 xin24m                                   9           10    24000000          0 0
...
    pll_gpll                              1            1  1200000000          0 0
       gpll                               9           20  1200000000          0 0
          clk_sdio_div50                  1            1   100000000          0 0
             clk_sdio                     1            5   100000000          0 0
                sdio_sample               0            1    50000000          0 0
                sdio_drv                  0            1    50000000          0 180
          clk_emmc_div50                  1            1   300000000          0 0
             clk_emmc                     1            5   300000000          0 0
                emmc_sample               0            1   150000000          0 42
                emmc_drv                  0            1   150000000          0 180
...
```

Confirmer l'état de chaque commutateur.

```text
cat /sys/kernel/debug/pm_genpd/pm_genpd_summary                                <
domain                          status          slaves
    /device                                             runtime status
----------------------------------------------------------------------
pd_gpu                          off
    /devices/platform/ff400000.gpu                      suspended
pd_vi                           off
    /devices/platform/ff4a8000.iommu                    suspended
pd_vo                           on
    /devices/platform/ff460f00.iommu                    active
    /devices/platform/ff470f00.iommu                    suspended
    /devices/platform/ff2e0000.video-phy                suspended
    /devices/platform/ff450000.dsi                      active
    /devices/platform/ff460000.vop                      active
    /devices/platform/ff470000.vop                      suspended
    /devices/platform/ff480000.rk_rga                   suspended
pd_vpu                          off
    /devices/platform/ff440440.iommu                    suspended
    /devices/platform/ff442800.iommu                    suspended
    /devices/platform/vpu_combo                         suspended
pd_mmc_nand                     on
    /devices/platform/ff380000.dwmmc                    unsupported
    /devices/platform/ff390000.dwmmc                    unsupported
    /devices/platform/ff3b0000.nandc                    active
pd_gmac                         off
pd_sdcard                       off
pd_usb                          on
    /devices/platform/ff300000.usb                      active
```

Généralement, le module DDR est mis en VDD_LOGIC, et la consommation de courant du module DDR est relativement grande, utilisez la même stratégie devfreq que le GPU pour optimiser la consommation d'énergie, donc il faut confirmer la table de tension de fréquence et la tension mesurée. DDR possède également certaines configurations à faible consommation d'énergie, telles que pd_idle, sr_idle, interrupteur d'odt et d'autres configurations de synchronisation. Le processus de débogage est relativement complexe, vous devez vous référer au document détaillé de DDR.

```text
cat /sys/kernel/debug/opp/opp_summary
 device                rate(Hz)    target(uV)    min(uV)    max(uV)
-------------------------------------------------------------------
 platform-dmc
                      194000000       950000      950000      950000
                      328000000       950000      950000      950000
                      450000000       950000      950000      950000
                      528000000       975000      975000      975000
                      666000000      1000000     1000000     1000000
...

/* ddr uses dmc_ondemand frequency scaling strategy by default */
cat /sys/class/devfreq/dmc/governor
dmc_ondemand
```

D'autres commandes pour le réglage de la fréquence et de la tension sont les mêmes que GPU devfreq.

#### 3.3.4 VCC_DDR {#334-vcc_ddr}

VCC_DDR fournit de l'énergie principalement pour les composants DDR et DDR-IO de SoC. Les paramètres affectant la consommation d'énergie de VCC_DDR comprennent : fréquence DDR, charge DDR, configuration de faible consommation DDR, type de composant DDR, etc. Dans le même état, la consommation d'énergie des composants DDR de différents fournisseurs peut avoir une grande différence.

#### 3.3.5 VCC_IO {#335-vcc_io}

VCC_IO fournit de l'énergie principalement pour le bloc d'alimentation en IO de SoC et certains périphériques. La consommation d'énergie peut être analysée à partir des aspects suivants : Vérifiez l'état de fonctionnement du module périphérique, s'il y a fuite. Vérifiez si le bloc d'alimentation en IO de SoC correspond ou non au bloc d'alimentation en IO, par exemple, la sortie d'IO est élevée, mais la broche périphérique connectée est de faible niveau.

### 3.4 Analyse de scénarios communs {#34-common-scenario-analysis}

#### 3.4.1 Bureau statique {#341-static-desktop}

C'est principalement le module d'affichage qui fonctionne, CPU, GPU, DDR devrait être réduit à la plus basse fréquence, et entrer en mode de consommation d'énergie faible. Ajuster VDD_CPU, VDD_GPU, VDD_LOGIC à la tension la plus basse de la table opp, confirmer l'état de clk_summary et pm_genpd_summary, confirmer les modules périphériques (WIFI, BT, etc.) sont tous fermés. Le bureau statique est généralement utilisé comme consommation d'énergie de base d'autres scénarios, donc il faut d'abord optimiser sa consommation d'énergie au mieux.

#### 3.4.2 Lecture vidéo {#342-video-playback}

C'est principalement le décodeur vidéo (VPU/RKVDEC) qui fonctionne, GPU est généralement fermé. Surtout confirmer si la fréquence de fonctionnement du DDR et la tension de VDD_LOGIC sont normales ou non.

#### 3.4.3 Jeu {#343-game}

C'est principalement CPU et GPU qui fonctionnent. Analysez en particulier le chargement de CPU et GPU, changement de fréquence, les tensions de VDD_CPU et VDD_GPU sont normales ou non.

#### 3.4.4 Dormez profondément {#344-deepsleep}

Généralement VDD_CPU et VDD_GPU vont désactiver l'alimentation, VDD_LOG réserve seulement l'alimentation pour certains modules de reprise, donc doivent se concentrer sur l'analyse de la consommation d'énergie des composants IO, DDR et certains périphériques.

## 4. Stratégie d'optimisation de la consommation d'énergie {#4-power-consumption-optimization-strategy}

### 4.1 Optimisation du processeur {#41-cpu-optimization}

Régler le paramètre cpufreq.

```text
/* the default frequency scaling strategy used is interactive, relative
parameters are as follows: */
ls -l /sys/devices/system/cpu/cpu0/cpufreq/interactive
go_hispeed_load     /* when the loading is larger than go_hispeed_load and the
frequency is smaller than hispeed_freq, directly jump to hispeed_freq */
hispeed_freq        /* when jumping from low frequency to high frequency, need to
jump to hispedd_freq first */
above_hispeed_delay /* when the frequency is larger than hispeed_freq, the time
duration before each frequency increase */
min_sample_time     /* after each frequency increase, if it is to reduce the
frequency next time , the time duration before frequency reduce */
target_loads        /* the target loading of the frequency scaling */
timer_rate          /* the loading sampling time，unit:us */
timer_slack         /* the loading sampling time after cpu entering idle */
boost               /* when the frequency is smaller than hispeed_freq, keep
boost to hispeed_freq */
boostpulse          /* when the frequency is smaller than hispeed_freq, boost to
hispeed_freq, keep a while */
boostpulse_duration /* time duration of boostpulse, unit:us */
io_is_busy          /* whether to compute io wait to cpu loading */
```

Principaux paramètres de réglage: hispeed_freq, target_loads et timer_rate. Choisissez une fréquence de transition appropriée pour hispeed_freq pour maintenir la stabilité du processeur à une fréquence moyenne avec une consommation optimale; trop haute ou trop basse peut encourager les sauts à haute fréquence et augmenter la puissance. L'augmentation de target_loads ou timer_rate facilite le fonctionnement à basse fréquence, réduisant à la fois la consommation et les performances.

Fermez un peu de cpu, limitez la fréquence la plus élevée de cpu.

```text
/* close cpu2，cpu3 */
echo 0 > /sys/devices/system/cpu/cpu2/online
echo 0 > /sys/devices/system/cpu/cpu3/online

/* set the max frequency of cpu0 to 1200MHz */
echo 1200000 > /sys/devices/system/cpu/cpu0/cpufreq/scaling_max_freq
```

SoC avec architecture ARM Big-Little peut lier les tâches avec une charge élevée à de petits noyaux à travers CPUSET puisque l'efficacité énergétique du petit noyau est meilleure. /* Note : SoC avec architecture SMP peut aussi lier les tâches à certains cpu afin que d'autres cpus puissent entrer en mode basse consommation d'énergie, mais peut-être il rendra cpu facile à fonctionner avec haute fréquence, ce qui augmentera la consommation d'énergie. */

```text
/* create group of litte core*/
mkdir /dev/cpuset/little

/* set cpu used by group of little core */
echo 0-3 > /dev/cpuset/little/cpus

/* add pid=1111 task into the group of little core */
echo 1111 > /dev/cpuset/little/tasks

/* Android system creates several groups by default, the framework layer puts the
tasks into differenct groups, you can adjust cpus of each group, analyze the
power consumption */
ls /dev/cpuset
background
foreground
system-background
top-app
```

Explications supplémentaires de la source chinoise : `background` contient des tâches de fond; `foreground` contient des tâches de premier plan; `system-background` contient des tâches de fond de niveau système; `top-app` contient la tâche de premier plan avec focus. La source anglaise liste ces noms de groupe sans ces commentaires.

Limiter la bande passante cpu des tâches avec une charge élevée via CPUCTL (nécessité de permettre la macro CONFIG_CFS_BANDWIDTH).

```text
/* create the group of bandwidth limitation */
mkdir /dev/cpuctl/mygroup

/* set the cycle of bandwidth limitation as 10ms */
echo 10000 > /dev/cpuctl/mygroup/cpu.cfs_quota_us

/* within each cycle, total running time of the tasks in the group cannot exceed
5ms, this value can be larger than cfs_quota_us, because it is the total running
time of multiple cpus */
echo 5000 > /dev/cpuctl/mygroup/cpu.cfs_period_us

/* add relative tasks into the group */
echo 1111 > /dev/cpuctl/mygroup/tasks
echo 1112 > /dev/cpuctl/mygroup/tasks

/* cpu.shares means to limit the bandwidth of the task through weight, used for
performance optimization, without affecting the power consumption */
/dev/cpuctl/mygroup/cpu.shares
```

### 4.2 Optimisation du DDR {#42-ddr-optimization}

Échelle de fréquence avec scénario : configurer différentes fréquences DDR pour différents scénarios, tels que 4K vidéo, enregistrement vidéo, double affichage, etc.

```text
/* scenario definition */
include/dt-bindings/clock/rk_system_status.h
#define SYS_STATUS_NORMAL       (1<<0)
#define SYS_STATUS_SUSPEND      (1<<1)
#define SYS_STATUS_IDLE         (1<<2)
#define SYS_STATUS_REBOOT       (1<<3)
#define SYS_STATUS_VIDEO_4K     (1<<4)
#define SYS_STATUS_VIDEO_1080P  (1<<5)
...

/* configure the frequencies for different scenarios in dts */
arch/arm64/boot/dts/rockchip/px30.dtsi
dmc: dmc {
    compatible = "rockchip,px30-dmc";
    ...
    system-status-freq = <
        /*system status         freq(KHz)*/
        SYS_STATUS_NORMAL       528000
        SYS_STATUS_REBOOT       450000
        SYS_STATUS_SUSPEND      194000
        SYS_STATUS_VIDEO_1080P  450000
        SYS_STATUS_BOOST        528000
        SYS_STATUS_ISP          666000
        SYS_STATUS_PERFORMANCE  666000
    >;
    ...

/* acquire the current scenario */
cat /sys/class/devfreq/dmc/system_status
0x401
```

Échelle de fréquence avec chargement: surveiller le chargement, régler automatiquement la fréquence de DDR, échelle de fréquence avec chargement peut entraîner la réduction des performances, vous pouvez fixer la fréquence de DDR dans certains scénarios en considérant l'échelle de fréquence avec scénario.

```text
/* configure the parameter of frequency scaling with loading in dts, need to open
dfi node to monitor DDR utility ratio */
dmc: dmc {
    compatible = "rockchip,px30-dmc";
    ...

    /* use dfi to monitor the utility ratio of DDR */
    devfreq-events = <&dfi>;

        /*
     * the threshold of frequency scaling：
     * when the utility ratio is over 40%, adjust to the highest frequency.
     * when the loading is less than 40% and larger than 40%-20%, maintain
current frequency.
     * when the loading is less than 40%-20%, it will adjust the frequency to a
certain value to make the loading to be around 40%-2%/2.
     */
    upthreshold = <40>;
    downdifferential = <20>;

/* check the DDR loading of current system */
cat /sys/class/devfreq/dmc/load                                       <
33@528000000Hz
```

Pour une configuration et une optimisation plus détaillées du DDR DEVFREQ, veuillez vous référer au document --Rockchip-Developer-Guide-Linux4.4-Devfreq.

### 4.3 Optimisation du contrôle thermique {#43-thermal-control-optimization}

Lorsque la température augmente dans une certaine mesure, la consommation d'énergie augmentera considérablement, surtout dans le cas de haute tension. Améliorer la dissipation de chaleur du matériel. Optimiser la stratégie de contrôle thermique du logiciel pour éviter les grandes fluctuations de température. Éviter la haute tension qui se produit dans le cas de haute température par la limitation du logiciel.

```text
&cpu0_opp_table {
    /* when the temperature is over 85 degree, limit the max voltage of cpu to
1.1V */
    rockchip,high-temp = <85000>;
    rockchip,high-temp-max-volt = <1100000>;

    /* or directly limit the max frequency to avoid the high voltage */
    rockchip,high-temp-max-freq = <1008000>;
};
```

### 4.4 Optimisation de la puissance {#44-power-optimization}

Dans le circuit de conversion de tension, lorsque la réduction de tension et le courant sont relativement importants, il est recommandé d'utiliser DCDC pour améliorer l'efficacité et réduire la consommation d'énergie. Par exemple : Entrée 3.3V, sortie 1.0V-50mA

| Type de puissance | Entrées courantes | Consommation d'énergie |
| --- | --- | --- |
| LDO | 50mA | 165mW |
| DCDC (avec une efficacité de 80 %) | 18.9mA | 62.4mW |

{% endraw %}
