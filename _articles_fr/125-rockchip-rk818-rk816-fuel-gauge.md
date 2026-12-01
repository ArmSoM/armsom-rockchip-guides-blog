---
title: 'Guide complet de débit de carburant RK818/RK816 : charge, DTS, calibrage et dépannage'
description: 'Guide complet de débit de carburant de Rockchip RK818/RK816: charge, DTS, calibrage et dépannage — V2.2.0'
excerpt: 'Guide complet de débit de carburant de Rockchip RK818/RK816: charge, DTS, calibrage et dépannage — V2.2.0'
translation_key: 125-rockchip-rk818-rk816-fuel-gauge
slug: 125-rockchip-rk818-rk816-fuel-gauge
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

# Guide complet de débit de carburant RK818/RK816 : charge, DTS, calibrage et dépannage

Source chinoise V2.2.0; portée du noyau 3.10 / 4.4 / 4.19. La portée de la préface technique comprend les concepts de module, les fonctions, la configuration et le dépannage. Aucun PDF anglais n'existe dans cette entrée : les quatre langues sont entièrement dérivées de la source chinoise et utilisent ses chiffres techniques originaux là où ils sont présents. Référence de la plate-forme ArmSoM uniquement : vérifier les spécifications réelles du tableau PMIC, SoC, SDK/BSP, noyau, arbre de puissance et batterie. Pas de tests matériels ou de réclamations de soutien de cartes.

> Code, paramètres et journaux sont des exemples de fabricant, pas des mesures ArmSoM. Les changements de puissance, de courant de charge, de tension ou de température peuvent entraîner des pertes de puissance, des dommages ou des risques de batterie; n'appliquez pas d'exemples aveuglément et ne désactivez jamais la protection thermique en utilisation normale. Les écarts de source sont conservés sans deviner les constantes ; voir cet article dans les notes rédactionnelles. L'original contient des valeurs OCV jointes 38163836/39714002, des point-virgules manquants/citations bouclées compatibles et 21IRQ_TYPE_LEVEL_LOW. Autres écarts : bat_res indique ohms mais exemple 120, NTC count/range, design_qmax 4100 versus ×1.1, et temperature_chrg_table paramètre3. Conservé comme source, pas une configuration compilable ou sûre.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel)

## 1. Aperçu RK818/RK816 jauge de carburant {#1-overview-rk818rk816-fuel-gauge}

RK818/RK816 est un PCM haute performance intégrant plusieurs DCDC et LDO à haut courant, un commutateur linéaire, un USB 5V et une sortie boost, la charge de commutation, la gestion intelligente du chemin de puissance, un compteur de coulomb, le RTC et le séquençage réglable de l'alimentation. Ce document couvre la charge de commutation, la gestion intelligente du trajet de l'alimentation et le jaugeur de carburant (compteur de coulomb).

1. La gestion de la charge comprend la limitation du courant d'entrée, la charge de pliage, la charge constante de courant/tension constante, la terminaison de charge et la protection de sécurité de temps de charge.

2. La gestion intelligente de la voie d'alimentation ajuste la tension de sortie pour alimenter le système en chargeant la batterie. Lorsque le courant d'entrée est limité, l'alimentation d'entrée sert le système en premier et seulement le reste charge la batterie. Si la demande du système dépasse la puissance d'entrée limitée ou si l'entrée est déconnectée, elle ferme automatiquement le commutateur de batterie à système afin que la batterie puisse fournir de l'énergie supplémentaire.

3. Le jaugeur de carburant (compteur de coulomb) utilise l'algorithme breveté du fabricant et des courbes de charge/décharge spécifiques à la batterie pour mesurer la charge et la rapporter à la puce du système sur I2C. Les fonctions comprennent également la charge à faible courant des batteries surchargées, la détection de la température de la batterie, une minuterie de sécurité de charge et une protection thermique de la puce.

## 2. Principes relatifs à la jauge des carburants {#2-fuel-gauge-principles}

1. Trois principes fondamentaux:

(1) La courbe de tension en circuit ouvert/état de charge (OCV-SOC) dépend principalement des matériaux de batterie et de la fabrication. La source indique que la température et le vieillissement ont peu d'influence, de sorte que la courbe SOC-OCV est essentiellement fixe après fabrication.

(2) La polarisation pendant le fonctionnement rend l'OCV difficile à déduire de la tension terminale. L'OCV utilisable n'est obtenu que lorsque la batterie n'est pas polarisée, par exemple après un arrêt prolongé ou un fonctionnement à faible courant prolongé; SOC peut alors être déduit d'OCV.

(3) Charge de sortie et d'entrée d'un compteur de coulomb. Connaître la capacité totale de la batterie rend le calcul de la COS facile, mais l'erreur accumulée est importante et la capacité varie avec la température et le vieillissement. Le comptage de la coulombine donne donc une bonne précision à court terme seulement, et la capacité totale doit être mise à jour périodiquement.

