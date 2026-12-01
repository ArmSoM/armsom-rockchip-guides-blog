---
title: Rockchip Linux Benchmark KPI
description: Rockchip Linux Benchmark KPI — RK3588/RK3576/RK3562/RK3568/RK3566/RK3399/RK3326/RK3288, V1.3.0
excerpt: Rockchip Linux Benchmark KPI
translation_key: 198-rockchip-linux-benchmark-kpi
slug: 198-rockchip-linux-benchmark-kpi
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK3588
- RK3576
- Linux
- Critères de référence
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux Benchmark KPI

Référence de plate-forme ArmSoM basée sur le chinois et anglais RK-CS-YF-375 V1.3.0. Toutes les données techniques et de référence pour huit puces sont conservées pour comparaison lors de développements ultérieurs. Ce sont les résultats de Rockchip EVB, pas les mesures ArmSoM ou les garanties pour d'autres cartes. Pour une carte ArmSoM, vérifiez la configuration SoC, mémoire, stockage, SDK/BSP, noyau, refroidissement et affichage. Aucune validation matérielle n'a été effectuée.

## 1. Environnement d'essai {#1-test-environment}

Le tableau spécifie le matériel et les logiciels, y compris la puce ARM, le nombre de cœurs du processeur, la capacité de mémoire et la configuration de stockage. La notation G/M pour la fréquence et la capacité est conservée de la source plutôt que convertie silencieusement.

| Puce | Panneau EVB Rockchip | Système d'exploitation | balise SDK | Configuration matérielle |
| --- | --- | --- | --- | --- |
| RK3588 | rk3588_evb1_lp4_v10 | Construire la racine | linux-5.10-gen-rkr4 | CPU: huit noyaux, gros 2,3G / petit 1,8G; DDR: 2112M, 8G; GPU: 1G; FLASH: 32G eMMC |
| RK3576 | rk3576_evb1_v10 | Construire la racine | linux-6.1-stan-rkr4 | CPU: huit cœurs, gros 2,2G / petit 2,0G; DDR: 2112M, 4G; GPU: 950MHz; NPU: 900MHz; FLASH: 256G UFS |
| RK3562 | rk3562_evb2_ddr4_v10 | Construire la racine | linux-5.10-gen-rkr4 | CPU: 4-core A53, 2016M; DDR: 1332M, 2G; GPU: 900M; NPU: 1000MHz; FLASH: 256G eMMC |
| RK3568 | rk3568_evb1_ddr4_v10 | Construire la racine | linux-5.10-gen-rkr4 | CPU: 4-core A55, 1992M; DDR: 1560M, 2G; GPU: 800M; NPU: 900MHz; FLASH: 32G eMMC |
| RK3566 | rk3566_evb2_lp4x_v10 | Construire la racine | linux-5.10-gen-rkr4 | CPU: 4-core A55, 1.8G; DDR: 1056M, 2G; GPU: 800M; NPU: 900MHz; FLASH: 16G eMMC |
| RK3399 | rk3399_evb_ind_lpddr4 | Construire la racine | linux-5.10-gen-rkr4 | CPU : six carottes, 2xA72 à 1,8G, 4XA53 à 1,4G; DDR : 856M, 4G; GPU : 800M; FLASH : 16G eMMC |
| RK3326 | rk3326_evb_lp3_v12 | Construire la racine | linux-5.10-gen-rkr4 | CPU: 4-core A35, 1.3G; DDR: 666M, 2G; GPU: 520M; FLASH: 8G eMMC |
| RK3288 | rk3288_evb_rk808 | Construire la racine | linux-5.10-gen-rkr4 | CPU: 4-core A17, 1.6G; DDR: 528M, 2G; GPU: 600M; FLASH: 8G eMMC |

## 2. Méthodes d'essai {#2-testing-methods}

