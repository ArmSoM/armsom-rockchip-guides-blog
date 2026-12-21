---
title: 'Rockchip I2C : débit du contrôleur, synchronisation, débogage DTS et NACK/Timeout'
description: Configuration complète i2c-rk3x/i2c-rockchip, outils I2C, simulation GPIO et analyse détaillée des défauts de bus.
translation_key: 071-rockchip-i2c
slug: 071-rockchip-i2c
lang: fr
date: '2026-10-18'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- I2C
keywords: ArmSoM Rockchip rockchip i2c
excerpt: Configuration complète i2c-rk3x/i2c-rockchip, outils I2C, simulation GPIO et analyse détaillée des défauts de bus.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip I2C : débit du contrôleur, synchronisation, débogage DTS et NACK/Timeout

## Applicabilité d’ArmSoM et portée de la source {#armsom-applicability-and-source-scope}

Plateforme de référence pour l'adaptation des systèmes ArmSoM, basée sur CN/EN V2.2.0. Aucune combinaison de carte, SDK/BSP, noyau ou câblage n'a été validée matériellement ici. La portée des sources ci-dessous ne prétend pas que chaque carte ou noyau ArmSoM prend en charge ces fonctionnalités. Vérifiez le SoC exact, le schéma de la carte, le SDK/BSP, le pilote du noyau et le pinmux. Les commandes, correctifs, journaux et mesures sont des exemples de sources, et non des résultats de tests ArmSoM.

Les chiffres chinois proviennent du PDF chinois ; Les chiffres anglais/russe proviennent du PDF anglais.

| SoC source | Portée du noyau source |
| --- | --- |
| Tous les jetons | Toutes les versions |

Rockchip I2C transfère des données entre des appareils externes à l'aide de SDA et SCL. Chaque appareil possède une adresse unique et peut transmettre ou recevoir en fonction de sa fonction, y compris les interfaces MCU, LCD, mémoire et clavier. Le contrôleur prend en charge I2C/SMBus, mode maître uniquement, des débits programmables jusqu'à 400 kbps (certaines puces 1 000 kbps), un adressage 7 bits/10 bits et jusqu'à 32 octets par interruption ou opération d'interrogation. Le bus nécessite des résistances de rappel ; leurs valeurs déterminent la force de traction. Différents SoC et noyaux utilisent i2c-rk3x.c ou i2c-rockchip.c, ce dernier sur le noyau 3.10. La source donne une fréquence maximale typique de 1000K ; vérifiez le SoC réel et le timing électrique.