De bons jauges de carburant combinent l'estimation d'OCV et le comptage de coulomb pour obtenir la capacité restante en temps réel.

2. Compte de la coulombine

Une résistance de courant est connectée en série aux bornes de la batterie. Current produit V_delta à travers elle, à partir de laquelle le courant de batterie est calculé. La source prétend que le suivi exact des frais change avec une précision pouvant atteindre 1 %. La combinaison de la tension et de la température de la batterie réduit grandement l'influence du vieillissement et d'autres facteurs.

3. Conditionnement du signal actuel

Un courant d'échantillon avec une résistance de 20 ou 10 milliohm. Un décalage de source constante déplace les signaux de courant négatifs positifs; un ampli op les amplifie dans la plage Vref, et un ADC les convertit en valeurs numériques.

4. Acquisition de tension

Un diviseur avec le rapport 0.5 apporte la tension de la batterie dans la gamme Vref, puis l'ADC produit une sortie numérique.

5. Acquisition en cours moyenne

La section numérique ajoute le courant corrigé à un accumulateur multibits 256 fois par seconde. À la fin de chaque seconde, diviser l'accumulateur par 256 donne un courant moyen.

6. Mise à jour de la liste des numéros de série

Le compteur s'accumule automatiquement une fois que le courant moyen est mis à jour.

## 3. Concepts importants {#3-important-concepts}

** Tension OCV :** tension en circuit ouvert. Le PMIC s'échantillonne pendant le séquençage de la puissance, lorsque la charge est extrêmement petite et qu'elle est approximative d'un circuit ouvert, de sorte que la source traite cette tension comme précise. Après au moins 30 minutes de repos, la polarisation est considérée comme largement éliminée; l'OCV est traité comme valide et utilisé pour rechercher ocv_table, mettre à jour la charge et corriger le compteur de coulomb.

**ocv_table:** chaque batterie a sa propre courbe caractéristique. Divisez 0% à 100% la charge en 21 points à 5% d'échelons, en appariant chacun avec un VOC. Cette table tension-charge corrige le compteur sur le premier démarrage après la connexion de la batterie, après un arrêt prolongé et après un long sommeil. Exemple :

```text
ocv_table = <3400 3599 3671 3701 3728 3746 3762  ......  4088 4132 4183>;
```

Cartographie: 3400mv → 0%, 3599mv → 5%, 3671mv → 10%, ..., 4183mv → 100%.

**Courant d'entrée et de charge maximal :** le logiciel de courant maximal permet à partir de l'adaptateur d'entrer -courant maximal ; un adaptateur 5V/2A est généralement configuré pour 2A, ou par exemple 1.8A. La gestion intelligente du circuit électrique RK818/816 fournit le système en premier et charge le reste. Le courant restant maximum autorisé dans la batterie est -courant de charge maximum -.

** Limite du courant d'entrée :** La demande du système et de la batterie dépasse le courant d'entrée maximal, donc il n'y a pas suffisamment d'entrée. La batterie ne peut pas être chargée au courant de charge maximal dans les conditions requises. Il s'agit de l'un des trois contrôles de terminaison de charge, ainsi que de la tension de terminaison et du courant.

** Mode Relax :** sous très faible charge (actuellement seulement en attente de deuxième niveau), si le courant de charge reste en dessous d'un seuil pour une période configurable, le jaugeur de carburant entre en mode relax, approximant le circuit ouvert.

** Tension de récupération :** en mode relax, un jeu de tension est échantillonné toutes les 8 minutes. Parce que la charge de secours de deuxième niveau est petite, elle est approximative d'OCV. Lorsque le réveil et le respect de certaines conditions, le pilote utilise cette tension avec ocv_table pour corriger le compteur de coulomb.

**finish:** quand la charge se termine, un signal d'état de registre nommé fin est généré. Seulement après avoir reçu le logiciel considère la terminaison de charge matérielle authentique et exécute l'algorithme de réglage de charge affiché correspondant.

**Protection thermique du chip:**

Il s'agit d'un mécanisme de rétroaction auto-protection du PMIC. Au-dessus du seuil de température configuré, le matériel réduit progressivement le courant d'entrée pour réduire la charge et la chaleur. Le logiciel ne participe pas, et il n'y a pas de rapport température/courant fixe; les conditions extrêmes peuvent arrêter la charge.

**Conditions de terminaison de charge :** Le courant de charge atteint le courant de terminaison, la tension atteint la tension de terminaison et aucune limite d'entrée n'est observée. Un signal de terminaison est généré et la charge s'arrête; la batterie est considérée comme pleine. La limitation des entrées de contrôle distingue le courant de charge réellement en baisse du courant faible causé par une lourde charge du système.

## 4. Pilotes et menuconfig {#4-drivers-and-menuconfig}

