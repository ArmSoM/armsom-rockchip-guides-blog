---
title: Rapport de test de performance Linux de Rockchip RK3588
description: Rapport de test de performance Linux de Rockchip RK3588 — V1.0.0; RK3588 EVB1
excerpt: Rapport de test de performance Linux de Rockchip RK3588
translation_key: 212-rockchip-rk3588-linux-performance
slug: 212-rockchip-rk3588-linux-performance
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK3588
- Linux
- Critères de référence
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rapport de test de performance Linux de Rockchip RK3588

Référence de la plateforme ArmSoM préservant le contenu technique complet de la source Rockchip V1.0.0 (RK-CS-YF-922). La plate-forme d'essai source est RK3588-EVB1-LP4-V10 avec la configuration de carte `BoardConfig-rk3588-evb1-lp4-v10.mk`, et non pas une carte ArmSoM. Chaque score ci-dessous est une mesure de source historique, pas un test ArmSoM ou une garantie pour d'autres cartes. Correspond au tableau, SDK/BSP, noyau, refroidissement, puissance et mémoire séparément. La source ne spécifie pas sa version noyau ou SDK; aucune validation matérielle n'a été effectuée.

La source fournit des mesures de base RK3588 à partir d'outils de performance Linux généraux pour aider à vérifier les performances de puce, diagnostiquer les problèmes de performance et évaluer les performances attendues. Les outils comprennent SPEC 2006, Unixbench, Glmark2 et Stream. Seule la source du répertoire chinois est fournie; il n'y a pas de PDF français apparié. L'anglais, le russe et l'allemand sont des traductions complètes de cette source. Il ne contient pas de chiffres techniques; tous les tableaux de données sont modifiables.

## 1. Configuration de l'environnement d'essai {#1-test-environment-configuration}

### 1.1 Environnement matériel {#11-hardware-environment}

| Configuration | Descriptif |
| --- | --- |
| Tableau mère | RK3588-EVB1-LP4-V10 |
| CPU | RK3588; 4xA76-Based@2.4GHz; 4xA55@1.8GHz |
| GPU | RK3588; 4 cœurs Mali-G610 1000MHz |
| RAM | 8G LPDDR4X 2112MHz 16bit*4Channel |
| ROM | eMMC HS400 32GB |
| OS | debian11 |

### 1.2 Environnement logiciel {#12-software-environment}

Pour les tests de performance, réglez le processeur et le processeur en mode performance. Ce sont des commandes sources ; le chemin de redirection GPU enveloppé a été restauré à une commande. Vérifier les nœuds BSP réels avant l'utilisation; ces chemins ne sont pas supposés exister sur chaque carte.

```sh
echo performance > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
echo performance > /sys/devices/system/cpu/cpufreq/policy4/scaling_governor
echo performance > /sys/devices/system/cpu/cpufreq/policy6/scaling_governor

echo performance > /sys/devices/platform/fb000000.gpu/devfreq/fb000000.gpu/governor
```

Après avoir réglé le mode, lisez les fréquences CPU et GPU actuelles comme suit:

```sh
cat /sys/devices/system/cpu/cpufreq/policy0/cpuinfo_cur_freq
cat /sys/devices/system/cpu/cpufreq/policy4/cpuinfo_cur_freq
cat /sys/devices/system/cpu/cpufreq/policy6/cpuinfo_cur_freq

cat /sys/devices/platform/fb000000.gpu/devfreq/fb000000.gpu/cur_freq
```

## 2. Suites d'essai {#2-test-suites}

### 2.1 SPEC 2006 {#21-spec-2006}

Tests CPU entier et performance en point flottant. Version de l'outil: SPEC 2006 V1.01. Les résultats de la source suivent.

| Essai | Note |
| --- | --- |
| Base entière unique | 25.5 |
| Base flottante unique | 29.9 |
| Base entière multi-noyaux (8 cœurs) | 86.9 |
| Base flottante multi-cœur (8 cœurs) | 84.6 |

### 2.2 Unixbench {#22-unixbench}

Tester les appels, lectures/écritures, processus, graphiques, 2D, 3D, tuyaux, arithmétique, la bibliothèque C et d'autres repères système. La source écrit la version sous le nom de `Unixbenc V5.1.3` (à défaut h); cette orthographe est conservée pour la traçabilité.

| Essai | Note |
| --- | --- |
| Noyau unique | 1273.7 |
| Multi-noyaux (8 cœurs) | 3662.2 |

### 2.3 Glmark2 {#23-glmark2}

Tests des performances GPU OpenGL 2.0 et ES 2.0. Version de l'outil : glmark2 2021.02.

#### X11 {#x11}

| Essai | Note |
| --- | --- |
| `glmark2-es2 --off-screen` | 3639 |
| `glmark2-es2` | 1376 |
| `glmark2-es2 --fullscreen` | 622 |

#### Pays du Wayland {#wayland}

| Essai | Note |
| --- | --- |
| `glmark2-es2-wayland --off-screen` | 3680 |
| `glmark2-es2-wayland` | 2670 |
| `glmark2-es2-wayland --fullscreen` | 1258 |

### 2.4 Volet {#24-stream}

Tests mémoire Copier, Écheller, Ajouter et Triade performance. Version de l'outil : `stream1.0 V5.10`, en conservant la notation source.

| Essai | Fil unique (MB/s) | Fils multiples (MB/s) |
| --- | --- | --- |
| Copier | 17912.8 | 20481.3 |
| Échelle | 17982.8 | 20473.4 |
| Ajouter | 17079.8 | 18205.1 |
| Triade | 17021.3 | 18126.3 |

## Adaptation et notes de base {#adaptation-and-source-notes}

La source omet les paramètres d'invocation SPEC complets, les conditions de refroidissement et les options de compilateur de flux; il est insuffisant pour reproduire chaque essai. Les versions et les partitions des paquets sont conservées comme des enregistrements historiques.

[ArmSoM Docs](https://docs.armsom.org/)

{% endraw %}