[Notes éditoriales](/docs/rockchip-i2c/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

![Câblage de traction SDA/SCL I2C — source FR PDF p.2](/docs/rockchip-i2c/assets/en-p02-bus.webp)

*Câblage pull-up I2C SDA/SCL — source EN PDF p.2.*

<!-- Source EN PDF p.5, unit 0 -->

## 1. Débit I2C {#1-i2c-flow}

<!-- Source EN PDF p.5, unit 1 -->

Le flux d'I2C est à peu près le même pour les deux pilotes au sujet du noyau 4.4 et du noyau 3.10 . L'écriture est un mode simple TX (I2C_CON[1:0] = 2'b00), tandis que la lecture utilise généralement le mode TRX (I2C_CON[1:0] = 2'b01). Le diagramme de flux opérationnel du contrôleur I2C suivant décrit comment le logiciel configure et exécute les tâches I2C par ce registre de contrôleur I2C. La description se compose de 3 parties, mode de transfert, mode mixte et mode de réception.

<!-- Source EN PDF p.6, unit 2 -->

### 1.1 Mode de trasmint seulement(I2C_CON[1:0]=2="b00) {#11-trasmint-only-modei2c_con102b00}

<!-- Source EN PDF p.6, unit 3 -->

![Débit de commande I2C uniquement — source EN PDF p.6](/docs/rockchip-i2c/assets/en-p06-figure1.webp)

*Flux de contrôleur de transmission I2C uniquement — source EN PDF p.6.*

<!-- Source EN PDF p.7, unit 4 -->

### 1.2 Mode de mélange (I2C_CON[1:0]=2="b01 ou I2C_CON[1:0]=2="b11) {#12-mix-mode-i2c_con102b01-or-i2c_con102b11}

<!-- Source EN PDF p.7, unit 5 -->

![Débit du régulateur en mode mixte I2C — source EN PDF p.7](/docs/rockchip-i2c/assets/en-p07-figure1.webp)

*Flux de contrôleur en mode mixte I2C — source EN PDF p.7.*

<!-- Source EN PDF p.8, unit 6 -->

### 1.3 Recevoir seulement le mode (I2C_CON[1:0]=2=2=b10) {#13-receive-only-mode-i2c_con102b10}

<!-- Source EN PDF p.8, unit 7 -->

![Flux de commande de réception I2C uniquement — source FR PDF p.8](/docs/rockchip-i2c/assets/en-p08-figure1.webp)

*Flux de contrôleur de réception I2C uniquement — source EN PDF p.8.*

<!-- Source EN PDF p.8, unit 8 -->

Ce qui précède est le flux principal d'I2C, et veuillez vous référer au code du pilote pour obtenir la mise en œuvre ultérieure.

<!-- Source EN PDF p.9, unit 9 -->

## 2. Configuration du paramètre de pilote I2C {#2-i2c-driver-parameter-configuration}

<!-- Source EN PDF p.9, unit 10 -->

La partie principale de la configuration des paramètres I2C est la configuration de la fréquence I2C. La fréquence I2C peut être adaptée non seulement à la puce, mais aussi au temps de montée en charge de la SCL et de la SDA I2C, car le protocole standard I2C a des exigences pour le temps de montée et de chute, en particulier le temps de montée. Si la valeur maximale spécifiée par le protocole est dépassée, la communication I2C peut échouer. La valeur maximale et minimale spécifiée dans le protocole est la suivante et la figure montre la relation entre ces deux valeurs:

<!-- Source EN PDF p.9, unit 11 -->

![I2C fréquence et limites de montée/d'arrivée — source FR PDF p.9](/docs/rockchip-i2c/assets/en-p09-figure1.webp)

*Fréquence I2C et limites de montée/descente — source EN PDF p.9.*

| Symbole | Paramètre | Minimum standard | Norme maximale | Rapide min | Rapide maximum | Rapide Plus min | Rapide Plus max | Unité |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| fSCL | Fréquence d'horloge SCL |  | 100 |  | 400 |  | 1000 | KHZ |
| Tr | Temps de montée SDA/SCL |  | 1000 | 20 | 300 |  | 120 | ns |
| Tf | Temps de chute SDA/SCL |  | 300 | 20×(VDD/5.5V | 300 | 20×(VDD/5.5V | 300 | ns |

L'image omet les parenthèses fermantes dans les formules minimales Tf ; le texte source littéral est conservé. Les cellules vides sont vides dans la source et non nulles.

<!-- Source EN PDF p.9, unit 12 -->

Le front montant Tr et le front descendant Tf doivent être mesurés avec un oscilloscope, se référer au schéma suivant :

<!-- Source EN PDF p.9, unit 13 -->

![Mesure de l'oscilloscope de montée/de chute I2C — source FR PDF p.9](/docs/rockchip-i2c/assets/en-p09-figure2.webp)

*Mesure par oscilloscope de montée/descente I2C — source EN PDF p.9.*

<!-- Source EN PDF p.9, unit 14 -->

Les pilotes I2C i2c-rk3x.c et i2c-rockchip.c ne sont pas les mêmes. Les différences sont les suivantes :

<!-- Source EN PDF p.9, unit 15 -->

### 2.1 Configuration pour le lecteur i2c-rk3x.c {#21-configuration-for-drive-i2c-rk3xc}

<!-- Source EN PDF p.9, unit 16 -->

La configuration du pilote i2c-rk3x.c est en DTS, le fichier de référence est Documentation/devicetree/bindings/i2c/i2c-rk3x.txt . Ici, mettre en évidence les éléments de configuration, i2c-scl-rising-time-ns , i2c-scl-falling-time-ns :

<!-- Source EN PDF p.9, unit 17 -->

fréquence d'horloge : la fréquence par défaut est de 100 k, la fréquence par défaut peut être conservée, les autres fréquences I2C doivent être configurées. La fréquence maximale configurable est déterminée par i2c-scl-rising-time-ns. Par exemple, pour configurer 400k, définissez Clock-Frequency= `<400000>` ; chez dts.

<!-- Source EN PDF p.9, unit 18 -->

i2c-scl-rising-time-ns : Le temps de montée du SCL est déterminé par le matériel et le changement de la résistance de rappel peut ajuster le temps. Il doit être mesuré par oscilloscope, reportez-vous à la figure ci-dessus ; par exemple, mesurez le front montant de SCL comme 265ns, définissez i2c-scl-rising-time-ns= `<265>` ; chez dts. (Le temps de montée par défaut peut être conservé, mais il faut s'assurer que le temps de front montant actuel est inférieur au temps de front montant maximum défini par la norme I2C pour la fréquence configurée).

<!-- Source EN PDF p.9, unit 19 -->

i2c-scl-falling-time-ns : le temps de front de chute SCL, qui ne change généralement pas, est équivalent à i2c-sda-falling-time-ns. (La valeur par défaut n'est pas non plus nécessaire à configurer).

<!-- Source EN PDF p.10, unit 20 -->

```text
&i2c1 {
    status = "okay";
    i2c-scl-rising-time-ns = <265>;
    i2c-scl-falling-time-ns = <11>;
    clock-frequency = <400000>;
    es8316: es8316@10 {
        #sound-dai-cells = <0>;
        compatible = "everest,es8316";
        reg = <0x10>;
        clocks = <&cru SCLK_I2S_8CH_OUT>;
        clock-names = "mclk";
        spk-con-gpio = <&gpio0 11 GPIO_ACTIVE_HIGH>;
        hp-det-gpio = <&gpio4 28 GPIO_ACTIVE_LOW>;
    };
};
```

<!-- Source EN PDF p.10, unit 21 -->

### 2.2 Configuration pour le pilote i2c-rockchip.c {#22-configuration-for-driver-i2c-rockchipc}

<!-- Source EN PDF p.10, unit 22 -->

Le pilote i2c-rockchip.c suit toujours la relation de contrainte entre la fréquence I2C et le bord de montée de SCL. La fréquence plus élevée peut être utilisée dépend de i2c-scl-rising-time-ns; la fréquence I2C est configurée directement sur le membre scl_rate du code à la structure i2c_msg. La fréquence par défaut est toujours de 100k, comme la configuration suivante de 200K :

<!-- Source EN PDF p.10, unit 23 -->

```text
struct i2c_msg xfer_msg;
xfer_msg[0].addr = client->addr;
xfer_msg[0].len = num;
xfer_msg[0].flags = client->flags;
xfer_msg[0].buf = buf;
xfer_msg[0].scl_rate = 200 * 1000; /* 200K i2c clock frequency */
```

<!-- Source EN PDF p.10, unit 24 -->

## 3. Utilisation de la technologie I2C {#3-i2c-usage}

<!-- Source EN PDF p.10, unit 25 -->

Les autres instructions pour l'utilisation de I2C sont dans Documentation/i2c/\* . Les sections suivantes portent sur les sections lues et écrites :

<!-- Source EN PDF p.10, unit 26 -->

### 3.1 Espace noyau {#31-kernel-space}

<!-- Source EN PDF p.10, unit 27 -->

L'envoi et la réception des communications Rockchip I2C utilisent l'interface standard de Linux. Veuillez vous référer à Documentation/i2c/writing-clients sous le noyau pour une description de la section d'envoi et de réception.

<!-- Source EN PDF p.11, unit 28 -->

### 3.2 Espace utilisateur {#32-user-space}

<!-- Source EN PDF p.11, unit 29 -->

En règle générale, les périphériques I2C sont contrôlés par le pilote du noyau. Cependant, tous les périphériques du bus sont également accessibles depuis le mode utilisateur via l'interface /dev/i2c-%d. Documentation/i2c/dev-interface sous le noyau contient des descriptions et des exemples supplémentaires.

<!-- Source EN PDF p.11, unit 30 -->

## 4. Outils I2C {#4-i2c-tools}

<!-- Source EN PDF p.11, unit 31 -->

I2C tool est un outil open source, vous pouvez le télécharger et le compiler. L'adresse de téléchargement du code est: https://www.kernel.org/pub/software/utils/i2c-tools/ OR `<git clone git://git.kernel.org/pub/scm/utils/i2c-tools/i2c-tools.git>`

<!-- Source EN PDF p.11, unit 32 -->

Après compilation, il générera des outils tels que i2cdetect, i2cdump, i2cset, i2cget, i2ctransfer, qui pourront être utilisés directement sur la ligne de commande. Les outils I2C sont tous open source. Veuillez vous référer au README et aux instructions d'aide pour la compilation et l'utilisation.

Supplément du PDF chinois p.11 : `i2cdetect` répertorie les bus I2C et scanne leurs appareils ; `i2cdump` lit toutes les valeurs de registre d'un périphérique I2C ; `i2cget` lit un registre ; `i2cset` écrit un registre.

<!-- Source EN PDF p.11, unit 33 -->

## 5. Simulation GPIO en tant que I2C {#5-gpio-simulation-as-i2c}

<!-- Source EN PDF p.11, unit 34 -->

I2C est simulé avec GPIO et le noyau a été implémenté. Veuillez consulter la documentation : Documentation/devicetree/bindings/i2c/i2c-gpio.txt

<!-- Source EN PDF p.11, unit 35 -->

Ce qui suit est un exemple d'utilisation de nœuds I2C chez dts.

<!-- Source EN PDF p.11, unit 36 -->

```text
i2c@4 {
        compatible = "i2c-gpio";
        gpios = <&gpio5 9 GPIO_ACTIVE_HIGH>, /* sda */
                <&gpio5 8 GPIO_ACTIVE_HIGH>; /* scl */
        i2c-gpio,delay-us = <2>; /* ~100 kHz */
        #address-cells = <1>;
        #size-cells = <0>;
        pinctrl-names = "default";
        pinctrl-0 = <&i2c4_gpio>;
        status = "okay";
        gt9xx: gt9xx@14 {
                compatible = "goodix,gt9xx";
                reg = <0x14>;
                touch-gpio = <&gpio5 11 IRQ_TYPE_LEVEL_LOW>;
                reset-gpio = <&gpio5 10 GPIO_ACTIVE_HIGH>;
                max-x = <1200>;
                max-y = <1900>;
                tp-size = <911>;
                tp-supply = <&vcc_tp>;
                status = "okay";
        };
};
```

<!-- Source EN PDF p.12, unit 38 -->

La méthode GPIO n’est généralement pas recommandée en raison de sa faible efficacité.

<!-- Source EN PDF p.12, unit 39 -->

## 6. FAQ I2C {#6-i2c-faq}

<!-- Source EN PDF p.12, unit 40 -->

Comme nous avons deux pilotes i2c, ce chapitre comporte toujours deux parties :

<!-- Source EN PDF p.12, unit 41 -->

### 6.1 i2c-rk3x.c Pilote {#61-i2c-rk3xc-driver}

<!-- Source EN PDF p.12, unit 42 -->

#### 6.1.1 Erreur NACK {#611-nack-error}

<!-- Source EN PDF p.12, unit 43 -->

Si la valeur de retour de l'interface de transport I2C est -6 (-ENXIO), elle est indiquée comme une erreur NACK, c'est-à-dire que le périphérique esclave ne répond pas, ce problème se trouve généralement à l'extérieur. Les cas courants sont les suivants:

<!-- Source EN PDF p.12, unit 44 -->

L'adresse I2C est incorrecte ;

<!-- Source EN PDF p.12, unit 45 -->

Le périphérique esclave I2C est dans un état de fonctionnement erroné, tel qu'une absence de mise sous tension, une séquence de mise sous tension incorrecte et une erreur de périphérique.

<!-- Source EN PDF p.12, unit 46 -->

Le timing I2C ne répond pas aux exigences du périphérique esclave, qui génère également un signal NACK. Par exemple, le dispositif esclave a besoin du signal d'arrêt lorsqu'il reçoit le signal de démarrage répété, le signal NACK se produira.

<!-- Source EN PDF p.12, unit 47 -->

Le bug du bus I2C provoqué par un signal externe peut être observé lorsqu'il est mesuré avec un oscilloscope.

<!-- Source EN PDF p.12, unit 48 -->

#### 6.1.2 Erreur de délai d'attente {#612-timeout-error}

<!-- Source EN PDF p.12, unit 49 -->

##### 6.1.2.1 Cas 1 {#6121-case-1}

<!-- Source EN PDF p.12, unit 50 -->

Lorsque le journal I2C est timeout, ipd: 0x00, état: 1 se produit, le contrôleur I2C fonctionne irrégulièrement et ne peut pas générer un état d'interruption, le timing de début ne peut pas être envoyé. Il existe plusieurs possibilités:

<!-- Source EN PDF p.12, unit 51 -->

Erreur I2C SCL ou SDA Pin IO-MUX ;

<!-- Source EN PDF p.12, unit 52 -->

La tension de pull-up de I2C est incorrecte, par exemple une tension insuffisante ou sans alimentation de pull-up ;

<!-- Source EN PDF p.12, unit 53 -->

La broche I2C est maintenue par le matériel périphérique et la tension est incorrecte ;

<!-- Source EN PDF p.12, unit 54 -->

L'horloge I2C n'est pas activée ou la source d'horloge est trop petite ;

<!-- Source EN PDF p.12, unit 55 -->

I2C est configuré avec les bits CON_START et CON_STOP.

<!-- Source EN PDF p.13, unit 56 -->

##### 6.1.2.2 Cas 2 {#6122-case-2}

<!-- Source EN PDF p.13, unit 57 -->

Lorsque le journal I2C expire, ipd : 0x10, état : 1 se produit, le contrôleur I2C fonctionne correctement, mais le processeur ne peut pas répondre à l'interruption I2C. À ce stade, cpu0 peut être bloqué (généralement l'interruption I2C est sur cpu0, elle peut être visualisée par la commande cat /proc/interrups ), ou la source d'interruption I2C peut être désactivée, ce qui empêche l'irq de déclencher le processeur pour le gérer.

<!-- Source EN PDF p.13, unit 58 -->

##### 6.1.2.3 Cas 3 {#6123-case-3}

<!-- Source EN PDF p.13, unit 59 -->

Lorsque le journal I2C expire, ipd : 0x80, état : 1 se produit, l'ipd est 0x80, ce qui signifie que le SCL actuel est détenu par l'esclave, vous devez trouver qu'il était détenu par quel esclave pour plus de cas d'esclave :

<!-- Source EN PDF p.13, unit 60 -->

La première méthode est l'exclusion, qui s'applique au cas où il n'y a pas beaucoup de périphériques et où la probabilité de récidive est élevée ;

<!-- Source EN PDF p.13, unit 61 -->

Deuxième méthode, le matériel doit être modifié. La résistance est connectée en série au bus SCL. La différence de tension générée aux bornes de la résistance est utilisée pour déterminer que le périphérique du côté inférieur est l'esclave qui est tiré vers le bas. La sélection de la résistance ne peut pas affecter la transmission I2C, qui devrait également générer une différence de tension. Généralement, cela peut représenter 1/20 de la résistance de rappel ou plus. Et la différence de tension peut également être vue si l'hôte a baissé la tension. De plus, sur cette base, il est plus intuitif de capturer la forme d'onde via l'oscilloscope. Comparez la tension de bas niveau des différents esclaves et hôtes, trouvez la tension de bas niveau qui correspond à la valeur lorsque le problème survient. Les dispositifs esclaves ou hôtes correspondants qui sont égaux à la valeur de tension de niveau bas sont la raison pour abaisser la tension du bus.

<!-- Source EN PDF p.13, unit 62 -->

La situation courante est que SDA est supprimé. Pour prouver qui tire vers le bas, reportez-vous également à la méthode ci-dessus « SCL est retiré vers le bas ».

<!-- Source EN PDF p.13, unit 63 -->

### 6.2 i2c-rockchip.c Pilote {#62-i2c-rockchipc-driver}

<!-- Source EN PDF p.13, unit 64 -->

#### 6.2.1 Erreur NACK {#621-nack-error}

<!-- Source EN PDF p.13, unit 65 -->

Si la valeur de retour de l'interface de transport I2C est -11(-EAGAIN) , elle est indiquée comme une erreur NACK, c'est-à-dire que l'autre périphérique ne répond pas. Ce problème se trouve habituellement sur les appareils esclaves. Les cas courants sont les suivants:

<!-- Source EN PDF p.13, unit 66 -->

L'adresse I2C est incorrecte ;

<!-- Source EN PDF p.13, unit 67 -->

Le périphérique esclave I2C est dans un état de fonctionnement erroné, tel qu'une absence de mise sous tension, une séquence de mise sous tension incorrecte et une erreur de périphérique.

<!-- Source EN PDF p.13, unit 68 -->

La synchronisation I2C ne répond pas aux exigences du périphérique esclave, qui génère également un signal NACK. Par exemple, le dispositif esclave a besoin du signal d'arrêt lorsqu'il reçoit le signal de démarrage répété, le signal NACK se produira.

<!-- Source EN PDF p.13, unit 69 -->

Le bug du bus I2C provoqué par un signal externe peut être observé lorsqu'il est mesuré avec un oscilloscope.

<!-- Source EN PDF p.14, unit 70 -->

#### 6.2.2 Erreur de délai d'attente {#622-timeout-error}

<!-- Source EN PDF p.14, unit 71 -->

##### 6.2.2.1 Cas 1 {#6221-case-1}

<!-- Source EN PDF p.14, unit 72 -->

Lorsque le journal I2C est timeout, ipd: 0x00, état: 1 se produit, le contrôleur I2C fonctionne irrégulièrement et ne peut pas générer un état d'interruption, le timing de début ne peut pas être envoyé. Il existe plusieurs possibilités:

<!-- Source EN PDF p.14, unit 73 -->

Erreur I2C SCL ou SDA Pin IO-MUX ;

<!-- Source EN PDF p.14, unit 74 -->

La tension de pull-up de I2C est incorrecte, par exemple une tension insuffisante ou sans alimentation de pull-up ;

<!-- Source EN PDF p.14, unit 75 -->

La broche I2C est maintenue par le matériel périphérique et la tension est incorrecte.

<!-- Source EN PDF p.14, unit 76 -->

L'horloge I2C n'est pas activée ou la source d'horloge est trop petite ;

<!-- Source EN PDF p.14, unit 77 -->

I2C est configuré avec les bits CON_START et CON_STOP.

<!-- Source EN PDF p.14, unit 78 -->

##### 6.2.2.2 Cas 2 {#6222-case-2}

<!-- Source EN PDF p.14, unit 79 -->

Lorsque le journal I2C expire, ipd : 0x10, état : 1 se produit, le contrôleur I2C fonctionne correctement, mais le processeur ne peut pas répondre à l'interruption I2C. À ce stade, cpu0 peut être bloqué (généralement l'interruption I2C est sur cpu0, elle peut être visualisée par la commande cat /proc/interrups), ou la source d'interruption I2C peut être désactivée, ce qui empêche l'irq de déclencher le processeur pour le gérer.

<!-- Source EN PDF p.14, unit 80 -->

##### 6.2.2.3 Cas 3 {#6223-case-3}

<!-- Source EN PDF p.14, unit 81 -->

Lorsque le délai d'expiration du journal I2C, ipd : 0x80, état : 1, se produit, ici ipd est 0x80, ou le scl imprimé a été détenu par slave , ce qui signifie que le SCL actuel est détenu par l'esclave, vous devez trouver qu'il était détenu par quel esclave pour plus de cas d'esclave :

<!-- Source EN PDF p.14, unit 82 -->

La première méthode est l'exclusion, qui s'applique au cas où il n'y a pas beaucoup de périphériques et où la probabilité de récidive est élevée ;

<!-- Source EN PDF p.14, unit 83 -->

Deuxième méthode, le matériel doit être modifié. La résistance est connectée en série au bus SCL. La différence de tension générée aux bornes de la résistance est utilisée pour déterminer que le périphérique du côté inférieur est l'esclave qui est tiré vers le bas. La sélection de la résistance ne peut pas affecter la transmission I2C, qui devrait également générer une différence de tension. Généralement, cela peut représenter 1/20 de la résistance de rappel ou plus. Et la différence de tension peut également être vue si l'hôte a baissé la tension. De plus, sur cette base, il est plus intuitif de capturer la forme d'onde via l'oscilloscope. Comparez la tension de bas niveau des différents esclaves et hôtes, trouvez la tension de bas niveau qui correspond à la valeur lorsque le problème survient. Les dispositifs esclaves ou hôtes correspondants qui sont égaux à la valeur de tension de niveau bas sont la raison pour abaisser la tension du bus.

<!-- Source EN PDF p.14, unit 84 -->

La situation courante est que SDA est supprimé. Pour prouver qui tire vers le bas, reportez-vous également à la méthode ci-dessus pour que SCL soit retiré .

<!-- Source EN PDF p.14, unit 85 -->

Lorsque le log est i2c n'est pas au ralenti (état = x), il indique qu'au moins un bus I2C est bas. Pour la solution, se reporter à ce qui précède:

<!-- Source EN PDF p.14, unit 86 -->

"state=1" signifie que le SDA est faible ;

<!-- Source EN PDF p.15, unit 87 -->

« state=2 » signifie que SCL est faible ;

<!-- Source EN PDF p.15, unit 88 -->

"state=3" signifie que SCL et SDA sont tous deux faibles.

<!-- Source EN PDF p.15, unit 89 -->

### 6.3 Forme d'onde I2C {#63-i2c-waveform}

<!-- Source EN PDF p.15, unit 90 -->

Si le problème I2C que vous rencontrez n'est pas mentionné ici, le meilleur moyen est de récupérer la forme d'onde lorsque l'erreur I2C se produit et d'analyser le problème I2C via la forme d'onde. La forme d'onde d'I2C est très utile, ce qui permet de résoudre la plupart des problèmes ; Vous pouvez bloquer la tâche i2c actuelle (sch comme while (1), etc.) pendant qu'une erreur se produit, la forme d'onde finalement capturée dans l'oscilloscope est la forme d'onde de l'erreur. Si vous devez filtrer, vous pouvez également ajouter une condition telle que l'adresse I2C de l'appareil, etc.

{% endraw %}