### 4.1 Fonctions du pilote de jauge de carburant {#41-fuel-gauge-driver-functions}

1. Comptabiliser et afficher la charge de batterie.

2. Configurer le courant de charge/tension selon le type de batterie et de chargeur; prendre en charge les ports de charge simples/dual.

3. Fourniture de 5V aux appareils OTG.

4. Détecter la température de la batterie.

### 4.2 noyau 3.10 {#42-kernel-310}

Symboles de pilote et de configuration RK818:

```text
CONFIG_BATTERY_RK818
drivers/power/rk818_battery.c           // 负责处理电量显⽰ + 充电器检测、充电电压、电流设置
```

Symboles de pilote et de configuration RK816:

```text
CONFIG_BATTERY_RK816
drivers/power/rk816_battery.c           // 负责处理电量显⽰ + 充电器检测、充电电压、电流设置
```

### 4.3 noyau 4.4 {#43-kernel-44}

Pilotes RK818 et symboles de configuration (transférés en deux pilotes en raison de la grande fonctionnalité):

```text
CONFIG_BATTERY_RK818
CONFIG_CHARGER_RK818
drivers/power/rk818_battery.c           // 负责处理电量显⽰
drivers/power/rk818_charger.c           // 负责处理充电器检测、充电电压、电流设置
```

Symboles de pilote et de configuration RK816:

```text
CONFIG_BATTERY_RK816
drivers/power/rk816_battery.c           // 负责处理电量显⽰ + 充电器检测、充电电压、电流设置
```

### 4.4 Amandes 4.19 {#44-kernel-419}

Symboles de pilote et de configuration RK818:

```text
CONFIG_BATTERY_RK818
CONFIG_CHARGER_RK818
drivers/power/supply/rk818_battery.c    // 负责处理电量显⽰
drivers/power/supply/rk818_charger.c    // 负责处理充电器检测、充电电压、电流设置
```

Symboles de pilote et de configuration RK816:

```text
CONFIG_BATTERY_RK816
drivers/power/supply/rk816_battery.c    // 负责处理电量显⽰ + 充电器检测、充电电压、电流设置
```

## 5. Configuration DTS {#5-dts-configuration}

### 5.1 Amandes 3.10 {#51-kernel-310}

Les nœuds RK816 et RK818 sont en grande partie identiques, avec seulement quelques différences de propriété. L'exemple suivant de RK818 est un nœud complet de batterie placé à l'intérieur du noeud RK818. ntc_table, ntc_degree_from, dc_det_gpio et dc_det_adc sont facultatifs; les autres sont obligatoires.

```text
battery {
    compatible = "rk818-battery"  // 如果是rk816，则改成"rk816-battery"
    ocv_table = <3400 3599 3671 3701 3728 3746 3762
                 3772 3781 3792 38163836 3866 3910
                 3942 39714002 4050 4088 4132 4183>;
    ntc_table = <43662 41676 39793 38005 36308 34696 33164
                 31709 30326 29011 27760 26570 25438 24361
                 23335 22358 21427 20540 19695 18890 18121
                 17389 16690 16022  14778 14197 13642 13113
                 12606 12122 11659 11216 10793 10388 10000
                 9629 9273 8933 8607 8295>;
    ntc_degree_from = <1 10>;
    design_capacity = <4000>;
    design_qmax = <4100>;
    bat_res = <120>;
    max_input_current = <2000>;
    max_chrg_current = <1800>;
    max_chrg_voltage = <4200>;
    sleep_enter_current = <300>;
    sleep_exit_current = <300>;
    sleep_filter_current = <100>;   // rk818不需要这个属性
    power_off_thresd = <3400>;
    zero_algorithm_vol = <3850>;
    energy_mode = <0>;
    fb_temperature = <105>;
    max_soc_offset = <60>;
    monitor_sec = <5>;
    virtual_power = <0>;
    power_dc2otg = <1>;
    dc_det_gpio = <&gpio0 GPIO_C1 GPIO_ACTIVE_LOW>;
    dc_det_adc = <1>;   // rk818不需要这个属性，rk816才可能需要
};
```

### 5.2 noyau 4.4 {#52-kernel-44}

Configuration des DTS RK818

1. batterie: obligatoire. Placez le nœud complet suivant à l'intérieur de RK818. Les pilotes d'enfants batterie et chargeur utilisent ses informations. ntc_table, ntc_degree_from, temperature_chrg_table et dc_det_gpio sont facultatifs; les autres sont obligatoires.

