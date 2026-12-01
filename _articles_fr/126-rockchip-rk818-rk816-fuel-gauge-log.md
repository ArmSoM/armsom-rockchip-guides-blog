---
title: 'Complete Rockchip RK818/RK816 Carburant-Gauge Logs: Chargeur, OTG et états de batterie'
description: 'Complete Rockchip RK818/RK816 Carburant-Gauge Logs: Chargeur, OTG et états de batterie — V1.1.0'
excerpt: 'Complete Rockchip RK818/RK816 Carburant-Gauge Logs: Chargeur, OTG et états de batterie — V1.1.0'
translation_key: 126-rockchip-rk818-rk816-fuel-gauge-log
slug: 126-rockchip-rk818-rk816-fuel-gauge-log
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

# Complete Rockchip RK818/RK816 Carburant-Gauge Logs: Chargeur, OTG et états de batterie

Source chinoise V1.1.0; portée du noyau 4.4 / 4.19. La portée de la préface technique comprend les concepts de module, les fonctions, la configuration et le dépannage. Aucun PDF anglais n'existe dans cette entrée : les quatre langues sont entièrement dérivées de la source chinoise et utilisent ses chiffres techniques originaux là où ils sont présents. Référence de la plate-forme ArmSoM uniquement : vérifier les spécifications réelles du tableau PMIC, SoC, SDK/BSP, noyau, arbre de puissance et batterie. Pas de tests matériels ou de réclamations de soutien de cartes.

> Code, paramètres et journaux sont des exemples de fabricant, pas des mesures ArmSoM. Les changements de puissance, de courant de charge, de tension ou de température peuvent entraîner des pertes de puissance, des dommages ou des risques de batterie; n'appliquez pas d'exemples aveuglément et ne désactivez jamais la protection thermique en utilisation normale. Les écarts de source sont conservés sans deviner les constantes ; voir cet article dans les notes rédactionnelles. Les logs sont des échantillons de source; les valeurs entre les phases ne permettent pas d'établir un seul essai continu ou un état réel de la batterie.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel)

Préface technique : RK818/RK816 fournit une mesure du carburant et une gestion de charge avec des implémentations similaires. RK818 illustre des journaux importants à chaque étape; RK816 renvoie aux mêmes explications.

## 1. Détection du chargeur/OTG {#1-chargerotg-detection}

### 1.1 Fichiers du pilote {#11-driver-files}

```text
drivers/power/rk818_charger.c
```

Ce pilote détecte la connexion et le retrait de chargeur/OTG et configure le courant de charge. Les messages utilisent le préfixe "rk818-chargeur: ". "ac", "usb", "dc" et "otg" identifient différents périphériques: 1 signifie connecté et 0 déconnecté. Le PMIC lui-même ne peut pas détecter les événements de connexion de chargeur/OTG, donc la détection de type chargeur dépend en fait des messages USB notifiant-chaîne.

### 1.2 phase de la sonde {#12-probe-phase}

Enregistrement du chargeur à courant continu:

```text
rk818-charger: support dc
rk818-charger: not support dc
```

Enregistrement de la chaîne de notification du chargeur type C:

```text
rk818-charger: register typec extcon evt notifier
```

Enregistrement de la chaîne de notification de chargeur USB classique:

```text
rk818-charger: register bc evt notifier
```

Connexions de l'appareil à la fin de la sonde:

```text
rk818-charger: ac=1, usb=0, dc=0, otg=0
```

Version du pilote :

```text
rk818-charger: driver version: 2.0
```

### 1.3 Phase de fonctionnement {#13-running-phase}

Les événements de connexion et de suppression de chargeur/OTG de la chaîne de notification USB:

```text
rk818-charger: receive bc notifier event: DISCNT    // 充电器拔出
rk818-charger: receive bc notifier event: USB       // 电脑充电插⼊
rk818-charger: receive bc notifier event: AC        // 标准充电器插⼊
rk818-charger: receive bc notifier event: CDP1.5A   // CDP类型充电器插⼊
rk818-charger: receive bc notifier event: UNKNOWN   // 不识别的充电器插⼊
rk818-charger: receive bc notifier event: OTG ON    // OTG插⼊
rk818-charger: receive bc notifier event: OTG OFF   // OTG拔出
rk818-charger: detect dc charger in                 // DC插⼊
rk818-charger: detect dc charger out                // DC拔出
```

