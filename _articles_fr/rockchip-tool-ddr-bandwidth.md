---
title: 'DDR Bandwidth Tool: mesurer le trafic de mémoire et interpréter les compteurs Rockchip'
description: La mesure de la bande passante DDR permet de déterminer si une charge de travail en vidéo, en AI ou en affichage déplace de grandes quantités de trafic mémoire.
excerpt: La mesure de la bande passante DDR permet de déterminer si une charge de travail en vidéo, en AI ou en affichage déplace de grandes quantités de trafic mémoire.
translation_key: rockchip-tool-ddr-bandwidth
slug: rockchip-tool-ddr-bandwidth
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- Outil de bande passante DDR
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Outil de bande passante DDR](/assets/rockchip-tools/flows/ddr-bandwidth-en.svg)

## Manuel complet de bande passante DDR V1.4.1 {#complete-ddr-bandwidth-manual-v141}

La source définit le moniteur comme la fonction qui observe et compte les commandes DDR. Sa table produit indique tous les jetons/cils, mais les instructions techniques exigent de vérifier l'aide de l'outil réel pour les plates-formes supportées. Ce n'est pas une preuve du soutien universel de ArmSoM. Les six chapitres — terminologie, plateformes, options, prérequis, sortie et FAQ — suivent.

### 1 à 3. Plateformes et options {#13-platforms-and-options}

```text
rk-msch-probe_vx.xx -h

Usage: [-c chip_name -d msecs -f freq -h help]
-c chip_name:
'rk312x' include rk3126,rk3128 and px3se
'rk322x' include rk3128h,rk3228a,rk3228b and rk3229
...
[option] -d msecs for sampling interval
[option] -f freq mean current ddr frequency unit MHz
-h for help
```

`-c` sélectionne une plate-forme reconnue comme `rk3326`. `-d` est l'intervalle d'échantillonnage en millisecondes, par défaut 1000 ms. `-f` fournit la fréquence de DDR en MHz lorsque la détection automatique par interval échoue. `-h` montre de l'aide. Fixer la fréquence de DDR avant la mesure pour éviter que les changements de fréquences n'invalident les résultats. L'aide source liste `rk3128h` sous `rk322x` ; cette orthographe est conservée, et non remplacée silencieusement par une autre puce.

### 4. Préconditions et unités de fréquence {#4-preconditions-and-frequency-units}

```text
echo userspace > /sys/class/devfreq/dmc/governor
echo 780000000 > /sys/class/devfreq/dmc/userspace/set_freq
```

Le gouverneur de DDR ne doit pas être `dmc_ondemand`; le manuel recommande `userspace`. La deuxième ligne est l'exemple 780 MHz source, exprimé en Hz pour les sysfs, contrairement à MHz pour `-f`. Le chemin/fréquence n'est pas nécessaire pour chaque carte. Jeter l'intervalle courant lorsque l'erreur suivante apparaît. Le diagnostic cité omet `/` avant `sys`; il est conservé comme sortie, tandis que l'inspection réelle doit utiliser le chemin absolu ci-dessus.

```text
Error: The DDR monitor time gets error!!!
Please check the devfreq governor is not 'dmc_ondemand'!!!
For example:
# cat sys/class/devfreq/dmc/governor
# dmc_ondemand
Please switch the devfreq governor to others, such as 'userspace'.
For example:
# echo userspace > /sys/class/devfreq/dmc/governor
Delete the result of this time!
```

### 5. Exemples de produits et chaque compteur {#5-output-examples-and-every-counter}

Ce sont des sorties fournisseur-source, pas des mesures ArmSoM. Les plateformes typiques sont imprimées par canal; RK3588 montre ALL et CH0–CH3.

```text
V1.06_20200629
ddr freq: 928Mhz
CH0:
ddr monitor statistics:
ddr load = 3251.23MB/s(43.76%) [RD:1859.93MB/s(25.03%), WR:1391.30MB/s(18.72%), ACT(access : active): 3.34, srex:0.54%, pdex:1.27%, clkstp:0.00%, lp:1.81%]

ddr freq: 2133Mhz
===========ALL=============CH0===============CH1==============CH2===============CH3========
LOAD:  4.51MB/s(0.03%),  1.23MB/s(0.04%),  1.13MB/s(0.03%),  1.16MB/s(0.04%),  1.00MB/s(0.03%)
RD:    2.57MB/s(0.02%),  0.74MB/s(0.02%),  0.65MB/s(0.02%),  0.67MB/s(0.02%),  0.51MB/s(0.02%)
WR:    1.94MB/s(0.01%),  0.49MB/s(0.02%),  0.48MB/s(0.02%),  0.49MB/s(0.02%),  0.48MB/s(0.01%)
===========================================================================================
```

| Compte | Signification |
|---|---|
| `ALL` | Tous les canaux combinés |
| `CHx` | Chaîne x |
| `load / LOAD` | Bande passante/charger sur toutes les rives de ce canal |
| `RD / WR` | Bande passante lecture/écriture et ratio dans toutes les banques |
| `PRE` | Part de précharge de toutes les commandes; jumelée à active, en utilisant le nombre actif plutôt qu'un compteur matériel séparé |
| `ACT(access : active)` | Lectures/écritures moyennes par commande active; plus grande signifie un accès plus contigu |
| `srex` | Temps libre |
| `pdex` | Temps de relâchement du pouvoir |
| `clkstp` | Heure d'arrêt |
| `srpdex` | Temps de décrochage de l'auto-rénovation |
| `dsmex` | Temps en mode sommeil profond |
| `lp / LOW POWER` | Temps dans les états de faible puissance, y compris l'auto-réfrigérant, la panne d'électricité et l'arrêt d'horloge |

### 6. Manque de /dev/mem {#6-missing-devmem}

```text
rk3568:/ # rk-msch-probe_vx.xx -c rk356x
open /dev/mem error: No such file or directory
```

Le noyau manque de `CONFIG_DEVMEM`, empêchant l'accès aux registres. Méthode 1: ajouter `CONFIG_DEVMEM=y` à la configuration réelle (l'exemple source est `android-11.config`) et reconstruire le firmware. Méthode 2: rechercher DEVMEM dans `make menuconfig`, l'activer et reconstruire sans écraser la configuration existante. Parce que cela expose l'accès physique-mémoire, évaluer les autorisations et les exigences de déploiement.

```text
Symbol: DEVMEM [=y]
Type  : bool
Prompt: /dev/mem virtual device support
Location:
    -> Device Drivers
(1)   -> Character devices
  Defined at drivers/char/Kconfig:10

[*] /dev/mem virtual device support
```

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/ddr-bandwidth)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Cible Linux / manuel 1.4.1 | `ddr-bandwidth-linux-directory-snapshot.zip` | `198ec5ad23aedee97518936fb4c2810f3d92c415269fad56788e833811af612d` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- Rockchip_Introduction_DDR_Bandwidth_Tool_CN.pdf

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Guide du développeur Rockchip DDR : Fréquence, Capacité, Validation, Diagrammes oculaires et ECC](/fr/articles/037-rockchip-ddr/)
- [DDR_UserTool 1.41 : sélectionnez les configurations d'essai DDR pour une carte](/fr/articles/rockchip-tool-ddr-user-tool/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