```text
battery {
    compatible = “rk818-battery”
    ocv_table = <3400 3599 3671 3701 3728 3746 3762
                3772 3781 3792 38163836 3866 3910
                3942 39714002 4050 4088 4132 4183>;
    ntc_table = <43662 41676 39793 38005 36308 34696 33164
                 31709 30326 29011 27760 26570 25438 24361
                 23335 22358 21427 20540 19695 18890 18121
                 17389 16690 16022  14778 14197 13642 13113
                 12606 12122 11659 11216 10793 10388 10000
                 9629 9273 8933 8607 8295>;
    ntc_degree_from = <1 10>;
    temperature_chrg_table = <0 10 1000 1>, <0 20 1200 2>, <1 30 1400 5>, <0 40
700 3>;
    design_capacity = <4000>;
    design_qmax = <4100>;
    bat_res = <120>;
    max_input_current = <2000>;
    max_chrg_current = <1800>;
    max_chrg_voltage = <4200>;
    sleep_enter_current = <300>;
    sleep_exit_current = <300>;
    power_off_thresd = <3400>;
    zero_algorithm_vol = <3850>;
    energy_mode = <0>;
    fb_temperature = <105>;
    sample_res = <10>;
    max_soc_offset = <60>;
    monitor_sec = <5>;
    virtual_power = <0>;
    power_dc2otg = <1>;
    dc_det_gpio = <&gpio0 GPIO_C1 GPIO_ACTIVE_LOW>;
};
```

2. Sans recharge du type C, omettez cette configuration. Pour recharger le type C, ajoutez la référence `extcon = <&fusbn>` sous le nœud racine RK818, où n=0,1... suit le matériel réel. rk818_charger.c l'utilise pour enregistrer la chaîne de notification du type C et obtenir des informations de détection du type chargeur. Exemple:

```text
rk818: pmic@1c {
    compatible= "rockchip,rk818";
    status= "okay";
    reg= <0x1c>;
    clock-output-names= "xin32k", "wifibt_32kin";
    interrupt-parent= <&gpio1>;
    interrupts = <21IRQ_TYPE_LEVEL_LOW>;
    pinctrl-names= "default";
    pinctrl-0= <&pmic_int_l>;
    rockchip,system-power-controller;
    rk818,support_dc_chg= <1>;/*1: dc chg; 0:usb chg*/
    wakeup-source;
    extcon = <&fusb0>;      // 重要！！！
    #clock-cells= <1>;

    battery {
            ...........
            ...........
    };
};
```

RK816 DTS: se référer à RK818 ci-dessus. Différence: RK816 n'a besoin que du nœud de batterie, et non de la configuration du chargeur.

### 5.3 Amandes 4.19 {#53-kernel-419}

Se référer à la configuration du noyau 4.4.

### 5.4 Descriptions des paramètres DTS {#54-dts-parameter-descriptions}

Les descriptions suivantes s'appliquent à toutes les versions du noyau, mais consultez les exemples de DTS spécifiques à la version pour les propriétés supportées.

**ocv_table:** table de tension à recharge ouverte avec 21 tensions pour 0%–100%, en paliers de charge de 5%. Le fabricant de batterie peut le fournir, ou Rockchip Shenzhen peut le mesurer; consulter les ingénieurs concernés.

**ntc_table:**

Table de résistance NTC de batterie, en ohms. Populez-la lors de la mesure de la température de la batterie. Une valeur représente une température; les valeurs adjacentes avancent de gauche à droite par 1°C. Supprimez la propriété si la détection de température n'est pas nécessaire. L'exemple couvre -10°C à 30°C.

**ntc_degree_from / ntc_degree_from_v2:** Température de départ de ntc_table[0], en °C; configurer avec ntc_table.

- Les noyaux 3.10/4.4 utilisent ntc_degree_from : deux champs, signe (1 négatif, 0 positif) puis magnitude. Exemples de sources `ntc_degree_from = <1, 10>` moyenne -10°C et `<0, 10>` moyenne 10°C.
- Le noyau 4.19 utilise un champ ntc_degree_from_v2: `ntc_degree_from_v2 = <(-10)>` signifie -10°C et `<10>` signifie 10°C.

**temperature_chrg_table / temperature_chrg_table_v2:** une ou plusieurs gammes de température/courant de charge. En dehors des gammes, utilisez max_input_current et max_chrg_current. Supprimer si inutilisé. Cette fonctionnalité a été ajoutée plus tard : vérifier que le pilote réel analyse la propriété.

Le noyau 4.4 utilise temperature_chrg_table, RK818 seulement. Format: `temperature_chrg_table = <parameter1 parameter2 parameter3 parameter4>, ...`. Parameter1: signe (1 négatif, 0 positif); paramètre2: magnitude de la température; paramètre3: courant de charge; paramètre4: décalage de la température. La source indique qu'un paramètre positif3 se décomprime vers le haut et un paramètre négatif3 vers le bas (voir note de divergence de source). Exemple `temperature_chrg_table = <0 10 1000 2>, <1 30 1400 5>;` : `<0 10 1000 2>` donne [10, 12] à 1000mA; `<1 30 1400 5>` donne [-35, -30] à 1400mA.