Le PICM ne peut pas identifier le type de chargeur, mais peut déterminer si l'équipement de charge est connecté:

```text
rk818-charger: pmic: plug out
rk818-charger: pmic: plug in
```

Changements à l'alimentation 5V lors de la connexion/déplacement des périphériques OTG:

```text
rk818-charger: disable otg5v
rk818-charger: enable otg5v
```

Les informations actuelles et les appareils sont mises à jour après chaque connexion ou suppression de chargeur/OTG:

```text
rk818-charger: ac=1 usb=0 dc=0 otg=0 v=4200 chrg=1000 input=1800 virt=0
```

### 1.4 phase de suspension {#14-suspend-phase}

OTG 5V change d'approvisionnement pendant la suspension:

```text
rk818-charger: suspend: otg 5v on
rk818-charger: suspend: otg 5v off
```

### 1.5 Phase d ' arrêt {#15-shutdown-phase}

Connexions actuelles de l'appareil pendant l'arrêt:

```text
rk818-charger: shutdown: ac=1 usb=0 dc=0 otg=0
```

## 2. Détection de la charge de la batterie {#2-battery-charge-detection}

### 2.1 Fichiers du pilote {#21-driver-files}

```text
drivers/power/rk818_battery.c
drivers/power/rk818_battery.h
```

Ce pilote met en œuvre le jaugeur de carburant et fournit une comptabilité de charge de batterie. Les messages utilisent "rk818-bat: " pour l'identification.

### 2.2 phase de la sonde {#22-probe-phase}

Le premier activation après connexion d'une batterie produit « premier activation » :

```text
rk818-bat: first on: dsoc=24, rsoc=24 cap=960, fcc=4000, ov=3840
```

Si un arrêt anormal, comme la consommation continue après un accident, laisse le compteur de coulomb anormale, le prochain démarrage force une correction:

```text
rk818-bat: system halt last time... cap: pre=2400, now=120
```

Si U-Boot a déjà initialisé le jaugeur de carburant, le pilote du noyau peut sauter des parties de l'initialisation pour éviter de le répéter:

```text
rk818-bat: initialized yet..
```

État initial du compteur de coulombs pendant la sonde:

```text
rk818-bat: dsoc=32 cap=1000 v=3780 ov=3900 rv=3890 min=25 psoc=32 pcap=1000
```

Version de jauge de carburant:

```text
rk818-bat: driver version 7.1
```

### 2.3 Phase de fonctionnement {#23-running-phase}

Chaque fois que la charge change et que le pilote la rapporte au framework, il imprime ce qui suit. Le premier message donne des états de paramètres en direct; le second donne les états de paramètres capturés lors de l'initialisation du démarrage, principalement pour débogage.

```text
rk818-bat: changed: dsoc=22, rsoc=24, v=3820, ov=3770 c=1018, cap=960, f=4000,
st=cc cv, hotdie=0
rk818-bat: dl=10, rl=12, v=3670, halt=0, halt_n=0, max=0, init=0, sw=0, calib=0,
below0=0, force=0
```

### 2.4 phase de suspension {#24-suspend-phase}

Après que le système entre en sommeil profond, une longue attente peut laisser la batterie tomber sous la tension d'arrêt. Le PMIC génère alors une interruption de réveil, suivie d'une coupure :

```text
rk818-bat: lower power yet, power off system! v=3350, c=-125, dsoc=0
```

### 2.5 Phase d ' arrêt {#25-shutdown-phase}

Informations importantes affichées à l'arrêt:

```text
rk818-bat: shutdown: dl=0 rl=2 c=-1220 v=3460 cap=88 f=4000 ch=1 n=0 mode=1
rest=128
```

Signification, dans l'ordre: `<displayed SOC>` `<real SOC>` `<current>` `<voltage>` `<remaining capacity>` `<full-charge capacity>` `<charger present?>` `<ignore remaining fields…>`.

## 3. À propos du jaugeur de carburant RK816 {#3-about-the-rk816-fuel-gauge}

L'implémentation de la jauge de carburant RK816 est sensiblement similaire à RK818. La détection du chargeur et les modifications de la jauge carburant sont combinées dans:

```text
drivers/power/rk816_battery.c
```

Le contenu du message est très similaire à RK818, avec le préfixe "rk816-bat:" pour l'identification. Se reporter aux explications RK818 ci-dessus pour RK816.

{% endraw %}