Documenter les méthodes, outils et réglages d'essai pour chaque élément de façon suffisamment détaillée pour reproduire les essais. La source définit le mode de performance du système avec la commande ci-dessous. Il change de gouverneur, n'est pas en lecture seule, et n'a pas été exécuté pour cet article.

```sh
echo performance | tee $(find /sys/ -name *governor) /dev/null || true
```

### 2.1 Essais Glmark2 {#21-glmark2-testing}

Exécuter la commande suivante :

```sh
/rockchip-test/gpu/gpu_test.sh
```

### 2.2 Essais de rodage Unix {#22-unixbench-testing}

Exécuter la commande suivante :

```sh
/opt/unixbench/Run
```

## 3. Résultats des essais {#3-test-results}

### 3.1 Système buildroot {#31-buildroot-system}

#### 3.1.1 Marques de circulation2 {#311-glmark2}

glmark2 benchmarks OpenGL 2.0 et ES 2.0. Les scores normaux, hors écran et en plein écran suivent.

| Article | RK3588 | RK3576 | RK3562 | RK3568 | RK3566 | RK3399 | RK3326 | RK3288 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Écran normal (800x600) | 4851 | 1713 | 676 | 560 | 485 | 812 | 369 | 57 |
| Écran désactivé | 3550 | 1864 | 644 | 596 | 531 | 687 | 419 | 604 |
| Écran complet | 2780 | 788 | 287 | 240 | 224 | 183 | 253 | 52 |
| Type GPU | Valhall-G610 | Mali-G52 | Mali-G52 | Mali-G52 | Mali-G52 | Mali-T864 | Mali-G31 | Mali-T764 |
| Résolution de l'écran | 1080x1920 | 1080x1920 | 1080x1920 | 1080x1920 | 1080x1920 | 1536x2048 | 720x1280 | 1536x2048 |

#### 3.1.2 UnixBench {#312-unixbench}

UnixBench fournit des indicateurs de performance de base pour les systèmes de type Unix. Les valeurs de référence sont les suivantes. La source ne donne pas d'unités pour chaque ligne; les valeurs ne sont pas réétiquetées silencieusement avec une unité de débit commune.

Performance du système avec une seule tâche:

| Article | RK3399 | RK3288 | RK3326 | RK3566 | RK3568 | RK3562 | RK3576 | RK3588 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Dhrystone 2 utilisant des variables de registre | 19191210.4 | 10626086.6 | 5704897.1 | 12332588.0 | 13176039.3 | 10821835.3 | 22932325.5 | 34493007.3 |
| Double précision Whetstone | 3303.5 | 1718.9 | 1565.2 | 2965.9 | 3164.5 | 2464.3 | 4103.7 | 6665.4 |
| Execl Tryput | 2730.8 | 1538.1 | 787.9 | 1483.6 | 1703.0 | 1815.3 | 2678.3 | 5695.8 |
| Copie de fichier 1024 bufsize 2000 blocs max | 263262.3 | 163001.5 | 125333.2 | 166135.4 | 175490.6 | 247437.6 | 432878.6 | 832875.7 |
| Copie de fichier 256 blocs de bufsize 500 max | 98335.8 | 50635.1 | 37871.9 | 48956.5 | 51574.7 | 74740.7 | 145359.2 | 253871.4 |
| Copie de fichier 4096 bufsize 8000 maxblocs | 677993.2 | 384632.9 | 321189.7 | 440209.9 | 461129.3 | 610768.8 | 1098724.6 | 1831983.9 |
| Débit de tuyaux | 775302.3 | 357578.5 | 300305.5 | 521804.1 | 557997.0 | 619105.4 | 779828.1 | 1644863.6 |
| Changement de contexte basé sur les tuyaux | 87345.3 | 54247.5 | 37434.5 | 51766.2 | 53873.8 | 61437.0 | 105369.5 | 217180.2 |
| Création de processus | 4274.2 | 3512.1 | 2086.0 | 3782.4 | 4041.7 | 5113.1 | 4232.7 | 5272.1 |
| Scénarios Shell (1 concurrent) | 2944.0 | 2973.3 | 1474.2 | 2352.0 | 2817.2 | 2301.5 | 2598.5 | 3254.2 |
| Scénarios Shell (8 concomitants) | 832.4 | 703.2 | 431.7 | 567.3 | 675.6 | 647.6 | 976.8 | 2092.6 |
| Système d'appel en tête | 721899.8 | 624614.1 | 568868.6 | 783414.7 | 836985.7 | 838824.4 | 621437.6 | 1322359.7 |
| Indice de référence du système | 654.7 | 421.7 | 290.6 | 456.9 | 497.3 | 533.3 | 761.6 | 1342.5 |