Le noyau 4.19 utilise temperature_chrg_table_v2 pour RK818/RK816. Format: `<parameter1 parameter2 parameter3>`, avec température inférieure, température supérieure et courant de charge. Exemple `temperature_chrg_table_v2 = <(-40) 10 850>, <22 33 1000>, <40 55 1400>;`: [-40, 10] → 850mA; [22, 33] → 1000mA; [40, 55] → 1400mA.

**design_capacity:** capacité de batterie utile mesurée. Pour une batterie nominale de 4000mah ne mesurant que 3850mah, entrez 3850.

**design_qmax:** capacité maximale, utilisée comme condition de correction d'erreur logicielle. Réglé à la capacité nominale ×1.1.

**bat_res:** résistance interne de la batterie, indiquée par la source en ohms. Important dans l'algorithme de décharge; mesurez-le avec ocv_table et ne l'oubliez pas.

**max_input_current:** courant d'entrée maximal, avec ces étapes (mA):

```text
RK818: <450, 80, 850, 1000, 1250, 1500, 1750, 2000, 2250, 2500, 2750, 3000>
RK816: <450, 80, 850, 1000, 1250, 1500, 1750, 2000>
```

La deuxième étape est 80, pas 800 ! L'étape 80mA n'est généralement pas sélectionnée en utilisation ordinaire.

**max_chrg_current:** courant de charge maximal, étapes (mA):

```text
RK818: <1000, 1200, 1400, 1600, 1800, 2000, 2250, 2400, 2600, 2800, 3000>
RK816: <1000, 1200, 1400, 1600, 1800, 2000, 2250, 2400>
```

**max_chrg_voltage:** tension de charge maximale, tension de terminaison de charge complète. Étapes (mV):

```text
RK818: <4050, 4100, 4150, 4200, 4250, 4300, 4350>
RK816: <4050, 4100, 4150, 4200, 4250, 4300, 4350>
```

**sleep_enter_current:** une condition d'entrée en mode relax; actuellement 300, ne changent pas.

**sleep_exit_current:** une condition de sortie; actuellement 300, ne changent pas.

**sleep_filter_current:** filtre le courant de relaxation invalide; actuellement 100, ne changez pas.

**power_off_thresd — lire attentivement:** tension d'arrêt souhaitée en mV. C'est une tension VSYS instantanée, pas la tension vbat, bien que la jauge échantillonne vbat! Vbat passe par un transistor MOS d'environ 50 milliohm plus résistance à la trace PCB avant de devenir VSYS pour le système, donc VSYS est la référence d'arrêt. Dans le même vbat, un courant de charge plus élevé signifie VSYS inférieur; dans le même VSYS, un courant de charge plus grand nécessite une tension vbat plus élevée. Rockchip ne recommande pas VSYS inférieure à 3,4v parce que VCC_IO en aval peut devenir instable (normalement 3,3v). Si le matériel est le rail le plus élevé en aval de VSYS-derived est 3.0v, l'arrêt peut être inférieur à 3,4v.

**zero_algorithm_vol:** seuil en mV pour le mode de décharge combiné tension-plus-coulomb-compteur; en dessous, le logiciel utilise les deux. Recommandation dans la source: 3850mv pour les batteries 4.2v, 3950mv pour les batteries 4.3v et plus.

**energy_mode:**

Certains utilisateurs priorisent une courbe lisse, d'autres décharges complètes; l'équilibre est difficile. Définissez 1 pour favoriser l'utilisation de toute charge, 0 pour favoriser la douceur de la courbe (par exemple, un arrêt de 3.4v configuré peut parfois se produire à 3.5v). Le pilote équilibre déjà la lissage et la tension d'arrêt, donc 0 est recommandé. Si les tests montrent un seuil d'arrêt inacceptable, essayez 1 ou contactez le responsable du pilote pour l'optimisation.

**fb_temperature:** seuil de protection thermique des puces, quatre étapes (°C):

```text
< 85, 95, 105, 115>
```

La source sélectionne 115 pour VR et 105 ailleurs. Le réglage 0 désactive la rétroaction thermique et est mentionné uniquement pour l'isolement des défauts (référence croisée de source -1,5 Analyse de problèmes commune -). Les retours thermiques ne doivent jamais être désactivés en utilisation normale.

**sample_res — lire attentivement:** résistance au sens côté batterie, en milliohms. Le compteur de coulombs dérive du courant de cette résistance; saisissez la valeur réelle ajustée. Seulement 20mR (par défaut) et 10mR (assistance du pilote nécessaire) sont pris en charge. Amandes 4.4/4.19 Les pilotes RK818/RK816 supportent les deux. Le noyau 3.10 exige que ces commits:

```text
fdc31b1 power: rk818-battery: support different ohm sample resistor
0f23c4b power: rk816-battery: support different ohm sample resistor
```

La valeur par défaut est habituellement de 20mR. Utilisation de 10mR double la plage prise en charge par max_chrg_current:

```text
// rk816
10mR: [2000, 2400, 2800, 3200, 3600, 4000, 4500, 4800]
20mR: [1000, 1200, 1400, 1600, 1800, 2000, 2250, 2400]
// rk818
10mR: [2000, 2400, 2800, 3200, 3600, 4000, 4500, 4800, 5200, 5600, 6000]
20mR: [1000, 1200, 1400, 1600, 1800, 2000, 2250, 2400, 2600, 2800, 3000]
```

Même lorsque la plage double, configurer max_chrg_current pour la condition réelle : pour 4000mA saisissez 4000. Une résistance 10mR double la plage de courant de charge mais double également l'erreur de mesure courant/charge (mAh). Les courants doubles sont théoriques; certains sont inaccessibles en raison de la conversion de puissance. Pour un chargeur 5V/2A:

```text
5V * 2A = U_bat * I_bat
```

Au minimum U_bat=3.4v, le maximum I_bat est de 2.94A, réalisable uniquement sans perte et avec tout le courant alloué à la batterie. En réalité, l'adaptateur fournit le système en premier et seulement les charges restantes; la saturation de la batterie doit également être envisagée.

**max_soc_offset:**

Écart maximal autorisé de charge à la correction du démarrage. Après au moins 30 minutes de repos, démarrez les requêtes OCV et compare la charge avec la valeur d'arrêt précédente. Si la différence dépasse max_soc_offset, forcez la charge affichée à la valeur dérivée d'OCV. Par exemple, l'affichage de 20% devient 80% si le VOC implique 80%. De grandes divergences suivent souvent des accidents. Choisissez en fonction d'un comportement acceptable; les valeurs inférieures à 60 ne sont pas recommandées.

**monitor_sec:** intervalle de scrutin en secondes. La jauge nécessite un sondage continu et de nombreux accès I2C; parce que la robustesse I2C diffère selon les plateformes, cela est configurable. Recommandé 5-10s, de préférence 5s.

**virtual_power:** mode de test de faux-batterie. Un produit sans batterie peut utiliser un adaptateur 5V/2A, mais la jauge intègre le courant au fil du temps, pas seulement la tension. Même avec l'entrée constante 5V la charge affichée peut diminuer à 0%. Lors des tests de contrainte on peut vouloir éviter les problèmes d'arrêt ou de fourniture de la charge/du courant limites. Régler 1 pour libérer les restrictions de charge-courant et garder l'entrée du système à max_input_current; Android est toujours dit qu'il charge à 66%.

**power_dc2otg:** permettent OTG 5v directement depuis DC. Sur le matériel biportable supportant ce chemin, DC fournit OTG au lieu de RK818=2 sortie supplémentaire 5v. Définissez 1 si supporté, sinon 0, y compris sans port DC.

**dc_det_gpio:** GPIO pour la broche de détection de courant continu; retirer si elle n'est pas utilisée.

**dc_det_adc:** Détection DC basée sur SARADC, 1 activée, 0 désactivée. Normalement, choisissez ceci ou dc_det_gpio, pas les deux; seul RK816 l'utilise.

### 5.5 Mises en garde importantes {#55-important-cautions}

**Le chargement de batteries ne peut pas être complètement désactivé.** RK818/RK816 CHRG_CTRL_REG1[7]:CHRG_EN La charge active/infirme nominalement, mais cette fonction matérielle a un problème et ne peut pas être utilisée normalement. Les développeurs ne doivent jamais configurer 0, ou une offre inadéquate peut causer l'instabilité. Revoir les sources : RK818 — définir l'entrée à jour 80mA réduire au minimum la charge, sans éliminer la question; RK816 — ensemble 80mA , ou configurer BAT_CTRL_REG[6]:USB_SYS_EN =0 pour désactiver complètement l'entrée de l'adaptateur.

Différents noyaux utilisent différentes propriétés DTS : ntc_degree_from, ntc_degree_from_v2, temperature_chrg_table, temperature_chrg_table_v2.

Politique température/courant (uniquement lorsque temperature_chrg_table_v2 est supporté):

1. Avec ntc_table configuré, une température de la batterie supérieure/inférieure à ses limites bloque le courant d'entrée à 80mA. CHRG_EN ne peut pas désactiver la charge, donc cela ne fait que le minimiser.

2. Avec temperature_chrg_table ou temperature_chrg_table_v2, configurer le courant de charge par gamme. Si vous êtes en dessous de l'étape de la CMI la plus basse prise en charge, limitez le courant d'entrée maximal. Plages extérieures de température limitée, configurées selon max_input_current, max_chrg_current et type d'adaptateur.