Performance du système avec plusieurs tâches:

| Article | RK3399 | RK3288 | RK3326 | RK3566 | RK3568 | RK3562 | RK3576 | RK3588 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Dhrystone 2 utilisant des variables de registre | 61892645.4 | 41527276.3 | 22821903.2 | 47931915.4 | 51737187.8 | 42342893.2 | 133846256.4 | 182453805.7 |
| Double précision Whetstone | 13192.2 | 6870.1 | 6265.7 | 11545.6 | 12431.5 | 9699.1 | 27875.6 | 38815.5 |
| Execl Tryput | 6638.9 | 4127.0 | 2449.4 | 3272.1 | 3951.1 | 4359.4 | 10082.5 | 23542.0 |
| Copie de fichier 1024 bufsize 2000 blocs max | 253903.6 | 265838.2 | 194293.5 | 236042.5 | 246968.0 | 436766.8 | 756330.5 | 681901.0 |
| Copie de fichier 256 blocs de bufsize 500 max | 74647.0 | 74156.4 | 54107.4 | 65182.9 | 67873.4 | 117806.2 | 225876.4 | 189411.0 |
| Copie de fichier 4096 bufsize 8000 maxblocs | 715699.5 | 709343.4 | 565091.8 | 639035.4 | 700693.2 | 1285002.9 | 1999953.4 | 1873825.2 |
| Débit de tuyaux | 3159789.0 | 1323176.0 | 1191104.7 | 2031168.7 | 2191846.5 | 2427332.4 | 5664856.1 | 8951711.8 |
| Changement de contexte basé sur les tuyaux | 298324.6 | 134686.9 | 154652.2 | 202912.5 | 212649.7 | 306251.1 | 707269.5 | 1148297.7 |
| Création de processus | 11834.7 | 7412.8 | 5183.1 | 7036.5 | 7932.7 | 10979.8 | 17803.4 | 44316.5 |
| Scénarios Shell (1 concurrent) | 7420.0 | 5710.9 | 3587.9 | 4613.8 | 5473.0 | 5027.4 | 9575.2 | 24379.9 |
| Scénarios Shell (8 concomitants) | 952.5 | 744.6 | 477.4 | 593.1 | 707.7 | 688.4 | 1279.3 | 3455.2 |
| Système d'appel en tête | 2514699.7 | 2392234.7 | 2206337.3 | 2815382.8 | 3028273.6 | 3152888.0 | 3589591.2 | 3030469.3 |
| Indice de référence du système | 1402.8 | 989.5 | 746.4 | 1039.1 | 1146.5 | 1365.4 | 2715.3 | 4036.2 |

## Rapprochement des sources {#source-reconciliation}

Les deux sources sont V1.3.0. Les huit configurations matérielles et chaque cellule de résultats sont d'accord ; la pagination diffère et la table d'environnement est jointe à travers les pages. Les orthographes de sources GPU telles que `Valhall-G610` sont conservées, et non corrigées des hypothèses. Aucune des deux sources ne contient de chiffres techniques; tous les tableaux sont modifiables. La variabilité des tests, les comptes répétés et les intervalles de confiance ne sont pas précisés et ne sont pas inventés.

Références officielles: [Rockchip](https://www.rock-chips.com/); [Document ArmSoM](https://docs.armsom.org/).

{% endraw %}