3. Les exigences en matière de température varient; les utilisateurs peuvent modifier le pilote pour ce qui est de leurs exigences.

## 6. Développement des puits de carburant {#6-fuel-gauge-development}

### 6.1 Préparation {#61-preparation}

1. Mesurer la courbe OCV de la batterie et la résistance interne. Chaque batterie a sa propre courbe tension/charge (ocv_table) et la résistance; la source dit Rockchip Shenzhen peut mesurer ces derniers.

2. Populer les paramètres DTS en utilisant les sections précédentes.

3. Étalonner la batterie comme décrit dans les sections pertinentes.

4. Commencez l'utilisation normale.

### 6.2 Traitement des problèmes {#62-problem-handling}

1. Sur une anomalie, activez immédiatement le débogage et capturez le journal des incidents, puis analysez-le.

2. Pour les problèmes de charge/décharge de courbes comme les sauts ou les changements excessifs/légaux, saisir un journal complet de charge/décharge (0%–100% ou 100%–0%; couvrir une plage aussi grande que possible).

3. Si vous ne pouvez pas identifier la cause, capturez le journal de l'incident ou de la reproduction et déposez-le dans Redmine.

Activer la sortie de débogage de jauge avant de capturer les journaux! Pour les problèmes courants, voir -Analyse de problèmes commune.

## 7. Étalonnage des batteries {#7-battery-calibration}

### 7.1 Principes d ' étalonnage des batteries {#71-battery-calibration-principles}

1. L'arrêt désactive les rails DCDC/LDO de la PMIC, mais ne supprime pas toute la puissance de la PMIC; il reste actif à très faible charge. Les registres de données de rechange stockent la dernière charge de fermeture, la capacité de compteur de coulomb et la capacité de charge complète (design_capacity). Au démarrage, l'initialisation de jauge lit et réutilise ces valeurs conservées plutôt que de les remplacer par DTS.

2. Pour corriger ces trois valeurs, il faut supprimer complètement les données du CMI. Lors de la prochaine mise en puissance GGSTS_REG[4] (="premier puissance sur ) est réglée. La déconnexion de la batterie permet d'y parvenir.

3. La reconnexion de la batterie permet au pilote de détecter la première alimentation, de recharger les données DTS et de recalculer la capacité/charge, ce qui donne l'état initial étalonné.

4. Avant de se reconnecter, assurez-vous que la polarisation s'est largement dissipée; laissez reposer la batterie déconnectée si nécessaire. L'enlever sous décharge lourde laisse la polarisation, et la tension se rétablit lentement. Des échantillons de reconnection immédiate sont inexacts. L'étalonnage nécessite une batterie largement dépolarisée, de sorte que le premier démarrage OCV et la charge sont précis.

### 7.2 Méthodes d ' étalonnage des batteries {#72-battery-calibration-methods}

Choisissez l'une des deux méthodes d'étalonnage. Matériel : retirez la batterie pour environ 10s, puis reconnectez. Logiciel : effectuez ce qui suit à travers la console série.

1. Localiser le nœud de la chauve-souris : `busybox find /sys/ -name bat`, p.ex. `/sys/rk818/bat`. Pour RK816 utiliser `/sys/rk816/bat` tout au long.

2. Exécuter: `echo m > /sys/rk818/bat`.

3. Relire : `echo r > /sys/rk818/bat`; le BIT(4) retourné doit être 1 (RK816 : le BIT(1) doit être 1).

4. Arrêtez normalement et attendez au moins 30 minutes avant de démarrer pour un OCV précis. Pour effacer l'étape 2, exécutez `echo c > /sys/rk818/bat`.

### 7.3 Lorsque l ' étalonnage est nécessaire {#73-when-calibration-is-needed}

1. Lorsque la capacité de la batterie configurée dans DTS change.

2. Lorsque la charge est clairement inexacte, par exemple après un accident ou des essais de contrainte spéciaux sans rapport avec le gabarit.

3. Une fois avant la campagne complète d'essai de résistance au gaz carburant, les essais commencent à partir d'un état précis. Étalonner au début de tous les essais, pas avant chaque cas.

## 8. Analyse des problèmes courants {#8-common-problem-analysis}

1. Comment activer les journaux de débogage et de capture ? Avant la compilation, changez le pilote de première ligne `static int dbg_enable = 0` en 1. Alternativement basculer au moment d'exécution sur série : activez `echo 1 > /sys/module/rk818_battery/parameters/dbg_level` ; désactivez `echo 0 > /sys/module/rk818_battery/parameters/dbg_level`. Pour RK816 utilisez `/sys/module/rk816_battery/parameters/dbg_level`.

2. Pourquoi le système redémarre-t-il immédiatement après l'arrêt avec adaptateur/USB connecté ? Le PICM est conçu pour ne pas rester arrêté pendant qu'un chargeur est connecté.

3. Pourquoi GGSTS[4] présente un état de batterie en désaccord après avoir branché une batterie à chaud pendant son fonctionnement? Le PICM ne supporte pas la détection de la batterie à chaud; il ne vérifie qu'une seule fois lors de l'alimentation.

4. Pourquoi arrêter à une tension supérieure au réglage DTS ? Utilisez la tension de log finale, en référence à VSYS. L'objectif est de maintenir la tension instantanée au-dessus du seuil configuré. Après arrêt supprime la charge, la polarisation lithium-batterie s'estompe et la tension se rétablit ; c'est une caractéristique de la batterie.

5. Pourquoi la charge change-t-elle à peine pendant que la tension tombe dans le cycle de puissance, le redémarrage ou les essais de résistance au second niveau? Le pilote ne peut pas effectuer de sondage normalement dans ces conditions, de sorte que ces tests ne sont pas pris en charge pour l'évaluation des jauges. La source indique que les tests qualité/client de jauge de carburant ne doivent pas inclure ces trois cas.

6. Pourquoi le courant de charge est-il toujours faible avec la batterie et le chargeur connectés? a) Vérifier si un câble à haute résistance laisse VBUS bien en dessous de 5v. La source propose une alimentation externe régulée et une augmentation prudente de tension pour observer le courant. b) Étendre l'écran (en veille de premier niveau) et vérifier si le courant augmente, indiquant la consommation d'énergie d'exécution. c) Une batterie presque complète prend naturellement un faible courant; vérifier la tension. d) Une charge élevée/haute température peut entraîner une limitation de l'entrée du PMIC. La source suggère de relever fb_temperature pour le diagnostic, puis de régler temporairement fb_temperature=0 si nécessaire.

7. Pourquoi la charge change-t-elle après avoir retiré la batterie et redémarré ? Peut-on supprimer l'écran sans modifier ? (a) La perte de puissance complète du PCIC laisse la recherche d'OCV comme seule façon d'inférer la charge ; ce comportement normal réétalise la batterie. (b) Éviter un saut est presque impossible sans un logiciel de contournement : enregistrer la charge pré-déchiffrement dans un fichier et le recharger à la puissance.

8. Comment lire la température interne du PICM pendant que la rétroaction thermique règle le courant ? Il ne peut pas être lu ; la conception n'expose pas cette fonction.

9. Pourquoi le signe ou la magnitude du courant est-il impossible? Vérifier une résistance de détection 20/10-milliohm et nettoyer les joints de soudure. La résistance appartient entre la BAT- et la GND.

10. Pourquoi terminer avant la charge complète, par exemple à 3.9v? Habituellement, la mauvaise qualité de la batterie avec un courant de charge configuré excessif déclenche la protection de la batterie-plan, ce qui rend la finition du rapport PMIC faussement.

11. Pourquoi un petit courant alternatif positif/négatif dans l'état de finition ? C'est une erreur de point zéro après pleine charge ; la source le considère inoffensif.

12. Pourquoi la finition est-elle arrivée alors que la charge affichée est seulement supérieure à 90 %, pas à 100 %? Le comptage de Coulomb accumule les erreurs, tandis que le matériel met fin à la charge indépendamment; un accord exact n'est pas possible. C'est normal. Le logiciel déplace progressivement l'affichage vers 100%, imperceptiblement à l'utilisateur final, sans affecter l'utilisation.

13. Pourquoi la charge d'exécution est-elle très en désaccord avec ocv_table ?

Cela confond les concepts : ocv_table map la tension/charge sur circuit ouvert sans charge et n'est utilisé qu'à la correction de démarrage et de sommeil. La comparaison directe avec l'opération chargée est en principe sans signification.

14. Une batterie de spécifications différentes peut-elle être remplacée? Pas sans remesurer et configurer la courbe OCV, la résistance, la capacité et d'autres paramètres pour la nouvelle batterie.

15. Qu'est-ce qui rend le PMIC décider que la charge est complète? Les trois: tension de terminaison atteinte, courant de finition atteint, et aucune limite de courant d'entrée.

16. Pourquoi toujours afficher 50% de charge? Désactiver le pilote test_power.

17. Pourquoi toujours afficher 66% de charge? Aucune batterie n'est connectée, ou DTS virtual_power est 1; configure 0.

18. Pourquoi les événements de connexion/enlèvement du chargeur ne sont-ils pas reconnus? (a) Kernel 4.4: rk818_charger.c détecte les chargeurs; les événements de chargeur/OTG USB dépendent de la chaîne de notification USB. Recherchez des journaux série tels que "rk818-charger: recieve xxx annonceur événement: xxx". Si l'enregistrement peut avoir échoué (invraisemblablement), ou le pilote USB a un problème. (b) Kernel 3.10: rk818_battery.c gère à la fois la détection du chargeur et la charge.

{% endraw %}
